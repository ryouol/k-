# Non-Technical Brief

# **K\* Non-Technical Brief**

## **1\. What K\* Is**

K\* helps AI teams turn eval failures into better training data decisions.

Simple pitch:

Same training budget. Better model. Proven on your evals.

K\* tells AI teams what data to train, label, delete, downweight, or turn into evals so they stop guessing what actually improves their model.

## **2\. What the Non-Technical Founder Owns**

The technical founder owns proof.

The non-technical founder owns demand.

Your job is to prove:

1. The pain is real.  
2. The buyer has budget.  
3. Customers will share data.  
4. Customers trust the result.  
5. Customers would pay repeatedly.  
6. The workflow can become software, not just consulting.

Your goal is not to “sell data valuation.”

Your goal is to find teams who already feel this pain:

“Our model is not improving fast enough, our evals show failures, and we do not know what data to train on next.”

## **3\. The Market Story**

The old AI bottleneck was pretraining.

More internet data. Bigger models. More compute.

The new bottleneck for most AI companies is post-training.

Post-training includes:

* Fine-tuning  
* Preference data  
* RLHF  
* DPO  
* RLVR  
* Agent traces  
* Human corrections  
* Failed tool-use trajectories  
* Expert review data

These datasets are smaller than pretraining datasets but much more important per example.

A single bad fine-tune can improve one behavior and break another.

Most AI teams do not know:

* Which examples helped  
* Which examples hurt  
* Which failed traces to inspect  
* Which examples to label  
* Which examples should become evals  
* Which examples caused regressions

This is the opening for K\*.

## **4\. Market Size**

K\* sits between three growing markets:

1. Agentic AI  
   This is the fastest-growing customer category. Agent companies generate huge amounts of traces and failures.  
2. Data labeling and expert feedback  
   These teams already spend money on human labels, preference data, expert review, and model feedback.  
3. MLOps / LLMOps / eval infrastructure  
   These teams already buy tools to evaluate, monitor, and improve models.

Market sizing should be framed honestly.

### **TAM: Broad Market**

The broad market includes agentic AI, MLOps, LLMOps, data labeling, AI evaluation, and post-training infrastructure.

This is a multi-billion-dollar market.

K\* should not claim it owns the entire market today.

Better framing:

“K\* starts in post-training data decisions, then expands into the control plane for model improvement.”

### **SAM: Realistic Serviceable Market**

The realistic near-term market is:

AI companies actively fine-tuning or training agents and spending money on:

* Labeling  
* Expert review  
* Eval infrastructure  
* Fine-tuning  
* ML infra  
* Human trace review  
* Post-training engineers

Likely early SAM:

* Series A/B agent startups  
* Vertical AI companies  
* Coding-agent teams  
* Support-agent teams  
* Legal/healthcare/finance AI teams  
* AI companies with 10K–1M post-training examples or traces

### **SOM: First 12–18 Months**

The first reachable market is small and focused.

Target:

* 20–50 exact-fit companies  
* 3–5 design partners  
* 5–10 paid audits  
* 2–3 recurring customers

This is enough to prove whether K\* is a company.

Do not pretend the first market is everyone using AI.

The first market is:

Teams with enough post-training data to feel pain, but not enough internal infra to solve it themselves.

## **5\. Ideal Customer Profile**

### **Primary ICP**

Series A/B agent startups.

Best categories:

* Coding agents  
* Browser agents  
* Support agents  
* Sales agents  
* Research agents  
* Workflow automation agents

Why they are good:

* They generate many traces.  
* Their agents fail in repeated patterns.  
* They need to improve quickly.  
* They usually lack mature post-training infrastructure.  
* They care about evals, regressions, and training loops.

### **Secondary ICP**

Vertical AI companies doing fine-tuning.

Best categories:

* Legal AI  
* Healthcare admin AI  
* Finance AI  
* Customer support AI  
* Enterprise copilots  
* Internal workflow automation

Why they are good:

* They often pay for expert data.  
* Human labeling is expensive.  
* Mistakes and regressions matter.  
* They care about trust, compliance, and reliability.

### **Bad First Customers**

Do not start with:

* Frontier labs  
* Huge AI labs  
* Companies with world-class internal data teams  
* Teams that do not fine-tune  
* Teams with no evals  
* Teams that only use API prompting  
* Teams that cannot share even sample data  
* Teams that say “interesting” but have no budget

Frontier labs will build this internally.

Small teams with no post-training loop are too early.

## **6\. Buyer Personas**

### **Buyer 1: Founder / CTO**

What they care about:

* Faster model improvement  
* Fewer regressions  
* Less wasted engineering time  
* Better product quality  
* Lower labeling waste  
* Stronger AI roadmap

Pitch:

“Your team is generating traces every week, but most of them are not being converted into model improvement. K\* helps you find what to train, label, delete, or turn into evals so every training cycle is less guesswork.”

### **Buyer 2: Head of AI / Post-Training Lead**

What they care about:

* Which examples improve target evals  
* Which examples cause regressions  
* How to choose training data  
* How to debug fine-tunes  
* How to justify data choices

Pitch:

“K\* gives you a benchmarked data action report: full data vs random vs dedup vs loss vs K\*. We prove whether our selected data actually improves your evals.”

### **Buyer 3: ML Infra Lead**

What they care about:

* Workflow integration  
* Reproducibility  
* Clear outputs  
* Low integration burden  
* No black box  
* Data security

Pitch:

“K\* starts as an audit. No platform migration. You send a dataset and eval target. We return JSONL manifests and a benchmark report your team can verify.”

### **Buyer 4: Data / Labeling Lead**

What they care about:

* Which examples to label  
* Which examples are redundant  
* How to spend expert time  
* Labeling ROI  
* Removing bad data

Pitch:

“K\* helps you spend labeling budget only where it changes model behavior.”

## **7\. Budget Lines**

K\* can come from several budgets.

Do not ask, “Do you have a data valuation budget?”

They do not.

Ask which of these budgets already exists:

1. Labeling budget  
   K\* reduces wasted labeling and expert review.  
2. ML infra budget  
   K\* becomes part of the post-training workflow.  
3. Evals budget  
   K\* connects eval failures to data actions.  
4. Cloud / training budget  
   K\* reduces wasted training runs and bad fine-tunes.  
5. Engineering productivity budget  
   K\* saves engineer hours spent manually inspecting traces.  
6. Model quality budget  
   K\* improves product success rate and reduces regressions.

Best early wedge:

Labeling \+ engineering time \+ model quality.

Do not lead with compute savings only.

Compute savings alone may be too small.

Better ROI:

“We helped you ship a better model faster, avoid low-signal labels, and reduce regression debugging.”

## **8\. First Product: K\* Data Action Audit**

Do not sell SaaS first.

Sell a proof-driven audit.

### **Offer**

Send us your post-training dataset and target eval. We will benchmark your data against hard baselines and tell you what to train, label, delete, or turn into evals.

### **What the Customer Provides**

* 10K–100K examples, traces, or preference pairs  
* Current model or checkpoint  
* Current evals or target failure mode  
* Current training recipe  
* Any existing labels, success/failure signals, or human feedback

### **What K\* Returns**

* Dataset health report  
* Duplicate/noise analysis  
* Capability map  
* Recommended training subset  
* Recommended label queue  
* Examples to turn into evals  
* Regression-risk clusters  
* Baseline comparison  
* Cost/time ROI estimate  
* Next training run recommendation

### **Why This Is the Right First Product**

It tests everything:

* Technical lift  
* Buyer urgency  
* Budget  
* Data access  
* Trust  
* ROI  
* Repeatability

If customers will not pay for the audit, they probably will not pay for SaaS.

## **9\. Pricing**

### **Design Partner 1**

Free or very low cost only if they provide:

* Real dataset  
* Real eval target  
* Technical feedback  
* Permission to use anonymized learnings  
* Testimonial or case study if successful

### **Early Paid Audit**

$5K–$15K

Use this when:

* Customer is early-stage  
* Data is small  
* Scope is narrow  
* You are still proving the workflow

### **Strong Paid Audit**

$15K–$25K+

Use this when:

* Customer has budget  
* They already spend on labeling  
* The audit can save real money  
* The result may become recurring

### **Later Recurring Product**

Startup plan:

$1K–$10K/month

Enterprise / VPC plan:

$50K–$250K/year

Usage pricing:

Per 1K examples or traces scored

Do not pitch annual enterprise contracts until the audit repeats.

## **10\. Sales Motion**

### **Stage 1: Founder-Led Outbound**

Goal:

Find exact-fit design partners.

Target:

* AI founders  
* CTOs  
* Heads of AI  
* Post-training leads  
* ML infra leads

Channels:

* Warm intros  
* X / Twitter DMs  
* LinkedIn  
* AI founder communities  
* YC / HF / Modal / Replicate / LangChain ecosystem  
* Friends at agent startups  
* Open-source AI Discords  
* Direct email

### **Stage 2: Discovery Call**

Goal:

Find pain, data, budget, and urgency.

Do not pitch too much.

Ask questions.

### **Stage 3: Audit Proposal**

Goal:

Define a narrow proof.

Agree on:

* Dataset  
* Eval target  
* Baselines  
* Success metric  
* Timeline  
* Price  
* What happens if it works

### **Stage 4: Deliver Results**

Goal:

Prove trust.

Show:

* What improved  
* What regressed  
* What data to use next  
* What data to avoid  
* How K\* compared to cheap baselines  
* What dollar/time value was created

### **Stage 5: Convert to Repeat Workflow**

Goal:

Turn audit into recurring product.

Ask:

* Should we run this every training cycle?  
* Should we integrate into your pipeline?  
* Who else needs to see this?  
* What budget would this come from?  
* What would make this a must-have?

## **11\. Sales Qualification**

A customer is qualified if they have:

* Active post-training or fine-tuning  
* At least 10K examples/traces/pairs  
* Real model failures  
* Some eval process  
* A person responsible for model improvement  
* Budget for labeling, infra, or AI quality  
* Willingness to share data or run inside their environment  
* Need to improve within weeks, not someday

A customer is not qualified if they say:

* “We do not fine-tune.”  
* “We do not have evals.”  
* “We only prompt GPT-5.”  
* “We have no data yet.”  
* “This is interesting but not urgent.”  
* “We would just have an engineer script it.”  
* “We cannot share anything and cannot run anything either.”

## **12\. Discovery Call Script**

Start with:

“Right now we are talking to AI teams that generate more training traces than they can inspect. We are trying to understand how teams decide what to train on, what to label, and what to turn into evals.”

Ask:

1. What kind of model or agent are you building?  
2. Are you currently fine-tuning, doing DPO/RLHF, or training on agent traces?  
3. How many examples, traces, or preference pairs do you generate per week?  
4. How do you decide what data to train on today?  
5. What happens to failed traces?  
6. How do you decide what gets labeled?  
7. How do you decide what becomes an eval?  
8. How do you know whether a fine-tune worked?  
9. How often does training improve one thing but regress another?  
10. How do you debug regressions?  
11. What baselines or heuristics do you already use?  
12. How much time does the team spend manually inspecting traces?  
13. How much do you spend on labeling, expert review, or training runs?  
14. What would make you trust an external recommendation?  
15. If we showed that selected data beat your current baseline, would you pay to run this every training cycle?  
16. What budget would this come from?  
17. Who else would need to approve this?

End with:

“If we could take 10K–100K examples, benchmark them against your current baseline, and return a report showing what to train, label, delete, or turn into evals, would that be useful enough to try?”

## **13\. Strong vs Weak Buyer Signals**

### **Strong Signal**

They say:

* “We already have this problem.”  
* “We have tons of traces.”  
* “We do not know what to label next.”  
* “Our evals catch failures but do not tell us what data to train on.”  
* “We spend real money on labeling.”  
* “We have had regressions after fine-tuning.”  
* “If you beat our baselines, we would pay.”  
* “This could become part of every training cycle.”

### **Weak Signal**

They say:

* “Interesting.”  
* “We are not fine-tuning yet.”  
* “We do not have evals.”  
* “We do not know our labeling cost.”  
* “We would just use a script.”  
* “We cannot share data.”  
* “Maybe later.”  
* “This feels like consulting.”

## **14\. Outbound Message Templates**

### **Short Founder DM**

Hey \[Name\] — I’m building K\*, a tool for AI teams that fine-tune or train agents.

We help teams answer: which failed traces should become training data, which should be labeled, and which should become evals?

Not selling software yet — looking for 2–3 design partners where we can run a free/low-cost data action audit on real post-training data.

Worth comparing notes?

### **Technical Buyer DM**

Hey \[Name\] — quick question. When your team fine-tunes or trains on agent traces, how do you decide which examples to include vs ignore?

We’re building K\*: same training budget, better model, proven on your evals.

The first offer is an audit: we benchmark your dataset against hard baselines like random, dedup, highest-loss, and reward-score, then return what to train, label, delete, or turn into evals.

Open to a 20-min call?

### **Warm Intro Request**

Hey \[Friend\] — do you know any founders or AI leads at agent startups who are actively fine-tuning or training on traces?

We’re working on K\*, which helps teams turn eval failures into training data decisions.

Ideal person: someone drowning in traces, failed tool calls, preference pairs, or human review data and unsure what to train on next.

### **Follow-Up After No Response**

Bumping this once.

The reason I thought it might be relevant: a lot of agent teams are collecting tons of traces, but the hard part is deciding which ones actually improve the model.

We are not asking teams to rip out infrastructure. First step is just a benchmarked audit on a slice of data.

Worth a quick chat?

## **15\. Positioning**

### **Main Positioning**

K\* turns eval failures into data actions.

### **Customer-Facing Pitch**

Same training budget. Better model. Proven on your evals.

### **Slightly Longer Pitch**

AI teams generate thousands of traces, labels, and corrections, but still guess what to train on next. K\* benchmarks your post-training data against hard baselines and tells you what to train, label, delete, or turn into evals.

### **What Not To Say**

Do not lead with:

* Data valuation  
* Data Shapley  
* Gradient influence  
* Top-K selection  
* Cut your dataset 5×  
* Attribution receipts  
* We score every example

These sound abstract or technical.

### **What To Say Instead**

Say:

* Improve model behavior faster.  
* Stop guessing what to train on.  
* Find what caused your regression.  
* Turn failed traces into better training data.  
* Spend labeling budget only where it moves the model.  
* Know what changed after every fine-tune.

## **16\. Competitive Positioning**

### **vs. Labeling Companies**

Examples:

Scale, Surge, Mercor, Turing, Labelbox.

They answer:

“How do we label more data?”

K\* answers:

“Which data is worth labeling?”

Positioning line:

“They label what you send. We tell you what is worth sending.”

### **vs. Agent Observability / Eval Tools**

Examples:

LangSmith, W\&B Weave, Braintrust, Langfuse, AgentOps.

They answer:

“What happened?”

K\* answers:

“What data action should we take because of what happened?”

Positioning line:

“They show failures. We turn failures into training actions.”

### **vs. Data Curation Tools**

Examples:

Cleanlab, Snorkel, Voxel51, Lightly.

They answer:

“What is in the dataset?”

K\* answers:

“Which examples are valuable for this model and this eval?”

Positioning line:

“They find bad data. We find data that changes model behavior.”

### **vs. Internal Scripts**

The hardest competitor is not another startup.

The hardest competitor is:

“A strong ML engineer can script this.”

K\* must beat:

* Dedup  
* Highest loss  
* Reward score  
* Verifier pass/fail  
* Random sample  
* Manual inspection

If K\* cannot beat those, it is not a company yet.

## **17\. Marketing Strategy**

### **Marketing Goal**

Do not market like a generic AI infrastructure tool.

Market around one painful question:

“What should we train on next?”

### **Content Pillars**

1. Evals are not enough  
   Your eval tells you the model failed. It does not tell you what data to train on next.  
2. Random-K is a fake demo  
   Beating random only proves data is redundant. Real systems must beat dedup, loss, and reward-score baselines.  
3. Failed traces are gold  
   Most agent teams throw away or underuse failed traces. K\* turns them into training, labeling, and eval decisions.  
4. Labeling budget is being wasted  
   Teams label too much low-signal data because they do not know what actually moves evals.  
5. Regressions are data problems  
   Fine-tunes regress because teams cannot trace behavior changes back to data decisions.

### **Content Formats**

* Founder posts on X/LinkedIn  
* Short teardown posts  
* “What we learned from 10 post-training teams”  
* Public benchmark report  
* Data action audit sample report  
* One strong chart  
* Case study with a design partner  
* Simple landing page  
* Technical blog co-written with technical founder

### **First 5 Blog/Post Ideas**

1. “Your evals are useless if they do not tell you what to train on next”  
2. “Why ‘cut your data 5×’ is the wrong pitch for post-training”  
3. “The real bottleneck in agent training is failed trace selection”  
4. “Random-K is not a real baseline”  
5. “The future of AI data is not more labels — it is better data decisions”

## **18\. Landing Page Copy**

### **Hero**

Train on what matters.

K\* helps AI teams turn eval failures into training data decisions.

Same training budget. Better model. Proven on your evals.

### **CTA**

Get a Data Action Audit

### **Problem Section**

Your agent fails. Your eval catches it. But then what?

Most teams still decide what to train on using:

* Random samples  
* Dedup  
* Highest loss  
* Reward scores  
* Manual inspection  
* Vibes

That means wasted labeling, noisy training, and regressions nobody can explain.

### **Solution Section**

K\* benchmarks your post-training data and tells you what to:

* Train  
* Label  
* Delete  
* Downweight  
* Turn into evals  
* Send to expert review

### **Audit Section**

Send us 10K–100K traces or preference pairs.

We return:

* Dataset health report  
* Hard-baseline benchmark  
* Recommended training subset  
* Label queue  
* Eval candidates  
* Regression-risk clusters  
* ROI estimate  
* Next training run recommendation

### **Closing CTA**

Stop guessing what to train on.

Get a K\* Data Action Audit.

## **19\. Pitch Deck Outline**

### **Slide 1: Title**

K\*  
Train on what matters.

### **Slide 2: Problem**

AI teams generate more post-training data than they can inspect, label, or learn from.

They do not know:

* What to train on  
* What to label  
* What to delete  
* What caused regressions  
* What should become an eval

### **Slide 3: Why Now**

AI improvement is shifting from only pretraining to post-training and agent training.

Agent teams now generate constant traces, failures, corrections, and preference data.

The bottleneck is no longer just more data.

The bottleneck is knowing which data moves the model.

### **Slide 4: Product**

K\* turns eval failures into data actions.

Input:

* Dataset  
* Model/checkpoint  
* Eval target  
* Training recipe

Output:

* Train this  
* Label this  
* Delete this  
* Turn this into evals  
* Watch this regression cluster

### **Slide 5: First Wedge**

K\* Data Action Audit.

A proof-driven audit that benchmarks customer data against hard baselines.

### **Slide 6: Why Customers Care**

K\* helps teams:

* Improve models faster  
* Reduce wasted labeling  
* Debug regressions  
* Save engineering time  
* Build better evals  
* Convert failed traces into model improvement

### **Slide 7: Market**

K\* sits between agentic AI, data labeling, and MLOps.

The broad market is large, but the first wedge is narrow:

Series A/B agent startups and vertical AI teams with active post-training loops.

### **Slide 8: Competition**

Labelers label more data.

Observability tools show what happened.

Data curation tools show what is in the dataset.

K\* decides what data action to take next.

### **Slide 9: Business Model**

Start:

$5K–$25K data action audits.

Then:

Recurring workflow for every training cycle.

Later:

CLI/API/VPC platform.

### **Slide 10: Proof Needed**

K\* only works if:

* We beat hard baselines  
* Customers trust the result  
* Customers pay repeatedly  
* The workflow becomes part of training

### **Slide 11: 30-Day Plan**

Week 1: Buyer calls \+ design partner  
Week 2: Eval and baseline harness  
Week 3: K\* method benchmark  
Week 4: Customer report \+ paid conversion decision

### **Slide 12: Vision**

K\* becomes the post-training data decision layer.

It decides what to evaluate, label, train, generate, delete, and debug.

## **20\. Investor Pitch Script**

“AI companies are now generating huge amounts of post-training data: agent traces, failed tool calls, preference pairs, human corrections, and expert labels.

But most teams still decide what to train on using crude heuristics like random sampling, dedup, highest loss, or manual inspection.

That creates wasted labeling, slow iteration, and regressions after fine-tuning.

K\* turns eval failures into data actions.

We take a team’s dataset, model checkpoint, and eval target, benchmark against hard baselines, and return what to train, label, delete, or turn into evals.

The wedge is a paid Data Action Audit. If it repeatedly beats customer baselines and becomes part of every training cycle, we productize into the post-training data decision layer.

The key insight is that the valuable asset is not a static data score. It is the loop: example, action, training run, eval delta.

That loop becomes the memory of what actually improves models.”

## **21\. Objection Handling**

### **Objection: “Isn’t this just consulting?”**

Answer:

“It starts as an audit on purpose because we need to prove the workflow before building SaaS. The test is whether the same audit repeats across multiple customers. If every customer is bespoke, it stays services. If the workflow repeats, we productize CLI/API/VPC.”

### **Objection: “Why won’t LangSmith or W\&B build this?”**

Answer:

“They are close to the traces, but their core product is observability and eval tracking. K\* is focused on the next step: turning eval failures into data actions and proving those actions changed model behavior.”

### **Objection: “Why won’t teams script this internally?”**

Answer:

“Some will. That is our hardest competitor. That is why we benchmark against cheap baselines like dedup, highest loss, and reward score. We only have a company if we beat the weekend script by enough to matter.”

### **Objection: “What if customers do not have good evals?”**

Answer:

“Then they are not the first customer. K\* starts with teams that already have or can define a narrow eval. Later, eval creation can become part of the workflow, but we should not start by selling broad eval consulting.”

### **Objection: “What is the moat?”**

Answer:

“The moat is not one scoring algorithm. The moat is integration into the training loop and the memory of which data actions caused which eval changes over time.”

### **Objection: “Is the market big enough?”**

Answer:

“The first market is narrow: post-training teams at agent and vertical AI companies. The larger market opens if K\* becomes the control plane for model improvement: what to evaluate, label, train, generate, delete, and debug.”

## **22\. 30-Day Non-Technical Founder Plan**

### **Week 1: Find Demand**

Goals:

* DM 25 exact-fit prospects  
* Run 10 discovery calls  
* Find 1 design partner  
* Learn the buyer language  
* Identify budget line  
* Get one real dataset commitment

Daily actions:

* 5 outbound messages per day  
* 2 warm intro asks per day  
* 1 public post per day  
* Update CRM every night

Output:

* 10 call notes  
* 1 design partner  
* Clear pain ranking  
* Clear objection list

### **Week 2: Package the Audit**

Goals:

* Write audit one-pager  
* Define pricing  
* Define customer requirements  
* Define sample deliverable  
* Help technical founder align output to buyer value

Output:

* One-page audit offer  
* Discovery script  
* Proposal template  
* ROI calculator draft  
* Landing page draft

### **Week 3: Sell the First Audit**

Goals:

* Convert design partner  
* Get data access  
* Agree on success metric  
* Start 2–3 more sales conversations  
* Build public waitlist

Output:

* Signed design partner scope  
* Dataset received  
* Eval target agreed  
* 2 backup prospects

### **Week 4: Turn Results Into Story**

Goals:

* Package results into customer-facing report  
* Ask if customer would pay  
* Ask if customer would repeat  
* Ask for testimonial if successful  
* Write first case study draft

Output:

* Go / pivot / stop recommendation  
* Customer quote  
* Case study  
* Investor update  
* Next 30-day plan

## **23\. CRM Fields**

Track every prospect with:

* Company  
* Contact name  
* Role  
* Category  
* Funding stage  
* Agent or vertical AI?  
* Actively fine-tuning?  
* Has traces?  
* Has evals?  
* Has labeling budget?  
* Pain level: 1–5  
* Urgency: 1–5  
* Budget clarity: 1–5  
* Data access possible?  
* Current heuristic  
* Biggest objection  
* Next step  
* Status

## **24\. Success Metrics**

### **Week 1 Metrics**

* 25 outbound messages  
* 10 discovery calls booked or completed  
* 1 design partner candidate  
* 3 strong pain signals

### **Month 1 Metrics**

* 1 real dataset  
* 1 completed audit  
* 10–15 buyer calls  
* 3 exact ICPs saying they would pay if it works  
* 1 customer saying the result changes their next training run

### **Month 3 Metrics**

* 3–5 audits completed  
* 2+ paid audits  
* 1–2 repeat customers  
* Clear repeatable workflow  
* Evidence K\* beats hard baselines  
* Decision on SaaS vs services vs pivot

## **25\. ROI Calculator**

K\* value should be measured in dollars and time.

Inputs:

* Monthly labeling spend  
* Expert review cost per hour  
* Number of examples labeled per month  
* Training runs per month  
* Cost per training run  
* Engineer hours spent inspecting traces  
* Engineer hourly cost  
* Regression debugging hours  
* Revenue impact of model failures if known

Outputs:

* Labeling dollars avoided  
* Engineer hours saved  
* Training runs avoided  
* Debugging time reduced  
* Faster time to next model  
* Model quality lift  
* Customer-facing failure reduction

Simple ROI line:

“If K\* avoids $20K of low-signal labeling and saves 40 engineer hours in one training cycle, a $10K audit is easy to justify.”

## **26\. Proposal Template**

Subject:

K\* Data Action Audit Proposal

Scope:

K\* will analyze a post-training dataset and benchmark data selection strategies against the customer’s eval target.

Customer provides:

* Dataset  
* Eval target  
* Model/checkpoint access or outputs  
* Current training recipe  
* Existing labels or outcome signals if available

K\* provides:

* Dataset health report  
* Baseline comparison  
* Recommended training subset  
* Label queue  
* Eval candidates  
* Regression-risk clusters  
* ROI estimate  
* Next training recommendation

Success criteria:

* K\* beats agreed hard baselines  
* Result survives eval noise  
* Output is trusted by customer team  
* Recommendation changes next training decision

Price:

$5K–$15K for early audit

Timeline:

2–3 weeks depending on data access and eval readiness

Next step:

Agree on dataset, eval, baselines, and success threshold.

## **27\. What Everyone Must Agree On**

The company is not proven yet.

The next step is not a bigger plan.

The next step is evidence.

The non-technical founder must prove:

* Who buys  
* Why now  
* What budget  
* What pain  
* What urgency  
* What proof they need  
* Whether they will pay repeatedly

The technical founder must prove:

* K\* beats cheap baselines  
* Evals are stable  
* Recommendations are trusted  
* The workflow can repeat

If both are true, K\* can become a venture-scale company.

If either is false, pivot early.

## **28\. Final Non-Technical Founder Checklist**

Every week, the non-technical founder should be able to answer:

1. Who did we talk to?  
2. What exact pain did they describe?  
3. What are they doing today?  
4. What budget exists?  
5. What would they pay for?  
6. What data can they share?  
7. What would make them trust us?  
8. What would make this recurring?  
9. What objections keep coming up?  
10. Are we getting closer to paid pull or just compliments?

The job is simple:

Find the customers who are already desperate to know what to train on next.

Everything else comes after that.

# Customer Pain

Customer Pain for an Eval-First Data-Selection Company

Executive summary  
The strongest version of the K\* thesis is not “every AI team needs a standalone post-training data-selection product.” The strongest version is: teams shipping customer-facing or business-critical AI increasingly need a closed-loop system that converts production failures into calibrated evals, high-value labeled data, and targeted dataset updates before the next release. The evidence for that loop is strong. Anthropic explicitly argues that good evals make behavioral changes visible before they affect users and that their value compounds over an agent’s lifecycle; OpenAI’s optimization workflow similarly describes a flywheel where evals establish baselines, prompts or fine-tunes are tested on representative data, and the tuning dataset is updated based on eval feedback. 

Customer pain is real and multi-dimensional. Large surveys and field studies show that AI is already broadly deployed, but reliability, governance, and proof-of-value remain the bottlenecks. McKinsey reports that 88% of respondents say their organizations use AI in at least one business function, but most have not scaled enterprise-wide, and only 39% report any EBIT impact from AI. Deloitte reports that agentic AI usage is rising while only one in five companies has a mature governance model for autonomous agents. KPMG reports that 66% of employees rely on AI output without evaluating accuracy and 56% say they have made mistakes in their work due to AI. 

Production failures are not edge cases. In Sinch’s 2026 survey of 2,527 enterprise decision-makers in customer communications, 62% already had AI agents in production, 74% had rolled back a deployed AI agent due to governance failure, and 84% of AI engineering teams spent at least half their time on guardrails and safety controls. McKinsey separately finds that 51% of organizations using AI have experienced at least one negative consequence, with nearly one-third reporting consequences from AI inaccuracy. 

The evidence also supports the narrower claim that better data selection can materially improve model behavior. LESS reports that a carefully selected 5% of instruction-tuning data can often outperform the full dataset on downstream tasks. LIMA shows that a 65B model fine-tuned on only 1,000 carefully curated examples can be competitive in human preference studies. A 2025 comparative study of open post-training corpora shows that curated, task-aware mixtures with fewer samples can match or beat larger baselines. 

But there is equally important evidence against the broadest version of the thesis. First, most production teams are still not weight-tuning-heavy: the MAP study of production agents finds that 70% rely on prompting off-the-shelf models rather than weight tuning, and 74% depend primarily on human evaluation. Second, judge-based evals are useful but imperfect: one influential paper finds GPT-4-class judges can match human preferences at over 80% agreement, while later work shows position bias, adversarial vulnerability, and large robustness swings across templates. Third, the major adjacent platforms now bundle large portions of the loop: tracing, online/offline evals, human review, experiments, prompt management, and sometimes trace-to-dataset workflows. 

That leads to the core strategic conclusion: K is highest-value if it enters as an overlay on existing observability/eval stacks, not as another general-purpose LLMOps suite\*. The most defendable wedge is to solve the painful middle of the loop that most platforms describe but do not make the center of gravity: failure clustering, judge calibration, human-review orchestration, and targeted data selection for eval sets and post-training updates. Braintrust comes closest to this vision today, so K\* should avoid a head-on “all-in-one platform” battle and instead win on sharper workflow economics, stronger calibration, and clearer ROI. 

# Market

# Competition

# Distribution

# Business Model

# Wedge

# Unit Economics

# Retention

# Timing

# Legal / Regulatory / Risk

# Team-Founder Fit

# Investor Narrative

