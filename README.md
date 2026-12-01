# netkit CNI performance results

Results of the experiments in
[netkit_cni_performance_analysis](https://github.com/5G-PEX/netkit_cni_performance_analysis),
which evaluate [netkit-simple-cni](https://github.com/tariromukute/netkit-simple-cni):
raw measurements, summary tables and reports, one folder per test platform.

Packet rates and cycle counts depend heavily on the CPU, the NIC, the kernel and its
settings, so results are kept per platform and never mixed. A platform's folder name
is its **platform tag**, and its `platform.yaml` describes it in full.

## Platforms

| Platform tag | CPU | NIC | Kernel | Used in |
|---|---|---|---|---|
| [`xeon-silver-4509y_mlx5-25g_linux-6.11`](platforms/xeon-silver-4509y_mlx5-25g_linux-6.11/) | 2 × Intel Xeon Silver 4509Y | mlx5, dual-port 25 GbE | 6.11.0-29-generic | the paper *netkit-simple-cni: A Minimal, Extensible netkit CNI and the Per-Program Cost of Extension* |

## Layout

```text
platforms/<platform-tag>/
  README.md        the platform's runs, reports and notes
  platform.yaml    hardware, firmware, kernel, settings and tool versions
  reports/         NN_report.md: the results of experiment NN and a short analysis
  summaries/       summary tables written by the analysis notebooks
  results/         raw runs, as the guides write them: <name>-<N>/
```

Each run folder holds an `env.txt` that records the host's state and tool versions
at the time of the run, and one folder per arm with the benchmark outputs.

## Platform tags

A tag names the parts that change results most, lowercase, with `_` between parts:
`<cpu>_<nic>_linux-<kernel>`, for example `xeon-silver-4509y_mlx5-25g_linux-6.11`.
When a run differs in something else that affects results, such as CPU
vulnerability mitigations, SMT or a BIOS power profile, add a part for it
(`…_linux-6.11_mitigations-off`) and give it its own folder.

When a platform's results are added or changed, tag that commit
`<platform-tag>/v<N>` (for example `xeon-silver-4509y_mlx5-25g_linux-6.11/v1`), so
any version of a platform's results can be cited and checked out.

## Bulky results

- **Text results** (JSON, CSV, logs) go in the tree as the guides write them. Git
  compresses them well: the platform above is 36 MB on disk and about 2 MB compressed.
- **Large or binary artefacts** (`perf.data`, packet captures, anything over 50 MB)
  are not committed. Compress them (`tar --zstd -cf <run>.tar.zst <run>/`) and attach
  them to the GitHub release of the platform's version tag, then list each archive
  with its SHA-256 in the platform's README. GitHub rejects files over 100 MB.

## Adding a platform

1. Create `platforms/<platform-tag>/` with a `platform.yaml` (copy an existing one)
   and empty `reports/`, `summaries/` and `results/` folders.
2. In a clone of
   [netkit_cni_performance_analysis](https://github.com/5G-PEX/netkit_cni_performance_analysis)
   next to this repository, link its results folder to the platform's:
   `ln -s ../../netkit_cni_performance_results/platforms/<platform-tag>/results experiments/results`.
3. Run the guides; each run lands in the platform's `results/`. Run the notebooks and
   copy `experiments/analysis/output/` into the platform's `summaries/`.
4. Write the reports, add the platform to the table above, and tag the commit.
