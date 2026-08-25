# Vero Protocol

A modular, audit-ready security infrastructure for the Stellar network. Vero replaces single-maintainer PR review with a decentralized **Guardian consensus model**, backed by on-chain votes — no single reviewer decides what merges.

## How a contribution becomes on-chain truth

1. A developer opens a PR tagged `wave-contribution` on a Vero repo.
2. **vero-relayer-service** catches the merge event and registers it as a task on Stellar.
3. **vero-core-contracts** records Guardian votes on-chain and tallies consensus.
4. Guardians review and cast their votes through **vero-guardian-dashboard**, signed with a Freighter wallet.
5. **vero-audit-guard** continuously monitors the whole pipeline for anomalies, static-analysis findings, and policy violations.
6. **vero-core-engine** ties state logic, treasury governance, and relayer communication together as the protocol's control plane.

## Architecture: Brain, Shield, Eyes, Bridge

- 🧠 **Brain** — `vero-core-contracts` & `vero-core-engine`: the decentralized logic layer and core state control plane, built on Soroban.
- 🛡️ **Shield** — `vero-audit-guard`: automated security monitoring, continuous static analysis, and anomaly detection.
- 👁️ **Eyes** — `vero-guardian-dashboard`: the command center for human validators, enabling on-chain audits and task management.
- 🌉 **Bridge** — `vero-relayer-service`: the automated event-to-task pipeline connecting GitHub activity to Stellar transactions.

## Why Vero exists

Who this is for, what problem it solves, and how we measure whether it is working:

- [Initial Wedge and ICP](../docs/product/initial-wedge-and-icp.md) — the first user and the problem they have
- [North-Star Metric](../docs/product/north-star-and-launch-metrics.md) — what success means and how it is measured

## Repositories

| Repo | What it does | Stack |
|---|---|---|
| [vero-core-contracts](https://github.com/Vero-protocol/vero-core-contracts) | On-chain Guardian consensus — tracks PR IDs and requires a vote threshold before marking work verified | Rust / Soroban |
| [vero-core-engine](https://github.com/Vero-protocol/vero-core-engine) | Integration layer and control plane — state logic, multi-sig treasury governance, relayer comms | TypeScript |
| [vero-audit-guard](https://github.com/Vero-protocol/vero-audit-guard) | Security monitoring — static analysis, anomaly detection, immutable audit trail | TypeScript |
| [vero-guardian-dashboard](https://github.com/Vero-protocol/vero-guardian-dashboard) | Guardian portal — wallet-connected review and voting UI | TypeScript / Next.js |
| [vero-relayer-service](https://github.com/Vero-protocol/vero-relayer-service) | GitHub ↔ Stellar bridge — listens for merged PRs, registers on-chain tasks | JavaScript / Node.js |

## Contributing — and getting paid for it

Open-source contributions across this org are funded through **[GrantFox](https://contribute.grantfox.xyz/)**, as part of the ongoing **Third Campaign**. Every issue labeled `GrantFox OSS` + `Maybe Rewarded` is a paid, scoped task.

1. Browse open issues in any repo above, or via [contribute.grantfox.xyz](https://contribute.grantfox.xyz/).
2. Apply to one you can do well — a maintainer assigns it to you.
3. Open a pull request that references `Closes #<issue-number>`.
4. Once it's reviewed and merged, your reward releases via a Stellar smart escrow, in USDC.

Each repo has its own `CONTRIBUTING.md` and issue/PR templates — start there for repo-specific setup.

## License

MIT, per repository. See each repo's `LICENSE` file.
