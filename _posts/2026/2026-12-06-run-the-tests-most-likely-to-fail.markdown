---
layout: post
title: Run the Tests Most Likely to Fail
date: 2026-12-06
tags: [ruby, javascript, dotnet, java, testing, github-actions]
---

Most test suites run in random order, and waste a lot of time running tests that are never going to fail. Ruby and JavaScript have several easy strategies and a set of libraries to improve this.

- Stop at the first failure, with `--fail-fast` in RSpec, [minitest-fail-fast](https://github.com/teoljungberg/minitest-fail-fast) for Minitest, or `--bail` in Vitest, Jest, and Mocha.
- Rerun the last failures, with `--only-failures` and `--next-failure` in RSpec, or `--onlyFailures` in Jest.
- Run only the tests a change affects, with a map of files to tests from [Crystalball](https://gitlab.com/gitlab-org/ruby/gems/crystalball), [RSpec Tracer](https://github.com/avmnu-sng/rspec-tracer), [rails_tia](https://github.com/willnet/rails_tia), [spectracer](https://github.com/mitchbne/spectracer), [Kaisoku](https://github.com/ydah/kaisoku), or [riptide](https://github.com/nallenscott/riptide) for Minitest, or with path rules from [test_file_finder](https://gitlab.com/gitlab-org/ruby/gems/test_file_finder). In JavaScript, `vitest --changed` and `jest --onlyChanged` follow imports from the files you changed.
- Run the tests that match the files you edit, with [Guard](https://github.com/guard/guard) or [retest](https://github.com/AlexB52/retest) in a local watch loop, or with Vitest and Jest in watch mode.

However, each of these only gets you part of the way. Failing fast pays off only when the failing test runs early, which isn't the case in random order. Rerunning failures doesn't know what you just changed. Selecting tests needs a separate step to build a map of files to tests, or follows imports, picks every test that loads a large file, and skips the tests that coverage can't see. Watchers guess from file names or imports.

Introducing [Frontrun](https://github.com/dblock/frontrun-rb), which runs the tests most likely to fail first, based on the code you changed and the tests that failed last time. It's a Ruby gem for RSpec and Minitest, and a [JavaScript package](https://github.com/dblock/frontrun-js) for Vitest, Jest, and Mocha, and a [set of .NET packages](https://github.com/dblock/frontrun-dotnet) for xUnit v3, NUnit, and MSTest, and a [Java library](https://github.com/dblock/frontrun-java) for JUnit Jupiter and TestNG, and it drops into your existing workflows.

![A terminal running the RSpec demo: after a one-line change, Frontrun runs the four tests that cover it first, and they fail first.](/images/posts/2026/2026-12-06-run-the-tests-most-likely-to-fail/demo.gif)

It's especially useful for coding agents, which run the tests after every edit. With `FRONTRUN_ONLY=likely` an agent runs only the tests that cover its change and the ones that failed last time, so it finds out in seconds whether it broke something, instead of waiting for the whole suite and wading through its output.

### Drop It In

Add this to your `Gemfile`:

```ruby
group :test do
  gem 'frontrun', '~> 0.1.0', require: false
end
```

Require it in `spec/spec_helper.rb`, after SimpleCov if you use it.

```ruby
require 'frontrun/rspec'
```

In JavaScript, add the package.

```console
npm install --save-dev frontrun
```

Add the plugin to `vitest.config.js`.

```js
import { defineConfig } from "vitest/config";
import frontrun from "frontrun/vitest";

export default defineConfig({
  plugins: [frontrun()],
});
```

For Jest, wrap your configuration with `frontrun/jest`, and for Mocha, add `frontrun/mocha` to `require` in `.mocharc.json`.

In .NET, add the package for your test framework, `Frontrun.Xunit`, `Frontrun.NUnit`, or `Frontrun.MSTest`.

```console
dotnet add package Frontrun.Xunit
```

In Java, add the adapter for your test framework as a test dependency, `frontrun-junit-jupiter` or `frontrun-testng`. It needs Java 17 or newer, and works with Maven and Gradle.

```xml
<dependency>
  <groupId>org.dblock.frontrun</groupId>
  <artifactId>frontrun-junit-jupiter</artifactId>
  <version>0.1.0</version>
  <scope>test</scope>
</dependency>
```

That's it. Keep running `rspec`, `vitest`, `jest`, `mocha`, `dotnet test`, or `mvn test` as before. There's no separate step to build a coverage map, no command that picks the tests, and no service to sign up for. Each normal run records what the next one needs.

### What Runs First

A full passing run on a clean working tree records which lines each test runs, and every run records which tests failed. The next run starts with these tests, in this order.

1. Tests that cover a changed line and failed recently.
2. Tests in a new or changed test file.
3. Other tests that cover a changed line.
4. Other tests that failed recently.

Everything else runs after them. A change is everything since the last full passing run: later commits, uncommitted edits, and new files.

### Running Fewer Tests

By default every test still runs, just in a better order. To run fewer, set `FRONTRUN_ONLY`.

```console
$ FRONTRUN_ONLY=likely bundle exec rspec
frontrun: running 4 of 10 tests: 4 cover changed lines.
```

Here's the same thing in Mocha.

![A terminal running the Mocha demo: after a one-line change, Frontrun runs only the four tests that cover it, then runs them first in a full run.](/images/posts/2026/2026-12-06-run-the-tests-most-likely-to-fail/demo-mocha.gif)

And in Java, with JUnit Jupiter.

![A terminal running the JUnit Jupiter demo: after a one-line change, Frontrun runs only the four tests that cover it, then runs them first in a full run.](/images/posts/2026/2026-12-06-run-the-tests-most-likely-to-fail/demo-java.gif)

Vitest and Jest run test files in parallel workers, so there Frontrun orders and selects whole test files instead of single tests.

`likely` runs the tests that cover a changed line, are in a changed test file, or failed recently. `affected` leaves out the tests that failed recently but have nothing to do with your change, which is handy when you already know about an unrelated failure.

Selection is conservative. Every test runs when there is no recorded run yet, or when you add a source file, change a file that isn't code, change a line that no test runs, or touch a file such as `Gemfile.lock` or `package-lock.json` that always means a full run. Frontrun says why.

### GitHub Actions

Frontrun keeps its data in `tmp/frontrun/`, so CI needs to carry that directory from one build to the next. Save it even when the tests fail, because those failures run first next time. My default runs the likely tests and stops at the first failure. When they pass, it runs everything, which records coverage for the next build. Here's a complete `.github/workflows/test.yml`.

{% raw %}

```yaml
name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: ruby/setup-ruby@v1
        with:
          bundler-cache: true
      - uses: actions/cache/restore@v6
        with:
          path: tmp/frontrun
          key: frontrun-${{ github.run_id }}-${{ github.run_attempt }}
          restore-keys: frontrun-
      - run: bundle exec rspec --fail-fast
        env:
          FRONTRUN_ONLY: likely
      - run: bundle exec rspec
      - uses: actions/cache/save@v6
        if: always()
        with:
          path: tmp/frontrun
          key: frontrun-${{ github.run_id }}-${{ github.run_attempt }}
```

{% endraw %}

GitHub caches can't be overwritten, so every run saves under a new key, and `restore-keys` picks up the most recent one. The restore and save steps are separate so that `if: always()` keeps the data from a failed build.

In JavaScript, cache `node_modules/.cache/frontrun` instead, restore it after `npm ci`, and run `npx vitest run --bail=1` with `FRONTRUN_ONLY: likely`, then `npx vitest run`. The [README](https://github.com/dblock/frontrun-js#github-actions) has the complete steps. In .NET, cache `**/obj/frontrun` and run `dotnet test` the same way, as described in the [GitHub Actions guide](https://github.com/dblock/frontrun-dotnet/blob/master/docs/github-actions.md). In Java, cache `target/frontrun`, or `build/frontrun` with Gradle, and run `mvn test` the same way, as described in the [continuous integration guide](https://github.com/dblock/frontrun-java/blob/master/docs/continuous-integration.md).

A broken pull request fails in seconds, and a passing one still gets a full check. The [GitHub Actions guide](https://github.com/dblock/frontrun-rb/blob/master/docs/github-actions.md) has other strategies, such as running only the likely tests on pull requests, and parallel runs.

### How It Works

Frontrun reads Ruby's `Coverage` counters with `Coverage.peek_result` after each test and subtracts the previous snapshot. The lines whose counts went up belong to that test. It never clears or stops the counters, so the totals in SimpleCov stay correct.

In JavaScript, Frontrun takes V8's precise coverage counts through `node:inspector` after each test, in every worker. It maps them back to lines of your source files through source maps, or by aligning lines when a transform, such as the one in Vitest, doesn't produce one.

In .NET, an MSBuild task instruments your test project's assemblies when you build, and a hook for your test framework records each test's lines and result.

In Java, an agent that Frontrun attaches to the test JVM rewrites your classes with ASM to count the lines that run, and a listener for JUnit Jupiter or TestNG reads the counts after each test.

Changed lines come from `git diff` against the commit of the last recorded run, in the line numbers of that commit. Those are the coordinates of the coverage map, so later edits that move lines around don't matter. A shallow CI checkout is fine, because Frontrun fetches that one commit when it needs it.

Try it in [Ruby](https://github.com/dblock/frontrun-rb), [JavaScript](https://github.com/dblock/frontrun-js), [.NET](https://github.com/dblock/frontrun-dotnet), or [Java](https://github.com/dblock/frontrun-java).
