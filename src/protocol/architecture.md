# System Model

## Design principle

The design keeps identity and definitions on Bitcoin and only execution state on the L2. The reason is the difference in lifetime between the two: an institution and its procedures are written rarely and must outlast the software that uses them, whereas execution produces many small updates and depends on programmable contracts.

A consequence is that the L2 holds no contract that represents an institution or a definition. Each instance cites the inscription ID of its definition, and the definition cites its institution.

## Components

```text
                         BITCOIN (testnet4)
  ┌──────────────────────────────────────────────────────────────┐
  │  Institution inscription ◄── parent-child ── Process         │
  │  held in one output                          definition      │
  │  (holder = spender)                          inscription     │
  │                                                   ▲          │
  │  Citrea commitments and batch proofs              │ cited    │
  │  (data only, not checked by Bitcoin)              │ by ID    │
  └───────▲───────────────────────────────────────────┼──────────┘
          │ published by Citrea                       │
  ┌───────┴───────────────────────────────────────────┴──────────┐
  │                    L2: Citrea testnet (5115)                 │
  │  BINSTProcessFactory ── creates ──► BINSTProcess (instance)  │
  │                                     steps, current index,    │
  │                                     record of each step      │
  └──────────────────────────────────────────────────────────────┘

  Off-chain statements: roles as Nostr events, bound to the holder
  by a BIP-322 signature
```

| Component | Holds | Written by | Read by |
|---|---|---|---|
| Institution inscription | Name, declared admin key, description | Whoever creates the institution | Any Ordinals indexer |
| Definition inscription | Ordered steps | The holder at that time | Any Ordinals indexer |
| `BINSTProcess` | Copy of the steps, current index, one record per step | Any L2 address | Any L2 node |
| Citrea data on Bitcoin | Block commitments, proofs, state differences | Citrea's sequencer and prover | Citrea nodes; in part, `citrea-decoder` |
| Role events | Role definitions, awards, revocations | The bound issuer key | Any client that queries the relays |

## Relations that are checked, and relations that are not

The arrows in the diagram differ in strength.

1. **Definition to institution.** Checked. The reveal of the definition must have spent the institution's output, which requires the holder's signature. See [Provenance](../bitcoin/provenance.md).
2. **Instance to definition.** Not checked. `createInstance` accepts any string as the inscription ID and any list of steps. A reader can compare the steps stored in the instance with those in the inscription. The application does not yet make this comparison.
3. **Instance to institution.** Not checked. The `creator` of an instance is an L2 address with no proven relation to the institution. An instance that cites a definition is a claim by its creator.
4. **Actor to role.** Not checked. Each step record stores the L2 address that executed it, and no more.

Relations 2 to 4 are the subject of property P7, authorised execution, which the pilot does not meet.

## Further reading

- [Layers](./three-layers.md) states what each layer guarantees.
- [Threat Model and Assumptions](./threat-model.md) lists adversaries and assumptions.
- [Control of an Institution](./authority-model.md) defines what a holder can do.
