# jizek

A tiny Python checker: exp stats for JSON Web Tokens, readable in one sitting.

Exp stats checks for JSON Web Tokens (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about exp stats
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/jizek/releases) and [wiki](https://github.com/tahuq/jizek/wiki)

## Quick start

```sh
python -m jizek sample.jwt
```

From code:

```python
from main import run

code = run(["--apply", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

The payload is only encoded, not encrypted, unless it is a JWE. That alone justifies a check. Add the fact that HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Setup

```sh
pip install git+https://github.com/tahuq/jizek
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Clock skew between issuer and verifier needs a small leeway.
- Base64url drops padding, so standard base64 decoders may fail.
- Alg none must be rejected, or anyone can forge a token.
- Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N tokens |
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |

## Not supported

No automatic repair of broken tokens; they are listed instead.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original JSON Web Tokens?**
Never. Fixes, if requested, go to a new file.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

The payload is only encoded, not encrypted, unless it is a JWE. HS256 and RS256 confusion lets a public key be used as an HMAC secret. Clock skew between issuer and verifier needs a small leeway. Base64url drops padding, so standard base64 decoders may fail. Alg none must be rejected, or anyone can forge a token. Exp, nbf and iat are seconds since the epoch, not milliseconds.

## Example run

```
[OK] jizek token=1 the payload is only encoded, not encrypted, unless it is a J
[WARN] jizek token=2 HS256 and RS256 confusion lets a public key be used as an HM
[OK] jizek token=3 clock skew between issuer and verifier needs a small leeway
[OK] jizek token=4 base64url drops padding, so standard base64 decoders may fai
[OK] jizek token=5 alg none must be rejected, or anyone can forge a token
[OK] jizek token=6 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] jizek token=7 the payload is only encoded, not encrypted, unless it is a J
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Unclear input is flagged rather than interpreted. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
