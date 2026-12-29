# Video script: from an empty workflow to a report on a PR

A 4 to 6 minute screen recording that follows [setup-guide.md](setup-guide.md)
on a fresh ckb-script-templates project. One terminal, one editor, one browser
tab on GitHub. Cut out compile and CI waits (jump cuts); say so on screen.

## Before recording

- Linux or macOS (on Windows: WSL with Ubuntu 24.04, working in the WSL home
  directory, not under `/mnt/c`) with Rust, the RISC-V target, clang 16+ with
  its LLVM tools and a C compiler (`build-essential clang llvm` on Ubuntu),
  make, Node 20+, `cargo-generate`, and `ckb-debugger` 1.1.2 on PATH (the
  guide's prerequisites).
- `luongthanhtung03/ckb-cycles-action@v1` points to v1.1.1 (ckb-cycle-tools
  1.9.2; see RELEASE.md).
- Make the project off camera, so the video starts from it:

  ```bash
  cargo generate gh:nervosnetwork/ckb-script-templates workspace --name cycles-demo
  cd cycles-demo
  make generate CRATE=my-lock
  make prepare          # rustup target add riscv64imac-unknown-none-elf
  make build test
  ```

- Create an empty public GitHub repository `cycles-demo`, push `main` to it.
  It has no `.github/workflows/`. Public, so the inline flamegraph (optional
  shot) can show.
- Do one dry run on a throwaway repository to time the Cycles check.
- The `make build test` above also warms the build cache, so the on-camera
  build is quick (the first one took about 4 minutes on 4 cores). Run
  `npx -y -p ckb-cycle-tools@1.9.2 ckb-cycles --version` once too, so `npx`
  does not download on camera.
- Terminal font 18pt or larger, a light theme, browser zoom 125%. Hide
  notifications, tokens and other repositories.
- Have the guide open in a second tab to copy from.

## Shot list

| Time | Shot | On screen | Say (short) |
|---|---|---|---|
| 0:00-0:15 | Browser: the `cycles-demo` repository | File list: `contracts/my-lock`, `tests/`, `Makefile`. Click the Actions tab: no workflows. | "A fresh ckb-script-templates project. No workflows. In four steps every pull request gets a cycle report." |
| 0:15-0:45 | Editor: `tests/src/lib.rs` | Scroll to the end, paste the `verify_tx` helper from step 1. Save. | "Step 1. The tests already build transactions. This helper also writes each one to a file when `CKB_CYCLES_MOCKS` is set." |
| 0:45-1:00 | Terminal | `perl -0pi -e 's/context\s*\.verify_tx\(&tx,/crate::verify_tx(&context, &tx,/g' tests/src/tests.rs` then `git diff tests/src/tests.rs` | "One command points the tests at it. Same return value, so the tests do not change." |
| 1:00-1:20 | Editor: `Makefile` | Paste the `cycles-config` and `cycles` targets after `test:`. Save. Terminal: `echo /cycles.json >> .gitignore` | "Step 2. A Makefile target: build, run the tests with the variable set, and `ckb-cycles scan` writes cycles.json." |
| 1:20-1:50 | Terminal | `make cycles`. Jump cut through the test build. Stop on `cycles.json: 1 scenario(s), 1 binary (my-lock)` and the table (`tests.test_my_lock  input.0.lock  my-lock  ok  7,187`; a few cycles off with another Rust or clang). | "One scenario per test. The lock of input 0 costs about seven thousand cycles. The last line names its costliest functions." |
| 1:50-2:30 | Editor: new file `.github/workflows/cycles.yml` | Paste the YAML from step 3. Highlight `build`, `base-config: head`, `fail-above: 5`, `toolchain` one by one. | "Step 3. The workflow. `build` runs on the PR and on its base. `base-config: head` replays the PR's tests with both builds. `fail-above: 5` fails the check when a script grows by more than five percent. `toolchain` writes the Rust version into the report." |
| 2:25-2:40 | Terminal | `git add tests/src/lib.rs tests/src/tests.rs Makefile .gitignore .github/workflows/cycles.yml`, `git commit -m "Cycle report on pull requests"`, `git push` | "Commit and push to main." |
| 2:40-3:05 | Editor, then terminal | `git switch -c try-cycles`. In `contracts/my-lock/src/main.rs` add the loop below to `program_entry`. `git commit -am "Try the cycle report"`, `git push -u origin try-cycles`. | "Step 4. A change that makes the lock do more work." |
| 3:05-3:15 | Browser | Open the pull request from the banner. The **Cycles** check starts. Jump cut (on-screen text: "CI, about N min, cut", N from the dry run). | "The check builds both sides, so I have cut the wait." |
| 3:15-3:55 | Browser: the PR conversation | The comment: summary line, the row for `tests.test_my_lock` (about 7,187 → 167,226, about +2226%; the runner's Rust can move these a little) and **over 5%**. Unfold the functions block: `__ckb_std_main` about +160,024, and the differential flamegraph it names. The check is red. | "The comment shows base, head and the change for each script group. This one grew past five percent, so the check fails." |
| 3:55-4:20 | Browser: Actions run, **Summary**, Artifacts | The same table in the job summary. Point at the footer lines (ckb-debugger, toolchain, ckb-cycle-tools). Download `ckb-cycles-flamegraphs`, open the SVG. | "The same table is in the job summary, with the tools that measured both sides. The run keeps a differential flamegraph: red where cycles rose." |
| 4:20-5:05 | Optional. Editor, terminal, browser | Replace `cycles.yml` with the two-job YAML from the guide's "The flamegraph in the comment", commit, push to `try-cycles`. Jump cut. The same comment now shows the flamegraph. | "With two jobs the flamegraph shows in the comment itself. The job that builds the PR stays read-only. Public repositories only." |
| 5:05-5:25 | Browser: the guide | Scroll to "Optional": forks, pinning, the flamegraph in the comment, troubleshooting. | "For pull requests from forks there is a two-workflow setup. All of it is in the setup guide in the repository." |

Total about 5:25 (about 4:40 without the optional shot). If it runs long, drop
the optional shot first.

## The change for step 4

Replace the body of `program_entry` in `contracts/my-lock/src/main.rs`:

```rust
pub fn program_entry() -> i8 {
    ckb_std::debug!("This is a sample contract!");
    let mut x: u64 = 1;
    for i in 0..core::hint::black_box(20_000u64) {
        x = x.wrapping_mul(31).wrapping_add(i);
    }
    if core::hint::black_box(x) == 42 { 1 } else { 0 }
}
```

The test still passes, and the lock's cycles go from 7,187 to 167,226
(+2226.78%, measured locally with Rust 1.101.0; another build can move them
by a few cycles), far over the 5% threshold.

## After recording

- Check that no token, e-mail or other repository is visible.
- Upload, and link the video and the `cycles-demo` pull request from the
  Spark update.
