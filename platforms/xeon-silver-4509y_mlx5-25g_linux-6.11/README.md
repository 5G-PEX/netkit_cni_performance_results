# xeon-silver-4509y_mlx5-25g_linux-6.11

One host with two Intel Xeon Silver 4509Y processors, a dual-port 25 GbE mlx5 NIC
whose ports are cabled to each other, and Ubuntu 24.10 with Linux 6.11.0-29-generic.
[`platform.yaml`](platform.yaml) has the full description. These are the results the
paper *netkit-simple-cni: A Minimal, Extensible netkit CNI and the Per-Program Cost of
Extension* reports.

## Reports

| # | Report | Answers |
|---|---|---|
| 01 | [01_report.md](reports/01_report.md) | RQ1: netkit vs veth without BPF; host routing vs Linux bridge and OVS |
| 02 | [02_report.md](reports/02_report.md) | RQ2: BPF datapath, container to container |
| 03 | [03_report.md](reports/03_report.md) | RQ2: container to wire and back |
| 04 | [04_report.md](reports/04_report.md) | RQ2: cycles per packet to and from the wire |
| 05 | [05_report.md](reports/05_report.md) | RQ3: cost per extension, and its profile |
| 06 | [06_report.md](reports/06_report.md) | RQ4: Kubernetes conformance, and comparison with Cilium |

## Runs

| Run | Experiment | Date | Power pinned |
|---|---|---|---|
| `phase1-cni-baseline-1`, `-2` | 01 | 2026-09-25 | no |
| `phase2-bpf-forwarding-1`, `-2` | 02 | 2026-09-25 | no |
| `phase2-wire-1`, `-2` | 03 (unpinned comparison) | 2026-09-25 | no |
| `phase2-wire-pinned-1`, `-2` | 03 | 2026-09-26 | yes |
| `phase2-wire-rxcost-1`, `-2` | 04 | 2026-09-26 | yes |
| `extension-cost-1`, `-2` | 05 | 2026-09-26 | yes |
| `extension-cost-profile-1` | 05 (profile) | 2026-09-26 | yes |
| `k8s-cilium-1`, `-2` | 06 | 2026-09-26 | performance governor |
| `k8s-conformance-netkit` | 06 (conformance) | 2026-09-26 | – |

All runs are in [`results/`](results/); the notebooks' summary tables are in
[`summaries/`](summaries/). The host's name in the raw files is replaced by `testhost`.
