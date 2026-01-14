# Operational Runbook for Multi-Agent Systems

Use this guide to design operational procedures for running MAS in production. Work through each section to create a customized ops runbook.

## 0. Context Setup

Before designing operations, understand the deployment reality:

### Discovery Questions
- What environment will this run in (cloud, on-prem, VPC)?
- Who depends on its output?
- How mission-critical is it if it fails for an hour?
- Who is on the hook for cost and reliability?

### Risk Tier Classification

| Tier | Impact | Response Time | Example |
|------|--------|---------------|---------|
| Critical | Business stops | < 15 minutes | Payment processing, security |
| High | Major impact | < 1 hour | Customer-facing features |
| Medium | Moderate impact | < 4 hours | Internal tools, analytics |
| Low | Minor impact | Next business day | Nice-to-haves, experiments |

Classify your MAS and design operations accordingly.

## 1. Define Success & Failure

### Discovery Questions
- What counts as a "successful" run in user terms?
- What kinds of failures are acceptable, recoverable, or catastrophic?
- How will we detect silent failures?

### Service Level Objectives (SLOs)

Define measurable targets:

| SLO Type | Example Target | Measurement |
|----------|----------------|-------------|
| Availability | 99.5% uptime | Successful requests / Total requests |
| Latency | P95 < 10 seconds | Request duration percentiles |
| Quality | 95% correct outputs | Verified correct / Total outputs |
| Cost | < $0.10 per task | Total spend / Task count |
| Error rate | < 2% failures | Errors / Total requests |

### Failure Classification

| Failure Type | Example | Severity | Recovery |
|--------------|---------|----------|----------|
| Transient | Rate limit, timeout | Low | Retry with backoff |
| Degraded | Slow response, partial result | Medium | Fallback, alert |
| Systemic | Model down, config error | High | Escalate, rollback |
| Data corruption | State inconsistency | Critical | Stop, investigate |

## 2. Monitoring & Alerts

### Discovery Questions
- What signals can we observe today? (logs, metrics, dashboards)
- Who gets notified and how fast should they respond?
- What's actionable vs noise?

### Minimum Viable Observability Stack

```
Level 1: Structured Logs
├── What happened
├── When it happened
├── Which agent/task
└── Success/failure

Level 2: Metrics
├── Request rate
├── Error rate
├── Latency percentiles
├── Token usage
└── Cost per task

Level 3: Alerts
├── Error rate > threshold
├── Latency > threshold
├── Cost spike
└── Agent health check failure

Level 4: Traces (for debugging)
├── Full request path
├── Agent-to-agent calls
├── State transitions
└── Tool invocations
```

### Alert Design Principles

| Principle | Implementation |
|-----------|----------------|
| Actionable | Every alert has a documented response |
| Time-bound | Alert includes urgency level |
| Deduplicated | Group related alerts |
| Escalating | Auto-escalate if not acknowledged |

### Alert Routing Matrix

| Alert Type | Primary | Escalation | SLA |
|------------|---------|------------|-----|
| System down | On-call | Team lead → Manager | 15 min |
| High error rate | On-call | Tech lead | 1 hour |
| Cost spike | Owner | Finance + Tech lead | 4 hours |
| Quality degradation | Owner | Product + Tech lead | 24 hours |

## 3. Escalation & Recovery

### Discovery Questions
- Who owns incidents and how do they hand off?
- What's the rollback mechanism—config toggle, model revert, feature flag?
- How do we know recovery succeeded?

### Incident Flow

```
Detection → Classification → Response → Resolution → Postmortem

1. DETECTION
   └── Alert fires or user reports

2. CLASSIFICATION
   ├── Severity: Critical/High/Medium/Low
   ├── Scope: Single user / All users / System-wide
   └── Type: Performance / Error / Data / Security

3. RESPONSE
   ├── Acknowledge alert
   ├── Page appropriate responder
   ├── Begin investigation
   └── Communicate status

4. RESOLUTION
   ├── Apply fix or workaround
   ├── Verify recovery
   ├── Update status
   └── Document timeline

5. POSTMORTEM
   ├── Root cause analysis
   ├── Impact assessment
   ├── Action items
   └── Process improvements
```

### Rollback Procedures

| Mechanism | When to Use | Implementation |
|-----------|-------------|----------------|
| Feature flag | Bad feature behavior | Toggle off in config |
| Config rollback | Bad parameters | Restore previous config |
| Model rollback | Bad model behavior | Point to previous version |
| Code rollback | Bug introduced | Deploy previous version |
| Full rollback | Systemic failure | Restore entire previous state |

### Recovery Verification Checklist

- [ ] Error rate returned to baseline
- [ ] Latency returned to baseline
- [ ] No new alerts firing
- [ ] User-facing functionality confirmed
- [ ] State consistency verified
- [ ] Cost trajectory normal

## 4. Cost & Scaling

### Discovery Questions
- What's the daily task volume now, and expected growth?
- What's your budget tolerance per 1k tasks?
- How do you want to handle surges?

### Cost Management Framework

| Control | Purpose | Implementation |
|---------|---------|----------------|
| Budget alerts | Early warning | Alert at 50%, 80%, 100% of budget |
| Rate limiting | Prevent runaway | Cap requests per minute/hour |
| Model routing | Cost optimization | Route simple tasks to cheaper models |
| Auto-scaling | Handle demand | Scale up/down based on queue depth |
| Kill switch | Emergency stop | Disable system if cost exceeds threshold |

### Surge Handling Strategies

| Strategy | When to Use | Trade-off |
|----------|-------------|-----------|
| Queue and wait | Low urgency | Latency increases |
| Scale up | High urgency | Cost increases |
| Degrade quality | Cost-constrained | Quality decreases |
| Reject requests | At capacity | Availability decreases |

### Cost Monitoring Dashboard

Track these metrics:
- Cost per task (trending)
- Cost per agent (breakdown)
- Model utilization ratio (expensive vs cheap)
- Token efficiency (output value / input tokens)
- Budget burn rate (projected vs actual)

## 5. Change Management

### Discovery Questions
- How frequently will the model or toolset change?
- How do you test before rollout?
- Is there a review or approval step?

### Change Categories

| Category | Risk | Process |
|----------|------|---------|
| Configuration | Low | Direct deploy, monitor |
| Prompt changes | Medium | Test suite, staged rollout |
| Model updates | High | Shadow testing, gradual rollout |
| Architecture changes | Critical | Full review, canary, manual approval |

### Canary Release Process

```
1. Deploy to canary (5% traffic)
2. Monitor for 1 hour:
   - Error rate
   - Latency
   - Quality metrics
   - Cost
3. If metrics OK, expand to 25%
4. Monitor for 4 hours
5. If metrics OK, expand to 100%
6. Keep previous version ready for 24 hours
```

### Change Approval Matrix

| Change Type | Approvers | Documentation |
|-------------|-----------|---------------|
| Config tweak | Self | Commit message |
| Prompt update | Peer review | Change description + test results |
| Model change | Tech lead | Impact assessment + rollback plan |
| Architecture | Team + stakeholders | Design doc + migration plan |

## 6. Review Cadence

### Discovery Questions
- How often should we review metrics and incidents?
- Who participates?
- What triggers a design refresh?

### Scheduled Reviews

| Review | Frequency | Participants | Focus |
|--------|-----------|--------------|-------|
| Daily standup | Daily | On-call + team | Incidents, alerts, blockers |
| Weekly ops review | Weekly | Team + PM | Metrics, trends, priorities |
| Monthly business review | Monthly | Team + stakeholders | Cost, quality, roadmap |
| Quarterly architecture | Quarterly | Tech leads | Design refresh, tech debt |

### Review Triggers (Unscheduled)

| Trigger | Action |
|---------|--------|
| Major incident | Postmortem within 3 days |
| SLO breach | Root cause analysis within 1 week |
| Cost exceeds budget | Budget review within 1 day |
| User complaints spike | Quality review within 3 days |
| External change (API, model) | Impact assessment immediately |

### Metrics to Review

Weekly:
- Request volume and trends
- Error rate and types
- Latency percentiles
- Cost per task
- Open incidents

Monthly:
- SLO compliance
- Budget vs actual spend
- Quality scores
- User feedback summary
- Technical debt assessment

## Runbook Template

Use this template to create your operational runbook:

```markdown
# [System Name] Operations Runbook

## Overview
- Purpose: [What this system does]
- Owner: [Team/individual]
- Risk Tier: [Critical/High/Medium/Low]
- SLA: [Response time commitments]

## Service Level Objectives
| Metric | Target | Measurement |
|--------|--------|-------------|
| Availability | [X]% | [How measured] |
| Latency | P95 < [X]s | [How measured] |
| Quality | [X]% correct | [How measured] |
| Cost | < $[X]/task | [How measured] |

## Monitoring
- Dashboard: [Link]
- Logs: [Location]
- Metrics: [Location]

## Alerts
| Alert | Threshold | Responder | Procedure |
|-------|-----------|-----------|-----------|
| [Name] | [Condition] | [Who] | [Link to procedure] |

## Incident Response
### On-Call Rotation
[Schedule and contacts]

### Escalation Path
1. [First responder]
2. [Escalation contact]
3. [Management escalation]

### Common Issues and Fixes
| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| [Issue] | [Cause] | [Steps] |

## Rollback Procedures
### Feature Flag
[Steps to disable feature]

### Config Rollback
[Steps to restore config]

### Full Rollback
[Steps to restore previous version]

## Change Management
### Deployment Process
[Steps to deploy changes]

### Approval Requirements
[Who approves what]

## Review Schedule
- Daily: [What to check]
- Weekly: [What to review]
- Monthly: [What to assess]

## Contacts
- Primary: [Name, contact]
- Secondary: [Name, contact]
- Escalation: [Name, contact]
```
