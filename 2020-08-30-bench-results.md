Benchmarked on: **Intel(R) Xeon(R) CPU E5-1650 v3 @ 3.50GHz, 32G RAM**

Config:
```
1ae5a57 Thu, 26 Aug 2021 11:18:44 +0200 LesnyRumcajs Use released versions for Akka / Akka HTTP
- GRPC_BENCHMARK_DURATION=120s
- GRPC_BENCHMARK_WARMUP=30s
- GRPC_SERVER_CPUS=2
- GRPC_SERVER_RAM=512m
- GRPC_CLIENT_CONNECTIONS=50
- GRPC_CLIENT_CONCURRENCY=1000
- GRPC_CLIENT_QPS=0
- GRPC_CLIENT_CPUS=9
- GRPC_REQUEST_PAYLOAD=100B
```

1 CPU Server
```
-----------------------------------------------------------------------------------------------------------------------------------------
| name                        |   req/s |   avg. latency |        90 % in |        95 % in |        99 % in | avg. cpu |   avg. memory |
-----------------------------------------------------------------------------------------------------------------------------------------
| rust_tonic_st               |   50173 |       19.86 ms |       23.77 ms |       25.18 ms |       27.54 ms |  100.94% |     15.97 MiB |
| rust_thruster_st            |   43902 |       22.71 ms |       27.69 ms |       29.02 ms |       31.90 ms |  102.48% |     11.72 MiB |
| rust_tonic_mt               |   41817 |       23.84 ms |       10.06 ms |       12.15 ms |      594.18 ms |  101.55% |     15.26 MiB |
| scala_akka                  |   41636 |       23.87 ms |       56.16 ms |       66.41 ms |       90.88 ms |  101.97% |    239.43 MiB |
| rust_grpcio                 |   36535 |       27.31 ms |       30.37 ms |       31.05 ms |       33.57 ms |   102.6% |     24.35 MiB |
| rust_thruster_mt            |   36506 |       27.32 ms |       11.68 ms |       13.70 ms |      696.06 ms |  101.78% |     12.71 MiB |
| java_quarkus                |   36324 |       27.45 ms |       48.86 ms |       53.13 ms |       77.79 ms |  100.65% |    104.45 MiB |
| dotnet_grpc                 |   35070 |       28.39 ms |       40.22 ms |       67.19 ms |       80.80 ms |  100.78% |     92.62 MiB |
| java_hotspot_grpc_pgc       |   34474 |       28.92 ms |       53.24 ms |       58.33 ms |       82.85 ms |  100.78% |    196.98 MiB |
| java_hotspot_grpc_g1gc      |   30514 |       32.68 ms |       58.48 ms |       65.18 ms |       91.50 ms |  101.21% |    174.54 MiB |
| cpp_grpc_mt                 |   30186 |       33.06 ms |       36.72 ms |       38.09 ms |       40.42 ms |  101.91% |       8.3 MiB |
| java_hotspot_grpc_zgc       |   30015 |       33.23 ms |       60.40 ms |       69.22 ms |       85.09 ms |  101.35% |    117.71 MiB |
| cpp_grpc_st                 |   29962 |       33.30 ms |       37.61 ms |       38.69 ms |       41.44 ms |  102.37% |      8.37 MiB |
| java_hotspot_grpc_she       |   28284 |       35.27 ms |       65.76 ms |       82.02 ms |       96.56 ms |  100.96% |    404.66 MiB |
| java_openj9_grpc_gencon     |   28116 |       35.47 ms |       63.07 ms |       68.81 ms |      119.22 ms |   95.47% |    121.48 MiB |
| java_hotspot_grpc_sgc       |   25025 |       39.86 ms |       68.15 ms |       74.96 ms |       87.99 ms |  101.93% |     83.42 MiB |
| crystal_grpc                |   22026 |       45.28 ms |       52.73 ms |       55.53 ms |       58.97 ms |  113.45% |     33.41 MiB |
| kotlin_grpc                 |   17461 |       57.14 ms |      101.14 ms |      107.14 ms |      177.55 ms |   100.9% |    218.98 MiB |
| go_grpc                     |   14259 |       69.94 ms |      110.94 ms |      182.79 ms |      205.82 ms |  101.25% |     36.54 MiB |
| java_micronaut              |   13372 |       74.64 ms |      101.19 ms |      109.45 ms |      190.25 ms |  102.47% |    471.31 MiB |
| java_micronaut_workstealing |   13256 |       75.29 ms |       98.92 ms |      108.55 ms |      189.83 ms |  101.77% |    449.36 MiB |
| node_grpc_st                |   12059 |       82.75 ms |       93.19 ms |       97.66 ms |      104.41 ms |    99.9% |     51.06 MiB |
| swift_grpc                  |   11276 |       88.50 ms |       90.27 ms |       90.94 ms |       92.41 ms |  101.37% |       6.1 MiB |
| haskell_mu                  |   11187 |       89.23 ms |      106.46 ms |      111.98 ms |      126.49 ms |  101.86% |    125.64 MiB |
| scala_zio                   |    6126 |      162.88 ms |      215.91 ms |      291.87 ms |      398.72 ms |  100.16% |    273.31 MiB |
| node_grpcjs_st              |    5348 |      186.55 ms |      203.22 ms |      208.40 ms |      216.77 ms |  100.35% |     43.45 MiB |
| csharp_grpc                 |    5337 |      186.94 ms |      209.74 ms |      215.23 ms |      266.33 ms |  102.21% |    105.09 MiB |
| elixir_grpc                 |    5141 |      194.09 ms |      219.17 ms |      224.50 ms |      239.16 ms |  101.67% |     74.79 MiB |
| scala_fs2                   |    2961 |      336.63 ms |      388.28 ms |      496.40 ms |      583.95 ms |   102.2% |    221.82 MiB |
| python_grpc                 |    2191 |      454.50 ms |      484.32 ms |      488.37 ms |      494.40 ms |  101.97% |     33.66 MiB |
| ruby_grpc                   |    1957 |      508.63 ms |      563.00 ms |      579.65 ms |      638.52 ms |  102.11% |     32.93 MiB |
| java_aot                    |    1796 |      554.03 ms |      912.01 ms |         1.09 s |         1.39 s |  100.51% |    184.96 MiB |
| php_grpc                    |    1585 |      627.29 ms |      693.03 ms |      694.95 ms |      698.36 ms |  101.48% |     66.54 MiB |
-----------------------------------------------------------------------------------------------------------------------------------------
```

2 CPU Server
```

```

3 CPU Server
```

```