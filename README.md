# MAS Guidelines Plugin

A Claude Code plugin providing guidelines and tools for developing reliable Multi-Agent Systems (MAS) based on empirical research and best practices from 2026.

**Version 1.2.0** - Now includes 12 Factor Agents integration for engineering-first agent development.

## Overview

Multi-agent systems have 60-87% failure rates across popular frameworks, with failures categorized into three areas:

| Category | Percentage | Root Cause |
|----------|------------|------------|
| **Specification Issues** | 41.77% | Vague roles, implicit inputs, missing constraints |
| **Inter-Agent Misalignment** | 36.94% | Overlapping responsibilities, state conflicts |
| **Task Verification** | 21.30% | Self-grading, weak termination criteria |

This plugin helps you avoid these failure modes with decision frameworks, specification templates, coordination patterns, and automated design reviews.

## Features

### Skills (Specialized Knowledge)

- **mas-decision-gate** - Decide whether to use MAS vs single-agent
- **agent-specification** - Write proper agent specs that prevent 42% of failures
- **coordination-patterns** - Choose and implement proven coordination patterns
- **production-readiness** - Cost optimization, observability, governance, compliance

### Commands (User Actions)

- `/mas-decision` - Interactive decision wizard for "should this be multi-agent?"
- `/mas-checklist` - Generate customized design checklist for your project
- `/mas-review` - Review existing MAS design for failure patterns

### Agents (Autonomous Review)

- `mas-design-reviewer` - Analyze designs against MAST failure taxonomy
- `agent-spec-generator` - Generate complete agent specifications
- `mas-architect` - Design coordination patterns for specific use cases

### Enhanced Discovery Content (v1.1.0)

The plugin now includes comprehensive discovery frameworks:

**Agent Design Discovery** (`agent-specification/references/discovery-questions.md`)
- Context warm-up and purpose questions
- Memory architecture framework (Working/Episodic/Semantic)
- Reliability boundary identification
- Tool design and audit requirements
- Testing and observability planning

**Memory Architecture** (`coordination-patterns/references/state-management.md`)
- Memory type decision table
- Privacy and compliance considerations
- Implementation options with trade-offs
- Performance framing questions

**Operational Runbook** (`production-readiness/references/ops-runbook.md`)
- SLO definition framework
- Monitoring and alerting stack
- Incident response and escalation procedures
- Cost management and surge handling
- Change management processes
- Review cadence templates

**Simplicity Test** (`mas-decision-gate/SKILL.md`)
- Red/green flags for agent justification
- Deterministic alternative assessment
- Economic viability checking

**Economics Discovery** (`production-readiness/references/cost-optimization.md`)
- Task volume and cost tolerance questions
- Back-of-envelope economic model
- Value ratio and break-even analysis

### 12 Factor Agents Integration (v1.2.0)

This plugin now incorporates principles from the [12 Factor Agents](https://github.com/humanlayer/12-factor-agents) framework for engineering-first agent development:

| Factor | Principle | Where Applied |
|--------|-----------|---------------|
| F1 | Natural language to tool calls | agent-specification |
| F2 | Own your prompts | agent-specification |
| F3 | Own your context building | coordination-patterns |
| F4 | Tools are structured outputs | agent-specification |
| F5/6 | Unified execution/business state | coordination-patterns |
| F7 | Contact humans with tools | agent-specification |
| F8 | Own your control flow | coordination-patterns |
| F9 | Compact errors into context | production-readiness |
| F10 | Small focused agents | mas-decision-gate |
| F11 | Trigger from anywhere | production-readiness |
| F12 | Stateless reducers | coordination-patterns |

**Key additions:**
- **Prompt ownership patterns** - Version control prompts, avoid framework abstraction
- **Unified state schema** - Launch/pause/resume with combined execution + business state
- **Stateless reducers** - (state, event) -> new_state for replay and debugging
- **Error context management** - Feed errors back for self-correction, prevent spin-outs
- **Human-in-the-loop templates** - `request_human_input` tool patterns
- **Multi-channel triggering** - Slack, email, CLI, API, webhook adapters
- **Code-controlled DAG** - Break, switch, summarize, judge operations

See `agent-specification/references/twelve-factor-agents.md` for the complete reference.

## Installation

### Option 1: Local Installation

```bash
# Clone or copy to your plugins directory
cp -r mas-guidelines ~/.claude/plugins/
```

### Option 2: Project Installation

```bash
# Add to your project
cp -r mas-guidelines your-project/.claude-plugin/
```

### Option 3: Plugin Directory

```bash
# Use with --plugin-dir flag
claude --plugin-dir /path/to/mas-guidelines
```

## Usage Examples

### Deciding on Multi-Agent

```
> Should I use multi-agent for my code review system?

# Triggers mas-decision-gate skill
# Or use command:
> /mas-decision code review system with multiple reviewers
```

### Generating Agent Specs

```
> I need to create a specification for my Planner agent

# Triggers agent-spec-generator agent
# Generates complete spec with:
# - Explicit role definition
# - Input/output schemas
# - Forbidden actions
# - Success criteria
```

### Reviewing Designs

```
> Can you review my multi-agent architecture?

# Triggers mas-design-reviewer agent
# Analyzes against MAST taxonomy
# Identifies specification, alignment, verification issues
```

### Design Checklist

```
> /mas-checklist my-project

# Generates customized checklist covering:
# - Specification requirements
# - Alignment checks
# - Verification requirements
# - Production readiness
```

## Key Guidelines

### The Meta-Rule

> **If a single agent can do the job, do not use MAS.**
> Multi-agent systems are organizational scaling tools, not capability multipliers by default.

### When to Use MAS

Use MAS **only if at least one is true**:
- Tasks naturally decompose into semi-independent roles
- Parallel execution reduces latency by ≥40%
- Agents need distinct world models or incentives
- Long-horizon work requires internal verification

### Quantitative Thresholds

| Factor | Single-Agent | Multi-Agent |
|--------|--------------|-------------|
| Domains | < 3 | ≥ 3 |
| Reasoning steps | < 10 | ≥ 10 |
| Context needs | < 8K tokens | ≥ 8K tokens |
| Verification | Self-check OK | Adversarial needed |

## Plugin Structure

```
mas-guidelines/
├── .claude-plugin/
│   └── plugin.json           # Plugin manifest
├── skills/
│   ├── mas-decision-gate/    # Decision framework
│   ├── agent-specification/  # Spec templates
│   ├── coordination-patterns/# Architecture patterns
│   └── production-readiness/ # Production concerns
├── commands/
│   ├── mas-decision.md       # Decision wizard
│   ├── mas-checklist.md      # Checklist generator
│   └── mas-review.md         # Design review
├── agents/
│   ├── mas-design-reviewer.md
│   ├── agent-spec-generator.md
│   └── mas-architect.md
└── README.md
```

## Framework Compatibility

This plugin provides framework-agnostic guidance applicable to:

- LangGraph
- CrewAI
- AutoGen
- Google ADK
- Custom implementations

The principles apply regardless of framework choice.

## Research Foundation

Guidelines are based on:

- **MAST Taxonomy** (2025-2026) - Analysis of 150+ MAS failure traces
- **Google ADK Patterns** - Production-validated coordination patterns
- **Industry Research** - Cost optimization, observability best practices

## License

MIT

## Contributing

Issues and PRs welcome. Please ensure contributions align with the evidence-based approach of this plugin.
