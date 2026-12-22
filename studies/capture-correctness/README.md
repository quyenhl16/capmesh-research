# Capture correctness

[All studies](../../README.md#research-studies) · [Packet path](../../architecture.md) · [Observation method](../../methodology.md)

**Question.** If a packet is missing from a trace, what independent observation could show whether the application read it?

## When traces disagree

In a controlled CapMesh 0.3.3 test we delayed one subscriber before each batch read. Two engineers looking at that session would have seen **30,000** and **3,224** datagrams. The application read all 30,000. The server counted 26,776 dropped copies at the subscriber queue.

In a separate test we slowed the receiving application. The trace contained all 10,000 IDs. The application read 5,022 and its socket reported 4,978 drops. Standalone tcpdump reproduced this pattern in separate runs.

![A slow subscriber and a slow receiving application leave different gaps](../../figures/case-comparison.svg)

*E01 · A slow subscriber and a slow receiving application leave different gaps.*

See the [controls and repeat runs](../../case-study.md) and [observations](../../results/observations.csv). For a first check, find run `beb07622` and compare subscriber indices 0 and 1. The same server counter appears on both rows. Count it once.

## When traces agree

Both subscribers can miss the same IDs. To find out whether the application saw those IDs, compare one subscriber with the receiver. To find out what both missed, compare their union with the sender’s record.

These two 85k packets/s dumpcap runs each sent 2,550,000 numbered datagrams. They come from **E03 (Build A) and E06 (Build B)** with different capture configurations. They illustrate two diagnoses and cannot isolate the effect of a configuration change.

| Run | Both saw | Receiver only | Subscriber only | Neither saw |
| --- | ---: | ---: | ---: | ---: |
| E03 · [9097428f](../../results/benchmark-triplets.md#two-traces-agree-and-both-miss-packets) | 2,544,024 | 5,976 | 0 | 0 |
| E06 · [106e9141](../../results/four-rates.csv) | 2,548,658 | 0 | 0 | 1,342 |

- **The receiver exposed a capture gap.** In `9097428f`, the shortfall was already visible at the [first agent counter](../../results/benchmark-triplets.md#two-traces-agree-and-both-miss-packets). The [E04 buffer study](../capture-buffer/README.md) tests one possible explanation.
- **The sender exposed a delivery gap.** In `106e9141`, the receiver and both traces matched exactly. All three lacked the same 1,342 IDs. Check the [missing intervals](../../results/four-rates-ranges.csv) for all three observers. The interface drop count matched, but cannot identify individual datagrams or establish the cause.

The [E06 delivery table](../../results/benchmark-summary.md#how-can-a-matching-trace-fail-the-test) shows how often these gaps occurred with capture enabled and disabled.

## During an incident

First confirm the worker and interface. Align the observation window, then compare IDs and inspect counters on the relevant path. With no reliable sent set, leave the size of the **neither** group unknown. The [incident checklist](../../case-study.md#what-to-do-during-an-incident) covers the next steps.
