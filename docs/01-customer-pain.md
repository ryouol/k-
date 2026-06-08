# 01 · Customer Pain

🟢 **Done** · [← dashboard](../README.md) · source: [non-technical-brief](../archive/non-technical-brief.md)

> **Verdict —** The strong thesis isn't "everyone needs a data-selection tool." It's that teams shipping business-critical AI need a **closed loop**: production failures → calibrated evals → high-value data → targeted updates. K\* wins as an **overlay on existing eval/observability stacks**, not another LLMOps suite.

### The pain, by the numbers

| Signal | Stat | Source |
|---|---|---|
| Teams that rolled back a deployed AI agent | **74%** | Sinch 2026 (n=2,527) |
| AI eng time spent on guardrails/safety | **84%** spend ≥half | Sinch 2026 |
| AI users hitting ≥1 negative consequence | **51%** | McKinsey |
| Employees trusting AI output without checking | **66%** | KPMG |
| Orgs using AI but reporting EBIT impact | 88% use · only **39%** see impact | McKinsey |

### Does better selection actually help?

| ✅ Evidence for | ⚠️ Evidence against |
|---|---|
| **LESS:** a curated **5%** of data can beat the full set | **70%** of prod teams only *prompt* models, don't weight-tune (MAP study) — shrinks the base |
| **LIMA:** 1,000 curated examples competitive at 65B | LLM-judge evals have position bias + template sensitivity |
| 2025 study: curated mixtures beat larger baselines | Adjacent platforms already bundle much of the loop — **Braintrust is closest** |

### Open questions
- How many teams are *actually* weight-tuning today (vs. just prompting), and how fast is that growing?
- Can K\* own the "painful middle" (failure clustering, judge calibration, targeted selection) without becoming a full suite?
- What does a head-to-head vs. Braintrust's workflow look like?
