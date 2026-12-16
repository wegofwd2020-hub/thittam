# Tasks

## 1. Upgrade
- [x] 1.1 Bump `go-version` to `1.26.12` in every workflow
- [x] 1.2 `go get` go-jose v4.1.8, x/net v0.64.0, compress v1.20.5, x/crypto v0.60.0; `go mod tidy`

## 2. Verification
- [x] 2.1 `go build ./...` and `go vet ./...` on go1.26.12
- [x] 2.2 `go test ./... -short` on go1.26.12: 44 packages pass
- [x] 2.3 Every "Fixed in" version from the 2026-12-16 scan log is at or below the new version
- [ ] 2.4 `govulncheck ./...` exits 0 in CI (could not reach vuln.go.dev from the authoring machine)
- [ ] 2.5 Integration suite (`-tags=integration`) green in CI
- [ ] 2.6 Next nightly run closes issue #269 on its own
