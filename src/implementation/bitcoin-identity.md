# The BitcoinIdentity Type

`binst-decoder` defines a type `BitcoinIdentity` for the entities of its model. The decoder currently outputs changes of contract fields and creates neither entities nor values of this type. The type collects the identifiers by which an entity may be known on different networks.

```rust
pub struct BitcoinIdentity {
    pub bitcoin_pubkey: [u8; 32],
    pub inscription_id: Option<String>,
    pub membership_rune_id: Option<String>,
    pub evm_address: Option<[u8; 20]>,
    pub derivation_hint: Option<String>,
}
```

| Field | Meaning | Remark |
|---|---|---|
| `bitcoin_pubkey` | The declared admin key (x-only) | Required by the type. It is a declaration, and not evidence of control |
| `inscription_id` | The inscription that represents the entity | The identifier of the entity |
| `membership_rune_id` | A Rune ID | Superseded. No tool sets it |
| `evm_address` | An L2 address associated with the entity | An association supplied by the caller, not proved |
| `derivation_hint` | A BIP-32 derivation path | For the owner's convenience. It should not be published |

## Interpretation

The type was designed when the key was regarded as the root of an entity's identity and the inscription as an attribute of the key. The protocol now treats the inscription as the identity and the current output as the source of control. See [Control of an Institution](../protocol/authority-model.md). The order and the optionality of the fields reflect the earlier view, and the type should be read as a record of declared associations.

A program that needs the controlling key must obtain the address of the output that carries the inscription. `BitcoinIdentity` does not contain it.
