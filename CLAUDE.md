# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A full-stack agentic RAG (Retrieval-Augmented Generation) app: upload PDFs, they get chunked and embedded into Pinecone, and a LangChain agent answers questions by deciding when to search that knowledge base.

- `server/` — Express API (Node, ESM, `"type": "module"`)
- `client/` — React 19 + Vite frontend

Note: `client/client/` is a stray nested directory with its own `package.json`/`package-lock.json` — not part of the real app; don't confuse it with `client/`.

## Commands

Run from the repo root unless noted.

```bash
npm run install:all     # installs root + server + client (server/client use --legacy-peer-deps)
npm run dev              # runs server (port 3001) and client (port 5173) concurrently
npm run dev:server       # server only
npm run dev:client       # client only
npm run lint              # lint:fix + format for both server and client
```

Per-package (run inside `server/` or `client/`):

```bash
npm run lint         # eslint .
npm run lint:fix     # eslint . --fix
npm run format       # prettier --write
npm run format:check # prettier --check
```

There is no test suite in this repo currently.

Prettier config (both packages): double-quote off (`singleQuote: false`), semicolons on, 2-space tabs, 100 print width.

## Architecture

### Request flow

1. Client (`client/src/App.jsx`) POSTs to `http://localhost:3001/api/chat` with `{ message, sessionId }`, or uploads a PDF to `/api/ingest` as multipart form data.
2. `server/index.js` is the only HTTP entrypoint — it wires up CORS, JSON body parsing, and Multer (PDF-only, 25MB limit, files land in the OS tmpdir and are deleted after ingestion).
3. `/api/chat` calls `runAgent()` in `server/agent.js`, which builds a fresh LangChain ReAct agent (`createAgent`) per request, backed by a module-level `MemorySaver` checkpointer keyed on `sessionId` (`thread_id`) so conversation history persists across requests without a database.
4. The agent has one tool, `searchKnowledgeBase` (`server/tools.js`), which it decides to invoke or not — this is the "agentic" part, not a fixed RAG pipeline.
5. `/api/ingest` calls `ingestData()` in `server/ingest.js` directly (synchronous request/response — no job queue).

### Vector store / embeddings

- Pinecone is the only vector DB, accessed via `@langchain/pinecone` + `@pinecone-database/pinecone`.
- Embedding model is `llama-text-embed-v2` (Pinecone-hosted). **This must match between `ingest.js` and `tools.js`** — they are two separate `PineconeEmbeddings` instantiations that must stay in sync, since Pinecone infers vector dimension from the index and mismatched embedding models will silently degrade retrieval.
- `tools.js` lazily initializes and caches the vector store in a module-level singleton (`getVectorStore`), reused across requests within the same server process.
- Ingestion chunking: `RecursiveCharacterTextSplitter` at 1000 chars / 200 overlap, upserted in batches of 96 documents.
- Retrieval: top-10 similarity search, chunks joined with `\n\n---\n\n` and returned as a single tool-result string.

### LLM provider (in flux)

The `open-router` branch is mid-migration from OpenAI to OpenRouter:
- `server/agent.js` already uses `ChatOpenRouter` from `@langchain/openrouter` (model `"auto"`).
- `server/.env.example` and `README.md` still reference `OPENAI_API_KEY` and describe OpenAI GPT-4o — these are stale and need updating to the OpenRouter equivalent (`@langchain/openrouter` reads its API key from the environment; check its docs for the exact env var name, e.g. `OPENROUTER_API_KEY`) if you're working on this migration.
- LangSmith tracing is wired via env vars only (`LANGSMITH_TRACING`, `LANGSMITH_ENDPOINT`, `LANGSMITH_API_KEY`, `LANGSMITH_PROJECT`) — no code-level integration to maintain beyond having them set.

### Frontend

- Single-component app (`client/src/App.jsx`) — no router, no state management library, just `useState`/`useRef`.
- Chat and upload are independent panels in the same view; `sessionId` is currently never sent from the client (defaults to `"default"` server-side), so conversation memory is effectively global, not per-browser-session.
- API base URL is hardcoded to `http://localhost:3001` in `App.jsx` (not env-configurable).

## Environment variables

Server reads from `server/.env` (see `server/.env.example` for the current — partially stale, see above — template):
- `PINECONE_API_KEY`, `PINECONE_INDEX` — required, both `tools.js` and `ingest.js` throw immediately if missing.
- LLM key for OpenRouter (see note above).
- `LANGSMITH_*` — optional, for tracing.
