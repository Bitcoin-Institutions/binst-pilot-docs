# Commit and Reveal

An inscription is created by two transactions. This page specifies how BINST builds them, and what can go wrong between the broadcast of the first and the confirmation of the second.

## Why two transactions

A script in a Taproot output is published only when it is spent. The envelope must therefore be committed to in one output before a second transaction can reveal it. The structure follows from Taproot and is not a measure against fee sniping, as earlier editions stated.

## Transactions for an institution

```text
Commit   input  0…n   wallet outputs                 key path, signed by the wallet
         output 0     Taproot output committing to the envelope
         output 1     change

Reveal   input  0     commit output 0                script path, signed by the one-time key
         output 0     546 sat to the creator         carries the institution
```

The value of the commit output is the reveal fee plus 546 sat.

## Transactions for a definition

```text
Commit   as above

Reveal   input  0     output carrying the parent     key path, signed by the wallet
         input  1     commit output 0                script path, signed by the one-time key
         output 0     the parent's full value, returned to the holder
         output 1     546 sat to the holder          carries the definition
```

| Entity | Transactions | Signatures requested from the wallet |
|---|---|---|
| Institution | 2 | 1 |
| Definition | 2 | 2 |

The signature count refers to approvals of a transaction. A commit funded by several outputs has one signature per input.

## Position of the parent

The Ordinals protocol assigns satoshis from inputs to outputs in order, and the fee takes the last ones. The order of inputs therefore decides which satoshis are lost to the fee.

- **Parent first** (current). The parent's satoshis fill output 0, which has the same value. The fee is taken from the end of the commit output.
- **Parent second** (earlier). The satoshis of the commit output come first. When the reveal fee is 546 sat or more, the parent's satoshi falls beyond the last output, into the fee, and the institution is lost to the miner.

The rule on provenance does not require a position, so the first arrangement satisfies it.

The library `binst-btc` used the second arrangement until October 2026. The current version uses the first, and a test checks it for fee rates from 1 to 50 sat/vB. A copy of the library from before commit `eefbd5b` must not be used to publish a definition: at any rate of 2 sat/vB or more, the institution is lost. The library still uses the earlier layout of the commit, with the admin key in the leaf and a NUMS internal key, so that a commit output can be spent only by its reveal script.

The example in [Provenance](./provenance.md#verification-in-practice) paid a reveal fee of 3,130 sat with the parent first, and the institution was preserved.

## Unconfirmed chains

A transaction may spend an unconfirmed output. An institution and several definitions can therefore be broadcast in succession, before any is confirmed. In the application, a second definition usually has to wait until the indexer reports where the first one left the institution. Each definition spends the parent output created by the previous one, so definitions form a chain and cannot be signed in parallel.

```text
institution reveal : 0  ──►  definition A reveal : 0  ──►  definition B reveal : 0
```

Nodes limit the length and size of chains of unconfirmed transactions. The limits are a matter of node policy and have changed between versions of Bitcoin Core. For more than a few definitions it is safer to wait for confirmation.

## Failure modes

| Event | Consequence | Response |
|---|---|---|
| The commit is confirmed and the reveal is not broadcast | The value of the commit output is recoverable with the one-time key | Broadcast the stored reveal, or spend the output through the saved descriptor |
| The browser's storage is lost before the reveal is confirmed | The one-time key is lost, and with it the commit output if no copy of the reveal exists | Export the descriptor before broadcasting |
| The commit is replaced by a transaction with a different ID | The reveal becomes invalid | Do not replace the commit. Raise the fee by spending its change (CPFP) |
| The parent's transaction is replaced after a child was signed | The child becomes invalid | Rebuild and sign the child |
| The parent's location is wrong or outdated | The reveal is rejected as spending a missing or spent output | Refresh the location and rebuild |
| A block reorganisation removes the reveal | The record disappears until it is mined again | Wait for more depth |

To discourage replacement, the application builds commits whose inputs do not signal it. This is a hint to wallets. Nodes that relay replacements regardless of the signal will accept one.

## Location of the parent

Before building a definition, the application must know which output carries the institution. It asks the configured indexer. If the indexer does not answer, it uses output 0 of the institution's reveal, provided that the chain API reports it unspent. An incorrect answer from the indexer leads to a rejected transaction, or to a transaction that spends an unrelated output of the holder and yields a definition that is not a verified child. It cannot transfer the institution to another party, since the output addresses are those of the holder's wallet.
