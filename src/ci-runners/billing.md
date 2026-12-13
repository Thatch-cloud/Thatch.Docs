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

[[CONFIRM: whether virtual machine boot time before the job starts is included in the billed minutes. The code starts the clock at the job's started time as reported by GitHub.]]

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

[[CONFIRM: how a customer asks for or raises an allowance, and whether any default allowance is given on sign-up. Customers cannot currently see their allowance in the Portal.]]
