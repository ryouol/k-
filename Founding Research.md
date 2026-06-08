# Founding Research Brief

# **Founding Research Brief (LOOK AT TAB2)**  **Tab 2 is the revised**

## **One-Word / One-Line Pitches**

**The blunt one:** “Scale labels your data. We tell you which data is worth labeling.”

**The infra one:** “Datadog for model-improving data.”

**The category one:** “Data valuation for the post-training era.”

**The product one:** “Score every training example, rollout, and trace by its marginal value to the next model — then route it to train / eval / delete.”

**The agent one:** “The data flywheel for agents.”

---

## **The Thesis in Three Sentences**

The frontier of model improvement has moved from pretraining — internet-scale corpora — to post-training: SFT, DPO/RLHF, RL rollouts, and agent traces. These are datasets that are 10K–1M examples, not 10T tokens.

At that scale, the bottleneck is no longer “get more data.” It is knowing which examples actually move the model, and teams have no principled way to tell. There is no “loss function for data.”

Algorithmic data valuation and routing is finally tractable at this scale. The ROI is measurable in the very next training run, and nobody owns the category. Incumbents own labeling, tracing, and curation, but not the decision of what each example is worth.

---

## **The Wedge**

A CLI and API that ingests an SFT or DPO dataset, or a batch of agent rollouts, scores every example, and returns a top-K high-value subset.

It is benchmarked head-to-head against:

1. The full dataset  
2. A random subset of equal size  
3. Our top-K selected subset

**First promise:**  
“Cut your fine-tuning data 5× while holding or improving eval.”

---

## **Why Now — 2026**

Post-training is where capability now comes from: RLHF → RLVR → agentic RL. The unit of value is the trajectory, not the token.

Data-attribution research has crossed the tractability line:

* TRAK: a handful of checkpoints, not thousands of models  
* EK-FAC influence: scaled to 52B parameters  
* LESS: gradient datastore, where 5% can beat 100%

The RLHF data market is enormous and in flux. Surge AI reportedly reached more than $1B ARR and a $25B+ valuation by mid-2025. Scale’s Meta entanglement triggered a customer exodus to Mercor, Turing, and Micro1. Buyers are actively re-evaluating their data stack right now.

Every Series A/B agent company is drowning in rollouts and has no data-value layer.

---

# **1\. The Problem**

## **1.1 The Regime Shift: Pretraining → Post-Training**

For five years, the recipe was:

More data \+ bigger model \= better.

That still works, but the marginal capability for most teams — everyone except the five labs training frontier base models — now comes from post-training.

Post-training includes:

* SFT: supervised fine-tuning on instruction/response pairs  
* Preference optimization: DPO, RLHF, and variants on chosen/rejected pairs  
* RLVR: RL with verifiable rewards on self-generated rollouts in math, code, and tool-use  
* Agentic RL: multi-step tool-use trajectories, which is the hot frontier

These datasets are small enough that per-example decisions matter — usually 10K–1M items — and expensive enough per item, including human preference labels, verifier compute, and expert demonstrations, that waste is real money.

---

## **1.2 The Core Gap: There Is No Loss Function for Data**

We have gradient descent for parameters.

We have nothing equivalent for the training set.

Teams decide what to train on using crude, non-stationary proxies:

* “Use all of it”  
  Default, wasteful, and noisy data can actively cause regressions.  
* “Filter by a reward-model score”  
  One signal, easily gamed, and ignores redundancy.  
* “Dedup by embedding”  
  Helpful, but blind to value.  
* Vibes and tribal knowledge

The result: teams over-collect, over-label, over-train, and still ship models that regress on capabilities they did not realize a few hundred bad examples were poisoning.

---

## **1.3 The Pain, by Persona**

| Persona | What They Have | What Hurts |
| ----- | ----- | ----- |
| Agent startup: coding, browser, support | 100K+ tool-use traces per week, mostly auto-generated | No idea which traces to SFT/RL on; failures are buried in successes; no stable eval set |
| Fine-tuning team: vertical LLM | Paying Surge/Scale for preference pairs | 50–80% of pairs are redundant or contradictory; cannot tell before paying to train |
| Safety / post-training team | A model that just regressed after a fine-tune | Which 50 of 200K examples caused it? Current process is hand-bisecting for a week |
| RL team: math/code | Millions of rollouts from rejection sampling | Oversample-then-downsample with naive heuristics; compute wasted on trivial or duplicate correct rollouts |

---

## **1.4 Why This Is the Right Problem to Attack**

**Measurable:**  
The metric is the next eval run. Win or lose, you know in hours.

**Tractable:**  
Small N and often-verifiable rewards make attribution affordable, unlike 10T-token pretraining scale.

**Unowned:**  
No incumbent sells “what each example is worth.”

---

# **2\. The Insight / Thesis**

## **2.1 Data Value Is Model-Relative and Eval-Relative**

This should be the product philosophy:

There is no universal value of a datapoint.

The same example is gold for one model and junk for another.

Value is a function of:

value(example) \= f(  
  current model,  
  target capability,  
  eval suite,  
  training method,  
  what is already in the set  
)

Every competitor that treats data quality as an intrinsic, model-independent property is solving an easier, weaker problem.

Our scores are conditioned on the customer’s model and the customer’s evals. That is the wedge and the moat. It requires their loop, which means it lives in their environment and compounds.

---

## **2.2 The Council Reframe: Do Not Fight the Pretraining War**

A common version of this idea is:

“Scoring beats scale for pretraining corpora.”

That is a trap.

Frontier labs already filter aggressively. Heavy attribution methods do not scale to 10T tokens. Dumb heuristics capture around 80% of the gains at around 1% of the cost.

Post-training is where the same idea actually pays, because:

* N is 4–7 orders of magnitude smaller, so influence and attribution are affordable.  
* Rewards are often verifiable: unit tests, answer-checkers, tool success, etc.  
* A single bad preference pair can measurably move behavior, creating high signal-to-noise per decision.

---

## **2.3 The Defensible Loop**

The product is not a scorer.

It is a closed loop that learns whether its scoring was right.

model generates traces / you upload a dataset  
        │  
        ▼  
score every example, model-aware  
        │  
        ▼  
route → train / label / eval / simulate / review / delete  
        │  
        ▼  
customer trains; evals come back  
        │  
        ▼  
attribute eval delta back to the data decisions  
        │  
        ▼  
scoring model updates  
        │  
        ▼  
proprietary dataset:  
example → action → measured behavior change

Competitors know what data looks like.

After enough loops, we know what data caused improvement.

That dataset is the company.

---

# **3\. The Solution**

We are a data-valuation and routing engine for post-training.

It ingests post-training data, scores each item by its marginal value to the next model, explains the score, and routes each item to an action.

## **Ingests**

* SFT examples  
* DPO / preference pairs  
* RL rollouts  
* Agent traces: steps, tool calls, observations  
* Human corrections / interventions  
* Verifier results  
* Eval outcomes

## **Outputs Per Item**

* Value score  
* Noise score  
* Redundancy score  
* Difficulty score  
* Capability tag  
* Regression-risk flag  
* Recommended action  
* Human-readable reason

## **Actions**

* Train  
* Label  
* Eval  
* Simulate / generate more like this  
* Expert-review  
* Safety-review  
* Downweight  
* Delete

## **First Promise**

Cut post-training data 5× while holding or improving eval.

## **Long Promise**

Become the decision layer of the agent data flywheel.

---

# **4\. Product Surface**

## **4.1 CLI — Developer Entry Point**

Ship this first.

\# score a preference dataset against the team's eval suite  
trajectoryrank score \\  
  \--dataset ultrafeedback.jsonl \\  
  \--evals ./evals \\  
  \--base-model qwen2.5-7b \\  
  \--method dpo

\# export the high-value subset  
trajectoryrank export \--top-k 20000 \--out train\_high\_value.jsonl

\# prove it: train full vs random-K vs ours, report the deltas  
trajectoryrank benchmark \--compare full,random,topk

---

## **4.2 API — The Integration That Makes Us Infra**

**POST `/score`**  
Batch of examples/traces → scores, actions, and reasons.

**POST `/route`**  
Apply routing policy and emit per-bucket manifests.

**POST `/attribute`**  
Given an eval delta between two checkpoints, return the training examples most responsible.

**GET `/dataset/:id/health`**  
Dataset-level diagnostics.

Webhooks into existing training pipelines should export manifests as JSONL that the trainer already understands.

---

## **4.3 Dashboard — Four Surfaces**

### **Dataset Health**

Shows:

* Counts  
* Duplicates  
* Contradictory preferences  
* Capability distribution  
* Low-signal mass  
* Recommended subset size

### **Capability Map**

Examples tagged by capability:

* Math  
* Code  
* Tool-use  
* Instruction-following  
* Refusal / safety  
* Planning  
* Retrieval  
* Summarization

Surfaces over-represented and under-represented capabilities.

### **Value-Ranked Queue**

Every item with:

* Scores  
* Action  
* Reason  
* Prioritized label queue

### **Data ROI**

Shows:

* Labeled vs. avoided examples  
* Dollars saved  
* Eval cases created  
* Measured eval delta  
* Regression recurrence delta

---

## **4.4 The Two Killer Features**

### **1\. Top-K Weekly Recommendations**

This should feel like an AI data lead.

Example output:

Label these 423 traces.  
Add these 51 failures to evals.  
Delete these 18,000 duplicates.  
Generate variants of these 7 failure clusters.  
Investigate this new safety-critical mode.  
Do NOT train on Cluster 19 — it is sensor/parse corruption.

### **2\. Regression Attribution**

After a training run moves an eval:

Tool-recovery \+5.4%  
Instruction-following \+3.1%  
Safety −1.2%

Likely culprits for the safety drop:  
812 examples in refusal\_cluster\_4  
233 examples with ambiguous policy labels

---

# **5\. The Method: How Scoring Actually Works**

## **Design Principle**

Use a tiered signal stack.

Cheap, robust signals first. Expensive attribution only where it changes a decision.

Never sell a black box. Every score ships with its contributing signals.

Be honest that a strong heuristic bundle captures most of the value early. The moat is the outcome-feedback layer — Tier 4 — not any single exotic estimator.

---

## **Tier 0 — Structural / Cheap Signals**

Milliseconds per item.

Signals include:

* Exact deduplication  
* Near-duplication via embeddings, similar to SemDeDup  
* Length checks  
* Format checks  
* Label-consistency checks  
* Schema validity  
* Tool-call success/failure parsing  
* Malformed-trace detection

This kills the easy 40–60% of waste immediately.

---

## **Tier 1 — Model-Aware, Forward-Pass Only**

Cheap and high-value.

Signals include:

* Loss / perplexity under the customer’s current model  
* IFD: Instruction-Following Difficulty, or how much the instruction actually helps produce the response  
* Confidence / margin: confidently wrong examples are high-value  
* DPO implicit reward gap for preference pairs: small gap \= harder and more informative pair  
* Reward-model score and disagreement across multiple reward models  
* Verifier pass/fail, which gives free ground truth where it exists: unit tests, answer-checkers, etc.

---

## **Tier 2 — Gradient-Based Selection**

Moderate cost. This is the LESS lane.

Build a low-rank gradient datastore using random projection over candidate examples.

Score examples by gradient similarity to a small set of target or eval exemplars.

This follows the LESS recipe:

* Optimizer-aware  
* Transferable across model sizes and families  
* 5% can beat 100%

This is the core “value relative to this target capability” engine.

---

## **Tier 3 — Attribution / Influence**

Expensive. Reserve for high-stakes cases.

Use:

* TRAK: randomly projected after-kernel with a few checkpoints  
* EK-FAC influence via Kronfluence

Best use cases:

* Regression attribution  
* Safety forensics  
* Identifying which examples caused a specific behavior  
* Calibrating cheaper tiers

Used surgically, not on every item.

---

## **Tier 4 — Outcome Feedback**

This is the moat.

Log every:

example \+ action \+ training method → measured eval delta

Then train a meta-scorer that predicts marginal eval impact from Tier 0–3 signals.

This turns heuristics like “rare,” “uncertain,” or “novel” into:

Historically, labeling this kind of example improved grasp/eval by X%.

This is hard to copy because it requires being in the loop across many runs.

---

## 

## 

## **Honest Risks of the Method**

| Risk | Answer |
| ----- | ----- |
| Heuristics get 80% | Bundle the best heuristics and outcome feedback. Win on integration and the meta-scorer, not on a magic estimator. Do not overclaim attribution. |
| Scores are unstable across checkpoints | That is the thesis, not a bug. Value is model-relative. Re-score per checkpoint and sell the freshness. |
| Black box \= no trust | Every score is decomposed into named signals with a one-line reason. |

---

# **6\. Technical Architecture**

## **6.1 System Diagram**

┌─────────────────────────────────────────────────────────────────┐  
│ CONNECTORS / INGESTION                                           │  
│  • trace SDK (@trajectoryrank.op decorator)  • OTel/LangSmith    │  
│  • dataset upload (JSONL/Parquet/HF) import  • W\&B import        │  
│  • RL rollout hooks (TRL/verl/OpenRLHF)      • robot-log adapter │  
└───────────────┬─────────────────────────────────────────────────┘  
                ▼  
┌─────────────────────────────────────────────────────────────────┐  
│ EPISODE / EXAMPLE STORE                                          │  
│  canonical schema                                                │  
│  object store (Parquet) \+ metadata DB (Postgres) \+ vector index  │  
└───────────────┬─────────────────────────────────────────────────┘  
                ▼  
┌─────────────────────────────────────────────────────────────────┐  
│ SCORING ENGINE                                                   │  
│  T0 structural                                                   │  
│  T1 forward-pass                                                 │  
│  T2 gradient datastore                                           │  
│  T3 TRAK/EK-FAC influence                                        │  
│  T4 meta-scorer, outcome-trained                                 │  
│                                                                 │  
│  Runs against the CUSTOMER'S model in their VPC                  │  
└───────────────┬─────────────────────────────────────────────────┘  
                ▼  
┌──────────────────────────────┐   ┌──────────────────────────────┐  
│ ROUTING ENGINE               │   │ EVAL HARNESS INTEGRATION     │  
│ policy: scores → action      │◄──┤ run evals, capture deltas    │  
│ emits per-bucket manifests   │   │ lm-eval-harness, custom,     │  
│ train/label/eval/sim/review/ │   │ verifiers, unit tests        │  
│ downweight/delete            │   └───────────────┬──────────────┘  
└───────────────┬──────────────┘                   │  
                ▼                                  ▼  
┌─────────────────────────────────────────────────────────────────┐  
│ FEEDBACK / ATTRIBUTION LOOP                                      │  
│  example \+ action \+ method → eval delta → trains T4 meta-scorer  │  
│  regression attribution via TRAK/EK-FAC on demand                │  
└───────────────┬─────────────────────────────────────────────────┘  
                ▼  
        DASHBOARD · API · CLI

---

## **6.2 Canonical Data Model**

The atomic unit is the **episode**.

Treating data as episodes or experiences — not files or frames — is the architectural bet that separates us from log viewers and image-curation tools.

{  
  "id": "ep\_…",  
  "kind": "sft | dpo\_pair | rl\_rollout | agent\_trace",  
  "task": {  
    "prompt": "...",  
    "capability\_tags": \["tool\_use", "planning"\]  
  },  
  "content": {  
    "messages": \[\],  
    "chosen": "...",  
    "rejected": "...",  
    "steps": \[  
      {  
        "action": "...",  
        "tool\_call": "...",  
        "observation": "..."  
      }  
    \]  
  },  
  "outcome": {  
    "success": false,  
    "verifier\_score": 0.0,  
    "human\_intervention": true,  
    "failure\_type": "planning"  
  },  
  "model\_ctx": {  
    "base\_model": "qwen2.5-7b",  
    "checkpoint": "ckpt-1450",  
    "loss": 1.83,  
    "confidence": 0.91,  
    "rm\_score": 0.42,  
    "dpo\_reward\_gap": 0.07  
  },  
  "scores": {  
    "value": 96,  
    "noise": 4,  
    "redundancy": 12,  
    "difficulty": 88  
  },  
  "action": "train+eval",  
  "reasons": \[  
    "confidently wrong",  
    "rare tool-failure",  
    "low redundancy"  
  \]  
}

---

## **6.3 Component Notes**

### **Gradient Datastore — Tier 2**

Low-rank projected per-example gradients are the heaviest storage object.

Build once per checkpoint and reuse across queries, LESS-style.

Plan for FSDP / DeepSpeed-scale extraction.

### **Influence Service — Tier 3**

Wrap:

* Kronfluence: EK-FAC  
* TRAK

These should be on-demand jobs, not always-on services.

### **Eval Harness**

This is a first-class citizen.

The loop is meaningless without trusted evals.

Ship adapters for verifiable domains on day one:

* Code unit tests  
* Math answer-checkers  
* Custom verifiers

These give clean ground truth and the best demos.

### **Deployment**

VPC / on-prem first.

Post-training data, model weights, and eval results are the customer’s crown jewels.

SaaS-only is a non-starter for serious buyers.

Architect for:

Scoring runs next to their weights. Only scores and metadata leave.

---

## **6.4 Org Architecture**

Founding engineering team: 2–3 people.

1. ML / attribution lead  
   Owns gradients, influence, and evals.  
2. Data / infra lead  
   Owns ingestion, datastore, and VPC deploy.  
3. Product / full-stack engineer  
   Owns CLI, API, and dashboard.

First five hires:

* RL / post-training engineer  
* Eval engineer  
* Design-partner solutions engineer  
* Founding GTM / DevRel  
* Infra / security engineer for VPC and SOC 2 path

Advisors to land:

* Someone who ran post-training/data at a lab  
* A verification/eval expert  
* A design-partner champion inside an agent startup

---

# **7\. Research to Leverage**

Titles are the reliable lookup key. arXiv IDs marked as verified during the research pass are included.

## **7.1 Instruction / SFT Selection**

### **LESS: Selecting Influential Data for Targeted Instruction Tuning**

Authors: Xia, Malladi, Gururangan, Arora, Chen  
Venue: ICML 2024  
arXiv: 2402.04333

Key idea:

* Gradient datastore  
* Low-rank similarity to target exemplars  
* 5% beats 100%  
* Transferable across model sizes and families

Use: Core engine for Tier 2\.

### **From Quantity to Quality — Cherry LLM / IFD**

Authors: Li et al.  
Venue: NAACL 2024  
arXiv: 2308.12032

Key idea:

* Instruction-Following Difficulty  
* Self-guided selection  
* No external model needed

Use: Tier 1\.

### **What Makes Good Data for Alignment? — DEITA**

Authors: Liu et al.  
Venue: ICLR 2024  
arXiv: 2312.15685

Key idea:

* Complexity × quality × diversity scorers

### **AlpaGasus**

Authors: Chen et al.  
Venue: ICLR 2024  
arXiv: 2307.08701

Key idea:

* LLM-as-judge quality filter  
* 9K examples can outperform 52K Alpaca examples

### **A Survey on Data Selection for LLM Instruction Tuning**

arXiv: 2402.05123

Use: Field map.

---

## **7.2 Preference / DPO / RLHF Data Selection**

### **Less is More: Improving LLM Alignment via Preference Data Selection**

Venue: NeurIPS 2025  
arXiv: 2502.14560

### **Difficulty-Based Preference Data Selection by DPO Implicit Reward Gap**

arXiv: 2508.04149

Key idea:

* Smaller reward gap \= harder and more informative preference pair  
* Roughly 10% of data may be enough

Use: Tier 1 signal for pairs.

### **Larger or Smaller Reward Margins to Select Preferences?**

arXiv: 2503.01864

Use: Informs the reward-margin debate and signal weighting.

### **Towards Understanding Valuable Preference Data for LLM Alignment**

arXiv: 2510.13212

---

## **7.3 RL / Agent Trajectory Selection**

### **RAFT: Reward rAnked FineTuning**

Authors: Dong et al.  
Venue: TMLR 2023  
arXiv: 2304.06767

Use: Rejection-sampling baseline.

### **A Minimalist Approach to LLM Reasoning: From Rejection Sampling to Reinforce**

Also referred to as RAFT++ / Reinforce-Rej.  
arXiv: 2504.11343

Key idea:

* Filtering fully correct and fully wrong samples helps  
* Direct evidence that trajectory selection matters

### **RoboFAC**

Key idea:

* Failure-analysis and correction for robot VLA  
* Failures are high-value data  
* Train recovery, not just success

Use: Bridge to physical-AI expansion.

---

## **7.4 Data Attribution / Influence / Valuation**

### **TRAK: Attributing Model Behavior at Scale**

Authors: Park, Georgiev, Ilyas, Leclerc, Madry  
Venue: ICML 2023  
arXiv: 2303.14186

Key idea:

* Attribution with a handful of checkpoints  
* Around 3 orders of magnitude cheaper

Use: Tier 3\.

### **Studying LLM Generalization with Influence Functions**

Authors: Grosse et al., Anthropic  
Year: 2023  
arXiv: 2308.03296

Key idea:

* EK-FAC influence scaled to 52B parameters

Use: Tier 3\.

### **Datamodels**

Authors: Ilyas et al.  
Venue: ICML 2022  
arXiv: 2202.00622

Key idea:

* Predict outputs from training-subset membership.

### **DsDm: Data Selection with Datamodels**

Authors: Engstrom et al.  
arXiv: 2401.12926

Use: Datamodels for selection.

### **Data Shapley**

Authors: Ghorbani & Zou  
Venue: ICML 2019  
arXiv: 1904.02868

Use: Valuation classic.

### **Data-OOB**

Authors: Kwon & Zou  
Venue: ICML 2023  
arXiv: 2304.07718

Key idea:

* Out-of-bag value from one bagging model  
* Cheap and useful for mislabel detection

### **In-Run Data Shapley**

arXiv: 2406.11011

Key idea:

* Shapley value in a single training run  
* Addresses the cost objection

---

## **7.5 Model-Aware / Online Selection & Context**

### **RHO-1: Not All Tokens Are What You Need**

Authors: Lin et al.  
Venue: NeurIPS 2024  
arXiv: 2404.07965  
Repo: microsoft/rho

Key idea:

* Token-level selective LM via reference model

Use: Token-level analog of our example-level thesis.

### **MATES: Model-Aware Data Selection with Data Influence Models**

arXiv: 2406.06046

Key idea:

* A small influence model predicts value

Use: Architecture mirror for Tier 4 meta-scorer.

### **DSIR: Data Selection via Importance Resampling**

Authors: Xie et al.  
Venue: NeurIPS 2023  
arXiv: 2302.03169

### **SemDeDup**

Authors: Abbas et al.  
arXiv: 2303.09540

Use: Embedding near-dedup for Tier 0\.

### **A Survey on Data Selection for Language Models**

arXiv: 2402.16827

---

# **8\. Open-Source Repos to Build On**

| Repo | What It Gives Us | Where It Slots |
| ----- | ----- | ----- |
| github.com/princeton-nlp/LESS | Gradient-datastore selection; optimizer-aware; transferable | Tier 2 core |
| github.com/pomonam/kronfluence | Production EK-FAC influence; HF Trainer/Lightning; DDP/FSDP/DeepSpeed | Tier 3 influence service |
| github.com/MadryLab/trak | TRAK attribution; few-checkpoint attribution | Tier 3 attribution |
| github.com/TRAIS-Lab/dattri | TDA benchmark and modular HVP/iHVP/projection utilities | Eval/benchmark scorers; reuse primitives |
| github.com/tianyi-lab/Cherry\_LLM | IFD scoring implementation | Tier 1 |
| github.com/microsoft/rho | Token-level selective training reference | Reference for token-level extension |
| TRL / verl / OpenRLHF | RLHF/RLVR training loops | Ingestion and benchmark harness |
| EleutherAI lm-evaluation-harness | Standard eval backbone | Eval harness |

## **Build Posture**

Wrap LESS, Kronfluence, and TRAK behind one API.

Reuse dattri’s HVP/projection primitives so we are not reimplementing math.

Own:

* Routing  
* Meta-scorer, Tier 4  
* Schema  
* Product experience

Do not reinvent attribution.

Productize it.

---

# **9\. Competitive Landscape**

| Bucket | Players | What They Own | Threat |
| ----- | ----- | ----- | ----- |
| Agent tracing / eval | LangSmith, W\&B Weave, Braintrust, Langfuse, AgentOps, Laminar | “How did my model/agent perform?” tracing and eval | High — closest to our data; natural place to bolt on scoring |
| Data engines / labeling | Scale, Surge AI, Mercor, Turing, iMerit, Labelbox | “Collect and label more/better data” | Very high — own the budget; default motion is more data |
| Data curation / active learning | Snorkel, Voxel51/FiftyOne, Lightly, Cleanlab, Aquarium | “What is in my dataset?” curation and quality | High — already say “prioritize high-impact data” |
| Robotics data | Foxglove, Roboto, Formant | Robot logs and failure analysis | Medium — relevant if we extend to physical AI |
| Internal build | OpenAI, Anthropic, Google, Tesla, big labs | Their own data flywheels | Major substitute — do not sell to them first |

---

## **Positioning Lines**

### **vs. Scale / Surge**

They label what you send. We decide what is worth labeling.

We can sit upstream of them: select the 2%, then send that to be labeled.

### **vs. LangSmith / Weave**

They tell you how the model performed. We tell you which data caused the performance change.

### **vs. Voxel51 / Lightly / Cleanlab**

They score data quality in the abstract. We score marginal value relative to your model and your evals, then run the loop.

### **vs. NVIDIA / Simulation Tools**

They generate what you ask for. We tell you what to generate from your real failures.

---

# **10\. Differentiation & Moat**

## **1\. Category, Not Feature**

Everyone else answers a different question:

* What happened?  
* How do we label?  
* What is in the set?

We answer:

What is each example worth, and what should happen to it?

Own the noun:

Data valuation for post-training.

---

## **2\. Model- and Eval-Relative Scoring**

This is structurally harder to copy than intrinsic quality scores.

It requires living in the customer’s loop.

---

## **3\. Outcome-Feedback Dataset**

The core dataset:

example → action → measured eval delta

Across many runs and customers, this compounds.

Competitors have data about data.

We have data about what makes models better.

---

## **4\. Routing, Not Just Ranking**

A decision system that emits actionable manifests beats a dashboard of scores.

---

## **5\. VPC-Native Trust**

Built from day one to run next to customer weights.

This is the requirement that blocks lighter tools from serious buyers.

---

# **11\. ICP & Go-To-Market**

## **11.1 Who to Sell First**

Do not sell first to frontier labs. They will build internally.

Sell to:

1. Series A/B agent startups  
   Especially coding, browser, support, research, and sales agents.  
   They have traces and failures, but thin data infrastructure.  
2. Vertical fine-tuning teams  
   Support, healthcare-admin, legal, finance, and internal copilots.  
   They are paying for preference data and need fewer/better labels.  
3. Later: robotics / physical-AI teams  
   The episode abstraction transfers directly. This has the highest long-term value but is the hardest MVP.

## **ICP Sentence**

Teams running SFT, DPO, RL, or agent training that generate more data than they can inspect, label, or learn from — but are not big enough to have a world-class internal data-value team.

---

## **11.2 Motion: Land → Expand**

### **Paid Data Audit**

One-time price: $5K–$25K.

They send a dataset.

We return:

* High-value subset  
* Noise / duplicate report  
* Capability map  
* Recommended eval set  
* Benchmark vs. full/random

This validates demand before building SaaS and doubles as the sales demo.

### **CLI / API Self-Serve**

Usage-based pricing:

* Per 1K examples or traces scored

### **SaaS / VPC**

Seats \+ platform:

* Continuous ingestion  
* Routing  
* ROI dashboard  
* Regression attribution

---

## **11.3 Pricing Starting Points**

| Product | Starting Price |
| ----- | ----- |
| Audit | $5K–$25K per dataset |
| Usage | $X per 1K scored trajectories |
| Startup SaaS | $1K–$10K per month |
| Enterprise / VPC | $50K–$250K per year |

---

# **12\. The MVP & 90-Day Plan**

## **12.1 The Killer Demo**

This must be brutally empirical.

Pick a verifiable domain:

* Code  
* Math

Both have clean ground truth. Code may resonate more with the agent-startup ICP.

Use an open base model:

* Qwen2.5-7B  
* Llama-3-8B

Run three training jobs on a public dataset, such as UltraFeedback for DPO or a math/code SFT set:

1. Full dataset  
2. Random K% subset  
3. TrajectoryRank top-K% subset

Show:

* TrajectoryRank matches or beats the full dataset at a fraction of the cost  
* TrajectoryRank clearly beats random-K  
* Noisy examples are flagged  
* Regression-risk examples are identified

That single chart is the seed pitch.

---

## **12.2 Build Sequence**

### **Days 1–15 — Wedge & Harness**

* Stand up the eval harness for one verifiable domain  
* Wire TRL/verl for the three-way benchmark  
* Implement Tier 0 and Tier 1 signals

### **Days 15–45 — Tier 2 / LESS**

* Build gradient datastore  
* Add target-exemplar similarity  
* Reproduce “5% ≈/\> 100%” on the chosen dataset  
* This is the core IP demo

### **Days 45–70 — Routing \+ CLI \+ Report**

* Build `score`  
* Build `export`  
* Build `benchmark`  
* Generate the audit report artifact  
* Start selling the audit report

### **Days 70–90 — First Design Partners**

* Work with 2–3 agent startups  
* Run audits on their data  
* Instrument the outcome-feedback loop  
* Seed Tier 4  
* Add regression attribution via Kronfluence/TRAK as the “wow” feature

---

## **12.3 First-Week Validation**

DM 10 post-training or agent leads with:

Send me 10K of your traces or preference pairs. I will send back the 500 that matter and a benchmark. Free.

This gets demand signal and first data before building SaaS.

---

# **13\. Risks & Kill Criteria**

| Risk | Why It Bites | Our Answer | Kill Signal |
| ----- | ----- | ----- | ----- |
| Heuristics get 80% | Simple dedup \+ RM-score is already decent | Bundle best heuristics \+ Tier 4 meta-scorer; compete on integration and outcome loop | If top-K ≈ random-K on 3 domains, the thesis is dead |
| Attribution unstable | Value shifts by checkpoint/eval | Make model-relativity the product; re-score per checkpoint | If scores do not transfer one checkpoint forward, no value |
| Black-box distrust | Engineers will not act on opaque scores | Decompose every score into named signals and a reason | Design partners ignore recommendations |
| Incumbents bundle it | LangSmith or Scale adds data scoring | Own the narrow post-training/agent loop and outcome moat first | A major player ships routing before we have lock-in |
| Labs build internally | Best teams DIY | Sell to Series A/B startups, not labs | ICP all build instead of buy |
| Data-access / security | Customers will not share weights or data | VPC-native; only scores leave | Security review blocks every deal |

---

# **14\. Roadmap / Milestones**

## **M0 — 0–3 Months**

Goal: Killer three-way benchmark on one verifiable domain.

Deliverables:

* CLI  
* Audit report  
* 2–3 design partners  
* Proof that top-K beats random and rivals full

---

## **M1 — 3–6 Months**

Goal: Productized API and VPC deploy.

Deliverables:

* API  
* VPC deploy  
* Tiers 0–2 productized  
* Tier 3 on-demand  
* Outcome-feedback loop logging  
* First paid audits  
* First SaaS / usage contracts

---

## **M2 — 6–12 Months**

Goal: Tier 4 meta-scorer live.

Deliverables:

* Meta-scorer predicts eval delta  
* Regression attribution generally available  
* Agent-trace scoring for multi-step trajectories  
* 5–10 paying teams  
* Proof that scores improve with our data, not just the customer’s data

---

## **M3 — 12–18 Months**

Goal: Routing becomes default in partner pipelines.

Deliverables:

* Routing embedded in customer post-training pipelines  
* Capability-level data marketplace exploration  
* Post-training capability subsets priced with attribution receipts  
* Physical-AI / robotics expansion through the same episode schema

---

# **15\. Open Questions for the Team**

## **First Domain**

Code or math for the killer demo?

Both are verifiable. Code may resonate more with agent-startup ICP.

## **First ICP**

Agent startups or vertical fine-tuners?

* Agent startups: bigger long-term, messier data  
* Vertical fine-tuners: cleaner, faster ROI story

## **Name (SHORTER THE BETTER)** 

Options:

* 1%Labs  
* TopKLabs OR K OR Kay OR K Star K\* (I fw this heavy super clean ML principles (Top K, K nearest neighbors etc)   
* Nyq from Nyquist (n5 we find the min sampling needed to learn the singal tag line sample what matters)   
* B3s or basis (Basis has 3 letters between B and s and is the minimal basis of useful data good tagline Find the basis of intelligence 

## **Wedge SKU**

Lead with:

1. DPO-pair scoring  
   Boring, fast, clear ROI.  
2. Agent-trace scoring  
   Sexier, bigger, harder.

Recommendation:

Ship pair-scoring to land, expand to traces.

## **Build vs. Wrap**

How much of TRAK, LESS, and Kronfluence do we fork-and-own versus depend on?

## **Moat Threshold**

How many loops and customers are needed before the Tier 4 meta-scorer is a real, demonstrable advantage?

---

# **Appendix A — Sources**

## **Research Pass Date**

2026-06-07

## **Papers and Repos**

* LESS — arXiv: 2402.04333  
* princeton-nlp/LESS  
* TRAK — arXiv: 2303.14186  
* MadryLab/trak  
* Grosse et al. influence — arXiv: 2308.03296  
* Anthropic write-up  
* Cherry / IFD — arXiv: 2308.12032  
* tianyi-lab/Cherry\_LLM  
* RHO-1 — arXiv: 2404.07965  
* microsoft/rho  
* MATES — arXiv: 2406.06046  
* Data-OOB — arXiv: 2304.07718  
* In-Run Data Shapley — arXiv: 2406.11011  
* Less is More preference selection — arXiv: 2502.14560  
* Difficulty-based DPO — arXiv: 2508.04149  
* RAFT++ minimalist — arXiv: 2504.11343  
* Kronfluence  
* dattri — arXiv: 2410.04555  
* TRAIS-Lab/dattri  
* Survey: Data Selection for Language Models — arXiv: 2402.16827  
* Survey: Instruction-Tuning Selection — arXiv: 2402.05123

## **Market / Product References**

* Scale Physical AI Data Engine  
* Scale Data Engine  
* LangSmith agent eval  
* LangChain agent observability

Llm-council conclusion: 

### Where the Council Agrees (high-confidence signal)

* You're selling a means as if it were the end. "Cut your data 5×" / "data valuation" is your *method*; the customer's *want* is "a better model per dollar/time." The First Principles Thinker, the Outsider, and the Contrarian hit this independently. Nobody lies awake worried their dataset is too big — they worry their model is dumb. Lead with the outcome, bury the mechanism.  
* The eval is the real primitive, not the scorer. First Principles: "whoever owns *what good looks like* owns selection as a trivial downstream consequence." Executor: the trusted eval is the *longest pole*, not the gradient datastore. These point at the same conclusion from theory and from ops — the eval harness may be the actual company, and selection is plumbing that falls out of it.  
* The demo, as designed, proves the category — not you. Top-K vs *random*\-K is a punching bag. "Top-K rivals full dataset" is a known redundancy result (LIMA/LESS) — it proves data is redundant, not that *your scoring* is the source of lift. You must beat hard baselines: dedup-only, highest-loss, T1-alone.  
* Serious risk this is a feature or a consulting engagement, not a SaaS company. At 10K–1M examples, scoring is a weekend script. The $5–25K audit is a *project*, not recurring revenue. W\&B / HF / the trainer (TRL, Axolotl, Unsloth) can bundle "5× less data" as a checkbox.

### Where the Council Clashes

* Is there a big company here at all? The Expansionist sees a Moody's-for-training-data ratings bureau, a royalty rail, the accounting standard for ML — a genuine 100×. The Contrarian says the opposite: open-source the scorer, sell outcomes, because the recurring-revenue SaaS is a mirage. This is the real disagreement, and the peer review settled it lopsidedly: all five reviewers flagged the Expansionist's vision as the *biggest blind spot* — it builds an empire on a primitive that hasn't been shown to beat a dedup baseline. The visionary's *one* durable contribution survives (see "moat contradiction" below); the empire does not, yet.  
* VPC-first: trust-builder or flywheel-killer? The brief treats on-prem as a feature. The Contrarian caught that it *severs your own moat* — T4 needs cross-customer (example → eval-delta) data to phone home, and VPC means it never does. You can't have both "runs entirely in their environment" and "compounding cross-customer ledger" without a deliberate privacy-preserving design. Right now those two pillars of the plan silently contradict each other.

### Blind Spots the Council Caught (emerged only in peer review)

1. The moat may depreciate faster than you can build it. A data score is example → eval-delta *for a specific base model, at a specific checkpoint, given the rest of the selected set* (submodular, order-dependent). Base models, evals, and trainers drift every few months — so the T4 dataset has a half-life. Four of five reviewers raised this independently. Nobody in the brief priced whether the moat *compounds* or *rots*. This is the single sharpest threat to the whole thesis, and it's not on your risk list.  
2. The buyer is small now and shrinking. No one sized the market or named the budget holder. The teams with *valuation-sized* data are frontier labs — who build this in-house and won't ship data out. The serviceable market may be a few hundred startups, most of whom will outsource post-training or get selection natively from their trainer/lab in 18 months. "Data valuation" is not a line item anyone searches for or has budget for today.

### The Recommendation

Do not execute this plan as written. The thesis (post-training data leverage is real and under-tooled) is sound; the *productization* is wrong in three fixable ways:

1. Reframe around outcome and eval, not valuation. Stop selling "cut data 5×." Sell *"same training budget, measurably better model — proven on your data."* Make the eval harness the wedge: it's where "what good looks like" lives, it's sticky, it's what makes any data decision legible, and — per First Principles — it's the primitive that makes selection, generation, *and* routing fall out for free. Apply First Principles' own test: would a customer pay if you built *only* the eval harness? If yes, that's the company. If no, the scorer isn't one either.  
2. Resolve the VPC-vs-flywheel contradiction before you build, not after. Pick a lane: either you're a privacy-respecting tool (then price it like one — OSS scorer \+ outcome-based services, the Contrarian's path), or you commit to the Expansionist's *one* surviving idea — portable, signed attribution receipts keyed to a global example identity (content hash \+ lineage) — designed for cross-customer aggregation from day one. The contradictory middle (on-prem *and* dreaming of a data-ratings ledger) builds neither.  
3. Confront the half-life. Before betting the architecture on a compounding moat, measure whether a score transfers even *one checkpoint forward*. If marginal value evaporates when the base model updates, the moat is a depreciating asset and the business is a per-model-generation service — a very different (and smaller) company. Know which one you're in before you raise on the other.

### The One Thing to Do First

Run the Executor's kill-shot — a 2-week experiment, before a single line of T2/T3/VPC/CLI code. One verifiable domain (code or math). Build *one trusted eval* — stable across 3+ seeds with confidence intervals (budget most of the two weeks for *this*, it's the long pole). Then train: full data vs. T1-only top-K vs. dedup-only vs. highest-loss.  
The entire company hinges on one question that experiment answers: does your scoring beat cheap, hard baselines by a margin that survives eval noise — and does that margin persist one checkpoint forward? If cheap T1/dedup already captures \~90% of the lift, or the gap sits inside the noise band, the differentiated-scoring thesis is dead and you've spent two weeks instead of six months finding out. If the gap is real and stable — *then* you have a primitive worth building the eval-flywheel company around.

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

# Technical Brief

# **K\* Technical Founder Plan**

## **1\. Technical Mission**

K\* is not just a data scorer.

K\* is a post-training experiment system that proves which data actions improve model behavior.

The technical mission:

Given a model, eval target, dataset, and training recipe, K\* should answer:

* What should we train on?  
* What should we label?  
* What should we delete?  
* What should become an eval?  
* What data caused the regression?  
* Which data action improved the model?

The product should be built around proof, not vibes.

The core loop:

Eval failure → Data selection → Training run → Eval delta → Attribution → Better future recommendation

## **2\. The Technical Thesis**

Post-training data value is not universal.

An example is only valuable relative to:

* The current model  
* The current checkpoint  
* The target capability  
* The eval suite  
* The training method  
* The rest of the selected dataset  
* The model’s current weaknesses

So K\* should not try to produce a universal “quality score.”

K\* should produce a model-relative, eval-relative, action-oriented recommendation.

Bad framing:

“This example is high quality.”

Better framing:

“For this model, this eval, and this training recipe, this example is likely useful because the model is confidently wrong, the example is non-redundant, and it is similar to current eval failures.”

## **3\. The Core Mathematical Problem**

Let:

D \= candidate dataset  
e\_i \= one example, preference pair, rollout, or trace  
M\_0 \= current model checkpoint  
T \= training recipe  
E \= eval suite  
A \= action set: train, label, delete, downweight, add-to-eval, review  
S \= selected subset of examples

The ideal objective:

Choose a data action policy π that maximizes eval improvement per dollar.

Plain English:

Pick the data actions that improve the eval the most for the least cost.

More formal:

π\* \= argmax π \[ Expected EvalGain(M\_0, T, π(D), E) \- Cost(π(D)) \]

Where:

EvalGain \= score(M\_after, E) \- score(M\_before, E)

The hard part:

We cannot train a new model for every possible subset.

So K\* needs approximations:

* Cheap structural signals  
* Forward-pass model signals  
* Gradient similarity  
* Influence approximations  
* Outcome feedback from real training runs

## **4\. The Product Should Be Eval-First**

The scorer is meaningless without a trusted eval.

The first technical priority is not the scoring model.

The first technical priority is a benchmark harness that can prove:

* Did the selected data improve the target capability?  
* Did it beat cheap baselines?  
* Did the improvement survive eval noise?  
* Did it generalize one checkpoint forward?  
* Did it cause regressions elsewhere?

If the eval is unstable, every score is fake.

Technical rule:

Do not build a dashboard before the eval harness is trustworthy.

## **5\. First Technical Product**

The first product should be an internal audit engine.

Customer gives:

* Dataset  
* Model/checkpoint  
* Evals or target failures  
* Training recipe  
* Optional labels/outcomes/reward scores

K\* produces:

* Dataset health report  
* Hard-baseline benchmark  
* Recommended training subset  
* Recommended label queue  
* Eval candidates  
* Regression-risk clusters  
* Confidence intervals  
* ROI estimate  
* Next training run recommendation

The first external surface can be a report.

The first internal product should be scripts and pipelines.

The first developer product later should be a CLI.

The dashboard comes last.

## **6\. Product Surfaces**

### **Surface 1: Internal Audit Engine**

This is the first thing to build.

It should run:

* Ingestion  
* Normalization  
* Dataset diagnostics  
* Baseline scoring  
* K\* scoring  
* Subset export  
* Training job  
* Eval job  
* Report generation

This can be ugly internally.

It just needs to produce a believable customer report.

### **Surface 2: CLI**

After 2–3 successful audits, build a CLI.

Example commands:

kstar ingest \--dataset traces.jsonl \--schema agent\_trace

kstar eval \--model qwen-7b \--evals ./evals

kstar score \--dataset data.jsonl \--model qwen-7b \--evals ./evals

kstar export \--top-k 20000 \--out selected.jsonl

kstar benchmark \--compare full,random,dedup,loss,reward,kstar

kstar report \--run audit\_001 \--out report.html

### **Surface 3: API**

After the CLI is useful, expose an API.

Core endpoints:

POST /datasets  
Upload/register dataset.

POST /evals  
Register eval suite.

POST /runs/benchmark  
Run full vs random vs baseline vs K\* benchmark.

POST /score  
Score candidate examples.

POST /route  
Convert scores into actions.

POST /attribute  
Find likely examples/clusters responsible for eval movement.

GET /datasets/:id/health  
Dataset diagnostics.

GET /runs/:id/report  
Report and artifacts.

### **Surface 4: Dashboard**

Build only after CLI/API usage is proven.

Dashboard sections:

* Dataset Health  
* Eval Stability  
* Capability Map  
* Value Queue  
* Label Queue  
* Routing Recommendations  
* Benchmark Results  
* Regression Attribution  
* Data ROI  
* Training Run History

The dashboard should explain decisions, not just show scores.

## **7\. Core Architecture**

High-level system:

Customer Data  
↓  
Ingestion \+ Normalization  
↓  
Canonical Episode Store  
↓  
Eval Harness  
↓  
Scoring Engine  
↓  
Routing Engine  
↓  
Training/Eval Benchmark Runner  
↓  
Attribution \+ Feedback Loop  
↓  
Report / CLI / API / Dashboard

## **8\. Canonical Data Model**

K\* should not treat data as random files.

The atomic unit should be an episode.

An episode can represent:

* SFT example  
* Preference pair  
* RL rollout  
* Agent trace  
* Human correction  
* Tool-use trajectory  
* Failed task  
* Eval case

Canonical schema:

{  
"id": "ep\_123",  
"kind": "sft | dpo\_pair | rl\_rollout | agent\_trace | eval\_case",  
"source": {  
"dataset": "customer\_dataset\_v1",  
"split": "train",  
"created\_at": "2026-06-07",  
"lineage": \["raw\_file\_1.jsonl"\]  
},  
"task": {  
"prompt": "...",  
"capability\_tags": \["code", "tool\_use", "planning"\],  
"domain": "coding\_agent"  
},  
"content": {  
"messages": \[\],  
"chosen": "...",  
"rejected": "...",  
"steps": \[  
{  
"type": "tool\_call",  
"action": "...",  
"observation": "...",  
"success": false  
}  
\]  
},  
"outcome": {  
"success": false,  
"verifier\_score": 0.0,  
"unit\_tests\_passed": 2,  
"unit\_tests\_total": 7,  
"human\_intervention": true,  
"failure\_type": "planning"  
},  
"model\_context": {  
"base\_model": "qwen-7b",  
"checkpoint": "ckpt\_1000",  
"loss": null,  
"confidence": null,  
"reward\_score": null,  
"dpo\_reward\_gap": null  
},  
"features": {  
"embedding\_id": "emb\_123",  
"cluster\_id": "cluster\_7",  
"near\_duplicate\_count": 18  
},  
"scores": {  
"value": null,  
"noise": null,  
"redundancy": null,  
"difficulty": null,  
"regression\_risk": null  
},  
"recommendation": {  
"action": "train | label | delete | add\_to\_eval | review | downweight",  
"reason": \[\]  
}  
}

## **9\. Storage Architecture**

Use boring infrastructure first.

Recommended first stack:

* Object store: S3 / GCS / R2 / MinIO  
* Data format: Parquet  
* Metadata DB: Postgres  
* Vector search: pgvector first  
* Local analytics: DuckDB  
* Job queue: Celery/RQ/Temporal later  
* Experiment artifacts: filesystem or object store  
* Reports: HTML/Markdown/PDF generated from templates

Why Parquet:

* Columnar  
* Efficient scans  
* Good compression  
* Works well with Python, DuckDB, Spark, Ray, and cloud data tools

Why Postgres first:

* Simple  
* Reliable  
* Easy joins  
* Good enough for first customers  
* pgvector can handle early embedding search

Do not start with:

* A complex data lakehouse  
* Kafka  
* Spark cluster  
* Custom vector database  
* Microservices  
* Kubernetes-heavy architecture  
* Multi-tenant SaaS control plane

Those are later.

First version should be able to run on one strong GPU box or one small cloud cluster.

## **10\. Compute Architecture**

K\* has several job types.

### **CPU Jobs**

* Ingestion  
* JSON/Parquet conversion  
* Deduplication  
* Schema validation  
* Report generation  
* Clustering  
* Cheap metrics

### **GPU Jobs**

* Embeddings  
* Forward-pass loss  
* Reward model scoring  
* DPO gap scoring  
* Gradient feature extraction  
* Fine-tuning  
* Evaluation generation  
* Attribution jobs

### **Distributed Jobs Later**

* Large batch inference  
* Large gradient datastore construction  
* Multi-GPU training  
* Multi-model benchmarking  
* VPC customer deployments

Recommended compute stack:

Phase 0:

* Python scripts  
* PyTorch  
* Hugging Face Transformers  
* TRL  
* DuckDB  
* Postgres  
* Parquet  
* vLLM for generation if needed

Phase 1:

* Ray for parallel jobs  
* Dockerized runners  
* GPU job workers  
* Object-store artifact tracking

Phase 2:

* Kubernetes only if customers require it  
* VPC deploy  
* Tenant isolation  
* Job orchestration with Temporal or Argo

## **11\. Research Map**

K\* should not invent all the math.

The product should combine existing research into one usable workflow.

### **Research Family 1: Instruction Data Selection**

Core idea:

Not all instruction examples contribute equally to downstream capabilities.

Useful methods:

* Quality scoring  
* Diversity scoring  
* Difficulty scoring  
* Instruction-following difficulty  
* Gradient similarity  
* Targeted data selection

K\* use:

SFT example selection.

### **Research Family 2: Preference Data Selection**

Core idea:

Not all preference pairs are equally useful.

For DPO-style training, the implicit reward gap between chosen and rejected answers can indicate pair difficulty.

If the gap is too large, the pair may be obvious.

If the gap is small, the pair may be more informative.

K\* use:

DPO pair scoring.

### **Research Family 3: Gradient-Based Selection**

Core idea:

Training examples whose gradients align with target eval examples are more likely to improve that capability.

K\* use:

Core differentiated method.

### **Research Family 4: Influence and Attribution**

Core idea:

Estimate how much a training example affected an eval output or loss.

K\* use:

Regression attribution, high-stakes debugging, and calibration.

### **Research Family 5: Model-Aware Data Selection**

Core idea:

The model’s data needs change during training.

K\* use:

Re-score per checkpoint. Do not pretend data value is static.

### **Research Family 6: Outcome Feedback**

Core idea:

The best signal is actual measured behavior change after training.

K\* use:

Long-term meta-scorer and moat.

## **12\. Scoring Engine Overview**

The scoring engine should be tiered.

Do cheap signals first.

Use expensive signals only when they change decisions.

### **Tier 0: Structural Signals**

Cheap. No model required.

Goal:

Remove obvious waste and bad data.

Signals:

* Exact duplicate  
* Near duplicate  
* Empty fields  
* Broken JSON  
* Invalid schema  
* Very long/short examples  
* Missing chosen/rejected response  
* Contradictory preference labels  
* Failed tool schema  
* Corrupted trace  
* Repeated system prompt leakage  
* Unsafe or irrelevant content depending on customer policy  
* Data leakage against eval set

Outputs:

* noise\_score  
* redundancy\_score  
* schema\_valid  
* duplicate\_cluster  
* deletion candidates

Tier 0 should be brutally useful.

If Tier 0 alone saves the customer time, the product has value even before fancy ML.

### **Tier 1: Model-Aware Forward Signals**

Moderately cheap. Requires running model forward passes.

Goal:

Find examples the current model struggles with.

Signals:

* SFT loss  
* Token-level loss distribution  
* Prompt loss vs completion loss  
* Confidence  
* Entropy  
* Margin  
* Verifier pass/fail  
* Reward model score  
* DPO implicit reward gap  
* Model disagreement across checkpoints or models  
* “Confidently wrong” flag  
* Tool success/failure  
* Human intervention flag

Examples:

High-value candidate:

The model is confident, but the verifier says it is wrong.

Low-value candidate:

The model already solves it easily and many near-duplicates exist.

### **Tier 2: Gradient-Based Selection**

This is the first real K\* differentiator.

Goal:

Select examples whose training gradients align with target eval failures or desired capabilities.

Intuition:

If training on example e would move model weights in a direction that reduces loss on target eval t, then e is a good candidate for that target.

Simplified formula:

score(e, target) \= similarity(gradient\_train(e), gradient\_eval(target))

The full influence-style idea:

Change in eval loss from training on example e is approximately:

ΔL\_eval ≈ \- learning\_rate × gradient\_evalᵀ × H\_inverse × gradient\_train(e)

Where:

* gradient\_eval \= gradient of target eval loss  
* gradient\_train(e) \= gradient of training example loss  
* H\_inverse \= inverse curvature approximation  
* learning\_rate \= training step size

This is expensive exactly.

So K\* should approximate it.

Practical approximation:

* Extract low-rank gradient features  
* Project gradients to lower dimension  
* Compare candidate gradients to target eval gradients  
* Use cosine similarity or dot product  
* Combine with redundancy penalty

Tier 2 should not be run blindly on everything at first.

Run it on filtered candidates after Tier 0 and Tier 1\.

### **Tier 3: Influence / Attribution**

Expensive. Use selectively.

Goal:

Explain what caused a regression or specific behavior.

Use cases:

* “Safety eval dropped after fine-tune. Which examples likely caused it?”  
* “Code eval improved. Which clusters drove the lift?”  
* “This failure appeared after checkpoint 1300\. What training data caused it?”  
* “Which examples should we remove before the next run?”

Methods:

* TRAK-style attribution  
* EK-FAC influence  
* Approximate Hessian-vector products  
* Checkpoint-based attribution  
* Cluster-level attribution instead of per-example attribution when cheaper

Tier 3 should be a premium/wow feature, not MVP core.

### **Tier 4: Outcome Feedback Loop**

This is the long-term moat.

K\* should log every actual result:

Example → Features → Score → Action → Training recipe → Eval delta

Then train a meta-scorer that predicts:

Given an example and current model state, what action is likely to improve the target eval?

This becomes customer-specific memory first.

Cross-customer learning should come later only with privacy-preserving metadata.

## **13\. Combining Scores**

Do not output one unexplained magic number.

Output multiple interpretable scores:

* value\_score  
* noise\_score  
* redundancy\_score  
* difficulty\_score  
* uncertainty\_score  
* regression\_risk\_score  
* eval\_similarity\_score  
* label\_priority\_score

Then route actions.

Example scoring formula:

final\_train\_score \=  
0.35 × target\_gradient\_similarity

* 0.20 × difficulty  
* 0.15 × verifier\_failure\_signal  
* 0.15 × model\_uncertainty  
* 0.10 × rarity  
* 0.25 × redundancy  
* 0.30 × noise

But do not overfit the formula early.

Early versions can use transparent weighted heuristics.

The key is to benchmark against baselines, not pretend the weights are perfect.

## **14\. Routing Engine**

Ranking is not enough.

K\* should convert scores into actions.

Actions:

1. Train  
   Use when high value, low noise, low redundancy.  
2. Label  
   Use when high uncertainty, high expected information gain, but missing human label.  
3. Add to eval  
   Use when failure is important, recurring, and not already covered by eval.  
4. Delete  
   Use when duplicate, corrupted, invalid, or low-signal.  
5. Downweight  
   Use when useful but noisy or overrepresented.  
6. Expert review  
   Use when high-impact but ambiguous.  
7. Safety review  
   Use when high-risk or policy-sensitive.  
8. Generate more like this  
   Use when high-value cluster is underrepresented.

Example routing policy:

If schema\_invalid \= true → delete  
If near\_duplicate\_count \> threshold and value\_score low → delete  
If verifier\_failed and model\_confidence high and redundancy low → train \+ add\_to\_eval  
If DPO\_gap small and label\_consistent → train  
If DPO\_gap tiny but human disagreement high → expert\_review  
If cluster caused regression → downweight or remove  
If failure cluster appears often and not in eval → add\_to\_eval

## **15\. Eval Harness Design**

The eval harness is the heart of the product.

It must support:

* Custom evals  
* Standard evals  
* Verifiable evals  
* Confidence intervals  
* Capability breakdowns  
* Regression tracking  
* Checkpoint comparison  
* Leakage checks

### **Eval Types**

1. Code evals  
   Best first domain.

Use:

* Unit tests  
* Execution pass/fail  
* Static checks  
* Hidden tests if available  
2. Math evals  
   Good fallback.

Use:

* Exact answer checkers  
* Symbolic equivalence  
* Numeric tolerance  
3. Agent evals  
   Harder but closer to ICP.

Use:

* Task success  
* Tool-call correctness  
* State transition checks  
* Human intervention rate  
* Recovery success  
4. Preference evals  
   Useful for DPO.

Use:

* Reward model  
* Human preference  
* LLM-as-judge only if carefully controlled  
5. Product-specific evals  
   Eventually most valuable.

Use:

* Customer-defined success criteria  
* Business-specific failure modes

### **Eval Stability Requirements**

Every eval should report:

* Number of examples  
* Metric  
* Confidence interval  
* Seed variance  
* Pass/fail breakdown  
* Capability breakdown  
* Regression breakdown  
* Leakage risk

Do not trust a 1% lift if eval noise is ±3%.

### **Confidence Intervals**

Use bootstrap confidence intervals for eval metrics.

Simple approach:

* Sample eval cases with replacement  
* Compute metric many times  
* Report 2.5th and 97.5th percentiles

For training runs:

* Run multiple seeds when possible  
* Report mean and variance  
* Use paired comparisons when eval cases are shared

Minimum standard for first killer demo:

* 3 seeds if feasible  
* Confidence interval on eval delta  
* Same eval set for all variants  
* Fixed train/eval split  
* No leakage

## **16\. The Killer Benchmark**

The first real benchmark must compare K\* against hard baselines.

Do not only compare to random.

Required arms:

1. Full dataset  
   Train on everything.  
2. Random-K  
   Random subset of same size as K\*.  
3. Dedup-only-K  
   Deduplicate, then sample/select.  
4. Highest-loss-K  
   Train on examples with highest current model loss.  
5. Reward/verifier-only-K  
   Select based only on reward, verifier, or pass/fail signal.  
6. Tier-1 heuristic bundle  
   Best cheap internal script.  
7. K\* Tier-2 method  
   Gradient-similarity selection plus routing logic.

### **Pass Criteria**

K\* should pass only if:

* Beats random-K  
* Beats dedup-only  
* Beats highest-loss  
* Beats reward/verifier-only  
* Beats Tier-1 heuristic bundle  
* Gain survives confidence intervals  
* Subset rivals or beats full-data result at lower cost  
* Does not introduce major regressions  
* Transfers at least one checkpoint forward

### **Failure Criteria**

Pause or pivot if:

* Dedup is basically as good  
* Highest-loss is basically as good  
* Reward/verifier-only is basically as good  
* Results are inside noise  
* Eval is unstable  
* Recommendations are not trusted  
* Every customer requires bespoke consulting

## **17\. First Domain Recommendation**

Start with code.

Why code:

* Agent companies care  
* Unit tests are clear  
* Verifiable rewards are easier  
* Failures are legible  
* Good for training/eval feedback loops  
* Easier to explain to customers and investors

Possible first tasks:

* Code repair  
* Function implementation  
* Bug fixing  
* Tool-use coding agent traces  
* Unit-test-driven generation  
* Failed coding-agent trajectories

Fallback domain:

Math.

Why math:

* Easy answer checking  
* Lots of datasets  
* Reasoning benchmark clarity

But code is closer to agent-startup ICP.

## **18\. Data Leakage Prevention**

Leakage can kill trust.

K\* must check:

* Train examples duplicated in eval  
* Near-duplicates between train and eval  
* Same problem with variable names changed  
* Same prompt with rewritten wording  
* Test cases appearing in training data  
* Generated solutions leaking into eval  
* Customer eval accidentally included in candidate training pool

Basic leakage tools:

* Exact hash matching  
* MinHash / SimHash  
* Embedding similarity  
* AST similarity for code  
* Prompt normalization  
* Unit-test overlap checks

Report leakage risk explicitly.

If K\* wins because of leakage, the company is dead.

## **19\. Dataset Health Report**

Every audit should start with dataset health.

Report:

* Total examples  
* Valid examples  
* Invalid examples  
* Duplicate percentage  
* Near-duplicate clusters  
* Capability distribution  
* Length distribution  
* Label distribution  
* Reward distribution  
* Failure distribution  
* Tool-call success rate  
* Human intervention rate  
* Contradictory labels  
* Leakage risk  
* Low-signal mass

This gives value even before model scoring.

## **20\. Agent Trace Schema**

For agent companies, the key object is the trace.

A trace should include:

* User task  
* System prompt  
* Model messages  
* Tool calls  
* Tool results  
* Environment state  
* Final output  
* Success/failure  
* Human intervention  
* Error type  
* Latency  
* Cost  
* Checkpoint/model version  
* Eval result if any

Example trace schema:

{  
"trace\_id": "tr\_123",  
"task": "Fix failing unit test",  
"model": "agent\_model\_v4",  
"checkpoint": "ckpt\_800",  
"messages": \[\],  
"steps": \[  
{  
"step": 1,  
"thought\_or\_plan": "...",  
"tool": "read\_file",  
"input": "...",  
"output": "...",  
"success": true  
},  
{  
"step": 2,  
"tool": "edit\_file",  
"input": "...",  
"output": "...",  
"success": false  
}  
\],  
"final\_answer": "...",  
"outcome": {  
"success": false,  
"unit\_tests\_passed": 3,  
"unit\_tests\_total": 9,  
"human\_fixed": true,  
"failure\_type": "bad\_tool\_use"  
}  
}

## **21\. Technical Stack Recommendation**

### **Language**

Use Python for almost everything early.

Why:

* ML ecosystem  
* PyTorch  
* Hugging Face  
* TRL  
* lm-eval-harness  
* Ray  
* FastAPI  
* Data tooling

Use TypeScript only for dashboard later.

Do not use Go/Rust early unless performance forces it.

### **ML Framework**

Use:

* PyTorch  
* Hugging Face Transformers  
* TRL  
* PEFT/LoRA  
* Accelerate  
* vLLM for inference  
* lm-eval-harness for standard evals

### **Data**

Use:

* Parquet for dataset storage  
* Postgres for metadata  
* pgvector for early vector similarity  
* DuckDB for local analytics  
* Pandas/Polars for data processing

Polars is a good choice for larger local dataframes.

DuckDB is excellent for report queries over Parquet.

### **Jobs**

Start with:

* Python scripts  
* Makefile  
* Docker  
* Simple job table in Postgres

Then move to:

* Ray for distributed batch scoring  
* Temporal for durable workflows if needed  
* Kubernetes only when deployment complexity demands it

### **API**

Use:

* FastAPI  
* Pydantic  
* SQLAlchemy or SQLModel  
* Alembic migrations

### **Frontend Later**

Use:

* Next.js  
* Tailwind  
* Recharts or Plotly  
* TanStack Table

But do not build frontend first.

## **22\. Recommended MVP Repo Structure**

kstar/  
README.md  
pyproject.toml  
configs/  
audit.yaml  
eval.yaml  
scoring.yaml  
kstar/  
cli/  
main.py  
ingest/  
loaders.py  
normalize.py  
schemas.py  
validate.py  
store/  
postgres.py  
object\_store.py  
artifacts.py  
evals/  
runner.py  
code\_eval.py  
math\_eval.py  
metrics.py  
bootstrap.py  
leakage.py  
scoring/  
tier0.py  
tier1.py  
tier2\_grad.py  
routing.py  
explanations.py  
train/  
sft.py  
dpo.py  
lora.py  
recipes.py  
benchmark/  
baselines.py  
experiment.py  
compare.py  
reports/  
generate.py  
templates/  
attribution/  
trak\_adapter.py  
kronfluence\_adapter.py  
utils/  
logging.py  
hashing.py  
config.py  
scripts/  
run\_audit.py  
run\_benchmark.py  
tests/  
test\_schemas.py  
test\_metrics.py  
test\_routing.py

## **23\. MVP Build Sequence**

### **Step 1: Dataset Ingestion**

Build loaders for:

* JSONL  
* Parquet  
* Hugging Face datasets  
* CSV only if needed  
* Agent trace JSON

Output:

* Canonical episode objects  
* Parquet storage  
* Metadata rows in Postgres  
* Validation report

### **Step 2: Tier 0 Diagnostics**

Implement:

* Exact dedup  
* Near dedup  
* Length stats  
* Schema validation  
* Label consistency  
* Capability counts  
* Tool-call failure parsing

Output:

Dataset health report.

### **Step 3: Eval Harness**

Implement one domain first.

For code:

* Load tasks  
* Generate model output  
* Run unit tests in sandbox  
* Compute pass rate  
* Report failures  
* Bootstrap confidence intervals

Output:

Eval stability report.

### **Step 4: Baselines**

Implement:

* Full  
* Random-K  
* Dedup-only-K  
* Highest-loss-K  
* Reward/verifier-only-K  
* Tier-1 heuristic bundle

Output:

Baseline benchmark chart.

### **Step 5: Tier 1 Scoring**

Implement:

* Loss scoring  
* Confidence/margin if possible  
* Verifier pass/fail  
* Reward model score if available  
* DPO gap for preference pairs  
* Model disagreement if multiple checkpoints exist

Output:

Tier-1 ranked data.

### **Step 6: Tier 2 Gradient Similarity**

Implement thin version:

* Choose target eval failures  
* Compute gradient features for target examples  
* Compute gradient features for candidate examples  
* Project to low dimension  
* Score by similarity  
* Penalize redundancy  
* Export top-K

Output:

K\* selected subset.

### **Step 7: Training Runner**

Implement:

* SFT with LoRA  
* DPO with TRL  
* Fixed hyperparameters  
* Fixed seeds  
* Artifact logging  
* Checkpoint saving

Output:

Comparable training runs.

### **Step 8: Benchmark Report**

Generate:

* Metric table  
* Confidence intervals  
* Cost comparison  
* Data subset stats  
* Example explanations  
* Recommended next action  
* Pass/fail decision

Output:

Customer-facing audit report.

## **24\. Thin Tier-2 Implementation**

Do not implement full influence functions first.

Start with low-rank gradient features.

Practical steps:

1. Pick model checkpoint M.  
2. Pick target eval examples T.  
3. For each target example, compute gradient of loss with respect to selected parameters.  
4. For each candidate example, compute gradient of loss with respect to same parameters.  
5. Project gradients to lower dimension.  
6. Average target gradients by capability.  
7. Score candidate examples by similarity to target gradient.  
8. Remove near-duplicates.  
9. Select diverse top-K.

Parameter choice:

Do not compute gradients over all weights at first.

Use:

* Last layer  
* LoRA adapter weights  
* Selected transformer blocks  
* Output projection  
* Small random projection

Selection formula:

raw\_value(e) \= cosine(projected\_gradient(e), target\_gradient)

redundancy\_penalty(e) \= max similarity to already selected examples

final\_score(e) \= raw\_value(e) \- λ × redundancy\_penalty(e) \- μ × noise\_score(e)

Use greedy selection:

Start with empty selected set.

Repeatedly add example with highest final\_score.

This approximates value while maintaining diversity.

## **25\. Preference Pair Scoring**

For DPO data:

Each example contains:

* prompt x  
* chosen response y+  
* rejected response y-

DPO implicit reward:

r(x, y) \= β × \[ log π\_model(y | x) \- log π\_ref(y | x) \]

Reward gap:

gap \= r(x, chosen) \- r(x, rejected)

Interpretation:

* Large positive gap: model already strongly prefers chosen  
* Small positive gap: harder and potentially informative  
* Negative gap: model prefers rejected; may be valuable or mislabeled  
* Very noisy/contradictory gap: review candidate

Signals:

* dpo\_gap  
* chosen\_loss  
* rejected\_loss  
* gap\_confidence  
* label\_consistency  
* prompt\_cluster  
* response\_similarity  
* reward\_model\_disagreement

Routing:

* Small clean gap → train  
* Negative gap \+ high confidence label → train or review  
* Contradictory labels → expert review  
* Duplicate pair → delete  
* Obvious pair with high redundancy → downweight

## **26\. SFT Example Scoring**

For SFT:

Signals:

* Completion loss  
* Prompt-conditioned usefulness  
* Instruction-following difficulty  
* Output quality  
* Verifier result  
* Similarity to target eval failures  
* Redundancy cluster  
* Length/format validity  
* Human correction signal

High value:

* Model currently fails similar evals  
* Example has clean response  
* Low redundancy  
* Medium-high difficulty  
* Clear verifier success

Low value:

* Duplicate  
* Trivial  
* Bad format  
* Ambiguous target  
* Model already solves it  
* Overrepresented cluster

## **27\. Agent Trace Scoring**

For agent traces:

Signals:

* Task success/failure  
* Tool failure  
* Human intervention  
* Recovery behavior  
* Number of steps  
* Error type  
* Cost  
* Latency  
* Repeated failure cluster  
* Whether final outcome is verifiable  
* Similarity to eval failures

High-value trace types:

* Confident failure  
* Recoverable failure  
* Repeated failure pattern  
* Human corrected the agent  
* Tool misuse  
* Planning failure  
* Boundary case not in eval suite

Low-value trace types:

* Corrupted environment  
* User error  
* Duplicate failure  
* Tool outage  
* Unclear objective  
* Unverifiable outcome

Routing:

* Failed trace with clean correction → train  
* Failed trace without label → label  
* Recurring failure cluster → add to eval  
* Tool outage trace → delete or exclude  
* High-risk ambiguity → expert review

## **28\. Regression Attribution**

Regression attribution is not first.

But design for it.

Problem:

After training, eval results show:

* Code repair \+4.1%  
* Tool use \+2.3%  
* Refusal/safety \-1.5%

K\* should answer:

Which examples or clusters likely caused the safety drop?

Approach:

1. Identify regressed eval cases.  
2. Compute gradient/influence similarity between regressed eval cases and training examples.  
3. Aggregate by cluster.  
4. Compare against examples selected in the training run.  
5. Report likely culprit clusters.  
6. Recommend downweight/delete/review.

Output:

“Safety regression is most associated with 412 examples in cluster\_19. These examples contain ambiguous refusal labels and were overrepresented in the selected subset.”

Do not claim certainty.

Use language:

* likely associated  
* candidate culprit  
* highest attribution cluster  
* requires review

## **29\. Experiment Tracking**

Every run should log:

* Dataset version  
* Model checkpoint  
* Training recipe  
* Hyperparameters  
* Random seed  
* Selected subset  
* Selection method  
* Eval suite version  
* Eval results  
* Confidence intervals  
* Cost  
* Runtime  
* Git commit  
* Artifacts

Use a simple run table first.

Later integrate with:

* W\&B  
* MLflow  
* Customer’s existing tracker

But do not force customers to change tools.

## **30\. Security and Deployment**

Start simple, but design for enterprise trust.

Early audit:

* Customer can send sample data  
* Or K\* runs in customer cloud  
* Or customer strips sensitive fields

Later:

* VPC deployment  
* No raw data leaves customer environment  
* Only metadata/scores leave if allowed  
* Customer-managed object store  
* Customer-managed model weights  
* Role-based access  
* Audit logs  
* Encryption at rest and in transit

Important contradiction:

VPC-first limits cross-customer learning.

Resolution:

Start with customer-specific learning.

Do not depend on a global data flywheel early.

Later explore:

* Content hashes  
* Aggregated stats  
* Opt-in anonymized metadata  
* Capability-level signals  
* Privacy-preserving telemetry

## **31\. Technical Moat**

Weak moat:

“We have a better scoring algorithm.”

Strong moat:

* Trusted eval integration  
* Repeatable benchmark harness  
* Training-loop integration  
* Customer-specific outcome memory  
* Regression attribution history  
* Routing workflow  
* Dataset-action-eval-delta logs

The proprietary dataset:

Example features → Action → Training recipe → Eval delta

This is what compounds.

But test half-life.

If scores decay too quickly across checkpoints, the moat is weaker.

## **32\. Score Half-Life Test**

This is critical.

Question:

Does a score that works for checkpoint N still help at checkpoint N+1?

Experiment:

1. Score dataset using checkpoint C1.  
2. Select top-K.  
3. Train/evaluate from C1.  
4. Move to checkpoint C2.  
5. Reuse C1-selected data.  
6. Compare against re-scored C2-selected data.  
7. Compare both against cheap baselines.

Outcomes:

Good:

C1 scores still partially transfer to C2.

Great:

C2 re-scoring improves further, but C1 scores are not useless.

Bad:

Scores collapse completely after one checkpoint.

If bad:

K\* may still be useful, but as a per-run service, not a compounding data moat.

## **33\. Baseline Philosophy**

The technical founder must be intellectually honest.

Do not beat weak baselines.

Real baselines:

* Random  
* Dedup  
* Highest loss  
* Reward score  
* Verifier fail  
* Model uncertainty  
* Human failure tag  
* Recency  
* Cluster-balanced sampling  
* Best hand-written heuristic bundle

If K\* cannot beat these, pause.

Beating random-K is not enough.

## **34\. Tech Stack Evaluation Matrix**

### **Python vs Go/Rust**

Use Python.

Reason:

ML velocity matters more than backend elegance.

Use Go/Rust only if:

* API performance becomes bottleneck  
* Customer deploy requires static binaries  
* Data processing bottleneck cannot be solved with Python/Ray/Polars

### **Postgres \+ pgvector vs Dedicated Vector DB**

Start with Postgres \+ pgvector.

Reason:

* Simpler  
* Fewer moving parts  
* Easier metadata joins  
* Good enough for MVP

Move to Qdrant/Weaviate/Milvus only if:

* Vector scale gets too large  
* Filtering becomes painful  
* ANN performance is bottleneck  
* Multi-tenant vector workloads become core

### **DuckDB vs Spark**

Start with DuckDB.

Reason:

* Great local analytics  
* Works directly over Parquet  
* Simple for audits

Use Spark only if:

* Datasets become huge  
* Customers already use Spark  
* Need distributed ETL inside enterprise environment

### **Ray vs Celery**

Start with scripts/Celery if simple.

Use Ray when:

* Need distributed batch scoring  
* Need GPU parallelism  
* Need many forward passes  
* Need scalable data processing

### **FastAPI vs Django**

Use FastAPI.

Reason:

* Simple APIs  
* Python-native ML service  
* Pydantic schemas  
* Good for internal \+ external API

### **vLLM vs Raw Transformers Generation**

Use raw Transformers for simple scoring/training.

Use vLLM for:

* High-throughput generation  
* Batch eval generation  
* Serving local models  
* OpenAI-compatible inference API

### **LoRA vs Full Fine-Tune**

Use LoRA first.

Reason:

* Cheaper  
* Faster  
* Easier for many benchmark arms  
* Good enough for signal testing

Use full fine-tuning only if required by customer or benchmark.

## **35\. Build vs Wrap**

Wrap existing tools where possible.

Wrap:

* lm-evaluation-harness  
* TRL  
* Hugging Face datasets  
* vLLM  
* LESS ideas / repo patterns  
* Kronfluence  
* TRAK  
* W\&B/MLflow integrations later

Own:

* Canonical episode schema  
* Dataset health report  
* Eval-to-data-action workflow  
* Routing engine  
* Benchmark harness  
* Customer report  
* Outcome feedback loop  
* Product UX  
* Integration glue

Do not reinvent attribution math unless forced.

Productize the workflow.

## **36\. First 30-Day Technical Plan**

### **Week 1: Eval \+ Dataset Foundation**

Build:

* Canonical episode schema  
* JSONL/Parquet loader  
* Dataset health report  
* One code eval harness  
* Bootstrap confidence intervals  
* Leakage checks

Output:

A stable eval and data diagnostics report.

### **Week 2: Baselines**

Build:

* Random-K  
* Dedup-only-K  
* Highest-loss-K  
* Verifier-only-K  
* Tier-1 heuristic bundle  
* Training/eval runner

Output:

Full baseline table.

### **Week 3: K\* Thin T2**

Build:

* Gradient feature extraction  
* Target eval failure gradients  
* Candidate gradient scoring  
* Redundancy-aware top-K  
* Explanation generation

Output:

K\* selected subset vs all baselines.

### **Week 4: Audit Report**

Build:

* HTML/Markdown report generator  
* Charts  
* ROI estimate  
* Example recommendations  
* Pass/fail decision  
* Customer-facing artifact

Output:

One report strong enough to show a design partner.

## **37\. 90-Day Technical Roadmap**

### **Days 1–30**

Goal:

Prove or kill the technical thesis.

Deliverables:

* Code eval harness  
* Dataset health report  
* Hard baselines  
* Thin K\* gradient selector  
* First audit report

### **Days 31–60**

Goal:

Repeat on real design partner data.

Deliverables:

* Better schema adapters  
* Agent trace support  
* DPO pair support  
* Report automation  
* Basic CLI  
* Better eval tracking  
* Run comparison store

### **Days 61–90**

Goal:

Turn repeated audit workflow into product skeleton.

Deliverables:

* CLI usable by technical teams  
* Basic API  
* Dataset registry  
* Eval registry  
* Artifact store  
* Routing engine  
* JSONL export for selected data  
* Early VPC/on-prem plan  
* 2–3 completed audits

## **38\. Testing Strategy**

Unit tests:

* Schema validation  
* Dedup logic  
* Metric calculations  
* Bootstrap CI  
* Routing rules  
* Leakage detection  
* Score normalization

Integration tests:

* Ingest dataset  
* Run Tier 0 report  
* Run eval  
* Score examples  
* Export top-K  
* Train small model  
* Evaluate result  
* Generate report

Regression tests:

* Same data \+ same seed \= same selected subset  
* Same eval \+ same model \= same score within tolerance  
* Leakage detector catches known duplicates  
* Report numbers match raw artifacts

## **39\. Report Template**

Each audit report should include:

1. Executive Summary  
   What we found and what to do next.  
2. Dataset Health  
   Duplicates, noise, capability distribution, invalid data.  
3. Eval Stability  
   Metric, confidence intervals, seed variance.  
4. Baseline Comparison  
   Full vs random vs dedup vs loss vs reward vs K\*.  
5. Recommended Data Actions  
   Train, label, delete, add to eval, review.  
6. Example Explanations  
   Why specific examples were selected.  
7. Regression Risks  
   Clusters likely to cause harm.  
8. ROI Estimate  
   Labeling dollars, training cost, engineering time.  
9. Next Training Run Recommendation  
   Exactly what the customer should do next.  
10. Technical Appendix  
    Methods, hyperparameters, seeds, limitations.

## **40\. Technical Risks**

### **Risk 1: Cheap Baselines Win**

This is the biggest risk.

Response:

Test immediately.

Do not hide from it.

### **Risk 2: Eval Noise**

If evals are unstable, data selection cannot be trusted.

Response:

Make confidence intervals and eval stability core.

### **Risk 3: Score Half-Life**

Scores may decay quickly across checkpoints.

Response:

Test checkpoint transfer early.

### **Risk 4: Data Access**

Customers may not share data or weights.

Response:

Support local/VPC runs early enough, but do not overbuild before demand.

### **Risk 5: Expensive Gradients**

Gradient scoring may be too slow.

Response:

Use Tier 0/Tier 1 filtering first, then run Tier 2 only on candidates.

### **Risk 6: Attribution Overclaims**

Influence is approximate.

Response:

Use careful language. Attribute clusters, not absolute truth.

### **Risk 7: Product Becomes Consulting**

Every customer may need custom evals.

Response:

Only productize repeated patterns.

## **41\. Technical Principles**

1. Eval before scorer.  
   No trusted eval, no trusted score.  
2. Hard baselines or it does not count.  
   Random-K is not enough.  
3. Explain every score.  
   No black boxes.  
4. Route, do not just rank.  
   Actions matter more than numbers.  
5. Cheap before expensive.  
   Tier 0 and Tier 1 first. Tier 2 only where it matters.  
6. Be honest about uncertainty.  
   Always show confidence intervals and limitations.  
7. Design around real training loops.  
   If output cannot change the next training run, it is not useful.  
8. Build reports before dashboards.  
   The first customer artifact is proof, not UI.  
9. Measure half-life.  
   Data value may decay.  
10. Own the loop.  
    The moat is example → action → eval delta.

## **42\. What Technical People Need To Build First**

Build this first:

* Canonical episode schema  
* Dataset health report  
* Code eval harness  
* Bootstrap confidence intervals  
* Hard baseline runner  
* Tier 0/Tier 1 scoring  
* Thin Tier 2 gradient selector  
* LoRA SFT/DPO training runner  
* Benchmark comparison table  
* Audit report generator

Do not build first:

* Full SaaS dashboard  
* Marketplace  
* Full VPC system  
* Complex Kubernetes deployment  
* Heavy Tier 3 attribution  
* Cross-customer meta-scorer  
* Robotics extension  
* Overbuilt API  
* Branding-heavy product

## **43\. Final Technical Plan**

The technical team should build K\* in this order:

1. Prove eval stability.  
2. Prove hard baselines.  
3. Prove K\* beats hard baselines.  
4. Prove result survives noise.  
5. Prove selected data changes the next training run.  
6. Prove score transfers one checkpoint forward.  
7. Repeat on design partner data.  
8. Turn the repeated workflow into CLI/API.  
9. Add routing and attribution.  
10. Build the dashboard only after users trust the workflow.

**The company only works if the technical team can prove:**

**Given this model and this eval, K\* knows what data action to take next better than cheap heuristics.**

If yes, K\* can become the post-training data decision layer.

If no, pivot early.

# The Product

# Technical Feasibility

# Differentiation

# Moat

# Go-To-Market

