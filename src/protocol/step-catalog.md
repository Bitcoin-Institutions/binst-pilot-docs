# Step Types and Evidence

*Status: experimental. The catalog, the schema for version 1 definitions and the checks in the browser are implemented. Verification by a contract is proposed.*

A step in a version 0 definition is a name. Its completion is asserted by whoever sends the transaction. The step catalog gives a step a type, so that its completion can be supported by evidence that a third party can check.

## Structure

A type is identified as `<family>.<name>@<major version>`, for example `ln.bolt11-pay@1`. Version 1 of the catalog (`binst-steps@1`) defines 36 types in five families:

| Family | Types | Subject |
|---|---|---|
| `nostr` | 11 | Signed events: approvals, labels, votes, zaps, badges |
| `ln` | 8 | Lightning payments and related proofs |
| `cashu` | 6 | Ecash issued by a Cashu mint |
| `btc` | 6 | On-chain payments, signatures and timelocks |
| `fedimint` | 5 | Ecash issued by a federation |

For each type the catalog states the parameters fixed in the definition, the evidence to be supplied, the party that must be trusted and the level at which the evidence can be checked. The specification is [`STEPS-CATALOG.md`](https://github.com/Bitcoin-Institutions/binst-next/blob/main/STEPS-CATALOG.md) in `binst-next`; the machine-readable form is `assets/steps-catalog.v1.json`, whose SHA-256 is

```text
d154e01381a683fdca7a024106a99f88251e8727a6397c7bdcaa12605392accb
```

## Levels of verification

| Level | Types | Meaning |
|---|---|---|
| C | 23 | A contract on Citrea *could* check the evidence with the primitives available there |
| A | 7 | A designated role must sign that it checked the evidence |
| X | 6 | Only a client can check, because the check requires a third party such as a mint or a web server |

The level describes what is possible for the type. No contract performs any of these checks today, so in practice every step is checked by the reader or not at all.

## Binding evidence to a step

A payment proof shows that a payment was made. It does not show by whom, or for which purpose. In a Lightning payment, for example, every node on the route learns the preimage. The evidence must therefore commit to the step it supports. The commitment is

```text
binst_ref = SHA-256( "BINST pay v1\n"
                     "chain:5115\n"
                     "instance:<address>\n"
                     "step:<index>\n"
                     "payer:<public key or ->" )
```

and is carried in a field of the payment that the payee's signature covers:

| Payment method | Field that carries the commitment |
|---|---|
| Lightning invoice (BOLT 11) | Description hash |
| Nostr zap | A tag in the zap request |
| Cashu payment request | Identifier |
| On-chain payment | An `OP_RETURN` output |
| LNURL-pay | None. A comment is sent to the server but is not part of the invoice |

Where no field is available, the evidence shows that *an* invoice was paid, and the link to the step is not established. Payment presets that rely on LNURL-pay, including the one for Wallet of Satoshi, are in this category.

## What the application reports

The application reports one of three results for a step: verified, unchecked with the reason, or wrong. For four of the types that can be verified, the evidence must be bound to that step of that instance and to the counterparty that the definition names, and the application checks every part of the binding. The fifth, `ln.preimage-reveal`, is weaker: it shows only that someone knows the preimage of a hash fixed in the definition. Once published, the same preimage satisfies that step in every instance of the definition.

As of 16 December 2026, five types can reach the verified state: `ln.bolt11-pay`, `nostr.nwc-pay`, `ln.preimage-reveal`, `ln.lnurl-auth` when the definition fixes the linking key, and `nostr.zap`. Of the remaining 31, four show that an invoice was paid but carry nothing that relates it to the step (`ln.lnurl-pay`, `cashu.mint`, `cashu.melt`, `fedimint.ln-pay`). Fourteen are not checked by the application at all. For the others, a role is not yet resolved to a key, or data from Bitcoin or a mint is not yet fetched independently.

The verified state concerns the evidence. It does not show that the actor was authorised by the institution.

## Verification by a contract

Two extensions of the instance contract have been designed.

1. **Authorisation by the holder.** The contract would accept a step only with a BIP-322 signature by the institution's holder over the instance, the step index, the status and the hash of the evidence, verified through Citrea's BIP-340 precompile.
2. **Verification of evidence.** The contract would select a verifier by step type and reject a step whose evidence does not satisfy it.

Neither is deployed. The first would address P7 for steps performed by the holder. The second would extend it to roles.

A design question is how the contract learns who holds the institution, since that fact is recorded on Bitcoin. A Bitcoin light client can prove that a transaction was included in a block. It cannot by itself prove that an output is still unspent.
