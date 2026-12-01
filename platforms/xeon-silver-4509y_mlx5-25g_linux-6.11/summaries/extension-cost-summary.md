# Experiment 05 summary (extension-cost-1, extension-cost-2)

|  | netkit-base | netkit-null1 | netkit-null2 | netkit-null4 | netkit-null8 | netkit-isolate | veth-base | veth-null1 |
|---|---|---|---|---|---|---|---|---|
| UDP 64 B, client core cycles/packet (cycles) | 6,074 ± 29 | 6,192 ± 16 | 6,307 ± 17 | 6,464 ± 37 | 6,785 ± 21 | 6,525 ± 22 | 5,895 ± 22 | 6,000 ± 12 |
| UDP 64 B, client core instructions/packet (instr) | 11,792 ± 9 | 11,839 ± 6 | 11,889 ± 14 | 11,978 ± 10 | 12,140 ± 6 | 12,625 ± 9 | 11,396 ± 8 | 11,439 ± 9 |
| UDP 64 B, server core cycles/packet (cycles) | 6,075 ± 28 | 6,192 ± 16 | 6,307 ± 17 | 6,463 ± 38 | 6,787 ± 21 | 6,526 ± 21 | 5,894 ± 22 | 6,000 ± 12 |
| UDP 64 B sent (kpps) | 671 ± 3 | 658 ± 2 | 646 ± 2 | 631 ± 3 | 600 ± 2 | 625 ± 2 | 691 ± 3 | 679 ± 1 |
| TCP throughput (Gb/s) | 59.29 ± 0.18 | 58.96 ± 0.18 | 58.73 ± 0.14 | 58.45 ± 0.09 | 57.82 ± 0.14 | 58.38 ± 0.19 | 59.87 ± 0.36 | 59.71 ± 0.20 |
| TCP, client core cycles/KB (cycles) | 553 ± 2 | 556 ± 2 | 558 ± 1 | 561 ± 1 | 567 ± 1 | 561 ± 2 | 548 ± 3 | 549 ± 2 |
| TCP_RR (trans/s) | 49,827 ± 1,064 | 49,430 ± 437 | 49,696 ± 776 | 49,051 ± 541 | 49,663 ± 1,429 | 49,597 ± 1,171 | 50,118 ± 1,028 | 49,614 ± 903 |
| TCP_RR p99 latency (us) | 29.9 ± 0.5 | 29.8 ± 0.6 | 29.8 ± 0.3 | 29.8 ± 0.5 | 29.8 ± 0.6 | 30.1 ± 0.5 | 30.0 ± 0.5 | 30.1 ± 0.7 |
| n | 10 | 10 | 10 | 10 | 10 | 10 | 10 | 10 |

## Comparisons

| comparison | question | UDP 64 B, client core cycles/packet | UDP 64 B, client core instructions/packet | UDP 64 B, server core cycles/packet | UDP 64 B sent | TCP throughput | TCP, client core cycles/KB | TCP_RR | TCP_RR p99 latency |
|---|---|---|---|---|---|---|---|---|---|
| netkit-null1 vs netkit-base | one empty extension, netkit | +1.9 % ✓ (p=0.000) | +0.4 % ✓ (p=0.000) | +1.9 % ✓ (p=0.000) | -2.0 % ✓ (p=0.000) | -0.6 % ✓ (p=0.008) | +0.6 % ✓ (p=0.009) | -0.8 % (p=0.450) | -0.3 % (p=0.773) |
| netkit-null8 vs netkit-base | eight empty extensions | +11.7 % ✓ (p=0.000) | +3.0 % ✓ (p=0.000) | +11.7 % ✓ (p=0.000) | -10.6 % ✓ (p=0.000) | -2.5 % ✓ (p=0.000) | +2.5 % ✓ (p=0.000) | -0.3 % (p=0.838) | -0.3 % (p=0.773) |
| netkit-isolate vs netkit-base | a policy extension | +7.4 % ✓ (p=0.000) | +7.1 % ✓ (p=0.000) | +7.4 % ✓ (p=0.000) | -6.9 % ✓ (p=0.000) | -1.5 % ✓ (p=0.000) | +1.5 % ✓ (p=0.000) | -0.5 % (p=0.746) | +0.7 % (p=0.552) |
| netkit-isolate vs netkit-null1 | the policy's work, beyond the call | +5.4 % ✓ (p=0.000) | +6.6 % ✓ (p=0.000) | +5.4 % ✓ (p=0.000) | -5.1 % ✓ (p=0.000) | -1.0 % ✓ (p=0.000) | +0.9 % ✓ (p=0.000) | +0.3 % (p=0.768) | +1.0 % (p=0.391) |
| veth-null1 vs veth-base | one empty extension, veth (tcx) | +1.8 % ✓ (p=0.000) | +0.4 % ✓ (p=0.000) | +1.8 % ✓ (p=0.000) | -1.8 % ✓ (p=0.000) | -0.3 % (p=0.383) | +0.3 % (p=0.416) | -1.0 % (p=0.416) | +0.3 % (p=0.795) |
| veth-base vs netkit-base | device, base only | -2.9 % ✓ (p=0.000) | -3.4 % ✓ (p=0.000) | -3.0 % ✓ (p=0.000) | +3.0 % ✓ (p=0.000) | +1.0 % ✓ (p=0.006) | -0.9 % ✓ (p=0.006) | +0.6 % (p=0.662) | +0.3 % (p=0.754) |

## Per-program cost

87.0 cycles/packet per program (intercept 6,104, r² 0.975), 21.2 ns at 4.10 GHz

| arm | extra cycles/pkt | extra ns/pkt | % of base |
|---|---|---|---|
| netkit-null1 | 118 ± 33 | 28.7 | +1.9 % |
| netkit-isolate | 451 ± 37 | 110.0 | +7.4 % |
| veth-null1 | 105 ± 25 | 25.6 | +1.8 % |
