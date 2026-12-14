# Limits

## Concurrent jobs

Your account has a limit on how many jobs run at the same time. Extra jobs wait in
the queue and start as earlier ones finish.

[[CONFIRM: concurrent jobs. The default in code is 2 jobs per account; production may differ, and Thatch can set a different limit per account.]]

## Job time limit

A job that runs too long is stopped and its virtual machine is destroyed. The time
is counted from when the machine is assigned to your job, so it includes boot.

[[CONFIRM: job time limit. The default in code is 6 hours; production may differ.]]

In GitHub the job then fails, usually reported as the runner losing communication.
It is billed up to the time limit, never beyond it.

## Sizes

Only the sizes listed in [Choosing a size](sizes.md) are available. A label for a
size that does not exist is not run and the job stays queued in GitHub. See
[Troubleshooting](troubleshooting.md).

In GitHub the job shows "Waiting for a runner to pick up this job". GitHub cancels a
job that has waited in the queue for 24 hours.

## Organisations only

Thatch runners work with GitHub organisations, not personal accounts.

For other limits, see [Rate limits & quotas](../api/limits.md).
