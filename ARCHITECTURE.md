# Architecture

A deeper look at how Neuromem Ingestion is organized, for contributors and users who need more than the README.

## Data flow

```
+-----------------------------+
| Claude Code session running |
+--------------+--------------+
               |
               | session ends -> Stop hook fires
               v
+-----------------------------+     +-----------------------------+
| hooks/stop.py               |---->| ~/.neuromem/logs/<sid>.log  |
| - reads stdin JSON          |     | (background stdout/stderr)  |
| - sanity-checks transcript  |     +-----------------------------+
| - launches detached child   |
+--------------+--------------+
               |
               | python -m neuromem_ingest.cli ingest <transcript>
               v
+---------------------------------------------------------------+
| neuromem_ingest/cli.py  _run_ingest()                         |
| - preflight: import neuromem, verify transcript exists        |
| - build LLMConfig (auto-detect or --provider)                 |
| - call ingest() -> IngestionPipeline.ingest_transcript()      |
+--------------+------------------------------------------------+
               v
+---------------------------------------------------------------+
| neuromem_ingest/pipeline.py  IngestionPipeline                |
|                                                               |
|  1. transcript.parse_transcript()                             |
|     -> list[Message] (role, content, tool_name, timestamp)    |
|                                                               |
|  2. transcript.format_for_extraction()                        |
|     -> single string, tool_result blocks dropped              |
|                                                               |
|  3. extractor.extract_facts()                                 |
|     -> list[ExtractedFact] via LLM, tagged by category        |
|                                                               |
|  4. gate.reset_batch()  then per-fact loop:                   |
|     a. encoding_gate.evaluate(fact, category)                 |
|        -> EncodingDecision(should_encode, score, ...)         |
|     b. if should_encode: dedup.check_duplicate()              |
|        -> DedupDecision(action in {ADD, UPDATE, SKIP})        |
|     c. _store_fact() or _update_fact() via neuromem-core      |
|     d. append trace entry                                     |
|                                                               |
|  5. save_trace() -> ~/.neuromem/traces/<sid>.json             |
+--------------+------------------------------------------------+
               v
+---------------------------------------------------------------+
| neuromem-core (separate package)                              |
|  - Memory(path=...).add(), .update(), .search()               |
|  - SQLite + FTS5 + sqlite-vec (Model2Vec 256-dim)             |
|  - salience.compute_message_salience()                        |
|  - predictive.compute_surprise_score()                        |
+---------------------------------------------------------------+
```

The pipeline is strictly sequential. There is no batching and no parallelism across facts. See `PERF_REPORT.md` section 6 for the proposed optimizations.

---

## Module-by-module breakdown

All paths are relative to the repo root.

### `neuromem_ingest/__init__.py`

The public API surface. Exports:

- `ingest(transcript_path, user_id, db_path, gate_threshold, llm_config)` - top-level function for file-based ingestion.
- `ingest_text(text, ...)` - same thing for raw text.
- `IngestionPipeline`, `IngestionResult`, `save_trace` - pipeline class and result dataclass.
- `EncodingGate`, `EncodingDecision` - the gate, for use as a standalone filter.
- `extract_facts`, `ExtractedFact` - LLM extractor.
- `parse_transcript`, `format_for_extraction`, `Message` - transcript parser.
- `check_duplicate`, `DedupAction`, `DedupDecision` - dedup.
- `LLMConfig`, `auto_detect` - LLM backend configuration.

This is the only module most callers need to import from.

### `neuromem_ingest/transcript.py`

Parses Claude Code transcript files into a uniform `list[Message]`.

Key function: `parse_transcript(source: str | Path) -> list[Message]`. Dispatches on content shape:

- JSON array (`[...`) -> `_parse_json_array`
- JSONL (line starts with `{`) -> `_parse_jsonl`
- anything else -> `_parse_plain_text` with `Human:` / `User:` / `Assistant:` role markers

Both JSON parsers share `_extract_message(entry: dict) -> Message | None`, which handles:

- **Simplified shape:** `{"type": "human", "content": "...", "timestamp": ...}` (used by tests and external tools)
- **Real Claude Code on-disk schema:** `{"type": "user"|"assistant", "message": {"role": ..., "content": [<block>, ...]}, "timestamp": ...}` where content is a list of blocks with types `text`, `thinking`, `tool_use`, `tool_result`

The parser drops `thinking` blocks (private chain-of-thought), inlines `text` blocks, annotates `tool_use` blocks with `[tool: name]`, and re-tags user turns that contain only `tool_result` blocks as `role="tool_result"` so downstream filtering skips them. This avoids feeding tool plumbing noise to the extractor.

`format_for_extraction(messages)` joins Messages into a single conversation string for the LLM, dropping `tool_use`, `tool_result`, and `system` turns and truncating very long assistant responses to 500 characters.

### `neuromem_ingest/extractor.py`

LLM-based fact extraction.

Key function: `extract_facts(transcript: str, config: LLMConfig, max_facts: int = 50) -> list[ExtractedFact]`.

Flow:

1. Split the formatted transcript into chunks on message boundaries using a ~20,000-char budget per chunk (`_CHUNK_CHAR_BUDGET` in `extractor.py`). If the transcript fits within one chunk, that single chunk is processed.
2. Cap the chunk list at `max_chunks` (default 20) and log a warning with the exact drop ratio if the cap trips, so nothing is skipped silently.
3. For each chunk, fill `EXTRACTION_PROMPT` and call `models.complete(config, prompt, system=EXTRACTION_SYSTEM)`. A per-chunk LLM failure is logged and the remaining chunks still run, so a single mid-transcript hiccup does not wipe out the whole extraction.
4. Parse each chunk response via `_parse_extraction_response`, which handles raw JSON arrays, markdown-wrapped JSON, commentary before or after the JSON, and object wrappers like `{"facts": [...]}`.
5. On JSON parse failure, fall back to `_salvage_partial_json`, which walks the string with balanced-brace matching (correctly handling nested objects) and salvages any fact-shaped objects it can find.
6. Merge facts from all chunks and drop case-insensitive content duplicates (`_dedupe_facts_by_content`) so the same fact restated in multiple chunks does not balloon the output or waste downstream dedup LLM calls. Finally, respect the caller's `max_facts` cap.

Also exposes `extract_facts_simple(transcript)` for the no-LLM regex fallback (personal-identity patterns and preference patterns only).

`ExtractedFact` fields: `content`, `category`, `confidence`, `source_role`.

### `neuromem_ingest/encoding_gate.py`

Three-signal gate that decides whether a candidate fact is worth storing.

Key class: `EncodingGate(memory, threshold=0.30, w_novelty=0.40, w_salience=0.35, w_prediction_error=0.25, user_id="")`.

Key method: `evaluate(fact: str, category: str = "") -> EncodingDecision`.

Signals:

- **Novelty** (`_compute_novelty`): Runs `memory.search(fact, limit=5)`, takes the top-1 score, inverts it with a piecewise curve so very-high similarity (>0.8) maps to 0.05 and very-low similarity (<0.4) maps to >0.7.
- **Salience** (`_compute_salience`): Delegates to `neuromem.salience.compute_message_salience(fact, "chat")` if available. Falls back to a length-based heuristic. Adds a category boost from `_CATEGORY_SALIENCE_BOOST` (corrections 0.40, decisions 0.30, ..., general 0.05).
- **Prediction error** (`_compute_prediction_error`): Delegates to `neuromem.predictive.compute_surprise_score(fact, self._batch_facts)` if available. The `_batch_facts` set is maintained across facts in a single `ingest_transcript` call so within-batch repetition gets penalized. Falls back to a contradiction-detection heuristic (`_looks_like_update`) that looks for phrases like "no longer," "switched to," "now uses."

`reset_batch()` clears the within-batch fact cache and is called at the start of every `ingest_transcript` and `ingest_text`.

Module-level warnings are logged at import time if `neuromem.salience` or `neuromem.predictive` are unavailable, so users can tell when the gate is running degraded.

### `neuromem_ingest/dedup.py`

Two-stage deduplication adapted from Mem0.

Key function: `check_duplicate(fact, memory, user_id, config, similarity_threshold=0.15) -> DedupDecision`.

Flow:

1. `memory.search(fact, limit=3)`. If there are no results, return `ADD`.
2. If the top-1 similarity is greater than 0.92, return `SKIP` without an LLM call (near-exact duplicate).
3. If an LLM config is provided, call `_llm_dedup(fact, top.content, top.id, config)`, which sends a single prompt asking the model to return `{"action": "add|update|skip", "reason": "...", "merged": "..."}` and parses the response. LLM failures fall back to `_heuristic_dedup` so ingestion never crashes on a transient LLM issue.
4. If no LLM config, run `_heuristic_dedup` directly: subsumption check (one string contains the other), then a similarity-threshold check with update-marker detection.

The similarity threshold is deliberately low (0.15) because Model2Vec 256-dim embeddings produce compressed similarity distributions. When an LLM is available we'd rather pay one LLM call than miss a real paraphrase.

`DedupAction` is `ADD`, `UPDATE`, or `SKIP`. `DedupDecision` carries the fact, the existing id (if any), the existing content, and the reason.

### `neuromem_ingest/pipeline.py`

Orchestrator. Key class: `IngestionPipeline(memory, llm_config, user_id, gate_threshold, use_llm_dedup, db_path)`.

Constructor creates a `Memory(path=db_path)` if one is not passed in, auto-detects an LLM config if one is not passed in, and instantiates an `EncodingGate`.

`ingest_transcript(transcript_path, session_id)` is the main entry point:

1. `gate.reset_batch()`
2. `parse_transcript(transcript_path)`
3. `format_for_extraction(messages)`
4. Bail if conversation is under 50 characters.
5. `extract_facts(conversation, self.llm_config)` (or `extract_facts_simple` if no LLM)
6. Per-fact loop: `gate.evaluate` -> skip or continue -> `check_duplicate` -> `_store_fact` / `_update_fact` / record skip. Append a trace entry every iteration.
7. Return `IngestionResult` with counters and the trace.

`_store_fact(content, fact, session_id)` encodes the category as an inline tag (`[preference] content`) because neuromem-core's `Memory.add()` treats `metadata` as "reserved for future use." When possible it calls the engine-level `add()` with the `category` column populated; otherwise it falls back to client-level add.

`_update_fact(existing_id, new_content, fact, session_id)` uses `memory.update(existing_id, new_content)` via the public client API. If update fails or is unavailable, it falls back to storing as new.

`save_trace(result, output_path)` writes the trace JSON. Wraps the write in try/except so trace write failures don't crash a successful ingest.

### `neuromem_ingest/models.py`

LLM backend abstraction.

Key dataclass: `LLMConfig(provider, model, base_url, api_key, temperature, max_tokens)`.

Key functions:

- `auto_detect() -> LLMConfig` - tries Ollama, Claude CLI, OpenRouter, Anthropic in that order. Raises `RuntimeError` with a clear message if none are available.
- `hydrate_config(config) -> LLMConfig` - fills in provider-specific defaults (env vars, base URLs, default models) on a partially-populated config.
- `complete(config, prompt, system) -> str` - dispatches to `_complete_anthropic`, `_complete_claude_cli`, or `_complete_openai_compat`.

Three backends live here:

- `_complete_openai_compat` - used for Ollama, OpenRouter, generic OpenAI-compatible. Includes exponential-backoff retry (3 attempts, jittered 1s/2s/4s) for transient network errors and 5xx/429/408/URLError HTTPs. 4xx client errors fail fast.
- `_complete_anthropic` - direct Anthropic API via urllib, no SDK.
- `_complete_claude_cli` - calls the local `claude` binary with `-p --output-format json`, strips `ANTHROPIC_API_KEY` from the child env so the CLI uses its OAuth/keychain auth, and parses the JSON envelope.

`LLMError` is raised for any LLM failure. Callers (extractor, dedup) catch it and either fall back to heuristics or log and return empty.

### `neuromem_ingest/cli.py`

The `neuromem-ingest` binary entry point. One subcommand per `_run_*` function:

- `_run_ingest` - runs the full pipeline with preflight checks for neuromem-core and the transcript file.
- `_run_install` - verifies the hook files exist, builds hook config using `sys.executable`, merges into `~/.claude/settings.json` safely, calls `_merge_claude_md` to merge the template into `~/.claude/CLAUDE.md` under marker comments.
- `_run_uninstall` - removes neuromem hooks from settings.json, strips the managed CLAUDE.md block.
- `_run_status` - health check across neuromem-core import, LLM backend, installed hooks, memory DB access, trace/log directories.
- `_run_stats` - pretty-prints a trace file given its path.
- `_run_logs` - tails `~/.neuromem/logs/<session>.log`.
- `_run_trace` - pretty-prints a trace file by session id (auto-resolves the most recent if not specified).
- `_run_facts` - groups stored facts by category for the session, the most useful user-facing view.

Trace/log helpers: `_most_recent(directory, pattern)` and `_find_session_file(directory, session, suffix)` share resolution logic across trace, logs, and facts commands.

---

## How the hooks integrate with Claude Code

Claude Code loads hooks from `~/.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [{"type": "command", "command": "python /path/to/hooks/session_start.py --user josh"}],
    "UserPromptSubmit": [{"type": "command", "command": "python /path/to/hooks/user_prompt_submit.py --user josh"}],
    "Stop": [{"type": "command", "command": "python /path/to/hooks/stop.py --user josh"}],
    "PreCompact": [{"type": "command", "command": "python /path/to/hooks/compact.py --user josh"}]
  }
}
```

The install command uses `sys.executable` (the Python interpreter that ran `neuromem-ingest install`) so venv-installed hooks run in the same venv. Each hook file is a standalone Python script.

**Hook I/O contract** (from Claude Code's hook schema):

- Hooks receive JSON on stdin describing the event (`session_id`, `transcript_path`, `stop_reason`, etc.).
- Hooks may print JSON on stdout to influence Claude Code (e.g. `SessionStart` can emit `{"additionalContext": "..."}` to inject memory).
- Stderr is captured and shown to the user in some versions; we route our own logs to `~/.neuromem/logs/` to avoid spamming it.

### `hooks/stop.py`

Fires when a Claude Code session ends. Steps:

1. Read JSON from stdin. Extract `transcript_path`, `session_id`.
2. Preflight: ensure `~/.neuromem/traces/` and `~/.neuromem/logs/` exist, are writable, and have >10 MB free space. Bail with stderr message otherwise.
3. Validate the transcript has enough user messages (`NEUROMEM_MIN_MESSAGES`, default 5). Parses JSON properly instead of substring-counting.
4. Launch `python -m neuromem_ingest.cli ingest <transcript_path> ...` as a detached background subprocess. Redirect stdout and stderr to `~/.neuromem/logs/<session_id>.log`.
5. Close the parent's file handle to the log (the child has its own dup, so this is safe and prevents FD leaks).
6. If the background launch fails, fall back to inline blocking ingestion.

OS-specific detachment: `CREATE_NEW_PROCESS_GROUP` on Windows, `start_new_session=True` on POSIX.

### `hooks/session_start.py`

Fires at the start of a new Claude Code session. Calls `Memory.search()` with broad queries ("user preferences and personal information", "recent decisions and project context") and prints `{"additionalContext": "<neuromem-context>...</neuromem-context>"}` to stdout. Claude Code injects this into the initial system prompt.

### `hooks/user_prompt_submit.py`

Fires on every user message. Buffers the prompt to `~/.neuromem/buffer/<session_id>.jsonl` for potential future use (real-time extraction). Uses `fcntl.flock` for concurrent-write safety, 7-day auto-prune, and 10 MB size rotation. Session id is sanitized to alphanumeric + hyphens/underscores to prevent path traversal.

### `hooks/compact.py` (registered as the `PreCompact` event)

Fires before Claude Code compresses conversation context. The Claude Code event name is `PreCompact`; the script file is named `compact.py` for brevity. Saves a snapshot of the transcript to `~/.neuromem/snapshots/<session_id>-<timestamp>.json` so nothing is lost across compactions. Current implementation is a plain-text snapshot; a future version should run a summarization pass.

---

## How to add a new LLM backend

Two files to change: `neuromem_ingest/models.py` and, if the backend needs special availability detection, its own helper.

1. Add a new `elif` branch in `hydrate_config(config)` for your provider, setting defaults for `api_key`, `base_url`, and `model`.
2. Add detection logic to `auto_detect()` if the backend should be in the auto-pick chain (optional - users can always pass `--provider` explicitly).
3. If the backend speaks the OpenAI chat-completions schema, you are done - `_complete_openai_compat` will handle it via `base_url` and `api_key`.
4. If it has its own schema (like Anthropic or Claude CLI), add a `_complete_<name>(config, prompt, system) -> str` function that returns the string response, and dispatch to it in `complete()`.
5. Raise `LLMError` on any failure. Callers handle it.

Example: adding Gemini.

```python
# in hydrate_config
elif provider == "gemini":
    if not config.api_key:
        config.api_key = os.environ.get("GEMINI_API_KEY", "")
    if not config.base_url:
        config.base_url = "https://generativelanguage.googleapis.com/v1beta"
    if not config.model:
        config.model = "gemini-2.5-flash"

# in complete()
if config.provider == "gemini":
    return _complete_gemini(config, prompt, system)

# new function
def _complete_gemini(config: LLMConfig, prompt: str, system: str) -> str:
    # Build Gemini request, call, parse, raise LLMError on failure
    ...
```

Add a unit test in `tests/test_models_retry.py` or a new test file covering the new dispatch.

---

## How to customize the encoding gate thresholds

The gate exposes four knobs. Pass them to `EncodingGate` or `IngestionPipeline`:

```python
from neuromem_ingest import IngestionPipeline

pipe = IngestionPipeline(
    user_id="josh",
    gate_threshold=0.50,  # higher = more selective
)
pipe.gate.w_novelty = 0.50
pipe.gate.w_salience = 0.30
pipe.gate.w_prediction_error = 0.20
# recompute the normalizer after changing weights
pipe.gate._norm = pipe.gate.w_novelty + pipe.gate.w_salience + pipe.gate.w_prediction_error
```

The threshold can also be set per-run via the CLI (`--threshold 0.50`) or via the `NEUROMEM_GATE_THRESHOLD` environment variable, which the Stop hook reads and passes through.

The category salience boosts are a class-level dict (`_CATEGORY_SALIENCE_BOOST` in `encoding_gate.py`). Edit the file to re-weight how much a "correction" or "decision" bumps the salience signal compared to "technical" or "general."

---

## Relationship to neuromem-core

Neuromem Ingestion is a layer on top of [neuromem-core](https://github.com/buildingjoshbetter/neuromem-core). neuromem-core provides:

- `neuromem.Memory(path=...)` - the public storage client with `add`, `update`, `search`, `get_all`.
- `neuromem.salience.compute_message_salience(content, modality)` - length, numbers, dates, life-events scoring. The encoding gate delegates to it.
- `neuromem.predictive.compute_surprise_score(content, existing_facts)` - information-theoretic surprise. The encoding gate delegates to it.
- `neuromem.predictive.extract_facts(text)` - tokenizer for the batch cache. The gate uses it to build its `_batch_facts` set.
- SQLite + FTS5 + sqlite-vec storage with a Model2Vec-256 embedding model for vector search.

The ingestion package does not touch neuromem-core's internals directly except through the documented client surface and the two scoring helpers. If neuromem-core is missing, the CLI fails fast with an actionable error; if only the scoring helpers are missing, the gate logs a warning and falls back to internal heuristics.

Version pin: `neuromem-core>=0.1.3,<0.3.0` in `pyproject.toml`. The wide range reflects the fact that we only touch stable public API.
