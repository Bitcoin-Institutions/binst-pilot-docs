# Smart Contracts

*Status: implemented on Citrea testnet, not audited. The contracts have no access control and must not hold value.*

The execution layer consists of two Solidity contracts. Their sources are in [`contracts/process/`](https://github.com/Bitcoin-Institutions/binst-pilot/tree/wip/2026-10-local-work/contracts/process) on the branch `wip/2026-10-local-work` of `binst-pilot`. The `main` branch contains only the superseded contracts.

| Contract | Function | Deployment |
|---|---|---|
| `BINSTProcessFactory` | Creates instances and indexes them | Citrea testnet, `0x6a1d2adbac8682773ed6700d2118c709c8ce5000` |
| `BINSTProcess` | Holds one instance | One contract per instance |

There is no contract for an institution or a definition.

## BINSTProcessFactory

The factory exists because browser wallets do not readily send the bytecode of a new contract. It is not a registry of authority.

| Function | Selector | Description |
|---|---|---|
| `createInstance(string, string[], string[])` | `0x6f794b70` | Deploys an instance. Arguments: inscription ID, step names, action types |
| `getTemplateInstances(string)` | `0xb43bed00` | Instances that cite an inscription ID |
| `getUserInstances(address)` | `0xfceaae17` | Instances created by an address |
| `getInstanceCount()` | `0xae34325c` | Number of instances |
| `getAllInstances()` | `0x52c228e3` | All instances. Unbounded |
| `allInstances(uint256)` | `0x9b0dc489` | Instance by index |

Event: `InstanceCreated(address indexed instance, address indexed creator, string templateInscriptionId, uint256 stepCount)`.

The factory does not validate the inscription ID beyond requiring that it is not empty, and does not relate the steps to it.

## BINSTProcess

### State

| Variable | Type | Set |
|---|---|---|
| `templateInscriptionId` | `string` | At creation |
| `steps` | array of `{ name, actionType }` | At creation |
| `creator` | `address` | At creation: the caller of the factory |
| `createdAt` | `uint256` | At creation |
| `currentStepIndex` | `uint256` | By each completed step |
| `completed` | `bool` | By the last step |
| `stepStates` | mapping to `{ status, actor, data, timestamp }` | By each execution |
| `sourceChainId`, `sourceAddress` | `uint32`, `address` | Never. Reserved for a migration that is not implemented |

### Functions that change state

| Function | Selector | Preconditions | Effect |
|---|---|---|---|
| `executeStep(uint8 status, string data)` | `0xf16e3a23` | Not completed; status is 1 (`Completed`) or 2 (`Rejected`) | Records the step. Advances if `Completed` |
| `executeStepWithPayment(string data)` | | Not completed; value greater than zero | Records the step as `Completed` and advances. The value stays in the contract |

Neither restricts the caller.

### Functions that read state

| Function | Selector |
|---|---|
| `currentStepIndex()` | `0x334f45ec` |
| `completed()` | `0x9d9a7fe9` |
| `totalSteps()` | `0x6931b3ae` |
| `creator()` | `0x02d05d3f` |
| `templateInscriptionId()` | `0x0270a0b3` |
| `getStep(uint256)` | `0x7874888a` |
| `getStepState(uint256)` | `0xac5b070a` |

### Events

`StepExecuted(uint256 indexed stepIndex, address indexed actor, uint8 status, string data)` is emitted for each execution, including rejections. `ProcessCompleted(address indexed instance, uint256 timestamp)` is emitted once. `ProcessMigrated` is declared and never emitted.

### State machine

```text
             executeStep(Rejected)
                 ┌───────┐
                 ▼       │
created ──►  step i pending ──executeStep(Completed)──►  step i+1 pending … ──►  completed
```

A rejection leaves the instance at the same step. Because a later record overwrites the earlier one in `stepStates`, the full history is available from the events only.

## Known defects

| Defect | Severity for use with value | Remedy |
|---|---|---|
| No access control on execution | Critical | A new contract that authorises callers |
| Funds sent with a step cannot be withdrawn | High | A new contract with a defined recipient, or removal of the function |
| `executeStepWithPayment` does not check that the step is of type `payment` or the amount | Medium | As above |
| Steps are not related to the inscription | High | Comparison by the client; a commitment to the steps in a new contract |
| Rejection does not end an instance | A question of design | To be specified |

The deployed contracts are not upgradeable. Each remedy requires a new factory, and does not affect existing instances.

## Compilation

Solidity 0.8.24, target `shanghai`, optimiser enabled with 50 runs. Citrea has since adopted the rules of Ethereum's Prague upgrade, with differences, so a later target is possible. The choice of `shanghai` is conservative. Earlier editions stated that Citrea does not support Cancun; this is no longer accurate, with the exception of blob transactions and the point-evaluation precompile.

## Superseded contracts

`BINSTDeployer`, `Institution`, `ProcessTemplate` and `ProcessInstance` represented the whole hierarchy on the L2, with members, administrators and a function to transfer administration. They were replaced so that identity and definitions would be recorded on Bitcoin only. They remain deployed on Citrea testnet, and the decoder and part of the scripts still refer to them.
