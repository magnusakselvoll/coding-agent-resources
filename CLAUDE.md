# CLAUDE.md

Instructions for Claude Code when working on this repository.

## Project Context

This repository contains shared resources (skills, agents, documents) for AI coding assistants. The content is primarily Markdown files. There is no build step or application code.

## Issue Tracking

Issues are tracked in GitHub. Use `gh issue list` to see open issues and `gh issue view <number>` for details.

## Git Workflow (GitHub Flow)

Always use GitHub Flow when working on issues:

1. **Create a feature branch** before making any file edits — no exceptions:
   - First fetch and checkout latest main: `git fetch origin && git checkout main && git pull`
   - Branch name format: `<issue-number>-<short-description>` (e.g., `3-add-code-review-skill`)
   - Create and checkout the branch: `git checkout -b 3-add-code-review-skill`
   - **Do not read or edit any files until the branch is created.** This prevents accidentally committing to main (direct pushes to main are blocked).
   - **Only use worktrees** when explicitly asked (e.g., "use a worktree", "work on several issues in parallel")

2. **Commit** changes with descriptive messages:
   - Use conventional commit prefixes: `feat:`, `fix:`, `refactor:`, `docs:`, `chore:`, `ci:`
   - Write commit messages as plain double-quoted strings — no heredocs, no `$()` substitution
   - Each `-m` value must be a single line — newlines inside a `-m` string cause a "quoted characters in flag names" error
   - For multi-line messages use separate `-m` flags, one per line: `git commit -m "docs: add code review skill" -m "Covers pull request review patterns and checklist"`

3. **Push** the branch and **create a PR**:
   - **Ask before creating the PR** — the user may have feedback based on the content
   - PR title should be descriptive of the change
   - Reference the issue in the PR body with `Closes #<issue-number>` to auto-close on merge
   - Pass `--title` and `--body` as plain strings to `gh pr create` — no heredocs, no command substitution, and no backticks (backticks in strings trigger a command substitution approval prompt even when used as markdown formatting)
   - Always pass `--head <branch-name> --base main` to `gh pr create` — without these, `gh` picks up the main repo context and fails with "head branch is the same as base branch"

4. **Merge** after review (squash merge preferred for clean history)

5. **Clean up** after the user confirms a PR is merged:
   - `git fetch origin && git checkout main && git pull`
   - `git branch -d <branch-name>`

### Worktree usage (only when explicitly requested)

When the user asks to use a worktree or work on multiple issues in parallel:

- Create a worktree: `git worktree add .claude/worktrees/3-add-code-review-skill -b 3-add-code-review-skill`
- All file reads/edits/writes must use the full worktree path, e.g. `.claude/worktrees/<branch-name>/claude/skills/...`
- Run all git commands in the worktree using `-C`: `git -C .claude/worktrees/<branch-name> <command>`
- Do NOT use `cd .claude/worktrees/<branch-name> && git ...` — compound `cd` + `git` commands require special approval
- Cleanup: `git -C <repo-root> worktree remove .claude/worktrees/<branch-name>` then `git -C <repo-root> branch -d <branch-name>`

## Documentation Updates

When closing issues via PR, consider updating:

- **SPEC.md** — Resource format standards and structure requirements
- **README.md** — Usage instructions, directory overview, contributing guidelines
- **CLAUDE.md** — Workflow instructions, validation commands, known issues

## Validation

```bash
npx markdownlint-cli2 "**/*.md"    # Lint all Markdown files
```

## Resource Format

See [SPEC.md](SPEC.md) for the authoritative resource format specification, including:

- Directory structure (resources organized by harness under `claude/`, cross-harness resources in `plugins/`)
- Skill file structure and metadata (`claude/skills/`)
- Agent file structure and metadata (`claude/agents/`)
- Plugin structure and metadata (`plugins/`)
- Document organization (`docs/`)
- Naming conventions (`kebab-case.md`)
- Compatibility considerations for different harnesses (`claude-code`, `copilot`, `generic`)

## Reference

- **SPEC.md**: Resource format specification
- **README.md**: Project overview, usage instructions, contributing guidelines
