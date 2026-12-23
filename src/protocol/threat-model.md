# Threat Model and Assumptions

A guarantee in this book holds under the assumptions listed here and against the adversaries described here. A property that holds only under an additional assumption says so where it is stated.

## Assets

1. **Control of the institution**: the ability to spend the output that carries its inscription.
2. **Integrity of definitions**: that a definition attributed to an institution was published by its holder.
3. **Integrity of the execution record**: that the steps shown for an instance were executed as shown.
4. **Integrity of roles**: that a role was awarded by the institution and has not been revoked.
5. **Availability** of each of the above to a reader.

## Assumptions

| | Assumption | Used by |
|---|---|---|
| A1 | No adversary controls a majority of Bitcoin's hash rate for longer than the confirmation depth a reader requires. On testnet4 this assumption is weak: hash rate is low and reorganisations are inexpensive | P1 to P4 |
| A2 | SHA-256 is collision resistant, and discrete logarithms on secp256k1 are infeasible to compute | P1 to P8 |
| A3 | Readers apply the Ordinals protocol rules, in particular satoshi numbering and the parent-child rule, and do so consistently | P2, P3, P5 |
| A4 | The holder keeps the private key secret and does not spend the output by accident | P3 |
| A5 | At least one accessible node retains the witness data of the blocks concerned | P4, P5 |
| A6 | Bitcoin's consensus and relay rules continue to admit inscription envelopes | New inscriptions; not those already confirmed |
| A7 | The L2's sequencer eventually includes a submitted transaction | Liveness of execution |
| A8 | The L2 node that a reader queries follows the L2's rules and answers honestly | P8, as implemented |
| A9 | The validity proofs published by the L2 are sound, and its upgrade authority is honest | P8, in principle |
| A10 | At least one queried relay returns the role events that exist | P6 |

Assumption A6 has been contested. [BIP 110](https://github.com/bitcoin/bips/blob/master/bip-0110.mediawiki), a proposal for a temporary soft fork, would have invalidated tapscripts that execute `OP_IF` and pushes above 256 bytes, and with them the envelope that BINST uses. Its status was *Closed* on 23 December 2026.

Assumption A9 includes governance. Citrea's light-client circuit accepts a new program identifier for batch proofs when it is signed by three of five members of a security council ([source](https://github.com/chainwayxyz/citrea/blob/nightly/docs/da.md)).

## Adversaries

**Outsider.** Can publish inscriptions, submit L2 transactions and publish Nostr events. Cannot sign for keys that it does not hold.

- *Can* inscribe an institution with the same name, copy a definition, or name someone else's institution in a body. A reader distinguishes these by inscription ID and by the parent-child rule.
- *Can* create an instance that cites any definition, with steps of its choosing, and execute the steps of any instance. This is the principal weakness of the pilot.
- *Can* send any number of instances to the public factory. `getAllInstances` and `getTemplateInstances` return unbounded arrays and may become too large to read.

**Former holder.** Held the institution in the past.

- *Cannot* publish new verified children after transferring it.
- *Has* published definitions that remain verified children. A reader who needs the current holder's endorsement must obtain it separately.
- *Loses* the binding of its Nostr key: the application accepts a binding only from the current holder.

**Malicious indexer.** Answers the application's queries.

- *Can* omit records, report a wrong holder, or present a declared child as verified. The application does not verify an indexer's answer against Bitcoin.
- *Mitigation*: the reader can configure an `ord` server of their own.

**Malicious L2 node or operator.** Answers contract queries or orders L2 transactions.

- *Can* report false state to a client that has no other source, or delay a transaction.
- *Cannot* produce a false state transition that an honest Citrea full node accepts, under A9.

**Malicious relay.** Stores role events.

- *Can* withhold events. Withholding a revocation makes a revoked role appear valid.
- *Cannot* alter or fabricate a signed event.

**Compromise of the application's host.** The application is a web page. A party that alters it can change what the user is asked to sign. The *sign elsewhere* mode, in which an external wallet displays the transaction before signing, reduces this risk but does not remove it.

**Quantum adversary.** See [Quantum Adversaries](../bitcoin/post-quantum.md).

## Out of scope

The protocol does not address the legal standing of an institution, the identity of the persons behind keys, the truth of statements made in a step's data, or confidentiality. All records are public. Personal data should not be inscribed or stored in a step, because neither can be deleted.
