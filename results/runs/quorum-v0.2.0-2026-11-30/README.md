# Quorum cluster · Squirix v0.2.0

Measured on 2026-11-30. The [per-trial data](measurements.json) contain all 48 measured points across three repetitions.
The [manifest](manifest.json) records the host, package checksum and exact image digests. The [source archive](benchmark-source.zip) contains the runners used for this measurement.

Shared Docker Desktop VM · 3 nodes, 4 vCPUs each · persistent volumes · client TLS, peer mTLS · 256-byte JSON values.

See the [benchmark methodology](../../../methodology/quorum.md) for the workload and eligibility criteria.
The Squirix server was started with `--tls` to preserve client TLS on 0.2.0.

## Write p99

Median of three p99 measurements in milliseconds.

| System | 200 ops/s | 400 ops/s | 600 ops/s |
| --- | ---: | ---: | ---: |
| Squirix 0.2.0 | 9.4348 | 10.6061 | 12.8244 |
| etcd 3.7.4 | 3.1658 | 33.0158 | 3.0181 |

## Read p99

Median of three p99 measurements in milliseconds.

| System | 200 ops/s | 400 ops/s | 600 ops/s | 1,200 ops/s |
| --- | ---: | ---: | ---: | ---: |
| Squirix 0.2.0 | 1.0303 | 0.7097 | 0.6429 | 0.5216 |
| etcd 3.7.4 | 0.9998 | 0.7984 | 0.8071 | 0.6611 |

## Trials that excluded chart rates

| System | Workload | Offered ops/s | Repetition | Completed in window | Drops | Scheduler p99 (ms) |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Squirix | write | 1,200 | 3 | 96.117% | 44 | 0.010 |
