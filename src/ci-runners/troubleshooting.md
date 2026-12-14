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

## A tool is missing

Language toolchains are not preinstalled. Add the setup action for your language.
See [The runner environment](environment.md).
