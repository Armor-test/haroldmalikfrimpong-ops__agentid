# adapters/a2a-go — `AgentIDKeyResolver` for a2a-go's `a2acrypto`

A `KeyResolver` for the [a2a-go](https://github.com/a2aproject/a2a-go) SDK that resolves the `kid`
of an AgentCard JWS to a key at a **verifier-configured** JWKS URL (for AgentID,
`https://getagentid.dev/.well-known/jwks.json`), and never consults a signer-supplied `jku`.
It fetches keys; it does not grade the issuer.

## Provenance

- Authored for a2a-go PR [#368](https://github.com/a2aproject/a2a-go/pull/368) (`673cdaa`), last present at
  [`928e0cd`](https://github.com/a2aproject/a2a-go/blob/928e0cdac2175cabeb44b8ac9067ace8962a4807/a2acrypto/resolver_agentid.go)
  with its tests ([`resolver_agentid_test.go`](https://github.com/a2aproject/a2a-go/blob/928e0cdac2175cabeb44b8ac9067ace8962a4807/a2acrypto/resolver_agentid_test.go)).
- Removed in `eddcf62` at the maintainers' request ("not governed by the a2aproject") before #368 merged on
  2026-09-23; the generic `KeyResolver` seam it plugs into **did** land.
- Files here are byte-identical to `928e0cd`, Apache-2.0 with the original header. Hosted in the issuer's
  repository per the placement agreed on agent-governance-vocabulary #183 (resolver code lives with the
  issuer; a neutral index entry names who maintains it).

## Pins

| What | Pin |
|---|---|
| a2a-go module | `github.com/a2aproject/a2a-go/v2` @ `928e0cdac2175cabeb44b8ac9067ace8962a4807` (the tree these files compiled and tested in) |
| Issuer JWKS | `https://getagentid.dev/.well-known/jwks.json`, kid `agentid-2026-03` (Ed25519) |
| Negative control | an AgentCard signed with a swapped key must fail to verify |

## Status

Copied from the a2a-go tree where its 463-line test file ran in that repository's CI. It has **not** been
re-compiled in this repository yet (no Go module here). Next step, tracked: a `go.mod` pinned to the commit
above plus a CI job that resolves the live `kid`, verifies one signed AgentCard fixture and rejects one with
a swapped key — the "cheap from a fresh clone" check described on #183.
