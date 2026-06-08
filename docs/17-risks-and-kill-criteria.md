# 17 · Risks & Kill Criteria

🟢 **Strong — concrete and honest** · [← dashboard](../README.md) · source: [iteration-1](../archive/iteration-1.md) · [iteration-2](../archive/iteration-2.md)

> **Verdict —** Risks converge on **one existential risk: cheap baselines capture most of the lift.** Kill criteria are quantified and unusually honest — many are plausible to trip.

### Risk → kill signal

| Risk | Kill signal |
|---|---|
| 🥇 **Cheap baselines win** | top-K ≈ random-K / can't beat dedup or highest-loss → *thesis dead* |
| Score half-life | scores don't transfer one checkpoint forward → *no recurring value* |
| Eval noise | result lands within confidence-interval noise |
| Customer trust | security review blocks every deal |
| VPC vs. flywheel | can't learn cross-customer → moat doesn't compound |
| Incumbent bundling | LangSmith/Scale ships routing before K\* has lock-in |
| Becomes consulting | "only useful as a one-time project," won't repeat |

### Reality check

| ✅ For | ⚠️ Against |
|---|---|
| Kill criteria are quantified, not vibes | Many failure modes are plausible to trip |
| Honesty is a strength with investors | **All** must be avoided — compounding probability of a kill |
| Mitigations named (T0/T1 pre-filter, cluster-level claims) | "Market too small" answered only with "go validate," not sized |

### Open questions
- What **margin** over the best baseline counts as "a real margin"? *(never quantified — decide before running)*
- How many domains must hold — 3 (Founding) or 1 (later)?
- Is "within eval noise" a specific CI-overlap threshold?
