---
name: mise
description: Use when working with mise - creating or editing mise.toml, .mise.toml, mise.local.toml, or file tasks; defining tasks and their usage-spec arguments; managing dev tools, backends, and lockfiles; configuring environments, secrets, hooks, daemons, sandboxing, or settings; machine bootstrap and dotfiles; monorepo workspaces; or running any mise CLI command.
---

# Mise Comprehensive Skill

## Table of Contents

- [🔴 STRICT ENFORCEMENT: Usage Field Required](#-strict-enforcement-usage-field-required)
- [Overview](#overview)
- [Reference Files](#reference-files)
- [Best Practices](#best-practices)
  - [DO ✅](#do-)
  - [DON'T ❌](#dont-)
  - [Complete Task Example](#complete-task-example)
  - [Complete File Task Example](#complete-file-task-example)
  - [Complete Dev Tools + Env Example](#complete-dev-tools--env-example)

---

## 🔴 STRICT ENFORCEMENT: Usage Field Required

Define every task argument with the `usage` field (or `#USAGE` lines in a file task) and read it from the `usage_*` environment variables. Don't read task arguments through shell-native positional parameters (`$1`, `"$@"`) or inline Tera functions; the table below gives the reasons. The rule covers how a task receives its arguments — `$1` inside an awk program or a shell function in the script body is unrelated.

### ✅ REQUIRED Pattern

```toml
[tasks.deploy]
description = "Deploy to environment"
usage = 'arg "<env>" help="Target environment" { choices "dev" "staging" "prod" }'
run = 'deploy.sh ${usage_env?}'
```

```bash
#!/usr/bin/env bash
#MISE description="Process files"
#USAGE arg "<input>" help="Input file"
#USAGE arg "[output]" default="out.txt" help="Output file"
echo "Processing ${usage_input?} -> ${usage_output:-out.txt}"
```

### ❌ BLOCKED Patterns

```toml
# BLOCKED: Bash positional arguments
[tasks.bad]
run = 'deploy.sh $1 $2'

# BLOCKED: Bash special variables
[tasks.also_bad]
run = 'process.sh "$@"'

# BLOCKED: Inline Tera templates (deprecated, removed 2027.5.0)
[tasks.deprecated]
run = 'echo {{arg(name="x")}}'
```

### Why This is Enforced

| Benefit | Description |
|---------|-------------|
| **Type Safety** | Arguments validated before execution |
| **Auto-completion** | Shell completions generated automatically |
| **Cross-platform** | Works on bash, zsh, fish, PowerShell |
| **Self-documenting** | `mise run --help` shows all options |
| **No Parsing Bugs** | Eliminates shell quoting/escaping issues |
| **Choices Validation** | Invalid values rejected immediately |

---

## Overview

> **Verified against mise 2026.12.15** (released 2026-12-21) and **usage-lib 7.6.0** (the version that mise bundles), using the live binary (`mise --help`, `mise backends ls`, `mise tasks info --json`, real `mise run` probes), the JSON schema and `settings.toml` at the `v2026.12.15` tag, the docs source at that tag (diffed against `v2026.12.6`), mise's Rust source for deprecation dates, and the `jdx/mise` release notes for every release from 2026.10.4 to 2026.12.15. Linux-only and Windows-only behavior, remote runs, and bootstrap applies come from the docs and release notes. Where docs and release notes disagree, release notes win; where both disagree with the binary, the binary wins.

mise is an all-in-one developer environment tool that manages:

- **Dev tools** — install and manage language runtimes, CLIs, and build tools (20 backends)
- **Tasks** — project-specific commands with argument handling, dependencies (by name or tag), parallel inline scripts, freshness checks, output caching (optionally sandboxed), tags, cross-run locks and lock pools, run history and logs, JSON run reports, and (experimental) retries, tool-version matrices, CI sharding, remote runs over SSH, and a built-in cross-platform shell
- **Environments** — manage env vars, configuration environments, dotenv files (with `find_up`), per-machine `[vars]` prompts, age/sops-encrypted values, and task-scoped fnox secrets
- **Hooks** — run commands on directory changes, project enter/leave, tool install and uninstall
- **Daemons** — long-lived project services (databases, brokers, dev servers, Docker/Podman containers) supervised by pitchfork, startable as a task prerequisite
- **Diagnostics** — project-defined `mise doctor project` checks for requirements tool versions can't express
- **Wrappers** — intercept a command name before it reaches the active toolset
- **Sandboxing** — restrict a task's filesystem/network/env access; `safe` mode for untrusted configs
- **Machine bootstrap** — provision a whole dev machine or a fleet — locally, pushed over SSH (parallel or rolling), or pulled from a signed git repo (system packages, users/groups, privileged files, systemd services, Docker Compose, firewall, git repos, dotfiles, macOS defaults, login shell) via `mise bootstrap`
- **Dotfiles history** — Git-backed checkpoints of tracked config files, with rollback, undo, and optional sharing
- **Shared config** — pull `[tools]`/`[env]`/`[hooks]` fragments from a git repo, OCI artifact, or zip URL with top-level `include`, and task catalogs with `task_config.includes`
- **Tracing** — export `mise run` traces and task logs over OpenTelemetry (experimental)
- **Agent skills** — a built-in `mise` skill, version-matched `SKILL.md` bundles published by `packslip:` tools, plus skills declared in `[skills]` from GitHub, any git repository, or a local directory (experimental), locked and linked into each agent's skills directory
- **Upgrade pull requests** — `mise upgrade --pr` with `[upgrade_prs]` groups, and `mise deps upgrade` for project lockfiles, as a Renovate/Dependabot replacement (experimental)
- **Nix and native libraries** — `nix:` tools and `mise nix` flakes without a system Nix, and `[packages]` for C libraries (experimental)
- **Editor support** — `mise lsp` language server for mise config files; `mise config explain` for key-by-key explanations
- **Automatic tool updates** — keep global tools (e.g. coding agents) current within their request
- **Monorepos** — workspace project graph inference across Cargo/uv/Go/Node, affected-task selection
- **OCI images** — build/push container images containing mise-managed tools

**Key Features:**
- Parallel dependency building (concurrent by default, up to `jobs` setting)
- Last-modified and content-hash (blake3) freshness checking
- Task output artifact caching, local and remote (experimental); `skip_if` probes; `--affected` selection by `sources` (with or without a monorepo)
- File watching (`mise watch` rebuilds on changes)
- Cross-platform argument handling via `usage` spec
- Hierarchical configuration with configuration-environment support
- 20 tool backends (aqua, packslip, github, gitlab, forgejo, npm, cargo, pypi, etc.)
- Security verification (cosign, SLSA, GitHub Attestations, minisign, packslip signer pinning, npm provenance) — all native, no external CLIs — plus OSV vulnerability audits (`mise audit`) and CycloneDX SBOMs (`mise sbom`)
- Secret management (fnox, sops, age encryption)

**Top-level `mise.toml` keys** (41; authoritative, from `https://mise.jdx.dev/schema/mise.json`):
`_`, `alias` (deprecated), `bootstrap`, `completions`, `daemon_groups`, `daemon_providers`, `daemons`, `daemons_settings`, `deps`, `doctor`,
`dotenv` (deprecated), `dotfile_groups`, `dotfiles`, `env`, `env_file` (deprecated), `env_path` (deprecated),
`experimental_monorepo_root` (deprecated), `history`, `hooks`, `include`, `min_version`, `monorepo`, `monorepo_root`, `oci`,
`packages`, `plugins`, `redactions`, `secrets`, `settings`, `shell_alias`, `skills`, `task_config`, `task_templates`, `tasks`, `tool_alias`, `tool_config`,
`tools`, `upgrade_prs`, `vars`, `watch_files`, `wrappers`.

> There is **no `[prepare]` key** — that feature is `[deps]` (the CLI accepts `mise prepare` as an alias for `mise deps`). See [Dependency Preparation](references/deps.md#dependency-preparation-deps).

---

## Reference Files

The full reference lives in `references/`, one file per topic. Before writing or reviewing config for a topic, read its file — each one opens with a contents list, so you can jump to the subsection you need. Facts in these files were verified against the mise version named in the Overview.

| File | Read when | Covers |
|------|-----------|--------|
| [`references/task-definition.md`](references/task-definition.md) | Writing or moving a task (TOML task or file task) | TOML-Based Tasks (in mise.toml), File-Based Tasks (executable scripts), Configuring File Tasks from TOML, Task Grouping (Namespaces), Remote Tasks |
| [`references/usage-spec.md`](references/usage-spec.md) | Adding arguments, flags, choices, validation, or completions to a task | Positional Arguments (arg), Flags (flag), Custom Completions (complete), Accessing Arguments in Scripts, File Task Headers… |
| [`references/task-configuration.md`](references/task-configuration.md) | Setting any task field: depends, env, tools, tags, lock, timeout, retry, shell, extends, vars, secrets | All Task Fields, Retries (`retry`), Per-Task enable_tools, Built-in Shell (`shell = "mise"`), Structured run Array (incl. `{ parallel = [...] }`), Structured depends with Args/Env, Task Locks (lock) and Lock Pools, Task Templates (extends), Global Task Configuration… |
| [`references/running-tasks.md`](references/running-tasks.md) | Running tasks, or explaining `mise run` / `mise watch` flags, output modes, tag selection, run reports, `--at`, or task history/logs | Commands, Execution Flags, Output Modes, Select Tasks by Tag, Run Reports, Run Tasks at Another Revision (--at), Task History and Logs, mise watch Flags… |
| [`references/scaling-tasks.md`](references/scaling-tasks.md) | Running one task across tool versions, splitting tests over CI jobs, or running a task on another machine | Matrix Runs (`matrix`), Sharding (`--shard`), Remote Execution (`--on`) — all experimental |
| [`references/task-dependencies.md`](references/task-dependencies.md) | Ordering tasks, tag dependencies, sources/outputs freshness, `skip_if`, redactions | Dependencies, Tag Dependencies, Freshness with sources/outputs (incl. `!@gitignore`), Conditional Skip (skip_if), Redactions (Experimental), Error Handling |
| [`references/task-caching.md`](references/task-caching.md) | Caching task outputs locally or remotely, or sandboxing a cached task to its declared inputs | Local Artifact Cache, Cache Inputs, Cache Sandbox (`cache.sandbox`), Remote Task Cache, Rust Compiler Action Cache — REMOVED (rust_cache is a no-op) |
| [`references/task-tracing.md`](references/task-tracing.md) | Exporting task traces or logs over OpenTelemetry | Task Tracing with OpenTelemetry (Experimental) |
| [`references/dev-tools.md`](references/dev-tools.md) | Adding or pinning tools, choosing a backend, lockfiles, shims, shell completions, mirror credentials, vulnerability audits, SBOMs, tool CLI commands | Backends Overview, TOML Syntax for Tools, Per-Tool Options, Backend-Specific Configuration, Lazy Tools, Lockfiles, Vulnerability Audit (mise audit)… |
| [`references/upgrade-prs.md`](references/upgrade-prs.md) | Automating tool and dependency upgrades as pull requests | `mise upgrade --pr`, the generated workflow, `[upgrade_prs]` groups, automerge, fixups |
| [`references/nix.md`](references/nix.md) | Installing `nix:` tools, or running flakes and flake shells through mise | nix: Tools, Flakes (mise nix), Flake Shells in exec/run/env, The Store, Settings |
| [`references/packages.md`](references/packages.md) | Declaring native libraries (zlib, openssl) for a project or a task | `[packages]`, `mise packages`, Providers, Locking and Installing |
| [`references/environments.md`](references/environments.md) | Env vars, dotenv files, `MISE_ENV` profiles, secrets, Tera templates | Basic Variables, Special Directives (env._), Profiles / Configuration Environments (MISE_ENV), Required and Redacted Variables, Secrets (fnox, SOPS, age)… |
| [`references/agent-skills.md`](references/agent-skills.md) | Linking agent skills, or declaring skills from GitHub, a git repository, or a local directory | Skills Shipped by Tools, Built-in mise Skill, Linking Skills (`mise skills sync`, `skills.dirs`), Skill Settings, Declared Skills (`[skills]`, Experimental), `mise skills add`, Following Releases, Patches, Local Skills, Locking (lockfile v6), Upgrading |
| [`references/per-tree-identity.md`](references/per-tree-identity.md) | Pinning a different git/gh/npm/Claude Code account per directory tree, sourcing two scripts in one tree, or giving a coding agent's shell the right tools and `[env]` after `cd` | Layout, gh Token Script, Override Trees, Two `_.source` Scripts in One Tree, Git Identity (includeIf), npm and Claude Code Config per Tree, identity Task, Agent Shells (`SessionStart` `hook-env` hook, `--shims`)… |
| [`references/hooks.md`](references/hooks.md) | Running commands on cd/enter/leave/install/uninstall, or `watch_files` | Hook Types (incl. `preuninstall`/`postuninstall`), Syntax, Watch Files, Hook Environment Variables, Per-Tool postinstall (not a hook) |
| [`references/daemons.md`](references/daemons.md) | Declaring long-lived services or making tasks depend on them | Declaring Daemons, Tasks That Require Daemons, Groups, Namespaces, and Cross-Project Daemons, Shared Server Providers ([daemon_providers]), Service Presets… |
| [`references/doctor.md`](references/doctor.md) | Adding project checks for `mise doctor project` | Project Diagnostics ([doctor]) |
| [`references/wrappers.md`](references/wrappers.md) | Intercepting a command name before it reaches a tool | Command Wrappers ([wrappers]) |
| [`references/sandboxing.md`](references/sandboxing.md) | Restricting a task's filesystem/network/env/Unix-socket access, or handling untrusted configs and trust | Sandboxing ([settings.sandbox], `--allow-connect-port`), Unix Sockets (deny_unix / allow_unix), Safe Mode (safe / MISE_SAFE=1), Paranoid Mode (paranoid / MISE_PARANOID), Trust (typed commands, symlinks, `--worktrees`) |
| [`references/bootstrap.md`](references/bootstrap.md) | Provisioning a machine or fleet, macOS preferences and host settings, git config, SSH keys, dotfiles, dotfile groups, dotfiles history | [bootstrap] Configuration, Settings Plugins ([bootstrap.settings], Experimental), Git Config, Host Settings (hostname, timezone), SSH ([bootstrap.ssh]), Tools for Other Accounts, Repeated Resources ([bootstrap.repeat]), Remote Bootstrap over SSH ([bootstrap.remote]) with Fleet Applies, Pull Mode (mise bootstrap pull), Declarative Dotfiles ([dotfiles]), Dotfile Groups ([dotfile_groups]), Dotfiles History (mise dot / [history]) |
| [`references/oci.md`](references/oci.md) | Building or pushing container images with mise tools | OCI Container Images |
| [`references/settings.md`](references/settings.md) | Config file hierarchy, includes, settings, `min_version`, env vars, CI, editors and `mise lsp`, MCP | File Hierarchy, Remote Config Includes (include), Idiomatic Version Files, Key Settings Reference, Minimum Version… |
| [`references/deps.md`](references/deps.md) | Project dependency installation with `[deps]`, or upgrading project lockfiles | Dependency Preparation ([deps]), Upgrading Dependencies (`mise deps upgrade`), Custom Upgrade Providers |
| [`references/monorepo.md`](references/monorepo.md) | Workspace project graph, `--affected`, monorepo task layouts | Workspace Project Graph, Affected Tasks (incl. `affected_ignore`, lockfile attribution, `MISE_AFFECTED*`) |
| [`references/deprecations.md`](references/deprecations.md) | Checking whether a key, setting, or backend is deprecated or scheduled for removal | Deprecation Calendar |

---

## Best Practices

### DO ✅

- **Always use `usage` field** for task arguments
- Use `${var?}` for required args to fail early; test **boolean** flags with `[ "${usage_x:-false}" = "true" ]` (a `-n` test treats the string `"false"` as on) and **value** args with `[ -n "${usage_x:-}" ]`
- Put `choices` in a child block — `arg "<env>" { choices "dev" "prod" }`; the inline form is silently ignored
- Use `${usage_count_flag:-0}` for count flags — never put `default` on a `count` flag
- Set `description` for discoverability
- Use `sources`/`outputs` for freshness; add `cache = { enabled = true }` (experimental) to restore outputs and replay logs
- Use `outputs = []` for lint/test/typecheck tasks that produce no files
- Declare `pass_through_env` for tokens so credential rotation doesn't bust the cache
- Use `depends` for task ordering; structured `depends` to pass args/env; `optional = true` for globs that may match nothing
- Run independent commands inside one task with `run = [{ parallel = ["cargo fmt --check", "cargo clippy"] }]` (2026.12.0) instead of `&`/`wait` in a script — read arguments through `usage`, since they aren't appended to parallel scripts
- Add `sandbox = true` to a cached task's `cache` (experimental, Linux-enforced) so an undeclared input fails the run instead of poisoning the cache — give outputs their own directory
- Use `confirm` for destructive operations
- Use `lock = "<resource>"` for tasks that share a database, simulator, or port across worktrees and parallel `mise run`s, instead of hand-rolled lockfiles or `flock`; `lock = true` serializes one task per repo
- Cap CPU- or memory-heavy tasks machine-wide with a lock pool — `task.lock_pools.cpu = "8"` in **global** config, `lock = { name = "cpu", count = 4 }` per task — and use `if_pool = true` to join a pool only where a machine declares it
- Tag tasks (`tags = ["lint"]`) and select them with `mise run --tag lint` instead of maintaining wildcard-name conventions or aggregate tasks; depend on them with `depends = [{ tag = "lint" }]` instead of listing every lint task
- Use `--output summary` (or `MISE_TASK_OUTPUT=summary`) in agent shells and CI — one line per passed task, full output only for failures; add `--report-file` when a tool needs the results as JSON
- Check `mise tasks history --summary` for slow or flaky tasks, and turn on `task.logs` to keep each task's last output for `mise tasks log <task>`
- Compare against another revision with `mise run --at main bench` (plus `--at-setup` for ignored files) instead of stashing and checking out by hand
- Use literal `choices` for stable enums, `choices run="cmd"` / `choices env="VAR"` for derivable closed sets (they **validate**), and `complete` only for open-ended or cascading values
- Use `validate=` + `validate_error=` for format/range checks (ports, names) — it works in mise and rejects bad input before dependencies run
- Nest `complete` inside its `arg` (`arg "<svc>" { complete run="…" }`) — it keeps the completer beside its arg and wins over a same-named top-level `complete`
- Give a relationship several targets with the child-node form — `flag "--a" { conflicts "--b" "--c" }`, never `conflicts="--b --c"`
- Wrap usage-time templates in TOML `usage` strings with `{% raw %}…{% endraw %}` (`{{ words[PREV] }}`), and branch on `$usage_cmd` for subcommands
- Run `mise tasks validate` in CI — a broken spec silently drops its task's arguments and completion (it also flags `secrets` without `[secrets.fnox]`, secret/sandbox/env conflicts, and missing `daemons`; it does **not** catch `clause` or inline `choices`)
- Group related tasks with namespaces (e.g., `test:unit`, `test:e2e`)
- Share task config via `[task_templates]` + `extends`
- Set a project-wide default shell with `task_config.shell` (project-local `*_default_*_shell_args` are ignored since 2026.7.14)
- Use the per-task `output` field for style; `quiet` only to silence mise's own chatter
- Use `mise.local.toml` for personal overrides (gitignored)
- Prefer aqua backend for security (cosign/SLSA/attestation verification, all native)
- Use `additional_asset_patterns` when several archives compose **one** tool; `[tool_alias]` when they are **independent** tools
- Use `env._.file`/`env._.path` instead of the deprecated top-level `env_file`/`dotenv`/`env_path`
- Set `expand = true` on a structured env file only when you actually want shell expansion
- Redact sensitive values with `redact = true`; use fnox, SOPS, or direct-age for secrets
- Use templates for dynamic values instead of hardcoding paths
- Use shims in `.zprofile`/`.bash_profile` and PATH activation in `.zshrc`/`.bashrc`. For Claude Code, add mise's `SessionStart` hook that appends `eval "$(mise hook-env -s bash)"` to `$CLAUDE_ENV_FILE`, so every agent command follows `cd` into a tree's tools and `[env]`; fall back to `mise activate <shell> --shims` for agents without such a hook ([agent shells](references/per-tree-identity.md#ai-agent-shells-ignore-the-tree-after-cd))
- Use `[tool_alias]` (not deprecated `[alias]`)
- Pin tool versions with `mise.lock`; prefer **`[tool_config] locked = true`** for config-root scope over the invocation-wide `locked` setting
- Remember `minimum_release_age` is **already on at 24h** by default for **every** backend (2026.10.15); raise it (e.g. `"7d"`) to harden, or set `"0s"` to opt out — don't assume unset means off
- Use `group` to express "exactly one of these flags" instead of hand-rolling the check in the script
- Use `version_order = "semver"` on aqua/github/gitlab/forgejo/http tools whose releases include backport lines, and `"published_at"` (github/gitlab/forgejo) for `prerelease = true` repos whose tags don't sort
- Use `mise lock --bump` to advance fuzzy selectors without touching `mise.toml`
- Use `jdx/mise-action@v5` in GitHub Actions — it handles masking and `--locked` automatically; pin `version:` (or set `minimum_release_age`) knowing v5 waits 24h for new mise releases, set `persist_github_token: true` only if later steps need the token, and use the `mise_env:` input (v5.3) to select `MISE_ENV` for every later step
- Use `MISE_SAFE=1` when reading configs you don't control (fork PRs, untrusted repos, lockfile bots)
- Use `mise trust --worktrees` once for a repo with many (or bare-repo) worktrees, and `mise trust` inside a project whose `mise.toml` is a symlink — trust in the link's target doesn't count
- Sandbox risky tasks with `deny_*` + narrow `allow_*` lists
- Declare `[monorepo].config_roots` explicitly instead of relying on filesystem walking
- Use `mise run --affected` in CI to skip untouched work — by project in a monorepo, by task `sources` elsewhere (2026.11.3); add `--affected-committed` in CI if stray working-tree files might widen the set, and clone with `fetch-depth: 0`
- Use `mise bootstrap` with `[bootstrap]`/`[dotfiles]` to onboard developers and provision fresh machines in one command
- For fleets, use `mise bootstrap remote --rolling` with a `health_check` (or `--parallel`) to push, or `mise bootstrap pull` with SSH-signed commits so hosts converge on their own; template per-host differences with `{{ bootstrap.host.vars.* }}` and `[bootstrap.repeat]`
- Use `mise dot …` for dotfiles and history — `mise bootstrap dotfiles …` is a hidden alias since 2026.10.5
- Prefer the **`packslip:`** backend when the publisher ships signed manifests — best provenance, plus version-matched completions, man pages, and agent skills
- Prefer **`pypi:`** over `pipx:` in new configs (they are separate tool identities — don't switch an existing pin casually)
- Use `lazy = true` for machine-wide tools you rarely invoke; declare `lazy_bins` for non-registry backends
- Declare long-lived services in `[daemons]` and make tasks depend on them with `daemons = [...]` instead of hand-rolled "start background process, poll for readiness" prerequisite tasks
- Use `port = "auto"` so the same stack runs in several git worktrees without hand-assigned ports
- Encode non-version requirements (native libraries, reachable services) as `[doctor.checks]` so `mise doctor project` explains them with a `hint`
- Replace the deprecated `output = "quiet"` mode with an explicit style plus `task.quiet = true`
- Commit the `.mise/locks/` sidecar directory alongside a revision-2+ `mise.lock` (`mise lock --sidecars` lists it)
- Put any task field except `run`/`run_windows`/`file`/`usage` straight into `#MISE` headers (2026.10.14+); use a metadata-only `[tasks.<name>]` block only when older mise must also honor `timeout`/`vars`/sandbox fields
- Share tools/env/hooks across repos with a top-level `include = ["git::…?ref=<sha>"]` and tasks with `task_config.includes = ["oci::…@sha256:…"]` — pin by SHA/digest
- Retire a managed dotfile with `mode = "absent"` rather than deleting its entry; organize Stow-style trees as `[dotfile_groups]` selected per machine; set `main_checkout = true` on symlinks whose source lives in a git worktree
- Write macOS preferences as `[bootstrap.settings.macos.*]` (2026.11.8) once every machine runs that mise — older mise ignores the new spelling; launchd agents stay under `[bootstrap.macos.launchd.agents]`
- Use unprefixed `[bootstrap.packages]` keys (`git = "latest"`, with `names = { apt = …, dnf = … }`) for cross-distro setups, and `system_packages.prefer` to choose the manager
- Use a global `[daemon_providers]` server when many checkouts each need a database
- Replace `[bootstrap].config_roots` bundles with `conf.d` folder fragments
- Use `task_config.excludes` to keep stray executables out of file-task discovery
- Put shared task flags in a `[task_templates]` `usage` and let extending tasks add their own — since 2026.9.11 the two **merge**, so stop copying flags into every task
- Use `#MISE extends="<template>"` in file tasks to inherit tools/env/vars/usage (the template's `run` is ignored there — the script is the command)
- Use `skip_if` for "already done?" probes (workspace exists, image pushed) instead of hand-rolled early exits in the script
- Add `"!@gitignore"` after broad `sources` globs so build artifacts and other ignored, untracked files don't make a task stale
- Grant credentials per task with `[secrets.fnox]` + `secrets = [...]` (experimental) instead of exporting them into `[env]` for every task
- Attach `mise lsp` to TOML files in your editor and run `mise config explain` to catch unknown/deprecated keys — unknown tool options now **fail installs**
- Put personal overrides that must beat every project (`AWS_PROFILE`, a pinned tool) in `~/.config/mise/config.override.toml` (`--override`)
- Collect per-developer values with `[vars.x] prompt = "…"` + `mise vars prompt` rather than asking people to edit `mise.local.toml`
- Keep global CLIs current with `auto_update` / `tool_update.global_auto` in **global** config (never in a project)
- Run `mise lock` before `--locked` CI — since 2026.11.0 locked mode fails on any URL entry without a checksum — and gate PRs with the offline `mise lock --check` (not `--dry-run`, which now hits the network)
- Gate CI on `mise audit` (exits 1 on OSV advisories; tools it can't check are listed, never passed as clean) and fix with `mise upgrade --vulnerable`
- Restrict a locked-down machine to trusted backends with `enable_backends = ["core", "aqua", "github"]` rather than enumerating `disable_backends`
- Pin `checksum` on a `github:`/`gitlab:`/`forgejo:` tool whose release checksum file is unreadable or lists the asset without a usable hash — since 2026.11.15 that install fails closed
- Set `task.ls_global = false` in global config to keep personal global tasks out of `mise tasks ls` in projects (`--include-global` shows them)
- Set `bump = false` on tools that must stay on their line (e.g. `node = { version = "lts", bump = false }`) so `mise upgrade --bump` leaves them alone
- Keep `npm.provenance` on (the default since 2026.11.1); commit the `provenance = { repository = … }` pins `mise install` writes into `mise.lock`
- Name groups of configuration environments with `[env_sets]` in a shared `miserc.toml` and select one name per machine
- Order dependent dotfiles with `depends` (an `fnox` entry that needs a key a group writes first)
- In CI, cache `~/.cache/mise/downloads-cas` (verified) rather than installed tools, and `mise lock --platform …` every CI platform
- Let `mise skills sync` choose `.agents/skills` (default since 2026.11.0, with a `.claude/skills` symlink); set `skills.dir` only to override
- Use `[doctor.checks.*] depends` to order diagnostics so dependent checks report `blocked` instead of noisy failures
- Run tasks named `lsp`, `vars`, `secrets`, or `installs` with `mise run <name>` — the bare form now hits built-in commands (likewise `mise tasks set`/`rm`/`remove` are now subcommands)
- Script task edits with `mise tasks add --force`, `mise tasks set`, and `mise tasks rm --yes` (preview with `--dry-run --json`); `--env local` keeps a personal task in `mise.local.toml`
- Block until a file changes with `mise watch <task> --once` (exits with the task's status) instead of a sleep/poll loop
- Add personal bin dirs with `_.path = { path = ["~/bin"], position = "append" }` so they can't shadow mise-managed tools
- Use `--no-global` (or `--project`) on `ls`, `outdated`, `upgrade`, and `tasks ls` to leave out global config
- Write `mise use <tool>@latest` to install the newest release — a bare `mise use <tool>` reuses the newest installed version
- Anchor `version_regex` (`'^v\d+\.\d+\.\d+$'`) on github/gitlab/forgejo tools — it matches anywhere in the raw tag
- Set `registry_index = "priority"` on `pypi:` tools whose `registry_url` index hosts only your own packages
- Behind a TLS-inspecting proxy, set `extra_ca_certs` (global config or `MISE_EXTRA_CA_CERTS`) instead of replacing `SSL_CERT_FILE`
- Run databases and brokers as container daemons (`image = "postgres:18"`, `data_mount`, `proxy = false`) when you'd rather not install them as tools
- Document variables a task's script reads with a usage `env "MYAPP_HOME" help="…"` node (mise 2026.12.1+; docs-only, makes the name known to `unknown_env`) — keep `env="VAR"` on an `arg`/`flag` for values
- Keep every `#USAGE` line in one contiguous header block — since 2026.12.5 later `#USAGE` lines are ignored with a warning
- Add `affected_ignore = ["README.md", "**/docs/**/*.md"]` to `[monorepo]` so doc-only changes don't select projects under `--affected`
- In a task that narrows its own work with `MISE_AFFECTED_BASE`, set `outputs = []` and `cache = { enabled = false }`
- Put cleanup that must follow tool removal (completions, caches) in a **global** `postuninstall` hook reading `$MISE_UNINSTALLED_TOOLS`
- Set `shims.untrusted_config = "skip"` in **global** config when editors or agents open fresh clones — shims warn and run without the untrusted config instead of failing
- Declare third-party agent skills in `[skills]` (experimental) with `mise skills add <url>` and commit `mise.lock`; use `version` to follow releases and `patches` instead of forking
- Upload `mise audit --format sarif` to GitHub code scanning, and use `mise audit --monorepo` to check every config root

- Run `mise status` first in an unfamiliar project — it is read-only, offline, and never loads untrusted config
- Set `MISE_PROMPT=0` where nobody can answer a prompt, and `paranoid = ["config"]` in global config on machines where coding agents can edit a trusted `mise.toml`
- Use `retry` only for tasks known to be flaky (experimental) and watch for `flaky` in the run report, rather than looping in the script
- Use `matrix` + `--matrix-json` and `--shard K/N` (experimental) so CI and local runs share one definition
- Narrow a task's cache key with `enable_tools = [...]` when it calls few of the project's tools
- Use `^src/**` in `sources` when a monorepo task must rerun on upstream projects' changes
- Give mirrors and private indexes a login with `[settings.http.credentials."<host>"]` in global config instead of putting credentials in URLs
- Put cleanup for one tool in its own `postuninstall` option

### DON'T ❌

- Write `${usage_x}` under `shell = "mise"` — the built-in shell keeps `${…}` literal; use `$usage_x`
- Run `mise bootstrap packages prune --manager apt|dnf|pacman|aur` without `--dry-run` first — it removes every undeclared package, including ones installed by hand
- Expect a higher-precedence `aqua.registries = []` or `url_replacements = {}` to clear lower config files' entries — they combine since 2026.12.8
- Write `"latest"` or a bare version in `[packages]` — use `"*"`, `"==1.3.2"`, or `">=1.2"`; and don't commit its lockfile (`lockfile_version = 7`) before everyone is on mise **2026.12.15+**
- Rely on Bun's default trusted packages running their scripts under `npm:` tools — since 2026.12.11 list them in `allow_builds`
- Use shell positional parameters or `"$@"`-style expansion for arguments
- Use `$args` in PowerShell
- Use inline template functions `{{arg()}}`/`{{option()}}`/`{{flag()}}` in run scripts (deprecated)
- Use usage attributes that still don't exist: `parse`, flag `config=`, `config_alias`, or a 2-positional `example` — they hard-error
- Use `clause`, `external_subcommand`, `multicall`, `version`, or `long_version` in task specs — they misbehave in mise (and `clause` breaks completion for every task)
- Write `choices` inline (`arg "<env>" choices "a" "b"`) — it parses but validates nothing; use `{ choices "a" "b" }`
- Test boolean flags with `-n` or `${usage_x:+…}` — `default=#false`, `--no-x`, and env-backed flags set the string `"false"`
- Put bare `{{ words[PREV] }}` in a TOML `usage` string — mise renders it first and the task fails to load
- Read `${usage_x}` inside a `complete run=` — usage vars aren't set during completion; use `{{ words[…] }}`
- Use the `slice` filter in completion templates — it isn't available, and the arg silently falls back to file completion
- Assume the old usage 4.x limits still apply — `flag { alias }`, `required_if`, `required_unless`, `overrides`, `conflicts`, and `requires` all work under v6, and `double_dash="required"` is now enforced
- Expect `arg "<start> <end>"` fixed arity to produce two env vars — both values land in the first
- Write a `usage` spec that is only a `mount` — with no `arg`, `flag`, or `cmd`, mise ignores the spec at run time (TOML and file tasks); add an arg/flag or put the mount in a `cmd`
- Give a relationship property several targets (`conflicts="--b --c"`) or repeat it — it's a load-time error (usage 7.1.5+, bundled since 2026.11.x) and silently mis-enforced before that; use the child-node form
- Rely on a subcommand to skip a parent's `required`/`requires`/`conflicts` flag rules — since usage 7.4.0 (mise 2026.11.10) they're enforced under subcommands (`subcommand_negates_reqs #true` still relaxes `required`/`requires`)
- Write `depends = ["tag:lint"]` — it's looked up as a task name; use `depends = [{ tag = "lint" }]`
- Set `deny_unix`/`allow_unix` on tasks that run on macOS or Linux < 7.1 — the task fails before it runs (Windows warns and runs unrestricted)
- Put `run`, `run_windows`, `file`, or `usage` in a `#MISE` header — they are ignored with a warning (use `#USAGE` lines for args)
- Put `redactions` inside `[tasks.x]` — it's a top-level key only; in a task it is a parse error
- Assume `sources` freshness ignores gitignored files — it doesn't (only `mise watch` does)
- Assume `interactive = true` lets other tasks keep running — it blocks them all
- Expect a `confirm` prompt to work in a TTY-less agent shell or CI — pass `--yes`
- Rely on `usage_*` leaking into nested tasks (invocation-local since 2026.7.6 — pass via `env=` or structured `depends`)
- Assume `--quiet` changes output style (it no longer does — use `--output`)
- Put mise's own flags after the task name (`mise run --silent build`, not `mise run build --silent`)
- Forget to quote glob patterns in sources
- Set env vars in `env` that deps need (they don't inherit — use structured `depends` with `env`)
- Use `raw = true` unless interactive input is needed (serializes each of its commands, bypasses redactions and the artifact cache)
- Set `MISE_ENV` in `mise.toml` (it determines which files to load — use `.miserc.toml`)
- Set `auto_env` in `mise.toml` — it is read during early init and has no effect there
- Set `locked = true` in a project config expecting project scope — all settings are global in scope
- Hand-place mise-looking shims in the shims directory — `mise reshim` replaces/removes entries it recognizes as its own (unrelated files are left alone)
- Use `pkgx:` or `ubi:` tool specs — removed in 2026.9.13 and 2026.11.15 (any command naming a `ubi:` tool errors); move `ubi:` to `github:`/`gitlab:`, giving each binary its own `[tool_alias]`
- Use `mise use -E staging` to write `mise.staging.toml` — the global `-E` only selects the load env; use `mise use -e staging`
- Use `[[oci.copy]] source/dest` — the keys are `host`/`image`
- Use `[bootstrap.compose.*] path =` — Compose needs `project_dir` (absolute) + `files`
- Use tool options — inline (`"tool[opt=…]"`) or a tool table with any option — in shared configs expecting them to load untrusted; they require `mise trust`
- Compute a version alias by running the same tool (`exec(command='node --version')`)
- Use `MISE_RAW=1` without knowing it sets `MISE_JOBS=1`
- Install new `asdf:` or `vfox:` plugins when aqua/github alternatives exist
- Use `[prepare.*]` — it no longer exists; use `[deps.*]`
- Use `vars.mise` (rejected) or `env.mise.*` / `value`/`values` inside `_.file`/`_.path`/`_.source` (parse errors since 2026.12.0) — use `vars._`/`env._` and `path`
- Expect `bin_path` to support bare `{{os}}`/`{{arch}}` — use the `os()` / `arch()` functions
- Expect a **subtask** reached via `run = [{ task = "…" }]` to start its own `daemons` — declare the requirement on the task you actually invoke
- Assume switching `pipx:` → `pypi:` is a rename — it creates a **separate installation and lock entry**
- Commit a new (revision-5) `mise.lock` before collaborators and CI are on mise **2026.11.15+** (revision 4 needs 2026.11.1+, revision 3 needs 2026.9.16+) — older versions cannot read it
- Use `ghcr.io/jdx/mise:latest` as a base image — since 2026.9.12 it is a **scratch** image with no shell; use the `debian` tag or `COPY --from=`
- Set `[daemons_settings]` in global or system config — it is ignored there with a warning
- Put a `[doctor.checks]` secret or credential in command output — output is captured and discarded; explain via `description`/`hint` instead
- Rely on `[bootstrap].config_roots` — deprecated 2026.9.3, removed 2027.3.3
- Use `rust_cache` — it is a **deprecated no-op** that silently does nothing; use [mbx](https://mr-boxington.jdx.dev/getting-started)
- Assume `minimum_release_age` being "unset" means no delay — a **built-in 24h cutoff** applies on every backend; use `"0s"` to truly disable
- Declare the same flag in both a task template's `usage` and the extending task's — it gets listed **twice**
- Expect `depends = []` on a task to cancel an inherited `depends` — it still inherits the template's
- Assume `mise upgrade` frees disk immediately — replaced versions are kept for `upgrade.prune_after` (24h); use `--prune` to force
- Rely on the old HTTP dedup/symlink layout — own-directory extraction is the default since 2026.9.6; set `shared_extraction = true` to opt back in
- Use `mise bootstrap --from-git` — renamed to `--adopt`, **removed in 2026.10.0** (now an unknown-flag error)
- Assume `curl https://mise.run | sh` or `mise self-update` gets the newest release — both wait 24h unless `MISE_VERSION` is pinned
- Name multi-word `conf.d` fragments with dots (`node.tools.toml`) — they become environment selectors in 2027.8.10; use hyphens
- Expect `otel.enabled` alone to export traces — `experimental = true` and an `OTEL_EXPORTER_OTLP_*ENDPOINT` must also be set (and `otel.logs` turns task TTYs into pipes)
- Leave typos or other backends' options in tool tables — since 2026.10.14 unknown options **fail the install**
- Use `git::`/`oci::` task includes or `file = "git::…"` without `experimental = true` (gated since 2026.10.5)
- Put secrets in task `env`, `cache.env`/`global_env` values, `vars`, or `command_inputs` when a remote task cache is configured — the action description is uploaded verbatim (use `pass_through_env`)
- Set `PATH` in `[env]` — it's ignored; use `_.path`
- Write two `_.source` keys in one `[env]` table — it's a TOML duplicate-key error that rejects the whole file (every shim in the tree fails); use `_.source = [{ path = … }, { path = … }]` or `[[env]]` blocks, and keep env blocks above the first `[tasks.*]` header
- Name a structured env file `.env.yml` — only `.json`/`.yaml`/`.toml` are structured; `.yml` is parsed as dotenv
- Use `state = "absent"` on `apt:`/`brew:`/`choco:`/… packages — only pacman, scoop, snap, zypper, macports (and dnf on rpm-ostree with `ostree = "layer"`) remove
- Put `encrypt = true` on symlink/copy/template dotfile entries — it applies to `mode = "track"` only
- Use the old `auto_update`/`auto_update_check_duration` settings — they're `self_update.auto`/`self_update.check_duration` now (the per-tool `auto_update` option is a different feature)
- Rely on a `.config/mise.toml`-relative `exec()`/`read_file()` resolving from the project root — they run in the config file's directory
- Assume a hook's `mise run`, a shim, `--help`, or an MCP call will trust a project for you (2026.10.19)
- Set `lockfile_mode = "merge"` — deprecated (warns from 2027.4.0, removed 2027.10.0); delete the line
- Set `system_packages.elevate_with`, `extra_ca_certs`, or `tool_request_limit` in a project `mise.toml` — they are global-only and ignored with a warning
- List `secrets` on a remote (`git::`/`oci::`/`zip::`) task — it's refused; personal fnox keys and global-config tasks are fine since 2026.11.12, but `--secrets-all` still omits personal keys the task doesn't name
- Set `MISE_USE_TOML=0` — deprecated (removed 2027.11.0); use `mise use --path .tool-versions` or `MISE_GLOBAL_CONFIG_FILE=~/.tool-versions`
- Pin Temurin hotfixes in the old encoded form (`temurin-25.0.4+101`) — since 2026.11.12 it's `temurin-25.0.4.1+1`
- Use `--local` / `-l` on `ls`, `outdated`, `upgrade`, or `tasks ls` — deprecated in favor of `--no-global` (removed 2027.7.0)
- Re-run `mise tasks add` on an existing name without `--force` — replacing a different task that way is deprecated (refused from 2028.5.0)
- Confuse `mise tasks add -e/--env <ENV>` (writes `mise.<ENV>.toml`, loaded only with `MISE_ENV`) with `--env-var KEY=VALUE` (the task's `env`)
- Mix `env`/`vars` and `version` in one tool-option Tera expression (`{{ env.D ~ version }}`) — it renders at install time with `env`/`vars` empty; use separate `{{ }}` blocks
- Expect project `[env]` values inside a container daemon — only the daemon's own `env` table is passed in
- Put `--tag` after the task name (`mise run test --tag slow` passes it to the task) — `mise run --tag slow test`
- Give a long-running task (dev server, watcher) `summary` output — it prints nothing until it exits; set `output = "interleave"` on it
- Use `unknown_env prefix="MISE_"` — mise's own `MISE_*` variables aren't exempt, so every run fails
- Put a usage `env "VAR"` node in a task spec that must run on mise older than 2026.12.1 — it's `unsupported spec key env` there; and don't expect it to set or default the variable (it's documentation only, no `default=`)
- Commit a `mise.lock` that records a declared skill (`lockfile_version = 6`) before collaborators and CI are on mise **2026.12.3+**
- Put `yes`, `paranoid`, or other settings in a global `config.<env>.toml` whose env name a project `.miserc.toml` could select — since 2026.12.2 project-selected envs load those global files too
- Expect `mise daemons prune` to leave shared-provider databases alone — since 2026.12.4 it drops the ones mise named after deleted checkouts (an explicit `resource` is kept)
- Rely on `*` crossing directories in `_.file` globs (only `**` does since 2026.11.15), or put a template inside the glob pattern — only the directory part may be templated
- Combine the npm `node = "26"` tool option with locked mode (`--locked`, `locked = true`, `[tool_config] locked`) — locked mode refuses the option
- Expect `.go-version`-less Go projects to pick up `go 1.22` from `go.mod` — minimum-version floors aren't read since 2026.11.0; add `toolchain goX.Y.Z` or pin in `mise.toml`
- Use `zip::` includes under paranoid mode or expect them to be pinned — a URL names no content; prefer `git::…?ref=<sha>` / `oci::…@sha256:` for anything you don't control
- Expect a project `.miserc.toml` `env = []` to turn off environments your global miserc selects — since 2026.11.0 it can only add; use `-E` for one command

### Complete Task Example

```toml
[tasks.deploy]
description = "Deploy application to environment"
alias = "d"
depends = ["build", "test"]
usage = '''
arg "<env>" help="Target environment" { choices "dev" "staging" "prod" }
flag "-f --force" help="Skip confirmation"
flag "--dry-run" help="Preview only"
'''
env = { DEPLOY_TIMESTAMP = "{{now()}}" }
pass_through_env = ["DEPLOY_TOKEN"]
tools = { node = "22" }
sources = ["dist/**/*"]
timeout = "5m"
output = "keep-order"
confirm = { message = "Deploy to {{usage.env}}?", yes = "Deploy", no = "Cancel", default = "no" }
skip_if = "./scripts/is-deployed.sh {{usage.env}}"   # 2026.10.10: exit 0 ⇒ skip (counts as success)
run = '''
#!/usr/bin/env bash
set -euo pipefail

if [ "${usage_dry_run:-false}" = "true" ]; then
  echo "DRY RUN: Would deploy to ${usage_env?}"
  exit 0
fi

./scripts/deploy.sh "${usage_env?}"
'''
```

### Complete File Task Example

```bash
#!/usr/bin/env bash
#MISE description="Run database migrations"
#MISE alias="migrate"
#MISE depends=["db:check"]
#MISE tools.postgresql="16"
#MISE timeout="10m"
#USAGE arg "<direction>" help="Migration direction" {
#USAGE   choices "up" "down"
#USAGE }
#USAGE flag "-n --count <n>" default="1" help="Number of migrations"
#USAGE flag "--dry-run" help="Preview SQL only"

set -euo pipefail

direction="${usage_direction?}"
count="${usage_count:-1}"

if [ "${usage_dry_run:-false}" = "true" ]; then
  echo "Would run $count migration(s) $direction"
  exit 0
fi

migrate "$direction" -n "$count"
```

### Complete Dev Tools + Env Example

```toml
min_version = "2026.11.2"

[settings]
jobs = 8
task.output = "interleave"
task.timings = true
lockfile = true
minimum_release_age = "7d"

[tools]
node = "22"
python = { version = "3.12", postinstall = "pip install -r requirements.txt" }
"aqua:BurntSushi/ripgrep" = "latest"
"npm:prettier" = "latest"

[env]
NODE_ENV = "development"
DATABASE_URL = { required = "Set postgres connection string" }
API_KEY = { value = "{{env.API_KEY}}", redact = true }
_.path = ["./node_modules/.bin", "{{config_root}}/scripts"]
_.file = [".env", ".env.local"]
_.python.venv = { path = ".venv", create = true, uv_create_args = ["--seed"] }

[hooks]
enter = "echo 'Welcome to {{vars.project_name}}'"

[vars]
project_name = "myapp"

[task_config]
shell = "bash -c"

[task_config.input_groups]
lockfiles = ["package-lock.json", "uv.lock"]

[task_templates.node-script]
tools = { node = "22" }
env = { NODE_OPTIONS = "--enable-source-maps" }

[tasks.dev]
description = "Start development server"
extends = "node-script"
depends = ["build"]
run = "npm run dev"

[tasks.build]
description = "Build project"
extends = "node-script"
sources = ["src/**/*.ts", "tsconfig.json", "@group:lockfiles"]
outputs = ["dist/**"]
run = "tsc --build"

[tasks.test]
description = "Run tests"
tags = ["ci"]
depends = ["build"]
sources = ["src/**/*.ts", "test/**/*.ts"]
outputs = []
lock = "test-db"           # one test run at a time on this machine
run = "vitest run"
```
