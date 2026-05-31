---
description: Fix a QA-found bug inside a developer's existing MR. Always root-cause + global, never symptom patch. Usage `/dev-fix PROJECT-XXXXX` (bug ticket) or `/dev-fix !MR_IID` (MR to fix).
---

# Dev Fix

QA engineer fixes a bug as a developer — directly in the existing MR. Goal: not a point-fix on the screen where the bug appeared, but **eliminating the root cause** with coverage of all consumers.

## Philosophy

| Bad | Good |
|-----|------|
| Add try/catch in the presenter where user saw error | Move error handling to service/network layer where root cause is |
| Fix only the screen from bug report | Find ALL consumers of the same code, apply unified fallback |
| "Code works, fail-path ignored" | Check every execution branch: what does user see? |
| Quick commit → push | Regression check first → then commit |
| Silent commit in someone else's MR | MR thread explaining scope and reasoning |

**Principle:** the deeper the fix layer, the more global the coverage. L2 service > L1 presenter > specific callback.

## Usage

- `/dev-fix PROJECT-XXXXX` — fix by Jira ticket (find MR via link/branch)
- `/dev-fix !5484` — fix by MR IID
- `/dev-fix` (no args) — work with current branch

## Steps

### 0. Context gathering (mandatory, single pass)

Don't touch code without this:
1. `mcp__jira__getJiraIssue` with fields `["summary", "description", "status", "priority", "comment", "attachment"]`
2. Find MR: from Jira comments, `issuelinks`, or `mcp__gitlab__list_merge_requests` with `source_branch`
3. MR preflight:
   - `detailed_merge_status` — any conflicts?
   - `get_merge_request_approval_state` — review status (info, not blocker)
   - `pipeline_status` — is CI green?
4. HAR / screenshots / logs from Jira — download and read if available
5. Only after this — `git fetch`, `git checkout <branch>`, `git pull`, `./bootstrap`

Don't start reading code until you have full context. **Never** guess the stack from ticket title.

### 1. Reproduce mentally (or on simulator if possible)

- Read reproduction steps line by line
- Trace: user action → callback → service → request
- If reproducible on simulator — **reproduce first**, before any changes
- Note: "symptom — screen X shows text Y"

### 1.5. Real error capture (mandatory via breakpoint — don't trust MR description)

MR author and QA can describe error type incorrectly. **Don't trust textual description as sole source.**

Mandatory step before choosing fix level:
1. Find the point where error reaches UI — usually `handle(_ error:)` / `catch` in presenter
2. Ask user to set **breakpoint** there and reproduce
3. In debugger:
   ```
   po error
   po type(of: error)
   ```
4. Record the **full** dump: error type, nesting, payload

Example real dump:
```
AccountsServiceAsyncError.unknownError(
  Optional(RequestProcessError.server(HTTPResponse(status: 200, ...), 48975 bytes))
)
```

This tells you which layer generates the error and how it's wrapped. **Don't choose fix level or touch code before getting such dump.** Any "hypothesis fix" has ~50% chance of not working.

#### For UI-hangs / silent fails (no throw in catch blocks)

If symptom is "loader hangs", "screen doesn't open", "push doesn't happen" — **breakpoint in catch won't fire** because there's no error. Use **print diagnostics at key decision points**:

- Every branch of state machine (switch screenFlow, if isAvailable, ...).
- Entry/exit of async functions where `await` might hang.
- Before each `router.push` / `removeFromNavigation` / `dismiss`.
- On `setOutput` / register / unregister callbacks.

Minimal pattern:
```swift
print("🟣 HD.performFlow screenFlow=\(screenFlow) isEnabled=\(isEnabled)")
print("🔵 HD.showWidget activeVC=\(activeViewController != nil)")
```

Emoji prefixes make logs readable in Xcode console and easy to grep.

### 2. Root-cause analysis (key step)

Distinguish **symptom** and **cause**. Symptom = what user sees. Cause = where error originates.

Questions:
- Where does the error actually occur? (network layer? DTO parse? service? presenter?)
- What error type does it normalize to?
- How does error travel through stack? Where is it lost/propagated?
- What determines final UI behavior — error view? snackbar? silent fail?

**Anti-pattern:** fix presenter without understanding why service throws this error.

**Anti-pattern #2:** trust MR description labels. Author may be wrong. "Malformed 200" might actually be "JSON valid, but one element has `null` in non-optional field, decoder fails on it". Requires **different** fix.

### 3. Scope discovery (mandatory)

**Find all consumers of the same code/service/error type.** Use grep/Explore:

```
Grep "accountsService.loadAccounts" --include="*.swift"
Grep "AccountsServiceError" --include="*.swift"
```

For each consumer:
- How does it handle this error today?
- Does it show the same symptom as in the bug?
- If yes — it's also broken, even if user hasn't complained yet

**Don't stop at one screen.** Same root cause (malformed 200) can hit Wallets, Deposit, Withdraw, Platforms.

### 3.5. Architectural alternatives — ask BEFORE fix level (mandatory)

Before choosing fix level, ask yourself:

> "Can we simply **remove** the offending code path / entry point, instead of stabilizing it?"

Often the symptom arises not because code is broken in one place, but because a **duplicate entry point** creates a race on shared state. Stabilizing a race is fragile and complex. Removing the duplicate is durable and trivial.

**Triggers** (when to apply architectural simplification):
- Same service / SDK / state is shared between >1 entry point, and one breaks.
- Third-party SDK with **one-shot init** shared via singleton — race guaranteed.
- MR/ticket says "works from X, doesn't work from Y" — symptom of duplicate entry, not specific screen bug.
- Removing entry point doesn't lose user-facing functionality (alternative path exists).

**If architectural simplification applies — this is always Option 1.** Drilling into shared-state is Option 2.

### 4. Fix level selection

Choose the deepest level where fix doesn't break API contract:

| Level | When to apply | Risk |
|-------|---------------|------|
| **DTO / Response model** | Schema mismatch with backend (field expected non-optional, arrives `null`) | Low — affects parsing, auto-fixes all consumers |
| **Network layer** | Problem in transport / retry / auth — universal | High — affects whole app |
| **Shared service** | Problem in service logic, >1 consumer | Medium-high |
| **Feature service** | Problem in feature service within one module | Medium |
| **Presenter** | Only if bug is truly unique to this screen | Low |

**Heuristic by error type:**
- `RequestProcessError.server(200, N bytes)` → almost always **DTO layer**
- `RequestProcessError.server(>= 500, ...)` → **backend error**, fix on backend
- `CredentialsServiceError.unableToFetchAuthToken` → race on auth bootstrap, fix in network/auth layer
- `RequestProcessError.requestCancelled` → cancellation race, usually presenter (correctly ignore)

Fix level is chosen **after** getting real error dump, not by hypothesis.

### 5. Regression impact assessment (MANDATORY)

Before changing code — analyze:

1. **Consumers scan:** if changing L2 — list ALL consumers via grep.
2. **Behavior diff:** for each consumer — how does behavior change?
3. **Thread safety / concurrency:** new shared state? locks correct?
4. **Test coverage:** what tests cover the changed path? Will they fail?
5. **Run `/regression-check`** fully, record ✅/⚠️/🔴

Any 🔴 — stop, change approach.

### 6. Implement

Rules:
- **Small commits, focused.** One commit = one logical change.
- **Commit message format:**
  ```
  QA(PROJECT-XXXXX): <short description>

  <why at this level; what's covered, what's not>
  ```
- **DON'T rebase / amend** developer's commits
- **DON'T cleanup/refactor** in the same commit
- **DON'T expand MR scope** without discussing with author

### 7. Tests / mocks — DON'T write

**QA dev-fix touches only production code.** Unit tests, mocks, test infrastructure — don't touch. That's author's responsibility.

- If existing test fails from our fix → **don't change test**, stop, call author
- If you want to cover new code path → leave comment/suggestion in MR thread

### 8. Verify (mandatory order — BEFORE commit)

After applying fix and **before** suggesting commit/push — let user test manually:

1. `killall Xcode 2>/dev/null; true` — close Xcode if open
2. `./bootstrap` on current branch — regenerate workspace
3. `open <workspace>` — open fresh workspace
4. Tell user: "Test fix manually, then I'll commit."
5. **Wait for confirmation** — don't push/commit until user says fix works

### 9. Push + communicate

- `git push` to same MR branch (no force-push)
- Add thread / comment in MR:
  - **What was done:** "Added fallback at `AccountsServiceImpl` level instead of point patch in `WalletsPresenter`"
  - **Why at this level:** "Symptom PROJECT-41869 repeats on Wallets, but same error surface exists in N other presenters (Deposit, Withdraw, Platforms). Local patch would leave them vulnerable"
  - **What was verified:** "Regression check ✅ / unit tests ✅ / consumer scan ✅"
  - **What's NOT covered:** honestly — if something is out of scope
- **DON'T resolve** author's threads — only your own
- DON'T merge MR yourself — user / author does that

### 10. Update Jira

- Comment in bug ticket: what was fixed, in which branch/MR, what scope
- Status — **DON'T move** to Done until fix is merged and deployed. Leave in In Progress / Testing.

## Critical rules

1. **NEVER force-push** — always new commits
2. **NEVER rewrite developer's history** — amend only your own commits
3. **NEVER expand MR scope** without talking to author
4. **NEVER** `--no-verify`, `--no-gpg-sign`, bypass hooks
5. **NEVER** touch code outside fix scope (no cleanup, no refactor, no formatting)
6. **NEVER** claim "100% guarantee" / "definitely works" without verification on affected stand
7. If fix requires:
   - new architecture (new service / protocol)
   - affects >5 modules
   - changes public API
   - requires backend changes

   → **DON'T fix yourself**, escalate: create separate ticket and hand to developer.

## Stop-loss: when to stop iterating

After **two consecutive hypothesis-fixes** that didn't help (user reproduced symptom again) — **mandatory pause**:

1. **Roll back all speculative changes** (`git checkout -- <file>`).
2. **Don't propose #3 in the same plane.** Third attempt to stabilize same race / async-paths is anti-signal.
3. **Open architectural discussion with user:**
   - "Can we remove the offending entry point?"
   - "Can we consolidate N paths into 1?"
   - "Is this a backend bug we're trying to work around on client?"
4. **If no architectural path** — admit honestly: "Current tooling doesn't allow fix, need real-device debug, or escalation to module author."

## Debug recipes

### Decode error diagnosis: `RequestProcessError.server(200, N bytes)`

Symptom: HTTP 200 OK + body, but `JSONDecoder` fails → error surfaces as `RequestProcessError.server(200, N bytes)`. In 90% of cases this is not "malformed body", but **schema mismatch on one field**.

**Diagnosis steps:**

1. **Get on-wire body** — from HAR (Proxyman/Charles)
2. **Confirm body is valid JSON** (not brotli/gzip blob)
3. **Find culprit field via `jq | group_by(types)`**
4. **Find specific element** with anomaly
5. **Fix level:** almost always — **DTO layer**. Make field optional + default value.

### Binder/wrapper state trap

If code has a binder between `ServiceImpl` and presenter:

```swift
final class AccountsServiceToWalletsBinder: Wallets.AccountsService {
    var cachedAccounts: [Wallet] = []   // ⚠️ OWN cache, separate from Impl
}
```

Presenter reads `accountService.cachedAccounts` — this is **binder.cachedAccounts**, not `Impl.cachedAccounts`. Two different storages, not synced.

**Consequences:**
- Fix in `Impl` with fallback on `Impl.cachedAccounts` — **doesn't reach** presenter
- Binder's cache is **always empty** until first successful `source.loadAccounts()`

**Solution:** first fix root cause (DTO/network/auth). Cache fallback is **secondary** protection, not schema mismatch solution.

## Output template

At the end:

```
## Fix PROJECT-XXXXX in MR !YYYY

### Root cause
<one sentence>

### Fix level
<where: L2 service / L1 presenter / ...>

### Scope coverage
- Symptom in bug: screen X ✅
- Other vulnerable consumers: <list> ✅
- Not covered: <if anything remains>

### Real error (from breakpoint)
<exact error object dump: type + payload>

### Commit
`<hash>` QA(PROJECT-XXXXX): <msg>

### Regression check
<✅/⚠️/🔴 summary>

### Pushed to
<branch name>

### MR / Jira link
<link to new MR or parent MR thread>
```
