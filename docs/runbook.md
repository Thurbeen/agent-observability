# Runbook

Each section matches one alert in `rules/fleet.rules.yml` or
`rules/agents.rules.yml`. In the Fleet alerts, the `job` label names the
Fleet manager. Run every `fleet` command with the same `--config` as that
manager.

## FleetNotReconciling

The manager recorded no object reconcile for 10 minutes, or its metrics
stopped arriving. `fleet up` sweeps every second by default, and VEGA's Task
always exists, so a healthy manager never goes quiet.

1. Check that `fleet up` runs, for example with your service manager's status
   command. Read its stderr for `warning: telemetry is off`.
2. If `fleet up` runs, check the export path. The collector must be up, and
   `OTEL_EXPORTER_OTLP_ENDPOINT` must point at it with an `http://` URL.
3. If the metrics arrive but stay flat, look for a stuck reconcile in the
   **Fleet traces** dashboard. A `reconcile pass` span that never ends shows a
   blocked sweep.

The alert stops one day after the last sample. A manager that is gone for
good stops alerting then.

## FleetReconcileErrors

More than 5% of object reconciles ended with the outcome `error` for 15
minutes. An error is a store or adapter failure, not an Unknown observation.

1. Open **Fleet overview**, panel *Reconcile problems*, to find the
   controller.
2. Open **Fleet traces**, panel *Errors*, for the failing objects.
3. Read the manager's stderr for the error text. Fleet never exports error
   text as telemetry.

## FleetLeaseLost

A reconcile ended because another process holds the manager lease. Two
managers share one store, or a manager paused longer than its lease.

1. Make sure exactly one `fleet up` runs for each store.
2. If one manager runs, check the host for long pauses, such as suspend or
   swap pressure. Raise `--lease-ttl-ms` if the pauses are expected.

## FleetEffectsFailing

An effect ended with the outcome `failed`. The `fleet_effect` label names
the effect: spawn, brief, deliver, release or markReady.

1. Find the object in **Fleet traces**, panel *Effects*. Filter on the
   failed outcome.
2. Run `fleet get task NAME` and read its conditions.
3. A failed spawn or release usually comes from the runtime (the session
   host). A failed markReady comes from the forge.

## FleetEffectOutcomesUnknown

Fleet could not observe the outcome of three or more effects in 30 minutes.
Fleet persists each effect's intent first, and it recovers a missing receipt
by observing the effect's key. It never repeats the effect blindly. Repeated
unknown outcomes mean the runtime or the forge does not answer.

1. Check that the runtime host is reachable: the Task condition
   `HostReachable`.
2. Find the effects in **Fleet traces**, panel *Effects*.

## FleetForgeThrottled

A forge throttled Fleet's change polls for about 30 minutes. Fleet defers
the next polls to that host, so ChangeRequest updates arrive late.

1. Open **Fleet forge polling** to see the call rate per host.
2. Check whether other tools share the same forge account and its rate
   limit.
3. Reduce the number of open ChangeRequests that Fleet follows, or wait for
   the limit to reset.

## FleetForgeNotLoggedIn

Change polls fail with `notLoggedIn` or `refused`. These outcomes do not
recover on their own.

1. Check the forge CLI login on the manager's host, for example
   `gh auth status`, as the user that runs `fleet up`.
2. Check that the account can read the repository of the change.

## FleetForgeUnanswered

More than half of the polls to one forge host got no answer for 15 minutes:
`timeout`, `incomplete`, `unreadable` or `unavailable`. Fleet treats each
one as Unknown, never as absence, so no ChangeRequest moves on a missing
answer.

1. Check the forge's status page and the network path from the manager.
2. Open **Fleet forge polling**, panel *Polls by host and outcome*, for the
   exact outcome.

## FleetInboxBacklog

Inbox entries waited for about an hour. Fleet delivers an entry only when the
Task's session is idle. A worker that never goes idle keeps its entries.

1. Fleet exports the depth without a Task attribute. Find the Task in
   **Fleet traces**, panel *Effects*, with `effect deliver` spans, or run
   `fleet list task`.
2. Check the Task's session. If it is busy on purpose, the backlog is
   expected.

## FleetSessionsLost

A Task's session has been `Lost` for 5 minutes: the runtime still holds the
session, but its agent's window is gone. Fleet revives a lost session at
once and again every 30 seconds; after three revives it raises
`NeedsAttention/ReviveFailed` on the Task.

1. Run `fleet list task` and find the Tasks whose session state is `Lost`.
2. Run `fleet get task <name>` and read the `SessionLost` and
   `NeedsAttention` conditions.
3. If every session on one place went lost at once, check that the
   multiplexer server on that place still runs.

## FleetTasksStalled

A Task has been `Stalled` for 5 minutes: its spawn or brief attempts are
exhausted. A stalled Task waits for a person.

1. Run `fleet get task <name>` and read the `NeedsAttention` condition and
   the last spawn or brief outcome.
2. Fix the cause (a missing harness, a place that cannot be reached, a
   workspace that cannot be made), then delete the Task and apply it again.

## AgentSpendHigh

The agents Fleet launched reported more than $10 of cost in the last hour,
across every Task. Only Claude Code reports a cost; Codex's tokens do not
count toward it.

1. Open **Agent usage**, panel *Top Tasks*, over the last hour, to find the
   Tasks that spent it, and *Cost by model* to see whether a costlier model
   did.
2. Check *Cache reads* for the agent. A low share means each turn sends its
   context again at the full input price.
3. Run `fleet get task <name>` for the top Task. A Task that loops on the
   same step keeps spending without progress. `fleet pause <name>` stops its
   agent until a message or `fleet attach --wake` resumes it.

To change the budget, edit the `> 10` in `rules/agents.rules.yml` and the
expected values in `rules/tests/agents.rules.test.yml`.

## AgentTaskOverBudget

One Fleet Task's agent reported more than $25 of cost in the last day. The
`fleet_task` label names it.

1. Run `fleet get task <name>` and read its brief, amendments and phase. A
   long brief with many amendments costs more by design.
2. Open **Agent usage**, panel *Top Tasks*, to compare its cost with its
   commits and pull requests. A Task that spends with no commit is the one
   to look at.
3. If it is stuck, `fleet pause <name>` stops it spending. Send it a
   narrower instruction with `fleet send`, or delete it with
   `fleet delete task <name>`.

To change the budget, edit the `> 25` in `rules/agents.rules.yml` and the
expected values in `rules/tests/agents.rules.test.yml`.
