# Faizan Ahmed Khan

**Senior Software Engineer at S&P Global Market Intelligence, Hyderabad.** I build production AI applications and coding-agent tooling across financial systems.

[LinkedIn](https://www.linkedin.com/in/faizan-aka) · [Email](mailto:faizan.lko888@gmail.com)

Senior software engineer with **8+ years** in finance, payments & clinical systems, building Python/FastAPI AI apps, from permission-aware search to human-in-the-loop (HITL) LangGraph/MCP agents & TypeScript/React.

## Impact

| Result | How |
| --- | --- |
| **60% faster UI development** | Internal LangGraph/MCP code generator adopted by the team. *S&P Global* |
| **32 reusable AI coding-agent skills** | Built and shared for consistent, reviewable agent workflows. *S&P Global* |
| **~2s to <200ms** | Real-time market-data latency through streaming and caching redesign. *S&P Global* |
| **Micro-frontend platform** | Led architecture and mentored two junior developers. *S&P Global / Accenture* |

## Selected work

### Personal automation systems

A family of always-on notifiers and agents I run for myself: job alerts across LinkedIn and ATS boards with pay/stack filtering, watch/sneaker/perfume deal monitoring, and gift-card tracking. Each one polls, deduplicates, decides, and notifies — with human approval before anything irreversible.

| Decision | Why |
| --- | --- |
| Deterministic filters first, model judgement second | Cheap rules reject most noise; the model only sees plausible candidates |
| Seen-state persisted across runs | Restarts never re-alert the same item |
| Approval before action | Alerts inform; purchases and applications stay human decisions |

`Python` `FastAPI` `TypeScript` `React` `PostgreSQL` `Redis`

## How I design agent systems

- **Models propose, code decides.** An LLM can explain a decision; deterministic checks and human approval authorise it.
- **Permissions belong in the execution path.** A prompt is behaviour; a check in the function that performs the write is a boundary.
- **Approval is durable state.** A person may answer hours later, from a different request, after a restart.
- **Evals before shipping.** Retrieval and agent changes are measured, not vibes-checked.

## Toolbox

- **Languages:** Python, TypeScript, SQL
- **AI:** LangGraph, LangChain, MCP, RAG & evaluation, Amazon Bedrock
- **Backend and infrastructure:** FastAPI, Node.js, PostgreSQL, Redis, DynamoDB, Qdrant, AWS, Docker
- **Frontend:** React, Next.js
