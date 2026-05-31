# Claude QA Workflows

Production-ready Claude Code skills for automated QA workflows.

These are not toy prompts — they're battle-tested workflows used daily on a multi-app iOS codebase with 500+ UI tests.

## What's Inside

| Skill | Purpose |
|-------|---------|
| `/validate-fix` | Full QA validation of developer's MR: code review + regression check + edge cases |
| `/dev-fix` | QA engineer fixes bugs directly in developer's branch (root-cause, not symptom patch) |
| `/qa-checklist` | Generate regression checklist from git diff |
| `/regression-check` | Structured regression analysis (shared components, API models, state flags) |
| `/code-review` | AI-assisted code review with project-specific checks |

## Impact

These skills replaced 80% of manual QA review work:

| Metric | Before | After |
|--------|--------|-------|
| MR validation time | 2+ hours | 15 minutes |
| Missed regressions | ~20% per sprint | <5% |
| Developer feedback loop | Next day | Same hour |

## Quick Start

### 1. Install Claude Code CLI

```bash
npm install -g @anthropic-ai/claude-code
```

### 2. Copy skills to your project

```bash
cp -r skills/ /path/to/your/project/.claude/skills/
```

### 3. Customize CLAUDE.md

Copy `CLAUDE.md.example` to your project root and adjust:
- Project structure paths (L0/L1/L2 or your naming)
- Jira/GitLab project IDs
- Team conventions (language, commit format, etc.)

### 4. Use the skills

```bash
claude

# Then in Claude Code:
/validate-fix PROJECT-12345
/qa-checklist feature/new-login
/dev-fix !1234
```

## Requirements

- [Claude Code CLI](https://docs.anthropic.com/claude-code)
- GitLab MCP server (for MR operations) — or adapt for GitHub
- Jira MCP server (optional, for ticket integration)

## Skills Overview

### `/validate-fix`

The flagship skill. Performs complete QA validation of a developer's merge request:

1. **Branch setup** — checkout, pull, bootstrap
2. **History check** — previous QA returns, unresolved remarks
3. **Root cause analysis** — does the fix address the actual problem?
4. **SwiftUI/UIKit checks** — common iOS rendering traps
5. **Shared component scan** — L2 changes affect all consumers
6. **Edge cases** — nil, empty, concurrent, repeated triggers
7. **Regression check** — full `/regression-check` protocol
8. **Report** — structured findings with file:line references

Includes a "lessons learned" table with real incidents that shaped each check.

### `/dev-fix`

QA engineer fixes bugs directly in the developer's MR (with their permission). Philosophy:

- **Root cause, not symptom** — fix at the deepest appropriate layer
- **Global coverage** — find all consumers of the broken code, not just the reported screen
- **Real error capture** — use breakpoints to get actual error types, don't trust MR descriptions
- **Stop-loss** — after 2 failed hypotheses, step back and reconsider architecture

### `/qa-checklist`

Generates a structured QA checklist from git diff:

```bash
/qa-checklist feature/payments develop
```

Output:
- Files changed, grouped by module
- Risk assessment per change area
- Specific test scenarios for each change
- Cross-cutting checks (localization, dark mode, offline)
- Smoke test checklist

### `/regression-check`

Systematic regression analysis triggered automatically by `/validate-fix`:

1. Impact scope (L0/L1/L2 classification)
2. Adjacent bug scan (same pattern in sibling methods)
3. Shared component check (grep all usages)
4. API model consumers (CodingKeys, nil handling)
5. Navigation paths (entry/exit points)
6. State flags (one-shot triggers, logout reset)

### `/code-review`

AI-assisted code review with project-specific checks:

- Accessibility identifier conventions
- Test registration in xctestplan
- Enum value consistency in mocks
- SwiftUI + UIKit rendering traps
- Dead code detection
- Duplicate declarations

## Philosophy

These skills follow principles learned from real production incidents:

### 1. Root cause over symptom

```
BAD:  Add try/catch in the presenter where user saw error
GOOD: Fix the DTO layer so all consumers get correct data
```

### 2. Lessons learned table

Every skill has a table linking each check to the incident that added it:

| Check | Incident |
|-------|----------|
| `safeAreaInset` + UIKit nav bar | EXAMPLE-41620: notification hidden behind nav bar |
| One-shot trigger consumed at login | EXAMPLE-41543: KYC alert never shown |

### 3. Never skip steps

Skills are sequential for a reason. "Bootstrap before code review" exists because new files don't exist in Xcode without it.

### 4. Stop-loss

After 2 failed fix attempts on the same bug, stop and reconsider:
- Can we remove the problematic entry point instead of stabilizing it?
- Is this actually a backend bug we're trying to work around?
- Do we need real-device debugging?

## Customization

See [docs/how-to-customize.md](docs/how-to-customize.md) for:

- Adapting layer names (L0/L1/L2 → your structure)
- Adding project-specific checks
- Integrating with GitHub instead of GitLab
- Changing output language

## Examples

See the [examples/](examples/) folder for sample outputs from each skill.

## Contributing

PRs welcome! If you've adapted these for your stack or added useful checks, please share.

## License

MIT — use, modify, share freely.

## Author

Built by [@flakyhunter](https://github.com/flakyhunter) — AI Workflow Engineer specializing in test automation.

If you find this useful, star the repo and share with your QA team!
