# Membership and Roles

*Status: experimental. Reading and verification are implemented; binding and issuing have not been exercised with a wallet. No contract enforces roles.*

## Requirement

A third party should be able to verify that an institution awarded a role to a public key, and that the award has not been revoked.

## Mechanism

Roles are published as Nostr events, following the badge format of [NIP-58](https://github.com/nostr-protocol/nips/blob/master/58.md), by an issuer key that the institution's holder has designated. The evidence forms a chain:

| | Statement | Record | Signature |
|---|---|---|---|
| 1 | This address holds institution *I* | Bitcoin output | None; read from the Ordinals index |
| 2 | The holder of *I* designates issuer key *K* | Kind 30078, `d = binst:<I>` | BIP-322, by the holder's address |
| 3 | *K* defines role *R* | Kind 30009 | BIP-340, by *K* |
| 4 | *K* awards *R* to member key *M* | Kind 8 | BIP-340, by *K* |
| 5 | *K* has not revoked the award | Kind 30078, `d = binst:<I>:revoked` | BIP-340, by *K* |

NIP-58 does not define revocation. The list in row 5 is an addition by BINST.

A client verifies each signature. It does not rely on the relay for the content of an event.

## Properties

**Transfer.** The client accepts a designation only if it was signed for the address that holds the institution now. When the institution is transferred, the existing roles cease to verify until the new holder signs a designation.

**Completeness.** A client cannot know that it has received every event. A relay that withholds the revocation list makes a revoked role appear valid. Querying several relays reduces this risk and does not remove it.

**Identity.** A role is awarded to a key. The protocol makes no statement about the person who controls it.

**Privacy.** Awards are public and permanent in practice, since relays may retain deleted events.

**Effect.** A role has no effect on the L2. The application displays roles and does not restrict execution to them.

## Transferable tokens

A badge cannot be passed from one member to another. For memberships that should be transferable, the application includes a prototype in which the holder issues one asset per role on [Arkade](https://arkadeos.com/), and a unit of the asset represents the role.

The prototype runs on signet with a single operator in beta. The operator orders transactions, and its indexer is the source for balances. The label that links an asset to its controlling asset can be written by anyone, so the client establishes the issuer from the owner of the input of the issuing transaction.

## Earlier design

Earlier editions specified membership as the possession of a Rune. That design was not implemented. It is recorded in [Runes: an Unimplemented Membership Design](../bitcoin/runes.md) together with the reasons for replacing it.
