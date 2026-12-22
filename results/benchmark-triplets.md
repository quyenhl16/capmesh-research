<a id="earlier-comparison-with-capture-off"></a>

# E03 · Three modes with capture off as a control

[E06 four-rate results](benchmark-summary.md) · [Method](../methodology.md#e03-three-mode-comparison) · [89 attempts](performance.csv)

[Build A](README.md#agent-builds) used a 64 MiB AF_PACKET ring and the dumpcap default. The original trials did not measure the dumpcap ring or collect its final libpcap statistics. A later run measured a 2 MiB default. Treat these as comparisons of the configured pipelines.

Across 18 matched comparisons, the AF_PACKET/TPACKET_V3 pipeline used less agent CPU than the dumpcap pipeline in every pair. The median reduction was **63.19% for the agent container** and **28.51% for agent and server containers together**. These are measurements of the complete pipelines on one Kubernetes cluster.

![Median agent CPU cores for six pairs at each of three offered loads](../figures/performance-triplets.svg)

*E03 · Median agent CPU cores for six pairs at each of three offered loads.*

## Cost during transmission

Each rate includes six blocks across two campaigns. Each block ran capture off, AF_PACKET and dumpcap in rotating order. The active modes used two subscribers with separate queues. We kept all zero-loss threshold failures in the matched comparisons.

| Target pps | AF_PACKET cores | dumpcap cores | Agent saving | Agent + server saving | All three passed |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 70,000 | 0.28525 | 0.76030 | 62.85% | 27.93% | 5/6 |
| 85,000 | 0.32480 | 0.91145 | 63.70% | 29.15% | 3/6 |
| 90,000 | 0.34170 | 0.91370 | 61.11% | 27.76% | 1/6 |

Cores are medians of trial averages. Compute `100 × (1 − AF_PACKET / dumpcap)` within each block, then take the median of those percentages. For the combined figure, add server cores to agent cores before dividing. Dividing the two columns of medians gives a different statistic. OFF provides a delivery control. Its idle container CPU is outside the comparison.

## Delivery and capture

Each row aggregates six attempts. **Receiver missing** counts sent IDs absent from the application. **Capture gap** counts IDs the application read but one subscriber missed. Both subscribers missed identical sets in these trials, so each gap is counted once. P99 is the median of trial P99s and includes the 300 ms reorder window.

| pps | Mode | PASS | Receiver zero-loss | Receiver missing | Capture gap per subscriber | P99 ms |
| ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 70k | OFF | 6/6 | 6/6 | 0 | — | — |
| 70k | AF_PACKET | 6/6 | 6/6 | 0 | 0 | 312.58 |
| 70k | dumpcap | 5/6 | 5/6 | 239 | 0 | 311.42 |
| 85k | OFF | 6/6 | 6/6 | 0 | — | — |
| 85k | AF_PACKET | 4/6 | 4/6 | 123 | 0 | 313.33 |
| 85k | dumpcap | 3/6 | 4/6 | 3,002 | 5,976 | 311.87 |
| 90k | OFF | 4/6 | 4/6 | 6,209 | — | — |
| 90k | AF_PACKET | 4/6 | 4/6 | 2,706 | 0 | 314.87 |
| 90k | dumpcap | 2/6 | 2/6 | 8,891 | 1,841 | 318.34 |

The receiver's missing count matched the interface `rx_dropped` delta in each attempt. The host counters cover other traffic too. The data do not establish the cause of those drops or the effect of enabling capture on application delivery.

### Two traces agree and both miss packets

In campaign `191017`, block 3, run `9097428f`, the application read all **2,550,000** IDs. Both dumpcap subscribers missed IDs **581188 through 587163** inclusive. The agent recorded 2,544,024 packets captured and sent. The server received and emitted the same count. The shortfall was already visible at the first agent counter. The monitored agent and server drop counters stayed at zero. No final libpcap report was available, so the precise cause remains open. The [E04 buffer study](../studies/capture-buffer/README.md) tests a possible explanation.

| Run | Both | Receiver only | Subscriber only | Neither |
| --- | ---: | ---: | ---: | ---: |
| 85k dumpcap · `9097428f` | 2,544,024 | 5,976 | 0 | 0 |
| 90k dumpcap · `3ebd6421` | 2,693,911 | 1,841 | 0 | 4,248 |

The 90k run shows why subtracting a subscriber count from the sent count can mislead. Of 6,089 missing IDs, 4,248 were absent at the receiver too. Only 1,841 were observed by the receiver alone. See [missing ranges](missing-ranges.csv) and [counter deltas](pipeline.csv).



## Why 50k is absent

Both campaigns ended **INCOMPLETE**. All 35 attempts targeting 50k met the loss threshold, but only one OFF attempt achieved the required rate within ±1%. Actual rates ranged from 44,457 to 49,621 pps. No block qualified at 50k. All 54 attempts at 70k, 85k and 90k qualified. The experiment does not establish maximum sustainable throughput.

Follow the [calculation steps](../methodology.md#how-to-audit-the-comparison) to reconstruct the counts and CPU reductions from the published tables.
