# Event-Driven Architecture for Multi-Agent Systems

## Core Concepts

### Event Bus Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      EVENT BUS                          │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐    │
│  │ Topic 1 │  │ Topic 2 │  │ Topic 3 │  │ Topic N │    │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘    │
└─────────────────────────────────────────────────────────┘
        ▲               ▲               ▲
        │ pub           │ pub           │ pub
        │               │               │
   ┌────┴────┐    ┌─────┴─────┐   ┌─────┴─────┐
   │ Planner │    │ Executors │   │ Verifier  │
   └─────────┘    └───────────┘   └───────────┘
        │               │               │
        ▼ sub           ▼ sub           ▼ sub
┌─────────────────────────────────────────────────────────┐
│                      EVENT BUS                          │
└─────────────────────────────────────────────────────────┘
```

### Event Schema

```json
{
  "event_id": "uuid",
  "event_type": "TaskCreated|TaskCompleted|VerificationResult",
  "timestamp": "ISO8601",
  "source_agent": "agent_id",
  "version": 1,
  "correlation_id": "workflow_uuid",
  "payload": { },
  "metadata": {
    "retry_count": 0,
    "ttl": 3600
  }
}
```

## Event Types and Handlers

### System Events

| Event Type | Published By | Subscribed By | Purpose |
|------------|--------------|---------------|---------|
| `WorkflowStarted` | Orchestrator | All | Initialize workflow |
| `WorkflowCompleted` | Orchestrator | Logger, Metrics | Finalize workflow |
| `SystemError` | Any | ErrorHandler | Handle failures |

### Task Events

| Event Type | Published By | Subscribed By | Purpose |
|------------|--------------|---------------|---------|
| `PlanCreated` | Planner | Orchestrator | Plan ready |
| `TaskAssigned` | Orchestrator | Executor | Work assignment |
| `TaskStarted` | Executor | Metrics | Track progress |
| `TaskCompleted` | Executor | Verifier, Logger | Task done |
| `TaskFailed` | Executor | Orchestrator | Task failed |

### Verification Events

| Event Type | Published By | Subscribed By | Purpose |
|------------|--------------|---------------|---------|
| `VerificationStarted` | Verifier | Metrics | Begin verification |
| `VerificationPassed` | Verifier | Orchestrator | Success |
| `VerificationFailed` | Verifier | Planner, Orchestrator | Failure |

## Implementation Patterns

### Publisher Pattern

```python
class EventPublisher:
    def publish(self, event_type: str, payload: dict, correlation_id: str):
        event = {
            "event_id": str(uuid4()),
            "event_type": event_type,
            "timestamp": datetime.utcnow().isoformat(),
            "source_agent": self.agent_id,
            "version": 1,
            "correlation_id": correlation_id,
            "payload": payload,
            "metadata": {
                "retry_count": 0,
                "ttl": 3600
            }
        }
        self.event_bus.publish(event)
        return event["event_id"]
```

### Subscriber Pattern

```python
class EventSubscriber:
    def __init__(self, event_types: list):
        for event_type in event_types:
            self.event_bus.subscribe(event_type, self.handle_event)

    def handle_event(self, event: dict):
        handler = getattr(self, f"on_{event['event_type']}", None)
        if handler:
            try:
                handler(event)
                self.ack(event["event_id"])
            except Exception as e:
                self.nack(event["event_id"], str(e))
```

### Saga Pattern for Long-Running Workflows

```python
class WorkflowSaga:
    """
    Coordinates multi-step workflows with compensation on failure.
    """

    def __init__(self, correlation_id: str):
        self.correlation_id = correlation_id
        self.steps_completed = []

    def execute_step(self, step: str, action: callable, compensate: callable):
        try:
            result = action()
            self.steps_completed.append((step, compensate))
            return result
        except Exception as e:
            self.rollback()
            raise

    def rollback(self):
        for step, compensate in reversed(self.steps_completed):
            try:
                compensate()
            except Exception:
                # Log but continue rollback
                pass
```

## Reliability Patterns

### Event Replay

Store all events for replay capability:

```python
class EventStore:
    def append(self, event: dict):
        """Immutable append to event log."""
        self.log.append(event)

    def replay_from(self, timestamp: str, correlation_id: str = None):
        """Replay events from a point in time."""
        events = self.log.filter(
            timestamp__gte=timestamp,
            correlation_id=correlation_id
        )
        for event in events:
            self.event_bus.republish(event)
```

### Idempotency

Ensure handlers can safely process same event multiple times:

```python
class IdempotentHandler:
    def __init__(self):
        self.processed_events = set()

    def handle(self, event: dict):
        event_id = event["event_id"]
        if event_id in self.processed_events:
            return  # Already processed

        self._do_handle(event)
        self.processed_events.add(event_id)
```

### Dead Letter Queue

Handle events that fail repeatedly:

```python
class DeadLetterQueue:
    MAX_RETRIES = 3

    def handle_failed_event(self, event: dict, error: str):
        retry_count = event["metadata"]["retry_count"]

        if retry_count < self.MAX_RETRIES:
            event["metadata"]["retry_count"] += 1
            self.event_bus.republish(event, delay=self.backoff(retry_count))
        else:
            self.dead_letter.append({
                "event": event,
                "error": error,
                "timestamp": datetime.utcnow().isoformat()
            })
            self.alert(f"Event {event['event_id']} moved to DLQ")
```

## Workflow Example

### Complete Event Flow

```
1. User Request → Orchestrator
   │
   ├─► Orchestrator publishes: WorkflowStarted
   │
   ▼
2. Planner subscribes to WorkflowStarted
   │
   ├─► Planner creates plan
   ├─► Planner publishes: PlanCreated
   │
   ▼
3. Orchestrator subscribes to PlanCreated
   │
   ├─► Orchestrator assigns tasks
   ├─► Orchestrator publishes: TaskAssigned (x N)
   │
   ▼
4. Executors subscribe to TaskAssigned
   │
   ├─► Each Executor processes assigned task
   ├─► Each publishes: TaskCompleted or TaskFailed
   │
   ▼
5. Verifier subscribes to TaskCompleted
   │
   ├─► Verifier collects all results
   ├─► When all complete, verifies
   ├─► Publishes: VerificationPassed or VerificationFailed
   │
   ▼
6a. VerificationPassed → Orchestrator
    │
    ├─► Orchestrator publishes: WorkflowCompleted
    ├─► Returns result to user

6b. VerificationFailed → Planner
    │
    ├─► Planner re-plans with feedback
    ├─► Publishes: PlanCreated (iteration)
```

## Monitoring Events

### Metrics to Track

| Metric | Description |
|--------|-------------|
| `events_published` | Count by type, agent |
| `events_processed` | Count by type, agent |
| `event_latency` | Time from publish to process |
| `dlq_size` | Dead letter queue depth |
| `retry_rate` | Events requiring retry |

### Correlation Tracing

Track complete workflow execution:

```json
{
  "trace_id": "workflow_uuid",
  "spans": [
    {
      "span_id": "uuid",
      "operation": "PlanCreated",
      "start_time": "ISO8601",
      "end_time": "ISO8601",
      "agent": "Planner",
      "parent_span_id": null
    },
    {
      "span_id": "uuid",
      "operation": "TaskAssigned",
      "start_time": "ISO8601",
      "end_time": "ISO8601",
      "agent": "Orchestrator",
      "parent_span_id": "previous_span_id"
    }
  ]
}
```

## Best Practices

### Event Design

1. **Events are facts**: Immutable records of what happened
2. **Past tense naming**: `TaskCompleted` not `CompleteTask`
3. **Self-contained**: Include all necessary context
4. **Versioned**: Schema can evolve

### Subscription Design

1. **Specific subscriptions**: Subscribe to needed events only
2. **Idempotent handlers**: Safe to process twice
3. **Bounded context**: Don't leak internal details
4. **Graceful degradation**: Handle missing events

### Ordering Guarantees

1. **Single partition**: Order preserved per correlation_id
2. **Multiple agents**: No global order guarantee
3. **Sequence numbers**: Use for strict ordering needs
4. **Compensating events**: Handle out-of-order scenarios
