Runs: phase1-cni-baseline-1, phase1-cni-baseline-2. Mean ± 95 % CI.

|  | netkit-l3 | netkit-l2 | veth-routed | netkit-l3-notrack | linux-bridge | ovs-kernel |
|---|---|---|---|---|---|---|
| TCP throughput, 1 stream (Gbit/s) | 51.78 ± 0.40 | 51.66 ± 0.26 | 51.72 ± 0.32 | 52.43 ± 0.46 | 58.09 ± 0.33 | 57.39 ± 0.19 |
| UDP 64 B offered (kpps) | 420 ± 2 | 419 ± 2 | 419 ± 1 | 439 ± 3 | 607 ± 2 | 584 ± 2 |
| UDP 64 B delivered (kpps) | 216 ± 1 | 215 ± 1 | 215 ± 1 | 224 ± 2 | 302 ± 1 | 293 ± 1 |
| TCP_RR (trans/s) | 41,701 ± 1,101 | 41,067 ± 1,278 | 41,468 ± 1,062 | 42,331 ± 985 | 46,658 ± 957 | 44,696 ± 2,872 |
| TCP_RR mean latency (µs) | 24.0 ± 0.6 | 24.3 ± 0.8 | 24.1 ± 0.6 | 23.6 ± 0.6 | 21.4 ± 0.4 | 22.5 ± 1.8 |
| TCP_RR p99 latency (µs) | 27.6 ± 0.6 | 28.0 ± 0.8 | 27.8 ± 0.7 | 27.3 ± 0.7 | 25.9 ± 1.1 | 26.6 ± 2.6 |
| TCP_CRR (conn/s) | 20,780 ± 881 | 20,483 ± 614 | 20,471 ± 613 | 21,832 ± 735 | 25,678 ± 777 | 24,414 ± 1,208 |
| n | 10 | 10 | 10 | 10 | 10 | 10 |

### Designed comparisons (Welch, ✓ = p < 0.05)

| comparison | question | TCP throughput, 1 stream | UDP 64 B offered | UDP 64 B delivered | TCP_RR | TCP_RR mean latency | TCP_RR p99 latency | TCP_CRR |
|---|---|---|---|---|---|---|---|---|
| netkit-l2 vs veth-routed | device only | -0.1 % (p=0.778) | +0.1 % (p=0.567) | -0.1 % (p=0.599) | -1.0 % (p=0.592) | +1.0 % (p=0.582) | +0.7 % (p=0.657) | +0.1 % (p=0.975) |
| netkit-l3 vs netkit-l2 | netkit mode (L3 vs L2) | +0.2 % (p=0.591) | +0.1 % (p=0.699) | +0.3 % (p=0.248) | +1.5 % (p=0.407) | -1.6 % (p=0.402) | -1.4 % (p=0.362) | +1.4 % (p=0.540) |
| netkit-l3-notrack vs netkit-l3 | conntrack share of the routed path | +1.3 % ✓ (p=0.027) | +4.5 % ✓ (p=0.000) | +4.0 % ✓ (p=0.000) | +1.5 % (p=0.347) | -1.5 % (p=0.348) | -1.1 % (p=0.465) | +5.1 % (p=0.053) |
| netkit-l3 vs linux-bridge | routed netkit vs Linux bridge | -10.9 % ✓ (p=0.000) | -30.8 % ✓ (p=0.000) | -28.6 % ✓ (p=0.000) | -10.6 % ✓ (p=0.000) | +11.9 % ✓ (p=0.000) | +6.6 % ✓ (p=0.010) | -19.1 % ✓ (p=0.000) |
| netkit-l3 vs ovs-kernel | routed netkit vs OVS kernel | -9.8 % ✓ (p=0.000) | -28.1 % ✓ (p=0.000) | -26.3 % ✓ (p=0.000) | -6.7 % ✓ (p=0.049) | +6.4 % (p=0.109) | +3.8 % (p=0.423) | -14.9 % ✓ (p=0.000) |
