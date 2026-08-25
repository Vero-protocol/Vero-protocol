# Initial Wedge and Ideal Customer Profile

## Why this matters

Vero is infrastructure, and infrastructure without a named first user becomes a
permanent science project. This document fixes the smallest group who feels the
problem sharply enough to adopt an unfinished protocol, and states plainly who
we are *not* building for yet.

Everything here is a hypothesis unless marked otherwise. Assumptions are
labelled and paired with a test, so they can be killed by evidence rather than
argued about.

## 1. The chosen wedge

**Funded open-source contribution programs that pay contributors per merged
pull request.**

These programs have a structural problem: a single maintainer decides whose work
merits payment. That decision is unauditable, and the contributor has no
recourse. As the program scales, the maintainer becomes both a bottleneck and a
single point of trust over other people's income.

Vero replaces that with Guardian consensus — a threshold of independent
reviewers casting cryptographically-signed votes recorded on Stellar, so a
merge decision is verifiable by anyone after the fact.

We chose this wedge because the pain is:

- **Financial, not aesthetic.** A wrong or biased decision costs a real person a
  real payout, which makes it worth adopting new tooling to fix.
- **Already instrumented.** These programs run on GitHub with issues, assignees
  and merge events — the exact surface the relayer already consumes.
- **Small enough to serve.** A handful of programs, not a mass market.

## 2. Ideal Customer Profile

### Firmographic qualifiers

- Runs a paid open-source contribution program on Stellar or another chain
- Between 20 and 500 active contributors — large enough that single-maintainer
  review is straining, small enough to change process
- Pays out per merged PR, per issue, or per milestone
- Already publishes work publicly on GitHub

### Behavioural qualifiers

- Has more than one person capable of reviewing, but no formal way to require or
  record multiple reviews
- Has had at least one payout dispute, or a contributor questioning a decision
- Values being able to *show* a decision was fair, not only assert it

## 3. Buyer vs. user distinction

- **Buyer:** the program operator or funding platform. They adopt Vero to reduce
  disputes and demonstrate that payouts are defensible.
- **User:** the Guardian — a reviewer who votes — and the contributor whose work
  is being judged. Neither of them chose Vero, so friction for them is the main
  adoption risk.

This gap is why the dashboard matters more than the contracts for adoption: the
buyer is convinced by the audit trail, but the reviewer abandons anything slower
than clicking "Approve" on GitHub.

## 4. Top three jobs to be done

1. *"Show me that this payout decision was not one person's opinion."*
2. *"Stop me being the bottleneck on every review."*
3. *"Give a contributor who disagrees something to point at."*

## 5. Adoption trigger

The realistic trigger is **a disputed payout**. A program runs fine until a
contributor publicly contests a decision and the operator has no record beyond
"the maintainer decided". That is the moment a verifiable trail becomes worth
process change.

Secondary trigger: a program scaling past the point where one reviewer can keep
up, and needing to delegate review without losing accountability.

## 6. Five falsifiable assumptions with tests

| # | Assumption | Test | Kill signal |
|---|---|---|---|
| 1 | Programs will accept slower merges in exchange for auditability | Instrument time-to-merge before and after on one pilot program | Median time-to-merge more than doubles and the operator reverts |
| 2 | Reviewers will sign a wallet transaction per vote | Measure vote completion rate vs. votes started, first 100 votes | Under 60% completion |
| 3 | Disputes are frequent enough to motivate adoption | Ask five program operators how many payout disputes they had last quarter | Median is zero |
| 4 | On-chain cost per review is acceptable | Measure real Stellar fees per task across a full pilot | Cost per merged PR exceeds a few percent of the payout |
| 5 | Guardians can be recruited from existing contributors | Attempt to staff a 3-Guardian threshold on one pilot from its own community | Cannot fill without paying separately for review |

**None of these has been tested yet.** That is the honest current state, and
assumption 3 is the one that would invalidate the whole wedge.

## 7. Explicit non-goals

- Not a general-purpose code review tool. It competes with nothing on GitHub's
  review UX and should not try.
- Not a CI system. Vero records *who approved and when*, not whether tests pass.
- Not a payments rail. Vero produces the verifiable decision; payout remains the
  funding platform's job.
- Not private-repo tooling for the initial wedge.

## 8. Deferred segments

- **DAO treasury approvals.** Same consensus primitive, different surface. Real,
  but it needs a governance UI we do not have.
- **Enterprise code review compliance.** Would require private repos, SSO, and
  audit-log export. Deferred deliberately.
- **General grant review beyond code.** Vero's proofs are tied to PR identity;
  non-code deliverables need a different anchor.

## 9. Success signal

We will know the wedge is right when **one funded program runs a full payout
cycle end to end on Vero and chooses to keep it for a second cycle without being
asked.**

A single program retaining voluntarily is worth more evidence than ten
evaluating.
