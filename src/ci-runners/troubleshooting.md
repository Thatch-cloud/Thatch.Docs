# Troubleshooting

## My job is stuck queued

A job that stays queued is waiting. Check these in order:

1. **GitHub isn't connected.** Open **Runners** in the Portal and connect, or link, your
   organisation. See [Connecting GitHub](connecting-github.md). The GitHub app can also
   be suspended or removed on GitHub; install it again if so.
2. **The label is wrong.** It must be exactly one of the labels in
   [Choosing a size](sizes.md), for example `thatch-2vcpu-ubuntu-2404`. A typo or an
   unlisted size is never picked up.
3. **You are at your concurrent-job limit.** Jobs start as earlier ones finish. See
   [Limits](limits.md).
4. **No monthly allowance, or it is used up.** Runner minutes are turned on per
   account by support. See
   [Billing & allowance](billing.md).
5. **A large size is waiting for a free slot.** Larger sizes run on fewer machines.
   Try a smaller size to check.

If none of these fit, [contact support](../support/contact.md) with the link to
the job.

## "Unknown label" or no runner picks up my job

Use the exact label `thatch-<N>vcpu-ubuntu-2404` with a size from the table. See
[Choosing a size](sizes.md).

## Connecting GitHub fails

See [If it doesn't work](connecting-github.md#if-it-doesnt-work).

## The job is stopped partway

Check the job log for the time limit. See [Limits](limits.md).

## A tool or specific version is missing

Common toolchains (Rust, Node.js, Bun, Python, Go) and linkers (`clang`, `mold`,
`lld`) are preinstalled. If your workflow needs a different version or an extra
package, add the relevant setup action or install it with `sudo apt-get`. See
[The runner environment](environment.md).

## Cache restores or Docker builds seem slow

- **Docker Buildx (`setup-buildx-action`):** Pass `driver-opts: network=host`
  and `config-inline` pointing `docker.io` at `100.64.251.1:5001`, plus
  `type=gha` layer caching.
- **Actions cache:** Confirm your workflow uses `actions/cache@v4` (or a setup
  action's `cache:` option) and [contact support](../support/contact.md) if
  local caching is not yet enabled for your organisation.

See [Caching & build speed](caching-and-speed.md) for copy-paste examples.
