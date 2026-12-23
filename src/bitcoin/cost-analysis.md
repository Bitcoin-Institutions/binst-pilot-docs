# Transaction Sizes and Cost

Cost on Bitcoin is the product of a transaction's virtual size and the fee rate. This page gives sizes, which are stable, and derives costs in satoshi for several rates. It gives no figures in national currencies, because they would be outdated on publication.

## Assumptions

- One Taproot input funds the commit, and there is a change output.
- The parent, where there is one, is held in a Taproot output spent by the key path.
- Signatures are 64 bytes long, with the default signature hash type.

## Sizes

| Transaction | Virtual size (vB) |
|---|---|
| Commit | 154 |
| Each further commit input | 57.5 |
| Reveal of an institution, body of 200 bytes | 188 |
| Reveal of an institution, body of 300 bytes | 213 |
| Reveal of a definition, body of 300 bytes | 322 |
| Reveal of a definition, body of 500 bytes | 372 |
| Reveal of a definition, body of 1,000 bytes | 498 |

Beyond the fixed part, a body adds about one quarter of a virtual byte per byte.

As a check, two transactions on testnet4 can be compared. The institution in [`8c511a20…`](https://mempool.space/testnet4/tx/8c511a203232ace2bf5c643a29b329720da1d840a01a94b0dc7cc3ae65c6145d) has a reveal of 871 weight units, or 218 vB. The definition in [`0972cfb9…`](https://mempool.space/testnet4/tx/0972cfb969c1b17f80ab29352f3dbd331c5e82962b2e1b53f3deab1f95a23c4d) has a reveal of 1,252 weight units, or 313 vB. Both agree with the table for bodies of about 300 bytes.

## Cost

Total for commit and reveal, in satoshi, excluding the 546 sat placed in the new output:

| Record | Size (vB) | 1 sat/vB | 5 sat/vB | 20 sat/vB | 100 sat/vB |
|---|---|---|---|---|---|
| Institution, 300-byte body | 367 | 367 | 1,835 | 7,340 | 36,700 |
| Definition, 500-byte body | 526 | 526 | 2,630 | 10,520 | 52,600 |
| Definition, 1,000-byte body | 652 | 652 | 3,260 | 13,040 | 65,200 |

A transfer of an institution with a separate fee input is a transaction of two inputs and two outputs, about 212 vB.

## Amounts held in outputs

Each inscription holds 546 sat. The amount is not spent and is returned when the output is used, although spending it costs 57.5 vB, which exceeds its value at rates above about 9.5 sat/vB.

## Cost on the L2

Creating an instance and executing a step are L2 transactions. Their fee has a part for execution and a part for Citrea's cost of publishing state differences to Bitcoin. The text of every step name, and the string passed as evidence, is stored in contract storage, so both should be short. No measurements have been published for the pilot contracts.

## Reducing cost

The protocol permits several definitions to be published in one reveal, each as an envelope in its own input, which would save outputs and overhead. The application does not implement this.
