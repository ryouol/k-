# 13 · Unit Economics

🔴 **Empty on K\*'s side — biggest content gap** · [← dashboard](../README.md) · source: [non-technical-brief](../archive/non-technical-brief.md)

> **Verdict —** The doc has a **customer-facing ROI calculator** but **no K\*-side cost/margin model**. We can show the customer saves money; we cannot yet show *K\* makes money per audit.*

### What exists vs. what's missing

| ✅ Customer ROI (exists) | 🔴 K\* economics (missing) |
|---|---|
| Labeling $ avoided | COGS per audit |
| Eng hours saved | GPU cost of comparison training runs + eval |
| Training runs avoided | Founder-time per audit |
| *"Avoid $20K labeling + 40 eng hrs → a $10K audit is easy"* | Gross margin · recurring-tier margin |

### ⚠️ The unmodeled cost
An audit requires **training full-vs-subset models and running evals** — real GPU + founder time. The $5–25K price is never reconciled against that delivery cost.

### Open questions — *build this from scratch*
- What does it **cost K\* to deliver one audit** (GPU hours + eval + founder time)?
- At what audit volume does founder time stop being the bottleneck?
- What gross margin does the recurring tier carry, given per-checkpoint re-scoring?
