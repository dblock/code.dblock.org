---
layout: post
title: GitHub Merge, Squash, Rebase and Commit Signing
date: 2026-12-31
tags: [git, github, gpg, security, open-source]
---
I've been [signing my commits with GPG](/2021/04/16/adding-work-email-to-a-gpg-key-and-signing-git-commits.html) since 2021. Every commit I push gets a green "Verified" badge. Then I merge my own pull request, and the badge is gone. How does it work?

tl;dr The merge button you press decides what's signed, and by whom.

- **Create a merge commit**: your commits keep your signature, and GitHub signs the merge commit.
- **Squash and merge**: your commits become one new commit, signed by GitHub.
- **Rebase and merge**: your commits are rewritten, and nobody signs them.

Want your own signature, and no merge commit? Don't press buttons - fast-forward with `git push`.

Here's a decision diagram for getting your commits both signed and merged in all cases.

![Which merge button to use, depending on whose signature you want](/images/posts/2026/2026-12-31-github-merge-squash-rebase-and-commit-signing/which-merge-button.png)

Branch or fork makes no difference, and neither does an SSH or HTTPS remote.

Let's dig into details.

The story of a signed commit begins with a passphrase. GPG signs, and git is happy.

```bash
$ git log --format='%h %G? %GK %s' -4 pr-92
981c1c2 G 75BF031B7C94E183 Test streaming with a file larger than CHUNK_SIZE
bd989c7 G 75BF031B7C94E183 Remove redundant Ruby file streaming test
1c21ea7 G 75BF031B7C94E183 Rename UploadBigFile to StreamFile
0036696 G 75BF031B7C94E183 Add streaming upload/download example for large files
```

`G` means the signature is good. These are the commits in [grape-on-rack#92](https://github.com/ruby-grape/grape-on-rack/pull/92), and every one of them says "Verified" on GitHub.

So, should we rebase?

The branch was already on top of `master`, and all I had to do was press "Rebase and merge".

Let's see what happened.

```bash
$ git log --format='%h %G? %GK %s' -4 b229dc7
b229dc7 N  Test streaming with a file larger than CHUNK_SIZE
d59eae2 N  Remove redundant Ruby file streaming test
f945a56 N  Rename UploadBigFile to StreamFile
89a2ad6 N  Add streaming upload/download example for large files
```

`N` means no signature.

There was nothing to rebase! Same parent, same files, same author, and I even pressed the button myself. GitHub rewrote all four commits anyway. A signature covers the entire commit: the tree, the message, the author, the committer, and the parent. Change any of these and you have a new commit that needs a new signature.

So why can't GitHub just sign the new ones for me? Because it doesn't have my private key. A GPG key comes in two halves. The private half makes signatures, and I keep it to myself. The public half can only check them, and that's the one I uploaded to GitHub. It's enough to put a "Verified" badge on a commit that I signed, and useless for signing a new one.

GitHub does have a key of its own, but it won't use that one for a rebase, either. This is [documented](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification#signature-verification-for-rebase-and-merge).

> This means that GitHub didn't truly create this commit, and can't therefore sign it as a generic system user.

My commit is too modified to keep my signature, and not modified enough to get GitHub's.

So, should we squash?

"Squash and merge" writes one new commit. I'm the author, GitHub is the committer, and GitHub signs it with its own key. It says "Verified", but that's GitHub vouching that GitHub made the commit.

Take [azure/double#1233](https://github.com/Azure/double/pull/1233). My commit [b28de91](https://github.com/Azure/double/commit/b28de91762fa3fd4a8bd4cc7585fd7e351bec49e) went in "Verified", and [cfd8b8f](https://github.com/Azure/double/commit/cfd8b8f988e0635b85772aa5f69bdb914fa4d7db) came out "Verified". Same badge, same change, same author, but a different signer. To tell them apart, click on the badge, or look at the committer.

```bash
$ gh api repos/Azure/double/commits/b28de91 --jq '.commit.committer.name, .commit.verification.verified'
Daniel Doubrovkine
true
$ gh api repos/Azure/double/commits/cfd8b8f --jq '.commit.committer.name, .commit.verification.verified'
GitHub
true
```

So, should we create a merge commit?

"Create a merge commit" doesn't touch my commits. They land with the same commit IDs and my signature, and GitHub adds a merge commit of its own, signed with its own key.

Take [open-weather-ruby-client#50](https://github.com/dblock/open-weather-ruby-client/pull/50).

```bash
$ git log --graph --format='%h %G? %GK %s' -4 c22d407
*   c22d407 E B5690EEEBB952194 Merge pull request #50 from dblock/fix-danger-comment-permissions
|\
| * 535245b G 75BF031B7C94E183 Fix CHANGELOG.md date format for 0.7.0
| * b21e562 G 75BF031B7C94E183 Fix Danger Comment workflow permissions error
|/
* 151a4ab G 75BF031B7C94E183 Document Bundler/Ruby version troubleshooting in RELEASING.md
```

Both of my commits are still a `G`, signed with my key. The `E` on the merge commit means that git can't check the signature, because I don't have GitHub's public key on my machine. GitHub does, and says "Verified".

Unfortunately, this messes up linear history, which keeps every commit on `main` in a single line, one after another, so that `git log` is easy to read and `git bisect` and `git revert` are easy to use.

We're out of buttons.

It turns out that you don't need one. You can fast-forward the base branch to the head of the pull request from your terminal.

```bash
git fetch origin main pull/96/head:pr-96
git push origin pr-96:main
```

GitHub notices that the commits are on `main`, and marks the pull request as merged. Nothing is rewritten, so nothing is lost. What could possibly go wrong?

If `main` has moved, git rejects the push. Rebase locally, which signs the new commits with your key, force-push the pull request's branch, wait for CI, and try again. Do this to somebody else's commits, and you have just replaced their signature with yours. Rules on `main` that require a pull request can get in the way, too. And a merge queue only offers the same three methods as the buttons.

But wait, what about forks? I went looking for a real merged pull request for every combination. In all of these, every commit in the pull request was signed. Each cell has the pull request, a commit that landed on the base branch, and who signed that commit.

| How it was merged            | From a branch                                                                                                                                                                                                                                                                                   | From a fork                                                                                                                                                                                                                                                     | Original signature   |
| ---                          | ---                                                                                                                                                                                                                                                                                             | ---                                                                                                                                                                                                                                                             | ---                  |
| Create a merge commit        | [open-weather-ruby-client#50](https://github.com/dblock/open-weather-ruby-client/pull/50): [535245b](https://github.com/dblock/open-weather-ruby-client/commit/535245bcdd) signed by me, merge [c22d407](https://github.com/dblock/open-weather-ruby-client/commit/c22d4073ae) signed by GitHub | [slack-api-ref#87](https://github.com/slack-ruby/slack-api-ref/pull/87): [6a27bb7](https://github.com/slack-ruby/slack-api-ref/commit/6a27bb7cfe) signed by me, merge [bc55a96](https://github.com/slack-ruby/slack-api-ref/commit/bc55a961cb) signed by GitHub | Kept                 |
| Squash and merge             | [azure/double#1173](https://github.com/Azure/double/pull/1173): [1036686](https://github.com/Azure/double/commit/1036686e) signed by GitHub                                                                                                                                                     | [grape#2909](https://github.com/ruby-grape/grape/pull/2909): [7b08d4b](https://github.com/ruby-grape/grape/commit/7b08d4ba73) signed by GitHub                                                                                                                  | Replaced by GitHub's |
| Rebase and merge             | [discord-strava#91](https://github.com/dblock/discord-strava/pull/91): [c2d8303](https://github.com/dblock/discord-strava/commit/c2d83038f5) unsigned                                                                                                                                           | [grape-on-rack#92](https://github.com/ruby-grape/grape-on-rack/pull/92): [b229dc7](https://github.com/ruby-grape/grape-on-rack/commit/b229dc7331) unsigned                                                                                                      | Lost                 |
| Fast-forward with `git push` | [create-a-github-issue#151](https://github.com/dblock/create-a-github-issue/pull/151): [0e3f591](https://github.com/dblock/create-a-github-issue/commit/0e3f59132e) signed by me                                                                                                                | [grape-active_model_serializers#96](https://github.com/ruby-grape/grape-active_model_serializers/pull/96): [096fd41](https://github.com/ruby-grape/grape-active_model_serializers/commit/096fd41c11) signed by [@samsonjs](https://github.com/samsonjs)         | Kept                 |

Read it across and the two columns always agree. A fork only changes where the commits come from. I pushed [grape-active_model_serializers#96](https://github.com/ruby-grape/grape-active_model_serializers/pull/96) from my terminal, and both commits are still signed by [@samsonjs](https://github.com/samsonjs), not by me.

And if nobody signed anything? Here's the same grid for pull requests in which no commit was signed.

| How it was merged            | From a branch                                                                                                                                                                                                                                                         | From a fork                                                                                                                                                                                                                                                                   | On the base branch         |
| ---                          | ---                                                                                                                                                                                                                                                                   | ---                                                                                                                                                                                                                                                                           | ---                        |
| Create a merge commit        | [strava-ruby-client#103](https://github.com/dblock/strava-ruby-client/pull/103): [3a3c91e](https://github.com/dblock/strava-ruby-client/commit/3a3c91e440) unsigned, merge [64ecd2e](https://github.com/dblock/strava-ruby-client/commit/64ecd2e2c8) signed by GitHub | [slack-ruby-client#588](https://github.com/slack-ruby/slack-ruby-client/pull/588): [4e0cff4](https://github.com/slack-ruby/slack-ruby-client/commit/4e0cff489b) unsigned, merge [1ff45ee](https://github.com/slack-ruby/slack-ruby-client/commit/1ff45eec2a) signed by GitHub | Only the merge is verified |
| Squash and merge             | [azure/double#817](https://github.com/Azure/double/pull/817): [3bbeb92](https://github.com/Azure/double/commit/3bbeb9298a) signed by GitHub                                                                                                                           | [ruby-enum#56](https://github.com/dblock/ruby-enum/pull/56): [cd5cea4](https://github.com/dblock/ruby-enum/commit/cd5cea4e8d) signed by GitHub                                                                                                                                | Verified                   |
| Rebase and merge             | [azure/double#680](https://github.com/Azure/double/pull/680): [ff124d5](https://github.com/Azure/double/commit/ff124d53e8) unsigned                                                                                                                                   | [distance_of_time_in_words#144](https://github.com/radar/distance_of_time_in_words/pull/144): [87c2b49](https://github.com/radar/distance_of_time_in_words/commit/87c2b49c96) unsigned                                                                                        | Unsigned                   |
| Fast-forward with `git push` | [open-weather-ruby-client#16](https://github.com/dblock/open-weather-ruby-client/pull/16): [b1d55f6](https://github.com/dblock/open-weather-ruby-client/commit/b1d55f63c4) unsigned                                                                                   | [drawingwithrussians.com#4](https://github.com/dblock/drawingwithrussians.com/pull/4): [e3cdc77](https://github.com/dblock/drawingwithrussians.com/commit/e3cdc77c6e) unsigned                                                                                                | Unsigned                   |

Yes, squash is the only row in which not signing your work gets you a fully "Verified" result.

Now look closely at that commit from [@samsonjs](https://github.com/samsonjs). It's signed with an SSH key. I push over SSH, too. So I've been signing with SSH all along, right?

Nope. "SSH" means two unrelated things here. With a `git@github.com` URL you prove who you are with an SSH key, and with an `https://github.com` URL you do it with a token. That's about who can push, and neither signs anything. The commit was made, signed or not, before `git push` ran. I fetched [096fd41](https://github.com/ruby-grape/grape-active_model_serializers/commit/096fd41c11) both ways, and got the same bytes with the same signature.

| Setting                                    | What it does                           | Signs commits?         |
| ---                                        | ---                                    | ---                    |
| `git@github.com:` remote                   | Authenticates the push with an SSH key | No                     |
| `https://github.com/` remote               | Authenticates the push with a token    | No                     |
| `commit.gpgsign true`                      | Signs with your GPG key                | Yes                    |
| `commit.gpgsign true` and `gpg.format ssh` | Signs with your SSH key                | Yes                    |
| Editing a file on github.com               | GitHub makes the commit                | Yes, with GitHub's key |

If GPG is not your idea of a good time, you can sign with the SSH key you already have.

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

GitHub already has this key, because you push with it. What could possibly go wrong? That one is an authentication key, and GitHub keeps the two apart. You have to add the very same key [a second time](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account), as a signing key.

```bash
gh ssh-key add ~/.ssh/id_ed25519.pub --type signing
```

Surely GitHub has a checkbox for all this? It does! You can [require signed commits](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches#require-signed-commits) on a branch. It accepts GitHub's signature as well as yours, so it doesn't mean that authors signed their work. Unsigned commits in a pull request can block even a squash, although GitHub would sign the result. And the rebase button makes unsigned commits, so it's of no use on such a branch.

In my own projects I now fast-forward. For projects with several maintainers, a linear history and a merge queue coming, we [squash](https://github.com/Azure/double/issues/1240). My commits from my PRs will be signed. Just not by me.
