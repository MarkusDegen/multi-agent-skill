# State Management in Multi-Agent Systems

## The State Problem

Implicit shared context is the source of 36.94% of MAS failures (inter-agent misalignment).

**Rule: If state is not inspectable, it is not real.**

## 12 Factor Agents: Unified State (Factor 5/6)

The 12 Factor Agents framework emphasizes unifying execution state and business state to enable Launch/Pause/Resume.

### The Problem with Separate States

Many systems maintain execution state (what step we're on) separately from business state (what work we've done). This creates:
- Sync issues between states
- Difficulty pausing/resuming
- Lost context on recovery
- Complex debugging

### Unified State Schema

Combine execution and business state into single source of truth:

```json
{
  "workflow_id": "uuid",
  "status": "running|paused|completed|failed",

  "execution_state": {
    "current_step": "verify",
    "next_step": "report",
    "waiting_for": null,
    "retry_config": {
      "attempts": 1,
      "max_attempts": 3,
      "backoff_ms": 1000
    },
    "pause_reason": null
  },

  "business_state": {
    "messages": [
      {"role": "user", "content": "Deploy v2.3.1"},
      {"role": "assistant", "content": "Planning deployment..."}
    ],
    "tool_calls": [
      {"id": "tc_1", "name": "list_services", "arguments": {}}
    ],
    "tool_results": [
      {"tool_call_id": "tc_1", "result": {"services": ["api", "web"]}}
    ],
    "decisions_made": [
      {"decision": "deploy_strategy", "value": "rolling", "reason": "zero downtime"}
    ],
    "artifacts_produced": [
      {"type": "plan", "path": "/plans/deploy_v2.3.1.json"}
    ]
  },

  "timestamps": {
    "created": "2026-01-16T10:00:00Z",
    "last_updated": "2026-01-16T10:05:00Z",
    "paused_at": null,
    "resumed_at": null
  }
}
```

### Benefits of Unified State

| Benefit | How |
|---------|-----|
| **Pause anywhere** | All context preserved in one object |
| **Resume exactly** | No state reconstruction needed |
| **Debug easily** | Single place to inspect |
| **Replay possible** | Business state is complete history |

## 12 Factor Agents: Stateless Reducers (Factor 12)

Agent logic as pure functions: (state, event) → new_state

### Why Reducers?

Traditional approach (stateful):
```python
# BAD: Mutates state in place, hard to debug
class Agent:
    def process(self, event):
        self.state["messages"].append(event)  # Mutation!
        self.state["step"] = self.decide_next()
```

Reducer approach (stateless):
```python
# GOOD: Pure function, no side effects
def agent_reducer(state: dict, event: dict) -> dict:
    new_state = deepcopy(state)
    new_state["business_state"]["messages"].append(event["data"])
    new_state["execution_state"]["next_step"] = decide_next(new_state)
    return new_state
```

### Event Types for Reducers

```python
EVENT_TYPES = {
    "USER_INPUT": "User provided input",
    "PLAN_CREATED": "Planner produced a plan",
    "TASK_STARTED": "Executor began a task",
    "TASK_COMPLETED": "Executor finished a task",
    "TASK_FAILED": "Executor encountered error",
    "VERIFICATION_PASSED": "Verifier approved results",
    "VERIFICATION_FAILED": "Verifier found issues",
    "HUMAN_INPUT_REQUESTED": "Agent needs human decision",
    "HUMAN_INPUT_RECEIVED": "Human provided decision",
    "WORKFLOW_PAUSED": "Workflow paused",
    "WORKFLOW_RESUMED": "Workflow resumed",
}
```

### Complete Reducer Implementation

```python
from copy import deepcopy
from datetime import datetime

def agent_reducer(state: dict, event: dict) -> dict:
    """
    Pure function: (state, event) -> new_state

    Never mutates input. Deterministic output.
    """
    new_state = deepcopy(state)
    event_type = event["type"]
    event_data = event.get("data", {})

    # Always update timestamp
    new_state["timestamps"]["last_updated"] = datetime.utcnow().isoformat()

    match event_type:
        case "USER_INPUT":
            new_state["business_state"]["messages"].append({
                "role": "user",
                "content": event_data["content"]
            })
            new_state["execution_state"]["next_step"] = "plan"

        case "PLAN_CREATED":
            new_state["business_state"]["artifacts_produced"].append({
                "type": "plan",
                "data": event_data["plan"]
            })
            new_state["execution_state"]["next_step"] = "execute"

        case "TASK_COMPLETED":
            new_state["business_state"]["tool_results"].append(event_data)
            remaining = count_remaining_tasks(new_state)
            new_state["execution_state"]["next_step"] = "execute" if remaining > 0 else "verify"

        case "TASK_FAILED":
            new_state["business_state"]["tool_results"].append({
                **event_data,
                "status": "failed"
            })
            attempts = new_state["execution_state"]["retry_config"]["attempts"]
            max_attempts = new_state["execution_state"]["retry_config"]["max_attempts"]

            if attempts < max_attempts:
                new_state["execution_state"]["retry_config"]["attempts"] += 1
                new_state["execution_state"]["next_step"] = "retry_task"
            else:
                new_state["execution_state"]["next_step"] = "escalate"

        case "VERIFICATION_PASSED":
            new_state["execution_state"]["next_step"] = "complete"
            new_state["status"] = "completed"

        case "VERIFICATION_FAILED":
            new_state["business_state"]["decisions_made"].append({
                "decision": "replan",
                "reason": event_data.get("reason", "Verification failed")
            })
            new_state["execution_state"]["next_step"] = "replan"

        case "WORKFLOW_PAUSED":
            new_state["status"] = "paused"
            new_state["timestamps"]["paused_at"] = datetime.utcnow().isoformat()
            new_state["execution_state"]["pause_reason"] = event_data.get("reason")

        case "WORKFLOW_RESUMED":
            new_state["status"] = "running"
            new_state["timestamps"]["resumed_at"] = datetime.utcnow().isoformat()
            new_state["execution_state"]["pause_reason"] = None

    return new_state
```

### Event Log and Replay

```python
class EventLog:
    """Append-only event log for replay capability."""

    def __init__(self, workflow_id: str):
        self.workflow_id = workflow_id
        self.events = []

    def append(self, event: dict) -> int:
        """Append event, return sequence number."""
        seq = len(self.events) + 1
        self.events.append({
            "seq": seq,
            "timestamp": datetime.utcnow().isoformat(),
            **event
        })
        return seq

    def replay(self, initial_state: dict, up_to_seq: int = None) -> dict:
        """Replay events to reconstruct state."""
        state = initial_state
        events_to_replay = self.events

        if up_to_seq:
            events_to_replay = [e for e in self.events if e["seq"] <= up_to_seq]

        for event in events_to_replay:
            state = agent_reducer(state, event)

        return state

    def time_travel(self, target_seq: int) -> dict:
        """Get state at specific point in time."""
        return self.replay(create_initial_state(self.workflow_id), target_seq)
```

### Testing Reducers

```python
def test_task_completion_advances_to_verify():
    """Reducers are easy to test - pure functions!"""
    initial_state = create_initial_state("test_wf")
    initial_state["execution_state"]["next_step"] = "execute"

    # Simulate completing last task
    event = {
        "type": "TASK_COMPLETED",
        "data": {"task_id": "t1", "result": "success"}
    }

    new_state = agent_reducer(initial_state, event)

    # Original state unchanged
    assert initial_state["execution_state"]["next_step"] == "execute"
    # New state advanced
    assert new_state["execution_state"]["next_step"] == "verify"
```

## State Management Strategies

### Strategy 1: Centralized Blackboard

All state in one shared location with permissions.

```
┌─────────────────────────────────────┐
│           BLACKBOARD                │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐   │
│  │Plan │ │Tasks│ │Rslt │ │Meta │   │
│  │ v3  │ │ v7  │ │ v5  │ │ v12 │   │
│  └─────┘ └─────┘ └─────┘ └─────┘   │
└─────────────────────────────────────┘
```

**Advantages:**
- Single source of truth
- Easy to inspect and debug
- Clear version history

**Disadvantages:**
- Potential bottleneck
- All agents depend on one system
- May need distributed implementation

### Strategy 2: Distributed State with Eventual Consistency

Each agent maintains local state, syncs periodically.

```
┌─────────┐     ┌─────────┐     ┌─────────┐
│ Agent A │     │ Agent B │     │ Agent C │
│ State A │◄───►│ State B │◄───►│ State C │
└─────────┘     └─────────┘     └─────────┘
     │               │               │
     └───────────────┼───────────────┘
                     ▼
              ┌───────────┐
              │ Sync Bus  │
              └───────────┘
```

**Advantages:**
- No single point of failure
- Better scalability
- Local reads are fast

**Disadvantages:**
- Eventually consistent (stale reads possible)
- Conflict resolution needed
- More complex implementation

### Strategy 3: Event Sourcing

State derived from event log, no mutable state.

```
Event Log:
┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐
│ E1  │►│ E2  │►│ E3  │►│ E4  │►│ E5  │
└─────┘ └─────┘ └─────┘ └─────┘ └─────┘
                     │
                     ▼
              ┌───────────┐
              │  Derived  │
              │   State   │
              └───────────┘
```

**Advantages:**
- Complete audit trail
- Time-travel debugging
- Can replay from any point

**Disadvantages:**
- Storage grows unbounded
- Event schema evolution complex
- Derived state computation cost

## Blackboard Implementation

### Schema Design

```json
{
  "blackboard": {
    "id": "bb_uuid",
    "created_at": "ISO8601",
    "workflow_id": "wf_uuid",
    "sections": {
      "plan": {
        "owner": "Planner",
        "permissions": {
          "write": ["Planner"],
          "read": ["Executor", "Verifier", "Orchestrator"]
        },
        "version": 3,
        "last_modified": "ISO8601",
        "modified_by": "Planner",
        "data": { }
      },
      "task_queue": {
        "owner": "Orchestrator",
        "permissions": {
          "write": ["Orchestrator"],
          "read": ["Executor"]
        },
        "version": 7,
        "data": { }
      },
      "results": {
        "owner": "Executor",
        "permissions": {
          "write": ["Executor"],
          "read": ["Verifier", "Orchestrator"]
        },
        "version": 5,
        "data": { }
      },
      "verdicts": {
        "owner": "Verifier",
        "permissions": {
          "write": ["Verifier"],
          "read": ["Planner", "Orchestrator"]
        },
        "version": 2,
        "data": { }
      }
    }
  }
}
```

### Read Operations

```python
class BlackboardReader:
    def read_section(self, section: str, agent_id: str) -> dict:
        """Read a section if permitted."""
        section_data = self.blackboard.sections[section]

        if agent_id not in section_data.permissions.read:
            raise PermissionError(f"{agent_id} cannot read {section}")

        return {
            "data": section_data.data,
            "version": section_data.version,
            "last_modified": section_data.last_modified
        }

    def read_all_permitted(self, agent_id: str) -> dict:
        """Read all sections the agent can access."""
        result = {}
        for name, section in self.blackboard.sections.items():
            if agent_id in section.permissions.read:
                result[name] = self.read_section(name, agent_id)
        return result
```

### Write Operations

```python
class BlackboardWriter:
    def write_section(
        self,
        section: str,
        agent_id: str,
        data: dict,
        expected_version: int
    ) -> int:
        """Write to section with optimistic concurrency."""
        section_data = self.blackboard.sections[section]

        # Check permissions
        if agent_id not in section_data.permissions.write:
            raise PermissionError(f"{agent_id} cannot write {section}")

        # Optimistic concurrency check
        if section_data.version != expected_version:
            raise ConcurrencyError(
                f"Version mismatch: expected {expected_version}, "
                f"got {section_data.version}"
            )

        # Perform write
        section_data.data = data
        section_data.version += 1
        section_data.last_modified = datetime.utcnow().isoformat()
        section_data.modified_by = agent_id

        # Emit event for subscribers
        self.emit_state_changed(section, section_data.version)

        return section_data.version
```

## Conflict Resolution

### Optimistic Concurrency Control

```python
def update_with_retry(self, section: str, update_fn: callable, max_retries: int = 3):
    """Update section with automatic retry on conflict."""
    for attempt in range(max_retries):
        try:
            current = self.read_section(section)
            new_data = update_fn(current.data)
            return self.write_section(
                section,
                self.agent_id,
                new_data,
                current.version
            )
        except ConcurrencyError:
            if attempt == max_retries - 1:
                raise
            time.sleep(0.1 * (2 ** attempt))  # Exponential backoff
```

### Last-Write-Wins (LWW)

For cases where latest data is always correct:

```python
def lww_write(self, section: str, data: dict):
    """Write with last-write-wins semantics."""
    current = self.read_section(section)
    data["_timestamp"] = datetime.utcnow().isoformat()

    # Always succeeds - latest timestamp wins
    self.force_write(section, data)
```

### Merge Strategies

For complex data requiring merge:

```python
def merge_results(self, existing: list, new: list) -> list:
    """Merge result lists by task_id."""
    merged = {r["task_id"]: r for r in existing}

    for result in new:
        task_id = result["task_id"]
        if task_id in merged:
            # Keep newer version
            if result["timestamp"] > merged[task_id]["timestamp"]:
                merged[task_id] = result
        else:
            merged[task_id] = result

    return list(merged.values())
```

## State Versioning

### Version History

Maintain history for debugging and rollback:

```json
{
  "section_history": {
    "plan": [
      {
        "version": 1,
        "timestamp": "ISO8601",
        "modified_by": "Planner",
        "data": { },
        "change_reason": "Initial plan"
      },
      {
        "version": 2,
        "timestamp": "ISO8601",
        "modified_by": "Planner",
        "data": { },
        "change_reason": "Re-plan after verification failure"
      }
    ]
  }
}
```

### Rollback Capability

```python
def rollback_to_version(self, section: str, target_version: int):
    """Rollback section to a previous version."""
    history = self.get_section_history(section)

    target = next(
        (h for h in history if h.version == target_version),
        None
    )

    if not target:
        raise ValueError(f"Version {target_version} not found")

    self.force_write(section, target.data)
    self.emit_rollback_event(section, target_version)
```

## Memory Architecture Patterns

Design memory architecture by understanding what agents need to remember and why.

### Memory Type Framework

| Memory Type | Definition | Retention | Examples |
|-------------|------------|-----------|----------|
| **Working Memory** | Active context during task execution | Single task | Current request, intermediate results, active plan |
| **Episodic Memory** | Past experiences that influence behavior | Session or longer | Previous similar tasks, error patterns, user preferences |
| **Semantic Memory** | Slow-changing domain knowledge | Long-term | Schemas, rules, documentation, learned patterns |

### Discovery Questions for Memory Design

**Working Memory:**
- What must the agent hold while solving one problem?
- How long before working memory resets?
- What gets discarded vs summarized?

**Episodic Memory:**
- What past experiences should influence future behavior?
- Can you describe a concrete example of "learning from the past"?
- What's the tolerance for forgetting?

**Semantic Memory:**
- What slow-changing knowledge does the agent rely on?
- How often does this knowledge update?
- Who maintains it?

**Temporal Behavior:**
- Does information need to evolve over time?
- Should the agent re-read its old decisions or summaries?
- When is forgetting desirable (privacy, relevance decay)?

### Memory Type Decision Table

| Use Case | Working | Episodic | Semantic | Implementation |
|----------|---------|----------|----------|----------------|
| Simple Q&A | Yes | No | No | Context only |
| Task with history | Yes | Yes | No | + Session store |
| Domain expert | Yes | No | Yes | + Knowledge base |
| Learning system | Yes | Yes | Yes | Full stack |

### Short-Term Memory (Within Workflow)

```json
{
  "short_term": {
    "current_task": { },
    "recent_messages": [],
    "working_context": { }
  }
}
```

- Cleared after workflow completes
- Fast access, no persistence needed
- Shared within agent group

### Long-Term Memory (Across Workflows)

```json
{
  "long_term": {
    "learned_patterns": [],
    "user_preferences": { },
    "historical_performance": { }
  }
}
```

- Persisted across sessions
- Used for learning and adaptation
- Selectively shared between agents

### Privacy & Compliance Considerations

Before designing memory, answer:
- Are there legal or contractual data deletion rules (GDPR, etc.)?
- Who owns the stored memory?
- What's the worst consequence of a memory leak?
- What data should never be stored?

**Mitigations:**
- PII masking before storage
- Time-to-live (TTL) on episodic memories
- Per-user isolation of memory stores
- Audit logs of memory access

### Performance Framing

| Question | Impact on Design |
|----------|------------------|
| What latency budget for recall? | Determines storage layer (cache vs DB) |
| How big could memory grow monthly? | Determines retention and summarization policy |
| Tolerance for partial recall errors? | Determines vector DB vs exact match |

### Implementation Options

| Option | Latency | Cost | Complexity | Best For |
|--------|---------|------|------------|----------|
| Stateless (context only) | Low | Low | Low | Simple tasks, no learning |
| Local cache + summarization | Low | Low | Medium | Conversation continuity |
| Vector DB recall | Medium | Medium | Medium | Similarity-based retrieval |
| Hybrid (cache + vector + relational) | Medium | High | High | Complex learning needs |
| External knowledge graph | High | High | High | Structured domain knowledge |

### Context Management

```python
class ContextManager:
    MAX_CONTEXT_TOKENS = 8000

    def manage_context(self, current_context: list) -> list:
        """Prune context to fit within limits."""
        total_tokens = self.count_tokens(current_context)

        if total_tokens <= self.MAX_CONTEXT_TOKENS:
            return current_context

        # Summarize older context
        old_context = current_context[:-5]  # Keep last 5 recent
        recent_context = current_context[-5:]

        summary = self.summarize(old_context)
        return [summary] + recent_context
```

## Monitoring State Health

### Metrics to Track

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| `state_version_gap` | Max version diff between reads | > 5 |
| `write_conflicts` | Concurrency conflicts/min | > 10 |
| `stale_reads` | Reads of outdated data | > 5% |
| `section_size` | Data size per section | > 1MB |

### Health Checks

```python
def state_health_check(self) -> dict:
    """Check blackboard health."""
    return {
        "total_sections": len(self.blackboard.sections),
        "total_versions": sum(s.version for s in self.blackboard.sections.values()),
        "oldest_section": min(s.last_modified for s in self.blackboard.sections.values()),
        "largest_section": max(len(json.dumps(s.data)) for s in self.blackboard.sections.values()),
        "active_writers": self.get_active_writers(),
        "pending_conflicts": self.get_pending_conflicts()
    }
```
