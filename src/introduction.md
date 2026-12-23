# Introduction

## Abstract

BINST (Bitcoin Institutions) is a metaprotocol for recording institutions and their procedures on Bitcoin. An institution and each of its process definitions are represented by Ordinals inscriptions; the execution of a process is recorded by a smart contract on a layer-2 network, currently the Citrea testnet, which cites the definition it executes. This book specifies the data model, states the assumptions under which each property holds, and reports which parts are implemented, on which network, and with what evidence.

The implementation is a pilot. It runs on test networks, has not been audited, and does not yet enforce who may execute a step of a process.

## Research question

An institution, for the purposes of this work, is a named entity that some party controls, that publishes procedures, and that keeps a record of carrying them out. The question is which of these functions can be anchored to Bitcoin without changing its consensus rules, and what each one costs in trust.

The question is divided into ten properties. They are used throughout the book to report results.

| | Property | Statement |
|---|---|---|
| P1 | Persistent identity | The institution has an identifier that no party can reassign or remove |
| P2 | Provenance | A process definition can be attributed to the party that controlled the institution when it was published |
| P3 | Exclusive, transferable control | At any time exactly one key or script controls the institution, and control can be transferred |
| P4 | Availability of definitions | The full text of institutions and definitions can be obtained from Bitcoin data |
| P5 | Independent discovery | A reader can find and verify the records without a designated indexer |
| P6 | Verifiable membership | Membership and roles can be verified by a third party |
| P7 | Authorised execution | Only a party authorised by the institution can execute a step |
| P8 | Verifiable execution | The history of a process can be verified without trusting its operator |
| P9 | Independence from the L2 | The institution survives the loss or replacement of the execution layer |
| P10 | Resistance to quantum adversaries | The properties above hold against an adversary with a cryptographically relevant quantum computer |

## Summary of results

As of 23 December 2026:

- **P1, P2, P3 and P4 are met** on Bitcoin testnet4, under the assumptions in [Threat Model and Assumptions](./protocol/threat-model.md). P2 depends on the Ordinals indexing rules, which Bitcoin consensus does not enforce.
- **P5, P8 and P9 are met in part.** A reader can run an Ordinals indexer, but the application uses a third-party one by default. L2 execution is recorded and its commitments reach Bitcoin, but no BINST tool verifies the validity proofs. Identity and definitions are independent of the L2; execution state is not.
- **P6 is experimental.** Roles are signed statements bound to the institution's holder. The application displays them; no contract enforces them.
- **P7 is not met.** Any address can execute a step of any instance.
- **P10 is not met.** The pilot holds inscriptions in Taproot outputs, whose public keys are visible. No output type available on Bitcoin today gives full protection.

[Status of the Components](./protocol/status.md) gives the evidence for each entry. [Limitations and Open Questions](./protocol/open-questions.md) collects what remains to be resolved.

## Contribution

BINST does not introduce a consensus change, a token or a new chain. It combines existing mechanisms: Ordinals inscriptions with the parent-child provenance rule, a JSON schema carried under the metaprotocol identifier `binst`, a contract that records step execution against a cited inscription, and a set of clients and parsers. The contribution is the composition, together with an account of which guarantees survive it.

## Reading order

[Terms and Notation](./protocol/glossary.md) defines the vocabulary. [System Model](./protocol/architecture.md) describes the components and their relations. The Protocol part follows the life of an institution. The Bitcoin Layer part gives the mechanisms in detail. The Implementation part documents the code.

## Source repositories

| Repository | Contents |
|---|---|
| [BINST](https://github.com/Bitcoin-Institutions/BINST) | Project overview |
| [BINST-protocol](https://github.com/Bitcoin-Institutions/BINST-protocol) | Schema, Rust parsers and command-line tool |
| [binst-next](https://github.com/Bitcoin-Institutions/binst-next) | Web application (current) |
| [binst-pilot](https://github.com/Bitcoin-Institutions/binst-pilot) | Smart contracts and scripts |
| [binst-pilot-docs](https://github.com/Bitcoin-Institutions/binst-pilot-docs) | This book |
