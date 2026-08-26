# 总览：这个项目是什么，为什么值得学

## 一句话说明

DeepSeek Harness 是一个构建在插件框架 Cordis 之上的 AI Agent 运行时（harness）：它把"驱动大模型完成任务的循环"拆成一组可替换的插件，使得模型适配器、工具、持久化、沙箱、审批乃至循环本身都可以从配置层替换。

## 它解决什么问题

市面上多数 agent 项目把"循环"写死在一个 while 里：拼 prompt、调模型、执行工具、再拼 prompt。这类代码的痛点是：换模型要改循环、换执行环境（本地/沙箱/远程）要改循环、加审批要改循环、做持久化回放还是要改循环。

dsh 的回答是**"everything is a plugin"**：不存在一个可供补丁的核心，任何扩展都通过在旁边挂载一个插件完成；插件注册的一切都是**可逆 effect**，卸载插件时自动回收。这是它区别于 LangChain/LlamaIndex 这类"库"的根本点——它是一个**可组合的宿主**，不是一个调用链封装。

## 核心概念地图（先记住这六个词）

| 概念 | 一句话 |
|---|---|
| **Plugin** | Cordis 的基本单元：一个实现 Service 的对象，声明 `inject` 依赖，通过 `ctx.effect()` 注册可回收的贡献 |
| **Session 日志** | 追加式（append-only）的 `SessionEvent` 流，是整个会话的唯一事实来源；模型看到的消息历史是从日志**派生**的，从不单独存储 |
| **Surface** | 日志上的一层投影：只有三类事件（user/message、assistant/message、tool/result）能进入模型可见的"台面"，其余事件（边界、chunk、记账）只是日志里的追溯数据 |
| **Turn / Step** | 一个 step = 一次模型请求 + 它请求的工具执行；一个 turn = 零或多个 step，从认领输入开始，到不再欠任何东西结束 |
| **Capability Seam（能力缝）** | 一个可替换能力的三角色组合：Service Definition（接口）+ Service Provider（实现）+ Consumer（消费者，通常是一个工具）。换 Provider 不动模型看到的契约 |
| **Agent Note** | 仓库的长期记忆：每个非琐碎决策都记录 why、放弃了什么、后果是什么，路径编码生命周期（proposed/implemented/rejected）和类别 |

## 系统组成与边界

- `packages/core/`：循环脊柱——session（日志）、system-prompt（提示组装）、tools（工具注册与守卫执行）、agent（接口）、agent-loop（默认驱动）、scope（作用域原语）。
- `packages/llm/`：会话词汇（`Message`/`ContentBlock`/`StreamChunk`）+ LLM 适配器缝（`ctx.llm`）。
- 能力包：`shell/`、`fs/`、`subprocess/`、`terminal/`、`web/`、`subagent/`、`compaction/`……每个都是一条完整的三角色缝。
- `packages/bundle/`：可安装的组合层；**profile** 是有名字的组合（`web`、`headless` 是自带模板），一个运行中的 dsh 就是从有序层叠出来的插件树，每层都可以用 patch 替换。
- `vendor/`：vendored Cordis 源码（钉住上游 SHA + 本地补丁）。
- `python/`、`native/`：Python SDK 与 Landlock 原生加载器。

**边界**：dsh 不做模型本身（通过 `ctx.llm` 适配器接 DeepSeek 等提供商），不做编辑器/终端 UI 本身（UI 是驱动 `ctx.agents`、渲染 `session/event` 的消费者）。

## 为什么这个项目值得学（学习价值地图）

1. **上下文/记忆工程**：它把"模型看到什么"变成一个可证明的命题——"model-visible ⟺ logged"，并用运行时不变量去强制。这是 agent 项目最难做对的事。
2. **压缩（compaction）设计**：摘要不是删除历史，而是日志上的一个**位置替换操作**，崩溃中途恢复、并发锁、配对完整性（tool call/result 不许拆对）都有明确语义。
3. **循环可拦截性**：`agent/pre-step`、`agent/request`、`llm/stream`、`tools/*` 都是 waterfall 拦截点，新行为永远挂在扩展点上，而不是改循环。
4. **工程治理**：Agent Notes + 文档分层（tier taxonomy，一个事实只有一个家）+ 机械门（verify-* 脚本）+ 100% 覆盖门 + 快照测试，是"用 AI 大量产出代码却保持可维护"的完整方案。
5. **测试哲学**：分层（unit/100%覆盖门/真实API e2e/keyless 快照）、"验证世界而不是自报"、"只 mock 昂贵或不确定的边界"。

## 推荐阅读顺序

1. 先读 `AGENTS.md`（仓库的"常驻指令"）→ `docs/architecture.md`（有序地图）。
2. 想理解循环：`docs/subsystems/core.md` → `packages/core/agent-loop/src/agent.ts`（`ReactLoopAgent`）。
3. 想理解记忆：`docs/subsystems/session.md` → `packages/core/session/src/surface.ts`。
4. 想理解决策文化：随便打开 `.agents/notes/implemented/architecture/` 下几篇。
5. 想改代码前：`docs/defensive-patterns.md` + `docs/testing.md`。

## 证据位置

- `AGENTS.md`（仓库根，常驻规则与约定）
- `docs/architecture.md`（组合机制、核心包、turn flow、能力缝、扩展点表）
- `docs/cordis-primer.md`（Cordis 五个思想、waterfall 语义）
- `docs/subsystems/README.md`（全部子系统页面索引）
