# Design notes

Implementation notes on the parts of Ancora that were hard to get right. For the overall design, see [RFC-0001](RFC-0001-durable-ai-runtime.md) and the [architecture review](RFC-0001a-architecture-review.md).

## Reconstructing a run's DAG from causality, not timestamps

A workflow is ordinary Python that decides at runtime what to schedule, so its DAG is emergent: the fan-out width comes from the input and the tail depends on the branch taken. Ancora reconstructs the executed graph from Temporal history.

Comparing timestamps to infer parallelism is unreliable: a fan-out can easily be drawn as a chain. Instead, Ancora reads Temporal's own causality. Every `ActivityTaskScheduled` event records the `workflow_task_completed_event_id` that commanded it. Activities sharing that id were decided together (a real fan-out); a later workflow task means the workflow only decided after earlier results were available. Columns are therefore exact, no layout heuristic is involved, and the graph is stable between polls. Retries collapse to one vertex, the critical path is computed from recorded durations, and human-approval gates are drawn as explicit stops.

## Keeping one trace across the compute boundary

Temporal's OpenTelemetry interceptor propagates context across the workflow → activity hop. A compute function, however, is pickled and shipped to another process, and OTel's ambient context does not travel with it, so its span would start a new root trace.

The W3C `traceparent` is injected into a plain dict, sent as data alongside the function, and re-extracted inside the worker. Context variables do not cross a thread-pool boundary either, so the local backend needs the same treatment. The result is a single trace from the API request down to the provider call.

## Exactly-once effects across a mid-effect crash

The idempotency inbox uses a unique key, so two rows for one effect are structurally impossible. The risk a crash introduces is the opposite case: an effect that started (row written as `pending`) but whose worker died before committing the result. A stale `pending` row is one a retry could re-fire. The chaos engine asserts that every guarded effect reached `done`, so a half-committed side effect fails the experiment.

## Failure detection vs. timeouts

Without heartbeats, a killed worker's activity is only noticed when `start_to_close` expires (up to 60 s). `run_node` heartbeats every 2 s under a ~6 s `heartbeat_timeout`, so a dead worker is detected in seconds while a slow one is never mistaken for dead. Measured failover improved roughly 9.5×.

This also fixed a latent bug: one policy declared a 30 s heartbeat timeout, but nothing emitted heartbeats, so any long-running node would have timed out spuriously.

## Durability is not liveness

Temporal guarantees that workflow state survives any worker failure. It cannot create progress without capacity: a stranded activity only completes if some worker polls its task queue. Ancora therefore runs a pool of activity workers so that killing one lets the others recover the work.

`SIGKILL` skips graceful deregistration and leaves orphaned worker-registry rows. A reaper prunes them so the fleet view reflects live capacity.

## `ActivityTaskStarted` is written lazily

Temporal writes the started event for an attempt only once the attempt reaches a terminal state. The attempt running right now, including one stranded on a just-killed worker, is absent from history, so history alone would show it as still queued.

The recovery view merges `describe().pending_activities` to see current state, and distinguishes three waits that look identical from the outside:

| State | Meaning |
| --- | --- |
| queued | waiting for a free worker |
| detecting | an attempt is stranded on a dead process, awaiting heartbeat timeout |
| backoff | waiting out the retry policy's backoff interval |
