# Iteration 2

# **K\* Council Review — Eval-First Data Selection for Post-Training**

## **0\. Executive Verdict**

K\* v3 is much better than the original plan, but the company is still not de-risked.

The new plan correctly moves away from “cut your dataset 5×” and toward “same training budget, better model, proven on your evals.” That is the right direction. The plan now understands that the eval loop is upstream of data selection: without a trusted eval, no data score matters.

However, the council’s conclusion is still not “build the SaaS.” The honest answer is:

*K is not yet a venture-scale company. It is a promising technical thesis that needs two kill-shots: one technical and one commercial.*\*

The biggest remaining risk is not naming, architecture, dashboard design, or whether the method should use LESS/TRAK/Kronfluence. The biggest risk is much simpler:

**Does any buyer with real budget believe this pain is expensive enough to pay for repeatedly?**

Right now, the plan proves that data selection is interesting. It does not yet prove that data selection is a must-buy.

The next move should not be plan v4. The next move should be:

**One real design partner \+ one honest method kill-shot \+ ten buyer calls.**

If those come back positive, K\* can become a venture-scale post-training data decision layer.

If they come back weak, this is more likely a consulting/audit/OSS product than a fundable SaaS company.

---

# **1\. Council Verdict**

## **1.1 Where the Council Agrees**

### **1\. The pitch is finally pointing at the right customer pain.**

The strongest part of the new plan is the positioning shift.

Old pitch:

Cut your fine-tuning data 5×.

Better pitch:

Same training budget. Better model. Proven on your evals.

This is directionally correct because buyers do not wake up thinking, “My dataset is too large.” They think:

* My model is not improving.  
* My agent keeps failing.  
* My evals are noisy.  
* My fine-tune caused a regression.  
* I do not know what data to label next.  
* I do not know whether my last training run actually worked.

The new positioning sells the outcome, not the mechanism. That is a real improvement.

### **2\. The eval-first insight is correct, but dangerous.**

The plan correctly says that the eval harness is the primitive. Data scoring without evals is meaningless.

But this also creates a major problem: evals are not obviously ownable.

The customer’s eval is their product judgment. It reflects their users, edge cases, taste, failure modes, and roadmap. That is the one artifact they may least want to outsource.

So the new wedge is both stronger and scarier:

* Stronger because evals are necessary.  
* Scarier because evals are customer-owned, politically sensitive, and already crowded.

K\* should not claim “we own the eval.” It should claim:

We connect your evals to data decisions.

That is more believable.

### **3\. The product still risks being two companies bolted together.**

The current plan contains two different companies:

1. Eval infrastructure company  
2. Data selection/routing company

The plan assumes evals are the wedge and scoring is the product. But the buyer may see this as two separate projects:

* First, help us build trusted evals.  
* Then, help us decide what data to train on.

That might be powerful, but it also lengthens the sale. The buyer has to trust you before the scoring product can even run.

The danger: K\* becomes a services-heavy eval consultant before it becomes software.

### **4\. The method is research-backed, but not yet company-backed.**

The research direction is legitimate. LESS, DPO data selection, TRAK, EK-FAC, RHO-1, and preference-data selection papers all support the broad idea that not all training data is equally useful.

But the market question is not:

Can data selection work in a paper?

The market question is:

Can K\* beat cheap baselines on a messy customer dataset by enough money that someone pays repeatedly?

That is still unproven.

### **5\. The wallet is still the biggest missing section.**

The plan has ICPs and pricing, but it does not yet prove a budget line.

Likely buyers include:

* CTO  
* Head of AI  
* Post-training lead  
* ML infra lead  
* Applied AI lead

But the plan still needs to answer:

* What budget does this come from?  
* Labeling budget?  
* ML infra budget?  
* Evals budget?  
* Cloud/training budget?  
* Engineering productivity budget?  
* Who feels the pain weekly?  
* Who signs the check?  
* What existing spend does K\* replace?  
* What happens if they do nothing?

Until this is answered, K\* is not de-risked.

---

# **2\. Council Member Reviews**

## **2.1 First Principles Thinker**

### **Core critique**

The plan still treats “better data selection” as the primitive. It is not.

The real primitive is:

A reliable causal loop between data actions and model behavior changes.

The company only matters if it can prove:

* This data improved the model.  
* This data hurt the model.  
* This data should be labeled next.  
* This data should become an eval.  
* This data should be deleted.  
* This recommendation caused a measurable improvement.

That means the real product is not a scorer.

The real product is:

A post-training experimental system.

K\* should be framed less like “data valuation” and more like “experiment tracking for model behavior improvement.”

### **What the plan gets right**

The plan correctly says value is model-relative and eval-relative. There is no universal value of a datapoint. That is the deepest technical insight in the whole brief.

### **What the plan still gets wrong**

It still talks too much like the hard part is ranking examples.

The hard part is counterfactual proof.

A buyer will ask:

How do I know your selected examples caused the lift?

Because training is noisy, seeds matter, hyperparameters matter, evals are unstable, and small deltas can disappear.

If K\* cannot answer that, it is not a trusted infrastructure product.

### **First Principles recommendation**

Make the first product an “honest training experiment harness,” not a data scorer.

The first product should compare:

* Full dataset  
* Random subset  
* Dedup subset  
* Highest-loss subset  
* Reward-margin subset  
* T1 heuristic bundle  
* K\* with thin T2 gradient signal

The output should be:

Here is the measured lift, confidence interval, cost, and failure attribution.

The data score is only useful after the experiment proves it.

---

## **2.2 The Contrarian**

### **Core critique**

This might not be a SaaS company.

It might be:

* A research repo  
* An audit service  
* A consulting wedge  
* A feature inside LangSmith/Braintrust/W\&B  
* A checkbox inside Axolotl/TRL/Unsloth  
* A service offered by Scale/Surge/Mercor upstream of labeling

The plan assumes that if the method works, the company works. That is false.

A method can work and still not become a venture-scale company.

### **Why**

At the target scale of 10K–1M examples, many teams can run cheap heuristics themselves:

* Dedup  
* Embedding clustering  
* Highest-loss  
* Reward-model score  
* Verifier pass/fail  
* Human failure labels  
* Hardest examples  
* Most recent failures

If those baselines capture most of the gains, K\* becomes a nice-to-have.

### **What would change the Contrarian’s mind**

K\* must prove that the differentiated method beats cheap baselines by enough to matter.

Not “beats random.”

Random is too easy.

The real bar:

K\* must beat the best cheap internal script a strong ML engineer would write in a weekend.

### **Contrarian recommendation**

Do not build SaaS yet.

Start as:

A paid post-training data audit.

Sell the audit first. If customers repeatedly pay, then productize.

---

## **2.3 The Operator**

### **Core critique**

The current roadmap is too broad.

It includes:

* Eval harness  
* Data ingestion  
* Dataset health  
* Scoring  
* Routing  
* Regression attribution  
* CLI  
* API  
* Dashboard  
* VPC  
* Gradient datastore  
* Influence service  
* Meta-scorer  
* Outcome feedback loop

That is too much.

The first 30 days should produce only one artifact:

A brutal benchmark report on one real customer dataset.

Not a dashboard. Not a CLI. Not a VPC architecture. Not a general platform.

### **Operator recommendation**

Compress the MVP into a service workflow:

1. Customer gives 10K–100K traces or preference pairs.  
2. Customer gives their current eval or agrees to one narrow eval.  
3. K\* runs hard baselines.  
4. K\* runs thin T2 selection.  
5. K\* returns a report:  
   * What to train on  
   * What to label  
   * What to delete  
   * What to turn into evals  
   * Whether K\* beat baselines  
   * Whether the result is statistically real  
   * What dollar value was created

The only software needed at first is internal.

### **What to delete from the immediate roadmap**

Deprioritize:

* Dashboard  
* API  
* VPC  
* Tier 3 influence  
* Full outcome-feedback meta-scorer  
* Cross-customer data flywheel  
* Capability-level marketplace  
* Robotics expansion

Those are future-company things. They are distractions before the kill-shots.

---

## **2.4 The Market Skeptic**

### **Core critique**

The plan still lacks proof that the pain is expensive.

“Wasted data” sounds important, but the buyer may not care if the savings are small.

For many Series A/B AI startups, the cost of one ML engineer’s time may exceed the fine-tuning compute saved by data reduction. If K\* saves $2K of GPU cost but requires weeks of integration and trust-building, nobody buys.

The real ROI may not be compute reduction.

The real ROI may be:

* Faster training iteration  
* Fewer regressions  
* Less expert-labeling waste  
* Better eval coverage  
* Faster agent improvement  
* Less time spent manually inspecting traces  
* Higher product quality

That is the ROI story K\* needs.

### **Market Skeptic recommendation**

Stop measuring only “data reduction.”

Measure:

* Labeling dollars avoided  
* Engineer hours saved  
* Training runs avoided  
* Regression debugging time reduced  
* Eval cases created  
* Agent success-rate lift  
* Customer-facing failure reduction  
* Time-to-next-model improvement

The buyer does not buy “5× less data.”

The buyer buys:

We shipped a better model two weeks faster and avoided wasting $40K on low-signal labeling.

---

## **2.5 The Expansionist**

### **Bull case**

If K\* works, the big company is not “top-K scoring.”

The big company is:

The post-training control plane for model improvement.

In that world, K\* becomes the layer that decides:

* What to evaluate  
* What to label  
* What to train  
* What to generate  
* What to delete  
* What caused regressions  
* What changed model behavior  
* What data vendor should be paid for

This could become large if K\* sits between:

* Agent traces  
* Evals  
* Labeling vendors  
* Fine-tuning loops  
* Human review  
* Synthetic data generation  
* Model release gates

### **But the Expansionist loses the vote**

The bull case is real, but premature.

The plan does not yet prove:

* The wedge is urgent.  
* The buyer pays.  
* The method beats baselines.  
* The eval can be owned or integrated.  
* The moat compounds.  
* The workflow is recurring.

So the 100× vision is useful as a North Star, not as the current pitch.

### **Expansionist recommendation**

Do not raise on the control-plane vision yet.

Raise only after proving:

1. Customers hand over real data.  
2. K\* beats their baselines.  
3. They would pay to repeat the workflow.  
4. The workflow becomes part of their training loop.

---

# **3\. Updated Core Thesis**

## **3.1 The old thesis**

Score training data and cut datasets 5×.

This is too weak. It sells a mechanism.

## **3.2 The better thesis**

K\* helps AI teams turn eval failures into better training data decisions.

This is stronger because it starts with the customer’s pain: the model failed, the eval showed it, and now the team needs to know what to do next.

## **3.3 The best current thesis**

K\* is the post-training experiment system that proves which data actions improve model behavior.

This is the cleanest version.

It makes the company about proof, not scoring.

## **3.4 One-line pitch**

K\* shows AI teams what to train, label, delete, or turn into evals — proven against their own model behavior.

## **3.5 Customer-facing pitch**

Same training budget. Better model. Measured on your evals. K\* finds which data actions actually move performance.

## **3.6 What not to say first**

Do not lead with:

* Data valuation  
* Cut data 5×  
* Score every example  
* Top-K selection  
* Marginal value of data  
* Gradient influence  
* Data Shapley  
* Attribution receipts

Those are internal mechanisms.

## **3.7 What to say instead**

Lead with:

* Improve model behavior faster.  
* Stop guessing what to train on.  
* Turn eval failures into training actions.  
* Find the data that caused regressions.  
* Spend labeling budget only where it moves the model.  
* Know what changed after every fine-tune.

---

# **4\. The Real Product**

## **4.1 K\* should not start as a dashboard.**

The first product should be a repeatable audit workflow.

The customer sends:

* A post-training dataset  
* A model/checkpoint  
* Their evals or target tasks  
* Their current training recipe

K\* returns:

* Dataset health report  
* Hard-baseline comparison  
* Recommended training subset  
* Recommended label queue  
* Eval candidates  
* Duplicate/noise clusters  
* Regression-risk clusters  
* Measured performance delta  
* Confidence intervals  
* Dollar ROI estimate

## **4.2 The product question**

K\* should answer:

Given this model and this eval, what data action should we take next?

Possible actions:

* Train  
* Label  
* Delete  
* Downweight  
* Add to eval  
* Send to expert review  
* Generate more like this  
* Investigate as regression risk

## **4.3 The core loop**

The loop should be:

1. Observe model failures.  
2. Cluster failures by capability.  
3. Select data actions.  
4. Train or label.  
5. Run evals.  
6. Measure delta.  
7. Attribute improvement/regression.  
8. Update future recommendations.

The moat is not the first score.

The moat is the memory of which actions actually improved the model.

---

# **5\. The Brutal Kill-Shot Experiment**

## **5.1 Objective**

Prove whether K\*’s actual method beats cheap baselines on a real post-training task.

## **5.2 The wrong experiment**

Do not run:

* K\* vs random only  
* Public toy dataset only  
* Clean eval only  
* T0/T1 heuristic bundle only  
* One seed only  
* No confidence interval  
* No checkpoint transfer test

That proves the category, not the company.

## **5.3 The right experiment**

Run:

* Full dataset  
* Random-K  
* Dedup-only-K  
* Highest-loss-K  
* Reward-margin or verifier-score-K  
* T1 heuristic bundle-K  
* K\* with thin T2 gradient signal-K

The key comparison is:

K\* with its actual differentiated method vs the best cheap baseline.

## **5.4 Domain**

Start with code-agent or coding-task data.

Why code:

* Agent startups care.  
* Unit tests provide verifiable rewards.  
* Failures are legible.  
* Training improvements are easier to defend.  
* Customer ROI is easier to explain.

Math is acceptable as a fallback, but code is closer to the target ICP.

## **5.5 Dataset**

Best option:

* Real design partner traces from a coding-agent or workflow-agent team.

Fallback option:

* Public code instruction/fine-tuning dataset.  
* Public coding benchmark.  
* Public unit-test-based eval.

But the plan should strongly prefer real customer data.

## **5.6 Eval requirements**

The eval must have:

* Stable task definition  
* Three-seed repeatability  
* Confidence intervals  
* Fixed train/eval split  
* No leakage from selected training examples  
* Capability-level breakdown  
* Regression tracking  
* Cost/time measurement

The eval is not a side task. It is the experiment.

## **5.7 Pass criteria**

Continue only if:

* K\* beats random-K.  
* K\* beats dedup-only-K.  
* K\* beats highest-loss-K.  
* K\* beats reward/verifier-only-K.  
* K\* beats the T1 heuristic bundle.  
* The gain survives confidence intervals.  
* The selected subset rivals or beats full data at lower cost.  
* The signal transfers at least one checkpoint forward.  
* The design partner says the result would change their next training run.  
* The design partner would pay to run it again.

## **5.8 Fail criteria**

Pause or pivot if:

* Dedup-only captures most of the lift.  
* Highest-loss performs about the same.  
* Reward/verifier-only performs about the same.  
* The gain is inside eval noise.  
* The eval is too unstable.  
* The score does not transfer one checkpoint forward.  
* The customer does not trust the recommendation.  
* The customer says the result is interesting but not worth paying for.  
* The workflow requires too much custom consulting.

---

# **6\. Wallet Kill-Shot**

## **6.1 Objective**

Prove whether the buyer and budget exist.

## **6.2 Who to call**

Call 10–15 people from exact ICP:

* Series A/B agent founders  
* Heads of AI at agent startups  
* ML infra leads  
* Post-training leads  
* Applied AI leads  
* Vertical AI founders doing fine-tuning  
* Teams paying for expert labeling or preference data

## **6.3 Discovery questions**

Ask:

1. How do you decide what data to train on today?  
2. How do you decide what failed traces to inspect?  
3. How do you decide what to label next?  
4. How often does fine-tuning improve one thing but regress another?  
5. How do you debug regressions after training?  
6. Do you have stable evals that your team trusts?  
7. Who owns eval quality internally?  
8. What happens to failed agent traces?  
9. How much do you spend monthly on labeling, expert review, or training runs?  
10. How much engineering time goes into manually inspecting traces?  
11. What would make you trust a data recommendation?  
12. Would you pay for a one-time audit that tells you what to train, label, delete, or turn into evals?  
13. What would that audit need to prove?  
14. What budget would it come from?  
15. If this worked, would it become a recurring workflow?

## **6.4 Strong positive signal**

A strong buyer signal looks like:

We already have a painful post-training loop, we spend real money on labeling or engineer review, our evals are stable enough, and if you can show a lift against our baselines, we would pay to run this every training cycle.

## **6.5 Weak signal**

A weak buyer signal looks like:

This is interesting, but we do not have stable evals, we do not know our data costs, we do not fine-tune often, and we would probably just use a script or ask our ML engineer to do it.

## **6.6 Commercial pass criteria**

Continue if at least 3 of 10 exact-ICP buyers say:

* This is a real current pain.  
* They have data now.  
* They have or can define an eval.  
* They would share a sample dataset.  
* They would pay for an audit if it beats baselines.  
* This could become recurring.

Pause if most say:

* We do not have stable evals.  
* We do not fine-tune often.  
* We already use simple heuristics.  
* This is not a budgeted problem.  
* We would not trust an external recommendation.  
* We only want consulting help.

---

# **7\. Recommended 30-Day Plan**

## **Week 1: Buyer and Partner Sprint**

Goal:

Find one real design partner before building.

Actions:

* DM 25 founders/AI leads.  
* Run 10 discovery calls.  
* Ask for one dataset.  
* Ask for their current eval or target failure mode.  
* Ask what result would make them pay.

Output:

* One design partner.  
* Clear buyer pain.  
* Clear eval target.  
* Clear pass/fail threshold.  
* Draft audit scope.

## **Week 2: Eval and Baseline Harness**

Goal:

Build the honest benchmark.

Actions:

* Define the eval.  
* Run full-data baseline.  
* Run random-K.  
* Run dedup-only-K.  
* Run highest-loss-K.  
* Run reward/verifier-only-K.  
* Run T1 heuristic bundle.  
* Add confidence intervals.

Output:

* Baseline report.  
* Eval stability report.  
* Dataset health report.

## **Week 3: Thin T2 K\* Method**

Goal:

Add differentiated selection.

Actions:

* Build thin gradient-similarity selection.  
* Use target eval failures or capability exemplars.  
* Compare against all baselines.  
* Run multiple seeds if feasible.  
* Measure cost and time.

Output:

* K\* vs hard baselines chart.  
* Selected subset.  
* Explanation of why examples were selected.  
* First ROI estimate.

## **Week 4: Customer Report and Decision**

Goal:

Determine whether this is a company.

Actions:

* Deliver report to design partner.  
* Ask whether they trust it.  
* Ask whether they would use it in the next training run.  
* Ask whether they would pay.  
* Ask what would make it recurring.  
* Run checkpoint-forward transfer if possible.

Output:

* Go / pivot / stop decision.  
* Customer quote.  
* Case study draft.  
* Next 2 design partners or kill decision.

---

# **8\. What K\* Should Be Now**

## **8.1 Do not build the full platform yet.**

No dashboard.  
No marketplace.  
No VPC.  
No Tier 4 meta-scorer.  
No broad positioning.  
No “Datadog for model-improving data” yet.

## **8.2 Build this instead.**

Build:

A post-training data audit that proves which data actions improve a model against hard baselines.

This is the correct wedge because it tests:

* Technical lift  
* Eval trust  
* Buyer urgency  
* Data access  
* ROI  
* Repeatability  
* Willingness to pay

## **8.3 The first SKU**

Name:

K\* Data Action Audit

Promise:

We benchmark your post-training data against hard baselines and tell you what to train, label, delete, or turn into evals.

Deliverables:

* Dataset health report  
* Eval stability report  
* Baseline comparison  
* Selected subset  
* Label queue  
* Eval candidates  
* Regression-risk clusters  
* ROI estimate  
* Next-training-run recommendation

Pricing test:

* Free for first design partner only if they provide real data and feedback.  
* $5K–$15K for early paid audits.  
* $25K+ only after there is a strong case study.

## **8.4 The repeatable product later**

Only after 3–5 audits, build:

* CLI  
* API  
* Dataset manifest export  
* Eval delta logging  
* Simple report generator

Dashboard comes last.

---

# **9\. Venture-Scale vs Consulting/OSS**

## **Current verdict**

On current evidence, K\* leans:

Consulting/OSS with venture-scale optionality.

Not because the idea is bad.

Because the core unknowns are still unresolved:

* Buyer budget is unproven.  
* Eval ownership is hard.  
* Eval tooling is crowded.  
* Cheap heuristics may be good enough.  
* Attribution is hard to prove.  
* Score half-life may be short.  
* VPC weakens cross-customer flywheel.  
* The workflow may require custom services.

## **What makes it venture-scale**

K\* becomes venture-scale if:

1. The method beats cheap baselines by a large, repeatable margin.  
2. The lift survives eval noise.  
3. Scores transfer across at least one checkpoint.  
4. Customers trust and act on the recommendations.  
5. Customers pay for repeat audits or recurring integration.  
6. The workflow embeds into the training loop.  
7. The outcome-feedback loop improves recommendations over time.  
8. K\* controls a recurring decision, not a one-time report.

## **What keeps it consulting**

K\* stays consulting if:

* Every customer needs a custom eval.  
* Every dataset requires bespoke interpretation.  
* Scoring does not generalize.  
* Recommendations are not trusted without handholding.  
* Customers pay once but do not repeat.  
* The value is mainly “smart ML consultant looked at our data.”

---

# **10\. Final Recommendation**

Do not rewrite the plan again.

The plan is good enough.

Now the company needs evidence.

The next artifact should be:

One design partner, one honest benchmark, one buyer-call memo.

The order of operations should be:

1. Find a real design partner.  
2. Get their data and eval.  
3. Run hard baselines.  
4. Add thin T2 K\* method.  
5. Measure lift with confidence intervals.  
6. Estimate ROI in dollars and time saved.  
7. Ask whether they would pay.  
8. Decide whether this is SaaS, services, OSS, or dead.

The strongest version of K\* is not “data valuation.”

The strongest version is:

K\* turns eval failures into data actions — and proves which actions made the model better.

That is the company to test.

\`	

