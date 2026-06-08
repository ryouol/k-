# Iteration 1

# **K\* — Eval-First Data Selection for Post-Training**

## **Structured Company Plan**

---

## **1\. Executive Summary**

**K**\* helps AI teams train better models by identifying which post-training data actually improves model performance.

The original thesis was:

“Score data and cut fine-tuning datasets 5×.”

The stronger thesis is:

“Own the eval loop, prove what improves the model, and use that proof to route future data.”

The company should not start as a generic “data valuation” platform. That framing sells the mechanism, not the customer outcome.

The customer does not care that their dataset is too large. They care that:

* Their model is not improving fast enough.  
* They do not know which examples helped.  
* They do not know which examples hurt.  
* They waste money labeling and training on redundant data.  
* They cannot explain regressions after fine-tuning.

**The product should be positioned around measurable model improvement, not data reduction.**

---

## **2\. Core Positioning**

### **One-Line Pitch**

*K helps AI teams prove which training examples actually improve their models.*\*

### **Better Customer-Facing Pitch**

**Same training budget. Better model. Proven on your evals.**

### **What We Should Not Lead With**

Avoid leading with:

* “Cut your dataset 5×.”  
* “Data valuation for AI.”  
* “Score every example.”  
* “Find the top-K training examples.”

Those are mechanisms.

### **What We Should Lead With**

Lead with:

* “Improve your model without wasting training budget.”  
* “Know which data helped, which hurt, and what to train on next.”  
* “Turn eval results into data decisions.”  
* “Prevent post-training regressions by tracing them back to data.”

---

## **3\. The Key Strategic Reframe**

The original plan treated the **scorer** as the company.

The revised plan treats the **eval harness** as the primitive.

### **Old View**

Dataset → Scorer → Top-K examples → Better fine-tune

### **New View**

Eval Harness → Data Scoring → Routing → Training → Eval Delta → Feedback Loop

The key insight:

Whoever owns “what good looks like” owns the data decisions that follow.

If the company owns the trusted eval loop, then selection, routing, regression attribution, and data recommendations become natural downstream products.

---

## **4\. Company Thesis**

Post-training is becoming the main way most AI companies improve models.

This includes:

* Supervised fine-tuning  
* DPO  
* RLHF  
* RLVR  
* Agent trace training  
* Tool-use trajectory training  
* Human correction loops

These datasets are usually much smaller than pretraining corpora.

Instead of trillions of tokens, teams are working with:

* 10K examples  
* 100K examples  
* 1M examples  
* Weekly agent traces  
* Preference pairs  
* Failed rollouts  
* Human corrections

At this scale, individual examples matter.

The bottleneck is no longer only:

“How do we get more data?”

The bottleneck is:

“Which data should we actually train on?”

---

## **5\. The Problem**

AI teams currently make post-training data decisions with weak heuristics.

Common approaches include:

* Use all the data.  
* Deduplicate obvious repeats.  
* Filter by reward-model score.  
* Sort by highest loss.  
* Manually inspect failures.  
* Randomly sample traces.  
* Trust vibes from the ML team.

This causes three major problems.

### **Problem 1: Wasted Training and Labeling Budget**

Teams pay for examples that are redundant, low-signal, or actively harmful.

### **Problem 2: Model Regressions**

A fine-tune may improve one capability but damage another.

The team often cannot answer:

“Which examples caused the regression?”

### **Problem 3: No Trusted Feedback Loop**

Teams do not have a systematic way to connect:

Training data → Model behavior change → Future data decisions

Without that loop, every training run is partly guesswork.

---

## **6\. Ideal Customer Profile**

Do not start by selling to frontier labs.

Frontier labs will build this internally.

The best initial customers are teams that have enough post-training data to feel the pain, but not enough infrastructure to solve it themselves.

### **Primary ICP**

**Series A/B agent startups**

Especially:

* Coding agents  
* Browser agents  
* Support agents  
* Sales agents  
* Research agents  
* Workflow automation agents

These teams generate many traces and failures, but usually lack strong data infrastructure.

### **Secondary ICP**

**Vertical AI companies doing fine-tuning**

Examples:

* Legal AI  
* Healthcare admin AI  
* Finance AI  
* Customer support AI  
* Internal enterprise copilots

These teams often pay for preference data or expert demonstrations and care about reducing wasted labeling cost.

### **Buyer**

Likely buyers include:

* Founder / CTO  
* Head of AI  
* Post-training lead  
* ML infrastructure lead  
* Data lead  
* Applied AI lead

### **ICP Sentence**

**Teams running SFT, DPO, RL, or agent training that generate more data than they can inspect, label, or learn from — but are not large enough to have a world-class internal data-value team.**

---

## **7\. What the Product Actually Is**

K\* should become the **data decision layer for post-training**.

It answers:

1. What should we train on?  
2. What should we label?  
3. What should we delete?  
4. What should become an eval?  
5. What caused the regression?  
6. What data should we generate more of?  
7. Which examples actually improved the model?

---

## **8\. Product Architecture**

### **Layer 1: Eval Harness**

The eval harness is the foundation.

It defines:

* What the model should be good at  
* Whether the model improved  
* Whether the model regressed  
* Whether a data selection strategy actually worked

Without a trusted eval, the scorer is meaningless.

The first product should help teams:

* Build stable evals  
* Compare checkpoints  
* Measure capability-level changes  
* Detect regressions  
* Run confidence intervals  
* Connect eval deltas back to data decisions

### **Layer 2: Data Scoring**

Once the eval target is clear, K\* scores examples based on expected contribution to the target capability.

Each example receives:

* Value score  
* Noise score  
* Redundancy score  
* Difficulty score  
* Capability tag  
* Regression-risk flag  
* Recommended action  
* Human-readable reason

The score should never be a black box.

Each score should explain why it exists.

Example:

High value because:

\- Model was confidently wrong

\- Low redundancy cluster

\- Verifier failed

\- Similar to target eval failures

### **Layer 3: Routing**

Ranking is not enough.

The product should route data into actions.

Possible actions:

* Train  
* Label  
* Add to eval  
* Generate more like this  
* Send to expert review  
* Send to safety review  
* Downweight  
* Delete

The goal is to make the product feel like an AI data lead.

Example weekly recommendation:

This week:

\- Label these 423 traces.

\- Add these 51 failures to evals.

\- Delete these 18,000 duplicates.

\- Generate variants of these 7 failure clusters.

\- Do not train on Cluster 19 because it appears corrupted.

### **Layer 4: Regression Attribution**

After a training run, K\* should answer:

* What improved?  
* What regressed?  
* Which examples likely caused the regression?  
* Which clusters should be removed or reviewed?  
* Which data should be reweighted?

This is a killer feature, but it should not be the first product.

It should come after the eval and scoring workflow is trusted.

### **Layer 5: Outcome Feedback Loop**

The long-term moat is the feedback loop.

K\* should log:

Example → Action → Training Run → Eval Delta

Over time, this creates a proprietary dataset of:

What kinds of examples improve what kinds of capabilities

This is the real company.

Not the scorer.

Not the dashboard.

The outcome-feedback loop.

---

## **9\. The Critical Risk**

The biggest risk is that the scoring moat may decay quickly.

A data point’s value is not universal.

It depends on:

* The base model  
* The checkpoint  
* The eval target  
* The training method  
* The rest of the dataset  
* The model’s current weaknesses

This means an example that is valuable today may become useless after the next checkpoint.

The company must answer:

Does data value transfer across checkpoints, or does it decay too quickly?

If the signal transfers, K\* can build a compounding moat.

If the signal does not transfer, K\* is still useful, but it becomes more like a per-training-run service.

That is a smaller business.

---

## **10\. The VPC vs. Flywheel Contradiction**

The original plan had a contradiction.

It wanted both:

1. VPC-native deployment, where data stays inside the customer’s environment.  
2. A cross-customer data flywheel, where K\* learns from many customers.

Those two things conflict.

If raw data never leaves the customer environment, the cross-customer flywheel is limited.

### **Recommended Strategy**

Start as a **VPC-native, privacy-first product**.

Earn trust first.

Do not depend on a global data ledger early.

The first moat should be:

* Deep integration into the customer’s post-training loop  
* Trusted eval ownership  
* Workflow lock-in  
* Within-customer outcome feedback

Later, explore privacy-preserving cross-customer learning.

Possible privacy-preserving options:

* Content hashes  
* Lineage receipts  
* Aggregated metadata  
* Capability-level statistics  
* Opt-in anonymized signals  
* No raw examples leaving the customer VPC

---

## **11\. The First Experiment**

Before building the product, run one decisive experiment.

This experiment determines whether the company should exist in its current form.

### **Timebox**

**2 weeks**

### **Goal**

Prove that K\* can select data better than cheap baselines.

### **Domain**

Choose one verifiable domain.

Recommended:

**Code**

Why code?

* Unit tests provide clean ground truth.  
* Agent companies care about code.  
* Failures are easy to verify.  
* Eval quality is easier to defend.

Alternative:

**Math**

Why math?

* Answer checkers are simple.  
* Reasoning is a clear capability.  
* Many public datasets exist.

### **Model**

Use one open model.

Possible choices:

* Qwen 7B-class model  
* Llama 8B-class model  
* Mistral-class model

### **Dataset**

Use a public post-training dataset in code or math.

The dataset should support clean evals and repeatable training runs.

### **Eval Harness Requirements**

The eval must be:

* Stable across at least 3 seeds  
* Reported with confidence intervals  
* Connected to a real capability  
* Resistant to noise  
* Reusable across checkpoints

Most of the two-week experiment should be spent making the eval trustworthy.

---

## **12\. Required Baselines**

The demo must beat hard baselines.

Do not only compare against random-K.

That is too easy.

The benchmark should compare:

1. Full dataset  
2. Random-K subset  
3. Dedup-only subset  
4. Highest-loss subset  
5. Tier-1-only subset  
6. K\* selected top-K subset

### **Why These Baselines Matter**

Random-K proves very little.

If K\* beats random-K, that only proves data is redundant.

To prove the company matters, K\* must beat:

* Dedup-only  
* Highest-loss  
* Simple model-aware heuristics  
* Tier-1 scoring

If cheap baselines get 90% of the lift, the differentiated scoring thesis is weak.

---

## **13\. Pass / Fail Criteria**

### **Pass Criteria**

Continue building if:

* K\* top-K beats random-K.  
* K\* top-K beats dedup-only.  
* K\* top-K beats highest-loss.  
* K\* top-K beats Tier-1-only scoring.  
* The improvement survives confidence intervals.  
* The selected subset matches or beats full-data training at lower cost.  
* The signal transfers at least one checkpoint forward.

### **Fail Criteria**

Pause or pivot if:

* Dedup-only captures most of the lift.  
* Highest-loss performs about the same as K\*.  
* The result is inside eval noise.  
* The score does not transfer one checkpoint forward.  
* The eval harness is too unstable.  
* Customers do not trust or act on the recommendations.

If the experiment fails, the company may still work as an eval-infrastructure company.

But it should not be pitched as a differentiated data-scoring company.

---

## **14\. MVP Plan**

### **Phase 0: Two-Week Kill-Shot**

Objective:

Prove the core technical claim.

Build:

* One eval harness  
* Tier 0 structural filters  
* Tier 1 model-aware signals  
* Benchmark runner  
* Baseline comparison report

Output:

* One chart showing selected data vs. hard baselines  
* One written technical report  
* Clear decision to continue, pivot, or stop

---

### **Phase 1: Repeatable Audit Workflow**

Objective:

Turn the experiment into a repeatable customer-facing workflow.

Build:

* Dataset ingestion  
* Dataset health report  
* Top-K subset export  
* Eval benchmark report  
* Cost-savings estimate  
* Regression-risk summary

Output:

A customer can send a dataset and receive a clear answer:

“Here is what to train on, what to avoid, and what performance difference we measured.”

---

### **Phase 2: CLI**

Objective:

Make the workflow usable by technical teams.

Core commands:

kstar score \--dataset data.jsonl \--evals ./evals \--model model\_name

kstar export \--top-k 20000 \--out selected.jsonl

kstar benchmark \--compare full,random,dedup,loss,kstar

The CLI should be the first real product surface.

It should not require a full dashboard.

---

### **Phase 3: API**

Objective:

Integrate into training pipelines.

Core endpoints:

POST /score

POST /route

POST /attribute

GET /dataset/:id/health

The API should output JSONL manifests that existing trainers already understand.

---

### **Phase 4: Dashboard**

Objective:

Make the system understandable to teams.

Dashboard sections:

1. Dataset Health  
2. Capability Map  
3. Value-Ranked Queue  
4. Routing Recommendations  
5. Eval Delta Tracking  
6. Regression Attribution  
7. Data ROI

The dashboard should come after the CLI/API workflow is useful.

Do not build the dashboard first.

---

## **15\. 90-Day Roadmap**

### **Days 1–14: Kill-Shot Experiment**

Deliverables:

* One trusted eval harness  
* Full vs. random vs. dedup vs. loss vs. Tier-1 vs. K\* benchmark  
* Three-seed evaluation  
* Confidence intervals  
* One-checkpoint-forward transfer test

Decision:

* Continue  
* Pivot to eval tooling  
* Stop

---

### **Days 15–30: Audit Workflow**

Deliverables:

* Repeatable benchmark script  
* Dataset health report  
* Top-K export  
* Baseline comparison report  
* Customer-facing PDF/report format

Goal:

Be able to run the same workflow on a design partner’s data.

---

### **Days 30–60: Design Partner Audits**

Target:

2–3 design partners.

Best targets:

* Agent startups  
* Code-agent teams  
* Vertical AI fine-tuning teams  
* Teams with DPO/preference data

Deliverables:

* Audit their dataset  
* Benchmark selected data  
* Identify noisy/redundant clusters  
* Recommend what to train on next  
* Ask whether they would pay for the workflow again

---

### **Days 60–90: Productize the Workflow**

Deliverables:

* CLI  
* Basic API  
* Training manifest export  
* Routing recommendations  
* Eval delta logging  
* Early VPC architecture plan

Goal:

By Day 90, the goal is not a full SaaS platform.

The goal is:

* One strong benchmark  
* Two to three design partners  
* One repeatable audit workflow  
* Evidence customers trust and act on the recommendations

---

## **16\. Go-To-Market**

### **Initial Offer**

Do not sell “software” first.

Sell a proof-driven audit.

Offer:

“Send us your post-training dataset. We will identify which examples matter, benchmark against hard baselines, and show whether you can improve the model with less wasted training.”

### **Audit Deliverables**

Each audit should include:

* Dataset health report  
* Duplicate/noise analysis  
* Capability map  
* Recommended top-K subset  
* Eval benchmark  
* Cost-savings estimate  
* Regression-risk findings  
* Recommended next training run

### **Pricing**

Early design partners:

* Free or low-cost

Paid audit:

* $5K–$25K per dataset

Startup product:

* $1K–$10K per month

Enterprise / VPC:

* $50K–$250K per year

Usage pricing:

* Per 1K examples or traces scored

---

## **17\. Sales Discovery Questions**

Do not ask customers:

“Do you want data valuation?”

Ask:

1. How do you decide what data to train on?  
2. How do you know whether a fine-tune worked?  
3. How often do you regress after training?  
4. What happens to failed agent traces?  
5. How much do you spend on labeling?  
6. What percentage of your dataset do you think is redundant?  
7. How do you choose what becomes an eval?  
8. Would you pay to know which examples to label, train on, delete, or turn into evals?  
9. What would make you trust a data recommendation?  
10. Who owns post-training data decisions on your team?

---

## **18\. Competitive Landscape**

### **Labeling Companies**

Examples:

* Scale  
* Surge  
* Mercor  
* Turing  
* Labelbox

They answer:

“How do we label more data?”

K\* answers:

“Which data is worth labeling?”

---

### **Agent Tracing and Eval Tools**

Examples:

* LangSmith  
* W\&B Weave  
* Braintrust  
* Langfuse  
* AgentOps

They answer:

“What happened?”

K\* answers:

“Which data caused the performance change, and what should we train on next?”

---

### **Data Curation Tools**

Examples:

* Cleanlab  
* Snorkel  
* Voxel51  
* Lightly

They answer:

“What is in the dataset?”

K\* answers:

“Which examples are valuable relative to this model and this eval?”

---

### **Internal Build**

Frontier labs will build this internally.

Do not sell to them first.

Sell to teams that need the capability but cannot justify building a full internal data-value team.

---

## **19\. Moat**

The moat should not be:

“We have a better scoring algorithm.”

That is fragile.

The moat should be:

1. Trusted eval ownership  
2. Integration into the training loop  
3. Outcome-feedback data  
4. Routing workflow lock-in  
5. Regression attribution history  
6. Customer-specific data-decision memory

The long-term dataset is:

Example → Action → Training Method → Eval Delta

That is the real proprietary asset.

---

## **20\. Main Risks**

### **Risk 1: Cheap Heuristics Are Enough**

Dedup, loss, or reward-model scoring may capture most of the value.

Response:

Test this immediately.

Do not build a company on a fake lift.

---

### **Risk 2: Eval Noise**

If evals are unstable, data scoring cannot be trusted.

Response:

Make eval stability the first product problem.

---

### **Risk 3: Score Half-Life**

Example value may decay quickly across checkpoints.

Response:

Measure one-checkpoint-forward transfer in the first experiment.

---

### **Risk 4: Customer Trust**

Customers may not trust black-box scores.

Response:

Every score needs an explanation.

---

### **Risk 5: VPC Blocks the Flywheel**

If data stays inside customer environments, cross-customer learning is hard.

Response:

Start with a customer-specific loop. Explore privacy-preserving aggregation later.

---

### **Risk 6: Incumbents Bundle the Feature**

LangSmith, W\&B, Scale, or training frameworks could add simple scoring.

Response:

Own the eval-to-routing loop, not just scoring.

---

### **Risk 7: Market Too Small**

The number of teams with budget for this may be limited.

Response:

Validate with paid audits before building a full platform.

---

## **21\. Company Kill Criteria**

Do not keep building if:

* K\* does not beat dedup-only.  
* K\* does not beat highest-loss.  
* The result is within eval noise.  
* The score does not transfer one checkpoint forward.  
* Customers do not trust the recommendations.  
* Customers will not pay for the audit.  
* Customers say evals are valuable but scoring is not.  
* The product is only useful as a one-time consulting project.

If this happens, pivot toward eval infrastructure or audit-led services.

---

## **22\. Naming**

### **Recommended Name: K\***

Why it works:

* Short  
* Technical  
* Memorable  
* Connected to top-K selection  
* Connected to K-nearest neighbors  
* Feels like a fundamental ML primitive  
* Flexible enough to become a large company name

Possible taglines:

* Find the K that moves the model.  
* Train on what matters.  
* Find the data that moves the model.  
* The post-training data layer.

### **Other Options**

**Nyq**

Inspired by Nyquist.

Meaning:

Sample only what is needed to recover the signal.

Tagline:

Sample what matters.

**Basis**

Meaning:

The smallest set needed to span the space.

Tagline:

Find the basis of intelligence.

**TopK**

Very clear, but may feel more like a feature than a company.

---

## **23\. Final Strategic Decision**

The company should not be built yet as a full SaaS platform.

The correct first step is a brutal technical proof.

The order should be:

1. Build one trusted eval.  
2. Prove selected data beats hard baselines.  
3. Test whether the signal transfers one checkpoint forward.  
4. Turn the proof into an audit.  
5. Use audits to find design partners.  
6. Productize only the workflow customers trust and repeat.

The company only works if K\* can answer this question better than cheap baselines:

Which data actually made the model better?

If the answer is strong, K\* becomes the post-training data decision layer.

If the answer is weak, the company should pivot before wasting months building infrastructure around a primitive that does not matter enough.

