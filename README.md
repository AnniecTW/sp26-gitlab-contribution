# Contribution 1: Fix Gitlab/JsonSafeParse: ee/app/models/ee/application_setting.rb

**Contribution Number:** 1  
**Student:** Hsin-Ya Chien  
**Issue:** [GitLab issue link](https://gitlab.com/gitlab-org/gitlab/-/issues/586111)
**Status:** Phase 2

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

**Implement:** [Link to your branch/commits as you work]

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
