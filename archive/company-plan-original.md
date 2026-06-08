# K\* Company Plan

# **K\* Company Plan**

## **1\. One-Line Pitch**

K\* helps AI teams turn eval failures into better training data decisions.

## **2\. Simple Customer Pitch**

Same training budget. Better model. Proven on your evals.

K\* tells AI teams what to train, label, delete, downweight, or turn into evals so they stop guessing which data actually improves their model.

## **3\. The Core Insight**

AI teams are no longer only bottlenecked by getting more data.

For post-training, the real question is:

Which data actually makes the model better?

Most teams currently use rough heuristics:

* Use all the data  
* Deduplicate obvious repeats  
* Sort by highest loss  
* Filter by reward score  
* Manually inspect failures  
* Randomly sample traces

That is not good enough when one fine-tune can improve one capability but regress another.

K\* should not start as a “data valuation” company.

K\* should start as a post-training experiment system that proves which data actions improve model behavior.

## **4\. What K\* Does**

K\* connects four things:

Eval failures → Data actions → Training runs → Measured model improvement

The product answers:

* What should we train on?  
* What should we label?  
* What should we delete?  
* What should become an eval?  
* What caused the regression?  
* Which examples actually moved the model?

## **5\. Who We Sell To First**

Do not sell to frontier labs first. They will build internally.

Start with teams that have real post-training data pain but not enough internal infrastructure.

Best first customers:

1. Series A/B agent startups  
   Especially coding agents, browser agents, support agents, sales agents, research agents, and workflow automation agents.  
2. Vertical AI companies doing fine-tuning  
   Examples: legal AI, healthcare admin AI, finance AI, customer support AI, internal enterprise copilots.  
3. Teams paying for labeling or expert review  
   They already spend money on data, so K\* can help them spend it better.

Buyer titles:

* Founder / CTO  
* Head of AI  
* Post-training lead  
* ML infrastructure lead  
* Applied AI lead  
* Data lead

## **6\. The First Product**

Do not build a full SaaS dashboard first.

The first product should be a paid audit.

Name:

K\* Data Action Audit

Promise:

We benchmark your post-training data against hard baselines and tell you what to train, label, delete, or turn into evals.

Customer gives us:

* Dataset or traces  
* Model/checkpoint  
* Evals or target failure mode  
* Current training recipe

K\* returns:

* Dataset health report  
* Baseline comparison  
* Recommended training subset  
* Recommended label queue  
* Eval candidates  
* Duplicate/noise clusters  
* Regression-risk clusters  
* Measured performance delta  
* Dollar/time ROI estimate  
* Next training run recommendation

## **7\. What Makes This Different**

K\* is not just ranking examples.

K\* is proving which data actions changed model behavior.

Competitors answer different questions:

LangSmith / Braintrust / W\&B:  
“What happened?”

Scale / Surge / Mercor:  
“How do we label more data?”

Cleanlab / Snorkel / Voxel51:  
“What is inside the dataset?”

K\*:  
“What data action should we take next, and did it actually improve the model?”

## **8\. The Technical Strategy**

K\* should use a tiered scoring system.

Tier 0: Cheap structural signals  
Examples:

* Deduplication  
* Near-duplicate clustering  
* Format errors  
* Label conflicts  
* Broken traces  
* Tool-call failures

Tier 1: Model-aware signals  
Examples:

* Loss  
* Confidence  
* Reward score  
* Verifier pass/fail  
* DPO reward gap  
* “Confidently wrong” examples

Tier 2: Differentiated K\* method  
Use gradient-based similarity to connect training examples to target eval failures.

This is where K\* must beat cheap baselines.

Tier 3: Regression attribution  
Use heavier influence/attribution methods only when needed.

Tier 4: Outcome feedback loop  
Log:

Example → Action → Training Method → Eval Delta

This becomes the long-term moat.

## **9\. The Critical Technical Test**

Before building the company, run one brutal experiment.

Goal:

Prove K\* beats cheap baselines.

Domain:

Start with code-agent data if possible.

Why code:

* Agent startups care about it  
* Unit tests give clean verification  
* Failures are easy to understand  
* ROI is easier to explain

Benchmark K\* against:

* Full dataset  
* Random subset  
* Dedup-only subset  
* Highest-loss subset  
* Reward/verifier-only subset  
* Tier-1 heuristic bundle  
* K\* selected subset

Pass only if K\* beats the cheap baselines by a real margin.

Random-K is not enough. Beating random only proves that data is redundant. K\* must beat what a strong ML engineer could script in a weekend.

## **10\. Pass / Fail Criteria**

Continue if:

* K\* beats random-K  
* K\* beats dedup-only  
* K\* beats highest-loss  
* K\* beats reward/verifier-only  
* K\* beats the Tier-1 heuristic bundle  
* The gain survives confidence intervals  
* The selected subset rivals or beats full-data training at lower cost  
* The score transfers at least one checkpoint forward  
* A design partner says the result would change their next training run  
* A design partner would pay to run it again

Pause or pivot if:

* Cheap heuristics capture most of the lift  
* Results are inside eval noise  
* Scores do not transfer one checkpoint forward  
* Customers do not trust the recommendations  
* Customers think it is interesting but would not pay  
* Every customer requires custom consulting

## **11\. The Commercial Test**

Run 10–15 buyer calls before building the full product.

Ask:

* How do you decide what data to train on today?  
* How do you decide what failed traces to inspect?  
* How do you decide what to label next?  
* How often do fine-tunes cause regressions?  
* How do you debug regressions?  
* Do you trust your evals?  
* How much do you spend on labeling, expert review, or training runs?  
* How much engineering time goes into manually inspecting traces?  
* Would you pay for an audit that tells you what to train, label, delete, or turn into evals?  
* What budget would this come from?  
* Would this become recurring?

Strong signal:

At least 3 of 10 exact-ICP buyers say:

* This is a real current pain  
* They have data now  
* They have or can define evals  
* They would share a sample dataset  
* They would pay if K\* beats their baselines  
* This could become part of every training cycle

## **12\. 30-Day Plan**

### **Week 1: Design Partner Sprint**

Goal:  
Find one real design partner before building too much.

Actions:

* DM 25 founders or AI leads  
* Run 10 discovery calls  
* Ask for one real dataset  
* Ask for their current eval or target failure mode  
* Define what result would make them pay

Output:

* One design partner  
* One real dataset  
* One clear eval target  
* One pass/fail threshold

### **Week 2: Eval and Baseline Harness**

Goal:  
Build the honest benchmark.

Actions:

* Define the eval  
* Run full-data baseline  
* Run random-K  
* Run dedup-only  
* Run highest-loss  
* Run reward/verifier-only  
* Run Tier-1 heuristic bundle  
* Add confidence intervals

Output:

* Eval stability report  
* Dataset health report  
* Baseline report

### **Week 3: K\* Method**

Goal:  
Add differentiated selection.

Actions:

* Build thin gradient-similarity selection  
* Select examples tied to target eval failures  
* Compare against all baselines  
* Measure cost and time  
* Explain why examples were selected

Output:

* K\* vs hard baselines chart  
* Selected subset  
* First ROI estimate

### **Week 4: Customer Report and Decision**

Goal:  
Decide if this should become a company.

Actions:

* Deliver report to design partner  
* Ask if they trust it  
* Ask if they would use it in the next training run  
* Ask if they would pay  
* Test checkpoint-forward transfer if possible

Output:

* Go / pivot / stop decision  
* Customer quote  
* Case study draft  
* Next two design partners if positive

## **13\. Founder Responsibilities**

### **Technical Founder**

Owns proof.

Main responsibilities:

* Build the eval and benchmark harness  
* Run hard baselines  
* Implement Tier 0 and Tier 1 scoring  
* Build thin Tier 2 method  
* Produce selected subsets  
* Measure confidence intervals  
* Test checkpoint transfer  
* Generate audit reports  
* Build internal tooling only as needed

Technical founder should not start with:

* Full dashboard  
* Broad SaaS platform  
* Marketplace  
* Heavy VPC architecture  
* Complicated attribution system  
* Overbuilt API

The first technical goal is one undeniable chart:

K\* beats hard baselines on real data.

### **Non-Technical Founder**

Owns demand.

Main responsibilities:

* Find design partners  
* Run buyer calls  
* Identify budget holder  
* Learn what pain is expensive  
* Sell the audit  
* Collect customer data access  
* Translate technical results into ROI  
* Build case studies  
* Figure out pricing  
* Learn whether customers want this repeatedly

Non-technical founder should not pitch:

* “Data valuation”  
* “Cut your data 5×”  
* “Gradient influence”  
* “Top-K selection”  
* “Data Shapley”

Non-technical founder should pitch:

* “Better model, same training budget”  
* “Stop guessing what to train on”  
* “Find what caused your regression”  
* “Spend labeling budget only where it moves the model”  
* “Turn eval failures into training actions”

## **14\. Pricing Test**

First design partner:  
Free only if they provide real data, feedback, and a testimonial if successful.

Early paid audit:  
$5K–$15K

Later paid audit:  
$15K–$25K+

Recurring product later:  
$1K–$10K/month for startups

Enterprise/VPC later:  
$50K–$250K/year

Do not assume SaaS pricing until customers repeatedly pay for the audit.

## **15\. What Not To Build Yet**

Do not build these now:

* Full dashboard  
* Marketplace  
* Public data ledger  
* Broad VPC product  
* Robotics expansion  
* Tier 4 meta-scorer  
* Complex regression attribution  
* Full SaaS platform  
* Big brand campaign

These are future-company ideas.

Right now, the only thing that matters is:

Can K\* prove a better data action than cheap baselines, and will someone pay for that proof repeatedly?

## **16\. Main Risks**

Risk 1: Cheap heuristics are enough  
Answer: Test against them immediately.

Risk 2: Evals are noisy  
Answer: Make eval stability part of the product.

Risk 3: Scores decay across checkpoints  
Answer: Test one-checkpoint-forward transfer in the first experiment.

Risk 4: Customers do not trust black-box scores  
Answer: Every score needs a simple explanation.

Risk 5: VPC blocks cross-customer learning  
Answer: Start privacy-first. Build within-customer feedback loops first.

Risk 6: This becomes consulting  
Answer: Only continue if the workflow repeats across customers.

Risk 7: Budget is unclear  
Answer: Use buyer calls to find the exact budget line before building SaaS.

## **17\. Name and Brand**

Recommended name:

K\*

Why:

* Short  
* Technical  
* Memorable  
* Connected to top-K selection  
* Connected to K-nearest neighbors  
* Feels like an ML primitive  
* Flexible enough to become a big company

Tagline options:

* Train on what matters.  
* Find the data that moves the model.  
* Turn eval failures into training actions.  
* Same budget. Better model.  
* Stop guessing what to train on.

Best tagline:

Train on what matters.

## **18\. Final Company Plan**

K\* should not start as a full SaaS platform.

K\* should start as a proof-driven audit for post-training teams.

The company should earn the right to become software by proving three things:

1. Technical proof  
   K\* beats hard baselines on real post-training data.  
2. Commercial proof  
   Customers have urgent pain and will pay for the audit.  
3. Workflow proof  
   The recommendation changes the next training run and becomes recurring.

If all three are true, K\* becomes the post-training data decision layer.

If not, pivot early toward eval tooling, services, or OSS.

The strongest version of K\* is:

K\* turns eval failures into data actions — and proves which actions made the model better.

Yo he

