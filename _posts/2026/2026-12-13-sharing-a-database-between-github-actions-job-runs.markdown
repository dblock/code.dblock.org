---
layout: post
title: Sharing a Database (or Two) Between GitHub Actions Job Runs
date: 2026-12-13
tags: [github-actions, testing, open-source]
---
The usual answer for service sharing in GitHub Actions is a full blown VPN. For example, the [Tailscale GitHub Action](https://github.com/tailscale/github-action) connects a runner to your tailnet, which takes a Tailscale account and credentials that usually live in the repository's secrets, where pull requests from forks can't get them. That's a lot of setup for three jobs that want to share a database for a minute.

Last week I wrote about [work stealing on GitHub Actions without a database](/2026/12/04/work-stealing-on-github-actions-without-a-database.html) shipped in [bored-ci](https://github.com/dblock/bored-ci), which keeps a queue of tests in Valkey, and the workers steal batches from it. GitHub Actions jobs accept no inbound connections, so the hard part was letting the workers reach a Valkey that another job of the same run had started, and keeping everybody else out of it. I wanted to generalize the approach and make it secure.

So, if you don't want Tailscale, you can now use [actions-tunnel](https://github.com/dblock/actions-tunnel), which securely shares TCP services between the jobs of one workflow run, with no secrets and no account.

![A host job runs a service behind the host action, which opens a public tunnel through Pinggy and publishes its address and certificate to GitHub. Worker jobs on Linux and macOS read it, prove that they belong to the run, and reach the service on a local port.](/images/posts/2026/2026-12-13-sharing-a-database-between-github-actions-job-runs/how-it-works.png)

<a href="https://github.com/dblock/actions-tunnel"><img src="/images/posts/2026/2026-12-13-sharing-a-database-between-github-actions-job-runs/actions-tunnel-logo.svg" alt="actions-tunnel logo: a database inside a blue tunnel, reached by three jobs over a shared line" width="107"></a>

### What It Does

One job, the host, starts a service that listens only on its own runner, and runs the `host` action in front of it. The action opens an outbound tunnel, a free [Pinggy](https://pinggy.io) TCP tunnel by default, and uploads the tunnel's public address as a workflow artifact. Every other job runs the `work` action, which downloads the artifact, proves that the job belongs to the same run, and opens a local port for each service. Your tests connect to `127.0.0.1`, as if the database ran next to them.

Here's a workflow that starts a web server in one job and fetches a page from it in another.

{% raw %}

```yaml
name: Share
on: push
jobs:
  host:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - run: nohup python3 -m http.server 8000 --bind 127.0.0.1 > server.log 2>&1 &
      - uses: dblock/actions-tunnel/host@156a43a7335db1c27ec31a084182f81698ca1cb8 # v0.2.0
        with:
          services: web=8000
          workers: 1
  worker:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      id-token: write
    steps:
      - id: tunnel
        uses: dblock/actions-tunnel/work@156a43a7335db1c27ec31a084182f81698ca1cb8 # v0.2.0
      - run: curl --silent http://127.0.0.1:${{ fromJSON(steps.tunnel.outputs.ports).web }}/
```

{% endraw %}

The `curl` step prints the directory listing of the web server that runs in the other job. To share your own service, start it in the host job, list its port in `services` as `name=port`, and connect to the port that the `ports` output gives for its name. The host waits for as many workers as `workers` says before it closes.

Standalone databases work, such as a single PostgreSQL, MySQL, Valkey, Redis or MongoDB. So do jobs on different systems: the [demos](https://github.com/dblock/actions-tunnel/blob/master/docs/demos.md) share Valkey and MongoDB from a Linux host with workers on Linux, macOS and Windows, and each worker passes only when the service holds the writes of all three. Here's [a run](https://github.com/dblock/actions-tunnel/actions/runs/49169456612) that shares both through one tunnel, in 45 seconds.

### Security

The tunnel's address is in an artifact that anyone who can read the run can download, and the tunnel accepts connections from anywhere. An address alone would hand your database to the internet for the length of a run.

So the tunnel doesn't lead to the service. It leads to a gate on the host, and the gate lets a connection through only when it proves that it comes from a job of the same run.

1. The gate sends each connection a new challenge. The job answers with an OIDC token that GitHub issued to it for that challenge, which names its repository, run and attempt. That's why the jobs above ask for `id-token: write`, and why there's nothing to configure: GitHub is the identity provider, and the run is the account.
2. Pull requests from forks get no tokens. There, the host makes a client certificate for the run and saves it in the Actions cache, where only the jobs of that pull request can read it.
3. The gate speaks TLS 1.3 with a certificate that the host makes for the run and publishes next to the address. Workers trust that certificate and no other, so whoever operates the tunnel sees encrypted bytes that it can neither read nor change.

See [Security](https://github.com/dblock/actions-tunnel/blob/master/docs/security.md) for details.

[Try it.](https://github.com/dblock/actions-tunnel)
