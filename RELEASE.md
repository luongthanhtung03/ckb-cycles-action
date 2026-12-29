# Release checklist

Done by hand by the repository owner. Nothing here has been run yet.

## First release (v1.0.0)

1. On GitHub, create an **empty public** repository `luongthanhtung03/ckb-cycles-action`
   (no README, licence or .gitignore: they are in this folder).
2. Push:

   ```bash
   cd E:/REMOTE/ckb/ckb-cycles-action
   git remote add origin https://github.com/luongthanhtung03/ckb-cycles-action.git
   git push -u origin main
   ```

3. Wait for the **Self-test** workflow on that push to pass (Actions tab). Its
   job summaries show the fixture's cycle table.
4. Tag and push the tags:

   ```bash
   git tag -a v1.0.0 -m "v1.0.0: ckb-cycle-tools 1.8.0"
   git tag -f v1 v1.0.0
   git push origin v1.0.0
   git push -f origin v1
   ```

5. Publish to the Marketplace: Releases, **Draft a new release**, choose tag
   `v1.0.0`, tick **Publish this Action to the GitHub Marketplace**.
   - The first time, GitHub asks you to accept the Marketplace Developer
     Agreement; the account needs two-factor authentication.
   - Primary category: **Continuous integration**; secondary: **Testing** (or
     **Code review**).
   - The form checks `action.yml` (name "CKB cycle report" must be unique,
     description, branding). Fix anything it flags in a new commit and tag.
   - Title `v1.0.0`; notes: "First Marketplace release. Runs ckb-cycle-tools
     1.8.0 from npm. Same inputs and outputs as
     luongthanhtung03/ckb-cycle-tools/action." Publish.
6. Check the listing page (linked from the repository page once published;
   most likely https://github.com/marketplace/actions/ckb-cycle-report).

## Example repository (the deliverable's second half)

A small public repository whose workflow uses `luongthanhtung03/ckb-cycles-action@v1`
and has a passing run with a cycle table in its summary. The quickest: copy
`fixture/` into it as the project's own scenarios, add the one-job workflow from
the README with `config: fixture/cycles.json` (no `build`), push, and open one PR
(for example adding a scenario) so the run has a base to compare and posts the
comment. Optionally add the two-workflow fork setup.

## v1.1.0: ckb-cycle-tools 1.9.0 (differential flamegraphs)

Prepared locally (commits on `main`, not pushed). Nothing below has been run.

1. Check that npm has the version the lockfile pins:

   ```bash
   npm view ckb-cycle-tools@1.9.0 version     # prints 1.9.0
   ```

2. Push `main` and wait for **Self-test** on that push to pass (all four jobs;
   the new `flamegraphs` job shows the heavy spend flamegraph section in its
   summary, with an image URL that does not resolve: it only checks the
   markdown and the SVGs):

   ```bash
   cd E:/REMOTE/ckb/ckb-cycles-action
   git push origin main
   gh run watch --repo luongthanhtung03/ckb-cycles-action \
     "$(gh run list --repo luongthanhtung03/ckb-cycles-action --branch main --workflow Self-test --limit 1 --json databaseId --jq '.[0].databaseId')"
   ```

3. Tag, move `v1`, push the tags:

   ```bash
   git tag -a v1.1.0 -m "v1.1.0: ckb-cycle-tools 1.9.0"
   git tag -fa v1 -m "v1 -> v1.1.0" v1.1.0^{commit}
   git push origin v1.1.0
   git push -f origin v1
   git ls-remote --tags origin 'v1*'           # v1 and v1.1.0 name the same commit
   ```

   (`v1` was created by `git tag -f v1 v1.0.0`, a lightweight tag on the
   v1.0.0 tag object; if you prefer to keep it lightweight, use
   `git tag -f v1 v1.1.0^{commit}` instead of the `-fa` line.)

4. Releases, **Draft a new release**, tag `v1.1.0`, tick **Publish this Action
   to the GitHub Marketplace**. Title `v1.1.0`; notes:

   > Runs ckb-cycle-tools 1.9.0 from npm. New: differential flamegraphs (one SVG
   > of base against head per profiled script group, red where cycles rose, blue
   > where they fell) uploaded as the `ckb-cycles-flamegraphs` artifact
   > (`flamegraph-artifact` input, `flamegraphs` and `base-report` outputs), and,
   > opt-in, the most changed group's flamegraph inline in the PR comment
   > (`comment`'s `flamegraph-branch`, `base-report`, `head-report`; needs
   > `contents: write` in the comment job only). `scan` now lists each
   > scenario's own binaries: regenerate cycles.json made by an older scan.
   > No input or output removed or changed.

## v1.1.1: ckb-cycle-tools 1.9.2 (fixes)

Runs ckb-cycle-tools 1.9.2 from npm. The flamegraph header shows the same
measured totals as the table (1.9.1). The comment job shows `&commat;` and
`&num;` in a report as text, so a hostile pull request's report cannot ping a
user or team or link an issue through it, and long function lists in a report
no longer slow the comment job (1.9.2). The examples give the comment job
`timeout-minutes: 10`. No input or output removed or changed. Same steps as
v1.1.0 with the version numbers changed.

## Later releases

1. Bump ckb-cycle-tools in `package.json` to the new exact version, then
   `npm install --package-lock-only --ignore-scripts` and commit both files.
2. If the monorepo's `action/action.yml` or `action/comment/action.yml` changed,
   carry the change over (only the "Install ckb-cycles" step differs in
   `action.yml`; in `comment/action.yml`, the header and the "Install ckb-cycles
   for the flamegraphs" step, which installs from npm in the Action's folder
   instead of building the monorepo). `comment/check-svg.mjs` is the same file.
3. Push, wait for Self-test, then tag `v1.x.y` and move `v1`:

   ```bash
   git tag -a v1.x.y -m "v1.x.y: ckb-cycle-tools <version>"
   git tag -f v1 v1.x.y
   git push origin v1.x.y
   git push -f origin v1
   ```

4. Draft a release for `v1.x.y` with the Marketplace box ticked.

A breaking input or output change is `v2`, never a move of `v1`.
