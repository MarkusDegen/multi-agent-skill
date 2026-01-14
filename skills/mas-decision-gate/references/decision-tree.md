# MAS Decision Tree

## Flowchart

```
START: New task requiring AI agent(s)
│
├─► Can a single agent handle this with reasonable quality?
│   │
│   ├─► YES ──────────────────────────────────────────────► USE SINGLE AGENT
│   │
│   └─► NO / UNCERTAIN
│       │
│       ├─► Count distinct expertise domains needed
│       │   │
│       │   ├─► 1-2 domains ──────────────────────────────► USE SINGLE AGENT + TOOLS
│       │   │
│       │   └─► 3+ domains
│       │       │
│       │       ├─► Are subtasks truly independent?
│       │       │   │
│       │       │   ├─► NO (sequential dependencies)
│       │       │   │   │
│       │       │   │   └─► Would parallel execution reduce latency ≥40%?
│       │       │   │       │
│       │       │   │       ├─► NO ────────────────────────► USE SINGLE AGENT
│       │       │   │       │
│       │       │   │       └─► YES ───────────────────────► CONSIDER MAS
│       │       │   │
│       │       │   └─► YES (can parallelize)
│       │       │       │
│       │       │       └─► Is internal verification critical?
│       │       │           │
│       │       │           ├─► NO ────────────────────────► CONSIDER MAS (parallel benefit)
│       │       │           │
│       │       │           └─► YES ───────────────────────► USE MAS (verification + parallel)
│       │
│       └─► Is internal verification critical for this task?
│           │
│           ├─► NO ────────────────────────────────────────► USE SINGLE AGENT
│           │
│           └─► YES
│               │
│               └─► Is failure cost high?
│                   │
│                   ├─► NO ────────────────────────────────► USE SINGLE AGENT + MANUAL REVIEW
│                   │
│                   └─► YES ───────────────────────────────► USE MAS (Planner→Executor→Verifier)
```

## Decision Matrix

| Domains | Parallel Benefit | Verification Need | Recommendation |
|---------|------------------|-------------------|----------------|
| 1-2 | No | Low | Single Agent |
| 1-2 | No | High | Single Agent + Manual Review |
| 1-2 | Yes | Low | Single Agent (parallel overhead not worth it) |
| 1-2 | Yes | High | Consider MAS |
| 3+ | No | Low | Single Agent with Tools |
| 3+ | No | High | MAS (Planner→Executor→Verifier) |
| 3+ | Yes | Low | MAS (parallel specialists) |
| 3+ | Yes | High | MAS (full architecture) |

## Quick Checklist

### Use Single Agent If:

- [ ] Task fits in one domain
- [ ] < 10 reasoning steps needed
- [ ] No parallel execution benefit
- [ ] Self-checking is sufficient
- [ ] Budget is constrained
- [ ] Team lacks distributed systems experience

### Use Multi-Agent If:

- [ ] 3+ distinct expertise domains
- [ ] Parallel execution yields ≥40% latency reduction
- [ ] Internal verification is critical
- [ ] High-stakes outputs require adversarial review
- [ ] Task is long-horizon with multiple checkpoints
- [ ] Specialist agents clearly outperform generalist

## Cost-Benefit Analysis Template

```markdown
## MAS Cost-Benefit Analysis

### Costs
- Development complexity: [Low/Medium/High]
- Coordination overhead: [Estimated % increase]
- Token costs: [Estimated multiplier vs single agent]
- Debugging difficulty: [Low/Medium/High]
- Failure points: [Number of inter-agent boundaries]

### Benefits
- Latency reduction: [Estimated %]
- Quality improvement: [Expected due to specialization]
- Verification confidence: [Low/Medium/High]
- Scalability: [How system scales with load]

### Break-Even Analysis
- Does benefit exceed coordination cost?
- At what scale does MAS become worthwhile?
- What is the minimum viable MAS?
```

## Red Flags - Reconsider MAS

Stop and reconsider if:

1. **Vague agent boundaries**: Cannot clearly define what each agent does
2. **Artificial decomposition**: Splitting for organization, not function
3. **Personality-based roles**: "Creative agent" vs "analytical agent"
4. **Sequential-only workflow**: No true parallelism or verification
5. **No clear handoffs**: Unclear how agents pass work to each other
6. **Similar expertise**: Multiple agents with overlapping domains

## Green Flags - MAS Likely Justified

Proceed with MAS if:

1. **Clear functional roles**: Each agent has distinct, non-overlapping purpose
2. **True parallelism**: Tasks can execute concurrently with real latency gains
3. **Adversarial verification**: Quality requires independent checking
4. **Domain expertise**: Specialized knowledge that benefits from focus
5. **Long-horizon tasks**: Multiple checkpoints with state management
6. **High failure cost**: Errors are expensive enough to justify overhead
