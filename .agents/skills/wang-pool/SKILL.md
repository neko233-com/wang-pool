---
name: wang-pool
description: "Use bounded generation-checked ID leases for reusable game and connection slots."
---

<!-- wang-library-agent-skill:v1 -->
# wang-pool

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-pool`, manifest version `0.1.0`, entry `src/lib.wang`.
- Source revision: `7ad1f46fd27ef7fd152f519816d525a331050f46` (reviewed source, not a release tag).
- Catalog source evidence: `v0.1.0` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `pool = { git = "https://github.com/neko233-com/wang-pool", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import pool;`. Do not silently update an existing lock.

## Choose the API

`NewLeaseIdPool`, `AcquireLease`, `IsActive`, `ReleaseLease`

- Supply a unique pool lifetime key and bounded capacity. Releasing a stale lease must fail after ID reuse.

## Boundaries

- Single-owner local resource accounting; no thread-safe distributed lease or global uniqueness.

## Local validation

- Start with `wang check .`; run only the affected existing test group(s): `tests/Pool.test.wang`.
- Example from repo root: `wang test tests/Pool.test.wang --strict -j 1` and `wang test tests/Pool.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
