# Report 04 — Phase-2 Receive-Side Cost

| | |
|---|---|
| Guide | [`04_phase2-wire-rxcost.md`](https://github.com/5G-PEX/netkit_cni_performance_analysis/blob/main/experiments/04_phase2-wire-rxcost.md) |
| Analysis | [`analysis/04_phase2_wire_rxcost.ipynb`](https://github.com/5G-PEX/netkit_cni_performance_analysis/blob/main/experiments/analysis/04_phase2_wire_rxcost.ipynb) |
| Runs | `../results/phase2-wire-rxcost-1`, `../results/phase2-wire-rxcost-2` — 2026-09-26, 5 repetitions per arm each, benchmark cores power-pinned (4.1 GHz, C6 off) |
| Host | 2 × Xeon Silver 4509Y, kernel 6.11; mlx5 `ens2f0np0` ↔ `ens2f1np1`, 25 GbE DAC; container tools on CPU 4, uplink IRQs on CPU 6 |

## Summary

This closes the question experiment 03 left open: what it costs, per packet,
to receive from the wire into a container. Costs are hardware-counted cycles
and instructions on the core doing the work, divided by packets counted at
the NIC over the same window.

- **netkit and veth cost the same to receive into.** On the uplink's IRQ core,
  receiving a 64 B packet into a container costs **2,663 cycles with netkit
  and 2,682 with veth** (−0.7 %, not significant). Both are delivered by
  `bpf_redirect_peer` from the NIC's tc ingress, so they should tie, and they
  do. The one difference is in instructions (−1.6 %, about 90 per packet):
  netkit in L3 mode skips the MAC rewrite, and netkit in L2 mode ties veth
  exactly.
- **Leaving out the peer redirect costs 8 %.** veth without it costs 2,898
  cycles and 6,416 instructions per packet against 2,682 and 5,865: +216
  cycles (about 53 ns) and +551 instructions, for one extra queue pass on the
  receive core.
- **Receiving into a bpf container is 15 % cheaper than receiving into a host
  process.** `host-bare` costs 3,128 cycles and 6,710 instructions. The
  container namespace has no netfilter rules or conntrack; the host namespace
  carries Docker's.
- **Host routing costs 70 % more than BPF on receive.** netkit on host routing
  costs 4,517 cycles and 10,519 instructions per packet, 1,854 cycles (about
  450 ns) more than netkit + BPF; the Linux bridge 4,875. The extra queue pass
  accounts for only about 216 of those cycles. The rest is the host IP stack:
  FIB lookup, netfilter hooks and conntrack, neighbour output.
- **Sending confirms experiment 03 by a second method.** On the container's
  core, netkit + BPF sends a 64 B packet for 5,184 cycles and 9,106
  instructions against veth + BPF's 5,701 and 10,212: −9.1 % cycles and
  −1,106 instructions. It is within 196 cycles (3.9 %) of a host process.
- **The kernel's time accounting was the problem, not the datapath.** The
  uplink IRQ core really runs at about 57 % of its cycles on the bpf arms
  (2.35 G of 4.1 G cycles per second). `/proc/stat` reported 1–3 % for the same
  workload in experiment 03. On the host-routing arms, where the core is
  saturated, both methods agree.

## What was measured

The eight arms of experiment 03 — netkit L3/L2 and veth with the bpf datapath,
veth without the peer redirect, netkit and veth on host routing, a Linux
bridge, and `host-bare` with no container — each ran four 10 s tests:

- 64 B UDP and TCP from the remote into the container;
- 64 B UDP and TCP from the container out to the remote.

During the middle 6 s of each test, `perf stat` counted cycles and
instructions on the container's core and on the uplink's IRQ core, and the
NIC's packet and byte counters were read at the start and end of the same
window.

### Validating the measurement

- **The counter is honest where the answer is known.** On the host-routing
  arms the IRQ core is saturated, and perf counts 3.96–3.99 G cycles per
  second against a 4.1 GHz clock.
- **Spinning isn't inflating it.** In the validation spike, disabling the
  `POLL` idle state, which spins and counts cycles, changed nothing.
- **Load is equal across arms.** Every arm except the bridge received about
  880 kpps (the remote sender's limit). Per-packet costs are compared at the
  same packet rate.
- **Paths.** In all 80 repetitions, every bpf arm showed uplink redirects and
  no host forwarding, every host-routing arm the reverse, and `host-bare`
  neither.

## Results

Pooled, n = 10 per arm, mean ± 95 % CI.

| Metric | netkit-l3-bpf | netkit-l2-bpf | veth-bpf | veth-bpf-nopeer | netkit-l3 | veth-routed | linux-bridge | host-bare |
|---|---|---|---|---|---|---|---|---|
| **Receive (IRQ core), 64 B** | | | | | | | | |
| cycles / packet | **2,663 ± 34** | 2,684 ± 22 | 2,682 ± 26 | 2,898 ± 26 | 4,517 ± 35 | 4,530 ± 19 | 4,875 ± 30 | 3,128 ± 21 |
| instructions / packet | **5,773 ± 8** | 5,861 ± 5 | 5,865 ± 6 | 6,416 ± 9 | 10,519 ± 4 | 10,663 ± 10 | 11,328 ± 18 | 6,710 ± 4 |
| ns / packet at 4.1 GHz | 650 | 655 | 654 | 707 | 1,102 | 1,105 | 1,189 | 763 |
| socket-read side (container core), cycles / packet | 3,796 | 3,771 | 3,779 | 3,867 | 3,756 | 3,749 | 3,740 | 3,742 |
| **Send (container core), 64 B** | | | | | | | | |
| cycles / packet | 5,184 ± 51 | 5,192 ± 49 | 5,701 ± 15 | 5,698 ± 16 | 7,641 ± 18 | 7,672 ± 12 | 8,162 ± 31 | **4,988 ± 35** |
| instructions / packet | 9,106 ± 3 | 9,104 ± 4 | 10,212 ± 2 | 10,210 ± 4 | 14,511 ± 4 | 14,626 ± 4 | 15,171 ± 5 | **8,241 ± 1** |
| **TCP** | | | | | | | | |
| receive, IRQ core kcycles / MB | 562 ± 35 | 579 ± 34 | 586 ± 46 | 598 ± 48 | 661 ± 52 | 621 ± 5 | 662 ± 51 | 579 ± 34 |
| send, container core kcycles / MB | 299 ± 2 | 299 ± 2 | 299 ± 2 | 300 ± 2 | 323 ± 4 | 321 ± 2 | 325 ± 4 | **296 ± 3** |

### Designed comparisons

Change in A relative to B; ✓ = Welch's t-test, p < 0.05. Negative = cheaper.

| A vs B | Isolates | receive cycles | receive instr | send cycles | send instr |
|---|---|---|---|---|---|
| netkit-l3-bpf vs veth-bpf | the device | −0.7 % | −1.6 % ✓ | **−9.1 % ✓** | **−10.8 % ✓** |
| netkit-l2-bpf vs veth-bpf | the device, both L2 | +0.1 % | −0.1 % | **−8.9 % ✓** | **−10.9 % ✓** |
| veth-bpf vs veth-bpf-nopeer | the peer redirect | **−7.4 % ✓** | **−8.6 % ✓** | +0.1 % | +0.0 % |
| netkit-l3-bpf vs veth-bpf-nopeer | the paper's comparison, analogue | **−8.1 % ✓** | **−10.0 % ✓** | **−9.0 % ✓** | **−10.8 % ✓** |
| netkit-l2-bpf vs netkit-l3-bpf | L2 vs L3 | +0.8 % | +1.5 % ✓ | +0.2 % | −0.0 % |
| netkit-l3-bpf vs netkit-l3 | BPF, netkit | **−41.0 % ✓** | **−45.1 % ✓** | **−32.2 % ✓** | **−37.2 % ✓** |
| veth-bpf vs veth-routed | BPF, veth | **−40.8 % ✓** | **−45.0 % ✓** | **−25.7 % ✓** | **−30.2 % ✓** |
| netkit-l3-bpf vs linux-bridge | against the bridge | **−45.4 % ✓** | **−49.0 % ✓** | **−36.5 % ✓** | **−40.0 % ✓** |
| netkit-l3-bpf vs host-bare | against no container | **−14.8 % ✓** | **−14.0 % ✓** | +3.9 % ✓ | +10.5 % ✓ |

### Predictions, recorded before the run

Informed by the five-arm validation spike, and confirmed at n = 10:

| Prediction | Holds? | Measured |
|---|---|---|
| wire → container: netkit-bpf ≈ veth-bpf | ✅ | cycles −0.7 % (n.s.); instructions −1.6 %, the L3 MAC rewrite |
| veth-bpf-nopeer costs more than veth-bpf on the receive core | ✅ | +8.0 % cycles, +551 instructions |
| every bpf arm < host-bare on receive | ✅ | −14 to −15 % (nopeer −7 %) |
| host-bare < every host-routing arm on receive | ✅ | host routing +44 to +45 %, bridge +56 % |
| container → wire: netkit-bpf < veth-bpf on the sending core | ✅ | −9.1 % cycles |

### Run to run

Instruction counts reproduce to within ±10 per packet between runs, and cycle
counts to within ±1–2 %. Ten of 63 designed comparisons change sign between
the two runs. All ten are between arms that don't differ significantly: TCP
per-MB costs, where copying dominates and the datapath's share is small, and
netkit-l2-bpf against veth-bpf on receive.

## Analysis

**Where a received packet's cycles go.** Taking netkit + BPF as the floor, per
64 B packet on the receive core:

| Path | cycles | over netkit + BPF | what the extra is |
|---|---|---|---|
| netkit + BPF, L3 | 2,663 | — | driver, tc ingress, `nk_ingress`, `bpf_redirect_peer`, the container's IP/UDP receive |
| veth + BPF | 2,682 | +19 (n.s.) | the L2 MAC rewrite (+90 instructions) |
| veth + BPF, no peer redirect | 2,898 | +235 | one extra queue pass: transmit into the veth, `__netif_rx`, `process_backlog` |
| host process (`host-bare`) | 3,128 | +465 | the host namespace's netfilter hooks and conntrack (Docker's rule set) |
| host routing | 4,517 | +1,854 | the host IP layer: FIB lookup, PREROUTING/FORWARD/POSTROUTING, conntrack, neighbour output, and the queue pass |
| Linux bridge | 4,875 | +2,212 | as host routing, plus the bridge |

So a queue pass costs about 216–235 cycles, about 55 ns. That's real and
measurable, and `bpf_redirect_peer` removes it. But it's about an eighth of
what host routing adds. That reconciles experiments 01–03:

- the netkit device on its own changed nothing (experiment 01);
- veth + BPF kept up with netkit (experiment 02);
- the peer redirect showed up in request/response latency (experiment 03).

The big cost is the host stack, and BPF removes it whichever device carries
the packet.

**The device-level picture, complete.** Across experiments 02–04, with both
devices on the BPF datapath:

| Path | Winner | Size | Why |
|---|---|---|---|
| container → container | veth | ~5 % pps (exp. 02) | netkit transmits twice per packet; veth transmits once and re-enters the receive loop |
| container → wire | **netkit** | **~9 % cycles, 1,100 instructions** (exp. 03, 04) | veth's queue pass on the host side comes before its program |
| wire → container | tie | — (exp. 04) | both delivered by `bpf_redirect_peer` from the NIC |
| round trip to the wire | tie | — (exp. 03) | one direction each way |

The container → container explanation is still the unverified hypothesis
from report 02.

**Parity with the host, now on both sides.** Sending, a netkit container costs
3.9 % more cycles per packet than a host process: about 200 cycles, 50 ns.
Receiving, it costs 15 % *less*, because the container namespace skips the
host namespace's netfilter state. The namespace boundary itself costs almost
nothing once BPF carries the packet. What costs is whatever sits in the
namespace the packet passes through.

**Against the paper.** netkit + BPF against veth + BPF without the peer
redirect, the analogue of the paper's Cilium veth baseline:

| Direction | Difference |
|---|---|
| receive | −8.1 % cycles, −10.0 % instructions |
| send | −9.0 % cycles, −10.8 % instructions |

Both significant. Per-packet costs are 8–11 % lower in both directions, which
fits experiment 03's +4.9 % TCP_RR and +8.6 % TCP_CRR. It's the same
direction as the paper's +37 % and +26 %, and consistent with the smaller
size seen here.

**TCP.** Per megabyte, BPF saves 7 % sending and up to 15 % receiving against
host routing. That's smaller than per packet, because TCP moves 64 KB
segments with GSO/GRO and the copy dominates. The device differences on TCP
aren't significant.

## Limitations

- **One clock.** Costs were measured at 4.1 GHz with C6 off. Cycles and
  instructions should transfer to other clocks; nanoseconds won't directly.
- **The sender caps receive load at about 880 kpps.** Costs are per packet at
  that rate, not at the receive path's own maximum. Batching effects at higher
  load could shift them slightly, most likely downwards for every arm.
- **The `host-bare` receive comparison depends on this host's netfilter
  state** (Docker's rules, active conntrack). On a host without them the gap
  would narrow.
- **The socket-read side** (the container core's cycles during `udp_in`) is
  essentially the same for every arm, 3,740–3,870 cycles, and is not a
  datapath cost. The 2 % higher figure for veth-bpf-nopeer is small and
  unexplained.
- **The remote is a namespace on the same host**, on its own cores, as in
  experiment 03.

## Data

- **Raw results:** `../results/phase2-wire-rxcost-{1,2}/<arm>/` holds, per test,
  the iperf3 JSON, the raw `perf_<test>_r<N>.csv`, and
  `probe_<test>_r<N>.json` (perf counts per core, NIC counts over the window,
  forwarding and BPF counters). Each run's `env.txt` records the NIC, the
  cores and the power settings.
- **Aggregates:** `../summaries/phase2-wire-rxcost-summary.{csv,md}`.
- **Notebook:** per-run tables, all p-values, the cycle breakdown, the path
  verification and the prediction check.
