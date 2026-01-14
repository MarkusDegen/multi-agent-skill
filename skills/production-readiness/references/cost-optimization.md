# Cost Optimization for Multi-Agent Systems

## The Cost Problem

Multi-agent systems can increase costs 10x or more without optimization. The hidden costs include:
- Token accumulation across agents
- Redundant context passing
- Inefficient model selection
- Unbounded retries

## Economics Discovery

Before optimizing costs, understand the economic model for your MAS.

### Discovery Questions

1. **What's the expected task volume?**
   - Tasks per day/week/month
   - Growth trajectory

2. **What's the tolerance for cost variance?**
   - Fixed budget ceiling vs. pay-per-use
   - Acceptable variance percentage

3. **How much would one successful run be worth?**
   - Value delivered per task
   - Cost of failure (manual fallback, customer impact)

4. **Do you anticipate bursty loads or steady flow?**
   - Peak vs. average volume ratio
   - Time-of-day patterns

### Back-of-Envelope Economic Model

```
Cost per task = (Input tokens × Input rate) + (Output tokens × Output rate)
Monthly cost = Tasks per day × 30 × Cost per task
Value ratio = Value per successful task / Cost per task
Break-even volume = Fixed costs / (Value per task - Variable cost per task)
```

### Economic Viability Check

| Question | Green Light | Yellow Light | Red Flag |
|----------|-------------|--------------|----------|
| Value ratio | > 10x | 3-10x | < 3x |
| Cost variance tolerance | > 50% | 20-50% | < 20% |
| Break-even timeline | < 3 months | 3-12 months | > 12 months |
| Manual fallback cost | 10x+ agent cost | 3-10x agent cost | < 3x agent cost |

### Model Routing Economics

| Task Value | Volume | Recommended Model | Rationale |
|------------|--------|-------------------|-----------|
| Low (<$0.01) | High | Haiku | Volume × cheap = affordable |
| Medium ($0.01-$1) | Any | Sonnet | Balance of capability/cost |
| High (>$1) | Any | Opus (critical path) | Quality worth the premium |

### Economics Output Template

```markdown
## MAS Economics Assessment

**Expected Volume**: [X] tasks/day
**Cost Ceiling**: $[X]/task or $[X]/month
**Value per Task**: $[X]
**Load Pattern**: [Steady / Bursty with X:1 peak ratio]

**Economic Model**:
- Estimated cost/task: $[X]
- Value ratio: [X]x
- Break-even: [X] tasks

**Viability**: [Green / Yellow / Red]
**Model Routing**: [Strategy based on value/volume]
```

## Token Budget Strategies

### Per-Agent Budget Architecture

```python
class TokenBudgetManager:
    def __init__(self, budgets: dict):
        self.budgets = budgets
        self.usage = defaultdict(lambda: {"input": 0, "output": 0})

    def allocate(self, agent_id: str, estimated_tokens: int) -> bool:
        """Check if agent can make request within budget."""
        budget = self.budgets[agent_id]
        current = self.usage[agent_id]

        remaining = budget.max_input_tokens - current["input"]
        return estimated_tokens <= remaining

    def record(self, agent_id: str, input_tokens: int, output_tokens: int):
        """Record actual usage."""
        self.usage[agent_id]["input"] += input_tokens
        self.usage[agent_id]["output"] += output_tokens

    def get_cost(self, agent_id: str) -> float:
        """Calculate cost for agent."""
        usage = self.usage[agent_id]
        model = self.budgets[agent_id].model
        rates = MODEL_RATES[model]

        return (
            usage["input"] * rates["input"] +
            usage["output"] * rates["output"]
        )
```

### Budget Configuration

```json
{
  "budgets": {
    "Planner": {
      "max_input_tokens": 4000,
      "max_output_tokens": 2000,
      "max_requests_per_workflow": 3,
      "model": "claude-3-haiku",
      "cost_ceiling_usd": 0.05
    },
    "Executor": {
      "max_input_tokens": 8000,
      "max_output_tokens": 4000,
      "max_requests_per_workflow": 10,
      "model": "claude-3-sonnet",
      "cost_ceiling_usd": 0.50
    },
    "Verifier": {
      "max_input_tokens": 6000,
      "max_output_tokens": 1000,
      "max_requests_per_workflow": 2,
      "model": "claude-3-haiku",
      "cost_ceiling_usd": 0.03
    }
  }
}
```

## Dynamic Model Routing

### Router Implementation

```python
class ModelRouter:
    TASK_COMPLEXITY = {
        "classification": "simple",
        "extraction": "simple",
        "summarization": "simple",
        "transformation": "medium",
        "analysis": "medium",
        "reasoning": "complex",
        "synthesis": "complex",
        "critical_decision": "critical"
    }

    MODEL_BY_COMPLEXITY = {
        "simple": "claude-3-haiku",
        "medium": "claude-3-haiku",  # Still efficient for medium
        "complex": "claude-3-sonnet",
        "critical": "claude-3-opus"
    }

    def route(self, task_type: str, context_size: int) -> str:
        """Select model based on task complexity and context."""
        base_complexity = self.TASK_COMPLEXITY.get(task_type, "medium")

        # Upgrade for large context
        if context_size > 50000 and base_complexity == "simple":
            base_complexity = "medium"

        return self.MODEL_BY_COMPLEXITY[base_complexity]
```

### Cost Comparison

| Model | Input $/1M | Output $/1M | Relative Cost |
|-------|------------|-------------|---------------|
| Haiku | $0.25 | $1.25 | 1x |
| Sonnet | $3.00 | $15.00 | 12x |
| Opus | $15.00 | $75.00 | 60x |

### Routing Decision Matrix

| Task | Tokens | Complexity | Model | Est. Cost |
|------|--------|------------|-------|-----------|
| Plan 10 tasks | 2K in, 1K out | Medium | Haiku | $0.002 |
| Execute code task | 8K in, 4K out | Complex | Sonnet | $0.084 |
| Verify results | 6K in, 0.5K out | Simple | Haiku | $0.002 |
| **Total** | | | | **$0.088** |

Without routing (all Sonnet): $0.276 (3.1x more expensive)

## Context Management

### Sliding Window with Summarization

```python
class ContextManager:
    def __init__(self, max_tokens: int = 4000, summary_threshold: int = 3000):
        self.max_tokens = max_tokens
        self.summary_threshold = summary_threshold
        self.context = []

    def add(self, message: dict):
        """Add message, compressing if needed."""
        self.context.append(message)
        current_tokens = self.count_tokens()

        if current_tokens > self.summary_threshold:
            self.compress()

    def compress(self):
        """Summarize older context."""
        if len(self.context) <= 3:
            return

        # Keep last 3 messages intact
        old_context = self.context[:-3]
        recent_context = self.context[-3:]

        # Summarize old context
        summary = self.summarize(old_context)
        summary_message = {"role": "system", "content": f"Previous context summary: {summary}"}

        self.context = [summary_message] + recent_context

    def count_tokens(self) -> int:
        """Estimate token count."""
        return sum(len(m["content"]) // 4 for m in self.context)
```

### Output Format Optimization

**Verbose format (agent-to-human):**
```json
{
  "analysis": "After examining the code...",
  "findings": [
    {
      "file": "src/main.py",
      "line": 42,
      "issue": "Potential null pointer",
      "severity": "high",
      "recommendation": "Add null check before..."
    }
  ],
  "summary": "Found 3 issues..."
}
```
Tokens: ~500

**Concise format (agent-to-agent):**
```json
{
  "f": [
    {"p": "src/main.py:42", "s": "high", "t": "null_ptr"},
    {"p": "src/utils.py:15", "s": "med", "t": "unused_var"}
  ]
}
```
Tokens: ~100 (80% reduction)

**IDs-only format (bulk operations):**
```json
{"ids": ["f1", "f2", "f3"]}
```
Tokens: ~20 (96% reduction)

## Anti-Patterns and Fixes

### Anti-Pattern 1: Full Context Every Call

**Problem:**
```python
# BAD: Sends entire conversation every time
response = llm.call(messages=full_conversation_history)
```

**Fix:**
```python
# GOOD: Managed context window
context_manager.add(new_message)
response = llm.call(messages=context_manager.get_context())
```

### Anti-Pattern 2: Unbounded Retries

**Problem:**
```python
# BAD: Retry indefinitely
while not success:
    response = llm.call(prompt)
```

**Fix:**
```python
# GOOD: Bounded retries with cost tracking
for attempt in range(MAX_RETRIES):
    if budget_manager.can_afford(agent_id, estimated_tokens):
        response = llm.call(prompt)
        budget_manager.record(agent_id, actual_tokens)
        if success:
            break
    else:
        raise BudgetExceeded(f"{agent_id} exceeded token budget")
```

### Anti-Pattern 3: Same Model for Everything

**Problem:**
```python
# BAD: Opus for classification
is_spam = opus.classify(email_content)
```

**Fix:**
```python
# GOOD: Appropriate model for task
is_spam = haiku.classify(email_content)  # 60x cheaper
```

## Cost Monitoring

### Metrics Dashboard

| Metric | Formula | Alert Threshold |
|--------|---------|-----------------|
| Cost per workflow | Sum of all agent costs | > $1.00 |
| Token efficiency | Output value / Input tokens | < 0.1 |
| Model distribution | % calls by model | Opus > 10% |
| Budget utilization | Used / Allocated | > 90% |

### Real-Time Cost Tracking

```python
class CostTracker:
    def __init__(self):
        self.workflows = {}

    def start_workflow(self, workflow_id: str):
        self.workflows[workflow_id] = {
            "start_time": datetime.utcnow(),
            "agents": {},
            "total_cost": 0
        }

    def record_call(
        self,
        workflow_id: str,
        agent_id: str,
        model: str,
        input_tokens: int,
        output_tokens: int
    ):
        cost = self.calculate_cost(model, input_tokens, output_tokens)

        workflow = self.workflows[workflow_id]
        if agent_id not in workflow["agents"]:
            workflow["agents"][agent_id] = {"calls": 0, "cost": 0}

        workflow["agents"][agent_id]["calls"] += 1
        workflow["agents"][agent_id]["cost"] += cost
        workflow["total_cost"] += cost

        # Alert if exceeding threshold
        if workflow["total_cost"] > COST_ALERT_THRESHOLD:
            self.alert(f"Workflow {workflow_id} cost: ${workflow['total_cost']:.4f}")

    def get_workflow_report(self, workflow_id: str) -> dict:
        workflow = self.workflows[workflow_id]
        return {
            "workflow_id": workflow_id,
            "duration_seconds": (datetime.utcnow() - workflow["start_time"]).seconds,
            "total_cost": workflow["total_cost"],
            "by_agent": workflow["agents"],
            "cost_per_call": workflow["total_cost"] / sum(
                a["calls"] for a in workflow["agents"].values()
            )
        }
```

## Optimization Checklist

### Pre-Deployment

- [ ] Token budgets configured per agent
- [ ] Model routing rules defined
- [ ] Context compression implemented
- [ ] Output format optimization for agent chains
- [ ] Cost ceilings set

### In Production

- [ ] Cost dashboards active
- [ ] Budget alerts configured
- [ ] Model distribution monitored
- [ ] Retry policies enforced
- [ ] Weekly cost reviews scheduled

### Optimization Targets

| Metric | Target | Typical Savings |
|--------|--------|-----------------|
| Model routing | < 20% calls to Opus/Sonnet | 40-60% |
| Context management | < 5K tokens average | 30-50% |
| Output optimization | < 200 tokens for chaining | 70-85% |
| Retry reduction | < 10% retry rate | 10-20% |
| **Combined** | | **50-70%** |
