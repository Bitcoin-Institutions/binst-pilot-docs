# Inscription Schema

BINST records are JSON documents carried by Ordinals inscriptions. This page specifies the envelope and the bodies. The normative source is the JSON Schema in [`BINST-protocol/schema`](https://github.com/Bitcoin-Institutions/BINST-protocol/tree/main/schema).

## Envelope

| Tag | Field | Value | Required |
|---|---|---|---|
| 1 | Content type | `application/json` | Yes |
| 7 | Metaprotocol | `binst` | Yes |
| 3 | Parent | Inscription ID of the parent, in the Ordinals binary form | For children |
| 0 | Body separator | None | Yes |
| | Body | JSON, in pushes of at most 520 bytes | Yes |

The parent is encoded as the 32-byte transaction ID in internal (little-endian) byte order, followed by the index as a little-endian integer with trailing zero bytes removed. For index 0 the value is therefore 32 bytes long.

Script produced by the application for a child:

```text
<reveal key> OP_CHECKSIG
OP_FALSE OP_IF
  "ord"
  3  <parent id>
  1  "application/json"
  7  "binst"
  0  <body, first 520 bytes> <body, next 520 bytes> …
OP_ENDIF
```

The schema also permits CBOR metadata (tag 5). No BINST tool writes it.

## Entity types

| `type` | Parent | Versions | Status |
|---|---|---|---|
| `institution` | None | 0 | Implemented |
| `process_template` | `institution` | 0, 1 | Version 0 implemented; version 1 experimental |
| `process_instance` | `process_template` | 0 | Specified |
| `step_execution` | `process_instance` | 0 | Specified |
| `state_digest` | `institution` | 0 | Specified |

An institution is the root of its own tree. There is no common BINST root inscription; earlier documents that describe one do not match the implementation.

The last three types were designed for recording execution on Bitcoin. In the pilot, execution is recorded on the L2 and they are not used. One script, `inscribe-binst.ts`, can print the `ord` command for a `process_instance`; no tool inscribes the other two.

## Institution

| Field | Type | Required | Meaning |
|---|---|---|---|
| `v` | `0` | Yes | Schema version |
| `type` | `"institution"` | Yes | |
| `name` | string, 1 to 256 characters | Yes | Display name. Not unique |
| `admin` | 64 hexadecimal digits | Yes | Declared admin key (x-only). See [Control of an Institution](./authority-model.md#the-declared-admin-key) |
| `description` | string, at most 1,024 characters | No | |
| `website` | URI | No | |
| `created` | integer | No | Declared creation time (Unix seconds). The block height is the reliable indication |
| `citrea_contract` | EVM address | No | Address of a first-generation `Institution` contract. Superseded |
| `membership_rune` | `<block>:<index>` | No | Rune ID. Superseded; no tool sets it |

```json
{
  "v": 0,
  "type": "institution",
  "name": "Example Institution",
  "admin": "a3f4b2c1d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2",
  "description": "Sample institution. Testnet only."
}
```

**Discrepancy between schema and application.** The application adds a field `vault` to this body: an address derived from `admin`. The schema does not define the field and forbids undefined ones, so an institution created with the application does not validate against the published schema. The parsers accept it. Whether to add the field to the schema or remove it from the application is an [open question](./open-questions.md).

## Process definition, version 0

| Field | Type | Required | Meaning |
|---|---|---|---|
| `v` | `0` | Yes | |
| `type` | `"process_template"` | Yes | |
| `name` | string, 1 to 256 characters | Yes | |
| `institution_id` | inscription ID | Yes | Must equal the parent in the envelope |
| `steps` | array, at least one element | Yes | Ordered steps |
| `steps[].name` | string, 1 to 128 characters | Yes | |
| `steps[].action_type` | `approval`, `signature`, `verification`, `payment` or `upload` | No | Descriptive. It has no effect on execution |
| `description` | string | No | |
| `citrea_contract` | EVM address | No | Superseded |

```json
{
  "v": 0,
  "type": "process_template",
  "name": "Permit application",
  "institution_id": "abcdef1234567890abcdef1234567890abcdef1234567890abcdef1234567890i0",
  "steps": [
    { "name": "Application received", "action_type": "upload" },
    { "name": "Identity verified", "action_type": "verification" },
    { "name": "Decision", "action_type": "approval" }
  ]
}
```

## Process definition, version 1

Version 1 allows a step to cite a type from the [step catalog](./step-catalog.md). It adds:

| Field | Type | Required | Meaning |
|---|---|---|---|
| `catalog.id` | for example `binst-steps@1` | Yes | Catalog and major version |
| `catalog.sha256` | 64 hexadecimal digits | Yes | Hash of the exact bytes of the catalog file |
| `catalog.inscription_id` | inscription ID | No | For use once the catalog is inscribed |
| `steps[].step` | for example `nostr.zap@1` | In catalog steps | Step type |
| `steps[].role` | slug | In catalog steps | Role expected to perform the step |
| `steps[].params` | object | If the type has parameters | Checked against the catalog, not by the schema |

At least one step must cite the catalog; the others may be plain steps with `name` and `action_type`. Every step keeps `name` and `action_type`, so a reader that knows only version 0 can still display the definition.

The catalog is cited by hash because an inscription is permanent and the file that defines the catalog is not.

## Specified types

`process_instance` has `template_id` and `creator` (an x-only key). `step_execution` has `step_index`, `status` (`completed` or `rejected`), `actor` (an x-only key) and an optional `data_hash`. `state_digest` summarises an institution's L2 activity over a range of blocks and refers to the Bitcoin transactions that commit to it. The full definitions and examples are in the repository.

## Versioning

A change that would make an existing reader misinterpret a body increments `v` for that type. Bodies already inscribed cannot be changed, so a reader must continue to support every version that has been inscribed.

## Validation

```bash
git clone https://github.com/Bitcoin-Institutions/BINST-protocol
cd BINST-protocol/schema
ajv validate --spec=draft2020 -s binst-metaprotocol.json -d examples/institution.json
```

A valid body is not necessarily a genuine one. Validation checks form; [provenance](../bitcoin/provenance.md) establishes origin.
