---
description: Review an existing MAS design for failure patterns
allowed-tools: Read, Grep, Glob, AskUserQuestion
argument-hint: [optional: design-file-or-description]
---

# MAS Design Review

Review a multi-agent system design for common failure patterns based on the MAST taxonomy (41.77% specification, 36.94% alignment, 21.30% verification failures).

## Input Methods

### If file path provided:
Read the design document: @$ARGUMENTS

### If description provided as text:
Analyze the provided description.

### If no input:
Ask the user to either:
1. Provide a path to a design document
2. Describe their MAS architecture
3. Point to code files implementing the MAS

## Review Framework

Analyze the design against each failure category:

### Category 1: Specification Issues (41.77% of failures)

**Check for:**
- [ ] Vague role definitions ("helper agent", "smart agent")
- [ ] Implicit inputs (no enumeration of data sources)
- [ ] Unbounded outputs (no schema defined)
- [ ] Missing forbidden actions
- [ ] Unmeasurable success criteria
- [ ] Mixed task and coordination specs

**Red flags:**
- "The agent helps with..."
- "Outputs results"
- "As needed"
- No constraints section

### Category 2: Inter-Agent Alignment Issues (36.94% of failures)

**Check for:**
- [ ] Overlapping agent responsibilities
- [ ] Silent ignoring possible (no input acknowledgment)
- [ ] No state management strategy
- [ ] Implicit shared context
- [ ] No conflict resolution mechanism
- [ ] Perfect harmony design (no friction)

**Red flags:**
- Multiple agents with similar roles
- "Agents communicate as needed"
- No blackboard/event bus/state store
- "Agents collaborate"

### Category 3: Verification Issues (21.30% of failures)

**Check for:**
- [ ] Same agent generates and validates
- [ ] Verification uses same reasoning as generation
- [ ] "Looks good" acceptance criteria
- [ ] No termination conditions
- [ ] No external constraint checking

**Red flags:**
- Single agent workflow
- "If agent is confident"
- No verifier agent
- "Review and approve"

### Category 4: Anti-Patterns

**Check for:**
- [ ] Synchronous blocking chains
- [ ] Unbounded context accumulation
- [ ] No token budgets
- [ ] Personality-based roles
- [ ] Generalist agents

## Output Format

```markdown
# MAS Design Review

**System**: [Name/Description]
**Review Date**: [Date]

## Overall Assessment

**Risk Level**: [LOW / MEDIUM / HIGH / CRITICAL]
**Estimated Failure Categories**:
- Specification: [X]% risk
- Alignment: [X]% risk
- Verification: [X]% risk

## Findings

### Critical Issues (Must Fix)

1. **[Issue Title]**
   - Category: [Specification/Alignment/Verification]
   - Description: [What's wrong]
   - Evidence: [Quote or reference from design]
   - Recommendation: [How to fix]

### Warnings (Should Fix)

1. **[Issue Title]**
   - Category: [Category]
   - Description: [Description]
   - Recommendation: [Recommendation]

### Suggestions (Consider)

1. **[Suggestion]**

## Checklist Results

| Check | Status | Notes |
|-------|--------|-------|
| Explicit roles | [PASS/FAIL] | |
| Input enumeration | [PASS/FAIL] | |
| Output schemas | [PASS/FAIL] | |
| ... | | |

## Recommended Actions

1. [Highest priority action]
2. [Second priority action]
3. [Third priority action]

## References

For detailed guidance on fixing issues:
- Specification issues: Load agent-specification skill
- Alignment issues: Load coordination-patterns skill
- Verification issues: Load mas-decision-gate skill (verification section)
- Production concerns: Load production-readiness skill
```

## Interactive Follow-up

After providing the review, ask if the user wants:
1. Detailed guidance on fixing specific issues
2. Template for proper agent specifications
3. Recommended coordination pattern for their use case
4. Production readiness checklist

## Reference Skills

This review draws on guidance from:
- agent-specification skill for specification checks
- coordination-patterns skill for alignment checks
- production-readiness skill for anti-pattern detection
