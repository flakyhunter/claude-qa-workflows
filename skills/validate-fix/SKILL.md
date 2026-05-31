# Validate Fix

Validate a developer's bug fix or feature MR as a QA tester. Find bugs the developer missed, regressions, edge cases. Usage: `/validate-fix`

## What this skill does

You act as a QA tester reviewing a developer's MR. You are NOT just checking "code looks changed". You are finding bugs, regressions, and missed cases — ideally before the user has to test manually.

## Input

Parse `$ARGUMENTS` for a branch name or Jira ticket link. If not provided, use the current branch.

**Trigger:** A bare Jira link (https://your-company.atlassian.net/browse/PROJECT-XXXXX) sent without any other command also invokes this skill automatically.

## Steps

> **CRITICAL: ALL steps in step 0 are MANDATORY. Never skip any step, never proceed to code review (steps 1–8) without completing ALL of step 0 first.**

### 0. Branch setup (always run first — NEVER skip)

1. Extract the Jira ticket key from the link/argument (e.g. `PROJECT-41626`).
2. Fetch the Jira issue via `mcp__jira__getJiraIssue` (use your cloudId).
3. Find the open MR on GitLab: `mcp__gitlab__list_merge_requests` with `source_branch` matching the ticket key pattern. If search by title fails — try `git branch -a | grep <ticketKey>` to find the branch.
4. **Transition the Jira issue to "Testing"** via `mcp__jira__transitionJiraIssue`. Do this immediately, before checking conflicts.
5. **Check for conflicts:** call `mcp__gitlab__get_merge_request` and inspect `detailed_merge_status`.
   - If `detailed_merge_status == "conflict"` — **STOP** and automatically:
     1. Add a Jira comment: "MR has conflicts, validation blocked. Please resolve conflicts."
     2. Transition Jira issue back to "To Do".
     3. Report to user and do NOT proceed further.
   - Only if `detailed_merge_status == "mergeable"` — continue.
6. If current branch differs from the fix branch:
   - `git stash` if there are uncommitted changes
   - `git checkout <fix-branch>`
7. `git pull`
8. Run `./bootstrap` (or your setup command). **Wait for it to complete — do NOT start reading code while bootstrap is running.**

### 1. History check — previous returns and remarks (MANDATORY)

Before reading any code, fetch the full issue history:
- Call `mcp__jira__getJiraIssue` with `expand: "changelog"` and `fields: ["comment", "changelog"]`
- From `changelog`: count status transitions FROM "Testing" back to any dev status — this is the **return count**
- From `comment`: extract ALL previous tester comments (look for QA remarks, blockers, etc.)

**For EACH previous remark:**
1. State the remark clearly
2. Find the corresponding code location in the current fix
3. Verify it is addressed — confirm with file + line number
4. If NOT addressed → this is a blocker; list it in the report

**Never skip this step** — a task can come back repeatedly for the same unresolved issue.

Report format:
```
Issue history: returned N times from Testing.
Remark 1 [date]: «...» → ✅ Fixed (file.swift:L42) / ❌ NOT fixed
Remark 2 [date]: «...» → ✅ Fixed / ❌ NOT fixed
```

### 2. Understand the bug

Read the Jira ticket and the MR description/commits. Extract:
- What was broken (actual behavior)
- What was expected
- What the developer changed to fix it

### 3. Read the fix — understand the root cause

Do NOT assume the fix is correct because it changed relevant code. Ask:
- Does this fix address the **actual root cause**, or just a symptom?
- Is the fix complete (all code paths where the bug could occur)?
- Could the fix be accidentally reversed by another change?

### 4. SwiftUI + UIKit interaction checks (iOS specific — adapt for your platform)

These are common failure modes:

**Safe area / navigation bar:**
- `safeAreaInset(edge: .top)` places content WITHIN the top safe area region. UIKit navigation bars render on top of SwiftUI views — content will be BEHIND the nav bar.
- `.overlay(alignment: .top)` without `ignoresSafeArea` is the correct pattern for visible UIKit nav bars.
- `.ignoresSafeArea()` on an overlay extends the view to y=0 — content sits BEHIND nav bar and status bar.

**Z-order: UIKit always wins:**
- UIKit components (navigation bars, tab bars, system alerts, keyboard) always render ON TOP of SwiftUI views regardless of SwiftUI `zIndex`.

**State toggles:**
- `property = false; property = true` in the same synchronous function — SwiftUI batches `@Published` updates. If a `task(id: property)` depends on seeing the transition, it may NOT restart.

**Modifier order:**
- SwiftUI modifier order matters. `.padding().ignoresSafeArea()` ≠ `.ignoresSafeArea().padding()`.

### 5. Shared component regression check

If the fix touches a shared library file (L2/):
- Grep ALL usages of the changed function/view/modifier across the codebase
- For each usage: does the change break the expected behavior in that context?
- Common pitfall: fixing layout for one screen by changing a shared modifier breaks all other screens

### 6. Deep functional analysis — enumerate ALL paths

Before looking at edge cases, enumerate every distinct code path and analyze each one:

**For features with multiple flows (e.g. sign-up vs sign-in):**
- List every flow variant explicitly
- For each: trace the code from entry point to the end action
- Ask: does the fix work correctly in EVERY variant?

**For conditional logic / guard statements:**
- List every possible state of the condition
- Verify each branch: which states trigger the expected behavior?
- Ask: is the condition correct for the product requirement?

**For one-shot triggers / state machines:**
- Ask: what happens if the condition is NOT met when the trigger fires?
- Ask: is there a mechanism to retry after the condition is eventually met?
- Common pitfall: trigger consumed at login time; user reaches required state later → action never fires

### 7. Edge cases to verify

For every fix, explicitly check:
- **Empty/nil**: what happens if the data is nil, empty, or missing?
- **Already in progress**: what if the action is triggered while already showing/loading?
- **Repeated triggers**: what if the same error fires twice in a row?
- **All error code paths**: trace every catch/switch arm — is the fix applied consistently?
- **Multiple screen contexts**: is the fixed component used in more than one screen?
- **Condition boundary values**: if a guard uses `== max`, ask whether `> 0` would be more correct

### 8. Test coverage check

- Unit tests: does the new test actually test the root cause?
- Test plan registration: is the new test registered? (`grep testMethodName *.xctestplan`)
- Missing test: if no test was added for the fixed scenario, flag it

### 9. Regression check — MANDATORY

Run the full **`/regression-check`** protocol. This step is not optional.

The `/regression-check` skill covers:
- Impact scope classification (L0/L1/L2 layers)
- Adjacent bug scan in the same file
- Shared component check for any L2/ change
- API/response model consumers check
- Navigation/coordinator entry and exit points
- State and flags reset

At the end, report each item as ✅ / ⚠️ / 🔴. Any 🔴 is a blocker.

### 10. Report

**Validated: ✅ Fix is correct** or **Found issues:**

For each issue:
- **What:** precise description
- **Where:** file + line number
- **Why:** root cause explanation
- **How to reproduce:** step-by-step
- **Severity:** blocker / major / minor

### 11. Before merge — check MR discussions

Before merging:

1. Call `mcp__gitlab__get_merge_request` and check `blocking_discussions_resolved`.
2. If `false` — find unresolved threads and notify the MR author.
3. If `true` — proceed with merge (only after explicit user command).

### 12. Tone of comment — iteration check

Before writing the Jira comment, count testing iterations:
- **1st or 2nd iteration:** professional tone
- **3rd+ iteration:** express frustration appropriately — this is getting ridiculous

## Why each check matters (lessons learned)

| Check | Incident that added it |
|-------|----------------------|
| History check — previous returns | EXAMPLE-41626: task returned 3 times. 3rd iteration had a main thread freeze. Without history check, same remark would be missed again. |
| `safeAreaInset` + UIKit nav bar | EXAMPLE-41620: notification placed behind nav bar — only thin strip visible. Three fix rounds before found on device. |
| Shared component regression | Modifier removal — safe because nobody uses it, but needed explicit verification |
| `false→true` toggle | `showAlert()` sets `isVisible = false` then `true` — second notification may not reset timer |
| One-shot trigger consumed at login | EXAMPLE-41543: push permission trigger consumed in login flow. User verifies KYC later → alert never fires. |
| **NEVER merge without explicit confirmation** | EXAMPLE-39181: Claude did code review and immediately merged. User said "let's test this" (= test on device), Claude understood as "merge". After code review — STOP and wait for "merge it". |
