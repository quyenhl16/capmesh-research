# Where can a packet go missing?

[Overview](README.md) · [Experiments](case-study.md) · [Measurement method](methodology.md)

CapMesh can collect traffic from agents on multiple Kubernetes workers. This study isolates one capture point so that each receiver observation can be compared with a specific stream.

![Conceptual multi-worker deployment of CapMesh](figures/architecture.svg)

The server distributes the selected traffic to each subscriber. One subscriber can fall behind while another continues to read. The receiver and the capture agent observe different stages of delivery.

## One session across multiple interfaces

Consider a 4G/5G deployment where a network function handles signaling on one network and user traffic on another. A device establishes a session, but its first data request times out. The team wants to see the setup exchange and the first user packets together.

![Calico and two Multus networks deliver traffic to eth0, net1 and net2 of one Pod. Dashed arrows show copies from each worker capture point reaching one CapMesh agent.](figures/packet-flow.svg)

In Fig. 2, the same Pod receives traffic through its default Calico interface (`eth0`) and two additional interfaces attached through Multus (`net1` for signaling and `net2` for user traffic). The agent observes packet copies at the corresponding capture points visible on the worker. The interface names and mappings are examples specific to this deployment.

To capture all three paths, first map these example aliases to interfaces the agent can observe on `worker-01`. Operators configure these aliases manually for the Multus attachments. Verify the mapping for the current Pod. The host-side veth can change when the Pod is replaced.

| Worker alias | Capture point on the worker | Interface in the Pod |
| --- | --- | --- |
| `primary` | Host-side Calico veth for this Pod | `eth0` |
| `control` | `ens1` carrying signaling traffic | `net1` |
| `data` | `ens2` carrying user traffic | `net2` |

With the client connection configured, open one five-minute session in Wireshark.

```bash
capmesh-client capture session --nodes worker-01 \
  --interface primary --interface control --interface data \
  --ttl 5m | wireshark -k -i -
```

The client writes one PCAPNG stream with a distinct interface ID for each source. Inspect the setup exchange on `worker-01/control/ens1`, then look for the corresponding user traffic on `worker-01/data/ens2`. Use protocol fields or application logs to relate those events. On shared worker interfaces, check which packets belong to the Pod under investigation.

A directly assigned SR-IOV virtual function or a DPDK data path may bypass the selected host capture point. Verify visibility with known traffic. When matching observations across workers, check clock skew and use session records to corroborate timestamps.

If a packet appears at two capture points, CapMesh keeps both observations. Check the interface before counting duplicates. If a packet is absent, check that the selected interface actually carries that traffic and compare the trace with an independent record at the endpoint.

This example illustrates a troubleshooting workflow. The experiments used numbered UDP datagrams. They did not measure multi-interface performance or test a mobile core.

## Worker capture points and the measured path

The main experiments use only the host-side Calico veth. The [E01 standalone checks](case-study.md#checking-the-result-another-way) also include tcpdump inside a Pod.

## Follow one datagram

1. The benchmark sender embeds a run identifier and sequence number in the UDP payload.
2. At the receiver's host-side Calico veth, the capture agent observes the traffic. The original datagram continues toward the Pod socket. The application records the IDs it reads.
3. The agent streams captured copies to a central server over gRPC. The server gives each subscriber a separate queue.
4. Each subscriber records the IDs delivered to it. Dedicated recording runs also save PCAPNG files. A saved file shares the subscriber's upstream path.

The sender and server ran on separate nodes. The receiver Pod and capturing agent shared a third node in the four-node cluster. Case B1 used two subscribers. Case C used one.

## Decide where to look next

| Observation | Inspect first | Scope |
| --- | --- | --- |
| The trace includes IDs the application missed | Start with socket drops in `/proc/net/udp` | Match the receiving socket inode |
| Receive-buffer errors rise | `Udp:RcvbufErrors` | All UDP sockets in the receiver's network namespace |
| Only one subscriber misses IDs | `capmesh_server_subscriber_drops_total` | Server counter over the test interval. Other active streams can confound attribution |
| All subscribers miss IDs received by the app | Capture interface, ring, transport and shared queues | Compare capture statistics and delivery counters before localizing loss |

A socket drop can coexist with a complete trace because the capture point precedes the application read. A subscriber queue can drop a captured copy after the original datagram has already reached the application.

If the socket delta does not explain the gap, inspect the rest of the receive path between the host interface and application. Check backlog drops, Pod network policy and filtering, UDP checksum errors, missing listeners and application logging. CPU and namespace counters may include other traffic.

### Check the shared capture buffer

Both subscribers depend on one agent reading its capture socket. Inspect the active socket with `ss -0 -a -e -p -m -O -n` in the agent Pod. Identify the capture process and multiply `ring_rx` block size by block count. Use `ss` to check the ring layout. Its `skmem` drop field did not track capture drops in these runs. For drops, use the backend counters below.

The dumpcap metrics below were available in [Build B](results/README.md#agent-builds) in E05 and E06. Compare the AF_PACKET socket drop delta or the dumpcap libpcap drop delta with IDs seen only at the receiver. For dumpcap, wait for process exit and verify one new `capmesh_agent_dumpcap_stats_reports_total` report and no increase in `capmesh_agent_dumpcap_stats_missing_total` before interpreting `capmesh_agent_dumpcap_pcap_drops_total`. The AF_PACKET counter is `capmesh_agent_afpacket_socket_drops_total`. These counters cannot reveal copies lost in a downstream subscriber queue.

## Related tools

Drop counters at a libpcap or AF_PACKET capture point cannot tell us which IDs the application read or what happened in downstream subscriber queues. The right capture point depends on what you need to learn. These projects illustrate three ways to collect a trace.

| Tool | Capture workflow | Question to ask when checking the trace |
| --- | --- | --- |
| [ksniff](https://github.com/eldadru/ksniff) | Run tcpdump for a Pod and view traffic locally in Wireshark. | Can the receiver confirm the same packet IDs during that window? |
| [Inspektor Gadget](https://inspektor-gadget.io/docs/latest/gadgets/tcpdump/) | Capture in a container context with packet filters and PCAPNG output. | Which containers and packets did the filter include? |
| [Retina](https://retina.sh/docs/Captures/overview/) | Request distributed captures for selected nodes or Pods and save them to storage. | Which interface and time interval does each file cover? |

Our experiments used CapMesh and standalone tcpdump. We did not benchmark these three projects. The transferable step is to pair an observation with independent receiver evidence wherever the traffic and available counters allow it.
