# agent-guidelines

一份独立于模型和 Agent Harness 的通用工程协作准则，追求开放式思考、独立判断、工程品味与自然表达，减少防御性语言和过度工程化。

[AGENTS.md](./AGENTS.md) 是唯一维护的行为规则文件。

## 核心理念

- **第一性原理**：从真实需求和判断依据出发。
- **奥卡姆剃刀**：选择满足需求且整体复杂度最低的方案。
- **非防御性表达**：自然、直接地交流，尊重用户的知识背景和判断力。
- **独立判断**：依据事实与推理形成观点，主动探索更好的方案。

## 使用

通过复制、符号链接或文件导入方式，将同一份 AGENTS.md 接入不同 Harness。

| Harness | 全局规则位置 | 项目级规则 |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md) | `~/.codex/AGENTS.md` | `AGENTS.md` |
| [Claude Code](https://code.claude.com/docs/en/memory) | `~/.claude/CLAUDE.md` | `CLAUDE.md` 或 `AGENTS.md`（v2.1.277+） |
| [OpenCode](https://opencode.ai/docs/instructions/) | `~/.config/opencode/AGENTS.md` | `AGENTS.md` |
| [Gemini CLI](https://geminicli.com/docs/cli/gemini-md/) | `~/.gemini/GEMINI.md` | 默认 `GEMINI.md`，可通过 `context.fileName` 配置 |
| [Antigravity](https://antigravity.google/docs/rules/) | `~/.gemini/AGENTS.md` 或 `~/.gemini/GEMINI.md` | `AGENTS.md` 或 `GEMINI.md` |

### 安装示例（Linux / macOS）

将仓库克隆到固定位置，然后按需执行对应的链接命令：

```bash
git clone https://github.com/Degeneracy-Evil/agent-guidelines.git "$HOME/agent-guidelines"

mkdir -p ~/.codex ~/.claude ~/.config/opencode ~/.gemini
ln -s "$HOME/agent-guidelines/AGENTS.md" ~/.codex/AGENTS.md
ln -s "$HOME/agent-guidelines/AGENTS.md" ~/.claude/CLAUDE.md
ln -s "$HOME/agent-guidelines/AGENTS.md" ~/.config/opencode/AGENTS.md
ln -s "$HOME/agent-guidelines/AGENTS.md" ~/.gemini/GEMINI.md
```

最后一条同时适用于默认配置的 Gemini CLI 和 Antigravity。已有规则文件时，将内容合并或通过导入引用，保留现有配置。Windows 可直接复制文件。

Claude Code 也支持在全局 `CLAUDE.md` 中使用 `@/绝对路径/AGENTS.md` 导入规则；项目内可使用 `@AGENTS.md`。直接读取项目级 AGENTS.md 取决于 Project instructions 设置和运行环境。

## 维护

根据实际协作中的问题和各 Harness 的优秀设计调整规则，保持正文通用、精简。优先完善已有条目，明确期望的行为，避免堆叠近义禁令。

## 参考

- [Codex 模型指令](https://github.com/openai/codex/blob/main/codex-rs/models-manager/models.json)
- [OpenAI Model Spec](https://model-spec.openai.com/)
- [Gemini CLI 源码](https://github.com/google-gemini/gemini-cli)
- [Google Antigravity 提示词指南](https://antigravity.google/docs/learn/prompting/)
- [Anthropic 提示词设计指南](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)
- [Karpathy Guidelines](https://github.com/nassimna/karpathy-guidelines)

## 许可证

[Apache License 2.0](./LICENSE)。
