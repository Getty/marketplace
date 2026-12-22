<p align="center">
  <img src="banner.png" width="800"
       alt="A llama in dungarees tending a market stall at sunset, under a sign reading Gettys Marketplace, with small robots and glowing plugin icons on the counter">
</p>

# Getty's plugins

One marketplace for every plugin I publish — for **Claude Code** and **Codex**.
Register it once and install what you need; no separate marketplace per plugin.

```
/plugin marketplace add https://github.com/Getty/marketplace.git          # Claude Code
codex plugin marketplace add https://github.com/Getty/marketplace.git     # Codex
```

You could also use the short form `Getty/marketplace`, but we suggest the URL: it needs no
SSH key that works on GitHub. With the short form, a machine that has an SSH key GitHub
does not know fails to clone.

## Plugins

| Plugin | What it does | License | Claude Code | Codex |
|---|---|:--:|:--:|:--:|
| [`agent-construction-kit`](https://github.com/Getty/agent-construction-kit) | Prepares a machine for agent teams: checks the prerequisites, installs the plugins they need, and creates `claude_with_<provider>` starters for any model service with an Anthropic-compatible API, local models and OpenAI through a proxy. You answer questions; the agent runs the commands. | Artistic-2.0 | ✅ | — |
| [`agent-irc`](https://github.com/Getty/agent-irc) | Mirrors a session into IRC as it happens: each prompt, each tool call with its duration, subagents starting and finishing with what they consumed, the turn's total in tokens when it ends. One nick per session, so a channel of running agents reads like a team room. Tool outputs never leave the machine. | Artistic-2.0 | ✅ | ✅ |
| [`loadguard`](https://github.com/Getty/loadguard) | Runs each session in its own systemd scope with memory and CPU limits, so one runaway command is killed inside that session instead of swapping the whole machine to death. Under memory pressure, or with too many heavy commands running across sessions, it refuses the next test suite, build or headless agent — and any command it has seen eat a fifth of the RAM — and tells the model why. Never rewrites a command: permissions, `cd` and exit codes stay untouched. Linux with systemd only. | Artistic-2.0 | ✅ | ✅ |
| [`ruler`](https://github.com/Getty/ruler) | Keeps your project instructions in context across compactions. Before one, it tells the summary which instruction files come back from disk anyway, so their content stays out of it; after one, it checks which of them Claude Code reported as reloaded and attaches the ones that did not come back, read fresh from disk. Covers what loads at session start: `CLAUDE.md`, rules without `paths:` and their `@import`s. Adds nothing when everything came back. | Artistic-2.0 | ✅ | — |
| [`skilletor`](https://github.com/Getty/skilletor) | Skills, agents and rules from wherever they live — git repos, https tarballs, local directories, Claude plugin repos, even a project's own `.claude/` folder — declared once in `skilletor.json`, synced at every session start and rendered per project from Nunjucks templates. A source a cloned project declares installs only after you trust it. Ships the `skilletor` CLI. If you want shared skills, this is most likely the one you want. | Artistic-2.0 | ✅ | ✅ |
| [`skills`](https://github.com/Getty/skills) | The skills that belong to no single project: Perl house style and release tooling, git conventions, Kubernetes and containers, PostgreSQL with pgvector and Apache AGE, driving Claude Code and Codex headless, building plugins for Claude Code, Codex and Hermes Agent, and the craft of writing skills themselves. A skill lives there only as long as nothing else claims it. | Artistic-2.0 | ✅ | ✅ |
| [`thinktwice`](https://github.com/Getty/thinktwice) | A pause before risky shell commands, decided by rules you write and not by a model. A matching command is refused once with the reason, and runs when the agent repeats it with an acknowledgement; or it is blocked, sent to the permission prompt, or handed to an HTTPS endpoint or MCP tool that judges the damage. Ships example rules for publishing, deleting, wiping disks, dropping databases and powering off. Works in bypass mode. | Artistic-2.0 | ✅ | — |

```
/plugin install agent-construction-kit@getty
/plugin install agent-irc@getty
/plugin install loadguard@getty
/plugin install ruler@getty
/plugin install skilletor@getty
/plugin install skills@getty
/plugin install thinktwice@getty

codex plugin add agent-irc@getty
codex plugin add loadguard@getty
codex plugin add skilletor@getty
codex plugin add skills@getty
```

agent-construction-kit, agent-irc, loadguard, ruler, skilletor and thinktwice run on Bun, which you do
not install yourself: the first session after the install downloads the pinned Bun (about
51 MB) once into `~/.getty`, and every one of these plugins shares it. Nothing else is
needed: no Python, no Node.js.

### agent-irc, in one glance

A channel with one session in it:

```
<agent-irc-1> ▶ session e873ddde · claude claude-fable-5-1 · ~/dev/agent-irc
<agent-irc-1> » ok ich würde gern ein codex und claude plugin machen…
<agent-irc-1> ⚙ Bash 1.2s: ls -la && find . -maxdepth 3
<agent-irc-1> ⇢ subagent Explore: find hook payloads
<agent-irc-1> ⇠ subagent Explore done · 42s · 18 tools · 31k in / 2k out · claude-sonnet-5
<agent-irc-1> ⚠ permission: Bash: rm -rf build
<agent-irc-1> ✔ turn · 3m12s · 24 tools · 210k in (190k cached) / 6k out · claude-fable-5-1
```

The plugin bundles one MCP server; every hook hands its event to that server,
which formats a line and keeps the IRC connections open for the life of the
session. Configuration lives in the harness's own settings under the key
`agent-irc`: a list of `ircs://` URLs and a `level` — `activity` for the lines
above, `subactivity` to add the tool calls inside subagents, `full` to add the
complete prompt and answer texts. Passwords come from the environment via
`${VAR}`, so a committed project file never has to contain one. Codex asks once
to trust the plugin's hooks; until you do, nothing is sent. The exact line
format, the sending-rate knobs, and what each level discloses are in the
[plugin's README](https://github.com/Getty/agent-irc#readme) and its
[privacy note](https://github.com/Getty/agent-irc/blob/main/PRIVACY.md).

## For Hermes Agent

Plugins for [Hermes Agent](https://github.com/NousResearch/hermes-agent). Hermes installs them
straight from their repository, not through this catalog.

| Plugin | What it does | License |
|---|---|:--:|
| [`claude-code-sessions`](https://github.com/Getty/hermes-claude-code-sessions) | Runs your Claude Code sessions through Hermes, on this machine or over ssh: start them, talk to them, stop them, and hear when one is done or stuck. Hermes judges the permission requests of the sessions it started against their task and brings you the doubtful ones; a plan is always yours to approve. Early, not released yet. | Artistic-2.0 |
| [`man-at-arms`](https://github.com/Getty/hermes-man-at-arms) | Puts all your task boards on one page: cards as columns from backlog to done, who works on what, tabs by topic, blocked cards on top of their column. Reads karr boards straight from git, Hermes' own kanban and JSON files, and never changes a board. Early, not released yet. | Artistic-2.0 |

```
hermes plugins install Getty/hermes-claude-code-sessions/claude_code_sessions
hermes plugins install Getty/hermes-man-at-arms/man_at_arms
```

## Not mine, but recommended

Plugins from other people that I install on every machine. They are not in this catalog —
each comes from its own marketplace, so it updates on its author's schedule, not mine.

| Plugin | What it does | License | Claude Code | Codex |
|---|---|:--:|:--:|:--:|
| [`superpowers`](https://github.com/obra/superpowers) | A working method rather than a pile of tips: brainstorm before building, write the plan down, drive it through subagents with a review after each task, red/green TDD, and systematic debugging instead of guessing. Also teaches the model to write and test skills of its own. | MIT | ✅ | ✅ |
| [`mattpocock-skills`](https://github.com/mattpocock/skills) | Matt Pocock's engineering skills: grilling you about a plan until it holds, TDD, a two-axis code review against your standards and the spec, domain modelling with `CONTEXT.md` and ADRs, throwaway prototypes, and writing docs that agents actually follow. | MIT | ✅ | skills only |

```
/plugin install superpowers@claude-plugins-official
/plugin install mattpocock-skills@claude-plugins-official
```

Both sit in Anthropic's official marketplace, which Claude Code knows out of the box.
Superpowers is in the official Codex marketplace too — open `/plugins` in Codex and pick
it there. Matt Pocock's set has no Codex plugin yet; his installer copies the skills into
a project instead (`npx skills@latest add mattpocock/skills`), and says to take
`setup-matt-pocock-skills` along with them.

## What this repo is

Only a catalog. Adding a plugin here means one entry, not a copy of anything. Each plugin
entry is pinned to a release tag of its repository (`ref`, for example `v0.11.0`), so
refreshing the marketplace brings released versions only; a fix arrives as a new tag and a
new `ref` here. `skills` is the exception and tracks its repository's `main`. Two manifests sit side by side because the two ecosystems disagree on
the format:

| | Claude Code | Codex |
|---|---|---|
| Manifest | `.claude-plugin/marketplace.json` | `.agents/plugins/marketplace.json` |
| Source type | `url` (HTTPS git URL) | `url` / `git-subdir` |
| Per entry | tags, category | `policy.installation`, `policy.authentication`, `category` |

Claude Code entries point at HTTPS git URLs rather than `github` + `repo`: with the
`github` form the installer may clone over SSH, which fails on any machine whose key
GitHub does not know. Every repository here is public, so HTTPS needs no key at all.

Codex does read `.claude-plugin/marketplace.json` as a legacy location, but it does not
accept Claude Code's schema there, so one file cannot serve both.

CI keeps the two honest: both manifests must list the same plugins and point at the same
repositories, every repository must answer and carry a plugin manifest for each harness
it is listed for, and the current Claude Code and Codex CLIs must accept the catalog as
they would on your machine. `scripts/check-manifests.py` runs the first part by hand.

## License

The catalog is MIT. Each plugin carries its own license; the tables above list them.
