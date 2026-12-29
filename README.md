# CKB cycle report

A GitHub Action for CKB on-chain scripts. On every pull request it replays the
scenarios in your `cycles.json` in
[ckb-debugger](https://github.com/nervosnetwork/ckb-standalone-debugger), once
with the binaries built from the PR and once with the binaries built from its
base, and compares them script group by script group. The table goes to the
job summary and to one sticky PR comment that each push updates. A group whose
result changed (it accepted and now rejects, or the reverse) is listed first,
in bold. Thresholds can fail the check.

It runs `ckb-cycles` from [ckb-cycle-tools](https://github.com/luongthanhtung03/ckb-cycle-tools),
installed from npm at a pinned version (1.9.0, with every dependency locked by
`package-lock.json`). Each `v1.x.y` release of this Action says which
ckb-cycle-tools it runs; `v1` moves to the latest of them.

The report for [`fixture/`](fixture) when a PR adds its third scenario (a
transaction the lock rejects):

> ### Cycle report
>
> 1 result change, 1 of 3 script groups changed, 1 new group (`40fee94` → `4d1f7ef`).
>
> | Scenario | Group | Script | Base | Head | Δ | Δ% | |
> |---|---|---|---:|---:|---:|---:|---|
> | empty args rejected | `input.0.lock` | 0xfb32fe…c7a29d | — | 2,186 (exit 5) |  |  | **NEW, DOES NOT ACCEPT: exit 5** |
>
> <details><summary>2 unchanged groups</summary>
>
> | Scenario | Group | Script | Cycles | Result |
> |---|---|---|---:|---|
> | light spend | `input.0.lock` | 0xc739b5…b8ab0e | 25,504 | ok |
> | heavy spend | `input.0.lock` | 0x92974c…2ac1e8 | 468,128 | ok |
>
> </details>

## Use it (pull requests from branches of your repository)

New to it? [docs/setup-guide.md](docs/setup-guide.md) adds it to a ckb-script-templates project in four steps.

```yaml
# .github/workflows/cycles.yml
name: Cycles
on: pull_request
permissions:
  contents: read
  pull-requests: write
jobs:
  cycles:
    runs-on: ubuntu-latest
    timeout-minutes: 30               # a PR whose script loops still ends
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false  # no token in .git/config for the PR's build
      - uses: luongthanhtung03/ckb-cycles-action@v1
        with:
          build: make build           # whatever builds the binaries cycles.json names
          fail-above: 5               # fail when a group grows by more than 5%
          fail-on-result-change: true
```

On `ubuntu-latest` it installs ckb-debugger v1.1.2 (checked against its
SHA-256) when none is on PATH. It needs Node 20 or later (the runner has it),
and `/bin/bash` and `gh` for the comment. In a private repository also check
out with `fetch-depth: 0`: with `persist-credentials: false` the Action's fetch
of the base commit has no credentials, so the base must already be there.

Here the PR's build and the comment share a job, so the build runs where a token
that can comment is in reach. That is fine for PRs from people with write
access. For anything else, use the setup below.

## Pull requests from forks: `pull_request` measures, `workflow_run` posts

Under `pull_request`, a fork's PR gets a read-only token, so it cannot comment
(its table is still in the job summary). The comment then comes from a second
workflow on `workflow_run`, which runs from your default branch with a token
that can comment and never checks out or runs anything from the PR:

1. `cycles.yml` (`pull_request`, read-only token): builds, measures, and
   uploads the markdown as an artifact. `comment: false`.
2. `cycles-comment.yml` (`workflow_run`, `pull-requests: write`): downloads
   that artifact as data and posts it with `luongthanhtung03/ckb-cycles-action/comment@v1`.

```yaml
# .github/workflows/cycles.yml: measures, with the PR's code and a read-only token
name: Cycles
on: pull_request
permissions: {}
jobs:
  report:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: luongthanhtung03/ckb-cycles-action@v1
        with:
          build: make build
          comment: false
          informational: true         # report, never fail
      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        if: ${{ !cancelled() }}       # a crossed threshold still gets its comment
        with:
          name: cycle-report
          path: ${{ runner.temp }}/ckb-cycles/comment.md
          if-no-files-found: ignore
          retention-days: 1
```

```yaml
# .github/workflows/cycles-comment.yml: posts, with no code from the PR
name: Cycles comment
on:
  workflow_run:
    workflows: [Cycles]               # the name above
    types: [completed]
permissions: {}
jobs:
  comment:
    if: github.event.workflow_run.event == 'pull_request'
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      actions: read                   # the other run's artifact
      pull-requests: write
    steps:
      - uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
        id: download
        continue-on-error: true       # no artifact: the build failed before the report
        with:
          name: cycle-report
          path: ${{ runner.temp }}/cycle-report
          run-id: ${{ github.event.workflow_run.id }}
          github-token: ${{ github.token }}
      - if: steps.download.outcome == 'success'
        uses: luongthanhtung03/ckb-cycles-action/comment@v1
        with:
          markdown: ${{ runner.temp }}/cycle-report/comment.md
```

The artifact was written by a job the PR's code ran in, so it is treated as
data: `comment` posts it only if it is a regular file of at most `max-bytes`
with the report's marker on its first line and no NUL bytes, posts it as a
file (never through a shell or an expression), and breaks every `@mention` and
`#ref` with a zero-width space. The pull request is never taken from the
artifact: it is the open PR of this repository whose head is still the run's
`head_sha`, found from the event through the API. A PR that has moved on gets
the next run's comment instead.

A `workflow_run` workflow runs only once it is on the default branch: the PR that
adds the pair shows the report in its job summary, and comments start with the
next PR after it is merged. The same split also works as two jobs of one
`pull_request` workflow (upload, then `needs:` and download) for PRs from your
own branches, so the build never shares a runner with the comment token.

## The flamegraph in the comment: `flamegraph-branch`

For each script group that both reports profiled (a binary with `"symbols"` or
`"map"` in cycles.json), the Action writes a differential flamegraph: a
flamegraph of the head, frames matched by call path and coloured by change
(red where cycles rose, blue where they fell, grey where unchanged). By
default they go in the `ckb-cycles-flamegraphs` artifact and the comment names
each file beside the group's functions and links the run: GitHub shows no
image from an artifact in a comment.

With `flamegraph-branch` set, `comment` shows the flamegraph of the group whose
cycles changed most in the comment itself, right under the table, links the
others, and adds the same section to its job summary. Only `comment` takes it,
in a job that runs no code from the pull request: never give `contents: write`
to the job that runs the PR's build, which is why the main Action has no such
input. So the inline image needs the two-job (or two-workflow) setup. For PRs
from branches of your repository, one `pull_request` workflow:

```yaml
# .github/workflows/cycles.yml
name: Cycles
on: pull_request
permissions: {}
jobs:
  report:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    permissions:
      contents: read                  # all the PR's build can get
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: luongthanhtung03/ckb-cycles-action@v1
        with:
          build: make build
          comment: false
          fail-above: 5
      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        if: ${{ !cancelled() }}       # a crossed threshold still gets its comment
        with:
          name: cycle-report
          path: |
            ${{ runner.temp }}/ckb-cycles/comment.md
            ${{ runner.temp }}/ckb-cycles/head.json
            ${{ runner.temp }}/ckb-cycles/base.json
          if-no-files-found: ignore
          retention-days: 1
  comment:
    needs: report
    if: ${{ !cancelled() }}
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      pull-requests: write
      contents: write                 # the flamegraph branch: this job only
    steps:
      - uses: actions/download-artifact@9000827ccba6bdab643e8b6fd33ac0654aef8333 # v8.0.2
        id: download
        continue-on-error: true       # no artifact: the build failed before the report
        with:
          name: cycle-report
          path: ${{ runner.temp }}/cycle-report
      - if: steps.download.outcome == 'success'
        uses: luongthanhtung03/ckb-cycles-action/comment@v1
        with:
          markdown: ${{ runner.temp }}/cycle-report/comment.md
          flamegraph-branch: ckb-cycles-flamegraphs
          base-report: ${{ runner.temp }}/cycle-report/base.json
          head-report: ${{ runner.temp }}/cycle-report/head.json
```

For PRs from forks, upload the same three files in `cycles.yml` above and give
the `workflow_run` job `contents: write` and the same three inputs.

What it does, and why it is safe in the job that holds a write token:

- The SVGs are not taken from the PR's job. That job hands over the two report
  JSONs (data, as the markdown is: regular files of at most 32 MiB), and the
  comment job renders the flamegraphs with this Action's own ckb-cycles,
  installed from npm at the version `package-lock.json` pins (install scripts
  off), in a step with no token. Every name in them is escaped by the
  renderer, and before anything is committed each file is checked against
  what the renderer writes ([`comment/check-svg.mjs`](comment/check-svg.mjs)):
  a file name of letters, digits, `.`, `_` and `-`; at most 1 MiB and 40
  files; only the `svg`, `g`, `rect`, `text` and `title` elements with the
  renderer's own attributes; no script, `foreignObject`, image, link, event
  handler, `url(…)`, entity, comment or DOCTYPE. One file that fails stops
  them all.
- They go to `flamegraph-branch` under `pr-<number>/<head sha>/`, through the
  Git data API (blobs, a tree, a commit, a fast-forward of the branch): no
  checkout, no git credentials on disk. A branch that does not exist is
  created with no history (an orphan). The default branch is refused, and so
  is a branch with anything but `pr-<n>/` directories at its root, so a typo
  cannot write into your code. Each push gets its own directory, so no cached
  image of an older push is shown.
- A token that cannot write (no `contents: write`, or a fork's PR under
  `pull_request`) gets a warning, and the comment is posted without the image.
  So is a comment that would pass GitHub's size limit with the section.
- The image is embedded from
  `https://raw.githubusercontent.com/<owner>/<repo>/<branch>/pr-<n>/<sha>/<file>.svg`,
  served as `image/svg+xml`, which GitHub's image proxy passes. The proxy
  fetches without credentials, so in a private repository the image does not
  show: use it in public repositories.
- The branch keeps every push's flamegraphs (a few hundred KB each). Delete old
  `pr-<n>/` directories, or the whole branch, when you like: the next run
  creates it again.

## Inputs

| Input | Default | |
|---|---|---|
| `config` | `cycles.json` | the scenario file, relative to the repository root |
| `build` | (none) | shell command run in the PR checkout and in a checkout of the base |
| `base-ref` | the PR's base commit | empty: report the head alone (every group "new"), as on a push |
| `fail-above` | (never) | percent growth of any group that fails the check; also fails when a group that accepted now rejects |
| `fail-on-result-change` | `false` | fail when any group's result changed |
| `informational` | `false` | `true`: a crossed threshold or a scenario that could not run is a warning, never a failed job (a failing build still fails) |
| `base-config` | `base` | `head`: measure the base with the PR's cycles.json and the base's binaries, for a cycles.json generated before the Action (`ckb-cycles scan`) |
| `allow-removed` | `false` | with a threshold set, do not fail on base groups with nothing in the head to compare against (removed, renamed, moved, or not built on the base) |
| `allow-changed-inputs` | `false` | with a threshold set, do not fail on a scenario whose inputs changed (mock, transaction file or cycles.json entry); its groups are still not compared |
| `toolchain` | (none) | shell command whose output each report's manifest records (e.g. `rustc -V`), run after the build in both checkouts |
| `flamegraph-artifact` | `ckb-cycles-flamegraphs` | name of the workflow artifact the differential flamegraphs go in (one SVG of base against head per group both reports profiled); the comment names each file beside the group's functions and links the run. Empty: none written. Give each use of the Action in a workflow its own name |
| `comment` | `true` | post or update the sticky comment |
| `title` | `Cycle report` | the comment's heading |
| `github-token` | `github.token` | needs `pull-requests: write` |
| `ckb-debugger-version` | `v1.1.2` | release installed when none is on PATH |
| `ckb-debugger-sha256` | v1.1.2's (v1.1.1's is built in too) | SHA-256 of that release's `x86_64-unknown-linux-gnu` tarball; required with any other version |

## Outputs

| Output | |
|---|---|
| `report` | path to the head report (JSON) |
| `base-report` | path to the base report (JSON); with `report`, what `comment`'s `flamegraph-branch` renders from |
| `markdown` | path to the comment's markdown |
| `flamegraphs` | directory of the differential flamegraphs (empty when none were written) |
| `failed` | `"true"` when the diff crossed a threshold, a head scenario could not run, or (with a threshold set) a base scenario could not run, a report has errors, a base group has nothing to compare against, a scenario's inputs changed, or the two reports name another ckb-debugger or CKB-VM version |

The markdown is at `$RUNNER_TEMP/ckb-cycles/comment.md` whenever the diff ran,
also when a threshold then fails the step (whose outputs may not be set then);
the reports beside it are `head.json` and `base.json`.

### `comment` inputs

`markdown` (required: the file), `pr` (default: the event's pull request),
`head-sha`, `head-owner`, `head-branch` (default: the `workflow_run` event's),
`max-bytes` (default and most 262144), `flamegraph-branch`, `base-report` and
`head-report` (off by default, see
[above](#the-flamegraph-in-the-comment-flamegraph-branch)), `github-token`
(default: the workflow token; needs `contents: write` too with `flamegraph-branch`).

## Permissions

| Job | Needs |
|---|---|
| one-job setup | `contents: read`, `pull-requests: write` |
| measuring job (two-workflow setup) | `contents: read` |
| `workflow_run` comment job | `actions: read` (download the other run's artifact), `pull-requests: write` |
| comment job with `flamegraph-branch` | `contents: write` as well (never in the job that runs the build) |

Only a comment posted by the token's own account (`github-actions[bot]` for the
default token) is updated; one by anyone else that starts with the marker is
left alone.

## cycles.json

```json
{
  "binaries": {
    "my-lock": { "path": "build/release/my-lock", "codeHash": "0x…" }
  },
  "scenarios": [
    { "name": "spend within the limit", "mock": "tests/mocks/spend.json" },
    { "name": "a real testnet spend", "tx": "0x…" }
  ]
}
```

A scenario is a ckb-debugger `mock` transaction (every cell inline, no node
needed: the right choice for CI), a `file` in RPC shape, or a committed `tx`
hash. `binaries` swaps the deployed script for the one `build` just made,
matched by code hash or out point. For Rust ckb-testtool projects,
`ckb-cycles scan` writes the whole file. The full format, symbols and
per-function diffs are in the
[ckb-cycle-tools README](https://github.com/luongthanhtung03/ckb-cycle-tools#readme)
and its [Action guide](https://github.com/luongthanhtung03/ckb-cycle-tools/blob/main/action/README.md).
[`fixture/`](fixture) here is a minimal working example: three mocks, no build
(and in `fixture/flame/`, two reports with a profile, from which the self-test
renders the differential flamegraphs).

## Limits

- A review aid, not a security gate. A pull request can change the workflow,
  the build and so the numbers; treat a pass as reliable for PRs from people
  with write access.
- Base and head are built and measured on one runner, in one job, with the same
  ckb-debugger: the diff is exact for that debugger and VM version, but a PR's
  build could tamper with what the base step uses. Each report's manifest
  records the debugger's version and sha256, the CKB-VM version, the input
  hashes and the toolchain, and a gated check fails when the two sides differ.
- In the one-job setup the PR's build runs in the job that holds the comment
  token. The Action keeps the token away from what the build writes to
  `$GITHUB_ENV` / `$GITHUB_PATH` (`gh` is resolved before the build, the
  comment step runs `/bin/bash -p` with its own PATH and a clean environment),
  but not from a build that leaves a process running or replaces files on the
  runner. Use the two-workflow setup where that matters.
- Use it under `pull_request`, never `pull_request_target` or `workflow_run`
  with a checkout of the PR's head: `build` runs the PR's code.
- One sticky comment per pull request: two runs of the Action on one PR
  overwrite each other's comment.
- `timeout-minutes` on the job bounds a script that runs forever.
- Linux x86_64 runners install ckb-debugger themselves; elsewhere put one on
  PATH first.

The same Action also lives at `luongthanhtung03/ckb-cycle-tools/action@<sha>`,
built from the monorepo's source; that path keeps working.

## License

MIT
