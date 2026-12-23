# Dependencies

This page lists the external components on which the implementation relies, and what a failure or compromise of each would affect.

## Libraries

| Library | Version | Used by | For |
|---|---|---|---|
| [`bitcoin`](https://crates.io/crates/bitcoin) (rust-bitcoin) | 0.32 | Web application, `binst-btc`, `citrea-decoder` | Transactions, scripts, PSBT, Taproot |
| [`miniscript`](https://crates.io/crates/miniscript) | 13 | `binst-decoder` | Compilation of spending policies |
| [`k256`](https://crates.io/crates/k256) | 0.13 | Web application | Signature and curve arithmetic in evidence checks |
| [`borsh`](https://crates.io/crates/borsh) | 1 | `citrea-decoder` | Citrea's serialisation |
| [`wasm-bindgen`](https://crates.io/crates/wasm-bindgen), `web-sys`, `js-sys` | 0.2, 0.3, 0.3 | Web application | Interface to the browser |
| [Hardhat](https://hardhat.org/) | 3 | `binst-pilot` | Compilation and tests of contracts |
| [viem](https://viem.sh/) | 2 | `binst-pilot` | Scripts |

The Arkade SDK and three.js are included in the web application's repository as files, with their hashes and origin recorded in its `PROVENANCE.md`.

## Services

| Service | Role | Effect of failure | Effect of dishonesty |
|---|---|---|---|
| UniSat | Default inscription indexer | Institutions cannot be displayed; the parent cannot be located | False holder, parent or omission |
| mempool.space | Default source of outputs, and broadcast | Transactions cannot be built or sent | Omission of outputs; delay |
| Citrea public RPC | Default source of L2 state | Instances cannot be displayed or executed | False state |
| Citrea sequencer | Ordering of L2 transactions | Execution stops | Delay or omission of transactions |
| Nostr relays | Storage of role events | Roles cannot be displayed | Omission, including of revocations |
| Arkade operator | Signet prototype | Role tokens cannot be moved | Omission or refusal |
| Host of the web page | Delivery of the application | The application is unavailable | Altered code, which could present false transactions for signing |

The first three can be replaced by the reader's own servers.
