---
name: Coordination Patterns
description: This skill should be used when the user asks about "agent coordination", "MAS architecture", "blackboard pattern", "orchestrator pattern", "how agents communicate", "multi-agent workflow", "event-driven agents", or needs to design how multiple agents work together. Covers patterns from Planner-Executor-Verifier to event-driven architectures.
version: 1.0.0
---

# Coordination Patterns

## Pattern Selection Guide

| Pattern | When to Use | Complexity |
|---------|-------------|------------|
| Planner→Executor→Verifier | Default starting point | Low |
| Blackboard | Multiple agents, shared state | Medium |
| Orchestrator-Worker | Dynamic task assignment | Medium |
| Hierarchical | Deep delegation chains | High |
| Event-Driven | High reliability needs | High |
| Market-Based | Dynamic load balancing | High |

## Pattern 1: Planner → Executor → Verifier (Minimum Viable MAS)

The baseline pattern that works most often.

```
User Request
    │
    ▼
┌─────────┐
│ Planner │ ──► Task Graph
└─────────┘
    │
    ▼
┌──────────┐
│ Executor │ ──► Results
└──────────┘
    │
    ▼
┌──────────┐
│ Verifier │ ──► PASS/FAIL
└──────────┘
    │
    ├─► PASS ──► Return Result
    │
    └─► FAIL ──► Re-plan with Feedback
```

### Implementation

```markdown
## Coordination Protocol

1. Planner receives requirements, outputs task graph
2. Executor processes tasks sequentially or parallel
3. Verifier checks all outputs against requirements
4. On FAIL: Planner receives feedback, re-plans
5. Max 3 iterations before escalation
```

### When to Use

- Starting a new MAS project
- Tasks have clear decomposition
- Verification is important but not adversarial

### Limitations

- Sequential bottleneck if tasks independent
- Single verifier may miss issues
- No internal checkpoints

## Pattern 2: Blackboard Architecture

All agents read from and write to shared state.

```
┌─────────────────────────────────────┐
│           BLACKBOARD                │
│  ┌─────────┐ ┌─────────┐ ┌───────┐  │
│  │  Plan   │ │ Results │ │ State │  │
│  └─────────┘ └─────────┘ └───────┘  │
└─────────────────────────────────────┘
       ▲            ▲           ▲
       │            │           │
   ┌───┴───┐   ┌────┴────┐  ┌───┴────┐
   │Planner│   │Executors│  │Verifier│
   └───────┘   └─────────┘  └────────┘
```

### Implementation

```json
{
  "blackboard": {
    "sections": {
      "plan": {
        "owner": "Planner",
        "writers": ["Planner"],
        "readers": ["Executor", "Verifier"]
      },
      "results": {
        "owner": "Executor",
        "writers": ["Executor"],
        "readers": ["Verifier", "Orchestrator"]
      },
      "verdicts": {
        "owner": "Verifier",
        "writers": ["Verifier"],
        "readers": ["Planner", "Orchestrator"]
      }
    }
  }
}
```

### Key Rules

1. **No direct overwrites**: Agents cannot modify others' sections
2. **Versioned updates**: Every write increments version
3. **Read permissions**: Explicit per section
4. **Conflict-free**: Writers have exclusive sections

### When to Use

- Multiple agents need shared context
- Want to avoid direct agent-to-agent communication
- Need audit trail of all state changes

## Pattern 3: Orchestrator-Worker

Central orchestrator assigns tasks to worker agents.

```
          ┌──────────────┐
          │ Orchestrator │
          └──────────────┘
           /      |      \
          ▼       ▼       ▼
    ┌────────┐ ┌────────┐ ┌────────┐
    │Worker 1│ │Worker 2│ │Worker 3│
    └────────┘ └────────┘ └────────┘
```

### Implementation

```markdown
## Orchestrator Responsibilities
- Receive user request
- Decompose into tasks
- Assign to available workers
- Collect results
- Handle failures and retries
- Return final result

## Worker Protocol
- Poll for tasks or receive push
- Execute assigned task
- Report result to orchestrator
- No direct worker-to-worker communication
```

### When to Use

- Dynamic workload distribution
- Workers are interchangeable
- Need central control point

## Pattern 4: Hierarchical Agent

Layered delegation with parent-child relationships.

```
              ┌───────────┐
              │  Manager  │
              └───────────┘
               /         \
              ▼           ▼
       ┌──────────┐ ┌──────────┐
       │ TeamLead │ │ TeamLead │
       └──────────┘ └──────────┘
        /       \       |
       ▼         ▼      ▼
   ┌──────┐ ┌──────┐ ┌──────┐
   │Worker│ │Worker│ │Worker│
   └──────┘ └──────┘ └──────┘
```

### Implementation

```markdown
## Delegation Rules
- Parents decompose tasks for children
- Children report completion to parent only
- No cross-branch communication
- Escalation goes up the hierarchy

## Span of Control
- Optimal: 3-5 direct reports per agent
- Max: 7 (coordination overhead scales)
```

### When to Use

- Complex domains with natural hierarchy
- Different abstraction levels needed
- Clear chains of responsibility

## Pattern 5: Event-Driven Architecture

Agents react to events rather than direct calls.

```
┌─────────────────────────────────────┐
│           EVENT BUS                 │
└─────────────────────────────────────┘
     ▲         ▲         ▲         ▲
     │ publish │ publish │ publish │
     │         │         │         │
┌────┴──┐ ┌────┴──┐ ┌────┴──┐ ┌────┴──┐
│Agent A│ │Agent B│ │Agent C│ │Agent D│
└───────┘ └───────┘ └───────┘ └───────┘
     │         │         │         │
     ▼ sub     ▼ sub     ▼ sub     ▼ sub
┌─────────────────────────────────────┐
│           EVENT BUS                 │
└─────────────────────────────────────┘
```

### Event Types

```json
{
  "event_types": {
    "TaskCreated": { "triggers": ["Executor"] },
    "TaskCompleted": { "triggers": ["Verifier", "Logger"] },
    "VerificationFailed": { "triggers": ["Planner"] },
    "SystemError": { "triggers": ["AlertHandler"] }
  }
}
```

### Benefits

- **Reliable coordination**: Replayable events enable recovery
- **Loose coupling**: Agents don't know about each other
- **Scalable**: Easy to add new agents
- **Auditable**: Complete event history

### When to Use

- High reliability requirements
- Need fault tolerance
- Complex event dependencies
- Async processing beneficial

## Pattern 6: Escalation Over Consensus

When agents disagree, escalate—don't vote.

```
┌─────────┐ ┌─────────┐
│ Agent A │ │ Agent B │
└─────────┘ └─────────┘
     │           │
     ▼           ▼
  Output A    Output B
     │           │
     └─────┬─────┘
           │ (conflict?)
           ▼
     ┌───────────┐
     │ Escalator │ ──► Final Decision
     └───────────┘
```

### Why Not Vote?

- Averaging dilutes correctness
- Majority can be wrong
- Loses minority insight

### Escalation Protocol

```markdown
1. Detect conflict (outputs differ significantly)
2. Preserve both outputs with reasoning
3. Escalate to higher-authority agent
4. Authority decides based on evidence, not popularity
5. Log decision rationale for learning
```

## Anti-Patterns to Avoid

### Anti-Pattern 1: Synchronous Blocking Chains

**Bad**: Agent A calls Agent B calls Agent C, each waiting.

**Impact**: Latency accumulates, one failure blocks all.

**Fix**: Use async message passing or events.

### Anti-Pattern 2: Implicit State Sharing

**Bad**: Agents assume shared context without explicit state.

**Impact**: Race conditions, state corruption.

**Fix**: Use blackboard with explicit read/write permissions.

### Anti-Pattern 3: Perfect Harmony

**Bad**: System designed for agents to always agree.

**Impact**: Groupthink, missed errors.

**Fix**: Add controlled friction (critics, independent verification).

## Additional Resources

### Reference Files

For detailed implementation patterns:
- **`references/event-driven-details.md`** - Complete event-driven implementation
- **`references/state-management.md`** - State synchronization strategies

### Related Skills

- **agent-specification** - Define each agent properly first
- **production-readiness** - Add observability to coordination
