# Billing & allowance

## How minutes are counted

You are billed per job, in whole minutes, at the rate for the size you chose. See
the price table in [Choosing a size](sizes.md).

- The clock runs from when GitHub reports that your job started, to when it
  completed. Time spent waiting in the queue is not billed.
- Each job's time is rounded **up** to the next whole minute. A job that runs for
  61 seconds is billed for 2 minutes.
- A job is never billed for longer than its virtual machine was alive.
- Every job and every re-run attempt is billed on its own.

The clock starts when GitHub reports that your job has started on the runner, so time spent
waiting in the queue and starting the virtual machine is not billed.

## Where you see it

In the Portal, open **Runners** to see this month's runner charges, or open
**Cost & Usage** for the minutes and each job. See
[Usage & metering](../account/usage.md) and [Billing & invoices](../account/billing.md).

Completed jobs appear after billing settles,. Later
waivers and rounding can change the amount on your invoice.

## Monthly allowance

Thatch sets a monthly allowance of runner minutes on your account. The allowance
can be a number of minutes, or unlimited. It counts the same whole minutes that you
are billed for, and it resets with the billing month. Billing months follow New
Zealand time. See [Billing & invoices](../account/billing.md).

- **No allowance set:** your jobs wait in the queue. Nothing runs until an
  allowance is set.
- **Allowance used up:** new jobs wait in the queue until the next month or until
  the allowance is raised.

Runner minutes are enabled per account. A newly connected account has no allowance
yet, so [contact support](../support/contact.md) to turn runner minutes on, or to raise
your monthly allowance. Your allowance is not shown in the Console yet; support can
tell you where you stand.
