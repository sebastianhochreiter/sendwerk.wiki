# Development

## Repository layout

Sendwerk is a Rust workspace:

- `crates/sendwerk-core`: domain types and rules (transfers, requests, links,
  validation);
- `crates/sendwerk-storage`: chunk store on local disk and S3 compatible
  storage;
- `crates/sendwerk-db`: redb tables and repositories;
- `crates/sendwerk-api`: axum server, pages, REST API and mail;
- `docs/`: landing page published with GitHub Pages;
- `deploy/`: systemd, nginx, container catalogue files;
- `tests/e2e/`: end-to-end flows against a real binary.

The server code contains no `unsafe` blocks outside tests. The only C in the
build is `ring`, pulled in through rustls.

## Build and test

```bash
cargo fmt --all
cargo test --target x86_64-unknown-linux-musl
cargo build --release --target x86_64-unknown-linux-musl
cargo clippy --workspace --all-targets --target x86_64-unknown-linux-musl -- -D warnings
```

Building for musl needs a C compiler for the target because `ring` assembles C;
install `musl-tools` and set `CC_x86_64_unknown_linux_musl=musl-gcc`. On a host
without a suitable C toolchain, a `zig cc` wrapper works as well.

The release binary has a 5 MiB size budget enforced by CI. Release builds use
`opt-level = "z"`, fat LTO, one codegen unit, `panic = "abort"` and symbol
stripping.

## End-to-end checks

`tests/e2e/run.sh` starts real instances on local ports and runs the browser and
HTTP flows. It expects the release binary:

```bash
bash tests/e2e/run.sh target/x86_64-unknown-linux-musl/release/sendwerk
```

Before running browser flows, make sure no stale Sendwerk process holds the test
ports. The flows cover uploads, downloads, limits, passwords, mail codes, file
requests, encryption, branding, scans and webhooks.

## Releases and verification

Releases are built in public GitHub Actions CI, signed with Sigstore and shipped
with a CycloneDX software bill of materials. Each release includes the static
binary, `.sha256` checksum, Sigstore bundle and SBOM. Verify a download with
`cosign verify-blob` using the workflow identity
`^https://github.com/sebastianhochreiter/sendwerk/` and issuer
`https://token.actions.githubusercontent.com`.

## Contributing

- Read `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` and `CLA.md`.
- Contributions require the contributor licence agreement because the project
  offers a commercial licence alongside AGPL-3.0-or-later.
- Keep the security invariants: only streaming downloads, atomic limit
  counting, no secrets in logs, no plaintext access to encrypted transfers, and
  no German UI strings on English pages.
- Open a focused pull request with tests and a short description of what
  changed and how it was checked.
- Report vulnerabilities privately, not through public issues.
