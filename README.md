# CapMesh Research

CapMesh is a distributed packet capture tool for Kubernetes. Engineers can inspect traffic from multiple worker nodes and interfaces in one live Wireshark session or save it as a PCAPNG file.

[CapMesh project](https://github.com/quyenhl16/capmesh) · [Architecture](architecture.md) · [Methodology](methodology.md) · [Data guide](results/README.md)

## Research objectives

A packet can reach an application without appearing in a trace. It can also appear in a trace without ever reaching the application. We study how to tell these cases apart, what a capture costs and which measurements help explain gaps.

## Research studies

| Topic | Question | Where to start |
| --- | --- | --- |
| [Capture correctness · E01, E03, E06](studies/capture-correctness/README.md) | What can a trace tell us about delivery? | Compare the application log with one subscriber at a time. |
| [Capture performance · E02, E03, E05, E06](studies/capture-performance/README.md) | How much CPU does each capture pipeline use? | Compare paired runs with equal ring capacity and check delivery with capture disabled. |
| [Capture buffers · E04](studies/capture-buffer/README.md) | Can two subscribers miss the same packets at the capture point? | Compare shared gaps with libpcap reports at two ring sizes. |

## Architecture

A worker **agent** copies packets to a central **server**, which queues copies separately for each **subscriber**. The application receiving the original traffic is the **receiver**. Two subscribers can share an upstream gap even when their own queues are healthy.

![Worker agents send packet copies to a server that distributes them to subscribers](figures/architecture.svg)

In a [multi-interface example](architecture.md#one-session-across-multiple-interfaces), one 5G network function uses separate Pod interfaces for signaling and user traffic. The example illustrates how to select a source. The main CapMesh experiments used one Calico capture point. The [case study](case-study.md#checking-the-result-another-way) describes the separate host and in-Pod tcpdump checks.

## Methodology

We send numbered UDP datagrams, let the streams drain and compare unique IDs over the same interval. The [2×2 method](methodology.md) distinguishes IDs seen by both observers, only one or neither. A socket or queue counter can help explain a gap when its scope matches the observation.

## Reproducibility

Use the [data guide](results/README.md) and [CSV dictionary](results/data-dictionary.md) to recalculate counts and CPU comparisons. A fresh run requires benchmark tools, builds, manifests and orchestration scripts outside this repository. Raw packet files and receiver logs are also excluded.

### Which build was measured?

E01 and E02 cover CapMesh 0.3.3. The December follow-ups used Build A (E03–E04) and Build B (E05–E06). The [agent build table](results/README.md#agent-builds) identifies which runs share software and which measurements used unreleased builds.

### Study scope

The experiments cover synthetic UDP on one Kubernetes cluster. They do not establish multi-worker scaling, production TCP attribution or a lossless operating rate.

[How to add a study](studies/README.md) · [Apache License 2.0](LICENSE)
