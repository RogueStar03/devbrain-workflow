# Claude Second Brain

A second-brain workflow for Claude Code — persistent project context, structured session logging, and multi-platform content publishing, all driven by skills and an Obsidian vault.

## What it is

Three layers that work together:

```
Obsidian vault          ← durable project state (survives memory resets)
~/.claude/ config       ← global preferences, rules, skills
[project]/CLAUDE.md     ← per-project stack, hard rules, last session
```

Claude reads from all three layers at session start. At session end it writes back. No manual context-pasting between sessions.

## Skills included

| Skill | What it does |
|-------|-------------|
| `/vault-context` | Loads current project state from vault at session start |
| `/session-end` | Updates CLAUDE.md + vault Current-State.md at session end |
| `/new-project` | Bootstraps vault notes + project files for a new project |
| `/share` | Captures media, writes multi-platform drafts (LinkedIn/Instagram/Twitter/GitHub) |

## Prerequisites

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) installed
- [Obsidian](https://obsidian.md/) with a vault at your chosen path

## Setup

### 1. Clone this repo

```bash
git clone https://github.com/[your-username]/claude-second-brain.git
```

### 2. Set your vault path

Find every `[vault-root]` placeholder in the files and replace it with your actual Obsidian vault path, e.g. `~/vaults/MyBrain` or `/path/to/your/vault`.

Files to update:
- `global-claude/rules/project-structure.md`
- `skills/vault-context/SKILL.md`
- `skills/session-end/SKILL.md`
- `skills/new-project/SKILL.md`
- `project-template/CLAUDE.md`

Quick replace:
```bash
find . -type f -name "*.md" -exec sed -i 's|\[vault-root\]|/your/vault/path|g' {} +
```

### 3. Copy global config to `~/.claude/`

```bash
cp global-claude/CLAUDE.md ~/.claude/CLAUDE.md
cp global-claude/rules/*.md ~/.claude/rules/
cp -r skills/vault-context ~/.claude/skills/
cp -r skills/session-end ~/.claude/skills/
cp -r skills/new-project ~/.claude/skills/
cp skills/share/SKILL.md ~/.claude/skills/share.md
```

### 4. Set up the vault

Copy the templates into your Obsidian vault:

```bash
cp vault-templates/HOME.md [vault-root]/HOME.md
cp vault-templates/Global/*.md "[vault-root]/Global/"
cp "vault-templates/Templates/Session-Note.md" "[vault-root]/Templates/"
```

Edit `HOME.md` to replace the placeholder project rows with your real projects.

### 5. Register your projects

Open `~/.claude/skills/vault-context/SKILL.md` and `~/.claude/skills/session-end/SKILL.md`.
Add a detection line for each of your projects:

```
- If cwd contains `/projects/my-app` → project is `my-app`
```

### 6. Bootstrap a new project (optional)

From inside any project directory, run:
```
/new-project my-app
```

This creates the vault notes and project `CLAUDE.md` automatically.

---

## The session loop

```
Session start  → /vault-context    → Claude reads current state in <15 lines
During session → work normally      → Claude uses project context automatically
Session end    → /session-end      → Claude updates CLAUDE.md + vault
```

---

## The `/share` skill

When you've built something worth sharing, run:
```
/share "built the auth flow with JWT refresh tokens"
```

Claude will:
1. Read project context from CLAUDE.md + git log
2. Capture screenshots/video/code as needed
3. Process media to platform-correct dimensions
4. Write a `draft.md` with posts for LinkedIn, Instagram, Twitter/X, and GitHub
5. Post to GitHub automatically (via `gh` CLI); provide copy-paste drafts for others

Requires: media processing scripts at `[media-scripts-path]` (see `skills/share/SKILL.md`).

---

## Customization

### Per-project tone for `/share`
Create `.claude/skills/share-config.md` in any project to override global defaults (tone, hashtags, dev URL).

### Per-project rules
Add always-on context to `[project]/.claude/rules/` — file maps, API constraints, schema rules.

### Per-project feature skills
Add on-demand context to `[project]/.claude/skills/` when a feature area becomes complex enough.

---

## What's not in this repo

- Personal vault notes (`Current-State.md`, `Architecture.md`, `User-Profile.md`)
- `~/.claude/settings.json` (contains personal paths and MCP config)
- Media processing scripts (set up your own at `[media-scripts-path]` — see `skills/share/SKILL.md` for the expected script interface)
