# 短期记忆：会话日志、Surface 与上下文组装

> 主题：一次会话内，"模型此刻看到什么"是怎么被决定、被修改、被压缩的。这是本仓库最值得学的部分。

## 一、核心命题：Model-visible ⟺ Logged（已确认）

本仓库最硬的一条不变量：**任何进入模型请求的内容，都必须能从会话日志重建出来**。推论是：想给模型加一种新的可见输入，必须先给 `SessionEventMap` 加一种新事件；运行时不变量会强制这一点。

这解决了 agent 系统里最常见的失控点——"模型看到了一些日志/回放/分析看不到的东西"。一旦可见性 == 可记录性，以下能力全部免费获得：

- **回放（replay）**：重放日志即重放上下文。
- **fork/resume**：从日志任意前缀分叉，子会话继承父历史。
- **崩溃恢复**：日志追加即持久化，恢复 = 重新派生。
- **可观测性/UI**：UI 渲染和模型消费同源，不会各看一份。

## 二、双层结构：日志是事实，Surface 是模型视图（已确认）

这是短期记忆设计的关键抽象，把"记住了什么"和"模型看到什么"解耦：

- **Session 日志**：append-only 的 `SessionEvent` 流，带连续 seq 号，无损 JSON。所有事件都在：turn/step 边界、原始流 chunk、消息、工具调用与结果、请求头快照、todo 快照、压缩记录……
- **Surface（台面）**：日志之上的有序投影，只有三类事件能上台面：`user/message`、`assistant/message`、`tool/result`。其余事件（chunk、边界、记账）是追溯/回放数据，不进模型历史。
- **派生**：`Session.deriveMessages()` 把同一个 per-node 投影函数 `deriveEventMessage()` 折叠在 live surface 上，得到模型消息列表。外部重建器对日志前缀做同样的折叠，可以精确重建"历史上任意一次请求到底由哪些消息组成"。

关键代码（`packages/core/session/src/surface.ts`）：

```text
foldSurface(events)          // 完整重放日志，得到当前 surface
SurfaceManager               // 增量 surface 视图 + 追加边界验证器
deriveEventMessage(event)    // 单事件 → Message | null 的投影规则
```

`Session.deriveMessages()`（`packages/core/session/src/index.ts`）还有一个细节：它按 `replaceGeneration` 缓存派生结果，surface 发生替换就作废重来——**增量折叠 + 失效信号**，而不是每次全量重算。

### 设计观察

- 注意 `deriveEventMessage` 的注释：故意**不**在投影处给注入上下文加 `<context>` 之类的框架，框架由生产方自己烘进 `content`。投影保持逐字透传（verbatim pass-through）。这是一条很值钱的纪律：**派生层不做解释**，否则回放和模型视图会出现不可复现的分叉。
- `surfaceOp` 标记的运行时校验非常严格（`surfaceOpOf`）：非台面事件带 `surfaceOp` 会抛错，台面事件缺 `surfaceOp` 也抛错。**元数据的一致性用异常保证，而不是靠约定**。

## 三、上下文怎么进入模型：三条通道（已确认）

1. **普通对话**：`user/message` / `assistant/message` / `tool/result` 台面事件。
2. **注入上下文**：`agent.inject()` 产生的 `user/message`（带 `source` 区分），比如文件变更通知、子目录 AGENTS.md、skill 内容、cron 通知。注入的消息进 inbox，等到下一次认领才进入模型。
3. **系统提示**：`ctx.systemPrompt` 的组装层——插件注册 `PromptSection`（静态或按组装上下文求值）和 `PromptContext`（动态上下文，变化后才重新快照进日志），经 `system-prompt/assemble` waterfall 合作组装。

值得注意的缓存纪律（`docs/subsystems/system-prompt.md`）：`PromptContext` 是"cache-safe 的动态上下文"——只在变化或压缩移除后才把新快照写进日志。这是 **KV-cache 意识**：前缀稳定才能命中缓存，所以动态上下文不每步重发。

## 四、短期记忆的"遗忘"：Compaction（已确认）

压缩不是删历史，而是日志上的一个**位置替换操作**，这是它和多数 agent 框架的本质区别：

- 摘要产生一条新的 `user/message`，其 `surfaceOp: { op: 'replace', start, end }` 把 surface 上的一段**位置区间**换成一个摘要节点。被遮蔽（shadowed）的旧事件留在日志里，仍可审计、可用于恢复，只是不再进入模型视图。
- 替换按**surface 位置**而非 seq 数值区间：一次替换之后，新摘要节点的高 seq 出现在旧区间的位置，所以 `start` 可以大于 `end`。`CompactionResult.shadowedSeqs` 才是权威的被遮蔽集合。
- **锁的括号顺序**：`compaction/start` 先落盘，然后摘要、`compaction/summary`、替换，最后 `compaction/end`。中途崩溃会留下"孤儿锁"（有 start 无 end），可检测；反过来先 end 会让崩溃伪装成成功。
- **配对完整性**：区间边界必须保证 tool call 和 tool result 不拆对（`toolPairingBalancedBefore/After`），允许把一个超大 turn 的早期已关闭 step 压掉，但不许切开一次调用。
- **三层触发**：
  - 压力（`pressure`）：serial 的 `agent/pre-step` 阶段、请求派生之前跑；
  - 溢出（`context-overflow`）：`agent/request-error` 在失败 step 关闭后跑，仅当替换代数前进时才返回重试；
  - 手动（`compactNow`/`compactRegion`）：空闲期维护任务，无有用区间时不写任何东西。
- **两级缩减**：压缩前先可选地跑 `ctx.toolResultPruner`（确定性的头/中/尾裁剪，按 Unicode code point 计量，不会劈开代理对），裁完重新量 token，可能不需要摘要就能推进 surface。

## 五、可以照搬到自己项目的经验

1. **把"模型视图"定义为日志上的投影，而不是另一份可变状态**。任何"模型看到了什么"的问题都变成可查询、可重放的事实。
2. **遗忘 = 视图上的替换操作，不是删除**。旧内容留痕，替换本身也是日志事件，崩溃可恢复。
3. **摘要/裁剪的边界尊重协议配对**（call/result 不拆对），否则模型会在下一轮看到悬空引用。
4. **注入上下文不加隐式框架**；要加框架就在生产方显式做，投影层保持逐字。
5. **动态上下文的变化才入日志**，配合 KV-cache 前缀稳定。

## 证据位置

- 不变量与事件词汇：`AGENTS.md`（"Model-visible ⟺ logged" 等约定）；`docs/subsystems/session.md`（`SessionEventMap` 全文）；`docs/architecture.md` §Session log。
- Surface 机制：`packages/core/session/src/surface.ts`（`foldSurface`、`SurfaceManager`、`deriveEventMessage`、`assertProvenance`、`assertToolResultRewrite`）；`packages/core/session/src/index.ts`（`Session.deriveMessages`）。
- 提示组装：`docs/subsystems/system-prompt.md`；`packages/core/system-prompt/src/index.ts`。
- 压缩：`docs/subsystems/compaction.md`；`packages/compaction/compaction-basic/src/index.ts`（`BasicCompactionEngine`）、`region.ts`、`summarizer.ts`；`packages/compaction/compaction/src/types.ts`。
- 设计理由：`.agents/notes/implemented/feature/2026-06-18-compaction-capability-seam.md`；`.agents/notes/implemented/simplification/2026-07-20-unwrap-injected-content-envelopes.md`。
