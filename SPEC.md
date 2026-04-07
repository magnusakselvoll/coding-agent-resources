# Resource Format Specification

This document defines the format standards for resources in this repository. It is the authoritative source for structure, naming, and compatibility requirements.

## Overview

This repository contains shared resources for coding agents — skills, agent configurations, plugins, and reference documents. Resources are organized by harness. The primary harness is Claude Code, but the structure is designed to accommodate additional harnesses in the future.

## Directory Structure

```text
claude/
  skills/    # Claude Code skill definitions
  agents/    # Claude Code agent configurations
  plugins/   # Claude Code plugins
docs/        # Reference documents and guides
```

Harness-specific resources live under a folder named after the harness (e.g., `claude/`). Cross-harness reference material belongs in `docs/`.

## Skills (`claude/skills/`)

Claude Code skills are reusable instruction sets that can be invoked by name. See the [Claude Code skills documentation](https://code.claude.com/docs/en/skills) for how to create and structure skill files.

Use `kebab-case.md` filenames (e.g., `code-review.md`).

## Agents (`claude/agents/`)

Claude Code agents are specialized sub-agents with defined roles and instructions. See the [Claude Code documentation](https://code.claude.com/docs/en/) for how to create agent configurations.

Use `kebab-case.md` filenames (e.g., `pr-planner.md`).

## Plugins (`claude/plugins/`)

Claude Code plugins extend Claude Code's capabilities. See the [Claude Code documentation](https://code.claude.com/docs/en/) for how to create plugins.

Use `kebab-case.md` filenames (e.g., `git-helper.md`).

## Documents (`docs/`)

Reference material useful for coding agents — Markdown files, PDFs downloaded from external sources, guides, or any other format. No file format restrictions. Subdirectories allowed for grouping related content (e.g., `docs/patterns/`, `docs/guides/`).

## Naming Conventions

| Item         | Convention      | Example                          |
|--------------|-----------------|----------------------------------|
| Skill files  | `kebab-case.md` | `claude/skills/code-review.md`   |
| Agent files  | `kebab-case.md` | `claude/agents/pr-planner.md`    |
| Plugin files | `kebab-case.md` | `claude/plugins/git-helper.md`   |
| Directories  | `kebab-case`    | `docs/patterns/`                 |
