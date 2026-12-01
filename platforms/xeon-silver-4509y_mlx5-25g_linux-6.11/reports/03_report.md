# Report 03 — Phase-2 Wire Paths

| | |
|---|---|
| Guide | [`03_phase2-wire.md`](https://github.com/5G-PEX/netkit_cni_performance_analysis/blob/main/experiments/03_phase2-wire.md) |
| Analysis | [`analysis/03_phase2_wire.ipynb`](https://github.com/5G-PEX/netkit_cni_performance_analysis/blob/main/experiments/analysis/03_phase2_wire.ipynb) |
| Runs | **primary:** `../results/phase2-wire-pinned-{1,2}` (the four benchmark cores at the `performance` governor, C6 off); **power comparison:** `../results/phase2-wire-{1,2}` (default power management). 2026-09-25/26, 5 repetitions per arm per run |
| Host | 2 × Xeon Silver 4509Y, kernel 6.11; mlx5 `ens2f0np0` ↔ `ens2f1np1`, 25 GbE DAC; container tools on CPU 4, remote tools on CPU 2, uplink IRQs on CPU 6, remote IRQs on CPU 1 |

## Summary

- **Container → wire, netkit beats veth by 10 %.** With both on the BPF
  datapath, netkit sends **770 kpps of 64 B packets against veth's 697**
  (+10.4 %, significant), on a sending core that is 99.8 % busy in both. veth
  pays its own backlog pass on the host side before its program runs;
  netkit's program runs in the container's transmit path and goes straight to
  the NIC. This is the device-level difference the plan predicted, and the
  path where the netkit paper says it should appear.
- **A container on the BPF datapath is nearly as fast as a host process.**
  netkit + BPF is within 4.1 % of `host-bare` sending 64 B packets, and level
  with it on TCP_RR (+0.9 %) and TCP_CRR (+4.9 %, not significant). That is the
  netkit paper's parity claim, holding across a real wire.
- **Wire → container can't separate the arms by throughput on this rig.**
  Every arm except the Linux bridge keeps up with the remote sender: about
  878 kpps of 64 B packets, and TCP at line rate. The bridge falls 8.6 % short.
  [Experiment 04](./04_report.md) measured the receive side with hardware
  cycle counters instead: netkit and veth tie (2,663 vs 2,682 cycles per
  packet), as predicted.
- **The peer redirect is worth 5–8 % in request/response.** veth with
  `bpf_redirect_peer` on delivery beats veth without it by +4.8 % TCP_RR and
  +8.0 % TCP_CRR (both significant), and matches netkit on both.
- **Against the paper's baseline analogue**, netkit + BPF vs veth + BPF without
  the peer redirect: +4.9 % TCP_RR, +8.6 % TCP_CRR and +10.1 % 64 B send
  rate, all significant. That is the same direction as the paper's +37 % and
  +26 %, at a third to a seventh of the size.
- **BPF against the host stack.** Container → wire, BPF sends 48 % more 64 B
  packets than host routing and 58 % more than the bridge, and single-flow TCP
  reaches line rate (23 Gbit/s against 17–18). Round trip, it is 8–12 % ahead
  on TCP_RR and TCP_CRR.
- **Power management decides whether this can be measured at all.** With the
  host's default settings (C6 with a 290 µs exit latency, `schedutil`),
  TCP_RR's coefficient of variation is 22 % and TCP_CRR's 30 %. With the four
  benchmark cores pinned, they fall to 3 % and 4 %, and TCP_RR rises by about
  50 %. Default settings also inflated the apparent effects: the paper
  analogue read +33 % on TCP_CRR unpinned against +8.6 % pinned.

## What was measured

A container on the testbed exchanges traffic with a "remote" host — a network
namespace holding the second mlx5 port — across the 25 GbE DAC. The container
is always the client; iperf3 `-R` reverses the data direction.

| Arm | Device | Datapath |
|---|---|---|
| `netkit-l3-bpf`, `netkit-l2-bpf` | netkit L3 / L2 | bpf, uplink `ens2f0np0` |
| `veth-bpf` | veth | bpf, uplink, `bpf_redirect_peer` on delivery |
| `veth-bpf-nopeer` | veth | bpf, uplink, `bpf_redirect` on delivery — the paper's Cilium veth baseline, analogue |
| `netkit-l3`, `veth-routed` | netkit L3 / veth | host routing |
| `linux-bridge` | veth | Linux bridge, host-routed to the uplink |
| `host-bare` | — | no container: the client runs in the host namespace |

Six 10 s tests per arm and run: TCP and 64 B UDP in each direction, TCP_RR and
TCP_CRR. Around each test a probe records host IP forwarding, every BPF
counter, and the four pinned cores' busy time.

### What each measurement can and can't tell

- **Container → wire is measured at a saturated core.** The sending core runs
  at 99.8 % in every arm during `udp_out`, so the offered packet rate is the
  send-path cost.
- **Wire → container is capped by the remote sender.** Its core is at 100 %,
  and every arm except the bridge keeps up with it. TCP in both directions
  hits the 25 GbE line rate for most arms. Neither separates arms that both
  keep up.
- **CPU busy time is only valid on a saturated core.** This kernel lacks
  `CONFIG_IRQ_TIME_ACCOUNTING`. With NO_HZ, softirq work on a core that goes
  idle between bursts is charged to idle. With pinned power the uplink IRQ
  core reads 1–3 % busy while delivering 880 kpps. So the receive-side CPU
  cost, and TCP CPU per Gbit/s, are not reported. Measuring them needs
  hardware cycle counters (`perf stat -e cycles`), which count only unhalted
  cycles.
- **Round-trip tests carry both directions.** They are the only evidence here
  for the wire → container half.

### Did every test take the path it claims?

Yes, in all 160 repetitions across both power modes:

- every bpf arm showed **0** host-forwarded packets on every test, and BPF
  wire sends (container → wire) and uplink redirects (wire → container) in the
  millions;
- every host-routing arm showed host forwarding in the millions and no BPF
  delivery;
- `host-bare` showed neither.

## Results

Pinned runs, n = 10 per arm, mean ± 95 % CI.

| Metric | netkit-l3-bpf | netkit-l2-bpf | veth-bpf | veth-bpf-nopeer | netkit-l3 | veth-routed | linux-bridge | host-bare |
|---|---|---|---|---|---|---|---|---|
| **Container → wire** | | | | | | | | |
| UDP 64 B offered (kpps) | 770 ± 8 | 772 ± 10 | 697 ± 2 | 699 ± 2 | 521 ± 1 | 520 ± 1 | 488 ± 2 | **803 ± 8** |
| sending core, ns / packet | 1,297 ± 14 | 1,294 ± 17 | 1,432 ± 4 | 1,429 ± 3 | 1,917 ± 4 | 1,921 ± 5 | 2,048 ± 7 | **1,244 ± 13** |
| TCP (Gbit/s) | 23.0 ± 0.7 | 23.3 ± 0.5 | **23.5 ± 0.0** | 23.5 ± 0.2 | 17.7 ± 0.4 | 17.3 ± 0.4 | 16.3 ± 0.4 | 22.6 ± 0.7 |
| **Wire → container** † | | | | | | | | |
| UDP 64 B delivered (kpps) | 880 ± 2 | 877 ± 4 | 877 ± 2 | 878 ± 4 | 879 ± 3 | 874 ± 3 | 811 ± 4 | 877 ± 2 |
| TCP (Gbit/s) | 23.1 ± 0.7 | 22.9 ± 0.7 | 22.9 ± 0.7 | 23.0 ± 0.6 | 22.7 ± 0.8 | 23.5 ± 0.0 | 22.9 ± 0.7 | 23.2 ± 0.5 |
| **Round trip** | | | | | | | | |
| TCP_RR (trans/s) | **29,080 ± 187** | 28,696 ± 726 | 29,052 ± 135 | 27,734 ± 1,147 | 26,322 ± 885 | 26,743 ± 125 | 26,023 ± 967 | 28,820 ± 409 |
| TCP_RR mean latency (µs) | **34.4 ± 0.2** | 34.9 ± 0.9 | 34.4 ± 0.2 | 36.2 ± 1.7 | 38.0 ± 1.5 | 37.4 ± 0.2 | 38.5 ± 1.6 | 34.7 ± 0.5 |
| TCP_CRR (conn/s) | **8,052 ± 454** | 7,855 ± 429 | 8,003 ± 426 | 7,413 ± 155 | 7,300 ± 256 | 7,383 ± 126 | 7,225 ± 121 | 7,673 ± 143 |

† capped by the remote sender (64 B) and the link (TCP) for every arm except
the bridge.

### Designed comparisons

Change in A relative to B; ✓ = Welch's t-test, p < 0.05.

| A vs B | Isolates | 64 B out | TCP out | TCP_RR | TCP_CRR |
|---|---|---|---|---|---|
| netkit-l3-bpf vs veth-bpf | the device | **+10.4 % ✓** | −2.3 % | +0.1 % | +0.6 % |
| netkit-l2-bpf vs veth-bpf | the device, both L2 | **+10.8 % ✓** | −0.9 % | −1.2 % | −1.9 % |
| veth-bpf vs veth-bpf-nopeer | the peer redirect | −0.2 % | +0.3 % | **+4.8 % ✓** | **+8.0 % ✓** |
| netkit-l3-bpf vs veth-bpf-nopeer | the paper's comparison, analogue | **+10.1 % ✓** | −2.0 % | **+4.9 % ✓** | **+8.6 % ✓** |
| netkit-l2-bpf vs netkit-l3-bpf | L2 vs L3 | +0.3 % | +1.5 % | −1.3 % | −2.5 % |
| netkit-l3-bpf vs netkit-l3 | BPF, netkit | **+47.8 % ✓** | **+30.3 % ✓** | **+10.5 % ✓** | **+10.3 % ✓** |
| veth-bpf vs veth-routed | BPF, veth | **+34.2 % ✓** | **+36.1 % ✓** | **+8.6 % ✓** | **+8.4 % ✓** |
| netkit-l3-bpf vs linux-bridge | against the bridge | **+57.8 % ✓** | **+40.8 % ✓** | **+11.8 % ✓** | **+11.5 % ✓** |
| netkit-l3-bpf vs host-bare | against no container | **−4.1 % ✓** | +2.0 % | +0.9 % | +4.9 % |

### Predictions, recorded before the run

| Prediction | Holds? | Measured (pinned) |
|---|---|---|
| container → wire: netkit-bpf beats veth-bpf | ✅ | +10.4 % 64 B pps |
| wire → container: netkit-bpf ≈ veth-bpf | not resolvable here; ✅ in [experiment 04](./04_report.md) | both at the remote sender's cap here; experiment 04: 2,663 vs 2,682 cycles/packet |
| wire → container: veth-bpf beats veth-bpf-nopeer | ✅ in latency | +4.8 % TCP_RR, +8.0 % TCP_CRR; throughput capped |
| container → wire: veth-bpf ≈ veth-bpf-nopeer | ✅ | −0.2 % |
| every bpf arm beats host routing | ✅ container → wire; ✅ on TCP_RR except one pair | veth-bpf-nopeer vs veth-routed on TCP_RR: +3.7 %, p = 0.08 |
| bulk TCP capped by the link | ✅ for bpf and bare | host routing is CPU-bound container → wire (17–18 Gbit/s) |
| netkit-bpf beats veth-bpf-nopeer on TCP_RR and TCP_CRR | ✅ | +4.9 %, +8.6 % |
| netkit-bpf within 10 % of host-bare on TCP_RR and TCP_CRR | ✅ | +0.9 %, +4.9 % |

## Analysis

**The device difference is where the backlog analysis put it.** netkit and
veth, both with BPF, differ by 10 % sending to the wire, and not at all on
request/response. Per packet, netkit's send path costs 1,297 ns against veth's
1,432 ns: 135 ns saved by running the program before, rather than after, a
queue pass on the host side. Taken with experiment 02, the device-level
picture on this host is:

| Path | Winner | Size |
|---|---|---|
| container → container | veth + `bpf_redirect_peer` | ~5 % pps (experiment 02) |
| container → wire | netkit | ~10 % pps |
| wire → container | tie ([experiment 04](./04_report.md)) | 2,663 vs 2,682 cycles/packet |
| request/response to the wire | tie (both with the peer redirect) | — |

Both of those gaps are smaller than what BPF forwarding buys over the host
stack in either direction: 34–58 % sending, 8–12 % round trip.

**The peer redirect shows up in latency, not in capped throughput.** Removing
it adds a queue pass on the way in. That costs 4.8 % of TCP_RR and 8 % of
TCP_CRR (about 1.8 µs per transaction), while wire → container throughput
can't show anything because every arm keeps up with the sender. The receive
side's per-packet CPU cost remains unmeasured on this kernel (see [What each
measurement can and can't tell](#what-each-measurement-can-and-cant-tell)).

**Parity with the host.** netkit + BPF is level with a process in the host
namespace on request/response, and within 4.1 % on the send path. The
remaining send-path gap is about 50 ns per packet. The namespace boundary
costs close to nothing once BPF carries the packet across it.

**L2 is still free.** netkit L2 and L3 are indistinguishable on every metric
here, as in experiment 02.

### Comparison with the netkit paper

The paper reports, between two hosts, +37 % TCP_RR and +26 % TCP_CRR for
netkit over Cilium's veth mode, and parity with process-to-process
communication.

| Paper | Here: netkit-l3-bpf vs veth-bpf-nopeer, pinned |
|---|---|
| TCP_RR +37 % | **+4.9 %** ✓ — same direction, about a seventh of the size |
| TCP_CRR +26 % | **+8.6 %** ✓ — same direction, about a third of the size |
| parity with host processes | ✓ — TCP_RR +0.9 %, TCP_CRR +4.9 % (n.s.), 64 B send −4.1 % |

The direction and the parity claim reproduce; the size doesn't. Candidate
reasons, not isolated here:

- The remote is a namespace on the same host, not a second machine.
- The baseline is an analogue, not Cilium's actual veth datapath, which does
  more per packet.
- The CPUs differ (2.6 GHz Silver vs 3.1 GHz).
- The paper's power settings aren't stated. Our unpinned runs overstated the
  same comparison severalfold (+33 % TCP_CRR), which shows how much this
  matters for request/response over a wire.

## Power management

Over the wire, a request/response transaction waits for an interrupt to wake
an idle core. On this host an idle core may be in C6, whose exit latency is
290 µs, and `schedutil` scales the clock between 0.8 and 4.1 GHz. The two
default-power runs against the two pinned runs:

| | default | pinned |
|---|---|---|
| median CV across arms, TCP_RR | 22.4 % | 2.8 % |
| median CV across arms, TCP_CRR | 29.5 % | 3.9 % |
| median CV across arms, 64 B send | 5.1 % | 0.4 % |
| TCP_RR, netkit-l3-bpf | 18,878 | 29,080 |
| TCP single flow, container → wire, netkit-l3-bpf | 14.2 Gbit/s | 23.0 Gbit/s |

The default-power runs agree with the pinned runs on direction for the saturated
container → wire metric (netkit +4.7 % over veth). Their request/response
comparisons are too noisy to use, and their throughput is latency-bound below
line rate. For latency-sensitive measurements over a NIC, pinning the
benchmark cores is not a refinement but a requirement. Experiments 01 and 02
ran on one host with saturated cores and were not affected in the same way.

## Limitations

- **The remote is a namespace on the same host**, on separate pinned cores. It
  is not a second machine as in the paper.
- **Wire → container throughput is capped** by the remote sender and the link
  for every arm except the bridge. A remote with more sender cores, or a
  second host, would be needed to load the receive side.
- **Receive-side CPU cost is unmeasured.** The kernel doesn't account IRQ
  time, and busy time is valid only on saturated cores.
- **Power pinning covers the four benchmark cores only**; the rest of the host
  kept its default settings.
- **Single flows only**, one container per arm.
- **A no-op program on the host arms.** `nk_ingress` stays on the uplink for
  every arm; for host-routing arms it is one map miss per incoming packet.

## Follow-up

The open wire → container questions are answered by
[experiment 04](./04_report.md), which measures receive-side cost per packet
with hardware cycle counters. In short:

- netkit and veth tie;
- the peer redirect saves about 216 cycles per packet;
- a bpf container receives 15 % cheaper than a host process, and 41 % cheaper
  than host routing into a container.

## Data

- **Raw results:** `../results/phase2-wire-pinned-{1,2}/` and
  `../results/phase2-wire-{1,2}/`. Per arm: iperf3 JSON, netperf CSV,
  `probe_<test>_r<N>.json` per test, and `datapath.txt`. Each run's `env.txt`
  records the NIC (driver, firmware, offloads, channels), the cores, and the
  power settings in effect.
- **Aggregates:** `../summaries/phase2-wire-pinned-summary.{csv,md}`
  (primary) and `phase2-wire-summary.{csv,md}` (default power).
- **Notebook:** per-run tables, all p-values, the direction tables, the path
  verification, the prediction check and the power comparison.
