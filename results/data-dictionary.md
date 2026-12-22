# CSV data dictionary

[Experiment catalog](README.md#experiment-catalog) · [Methodology](../methodology.md)

Each column is defined once. A bare E01–E06 key denotes the main trial table for that experiment. File keys refer to these tables. Blank cells indicate unavailable or inapplicable measurements. Interpret zero counter deltas only within the scope of a valid report.

| File key | Dataset |
| --- | --- |
| E01 | [observations.csv](observations.csv) |
| E02 | [performance-0.3.3.csv](performance-0.3.3.csv) |
| E03 | [performance.csv](performance.csv) |
| E03 counters | [pipeline.csv](pipeline.csv) |
| E03 ranges | [missing-ranges.csv](missing-ranges.csv) |
| E04 | [buffer-study.csv](buffer-study.csv) |
| E05 | [equal-buffer.csv](equal-buffer.csv) |
| E04/E05 ranges | [followup-ranges.csv](followup-ranges.csv) |
| E06 | [four-rates.csv](four-rates.csv) |
| E06 ranges | [four-rates-ranges.csv](four-rates-ranges.csv) |

The suffixes `_0` and `_1` identify subscribers. In E01 the observer is given by the row. Each interval of missing IDs includes both endpoints. Counter deltas cover the trial and can span a wider window than CPU samples.

## Run identity and grouping

| Column | File keys | Unit | Meaning and scope |
| --- | --- | --- | --- |
| `run_id` | E01, E02, E03, E03 counters, E03 ranges, E04, E05, E04/E05 ranges, E06, E06 ranges | text | Run identifier. Keep leading zeros and join within the same experiment. |
| `campaign` | E03 | HHMMSS | Local campaign start on 20 Dec 2026. Qualify block numbers with this value. |
| `block` | E02, E03, E04, E05, E06 | index | Matched group within a dataset. In E02 also group by rate, in E03 by campaign and rate. |
| `attempt` | E03 | index | 1 for the initial attempt, 2 for the rate retry. A retry belongs to the same block and mode. |
| `source` | E01 | category | Observation setup for E01. Live stream, recording, host tcpdump or Pod tcpdump. |
| `subscriber_index` | E01 | index | Zero-based subscriber. Blank for standalone captures. |
| `observer` | E03 ranges, E04/E05 ranges, E06 ranges | category | Record with missing IDs. Values are receiver, sub0 and sub1. |
| `mode` | E02, E03 | category | Pipeline used in the trial. off disables capture, afpacket uses the native reader and dumpcap uses the external process. |
| `backend` | E04, E05, E06 | category | Pipeline used in the trial. off disables capture, afpacket uses the native reader and dumpcap uses the external process. |
| `queue` | E03, E04, E05, E06 | identifier | Receive queue on the worker NIC. E03 uses a queue number. Later files use local aliases a and b. Unrelated to the subscriber queue. |
| `source_port` | E03, E04, E05, E06 | port | UDP sender port held fixed within a matched block. |
| `irq_cpu` | E03, E04, E05, E06 | CPU index | Logical CPU servicing interrupts for the selected receive queue. |

## Traffic and verdicts

| Column | File keys | Unit | Meaning and scope |
| --- | --- | --- | --- |
| `rate_pps` | E01, E02 | packets/s | Requested send rate for the run. |
| `target_pps` | E03, E04, E05, E06 | packets/s | Requested send rate for the run. |
| `actual_pps` | E03, E04, E05, E06 | packets/s | Datagrams sent divided by measured sending time. |
| `captured_pps` | E02 | packets/s | Benchmark capture count divided by sending time. Do not add subscriber rates together. |
| `duration_s` | E01 | seconds | Configured sending period, excluding setup and drain. |
| `receiver_tick_ms` | E01 | ms | Interval between application reads. Zero disables artificial pacing. |
| `subscriber_delay_ms` | E01 | ms | Injected delay before each batch read for the slow subscriber during measurement. Repeated on both rows in B1. |
| `requested_buffer_bytes` | E01, E02 | bytes | Requested UDP receive socket buffer. |
| `receiver_buffer_bytes` | E01, E02 | bytes | Effective receive socket buffer reported by the kernel. |
| `saturated` | E03 | 0 or 1 | Generator saturation flag. 1 means measured sending rate fell below 95% of target. The separate rate gate is stricter. |
| `rate_ok` | E03 | boolean | True when actual rate is within ±1% of target and the generator did not report saturation. Separate from the run verdict. |
| `benchmark_verdict` | E01, E02 | PASS or FAIL | Result of the run against its loss and latency criteria. Shared by all rows of that run. |
| `verdict` | E03, E04, E05, E06 | PASS or FAIL | Result of the run against its loss and latency criteria. Shared by all rows of that run. |
| `verdict_reason` | E01, E02 | category | Threshold breach recorded for the run, or none. |
| `attribution` | E01, E02 | category | Interpretation based on counter evidence. This is an analytical label. |

## Packet observations

| Column | File keys | Unit | Meaning and scope |
| --- | --- | --- | --- |
| `sent` | E01, E03, E04, E05, E06 | datagrams | Number sent during the run. Count once per run. |
| `packets_sent` | E02 | datagrams | Number sent during the run. Count once per run. |
| `receiver_read` | E02 | IDs | Unique IDs read by the application. |
| `receiver_missing` | E02, E03, E04, E05, E06 | IDs | Sent IDs absent from the receiver record. |
| `subscriber_0_seen` | E02 | IDs | Unique IDs in the corresponding subscriber bitmap. |
| `subscriber_1_seen` | E02 | IDs | Unique IDs in the corresponding subscriber bitmap. |
| `worst_receiver_only` | E02 | IDs | Largest receiver-only count for any one subscriber in that run. |
| `both` | E01 | IDs | Sent IDs recorded by the receiver and the specified observer. |
| `both_0` | E04, E05, E06 | IDs | Sent IDs recorded by the receiver and the specified observer. |
| `both_1` | E04, E05, E06 | IDs | Sent IDs recorded by the receiver and the specified observer. |
| `receiver_only` | E01 | IDs | Recorded by the receiver, missing from the specified observer. |
| `receiver_only_0` | E03, E04, E05, E06 | IDs | Recorded by the receiver, missing from the specified observer. |
| `receiver_only_1` | E03, E04, E05, E06 | IDs | Recorded by the receiver, missing from the specified observer. |
| `subscriber_only` | E01 | IDs | Recorded by the specified observer, missing from the receiver. |
| `subscriber_only_0` | E03, E04, E05, E06 | IDs | Recorded by the specified observer, missing from the receiver. |
| `subscriber_only_1` | E03, E04, E05, E06 | IDs | Recorded by the specified observer, missing from the receiver. |
| `neither` | E01 | IDs | Sent IDs missing from both the receiver and the specified observer. |
| `neither_0` | E04, E05, E06 | IDs | Sent IDs missing from both the receiver and the specified observer. |
| `neither_1` | E04, E05, E06 | IDs | Sent IDs missing from both the receiver and the specified observer. |
| `first_id` | E03 ranges | ID | First missing sequence number in the inclusive interval, starting at zero. |
| `first` | E04/E05 ranges, E06 ranges | ID | First missing sequence number in the inclusive interval, starting at zero. |
| `last_id` | E03 ranges | ID | Last missing sequence number in the inclusive interval. Length equals last minus first plus one. |
| `last` | E04/E05 ranges, E06 ranges | ID | Last missing sequence number in the inclusive interval. Length equals last minus first plus one. |

## Pipeline and delivery counters

| Column | File keys | Unit | Meaning and scope |
| --- | --- | --- | --- |
| `agent_captured` | E03 counters | packets | Agent capture counter delta. |
| `agent_sent` | E03 counters | packets | Agent send counter delta toward the server. |
| `server_received` | E03 counters | packets | Server receive counter delta from the agent. |
| `server_emitted` | E03 counters | packets | Server emission counter delta before per-subscriber delivery. Does not establish what a subscriber read. |
| `run_server_queue_drops` | E01 | copies | Server counter delta for packets dropped from full subscriber queues. Repeated per run. Blank if the server was outside the test. |
| `run_socket_drops` | E01, E02 | datagrams | Drop delta for the receiving application socket, matched by inode. |
| `receiver_socket_drops` | E06 | datagrams | Drop delta for the receiving application socket, matched by inode. |
| `run_rcvbuf_errors` | E01, E02 | datagrams | UDP receive-buffer error delta across the receiver network namespace. May include other sockets. |
| `udp_rcvbuf_errors` | E06 | datagrams | UDP receive-buffer error delta across the receiver network namespace. May include other sockets. |
| `nic_rx_dropped` | E03, E04, E05, E06 | packets | Receive interface rx_dropped delta. May include other flows and carries no packet IDs. |

## Capture ring and final reports

| Column | File keys | Unit | Meaning and scope |
| --- | --- | --- | --- |
| `ring_mib` | E04, E05, E06 | MiB | Measured capture ring capacity. Excludes the application socket buffer. |
| `block_bytes` | E04, E05, E06 | bytes | Size of one capture ring block. |
| `block_count` | E04, E05, E06 | blocks | Number of blocks on the active capture socket. Multiply by block_bytes for total bytes. |
| `ring_timeout_ms` | E06 | ms | Block retirement timeout for the capture ring. |
| `pcap_drops` | E04, E05, E06 | packets | pcap field in dumpcap’s exit summary. E04 uses stderr directly, E05 and E06 use agent counter deltas. |
| `dumpcap_drops` | E04, E05, E06 | packets | Internal dumpcap drop field in the exit summary. Separate from the pcap field. |
| `flushed` | E04, E05, E06 | packets | Packets reported in the flushed field at dumpcap exit. Keep separate from libpcap drops. |
| `ps_ifdrop` | E04, E05, E06 | packets | Interface drops as reported by libpcap through dumpcap. Zero alone cannot establish that the interface lost nothing. |
| `socket_drops` | E04, E05, E06 | packets | Native AF_PACKET capture socket drop delta. Separate from receiver_socket_drops. Blank in E04 because both variants used dumpcap. |
| `stats_reports` | E04, E05, E06 | reports | Number of parsed dumpcap exit summaries in the trial. Blank in E04, which read dumpcap stderr directly. |
| `stats_missing` | E04, E05, E06 | exits | Number of dumpcap exits without a usable summary. Blank in E04, which read dumpcap stderr directly. For E05 and E06, check both report counters before interpreting zero libpcap drops. |

## CPU and latency

| Column | File keys | Unit | Meaning and scope |
| --- | --- | --- | --- |
| `agent_container_cpu_s` | E02 | CPU seconds | Agent cgroup CPU time including children over the historical measurement window. |
| `agent_go_cpu_s` | E02 | CPU seconds | Agent Go process CPU time over that window. |
| `dumpcap_child_cpu_s` | E02 | CPU seconds | CPU time of the dumpcap child in the historical comparison. Already covered by the container total. |
| `server_container_cpu_s` | E02 | CPU seconds | Server cgroup CPU time over the historical measurement window. |
| `node_softirq_plus_ksoftirqd_s` | E02 | CPU seconds | Host softirq and ksoftirqd accounting over the trial. Includes background activity. |
| `agent_cores` | E03, E04, E05, E06 | mean cores | Agent cgroup CPU seconds including children per elapsed second inside transmission. |
| `server_cores` | E03, E04, E05, E06 | mean cores | Server cgroup CPU seconds per elapsed second over the same sampling window. |
| `stream_p50_ms` | E02 | ms | Median measured capture stream latency. |
| `stream_p99_ms` | E02 | ms | 99th percentile of capture stream latency for the trial. Includes stream buffering. |
| `p99_ms` | E03, E04, E05, E06 | ms | 99th percentile of capture stream latency for the trial. Includes stream buffering. |

## Naming future datasets

Use [E06](four-rates.csv) as the baseline for comparable trials. Prefer `backend` over `mode`, `target_pps` over `rate_pps`, `sent` over `packets_sent`, `verdict` over `benchmark_verdict` and `p99_ms` over `stream_p99_ms`. Keep socket and namespace counters separate. Use `first` and `last` for inclusive ranges. Retain the original headers when comparing historical files.
