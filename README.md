# wang-pool

English | [简体中文](README-CN.md) | [Generated bilingual API](docs/API.html)

Bounded, generation-checked ID leases for reusable connection, request and game resource slots. Also includes older raw FIFO string/int64 and ID accounting pools.

## Checked lease pool (recommended)

```wang
import "src/lib.wang" as pool;
fn main() {
    var ids = pool.NewLeaseIdPool("gateway-connection-epoch-1", 256);
    Assert(ids.Ok);
    var lease = ids.AcquireLease();
    Assert(lease.Ok);
    Assert(ids.IsActive(lease));
    Assert(ids.ReleaseLease(lease));
    var recycled = ids.AcquireLease();
    AssertEq(recycled.Id, lease.Id);
    Assert(!ids.ReleaseLease(lease));
    Assert(ids.IsActive(recycled));
}
```

`NewLeaseIdPool(poolKey, capacity)` requires capacity 1–1,048,576 and nonempty `poolKey` ≤128 UTF-8 bytes. **The caller must supply a key unique among all exposed pool lifetimes, including different pools and replacements.** No global counter or implicit random source. A lease carries that namespace, ID, generation and outcome. The owner checks all three identity fields before permitting resource access or release. A new lease generation is monotonic until Int64 exhaustion (refused, never wrapped). `AcquireLease` fails on invalid/full/exhausted pool without changing counts. `ReleaseLease` returns false for invalid, duplicate, stale or different pool-key leases; `IsActive` also checks the current generation. Release recycles IDs using an amortized constant-time LIFO free stack and expected constant-time active map, with lazy allocation bounded by capacity. Use fields `Id` and `Generation` together for delayed work; never use only ID.

This is a single-owner primitive: use an application actor, external mutex or one ownership thread for all operations and associated resource slots. It does not implement thread-safe synchronization, opaque unforgeable tokens, or security authorization. Do not mutate internal pool fields or share the same pool key between independently constructed pools. Directly constructed lease values are not a trust boundary.

## Raw pools (no ABA protection)

`Pool`/`IntPool` keep FIFO value and count semantics; release accepts a caller-provided returned value, not identity. Raw `IdPool.AcquireId()` returns zero on exhaustion; `ReleaseId(id)` returns false for invalid or already-free IDs and no longer duplicates an idle ID. **An integer ID alone cannot distinguish a stale release after reissue.** Do not use these raw APIs for delayed callbacks/concurrent connection ownership. Use `LeaseIdPool` for those situations. This is not a transparent migration: pass an `IdLease` rather than a raw integer.

## Verification / docs

```sh
wang test tests/Pool.test.wang --strict -j 1
wang test tests/Pool.test.wang --strict --native -j 1
wang run tests/smoke.wang
wang run tools/GenerateApi.wang
```

Wang 1.0.9 macOS arm64: VM 8/8 and Native 8/8, including duplicate/stale/foreign leases, capacity exhaustion, generation overflow, repeated slot reuse and original FIFO behavior. Twenty public API signatures automatically generate deterministic bilingual HTML. No multicore performance or OS resource lifecycle benchmark claim.
