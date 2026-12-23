# Tests

This page states how many tests exist, what they cover and what they do not. Counts were obtained from the source on 23 December 2026. The suites were not executed for this edition; where a recorded run exists, it is cited.

## Counts

| Repository | Branch | Tests | Not run by default | Last recorded run |
|---|---|---|---|---|
| `binst-next` | `main` (`1d90552`) | 296 | 2 | 294 passed, 16 December 2026 |
| `BINST-protocol` | `main` (`637497e`) | 120 | 4 | Not recorded for this commit |
| `binst-pilot` | `main` (`201a69f`) | 14 | 0 | Not recorded |
| `binst-pilot` | `wip/2026-10-local-work` (`fc8b110`) | 24 | 0 | 24 passed on a substitute for Hardhat, 23 December 2026 |

The tests that are not run by default require a network or a local Bitcoin node.

## Coverage by crate, BINST-protocol

| Crate | Tests | Subject |
|---|---|---|
| `binst-decoder` | 59 | Storage slots, value decoding, spending policies, and a pipeline from a synthetic proof to entities |
| `binst-evm` | 22 | Encoding of calls. Four tests query Citrea testnet |
| `binst-inscription` | 21 | Envelopes, bodies, and validation of examples against the schema |
| `citrea-decoder` | 7 | Payloads. One uses a commitment from testnet4 |
| `binst-btc` | 6 | Transaction construction |
| `citrea-scanner` | 5 | Responses of the Citrea RPC |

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
