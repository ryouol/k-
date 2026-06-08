# 🎯 Company Plan

[← back to dashboard](./README.md) · *The canonical snapshot. When the thesis moves, this is what gets rewritten.*

> **One-liner —** K\* helps AI teams turn eval failures into better training-data decisions.
> **Pitch —** *Same training budget. Better model. Proven on your evals.*

---

## The core loop

```mermaid
flowchart LR
    A[🔴 Eval failures] --> B[🎯 Data actions]
    B --> C[⚙️ Training run]
    C --> D[📈 Measured delta]
    D -. which actions worked .-> A
```

K\* answers: *What should we train on? Label? Delete? Turn into an eval? What caused the regression? Which examples actually moved the model?*

## The core insight

Teams aren't only bottlenecked by **getting** data anymore. The real question is **which data makes the model better** — and one fine-tune can lift one capability while regressing another. So K\* isn't a "data valuation" company; it's a **post-training experiment system that proves which data actions improve the model.**

## Who we sell to first

| ✅ Sell to | ❌ Not yet |
|---|---|
| Series A/B agent startups (coding, support, browser, sales) | Frontier labs — they build it in-house |
| Vertical AI doing fine-tuning (legal, health, finance) | Teams that only prompt off-the-shelf models |
| Teams already paying for labeling / expert review | Teams that can't share data or have no evals |

**Buyers:** Founder/CTO · Head of AI · Post-training lead · ML infra lead · Data lead.

## The first product — *Data Action Audit* (paid, report-only)

> *We benchmark your post-training data against hard baselines and tell you what to train, label, delete, or turn into evals.*

| Customer provides | K\* returns |
|---|---|
| Dataset / traces | Dataset health report + baseline comparison |
| Model / checkpoint | Recommended training subset + label queue |
| Evals or target failure mode | Eval candidates · dup/noise · regression-risk clusters |
| Current training recipe | Measured performance delta · ROI · next-run plan |

The audit de-risks everything at once: technical lift, urgency, budget, data access, trust, repeatability.

## Why it's different · the moat

- **Different question:** competitors say *"what happened"* (LangSmith, W&B) or *"we'll label what you send"* (Scale, Surge). K\* says *"what action to take next — and did it move the model?"*
- **Moat is the loop, not the algorithm:** a proprietary dataset of *example → action → method → eval delta*, plus eval ownership + training-loop integration + routing lock-in.

## Status & the bar to clear

🟡 **Pre-traction.** Everything is gated on the [kill-shot](./docs/20-validation-plan.md). The thesis is **dead** if K\* can't beat cheap baselines (dedup / highest-loss / reward) by a real margin, or if scores don't transfer one checkpoint forward.

## Decisions still open

| Decision | Current lean |
|---|---|
| First domain | Code (verifiable, clean evals) |
| First ICP | Series A/B agent startups |
| Name | `K*` (working) |
| Wedge SKU | The paid Data Action Audit |
| Moat threshold | How much must score-value transfer to be a company, not a service? |
