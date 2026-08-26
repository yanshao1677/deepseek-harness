# 长期记忆：持久化、Agent Notes 与文档分层

> 主题：跨会话、跨重启、跨人员的东西怎么活下来。本仓库有两套长期记忆：一套给**产品运行时**（会话持久化），一套给**工程组织**（Agent Notes + 文档分层）。后者是它最有特色的部分。

## 一、运行时长期记忆：会话持久化（已确认）

### 事实层

- 会话日志落盘有两套后端：JSONL 与 SQLite（单调 `SCHEMA_VERSION`），由 `SessionPersistence` 缝统一；崩溃恢复、`session/flush` 检查点在 `docs/subsystems/persistence.md`。
- **版本机制**（`SESSION_FORMAT_VERSION`，目前钉在 0，无兼容承诺）：
  - 单一单调整数，无 major/minor 之分。"这一步是否可自动升级"由该步的 upgrader 是否存在来表达，而不是预先承诺。
  - **写方决定何时 bump**，不是读方：只有当旧运行时无法完全正确理解新日志时才 bump——"解析不报错"不算正确，静默跳过影响重建的内容就是读错了。
  - 读规则按方向分：同版本正常读；比读方新 → 拒绝并指明方向（"由更新的 harness 写入——请升级"），同时给出原始日志路径让用户仍能看到文本；比读方旧 → 经 n→n+1 upgrader 链在内存中转换查看，**仅在真正继续会话时才落盘转换结果**（原子临时文件替换，原件留备份）。
  - **词汇增长不 bump 版本**：新增普通事件类型由每事件的 `ignorable: true` 信封字段兜底。默认是"必需"——忘记标记会导致过度拒绝（不便），而默认 ignorable 会让同样的错误静默恢复出一个残缺的会话（安全事故）。
- 会话头部 `SessionHeader` 保存元数据：fork 谱系（`parentSession` + `seedLength`）、`delegationDepth`（子代理递归深度跨重启存活）、`agentPreset`（恢复时还原相同的组合，否则会回放一段模型已经无法行动的历史）。

### 设计观察

- "拒绝时给出原始日志路径"是很好的失败设计：版本不兼容不等于数据不可用，用户始终能看到文本。
- "仅继续时才落盘迁移"避免了"看一眼就把文件改写掉"的破坏性读——转换器有 bug 时不会在浏览时损坏日志，同目录的旧运行时也不会因为新版本看过一眼就打不开。
- `ignorable` 默认必需，是"失败模式选方向"的教科书例子：忘记标记时，选"响亮的过度拒绝"而不是"静默的残缺恢复"。

## 二、工程组织的长期记忆：Agent Notes（已确认）

这是本仓库回答"AI 高频产出代码时，决策依据如何不丢失"的方案。

### 机制

- 每个非琐碎变更必须在同一个 PR 里新增或更新至少一篇 Agent Note。纯机械/局部修改豁免。
- 路径编码双轴：`{lifecycle}/{class}/yyyy-mm-dd-topic.md`。
  - 生命周期：`proposed/`（评审中的提案）→ `implemented/`（已落地的决策，描述**现在时**的既成事实）→ `rejected/`（被否的提案，只在它能阻止一个诱人的错误时保留）；低价值的 implemented 记录移到冻结的 `archived/` 树。
  - 类别（封闭集合）：`feature` / `bug-fix` / `simplification` / `architecture` / `process` / `testing`。没有 `refactor`——它重叠于 `simplification`。
- 文件格式有机械门（`verify-agent-note-format`）：前三行固定（标题、`Status:`），正文以 `## Problem` 开头；每篇必须有 `## Alternatives considered`——**一个没记录击败了什么的决策，会邀请重复诉讼，这正是 Agent Notes 要防止的失败**。
- 关键纪律：**implemented 笔记要随代码同步更新事实**（路径、符号、默认值、机制），但不许把决策改成另一个决策——推翻需要一个新笔记并交叉链接。完全过时的笔记走合并删除规则，必须保留旧笔记的全部独特理由、备选、后果和已知覆盖缺口。
- 笔记之间有 supersession 检查：新笔记触发对旧笔记的取代审计，合格的整组（中英双文件 + sidecar 哈希）在同一 PR 归档。
- 明确**不要集中式 INDEX.md**——生命周期树本身就是工作清单，靠文件夹和搜索浏览。

### 设计观察

- 这本质上是"RFC 即代码评审材料"，但比 ADR 更进一步：它有生命周期状态机、有机械格式门、有归档冻结、有取代合并规则，且**归档后永久冻结、不再视为权威**——防止"过时的决策记录被当成现状"这种组织记忆污染。
- "rejected 笔记只在能阻止一个真实诱惑时保留"——决策记录的价值按"防止重复犯错"计价，不是按完整计价。
- 日期取首次提案日（按 git 历史），跨文件夹移动不改名——**身份稳定，状态可变**。

## 三、文档分层：一个事实只有一个家（已确认）

`docs/AGENTS.md` 定义了 tier taxonomy，每层有明确的职责和"不该放什么"：

| 层 | 职责 |
|---|---|
| 根 `AGENTS.md` | 常驻指令：每个会话都要在上下文里的规则，1-3 行一条并链接到它的家 |
| 子树 `AGENTS.md` | 该子树特有的指令 |
| `architecture.md` | 有序地图：组合、核心包、循环、缝、扩展点 |
| `subsystems/` | 每个子系统一页参考：类型定义、语义、生成的 Cordis API |
| Agent Notes | 决策记录：why、放弃了什么、后果 |
| `postmortem/` | 事故故事（唯一允许"战报叙事"的层） |
| `cookbook/` | 步骤式 how-to |
| 包 README | 单包契约：配置、语义、限制、扩展点、Model Experience |
| 生成参考 | 由源码生成、保鲜门校验（cordis-surface 区块、tool/config/persistence 目录） |

配套规则：

- **记录现状，不记录变更史**：持久 prose 里禁止 "previously/now/no longer"、PR 号、栈位置；变更故事去 commit/PR/Agent Note/postmortem。
- **字数预算门**（`verify-doc-budgets`）：每篇常驻文档有词数上限（根 AGENTS.md ≤1600 词，architecture.md ≤1800，等）。超了先搬家、再精简、最后才升上限（升上限要在 PR 里说明理由）。
- **每个非平凡变更在同一 PR 更新所属文档**：代码变了 README/JSDoc 不变是 bug。
- 中英双语配对更新，有术语表和配对门。
- 文档里的 `ts` 代码块必须能编译（`doc-typecheck`），粘贴的类型声明用 `ts type-equiv` 由 `verify-type-equiv` 防漂移。

### 设计观察

这套体系的洞察是：**文档腐化不是因为没人写，而是因为同一事实有多个副本、且没有删除机制**。对策是组合拳：一个事实一个家（防副本）+ 字数预算（防膨胀）+ 生成区防漂移（防手改）+ "slop checklist"（叙事残留、实现状态标注、重复目录等模式黑名单）。

## 四、可以照搬的经验

1. **给项目建"决策记录"时，把生命周期和格式做成可机检的**，否则三个月后无人能分辨哪些是现状、哪些是历史。
2. **版本号的语义写清楚：谁在什么条件下 bump**。dsh 的"写方决定、解析不报错不算兼容、拿不准就 bump"是很成熟的答案。
3. **给长期存储的失败模式选方向**：过度拒绝（可见、可恢复）优于静默降级（不可见、数据已坏）。
4. **fork 谱系、委托深度、组合身份这类"恢复必须还原"的元数据要持久化**，否则 resume 出来的会话和原来的不是同一个。

## 证据位置

- 持久化与版本：`docs/subsystems/persistence.md`；`packages/core/session/src/types.ts`（`SESSION_FORMAT_VERSION`、`SessionHeader`）；`.agents/notes/implemented/architecture/2026-08-10-session-log-version-mechanism.md`。
- Agent Notes 机制：`.agents/notes/README.md`（格式、分类、归档、何时写）；`.agents/notes/implemented/AGENTS.md`（随代码同步纪律）；`.agents/skills/dsh-archive-agent-notes/SKILL.md`（归档流程）。
- 文档分层：`docs/AGENTS.md`（tier taxonomy、写作规则、字数预算、slop checklist）。
