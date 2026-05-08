---
name: session-end
description: Wrap up the current session — update project CLAUDE.md Last Session and vault Current-State.md. Invoke when the user says the session is ending, "we're done", "wrap up", or "log this session".
argument-hint: "[project-name] (optional — auto-detected from cwd)"
---

# Session End

Close out the session by updating two places. Detect project from cwd the same way vault-context does:

```
# Mirror the project detection list from vault-context/SKILL.md
# Pattern: if cwd contains `/projects/[your-project]` → project is `[your-project]`

- If cwd contains `/projects/my-app` → project is `my-app`
- If cwd contains `/projects/another-project` → project is `another-project`
```

Otherwise use `$ARGUMENTS` or ask.

## Step 1 — Write to project CLAUDE.md → `## Last Session`

Replace the existing `## Last Session` section content with:

```markdown
## Last Session

**[YYYY-MM-DD] — [one-line summary]**

### What changed
- [bullet list of files/features/fixes — be specific]

### Key decisions
- [only decisions that affect future work]

### Next steps
- [ ] [concrete, actionable items]
```

Keep it under 20 lines. Delete the previous session content — don't accumulate.

## Step 2 — Update vault Current-State.md

Path: `[vault-root]/Projects/[project]/Current-State.md`

Replace `[vault-root]` with your Obsidian vault path.

Overwrite **only these sections** (leave Status, Feature status, Architecture reference untouched):
- `## In progress` — what's now actively being worked on (or "Nothing — session complete")
- `## Blocking issues / known bugs` — add new ones found, remove resolved ones
- `## Immediate next steps` — replace with the same checklist from Step 1
- `## Key recent decisions` — prepend any new decisions from this session (keep last 3 max)
- Update `updated:` date in frontmatter

## Step 3 — Confirm

Tell the user:
> Session logged. Updated `CLAUDE.md ## Last Session` and vault `Current-State.md`.
> Next session: start with `/vault-context` to reload state.

---

> **MCP future:** Replace Write to vault with `obsidian_patch_content` targeting specific sections by heading.
