# Code Review

Perform a structured code review checking for project-specific issues as well as general quality.

## Project-specific checks (customize for your codebase)

1. **Accessibility identifier method** — verify correct method is used (e.g., `.identifier()` vs `.accessibilityIdentifier()`)
2. **Test plan completeness** — every `func test*` in changed files must have an entry in the relevant test plan
3. **Enum values in mock data** — grep enum definitions to verify values match exactly
4. **Dead code and unused imports** — flag any unreachable code, unused variables, or redundant imports
5. **Duplicate test annotations** — check for duplicate test IDs across the test suite
6. **Test helper pattern** — ensure helpers follow team conventions
7. **Environment-specific values** — no hard-coded URLs or config in shared modules

## Test-specific deep checks

8. **Navigation method name/return type consistency** — for every `tapXxxToYyy()` method: verify the return type matches what the method name promises AND cross-check what the calling test actually uses next.

9. **Assert method completeness** — for every `assertXxxState()` method: verify it covers the **full** state implied by its name.

10. **Test name truthfulness** — every test name must accurately describe what the test actually does. Words like "just deleted", "fresh", "newly created" imply in-test setup — verify the test body actually performs that action.

11. **Hardcoded fixture flakiness** — if a test uses a hardcoded account/email instead of creating state programmatically, flag it: the test is coupled to external infrastructure.

12. **Duplicate screen helpers** — when a screen class has two methods with similar semantics, flag the overlap.

## Output format

### Critical (blocks merge)
Issues that will cause test failures, build errors, or CI misses.

### Moderate (should fix before merge)
Code quality issues, convention violations, maintainability concerns.

### Minor (nice to have)
Style suggestions, optional improvements.

### Tests to re-run after fixes
List specific test methods or test plans that should be re-run.

## SwiftUI + UIKit rendering checks (iOS specific)

13. **`safeAreaInset(edge: .top)` + visible UIKit nav bar** — `safeAreaInset(edge: .top)` places content WITHIN the top safe area region (behind the UIKit navigation bar). UIKit nav bar renders on top of SwiftUI. Only safe on screens where navigation bar is hidden.

14. **`ignoresSafeArea()` + nav bar** — if an overlay uses `ignoresSafeArea()` AND adds padding for safe area, verify the math accounts for both status bar AND nav bar.

15. **UIKit z-order** — UIKit system chrome always renders ON TOP of SwiftUI views regardless of `zIndex`. Verify overlays are positioned in content area, not safe area region.

16. **`@Published` toggle in single function** — if a fix does `isShown = false; isShown = true` synchronously, verify SwiftUI's `.task(id:)` or `.onChange(of:)` will actually re-fire.

17. **Shared component change** — any change to a shared file affects ALL modules that import it. Before approving: grep every call site.

## Pre-submit self-review checklist

18. **Duplicate property declarations** — for every new property added, grep the same file for duplicate names.

19. **Referenced types exist** — for every class/struct/enum used as a return type, verify it exists in the repo.

20. **Accessibility identifiers verified against production code** — before writing any test locator, grep the production view file for the actual identifier.

21. **No assertion weakening** — removing an assertion to fix flakiness is forbidden. The correct fix is adding proper waits.

22. **One screen per file** — every page object class should live in its own file.

## Execution rules

**NEVER ask the user for permission to run read/search operations.** Execute all Bash, Grep, Glob, Read, and WebFetch calls immediately and autonomously. Only ask for approval before making code changes.

## Steps

1. Run `git diff` or read the changed files provided by the user
2. Check each project-specific item above
3. Run pre-submit self-review checklist on all changed files
4. Review general code quality (logic errors, duplication, readability)
5. Apply fixes directly for clear issues
6. Output the structured report above
7. For issues requiring user decision, list them separately with options

## MR description template

After the review, if the user asks to create or push an MR:

```
## Summary

[3–7 bullet points describing what was implemented/changed]

## Test plan

- [ ] [specific test to run or manual check step]
- [ ] ...
```

Rules:
- Summary bullets are concise, focused on "what and why"
- Test plan contains only actionable items
- No emoji or extra section headers
