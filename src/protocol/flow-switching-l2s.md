# Changing the Execution Layer

*Status: identity and definitions do not depend on the L2. Migration of an instance is proposed and not implemented.*

## What is independent of the L2

Institutions, definitions, control and provenance are recorded on Bitcoin and contain no required reference to an L2. Roles are signed for the inscription ID. If Citrea ceased to operate, all of these would remain readable and usable.

A new L2 can be adopted for *new* instances by deploying the factory there. Instances on both networks may cite the same definition. The contracts require an EVM. A network without one would need another implementation.

## What is not

The state of an instance is held by its contract. If the L2 is unavailable:

- the instance cannot continue;
- its history can be read only from a node that retained it. Its latest state could also be reconstructed from the state differences that Citrea published on Bitcoin. Events are not part of those differences, and a value replaced within the range of one proof does not appear, so rejections that were later replaced may be lost. The reconstruction is possible in principle. The BINST decoder does not support the current contract, so it is not possible with existing BINST tools.

## Why migration is not a matter of copying state

`BINSTProcess` contains the fields `sourceChainId` and `sourceAddress` and an event `ProcessMigrated`. No function uses them. A migration would have to satisfy three conditions:

1. **Exclusivity.** After the state is copied, the source must accept no further step. Otherwise the same step can be executed twice with different outcomes.
2. **Authenticity.** The destination must be able to verify that the state it receives is that of the source.
3. **Finality.** If the source chain reorganises after the hand-over, its lock may disappear while the copy persists.

The first condition requires a change to the contract, since the deployed one cannot be locked. Instances already created cannot be migrated safely.

[State Across Several L2s](./cross-chain.md) describes the design under consideration.
