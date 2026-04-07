# Coding Agent Resources

Shared resources (skills, agents, plugins, and documents) for AI coding assistants. Designed primarily for [Claude Code](https://claude.ai/code) with compatibility for GitHub Copilot and other harnesses.

## Directory Structure

Resources are organized by harness:

| Directory        | Contents                                                  |
|------------------|-----------------------------------------------------------|
| `claude/skills/`   | Claude Code skill definitions — prompts, procedures, rules |
| `claude/agents/`   | Claude Code agent configurations — roles, personas        |
| `claude/plugins/`  | Claude Code plugins                                       |
| `docs/`            | Reference documents and guides                            |

## Usage

### Using a skill from another repo

**Claude Code**: Add the skill content to your project's `CLAUDE.md`, or reference it via `customInstructions` in `.claude/settings.json`.

**GitHub Copilot**: Include relevant instructions in `.github/copilot-instructions.md`.

**Other harnesses**: Copy the skill content into your project's agent configuration.

### Referencing resources by URL

Raw GitHub URLs can be used to fetch resources directly:

```text
https://raw.githubusercontent.com/magnusakselvoll/coding-agent-resources/main/claude/skills/<skill-name>.md
```

## Resource Format

All resources follow the format defined in [SPEC.md](SPEC.md):

- Markdown files with YAML front matter metadata
- `kebab-case.md` filenames
- Compatibility metadata indicating supported harnesses (`claude-code`, `copilot`, `generic`)

## Contributing

1. Create an issue describing the resource you want to add or change
2. Create a feature branch: `<issue-number>-<short-description>`
3. Follow the format standards in [SPEC.md](SPEC.md)
4. Submit a PR referencing the issue with `Closes #<number>`

See [CLAUDE.md](CLAUDE.md) for detailed workflow instructions used by AI agents working on this repo.

## License

[MIT](LICENSE)
