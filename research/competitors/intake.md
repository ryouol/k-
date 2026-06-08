# Intake — K\* Competitive Intelligence

*Skill: startup-competitors | Built on existing K\* repo docs*

## Product
**K\*** — eval-first data selection for LLM post-training. Turns eval failures into training-data decisions: *what to train on, label, delete, downweight, or turn into evals.* First product is a paid **Data Action Audit** (benchmark a team's post-training data against hard baselines; report-only). Long-run vision: a data-valuation + routing engine — "the decision layer of the agent data flywheel."

## Problem & who
Post-training teams can't tell **which data actually makes the model better**. They guess (use-all / dedup / highest-loss / reward-filter / eyeball traces). K\* proves which data *actions* move the model.
**Target:** Series A/B agent startups (coding, support, browser, sales agents) + vertical AI fine-tuning teams (legal, health, finance). Buyers: Founder/CTO, Head of AI, post-training lead, ML infra lead, data lead.

## Market / category
Sits at the overlap of: LLM eval & observability · data labeling/RLHF engines · data curation/quality · post-training data-selection (mostly research today).

## Known competitor buckets
- **Eval / tracing / observability:** LangSmith (LangChain), W&B Weave, Braintrust, Langfuse, Arize Phoenix, Comet Opik, HumanLoop, Patronus AI, Galileo
- **Data engines / labeling / RLHF:** Scale AI, Surge AI, Mercor, Turing, Labelbox, Snorkel, Argilla, Label Studio (HumanSignal)
- **Data curation / quality:** Cleanlab, Lightly, Voxel51, Datology AI, Nomic
- **Internal build / in-house scripts** — the hardest substitute

## Deliverable
A beautiful, chart-rich `docs/04-competition.md` (battle cards + comparison + pricing + references), backed by full skill deliverables under `research/competitors/`.
