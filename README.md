# agent-guidelines

一份面向 Codex 等编码 Agent 的通用行为准则，旨在改善人机协作、减少防御性表达和过度工程化，让 Agent 专注于实际需求、独立判断与高质量实现。

仓库维护一个可直接使用的 [AGENTS.md](./AGENTS.md)，涵盖思维原则、协作方式、交流风格、工程实践及验证交付。

## 核心理念

- **第一性原理**：从真实需求和判断依据出发，选择直接有效的解决路径。
- **奥卡姆剃刀**：选择满足需求且整体复杂度最低的方案。
- **非防御性表达**：自然、直接地交流，尊重用户的知识背景和判断力。

## 使用

在 Codex 中，将 [AGENTS.md](./AGENTS.md) 放到对应位置：

- **全局生效**：`~/.codex/AGENTS.md`。
- **仅当前项目生效**：项目根目录的 `AGENTS.md`。

也可以复制其中的规则到其他支持自定义指令的编码 Agent。

## 维护

根据实际协作中的问题和上游指令的变化调整规则。优先完善已有条目，每条规则应具有明确的实际价值，并描述期望的行为，避免堆叠近义禁令或引入不必要的组件。

## 参考

- [Codex 模型指令](https://github.com/openai/codex/blob/main/codex-rs/models-manager/models.json)
- [OpenAI Model Spec](https://model-spec.openai.com/)
- [Codex No-Fluff Prompt](https://github.com/aidenfausto/codex-no-fluff-prompt)
- [Karpathy Guidelines](https://github.com/nassimna/karpathy-guidelines)
- [Anthropic Code Simplifier](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-simplifier)
