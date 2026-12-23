# Transfer of Control

*Status: possible with any wallet that manages inscriptions. The application has no dedicated function.*

## Procedure

Control passes when the output that carries the institution is spent to an address of the new holder.

1. The new holder supplies a Taproot address.
2. The current holder builds a transaction whose first input is the output that carries the institution and whose first output pays its full value to that address. Fees are paid from a separate input placed after it.
3. The current holder signs and broadcasts.
4. Both parties wait for the depth they require and verify the new holder in an Ordinals index.

The position of the input matters. Satoshis are assigned to outputs in order, so placing the institution first and returning its full value keeps the inscribed satoshi out of the fee. See [UTXO Handling](../bitcoin/sat-isolation.md).

## Effects

| Element | After the transfer |
|---|---|
| Inscription ID, name, body | Unchanged |
| `admin` in the body | Unchanged; it now names the previous key |
| Ability to publish definitions | The new holder only |
| Existing definitions | Remain verified children. They do not need to be transferred |
| Outputs that carry the definitions | Remain with whoever holds them. Holding one gives no authority over the institution |
| Roles | Cease to verify until the new holder designates an issuer key |
| Existing instances | Unaffected. They were never controlled by the holder |

## What a transfer does not provide

- **Payment against delivery.** The procedure above is not conditional on a payment. A sale would require a transaction that both parties sign.
- **Reversal.** A confirmed transfer cannot be undone except by the new holder.
- **A contract update.** The first-generation contracts had a function `transferAdmin` that had to be called separately. The current contracts have none, because no institution is represented on the L2.
