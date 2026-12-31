---
layout: post
title: "Launch Agents for My AI Agents"
date: 2026-11-25
tags: [ai, osx, open-source]
---

I got 691 email notifications from [Renovate](https://docs.renovatebot.com/) and 740 from [Dependabot](https://github.com/dependabot) in 2026. Dependabot is great as it automatically PRs dependency updates for you, but it quickly gets too noisy and needs constant rebases. Renovate improves upon Dependabot by letting you group many dependency upgrades into a single PR. At some scale, the amount of attention these notifications require all day long is just too much, and I am not quite ready to roll out [auto-merge of Dependabot PRs](https://docs.github.com/en/code-security/tutorials/secure-your-dependencies/automate-dependabot-with-actions). I wanted to group the work in ways that I can adjust and control across the hundreds of repos I'm involved with.

My fix is boring. I use the macOS scheduler, `launchd`, and a LaunchAgent to run a [dependency update skill](https://github.com/dblock/dotfiles/blob/master/agents/skills/update-dependencies/SKILL.md) every Saturday. Claude Code sweeps every project I'm actively working on and opens one PR per project with all the minor and patch updates already tested, stacks PRs on top for the major upgrades it can manage, and lists the rest.

### Implementation Details

A LaunchAgent is a plist with a label, a command, a schedule, and where to send output. I keep mine in [my dotfiles](https://github.com/dblock/dotfiles/tree/master/scripts/osx/LaunchAgents), next to the instructions and skills I share between [Copilot and Claude](/2026/11/22/teaching-my-copilot-and-claude-children-to-share.html). This one runs every Saturday at 3:00, through a login shell, so that `rvm`, `nvm`, and `claude` are on the `PATH`.

```xml
<key>Label</key>
<string>com.dblock.update-dependencies</string>
<key>ProgramArguments</key>
<array>
  <string>/bin/bash</string>
  <string>-l</string>
  <string>/Users/dblock/source/dotfiles/scripts/osx/update-dependencies.sh</string>
</array>
<key>StartCalendarInterval</key>
<dict>
  <key>Weekday</key>
  <integer>6</integer>
  <key>Hour</key>
  <integer>3</integer>
  <key>Minute</key>
  <integer>0</integer>
</dict>
```

The plist runs [update-dependencies.sh](https://github.com/dblock/dotfiles/blob/master/scripts/osx/update-dependencies.sh), which runs the skill with Claude Code in headless mode and saves its report.

```bash
caffeinate -i claude -p "/update-dependencies Unattended scheduled run: nobody can answer questions. ..." \
  --model sonnet --max-budget-usd 50 --permission-mode auto --permission-prompts none --output-format json > "$json"
```

Nothing about this worked on the first try.

- I started with every other Saturday, but `launchd` can't express "every other week", so the script exited on odd weeks. My first version used ISO week numbers, which would have gone three weeks without a sweep at New Year, because both week 53 and week 1 are odd. After the first sweep covered only a fraction of the projects, I dropped the skip and the job now runs every Saturday.
- A headless `claude -p` [waits for background subagents](https://code.claude.com/docs/en/headless) for only 10 idle minutes by default. A sweep starts one agent per project and takes hours, so the script raises `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` to 8 hours.
- The docs reserve `bypassPermissions` for [isolated containers and VMs](https://code.claude.com/docs/en/permission-modes). Auto mode with `--permission-prompts none` approves routine actions with a classifier and denies the rest instead of waiting for me to click something at 3:00.
- The first dry run died in `cd`, because my login shell loads `gvm`, which redefines `cd`, and it crashes under `set -u`. The script now calls `builtin cd`.
- It also left a lock directory behind, which would have blocked every future run. The lock now records a process ID and clears itself when that process is gone.

Linking a plist into `~/Library/LaunchAgents` does nothing until it's loaded with `launchctl bootstrap`, and a sleeping Mac runs nothing at all. So I wrote [schedule.sh](https://github.com/dblock/dotfiles/blob/master/scripts/osx/schedule.sh) for the day my Mac implodes. It installs the tools the jobs need with Homebrew, links and loads every LaunchAgent in my dotfiles, and schedules a wake.

```bash
for plist in "$dir"/LaunchAgents/*.plist; do
  label="$(/usr/libexec/PlistBuddy -c 'Print :Label' "$plist")"
  link="$agents_dir/$(basename "$plist")"
  ln -sfn "$plist" "$link"
  launchctl bootout "$domain/$label" 2>/dev/null || true
  launchctl bootstrap "$domain" "$link"
done

sudo pmset repeat wakeorpoweron MTWRFSU 04:55:00
```

It turns out that macOS keeps exactly one repeating wake schedule, and `pmset repeat` replaces whatever was there. Other jobs need a daily wake, so the Mac wakes at 4:55 every day, and `launchd` runs a 3:00 sweep that the Mac slept through as soon as it wakes up.

A wake only gets a job started. macOS goes back to sleep a few minutes later, even with a job running, and one night it dozed off for seven minutes in the middle of my MongoDB backup, which lost its database connection. The jobs that need to stay awake run under `caffeinate -i`, which holds off sleep until they exit.

When a sweep fails, I want to know. I tried [terminal-notifier](https://github.com/julienXX/terminal-notifier), which can open the report when you click a notification, but on macOS 26 the Homebrew build is ad-hoc signed and never gets permission to post notifications. A failed sweep now shows a plain `osascript` alert instead. It stays on screen until I dismiss it, and its **Open** button opens the report.

### Project Management

Deciding what "every project I'm actively working on" means took a few rounds. The skill looks at every repository I can push to, whether it's mine, an organization's, or someone else's where I'm a collaborator, and skips forks and archived ones. A project is active when its default branch has a commit that wasn't made by a bot in the last 3 months, because bots pushing their own branches would make everything look active. Projects untouched for 3 to 12 months are listed in the report for me to pick from, and older ones are skipped. A [projects.yml](https://github.com/dblock/dotfiles/blob/master/agents/skills/update-dependencies/projects.yml) in my dotfiles includes what discovery misses, such as [create-a-github-issue](https://github.com/dblock/create-a-github-issue), a fork that I maintain as a project of its own, and excludes organizations and repositories I don't want swept, such as everything in `opensearch-project`, which I no longer work on. My dotfiles are public, so private repositories go into an untracked `projects.local.yml` next to it.

### The First Sweep

A dry run with `update-dependencies.sh --dry-run` discovers projects, locates their checkouts, and changes nothing. It took 3 minutes, and this is the top of its report.

```text
## Discovery

- Sources: 330 writable repositories (not archived, not forks), plus 16 App Platform apps
  backed by 16 repositories, plus the one include-list entry, `dblock/create-a-github-issue`.
  That entry is a fork, but it's included explicitly.
- Excluded: 9 writable `opensearch-project/*` repositories, matched by the `exclude` list.
- Counts:
  - Active: 125.
  - Dormant: 11. Normally I'd ask which of these to sweep.
  - Inactive: 195.
- Activity rule: a project's age is its newest default-branch commit not made by a bot,
  counted from today (2026-11-25). "Active" means a commit since 2026-08-25. "Inactive"
  means none since 2025-11-25.

## Active Projects and Checkouts

118 of the 125 have a checkout ...
```

The first real sweep ran on December 5, and it did not go as planned.

### December 5

It ran for 52 minutes, spawned 80 subagents, hit my 5h token limit and failed half the jobs because of concurrency. It also used the most expensive model with a 1M-token context window.

Anthropic had just [gifted me](https://x.com/dblockdotorg/status/2128997608396144903) a free Claude Ultra for 6 months via the [Claude for OSS](https://claude.com/contact-sales/claude-for-oss) program, so I was defaulting to Fable 5.2.

I made four changes to [update-dependencies.sh](https://github.com/dblock/dotfiles/blob/master/scripts/osx/update-dependencies.sh).

- `--model sonnet` runs the sweep on a cheaper model.
- `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` holds the context to 200K.
- The prompt asks for at most 4 subagents at a time and at most 10 projects per run, most recently active first, with the rest listed as deferred.
- `--max-budget-usd 50` stops the run at an estimated $50.

### December 12

The second sweep took 72 minutes and succeeded, stopping at the 10-project cap. Of the 10 projects it swept, 7 had something to update, and each got a PR (e.g. [dblock/frontrun-rb](https://github.com/dblock/frontrun-rb/pull/20)). I merged five of those by hand and added a `merge` list to [projects.yml](https://github.com/dblock/dotfiles/blob/master/agents/skills/update-dependencies/projects.yml) next to `include` and `exclude`. When a project is on it, the skill merges the base PR, the one with the minor and patch updates, as soon as its checks are green. Stacked major upgrades are never merged, and neither is anything in a project that is not on the list.

```yaml
merge:
  - dblock/frontrun-rb
  - dblock/frontrun-js
  - slack-ruby/slack-api-ref
  - jenkinsci/ansicolor-plugin
```

The skill waits for the checks of the head it pushed, since `gh pr checks --watch` can return the results of an earlier head right after a push. At least one check has to have run, and every check has to be successful, skipped, or neutral. A failed, canceled, pending, or missing check means the PR stays open. Then it runs `gh pr merge --rebase --match-head-commit`, which refuses to merge if the branch moved. It never uses `--admin`, so a branch protection or a required review stops it, and it tells me.

The apps on DigitalOcean deploy on every push, so merging one of those PRs ships it. After a merge the skill finds the deployment and checks that it went `ACTIVE`.

The sweep hit its 10-project cap, so I raised it to 25 projects and doubled the budget to $100.

Let's see what happens next Saturday.

### December 19

The third sweep took 12 minutes, cost $1.16, exited with a success status, and did nothing. The 1Password SSH agent refused to sign anything at 3:00 in the morning, so Claude couldn't fetch from GitHub, gave up after 6 projects, and wrote me a polite report about it.

The script now runs `ssh -T git@github.com` first, and when that fails, [github-ssh-fallback](https://github.com/dblock/dotfiles/blob/master/bash/bin/github-ssh-fallback) makes git use HTTPS with the `gh` login for that run.

The success status was the bigger problem, because Claude exits with 0 when it reports that it couldn't do the work. The sweep now appends a line for each project to a `history.tsv` with its result, one of `updated`, `current`, `failed`, or `blocked`, and the script shows the alert when no project was updated or current.

The history also fixed the order. Starting with the most recently active projects meant that the same 25 would get swept every week, and the other 129 never. The sweep now starts with the projects that have waited the longest.

### December 26

The fourth sweep went through all 25 projects in 59 minutes for $11.20. It updated 18, found nothing to do in 6, got blocked on 1, and merged 5 PRs by itself, 4 of which deployed. It ran into a few problems:

- Two PRs were in temporary private forks that GitHub creates for security advisories. They don't run CI, and GitHub's API doesn't mark them as forks. The skill now recognizes them by name and stays out.
- Two PRs upgraded development tools to versions that don't work with the oldest Ruby that project tests with. The skill now checks that before it creates a branch.
- The sweep skipped 36 projects because their local checkouts had uncommitted changes.
- One PR, [dblock/bored-ci#211](https://github.com/dblock/bored-ci/pull/211), moved [npm-package-release](https://github.com/dblock/npm-package-release), which I wrote, from 0.6.0 to 0.8.0. Tests and lint passed, because neither makes a release. The next release [failed](https://github.com/dblock/bored-ci/actions/runs/51968480546) on a renamed flag, since the workflow still called the 0.6.0 one, and then on a new 2-minute limit that killed the tests. Both were in the [upgrading guide](https://github.com/dblock/npm-package-release/blob/master/UPGRADING.md), which nobody read. The skill now reads the release notes, changelog, and upgrading guide of every major version in between, moves a tool's workflow with its package, and tries release tooling with a dry run.

At least 11 of those 36 were the sweep's own doing. When it hit my token limit on December 5, it left half-finished updates behind in one checkout after another. A small script, [checkout.sh](https://github.com/dblock/dotfiles/blob/master/agents/skills/update-dependencies/checkout.sh), now cleans up. The sweep records every checkout that was clean when it started, and when it's done, the script saves anything unfinished as a patch and switches back to the default branch.

```bash
checkout.sh start ~/source/slack-gamebot master
checkout.sh finish ~/source/slack-gamebot
```

An agent that ran out of tokens can't clean up after itself, so [update-dependencies.sh](https://github.com/dblock/dotfiles/blob/master/scripts/osx/update-dependencies.sh) also runs `checkout.sh finish --all` after Claude exits. Projects skipped for uncommitted changes two sweeps in a row are now listed in the report as stuck.

I also added 5 more projects to the `merge` list. There's now a second sweep on Sundays that [speeds up slow CI](/2026/12/25/sweeping-weekly-for-slow-github-actions-ci.html).
