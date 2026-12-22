<a id="earlier-equal-buffer-comparison-without-off"></a>

# E05 · Equal-buffer comparison without OFF

[E06 four-rate results](benchmark-summary.md) · [E04 and E05 method](../methodology.md#e04-and-e05-paired-experiments) · [24 CPU trials](equal-buffer.csv) · [24 buffer trials](buffer-study.csv) · [Missing IDs](followup-ranges.csv)

With [Build B](README.md#agent-builds), AF_PACKET used less agent CPU than dumpcap in **12 of 12 pairs** on one Kubernetes cluster. With 64 MiB receive rings verified on both sides, the median paired reduction was **64.4% for the agent** and **31.4% for agent and server combined**. We compared the full CapMesh pipelines, including the dumpcap child and pipe. Both used TPACKET_V3. The process boundary, pipe, parsing path, ring layout and timeouts differed. The experiment cannot separate their individual costs.

![Agent container CPU with verified 64 MiB rings](../figures/performance-equal-buffer.svg)

*E05 · Agent container CPU with verified 64 MiB rings.*

## CPU during transmission

Each row covers six pairs of 30-second UDP trials. Cores are medians of run averages. We computed the percentage reduction within each pair before taking the median. The ranges are observed minima and maxima.

| Target pps | AF_PACKET cores | dumpcap cores | Agent reduction | Range | Agent + server reduction |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 85,000 | 0.3371 | 0.9994 | 65.86% | 62.04–69.70% | 32.63% |
| 90,000 | 0.3646 | 1.0484 | 64.37% | 63.45–65.91% | 31.36% |

### Why compare CPU within each pair?

With the same 64 MiB dumpcap ring, median agent CPU at 85k was 0.862 cores in the E04 buffer study and 0.999 in the E05 equal-buffer study. At 90k it was 0.956 and 1.048 cores, respectively. That is about 10–16% higher in the later measurements. The agent build, stderr handling and measurement time changed. We cannot tell which factors account for the difference. The [E03 comparison](benchmark-triplets.md) also favored AF_PACKET in all 18 pairs. We report the two studies separately.

## How can a matching trace fail the test?

Across **63 million sent datagrams**, both subscribers recorded exactly the set of IDs the application read in each run. That comparison cannot reveal a datagram absent from all three records. We used the sender's ID set to find those gaps.

| Target pps | Backend | End-to-end PASS | Sent | Missing at receiver | Receiver only per subscriber | Subscriber only per subscriber |
| ---: | --- | ---: | ---: | ---: | ---: | ---: |
| 85,000 | AF_PACKET | 4/6 | 15,300,000 | 927 | 0 | 0 |
| 85,000 | dumpcap | 3/6 | 15,300,000 | 2,903 | 0 | 0 |
| 90,000 | AF_PACKET | 2/6 | 16,200,000 | 16,882 | 0 | 0 |
| 90,000 | dumpcap | 3/6 | 16,200,000 | 1,490 | 0 | 0 |

**12 of 24 runs failed the end-to-end test.** All met the send-rate criterion and all remain in the CPU results. The AF_PACKET socket and libpcap drop deltas were zero. At 90k the interface reported 16,885 drops during AF_PACKET runs and 1,490 during dumpcap runs. Interface counters include unrelated traffic. Receiver loss varied across experiments. In the [earlier three-mode study](benchmark-triplets.md#delivery-and-capture), the receiver missed 6,209 IDs across six 90k runs with capture disabled. That separate baseline provides context only. Without a capture-off control in this experiment we cannot attribute the delivery difference to capture. These trials establish neither lossless capacity nor a latency advantage.
