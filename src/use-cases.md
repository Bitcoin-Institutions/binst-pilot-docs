# Application Domains

The data model is generic: a party publishes an ordered procedure and a record is kept of its execution. This page describes the kinds of procedure for which that model may be suitable, and those for which it is not. The examples are illustrative. None has been carried out with real participants.

## Characteristics of a suitable procedure

1. It has a fixed sequence of steps.
2. Third parties have an interest in verifying that the published procedure was followed.
3. The record may be public.
4. The parties can manage cryptographic keys.
5. The cost of a Bitcoin transaction for each new procedure, and an L2 transaction for each step, is acceptable.

## Examples

| Domain | Institution | Definition | What a third party could verify |
|---|---|---|---|
| Public administration | Licensing office | Received, reviewed, decided | That the published stages were followed, in order |
| Associations | Members' association | Dues paid, receipt issued, role awarded | That a payment and an award are linked |
| Grant-making | Foundation | Proposal, vote, disbursement, report | That a disbursement followed a recorded vote |
| Standards and certification | Testing body | Sample, test, report, certificate | The sequence and the time of each record |

In the pilot each of these would be a demonstration, since any party can execute any step.

## Unsuitable uses

- **Procedures that involve personal data.** Records are public and permanent. Identity checks, medical processes and personnel matters should not be recorded in this form, even as references, if the reference identifies a person.
- **Procedures that depend on discretion or change during execution.** The sequence is fixed when the instance is created.
- **Transfer of value.** The pilot contracts have known defects in handling payments.
- **Proof of facts outside the system.** A record that a sample was tested shows that a key made that statement.
- **Substitution of a legal register.** The protocol has no legal effect by itself.

## Comparison with simpler means

A signed document published on a website, with its hash timestamped on Bitcoin, provides authorship and existence at a time. It is simpler and less costly. The additional properties offered by BINST are a transferable identity independent of a domain name, attribution of definitions through that identity, and a public ordered record of execution. An organisation that needs none of these does not need the protocol.
