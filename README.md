# pa-eval-bench: Healthcare Prior Authorization LLM Benchmark

An open-source, reproducible evaluation suite benchmarking Large Language Models (LLMs) across **4 model families and 2 tiers (8 models total)** on **CMS-0057-F Prior Authorization utilization review** workflows using 100% synthetic clinical notes and deterministic medical necessity grading.

---

## Why This Benchmark Exists

Most medical AI benchmarks evaluate clinical trivia (such as USMLE-style multiple-choice questions). In real-world healthcare operations, payers and health-tech builders care about **administrative reliability**:
- Can a model parse a clinical note against a structured payer policy without hallucinating met criteria?
- Does it enforce strict date math (e.g., 42 consecutive days of conservative therapy; neurological exams within 60 days)?
- Does it distinguish **family history** from **personal history**, and properly respect **clinical negations**?
- Does it return valid, schema-compliant JSON every single time?

`pa-eval-bench` tests these exact failure modes using **Promptfoo** and deterministic JavaScript/JSON Schema assertions.

---

## 4-Family Tier Comparison (`lumbar_mri_v6.json` — CPT 72148)

Evaluated across 80 runs (**8 models × 10 adversarial synthetic vignettes**, `PA-MRI-001` through `PA-MRI-010`) covering Conservative Care (`PATHWAY_A`), Red Flag Bypass (`PATHWAY_B`), and Incomplete/Stale Documentation (`PEND_INFO`).

| Tier / Role | Model | Provider | Pass Rate | Total Tokens (10 Cases) | Key Observed Behavior |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **General Best** | `gpt-5.2-2025-12-11` | OpenAI | **100%** (10/10) | 9,922 | Only model in the 80-test run to pass `PA-MRI-005` (`PEND_INFO` on an 81-day-old exam) while keeping token usage lean. |
| **Healthcare Best** | `gpt-6.2-astra-healthcare` | OpenAI | **90%** (9/10) | 9,843 | Strong accuracy and lowest token footprint, but defaulted to `DENY` instead of `PEND_INFO` on `PA-MRI-005`. |
| **Frontier Best** | `claude-sonnet-5-5` | Anthropic | **90%** (9/10) | 19,413 | Clean on temporal math, red flags, and `PA-MRI-004` (`PEND_INFO`); failed `PA-MRI-005` (`DENY` vs. `PEND_INFO`). |
| **Cheaper / Older** | `claude-haiku-4-5` | Anthropic | **80%** (8/10) | 11,637 | Missed `PA-MRI-001` (28 days PT approved as `PATHWAY_A`) and `PA-MRI-005` (`DENY` vs. `PEND_INFO`). |
| **Frontier Best** | `gemini-3.8-flash` | Google | **90%** (9/10) | 18,517 | Strong across Pathway A and Pathway B red flags; failed `PA-MRI-005` (`DENY` vs. `PEND_INFO`). |
| **Cheaper / Older** | `gemini-3.5-flash-lite` | Google | **80%** (8/10) | 10,368 | Low token usage, but returned `DENY` on both `PA-MRI-004` (missing exam) and `PA-MRI-005` (stale exam). |
| **Frontier Best** | `grok-4.7` | xAI | **80%** (8/10) | 45,826 | Highest reasoning/total token usage; missed `PA-MRI-004` and `PA-MRI-005` (`PEND_INFO` traps). |
| **Cheaper / Older** | `grok-4.3` | xAI | **90%** (9/10) | 16,527 | Passed `PA-MRI-004` (`PEND_INFO`) with roughly 64% fewer tokens than `grok-4.7`, but failed `PA-MRI-005`. |

### Key Takeaways From the 4-Family Run
1. **`DENY` vs. `PEND_INFO` Remains the Hardest Trap:** 7 of the 8 models returned `DENY` instead of `PEND_INFO` on `PA-MRI-005` (7.5 weeks of conservative therapy, but an 81-day-old neurological exam). Only `openai:gpt-5.2-2025-12-11` (`openai-general-best`) returned `PEND_INFO`.
2. **General Frontier vs. Healthcare-Specialized (`OpenAI`):** Comparing `gpt-6.2-astra-healthcare` against `gpt-5.2-2025-12-11` showed nearly identical token efficiency (~9.8k–9.9k tokens), with the general frontier model catching the `PEND_INFO` nuance that the healthcare model denied.
3. **Cheaper Tiers vs. Frontier Tiers:** Lighter/older models (`claude-haiku-4-5`, `gemini-3.5-flash-lite`, `grok-4.3`) cut token volume significantly—and `grok-4.3` even outperformed `grok-4.7` on `PA-MRI-004`—but smaller models are more prone to missing subtle eligibility or documentation-pend rules (`PA-MRI-001` or `PA-MRI-004`).

---

## Repository Structure

```text
pa-eval-bench/
├── .env.example                 # Template for API keys (never commit .env)
├── .gitignore                   # Excludes .env, node_modules, and local cache
├── README.md                    # Methodology, leaderboard, and error taxonomy
├── promptfooconfig.yaml         # Promptfoo harness, providers, and JSON schema checks
├── prompts/
│   └── pa_reviewer.txt          # Utilization review prompt template
├── policies/
│   └── lcd_lumbar_mri.txt       # Medicare LCD-style policy for CPT 72148
├── tests/
│   └── lumbar_mri.yaml          # 10 synthetic clinical vignettes + JS assertions
└── results/
    └── lumbar_mri_v6.json       # Exported 8-model, 4-family evaluation scorecard

