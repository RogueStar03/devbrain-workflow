# Tech Stack

> See also: [[Coding Standards]]

## Primary
- **Flutter/Dart** — cross-platform UI (mobile, web, desktop)
- **Node.js / TypeScript** — backend APIs, serverless functions
- **Python / FastAPI** — AI/ML services, data pipelines
- **Next.js / React** — web apps when Flutter web isn't the right fit

## AI & ML
- **Claude API (Anthropic)** — primary LLM for agentic workflows, RAG, chat
- **OpenAI API** — embeddings (text-embedding-3-small), fallback LLM
- **LangChain / LangGraph** — orchestration for multi-step agents
- **ChromaDB / Pinecone** — vector stores for retrieval
- **Hugging Face Transformers** — local models, fine-tuning experiments

## Data & Backend
- **Firebase** — auth, Firestore, hosting for Flutter projects
- **Supabase** — Postgres + auth when relational data matters
- **PostgreSQL** — production DB behind FastAPI services
- **Redis** — caching, pub/sub, rate limiting

## DevOps & Infra (WSL2)
- **Docker** — containerized services, local dev parity
- **GitHub Actions** — CI/CD for all repos
- **Vercel** — Next.js deployments
- **Firebase Hosting / Cloud Run** — Flutter web & API hosting

## Tools & DX
- **VS Code** + Flutter/Dart extensions, Claude Code CLI
- **Git** — small atomic commits, conventional commit messages
- **Obsidian** — knowledge base (this vault)
- **Postman / Thunder Client** — API testing
- **WSL2 Ubuntu** — primary dev environment

## Decision Heuristics
| Need | Default choice | When to reconsider |
|---|---|---|
| Cross-platform app | Flutter | Heavy browser APIs needed → Next.js |
| REST API | FastAPI | Real-time/WebSocket heavy → Node.js |
| LLM integration | Claude API | Need embeddings → OpenAI, local → HF |
| Database | Firestore | Complex relations → Postgres/Supabase |
| Hosting | Firebase/Vercel | GPU workloads → Cloud Run / Railway |
