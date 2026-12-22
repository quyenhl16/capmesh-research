<a id="historical-study--capmesh-033"></a>

# E02 · Historical CPU study with CapMesh 0.3.3

[E06 four-rate comparison](benchmark-summary.md) · These 15-second runs used a different measurement window.

[Overview](../README.md) · [Measurement method](../methodology.md) · [24 runs in CSV](performance-0.3.3.csv)

The comparison measures CPU seconds consumed by the **agent container** over a before/after measurement window around 15 seconds of offered load, including startup, any warmup, drain and shutdown. Server CPU is recorded separately. The workload used 512-byte UDP datagrams, two subscribers and no subscriber disk recording.

We compared two CapMesh pipelines. The dumpcap backend starts a child process and reads its output through a pipe. The native backend reads an AF_PACKET/TPACKET_V3 ring directly. The agent sets no explicit dumpcap buffer size. We did not establish identical buffer settings across pipelines.

![Agent CPU and median measured capture rates](../figures/performance-0.3.3.svg)

*E02 · Agent CPU and median measured capture rates.*

| Offered packets/s | Capture off | dumpcap | AF_PACKET / TPACKET_V3 | Median CPU reduction vs dumpcap |
| ---: | ---: | ---: | ---: | ---: |
| 50,000 | 0.13 (0.11–0.17) | 9.61 (9.44–9.74) | 4.27 (4.11–4.36) | 55.6% |
| 70,000 | 0.13 (0.12–0.16) | 13.50 (13.26–13.61) | 5.45 (5.33–5.49) | 59.6% |
| 100,000 | 0.13 (0.11–0.14) | Untested | 7.01 (6.78–7.14) | — |

CPU cells show median seconds (minimum–maximum) over three trials. The observed ranges for the two active pipelines did not overlap at either comparison rate. These ranges are descriptive. At 100,000 packets/s we tested AF_PACKET and capture off only. Across the 15 active trials, neither subscriber missed an ID observed by the receiver. This measure cannot detect a packet missed by both the receiver and the subscriber.

## Delivery under load

The benchmark flagged 23 of 24 trials as **FAIL** because the application missed at least one packet. This includes all nine capture-off baselines. In the 15 active trials, each subscriber saw the full sent count. The receiver requested a 4 MiB socket buffer. The socket reported 416 KiB. The benchmark did not record `net.core.rmem_max`. All 24 receiver gaps, including one zero, matched the per-socket and namespace error deltas. Of the 15 active trials, 14 had IDs seen only by subscribers. The nine baselines had no subscribers.

The measured receiver losses also occurred with capture off, so these trials alone cannot isolate the effect of enabling capture on application delivery.

| Offered pps | Sent per run | Receiver miss range, off | Range, dumpcap | Range, AF_PACKET |
| ---: | ---: | ---: | ---: | ---: |
| 50,000 | 750,000 | 74–220 | 779–1,545 | 0–1,244 |
| 70,000 | 1,050,000 | 3,367–8,336 | 3,099–4,047 | 602–7,001 |
| 100,000 | 1,500,000 | 722–11,322 | Untested | 4,286–8,369 |

At 100,000 pps, the three AF_PACKET trials missed 4,286, 7,515 and 8,369 IDs at the receiver. The median measured capture rate was 99,991 packets/s. Capture kept pace with the sender in this test. This rate is not a capacity limit. We count each stream once.

## Check the calculation

Group [performance-0.3.3.csv](performance-0.3.3.csv) by `rate_pps` and `mode`. Take the median of `agent_container_cpu_s` for each group. At 70,000 packets/s the unrounded medians give:

```text
100 × (1 − 5.4479 / 13.4982) = 59.64%
```

The CSV includes offered and measured rates, counts read and missed by the receiver, and the original benchmark verdict. The `worst_receiver_only` field counts the largest number of IDs present at the receiver but absent from a single subscriber. Median p99 values describe the middle of three trial percentiles.

The comparison uses the active container totals directly. The off trials provide context for idle and host overhead. The two subscriber seen columns count unique IDs from the recorded bitmaps. Both buffer columns use bytes. The socket drop delta is per inode and the UDP receive-buffer error delta covers the network namespace. Blank CSV cells indicate an inapplicable measurement. Run IDs are text.

## Why process CPU alone misses part of the cost

![CPU time for the Go process, child process and agent container](../figures/cpu-accounting.svg)

*E02 · CPU time for the Go process, child process and agent container.*

The agent runs dumpcap as a child process. We divide median child CPU by median container CPU at each rate. Its CPU accounts for about 17% of agent-container CPU at both comparison rates. Adding the child CPU reported by wait4 to Go process CPU came within 1.64% of the cgroup total in the dumpcap trials.

Most of the observed CPU difference was in the Go agent process. Its median CPU time dropped from 7.82 to 4.15 seconds at 50k and from 11.17 to 5.33 seconds at 70k. We did not profile individual stages of either pipeline.

The agent-container figure excludes host-wide network processing. For each active run we subtracted the off value of `node_softirq_plus_ksoftirqd_s` at the same offered rate and block. The 15 differences ranged from −1.28 to +3.02 CPU seconds. Background activity limits interpretation of this host metric. We do not use it to rank the pipelines.

AF_PACKET uses a 64 MiB kernel ring. We report it separately from process memory. Stream delivery also included a 300 ms reorder window, so the latency columns measure delivery to subscribers.

## Test conditions

- One four-node bare-metal Kubernetes cluster running Calico, RHEL 8.10 and cgroup v1. The 5 December 2026 node inventory recorded kubelet v1.31.14. The [E06 API server version](../methodology.md#e06-four-rate-comparison) was measured separately on 21 December. One worker captured traffic.
- At 50k and 70k, each of three blocks included off, AF_PACKET and dumpcap. The middle block reversed the order. At 100k, each block paired off and AF_PACKET.
- These short UDP trials measure this deployment. They do not establish sustained capacity, multi-worker scaling or a CPU advantage at 100k.
