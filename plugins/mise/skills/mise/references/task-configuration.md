## Task Configuration Reference

**Contents**

- [All Task Fields](#all-task-fields)
- [Retries (retry)](#retries-retry)
- [Per-Task enable_tools](#per-task-enable_tools)
- [Built-in Shell (shell = "mise")](#built-in-shell-shell--mise)
- [Structured run Array](#structured-run-array)
- [Structured depends with Args/Env](#structured-depends-with-argsenv)
- [Task Locks (lock)](#task-locks-lock)
  - [Lock Pools (task.lock_pools)](#lock-pools-tasklock_pools)
- [Task Templates (extends)](#task-templates-extends)
- [Global Task Configuration](#global-task-configuration)
- [Task-Scoped Secrets (Experimental)](#task-scoped-secrets-experimental)

> The usage-field rule in `SKILL.md` applies to every task example in this file.

### All Task Fields

#### Core Execution

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `run` | `string \| string[] \| ({task: string, args?: string[], env?: object} \| {tasks: string[]} \| {parallel: string[]} \| string)[]` | — | Command(s) to execute. The only required property. Shorthand task arrays may mix entries: `tasks.ci = [{ task = "lint" }, "echo done"]` (2026.10.7). `{ parallel = [...] }` runs inline scripts concurrently (2026.12.0) — see [Structured run Array](#structured-run-array). |
| `run_windows` | same as `run` | — | Windows-specific override. **`run_windows = []` skips the task on Windows** (2026.10.18). |
| `file` | `string` | — | External script path (local, HTTP, or Git URL) |
| `shell` | `string` | `task_config.shell`, else `sh -o errexit -c` (Unix) / `cmd /c` (Windows) | Interpreter. E.g., `"bash -c"`, `"node -e"`. The exact value `"mise"` selects the [built-in shell](#built-in-shell-shell--mise) (2026.12.10, experimental), the only value a file task can use (`#MISE shell="mise"`). Since 2026.9.3, *simple* inline commands on Unix (`node build.js`) run **directly without `sh`** unless a `shell` is set explicitly, or the command uses shell syntax, builtins, or sandboxing. |
| `usage` | `string` | — | Usage spec for arguments/flags. TOML-tasks only. |

| `retry` | `integer` | `0` | **2026.12.9, experimental.** Rerun failed commands up to N more times. See [Retries](#retries-retry). |
| `shard` | `string \| string[]` | — | **2026.12.10, experimental.** Files that `mise run --shard K/N` splits. See [Sharding](scaling-tasks.md#sharding---shard). |

#### Metadata

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `description` | `string` | — | Task help text |
| `alias` | `string \| string[]` | — | Alternative name(s) |
| `tags` | `string \| string[]` | — | **2026.11.2.** Labels for selecting tasks with `mise run --tag` / `mise tasks ls --tag` (see [Select Tasks by Tag](running-tasks.md#select-tasks-by-tag)). Works in `#MISE tags=["test"]`. Shown by `mise tasks info` and `tasks ls --json`. |
| `hide` | `bool` | `false` | Exclude from listings |

#### Dependencies

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `depends` | `string \| {task?, tag?, args?, env?, optional?} \| (string \| string[] \| {task?, tag?, args?, env?, optional?})[]` | — | Tasks to run BEFORE. An inner `string[]` is `[task, ...args]` (non-empty). A **single table** is accepted (2026.10.7): `depends = { task = "build", args = ["x"] }`. `{ tag = "lint" }` / `{ tag = ["test", "slow"] }` depends on every task with that tag (2026.11.9; see [Tag Dependencies](task-dependencies.md#tag-dependencies)). Parallel by default. |
| `depends_post` | same as `depends` | — | Tasks to run AFTER this task. Runs if the parent **started** (even if it failed), but is **skipped when a regular dependency fails** before the parent starts. Since **2026.12.3** a failed run starts no new tasks except the `depends_post` it owes (at any depth), and that cleanup runs to its end even if another task fails meanwhile; a post-dependency's own `depends` work like any others — if one fails, that post-dependency is skipped and the other cleanups still run. |
| `wait_for` | same as `depends` | — | Wait for tasks without adding them as deps. A `wait_for` naming a **nonexistent task errors** unless `optional = true`. |

#### Environment & Tools

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `env` | `table` | — | Task-specific env vars (**NOT passed to depends**). Supports sops/age-encrypted values and `_.file`. Values can read the task's own `vars` (`{{ vars.region }}`, 2026.11.15). |
| `pass_through_env` | `string[]` | — | **Experimental.** Ambient env vars (wildcards allowed) passed through **without** affecting the cache key (tokens, CI vars). Only matters under env sandboxing (`deny_env`/`deny_all`/`allow_env`) — without it every ambient var passes anyway. |
| `tools` | `table` | — | Tools to install before running. `run` can reference them with `{{ tools.jq.path }}` (2026.11.15). |
| `enable_tools` | `string[]` | unset (all `[tools]`) | **2026.12.10.** Put only these `[tools]` entries on the task's `PATH` and in its cache key. See [Per-Task enable_tools](#per-task-enable_tools). |
| `matrix` | `{tool: string[]}` | — | **2026.12.9, experimental.** Run once per combination of tool versions. See [Matrix Runs](scaling-tasks.md#matrix-runs). |
| `packages` | `{name: version}` | — | **2026.12.15, experimental.** Native libraries for this task; needs a lock entry (`mise lock`). See Native Packages (`mise-tools` skill, `references/packages.md`). |
| `vars` | `table` | — | Task-local vars that override `[vars]` |
| `daemons` | `bool \| string \| {name, stop?} \| (string \| {name, stop?})[]` | `false` | **Experimental (2026.9.12+).** Project daemons that must be running and ready before the task body runs. `true` = every daemon in this project's `[daemons]`; names resolve in the task's own project config. `{ name = "api", stop = "after" }` (2026.12.16; `"after"` is the only value, other keys are a parse error) stops that daemon when the whole run ends, however it ends, if the run started it; overlapping runs share it and the last one stops it (2026.12.20). See [Tasks That Require Daemons](daemons.md#tasks-that-require-daemons). |
| `secrets` | `string \| string[]` | — | **Experimental (2026.10.4).** fnox keys (`^[A-Za-z_][A-Za-z0-9_]*$`) granted to **this task only** — never inherited by `depends`, `depends_post`, or `run = [{ task }]` subtasks. Needs top-level `[secrets.fnox]` and `experimental = true`. See [Task-Scoped Secrets](#task-scoped-secrets-experimental). |
| `mise_env` | `string` | — | **2026.12.17.** Config environments whose files give this task its `env`, `vars`, and `tools`, as `mise -E` would; see below. |

**`mise_env`** picks the environment per task, so `mise run test` behaves like `mise -E test run test`:

```toml
[tasks.test]
mise_env = "test"      # or "ci,test"; a literal string, not a template
run = "rspec"          # env from mise.test.toml, MISE_ENV=test
```

- Applies to `run` and `skip_if`, and **replaces** any `-E`/`MISE_ENV`. `depends`, `depends_post`, and `run = [{ task }]` subtasks keep their own environment.
- It does not load other task definitions: tasks, `[settings]`, and `[tool_alias]` backends in `mise.test.toml` are ignored.
- Works in `#MISE mise_env="test"` headers, task templates, and `[monorepo.task_defaults]`. Added to a file task by a `[tasks.<name>]` block, it affects `run`, `skip_if`, and `dir`, while `description`, `sources`, and other fields rendered at script load keep the invocation's values.
- Setting `MISE_ENV` in the task's `env` is different: config files are already chosen, so only the command and nested `mise` see it.

#### Execution Context

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `dir` | `string` | `{{config_root}}` | Working directory. Use `{{cwd}}` for user's cwd. |
| `raw` | `bool` | `false` | Direct stdin/stdout connection. Takes an **exclusive lock per command** (nothing else runs alongside each of its commands; other tasks can run between them). Does **not** set jobs=1 — that is `mise run --raw`. Bypasses redactions and the artifact cache; not stopped by the whole-run timeout. |
| `raw_args` | `bool` | `false` | Pass all args verbatim including `--help`/`-h` to underlying command |
| `interactive` | `bool` | `false` | Exclusive lock held from the task's first to its last script command — every other task waits (verified; the schema description saying others "still run in parallel" is wrong). The lock is **released while a `{ task }`/`{ tasks }` run step executes**. Bypasses redactions and the artifact cache. |
| `lock` | `bool \| string \| {name, count?, if_pool?} \| (string \| {name, count?, if_pool?})[]` | — | **2026.11.0 (stable).** Named resources held while the task's commands run; other runs needing the same lock wait. Slot counts (`count`) 2026.11.9, `if_pool` 2026.11.11. See [Task Locks](#task-locks-lock). |
| `skip_if` | `string` | — | **2026.10.10.** Shell command run **after `depends`, before `confirm`**, in the task's dir/shell/env/sandbox. **Exit 0 ⇒ the task is skipped** (prints `[x] skip_if condition met, skipping`) and counts as success; any other exit runs the task. Output discarded, no stdin, no `secrets`; shares the task `timeout` (failure to start / timeout ⇒ task fails). Tera-rendered (`usage.*` available); works in `#MISE` headers. `--force` bypasses it; `--dry-run` prints `skip_if: … (not checked: dry run)`. A skipped task does **not** invalidate dependents. |

#### Output Control

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `output` | `"prefix" \| "interleave" \| "keep-order" \| "replacing" \| "summary" \| "timed" \| "quiet" \| "silent"` | inherits `task.output` | **Per-task output style** (2026.7.6+; `summary` 2026.11.2). Orthogonal to `quiet`/`silent`. |
| `quiet` | `bool` | `false` | Suppress mise's own chatter (echoed command). **No longer changes the output style.** |
| `silent` | `bool \| "stdout" \| "stderr"` | `false` | Suppress all/specific task output |

#### Freshness & Caching

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `sources` | `string \| string[]` | — | Input files (globs, `{a,b}` braces, `!` exclusions, `@group:name` refs, `!@gitignore` to drop git-ignored untracked files — 2026.11.10, see [Freshness](task-dependencies.md#freshness-with-sourcesoutputs)) |
| `outputs` | `string \| string[] \| {auto: bool}` | `{auto: true}` (if `sources` set) | Generated files. Supports ordered `!` exclusions. `outputs = []` enables result-only caching; without `cache` it makes the task run every time. `{ auto = false }` is accepted and means the same as unset (2026.10.8). |
| `cache` | `{enabled, audit, sandbox, env, command_inputs}` | `{enabled=false, audit=false, sandbox=false, env=[], command_inputs=[]}` | **Experimental.** Task output artifact cache — see [Task Output Caching](task-caching.md#task-output-caching-experimental). `sandbox = true` (2026.11.14, Linux-enforced) confines a cached task to its declared inputs — see [Cache Sandbox](task-caching.md#cache-sandbox-cachesandbox). |
| `rust_cache` | `bool \| {enabled?, verify?}` | `false` | 🔴 **Deprecated NO-OP** (removal 2027.8.14); an enabled value prints a migration warning. Use [mbx](task-caching.md#rust-compiler-action-cache--removed-rust_cache-is-a-no-op). |
| `watch` | `{no_vcs_ignore: bool}` | — | `no_vcs_ignore = true` watches sources excluded by `.gitignore` (2026.8.0+) |

#### Safety & Sandboxing

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `confirm` | `string \| {message, default?, yes?, no?}` | — | Prompt before running. `default` (optional since 2026.10.3, defaults to yes) accepts `yes`/`no`/`y`/`n`/`true`/`false`; `yes`/`no` are display labels (2026.10.3). All support Tera with `usage.*`. **Guards only `run`, not `depends`.** `-y/--yes` skips it; with **no TTY at all** (CI, agent shells) it fails: `task requires confirmation but there was nobody to ask; pass --yes to accept`. |
| `deny_all` | `bool` | `false` | Block reads, writes, network, and env inheritance |
| `deny_read` / `deny_write` / `deny_net` / `deny_env` | `bool` | `false` | Individual sandbox blocks |
| `deny_unix` | `bool` | `false` | **2026.11.9.** Block Unix-socket connections except those in `allow_unix`. **Linux 7.1+ only** — older kernels and macOS fail before the task runs; Windows warns and runs unrestricted. Not implied by `deny_all`. See [Unix Sockets](sandboxing.md#unix-sockets-deny_unix--allow_unix) |
| `allow_read` / `allow_write` | `string[]` | — | Path allowlists |
| `allow_net` | `string[]` | — | Host allowlist |
| `allow_unix` | `string[]` | — | **2026.11.9.** Sockets (or directories of sockets) a task may connect to; implies `deny_unix`. Same platform support |
| `allow_env` | `string[]` | — | Env var allowlist (wildcards: `NODE_*`) |

These are **flat top-level task fields**, not a nested `sandbox` table. In a `#MISE` header a mistyped `confirm`, `lock`, `cache`, `extends`, `deny_*`, or `allow_*` value is an **error** (an allow list turns on its matching deny; 2026.11.14), and so is any `#MISE` line that isn't valid TOML, such as `#MISE deny_net=` with no value — it used to be skipped, so the task ran unrestricted. Other wrong-typed header fields only warn and are ignored.

> 🔴 **`redactions` is NOT a task field.** `[tasks.x] redactions = [...]` is a hard parse error (`unknown field 'redactions'`). It is a **top-level** key only — see [Redactions](task-dependencies.md#redactions-experimental).

#### Timeout & Inheritance

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `timeout` | `string` | — | Max duration **per command** (each `run` entry, and the file-task script — verified: `run = ["sleep 1.5","sleep 1.5"]` with `timeout = "2s"` succeeds); a `{ task = … }` step uses the referenced task's own timeout. The global `task.timeout` is a **whole-run** limit — when both apply the shorter wins; `--timeout` overrides. Tera supported. On expiry: SIGTERM, then SIGKILL after 5s (Windows: Ctrl+C, 5s grace, then tree kill). A timed-out task **fails even if it exits 0** (2026.10.2). Accepted in `#MISE` headers since 2026.10.14. |
| `extends` | `string` | — | Name of a `[task_templates.*]` entry to inherit from (single string; no multiple inheritance) |

### Retries (`retry`)

Added **2026.12.9**, **experimental** — with `experimental` off, a task with `retry` above 0 errors.

```toml
[tasks.test]
run = "cargo test"
retry = 2            # up to 3 attempts
```

- A task that fails and then passes counts as success but is reported **flaky**: listed at the end of the run, status `flaky` in `--report-file`, and full output under `--output summary`.
- `mise run --retry N` overrides every task's `retry`; `--retry 0` turns retries off.
- Each attempt reruns all `run` entries with the same env and locks. `timeout` applies per attempt, `mise run --timeout` to all attempts together.
- Not retried: stopped tasks (Ctrl-C, run timeout, sibling failure), `interactive` tasks, and tasks whose `run` starts other tasks or `parallel` scripts.
- Works in `#MISE retry=2` headers, task templates (a task's `retry = 0` overrides), and `[monorepo.task_defaults]`.

### Per-Task `enable_tools`

Added **2026.12.10** (stable). Narrows `[tools]` for one task, so bumping a tool it never calls doesn't invalidate its cache:

```toml
[tasks.lint-shell]
enable_tools = ["shellcheck"]
run = "shellcheck scripts/*.sh"
```

- The task's own `tools`, matrix tools, and `--tool` are always included. `[]` means none of the config's tools.
- Name tools as `[tools]` does (`shellcheck` doesn't match `aqua:koalaman/shellcheck`); unmatched names warn. List a backend's runtime too (`node` for `npm:prettier`). It doesn't apply to dependencies.
- ⚠️ This is not isolation: tools already on the inherited `PATH` or behind shims still run, and aren't in the cache key.
- The file defining the task is always in its cache key, so this saves cache misses only when tool versions live in another file (`.tool-versions`, `conf.d`).
- ⚠️ A value of the wrong type in a `#MISE` header only warns, and the task then runs with **all** tools.

### Built-in Shell (`shell = "mise"`)

Added **2026.12.10**, **experimental**. mise runs the script itself with [`deno_task_shell`](https://github.com/denoland/deno_task_shell), identically on Linux, macOS, and Windows, with no bash needed. Opt in per task (`shell = "mise"`), per project (`[task_config] shell = "mise"`), per run (`mise run --shell mise build`), or per file task (`#MISE shell="mise"`). Docs: `https://mise.jdx.dev/tasks/builtin-shell.html`.

| Supported | |
|-----------|---|
| Operators | `;` `&&` `\|\|` `&` `\|` `\|&` `!`, subshells `( )` |
| Redirects | `>` `>>` `<` `2>&1` `&>` (`/dev/null` on Windows too); one per command |
| Expansion | `$NAME`, `$?`, `$(...)`, backticks, `~`, `{a,b}`, globs including `**` |
| Builtins | `cat` `cd` `cp` `echo` `exit` `export` `unset` `head` `mkdir` `mv` `pwd` `rm` `set` `shopt` `sleep` `test` `true` `false` `:` `xargs` |

- **Parse errors:** `if`, `case`, `for`, `while`, `until`, here-docs, and the specials `$$` and `$#`.
- 🔴 **Silently different:** `${NAME}` and `${NAME:-x}` stay **literal**, so the usual `${usage_env?}` doesn't work — write `$usage_env`. `$((1+1))` isn't arithmetic, and `ls`, `grep`, `sed`, `source`, `trap`, `read`, and `wait` aren't builtins.
- Executable file tasks on Unix still run under their shebang unless `use_file_shell_for_executable_tasks` is set. Hooks, `postinstall`, and template `exec()` never use this shell.

### Structured `run` Array

Mix inline scripts with task references, including parallel sub-task execution:

```toml
[tasks.pipeline]
run = [
  { task = "lint" },                 # run lint (with its dependencies)
  { task = "build", args = ["--release"], env = { RUSTFLAGS = "-C opt-level=3" } },
  { tasks = ["test", "typecheck"] }, # run test and typecheck in parallel
  "echo 'All checks passed!'",       # then run a script
]
```

**Parallel inline scripts (2026.12.0, stable).** A `{ parallel = [...] }` entry runs several inline scripts at once; the step ends when all of them have finished, and the next entry starts after that:

```toml
[tasks.check]
run = [
  { parallel = ["cargo fmt --check", "cargo clippy"] },
  { parallel = ["cargo test", "cargo doc"] },
]
```

- Each script runs with the task's `dir`, `env`, `tools`, `shell`, `secrets`, and `usage_*` values (and inside its `cache.sandbox`, if set); `jobs` caps how many run at once. Scripts are named `[check#1]`, `[check#2]`, …, and output lines carry that label only in labelling styles such as `prefix` (see [Output Modes](running-tasks.md#output-modes))
- One failing script **stops the others** and fails the task; later `run` entries don't run. With `mise run --continue-on-error` the other scripts **finish**, and the task still fails (verified on 2026.12.0).
- Task arguments are **not appended** to parallel scripts — declare a `usage` spec and read `${usage_*}` (verified: `mise run check extra` drops `extra`).
- The task's `sources` check and cache entry cover the parallel scripts. They are not `depends` edges, so `mise tasks deps` doesn't show them. The step table takes no other keys.
- Use `{ tasks = [...] }` instead when the parallel work is already separate tasks with their own deps, sources, or caching.

### Structured `depends` with Args/Env

Pass arguments and environment variables to dependencies:

```toml
[tasks.deploy]
depends = [
  { task = "build", args = ["--release"], env = { RUSTFLAGS = "-C opt-level=3" } }
]
run = "./deploy.sh"
```

Shell-style inline env form also supported:
```toml
depends = ["NODE_ENV=test setup"]
```

Forward parent args via Tera `usage.*`:
```toml
[tasks.deploy]
usage = 'arg "<app>"'
depends = [{ task = "build", args = ["{{usage.app}}"] }]
run = 'echo "deploying {{usage.app}}"'
```

> Prefer this structured form for templated args. The string form `depends = ["build {{usage.app}}"]` runs fine, but `mise tasks validate` (2026.10.3) reports it as `missing-dependency` because it checks the unrendered name — a false failure if you validate in CI.

Wildcards work too: `depends = ["lint:*"]`.

**Optional dependencies (2026.7.17+):** `optional = true` runs all matches when present and is silently omitted when nothing matches. Invalid selectors still error. Works across `depends`, `depends_post`, and `wait_for`.
```toml
depends = [{ task = "lint:*", optional = true }]
```

**Conditional dependencies (2026.7.8+):** a dependency whose **templated name renders empty is skipped**, and empty templated dependency *args* are omitted.

**`wait_for` matching:** by name alone matches regardless of args/env; with explicit args/env it must match exactly.

Env vars passed to dependencies are scoped to that dependency only.

Templates in a dependency's `args`/`env` (and in a `run` entry's `env`) are rendered **once**, in the task that passes them — the receiving task gets plain text, so a directory name that looks like a template stays literal. `$VAR` references in a `VAR=value` prefix or an entry's `env` are expanded once, in the receiving task (2026.11.15).

### Task Locks (`lock`)

`lock` (2026.11.0, not experimental) serializes tasks that share a resource — a test database, a simulator, a migration — across separate `mise run` invocations, projects, and git worktrees. It uses OS file locks under `$MISE_STATE_DIR/task-locks/`, released when the process dies.

```toml
[tasks.test]
lock = "test-db"                       # machine-wide name, shared across projects — pick specific names
run = "pytest"

[tasks."e2e:ios"]
lock = ["ios-simulator", "test-db"]    # several resources
run = "./scripts/e2e-ios.sh"

[tasks.migrate]
lock = true                            # one run at a time across every worktree of this repo
run = "./scripts/migrate.sh"
```

| Value | Meaning |
|-------|---------|
| `"name"` / `["a", "b"]` | Machine-wide named locks. Names must be non-empty, contain no commas or control characters, and not end in `:<number>`. Several are taken in **sorted** order. |
| `{ name = "cpu", count = 4 }` | **2026.11.9.** Takes 4 slots of a lock with several (see [Lock Pools](#lock-pools-tasklock_pools)). Mixes with strings: `[{ name = "cpu", count = 4 }, "test-db"]` |
| `{ name = "xcode", if_pool = true }` | **2026.11.11.** Takes the lock **only on machines whose `task.lock_pools` declares that name**; elsewhere the task runs without it. Combines with `count` |
| `true` | A lock scoped to this task in this repo (`task:<hash>`), shared by all its worktrees |
| `false` / `[]` | No lock — turns off a lock inherited from a template |

Lock names are Tera templates, so a name can be scoped to one project instead of the whole machine: `lock = "package-lock-{{ config_root | hash(len=8) }}"` (renders e.g. `package-lock-f7a777b2`; an empty render is an error).

- **When it's taken:** after `depends` finish and after mise decides the task must run — a task skipped by `skip_if`, fresh `sources`, or a cache restore never waits. Held until the task's last command ends, including `{ task = … }` run steps.
- **Waiting:** the waiting task gives up its `--jobs` slot and prints `[t] waiting for lock L, held by <task> in <dir> (pid N, for 2.0s)`. Without a limit it waits forever; `mise run --lock-timeout 5m` or the `task.lock_timeout` setting fails it instead (`timed out after 5m waiting for lock L`). The task `timeout` clock starts once locks are held, but `mise tasks history` durations include the wait.
- **Nesting:** a nested `mise run` or `{ task }` step inherits the parent's locks and may add only locks that sort **after** the inherited ones (otherwise it fails, preventing deadlock). Two tasks in one run that share a lock run one after the other.
- **All or nothing:** a task takes its locks, its `--jobs` slot, and its share of the terminal together, and keeps them until it ends; tasks started by its `{ task }`/`{ tasks }` run steps run under that slot and take none of their own.
- **Terminal:** a locked task that isn't `interactive` shares the terminal, so its subtasks can't prompt (secrets prompts, interactive subtasks fail) — set `interactive = true` on the locked task if they must.
- The task sees `MISE_TASK_LOCKS` (comma list, sorted, inherited locks included; set only when the task holds a lock). `mise tasks info` (`--json` has a `lock` field since 2026.11.9) and `mise run --dry-run` show locks. Works in `#MISE lock="test-db"` headers. Templates pass `lock` down unless the task sets its own.

#### Lock Pools (`task.lock_pools`)

A lock is a pool of slots; by default every name has **one**. Give a name more slots once per machine in **global** config, and let each task take the share it needs (2026.11.9):

```toml
# ~/.config/mise/config.toml
[settings.task.lock_pools]
cpu = "8"        # whole numbers, written as strings
xcode = "2"
```

```toml
[tasks.lint]
lock = "cpu"                                       # one slot
run = "eslint ."

[tasks.test]
lock = [{ name = "cpu", count = 4 }, "test-db"]    # four slots + an exclusive lock
run = "pytest -n 4"

[tasks."build:ios"]
lock = { name = "xcode", if_pool = true }          # serialize only where a pool exists
run = "xcodebuild"
```

- `mise settings set task.lock_pools.cpu 8` / `mise settings unset task.lock_pools.cpu` edit one pool; `MISE_TASK_LOCK_POOLS=cpu=8,gpu=1` (or a JSON object) sets them for one command.
- A task gets **all** its slots or none, and waiters aren't queued in order. A `count` above the pool size is **lowered to it** — with no pool, `count = 4` takes the single slot (verified).
- Slots appear in `MISE_TASK_LOCKS` as `cpu`, `cpu:1`, `cpu:2`, … (why names can't end in `:<number>`).

### Task Templates (`extends`)

Reusable task definitions live in `[task_templates.*]`; tasks inherit them with `extends`. Template names may be namespaced with `:`.

```toml
[task_templates."python:build"]
description = "Build a Python project"
run = "uv build"
tools = { python = "3.12", uv = "latest" }
env = { PYTHONPATH = "src" }

[tasks.build]
extends = "python:build"

[tasks.test]
extends = "python:test"
run = "pytest --cov"       # overrides the template's run
```

**Merge rules:**

| Behavior | Fields |
|----------|--------|
| **Full override** (task wins, no merging) | `run`, `run_windows`, `depends`, `depends_post`, `wait_for`, `sources`, `outputs`, `cache`, `output`, `alias`, `matrix`, `shard` |
| **Override if set locally** | `dir`, `description`, `shell`, `timeout`, `silent`, `confirm`, `watch`, `daemons`, `mise_env`, `lock`, `skip_if`, `retry`, `enable_tools`, `file` (`run` is ignored when either side sets `file`) |
| **Deep merge** (per key; task wins) | `tools`, `env`, `vars`, `packages` |
| **Concatenated** | `usage` — **template's flags first, then the task's** (2026.9.11+) |
| **Compose / combine** | sandbox `deny_*` (incl. `deny_unix`) compose — a task can't turn off a template's restriction; `allow_*` (incl. `allow_unix`), `pass_through_env`, and `tags` combine (template's entries first, then the task's) |
| **Not accepted on templates** | `hide`, `interactive`, `quiet`, `raw`, `raw_args` (warn as unknown — set per task); `extends` (no chaining); **`secrets` is a config error** |

Templates from every loaded config (global and parent included) form **one namespace** — the highest-precedence definition of a name wins.

> `depends` **replaces** rather than merges: template `["lint","typecheck"]` + task `["build"]` = `["build"]`.

> ⚠️ **An empty local list does NOT cancel an inherited one.** `depends = []` (likewise `run`, `run_windows`, `depends_post`, `wait_for`, `sources`) on the task still inherits the template's value. To genuinely clear it, extend a different template that has none. Exceptions: `outputs = []` *is* an explicit declaration (result-only caching), and `cache = { enabled = false }` explicitly disables inherited caching.

**`usage` now merges (changed 2026.9.11).** A task that `extends` a template *and* declares its own `usage` gets the template's flags **too**, listed first in `--help`. Previously the task's spec replaced the template's entirely, so shared flags had to be copied into every task.

```toml
[task_templates.deploy]
usage = 'flag "--env <env>" help="Target environment"'

[tasks."deploy:api"]
extends = "deploy"
usage = 'flag "--canary" help="Canary rollout"'   # --env AND --canary both available
run = "./deploy.sh"
```

> A flag declared in **both** places is listed **twice** — declare each flag in exactly one of the two. Workspace-root `[monorepo.task_defaults]` still only fills in `usage` when the task has none.

**File tasks can extend too (2026.9.11+):**
```bash
#!/usr/bin/env bash
#MISE extends="python:build"
```
For a **file task the template's `run` is ignored** (the script itself is the command), but `extends` still inherits tools, env, vars, args, and the rest. A template's `vars` can also read values the extending task supplies. (The template's `usage` flags only reach file tasks since **2026.10.19** — earlier versions silently dropped them.)

Templates are Tera-rendered in the **consuming** project's context (`{{config_root}}`, `{{env.VAR}}`, `{{cwd}}`, `{{vars.*}}`). Tasks loaded via `task_config.includes` now receive the collected `task_templates` map.

### Global Task Configuration

#### [task_config] Section

```toml
[task_config]
dir = "{{cwd}}"      # Default working directory for all tasks in this file
shell = "bash -c"    # Project-scoped default shell for tasks (2026.7.15+)
cascade = false      # Cascade dir/shell/cache/inputs/includes to descendant config roots
includes = [
  "tasks/*.toml",                              # Local task files
  ".mise/tasks/",                              # Task directory
  "git::https://github.com/org/tasks?ref=v1",  # Remote git tasks (experimental)
  "oci::ghcr.io/org/tasks:1.0.0",              # OCI task catalog (2026.9.18)
]
```

| Key | Type | Default | Notes |
|-----|------|---------|-------|
| `dir` | string | — | Default dir for all tasks in scope |
| `shell` | string | — | Project-scoped default shell; task-level `shell` wins. `"mise"` is the [built-in shell](#built-in-shell-shell--mise) (2026.12.10, experimental) |
| `project_tools_only` | bool | `false` | **2026.12.16.** Tasks get only tools declared by project config or the task itself — see below |
| `cascade` | bool | `false` | Cascade `dir`, `shell`, `cache`, `global_inputs`, `global_env`, `global_pass_through_env`, `input_groups`, `includes`, `excludes`, and `rust_cache` to descendant config roots. A descendant's non-empty `global_inputs` replaces; `input_groups` merge by name (nearest wins); a descendant `cascade = false` stops inheriting. |
| `includes` | string[] | the five default task dirs | Local paths, `git::` (experimental), or `oci::` refs; Tera-rendered. **Last entry wins** on name collision |
| `excludes` | string[] | `[]` | Config-root-relative paths or globs excluded from **file-task discovery**. Task dirs are searched recursively and every non-mise `.toml` in them loads as a task file — exclude `pyproject.toml`/`Cargo.toml` copies this way. The closest config defining `excludes` replaces inherited ones; `excludes = []` clears them. |
| `cache` | table | — | **Experimental**; inherits only to tasks with sources+outputs |
| `rust_cache` | bool \| table | — | 🔴 **Deprecated NO-OP** (removal 2027.8.14). Does nothing. |
| `global_env` | string[] | — | **Experimental**; env names folded into every task's cache key |
| `global_pass_through_env` | string[] | — | **Experimental**; passed through without affecting cache keys |
| `global_inputs` | string[] | — | **Experimental**; config-rooted patterns applied to every task; may use `@group:` refs |
| `input_groups` | `{name: string[]}` | — | **Experimental**; referenced as `@group:name`, nestable |

**`project_tools_only`** stops a task from silently relying on a tool that only your global config provides:

```toml
[task_config]
project_tools_only = true
```

- Kept: tools declared by project config files (`mise.local.toml` included) and the task's `tools`. Dropped: tools declared only in global or system config, also through shims, `mise x`, and `mise env` inside the task, `shims.fallback_to_installed`, or an install dir already on `PATH`. A tool that needs another (`npm:` needs `node`) needs both declared.
- The closest project config that sets it wins (a subdirectory can set `false`). Setting it in global config has no effect, and global/system tasks, daemons, and your shell are unaffected.
- Only mise tools are limited: system programs such as `/usr/bin/git`, and `[env]` and settings from global config, still apply.

> 🔴 **Breaking change (2026.7.14):** `unix_default_inline_shell_args`, `unix_default_file_shell_args`, `windows_default_inline_shell_args`, and `windows_default_file_shell_args` are now **global-config-only**. Project-local values are ignored, because local config is loaded before trust evaluation and an untrusted repo could otherwise influence how trusted commands execute. **Migration:** set `shell` per task, or use `task_config.shell` (added in 2026.7.15 precisely as the sanctioned replacement). Global config and `MISE_*` env vars still apply.

Setting `includes` **replaces** default search paths — list defaults explicitly to keep them:
```toml
includes = [
  "mise-tasks", ".mise-tasks", ".mise/tasks",
  ".config/mise/tasks", "mise/tasks",
  "mytasks", "tasks.toml",
]
```

Included task-file format (short form, not full mise.toml):
```toml
task1 = "echo task1"
task2 = "echo task2"

[task4]
run = "echo task4"
vars = { target = "linux" }
```

#### [vars] Section

Shared variables between tasks (NOT environment variables — never exported to processes):

```toml
[vars]
project_name = "myapp"
version = "1.0.0"
e2e_args = { default = "--headless" }                     # only if unset
api_token = { required = "Set api_token in mise.local.toml" }
secret_arg = { value = "--token=abc123", redact = true }
_.file = "vars.toml"    # load vars from an external file (dotenv/json/yaml/toml)

[tasks.build]
run = "echo Building {{vars.project_name}} v{{vars.version}}"

[tasks.test]
vars = { e2e_args = "--headed" }   # task-local override
run = './scripts/test-e2e.sh {{vars.e2e_args}}'
```

Value forms: plain scalar; `{ value, redact?, tools? }`; `{ default, redact?, tools?, prompt? }`; `{ required = true|"msg", redact?, tools?, prompt? }`; `{ age = ... }` (experimental). Plus the `_` module: `vars._.file` and `vars._.source` — strings, arrays, or (since 2026.10.9) **tables** like `_.file = { path = ".env.secret", redact = true }`.

Vars accessed via `{{vars.key_name}}` Tera templates. **Scope precedence:** global (`~/.config/mise/config.toml`) < project `mise.toml` < `mise.local.toml` < task-local `vars`. For a `{ default = … }` / `{ required = … }` var the full order is (highest first): a **process env var of the same name** (set and non-empty; `[env]` values are not consulted) → a plain value in any config → the machine's **saved prompt answer** → `default`. Top-level vars resolve once at load and are stored as strings, so a task-local override does **not** recompute vars derived from it (`args = "--mode={{vars.mode}}"` keeps the top-level value).

**Per-machine prompts (2026.10.6)** — values each developer supplies once, stored outside config (docs: `https://mise.jdx.dev/configuration/vars.html#prompt`):

```toml
[vars.git_name]
default = "Ada Lovelace"
prompt  = "Git author name"

[vars.git_email]
required = "Run mise vars prompt to set git_email"
prompt   = "Git email"
```

```bash
mise vars                       # list vars and where each value comes from ([redacted] masked)
mise vars prompt [NAME[=VALUE]]…  # ask for every unanswered prompt var (or just those named)
mise vars git_name=Ada          # save without asking;  `mise vars git_name` prints it
mise vars ls [--no-header]      # alias: list
mise vars --json                # 2026.10.22: {"name": "value"} (redacted stay [redacted]); --json-extended adds source; not with NAME
mise vars unset git_name        # forget a saved answer (aliases rm/remove; edits only the state file)
mise bootstrap --prompt-vars    # ask during a bootstrap run (e.g. with --adopt)
```

Answers live in `$MISE_STATE_DIR/vars.toml`, keyed by **name only** (shared by every project on the machine). Only `mise vars prompt` and `bootstrap --prompt-vars` ever ask — everything else uses the saved answer, then `default`, or fails for a `required` var. `prompt` is valid only in `[vars]`, never `[env]`. `[bootstrap.repos]` keys can be templated with these vars (2026.10.9).

> The `vars.mise` namespace is **rejected at parse time** (no deprecation period). Use `vars._`.

### Task-Scoped Secrets (Experimental)

Added **2026.10.4** (docs: `https://mise.jdx.dev/environments/secrets/fnox.html`). mise asks [fnox](https://github.com/jdx/fnox) (≥ 1.39.0, from the project's tools or PATH; a running fnox daemon is read only from fnox **1.51.0** (protocol 9) — older daemons listen on a socket mise doesn't look for and count as not running; a daemon shared via fnox's `[daemon] socket_scope = "user"` is found through `fnox env --json --describe`; the Windows exclusion is gone) for the named keys and gives them **only to the task that lists them** — and programs it starts.

```toml
min_version = "2026.10.4"   # older mise rejects `secrets` on a task

[settings]
experimental = true

[secrets.fnox]              # new top-level key; project config only
profile = "prod"            # optional — passes `-P prod` to fnox

[tasks.deploy]
depends = ["build"]                        # build receives NOTHING
secrets = ["DEPLOY_KEY", "DATABASE_URL"]   # string or array; names ^[A-Za-z_][A-Za-z0-9_]*$
run = "./deploy.sh"

[tasks.migrate]
env.APP_CONFIG = "{{ secrets.APP_CONFIG }}"   # the reference IS the grant
run = "./migrate.sh"
```

```bash
mise run --secrets STRIPE_KEY deploy        # one-off grant (flags BEFORE the task name)
mise run --secrets-all deploy               # every fnox secret with env = true / "exec"
mise x --secrets STRIPE_KEY -- ./scripts/check.sh
mise secrets ls [-J] [--no-header]          # KEY, ENV, FILE, SCOPES, TASKS, DESCRIPTION — never values
```

- **Not inherited:** dependencies, `depends_post` tasks, `run = [{ task }]` children, hooks, `skip_if`, `mise env`, the activated shell, shims, and daemons never see them. For `mise run --secrets`, only the tasks named on the command line get them.
- **`{{ secrets.NAME }}`** is allowed **only** in a task's own `env` (incl. a file task's `#MISE env=` header) — rejected in `run`, `[env]`, `[vars]`, and elsewhere. No filters/other variables; with `env_shell_expand` on, a `$` in the literal text is an error.
- **Restrictions:** tasks that list secrets always need **trust**; can't come from **remote** task sources; are refused when launched from hooks, `watch_files`, daemons, or bootstrap; **skip the artifact cache**; always have **redacted output** (`--raw` ignored unless the task sets `raw`/`interactive`). `secrets` is not allowed in `[task_templates]` or `[monorepo.task_defaults]`. **Your own keys and global tasks work (2026.11.12):** a task may list keys from your personal fnox config (`~/.config/fnox/config.toml`, where `fnox set --global` writes, or a `fnox.toml` in/above `$HOME`), and tasks defined in your global or system mise config may list secrets — both used to be refused. `--secrets-all` still leaves personal keys out unless the task names them. `mise secrets ls --json` / `mise tasks validate` no longer report kinds `personal` or `not_project_config`. A key mise also sets for the task (via `[env]`, task `env`, a tool, or a setting) is an error; a key the task's sandbox would drop is an error (add it to `allow_env`). File tasks use `#MISE secrets=[…]`. Refused in safe mode.
- `[secrets.fnox]` merges per field (nearest project file wins, so `mise.<env>.toml` can switch `profile`); it is **ignored** in global/system config and files in or above `$HOME` (`mise doctor` reports it). In CI or without a TTY mise runs `fnox --non-interactive --no-daemon`; it reads a running fnox daemon's cache but never starts one. `mise x` can't grant file (`as_file`) secrets and its output is never redacted.
- **Migration:** the `mise-env-fnox` plugin and `_.fnox-env` directive are deprecated (`mise doctor` flags them) — move to `[secrets.fnox]` + per-task `secrets`. Check config with `mise tasks validate`.
- 🔴 **`mise secrets` is now a built-in command** — a task named `secrets` must be run as `mise run secrets`. Likewise `installs` (10.4), `vars` (10.6), and `lsp` (10.18).
- Variables a parent mise marks in `__MISE_SECRET_KEYS` are redacted and hidden from templates, `get_env()`, and `exec()` in a nested mise.

#### Global Task Settings

| Setting | Type | Default | Env Var | Description |
|---------|------|---------|---------|-------------|
| `task.output` | string | unset (→ `prefix` if jobs>1, else `interleave`) | `MISE_TASK_OUTPUT` | prefix, interleave, keep-order, replacing, summary, timed, quiet (deprecated), silent |
| `task.lock_timeout` | duration | unset (wait forever) | `MISE_TASK_LOCK_TIMEOUT` | How long a task waits for its [`lock`](#task-locks-lock) before failing (2026.11.0) |
| `task.lock_pools` | table (name → whole-number string) | unset (each name has 1 slot) | `MISE_TASK_LOCK_POOLS` (`cpu=8,gpu=1` or JSON) | Slots per lock name, set once per machine in global config — see [Lock Pools](#lock-pools-tasklock_pools) (2026.11.9) |
| `task.history` | bool | `true` | `MISE_TASK_HISTORY` | Record each run for `mise tasks history` (2026.11.3) |
| `task.history_limit` | int | `20` | `MISE_TASK_HISTORY_LIMIT` | Runs kept per task; `0` stops recording |
| `task.logs` | bool | `false` | `MISE_TASK_LOGS` | Keep each task's last output for `mise tasks log` (2026.11.3) |
| `task.quiet` | bool | `false` | `MISE_TASK_QUIET` | Suppress mise's own task messages/prefix headers without hiding task output (replaces `output = "quiet"`) |
| `raw` | bool | unset | `MISE_RAW` | Global `--raw` (forces jobs=1, bypasses redactions) |
| `task.timeout` | duration | unset | `MISE_TASK_TIMEOUT` | Time limit for a **whole `mise run` invocation**; when a per-task (per-command) timeout also applies, the shorter wins |
| `task.timings` | bool | unset | `MISE_TASK_TIMINGS` | Show elapsed time per task (shown by default with `prefix` output) |
| `task.skip` | string[] | `[]` | `MISE_TASK_SKIP` | Tasks to skip by default |
| `task.skip_depends` | bool | unset | `MISE_TASK_SKIP_DEPENDS` | Skip dependencies |
| `task.run_auto_install` | bool | `true` | `MISE_TASK_RUN_AUTO_INSTALL` | Auto-install missing tools |
| `task.show_full_cmd` | bool | unset | `MISE_TASK_SHOW_FULL_CMD` | Disable command truncation in output |
| `task.disable_paths` | string[] | `[]` | `MISE_TASK_DISABLE_PATHS` | Paths to exclude from task discovery |
| `task.remote_no_cache` | bool | unset | `MISE_TASK_REMOTE_NO_CACHE` | Always fetch latest remote tasks |
| `task.source_freshness_hash_contents` | bool | `false` | `MISE_TASK_SOURCE_FRESHNESS_HASH_CONTENTS` | Use blake3 content hashing instead of mtime |
| `task.source_freshness_equal_mtime_is_fresh` | bool | `false` | `MISE_TASK_SOURCE_FRESHNESS_EQUAL_MTIME_IS_FRESH` | Equal mtime = fresh |
| `task.disable_spec_from_run_scripts` | bool | `false` | `MISE_TASK_DISABLE_SPEC_FROM_RUN_SCRIPTS` | Derive the usage spec only from the `usage` field (early opt-out before Tera arg functions are removed) |
| `task.auto_infer` | string[] | `[]` | `MISE_TASK_AUTO_INFER` | Ecosystems whose scripts become tasks (e.g. `["node"]`). **Not experimental since 2026.10.6** — needs only `monorepo_root = true` |
| `task.cache_dir` | path | `$MISE_CACHE_DIR/task-artifacts` | `MISE_TASK_CACHE_DIR` | **Experimental.** Task artifact cache location |
| `task.cache_max_size` | string | unset | `MISE_TASK_CACHE_MAX_SIZE` | **Experimental.** SI/IEC units (`500MB`, `2GiB`); LRU eviction |
| `task.cache_max_age` | duration | unset | `MISE_TASK_CACHE_MAX_AGE` | **Experimental.** `0s`/unset disables |
| `task.cache.remote_*` | — | — | — | **Experimental.** See [Remote Task Cache](task-caching.md#remote-task-cache). Flat `task.cache_remote_*` is deprecated. |
| `task.cache.audit_report` | path | unset | `MISE_TASK_CACHE_AUDIT_REPORT` | **Experimental.** JSON Lines audit of undeclared reads/writes |
| `task.cache.stats_report` | path | unset | `MISE_TASK_CACHE_STATS_REPORT` | 🔴 **Deprecated no-op** (hidden; warns since 2026.10.5, removed 2027.10.5) — the built-in action cache it reported on was removed. `--task-cache-stats` still works |
| `task.monorepo_depth` | int | `5` | `MISE_TASK_MONOREPO_DEPTH` | Subdirectory depth for monorepo discovery |
| `task.monorepo_exclude_dirs` | string[] | `[]` | `MISE_TASK_MONOREPO_EXCLUDE_DIRS` | Empty ⇒ built-ins (`node_modules`, `target`, `dist`, `build`); any custom value **replaces** them |
| `task.monorepo_respect_gitignore` | bool | `true` | `MISE_TASK_MONOREPO_RESPECT_GITIGNORE` | Honor `.gitignore` in monorepo discovery |
| `jobs` | int | `8` | `MISE_JOBS` | Max concurrent task execution |
| `task.ls_global` | bool | `true` | `MISE_TASK_LS_GLOBAL` | **2026.11.16.** `false` leaves global tasks out of `mise tasks ls` / bare `mise tasks` (prints a count of hidden ones; lists them anyway when the project has none). They still run, complete, and appear in the picker. `--include-global` shows them for one run |
| `otel.enabled` | bool | `false` | `MISE_OTEL_ENABLED` | **Experimental (2026.9.13).** Export `mise run` traces — see [OpenTelemetry](task-tracing.md#task-tracing-with-opentelemetry-experimental) |
| `otel.logs` | bool | `false` | `MISE_OTEL_LOGS` | **Experimental.** Also export task stdout/stderr as OTLP log records |

> **Deprecated flat aliases** (`task_output`, `task_timeout`, `task_timings`, `task_skip`, `task_skip_depends`, `task_disable_paths`, `task_remote_no_cache`, `task_run_auto_install`, `task_show_full_cmd`) **began warning in 2026.8.0** and are **removed in 2027.2.0**. Use the dotted `task.*` forms.
>
> **`jobs` default is 8.** The old 8-vs-4 discrepancy is gone: on 2026.8.12 both `mise settings get jobs` and the global `-j/--jobs` help report **8**, and `mise run --help` no longer documents a separate default. Values below 1 are treated as 1.
