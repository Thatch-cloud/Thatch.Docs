# Caching & build speed

Thatch runners give your jobs fast local caching and hot-staged container base
images out of the box. Standard GitHub Actions workflows benefit automatically,
and a few small workflow settings unlock the full speedup for Docker Buildx and
compiled languages.

## GitHub Actions cache

When Actions caching is enabled for your organisation, standard cache calls are
routed transparently to a host-local NVMe hot tier backed by site-local object
storage (~5 ms TTFB instead of round-tripping to GitHub's cloud cache).

You do **not** need custom action forks, extra secrets, or cache URL overrides.
Keep using standard actions:

- `actions/cache@v4`
- `Swatinem/rust-cache@v2`
- `actions/setup-node@v4` (`cache: npm`, `pnpm`, or `yarn`)
- `actions/setup-python@v5` (`cache: pip`) and `astral-sh/setup-uv`
- `actions/setup-go@v5` (`cache: true`, enabled by default)
- Docker BuildKit `type=gha` layer caching

Caches are isolated per GitHub organisation and repository using GitHub's signed
runtime token. If your organisation does not yet see local cache hits,
[contact support](../support/contact.md) to confirm Actions caching is turned on
for your installation.

## Hot-staged Docker images & host registry mirror

Every runner host runs a read-only container image mirror on
`100.64.251.1:5001` backed by local NVMe.

Inside every micro-VM, both `/etc/docker/daemon.json` and
`/etc/buildkit/buildkitd.toml` are preconfigured to check:

1. `100.64.251.1:5001` (host-local NVMe mirror)
2. `mirror.gcr.io`
3. Docker Hub (`docker.io`)

Docker uses the containerd image store with 10 concurrent layer
downloads/uploads, so private Docker Hub credentials are never sent to mirrors.

### Plain `docker pull`, `docker build`, and `services:`

Nothing extra is required. Refer to official Docker Hub library images by their
standard names (for example `ubuntu:24.04`, `debian:bookworm-slim`, `alpine`,
`node:24`, `python:3.12`, `rust:1-bookworm`, `postgres:16`) and Docker pulls
from the local mirror automatically without consuming Docker Hub pull quotas.

### Docker Buildx (`docker/setup-buildx-action`)

When you use `docker/setup-buildx-action@v3` with the default `docker-container`
driver, BuildKit runs inside its own container and does **not** inherit the
host VM's `/etc/docker/daemon.json`. Pass `driver-opts: network=host` and
`config-inline` so BuildKit uses the local mirror, and enable `type=gha` layer
caching so unchanged layers restore from Thatch's local Actions cache:

```yaml
- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v3
  with:
    driver-opts: network=host
    config-inline: |
      [registry."docker.io"]
        mirrors = ["100.64.251.1:5001", "mirror.gcr.io"]
      [registry."100.64.251.1:5001"]
        http = true

- name: Build image with BuildKit layer cache
  uses: docker/build-push-action@v6
  with:
    context: .
    push: false
    cache-from: type=gha,scope=my-app
    cache-to: type=gha,mode=max,scope=my-app
```

If you call `docker buildx build` directly instead of `docker/build-push-action`,
pass the same cache flags:

```bash
docker buildx build \
  --cache-from "type=gha,scope=my-app" \
  --cache-to "type=gha,mode=max,scope=my-app" \
  --load \
  .
```

If your organisation pulls a large public Docker Hub base image repeatedly and
wants it pre-staged on the host mirror, [contact support](../support/contact.md)
with the image name.

## Language recipes

### Rust

`clang`, `mold`, `lld`, `sccache`, and `cargo-nextest` are preinstalled on every
runner. Using `mold` as the linker alongside `Swatinem/rust-cache@v2` typically
cuts Rust build and test times by 30–45%:

```yaml
env:
  CARGO_TERM_COLOR: always
  CARGO_INCREMENTAL: 0
  CARGO_PROFILE_DEV_DEBUG: line-tables-only
  CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_LINKER: clang
  RUSTFLAGS: "-C link-arg=-fuse-ld=mold"

steps:
  - uses: actions/checkout@v4

  - uses: Swatinem/rust-cache@v2
    with:
      save-if: ${{ github.ref == 'refs/heads/main' || github.event_name == 'pull_request' }}

  - run: cargo nextest run --workspace
```

For multi-job Rust workflows, `RUSTC_WRAPPER=sccache` or a shared
`Swatinem/rust-cache@v2` key lets `check`, `clippy`, and `test` jobs reuse
compiled crates over the local cache.

### Node.js, TypeScript & Bun

Node.js 24 and Bun are preinstalled. Use `actions/setup-node@v4` with its
built-in `cache` option (or cache `~/.bun/install/cache` for Bun), and cache
framework build output such as `.next/cache` or `.turbo`:

```yaml
steps:
  - uses: actions/checkout@v4

  - uses: actions/setup-node@v4
    with:
      node-version: 24
      cache: npm # or pnpm / yarn

  - run: npm ci

  - uses: actions/cache@v4
    with:
      path: |
        .next/cache
        .turbo
      key: web-build-${{ hashFiles('package-lock.json') }}-${{ github.sha }}
      restore-keys: |
        web-build-${{ hashFiles('package-lock.json') }}-
```

### Python, Go & C/C++

- **Python:** Use `actions/setup-python@v5` with `cache: pip` or
  `astral-sh/setup-uv` with `enable-cache: true`. Both back onto Thatch's local
  Actions cache automatically.
- **Go:** `actions/setup-go@v5` caches module and build directories by default.
- **C / C++:** Use the preinstalled `clang`, `mold`, `ninja`, and `ccache`, and
  persist `~/.cache/ccache` with `actions/cache@v4`.

## Best practices

- **Scope cache keys cleanly.** Include your lockfile hash (`hashFiles('**/Cargo.lock')`,
  `hashFiles('**/package-lock.json')`) and a distinct BuildKit `scope=<image>`
  per Dockerfile so unrelated workflows do not evict each other's caches.
- **Skip redundant `apt-get` steps.** Check [The runner environment](environment.md)
  before installing compilers, linkers, or runtimes in your workflow.
- **Remember every VM is single-use.** Nothing on disk survives after a job
  finishes. Always carry reusable dependencies and build layers through
  `actions/cache` or BuildKit `type=gha`.
