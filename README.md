# bolt-proto

This repository contains the Protocol Buffer definitions for Bolt Protocol, which enables zero-slippage trading, on-demand liquidity, and cross-chain compatibility.

## Documentation

Comprehensive documentation is available in the `docs` directory:

- [Protocol Overview](./docs/protocol_overview.md) - High-level overview of the protocol
- [Oracle Service](./docs/oracle_service.md) - Detailed documentation for the Oracle Service
- [Message Flow](./docs/message_flow.md) - Visualization of how messages flow through the system

## Code Generation

To build the proto files into generated types, use the examples folder.

### Rust

```sh
just rust
```

Needs podman or docker: the `fn pair()` accessors and the `ReflectionFiles` impls in `bolt_ext.rs` come from `plugins/bolt-proto-extensions`, which buf runs from `ghcr.io/phi-labs-ltd/bolt-proto-extensions:latest` (`scripts/bolt-proto-extensions`).

That image only changes on a release, so to try a change to the plugin, build it locally and point
the script at it, as CI does. The script prefers podman, so run it with the tool that built the image:

```sh
docker build -t bolt-proto-extensions:dev plugins/bolt-proto-extensions
BOLT_PROTO_EXTENSIONS_RUNTIME=docker BOLT_PROTO_EXTENSIONS_IMAGE=bolt-proto-extensions:dev just rust
```

This produces two crates in the `rust/` workspace, ready to publish to kellnr:

- `rust/bolt` is `bolt-proto`, generated from `bolt/`.
- `rust/cex` is `cex-proto`, generated from `cex/`. It depends on `bolt-proto` for the shared `bolt.*` types.

For each crate:

- `Cargo.toml` is committed and holds the crate version — bump it there before publishing.
- `src/` holds one generated module file per proto package (gitignored), exposing the module tree
  (`bolt::{domain}::{subdomain}::v{N}` or `cex::{subdomain}::v{N}`). For `bolt-proto`, the tree is in
  the generated `generated.rs`, while `lib.rs`, `numeric.rs` and `stream_cache/` are hand-written
  and committed.
  `cex-proto`'s `src/` is fully generated.
- `bolt-proto` ships `bolt_proto::stream_cache`: reorg-aware caches (Latest/Safe/Finalized/Removed,
  with pruning) for `prices.v2.StreamPrices` and `settlement.public.v3.SubscribeLiquidityUpdates`.
  The tokio-based `manager` module is behind the opt-in `stream-manager` feature.
- Every generated gRPC server (`{Service}Server<T>`, behind the default `grpc` feature) implements
  `bolt_proto::ReflectionFiles`: the encoded descriptor sets a gRPC reflection service needs to
  resolve that service, i.e. its package and every package and `google.protobuf` file it imports,
  transitively. Register each with tonic-reflection's `register_encoded_file_descriptor_set` so
  clients like grpcurl can resolve the service. The sets also define the other services in those
  packages. Naming the served services with `with_service_name` keeps the others out of the
  service list, but reflection still describes them to a client that names them, so a server
  that must not expose them removes them from the sets before registering.
- `bolt-proto` implements `From` in both directions between numeric v3's `UInt128` and `u128`, and,
  behind the opt-in `num` feature, between `UInt256` and ruint's `U256`, which is also alloy's.

A release publishes both crates at the version in the release title.

Publishing requires the kellnr index URL in `.cargo/config.toml` and a token in
`CARGO_REGISTRIES_KELLNR_TOKEN`:

```sh
cd rust && cargo publish --package bolt-proto --registry kellnr
cd rust && cargo publish --package cex-proto --registry kellnr
```

### Golang

```sh
buf generate --template buf.gen.go.yaml
```

The generated Go code will be created inside the `go` folder.
