# commit-generate - Documentation

Last updated: 2026-11-30

> Back to [README](../README.md)

## Prerequisites

- An agent harness that loads `SKILL.md` skills and can run shell commands
- Git (with `git diff --cached`, `git status --short`, and `git branch --show-current`)
- The target project must be a Git repository

## Installation

`<skills-dir>` is the skill directory your harness scans.

### Clone from GitHub

```bash
git clone https://github.com/agenvoy/skill-commit-generate.git \
    <skills-dir>/commit-generate
```

### Verify Installation

```bash
ls <skills-dir>/commit-generate/SKILL.md
```

Invoke it from your harness with `/commit-generate`.

## Usage

### Basic

```bash
# 1. Stage the files you want in the commit
git add <file1> <file2>

# 2. Invoke the skill from your harness
/commit-generate
```

Example output:

```
feat(Runtime): Add Docker environment auto-detection and database path switching
feat(Runtime): 新增 Docker 環境自動偵測與資料庫路徑切換機制
```

The skill only prints the message; it never runs `git commit`.

### Unstaged File Reminder

Files in the same module as the staged ones but still at ` M` are listed above the message:

```
⚠️ Unstaged files in the same module: internal/auth/token.go

fix(Auth): Fix token expiration not handled correctly during login
fix(Auth): 修正登入時 token 過期未正確處理的問題
```

The message still describes only the staged content.

### Multi-Topic Changes

When the staged diff spans unrelated modules or touches 2+ primary tags:

```
⚠️ Multi-topic change detected; consider splitting into multiple commits:
- Auth module refactor: internal/auth/*.go
- UI style tweaks: web/styles/*.css

If merging anyway, the rollup description is:
refactor: Split auth module and adjust UI styles
refactor: 重構認證模組並調整 UI 樣式
```

When the topics cannot build on their own (for example, a new API parameter depends on a type added in the same diff), the skill skips the split suggestion and emits one message for the main intent.

Omit the scope and write `tag: ...` when the change spans domains that cannot be summarized under one module.

### No Staged Changes

```
No staged changes. Run `git add` first to select files to commit.
```

## Configuration Reference

### Data Sources

| Command | Purpose | Scope of Influence |
|---------|---------|--------------------|
| `git diff --cached` | Changes to describe | Sole content source |
| `git status --short` | Find same-module files left unstaged | Reminder only |
| `git log --oneline -10` | Existing tag and scope vocabulary and granularity | Wording only |
| `git branch --show-current` | Intent carried by the branch name | Wording only |

The four reads are independent and run in parallel. `git log` and the branch name never change the tag choice; the rules win whenever they conflict.

### Classification Tags

| Tag | Use Case |
|-----|----------|
| `feat` | New feature, endpoint, or component |
| `fix` | Bug fix, error handling, nil check |
| `update` | Adjust existing behavior or parameters |
| `add` | New file or resource (non-feature) |
| `remove` | Delete code or files |
| `refactor` | Refactor without behavior change |
| `perf` | Performance optimization |
| `style` | Formatting and layout |
| `doc` | Documentation and comments |
| `test` | Test-related changes |
| `chore` | CI/CD, tooling, dependency management |
| `security` | Security patch |
| `breaking` | Breaking change |

### Tag Priority

```
BREAKING > FEAT > FIX > SECURITY > UPDATE > REFACTOR > PERF > others
```

### Breaking Signals (hit → `breaking`)

Criterion: after upgrading, users or programs outside the repo fail when using the old way, and no compatibility path exists. If the old usage still works (compat alias, kept-but-deprecated, fallback, automatic migration), it is not breaking. Callers updated within the same diff do not count, and neither do changes users perceive only as improvements or not at all.

| Category | Signal |
|----------|--------|
| HTTP API | Endpoint deletion, URL change, new required request parameter, response field removed or type changed, status code semantics change |
| CLI | Flag or subcommand deletion, new required positional argument, semantic change to existing flag |
| User config / env | Delete existing key, add required key, type or format change on existing key |
| User data | DB schema or stored file format change that leaves existing data unreadable |
| Library public API | Only packages meant for external import: exported symbol removal, signature change, import path change |

Not breaking: application-internal code (Go `internal/`, unpublished packages, exported symbols used only inside the repo), internal mechanism rewrites with unchanged or better user-facing results, signature changes whose callers are all updated in the same diff, and new interfaces shipped while the old one stays available or compatible; only the later commit that actually removes the old interface is breaking.

Non-breaking changes map to a tag by what users perceive:

| Direction | Tag |
|-----------|-----|
| Users gain a new capability or experience (new parameter, mode, option) | `feat` |
| Wrong behavior gets corrected (broken, incorrect result, vulnerability) | `fix` (`security` when a Security signal hits) |
| Users notice nothing: renames, field cleanup, internal API tweaks, compatible replacements | `refactor` |

| Diff | Verdict |
|------|---------|
| Delete exported functions under `internal/`, repo callers removed in the same diff | `remove` or `refactor` |
| Add `/v2/send` while `/v1/send` stays and forwards to it | `feat` |
| Rename a config key while still accepting the old name | `update` |
| Remove a public HTTP endpoint with no replacement | `breaking` |
| Change a library function's return type from `float64` to a struct | `breaking` |

### Security Signals (hit → `security`, unless Breaking also hits)

| Category | Signal |
|----------|--------|
| Injection | SQL / XSS / Command / LDAP / Template injection |
| AuthZ | Missing auth check, privilege escalation, JWT validation gap |
| Sensitive data | Remove secrets, tokens, or PII from log / response / error message |
| Hardcoding | Remove hardcoded secrets, tokens, default passwords |
| Web security | CSRF / CORS / CSP / HSTS patches |
| CVE | Dependency CVE patches (upgraded from `chore: upgrade` to `security`) |

### Multi-Topic Criteria

Any one of the following triggers detection:

- Diff touches 2+ primary tag categories (`feat` / `fix` / `refactor` / `breaking` / `security`)
- Changed files span 2+ semantically unrelated modules (top-level directory or package boundary)
- A single commit contains 3+ unrelated topics

After a hit, the skill checks whether each topic can be committed on its own and still build with complete behavior. Topics that share the same new code, depend on a type or function the other adds, or mix within one hunk cannot be decoupled and do not count as multi-topic.

| Staged content | Verdict |
|----------------|---------|
| A new API parameter depends on a permission type added in the same diff; the frontend sends the new parameter | Cannot decouple, single commit |
| A field-rename hunk sits in the same code as a new feature | Cannot decouple, single commit |
| A new feature plus an independent bug fix in another module, each building alone | Decouplable, suggest a split |

Formatting, comment-only tweaks, and dependency bumps can ride along with the primary commit and do not count as multi-topic.

### Output Format Rules

| Rule | Description |
|------|-------------|
| Format | `tag(Scope): English description` / `tag(Scope): 繁體中文描述`; omit the scope for cross-module or global changes (root config, dependency bumps, CI) |
| Single tag | Pick the tag that best represents the core intent |
| Scope | The main module or domain; acronyms in caps, other words capitalized (`TUI`, `CLI`, `API`, `Daemon`, `Auth`, `DB`); prefer module names already in the log and do not repeat the scope inside the description |
| English subject | Imperative mood, at most 72 characters |
| Traditional Chinese body | At most 50 characters, verb-first (新增 / 修正 / 重構 / 移除 / 優化) |
| Merge related changes | Roll small edits into a single description |
| Single topic first | Warn and suggest a split before any multi-topic rollup |
