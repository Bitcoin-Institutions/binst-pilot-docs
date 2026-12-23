# Web Application

The current application is [`binst-next`](https://github.com/Bitcoin-Institutions/binst-next), written in Rust, compiled to WebAssembly and served as a static page with one proxy function for the indexer. It operates on Bitcoin testnet4 and Citrea testnet. A first application, in a private repository, is superseded.

## Functions

| Function | Status |
|---|---|
| Display an institution, its definitions and their instances | Implemented |
| Create an institution; publish a definition | Implemented. Exercised with an external signer on regtest. Not exercised with each browser wallet |
| Create an instance; execute a step | Implemented. Not exercised with each browser wallet |
| Sign with an external signer (*sign elsewhere*) | Implemented. Exercised with Bitcoin Core on regtest; a testnet4 run is recorded |
| Compose version 1 definitions from the step catalog | Experimental |
| Check evidence for a step | Experimental. See [Step Types and Evidence](../protocol/step-catalog.md) |
| Display and verify roles on Nostr | Implemented |
| Designate an issuer key; award and revoke roles | Experimental |
| Issue and transfer role tokens on Arkade | Experimental, on signet |
| Use own servers for Bitcoin and Citrea data | Implemented. `ord` and esplora exercised on regtest |
| Authorisation of steps by a Bitcoin key; treasury; spending policy with covenants | Proposed |

## Signing

Apart from the Arkade prototype, the application holds no long-term key of the user. It uses two kinds of account:

| Network | Request | Signers |
|---|---|---|
| Bitcoin | A PSBT | Browser wallets detected in the page, or an external signer |
| Citrea | `eth_sendTransaction` | Browser wallets that announce themselves by EIP-6963, or that inject a provider |

In *sign elsewhere* mode the user imports an account descriptor. The application prepares the PSBT and transfers it by file, text or a sequence of QR codes. The signed result returns by the same means. The application checks that the returned transaction is the one it sent. This mode allows hardware wallets and wallets on another device, and shows the user the transaction outside the web page.

On Bitcoin, the page itself signs one kind of input: the one that spends a commit output, with the [one-time key](../bitcoin/mempool-consolidation.md) generated for the inscription. In the Arkade prototype it signs signet transactions with the stored key described below.

## Keys stored in the browser

| Key | Purpose | Exposure |
|---|---|---|
| One-time reveal key | Recovery of a commit output | Unencrypted in local storage until the reveal is confirmed. It controls the reveal fee plus 546 sat |
| Arkade recovery phrase, one per institution | The signet prototype | Unencrypted in local storage, without expiry. It controls signet coins and role tokens |

## Data sources

| Data | Default | Replaceable by the user |
|---|---|---|
| Inscriptions, holders, parents | UniSat API, through the application's proxy | `ord` |
| Unspent outputs, broadcast | mempool.space | esplora or mempool |
| L2 state | Citrea's public RPC | Any Citrea RPC |
| Roles | Three public Nostr relays | Not in *Settings*. Only by editing an entry in local storage, which is intended for tests |

The application displays what the sources report. It verifies signatures on role events and evidence. It does not verify Bitcoin block headers or inclusion proofs for inscriptions, or the state reported by the Citrea node.

## Loading an institution

1. The institution's record and current holder, from the indexer.
2. The inscriptions at the addresses where children are expected.
3. The body of each candidate, and its validated parent.
4. For each definition, the instances that cite it, from the factory.
5. The state of each instance. At most 24 instances are read per definition.

Each stage reports a failure of its main query. An individual definition or instance that cannot be read, or a failed search of a secondary address, is omitted without notice, so a list may be incomplete.

## Local execution

Requirements: a Rust toolchain with the target `wasm32-unknown-unknown`, [Trunk](https://trunkrs.dev/) and Node.js 22.

```bash
cargo test --lib                 # unit tests
node scripts/dev-proxy.mjs       # indexer proxy on port 8787
trunk serve --port 8090
```

`Cargo.toml` redirects the protocol crates to a local checkout of BINST-protocol at `../../binst-protocol`. The instructions in the repository state that the redirection can be removed. The application was last built against a local version of the crates, and compatibility with the `main` branch has not been confirmed for this edition.
