# Single-node cache · Squirix v0.2.0

Measured on 2026-11-30. The [per-trial data](measurements.json) contain all 48 measured points across three repetitions.
The [manifest](manifest.json) records the host, package checksum and exact image digests. The [source archive](benchmark-source.zip) contains the runners used for this measurement.

Shared Docker Desktop VM · loopback TLS · 4 server vCPUs · 95% GET / 5% SET · 256-byte JSON values.

See the [benchmark methodology](../../../methodology/single-node.md) for the workload and eligibility criteria.

## GET p99

Median of three p99 measurements in milliseconds.

| System | 2,000 ops/s | 5,000 ops/s | 8,000 ops/s |
| --- | ---: | ---: | ---: |
| Squirix 0.2.0 | 0.3095 | 0.3128 | 0.3014 |
| Garnet 2.2.13 | 0.3112 | 0.3032 | 0.2959 |
| Valkey 9.2.0 | 0.2831 | 0.2422 | 0.2284 |
| Redis 8.10.3 | 0.3033 | 0.2263 | 0.2611 |

## Trials that excluded chart rates

| System | Workload | Offered ops/s | Repetition | Completed in window | Drops | Scheduler p99 (ms) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Squirix | mixed | 20,000 | 1 | 99.999% | 0 | 0.666 |
