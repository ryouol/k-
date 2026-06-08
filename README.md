# K\*

> **Eval-first data selection for LLM post-training.**
> Turn eval failures into better training-data decisions — *same budget, better model.*

```mermaid
flowchart LR
    A[🔴 Eval failures] --> B[🎯 Data actions<br/>train / label / delete / evalify]
    B --> C[⚙️ Training run]
    C --> D[📈 Measured improvement]
    D -. proves which actions worked .-> A
```

### The bet in 30 seconds

- Post-training teams don't lack data — they lack a way to know **which data makes the model better**.
- Today they guess: use everything, dedup, sort by loss, filter by reward, eyeball traces.
- K\* **proves which data actions move the model** — what to train, label, delete, or turn into an eval.
- First product: a paid **Data Action Audit**. *If teams won't pay for the audit, they won't pay for SaaS.*
- It's a real company **only if** K\* beats cheap baselines by a real margin **and** score-value transfers across checkpoints. Both unproven → [the kill-shot](./docs/20-validation-plan.md) decides.

### Start here

| | |
|---|---|
| 🎯 [**Company Plan**](./company-plan.md) | The canonical snapshot — what we believe right now |
| 🧪 [**Validation Plan**](./docs/20-validation-plan.md) | The one experiment that decides build / pivot / stop |

---

## 📊 Research dashboard

Each topic is one short, visual doc. Status: 🟢 decided · 🟡 drafted, needs numbers · 🟠 partial · 🔴 empty.

**Market & Customer**
| # | Topic | Status | The question it answers |
|---|---|:---:|---|
| 01 | [Customer Pain](./docs/01-customer-pain.md) | 🟢 | Is the pain real and urgent? |
| 02 | [Market Size](./docs/02-market-size.md) | 🟡 | Is the market big enough to matter? |
| 03 | [Timing](./docs/03-timing.md) | 🟡 | Why now and not 2 years ago? |
| 04 | [Competition](./docs/04-competition.md) | 🟡 | Who else can do this, why do we win? |

**Product & Technology**
| # | Topic | Status | The question it answers |
|---|---|:---:|---|
| 05 | [The Product](./docs/05-product.md) | 🟡 | What are we selling, in what order? |
| 06 | [Technical Feasibility](./docs/06-technical-feasibility.md) | 🟡 | Can this team build it, at what cost? |
| 07 | [The Method](./docs/07-the-method.md) | 🟡 | How does scoring actually work? |
| 08 | [Differentiation](./docs/08-differentiation.md) | 🟡 | Why us, specifically? |
| 09 | [Moat](./docs/09-moat.md) | 🟡 | What stops a copycat? |

**Business & Go-To-Market**
| # | Topic | Status | The question it answers |
|---|---|:---:|---|
| 10 | [Wedge](./docs/10-wedge.md) | 🟡 | Smallest first thing that proves it all? |
| 11 | [Business Model](./docs/11-business-model.md) | 🟡 | How do we make money, from whose budget? |
| 12 | [Go-To-Market](./docs/12-go-to-market.md) | 🟡 | How do we reach the first 20–50 customers? |
| 13 | [Unit Economics](./docs/13-unit-economics.md) | 🔴 | Does one audit make money for *us*? |
| 14 | [Retention](./docs/14-retention.md) | 🟡 | Why do they come back and spend more? |

**Risk · Team · Story**
| # | Topic | Status | The question it answers |
|---|---|:---:|---|
| 15 | [Legal / Regulatory](./docs/15-legal-regulatory.md) | 🟡 | What could block deals? |
| 16 | [Team–Founder Fit](./docs/16-team-founder-fit.md) | 🟠 | Why is this the team to build it? |
| 17 | [Risks & Kill Criteria](./docs/17-risks-and-kill-criteria.md) | 🟢 | What proves it's *not* a company? |
| 18 | [Investor Narrative](./docs/18-investor-narrative.md) | 🟢 | Is the story fundable? |
| 19 | [Roadmap](./docs/19-roadmap.md) | 🟡 | What happens in 30/90 days, 18 months? |
| 20 | [Validation Plan](./docs/20-validation-plan.md) | 🟢 | The kill-shot experiment |

---

## 🗂 How this repo is organized

Three layers, kept separate so they don't tangle:

```
k-/
├── README.md            ← you are here (the map)
├── company-plan.md      ← DECISION: what we believe now
├── docs/                ← EVIDENCE: 20 short topic docs (above)
└── archive/             ← HISTORY: the original briefs, frozen
    ├── founding-brief.md          iteration-1.md   iteration-2.md
    ├── company-plan-original.md   non-technical-brief.md
    ├── technical-brief.md         sources.md
```

| Layer | Where | Changes |
|---|---|---|
| **Decision** — what we believe now | `company-plan.md` | rewritten when the thesis moves |
| **Evidence** — why, by topic | `docs/` | grows as research lands |
| **History** — how it evolved | `archive/` | frozen, never edited |

**Every `docs/` file follows the same shape:** a one-line **verdict**, a **visual**, ✅ evidence-for / ⚠️ evidence-against side by side, and **open questions**. Read any one in under a minute.
