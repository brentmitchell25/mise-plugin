## Sandboxing and Safe Mode

**Contents**

- [Sandboxing ([settings.sandbox])](#sandboxing-settingssandbox)
  - [Unix Sockets (deny_unix / allow_unix)](#unix-sockets-deny_unix--allow_unix)
- [Safe Mode (safe / MISE_SAFE=1)](#safe-mode-safe--mise_safe1)
- [Paranoid Mode (paranoid / MISE_PARANOID)](#paranoid-mode-paranoid--mise_paranoid)
- [Trust](#trust)

> The usage-field rule in `SKILL.md` applies to every task example in this file.

Two independent mechanisms: **sandboxing** restricts what a task/exec can touch; **safe mode** makes mise itself refuse to execute anything a config asks for.

### Sandboxing (`[settings.sandbox]`)

Any `--deny-*`/`--allow-*` flag implicitly enables sandboxing. Applies to `mise run` **and** `mise exec`.

```toml
[settings.sandbox]
deny_all = true      # or individually:
deny_read = true
deny_write = true
deny_net = true
deny_env = true
```

Env vars: `MISE_SANDBOX_DENY_ALL`, `MISE_SANDBOX_DENY_READ`, `MISE_SANDBOX_DENY_WRITE`, `MISE_SANDBOX_DENY_NET`, `MISE_SANDBOX_DENY_ENV`.

Per-task fields (flat, not nested) and the matching CLI flags compose with these:

```toml
[tasks.fetch-deps]
deny_all = true
allow_net = ["registry.npmjs.org"]
allow_read = ["{{config_root}}"]
allow_write = ["{{config_root}}/node_modules"]
allow_env = ["NODE_*", "npm_*"]
run = "npm ci"
```

```bash
mise run build --deny-net --allow-read /src
mise x --deny-all --allow-read=. --allow-write=./dist -- npm install
```

**Implicit access:** system paths stay readable (Linux `/usr /lib /lib64 /bin /sbin /etc /dev /proc /sys /tmp /nix /snap /home/linuxbrew` plus the file `/etc/resolv.conf` points to; macOS `/System /Library /usr /bin /sbin /dev /etc /var/run /tmp /private/tmp /private/etc /private/var/run /opt/homebrew /nix` — **not** the rest of `/private`, since 2026.10.19) along with mise tool dirs. `/tmp` (and `/private/tmp`) and `/dev` stay writable. `--allow-write` paths are implicitly readable. `--deny-env` still passes `PATH`, `HOME`, `USER`, `SHELL`, `TERM`, `COLORTERM`, `LANG` (Windows adds `SystemRoot`, `SystemDrive`, `windir`, `ComSpec`, `PATHEXT`, `TEMP`, `TMP`, `USERPROFILE`, `USERNAME`), plus a task's `pass_through_env` and cache `env` vars; `--allow-env <VAR>` implies deny for everything else and supports wildcards.

**Platform matrix:**

| Feature | Linux | macOS | Windows |
|---------|-------|-------|---------|
| Deny/allow reads & writes | Landlock (kernel ≥5.13; **restricting writes needs ≥6.2** since 2026.10.19) | Seatbelt | ❌ |
| Deny all network | seccomp-bpf (x86_64/arm64; also blocks io_uring) | Seatbelt | ❌ (runs unrestricted) |
| Per-host network (`allow_net`) | ❌ **errors** | ❌ **errors** (since 2026.10.5) | ❌ runs unrestricted |
| Env filtering | Built-in | Built-in | ✅ (since 2026.10.5) |
| Unix sockets (`deny_unix`/`allow_unix`) | Landlock, **kernel ≥ 7.1** (older kernels **error**) | ❌ **errors** | ⚠️ warns, runs unrestricted |
| One TCP port (`mise exec --allow-connect-port <PORT>`, 2026.11.15) | Landlock ≥ 6.7 + seccomp (x86_64/arm64) | ❌ **errors** | ❌ **errors** |

**`mise exec --allow-connect-port <PORT>`** (repeatable; exec-only, no task field) allows outbound TCP to that port on any IPv4/IPv6 address and blocks other ports, TCP bind, UDP and other IP sockets, and io_uring — a middle ground between full network and `--deny-net`. Conflicts with `--deny-net` and `--deny-all`. Since 2026.11.15 any Linux file/network/process restriction also installs seccomp that blocks `TIOCSTI`/`TIOCLINUX` terminal-input injection (32-bit x86 programs don't run under it), and under `--deny-net` a Landlock domain (6.7+) also blocks TCP bind/connect, `mount`, and attaching to outside processes.

If Landlock is unavailable or cannot apply filesystem restrictions, the command **fails**. On Windows a warning is printed and filesystem/network restrictions are not applied. An empty `allow_write` blocks **all** writes; to write through a project symlink that points outside, name its target. Allowed paths must exist when the sandbox starts — on Linux a missing one is dropped with `sandbox: <path> does not exist, so its rule was dropped`, so list a directory that exists (`allow_write = [".", "~/.npm"]` for `npm install`, not `node_modules`). Sandboxing is **not** marked experimental.

**Process isolation and nesting.** On macOS a command with env, read, or write restrictions can't read the environment or memory of processes outside its sandbox (2026.12.19). A restricted command can start another only if both have the same read, write, network, and process restrictions; if these restrict neither reads nor writes, both or neither must also restrict env (the allowed names may differ) — so a `deny_env` task can't run a `deny_net`-only task.

**`mise prune` inside a sandbox** (2026.12.19): when mise can't see all your processes (`mise exec --deny-write` on Linux/macOS, `--deny-env` on macOS, or `/proc` with `hidepid`), `prune`, `ls --prunable`, and post-upgrade cleanup delete nothing and say why.

#### Unix Sockets (`deny_unix` / `allow_unix`)

Added **2026.11.9**. `--deny-net` does not touch Unix sockets and `--deny-all` does **not** enable this — block them explicitly:

```toml
[tasks."agent:run"]
run = "omp"
allow_write = ["."]
deny_unix = true
allow_unix = ["/run/user/1000/allowed-service.sock"]   # a socket, or a directory of sockets; implies deny_unix
```

```bash
mise run --deny-unix --allow-unix=/run/user/1000/bus agent:run
mise x --deny-unix -- ./tool
```

- **Linux 7.1+ only.** On older kernels and on macOS the task fails before it runs (`Unix socket restrictions (--deny-unix, --allow-unix) are only supported on Linux 7.1 or later` — verified on macOS); Windows warns and runs unrestricted. Gate the field to Linux CI runners rather than setting it in a cross-platform task.
- Path-based sockets are blocked unless `allow_unix` names the socket or a directory above it. An allowed socket must exist at start; for sockets the command creates, allow their directory.
- Abstract sockets created **outside** the sandbox are blocked and can't be allowed individually; sandboxed processes can still reach each other's.
- System daemons (`nscd`, `systemd-resolved`, `/dev/log`) break under `deny_unix` unless allowed.
- In templates `deny_unix` composes (a task can't turn it off) and `allow_unix` lists combine.

### Safe Mode (`safe` / `MISE_SAFE=1`)

**Global-config-only** setting (mise 2026.7.12+) that turns mise into an inert config reader — useful for untrusted repos, fork PRs, and bots that only need to read or bump versions. Safe mode beats paranoid mode.

```bash
MISE_SAFE=1 mise lock --bump --dry-run --json
```

| Safe mode… | What (as of 2026.12.21) |
|------------|-------------------------|
| **Refuses (errors)** | Template `exec()`, `read_file()`, `read_json/yaml/toml()`, `get_env()`; filters `hash_file`, `file_size`, `last_modified`, `canonicalize`, `worktree_slot`; tests `dir`/`file`/`exists`; **running tasks**; tool options `postinstall`, `install_env`, spm `install_command`; `http:` expression options (`version_expr`, `version_date_expr`, `version_date_next_expr`, `checksum_expr`) on project-declared tools (2026.11.15); asdf plugin scripts (incl. `exec-env`) and plugin installs; **all S3 requests**; reading the file behind a project `http:` tool's `file://` URL; `mise secrets`/`--secrets`; `mise daemons`; `[doctor.checks]` |
| **Ignores (skips silently)** | Hooks and `[[watch_files]]` everywhere (incl. bootstrap hooks); `_.source` everywhere; project `[env]`, `[vars]`, and env directives; project `[settings]` (except a `minimum_release_age` at least as long as the global value or the 24h default, 2026.12.8) and tool-level `minimum_release_age` values that would shorten the wait; project `[completions]`; project `path:` versions; project `[shell_alias]`, `[wrappers]`, rust `mr_boxington`, and **lazy** tools; project `[tool_alias]` entries targeting global tools; config `include`s other than those below, and remote task files; `[deps]`; daemon declarations; project `[bootstrap]`, `[dotfiles]`, `[dotfile_groups]`; `[oci]` sections; project virtualenvs (`virtualenv` option, `python.uv_venv_auto`, pipenv/poetry); env files found by searching (`find_up`), even when approved (2026.11.15) |
| **Also ignored (2026.12.x)** | A project's `[skills]` for install and sync (agent skills (`mise-tools` skill, `references/agent-skills.md`)) — since 2026.12.10 `mise lock` still pins them, except `git::` sources and skills patched from outside the project; a packslip `trusted_root` anywhere but a global/system `[tools]` entry makes mise refuse the tool |
| **Includes read** (2026.12.21) | A project [`include`](settings.md#remote-config-includes-include) that resolves inside the project or its git checkout, and `git::https://github.com/…` pinned to a full commit SHA (GitHub API, your GitHub token; what it declares appears in output and `mise.lock`). Branches, tags, other hosts, `ssh://`, `oci::`, `zip::`, templates, and paths leaving the project are skipped; `mise lock`/`mise prune` then remove nothing as unused |
| **Template context** | `env` is **empty** outside global/system config — a project template reading an env var without a `default` fails to render |
| **Credentials** | Forge tokens and netrc credentials are not sent to hosts that project config chooses |

Version resolution still works for HTTP-based backends and Go. Because the config cannot do anything, safe mode **skips the trust requirement** (and a write in safe mode records no trust).

**Windows network shares** (2026.12.21): safe mode doesn't follow checkout links (config, task, version, lock, env, `.git`, workspace, and ignore files) to a network share, which could sign in with your account. This needs `MISE_SAFE=1`; `safe = true` in global config is read too late for the first config lookup.

### Paranoid Mode (`paranoid` / `MISE_PARANOID`)

Global-only. Since **2026.10.14** `paranoid` is `true`/`false` **or a list of categories** (`MISE_PARANOID=config,env_files`):

```toml
# ~/.config/mise/config.toml
[settings]
paranoid = ["env_files", "plugins"]   # or true (= all four)
```

| Category | Effect |
|----------|--------|
| `config` | Every non-global file needs trust **bound to its content** (re-approve after every change), and **each file is trusted on its own** — trusting `mise.toml` doesn't trust `mise.local.toml`, task files, idiomatic version files, or a project-named aqua registry. No automatic, CI, `--yes`/`MISE_YES`, or worktree trust. A trusted monorepo root trusts only itself. Local `include` files are an error. A flake's `shellHook` needs approval of its exact text (2026.12.17). |
| `env_files` | Every `_.file`, `_.source`, and `env_file` file needs content-bound approval (`mise trust .env`; re-run after edits). `mise trust` with no path trusts the config plus its env files. (A global single-file entry without a glob is exempt.) |
| `plugins` | Unregistered short-name plugins are refused (`--yes`/`--force` still allow them). |
| `provenance` | `locked_verify_provenance` is on; mise-versions "no attestations" answers are confirmed with GitHub. |

Under `config`, a declared `[skills]` (`mise-tools` skill, `references/agent-skills.md`) entry must set `ref` to a full commit SHA (2026.12.x). The registry trusts asdf plugins by short name only under `jdx` or `mise-plugins` — a third-party asdf plugin is never trusted that way. A remote [`include`](settings.md#remote-config-includes-include) must be pinned by full commit SHA (**40 or 64 hex digits**) or OCI digest. Remote **task** sources in project config need pins too (paranoid or safe mode, 2026.11.15): a `file` URL as `git::…?ref=<sha>`, and `task_config.includes` as `git::` with a SHA or `oci::` with a digest — `zip::` includes and `https://` file URLs fail to load. Under `config`, trusting `mise.toml` doesn't trust a script a task names with `file` (`mise trust <script>`, again after every edit). After upgrading from 2026.11.14 or earlier, a config trusted with `config` on counts only as an env-file approval and is prompted once more.

**Coding agents:** default trust is bound to the path, so an agent that can write the workspace can edit an already-trusted `mise.toml` (say, a `[hooks] enter`) and `mise activate` runs it outside the agent's sandbox on the next `cd`. Turn on `paranoid = ["config"]` in global config. `mise settings add paranoid config` keeps an existing array but **replaces a single string** such as `"plugins"` — write the full list then. `MISE_PARANOID` overrides rather than extends, and `trusted_config_paths` entries stay path-trusted, so remove the ones covering the project.

### Trust

Outside CI, untrusted configs must be approved with `mise trust` (`--all`, `--ignore`, `--show`, `--untrust`; plus the separate `mise untrust`).

- mise **auto-trusts** configs when it detects a CI environment — unless paranoid (`config`) mode is on. `CI=false`, `CI=0`, and an empty `CI` don't count (2026.12.17; a service variable such as `GITHUB_ACTIONS` still does). Agent lookups don't get CI trust: the MCP server, mise commands it starts, and `mise env --require-trust` (used by the OpenCode/Pi plugins) require prior trust (2026.12.20).
- **No trust needed:** a file with no template syntax containing only `min_version`, plain `[tools]` strings, and `[tasks]` — **unless** a task lists `secrets`, a tool key contains `[` (inline options, 2026.9.18; `.tool-versions` too since 2026.10.0, GHSA-wcqh-j26q-g44x), or a version is **`path:`** (2026.10.9) or **`ref:`/`rev:`** (2026.11.15). For Git-installed `npm:`/`pypi:`/`pipx:` tools, a version that could name an unpublished commit also needs trust (2026.12.17): 4+ hex digits (**including a digit-only tag like `20260901`** — write `refs/tags/20260901`), `git describe` form `v1.0.0-3-g5a457dc` (2026.12.19), a ref outside `refs/heads/`/`refs/tags/` such as `refs/pull/1/head`, or a revision expression. `mise trust --show` marks a tools-only directory `untrusted (trust not needed)` (2026.12.16). `.miserc.toml` never needs trust.
- 🔴 **An untrusted project config's whole `[settings]` table is ignored** (2026.10.13). Until its config is trusted, a project `mise.lock` only pins versions and checksums.
- **The prompt** offers Yes / No / All. **No adds the directory to a persistent ignore list** until you run `mise trust`. Without a terminal the command fails, and so does any question under `prompt = false` / `MISE_PROMPT=0` (2026.12.13) — but that setting does **not** stop the typed-command trust below, so an agent running in a PTY needs `paranoid = ["config"]`. Shell activation never prompts (it warns and skips, and other trusted configs keep loading).
- **Typed in a terminal (2026.11.15):** any mise command you type at the prompt with stdin, stdout, and stderr all on a terminal (e.g. `mise ls`, `mise env`) trusts the project's config and prints once per directory `mise trusted <dir> because you ran a mise command there. Undo with mise untrust <file>.` (`--quiet` hides it). It does **not** apply under paranoid `config`, to shims (or `mise x` from a shim), tool stubs, completion, the command-not-found handler, captured output (a script that reads what `mise env` prints), or configs you don't own (on Unix mise still prompts). Since **2026.12.17**, on Unix mise must lead the terminal's foreground process group: inside a script, Makefile, Git hook, `/usr/bin/time`, or a `( … )` subshell it prompts (fails in a background job). `exec mise` from a script, `script -c`, shell functions/`source`d files, and Windows scripts attached to the terminal still trust. In an untrusted monorepo, a typed command trusts the root. A directory on the ignore list (or under `ignored_config_paths`) stays ignored, and shell activation still skips untrusted config.
- **Implicit trust** (2026.8.9+): `mise run`, naked `mise <task>`, `mise install`, `mise exec`, `mise watch`, and `mise daemons start|restart|register` trust and persist the active config (and its parent configs). Since **2026.10.19** these do **not** count as consent: `--help`, a shim-launched `mise x`, a hook's `mise run`, an MCP call, and config writes by `mise set`/`unset`/`tasks add` (they prompt, or fail without a terminal — though typed at a terminal, the typed-command rule above now trusts the project first). Nor do a task's help, `mise watch --manual`, dry runs, and mistyped task shorthands (2026.12.9). Since **2026.12.9** config writes (`mise use`/`set`/`unset`/`tasks add`) trust **only the file they write**, after asking about other untrusted configs in the root — templated task files, `path:` version files, and configs added later still need `mise trust`; an already-trusted project stays trusted as a whole. A task is trusted only if **every** config contributing to it is trusted.
- **Flakes** (experimental) need the same trust as a config (Git worktree root, or the flake's directory); one under an ignored directory is refused even under CI or a trusted monorepo root. In a trusted project `mise exec --flake --hook` runs `shellHook` without a second approval, also after it changes (2026.12.17; paranoid `config` asks).
- **Where trust lives:** trust belongs to a config root and is tied to one exact path. A config reached through a **symlink inside a project** (a linked `mise.toml`, `conf.d`, `.mise`, or `.config`) belongs to that project — it is trusted when the project is, trust in the link's target doesn't count, and `mise trust` in the project trusts it; paranoid mode refuses linked project config (2026.11.15). Writing a project config or task file through a symlink that leaves the project is refused until the project was trusted **before** the command started — including the first `MISE_YES=1 mise use` in a fresh clone (2026.11.16). `mise use -g`/`mise set -g` no longer record `~` as trusted (`mise trust --untrust ~` removes an old record). A `mise/`, `.mise/`, or `.config/` directory that is its own git checkout counts as a separate project. A linked **git worktree** is auto-trusted if the equivalent path in the main checkout is trusted (one-way; `--ignore` wins; not under paranoid) — worktrees must be registered at their current location (`git worktree repair` after moving one). **`mise trust --worktrees`** (2026.11.15) trusts the config's path in **every** checkout of the repository, from any of them — including later worktrees and worktrees of a bare repo; `mise trust --untrust --worktrees` removes the grant; refused in paranoid mode. `mise trust --all` walks subdirectories, respecting `.gitignore` and skipping hidden dirs, `node_modules`, `vendor`, `target`, `dist`, `build`.
- When a monorepo root is trusted, descendant configs are trusted **while the root stays trusted** (not in paranoid mode); after `--ignore` on a monorepo root, subprojects need their own trust (2026.10.19).
- `trusted_config_paths` overrides the ignore list and declined prompts (`["/"]` turns trust checks off; relative entries are ignored with a warning since 2026.11.15); `ignored_config_paths` overrides `trusted_config_paths`. Trust-sensitive keys (`ci`, `paranoid`, `trusted_config_paths`, `yes`) only apply from global config, CLI flags, and env vars.
- Shell completion omits `complete run=`, `delegate=`, `choices run=`, and `mount` until the project is trusted (2026.10.19).
- **Limits (2026.10.19):** config, lock, and task files over **16 MiB** are refused; a project can't mark a task `global`; a relative `go.repo` resolves from `$HOME`.
