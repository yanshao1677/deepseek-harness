# Harness 工程：插件化、能力缝与质量门

> 主题：怎么把一个 agent 运行时做成"可组合的宿主"，以及围绕它的工程质量体系。

## 一、组合模型：Profile / Bundle / Patch（已确认）

一个运行中的 `dsh` 是启动时从**有序层**叠出来的插件树：

```text
profile 中列出的每个 bundle（按顺序）
  → profile 自己的 cordis.patch.yml
  → home 级 patch
  → --patch 覆盖层
```

- **bundle** 是分发格式：Cordis 配置行 + 这些行要挂载的代码。它插入的任何一行都可以被上面的层 patch 掉。
- **profile** 是有名字的组合：`web`（浏览器应用）和 `headless`（一次性 runner，无服务器）是自带模板。`dsh-base` 是每个 profile 的第一层。
- patch 按 id 定位一行并整体替换其 config，或插入新行。
- `dsh --profile web --dump-config` 可以打印出你机器实际启动的那棵树——**任何打印出来的行都可以用你自己的 patch 替换**。

**经验**：这是"开放扩展"的极致形态——没有白名单式的扩展点清单，整个配置树都是可寻址、可替换的。代价是必须保证每一行都可寻址（id）且替换语义简单（整行替换 config）。

## 二、能力缝：为什么换一个 provider 能换掉整个产品（已确认）

三角色结构（详见 [design-thinking.md](design-thinking.md) 与 `.agents/notes/implemented/architecture/2026-06-13-capability-seams.md`）：

- **Service Definition**：拥有 `ctx.<key>` 和词汇类型的 Cordis Service（抽象类或具体注册服务，**绝不是 TS interface**——interface 在运行时不存在，无法做 inject 的钥匙）。
- **Service Provider**：提供实现的插件，如 `dsh-bash-local`。
- **Consumer**：模型和其他插件编程的对象，如 `dsh-tool-bash` 的 `bash` schema。Consumer 注入服务 key，**从不 import provider 的类型**。

威力的来源（`docs/architecture.md`）：**filesystem 和 subprocess 的 provider 共享一个执行世界**，所以把它们指向远程沙箱时，Bash、PTY、LSP 会一起跟过去，而不需要 fork 任何 provider。Subagent provider 在同一接口后变化极大：从一个全新的子 agent 到"另一个产品里的一次委托回合"。

新能力的接入表（节选自 architecture.md 的 "Where new behavior goes"）：

| 目标 | 机制 |
|---|---|
| 加模型提供商 | 在 `ctx.llm` 注册适配器 |
| 加模型可见能力 | 在 `ctx.tools` 注册；schema 自动加入提示组装 |
| 给单个会话不同能力集 | 组合 agent preset；其中的服务行需要 `isolate` realm |
| 拦截请求/工具/回合 | 用 `agent/*` 或 `tools/*` 事件；`agent/turn-stopping` 可停回合 |
| 加模型可见上下文 | `agent.inject()`，进入下一次被采纳的请求 |
| 加持久会话状态 | 扩展 `SessionEventMap`，从日志渲染与回放 |
| fork 活会话 | `ctx.sessions.fork(source, boundary?, childSessionId?)` |

## 三、运行时不变量（Runtime invariants）（已确认）

每个包必须拥有 `./invariant`：要么注册一个对**事件流或可变数据**的断言，要么给出包专属的"No runtime invariant: …"理由。规则（`AGENTS.md` + `packages/AGENTS.md`）：

- 检查**自己拥有的关系**：权威事件流或可变数据，**不检查**服务/方法是否存在、插件元数据/effect、或固定纯例子。
- 没有可信关系可断言时，一个**解释过的空伴随**是正确答案；生成的、无理由的空伴随会被 `verify-package-invariants` 拒绝。

**经验**：这是把"架构规则"从文档升级为"运行时可证伪的断言"。例：model-visible ⟺ logged 就是由运行时不变量强制的，不是一条口头约定。

## 四、质量体系：分层测试（已确认）

`docs/testing.md` 的四层：

1. **Unit**（`pnpm run test`）：vitest，测试住在被测代码区域的 `tests/**` 下。每个注册表要有 HMR 安全测试（dispose 贡献者的 fiber，断言清理干净）。偏好边界、错误路径、事件顺序、并发竞争。
2. **Coverage gate**（`pnpm run test:coverage`）：CI 门，`packages/*/*/src` **逐文件 100%**。关键洞察："未覆盖的行常常是门在正确标记的死代码，应该删，而不是补一个测试"。行覆盖是必要的、永远不充分。
3. **Real-API e2e**（`pnpm run test:e2e`）：带密钥打真实提供商。"We are DeepSeek——不要省真实 API 测试"。无密钥自跳过，保持无密钥 CI 绿色。最高价值的是**冒烟测试**：启动真实 example，发一个 prompt，检查世界——它抓的是"单测全绿、产品坏了"这一类 mock 抓不到的 bug（有 postmortem 佐证）。
4. **Snapshot**（`pnpm run test:snapshot`）：无密钥的期望输出测试。ACP 启动真实自动化服务器、重放录制的会话、diff 归一化后的 JSON-RPC + 重新持久化的日志。每个非平凡的模型/协议/用户可见变更必须同 PR 加/改一个通过真实可运行 example 的快照——**包测试和 mock-only fixture 不能替代组装后的应用转录**。

配套规则（都很值得抄）：

- **优先真实实现而非 mock**：只 mock 昂贵或不确定的边界（LLM 适配器、网络、时钟），下游全用真的。
- **验证世界，而不是自报**：e2e 断言要重新外部地执行命令/读文件；对 agent 自己输出的关键词探针会让"作弊的 agent"通过。断言未被触碰的文件字节级一致。
- **测真实入口路径**：产品的 `bin` 要用构建产物 `lib/bin.js` 在纯 node 下跑，暴露 tsx 掩盖的故障（settle 竞争、模块解析、被吞的加载失败）。
- **测试解析只在源平面**：vitest 通过 tsconfig paths 解析到 `src`，永不经过 package exports 到构建的 `lib/`——那里的过期产物会加载模块单例的第二份副本。

## 五、防御模式（已确认，节选自 docs/defensive-patterns.md）

每条都是真实 shipped 或差点 shipped 的 bug 类：

- **正交结果独立上报**：一个进程可以超时**且** exit 0（它捕获了信号）。`timedOut`/`signal`/`exitCode` 各自独立呈现，永不把一个标志嵌进另一个的分支里。
- **公共契约两侧都要兑现**：实现收到多种表示时，先归一化再出公共 API。例：`LlmAdapter.stream()` 可抛错也可发 `finish{kind:'error'}`，但 `LlmRuntime.stream()` 只以终态 finish chunk 暴露失败——消费者不用猜异常来自 provider、包装层还是自己。
- **异步状态不是同步状态**：`agent.followup()` 没有逐消息完成；`agent/status`/`whenIdle()` 不是某条消息的结果——多条排队消息可能共享一个 running 区间。真正拥有一段运行的调用方必须显式定义区间。
- **Dispose 要到达静止，不只是发出请求**：kill 之后要 await 子进程退出；先关监听/通知注册表再 kill，迟到的完成保持沉默。
- **调度器要容纳回调异常**：一个抛错的用户监听器不能 reject 它所在的 promise、不能饿死后面的监听器。
- **永不让不可信输出拿到环境或 predictable 路径**：spawn 的命令用 scrubbed env（丢 `*KEY*`/`*SECRET*`/`*TOKEN*`/`*PASSWORD*`）；spill 文件用私有 0700 目录、随机名、独占打开。
- **unlink 链接状路径**：可能是 symlink/junction 的路径用 `lstatSync().isSymbolicLink()` + `unlinkSync`，递归 `rmSync` 保留给确知为真实目录的对象。

## 六、文档与治理门（速览）

- `pnpm run hygiene`：knip + publint + workspace 约束 + NodeNext 消费者检查。
- `pnpm run doc-sync`：全部文档门（链接、字数、类型等价、双语配对、Cordis catalog 保鲜、Agent Note 格式……）。
- `pnpm run duplication`：跨文件 TS 克隆检测。
- 文件恰好一个尾随换行，pre-commit 门。
- 所有 npm 包 `@deepseek-ai/dsh-<name>`；全 ESM；跨包用包名 import，本地相对 import 带 `.ts`。

## 七、可以照搬的清单

1. **组合树可寻址**：每行配置有 id、可整行替换、`--dump-config` 可见。
2. **能力缝三角色 + 不预防性拆分**。
3. **每包一个运行时不变量**，检查事件流/可变数据上的真实关系，空伴随要给理由。
4. **四层测试 + "验证世界" + 真实入口路径（构建产物跑 bin）**。
5. **coverage 100% 门的正确用法**：未覆盖行先怀疑是死代码。
6. **防御模式文档**：把每个真实事故提炼成一条"防止复发"的规则，写生命周期/并发/子进程代码前必读。

## 证据位置

- 组合：`docs/architecture.md` §Profiles and bundles；`packages/boot/app-boot/README.md`。
- 能力缝：`.agents/notes/implemented/architecture/2026-06-13-capability-seams.md`；`docs/glossary.md#capability-seam`。
- 不变量：`AGENTS.md`、`packages/AGENTS.md`；`docs/subsystems/invariants.md`。
- 测试：`docs/testing.md`。
- 防御模式：`docs/defensive-patterns.md`。
