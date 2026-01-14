---
description: Interactive decision helper for "should this be multi-agent?"
allowed-tools: Read, AskUserQuestion
argument-hint: [optional: task-description]
---

# MAS Decision Gate Analysis

Analyze whether a multi-agent system (MAS) is appropriate for the given task.

**Meta-rule to apply**: If a single agent can do the job, do not use MAS. Multi-agent systems are organizational scaling tools, not capability multipliers by default.

## If task description provided ($ARGUMENTS):

Analyze the task: $ARGUMENTS

## If no task description:

Ask the user to describe the task they're considering for multi-agent implementation.

## Decision Analysis Process

For the given task, evaluate these criteria:

### 1. Domain Count
Count distinct expertise areas required:
- 1-2 domains → Likely single agent
- 3+ domains → Consider MAS

### 2. Parallel Benefit
Can subtasks execute concurrently with meaningful latency reduction?
- No parallel benefit → Single agent
- ≥40% latency reduction → Consider MAS

### 3. Verification Need
Does the task require independent verification?
- Self-checking sufficient → Single agent
- Adversarial review needed → Consider MAS

### 4. Failure Cost
What is the cost of incorrect output?
- Low stakes → Prefer simplicity
- High stakes → Consider MAS verification

### 5. Budget/Expertise Constraints
- Tight budget (MAS costs 2-4x more) → Single agent
- Limited distributed systems experience → Single agent

## Ask Clarifying Questions

Use AskUserQuestion to gather:
1. What domains of expertise does this task require?
2. Can subtasks run in parallel, and what latency benefit is expected?
3. How critical is independent verification of results?
4. What is the cost/impact of incorrect outputs?

## Output Format

After analysis, provide:

```markdown
## MAS Decision Analysis

**Task**: [Task description]

**Decision**: [SINGLE-AGENT / MULTI-AGENT / NEEDS MORE INFO]

**Criteria Evaluation**:
| Criterion | Assessment | Points to MAS? |
|-----------|------------|----------------|
| Domain count | [X domains] | [Yes/No] |
| Parallel benefit | [Expected %] | [Yes/No] |
| Verification need | [Low/Medium/High] | [Yes/No] |
| Failure cost | [Low/Medium/High] | [Yes/No] |
| Constraints | [Budget/Expertise] | [Yes/No] |

**Recommendation**:
[Detailed explanation of recommendation]

**If MAS recommended, suggested architecture**:
[Pattern recommendation and agent roles]

**If single-agent recommended, suggested approach**:
[How to structure the single agent with tools]
```

## Reference Skills

Load the mas-decision-gate skill for detailed decision frameworks and evidence.
