# 09 · Moat

🟡 **Drafted — real only if one experiment passes** · [← dashboard](../README.md) · source: [technical-brief](../archive/technical-brief.md) · [iteration-1](../archive/iteration-1.md)

> **Verdict —** The moat is **not the algorithm** (fragile). It's the proprietary **outcome-feedback dataset** — accumulated across every run — plus eval ownership, training-loop integration, and routing lock-in.

### What compounds

```mermaid
flowchart LR
    E[Example] --> A[Action taken]
    A --> M[Training method]
    M --> D[Eval delta]
    D --> DB[(Outcome dataset<br/>grows every run)]
    DB -. better recommendations .-> A
```

> *"Competitors have data about data. We have data about what makes models better."*

### Reality check

| ✅ For | ⚠️ Against |
|---|---|
| Consistent 6-part moat across all drafts | Flagged as **THE critical risk** — scoring value may decay fast |
| Compounds with every customer run | **VPC-first vs. cross-customer flywheel** is an admitted contradiction |
| Hard to replicate the loop, not just the score | Compounds **only if** score half-life transfers across checkpoints |

### ⚠️ The make-or-break dependency
If data value **doesn't** transfer one checkpoint forward, K\* is a per-run service — a smaller business, not a moated platform. → tested in [Validation Plan](./20-validation-plan.md).

### Open questions
- Does value transfer one checkpoint forward? (the half-life test)
- Can privacy-preserving cross-customer learning work without raw data leaving the VPC?
