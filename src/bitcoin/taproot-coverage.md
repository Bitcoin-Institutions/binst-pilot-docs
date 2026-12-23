# Use of Taproot

This page states which features of the Taproot upgrade (BIPs [340](https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki), [341](https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki) and [342](https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki)) the pilot uses, distinguishing deployed use from the specified policy.

## Used in transactions of the pilot

| Feature | BIP | Use |
|---|---|---|
| Taproot outputs | 341 | Commit outputs; outputs that carry inscriptions |
| Key-path spend | 341 | Funding of the commit; spend of the parent; transfer of the institution |
| Script-path spend | 341 | Publication of the envelope in the reveal |
| NUMS internal key | 341 | Commit outputs created before 17 November 2026, including those of the two inscriptions cited in this book. Later commits use a one-time key |
| Single-leaf script tree | 341 | The envelope is the only leaf |
| Schnorr signatures | 340 | All inputs |
| Tapscript | 342 | The leaf `<key> OP_CHECKSIG` followed by the envelope |

The envelope is placed in an unexecuted branch (`OP_FALSE OP_IF`). BIP 342 removes the limit of 10,000 bytes on script size, which allows bodies longer than earlier script versions permitted. A single push remains limited to 520 bytes. Witness data counts one quarter of other data toward the size limit of a block.

## Used in the specified policy only

| Feature | BIP | Use |
|---|---|---|
| NUMS internal key in an output that holds an inscription | 341 | Removes the key path |
| Tree with two leaves | 341 | Admin path and committee path. Only the leaf that is used is published |
| `OP_CHECKSIGADD` | 342 | Two of three signatures |
| `OP_CHECKSEQUENCEVERIFY` | 112 | Minimum age of the output |

## Used on the L2

Citrea provides a precompile at `0x…0200` that verifies BIP-340 signatures. The deployed BINST contracts do not call it. It is a component of the [proposed authorisation](../protocol/step-catalog.md#verification-by-a-contract) of steps.

## Considered and not used

**MuSig2** ([BIP 327](https://github.com/bitcoin/bips/blob/master/bip-0327.mediawiki)) would combine several keys into one key-path signature. It would hide the existence of a committee and reduce size. It requires an interactive protocol between signers. For a committee that acts rarely and may not be online together, separate signatures were considered more practical.

**The annex and `OP_SUCCESS` opcodes** are reserved for future changes and have no present use.

## Relation to proposed changes

Restrictions on the destination of an output (covenants) would allow a policy in which a withdrawal can be announced and cancelled. The proposals relevant to BINST and their status in the [BIPs repository](https://github.com/bitcoin/bips) on 23 December 2026 were:

| BIP | Subject | Document status |
|---|---|---|
| 118 | Signatures not bound to a specific output | Draft |
| 119 | Commitment to a transaction template | Draft |
| 347 | Concatenation (`OP_CAT`) | Complete |
| 348 | Verification of signatures on arbitrary data | Draft |
| 443 | Commitments to contract state | Draft |
| 446 | Template hash for Taproot | Draft |

*Complete* describes the document and not activation. None of these was active on mainnet. The design does not depend on any of them.
