# Anchoring States

An institution, a definition and an instance are created by separate transactions on separate networks. At a given moment some of them may be unconfirmed or missing. This page defines the states that a reader can observe.

## States of an inscription

| State | Condition | What may be relied on |
|---|---|---|
| Planned | The transactions are built but not broadcast | Nothing |
| Pending | Commit or reveal is in the mempool | Nothing: both may be replaced or evicted |
| Confirmed at depth *n* | The reveal is *n* blocks deep | The record, subject to assumption A1 |
| Verified child | Confirmed, and an indexer reports the parent relation | Attribution to the holder at that time |
| Declared child | Confirmed, but only the body names the institution | Nothing about origin |

The protocol does not prescribe a depth. Six confirmations is the customary figure for mainnet; on testnet4 no depth gives comparable assurance.

## States of an instance

| State | Condition |
|---|---|
| Unanchored | `templateInscriptionId` does not resolve to a BINST definition |
| Anchored, unmatched | It resolves, but the steps stored in the contract differ from the definition's |
| Anchored, matched | It resolves and the steps are the same |

The contract does not distinguish these states; a reader must establish them. The application currently looks instances up by the definition's ID and does not compare the steps, and it labels the contract's records with the definition's step names. An *anchored, unmatched* instance can therefore be displayed under a definition with which it does not agree.

*Anchored, matched* does not imply that the institution authorised the instance. See relation 3 in the [System Model](./architecture.md#relations-that-are-checked-and-relations-that-are-not).

## Order of creation

The intended order is institution, definition, instance, because each cites the previous one by an identifier that exists only once the previous transaction is built. The contract accepts any string, so an instance can be created before its definition, or without one.

A definition's reveal can spend an unconfirmed institution output, so both can be broadcast in one session. The conditions are given in [Commit and Reveal](../bitcoin/mempool-consolidation.md).

## Commitment of L2 data to Bitcoin

Citrea publishes commitments and proofs that cover all of its blocks. An instance is covered whether or not it is anchored. The presence of an instance's data on Bitcoin is therefore no evidence that an institution exists or endorses it.
