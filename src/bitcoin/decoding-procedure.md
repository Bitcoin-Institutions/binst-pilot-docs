# Decoding Procedure

This page describes how to find Citrea's data in Bitcoin blocks and, within the limits stated, how to relate it to BINST contracts.

## From a block to a payload

1. **Obtain the block with witness data**: `getblockhash`, then `getblock` with verbosity 2. Services that omit witness data are unsuitable.
2. **For each transaction except the coinbase**, compute the wtxid, the double SHA-256 of the serialisation with witness.
3. **Discard** transactions whose wtxid does not begin with `02 02`.
4. **Take the script**: the second-to-last witness element of the first input.
5. **Parse the script** according to the [format](./citrea-da-format.md), concatenating the pushes of the body. A parser must accept direct pushes, `OP_PUSHDATA1` and `OP_PUSHDATA2`.
6. **Deserialise the body** with Borsh. The first byte selects the variant.
7. **Check the signer.** Compare the public key with the one published by Citrea for the sequencer or batch prover, and verify the signature. The BINST tools omit this step.

## Command-line tool

The binary is `binst`, in the crate `crates/cli` of BINST-protocol.

```bash
cargo install --git https://github.com/Bitcoin-Institutions/BINST-protocol citrea-scanner

# Scan testnet4 blocks through a local Bitcoin Core node
binst scan --block 127747
binst scan --from 127600 --to 127761 --format json --cookie <path to cookie file>

# Obtain proof outputs from a Citrea node instead of Bitcoin
binst scan --citrea-rpc https://rpc.testnet.citrea.xyz --block 127848
```

The second mode is convenient and relies entirely on the Citrea node.

## From a state difference to a contract field

A batch proof's public output contains the storage keys that changed and their new values. Contract storage is identified by a hash of the contract's address and slot. A hash cannot be inverted, so a field is found by computing the hashes of all fields of interest and looking them up:

1. List the addresses of the contracts of interest.
2. For each, compute the slot of every field according to Solidity's storage layout.
3. Hash each address and slot in Citrea's manner, and build a table.
4. Look up each key of the state difference.

Values appear in the state differences in reverse byte order relative to Solidity, with trailing zero bytes removed. The decoder pads and reverses them before interpretation.

| Solidity value | Interpretation |
|---|---|
| `uint256` = 1 | `01 00 … 00` in the state difference |
| `string` of up to 31 bytes | Contained in the slot |
| Longer `string` | The slot contains the length. The content is in further slots, which the decoder reports by length only |

## Coverage

The decoder contains the storage layouts of the superseded contracts `BINSTDeployer`, `Institution`, `ProcessTemplate` and `ProcessInstance`. It does not contain that of `BINSTProcess`. The option `--discover` begins at the address given with `--deployer` and follows the superseded contracts. It does not accept the current factory.

For example, the following was obtained from the outputs associated with testnet4 block 127,848, and refers to a superseded contract:

```text
ProcessInstance.creator          = 0x8cf6fe5cd0905b6bfb81643b0dcda64af32fd762
ProcessInstance.currentStepIndex = 4
ProcessInstance.totalSteps       = 4
ProcessInstance.completed        = true
```

Earlier editions showed similar output for `BINSTProcess` and an option `--factory` for the scanner. Neither exists.

Extending the decoder requires the storage layout of `BINSTProcess`, the discovery of instances from the factory, and support for the current proof format. This work is listed in [Limitations and Open Questions](../protocol/open-questions.md).
