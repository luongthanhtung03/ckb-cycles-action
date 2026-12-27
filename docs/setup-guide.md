# Setup guide: the cycle report on a ckb-script-templates project

This guide adds the CKB cycle report to a project made with
[ckb-script-templates](https://github.com/nervosnetwork/ckb-script-templates)
(`cargo generate ... workspace`, then `make generate`). At the end, every pull
request gets a comment with the cycles of each script group, before and after.

It takes four steps: a helper in your tests, a Makefile target, a workflow
file, and a pull request to try it.

## Prerequisites

- A ckb-script-templates workspace with at least one contract in `contracts/`
  and its test in `tests/src/tests.rs` (what `make generate` writes).
- `make build` and `make test` pass on your machine. That needs Rust with the
  `riscv64imac-unknown-none-elf` target, clang 16 or later, and a C compiler
  for ckb-testtool (Linux or macOS).
- Node.js 20 or later (for `npx`).
- For the local table in step 2 only: `ckb-debugger` on your PATH. On Linux
  x86_64:

  ```bash
  curl -fsSLO https://github.com/nervosnetwork/ckb-standalone-debugger/releases/download/v1.1.2/ckb-debugger_v1.1.2_x86_64-unknown-linux-gnu.tar.gz
  echo "f51dacde2ad462424add10b704fbc01520cc9114e44117242129002209769054  ckb-debugger_v1.1.2_x86_64-unknown-linux-gnu.tar.gz" | sha256sum -c -
  tar -xzf ckb-debugger_v1.1.2_x86_64-unknown-linux-gnu.tar.gz -C ~/.cargo/bin ckb-debugger
  ckb-debugger --version
  ```

  Other platforms: the
  [v1.1.2 release page](https://github.com/nervosnetwork/ckb-standalone-debugger/releases/tag/v1.1.2).
  CI installs its own copy; you do not need one there.
- The repository is on GitHub, and you can push branches to it.

## Step 1: make the tests write mocks

Each test already builds a transaction and verifies it. The Action needs that
transaction as a file (a ckb-debugger "mock"). A small helper writes it when
the variable `CKB_CYCLES_MOCKS` is set, and does nothing otherwise.

1. Add this function to the end of `tests/src/lib.rs`. Everything it uses is
   already imported there, and `serde_json` is already a dependency of the
   tests crate.

   ```diff
   --- a/tests/src/lib.rs
   +++ b/tests/src/lib.rs
   @@ -110,3 +110,26 @@ pub fn verify_and_dump_failed_tx(
        }
        result
    }
   +
   +// Runs Context::verify_tx and, when CKB_CYCLES_MOCKS names a directory, also
   +// writes the transaction there as a ckb-debugger mock named after the test
   +// (tests::test_x -> tests.test_x.json), accepted or rejected. `ckb-cycles scan`
   +// turns that directory into cycles.json.
   +pub fn verify_tx(context: &Context, tx: &TransactionView, max_cycles: u64) -> Result<Cycle, Error> {
   +    let result = context.verify_tx(tx, max_cycles);
   +    if let Some(dir) = env::var_os("CKB_CYCLES_MOCKS") {
   +        let test = std::thread::current().name().filter(|n| *n != "main").unwrap_or("tx").replace("::", ".");
   +        let mock = context.dump_tx(tx).expect("dump tx");
   +        let dir = PathBuf::from(dir);
   +        fs::create_dir_all(&dir).expect("create CKB_CYCLES_MOCKS dir");
   +        let mut path = dir.join(format!("{test}.json"));
   +        for n in 2.. {
   +            if !path.exists() {
   +                break;
   +            }
   +            path = dir.join(format!("{test}-{n}.json"));
   +        }
   +        fs::write(path, serde_json::to_string_pretty(&mock).expect("json")).expect("write mock");
   +    }
   +    result
   +}
   ```

2. Make the tests call it. The generated test calls `context.verify_tx(&tx, ...)`
   over two lines; this one command changes every call in the file:

   ```bash
   perl -0pi -e 's/context\s*\.verify_tx\(&tx,/crate::verify_tx(&context, &tx,/g' tests/src/tests.rs
   ```

   The result, for the test `make generate` wrote:

   ```diff
   -    let cycles = context
   -        .verify_tx(&tx, 10_000_000)
   +    let cycles = crate::verify_tx(&context, &tx, 10_000_000)
            .expect("pass verification");
   ```

   The return value is the same as before, so the tests behave as before. A
   test that expects a rejection (`.expect_err(...)`) is written too: the
   report shows its exit code.

## Step 2: generate cycles.json and see the table

1. Add these lines to the workspace `Makefile`, after the `test:` target.
   The recipe lines start with a tab.

   ```make
   # Cycle report: the tests leave each transaction they verify as a mock,
   # and `ckb-cycles scan` turns the mocks into cycles.json.
   CKB_CYCLES ?= npx -y -p ckb-cycle-tools@1.9.0 ckb-cycles
   CYCLES_MOCKS := target/ckb-cycles

   cycles-config: build
   	rm -rf $(CYCLES_MOCKS)
   	CKB_CYCLES_MOCKS="$(abspath $(CYCLES_MOCKS))" cargo test -p tests
   	$(CKB_CYCLES) scan $(CYCLES_MOCKS) --binaries $(BUILD_DIR) --functions -o cycles.json

   cycles: cycles-config
   	$(CKB_CYCLES) report cycles.json
   ```

2. `cycles.json` is generated on every run, so do not commit it:

   ```bash
   echo /cycles.json >> .gitignore
   ```

3. Run it:

   ```bash
   make cycles
   ```

   `make build` runs first, then the tests, then `scan` writes `cycles.json`:
   one scenario per test, and your contracts matched by the code the tests
   deployed. Then `report` replays each scenario in ckb-debugger and prints a
   table like this:

   ```
   cycles.json: 1 scenario(s), 1 binary (my-lock)
   ...
   SCENARIO            GROUP         SCRIPT   RESULT  CYCLES
   tests.test_my_lock  input.0.lock  my-lock  ok       7,248

   tests.test_my_lock input.0.lock: costliest functions (self cycles): ckb_std::syscalls::native::debug 558, _start 509, memcpy 206
   ```

   That is the untouched contract `make generate` writes (here named
   `my-lock`). The last line lists its costliest functions, read from the
   `<name>.debug` copy that `make build` keeps.

If you only want the file, `make cycles-config` stops after `scan`.

## Step 3: add the workflow

1. Create `.github/workflows/cycles.yml`:

   ```yaml
   name: Cycles
   on: pull_request
   permissions:
     contents: read
     pull-requests: write
   jobs:
     cycles:
       runs-on: ubuntu-latest
       timeout-minutes: 30               # a script that loops forever still ends
       steps:
         - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
           with:
             persist-credentials: false  # no token in .git/config for the PR's build
         - name: Install clang, llvm and the RISC-V target
           run: |
             sudo apt-get update
             sudo apt-get install -y clang llvm
             rustup target add riscv64imac-unknown-none-elf
         - run: make cycles-config       # tests write mocks, scan writes cycles.json
         - uses: luongthanhtung03/ckb-cycles-action@v1
           with:
             build: make build
             base-config: head
             fail-above: 5
             toolchain: rustc -V
   ```

2. Commit steps 1 to 3 and push them to your default branch (or open them as
   the first pull request: it gets a report too).

   ```bash
   git add tests/src/lib.rs tests/src/tests.rs Makefile .gitignore .github/workflows/cycles.yml
   git commit -m "Cycle report on pull requests"
   git push
   ```

The inputs that matter:

| Input | What it does |
|---|---|
| `build` | The command that builds your contracts. The Action runs it twice: in the PR checkout and in a checkout of the PR's base. |
| `base-config: head` | Your `cycles.json` is generated in the step before, so the base checkout has none. `head` replays the PR's scenarios with the base's binaries: same transactions on both sides, only the code differs. |
| `fail-above` | Fail the check when a script group grows by more than this percent, or when a group that accepted on the base rejects now. Leave it out to never fail on growth. |
| `toolchain` | Optional. Its output (`rustc 1.x.y ...`) is written into each report, so you can see if both sides were built the same way. |

Two more you may want: `informational: true` turns every failure from the
report into a warning (a failing build still fails), and
`fail-on-result-change: true` fails on any result change, including new tests
that are meant to be rejected, so leave it off if you have those.

## Step 4: open a pull request and read the report

1. Change a contract on a branch, push it and open a pull request:

   ```bash
   git switch -c try-cycles
   # edit contracts/<your-contract>/src/main.rs
   git commit -am "Try the cycle report"
   git push -u origin try-cycles
   ```

2. Wait for the **Cycles** check. The report appears as a comment on the pull
   request, and in the job summary (Actions tab, the run, **Summary**). Each
   push updates the same comment.

A pull request that adds a 20,000-step loop to the generated `my-lock`, with
`fail-above: 5`:

> ### Cycle report
>
> 1 over the 5% threshold, 1 of 1 script group changed (`c753dc9` → `0f3aad8`).
>
> | Scenario | Group | Script | Base | Head | Δ | Δ% | |
> |---|---|---|---:|---:|---:|---:|---|
> | tests.test\_my\_lock | `input.0.lock` | my-lock | 7,248 | 167,287 | +160,039 | +2208.04% | **over 5%** |
>
> <details><summary>Functions in tests.test_my_lock · <code>input.0.lock</code> (my-lock): 1 function changed</summary>
>
> | Function | Base self | Head self | Δ |
> |---|---:|---:|---:|
> | \_\_ckb\_std\_main | 72 | 160,096 | +160,024 |
>
> </details>

What each column means:

| Column | Meaning |
|---|---|
| Scenario | The test the transaction came from (`tests.test_x` is `tests::test_x`). |
| Group | The script group: `input.0.lock` is the lock script of input 0 (and every input with the same lock); `output.1.type` is the type script of output 1. |
| Script | Your contract's name when `cycles.json` knows it, otherwise the start and end of the script's code hash (for example ckb-testtool's always-success lock). |
| Base, Head | Cycles on the PR's base and on the PR. `—`: the group did not exist on that side. A number with `(exit 7)`: the script rejected with exit code 7 after that many cycles. |
| Δ, Δ% | Head minus base, in cycles and in percent. |
| last | What needs attention: `over 5%`, `RESULT CHANGED: ok → exit 7 (accepted on the base, rejects now)`, `NEW, DOES NOT ACCEPT: exit 5`, `new`, `REMOVED`, `NOT COMPARED: ...`. Rows with a note come first, in bold. |

Under the table, a folded block per changed group lists the functions whose
own cycles changed (from `--functions` in step 2). Groups that did not change
are folded under "unchanged groups". The small lines at the end name the
ckb-debugger, toolchain and ckb-cycle-tools that measured each side.

When the check fails, the comment says why: a group over the threshold, a
group that accepted and now rejects, or a scenario that could not run. With
`informational: true` the same report is a warning and the check stays green.

## Optional

### Pull requests from forks

In the setup above, the PR's build runs in the job that holds the token that
can comment. That is fine for branches of your own repository. For pull
requests from forks, use two workflows: one measures with a read-only token,
the other posts the comment and never runs code from the PR. Copy both files
from the example repository's
[`examples/fork-safe/`](https://github.com/luongthanhtung03/ckb-cycles-example/tree/main/examples/fork-safe)
into `.github/workflows/`, replacing `cycles.yml`, and add the install step
from step 3 before `make cycles-config`. Comments start once
`cycles-comment.yml` is on the default branch. The
[README](../README.md#pull-requests-from-forks-pull_request-measures-workflow_run-posts)
explains the split.

### Pin the Action by commit

`@v1` moves to each new `v1.x.y`. To pin one release, use its commit:

```bash
git ls-remote https://github.com/luongthanhtung03/ckb-cycles-action 'refs/tags/v1.0.0^{}'
```

and write `uses: luongthanhtung03/ckb-cycles-action@<that sha> # v1.0.0`.

### Which functions changed (pending)

`--functions` in step 2 already records each contract's costliest functions,
and the comment lists the ones whose cycles changed. A differential flamegraph (base against head, in one picture) comes with
ckb-cycle-tools 1.9.0, which is not released yet. This guide will say how to
turn it on when it is.

## Troubleshooting

| You see | Cause and fix |
|---|---|
| `Cannot find clang of version 16+!` in `make build` | The runner has no unversioned `llvm-strip`. Keep the `apt-get install -y clang llvm` step from step 3. |
| `scripts/find_clang: Permission denied`, then `Clang compiler not found` | The script lost its executable bit, usually because the project was committed from Windows. Run `git update-index --chmod=+x scripts/find_clang` and commit. The PR's checkout and the base's both need it. |
| `can't find crate for 'core'` (`riscv64imac-unknown-none-elf`) | The RISC-V target is missing. Keep `rustup target add riscv64imac-unknown-none-elf` (or run `make prepare` locally). |
| `Binary ".../build/release/..." is missing!` in a test | The tests ran before `make build`. Run `make cycles-config`, which builds first. |
| `error: --functions needs a <name>.debug (an unstripped build) beside a binary the tests deploy` | `build/release` has no `<name>.debug`, so it was not built by the template's `make build`. Rebuild with `make build`, or drop `--functions` from the Makefile line. |
| `could not post the cycle report comment (read-only token?)` | The workflow lacks `pull-requests: write`, or the PR comes from a fork (its token is read-only). Add the permission, or use the fork setup above. The table is still in the job summary. |
| `the build failed on the base commit` | `make build` fails on the PR's base, so the base has nothing to compare. Every group shows `NOT COMPARED` and a threshold fails the check. Fix the base, or set `informational: true` for that PR. |
| `NOT COMPARED: ...` on a PR that adds a contract | The base did not build that contract, so its groups have nothing to compare against, and a threshold fails on them. Set `allow-removed: true`, or accept the failure on that one PR. |
| `install ckb-debugger yourself on ...` | The job does not run on Linux x86_64. Use `runs-on: ubuntu-latest`, or put `ckb-debugger` on PATH in an earlier step. |
| `git fetch` of the base fails in a private repository | With `persist-credentials: false` the Action's fetch has no credentials. Add `fetch-depth: 0` under the checkout's `with:`. |

The outputs above come from a fresh ckb-script-templates workspace
(`cargo generate`, then `make generate`) on Linux, with Rust 1.95, clang 19
and ckb-debugger 1.1.2: steps 1 and 2 as written, and the Action's base/head
comparison run by hand with the same commands it runs.
