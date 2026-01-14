---
name: Production Readiness
description: This skill should be used when the user asks about "MAS production", "agent observability", "MAS cost optimization", "agent monitoring", "multi-agent governance", "MAS compliance", "token budget", "ops runbook", "incident response", "MAS alerting", or is preparing a multi-agent system for production deployment. Covers cost, observability, governance, compliance, and operational procedures.
version: 1.1.0
---

# Production Readiness for Multi-Agent Systems

## The Production Challenge

89% of organizations have implemented observability for agents, but 32% cite quality issues as the primary barrier to production. Production MAS requires first-class treatment of:

1. **Cost Optimization** - Multi-agent inefficiencies can increase costs 10x
2. **Observability** - Distributed tracing and failure classification
3. **Governance** - Dynamic RBAC and audit trails
4. **Compliance** - EU AI Act enforcement begins August 2, 2026

## Cost Optimization

### Token Budget Management

Multi-agent systems can cost 2-4x more than single agents. Systematic optimization achieves 30-50% reductions.

#### Per-Agent Token Budgets

```json
{
  "token_budgets": {
    "Planner": {
      "max_input_tokens": 4000,
      "max_output_tokens": 2000,
      "model": "claude-3-haiku"
    },
    "Executor": {
      "max_input_tokens": 8000,
      "max_output_tokens": 4000,
      "model": "claude-3-sonnet"
    },
    "Verifier": {
      "max_input_tokens": 6000,
      "max_output_tokens": 1000,
      "model": "claude-3-haiku"
    }
  }
}
```

#### Budget Enforcement

```python
def check_budget_before_call(agent_id: str, estimated_tokens: int):
    budget = token_budgets[agent_id]

    if estimated_tokens > budget.max_input_tokens:
        # Compress context before proceeding
        compressed = compress_context(context, budget.max_input_tokens)
        return compressed

    return context
```

### Dynamic Model Routing

Route tasks to appropriate model tiers:

| Task Type | Model | Cost Savings |
|-----------|-------|--------------|
| Classification | Haiku | 90% |
| Summarization | Haiku | 90% |
| Simple extraction | Haiku | 90% |
| Complex reasoning | Sonnet | Baseline |
| Critical decisions | Opus | -200% (worth it) |

### Context Management Strategies

| Strategy | Token Savings | Use Case |
|----------|---------------|----------|
| Sliding window + summarization | 60-70% | Conversations >5 turns |
| Concise output formats | 70-85% | Agent-to-agent chaining |
| IDs-only formats | 85-95% | Bulk operations |
| Selective context loading | 40-60% | Large knowledge bases |

### Anti-Pattern: Unbounded Context

**Problem**: Agents accumulate context without pruning.

**Impact**: Token costs escalate exponentially, systems fail at context limits.

**Fix**: Implement max_history_tokens budgets, compress older context.

## Observability

### Distributed Tracing Requirements

Capture complete execution paths:

```json
{
  "trace": {
    "trace_id": "workflow_uuid",
    "spans": [
      {
        "span_id": "uuid",
        "parent_span_id": null,
        "operation": "workflow.start",
        "agent": "Orchestrator",
        "start_time": "ISO8601",
        "end_time": "ISO8601",
        "attributes": {
          "user_request": "...",
          "tokens_input": 150
        }
      },
      {
        "span_id": "uuid",
        "parent_span_id": "prev_uuid",
        "operation": "plan.create",
        "agent": "Planner",
        "attributes": {
          "tokens_input": 1200,
          "tokens_output": 800,
          "model": "claude-3-haiku",
          "latency_ms": 450
        }
      }
    ]
  }
}
```

### Metrics to Collect

| Category | Metrics |
|----------|---------|
| **Cost** | Tokens per agent, cost per workflow, model utilization ratio |
| **Latency** | Per-agent latency, total workflow latency, queue wait time |
| **Quality** | Success rate, verification pass rate, retry rate |
| **Coordination** | Message volume, conflict rate, escalation rate |

### State Tracking for Debugging

Log state at key points:

```python
def log_state_transition(
    agent_id: str,
    operation: str,
    state_before: dict,
    state_after: dict
):
    """Log state changes for replay capability."""
    logger.info({
        "event": "state_transition",
        "agent": agent_id,
        "operation": operation,
        "state_diff": compute_diff(state_before, state_after),
        "timestamp": datetime.utcnow().isoformat()
    })
```

### Failure Classification

Use MAST taxonomy for automated failure classification:

| Category | Percentage | Examples |
|----------|------------|----------|
| Specification | 41.77% | Missing inputs, vague outputs, no constraints |
| Alignment | 36.94% | Silent ignoring, role confusion, state conflicts |
| Verification | 21.30% | Weak checks, premature termination, self-grading |

## Governance

### Dynamic RBAC for Agents

Static permission lists are insufficient. Implement dynamic governance:

#### Three Pillars

**1. Certified Identity and Purpose**

```json
{
  "agent": {
    "id": "planner_001",
    "name": "TaskPlanner",
    "purpose": "Decompose requirements into task graphs",
    "risk_level": "low",
    "data_access": ["requirements", "constraints"],
    "forbidden_data": ["pii", "credentials"]
  }
}
```

**2. Central Policy Engine**

```python
def check_policy(agent_id: str, action: str, resource: str) -> bool:
    """Check if action is permitted for agent."""
    agent = get_agent_config(agent_id)
    policy = get_policy(agent.role)

    checks = [
        action_aligns_with_purpose(action, agent.purpose),
        resource_in_allowed_data(resource, agent.data_access),
        not_in_forbidden(resource, agent.forbidden_data),
        not_chaining_too_many_actions(agent_id)
    ]

    return all(checks)
```

**3. Runtime Enforcement with Audit**

```python
def enforce_and_audit(agent_id: str, action: str, resource: str):
    """Intercept, enforce, and audit agent actions."""
    # Check policy
    permitted = check_policy(agent_id, action, resource)

    # Audit regardless of outcome
    audit_log.append({
        "timestamp": datetime.utcnow().isoformat(),
        "agent": agent_id,
        "action": action,
        "resource": resource,
        "permitted": permitted,
        "policy_version": current_policy_version
    })

    if not permitted:
        raise PolicyViolation(f"{agent_id} cannot {action} on {resource}")
```

### Implementation Phases

1. **Inventory**: Classify agents by risk level
2. **Define Roles**: Document purpose, boundaries, forbidden actions
3. **Integrate RBAC**: Every agent action passes through enforcement
4. **Policy-as-Code**: Version-control policies, peer review changes
5. **Continuous Review**: Analyze audit logs for anomalies

## Compliance

### EU AI Act (August 2, 2026)

Key requirements for AI agents:

| Requirement | Implementation |
|-------------|----------------|
| Transparency | Document agent capabilities and limitations |
| Human oversight | Escalation paths, human-in-the-loop for critical decisions |
| Risk management | Classify agents by risk, implement proportional controls |
| Technical documentation | Maintain specs, audit logs, test results |
| Accuracy/robustness | Verification processes, failure handling |

### Compliance Checklist

- [ ] RBAC with granular permissions
- [ ] Audit logs capturing all agent decisions
- [ ] Prompt/content redaction capabilities
- [ ] Policy enforcement at runtime
- [ ] SSO/SCIM integration
- [ ] PII handling and DLP controls
- [ ] Incident response procedures
- [ ] Regular security assessments

### SOC 2 Considerations

SOC 2 Type II audits now scrutinize:
- AI agent access patterns
- Data handling by agents
- Change management for agent updates
- Incident response for agent failures

## Production Checklist

### Before Deployment

- [ ] Token budgets set per agent
- [ ] Model routing configured
- [ ] Context management implemented
- [ ] Distributed tracing enabled
- [ ] Metrics collection active
- [ ] RBAC policies defined
- [ ] Audit logging enabled
- [ ] Compliance documentation complete

### Monitoring in Production

- [ ] Cost dashboards per workflow
- [ ] Latency alerts configured
- [ ] Error rate thresholds set
- [ ] State consistency checks active
- [ ] Audit log review scheduled
- [ ] Policy drift detection enabled

## Additional Resources

### Reference Files

For detailed implementation guides:
- **`references/cost-optimization.md`** - Detailed cost reduction strategies
- **`references/compliance-details.md`** - Full compliance requirements

### Related Skills

- **coordination-patterns** - Design observability into coordination
- **agent-specification** - Build governance into specs
