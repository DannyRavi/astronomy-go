# Test data

These files are required by the Go unit tests. They were copied unchanged from
the upstream [Astronomy Engine](https://github.com/cosinekitty/astronomy)
repository during the standalone migration. No C, Python, or other language
runtime is needed to use them.

## `galactic/mars.txt`

JPL Horizons reference data containing equatorial J2000 (EQJ) and galactic
(GAL) coordinates for Mars. It is used by `TestEqjGalJpl` in
`../astronomy_body_test.go`.

- Original upstream path: `generate/galactic/mars.txt`
- Data source: [JPL Horizons](https://ssd.jpl.nasa.gov/horizons/)
- SHA-256: `c3c079963ab289eec9d44a43e2ef41269bfde1b5665558365ed86c40202fc1cd`

## `riseset/atmosphere.csv`

Reference values for the `Atmosphere` function. It is used by `TestAtmosphere`
in `../astronomy_test.go`.

- Original upstream path: `generate/riseset/atmosphere.csv`
- Added upstream in commit `9a0151d9` ("C: Added unit tests for Atmosphere function")
- SHA-256: `0a786a119c765299cf78ce1263c43ee3224eb4389ce72e34a73893c539954e69`

These files remain under the repository's [MIT License](../../LICENSE). The
underlying observations and reference values come from the public sources
identified above.
