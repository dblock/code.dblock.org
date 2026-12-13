---
layout: post
title: Eating the Backlog of a 15-Year-Old Jenkins Plugin
date: 2026-12-12
tags: [ai, open-source, jenkins, java, testing]
---

In September 2011 I installed [Jenkins](https://www.jenkins.io/) for the very first time, and a couple of days later [published my first plugin](https://code.dblock.org/2011/09/07/implementing-my-first-jenkins-plugin-ansicolor.html), [AnsiColor](https://github.com/jenkinsci/ansicolor-plugin), which colorizes ANSI output. The first commit is called _"Initial layout inspired from TimeStamper"_. Fifteen years later it has 555 commits from 35 contributors, [46,733 reported installations](https://plugins.jenkins.io/ansicolor/) as of February 2026, and a backlog of bugs, mostly around interactions with the said TimeStamper.

This is what it does. Inside an `ansiColor` block, the Jenkins console shows the colors that the build wrote, instead of raw escape codes.

![The Jenkins console of a Pipeline build with colored Maven test output from an ansiColor block: blue INFO, yellow WARNING and bold green test results](/images/posts/2026/2026-12-12-eating-the-backlog-of-a-15-year-old-jenkins-plugin/ansicolor-console.png)

On the morning of December 11, `jenkins-infra-bot` imported 37 issues into the repository. They came from JIRA, where the [Jenkins project](https://www.jenkins.io/) used to track plugin issues, and they kept their original dates. The oldest, [JENKINS-11518, "Color output"](https://github.com/jenkinsci/ansicolor-plugin/issues/385), was filed on October 27, 2011, about eight weeks after the repository was created. The newest, [JENKINS-76248](https://github.com/jenkinsci/ansicolor-plugin/issues/421), is from this fall. Twenty-three of the 37 had already been resolved in JIRA. The other 14 landed on top of 19 issues that were already open on GitHub, so I started the day with 33 open issues, the oldest from 2011. I was personally to allergic to looking at JIRA issues so this all was news to me.

Claude and I [ate the backlog](https://code.dblock.org/2026/10/15/ai-wants-to-eat-your-project-backlog.html) in a day.

I told Claude to pick an issue, reproduce it against the current release, require a real test, close it if it is already fixed, fix it if it is not. It went in order and kept going until the list ran out of issues that it could do something about.

By the end of the day it had closed [31 of the 33 issues](https://github.com/jenkinsci/ansicolor-plugin/issues?q=is%3Aissue+is%3Aclosed+closed%3A%3E%3D2026-12-11) and I helped it merge [12 PRs](https://github.com/jenkinsci/ansicolor-plugin/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-11). Many of the closed issues had been fixed by something that happened in the last 15 years, and the work was proving that with a test and saying so. A few were real bugs.

### Integration Tests

Most of the bugs on that list share one trait: they only happen when another plugin is installed. Line Numbers wraps every line in a paragraph, Timestamper adds a timestamp, logstash buffers lines, and the colors break at the seams. The unit tests of the plugin run in one JVM with fake or minimal plugins, so they passed for every fix that went on to break something else. [Issue #286](https://github.com/jenkinsci/ansicolor-plugin/issues/286) is a good example. It did not reproduce with the versions in the report, and then it did once I added Line Numbers, which the reporter's own screenshots had been showing all along.

So Claude built [integration tests](https://github.com/jenkinsci/ansicolor-plugin/pull/432), something I never had the energy to work on. It is a separate Maven project that starts a real Jenkins in a container with the real plugins, runs a job, opens the console in a real Chromium, and checks what a person would see: the lines are colored, there are no raw escape codes, no empty timestamped rows, and each line is on its own line. It is JUnit, Testcontainers and Playwright for Java.

It is easy to add a scenario. It has a name, the plugins, a pipeline and the checks. This is the whole scenario for the Line Numbers bug:

```java
Scenario.named("line-numbers")
    .issue("251")
    .plugins("linenumbers")
    .pipeline(step(TWO_LINES + TWO_LINES))
    .checks(
        colored("PASSED", GREEN),
        oneMarkerPerLine("test_"),
        noRawEscapes()
    ),
```

The harness does the rest. It builds the Jenkins image, starts it, creates the job, waits for the build, loads the console, runs the checks, and saves a screenshot, the console HTML and the Jenkins log. To run one, build the plugin and name the scenario.

```sh
mvn package -DskipTests
mvn --file integration/pom.xml verify \
    -Dhpi=$PWD/target/ansicolor.hpi \
    -Dscenario=line-numbers
```

There are 19 scenarios now, with Timestamper, Line Numbers, logstash, Pipeline Maven, Kubernetes, freestyle jobs, `sh` steps, parallel branches and failed builds.

A known bug goes in as a scenario first. Marked `xfail` with a reason, it is skipped until it passes, so the suite stays green and still knows what is broken. The scenario for parallel branches with different color maps failed on master: the branches shared the state of one annotator, and one branch got the colors of the other. That bug was not on the list. We found it by writing the test, and deleting the `xfail` line was the last step of the fix.

The scenarios run as parallel jobs in GitHub Actions. The first version of the workflow took 454 seconds. Using the Chrome that is already on the runner instead of downloading a browser in every job brought it to [194](https://github.com/jenkinsci/ansicolor-plugin/pull/436), and sharing one Jenkins image between the scenarios that need the same plugins brought it to [134](https://github.com/jenkinsci/ansicolor-plugin/pull/437), with 60 percent less total job time.

### Benchmarks

The redesign that got rid of the empty lines looks up the flow node of every line in the build log. I asked what the downsides were, and the honest answer was that nobody had measured. So the next pull request was a [benchmark](https://github.com/jenkinsci/ansicolor-plugin/pull/434), and the optimization came after it.

It builds a Pipeline of five shapes, restarts Jenkins so that the first rendering is cold, and renders the console several times. Claude's first version reloaded the jobs inside the test, which made the flow executions disappear and the colors with them, and that was a bug of the test and not of the plugin, so the benchmark restarts a real Jenkins instead. These are the warm medians in milliseconds, with 600 steps per shape.

| Shape                    | master | redesign | optimized |
| ---                      | ---    | ---      | ---       |
| no `ansiColor`           | 19     | 23       | 19        |
| one block                | 19     | 26       | 18        |
| one block per line       | 97     | 125      | 108       |
| ten nested blocks        | 17     | 25       | 17        |
| twenty parallel branches | 17     | 22       | 16        |

The redesign was 20 to 50 percent slower. The [fix](https://github.com/jenkinsci/ansicolor-plugin/pull/435) is two small changes: skip the lines that cannot be notes before converting them to HTML, and read the flow graph once for each block, since every note carries the id of its block. Four of the five shapes are back at the speed of master. One block around every line is still about 10 percent slower, and the README now says so. It is one laptop and one run, and a difference of a few milliseconds is noise, but it is a number instead of a guess.

### Screenshots

Every pull request that changes what the console or the form shows has a before and an after screenshot in its description, taken of the same job. It is a rule in the `CONTRIBUTING.md` and `AGENTS.md` of the project, so Claude follows it without being asked. A reviewer sees what changed without running anything.

It's just mind-blowing how easy it is to do this stuff with AI. 🤯

### A Rewrite

With a solid integration test suite I finally dared ask Claude to rewrite the plugin. The [redesign](https://github.com/jenkinsci/ansicolor-plugin/pull/433) finally fixed the most persistent bug and removed the empty timestamped rows that Timestamper showed after the start and the end of every `ansiColor` block.

Longtime [Jenkins](https://www.jenkins.io/) users know where this is going: somebody's plugin is sitting on a pile of imported tickets right now. You can now take care of it!
