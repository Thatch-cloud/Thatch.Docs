# Choosing a size

You choose a runner size with the `runs-on` label. The label has the form
`thatch-<N>vcpu-ubuntu-2404`, where `<N>` is the number of vCPUs.

| Label | vCPU | Memory | Disk | Price (NZD per minute) |
|---|---:|---:|---:|---:|
| `thatch-2vcpu-ubuntu-2404` | 2 | 6 GB | 20 GB | 0.008 |
| `thatch-4vcpu-ubuntu-2404` | 4 | 12 GB | 150 GB | 0.016 |
| `thatch-8vcpu-ubuntu-2404` | 8 | 24 GB | 300 GB | 0.032 |
| `thatch-16vcpu-ubuntu-2404` | 16 | 48 GB | 600 GB | 0.064 |
| `thatch-32vcpu-ubuntu-2404` | 32 | 96 GB | 1,200 GB | 0.112 |

[[CONFIRM: prices are excluding GST for every size. The Portal says so for the 2 vCPU rate only.]]

Larger sizes run on fewer machines, so they may wait longer for a free slot than
2 vCPU jobs.

Labels are not case-sensitive. Use only the sizes in the table. See
[Troubleshooting](troubleshooting.md) if a job stays queued.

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
