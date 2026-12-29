## Nix Support (Experimental)

**Contents**

- [What Is Supported](#what-is-supported)
- [nix: Tools](#nix-tools)
- [Project Flake Shell (`[flake]`)](#project-flake-shell-flake)
- [Flake Shell for One Command](#flake-shell-for-one-command)
- [mise nix Commands](#mise-nix-commands)
- [Builds, Network, Offline](#builds-network-offline)
- [The Store](#the-store)
- [Settings](#settings)
- [Related Nix Features](#related-nix-features)

> The usage-field rule in `SKILL.md` applies to every task example in this file.

### What Is Supported

Added **2026.12.15**, built on [jdix](https://github.com/jdx/jdix). Everything here needs `experimental = true`. No system Nix or daemon is needed. Not on Windows.

| Feature | Platforms | Needs |
|---|---|---|
| `nix:` tools | Linux x64/arm64 (arm64 since 2026.12.21), macOS arm64 | nothing |
| Flakes (`[flake]`, `--flake`, `mise nix`) | Linux x64/arm64, macOS x64/arm64 | Linux: Bubblewrap (`bwrap`) for dev shells and local builds |

### nix: Tools

```toml
[settings]
experimental = true

[tools]
"nix:jq" = "latest"
"nix:python3Packages.pip" = "latest"   # nixpkgs attribute path, nesting included
```

- **Cache-only:** installed from `cache.nixos.org` (signature and hash checked) into a private store; nothing is built locally. Takes no backend tool options; `--system`, `--shared`, and custom install dirs are refused.
- **Versions** come from a signed hosted catalog, else from the `nixpkgs` revision pinned in your mise release (usually one version). Linux arm64 has no catalog entries, so everything resolves the second way. `mise ls-remote nix:jq` lists what's available. Older releases are often separate packages: `nix:nodejs_22`, `nix:python312` (the error names them, 2026.12.21).
- **Unfree, broken, or insecure packages are refused**, and `NIXPKGS_ALLOW_UNFREE` and Nix config files are ignored. Use another backend, or allow the package by name in a flake (`config.allowUnfreePredicate`).
- **Lock for reproducibility:** `mise lock`, then `mise install --locked`. If a package's version differs by platform, `mise lock` locks the platforms matching the entry and warns; the tool won't install from the lockfile on the rest (2026.12.20).
- On 2026.12.21, `mise upgrade` with a lockfile can stop with `refusing to replace locked version(s)` when the new version lacks Linux arm64: run `MISE_LOCKFILE_MODE=merge mise upgrade`.
- Installs link the whole package (`bin`, `share`, `lib`, …) since 2026.12.21. For a tool installed earlier, run `mise install nix:<tool>` once.
- Registry tools offering `nix:`: fd, fzf, hyperfine, jq, just, zoxide (on linux-x64 and macos-arm64 only). `nix.prefer = true` picks it for them.

### Project Flake Shell (`[flake]`)

**2026.12.19.** Makes a flake dev shell part of the project environment. A `flake.nix` without `[flake]` changes nothing.

```toml
[settings]
experimental = true

[flake]
shell = "default"
```

| `shell` | Selects |
|---|---|
| `"default"`, `"ci"` | that shell of the flake next to `mise.toml` |
| `"./nix"`, `"./nix#ci"` | default or named shell of the flake in `./nix` |
| `false` | none, even if a parent config selects one (`true` is an error) |

- **Prepare with `mise trust` then `mise install`.** `mise x`, `run`, `env`, `install`, and `shell` evaluate, download, and build; then they and `mise activate` use the shell without a flag.
- **The prompt only applies the last prepared shell:** it never evaluates, downloads, or builds. After a flake change it says to run `mise install` and keeps the last working shell. Shims, and commands with `auto_install` off, behave the same.
- **Precedence (high to low):** `--flake` / `--no-flake` on the command → `MISE_FLAKE` → the project's `[tools]`, every `[env]`, task env → `[flake]` shell → tools from outside the project (global config) and the outer terminal. `--flake` and `MISE_FLAKE` shells sit **above** `[tools]` and `[env]`.
- `mise shell --flake[=REF]` sets `MISE_FLAKE` for the terminal; `--no-flake` turns it off (`MISE_FLAKE=false`); `mise shell --unset --flake` returns to the project's selection.
- **`shellHook` never runs** from `[flake]`; variables that make programs load code (`BASH_ENV`, `PAGER`, `LD_PRELOAD`) are dropped with a warning.
- Project config only: `[flake]` in global or system config is ignored with a warning.
- Commands and tasks with sandbox restrictions run without the shell, with a warning.
- Task `sources` don't notice a shell change: add `flake.nix` and `flake.lock` to them.

### Flake Shell for One Command

`mise x`, `mise run`, `mise env` accept `--flake[=FLAKE]` (default: nearest flake's default shell) and `--no-flake`.

```bash
mise x --flake -- cargo build
mise x --flake='.#ci' -- cargo build          # = is required for a reference
mise x --flake --hook -- mise run test        # shellHook on the host; only mise x has --hook
```

- **Trust** (also for `[flake]`): the Git worktree root, or the flake's directory outside Git (`mise trust .`; paranoid `config` mode needs a trusted `mise.toml` there). Inside Git, a flake sees only files in the index, so `git add` new ones.
- 🔴 `mise x`, `run`, and `install` imply trust in the config they load, so in a repo with a mise config `mise x --flake --hook` trusts the project **and runs its hook** without asking (paranoid mode asks). Review first.

### mise nix Commands

These work on a local flake alone: a `mise.toml` beside it adds no `[tools]` or `[env]`. Remote flakes (`nixpkgs#hello`) are not accepted: clone first.

| Command | Does |
|---|---|
| `mise nix lock [--check] [FLAKE]` | Create or complete `flake.lock` (2026.12.18); `--check` writes and downloads nothing and fails if missing or stale (CI) |
| `mise nix update [INPUTS]… [--flake F]` | Move inputs to their newest revisions |
| `mise nix build [FLAKE] [--output NAME] [-o LINK]` | Build and print the output path (`--output` replaces Nix's `^out`) |
| `mise nix run [FLAKE] [-- ARGS]` | Run an app with your permissions (`--sandbox` Linux only) |
| `mise nix dev [FLAKE] -- CMD` (alias `develop`) | Run in a sandboxed dev shell: temporary home, no network |
| `mise nix eval [FLAKE] [--dev-shell\|--app] [--json]` | Print store paths without building |

- `flake.lock` and `mise.lock` are independent. Lockable inputs need an explicit public URL (`github:NixOS/nixpkgs/nixos-unstable`): no registry names, private repos, or `--override-input`. `mise deps upgrade nix [--pr]` also updates it (see [Deps](deps.md)).
- `nix dev` flags: `--shell-hook` and `--with-packages` (locked Nix `[packages]`) are Linux only; `--snapshot` gives a throwaway writable copy. On macOS it has no live checkout or stdin and buffers output, so use `mise x --flake` for interactive work.
- 🔴 `nix build` creates no `./result`, and removes outputs unused for 7 days that no `--out-link` points into (2026.12.16). Keep one with `-o`; disable with `MISE_NIX_AUTO_GC=0`.

### Builds, Network, Offline

`nix build`/`run`/`dev` and flake shells substitute from the signed cache and build the rest in a sandbox with no network or home directory.

- **Exception:** dependency fetchers mise can't replace (npm, pnpm, Yarn Berry, Composer) get network access, checked against the pinned hash (2026.12.18). On Linux they need `/dev/net/tun` and `ip`: in containers add `--device /dev/net/tun` and install `iproute2`. Proxies come from `https_proxy`-style variables (not `localhost`).
- `--no-build` or `nix.local_builds = false` = substitute only.
- `--large-eval` raises evaluation limits (over 2 GiB of memory).
- After one online run, `MISE_OFFLINE=1` replays it. If the cache is unreachable, `nix build`/`run` use an earlier local build with a warning (2026.12.21).

### The Store

`mise nix store status | setup | teardown | gc | repair <path> | forget-receipt <selection>`.

- Default: a private store (`~/.local/share/mise/nix` or `~/.mpkg`), no root. `MISE_NIX_ROOT` moves it (for "path too long"); a custom root is never garbage-collected or repaired.
- `setup` / `teardown` (`--dry-run` available) create or remove a user-owned `/nix/store` with **sudo** (macOS adds an APFS volume) for flake commands; `nix:` tools stay in the private store.
- `gc` reclaims unreferenced objects (7-day grace); small cleanups run automatically, off with `MISE_NIX_AUTO_GC=0`.
- Installs hard-link from the store, so editing an installed file can damage it: `repair`, then `mise install --force`.

### Settings

| Setting | Type | Default | Env | Notes |
|---|---|---|---|---|
| `nix.local_builds` | bool | `true` | `MISE_NIX_LOCAL_BUILDS` | `false` = substitute only |
| `nix.prefer` | bool | `false` | `MISE_NIX_PREFER` | Prefer `nix:` for registry tools that offer it |
| `nix.system_store` | bool | `false` | `MISE_NIX_SYSTEM_STORE` | Global-only; set by `store setup`. Unset before downgrading mise |

Environment only: `MISE_NIX_ROOT`, `MISE_NIX_AUTO_GC` (`0` off), `MISE_NIX_INDEX` (`hosted` or `nixpkgs`; a catalog-recorded lock can't replay under `nixpkgs`).

### Related Nix Features

- Native libraries: `[packages]` with `nix:` keys, see [Packages](packages.md).
- The `nix:` **bootstrap** manager (`[bootstrap.packages]`, since 2026.9.4) is different: it uses your system `nix profile`, see [Bootstrap](bootstrap.md).

Docs: `https://mise.jdx.dev/dev-tools/backends/nix.html`
