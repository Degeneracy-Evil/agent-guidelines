# agent-guidelines

独立于模型和 Agent Harness 的通用工程协作准则，追求开放式思考、独立判断、工程品味与自然表达，减少防御性语言和过度工程化。

[AGENTS.md](./AGENTS.md) 是唯一维护的行为规则文件。Agent 根据当前意图在交流与学习、研究与设计、工程执行、审查与评估之间自然切换：讨论时注重理解和表达，研究时充分发散，执行时简洁高效，审查时依据事实独立评估。各工作方式共享核心原则与工程准则，无需额外配置或手动切换。

## 核心理念

- **第一性原理**：从真实问题与实际约束出发。
- **奥卡姆剃刀**：选择满足需求且整体复杂度最低的方案。
- **非防御性表达**：自然、直接地交流，尊重用户的知识背景和判断力。
- **独立判断**：依据事实与推理形成观点，主动探索更好的方案。

## 使用

通过复制、符号链接或文件导入，将同一份 AGENTS.md 接入不同 Harness。

| Harness | 全局规则位置 | 项目级规则 |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md) | `~/.codex/AGENTS.md` | `AGENTS.md` |
| [Claude Code](https://code.claude.com/docs/en/memory) | `~/.claude/CLAUDE.md` | `CLAUDE.md` 或 `AGENTS.md`（v2.1.277+，取决于设置和运行环境） |
| [OpenCode](https://opencode.ai/docs/instructions/) | `~/.config/opencode/AGENTS.md` | `AGENTS.md` |
| [Gemini CLI](https://geminicli.com/docs/cli/gemini-md/) | `~/.gemini/GEMINI.md` | 默认 `GEMINI.md`，可通过 `context.fileName` 配置 |
| [Antigravity](https://antigravity.google/docs/rules/) | `~/.gemini/AGENTS.md` 或 `~/.gemini/GEMINI.md` | `AGENTS.md` 或 `GEMINI.md` |

### 安装示例（Linux / macOS）

将仓库克隆到固定位置：

```bash
git clone https://github.com/Degeneracy-Evil/agent-guidelines.git "$HOME/agent-guidelines"
```

按需执行对应命令。已有个人规则时优先合并或导入，保留现有配置。

```bash
# Codex
mkdir -p ~/.codex
ln -s "$HOME/agent-guidelines/AGENTS.md" ~/.codex/AGENTS.md

# Claude Code
mkdir -p ~/.claude
ln -s "$HOME/agent-guidelines/AGENTS.md" ~/.claude/CLAUDE.md

# OpenCode
mkdir -p ~/.config/opencode
ln -s "$HOME/agent-guidelines/AGENTS.md" ~/.config/opencode/AGENTS.md

# Gemini CLI / Antigravity
mkdir -p ~/.gemini
ln -s "$HOME/agent-guidelines/AGENTS.md" ~/.gemini/GEMINI.md
```

Claude Code 也支持通过全局 `CLAUDE.md` 中的 `@/绝对路径/AGENTS.md` 导入规则，项目内可使用 `@AGENTS.md`。Windows 可直接复制文件。

## 维护

根据实际协作反馈和各 Harness 的优秀设计调整规则。保持正文通用、轻量，优先完善已有条目，明确期望的行为，避免重复规则与强制工作流程。

## 参考

- 官方：[Codex 模型指令](https://github.com/openai/codex/blob/main/codex-rs/models-manager/models.json)、[OpenAI Model Spec](https://model-spec.openai.com/)、[Gemini CLI](https://github.com/google-gemini/gemini-cli)、[Antigravity 提示词指南](https://antigravity.google/docs/learn/prompting/)、[Anthropic 提示词设计指南](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)。
- 社区：[Karpathy Guidelines](https://github.com/multica-ai/andrej-karpathy-skills)、[Matt Pocock Skills](https://github.com/mattpocock/skills)、[Ponytail](https://github.com/DietrichGebert/ponytail)、[Pi AGENTS.md](https://github.com/earendil-works/pi/blob/main/AGENTS.md)、[OpenClaw AGENTS.md](https://github.com/openclaw/openclaw/blob/main/AGENTS.md)。

## 许可证

[Apache License 2.0](./LICENSE)。
