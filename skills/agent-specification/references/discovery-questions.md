# Agent Design Discovery Questions

Use these questions to thoroughly understand an agent's requirements before writing its specification. Work through each section to uncover missing context and design decisions.

## 0. Context Warm-Up

Start with baseline understanding:

### Purpose Questions
- What is the agent meant to achieve in one sentence?
- Who uses it, and how often?
- What systems or data sources will it touch?
- What's the biggest uncertainty or constraint (time, cost, reliability, compliance)?

### Reflection Template
After gathering context, summarize:
> "This agent primarily [purpose], used by [users] at [frequency], interacting with [systems]. The key constraint is [constraint]."

Confirm this understanding before proceeding.

## 1. Memory Architecture

Determine what the agent needs to remember:

### Questions
- What kind of information does the agent need to remember between steps?
- What needs to persist between sessions?
- Can you describe a concrete example of "learning from the past" that would improve behavior?
- What's the tolerance for forgetting?

### Memory Type Framework

| Type | Definition | Examples | Retention |
|------|------------|----------|-----------|
| **Working Memory** | Active context during task | Current request, intermediate results | Single task |
| **Episodic Memory** | Past experiences that influence behavior | Previous similar tasks, user preferences | Session or longer |
| **Semantic Memory** | Slow-changing domain knowledge | Schemas, rules, documentation | Long-term |

### Implementation Options

| Option | Latency | Cost | Complexity | Best For |
|--------|---------|------|------------|----------|
| Stateless (context only) | Low | Low | Low | Simple tasks, no learning |
| Vector DB recall | Medium | Medium | Medium | Similarity-based retrieval |
| Hybrid knowledge base | High | High | High | Complex learning needs |
| External cache + summaries | Medium | Medium | Medium | Cost-sensitive, high volume |

## 2. Reliability Boundaries

Establish what cannot go wrong:

### Questions
- What can't go wrong? What's the worst-case failure?
- What's recoverable vs catastrophic?
- Who approves or reviews high-impact actions?
- What happens if the agent produces incorrect output?

### Containment Strategies

| Strategy | Purpose | When to Use |
|----------|---------|-------------|
| Iteration caps | Prevent infinite loops | Always |
| Output validation | Catch malformed results | Always |
| Human approval gates | Critical decisions | High-stakes actions |
| Rollback capability | Recover from errors | State-changing operations |
| Confidence thresholds | Know when to escalate | Uncertain decisions |

### Separation Principle

**Architectural boundaries matter more than prompts.**

Separate:
- Planning from execution
- Generation from validation
- Reading from writing

This provides structural containment that prompts alone cannot guarantee.

## 3. Economics Check

Understand the cost model:

### Questions
- What's the expected task volume?
- What's the tolerance for cost variance?
- How much would one successful run be worth?
- Do you anticipate bursty loads or steady flow?

### Back-of-Envelope Economic Model

```
Cost per task = (Input tokens × Input rate) + (Output tokens × Output rate)
Monthly cost = Tasks per day × 30 × Cost per task
Value ratio = Value per successful task / Cost per task
Break-even volume = Fixed costs / (Value per task - Variable cost per task)
```

### Model Routing Decision

| Task Value | Volume | Recommended Model |
|------------|--------|-------------------|
| Low (<$0.01) | High | Haiku |
| Medium ($0.01-$1) | Any | Sonnet |
| High (>$1) | Any | Opus (for critical path) |

## 4. Simplicity Test

Sanity check on whether an agent is needed:

### Questions
- Could this just be a deterministic workflow or cron job?
- Where does uncertainty or judgment actually exist?
- What would happen if the agent vanished tomorrow—could you survive?
- What's the simplest version that would provide value?

### Red Flags (Agent May Be Overkill)
- Task can be fully specified with if/then rules
- No variability in inputs or required responses
- Human oversight would be faster than building the agent
- The "intelligence" needed is just API orchestration

### Green Flags (Agent Justified)
- Genuine ambiguity in how to respond
- Need to adapt to novel situations
- Complex reasoning across multiple inputs
- Learning from feedback improves outcomes

## 5. Tool Design

Define the agent's action space:

### Questions
- What actions will it actually take? (List verbs.)
- Which tools does it *need* vs. *could have later*?
- What kind of audit trail do you need on those actions?
- What's the blast radius of each tool?

### Tool Design Principles

| Principle | Implementation |
|-----------|----------------|
| Minimum necessary | Only tools required for core function |
| Read/write separation | Separate query tools from mutation tools |
| Schema validation | Define input/output schemas for each tool |
| Audit by default | Log all tool invocations with context |
| Graceful degradation | Define fallbacks when tools fail |

### Audit Requirements

| Action Type | Minimum Audit | Full Audit |
|-------------|---------------|------------|
| Read operations | Tool name, timestamp | + Parameters, results |
| Write operations | All of above + before/after state | + User context, approval |
| External calls | All of above + response codes | + Full request/response |

## 6. Testing & Observability

Define success and detection of problems:

### Questions
- What does "working correctly" mean?
- How will we know it's drifting or degrading?
- Who investigates when it fails?
- What's the minimum observability for launch?

### Testing Patterns

| Pattern | Purpose | Implementation |
|---------|---------|----------------|
| Golden-set testing | Baseline correctness | Fixed inputs with known-good outputs |
| Probabilistic reruns | Consistency check | Same input multiple times, measure variance |
| Regression suite | Prevent degradation | Automated tests on each change |
| Shadow mode | Safe validation | Run in parallel with human review |

### Observability Stack (Minimum Viable)

```
Level 1: Structured logs (what happened)
Level 2: Metrics (how often, how fast, how expensive)
Level 3: Alerts (when things go wrong)
Level 4: Traces (why things went wrong)
```

## 7. Governance & Rollout

Plan for production lifecycle:

### Questions
- Who owns it in production?
- How do we test safely before going live?
- What does rollback look like?
- How often should we review performance?

### Rollout Checklist

- [ ] Canary release (small traffic percentage)
- [ ] Feature flag for quick disable
- [ ] Rollback procedure documented
- [ ] Monitoring dashboards ready
- [ ] Incident response owner identified
- [ ] Success metrics defined
- [ ] Review cadence scheduled

### Review Triggers

| Trigger | Action |
|---------|--------|
| Error rate > threshold | Immediate investigation |
| Cost exceeds budget | Review economics model |
| User complaints | Assess quality degradation |
| Monthly cycle | Scheduled performance review |
| External change (API, model) | Impact assessment |

## Discovery Session Output

After completing discovery, document:

```markdown
## Agent Discovery Summary

### Core Identity
- Purpose: [one sentence]
- Users: [who and how often]
- Systems: [what it touches]
- Key constraint: [primary limitation]

### Memory Model
- Working: [what to hold during task]
- Episodic: [what to remember across sessions]
- Semantic: [stable knowledge]
- Implementation: [chosen approach]

### Reliability Design
- Cannot fail: [critical operations]
- Approval gates: [who reviews what]
- Containment: [iteration caps, validation]

### Economics
- Expected volume: [tasks/day]
- Cost ceiling: [$/task or $/month]
- Model routing: [which models for what]

### Tool Access
- Required: [minimum tools]
- Future: [planned additions]
- Audit level: [minimum/full]

### Observability
- Success metric: [definition]
- Alert conditions: [when to page]
- Owner: [who investigates]

### Rollout
- Phase 1: [canary scope]
- Rollback: [procedure]
- Review: [cadence]
```

Use this output to inform the agent specification (role, inputs, outputs, forbidden actions, success criteria).
