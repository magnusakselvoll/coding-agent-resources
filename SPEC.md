# Resource Format Specification

This document defines the format standards for resources in this repository. It is the authoritative source for structure, naming, and compatibility requirements.

## Overview

This repository contains shared resources for coding agents — skills, agent configurations, plugins, and reference documents. Resources are organized by harness. The primary harness is Claude Code, but the structure is designed to accommodate additional harnesses in the future.

## Directory Structure

```text
claude/
  skills/    # Claude Code skill definitions
  agents/    # Claude Code agent configurations
plugins/     # Plugins usable across harnesses
docs/        # Reference documents and guides
```

Harness-specific resources live under a folder named after the harness (e.g., `claude/`). Cross-harness resources belong in `plugins/` or `docs/`.

## Skills (`claude/skills/`)

### Skill File Format

- Each skill is a single Markdown file (`.md`)
- Filename: `kebab-case.md` (e.g., `code-review.md`, `commit-message.md`)
- Skills that require supporting files use a directory with the same kebab-case name containing an `index.md` entry point

### Skill Metadata

Use a YAML front matter block at the top of each skill file:

```yaml
---
name: skill-name
description: Brief one-line description
harness: [claude-code, copilot, generic]
version: 1
---
```

- `harness`: List of compatible harnesses. Use `generic` for harness-agnostic skills.
- `version`: Integer version; increment on breaking changes to the skill's interface.

### Skill Structure

Each skill file should contain:

1. **Title** (H1): Human-readable skill name
2. **Description**: One-paragraph summary of what the skill does
3. **Instructions**: The actual skill content — prompts, rules, or procedures the agent should follow
4. **Compatibility** (optional): Notes on which harnesses support this skill and any adaptations needed

## Agents (`claude/agents/`)

### Agent File Format

- Each agent configuration is a single Markdown file (`.md`)
- Filename: `kebab-case.md` (e.g., `code-reviewer.md`, `pr-planner.md`)

### Agent Metadata

```yaml
---
name: agent-name
description: Brief one-line description
skills: [skill-a, skill-b]
version: 1
---
```

### Agent Structure

1. **Title** (H1): Agent name
2. **Role**: Description of the agent's purpose and persona
3. **Instructions**: System-level instructions for the agent
4. **Skills**: List of skills from `claude/skills/` that the agent should use (by filename, without extension)
5. **Constraints**: Boundaries and limitations

## Plugins (`plugins/`)

### Plugin File Format

- Each plugin is a single Markdown file (`.md`)
- Filename: `kebab-case.md`
- Plugins that require supporting files use a directory with the same kebab-case name containing an `index.md` entry point

### Plugin Metadata

```yaml
---
name: plugin-name
description: Brief one-line description
harness: [claude-code, copilot, generic]
version: 1
---
```

### Plugin Purpose

Plugins are reusable components designed to work across multiple harnesses. Unlike harness-specific skills, plugins should be written in portable Markdown without relying on harness-specific features.

## Documents (`docs/`)

### Document File Format

- Markdown files (`.md`)
- Filename: `kebab-case.md`
- Subdirectories allowed for grouping related documents (e.g., `docs/patterns/`, `docs/guides/`)

### Document Purpose

Reference material that skills, agents, and plugins can point to. Not executable instructions — knowledge and context only.

## Naming Conventions

| Item           | Convention      | Example                    |
|----------------|-----------------|----------------------------|
| Skill files    | `kebab-case.md` | `claude/skills/code-review.md` |
| Agent files    | `kebab-case.md` | `claude/agents/pr-planner.md`  |
| Plugin files   | `kebab-case.md` | `plugins/git-helper.md`    |
| Document files | `kebab-case.md` | `docs/git-workflow.md`     |
| Directories    | `kebab-case`    | `docs/patterns/`           |

## Compatibility Considerations

### Claude Code

- Skills can be referenced via `customInstructions` in Claude Code settings or loaded as project-level instructions via `CLAUDE.md`
- Claude Code skills may use Claude-specific features (tool use, subagents); mark these with `harness: [claude-code]`

### GitHub Copilot

- Instructions can be placed in `.github/copilot-instructions.md` or referenced from Copilot Chat
- Keep skill content self-contained; avoid reliance on Claude-specific tool-use syntax

### Generic / Other Harnesses

- Pure Markdown is the most portable format
- Avoid harness-specific syntax in the main instruction body; use the Compatibility section for harness-specific notes
- Mark generic skills with `harness: [generic]`
