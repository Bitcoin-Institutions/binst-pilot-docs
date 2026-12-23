# Operations and Where They Are Recorded

Each operation is recorded by one kind of transaction or signed message. The table lists the main operations of the pilot.

| Operation | Recorded in | Signed by | Paid by | Status |
|---|---|---|---|---|
| Create an institution | Bitcoin: commit and reveal | Wallet (commit); one-time key (reveal) | The creator | Implemented |
| Publish a definition | Bitcoin: commit and reveal | Wallet (commit, and the parent input of the reveal); one-time key (reveal) | The holder | Implemented |
| Transfer an institution | Bitcoin: one transaction | The holder's wallet | The holder | Possible with any wallet that manages inscriptions; no dedicated function in the application |
| Create an instance | L2: `createInstance` | Any EVM account | The caller | Implemented |
| Execute a step | L2: `executeStep` | Any EVM account | The caller | Implemented |
| Execute a step with a payment | L2: `executeStepWithPayment` | Any EVM account | The caller | Implemented. The amount [cannot be withdrawn](./flow-process-execution.md) |
| Bind an issuer key | Nostr event with a BIP-322 signature | The holder's Bitcoin key and the issuer's Nostr key | Not applicable | Experimental |
| Define, award or revoke a role | Nostr event | The issuer's Nostr key | Not applicable | Experimental |

Two consequences follow.

**Two kinds of key are in use.** Identity is controlled by a Bitcoin key and execution by EVM accounts. No record links them. The Citrea precompile for BIP-340 signatures would allow a contract to verify the Bitcoin key directly; this is [proposed](./step-catalog.md#verification-by-a-contract).

**The networks are independent.** No operation spans both. If a Bitcoin reveal fails after an instance was created, or the reverse, nothing is rolled back.

## Data that reaches Bitcoin without the user's action

Citrea's sequencer publishes commitments to L2 blocks, and its batch prover publishes proofs with state differences. Citrea pays for these transactions, and recovers the cost through the L1 component of L2 fees. A BINST user does not sign or broadcast them.

These transactions contain no BINST identifier. Finding the data of a given instance requires the procedure in [Decoding Procedure](../bitcoin/decoding-procedure.md).

## Reading

| Question | Source | Default in the application | Independent alternative |
|---|---|---|---|
| Who holds the institution? | Ordinals index | UniSat, through a proxy | Own `ord` |
| Which definitions did it publish? | Ordinals index | UniSat | Own `ord` |
| What does an inscription contain? | Bitcoin witness data | UniSat | Own `ord` or Bitcoin node |
| Which instances cite a definition? | Factory contract | Citrea's public RPC | Own Citrea node |
| What is the state of an instance? | Instance contract | Citrea's public RPC | Own Citrea node |
| Is the L2 block committed or proven? | Citrea RPC | Citrea's public RPC | Own Citrea full node |
| Who has a role? | Nostr relays | Three public relays | Any Nostr client with other relays |

Reading requires no wallet and costs nothing beyond access to the source.
