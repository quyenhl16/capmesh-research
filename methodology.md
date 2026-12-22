# Matching packet observations

[Overview](README.md) · [Worked examples](case-study.md) · [Experiment catalog](results/README.md) · [CSV dictionary](results/data-dictionary.md)

## Build a 2×2 table per subscriber

For one run, collect the unique IDs the sender actually sent, the application read and one subscriber observed. Restrict observations to the same run and wait for the stream to drain. Repeat separately for each subscriber.

For a [multi-interface session](architecture.md#one-session-across-multiple-interfaces), select the worker, interface and traffic flow before matching IDs. A packet seen at two capture points gives two observations of the same packet. Build a separate table for each source and subscriber, using only IDs expected on that path. Combining sources first can hide a gap on one interface. Signaling messages and user packets may use different identifiers, so correlate them separately. Our UDP experiments used one capture point.

![A two-by-two table with the receiver on the rows and subscriber on the columns](figures/matrix.svg)

For example, suppose the sender recorded IDs 1, 2, 3 and 4. The application read 1 and 2. A subscriber saw 1 and 3. Only ID 1 appears in both sets. ID 2 is receiver-only, ID 3 is subscriber-only, and ID 4 is missing from both. These four IDs are an illustration.

For a known sent set, the four cells must add up to the sent count. Check for foreign IDs and record duplicates separately before counting unique IDs. Without a known sent set, leave **Neither** unknown.

| Run and observer | Both | ReceiverOnly | SubscriberOnly | Neither |
| --- | ---: | ---: | ---: | ---: |
| B1 fast | 30,000 | 0 | 0 | 0 |
| B1 slow | 3,224 | 26,776 | 0 | 0 |
| C | 5,022 | 0 | 4,978 | 0 |

The [two 85k examples](studies/capture-correctness/README.md#when-traces-agree) show why the sender matters when both traces agree. See the [data guide](results/README.md) for file names, units and join keys.

## Test the explanation

- **ReceiverOnly** points to an observation gap. Check the capture point and compare subscribers before inspecting the affected queue.
- **SubscriberOnly** means the application did not record an ID that was visible at capture. Check the entire receive path, starting with socket drops, then filtering, UDP errors, logging and timing.
- **Neither** leaves the location unresolved. A second observation point or sender evidence may narrow it down.

Use end-minus-start counter deltas. The before/after samples were taken separately. The collection window includes setup, any warmup, drain and stop, so its duration can exceed the sending period. Confirm socket identity, network namespace and competing streams. A counter reset, unfinished drain or unrelated workload can invalidate a numerical match. The [architecture notes](architecture.md) describe each counter's scope.

These experiments used marked UDP datagrams. For real traffic, transaction identifiers may help align observations. TCP retransmission and segmentation complicate packet matching. Leave attribution open if the observations cannot be aligned.

## Comparing CPU within a block

Measure each container over the same part of transmission. Divide its cgroup CPU seconds by elapsed wall seconds to obtain mean cores. For combined CPU, add agent and server cores within each run. Compute `100 × (1 − AF_PACKET / dumpcap)` within each matched block, then take the median of the reductions. OFF provides delivery context. Keep the E02 measurement window separate.

## Experiment protocols

[E01 observations](#e01-observation-data-for-capmesh-033) · [E02 CPU](results/benchmark-0.3.3.md) · [E03](#e03-three-mode-comparison) · [E04 and E05](#e04-and-e05-paired-experiments) · [E06](#e06-four-rate-comparison)

<a id="current-performance-comparison"></a>

## E06 four-rate comparison

On 21 December 2026 we tested four offered rates with [Build B](results/README.md#agent-builds) on one cluster. The Kubernetes API server reported v1.31.4. The 5 December node inventory recorded kubelet v1.31.14. We did not verify kubelet versions again for E06. The sender and receiver nodes ran Linux 4.18.0-553.el8_10. The receiver shared a worker with the agent, while the sender and server ran on distinct nodes. The agent had no CPU limit and the server had a two-core limit. Both containers had 1 GiB memory limits.

Each of six blocks per rate ran three modes sequentially. OFF sent traffic with capture disabled. AF_PACKET and dumpcap each used their own agent and server with fallback disabled, two subscribers with separate queues and no recording. Each block kept the same sender and receiver Pods, source port, receive queue and IRQ CPU. At each rate, all six mode orders occurred once. Each queue carried three blocks per rate. The CPU handling queue B interrupts changed between groups of blocks, with the same distribution across CPUs at every rate. Before each block, a one-second probe with capture disabled verified the receive queue. The 72 trials exclude these probes. Runs on a single cluster are repeated observations.

The sender used 512-byte UDP datagrams, capped pacing, two seconds of settling, a 30-second send target and ten seconds of drain. The receiver read batches of 32 with a 16 MiB effective socket buffer. All 72 trials met the ±1% rate gate without generator saturation or retries. PASS required every sent ID at the receiver and, during capture, at both subscribers with capture P99 at most 500 ms including a 300 ms reorder window. We retained every FAIL.

### Audit the four-rate study

1. Read [four-rates.csv](results/four-rates.csv) in acquisition order. Group by block. Check one row per mode and matching target, queue, source port and IRQ CPU. Blank capture fields on OFF rows mean no observation. OFF contributes to delivery comparisons only.
2. In [four-rates-ranges.csv](results/four-rates-ranges.csv), expand the inclusive zero-based missing intervals by run ID and observer. No interval for a measured observer means no missing IDs. For each subscriber, intersect its missing set with the receiver’s for **neither**, subtract the receiver’s from the subscriber’s for **receiver only**, and reverse the subtraction for **subscriber only**. All sent IDs outside the union belong to **both**.
3. Check the active socket’s block size times block count against 67,108,864 bytes. Both paths used TPACKET_V3. AF_PACKET used 64 one-MiB blocks with a 10 ms timeout. Dumpcap through libpcap used 256 blocks of 256 KiB with a 250 ms timeout. Check the AF_PACKET socket drop delta or the libpcap drop delta with one final dumpcap report and zero missing reports.
4. Apply the [paired CPU calculation](#comparing-cpu-within-a-block) to the four-decimal core values. Use samples between the first and last one-second readings within transmission. Include child CPU. Repeat on the 13 blocks where all three modes passed as a sensitivity check.
5. For delivery, sum missing IDs by rate and mode across six blocks. The OFF control shows that gaps can occur without capture. Sequential trials cannot identify which individual packets would have arrived under a different mode.

The four-rate study used the same agent, server and benchmark versions as the [earlier equal-buffer study](results/benchmark-equal-buffer.md). We calculated the four-rate results separately.

<a id="earlier-two-mode-experiments"></a>

## E04 and E05 paired experiments

On 20 December 2026 we ran E04 with Build A and E05 with Build B on the same four-node Kubernetes cluster with Calico. We did not record the Kubernetes version for these two follow-ups. The sender and receiver nodes ran Linux 4.18.0-553.el8_10. The receiver and one capturing agent shared a worker. The sender and server ran on separate nodes. Each agent and server container had a 1 GiB memory limit. The server had a two-core limit and the agent had no CPU limit.

| Experiment | Question | What changed within a pair? |
| --- | --- | --- |
| [Buffer study](results/buffer-study.csv) | Did the capture gap recur with a larger ring? | A lab wrapper saved stderr for both variants and added `-B 64` only for the larger ring. It used `exec` to start dumpcap 4.4.18. |
| [Equal-buffer comparison](results/equal-buffer.csv) | How much CPU did the two pipelines use? | AF_PACKET versus dumpcap 4.4.18 on the same unreleased agent with configurable buffers and exit metrics. Strict mode disabled backend fallback. |

Each experiment used six sequential pairs per rate at 85k and 90k packets/s. Within each pair we kept the sender, receiver, source port, queue and IRQ CPU fixed. Each variant ran first three times per rate. Each queue handled three pairs per rate. The two backends used dedicated agent and server Pods. Neither follow-up included a capture-off arm.

The sender used 512-byte UDP datagrams, capped pacing, 2 seconds of settling, a 30-second send target and 10 seconds of drain. The receiver used a 16 MiB effective socket buffer and batches of 32. Two subscribers read each stream through separate queues. We kept all 48 attempts. Each met the ±1% send-rate gate without generator saturation. PASS required no missing IDs at the receiver or either subscriber and capture P99 at most 500 ms, including a 300 ms reorder window.

### Audit the follow-up tables

1. Group rows within each file by block in acquisition order. Verify `block_bytes × block_count = ring_mib × 1,048,576` from the active socket. Both pipelines used TPACKET_V3, with dumpcap reading through libpcap 1.10.5. AF_PACKET used 64 one-MiB blocks, 4 KiB frames and a 10 ms block timeout. Dumpcap used 8 or 256 blocks of 256 KiB and a 250 ms block timeout. Equal capacity still allowed different layouts and timeouts.
2. For each run ID, expand [inclusive zero-based ranges](results/followup-ranges.csv) for receiver, sub0 and sub1. An absent observer row means its missing set is empty. Intersect receiver and subscriber missing sets to obtain **neither**. Subtract the receiver missing set from the subscriber missing set to obtain **receiver only**. Reverse the difference for **subscriber only**. The remaining sent IDs belong to **both**.
3. Match each column suffix to its subscriber. Count a shared gap once. Blank counters are unavailable or inapplicable. In the equal-buffer experiment each dumpcap run returned one final report. The earlier buffer study used the stderr fields directly.
4. Use the [paired CPU calculation](#comparing-cpu-within-a-block) with the four-decimal values between the first and last one-second samples inside transmission. Keep the E05 pairs separate from E03 and E06.

<a id="earlier-three-mode-comparison"></a>

## E03 three-mode comparison

The [E03 results](results/benchmark-triplets.md) cover two campaigns on 20 December 2026. Campaign IDs are local start times in HHMMSS format. These E03 campaigns and the E04 buffer study used Build A.

Each campaign scheduled 12 blocks, three at each target of 50k, 70k, 85k and 90k packets/s. A block used the same sender and receiver Pods, source port, receive queue and IRQ CPU across three sequential modes. Each mode ran first, second and third once per rate per campaign. OFF disabled capture. Each active mode used a dedicated agent and server, two subscribers with separate queues and no server recording. The benchmark used a 512-byte packet size setting, capped pacing, a 2-second settle, 30 seconds of offered load and 10 seconds of drain. The receiver used batches of 32 and a 16 MiB effective socket buffer. Its CPU mask excluded the queue's IRQ core and sibling.

Both campaigns repeated the same schedule. Each rate used one queue twice and the other once per campaign. The 0.3.3 high-load study had a 416 KiB effective receiver socket buffer and recorded receiver socket drops. With a 16 MiB buffer the 89 attempts recorded no receiver socket drops. Interface drops still occurred, including with capture off. Other settings also changed between studies.

### How to audit the comparison

1. Read [performance.csv](results/performance.csv) in acquisition order. Each row represents one attempt. The sender finished the configured packet count even if it took longer than 30 seconds. A rate qualifies if actual pps is within ±1% of target and the generator did not flag saturation. Only a rate miss triggered one retry. A loss or latency failure stayed in the comparison if the rate qualified.
2. Group by campaign, block and target rate. Require one qualifying attempt per mode. Both campaigns were incomplete at 50k. Across 70k, 85k and 90k all 18 blocks qualified. The trials are repeated measurements on one cluster. The 90k target is the highest tested in this comparison.
3. For each attempt the receiver and each active subscriber recorded the sent sequence IDs they saw. [Missing ranges](results/missing-ranges.csv) list inclusive, zero-based intervals absent from each bitmap. No row for a measured observer means no missing IDs. OFF has no subscribers. Subtract the receiver's missing set from a subscriber's missing set to recover receiver-only IDs. Intersect the two missing sets to find IDs absent from both.
4. Compare the subscriber count with [pipeline counter deltas](results/pipeline.csv). Counters cover the whole trial and have no sequence identity. Agreement can narrow down a gap without explaining the mechanism. PASS required zero receiver loss, zero loss at every active subscriber relative to sent IDs and capture P99 at most 500 ms.
5. CPU cores equal the change in container cgroup CPU time divided by elapsed time between the first and last one-second samples within transmission. This includes child processes and excludes host-wide processing outside the containers. The comparison uses the published four-decimal core values. OFF capture fields are blank.

<a id="original-033-observation-data"></a>

## E01 observation data for CapMesh 0.3.3

The E01 [observation CSV](results/observations.csv) has 14 rows for 11 runs. Each additional subscriber adds a row. Count unique run IDs when grouping. Socket and queue deltas belong to the run and repeat on sibling rows. Never sum them across subscribers. Run settings also repeat across rows. In B1, `subscriber_delay_ms` applies only to subscriber index 1 during measurement. Index 0 reads without the injected delay. Empty queue fields in standalone captures mean the server was outside the experiment.

The receiver total is `both + receiver_only`. The observed trace count is `both + subscriber_only`. For run `beb07622`, the slow subscriber has 3,224 in both sets and 26,776 in the receiver alone. The fast subscriber provides a second check on the same application count.

## What the original CapMesh 0.3.3 study covered

The 35 runs in E01 and E02 comprise 4 live controls and faults, 3 recording runs, 4 standalone captures and 24 performance trials. The [case study](case-study.md) lists the first 11 runs and the [performance table](results/performance-0.3.3.csv) lists the other 24.

## How to interpret FAIL in the original study

Each verdict applies to the entire run, including rows for a healthy peer. Count each run ID once. The column `verdict_reason` summarizes the threshold breach. The column `attribution` records our interpretation using scoped counters.

| Runs | Verdict | Threshold | Counter evidence |
| ---: | --- | --- | --- |
| 6 | PASS | None | No observed gap |
| 4 | FAIL | Receiver missing IDs in deliberate faults | Socket drops |
| 2 | FAIL | Slow subscriber missing IDs | Server queue drops |
| 23 | FAIL | Receiver missing IDs under load | Socket drops and UDP receive-buffer errors |

A benchmark verdict checks the configured loss threshold. An integrity check asks whether the run data can be used. Of the 35 verdicts, 6 passed and 29 failed the zero-loss threshold. Six of the failures were deliberate fault experiments and 23 were high-load trials with missing receiver IDs. We retain those failures to show exactly what each observer saw.

The authors cross-checked unique IDs using receiver and subscriber bitmaps where available. The standalone captures used per-file verification reports. These underlying inputs are outside the CSV release. The published tables support arithmetic checks. Repeating the packet-level verification requires the underlying captures and receiver logs.
