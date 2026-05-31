# Lessons Learned

This document collects real incidents that shaped the checks in these QA workflows. Each lesson is linked to a specific check in the skills.

## Why This Matters

Every check in `/validate-fix`, `/dev-fix`, and `/regression-check` exists because a bug slipped through without it. This isn't theoretical — these are production incidents.

When you customize these skills for your project, **add your own lessons**. The table format makes it easy to remember why a check exists and helps onboard new team members.

---

## Incident Catalog

### 1. History check — previous returns

**Incident:** Task returned 3 times from Testing. On 3rd iteration, there was a main thread freeze (9+ seconds) caused by synchronous clipboard access. Without checking the issue history, this same remark would have been missed again.

**Check added:** Always read previous tester comments and verify each remark is addressed before proceeding.

**Skill:** `/validate-fix` step 1

---

### 2. `safeAreaInset` + UIKit navigation bar

**Incident:** Notification banner placed using `safeAreaInset(edge: .top)` appeared behind the UIKit navigation bar — only a thin dark strip was visible. Developer committed three fix rounds before the issue was found by testing on a real device.

**Check added:** `safeAreaInset(edge: .top)` places content WITHIN the safe area region. UIKit nav bar renders ON TOP. Only use on screens with hidden nav bar.

**Skill:** `/validate-fix` step 4, `/code-review` item 13

---

### 3. One-shot trigger consumed at wrong time

**Incident:** Push notification permission prompt was supposed to show after user reaches verified KYC level. The trigger was set once during `performMainFlow()` at login. User signed in without max KYC → trigger consumed → user later verifies KYC in-session → alert never fires.

**Check added:** For one-shot triggers, always ask: "What if the required state is reached AFTER the trigger fires?"

**Skill:** `/validate-fix` step 6, `/regression-check` step 6

---

### 4. CodingKey missing → field always nil

**Incident:** Backend returned `display_number` (snake_case). Swift model had `displayNumber` property but no `CodingKey` mapping. Field decoded as `nil` every time. UI showed stale data silently — no error, just wrong data.

**Check added:** For every API response model change, verify CodingKeys match actual backend field names.

**Skill:** `/regression-check` step 4

---

### 5. Same fix needed in multiple places, applied to one

**Incident:** Parser fix applied to one API response struct. Same incorrect field name pattern existed in 3 other structs in the same file. Other endpoints continued failing.

**Check added:** Always grep for the same pattern in sibling structs and related files.

**Skill:** `/regression-check` step 2

---

### 6. L2/ change breaks distant consumer

**Incident:** `ToastManager.show()` return type changed from `Void` to `ToastID`. All callers were using it as fire-and-forget. Fortunately, `@discardableResult` was added, preventing build breaks. But without checking all call sites, this could have caused issues.

**Check added:** Any L2/ change requires grepping all consumers across L0/L1/L2.

**Skill:** `/regression-check` step 3

---

### 7. Merge without explicit confirmation

**Incident:** Claude performed code review and immediately merged the MR. User had said "let's test this" (meaning: test on device), but Claude interpreted it as approval to merge. Result: untested code merged to develop.

**Check added:** After code review, STOP and wait for explicit "merge it" command. "Let's test" ≠ "merge".

**Skill:** `/validate-fix` lessons table

---

### 8. `@Published` toggle doesn't re-fire

**Incident:** Alert system did `isVisible = false; isVisible = true` in the same function to reset a 3-second dismiss timer. SwiftUI batches `@Published` updates per RunLoop. If view was already showing, the net change was `true → true` — no transition seen, timer didn't reset.

**Check added:** Test same trigger twice in a row. Does the second one work?

**Skill:** `/validate-fix` step 4, `/code-review` item 16

---

### 9. Fallback on cache ≠ fix for parsing

**Incident:** HTTP 200 response with one malformed element (null in non-optional field). Developer added fallback on cached accounts. But cache was empty on cold start (first request always fails), so fallback never had data to return.

**Check added:** If root cause is DTO mismatch, fix the DTO. Cache fallback is secondary protection, not a solution.

**Skill:** `/dev-fix` lessons section

---

### 10. Stop-loss: third fix attempt is a signal

**Incident:** Five consecutive "defensive fixes" attempted on a shared singleton (idempotency guard, weak ref, async detach, deferred push, animation context removal). Each fix added complexity, none solved the race condition. Eventually, removing one of two entry points (architectural simplification) fixed it in 6 lines.

**Check added:** After 2 failed hypotheses, stop and reconsider architecture. Can we remove the problematic entry point instead of stabilizing it?

**Skill:** `/dev-fix` stop-loss section

---

## Template for Adding Your Own

```markdown
### N. [Short title]

**Incident:** [What happened — be specific]

**Check added:** [What we now verify to prevent this]

**Skill:** [Which skill and step contains this check]
```

---

## Key Patterns

Looking across these incidents, several patterns emerge:

1. **Silent failures are worse than loud ones** — CodingKey issue showed wrong data with no error
2. **One place fixed, siblings ignored** — Always grep for the same pattern
3. **Shared code has blast radius** — L2/ changes affect everything
4. **Timing matters** — One-shot triggers, state batching, race conditions
5. **Architectural simplicity beats defensive complexity** — Remove, don't stabilize

When reviewing code, ask: "Which of these patterns might apply here?"
