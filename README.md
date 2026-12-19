# @mongorpc/proto

Protocol Buffer definitions for the MongoRPC v1 API (`mongorpc.v1.MongoRPC`), shared by the server and every SDK.

| Path | What it is |
|------|------------|
| `mongorpc/v1/` | The v1 API: documents, queries, writes, aggregation, transactions, change streams |
| `mongorpc/*.proto` | Pre-1.0 definitions (`package mongorpc`), kept only for legacy SDKs |

The server serves this API over gRPC, gRPC-Web and Connect (protobuf or JSON) on one port, so any of those clients can use these definitions.

## Working with Buf

This repository is a [Buf](https://buf.build) v2 module (`buf.build/mongorpc/mongorpc`).

```bash
buf build      # compile
buf lint       # STANDARD rules; v1.0.0 names are grandfathered in buf.yaml
buf breaking --against '.git#branch=main'
buf generate   # reference Go + TypeScript output in gen/ (see buf.gen.yaml)
```

CI (`.github/workflows/buf.yml`) runs build, lint and breaking-change checks on every pull request. Add the `buf skip breaking` label to a PR that intentionally breaks the API.

### Publishing to the Buf Schema Registry

Pushes to `main` and `v*` tags publish the module to `buf.build/mongorpc/mongorpc` once the repository has a `BUF_TOKEN` secret (a BSR bot token with write access to the `mongorpc` organization). Without the secret, publishing is skipped and the checks still run.

Once published, clients can generate code without cloning this repository, for example:

```bash
buf generate buf.build/mongorpc/mongorpc --template buf.gen.yaml
```

or install generated SDKs from the BSR, such as `npm install @buf/mongorpc_mongorpc.bufbuild_es`.

## License

See [LICENSE](LICENSE).
