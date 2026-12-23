# Loss and Recovery

This page considers the loss of each element on which an institution depends. It distinguishes what is possible in the pilot from what the [specified policy](./taproot-vault.md) would add.

## Loss of the L2

| | |
|---|---|
| Unaffected | Institution, definitions, control, roles |
| Lost | The ability to continue existing instances. Their history, unless a node retained it. The latest state can in principle be reconstructed from Citrea's data on Bitcoin; events cannot |
| Recovery | New instances on another EVM network after deploying the contracts there. Existing instances are not transferable |

## Loss of the holder's key

| | |
|---|---|
| Unaffected | All existing records. Existing instances continue |
| Lost | The ability to publish definitions, transfer the institution or designate an issuer key |
| Recovery in the pilot | None |
| Recovery with the policy | Two committee members move the institution to a new key |

An institution whose key is lost can be succeeded by a new inscription. A new inscription cannot be made a verified child of the old one, because that requires spending the old output. The succession must be asserted by other means, and readers must decide whether to accept it. Earlier editions proposed "re-inscribing as a child of the original" as a recovery from this case. That is not possible.

## Theft of the holder's key

The thief can do whatever the holder can. If the holder still controls the output, transferring it to a new key at a higher fee than the thief's transaction may succeed. After a confirmed theft there is no recovery in the pilot.

With the policy, the committee can act at any time and the admin path only when the output is a day old. The committee has an advantage only if it learns of the theft before the output matures.

## Accidental spend

| Destination of the satoshi | Recovery |
|---|---|
| Another address of the holder | Identify the output with an Ordinals index and move it to a dedicated output |
| A third party | With that party's cooperation only |
| The transaction fee | The satoshi belongs to the miner. In practice it is not recoverable |

In each case the institution's records remain readable, and control follows the satoshi.

## Loss of access to an indexer or relay

Neither affects the records. Another indexer, or an own `ord` server, recovers the first. Role events can be published again to other relays from any copy, since they are signed.
