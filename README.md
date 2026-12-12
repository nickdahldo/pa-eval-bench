# pa-eval-bench

An open-source **CMS-0057-F Prior Authorization LLM Benchmark** evaluating frontier language models on healthcare administrative medical necessity criteria using deterministic grading and adversarial synthetic edge cases[span_6](start_span)[span_6](end_span).

## Why This Exists
Most medical AI benchmarks test clinical trivia[span_7](start_span)[span_7](end_span). Healthcare operations depend on strict adherence to payer policy criteria, exact date math, negation handling, and zero hallucinated red flags[span_8](start_span)[span_8](end_span). `pa-eval-bench` measures how reliably models make `APPROVE`, `DENY`, and `PEND_INFO` determinations without fabricating criteria[span_9](start_span)[span_9](end_span).

## Repository Structure
- `policies/` — Structured payer policies with explicit criterion IDs (`CRIT-A1`, `CRIT-B1`, etc.)[span_10](start_span)[span_10](end_span)
- `prompts/` — Strict utilization review system/user prompt templates enforcing JSON output[span_11](start_span)[span_11](end_span)
- `tests/` — 100% synthetic clinical notes engineered with deliberate adversarial traps[span_12](start_span)[span_12](end_span)
- `results/` — Exported Promptfoo evaluation runs[span_13](start_span)[span_13](end_span)

## Quickstart
1. Clone the repository:
   ```bash
   git clone [https://github.com/nickdahldo/pa-eval-bench.git](https://github.com/nickdahldo/pa-eval-bench.git)
   cd pa-eval-bench
