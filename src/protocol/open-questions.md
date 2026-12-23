# Limitations and Open Questions

The list separates limitations of the pilot, which work would remove, from questions of design, which require a decision, and from limits of the approach, which neither would remove.

*As of 23 December 2026.*

## Limitations of the implementation

| | Limitation | Effect | Property |
|---|---|---|---|
| L1 | Any address can execute any step | An instance's record has no authority | P7 |
| L2 | The factory accepts any inscription ID and any steps | An instance may misrepresent the definition it cites | P7 |
| L3 | The application does not compare an instance's steps with the definition, and labels the records with the definition's step names | L2 is not visible to the reader | P7 |
| L4 | Payments to `executeStepWithPayment` cannot be withdrawn | Loss of funds | None |
| L5 | A rejected step can be executed again and replaces the earlier record in storage | The history must be read from events | P8 |
| L6 | The decoder supports neither `BINSTProcess` nor the current proof format | Execution cannot be reconstructed from Bitcoin | P8, P9 |
| L7 | No tool verifies validity proofs | Reliance on a Citrea node | P8 |
| L8 | The transaction builder on `main` of BINST-protocol orders the parent second | Loss of the institution at reveal fees of 546 sat or more | P3 |
| L9 | The current contracts are not on the `main` branch of `binst-pilot` | The deployed code is hard to find | None |
| L10 | The application writes a field, `vault`, that the schema forbids | Bodies created with it fail validation | P4 |
| L11 | The factory returns unbounded lists | Reading may fail as the lists grow | P5 |
| L12 | `ln.preimage-reveal` evidence is not bound to an instance | One published preimage verifies the step in every instance of the definition | P8 |
| L13 | No independent audit | Undetected defects | All |

## Open questions of design

**Q1. Should an institution's creation prove the declared key?** The one-time reveal key made signing possible with ordinary wallets and removed the signature by the key in `admin`. A proof could be restored by a BIP-322 signature in the body, or the field could be redefined as informative.

**Q2. Should the inscription be held under a spending policy?** The policy would allow recovery from the loss of a key. It would limit publication to once per 144 blocks for the admin alone, and complicate discovery. See [Spending Policies](../bitcoin/taproot-vault.md#cost-of-adoption).

**Q3. What is the meaning of the field `vault`?** At present it declares an address with no defined use.

**Q4. How does a contract learn who holds the institution?** Authorisation by the holder requires the L2 to follow a Bitcoin output. A proof of inclusion shows that a transaction occurred, and not that a later one did not.

**Q5. How are amendments and withdrawals expressed?** There is no convention for replacing a definition, changing a description or closing an institution.

**Q6. Should a definition survive a transfer?** Definitions published by a former holder remain verified children. A reader may need to know which ones the current holder endorses.

**Q7. May an instance be written on more than one network?** The rule is one writer. An alternative with explicit hand-over has been drafted and not adopted. See [State Across Several L2s](./cross-chain.md).

**Q8. Is recording execution on Bitcoin useful?** The schema defines three types that would do so at the cost of one inscription per record. They should be implemented or removed.

## Limits of the approach

- **Interpretation.** Provenance depends on readers who apply the same indexing rules. Bitcoin does not enforce them.
- **Permanence.** Errors and unlawful or personal content cannot be removed.
- **Transparency.** All records are public. The protocol offers no confidentiality.
- **Identity.** The protocol relates records to keys. The relation of a key to a person or a legal entity must be established elsewhere.
- **Truth.** A signature shows who made a statement. It does not show that the statement is true.
- **Cryptographic assumptions.** See [Quantum Adversaries](../bitcoin/post-quantum.md).
