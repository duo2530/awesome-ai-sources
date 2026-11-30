# Agent评测

[← 标签](README.md)

检索方向：题集、可执行判据、变异测试、评分器验证、基线和留出条件。

- [R0011：AI Coding 深水区](../resources/R0011/README.md)：作者结合失败复盘讨论这些问题，具体产品结论未经本库独立核验。

相关问题：[查看材料与阅读建议](../problems/AI测试是否真能查错.md)


- [R0012：AI-native SDLC playbook](../resources/R0012/README.md)：对模型、技能、提示词和 hooks 的变化运行回归任务。

- [R0020：awesome-qa-skills](../resources/R0020/README.md)：同时评价结果和过程轨迹，记录版本、终止分类与重复结果，不把单次成功当可靠性。

- [R0031：How the Claude Code team does code review](../resources/R0031/README.md)：用事故 PR 集合给评审器打分，任何提示词、工具或模型改动都要重跑；同时用人类对评论的反应衡量噪声。

- [R0033：How the Claude Code team thinks about verification](../resources/R0033/README.md)：用 revert、maintainer 拒绝与干净子集给 reviewer 打分，分别统计原始、验证后与最终召回。

- [R0038：Agent 知识库（淘宝直播互动团队）](../resources/R0038/README.md)：端到端生码测评与需求路由测评；基线是团队既有 RAG，样本与原始得分未公开。