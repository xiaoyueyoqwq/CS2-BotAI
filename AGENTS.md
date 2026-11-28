# CS2-BotAI（本地 fork 工作树）— 项目笔记

- `origin` = `xiaoyueyoqwq/CS2-BotAI`（唯一 push 目标）；`upstream` = `ed0ard/CS2-BotAI`（只读同步，push URL 已禁用）。
- 线上服务器部署的权威构建源是本仓分支 `fork/v1.9.1-module-toggles`，不是 `CS2-Bot-Improver` 树内旧快照。
- fork 的核心补丁是恢复 `BotAIConfig` / `BotAIPatchCategories` 模块开关；上游 v1.9.1 官方件无条件应用全部 memory patch，会忽略线上 `BotAI.json`。
- `ReloadCheck_LowerAmmoThreshold` 在 fork 中归入 `CombatForce`：它不是原始 casual-awareness 分支已有 patch，但语义上会强化持续交火能力。
- 保持与上游 diff 小且自含；若上游未来接受模块化设计，优先回到上游实现。
