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

## Network

- Jobs can reach the public internet over IPv4. IPv6 is not available.
- Private and reserved address ranges (for example `10.0.0.0/8`, `172.16.0.0/12`,
  `192.168.0.0/16` and `169.254.0.0/16`) cannot be reached from a job.
- Outbound mail ports 25, 465 and 587 are blocked.
- Network bandwidth is limited per job.
- Nothing can connect in to a job from outside.

Docker runs inside the virtual machine, so job containers (`container:`) and service
containers (`services:`) work as they do on GitHub-hosted Linux runners.
