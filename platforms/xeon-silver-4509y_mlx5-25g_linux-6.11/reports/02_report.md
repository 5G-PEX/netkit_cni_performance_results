# Report 02 — Phase-2 BPF Forwarding

| | |
|---|---|
| Guide | [`02_phase2-bpf-forwarding.md`](https://github.com/5G-PEX/netkit_cni_performance_analysis/blob/main/experiments/02_phase2-bpf-forwarding.md) |
| Analysis | [`analysis/02_phase2_bpf_forwarding.ipynb`](https://github.com/5G-PEX/netkit_cni_performance_analysis/blob/main/experiments/analysis/02_phase2_bpf_forwarding.ipynb) |
| Runs | `../results/phase2-bpf-forwarding-1`, `../results/phase2-bpf-forwarding-2` — 2026-09-25, 5 repetitions per arm each |
| Host | 2 × Xeon Silver 4509Y, kernel 6.11, iproute2 6.10, bpftool 7.5, OVS 3.4; client pinned to CPU 4, server to CPU 2 |

## Summary

- **BPF forwarding recovers the whole routed-path cost, and then some.** On
  netkit it adds 14 % TCP throughput, 55 % small-packet rate, 13–16 % TCP_RR
  and 28–29 % TCP_CRR over host routing. Per 64 B packet it saves 0.85 µs,
  more than the 0.73 µs gap to the bridge that experiment 01 measured.
- **netkit with BPF beats the Linux bridge**, the bar set by experiment 01:
  +1.6 % TCP and +7.8 % small-packet rate (both significant), and level on
  request/response. It beats OVS by 3 % and 12 % on the same two metrics.
- **L2 costs almost nothing.** The per-packet MAC rewrite costs 0.7 % of
  small-packet rate (about 9 ns per packet) and nothing measurable elsewhere.
- **veth with BPF is just as good as netkit container to container, and
  slightly faster on per-packet throughput** (+5.4 % small-packet rate,
  +1.5 % TCP). This was the one prediction that failed. netkit's case now has
  to rest on the wire paths and on its security model, not on
  container-to-container speed.

## What was measured

Container-to-container traffic between two network namespaces attached by a
CNI plugin, one host, eight arms at once. Only the CNI configuration differs:

| Arm | Device | Datapath |
|---|---|---|
| `netkit-l3-bpf` | netkit L3 | `nk_peer` on the netkit peer hook → `bpf_redirect` to the server's primary |
| `netkit-l2-bpf` | netkit L2 | as above, plus MAC rewrite |
| `veth-bpf` | veth | `nk_ingress` on tcx ingress of the host end → `bpf_redirect_peer` |
| `netkit-l3`, `netkit-l2`, `veth-routed` | as named | host IP routing (the Phase-1 datapath) |
| `linux-bridge` | veth | Linux bridge |
| `ovs-kernel` | veth | OVS kernel datapath, `NORMAL` |

Same tests as experiment 01: iperf3 TCP (1 stream), iperf3 UDP with 64 B
payloads at unlimited rate, netperf TCP_RR and TCP_CRR, 10 s each, runs
interleaved. Around every arm-run the guide also recorded how many packets the
host IP-forwarded and how many the BPF programs redirected.

### Did every measurement take the path it claims?

Yes. Across all 80 repetitions:

| Arms | Host IP-forwarded per repetition | BPF-redirected per repetition |
|---|---|---|
| the three bpf arms | **0** in every repetition | 12.8–13.8 M |
| the three host-routing arms | about 10 M | **0** |
| bridge, OVS | 0 | 0 |

No bpf number below came from a silent fallback to host routing.

## Results

Both runs pooled, n = 10 per arm, mean ± 95 % CI. **Bold** marks the best arm.

| Metric | netkit-l3-bpf | netkit-l2-bpf | veth-bpf | netkit-l3 | netkit-l2 | veth-routed | linux-bridge | ovs-kernel |
|---|---|---|---|---|---|---|---|---|
| TCP (Gbit/s) | 59.19 ± 0.40 | 58.93 ± 0.25 | **59.80 ± 0.27** | 51.78 ± 0.43 | 51.84 ± 0.52 | 51.71 ± 0.55 | 58.26 ± 0.17 | 57.38 ± 0.13 |
| UDP 64 B, offered (kpps) | 654 ± 2 | 650 ± 2 | **686 ± 2** | 421 ± 2 | 421 ± 2 | 420 ± 2 | 607 ± 1 | 583 ± 1 |
| TCP_RR (trans/s) | **47,327 ± 1,091** | 47,008 ± 1,609 | 46,968 ± 1,083 | 40,863 ± 2,722 | 41,602 ± 1,152 | 41,581 ± 1,185 | 46,462 ± 1,021 | 45,746 ± 1,321 |
| TCP_RR mean latency (µs) | **21.1 ± 0.5** | 21.3 ± 0.8 | 21.3 ± 0.5 | 24.7 ± 2.0 | 24.0 ± 0.7 | 24.0 ± 0.7 | 21.5 ± 0.5 | 21.8 ± 0.6 |
| TCP_RR p99 latency (µs) | 25.2 ± 0.7 | 25.6 ± 1.7 | **25.1 ± 0.4** | 28.9 ± 3.1 | 27.8 ± 0.9 | 27.9 ± 0.9 | 25.3 ± 0.3 | 25.9 ± 0.4 |
| TCP_CRR (conn/s) | 26,758 ± 1,075 | **26,772 ± 1,269** | 26,604 ± 749 | 20,720 ± 927 | 20,992 ± 507 | 20,633 ± 172 | 25,716 ± 946 | 25,462 ± 644 |

The host-routing arms reproduce experiment 01 within 1 %: TCP 51.7–51.8 Gbit/s
and 420 kpps then and now.

### Designed comparisons

Change in A relative to B; ✓ means Welch's t-test gives p < 0.05. For latency,
negative is better.

| A vs B | Isolates | TCP | UDP 64 B | TCP_RR | RR latency | TCP_CRR |
|---|---|---|---|---|---|---|
| netkit-l3-bpf vs netkit-l3 | BPF gain, netkit L3 | +14.3 % ✓ | +55.6 % ✓ | +15.8 % ✓ | −14.4 % ✓ | +29.1 % ✓ |
| netkit-l2-bpf vs netkit-l2 | BPF gain, netkit L2 | +13.7 % ✓ | +54.5 % ✓ | +13.0 % ✓ | −11.4 % ✓ | +27.5 % ✓ |
| veth-bpf vs veth-routed | BPF gain, veth | +15.7 % ✓ | +63.4 % ✓ | +13.0 % ✓ | −11.6 % ✓ | +28.9 % ✓ |
| netkit-l2-bpf vs netkit-l3-bpf | price of L2 under BPF | −0.4 % | −0.7 % ✓ | −0.7 % | +0.8 % | +0.1 % |
| netkit-l2-bpf vs veth-bpf | device under BPF | −1.5 % ✓ | −5.4 % ✓ | +0.1 % | +0.1 % | +0.6 % |
| netkit-l3-bpf vs linux-bridge | against the bar | +1.6 % ✓ | +7.8 % ✓ | +1.9 % | −1.8 % | +4.1 % |
| netkit-l3-bpf vs ovs-kernel | against OVS | +3.1 % ✓ | +12.3 % ✓ | +3.5 % | −3.4 % | +5.1 % ✓ |

### Device × datapath (all L2)

| 64 B offered (kpps) | host | bpf | BPF gain |
|---|---|---|---|
| netkit | 421 | 650 | +54.5 % |
| veth | 420 | 686 | +63.4 % |
| netkit vs veth | +0.1 % | **−5.4 %** | |

The device makes no difference on host routing (experiment 01's result,
reproduced). Under BPF, veth pulls ahead on packet rate and TCP. On TCP_RR and
TCP_CRR the device makes no difference under either datapath.

### Run to run

| Arm | TCP Gbit/s (run 1 / 2) | UDP kpps | TCP_RR | TCP_CRR |
|---|---|---|---|---|
| netkit-l3-bpf | 59.00 / 59.37 | 652 / 656 | 47,639 / 47,016 | 27,058 / 26,458 |
| netkit-l2-bpf | 58.83 / 59.04 | 649 / 650 | 47,498 / 46,519 | 27,588 / 25,955 |
| veth-bpf | 60.03 / 59.57 | 686 / 687 | 46,700 / 47,235 | 26,372 / 26,836 |
| netkit-l3 | 51.75 / 51.81 | 420 / 421 | 39,932 / 41,795 | 20,380 / 21,061 |
| linux-bridge | 58.27 / 58.25 | 606 / 607 | 45,574 / 47,350 | 25,000 / 26,431 |

The throughput and packet-rate differences hold in both runs. Nine of 49
designed comparisons change sign between runs. All nine involve TCP_RR,
latency or TCP_CRR, and all are between arms that don't differ significantly
there: netkit-bpf vs veth-bpf, L2 vs L3, and netkit-bpf vs the bridge on
request/response. That is noise around zero, not an unstable effect.

### Predictions, recorded before the run

| Prediction | Holds? | Measured |
|---|---|---|
| `netkit-*-bpf` beats `netkit-*` on every metric | ✅ | +13–16 % TCP/RR, +55 % pps, +28–29 % CRR |
| `netkit-l3-bpf` at least matches `linux-bridge` on every metric | ✅ | ahead on TCP and pps; level on RR and CRR |
| L2 trails L3 under BPF by low single digits on 64 B | ✅ | −0.7 % |
| L2 costs nothing measurable on bulk TCP | ✅ | −0.4 %, not significant |
| `netkit-l2-bpf` ≈ `veth-bpf` container to container | ❌ | equal on RR/CRR; veth ahead 5.4 % on pps and 1.5 % on TCP |

## Analysis

**The routed-path cost is gone, and the bridge is behind.** Converting the
saturated sender's packet rate to per-packet cost:

| Path | kpps | µs per 64 B packet |
|---|---|---|
| host routing (`netkit-l3`) | 421 | 2.38 |
| Linux bridge | 607 | 1.65 |
| **netkit + BPF (`netkit-l3-bpf`)** | 654 | 1.53 |
| veth + BPF | 686 | 1.46 |

BPF removes 0.85 µs per packet: one of the two backlog passes, the FIB lookup,
the netfilter hooks and neighbour output. That is more than the 0.73 µs the
routed path lost to the bridge in experiment 01, so the bpf datapath ends up
0.12 µs per packet *faster* than the bridge, with no bridge device and none of
netfilter on the container-to-container path. For TCP the gap to the bridge is
smaller (+1.6 %), because the per-packet saving is spread over 64 KB segments.

**L2 is nearly free.** The MAC rewrite is one 12-byte store per packet. It
shows only at 64 B, as 654 → 650 kpps, about 9 ns per packet, and disappears
in everything else.

**Why veth keeps up — and edges ahead.** By backlog count the two devices tie
container to container: netkit queues once at the destination,
veth once at the source. What differs is the rest of the work per packet. The
netkit arm transmits twice — the source's `netkit_xmit()`, then
`bpf_redirect()` → `dev_queue_xmit()` → the destination's `netkit_xmit()` —
scrubbing the skb each time. The veth arm transmits once and then re-enters
the receive loop in the destination namespace (`bpf_redirect_peer`'s "another
round"), which is cheaper. That fits a small per-packet gap, visible at 64 B,
diluted in TCP, and invisible in request/response, where wake-ups dominate.
**This is a hypothesis.** A `perf` profile of the two bpf arms would confirm
or refute it, and is the next step before the paper says it.

**What this means for the netkit story.** On this host, with a veth baseline
that also uses BPF and `bpf_redirect_peer`, netkit does not win container to
container. The netkit paper's container-to-container gains were measured
against Cilium's veth mode, whose datapath is not the same as this veth arm;
this experiment doesn't reproduce that comparison and shouldn't be read as
contradicting it. What netkit still offers here:

- **The wire paths.** Container → wire is zero backlog passes for netkit
  against one for veth. That is where a device-level difference should
  appear; experiments 03 and 04 measure it.
- **Program placement and control.** Only the host can attach programs to a
  netkit pair; a container can attach tc programs to its own veth end. For a
  multi-tenant host that is a real property, but not a performance one.

## Limitations

- **Narrow scope.** One hop, one host, one flow; no wire traffic (see
  experiments 03 and 04).
- **CPU governor.** Left at `schedutil` on the shared testbed. Throughput and
  packet-rate intervals are tight (±0.3–0.7 %); TCP_RR's are wider (±2–3 %),
  which is why the request/response comparisons above don't separate.
- **UDP delivered rate is receiver-bound.** Every arm loses about half at the
  single-threaded iperf3 server, so arms are compared on the offered rate.
- **The veth explanation is unverified.** See Analysis.
- **Policy is absent on the bpf path.** Container-to-container traffic
  bypasses netfilter, while the host-routing arms pay for Docker's rule set and
  conntrack. That is part of what's being measured, but a production datapath
  would add policy back, at some cost.

## Data

- Raw results: `../results/phase2-bpf-forwarding-{1,2}/<arm>/` holds the iperf3
  JSON, netperf CSV, `fastpath_r<N>.json`, the CNI result and a
  `datapath.txt` snapshot for each repetition. Each run's `env.txt` records
  the host state, including the hashes of the plugin, BPF object and
  `nk-attach` binary.
- Aggregates: `../summaries/phase2-bpf-forwarding-summary.{csv,md}`, written
  by the notebook.
- Per-run tables, all p-values, the 2 × 2 for every metric, the fast-path
  verification and the prediction check are in the notebook.
