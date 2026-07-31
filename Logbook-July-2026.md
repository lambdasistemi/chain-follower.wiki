# Logbook — July 2026

> **Week of Monday 27th** — This week runs a lightweight audit rather than shipping code: with
> chain-follower's rollback machinery stable since April, the question is whether existing
> guarantees already cover consumers like cardano-keri, amaru-treasury-tx, and
> cardano-mpfs-offchain, or whether new consumer-local proof work is warranted. The audit
> inventories revisions and evidence across all three consumers and concludes the existing
> abstraction is sufficient, tracing the one observed failure to a consumer test configuration
> rather than an upstream gap. A single narrowly-scoped follow-up is filed against
> cardano-node-clients for discoverability, and the audit explicitly clears cardano-keri's
> milestone 1 to proceed unblocked.

## Friday 31st

### Rollback guarantees audit (PV)

Issue: [#29][i29]

- Closed [#29][i29] — audit result: existing rollback guarantees in chain-follower and cardano-node-clients are sufficient for current consumers (cardano-keri, amaru-treasury-tx, cardano-mpfs-offchain); no action needed here, one narrow follow-up filed against cardano-node-clients

[i29]: https://github.com/lambdasistemi/chain-follower/issues/29
