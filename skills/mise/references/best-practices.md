## Best Practices by Topic

**Contents**

- [Usage Specs](#usage-specs)
- [Tasks](#tasks)
- [Caching, Freshness, and Monorepos](#caching-freshness-and-monorepos)
- [Tools, Backends, and Lockfiles](#tools-backends-and-lockfiles)
- [Environments and Configuration](#environments-and-configuration)
- [Security and Trust](#security-and-trust)
- [Daemons and Diagnostics](#daemons-and-diagnostics)
- [Bootstrap, Dotfiles, and Images](#bootstrap-dotfiles-and-images)
- [Agent Skills](#agent-skills)

> The usage-field rule in `SKILL.md` applies to every task example in this file. The rules that apply to every request are in [`SKILL.md`](../SKILL.md#best-practices).

### Usage Specs

**Do:**

- Use `validate=` + `validate_error=` for format/range checks (ports, names) — it works in mise and rejects bad input before dependencies run
- Nest `complete` inside its `arg` (`arg "<svc>" { complete run="…" }`) — it keeps the completer beside its arg and wins over a same-named top-level `complete`
- Give a relationship several targets with the child-node form — `flag "--a" { conflicts "--b" "--c" }`, never `conflicts="--b --c"`
- Use `group` to express "exactly one of these flags" instead of hand-rolling the check in the script
- Document variables a task's script reads with a usage `env "MYAPP_HOME" help="…"` node (mise 2026.12.1+; docs-only, makes the name known to `unknown_env`) — keep `env="VAR"` on an `arg`/`flag` for values
- Keep every `#USAGE` line in one contiguous header block — since 2026.12.5 later `#USAGE` lines are ignored with a warning

**Don't:**

- Use usage attributes that still don't exist: `parse`, flag `config=`, `config_alias`, or a 2-positional `example` — they hard-error
- Use `clause`, `external_subcommand`, `multicall`, `version`, or `long_version` in task specs — they misbehave in mise (and `clause` breaks completion for every task)
- Use the `slice` filter in completion templates — it isn't available, and the arg silently falls back to file completion
- Assume the old usage 4.x limits still apply — `flag { alias }`, `required_if`, `required_unless`, `overrides`, `conflicts`, and `requires` all work under v6, and `double_dash="required"` is now enforced
- Expect `arg "<start> <end>"` fixed arity to produce two env vars — both values land in the first
- Write a `usage` spec that is only a `mount` — with no `arg`, `flag`, or `cmd`, mise ignores the spec at run time (TOML and file tasks); add an arg/flag or put the mount in a `cmd`
- Give a relationship property several targets (`conflicts="--b --c"`) or repeat it — it's a load-time error (usage 7.1.5+, bundled since 2026.11.x) and silently mis-enforced before that; use the child-node form
- Rely on a subcommand to skip a parent's `required`/`requires`/`conflicts` flag rules — since usage 7.4.0 (mise 2026.11.10) they're enforced under subcommands (`subcommand_negates_reqs #true` still relaxes `required`/`requires`)
- Use `unknown_env prefix="MISE_"` — mise's own `MISE_*` variables aren't exempt, so every run fails
- Put a usage `env "VAR"` node in a task spec that must run on mise older than 2026.12.1 — it's `unsupported spec key env` there; and don't expect it to set or default the variable (it's documentation only, no `default=`)

### Tasks

**Do:**

- Run independent commands inside one task with `run = [{ parallel = ["cargo fmt --check", "cargo clippy"] }]` (2026.12.0) instead of `&`/`wait` in a script — read arguments through `usage`, since they aren't appended to parallel scripts
- Cap CPU- or memory-heavy tasks machine-wide with a lock pool — `task.lock_pools.cpu = "8"` in **global** config, `lock = { name = "cpu", count = 4 }` per task — and use `if_pool = true` to join a pool only where a machine declares it
- Use `--output summary` (or `MISE_TASK_OUTPUT=summary`) in agent shells and CI — one line per passed task, full output only for failures; add `--report-file` when a tool needs the results as JSON
- Check `mise tasks history --summary` for slow or flaky tasks, and turn on `task.logs` to keep each task's last output for `mise tasks log <task>`
- Compare against another revision with `mise run --at main bench` (plus `--at-setup` for ignored files) instead of stashing and checking out by hand
- Set a project-wide default shell with `task_config.shell` (project-local `*_default_*_shell_args` are ignored since 2026.7.14)
- Use the per-task `output` field for style; `quiet` only to silence mise's own chatter
- Replace the deprecated `output = "quiet"` mode with an explicit style plus `task.quiet = true`
- Put any task field except `run`/`run_windows`/`file`/`usage` straight into `#MISE` headers (2026.10.14+); use a metadata-only `[tasks.<name>]` block only when older mise must also honor `timeout`/`vars`/sandbox fields
- Use `task_config.excludes` to keep stray executables out of file-task discovery
- Put shared task flags in a `[task_templates]` `usage` and let extending tasks add their own — since 2026.9.11 the two **merge**, so stop copying flags into every task
- Use `#MISE extends="<template>"` in file tasks to inherit tools/env/vars/usage (the template's `run` is ignored there — the script is the command)
- Use `skip_if` for "already done?" probes (workspace exists, image pushed) instead of hand-rolled early exits in the script
- Run tasks named `lsp`, `vars`, `secrets`, `installs`, `status`, `sbom`, `packages`, or `nix` with `mise run <name>` — the bare form now hits built-in commands (likewise `mise tasks set`/`rm`/`remove` are now subcommands)
- Script task edits with `mise tasks add --force`, `mise tasks set`, and `mise tasks rm --yes` (preview with `--dry-run --json`); `--env local` keeps a personal task in `mise.local.toml`
- Block until a file changes with `mise watch <task> --once` (exits with the task's status) instead of a sleep/poll loop
- Use `retry` only for tasks known to be flaky (experimental) and watch for `flaky` in the run report, rather than looping in the script
- Use `matrix` + `--matrix-json` and `--shard K/N` (experimental) so CI and local runs share one definition
- Narrow a task's cache key with `enable_tools = [...]` when it calls few of the project's tools

**Don't:**

- Write `${usage_x}` under `shell = "mise"` — the built-in shell keeps `${…}` literal; use `$usage_x`
- Set `deny_unix`/`allow_unix` on tasks that run on macOS or Linux < 7.1 — the task fails before it runs (Windows warns and runs unrestricted)
- Put `redactions` inside `[tasks.x]` — it's a top-level key only; in a task it is a parse error
- Assume `sources` freshness ignores gitignored files — it doesn't (only `mise watch` does)
- Assume `interactive = true` lets other tasks keep running — it blocks them all
- Expect a `confirm` prompt to work in a TTY-less agent shell or CI — pass `--yes`
- Rely on `usage_*` leaking into nested tasks (invocation-local since 2026.7.6 — pass via `env=` or structured `depends`)
- Assume `--quiet` changes output style (it no longer does — use `--output`)
- Use `MISE_RAW=1` without knowing it sets `MISE_JOBS=1`
- Expect a **subtask** reached via `run = [{ task = "…" }]` to start its own `daemons` — declare the requirement on the task you actually invoke
- Use `rust_cache` — it is a **deprecated no-op** that silently does nothing; use [mbx](https://mr-boxington.jdx.dev/getting-started)
- Declare the same flag in both a task template's `usage` and the extending task's — it gets listed **twice**
- Expect `depends = []` on a task to cancel an inherited `depends` — it still inherits the template's
- Use `git::`/`oci::` task includes or `file = "git::…"` without `experimental = true` (gated since 2026.10.5)
- List `secrets` on a remote (`git::`/`oci::`/`zip::`) task — it's refused; personal fnox keys and global-config tasks are fine since 2026.11.12, but `--secrets-all` still omits personal keys the task doesn't name
- Re-run `mise tasks add` on an existing name without `--force` — replacing a different task that way is deprecated (refused from 2028.5.0)
- Confuse `mise tasks add -e/--env <ENV>` (writes `mise.<ENV>.toml`, loaded only with `MISE_ENV`) with `--env-var KEY=VALUE` (the task's `env`)
- Put `--tag` after the task name (`mise run test --tag slow` passes it to the task) — `mise run --tag slow test`
- Give a long-running task (dev server, watcher) `summary` output — it prints nothing until it exits; set `output = "interleave"` on it

### Caching, Freshness, and Monorepos

**Do:**

- Declare `pass_through_env` for tokens so credential rotation doesn't bust the cache
- Add `sandbox = true` to a cached task's `cache` (experimental, Linux-enforced) so an undeclared input fails the run instead of poisoning the cache — give outputs their own directory
- Declare `[monorepo].config_roots` explicitly instead of relying on filesystem walking
- Use `mise run --affected` in CI to skip untouched work — by project in a monorepo, by task `sources` elsewhere (2026.11.3); add `--affected-committed` in CI if stray working-tree files might widen the set, and clone with `fetch-depth: 0`
- Add `"!@gitignore"` after broad `sources` globs so build artifacts and other ignored, untracked files don't make a task stale
- Add `affected_ignore = ["README.md", "**/docs/**/*.md"]` to `[monorepo]` so doc-only changes don't select projects under `--affected`
- In a task that narrows its own work with `MISE_AFFECTED_BASE`, set `outputs = []` and `cache = { enabled = false }`
- Use `^src/**` in `sources` when a monorepo task must rerun on upstream projects' changes

**Don't:**

- Expect `otel.enabled` alone to export traces — `experimental = true` and an `OTEL_EXPORTER_OTLP_*ENDPOINT` must also be set (and `otel.logs` turns task TTYs into pipes)
- Put secrets in task `env`, `cache.env`/`global_env` values, `vars`, or `command_inputs` when a remote task cache is configured — the action description is uploaded verbatim (use `pass_through_env`)

### Tools, Backends, and Lockfiles

**Do:**

- Use `additional_asset_patterns` when several archives compose **one** tool; `[tool_alias]` when they are **independent** tools
- Use `version_order = "semver"` on aqua/github/gitlab/forgejo/http tools whose releases include backport lines, and `"published_at"` (github/gitlab/forgejo) for `prerelease = true` repos whose tags don't sort
- Use `mise lock --bump` to advance fuzzy selectors without touching `mise.toml`
- Prefer the **`packslip:`** backend when the publisher ships signed manifests — best provenance, plus version-matched completions, man pages, and agent skills
- Prefer **`pypi:`** over `pipx:` in new configs (they are separate tool identities — don't switch an existing pin casually)
- Use `lazy = true` for machine-wide tools you rarely invoke; declare `lazy_bins` for non-registry backends
- Commit the `.mise/locks/` sidecar directory alongside a revision-2+ `mise.lock` (`mise lock --sidecars` lists it)
- Keep global CLIs current with `auto_update` / `tool_update.global_auto` in **global** config (never in a project)
- Run `mise lock` before `--locked` CI — since 2026.11.0 locked mode fails on any URL entry without a checksum — and gate PRs with the offline `mise lock --check` (not `--dry-run`, which now hits the network)
- Gate CI on `mise audit` (exits 1 on OSV advisories; tools it can't check are listed, never passed as clean) and fix with `mise upgrade --vulnerable`
- Restrict a locked-down machine to trusted backends with `enable_backends = ["core", "aqua", "github"]` rather than enumerating `disable_backends`
- Pin `checksum` on a `github:`/`gitlab:`/`forgejo:` tool whose release checksum file is unreadable or lists the asset without a usable hash — since 2026.11.15 that install fails closed
- Set `task.ls_global = false` in global config to keep personal global tasks out of `mise tasks ls` in projects (`--include-global` shows them)
- Set `bump = false` on tools that must stay on their line (e.g. `node = { version = "lts", bump = false }`) so `mise upgrade --bump` leaves them alone
- Keep `npm.provenance` on (the default since 2026.11.1); commit the `provenance = { repository = … }` pins `mise install` writes into `mise.lock`
- In CI, cache `~/.cache/mise/downloads-cas` (verified) rather than installed tools, and `mise lock --platform …` every CI platform
- Use `--no-global` (or `--project`) on `ls`, `outdated`, `upgrade`, and `tasks ls` to leave out global config
- Anchor `version_regex` (`'^v\d+\.\d+\.\d+$'`) on github/gitlab/forgejo tools — it matches anywhere in the raw tag
- Set `registry_index = "priority"` on `pypi:` tools whose `registry_url` index hosts only your own packages
- Upload `mise audit --format sarif` to GitHub code scanning, and use `mise audit --monorepo` to check every config root
- Put cleanup for one tool in its own `postuninstall` option

**Don't:**

- Write `"latest"` or a bare version in `[packages]` — use `"*"`, `"==1.3.2"`, or `">=1.2"`; and don't commit its lockfile (`lockfile_version = 7`) before everyone is on mise **2026.12.15+**
- Rely on Bun's default trusted packages running their scripts under `npm:` tools — since 2026.12.11 list them in `allow_builds`
- Hand-place mise-looking shims in the shims directory — `mise reshim` replaces/removes entries it recognizes as its own (unrelated files are left alone)
- Use tool options — inline (`"tool[opt=…]"`) or a tool table with any option — in shared configs expecting them to load untrusted; they require `mise trust`
- Compute a version alias by running the same tool (`exec(command='node --version')`)
- Expect `bin_path` to support bare `{{os}}`/`{{arch}}` — use the `os()` / `arch()` functions
- Assume switching `pipx:` → `pypi:` is a rename — it creates a **separate installation and lock entry**
- Commit a new (revision-5) `mise.lock` before collaborators and CI are on mise **2026.11.15+** (revision 4 needs 2026.11.1+, revision 3 needs 2026.9.16+) — older versions cannot read it
- Assume `mise upgrade` frees disk immediately — replaced versions are kept for `upgrade.prune_after` (24h); use `--prune` to force
- Rely on the old HTTP dedup/symlink layout — own-directory extraction is the default since 2026.9.6; set `shared_extraction = true` to opt back in
- Assume `curl https://mise.run | sh` or `mise self-update` gets the newest release — both wait 24h unless `MISE_VERSION` is pinned
- Set `lockfile_mode = "merge"` — deprecated (warns from 2027.4.0, removed 2027.10.0); delete the line
- Set `MISE_USE_TOML=0` — deprecated (removed 2027.11.0); use `mise use --path .tool-versions` or `MISE_GLOBAL_CONFIG_FILE=~/.tool-versions`
- Pin Temurin hotfixes in the old encoded form (`temurin-25.0.4+101`) — since 2026.11.12 it's `temurin-25.0.4.1+1`
- Use `--local` / `-l` on `ls`, `outdated`, `upgrade`, or `tasks ls` — deprecated in favor of `--no-global` (removed 2027.7.0)
- Mix `env`/`vars` and `version` in one tool-option Tera expression (`{{ env.D ~ version }}`) — it renders at install time with `env`/`vars` empty; use separate `{{ }}` blocks
- Combine the npm `node = "26"` tool option with locked mode (`--locked`, `locked = true`, `[tool_config] locked`) — locked mode refuses the option
- Expect `.go-version`-less Go projects to pick up `go 1.22` from `go.mod` — minimum-version floors aren't read since 2026.11.0; add `toolchain goX.Y.Z` or pin in `mise.toml`

### Environments and Configuration

**Do:**

- Set `expand = true` on a structured env file only when you actually want shell expansion
- Use templates for dynamic values instead of hardcoding paths
- Share tools/env/hooks across repos with a top-level `include = ["git::…?ref=<sha>"]` and tasks with `task_config.includes = ["oci::…@sha256:…"]` — pin by SHA/digest
- Attach `mise lsp` to TOML files in your editor and run `mise config explain` to catch unknown/deprecated keys — unknown tool options now **fail installs**
- Put personal overrides that must beat every project (`AWS_PROFILE`, a pinned tool) in `~/.config/mise/config.override.toml` (`--override`)
- Collect per-developer values with `[vars.x] prompt = "…"` + `mise vars prompt` rather than asking people to edit `mise.local.toml`
- Name groups of configuration environments with `[env_sets]` in a shared `miserc.toml` and select one name per machine
- Add personal bin dirs with `_.path = { path = ["~/bin"], position = "append" }` so they can't shadow mise-managed tools
- Behind a TLS-inspecting proxy, set `extra_ca_certs` (global config or `MISE_EXTRA_CA_CERTS`) instead of replacing `SSL_CERT_FILE`
- Put cleanup that must follow tool removal (completions, caches) in a **global** `postuninstall` hook reading `$MISE_UNINSTALLED_TOOLS`
- Give mirrors and private indexes a login with `[settings.http.credentials."<host>"]` in global config instead of putting credentials in URLs

**Don't:**

- Expect a higher-precedence `aqua.registries = []` or `url_replacements = {}` to clear lower config files' entries — they combine since 2026.12.8
- Set `auto_env` in `mise.toml` — it is read during early init and has no effect there
- Set `locked = true` in a project config expecting project scope — all settings are global in scope
- Use `mise use -E staging` to write `mise.staging.toml` — the global `-E` only selects the load env; use `mise use -e staging`
- Use `vars.mise` (rejected) or `env.mise.*` / `value`/`values` inside `_.file`/`_.path`/`_.source` (parse errors since 2026.12.0) — use `vars._`/`env._` and `path`
- Name multi-word `conf.d` fragments with dots (`node.tools.toml`) — they become environment selectors in 2027.8.10; use hyphens
- Name a structured env file `.env.yml` — only `.json`/`.yaml`/`.toml` are structured; `.yml` is parsed as dotenv
- Use the old `auto_update`/`auto_update_check_duration` settings — they're `self_update.auto`/`self_update.check_duration` now (the per-tool `auto_update` option is a different feature)
- Rely on a `.config/mise.toml`-relative `exec()`/`read_file()` resolving from the project root — they run in the config file's directory
- Set `system_packages.elevate_with`, `extra_ca_certs`, or `tool_request_limit` in a project `mise.toml` — they are global-only and ignored with a warning
- Put `yes`, `paranoid`, or other settings in a global `config.<env>.toml` whose env name a project `.miserc.toml` could select — since 2026.12.2 project-selected envs load those global files too
- Rely on `*` crossing directories in `_.file` globs (only `**` does since 2026.11.15), or put a template inside the glob pattern — only the directory part may be templated
- Use `zip::` includes under paranoid mode or expect them to be pinned — a URL names no content; prefer `git::…?ref=<sha>` / `oci::…@sha256:` for anything you don't control
- Expect a project `.miserc.toml` `env = []` to turn off environments your global miserc selects — since 2026.11.0 it can only add; use `-E` for one command

### Security and Trust

**Do:**

- Use `mise trust --worktrees` once for a repo with many (or bare-repo) worktrees, and `mise trust` inside a project whose `mise.toml` is a symlink — trust in the link's target doesn't count
- Sandbox risky tasks with `deny_*` + narrow `allow_*` lists
- Grant credentials per task with `[secrets.fnox]` + `secrets = [...]` (experimental) instead of exporting them into `[env]` for every task
- Set `shims.untrusted_config = "skip"` in **global** config when editors or agents open fresh clones — shims warn and run without the untrusted config instead of failing
- Set `MISE_PROMPT=0` where nobody can answer a prompt, and `paranoid = ["config"]` in global config on machines where coding agents can edit a trusted `mise.toml`

**Don't:**

- Assume a hook's `mise run`, a shim, `--help`, or an MCP call will trust a project for you (2026.10.19)

### Daemons and Diagnostics

**Do:**

- Declare long-lived services in `[daemons]` and make tasks depend on them with `daemons = [...]` instead of hand-rolled "start background process, poll for readiness" prerequisite tasks
- Use `port = "auto"` so the same stack runs in several git worktrees without hand-assigned ports
- Encode non-version requirements (native libraries, reachable services) as `[doctor.checks]` so `mise doctor project` explains them with a `hint`
- Use a global `[daemon_providers]` server when many checkouts each need a database
- Use `[doctor.checks.*] depends` to order diagnostics so dependent checks report `blocked` instead of noisy failures
- Run databases and brokers as container daemons (`image = "postgres:18"`, `data_mount`, `proxy = false`) when you'd rather not install them as tools

**Don't:**

- Set `[daemons_settings]` in global or system config — it is ignored there with a warning
- Put a `[doctor.checks]` secret or credential in command output — output is captured and discarded; explain via `description`/`hint` instead
- Expect project `[env]` values inside a container daemon — only the daemon's own `env` table is passed in
- Expect `mise daemons prune` to leave shared-provider databases alone — since 2026.12.4 it drops the ones mise named after deleted checkouts (an explicit `resource` is kept)

### Bootstrap, Dotfiles, and Images

**Do:**

- Use `mise bootstrap` with `[bootstrap]`/`[dotfiles]` to onboard developers and provision fresh machines in one command
- For fleets, use `mise bootstrap remote --rolling` with a `health_check` (or `--parallel`) to push, or `mise bootstrap pull` with SSH-signed commits so hosts converge on their own; template per-host differences with `{{ bootstrap.host.vars.* }}` and `[bootstrap.repeat]`
- Use `mise dot …` for dotfiles and history — `mise bootstrap dotfiles …` is a hidden alias since 2026.10.5
- Retire a managed dotfile with `mode = "absent"` rather than deleting its entry; organize Stow-style trees as `[dotfile_groups]` selected per machine; set `main_checkout = true` on symlinks whose source lives in a git worktree
- Write macOS preferences as `[bootstrap.settings.macos.*]` (2026.11.8) once every machine runs that mise — older mise ignores the new spelling; launchd agents stay under `[bootstrap.macos.launchd.agents]`
- Use unprefixed `[bootstrap.packages]` keys (`git = "latest"`, with `names = { apt = …, dnf = … }`) for cross-distro setups, and `system_packages.prefer` to choose the manager
- Replace `[bootstrap].config_roots` bundles with `conf.d` folder fragments
- Order dependent dotfiles with `depends` (an `fnox` entry that needs a key a group writes first)

**Don't:**

- Run `mise bootstrap packages prune --manager apt|dnf|pacman|aur` without `--dry-run` first — it removes every undeclared package, including ones installed by hand
- Use `[[oci.copy]] source/dest` — the keys are `host`/`image`
- Use `[bootstrap.compose.*] path =` — Compose needs `project_dir` (absolute) + `files`
- Use `ghcr.io/jdx/mise:latest` as a base image — since 2026.9.12 it is a **scratch** image with no shell; use the `debian` tag or `COPY --from=`
- Rely on `[bootstrap].config_roots` — deprecated 2026.9.3, removed 2027.3.3
- Use `mise bootstrap --from-git` — renamed to `--adopt`, **removed in 2026.10.0** (now an unknown-flag error)
- Use `state = "absent"` on `brew:`/`choco:`/… packages — only apt (2026.12.15), pacman, scoop, snap, zypper, macports (and dnf on rpm-ostree with `ostree = "layer"`) remove
- Put `encrypt = true` on symlink/copy/template dotfile entries — it applies to `mode = "track"` only

### Agent Skills

**Do:**

- Let `mise skills sync` choose `.agents/skills` (default since 2026.11.0, with a `.claude/skills` symlink); set `skills.dir` only to override
- Declare third-party agent skills in `[skills]` (experimental) with `mise skills add <url>` and commit `mise.lock`; use `version` to follow releases and `patches` instead of forking

**Don't:**

- Commit a `mise.lock` that records a declared skill (`lockfile_version = 6`) before collaborators and CI are on mise **2026.12.3+**
