---
name: commit-staged
description: Commit only Git changes already staged by the user, including selections made in SourceTree. Use when the user asks to commit, create a commit, commit staged changes, or commit the index. Inspect no unstaged or untracked content, never stage or push, and create an English Conventional Commit message with monorepo-aware scope.
---

# Commit Staged Changes

Treat the user's staged selection as authoritative. Create one commit from that selection without asking for confirmation.

## Guardrails

- Use only the Git index: inspect with `git diff --cached` commands and commit it as-is.
- Never inspect, modify, stage, restore, or otherwise act on unstaged or untracked content.
- Never run `git add`, `git push`, `git commit --amend`, or `git commit --no-verify`.
- Never modify source files or the staged selection.
- Let Git hooks run normally. If Git rejects the commit, report the error without bypassing the hook.
- Do not add AI attribution, `Co-authored-by`, or similar trailers.

## Workflow

### 1. Check and inspect the index

Run:

```bash
git diff --cached --quiet
git diff --cached --stat
git diff --cached
```

If `git diff --cached --quiet` exits successfully, stop and report:

> No staged changes to commit. Stage the files you want to commit first.

For a large staged diff, narrow only that diff:

```bash
git diff --cached -- <path>
```

Do not use `git status` or non-cached diff commands as a fallback.

### 2. Compose an English Conventional Commit message

Use:

```text
<type>(<scope>): <description>
```

Choose the most specific type: `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `style`, `build`, `ci`, or `chore`. Keep the description concise, imperative, specific, and without a trailing period.

For a monorepo, choose scope in this order:

1. The affected package name when one package is primary.
2. A shared subsystem or domain for one coherent cross-package change.
3. No scope when the staged changes span unrelated packages or no scope is clear.

Infer package names only from staged paths and content visible in the staged diff. Never read an unstaged working-tree manifest. Prefer a specific type over `chore`.

Examples:

```text
feat(auth): add token refresh support
fix(ui-kit): preserve disabled button styles
build(api): update runtime dependencies
docs: document monorepo setup
```

### 3. Commit immediately

Run without preview or confirmation:

```bash
git commit -m "<message>"
```

Use a short body only when essential. On success, report:

```text
Committed: <commit hash> <commit message>
```
