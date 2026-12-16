# Change: Clear the nightly vulnerability scan (Go 1.26.12 and patched modules)

## Why

The Nightly Vulnerability Scan and the scan job inside Nightly have failed on
every run since at least 2026-12-13 (issue #269 has been open since
2026-11-11). `govulncheck` exits 3 because reachable code calls vulnerable
symbols:

- Go standard library `net/http` and `mime/multipart` at go1.26.10
  (GO-2026-7052, -7051, -7049, -7039, -7037, -6859; fixed in go1.26.11 and
  go1.26.12). Reached from `pkg/secrets` (Vault client), `services/iam`
  (NATS connect, tenant purge) and `tools/gen-api-docs`.
- `github.com/go-jose/go-jose/v4` v4.1.4 (GO-2026-6813, -6812, -6810, -6811;
  fixed in v4.1.5 and v4.1.6), pulled in by `coreos/go-oidc`.

The same scan also lists module-level findings that are not called today:
`golang.org/x/net` v0.60.0 (GO-2026-6866, -6860), `klauspost/compress`
v1.18.7 (GO-2026-6865) and `golang.org/x/crypto` v0.57.0 (GO-2026-5932).

## What Changes

- **CI toolchain**: every `actions/setup-go` pin in `.github/workflows/`
  moves from `1.26.10` to `1.26.12` (ci, nightly, nightly-vuln-scan,
  nightly-doc-drift).
- **Modules** (`go.mod`, `go.sum`):
  - `github.com/go-jose/go-jose/v4` v4.1.4 → v4.1.8
  - `golang.org/x/net` v0.60.0 → v0.64.0
  - `github.com/klauspost/compress` v1.18.7 → v1.20.5
  - `golang.org/x/crypto` v0.57.0 → v0.60.0 (required by x/net v0.64.0)
  - knock-on: `golang.org/x/sync` v0.25.0, `x/sys` v0.50.0, `x/text` v0.44.0
- **No application code changes.** The `go` directive stays at `1.26.0`.
- **Not in scope**: the Node.js 20 deprecation warning on `actions/*@v4`
  (a warning, not a failure), and the `govulncheck@v1.1.4` pin.

## Impact

- Affected specs: `ci-security`
- Affected code: `go.mod`, `go.sum`, `.github/workflows/*.yml`
- Developers building locally on Go older than 1.26.12 still compile, but
  only CI's toolchain carries the standard-library fixes. Release images
  must be built with go1.26.12 or later.
- Rollback: revert the commit; no data or schema is touched.
