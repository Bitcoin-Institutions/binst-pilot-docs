# Contributing

The project is developed in public repositories of the [Bitcoin-Institutions](https://github.com/Bitcoin-Institutions) organisation.

## Where contributions are needed

The [list of limitations](./protocol/open-questions.md) is the best starting point. The items with the greatest effect on what the protocol can claim are:

| Item | Repository | Skills |
|---|---|---|
| Access control for execution | `binst-pilot` | Solidity, BIP-322 |
| Comparison of an instance's steps with the definition | `binst-next` | Rust |
| Decoding of `BINSTProcess` and of current Citrea proofs | `BINST-protocol` | Rust |
| Independent review of contracts and transaction construction | All | Security |

## Preparing the environment

```bash
# Protocol crates
git clone https://github.com/Bitcoin-Institutions/BINST-protocol
cd BINST-protocol && cargo test --workspace

# Contracts
git clone -b wip/2026-10-local-work https://github.com/Bitcoin-Institutions/binst-pilot
cd binst-pilot && npm install && npx hardhat test

# This book
git clone https://github.com/Bitcoin-Institutions/binst-pilot-docs
cd binst-pilot-docs && mdbook serve
```

## Conventions for the documentation

1. A capability is described with a word from [Status of the Components](./protocol/status.md#status-words).
2. A guarantee is stated together with what enforces it and what it assumes.
3. A statement about an external system has a source and a date.
4. Page addresses are kept when a page is renamed.

A change to the code that alters a status should be accompanied by a change to the status page.

## Reporting a vulnerability

The repositories do not yet define a private channel for reports. Until one is published, do not describe an exploitable defect in a public issue. Contact the maintainers first.

## Licence

The source code is published under the MIT licence. See the `LICENSE` file in each repository.
