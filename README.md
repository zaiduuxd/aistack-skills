# AiStack Skills

**1,000+ open-source agent skills in one repository.** Install any of them into Claude Code (or any agent that reads `SKILL.md` folders) with one command. Each skill is copied from its original repository with its licence and credit kept, and a weekly job re-syncs them.

**[Browse the skills](https://aistack-eight.vercel.app/skills)** · **[Good first issues](https://github.com/Sandipxg/aistack-skills/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)** · **[Contributing guide](CONTRIBUTING.md)**

[![CI](https://github.com/Sandipxg/aistack-skills/actions/workflows/ci.yml/badge.svg)](https://github.com/Sandipxg/aistack-skills/actions/workflows/ci.yml)
[![Skills](https://img.shields.io/badge/skills-1%2C000%2B-6366f1?style=flat-square)](manifest.json)
[![License](https://img.shields.io/badge/License-MIT%20%2B%20originals-green?style=flat-square)](#licence)
[![Good first issues](https://img.shields.io/github/issues/Sandipxg/aistack-skills/good%20first%20issue?label=good%20first%20issues&color=7057ff&style=flat-square)](https://github.com/Sandipxg/aistack-skills/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)

> **New to open source?** Every issue is labelled by difficulty (`difficulty: easy`, `medium`, `hard`) and area, with the files to look at and a checklist. Pick a [good first issue](https://github.com/Sandipxg/aistack-skills/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22), comment `/assign`, and follow [CONTRIBUTING.md](CONTRIBUTING.md). You don't need to download the whole repository.

---

## Install a skill

```sh
curl -fsSL https://raw.githubusercontent.com/Sandipxg/aistack-skills/main/install.sh | sh -s <skill>
```

`<skill>` is the skill's id: its folder name in [`skills/`](skills), or the last part of its page URL on AiStack. For example:

```sh
curl -fsSL https://raw.githubusercontent.com/Sandipxg/aistack-skills/main/install.sh | sh -s conventional-commits
```

- Only that skill's folder is downloaded, into `.claude/skills/` in the current project.
- To install somewhere else, add the folder: `sh -s conventional-commits ~/.claude/skills`.
- Skill packs install every skill they contain.
- Installing a skill again replaces the existing copy, including any edits you made to it.
- Requires `git` and a POSIX shell (macOS, Linux, WSL or Git Bash).

**Skills are instructions and scripts your agent may run.** They come from many authors and are not individually audited here, so read a skill before you use it. See [SECURITY.md](SECURITY.md).

## What's inside

Skills cover data, development, business, workflow, DevOps, testing, security, writing, motion and video, frontend design, documents, 3D and CAD, sound and more.

| Path | What it is |
|---|---|
| `skills/<skill>/` | The skill as its authors published it, plus its licence and `AISTACK_SOURCE.md` (original repo, path and commit) |
| `upstream/<owner>__<repo>/` | Full copies of some video, 3D and sound repositories, with their examples and docs |
| [`manifest.json`](manifest.json) | Every skill with its category, source and commit |
| [`CREDITS.md`](CREDITS.md) | Original authors and licences |
| [`install.sh`](install.sh) | The installer |
| [`scripts/`](scripts) | `sync.py` (weekly sync) and `validate.py` (the checks CI runs) |

```mermaid
flowchart LR
  O[(Original repositories)] -->|weekly sync.py| S[skills/ + manifest.json]
  S -->|install.sh| P[Your project's .claude/skills]
  S --> W[AiStack website]
```

More detail: [docs/Architecture.md](docs/Architecture.md).

## Contributing

Contributions of every size are welcome: new skills, installer features, sync fixes, tests and docs. Read [CONTRIBUTING.md](CONTRIBUTING.md), then pick a starting point:

| Start with | Link |
|---|---|
| Beginner-friendly | [good first issue](https://github.com/Sandipxg/aistack-skills/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) |
| Moderate | [difficulty: medium](https://github.com/Sandipxg/aistack-skills/issues?q=is%3Aissue+is%3Aopen+label%3A%22difficulty%3A+medium%22) |
| Bigger challenges | [help wanted](https://github.com/Sandipxg/aistack-skills/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) |
| Add or suggest a skill | [Adding a skill](docs/Adding-a-skill.md) · [suggest one](https://github.com/Sandipxg/aistack-skills/issues/new?template=skill_request.yml) |

Please follow the [Code of Conduct](CODE_OF_CONDUCT.md).

### Contributors

<a href="https://github.com/Sandipxg/aistack-skills/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Sandipxg/aistack-skills" alt="Contributors" />
</a>

## Licence

- **This repository's own files** (the installer, scripts, docs and the skills credited to AiStack) are [MIT](LICENSE).
- **Every other skill, and everything in `upstream/`, keeps its original licence.** Check the `LICENSE` file in the skill's folder before you reuse it. [CREDITS.md](CREDITS.md) lists the authors.

Some skills are linked instead of copied, because their licence doesn't allow it or they are apps rather than skills. If you are an author and want your skill changed or removed, [open an issue](https://github.com/Sandipxg/aistack-skills/issues/new/choose).

For where skills are installed for each agent, and how to check or remove one, see [Where skills go for each agent](docs/where-skills-go.md).

