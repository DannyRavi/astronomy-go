# Changelog

All notable changes to this project are documented in this file.

## [0.1.0] - 2026-12-07

Initial independent release, prepared from the final tested state of the Go
implementation. The `v0.1.0` tag has not been created yet.

### Added

- Standalone Go module at `github.com/DannyRavi/astronomy-go`.
- Pure-Go astronomy library, importable as
  `github.com/DannyRavi/astronomy-go/astronomy`, covering time, positions,
  coordinate systems, observers, phenomena, gravity simulation, and
  user-defined stars.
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
- The public package now lives in the `astronomy/` subdirectory and is
  imported as `github.com/DannyRavi/astronomy-go/astronomy`.
- Test files and test data live beside the package in `astronomy/`, keeping
  the internal test suite in the same directory as the implementation.
- Test fixtures moved from the upstream `generate/` tree into
  `astronomy/testdata/`.
- Demo programs moved from `demo/golang/` to `examples/` and now import the
  `github.com/DannyRavi/astronomy-go/astronomy` package.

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
