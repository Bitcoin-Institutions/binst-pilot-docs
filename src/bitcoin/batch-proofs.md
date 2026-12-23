# L2 Data on Bitcoin

Citrea publishes three kinds of data to Bitcoin: commitments to its blocks, proofs that the blocks were executed correctly, and the resulting differences in state. This page describes what they establish for a BINST instance, and for whom.

## What Bitcoin does and does not check

Citrea's data is placed in the witness of ordinary Bitcoin transactions. Bitcoin nodes check that those transactions are valid. They do not interpret the data and do not verify the proofs. An invalid proof can be included in a block.

The proofs are verified by Citrea's full nodes, and recursively by its light-client circuit. The statement "verified on Bitcoin", used in earlier editions, was incorrect. The accurate statement is: *published on Bitcoin, verified by those who run the verifier*.

## Stages of an L2 block

| Stage | Condition | What it rests on |
|---|---|---|
| Soft confirmation | The sequencer has included the transaction in a signed L2 block | The sequencer. It could still publish a different order |
| Committed | A commitment covering the block is confirmed on Bitcoin | Bitcoin, for the order. The correctness of execution can be checked by anyone who re-executes the block |
| Proven | A batch proof covering the commitment is confirmed on Bitcoin and accepted by a full node | The proof system, and the node that performed the verification |

A Citrea full node reports the last committed and proven heights:

```text
citrea_getLastCommittedL2Height  →  { height, commitment_index }
citrea_getLastProvenL2Height     →  { height, commitment_index }
```

A client that asks someone else's node relies on that node's answer. The BINST application asks Citrea's public endpoint by default.

A sequencer commitment consists of the Merkle root of the hashes of the L2 blocks it covers, an index and the number of the last block. It fixes which blocks were produced. Its content is a hash, and does not reveal the state of an instance.

## Validity proofs on a test network

Citrea's software distinguishes a proof from a *mock proof*, which carries the output of the computation without evidence that it was performed. Mock proofs are rejected on mainnet and permitted on test networks. The stage "proven" on Citrea testnet, where the BINST contracts are deployed, therefore does not imply that a cryptographic proof was produced.

## Change of proof system, November 2026

With version 3, Citrea replaced the RISC Zero proof system with SP1. The change of proofs is fixed at a Bitcoin block. The new execution rules, called *Pomelo*, take effect later, at an L2 height. Both are given in Citrea's source ([cut-off](https://github.com/chainwayxyz/citrea/blob/nightly/crates/primitives/src/risc0_cutoff.rs), [activation](https://github.com/chainwayxyz/citrea/blob/nightly/crates/primitives/src/forks.rs)):

| Network | Last Bitcoin block with RISC Zero proofs | Last L2 block they cover | Pomelo rules from L2 block |
|---|---|---|---|
| Testnet | 161,766 (about 16 November 2026) | 33,985,925 | 34,143,000 (about 19 November) |
| Mainnet | 977,169 (about 23 November 2026) | 15,656,000 | 15,759,000 (about 25 November) |

Three consequences concern BINST.

1. Descriptions of the proofs as RISC Zero Groth16 receipts apply to earlier heights only. Current proofs are Groth16 proofs produced with SP1 or, on test networks, possibly mock proofs.
2. The format of the published proof changed. `citrea-decoder` looks for the public output behind an eight-byte length field, as in the former format; the new one uses four bytes. The decoder therefore does not extract the state differences of current proofs from Bitcoin data. Sequencer commitments are unaffected.
3. A Citrea full node of version 3 does not re-verify the earlier RISC Zero proofs. It accepts those published before a configured Bitcoin height on the signature of the batch prover. Independent verification of that period requires synchronising with version 2 first ([documentation](https://github.com/chainwayxyz/citrea/blob/nightly/docs/finality-tracking.md)).

## What a reader can establish about an instance

| Statement | How | With BINST tools? |
|---|---|---|
| The instance has this state, according to node *N* | Query the contract through *N* | Yes |
| The L2 block of a step is committed | Ask a full node, or decode the commitment from Bitcoin | Yes |
| The state follows from valid execution | Run a Citrea full node | No. Requires Citrea's software |
| The same, from Bitcoin data alone | Verify the batch proof, then locate the contract's storage in the state differences | No. The proof is not verified, and the storage layout of the current contract is not supported |

## Reading commitments from the application

The application compares the L2 height of a transaction with the two heights reported by the node:

```text
height ≤ last proven      →  Proven
height ≤ last committed   →  Committed
otherwise                 →  Soft confirmation
```

## See also

[Citrea Transaction Format](./citrea-da-format.md) and [Decoding Procedure](./decoding-procedure.md) describe the data in detail.
