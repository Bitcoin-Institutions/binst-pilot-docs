# Process Definition and Execution

## Publishing a definition

*Status: implemented on testnet4.*

The holder publishes a definition as a child inscription. The procedure is the one for [creating an institution](./flow-create-institution.md), with three differences:

- the envelope names the institution as parent;
- the reveal has a second input that spends the output carrying the institution, and a second output that returns it to the holder at its full value;
- the holder's wallet signs twice: the commit, and the parent input of the reveal.

The second signature is what makes the definition attributable. An example on testnet4 is transaction [`0972cfb9…3c4d`](https://mempool.space/testnet4/tx/0972cfb969c1b17f80ab29352f3dbd331c5e82962b2e1b53f3deab1f95a23c4d): input 0 spends output 0 of the institution's reveal, and output 0 returns 546 sat to the same address.

A definition cannot be edited or withdrawn. A revised procedure is a new definition, and the protocol does not yet specify how the new one refers to the one it replaces.

## Creating an instance

*Status: implemented on Citrea testnet.*

```solidity
factory.createInstance(templateInscriptionId, stepNames, stepActionTypes)
```

The factory deploys a `BINSTProcess` contract that stores the inscription ID, a copy of the steps and the caller's address as `creator`.

The steps are supplied by the caller. The contract cannot read the inscription, and it does not verify the ID. The copy in the contract is therefore evidence of what the caller submitted. A reader should compare it with the inscription.

## Executing a step

*Status: implemented on Citrea testnet, without access control.*

```solidity
instance.executeStep(status, data)            // status: 1 Completed, 2 Rejected
instance.executeStepWithPayment(data)         // payable; always Completed
```

The contract stores, for the current step, the status, the caller's address, the string `data` and the block timestamp, and emits `StepExecuted`. If the status is `Completed` the index advances; after the last step the instance is marked complete.

What the contract enforces:

- steps are recorded in order, one at a time;
- no step is recorded after completion;
- the recorded actor is the account that sent the transaction.

What it does not enforce, by omission:

| Behaviour | Consequence |
|---|---|
| Any account may call either function | A stranger can advance or complete an instance |
| `data` is not examined | A step may be marked complete without evidence |
| `Rejected` does not advance the index or stop the instance | A rejected step may be executed again. The later record replaces the earlier one in storage; the earlier one remains in the event log |
| cBTC sent with `executeStepWithPayment` cannot be withdrawn | There is no function to release it. Funds sent this way are locked permanently |

These are properties of a pilot contract on a test network. It must not be used where the outcome of a process has value.

## Execution against a definition

The relation between the two records can be summarised as follows. Let *D* be the steps in the inscription and *C* the steps in the contract.

- If *C* = *D*, the instance follows the published definition.
- If *C* ≠ *D*, it does not, whatever ID it cites.
- In neither case does the instance show that the institution took part.

The application shows the instances that cite a definition, and does not yet report whether *C* = *D*. It labels each record with the step name from *D*. If the two differ, records appear under names that the contract does not contain.

## Settlement

An L2 transaction passes through the stages described in [L2 Data on Bitcoin](../bitcoin/batch-proofs.md): soft confirmation, committed, proven. Until the block is committed, its order depends on the sequencer alone.
