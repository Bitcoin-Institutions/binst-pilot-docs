# Status of the Components

This page is the reference for every statement about status in the book. Where another page or a README disagrees with it, this page is the one to correct first.

*State of the repositories on 23 December 2026.*

## Status words

| Word | Meaning |
|---|---|
| **Implemented** | Code is in a public repository, and tests or confirmed transactions exercise it |
| **Experimental** | Implemented, but not exercised end to end by a user, or dependent on a service in beta |
| **Specified** | A format or interface is defined; no BINST tool produces or consumes it in practice |
| **Proposed** | Described in a design document only |
| **Superseded** | Replaced by a later design; kept for readers of earlier material |

"Implemented" does not mean audited. No component has been audited.

## Bitcoin layer

| Component | Status | Network | Evidence |
|---|---|---|---|
| `institution` inscription | Implemented | testnet4 | Inscription [`8c511a20…6145di0`](https://mempool.space/testnet4/tx/8c511a203232ace2bf5c643a29b329720da1d840a01a94b0dc7cc3ae65c6145d), block 158,993 |
| `process_template` inscription (v0) | Implemented | testnet4 | Inscription [`0972cfb9…3c4di0`](https://mempool.space/testnet4/tx/0972cfb969c1b17f80ab29352f3dbd331c5e82962b2e1b53f3deab1f95a23c4d), same block; its first input spends the institution's output |
| `process_template` v1, citing the step catalog | Experimental | none | Schema and application support, unit tests; none inscribed that this edition could confirm |
| Parent-child provenance | Implemented | testnet4 | The transaction above |
| One-time reveal key | Implemented | regtest, testnet4 | Regression test on regtest with Bitcoin Core as signer; a testnet4 run is recorded by the project (reveals in blocks 164,634 and 164,679) |
| `process_instance`, `step_execution`, `state_digest` inscriptions | Specified | none | Schema and parser. A script can print the `ord` command for a `process_instance`; none is used |
| Spending policy for the inscription output (delay and committee) | Specified | none | The policy compiles to a descriptor (unit tests). No transaction uses it |
| Declared `vault` address | Implemented as a declaration | testnet4 | A field in the institution body. It does not protect the inscription |
| Runes membership token | Superseded | none | Optional field `membership_rune` in the schema; no code issues or reads a Rune |

## Execution layer

| Component | Status | Network | Evidence |
|---|---|---|---|
| `BINSTProcessFactory`, `BINSTProcess` | Implemented | Citrea testnet | Factory at `0x6a1d2adbac8682773ed6700d2118c709c8ce5000`. Sources are on branch [`wip/2026-10-local-work`](https://github.com/Bitcoin-Institutions/binst-pilot/tree/wip/2026-10-local-work) of `binst-pilot`, not on `main` |
| `Institution`, `ProcessTemplate`, `ProcessInstance`, `BINSTDeployer` | Superseded | Citrea testnet | First-generation contracts, on `main` of `binst-pilot` |
| Restriction of who may execute a step | Proposed | none | The deployed contract has no access control |
| Verification of step evidence by a contract | Proposed | none | [Step Types and Evidence](./step-catalog.md) |
| Migration of an instance to another L2 | Proposed | none | Two unused fields and one unused event in `BINSTProcess` |
| Use of an L2 other than Citrea | Proposed | none | [State Across Several L2s](./cross-chain.md) |

## Membership

| Component | Status | Network | Evidence |
|---|---|---|---|
| Roles as Nostr badges, bound to the holder by a BIP-322 signature | Experimental | Nostr relays | Reading and verification tested; binding and issuing not exercised with a wallet |
| Transferable role tokens on Arkade | Experimental | Arkade on signet | Prototype against a single operator in beta |
| Enforcement of roles on the L2 | Proposed | none | None |

## Tools

| Component | Status | Evidence |
|---|---|---|
| Web application ([binst-next](https://github.com/Bitcoin-Institutions/binst-next)) | Implemented for reading; writing with a browser wallet is experimental | 294 unit tests, last recorded run 16 December 2026 |
| First web application | Superseded | Private repository |
| `binst-inscription` (envelope and body parser) | Implemented | Unit tests |
| `binst-btc` (transaction builder) | Implemented, with a known defect on `main` | [Commit and Reveal](../bitcoin/mempool-consolidation.md#position-of-the-parent) |
| `citrea-decoder` (Citrea data on Bitcoin) | Implemented for the RISC Zero proof format | Citrea replaced that format in November 2026. See [L2 Data on Bitcoin](../bitcoin/batch-proofs.md#change-of-proof-system-november-2026) |
| `binst-decoder` (L2 state differences to contract fields) | Implemented for the superseded contracts only | It has no storage layout for `BINSTProcess` |
| Verification of validity proofs | Not implemented | The decoder extracts a proof's public output; it does not check the proof |

## Properties

| Property | Result | Enforced by | Principal limitation |
|---|---|---|---|
| P1 Persistent identity | Met | Bitcoin proof of work | Reorganisation before sufficient depth |
| P2 Provenance | Met | Ordinals indexing rule, over a Bitcoin signature | Not a consensus rule. Attributes a definition to the holder at the time of publication |
| P3 Control | Met | Bitcoin consensus over one unspent output | That the output stands for the institution is a convention |
| P4 Availability | Met | Bitcoin block data | Requires a node or service that retains witness data |
| P5 Discovery | In part | The reader's own `ord` index | The application defaults to a third-party indexer |
| P6 Membership | Experimental | Signatures (BIP-322, BIP-340) | Relays can withhold events, including revocations |
| P7 Authorised execution | Not met | Nothing | Any address can execute any step |
| P8 Verifiable execution | In part | L2 contract; Citrea full nodes | No BINST tool verifies proofs; testnet proofs may be mock proofs |
| P9 Independence from the L2 | In part | Separation of layers | Execution state cannot be moved |
| P10 Quantum adversaries | Not met | Nothing | Taproot output keys are public |
