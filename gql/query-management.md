# Query Management

## Overview

Most GQL queries are executed as **real-time operations**: results are returned to the client once execution is complete and are not stored on the server. A few long-running operations run as **background tasks** instead, returning a `task_id` immediately while the work continues on the server.

The system tracks both real-time queries and tasks, providing commands to list and cancel running queries and to monitor, stop, or delete tasks.

## Real-time Queries

### Showing Queries

Lists all currently running queries across all connections. This command is never blocked by concurrency limits.

```gql
SHOW QUERIES

-- Equivalent
TOP QUERIES

-- Shorthand
TOP
```

Returns a table with the following columns:

| Field | Description |
| -- | -- |
| `query_id` | The unique identifier of the query (e.g., `q1`, `q2`), or a Bolt connection holding a query slot (e.g., `bolt-17`). |
| `query_text` | The query text, truncated to 100 characters. |
| `start_time` | The time the query started executing (or when the Bolt slot was acquired). |
| `duration_ms` | How long the query or held Bolt slot has been active, in milliseconds. |
| `status` | Current state: `running`, `canceling`, or for Bolt connections, what the connection holds (open result or open transaction), user, client address, and wait duration. |

### Killing Queries

Cancels a running query by its ID. The query transitions to `canceling` status and stops at the next cancellation checkpoint. For a Bolt connection ID (`bolt-N`), `KILL` closes the connection, cancels any running statement, releases unread results, rolls back any open transaction, and frees its query slot immediately.

```gql
KILL QUERY 'q1'
KILL 'bolt-17'
```

Use `SHOW QUERIES` to find the `query_id` of the query or Bolt connection you want to stop.

## Background Tasks

Tasks are created only by the operations listed below; there is no way to submit an arbitrary query as a background task.

| Operation | Task type | When it becomes a task |
| -- | -- | -- |
| `CALL algo.*.write()` | `algorithm` | Always. Write-mode algorithms compute and write back in the background. |
| `CREATE GRAPH … AS COPY OF …` | `copy_graph` | Always. The target graph stays in `COPYING` status until the copy finishes. |
| `COMPACT GRAPH … ASYNC` | `compact_graph` | Only with the `ASYNC` keyword. Without it, compaction runs synchronously and blocks the session. |

### Showing Tasks

List all tasks:

```gql
SHOW TASKS
```

| Field | Description |
| -- | -- |
| `task_id` | Unique task identifier (e.g., `task_550e8400-...`). |
| `type` | Task type: `algorithm`, `copy_graph`, or `compact_graph`. |
| `query` | The query or command that created the task. |
| `status` | Current status: `pending`, `running`, `completed`, `failed`, or `cancelled`. |
| `started_at` | When the task started executing. |
| `progress` | Completion percentage (0–100). |

Show a specific task:

```gql
SHOW TASK 'task_550e8400-e29b-41d4-a716-446655440000'
```

### Stopping a Task

Cancel a running task:

```gql
STOP 'task_550e8400-e29b-41d4-a716-446655440000'
```

### Deleting a Task

Remove a task from the registry and delete its result files:

```gql
DELETE TASK 'task_550e8400-e29b-41d4-a716-446655440000'
```

## Query Defaults

| Setting | Default | Description |
| -- | -- | -- |
| Query timeout | 30 seconds (driver) | The query timeout is set by the client driver (default 30 seconds). If the client sends no timeout, the server falls back to its `-default-timeout` flag (default 5 minutes). |
| Server-wide concurrent queries | `2 × CPU cores` (min 16) | Maximum concurrent queries across all graphs (`-max-concurrent-queries` / `server.max_concurrent_queries`). |
| Per-graph concurrent queries | Matches server-wide limit | Maximum concurrent queries on one graph (`-max-concurrent-queries-per-graph` / `server.max_concurrent_queries_per_graph`). Set lower on multi-graph servers to prevent one graph from taking every slot. |
| Per-user held query slots | `0` (off) | Optional cap on query slots one account may hold across open transactions and unread Bolt results (`-max-held-query-slots-per-user` / `server.max_held_query_slots_per_user`). |
| Write concurrency slots | 4 | Maximum concurrent write queries (e.g., `INSERT`, `DELETE`, `SET`). |

When all slots are occupied, new queries wait until a slot becomes available or fail with `RESOURCE_EXHAUSTED` naming the limiting setting. Administrative commands (`SHOW QUERIES`, `KILL QUERY`, `SHOW TRANSACTIONS`, `STOP`/`KILL TRANSACTION`, `RESET TRANSACTIONS`) use 4 reserved admin slots on both gRPC and Bolt so operators can inspect and stop saturated workloads.
