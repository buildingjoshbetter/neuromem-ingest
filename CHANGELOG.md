# Changelog

All notable changes to `neuromem-ingest` are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/).

## [0.2.0] — 2026-04-05

First release positioned for public PyPI ship. Represents a full "ready for
strangers" push covering two internal audit rounds, a live end-to-end test
against real Claude Code transcripts, performance and edge-case robustness
reports from dedicated sub-agents, a fresh-eyes skeptical review that caught
three ship-blocking bugs previous audits missed, and two parallel fix passes.
Test suite grew from 53 to 107 passing with dedicated regression tests for
every fix. All four lifecycle hooks were live-verified against Claude Code's
real stdin payload format. The Stop hook was live-run against an 8 MB real
session transcript and produced 50 extracted facts / 32 stored / 10 updated
/ 8 skipped-as-duplicate — full pipeline observable end-to-end on real data.

### Fixed (Fresh-eyes Review — Round 4 Blockers and HIGH fixes)

- **`neuromem_ingest/cli.py` + installer migration** — the Claude Code hook event name is `PreCompact`, not `compact`. The installer now registers the correct event name in `~/.claude/settings.json`, and an idempotent migration rewrites existing `"compact"` entries to `"PreCompact"` on upgrade so existing users are fixed silently. The script file keeps its short `compact.py` name; only the event key in settings.json changes.
- **Wheel packaging** — `hooks/` was previously shipped as a top-level package next to `neuromem_ingest/`, which made it impossible to locate from an installed wheel. Moved to `neuromem_ingest/hooks/` so the installer can resolve hook scripts via `importlib.resources` from any install layout. `CLAUDE_TEMPLATE.md` is now force-included in the sdist/wheel via `pyproject.toml` data-files so `install` can merge it on fresh installs.
- **Installer `--user`/`--db` arguments are now threaded through to the hook commands.** Previously the CLI accepted `--user` and `--db` but the values were dropped on the floor: the generated hook commands were hardcoded with neither flag, so every hook ran with default user/db regardless of install options. The generated `command` strings now interpolate the user and db path so `neuromem-ingest install --user josh --db /custom/path.db` produces a working install.
- **Concurrent Stop hooks no longer lose facts.** When two Claude Code sessions ended at nearly the same second, two ingest subprocesses could both read the same pre-dedup state, both decide ADD, and clobber each other's write. Pipeline now sets `PRAGMA busy_timeout=10000` on the SQLite connection and wraps the dedup→store critical section in a `filelock` against `~/.neuromem/.ingest.lock`, so concurrent hooks serialize at the dedup boundary.
- **`neuromem_ingest/cli.py` — `shlex.quote` on installer command interpolation.** User-supplied `--user` and `--db` values are now shell-quoted when interpolated into the hook command string to prevent argument-injection via adversarial paths.
- **`neuromem_ingest/hooks/compact.py` — session_id inlined into content.** The PreCompact hook previously passed the session id via a `metadata` kwarg that `Memory.add()` silently discarded (it is "reserved for future use" per neuromem-core's client API). Session id is now embedded in the stored content string so it survives.
- **`neuromem-ingest status` uses `memory.stats()` instead of a nonexistent `get_count`.** The previous implementation called a helper that does not exist on any `Memory` build, which reported the memory count as `?` for every user. Now uses the documented public API.
- **Dedup JSON parser reuses the extractor's balanced-bracket walker.** The two modules previously had drifted copies of the JSON salvage logic; dedup's version did not handle nested braces correctly, which caused rare ADD defaults on well-formed but deeply nested LLM responses. Extracted into a shared helper and both call sites now behave identically.
- **`neuromem-ingest trace` sanitizes the session argument for path traversal.** Previously `trace ../../etc/passwd` would attempt to read outside `~/.neuromem/traces/`. The session string is now restricted to alphanumerics, hyphens, and underscores.

### Added (Fresh-eyes Review — Round 4)

- **`ingest()` and `ingest_text()` wrappers accept `session_id`.** Programmatic callers can now attach a session id to an ingest run without having to invoke `IngestionPipeline` directly. The session id is propagated all the way through to the trace file name and the per-fact trace entries.
- **`--session` flag on the CLI `ingest` subcommand.** Backfill scripts can now tag historical transcripts with a stable session id so the resulting trace lands at a predictable path.

### Docs (Fresh-eyes Review — Round 4)

- **Removed all stale 30K-truncation references from `README.md`, `PERF_REPORT.md`, `ARCHITECTURE.md`, and the CHANGELOG.** Replaced with the chunked-extraction description that matches the current implementation (20K chars/chunk, max 20 chunks, cross-chunk dedup, warning on cap).
- **Promoted the per-fact encoding trace as the README's hero feature.** Previously buried as one CLI subcommand in a list; it is now the first differentiating claim near the top of the README with a literal example of a trace entry.
- **Updated the README's test count from 53 to 76** to match the current passing test suite.
- **Event name corrected across all docs.** Every mention of the Claude Code `compact` event has been rewritten to `PreCompact`. The script filename (`compact.py`) is unchanged.

### Added (v1.0 Launch Documentation + Round 3 Hardening)

- **`claude_cli` LLM backend** — zero-key path that uses the local `claude` binary from a Claude Code subscription. Added to `neuromem_ingest/models.py` via `_complete_claude_cli`, `_claude_cli_available`, and a new branch in `hydrate_config`/`auto_detect`. Auto-detect priority is now: Ollama → Claude CLI → OpenRouter → Anthropic. The child subprocess has `ANTHROPIC_API_KEY` stripped from its environment so the CLI uses its OAuth/keychain auth rather than a stale API key.
- **Real Claude Code schema support in the transcript parser** — `_extract_message` now handles the on-disk shape where the outer entry is `{"type": "user"|"assistant", "message": {"role": ..., "content": [<block>, ...]}}` and the inner content is a list of blocks with types `text`, `thinking`, `tool_use`, `tool_result`. Thinking blocks are dropped (private chain-of-thought, not conversation). User turns whose content is entirely `tool_result` blocks are re-tagged `role="tool_result"` so `format_for_extraction` filters them out instead of feeding tool plumbing JSON to the extractor.
- **Real-format regression test fixture** (`tests/test_transcript_real_format.py`) — parses a captured production-shape Claude Code JSONL and asserts the extractor sees the right content.
- **`ARCHITECTURE.md`** — deep-dive module reference for contributors: data flow diagram, per-module breakdown, hook integration, how to add an LLM backend, how to customize the gate, relationship to neuromem-core.
- **`docs/EXAMPLES.md`** — 10 copy-pasteable recipes covering the four LLM backends, programmatic API, batch backfill, trace inspection, gate threshold tuning, and standalone encoding-gate use.
- **`docs/COMPARISON.md`** — technical, honest comparison with Mem0, Zep/Graphiti, Supermemory, Letta/MemGPT, LangMem, EverMemOS. Includes a decision guide for picking the right system.
- **README rewrite for v1.0 public launch** — full quickstart, CLI reference with example output per subcommand, LLM backend table, performance characteristics summary, known limitations, troubleshooting, FAQ, comparison pointers, license and contributing.

### Fixed (v1.0 Launch — Edge Case Hardening)

Four filesystem-boundary bugs surfaced by the edge-case sweep in `EDGE_CASE_REPORT.md`. All are in the "trust the filesystem will work, crash if it does not" family. Fixes applied in a separate code pass; this entry documents them.

- **`neuromem_ingest/transcript.py` — unreadable file silently parsed as inline content (Bug #1).** When a string path pointed at an existing file that could not be read (permissions, broken symlink), `parse_transcript` caught the `PermissionError`/`OSError` and fell back to treating the path *string* as conversation content. A confirmed existing file that cannot be read now logs an error and returns `[]`.
- **`neuromem_ingest/pipeline.py` — `sqlite3.OperationalError: database is locked` crashed the ingest CLI (Bug #2).** Any concurrent process holding an exclusive lock on the DB propagated a bare stack trace out of `_store_fact`. The store/update paths now catch `sqlite3.OperationalError` specifically and either retry briefly or fail with a clear `ERROR: Neuromem database is currently locked` message.
- **`neuromem_ingest/pipeline.py` — `save_trace` crashed the process on non-writable trace directory (Bug #3).** Ingestion succeeded and facts were persisted, but a `PermissionError` writing the trace file propagated out with exit code 1. Callers watching exit codes would assume the ingestion failed and retry, causing duplicate work. `save_trace` now logs a warning and continues when the trace directory is not writable.
- **`neuromem_ingest/cli.py` — DB path preflight before LLM extraction (Bug #4).** Previously, a non-writable DB directory was only discovered deep in `_store_fact` after the LLM extraction call had already spent tokens. The CLI now preflights the DB path before running any ingestion, failing with exit code 2 if the directory is missing, non-writable, or the DB cannot be opened. Cost: one `sqlite3.connect` call before the pipeline starts. Benefit: paid LLM calls are no longer burned on a bad path.

### Fixed (Silent truncation — now chunked)

- **`neuromem_ingest/extractor.py`** — replaced the old hard-trim-at-30K-chars behavior with a chunking extractor that splits on message boundaries at a ~20K-char-per-chunk budget, runs one LLM call per chunk, merges and deduplicates facts across chunks by content, and caps the chunk count at 20 by default (configurable via `max_chunks`). When the cap trips, a warning logs the exact drop ratio so nothing is lost silently. See `extractor.py` lines 85-248 for the implementation. Facts from the tail of long conversations are no longer dropped without signal.

### Fixed (Dedup LLM fallthrough)

- **`neuromem_ingest/dedup.py`** — `_llm_dedup` now explicitly catches `LLMError` and `Exception` and falls back to `_heuristic_dedup` on failure, rather than letting a transient LLM error skip dedup entirely (which previously degenerated to `ADD` and caused duplicate-fact accumulation on unstable networks).

### Added (Round 2 — Production Follow-up)

- **`neuromem-ingest logs [--tail N] [--session ID] [--list]`** — tail recent hook log files from `~/.neuromem/logs/` without leaving the terminal. Use `--list` to see all sessions with timestamps and sizes.
- **`neuromem-ingest trace [SESSION] [--raw]`** — show the full per-fact decision trace for a session (defaults to the most recent). Each fact shows its action (stored/updated/skipped), category, and the gate scores (novelty, salience, prediction error, total).
- **`neuromem-ingest facts [SESSION] [--all] [--category CATEGORY]`** — the Visionary's minimum viable differentiator. Shows which facts were stored during a session, grouped by category. `--all` includes gate-skipped facts; `--category` filters to one class.
- **CLAUDE.md auto-merge on install** — `neuromem-ingest install` now merges the CLAUDE_TEMPLATE.md memory-aware instructions into `~/.claude/CLAUDE.md` using marker comments for safe round-tripping. Existing user content outside the markers is preserved. A `.bak` backup is created before any modification.
- **CLAUDE.md block removed on uninstall** — `neuromem-ingest uninstall` now also removes the neuromem-managed section from `~/.claude/CLAUDE.md`.
- **GitHub Actions CI workflow** (`.github/workflows/ci.yml`) — matrix test on macOS + Linux across Python 3.10/3.11/3.12/3.13, Windows smoke test, ruff lint, and a distribution build with `twine check`.
- **Integration test suite** (`tests/test_integration.py`) — full pipeline E2E against a realistic synthetic Claude Code transcript fixture. Verifies parse→extract→gate→dedup→store and that `reset_batch()` is wired correctly.
- **Retry logic unit tests** (`tests/test_models_retry.py`) — covers the new exponential-backoff retry path in `models.py`, including classification of retryable vs fatal exceptions (5xx/429/408/URLError → retry; 4xx client errors → fail fast).
- **Pipeline reset tests** (`tests/test_pipeline_reset.py`) — verifies `ingest_transcript()` calls `gate.reset_batch()` at the start so batch state doesn't leak across runs.
- **CLI preflight tests** (`tests/test_cli_preflight.py`) — covers the new `_run_ingest` neuromem-core import check, status/logs/trace command graceful handling of missing directories.
- **Sample Claude Code transcript fixture** (`tests/fixtures/sample_claude_code_transcript.json`) — 13-turn realistic conversation for integration testing without needing a real Claude Code session.

### Fixed (Round 2 — Production Audit)

- **hooks/stop.py**: Fixed file handle leak on background subprocess launch — the log file is now explicitly closed in the parent after `Popen` inherits its dup (prevents FD exhaustion on long sessions)
- **hooks/stop.py**: Added Windows compatibility — uses `CREATE_NEW_PROCESS_GROUP` on Windows instead of the POSIX-only `start_new_session=True`
- **hooks/stop.py**: Added preflight check for writable trace/log directories and available disk space — fails early with a clear stderr message instead of silently losing work
- **neuromem_ingest/pipeline.py**: Wired `EncodingGate.reset_batch()` into `ingest_transcript` so batch-level prediction-error state doesn't pollute across transcripts
- **neuromem_ingest/cli.py**: Added neuromem-core import preflight to `ingest` command — gives an actionable error message ("pip install neuromem-core") instead of a deep ModuleNotFoundError
- **neuromem_ingest/cli.py**: Added explicit `RuntimeError` handling for missing LLM backend — exits with clear message instead of stack trace
- **neuromem_ingest/models.py**: Added retry logic with exponential backoff (3 attempts, jittered) for transient network failures (URLError, timeout, 429, 5xx) — transient hiccups no longer cause memory bloat
- **neuromem_ingest/encoding_gate.py**: `_compute_salience` now passes `modality="chat"` to `compute_message_salience` — preserves the modality signal neuromem's salience layer uses
- **neuromem_ingest/encoding_gate.py**: Module-level fallback warning logged at import when `neuromem.salience` or `neuromem.predictive` are unavailable — users can now tell when the gate is running degraded

### Changed

- **README.md**: Removed the Craik & Lockhart "levels of processing" reference from the architecture diagram — the code does LLM extraction, not actual depth-of-processing encoding
- **README.md**: Added Troubleshooting section (no LLM backend, logs location, how to uninstall)
- **encoding_gate.py**: Renamed module docstring heading from "Hippocampal Encoding Gate" to "Encoding Gate (Inspired by Hippocampal Novelty Detection)" and expanded the honesty note to preempt "it's just a weighted sum" critique
- **pyproject.toml**: Added classifiers, keywords, project URLs, and a wide neuromem-core version pin (`>=0.1.3,<0.3.0`)

### Security

- **hooks/user_prompt_submit.py**: Session ID is now sanitized (alphanumeric + hyphens/underscores, max 64 chars) to prevent path traversal via adversarial hook input (added in round 1, documented here)

## [0.1.0] — 2026-04-04

Initial release. Built in one overnight session with a 5-persona multi-reviewer audit.

### Added

- **Ingestion pipeline** (`neuromem_ingest/pipeline.py`): Full cold-path orchestrator that parses a conversation transcript, extracts atomic facts, filters them through the encoding gate, deduplicates, and stores the survivors
- **Encoding gate** (`neuromem_ingest/encoding_gate.py`): Three-signal memory filter (novelty + salience + prediction error) that delegates to `neuromem.salience.compute_message_salience` and `neuromem.predictive.compute_surprise_score` when available; heuristic fallback otherwise
- **Fact extractor** (`neuromem_ingest/extractor.py`): LLM-based atomic fact extraction with category classification (personal / preference / decision / correction / temporal / technical / relationship) plus a regex-based heuristic fallback
- **Deduplication** (`neuromem_ingest/dedup.py`): Mem0-style two-stage dedup — vector similarity search followed by LLM ADD/UPDATE/SKIP decision with graceful fallback to heuristic dedup on LLM failure
- **Transcript parser** (`neuromem_ingest/transcript.py`): Handles Claude Code JSON array, JSONL, and plain text formats with role detection
- **LLM adapter** (`neuromem_ingest/models.py`): Auto-detects Ollama → OpenRouter → Anthropic; unified `complete()` API; raises typed `LLMError` on failure
- **4 Claude Code hooks**:
  - `hooks/session_start.py` — injects relevant memories as `additionalContext` at session start
  - `hooks/user_prompt_submit.py` — buffers user messages with file locking and 7-day auto-prune
  - `hooks/stop.py` — triggers background fact extraction after each session
  - `hooks/compact.py` — saves context snapshot before Claude Code compresses conversation
- **CLI commands**:
  - `neuromem-ingest ingest <transcript>` — process a transcript file
  - `neuromem-ingest install [--user] [--db] [--dry-run]` — register all 4 hooks in Claude Code settings.json
  - `neuromem-ingest status` — health check: neuromem-core version, LLM backend, hook installation, memory count
  - `neuromem-ingest uninstall [--dry-run]` — remove neuromem hooks from settings.json
  - `neuromem-ingest stats <trace>` — view per-fact decision trace from a previous run
- **Biomimetic-inspired encoding** — novelty detection via vector similarity, salience modulation via category weighting + neuromem's scoring, prediction error via information-theoretic surprise. See `AUDIT_REPORT.md` for the honest framing and round 1 audit findings.
- **23 unit tests** covering transcript parsing, extraction, encoding gate, deduplication, and JSON salvage
- **CLAUDE_TEMPLATE.md** — in-conversation memory instructions for Claude

### Fixed (Round 1 — Initial Audit)

Fixed 14 critical/high bugs identified by the initial 5-persona audit. See `AUDIT_REPORT.md` for the full list, including metadata handling, private API access, silent LLM failures, subprocess visibility, and the keyword-theater critique of the original encoding gate.
