## Latest Update

- Added Contribution 2

# Contribution 2: [Issue Title]

**Contribution Number:** 2
**Student:** Hsin-Ya Chien
**Issue:** [GitLab issue link](https://gitlab.com/gitlab-org/developer-relations/contributor-success/contributors-gitlab-com/-/work_items/151)
**Status:** Phase 1

---

## Why I Chose This Issue

I chose issue #151 "Roll out ErrorState component consistently across all Vue pages" because it aligns with my Vue experience and my interest in improving frontend reliability at scale.

In previous projects, I've worked on Vue-based applications and implemented basic error handling patterns. This issue is a great opportunity to apply similar concepts in a larger, production-level codebase, especially in standardizing error handling across multiple pages.

I'm particularly interested in understanding how Gitlab structures error handling for different data-fetching patterns (e.g. Axios vs Apollo) and how to balance consistency with flexibility in cases like concurrent queries.

---

## Understanding the Issue

### Problem Description

From reading the issue thread, I understand the issue aims to standardize error handling across multiple Vue pages that currently make API calls without properly surfacing errors to users. In several pages (e.g. `IssuePage.Vue`), errors are either not handled at all or silently swallowed. This can lead to incomplete or misleading UI states without any visible feedback. The goal is to adopt a consistent pattern using `ErrorState.Vue`, so that failures are clearly communicated instead of failing silently

### Expected Behavior

- All pages that make API call should properly catch and handle errors.
- When an error occurs, the page should render the `ErrorState` components instead of incomplete data.
- Error handling should follow the pattern established in `ActivitiesPage.Vue`
- For concurrent queries (e.g. `IssuePage.vue`), the initial approach will follow a fail-fast startegy. Any failure should trigger the error state.

### Current Behavior

- Some pages do not implement error handling at all
- In certain cases (e.g. `IssuePage.Vue`), errors are caught but silently ignored, resulting in partial or empty data without notifying the user.
- There is no consistent pattern across pages, making behavior unpredictable.

### Affected Components

- `ErrorState.vue` (existing component to be reused)
- Vue page listed in the issue (e.g., IssuesPage.vue, LeaderboardPage.vue, UserPage.vue, etc.)
- Data fetching logic using both Axios and Apollo (useApolloClient)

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

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitLab issues with similar problems]

---

# Contribution 1: Fix Gitlab/JsonSafeParse: ee/app/models/ee/application_setting.rb

**Contribution Number:** 1  
**Student:** Hsin-Ya Chien  
**Issue:** [GitLab issue link](https://gitlab.com/gitlab-org/gitlab/-/issues/586111)
**Status:** Merged

---

## Why I Chose This Issue

This Issue tries to addresses the `Gitlab/JsonSafeParse` violation in `ee/app/models/ee/application_setting.rb` by replacing `Gitlab::Json.parse` with `Gitlab::Json.safe_parse`. This change can enhance system stability by enforcing size and depth limits on JSON parsing, effectively preventing potential resource exhaustion from malicious or excessively large payloads. I chose this task as part of my onboarding to familiarize myself with GitLab's security best practices and the internal contribution workflow.

---

## Understanding the Issue

### Problem Description

Using `Gitlab::Json.parse` poses a security risk, as it may lead to resource exhaustion when processing malicious or excessively large payloads.

### Expected Behavior

The codebase should use `Gitlab::Json.safe_parse` to ensure that maliciously crafted JSON fails gracefully by throwing a limit-exceeding error.

### Current Behavior

The unsafe `Gotlab::Json.parse` method could potentially cause a denial-of-service or unexpected behavior with maliciously crafted JSON.

### Affected Components

`ee/app/models/ee/application_setting.rb`

---

## Reproduction Process

### Environment Setup

Working branch: https://gitlab.com/gitlab-community/gitlab-org/gitlab/-/tree/fix-issue-586111

During the initial setup of the GDK development environment in Docker, several networking and service configuration issues occurred. The table below summarizes the main challenges and how they were resolved.

| Challenge                         | Cause                                                                           | Solution                                                             |
| --------------------------------- | ------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Services not accessible from host | Services bound to `gdk.local` inside the container (the host could not resolve) | Set `hostname: localhost` and `listen_address: 0.0.0.0` in `gdk.yml` |
| Frontend port mismatch            | Vite started on port `3038` instead of expected `3005`                          | Used `gdk tail vite` to identify the port and updated Docker mapping |
| IPv6 binding issue                | Vite bound to IPv6 loopback `::1`, causing host connection timeout              | Set `vite.listen_address: 127.0.0.1`                                 |
| Webpack / Vite conflict           | Both dev servers started simultaneously                                         | Disabled Webpack: `gdk config set webpack.enabled false`             |

### Steps to Reproduce

1. Create a reproduction spec at `ee/spec/models/ee/application_setting_repro_spec.rb`:

   ```ruby
   # frozen_string_literal: true

    require 'fast_spec_helper'
    require 'gitlab/json'

    RSpec.describe 'JSON Security Vulnerability', feature_category: :system_access do
      let(:deep_payload) { ('[' * 50000) + (']' * 50000) }

      it 'allows excessive nesting without restriction' do
        # This proves the parser currently lacks a safety depth limit (Potential DoS)
        expect { Gitlab::Json.parse(deep_payload) }.not_to raise_error
      end
    end
   ```

2. Run the test:
   ```Bash
   bundle exec rspec ee/spec/models/ee/application_setting_repro_spec.rb
   ```
3. Observed result:
   - Current Behavior: The test passes (Green `.`), meaning 50,000 layers of nesting are accepted without any security exception.
   - Security Risk: Extremely deep payloads can lead to memory exhaustion or process crashes (Killed by OS).

### Reproduction Evidence

- **Commit showing reproduction:** [Link to commit](https://gitlab.com/gitlab-community/gitlab-org/gitlab/-/commit/fdd9accab9f5d3605e34639f84b7b5a30535a2cb)
- **Screenshots/logs:** ![Reproduce json parse screenshot](image.png)
- **My findings:** Current JSON parsing behavior presents a DoS vulnerability. Without nesting limits, extremely deep payloads cause memory exhaustion and system crashes.

---

## Solution Approach

### Analysis

The `allowed_integrations_raw=(value)` method in `ApplicationSetting` calls `Gitlab::Json.parse` instead of `Gitlab::Json.safe_parse`. This bypasses the security safeguards and depth limits enforced by the GitLab JSON wrapper, allowing deeply nested payloads to cause resource exhaustion or DoS.

### Proposed Solution

Replace the call to `Gitlab::Json.parse` with `Gitlab::Json.safe_parse` so that the input is parsed through Gitlab's centrailized JSON safety layer.

This ensures:

- consistent JSON parsing behavior across the codebase
- Enforcement of safety guards implemented in `Gitlab::Json.safe_parse`
- Standardized error handling

### Implementation Plan

**Understand:** `ApplicationSetting#allowed_integrations_raw=(value)` bypasses JSON depth limits by using `parse` instead of `safe_parse`, risking DoS via resource exhaustion.

**Match:** The established pattern within the GitLab codebase is to utilize `Gitlab::Json.safe_parse` for handling untrusted or external JSON data.

**Plan:**

1. Replace `Gitlab::Json.parse(value)` with `Gitlab::Json.safe_parse(value)` in `ee/app/models/ee/application_setting.rb` line 555
2. Validation
   - Run the reproduction spec to confirm that deeply nested payloads are now rejected.
   - Verify that normal JSON payloads continue to parse correctly.

**Implement:** https://gitlab.com/gitlab-org/gitlab/-/merge_requests/226932/diffs?commit_id=31ac44442cd0e8d5019500785d1b41b07c6942c3

**Review:**

1. Confirm that the change only affects the JSON parsing path in `ApplicationSetting` and does not modify existing logic.
2. Ensure RuboCop passes with no new offenses.

**Evaluate:**

1. Add a model spec covering the nested JSON case.
2. Existing tests pass, confirming normal behavior is unchanged.
3. CI pipeline verifies the full test suite.

---

## Testing Strategy

### Unit Tests

### Integration Tests

- [x] Relied on existing CI suite: Since this is a minor refactor replacing `Gitlab::Json.parse(value)` with `Gitlab::Json.safe_parse(value)`, no new automated tests were added per instruction. I have verified that the existing test pipeline passed successfully.

### Manual Testing

---

## Implementation Notes

### Week 3 Progress

Replaced `Gitlab::Json.parse(value)` with `Gitlab::Json.safe_parse(value)` in `ee/app/models/ee/application_setting.rb` and successfully passed the full CI/CD pipeline.

### Week 4 Progress

Addressed maintainer feedback by adding test cases to ensure legitimate use cases are not impacted and that `safe_parse` limits are properly enforced.

### Code Changes

- **Files modified:** `ee/app/models/ee/application_setting.rb`
- **Key commits:** https://gitlab.com/gitlab-org/gitlab/-/merge_requests/226932/diffs?commit_id=31ac44442cd0e8d5019500785d1b41b07c6942c3
- **Approach decisions:** Opted for `Gitlab::Json.safe_parse` to adhere to GitLab's security best practice for handling potentially complex JSON input, ensuring robustness against parsing-related vulnerabilities.

---

## Merge Request

**MR Link:** https://gitlab.com/gitlab-org/gitlab/-/merge_requests/226932

**MR Description:** Replace unsafe `Gitlab::Json.parse` with `Gitlab::Json.safe_parse` in `ee/app/models/ee/application_setting.rb` to add built-in protections against DoS attacks from excessively large or deeply nested JSON payloads.

**Maintainer Feedback:**

- [3/25]: During the initial MR review, the maintainer raised a concern about whether the `safe_parse` limits could accidentally block legitimate use cases for `allowed_integrations`.

  After reviewing the data structure, we confirmed that:
  - `allowed_integrations` is a **flat array of strings**
  - The total number of possible integrations is **small (~40–50)**
  - The actual payload size is far below all `safe_parse` limits (depth, size, elements)

  This means the constraints are **safe and will not affect valid usage**.

- [3/27]: To address the feedback, I added test cases to verify that `safe_parse` correctly rejects malicious or extreme inputs:
  - **Deeply nested JSON**
  - Ensures protection against excessive recursion (DoS scenarios)
  - **Oversized JSON payload**
  - Verifies enforcement of size limits
  - **Nil input handling**
  - Confirms expected behavior for edge cases

  These tests focus on **boundary conditions and failure scenarios**, rather than normal usage.

**Outcome**

- Confirmed that `safe_parse` limits are **well within safe bounds**
- Added tests to ensure protections are **actively enforced**
- Improved confidence that the parsing logic is **robust against malformed input**

**Note on CI/CD**

After pushing the updates, several pipeline jobs failed (e.g., eslint, storybook build).
Based on log review, these failures appear to be:

- unrelated to the changes in this MR
- likely caused by limitations in the forked CI environment (e.g., missing generated assets)
  The branch has been rebased to the latest `master`, but the issue persists.

**Status:** Merged

## Resources Used

- https://docs.gitlab.com/development/secure_coding_guidelines/#when-to-use-gitlabjsonparse

---

## Overall Learnings & Reflections

## Contribution 1 – Learnings

#### Technical Skills Gained

- **Secure Parsing Practices:** Learned how to mitigate security risks from deeply nested or oversized JSON payloads by implementing parsing limits.
- **Validation via Testing:** Develop an understanding of how to validate security constraints through boundary and failure-case testing, and the gap between theoretical limits vs real-world data bounds
- **Git Workflow:** Gained experience with collaborative Git workflows, including interactive rebase, switching to SSH for more reliable syncing, and cherry-picking to handle large upstream divergence and maintain a clean commit history.
- **CI/CD Pipeline:** Learned how CI behavior differs between forked repositories and the main project environment.

#### Challenges Overcome

The upstream main branch was 1600+ commits ahead, leading to significant rebase conflicts and "Server Load" errors during HTTP fetches. I successfully resolved this by switching to SSH protocol for stable data transfer, resetting my local main to match the upstream head, and using `git cherry-pick` to move my changes onto the latest branch. This process eliminated unrelated conflicts and resulted in a single, clean commit.

#### What I'd Do Differently Next Time

Next time, I will regularly fetch and rebase from upstream during development and again before pushing changes. Staying synchronized with the main branch incrementally is much more efficient than resolving a massive divergence at the end.

## Contribution 2 – Learnings

---
