# Astronomy Engine for Go

[![Go Reference](https://pkg.go.dev/badge/github.com/DannyRavi/astronomy-go/astronomy.svg)](https://pkg.go.dev/github.com/DannyRavi/astronomy-go/astronomy)
[![Go](https://github.com/DannyRavi/astronomy-go/actions/workflows/go.yml/badge.svg)](https://github.com/DannyRavi/astronomy-go/actions/workflows/go.yml)

An independently maintained, pure-Go library for astronomical calculations,
derived from the Go implementation developed through contributions to the
original [Astronomy Engine](https://github.com/cosinekitty/astronomy) project.

The implementation originated in collaboration with [Don Cross](https://github.com/cosinekitty)
and was submitted upstream in [PR #412](https://github.com/cosinekitty/astronomy/pull/412).
This repository provides a dedicated Go distribution with independent
development and release management.

## Project status

`v0.1.0` is published and exposes the package at the module root:
`github.com/DannyRavi/astronomy-go`.

This branch prepares **`v0.2.0`**. It moves the library, tests, and test data
into the `astronomy/` subdirectory, changing the package import path to
`github.com/DannyRavi/astronomy-go/astronomy`. This is a **breaking
import-path change** relative to `v0.1.0`; the public API and astronomical
algorithms are unchanged. `v0.2.0` has not been tagged yet.

The repository is based on the final tested state of the Go implementation
(commit `5b609c96` of the source fork) and passes its complete Go test suite.
It is maintained independently by Danny Ra (DannyRavi). Upstream PR #412 was
open at extraction time; no claim is made that it has been accepted or merged.

This is **not** an official Astronomy Engine release.

## Relationship with upstream Astronomy Engine

[Astronomy Engine](https://github.com/cosinekitty/astronomy) is Don Cross's
multi-language astronomy library. It is actively maintained upstream and
supports C, C#, Java, JavaScript, Kotlin, Python, and other environments.

This repository is a **Go-only** distribution:

- It continues the Go implementation that was developed in the upstream
  repository's `golang` branch and submitted as PR #412.
- It is not an official release of the upstream project and is not published
  by it. Please do not represent it as one.
- It does not replace the upstream project. Upstream development continues
  independently under Don Cross.
- Relevant Git history and contributor attribution are preserved.

The standalone repository was extracted from the final tested state of the Go
work in the source fork, commit
[`5b609c96`](https://github.com/DannyRavi/astronomy/commit/5b609c96f73d4754547bd3d41acb19f15bc538cd).
See [docs/migration.md](docs/migration.md) for the full provenance record.

## Original Go contribution and PR #412

The Go port has a long collaborative history:

- The first Go commit in September 2023 was contributed by Danny Ra; Don Cross
  then added the Go module, a test framework, and substantial implementation
  work in the upstream `golang` branch.
- Danny Ra completed the implementation, tests, benchmarks, and examples in
  2026. The work was developed in collaboration with Don Cross and submitted
  upstream as [PR #412](https://github.com/cosinekitty/astronomy/pull/412),
  titled "Golang".
- Don Cross reviewed and contributed changes to the implementation. Not every
  change from the parallel upstream `golang` branch was incorporated into the
  final tested state used for this repository.
- PR #412 was open at the time of extraction. No claim is made that it has
  been accepted or merged.

The Git history in this repository preserves the commits authored by both
Danny Ra and Don Cross, including the original 2023 Go work and the 2026
completion.

## Features

- **Time:** UTC/UT, Terrestrial Time (TT), Delta T (including a configurable
  Delta T model), calendar conversions, sidereal time, current time, and
  formatting.
- **Positions:** heliocentric, geocentric, and barycentric position and
  velocity vectors for all planets, the Sun, the Moon, the Earth/Moon
  barycenter, and the Solar System barycenter.
- **Planetary models:** VSOP87 for the eight planets, a TOP2013-derived
  gravity simulation for Pluto, and the Galilean moons of Jupiter.
- **Coordinate systems:** J2000 equator (EQJ), equator of date (EQD), true
  ecliptic of date (ECT), J2000 ecliptic (ECL), horizontal (HOR), and galactic
  (GAL), with rotation matrices and transformations.
- **Observers:** topocentric equatorial and horizontal coordinates,
  refraction, atmospheric density, observer vectors and states, rotation axes
  of planets, and constellation lookup.
- **Phenomena:** moon phases and quarters, rise/set times, culmination, hour
  angles, equinoxes and solstices, lunar and solar eclipses (global and
  local), transits of Mercury and Venus, lunar and planetary apsides, lunar
  nodes, illumination, maximum elongations, peak magnitudes, relative
  longitudes, and Lagrange points.
- **Gravity:** a public N-body `GravSim` simulator with parallel acceleration.
- **User-defined stars:** eight user-definable fixed stars with parallax.

## Requirements

- **Go 1.27 or newer.**
- No third-party dependencies. `go list -m all` reports only this module.
- No CGO. The library works with `CGO_ENABLED=0` and needs no C compiler.
- No runtime data files or network access. The VSOP87 tables, Pluto state
  table, Jupiter moon ephemerides, constellation boundaries, and Moon series
  are embedded in the Go source.

## Installation

For the upcoming `v0.2.0` layout, after `v0.2.0` is tagged:

```bash
go get github.com/DannyRavi/astronomy-go/astronomy
```

`v0.1.0`, the currently published release, imports the package from the module
root as `github.com/DannyRavi/astronomy-go`. The `v0.2.0` release changes the
import path; update imports when upgrading.

The module root contains the examples and project documentation; the library
itself is the `astronomy` package in the `astronomy/` subdirectory. The package
name is `astronomy`:

```go
import "github.com/DannyRavi/astronomy-go/astronomy"
```

Until `v0.2.0` is tagged, you can point a `replace` directive at a local
checkout:

```go
require github.com/DannyRavi/astronomy-go v0.2.0

replace github.com/DannyRavi/astronomy-go => /path/to/astronomy-go
```

## Quick start

```go
package main

import (
	"fmt"
	"log"

	"github.com/DannyRavi/astronomy-go/astronomy"
)

func main() {
	// The date and time of interest (UTC).
	when := astronomy.TimeFromCalendar(2019, 6, 24, 15, 45, 37.0)

	// Geocentric position of the Moon in the J2000 equatorial frame.
	moon := astronomy.GeoMoon(when)
	fmt.Printf("Moon: x=%.9f y=%.9f z=%.9f AU\n", moon.X, moon.Y, moon.Z)

	// Find the next full moon after this time.
	full, err := astronomy.SearchMoonPhase(180.0, when, 40.0)
	if err != nil {
		log.Fatal(err)
	}
	cal, err := astronomy.CalendarFromDays(full.Ut)
	if err != nil {
		log.Fatal(err)
	}
	fmt.Printf("Next full moon: %04d-%02d-%02d %02d:%02d UTC\n",
		cal.Year, cal.Month, cal.Day, cal.Hour, cal.Minute)
}
```

## Library usage

### Rise and set times

```go
observer := astronomy.Observer{
	Latitude:  40.0,  // degrees north
	Longitude: -105.0, // degrees east
	Height:    1600.0, // meters above sea level
}
start := astronomy.TimeFromCalendar(2026, 1, 1, 0, 0, 0.0)

// +1 searches for a rise; -1 searches for a set.
sunrise, err := astronomy.SearchRiseSet(
	astronomy.Sun, observer, +1, start, 1.0, 0.0,
)
if err != nil {
	log.Fatal(err)
}
fmt.Println("Sunrise:", astronomy.FormatTime(sunrise, astronomy.TimeFormatMinute), "UTC")
```

### Heliocentric positions

```go
when := astronomy.TimeFromCalendar(2026, 1, 1, 0, 0, 0.0)

mars, err := astronomy.HelioVector(astronomy.Mars, when)
if err != nil {
	log.Fatal(err)
}
fmt.Printf("Mars heliocentric position: x=%.9f y=%.9f z=%.9f AU\n",
	mars.X, mars.Y, mars.Z)
```

### Errors and time values

Functions that cannot fail return plain values. Functions that can fail return
a Go `error`; for example, `HelioVector` returns an error for an invalid body.
`AstroTime` stores both UT and TT day values and supports `AddDays`. Use
`TimeFromUtc`, `UtcFromTime`, and `FormatTime` for calendar conversion and
formatting.

## API documentation

- [pkg.go.dev reference](https://pkg.go.dev/github.com/DannyRavi/astronomy-go/astronomy)
  (populated after `v0.2.0` is tagged)
- Local documentation: `go doc github.com/DannyRavi/astronomy-go/astronomy`
- The package and every exported identifier are documented with Go doc
  comments in [astronomy/astronomy.go](astronomy/astronomy.go).

## Testing

The test suite is self-contained. It uses reference constants and two data
files under [astronomy/testdata/](astronomy/testdata/); it does **not** invoke
C, Python, or any other language implementation.

```bash
go test ./...
go test -race ./...
CGO_ENABLED=0 go test ./...
go vet ./...
gofmt -l .
```

The suite covers time conversion, planetary and lunar positions, coordinate
transformations, rise/set searches, eclipses, transits, planetary moons,
observer calculations, gravity simulation, and more.

## Benchmarks

```bash
go test -run '^$' -bench . -benchmem
```

The benchmarks in
[astronomy/astronomy_bench_test.go](astronomy/astronomy_bench_test.go) cover
geocentric Moon positions and states, heliocentric and geocentric planet
vectors, Moon phase and rise/set searches, seasons, and Jupiter moons. Results
are machine-dependent.

## Examples

The [examples/](examples/) directory contains a single command-line program
with subcommands for positions, rise/set, moon phases, seasons, culmination,
lunar eclipses, solar time, gravity, galactic coordinates, and horizon
conversions.

```bash
go run ./examples positions +45.6 -90.7 2018-11-30T17:55:07.234Z
go run ./examples riseset 45 -90 2019-06-14T21:45:25Z
go run ./examples moonphase 2019-06-15T09:15:32.987Z
```

Run all examples with the smoke-test script:

```bash
./examples/demotest
```

See [examples/README.md](examples/README.md) for the full list.

## Repository layout

```text
.
├── astronomy/
│   ├── astronomy.go          # the complete library
│   ├── astronomy_*_test.go   # unit tests and benchmarks
│   └── testdata/             # data required by two unit tests
├── examples/                 # runnable Go examples
├── docs/migration.md         # extraction and history provenance
├── .github/workflows/go.yml  # Go-only CI
├── LICENSE                   # MIT license, preserved from upstream
├── NOTICE                    # attribution
└── go.mod                    # module github.com/DannyRavi/astronomy-go
```

## Accuracy and validation

The implementation is derived from the reference algorithms and was
cross-checked against the C implementation and the Python port during
development. The original Go documentation recorded these representative
agreements:

| Quantity | Absolute agreement |
|----------|--------------------|
| Heliocentric planet positions | < 1e-14 AU |
| Geocentric Moon position | < 1e-18 AU |
| Geocentric planet positions | < 1e-14 AU |
| Jupiter moon positions | < 1e-18 AU |
| Ecliptic Moon coordinates | < 1e-13 degrees |
| Seasons | < 0.001 seconds |

These are historical cross-language checks, not requirements for running the
standalone tests. The standalone suite embeds its reference values and uses
JPL Horizons and upstream test data under
[astronomy/testdata/](astronomy/testdata/).

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md)
before opening a pull request. In particular:

- Keep the library pure Go and dependency-free.
- Preserve the public API unless a change is necessary and discussed first.
- Run the full test suite and formatting checks.
- Preserve copyright notices and attribution.

This repository is not the upstream Astronomy Engine repository. Bugs in the
Go port can be reported here; issues in other language implementations belong
upstream.

## License

This project is distributed under the [MIT License](LICENSE), the same license
as Astronomy Engine.

- Astronomy Engine and the original Go port: Copyright (c) 2019-2023 Don Cross.
- Danny Ra's contributions: Copyright (c) 2023, 2026 Danny Ra.

See [LICENSE](LICENSE) and [NOTICE](NOTICE) for the complete notices.

## Acknowledgements

- **Don Cross** for creating Astronomy Engine, maintaining the upstream
  project, and collaborating on the Go implementation.
- The Astronomy Engine contributors whose work and test data are preserved in
  this repository.
- The authors and maintainers of the VSOP87, TOP2013, JPL Horizons, and USNO
  data sources used to build and validate the library.
- The Go community for the tooling and standard library that make a
  dependency-free port practical.

## Provenance

This repository was extracted from the final tested state of the Go work in
`DannyRavi/astronomy` at commit `5b609c96`, preserving the relevant Git
history from both Danny Ra and Don Cross. The migration method, excluded
files, source commit, and verification results are documented in
[docs/migration.md](docs/migration.md).
