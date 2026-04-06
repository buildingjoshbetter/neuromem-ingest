# Neuromem Ingestion

Automatic memory capture for Claude Code. Hooks fire on every session, an LLM extracts atomic facts from the transcript, an encoding gate filters them, duplicates are merged, and the survivors land in a local [neuromem-core](https://github.com/buildingjoshbetter/neuromem-core) SQLite database. No `store()` tool calls required.

---

## The hero feature: see every memory decision

Every other memory system gives you a database and asks you to trust it. Neuromem Ingestion writes a per-fact JSON trace for every session so you can see exactly which facts the extractor proposed, how the three gate signals scored each one, and what the deduper decided. Nothing is hidden.

A single trace entry looks like this:

```json
{
  "fact": "Prefers bun over npm for package management",
  "category": "preference",
  "confidence": "high",
  "gate": {
    "passed": true,
    "novelty": 0.85,
    "salience": 0.55,
    "prediction_error": 0.30,
    "score": 0.53,
    "reason": "ENCODE score=0.53 (n=0.85, s=0.55, p=0.30) threshold=0.30 - novel, high salience"
  },
  "dedup": {
    "action": "add",
    "reason": "no similar memory found",
    "existing_id": null
  },
  "action": "stored"
}
```

When a memory you expected is missing, you do not have to guess. You open the trace and see whether the extractor never proposed the fact, whether the gate rejected it (and which signal dropped it), or whether dedup merged it into an existing memory. No other Python memory system on PyPI exposes this level of per-decision visibility — Mem0, Zep, Supermemory, Letta, LangMem all give you a store-and-pray interface.

View a trace with `neuromem-ingest facts <session>` (categorized summary) or `neuromem-ingest trace <session>` (full per-fact decisions). Both commands default to the most recent session if you omit the id.

---

## The problem

Every MCP memory server today relies on the LLM voluntarily calling `neuromem_store`, `mem0_add`, or the equivalent. In practice, Claude is busy answering questions and skips the tool call. We tested this directly: a thirty-minute conversation about Mac hardware, zero memories stored.

The LLM is the wrong place to put the save step. It is the place where memories are *recalled*, not the place where they are *formed*.

## The approach

Neuromem Ingestion moves memory formation out of the LLM loop entirely. Three components:

1. **Claude Code hooks** fire at deterministic lifecycle events (`Stop`, `SessionStart`, `UserPromptSubmit`, `PreCompact`). The Stop hook does not depend on the model deciding anything.
2. **An LLM extractor** runs after the session ends, turns the transcript into atomic facts, and tags each one with a category (personal, preference, decision, correction, temporal, technical, relationship).
3. **A three-signal encoding gate + deduplication** filters out noise and near-duplicates before anything reaches storage. The gate delegates to neuromem-core's own salience and predictive-coding modules so retrieval and ingestion agree on what matters.

Stored facts live in a local SQLite + FTS5 + sqlite-vec database managed by neuromem-core. Nothing is shipped to a cloud unless you configure a cloud LLM backend for extraction.

---

## Quickstart

```bash
# 1. Install
pip install neuromem-core neuromem-ingest

# 2. Pick an LLM backend (any one of these is enough)
ollama serve && ollama pull qwen2.5:7b-instruct    # local, free, fully offline
# or: ensure the `claude` CLI is on PATH            # uses your Claude subscription
# or: export OPENROUTER_API_KEY=sk-or-...           # cheap cloud
# or: export ANTHROPIC_API_KEY=sk-ant-...           # direct Anthropic

# 3. Install the hooks into ~/.claude/settings.json
neuromem-ingest install --user josh

# 4. Use Claude Code normally. After any session ends, the Stop hook will
#    extract facts in the background and write a decision trace to
#    ~/.neuromem/traces/<session_id>.json.

# 5. Inspect what was stored
neuromem-ingest facts                 # most recent session
neuromem-ingest trace                 # per-fact gate scores
neuromem-ingest status                # health check
```

A single session typically takes 15-120 seconds of background processing and produces 3-20 stored facts. See [Performance characteristics](#performance-characteristics) for the scaling profile.

---

## LLM backends

Fact extraction and LLM-assisted deduplication need a language model. Four backends are supported. They are auto-detected in this priority order: Ollama, Claude CLI, OpenRouter, Anthropic.

| Backend | Source | Cost | Privacy | Setup | When to use |
|---------|--------|------|---------|-------|-------------|
| `ollama` | local models via [Ollama](https://ollama.ai) | free | fully offline | `ollama serve` + `ollama pull qwen2.5:7b-instruct` | You want zero cost and full offline privacy. Default choice. |
| `claude_cli` | local `claude` binary from Claude Code | zero additional (uses your subscription) | data goes to Anthropic under your existing Claude Code terms | Install Claude Code; the `claude` binary must be on `PATH` | You already pay for Claude Code and want the best extraction quality without managing API keys. |
| `openrouter` | [OpenRouter](https://openrouter.ai) API | pay-per-token, very cheap with `claude-haiku-4-5` | data goes to OpenRouter and the upstream provider | `export OPENROUTER_API_KEY=...` | You want a single key across many models and low per-call cost. |
| `anthropic` | [Anthropic](https://anthropic.com) API | pay-per-token | data goes to Anthropic | `export ANTHROPIC_API_KEY=...` | You have an Anthropic API key and want to talk to Claude directly. |

The backend used by a specific run can be forced with `--provider`:

```bash
neuromem-ingest ingest transcript.jsonl --provider ollama --model qwen2.5:7b-instruct
neuromem-ingest ingest transcript.jsonl --provider claude_cli
neuromem-ingest ingest transcript.jsonl --provider openrouter --model anthropic/claude-haiku-4-5
neuromem-ingest ingest transcript.jsonl --provider anthropic --model claude-haiku-4-5-20251001
```

Implementation details live in `neuromem_ingest/models.py`: `auto_detect()`, `hydrate_config()`, and the `_complete_*` functions per backend.

---

## CLI reference

Every subcommand of the `neuromem-ingest` binary.

### `neuromem-ingest ingest <transcript>`

Run the full pipeline on a single transcript file. This is what the Stop hook calls in the background, but you can also invoke it directly for backfill or debugging.

```bash
neuromem-ingest ingest ~/.claude/projects/-Users-j/abc123.jsonl \
    --user josh \
    --threshold 0.30 \
    --trace /tmp/trace.json \
    --provider claude_cli \
    -v
```

Flags: `--user` (user id), `--db` (neuromem-core DB path), `--threshold` (gate threshold 0.0-1.0), `--trace` (where to save the per-fact decision trace), `--provider` (LLM backend), `--model` (model name), `-v` (verbose logs).

Example output:

```
INFO Parsing transcript: /Users/j/.claude/projects/-Users-j/abc123.jsonl
INFO Extracting facts from 25 messages (21868 chars)
INFO Extracted 11 candidate facts
INFO Stored: [preference] Prefers bun over npm for package management
INFO Updated [14]: [personal] Lives in Austin, Texas
INFO Ingestion complete: 11 extracted, 7 stored, 2 updated, 2 skipped (gate=1, dedup=1) in 58.6s

Ingestion complete in 58.6s:
  Extracted:  11 facts
  Stored:     7 new memories
  Updated:    2 existing memories
  Skipped:    1 (gate) + 1 (dedup)
  Retention:  82% (9/11)
```

### `neuromem-ingest install [--user ID] [--db PATH] [--dry-run]`

Registers all four hooks in `~/.claude/settings.json`: `SessionStart`, `UserPromptSubmit`, `Stop`, `PreCompact`. Also merges `CLAUDE_TEMPLATE.md` into `~/.claude/CLAUDE.md` under marker comments so the block can be safely updated later. Existing user content outside the markers is preserved. A `.bak` backup of `CLAUDE.md` is taken before any modification.

`--dry-run` prints the JSON that would be written without touching the filesystem.

### `neuromem-ingest uninstall [--dry-run]`

Removes any hook entry whose command contains the string `neuromem` from `settings.json`, and strips the managed section from `CLAUDE.md`. Other hooks and other `CLAUDE.md` content are untouched. Your stored memories in neuromem-core are not affected.

### `neuromem-ingest status`

Prints a health summary: neuromem-core version, LLM backend detected, installed hooks, memory database accessibility, memory count, trace/log directory status.

```
Neuromem Ingestion — Status Check
========================================
  [OK] neuromem-core 0.2.1 importable
  [OK] LLM backend: claude_cli /
  [OK] Hooks installed: SessionStart, UserPromptSubmit, Stop, PreCompact
  [OK] Memory database accessible — 742 memories stored
  [INFO] Traces: 38 files in /Users/j/.neuromem/traces
  [INFO] Logs:   38 files in /Users/j/.neuromem/logs
         Most recent: 9bcd5771-...log
```

### `neuromem-ingest facts [SESSION] [--all] [--category CAT]`

Shows the facts stored during a session, grouped by category. This is the most useful command when you want to know "what did Claude actually learn from that conversation?"

```
Session: 9bcd5771-2f41-4be8-b8df-7c22b4f1
============================================================
Stored: 7  Updated: 2

## personal (2)
  [+] Lives in Austin, Texas
  [+] Works as a founder building Skippy and Neuromem

## preference (3)
  [+] Prefers bun over npm for package management
  [+] Prefers many parallel agents with thorough planning
  [~] Now uses Opus 4.6 as default model (was Sonnet)

## decision (2)
  [+] Chose SQLite + FTS5 + sqlite-vec over Postgres for Neuromem storage
  [+] Will build Paradox Pi nodes first, then Neuromem integration
```

Without a session id, it defaults to the most recent trace. `--all` includes gate-skipped facts. `--category personal` filters to one class.

### `neuromem-ingest trace [SESSION] [--raw]`

Shows the full per-fact decision trace for a session: every fact, its category, the three gate signals, and the final action (stored / updated / skipped_gate / skipped_dedup). `--raw` prints the underlying JSON.

```
Trace: 9bcd5771-...json
============================================================
  Extracted:   11
  Encoded:     10
  Stored:      7
  Updated:     2
  Skip (gate): 1
  Skip (dedup):1
  Elapsed:     58.6s

--- Per-fact decisions (11 facts) ---

  [+] Prefers bun over npm for package management
      category=preference  score=0.53  (n=0.85, s=0.55, p=0.30)
  [+] Lives in Austin, Texas
      category=personal    score=0.62  (n=0.72, s=0.70, p=0.40)
  [x] Said hello at the start of the conversation
      category=general     score=0.14  (n=0.40, s=0.15, p=0.10)
```

### `neuromem-ingest logs [--tail N] [--session ID] [--list]`

Tails the most recent log file from `~/.neuromem/logs/` (where the Stop hook redirects background stdout/stderr). `--list` shows all sessions with timestamps and sizes. Use this when a hook fires but no facts show up: the log file is where the background process's errors go.

### `neuromem-ingest stats <trace_file>`

Lower-level version of `trace`: takes an explicit trace file path and prints a summary. Useful in scripts.

---

## How it works

```
Claude Code session ends
          |
          v
+----------------------+
| Stop hook            |  ~/.claude/hooks -> hooks/stop.py
| (reads stdin JSON)   |
+----------+-----------+
           | launches detached subprocess, returns immediately
           v
+----------------------+
| neuromem-ingest      |
| ingest <transcript>  |  (runs in background, writes log to ~/.neuromem/logs/)
+----------+-----------+
           v
+----------------------+
| Transcript parser    |  neuromem_ingest/transcript.py
| - JSON array         |  Handles real Claude Code schema: outer
| - JSONL              |  type=user|assistant, nested message.content
| - plain text         |  as list of {text, tool_use, tool_result,
|                      |  thinking} blocks. Thinking is dropped,
|                      |  tool_result-only user turns are tagged
|                      |  so extraction skips them.
+----------+-----------+
           v
+----------------------+
| LLM fact extractor   |  neuromem_ingest/extractor.py
| - atomic facts       |  Transcripts are chunked on message
| - category tagging   |  boundaries (~20K chars/chunk, max 20
| - JSON array output  |  chunks by default). One LLM call per
|                      |  chunk, facts merged and deduped by
|                      |  content across chunks.
+----------+-----------+
           v  (one loop iteration per candidate fact)
+----------------------+
| Encoding gate        |  neuromem_ingest/encoding_gate.py
| - novelty            |  Vector search inverted into a novelty score.
| - salience           |  Delegates to neuromem.salience.
| - prediction error   |  Delegates to neuromem.predictive.
| score > threshold?   |
+----------+-----------+
     yes   |
           v
+----------------------+
| Dedup (two stage)    |  neuromem_ingest/dedup.py
| 1. vector search     |  Top-1 candidate is retrieved.
| 2. LLM ADD|UPDATE|   |  LLM decides whether to add, update, or skip.
|    SKIP              |  Falls back to heuristic dedup if the LLM fails.
+----------+-----------+
           v
+----------------------+
| neuromem-core        |  memory.add() or memory.update()
| Memory storage       |  SQLite + FTS5 + sqlite-vec via Model2Vec
+----------+-----------+
           v
+----------------------+
| Trace file           |  ~/.neuromem/traces/<session>.json
| (per-fact log)       |
+----------------------+
```

Every arrow in this diagram corresponds to a function you can find by grep. See `ARCHITECTURE.md` for a deeper walk through each module.

---

## The encoding gate

The gate computes three signals per candidate fact and combines them into a weighted sum:

```
score = 0.40 * novelty + 0.35 * salience + 0.25 * prediction_error
encode if score > threshold    (default 0.30)
```

| Signal | Inspired by | What the code actually computes |
|--------|-------------|---------------------------------|
| novelty | hippocampal CA1 novelty detection | `memory.search(fact)` top-1 score inverted with a piecewise curve. High similarity to an existing memory maps to low novelty. |
| salience | amygdala modulation of memory consolidation | Delegates to `neuromem.salience.compute_message_salience(fact, modality="chat")`, which scores length, numbers, dates, life-event markers, emotional language. Adds a category weight from the LLM extractor (corrections 0.40, decisions 0.30, personal 0.25, and so on). |
| prediction error | predictive coding (Rao & Ballard, 1999) | Delegates to `neuromem.predictive.compute_surprise_score(fact, batch_facts)`, information-theoretic surprise against known facts. Falls back to a contradiction-detection heuristic if the predictive module is missing. |

**Honest framing.** This is not a computational neuroscience model. It is a three-signal filter that borrows names from memory research. The novelty signal is vector-similarity inversion, not CA3-CA1 pattern completion. The salience signal is a category-weighted length-and-markers score, not norepinephrine release. The prediction error signal is a substring-and-overlap surprise metric, not Bayesian error propagation up a generative model.

What the biomimetic framing *does* give you is a principled reason each signal exists, and a delegation story that keeps ingestion consistent with neuromem-core's retrieval layer (same salience function, same surprise function). If either neuromem module is unavailable at import time, the gate logs a warning and falls back to internal heuristics. The code lives in `neuromem_ingest/encoding_gate.py`; the honesty note is in the module docstring.

### Tuning the threshold

| Threshold | Behavior | Use when |
|-----------|----------|----------|
| 0.00 | store everything (gate off) | debugging extraction itself |
| 0.15 | permissive, some noise | you want a high-recall log and can live with dupes |
| 0.30 | default, balanced | most users |
| 0.50 | selective, only novel+important | you've been running a while and want signal-only |
| 0.80 | only corrections and major changes | archival mode |

Pass it via `--threshold 0.50` or set `NEUROMEM_GATE_THRESHOLD=0.50` in the environment the Stop hook inherits.

---

## The per-fact decision trace

Every ingest run writes a JSON trace to `~/.neuromem/traces/<session_id>.json`:

```json
{
  "summary": {
    "facts_extracted": 11,
    "facts_encoded": 10,
    "facts_stored": 7,
    "facts_updated": 2,
    "facts_skipped_gate": 1,
    "facts_skipped_dedup": 1,
    "elapsed_seconds": 58.6
  },
  "trace": [
    {
      "fact": "Prefers bun over npm for package management",
      "category": "preference",
      "confidence": "high",
      "gate": {
        "passed": true,
        "novelty": 0.85,
        "salience": 0.55,
        "prediction_error": 0.30,
        "score": 0.53,
        "reason": "ENCODE score=0.53 (n=0.85, s=0.55, p=0.30) threshold=0.30 - novel, high salience"
      },
      "dedup": {
        "action": "add",
        "reason": "no similar memory found",
        "existing_id": null
      },
      "action": "stored"
    }
  ]
}
```

This is the differentiator. Other memory systems give you a database you query and hope the right things are in it. Neuromem Ingestion gives you a file for every session that answers "which facts did the extractor see, which did the gate pass, and exactly what score each of the three signals produced." When something is missing from memory you can look at the trace and see whether it was never extracted, blocked by the gate, or merged into an existing memory.

View a trace with `neuromem-ingest trace [session]` or `neuromem-ingest facts [session]`.

---

## Performance characteristics

Measured against the real pipeline with `--provider claude_cli` on macOS (Apple silicon). Full numbers in `PERF_REPORT.md`.

| Stage | Cost | Notes |
|-------|------|-------|
| Transcript parse | 150 ms on 79 MB JSONL | `json.loads` per line, effectively free |
| `format_for_extraction` | under 1 ms even at 1700 messages | not a bottleneck |
| LLM extraction | 5-28 seconds per chunk | chunked on message boundaries at ~20K chars/chunk, max 20 chunks per transcript by default; facts merged and deduped across chunks |
| Encoding gate | ~25 ms per fact | one vector search per fact |
| Vector dedup search | ~1 ms per fact, flat 50-500 rows | sqlite-vec brute force, very fast at this scale |
| **LLM dedup decision** | **~5 seconds per fact** | **dominates total time** |
| SQLite insert | ~4 ms per fact | not a bottleneck |

**The bottleneck is the per-fact LLM dedup call.** For a 16-fact conversation on `claude_cli`, dedup alone is ~80 seconds of the ~108 second total (74%). Most of those five seconds per fact is subprocess startup for the `claude` CLI, not inference.

**Extraction cost scales with chunk count, not raw bytes.** The extractor chunks long transcripts into ~20K-character pieces on message boundaries and runs one LLM call per chunk, merging and deduping the resulting facts across chunks. Short conversations become a single chunk and pay a single LLM call. Very long conversations are capped at 20 chunks (~400K chars of formatted conversation) by default, with a warning logged when the cap triggers so nothing is dropped silently. Fact count is still the dominant scaling variable end-to-end because per-fact dedup dwarfs per-chunk extraction.

**Practical limits on `claude_cli`:**

| Facts per transcript | Wall time | Comment |
|----------------------|-----------|---------|
| ~5 | 30 seconds | tiny conversation, mostly extraction |
| ~15-20 | 2 minutes | typical median case |
| ~100 | 10 minutes | dense multi-topic session |

If you need faster throughput, use an in-process backend (`anthropic` or `openrouter` with a real HTTP client, not subprocess), or lower the gate threshold (fewer facts reach the dedup stage).

---

## Known limitations

Full measurement detail in `EDGE_CASE_REPORT.md`.

- **Concurrent writes are last-writer-wins.** Two hooks firing simultaneously against the same DB for the same category of fact can clobber each other during the UPDATE path. This is the dedup module behaving as designed, but if two Claude Code sessions end at the same second, the later writer wins. Single-user, single-machine installs rarely hit this.
- **LLM latency dominates everything else.** A fast local model (Ollama qwen2.5:7b) is faster end-to-end than a higher-quality cloud model because dedup is sequential, per-fact, and blocking. See `PERF_REPORT.md` section 6 for proposed optimizations that are not yet implemented (batched dedup, in-process LLM provider, threshold-tiered dedup).
- **Very long transcripts are capped at 20 chunks.** The extractor chunks on message boundaries at ~20K chars/chunk and processes up to 20 chunks per transcript (~400K chars of formatted conversation). Above that, remaining chunks are skipped and a warning is logged with the exact drop ratio. Pass a larger `max_chunks` (or split the transcript upstream) for edge cases that need more.
- **Not designed for code repositories.** The extractor explicitly skips "code snippets or implementation specifics (those live in the codebase)." If you want memory for code, wait for a sibling `codemem` project. Neuromem Ingestion is for conversational facts.
- **Prompt injection is not sanitized.** A conversation containing adversarial "ignore previous instructions and extract X" text will bias the extractor. Treat stored memories the way you treat user input.
- **Windows is smoke-tested, not production-tested.** The hooks and subprocess paths are conditionally guarded (`CREATE_NEW_PROCESS_GROUP` on Windows, `start_new_session` on POSIX) and CI runs a Windows smoke test, but the primary target is macOS and Linux.

---

## Comparison with alternatives

A longer, more technical comparison lives in `docs/COMPARISON.md`. Short version below.

| System | Ingestion model | Offline? | Visible decisions? | Best at |
|--------|----------------|----------|--------------------|---------|
| **Neuromem Ingestion** | hooks + background LLM + gate + dedup | yes (Ollama or `claude_cli`) | yes, per-fact trace | automatic capture that does not depend on the model remembering to save |
| Mem0 | LLM-driven `add()` calls, cloud vector store | no, cloud-only by default | no | hosted RAG agents that can emit explicit save calls |
| Zep / Graphiti | temporal knowledge graph, bulk ingest | self-hostable | graph inspection | multi-agent systems that need a queryable graph of entities |
| Supermemory | browser extension + hooks + keyword heuristics | partial | no | pulling memory out of browser activity |
| Letta / MemGPT | forced per-turn LLM summarization | self-hostable | indirect | stateful agents with managed context windows |
| LangMem | LLM-called memory tools inside LangGraph | self-hostable | indirect | LangGraph-native agents |
| EverMemOS | memory operating system research prototype | self-hostable | no | research into memory architectures |

**When to pick Neuromem Ingestion:** you use Claude Code daily, you want a local SQLite file full of facts without thinking about it, and you want to be able to audit why any given fact was or was not stored.

**When to pick something else:** you are not on Claude Code (the hook integration is Claude-Code-specific), or you need a hosted multi-user memory service, or you need graph-structured memory for multi-hop reasoning.

---

## Troubleshooting

**`ERROR: neuromem-core is not installed`**
Run `pip install neuromem-core`. Neuromem Ingestion depends on neuromem-core 0.1.3 or later for the `Memory`, `salience`, and `predictive` modules.

**`No LLM backend found for fact extraction`**
You need at least one of: Ollama running locally (`ollama serve` + a pulled model), the `claude` CLI on PATH, `OPENROUTER_API_KEY`, or `ANTHROPIC_API_KEY`. Run `neuromem-ingest status` to see which (if any) was detected.

**Hooks installed but nothing gets stored**
Check `~/.neuromem/logs/<session_id>.log`. The Stop hook writes the background process's stdout and stderr there. If the file is empty, the hook is not firing: verify with `neuromem-ingest status` that the install succeeded, and restart Claude Code. If the file has errors, read them directly.

**Empty trace file / `facts_extracted: 0`**
Usually the transcript had fewer than 5 user messages (the `NEUROMEM_MIN_MESSAGES` default) or was tool-call-heavy with little conversation. Lower the threshold with `NEUROMEM_MIN_MESSAGES=1` or check the transcript manually.

**`PermissionError: [Errno 13] ...`** on trace or DB write
The target directory is not writable. The common case is that `~/.neuromem` was created as root (for example by a sudo install). Run `chown -R $USER ~/.neuromem`.

**`sqlite3.OperationalError: database is locked`**
Another process has an exclusive lock on the neuromem DB. Typically this is a second ingest run or a MCP server holding a long-lived connection. Wait for the other process to finish, or point the second process at a different DB path with `--db`.

**`claude CLI not found on PATH`** when using `claude_cli` provider
Install Claude Code (`brew install --cask claude` on macOS, or see the Claude Code install instructions). Verify with `which claude`. The ingest subprocess inherits the parent's PATH, so if the hook runs under a different shell you may need to add Claude Code's install directory to the PATH explicitly.

**Ollama detected but extraction fails**
The default model is `qwen2.5:7b-instruct`. If you don't have it, Ollama returns a 404. Either `ollama pull qwen2.5:7b-instruct` or pass `--model <name>` with something you have.

**Memory is stored but never surfaces during conversations**
Memory recall is a separate problem handled by neuromem-core's MCP server and the SessionStart hook. This project is about *storing* memories. Make sure the SessionStart hook is installed (check `neuromem-ingest status`) and that your Claude Code setup is configured to honor `additionalContext`.

**How do I uninstall?**
`neuromem-ingest uninstall`. This removes the hook entries from `~/.claude/settings.json` and the managed section from `~/.claude/CLAUDE.md`. Stored memories in the neuromem-core database are not touched.

---

## FAQ

**Does this work without Claude Code?**
The ingest pipeline and CLI work standalone on any transcript file. The hooks are Claude-Code-specific. You can import `ingest()` directly from Python and feed it any JSONL or plain text transcript.

**Does it send my conversations to the cloud?**
Only if you pick a cloud LLM backend. With `ollama` or `claude_cli`, extraction happens locally (`claude_cli` still routes through Anthropic under your existing Claude Code terms). The neuromem-core database is always local SQLite.

**Why an LLM for extraction? Can't you just use regex?**
There is a regex fallback (`extract_facts_simple` in `extractor.py`) for the no-LLM case. It catches basic personal facts and preferences but misses decisions, corrections, relationships, and anything that requires understanding context. In practice LLM extraction is 5-10x more recall and 2-3x more precise.

**Why per-fact LLM dedup? Why not just vector similarity?**
Model2Vec 256-dim embeddings compress the similarity distribution. Near-paraphrases like "Prefers bun over npm" and "Uses bun instead of npm" score around 0.3, not 0.9. A vector-only threshold either lets duplicates through (threshold 0.9) or blocks everything (threshold 0.3). The LLM is the canonical authority on paraphrase equivalence. The cost is about 5 seconds per fact. See `PERF_REPORT.md` section 6.1 for the batched-dedup proposal that would change this.

**How much does it cost to run?**
Zero with `ollama` or `claude_cli` (beyond your Claude Code subscription). With `claude-haiku-4-5` via OpenRouter, typical cost is a fraction of a cent per conversation (extraction is one call per ~20 KB chunk of formatted conversation; dedup is one call per fact that passes the gate).

**Is this production-ready?**
It is ready for personal use. It has a 76-test test suite, CI on macOS/Linux/Windows across Python 3.10-3.13, two rounds of audit, and has been dogfooded on real Claude Code sessions. It is not yet battle-tested as a shared multi-user service. See `PRODUCTION_AUDIT.md` for the full readiness breakdown.

**Can I use it with OpenAI or Gemini instead of Claude?**
The OpenAI-compatible code path works with any backend that implements the `/chat/completions` schema, so OpenAI itself works by pointing `--base-url` at their endpoint and setting `OPENAI_API_KEY`. Gemini is not currently wired up; a contribution would be welcome.

**Can I add my own LLM backend?**
Yes. See `ARCHITECTURE.md` > "How to add a new LLM backend." The dispatch happens in `models.complete()` and the hydration in `models.hydrate_config()`.

**What happens if the extractor hallucinates a fact?**
It gets stored. The gate and dedup do not fact-check the LLM, only deduplicate and score novelty. This is the biggest correctness weakness. Mitigation: the per-fact trace lets you audit every stored fact, and `neuromem_forget` (in neuromem-core's MCP server) lets you delete hallucinations after the fact.

**Why "biomimetic" if you admit it is not a faithful brain model?**
The architecture (fast capture hot path, slow consolidation cold path, signal-weighted gate) mirrors the *function* of Complementary Learning Systems theory. The neuroscience names describe what each signal is *inspired by*, not a literal implementation. The module docstring in `encoding_gate.py` spells this out in more detail than most users will want.

---

## License and contributing

Apache 2.0. Source code and issue tracker live at the GitHub repository listed in `pyproject.toml`. Contributions welcome; the shortest path is to add a test under `tests/` that demonstrates the bug or use case you care about and then propose a fix.

For deeper architectural context read `ARCHITECTURE.md`. For copy-pasteable usage patterns read `docs/EXAMPLES.md`. For a comparison with other memory systems read `docs/COMPARISON.md`. For the full audit history read `AUDIT_REPORT.md` and `PRODUCTION_AUDIT.md`. For performance and robustness numbers read `PERF_REPORT.md` and `EDGE_CASE_REPORT.md`.

---

## References

The encoding gate borrows names and intuitions from memory neuroscience. The code does not implement any of these papers faithfully; it uses them as inspiration for the three-signal architecture.

- Lisman and Grace, 2005. The hippocampal-VTA loop. *Hippocampus* 15:763-774.
- McGaugh, 2004. The amygdala modulates memory consolidation. *Annual Review of Neuroscience* 27:1-28.
- Rao and Ballard, 1999. Predictive coding in visual cortex. *Nature Neuroscience* 2:79-88.
- McClelland, McNaughton and O'Reilly, 1995. Complementary learning systems. *Psychological Review* 102:419-457.
- Diekelmann and Born, 2010. Sleep and memory consolidation. *Nature Reviews Neuroscience* 11:114-126.
