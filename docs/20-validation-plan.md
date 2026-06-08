# 20 · Validation Plan — The Kill-Shot

🟢 **Strongest topic — most-developed** · [← dashboard](../README.md) · source: [iteration-2](../archive/iteration-2.md) · [technical-brief](../archive/technical-brief.md)

> **Verdict —** A **twin kill-shot** in a 30-day window: a **technical benchmark** proving K\* beats hard baselines on *real* data, **and** a **wallet kill-shot** of 10–15 ICP buyer calls. Both must pass.

### Two gates

```mermaid
flowchart TD
    subgraph TECH[🧪 Technical kill-shot]
        T1[Real partner dataset] --> T2[Train: K* subset vs baselines] --> T3{Beat them by a real margin<br/>+ survive CIs<br/>+ transfer 1 checkpoint?}
    end
    subgraph WALLET[💰 Wallet kill-shot]
        W1[10–15 ICP calls] --> W2{≥3 of 10:<br/>real pain + data/eval<br/>+ would pay + recurring?}
    end
    T3 -->|both yes| GO[✅ Build]
    W2 -->|both yes| GO
    T3 -->|no| STOP[⛔ Pivot / stop]
    W2 -->|no| STOP
```

### The baseline arms (technical gate)

`full data` · `random-K` · `dedup` · `highest-loss` · `reward-margin` · `verifier` · `Tier-1` — **K\* must beat all of them.**

Iteration 2 added two **commercial** pass conditions: *"would change their next training run"* and *"would pay to run it again."*

### Reality check

| ✅ For | ⚠️ Against |
|---|---|
| Most-iterated, most-rigorous part of the doc | Iteration 1's design was labeled the **"wrong experiment"** (random-only, toy data) |
| Prefers real partner data over public sets | Depends on a partner sharing data + weights in 30 days (→ [Legal](./15-legal-regulatory.md)) |
| Commercial + technical gates together | *"Most of the time goes to making the eval trustworthy"* — instability can eat the timebox |

### Open questions
- What **quantitative margin** = "a real margin"? *(decide before running)*
- Real partner data vs. public fallback — which is the Day-1 plan, and is a partner secured?
- How is "transfers one checkpoint forward" operationalized?
