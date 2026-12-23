# Layers

The system has two layers, Bitcoin and the L2, and a set of verification procedures that relate them. Earlier editions called the procedures a third layer. They are not a separate network: they are checks that a reader may perform.

## Bitcoin

Bitcoin stores the inscriptions that represent institutions and definitions, and orders the transactions that move them.

What Bitcoin's consensus rules enforce:

- a transaction is final to the extent of the work built on it;
- an output is spent at most once, and only under its script;
- the script committed to by a Taproot output is the script revealed when that path is spent.

What they do not enforce:

- that the content of an inscription is true, well formed or unique. Two institutions may carry the same name;
- that a satoshi "carries" an inscription. This is a rule of the Ordinals protocol, applied by indexers;
- that data published by an L2 is a valid commitment or proof.

## Execution layer

The L2 holds one contract per instance. The contract stores the steps, accepts step records in order, and marks the instance complete after the last step.

Citrea was chosen for the pilot for the following reasons. Each was checked against Citrea's documentation and source on 23 December 2026.

| Characteristic | Relevance |
|---|---|
| EVM execution (Prague rules, with [documented differences](https://github.com/chainwayxyz/citrea/blob/nightly/docs/eth-mainnet-evm-differences.md)) | Contracts and tools for Ethereum can be used |
| Bitcoin light client contract at `0x3100…0001` | A contract can verify that a Bitcoin transaction is in a block |
| Precompile for BIP-340 signatures at `0x…0200` | A contract can verify a signature by a Bitcoin Taproot key. The pilot contracts do not use it yet |
| Testnet publishes to Bitcoin testnet4 | Both layers of the pilot follow the same Bitcoin network |

Citrea's sequencer is a single operator. According to Citrea's documentation it can delay or omit transactions but cannot produce an invalid state transition that full nodes accept. The documentation consulted does not describe a mechanism by which a user can force the inclusion of a transaction.

The choice of L2 is not part of the data model: inscriptions contain no required reference to it. What replacing it would involve is discussed in [Changing the Execution Layer](./flow-switching-l2s.md).

## Verification procedures

| Procedure | Performed by | Result |
|---|---|---|
| Check that a definition is a verified child | An Ordinals indexer | Attribution to the holder at the time |
| Check who controls the institution | A Bitcoin node with an Ordinals index | The current holder |
| Read the state of an instance | An L2 node | The state according to that node |
| Check that an L2 block is committed | A Bitcoin node and a Citrea full node | The block's position is fixed on Bitcoin |
| Check a batch proof | A Citrea full node | The state transition followed Citrea's rules |
| Check a step's evidence | The reader, with the application or their own tool | Depends on the [step type](./step-catalog.md) |

The BINST tools do not perform the first three themselves: they query an indexer and an L2 node and display the answers. They can read commitments from Bitcoin without a Citrea node, but do not check that a given L2 block belongs to a commitment's Merkle tree. They do not perform the fifth. They perform part of the last.

### The Clementine bridge

Citrea's bridge for bitcoin, Clementine, uses a BitVM-based design in which one honest participant among those designated suffices for safety, under further assumptions stated in its [documentation](https://docs.citrea.xyz/). It secures deposits and withdrawals. It has no bearing on the correctness of a BINST process, and earlier statements that process execution is "secured by" the bridge were incorrect. It is relevant only where a step pays in cBTC.

## Guarantees by layer

| Record | Statement supported | Rests on | If it fails |
|---|---|---|---|
| Institution inscription | The institution was declared at a given height | Bitcoin | Not applicable once deeply confirmed |
| Unspent output carrying it | A given key or script controls the institution | Bitcoin, and the Ordinals rules | An accidental spend transfers control |
| Definition inscription | The holder at that time published these steps | Bitcoin, and the Ordinals rules | A definition cannot be withdrawn, only disregarded |
| Instance contract | These addresses submitted these records in this order | The L2 | State is unavailable while the L2 is |
| Batch proof | The L2 state transition was valid | The L2's proof system and full nodes | A testnet proof may be a mock proof |
