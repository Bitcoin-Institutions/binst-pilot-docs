# Spending from a Policy Output

*Status: specified. This page describes the use of the policy in [Spending Policies for the Inscription](./taproot-vault.md), which the pilot does not deploy.*

## Admin path

Precondition: the output is at least 144 blocks old.

1. Build a transaction of version 2 or higher in which the input that spends the output has `nSequence = 144`.
2. Place that input first, and make the first output return its full value to the next policy output, or to the recipient.
3. Pay the fee from a later input.
4. Provide the witness: signature by `admin`, leaf script, control block.

Consensus rules check the signature, the age of the output (BIP 68 and BIP 112) and that the leaf belongs to the committed tree.

## Committee path

1. Two members agree on the transaction and check its outputs.
2. Each signs the same transaction. A PSBT (BIP 174, with the Taproot fields of BIP 371) allows them to do so independently.
3. Provide the witness: one element per key in reverse order of the script, empty for the member who did not sign; leaf script; control block.

There is no delay. Coordination between members, and the authentication of a request to sign, are outside the protocol.

## Timelock after a transfer

Each spend creates an output of age zero, so the admin path is closed for 144 blocks after every use. The committee path remains open.

## Transfer of several outputs

Bitcoin transactions are atomic: a transaction with several inputs is confirmed entirely or not at all. A holder may therefore move the institution and any outputs carrying definitions in one transaction. Inputs and outputs should have equal values and the same order, so that each inscribed satoshi reaches the corresponding output.

It is not necessary to transfer the definitions in order to transfer control. See [Transfer of Control](../protocol/flow-admin-transfer.md#effects).

## Changing the policy

The policy of an output is fixed when the output is created. Replacing a committee member or rotating the admin key requires a spend to a new policy output.
