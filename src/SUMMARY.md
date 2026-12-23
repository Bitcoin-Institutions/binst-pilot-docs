# Summary

[Introduction](./introduction.md)

---

# Foundations

- [Status of the Components](./protocol/status.md)
- [Terms and Notation](./protocol/glossary.md)
- [System Model](./protocol/architecture.md)
    - [Layers](./protocol/three-layers.md)
    - [Threat Model and Assumptions](./protocol/threat-model.md)
    - [Control of an Institution](./protocol/authority-model.md)
    - [Anchoring States](./protocol/anchoring-lifecycle.md)

# Protocol

- [Inscription Schema](./protocol/inscription-schema.md)
- [Operations and Where They Are Recorded](./protocol/read-write-phases.md)
- [Creating an Institution](./protocol/flow-create-institution.md)
- [Process Definition and Execution](./protocol/flow-process-execution.md)
    - [Step Types and Evidence](./protocol/step-catalog.md)
- [Membership and Roles](./protocol/flow-membership.md)
- [Transfer of Control](./protocol/flow-admin-transfer.md)
- [Changing the Execution Layer](./protocol/flow-switching-l2s.md)
    - [State Across Several L2s](./protocol/cross-chain.md)

# Bitcoin Layer

- [Inscriptions as Entity Records](./bitcoin/ordinals.md)
    - [Provenance](./bitcoin/provenance.md)
    - [Commit and Reveal](./bitcoin/mempool-consolidation.md)
    - [UTXO Handling](./bitcoin/sat-isolation.md)
- [Spending Policies for the Inscription](./bitcoin/taproot-vault.md)
    - [Spending from a Policy Output](./bitcoin/vault-unlock.md)
    - [Loss and Recovery](./bitcoin/degradation.md)
    - [Use of Taproot](./bitcoin/taproot-coverage.md)
    - [Quantum Adversaries](./bitcoin/post-quantum.md)
- [L2 Data on Bitcoin](./bitcoin/batch-proofs.md)
    - [Citrea Transaction Format](./bitcoin/citrea-da-format.md)
    - [Decoding Procedure](./bitcoin/decoding-procedure.md)
- [Discovery](./bitcoin/discovery.md)
- [Transaction Sizes and Cost](./bitcoin/cost-analysis.md)
- [Runes: an Unimplemented Membership Design](./bitcoin/runes.md)

# Implementation

- [Smart Contracts](./implementation/contracts.md)
- [Protocol Crates (Rust)](./implementation/taproot-reader.md)
    - [The BitcoinIdentity Type](./implementation/bitcoin-identity.md)
- [Web Application](./implementation/webapp.md)
- [Dependencies](./implementation/dependencies.md)
- [Scripts](./implementation/scripts.md)
- [Networks and Addresses](./implementation/infrastructure.md)
- [Tests](./implementation/tests.md)

---

[Limitations and Open Questions](./protocol/open-questions.md)
[Application Domains](./use-cases.md)
[Contributing](./contributing.md)
[References](./references.md)
