# wang-pool

[English](README.md) | 简体中文 | [自动生成双语 API](docs/API.html)

有界且带代际校验的 ID 租约池，用于复用连接、请求和游戏资源槽；另保留原始 FIFO 字符串、int64、ID 计数池。

## 推荐租约池

`NewLeaseIdPool(poolKey, capacity)` 接受容量 1–1,048,576、非空且最多 128 UTF-8 字节的生命周期键。**调用方必须保证跨所有已暴露池生命周期唯一，包括不同池及旧池替换，不能重复使用同一键。** 库不依赖全局计数及随机数。每个租约携带命名空间、ID、代际和结果，访问或释放前校验完整身份。代际单调递增，达到 Int64 上限后拒绝而不是回绕。池无效、满载或代际耗尽时 `AcquireLease` 拒绝且不修改计数；`ReleaseLease` 对非法、重复、过期、不同池键租约返回 false。`IsActive` 验证当前代际。空闲 ID 用 LIFO 栈，活动 ID 用 Map，摊销/期望常数时间，按需分配并受容量限制。延迟回调必须使用完整租约，不能只用 ID。

单所有者原语：全部操作及对应的资源槽必须由应用 actor、外部锁或单线程控制。未内置多线程同步，不是不可伪造的安全认证令牌；不得直接写内部字段或复用池生命周期键。

## 原始池不具备 ABA 保护

`Pool`、`IntPool` 仅保留 FIFO 值和数量约定，归还值不代表对象身份。原始 `IdPool.AcquireId()` 耗尽返回零；`ReleaseId(id)` 对非法及已空闲 ID 返回 false，避免重复空闲。**纯整数 ID 无法区分已再次分配后的旧释放请求。** 延迟回调和并发连接所有权请改用 `LeaseIdPool`，必须传完整 `IdLease` 而非整数 ID。

## 验证与文档

```sh
wang test tests/Pool.test.wang --strict -j 1
wang test tests/Pool.test.wang --strict --native -j 1
wang run tests/smoke.wang
wang run tools/GenerateApi.wang
```

Wang 1.0.9 macOS arm64 实测 VM 8/8、Native 8/8；涵盖重复、过期、跨池键租约，容量/代际耗尽，重复复用以及原 FIFO 行为。20 个公开 API 从源码声明与双语注释自动生成确定性 HTML。未测多核吞吐量或系统连接生命周期基准。
