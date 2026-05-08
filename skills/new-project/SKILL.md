---
name: new-project
description: Bootstrap a new project with the full second-brain setup — vault notes, project CLAUDE.md, skills, and .claudeignore. Run this at the start of any new project.
argument-hint: "[project-name]"
---

# New Project Bootstrap

Set up the full standard structure for a new project. Use `$ARGUMENTS` as the project name (e.g. `my-app`). If not provided, ask for it.

You will need to ask the user for:
1. **Project name** (if not given as argument) — used for vault folder and CLAUDE.md title
2. **One-line description** — what this project does
3. **Stack** — framework, language, DB, hosting (just a quick list)
4. **Project path** — e.g. `~/projects/my-app`
5. **Any hard rules** — constraints Claude must always follow (e.g. "never modify cv.md", "RLS enforced")

Then create all of the following:

---

## Files to create

### 1. Vault — Current-State.md
Path: `[vault-root]/Projects/[project-name]/Current-State.md`

```markdown
---
type: current-state
project: [project-name]
updated: [today]
---

# [Project Name] — Current State

## Status
[description] — just started.

## Feature status
| Feature | Status |
|---------|--------|
| Initial setup | ✅ Done |

## In progress
Setting up project structure.

## Blocking issues / known bugs
None yet.

## Immediate next steps
- [ ] Define core features
- [ ] Set up dev environment

## Key recent decisions
- Project created [today]
```

### 2. Vault — Architecture.md
Path: `[vault-root]/Projects/[project-name]/Architecture.md`

```markdown
# [Project Name] — Architecture

> Current project state: [[Current-State]] | Standards: [[../../Global/Tech Stack|Tech Stack]] · [[../../Global/Coding Standards|Coding Standards]]

## Overview
[description]

## Tech Stack
| Layer | Choice |
|-------|--------|
[fill from user input]

## Key Architectural Decisions
[fill as project evolves]

## App Structure
[fill as project evolves]
```

### 3. Project — CLAUDE.md
Path: `[project-path]/CLAUDE.md`

```markdown
# [Project Name]

[description]

## Vault context
For current project state, read:
`[vault-root]/Projects/[project-name]/Current-State.md`

## Stack
| Layer | Choice |
|-------|--------|
[fill from user input]

## Hard rules
[fill from user input — or "None defined yet" if none given]

## Last Session
<!-- Claude writes here at session end -->
```

### 4. Project — .claudeignore
Path: `[project-path]/.claudeignore`

Standard ignores based on stack. Always include:
```
node_modules/
.git/
```
Add `.next/` for Next.js, `dist/` for bundled projects, `output/` for generated files, etc.

### 5. Vault — HOME.md update
Add the new project to the Active projects table in `[vault-root]/HOME.md`:
```
| [[project-name]] | [description] | Active | [[Projects/project-name/Current-State]] |
```

### 6. Register in vault-context
Add a cwd detection line to `~/.claude/skills/vault-context/SKILL.md` and `~/.claude/skills/session-end/SKILL.md`:
```
- If cwd contains `/projects/[project-name]` → project is `[project-name]`
```

---

## After creating files

Tell the user:

> Project **[name]** bootstrapped. Files created:
> - Vault: `Projects/[name]/Current-State.md` + `Architecture.md`
> - Project: `CLAUDE.md` + `.claudeignore`
> - HOME.md updated
> - vault-context + session-end updated with new project detection
>
> **Next:** Create feature-specific skills in `[project-path]/.claude/skills/` as complexity grows.
> Use `/vault-context` at session start, `/session-end` to close out.

---

> **Skill stubs note:** Do NOT create feature skills upfront. Add them when a feature area becomes complex enough to warrant its own context (tracker schema, API rules, engine constraints, etc.).
> **MCP future:** Replace vault file writes with `obsidian_patch_content` + `obsidian_append_content`.
