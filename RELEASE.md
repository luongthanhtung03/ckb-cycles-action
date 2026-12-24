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

## Later releases

1. Bump ckb-cycle-tools in `package.json` to the new exact version, then
   `npm install --package-lock-only --ignore-scripts` and commit both files.
2. If the monorepo's `action/action.yml` or `action/comment/action.yml` changed,
   carry the change over (only the "Install ckb-cycles" step differs here;
   `comment/action.yml` is the same file with a three-line header).
3. Push, wait for Self-test, then tag `v1.x.y` and move `v1`:

   ```bash
   git tag -a v1.x.y -m "v1.x.y: ckb-cycle-tools <version>"
   git tag -f v1 v1.x.y
   git push origin v1.x.y
   git push -f origin v1
   ```

4. Draft a release for `v1.x.y` with the Marketplace box ticked.

A breaking input or output change is `v2`, never a move of `v1`.
