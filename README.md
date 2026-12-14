# emojish

A lightweight AI agent skill (compatible with **Hermes Agent**, **Claude Code**, **OpenClaw**, and **Codex**) that translates any sentence or dialogue into pure emojis while preserving meaning, tone, and intent.

## Usage

Invoke `/emojish` followed by your text:

```text
/emojish Have you moved house yet? Is it nice to live in? How does it feel?
```

Example output:

```text
🚚📦➡️🏠❓ 🏡👍👎❓ 🤔💭😊❓
```

## Installation

### Option 1: One-Line Agent Prompt (Hermes)
Tell your Hermes Agent:
```text
Install this skill from https://raw.githubusercontent.com/rickietoo/emojish/main/SKILL.md
```

### Option 2: Terminal (Manual)
```bash
mkdir -p ~/.hermes/skills/emojish
curl -fsSL https://raw.githubusercontent.com/rickietoo/emojish/main/SKILL.md -o ~/.hermes/skills/emojish/SKILL.md
```
Then run `/reload-skills` (or start a new session) in Hermes.

## License

MIT

![emojish intro](./intro.png)