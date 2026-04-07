# Copilot Instructions

This repository contains shared resources (skills, agents, documents) for AI coding assistants.

## Conventions

- All resource files are Markdown (`.md`)
- Use `kebab-case` for filenames and directories
- Include YAML front matter metadata in skill and agent files
- Follow the format specification in [SPEC.md](../SPEC.md)

## Directory Structure

Resources are organized by harness:

- `claude/skills/` — Claude Code skill definitions
- `claude/agents/` — Claude Code agent configurations
- `plugins/` — Plugins usable across harnesses
- `docs/` — Reference documents and guides

## Workflow

- Use GitHub Flow: feature branches, PRs to main
- Branch naming: `<issue-number>-<short-description>`
- Conventional commits: `feat:`, `fix:`, `docs:`, `chore:`, `ci:`
- Reference issues in PRs with `Closes #<number>`

## When editing resources

- Follow the format defined in SPEC.md
- Keep skill instructions self-contained and portable across AI harnesses
- Use the `harness` front matter field to indicate compatibility (`claude-code`, `copilot`, `generic`)
