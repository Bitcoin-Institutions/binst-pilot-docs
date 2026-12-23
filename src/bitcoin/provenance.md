# Provenance

## Question

A definition states in its body that it belongs to institution *I*. What establishes that the holder of *I* published it?

## Three kinds of evidence

| | Evidence | What an adversary needs to forge it |
|---|---|---|
| E1 | The body contains `institution_id: I` | Nothing. The field is text |
| E2 | The envelope names *I* in the parent field (tag 3) | Nothing. The field is data in the witness |
| E3 | The reveal transaction spends the output that carries *I* | A signature by the holder's key |

E1 and E2 are declarations. E3 is a fact established by Bitcoin's consensus rules: the transaction could not have been confirmed without satisfying the script of the spent output.

The [Ordinals provenance rule](https://docs.ordinals.com/inscriptions/provenance.html) recognises a parent only if E2 and E3 both hold. BINST adopts the rule, and requires in addition that the body name the same institution (E1).

> **Definition.** An inscription *D* is a *verified child* of institution *I* if its envelope names *I* as parent, its reveal transaction spends the output that carries *I*, and its body contains `institution_id: I`.

## What the rule establishes

If *D* is a verified child of *I*, then the party able to spend the output carrying *I* at the time of the reveal authorised the transaction that created *D*. This requires that the signature commits to the whole transaction, which is the case for the signatures that wallets produce by default.

It does not establish:

- that the *current* holder endorses *D*. The institution may have changed hands since;
- that the holder read the body. A holder who signs a transaction prepared by someone else authorises whatever it contains;
- that the key in the institution's field `admin` was involved.

## What enforces it

The spend is enforced by consensus. That the spent output "carried" *I* follows from the Ordinals numbering of satoshis, which consensus does not enforce. If indexers disagreed about the location of a satoshi they would disagree about provenance. A reader who wishes to avoid reliance on another party's index can run `ord` against their own node.

## Verification in practice

**By an indexer.** The application asks its indexer for the validated parents of each candidate inscription. It uses only the list of validated parents. A field that merely repeats tag 3 is ignored.

**By hand.** Let *R* be the reveal transaction of *D*, which is the part of its ID before `i`.

1. Obtain *R* and list its inputs.
2. Determine the output that carried *I* immediately before *R*. For the first child this is the output created by the reveal of *I*. For later children it is the output to which the previous transaction returned it.
3. Check that this output is an input of *R*.
4. Decode the envelope and check tag 3 and the body.

Example on testnet4:

```text
Institution I   8c511a20…6145d i0      reveal output 0 carries I
Definition D    0972cfb9…23c4d i0

Transaction 0972cfb9…23c4d, block 158,993
  input 0   8c511a20…6145d : 0     546 sat    one witness element (signature)
  input 1   90a9be34…2f129 : 0   3,676 sat    three witness elements (envelope)
  output 0                         546 sat    returns I to its address
  output 1                         546 sat    carries D
```

Input 0 is the output that carried *I*, so condition E3 holds. The transaction can be inspected [here](https://mempool.space/testnet4/tx/0972cfb969c1b17f80ab29352f3dbd331c5e82962b2e1b53f3deab1f95a23c4d); it was read for this edition on 23 December 2026.

## Presentation in the application

| Label | Condition |
|---|---|
| Verified child | The indexer reports *I* as a validated parent |
| Declared, unverified | The indexer reports no parent, and the body names *I* |
| Pending | Broadcast from this browser and not yet indexed |

A declared definition may be genuine, for example if it was created with a tool that omitted the spend. The first web application produced such inscriptions. They cannot be repaired. The remedy is to publish the definition again.

## Completeness

The indexer used by default offers no query for the children of an inscription. The application searches the addresses at which children are likely to be held: the holder's, the one derived from the field `admin`, and that of the connected wallet. A verified child held elsewhere is not found. The absence of a definition from the list is therefore not evidence that it does not exist.
