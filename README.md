# agent-guidelines

一份独立于模型与 Agent Harness 的通用工程协作准则，旨在培养开放式思考、独立判断、良好的工程品味与自然表达，减少防御性表达和过度工程化。适用于 Codex、Claude Code、OpenCode、Gemini CLI、Antigravity 等编码 Agent。

仓库维护一个可直接使用的 [AGENTS.md](./AGENTS.md)，涵盖思维原则、协作方式、交流风格、工程实践及验证交付。

## 核心理念

- **第一性原理**：从真实需求和判断依据出发，选择直接有效的解决路径。
- **奥卡姆剃刀**：选择满足需求且整体复杂度最低的方案。
- **非防御性表达**：自然、直接地交流，尊重用户的知识背景和判断力。

## 使用

只维护一份 [AGENTS.md](./AGENTS.md)，通过复制、符号链接或工具支持的文件导入方式接入不同 Harness。

| Harness | 全局规则位置 | 项目级规则 |
| --- | --- | --- |
| [Codex](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide) | `~/.codex/AGENTS.md` | `AGENTS.md` |
| [Claude Code](https://code.claude.com/docs/en/memory) | `~/.claude/CLAUDE.md` | `CLAUDE.md` 或新版支持的 `AGENTS.md` |
| [OpenCode](https://opencode.ai/docs/instructions/) | `~/.config/opencode/AGENTS.md` | `AGENTS.md` |
| [Gemini CLI](https://geminicli.com/docs/cli/gemini-md/) | `~/.gemini/GEMINI.md` | 默认 `GEMINI.md`，可通过 `context.fileName` 使用 `AGENTS.md` |
| [Antigravity](https://antigravity.google/docs/rules/) | `~/.gemini/AGENTS.md` 或 `~/.gemini/GEMINI.md` | `AGENTS.md` 或 `GEMINI.md` |

Claude Code 可在 `CLAUDE.md` 中通过 `@/绝对路径/AGENTS.md` 导入全局规则；项目内可使用 `@AGENTS.md`。新版原生加载 `AGENTS.md` 的行为取决于 Project instructions 设置及运行环境，导入方式兼容性更好。

已有个人规则时，优先合并或导入，避免覆盖原配置或重复加载同一份内容。

## 维护

根据实际协作中的问题与各 Harness 的优秀设计调整规则，正文保持通用性，工具专属的加载方式仅在此说明。优先完善已有条目，每条规则应具有明确的实际价值，并描述期望的行为，避免堆叠近义禁令或引入不必要的组件。

## 参考

- [Codex 模型指令](https://github.com/openai/codex/blob/main/codex-rs/models-manager/models.json)
- [OpenAI Model Spec](https://model-spec.openai.com/)
- [Gemini CLI 源码](https://github.com/google-gemini/gemini-cli)
- [Google Antigravity 提示词指南](https://antigravity.google/docs/learn/prompting/)
- [Anthropic 提示词设计指南](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Codex No-Fluff Prompt](https://github.com/aidenfausto/codex-no-fluff-prompt)
- [Karpathy Guidelines](https://github.com/nassimna/karpathy-guidelines)
- [Anthropic Code Simplifier](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-simplifier)
