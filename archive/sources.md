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

