# Protocol Crates (Rust)

The repository [BINST-protocol](https://github.com/Bitcoin-Institutions/BINST-protocol) is a Cargo workspace of six crates, with the JSON Schema of the metaprotocol. It replaced the directory `taproot-reader` of `binst-pilot`, after which this page's address is named.

| Crate | Purpose | Status |
|---|---|---|
| `binst-inscription` | Parses envelopes and bodies of BINST inscriptions, versions 0 and 1 | Implemented |
| `binst-btc` | Builds commit and reveal transactions | Implemented |
| `binst-evm` | Encodes and decodes contract calls; JSON-RPC client | Implemented for `BINSTProcess` and its factory |
| `citrea-decoder` | Parses Citrea's data in Bitcoin transactions | Implemented for commitments and aggregates, and for proofs of the former proof system. [Chunks and method identifiers](../bitcoin/citrea-da-format.md#coverage-by-citrea-decoder) are not parsed |
| `binst-decoder` | Relates state differences to contract fields; compiles spending policies | Implemented for the superseded contracts |
| `citrea-scanner` (directory `cli`) | Command-line tool `binst` | Implemented |

The web application uses `binst-inscription` and `binst-decoder`. It has its own transaction builder and contract encoder. No crate verifies a validity proof, and none verifies the signatures on Citrea's payloads.

## Command-line tool

| Command | Function | Source of data |
|---|---|---|
| `binst scan` | Finds Citrea's data in Bitcoin blocks, or obtains proof outputs from a Citrea node | Bitcoin Core or Citrea RPC |
| `binst finality` | Classifies an L2 block or transaction by stage | Citrea RPC |
| `binst factory` | Lists instances by definition or creator | Citrea RPC |
| `binst instance` | Shows the state of an instance | Citrea RPC |
| `binst inscribe` | Creates and broadcasts an institution or another inscription without a parent, on testnet4 or signet | mempool.space |
| `binst vault` | Derives the single-key address declared in institution bodies | None |

```bash
binst finality --tx <L2 transaction hash>
binst factory --template <inscription id>
binst instance --address <instance address>
binst vault --admin <x-only public key>
```

Each accepts `--format json`. `binst inscribe` cannot create verified children: it refuses the option `--parent`, so definitions are published from the web application. It takes the private key as an argument, which other processes on the machine can read, and should be used with throwaway keys only.

## Use as a dependency

```toml
[dependencies]
binst-inscription = { git = "https://github.com/Bitcoin-Institutions/BINST-protocol.git" }
binst-decoder = { git = "https://github.com/Bitcoin-Institutions/BINST-protocol.git",
                  default-features = false, features = ["wasm"] }
```

The crates are not published on crates.io and have no released version. A dependent project should fix a commit with `rev`.

## Notes on `binst-decoder`

**State differences.** The decoder computes the hashes of known storage slots and compares them with the keys of a state difference. The method and its coverage are described in [Decoding Procedure](../bitcoin/decoding-procedure.md#from-a-state-difference-to-a-contract-field).

**Spending policies.** The module `vault` compiles the policy in [Spending Policies for the Inscription](../bitcoin/taproot-vault.md) with the `miniscript` crate. It derives addresses and descriptors, and does not create transactions.

## Tests

See [Tests](./tests.md).
