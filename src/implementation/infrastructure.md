# Networks and Addresses

## Networks

| | Bitcoin | L2 |
|---|---|---|
| Network | testnet4 | Citrea testnet |
| Identifier | | Chain ID 5115 (`0x13fb`) |
| Public RPC | | `https://rpc.testnet.citrea.xyz` |
| Explorer | [mempool.space/testnet4](https://mempool.space/testnet4) | [explorer.testnet.citrea.xyz](https://explorer.testnet.citrea.xyz) |
| Unit | tBTC, without value | cBTC, without value |

Citrea testnet publishes to Bitcoin testnet4. Citrea's mainnet has chain ID 4114. BINST is not deployed on it.

Arkade and the Lightning-based step types are intended for signet or Mutinynet, which are different networks from testnet4. A payment made there cannot be verified by Citrea's Bitcoin light client.

## BINST contracts on Citrea testnet

| Contract | Address | Status |
|---|---|---|
| `BINSTProcessFactory` | `0x6a1d2adbac8682773ed6700d2118c709c8ce5000` | Current |
| `BINSTDeployer` | `0xd0abca83bd52949fcf741d6da0289c5ec7235aaf` | Superseded |

## Citrea system contracts

| Contract | Address |
|---|---|
| Bitcoin light client | `0x3100000000000000000000000000000000000001` |
| Bridge | `0x3100000000000000000000000000000000000002` |
| BIP-340 signature precompile | `0x0000000000000000000000000000000000000200` |

## Execution environment

Citrea executes the rules of Ethereum's Prague upgrade with [documented differences](https://github.com/chainwayxyz/citrea/blob/nightly/docs/eth-mainnet-evm-differences.md) (consulted on 23 December 2026). Those relevant to contract authors are:

- no blob transactions, and no point-evaluation precompile at `0x0A`;
- no BLS12-381 precompiles (EIP-2537, `0x0B` to `0x11`);
- EIP-2935 and EIP-7002 are not implemented;
- an additional precompile for BIP-340 signatures, and one for secp256r1;
- a fee component for publishing state differences to Bitcoin.

Blocks are produced about every two seconds. The interval is not guaranteed.

## Running one's own infrastructure

| Component | Replaces | Requirement |
|---|---|---|
| Bitcoin Core on testnet4 | Trust in explorers | A full node with a transaction index |
| `ord` on testnet4 | The default indexer | The node above, and the option `--index-addresses` for the application |
| Citrea full node | The public RPC | The node above. See Citrea's [instructions](https://github.com/chainwayxyz/citrea/blob/nightly/docs/run-testnet.md) |

An `ord` server used by a web page must permit requests from the page's origin.
