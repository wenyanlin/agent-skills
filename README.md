# Agent Skills

A personal collection of reusable skills for Codex and other agents that support the `SKILL.md` format.

## Skills

| Skill | Description |
| --- | --- |
| [`commit-staged`](skills/commit-staged/) | Commits only changes selected and staged by the user, using an English Conventional Commit message with monorepo-aware scope. It never stages files, inspects unstaged content, pushes, or bypasses Git hooks. |

## Repository structure

```text
skills/
└── <skill-name>/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

Each directory under `skills/` is a self-contained skill. `SKILL.md` defines its trigger and workflow, while `agents/openai.yaml` provides UI metadata.

## Installation

Clone the repository:

```bash
git clone git@github.com:wenyanlin/agent-skills.git
cd agent-skills
```

Copy the skill you want into your personal Codex skills directory.

### Windows PowerShell

```powershell
Copy-Item -Recurse -Force .\skills\commit-staged "$env:USERPROFILE\.codex\skills\commit-staged"
```

### macOS or Linux

```bash
cp -R ./skills/commit-staged "${CODEX_HOME:-$HOME/.codex}/skills/commit-staged"
```

Restart Codex if the installed skill does not appear immediately.

## Usage

Invoke a skill explicitly by name:

```text
$commit-staged commit my staged changes
```

The skill can also trigger from a matching natural-language request, such as:

```text
Commit the changes I staged in SourceTree.
```

For `commit-staged`, the Git index is authoritative. Select and stage files yourself before invoking it.

## Adding a skill

1. Create `skills/<skill-name>/SKILL.md` with `name` and `description` frontmatter.
2. Keep the workflow concise and include only instructions needed at execution time.
3. Add `agents/openai.yaml` for display metadata.
4. Validate the skill before committing it.
5. Add the skill to the table above.

## License

No license has been specified. All rights are reserved unless a license file is added.
