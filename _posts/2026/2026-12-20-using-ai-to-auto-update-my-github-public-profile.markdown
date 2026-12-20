---
layout: post
title: Using AI to Auto Update My GitHub Public Profile
date: 2026-12-20
tags: [ai, osx, open-source]
---
My [public GitHub profile](https://github.com/dblock) lists more than 150 repositories I build or maintain, with their stars, their contributors and a banner of the last year of contributions. I challenged myself to update it weekly. The hardest (and most important) part was to draw the real contribution graph with cartoon crocodiles that peek over the edge and eat the squares.

<img alt="6,964 contributions in the last year, 49,270 stars." src="/images/posts/2026/2026-12-20-using-ai-to-auto-update-my-github-public-profile/banner-light.svg">

This is implemented in [`scripts/banner.py`](https://github.com/dblock/dblock/blob/master/scripts/banner.py).

1. GitHub strips JavaScript from READMEs, so the animation can't be scripted. The script plans the whole 20 second loop ahead of time and bakes it into CSS keyframes inside an SVG. Five crocodiles take turns. Each one peeks over the bottom edge of the graph's box with its hands on it, sways, breathes, glances around, and sometimes winks. Then it crouches, lunges with its jaws open and drooling, eats the squares in its mouth, chews and ducks back out. The squares stay eaten until the loop starts over.
2. The squares come from the same data as GitHub's own graph, `gh api graphql` with `contributionsCollection { contributionCalendar }`, so the image is always my last year, and the star total is the one from the README.
3. The labels are SVG text in GitHub's font stack, sizes and colors, so they render in the viewer's system font, like the README around the image. Their positions come from laying them out in Google Chrome with that same stack, which is why it needs Chrome on macOS.
4. It generates a light and a dark image, `--theme light` and `--theme dark`, and the README picks one with a `<picture>` element and `prefers-color-scheme`.
5. Viewers who prefer reduced motion get a still image.

The random part, which crocodile goes when and who winks, comes from a seed, so I can regenerate the same loop or try another one with `--seed`.

```bash
python3 -I scripts/banner.py --theme light --out assets/banner-light.svg
```

Next, a profile page has three kinds of facts: star and contributor counts, whether to include a project on the page, and the project description. These are updated with [`scripts/profile.py`](https://github.com/dblock/dblock/blob/master/scripts/profile.py), which fetches my repositories, my yearly contributions and the contributor ranks from the GitHub API, caches them in `data/github.json` and rewrites the counts in the README. Past years are cached forever, so a run only fetches the current year again, and anything older than a day.

```bash
python3 -I scripts/profile.py
```

This produces the following report.

```
Qualify but not listed (add to README.md or exclude in projects.json):
  dblock/frontrun-rb (5 stars, pushed 2026-12-12, owned) - Run the tests most likely to fail first...
  dblock/frontrun-lage-poc (0 stars, pushed 2026-12-10, owned) - POC: run frontrun inside lage...
```

When that report isn't empty, the weekly job runs Claude Code unattended, in auto permission mode, with a prompt. Claude follows the [`AGENTS.md`](https://github.com/dblock/dblock/blob/master/AGENTS.md), in the repository, which holds the content rules: never mention one particular repository, leave out demos, samples and hackathon projects, put the newest projects first in their group, use one line per entry. For each project on the report, Claude either adds a line to the right group or adds the project to `projects.json` with a reason it was excluded. It reruns the script until the report is empty.

```json
"dblock/frontrun-lage-poc": "Demo, sample or walkthrough."
```

I like that the exclusions are written down with a reason. The next time that repository qualifies, the script already knows what I decided, and so does the next agent.

The scheduler is a macOS LaunchAgent, the same trick I wrote about in [Launch Agents for My AI Agents](/2026/11/25/launch-agents-for-my-ai-agents.html). Sundays at 4:30 it runs [`update-profile.sh`](https://github.com/dblock/dotfiles/blob/master/scripts/osx/update-profile.sh) from my dotfiles which calls [`update-profile-changes.py`](https://github.com/dblock/dotfiles/blob/master/scripts/osx/update-profile-changes.py).

The script is a list of things that must be true before it lets anything be pushed.

1. The checkout is on `master`, clean, and fast-forwards to `origin`.
2. `scripts/profile.py --offline --check` passes, after Claude, if Claude ran.
3. Only `README.md`, `projects.json`, `data` and `assets` changed. Anything else and it refuses to commit.
4. The commit message is generated from the diff, and carries a `Co-Authored-By: Claude` trailer when Claude ran.
5. The commit is an ordinary signed commit, pushed as a fast-forward.

When something fails, macOS shows an alert with a button that opens the log. I'd rather get an alert than a quietly wrong profile.

Most of this is not AI, consistent with my usual approach of extracting deterministic behavior into tools. It's a cache, a report and a `--check` flag. The AI part is one prompt, a policy file and a rule that it can't commit, and it works because the script decides when it's needed, verifies what it did and publishes the result.

The how-it-works notes live in the profile repo itself, see [`DESIGN.md`](https://github.com/dblock/dblock/blob/master/DESIGN.md).
