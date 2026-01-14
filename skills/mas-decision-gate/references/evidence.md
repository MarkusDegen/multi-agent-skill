# Research Evidence for MAS Decision Thresholds

## MAST Taxonomy Study (2025-2026)

Analyzed 150+ multi-agent system traces to identify failure patterns:

| Failure Category | Percentage |
|------------------|------------|
| Specification Issues | 41.77% |
| Inter-Agent Misalignment | 36.94% |
| Task Verification | 21.30% |

### Key Findings

1. **ChatDev correctness**: Only 25%
2. **Framework failure rates**: 60-87% across popular frameworks
3. **Architecture impact**: System design improvements yielded +9.4% performance gains independent of prompt changes

### Source

MAST: Multi-Agent System Failure Taxonomy - OpenReview 2025/2026

## Cost Data

### Multi-Agent Inefficiencies

- Without optimization: 10x cost increase common
- With systematic optimization: 30-50% reduction achievable
- Initial MAS deployment: 2-4x cost vs single agent

### Token Budget Strategies

| Strategy | Savings |
|----------|---------|
| Sliding window + summarization | 60-70% (conversations >5 turns) |
| Dynamic model routing | 30-50% |
| Concise output formats | 70-85% for chaining |
| IDs-only formats | 85-95% for bulk operations |

## Observability Data

- 89% of organizations implemented observability for agents
- 32% cite quality issues as primary production barrier
- OpenTelemetry becoming standard for vendor-agnostic observability

## Decision Framework Evidence

### Project Failure Rates

- 80% of AI projects fail due to inadequate architectural planning
- Partnership route 2x more successful than internal builds
- Focus on specific domains initially more successful than broad automation

### Specialist vs Generalist Evidence

| Metric | Specialist Agents |
|--------|-------------------|
| Token efficiency | 40-60% fewer tokens |
| Accuracy | Higher in specialized domains |
| Governance | Clearer audit trails |
| Energy | Reduced computational waste |

### Coordination Cost Scaling

- Race conditions scale quadratically: N(N-1)/2 potential conflicts for N agents
- Synchronous blocking chains often exceed single-agent latency
- Event-driven architectures provide fault tolerance through replayable events

## Compliance Deadlines

- **EU AI Act**: Broad enforcement August 2, 2026
- **SOC 2 Type II**: Now scrutinizes AI agent access patterns
- **GDPR**: Applies to agent data processing

## Framework-Specific Data

### Memory Architecture Comparison

| Framework | Memory Model |
|-----------|--------------|
| LangGraph | Most flexible, custom stores, graph-based state |
| CrewAI | Built-in structured types, role-based isolation |
| AutoGen | Lightweight message lists, external integrations |

### Benchmark Standards (2026)

**REALM-Bench:**
- 14 planning problems from basic to highly complex
- Scales along 3 dimensions: parallel threads, inter-dependencies, disruptions

**MAESTRO:**
- 12 representative MAS spanning popular frameworks
- Measures structural stability and temporal variability

## Key Evaluation Dimensions

1. **Planning & reasoning**: Task decomposition, adaptation
2. **Tool selection & execution**: Appropriate choice, correct usage
3. **Persistence**: Long-horizon focus despite setbacks
4. **Collaboration & coordination**: Multi-agent effectiveness
