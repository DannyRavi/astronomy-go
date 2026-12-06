# Contributing

Thank you for your interest in Astronomy Engine for Go.

This repository is an independent Go-only distribution derived from the
upstream [Astronomy Engine](https://github.com/cosinekitty/astronomy) project.
Please keep that relationship in mind when proposing changes.

## Prerequisites

- Go 1.27 or newer.
- No C compiler, Python, Node.js, or other language runtime is required.

The library package lives in [`astronomy/`](astronomy/). Its tests are in the
same directory because they exercise unexported implementation details; keep
new tests for the package there.

## Development workflow

1. Fork the repository and create a focused branch.
2. Make the smallest change that solves the problem.
3. Add or update tests for behavior changes.
4. Run the full checks:

   ```bash
   gofmt -w .
   go vet ./...
   go test -count=1 ./...
   go test -race -count=1 ./...
   CGO_ENABLED=0 go test -count=1 ./...
   ```

5. Optionally run the benchmarks and examples:

   ```bash
   go test -run '^$' -bench . -benchmem
   ./examples/demotest
   ```

6. Open a pull request describing the change and the tests you ran.

## Code guidelines

- **Stay pure Go.** Do not add CGO, subprocesses, or dependencies on other
  language implementations. The library must continue to work with
  `CGO_ENABLED=0` and with no third-party modules.
- **Preserve the public API.** This is a pre-1.0 library, but avoid breaking
  changes without a clear reason and prior discussion.
- **Do not change astronomical algorithms casually.** If a numerical result
  changes, explain why and include the reference used to validate it.
- **Document exported identifiers.** New public API must have Go doc comments.
- **Keep tests self-contained.** Tests must not require C, Python, network
  access, or data outside the repository. Add any required data under
  `astronomy/testdata/` with a note about its provenance.
- **Format and vet.** All Go files must be `gofmt`-clean and pass `go vet`.

## Attribution and licensing

- Do not remove or alter existing copyright notices or the names of previous
  contributors.
- New files may carry their author's copyright notice in addition to the
  repository notices.
- By contributing, you agree that your contribution is licensed under the
  repository's MIT License.

## Relationship with upstream

This repository is not the upstream Astronomy Engine repository. Changes to
the C, C#, Java, JavaScript, Kotlin, or Python implementations belong upstream.
Changes to the Go library can be proposed here.

If you believe a change should also be offered upstream, please say so in the
pull request so the relationship can be discussed openly.

## Reporting issues

Use the GitHub issue tracker for reproducible bugs and feature requests.
Please include the Go version, operating system, a minimal code sample, and
the observed and expected results.

For security issues, follow [SECURITY.md](SECURITY.md) instead of opening a
public issue.
