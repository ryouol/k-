# 08 · Differentiation

🟡 **Drafted** · [← dashboard](../README.md) · source: [founding-brief](../archive/founding-brief.md) · [company-plan-original](../archive/company-plan-original.md)

> **Verdict —** Differentiation is the **question asked**, not a feature. Everyone else answers "what happened / how to label / what's in the set." K\* answers *"what action to take next — and did it move the model?"*

### Same data, different question

| They ask | We ask |
|---|---|
| LangSmith / W&B: *"What happened?"* | *"What should we do about it?"* |
| Scale / Surge: *"What do you want labeled?"* | *"What's worth labeling?"* |
| Cleanlab / Snorkel: *"What's noisy?"* | *"What actually moves the model?"* |

Plus: **routing, not just ranking** — K\* outputs actions (train / label / delete / evalify), not a sorted list.

### Reality check

| ✅ For | ⚠️ Against |
|---|---|
| Clean per-competitor positioning | The hardest competitor is the **in-house script**, not a startup |
| Model- and eval-relative (re-runs per checkpoint) | Tracing tools are a natural place to bolt scoring on |
| Routing is a genuinely different output | Is "model-relative" defensible, or just re-runnable by anyone? |

### Open questions
- Can K\* beat the in-house script across **all** hard baselines?
- Is model-relative scoring a moat or a commodity?
