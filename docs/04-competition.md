# 04 · Competition

🟡 **Drafted** · [← dashboard](../README.md) · source: [non-technical-brief](../archive/non-technical-brief.md) · [iteration-1](../archive/iteration-1.md)

> **Verdict —** Five buckets of incumbents each answer a *different* question. K\* claims a distinct one: *"what is each example worth, and what action to take?"* The hardest competitor isn't a startup — **it's a strong ML engineer's internal script.**

### The landscape

| Bucket | Players | Threat | K\*'s line |
|---|---|:---:|---|
| Tracing / eval | LangSmith, Weave, Braintrust, Langfuse | 🟧 High | "They show failures. We turn failures into actions." |
| Data engines / labeling | Scale, Surge, Mercor, Turing, Labelbox | 🟥 Very high — *own the budget* | "They label what you send. We decide what's worth labeling." |
| Curation | Snorkel, Voxel51, Lightly, Cleanlab | 🟧 High | "They clean data. We prove which data moves the model." |
| Robotics data | Foxglove, Roboto, Formant | 🟨 Medium | adjacent, later |
| **Internal build** | The labs + any good ML eng | 🟥 Major substitute | **must beat their script** |

### The real fight

| ✅ For | ⚠️ Against |
|---|---|
| Clean positioning vs. each bucket | Must beat dedup, highest-loss, reward, verifier, random — *"if it can't, it isn't a company yet"* |
| Distinct question no one else answers head-on | Tracing tools are the natural place to **bolt on** scoring |
| | Doc already concedes "highest-loss performs about the same" in spots |

### Open questions
- Can K\* beat the cheap baselines by enough margin that someone pays **repeatedly**?
- How defensible is the outcome dataset before LangSmith/Scale (who already have traces) replicate it?
