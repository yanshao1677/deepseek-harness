# 循环工程：Agent Loop 的 turn/step 驱动与拦截点

> 主题：`packages/core/agent-loop` 怎么把"调模型、执行工具、再调模型"做成一个**可拦截、可恢复、可证明**的驱动器。阅读前先记住：循环本身也是一个插件，默认实现是 `ReactLoopAgent`，但公共契约是 `Agent` 接口（`packages/core/agent`），扩展插件依赖 `agent` 而**从不依赖 `agent-loop`**——所以循环可换。

## 一、词汇：turn、step、inbox（已确认）

- **step** = 一次模型请求 + 它请求的工具执行。
- **turn** = 零个或多个 step：在第一次认领输入之前开启，在"不再欠任何东西"时关闭。
- **inbox** = 输入到达驱动器的唯一通道，分两个边界：
  - `next-turn`：排队的普通追问（`followup`）；
  - `next-step`：插队输入——`steer`（唤醒）和 `inject`（不唤醒，等别的消息来时才被认领）。
- 一个 turn 可以**不花任何 step**：输入被拒绝或被改写为空，turn 仍以 `completed`/`blocked` 落盘——**日志记录这次尝试**，不会假装它没发生。

turn 的骨架（`docs/architecture.md` §Turn flow）：

```text
turn/start
  认领 next-step 输入 + 一条排队消息
  组装 prompt sections + tool schemas
  -> agent/pre-step          （可 reject 或改写 enter(messages)）
     step/start
     user/message（进入的消息落盘）
     从日志派生模型历史
     agent/request -> llm/stream -> assistant/chunk* -> assistant/message
     tool/call* -> tools/pre-execute -> tools/execute -> tools/post-execute -> tool/result*
     step/end
     欠工具结果 / 有 next-step 输入 -> 认领 -> 下一个 step
  -> agent/turn-stopping     （serial 终点检查点）
turn/end
```

## 二、状态机：Phase 与驱动器生命周期（已确认）

`ReactLoopAgent` 内部用一个判别联合 `Phase` 管理生命周期（`agent.ts`）：

```text
idle → running（wakeDriver 启动一个驱动器）
idle → maintenance → idle（runMaintenance：回合外维护任务，如手动压缩）
running → idle（kick 的 finally 收敛）
```

要点：

- `wakeDriver` 在**非 idle** 时不是立即重入，而是**锁存（latch）唤醒**：维护任务或被中止的驱动器无法投递唤醒时，把 `wakeRequested` 置位，等收敛到 idle 时重放。disposal 不锁存——**拆卸永远不等待一次模型回合**。
- `kick()` 是驱动器主体：`while (await this.turn()) {}`，错误在驱动器边界被容纳（先 `agent/error` 事件上报，再吞），finally 里收敛 phase 并重放锁存的唤醒。
- **取消收敛唤醒锁存**：中止后到达的唤醒输入被重分类为 `next-turn`，等中止活动收敛后开新 turn。捕获发生在 inbox 插入**之前**，防止 splice 观察者重入 cancel 导致重分类。

### 设计观察

这个状态机处理的是 agent 循环最难的一类问题：**唤醒、取消、维护、拆卸四种异步事件的交错**。它的答案是"相位（phase）+ 锁存 + 收敛时重放"，而不是到处加 if。对应防御模式里的"dispose 要到达静止，不只是发出请求"。

## 三、一步（step）内部的精确顺序（已确认）

`ReactLoopAgent.step()`：

1. `renderPrompt(assembly)` 得系统提示；`session.deriveMessages()` 从日志派生历史。
2. `buildRequest()`：
   - 从持久化的 `request/header` 恢复路由（provider/model/effort），组装种子配置；
   - 过 `agent/request` waterfall（插件可改配置）；
   - `ctx.llm.prepareCall()` 绑定适配器；中间件可以服务未注册路由，但终态分发要求适配器存在（`NO_ADAPTER` 特判）；
   - **请求头只有变化才落盘**（`initial`/`resume`/`change` 三种 reason），路由元数据（`request/context`）同理——日志不重复记录不变的事实。
   - 最终请求 `deepFreeze` 并打上 `markAgentLoopRequest` 标记。
3. 流式消费：每个 chunk 先 `session.append('assistant/chunk', …)` 再进 `BlockAssembler`——**原始 chunk 全部进日志**，保 token 级回放保真。
4. 中断处理：流中被中止时，已交付的文本/推理前缀被定型为一条 `interrupted: true` 的 `assistant/message`；未派发的工具调用不出现。**中断标记让"被截断的前缀"不需要从 turn 边界重新推导**。
5. 终态 chunk 为 error/aborted：过 `agent/request-error` waterfall，监听器可返回 retry 动作（压缩恢复就挂在这里）；否则抛出归一化的 `LlmError`。
6. 成功：`assistant/message` 落盘（带 usage 和 `sourceEventSeqs` 指回本步的 chunk seq 列表——**组装结果引用它的原料**）。
7. `max-tokens` 是**粘性的**：一旦某步触顶，后续正常完成的 step 不许把 turn 结局降级。
8. 工具调用交给 `executeToolCalls`：按 executionMode 分类、屏障 + 有界滚动池并发执行、按模型顺序产出结果；工具欠下另一次请求时返回 `null`（step 循环继续），否则 `completed`。

## 四、拦截点全景（已确认）

| 事件 | 模式 | 用途 |
|---|---|---|
| `agent/pre-step` | waterfall | 决定模型看到什么：改写或拒绝认领的消息；压缩压力检查挂在这里（serial 段，先于请求派生） |
| `agent/request` | waterfall | 改写请求配置（路由、参数） |
| `llm/stream` | waterfall | 包装/替换实际流（中间件、缓存、录制） |
| `tools/pre-execute` / `execute` / `post-execute` | waterfall | 审批、策略、包装执行、改写结果 |
| `agent/request-error` | waterfall | 失败恢复：返回 retry 或保留原错误 |
| `agent/turn-stopping` | serial | 回合终点检查点（无 `next()`，自然停止且 next-step 空时触发） |
| `agent/inbox/*`、`agent/status` | emit | 观察队列与状态 |

**新行为永远挂在这些点上，而不是改循环**——改循环本身要求更新 `docs/architecture.md`（仓库规则）。

## 五、所有权与拆卸（已确认）

- `ctx.agents.create()/resume()` 返回 `AgentHandle`：disposer 是一种**能力**——只有持有者能拆掉这个 agent。注册表 `get(id)` 只返回裸 `Agent`。
- 创建是事务性的：`setup` 回调在两个 id 发布之前组合 agent 的作用域世界；setup 拒绝、commit 抛错、或 owner 中止都会**回滚且不发布**。
- Provider 卸载是结构性 owner：它停掉并 drain 它造出的每个活 handle。
- 循环插件内部用 `FactoryOwnership`（`index.ts`）追踪活 agent 拆卸和配置启动任务，`dispose()` 时全部等待。

## 六、可以照搬的经验

1. **把循环写成状态机 + 事件拦截点，而不是一个 while 循环里塞 if**。相位判别联合（idle/running/maintenance）让"何时可以唤醒/取消/维护"有编译期结构。
2. **每个模型可见的事实立刻落盘**：chunk 级 append、消息级 append、请求头只在变化时 append。回放 = 重新派生，不需要单独的录制机制。
3. **中断是一等数据**：`interrupted: true` 前缀消息 + 未派发工具调用的缺失，让"取消"可回放、可审计。
4. **max-tokens 粘性**这类跨 step 的结果合并规则，用显式的合并逻辑（"不许降级"）而不是后处理。
5. **恢复走拦截点**：上下文溢出 → `agent/request-error` → 压缩 → 仅当 surface 替换代数前进才 retry。恢复逻辑不在循环里，在挂上去的插件里。
6. **创建事务化 + 所有权分层**：handle 的 disposer 是能力，provider 卸载 drain 一切，拆卸不等模型。

## 证据位置

- 驱动器：`packages/core/agent-loop/src/agent.ts`（`ReactLoopAgent`、`Phase`、`wakeDriver`、`kick`、`turn`、`step`、`buildRequest`）。
- 插件与所有权：`packages/core/agent-loop/src/index.ts`（`FactoryOwnership`）。
- 公共契约：`packages/core/agent/src/types.ts`（`Agent`、`AgentHandle`）；`docs/subsystems/core.md`。
- 生命周期图：`docs/agent-lifecycle.md`（mermaid 时序图，含压缩挂载点）。
- 工具管道：`docs/tool-execution-pipeline.md`；`packages/core/agent-loop/src/tool-calls.ts`。
- 取消收敛唤醒锁存的决策记录：`.agents/notes/implemented/bug-fix/2026-08-07-cancel-convergence-wake-latch.md`。
