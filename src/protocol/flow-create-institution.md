# Creating an Institution

*Status: implemented. Two transactions on Bitcoin testnet4.*

## Preconditions

- A Taproot (P2TR) address controlled by the creator, with enough confirmed or unconfirmed bitcoin for the two transactions. See [Transaction Sizes and Cost](../bitcoin/cost-analysis.md).
- Control of the address through a browser wallet, or through an external signer that accepts PSBTs.

## Procedure

1. **Compose the body.** The application builds the JSON document from the name and optional description, and sets `admin` to the creator's x-only public key. This is the internal key; the address contains the output key derived from it.
2. **Generate a reveal key.** A key is generated for this inscription only. It serves as the signing key of the script leaf and as the internal key of the commit output.
3. **Build the commit.** The commit pays to a Taproot output whose script tree contains the envelope. Its value is the reveal fee plus 546 sat.
4. **Build the reveal.** The reveal spends the commit output and pays 546 sat to the creator's address.
5. **Store the recovery descriptor.** The secret of the reveal key is saved in the browser as a `rawtr(...)` descriptor. If the reveal is never confirmed, importing it into Bitcoin Core or a compatible wallet recovers the commit output.
6. **Sign.** The page signs the reveal with the one-time key. The wallet signs the commit. The creator therefore provides one signature.
7. **Broadcast** the commit, then the reveal.

The inscription ID is `<reveal txid>i0`.

## Result

| Statement | Supported by the result? |
|---|---|
| An institution with this body was recorded no later than the block height | Yes |
| The creator's address holds the institution | Yes, until the output is spent |
| The key in `admin` consented | No |
| The name is unique, or the creator is entitled to it | No |

## Where the inscription is held

The new output is an ordinary Taproot output of the creator's wallet, spendable by one signature. It is not placed in the declared vault address and is subject to no delay or committee. A wallet that does not recognise inscriptions may spend it as if it were ordinary bitcoin. [UTXO Handling](../bitcoin/sat-isolation.md) gives precautions.

## Change of the signing scheme, November 2026

Until 17 November 2026 the script leaf contained the admin key and the internal key was a NUMS point. The wallet had to sign a script-path input, which many wallets and hardware signers do not support for an inscription envelope. The one-time key removed that requirement and reduced the wallet's part to key-path signatures.

The change has a cost. Under the old scheme the reveal carried a signature by the key named in `admin`. Under the new one it does not, so the field is a declaration only. See [Control of an Institution](./authority-model.md#the-declared-admin-key).
