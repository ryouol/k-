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

