# Report 06 — netkit-simple-cni vs Cilium on Kubernetes

| | |
|---|---|
| Guide | [`06_k8s-cilium.md`](https://github.com/5G-PEX/netkit_cni_performance_analysis/blob/main/experiments/06_k8s-cilium.md) |
| Analysis | [`analysis/06_k8s_cilium.ipynb`](https://github.com/5G-PEX/netkit_cni_performance_analysis/blob/main/experiments/analysis/06_k8s_cilium.ipynb) |
| Runs | `../results/k8s-cilium-1`, `../results/k8s-cilium-2`: 2026-09-26, each arm deployed twice per run from a wiped cluster, 3 repetitions per deployment (12 per arm), benchmark cores power-pinned |
| Host | 2 × Xeon Silver 4509Y, kernel 6.11; single-node k3s v1.36.4; client on CPU 4, server on CPU 2, Kubernetes confined to the other cores |
| CNIs | netkit-simple-cni (bpf datapath, uncommitted tree of 2026-09-26) + kube-proxy (iptables); Cilium 1.20.2 with kube-proxy replacement, native routing, BPF host routing, BPF masquerade |
| Conformance | netkit-simple-cni passes `[sig-network] … [Conformance]`: 47/47 on k3s v1.36.4 (`../results/k8s-conformance-netkit/`) |

## Summary

This compares netkit-simple-cni with Cilium on the same single-node cluster,
each deployed the way its documentation recommends for speed, on both netkit
and veth.

- **Pod to pod, netkit-simple-cni is 21 % cheaper per packet than Cilium.**
  A 64 B pod-to-pod packet costs 6,159 cycles with netkit-simple-cni on netkit
  and 7,779 with Cilium on netkit. On veth it is 5,909 against 7,395 (−20 %).
  Cilium executes about 4,400 more instructions per packet (+37 %): its
  per-packet program does policy, connection tracking and accounting. Ours
  does one lookup and a redirect.
- **That shows up everywhere pod to pod.** netkit-simple-cni is ahead by
  +31 % on 64 B pps, +12 % on single-stream TCP and **+22 % on TCP_CRR** on
  netkit, and similarly on veth. TCP_RR is +6 to +9 %, with p99 latency
  unchanged. About 4 points of the pps gap are clock rather than datapath (see
  Validating the measurement). The cycle counts are unaffected by clock.
- **Through a ClusterIP Service, Cilium wins clearly.** Cilium translates the
  service address at `connect()`/`sendmsg()`, so its service traffic costs
  exactly what pod-to-pod traffic does (±0.2 %). netkit-simple-cni sends
  service traffic through kube-proxy's iptables DNAT, its own SNAT and
  conntrack, across the host stack in both directions. That adds about 5,400
  cycles per packet (+88 %). Against Cilium's service path, ours has −12 %
  TCP_RR, −21 % TCP_CRR, −13 % TCP throughput and −30 % 64 B pps.
- **The device matters the same way in both CNIs.** On one node, pod to pod,
  netkit costs +4.2 % cycles per packet over veth with netkit-simple-cni and
  +5.2 % with Cilium. The instruction counts differ by +3.9 % in both. RR and
  CRR tie within 2 %. This independently confirms experiment 02's finding
  that veth + tcx + `bpf_redirect_peer` is slightly cheaper than netkit
  container to container on one host. It is a property of the devices, not of
  either datapath. Experiments 03/04 showed netkit's advantage is on the path
  to the wire.
- **Predictions:** pod to pod and services came out as predicted, but pod to
  pod by more than expected (21 %, not "single-digit"). The device result
  settled the open sign in veth's favour for same-node traffic.

## What was measured

Four arms, a 2 × 2 of CNI × device:

| Arm | CNI | Device | Services |
|---|---|---|---|
| `nk-netkit` | netkit-simple-cni, bpf datapath | netkit L3 | kube-proxy (iptables) + DNAT→SNAT rule |
| `nk-veth` | netkit-simple-cni, bpf datapath | veth | as above |
| `cilium-netkit` | Cilium 1.20.2 | netkit L3 | socket LB |
| `cilium-veth` | Cilium 1.20.2 | veth | socket LB |

Each deployment started from a wiped cluster and a node verified clean of
both CNIs. Two `pause` pods provided the network namespaces, with a ClusterIP
Service in front of the server pod. The host's `iperf3` and `netperf` ran in
those namespaces, pinned. Per repetition, eight 10 s tests: 64 B UDP, TCP,
TCP_RR and TCP_CRR, each pod to pod and pod to Service. The UDP and TCP tests
carried a `perf stat` probe over the middle 6 s. Packets were counted by the
client pod's eth0 transmit counter.

### Validating the measurement

- **Paths.** Pod-to-pod traffic was never IP-forwarded by the host in any arm
  or repetition. Service traffic was forwarded by the host in both
  netkit-simple-cni arms (≈3.4 M packets per UDP test) and in neither Cilium
  arm.
- **Our fast path.** netkit-simple-cni's BPF redirect counter equalled the
  client's transmitted packets (ratio 0.9992–1.0005).
- **The packet counter.** The client eth0 transmit rate matched iperf3's own
  sent rate within 0.7 % in every arm, and the server received every packet
  (delivery 1.000).
- **Saturation, and the clock.** On 64 B UDP both benchmark cores counted
  cycles at the same rate as each other in every arm, so both were busy the
  whole window. The rate differs between CNIs: 4.06–4.07 G cycles/s in the
  netkit-simple-cni arms, 3.91–3.93 G in the Cilium arms. That is the cores'
  turbo clock. With the Cilium agent and Envoy active on the housekeeping
  cores, the package runs a lower all-core turbo. Cycles per packet doesn't
  depend on it; packet and transaction rates do, by about 4 %.
- **Deployments.** Across the four fresh deployments per arm, cycles per
  packet varied by at most 1.5 % except `cilium-netkit` (7.1 %, one
  deployment at 8,160 cycles). TCP_RR varied by at most 2.4 % except one
  `nk-netkit` deployment (54,895 against ~49,100 for the other three).
  Neither changes a conclusion. The first slightly inflates Cilium's netkit
  cost; the second our netkit RR (without it, `nk-netkit` vs `cilium-netkit`
  RR is +5.6 % rather than +8.6 %).

## Results

Pooled over both runs (12 repetitions per arm), mean ± 95 % CI.

**Pod to pod:**

| Arm | cycles/pkt | instr/pkt | 64 B kpps | TCP Gb/s | TCP cycles/KB | TCP_RR tr/s | RR p99 µs | TCP_CRR c/s |
|---|---|---|---|---|---|---|---|---|
| `nk-netkit` | 6,159 ± 33 | 11,849 ± 11 | 657 ± 4 | 59.00 ± 0.26 | 552 ± 2 | 50,600 ± 3,282 | 29.7 ± 0.6 | 29,956 ± 238 |
| `nk-veth` | 5,909 ± 26 | 11,409 ± 23 | 686 ± 2 | 59.68 ± 0.32 | 547 ± 3 | 49,682 ± 823 | 30.3 ± 0.4 | 30,264 ± 185 |
| `cilium-netkit` | 7,779 ± 149 | 16,272 ± 35 | 499 ± 11 | 52.52 ± 0.25 | 594 ± 5 | 46,579 ± 140 | 29.7 ± 0.3 | 24,649 ± 243 |
| `cilium-veth` | 7,395 ± 17 | 15,661 ± 15 | 529 ± 5 | 53.72 ± 0.30 | 589 ± 3 | 46,756 ± 108 | 30.2 ± 0.4 | 25,021 ± 277 |

**Pod to ClusterIP Service:**

| Arm | cycles/pkt | instr/pkt | 64 B kpps | TCP Gb/s | TCP cycles/KB | TCP_RR tr/s | RR p99 µs | TCP_CRR c/s |
|---|---|---|---|---|---|---|---|---|
| `nk-netkit` | 11,572 ± 42 | 24,042 ± 13 | 350 ± 1 | 45.60 ± 0.11 | 716 ± 2 | 41,039 ± 106 | 30.0 ± 0.3 | 19,321 ± 491 |
| `nk-veth` | 11,684 ± 49 | 24,366 ± 8 | 346 ± 2 | 45.56 ± 0.15 | 717 ± 2 | 40,776 ± 75 | 30.2 ± 0.3 | 19,714 ± 74 |
| `cilium-netkit` | 7,765 ± 140 | 16,274 ± 31 | 499 ± 12 | 52.58 ± 0.34 | 591 ± 4 | 46,525 ± 152 | 30.1 ± 0.3 | 24,366 ± 237 |
| `cilium-veth` | 7,405 ± 19 | 15,658 ± 14 | 529 ± 4 | 53.85 ± 0.34 | 587 ± 3 | 46,619 ± 135 | 30.5 ± 0.3 | 24,674 ± 277 |

### Designed comparisons

Welch's t-test, ✓ p < 0.05. Positive means the first arm is higher.

| | `nk-netkit` vs `cilium-netkit` | `nk-veth` vs `cilium-veth` | `nk-netkit` vs `nk-veth` | `cilium-netkit` vs `cilium-veth` |
|---|---|---|---|---|
| pod→pod cycles/pkt | −20.8 % ✓ | −20.1 % ✓ | +4.2 % ✓ | +5.2 % ✓ |
| pod→pod instr/pkt | −27.2 % ✓ | −27.1 % ✓ | +3.9 % ✓ | +3.9 % ✓ |
| pod→pod 64 B pps | +31.5 % ✓ | +29.6 % ✓ | −4.2 % ✓ | −5.6 % ✓ |
| pod→pod TCP | +12.3 % ✓ | +11.1 % ✓ | −1.1 % ✓ | −2.2 % ✓ |
| pod→pod TCP_RR | +8.6 % ✓ | +6.3 % ✓ | +1.8 % | −0.4 % ✓ |
| pod→pod TCP_CRR | +21.5 % ✓ | +21.0 % ✓ | −1.0 % ✓ | −1.5 % ✓ |
| service cycles/pkt | +49.0 % ✓ | +57.8 % ✓ | −1.0 % ✓ | +4.9 % ✓ |
| service 64 B pps | −29.8 % ✓ | −34.5 % ✓ | +1.0 % ✓ | −5.7 % ✓ |
| service TCP | −13.3 % ✓ | −15.4 % ✓ | +0.1 % | −2.4 % ✓ |
| service TCP_RR | −11.8 % ✓ | −12.5 % ✓ | +0.6 % ✓ | −0.2 % |
| service TCP_CRR | −20.7 % ✓ | −20.1 % ✓ | −2.0 % | −1.2 % |

p99 latency differs significantly in no CNI comparison.

### What the Service costs, within each arm

Service path relative to pod to pod:

| Arm | cycles/pkt | TCP Gb/s | TCP_RR | TCP_CRR | extra cycles/pkt |
|---|---|---|---|---|---|
| `nk-netkit` | +87.9 % | −22.7 % | −18.9 % | −35.5 % | 5,413 |
| `nk-veth` | +97.7 % | −23.7 % | −17.9 % | −34.9 % | 5,775 |
| `cilium-netkit` | −0.2 % | +0.1 % | −0.1 % | −1.1 % | −14 |
| `cilium-veth` | +0.1 % | +0.2 % | −0.3 % | −1.4 % | 11 |

### Predictions, recorded before the run

| Prediction | Outcome |
|---|---|
| netkit-simple-cni cheaper per packet than Cilium, "a few hundred cycles, single-digit %" | **Direction right, size wrong**: −1,500 to −1,600 cycles, −21 % |
| TCP_RR at parity within noise | **Not quite**: +6 to +9 % for netkit-simple-cni; p99 at parity |
| Device: netkit and veth similar in both CNIs, sign open | **Held, sign settled**: veth −4 to −5 % cycles/pkt in *both* CNIs; RR/CRR tie |
| Services: Cilium wins clearly, CRR the worst case for netkit-simple-cni | **Held**: CRR −21 %, RR −12 %; pps −30 % is the largest gap |

## Analysis

**Where Cilium's extra 1,600 cycles go.** Both CNIs redirect in BPF from the
source pod's hook to the destination, so the difference is the program. Ours
looks the destination up in one hash map, decrements the TTL and redirects.
Cilium's `cil_from_container` resolves the source endpoint and security
identity, looks up policy (enforced in `default` mode even with no policies
defined), creates and updates a BPF conntrack entry, handles NAT state and
updates metrics. It then runs its ingress-side program for the destination
endpoint. That is 4,400 more instructions per packet (+37 %) at a slightly
*higher* IPC (2.1 against 1.9), so the gap is work, not stalls. The per
connection work shows in TCP_CRR, where conntrack entry creation is paid per
connection: +21 % for netkit-simple-cni. It is not an efficiency judgement on
Cilium. It is the price of features netkit-simple-cni leaves to extensions.
Experiment 05's `nk_isolate` (+450 cycles) is a first data point on what
adding such features back costs.

**Why services are the other way round.** Cilium's socket LB rewrites the
destination once per connection, in the `connect()` system call, so every
packet is a plain pod-to-pod packet and its service path costs nothing
extra. netkit-simple-cni can't use its fast path for service traffic at all.
The request needs kube-proxy's DNAT in the host, and the CNI's SNAT sends the
reply back through the host so conntrack can reverse both translations
(docs/kubernetes.md explains why the fast path would otherwise break
services). Each service packet therefore crosses the host IP stack, iptables
and conntrack, about 5,400 cycles, nearly as much as the whole pod-to-pod
path. Closing this gap doesn't need a different datapath. It needs service
translation before the packet exists, which is exactly what a cgroup
`connect4`/`sendmsg4` program does. That is a natural extension for
netkit-simple-cni's ABI (it would need the service table as a map, filled by a
controller watching EndpointSlices) and is the obvious next piece of work if
services matter.

**The device.** The 2 × 2 isolates the device from the datapath, and the
answer is the same in both CNIs: on one node, netkit costs 4–5 % more cycles
and 3.9 % more instructions per 64 B packet than veth, with RR and CRR tied.
That both CNIs, built independently, show the same +3.9 % instruction
difference makes it a property of the devices. On netkit, a pod-to-pod
packet redirected from the source's `netkit/peer` hook goes through the
destination primary's transmit path (`bpf_redirect`, since
`bpf_redirect_peer` is tc-ingress only). veth + tcx reaches `redirect_peer`.
netkit's advantage is on the path to the NIC (experiment 03: +10 % 64 B pps
container → wire, where it avoids veth's extra backlog pass), which a
single-node cluster doesn't exercise.

**What the comparison means.** A small CNI whose BPF datapath
does only forwarding beats a production CNI by 20 % per packet pod to pod on
the same device, and loses clearly on services, where the production CNI has
a mechanism ours lacks. Both results are the design showing through. The
extension interface is how to add features, and experiments 05 and 06
together say what features cost: roughly 100 cycles per program on the hook,
plus the work.

## Limitations

- **Single node.** No cross-node pod traffic, so neither CNI's encapsulation
  or native routing between nodes is exercised, nor netkit's wire-path
  advantage. netkit-simple-cni has no multi-node support yet.
- **Cilium as recommended, not stripped down.** Cilium ran with its default
  policy enforcement and full kube-proxy replacement. A Cilium with policy
  and conntrack features disabled would narrow the pod-to-pod gap, but
  wouldn't be a configuration anyone deploys, and would still include its
  socket LB.
- **Clock.** The Cilium arms ran about 4 % slower clocks (lower all-core
  turbo with the agent active), so throughput gaps include about 4 points of
  frequency. Cycle and instruction counts don't.
- **Services only via ClusterIP from a pod.** NodePort, external traffic and
  hostPort weren't measured.
- **One outlier deployment each** in `nk-netkit` RR and `cilium-netkit`
  cycles (see Validating the measurement); pooled numbers include them.
- **Tools outside the pods.** The benchmark processes ran in the pods'
  network namespaces but the host's cgroups, which is equal for both CNIs.
  Cilium's socket LB applies to them because it attaches to the root cgroup
  (verified: service traffic took no host forwarding).

## Data

- Raw runs: `../results/k8s-cilium-1/`, `../results/k8s-cilium-2/`, with
  `env.txt`, per-arm `datapath_d<N>.txt` (cluster, attachment, programs,
  Cilium status), iperf3 JSON, netperf CSV, perf CSV and `probe_*.json`.
- Conformance: `../results/k8s-conformance-netkit/` (`e2e.log`, `junit_01.xml`).
- Summary: `../summaries/k8s-cilium-summary.{csv,md}`.
