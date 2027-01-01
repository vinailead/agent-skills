---
name: triad-eval-scorecard
description: Standardizes every AI evaluation and benchmark run around the 3-axis Pareto scorecard (Intelligence, Time per Task, and Cost per Task) using a canonical JSON schema, exact Decimal cost math, independent best-first chart sorting, and a zero-spend CI regression gate.
---

# Triad Eval Scorecard

Use this skill whenever building, benchmarking, or comparing LLM pipelines, agent harnesses, prompts, or model routers across projects. It prevents optimizing one metric (like accuracy) while silently regressing latency or unit cost.

## The Three Axes

| Panel | Field | Direction | What It Proves |
| :--- | :--- | :--- | :--- |
| **Intelligence** | `intelligence_score` (`0-100`) | Higher is better | Task accuracy, rubric score, citation faithfulness, or exact-match rate. |
| **Time per Task** | `time_per_task_s` (seconds) | Lower is better | End-to-end wall-clock latency per task inside SLA budgets. |
| **Cost per Task** | `cost_per_task_usd` (USD) | Lower is better | Exact weighted USD cost per task (input + output + cache read/write). |

Always record **per-task averages** (`total / n_tasks`), never batch totals, so smoke tests and full benchmark runs remain directly comparable. Set `time_per_task_s` to `null` when not measured rather than estimating or fabricating values.

## Canonical Schema (`evals/scorecard.json`)

```json
{
  "benchmark": "golden_set_v1",
  "task_unit": "task",
  "generated_at": "2027-01-01",
  "runs": [
    {
      "model": "model-a",
      "provider": "Provider Name",
      "api_available": true,
      "intelligence_score": 92.4,
      "time_per_task_s": 8.6,
      "cost_per_task_usd": 0.01375,
      "n_tasks": 100,
      "notes": "prompt cache enabled"
    }
  ]
}
```

Include `"api_available": false` for closed, preview, or non-public models so viewers can distinguish deployable API options from research-only entries.

## Minimal Python Collector (Exact `Decimal` Math)

```python
from __future__ import annotations

import json
import time
from decimal import ROUND_HALF_UP, Decimal
from pathlib import Path
from typing import Any


def per_task_cost_usd(total_cost: Decimal | str | float, n_tasks: int) -> float:
    if n_tasks <= 0:
        return 0.0
    value = Decimal(str(total_cost)) / Decimal(n_tasks)
    return float(value.quantize(Decimal("0.000001"), rounding=ROUND_HALF_UP))


def build_scorecard_entry(
    *,
    model: str,
    provider: str,
    intelligence_score: float | None,
    elapsed_seconds: float | None,
    total_cost_usd: Decimal | str | float,
    n_tasks: int,
    api_available: bool = True,
    notes: str = "",
) -> dict[str, Any]:
    time_per_task = (
        round(elapsed_seconds / n_tasks, 2)
        if elapsed_seconds is not None and n_tasks > 0
        else None
    )
    return {
        "model": model,
        "provider": provider,
        "api_available": api_available,
        "intelligence_score": intelligence_score,
        "time_per_task_s": time_per_task,
        "cost_per_task_usd": per_task_cost_usd(total_cost_usd, n_tasks),
        "n_tasks": n_tasks,
        "notes": notes,
    }


def write_scorecard(path: Path, benchmark: str, task_unit: str, runs: list[dict[str, Any]]) -> None:
    payload = {
        "benchmark": benchmark,
        "task_unit": task_unit,
        "generated_at": time.strftime("%Y-%m-%d"),
        "runs": runs,
    }
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(json.dumps(payload, indent=2) + "\n", encoding="utf-8")
```

## Visualization Rules

Render three side-by-side bar charts **sorted independently in each metric's best-first order**:

1. **Intelligence:** descending (highest score on the left).
2. **Time per Task:** ascending (fastest latency on the left).
3. **Cost per Task:** ascending (lowest USD cost on the left).

Independent sorting makes Pareto trade-offs obvious at a glance — a model can rank first on quality while ranking last on cost or speed.

## CI Regression Gate (Zero-Spend Fixture Check)

Add a deterministic threshold check over the committed `evals/scorecard.json` (or cached eval output) so pull requests fail if a change silently blows up cost or latency:

1. `intelligence_score >= min_intelligence`
2. `time_per_task_s is None or time_per_task_s <= max_time_per_task_s`
3. `cost_per_task_usd <= max_cost_per_task_usd`
4. Assert `n_tasks > 0` and reject `NaN` or negative values.
5. Never fabricate missing axes; omit them from bars and label as not recorded.
