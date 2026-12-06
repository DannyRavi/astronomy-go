# Migration and provenance

This document records how the standalone Go repository was created, what was
preserved, what was removed, and how the result was verified.

## Summary

- **Source repository:** <https://github.com/DannyRavi/astronomy>
  (a fork of <https://github.com/cosinekitty/astronomy>).
- **Source branch:** `release/go-library`.
- **Source branch tip:** `a943cf39b83fca3379dcb508639af8610fee1ceb`
  ("Merge branch 'golang' into golang", 2026-09-03).
- **Final tested commit:** `5b609c96f73d4754547bd3d41acb19f15bc538cd`
  ("chore(go): use neutral temp directory in demo scripts", 2026-08-30).
- **Migration base:** the ancestry of `5b609c96`, extracted with
  `git filter-repo` into a separate repository.
- **History preserved:** 44 Go-related commits: 17 authored by Don Cross and
  27 authored by Danny Ra (committed under the names `Danny`, `danny`, and
  `Danny Ra`, all with the same email).
- **Module path:** `github.com/DannyRavi/astronomy-go`.
- **Published `v0.1.0`:** annotated tag on `origin` at
  `e1c1eb52f456a30a5dfc1caf1e8def6a269ce650` (package at the module root).
- **Prepared `v0.2.0`:** the current branch; package at
  `github.com/DannyRavi/astronomy-go/astronomy` (breaking import-path change).
- **Package directory:** `astronomy/` for `v0.2.0`.
- **Go directive:** `go 1.27`.
- **License:** the original MIT license is preserved verbatim.

## Why the tested commit is not the branch tip

The branch tip `a943cf39` is a merge of the tested Go work (`5b609c96`) with
the older upstream `golang` branch (`c1726717`, which is also the base branch
of PR #412). That merge combines two versions of `astronomy.go` and duplicates
54 function declarations. The package does not build at the tip:

```text
astronomy.go:90:2: other declaration of neptuneOrbitalPeriod
astronomy.go:1292:6: updatePosition redeclared in this block
...
FAIL github.com/cosinekitty/astronomy/source/golang [build failed]
```

The merge also enlarges `astronomy_test.go` with tests from the older branch,
but those cannot compile while the duplicate declarations remain.

Commit `5b609c96` is the last commit before that merge, the last content change
authored by Danny Ra, and the last state in which the complete Go test suite
passes. The migration therefore uses `5b609c96`, not the branch tip or the PR
head. The source repository and PR #412 were not modified.

At the time of extraction, PR #412 was open, its head was `a943cf39`, and its
base was the upstream `golang` branch at `c1726717`. The broken merge is an
upstream issue that should be resolved separately, for example by resetting the
PR branch to `5b609c96` or by redoing the merge without duplicating
declarations.

## Pre-migration verification

The tested commit was verified in a detached worktree before extraction:

| Check | Result |
|-------|--------|
| `gofmt -l .` | no output |
| `go vet ./...` | pass |
| `go test -count=1 ./...` | pass (`ok`, 0.021s) |
| `go test -race -count=1 ./...` | pass (`ok`, 1.163s) |
| `CGO_ENABLED=0 go test -count=1 ./...` | pass |
| `go build ./...` | pass |
| `go test -run '^$' -bench . -benchtime=1x` | all benchmarks completed |

These results were produced with Go 1.27.1 on linux/amd64.

## Extraction method

The source working tree was clean. A new, empty repository was created outside
the source repository, and only the ancestry of the tested commit was fetched:

```bash
git init -b main astronomy-go
cd astronomy-go

# Fetch the source branch without tags, then check out the tested commit.
git fetch --no-tags /path/to/astronomy release/go-library
git reset --hard 5b609c96

# Keep only the Go library and Go examples, flattening the library to the root.
python3 git-filter-repo --force \
  --path source/golang/ \
  --path demo/golang/ \
  --path-rename 'source/golang/:' \
  --path-rename 'demo/golang/:examples/'

git remote add origin https://github.com/DannyRavi/astronomy-go.git
```

`git filter-repo` version 2.47.0 was used. Because the new repository was
initialized manually and contained only `main` at `5b609c96`, `--force` was
safe: it prevented an accidental rewrite of an existing project and did not
affect the source repository.

### Path mapping

The initial extraction flattened the library to the repository root. A
follow-up layout commit then moved the package, its tests, and its test data
into `astronomy/`, so that no `_test.go` files sit in the repository root.
The table shows both stages.

| Source path | Initial extraction | Current path |
|-------------|--------------------|--------------|
| `source/golang/astronomy.go` | `astronomy.go` | `astronomy/astronomy.go` |
| `source/golang/astronomy_*_test.go` | `astronomy_*_test.go` | `astronomy/astronomy_*_test.go` |
| `source/golang/README.md` | `README.md` (rewritten) | `README.md` (rewritten) |
| `source/golang/go.mod` | `go.mod` (updated) | `go.mod` (updated) |
| `source/golang/go_logo.svg` | removed (unused) | removed (unused) |
| `demo/golang/` | `examples/` | `examples/` |
| `generate/galactic/mars.txt` | `testdata/galactic/mars.txt` (copied) | `astronomy/testdata/galactic/mars.txt` |
| `generate/riseset/atmosphere.csv` | `testdata/riseset/atmosphere.csv` (copied) | `astronomy/testdata/riseset/atmosphere.csv` |
| root `LICENSE` | `LICENSE` (copied) | `LICENSE` (copied) |

The two test fixtures and the license were not part of the Go subdirectory in
the source history, so they were added in the migration commit rather than
being included in the path filter. Their contents are byte-for-byte identical
to the source files.

### Layout adjustment

The package and its tests were moved into `astronomy/` in a separate commit
after the initial extraction. This satisfies the requirement to keep
`*_test.go` files out of the repository root without rewriting the tests.

Go requires test files that access unexported identifiers to be compiled in
the same directory as the package. The 19 test files are in `package astronomy`
and routinely use unexported helpers such as `calcVsopPosVel`, `nutation`,
`terra`, `vsop`, and `etilt`. Moving the tests away from the package would have
required converting them to black-box tests against the public API, which would
have dropped internal coverage. Instead, the implementation, the tests, and
`testdata/` moved together. **No test file content changed.**

The module path is unchanged. Only the package import path changes:

```go
import "github.com/DannyRavi/astronomy-go/astronomy"
```

This is a breaking import-path change relative to the published `v0.1.0`,
which imported the package from the module root. The layout change is
therefore prepared for **`v0.2.0`**, not as a patch release. The `v0.1.0` tag
is left untouched.

### History preservation

The extraction preserved 44 commits in a linear history; the standalone
packaging adds two migration commits on top of them, followed by a layout
commit that moves the package and tests into `astronomy/`. Author and committer
names, email addresses, dates, and commit messages were preserved. Commit SHAs
necessarily changed because paths were rewritten; the mapping from original to
rewritten SHAs is recorded in [commit-map.tsv](commit-map.tsv).

The 44 commits are exactly the ancestry of `5b609c96` that touched the Go
library or Go examples. The source branch's full history contains additional
commits on the parallel upstream `golang` branch (`c1726717` and its
ancestors) that are not part of the tested state. Those commits were not
included because they were not merged correctly into the tested branch. They
remain available in the source repository and in PR #412.

No commits were squashed. The migration adds only the standalone packaging
changes on top of the preserved history.

## What was removed

The source repository is multi-language. This repository keeps only what the
Go library, its tests, its examples, and the standalone project need.

Removed or not carried over:

- `source/c`, `source/csharp`, `source/js`, `source/kotlin`, `source/python`
  and the corresponding `demo/` directories.
- The C code generator and all files under `generate/` apart from the two
  test fixtures copied to `astronomy/testdata/`.
- `generate/gorun`, `generate/unit_test_golang`, and other language-specific
  build and test scripts.
- `demo/golang/benchmark` and `demo/golang/compare_output`, which invoked a C
  compiler and C demo binaries.
- `demo/golang/go.mod` (module `demo` with a local `replace` to the old import
  path); the examples are now part of the main module.
- The upstream multi-language GitHub Actions workflows (`.github/workflows/`).
- The unused `go_logo.svg`.
- Other language package metadata, CI configuration, and documentation.

Retained:

- The complete Go implementation in `astronomy/astronomy.go`.
- The complete Go test suite and benchmarks in `astronomy/astronomy_*_test.go`.
- The Go examples, converted to import
  `github.com/DannyRavi/astronomy-go/astronomy`.
- The required test fixtures under `astronomy/testdata/`.
- The original MIT `LICENSE` and contributor attribution.
- Relevant Git history.
- Go documentation, rewritten for the standalone repository.

## Test fixtures

Two data files are required by tests. Both were copied unchanged:

| File | Source | SHA-256 |
|------|--------|---------|
| `astronomy/testdata/galactic/mars.txt` | `generate/galactic/mars.txt` | `c3c079963ab289eec9d44a43e2ef41269bfde1b5665558365ed86c40202fc1cd` |
| `astronomy/testdata/riseset/atmosphere.csv` | `generate/riseset/atmosphere.csv` | `0a786a119c765299cf78ce1263c43ee3224eb4389ce72e34a73893c539954e69` |

`mars.txt` is JPL Horizons reference data for the EQJ/GAL rotation test.
`atmosphere.csv` was added upstream in commit `9a0151d9` for the atmosphere
unit tests. See
[astronomy/testdata/README.md](../astronomy/testdata/README.md).

The test suite no longer depends on any other programming language. Comments
in a few tests still say "Reference from the C implementation"; these are
provenance notes for the expected values, not runtime dependencies.

## Module changes

- Module path changed from
  `github.com/cosinekitty/astronomy/source/golang` to
  `github.com/DannyRavi/astronomy-go`.
- The package is a single `astronomy` package in the `astronomy/`
  subdirectory for `v0.2.0`. The module root contains project documentation
  and the `examples` package.
- The package import path is
  `github.com/DannyRavi/astronomy-go/astronomy` for `v0.2.0`. The published
  `v0.1.0` release imported the package from the module root as
  `github.com/DannyRavi/astronomy-go`.
- Imports in the examples were updated to the package path.
- The `go` directive remains `1.27`, the version selected in the source work.
  It was not upgraded or downgraded during migration.
- There are no third-party dependencies. `go list -m all` prints only the
  module itself, and no `go.sum` is needed.

## Post-migration verification

The standalone repository was checked with Go 1.27.1 on linux/amd64 on the
current `v0.2.0`-preparation branch:

| Check | Result |
|-------|--------|
| `gofmt -l .` | no output |
| `go vet ./...` | pass |
| `go build ./...` | pass |
| `go test -count=1 ./...` | pass |
| `go test -race -count=1 ./...` | pass |
| `CGO_ENABLED=0 go test -count=1 ./...` | pass |
| `go list ./...` | `.../astronomy`, `.../examples` |
| `go list -m all` | only `github.com/DannyRavi/astronomy-go` |
| `./examples/demotest` | all demos run successfully |
| `go test -run '^$' -bench . -benchmem` | benchmarks run successfully |

An external module was also created in a temporary directory with a `replace`
directive pointing at this repository; it imported
`github.com/DannyRavi/astronomy-go/astronomy`, built, and ran a calculation
successfully. The public `v0.1.0` release used the module-root import path;
public `go get` for the `/astronomy` path will work after `v0.2.0` is tagged.

## License and attribution

- `LICENSE` is the original MIT license, copied byte-for-byte from the source
  repository. The copyright line for Don Cross is unchanged.
- `NOTICE` records the upstream project, the Go contribution, Don Cross's
  copyright, and Danny Ra's contributions. It adds Danny Ra's contribution
  notice without removing or replacing the upstream notice.
- The Git history preserves the individual commits of both authors. No author
  identities were rewritten.

## Upstream status at extraction

- PR #412 is open. It was not modified, closed, or commented on during the
  migration. A comment dated 2026-12-06 already announces the intent to
  maintain an independent Go library; no additional comment was posted.
- The PR head is the broken merge described above. It should not be used as
  the reference for the completed implementation until the branch is fixed.
- The destination GitHub repository did not resolve publicly at extraction
  time. It has since been created and pushed, and `v0.1.0` is published at
  `e1c1eb5` with the module-root package layout. The migration did not create,
  move, or delete that tag.
- The current `main` branch is ahead of `origin/main` and prepares `v0.2.0`;
  nothing from the layout change has been pushed.

## Release status

- **`v0.1.0` is published** as an annotated tag on `origin` at
  `e1c1eb52f456a30a5dfc1caf1e8def6a269ce650`. It exposes the package at the
  module root: `github.com/DannyRavi/astronomy-go`.
- The current `main` is ahead of `origin/main` and prepares **`v0.2.0`**. It
  moves the package, tests, and test data into `astronomy/`, changing the
  import path to `github.com/DannyRavi/astronomy-go/astronomy`. This is a
  breaking import-path change, so it is not a patch release.
- No `v0.2.0` tag, GitHub release, or package publication has been created.
- The migration did not create, move, or delete the `v0.1.0` tag.

The proposed `v0.2.0` release procedure is:

1. Review the repository contents and this document.
2. Confirm the published `v0.1.0` tag remains untouched. Do not retag or
   reuse it.
3. Push `main` with the layout change:

   ```bash
   git push origin main
   ```

4. Confirm the GitHub Actions workflow succeeds.
5. Create and push the `v0.2.0` tag:

   ```bash
   git tag -a v0.2.0 -m "Astronomy Engine for Go v0.2.0"
   git push origin v0.2.0
   ```

6. Verify that the module resolves through the Go module proxy:

   ```bash
   GOPROXY=https://proxy.golang.org go list -m \
     github.com/DannyRavi/astronomy-go@v0.2.0
   ```

7. Create the GitHub release from the `v0.2.0` tag using the
   `CHANGELOG.md` entry.
8. Confirm the package appears at
   <https://pkg.go.dev/github.com/DannyRavi/astronomy-go/astronomy>.

Do not reuse upstream Astronomy Engine tags or the published `v0.1.0` tag.
`v0.1.0` remains the module-root package; `v0.2.0` starts the `astronomy/`
package layout.
