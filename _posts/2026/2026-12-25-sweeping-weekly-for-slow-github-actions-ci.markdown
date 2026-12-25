---
layout: post
title: Sweeping Weekly for Slow GitHub Actions CI
date: 2026-12-25
tags: [ai, github-actions, testing, osx]
---
Every weekend a [LaunchAgent updates dependencies](/2026/11/25/launch-agents-for-my-ai-agents.html) and (this is new) another one [improves CI](https://github.com/dblock/dotfiles/blob/master/agents/skills/improve-ci/SKILL.md) across a couple hundred projects I am involved in while I sleep. The new one runs on Sundays, finds what a pull request waits on, and opens PRs that shorten the wait.

I picked Sunday because my weekly token limit resets a day later and because I do open-source work on the weekend. Whatever I haven't used by then is gone, so this is free labor.

### Sweep

The sweep has two stages.

In the first stage an agent reads the workflows of one project and the last 5 successful pull request runs, finds the job that ends last, downloads its logs, and names the cause of the slowness. The example we don't want is _"The test step is slow"_ and the example we want is _"The coverage tool is compiled from source on every run"_. Each project gets one of three verdicts: _improve_, _leave alone_, or _needs you_.

The second stage ranks the _improve_ verdicts by minutes saved, times pull request runs in the last 30 days, times confidence. It takes the top 10 and opens stacked PRs, one change in each.

### Skill

Agents love to be helpful, so most of the skill is a list of reasons to do nothing.

1. Only the wait counts, from the push to the end of the last check. Making a job faster when another one ends later saves nobody any time.
2. The stack of PRs must cut the wait by at least 1 minute and 20%.
3. A change that adds a gem, a library or a test runner must cut it by at least 1 minute and 40% by itself, because I'm the one who will be updating that dependency forever. On Saturdays.
4. It can't add infrastructure, only suggest it, and only when the wait is over 10 minutes, simpler things didn't work, and it should cut the wait in half.
5. It can't drop a test, a platform or a runtime version, weaken a required check, use paid runners, or merge anything.

The fourth rule disqualifies my own project. I wrote [bored-ci](/2026/12/04/work-stealing-on-github-actions-without-a-database.html), which hands out tests to workers from a queue, and I like it very much. I tried it on a fork of Next.js, where it took the unit tests from 5m33s to 4m46s, or 14%. On a fork of Backstage it took 20m53s with 4 workers, and 4 plain shards took 12m29s. 14% is a good improvement, but it doesn't justify the additional complexity, and plain shards were faster on Backstage.

### Playbook

The skill comes with a [playbook](https://github.com/dblock/dotfiles/blob/master/agents/skills/improve-ci/playbook.md) of 20 changes, collected mostly from pull requests in other people's projects. Each entry has a symptom to look for in the logs, the change, the evidence, and when it does not work.

The evidence is labeled as measured in CI, measured on somebody's laptop, or unproven. Four entries are still unproven, including canceling old runs when a new commit is pushed, which everybody recommends and for which I couldn't find a single before and after time.

A second file lists the [sources I rejected](https://github.com/dblock/dotfiles/blob/master/agents/skills/improve-ci/rejected-sources.md) and why, such as "good numbers, but on a paid 16-CPU runner".

### First Try

I tried it on [Azure/double](https://github.com/Azure/double), a large Rust workspace. The slowest job took 585 seconds in [one run](https://github.com/Azure/double/actions/runs/51809014352) and 711 in [another](https://github.com/Azure/double/actions/runs/51806539375). Claude opened four PRs.

| PR                                               | Change                                             | Before    | After    |
| ---                                              | ---                                                | ---       | ---      |
| [#887](https://github.com/Azure/double/pull/887) | Run the factory's tests in their own job.          | 585-711s  | 279-303s |
| [#888](https://github.com/Azure/double/pull/888) | Optimize a slow dependency in development builds.  | 54s       | 37s      |
| [#889](https://github.com/Azure/double/pull/889) | Download `cargo-llvm-cov` instead of compiling it. | about 70s | 13s      |
| [#890](https://github.com/Azure/double/pull/890) | Run two sets of coverage tests side by side.       | 579s      | 277-329s |

![Average job times in Azure/double before and after three PRs. The slowest job went from 648 to 463 seconds.](/images/posts/2026/2026-12-25-sweeping-weekly-for-slow-github-actions-ci/azure-double-ci-times.png)

The times in the table are for the job or the step that each PR changes, and the coverage job in the last row also includes the savings from #889. I kept three of the four, and with those the slowest job took [445, 448 and 496 seconds](https://github.com/Azure/double/actions/runs/51825884764), about 29% less on average. That's 3 minutes back on every push. The factory tests in their new job are now one of the two slowest things in the build, and the other one is a formal proof that none of these PRs touch.

None of these are clever. My favorite is #887, which splits the tests in two with one pattern and its opposite, so that a package added next year can't fall between the two jobs.

```bash
cargo test --workspace --exclude 'factory-*' --locked
cargo test --package 'factory-*' --locked
```

The skill is [improve-ci](https://github.com/dblock/dotfiles/tree/master/agents/skills/improve-ci) in my dotfiles.
