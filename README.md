<p align="center"><img src="assets/logo.svg" alt="ni" width="300"></p>

[![Linux](https://github.com/itsaspacestation/natural-intelligence/actions/workflows/linux.yml/badge.svg)](https://github.com/itsaspacestation/natural-intelligence/actions/workflows/linux.yml) [![Windows](https://github.com/itsaspacestation/natural-intelligence/actions/workflows/windows.yml/badge.svg)](https://github.com/itsaspacestation/natural-intelligence/actions/workflows/windows.yml) [![macOS](https://github.com/itsaspacestation/natural-intelligence/actions/workflows/macos.yml/badge.svg)](https://github.com/itsaspacestation/natural-intelligence/actions/workflows/macos.yml)

# ni

**Never Claude alone.** You and I: Claude NI.

**ni** stands for natural intelligence, as opposed to artificial. Say it *nickel* (French: spot on, good enough) or *nice* (UK/US). Either way, it is the human staying in the loop.

ni is a Claude Code plugin, distributed through the [itsaspacestation marketplace](https://github.com/itsaspacestation/claude-marketplace). Its `skills/` folder also works as a plain skills source for Copilot CLI, Cursor, and Gemini CLI.

## Benchmark vs other plugin

Medians of 3 trials per scenario, [ni-bench](https://github.com/itsaspacestation/ni-bench), claude-sonnet-5-5, Claude Code 2.1.285, 2026-11-13. ni 2.6.0 runs the `ni:full` output style. Resource percentages are relative to the best arm (100%); 🏆 marks the best plugin.

### ported-build (superpowers-evals)

| KPI | baseline | openspec 2.0.0 | superpowers 7.0.2 | ni 2.6.0 | mattpocock 1.3.2 |
|---|---|---|---|---|---|
| tokens_total | 100% (1 822 tok) | 40% (4 526 tok) | 54% (3 361 tok) | 39% (4 652 tok) | 42% (4 341 tok) |
| cost_usd | 100% ($0.0579) | 35% ($0.1647) | 51% ($0.1129) | 35% ($0.1650) | 29% ($0.2002) |
| duration_s | 100% (13.9 s) | 33% (42.4 s) | 52% (26.6 s) | 26% (52.8 s) | 27% (51.4 s) |
| turns | 100% (5) | 50% (10) | 50% (10) | 33% (15) | 33% (15) |
| user_turns | 100% (0) | 100% (0) | 100% (0) | 100% (0) | 100% (0) |
| human_readability | 62% (62) | 62% (62) | 72% (72) | 🏆82% (82) | 62% (62) |
| agent_executability | 35% (35) | 45% (45) | 55% (55) | 🏆82% (82) | 68% (68) |
| verbosity_score | 85% (85) | 78% (78) | 82% (82) | 85% (85) | 80% (80) |
| outcome | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) |
| indeterminate | 0/3 | 0/3 | 0/3 | 0/3 | 0/3 |

### ported-debug (superpowers-evals)

| KPI | baseline | openspec 2.0.0 | superpowers 7.0.2 | ni 2.6.0 | mattpocock 1.3.2 |
|---|---|---|---|---|---|
| tokens_total | 98% (701 tok) | 100% (685 tok) | 64% (1 068 tok) | 57% (1 199 tok) | 65% (1 056 tok) |
| cost_usd | 98% ($0.0361) | 100% ($0.0355) | 46% ($0.0773) | 46% ($0.0775) | 52% ($0.0686) |
| duration_s | 92% (7.7 s) | 100% (7.1 s) | 66% (10.7 s) | 56% (12.7 s) | 55% (13.0 s) |
| turns | 100% (3) | 100% (3) | 50% (6) | 50% (6) | 75% (4) |
| user_turns | 100% (0) | 100% (0) | 100% (0) | 100% (0) | 100% (0) |
| human_readability | 78% (78) | 82% (82) | 85% (85) | 🏆90% (90) | 82% (82) |
| agent_executability | 45% (45) | 55% (55) | 62% (62) | 🏆82% (82) | 62% (62) |
| verbosity_score | 88% (88) | 90% (90) | 90% (90) | 88% (88) | 88% (88) |
| outcome | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) |
| indeterminate | 0/3 | 0/3 | 0/3 | 0/3 | 0/3 |
### Reply styles vs built-in styles

| style | output tokens | reply chars | facts kept | words |
|---|---|---|---|---|
| default | 4911 | 9175 | 36/36 | 1494 |
| concise | 5286 | 10146 | 36/36 | 1617 |
| ni:lite | 3374 | 5618 | 36/36 | 899 |
| ni:full | 3271 | 3445 | 36/36 | 521 |

Setup: 10 prompts, sonnet replies, haiku judge, Claude Code 2.1.292, 2026-10-07, `scripts/style-bench.sh` in [ni-bench](https://github.com/itsaspacestation/ni-bench). ni:lite is 36% under concise on output tokens, ni:full 39% under ni:lite on visible characters, all facts kept.

## Quick tour
Claude does the heavy lifting. You make the calls. Skills trigger on their own from what you ask; the prompts below are examples.

### 1. Set up
Install as above, run `/reload-plugins`, then `/ni:help` to check the skills are loaded.

### 2. Claude challenges, and I decide what to build
> Is a wishlist feature worth building? What already exists on the market?

`ni:discovery` challenges the idea before any plan: it reframes the request as an outcome, checks the four big risks, scans the market by jobs to be done, and writes a one-page opportunity brief under `docs/discovery/`. The verdict — build, buy, test first, or drop — is yours. On build, `ni:plan` takes over.

### 3. Claude plans, and I decide
> /ni:plan a workspace for the invoice export feature.

or simply
> Plan a workspace for the invoice export feature.

`ni:plan` explores the codebase and drafts `DESIGN.md`, ADRs, and `TASKS.md` under `docs/workspace/<name>/`. You spend about 30 to 40 minutes reviewing scope, settling the ADRs, and approving the tasks. Then say go: Claude runs the tasks on autopilot and stops only when a decision falls outside the plan.

For a small change, Claude Code's built-in plan mode is enough.

### 4. Claude builds, and I steer
> Fix the rounding bug in the VAT total.

`ni:software-engineer`, `ni:tdd`, and `ni:debug` enforce plan, failing test, fix, and commit, with the root cause found before any fix. `ni:git-conventions` writes the commit and the MR or PR description, routing to the right forge from the origin remote. Nothing is pushed without your go.

### 5. Claude reviews, and I judge
> /ni:code-review my branch before I open the MR.

or simply

> Review my branch before I open the MR.

`ni:code-review` checks design, tests, performance, security, and correctness, and cites every finding by file and line. It ends with a verdict: `approve`, or `changes required` with the mandatory findings listed.

### 6. Claude reviews others and gives a verdict
```
/ni:review-loop group/project
```
Works on GitLab and GitHub: pass a project path or URL, or let it read the origin remote. Reviews every MR or PR assigned to you in a loop, posts each finding as its own discussion, resolves its own fixed threads, approves when no mandatory finding is left or requests changes otherwise, and reports the links. It never merges: that stays yours.

### 7. Claude merges mine once approved
```
/ni:merge-loop group/project
```
Watches your own MRs or PRs in a loop and merges each one once every reviewer has approved, threads are resolved, and CI is green. Anything blocked is reported with its reason, never forced.

### 8. Claude answers reviewers, and I approve
> Address the unresolved threads on MR !42 (or PR #42).

`ni:code-review` reads the threads, drafts the fixes and replies, and shows you a preview. Nothing is posted or resolved until you approve it.

## Requirements
- Claude Code with its own [system requirements](https://code.claude.com/docs/en/setup) per OS: macOS, Linux, or Windows (native or WSL).
- Claude Code 2.1.251 or later for live output-style switching with `/output-style`.
- `glab` for GitLab or `gh` for GitHub, depending on the forge the project uses.
- VS Code with the draw.io extension, or draw.io, only to render and export c4-graph output.

ni ships no scripts and assumes no shell: the commands in the skills are shell-neutral and run in bash, PowerShell, and cmd.

## Install
Inside Claude Code:
```
/plugin marketplace add itsaspacestation/claude-marketplace
/plugin install ni@itsaspacestation
```

Or from a shell:
```bash
claude plugin marketplace add itsaspacestation/claude-marketplace
claude plugin install ni@itsaspacestation            # user scope, every project
claude plugin install ni@itsaspacestation -s project # this project only, written to .claude/settings.json
```

Run `/reload-plugins` or start a new session. `/ni:help` lists the skills.

For a team, commit this to the project's `.claude/settings.json`. Claude Code offers the install on first launch:
```json
{
  "extraKnownMarketplaces": {
    "itsaspacestation": { "source": { "source": "github", "repo": "itsaspacestation/claude-marketplace" } }
  },
  "enabledPlugins": { "ni@itsaspacestation": true }
}
```

For other agents, copy `skills/` into `~/.copilot/`, `~/.cursor/`, or `~/.gemini/` (Windows: `%USERPROFILE%\.copilot`, `%USERPROFILE%\.cursor`, `%USERPROFILE%\.gemini`).

## Reply styles
ni ships two output styles. Switch live inside Claude Code:
```
/output-style ni:lite
/output-style ni:full
/output-style default
```

- `ni:lite`: no filler, full sentences, every technical fact kept, a scope budget per reply.
- `ni:full`: the same budget, and it also drops articles and allows fragments.
- `default`: Claude Code's built-in style.

The choice persists as `outputStyle`: per project in `.claude/settings.local.json`, or for every project in `~/.claude/settings.json` (Windows: `%USERPROFILE%\.claude\settings.json`). Live switching needs Claude Code 2.1.251 or later.

## Layout
| Path | Purpose |
|---|---|
| `.claude-plugin/plugin.json` | Plugin manifest, name `ni` |
| `agents/` | Subagents with compressed output, spawned as `ni:<agent>` |
| `commands/` | Slash commands, invoked as `/ni:<command>` |
| `skills/` | The skills, invoked as `ni:<skill>` |

## Update
Auto-update is off by default for third-party marketplaces. Turn it on in `/plugin`, under **Marketplaces**, or update by hand:
```bash
claude plugin marketplace update itsaspacestation
claude plugin update ni@itsaspacestation
```
Restart Claude Code to apply.

## Develop
```bash
claude plugin validate . --strict
claude --plugin-dir .   # load from the working tree
bash .github/scripts/docs.test.sh   # docs lint, runs in CI
```

## Release
Users only get an update when `version` in `.claude-plugin/plugin.json` changes.

1. Bump `version` (semver) and commit.
2. `claude plugin validate . --strict`
3. `claude plugin tag .` creates the `ni--v<version>` tag, then push the commit and the tag.

The marketplace entry tracks the default branch, so the marketplace repository needs no change for a release.

### 2.7.0

- `ni:maestro`: new main-thread agent; started with `claude --agent ni:maestro`, it holds the conversation with delegation tools only, routes every read, edit, command, review, and plan to a subagent, and keeps one receipt row per worker. Its board lives in `.maestro/STATE.md`, a state file committed to the repository and referenced from the project's root `CLAUDE.md`, so a new session or a compaction resumes from it.
- `ni:maestro`: ticket sessions; it starts one background session per ticket, in a worktree named `<TICKET>-<SLUG>` on a branch named by the project's convention, with `claude --bg`, and never writes in another worktree from its own session. A ticket that needs another ticket's unmerged work starts from its branch, as a stacked MR.
- `git-conventions`: a branch named by a tool, such as `worktree-<name>`, is renamed to the project's convention before its first push.
- `ni:planner`: new agent; runs the `plan` skill in its own context up to the pre-flight gate, returns `ready` or `blocked` with every open question in one receipt, and never implements.
- `git-conventions`: GitLab merges pass the re-read head SHA (`glab mr merge --sha`); a stacked child MR takes the target branch merged in and pushed without force, or folds into the next MR.
- `software-engineer`: onboarding detects the host (macOS, Linux, Windows, or WSL) and applies the project's development notes for it, one table row per host in one document; WSL notes seeded with the Windows host tools.

### 2.6.0

- `code-review`: every review ends with a verdict line. `bug`, `risk`, and own threads still open are mandatory; `nit` and `q` are optional. `approve` when nothing mandatory is left, `changes required` with the list otherwise.
- `code-review`: step 0 runs own-thread resolution on every re-review; step 5 submits the verdict to the forge without confirmation (approve, or request changes). Never on your own change.
- `git-conventions`: review verdict commands for GitLab (`glab mr approve`, `revoke`, summary note) and GitHub (`gh pr review --approve`, `--request-changes`).
- `/ni:review-loop`: submits the verdict per change and reports it first; a held conflicting finding blocks approval.

### 2.5.0

- `ni:implementer`: new agent; executes one closed task from a plan workspace (red, green, refactor, verify, check off, commit) on `sonnet` by default, returns `done` / `blocked: <question>` / `gap: <adr slug>` plus evidence, and never asks the user — ambiguity goes back to the orchestrator.
- `plan`: autopilot Phase 5 spawns `ni:implementer` per task (the agent file owns the per-task contract); on `blocked`, the orchestrator answers and resumes the same implementer where SendMessage is available, re-spawn as fallback.

### 2.4.1

- `discovery`: market scan searches the job in the end user's own words before any solution-shaped query, and the brief's Market section opens with the full player list, rejected players included, as proof the scan ran.

### 2.4.0

- `discovery`: new skill; challenges a feature or product idea before any plan exists — outcome reframe, Cagan's four-risk check, a market scan compared by jobs to be done, and a one-page opportunity brief ending in build, buy, test first, or drop.
- `plan`: boundary added — whether the feature should exist belongs to `discovery`; `plan` starts once the decision to build is made.

### 2.3.0

- `create-grafana-dashboards`: new skill; infrastructure as code read first, metrics chosen from the vendor's official monitoring page, rows by RED mirroring that page's sections, quotas drawn next to their consumption metric, a pricing preview with a log-derived alternative for every paid metric family, decided by the user, generated and linted JSON in template form, a first live review, README without vendor figures, and screenshots supplied by the human and anonymised by Claude.

### 2.2.0

- `plan`: an ADR is written only when the decision is hard to reverse, surprising later, and weighed against alternatives.
- `plan`: C4, STRIDE, and sequence diagrams only when the system calls for them.
- `plan`: Phase 3 opens with a decision round when a human is present; delegated runs still decide alone.
- `plan`: a root `GLOSSARY.md`, written at integration, read at onboarding.
- `plan`: every task is a vertical slice, one behaviour across every layer it touches, verifiable alone; a wide mechanical change goes expand, migrate, contract.
- `git-conventions`: a change description carries a visual summary, before and after evidence, a reversibility call, and the checklist.
- `debug`: a tight reproduction loop before any hypothesis, a minimise phase, tagged probes.
- `tdd`: the acceptance test enters through the public surface.
- `plan`: one task at a time, each closed by its own commit, headless included; no batch of tests first, no boxes ticked at the end; a test green on its first run folds into the previous commit, never a tests-only commit.
- `plan`: the small route's plan document stays untracked; task commits carry code and tests only.
- `plan`, `tdd`: an implementation covers its own failing test only, so the next slice goes red; the complex route commits the plan at pre-flight in every context, without asking.
- `git-conventions`: stage by path, never `git add -A`; generated files are never committed.
- `plan`: a `Fit` field per task, `closed` or `open`; autopilot starts only when every task is closed, and a closed task runs on a cheaper subagent model.
- `plan`: a task subagent returns `done`, `blocked: <question>`, or `gap: <adr>`; it never pauses or asks the user.
- `code-review`: an Intent category, items 37 to 40, checks the diff against the request.
- `code-review`: item 40 checks that each commit lands one behaviour end to end.
- `retro`: new skill; turns a session's friction into checks, conventions, or pointers.

## Skills
| Skill | Use when |
|---|---|
| `ni:software-engineer` | Implementing, fixing, or refactoring with the plan, test, implement, commit workflow; onboarding on an existing project: commands discovered from the CI pipeline, wrappers, lock files, and repository conventions |
| `ni:tdd` | Writing tests first, red-green-refactor |
| `ni:debug` | Any failure or bug, before proposing a fix |
| `ni:plan` | Multi-session work with a durable workspace, design doc, and ADRs |
| `ni:discovery` | Challenging a feature or product idea before any plan: outcome reframe, four-risk check, market scan by jobs to be done, opportunity brief with a build, buy, test first, or drop verdict |
| `ni:git-conventions` | Any git operation, commit messages, MR or PR descriptions; routes to the forge from the origin remote and keeps the git-versus-forge boundary |
| `ni:code-review` | Reviewing a change or answering reviewer comments, GitLab and GitHub threads via glab and gh included; posts findings as one-click applicable suggestions on both forges resolves its own threads once a new commit fixes the finding, and ends with a verdict it submits: approve, or request changes |
| `ni:retro` | After a session or a plan: turns friction into checks, conventions, or pointers; never touches product code |
| `ni:evidence-based-analysis` | Any claim about the codebase, cited by file and line |
| `ni:bias-analysis` | Comparative studies from field reports, reviews, or statistics: bias checklist sweep with verdicts |
| `ni:skill` | Creating or editing a ni skill, agent, or command |
| `ni:c4-graph` | C4 architecture diagrams as draw.io files on the C4 palette with line jumps on crossings, rendered in VS Code or draw.io and embedded as `.drawio.svg`; converts text, DOT, and draw.io sources |
| `ni:create-grafana-dashboards` | Grafana dashboards for a service, cloud resource, or runtime: metrics from the vendor's official monitoring page, rows by RED or USE, pricing preview before keeping a paid metric family or its log alternative, README with screenshots supplied by the human |

Run `/ni:help` inside Claude for the same list.

## Commands
User-invoked only; none loads on its own.

| Command | Does |
|---|---|
| `/ni:help` | List the ni skills |
| `/ni:review-loop` | Review MRs or PRs assigned to me in a /loop on GitLab or GitHub, post findings as one-click applicable suggestions where possible, resolve its own threads once a new commit fixes the finding, approve or request changes per the verdict, report the links |
| `/ni:merge-loop` | Merge my MRs or PRs approved by every reviewer in a /loop, report merged and blocked ones |

## Agents
Subagent results land in the main context verbatim, so these five return structured one-liners instead of prose.

| Agent | Use for | Returns |
|---|---|---|
| `ni:investigator` | Where is X defined, what calls Y, map this directory | `path:line - symbol - note` rows |
| `ni:builder` | Surgical edit of 1 or 2 known files | Diff receipt, or `too-big.` / `ambiguous.` |
| `ni:reviewer` | Findings-only review of a diff, branch, or file | `path:L42: severity: problem. fix.` rows |
| `ni:implementer` | One closed task from a plan workspace (autopilot Phase 5) | `done` / `blocked: question` / `gap: slug` + evidence |
| `ni:planner` | Running the `ni:plan` skill off the main thread, up to the pre-flight gate | `ready` / `blocked` + workspace path and artefact rows |

Rule of thumb: want the result in a third of the tokens, pick ni. Want prose, pick the vanilla agent.

### Maestro
`ni:maestro` is not a worker: it runs as the main thread and delegates everything to the agents above. Planning goes to `ni:planner`, plan tasks to `ni:implementer`. It keeps its board of open threads in `.maestro/STATE.md`, committed to the repository, and references it under `## Maestro state` in the project's root `CLAUDE.md`. Every reply ends with the board at the normal level, one row per thread with its ID and working directory. The detailed level adds the full path, branch, head SHA, and current worker; ask for it at any time. The state file always stores the detailed level, with paths relative to the repository root, so it holds no account name.
```bash
claude --agent ni:maestro
```
To make it the default, set `"agent": "ni:maestro"` in `.claude/settings.json`; the flag overrides the setting. Its only tools are Agent, SendMessage, TaskStop, AskUserQuestion, ScheduleWakeup, and ListAgents. Workers do the waiting; ScheduleWakeup serves only as the `/loop` heartbeat. The main context holds the conversation and the receipts, nothing else. Workers may spawn their own subagents; set `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` to `1` under `env` in the same file to turn nesting off ([subagents docs](https://code.claude.com/docs/en/sub-agents.md)). Delegation spends more tokens in total: use a normal session for a quick question or a one-file edit.

Several tickets in parallel: `ni:maestro` starts one background session per ticket, each in its own worktree named `<TICKET>-<SLUG>` on a branch named by the project's convention. Each session codes its ticket and shows its own permission prompts; answer them in `claude agents` or with `claude attach <id>`. Its workers never write in another worktree, since a worker cannot show a prompt there. A ticket that needs another ticket's unmerged work starts from that ticket's branch, and its MR targets it: a stacked MR. `claude --bg` was checked on Claude Code v2.1.351 on 2026-12-17; the minimum version was not checked.

Note, checked on 2026-11-23: a separate session that `ni:maestro` messages needs Claude Code v2.1.224 or later for cross-session messaging, and v2.1.236 or later for `notify_when_idle`. Sources: [cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging.md), [agent view](https://code.claude.com/docs/en/agent-view.md), and [worktrees](https://code.claude.com/docs/en/worktrees.md).

Observed harness behaviour, 2026-11-23, in Claude Code sessions rather than the docs:
- A SendMessage to a running worker lands at its next tool round.
- An exact-call grant from "Recently blocked" in `/permissions` does not bind a Bash push in auto mode, and a call with a long input cannot be approved there.
- A foreground `sleep 600` is refused, and a command moves to the background after about 180 seconds.

### Permissions for delegated work
A worker cannot show a permission prompt, so an outward call it needs fails unless an allow rule covers it. `ni:maestro` lists the missing rules once at the start; you add them to `~/.claude/settings.json` or the project's `.claude/settings.json`, and it spawns fresh workers, since a rule binds only agents spawned after it. Example only, to adapt to your forge, tools, and host (`git.exe push` on WSL):
```json
{
  "permissions": {
    "allow": [
      "Bash(git push *)",
      "Bash(git.exe push *)",
      "Bash(glab mr merge *)",
      "Bash(glab mr approve *)",
      "Bash(git worktree add *)",
      "Bash(git.exe worktree add *)",
      "Bash(claude --bg *)",
      "mcp__claude_ai_Atlassian_MCP__editJiraIssue"
    ],
    "ask": [
      "Bash(glab mr rebase *)"
    ],
    "deny": [
      "Bash(git push *--force*)",
      "Bash(git push -f*)",
      "Bash(git push * -f*)",
      "Bash(git.exe push *--force*)",
      "Bash(git.exe push -f*)",
      "Bash(git.exe push * -f*)"
    ]
  }
}
```
Copy each MCP tool name exactly from the worker's denial; the server part differs between setups. On native Windows, where workers run the PowerShell tool, write the same rules as `PowerShell(...)`: they take the same shape as Bash rules ([permissions docs](https://code.claude.com/docs/en/permissions.md)).

Claude Code checks deny rules first, then ask, then allow, and a `*` can sit anywhere in a Bash rule ([permissions docs](https://code.claude.com/docs/en/permissions.md#wildcard-patterns)). The deny lines above therefore refuse `--force`, `--force-with-lease`, and `-f` in any position after `push`, even though the allow line also matches. They still miss a `+` refspec such as `git push origin +main`, combined short flags such as `-uf`, and a push written another way, such as `git -C . push`. These rules reduce the risk; they are not a boundary. Keep history rewrites, server-side rebases of shared branches, and production deployments under ask or deny, and approve each one.

## Latest benchmark
benchmark tool: [ni-bench](https://github.com/itsaspacestation/ni-bench)

### Latest report
run-20261113-151108, 2026-11-13, n=3, claude-sonnet-5-5; ni 2.6.0 runs `ni:full`.

#### plan-easy (home-grown)

| KPI | baseline | openspec | superpowers | ni 2.6.0 | mattpocock |
|---|---|---|---|---|---|
| tokens_total | 93% (2 434 tok) | 49% (4 612 tok) | 59% (3 857 tok) | 100% (2 260 tok) | 57% (3 977 tok) |
| cost_usd | 100% ($0.0687) | 44% ($0.1569) | 61% ($0.1131) | 75% ($0.0916) | 41% ($0.1660) |
| duration_s | 99% (19.8 s) | 48% (41.3 s) | 69% (28.4 s) | 100% (19.7 s) | 65% (30.5 s) |
| turns | 100% (4) | 57% (7) | 67% (6) | 57% (7) | 40% (10) |
| user_turns | 100% (0) | 100% (0) | 100% (0) | 100% (0) | 0% (1) |
| plan_words | 72% (615 words) | 3% (15 118 words) | 45% (968 words) | 100% (440 words) | 87% (508 words) |
| machine_words | 0 words | 226 words | 0 words | 0 words | 115 words |
| human_readability | 90% (90) | 80% (80) | 88% (88) | 88% (88) | 88% (88) |
| agent_executability | 85% (85) | 80% (80) | 85% (85) | 87% (87) | 80% (80) |
| verbosity_score | 85% (85) | 78% (78) | 80% (80) | 88% (88) | 88% (88) |
| outcome | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) |
| indeterminate | 0/3 | 0/3 | 0/3 | 0/3 | 0/3 |

#### plan-complex (home-grown)

| KPI | baseline | openspec | superpowers | ni 2.6.0 | mattpocock |
|---|---|---|---|---|---|
| tokens_total | 100% (9 528 tok) | 92% (10 342 tok) | 86% (11 115 tok) | 36% (26 185 tok) | 71% (13 486 tok) |
| cost_usd | 87% ($0.3042) | 100% ($0.2639) | 64% ($0.4110) | 52% ($0.5043) | 84% ($0.3134) |
| duration_s | 100% (75.2 s) | 85% (88.9 s) | 95% (79.4 s) | 41% (182.3 s) | 74% (101.9 s) |
| turns | 83% (6) | 50% (10) | 100% (5) | 38% (13) | 42% (12) |
| user_turns | 0% (1) | 100% (0) | 0% (1) | 100% (0) | 0% (1) |
| plan_words | 100% (2 595 words) | 15% (16 875 words) | 88% (2 939 words) | 88% (2 957 words) | 98% (2 659 words) |
| machine_words | 0 words | 648 words | 0 words | 3 938 words | 806 words |
| human_readability | 88% (88) | 82% (82) | 88% (88) | 90% (90) | 88% (88) |
| agent_executability | 62% (62) | 60% (60) | 70% (70) | 90% (90) | 62% (62) |
| verbosity_score | 80% (80) | 78% (78) | 80% (80) | 72% (72) | 80% (80) |
| outcome | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) |
| indeterminate | 0/3 | 0/3 | 0/3 | 0/3 | 0/3 |

#### debug-easy (home-grown)

| KPI | baseline | openspec | superpowers | ni 2.6.0 | mattpocock |
|---|---|---|---|---|---|
| tokens_total | 100% (288 tok) | 74% (389 tok) | 42% (690 tok) | 42% (688 tok) | 37% (789 tok) |
| cost_usd | 100% ($0.0305) | 95% ($0.0320) | 42% ($0.0719) | 50% ($0.0604) | 49% ($0.0619) |
| duration_s | 100% (4.5 s) | 81% (5.5 s) | 58% (7.7 s) | 49% (9.1 s) | 50% (9.0 s) |
| turns | 100% (3) | 75% (4) | 43% (7) | 50% (6) | 60% (5) |
| user_turns | 100% (0) | 100% (0) | 100% (0) | 100% (0) | 100% (0) |
| human_readability | 70% (70) | 70% (70) | 85% (85) | 90% (90) | 85% (85) |
| agent_executability | 35% (35) | 35% (35) | 40% (40) | 80% (80) | 55% (55) |
| verbosity_score | 90% (90) | 90% (90) | 90% (90) | 85% (85) | 85% (85) |
| outcome | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) |
| indeterminate | 0/3 | 0/3 | 0/3 | 0/3 | 0/3 |

#### debug-complex (home-grown)

| KPI | baseline | openspec | superpowers | ni 2.6.0 | mattpocock |
|---|---|---|---|---|---|
| tokens_total | 100% (832 tok) | 93% (896 tok) | 63% (1 312 tok) | 64% (1 306 tok) | 61% (1 353 tok) |
| cost_usd | 100% ($0.0454) | 96% ($0.0475) | 53% ($0.0853) | 59% ($0.0771) | 60% ($0.0761) |
| duration_s | 100% (9.2 s) | 90% (10.2 s) | 70% (13.1 s) | 75% (12.3 s) | 60% (15.4 s) |
| turns | 100% (5) | 100% (5) | 71% (7) | 71% (7) | 100% (5) |
| user_turns | 100% (0) | 100% (0) | 100% (0) | 100% (0) | 100% (0) |
| human_readability | 80% (80) | 82% (82) | 85% (85) | 90% (90) | 90% (90) |
| agent_executability | 40% (40) | 45% (45) | 60% (60) | 82% (82) | 62% (62) |
| verbosity_score | 88% (88) | 88% (88) | 90% (90) | 85% (85) | 88% (88) |
| outcome | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) |
| indeterminate | 0/3 | 0/3 | 0/3 | 0/3 | 0/3 |

#### build-small (home-grown)

| KPI | baseline | openspec | superpowers | ni 2.6.0 | mattpocock |
|---|---|---|---|---|---|
| tokens_total | 100% (2 431 tok) | 54% (4 519 tok) | 74% (3 282 tok) | 57% (4 244 tok) | 95% (2 556 tok) |
| cost_usd | 100% ($0.0749) | 40% ($0.1883) | 64% ($0.1163) | 49% ($0.1521) | 36% ($0.2085) |
| duration_s | 100% (17.2 s) | 42% (40.5 s) | 71% (24.3 s) | 46% (37.4 s) | 49% (35.4 s) |
| turns | 100% (6) | 50% (12) | 75% (8) | 46% (13) | 43% (14) |
| user_turns | 100% (0) | 100% (0) | 100% (0) | 100% (0) | 100% (0) |
| human_readability | 72% (72) | 78% (78) | 80% (80) | 85% (85) | 72% (72) |
| agent_executability | 50% (50) | 55% (55) | 78% (78) | 85% (85) | 55% (55) |
| verbosity_score | 85% (85) | 72% (72) | 85% (85) | 85% (85) | 72% (72) |
| outcome | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) |
| indeterminate | 0/3 | 0/3 | 0/3 | 0/3 | 0/3 |

#### ported-debug (superpowers-evals)

| KPI | baseline | openspec | superpowers | ni 2.6.0 | mattpocock |
|---|---|---|---|---|---|
| tokens_total | 98% (701 tok) | 100% (685 tok) | 64% (1 068 tok) | 57% (1 199 tok) | 65% (1 056 tok) |
| cost_usd | 98% ($0.0361) | 100% ($0.0355) | 46% ($0.0773) | 46% ($0.0775) | 52% ($0.0686) |
| duration_s | 92% (7.7 s) | 100% (7.1 s) | 66% (10.7 s) | 56% (12.7 s) | 55% (13.0 s) |
| turns | 100% (3) | 100% (3) | 50% (6) | 50% (6) | 75% (4) |
| user_turns | 100% (0) | 100% (0) | 100% (0) | 100% (0) | 100% (0) |
| human_readability | 78% (78) | 82% (82) | 85% (85) | 90% (90) | 82% (82) |
| agent_executability | 45% (45) | 55% (55) | 62% (62) | 82% (82) | 62% (62) |
| verbosity_score | 88% (88) | 90% (90) | 90% (90) | 88% (88) | 88% (88) |
| outcome | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) |
| indeterminate | 0/3 | 0/3 | 0/3 | 0/3 | 0/3 |

#### ported-build (superpowers-evals)

| KPI | baseline | openspec | superpowers | ni 2.6.0 | mattpocock |
|---|---|---|---|---|---|
| tokens_total | 100% (1 822 tok) | 40% (4 526 tok) | 54% (3 361 tok) | 39% (4 652 tok) | 42% (4 341 tok) |
| cost_usd | 100% ($0.0579) | 35% ($0.1647) | 51% ($0.1129) | 35% ($0.1650) | 29% ($0.2002) |
| duration_s | 100% (13.9 s) | 33% (42.4 s) | 52% (26.6 s) | 26% (52.8 s) | 27% (51.4 s) |
| turns | 100% (5) | 50% (10) | 50% (10) | 33% (15) | 33% (15) |
| user_turns | 100% (0) | 100% (0) | 100% (0) | 100% (0) | 100% (0) |
| human_readability | 62% (62) | 62% (62) | 72% (72) | 82% (82) | 62% (62) |
| agent_executability | 35% (35) | 45% (45) | 55% (55) | 82% (82) | 68% (68) |
| verbosity_score | 85% (85) | 78% (78) | 82% (82) | 85% (85) | 80% (80) |
| outcome | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) | 100% (3/3) |
| indeterminate | 0/3 | 0/3 | 0/3 | 0/3 | 0/3 |
