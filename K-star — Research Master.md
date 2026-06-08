# How to Use This Doc

**This is the reorganized spine for the K\* founding research.** The old doc piled four whole-plan rewrites (Founding Brief → Iteration 1 → Iteration 2 → Company Plan) on top of two giant "everything" briefs (Non-Technical, Technical), while the actual deep-research tabs sat empty. This version separates three things that were tangled together:

| Layer | Tab(s) | What it answers | Changes often? |
| --- | --- | --- | --- |
| **Decision** | `Company Plan` | What do we believe *right now*? | Rewritten when the thesis moves |
| **Evidence** | `01–20` deep-research tabs | *Why* do we believe it — and what would kill it? | Grows as research lands |
| **History** | `Archive` | How did the thinking evolve? | Frozen — never edited |

## The tab tree (how to nest this in Google Docs)

```
📍 How to Use This Doc          ← read-me-first tab
🎯 Company Plan                 ← the single source of truth (canonical snapshot)

▾ DEEP RESEARCH                 ← parent tab; the 20 below are child tabs
   ├ MARKET & CUSTOMER
   │   01 · Customer Pain        🟢 done
   │   02 · Market (TAM/SAM/SOM) 🟡
   │   03 · Timing / Why Now     🟡
   │   04 · Competition          🟡
   ├ PRODUCT & TECHNOLOGY
   │   05 · The Product          🟡
   │   06 · Technical Feasibility🟡
   │   07 · The Method           🟡
   │   08 · Differentiation      🟡
   │   09 · Moat                 🟡
   ├ BUSINESS & GO-TO-MARKET
   │   10 · Wedge                🟡
   │   11 · Business Model       🟡
   │   12 · Distribution / GTM   🟡
   │   13 · Unit Economics       🔴 K*-side missing
   │   14 · Retention & Expansion🟡 hypothesis only
   └ RISK, TEAM & NARRATIVE
       15 · Legal / Reg / Risk   🟡
       16 · Team–Founder Fit     🟠 role spec only
       17 · Risks & Kill Criteria🟢 strong
       18 · Investor Narrative   🟢 strong
       19 · Roadmap & Milestones 🟡
       20 · Validation Plan      🟢 strongest

▾ ARCHIVE — Source Material      ← collapsed; the original drafts, frozen
   Founding Research Brief · Iteration 1 · Iteration 2 ·
   Non-Technical Brief · Technical Brief · Appendix A — Sources
```

**Status key:** 🟢 researched & decided · 🟡 drafted from existing material, needs verification/numbers · 🟠 partial · 🔴 empty, research needed.

## Every deep-research tab uses the same template

That consistency is the whole point — anyone can open any tab and instantly find the verdict, the evidence on both sides, and what's still unknown:

> **Key question** — the one thing this tab must answer
> **Status** — 🟢/🟡/🟠/🔴
> **Current verdict** — 1–3 sentences: our best current answer
> **Evidence FOR** — what supports the verdict (with numbers/sources)
> **Evidence AGAINST / open risks** — what cuts against it
> **Open questions — what to research next** — concrete, K\*-specific
> **Source material already in this doc** — pointers into the Archive so nothing is lost

## Decisions still open for the team

Pulled out of the old "Open Questions" tab so they don't get buried:

- **First domain** — code is the proposed pilot (verifiable, clean evals). Confirm vs. math/tool-use.
- **First ICP** — Series A/B agent startups vs. vertical fine-tuning teams. Which responds to outbound first?
- **Name** — `K*` is the working name; shorter-is-better is the stated preference.
- **Wedge SKU** — the paid *Data Action Audit* is the current answer.
- **Build vs. wrap** — what to build vs. stand on (TRAK, LESS, Kronfluence, vLLM, etc.).
- **Moat threshold** — how much must score-value transfer across checkpoints to be a company, not a service?

---

# 🎯 Company Plan

*The canonical snapshot. When the thesis moves, this tab is what gets rewritten — everything else is evidence or history.*

## One-line pitch
K\* helps AI teams turn eval failures into better training-data decisions.

## Simple customer pitch
**Same training budget. Better model. Proven on your evals.**
K\* tells AI teams what to train, label, delete, downweight, or turn into evals — so they stop guessing which data actually improves their model.

## The core insight
AI teams are no longer only bottlenecked by *getting more data*. For post-training, the real question is: **which data actually makes the model better?**

Today teams guess with rough heuristics — use all the data, dedup repeats, sort by highest loss, filter by reward score, manually inspect failures, randomly sample traces. That isn't good enough when one fine-tune can improve one capability but regress another.

So K\* should **not** position as a "data valuation" company. It should start as a **post-training experiment system that proves which data actions improve model behavior.**

## What K\* does
Connects four things into one loop:

**Eval failures → Data actions → Training runs → Measured model improvement**

It answers: What should we train on? Label? Delete? Turn into an eval? What caused the regression? Which examples actually moved the model?

## Who we sell to first
**Not frontier labs** — they build internally. Start with teams that have real post-training pain but not enough internal infra:

1. **Series A/B agent startups** — coding, browser, support, sales, research, workflow agents.
2. **Vertical AI doing fine-tuning** — legal, healthcare admin, finance, support, enterprise copilots.
3. **Teams already paying for labeling / expert review** — they have budget; help them spend it better.

Buyers: Founder/CTO · Head of AI · Post-training lead · ML infra lead · Applied AI lead · Data lead.

## The first product
**Not** a SaaS dashboard. A paid **K\* Data Action Audit.**

> *Promise:* We benchmark your post-training data against hard baselines and tell you what to train, label, delete, or turn into evals.

- **Customer provides:** dataset/traces · model/checkpoint · evals or target failure mode · current training recipe.
- **K\* returns:** dataset health report · baseline comparison · recommended training subset · recommended label queue · eval candidates · duplicate/noise clusters · regression-risk clusters · measured performance delta · dollar/time ROI estimate · next-run recommendation.

The audit is the de-risking instrument: it tests technical lift, buyer urgency, budget, data access, trust, ROI, and repeatability in one move. *If customers won't pay for the audit, they won't pay for SaaS.*

## What makes it different
K\* isn't ranking examples — it's **proving which data actions changed model behavior.**
- vs. LangSmith / Braintrust / W&B → they answer *"what happened?"*
- vs. Scale / Surge → they label what you send; K\* decides *what's worth labeling.*

## The moat (current bet)
Not the algorithm (fragile). The **outcome-feedback dataset**: *example → action → training method → eval delta*, accumulated across runs — plus eval ownership, training-loop integration, and routing/workflow lock-in. *"Competitors have data about data; we have data about what makes models better."*

## Current status & the bar
**Pre-traction.** Everything is gated on the **kill-shot experiment** (see tab `20 · Validation Plan`). The thesis is dead if K\* can't beat cheap baselines (dedup / highest-loss / reward-score) by a real margin, or if score-value doesn't transfer one checkpoint forward.

---

# 01 · Customer Pain

> **Key question:** Is there real, urgent, multi-team pain that K\* uniquely relieves — or just a nice-to-have?
> **Status:** 🟢 Done — this is the model for what a finished tab looks like.

## Current verdict
The strongest version of the thesis is **not** "every AI team needs a standalone data-selection product." It's: teams shipping customer-facing or business-critical AI increasingly need a **closed loop** that converts production failures into calibrated evals, high-value labeled data, and targeted dataset updates before the next release. K\* is highest-value as an **overlay on existing observability/eval stacks**, not as another general-purpose LLMOps suite.

## Evidence FOR
- Anthropic argues good evals make behavioral changes visible *before* they hit users and compound over an agent's lifecycle; OpenAI's optimization workflow describes the same eval→tune→update-dataset flywheel.
- Pain is broad and real: McKinsey — 88% of orgs use AI in ≥1 function but most haven't scaled, and only 39% report any EBIT impact. KPMG — 66% of employees rely on AI output without checking accuracy; 56% have made mistakes because of AI.
- Production failures aren't edge cases: Sinch 2026 (2,527 enterprise decision-makers) — 62% have AI agents in production, **74% have rolled back a deployed agent** due to governance failure, 84% of AI eng teams spend ≥half their time on guardrails. McKinsey — 51% of AI users hit ≥1 negative consequence, ~⅓ from inaccuracy.
- Better selection demonstrably moves models: LESS — a curated **5%** of instruction data can beat the full set; LIMA — 1,000 curated examples competitive at 65B; 2025 open-corpora study — curated task-aware mixtures match/beat larger baselines.

## Evidence AGAINST / open risks
- Most production teams aren't weight-tuning-heavy yet: the MAP study finds **70% rely on prompting** off-the-shelf models, and 74% depend on human eval — shrinking the "post-training pain" base.
- Judge-based evals are useful but imperfect — GPT-4-class judges hit >80% human agreement, but later work shows position bias, adversarial vulnerability, and template-sensitivity.
- Adjacent platforms already bundle large parts of the loop (tracing, online/offline evals, human review, experiments, prompt mgmt, trace-to-dataset). **Braintrust is closest to this vision today.**

## Open questions — what to research next
- How many teams are actually in the "post-training pain" zone (weight-tuning, not just prompting) *today*, and how fast is that growing?
- Can K\* win the "painful middle of the loop" — failure clustering, judge calibration, human-review orchestration, targeted selection — without becoming a full LLMOps suite?
- What does a head-to-head against Braintrust's workflow economics look like?

## Source material already in this doc
- This section was already written — it lives in the Non-Technical Brief region (Archive, ~line 5184). It is the template; keep it as-is.

---

# 02 · Market — TAM / SAM / SOM

> **Key question:** Is the served market big and growing fast enough for a venture-scale outcome?
> **Status:** 🟡 Drafted — needs real numbers; this is the weakest-sized tab.

## Current verdict
TAM is asserted as a "multi-billion-dollar" overlap of agentic AI + MLOps/LLMOps + data labeling + post-training infra, but **with no sourced number**. SAM = AI teams actively post-training (10K–1M examples/traces, spending on labeling/eval/fine-tuning). SOM is the only concretely scoped layer: a small named beachhead.

## Evidence FOR
- SOM is concrete: **20–50 exact-fit companies**, 3–5 design partners, 5–10 paid audits, 2–3 recurring customers in the first 12–18 months.
- K\* sits across three *growing* markets — agentic AI (fastest-growing customer category), data labeling/expert feedback, and MLOps/LLMOps/eval infra.

## Evidence AGAINST / open risks
- The doc itself never sizes TAM — "K\* should not claim it owns the entire market today." A council critique is blunt: *"The buyer is small now and possibly shrinking… no one sized the market or named the budget holder… serviceable market may be a few hundred startups… 'data valuation' is not a line item anyone has budget for."*
- Frontier labs (the largest data owners) build in-house and won't ship data out.

## Open questions — what to research next
- **Bottom-up SAM:** actual count of Series A/B agent + vertical-AI teams with 10K–1M post-training examples. Build the denominator.
- **Budget line:** who owns the spend — post-training eng, data, or ML infra? Is there a real line item?
- **Durability:** does SOM convert to recurring revenue, or churn to in-house/trainer-native selection within ~18 months?

## Source material already in this doc
- Non-Technical Brief → §3 Market Story (~3977), §4 Market Size / TAM·SAM·SOM (~4012–4078)
- Non-Technical Brief → Deck Slide 7 "Market" (~4815)
- Iteration history → Council critique #2 on market size (~1347)

---

# 03 · Timing — Why Now

> **Key question:** Why does this win in 2026 and not two years ago or two years from now?
> **Status:** 🟡 Drafted — strong narrative, verify the market figures.

## Current verdict
Three converging tailwinds: (1) capability has shifted from pretraining to **post-training** (trajectory > token); (2) **data-attribution research crossed the tractability line**; (3) the RLHF/data-labeling market is in upheaval and buyers are actively re-evaluating their stack.

## Evidence FOR
- Attribution is now tractable: **TRAK** (a handful of checkpoints, not thousands of models), **EK-FAC influence scaled to 52B params**, **LESS** (gradient datastore where 5% can beat 100%).
- Market in flux: Surge AI *reportedly* >$1B ARR / $25B+ valuation by mid-2025; Scale's Meta entanglement triggered a customer exodus to Mercor, Turing, Micro1.
- "Every Series A/B agent company is drowning in rollouts and has no data-value layer."

## Evidence AGAINST / open risks
- The "why now" rests on cheap heuristics *not yet being good enough* — but K\*'s own kill criterion is "if top-K ≈ random-K, the thesis is dead." Research being tractable ≠ it beating dedup/reward-score on messy data.
- Timing cuts both ways: if selection becomes table-stakes, trainers/labs ship it natively within ~18 months and the window closes.
- Surge/Scale figures are "reportedly" and unverified; not tied to K\*'s addressable budget.

## Open questions — what to research next
- Will trainer platforms / labs ship native data-selection before K\* gets lock-in?
- Does LESS-style "5% beats 100%" replicate on **messy customer agent traces**, not academic sets?

## Source material already in this doc
- Founding Research Brief → "Why Now — 2026" (~44–56)
- Non-Technical Brief → Deck Slide 3 "Why Now" (~4769)

---

# 04 · Competition

> **Key question:** Who else can answer K\*'s question, and why do we win?
> **Status:** 🟡 Drafted — landscape is well-mapped; the empirical "we beat the in-house script" proof is still missing.

## Current verdict
Five buckets of incumbents each answer a *different* question; K\* claims a distinct one — *"what is each example worth, and what data action to take?"* The biggest threats are **data engines/labelers** (own the budget) and **agent tracing/eval tools** (closest to the data). The hardest real competitor is **a strong ML engineer's internal script.**

## Evidence FOR
- Mapped landscape with named players + threat levels: tracing/eval (LangSmith, Weave, Braintrust, Langfuse, AgentOps, Laminar — High); data engines/labeling (Scale, Surge, Mercor, Turing, iMerit, Labelbox — Very High); curation (Snorkel, Voxel51, Lightly, Cleanlab, Aquarium — High); robotics (Foxglove, Roboto, Formant — Medium); internal build (the labs — major substitute).
- Crisp positioning lines: *"They label what you send. We decide what's worth labeling." / "They show failures. We turn failures into training actions."*

## Evidence AGAINST / open risks
- *"The hardest competitor is not another startup — a strong ML engineer can script this."* K\* must beat dedup, highest-loss, reward score, verifier pass/fail, random sample, manual inspection. **If it can't, it isn't a company yet.**
- Incumbent bundling: LangSmith or Scale adds data scoring; kill signal = "a major player ships routing before we have lock-in."
- Frontier labs build internally → don't sell to them first.

## Open questions — what to research next
- Can K\* empirically beat the cheap baselines by enough margin that someone pays *repeatedly*? (The central unanswered test — note the doc already concedes "highest-loss performs about the same" in places.)
- How defensible is the outcome-feedback dataset before an incumbent with existing trace data (LangSmith/Scale) replicates it?

## Source material already in this doc
- Founding Research Brief → §9 Competitive Landscape + Positioning Lines (~938–968), §10 Differentiation & Moat (~972)
- Iteration 1 → §18 Competitive Landscape, §19 Moat, §20 Risks (~2186–2305)
- Non-Technical Brief → §16 Competitive Positioning (~4571), Deck Slide 8 (~4823)

---

# 05 · The Product

> **Key question:** What exactly are we selling, in what order?
> **Status:** 🟡 Drafted — first SKU is clear; later surfaces are deferred by design.

## Current verdict
First product is a paid one-time **Data Action Audit** (report-only). SaaS/CLI/API/dashboard come later, in that order, explicitly deferred. Long-run vision: a data-valuation + routing engine — the "decision layer of the agent data flywheel."

## Evidence FOR
- Audit deliverables are concretely specified and consistent across three layers of the doc (health, baseline comparison, recommended train/label/delete/eval subsets, regression-risk clusters, ROI).
- Surface sequencing is explicit: **internal audit engine → CLI → API → dashboard last.**
- Output schema is well-defined: per-item value/noise/redundancy/difficulty scores + action + reason.

## Evidence AGAINST / open risks
- Founding Brief's "four dashboard surfaces" and "two killer features" are *aspirational legacy*, not the wedge — treat as future, not now.
- Naming drift between drafts ("trajectoryrank" → "kstar" CLI).
- "Eval-first" rule means the product is **gated on a trustworthy eval harness** before any scorer ships.

## Open questions — what to research next
- Will buyers accept a **report-only** deliverable as a product, vs. seeing it as consulting?
- Which single eval domain ships first (code is proposed)?
- Minimum dataset size for a credible audit (doc says 10K–100K)?

## Source material already in this doc
- Founding Research Brief → §3 Solution (~204), §4 Product Surface (~252)
- Company Plan → §4 What K\* Does, §6 First Product (~3462, ~3501)
- Technical Brief → §5 First Technical Product, §6 Product Surfaces (~5334)

---

# 06 · Technical Feasibility

> **Key question:** Can this actually be built, by this team, at acceptable cost?
> **Status:** 🟡 Drafted — strong research grounding; the "does it beat baselines on real data" proof is pending.

## Current verdict
Feasibility rests on **standing on published research** (TRAK, EK-FAC/Kronfluence, LESS, SemDeDup) rather than inventing attribution. The bet is integration + outcome feedback, not a novel estimator. MVP is a Python stack (FastAPI / Postgres / Parquet) with an 8-step build sequence.

## Evidence FOR
- Core objective is formalized: **π\* = argmax [EvalGain − Cost]**, with named approximations per tier.
- Influence math is grounded: ΔL_eval ≈ −lr · grad_evalᵀ · H⁻¹ · grad_train(e).
- A concrete **"thin Tier-2"** path avoids full influence functions: low-rank projected gradients over last-layer/LoRA weights + greedy diverse top-K. Repo structure + MVP sequence already exist.

## Evidence AGAINST / open risks
- Exact computation is intractable ("we cannot train a new model for every subset"); the gradient datastore is expensive — run Tier 2 only on Tier-0/1-filtered candidates.
- Tier 3 (TRAK/EK-FAC) is "premium/wow, not MVP."
- The whole edifice depends on eval stability — **"if the eval is unstable, every score is fake."**

## Open questions — what to research next
- Does Tier-2 gradient similarity actually beat the heuristic bundle on a **real customer dataset**?
- Can it run **inside customer VPC** against their weights at acceptable cost?
- Which parameter subset gives the best gradient signal/cost tradeoff?

## Source material already in this doc
- Founding Research Brief → §5 The Method (~369), §6 Technical Architecture (~487)
- Technical Brief → §3 Core Mathematical Problem (~5274), §12 Scoring Engine (~5742), §22–24 Repo/Build/Thin-T2 (~6347)

---

# 07 · The Method — How Scoring Works

> **Key question:** How does K\* actually decide what each example is worth?
> **Status:** 🟡 Drafted — well-specified; weights are unvalidated.

## Current verdict
A **tiered signal stack**, never a black box — every score decomposes into named signals:
- **Tier 0** structural/cheap (ms/item) — "kills the easy 40–60% of waste."
- **Tier 1** model-aware forward-pass.
- **Tier 2** gradient similarity — *the differentiator*.
- **Tier 3** influence/attribution — selective, premium.
- **Tier 4** outcome-trained meta-scorer — *the moat*.

## Evidence FOR
- Tiers map to specific research: IFD, DPO reward gap, LESS ("5% can beat 100%"), TRAK/EK-FAC.
- Explicit combining formula exists: `0.35·grad_sim + 0.20·difficulty + 0.15·verifier_fail + 0.15·uncertainty + 0.10·rarity − 0.25·redundancy − 0.30·noise`.
- Outputs multiple interpretable scores, not one opaque number.

## Evidence AGAINST / open risks
- The doc concedes "a strong heuristic bundle captures most of the value early" — the fancy estimator is **not** the moat — and warns "do not overfit the formula early."
- Scores are model/checkpoint-relative and may not be stable.

## Open questions — what to research next
- Which combining weights actually hold **across customers**?
- Does Tier 2 add measurable lift over Tier 0+1 alone?
- How to set the redundancy penalty (λ) and noise penalty (μ)?

## Source material already in this doc
- Founding Research Brief → §5 The Method, Tiers 0–4 (~369–471)
- Technical Brief → §12 Scoring Engine (~5742), §13 Combining Scores (~5906), §24 Thin Tier-2 (~6537)

---

# 08 · Differentiation

> **Key question:** Why us, specifically — what do we do that others structurally can't?
> **Status:** 🟡 Drafted.

## Current verdict
Differentiation is the **question asked**, not a feature. Competitors answer "what happened / how to label / what's in the set." K\* answers *"what data action to take next, and did it move the model?"* — model- and eval-relative, plus **routing** (actions), not just ranking.

## Evidence FOR
- Clean competitive grid with four buckets + threat levels.
- Per-competitor positioning lines: vs Scale/Surge "they label what you send; we decide what's worth labeling"; vs LangSmith "they tell you how it performed; we tell you what caused the change."
- Routing-not-ranking is explicit in the product spec.

## Evidence AGAINST / open risks
- The hardest competitor is the **in-house script** (dedup/loss/reward), not another startup.
- Agent-tracing tools are a "natural place to bolt on scoring."
- Curation tools already say "prioritize high-impact data."

## Open questions — what to research next
- Can K\* beat the in-house script across **all** hard baselines?
- Is "model-relative scoring" defensible, or just re-runnable per checkpoint by anyone?

## Source material already in this doc
- Founding Research Brief → §10 Differentiation & Moat (~972)
- Company Plan → §7 What Makes This Different (~3535)
- Technical Brief → §31 Technical Moat (~6813)

---

# 09 · Moat

> **Key question:** Once it works, what stops a well-funded incumbent from copying it?
> **Status:** 🟡 Drafted — the moat is real *only if* one open question resolves favorably.

## Current verdict
The moat is **not the algorithm** ("fragile"). It's the proprietary **outcome-feedback dataset** — *example → action → training method → eval delta*, accumulated across runs — plus eval ownership, training-loop integration, and routing/workflow lock-in.

## Evidence FOR
- Asserted consistently across all three plan layers; the six-part moat list is identical in Iteration 1 and the Technical Brief.
- *"Competitors have data about data; we have data about what makes models better."*

## Evidence AGAINST / open risks
- The doc flags this as **THE critical risk**: the scoring moat may decay quickly because value is non-universal.
- The **VPC-first vs. cross-customer-flywheel contradiction** is admitted, not solved.
- The moat only compounds **if score half-life transfers across checkpoints**; otherwise K\* is a per-training-run service — a smaller business.

## Open questions — what to research next
- Does data value transfer one checkpoint forward? (The §32 half-life test — *this is the make-or-break experiment for the moat.*)
- Can privacy-preserving cross-customer learning (content hashes, aggregated stats, opt-in signals) work without raw data leaving the VPC?

## Source material already in this doc
- Founding Research Brief → §5 Tier 4 (~455), §10 (~972)
- Iteration 1 → §9 Critical Risk, §19 Moat (~1700, ~2257)
- Technical Brief → §31 Technical Moat, §32 Score Half-Life Test (~6813, ~6839)

---

# 10 · Wedge

> **Key question:** What is the narrowest possible first thing that proves everything?
> **Status:** 🟡 Drafted — clear and consistent across the later iterations.

## Current verdict
The wedge is the paid **Data Action Audit** on a real dataset, benchmarked head-to-head against full / random / dedup / highest-loss / reward baselines. The Founding Brief's original wedge ("cut fine-tuning data 5×", CLI/API) is explicitly demoted.

## Evidence FOR
- The audit tests everything at once: technical lift, buyer urgency, budget, data access, trust, ROI, repeatability.
- *"If customers won't pay for the audit, they won't pay for SaaS."*

## Evidence AGAINST / open risks
- The "5× reduction" first-promise is now flagged as a thing **not** to lead with: *"Random-K is a fake demo — beating random only proves data is redundant."*
- The wedge must beat the **in-house heuristic bundle**, not just random.

## Open questions — what to research next
- Can the audit be delivered **repeatably and profitably** given per-customer eval + training setup cost? (See `13 · Unit Economics`.)
- Will design partners share **real data + weights**?

## Source material already in this doc
- Founding Research Brief → "The Wedge" (~29)
- Company Plan → §6 The First Product (~3501)
- Non-Technical Brief → §8 First Product: Data Action Audit (~4234)

---

# 11 · Business Model

> **Key question:** How does K\* make money, and from whose budget?
> **Status:** 🟡 Drafted — pricing exists; conversion economics unproven.

## Current verdict
**Land-and-expand** from a one-time audit into a recurring product. Audit validates demand *before* SaaS is built.
- Audit: **$5K–$25K** (design-partner free/low → early $5–15K → strong $15–25K+).
- Recurring: startup **$1K–$10K/mo**; enterprise/VPC **$50K–$250K/yr**; usage per-1K-examples-scored.

## Evidence FOR
- Pricing is tiered by customer maturity, with a clear progression.
- Budget comes from **existing lines** (labeling, ML infra, evals, cloud/training, eng productivity, model quality), not a net-new "data valuation budget."

## Evidence AGAINST / open risks
- Explicit warning: "do not pitch annual enterprise contracts until the audit repeats."
- "Do not lead with compute savings only — may be too small."
- Audit price overlaps the cost of one engineer scripting the baselines — value must clearly exceed that.

## Open questions — what to research next
- What is the **audit → recurring conversion rate**?
- Which budget line closes fastest (stated best guess: labeling + eng time + model quality)?
- Does usage-based per-1K scoring scale to meaningful ARR?

## Source material already in this doc
- Non-Technical Brief → §7 Budget Lines (~4199), §9 Pricing (~4279)
- Iteration 1 → §16 Go-To-Market / Pricing (~2141)
- Founding Research Brief → §11.2–11.3 Motion & Pricing (~1051)

---

# 12 · Distribution / Go-To-Market

> **Key question:** How do we reliably reach and convert the first 20–50 customers?
> **Status:** 🟡 Drafted — motion and assets are written; conversion unproven.

## Current verdict
**Founder-led outbound** to Series A/B agent startups + vertical fine-tuning teams, via a 5-stage motion: outbound → discovery → audit proposal → deliver → convert to recurring. Marketing organized around one question: *"What should we train on next?"*

## Evidence FOR
- Channels enumerated: warm intros, X/LinkedIn DMs, the YC/HF/Modal/Replicate/LangChain ecosystem, OSS Discords.
- Three outbound templates drafted (founder DM, technical-buyer DM, warm-intro) with real copy.
- Five content pillars + five blog ideas + landing-page copy ("Train on what matters / Same budget, better model").
- Explicit "what NOT to say" list bans jargon (data Shapley, gradient influence, 5×).

## Evidence AGAINST / open risks
- "Don't sell to frontier labs" caps the top of the funnel.
- Many disqualifiers ("we don't fine-tune / no evals / only prompt GPT-5 / can't share data").
- The "this feels like consulting" objection is anticipated — distribution must signal *product*, not services.

## Open questions — what to research next
- Will outbound convert **without a logo/case study** to anchor?
- Which ICP segment responds best — agent startups vs. vertical FT teams?
- Is a public benchmark report enough to drive inbound?

## Source material already in this doc
- Non-Technical Brief → §10 Sales Motion (~4329), §11 Qualification (~4411), §14 Outbound Templates (~4492), §15–18 Positioning / Marketing / Landing (~4532–4740)

---

# 13 · Unit Economics

> **Key question:** Does one audit (and one recurring account) make money for K\*?
> **Status:** 🔴 **K\*-side economics are missing.** Only *customer* ROI exists. This is the biggest content gap.

## Current verdict
The doc has a customer-facing **ROI calculator** but essentially **no K\*-side cost/margin model**. We can show the customer saves money; we cannot yet show K\* makes money per audit.

## Evidence FOR (customer ROI only)
- ROI calculator specified: inputs (labeling spend, expert-hour cost, training-run cost, eng inspection hours, regression-debug hours) → outputs (labeling dollars avoided, eng hours saved, runs avoided).
- Anchor: "If K\* avoids $20K of low-signal labeling and saves 40 eng hours, a $10K audit is easy to justify."

## Evidence AGAINST / open risks
- **No COGS per audit, no gross margin, no founder-time cost, no compute cost** to run Tier 1–3 against customer weights.
- Audit price ($5–25K) is never reconciled against delivery cost (GPU time for full-vs-subset training + eval runs is non-trivial and unmodeled).
- Only cost-side signal is "compute savings alone may be too small."

## Open questions — what to research next
- **What does it cost K\* to deliver one audit** (GPU hours for the comparison training runs + eval)?
- At what audit volume does founder time stop being the bottleneck?
- What gross margin does the recurring tier carry, given per-checkpoint re-scoring?

## Source material already in this doc
- Non-Technical Brief → §25 ROI Calculator (~5054), §9 Pricing (~4279)
- ⚠️ No genuine K\*-side unit economics exist anywhere — build from scratch.

---

# 14 · Retention & Expansion

> **Key question:** Why does an audit customer come back — and spend more?
> **Status:** 🟡 Hypothesis only — scripted but unvalidated, and contingent on the score-half-life question.

## Current verdict
The audit becomes a **recurring per-training-cycle workflow**, sticky via eval ownership, training-loop integration, routing lock-in, and accumulating customer-specific outcome memory. Largely a hypothesis today.

## Evidence FOR
- Sales Stage 5 ("convert to repeat workflow") has explicit expansion prompts: "Run this every training cycle? Integrate into your pipeline? Who else needs to see this? What budget?"
- Retention is structurally tied to the Tier-4 outcome-feedback loop and workflow lock-in.
- Month-3 success metric: 1–2 repeat customers.

## Evidence AGAINST / open risks
- Retention depends **entirely** on score half-life transferring across checkpoints — if it doesn't, there's no recurring need beyond one-off audits (same dependency as the Moat tab).
- VPC-first limits the cross-customer learning that would deepen expansion.
- Expansion to SaaS is explicitly gated on the audit repeating first.

## Open questions — what to research next
- Does an audit actually recur per cycle, or is it one-and-done once a team scripts its own?
- Natural expansion path — more datasets, continuous ingestion, or seats?
- Does within-customer outcome memory measurably improve recommendations run-over-run?

## Source material already in this doc
- Iteration 1 → §8 Layer 5 Outcome Feedback Loop, §9 (~1700)
- Founding Research Brief → §5 Tier 4 (~455)
- Non-Technical Brief → Sales Stage 5 (~4397)

---

# 15 · Legal / Regulatory / Risk

> **Key question:** What legal, data-rights, or security issue could block deals?
> **Status:** 🟡 Drafted on security/VPC; 🔴 empty on actual legal/IP/regulatory.

## Current verdict
There is **no hard legal/regulatory analysis** (IP, licensing, liability, compliance). "Risk" here is almost entirely **data-access/security** and the VPC-vs-flywheel tension. Settled position: ship **VPC-native / privacy-first**; only scores/metadata leave the customer environment; defer cross-customer learning.

## Evidence FOR
- Founding Brief lists "data-access/security → VPC-native; only scores leave," with kill signal "security review blocks every deal."
- Technical Brief specifies later controls: VPC deploy, no raw data leaves, customer-managed store + weights, RBAC, audit logs, encryption at rest/in transit.
- The VPC/flywheel contradiction is acknowledged and resolved the same way in three places.

## Evidence AGAINST / open risks
- "Security review blocks every deal" is a named deal-killer.
- Privacy-preserving cross-customer options are unvalidated "later explore" items, not solutions.
- **Zero coverage** of training-data IP/licensing, customer rights to share traces, model-weight handling liability, or regulatory regimes.

## Open questions — what to research next
- Can K\* legally ingest customer traces / preference pairs that may contain end-user PII or third-party copyrighted content?
- Do design-partner contracts even permit sending traces externally (the validation plan asks for "10K traces")?
- Does "only scores leave" telemetry count as derived data the customer must approve?

## Source material already in this doc
- Founding Research Brief → §13 Risks & Kill Criteria (~1175)
- Iteration 1 → §9 Critical Risk, §10 VPC vs Flywheel, §20 Risk 5 (~1720, ~1749, ~2326)
- Technical Brief → §30 Security & Deployment (~6774), §40 Risk 4 Data Access (~7219)

---

# 16 · Team–Founder Fit

> **Key question:** Why is *this* team the one to build *this*?
> **Status:** 🟠 Role spec only — no actual fit assessment exists.

## Current verdict
A clean two-founder split is defined — technical founder **"owns proof,"** non-technical founder **"owns demand"** — but the doc never assesses whether the actual founders exist or are qualified. It's a role spec, not a fit analysis.

## Evidence FOR
- Technical-founder responsibilities are concrete: eval/benchmark harness, hard baselines, T0/T1 + thin T2, confidence intervals, checkpoint-transfer test, audit reports — goal: "one undeniable chart."
- Non-technical founder owns demand: design partners, buyer calls, budget holder, sell the audit, data access, ROI translation, pricing, case studies — with strict pitch discipline (say "better model, same budget," not "data valuation / 5× / Data Shapley").

## Evidence AGAINST / open risks
- **Zero assessment** of founder backgrounds, prior experience, or research capability.
- The plan demands deep ML-research chops (gradient similarity, influence, LoRA SFT/DPO runners) — a high bar with no evidence the team clears it.
- Both roles are full-time loads inside a 30-day sprint; no bandwidth/third-hire discussion.

## Open questions — what to research next
- Who are the actual founders, and do they have post-training/ML credibility customers will trust?
- Does the team have the GPU/infra + ML depth to implement Tier 2 in ~1 week (Week 3 plan)?
- Who owns enterprise security/sales once VPC deals appear?

## Source material already in this doc
- Company Plan → §13 Founder Responsibilities (~3763)
- Non-Technical Brief → §2 What the Non-Technical Founder Owns (~3956)
- Technical Brief → §42 What Technical People Build First (~7274)

---

# 17 · Risks & Kill Criteria

> **Key question:** What would prove this is *not* a company — and have we written it down honestly?
> **Status:** 🟢 Strong — unusually concrete and consistent across all iterations.

## Current verdict
Risks converge on **one dominant existential risk — cheap baselines capture most of the lift** — plus eval noise, score half-life, customer trust, the VPC/flywheel contradiction, incumbent bundling, and "becomes consulting." Kill criteria are quantified and honest.

## Evidence FOR
- Founding risk/kill table: "if top-K ≈ random-K on 3 domains, the thesis is dead"; "if scores don't transfer one checkpoint forward, no value."
- Iteration 1 kill criteria: stop if K\* doesn't beat dedup-only OR highest-loss; result within eval noise; no one-checkpoint transfer; customers won't pay; or "only useful as a one-time consulting project."
- Technical Brief names "Cheap Baselines Win" as the biggest risk and adds operational mitigations (T0/T1 pre-filter for gradient cost; "attribute clusters, not absolute truth").

## Evidence AGAINST / open risks
- Iteration 2 raises the bar: beating random-K "proves the category, not the company." Many fail criteria are plausible to trip.
- "Market too small" is answered only with "validate with paid audits," not a number.
- Multiple independent failure modes must **all** be avoided — compounding probability of a kill.

## Open questions — what to research next
- What **margin** over the best cheap baseline counts as "by a real margin"? (Never quantified.)
- How many domains must hold — Founding says 3; later sections say one?
- Is "within eval noise" defined by a specific CI-overlap threshold?

## Source material already in this doc
- Founding Research Brief → §13 (~1175)
- Iteration 1 → §20–21 Risks & Kill Criteria (~2282)
- Iteration 2 → §5.7–5.8, §6.6 Kill-shots (~3081)
- Technical Brief → §40 Technical Risks (~7191)

---

# 18 · Investor Narrative

> **Key question:** Can we tell a fundable story — and survive the hard questions?
> **Status:** 🟢 Strong — full deck, script, and objection handling already drafted.

## Current verdict
A complete **12-slide deck**, a tight verbal **script**, and **six pre-written objection answers** exist. The narrative is deliberately wedge-first (the Audit, $5–25K), with the moat framed as the loop, not an algorithm.

## Evidence FOR
- Deck arc: Problem → Why Now (pretraining→post-training) → Product → First Wedge (Audit) → Market → Competition → Model → Proof Needed → 30-Day Plan → Vision.
- Script's key insight: "the valuable asset is not a static data score — it's the loop: example, action, training run, eval delta."
- Objection handling pre-empts the four hardest VC questions: "isn't this consulting," "why won't LangSmith/W&B build it," "why won't teams script it," and the moat.

## Evidence AGAINST / open risks
- The "is the market big enough?" answer is qualitative — Slide 7 stays vague while §4 has TAM/SAM/SOM (reconcile with `02 · Market`).
- The narrative openly concedes the weekend-script competitor is "our hardest competitor" — honest, but a flag for skeptics.
- Proof slide lists four still-unproven conditions — the deck is pre-traction.

## Open questions — what to research next
- What traction/benchmark numbers go on the Proof slide before fundraising — is the kill-shot a *gate* to pitching?
- Does a $5–25K audit support the venture (not services) trajectory the deck claims?
- Is there a defensible answer to "labs build internally" beyond "sell to Series A/B"?

## Source material already in this doc
- Non-Technical Brief → §19 Pitch Deck Outline (~4749), §20 Investor Pitch Script (~4869), §21 Objection Handling (~4887)

---

# 19 · Roadmap & Milestones

> **Key question:** What happens in the next 30 / 90 days and 18 months, and is it sequenced right?
> **Status:** 🟡 Drafted — near-term is unanimous; the 18-month vision is partly disavowed by later iterations.

## Current verdict
Two horizons co-exist: a **30-day "prove or kill" sprint** (agreed across all iterations) and an **18-month M0–M3 arc** (from Founding only). The near-term shape is solid; the long-term vision predates the "audit-first" reframe.

## Evidence FOR
- Consistent 30-day cadence: Week 1 design partner · Week 2 eval + baseline harness · Week 3 thin K\* method · Week 4 customer report + go/pivot/stop.
- Founding milestones: M0 (0–3mo) killer 3-way benchmark + 2–3 partners; M1 (3–6mo) API+VPC, first paid audits; M2 (6–12mo) Tier-4 meta-scorer, 5–10 paying teams; M3 (12–18mo) routing default, capability data marketplace, robotics.

## Evidence AGAINST / open risks
- Iteration 2 / Company Plan §15 explicitly say **do not yet build** dashboard, marketplace, Tier-4, full VPC, robotics — directly tensioned against Founding's M2/M3.
- The 30-day plan compresses a trusted eval + six baselines + a Tier-2 method into ~3 weeks — aggressive.

## Open questions — what to research next
- Is M0's "3 domains" still the bar, or has it narrowed to one (code)?
- When does VPC actually get built — M1 (Founding) or "later, don't overbuild" (Tech §40)?
- What triggers the transition from audit-services to productized CLI/API revenue?

## Source material already in this doc
- Founding Research Brief → §14 Roadmap, §12 MVP/90-Day (~1188, ~1097)
- Iteration 1 → §15 90-Day Roadmap (~2033)
- Company Plan → §12 30-Day Plan, §15 What Not To Build Yet (~3680, ~3846)
- Technical Brief → §36 First 30-Day, §37 90-Day Roadmap (~7025)

---

# 20 · Validation Plan — The Kill-Shot

> **Key question:** What single experiment decides whether to build, pivot, or stop?
> **Status:** 🟢 Strongest tab — most-developed and most-iterated element of the whole doc.

## Current verdict
A **twin kill-shot** inside a 30-day window: (1) a **technical benchmark** proving K\* beats hard baselines on a real dataset, and (2) a **"wallet kill-shot"** of 10–15 exact-ICP buyer calls. Iteration 2 explicitly *upgraded* Iteration 1's weaker experiment.

## Evidence FOR
- Technical arm: code (or math) domain, open 7–8B model, **6–7 baseline arms** (full / random / dedup / highest-loss / reward-margin / verifier / Tier-1). Pass = beat them, survive confidence intervals, rival full-data at lower cost, **and transfer one checkpoint forward.**
- Iteration 2 sharpened it: prefer **real design-partner data** over public sets, and added two commercial pass conditions — "would change their next training run" and "would pay to run it again."
- Wallet kill-shot: 10–15 exact-ICP calls, 15 discovery questions; pass = ≥3 of 10 say real pain + have data/eval + would pay if it beats baselines + could become recurring.

## Evidence AGAINST / open risks
- Iteration 2 labels Iteration 1's design (K\* vs random only, public toy dataset, one seed) the "wrong experiment" — *the earlier validation plan was inadequate.*
- Heavy dependence on a design partner supplying real data + weights inside 30 days (collides with `15 · Legal/Risk`).
- "Most of the two weeks should go to making the eval trustworthy" — eval instability could eat the timebox before K\* is even tested.

## Open questions — what to research next
- What **quantitative margin** defines "beats by a real margin"? (No number anywhere — decide this *before* running.)
- Real partner data vs. public fallback — which is the actual Day-1 plan, and is a partner secured?
- How is "signal transfers one checkpoint forward" operationalized, and what counts as a pass?

## Source material already in this doc
- Iteration 1 → §11–13 First Experiment / Baselines / Pass-Fail (~1790)
- Iteration 2 → §5 Brutal Kill-Shot, §6 Wallet Kill-Shot (~3002)
- Company Plan → §9–11 Technical Test / Pass-Fail / Commercial Test (~3594)
- Technical Brief → §16 The Killer Benchmark (~6075)

---

# Archive — Source Material

*Everything below was the original working material. It is **frozen** — don't edit it; it's the record of how the thinking evolved and the source the tabs above point into. In the original file `Founding Research.md`, these are:*

| Archived tab | What it is | Lives at (orig. line) |
| --- | --- | --- |
| **Founding Research Brief** | First aspirational thesis — broadest claims (5× reduction, four dashboards, M0–M3, marketplace, robotics). Much is later demoted. | ~1 |
| **Iteration 1 — Structured Company Plan** | First council pass; introduces the layered product + the critical-risk framing. | ~1362 |
| **Iteration 2 — Council Review** | Five-persona review; sharpens the kill-shot and the "two-companies-bolted-together" critique. | ~2447 |
| **Non-Technical Brief** | The full GTM/market/sales/pricing/deck brief — source for tabs 02, 04, 11, 12, 18. | ~3942 |
| **Technical Brief** | The full architecture/method/feasibility brief — source for tabs 06, 07, 09. | ~5221 |
| **Appendix A — Sources** | Papers, repos, market references. | ~1293 |

**Why keep it:** the deep-research tabs are deliberately *thin and decisive* (verdict + evidence + open questions). When you need the full reasoning, the data model, the repo structure, the exact pricing tiers, or the full deck copy, that detail lives here. Nothing was deleted in the reorganization.
