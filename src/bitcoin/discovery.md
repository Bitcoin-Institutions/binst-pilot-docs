# Discovery

This page describes how a reader finds BINST records, starting from different information, and what the reader must trust in each case.

## From an inscription ID

1. Obtain the inscription's content, and check that the metaprotocol is `binst` and the body is valid.
2. Obtain the output that carries it. Its address is the holder.
3. For a definition, check its [provenance](./provenance.md).

This is the most reliable starting point, because the ID identifies one record. An institution should publish its ID through a channel that its readers already trust.

## From an institution to its definitions

An `ord` server answers this question directly, since it indexes children. The service used by default in the application does not, so the application searches the addresses at which children are expected. See [Provenance](./provenance.md#completeness) for the resulting limitation.

## From a definition to its instances

The factory contract returns the instances created for an inscription ID:

```bash
binst factory --template <inscription id>
binst instance --address <instance address>
```

The list contains every instance that *cites* the definition. Its entries must be compared with the definition and are not evidence of participation by the institution. Instances created by another factory, or without one, are not listed.

## From a name

Names are not unique, and searching by name can return an impostor. A search is suitable for exploration and not for verification.

## By scanning

The metaprotocol field allows an indexer to list every BINST inscription. A complete list requires an index of all inscriptions.

## Trust in each source

| Source | Used for | The source can | Alternative |
|---|---|---|---|
| Inscription indexer (default: UniSat) | Content, holder, parents | Omit or misreport records | `ord` with an own Bitcoin node |
| Citrea RPC (default: Citrea's public endpoint) | Instances, state, stages | Omit or misreport state | Own Citrea full node |
| Block explorer API (default: mempool.space) | Unspent outputs, broadcast | Omit outputs, delay a broadcast | Own esplora or mempool instance |
| Nostr relays | Roles | Withhold events | Several relays; own relay |

The application accepts the reader's own servers for the first three under *Settings*. The `ord` and esplora alternatives have been exercised on regtest.

## What cannot be discovered

- That no other definition exists, when a default indexer is used.
- That a role has not been revoked, if every queried relay withholds the revocation.
- The person or organisation behind a key.
