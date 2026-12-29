# mise Plugin for Claude Code

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Installation](#installation)
- [Use Cases](#use-cases)
  - [Task Definition with Arguments](#1-task-definition-with-arguments)
  - [File-Based Tasks for Migrations](#2-file-based-tasks-for-migrations)
  - [Build Pipeline with Caching](#3-build-pipeline-with-caching)
  - [Dev Tool Setup](#4-dev-tool-setup)
  - [Environment Configuration](#5-environment-configuration)
  - [Hooks and Watchers](#6-hooks-and-watchers)
  - [New Developer Machine Setup](#7-new-developer-machine-setup)
  - [Sandboxing Untrusted Tasks](#8-sandboxing-untrusted-tasks)
  - [Task Output Caching](#9-task-output-caching)
  - [Monorepo Affected-Task Selection](#10-monorepo-affected-task-selection)
  - [Project Services as Task Prerequisites](#11-project-services-as-task-prerequisites)
  - [Project Requirements Checks](#12-project-requirements-that-tool-versions-cant-express)
  - [Sharing Config and Tasks Across Repos](#13-sharing-tools-env-and-tasks-across-repositories)
- [Advanced Examples](#advanced-examples)
  - [Multi-Environment Terraform Deployment](#1-multi-environment-terraform-deployment-with-dynamic-completions)
  - [Dockerized Microservice Pipeline](#2-dockerized-microservice-build-pipeline-with-caching)
  - [Release Automation](#3-full-release-automation-with-changelog-generation)
  - [Database Management Suite](#4-database-management-suite-with-migration-tracking)
  - [Kubernetes Deployment Orchestration](#5-kubernetes-deployment-orchestration-with-namespace-management)
- [What's Covered](#whats-covered)
- [Requirements](#requirements)
- [How It Works](#how-it-works)
- [Updating the Skill](#updating-the-skill)
- [License](#license)

---

## Overview

A Claude Code plugin that teaches Claude how to work with [mise](https://mise.jdx.dev/) — the all-in-one developer environment tool. This covers the complete mise ecosystem: task definition, dev tool management, environment configuration, hooks, and the full usage spec for argument handling.

When installed, Claude will:
- Use the `usage` field for all task arguments (never shell-native `$1`/`$@` patterns)
- Generate correct TOML-based and file-based tasks with proper configuration
- Configure dev tools across 20 backends (packslip, aqua, github, npm, cargo, pypi, spinel, etc.)
- Set up environment variables, configuration environments, dotenv loading, and secrets
- Create hooks and file watchers
- Cache task outputs and replay logs instead of rebuilding (local and remote), and trace `mise run` over OpenTelemetry
- Share tools, env, and hooks across repos with remote `include`, and tasks with OCI task catalogs
- Declare long-lived project services in `[daemons]`, make tasks wait on them (and stop them after the run), or share one database server per machine with `[daemon_providers]`
- Encode project requirements as `[doctor.checks]` for `mise doctor project`
- Wire up monorepos — workspace project graphs and `mise run --affected` in CI
- Sandbox risky tasks and read untrusted configs safely (`MISE_SAFE=1`)
- Provision whole machines with `mise bootstrap`, locally or over SSH (system packages, users, files, services, firewall, Docker Compose, git repos, dotfiles, macOS defaults)
- Manage dotfiles with `mise dot` — Stow-style dotfile groups, declarative removal, and Git-backed history with rollback and sharing
- Link version-matched agent skills, and declare, patch, and lock third-party skills from GitHub, any git repository, or your npm dependencies with `[skills]`
- Run one task across tool versions, CI shards, or a remote host, and retry flaky tasks (experimental)
- Open upgrade pull requests for tools, project dependencies, actions, images, submodules, and flake inputs with `mise upgrade --pr`, with or without `[upgrade_prs]` groups (experimental)
- Load a Nix flake's dev shell from `[flake]` in `mise.toml` without installing Nix (experimental)
- Follow mise best practices throughout — including the usage-spec traps verified against the live binary (TOML `usage` strings are Tera-rendered, completers mise shadows, attributes that still hard-error) and the fields that have quietly become no-ops

The repository holds two plugins, each a pure skill with no commands, hooks, or MCP servers. They activate automatically whenever you work with mise:

| Plugin | Covers |
|--------|--------|
| [`mise`](plugins/mise/README.md) | Tasks, environments, hooks, daemons, monorepos, sandboxing, settings |
| [`mise-tools`](plugins/mise-tools/README.md) | Dev tools, lockfiles, packages, machine bootstrap, dotfiles, OCI images, agent skills, per-tree accounts |

## Features

### Tasks
- **Strict `usage` field enforcement** — all arguments use mise's cross-platform usage spec
- **TOML and file-based tasks** — inline tasks and executable scripts with `#MISE`/`#USAGE` headers
- **Complete usage spec (usage-lib 7.7)** — positional args, flags, choices (literal, `env=`, and command-backed `run=`), `validate=` expressions, custom and delegated completions, `$usage_cmd` subcommand routing, variadic args, defaults, env binding, plus `group`/`flagset`/`output` nodes and relationship attributes (`required_if`, `conflicts`, `requires`, `exclusive`, enforced under subcommands too), `unknown_env` typo checks, `env` nodes that document the variables a script reads, and `~`/`$VAR/` path completion
- **Task dependencies** — `depends`, `depends_post`, `wait_for` with parallel execution and `optional` globs, plus tag dependencies (`{ tag = "lint" }`)
- **Freshness** — `sources`/`outputs` with `!` exclusions, `!@gitignore`, and brace globs, including `auto` mode; dependency state that carries across runs, and dependency outputs judged by content
- **Output caching** — `cache = { enabled = true }` restores artifacts and replays logs; `outputs = []` result-only caching; local and remote stores
- **Task templates** — `[task_templates]` + `extends` with documented override/deep-merge rules, and `usage` flags that **merge** rather than replace
- **Daemon prerequisites** — `daemons = [...]` starts and waits for project services before the task body runs, and `{ name = "api", stop = "after" }` stops them when the run ends
- **Per-task config environments** — `mise_env = "test"` gives one task the env, vars, and tools of `mise.test.toml`
- **Tags, locks, and run records** — `tags` + `mise run --tag`, cross-worktree `lock` and counted `task.lock_pools`, `mise run --multi`, `summary` output, JSON `--report-file`, `mise run --at <rev>`, and `mise tasks history`/`log`
- **Matrix, shards, and remote runs** — `matrix` tool-version cells with `--matrix-json` for GitHub Actions, `mise run --shard K/N`, and `mise run --on <host>` over SSH (experimental)
- **Retries and the built-in shell** — `retry` with flaky-task reporting, and `shell = "mise"` for scripts that behave the same on Linux, macOS, and Windows (experimental)
- **Per-task tool sets** — `enable_tools` keeps unrelated tools out of a task's `PATH` and cache key, `task_config.project_tools_only` drops tools that only your global config provides, and `mise tasks plan` previews every task call
- **Per-task output control** — `output` style field, `timeout`, `confirm` with custom answer labels, structured `run`/`depends` with args/env
- **File tasks configured from TOML** — metadata-only `[tasks.<name>]` blocks add fields `#MISE` headers can't carry (`timeout`, `vars`, sandboxing)
- **Shared task catalogs** — `task_config.includes` from local dirs, `git::` repos, `oci::` artifacts, or `zip::` URLs
- **OpenTelemetry tracing** — `otel.enabled`/`otel.logs` export `mise run` spans and task output (experimental)

### Dev Tools
- **20 backends** — core, packslip, aqua, github, gitlab, forgejo, http, s3, pypi (formerly pipx), npm, go, cargo, gem, dotnet, conda, spm, spinel (experimental), nix (experimental), vfox, asdf (ubi was removed in 2026.11.15); `mise backends switch` for tools the registry moved
- **Packslip** — signed publisher manifests with SSH-style signer pinning, plus version-matched shell completions, man pages, and agent skills
- **Per-tool options** — version, OS restriction (including `unix`), `postinstall` (with `when = "always"`), install env, aqua `libc`, SLSA signer pinning, gem `source`, `additional_asset_patterns`, table-form `rename_exe` (now on aqua too), github `attestations_since` and Actions `workflow` artifacts (experimental), cargo `registry`, packslip `trusted_root`, `exclude_bins`, `.msi`/`.dmg`/`.pkg` unpacking, and core rust/python/java/dotnet options
- **Lazy tools** — `lazy = true` generates a bootstrap shim and defers install until first invocation
- **Lockfiles** — `mise.lock` **revision 5** (forge repository IDs, npm provenance pins, `[package-pins]`; revision 6 once it records a declared skill, 7 with native packages, 8 with locked bootstrap plugins) with npm/Python dependency graphs in sidecars, config-root-scoped `[tool_config] locked`, `mise lock --bump`/`--upgrade`/`--sidecars`/`--check`, `unsupported_platforms`, tool-stub locking, and the built-in 24h `minimum_release_age`
- **Upgrade pull requests** — `mise upgrade --pr` with zero-config groups or your own `[upgrade_prs]`, automerge, breaking-change splitting, security fixes that skip the release age, release notes, a dependency dashboard, a generated GitHub workflow, and `mise deps upgrade` for cargo/npm/uv/go/bundler/docker (Compose too)/GitHub Actions/git submodules/flake inputs (experimental)
- **Nix and native packages** — `nix:` tools (Linux x64/arm64, macOS arm64), `[flake]` dev shells, and `mise nix` builds and `flake.lock` updates without a system Nix, and `[packages]` for native libraries (experimental)
- **Completions for any tool** — `[completions]` entries that run a generator or load a script shipped with the tool, plus built-in ones for registry tools (experimental)
- **Shims and aliases** — shell integration, tool aliasing (with `description`, `url`, and `os`), version aliasing, `shims.exclude`, `shims.untrusted_config` for editors and agents in untrusted clones, tool stubs

### Environments
- **Environment variables** — basic, required, redacted (and `redact = false` opt-outs), lazy evaluation
- **Special directives** — `_.path`, `_.file` (with `expand` and the `mise-dotenv` parser), `_.source`, `_.python.venv`
- **Configuration environments** — `MISE_ENV`, `.miserc.toml` / `.miserc.local.toml`, platform auto-envs (OS, Linux distro family, WSL, architecture)
- **Templates** — Tera v2 templating with functions, filters, tests, and a v1 → v2 migration table
- **Per-tree identity recipe** — pin a different git/gh/npm/Claude Code account per directory tree (gh token script, `includeIf`, `NPM_CONFIG_USERCONFIG`, `CLAUDE_CONFIG_DIR`, an `identity` check task), source two scripts in one tree, and keep AI agent shells (Claude Code) honoring each tree's `[env]` with mise's own Claude Code plugin, a `SessionStart` `mise hook-env` hook, or `--shims`

### Services and Diagnostics
- **Project daemons** — `[daemons]` with PostgreSQL/Redis/CockroachDB/NATS/SpiceDB presets (Windows too, except Redis), custom `run`/`task` daemons, `[daemon_templates]`, `[daemon_groups]`, cross-project references, `proxy_idle_timeout`, and `port = "auto"` plus stable `<NAME>_URL` hostnames for running one stack across git worktrees; container daemons (Docker, Podman, and `wslc` on Windows)
- **Shared server providers** — global `[daemon_providers]` run one PostgreSQL/CockroachDB/NATS server per machine and hand each checkout its own database or account
- **Project diagnostics** — `[doctor.checks]` probes with `hint`, `timeout`, `dir`, `shell`, `skip_if`, and `os` selectors for `mise doctor project`
- **Command wrappers** — `[wrappers]` intercepts a command name before it reaches the active toolset, with a replay cache for fast repeat calls

### Configuration
- **Hooks** — cd, enter, leave, preinstall, postinstall, preuninstall, postuninstall triggers, with exact per-hook env vars and cross-config precedence
- **File watchers** — watch patterns with automatic re-execution
- **Settings** — ~389 configuration options across 43 namespaces, with types, defaults, and env var overrides (including the ones whose env var names don't follow the `MISE_` rule)
- **Hierarchical config** — file precedence, merge behavior, configuration environments, `conf.d` folder fragments
- **Remote config includes** — top-level `include` pulls `[tools]`/`[env]`/`[hooks]` fragments from `git::` or `oci::` refs, with paranoid-mode SHA/digest pinning
- **Monorepos** — workspace project graphs (Cargo/uv/Go/Node), `[monorepo.task_defaults]`, `[monorepo.path_aliases]`, `^task` upstream deps, `mise run --affected` with `affected_ignore` and per-project lockfile attribution
- **Deprecation calendar** — every dated removal and default flip in one table, taken from the `deprecated_at!` dates in mise's source, including fields that are already silent no-ops

### Security
- **Sandboxing** — `[settings.sandbox]` plus per-task `deny_*`/`allow_*` fields (including Linux Unix-socket `deny_unix`/`allow_unix`) and matching CLI flags
- **Safe mode** — `MISE_SAFE=1` turns mise into an inert config reader for untrusted repos and fork PRs, which still reads in-project and SHA-pinned includes
- **Trust** — auto-trust rules (typed commands only, not scripts or `make`), safe-config auto-load and its exceptions (inline tool options, versions that could be a commit ID), git-worktree trust inheritance
- **Supply chain** — cosign/SLSA/attestation/minisign verification with pinned signer identities, packslip signer pinning, the built-in 24h `minimum_release_age`, the 24h delay `mise self-update` and the installer now apply to mise itself, the `enable_backends` allowlist, and OSV vulnerability audits with `mise audit` (SARIF output, monorepo-wide) / `mise upgrade --vulnerable`, CycloneDX SBOMs with `mise sbom`, and per-host `http.credentials` for private mirrors

### Machine Setup
- **`mise bootstrap`** — declarative end-to-end machine/developer setup across 25 ordered steps: hostname/timezone, users/groups, plugins (tag-pinned ones locked to a commit), system packages (apt/dnf/pacman/apk/zypper/aur/brew/brew-cask/macos-app/mas/flatpak/nix/winget/scoop), privileged files, SSH keys and client config, system services, firewall rules, Docker Compose projects, git repos, shell activation, macOS defaults, launchd/systemd services and timers, login shell, tools, and a `bootstrap` task
- **Plan/apply workflow** — `mise bootstrap plan` with `--json` and `--detailed-exitcode`, plus per-resource `apply`/`status` subcommands that converge only on real drift, `skip = true` to leave out an inherited entry, and `on_change` commands
- **Remote provisioning** — `mise bootstrap remote` applies the same project over SSH to a `[bootstrap.remote.hosts]` inventory or ad-hoc targets, detecting each host's OS/arch/libc and fetching a minisign-verified binary
- **Declarative dotfiles** — `mise dot` / `mise bootstrap dotfiles` with symlink/symlink-each/copy/template/`absent` modes, `permissions`, Stow-style `dot_prefix` and relative links, inline `content`, glob wildcards, `exclude` patterns, block/line edits, per-OS/profile `variants`, `[vars]` in source paths, template includes, `prune` for merged keys, `requires_tools`, `encrypt`, and `unapply`
- **Dotfile groups** — `[dotfile_groups]` Stow-package-style trees selected per machine, with orphan detection and `mise dot apply --prune`
- **Modules** — config environments as removable bootstrap modules via `mise bootstrap unapply`
- **Dotfiles history** — Git-backed checkpoints via `mise dot save`/`history`/`rollback`/`undo`, a background watcher service, and optional sharing through a setup repository
- **Agent skills** — `mise skills ls`/`sync` links the version-matched `SKILL.md` bundles that `packslip:` tools publish into each agent's skills directory; `[skills]` (experimental) declares, patches, and locks skills from GitHub, any git repository, `node_modules`, or local directories, with `mise skills add`/`remove`/`upgrade`; plus the `mise` skill built into the binary
- **OCI images** — `mise oci build/push/run` with a built-in registry client, `[[oci.copy]]` layers, and vfox plugin tools, plus official `ghcr.io/jdx/mise` images

## Installation

Add the marketplace and install both plugins (run these inside Claude Code):

```
/plugin marketplace add brentmitchell25/mise-plugin
/plugin install mise@brentmitchell25
/plugin install mise-tools@brentmitchell25
```

mise also publishes its own small Claude Code plugin named `mise` (`mise@mise`), which adds a shell hook. Claude Code offers only one skill named `mise:mise`, and in our test it was the one installed first. To use both, install this plugin first.

Or from the CLI:

```bash
claude plugin install mise@brentmitchell25
claude plugin install mise-tools@brentmitchell25
```

Upgrading from 2.x: run `claude plugin update mise@brentmitchell25`, install `mise-tools` as above, then run `/reload-plugins`.

## Use Cases

### 1. Task definition with arguments

Ask Claude: *"Create a mise task that deploys to dev/staging/prod with a force flag"*

```toml
[tasks.deploy]
description = "Deploy application to environment"
depends = ["build", "test"]
usage = '''
arg "<env>" help="Target environment" { choices "dev" "staging" "prod" }
flag "-f --force" help="Skip confirmation"
'''
confirm = "Deploy to {{usage.env}}?"
run = '''
#!/usr/bin/env bash
set -euo pipefail
args=("${usage_env?}")
if [ "${usage_force:-false}" = "true" ]; then args+=(--force); fi
./scripts/deploy.sh "${args[@]}"
'''
```

### 2. File-based tasks for migrations

Ask Claude: *"Set up file-based mise tasks for database migrations"*

```bash
#!/usr/bin/env bash
#MISE description="Run database migrations"
#MISE depends=["db:check"]
#USAGE arg "<direction>" help="Migration direction" { choices "up" "down" }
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

### 3. Build pipeline with caching

Ask Claude: *"Configure a build pipeline with lint, test, build using caching"*

```toml
[tasks.lint]
description = "Run linter"
sources = ["src/**/*.ts", ".eslintrc.*"]
run = "eslint src/"

[tasks.test]
description = "Run tests"
depends = ["lint"]
sources = ["src/**/*.ts", "tests/**/*.ts"]
run = "vitest run"

[tasks.build]
description = "Build for production"
depends = ["test"]
sources = ["src/**/*.ts", "tsconfig.json"]
outputs = ["dist/**/*"]
run = "tsc --build"
```

### 4. Dev tool setup

Ask Claude: *"Set up mise.toml with node, python, and some CLI tools"*

```toml
[tools]
node = "22"
python = { version = "3.12", postinstall = "python --version" }
"aqua:BurntSushi/ripgrep" = "latest"
"npm:prettier" = "latest"
"pypi:psf/black" = "latest"
"packslip:github.com/jdx/hk" = "latest"   # signed manifest + version-matched completions
terraform = { version = "1.9", lazy = true }   # installs on first `terraform` invocation
```

### 5. Environment configuration

Ask Claude: *"Configure mise environments with profiles for dev and staging"*

```toml
# mise.toml (base)
[env]
APP_NAME = "myapp"
DATABASE_URL = { required = "Set postgres connection string" }
API_KEY = { required = "Set it in mise.local.toml", redact = true }
_.path = ["./node_modules/.bin", "{{config_root}}/scripts"]
_.file = [".env", ".env.local"]
```

```toml
# mise.staging.toml (loaded when MISE_ENV=staging)
[env]
DATABASE_URL = "postgres://staging-host:5432/myapp"
LOG_LEVEL = "info"
```

### 6. Hooks and watchers

Ask Claude: *"Set up mise hooks for project enter and file watchers for auto-formatting"*

```toml
[hooks]
enter = "echo 'Welcome to the project — running setup...'"
postinstall = "echo 'Tools installed successfully'"

[[watch_files]]
patterns = ["src/**/*.rs"]
run = "cargo fmt"
```

### 7. New developer machine setup

Ask Claude: *"Set up mise bootstrap so a new developer can provision everything with one command"*

```toml
[bootstrap.packages]
"apt:build-essential" = "latest"
"brew-cask:visual-studio-code" = "latest"

[bootstrap.repos]
"~/src/dotfiles" = { url = "git@github.com:myorg/dotfiles.git", ref = "main" }

[bootstrap.mise_shell_activate]
zprofile = "shims"
zshrc = "activate"

[dotfiles]
"~/.gitconfig" = "dotfiles/gitconfig"
"~/.zshrc/activate" = { block = 'eval "$(mise activate zsh)"' }

[tools]
node = "lts"
python = "3.12"

[tasks.bootstrap]
run = "gh auth status || gh auth login"
```

Then run `mise bootstrap` (add `--dry-run` to preview, `--yes` to skip prompts, `--only`/`--skip` to run a subset). Stable since mise 2026.7.4 — no longer needs `MISE_EXPERIMENTAL`.

### 8. Sandboxing untrusted tasks

Ask Claude: *"Lock down this dependency-install task so it can only reach the npm registry"*

```toml
[tasks.fetch-deps]
description = "Install dependencies with no ambient access"
deny_all = true
allow_net = ["registry.npmjs.org"]
allow_read = ["{{config_root}}"]
allow_write = ["{{config_root}}/node_modules"]
run = "npm ci"
```

Or set a deny-by-default policy for the whole project and open access per task:

```toml
[settings.sandbox]
deny_net = true
deny_write = true
```

For configs you don't control (fork PRs, third-party repos), `MISE_SAFE=1` makes mise refuse to run hooks, tasks, `_.source`, and template `exec()` entirely — so it can read tool versions without executing anything.

### 9. Task output caching

Ask Claude: *"Make my build and lint tasks reuse cached results instead of re-running when nothing changed"*

```toml
[settings]
experimental = true

[task_config]
global_inputs = ["mise.toml", "@group:lockfiles"]

[task_config.input_groups]
lockfiles = ["package-lock.json", "pnpm-lock.yaml"]

[tasks.build]
run = "tsc --build"
sources = ["src/**/*.ts", "!src/**/*.test.ts", "tsconfig.json"]
outputs = ["dist/**"]
cache = { enabled = true, command_inputs = ["tsc --version"] }

[tasks.lint]
run = "eslint src/"
sources = ["src/**/*.ts", ".eslintrc.*"]
outputs = []                      # result-only: caches success + replayable logs, no archive
cache = { enabled = true, env = ["CI"] }
pass_through_env = ["GITHUB_TOKEN"]   # available to the command, not part of the cache key
```

Unlike `sources`/`outputs` freshness — which only *skips* a task — the cache restores declared outputs and replays stdout/stderr from a content-addressed archive. Inspect and control it:

```bash
mise run --task-cache-explain build   # what went into the key (never prints secret-derived hashes)
mise run --task-cache off build       # read-write | read-only | write-only | off | local-only
mise cache task build --json          # stored size, restorable bytes, time saved
mise cache clear --task build         # leaves working-tree outputs alone
```

### 10. Monorepo affected-task selection

Ask Claude: *"Only run tests for packages my branch actually touched"*

```toml
# Root mise.toml
monorepo_root = true

[settings]
experimental = true
task.auto_infer = ["node"]        # package.json scripts become tasks, no per-package mise.toml

[monorepo]
config_roots = ["packages/*", "services/*"]

[monorepo.task_defaults.build]
sources = ["src/**", "package.json"]
outputs = ["dist/**"]
cache = { enabled = true }
depends = ["^build"]              # build every upstream package first, transitively

[monorepo.task_defaults.test]
env = { NODE_ENV = "test" }
```

```bash
mise run --affected test                              # only projects touched by the diff
mise run --affected --affected-base origin/main test  # plus their reverse dependencies
mise run --affected --affected-explain --dry-run test # why each task was selected
mise tasks graph --explain                            # inferred projects, edges, and provenance
```

mise infers the project graph from Cargo, uv, Go, and Node workspaces **without the toolchain installed**, and auto-detects base/head revisions on GitHub Actions and GitLab.

### 11. Project services as task prerequisites

Ask Claude: *"My tests need Postgres and Redis running. Set that up so `mise run test` just works."*

```toml
[settings]
experimental = true

[daemons]
postgres = "18"
redis = "8"

[tasks.test]
daemons = ["postgres", "redis"]   # started and waited for before the task body
run = "npm test"
```

`mise run test` installs missing tools, starts both services, waits for pitchfork to report them ready, then runs the tests. Already-running daemons are reused, and they stay up between invocations. This replaces the usual "prerequisite task that launches a background process and polls for readiness" pattern.

The presets export connection variables (`DATABASE_URL`, `PGPORT`, `REDIS_URL`, …) and keep data between runs. For several git worktrees sharing one stack, `port = "auto"` derives a distinct port per checkout so they don't collide:

```toml
[daemons.postgres]
preset = "postgres"
version = "18"
port = "auto"        # primary checkout keeps 5432; linked worktrees get 5433+
```

```bash
mise daemons start          # or `mise daemons start <group>`
mise daemons ls --json      # resolved ports, including automatic allocation
mise daemons logs postgres
mise daemons stop
```

### 12. Project requirements that tool versions can't express

Ask Claude: *"Add a check that fails with a useful hint if OpenSSL headers or the database aren't available."*

```toml
[doctor.checks.openssl]
description = "OpenSSL development files are discoverable"
run = "pkg-config --exists openssl"
hint = "Run `mise bootstrap packages apply` to install the declared build dependencies."
timeout = "5s"
os = ["linux", "macos"]

[doctor.checks.database]
description = "PostgreSQL accepts connections"
run = "pg_isready --quiet"
hint = "Start the project's services with `mise daemons start postgres`."
```

```bash
mise doctor project          # PASS/FAIL per check, with the hint on failure
mise doctor project --json
```

Checks run concurrently, a failure never stops the others, and command output is captured and **discarded** — so a probe can't accidentally print a credential into the report. Explain the requirement with `description` and the remedy with `hint`. Ordinary `mise doctor` still diagnoses mise itself and never runs these.

### 13. Sharing tools, env, and tasks across repositories

Ask Claude: *"Every service repo should get our standard tool versions, env, and shared tasks from one place."*

```toml
# Each service's mise.toml
include = [
  # [tools]/[env]/[vars]/[hooks]/[wrappers] fragment — pinned to a commit
  "git::https://github.com/myorg/platform.git//mise/base.toml?ref=4f2c9e1d8a7b6c5d4e3f2a1b0c9d8e7f6a5b4c3d",
]

[task_config]
includes = [
  "mise-tasks",                                         # keep the local default dir
  "oci::ghcr.io/myorg/shared-tasks@sha256:0f1e2d3c...", # task catalog published with `oras push`
]

[tools]
node = "24"   # this file's own entries override the included ones
```

An `include` fragment ranks just below the file that includes it and may carry tools, env, vars, hooks, aliases, plugins, and wrappers — but **not tasks or settings**, which is why shared tasks come through `task_config.includes`. Includes inherit the including file's trust, are cached under `$MISE_CACHE_DIR/config-includes`, and under paranoid mode must be pinned by full commit SHA or OCI digest. OCI task catalogs are digest-verified but not signature-checked, so pin `@sha256:` for anything you don't control.

## Advanced Examples

These examples demonstrate what Claude generates with the plugin installed — showcasing dynamic completions, safety confirmations, dependency chains, caching, file-based tasks, and real-world tooling integration.

### 1. Multi-environment Terraform deployment with dynamic completions

*"Set up mise tasks for deploying infrastructure with Terraform. I have services in `infrastructure/<service>/application/` and environment tfvars in `infrastructure/<service>/application/env/`. I need plan, apply, and destroy tasks with dynamic service/environment tab completion."*

```toml
[tasks."infra:plan"]
description = "Terraform plan for a service environment"
usage = '''
arg "<service>" help="Service to deploy" {
  complete run="ls -d infrastructure/*/application 2>/dev/null | sed 's|infrastructure/||;s|/application||'"
}
arg "<environment>" help="Target environment" {
  complete run="ls infrastructure/{% raw %}{{ words[PREV] | shell_quote }}{% endraw %}/application/env/ 2>/dev/null | sed 's/.tfvars//'"
}
flag "--destroy" help="Plan a destroy operation"
flag "-l --lock" default=#true negate="--no-lock" help="Lock state during plan"
'''
env = { TF_IN_AUTOMATION = "1" }
run = '''
#!/usr/bin/env bash
set -euo pipefail
svc_dir="infrastructure/${usage_service?}/application"
cd "$svc_dir"
terraform init -backend-config="env/${usage_environment?}.backend.hcl" -reconfigure
args=(-var-file="env/${usage_environment?}.tfvars" -lock="${usage_lock:-true}" -out="${usage_environment?}.tfplan")
if [ "${usage_destroy:-false}" = "true" ]; then args+=(-destroy); fi
terraform plan "${args[@]}"
'''

[tasks."infra:apply"]
description = "Apply a Terraform plan"
usage = '''
arg "<service>" help="Service to deploy" {
  complete run="ls -d infrastructure/*/application 2>/dev/null | sed 's|infrastructure/||;s|/application||'"
}
arg "<environment>" help="Target environment" {
  complete run="ls infrastructure/{% raw %}{{ words[PREV] | shell_quote }}{% endraw %}/application/env/ 2>/dev/null | sed 's/.tfvars//'"
}
'''
confirm = "Apply Terraform plan for {{usage.service}} in {{usage.environment}}?"
run = '''
#!/usr/bin/env bash
set -euo pipefail
cd "infrastructure/${usage_service?}/application"
terraform apply "${usage_environment?}.tfplan"
'''

[tasks."infra:destroy"]
description = "Destroy infrastructure for a service environment"
depends = [{ task = "infra:plan", args = ["{{usage.service}}", "{{usage.environment}}", "--destroy"] }]
usage = '''
arg "<service>" help="Service to destroy" {
  complete run="ls -d infrastructure/*/application 2>/dev/null | sed 's|infrastructure/||;s|/application||'"
}
arg "<environment>" help="Target environment" {
  complete run="ls infrastructure/{% raw %}{{ words[PREV] | shell_quote }}{% endraw %}/application/env/ 2>/dev/null | sed 's/.tfvars//'"
}
'''
confirm = "DESTROY all infrastructure for {{usage.service}} in {{usage.environment}}? This cannot be undone."
run = '''
#!/usr/bin/env bash
set -euo pipefail
cd "infrastructure/${usage_service?}/application"
terraform apply "${usage_environment?}.tfplan"
'''
```

The environment completer reads the service from `{{ words[PREV] }}` because `usage_*` variables aren't set while completing. It's wrapped in `{% raw %}` because mise Tera-renders TOML `usage` strings before usage sees them. A bare `{{ words[PREV] }}` stops that task from loading and breaks its tab-completion.

### 2. Dockerized microservice build pipeline with caching

*"I have a monorepo with services in `services/`. Each has a Dockerfile. Set up build, test, and publish tasks with image tagging, caching, and a full CI pipeline task that runs everything."*

```toml
[vars]
registry = "ghcr.io/myorg"
git_sha = "{{exec(command='git rev-parse --short HEAD')}}"

[tasks."docker:build"]
description = "Build a service Docker image"
usage = '''
arg "<service>" help="Service to build"
complete "service" run="ls services/"
flag "--no-cache" help="Build without Docker cache"
flag "-t --tag <tag>" default="latest" help="Image tag"
'''
sources = ["services/{{usage.service}}/**/*"]
run = '''
#!/usr/bin/env bash
set -euo pipefail
image="{{vars.registry}}/${usage_service?}:${usage_tag:-latest}"
args=(--label "git.sha={{vars.git_sha}}" -t "$image" -f "services/${usage_service?}/Dockerfile")
if [ "${usage_no_cache:-false}" = "true" ]; then args+=(--no-cache); fi
docker build "${args[@]}" "services/${usage_service?}"
echo "Built $image"
'''

[tasks."docker:test"]
description = "Run tests for a service inside its container"
usage = '''
arg "<service>" help="Service to test"
complete "service" run="ls services/"
flag "-v --verbose" help="Verbose test output"
'''
run = '''
#!/usr/bin/env bash
set -euo pipefail
image="{{vars.registry}}/${usage_service?}:latest"
args=(--rm -e CI=true)
if [ "${usage_verbose:-false}" = "true" ]; then args+=(-e VERBOSE=1); fi
docker run "${args[@]}" "$image" npm test
'''

[tasks."docker:publish"]
description = "Push service image to registry"
usage = '''
arg "<service>" help="Service to publish"
complete "service" run="ls services/"
flag "-t --tag <tag>" default="latest" help="Image tag"
'''
confirm = "Push {{vars.registry}}/{{usage.service}}:{{usage.tag}} to registry?"
run = '''
#!/usr/bin/env bash
set -euo pipefail
image="{{vars.registry}}/${usage_service?}:${usage_tag:-latest}"
docker push "$image"
docker tag "$image" "{{vars.registry}}/${usage_service?}:{{vars.git_sha}}"
docker push "{{vars.registry}}/${usage_service?}:{{vars.git_sha}}"
'''

[tasks."ci:pipeline"]
description = "Full CI pipeline: lint, build all, test all, publish"
depends = ["lint"]
usage = '''
flag "--publish" help="Also publish images after tests pass"
flag "--services <list>" var=#true help="Services to build" {
  default { "api"; "gateway"; "worker" }
}
'''
run = '''
#!/usr/bin/env bash
set -euo pipefail
eval "services=($usage_services)"   # variadic values arrive shell-escaped
for svc in "${services[@]}"; do
  echo "=== Building $svc ==="
  mise run docker:build "$svc"
  mise run docker:test "$svc"
  if [ "${usage_publish:-false}" = "true" ]; then
    mise run docker:publish "$svc"
  fi
done
echo "Pipeline complete."
'''
```

### 3. Full release automation with changelog generation

*"Create a release task that bumps semver, generates a changelog from conventional commits, tags the release, and optionally publishes to npm."*

```bash
#!/usr/bin/env bash
#MISE description="Create a new release with changelog generation"
#MISE alias="rel"
#MISE depends=["test", "build"]
#MISE tools={node="22", git="latest"}
#USAGE arg "<bump>" help="Semver bump type" { choices "major" "minor" "patch" }
#USAGE flag "--dry-run" help="Preview release without making changes"
#USAGE flag "--publish" help="Publish to npm after release"
#USAGE flag "--pre <label>" help="Pre-release label (e.g., beta, rc)"

set -euo pipefail

bump="${usage_bump?}"
dry="${usage_dry_run:-false}"
pre="${usage_pre:-}"

if [ -n "$(git status --porcelain)" ]; then
  echo "Error: Working tree is not clean."
  exit 1
fi

current=$(jq -r .version package.json)
IFS='.' read -r major minor patch <<< "${current%%-*}"
case "$bump" in
  major) major=$((major + 1)); minor=0; patch=0 ;;
  minor) minor=$((minor + 1)); patch=0 ;;
  patch) patch=$((patch + 1)) ;;
esac
new_version="${major}.${minor}.${patch}"
[ -n "$pre" ] && new_version="${new_version}-${pre}.0"

echo "Release: ${current} → ${new_version}"

last_tag=$(git describe --tags --abbrev=0 2>/dev/null || echo "")
if [ -n "$last_tag" ]; then
  changelog=$(git log "${last_tag}..HEAD" --pretty=format:"- %s (%h)" --no-merges)
else
  changelog=$(git log --pretty=format:"- %s (%h)" --no-merges)
fi

if [ "$dry" = "true" ]; then
  echo "[dry-run] Would bump to ${new_version}, tag, and push."
  exit 0
fi

jq --arg v "$new_version" '.version = $v' package.json > package.json.tmp
mv package.json.tmp package.json

git add package.json
git commit -m "chore(release): ${new_version}"
git tag -a "v${new_version}" -m "Release ${new_version}"
git push && git push --tags

if [ "${usage_publish:-false}" = "true" ]; then
  npm publish ${pre:+--tag "$pre"}
fi

echo "Released v${new_version}"
```

### 4. Database management suite with migration tracking

*"Set up a complete database management task suite with PostgreSQL."*

```toml
[env]
DATABASE_URL = { required = "Set PostgreSQL connection string" }

[tasks."db:migrate"]
description = "Run database migrations"
usage = '''
arg "[direction]" default="up" help="Migration direction" { choices "up" "down" }
flag "-n --steps <n>" default="0" help="Number of steps (0 = all)"
flag "--dry-run" help="Show SQL without executing"
'''
run = '''
#!/usr/bin/env bash
set -euo pipefail
dir="${usage_direction:-up}"
steps="${usage_steps:-0}"
if [ "${usage_dry_run:-false}" = "true" ]; then
  migrate -database "$DATABASE_URL" -path db/migrations "$dir" -v $steps 2>&1 | head -50
  echo "[dry-run] No changes applied."
  exit 0
fi
if [ "$steps" = "0" ]; then
  migrate -database "$DATABASE_URL" -path db/migrations "$dir"
else
  migrate -database "$DATABASE_URL" -path db/migrations "$dir" "$steps"
fi
'''

[tasks."db:reset"]
description = "Drop all tables and re-run migrations + seeds"
depends_post = ["db:migrate", "db:seed"]
confirm = "This will DROP ALL TABLES and re-run migrations. Continue?"
run = 'psql "$DATABASE_URL" -c "DROP SCHEMA public CASCADE; CREATE SCHEMA public;"'

[tasks."db:dump"]
description = "Dump database to SQL file"
usage = 'flag "-o --output <file>" default="db/dump.sql" help="Output file"'
run = 'pg_dump "$DATABASE_URL" > "${usage_output:-db/dump.sql}" && echo "Dumped to ${usage_output:-db/dump.sql}"'
```

### 5. Kubernetes deployment orchestration with namespace management

*"Create mise tasks for K8s deployments with context, deploy, rollback, and port-forward."*

```toml
[tasks."k8s:ctx"]
description = "Switch Kubernetes context and namespace"
usage = '''
arg "<cluster>" help="Cluster context"
complete "cluster" run="kubectl config get-contexts -o name"
flag "-n --namespace <ns>" default="default" help="Namespace"
'''
run = '''
#!/usr/bin/env bash
set -euo pipefail
kubectl config use-context "${usage_cluster?}"
kubectl config set-context --current --namespace="${usage_namespace:-default}"
echo "Context: ${usage_cluster?} | Namespace: ${usage_namespace:-default}"
'''

[tasks."k8s:deploy"]
description = "Deploy a service to Kubernetes"
usage = '''
arg "<service>" help="Service to deploy"
complete "service" run="ls -d k8s/services/*/ 2>/dev/null | xargs -I{} basename {}"
arg "[tag]" default="latest" help="Image tag"
flag "-n --namespace <ns>" help="Override namespace"
flag "--dry-run" help="Render without applying"
'''
run = '''
#!/usr/bin/env bash
set -euo pipefail
svc="${usage_service?}"
tag="${usage_tag:-latest}"
ns="${usage_namespace:-$(kubectl config view --minify -o jsonpath='{..namespace}')}"
args=(-n "${ns:-default}" -f -)
if [ "${usage_dry_run:-false}" = "true" ]; then args+=(--dry-run=client); fi
kustomize build "k8s/services/${svc}" | \
  sed "s|:latest|:${tag}|g" | \
  kubectl apply "${args[@]}"
'''

[tasks."k8s:rollback"]
description = "Rollback a deployment"
usage = '''
arg "<service>" help="Service to rollback"
complete "service" run="kubectl get deployments -o jsonpath='{range .items[*]}{.metadata.name}{\"\\n\"}{end}'"
flag "-n --namespace <ns>" help="Override namespace"
'''
confirm = "Rollback {{usage.service}} to previous revision?"
run = '''
#!/usr/bin/env bash
set -euo pipefail
ns="${usage_namespace:-$(kubectl config view --minify -o jsonpath='{..namespace}')}"
kubectl rollout undo deployment/"${usage_service?}" -n "${ns:-default}"
'''

[tasks."k8s:forward"]
description = "Port-forward a service"
usage = '''
arg "<service>" help="Service to forward"
complete "service" run="kubectl get svc -o jsonpath='{range .items[*]}{.metadata.name}{\"\\n\"}{end}'"
flag "-p --port <port>" default="8080" help="Local port"
flag "--remote <port>" default="80" help="Remote port"
'''
raw = true
run = '''
#!/usr/bin/env bash
set -euo pipefail
echo "Forwarding localhost:${usage_port:-8080} → ${usage_service?}:${usage_remote:-80}"
kubectl port-forward "svc/${usage_service?}" "${usage_port:-8080}:${usage_remote:-80}"
'''
```

## What's Covered

The skill provides Claude with comprehensive knowledge of:

| Area | Details |
|------|---------|
| **Tasks** | All fields (run, depends, sources, outputs, cache, usage, extends, timeout, output, confirm, `skip_if`, `secrets`, `tags`, `mise_env`, `daemons` (incl. `stop = "after"`), `lock` (incl. `task.lock_pools` slots), pass_through_env, sandbox, etc.), `#MISE` headers (every field except run/run_windows/file/usage), task discovery and naming rules, TOML metadata overlays for file tasks, structured run/depends and tag dependencies, `!@gitignore` sources, `[task_templates]`, remote `git::`/`oci::`/`zip::` task catalogs (experimental-gated), `mise run --tag`/`--multi`/`--global`, cross-run task locks, `summary` output, `--report-file` JSON run reports, `mise run --at <rev>`, `mise tasks history`/`mise tasks log`, `mise watch` flags |
| **Usage Spec** | Full arg/flag/cmd/complete reference for usage-lib 7.7 (as bundled by mise 2026.12.21) — child-block `choices` (the inline form is silently ignored), `choices run=`/`env=`, `validate=`, nested and delegated `complete` and every built-in completer type, `$usage_cmd`, `effect=`, `unknown_env` typo checks, `env` nodes, `~`/`$VAR/` path completion, parent flag rules under subcommands, correct boolean-flag tests, env var access patterns — plus Tera rendering of TOML specs, completers mise shadows, trust-gated dynamic completion, and the attributes that still misbehave |
| **Scaling Tasks** | `matrix`/`--matrix`/`--matrix-json`, `--shard` with `MISE_SHARD_FILES`, `mise run --on <host>` (what is sent, returned, and refused), `retry` and flaky reporting, the built-in shell and its differences from bash (all experimental) |
| **Tracing** | `otel.enabled`/`otel.logs` (export needs `experimental`), OTLP env vars, span attributes, `TRACEPARENT` propagation, TTY side effects |
| **Task Caching** | Freshness and staleness rules (incl. dependency state across runs), `skip_if` probes, `cache = {}`, result-only `outputs = []`, `input_groups`/`@group:` refs, `global_inputs`, `command_inputs`, cache-key contents and miss reasons, `--task-cache` modes, `mise cache task`, remote cache settings and the `mbx-cache` server |
| **Dev Tools** | 20 backends and how a short name picks one, per-tool options (unknown options fail installs), `lazy`/`lazy_bins`, `version_order` (incl. `published_at`), `bump = false`, `enable_backends`, version formats, backend-specific config (packslip, aqua, github, http, s3, cargo, pypi, npm, gem, conda, spinel, etc.), automatic tool updates, identity install layout and `mise installs`, verified download cache, the IDE `global` link, `mise backends switch`, tool stubs, lockfiles (revision 5, 6 with declared skills, 7 with native packages, or 8 with locked bootstrap plugins; `verify_installs`; `generate` mode, checksums required by `--locked`, `mise lock --check`), `mise audit` vulnerability checks (SARIF, `--monorepo`, `--inactive`), GitHub Actions artifact installs, `exclude_bins`, `[tool_alias]` metadata, Git versions that need trust, `minimum_release_age` on every backend, provenance and signer pinning (npm provenance on by default) |
| **Upgrade PRs** | `mise upgrade --pr`, built-in groups, `[upgrade_prs]` groups and keys, the generated workflow, tokens and permissions, release age and security fixes, automerge, dashboard, release notes, conflict repair, fixups, `mise deps upgrade` providers and custom `[deps.<name>.upgrade]` (experimental) |
| **Nix and Packages** | `nix:` tools and versions, `[flake]` dev shells and their precedence, `mise nix lock/update/build/dev/run/eval/store`, `--flake` shells, sandboxed builds, `[packages]` and task `packages`, lockfile revision 7 (experimental) |
| **Daemons** | `[daemons]`, `[daemon_templates]`, `[daemon_groups]`, `[daemons_settings]`, `[daemon_providers]`, five service presets, custom `run`/`task` daemons, cross-project references, worktree-aware `port = "auto"` and `<NAME>_URL`, named ports and declared `url`s, cross-project `<REF>_PORT`/`<REF>_URL` exports, `proxy_idle_timeout`, readiness timeouts, Windows container daemons, provider database pruning, `main_checkout` sharing across worktrees (nested ones included), shared hostnames with `label` and `proxy = "@"`, task `daemons` prerequisites and `stop = "after"` |
| **Diagnostics** | `[doctor.checks]` fields (templated, with `depends` ordering and `skip_if`), statuses, concurrency and output limits, `mise doctor project --json` |
| **Environments** | env vars, `_.path`/`_.file` (incl. `find_up`)/`_.source`/`_.python.venv` directives, `mise-dotenv` parsing, configuration environments, `.miserc.toml`/`.miserc.local.toml` and named `[env_sets]`, required/redacted vars, per-machine `[vars]` prompts and `mise vars`, task-scoped fnox secrets plus sops/age and secret hygiene, Tera v2 templates (incl. `read_json`/`read_yaml`/`read_toml` and `worktree_slot`) |
| **Hooks** | cd/enter/leave/preinstall/postinstall/preuninstall/postuninstall hooks, firing order and working directory, exact per-hook env vars, task hooks and trust, cross-config precedence, prompt-time file watchers (`MISE_WATCH_FILES_GIT_REWRITTEN`) |
| **Wrappers** | `[wrappers]` command interception (Tera-templated values, `argv` branching), the replay cache (`shims.wrapper_cache`), and `activate_shims` |
| **Security** | `[settings.sandbox]` and its platform matrix, per-task deny/allow fields (incl. Linux `deny_unix`/`allow_unix`), `MISE_SAFE=1` (what it refuses vs. ignores), paranoid categories, `shims.untrusted_config`, trust rules (what needs trust, implicit trust, scripts, CI, and coding agents, ignored untrusted `[settings]`), supply-chain verification |
| **Machine Bootstrap** | `mise bootstrap` (25 steps: host settings, accounts, plugins, packages, files, SSH, services, firewall, compose, repos, dotfiles, shell activation, macOS defaults and login items, launchd/systemd units, login shell, tools, settings plugins, task), 16 package managers (incl. MacPorts) plus unprefixed packages, apt sources and COPR repos, `[bootstrap.settings.macos.*]` preferences, marked `[bootstrap.files]` blocks, `on_change` commands, `skip = true`, versioned and locked `[bootstrap.plugins]`, run0/doas elevation, modules and `bootstrap unapply`, `mise dot` dotfiles (merge edits with `prune`, template includes, `requires_tools`, `--force` backups, `depends` ordering, `main_checkout`, local-only and per-machine history, `mise dot files`) + dotfile groups + Git-backed history (incl. `MISE_TILDE_HOME` and `--rehome`), pull-mode updates, OCI images |
| **Agent Skills** | `mise skills sync` into one or many agent directories (`skills.dirs`), the built-in `mise` skill, declared `[skills]` from GitHub, `git::`, `node_modules:`, or `path:` (experimental), directory entries, `mise skills add`/`remove`/`upgrade`, release-following `version`, `patches`, lockfile v6 pins, and safe/paranoid rules |
| **Dependencies** | `[deps]` providers (npm, uv, poetry, go, bundler, dart, flutter, git-submodule, …), `skip_if`, the `deps.auto` setting, `mise deps`, and `mise deps upgrade` |
| **Monorepos** | `monorepo_root`, `[monorepo].config_roots`, `[monorepo.path_aliases]`, `//path:task` syntax, workspace project graph (Cargo/uv/Go/Gradle/Node) and `[monorepo.projects]` overrides, `[monorepo.task_defaults]`, `^task` upstream deps, `mise run --affected` (incl. working-tree changes, `sources`-based selection outside a monorepo, `affected_ignore`, per-project `pnpm-lock.yaml`/`uv.lock`/`Cargo.lock` attribution, and `MISE_AFFECTED*` for tasks) |
| **Configuration** | File hierarchy and the global override file, ~389 settings across 43 namespaces, `conf.d` file and folder fragments, remote (`git::`/`oci::`/`zip::`) and local `include`, merge behavior by section, `mise config explain`, minimum version, CI (`jdx/mise-action@v5`, download-cache pattern, PowerShell installer), IDE setup and the `mise lsp` language server, MCP server, deprecation calendar |
| **Best Practices** | DO/DON'T patterns, complete examples, common gotchas |

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- [mise](https://mise.jdx.dev/) installed in your development environment

## How It Works

Each plugin provides one skill: a short `SKILL.md` that Claude loads when it detects mise-related context in your conversation, plus topic files in `references/` that Claude reads only when a request needs them. Together the two skills cover the entire mise ecosystem — tasks, dev tools, environments, hooks, and configuration.

The skills activate automatically when you mention mise, edit `mise.toml` files, or work with `mise-tasks/` directories.

## Updating the Skill

This repo includes a Claude Code slash command for updating the skill as mise docs evolve:

```
/update-skill    # Re-crawl mise docs and update the skill files
```

The command launches 6 parallel research agents — 5 documentation crawlers plus a release-notes auditor that diffs `jdx/mise` and `jdx/usage` releases since the last update — then consolidates findings into the two skills under `plugins/`. Release notes take precedence over the doc pages for experimental/stable status, renamed keys, and changed defaults, since the docs lag behind releases. Additional mise tasks handle versioning and validation:

```bash
mise run lint              # Validate skill file structure
mise run update:version    # Bump both plugin versions
```

## Claude Plugin Directory

Each folder under `plugins/` is submitted to the [Claude plugin directory](https://claude.ai/directory/manage) separately, with `plugins/mise` or `plugins/mise-tools` as the plugin path. The directory accepts only Markdown, text, JSON, YAML, and image files there, and at most 500 KiB of text per plugin, so maintenance files stay outside `plugins/`. `mise run lint` checks both rules.

## License

[MIT](LICENSE)
