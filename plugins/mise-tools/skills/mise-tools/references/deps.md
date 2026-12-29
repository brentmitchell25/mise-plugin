## Dependency Preparation (`[deps]`)

**Contents**

- [Dependency Preparation ([deps])](#dependency-preparation-deps)
- [Upgrading Dependencies (mise deps upgrade)](#upgrading-dependencies-mise-deps-upgrade)
- [Custom Upgrade Providers](#custom-upgrade-providers)

> The usage-field rule in `SKILL.md` applies to every task example in this file.

**Experimental.** Ensures project dependencies (npm packages, Python venvs, Go modules, …) are installed before task execution. This replaces the old `[prepare]` section — **there is no `prepare` key in the schema.**

```bash
mise deps            # install project deps
mise deps --list     # show active/inactive providers with a reason
mise deps <provider> --explain
mise deps add <pkg>  # -D/--dev for dev dependencies
mise deps remove <pkg>
mise deps install --force
mise deps --skip npm -n                 # skip a provider; -n = dry run
mise deps --monorepo                    # across monorepo config roots
mise deps --monorepo --only //apps/api:uv
```

```toml
[deps.npm]
auto = true

[deps.custom]
sources = ["schema/*.graphql"]
outputs = ["src/generated/"]
run = "npm run codegen"
```

**`skip_if` (2026.12.16):** a command that alone decides freshness — exit 0 skips `run`, any other exit runs it; `sources`, `outputs`, and saved state are ignored.

```toml
[deps.bundler]
auto = true
run = "bundle install"
skip_if = "bundle check --dry-run"
```

It uses the provider's shell, dir, env, and `timeout`; keep it fast and read-only, since `--explain` and `--dry-run` run it too (and with `auto = true` it runs before every `mise run`/`x`). `--force` bypasses it; the staleness warning leaves such providers out.

**Built-in providers:** `npm`, `yarn`, `pnpm`, `bun`, `deno`, `aube`, `go`, `pip`, `poetry`, `uv`, `bundler`, `composer`, `dart`, `flutter`, `git-submodule`.

Built-in providers activate only when **explicitly configured in `mise.toml` AND their lockfile exists** — except `go` (needs `go.mod`), `pip` (`requirements.txt`), `dart`/`flutter` (`pubspec.yaml`), and `git-submodule` (a non-empty `.gitmodules`). Setting `sources`/`outputs` on a provider **replaces** its defaults; each provider also takes a `timeout`. The `status.show_deps_stale` setting surfaces stale deps in the prompt status, and `status.deps_stale_reminder` (duration, default `"0s"` = never, 2026.12.8) repeats that warning. Safe mode ignores `[deps]`. `mise deps --list` reports inactive providers with the reason (e.g. `inactive (missing package-lock.json)`) instead of silently omitting them. Providers with `auto = true` run automatically before `mise x` and `mise run`; disable for one invocation with `--no-deps`, or everywhere with the `deps.auto = false` setting (`MISE_DEPS_AUTO=false`, 2026.12.16; `mise deps` still runs providers).

In monorepos, provider IDs are qualified by config root (`//apps/api:uv`) so repeated provider names don't collide. Deps **task providers** are gated behind `experimental = true` (2026.7.12+).

### Upgrading Dependencies (`mise deps upgrade`)

Added **2026.12.11**, **experimental**. Refreshes project lockfiles within their existing ranges. It needs no `[deps]` entry, looks in the current directory, and installs nothing.

| Provider | Files | Runs |
|----------|-------|------|
| `bundler` | `Gemfile`, `Gemfile.lock` | `bundle lock --update` |
| `cargo` | `Cargo.toml`, `Cargo.lock` | `cargo update` |
| `npm` | The first of `aube-lock.yaml`, `pnpm-lock.yaml`, `bun.lock`, `yarn.lock`, `npm-shrinkwrap.json`, `package-lock.json` | Embedded aube, scripts off |
| `uv` | `pyproject.toml`, `uv.lock` | `uv lock --upgrade` |
| `go` | `go.mod`, `go.sum` | `go get` with `GOWORK=off`, then `go mod tidy` if the module was tidy before (2026.12.21); can't enforce a release age |
| `docker` (only when named) | Dockerfiles, workflow containers, Compose files (2026.12.21) | Digest pins (Docker Hub, GHCR); Compose services with `build` or `pull_policy: never` are skipped |
| `github-actions` (only when named) | Workflows, composite actions | SHA pins through `arbitre` (2026.12.12; `mise use arbitre`) |
| `git-submodule` (only when named; 2026.12.21) | `.gitmodules` (run at repo root) | The `branch`'s newest commit, else the newest version tag like the current one (a breaking tag needs `--bump`), else the default branch. `update = none` stays put |
| `nix` (only when named; 2026.12.21) | `flake.nix`, `flake.lock` | Updates inputs without Nix (Linux/macOS, trusted project); refuses `--bump` and a release age other than `0s` |

```bash
mise deps upgrade --dry-run
mise deps upgrade cargo --bump --package serde
mise deps upgrade github-actions --minimum-release-age 7d --pr   # --pr since 2026.12.13
mise upgrade --deps                                              # tools and lockfiles together
```

Flags: `--bump` (one provider: cargo, npm, docker, github-actions, or git-submodule), `--package` (bundler, cargo, go, submodule names, flake inputs, planners), `--exclude-package` (actions, images, submodules, flake inputs), `--exclude-path` (docker), `--age-exclude`, `--minimum-release-age <7d|date>` (Cargo needs 1.97+), `-n/--dry-run`, `--json` (with `--dry-run`), `--pr`, `--pr-branch` (default `mise/deps-<provider>`, or `mise/deps`), `--pr-base`, `--pr-title`, `--pr-verify <task>`. For scheduled PRs see [Upgrade Pull Requests](upgrade-prs.md).

### Custom Upgrade Providers

`[deps.<name>.upgrade]` teaches `mise deps upgrade` another package manager. It isn't allowed on the built-in upgrade providers above (`docker`, `github-actions`, `git-submodule`, `nix` entries are ignored with a warning, 2026.12.21).

```toml
[deps.hex.upgrade]
files = ["mix.exs", "mix.lock"]
run = "mix deps.update --all"
```

| Key | Type | Notes |
|-----|------|-------|
| `files` | string[] | Required. Existing UTF-8 files relative to the root. The command works on temporary copies, and only these are copied back; symlinks are rejected |
| `run` | string | One command; no `--package`, `--bump`, or release age |
| `plan` + `apply` | string | Instead of `run`. Each gets a JSON request on stdin (`version`, `provider`, `files`, `bump`, `packages`, `cutoff`, `changes`); `plan` prints `[{path, name, from, to, breaking, published_at}]` |
| `plugin` | string | An installed vfox plugin with `hooks/deps_upgrade_plan.lua` / `deps_upgrade_apply.lua` |

`$MISE_DEPS_ROOT` is the real project directory.
