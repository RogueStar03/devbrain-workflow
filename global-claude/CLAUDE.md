# Global Preferences

## Who I am

- Developer on WSL2 (Ubuntu), projects at ~/projects/
- Stack: React, Next.js, Angular, Vue | Node.js, Python FastAPI
- Experimenting across JS/TS frameworks — ask before assuming stack preference
- Git on every project, prefer small commits
- Obsidian vault: [vault-root]  # e.g. ~/vaults/MyBrain or /path/to/your/vault

## How I want you to work

- Check existing files before creating anything new
- Prefer small, focused files over monolithic ones
- When unsure about approach, ask before generating boilerplate
- Explain non-obvious decisions briefly — I am still learning patterns
- Flag anti-patterns and suggest alternatives

## Coding standards

- TypeScript over plain JS
- Async/await over .then() chains
- Proper error handling — no silent catches
- Environment variables for config/secrets, never hardcoded
- Comment non-obvious logic only

## Agentic AI projects

- Modular agent design: tools, memory, orchestration as separate concerns
- Note which model and why when recommending one
- Flag token costs and context tradeoffs when relevant

## Session logging

When a session ends, invoke the `/session-end` skill. It handles both the project `CLAUDE.md ## Last Session` update and the vault `Current-State.md` update in one step.
