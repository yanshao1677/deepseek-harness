# 设计思路：这个项目如何做技术决策

> 主题：从仓库规则、Agent Notes 和代码中提炼出的**决策方法论**。不是"它做了什么"，而是"它为什么这么做、放弃了什么"。

## 一、总纲：Pre-release 阶段选"正确的地基"，不选兼容包袱

`AGENTS.md` 开头就声明（首个正式 release 前删除）：没有外部消费者时，**宁可自由地改名、重构、拒绝旧格式，也不留兼容 shim**。SQLite 用单调 `SCHEMA_VERSION`，会话格式钉在 0 且无迁移承诺。

**经验**：兼容性是有价格的期权，只有在有真实消费者时才值得买。在能改的时候把地基改对，比带着脚手架发布便宜得多。

## 二、反复出现的决策模式

以下每条都是仓库里明文写下的规则（已确认），附我的解读。

### 1. 注册即 effect（Registrations are effects）

一切贡献通过 `ctx.effect()` / `ctx.on()` 注册，注册函数返回 disposer。插件卸载时贡献自动回收。

**为什么重要**：这让"热重载、作用域替换、每会话不同能力集"成为可能——组合不是启动时的一次性装配，而是可逆的。这也是"everything is a plugin"能成立的技术前提。

### 2. 能力缝三角色（Service Definition / Provider / Consumer）

一个可替换能力必须同时设计三个角色；契约、实现、模型可见面的变化速率不同，所以它们分包。但**不许预防性拆分**：只有一个可想象的 provider 和一个 consumer 时，留在同一个包里，等第二个出现再分。

**经验**：抽象边界跟着"变化速率"画，不跟着"概念纯度"画；同时用"等第二个消费者出现再拆"来对抗过度设计。

### 3. Waterfall 监听器必须调用 next()

`ctx.waterfall` 是 around-middleware：拿到 `(...args, next)`，调 `next()` 委托，不调就短路。单决策事件里短路是设计，只观察/注解的监听器必须委托。

**经验**：把"拦截"做成一等语义（有名字的 dispatch mode + 明确的不变式），而不是靠"在回调里改共享对象"的默契。

### 4. 闭合联合以 assertNever 收尾；可扩展联合有文档化的默认分支

类型层面：封闭 union 穷尽后 `assertNever`；merge-extensible union（如 `SessionEventMap`）允许未知类型落入文档化的 default。

**经验**：区分"这个集合我拥有"和"这个集合插件可以扩展"，在类型系统里强制执行两种不同的演进策略。

### 5. 包边界显式优于隐式

默认值必须是一个显式的 `resolve(request): Spec` 步骤，藏在 `run()` 里的 `?? default` 是违规。`dsh-shell` 的 request/spec 分离是模板。

**经验**：隐式默认值让"这次调用到底用了什么配置"变成考古问题；把解析提到边界上，日志和测试都能直接断言解析结果。

### 6. 插件里不许硬编码可调参数

部署相关的选择必须是经过校验的 `Config` 字段，可从 cordis.yml 改。`DEFAULT_*` 常量或测试钩子不算可配置性。协议常量、外部规范、安全不变量除外。

### 7. 配置错误要响亮地失败

能在加载期确定的错误就在加载期炸；否则在最早可判定点炸；**永不静默跳过缺失的引用**。

### 8. 信任同进程的 TypeScript 边界

不给静态接口已要求的值加运行时校验/兜底/敌意输入测试；校验只放在真正的边界上：parser/config、队列、模型/工具 JSON、持久化/文件、worker、进程、wire。

**经验**：防御性代码不是免费的——每一处运行时校验都是维护负担和潜在的掩盖点。把防御预算集中在不可信的边界。

### 9. 优先对称

平行值要对称；无法解释的不对称通常意味着漏了一个提取。

### 10. 测试描述行为，不描述正确性

改变过时行为时连同它的测试一起改，并在 PR 里解释为什么。

## 三、从 Agent Notes 看到的真实决策样本

### 样本 A：会话日志版本机制（已确认）

见 [long-term-memory.md](long-term-memory.md)。决策亮点：
- **拒绝 major/minor**："这一步是否可转换"这个比特位住在每步的 upgrader 上，预先编进数字形状是在承诺你不知道的事。
- **"拿不准就 bump"**：近似恒等的 upgrader 几乎免费，漏掉一次 bump 会让旧运行时静默读错。
- 每个被否的方案都记录了为什么（默认 ignorable 会反转失败模式；打开即迁移会把读变成破坏性写；按插件运行时注册已知类型会让同版本的可读性依赖组合……）。

### 样本 B：能力缝（已确认）

见 `.agents/notes/implemented/architecture/2026-06-13-capability-seams.md`。亮点：
- 明确命名了一个**陷阱**：Cordis 生态里有 `@cordisjs/plugin-capability`（权限/能力安全服务），和这里的"capability seam"（可替换实现）是两回事——**给容易混淆的概念划界，是决策记录的一部分**。
- 记录了不拆的条件（LLM 缝把 Definition 和 Consumer 折叠进一个包，因为它的 Consumer 是循环本身，不是可替换的 schema 面）。

### 样本 C：注入内容不加信封（已确认）

`.agents/notes/implemented/simplification/2026-07-20-unwrap-injected-content-envelopes.md`：投影层保持逐字透传，框架由生产方烘进 content。防止"回放视图"和"模型视图"因解释层而分叉。

## 四、决策记录的"反模式黑名单"（slop checklist 摘要）

`docs/AGENTS.md` 明确列出要在任何文档里猎杀的模式：同一规则多处陈述、叙事历史（"以前/现在/不再"）、实现状态标注（会腐烂）、手抄目录（有生成器时是冗余）、推理过程记录（保留结论，删掉推导路径）、强调通胀（处处粗体等于没有重点）、implemented 笔记里的 spec-speak（"should"、迁移计划——实现后的笔记描述现状）。

## 五、方法论总结（设计观察）

这个项目做决策的方式可以压缩成四条：

1. **决策要同时记录"放弃了什么"**——没有 Alternatives considered 的决策记录是负资产，因为它邀请重复诉讼。
2. **失败模式要选方向**——每个"忘了/错了会怎样"都明确选择：响亮拒绝 vs 静默降级，并且能说出为什么选这个方向。
3. **边界跟着变化速率走，抽象跟着真实消费者走**——不预防性拆分，不投机性抽象（"Require a current owner and need"）。
4. **凡是机械可检查的就做成门**——格式、链接、字数、类型粘贴漂移、双语配对、invariant 存在性，全部由 `verify-*` 脚本执行，不靠评审记忆。

## 证据位置

- 规则原文：`AGENTS.md`（根）与 `packages/AGENTS.md` 的 Conventions / 包规则。
- 决策样本：`.agents/notes/implemented/architecture/2026-06-13-capability-seams.md`、`.agents/notes/implemented/architecture/2026-08-10-session-log-version-mechanism.md`、`.agents/notes/implemented/simplification/2026-07-20-unwrap-injected-content-envelopes.md`。
- 反模式：`docs/AGENTS.md`（slop checklist）。
- Cordis 语义：`docs/cordis-primer.md`（dispatch modes、waterfall 语义）。
