# Install path for a one-skill repo (SKILL.md at the root plus assets/)

All facts and tests dated 2026-12-26. Test repo: https://github.com/sachdevaethan5-prog/research-rounds-skill (commit ebdc520).

## Headline

- Put `npx skills add sachdevaethan5-prog/research-rounds-skill` first. It works with the root layout today, reaches Claude Code, Codex and many more, and pins with `#<full commit SHA>`.
- Manual fallback: `git clone` into the skills folder, naming the folder `research-rounds`.
- `gh skill install` FAILS on a root SKILL.md ("no skills found"). Do not put it on the page unless the files move to `skills/research-rounds/`.
- A root install copies the whole repo (README.md, AGENTS.md included). Moving to `skills/research-rounds/` installs only SKILL.md and assets/.
- The repo has no license, tag or release. skills.sh does not list it yet (404) and `gh skill search` does not return it.

## Commands to paste

First:

```
npx skills add sachdevaethan5-prog/research-rounds-skill
```

Needs Node 22.20 or later. Sends anonymous telemetry unless `DISABLE_TELEMETRY=1` or `DO_NOT_TRACK=1`.

Manual (Claude Code, then Codex):

```
git clone https://github.com/sachdevaethan5-prog/research-rounds-skill ~/.claude/skills/research-rounds
git clone https://github.com/sachdevaethan5-prog/research-rounds-skill ~/.agents/skills/research-rounds
```

The `~/` form is for one user across projects. Tests used the project folders `.claude/skills/` and `.agents/skills/`; the user folders come from the docs ([Claude Code](https://code.claude.com/docs/en/skills), [Codex](https://learn.chatgpt.com/docs/build-skills)). In Windows PowerShell, `~` passed to git may not expand: not tested.

Why this order: one command covers both agents and others, and it is the only route found that counts toward the skills.sh listing. The clone needs no Node, sends nothing to a third-party directory, updates with `git pull` and is easy to read first.

## Rounds

1. Read the tool help and cloned the source of the skills CLI (cf40f6e, version 1.12.2) and gh (v2.102.0).
2. Tested `npx skills` in isolated folders: list, install, remove, copy mode, pin.
3. Tested `gh skill`: remote install failed on the root layout. Confirmed in source and with a local install and publish dry run.
4. Tested the plugin route, git clone and a ZIP build; checked that Codex lists the installed skill.
5. Checked docs, listings, and retested a `skills/research-rounds/` copy. It confirmed rounds 1 to 4 and left the recommendation unchanged. Stopped here.

Test setup: HOME, USERPROFILE, CLAUDE_CONFIG_DIR, CODEX_HOME and app data pointed at throwaway folders, telemetry off, project-level installs (the few user-level plugin commands wrote only to the throwaway config). The real `~/.claude/skills` and `~/.agents/skills` had the same paths and sizes before and after.

## Test results

### npx skills (tested)

Sources: [README](https://github.com/vercel-labs/skills/blob/main/README.md), [commands](https://github.com/vercel-labs/skills/blob/main/docs/commands.md).

| Command (project folder) | Result |
|---|---|
| `npx skills@latest add <repo> --list` | 1 skill, `research-rounds` |
| `... add <repo> -a claude-code codex -y` | Files in `.agents/skills/research-rounds/`: SKILL.md, README.md, AGENTS.md, assets/ (4 files). `.claude/skills/research-rounds` is a link to it. `skills-lock.json` records the commit |
| `... add <repo> -a claude-code codex -y --copy` | Real copies in both folders |
| `... add "<repo>#de9ce9fd3522e4da355da469a25185efb56e0bbf" -a claude-code -y` | Installed the older version 1.1.0; the lock stores `ref` |
| `... remove research-rounds -y` | Skill folders gone, lock emptied |
| `... remove research-rounds -a claude-code -y` | Removed for Claude Code, kept for Codex |

- Folder name comes from the frontmatter `name`, not the repo name. `.git` is not copied.
- `-g` installs for the user (not tested). The bare interactive command was not tested; the test runs used `-a` and `-y`.
- Pinning a tag is documented ([commands](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)) but not tested: the repo has no tags.

### gh skill (tested; in preview per its own help)

Sources: `gh skill --help`, [manual](https://cli.github.com/manual/gh_skill_install), [changelog](https://github.blog/changelog/2026-04-16-manage-agent-skills-with-github-cli/).

- `gh skill install <repo> research-rounds --agent claude-code` (and `codex`, and with `--pin <SHA>`): `no skills found in sachdevaethan5-prog/research-rounds-skill`. Expected `skills/*/SKILL.md`, `*/SKILL.md` and similar, all at least one folder deep.
- Passing `SKILL.md` as the skill: same failure. `./SKILL.md`: `invalid skill name "."`.
- `--from-local` on a clone does install, but copies `.git/` too.
- `gh skill publish --dry-run` on a copy: error `name "research-rounds" does not match directory name "."`, warnings for no license and no tag protection.
- On a `skills/research-rounds/` copy, `--from-local` installed only SKILL.md and assets/. Remote install of that layout is not tested.
- After a layout change the line would be `gh skill install sachdevaethan5-prog/research-rounds-skill research-rounds --agent claude-code --scope user` (not tested). `--pin` takes a tag or SHA. There is no `gh skill remove`; delete the folder.

### Claude Code plugin marketplace (tested on a local copy with a minimal marketplace.json)

Sources: [marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference), [components](https://code.claude.com/docs/en/plugins/components), [publish](https://code.claude.com/docs/en/plugins/publish).

`.claude-plugin/marketplace.json`, the only file added:

```json
{
  "name": "research-rounds-skill",
  "owner": { "name": "sachdevaethan5-prog" },
  "plugins": [ { "name": "research-rounds", "source": "./" } ]
}
```

- `claude plugin validate`: passed with a warning (no marketplace description) and advice to add an install line to the README.
- `claude plugin marketplace add <local folder>`, `claude plugin install research-rounds@research-rounds-skill --scope project`: worked; `details` shows 1 skill, about 120 tokens always on. The cache holds the whole folder; the project gets only an `enabledPlugins` entry in `.claude/settings.json`.
- `claude plugin uninstall ... --scope project` then `claude plugin marketplace remove research-rounds-skill`: removed from settings and list. Cached files stayed, marked `.orphaned_at`.
- The `skills/research-rounds/` copy also installed and showed 1 skill.
- From GitHub (not tested, needs the file pushed): `claude plugin marketplace add sachdevaethan5-prog/research-rounds-skill`, then `claude plugin install research-rounds@research-rounds-skill`. The validator suggests one step on 2.1.275 or later: `/plugin install research-rounds --marketplace sachdevaethan5-prog/research-rounds-skill` (not tested).
- Pin (not tested): `owner/repo@ref` on marketplace add; a full SHA there needs 2.1.324 or later. A `github` plugin source also takes `ref` and `sha`.

### git clone (tested)

- Clone into both project folders: SKILL.md found. `git checkout de9ce9f` gave version 1.1.0. `git pull` worked. `rm -rf` of the folder removed it.
- `codex debug prompt-input` listed `research-rounds` from the project `.agents/skills`. Claude Code loading a cloned folder was not tested (docs only).

### claude.ai upload (ZIP build tested, upload not tested)

- `git archive --format=zip --prefix=research-rounds/ -o research-rounds.zip HEAD` gives a ZIP with the `research-rounds/` folder at its root, as the [help page](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) requires. GitHub's "Download ZIP" uses a different folder name, so it likely fails that check (inference).
- Upload steps ([help](https://support.claude.com/en/articles/12512180-use-skills-in-claude)): Plugins, Add, Upload plugin, pick the ZIP. Code execution must be on. Remove: delete it from the list.
- [Spec](https://agentskills.io/specification): `name` must match the folder; `description` 1 to 1024 characters.

## Table of routes

| Route | Layout needed | Reaches | Only this skill | Pin | Remove | Sends home | Gets listed |
|---|---|---|---|---|---|---|---|
| npx skills | Root works | Claude Code, Codex, Cursor, OpenCode and [74 more](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) | `npx skills add owner/repo` | `#SHA` tested, tag documented | `npx skills remove research-rounds` | Skill name, repo, agents, file paths, to skills.sh; also a security audit request. Off with the two env vars | Yes, skills.sh, automatic from installs with telemetry ([FAQ](https://www.skills.sh/docs/faq)) |
| gh skill | `skills/<name>/` or `<name>/`; root fails | Copilot, Claude Code, Codex, Cursor, Gemini CLI and more | `gh skill install owner/repo research-rounds` | `--pin` or `@ref` | Delete folder | For public repos: owner, repo, skill name, agents, to GitHub (source `install.go`). Off with `GH_TELEMETRY=false` or `DO_NOT_TRACK=1` | `gh skill search` uses code search; `publish` adds topic `agent-skills` and a release |
| Plugin marketplace | Root works, plus `.claude-plugin/marketplace.json` | Claude Code (other surfaces only through the directory) | `claude plugin install research-rounds@research-rounds-skill` | `@ref`, `ref`, `sha` | `claude plugin uninstall`, `marketplace remove` | Claude Code usage metrics, off with `DISABLE_TELEMETRY=1` ([data usage](https://code.claude.com/docs/en/data-usage)) | No. [Anthropic's directory](https://claude.com/docs/plugins/submit) is a separate submission with review and a paid plan |
| git clone or copy | Any; root is simplest | Any agent reading that folder | `git clone URL <skills dir>/research-rounds` | `git checkout <ref>` | Delete folder | Ordinary git traffic to GitHub | No |
| claude.ai upload | ZIP with folder named `research-rounds` | claude.ai and apps on that account | Upload the ZIP | Ship a release ZIP | Delete in the list | An upload to Anthropic | No |

## Page and repo changes this implies

- Add a license (GitHub API reports none).
- Choose: keep the root layout (works with npx, plugin, clone) or move to `skills/research-rounds/` (adds `gh skill`, keeps README.md and AGENTS.md out of npx and gh installs). With the move, the clone fallback becomes clone then copy that subfolder.
- Add a tag or release if the page is to show a pinned install.
- Show the plugin route only after marketplace.json is pushed and tested from GitHub.
- Do not add a skills.sh badge before the listing exists.

## Not verified

- Remote `gh skill install` of the `skills/research-rounds/` layout, and `gh skill publish`.
- Plugin install from GitHub, the one-step install line, and plugin pinning.
- The claude.ai upload, and its size limit.
- User-level (`-g`, `~/`) installs, Windows PowerShell forms of the clone, macOS and Linux.
- Whether Claude Code or Codex actually runs the skill after install (only listing was checked, and only for Codex and the plugin).
- How soon skills.sh shows a repo after a first install, and whether `gh skill search` will ever return this one.
- What the skills.sh audit request contains in full, and gh's telemetry beyond the fields read in source.
