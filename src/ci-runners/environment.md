# The runner environment

Every job starts on a fresh Ubuntu 24.04 virtual machine. It is used for that one
job and then discarded.

## What is installed

- The `runner` user, with passwordless `sudo`.
- Docker and Docker Buildx.
- `build-essential`, `git`, `curl`, `jq`, `zip`, `unzip`, `xz-utils` and `zstd`.

## What is not installed

Language toolchains are not preinstalled. Use the usual setup actions, for
example:

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: actions/setup-node@v4
    with:
      node-version: 22
  - uses: dtolnay/rust-toolchain@stable
```

## Things to know

- Nothing persists between jobs. Use `actions/cache` or artifacts to carry files
  from one job to another.
- You can use `sudo` to install packages with `apt-get`. They last only for that job.
- SSH is not available on the machine.
- Disk space depends on the [size](sizes.md) you choose.

[[CONFIRM: outbound network access from the runner (any egress limits), and whether job containers and service containers work as on GitHub-hosted runners.]]
