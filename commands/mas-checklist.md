---
description: Generate customized MAS design checklist based on project specifics
allowed-tools: Read, AskUserQuestion, Write
argument-hint: [optional: project-name]
---

# MAS Design Checklist Generator

Generate a customized checklist for designing a reliable multi-agent system.

## Gather Project Information

Ask the user about their MAS project:

1. **Project scope**: What problem is the MAS solving?
2. **Agent count**: How many agents are planned?
3. **Framework**: Which framework (LangGraph, CrewAI, AutoGen, custom)?
4. **Deployment stage**: Design, development, or production preparation?
5. **Key concerns**: Cost, latency, reliability, compliance?

## Generate Customized Checklist

Based on responses, generate a checklist covering:

### Section 1: Specification (Prevents 42% of failures)

- [ ] Each agent has explicit role definition (what it IS, not what it does)
- [ ] All agent inputs enumerated with source and format
- [ ] All agent outputs have defined schema
- [ ] Forbidden actions explicitly listed per agent
- [ ] Success criteria are measurable per agent
- [ ] Task spec is separate from coordination spec

### Section 2: Inter-Agent Alignment (Prevents 37% of failures)

- [ ] Agents are functionally orthogonal (no overlapping responsibilities)
- [ ] Input acknowledgment required (agents cite what they received)
- [ ] Structured references used ("Using Plan v3 from Planner")
- [ ] Controlled friction exists (critic, independent verification)
- [ ] State is explicit and persistent (blackboard or event log)
- [ ] Read/write permissions defined per agent per state section

### Section 3: Verification (Prevents 21% of failures)

- [ ] Verifier uses different prompts than generators
- [ ] Verifier checks against external constraints, not internal confidence
- [ ] No agent self-grades (generation separate from validation)
- [ ] Termination criteria defined (evidence thresholds, consistency checks)
- [ ] System fails loudly when criteria not met

### Section 4: Coordination Pattern

- [ ] Pattern selected (Planner→Executor→Verifier, Blackboard, Event-driven)
- [ ] Who speaks first is defined
- [ ] Who can overwrite state is defined
- [ ] Conflict resolution mechanism exists
- [ ] Communication termination conditions defined

### Section 5: Production Readiness (if applicable)

- [ ] Token budgets set per agent
- [ ] Model routing configured (Haiku/Sonnet/Opus by task complexity)
- [ ] Context management implemented (compression, sliding window)
- [ ] Distributed tracing enabled
- [ ] Metrics collection configured
- [ ] RBAC policies defined
- [ ] Audit logging enabled
- [ ] Compliance documentation prepared

### Section 6: Anti-Patterns Check

- [ ] No synchronous blocking chains
- [ ] No implicit state sharing
- [ ] Controlled friction exists (not perfect harmony)
- [ ] No unbounded context accumulation
- [ ] No personality-based roles ("creative agent", "smart agent")
- [ ] No generalist agents attempting everything

## Output Format

Generate the checklist as a markdown document that can be saved:

```markdown
# MAS Design Checklist: [Project Name]

Generated: [Date]
Framework: [Framework]
Stage: [Design/Development/Production]

## Status Summary
- Specification: [ ] / [X] complete
- Alignment: [ ] / [X] complete
- Verification: [ ] / [X] complete
- Coordination: [ ] / [X] complete
- Production: [ ] / [X] complete (if applicable)
- Anti-Patterns: [ ] / [X] verified

## Detailed Checklist

[Customized sections based on project specifics]

## Notes

[Space for project-specific notes]
```

Offer to save the checklist to a file in the project directory.

## Reference Skills

Load the agent-specification, coordination-patterns, and production-readiness skills for detailed guidance on checklist items.
