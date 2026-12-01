# Report 05 — The Cost of the Extension Point

| | |
|---|---|
| Guide | [`05_extension-cost.md`](https://github.com/5G-PEX/netkit_cni_performance_analysis/blob/main/experiments/05_extension-cost.md) |
| Analysis | [`analysis/05_extension_cost.ipynb`](https://github.com/5G-PEX/netkit_cni_performance_analysis/blob/main/experiments/analysis/05_extension_cost.ipynb) |
| Runs | `../results/extension-cost-1`, `../results/extension-cost-2`: 2026-09-26, 5 repetitions per arm each, both benchmark cores power-pinned (4.1 GHz, C6 off). Profile: `../results/extension-cost-profile-1` (2026-09-26, 3 repetitions on 5 arms, guide Step 9) |
| Host | 2 × Xeon Silver 4509Y, kernel 6.11 (spectre_v2: enhanced IBRS); client on CPU 4, server on CPU 2 |
| CNI | `netkit-simple-cni` with the extension interface (ABI 1), uncommitted working tree of 2026-09-26 |

## Summary

This measures what `netkit-simple-cni`'s extension point costs. An extension
is a BPF program linked in front of the base datapath on a container's pair.
Costs are hardware-counted cycles and instructions on the sending core, which
runs the extensions, the base program, the redirect and the receive softirq.
They are divided by the packets the base datapath redirected in the same
window.

- **An empty extension costs about 90–120 cycles per packet (22–29 ns).**
  Adding one `nk_null` (a program that only returns `NEXT`) raises a 64 B
  container-to-container packet from 6,074 to 6,192 cycles: +118 ± 33, or
  +1.9 %. Fitting 0, 1, 2, 4 and 8 programs gives **87 ± 4 cycles (21 ns)
  per program**, r² = 0.975. Both runs give the same slope (86.7 and 87.3).
- **The cost is linear, and it is a mispredicted indirect call.** Eight empty
  programs add 711 cycles (+11.7 %) and cut 64 B throughput by 10.6 %. A
  hardware-counter profile shows what each added program brings per packet:
  **exactly one more indirect branch, and one more mispredicted indirect
  branch**, plus about 42 instructions. bpf_mprog calls every program on a
  hook from the same indirect call site, and when its targets vary, the CPU
  mispredicts it. The recovery (front-end re-steers, wrong-path fetch, wasted
  slots) is most of the ~83 cycles. Instruction-cache footprint is not a
  factor: instructions missing L1I don't increase.
- **A real policy extension costs 7.4 % at 64 B.** `nk_isolate` does two
  lookups in the base maps and two in its own, then passes the packet on. It
  costs 451 ± 37 cycles (110 ns) and 833 instructions per packet. That is
  about 330 cycles beyond the empty call. Its pass counter matched the base
  datapath's redirects exactly in every repetition, so it ran on every packet
  and dropped none.
- **Bulk TCP and latency barely notice.** One empty extension costs 0.6 % of
  single-stream TCP throughput, eight cost 2.5 %, and `nk_isolate` 1.5 %.
  Per-packet cost is spread over 64 KB GSO segments. TCP_RR throughput and p99
  latency show no significant difference in any arm (±1 %, all p > 0.3):
  20–110 ns disappear in a 20 µs round trip.
- **tcx costs the same as netkit.** One `nk_null` on a veth pair's tcx ingress
  adds 105 ± 25 cycles (+1.8 %), within noise of netkit's 118 ± 33. Both hooks
  are bpf_mprog.
- **The prediction was optimistic.** "Tens of cycles, under 1 %" was wrong by
  about 3×. At 64 B line rate one empty program is a measurable 1.9 %. That is
  the number an extension author starts from.

## What was measured

Eight arms, each two namespaces attached by the CNI's chain: `netkit-simple-cni`
with `"datapath": "bpf"`, then `netkit-ext` with the arm's extensions.

| Arm | Programs on the client's hook |
|---|---|
| `netkit-base` | `nk_peer` |
| `netkit-null{1,2,4,8}` | 1, 2, 4, 8 × `nk_null`, then `nk_peer` |
| `netkit-isolate` | `nk_isolate` (both containers in group 1), then `nk_peer` |
| `veth-base` / `veth-null1` | [`nk_null`,] `nk_ingress` on tcx ingress |

The eight `nk_null`s are independent programs: the guide writes manifests
`nk_null2` … `nk_null8` that name the same object, and the loader pins and
links each one separately. Each arm ran three 10 s tests per repetition:
64 B UDP at unlimited rate, single-stream TCP, and TCP_RR. The first two
carried a `perf stat` probe over the middle 6 s.

### Validating the measurement

- **Order on the hook.** Before any traffic, `verify-arms` checked that each
  client hook held exactly the arm's extensions followed by the base program
  (e.g. nine program ids on `netkit-null8`, the base last).
- **Path.** Every one of the 80 repetitions took the fast path: host IP
  forwarding stayed at 0, and the base datapath redirected 3.6–4.2 M packets
  per window.
- **Saturation.** The client core counted 4.10 G cycles per second in every
  repetition: it was busy the whole window. So cycles per packet is its real
  cost, and 64 B throughput follows it: 8 × `nk_null` adds 11.7 % cycles and
  loses 10.6 % pps, and 1 / 1.117 = −10.5 %.
- **The extension ran.** In `netkit-isolate`, `nk_isolate`'s pass counter ÷
  the base's redirects = 1.000.

## Results

Pooled over both runs (10 repetitions per arm), mean ± 95 % CI:

| Arm | cycles/pkt | instr/pkt | 64 B kpps | TCP Gb/s | TCP cycles/KB | TCP_RR tr/s | RR p99 µs |
|---|---|---|---|---|---|---|---|
| `netkit-base` | 6,074 ± 29 | 11,792 ± 9 | 671 ± 3 | 59.29 ± 0.18 | 553 ± 2 | 49,827 ± 1,064 | 29.9 ± 0.5 |
| `netkit-null1` | 6,192 ± 16 | 11,839 ± 6 | 658 ± 2 | 58.96 ± 0.18 | 556 ± 2 | 49,430 ± 437 | 29.8 ± 0.6 |
| `netkit-null2` | 6,307 ± 17 | 11,889 ± 14 | 646 ± 2 | 58.73 ± 0.14 | 558 ± 1 | 49,696 ± 776 | 29.8 ± 0.3 |
| `netkit-null4` | 6,464 ± 37 | 11,978 ± 10 | 631 ± 3 | 58.45 ± 0.09 | 561 ± 1 | 49,051 ± 541 | 29.8 ± 0.5 |
| `netkit-null8` | 6,785 ± 21 | 12,140 ± 6 | 600 ± 2 | 57.82 ± 0.14 | 567 ± 1 | 49,663 ± 1,429 | 29.8 ± 0.6 |
| `netkit-isolate` | 6,525 ± 22 | 12,625 ± 9 | 625 ± 2 | 58.38 ± 0.19 | 561 ± 2 | 49,597 ± 1,171 | 30.1 ± 0.5 |
| `veth-base` | 5,895 ± 22 | 11,396 ± 8 | 691 ± 3 | 59.87 ± 0.36 | 548 ± 3 | 50,118 ± 1,028 | 30.0 ± 0.5 |
| `veth-null1` | 6,000 ± 12 | 11,439 ± 9 | 679 ± 1 | 59.71 ± 0.20 | 549 ± 2 | 49,614 ± 903 | 30.1 ± 0.7 |

### The per-program cost

| Empty programs | cycles/pkt | extra over base | extra per program |
|---|---|---|---|
| 0 | 6,074 | — | — |
| 1 | 6,192 | 118 | 118 |
| 2 | 6,307 | 232 | 116 |
| 4 | 6,464 | 390 | 98 |
| 8 | 6,785 | 711 | 89 |

Least squares over all 50 repetitions: **87.0 ± 4.0 cycles** and **43.3 ± 1.4
instructions** per program (intercept 6,104 cycles; r² 0.975 and 0.987).

### Designed comparisons

Welch's t-test, ✓ p < 0.05:

| Comparison | cycles/pkt | instr/pkt | 64 B pps | TCP Gb/s | TCP_RR |
|---|---|---|---|---|---|
| `netkit-null1` vs `netkit-base` | +1.9 % ✓ | +0.4 % ✓ | −2.0 % ✓ | −0.6 % ✓ | n.s. |
| `netkit-null8` vs `netkit-base` | +11.7 % ✓ | +3.0 % ✓ | −10.6 % ✓ | −2.5 % ✓ | n.s. |
| `netkit-isolate` vs `netkit-base` | +7.4 % ✓ | +7.1 % ✓ | −6.9 % ✓ | −1.5 % ✓ | n.s. |
| `netkit-isolate` vs `netkit-null1` | +5.4 % ✓ | +6.6 % ✓ | −5.1 % ✓ | −1.0 % ✓ | n.s. |
| `veth-null1` vs `veth-base` | +1.8 % ✓ | +0.4 % ✓ | −1.8 % ✓ | n.s. | n.s. |
| `veth-base` vs `netkit-base` | −2.9 % ✓ | −3.4 % ✓ | +3.0 % ✓ | +1.0 % ✓ | n.s. |

### Predictions, recorded before the run

| Prediction | Outcome |
|---|---|
| An empty program costs tens of cycles, < 1 % at 64 B | **Wrong by ~3×**: 87–118 cycles, 1.9 % |
| Cost is linear in the number of programs | **Held**: r² 0.975; the first program costs somewhat more than later ones (118 vs 89 per program at 8), within the first arm's wider CI |
| `nk_isolate` costs 100–250 cycles, low single-digit % | **Under by ~2×**: 451 cycles, 7.4 % |
| TCP bulk and TCP_RR don't move measurably | **Half right**: TCP_RR doesn't move; bulk TCP moves 0.6–2.5 %, small but significant |
| veth (tcx) behaves the same | **Held**: 105 vs 118 cycles |

### Where the cycles go (profile)

Per packet, on the sending core, with the 64 B stream running (3 repetitions
per arm; hardware counters, top-down metrics and `perf record`, each
normalised by the redirects in its window):

| Per packet | `netkit-base` | `netkit-null1` | `netkit-null8` | per program, (null8 − base) ÷ 8 | `veth-null1` − `veth-base` |
|---|---|---|---|---|---|
| cycles | 6,117 | 6,204 | 6,778 | **+82.6** | +138 |
| instructions | 11,817 | 11,860 | 12,153 | +42.0 | +64.7 |
| indirect branches | 25.6 | 26.6 | 33.6 | **+1.00** | +1.06 |
| indirect branches mispredicted | 6.9 | 7.9 | 15.2 | **+1.03** | +0.94 |
| front-end re-steer cycles | 145 | 169 | 348 | +25.4 | +25.5 |
| instruction-cache stall cycles | 148 | 161 | 265 | +14.6 | +19.6 |
| instructions that missed L1I | 511 | 482 | 474 | −4.6 | −27.9 |
| top-down: bad speculation (cycles) | 147 | 174 | 316 | +21.2 | +19.5 |
| top-down: fetch latency (cycles) | 909 | 943 | 1,125 | +27.0 | +38.0 |
| top-down: back-end bound (cycles) | 1,568 | 1,588 | 1,724 | +19.5 | +61.9 |
| top-down: retiring (cycles) | 2,165 | 2,171 | 2,225 | +7.5 | +18.8 |
| samples in the `nk_null` programs (cycles) | 0 | 21 | 333 | +41.7 | +24.2 |
| samples in `netkit_xmit` (cycles) | 154 | 170 | 277 | +15.4 | — |

The profile's shorter windows are noisier than the main runs (its
`veth-null1` step is +138 cycles against the main runs' 105 ± 25), but the
counts that identify the mechanism are exact: one indirect branch and about
one indirect misprediction per program, on both hooks.

### Run to run

Relative to its base, each arm's cycles per packet agreed across runs within
0.3 points, except `netkit-null2` and `netkit-null4`, which agreed within
1.3 and 1.0 points. The per-program slope was 86.7 cycles in run 1 and 87.3 in
run 2.

## Analysis

**Where an empty program's cycles go.** An empty program is two instructions
of BPF, and the ~42 instructions it adds per packet (bpf_mprog's loop step,
the call, the JITed prologue and return, the return-code check) would take
about 10 cycles to retire. The other ~70 cycles come from one event: the call
into the program is **mispredicted on essentially every packet**. netkit (in
`netkit_xmit`) and tcx run a hook's programs in a loop that calls each one
through the same indirect call site. With one program the site always jumps
to the same target and is predicted. With extensions it jumps to a different
target on each iteration, and this CPU's indirect predictor gets one of them
wrong per added program (+1.03 mispredictions per program). The consequences
show up exactly where a misprediction puts them. Front-end re-steer cycles
grow by 25 per program, top-down bad speculation by 21 and fetch latency by
27, and the recovery gets charged to the mispredicted target: 42 cycles per
program sampled at the entry of `nk_null` itself. Instruction-cache footprint
isn't the cause. Instructions that missed L1I don't increase; the extra
instruction-cache stall cycles are fetches down the wrong path, which never
retire. tcx shows the same signature (+1.06 indirect branches, +0.94
mispredictions per program).

Why the predictor doesn't learn the pattern (each packet calls the same
targets in the same order) isn't settled here. The testbed runs the
branch-history-injection mitigation (`BHI_DIS_S`) and enhanced IBRS, both of
which restrict what the indirect predictor may use in the kernel. A
`mitigations=off` comparison would show how much of the cost is the
mitigation and how much the predictor itself. Either way, the number to
design against on this platform is **~80–90 cycles (about 20 ns) per program
per packet, independent of what the program does**.

**What this means for extension design.** At 64 B and a saturated core, one
program is 2 % and a lookup-heavy policy 7 %. Since the cost is the
mispredicted indirect call per attached program, the fixes are the ones that
remove attached programs or turn the call into a direct one:

- **Combine functions into one program** (BPF-to-BPF calls are direct calls)
  rather than attaching a chain of small ones. Chains of extensions should be
  short.
- **Tail calls help only with constant indices.** A tail call through a
  program array with a constant key is compiled by the x86 JIT into a direct
  jump that is patched when the map changes. A variable index stays an
  indirect jump and would likely pay the same misprediction.
- **In the kernel, a dispatcher would remove the cost for everyone.** XDP
  already avoids indirect calls to its program through the BPF dispatcher, a
  patched trampoline of direct calls. tcx and netkit call their programs
  indirectly. A dispatcher for bpf_mprog hooks is a concrete kernel-side
  improvement this measurement motivates.

For bulk TCP, where the cost is paid per GSO segment, a program costs about
0.3 % and the question mostly goes away.

**nk_isolate.** Beyond the empty call it adds 790 instructions and about 330
cycles for four hash-map lookups (`nk_ifindex`, `nk_endpoints`, and two in
`nk_iso_groups`) and a per-CPU counter update. Its IPC (2.4) is higher than
the call's, because this is straight-line work on warm maps. Replacing the
two group lookups with a group id kept in the endpoint would roughly halve it.
That is the kind of trade the stable ABI now makes possible to discuss per
extension.

**The device.** Without extensions, veth + BPF is 2.9 % cheaper than netkit
+ BPF container to container on this path. This agrees with experiment 02,
where veth was about 5 % ahead in 64 B pps container to container, and
experiment 03/04 showed the reverse toward the wire. Adding an extension
costs the same on both devices, so extensions don't change which device wins
where.

## Limitations

- **One CPU model, one mitigation setting.** The per-program cost is a
  mispredicted indirect call, so it depends on the CPU's indirect predictor
  and on the kernel's branch-prediction mitigations. It will differ on other
  microarchitectures and with `mitigations=off`, which wasn't tested (it
  needs a reboot of the shared testbed).
- **The profile's windows are short** (5 s per measurement, 3 repetitions),
  so its cycle counts are noisier than the main runs. Its branch and
  misprediction counts, which identify the mechanism, are exact per
  program on both hooks.
- **Tail-call and dispatcher advice is reasoned from the mechanism**, not
  measured: no arm used tail calls.
- **The server core is also saturated.** The iperf3 server spins on a
  never-empty socket, so its cycles per packet is just clock ÷ pps and carries
  no cost information. The client core is the bottleneck: throughput tracks
  its cost exactly.
- **Worst case.** 64 B at saturation maximises the relative cost. Relative
  overheads at realistic packet sizes are closer to the TCP numbers.
- **Egress hook only.** Extensions run on the sender's hook. Nothing here
  measures extensions on the uplink (not supported) or on a receive-side hook.
- **Container to container on one host.** The wire paths of experiments 03/04
  have a different base cost, so the same absolute cycles are a different
  percentage there.

## Data

- Raw runs: `../results/extension-cost-1/`, `../results/extension-cost-2/`, with
  `env.txt`, per-arm `datapath.txt`, iperf3 JSON, netperf CSV, perf CSV and
  `probe_*.json` per test and repetition.
- Profile: `../results/extension-cost-profile-1/<arm>/profile/`, with the
  counter CSVs (`ev1`, `ev2`), top-down CSVs, `perf report` symbol tables and
  per-window packet counts (the `perf.data` files are not kept).
- Summary: `../summaries/extension-cost-summary.{csv,md}`.
