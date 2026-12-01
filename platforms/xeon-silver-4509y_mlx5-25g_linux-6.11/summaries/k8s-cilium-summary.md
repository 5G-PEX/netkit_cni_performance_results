# Experiment 06 summary (k8s-cilium-1, k8s-cilium-2)

|  | nk-netkit | nk-veth | cilium-netkit | cilium-veth |
|---|---|---|---|---|
| pod→pod UDP 64 B, client cycles/packet (cycles) | 6,159 ± 33 | 5,909 ± 26 | 7,779 ± 149 | 7,395 ± 17 |
| pod→pod UDP 64 B, client instructions/packet (instr) | 11,849 ± 11 | 11,409 ± 23 | 16,272 ± 35 | 15,661 ± 15 |
| pod→pod UDP 64 B sent (kpps) | 657 ± 4 | 686 ± 2 | 499 ± 11 | 529 ± 5 |
| pod→pod TCP (Gb/s) | 59.00 ± 0.26 | 59.68 ± 0.32 | 52.52 ± 0.25 | 53.72 ± 0.30 |
| pod→pod TCP, client cycles/KB (cycles) | 552 ± 2 | 547 ± 3 | 594 ± 5 | 589 ± 3 |
| pod→pod TCP_RR (trans/s) | 50,600 ± 3,282 | 49,682 ± 823 | 46,579 ± 140 | 46,756 ± 108 |
| pod→pod TCP_RR p99 (us) | 29.7 ± 0.6 | 30.3 ± 0.4 | 29.7 ± 0.3 | 30.2 ± 0.4 |
| pod→pod TCP_CRR (conn/s) | 29,956 ± 238 | 30,264 ± 185 | 24,649 ± 243 | 25,021 ± 277 |
| service UDP 64 B, client cycles/packet (cycles) | 11,572 ± 42 | 11,684 ± 49 | 7,765 ± 140 | 7,405 ± 19 |
| service UDP 64 B, client instructions/packet (instr) | 24,042 ± 13 | 24,366 ± 8 | 16,274 ± 31 | 15,658 ± 14 |
| service UDP 64 B sent (kpps) | 350 ± 1 | 346 ± 2 | 499 ± 12 | 529 ± 4 |
| service TCP (Gb/s) | 45.60 ± 0.11 | 45.56 ± 0.15 | 52.58 ± 0.34 | 53.85 ± 0.34 |
| service TCP, client cycles/KB (cycles) | 716 ± 2 | 717 ± 2 | 591 ± 4 | 587 ± 3 |
| service TCP_RR (trans/s) | 41,039 ± 106 | 40,776 ± 75 | 46,525 ± 152 | 46,619 ± 135 |
| service TCP_RR p99 (us) | 30.0 ± 0.3 | 30.2 ± 0.3 | 30.1 ± 0.3 | 30.5 ± 0.3 |
| service TCP_CRR (conn/s) | 19,321 ± 491 | 19,714 ± 74 | 24,366 ± 237 | 24,674 ± 277 |
| n | 12 | 12 | 12 | 12 |

## Comparisons

|  | nk-netkit vs cilium-netkit | nk-veth vs cilium-veth | nk-netkit vs nk-veth | cilium-netkit vs cilium-veth |
|---|---|---|---|---|
| question | CNI, on netkit | CNI, on veth | device, netkit-simple-cni | device, Cilium |
| pod→pod UDP 64 B, client cycles/packet | -20.8 % ✓ (p=0.000) | -20.1 % ✓ (p=0.000) | +4.2 % ✓ (p=0.000) | +5.2 % ✓ (p=0.000) |
| pod→pod UDP 64 B, client instructions/packet | -27.2 % ✓ (p=0.000) | -27.1 % ✓ (p=0.000) | +3.9 % ✓ (p=0.000) | +3.9 % ✓ (p=0.000) |
| pod→pod UDP 64 B sent | +31.5 % ✓ (p=0.000) | +29.6 % ✓ (p=0.000) | -4.2 % ✓ (p=0.000) | -5.6 % ✓ (p=0.000) |
| pod→pod TCP | +12.3 % ✓ (p=0.000) | +11.1 % ✓ (p=0.000) | -1.1 % ✓ (p=0.001) | -2.2 % ✓ (p=0.000) |
| pod→pod TCP, client cycles/KB | -7.0 % ✓ (p=0.000) | -7.1 % ✓ (p=0.000) | +0.9 % ✓ (p=0.007) | +0.8 % (p=0.073) |
| pod→pod TCP_RR | +8.6 % ✓ (p=0.021) | +6.3 % ✓ (p=0.000) | +1.8 % (p=0.561) | -0.4 % ✓ (p=0.039) |
| pod→pod TCP_RR p99 | +0.0 % (p=1.000) | +0.3 % (p=0.752) | -2.2 % (p=0.065) | -1.9 % ✓ (p=0.019) |
| pod→pod TCP_CRR | +21.5 % ✓ (p=0.000) | +21.0 % ✓ (p=0.000) | -1.0 % ✓ (p=0.035) | -1.5 % ✓ (p=0.037) |
| service UDP 64 B, client cycles/packet | +49.0 % ✓ (p=0.000) | +57.8 % ✓ (p=0.000) | -1.0 % ✓ (p=0.001) | +4.9 % ✓ (p=0.000) |
| service UDP 64 B, client instructions/packet | +47.7 % ✓ (p=0.000) | +55.6 % ✓ (p=0.000) | -1.3 % ✓ (p=0.000) | +3.9 % ✓ (p=0.000) |
| service UDP 64 B sent | -29.8 % ✓ (p=0.000) | -34.5 % ✓ (p=0.000) | +1.0 % ✓ (p=0.003) | -5.7 % ✓ (p=0.000) |
| service TCP | -13.3 % ✓ (p=0.000) | -15.4 % ✓ (p=0.000) | +0.1 % (p=0.623) | -2.4 % ✓ (p=0.000) |
| service TCP, client cycles/KB | +21.1 % ✓ (p=0.000) | +22.0 % ✓ (p=0.000) | -0.1 % (p=0.417) | +0.6 % (p=0.132) |
| service TCP_RR | -11.8 % ✓ (p=0.000) | -12.5 % ✓ (p=0.000) | +0.6 % ✓ (p=0.000) | -0.2 % (p=0.318) |
| service TCP_RR p99 | -0.3 % (p=0.670) | -0.8 % (p=0.223) | -0.8 % (p=0.178) | -1.4 % (p=0.062) |
| service TCP_CRR | -20.7 % ✓ (p=0.000) | -20.1 % ✓ (p=0.000) | -2.0 % (p=0.108) | -1.2 % (p=0.076) |

## Service relative to pod to pod

| arm | cycles/pkt | TCP Gb/s | TCP_RR | RR p99 | TCP_CRR | extra cycles/pkt |
|---|---|---|---|---|---|---|
| nk-netkit | +87.9 % | -22.7 % | -18.9 % | +1.1 % | -35.5 % | 5,413 |
| nk-veth | +97.7 % | -23.7 % | -17.9 % | -0.3 % | -34.9 % | 5,775 |
| cilium-netkit | -0.2 % | +0.1 % | -0.1 % | +1.4 % | -1.1 % | -14 |
| cilium-veth | +0.1 % | +0.2 % | -0.3 % | +0.8 % | -1.4 % | 11 |
