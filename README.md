# `pb-rules`

Clean, minimal, **Protobuf Editions-first (`2023`–`2026`)** lint and breaking-change ruleset for [`pb`](https://github.com/greatliontech/pb), authored entirely in declarative `celEnv: 1` YAML with deterministic `--fix` quick-fixes and reusable exported CEL predicates.

- **83 rules total**: **44 lint** rules across 4 tags (`STYLE`, `STRUCTURE`, `DOCS`, `EDITIONS`) and **39 breaking** rules across 3 tags (`WIRE`, `WIRE_JSON`, `SOURCE`).
- **12 auto-fixing lint rules**: every deterministic identifier rule in `STYLE` ships a `fix.replacement_cel` quick-fix usable from `pb lint --fix` and `pb lsp` code actions.
- **Editions-native**: inspects resolved `features(desc)` (`field_presence`, `message_encoding`, `enum_type`, `utf8_validation`, `json_format`) across `proto2`, `proto3`, and Editions `2023`–`2026`, so migrating to Editions with equivalent features produces zero false-positive breaking errors.
- **Package-scoped `SOURCE` breaking checks**: moving declarations between files within the same package is allowed without spurious errors.
- **91 exported `celEnv: 1` helper functions**: import `pb-rules` into your own `*.rules.yaml` files to reuse canonical wire, JSON, map-entry, Editions feature, option, and naming predicates without duplicating CEL logic.
- **Zero legacy bloat**: omits language-specific legacy codegen options and Google AIP conventions. Teams migrating existing Buf configurations can use [`github.com/greatliontech/buf-rules`](https://github.com/greatliontech/buf-rules) for exact Buf rule ID compatibility.

---

## Contents

- [Quickstart](#quickstart)
- [Category Summary](#category-summary)
- [Lint Rules (44)](#lint-rules-44)
  - [`STYLE` (13 rules, 12 auto-fix)](#style-13-rules-12-auto-fix)
  - [`STRUCTURE` (15 rules)](#structure-15-rules)
  - [`DOCS` (8 rules)](#docs-8-rules)
  - [`EDITIONS` (8 rules)](#editions-8-rules)
- [Breaking Rules (39)](#breaking-rules-39)
  - [File (1 rule)](#file-1-rule)
  - [Field (11 rules)](#field-11-rules)
  - [Deletion & Reserved Ranges (16 rules)](#deletion--reserved-ranges-16-rules)
  - [Entity & RPC (11 rules)](#entity--rpc-11-rules)
- [Reusing Exported CEL Helpers (91)](#reusing-exported-cel-helpers-91)
- [Development & Testing](#development--testing)
- [License](#license)

---

## Quickstart

Pin `github.com/greatliontech/pb-rules` in `pb.yaml` and select the tags that fit your repository:

```yaml title="pb.yaml"
module: github.com/acme/orders
root: proto
lint:
  rulesets:
    - path: github.com/greatliontech/pb-rules
      version: v0.1.1
      alias: pb
  enable:
    - pb:EDITIONS
    - pb:STRUCTURE
    - pb:STYLE
  # Optional: require leading comments on all declarations
  # - pb:DOCS
  params:
    pb:EDITION_REQUIRED:
      min_edition: "2023"
breaking:
  against: main
  rulesets:
    - path: github.com/greatliontech/pb-rules
      version: v0.1.1
      alias: pb
  enable:
    - pb:SOURCE
  params:
    pb:SOURCE:
      ignore_unstable_packages: true
```

Pin in `pb.lock`, apply deterministic quick-fixes, and run checks:

```sh
pb dep tidy
pb lint --fix
pb check
```

Release tags starting at `v0.1.1` are signed keyless with Sigstore `gitsign` in offline Rekor mode (embedding the `TransparencyLogEntry` unsigned CMS attribute, OID `1.3.6.1.4.1.57264.3.1`) so consumers can verify Git tag provenance fully offline with `pb dep verify` under `trust.posture: require-provenance`.

---

## Category Summary

| Kind | Tag | Rules | Auto-fix (`--fix`) | Purpose |
| :--- | :--- | ---: | ---: | :--- |
| `lint` | `STYLE` | 13 | 12 | Canonical casing, enum prefixes, zero-value suffix, service suffix, filename casing |
| `lint` | `STRUCTURE` | 15 | 0 | Package/directory layout, acyclic packages, version suffixes, clean imports, enum/RPC hygiene |
| `lint` | `DOCS` | 8 | 0 | Non-empty leading comments on declarations |
| `lint` | `EDITIONS` | 8 | 0 | Explicit syntax/edition (`2023`/`2024`/`2026`) and modern resolved Editions features |
| `breaking` | `WIRE` | 16 | — | Binary wire-format compatibility |
| `breaking` | `WIRE_JSON` | 23 | — | Binary wire + canonical Protobuf JSON compatibility |
| `breaking` | `SOURCE` | 31 | — | Package-scoped source/API compatibility (allows moving declarations across files within a package) |

---

## Lint Rules (44)

### `STYLE` (13 rules, 12 auto-fix)

Defined in [`lint/style.rules.yaml`](lint/style.rules.yaml).

| Rule ID | Target | `--fix` | Parameters (default) | Description |
| :--- | :--- | :---: | :--- | :--- |
| `MESSAGE_PASCAL_CASE` | `message` | Yes | — | Message names use `PascalCase` |
| `FIELD_LOWER_SNAKE_CASE` | `field` | Yes | — | Field names use `lower_snake_case` |
| `ONEOF_LOWER_SNAKE_CASE` | `oneof` | Yes | — | Non-synthetic oneof names use `lower_snake_case` |
| `EXTENSION_LOWER_SNAKE_CASE` | `extension` | Yes | — | Extension field names use `lower_snake_case` |
| `ENUM_PASCAL_CASE` | `enum` | Yes | — | Enum names use `PascalCase` |
| `ENUM_VALUE_UPPER_SNAKE_CASE` | `enum-value` | Yes | — | Enum value names use `UPPER_SNAKE_CASE` |
| `ENUM_VALUE_PREFIX` | `enum-value` | Yes | — | Enum values start with `<ENUM_NAME>_` in `UPPER_SNAKE_CASE` |
| `ENUM_ZERO_VALUE_SUFFIX` | `enum-value` | Yes | `suffix: string` (`"_UNSPECIFIED"`) | Zero enum values end with `suffix` |
| `SERVICE_PASCAL_CASE` | `service` | Yes | — | Service names use `PascalCase` |
| `SERVICE_SUFFIX` | `service` | Yes | `suffix: string` (`"Service"`) | Service names end with `suffix` |
| `RPC_PASCAL_CASE` | `method` | Yes | — | RPC method names use `PascalCase` |
| `PACKAGE_LOWER_SNAKE_CASE` | `package` | Yes\* | — | Dot-separated package segments use `lower_snake_case` |
| `FILE_LOWER_SNAKE_CASE` | `file` | No | — | Basenames use `lower_snake_case.proto` (requires renaming file on disk) |

\* For `target: package`, `pb lint --fix` patches the first file of the package per invocation; single-file packages fix in one pass, and multi-file packages converge by re-running `pb lint --fix`. Note that identifier fixes update the declaration site only (references inside the schema are not renamed automatically).

### `STRUCTURE` (15 rules)

Defined in [`lint/structure.rules.yaml`](lint/structure.rules.yaml).

| Rule ID | Target | `--fix` | Parameters (default) | Description |
| :--- | :--- | :---: | :--- | :--- |
| `PACKAGE_DEFINED` | `file` | No | — | Every file declares a non-empty `package` |
| `PACKAGE_DIRECTORY_MATCH` | `file` | No | — | Non-empty packages match their file directory (`acme.v1` → `acme/v1`) |
| `DIRECTORY_SAME_PACKAGE` | `set` | No | — | Files in the same directory share one `package` |
| `PACKAGE_SAME_DIRECTORY` | `package` | No | — | All files in a `package` live in one directory |
| `PACKAGE_NO_IMPORT_CYCLE` | `set` | No | — | No cyclic imports between Protobuf packages |
| `PACKAGE_VERSION_SUFFIX` | `file` | No | — | Non-empty packages end with a version segment (`.v1`, `.v1alpha1`, `.v1beta1`, `.v1p1beta1`, `.v1test*`) |
| `STABLE_PACKAGE_NO_IMPORT_UNSTABLE` | `file` | No | — | Stable packages (`.vN`) do not import unstable packages (`alpha`, `beta`, `test`) |
| `IMPORT_USED` | `file` | No | — | Every direct `import` is referenced directly or re-exported via `import public` |
| `IMPORT_NO_PUBLIC` | `file` | No | — | Files do not use `import public` |
| `IMPORT_NO_WEAK` | `file` | No | — | Files do not use `import weak` |
| `ENUM_FIRST_VALUE_ZERO` | `enum` | No | — | First enum value has number `0` |
| `ENUM_NO_ALLOW_ALIAS` | `enum` | No | — | Enums do not set `option allow_alias = true` |
| `RPC_REQUEST_STANDARD_NAME` | `method` | No | `allow_empty: bool` (`false`) | Request type is `<Method>Request` or `<Service><Method>Request` (or `google.protobuf.Empty` when `allow_empty: true`) |
| `RPC_RESPONSE_STANDARD_NAME` | `method` | No | `allow_empty: bool` (`false`) | Response type is `<Method>Response` or `<Service><Method>Response` (or `google.protobuf.Empty` when `allow_empty: true`) |
| `RPC_REQUEST_RESPONSE_UNIQUE` | `set` | No | `allow_same: bool` (`false`), `allow_empty_requests: bool` (`false`), `allow_empty_responses: bool` (`false`) | Request and response message types are unique across RPC methods |

### `DOCS` (8 rules)

Defined in [`lint/docs.rules.yaml`](lint/docs.rules.yaml). Trailing, detached, and whitespace-only comments do not satisfy these rules.

| Rule ID | Target | `--fix` | Description |
| :--- | :--- | :---: | :--- |
| `COMMENT_MESSAGE` | `message` | No | Messages have a non-empty leading comment |
| `COMMENT_FIELD` | `field` | No | Fields have a non-empty leading comment |
| `COMMENT_ONEOF` | `oneof` | No | Non-synthetic oneofs have a non-empty leading comment |
| `COMMENT_EXTENSION` | `extension` | No | Extension fields have a non-empty leading comment |
| `COMMENT_ENUM` | `enum` | No | Enums have a non-empty leading comment |
| `COMMENT_ENUM_VALUE` | `enum-value` | No | Enum values have a non-empty leading comment |
| `COMMENT_SERVICE` | `service` | No | Services have a non-empty leading comment |
| `COMMENT_RPC` | `method` | No | RPC methods have a non-empty leading comment |

### `EDITIONS` (8 rules)

Defined in [`lint/editions.rules.yaml`](lint/editions.rules.yaml).

| Rule ID | Target | `--fix` | Parameters (default) | Description |
| :--- | :--- | :---: | :--- | :--- |
| `SYNTAX_SPECIFIED` | `file` | No | — | Files explicitly declare an `edition` or `syntax` |
| `EDITION_REQUIRED` | `file` | No | `min_edition: string` (`"2023"`) | Files use Protobuf Editions at or above `min_edition` (`"2023"`, `"2024"`, or `"2026"`; unknown values fail closed) |
| `FIELD_NO_LEGACY_REQUIRED` | `field` | No | — | Fields do not resolve `field_presence = LEGACY_REQUIRED` (`proto2` `required`) |
| `FIELD_NO_DELIMITED_ENCODING` | `field` | No | — | Non-map message fields do not resolve `message_encoding = DELIMITED` (`proto2` groups) |
| `ENUM_OPEN` | `enum` | No | — | Enums resolve `enum_type = OPEN` for forward compatibility |
| `STRING_UTF8_VERIFY` | `field` | No | — | String fields (including `map` string keys and values) resolve `utf8_validation = VERIFY` |
| `MESSAGE_JSON_FORMAT_ALLOW` | `message` | No | — | Messages resolve `json_format = ALLOW` |
| `ENUM_JSON_FORMAT_ALLOW` | `enum` | No | — | Enums resolve `json_format = ALLOW` |

---

## Breaking Rules (39)

Every breaking rule declares `ignore_unstable_packages: bool` (default `false`) to optionally skip packages matching `unstablePackage(pkg)` (`alpha`, `beta`, `test`).

### File (1 rule)

Defined in [`breaking/file.rules.yaml`](breaking/file.rules.yaml).

| Rule ID | Target | Tags | Description |
| :--- | :--- | :--- | :--- |
| `FILE_SAME_PACKAGE` | `file` | `SOURCE`, `WIRE_JSON`, `WIRE` | File keeps the same `package` declaration |

### Field (11 rules)

Defined in [`breaking/field.rules.yaml`](breaking/field.rules.yaml).

| Rule ID | Target | Tags | Description |
| :--- | :--- | :--- | :--- |
| `FIELD_SAME_NAME` | `field` | `SOURCE`, `WIRE_JSON` | Field keeps the same identifier |
| `FIELD_SAME_JSON_NAME` | `field` | `SOURCE`, `WIRE_JSON` | Field keeps the same resolved `json_name` |
| `FIELD_SAME_TYPE` | `field` | `SOURCE` | Field keeps the same type and message encoding (including map key/value types) |
| `FIELD_SAME_CARDINALITY` | `field` | `SOURCE` | Field keeps the same effective cardinality (`map`, `repeated`, `legacy_required`, `explicit`, `implicit`) |
| `FIELD_WIRE_COMPATIBLE_TYPE` | `field` | `WIRE` | Field type change preserves binary wire encoding (including `string` → `bytes`, compatible varint/fixed groups, compatible enum migrations, and `map<K, V>` ↔ `repeated Entry`) |
| `FIELD_WIRE_COMPATIBLE_CARDINALITY` | `field` | `WIRE` | Field keeps `repeated` vs singular and `LEGACY_REQUIRED` status (allows `explicit` ↔ `implicit` and `map` ↔ `repeated`) |
| `FIELD_WIRE_JSON_COMPATIBLE_TYPE` | `field` | `WIRE_JSON` | Field type change preserves both binary wire and canonical JSON encoding |
| `FIELD_WIRE_JSON_COMPATIBLE_CARDINALITY` | `field` | `WIRE_JSON` | Field keeps wire-compatible cardinality and `map` vs non-`map` status |
| `FIELD_SAME_ONEOF` | `field` | `SOURCE`, `WIRE_JSON`, `WIRE` | Field does not move into, out of, or between non-synthetic oneofs |
| `FIELD_SAME_DEFAULT` | `field` | `SOURCE`, `WIRE_JSON`, `WIRE` | Field keeps the same `default` value |
| `FIELD_SAME_UTF8_VALIDATION` | `field` | `SOURCE` | String field (including map string keys/values) keeps the same resolved `utf8_validation` |

### Deletion & Reserved Ranges (16 rules)

Defined in [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml). Child deletion rules suppress spurious findings when their enclosing message, enum, or service is deleted.

| Rule ID | Target | Tags | Description |
| :--- | :--- | :--- | :--- |
| `PACKAGE_NO_DELETE` | `package` | `SOURCE` | Package is not deleted |
| `MESSAGE_NO_DELETE` | `message` | `SOURCE` | Message is not deleted from its package (moving across files in the same package is allowed) |
| `ENUM_NO_DELETE` | `enum` | `SOURCE` | Enum is not deleted from its package |
| `SERVICE_NO_DELETE` | `service` | `SOURCE` | Service is not deleted from its package |
| `EXTENSION_NO_DELETE` | `extension` | `SOURCE` | Extension is not deleted from its package |
| `RPC_NO_DELETE` | `method` | `SOURCE` | RPC method is not deleted from a retained service |
| `ONEOF_NO_DELETE` | `oneof` | `SOURCE` | Non-synthetic oneof is not deleted from a retained message |
| `ENUM_VALUE_NO_DELETE` | `enum-value` | `SOURCE` | Enum value is not deleted from a retained enum |
| `ENUM_VALUE_NO_DELETE_UNLESS_NUMBER_RESERVED` | `enum-value` | `WIRE`, `WIRE_JSON` | Deleted enum value has its number covered by an inclusive `reserved` range |
| `ENUM_VALUE_NO_DELETE_UNLESS_NAME_RESERVED` | `enum-value` | `WIRE_JSON` | Deleted enum value has both its number and name in `reserved` |
| `FIELD_NO_DELETE` | `field` | `SOURCE` | Field is not deleted from a retained message |
| `FIELD_NO_DELETE_UNLESS_NUMBER_RESERVED` | `field` | `WIRE`, `WIRE_JSON` | Deleted field has its number covered by a half-open descriptor `reserved` range |
| `FIELD_NO_DELETE_UNLESS_NAME_RESERVED` | `field` | `WIRE_JSON` | Deleted field has both its number and name in `reserved` |
| `RESERVED_MESSAGE_NO_DELETE` | `message` | `SOURCE`, `WIRE_JSON`, `WIRE` | Retained message does not drop any `reserved` range or name |
| `RESERVED_ENUM_NO_DELETE` | `enum` | `SOURCE`, `WIRE_JSON`, `WIRE` | Retained enum does not drop any `reserved` range or name |
| `EXTENSION_MESSAGE_NO_DELETE` | `message` | `SOURCE` | Retained message does not drop or shrink any `extensions` range |

### Entity & RPC (11 rules)

Defined in [`breaking/entity.rules.yaml`](breaking/entity.rules.yaml).

| Rule ID | Target | Tags | Description |
| :--- | :--- | :--- | :--- |
| `ENUM_VALUE_SAME_NAME` | `enum-value` | `SOURCE`, `WIRE_JSON` | Enum value keeps the same identifier |
| `ENUM_SAME_TYPE` | `enum` | `SOURCE` | Enum does not change between `OPEN` and `CLOSED` |
| `ENUM_SAME_JSON_FORMAT` | `enum` | `SOURCE`, `WIRE_JSON` | Enum keeps the same resolved `json_format` |
| `MESSAGE_SAME_JSON_FORMAT` | `message` | `SOURCE`, `WIRE_JSON` | Message keeps the same resolved `json_format` |
| `MESSAGE_SAME_MESSAGE_SET_WIRE_FORMAT` | `message` | `SOURCE`, `WIRE_JSON`, `WIRE` | Message keeps the same `message_set_wire_format` option |
| `MESSAGE_SAME_REQUIRED_FIELDS` | `message` | `SOURCE`, `WIRE_JSON`, `WIRE` | Message keeps the same set of `LEGACY_REQUIRED` field numbers |
| `RPC_SAME_REQUEST_TYPE` | `method` | `SOURCE`, `WIRE_JSON`, `WIRE` | RPC keeps the same `input_type` |
| `RPC_SAME_RESPONSE_TYPE` | `method` | `SOURCE`, `WIRE_JSON`, `WIRE` | RPC keeps the same `output_type` |
| `RPC_SAME_CLIENT_STREAMING` | `method` | `SOURCE`, `WIRE_JSON`, `WIRE` | RPC keeps the same `client_streaming` flag |
| `RPC_SAME_SERVER_STREAMING` | `method` | `SOURCE`, `WIRE_JSON`, `WIRE` | RPC keeps the same `server_streaming` flag |
| `RPC_SAME_IDEMPOTENCY_LEVEL` | `method` | `SOURCE`, `WIRE_JSON`, `WIRE` | RPC keeps the same `idempotency_level` option |

---

## Reusing Exported CEL Helpers (91)

Other rulesets can import `pb-rules` in any `*.rules.yaml` file and call any of its **91 exported functions** through the chosen alias:

```yaml title="local.rules.yaml"
celEnv: 1
imports:
  - path: github.com/greatliontech/pb-rules
    version: v0.1.1
    alias: core
rules:
  - id: FILE_SAME_GO_PACKAGE
    kind: breaking
    target: file
    severity: error
    cel: core.fileSameOption(old, new, 'go_package')
    message:
      cel: "'file ' + old.name + ' changed go_package option'"
```

| File | Count | Exported Functions |
| :--- | ---: | :--- |
| [`lint/style.rules.yaml`](lint/style.rules.yaml) | 5 | `safeIdent`, `fileBaseName`, `enumValuePrefix`, `enumZeroValueSuffix`, `serviceSuffix` |
| [`lint/structure.rules.yaml`](lint/structure.rules.yaml) | 10 | `versionedPackage`, `stablePackage`, `unstablePackage`, `packageSameOption`, `publicExportStep`, `publicExportNames`, `importIsUsed`, `rpcRequestStandardName`, `rpcResponseStandardName`, `rpcRequestResponseUnique` |
| [`lint/editions.rules.yaml`](lint/editions.rules.yaml) | 8 | `editionNumber`, `fileIsEditions`, `fileEditionAtLeast`, `fieldIsLegacyRequired`, `fieldIsDelimitedEncoding`, `enumIsOpen`, `nonMapStringUsesUtf8Verify`, `stringUsesUtf8Verify` |
| [`breaking/file.rules.yaml`](breaking/file.rules.yaml) | 10 | `singleLine`, `sameOption`, `fileSameOption`, `fieldSameOption`, `messageSameOption`, `methodSameOption`, `skipUnstableFile`, `skipUnstablePackage`, `fileSamePackage`, `fileSameSyntax` |
| [`breaking/field.rules.yaml`](breaking/field.rules.yaml) | 25 | `fieldSameName`, `fieldSameJsonName`, `fieldIsMap`, `fieldMapEntryField`, `fieldEffectiveMessageEncoding`, `fieldEffectiveCardinality`, `fieldSameMessageOrGroupType`, `fieldSameNonMapType`, `fieldSameType`, `fieldSameLabel`, `fieldSameCardinality`, `fieldWireCompatibleCardinality`, `fieldWireJsonCompatibleCardinality`, `fieldWireCompatibleNonMapType`, `fieldWireCompatibleMapAndMessage`, `fieldWireCompatibleType`, `fieldWireJsonCompatibleNonMapType`, `fieldWireJsonCompatibleType`, `fieldSameOneof`, `fieldSameDefault`, `fieldSameCppStringType`, `fieldSameNonMapUtf8Validation`, `fieldSameUtf8Validation`, `fieldSameNonMapJavaUtf8Validation`, `fieldSameJavaUtf8Validation` |
| [`breaking/deletion.rules.yaml`](breaking/deletion.rules.yaml) | 21 | `fileNoDelete`, `packageNoDelete`, `messageNoDelete`, `packageMessageNoDelete`, `enumNoDelete`, `packageEnumNoDelete`, `serviceNoDelete`, `packageServiceNoDelete`, `extensionNoDelete`, `packageExtensionNoDelete`, `rpcNoDelete`, `oneofNoDelete`, `enumValueNoDelete`, `enumValueNoDeleteUnlessNumberReserved`, `enumValueNoDeleteUnlessNameReserved`, `fieldNoDelete`, `fieldNoDeleteUnlessNumberReserved`, `fieldNoDeleteUnlessNameReserved`, `reservedMessageNoDelete`, `reservedEnumNoDelete`, `extensionMessageNoDelete` |
| [`breaking/entity.rules.yaml`](breaking/entity.rules.yaml) | 12 | `enumValueSameName`, `enumSameType`, `enumSameJsonFormat`, `messageSameJsonFormat`, `messageNoRemoveStandardDescriptorAccessor`, `messageSameRequiredFields`, `rpcSameRequestType`, `rpcSameResponseType`, `rpcSameClientStreaming`, `messageSameMessageSetWireFormat`, `rpcSameServerStreaming`, `rpcSameIdempotencyLevel` |

> **Note on `importIsUsed`:** Because `celEnv: 1` user functions are non-recursive, `publicExportNames` traverses direct `import` targets plus up to 8 transitive `import public` hops (strictly ignoring private transitive imports).

---

## Development & Testing

Every rule file has a paired declarative `*.test.yaml` suite (including `want_fixed` golden assertions for all 12 auto-fixing rules), plus an inline `// want` fixture at [`examples/v1/order_test.proto`](examples/v1/order_test.proto).

```sh
task check          # runs pb fmt --check && pb test
pb fmt -w           # canonicalize pb.yaml, *.rules.yaml, *.test.yaml, and *.proto
pb test             # execute all rule fixture suites
```

---

## License

Licensed under the **Apache License 2.0** — see [LICENSE](LICENSE).
