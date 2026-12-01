# Report 01 — Phase-1 Attachment Baseline

| | |
|---|---|
| Guide | [`01_phase1-cni-baseline.md`](https://github.com/5G-PEX/netkit_cni_performance_analysis/blob/main/experiments/01_phase1-cni-baseline.md) |
| Analysis | [`analysis/01_phase1_cni_baseline.ipynb`](https://github.com/5G-PEX/netkit_cni_performance_analysis/blob/main/experiments/analysis/01_phase1_cni_baseline.ipynb) |
| Runs | `../results/phase1-cni-baseline-1`, `../results/phase1-cni-baseline-2` — 2026-09-25, 5 repetitions per arm each |
| Host | 2 × Xeon Silver 4509Y, kernel 6.11, iproute2 6.10, OVS 3.4; client pinned to CPU 4, server to CPU 2 |

## Summary

- **The netkit device on its own gives no speedup.** With no BPF attached,
  netkit performs exactly like a veth pair on the same topology: every
  difference is within ±1 % and none is statistically significant.
- **Phase 1's routed topology is slower than a bridge.** Sending traffic through
  the host's IP routing costs 11 % of TCP throughput, 31 % of small-packet
  rate, 11 % of TCP_RR and 19 % of TCP_CRR against a Linux bridge, and slightly
  less against OVS. That works out to about 0.7 µs extra per packet.
- **Conntrack is only about a tenth of that gap.** The rest is the forwarding
  path itself.
- **Phase 2 therefore has to beat the bridge**, not the routed numbers. The
  bridge sets the bar at 58.1 Gbit/s, 607 kpps, 46.7k TCP_RR and 25.7k TCP_CRR.

## What was measured

Container-to-container traffic on one host, between two network namespaces
attached by a CNI plugin. Only the plugin configuration differs between arms:

| Arm | Attachment | How packets get between the two namespaces |
|---|---|---|
| `netkit-l3` | netkit, L3 mode, no BPF | host IP routing (`/32` routes) |
| `netkit-l2` | netkit, L2 mode, no BPF | host IP routing + proxy ARP |
| `veth-routed` | veth | identical to `netkit-l2` — only the device differs |
| `netkit-l3-notrack` | netkit, L3 mode | host IP routing, conntrack skipped for the subnet |
| `linux-bridge` | veth | Linux bridge |
| `ovs-kernel` | veth | OVS kernel datapath (`NORMAL`) |

Each repetition ran four 10 s tests: iperf3 TCP (1 stream), iperf3 UDP with
64 B payloads at unlimited rate, netperf TCP_RR and netperf TCP_CRR. Runs were
interleaved across arms with a rotating order. The full method is in the guide.

## Results

Both runs pooled, n = 10 per arm, mean ± 95 % CI. **Bold** marks the best arm.

| Metric | netkit-l3 | netkit-l2 | veth-routed | netkit-l3-notrack | linux-bridge | ovs-kernel |
|---|---|---|---|---|---|---|
| TCP throughput (Gbit/s) | 51.78 ± 0.40 | 51.66 ± 0.26 | 51.72 ± 0.32 | 52.43 ± 0.46 | **58.09 ± 0.33** | 57.39 ± 0.19 |
| UDP 64 B, offered (kpps) | 420 ± 2 | 419 ± 2 | 419 ± 1 | 439 ± 3 | **607 ± 2** | 584 ± 2 |
| TCP_RR (trans/s) | 41,701 ± 1,101 | 41,067 ± 1,278 | 41,468 ± 1,062 | 42,331 ± 985 | **46,658 ± 957** | 44,696 ± 2,872 |
| TCP_RR mean latency (µs) | 24.0 ± 0.6 | 24.3 ± 0.8 | 24.1 ± 0.6 | 23.6 ± 0.6 | **21.4 ± 0.4** | 22.5 ± 1.8 |
| TCP_RR p99 latency (µs) | 27.6 ± 0.6 | 28.0 ± 0.8 | 27.8 ± 0.7 | 27.3 ± 0.7 | **25.9 ± 1.1** | 26.6 ± 2.6 |
| TCP_CRR (conn/s) | 20,780 ± 881 | 20,483 ± 614 | 20,471 ± 613 | 21,832 ± 735 | **25,678 ± 777** | 24,414 ± 1,208 |

No TCP retransmits occurred in any run. The client core ran at about 100 % in
every TCP test, on every arm.

### Designed comparisons

Change in A relative to B; ✓ means Welch's t-test gives p < 0.05. For latency,
negative is better.

| A vs B | Isolates | TCP | UDP 64 B | TCP_RR | RR latency | TCP_CRR |
|---|---|---|---|---|---|---|
| netkit-l2 vs veth-routed | the device | −0.1 % | +0.1 % | −1.0 % | +1.0 % | +0.1 % |
| netkit-l3 vs netkit-l2 | netkit mode | +0.2 % | +0.1 % | +1.5 % | −1.6 % | +1.4 % |
| netkit-l3-notrack vs netkit-l3 | conntrack | +1.3 % ✓ | +4.5 % ✓ | +1.5 % | −1.5 % | +5.1 % |
| netkit-l3 vs linux-bridge | forwarding engine | −10.9 % ✓ | −30.8 % ✓ | −10.6 % ✓ | +11.9 % ✓ | −19.1 % ✓ |
| netkit-l3 vs ovs-kernel | forwarding engine | −9.8 % ✓ | −28.1 % ✓ | −6.7 % ✓ | +6.4 % | −14.9 % ✓ |

### Run to run

| Arm | TCP Gbit/s (run 1 / 2) | UDP kpps | TCP_RR | TCP_CRR |
|---|---|---|---|---|
| netkit-l3 | 51.65 / 51.91 | 418 / 422 | 42,031 / 41,371 | 21,065 / 20,494 |
| netkit-l2 | 51.67 / 51.66 | 417 / 422 | 41,500 / 40,634 | 20,453 / 20,513 |
| veth-routed | 51.68 / 51.75 | 417 / 420 | 41,471 / 41,465 | 20,628 / 20,313 |
| netkit-l3-notrack | 52.52 / 52.34 | 436 / 442 | 42,754 / 41,908 | 22,366 / 21,299 |
| linux-bridge | 58.04 / 58.13 | 604 / 610 | 46,820 / 46,496 | 25,474 / 25,882 |
| ovs-kernel | 57.26 / 57.52 | 583 / 586 | 45,272 / 44,119 | 24,457 / 24,370 |

Run 1 came from the original runner and run 2 from the runme guide, 50 minutes
apart. They agree to within 1 % on throughput and packet rate, and within about
3 % on the request/response tests.

## Analysis

**The device doesn't matter without BPF.** `netkit-l2` and `veth-routed` share
every route, rule and line of plugin code; only the device type differs, and
the results are indistinguishable. This follows from the kernel code: with no
program attached and the default `forward` policy, `netkit_xmit()` hands the
packet to its peer with `__netif_rx()`, the same backlog enqueue a veth uses.
The netkit paper attributes its gains to `bpf_redirect_peer` and to BPF running
in host context, and Phase 1 uses neither. This is the control result: any gain
Phase 2 shows belongs to the BPF datapath, not to the device.

**L2 mode is free.** L3 mode (no ARP, all-zero MACs) and L2 mode (ARP with
proxy ARP) perform the same once neighbour entries are warm, as long as the host
stack does the forwarding. That may change once BPF forwards: in L2 the program
must rewrite MACs on every packet, and in L3 it doesn't. Phase 2 measures this.

**The cost is the host forwarding path.** A routed packet goes through the
host's IP layer: a FIB lookup, the PREROUTING, FORWARD and POSTROUTING
netfilter hooks with this host's Docker-populated rule set, and neighbour
output. A bridged packet does one FDB lookup. The client core is saturated in
every arm and, on these devices, runs both the send path and the receive
softirq, so the rates translate directly into per-packet cost. At 64 B, the
routed path takes 1/420 kpps ≈ 2.38 µs per packet against 1/607 kpps ≈ 1.65 µs
for the bridge. That is about **0.73 µs of extra work per packet** for host
routing. Small packets show it most because the fixed per-packet cost dominates
there. TCP amortises it over 64 KB segments, so the gap shrinks to 11 %.

**Conntrack explains little of it.** Skipping conntrack recovers 19 of the 187
kpps gap to the bridge (about 0.10 µs per packet), 0.65 of the 6.3 Gbit/s TCP
gap, and about a fifth of the TCP_CRR gap, where connection setup makes
conntrack work heavier. The NOTRACK arm still walks the netfilter hooks and
rules, so this experiment can't separate the cost of the routing lookup from
the cost of hook traversal. A `perf` profile of the routed arm would.

**OVS sits just below the bridge.** OVS `NORMAL` is 1–4 % behind the Linux
bridge on most metrics. Its TCP_RR varied more between repetitions than any
other arm's (± 2,872), so its latency difference to the routed arms is not
significant.

## What it means for Phase 2

- **The bar is the bridge.** At 58.1 Gbit/s, 607 kpps, 46.7k TCP_RR and 25.7k
  TCP_CRR, it is the fastest attachment on this host. Beating the routed arms
  would only mean undoing Phase 1's own overhead.
- **The mechanism matches the cost.** Phase 2 adds a `netkit/peer` program that
  `bpf_redirect`s each packet to the destination's netkit device. That skips the
  FIB lookup, the netfilter hooks, neighbour output and one of the two backlog
  passes — the 0.73 µs measured here. (`bpf_redirect_peer`, which would skip
  the second pass too, is accepted only at tc ingress, so it applies to traffic
  arriving from the wire, not between containers.) Phase 2 should
  close that gap and then some, and has to before netkit shows any net benefit.

## Limitations

- **Narrow scope.** One hop, one host, one flow: no traffic over the wire, no
  multi-flow scaling.
- **CPU governor.** It was left at `schedutil` because the testbed is shared.
  TCP_RR has the widest intervals. Camera-ready numbers should be re-run with
  the `performance` governor.
- **UDP delivered rate is receiver-bound.** Every arm loses 48–50 % at the
  single-threaded iperf3 server, so arms are compared on the offered rate.
- **Netfilter asymmetry.** The routed arms pass through netfilter; the bridge
  and OVS arms don't, because `br_netfilter` isn't loaded and OVS doesn't use
  netfilter. That is the real cost of the Phase-1 topology on a typical host,
  but it means the forwarding-engine comparison is "host routing plus
  netfilter" against "L2 switching".
- **OVS configuration.** OVS ran `NORMAL` with no flow table, so this measures
  its kernel fast path, not a pipeline of programmed flow rules.

## Data

- Raw results: `../results/phase1-cni-baseline-{1,2}/<arm>/` holds the iperf3
  JSON, netperf CSV, the CNI result and a `datapath.txt` snapshot for each
  repetition. Each run's `env.txt` records the host state.
- Aggregates: `../summaries/phase1-cni-baseline-summary.{csv,md}`, written by
  the notebook.
- p-values for every cell, per-run tables and the cross-run check are in the
  notebook, Sections 4–7.
