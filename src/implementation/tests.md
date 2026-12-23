# Tests

This page states how many tests exist, what they cover and what they do not. Counts were obtained from the source on 23 December 2026. The suites of `BINST-protocol` and `binst-pilot` were run on that day. For `binst-next` the last recorded run is cited.

## Counts

| Repository | Branch | Tests | Not run by default | Last recorded run |
|---|---|---|---|---|
| `binst-next` | `main` (`1d90552`) | 296 | 2 | 294 passed, 16 December 2026 |
| `BINST-protocol` | `main` (`fd336bc`) | 126 | 4 | 122 passed, 23 December 2026 |
| `binst-pilot` | `main` (`9f15859`) | 24 | 0 | 24 passed, 23 December 2026, on Hardhat's simulated network with the compiler taken from the npm package `solc` 0.8.24 |

The tests that are not run by default require a network or a local Bitcoin node.

## Coverage by crate, BINST-protocol

| Crate | Tests | Subject |
|---|---|---|
| `binst-decoder` | 59 | Storage slots, value decoding, spending policies, and a pipeline from a synthetic proof to entities |
| `binst-evm` | 22 | Encoding of calls. Four tests query Citrea testnet |
| `binst-inscription` | 21 | Envelopes, bodies, and validation of examples against the schema |
| `citrea-decoder` | 7 | Payloads. One uses a commitment from testnet4 |
| `binst-btc` | 9 | Transaction construction, including the position of the parent |
| `citrea-scanner` | 8 | Responses of the Citrea RPC; argument checks of `binst inscribe` |

## Contract tests

The ten tests of the current contracts cover: creation of an instance and its link to an inscription ID; indexing by definition; separation of instances of different definitions; storage of steps; sequential execution and completion; a rejected step not advancing; refusal to execute after completion; payment; reading a step's record; and default values of the migration fields.

The fourteen tests of the superseded contracts cover institutions, members, definitions, instances and Bitcoin identifiers.

## What is not tested

| Subject | Remark |
|---|---|
| Restriction of callers in `BINSTProcess` | There is none to test. An earlier edition listed a test for it that did not exist |
| Instances whose steps differ from the definition | No component makes the comparison |
| Decoding of current Citrea proofs | The tests use synthetic data in the former format |
| Verification of validity proofs | Not implemented |
| Browser interface with each wallet | Checked by hand, incompletely |
| Reorganisations | No automated test |
| Behaviour of an indexer that returns false data | No automated test |

A passing suite shows that the code behaves as its authors intended in the cases considered. It is not an audit.

## Execution

```bash
# BINST-protocol
cargo test --workspace
cargo test --workspace -- --ignored     # requires network access

# binst-next
cargo test --lib

# binst-pilot
npm install
npx hardhat test
```
