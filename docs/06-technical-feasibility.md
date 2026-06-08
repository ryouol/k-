# 06 · Technical Feasibility

🟡 **Drafted** · [← dashboard](../README.md) · source: [technical-brief](../archive/technical-brief.md) · [founding-brief](../archive/founding-brief.md)

> **Verdict —** Feasible by **standing on published research** (TRAK, EK-FAC/Kronfluence, LESS, SemDeDup) rather than inventing attribution. The bet is integration + outcome feedback, not a new estimator. MVP = a plain Python stack with an 8-step build.

### The core objective

$$\pi^* = \arg\max \; [\text{EvalGain} - \text{Cost}]$$

Influence approximation:  `ΔL_eval ≈ −lr · ∇_evalᵀ · H⁻¹ · ∇_train(example)`

### Cost ladder (what's MVP vs. later)

| Tier | What | MVP? |
|---|---|:---:|
| 0–1 | Structural + forward-pass signals | ✅ now |
| 2 | Gradient similarity (low-rank, last-layer/LoRA) — *the differentiator* | ✅ thin version |
| 3 | TRAK / EK-FAC influence | ⏳ premium, later |

### Reality check

| ✅ For | ⚠️ Against |
|---|---|
| Math is grounded; "thin Tier-2" avoids full influence functions | Exact computation is intractable — can't train a model per subset |
| Repo structure + 8-step MVP already exist | Gradient datastore is expensive → run Tier-2 only on pre-filtered candidates |
| Standard stack (FastAPI / Postgres / Parquet) | **Everything depends on eval stability** — *"unstable eval → every score is fake"* |

### Open questions
- Does Tier-2 gradient similarity beat the heuristic bundle on a **real customer dataset**?
- Can it run **inside customer VPC** against their weights at acceptable cost?
- Which parameter subset gives the best signal/cost tradeoff?
