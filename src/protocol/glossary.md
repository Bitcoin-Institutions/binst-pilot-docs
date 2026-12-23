# Terms and Notation

The terms below have one meaning throughout the book. Where an earlier document used another word, it is given in parentheses.

## Entities

**Institution.** A named entity represented by an inscription whose body has `type: "institution"`. It is identified by its inscription ID.

**Process definition** (process template). An ordered list of steps published by an institution as a child inscription with `type: "process_template"`. The schema and the contracts keep the word *template*; the application uses *definition*.

**Step.** An element of a definition: a name, an action type and, in version 1, a step type from the catalog, a role and parameters.

**Instance.** One execution of a definition, held by one `BINSTProcess` contract on the L2.

**Holder.** The party able to spend the unspent output that carries the institution's inscription. The holder controls the institution. This is a fact about the current state of the UTXO set.

**Declared admin key.** The value of the field `admin` in the institution's body. It is a statement made when the institution was inscribed and does not change. It coincides with the holder's key only for as long as the inscription has not moved, and since 17 November 2026 the inscription contains no proof that the key consented.

**Member, role.** A public key to which the institution's bound issuer key has awarded a role. See [Membership and Roles](./flow-membership.md).

## Mechanisms

**Inscription.** Data placed in the witness of a Taproot script-path spend and associated with one satoshi by the Ordinals protocol.

**Inscription ID.** `<txid>i<n>`, where `txid` is the reveal transaction and `n` counts the inscriptions within it from zero. It is not an output index.

**Commit, reveal.** The two transactions that create an inscription. The commit creates an output committing to a script; the reveal spends it and thereby publishes the script.

**Envelope.** The unexecuted script fragment `OP_FALSE OP_IF … OP_ENDIF` that holds the inscription's fields.

**Parent, child.** An inscription is a child of another if its envelope names the parent (tag 3) and its reveal transaction spends the output that carries the parent.

**Verified child.** A child for which both conditions hold, as reported by an Ordinals indexer. **Declared child:** an inscription whose body names an institution but which does not satisfy the parent-child rule.

**Reveal key.** The key that signs the commit output's script path. In the web application since November 2026, it is generated for one inscription only and is unrelated to the holder's key. Before that, and still in the library `binst-btc`, it is the key named in `admin`.

**Spending policy.** A set of conditions for spending the output that carries an inscription. **Vault address:** an address declared in an institution's body. In the pilot the two are distinct: the inscription is not held at the vault address.

## Execution layer

**L2.** A network that executes transactions outside Bitcoin and publishes data to it. In the pilot, Citrea.

**Soft confirmation, committed, proven.** The three stages of an L2 block on Citrea: ordered by the sequencer; covered by a sequencer commitment confirmed on Bitcoin; covered by a batch proof that Citrea's full nodes accept. No stage is a check performed by Bitcoin's consensus rules.

**Validity proof.** A succinct proof that an L2 state transition followed the rules of the L2. **Mock proof:** a placeholder without cryptographic validity, which Citrea's software permits on test networks.

**Data availability (DA).** The use of Bitcoin transactions to publish L2 commitments, proofs and state differences.

## Notation

| Notation | Meaning |
|---|---|
| `H` | A nothing-up-my-sleeve (NUMS) point: a public key for which no party is known to hold a private key |
| `Q = P + t·G` | Taproot output key: internal key `P` tweaked by `t`, the hash of `P` and the script tree root |
| `sat`, `vB` | Satoshi; virtual byte (one quarter of a weight unit, rounded up per transaction) |
| `0x…0200` | An address abbreviated in the middle |

The words *must*, *should* and *may* describe requirements of the protocol only on the pages that specify formats.
