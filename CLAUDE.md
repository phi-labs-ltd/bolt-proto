# bolt-proto — AI Working Guide

## Tooling

- **Buf** enforces lint (`STANDARD`, `COMMENTS`, `FILE_LOWER_SNAKE_CASE`) and breaking-change detection (`FILE`)
- Run `buf format -w` then `buf lint` before committing; lint violations are errors

---

## Rules

### Files

- File names: `lower_snake_case.proto`
- One file per service; place at `bolt/{domain}/{subdomain}/v{N}/{name}.proto`
- Package must match the directory path exactly: `bolt/outpost/market_ledger/v1/` → `package bolt.outpost.market_ledger.v1;`
- Enums live in `types.proto` in the same directory as the service file; import via `"bolt/{domain}/{subdomain}/v{N}/types.proto"`
- Asset identifiers are `string` (e.g. `"SUI"`, `"USDC"`) — never a hardcoded enum; new assets must not require a proto release

### Enums

- Enum values must be prefixed with the enum type name in `UPPER_SNAKE_CASE`
- Zero value must be `{PREFIX}_UNSPECIFIED = 0`
- Example:
  ```protobuf
  enum OrderStatus {
    ORDER_STATUS_UNSPECIFIED = 0;
    ORDER_STATUS_PENDING     = 1;
    ORDER_STATUS_FILLED      = 2;
  }
  ```
- `-Type` suffix: for classification enums (`SwapType`, `OrderType`, `CexOrderType`)
- `-Status` suffix: for lifecycle enums (`LedgerStatus`, `CexOrderStatus`, `OrderStatus`)
- When removing an enum value, `reserved` both the number and the name: `reserved 5; reserved "ORDER_STATUS_OLD";`
- When adding a new alias for an existing value, put the new alias **last** so consumers have time to migrate
- Prefer an enum over `bool` if the field has two states today but might gain more later

### Messages

- PascalCase names; no nested messages
- Every RPC has an explicit top-level `{Rpc}Request` / `{Rpc}Response` pair
- Empty messages still defined explicitly: `message GetFooRequest {}`
- Avoid messages with hundreds of fields — split by concern; large messages bloat memory and hit compiler limits
- Use different messages for RPC APIs vs persistent storage so the two schemas can evolve independently
- Prefer concrete typed fields over `google.protobuf.Any`; only reach for `Any` when the schema genuinely cannot be known statically

### Fields

- Names: `snake_case`
- Amounts, prices and fees that must be exact: `bolt.common.numeric.v3.Fraction256`, as in `bolt.assets.v2.Balance`, or `Fraction128` when every value fits in 128 bits; never a decimal or fraction string, which each system parses its own way, and not a `bolt.common.numeric` `Fraction` (v1 or v2), whose 64-bit parts can't hold every value
- Block heights: `uint64`
- DB primary keys: `int64 id`; foreign keys: `int64 {table}_id`
- External system IDs (CEX order IDs, tx digests): `string`
- Timestamps: `google.protobuf.Timestamp`
- Optional fields: use `optional` keyword
- Don't use language keywords as field names (`class`, `interface`, `package`, `type`, `return`, `from`, etc.) — generators may rename and break clients
- Never change a field's default value — old and new binaries will disagree on what an unset field means
- Never migrate a field between `repeated` and scalar (or vice versa) — silently loses data on the wire
- Proto3 has no `required` keyword; document required semantics with `// required` in the field comment
- Prefer well-known / common types where one exists: `google.protobuf.Timestamp`, `google.protobuf.Duration`, `google.type.Date`

### Services & RPCs

- Service names: PascalCase ending in `Service`
- RPC names: PascalCase action verb — `GetFoo`, `UpsertFoo`, `DeleteFoo`
- Streaming RPCs: prefix with `Stream` or `Subscribe` — `SubscribeMarketLedger`, `StreamPrices`

### Comments (enforced by `COMMENTS` lint rule)

Every service, RPC, message, enum, enum value, and field **must** have a comment or buf lint will fail.

- Messages: `// {MessageName}: {description}.`
- Fields: `// {field_name}: {description}.`
- RPCs: `// Endpoint to {action}.` or `// {description}.`
- Enum values: `// {VALUE}: {description}.`
- Include units and examples where useful: `// amount: Amount in tokens, not raw units (e.g. 1.5 SUI).`

### Custom options (`bolt/options/v1/options.proto`)

- `option (bolt.options.v1.pair) = {base: "instrument.base" quote: "instrument.quote"};` on a message makes `plugins/bolt-proto-extensions` (Go) generate `fn pair()` returning `(&str, &str)` (`Option<..>` when a path goes through a message field or an `optional` scalar)
- Both `base` and `quote` are required; paths are dotted, relative to the annotated message, and must end at a `string` field (`optional` allowed); repeated, map, oneof and enum fields are rejected at generation time
- `string base = 1 [(bolt.options.v1.validate) = "!base.is_empty()"];` on a field makes the plugin generate `fn validate(&self) -> Result<(), String>`; the value is a raw Rust bool expression, pasted verbatim, with the field bound under its Rust name (`r#type` for `type`): by value for non-optional numeric, bool and enum fields, by reference otherwise
- Repeat the option for several rules on one field; rules run in field order and the first failure returns `Err("{message}.{field}: failed `{expr}`; self = {self:?}")`. Nested messages are not validated recursively; oneof fields and empty rules are rejected at generation time
- Only `bolt.*` messages are handled (`buf.gen.rust.yaml` limits the plugin to `bolt.**`); the option on a `cex.*` message is ignored
- `just rust` runs the plugin from `ghcr.io/phi-labs-ltd/bolt-proto-extensions:latest` via podman or docker; no Go or Rust toolchain needed. Publishing a GitHub release pushes the image as `<release title>` (e.g. `v1.4.0`) and `latest`
- The plugin only resolves descriptors (paths, kinds, presence, prost names, imports) and writes one `crate::ext::impl_pair!` / `crate::ext::impl_validate!` call per message with those options, plus one `crate::ext::impl_reflection_files!` call per gRPC service regardless of options, into `bolt_ext.rs`; the `macro_rules!` in `rust/bolt/src/ext.rs` expand them into the impls. A change to the generated Rust (docs, signatures, error text) goes in `ext.rs` and ships with the crate; the Go plugin only changes when descriptor rules change
- Extension numbers 51000-51099 are reserved for bolt options; new options go in `options.proto` and get handled in `plugins/bolt-proto-extensions`, with its expansion in `rust/bolt/src/ext.rs`

### Imports

- Use fully qualified paths: `"bolt/assets/v1/assets.proto"`

### Breaking Changes

- `buf breaking --against` is enforced on CI against the published BSR module
- Never remove fields, messages, or enum values — mark reserved instead:
  ```protobuf
  reserved 3;
  reserved "old_field_name";
  ```
- Never reuse a tag number, even after `reserved` is dropped — old clients will misinterpret the wire bytes
- Never change a field number or type
- Adding optional fields and new enum values is safe

### Wire format & interchange

- Don't rely on byte-for-byte serialization stability — proto serialization is not deterministic across builds or languages; don't hash, sign, or dedupe by serialized bytes
- Don't use text format (`.textproto`) for data interchange — text format is for debugging and human-editable config; use binary on the wire
