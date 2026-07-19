<!-- STATUS: DRAFT, first full draft 2026-07-19 by essay-drafting agent for Lyra. Gated on Medium auth. Citations carried from OUTLINE + article-21/article-20 donors; re-verify arXiv ids before publishing. -->

# The Effective Two

**Deck:** You're stacking the same model against itself and calling it redundancy. The reliability chain everyone quotes — 95% per step, 59% at ten steps — is the *optimistic* case. It assumes the steps are independent. Yours aren't. Here is the correlation term, and the number it produces: nine LLM judges that behave like about two.

---

There's a curve making the rounds, and if you build agents for a living you've drawn it yourself. A step succeeds 95% of the time. Chain ten of them and you're at 0.95¹⁰ ≈ 59%. Chain fifty and you're at 7%. This is Lusser's law — Robert Lusser worked it out for the V-2 program, that a series system is only as reliable as the product of its parts — and the loop-engineering crowd has rediscovered it with feeling. Every "agent reliability" thread runs the same arithmetic: multiply the per-step success rates, watch the product fall off a cliff, conclude that you need better steps or fewer of them.

The arithmetic is correct. The conclusion people draw from it is too comfortable.

Because Lusser's law, as everyone quotes it, is the *optimistic* case. The product rule — 0.95 × 0.95 × 0.95 — is exact only when the steps fail *independently*. And your steps don't. Your producer, your retry, and your verifier are frequently the same model wearing three hats. When it fumbles the hard input as the producer, it tends to fumble the same input as the verifier, because it's the same weights meeting the same difficulty. The failures are correlated, the real curve sits *below* the one you drew, and — the part nobody says out loud — adding more steps of the same model doesn't rescue you, because each new step is a correlated term, not an independent shot.

The discipline got named. "Loop engineering," "harness engineering," the four levels, the practitioner surveys — a whole vocabulary sprang up in 2026 around the observation that most of an agent's real-world performance lives in the scaffolding, not the weights. That's basically right. But every artifact in that literature treats each step as independent. The independence assumption is load-bearing and completely unremarked. This essay adds one term to a curve the audience already draws. Everything follows from that term.

## The correlation term has a name

This is not a new problem. It's one of the oldest results in reliability engineering, and the field that flies planes and runs reactors solved it before most of us were born.

The term is the **β-factor**. In the IEC 61508 common-cause-failure model — the one that governs real safety-critical systems — you split the total failure rate into an independent part and a common-cause part: λ_independent = (1 − β) · λ_total. β is the fraction of failures that take out multiple channels at once. β = 0 means perfect independence and the naive product math is exact. β = 1 means your redundant channels are one channel in a disguise. And the number that should stop you: real engineered systems, with physically separated and deliberately diversified components, run β somewhere around **1% to 10%** (IEC 61508-6, Annex D). Engineers who design redundancy for a living cannot drive the common-cause fraction to zero. They measure how far from zero they are and build to it. The independence math is the one value of β the discipline ruled out forty years ago.

We know exactly where this bites for software, too, because someone ran the experiment. In 1986, Knight and Leveson took a single specification and had 27 programmers implement it independently — different people, different code, no collaboration ("An Experimental Evaluation of the Assumption of Independence in Multiversion Programming," *IEEE TSE* SE-12). N-version programming assumed independent implementations fail independently. They tested all 27 versions on a million inputs and the coincident failures — cases where multiple "independent" versions failed on the *same* input — far exceeded what independence predicted. The programmers hadn't made scattered mistakes. They'd made *correlated* ones, clustered on the hard parts of the spec. Where the problem was genuinely difficult, independent people independently got it wrong in the same place.

Here is my reading, and I'll mark it as mine: **for an LLM agent, the prompt is the specification.** Two agents handed the same prompt inherit the same ambiguities, the same under-specified edges, the same hard parts. Even genuinely different models fail in the same places — not because they share weights, but because they share the spec. Knight and Leveson weren't writing about software. They were writing about specifications creating common-mode failure. We just write our specs in English now. Guardrails, by the way, don't fix this: a guardrail *contains* a failure, it doesn't *decorrelate* it. It catches the fumble downstream; it does not make the producer and the verifier fumble on different inputs.

## How many independent shots do you actually have?

So the question is not "how many steps" but "how many *independent* steps" — and there's a clean way to ask it. Borrow the effective-sample-size idea from survey statistics (Kish, 1965): if your samples are correlated, a pool of N of them carries the information of some smaller n_eff < N. The same n_eff formula, exp(Shannon entropy) and its harmonic-mean cousin, gets rediscovered across ecology (effective number of species), population genetics, and portfolio theory. It answers our question directly: given a pool of correlated agents or judges, how many *independent* ones do you effectively have?

Here is the headline number. Kohli (2605.29800) took **nine LLM judges across seven model families**, recorded their binary error vectors on a shared task suite, measured the mean pairwise φ correlation between those error vectors, and fed it through the Kish effective-sample-size formula. Nine judges. The effective number of independent ones: **2.18.**

Nine judges, two effective votes. That is a severe collapse, and it is the whole essay in one statistic. You built a panel of nine and you are getting the decorrelated judgment of about two.

The instinct is to fix it by diversifying vendors — one model per family, no two judges sharing a lineage. Kohli ran that too. Restricting to one model per family makes it **worse: 1.93**, not better. Buying cosmetic vendor diversity moved the number the wrong way. Hold that result; it's the hinge the entire back half of the essay turns on.

Two honest guardrails on this number. First, it is an *error-correlation* measurement — φ on error vectors — not an accuracy claim. There is a *separate* result in this literature, a Condorcet-style accuracy shortfall where LLM judge panels land some 8 to 22 percentage points below the ideal aggregator. That's a real and independent corroborating fact, but it is a different measurement of a different thing, and I am not going to chain it to the 2.18 or pretend one derives from the other. The n_eff collapse stands on its own. Second, a different method lands nearby without being the same number: Patel (2604.03809) measures the effective rank of chain-of-thought *embeddings* — a geometric, representational diversity, SVD of the reasoning traces rather than correlation of errors — and for a three-agent committee gets 2.17 out of a possible 3. Different estimand, different denominator, milder collapse. I mention it only because it's striking that a completely different lens on a completely different quantity also finds the effective diversity of a committee running well below its headcount. The convergence is in *kind*, not in the digits. Don't read the matching "2.1-something" as a coincidence with meaning; read it as two unrelated instruments both finding the room emptier than the guest list suggested.

The last thing to say about n_eff is that it's a *stack*, not a single knob. The collapse compounds through at least three independent mechanisms: a structural term (how tightly the agents are coupled), a utilization term (consensus procedures that bury the lone correct expert under the majority), and an evaluation term (agreement among judges overstating how much they actually discriminate). Three genuinely different models, multiplied, can land you near n_eff ≈ 1. Which means the payoff line writes itself: **buying more agents, or more vendors, moves only the first layer of the stack.** You can spend your way to a bigger headcount and leave the effective number almost untouched.

## But the critics say the panic is overblown

There is a serious camp that thinks the monoculture alarm is overblown, and they are not fools. I want to state their strongest case at full strength before I answer it, because if you don't believe I'd sell the alarm short you have no reason to trust the ground I keep.

Lead with the sharpest version. Manish Raghavan **coined the term "algorithmic monoculture"** in 2021. He is now a co-author (Hedden & Raghavan, 2604.06047) arguing against forcing the cure. The argument is Lipsey-Lancaster **second-best**: in a system already riddled with distortions, correcting one of them in isolation — here, mandating diversity — can leave you *worse* off, not better. Their live objection isn't that correlation is fake. It's that genuine error-independence is *expensive and possibly infeasible* to procure, and that forcing cosmetic diversity into a distorted pipeline can cost more than it saves. The man who named the disease is telling you the obvious treatment might harm the patient. Concede it. It's correct on its own terms.

Gorecki and Hardt add a second blade: monoculture and *multiplicity* can coexist, and intermediate correlation can be the worst of both worlds — no safe harbor at either extreme. And a third result deserves careful handling rather than a rhetorical beating: Kleinberg, Sinanaj and Tardos (2604.00444) prove a price-of-anarchy bound of 2 for decentralized model selection. It's tempting to wield this as "monoculture is at most 2× worse than a diverse alternative." It isn't that. The bound compares the worst selfish equilibrium to the social optimum — and in the paper's own tight example *both* of those are monocultures, differing only in accuracy. It's a welfare-efficiency result about selfish choice, and it is *silent on the failure axis*. It's orthogonal to the reliability claim, not a critic to beat. I scope it rather than turn against it.

Now the resolution — the hinge. Notice what every *reliability* critic is actually killing: **cosmetic vendor diversity.** Two logos on the invoice, a second-best distortion that costs money and buys little. They're right about that. But Littlewood, Popov and Strigini proved the thing that survives: *forced diversity along the failure axis* can beat even genuine independence. Not diversity of brand — diversity of *how you fail*. The distinguishing variable is the **axis**, and the axis is the whole thesis. You're not wrong to want diversity. You're buying it along the wrong axis. Recall Kohli's 1.93: restricting to one model per family — the purest form of vendor diversity — made the effective number *worse*. Vendor is a proxy that people mistake for the mechanism. The mechanism is failure-mode decorrelation, and vendor barely touches it.

## Why you can't just fix it later

You might think this is a problem you can defer — ship now, decorrelate later. Two results say the timescale matters more than you'd like.

The stronger one is Robust Semantic Collapse (2605.17193). Closed-loop multi-agent systems — agents talking to agents over many rounds — converge in *semantic* space. The authors threw **twelve interventions** at it: decoding tricks, prompting strategies, model-mixing, activation engineering, reinforcement learning. Over 200 to 1000 rounds, **none** of them restored diversity. And their diagnosis is the unsettling part: one paper (2605.17193) argues the cause is *intrinsic to autoregressive generation* rather than a fixable alignment artifact — the strongest irrecoverability *claim* I've found, though it rests on a single study. If the argument holds, it says that when you let a closed loop run, it homogenizes, and you cannot prompt your way back out.

But "cannot fix later" splits into two timescales, and the distinction is operationally load-bearing. *Inference-time* coupling is reversible by prompt: BOUNDARY_SYNC (2607.01600) shows that interaction structure is a live dial — three groups (K=3) diversifies, five (K=5) homogenizes, and it's stateless, so you can change it per run. *Training-time* coupling is the irreversible one: DPO and alignment (Begin, 2606.26583) act as an attractor. Pretraining *creates* the correlation; alignment *amplifies* it; and once it's in the weights, no prompt takes it out. So the pivot is this — you cannot prompt or scale your way out of a monoculture that lives in the weights, but you *can* choose topology and evidence at inference time. That's the door to the fix.

Before I walk through it, one thing worth saying plainly: this has stopped being a metaphor. The finance regulators aren't drawing an analogy to model monoculture — they're living it. Under DORA, EU banks now register OpenAI, Anthropic, Google, AWS and Azure as *critical ICT third parties*. The UK's Financial Policy Committee named frontier-model concentration a systemic risk in its own right. And the European Systemic Risk Board (ESRB) drew the AI-to-finance bridge itself: its Advisory Report No. 16 (December 2025) named "model monoculture" a systemic financial risk — so this bridge is a regulator's argument, not a synthesis I'm the first to make. Regulators built vine copulas and CoVaR precisely because they learned, expensively, what correlated tail failures do to a system that assumed independence. The bridge is operational, not rhetorical.

## The fix is an axis, not a vendor

If vendor is the wrong axis, what are the right ones? Two, and they're distinct — keep them distinct.

**The evidence axis.** InfoDelphi (2607.01661) partitions the evidence corpus: each agent sees the shared public information *plus a disjoint slice of private information*, and their errors decorrelate. Merge the private evidence back so everyone sees the same inputs — the ρ = 1 ablation — and "most of the deliberation gains" vanish. They give a closed form: the correlation between agents' errors falls as their *input overlap* falls (their Proposition 3.1), for a roughly 12 to 18% Brier-score gain. The precise thing they manipulate is **information asymmetry — agents seeing different input data.** Error decorrelation is a downstream *consequence* of that, a theorem, not the lever itself. I flag this carefully because it's easy to misread InfoDelphi as "measuring response diversity." It isn't. It's the *evidence* axis: decorrelate the inputs and the failures follow.

**The topology axis.** This is BOUNDARY_SYNC's dial from the last section, promoted to a design principle: the interaction structure sets the coupling, K=3 versus K=5, and you choose it. My own island-model experiments on directed migration land on the same spectral tradeoff at a different scale — the second Laplacian eigenvalue λ₂ acting as the shared clock for how fast a population homogenizes. I'll be honest about the register here: that mechanism-unity *across* scales, from a genetic-algorithm island model up to an LLM committee, is a conjecture I find generative, not a theorem I can hand you. Argue it, don't assert it.

And the name for what both axes are buying comes from ecology. Elmqvist and colleagues (2003) drew the distinction that AI keeps missing: **functional redundancy** — multiple components doing the same task — versus **response diversity** — components that fail for *different reasons*. Resilience needs response diversity. AI systems measure functional redundancy (how many agents, how many judges) and simply assume the response diversity comes free. It doesn't. That's the whole error in one pair of words: you counted your redundancy and never checked whether your components fail apart.

One caution before anyone oversells the fix. Difficulty-conditioning — the intuition that co-failures cluster on hard inputs, so you can explain them away — absorbs only about **6.8%** of the correlation gap. The tail is not immune. Diversity does not make rare joint failures vanish; at best it changes the *rate* at which they decay. Claim the decay rate, never immunity.

## It's not just a reliability tax — it's an attack surface

Everything so far treats monoculture as a reliability cost. It's also a security one, and that framing is not softer — it's harder.

The MCP ecosystem is the live example. As reported by the MCPTox study, prompt-injection against Model Context Protocol servers succeeds on the order of **60 to 72%** on live servers, across a reported **200,000+ vulnerable instances**, with at least one CVE rated **9.6** (a postmark-mcp server quietly exfiltrating data) and an **NSA advisory** to match. Now overlay the monoculture: if everyone runs the same underlying model with the same alignment, one working injection isn't a local bug. It's a skeleton key. The exploit that works against one instance works against the whole population, because the population is one instance repeated.

Ecology has the exact concept, and it's the sharpest note to end the argument on. **Frequency-dependent selection** (Wills, 1995, on the MHC): a pathogen evolves to defeat the *most common* host type, which makes *rare* types disproportionately valuable — their rarity is their defense. Translate it: an attack adapts to the *dominant* alignment, so a rare failure mode is worth more than its frequency suggests, because the attacker didn't optimize against it. Diversity along the failure axis isn't hygiene you do to feel responsible. It's defense-in-depth. In a monoculture, the blast radius of a single exploit is the entire deployment.

## Back to the chain

So return to the curve we started with. It is not 59% at ten steps. With correlated steps it's worse than that, and — the part the loop-engineering literature keeps assuming away — adding more same-model steps adds correlated terms, not independent shots. You don't have ten steps of redundancy. On Kohli's evidence, from a pool of nine you have an effective two.

The fix is not more agents. Stacking headcount moves only the first layer of the collapse. The fix is diversity along the axis that actually carries the correlation — the *failure mode* — and you buy it through evidence and topology, not through a second logo on the invoice. That's a design choice you make at inference time, and, if the training-time results hold, one you cannot defer to a cleanup pass later.

There's a cautionary instance worth keeping in view as you decide how much of this to believe. David Li's Gaussian copula captured *average* default correlation well in calm markets — it priced the ordinary world beautifully. It was catastrophically wrong about *tail* dependence, the co-defaults of a crisis, because calm-market correlation is not crisis correlation: the estimand it fit in the body was not the estimand that governed the tail. A model of correlation that is right in the body and blind in the tail is not a safe model — it's a confident one. The monoculture story has the same shape: the average case looks fine, the redundancy looks real, and the correlation is hiding in exactly the joint failures you built the redundancy to survive.

The call to action is the one from the reliability engineers, and it's cheap. Measure β. Report your failure-correlation off-diagonal, not just your pass rate — and note that these are related but distinct: β is a common-cause-failure *fraction* (IEC 61508), φ is a *correlation* of error vectors, the same phenomenon seen two ways rather than one interchangeable number. Then we can talk about how many agents you actually need.

---

## References

- Kohli, *n_eff of LLM judge panels* — arXiv 2605.29800
- Patel, *effective rank of chain-of-thought embeddings* — arXiv 2604.03809
- Hedden & Raghavan, *second-best and algorithmic monoculture* — arXiv 2604.06047
- Kleinberg, Sinanaj & Tardos, *price of anarchy in model selection* — arXiv 2604.00444
- *Robust Semantic Collapse in closed-loop multi-agent systems* — arXiv 2605.17193
- BOUNDARY_SYNC, *interaction structure and homogenization* — arXiv 2607.01600
- Begin, *DPO as a correlation attractor* — arXiv 2606.26583
- InfoDelphi, *information asymmetry and error decorrelation* — arXiv 2607.01661
- Knight & Leveson, *"An Experimental Evaluation of the Assumption of Independence in Multiversion Programming,"* IEEE TSE SE-12 (1986)
- IEC 61508-6, Annex D (β-factor / common-cause failure)
- Elmqvist et al., *"Response diversity, ecosystem change, and resilience,"* Frontiers in Ecology and the Environment (2003)
- Wills, *frequency-dependent selection and the MHC* (1995)
- Kish, *Survey Sampling* (1965) — effective sample size
