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

