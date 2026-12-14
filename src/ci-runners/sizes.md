# Choosing a size

You choose a runner size with the `runs-on` label. The label has the form
`thatch-<N>vcpu-ubuntu-2404`, where `<N>` is the number of vCPUs.

| Label | vCPU | Memory | Disk | Price (NZD per minute, excl. GST) |
|---|---:|---:|---:|---:|
| `thatch-2vcpu-ubuntu-2404` | 2 | 6 GB | 20 GB | 0.008 |
| `thatch-4vcpu-ubuntu-2404` | 4 | 12 GB | 150 GB | 0.016 |
| `thatch-8vcpu-ubuntu-2404` | 8 | 24 GB | 300 GB | 0.032 |
| `thatch-16vcpu-ubuntu-2404` | 16 | 48 GB | 600 GB | 0.064 |
| `thatch-32vcpu-ubuntu-2404` | 32 | 96 GB | 1,200 GB | 0.112 |

All prices are in New Zealand dollars and exclude GST.

Larger sizes run on fewer machines, so they may wait longer for a free slot than
2 vCPU jobs.

Labels are not case-sensitive. Use only the sizes in the table. See
[Troubleshooting](troubleshooting.md) if a job stays queued.

## Which size should I pick?

More vCPUs only help if your build can use them. Most builds stop getting faster
somewhere between 8 and 16 vCPUs, because what remains is work that runs one step
after another: the longest chain of dependencies, and the final link. Billing is per
minute, so a size that halves your build time costs about the same. A size that
barely speeds it up costs more.

As an example, we built a large Rust workspace from cold (every crate and test
target, nothing cached) at three sizes:

| Size | Build time | Whole job | Peak memory | Cost of the job (NZD, excl. GST) |
|---|---:|---:|---:|---:|
| 8 vCPU | 4 min 55 s | 5 min 57 s | 8.0 GB | 0.19 |
| 16 vCPU | 4 min 00 s | 5 min 00 s | 9.4 GB | 0.32 |
| 32 vCPU | 3 min 47 s | 4 min 47 s | 16.2 GB | 0.56 |

Going from 8 to 16 vCPUs saved about a minute. Going from 16 to 32 saved
13 seconds for almost twice the price. Memory was never the limit: every size has
3 GB per vCPU.

As a starting point:

- **2 vCPU:** linting, formatting, small test suites, scripts and deploy steps.
- **4 or 8 vCPU:** most builds and test runs. For typical Rust, Node and Go projects,
  8 vCPU is usually the best value.
- **16 vCPU:** large compiled projects where a minute saved on every run matters.
- **32 vCPU:** highly parallel work that keeps every core busy, such as large C or
  C++ builds or big test suites split across many processes. These run on fewer
  machines, so they may wait longer to start.

To decide for your own project, run the same job at two sizes and compare the
"Whole job" time on the job's page in GitHub. If a job runs out of memory, move up
one size.

## Example

```yaml
name: ci
on: [push]

jobs:
  test:
    runs-on: thatch-4vcpu-ubuntu-2404
    steps:
      - uses: actions/checkout@v4
      - run: make test
```

## Mix sizes in a matrix

```yaml
jobs:
  build:
    strategy:
      matrix:
        runner:
          - thatch-2vcpu-ubuntu-2404
          - thatch-8vcpu-ubuntu-2404
    runs-on: ${{ matrix.runner }}
    steps:
      - uses: actions/checkout@v4
      - run: make build
```

Each job in the matrix is a separate virtual machine and is billed separately.
