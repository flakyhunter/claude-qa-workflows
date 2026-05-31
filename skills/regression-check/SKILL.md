# Regression Check

Mandatory regression analysis for ANY task going through QA testing — bugs, features, refactors. Usage: `/regression-check` or invoked automatically from `/validate-fix` and `/dev-fix`.

## Purpose

Every change, no matter how small, can break something adjacent. Regression check is NOT optional — it is a mandatory part of every validation cycle. The goal is to catch:
- The same bug pattern in related screens/components not covered by the fix
- Shared component breakage (L2/ changes affecting all consumers)
- State corruption introduced by the fix
- Silent data regressions (wrong API field, wrong default value)

## Steps

### 1. Determine the impact scope

Based on the changed files, classify each change:

| Layer | Changed files | Risk |
|-------|--------------|------|
| `L0/` only | App-level coordinator/config | Low — isolated to one app |
| `L1/<Module>/` only | Feature module | Medium — check other screens in the same module |
| `L2/` | Shared library | **HIGH** — EVERY consumer across all modules is at risk |
| Multiple layers | Mix of L0+L1+L2 | **HIGH** — full regression required |

### 2. For each changed file — scan for adjacent bugs

For every `.swift` file modified in the MR:
- Read the surrounding code (±50 lines from each change)
- Ask: is the same bug pattern present elsewhere in this file or in nearby files?
- Check if the fix was applied **consistently** — if the bug existed in method A, does it also exist in method B, C, D with the same pattern?
- Common example: fix applied to one API endpoint parser but same wrong field name in 3 other parsers in the same file

### 3. Shared component check (mandatory if any L2/ file changed)

If the MR touches ANY file in `L2/`:
```bash
# Grep all usages of the changed class/function across the project
grep -rn "ChangedClassName\|changedFunctionName" L0 L1 L2 --include="*.swift"
```

For each usage site:
- Does the changed behavior still satisfy what this caller expects?
- Did the function signature change? → All callers compile? (check bootstrap result)
- Did default behavior change? → Does each caller rely on the old default?

### 4. API / response model check

If a response model or API request was changed:
- Find all screens/presenters that display or process this data
- Verify each consumer handles the new field/type correctly
- Check: is the field optional? What happens if it's nil?
- Check: CodingKeys — does the key name match the backend field naming convention?

### 5. Navigation / coordinator check

If a coordinator, router, or flow transition was changed:
- Trace all entry points into the changed flow
- Trace all exit points (back navigation, success/failure, deep link)
- Verify each path still navigates correctly
- Check: does the fix break any existing navigation tests?

### 6. State and flags check

If a boolean flag, `@Published` property, or shared state was changed:
- Find every place that reads this flag
- Verify the new state transitions are correct for each reader
- Check: one-shot flags consumed at wrong time?
- Check: flag reset on logout/re-login?

### 7. Related screens smoke list

Based on the module changed, identify related screens that must be smoke-checked:

| Module changed | Screens to check |
|----------------|-----------------|
| `L1/Authorization/` | Sign In, Sign Up, PIN/FaceID, Forgot Password |
| `L1/Dashboard/` | Dashboard, Balance widget, Transactions widget |
| `L1/Wallets/` | Wallets list, Wallet details, Deposit, Withdraw |
| `L1/Trading/` | Platform accounts, Trading interface |
| `L2/UIKit/` | ALL screens that use the changed component |
| `L2/Services/` | ALL screens that display the changed data |
| `L2/Networking/` | Login flow, session refresh, all authenticated requests |
| `L0/AppCoordinator` | App launch, lock screen, offline mode, push navigation |

### 8. Regression verdict

For each item checked, state explicitly:
- ✅ No regression — reason
- ⚠️ Remark — describe what looks suspicious but isn't confirmed broken
- 🔴 Regression found — file:line, description, severity

**If any 🔴 found**: report to user before writing Jira comment. Ask "Create bug?" per issue.

## Key lessons (incidents that shaped this checklist)

| Lesson | Origin |
|--------|--------|
| CodingKey missing → field always nil | EXAMPLE-41796: `display_number` decoded as `displayNumber` without CodingKey — never decoded, UI showed stale data |
| Same fix needed in 3 parsers, only applied to 1 | Pattern seen repeatedly in response model files — always grep sibling structs |
| L2/ change breaks distant consumer | `ToastManager.show()` return type change — checked all call sites |
| State flag not reset on logout | Push permission trigger consumed at login — user verifies later → alert never shows |
| Main thread block | EXAMPLE-41626: 9s UI freeze — fix in one method doesn't mean other methods in codebase are correct |
