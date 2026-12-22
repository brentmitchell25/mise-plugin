## Native Packages (`[packages]`, `mise packages`) (Experimental)

**Contents**

- [Declaring Packages](#declaring-packages)
- [Commands](#commands)
- [Providers](#providers)
- [Locking and Installing](#locking-and-installing)
- [How Commands See Them](#how-commands-see-them)

> The usage-field rule in `SKILL.md` applies to every task example in this file.

### Declaring Packages

Added **2026.12.15**, **experimental**, Unix only. Native **libraries** for a project or a task — not PATH tools (`mise use`), language packages (`mise deps add`), or system packages (`[bootstrap.packages]`).

```toml
[settings]
experimental = true
lockfile = true

[packages]
"conda:zlib" = ">=1.2"     # key: name or provider:name; value: version requirement string

[tasks.test]
run = "make test"
packages = { "conda:sqlite" = "*" }
```

Each effective set is solved as one group, separate from tool versions. Global tasks inherit only global `[packages]`.

> 🔴 Write `"*"`, not `"latest"`; a bare `"1.3.2"` also fails (`missing range specifier`). Use `==1.3.2`, `1.3.*`, or `>=1.2`. `mise packages ls` accepts the bad value; `mise lock` rejects it.

### Commands

| Command (`mise pkg` alias) | Does |
|---|---|
| `packages add <pkg>… [--task T] [-n]` | Write requirements (e.g. `'conda:zlib@>=1.3'`; no version = `*`), resolve, install |
| `packages ls [--task T]` | Requested and locked |
| `packages why <name> [--task T]` | Origin and resolution |
| `packages upgrade [name…] [--task T] [-n]` | Re-resolve within requirements |
| `packages remove <name>… [--task T] [-n]` (`rm`) | Remove declarations |

### Providers

- `conda` (default for unprefixed names): uses `conda.channel`; HTTPS or local channel. Archives needing prefix relocation, hooks, or a Python environment are rejected at install.
- `nix`: needs Linux or macOS. **Every** package in the group must be `nix:`; value is `*` or the exact version in the pinned source.
- `brew` is parsed but not available.

### Locking and Installing

Pins are written to `mise.lock` under `[native-packages.<platform>.…]` as **lockfile revision 7** (2026.12.15+ to read; older writers can drop pins).

```bash
mise lock
mise install --locked
```

A lockfile (or `lockfile = true`) is required. Missing or stale pins fail `mise x`, `mise run`, `install --locked`, and `lock --check` (`missing or stale native package lock … Run mise lock`).

### How Commands See Them

Only `mise x` and tasks get the discovery variables (`PKG_CONFIG_PATH`, `PKG_CONFIG_LIBDIR`, `CMAKE_PREFIX_PATH`) for the installed group; `mise env` and shell activation don't set them.

> This is a preview: on macOS arm64 with 2026.12.15, `conda:zlib` resolved and locked but `mise install` failed with `invalid Conda archive or file manifest`. Check that the packages you need install before building on this.

Docs: `https://mise.jdx.dev/cli/packages.html`
