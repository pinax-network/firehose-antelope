# AGENTS.md

Guidance for coding agents working in this repository.

## What this repo is

The Antelope (EOS, WAX, Telos, ...) integration of
[firehose-core](https://github.com/streamingfast/firehose-core): the `fireantelope` binary, which reads the
node's deep-mind console output and turns it into Firehose blocks. Everything generic (reader, merger, relayer,
Firehose and Substreams servers) comes from firehose-core, as a Go dependency and as the `firecore` binary in the
Docker image.

The default branch is `develop`. Changes go through a pull request; the `Test` check must pass.

## Layout

- `cmd/fireantelope/` — the binary: the firehose-core chain definition, flags and tools.
- `codec/` — the console reader and ABI decoding. `codec/antelope/leap_v5` and `codec/antelope/spring_v1` hold the
  per-node-version types and conversion to protobuf; `codec/testdata/` holds deep-mind logs and their expected output.
- `proto/` — the block protobuf definitions (published to buf.build as `pinax/firehose-antelope`).
- `types/` — the generated Go types (`types/pb`, generated with `types/pb/generate.sh`; do not edit `*.pb.go` by hand).
- `devel/` — local run configurations.
- `Dockerfile`, `.github/workflows/docker.yml` — the image; `.github/workflows/main.yml` — build and tests.

## Checks

CI (`.github/workflows/main.yml`, the `Test` check) builds the repository and runs the whole test suite on every pull
request:

```bash
go build ./...
./bin/test.sh
```

Do not run these yourself before pushing: open the pull request and let CI run them. Watch the result
(`gh pr checks <number> --watch`), read the log of a failing check (`gh run view <run id> --log-failed`) and fix what
it reports. While working on a change you may run the tests of the package you are touching, for example
`go test ./codec/antelope/spring_v1/`.

Go comes from the `go` directive in `go.mod`. No other tools are needed unless the protobuf definitions change.

## Conventions

- Keep changes small and follow the code around them. No new dependencies without a reason stated in the pull request.
- A change to `proto/` changes the block format every consumer decodes: regenerate `types/pb`, and say in the pull
  request whether existing merged blocks stay readable.
- When a test in `codec/` compares against golden files in `codec/testdata/`, update them only when the change in
  output is intended, and say so in the pull request.
- Pull request titles are a plain lowercase summary, like `bump firehose-core to v1.22.1`.

## Bumping firehose-core

`go get github.com/streamingfast/firehose-core@<version>` and `go mod tidy`, then check what else has to move:

- the `go` directive, and with it the `golang:` build image in `Dockerfile`;
- the `replace` directives, which mirror firehose-core's own (`overseer`, `protoreflect`, `wazero`);
- other `streamingfast/*` modules (substreams, bstream, dstore), which `go mod tidy` moves along: name the new
  substreams version in the pull request;
- flags, defaults and behaviour named in the firehose-core release notes that `cmd/fireantelope` or `devel/` use.

The Docker image copies `firecore` from `ghcr.io/streamingfast/firehose-core:<the version in go.mod>`, so the bump also
changes the `firecore` binary operators run. Carry operator-facing points from the firehose-core release notes (deploy
order, renamed flags, new defaults) into the pull request.

## Releases

- Versions are `vMAJOR.MINOR.PATCH` tags on `develop`. v2 is for chains on Spring nodes, v1 for chains on Leap.
- Pushing a `v*` tag builds and publishes `ghcr.io/pinax-network/firehose-antelope:<tag>` and moves `latest`.
- Release notes are for operators of Firehose and Substreams on Antelope chains. Start with
  "Firehose Antelope <version> ...". For a firehose-core bump, say which firehose-core and substreams versions the
  release ships and what they change for operators, and put any required deploy order under "Before deploy".
