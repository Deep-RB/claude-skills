# Claude skills

Six skills for Claude Code, kept in one repository so any project can use
them. Each top-level folder is one skill; Claude Code finds it by its
`SKILL.md`. The repository is also a plugin marketplace: see
[Plugins](#plugins).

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
for d in ~/claude-skills/*/; do [ -f "$d/SKILL.md" ] && cp -r "$d" ~/.claude/skills/; done
```

```powershell
git clone https://github.com/Deep-RB/claude-skills.git "$HOME\claude-skills"
Get-ChildItem "$HOME\claude-skills" -Directory | Where-Object { Test-Path (Join-Path $_.FullName 'SKILL.md') } | Copy-Item -Destination "$HOME\.claude\skills" -Recurse -Force
```

## Add them to one project

Claude Code on the web runs in a fresh container that only has the project's
own repository, so personal skills don't reach it. For those sessions, copy the
skills into the project's `.claude/skills` folder and commit them. Run this from
the project's root folder.

```bash
git clone --depth 1 https://github.com/Deep-RB/claude-skills.git /tmp/claude-skills
mkdir -p .claude/skills
for d in /tmp/claude-skills/*/; do [ -f "$d/SKILL.md" ] && cp -r "$d" .claude/skills/; done
git add .claude/skills
```

```powershell
git clone --depth 1 https://github.com/Deep-RB/claude-skills.git "$env:TEMP\claude-skills"
New-Item -ItemType Directory -Force .claude\skills | Out-Null
Get-ChildItem "$env:TEMP\claude-skills" -Directory | Where-Object { Test-Path (Join-Path $_.FullName 'SKILL.md') } | Copy-Item -Destination .claude\skills -Recurse -Force
git add .claude/skills
```

Then commit. To take only some skills, copy just those folders.

## Plugins

This repository is a Claude Code plugin marketplace named `claude-skills`.
A plugin installs with one command, works in every project on that computer,
and updates from here.

| Plugin | What it adds |
|---|---|
| `gsc` | Google Search Console: search analytics, URL inspection, indexing and sitemaps. Read-only. Four skills: `/gsc:seo-weekly-report`, `/gsc:indexing-audit`, `/gsc:cannibalization-check`, `/gsc:content-opportunities` |

Plugins run on your own computer. Claude Code on the web can't use `gsc`,
because the server signs in to Google through a browser on the machine it
runs on.

### Install gsc

Once per computer, you need:

- **uv**, which downloads and runs the server. macOS or Linux:
  `curl -LsSf https://astral.sh/uv/install.sh | sh`; Windows (PowerShell):
  `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`.
- **A Google OAuth client secrets file.** In Google Cloud Console, enable the
  Search Console API, then under Credentials create an OAuth client ID of type
  *Desktop app* and download its JSON. On the OAuth consent screen, add your
  Google account under Test users. Keep the file out of every git repository.

Then run these two commands, with the full path to your file:

```bash
claude plugin marketplace add Deep-RB/claude-skills
claude plugin install gsc@claude-skills --config "client_secrets_file=/full/path/to/client_secrets.json"
```

On Windows the path looks like
`C:\Users\you\Documents\client_secrets.json`, with single backslashes.

Restart Claude Code. The first time it uses a Search Console tool, a browser
window opens for you to sign in to Google; the login is then saved on that
computer. To check the server, run `claude mcp list`: it shows
`plugin:gsc:search-console` as connected.

If you added the server by hand before, remove that copy so its tools aren't
listed twice:

```bash
claude mcp remove gsc --scope user
```

To change the file path later: `claude plugin configure gsc@claude-skills`,
or `/plugin configure gsc@claude-skills` inside Claude Code.

### Update plugins

```bash
claude plugin marketplace update claude-skills
claude plugin update gsc@claude-skills
```

The server is pinned to `mcp-search-console` 0.4.2, whose PyPI release was
checked against its source code. Tools that add or delete sites and sitemaps
stay off. To move to a newer release, change the version in
`plugins/gsc/.mcp.json` after reading what changed.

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

The `gsc` plugin runs [mcp-search-console](https://github.com/AminForou/mcp-gsc)
by Amin Foroutan, and its four skills are copied unchanged from that
repository at commit `fb2330c`. Both are under the MIT License, in
`plugins/gsc/LICENSE`.
