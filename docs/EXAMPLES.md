# Examples

Concrete, copy-pasteable recipes for the common tasks. Every example in this document is intended to run as-is. If something is missing a step, that is a bug in this doc; file an issue.

---

## 1. Install and use with Claude CLI (zero-key path)

You already have Claude Code installed and pay for a Claude subscription. No API keys, no local models, no extra services.

```bash
# 1. Install both packages
pip install neuromem-core neuromem-ingest

# 2. Verify the claude binary is on PATH
which claude
# /usr/local/bin/claude (or similar)

# 3. Install the hooks
neuromem-ingest install --user $(whoami)

# 4. Verify the install
neuromem-ingest status
# Expected:
#   [OK] neuromem-core 0.2.x importable
#   [OK] LLM backend: claude_cli /
#   [OK] Hooks installed: SessionStart, UserPromptSubmit, Stop, PreCompact
#   [OK] Memory database accessible - 0 memories stored

# 5. Have a normal Claude Code conversation. After it ends, background
#    extraction runs automatically. Give it 30-120 seconds to finish.

# 6. See what was stored
neuromem-ingest facts
```

What just happened: the Stop hook fired, read the session transcript, launched `neuromem-ingest ingest <transcript>` as a background subprocess, which spawned one `claude -p --output-format json` subprocess for extraction and one per fact for dedup. Results landed in `~/.neuromem/memories.db` (neuromem-core's default), traces in `~/.neuromem/traces/`, logs in `~/.neuromem/logs/`.

---

## 2. Install and use with Ollama (fully offline)

You want zero cost, zero cloud calls, and full offline operation.

```bash
# 1. Install Ollama and pull a model
brew install ollama                      # or see ollama.ai for Linux
ollama serve &
ollama pull qwen2.5:7b-instruct

# 2. Install packages
pip install neuromem-core neuromem-ingest

# 3. Install hooks - auto-detect will pick Ollama first
neuromem-ingest install --user $(whoami)

# 4. Verify
neuromem-ingest status
# Expected:
#   [OK] LLM backend: ollama / qwen2.5:7b-instruct
```

Quality tradeoff: a 7B local model extracts roughly 60-80% as many useful facts as Claude Haiku on the same transcript. For a personal memory system this is usually fine; the gate and dedup still filter well. If you have more GPU memory, try `qwen2.5:14b-instruct` or `qwen2.5:32b-instruct` by passing `--model` or setting it in `neuromem_ingest/models.py` `hydrate_config`.

To force Ollama even if another backend is also available:

```bash
neuromem-ingest ingest transcript.jsonl --provider ollama --model qwen2.5:7b-instruct
```

---

## 3. Install and use with OpenRouter (cheap cloud path)

You want Haiku-quality extraction, one API key for everything, and are fine with cloud egress.

```bash
# 1. Get a key from openrouter.ai and export it
export OPENROUTER_API_KEY=sk-or-v1-...

# 2. Install packages
pip install neuromem-core neuromem-ingest

# 3. Install hooks - auto-detect picks OpenRouter if Ollama and claude CLI aren't present
neuromem-ingest install --user $(whoami)

# 4. Force the provider on a specific run with a specific model
neuromem-ingest ingest ~/.claude/projects/-Users-j/abc123.jsonl \
    --provider openrouter \
    --model anthropic/claude-haiku-4-5-20251001 \
    --user josh \
    --trace /tmp/trace.json
```

Typical cost: under a cent per conversation at current Haiku 4.5 prices. Extraction is one ~30 KB prompt, dedup is one small prompt per fact that passes the gate.

---

## 4. Programmatic API

Import the package directly instead of using the CLI. Useful for batch backfill, custom pipelines, or embedding in another Python app.

```python
from neuromem_ingest import ingest, save_trace

# Ingest a single transcript file
result = ingest(
    transcript_path="/path/to/transcript.jsonl",
    user_id="josh",
    gate_threshold=0.30,
)

print(f"Extracted: {result.facts_extracted}")
print(f"Stored: {result.facts_stored}")
print(f"Updated: {result.facts_updated}")
print(f"Skipped (gate): {result.facts_skipped_gate}")
print(f"Skipped (dedup): {result.facts_skipped_dedup}")
print(f"Elapsed: {result.elapsed_seconds}s")

# Save the full per-fact trace
save_trace(result, "/tmp/my_trace.json")

# Iterate per-fact decisions
for entry in result.trace:
    action = entry["action"]
    fact = entry["fact"]
    score = entry["gate"]["score"]
    print(f"[{action}] {fact} (score={score:.2f})")
```

### Ingesting raw text instead of a file

```python
from neuromem_ingest import ingest_text

conversation = """
User: I just switched from npm to bun and it's way faster.
Assistant: Nice. Any issues?
User: Not yet. My name is Josh and I'm building a memory system called Neuromem.
"""

result = ingest_text(conversation, user_id="josh")
for entry in result.trace:
    print(entry)
```

### Batch backfill from a directory

```python
from pathlib import Path
from neuromem_ingest import ingest

transcripts_dir = Path.home() / ".claude" / "projects" / "-Users-j"
for jsonl in sorted(transcripts_dir.glob("*.jsonl")):
    print(f"Ingesting {jsonl.name}")
    try:
        result = ingest(str(jsonl), user_id="josh")
        print(f"  {result.facts_stored} stored, {result.facts_updated} updated")
    except Exception as e:
        print(f"  ERROR: {e}")
```

For large backfills, consider lowering gate_threshold to 0.50 to only keep the highest-value facts and avoid slow dedup on marginal candidates. See `PERF_REPORT.md` for the math.

### Custom LLM config

```python
from neuromem_ingest import ingest, LLMConfig
from neuromem_ingest.models import hydrate_config

config = hydrate_config(LLMConfig(
    provider="anthropic",
    model="claude-haiku-4-5-20251001",
    temperature=0.0,
    max_tokens=2000,
))

result = ingest("/path/to/transcript.jsonl", llm_config=config)
```

### Using the pipeline class directly

When you want to reuse a pipeline across many transcripts without reconstructing it (saves the LLM auto-detect overhead):

```python
from neuromem_ingest import IngestionPipeline

pipe = IngestionPipeline(
    user_id="josh",
    gate_threshold=0.30,
    use_llm_dedup=True,
)

for transcript in my_transcripts:
    result = pipe.ingest_transcript(transcript)
    print(result.facts_stored)
```

The same `pipe.gate` and `pipe.memory` instances are reused across calls. `gate.reset_batch()` is called automatically at the start of every `ingest_transcript`.

---

## 5. Viewing traces and facts from a session

### Most recent session at a glance

```bash
neuromem-ingest facts
```

### Specific session

```bash
neuromem-ingest facts 9bcd5771-2f41-4be8-b8df-7c22b4f1abcd
```

Prefix match is supported: `neuromem-ingest facts 9bcd5771` will find the one file whose name starts with that.

### Facts skipped by the gate too

```bash
neuromem-ingest facts --all
```

Shows stored, updated, skipped_gate, and skipped_dedup facts. Useful for tuning the threshold: if you see a fact you wanted to store that was blocked by the gate, check its score and consider lowering `NEUROMEM_GATE_THRESHOLD`.

### Only one category

```bash
neuromem-ingest facts --category preference
neuromem-ingest facts --category correction
```

### Full per-fact trace with gate scores

```bash
neuromem-ingest trace
```

Output:

```
Trace: 9bcd5771-....json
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
  ...
```

### Raw JSON for scripting

```bash
neuromem-ingest trace --raw | jq '.trace[] | select(.action == "stored") | .fact'
```

### Tailing logs when hooks seem quiet

```bash
neuromem-ingest logs --list             # see all sessions
neuromem-ingest logs --tail 100         # last 100 lines of the most recent
neuromem-ingest logs --session abc123   # specific session
```

If the log is empty, the hook fired but the subprocess is still running (or didn't start). If the log has Python tracebacks, you have a bug - copy them into an issue.

---

## 6. Custom gate threshold tuning

The default threshold of 0.30 is a balance between recall and noise. Tune it for your usage:

### Permissive (store more, some noise)

```bash
NEUROMEM_GATE_THRESHOLD=0.15 neuromem-ingest install --user josh
```

All future hook-triggered ingests will use 0.15. Good for users who want a high-recall log of everything the LLM thought was worth mentioning, and who are willing to review and prune later.

### Selective (signal only)

```bash
NEUROMEM_GATE_THRESHOLD=0.50 neuromem-ingest install --user josh
```

Only novel and high-salience facts get through. Good for users who have been running for months and want to keep the memory count low.

### Per-run

```bash
neuromem-ingest ingest transcript.jsonl --threshold 0.40
```

### Programmatic

```python
from neuromem_ingest import ingest

result = ingest("transcript.jsonl", gate_threshold=0.40)
```

### Feedback loop for tuning

The easiest way to pick a threshold is to run at 0.15 for a week, then inspect your traces:

```bash
for f in ~/.neuromem/traces/*.json; do
  jq '.trace[] | select(.action=="stored") | {score: .gate.score, fact: .fact}' "$f"
done | sort
```

This prints every stored fact with its gate score. Pick a threshold one step above the noisy ones.

---

## 7. Using the MVD commands

The Visionary review flagged three commands as the "minimum viable differentiator" - the thing nobody else has.

### See what Claude learned from the last conversation

```bash
neuromem-ingest facts
```

### See why a fact was or was not stored

```bash
neuromem-ingest trace
```

### See facts grouped by type across all of today's sessions

```bash
for f in ~/.neuromem/traces/*.json; do
  echo "=== $(basename $f .json) ==="
  neuromem-ingest facts "$(basename $f .json)"
done
```

These are not retrieval queries; they are introspection on the encoding process. If you think memory is broken, start here before you start debugging retrieval.

---

## 8. Uninstalling cleanly

```bash
# Preview what will be removed
neuromem-ingest uninstall --dry-run

# Actually remove
neuromem-ingest uninstall
```

This removes every hook entry whose command contains the string `neuromem` from `~/.claude/settings.json`, and strips the managed section from `~/.claude/CLAUDE.md`. Other hooks and your other CLAUDE.md content are not touched. Your memories in `~/.neuromem/memories.db` are not touched; delete that file manually if you want a clean slate:

```bash
rm ~/.neuromem/memories.db              # nuclear option
rm -rf ~/.neuromem/traces ~/.neuromem/logs   # clear history only
pip uninstall neuromem-ingest neuromem-core
```

---

## 9. Testing without Claude Code

You can exercise the full pipeline against any transcript you have lying around, no hooks required:

```python
# Write a minimal test transcript
import json
test_transcript = [
    {"type": "user", "message": {"role": "user", "content": "My name is Josh and I'm in Austin."}, "timestamp": "2026-04-05T10:00:00Z"},
    {"type": "assistant", "message": {"role": "assistant", "content": "Nice to meet you, Josh."}, "timestamp": "2026-04-05T10:00:01Z"},
    {"type": "user", "message": {"role": "user", "content": "I prefer bun over npm and I work on memory systems for AI."}, "timestamp": "2026-04-05T10:00:10Z"},
]
with open("/tmp/test.jsonl", "w") as f:
    for entry in test_transcript:
        f.write(json.dumps(entry) + "\n")
```

```bash
neuromem-ingest ingest /tmp/test.jsonl --user testuser --trace /tmp/test_trace.json -v
neuromem-ingest stats /tmp/test_trace.json
```

This is exactly the test pattern used in `tests/test_integration.py`, and a good sanity check that your install is working end to end.

---

## 10. Standalone use of the encoding gate

If you want the three-signal filter but not the rest of the pipeline:

```python
from neuromem import Memory
from neuromem_ingest import EncodingGate

memory = Memory()  # your neuromem-core DB
gate = EncodingGate(memory=memory, threshold=0.30, user_id="josh")

candidate_facts = [
    "User prefers bun over npm",
    "User said hello",
    "User lives in Austin, Texas",
]

for fact in candidate_facts:
    decision = gate.evaluate(fact, category="preference")
    print(f"[{('STORE' if decision.should_encode else 'SKIP')}] "
          f"{fact}  score={decision.encoding_score:.2f}")
    print(f"  novelty={decision.novelty:.2f}, "
          f"salience={decision.salience:.2f}, "
          f"prediction_error={decision.prediction_error:.2f}")
    print(f"  reason: {decision.reason}")
```

You can also import `check_duplicate` directly and use it as a paraphrase-aware dedup helper against any neuromem-core Memory instance.
