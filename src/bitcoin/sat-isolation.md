# UTXO Handling

## Placement

Each inscription is placed in an output of its own, of 546 sat, separate from the holder's funds. The inscribed satoshi is the first of the output. The remainder is padding, which can be recovered when the output is spent for good.

The figure of 546 sat is a convention. It is the dust threshold of Bitcoin Core for the older P2PKH output type at the default setting. For a Taproot output the threshold is 330 sat, so 546 leaves a margin. Dust is a relay policy of nodes and not a consensus rule.

## Risks

The output is an ordinary Taproot output of the holder's wallet. The following would transfer or destroy control of the institution:

1. **Spending by a wallet that ignores inscriptions.** Coin selection may choose the output to fund an unrelated payment.
2. **Consolidation.** Merging outputs places the satoshi in a larger output, from which a later payment may send it elsewhere.
3. **Incorrect ordering.** In a transaction with several inputs, the satoshi may fall into another output or into the fee.

4. **Funding by the application itself.** When it funds a commit, the application excludes outputs of 546 sat or less and the current parent. With the default indexer it does not detect another inscription in a larger output, such as one created by `ord` with its default of 10,000 sat. With an own `ord` server it checks each output.

Taproot does not prevent any of these when the output is spendable by a single key, which is the case in the pilot. Earlier editions stated that the output was guarded by a script. It is not. See [Spending Policies for the Inscription](./taproot-vault.md).

## Precautions

- Hold institutions in a wallet or account that is used for nothing else.
- Lock the output in the wallet's coin control (`lockunspent` in Bitcoin Core).
- Before signing any transaction that spends the output, check that it is the first input and that the first output returns its full value to the intended address.
- Prefer a signer that displays the outputs, such as a hardware wallet or a desktop wallet used through the *sign elsewhere* mode.

## Several inscriptions in one output

An output may contain several inscribed satoshis. BINST does not use this arrangement, because each later spend would have to preserve the position of each satoshi.
