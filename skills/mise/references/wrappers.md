## Command Wrappers (`[wrappers]`)

**Contents**

- [Command Wrappers ([wrappers])](#command-wrappers-wrappers)

> The usage-field rule in `SKILL.md` applies to every task example in this file.

Added **2026.8.16**. Intercept an ordinary command name with a different command, arguments, and environment. Wrappers take precedence over mise-managed tools. While a wrapper's command runs, mise removes its shims dir from PATH and skips **that wrapper** for the command and everything it starts (tracked in `__MISE_ACTIVE_WRAPPERS`, 2026.10.23), so the underlying tool still resolves from mise or the system — other wrappers still apply.

```toml
[wrappers]
# string shorthand
rg = "rg-wrapper"

# table form
[wrappers.cargo]
command = "mbx"
args = ["--shim"]                        # inserted BEFORE the intercepted command's arguments
env = { MBX_CARGO_SHIM_MODE = "1" }
```

| Field | Type | Description |
|-------|------|-------------|
| `command` | string | *Required* in table form. The command to run instead. |
| `args` | string[] | Arguments inserted **before** the intercepted command's own arguments |
| `env` | table | Environment variables set for the wrapper |

A wrapper may name **its own command** to add `args` or `env` for that command only (2026.12.8); with neither it errors (`command wrapper for X cannot delegate to itself`):

```toml
[wrappers.rclone]
command = "rclone"
env = { RCLONE_CONFIG = "{{ config_root }}/rclone.conf" }
```

Works with normal activation, `mise activate --shims`, and `mise exec`, and (since 2026.9.15) through Windows exe/file shims. Managed wrapper shims are refreshed by `mise reshim`. Since **2026.11.15** the wrapper directory is the **first** `PATH` entry for `mise x`, tasks, `mise env`, and shims — ahead of `~/.cargo/bin` and anything else you list before the shims — while a tool's `postinstall` keeps it where your `PATH` already has it, behind the tool's own dirs. All projects share one wrapper directory; a leftover shim from another project's wrapper just runs the real command. Since **2026.9.13** a wrapper **installs a missing provider tool before dispatching** (lazy providers always; others when `not_found_auto_install` is on, the default). Wrappers chain (2026.10.23): a `node` started by a wrapped `pnpm` gets the `node` wrapper's `args`/`env`, a wrapper whose `command` is itself wrapped runs that wrapper too, and two wrappers that delegate to each other end at the real tool. A real command reachable **only** through a project `[env] _.path` dir fails with `<cmd> is not a valid shim` (observed on 2026.10.25) — put it on the inherited `PATH` or make it a mise tool. A remote [`include`](settings.md#remote-config-includes-include) fragment may carry `[wrappers]`; the including file's entry wins. Safe mode ignores project `[wrappers]`. Docs: `https://mise.jdx.dev/dev-tools/shims.html#command-wrappers`.

> 🔴 **`command`, `args`, and `env` are Tera templates (2026.10.13, breaking).** A literal `{{` must be wrapped in `{% raw %}…{% endraw %}`. `command` sees only `vars`, `config_root`, `config_source` (2026.10.14), and the process env. Relative paths in functions such as `read_file` resolve from the declaring file's directory.

**`argv` in `args`/`env` (2026.11.8)** — the list of arguments the user typed after the command name (not the wrapper's own `args`), so a wrapper can branch on them. Indexing an empty list is not an error; `command` can't use `argv`; the user's arguments are still forwarded after the wrapper's `args`:

```toml
[wrappers.rails]
command = "bundle"
args = ["exec", "rails"]
env = { RAILS_ENV = "{{ 'test' if argv | length > 0 and argv[0] == 'test' else 'development' }}" }
```

Verified on 2026.11.13 with an `args` template (`greet test` → branch taken, `greet x` → default). Limitation: the `cargo`, `npm`, and `pipx` backends run their install commands **without** wrappers on PATH, so a `cargo` wrapper doesn't intercept `cargo install` for `cargo:` tools; `mise which` doesn't resolve wrapper names.

**Replay cache (2026.12.4, `shims.wrapper_cache`, default `true`, `MISE_SHIMS_WRAPPER_CACHE`).** In a shell with `mise activate`, a wrapper's first call is remembered and later calls run the command directly without loading config. The cache is invalidated by a config/lockfile/`watch_files` change, an installed-tools change, any `MISE_*` variable change, a different directory than the prompt's, a `PATH` change, or a per-call variable (`FOO=bar cargo build`). A call is never remembered when the wrapper's `command`/`args`/`env` is templated, a config sets a variable to a value the shell doesn't hold, a configured tool version is missing (unless lazy), a tool has `auto_update`, or the wrapper has sandbox settings. A remembered call uses the prompt's environment (an `[env]` template reading another variable isn't re-rendered). `mise cache clear` forgets; set `shims.wrapper_cache = false` to load config on every call. Not used on Windows or with `mise activate --shims`.

> Related: `activate_shims = false` (`MISE_ACTIVATE_SHIMS`, default `true`, added 2026.9.2) keeps tool shim directories off PATH during activation and hooks without changing auto-install or lazy-tool settings — which lets external command wrappers keep working.
