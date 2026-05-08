---
name: vault-context
description: Load the current state of the active project from the vault. Auto-invoke when starting a session, asked "where were we?", or asked about project status. No argument needed — detects project from working directory.
argument-hint: "[project-name] (optional — auto-detected from cwd)"
---

# Vault Context

## Step 1 — Detect project

Determine the project name from the current working directory:

```
# Add your own project paths here — one line per project
# Pattern: if cwd contains `/projects/[your-project]` → project is `[your-project]`

- If cwd contains `/projects/my-app` → project is `my-app`
- If cwd contains `/projects/another-project` → project is `another-project`
```

- If `$ARGUMENTS` is provided, use that as the project name instead
- If cwd is not a known project and no argument given, ask: "Which project? (enter the project name)"

## Step 2 — Read current state

Read the file:
```
[vault-root]/Projects/[project-name]/Current-State.md
```

Replace `[vault-root]` with your Obsidian vault path (set it once in `~/.claude/rules/project-structure.md`).

## Step 3 — Brief the user

From the file, provide a concise briefing (under 15 lines):
1. **Status** — what the project is and where it stands
2. **In progress** — what's currently being worked on
3. **Blockers** — any known issues
4. **Next steps** — the immediate checklist

Then ask: "What do you want to work on today?"

---

> **Adding a new project?** Register it in HOME.md and add its cwd detection line above.
> **MCP future:** Replace Read with `obsidian_get_file_contents` for `Projects/[name]/Current-State.md`
