## Nix Support (Experimental)

**Contents**

- [What Is Supported](#what-is-supported)
- [nix: Tools](#nix-tools)
- [Flakes (mise nix)](#flakes-mise-nix)
- [Flake Shells in exec, run, env](#flake-shells-in-exec-run-env)
- [The Store](#the-store)
- [Settings](#settings)
- [Related Nix Features](#related-nix-features)

> The usage-field rule in `SKILL.md` applies to every task example in this file.

### What Is Supported

Added **2026.12.15**, built on [jdix](https://github.com/jdx/jdix). Everything here needs `experimental = true`. No system Nix or daemon is needed. Linux and macOS only.

### nix: Tools

```toml
[settings]
experimental = true

[tools]
"nix:jq" = "latest"
```

- Installs from `cache.nixos.org` with signature and NAR-hash checks and relocation into a private store. Versions come from a signed hosted catalog, falling back to pinned `nixpkgs` (`MISE_NIX_INDEX=hosted|nixpkgs` forces one; no fallback for locked tools), and are recorded in the lockfile.
- Tool platforms: `linux-x64` (and `-musl`) and `macos-arm64` only.
- Takes no backend tool options.
- Registry tools offering `nix:` today: fd, fzf, hyperfine, jq, just, zoxide. `nix.prefer = true` picks it for them.

### Flakes (mise nix)

Local flakes in a **trusted** project.

| Command | Does |
|---|---|
| `mise nix dev [FLAKE] -- CMD` (alias `develop`) | Run in the dev shell: sandboxed (Bubblewrap / Seatbelt), temporary home, no network |
| `mise nix build [FLAKE] [--output NAME] [-o LINK]` | Build a package; prints the output path |
| `mise nix run [FLAKE] [-- ARGS]` | Run an app with your permissions (`--sandbox` Linux only) |
| `mise nix eval [FLAKE] [--app\|--dev-shell] [--json]` | Print store paths without building |

`--no-build` only substitutes from the cache. `dev` flags: `--shell-hook` (Linux; runs the flake's Bash hook, review first), `--snapshot` (writable throwaway copy), `--with-packages` (Linux; mount locked Nix `[packages]`). `mise.lock` and `flake.lock` are separate. A `mise.toml` beside the flake adds no tools or env to `nix dev`.

### Flake Shells in exec, run, env

`mise x`, `mise run`, `mise env` accept `--flake[=FLAKE]` (nearest flake's default shell), `--no-flake`, and `--hook` (run the shell hook on the host). Activation and `hook-env` never run flake code.

```bash
mise exec --flake -- cargo build
```

### The Store

`mise nix store status | setup | teardown | gc | repair <path> | forget-receipt <selection>`.

- `setup` / `teardown` (`--dry-run` available) create or remove a user-owned `/nix/store` with **sudo** (macOS adds an APFS volume); it refuses a `/nix` belonging to another Nix install.
- `gc` reclaims unreferenced objects (7-day grace); automatic small cleanups run after installs/removals, off with `MISE_NIX_AUTO_GC=0`.
- Installs hard-link from the store, so editing an installed file can damage it: `repair`, then `mise install --force`.

### Settings

| Setting | Type | Default | Env | Notes |
|---|---|---|---|---|
| `nix.local_builds` | bool | `true` | `MISE_NIX_LOCAL_BUILDS` | `false` = substitute only |
| `nix.prefer` | bool | unset (off) | `MISE_NIX_PREFER` | Prefer `nix:` for registry tools that offer it |
| `nix.system_store` | bool | `false` | `MISE_NIX_SYSTEM_STORE` | Global-only; set by `store setup`. Older mise rejects a global config holding it |

### Related Nix Features

- Native libraries: `[packages]` with `nix:` keys — see [Packages](packages.md).
- The `nix:` **bootstrap** manager (`[bootstrap.packages]`, since 2026.9.4) is different: it uses your system `nix profile` — see [Bootstrap](bootstrap.md).

Docs: `https://mise.jdx.dev/cli/nix.html`
