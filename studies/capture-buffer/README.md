<a id="capture-buffers"></a>

# E04 · Capture buffers

[All studies](../../README.md#research-studies) · [Experiment design](../../methodology.md#e04-and-e05-paired-experiments) · [Run table](../../results/buffer-study.csv)

**Question.** When two subscribers miss packets the application received, does the gap recur with a larger capture ring?

## Separate the two buffers

The **capture ring** holds packet copies for the capture process. The **application socket** buffers datagrams for the receiver. Increasing one does not increase the other.

A [prior run](../capture-correctness/README.md#when-traces-agree) showed a shared gap of 5,976 IDs without a final libpcap report. A missing report leaves the drop count unknown. We tested the buffer hypothesis in a separate experiment on 20 December 2026 using [Build A](../../results/README.md#agent-builds) and dumpcap 4.4.18.

## What changed?

Across 12 pairs at 85k and 90k packets/s, the receiver socket stayed at 16 MiB. We compared the default dumpcap ring with `-B 64`, verified the actual ring capacity on the worker and recorded the final drop report for each run.

## Results by rate

The gap and receiver columns sum missing IDs over six trials per row. Count a shared gap once.

| Target pps | Capture ring | Runs with gaps | Gap per subscriber | libpcap drops | Receiver missing | End-to-end PASS |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 85,000 | 2 MiB | 2/6 | 7,486 | 7,486 | 2,539 | 3/6 |
| 85,000 | 64 MiB | 0/6 | 0 | 0 | 1,076 | 5/6 |
| 90,000 | 2 MiB | 2/6 | 10,602 | 10,602 | 8,873 | 3/6 |
| 90,000 | 64 MiB | 0/6 | 0 | 0 | 16,143 | 2/6 |

![Four runs with gaps at 2 MiB and none at 64 MiB](../../figures/buffer-study.svg)

*E04 · Four runs with gaps at 2 MiB and none at 64 MiB.*

Four of twelve runs at 2 MiB had shared gaps. In each one, the number of IDs seen only at the receiver matched the libpcap drop count. Across those four runs the gaps totaled **18,088 IDs**, counting each shared gap once. None of twelve runs at 64 MiB showed a receiver-only gap.

## Verify one observation

Find `77f35e3c` in [buffer-study.csv](../../results/buffer-study.csv). Both `receiver_only_0` and `receiver_only_1` are 1,560. The `pcap_drops` count is also 1,560. Check [the intervals](../../results/followup-ranges.csv) to establish that the subscriber gaps contain the same IDs. Equal counts alone cannot show that.

This pattern supports buffer pressure as a possible explanation for the earlier gap. It cannot establish the cause of that original event. Delivery failures still occurred at 64 MiB. See the [counter scope](../../architecture.md#check-the-shared-capture-buffer).
