# The runner environment

Every job starts on a fresh Ubuntu 24.04 virtual machine. It is used for that one
job and then discarded.

## What is installed

- The `runner` user, with passwordless `sudo`.
- Docker and Docker Buildx, configured with the containerd image store,
  10 concurrent layer downloads/uploads, and a host-local registry mirror
  (`100.64.251.1:5001`, falling back to `mirror.gcr.io`).
- Language toolchains in `/opt/hostedtoolcache`: Rust (`rustup` + stable),
  Node.js 24, Bun, Python 3 (plus system `python3`, `pip`, `venv`), and Go.
- Native build and linking tools: `build-essential`, `clang`, `mold`, `lld`,
  `ccache`, `sccache`, `cargo-nextest`, `ninja-build`, `pkg-config`,
  `libssl-dev`, and `protobuf-compiler`.
- Common utilities: `git`, `curl`, `jq`, `zip`, `unzip`, `xz-utils`, `zstd`,
  and `pigz`.

## Choosing other tool versions

You can use the preinstalled toolchains directly or pin a different version with
the usual setup actions, for example:

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: actions/setup-node@v4
    with:
      node-version: 22
  - uses: dtolnay/rust-toolchain@stable
```

## Things to know

- Nothing persists between jobs. Use `actions/cache`, BuildKit `type=gha`, or
  artifacts to carry files from one job to another. See
  [Caching & build speed](caching-and-speed.md) for fast-path recipes.
- You can use `sudo` to install packages with `apt-get`. They last only for that job.
- SSH is not available on the machine.
- Disk space depends on the [size](sizes.md) you choose.

## Network

- Jobs can reach the public internet over IPv4. IPv6 is not available.
- Private and reserved address ranges (for example `10.0.0.0/8`, `172.16.0.0/12`,
  `192.168.0.0/16` and `169.254.0.0/16`) cannot be reached from a job, with one
  tightly scoped exception: `100.64.251.1` on TCP ports `5001` (host container
  registry mirror) and `8123` (local Actions cache).
- Outbound mail ports 25, 465 and 587 are blocked.
- Network bandwidth is limited per job.
- Nothing can connect in to a job from outside.

Docker runs inside the virtual machine, so job containers (`container:`) and service
containers (`services:`) work as they do on GitHub-hosted Linux runners.
