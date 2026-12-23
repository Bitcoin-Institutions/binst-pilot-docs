# Citrea Transaction Format

This page summarises the format in which Citrea places data in Bitcoin transactions. The authoritative description is Citrea's [`docs/da.md`](https://github.com/chainwayxyz/citrea/blob/nightly/docs/da.md), consulted on 23 December 2026.

## Payloads

Each payload is the Borsh serialisation of an enumeration. The first byte is the variant.

| Variant | Name | Content |
|---|---|---|
| 0 | `Complete` | A compressed batch proof, including the state differences |
| 1 | `Aggregate` | Transaction IDs and witness transaction IDs of the chunks of a proof that exceeds one transaction |
| 2 | `Chunk` | One such fragment |
| 3 | `BatchProofMethodId` | A new program identifier for batch proofs, its activation height, and three signatures from a council of five |
| 4 | `SequencerCommitment` | Merkle root (32 bytes), index (4 bytes), number of the last L2 block (8 bytes) |

A transaction body is limited to 397,000 bytes. A larger proof is divided into chunks.

## Script

```text
<x-only public key>  OP_CHECKSIGVERIFY
<transaction kind, 2 bytes, little-endian>
OP_FALSE OP_IF
  <signature over the body>        variants 0, 1 and 4 only
  <public key of the signer>       variants 0, 1 and 4 only
  <body, in pushes of at most 520 bytes>
OP_ENDIF
<nonce, 8 bytes>  OP_NIP
```

The input that spends the output has exactly three witness elements: signature, script and control block.

## Recognition

The publisher varies the nonce until the witness transaction ID (wtxid) begins with the bytes `02 02` in the order in which the hash is computed. Explorers and Bitcoin Core print the bytes in reverse, so the displayed value ends in `0202`. A scanner can therefore discard most transactions by computing one hash. The prefix is not proof of origin: about one transaction in 65,536 has it by chance, and anyone can search for it. Origin is established by the signature and the public key of the signer.

## Coverage by `citrea-decoder`

| Variant | Parsed |
|---|---|
| `SequencerCommitment` | Yes. A test uses data from testnet4 |
| `Complete` | Payload yes. Public output for the former proof system only |
| `Aggregate` | Yes. The chunks it refers to are not reassembled |
| `Chunk` | No. The parser expects a signature and a public key in every variant. A chunk has neither, so its first two pushes are misread and its body is truncated |
| `BatchProofMethodId` | No, for the same reason. The type in the decoder also has different fields from the current format |

The decoder does not verify signatures or proofs.
