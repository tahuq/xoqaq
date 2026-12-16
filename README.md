# xoqaq

Lint-style jti replay checks for JSON Web Tokens, implemented in Python with zero dependencies.

Jti replay checks for JSON Web Tokens (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about jti replay
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/xoqaq/releases) and [wiki](https://github.com/tahuq/xoqaq/wiki)

## The problem

Exp, nbf and iat are seconds since the epoch, not milliseconds. That alone justifies a check. Add the fact that clock skew between issuer and verifier needs a small leeway.

## Quick start

```sh
python -m xoqaq sample.jwt
```

From code:

```python
from main import run

code = run(["--stop", "sample.jwt"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Checks

- The payload is only encoded, not encrypted, unless it is a JWE.
- Base64url drops padding, so standard base64 decoders may fail.
- Alg none must be rejected, or anyone can forge a token.

## Setup

```sh
pip install git+https://github.com/tahuq/xoqaq
```

Zero dependencies; requires Python 3.10 or newer.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--no-output` | only the exit status matters |

## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Open an issue with the smallest token that shows the problem.

## Reference

Exp, nbf and iat are seconds since the epoch, not milliseconds. Clock skew between issuer and verifier needs a small leeway. The payload is only encoded, not encrypted, unless it is a JWE. Base64url drops padding, so standard base64 decoders may fail. Alg none must be rejected, or anyone can forge a token. HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Example run

```
[OK] xoqaq token=1 exp, nbf and iat are seconds since the epoch, not millisecon
[OK] xoqaq token=2 clock skew between issuer and verifier needs a small leeway
[WARN] xoqaq token=3 the payload is only encoded, not encrypted, unless it is a J
[OK] xoqaq token=4 base64url drops padding, so standard base64 decoders may fai
[WARN] xoqaq token=5 alg none must be rejected, or anyone can forge a token
[OK] xoqaq token=6 HS256 and RS256 confusion lets a public key be used as an HM
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Results on stdout, errors on stderr.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

xoqaq only handles jti replay for JSON Web Tokens. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
