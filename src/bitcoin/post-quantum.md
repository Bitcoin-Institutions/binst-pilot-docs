# Quantum Adversaries

## Summary

An adversary with a quantum computer large enough to compute discrete logarithms on secp256k1 could take control of any institution. BINST offers no protection against it. The output types that Bitcoin provides today allow at most a partial one. Earlier editions concluded that the use of a NUMS point reduced the exposure. That conclusion was wrong and is corrected below.

## Threat

Shor's algorithm computes discrete logarithms in polynomial time on a sufficiently large, fault-tolerant quantum computer. No such computer is publicly known to exist. Estimates of when one might vary widely, and this book does not rely on any.

[BIP 360](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki) (Draft, version 0.13.0) distinguishes two attacks:

- **Long exposure.** The public key is visible on the blockchain, and the attacker has as long as the output remains unspent.
- **Short exposure.** The public key becomes visible when a transaction is broadcast, and the attacker must act before it is confirmed.

## Exposure of each element

| Element | Exposure | Consequence of an attack |
|---|---|---|
| Output that carries the institution | Long | Transfer of the institution to the attacker |
| Outputs that carry definitions | Long | Transfer of the output. The record and its provenance are unaffected |
| Commit output before the reveal | Long in form, brief in practice | Loss of the output's value |
| BIP-322 designation of an issuer key | Long | Forged designation, through the holder's key |
| Role events (Nostr) | Long | Forged awards |
| L2 accounts | From the first transaction | Forged L2 transactions |
| Bodies of confirmed inscriptions | None. Protected by hashing and proof of work | None by this route |

A Taproot output contains its output key `Q` in the clear. BIP 360 accordingly lists Taproot among the output types vulnerable to long exposure. Older types that contain only a hash, such as P2WPKH and P2WSH, are not vulnerable to long exposure until their first spend reveals a key. An institution held in a fresh output of such a type after every spend would be exposed only briefly. The pilot does not do this, and the arrangement has not been designed.

## Why a NUMS internal key does not help

In the specified policy the internal key is a point `H` with no known private key, and the output key is `Q = H + t·G`. It was argued that because `H` has no private key, `Q` has none either.

Every point of the curve has a discrete logarithm. That of `H` is unknown, not non-existent. A quantum attacker does not need a relation between `H` and a known key: it computes the logarithm `q` of `Q` directly from `Q`, which is public. With `q` it signs for the key path, and the script tree, with its delays and committees, is bypassed. The same reasoning applies to any Taproot output, whatever its internal key.

## Proposals

| Proposal | Effect | Status, 23 December 2026 |
|---|---|---|
| [BIP 360](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki), Pay-to-Merkle-Root | An output type with script trees and no key path. Resists long exposure if the leaves reveal no key before the spend. Does not resist short exposure | Draft |
| [BIP 361](https://github.com/bitcoin/bips/blob/master/bip-0361.mediawiki), migration and sunset of legacy signatures | A schedule after which vulnerable outputs could no longer be spent normally | Draft |

Protection against short exposure requires signatures based on other assumptions. Bitcoin has not adopted any.

## Consequences for BINST

1. **Migration is possible.** If Bitcoin adopts a resistant output type, a holder can move an institution to it by an ordinary transfer. The inscription ID and existing records are unaffected.
2. **Migration must be performed by the holder in time.** An institution whose key is lost cannot migrate. If a sunset such as BIP 361 were adopted, such an institution could become unspendable.
3. **The schema fixes a key type.** `admin` is defined as a 32-byte x-only key. A new version of the schema would be needed to declare another type.
4. **Off-chain signatures need their own migration.** Role events depend on Nostr, whose keys are of the same kind.
