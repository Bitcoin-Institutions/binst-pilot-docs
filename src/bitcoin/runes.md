# Runes: an Unimplemented Membership Design

*Status: superseded. No BINST code issues, transfers or reads a Rune.*

Earlier editions specified that each institution would create a [Rune](https://docs.ordinals.com/runes.html), a fungible token on Bitcoin, and that a balance of at least one unit would represent membership. The page is kept because the design was published and because the schema retains the optional field `membership_rune`.

## Design

The institution would create a Rune with no decimals, hold the supply, and send one unit to each member. Any Rune indexer could then answer whether an address held a unit.

## Reasons for replacing it

| Requirement | Result with Runes |
|---|---|
| The institution can revoke a membership | Not met. A unit held by a member can be moved only by that member. The earlier statement that the administrator could burn it was incorrect |
| A role is bound to its recipient | Not met. A unit can be sold or given away |
| Awards are attributed to the institution | Only in part. The link between the Rune and the institution would rest on a field in the body, set before or after the Rune's creation |
| Several roles can be expressed | One Rune per role |
| Cost of an award | One Bitcoin transaction per award or batch |

Badges signed by a designated key meet the first four requirements at no transaction cost. They depend on relays for availability, which Runes do not. The current design is described in [Membership and Roles](../protocol/flow-membership.md).

A transferable token remains appropriate where a membership is meant to be passed on. The prototype for that case uses Arkade.

## The field `membership_rune`

The field accepts a Rune ID of the form `<block>:<transaction index>`. A reader may display it. It has no defined effect.
