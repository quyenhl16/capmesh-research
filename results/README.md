# Data guide

[Study catalog](../README.md#research-studies) · [CSV dictionary](data-dictionary.md) · [Measurement method](../methodology.md)

## Experiment catalog

An experiment ID identifies one dataset and protocol. The same build can appear in several experiments. Block and run identifiers should be interpreted within the experiment listed here.

| ID | Experiment and primary report | Agent | Data files |
| --- | --- | --- | --- |
| E01 | [Controlled faults and independent checks](../case-study.md) · 11 runs, 14 observer rows | 0.3.3 or standalone capture | [observations.csv](observations.csv) |
| E02 | [Historical CPU study](benchmark-0.3.3.md) · 24 trials, CPU seconds around 15 seconds of load | 0.3.3 | [performance-0.3.3.csv](performance-0.3.3.csv) |
| E03 | [Three modes and shared gaps](benchmark-triplets.md) · 89 attempts including retries, 60 with capture | Build A | [performance.csv](performance.csv), [missing-ranges.csv](missing-ranges.csv), [pipeline.csv](pipeline.csv) |
| E04 | [Dumpcap buffer study](../studies/capture-buffer/README.md) · 12 pairs, two ring sizes | Build A | [buffer-study.csv](buffer-study.csv), [followup-ranges.csv](followup-ranges.csv) |
| E05 | [Equal rings without OFF](benchmark-equal-buffer.md) · 12 pairs, two rates | Build B | [equal-buffer.csv](equal-buffer.csv), [followup-ranges.csv](followup-ranges.csv) |
| E06 | [Four rates with OFF](benchmark-summary.md) · 24 blocks, 72 trials | Build B | [four-rates.csv](four-rates.csv), [four-rates-ranges.csv](four-rates-ranges.csv) |

## Agent builds

| Label | Measurement date | Scope |
| --- | --- | --- |
| CapMesh 0.3.3 | December 2026 | Versioned software for E01 and E02. E01 also includes standalone tcpdump checks. |
| Build A | 20 December 2026 | Same internal agent binary for E03 and E04. E04 collected dumpcap exit statistics through a lab wrapper. |
| Build B | 20–21 December 2026 | Unreleased agent with configurable capture buffers and dumpcap exit metrics. E05 and E06 used the same agent, server and benchmark versions. |

The labels identify the measured agent binaries across experiments. The team retains exact binary identifiers and build records privately. Neither label maps to a public release. In particular, the E06 CPU comparison applies to Build B under the recorded settings. A later release requires its own measurement.

## Reading the tables

- Use the [CSV dictionary](data-dictionary.md) for column names, aliases, file scope and units. Run counters in E01 repeat across subscriber rows. Count them once.
- In E03 group by campaign, block and target rate before applying the [rate gate](../methodology.md#how-to-audit-the-comparison). For E04–E06 use block within each experiment.
- Join missing ranges by run ID and observer. E04 and E05 share a ranges file. No row for a measured observer means no missing IDs. OFF has no subscribers.
- [Rebuild the four cells](../methodology.md#build-a-22-table-per-subscriber) from sent IDs and missing sets. Keep E02 CPU seconds separate from the mean cores reported for E03–E06.

## What can be verified?

The CSVs support recalculating reported counts and paired reductions. Where missing intervals are supplied, readers can reconstruct ID sets. They cannot verify packet contents from counts alone. The [historical verdicts](../methodology.md#how-to-interpret-fail-in-the-original-study) explain why failed runs remain in the data.

A fresh cluster run requires the benchmark tools, measured builds, deployment manifests and orchestration scripts. Those inputs, raw captures and logs are outside this repository. The tables support independent calculations without a cluster.
