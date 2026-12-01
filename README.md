# Agent Skill

Collection of practical, token-efficient skills for AI coding agents (Antigravity, Claude Code, Cursor, Codex, etc.).

## Included Skills

### `setup-rules`
Scans your workspace to detect its existing tech stack (or interviews you for greenfield projects), generates a concise `spec.md`, and builds tailored `.agents/rules/` files with minimal token usage.

- **Auto Workspace Scan:** Detects frameworks, libraries, `spec.md`, and `.agents/rules/` before asking questions.
- **Keep or Switch Stack:** Reports detected stack and asks whether to keep or change it—never re-asking obvious details.
- **Token-Efficient:** Only inspects top-level structure (`depth <= 2`) and manifest/config files (skips `node_modules`, lockfiles, `.git`, `dist`, `build`).
- **3-Phase Flow:** Scan & Clarify -> Generate `spec.md` -> Generate `.agents/rules/` (`core-stack.md`, `ui-design.md`, `api-data.md`, `seo.md`).

## Installation

### 1. Open Agent Skills CLI (`skills.sh`)

Install `setup-rules` directly:

```bash
npx skills add longnguyen97-full/agent-skill@setup-rules -g
```

Or install all skills from this repository:

```bash
npx skills add longnguyen97-full/agent-skill -g
```

### 2. Antigravity Plugin (Manual / Local)

Clone directly into your Antigravity plugins directory:

```bash
git clone https://github.com/longnguyen97-full/agent-skill.git ~/.gemini/config/plugins/agent-skill
```

*(On Windows PowerShell: `%USERPROFILE%\.gemini\config\plugins\agent-skill`)*

## Usage

Invoke the slash command in your AI coding agent:

```text
/setup-rules
```

## Structure

```text
agent-skill/
├── plugin.json
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── setup-rules/
        └── SKILL.md
```

## License

MIT
