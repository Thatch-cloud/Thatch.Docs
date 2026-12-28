# CI runners

Thatch-hosted runners run your GitHub Actions jobs on Thatch. You point a job at
a Thatch runner by changing one line, `runs-on`, and Thatch does the rest.

Each job runs in its own fresh, single-use virtual machine. The machine is
discarded when the job ends, so nothing from one job is visible to the next.

To go from nothing to a green job:

1. [Connect your GitHub organisation](connecting-github.md) to your Thatch
   account. You do this once.
2. [Choose a size](sizes.md) and put it in `runs-on`.
3. Push. Your job starts on a Thatch runner.

```yaml
jobs:
  build:
    runs-on: thatch-4vcpu-ubuntu-2404
    steps:
      - uses: actions/checkout@v4
      - run: make test
```

Thatch runners work for GitHub **organisations**. Personal GitHub accounts are
not supported.

Read on:

- [Connecting GitHub](connecting-github.md)
- [Choosing a size](sizes.md)
- [The runner environment](environment.md)
- [Caching & build speed](caching-and-speed.md)
- [Billing & allowance](billing.md)
- [Limits](limits.md)
- [Troubleshooting](troubleshooting.md)
