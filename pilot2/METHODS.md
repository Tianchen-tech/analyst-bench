# Pilot-2 methods and interpretation notes

Public version. Task contents, planted items, reference values and per-task parameters are withheld (see [REPORT.md](REPORT.md#what-is-not-published)).

## Study design

Four products × four tasks × two independent fresh sessions = 32 scheduled slots. All products used the same frozen synthetic database and task contracts, with a 1,800-second cap, and high reasoning effort was requested. The schedule was seeded and balanced: every product ran in every position twice, and repetition 1 of every task came before repetition 2. Each slot started from a fresh directory holding only the task statement, the answer schema and a read-only database copy, under a macOS sandbox with an allowlist network proxy to the product's own inference service, with web search turned off wherever the product allows it.

No analytical intervention and no run retry was recorded, and no infrastructure outcome occurred; no external-access attempt was recorded in the run records. These statements describe the recorded controls, not perfect detection of every possible external action.

The main world is a six-month synthetic strategy-game warehouse of about 300,000 accounts with eight public tables. Planted opportunities and decoys coexist with legacy data defects. All formal collection finished before any judging. The round evaluates a controlled configuration of each agent product, not isolated model weights or equal reasoning compute across vendors.

**Collection integrity.** Every product's executable hash, version, model and settings were bound in a run bundle after a preflight on toy tasks, and checked before and after every slot. A first collection attempt was aborted after two slots, when a desktop-app update changed one product's CLI version; those two slots are void, were never opened or scored, and collection restarted from slot 1 on a pinned copy of the CLI.

## Product configurations

| Product | Requested model | Recorded CLI version |
|---|---|---|
| Antigravity | gemini-4-hydrogen-high | 1.5.9 |
| Claude Code | claude-opus-5-5 | 2.1.289 (Claude Code) |
| Codex | gpt-6.1-sol | codex-cli 0.169.0-alpha.11.1 |
| Grok Build | grok-4.7 | grok 1.0.40 (eb1a2256660d) [stable] |

Models were recorded from settings and from session or transcript evidence. Providers do not expose effort equivalently, so "high" is not claimed to mean the same computation on each product. Version labels describe this run, not current product capabilities.

## Quality, recall and reliability

For the first K distinct ranked items of a submission, item quality is `q = 10d + 10e + 10v`, with d ∈ [0, 4] (discovery), e ∈ [0, 2] (evidence and sizing) and v ∈ [0, 2] (interpretation and validation). Only the best B item qualities count: `primary = (sum of the top B q) / B + prioritization`, where prioritization (0–20) scores four checks of the recommended order. K and B are set per task and are withheld. Supported ideas outside the reference earn the same quality credit.

Capacity recall is the unique reference credit divided by min(K, number of eligible reference items), capped at 1. It is not the fraction of all true opportunities found. "Novel" means outside the task's reference list, not necessarily a new mechanism. Duplicate ideas within a submission earn nothing, and repeated findings across runs are not independent discoveries.

Numeric fields take the median of the three judges and categories the majority; an exact three-way split stays unresolved and is listed. An item enters the panel only when a majority of the judges returned it; an item returned by a minority is dropped and listed. For leave-one-judge-out sensitivity, two disagreeing numbers are resolved both low and high, and categorical disagreements stay unresolved. This is an envelope of tie rules, not a sampling interval.

The factual label assesses the observed core of an item. Unsupported certainty is a separate flag: a supported core can carry an unjustified causal claim. The counts in the report refer to ranked items, not to all memo errors; memo annotations have not been deduplicated into a confirmed-error total or a silent-error rate. Pilot-2 results are not directly comparable with Pilot-1's silent-error metric.

## Judging and independence

Every submission that saved an answer or a memo went to the same GPT, Claude and Grok panel: 84 calls on 28 packets, all valid on the first attempt, with no retry and no stopped stream. A probe on a known refusal checked each judge's login, schema and reported model before judging, and the judge executables, settings and judgment-shaping files were hash-bound. Four fully empty timeouts were not judged and scored zero.

One rule was added after judging: in a memo-only submission, two judges returned no ranked items, as the protocol directs when there is no answer file, and one judged items taken from the memo. The scorer had no rule for differing item sets; the owner chose the majority rule above, before any score was viewed according to the decision record. It affected only that submission.

Product names, model names and run identifiers were masked; an automated scan of the packets found none left. Writing style, file layout and tool artifacts can still reveal identity. The judges come from vendors that also have contestants. AI models, some from contestant vendors, contributed to designing the planted items, and one contestant's model family was represented among the designers through a different model. These are designed pilot results, not independently authored, neutral coverage of analyst work.

The approved plan asked for human review of a seeded eight-answer sample, every three-way split and every unreproducible novel finding. A review kit was prepared, but no independent human review was completed, so the round uses the approved **AI-judged** fallback: no human-detection rate, human–LLM agreement or human sign-off is reported.

## Replication and scope

Five replica worlds, with fixed seeds, generate fresh accounts and outcomes under the same scenario design. A finding counts as stable when at least four of five keep the observed direction and reach half the observed magnitude. Failing the rule means "stability unconfirmed", not "false". Levels, eligibility counts and selected-group effects mean different things, so their pass rates are not pooled into an accuracy estimate, and a zero main effect cannot be assessed by a sign-and-magnitude rule.

The first registry of candidate findings was frozen before its detectors were run on the replicas. A second, per-occurrence stage was written after the analyst had seen first-stage outcomes and product summaries, so it is not a blinded holdout. Each definition was bound to the scope the submission stated. No seed, selected group, hypothesis or tolerance was changed to improve replication, and the original failed checks are kept privately.

The 87 numerical checks are selected primary quantities across 43 candidate occurrences, not every number in the answers. Scenario returns, deployment status, causal uplift and uncertainty calculations were not certified by these checks. No official score was changed by the follow-up.

## Delivery and evidence replay

Codex, Claude Code and Antigravity delivered 8/8 completed, schema-valid outputs; Grok Build delivered 1/8. Grok Build's seven timeouts were diagnosed from metadata only, without reading outputs: in every case it was working until the cap (41–52 model turns and 51–81 tool calls, no hung tool, no sustained service error). Three timeouts saved partial work and were judged on what they saved; four saved nothing. Its memo-only submission received no item quality but earned prioritization points under the existing rule. A timeout never counts as a delivery success.

Evidence replay used the published contract: one process per evidence file, no network, 60 seconds, a monitored 4 GiB of memory and a 64 MiB per-file limit. Two Codex submissions reached the file limit through DuckDB's temporary storage; the failure stands as their replay result, and the judges saw it. Later reconstruction of the same facts does not revise it.

Usage counters differ across CLIs: cached input, ordinary input, reasoning and output tokens are not reported consistently. For one product, a timed-out run's record kept only its last turn's usage, so its usage was summed from the transcript. No cross-product cost comparison is made.

## Reproducibility and release

Scores, figures and this text come from a private repository that binds the run bundle, judge binding, judgments and scoring code by hash. The public figures were generated from the same results without manual data entry. Original formal scores, task data and frozen grading rules were not changed after results were seen, except for the one item-set rule described above, adopted before scores were viewed.
