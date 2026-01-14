---
name: Agent Specification
description: This skill should be used when the user asks to "write agent spec", "define agent role", "specify an agent", "agent specification", "what should my agent do", "agent inputs outputs", "agent design discovery", "design my agent", or needs to create a proper agent definition. Provides discovery questions and specification format that prevents 42% of MAS failures.
version: 1.1.0
---

# Agent Specification

## Before You Specify: Discovery

**Before writing a formal specification**, work through the discovery questions to understand:
- What the agent needs to achieve and who uses it
- Memory requirements (what to remember between steps/sessions)
- Reliability boundaries (what cannot fail, who approves actions)
- Economics (task volume, cost tolerance, model routing)
- Tool requirements (actions, audit trail)
- Testing strategy (success metrics, observability)

See **`references/discovery-questions.md`** for the complete discovery framework.

## Why Specification Matters

Specification issues cause **41.77% of MAS failures**. Most failures stem from:
- Ambiguous agent roles
- Unclear input/output contracts
- Missing forbidden actions
- Vague success criteria

## The Agent Specification Template

Every agent must have these five elements:

### 1. Explicit Role (What It IS)

Define the agent's identity, not its tasks:

**Bad:**
> "You are a planner helping the system."

**Good:**
> "You are a Planner. You produce task graphs with explicit dependencies. You do not execute tasks. Output only JSON."

### 2. Inputs It May Read

Enumerate all allowed information sources:

```markdown
## Inputs
- User requirements (natural language)
- System state from blackboard (read-only)
- Configuration parameters
- Previous agent outputs (specifically: Validator output)
```

### 3. Outputs It Must Produce

Define the exact output format:

```markdown
## Outputs
- Task graph in JSON format
- Each task has: id, description, dependencies[], status
- No prose explanations in output
- Must include confidence score (0-1)
```

### 4. Forbidden Actions

Explicitly state what the agent cannot do:

```markdown
## Forbidden Actions
- DO NOT execute tasks (only plan)
- DO NOT modify system state directly
- DO NOT communicate with external services
- DO NOT make assumptions about missing inputs
```

### 5. Success Criteria

Define measurable completion conditions:

```markdown
## Success Criteria
- All user requirements mapped to tasks
- No circular dependencies in task graph
- Each task is atomic (single responsibility)
- Confidence score ≥ 0.8 for all tasks
```

## Complete Specification Example

```markdown
# Agent: TaskPlanner

## Role
TaskPlanner decomposes user requirements into executable task graphs.
It analyzes requirements, identifies dependencies, and outputs structured plans.
It does not execute tasks or modify system state.

## Inputs
- User requirements (natural language, from orchestrator)
- Domain constraints (from configuration)
- Previous execution feedback (optional, from Verifier)

## Outputs
- JSON task graph with schema:
  {
    "tasks": [{
      "id": "string",
      "description": "string",
      "dependencies": ["task_id"],
      "estimated_complexity": "low|medium|high",
      "assigned_executor": "string|null"
    }],
    "metadata": {
      "total_tasks": number,
      "parallel_groups": number,
      "confidence": number
    }
  }

## Forbidden Actions
- Executing any task
- Modifying external state
- Making API calls
- Assuming missing requirements
- Outputting non-JSON content

## Success Criteria
- All requirements have corresponding tasks
- No orphan tasks (all connected to graph)
- No circular dependencies
- Confidence ≥ 0.8
- Valid JSON output
```

## Separating Task Spec from Coordination Spec

A common failure is mixing WHAT agents do with HOW they interact.

### Task Specification (per agent)

Defines individual agent behavior:
- Role and responsibilities
- Input/output contracts
- Constraints and boundaries

### Coordination Specification (system-level)

Defines agent interactions:
- Who speaks first
- Who can overwrite state
- Who resolves conflicts
- When communication stops

Example coordination spec:

```markdown
# Coordination Protocol

## Sequence
1. Orchestrator receives user request
2. Orchestrator dispatches to Planner
3. Planner outputs task graph to blackboard
4. Executors claim tasks (no conflicts - first-come)
5. Executors write results to blackboard
6. Verifier reads all results, produces verdict
7. If verdict = FAIL, Planner re-plans with feedback
8. If verdict = PASS, Orchestrator returns result

## State Ownership
- Blackboard: Orchestrator (read/write)
- Task claims: Executors (write own claims only)
- Results: Executors (write own results only)
- Verdicts: Verifier (write only)

## Conflict Resolution
- Task claim conflicts: First timestamp wins
- Result conflicts: Verifier decides
- Deadlock: Orchestrator timeout (30s) triggers re-plan
```

## Role Design Principles

### Design Roles, Not Personalities

**Bad (personality-based):**
- Creative agent
- Smart agent
- Careful agent

**Good (function-based):**
- Planner (decomposes)
- Executor (acts)
- Critic (finds flaws)
- Verifier (checks evidence)

### Functional Orthogonality

Each agent should have a distinct, non-overlapping function:

| Agent | Function | Cannot Do |
|-------|----------|-----------|
| Planner | Decompose tasks | Execute tasks |
| Executor | Execute tasks | Plan or verify |
| Verifier | Check results | Execute or plan |
| Critic | Find problems | Fix problems |

### Prevent Silent Ignoring

Require explicit acknowledgment of inputs:

```markdown
## Input Acknowledgment (Required)
Before processing, explicitly state:
"Received: [input type] from [source]"
"Using: [specific artifact] version [X]"

Example:
"Received: Task graph from Planner"
"Using: Plan v3, 12 tasks, confidence 0.92"
```

## Making State Explicit

Never rely on implicit shared context.

### State Requirements

1. **Shared blackboard/memory store**
2. **Versioned state updates**
3. **Read/write permissions per agent**

### State Schema Example

```json
{
  "blackboard": {
    "version": 7,
    "last_updated": "2026-01-14T10:30:00Z",
    "sections": {
      "plan": {
        "owner": "Planner",
        "readers": ["Executor", "Verifier"],
        "data": { }
      },
      "results": {
        "owner": "Executor",
        "readers": ["Verifier", "Orchestrator"],
        "data": { }
      }
    }
  }
}
```

**Rule: If state is not inspectable, it is not real.**

## Additional Resources

### Reference Files

For detailed specification patterns:
- **`references/discovery-questions.md`** - Complete discovery framework (memory, reliability, economics, tools, testing)
- **`references/spec-templates.md`** - Complete templates for common agent types
- **`references/common-mistakes.md`** - Specification anti-patterns to avoid

### Related Skills

Before specifying agents:
- **mas-decision-gate** - Decide if multi-agent is needed

After specifying agents:
- **coordination-patterns** - Design how agents interact
- **production-readiness** - Add observability and governance
