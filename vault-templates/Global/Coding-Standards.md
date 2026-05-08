# Coding Standards

## Dart / Flutter
- **Null safety** — always; avoid `!` operator, prefer `??` and null-aware patterns
- **State management** — Riverpod (preferred) or Bloc; no raw setState in production
- **Project structure** — feature-first: `lib/features/<name>/{data,domain,presentation}/`
- **Naming** — `snake_case` files, `PascalCase` classes, `camelCase` variables
- **Widgets** — small, single-responsibility; extract when > ~80 lines
- **Async** — `async/await`, never bare `.then()`; handle errors with try/catch
- **Models** — use `freezed` + `json_serializable` for immutable data classes
- **Testing** — widget tests for UI, unit tests for logic, integration for critical flows

## TypeScript / Node.js
- **Strict mode** — `strict: true` in tsconfig, no `any` unless truly unavoidable
- **Async/await** — over `.then()` chains; proper error handling, no silent catches
- **Imports** — named exports; barrel files only at feature boundaries
- **API responses** — consistent shape: `{ data, error, meta }`

## Python / FastAPI
- **Type hints** — everywhere; use Pydantic models for request/response
- **Async** — async endpoints by default; sync only for CPU-bound work
- **Structure** — `app/{routers,models,services,core}/`
- **Deps** — `pyproject.toml` + `uv` for dependency management

## Universal Rules
- **No hardcoded secrets** — `.env` files, never committed (`.gitignore`)
- **Comments** — only for *why*, never *what*; code should be self-documenting
- **Error handling** — fail loudly in dev, gracefully in prod; log context
- **Git** — small focused commits, conventional messages (`feat:`, `fix:`, `chore:`)
- **PRs** — one concern per PR; description explains *why*, not just *what*
- **Dependencies** — pin versions; audit before adding; prefer stdlib when close enough

## AI-Specific Standards
- **Prompt templates** — version-controlled, separate from code logic
- **LLM calls** — always set `max_tokens`, `temperature`; log input/output in dev
- **Streaming** — use streaming responses for any user-facing LLM output
- **Cost awareness** — cache repeated queries; use smaller models for classification/routing
- **Guardrails** — validate LLM output before acting on it; never trust raw JSON from models
