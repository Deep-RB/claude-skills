# Claude skills and plugins

Deep-RB's Claude Code skills and plugins, in one repository. It is a plugin
marketplace named `claude-skills`: Claude Code installs from it with one
command per plugin, and updates from it.

| Folder | What it holds |
|---|---|
| `skills/` | Six skills, one folder each. Together they are the `agency-skills` plugin |
| `plugins/gsc/` | The `gsc` plugin: Google Search Console |
| `.claude-plugin/marketplace.json` | The marketplace: lists `agency-skills`, `gsc` and `seo-toolkit` |

`seo-toolkit` is [Claude SEO](https://github.com/AgriciDaniel/claude-seo) by
AgriciDaniel. It isn't copied into this repository: the marketplace installs it
from its own repository, pinned to commit `b209a09` (version 2.7.1), which was
reviewed before it was added. It is listed as `seo-toolkit` because Claude Code
reserves plugin names that start with `claude-`.

All commands below work the same in PowerShell, Terminal or any other shell.
They need [Claude Code](https://code.claude.com/docs/en/setup) on your computer.

## Install everything

### On your computer, for every project

Run once per computer:

```
claude plugin marketplace add Deep-RB/claude-skills
claude plugin install agency-skills@claude-skills
claude plugin install seo-toolkit@claude-skills
claude plugin install gsc@claude-skills --config "client_secrets_file=FULL_PATH_TO_client_secrets.json"
```

Then restart Claude Code. Put the full path to your Google credentials file in
the last line, for example `C:\Users\you\Documents\client_secrets.json` or
`/Users/you/Documents/client_secrets.json`, or leave that line out if you don't
use Search Console. [gsc](#gsc) says how to get the file.

### Installed, but off until you ask for it

To have everything installed without any of it loading, run the commands
above, then switch all three off:

```
claude plugin disable agency-skills@claude-skills
claude plugin disable seo-toolkit@claude-skills
claude plugin disable gsc@claude-skills
```

A plugin that is off stays installed, but its skills, agents, hooks and
servers don't load and it adds nothing to your sessions. Turn one on where you
need it: see [Turn plugins on and off](#turn-plugins-on-and-off).

### In one project, shared with everyone who opens it

Run from the project's folder:

```
claude plugin marketplace add Deep-RB/claude-skills --scope project
claude plugin install agency-skills@claude-skills --scope project
claude plugin install seo-toolkit@claude-skills --scope project
```

This writes the marketplace and the two plugins into the project's
`.claude/settings.json`. Commit that file: anyone who opens the project in
Claude Code is then offered the same plugins. `gsc` stays a per-computer
install, because each person signs in to Google with their own file.

### Get updates

```
claude plugin marketplace update claude-skills
claude plugin update agency-skills@claude-skills
claude plugin update seo-toolkit@claude-skills
claude plugin update gsc@claude-skills
```

`seo-toolkit` only changes when the pinned commit in
`.claude-plugin/marketplace.json` is moved, after reviewing what changed
upstream.

### Turn plugins on and off

| To | Run |
|---|---|
| Turn a plugin on in the current project only | `claude plugin enable <plugin>@claude-skills --scope local` |
| Turn it off again in that project | `claude plugin disable <plugin>@claude-skills --scope local` |
| Turn a plugin on in every project | `claude plugin enable <plugin>@claude-skills` |
| Turn it off everywhere | `claude plugin disable <plugin>@claude-skills` |
| See which are on | `claude plugin list` |

`<plugin>` is `agency-skills`, `seo-toolkit` or `gsc`. Run the project-only
commands from the project's folder. They write `.claude/settings.local.json`,
which is personal: keep it out of git. A change applies to sessions you start
afterwards, so start a new session after switching. You can also ask Claude to
run one of these commands for you; it applies from your next session.

### See, change or remove

```
claude plugin list
claude plugin details <plugin>@claude-skills
claude plugin uninstall <plugin>@claude-skills
```

## agency-skills

Six general skills. Claude uses one by itself when a request matches it; to
call one by name, type its command in Claude Code.

| Command | Use it for |
|---|---|
| `/agency-skills:frontend-design` | Choosing a look for a page: palette, type and layout that don't read as a template |
| `/agency-skills:ui-ux-pro-max` | Searchable design data: styles, palettes, font pairings, UX rules, guidance per stack |
| `/agency-skills:senior-frontend` | Building or changing UI: reuse the project's components, cover every state, check it in a browser |
| `/agency-skills:senior-backend` | General backend guidance. Its three scripts are placeholders that report no findings |
| `/agency-skills:code-reviewer` | Reviewing a diff, branch or pull request for real bugs, ranked by severity |
| `/agency-skills:vulnerability-scanner` | Security audits, including apps built on LLMs, agents and MCP servers |

Examples:

```
/agency-skills:code-reviewer review my uncommitted changes
/agency-skills:frontend-design redesign the pricing page
/agency-skills:vulnerability-scanner audit this project before launch
```

- `ui-ux-pro-max` needs Python 3. Its recommendations come from generic data,
  so on a project with its own design system, keep the project's colours and
  fonts and use the skill for its UX rules.
- `senior-frontend`'s browser checker needs Node.js 18 or newer and
  Playwright, and saves screenshots to `.ui-check/`: add that to the
  project's `.gitignore`.

## seo-toolkit

Claude SEO: 29 skills and 20 agents for audits, technical SEO, content,
schema, local SEO, backlinks and AI search.

**Needs:** Python 3.11 to 3.14, and Node.js on your `PATH` (its hooks run
through `node`). The first time, run:

```
/seo-toolkit:seo setup
```

It builds its own Python environment and Chromium in the plugin's data folder
(`AppData\Local` on Windows) and changes nothing else on the computer.
`/seo-toolkit:seo doctor` checks that set-up without changing anything.

**Cost:** it adds about 5,200 tokens to every session, and a full audit runs
up to 20 agents at once. Install it in the projects that need it (the project
install above) rather than everywhere, if that matters to you.

Commands. Every one starts with `/seo-toolkit:seo`, for example
`/seo-toolkit:seo audit https://example.com`. You can also ask in plain words,
such as "run an SEO audit of https://example.com".

| Command | What it does |
|---|---|
| `setup` | Create or refresh its Python runtime and Chromium |
| `doctor` | Check the runtime without changing anything |
| `audit <url>` | Full website audit with parallel agents |
| `page <url>` | Deep single-page analysis |
| `plan <type>` | SEO strategy for saas, local, ecommerce, publisher or agency |
| `technical <url>` | Technical SEO audit across 9 categories |
| `sitemap <url>` or `sitemap generate` | Analyse or generate XML sitemaps |
| `images <url>` | Image optimisation |
| `hreflang <url>` | Hreflang and international SEO |
| `programmatic <url>` | Programmatic SEO analysis and planning |
| `google [command]` | Google APIs: Search Console, PageSpeed, CrUX, Indexing, GA4, PDF reports |
| `drift baseline <url>`, `drift compare <url>`, `drift history <url>` | Track SEO changes over time |
| `content <url>` | E-E-A-T and content quality |
| `content-brief <topic>` | Content brief: target keywords, outline, internal links |
| `cluster <keyword>` | Group keywords by what ranks for them |
| `sxo <url>` | Search experience: page type, user stories, personas |
| `flow [stage]` | FLOW framework prompts |
| `competitor-pages <url>` | Competitor comparison pages |
| `schema <url>` | Detect, validate and generate Schema.org markup |
| `geo <url>` | AI Overviews and generative engine optimisation |
| `agentic <url>` | How well AI agents can use the site: llms.txt, Markdown, WebMCP |
| `local <url>` | Local SEO: Google Business Profile, citations, reviews, map pack |
| `maps [command]` | Maps: geo-grid, Business Profile audit, reviews, competitors |
| `backlinks <url>` | Backlink profile from Moz, Bing and Common Crawl |
| `ecommerce <url>` | E-commerce SEO and marketplaces |

Optional extensions need their own API keys: `image-gen`, `seranking`,
`profound`, `bing` and `unlighthouse` (which runs locally). See the
[Claude SEO README](https://github.com/AgriciDaniel/claude-seo) for each one.
Its [privacy page](https://github.com/AgriciDaniel/claude-seo/blob/main/PRIVACY.md)
lists every service it can contact; without keys it fetches the sites you
audit, Common Crawl's public files, and Claude Code's own web search.

Its hooks are guards, not tracking: they block reads of its credential stores,
hold paid DataForSEO calls to a daily budget, allow only read-only PostHog
queries, and check schema markup after edits.

## gsc

Google Search Console in Claude Code, read-only: search analytics, URL
inspection, indexing and sitemaps. It runs
[mcp-search-console](https://github.com/AminForou/mcp-gsc) 0.4.2 by Amin
Foroutan, whose PyPI release was checked against its source code. Tools that
add or delete sites and sitemaps stay off.

**Needs, once per computer:**

- **uv**, which downloads and runs the server. macOS or Linux:
  `curl -LsSf https://astral.sh/uv/install.sh | sh`. Windows (PowerShell):
  `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`.
- **A Google OAuth client secrets file.** In Google Cloud Console, enable the
  Search Console API, then under Credentials create an OAuth client ID of type
  *Desktop app* and download its JSON. On the OAuth consent screen, add your
  Google account under Test users. Keep the file out of every git repository.

**Install** (the last line of [Install everything](#install-everything)):

```
claude plugin install gsc@claude-skills --config "client_secrets_file=FULL_PATH_TO_client_secrets.json"
```

Restart Claude Code. The first time it uses a Search Console tool, a browser
window opens for you to sign in to Google; the login is then saved on that
computer. `claude mcp list` shows `plugin:gsc:search-console` as connected.

| Command | What it does |
|---|---|
| `/gsc:seo-weekly-report` | The last 28 days against the 28 before: totals, top 10 queries, queries whose clicks fell more than 20% |
| `/gsc:indexing-audit` | Index status of your 20 most-visible pages, with a prioritised fix list |
| `/gsc:cannibalization-check` | Queries where several of your pages compete, and which page to keep |
| `/gsc:content-opportunities` | Queries on page 2 with many impressions and few clicks: the quickest wins |

Or ask in plain words: "List my GSC properties", "Show the top queries for
example.com over the last 28 days", "Is https://example.com/page indexed?".

- To change the credentials path later:
  `claude plugin configure gsc@claude-skills`.
- If you added the server by hand before, remove that copy so its tools aren't
  listed twice: `claude mcp remove gsc --scope user`.
- The Claude desktop app's chats don't use Claude Code plugins. For those, add
  the server to the app's config under Settings, Developer, Edit Config.

## Claude Code on the web

Cloud sessions run on Anthropic's machines, not your computer, so plugins
installed on your computer don't reach them. `gsc` can't work there at all,
because it signs in to Google through a browser on the machine it runs on.

The six skills in `skills/` work in cloud sessions as plain skills. Either
have the cloud environment's setup script copy them in at the start of every
session:

```bash
rm -rf /tmp/claude-skills
if GIT_TERMINAL_PROMPT=0 timeout 120 git clone -q --depth 1 https://github.com/Deep-RB/claude-skills.git /tmp/claude-skills; then
  mkdir -p "${HOME:-/root}/.claude/skills"
  for d in /tmp/claude-skills/skills/*/ /tmp/claude-skills/*/; do
    if [ -f "$d/SKILL.md" ]; then cp -r "$d" "${HOME:-/root}/.claude/skills/" || echo "claude-skills: copy of $d failed" >&2; fi
  done
else
  echo "claude-skills: download failed, skipping" >&2
fi
```

or copy them into a project's `.claude/skills` folder and commit them. From
the project's folder, on macOS or Linux:

```bash
git clone --depth 1 https://github.com/Deep-RB/claude-skills.git /tmp/claude-skills
mkdir -p .claude/skills
cp -r /tmp/claude-skills/skills/*/ .claude/skills/
```

On Windows (PowerShell):

```powershell
git clone --depth 1 https://github.com/Deep-RB/claude-skills.git "$env:TEMP\claude-skills"
New-Item -ItemType Directory -Force .claude\skills | Out-Null
Get-ChildItem "$env:TEMP\claude-skills\skills" -Directory | Copy-Item -Destination .claude\skills -Recurse -Force
```

Skills copied this way are called by their plain names, such as
`/code-reviewer`, and are updated by copying again.

## Where they came from

- The six skills in `skills/` are copied from
  [davila7/claude-code-templates](https://github.com/davila7/claude-code-templates)
  at commit `592c28d`, folder `cli-tool/components/skills/`, unchanged apart
  from line endings. `frontend-design` is under the Apache License 2.0, in its
  own `LICENSE.txt`; the other five are under that repository's MIT License, in
  `skills/LICENSE-claude-code-templates`.
  `skills/senior-frontend/references/NOTICE.md` lists the sources it adapts.
- `gsc` runs [mcp-search-console](https://github.com/AminForou/mcp-gsc) by
  Amin Foroutan, and its four skills are copied unchanged from that repository
  at commit `fb2330c`. Both are under the MIT License, in `plugins/gsc/LICENSE`.
- `seo-toolkit` is installed from
  [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) at
  commit `b209a0976b2bf5b1363c537c2505a53c2680316f`, under the MIT License.
