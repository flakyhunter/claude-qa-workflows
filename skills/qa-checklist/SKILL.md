---
name: qa-checklist
description: Generate a structured QA checklist from branch diff or MR changes. Usage: /qa-checklist [branch_name] or /qa-checklist [source_branch] [target_branch]
user-invocable: true
---

# QA Checklist Generator

> **CRITICAL: DO NOT SKIP steps.** Always run the full diff (step 1), read the actual diffs (step 2), and categorize by module (step 3) before generating the checklist (step 5). Never invent test scenarios from the branch name alone.

Generate a comprehensive QA regression checklist by analyzing code changes between branches.

## Input

The user provides:
- A single branch name (compared against `develop` by default), OR
- Two branches: source and target, OR
- No arguments (uses current branch vs `develop`)

Parse the arguments from `$ARGUMENTS`:
- No args: current branch vs `develop`
- One arg: that branch vs `develop`
- Two args: first branch vs second branch

## Steps

1. **Fetch branch diff**
   ```bash
   git fetch origin --quiet
   git diff --stat origin/<target>...origin/<source>
   git diff origin/<target>...origin/<source> --name-only
   ```

2. **Analyze changed files** — read the actual diffs to understand what changed:
   ```bash
   git diff origin/<target>...origin/<source>
   ```

3. **Categorize changes by module** — group files by L0/L1/L2 layer and module name.

4. **Assess risk** for each change area:
   - **Critical** — auth, payments, trading, core networking, data persistence
   - **High** — UI flows that affect user actions, form validation, API contracts
   - **Medium** — UI cosmetic changes, localization, analytics
   - **Low** — documentation, test-only changes, comments

5. **Generate the checklist** in the format below.

## Output Format

```
# QA Checklist: <source_branch> vs <target_branch>

## Summary
- Files changed: N
- Modules affected: list
- Overall risk level: critical / high / medium / low

## Changes by Module

### [Module Name] (risk: high/medium/low)
**What changed:** brief description of the change
**Files:** list of changed files

**Test scenarios:**
- [ ] Scenario 1 — specific action to verify
- [ ] Scenario 2 — specific action to verify

**Regression zones:**
- [ ] Related feature that may be affected

---
(repeat for each module)

## Cross-cutting Checks
- [ ] Localization — if strings changed
- [ ] Dark mode — if UI changed
- [ ] iPad / different screen sizes — if layout changed
- [ ] Offline mode — if networking changed
- [ ] Performance — if data loading changed

## Smoke Test
- [ ] App launches without crash
- [ ] Login / logout works
- [ ] Main tabs load correctly
- [ ] No errors in Xcode console
```

## Rules

- Use specific scenarios — real screen names, buttons, and expected behavior from code
- If you see changes in mock bodies or test infrastructure — note test coverage
- If change affects feature toggles — specify which ones and expected state
- Keep output concise and actionable — QA should execute it step by step
- Output as text response, do NOT create files
