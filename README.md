# Claude skills

Six skills for Claude Code, kept in one repository so any project can use
them. Each folder is one skill; Claude Code finds it by its `SKILL.md`.

| Skill | Use it for |
|---|---|
| `frontend-design` | Choosing a look for a page: palette, type and layout that don't read as a template |
| `ui-ux-pro-max` | Searchable design data: styles, palettes, font pairings, UX rules, per-stack guidance |
| `senior-frontend` | Building or changing UI: reuse the project's components, cover every state, check it in a browser |
| `code-reviewer` | Reviewing a diff, branch or pull request for real bugs, ranked by severity |
| `vulnerability-scanner` | Security audits, including apps built on LLMs, agents and MCP servers |
| `senior-backend` | General backend guidance. Its three scripts are placeholders that report no findings |

If this repository is private, git asks you to sign in to GitHub the first
time you clone it on a computer.

## Use them in every project on your computer

Claude Code loads personal skills from `~/.claude/skills` in every project.
If you don't have that folder yet, clone this repository as that folder.

macOS or Linux:

```bash
git clone https://github.com/Deep-RB/claude-skills.git ~/.claude/skills
```

Windows (PowerShell):

```powershell
git clone https://github.com/Deep-RB/claude-skills.git "$HOME\.claude\skills"
```

To get updates later, pull in that folder:

```bash
git -C ~/.claude/skills pull
```

```powershell
git -C "$HOME\.claude\skills" pull
```

If you already have a `~/.claude/skills` folder, clone this repository
somewhere else and copy the skill folders in. Repeat the copy after each pull.

```bash
git clone https://github.com/Deep-RB/claude-skills.git ~/claude-skills
cp -r ~/claude-skills/*/ ~/.claude/skills/
```

```powershell
git clone https://github.com/Deep-RB/claude-skills.git "$HOME\claude-skills"
Get-ChildItem "$HOME\claude-skills" -Directory | Copy-Item -Destination "$HOME\.claude\skills" -Recurse -Force
```

## Add them to one project

Claude Code on the web runs in a fresh container that only has the project's
own repository, so personal skills don't reach it. For those sessions, copy the
skills into the project's `.claude/skills` folder and commit them. Run this from
the project's root folder.

```bash
git clone --depth 1 https://github.com/Deep-RB/claude-skills.git /tmp/claude-skills
mkdir -p .claude/skills
cp -r /tmp/claude-skills/*/ .claude/skills/
git add .claude/skills
```

```powershell
git clone --depth 1 https://github.com/Deep-RB/claude-skills.git "$env:TEMP\claude-skills"
New-Item -ItemType Directory -Force .claude\skills | Out-Null
Get-ChildItem "$env:TEMP\claude-skills" -Directory | Copy-Item -Destination .claude\skills -Recurse -Force
git add .claude/skills
```

Then commit. To take only some skills, copy just those folders.

## Notes

- `ui-ux-pro-max` needs Python 3. Its `SKILL.md` gives script paths as
  `.claude/skills/ui-ux-pro-max/scripts/...`; installed in `~/.claude/skills`,
  the scripts are under that folder instead. Its recommendations come from
  generic data, so on a project with its own design system, keep the project's
  colours and fonts and use the skill for the UX rules.
- `senior-frontend`'s browser checker needs Node 18 or newer and Playwright. It
  saves screenshots to `.ui-check/` in the folder you run it from; add
  `.ui-check/` to that project's `.gitignore`.

## Where they came from

All six are copied from
[davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)
at commit `592c28d`, folder `cli-tool/components/skills/`, unchanged apart from
line endings. `frontend-design` is under the Apache License 2.0, in its own
`LICENSE.txt`. The other five are covered by that repository's MIT License, in
`LICENSE-claude-code-templates`; `senior-frontend/references/NOTICE.md` lists
the sources it adapts.
