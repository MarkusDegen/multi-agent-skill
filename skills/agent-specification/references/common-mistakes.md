# Common Agent Specification Mistakes

## Mistake 1: Vague Role Definition

### Bad Example
```markdown
## Role
Helper agent that assists with tasks.
```

**Problems:**
- What IS this agent?
- What tasks?
- How does it "assist"?

### Good Example
```markdown
## Role
CodeReviewExecutor analyzes code changes for quality issues.
It checks style, security, and logic errors.
It outputs structured findings but does not modify code.
```

**Why better:**
- Clear identity (CodeReviewExecutor)
- Specific scope (code changes, quality)
- Explicit boundaries (outputs findings, doesn't modify)

---

## Mistake 2: Implicit Inputs

### Bad Example
```markdown
## Inputs
- Whatever context is needed
```

**Problems:**
- Which context?
- From where?
- In what format?

### Good Example
```markdown
## Inputs
- Code diff (unified diff format, from git)
- Style guide (JSON schema, from config/style.json)
- Security rules (YAML, from config/security.yaml)
- Previous review comments (if re-review, from blackboard)
```

**Why better:**
- Explicit sources
- Format specified
- Conditions noted

---

## Mistake 3: Unbounded Outputs

### Bad Example
```markdown
## Outputs
- Review results
- Suggestions
```

**Problems:**
- What format?
- What structure?
- How to parse?

### Good Example
```markdown
## Outputs
JSON review report:
{
  "review_id": "uuid",
  "findings": [{
    "type": "style|security|logic",
    "severity": "critical|warning|info",
    "file": "path",
    "line": number,
    "message": "description",
    "suggestion": "fix suggestion"
  }],
  "summary": {
    "total_findings": number,
    "critical_count": number,
    "recommendation": "approve|request_changes|block"
  }
}
```

**Why better:**
- Schema defined
- Types specified
- Parseable by other agents

---

## Mistake 4: Missing Forbidden Actions

### Bad Example
```markdown
## Role
Planner creates task plans.
```
(No forbidden actions section)

**Problems:**
- Can it execute tasks?
- Can it modify state?
- What shouldn't it do?

### Good Example
```markdown
## Role
Planner creates task plans.

## Forbidden Actions
- DO NOT execute any tasks
- DO NOT make external API calls
- DO NOT modify the blackboard directly
- DO NOT assume requirements not explicitly stated
- DO NOT output anything except the plan JSON
```

**Why better:**
- Clear boundaries
- Prevents scope creep
- Easier to verify compliance

---

## Mistake 5: Unmeasurable Success Criteria

### Bad Example
```markdown
## Success Criteria
- Good quality output
- Reasonable performance
- User satisfaction
```

**Problems:**
- How to measure "good"?
- What's "reasonable"?
- How to check satisfaction?

### Good Example
```markdown
## Success Criteria
- JSON output validates against schema
- All input requirements have corresponding plan tasks
- No circular dependencies in task graph
- Confidence score ≥ 0.8
- Response generated within 30 seconds
- Zero critical errors in output
```

**Why better:**
- Measurable conditions
- Verifiable by machine
- Clear pass/fail

---

## Mistake 6: Mixing Task and Coordination Specs

### Bad Example
```markdown
## Role
Planner creates plans and coordinates with Executors.
When Executors finish, Planner checks their work.
If verification fails, Planner notifies Orchestrator.
```

**Problems:**
- Role definition includes coordination logic
- Hard to change coordination without changing agent
- Unclear boundaries

### Good Example

**Task Spec (agent level):**
```markdown
## Role
Planner creates task plans from requirements.
It outputs plans to the blackboard.
```

**Coordination Spec (system level):**
```markdown
## Workflow
1. Orchestrator sends requirements to Planner
2. Planner writes plan to blackboard
3. Orchestrator dispatches tasks to Executors
4. Executors write results to blackboard
5. Orchestrator triggers Verifier
6. On FAIL, Orchestrator re-triggers Planner with feedback
```

**Why better:**
- Agent doesn't need to know workflow
- Coordination can change independently
- Single responsibility

---

## Mistake 7: Personality-Based Roles

### Bad Example
```markdown
# Agents
- CreativeAgent: Thinks outside the box
- CarefulAgent: Double-checks everything
- FastAgent: Quick responses
```

**Problems:**
- Overlapping functions
- No clear boundaries
- Hard to route tasks

### Good Example
```markdown
# Agents
- IdeaGenerator: Produces 5 distinct approaches per problem
- Validator: Checks outputs against requirements
- Summarizer: Condenses results into final format
```

**Why better:**
- Functional orthogonality
- Clear input/output contracts
- Non-overlapping responsibilities

---

## Mistake 8: No Input Acknowledgment

### Bad Example
Agent processes inputs without stating what it received.

**Problems:**
- No trace of what was used
- Silent ignoring possible
- Hard to debug

### Good Example
```markdown
## Input Processing Protocol
1. State received inputs: "Received: [type] from [source]"
2. Cite specific versions: "Using: Plan v3 from Planner"
3. Note any missing inputs: "Expected: feedback, not provided"
```

**Why better:**
- Explicit acknowledgment
- Traceable decisions
- Catches silent ignoring

---

## Mistake 9: No Error Handling Spec

### Bad Example
```markdown
## Outputs
- Task result
```
(No mention of errors)

**Problems:**
- What happens on failure?
- How are errors reported?
- Can other agents recover?

### Good Example
```markdown
## Outputs
Success:
{
  "status": "completed",
  "result": { ... }
}

Error:
{
  "status": "failed",
  "error": {
    "code": "VALIDATION_FAILED|TIMEOUT|DEPENDENCY_ERROR",
    "message": "Human-readable description",
    "recoverable": true|false,
    "retry_after": seconds|null
  }
}
```

**Why better:**
- Error states explicit
- Recovery possible
- System can handle failures

---

## Mistake 10: No Version/Compatibility Info

### Bad Example
```markdown
# Agent: TaskPlanner
```
(No versioning)

**Problems:**
- Which version is deployed?
- Is it compatible with other agents?
- How to coordinate updates?

### Good Example
```markdown
# Agent: TaskPlanner
Version: 2.1.0
Compatible with:
- Executor v2.x
- Verifier v2.x
- Blackboard schema v3

Breaking changes from v1.x:
- Output format changed
- New required input: domain_constraints
```

**Why better:**
- Version tracking
- Compatibility clear
- Upgrade path documented

---

## Quick Checklist

Before finalizing any agent spec:

- [ ] Role states what agent IS, not just what it does
- [ ] All inputs enumerated with source and format
- [ ] Outputs have defined schema
- [ ] Forbidden actions explicitly listed
- [ ] Success criteria are measurable
- [ ] Task spec separate from coordination spec
- [ ] Roles are functional, not personality-based
- [ ] Input acknowledgment required
- [ ] Error handling specified
- [ ] Version and compatibility noted
