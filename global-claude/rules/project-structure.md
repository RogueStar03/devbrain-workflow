# Project Structure Standard

Every project follows this pattern. Claude should expect these files to exist and use them.

## Per-project files

| File | Purpose |
|------|---------|
| `[project]/CLAUDE.md` | Thin startup context — stack, hard rules, vault pointer, last session |
| `[project]/.claudeignore` | Exclude build output, node_modules, generated files |
| `[project]/.claude/rules/` | Always-on rules for this project (file maps, command tables) |
| `[project]/.claude/skills/` | On-demand context for specific feature areas |

## Vault structure

Vault root: `[vault-root]`  <!-- set this to your Obsidian vault path, e.g. ~/vaults/MyBrain -->

| Vault path | Purpose |
|------------|---------|
| `HOME.md` | Index of all projects — start here |
| `Projects/[name]/Current-State.md` | Living "what's true now" — updated every session end |
| `Projects/[name]/Architecture.md` | System design, tech decisions, file map |
| `Global/Tech Stack.md` | Stack decision heuristics across all projects |
| `Global/Coding Standards.md` | Rules applied everywhere |
| `Templates/Session Note.md` | Standard session note format |

## Global skills (available in all projects)

| Skill | When to use |
|-------|-------------|
| `/vault-context` | Session start — loads Current-State.md for active project |
| `/session-end` | Session end — updates CLAUDE.md Last Session + vault Current-State.md |
| `/new-project` | Bootstrapping a new project — creates all standard files |

## The session loop

```
Session start  → /vault-context         → get oriented in <15 lines
During session → feature skills          → load context on demand
Session end    → /session-end           → log to CLAUDE.md + vault
```

## Adding a new project

Run `/new-project [name]` — it creates all required files and registers the project in HOME.md.
Do NOT manually create files for a new project; use the skill so structure stays consistent.
