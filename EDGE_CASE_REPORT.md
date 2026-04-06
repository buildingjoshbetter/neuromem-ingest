# Neuromem-Ingest Edge Case & Robustness Report

**Date:** 2026-04-05
**Tested by:** Automated edge-case sweep
**Binary:** `/Users/j/Desktop/neuromem-ingestion/.venv/bin/neuromem-ingest`
**Provider:** `claude_cli` (zero cost, local)
**Scope:** Measurement only — no source code was modified.

---

## 1. Summary Table

Legend: PASS = graceful handling (error logged or clean exit); FAIL = unhandled exception, silent corruption, or unclear error.

| # | Case | Expected | Actual | Exit | Result |
|---|------|----------|--------|------|--------|
| 1 | Empty file (0 bytes) | Graceful "empty transcript" | `INFO Empty transcript, nothing to ingest`; 0 facts; trace written | 0 | PASS |
| 2 | Single blank line (`\n`) | Graceful "empty transcript" | `INFO Empty transcript, nothing to ingest` | 0 | PASS |
| 3 | Corrupted JSON (`{"type":"user","message":{ INVALID`) | Log warning, skip malformed lines | `INFO Empty transcript, nothing to ingest` (JSONDecodeError silently swallowed in `_parse_jsonl`) | 0 | PASS |
| 4 | Valid JSON, wrong schema (`{"foo":"bar"}`) | Filter out, no facts | `INFO Empty transcript, nothing to ingest` | 0 | PASS |
| 5 | All `file-history-snapshot` entries | Filter out, no facts | `INFO Empty transcript, nothing to ingest` | 0 | PASS |
| 6 | Tool-only conversation (no text) | Filter out or "too short" | `INFO Transcript too short for extraction (48 chars)` | 0 | PASS |
| 7 | Non-existent path | Clear error, non-zero exit | `ERROR: transcript file not found: /tmp/does_not_exist.jsonl` | 2 | PASS |
| 8 | Unreadable file (`chmod 000`) | Clear permission error | **Silently treated file path as content; 0 facts "too short"** — see Bug #1 | 0 | **FAIL** |
| 9 | Path with spaces (`/tmp/has spaces.jsonl`) | Works normally | 3 facts stored, trace written | 0 | PASS |
| 10 | UTF-8 with emoji, RTL, ZWJ, null bytes | Processed normally | 6 facts stored including "User's name is José", "Lives in Austin" | 0 | PASS |
| 11 | Giant 1 MB single message | Works, possibly slow | 2 facts extracted in 10.6s, no memory issue | 0 | PASS |
| 12 | Two concurrent ingests, same DB | No lock errors, no corruption | Both exit 0, DB consistent. **Note:** dedup logic in process B *overwrote* process A's "Austin" with "Seattle" (design, not corruption) — see Note 1 | 0 / 0 | PASS (with caveat) |
| 13 | DB locked by external process | Clear "DB is locked" error | **Unhandled `sqlite3.OperationalError: database is locked`** with full stack trace — see Bug #2 | 1 | **FAIL** |
| 14 | Trace directory not writable (`chmod 555`) | Log warning, continue | Ingestion succeeded + facts stored, then **unhandled `PermissionError`** in `save_trace` with full stack trace — see Bug #3 | 1 | **FAIL** |
| 15 | DB directory not writable (`chmod 555`) | Fail fast with clear error | **Unhandled `sqlite3.OperationalError: unable to open database file`** — and worse, the failure happens AFTER the LLM extraction call completes (wasted work) — see Bug #4 | 1 | **FAIL** |
| 16 | `claude` CLI not on PATH | Clear "claude CLI not found" error | `ERROR LLM extraction failed (claude_cli): claude CLI not found on PATH. Install Claude Code or choose a different --provider.` — **but exit code 0** (arguable) — see Note 2 | 0 | PASS |
| 17 | LLM returns empty response | — | Skipped (not mockable in this sweep) | — | SKIP |
| 18 | LLM returns non-JSON garbage | — | Skipped (not mockable in this sweep) | — | SKIP |

**Robustness score (excluding skipped 17/18): 12/16 PASS = 75%**
If you include skipped cases in the denominator: **12/18 = 67%**

---

## 2. Bugs Found

### Bug #1 — Unreadable file silently parsed as inline content (Test 8)

**Severity:** Medium. Silent data corruption risk. In this specific instance the content is short enough to be filtered by the `<50 chars` guard, but a long path (or a symlink chain that's unreadable) could slip through and be persisted as if it were a user message.

**Reproduction:**
```bash
cp /tmp/valid_small.jsonl /tmp/unreadable.jsonl
chmod 000 /tmp/unreadable.jsonl
.venv/bin/neuromem-ingest ingest /tmp/unreadable.jsonl --provider claude_cli \
  --db /tmp/edge_08.db --trace /tmp/edge_08.json -v
```

**Observed output (stderr):**
```
INFO Parsing transcript: /tmp/unreadable.jsonl
INFO Transcript too short for extraction (32 chars)
```

**Root cause:** `neuromem_ingest/transcript.py:56-66`. When `source` is a string pointing to a file that `exists()` and `is_file()` returns True, `candidate.read_text(...)` is called inside a `try` block whose `except (OSError, ValueError)` catches `PermissionError` (which is a subclass of `OSError`) and silently assigns `text = source` — the path string itself. That string then flows through `_parse_plain_text`, producing a fake `Message(role='unknown', content='/tmp/unreadable.jsonl')`.

**Verified directly:**
```python
from neuromem_ingest.transcript import parse_transcript
msgs = parse_transcript('/tmp/unreadable.jsonl')  # chmod 000
# msgs == [Message(role='unknown', content='/tmp/unreadable.jsonl', ...)]
```

**Recommended fix:** In `transcript.py` string branch, distinguish "path exists but unreadable" from "string is not a path". If `candidate.exists() and candidate.is_file()` returns True, a `read_text` failure should either raise, return `[]`, or log an error — never silently fall back to treating the path string as content.

```python
# transcript.py _parse_transcript string branch
if candidate.exists() and candidate.is_file():
    try:
        text = candidate.read_text(encoding="utf-8", errors="replace")
    except (PermissionError, OSError) as e:
        log.error("Cannot read transcript file %s: %s", candidate, e)
        return []
else:
    text = source
```

Also, the CLI preflight at `cli.py:114` only checks `Path(args.transcript).exists()` — it should also check `os.access(path, os.R_OK)` and refuse with exit 2 if unreadable.

---

### Bug #2 — `sqlite3.OperationalError: database is locked` crashes with stack trace (Test 13)

**Severity:** High. Any concurrent process holding an exclusive lock on the Neuromem DB will crash the ingest CLI with an uncaught exception. This is a very plausible scenario in production since Claude Code hooks fire on every Stop event and ingestion is typically backgrounded.

**Reproduction:**
```bash
# Terminal 1: hold exclusive lock
python -c "
import sqlite3, time
c = sqlite3.connect('/tmp/edge_13.db')
c.execute('BEGIN EXCLUSIVE')
c.execute('CREATE TABLE IF NOT EXISTS x (id INT)')
c.execute('INSERT INTO x VALUES (1)')
time.sleep(120)
"

# Terminal 2: ingest into same DB
.venv/bin/neuromem-ingest ingest /tmp/valid_small.jsonl \
  --provider claude_cli --db /tmp/edge_13.db --trace /tmp/edge_13.json -v
```

**Stack trace (abbreviated):**
```
File ".../neuromem_ingest/pipeline.py", line 322, in _store_fact
    self.memory.add(...)
File ".../neuromem/client.py", line 65, in add
    result = self._engine.add(...)
File ".../neuromem/engine.py", line 253, in _ensure_connection
    self.conn = create_db(self.db_path)
File ".../neuromem/storage.py", line 165, in create_db
    conn.execute("PRAGMA journal_mode=WAL")
sqlite3.OperationalError: database is locked
Exit code: 1
```

**Recommended fix:** Wrap the LLM extraction → dedup → store loop in `pipeline.py:109-230` with exception handling that catches `sqlite3.OperationalError` (specifically "database is locked" / "unable to open database file") and either:
1. Retry with exponential backoff (3 attempts, 1-5s), or
2. Fail fast with a clear `ERROR: Neuromem database is currently locked by another process. Try again shortly.` and `sys.exit(4)`.

Also consider adding a preflight check in `cli.py` that opens the DB with `PRAGMA busy_timeout=5000` (5s) before spending LLM calls. Better still: set `busy_timeout` when opening so SQLite auto-retries transparently.

---

### Bug #3 — Non-writable trace directory causes post-success crash (Test 14)

**Severity:** Medium. Ingestion succeeds, memories are persisted, but the process exits 1 with a traceback. A caller watching exit codes will think the ingestion failed and might retry, causing duplicate work and duplicate facts in the DB.

**Reproduction:**
```bash
mkdir -p /tmp/edge_14_tracedir
chmod 555 /tmp/edge_14_tracedir
.venv/bin/neuromem-ingest ingest /tmp/valid_small.jsonl --provider claude_cli \
  --db /tmp/edge_14.db --trace /tmp/edge_14_tracedir/trace.json -v
# Exit 1. Stderr has stack trace. But /tmp/edge_14.db DOES contain 3 new facts.
```

**Stack trace:**
```
File ".../neuromem_ingest/cli.py", line 149, in _run_ingest
    save_trace(result, args.trace)
File ".../neuromem_ingest/pipeline.py", line 367, in save_trace
    Path(output_path).write_text(json.dumps(data, indent=2), encoding="utf-8")
...
PermissionError: [Errno 13] Permission denied: '/tmp/edge_14_tracedir/trace.json'
```

**Recommended fix:** In `pipeline.py:353` `save_trace`, wrap the write in try/except and log a warning instead of crashing:

```python
def save_trace(result: IngestionResult, output_path: str | Path) -> None:
    data = {...}
    try:
        Path(output_path).write_text(json.dumps(data, indent=2), encoding="utf-8")
        log.info("Trace saved to %s", output_path)
    except (PermissionError, OSError) as e:
        log.warning("Could not write trace file %s: %s (ingestion succeeded)", output_path, e)
```

Alternatively, handle the exception in `cli.py:148-149` so the ingestion's exit code isn't contaminated by trace-write failures.

---

### Bug #4 — Non-writable DB directory crashes AFTER LLM call completes (Test 15)

**Severity:** High (cost) + medium (UX). The DB file can't be opened, but this is only discovered deep in `_store_fact` — after `extract_facts(...)` has already run, consuming an expensive LLM call. A user running this against a paid Anthropic/OpenRouter endpoint pays real money before learning their DB path is bad.

**Reproduction:**
```bash
mkdir -p /tmp/edge_15_dbdir
chmod 555 /tmp/edge_15_dbdir
.venv/bin/neuromem-ingest ingest /tmp/valid_small.jsonl --provider claude_cli \
  --db /tmp/edge_15_dbdir/memories.db --trace /tmp/edge_15.json -v
```

**Stack trace (abbreviated):**
```
File ".../neuromem_ingest/pipeline.py", line 204, in ingest_transcript
    self._store_fact(dedup.fact, fact, session_id)
File ".../neuromem_ingest/pipeline.py", line 322, in _store_fact
    self.memory.add(...)
File ".../neuromem/engine.py", line 253, in _ensure_connection
    self.conn = create_db(self.db_path)
File ".../neuromem/storage.py", line 164, in create_db
    conn = sqlite3.connect(str(db_path))
sqlite3.OperationalError: unable to open database file
```

Note: with `claude_cli` this is zero-cost, but with `--provider anthropic` or `--provider openrouter` the crash happens after the paid extraction call returns. The underlying `neuromem.Memory` uses lazy connection, so `Memory(path=db_path)` succeeds and the failure is deferred.

**Recommended fix:** Add a DB preflight check in `cli.py:_run_ingest` before calling `ingest(...)`:

```python
# After transcript file check, before ingest()
from pathlib import Path
import os
if args.db:
    db_path = Path(args.db).expanduser().resolve()
    parent = db_path.parent
    try:
        parent.mkdir(parents=True, exist_ok=True)
    except (PermissionError, OSError) as e:
        print(f"ERROR: cannot create DB directory {parent}: {e}", file=sys.stderr)
        sys.exit(2)
    if not os.access(parent, os.W_OK):
        print(f"ERROR: DB directory {parent} is not writable", file=sys.stderr)
        sys.exit(2)
    # Try opening the DB briefly to shake out permission errors
    import sqlite3
    try:
        conn = sqlite3.connect(str(db_path))
        conn.execute("PRAGMA user_version")
        conn.close()
    except sqlite3.OperationalError as e:
        print(f"ERROR: cannot open DB {db_path}: {e}", file=sys.stderr)
        sys.exit(2)
```

This catches Bug #2, Bug #4, and any other DB-related failures before spending LLM calls.

---

## 3. Notes (not bugs, but worth flagging)

### Note 1 — Concurrent ingest dedup overwrites cross-session facts (Test 12)

When two processes ingest against the same DB and both extract a fact in the same category (e.g., "user's city"), the dedup logic will classify the second one as a duplicate and UPDATE the first. In Test 12, process B's "Lives in Seattle" overwrote process A's "Lives in Austin, Texas" at DB row id=1, even though they came from different conversations.

**This is design, not a bug** — the dedup module is doing what it's told. But it means concurrent ingests aren't strictly additive; the later writer wins. If two hooks fire simultaneously from different Claude Code sessions, memory loss is possible. Consider adding a session-scoped tag or a temporal buffer to prevent cross-session overwrites.

### Note 2 — Exit code 0 when LLM backend is missing (Test 16)

When `claude` is not on PATH, the pipeline correctly logs:
```
ERROR LLM extraction failed (claude_cli): `claude` CLI not found on PATH.
```

But exits with code 0 because `facts = []` is a valid (if unhelpful) result. A script that pipes ingest output and checks `$?` would think everything was fine. Consider returning exit 3 or similar when the requested `--provider` explicitly fails to initialize.

### Note 3 — Corrupted JSON lines silently dropped (Test 3)

In `_parse_jsonl` (`transcript.py:116`), `json.JSONDecodeError` triggers a bare `continue` with no logging. For a file that's entirely corrupted this results in "Empty transcript" which is fine, but for a mixed file with a few bad lines users get no warning that some data was dropped. Consider `log.warning("Skipping malformed JSONL line %d: %s", lineno, e)` at DEBUG/WARN level.

### Note 4 — Preflight for `neuromem-core` is good

The CLI preflights `import neuromem` at `cli.py:102-111` with a clear "pip install neuromem-core" error. This pattern should be extended to DB path and transcript readability checks.

---

## 4. Recommended Fix Priorities

| Priority | Fix | Affects tests |
|----------|-----|---------------|
| **P0** | DB preflight (open-and-close test before LLM extraction) | #13, #15 |
| **P0** | `sqlite3.OperationalError` handling in `pipeline._store_fact` and `_update_fact` | #13 |
| **P1** | `save_trace` should not raise on trace write failure | #14 |
| **P1** | Transcript parser: fail loudly when a known file is unreadable | #8 |
| **P2** | CLI preflight: `os.access(transcript, R_OK)` in addition to `.exists()` | #8 |
| **P2** | Exit non-zero when LLM backend fails to initialize | #16 |
| **P3** | Log warning for malformed JSONL lines | #3 |
| **P3** | Consider session-scoped dedup to prevent cross-session overwrites | #12 |

---

## 5. Final Score

**Robustness: 12 / 16 PASS = 75%** (excluding 2 skipped LLM-mock tests)

**Breakdown:**
- Input parsing: 10/11 PASS (only Bug #1 for unreadable file)
- Concurrent / filesystem: 1/4 PASS (Bugs #2, #3, #4 all around filesystem / DB errors)
- LLM backend: 1/1 PASS (missing CLI handled cleanly)

The pipeline is **robust on happy-path and most malformed inputs** but has a **weak boundary around filesystem and DB error handling**. All 4 bugs are in the same family: "trust that the filesystem will work, crash if it doesn't." A single DB preflight + a try/except around trace/store writes would push the score to 16/16.
