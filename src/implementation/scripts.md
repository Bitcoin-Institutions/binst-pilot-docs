# Scripts

The repository `binst-pilot` contains TypeScript scripts that were used to demonstrate and deploy the contracts. Several refer to the superseded contracts.

| Script | Purpose | Contracts | Status |
|---|---|---|---|
| `deploy-factory-citrea.ts` | Deploys the factory on Citrea testnet | Current | In use; on branch `wip/2026-10-local-work` |
| `deploy-process-factory.ts` | Deploys the factory and a sample instance locally | Current | In use; same branch |
| `bitcoin-awareness.ts` | Reads the Bitcoin light client contract and the stages of L2 blocks | Citrea system contracts | In use |
| `finality-monitor.ts` | Waits until an L2 block is committed or proven | None | In use |
| `inscribe-binst.ts` | Prints `ord` commands that create inscriptions | None | In use for tests |
| `demo-flow.ts` | Full sequence: institution, members, definition, instance, steps | Superseded | Historical |
| `test-protocol.ts` | Reads the contracts deployed on Citrea testnet | Superseded | Historical |
| `deploy-local.ts` | Local deployment | Superseded | Historical; same branch |
| `taproot-vault.ts` | Builds the spending policy by hand | None | Replaced by the `vault` module of `binst-decoder` |
| `psbt-transfer.ts` | Prints commands for a transfer under the policy | None | Replaced; the policy is not in use |

## Execution

The scripts require the packages listed in `package.json`. `taproot-vault.ts` also imports `@noble/curves`, `@noble/hashes` and `@scure/base`, which are not listed there.

```bash
npm install
npx hardhat compile

npx hardhat run scripts/demo-flow.ts                                       # local, superseded contracts
npx hardhat run scripts/deploy-factory-citrea.ts --network citreaTestnet   # requires a funded test key
npx tsx scripts/bitcoin-awareness.ts
WATCH_L2=<block> npx tsx scripts/finality-monitor.ts
```

Keys for the test network are read from environment variables. A key used here must not hold value on any other network.
