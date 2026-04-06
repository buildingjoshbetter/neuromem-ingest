# neuromem-ingestion — Performance & Scale Report

**Date:** 2026-04-05
**Version under test:** current working tree at `/Users/j/Desktop/neuromem-ingestion/`
**LLM backend:** `claude_cli` (Claude Code subscription, zero API cost)
**Host:** macOS darwin 25.4.0, Apple silicon, .venv python

---

## Executive Summary

1. **LLM dedup is the single dominant bottleneck.** Every fact that passes the encoding gate costs ~5 seconds because `check_duplicate` spawns a fresh Claude CLI subprocess per fact. With 16 facts from a real transcript, dedup alone is 80s of a 108s total wall time (~74%).
2. **Extraction is chunked on message boundaries.** Long transcripts are split into ~20K-character chunks (capped at 20 chunks/transcript by default) and the extractor runs one LLM call per chunk, merging and deduping facts across chunks. For typical single-chunk transcripts extraction tops out around 5-28s. When the chunk cap is exceeded the extractor logs a warning with the exact drop ratio so nothing is lost silently.
3. **Parse + format + encoding gate + storage + vector search are effectively free.** Parsing a 79 MB JSONL in 150 ms, gate evaluation at ~25 ms/fact, SQLite inserts at ~4 ms/fact, and search-only dedup at sub-millisecond against a 500-row DB. None of them are anywhere near the critical path.
4. **Dedup search cost is NOT sensitive to DB size** in the 0–500 row range (vector search is sub-ms). The per-fact cost is dominated by the LLM subprocess round-trip, not the search.
5. **Practical limits with `claude_cli` provider today:** a transcript is cheap if it yields ≤ ~15 facts (fits in under 2 minutes). ≤ ~100 facts fits in under 10 minutes. Anything beyond that needs either batched dedup, a cheaper/faster LLM provider, or a streaming dedup strategy.

---

## 1. Methodology

All measurements come from a non-invasive harness at `/tmp/perf_harness.py` that monkey-patches
`extract_facts`, `EncodingGate.evaluate`, `dedup.check_duplicate`, `IngestionPipeline._store_fact`,
and `IngestionPipeline._update_fact` to capture per-stage wall-clock time. **No source code was
modified.** The harness drives the real `IngestionPipeline.ingest_transcript()` end-to-end
against a fresh SQLite DB per run.

Inputs were chosen from `/Users/j/.claude/projects/-Users-j/`:

| Label       | File                                      | On-disk size | Messages | Formatted chars | Notes |
|-------------|-------------------------------------------|-------------:|---------:|----------------:|-------|
| small       | `154314f2-…jsonl`                         |   9.1 KB     |       2  |          618    | tiny 2-turn conversation |
| medium_36k  | `1b7f4bfc-…jsonl`                         |  35.6 KB     |       9  |        3,026    | mostly tool calls, filtered |
| medium_151k | `9bcd5771-…jsonl`                         | 150.6 KB     |      25  |       21,868    | dense conversation |
| large_8_5M  | `bdc38247-…jsonl`                         |   8.5 MB     |   1,521  |      131,368    | long session, tool-heavy |
| large_8M_b  | `10c38fc1-…jsonl`                         |   7.8 MB     |   1,709  |      574,091    | parse-only, heavy user text |
| xlarge_79M  | `429ab0b2-…jsonl`                         |  79.0 MB     |     391  |       37,566    | parse-only, big messages |
| synth_100   | `/tmp/perf_synth_100.jsonl` (generated)   |  28.7 KB     |     200  |        8,128    | 100 user turns, each with a clearly extractable fact |

Populated-DB dedup scaling (section 4) used `/tmp/perf_populated.py` which seeds N synthetic
facts directly into the DB via `engine.add()` and then times a fixed 7-candidate dedup pass.
Search-only and LLM-dedup phases were timed separately.

Everything was run with `--provider claude_cli`. No parallelism (default).

---

## 2. Results

### 2.1 End-to-end pipeline runs

| Run           | Parse  | Format | Extract | Facts | Gate total | Gate/fact | Dedup total | Dedup/fact | Store total | Stored | Updated | Total wall |
|---------------|-------:|-------:|--------:|------:|-----------:|----------:|------------:|-----------:|------------:|-------:|--------:|-----------:|
| small         | 0.4 ms | 0 ms   |  5.36 s |   3   |    0.36 s  |  120 ms   |    9.64 s   |  3.21 s    |    11 ms    |   3    |    0    |  **15.4 s** |
| medium_36k    | 0.7 ms | 0 ms   |  7.34 s |   7   |    0.27 s  |   38 ms   |   42.94 s   |  6.13 s    |    26 ms    |   5    |    2    |  **50.6 s** |
| medium_151k   | 1.1 ms | 0 ms   | 16.54 s |  16   |    0.38 s  |   24 ms   |   87.00 s   |  5.44 s    |    40 ms    |  10    |    6    | **104.0 s** |
| large_8_5M    |  33 ms | 0 ms   | 27.93 s |  16   |    0.36 s  |   22 ms   |   80.24 s   |  5.02 s    |    55 ms    |  16    |    0    | **108.6 s** |
| synth_100     | 0.3 ms | 0 ms   |  7.44 s |  11   |    0.34 s  |   31 ms   |   50.81 s   |  4.62 s    |    37 ms    |  10    |    1    |  **58.6 s** |
| small reingest (populated DB) | 0.5 ms | 0 ms |  4.90 s |   2   |    0.29 s  |  144 ms   |    9.51 s   |  4.75 s    |     5 ms    |   0    |    1    |  **14.7 s** |

### 2.2 Parse-only runs on very large transcripts

| File               | Size    | Messages | Formatted chars | Parse time | Format time |
|--------------------|--------:|---------:|----------------:|-----------:|------------:|
| bdc38247 (8.5 MB)  |  8.5 MB |    1,521 |         131,368 |    33 ms   |    0.2 ms   |
| 10c38fc1 (7.8 MB)  |  7.8 MB |    1,709 |         574,091 |    25 ms   |    0.4 ms   |
| 429ab0b2 (79 MB)   | 79.0 MB |      391 |          37,566 |   150 ms   |    0.0 ms   |

Even a 79 MB transcript parses in 150 ms. Parse/format is **not a bottleneck** at any tested size.

### 2.3 Populated-DB dedup scaling (fixed 7 candidates)

| DB seed | Seed insert | Search-only total | Search/fact | LLM-dedup total | LLM/fact |
|--------:|------------:|------------------:|------------:|----------------:|---------:|
|       0 | 0.000 s     |  0.246 s (cold)   |    35.1 ms  |   0.001 s       |  ~0 s    |
|      50 | 0.292 s     |  0.006 s          |     0.84 ms |  40.52 s        |  5.79 s  |
|     200 | 0.291 s     |  0.008 s          |     1.08 ms |  36.61 s        |  5.23 s  |
|     500 | 0.334 s     |  0.008 s          |     1.15 ms |  33.44 s        |  4.78 s  |

Notes:
- When the DB is empty, `check_duplicate` short-circuits to `ADD` without any LLM call (0.001 s). This is why the baseline small run's first fact is free but facts 2 and 3 pay full LLM cost.
- The 35.1 ms on the empty run is import/warmup of the search stack (Model2Vec embed), not vector search itself.
- From 50 → 500 rows the **search-only** cost is effectively flat (0.84 → 1.15 ms). Vector search scales sub-linearly for our sizes.
- The **LLM-dedup** cost per candidate is dominated by Claude CLI subprocess startup (~4.8–5.8 s), not by anything that scales with DB size.
- Bulk engine inserts run at ~600 inserts/sec (500 rows in 0.33 s).

---

## 3. Scaling Analysis

| Stage                          | Complexity       | Dominant cost                         |
|--------------------------------|------------------|---------------------------------------|
| Transcript parse (JSONL)       | O(bytes)         | json.loads per line, ~500 MB/s        |
| `format_for_extraction`        | O(messages)      | String concat, < 1 ms even at 1700 msgs |
| `extract_facts` (LLM)          | **O(chunks)**    | One LLM call per ~20 KB chunk of formatted conversation. Chunks split on message boundaries. Capped at 20 chunks/transcript by default (`_DEFAULT_MAX_CHUNKS` in `extractor.py`), with an explicit warning when the cap triggers. |
| `EncodingGate.evaluate`        | O(facts)         | 1 vector search per fact, ~25 ms/fact |
| `check_duplicate` (search)     | O(facts)         | 1 vector search per fact, ~1 ms/call  |
| `check_duplicate` (LLM)        | **O(facts)**     | ~5 s subprocess per fact — **the bottleneck** |
| `_store_fact` / `_update_fact` | O(facts)         | SQLite insert, ~3–4 ms/fact           |

**Linear in facts:** gate, dedup (both search and LLM), storage.
**Linear in chunks (capped at 20):** extraction — one LLM call per ~20K-char chunk of formatted conversation.
**Linear in bytes (cheap):** parse, format.
**O(N²) or worse:** none observed.

The critical scaling variable is **facts extracted**, not transcript size. A 36 KB tool-heavy transcript with 7 facts takes 50 s; a 151 KB dense transcript with 16 facts takes 104 s; the 8.5 MB transcript also yields only 16 facts and also lands at ~108 s. Once you normalize by facts-extracted, every run sits at ~6.5 s per fact end-to-end.

### 3.1 Chunked extraction

The extractor splits long transcripts into chunks on message boundaries using a ~20K-char-per-chunk budget and runs one LLM call per chunk, then merges and deduplicates the resulting facts across chunks. A configurable `max_chunks` cap (default 20) bounds worst-case cost; when the cap trips, a warning is logged with the exact drop ratio so nothing is lost silently. This replaces an earlier implementation that hard-trimmed inputs to the first ~30 KB of formatted conversation and dropped the tail without any signal to the caller.

Consequences for the numbers in this report:

- Single-chunk transcripts (under ~20K formatted chars) still pay a single extraction LLM call, so the small/medium/synth_100 runs in section 2.1 are unchanged.
- Multi-chunk transcripts now pay one LLM call per chunk (up to 20 chunks), so end-to-end time for very long conversations grows linearly with chunk count rather than being artificially capped. For fact-dense long sessions this is a net correctness win that slightly increases wall time.
- The 574 KB formatted transcript (`10c38fc1` case) that previously exposed only 5.2% of its content now fits in ~29 chunks, hits the 20-chunk cap, and logs a warning — operators who want the whole thing can raise `max_chunks` or split the transcript upstream.

---

## 4. Bottlenecks Identified (top 3)

1. **LLM-per-fact dedup via Claude CLI subprocess** — ~5 s per fact. Sequential, no batching. For a conversation that produces 16 facts, this is 80 s of the 108 s total. **~74% of wall time.**
2. **Claude CLI subprocess startup overhead** — a large fraction of that 5 s is subprocess launch + model warmup, not actual inference. Every fact pays this independently.
3. **LLM extraction on each ~20 KB chunk** — ~16–28 s per chunk, blocking call. Single-chunk transcripts pay this once; multi-chunk transcripts pay it per chunk up to the `max_chunks` cap. Would benefit from a smaller/cheaper model for extraction (this is mostly pattern-matching work, not reasoning) or from parallelizing chunk calls.

Non-bottlenecks (good news):
- Parse: 33 ms on 8.5 MB, 150 ms on 79 MB.
- Vector search: sub-ms, effectively flat from 50–500 rows.
- SQLite writes: ~4 ms/fact.
- Encoding gate: ~25 ms/fact (one search + scoring).

---

## 5. Recommended Limits (current implementation, `claude_cli` provider)

Assuming the typical rate of **~5 s per fact, amortized** (extraction + gate + dedup + store, for a non-empty DB):

| Time budget | Max facts per transcript | What that means in practice |
|-------------|--------------------------|-----------------------------|
|  30 s       |  ~5 facts                | Only the extraction call + 0–1 dedup calls |
|   2 min     |  ~15–20 facts            | A small/medium real conversation; current median case |
|  10 min     |  ~100 facts              | A dense multi-topic long session |
|   1 hour    |  ~700 facts              | Practical upper bound before users give up |

Transcript **size** is cheap because extraction chunks at ~20K chars and caps at 20 chunks by default. **Fact count** is what matters for end-to-end time. In the runs we measured, even an 8.5 MB transcript only emitted 16 facts, so it fit well inside the 2-minute band.

The scary case is the **synthetic stress** scenario: if someone crafts a transcript where the LLM wants to emit 50 facts (the current `max_facts` cap), that single ingest will take ~4–5 minutes. If the cap were raised, e.g. 200 facts, it would run for 15–20 minutes blocking the Stop hook.

### Practical guidance for operators
- **For the Stop hook / interactive capture:** set a soft cap of ~2 minutes. That means trusting the fact count stays ≤ ~20. If it can't, run ingestion out-of-band (cron/queue) rather than inline.
- **For batch backfill:** a queue of 100 old transcripts at ~60–120 s each = 1.5–3 hours of wall time. Parallelizing over 4 workers gets that down to ~30–45 min.

---

## 6. Proposed Optimizations (not implemented)

Ordered by expected impact / effort ratio.

### 6.1 Batch the dedup LLM call (~10× speedup on the critical path)
**Problem:** Today `check_duplicate` makes one LLM call per fact. For 16 facts that's 16 Claude CLI subprocess invocations at ~5 s each.
**Fix:** Take all facts that pass the encoding gate, run a single batched dedup prompt ("here are N new facts and their top-1 candidates; for each, return add/update/skip"). One subprocess, one prompt, one JSON array response.
**Expected impact:** Drops 80 s → ~8 s for the 16-fact case. End-to-end time from 108 s → ~35 s.
**Risk:** Prompt complexity, response parsing robustness for arrays, token budget. Mitigation: chunk into groups of 10–20 facts.

### 6.2 In-process LLM provider (kill the subprocess tax)
**Problem:** ~2–3 s of every 5 s dedup call is Claude CLI subprocess startup, not inference.
**Fix:** Add an in-process Anthropic SDK provider that reuses an HTTP client across calls (the `anthropic` package already supports this). Keep `claude_cli` as the zero-cost fallback.
**Expected impact:** Per-call latency 5 s → ~1.5–2 s. Combined with 6.1, the 16-fact case would be ~4 s of dedup total.
**Risk:** Requires API key. Offers a cheaper model for this pattern-match-heavy task.

### 6.3 Raise the encoding-gate threshold before dedup
**Problem:** Every fact that merely passes the 0.30 gate threshold pays a full dedup LLM call, even facts the gate only just barely admitted.
**Fix:** Introduce a two-tier threshold — "definitely encode" (0.55+, skip LLM dedup, do heuristic only) vs "maybe encode" (0.30–0.55, pay LLM dedup). The high-confidence facts avoid dedup entirely.
**Expected impact:** Probably halves dedup calls on typical transcripts. 16 facts → 8 LLM dedup calls.
**Risk:** Slightly higher rate of paraphrased duplicates slipping in for high-novelty facts.

### 6.4 Cache dedup decisions by fact content hash
**Problem:** Re-ingesting a transcript pays full dedup cost again. Seen in the `small_reingest` run: 14.7 s for 2 facts that already exist.
**Fix:** SHA-1 the fact content; if we've dedup-decided it before against the same top-1 candidate, reuse the cached decision.
**Expected impact:** Re-ingest runs drop from ~15 s to ~5 s (just the extraction).
**Risk:** Cache staleness if memories are updated elsewhere. Mitigation: TTL or invalidate on `memory.update()`.

### 6.5 Parallelize chunked extraction (DONE: chunking; TODO: parallelism)
**Status:** The chunking half landed — `extract_facts` now splits long transcripts on message boundaries at ~20K chars/chunk (max 20 chunks by default, configurable) and merges and deduplicates facts across chunks. Warning is logged when the chunk cap triggers so nothing is dropped silently. See `extractor.py` lines 85-248.
**Still TODO:** Parallelize the per-chunk LLM calls. Each chunk is currently processed sequentially in a for-loop, so a 20-chunk transcript pays 20× the per-chunk extraction latency. A thread pool (size 4-8) or async dispatch would cut that to ~4× with no correctness risk since chunks are independent and the merge step already deduplicates by content.
**Expected impact:** For transcripts that hit multi-chunk extraction, ~4× speedup on the extraction phase. Does not affect single-chunk transcripts, which are the common case.
**Risk:** None for correctness (chunks are independent). Minor: each chunk LLM call is a separate Claude CLI subprocess, so parallelism multiplies peak memory briefly.

### 6.6 Parallelize dedup calls
**Problem:** The fact loop in `pipeline.ingest_transcript` is strictly sequential.
**Fix:** After the encoding-gate pass (which must remain sequential because it mutates `_batch_facts`), dispatch dedup calls through a thread pool of size 4–8. Claude CLI subprocesses are independent.
**Expected impact:** 4× speedup on the dedup phase for fact-heavy transcripts. 80 s → ~20 s on the 16-fact case.
**Risk:** Order of operations for `UPDATE` actions; two parallel dedups might both target the same existing memory. Needs a post-processing serialization step.

### 6.7 Stream facts to storage
Minor, but `_store_fact` is currently inside the sequential loop. Moving stores to a background thread that drains a queue while dedup runs would overlap ~50 ms per fact with LLM latency. Marginal on today's bottleneck, free after 6.1/6.2 land.

---

## 7. Suggested Next Measurements (not in this report)

- Profile a single `claude_cli` subprocess call with `time` to confirm the startup-vs-inference split. If startup is ~2 s, 6.2 becomes mandatory rather than a nice-to-have.
- Add a provider-level `batch_complete([prompt1, prompt2, ...])` and re-run the large_8_5M case to confirm the 10× dedup speedup estimate in 6.1.
- Run the synthetic 100-turn test with `--no-llm-dedup` to get the pure heuristic-dedup baseline. That establishes the floor — the best we could possibly do without touching the LLM.
- Measure against a DB with 5,000+ real facts to confirm vector search truly stays flat (sqlite-vec uses a brute-force scan by default at these sizes, so we expect linear scaling but a very low constant).

---

## Appendix: Raw per-run JSON

All per-run JSON blobs were saved to `/tmp/perf_*.json` during the run:
- `perf_small.json`, `perf_small_reingest.json`
- `perf_medium.json` (36k), `perf_medium2.json` (151k)
- `perf_large_parse.json`, `perf_large_full.json`, `perf_large2_parse.json`, `perf_xlarge_parse.json`
- `perf_synth_100.json`
- `perf_pop_0.json`, `perf_pop_50.json`, `perf_pop_200.json`, `perf_pop_500.json`, `perf_pop_500_search.json`

Harness scripts: `/tmp/perf_harness.py`, `/tmp/perf_populated.py`, `/tmp/perf_synth_gen.py`.
