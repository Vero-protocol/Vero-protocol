# North-Star Metric and Launch Metrics

## Purpose

Merged pull requests, registered tasks, and on-chain transactions are all easy
to grow and easy to fake. A protocol that rewards contribution can inflate every
one of them without a single decision becoming more trustworthy — which is the
only thing Vero exists to do.

This document defines a north-star metric for *verified review*, the driver
metrics that move it, the guardrails that stop it being gamed, and stage
targets. Targets are hypotheses until real usage validates them, and are
labelled as such.

## Guiding principles

- Measure trustworthy decisions, not throughput.
- Every metric states numerator, denominator, window, and exclusions.
- Guardrails are first-class: a gain that breaches one is not a gain.
- Anything self-reported is not a metric.
- Each metric has a named owner and a review cadence.

## Metric definition format

- **Numerator** — what is counted.
- **Denominator** — the population it is measured against (`Not applicable` for
  absolute counts).
- **Window** — the period measured.
- **Exclusions** — what is removed before measurement.

## North-star metric

**Weekly Independently-Verified Merges (WIVM)** — merges in a week where the
decision was genuinely distributed and provable.

- **Numerator** — distinct merged pull requests in the window where (a) the
  Guardian vote threshold was met by **independent** Guardians, (b) no single
  Guardian's vote was decisive on its own, (c) every vote is retrievable and
  verifiable on-chain, and (d) the merge was not later reverted for cause.
- **Denominator** — Not applicable (absolute count). The companion
  *Verified Merge Rate* below carries the denominator.
- **Window** — rolling 7 days, reported weekly.
- **Exclusions** — merges authored by a Guardian who also voted on them;
  maintainer-authored infrastructure merges; automated dependency merges.

The exclusions matter more than the count. A protocol whose Guardians approve
each other's work has produced consensus theatre, and this metric must not
reward it.

## Driver metrics

### Verified Merge Rate

- **Numerator** — merges meeting the WIVM criteria.
- **Denominator** — all merges in repos with Vero enabled.
- **Window** — rolling 7 days.
- **Exclusions** — as above.

The share of decisions actually going through consensus rather than around it.

### Guardian participation breadth

- **Numerator** — distinct Guardians casting at least one vote.
- **Denominator** — enrolled Guardians.
- **Window** — rolling 14 days.

Guards against a nominal roster where two people do all the voting.

### Vote completion rate

- **Numerator** — votes signed and confirmed on-chain.
- **Denominator** — votes started in the dashboard.
- **Window** — rolling 7 days.

Directly tests wedge assumption 2 — whether reviewers tolerate signing.

### Time from PR merge to on-chain resolution

- **Numerator** — median seconds between merge event and consensus resolution.
- **Denominator** — Not applicable.
- **Window** — rolling 7 days.

Adoption dies on latency. This is the number the buyer feels.

## Quality guardrails

### Self-approval rate

Share of resolved tasks where a voting Guardian authored the work.
**Target: 0%.** Any non-zero value invalidates the north star for that period.

### Decisive-vote concentration

Share of resolved tasks where one Guardian's vote alone crossed the threshold.
Rising concentration means consensus is nominal.

### Reverted-after-verification rate

Share of verified merges reverted for cause within 30 days. Measures whether
verification correlates with quality, or only with agreement.

### Failed-proof rate

Share of votes that cannot be independently re-verified from chain state.
**Any sustained non-zero value is a protocol bug, not a metric dip.**

## Stage targets

All targets are hypotheses. None is validated.

### Design partner (1 program)

- WIVM: not meaningful at this volume — report raw counts
- One full payout cycle completed end to end
- Vote completion rate above 60%
- Self-approval rate: 0%

### Private beta (3–5 programs)

- Verified Merge Rate above 50%
- Guardian participation breadth above 60%
- Median merge-to-resolution under 10 minutes
- Failed-proof rate: 0%

### Public beta

- Verified Merge Rate above 75%
- At least two programs retained for a second cycle unprompted
- Decisive-vote concentration below 25%

## Ownership and review cadence

| Area | Owner | Cadence |
|---|---|---|
| North star and drivers | Protocol maintainer | Weekly |
| Guardrails | Security owner (`vero-audit-guard`) | Weekly |
| Stage targets | Maintainers, jointly | Per stage transition |

A metric with no owner is not reported.

## Instrumentation status

**None of this is instrumented yet.** The on-chain data needed for WIVM,
self-approval rate, and decisive-vote concentration is already recorded by
`vero-core-contracts`; what is missing is the read path that aggregates it.

That gap is the honest blocker between this document and a real dashboard, and
it should be tracked as work rather than presented as if measurement already
exists.

## Success signal

The metric is doing its job when **a decision it marks as verified survives being
challenged** — a contributor disputes an outcome, the on-chain record is pulled,
and it settles the question without anyone relying on a maintainer's word.
