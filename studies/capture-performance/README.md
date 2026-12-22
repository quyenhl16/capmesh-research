# Capture performance

[All studies](../../README.md#research-studies) · [Measurement method](../../methodology.md#e06-four-rate-comparison) · [E06 results by rate](../../results/benchmark-summary.md)

**Question.** What does it cost to deliver the same capture to two subscribers through a native AF_PACKET reader or a dumpcap child process?

## Compare whole pipelines

On 21 December 2026, [Build B](../../results/README.md#agent-builds) ran on one Kubernetes cluster with one Calico capture point. Each block tested capture disabled (OFF), AF_PACKET and dumpcap sequentially. Six blocks at each of 70k, 80k, 85k and 90k packets/s covered every mode order.

Both readers used TPACKET_V3 and verified 64 MiB rings. The native reader avoids a child process and pipe, but requires maintaining ring handling and packet parsing. The dumpcap backend reuses an existing tool and its exit reports. Block layout, timeouts and parsing paths differed. The experiment cannot assign a CPU cost to any one of these differences.

![Agent container CPU during transmission for two pipelines at four packet rates](../../figures/performance.svg)

*E06 · Agent container CPU during transmission for two pipelines at four packet rates.*

The [E06 report](../../results/benchmark-summary.md) gives paired reductions for the agent alone and for both containers together. Container measurements include the dumpcap child. They exclude host work outside the measured cgroups.

## Check one pair

In block 1 of [four-rates.csv](../../results/four-rates.csv), the agent used 0.2913 cores with AF_PACKET and 0.7582 with dumpcap. The reduction is `100 × (1 − 0.2913 / 0.7582)`, about **61.58%**. Repeat within each block before taking the median. For combined cost, add server cores to agent cores within each run first.

## Check delivery separately

OFF supplies a delivery control. It has no capture CPU measurement. All 72 trials met the send-rate criterion. The analysis retains 14 end-to-end failures, including five with capture disabled. A CPU reduction cannot establish a lossless operating rate.

See the [paired estimates and failure counts](../../results/benchmark-summary.md), [capture gaps](../capture-correctness/README.md#when-traces-agree) and [earlier experiments](../../results/README.md#experiment-catalog). The earlier studies use different controls or measurement windows.
