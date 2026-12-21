# Queue

Many tasks, or _jobs_, don't need to happen while a visitor waits for a page. Sending notification emails is the most common: Flarum Subscriptions, Friends of Flarum Follow Tags and IanM Follow Users are just a few extensions that send them. A queue lets the request hand those jobs off, and a separate process, a _worker_, runs them in the background.

## Which queue should I use?

| Forum                         | Queue                                                                   | What it needs                                                                                         |
| ----------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Local development and testing | `sync`, the default                                                     | Nothing                                                                                               |
| Small forums                  | `database`, built into Flarum                                           | The [scheduler](scheduler.md)'s cron job                                                              |
| Medium forums                 | Redis, with [FoF Redis](https://github.com/FriendsOfFlarum/redis)       | A Redis-compatible server, such as Redis or Valkey, and a `php flarum queue:work` worker kept running |
| Large and enterprise forums   | Horizon, with [FoF Horizon](https://github.com/FriendsOfFlarum/horizon) | FoF Redis, plus Horizon's supervised workers                                                          |

Every production forum should use at least the `database` queue. It is built into Flarum and needs only the cron job that the scheduler uses anyway.

### Why not `sync` in production?

The `sync` driver runs every job immediately, inside the request that queued it. A member who posts a reply waits while Flarum sends an email to everyone following the discussion, and the request holds its database connection the whole time. As the forum grows, replies get slower, and on hosts that limit how many database connections can be open at once, the limit is reached sooner.

That is why the admin dashboard warns when a forum uses `sync` with debug mode off: see [Dashboard warnings](#dashboard-warnings).

## How do I set up a queue?

Since Flarum 2.x, the `database` queue driver is built into Flarum core — no additional extension is required. It re-uses the [scheduler](scheduler.md) to process jobs: every minute, the scheduler starts a worker that runs the waiting jobs and then stops. From Flarum 2.1.1, only one such worker runs at a time: while one is still busy, later minutes leave it to finish. Each one stops taking new jobs after just under 5 minutes, so a fresh one starts at the next minute.

1. Set up the scheduler's cron job first, as the [scheduler guide](scheduler.md) explains, so that it runs **every minute**. The admin dashboard's status widget shows the scheduler as **Active** once it has run.
2. Then set the `queue` driver to `database` in your `config.php`:

```php
'queue' => [
    'driver' => 'database',
],
```

Do it in this order: without the cron job, jobs wait in the queue and are never run, so emails are not sent. Jobs now run in the background, up to a minute after they are queued.

From Flarum 2.1.1, a job that a worker has started is handed to another worker only once it has had 15 minutes and 30 seconds, or 30 seconds longer than the **Job Timeout** set on the [Advanced page](admin.md#queue) if that is longer, in case its worker died. If you run workers yourself with a longer `--timeout`, raise the Job Timeout to match, or a job that is still running can be given to a second worker.

### Redis and Horizon

When a forum outgrows the database queue, two extensions build on top of Flarum's queue:

- **[FoF Redis](https://github.com/FriendsOfFlarum/redis)** moves the queue (and, optionally, the cache, sessions and settings) onto a Redis-compatible server such as Redis or Valkey. Jobs are processed by the standard `php flarum queue:work` worker, but against Redis instead of the database — faster, and it keeps this load off your database. Failed jobs are kept in Redis too.
- **[FoF Horizon](https://github.com/FriendsOfFlarum/horizon)** builds on FoF Redis (it requires it) and adds [Laravel Horizon](https://laravel.com/docs/horizon) on top: supervised, auto-balancing worker processes in place of a single `queue:work`, plus a full real-time dashboard showing throughput, wait times, job history, and per-queue metrics. It also enriches the admin queue widget with worker and status information. Choose Horizon when you're running at a scale where you want to tune worker pools per queue and watch the queue's health in detail.

Both integrate with the monitoring, failed-job, pausing and named-queue features described below.

## Monitoring the queue

Whenever a real queue driver is active (anything other than `sync`), the admin dashboard shows a **queue widget** with an at-a-glance overview:

- **Pending** — jobs waiting to be processed (including jobs scheduled for later).
- **Reserved** — jobs a worker has picked up and is currently running.
- **Failed** — jobs that exhausted their retries. When there are failures, this tile becomes a button that opens the failed-jobs view.

The widget is not shown on the `sync` driver, because there is no queue to monitor — jobs run inline.

Queue-backed extensions can enrich this widget. [FoF Horizon](https://github.com/FriendsOfFlarum/horizon), for example, adds worker-process, throughput and status tiles and links through to its full dashboard, all on the same card.

## Dashboard warnings

From Flarum 2.1.1, the admin dashboard warns about the queue when something needs your attention:

- **Jobs run while visitors wait**: the forum uses the `sync` driver. The warning says whether Flarum has a recent record of the scheduler running, so you know whether to set up its cron job before switching to the `database` queue. It is not shown on the dashboard while debug mode is on, since that is usually a local install, but the [Advanced page](admin.md#queue) always shows it.
- **Queued jobs are not being processed**: the forum uses the `database` driver, a job has been waiting for at least 5 minutes, and no queue worker is running. Set up or fix the scheduler's cron job, or the worker you run yourself.
- **Queued jobs are falling behind**: the forum uses the `database` driver and a job has been waiting for at least 5 minutes, although a worker is running. The worker may be busy, or may not process that job's queue at all.

Both warnings name the job's queue. The worker the scheduler starts only processes the `default` queue, so jobs that an extension routes to a [named queue](#named-queues) need a worker of their own. Otherwise, check `storage/logs` for errors from the worker. If the queue falls behind often, the forum may have outgrown the database queue: see [Which queue should I use?](#which-queue-should-i-use).

A job counts from when it became due, so a job scheduled for later doesn't count while it waits for its time. Jobs on [paused queues](#pausing-a-queue) are left out. Every worker records that it is running, whether the scheduler, a process manager or `queue:listen` started it, and a worker busy with a long job counts as running until that job's timeout.

## Failed jobs

A job that throws an exception is retried up to its configured number of attempts; once those are exhausted it is recorded as **failed** rather than lost. Failed jobs can be inspected and managed both from the admin dashboard and the command line.

From the **Failed** tile in the dashboard widget you can:

- read each job's exception and details,
- **retry** a single job (it is pushed back onto its queue),
- **delete** a single job,
- **retry all** failed jobs at once.

The same is available from the command line:

```sh
php flarum queue:failed        # list failed jobs
php flarum queue:retry {id}    # retry one failed job (or `all`)
php flarum queue:forget {id}   # delete one failed job
php flarum queue:flush         # delete all failed jobs
```

Where failed jobs are stored depends on the driver: the built-in `database` driver keeps them in the `queue_failed_jobs` table, while other drivers store them in their own backend (FoF Redis, for instance, keeps them in Redis).

## Pausing a queue

You can temporarily stop a queue from processing jobs without stopping the worker — useful during maintenance, a deploy, or when an extension is misbehaving. Paused jobs stay queued and resume processing when you unpause.

### From the admin panel

The admin panel's [Advanced page](admin.md#the-advanced-page) has a queue-pause control whenever the forum uses a driver other than `sync`. Toggling it pauses (and resumes) job processing for the forum.

### From the command line

```sh
# Pause the default queue
php flarum queue:pause

# Pause a specific queue (optionally prefixed with a connection)
php flarum queue:pause emails
php flarum queue:pause redis:emails

# Pause every queue on the connection
php flarum queue:pause --all
```

```sh
# Resume ALL paused queues (bare command)
php flarum queue:resume

# Resume a specific queue
php flarum queue:resume emails

# Resume every queue on the connection
php flarum queue:resume --all
```

A bare `queue:resume` (no queue name) resumes everything that is currently paused, including a connection-wide pause. To resume just one queue, name it.

:::info

Workers evaluate whether a queue is paused using code loaded when they started. After enabling this on an existing install, run `php flarum queue:restart` once so running workers pick up the change.

:::

Pausing and resuming are recorded in the [audit log](extensions/audit.md) (as `queue.paused` / `queue.resumed`, with the affected connection and queue) whenever the Audit extension is enabled, whether the action came from the admin panel or the command line.

## Named queues

Jobs are not all equal — a time-sensitive notification should not sit behind a slow bulk export. Flarum (and the queue drivers) support **multiple named queues** so you can separate and prioritise work.

Route a job class onto a named queue with the `Queue` extender in your `extend.php`:

```php
use Flarum\Extend;

return [
    (new Extend\Queue())
        ->route(\Your\Extension\Jobs\SendExportJob::class, 'exports'),
];
```

Every instance of that job class is then dispatched onto the `exports` queue, without changing the code that dispatches it. You can route as many job classes as you like.

Routing a base or abstract class covers all of its subclasses, so a family of related jobs can be sent to one queue by routing their shared parent:

```php
(new Extend\Queue())
    ->route(\Your\Extension\Jobs\AbstractExportJob::class, 'exports'),
```

If a job matches more than one route through its class hierarchy, the most specific one wins — a route on the job's own class overrides one on a parent. An explicit queue passed when the job is dispatched always takes precedence over any route.

You then run a worker across the queues you care about, in priority order — each queue is fully drained before the next:

```sh
php flarum queue:work --queue=notifications,default,exports
```

Admin tooling — the dashboard widget and per-queue pausing — reads a registry of known queue names (`flarum.queue.queues`, which defaults to `['default']`). An extension that routes jobs to its own named queues appends them to that registry so they are covered. Refer to the extension's documentation (e.g. FoF Redis / FoF Horizon) for how to declare additional queues.
