# Contribution 1: Fix Gitlab/JsonSafeParse: lib/gitlab/graphql/pagination/keyset/connection.rb

**Contribution Number:** 1  
**Student:** Hsin-Ya Chien  
**Issue:** [GitLab issue link](https://gitlab.com/gitlab-org/gitlab/-/issues/586070#note_3118224734)
**Status:** Phase 1

---

## Why I Chose This Issue

This Issue tries to addresses the `Gitlab/JsonSafeParse` violation in `lib/gitlab/graphql/pagination/keyset/connection.rb` by replacing `Gitlab::Json.parse` with `Gitlab::Json.safe_parse`. This change can enhance system stability by enforcing size and depth limits on JSON parsing, effectively preventing potential resource exhaustion from malicious or excessively large payloads. I chose this task as part of my onboarding to familiarize myself with GitLab's security best practices and the internal contribution workflow.

---

## Understanding the Issue

### Problem Description

Using `Gitlab::Json.parse` poses a security risk, as it may lead to resource exhaustion when processing malicious or excessively large payloads.

### Expected Behavior

Implement `Gitlab::Json.safe_parse` to enforce stricter limits on JSON parsing, thus preventing potential resource exhaustion and improve system resilience.

### Current Behavior

The codebase currently uses `Gotlab::Json.parse`, which lacks these protective constraints.

### Affected Components

`lib/gitlab/graphql/pagination/keyset/connection.rb`

---

## Reproduction Process

### Environment Setup

[Notes on setting up GDK or development environment - challenges you faced, how you solved them]

### Steps to Reproduce

1. [Step 1]
2. [Step 2]
3. [Observed result]

### Reproduction Evidence

- **Commit showing reproduction:** [Link to commit in your fork]
- **Screenshots/logs:** [If applicable]
- **My findings:** [What you discovered during reproduction]

---

## Solution Approach

### Analysis

[Your analysis of the root cause - what's causing the issue?]

### Proposed Solution

[High-level description of your fix approach]

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** [Restate the problem]

**Match:** [What similar patterns/solutions exist in the codebase?]

**Plan:** [Step-by-step implementation plan]

1. [Modify file X to do Y]
2. [Add function Z]
3. [Update tests]

**Implement:** [Link to your branch/commits as you work]

**Review:** [Self-review checklist - does it follow GitLab standards?]

**Evaluate:** [How will you verify it works?]

---

## Testing Strategy

### Unit Tests

- [ ] Test case 1: [Description]
- [ ] Test case 2: [Description]
- [ ] Test case 3: [Description]

### Integration Tests

- [ ] Integration scenario 1
- [ ] Integration scenario 2

### Manual Testing

[What you tested manually and results]

---

## Implementation Notes

### Week [X] Progress

[What you built this week, challenges faced, decisions made]

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** [Links to important commits]
- **Approach decisions:** [Why you chose certain approaches]

---

## Merge Request

**MR Link:** [GitLab MR URL when submitted]

**MR Description:** [Draft or final MR description - much of the content above can be adapted]

**Maintainer Feedback:**

- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitLab issues with similar problems]
