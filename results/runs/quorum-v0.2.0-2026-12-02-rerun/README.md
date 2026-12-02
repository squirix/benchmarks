# Quorum cluster · Squirix v0.2.0

Measured on 2026-12-02. This full rerun repeats the [original comparison](../quorum-v0.2.0-2026-11-30/README.md) with the same workload, released packages, container images and CPU sets.
Each system had three fresh three-node clusters with persistent volumes, client TLS and peer mTLS.
The runner used a separate local directory for the new certificates and measurements.

See the [manifest](manifest.json), [per-trial data](measurements.json), [runner source](benchmark-source.zip) and [methodology](../../../methodology/quorum.md).

## Write p99

Median of three p99 measurements in milliseconds.

| System | 200 ops/s | 400 ops/s | 600 ops/s | 1,200 ops/s |
| --- | ---: | ---: | ---: | ---: |
| Squirix 0.2.0 | 10.5368 | 11.1478 | 46.0584 | 10.7266 |
| etcd 3.7.4 | 18.5776 | 26.7169 | 12.2839 | 35.4197 |

## Read p99

Median of three p99 measurements in milliseconds.

| System | 200 ops/s | 400 ops/s | 600 ops/s | 1,200 ops/s |
| --- | ---: | ---: | ---: | ---: |
| Squirix 0.2.0 | 1.1235 | 0.8770 | 0.7261 | 0.7041 |
| etcd 3.7.4 | 1.4898 | 1.4416 | 1.1374 | 0.9746 |

## Write trials at 1,200 ops/s

| System | Repetition | p99 (ms) | Completed in window | Drops |
| --- | ---: | ---: | ---: | ---: |
| etcd | 1 | 47.3339 | 5959/6000 | 0 |
| etcd | 2 | 35.4197 | 5998/6000 | 0 |
| etcd | 3 | 25.3001 | 5999/6000 | 0 |
| Squirix | 1 | 9.2722 | 5995/6000 | 0 |
| Squirix | 2 | 219.8062 | 5992/6000 | 0 |
| Squirix | 3 | 10.7266 | 5993/6000 | 0 |
