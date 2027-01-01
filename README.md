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

I run a small fleet of always-on automation systems for myself — deal notifiers, a Reddit relay, browser extensions and a private wardrobe app — built to the standard I'd want at work: monitored, tested and safe to leave unattended.

- **Reddit relay (Devvit):** reads up to 13 deal subreddits every minute from Reddit's Developer Platform, strips usernames, and forwards to private Discord channels for my notifiers. Dedupe by id, budgeted comment-tree walks, deletion propagation (a removed post purges everything derived from it), heartbeats and catch-up after downtime.
- **Deal notifiers (Node, zero runtime dependencies):** watch, sneaker, perfume, protein, gift-card and stock notifiers polling subreddits, seller stores and catalogues every few minutes. Deterministic rules decide what rings my phone vs files quietly; Gemini vision is a gated extractor for price-in-photo listings, with structured-output schemas, strict validation, PII scrubbing and per-day quota budgets. Healthchecks heartbeats, replayable recorded fixtures, and dry-run tooling throughout.
- **Browser extensions (MV3):** restock auto-buy assistants that rebuild and verify the cart and open the payment page — then stop and alert me to pay. Human approval stays in the loop where money moves.
- **Wardrobe assistant:** a private full-stack app (Node + SQLite, reached over Tailscale) that imports items from any shop link behind a review screen and answers "should I buy this?" with an AI provider router (Gemini/OpenAI/Anthropic), schema-validated verdicts and outfit pairing against what I already own.

Design rules across all of them: deterministic gates before model calls, structured outputs with validation, cost/quota budgets, deletion and privacy handling by default, and tests I can replay when a source changes shape.

I wrote about the architecture: [I built a fleet of deal notifiers that run unattended — here's the architecture](https://dev.to/faizanaka/i-built-a-fleet-of-deal-notifiers-that-run-unattended-heres-the-architecture-4e9k) (dev.to).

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
