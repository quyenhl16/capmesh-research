<a id="two-traces-two-different-diagnoses"></a>

# E01 · Two traces, two different diagnoses

[Overview](README.md) · [Architecture](architecture.md) · [2×2 method](methodology.md) · [Observation counts](results/observations.csv) · [Performance](results/benchmark-summary.md)

Start with a question. If two packet counts differ, which observation can you check independently? We used a receiver that records the sequence number of every datagram it reads, even when capture is disabled.

![B1 and C show gaps in the subscriber and application respectively](figures/case-comparison.svg)

*E01 · B1 and C show gaps in the subscriber and application respectively.*

The following four live runs used CapMesh 0.3.3 with subscriber recording disabled. Each control used the same packet count as its paired fault run.

| Scenario | Run ID | Sent | Application | Subscriber A | Subscriber B |
| --- | --- | ---: | ---: | ---: | ---: |
| B1 control | `831b7305` | 30,000 | 30,000 | 30,000 | 30,000 |
| B1 slow subscriber | `beb07622` | 30,000 | 30,000 | 30,000 | 3,224 |
| C control | `5808869e` | 10,000 | 10,000 | 10,000 | — |
| C slow receiver | `171d107c` | 10,000 | 5,022 | 10,000 | — |

## Case B1 · The application received everything

During measurement, subscriber B waited 1,000 ms before each gRPC batch read. The drain phase released the delay. After the stream drained, the receiver and subscriber A had every ID. Subscriber B missed **26,776 of 30,000** (89.25%). The server's full-queue counter increased by exactly 26,776 packets.

Looking at B alone could send an engineer looking for a network fault. The complete application log, complete peer trace and matching queue counter point to the slow subscriber's delivery path.

## Case C · The trace was complete

We paced the application at one UDP read per 2 ms tick, about 500 reads/s against 1,000 packets/s offered. Both live runs requested a 32 KiB UDP receive buffer. The socket reported 64 KiB. The subscriber saw every ID. The application missed **4,978 of 10,000** (49.78%). The receiving socket's drop count and the network namespace's receive-buffer error count each increased by 4,978.

The control recorded zero socket drops. In this experiment, the per-socket measurement narrows the diagnosis beyond what the namespace counter alone can tell us.

## Checking the result another way

The following seven runs were separate from the live comparisons above. Counts can change between runs even with the same fault settings.

| Check | Run ID | Observation |
| --- | --- | --- |
| PCAPNG calibration | `837893dc` | All 10,000 IDs present |
| PCAPNG receiver fault | `21f0c6a2` | 4,976 IDs present only in the trace |
| PCAPNG slow subscriber | `92f389d1` | Fast file contained 30,000 IDs, slow file 3,248 |
| Host tcpdump normal run | `2aef4d6d` | 10,000 of 10,000 |
| Host tcpdump receiver fault | `b4799e95` | 4,976 socket drops |
| Host tcpdump receiver fault | `d02173c8` | 4,975 socket drops |
| Pod tcpdump via kubectl debug | `308acfeb` | 5,000 of 5,000 in a normal run |

With CapMesh capture disabled, both host tcpdump fault runs showed the same pattern. In each run, the number of IDs visible only in the trace matched the receiving socket's drop delta. The Pod check covered normal traffic only.

For each of the four PCAPNG and four PCAP files, Go and TShark 3.6.11 recovered the same sequence ID set before and after redaction. That check cannot detect packets already missing before recording, or establish order, duplicate counts or payload equality.

## Experiment settings

All 11 runs used 512-byte UDP payloads at 1,000 packets/s. Times below describe the sending period. A zero tick or delay means no artificial pacing.

| Source | Run ID | Seconds | Buffer KiB requested / reported | Tick per UDP read (ms) | Delay per slow gRPC batch (ms) |
| --- | --- | ---: | ---: | ---: | ---: |
| live | `5808869e` | 10 | 32 / 64 | 0 | 0 |
| live | `171d107c` | 10 | 32 / 64 | 2 | 0 |
| live | `831b7305` | 30 | 4096 / 416 | 0 | 0 |
| live | `beb07622` | 30 | 4096 / 416 | 0 | 1000 |
| recording | `837893dc` | 10 | 4096 / 416 | 0 | 0 |
| recording | `21f0c6a2` | 10 | 32 / 64 | 2 | 0 |
| recording | `92f389d1` | 30 | 4096 / 416 | 0 | 1000 |
| host | `2aef4d6d` | 10 | 4096 / 416 | 0 | 0 |
| host | `b4799e95` | 10 | 32 / 64 | 2 | 0 |
| host | `d02173c8` | 10 | 32 / 64 | 2 | 0 |
| pod | `308acfeb` | 5 | 4096 / 416 | 0 | 0 |

Only the live Case C pair holds the socket buffer fixed while changing the read interval. Both the host tcpdump normal run and the recording calibration used larger buffers than their respective receiver fault runs. Compare the missing count with the socket counter within each run. Those repeats do not isolate the effect of changing the read interval.

The standalone tcpdump repeat `b4799e95` and saved PCAPNG repeat `92f389d1` have different counts from the opening live runs.

## When both traces agree

[Compare the E03 and E06 examples](studies/capture-correctness/README.md#when-traces-agree) to see when the receiver exposes a gap and when the sender is needed.

## What to do during an incident

1. Identify the receiving socket and the exact interface on which the trace was taken.
2. Compare IDs over one interval. If two subscribers disagree, inspect each stream separately.
3. Check whether a counter changed in the expected direction and whether other traffic could have contributed.
4. If you cannot match the observations, record what is missing. A trace alone cannot tell you what the application read.

A second offline check with TShark 4.2.3 on the eight redacted files matched the archived sequence sets. All comparisons are per file. Two different runs can produce the same sequence set when both captures are complete.
