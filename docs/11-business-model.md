# 11 · Business Model

🟡 **Drafted** · [← dashboard](../README.md) · source: [non-technical-brief](../archive/non-technical-brief.md)

> **Verdict —** **Land-and-expand:** a one-time audit proves value, then converts to recurring product. The audit validates demand *before* any SaaS is built.

### Land → expand

```mermaid
flowchart LR
    A["Design partner<br/>free / low + data"] --> B["Early audit<br/>$5–15K"]
    B --> C["Strong audit<br/>$15–25K+"]
    C --> D["Recurring<br/>startup $1–10K/mo · VPC $50–250K/yr"]
```

### Whose budget pays

| Existing budget line | Why it applies |
|---|---|
| Labeling / expert review | Spend it on the *right* data |
| ML infra / training compute | Fewer wasted runs |
| Eng productivity | Less manual trace inspection |
| Model quality | The outcome they actually care about |

*No net-new "data valuation" budget required — that's the point.*

### Reality check

| ✅ For | ⚠️ Against |
|---|---|
| Pricing tiered by maturity | *"Don't pitch annual contracts until the audit repeats"* |
| Pulls from budgets that already exist | *"Don't lead with compute savings — may be too small"* |
| | Audit price overlaps one engineer's scripting cost — value must clearly exceed it |

### Open questions
- What's the **audit → recurring conversion rate**?
- Which budget line closes fastest? (best guess: labeling + eng time + model quality)
- Does usage-based per-1K scoring scale to real ARR?
