## ADDED Requirements

### Requirement: Nightly vulnerability scan has no reachable findings

The Go toolchain pinned in CI and the module versions in `go.mod` SHALL be at
or above the fixed version of every vulnerability that `govulncheck` reports
as reachable from Thittam code, so that the nightly scan exits `0`.

#### Scenario: Standard-library fix released
- **WHEN** `govulncheck` reports a reachable standard-library vulnerability fixed in a newer Go patch release
- **THEN** every `go-version` pin in `.github/workflows/` moves to that patch release in one change

#### Scenario: Dependency fix released
- **WHEN** `govulncheck` reports a reachable vulnerability in a module dependency
- **THEN** that module is upgraded to the fixed version or a later patch of the same minor line, and `go test ./... -short` passes

#### Scenario: Scan is clean
- **WHEN** the nightly scan exits `0`
- **THEN** the workflow closes the open `vuln-scan` issue
