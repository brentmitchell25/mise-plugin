## Scaling Tasks: Matrix, Shards, Remote Execution (Experimental)

**Contents**

- [Matrix Runs](#matrix-runs)
- [Sharding (--shard)](#sharding---shard)
- [Remote Execution (--on)](#remote-execution---on)

> The usage-field rule in `SKILL.md` applies to every task example in this file.

All three need `experimental = true`.

### Matrix Runs

Since **2026.12.9** a task runs once per combination ("cell") of tool versions.

```toml
[settings]
experimental = true

[tasks.test]
run = "pnpm test"
matrix = { node = ["20", "22"], pnpm = ["9", "10"] }   # 4 cells
```

- Order is as written, first tool slowest. Cells run in parallel up to `--jobs`; output prefix is `[test node@20 pnpm@9]`; each cell sets `MISE_TASK_MATRIX` (`node@20 pnpm@9`).
- A cell's versions replace those tools in the task's toolset; missing versions are installed. Dependencies run once, before any cell; a dependency with its own matrix runs all its cells first.
- Cells share the working directory: name per-cell outputs, or use `-j1`.
- First failing cell stops the run; `--continue-on-error` runs all. Report entries carry `"matrix": {"node": "20"}`.
- Each cell has its own artifact-cache key (by version **as written**: `22` and `lts` are separate entries).
- A tool excluded by the `enable_tools`/`disable_tools` settings can't be a matrix tool (error).
- Works in `#MISE matrix={jq=["1.7.1","1.8.1"]}` headers, task templates and `[monorepo.task_defaults]`.

```bash
mise run --matrix node=22 test          # one cell
mise run --matrix node=20,22 lint       # task without a matrix
mise run --matrix-json test             # {"include":[{"node":"20"},{"node":"22"}]}
```

`--matrix` (repeatable, before the task name) replaces the listed versions of that tool or adds the tool, for named tasks only. `--matrix-json` runs nothing and prints GitHub Actions `strategy.matrix` JSON; named tasks must share one matrix, and it errors when none has one:

```yaml
jobs:
  cells:
    runs-on: ubuntu-latest
    outputs:
      matrix: ${{ steps.cells.outputs.matrix }}
    steps:
      - uses: actions/checkout@v7
      - uses: jdx/mise-action@v5
      - id: cells
        run: echo "matrix=$(mise run --matrix-json test)" >> "$GITHUB_OUTPUT"
  test:
    needs: cells
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix: ${{ fromJSON(needs.cells.outputs.matrix) }}
    steps:
      - uses: actions/checkout@v7
      - uses: jdx/mise-action@v5
      - run: mise run --matrix node=${{ matrix.node }} test
```

### Sharding (--shard)

Since **2026.12.10**, `mise run --shard K/N <task>` splits the files in a task's `shard` field across N CI jobs.

```toml
[tasks.test]
shard = ["tests/**/*_test.py"]      # string or array; `!` excludes; relative to the task dir
run = "pytest $MISE_SHARD_FILES"
```

- The task gets `MISE_SHARD_FILES` (one relative path per line) and `MISE_SHARD` (`2/4`). Files are sorted by path and dealt in turn (counts differ by at most one; no timing balance). Paths with spaces: `printf '%s\n' "$MISE_SHARD_FILES" | tr '\n' '\0' | xargs -0 pytest`.
- A shard with no files **skips** the task; patterns matching no files at all **fail** the run. `K/N` needs `1 <= K <= N`.
- Tasks without `shard` (dependencies too) run in full in every shard.
- A shard run ignores source freshness and the artifact cache, and leaves the task stale for the next full run.
- With `--affected`: `--affected` decides whether the task runs, `--shard` slices the full list.
- Without `--shard` the variables are empty/unset. Declaring `shard` needs `experimental` even then.
- Works in `#MISE shard=["tests/*"]` headers, templates and `[monorepo.task_defaults]`.

### Remote Execution (--on)

Since **2026.12.10**, `mise run --on <host> <task>` runs the task's commands on another machine over SSH: it sends the files selected by `sources`, runs with the project's tools, streams output, and copies declared `outputs` back. Docs: `https://mise.jdx.dev/tasks/remote-execution.html`.

```toml
[tasks.build]
run = ["npm ci", "npm run build"]
sources = ["package.json", "package-lock.json", "src/**"]
outputs = ["dist"]

[bootstrap.remote.hosts.build-box]   # optional; or name any SSH destination (ci@host)
host = "build.example.com"
user = "ci"
identity_file = "~/.ssh/build-box"
install_mise = true                  # keep mise on the host between runs
```

```bash
mise run --on devbox build
```

**Requirements:** controller on Linux/macOS with OpenSSH; host has `sh`, `cksum`, `mktemp`, `tar`, `uname` (`ps`, `awk` to kill on timeout). No Windows on either side. **Every** task that runs, dependencies included, declares `sources`.

**Refused before connecting** (also with `--dry-run`): no `sources`; `raw`/`interactive`/`--raw`; `secrets`/`--secrets`; `run` entries with `{task}`/`{tasks}`/`{parallel}` (use `depends`); `matrix`; `daemons`; global tasks; dirs/sources outside the project; `depends = ["VAR=x t"]`; `--allow-*`/`--deny-*`, `--shell`, `--tool`, `--flake`/`MISE_FLAKE`. A `[flake]` shell from `mise.toml` is prepared on the host: list `flake.nix`, `flake.lock`, and the files they read in `sources`, or pass `--no-flake`.

**Sent:** source files (plus a file task's script), loaded project config, `mise.lock` and its `.mise/locks/` graphs (**2026.12.11**; a graph URL with credentials stops the run), and direct dependencies' outputs. Nothing else: nothing from `.git` (2026.12.18: not even through a symlink or separate git dir; a symlink into it arrives dangling), no global config, no shell env except names in `cache.env` (and `global_env` for cached tasks). `pass_through_env` and secrets are not sent; a `_.file` dotenv must be in `sources`.

**Returned:** declared `outputs` replace the local ones on success (an output the task didn't produce is removed; `!` exclusions are kept). Undeclared writes are discarded. The temp dir under the host's `/tmp` is deleted after the run; installed tools and downloads stay.

- Freshness and artifact-cache lookup happen locally; a remote result is recorded as fresh but **not stored** in the artifact cache.
- A host with a different OS/arch warns: outputs are that platform's binaries (`--force` rebuilds locally).
- `retry`/`--retry` count locally; each attempt reruns on the host.
- One host per run; no persistent workspace.
