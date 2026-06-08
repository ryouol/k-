# 05 · The Product

🟡 **Drafted** · [← dashboard](../README.md) · source: [technical-brief](../archive/technical-brief.md) · [company-plan-original](../archive/company-plan-original.md)

> **Verdict —** Ship the paid **Data Action Audit** (report-only) first. CLI → API → dashboard come later, deliberately deferred. Long-run vision: the data-valuation + routing engine — *"the decision layer of the agent data flywheel."*

### Surface sequencing

```mermaid
flowchart LR
    A[📋 Audit<br/>report-only] --> B[⌨️ CLI] --> C[🔌 API] --> D[📊 Dashboard]
    style A fill:#1f6feb,color:#fff
    style D fill:#30363d,color:#888
```

*Build the audit engine now. The dashboard is last, not first.*

### The audit, concretely

| Customer provides | K\* returns |
|---|---|
| Dataset / traces (10K–100K) | Health report + baseline comparison |
| Model / checkpoint | Recommended train subset + label queue |
| Evals / target failure | Eval candidates · dup-noise · regression clusters |
| Training recipe | Performance delta · ROI · next-run plan |

### Reality check

| ✅ For | ⚠️ Against |
|---|---|
| Deliverables specified + consistent across drafts | Will buyers accept **report-only** as a product (vs. consulting)? |
| Clear "engine → CLI → API → dashboard" order | Founding Brief's "4 dashboards / killer features" are legacy aspiration, not the wedge |
| Well-defined per-item output schema | Gated on a **trustworthy eval harness** before any scorer ships |

### Open questions
- Report-only vs. consulting perception — how do we signal *product*?
- Which single eval domain ships first (code proposed)?
- Minimum dataset size for a credible audit?
