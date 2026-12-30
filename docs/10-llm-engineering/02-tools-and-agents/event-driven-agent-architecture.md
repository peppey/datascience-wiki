# Event-Driven Agent Architecture

## TL;DR

An event-driven agent system initiates work in response to relevant changes in its environment, instead of repeatedly asking a language model what should happen next. Events allow independent agents to coordinate, make work resumable, and reduce unnecessary model calls.

## Events, Tasks, and Runs

These concepts should be distinguished:

| Concept | Meaning | Example |
|---|---|---|
| Agent | A persistent identity with a role and permissions | Code reviewer |
| Task | A requested outcome | Review a proposed change |
| Run | One concrete execution of a task | Review run for revision A |
| Event | A record of a fact that has occurred | Coding run completed |
| Command | A request for an action | Start a review |

An event describes something that happened. A command expresses what should happen. A command can fail or require approval; it is not evidence that an action succeeded.

## How It Works

Consider a coding agent, a review agent, and an orchestrator.

```text
Coding agent completes work
           │
           ▼
   coding.completed event
           │
           ▼
  Event handler checks rules
           │
           ▼
   Review task is queued
           │
           ▼
 Review agent executes task
           │
           ▼
    review.completed event
           │
           ▼
 Human decision requested
```

The events are produced by actual execution systems, not by a model claiming that work has finished. The event handler can route the next step deterministically. The review agent uses a model when judgment is needed.

An agent system can also emit events when a task fails, times out, is cancelled, or requires human approval. A scheduler can generate time-based events, such as a weekly project review becoming due.

## Example: Idempotent Event Handling

A completion notification may be delivered more than once. Processing it twice should not create two identical review tasks.

The following simplified Python example uses SQLite. It assumes that the event has already been authenticated, validated, and associated with an authorized project.

```python
import sqlite3

db = sqlite3.connect(":memory:")
db.execute("""
    CREATE TABLE tasks (
        id INTEGER PRIMARY KEY,
        event_id TEXT NOT NULL UNIQUE,
        project_id TEXT NOT NULL,
        title TEXT NOT NULL
    )
""")

def handle_event(event):
    if event["type"] != "coding.completed":
        return

    with db:
        db.execute("""
            INSERT INTO tasks (event_id, project_id, title)
            VALUES (?, ?, ?)
            ON CONFLICT(event_id) DO NOTHING
        """, (
            event["id"],
            event["project_id"],
            "Review completed coding run"
        ))

event = {
    "id": "evt-001",
    "type": "coding.completed",
    "project_id": "demo-project"
}

handle_event(event)
handle_event(event)

assert db.execute(
    "SELECT COUNT(*) FROM tasks"
).fetchone()[0] == 1
```

The unique constraint makes handling the same event idempotent. In production, the database would be durable rather than in memory; related state changes and task creation should be transactional. If equivalent events can have different IDs, an additional business-level uniqueness constraint, such as a review per run and revision, is needed.

The example queues a task; it does not execute the review or call a model.

## Why Not Ask the Orchestrator Continuously?

| Continuous model polling | Event-driven execution |
|---|---|
| Repeatedly queries agent status | Reacts to actual status changes |
| Can consume tokens while nothing happens | Invokes models when reasoning is needed |
| May lose track of earlier decisions | Can recover from persisted events and state |
| A model may infer incorrect status | Uses verifiable run outcomes |

Polling a provider may still be necessary when it offers no event notification interface. A deterministic polling process can detect changes and emit events without repeatedly invoking a language model.

## Design Considerations

- **Durability:** Persist events and unfinished tasks so they survive restarts.
- **Idempotency:** Repeated delivery should not duplicate side effects.
- **Ordering:** Late or out-of-order events must not overwrite newer state. Associate evidence with an exact revision.
- **Failure handling:** Use bounded retries and make permanent failures visible.
- **Authorization:** Validate event origins and project scope. An event must never bypass permissions or human approval.
- **Observability:** Include event IDs, task IDs, run IDs, timestamps, and correlation IDs so the workflow can be reconstructed.

A small agent application can begin with a local database, a scheduler, and a background worker. It does not need a large distributed messaging platform. A broker such as Kafka or a managed queue becomes useful when multiple independent services, higher throughput, or distributed execution justify the added complexity.

## Further Reading

- [Event-driven architecture style](https://learn.microsoft.com/en-us/azure/architecture/guide/architecture-styles/event-driven)
- [Publisher-subscriber pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/publisher-subscriber)
- [SQLite UPSERT](https://sqlite.org/lang_upsert.html)
