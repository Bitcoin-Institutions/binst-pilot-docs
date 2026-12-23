# Spending Policies for the Inscription

*Status: specified. The policy compiles to a descriptor. No transaction of the pilot uses it, and the inscription is not protected by it.*

## Purpose

An institution held by one key fails if the key is lost, stolen or misused. A Taproot output can require more than one key, or a delay. This page describes the policy designed for BINST, what it would provide, and what adopting it would require.

## State of the pilot

Three objects have been called the vault. They should be distinguished.

| Object | What it is | Protects the institution? |
|---|---|---|
| The output that carries the inscription | A key-path Taproot output of the holder's wallet | No. One signature spends it |
| The field `vault` in the body | An address derived from `admin` as `tr(H, pk(admin))`, published as a declaration | No. The inscription is not sent there |
| `VaultPolicy` in `binst-decoder` | The policy on this page, compiled by unit tests | It would, if the inscription were placed in such an output |

The inscription is kept in the wallet's own output for two practical reasons given in the source code: indexers find it by the wallet's address, and the wallet can sign for it without a delay when a definition is published.

Earlier editions stated that a vault prevented accidental spending at the level of consensus. That statement does not describe the pilot.

## Policy

In the [miniscript](https://github.com/bitcoin/bips/blob/master/bip-0379.md) policy language:

```text
or( and( pk(admin), older(144) ),
    thresh( 2, pk(A), pk(B), pk(C) ) )
```

It compiles to a Taproot descriptor of the form

```text
tr( H, { and_v( v:pk(admin), older(144) ),
         multi_a( 2, A, B, C ) } )
```

| Path | Condition |
|---|---|
| Key path | None usable. `H` is the point given in BIP 341, for which no private key is known |
| Leaf 1 | A signature by `admin`, once the output is at least 144 blocks old |
| Leaf 2 | Signatures by two of `A`, `B` and `C`, at any time |

`H` is `50929b74c1a04954b78b4b6035e97a5e078a5a0f28ec96d547bfee9ace803ac0`.

## What the policy would provide

- **Recovery from loss of the admin key**, through two members of the committee.
- **Resistance to accidental spending**, because a wallet that holds only the admin key does not see the output as its own.
- **Limited resistance to theft of the admin key.** See the next section.

## What it would not provide

**A warning before a theft.** `older(144)` is a relative timelock. It counts from the confirmation of the output and not from an attempt to spend it. Once an output is a day old, the admin key can spend it at once and without notice. A construction in which a withdrawal is announced and can be cancelled requires either pre-signed transactions or a covenant, that is, a restriction on the outputs of the spending transaction. Earlier editions stated that the delay gives time to abort an unauthorised transfer. It does not.

**Protection from the committee.** Two members can move the institution at any time.

**Restriction of the destination.** Script cannot restrict where the output is sent. Proposals that would allow it, including [BIP 119](https://github.com/bitcoin/bips/blob/master/bip-0119.mediawiki), [BIP 347](https://github.com/bitcoin/bips/blob/master/bip-0347.mediawiki) and [BIP 443](https://github.com/bitcoin/bips/blob/master/bip-0443.mediawiki), were not active on mainnet on 23 December 2026.

## Cost of adoption

The policy conflicts with the way definitions are published. Each definition must spend the institution's output, and the transaction creates a new output whose age is zero. Under the policy:

- the admin could publish definitions at most once per 144 blocks, unless several are published in one transaction or the committee signs;
- each publication would require a script-path signature over a transaction that also contains an inscription, which fewer signers support;
- an indexer would no longer list the inscription under the wallet's address, so the application's method of finding institutions and definitions would have to change.

These costs are the reason that adoption is an [open question](../protocol/open-questions.md).

## Use of the library

```rust
use binst_decoder::vault::{VaultPolicy, parse_xonly};

let policy = VaultPolicy::new(admin_key, [key_a, key_b, key_c]);  // delay: 144 blocks
let compiled = policy.compile()?;
println!("{}", compiled.descriptor);        // tr(5092…,{…})
println!("{}", compiled.address_testnet);   // tb1p…
```

The command `binst vault --admin <key>` derives the single-key declared address, not this policy.
