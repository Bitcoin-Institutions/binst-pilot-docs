# Inscriptions as Entity Records

## Mechanism

The [Ordinals protocol](https://docs.ordinals.com/) numbers satoshis in the order in which they are mined and follows them through transactions by a first-in, first-out rule. An inscription is a document placed in the witness of a Taproot script-path spend and associated with the first satoshi of that input. All of this is a convention applied to Bitcoin data by indexers. Bitcoin nodes store the data and enforce the spending of outputs, and know nothing of satoshi numbers or inscriptions.

BINST uses three features of the protocol:

| Feature | Use |
|---|---|
| Inscription content | The JSON body of an entity |
| Metaprotocol field (tag 7) | The value `binst`, which allows an indexer to select BINST records |
| Parent field (tag 3) with the spend of the parent | Attribution of a definition to an institution |

## Tree of records

```text
Institution                       inscribed
 ├── Process definition           inscribed, child of the institution
 │    ├── Instance                contract on the L2, cites the definition
 │    │    ├── step record        storage and event of that contract
 │    │    └── step record
 │    └── Instance
 └── Process definition
```

Institutions and definitions are inscribed because they are written once and must remain available. Instances and step records are frequent and are kept on the L2. The schema defines inscription types for them, which the pilot does not use.

## Properties

**Immutability.** The body of a confirmed inscription cannot be changed. This includes errors.

**Persistence.** The body is part of the block's witness data. Every node validates it on receipt. A pruned node discards it later, so retrieving it requires an archival node or an indexer that kept it.

**Openness.** Anyone can inscribe any body. The metaprotocol value identifies the format and not the author.

**Non-uniqueness.** Two inscriptions may have identical bodies. They are distinguished by ID, height and holder.

## Reinscription

A satoshi may receive more than one inscription. Ordinals indexers treat the first as the original. Earlier editions proposed using later inscriptions on the same satoshi to record a change of administrator. That use is not implemented, and it is unnecessary for control, which is determined by the output.

No convention has yet been defined for amending an institution's description or for marking a definition obsolete. A child inscription of the institution would be a suitable carrier, since it shows the holder's consent.

## Child inscriptions move the parent

Publishing a definition spends the institution's output and creates a new one. The institution is therefore not kept in an untouched output, as earlier editions stated. Each publication is an occasion on which a faulty transaction could lose it, and each requires the holder's key to be available for signing. [Commit and Reveal](./mempool-consolidation.md) describes how the transaction is constructed to preserve it.
