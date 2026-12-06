# agent-guidelines

A model- and harness-agnostic guide to engineering collaboration, emphasizing creative thinking, independent judgment, sound engineering taste, and natural communication while reducing defensive language and overengineering.

[AGENTS.md](./AGENTS.md) is the single source of truth for the guidelines. Agents adapt naturally to four working styles: discussion and learning, research and design, engineering and execution, and review and evaluation. These styles share the same core principles and engineering practices, with no additional configuration or manual mode switching.

## Core Principles

- **First Principles:** Start from the real problem and actual constraints.
- **Occam's Razor:** Choose the solution that meets the requirements with the lowest overall complexity.
- **Non-defensive Communication:** Communicate naturally and directly, respecting the user's knowledge and judgment.
- **Independent Judgment:** Form conclusions through evidence and reasoning, and explore better approaches.

## Usage

Use the same AGENTS.md across different harnesses by copying it, creating a symbolic link, or importing it.

| Harness | Global instructions | Project instructions |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md) | `~/.codex/AGENTS.md` | `AGENTS.md` |
| [Claude Code](https://code.claude.com/docs/en/memory) | `~/.claude/CLAUDE.md` | `CLAUDE.md` or `AGENTS.md` (v2.1.277+, depending on settings and runtime environment) |
| [OpenCode](https://opencode.ai/docs/instructions/) | `~/.config/opencode/AGENTS.md` | `AGENTS.md` |
| [Gemini CLI](https://geminicli.com/docs/cli/gemini-md/) | `~/.gemini/GEMINI.md` | `GEMINI.md` by default; configurable via `context.fileName` |
| [Antigravity](https://antigravity.google/docs/rules/) | `~/.gemini/AGENTS.md` or `~/.gemini/GEMINI.md` | `AGENTS.md` or `GEMINI.md` |

### Installation (Linux / macOS)

Clone the repository to a permanent location:

```bash
git clone https://github.com/Degeneracy-Evil/agent-guidelines.git "$HOME/agent-guidelines"
```

Run the commands for your preferred harness. If you already have personal instructions, merge or import the guidelines to preserve your existing configuration.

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

Claude Code also supports importing the guidelines from a global `CLAUDE.md` with `@/absolute/path/AGENTS.md`, or from a project-level `CLAUDE.md` with `@AGENTS.md`. On Windows, you can copy the file directly.

## Maintenance

Refine the guidelines based on real collaboration experience and useful ideas from different harnesses. Keep the instructions lightweight and portable, improve existing rules first, and describe the desired behavior clearly. Avoid redundant rules and mandatory workflows.

## References

- Official: [Codex model instructions](https://github.com/openai/codex/blob/main/codex-rs/models-manager/models.json), [OpenAI Model Spec](https://model-spec.openai.com/), [Gemini CLI](https://github.com/google-gemini/gemini-cli), [Antigravity prompting guide](https://antigravity.google/docs/learn/prompting/), [Anthropic prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices).
- Community: [Karpathy Guidelines](https://github.com/multica-ai/andrej-karpathy-skills), [Matt Pocock Skills](https://github.com/mattpocock/skills), [Ponytail](https://github.com/DietrichGebert/ponytail), [Pi AGENTS.md](https://github.com/earendil-works/pi/blob/main/AGENTS.md), [OpenClaw AGENTS.md](https://github.com/openclaw/openclaw/blob/main/AGENTS.md).

## License

[Apache License 2.0](./LICENSE).
