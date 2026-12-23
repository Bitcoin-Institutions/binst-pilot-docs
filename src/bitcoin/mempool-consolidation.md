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
- **Parent second** (earlier). The satoshis of the commit output come first. When the reveal fee exceeds 546 sat, the parent's satoshi falls beyond the last output, into the fee, and the institution is lost to the miner.

The rule on provenance does not require a position, so the first arrangement satisfies it.

> **Known defect.** The builder in `binst-btc` on the `main` branch of BINST-protocol places the parent second. The correction is on branch `wip/2026-10-local-work` (commit `eefbd5b`) and in `binst-next`. The version on `main` must not be used to publish a definition at a fee above 546 sat.

The example in [Provenance](./provenance.md#verification-in-practice) paid a reveal fee of 3,130 sat with the parent first, and the institution was preserved.

## Unconfirmed chains

A transaction may spend an unconfirmed output. An institution and its first definition can therefore be broadcast in one session, and several definitions in succession. Each definition spends the parent output created by the previous one, so definitions form a chain and cannot be signed in parallel.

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

Before building a definition, the application must know which output carries the institution. Within a session it uses the output it has just created. Otherwise it asks the configured indexer. An incorrect answer from the indexer leads to a rejected transaction, or to a transaction that spends an unrelated output of the holder and yields a definition that is not a verified child. It cannot transfer the institution to another party, since the output addresses are those of the holder's wallet.
