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
| [`references/best-practices.md`](references/best-practices.md) | Writing or reviewing config beyond the basics — read the section for your topic | Do/Don't rules for usage specs, tasks, caching and monorepos, tools and lockfiles, environments, security, daemons, bootstrap, and agent skills |
| [`references/deprecations.md`](references/deprecations.md) | Checking whether a key, setting, or backend is deprecated or scheduled for removal | Deprecation Calendar |

---

## Best Practices

These apply to most requests. **Before you write or review config, a script, or a Dockerfile, also read the matching section of [`references/best-practices.md`](references/best-practices.md)**, even when you already know an answer: many of its rules cover behavior that changed recently or fails silently. Its sections are usage specs; tasks; caching, freshness, and monorepos; tools, backends, and lockfiles; environments and configuration; security and trust; daemons and diagnostics; bootstrap, dotfiles, and Docker/OCI images; agent skills.

### DO ✅

- **Always use `usage` field** for task arguments
- Use `${var?}` for required args to fail early; test **boolean** flags with `[ "${usage_x:-false}" = "true" ]` (a `-n` test treats the string `"false"` as on) and **value** args with `[ -n "${usage_x:-}" ]`
- Put `choices` in a child block — `arg "<env>" { choices "dev" "prod" }`; the inline form is silently ignored
- Use `${usage_count_flag:-0}` for count flags — never put `default` on a `count` flag
- Set `description` for discoverability
- Use `sources`/`outputs` for freshness; add `cache = { enabled = true }` (experimental) to restore outputs and replay logs
- Use `outputs = []` for lint/test/typecheck tasks that produce no files
- Use `depends` for task ordering; structured `depends` to pass args/env; `optional = true` for globs that may match nothing
- Use `confirm` for destructive operations
- Use `lock = "<resource>"` for tasks that share a database, simulator, or port across worktrees and parallel `mise run`s, instead of hand-rolled lockfiles or `flock`; `lock = true` serializes one task per repo
- Tag tasks (`tags = ["lint"]`) and select them with `mise run --tag lint` instead of maintaining wildcard-name conventions or aggregate tasks; depend on them with `depends = [{ tag = "lint" }]` instead of listing every lint task
- Use literal `choices` for stable enums, `choices run="cmd"` / `choices env="VAR"` for derivable closed sets (they **validate**), and `complete` only for open-ended or cascading values
- Wrap usage-time templates in TOML `usage` strings with `{% raw %}…{% endraw %}` (`{{ words[PREV] }}`), and branch on `$usage_cmd` for subcommands
- Run `mise tasks validate` in CI — a broken spec silently drops its task's arguments and completion (it also flags `secrets` without `[secrets.fnox]`, secret/sandbox/env conflicts, and missing `daemons`; it does **not** catch `clause` or inline `choices`)
- Group related tasks with namespaces (e.g., `test:unit`, `test:e2e`)
- Share task config via `[task_templates]` + `extends`
- Use `mise.local.toml` for personal overrides (gitignored)
- Prefer aqua backend for security (cosign/SLSA/attestation verification, all native)
- Use `env._.file`/`env._.path` instead of the deprecated top-level `env_file`/`dotenv`/`env_path`
- Redact sensitive values with `redact = true`; use fnox, SOPS, or direct-age for secrets
- Use shims in `.zprofile`/`.bash_profile` and PATH activation in `.zshrc`/`.bashrc`. For Claude Code, add mise's `SessionStart` hook that appends `eval "$(mise hook-env -s bash)"` to `$CLAUDE_ENV_FILE`, so every agent command follows `cd` into a tree's tools and `[env]`; fall back to `mise activate <shell> --shims` for agents without such a hook ([agent shells](references/per-tree-identity.md#ai-agent-shells-ignore-the-tree-after-cd))
- Use `[tool_alias]` (not deprecated `[alias]`)
- Pin tool versions with `mise.lock`; prefer **`[tool_config] locked = true`** for config-root scope over the invocation-wide `locked` setting
- Remember `minimum_release_age` is **already on at 24h** by default for **every** backend (2026.10.15); raise it (e.g. `"7d"`) to harden, or set `"0s"` to opt out — don't assume unset means off
- Use `jdx/mise-action@v5` in GitHub Actions — it handles masking and `--locked` automatically; pin `version:` (or set `minimum_release_age`) knowing v5 waits 24h for new mise releases, set `persist_github_token: true` only if later steps need the token, and use the `mise_env:` input (v5.3) to select `MISE_ENV` for every later step
- Use `MISE_SAFE=1` when reading configs you don't control (fork PRs, untrusted repos, lockfile bots)
- Write `mise use <tool>@latest` to install the newest release — a bare `mise use <tool>` reuses the newest installed version
- Run `mise status` first in an unfamiliar project — it is read-only, offline, and never loads untrusted config

### DON'T ❌

- Use shell positional parameters or `"$@"`-style expansion for arguments
- Use `$args` in PowerShell
- Use inline template functions `{{arg()}}`/`{{option()}}`/`{{flag()}}` in run scripts (deprecated)
- Write `choices` inline (`arg "<env>" choices "a" "b"`) — it parses but validates nothing; use `{ choices "a" "b" }`
- Test boolean flags with `-n` or `${usage_x:+…}` — `default=#false`, `--no-x`, and env-backed flags set the string `"false"`
- Put bare `{{ words[PREV] }}` in a TOML `usage` string — mise renders it first and the task fails to load
- Read `${usage_x}` inside a `complete run=` — usage vars aren't set during completion; use `{{ words[…] }}`
- Write `depends = ["tag:lint"]` — it's looked up as a task name; use `depends = [{ tag = "lint" }]`
- Put `run`, `run_windows`, `file`, or `usage` in a `#MISE` header — they are ignored with a warning (use `#USAGE` lines for args)
- Put mise's own flags after the task name (`mise run --silent build`, not `mise run build --silent`)
- Forget to quote glob patterns in sources
- Set env vars in `env` that deps need (they don't inherit — use structured `depends` with `env`)
- Use `raw = true` unless interactive input is needed (serializes each of its commands, bypasses redactions and the artifact cache)
- Set `MISE_ENV` in `mise.toml` (it determines which files to load — use `.miserc.toml`)
- Use `pkgx:` or `ubi:` tool specs — removed in 2026.9.13 and 2026.11.15 (any command naming a `ubi:` tool errors); move `ubi:` to `github:`/`gitlab:`, giving each binary its own `[tool_alias]`
- Use `ghcr.io/jdx/mise:latest` as a base image — since 2026.9.12 it is a **scratch** image with no shell; use the `debian` tag or `COPY --from=`
- Install new `asdf:` or `vfox:` plugins when aqua/github alternatives exist
- Use `[prepare.*]` — it no longer exists; use `[deps.*]`
- Assume `minimum_release_age` being "unset" means no delay — a **built-in 24h cutoff** applies on every backend; use `"0s"` to truly disable
- Leave typos or other backends' options in tool tables — since 2026.10.14 unknown options **fail the install**
- Set `PATH` in `[env]` — it's ignored; use `_.path`
- Write two `_.source` keys in one `[env]` table — it's a TOML duplicate-key error that rejects the whole file (every shim in the tree fails); use `_.source = [{ path = … }, { path = … }]` or `[[env]]` blocks, and keep env blocks above the first `[tasks.*]` header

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
