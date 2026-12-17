---
layout: post
title: Work Stealing on GitHub Actions Without a Database
date: 2026-12-04
tags: [ruby, testing, github-actions]
---

A [blog post about work-stealing for CI](https://labs.factorialhr.com/posts/work-stealing-for-ci-specbandit) caught my attention. Instead of splitting the tests into shards before the jobs start, put every test file in one queue and let each worker take a batch, then another, until the queue is empty. A fast worker takes more batches, a slow one takes fewer, and nobody waits for the unluckiest shard. Their [specbandit](https://github.com/factorialco/specbandit) implementation keeps that queue in Redis, which every worker must be able to reach. This didn't seem possible on GitHub-hosted runners without running a database somewhere else since GitHub Actions jobs can't reach each other, runners accept no inbound connections, and a job's outputs only become visible after it ends.

Well, where there's a will, there's a way. We just need a TCP tunnel that can be shared. I packaged it into [bored-ci](https://github.com/dblock/bored-ci) - here's how it works.

![A coordinator job runs Valkey and opens a Pinggy TCP tunnel, uploads the tunnel's address as a workflow artifact, and the workers download it, connect through the tunnel with an OIDC token, and steal batches.](/images/posts/2026/2026-12-04-work-stealing-on-github-actions-without-a-database/how-it-works.png)

A first job of the workflow starts [Valkey](https://valkey.io) in a container and exposes it through a free [Pinggy](https://pinggy.io) TCP tunnel. It uploads the tunnel's address as a workflow artifact, and the worker jobs download it, prove with a GitHub OIDC token that they belong to the same run, and steal work until the queue is empty. The queue lives exactly as long as the workflow, and there's nothing to host or pay for.

A public tunnel needs care, since anyone who finds its address could mark tests as passed. A gate in front of Valkey lets in only the jobs of the run, and the traffic is encrypted with TLS 1.3 and a certificate that the coordinator makes for the run, which the workers trust and nothing else. The tunnel carries ciphertext that it can neither read nor change. The tunnel and the gate are a separate library now, [actions-tunnel](https://github.com/dblock/actions-tunnel), which I wrote about in [Sharing a Database (or Two) Between GitHub Actions Job Runs](/2026/12/13/sharing-a-database-between-github-actions-job-runs.html).

There is also a way with no tunnel at all. With `tunnel: artifacts`, the workers send their calls to the queue as the run's artifacts, which only the jobs of the run can upload, and the coordinator answers the same way. There is no gate, key or certificate to set up, the jobs need no `id-token` permission, and it works in pull requests from forks. A call that waits for an answer takes a few seconds, not a fraction of one, so it suits files that take seconds, not tests that take milliseconds. See the [documentation](https://github.com/dblock/bored-ci/blob/main/docs/tunnels/artifacts.md).

### Demo

I made a [demo suite](https://github.com/dblock/ci-queue-actions-demo) of 60 tests that take 180 seconds, half of it in one slow file, and ran it six ways. bored-ci on three workers finished the workflow in 1m24s, against 3m18s in one job and 2m53s on three shards of [`parallel_tests-ci`](/2026/11/19/automatic-rspec-sharding-on-github-actions.html).

![Workflow wall time for the demo's 60 tests, one run each: 198s in one job, 173s with parallel_tests-ci on 3 shards, 141s with specbandit on 3 workers, 100s with ci-queue on 3 workers, 98s with ci-queue and an external Redis server, and 84s with bored-ci on 3 workers.](/images/posts/2026/2026-12-04-work-stealing-on-github-actions-without-a-database/demo.png)

| Workflow                                                                                                                                                                               | Wall Time |
| ---                                                                                                                                                                                    | ---       |
| [One job](https://github.com/dblock/ci-queue-actions-demo/actions/runs/47541417653)                                                                                                    | 3m18s     |
| [parallel_tests-ci](https://github.com/dblock/ci-queue-actions-demo/actions/runs/47541416831), 3 shards                                                                                | 2m53s     |
| [specbandit](https://github.com/dblock/ci-queue-actions-demo/actions/runs/47558625123), 3 workers                                                                                      | 2m21s     |
| [ci-queue](https://github.com/dblock/ci-queue-actions-demo/actions/runs/47541400827) with an [experimental queue for Actions](https://github.com/Shopify/ci-queue/pull/444), 3 workers | 1m40s     |
| [ci-queue](https://github.com/dblock/ci-queue-actions-demo/actions/runs/47556998346) with an external Redis server, 3 workers                                                          | 1m38s     |
| [bored-ci](https://github.com/dblock/ci-queue-actions-demo/actions/runs/47555074193), 3 workers                                                                                        | 1m24s     |

Each workflow ran once, so a few seconds either way mean nothing. Three shards barely beat one job, because the shard that gets the slow file runs it alone while the other two sit idle. specbandit steals files, so the worker that takes the slow file still runs it alone, but the other two empty the rest of the queue meanwhile. ci-queue and bored-ci queue single tests instead of files, so three workers share the slow file.

Neither specbandit nor ci-queue can reach a Redis server from a GitHub-hosted runner on their own, so both runs borrow the same trick: a job hosts Valkey behind the tunnel, and the workers find it through an artifact. Their workers waited 11 to 17 seconds for it, and with a Redis server that is always there ci-queue would finish in about 1m21s and specbandit in about 1m58s. That wait is what not running a database costs.

### A Real Project

The demo is mine, so here is a project that isn't. [duel-ruby](https://github.com/sferik/duel-ruby) compares a pull request's performance with the main branch's, and its tests run on CRuby and JRuby, on Linux, macOS, and Windows. JRuby on Windows set how long a pull request waited, at 15 minutes. I opened [a pull request](https://github.com/sferik/duel-ruby/pull/21) that runs each build's tests from a bored-ci queue, with more runners for the slow builds, and its maintainer asked for numbers before deciding. I ran the old workflow, the tunnel, and artifacts three times each, one after the other, and the [numbers](https://github.com/sferik/duel-ruby/pull/21#issuecomment-7796544078) were: 1,033 seconds for the slowest build on the old workflow, 603 through the tunnel, and 559 through artifacts. GitHub had no macOS runners to give me that day, so those runs leave macOS out. The tunnel was a little faster on the short builds, and it needs a tunnel service and the `id-token` permission, so the maintainer chose artifacts and merged it.

Here are single runs on the default branch, [before](https://github.com/sferik/duel-ruby/actions/runs/49584411329) and [after](https://github.com/sferik/duel-ruby/actions/runs/50128065240), with macOS this time:

| Build                 | Before | After   | Change |
| ---                   | ---:   | ---:    | ---:   |
| JRuby 10.0 on Windows | 903s   | 683s    | -24%   |
| JRuby 10.1 on Windows | 831s   | 560s    | -33%   |
| JRuby 10.0 on Linux   | 820s   | 558s    | -32%   |
| JRuby 10.1 on Linux   | 790s   | 459s    | -42%   |
| JRuby 10.1 on macOS   | 777s   | 508s    | -35%   |
| JRuby 10.0 on macOS   | 741s   | 562s    | -24%   |
| Ruby 4.0 on macOS     | 488s   | 374s    | -23%   |
| Ruby 4.0 on Linux     | 434s   | 290s    | -33%   |
| Ruby 4.0 on Windows   | 597s   | 601s    | +1%    |
| **Slowest build**     | 903s   | 683s    | -24%   |
| **Runner time**       | 8,921s | 11,417s | +28%   |

The slowest build is 24% shorter, and the whole workflow went from 903 seconds to 696. The jobs use 28% more runner time, because 22 workers replace 13 jobs. Ruby 4.0 on Windows, which already ran its files in three processes, didn't change, and the coverage job, which needs one process, went from 504 seconds to 545. Each number is a single run, so a few seconds either way mean nothing.

### How to Use It

Add a coordinator job and a matrix of workers to `.github/workflows/test.yml`:

```yaml
name: Test
on: [push, pull_request]

permissions:
  contents: read
  id-token: write

jobs:
  coordinator:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: ruby/setup-ruby@v1
        with:
          bundler-cache: true
      - uses: dblock/bored-ci/coordinator@30076fa1a7325b656c387360f27fc18bd5057813 # v0.7.0
        with:
          list: tests

  worker:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        worker: [1, 2, 3]
    steps:
      - uses: actions/checkout@v7
      - uses: ruby/setup-ruby@v1
        with:
          bundler-cache: true
      - uses: dblock/bored-ci/worker@30076fa1a7325b656c387360f27fc18bd5057813 # v0.7.0
        with:
          serve: rspec
```

The actions are pinned to the commit of a release, with its version in a comment, since a moving tag could change what a job that can mark tests as passed runs. Here `list: tests` queues every RSpec example on its own, so the workers share the examples of a slow file, and `serve: rspec` loads the app once in each worker and runs every batch in that process. To queue whole files instead use `list: files`, which needs no Ruby in the coordinator, and to start a new process for each batch use `run: rspec`. Both also take any command of your own, such as `find spec -name '*_spec.rb'` and `bundle exec rspec`.

### What It Does

- `list: tests` works for RSpec, Minitest, pytest, and Cargo, and `serve` for RSpec, Minitest, Jest, and Vitest.
- Batches shrink as the queue empties so the workers finish together, or, with `batch: time`, are sized by how long each file took before.
- Timings are saved in the Actions cache, and later runs restore those of their branch, then of the pull request's base, then of the default branch, and put the slowest files first.
- Failed tests can be [retried](https://github.com/dblock/bored-ci/blob/main/docs/failures.md) one at a time, and those that then pass are reported as flaky.
- The tasks of a worker that dies go back to the queue, and a worker exits as soon as the queue is empty rather than waiting for the slowest one.
- Your own machine can join a run in progress as a [local worker](https://github.com/dblock/bored-ci/blob/main/docs/local-workers.md) with `npx bored-ci work owner/repo`, taking a share of the tests. The run never waits for it, and it helps only the pull requests that you opened, once the coordinator's `allow` lists your login and you prove it with your SSH key.
- The tunnel can be [Pinggy](https://github.com/dblock/bored-ci/blob/main/docs/tunnels/pinggy.md) or your own [bore](https://github.com/dblock/bored-ci/blob/main/docs/tunnels/bore.md) server, or [none, through the run's artifacts](https://github.com/dblock/bored-ci/blob/main/docs/tunnels/artifacts.md).
- The [CLI](https://github.com/dblock/bored-ci/blob/main/docs/cli.md) writes the workflow with `npx bored-ci init`, previews how the workers would split the tests with `list`, runs the whole thing on your machine with `run`, and summarizes a workflow run with `status`.

The queue itself costs little. I added a benchmark that runs 60 one-second tasks on three workers in CI and reports where the time goes. It showed the coordinator starting Valkey and then the tunnel, one after the other, for about 12 seconds while the workers waited. Starting them at the same time and pulling a smaller Valkey image got that down to about 5 seconds.

bored-ci supports [RSpec](https://github.com/dblock/bored-ci/blob/main/docs/runners/rspec.md), [Minitest](https://github.com/dblock/bored-ci/blob/main/docs/runners/minitest.md), [Jest](https://github.com/dblock/bored-ci/blob/main/docs/runners/jest.md), [Vitest](https://github.com/dblock/bored-ci/blob/main/docs/runners/vitest.md), [pytest](https://github.com/dblock/bored-ci/blob/main/docs/runners/pytest.md), [Go](https://github.com/dblock/bored-ci/blob/main/docs/runners/go.md), and [Cargo](https://github.com/dblock/bored-ci/blob/main/docs/runners/cargo.md), and lets you add a [custom runner](https://github.com/dblock/bored-ci/blob/main/docs/runners/custom.md) easily: a small YAML file with a `list` command that prints one task per line and a `run` command that gets a batch of them as arguments. A runner that should start only once can speak the small `serve` protocol, which reads each batch on standard input and replies with the failed tasks.

[Try it](https://github.com/dblock/bored-ci).
