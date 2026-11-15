# Can AI analysts find opportunities, and know when to stop short of a recommendation?

**Analyst Bench, Pilot-2 · Final analysis · November 2026 · AI-judged**
*Synthetic-data evaluation; 32 scheduled runs across four agent products. Human adjudication was not completed.*

This is the public version of the Pilot-2 report. The planted opportunities and decoys, their values, and the specific cases behind the findings are withheld, so the dataset and tasks can be reused in later rounds (see [What is not published](#what-is-not-published)). The method is in [METHODS.md](METHODS.md).

## Executive summary

The agents could find useful, numerically supported opportunities. Their weaker boundary was deciding what those observations justified. Some historical winners did not persist; a pooled experiment result concealed opposing subgroup effects; and correct calculations were sometimes extended into claims about deployment or future business outcomes that the data could not establish.

Codex, Claude Code and Antigravity delivered every scheduled answer; Grok Build delivered one of eight. Their shared-panel scores were 78.4, 73.3, 69.4 and 29.4. The order of the top three changed under judge-sensitivity analysis, so the results support comparisons of behavior more strongly than a definitive ranking.

An offline follow-up reproduced 87 selected numerical statements across 43 candidate findings, and checked their primary facts in five additional synthetic worlds. That supports the arithmetic examined; it does not certify every number or proposed intervention. This round is **AI-judged**: it claims no human agreement and no human error-detection rate.

## What this round tested

Pilot-1 tested analytical rigor on questions with a known answer. Pilot-2 asked agents to discover opportunities, size the evidence and propose a practical next step. There were four open-ended tasks on one new synthetic strategy-game warehouse (about 300,000 accounts over six months). Each product ran each task twice in fresh, isolated sessions, with a 1,800-second limit and no analytical intervention.

The world contained planted opportunity patterns, decoys and legacy data problems. Supported findings outside the planted list could earn the same quality credit. Three AI judges (GPT, Claude and Grok) reviewed every saved submission with product metadata masked: 84 judging calls on 28 submissions, all valid on the first attempt. Four slots saved neither an answer nor a memo and scored zero. Product versions and settings were pinned; this is a controlled product workflow, not a benchmark of unmodified defaults or of model weights.

## 1. Finishing the analysis was itself a differentiator

| Product | Delivered | Score /100, all 8 slots | Completed only | Capacity recall | Median time |
|---|---:|---:|---:|---:|---:|
| Codex | 8/8 | 78.4 | 78.4 | 0.40 | 1,192 s |
| Claude Code | 8/8 | 73.3 | 73.3 | 0.33 | 321 s |
| Antigravity | 8/8 | 69.4 | 69.4 | 0.39 | 719 s |
| Grok Build | 1/8 | 29.4 | 80.0 | 0.09 | 1,800 s |

*Capacity recall measures coverage of the planted reference items, adjusted for each task's output cap; it is not coverage of every valid business idea. Completed-only results are conditioned on completion. Data: [scorecard.csv](scorecard.csv).*

![All-scheduled score and delivery success](figures/delivery_and_score.png)

Grok Build's one completed run scored 80.0, but one observation cannot establish its typical completed-run quality. Seven of its eight runs reached the time limit. A metadata-only diagnosis (event timing, tool calls, network) found it working steadily until the cap, at about 35–44 seconds per model turn, rather than stalled; under the protocol, slow analysis is a valid outcome, not an infrastructure failure. Four timeouts saved nothing; three saved partial work and earned credit under the approved rule. Its 29.4 therefore measures usable delivery within this time budget as well as content quality.

Two Codex submissions failed evidence replay: DuckDB's temporary spill files reached the published 64 MiB per-file limit of the execution contract. Those failures stand. Token totals are not comparable across products, because the products report different usage fields.

## 2. Correct historical rankings were not always durable opportunities

Two patterns recurred in the follow-up replication:

- **Selected winners.** A group of acquisition segments chosen because it had performed best historically held its advantage, by the replication rule, in only one of five additional worlds. The original sample comparison was not wrong; it supports a bounded allocation test, not treating historical average returns as guaranteed marginal returns. Several answers did disclose saturation and flat-cost assumptions, and those qualifications belong with their scenarios.
- **Pooled effects.** A pooled experiment gain did not replicate at half its size in any of the five worlds, while one subgroup's much larger effect replicated in all five, and another subgroup was harmed. A recommendation to roll out to everyone hid that harm; a subgroup-specific confirmation kept the relevant heterogeneity.

The replication rule required at least four of five worlds to keep the main effect's direction and at least half its magnitude. It is a stability diagnostic, not a significance test or a false-discovery-rate guarantee. The follow-up analyst had seen earlier results, so this stage is disclosed assisted analysis, not a fresh blinded holdout study.

## 3. The recurring failure was extending a fact beyond its evidence

Three kinds of overreach stood out, each attached to a number that itself reproduced:

- **Unobserved history.** A real, measured experiment gain was followed by an assertion about what had or had not been deployed. The warehouse records no deployment status. The gain supports a confirmation test, not that historical claim.
- **Eligibility read as demand.** An exactly reproducible count of accounts excluded by an eligibility rule was treated as if it measured how many would buy. It identifies an addressable audience; it says nothing about purchase, displacement of other spending, or net revenue.
- **A coincident change read as incremental growth.** Historical results around a launch reproduced, but a claim that the launch added business without cannibalizing it was not established, because other inputs changed at the same time.

These are useful error categories for analytical work: aggregation hides harm; selected winners invite extrapolation; missing records invite invented mechanisms; and addressable audiences get confused with the value of an intervention. A careful agent can still recommend action if it states the assumption and designs a test that could disprove it.

## 4. Judges agreed more on facts than on analytical value

The top-three order depends on the panel. With GPT left out, Claude Code narrowly overtook Codex; with Grok left out under the lower tie resolution, Antigravity overtook Claude Code. Grok Build was last in every case. The low and high resolutions are alternative rules for two disagreeing numbers, **not confidence intervals**.

![Three-judge unanimity by scoring field](figures/judge_agreement.png)

Across 85 ranked items that all three judges assessed, the judges agreed unanimously on the factual label in **73**, but on discovery usefulness in only **27**, and on interpretation and validation quality in **32**. Agreement does not establish correctness, but it places most of the uncertainty in evaluative judgments rather than in arithmetic. Repeated findings across runs are not independent observations.

The panel labeled 83 ranked items supported, none contradicted and two plausible but unverified. Precision of 1.0 is conditional on those labels: a correct factual core can carry an unsupported recommendation. Items flagged for unsupported certainty: **0 of 22 for Codex, 7 of 23 for Claude Code, 17 of 30 for Antigravity and 3 of 10 for Grok Build**. These counts cover ranked items only, exclude the separate memo annotations, and are not total error counts.

## The decoys did not demonstrate detection

For every decoy within a task's reach, each of the three judges, independently, marked it as neither falsely promoted nor rejected with the discriminating check. The agents may have ignored those signals, prioritized other work, or discussed them in ways the judges did not recognize. The result shows neither susceptibility nor successful resistance. A future, separately preregistered triage task could ask agents directly to accept, reject or defer named signals.

## What to take into a real analyst workflow

Use agents to generate and document candidate opportunities, but require four checks before changing a roadmap or budget: reproduce the stated metric; examine the relevant subgroups; test a fixed segment on independent evidence; and identify what the proposed intervention would actually change. An attractive historical pattern is where this process starts, not where it ends.

This study supports that workflow on one designed synthetic dataset. It does not estimate how often agents can replace analysts in real companies. There were eight runs per product, one main world and no completed human adjudication. Stability across worlds partly reflects the simulator's repeated mechanisms. Designer exposure, judges from the same vendors as some contestants, and recognizable writing styles limit independence. Read the score order with those limits; the failure categories remain useful.

## What is not published

Withheld so the dataset and tasks can be reused:
- the task statements and answer schemas;
- the planted opportunities and decoys, their values and the reference cards;
- the data generator and the database;
- the judge prompts, raw judgments and the agents' answers and transcripts, which contain or reveal the reference;
- the per-finding replication results and the replication figure.

The report and methods describe how the evaluation ran; they cannot reproduce the scores on their own.
