# Changelog

All notable changes to this project are documented in this file.

## [0.2.0] - Unreleased

Prepared from the published `v0.1.0` release. This release moves the library
package, its tests, and its test data into the `astronomy/` subdirectory and
changes the package import path. This is a **breaking import-path change** for
consumers of `v0.1.0`. The public API and astronomical algorithms are
unchanged.

### Changed

- The package, all test files, and the test fixtures now live under
  `astronomy/`.
- The package import path changes from
  `github.com/DannyRavi/astronomy-go` to
  `github.com/DannyRavi/astronomy-go/astronomy`.
- Test fixtures move from the module-root `testdata/` directory to
  `astronomy/testdata/`.
- The examples import the new package path.
- Documentation, README installation instructions, and release notes are
  updated for the new layout.
- The Go module path remains `github.com/DannyRavi/astronomy-go`.

### Compatibility

- `v0.1.0` import path: `github.com/DannyRavi/astronomy-go`
- `v0.2.0` import path: `github.com/DannyRavi/astronomy-go/astronomy`

Consumers upgrading from `v0.1.0` must update their import paths. No exported
identifier, function signature, or numerical behavior changed.

## [0.1.0] - 2026-12-07

First published release. Tagged on GitHub as `v0.1.0` at commit `e1c1eb5`.
The package is at the module root and is imported as
`github.com/DannyRavi/astronomy-go`.

### Added

- Standalone Go module at `github.com/DannyRavi/astronomy-go`.
- Pure-Go astronomy library covering time, positions, coordinate systems,
  observers, phenomena, gravity simulation, and user-defined stars.
- Self-contained unit tests, including the JPL Horizons galactic-coordinate
  fixture and the atmosphere reference data.
- Benchmarks for the main calculation paths.
- Runnable examples under `examples/`.
- Go-only GitHub Actions workflow for formatting, vetting, tests, race
  detection, and CGO-disabled tests.
- Migration and provenance notes in `docs/migration.md`.

### Changed

- Module path changed from `github.com/cosinekitty/astronomy/source/golang`
  to `github.com/DannyRavi/astronomy-go`.
- Test fixtures moved from the upstream `generate/` tree into the module-root
  `testdata/` directory.
- Demo programs moved from `demo/golang/` to `examples/`.

### Removed

- All non-Go language implementations and their build systems.
- C, Python, and JavaScript cross-language comparison and benchmark scripts.
- Upstream code-generation tooling and other language-specific CI workflows.
- The unused Go logo asset.

### Preserved

- The complete Go implementation and its behavior.
- The relevant Git history, including commits authored by Don Cross and
  Danny Ra.
- The original MIT license and copyright notices.
- Attribution to the upstream Astronomy Engine project and PR #412.
