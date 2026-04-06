# Comparison with alternative memory systems

An honest, technical comparison for people deciding what to use. This document is not a pitch; it is a decision aid. If Neuromem Ingestion is not the right tool for your use case, one of the systems below almost certainly is.

All claims below are based on the public documentation and source of each system as of April 2026. Where something is ambiguous or I could not verify it, I say so.

---

## Summary table

| System | Ingestion model | Storage | Offline? | Code awareness | Visible decisions | Cost model | License |
|--------|-----------------|---------|----------|----------------|-------------------|------------|---------|
| **Neuromem Ingestion** | hooks + background LLM + gate + dedup | neuromem-core (SQLite + FTS5 + sqlite-vec) | yes | no (explicit non-goal) | per-fact trace JSON | free with Ollama or claude_cli; cents with Haiku | Apache 2.0 |
| Mem0 | LLM calls `add()` with heuristic dedup | Qdrant/Chroma/other, cloud-first | self-host possible | no | no (opaque dedup) | API per-call; OSS self-host free | Apache 2.0 |
| Zep / Graphiti | bulk or streaming ingest, temporal graph extraction | Postgres + pgvector | self-host | no | graph inspector | hosted or self-host | Apache 2.0 |
| Supermemory | browser extension + hooks + keyword filters | hosted vector DB | partial (hooks run local, store is cloud) | yes (pages, PDFs) | no | freemium hosted | closed source |
| Letta / MemGPT | forced per-turn LLM summarization, managed context | Postgres or SQLite | self-host | no | indirect | self-host free | Apache 2.0 |
| LangMem | LangGraph-native memory tools, LLM-called | configurable | self-host | no | indirect | self-host free | MIT |
| EverMemOS | research prototype, multi-layer memory | research | self-host | no | no | research code | research license |

---

## Detailed breakdown

### Neuromem Ingestion

**Ingestion model.** Claude Code hooks fire at lifecycle events (`Stop`, `SessionStart`, `UserPromptSubmit`, `PreCompact`). The Stop hook launches a background subprocess that runs the full pipeline: transcript parse, LLM fact extraction, three-signal encoding gate, two-stage dedup (vector search then LLM ADD/UPDATE/SKIP), and storage via neuromem-core. The LLM never has to remember to call `store()`.

**Storage.** Local SQLite database managed by neuromem-core, with FTS5 full-text search, sqlite-vec for vector search, and Model2Vec-256 embeddings.

**Retrieval.** Neuromem-core handles retrieval via its own MCP server (`neuromem_search`, `neuromem_search_deep`, `neuromem_get`). This package is only about ingestion.

**Offline story.** Fully offline with Ollama or with the `claude_cli` backend if you already have Claude Code. No cloud calls required.

**Code awareness.** None, and this is an explicit non-goal. The extractor prompt says "DO NOT EXTRACT code snippets or implementation specifics (those live in the codebase)." A sibling project for code memory is planned but not yet started.

**Visible decisions.** Every ingest writes a JSON trace to `~/.neuromem/traces/<session>.json` with per-fact novelty, salience, prediction-error scores, dedup action, and reason. `neuromem-ingest facts`, `trace`, and `logs` CLI commands read this trace. No other system in this comparison offers this.

**Cost model.** Free with Ollama or claude_cli (the latter uses your existing Claude Code subscription). With Haiku 4.5 via OpenRouter or Anthropic, typical cost is under a cent per conversation.

**Strongest use case.** You use Claude Code daily, you want a local SQLite file full of facts without manually telling Claude to save them, and you want to audit every stored fact.

**Weakest spot.** Claude-Code-specific. The hooks are written against Claude Code's hook schema. Porting to other agent runtimes would mean rewriting `hooks/*.py`. Also: per-fact dedup is sequential and slow (~5 s per fact with `claude_cli`); dense conversations with many facts can take several minutes of background processing.

---

### Mem0

**Ingestion model.** Mem0's core API is `Memory.add(messages, user_id=...)`. The LLM is expected to call this explicitly during conversation. Mem0 then runs its own LLM extraction pass and Mem0-style dedup. There are no Claude Code hooks in Mem0 itself.

**Storage.** Defaults to a hosted Mem0 cloud service. Self-hosting is supported via Qdrant, Chroma, Weaviate, and a few others. SQL backends are less polished.

**Retrieval.** `Memory.search(query, user_id=...)` returns matching facts. Their LoCoMo benchmark scores are public and respectable.

**Offline story.** Self-host works, but requires running a vector DB. Not as turnkey as SQLite.

**Code awareness.** No. Same focus on conversational facts.

**Visible decisions.** The dedup pipeline's decisions are not exposed; Mem0 returns "what was added" but not "what was skipped and why."

**Cost model.** API-per-call on the hosted service. Self-hosting is free but you pay for an LLM for extraction and dedup, and you run a vector DB.

**Strongest use case.** Hosted multi-agent memory for apps that can afford to emit explicit save calls and want a managed service with dashboards.

**Weakest spot.** The fundamental assumption that the LLM will call `add()` reliably. In practice it does not, especially Claude, which is what motivated Neuromem Ingestion in the first place.

**When to pick Mem0 instead of Neuromem Ingestion.** You are building a hosted agent product for many users, you want a managed cloud service, and your agents can reliably emit explicit save calls.

---

### Zep / Graphiti

**Ingestion model.** Zep ingests chat messages in batches and extracts a temporal knowledge graph: entities, relationships, and time-ordered facts. Graphiti is the newer graph-native successor. Ingestion can be bulk (feed it a chat log) or streaming.

**Storage.** Postgres with pgvector. Self-hostable. The graph is first-class.

**Retrieval.** Hybrid graph + vector search. Multi-hop queries work because the graph has typed edges.

**Offline story.** Self-host is supported.

**Code awareness.** No.

**Visible decisions.** The graph itself is inspectable, which is a different kind of visibility from Neuromem's per-fact trace. You can see the entities, the relationships, and when they were observed. You cannot see "why was this fact rejected at ingestion."

**Cost model.** Self-host free; hosted version is priced per-seat.

**Strongest use case.** Multi-agent systems or RAG pipelines where entities have complex typed relationships and you need multi-hop traversal. "Who did Josh meet with last week who also works at Stripe?" is a natural Zep/Graphiti question.

**Weakest spot.** Setup overhead. Running Postgres plus pgvector plus the Zep services is real operational work. Overkill for a single-user personal memory system.

**When to pick Zep/Graphiti instead of Neuromem Ingestion.** You need typed entities, typed relationships, and multi-hop queries. Your product has a graph-shaped data model at its core.

---

### Supermemory

**Ingestion model.** Browser extension that captures pages, Claude Code hooks that capture conversations, keyword matchers for automatic saving. The keyword approach is lighter-weight than LLM extraction but catches fewer nuanced facts.

**Storage.** Hosted cloud vector database. Limited on-prem option.

**Retrieval.** Hosted API.

**Offline story.** The capture side runs locally, but storage is cloud. You cannot run this fully offline.

**Code awareness.** Yes - captures code from browser tabs and repository pages.

**Visible decisions.** No public per-decision trace.

**Cost model.** Freemium hosted.

**Strongest use case.** People who spend most of their day in a browser and want automatic capture of pages, articles, and snippets alongside conversations.

**Weakest spot.** Cloud-only storage. If you care about local-first data, Supermemory is a hard no.

**When to pick Supermemory instead of Neuromem Ingestion.** Your primary capture surface is the browser, and you are fine with cloud storage.

---

### Letta (formerly MemGPT)

**Ingestion model.** Letta's memory model is fundamentally different: it forces the LLM to run summarization every N turns, managing the context window as a kind of virtual memory. Facts are "recalled" by paging older turns in and out. There is no separate batch ingestion step; everything is inline.

**Storage.** Postgres or SQLite. Self-hostable.

**Retrieval.** Integrated with the context manager. Facts live in "core memory" (always in context), "archival memory" (searchable), and the conversation buffer.

**Offline story.** Self-host supported.

**Code awareness.** No specific code-aware features.

**Visible decisions.** The paging decisions are visible in the debug output, but not in a user-facing way comparable to Neuromem's trace.

**Cost model.** Self-host free, but the per-turn summarization costs real LLM tokens - often 2-5x the tokens of a no-memory baseline.

**Strongest use case.** Long-horizon agents that need to maintain stateful context across many turns without letting the context window explode.

**Weakest spot.** High per-turn cost. If you just want to remember facts across separate conversations, Letta's inline summarization is overkill.

**When to pick Letta instead of Neuromem Ingestion.** You are building a single long-running agent (not a "chat that ends and is picked up later" pattern), and you need context-window management as a first-class feature.

---

### LangMem

**Ingestion model.** Memory tools that a LangGraph agent calls during execution. Similar to Mem0 in that the LLM is responsible for invoking the save step, but designed to plug into LangGraph's state management.

**Storage.** Configurable backend.

**Retrieval.** Tool calls from within the agent.

**Offline story.** Self-host supported.

**Code awareness.** No.

**Visible decisions.** Indirect - whatever LangGraph's tracing shows.

**Cost model.** Self-host free.

**Strongest use case.** You are already using LangGraph and want memory that integrates natively with LangGraph state.

**Weakest spot.** Same fundamental weakness as Mem0: depends on the LLM to call the memory tools.

**When to pick LangMem instead of Neuromem Ingestion.** You are in the LangGraph ecosystem and want ecosystem-native memory.

---

### EverMemOS

**Ingestion model.** Research prototype with multi-layer memory (working, episodic, semantic) and a sophisticated agentic retrieval story. Academic rather than production.

**Storage.** Research-specific.

**Retrieval.** Agentic, multi-step. Scores very well on LoCoMo (92.77% in published numbers - currently the best non-hybrid result we've seen).

**Offline story.** Self-host is possible but rough.

**Code awareness.** No.

**Visible decisions.** No.

**Cost model.** Research code.

**Strongest use case.** Research and benchmark competition.

**Weakest spot.** Not a product. Using it in production is a porting exercise.

**When to pick EverMemOS instead of Neuromem Ingestion.** You are running memory benchmarks or doing memory research and need to compare against the current state of the art.

---

## The retrieval comparison caveat

This document is about *ingestion* - how facts get into storage. For retrieval (how facts come back out), the story is different:

- Neuromem Ingestion is coupled to neuromem-core's retrieval (FTS5 + hybrid search + reranker + agentic search in recent versions). On LoCoMo, Neuromem v3 scores around 87.7% averaged across multiple runs. Competitive with Zep/Graphiti (71.2%) and trailing EverMemOS (92.77%).
- Mem0 scores around 61% on LoCoMo in published numbers.
- Zep/Graphiti scores around 71% on LoCoMo.
- Letta and LangMem do not have directly comparable LoCoMo numbers.

If you care about retrieval quality as the deciding factor, look at neuromem-core's benchmarks separately from this document.

---

## Decision guide

**Pick Neuromem Ingestion if:**

- You use Claude Code daily.
- You want a local SQLite memory database you can audit and back up.
- You want hook-triggered capture that does not depend on the LLM voluntarily calling a tool.
- You want to see exactly why each fact was or was not stored.
- You are okay with Claude-Code-specific hooks.

**Pick Mem0 if:**

- You are building a hosted memory service for many users.
- Your agents can reliably emit explicit save calls.
- You want a turnkey cloud API.

**Pick Zep / Graphiti if:**

- Your memory shape is a typed entity graph.
- You need multi-hop reasoning over relationships.
- You have the operational capacity to run Postgres + pgvector.

**Pick Supermemory if:**

- Your primary capture surface is the browser.
- You want page-level, PDF-level, and conversation capture in one place.
- Cloud storage is acceptable.

**Pick Letta / MemGPT if:**

- You are building a long-running agent with a single persistent context.
- You need context-window management as a first-class feature.

**Pick LangMem if:**

- You are already in the LangGraph ecosystem.

**Pick EverMemOS if:**

- You are running memory research benchmarks.

---

## What we would build differently

If we were building a memory system for browser-first users, we would pick Supermemory's capture model and add Neuromem Ingestion's per-fact trace. If we were building a multi-user hosted service, we would pick Mem0's cloud model and add hooks for clients that support them. If we were building for graph-shaped data, we would pick Graphiti.

Neuromem Ingestion is deliberately scoped to a single user, Claude Code, local storage, auditable decisions. It is very good at that. It is not trying to be everything else.
