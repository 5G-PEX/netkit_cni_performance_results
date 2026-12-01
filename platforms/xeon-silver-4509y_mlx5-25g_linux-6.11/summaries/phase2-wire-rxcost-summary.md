Runs: phase2-wire-rxcost-1, phase2-wire-rxcost-2. Mean ± 95 % CI.

|  | netkit-l3-bpf | netkit-l2-bpf | veth-bpf | veth-bpf-nopeer | netkit-l3 | veth-routed | linux-bridge | host-bare |
|---|---|---|---|---|---|---|---|---|
| receive, IRQ core cycles/packet (cycles) | 2,663 ± 34 | 2,684 ± 22 | 2,682 ± 26 | 2,898 ± 26 | 4,517 ± 35 | 4,530 ± 19 | 4,875 ± 30 | 3,128 ± 21 |
| receive, IRQ core instructions/packet (instr) | 5,773 ± 8 | 5,861 ± 5 | 5,865 ± 6 | 6,416 ± 9 | 10,519 ± 4 | 10,663 ± 10 | 11,328 ± 18 | 6,710 ± 4 |
| receive, container core cycles/packet (cycles) | 3,796 ± 34 | 3,771 ± 20 | 3,779 ± 20 | 3,867 ± 21 | 3,756 ± 12 | 3,749 ± 13 | 3,740 ± 15 | 3,742 ± 10 |
| TCP receive, IRQ core cycles/MB (kcycles) | 561.6 ± 35.1 | 578.6 ± 33.7 | 586.4 ± 45.6 | 598.1 ± 48.4 | 660.7 ± 52.0 | 621.4 ± 5.2 | 662.0 ± 51.0 | 578.8 ± 34.1 |
| send, container core cycles/packet (cycles) | 5,184 ± 51 | 5,192 ± 49 | 5,701 ± 15 | 5,698 ± 16 | 7,641 ± 18 | 7,672 ± 12 | 8,162 ± 31 | 4,988 ± 35 |
| send, container core instructions/packet (instr) | 9,106 ± 3 | 9,104 ± 4 | 10,212 ± 2 | 10,210 ± 4 | 14,511 ± 4 | 14,626 ± 4 | 15,171 ± 5 | 8,241 ± 1 |
| TCP send, container core cycles/MB (kcycles) | 299.1 ± 1.9 | 299.1 ± 2.2 | 298.8 ± 2.3 | 300.4 ± 2.0 | 322.5 ± 4.0 | 321.2 ± 2.0 | 324.9 ± 3.6 | 296.2 ± 2.5 |
| n | 10 | 10 | 10 | 10 | 10 | 10 | 10 | 10 |

### Designed comparisons (Welch, ✓ = p < 0.05)

| comparison | question | receive, IRQ core cycles/packet | receive, IRQ core instructions/packet | receive, container core cycles/packet | TCP receive, IRQ core cycles/MB | send, container core cycles/packet | send, container core instructions/packet | TCP send, container core cycles/MB |
|---|---|---|---|---|---|---|---|---|
| netkit-l3-bpf vs veth-bpf | device under BPF | -0.7 % (p=0.324) | -1.6 % ✓ (p=0.000) | +0.5 % (p=0.331) | -4.2 % (p=0.343) | -9.1 % ✓ (p=0.000) | -10.8 % ✓ (p=0.000) | +0.1 % (p=0.796) |
| netkit-l2-bpf vs veth-bpf | device under BPF, both L2 | +0.1 % (p=0.922) | -0.1 % (p=0.313) | -0.2 % (p=0.567) | -1.3 % (p=0.760) | -8.9 % ✓ (p=0.000) | -10.9 % ✓ (p=0.000) | +0.1 % (p=0.802) |
| veth-bpf vs veth-bpf-nopeer | what the peer redirect buys | -7.4 % ✓ (p=0.000) | -8.6 % ✓ (p=0.000) | -2.3 % ✓ (p=0.000) | -2.0 % (p=0.696) | +0.1 % (p=0.768) | +0.0 % (p=0.273) | -0.6 % (p=0.236) |
| netkit-l3-bpf vs veth-bpf-nopeer | the paper's comparison, analogue | -8.1 % ✓ (p=0.000) | -10.0 % ✓ (p=0.000) | -1.8 % ✓ (p=0.001) | -6.1 % (p=0.186) | -9.0 % ✓ (p=0.000) | -10.8 % ✓ (p=0.000) | -0.4 % (p=0.290) |
| netkit-l2-bpf vs netkit-l3-bpf | price of L2 | +0.8 % (p=0.264) | +1.5 % ✓ (p=0.000) | -0.7 % (p=0.179) | +3.0 % (p=0.440) | +0.2 % (p=0.796) | -0.0 % (p=0.382) | +0.0 % (p=0.992) |
| netkit-l3-bpf vs netkit-l3 | BPF gain, netkit | -41.0 % ✓ (p=0.000) | -45.1 % ✓ (p=0.000) | +1.1 % ✓ (p=0.028) | -15.0 % ✓ (p=0.003) | -32.2 % ✓ (p=0.000) | -37.2 % ✓ (p=0.000) | -7.2 % ✓ (p=0.000) |
| veth-bpf vs veth-routed | BPF gain, veth | -40.8 % ✓ (p=0.000) | -45.0 % ✓ (p=0.000) | +0.8 % ✓ (p=0.012) | -5.6 % (p=0.118) | -25.7 % ✓ (p=0.000) | -30.2 % ✓ (p=0.000) | -7.0 % ✓ (p=0.000) |
| netkit-l3-bpf vs linux-bridge | against the bridge | -45.4 % ✓ (p=0.000) | -49.0 % ✓ (p=0.000) | +1.5 % ✓ (p=0.005) | -15.2 % ✓ (p=0.002) | -36.5 % ✓ (p=0.000) | -40.0 % ✓ (p=0.000) | -7.9 % ✓ (p=0.000) |
| netkit-l3-bpf vs host-bare | against no container | -14.8 % ✓ (p=0.000) | -14.0 % ✓ (p=0.000) | +1.5 % ✓ (p=0.006) | -3.0 % (p=0.435) | +3.9 % ✓ (p=0.000) | +10.5 % ✓ (p=0.000) | +1.0 % ✓ (p=0.048) |
