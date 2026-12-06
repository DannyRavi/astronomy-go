# Security Policy

## Supported versions

| Version | Supported |
|---------|-----------|
| `v0.1.x` | Yes |
| Older or untagged snapshots | No |

Because this project is pre-1.0, security fixes are provided on the latest
release line only.

## Reporting a vulnerability

Please **do not** open a public issue for a security vulnerability.

Use GitHub's private vulnerability reporting for this repository:

<https://github.com/DannyRavi/astronomy-go/security/advisories/new>

Include:

- A description of the issue and its impact.
- The Go version and operating system.
- A minimal reproduction, if possible.
- Any suggested fix or mitigation.

You will receive an acknowledgement as soon as the report is reviewed. Please
allow reasonable time for a fix and coordinated disclosure before discussing
the issue publicly.

## Scope

The library performs astronomical calculations locally. It does not open
network connections, read runtime data files, or execute external programs.
The files under `astronomy/testdata/` are used only by the test suite.

Reports about the upstream multi-language Astronomy Engine project, or about
other language implementations, should be directed to the upstream project.
