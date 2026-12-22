<a id="what-did-capture-cost-at-four-packet-rates"></a>

# E06 · What did capture cost at four packet rates?

[Overview](../README.md) · [Method](../methodology.md#e06-four-rate-comparison) · [72 trials](four-rates.csv) · [Missing ID ranges](four-rates-ranges.csv) · [Earlier equal-buffer study](benchmark-equal-buffer.md)

On 21 December 2026, we tested [Build B](README.md#agent-builds) at one Calico capture point on one Kubernetes cluster. AF_PACKET used less agent CPU than dumpcap in **24 of 24 matched comparisons**. The median paired reduction was **66.3% for the agent** and **31.5% for agent and server combined**. Both pipelines used TPACKET_V3 with verified 64 MiB rings. Their block layouts, timeouts, process boundaries and parsing paths differed. The measurements include child CPU and cannot isolate individual costs.

![Agent container CPU during transmission at four rates](../figures/performance.svg)

*E06 · Agent container CPU during transmission at four rates.*

## CPU during transmission

Each block tested capture off (OFF), AF_PACKET and dumpcap in sequence. The six blocks at each rate covered all six orders. OFF supplies the delivery baseline. CPU comparisons use only the two active modes. Cores are medians of six run averages. Reductions are medians of within-block percentages, with the observed minimum and maximum for the agent.

| Target pps | AF_PACKET cores | dumpcap cores | Agent reduction | Range | Agent + server reduction |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 70,000 | 0.27770 | 0.77940 | 62.97% | 61.58–69.16% | 29.76% |
| 80,000 | 0.30035 | 0.91915 | 66.89% | 63.88–68.83% | 31.50% |
| 85,000 | 0.32325 | 0.96105 | 66.37% | 64.62–67.32% | 31.45% |
| 90,000 | 0.33845 | 1.03375 | 67.16% | 64.61–67.83% | 32.03% |

All 72 trials met the send-rate criterion. We retained failures in the main estimate. Restricting the analysis to the 13 blocks in which all three modes passed gave a median agent reduction of **66.87%**. This subset overlaps the primary comparison.

## How can a matching trace fail the test?

The sender transmitted **175.5 million datagrams**, 58.5 million per mode. In all 48 capture runs, both subscribers recorded exactly the application’s ID set. In nine runs, all three records lacked the same IDs. Comparing them with the sender’s set exposed the **neither** cell. OFF had no subscribers.

Each cell below gives **runs passing out of six** followed by the **total IDs missing at the receiver** across those runs, including failures.

| Target pps | OFF | AF_PACKET | dumpcap | Blocks with all three passing |
| ---: | ---: | ---: | ---: | ---: |
| 70,000 | 6/6 · 0 | 6/6 · 0 | 5/6 · 1,045 | 5/6 |
| 80,000 | 5/6 · 379 | 5/6 · 5,657 | 5/6 · 263 | 3/6 |
| 85,000 | 5/6 · 861 | 5/6 · 629 | 4/6 · 1,987 | 3/6 |
| 90,000 | 3/6 · 5,505 | 5/6 · 886 | 4/6 · 3,451 | 2/6 |
| **Total** | **19/24 · 6,745** | **21/24 · 7,172** | **18/24 · 6,746** | **13/24** |

**14 of 72 trials failed** the end-to-end test. Five failures occurred with capture disabled. A single AF_PACKET run at 80k accounted for 5,657 missing IDs. At 90k the receiver missed the most IDs with capture disabled. These results do not establish a delivery advantage for either backend or a lossless operating rate.

The receiver’s missing count matched the interface `rx_dropped` delta in each run. Interface counters include unrelated traffic and carry no packet IDs. Receiver socket, AF_PACKET socket and libpcap drop deltas were zero where measured. All 24 dumpcap runs produced a final statistics report. See the [method](../methodology.md#e06-four-rate-comparison) for counter scope and the [earlier study](benchmark-equal-buffer.md) for the previous 12 pairs without OFF.

## Two traces agree and both miss packets

[E03](benchmark-triplets.md#two-traces-agree-and-both-miss-packets) documents the original shared gap and [E04](../studies/capture-buffer/README.md#results-by-rate) tests the buffer hypothesis separately.

## Earlier experiments

The [three-mode study](benchmark-triplets.md) includes capture-off controls and 89 attempts. The [0.3.3 study](benchmark-0.3.3.md) uses a different CPU window and receiver buffer. The [December 20 equal-buffer study](benchmark-equal-buffer.md) used the same software versions without OFF. None of these runs enter the four-rate estimate.
