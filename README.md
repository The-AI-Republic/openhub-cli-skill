# OpenHub CLI Skill

An installable AI-agent skill for discovering and using OpenHub CLI apps safely.
The portable skill package works with Codex and other agents that support
`SKILL.md` packages.

## Install in Codex

Ask Codex to use its built-in skill installer:

```text
Install the openhub-cli skill from github.com/The-AI-Republic/openhub-cli-skill at skills/openhub-cli
```

Restart Codex after installation. The skill is then available as
`$openhub-cli` and can trigger automatically for OpenHub CLI tasks.

## Install manually

Clone the repository and copy the skill into the agent's personal skill
directory:

```sh
git clone https://github.com/The-AI-Republic/openhub-cli-skill.git
mkdir -p ~/.codex/skills
cp -R openhub-cli-skill/skills/openhub-cli ~/.codex/skills/openhub-cli
```

For Claude Code, copy the same folder to
`~/.claude/skills/openhub-cli` instead. Restart the agent after installation.

## Prerequisite

The `openhub` CLI must be installed and authenticated before the skill can
operate OpenHub apps. The skill includes the current official installation and
login instructions. CLI downloads currently require authorized access to the
OpenHub distribution repository.

## Verify

```sh
openhub --version
openhub --help
```
