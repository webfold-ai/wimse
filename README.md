# wimse (spiffe-id)

![wimse](assets/social-card.png)

A small Rust library, the `spiffe-id` crate, that parses and checks SPIFFE ID URIs and the WIMSE workload-name format.

## Status

Early (version 0.1.0). The library and its tests are in this repository. Whether it is published on crates.io was not checked; the manifest does not block publishing. The usage example below was not run for this README (not verified).

## What it does

A SPIFFE ID is a URI that names a software workload, for example `spiffe://example.org/ns/prod/sa/billing`. This crate parses such a string into a `SpiffeId` value and rejects strings that break the SPIFFE ID rules. You can read the trust domain and the path, and turn the value back into the same URI string.

If the path has the WIMSE form `ns/<namespace>/sa/<service-account>`, `as_wimse_workload()` returns the namespace and service account. For any other path it returns `None`, which is not an error.

The crate has no runtime dependencies and works without the standard library (`core` and `alloc` only). It does no input or output and no cryptography. The optional `serde` feature reads and writes the ID as a string.

## Quick start

```toml
[dependencies]
spiffe-id = { git = "https://github.com/webfold-ai/wimse" }
```

```rust
use spiffe_id::SpiffeId;

let id = SpiffeId::parse("spiffe://example.org/ns/prod/sa/billing")?;
assert_eq!(id.trust_domain(), "example.org");
assert_eq!(id.path(), "ns/prod/sa/billing");

let wl = id.as_wimse_workload().unwrap();
assert_eq!(wl.namespace, "prod");
assert_eq!(wl.service_account, "billing");
assert_eq!(id.as_uri(), "spiffe://example.org/ns/prod/sa/billing");
# Ok::<(), spiffe_id::ParseError>(())
```

Run the tests with `cargo test`. Not verified.

## Scope and non-goals

- In scope: parsing and checking ID strings.
- Not in scope: X.509-SVID and JWT-SVID documents, trust bundles, the SPIFFE Workload API, federation policy. The [`spiffe`](https://crates.io/crates/spiffe) crate covers more of the SPIFFE stack.
- A valid SPIFFE ID is not authentication or authorisation. The trust domain is only the text in the input, not a checked issuer. Read the [threat model](docs/THREAT-MODEL.md) before use.

More: [FEATURES.md](FEATURES.md), [docs/INTEGRATION.md](docs/INTEGRATION.md), [docs/IMPLEMENTATION.md](docs/IMPLEMENTATION.md), [ROADMAP.md](ROADMAP.md), [CONTRIBUTING.md](CONTRIBUTING.md), [GOVERNANCE.md](GOVERNANCE.md), [CHANGELOG.md](CHANGELOG.md).

## Licence

MIT. The licence is declared in `Cargo.toml` and GitHub detects it.

## Attribution

The ID format is defined by the [SPIFFE ID standard](https://github.com/spiffe/spiffe/blob/main/standards/SPIFFE-ID.md). The workload format follows the [IETF WIMSE working group](https://datatracker.ietf.org/wg/wimse/about/). No code is copied from either. There is no ATTRIBUTION.md.

## Security contact

See [SECURITY.md](SECURITY.md). Report vulnerabilities privately; do not open a public issue.
