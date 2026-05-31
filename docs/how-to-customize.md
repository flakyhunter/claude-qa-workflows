# How to Customize

This guide explains how to adapt the QA workflows for your specific project.

## 1. Project Structure

### Layer naming

The skills use `L0/`, `L1/`, `L2/` layer naming:

| Layer | Meaning | Your equivalent |
|-------|---------|-----------------|
| `L0/` | App targets, entry points | `App/`, `Targets/`, `Main/` |
| `L1/` | Feature modules | `Features/`, `Modules/`, `Scenes/` |
| `L2/` | Shared libraries | `Core/`, `Shared/`, `Common/`, `Libs/` |

**To customize:**

1. Open each skill file in `skills/`
2. Replace `L0/`, `L1/`, `L2/` with your paths
3. Update the module tables in `/regression-check`

### Example mapping

```
# Original (iOS multi-module)
L0/B2Core/           →  App/
L1/Authorization/    →  Features/Auth/
L2/Services/         →  Core/Services/

# Web project example
L0/                  →  apps/web/
L1/                  →  packages/features/
L2/                  →  packages/shared/
```

## 2. Jira Integration

### Replace placeholders

In `CLAUDE.md.example`:

```yaml
# Before
jira_base_url: https://your-company.atlassian.net
cloud_id: YOUR_CLOUD_ID
project_key: PROJECT

# After (your values)
jira_base_url: https://acme.atlassian.net
cloud_id: abc123-def456-...
project_key: ACME
```

### Get your cloud ID

```bash
curl -s "https://your-company.atlassian.net/_edge/tenant_info" | jq '.cloudId'
```

### Transition IDs

Jira transition IDs are project-specific. Find yours:

```bash
curl -u email:token "https://your-company.atlassian.net/rest/api/3/issue/PROJECT-123/transitions" | jq '.transitions[] | {id, name}'
```

Update the transition IDs in `/validate-fix`:
- "To Testing" transition
- "To Do" transition (for conflict rollback)

## 3. GitLab → GitHub

If you use GitHub instead of GitLab, replace MCP tool calls:

| GitLab | GitHub |
|--------|--------|
| `mcp__gitlab__list_merge_requests` | `mcp__github__list_pull_requests` |
| `mcp__gitlab__get_merge_request` | `mcp__github__get_pull_request` |
| `mcp__gitlab__mr_discussions` | `mcp__github__list_pr_comments` |
| `detailed_merge_status` | `mergeable_state` |

### GitHub-specific checks

Add to `/validate-fix` step 0:
```
- Check: `mergeable_state` is not "dirty" (conflicts)
- Check: all required status checks pass
```

## 4. Output Language

Skills default to outputting reports in English. To change:

1. Open each skill file
2. Find output templates / report sections
3. Translate headers and template text

### Example (Spanish)

```markdown
# Before
### Critical (blocks merge)

# After
### Crítico (bloquea merge)
```

## 5. Platform-specific checks

### iOS → Android

Replace SwiftUI/UIKit checks with Android equivalents:

| iOS Check | Android Equivalent |
|-----------|-------------------|
| `safeAreaInset` issues | `WindowInsets` / `fitsSystemWindows` |
| UIKit z-order | `elevation` / `translationZ` |
| `@Published` batching | `StateFlow` emissions |
| `.xctestplan` registration | Test class discovery |

### iOS → Web

| iOS Check | Web Equivalent |
|-----------|---------------|
| Safe area handling | CSS safe-area-inset |
| UIKit nav bar overlap | Fixed header z-index |
| SwiftUI modifier order | CSS specificity |
| Test plan registration | Jest/Vitest config |

## 6. Adding Custom Checks

### Project-specific code review rules

Add to `/code-review` under "Project-specific checks":

```markdown
N. **Your rule name** — description of what to check and why

Example:
8. **API versioning** — all new endpoints must include version in path (`/api/v2/...`)
```

### Domain-specific regression zones

Add to `/regression-check` step 7:

```markdown
| `L1/Payments/` | Checkout, Payment methods, Transaction history, Refunds |
| `L1/Subscriptions/` | Plans list, Upgrade flow, Billing, Cancellation |
```

## 7. Commit Message Format

Update in `/dev-fix` step 6:

```markdown
# Before
QA(PROJECT-XXXXX): <short description>

# Your format
fix(PROJECT-XXXXX): <description>
# or
[PROJECT-XXXXX] fix: <description>
```

## 8. Testing Framework

### XCTest → pytest

Update `/code-review`:

```markdown
# Before
- Test plan registration: `grep testMethodName *.xctestplan`

# After
- Test discovery: verify test file is in `tests/` directory with `test_` prefix
```

### XCTest → Jest

```markdown
# Before
- Every `func test*` must have entry in `.xctestplan`

# After
- Every `test()` / `it()` must be in a file matching `*.test.ts` pattern
```

## 9. MCP Server Configuration

Required MCP servers:

```json
{
  "mcpServers": {
    "gitlab": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-gitlab"],
      "env": {
        "GITLAB_TOKEN": "your-token",
        "GITLAB_URL": "https://gitlab.com"
      }
    },
    "jira": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-jira"],
      "env": {
        "JIRA_EMAIL": "you@company.com",
        "JIRA_TOKEN": "your-api-token",
        "JIRA_URL": "https://your-company.atlassian.net"
      }
    }
  }
}
```

## 10. Lessons Learned Table

The most valuable part of these skills is the "lessons learned" tables. Add your own:

```markdown
| Check | Incident |
|-------|----------|
| Always verify email format | PROJ-1234: Registration allowed `user@` without domain |
| Check timezone handling | PROJ-5678: Scheduled jobs ran at wrong time in prod |
```

Each row should link a check to a real bug that taught you to add it.
