# Where skills go for each agent

The README says the installer writes to `~/.claude/skills/`, `~/.agents/skills/` and `~/.cursor/skills/`. This page explains what those folders are, what the project level equivalents are, and how to check that a skill loaded. Each agent section links to that agent's own documentation, which is the source to trust if a path here ever disagrees with it.

A skill is a folder containing a `SKILL.md` file. Copying the whole folder, not just the `SKILL.md`, matters because a skill can also carry scripts and reference files next to it.

## At a glance

| Agent | Personal skills (every project) | Project skills (one repository) |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/<skill-name>/SKILL.md` | `.claude/skills/<skill-name>/SKILL.md` |
| Codex | `~/.agents/skills/<skill-name>/SKILL.md` | `.agents/skills/<skill-name>/SKILL.md` |
| Cursor | `~/.cursor/skills/<skill-name>/SKILL.md` | `.cursor/skills/<skill-name>/SKILL.md` |

Personal skills live in your home directory and are available in every project. Project skills live inside a repository, so they can be committed and shared with everyone who clones it. Choose personal for skills you want everywhere, and project for skills that only make sense in that codebase.

## Claude Code

- Personal: `~/.claude/skills/<skill-name>/SKILL.md`
- Project: `.claude/skills/<skill-name>/SKILL.md` in the repository root

Claude Code discovers skills in both places. When a personal skill and a project skill share a name, the project one takes precedence for work in that repository, so check for a name clash before assuming a personal skill is broken.

Official documentation: [Claude Code skills](https://code.claude.com/docs/en/skills)

## Codex

- Personal: `~/.agents/skills/<skill-name>/SKILL.md`
- Project: `.agents/skills/<skill-name>/SKILL.md` in the repository root

Codex reads the shared `.agents/skills` location, which is why the installer writes there rather than to a Codex only folder. Older setups may also have a `~/.codex/skills/` folder from previous tooling. If a skill seems to be loading an old copy, check whether it exists in both places and remove the stale one.

Official documentation: [Codex skills](https://developers.openai.com/codex/skills)

## Cursor

- Personal: `~/.cursor/skills/<skill-name>/SKILL.md`
- Project: `.cursor/skills/<skill-name>/SKILL.md` in the repository root

Cursor also reads the shared `.agents/skills` location, so a skill installed for Codex can be picked up by Cursor as well. That is convenient, but it means deleting a skill from only one folder may not remove it from Cursor. Check both folders when removing one.

Official documentation: [Cursor skills](https://cursor.com/docs/context/skills)

## Installing by hand

The installer does the copying for you. To place one skill yourself, copy its folder into the target folder for your agent. For example, for Claude Code personal use:

```bash
mkdir -p ~/.claude/skills
cp -R skills/<skill-name> ~/.claude/skills/
```

Swap `~/.claude/skills` for the path in the table above for Codex, Cursor, or a project level install. On Windows, `~` is your user profile folder, for example `C:\Users\<you>\.claude\skills\`.

## Checking that a skill loaded

1. Confirm the file exists at the expected path, for example `ls ~/.claude/skills/<skill-name>/SKILL.md`.
2. Start a new session with the agent. Skills are discovered when a session starts, so a session that was already open may not see a newly copied skill.
3. Ask the agent to list the skills it can see, or ask for something the skill covers and check that it follows the skill's instructions.
4. If it is still missing, check the folder name matches the skill name in the `SKILL.md` front matter, and that there is no extra nesting such as `~/.claude/skills/<skill-name>/<skill-name>/SKILL.md`.

## Removing a skill

Delete the skill folder from the location you installed it in, then start a new session:

```bash
rm -rf ~/.claude/skills/<skill-name>
```

If the skill still appears afterwards, it is probably also present in another location from the table above, most often the shared `~/.agents/skills/` folder. Remove it from there too.
