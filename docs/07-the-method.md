# 07 · The Method — How Scoring Works

🟡 **Drafted** · [← dashboard](../README.md) · source: [technical-brief](../archive/technical-brief.md) · [founding-brief](../archive/founding-brief.md)

> **Verdict —** A **tiered signal stack**, never a black box. Every score decomposes into named signals you can show a customer.

### The stack

```mermaid
flowchart TD
    T0[Tier 0 · Structural / cheap<br/>kills the easy 40–60% of waste] --> T1[Tier 1 · Model-aware forward pass]
    T1 --> T2[Tier 2 · Gradient similarity<br/>★ the differentiator]
    T2 --> T3[Tier 3 · Influence / attribution<br/>premium, selective]
    T3 --> T4[Tier 4 · Outcome-trained meta-scorer<br/>★ the moat]
    style T2 fill:#1f6feb,color:#fff
    style T4 fill:#238636,color:#fff
```

### How scores combine

```
value = 0.35·grad_sim + 0.20·difficulty + 0.15·verifier_fail
      + 0.15·uncertainty + 0.10·rarity − 0.25·redundancy − 0.30·noise
```
Maps to research: IFD · DPO reward-gap · LESS · TRAK/EK-FAC.

### Reality check

| ✅ For | ⚠️ Against |
|---|---|
| Interpretable — multiple named scores, not one number | Doc concedes "a heuristic bundle captures most of the value early" |
| Tier 0 alone removes 40–60% of waste cheaply | The fancy estimator is **not** the moat |
| Each tier maps to a real paper | Scores are model/checkpoint-relative — may not be stable |

### Open questions
- Which combining weights actually hold **across customers**?
- Does Tier 2 add measurable lift over Tier 0+1 alone?
- How to set the redundancy (λ) and noise (μ) penalties?
