## Machine Bootstrap (Developer Setup)

**Contents**

- [[bootstrap] Configuration](#bootstrap-configuration)
  - [Plugins ([bootstrap.plugins])](#plugins-bootstrapplugins)
  - [Settings Plugins ([bootstrap.settings], Experimental)](#settings-plugins-bootstrapsettings-experimental)
  - [Git Config ([bootstrap.settings.git])](#git-config-bootstrapsettingsgit)
  - [Host Settings ([bootstrap.settings.host])](#host-settings-bootstrapsettingshost)
  - [SSH Keys and Client Config ([bootstrap.ssh])](#ssh-keys-and-client-config-bootstrapssh)
  - [Tools for Other Accounts ([bootstrap.tools.<account>])](#tools-for-other-accounts-bootstraptoolsaccount)
  - [Repeated Resources ([bootstrap.repeat])](#repeated-resources-bootstraprepeat)
- [Remote Bootstrap over SSH ([bootstrap.remote])](#remote-bootstrap-over-ssh-bootstrapremote)
  - [Fleet Applies: Parallel, Rolling, Hooks, Forwarded Secrets](#fleet-applies-parallel-rolling-hooks-forwarded-secrets)
- [Pull Mode (mise bootstrap pull)](#pull-mode-mise-bootstrap-pull)
- [Declarative Dotfiles ([dotfiles])](#declarative-dotfiles-dotfiles)
- [Dotfile Groups ([dotfile_groups])](#dotfile-groups-dotfile_groups)
- [Dotfiles History (mise dot / [history])](#dotfiles-history-mise-dot--history)

> The usage-field rule in `SKILL.md` applies to every task example in this file.

`mise bootstrap` (alias **`bs`**) provisions an entire machine from declarative config. **Stable since v2026.7.4** (no longer requires `MISE_EXPERIMENTAL`). Its declared effect is **destructive**.

```bash
mise bootstrap                    # run the full setup
mise bootstrap -n                 # --dry-run: preview without changing anything
mise bootstrap -y                 # --yes: skip confirmation prompts
mise bootstrap --update           # refresh package-manager metadata (and repos) first; without
                                   # --from/--adopt it also fast-forwards a git-checkout ~/.config/mise
                                   # and re-runs (2026.11.0; --dry-run prints `git pull --ff-only`;
                                   # a diverged checkout stops the run)
mise bootstrap --force-dotfiles   # overwrite conflicting whole-file dotfiles (backed up, 2026.12.16)
mise bootstrap --prompt-secrets   # prompt for [bootstrap.secrets] inputs
mise bootstrap --only packages,dotfiles
mise bootstrap --skip macos-defaults
mise bootstrap --skip-dirty        # 2026.8.13+ skip repos with uncommitted changes
mise bootstrap --adopt             # adopt an existing setup repo (`--from-git` was REMOVED in 2026.10.0)
mise bootstrap --adopt 'owner/repo?ref=work'   # 2026.10.10: adopt a branch (branches only; URLs with
                                   # embedded credentials are rejected)
mise bootstrap --upgrade           # 2026.10.11: also upgrade packages/tools
mise bootstrap --prune-dotfiles    # 2026.10.15: remove orphaned dotfile-group files
mise bootstrap --prompt-vars       # 2026.10.6: ask for unanswered [vars] prompts
mise bootstrap --take-remote-all   # resolve all dotfile-history conflicts with the remote side
                                   # (2026.12.9: add --keep-local PATH to keep named files)
mise bootstrap --from <url> -E workstation --save-env   # 2026.11.1: write the -E / MISE_ENV selection
                                   # (env_sets names allowed) into miserc.local.toml
mise bootstrap --from https://github.com/you/dotfiles.git --from-dir ~/.dotfiles --config-dir .config/mise
                                   # 2026.10.21: link ~/.config/mise to a dir inside the checkout
                                   # (requires --from; path stays inside the checkout; the existing
                                   # config dir must be missing, empty, or already that link)
mise bootstrap --from 'git::https://github.com/me/dotfiles.git?ref=v1'   # 2026.9.18: ?ref= pins a
                                   # branch/tag/commit; `git::` optional; --update re-resolves the ref
mise bootstrap unapply ssh --dry-run   # 2026.9.13: remove what a deselected module set up (destructive)
mise bootstrap plan [--json] [--detailed-exitcode]  # 0 = no changes, 2 = changes, 1 = failure
mise bootstrap status [--json] [--missing]          # non-zero exit when out of sync
mise bootstrap status --last-applied [--json]       # 2026.11.16: the last apply's record (null if none)
mise bootstrap plan --unprivileged                  # 2026.11.16: root-only state shows `unknown (needs sudo)`
mise bootstrap --force-restart                      # 2026.11.16: skip `restart_when` waits
mise bootstrap remote [TARGET]…   # apply config to inventory hosts / SSH destinations
```

> 🔴 **Since 2026.12.21 `-y`/`--yes` before or after the subcommand, `MISE_YES=1`, `yes = true` in global config, or a set `CI` variable answers every `mise bootstrap` and `mise dot` prompt**, including overwrite confirmations. `CI=false`, `CI=0`, and an empty `CI` don't count (2026.12.17).

**Declarative resource model (2026.8.2+).** Bootstrap converged into a Terraform-style plan/apply system. Resources have stable identities and a dependency graph, and are validated for duplicates, missing dependencies, and cycles. Each resource type also has its own `apply`/`status` pair that converges only when something actually differs:

```bash
mise bootstrap plan --json --detailed-exitcode   # 0 = no changes, 2 = changes, 1 = error
mise bootstrap files apply
mise bootstrap accounts status
mise bootstrap services apply [NAME]…   # 2026.12.10: only the named services
mise bootstrap compose apply
mise bootstrap firewall apply
mise bootstrap secrets status      # reports availability without revealing values
mise bootstrap packages prune --manager brew-cask           # lists what --force would also remove
mise bootstrap packages prune --manager brew-cask --force   # 2026.10.21: also self-updating casks, casks with
                                   # install steps, and casks installed before prune metadata existed
mise bootstrap packages prune --manager brew-cask --zap --dry-run  # 2026.12.4 (macOS): also move each pruned
                                   # cask's `zap` files inside $HOME to ~/.Trash
mise bootstrap packages prune --manager apt --dry-run   # 2026.12.8: apt | dnf | pacman | aur
```

> 🔴 **`packages prune --manager apt|dnf|pacman|aur` (2026.12.8) removes every undeclared package that nothing kept depends on, including ones you installed yourself** — possibly hundreds. Always run `--dry-run` first, and declare boot loader, firmware, and network packages. Protected: the package manager, sudo, mise, kernels, and distro-essential packages. Without a TTY it fails unless `--yes`. `pacman` keeps foreign packages (prune `aur` first); list more files to keep in the global `system_packages.pacman_keep_files`.
>
> Every prune manager keeps packages that any tracked config declares, fails when a tracked config can't be read (trust it or add it to `ignored_config_paths`), and refuses to run in safe mode.

> **`--zap` (2026.12.4)** applies the cask's `zap` stanza (trash/delete/rmdir only, inside `$HOME`, moved to `~/.Trash`); shared dirs (`~/Library/Preferences`, `~/.ssh`, `~/.gnupg`, `~/Library/Keychains`) and paths another cask also lists are skipped. It works only for casks installed by mise 2026.12.4+ (the stanza is recorded at install) and doesn't make more casks prunable — combine with `--force` for that. Also 2026.12.4: cask `suite` (app suites) and `input_method` (`~/Library/Input Methods`) artifacts are supported, casks download and unpack up to `jobs` at once, and caveats are printed once after brew/brew-cask installs and upgrades. Since 2026.12.2, after a brew upgrade mise removes the replaced version like `brew upgrade` (keeps pinned/linked kegs and the running mise's keg; nothing is removed if any formula failed) — opt out with `HOMEBREW_NO_INSTALL_CLEANUP=1` or `HOMEBREW_NO_CLEANUP_FORMULAE=a,b`.

Subcommands: `accounts`, `compose`, `files`, `firewall`, `linux` (`systemd-units`), `macos` (`defaults`, `launchd-agents`, `launchd-daemons` 2026.11.15, `command-line-tools` 2026.11.16), `mise-shell-activate`, `packages` (incl. `where`, `list` alias 2026.10.16), `plan`, `plugins`, **`pull`** (2026.11.16), `remote` (incl. `exec`, `status` 2026.11.16), `repos`, `secrets`, `services` (incl. `remove`), `settings` (experimental), **`ssh`** (2026.11.16), `status` (alias `ls`), **`unapply`** (2026.9.13), `user`. `mise bootstrap dotfiles …` still works but is **hidden** since 2026.10.5 — use **`mise dot …`**. The old spellings `mise bootstrap launchd|systemd|macos-defaults` **warn** (since 2026.10.4, removed **2027.10.4**) — use `macos launchd-agents`, `linux systemd-units`, `macos defaults`.

**Modules and `mise bootstrap unapply` (2026.9.13).** A *module* is a configuration environment — `~/.config/mise/config.<name>.toml` (or `mise.<name>.toml` in a bootstrap project) — selected per machine via `~/.config/mise/miserc.local.toml` `env = ["ssh", "gpg"]` (replaces a shared `miserc.toml` list and stays local under `--adopt`) or `mise -E ssh,gpg bootstrap` (replaces the selection for one run) (per-host `mise_env` for remotes). Later envs in the list win for the same key. To retire one: remove it from `env`, **keep its file on disk**, then:

```bash
mise bootstrap unapply ssh --dry-run
mise bootstrap unapply ssh gpg --yes
```

Removal is planned from the current config *with vs. without* the named envs (not from run history): managed files, directories, user services, systemd user units, and dotfile entries/edits it contributed are removed, unless still declared elsewhere (an `absent` declaration does not protect). Changed targets are skipped unless `--force`; dirs are removed only if empty. Packages, repos, and Compose projects need separate cleanup (the output says how); system services are out of scope. `mise bootstrap plan --json` reports `origin.config` / `origin.environment` per resource.

`--only` / `--skip` are mutually exclusive, repeatable or comma-separated. Parts: `accounts`, `plugins`, `packages`, `files`, `ssh` (2026.11.16), `services`, `firewall`, `compose`, `repos`, `dotfiles`, `mise-shell-activate`, `macos-defaults`, `macos-launchd-agents`, `macos-launchd-daemons` (2026.11.15), `linux-systemd-units`, `user`, `tools`, `settings` (2026.11.8), `task`, `final-hook`. The short aliases `shell`, `defaults`, `launchd`, `systemd` **warn** since 2026.10.4 (removed **2027.10.4**).

**Leave out an inherited entry: `skip = true` (2026.12.16).** A higher-precedence file (e.g. `config.local.toml`) drops one entry a lower config declares; mise then neither installs, changes, starts, nor removes what it names (`state = "absent"` removes it), and status/plan omit it.

```toml
[bootstrap.packages]
"apt:docker.io" = { skip = true }     # same key as the inherited entry
[bootstrap.services.nginx]
skip = true                           # no other keys needed
```

- Works in `packages`, `files`, `directories`, `repos`, `services`, `compose`, `linux.systemd.units`, `macos.launchd.agents`/`daemons`. Elsewhere (users, SSH, firewall, ...) it is **not** a key (on users and SSH hosts mise warns `unknown field` and keeps the entry); dotfiles use `enabled = false`.
- References to a skipped entry (`notify`, Compose `depends_on`) are ignored; entries that need it are not skipped for you.
- A prefixed `"apt:jq"` also skips an unprefixed `jq` that would install through apt. `packages prune` keeps a skipped package (keep its `names` on the skip if it was the only declaration), and naming it in `packages apply apt:jq` still installs it.
- `os` on a files/directories/packages skip (and `env` on packages) limits where the skip applies.

**Execution order (25 steps — `https://mise.jdx.dev/bootstrap.html#how-it-runs`):**

1. `settings` — only `[bootstrap.settings.host]` hostname and timezone (2026.12.15)
2. `accounts` — `[bootstrap.users]` / `[bootstrap.groups]` (Linux, and macOS since 2026.11.16)
3. `plugins` — vfox plugins acting as package managers
4. `files` with `phase = "pre-packages"`
5. `packages` — `pre-packages` hook → `[bootstrap.apt.sources]` / `[bootstrap.dnf.repos]` → built-in-manager entries → `post-packages` hook
6. remaining `files` / `directories`
7. `ssh` — `[bootstrap.ssh]` authorized keys and `~/.ssh/config` Host entries (2026.11.16)
8. `services` (except user services with `requires_tools = true`)
9. `firewall` — `[bootstrap.linux.firewall]` / `[bootstrap.macos.firewall]` (2026.11.16)
10. `compose` — Docker Compose projects
11. `repos` — `[bootstrap.repos]` git checkouts
12. `dotfiles` — `[dotfiles]` / `[dotfile_groups]` (same as `mise dot apply`), except `requires_tools = true` entries
13. `mise-shell-activate` — shell rc activation snippets
14. `macos-defaults` (`[bootstrap.settings.macos.*]`, incl. `login_items`)
15. `macos-launchd-agents`
16. `macos-launchd-daemons` (2026.11.15)
17. `linux-systemd-units`
18. `user` — `[bootstrap.user]` login shell
19. `tools` — `mise install`, plus `[bootstrap.tools.<account>]` (2026.11.16)
20. `dotfiles` entries with `requires_tools = true` (2026.12.19; runs even with `--skip tools`)
21. plugin `packages` (if any package comes from a plugin manager, the `post-packages` hook runs **here** instead of after step 5)
22. `settings` — `[bootstrap.settings.git]` and `[bootstrap.settings.<plugin>]` through settings plugins (2026.11.8, experimental — see [Settings Plugins](#settings-plugins-bootstrapsettings-experimental))
23. user `services` with `requires_tools = true` (runs even with `--skip tools`)
24. `task` — `mise run bootstrap` (if defined; in a monorepo, the root's `//:bootstrap` task, 2026.11.11)
25. `final-hook` — `[bootstrap.hooks.final]`

The secrets preflight also covers `[dotfiles]` `mode = "template"` entries (not `requires_tools` ones, which render at step 20 with earlier changes already applied). Bootstrap offers to install `git` and `ssh` before cloning on a fresh machine (2026.10.6). History checkpoints are recorded only when at least one file is tracked or history already exists.

Each phase is runnable on its own: `mise bootstrap packages apply`, `mise bootstrap macos defaults apply`, `mise bootstrap linux systemd-units apply`, `mise bootstrap repos update`, `mise bootstrap user apply`, etc. `mise bootstrap packages brew tap|untap` manages third-party Homebrew taps; `mise bootstrap packages import|prune|upgrade|use` syncs brew formulae; `mise bootstrap repos exec` runs a command across checkouts.

> System-package installs are gated by `[settings.system_packages]` (`sudo`, `managers`, **`elevate_with`** — since 2026.10.9 mise falls back from `sudo` to `run0` (systemd 256+) then `doas`; **global config only** since 2026.10.20 (a project value is ignored with a warning); `elevate_with = ""` means never elevate (2026.10.22, e.g. Termux); pin one with `elevate_with = "run0"` / `MISE_SYSTEM_PACKAGES_ELEVATE_WITH`; **`ostree`** — on Fedora Atomic/rpm-ostree hosts `"error"` (default) or `"layer"`, which uses `rpm-ostree install --idempotent --allow-inactive`, shows `pending reboot`, skips pins, and fails `upgrade` with a hint). **`pacman_full_upgrade`** (2026.12.16, default `false`) — runs `pacman -Syu --noconfirm` wherever mise would run the partial `pacman -Sy` (`apply --update` with something missing, `upgrade`, missing databases), also for `aur:`; an attended run without `--yes` asks first. The related `system_deps` setting (`prompt` default, `auto`, `warn`, `ignore`) controls how vfox `PLUGIN.systemDependencies` are surfaced — `prompt` falls back to `warn` non-interactively, and detection never fails an install.

### `[bootstrap]` Configuration

```toml
# ⚠️ config_roots is DEPRECATED (2026.9.4; hidden from help, removal 2027.3.3) — emits a warning.
# Migrate each bundle to a conf.d FOLDER fragment (~/.config/mise/conf.d/<name>/mise.toml, 2026.9.14),
# which is its own config root and keeps the module's files beside it.
[bootstrap]
config_roots = ["bundles/*"]
dotfile_groups = ["home", "zsh"]   # 2026.10.3: which [dotfile_groups] apply on THIS machine
                                   # (unset = all groups; a more-local list replaces others)

# System packages — managers: apk: apt: aur: brew: brew-cask: choco: dnf: flatpak: flatpak-user:
#   macos-app: macports: mas: nix: pacman: scoop: snap: winget: zypper:
[bootstrap.packages]
# 2026.11.6: UNPREFIXED keys install through exactly ONE available manager — the first of
# system_packages.prefer, else the distro manager (apt/dnf/pacman/zypper/apk) → brew → winget → scoop → choco.
# No fallback: a failed install is an error. `names` overrides the package name per manager.
git = "latest"
openssl = { names = { apt = "libssl-dev", dnf = "openssl-devel" } }
# 2026.11.11: MacPorts (macOS; never runs `port selfupdate`, doesn't install MacPorts, no version pins,
# no import/prune; --update runs `port sync` first; NOT in the unprefixed order unless listed in prefer)
"macports:ripgrep" = "latest"
"macports:bc" = { state = "absent" }
"apt:build-essential" = "latest"
"apt:gcc:arm64" = "latest"          # 2026.10.9: apt keys may carry an :arch qualifier
"dnf:@development-tools" = "latest" # 2026.10.9: dnf groups
"snap:node" = { channel = "22/stable", classic = true }   # 2026.10.10: snap (pins skipped — declare a
                                    # channel; --update has no effect; uses sudo)
"apk:curl" = "*"                    # Alpine apk (version: "@2.45.2-r0" form)
"brew:postgresql@17" = "latest"     # resolves formula aliases such as `openssl`
"brew-cask:firefox" = "latest"      # app-bundle casks, no local Homebrew required
"brew-cask:1password" = { version = "latest", appdir = "/Applications" }   # 2026.10.0 per-cask appdir
                                    # (overrides MISE_BREW_CASK_OPT_APPDIR; install/upgrade only — never
                                    #  moves existing apps; first install won't replace an app unless adopt = true)
"flatpak:org.gimp.GIMP" = "latest"  # system-scoped
"flatpak-user:org.gimp.GIMP" = "latest"   # 2026.8.3+ per-user scope; both may coexist
"mas:497799835" = "latest"          # Mac App Store apps by ADAM ID
"aur:yay-bin" = "latest"            # 2026.9.2+ Arch User Repository via yay (preferred) or paru
"winget:Microsoft.PowerShell" = "latest"  # 2026.9.3+ Windows, exact package ID
"nix:ripgrep" = "latest"            # 2026.9.4+ Linux/macOS, applied through your Nix profile
"scoop:extras/vscode" = "latest"    # 2026.9.12+ Windows, adds the bucket if missing
"zypper:gcc" = "latest"             # 2026.9.12+ openSUSE / SLE

# 2026.9.11+ macOS .app from a vendor/internal download.
# version, url, sha256, artifact are ALL required — "latest" is rejected.
[bootstrap.packages."macos-app:example"]
version = "1.2.3"
url = "https://example.com/Example-{{version}}.dmg"
sha256 = "…"
artifact = "Example.app"

# 2026.11.15: a macos-app from an official Homebrew cask — no brew binary or prefix needed. `.app` bundles
# only; needs a published checksum and no dependencies; can't combine with version/url/sha256/artifact
"macos-app:figma" = { cask = "figma", os = "macos" }

# Table form with version + [tools]-style os selectors (2026.8.4+).
# Platform-incompatible packages surface as unavailable instead of aborting the run.
"brew-cask:font-hack-nerd-font" = { version = "latest", os = ["macos", "linux"] }

# 2026.9.4+ `env` selector gates an entry on the active mise environment
"apt:postgresql-client" = { version = "latest", env = ["ci", "staging"] }
"pacman:libreoffice-fresh" = { state = "absent" }   # declare removal — apt (2026.12.15), pacman, scoop, snap,
                                    # zypper, macports (and dnf on rpm-ostree with ostree = "layer") remove;
                                    # other managers just report drift. apt runs `apt-get remove` (keeps
                                    # config) and removes nothing if other packages would go too
"brew:acme/tools/widget" = { options = ["with-extras"] }   # 2026.12.9: formula options; always built from source
# 2026.10.20: Chocolatey (Windows, choco.exe on PATH; skipped elsewhere). apply/upgrade need an ELEVATED
# terminal (mise doesn't bypass UAC). Pins must match Chocolatey's version string exactly; reboot exit
# codes 1641/3010 count as success. No state = "absent", import, or prune — deleting an entry leaves it.
"choco:git" = "latest"
"choco:visualstudio2022buildtools" = "117.12.0"

# 2026.10.9: third-party apt sources (deb822 file in /etc/apt/sources.list.d/mise-<name>.sources, key
# inline; apt ≥ 2.4). `apt-get update` runs once when sources change. Deleting an entry leaves the
# file; `name = { state = "absent" }` removes the one mise wrote (2026.12.15).
# A declared source REPLACES an already-installed package from elsewhere (pin a version or use an
# :arch key to opt a package out). PPAs only on Ubuntu / distros setting UBUNTU_CODENAME.
[bootstrap.apt.sources]
git-core = { ppa = "git-core/ppa" }
[bootstrap.apt.sources.docker]
uris = "https://download.docker.com/linux/ubuntu"
components = "stable"                 # default "main"; suites default = codename; also architectures
key = "https://download.docker.com/linux/ubuntu/gpg"
fingerprint = "9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88"

# 2026.10.10: Fedora COPR repos (writes what `dnf copr enable` would; never disables one)
[bootstrap.dnf.repos]
ghostty = { copr = "scottames/ghostty" }
caddy = { copr = "@caddy/caddy" }

[bootstrap.brew]
adopt = true                        # adopt existing app bundles globally (per-cask: adopt = true)
homebrew_metadata = true            # 2026.10.20, default false, Apple Silicon only: write Homebrew's cask
                                    # metadata after install so Homebrew owns the cask from then on (mise's
                                    # apply/upgrade/prune skip it; status --json reports managed_by, 2026.10.25).
                                    # Not for third-party-tap casks or a custom appdir.
taps = { "homebrew/cask-fonts" = "https://github.com/homebrew/homebrew-cask-fonts" }

# Secret inputs — stable logical names; fnox owns providers/auth
[bootstrap.secrets]
service_token = "EXAMPLE_SERVICE_TOKEN"
npm_token = { env = "SEED_NPM_TOKEN", fnox = "NPM_TOKEN" }   # 2026.12.10: `env` wins when set, else `fnox get`
                                    # (only when a template uses it; also fnox_profile)

# Privileged files and directories
[bootstrap.files."/etc/example.conf"]
content = 'token={{ secret(name="service_token") }}'
template = true
owner = "root"
group = "root"
mode = "0644"
notify = ["example"]
phase = "pre-packages"   # 2026.9.5+ — converge this file BEFORE packages install
                         # (also valid on [bootstrap.directories])
on_change = "sudo systemctl daemon-reload"   # 2026.12.16: string or list, run after mise changes the
                         # entry (files and directories) — rules below this block
os = "linux"             # 2026.10.5: string or list; entries for other platforms are skipped

# 2026.9.13+: targets may start with ~/ (a file you own in $HOME needs no sudo)
[bootstrap.files."~/.config/app/conf.ini"]
source = "files/app.ini.tmpl"
template = true
remove_empty = true      # an empty/whitespace render REMOVES the target (only with template = true)

# Permissions-only: omit source/content, declare mode/owner/group — manages just those, in place
[bootstrap.files."/etc/ssl/private/site.key"]
mode = "0600"
owner = "root"

[bootstrap.files."~/.oldrc"]
state = "absent"

# 2026.11.8: keep ONE marked block in a file mise doesn't own (between `# >>> mise:dev >>>` markers;
# appended if missing, file created if absent; the rest is untouched). Works with template, os, notify,
# owner, group, mode — NOT with source, content, replace, remove_empty, or state = "absent".
# One block per entry; removing a block is manual.
[bootstrap.files."/etc/hosts"]
id = "dev"
block = """
127.0.0.1 dev.local
127.0.0.1 api.local
"""
# 2026.11.10: `permissions` is accepted as another name for `mode` on files/directories (set only one)
# 2026.11.16: `owner`/`group` also take a numeric ID ("450"); existence is checked when the files step
# runs, so accounts created by [bootstrap.users], packages, or pre-packages hooks work

# Accounts (Linux; macOS since 2026.11.16 via dscl/dseditgroup) — converge BEFORE the files that
# reference them; UID/GID collisions fail closed
[bootstrap.users.deploy]
groups = ["docker", "www-data"]
state = "present"                   # or "absent"
subuids = { start = 1000000, count = 2097152 }   # 2026.12.15, Linux: the user's ONLY /etc/subuid range (other
                                    # lines are removed); also subgids. Run `podman system migrate` after a change
# macOS: uid/gid REQUIRED on create (below 500 is Apple's; an existing account's ID is never changed);
# `hidden = true` (macOS only); new accounts have no password, aren't admins, home /var/empty if unset;
# system, exclusive_groups, move_home, remove_home are errors on macOS

[bootstrap.groups.deploy]
state = "present"

# Services — running/stopped, enabled/disabled, masked
[bootstrap.services.nginx]
state = "running"
enabled = true

# 2026.11.10: state = "unchanged" manages ONLY boot/login enablement — never starts or stops it
# (e.g. a login manager that would replace the console you're provisioning from); notify doesn't restart it
[bootstrap.services.greetd]
state = "unchanged"
enabled = true
# full field set: builtin, command, description, enabled, environment, masked,
#                 on_change, requires_tools, restart, scope, state, working_directory

# 2026.10.20: an EXISTING systemd user unit — scope = "user" with neither command nor builtin, managed via
# `systemctl --user` (no root; .service implied, .socket/.timer work). Only state/enabled/masked allowed.
# A missing unit or no user manager shows `unknown` and apply fails. Linux only: on macOS/Windows such an
# entry makes a full `mise bootstrap` FAIL — keep it in a Linux-only config.
[bootstrap.services.gnome-keyring-daemon]
scope = "user"
state = "running"
enabled = true

# `builtin` selects a mise-provided service: "history-watch" (dotfiles history watcher)
# or "tool-update" (2026.10.4: hourly global tool auto-updates)
[bootstrap.services.mise-history]
builtin = "history-watch"
[bootstrap.services.mise-tool-update]
builtin = "tool-update"

# Docker Compose projects (Compose v2 only) — convergence compares live container
# runtime and health against the rendered Compose model.
# 2026.10.3+: text fields are Tera-rendered in the declaring config's context
# ({{ config_root }}, {{ env.X }}); enum fields must be literal; exec() is unavailable.
[bootstrap.compose.observability]
project_dir = "{{ config_root }}/compose"   # REQUIRED, absolute after rendering (there is no `path` key)
files = ["docker/observability.yml"]
env_files = ["{{ config_root }}/compose/.env"]
state = "running"                   # running | stopped | absent
pull = "missing"                    # always | missing | never
wait = true
# also: project_name, profiles, services, oneshot, build (auto|always|never), recreate,
#       wait_timeout, timeout, remove_orphans (true), renew_anonymous_volumes, down_volumes,
#       down_images (local|all), sudo, command, engine_command, depends_on

# Linux firewall — nftables / firewalld / UFW
[bootstrap.linux.firewall]
backend = "auto"
state = "enabled"
default_incoming = "deny"
default_outgoing = "allow"
# allow_lockout = true              # required to set default-deny with no covering allow rule
# exclusive = true                  # remove undeclared rules (default: keep them, ordered after declared ones)
# 2026.12.15: apply also enables and starts the firewall's boot unit; a stopped or disabled one is drift

# 2026.11.16: macOS application firewall (socketfilterfw); shares `mise bootstrap firewall status|apply`
[bootstrap.macos.firewall]
state = "enabled"                   # enabled | disabled
# block_all / stealth_mode / allow_signed / allow_signed_downloaded: left alone when omitted
allow_lockout = false               # over SSH, settings that would block Remote Login are refused unless true
[bootstrap.macos.firewall.apps]
"/opt/homebrew/bin/node" = "allow"  # allow | block | absent

[[bootstrap.linux.firewall.rules]]
name = "https"
port = 443
protocol = "tcp"
action = "allow"

# Declarative git checkouts (keys may be relative paths, resolved against the project root).
# Keys (2026.10.9), url and ref (2026.10.13) accept {{ vars.* }} / {{ env.NAME }} templates
# ([env]-table values are not available).
[bootstrap.repos]
"~/src/dotfiles" = { url = "git@github.com:jdx/dotfiles.git", ref = "main" }
"{{ vars.repos_dir }}/large" = { url = "https://github.com/org/large.git", filter = "blob:none", depth = 1 }
#   2026.10.13: depth / filter / submodules apply to the FIRST clone only
"~/src/project.git" = { url = "git@github.com:example/project.git", bare = true,
                        config = "remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*" }
#   2026.12.10: bare clone (not with ref/submodules); config = string or list, FIRST clone only
"~/src/private" = { url = "git@github.com:example/private.git", optional = true }
#   2026.12.4: optional = true — a Git clone/update failure warns and the run continues (retried next
#   run). Covers Git failures only: a dirty checkout or a different origin still stops the run. A failed
#   update rolls back to the previous branch+commit; a partial clone is marked unfinished (`differs`).

# Shell activation snippets written into rc files (marker-delimited).
# Modes: "activate" | "shims" | "auto" (2026.10.5: activate in interactive fish, shims otherwise).
# Shortcut keys zsh/bash (never write ~/.zshenv), zshenv; table form { enabled = true, mode = "shims" }.
[bootstrap.mise_shell_activate]
zprofile = "shims"
zshrc = "activate"
fish = "auto"

# macOS preferences — 2026.11.8 spelling [bootstrap.settings.macos.*] (the old [bootstrap.macos.dock|finder|
# keyboard|trackpad|defaults|defaults_entries|login_items] still works: deprecated, warns from 2027.5.0,
# removed 2028.5.0; the new spelling wins when both set a key; mise < 2026.11.8 IGNORES the new spelling)
[bootstrap.settings.macos.dock]
autohide = true
orientation = "left"
tilesize = 48
apps = ["/Applications/Ghostty.app", "/Applications/Firefox.app"]   # 2026.9.6+

[bootstrap.settings.macos.finder]
show_pathbar = true

[bootstrap.settings.macos.keyboard]
key_repeat = 2
initial_key_repeat = 15

[bootstrap.settings.macos.trackpad]
tap_to_click = true

# 2026.10.9: macOS Login Items (applied by `mise bootstrap macos defaults apply`)
[bootstrap.settings.macos.login_items]
apps = ["/Applications/Ghostty.app", "~/Applications/X.app"]
exclusive = false                 # true = remove undeclared login items (default: additive)

# …or raw user defaults by domain
[bootstrap.settings.macos.defaults]
"com.apple.finder" = { AppleShowAllFiles = true }

# 2026.9.5+ superset of the defaults table — adds host/path targeting
[[bootstrap.settings.macos.defaults_entries]]
domain = "com.apple.finder"
key = "AppleShowAllFiles"
value = true
# host = "currentHost"
# path = "~/Library/Preferences/com.example.plist"
# scope = "system"                # 2026.11.16: /Library/Preferences via sudo (default "user";
                                   # can't combine with host = "currentHost")

# 2026.11.16: macOS host settings (applied in the macos-defaults step; https://mise.jdx.dev/bootstrap/macos-host.html)
[bootstrap.settings.macos.power]   # keys are `pmset -a` settings; bools become 1/0
sleep = 0
autorestart = true
[bootstrap.settings.macos.spotlight]
indexing = false                   # sudo mdutil -a -i off — machine-wide
[bootstrap.settings.macos.expect]  # CHECK-ONLY: after applying everything else the run fails with fix steps
filevault = false                  # (plan --detailed-exitcode fails too; a dry run only warns)
auto_login = true                  # user name | true (the bootstrapping user) | false
screen_lock = false

# 2026.11.16: headless Command Line Tools install via softwareupdate, before package-manager plugins and
# system packages; ignored off macOS; `--skip packages` skips it.
# mise bootstrap macos command-line-tools status [--missing] [--json] | apply [-n]
[bootstrap.macos]
command_line_tools = true

# 2026.11.16: restart_when on [bootstrap.services], systemd units (not timers), launchd agents/daemons —
# wait before a restart until the command succeeds (sh -c, output discarded). Defaults: timeout 15m,
# interval 10s, on_timeout "fail" (or "skip" → stays pending until the next apply). A bare string works.
# restart_when = { run = "! pgrep -f Runner.Worker", timeout = "15m", interval = "10s", on_timeout = "skip" }

# 2026.11.15: system LaunchDaemons — same keys as agents (absolute paths; ~ not expanded) plus
# user, group (names), requires_paths. /Library/LaunchDaemons/dev.mise.<name>.plist, root:wheel 0644.
# The `user` must exist before apply; `unapply` doesn't remove daemons.
# mise bootstrap macos launchd-daemons status [--json] [--missing] | apply [-n] [-y] [--force-restart]
[bootstrap.macos.launchd.daemons.ci-runner]
program = "/opt/ci/run.sh"
user = "ci"

# Services (launchd on macOS, systemd on Linux) — launchd agents STAY under [bootstrap.macos]
[bootstrap.macos.launchd.agents.my-sync]
program = "~/.local/bin/my-sync"
args = ["--watch"]
run_at_load = true
start_calendar_interval = { hour = 3, minute = 30 }
process_type = "Background"   # 2026.9.12+ → launchd ProcessType:
                              # Background | Standard | Adaptive | Interactive
                              # misspellings are REJECTED at config time
nice = 10                     # -20..20
low_priority_io = true        # 2026.12.1: LowPriorityIO (throttle disk I/O only); agents and daemons
abandon_process_group = true  # 2026.12.1: AbandonProcessGroup — background children survive the job exiting
keep_alive_on_failure = true  # KeepAlive = { SuccessfulExit = false }; not with keep_alive
start_on_mount = true         # 2026.12.8: StartOnMount — run on every filesystem mount
# keep_alive_crashed = true   # 2026.12.19: KeepAlive.Crashed — restart only after a crash signal, not an
                              # error exit; not with keep_alive
# keep_alive_path_state = { "~/.local/state/x/active" = true }   # 2026.12.11: KeepAlive.PathState (true = while the
                              # path exists); not with keep_alive; daemons need absolute paths
# 2026.11.6: SoftResourceLimits / HardResourceLimits — keys core, cpu (s), data, file_size, memory_lock,
# number_of_files, number_of_processes, resident_set_size, stack (bytes); soft must not exceed hard
soft_resource_limits = { number_of_files = 10240 }   # launchd starts agents with a soft limit of 256
hard_resource_limits = { number_of_files = 65536 }

# 2026.10.20: LaunchEvents, keyed by stream then an event name you choose (launchd's property case;
# quote stream names with dots; no TOML datetimes; strings templated, ~ not expanded). The program must
# consume the stream with xpc_set_event_stream_handler — this is not a general notification hook.
[bootstrap.macos.launchd.agents.usb-handler]
program = "~/.local/bin/device-handler"
[bootstrap.macos.launchd.agents.usb-handler.launch_events."com.apple.iokit.matching".apple-usb]
IOProviderClass = "IOUSBHostDevice"
idVendor = 1452
IOMatchLaunchStream = true

[bootstrap.linux.systemd.units.my-sync]
description = "sync files"
exec_start = "~/.local/bin/my-sync --watch"
exec_start_pre = ["-~/bin/check"]    # 2026.9.13: also exec_start_post, exec_stop_post (service-only lists;
                                     # ~ expansion keeps systemd prefixes like "-")
part_of = ["graphical-session.target"]   # 2026.9.13: before, binds_to, part_of, conflicts ([Unit] lists)
restart = "on-failure"
type = "simple"
remain_after_exit = false
private_tmp = true
# start = true (default); state = "absent" stops, disables, and deletes both
# dev.mise.<name>.service and dev.mise.<name>.timer (2026.10.5)

# systemd user TIMERS (2026.7.7+) — rendered as .timer units
[bootstrap.linux.systemd.units.dotfiles-maintain-timer]
unit = "dotfiles-maintain"   # bare key → dev.mise.dotfiles-maintain.service
on_calendar = "daily"
persistent = true

# Converge the login shell (tries `sudo -n chsh`, then your own chsh; updates /etc/shells when needed)
[bootstrap.user]
login_shell = "fish"   # 2026.10.17: a bare NAME (resolved after packages install: PATH without shims,
                       # then /opt/homebrew/bin, /usr/local/bin, linuxbrew, /usr/bin, /bin) or an
                       # absolute path like "/bin/zsh"; relative paths are ignored with a warning.
                       # Rendered as a template (no exec()). Under sudo, changes SUDO_USER's shell.

# Lifecycle hooks — run may be a string or an array; run_windows too (2026.10.18); all honor --dry-run
# Phases: pre-packages, post-packages, pre-repos, post-repos, pre-dotfiles, post-dotfiles,
#         pre-defaults, post-defaults, pre-user, post-user, pre-tools, post-tools, final
#         (underscore spellings like pre_packages also accepted). Hooks from all config files are
#         combined, global first. Skipped by --no-hooks / MISE_NO_HOOKS / safe mode. Only
#         `mise bootstrap` (and `mise dot apply` for the *-dotfiles hooks) runs them.
[bootstrap.hooks.pre-packages]
run = "softwareupdate --install-rosetta --agree-to-license"
[bootstrap.hooks.post-tools]
run = [
  "mise exec -- corepack enable",
  "mise exec -- rustup component add rustfmt clippy",
]
[bootstrap.hooks.post-defaults]
description = "Restart the Dock"   # 2026.10.22: printed instead of the command
run = "killall Dock || true"

[tools]
node = "lts"                        # Node.js 26 since 2026.10.22
python = "3.12"

# Custom task — the last app-level step, after tools install
[tasks.bootstrap]
run = "gh auth status || gh auth login"
```

> **`on_change` on files and directories (2026.12.16):** commands run like hooks (inline shell, as the user running mise — add `sudo` yourself), after all files of the phase are written and before services (so before `notify` reloads/restarts). Entries listing the same command run it once. A command stays pending until it succeeds: the first failure stops the run, and the next apply reruns the entry's whole list even though the file is unchanged, so make commands safe to repeat. `--no-hooks`, `no_hooks`, and safe mode leave them pending (their dry runs print none). A `state = "absent"` entry can use it. `on_change` in `[bootstrap.services]` is a different key (what a notification does).

> **macOS sandboxed apps:** preferences live in the app's container. For an installed app that was never launched, mise writes nothing, applies everything else, then exits non-zero listing what it couldn't write — open the app once (e.g. `open -gj -b <id>` in a `pre-defaults` hook). The terminal may need Full Disk Access.

> 🔴 **String values in `[bootstrap.settings.macos.defaults]` and `defaults_entries` are Tera templates since 2026.12.8.** Wrap a literal `{{` or `{%` in `{% raw %}…{% endraw %}` (window geometry such as `{{0, 0}, {800, 600}}` stays literal).

> **Shared setup repos:** `mise bootstrap --adopt` runs the shared `bootstrap` task after restoring files, but later `mise dot pull` / the history watcher restore files **without** running setup — run `mise bootstrap` again (`mise dot status` reminds you until a complete bootstrap has run).

Declarative steps converge idempotently; the `bootstrap` **task runs every invocation** (write it to be idempotent). Hooks stop bootstrap on failure and run in the current process environment (`[env]` is not set; a `mise` started by a hook keeps the `-E` selection and gets `MISE_ENV`, 2026.12.17). Unpinned `[bootstrap.repos]` entries are never pulled by a plain apply — use `mise bootstrap repos update` for the explicit fetch + fast-forward. Switching a systemd unit name between service and timer stops/disables/removes the stale sibling.

**More bootstrap behavior:** `mise bootstrap --self-update` updates mise first, then re-runs bootstrap with the new binary (2026.11.11; skipped by `--dry-run`, and a failed update fails the apply) · `mise bootstrap status --last-applied` reads `/var/db/mise/bootstrap/last-applied.json` (macOS), `/var/lib/mise/bootstrap/last-applied.json` (Linux), or `$MISE_STATE_DIR/bootstrap/last-applied.json` — mise version, time, user, envs, config hash, parts, source commit, per-kind counts (2026.11.16) · hook `exec()` is disabled in dry runs · `mise bootstrap plan` lists repositories (`create`/`update`/`unchanged`/`unknown`) and hooks (a `run` action) (2026.11.8) · `mise bootstrap packages prune` keeps runtime dependencies of declared formulae, and third-party-tap formulae pour tap bottles and download from private GitHub releases (2026.11.11) · brew source builds start from a clean environment (2026.11.8) · `[bootstrap.users]` / `[bootstrap.groups]` are not labelled experimental (schema, 2026.11.13).

#### Plugins (`[bootstrap.plugins]`)

Declares the package manager and settings plugins that step 3 installs (`mise bootstrap plugins status [--missing] | apply [--dry-run]`).

```toml
[bootstrap.plugins]
vscode = "https://github.com/example/mise-vscode-extensions#v1.2.0"   # #<branch|tag|sha>
# subdirectory: "git::<url>//<dir>?ref=<ref>"

# 2026.12.17, experimental: follow tagged releases
[bootstrap.plugins.ps5-config]
url = "git::https://github.com/example/mise-plugins.git//ps5-config"   # must not name a ref
version = "0.3"                  # "latest", a version, or a prefix
version_prefix = "ps5-config-v"  # when one repo tags several plugins
```

- An installed plugin whose URL, subdirectory, or ref differs from its entry shows `differs` and is reinstalled by `apply`, **discarding local changes** (2026.12.16). New commits on a branch don't count; use `mise plugins update`.
- **Locking (2026.12.16):** with a `mise.lock`, a tag pin or `version` entry records the commit, and `apply` installs that commit even if the tag moves. This writes `lockfile_version = 8`, unreadable by older mise. Branches and unpinned entries aren't locked. In locked mode a `version` entry with no lock entry is refused.
- `version` entries: `mise outdated` lists them as `plugin:<name>`, `mise upgrade` moves them, `--bump` raises `version` at its written precision. `mise upgrade --pr` leaves them alone and `minimum_release_age` doesn't apply.
- Plugins see `PATH`, shims, global tools, and the config's `[env]` (2026.12.17), not project tools. Package manager hooks get `ctx.update = true` on `--update` and every upgrade (2026.12.19).

#### Settings Plugins (`[bootstrap.settings]`, Experimental)

Added **2026.11.8**; needs `experimental = true` (or `MISE_EXPERIMENTAL=1`). A settings plugin applies one program's or desktop's settings (e.g. a distro's appearance settings) from `[bootstrap.settings.<plugin>]`; mise compares the declared values with what the plugin reports and writes only the differences. Which keys exist is up to the plugin:

```toml
[bootstrap.settings.desk.appearance]
blur = true
blur_strength = 4
```

```bash
mise bootstrap --only settings --dry-run     # "mise would set desk: appearance.blur false -> true"
mise bootstrap settings status [--missing]   # --missing exits 1 when a value drifted or a plugin can't run
mise bootstrap settings apply [--dry-run]
```

- These commands **don't install plugins** — run `mise bootstrap plugins apply` first (or `--only plugins,settings`). Plugins come from `[bootstrap.plugins]`, `mise plugins install bootstrap-settings:<name> <git-url>` (the `bootstrap-settings:` type prefix), `mise plugins link`, or a system dir (`/usr/share/mise/plugins`, then `$MISE_SYSTEM_DATA_DIR/plugins`; `MISE_SYSTEM_PLUGINS_DIRS` replaces the list). A user-installed plugin overrides a system one of the same name.
- Sections merge across config files key by key (more local wins); `desk_plugin`/`desk-plugin` name the same plugin, and `appearance = { blur = true }` equals `"appearance.blur" = true`. A quoted key that continues another with a dot (`"com.example"` and `"com.example.overlay"`) stays separate, so `appearance = false` in a local file does not remove `appearance.blur` (2026.12.19). `SettingsRead` gets `ctx.declared` (the declared value per key, 2026.12.19), so a key can be a readable name and its value the real identifier. Independent config roots that set one key to different values make mise **refuse** to apply settings.
- A section for a plugin that isn't installed, can't run, or targets another OS is **skipped** (listed in `bootstrap: follow-up`; another-OS sections don't count toward `--missing`), so one config can hold every platform's settings.
- `mise bootstrap status` and `plan` check only the built-in `host` section (2026.12.15), not plugin or git settings — use `settings status` for drift.
- `[bootstrap.settings.macos]` is **built in** (not a plugin; no plugin may be named `macos`, `git`, or `host`) and holds the macOS preferences applied by the `macos-defaults` part.

#### Git Config (`[bootstrap.settings.git]`)

Added **2026.11.15**, **stable** (built in, unlike settings plugins; `git` is a reserved plugin name). Sets individual keys in your **global** Git config during the `settings` step; `git` comes from `PATH` or global `[tools]`. Docs: `https://mise.jdx.dev/bootstrap/git-config.html`.

```toml
[bootstrap.settings.git]
init.defaultBranch = "main"
pull.rebase = true
safe.directory = ["/srv/app"]          # arrays set multi-valued keys; [] removes the key

[bootstrap.settings.git.url."git@github.com:"]
insteadOf = "https://github.com/"
```

```bash
mise bootstrap settings status git [--missing]
mise bootstrap settings apply git --dry-run
```

Keys that look like credentials print as `(hidden)`.

#### Host Settings (`[bootstrap.settings.host]`)

Added **2026.12.15**, **stable** (built in). Sets the hostname and timezone as the **first** bootstrap step; both keys are optional. Docs: `https://mise.jdx.dev/bootstrap/host.html`.

```toml
[bootstrap.settings.host]
hostname = "{{ bootstrap.host.name }}"
timezone = "UTC"                         # IANA name
```

- Linux uses `hostnamectl`/`timedatectl`; macOS uses `scutil` (HostName, LocalHostName, ComputerName) and `systemsetup`. Both need sudo. Windows fails.
- Check drift with `mise bootstrap settings status host`, or in `mise bootstrap status`/`plan`. `--skip settings` leaves it out.
- Run locally, `bootstrap.host.name` is the current hostname, so the template above changes nothing. On the run that renames a host, later templates still see the old name.
- On cloud images set cloud-init's `preserve_hostname: true`, or the name reverts at reboot.

#### SSH Keys and Client Config (`[bootstrap.ssh]`)

Added **2026.11.16** (Linux and macOS; part `ssh`, after files). Docs: `https://mise.jdx.dev/bootstrap/ssh.html`.

```toml
[bootstrap.ssh.authorized_keys.deploy]          # per account
keys = ["ssh-ed25519 AAAA… ops@example"]
key_files = ["keys/ops.pub"]                     # relative to the declaring config, or ~/
mode = "ensure"                                  # ensure (add missing) | exact (replace the file)

[bootstrap.ssh.config."github.com"]
user = "git"
identity_agent = "1password"                     # path | "none" | "SSH_AUTH_SOCK" | "secretive" (macOS) | "1password"
identities_only = true
# also: hostname, port, identity_file, os
```

- `mode = "exact"` backs the old file up as `authorized_keys.mise-backup-<ts>` and has a **lockout guard**: over SSH/sudo it refuses to drop the session's own key unless you run `mise bootstrap ssh apply --force` (a full `mise bootstrap` has no override; a dry run only warns). `.ssh` is 0700, `authorized_keys` 0600.
- Client config is written between `# >>> mise:ssh >>>` / `# <<< mise:ssh <<<` markers ending in `Match all`; `Host *` entries go last. A symlinked `~/.ssh/config` is refused.
- `mise bootstrap ssh status [--json] [--missing]` · `mise bootstrap ssh apply [-n] [-y] [--force]`.

#### Tools for Other Accounts (`[bootstrap.tools.<account>]`)

Added **2026.11.16** (Linux and macOS). Installs tools **as another account** in the `tools` step — via sudo, in a clean environment, from `/`, with `--no-config`. The mise binary must be runnable by that account; status shows an `account-tool` row.

```toml
[bootstrap.tools.ci]
tools = { node = ["22", "24"], "rust[profile=minimal]" = "stable" }
env = { CARGO_HOME = "/opt/ci/cargo" }   # can't set HOME, USER, or LOGNAME
mise = "/usr/local/libexec/mise"           # 2026.12.2: absolute path of the mise this account runs
```

`mise` (2026.12.2) defaults to the mise running bootstrap. It isn't merged across files (like `tools`/`env`), must exist on every applicable host, runs only after dropping to the account's uid/gid, and setuid/setgid binaries are refused; when bootstrap runs as root, the file and every directory/link on its path must be root-owned and not group/other-writable. Tool keys may carry options (`"rust[components=rustfmt,clippy]" = "stable"`).

#### Repeated Resources (`[bootstrap.repeat]`)

Added **2026.11.16**. Stamps out N copies of resources from one template. Docs: `https://mise.jdx.dev/bootstrap/repeat.html`.

```toml
[bootstrap.repeat.runners]
for_each = "{{ bootstrap.host.vars.runners | default(value=1) }}"   # N, an array, or a template rendering a number or JSON array

[bootstrap.repeat.runners.macos.launchd.daemons."ci.runner-{{ repeat.item }}"]
program = "/opt/ci/r-{{ repeat.item }}/run.sh"
user = "ci"
```

- `for_each = N` gives items `1..N` (`0` = none); an array iterates its values; a template must render a whole number or a JSON array (`| json_encode()`). At most **1000** copies per block. Variables: `repeat.item`, `repeat.index` (from 0), `repeat.name`; `exec()` is unavailable.
- Allowed sub-sections: `files`, `directories`, `users`, `groups`, `tools`, `services`, `compose`, `repos`, `macos.launchd.agents`/`daemons`, `linux.systemd.units`. Every key and string is rendered (not `uid` or booleans); `files` `content`/`block` follow the `template = true` rule.
- Every copy needs a **unique key**; an entry written outside the block wins over a copy with the same key. **Lowering the count leaves the old resources in place.**
- A block that can't be expanded (missing or non-number/list `for_each`, a key or string that doesn't render, a copy that isn't a valid entry) **fails** `mise bootstrap`, `bootstrap plan`, and `bootstrap status` (2026.12.2); part subcommands such as `bootstrap files apply` still warn and skip it.

### Remote Bootstrap over SSH (`[bootstrap.remote]`)

Added **2026.8.2**, extended through 2026.8.11. mise archives and stages your project on each target, provisions a compatible mise binary, runs bootstrap with forwarded flags, then cleans up staging.

```toml
[bootstrap.remote]
source = "."                        # local directory archived and sent to each target
mise_env = ["production"]           # config environments to load remotely (2026.8.10+)
install_mise = true                 # persist mise on the host (default ~/.local/bin/mise)
copy_links = false                  # dereference every symlink in the archive
copy_link = ["config/secrets"]      # or dereference selected source-relative links
exclude = ["node_modules", ".git"]

[bootstrap.remote.hosts.web1]
host = "web1.internal"
user = "deploy"
port = 22
identity_file = "~/.ssh/work-laptop"
tags = ["web", "prod"]
ssh_options = ["StrictHostKeyChecking=yes"]
# per-host overrides: source, mise_env, copy_links, copy_link, exclude,
#                     install_mise, mise_bin, remote_mise, bootstrap_command, vars, health_check
vars = { runners = 4 }              # 2026.11.15: merged key by key over [bootstrap.remote] vars
```

```bash
mise bootstrap remote web1 db1          # named inventory hosts
mise bootstrap remote --all
mise bootstrap remote --tag prod        # select by tag (repeatable, matches any)
mise bootstrap remote --host deploy@10.0.0.5   # ad-hoc target
mise bootstrap remote -n                # dry-run
mise bootstrap remote --remote-env ci,dotfiles
mise bootstrap remote --install-mise=/usr/local/bin/mise
mise bootstrap remote --only packages,dotfiles --fail-fast
mise bootstrap remote --prompt-secrets --keep-staging
```

**Binary provisioning is fail-closed.** mise detects each target's OS, architecture, and Linux libc (glibc vs musl); when the local binary is incompatible it downloads the matching raw executable for the *same release* from GitHub with **minisign-verified checksums**. Custom or debug builds refuse to guess and require an explicit `mise_bin`, `remote_mise`, or `bootstrap_command`.

`--only` / `--skip` accept the same part names as local bootstrap. Other flags: `--connect-timeout`, `--force-dotfiles`, `--update`, `-y/--yes`, `-i/--identity-file`, `--port`, `--ssh-option`, `--bootstrap-command`, `--adopt`, `--source`, `--exclude`, `--copy-link(s)`, `--remote-mise`, `--mise-bin`, `--no-install-mise`, and the `--github-relay-*` flags (see [`mise ssh`](dev-tools.md#cli-commands-for-tools)). Since 2026.11.8 `mise bootstrap remote` refuses to archive `$HOME` or `/` and stops above 512 MiB or 100,000 files (`--yes` skips the checks).

**First run on a new host (2026.12.15):** `mise bootstrap remote web1 --initial-user root` is for a host that has only `root` (or `ubuntu`). It connects as that account, applies users, groups, and authorized keys, checks that the inventory `user` can log in and use sudo, then bootstraps as that user. It does nothing extra once that user works. Not with `--adopt`, `--ask-sudo-password`, or `--sudo-askpass`; `--only`/`--skip` must keep `accounts` and `ssh`.

**Per-host templates (2026.11.15):** every bootstrap template can read `{{ bootstrap.host.name }}`, `.host`, `.hostname`, `.user`, `.port`, `.tags`, `.remote`, and `.vars.<key>` (top-level `[bootstrap.remote] vars` are defaults; a host's `vars` override key by key), so one config can differ per host. The host entry is also in `MISE_BOOTSTRAP_HOST` as JSON. Remote hosts ignore `[bootstrap.remote]` themselves (a host never bootstraps other hosts). Hooks and tasks start in the 0700 staging directory, so `sudo -u other …` fails there — `cd /` first in a hook, or set `dir = "/"` on the task.

#### Fleet Applies: Parallel, Rolling, Hooks, Forwarded Secrets

Added **2026.11.16**. Docs: `https://mise.jdx.dev/bootstrap/remote.html`.

```bash
mise bootstrap remote --all --parallel 8 --max-failures 2   # --fail-fast = --max-failures 1; SSH BatchMode=yes when >1
mise bootstrap remote --tag prod --rolling --batch-size 2 \
  --health-check-local './check.sh "$MISE_REMOTE_HOST"'      # also --health-check-host/-timeout/-interval, --no-rolling
mise bootstrap remote --ask-sudo-password                   # or --sudo-askpass '<cmd>' (sh -c per host; first line = password)
mise bootstrap remote status --all [--json] [--no-fail]     # reachability, mise versions, last apply, drift (exit 1 on drift/unreachable)
mise bootstrap remote exec --tag web [--sudo] [-t] [--parallel N] -- systemctl status nginx   # nothing uploaded; host needs no mise
```

With several hosts, output lines are prefixed `host | ` and a results table shows ok/failed/skipped/unhealthy, duration, and changes. `remote status` takes drift from `mise bootstrap plan --unprivileged` on each host (`-j/--jobs`, default 4; `--timeout`, default 600s).

```toml
[bootstrap.remote.rollout]          # present ⇒ rolling by default; stops at the first failed/unhealthy batch
batch_size = 1
health_check = { local = "./check.sh \"$MISE_REMOTE_HOST\"", timeout = "10m", interval = "15s" }  # defaults 5m (max 7d) / 10s

[bootstrap.remote.hosts.mac2]
health_check = { host = "launchctl print system/dev.mise.ci-runner | grep -q running" }  # replaces the rollout check

[bootstrap.remote.hooks]            # run on the CONTROLLER, not the hosts ([bootstrap.hooks] run on hosts)
pre-run = "echo starting"
post-host = { run = "./notify.sh", description = "Notify" }   # phases: pre-run, pre-host, post-host, post-run
```

- A rolling apply ignores `--parallel`, `--max-failures`, and `--fail-fast`; `--dry-run` prints the order and checks without running them.
- Controller hooks see `MISE_BOOTSTRAP_REMOTE_{PHASE,HOSTS,HOST,DESTINATION,TAGS,OUTCOME,ERROR,FAILED_HOSTS,SKIPPED_HOSTS}`; Ctrl-C gives a hook 10s; `MISE_NO_HOOKS` and safe mode skip them.

**Forwarded secrets** — `[bootstrap.secrets]` values normally stay on the controller; forward them per host:

```toml
[bootstrap.secrets]
runner_token = "ACTIONS_RUNNER_INPUT_TOKEN"

[bootstrap.remote.forward]
cache_token = true                         # true (from the local env) | { command = "…" } | false

[bootstrap.remote.forward.runner_token]
command = "gh api -X POST repos/o/r/actions/runners/registration-token --jq .token"   # once per host; MISE_BOOTSTRAP_REMOTE_HOST set
```

Values are capped at 64 KiB; `PATH`, `IFS`, `HOME`, `MISE_ENV`, `MISE_NO_CONFIG`, `LD_*`, and `DYLD_*` can't be targets; a host running an older mise is refused; `--dry-run` sends nothing.

### Pull Mode (`mise bootstrap pull`)

Added **2026.11.16** (`--user` fixed in 2026.12.0). Instead of pushing with `bootstrap remote`, each host runs a root **LaunchDaemon** (macOS) or **systemd timer** (Linux) that fetches a pinned repo/ref and applies it with `mise bootstrap --yes`. Docs: `https://mise.jdx.dev/bootstrap/pull.html`.

```bash
sudo mise bootstrap pull install --repo https://github.com/acme/fleet.git \
  --allowed-signers /etc/mise/allowed_signers --ref main -E server --interval 30m
#   also: --mise-bin PATH, --user NAME, --self-update, --self-update-interval DUR (2026.12.2),
#         --dir DIR (MISE_BOOTSTRAP_PULL_DIR), --no-service, -n/--dry-run
sudo mise bootstrap pull install --self-update   # 2026.12.2: re-running UPDATES — only flags you give change
sudo mise bootstrap pull install --no-user --no-env --no-self-update   # negations (2026.12.2)
mise bootstrap pull status [--json]          # no root needed; `last apply:` and `changes:` lines (2026.12.2)
sudo mise bootstrap pull run [--force]       # apply now (--force retries after a failure)
sudo mise bootstrap pull uninstall [--purge]
```

- **Signed, fast-forward only.** A run applies only an **SSH-signed** commit (checked against the `allowed_signers` file — git's `gpg.ssh.allowedSignersFile` format, e.g. `ops@x namespaces="git" ssh-ed25519 AAAA…`) that **descends from the last good one** — no rollback. GPG-signed GitHub web merges are refused. Needs git ≥ 2.34, OpenSSH ≥ 8.8, and macOS or Linux with systemd.
- **On failure** it exits 1, re-checks out the last good commit, and backs off (doubling, up to 1 day); a new commit is tried at once. Runs time out after 4h.
- **Root-owned inputs:** the mise binary and every directory above it must be root-owned (`~/.local/bin/mise` fails); a local `--repo` path must be root's; private repos use root's git credentials.
- **`--user <account>`** runs the user-level parts (brew/brew-cask, per-user defaults and login items, LaunchAgents, dotfiles, shell activation, repos, tools) as that account (sets `SUDO_USER`/`SUDO_UID`/`SUDO_GID`, `MISE_BOOTSTRAP_USER`, and puts a `sudo` wrapper first on PATH). **`--self-update`** runs `mise bootstrap --self-update` per applied commit (needs a release-binary mise, not Homebrew's) and installs the newest release `self_update.minimum_release_age` allows; it updates only the service's executable.
- **Re-running `pull install` is an update (2026.12.2):** repo, ref, allowed signers, env, interval, mise binary, user, and self-update are kept unless you give a flag; `--repo` and `--allowed-signers` are required only the first time (kept signers must still match the digest in `pull.toml`). Defaults (`main`, `30m`) apply only at first install; `--dry-run` prints `changed self_update: false -> true`-style lines.
- **`--self-update-interval <DURATION>`** (2026.12.2; default `1d` once self-update is on, `0` = update mise only when applying a new commit or `run --force`): with no new commit the service still checks for a new release at that interval and re-applies the current commit with the new mise. A failed update fails the run and backs off.
- On macOS the pinned mise and its directory chain are refused when an ACL entry lets a non-root user modify them (fix with `chmod -N`).
- State lives in `/var/db/mise/bootstrap-pull` (macOS) or `/var/lib/mise/bootstrap-pull` (Linux): `pull.toml`, `state.json`, `last-applied.json`, `pull.log` (rotated at 4 MiB, root-only), `service.log` (macOS launchd capture, 2026.12.2), `checkout/`. `state.json` also records the last apply, mise versions, and the last release check.

### Declarative Dotfiles (`[dotfiles]`)

Manage dotfiles declaratively; applied during `mise bootstrap` (step 12) or standalone via **`mise dot apply`**. **Stable since v2026.7.4.** Entries are keyed by target path. Docs are split into `/dotfiles/{managed,edits,encryption,groups,history,sync,reference}.html`.

> **`mise dotfiles` / `mise dot` is THE command.** It was un-deprecated in 2026.9.8, and since **2026.10.5** the old `mise bootstrap dotfiles …` spelling is **hidden** (still works as an alias; its doc pages were deleted). Subcommands: `apply`, `status`, `add`, `diff`, `edit`, `unapply`, `conflicts`, `recover`, `capture`, plus the history system (`save`, `history` incl. **`history purge`**, `rollback`, `undo`, `track`, `untrack`, `sync`, `origin`, `watch`, `paths`, `pull`, `exclude`, `include`) and **`notify`** (2026.10.4 — send a test desktop notification for `history.notify`). Global flag `mise dot --local <subcommand>` targets local-only history. Undoable `mise dot` operations no longer ask for confirmation (2026.10.5).

```toml
[settings]
dotfiles.root = "~/.dotfiles"      # default source root; templates allowed (2026.10.20): "{{ mise_config_dir }}/home"
dotfiles.default_mode = "symlink"  # symlink|symlink-each|copy|template

[dotfiles]
"~/.zshrc" = {}                                   # source mirrors target under dotfiles.root
"~/.gitconfig" = "dotfiles/gitconfig"             # string shorthand = source path
"~/.config/alacritty.toml" = { mode = "copy" }
"~/.ssh/config" = { source = "dotfiles/ssh_config.tmpl", mode = "template" }
"~/.local/bin" = { source = "dotfiles/bin", mode = "symlink-each", exclude = ["*.bak"] }
"~/.config/*.toml" = "dotfiles/config/*.toml"     # glob: * ** ? [ab] (target must match)
"~/.config/small.conf" = { content = "key = value\n" }   # 2026.8.6+ inline body;
                                                  # cannot combine with source/mode/exclude
# Block / line edits to files mise does NOT own (key = target/edit-id)
"~/.zshrc/editor" = { block = 'export EDITOR=vim' }
"/etc/hosts/dev" = { line = "127.0.0.1 dev.local", position = "prepend" }  # append (default) | prepend
"~/.gitconfig/identity" = { source = "snippets/git-identity.tmpl", template = "tera" }

# 2026.12.16: source paths (and variant/group `target`s) can read [vars] — no exec(). Override the var
# in config.local.toml to deploy a different file.
"~/.config/kitty/kitty.conf" = "themes/{{ vars.theme }}/kitty.conf"

# Encrypt tracked contents in Git; the LIVE file stays plaintext (TRACK entries only —
# encrypt has no effect on symlink/copy/template entries)
"~/.config/app/token" = { mode = "track", encrypt = true }

# 2026.10.4/10.5: MERGE edit — own only the keys present in the source within a JSON/JSONC/TOML/
# YAML/INI target (JSONC 2026.10.22 and INI 2026.10.23 are edited in place, keeping comments; key order
# preserved for TOML/YAML); "missing" only adds absent keys; unapply leaves merged keys in place;
# source may be omitted for merge entries. `format` (json|jsonc|toml|yaml|ini) is needed when the
# extension doesn't say: a .json target without it is STRICT JSON (comments rejected).
# `permissions` on a merge applies only when the merge creates the file.
"~/.codex/config.toml/shared" = { source = "codex/shared.toml", merge = true }
"~/.config/tool/settings.json/defaults" = { source = "tool/defaults.json", merge = "missing" }
"~/.config/Code/User/settings.json/shared" = { source = "vscode/shared.json", merge = true, format = "jsonc" }
"~/.config/pip/pip.conf/shared" = { source = "pip/shared.conf", merge = true, format = "ini" }

# 2026.10.22: create_if_missing — write a copy/template/content entry only when nothing exists there
"~/.config/mise/conf.d/private.local.toml" = { source = "templates/private.toml", mode = "copy", permissions = "0600", create_if_missing = true }
# 2026.10.23: fnox mode — contents come from fnox (>= 1.44.0; `fnox set --file ~/.npmrc` first)
"~/.npmrc" = { mode = "fnox" }

# 2026.10.5: local-only history (stored in $MISE_STATE_DIR/history-local, never pushed to origin;
# rejects encrypt and variants) — CLI: mise dot track --local <path>
"~/.config/app/state.json" = { mode = "track-local" }
# 2026.10.5: a per-machine stream (still pushed); stream name via [history] machine = "desk"
"~/.config/monitors.xml" = { mode = "track", variants = [{ machine = true }] }   # mise dot track --machine
# also: enabled = false (skip an entry), autosave = false

# Select managed files from a directory via its git manifest (copy / symlink-each only)
"~/.config/nvim" = { source = "dotfiles/nvim", mode = "symlink-each", manifest = "git" }

# 2026.9.13+: delete a file on every machine that applied the config (file or symlink only, no globs)
"~/.oldrc" = { mode = "absent" }
# 2026.9.13+: permissions on copies/templates/inline content — or ALONE, managing only an existing target's mode
"~/.config/app/private.toml" = { source = "app/private.toml", mode = "copy", permissions = "0600" }
"~/.ssh" = { permissions = "0700" }
# 2026.9.13+: remove the target when the template renders empty (only what mise last wrote)
"~/.config/work.env" = { source = "work.env.tmpl", mode = "template", remove_empty = true }
# 2026.9.14+: GNU Stow style — dot-<name> sources deploy as .<name>; relative symlinks
"~" = { source = "home", mode = "symlink-each", dot_prefix = true, relative = true, exclude = ["README.md"] }
# Track mode: select what is captured (2026.9.13) — explicit exclude always wins
"~/.codex" = { mode = "track", include = ["config.toml", "rules/**"], exclude = ["rules/tmp/**"] }

# Per-OS / per-profile variants
[[dotfiles."~/.gitconfig".variants]]
os = ["macos"]
target = "~/.gitconfig-mac"
[[dotfiles."~/.gitconfig".variants]]
profile = "work"
default = true
```

**Entry fields:** `source` · `content` · `mode` (`symlink` \| `symlink-each` \| `copy` \| `template` \| `track` \| **`track-local`** \| **`absent`**) · `exclude` · `manifest` (`"git"`) · `block` · `line` · `position` (`append` \| `prepend`) · `template` (`"tera"`) · **`merge`** (`true` \| `"missing"`; on a `track` entry, `"union"` keeps both sides' lines instead of pausing on a sync conflict — 2026.12.8 on every machine, not with `encrypt`) · `comment` · `encrypt` (track only) · `variants` (each `{ os?, profile?, default?, target?, machine? }`; `target` is a Tera template since 2026.10.18) · **`permissions`** (octal string `"0600"`) · **`remove_empty`** (template mode) · **`relative`** (symlink modes) · **`dot_prefix`** (directory source + `symlink-each`/`copy`) · **`include`** / **`allow_plaintext`** (track only) · `enabled` · `autosave` · **`depends`** (2026.11.0, below) · **`main_checkout`** (2026.11.13, below) · `create_if_missing` · **`prune`** (merge only) · **`requires_tools`** (both 2026.12.19, below). A template entry with no source falls back to `<path>.tera` (2026.10.12).

**`requires_tools = true` (2026.12.19)** — `mise bootstrap` applies the entry, edit, or group (with its entries) **after** `[tools]` and the `post-tools` hook, for a dotfile that runs one of those tools (e.g. `mode = "fnox"` on a new machine). Whatever depends on it, and other edits of the same file, wait too. `mise dot apply` treats it like any entry and installs nothing. Not for `track`; tools a waiting entry adds to `[tools]` install on the next run.

```toml
[dotfiles]
"~/.npmrc" = { mode = "fnox", requires_tools = true }
```

**`prune = true` on `merge = true` entries (2026.12.19)** — keys deleted from the source are removed from the target (JSON, JSONC, TOML, YAML, INI), with tables left empty.

```toml
[dotfiles]
"~/.codex/config.toml/shared" = { source = "codex.toml", merge = true, prune = true }
```

- Key records start at the first apply with `prune = true`: **apply once before deleting a key**.
- A value changed since mise wrote it is kept (said once). Every key in the source counts as mise's, including ones the file already had.
- Ignored with a warning on `merge = "missing"`. Deleting the whole entry removes nothing (empty the source and apply first).

**Template includes (2026.12.19)** — dotfile templates and `template = "tera"` edits accept `{% include "shared.tera" %}` (literal name), rendered with the same variables and functions, including `exec()`; include only trusted files. A relative path starts at the **declaring config's directory**, also inside an included file (not beside the including file). Refused in safe mode, `mise oci build`, and `mise.toml` values.

**`main_checkout = true` (2026.11.13)** — on a `symlink`/`symlink-each` entry, a source inside a **linked git worktree** is linked at the same path in the repo's **main checkout**, so the link survives `git worktree remove`. Other modes warn and ignore it (`false` is accepted everywhere); in a bare repository mise warns and links the source as written. Also works in `[dotfile_groups.*.entries]`:
```toml
[dotfiles]
"~/.config/mise/config.toml" = { source = "mise.global.toml", main_checkout = true }
```

**Warnings and guards:** unknown keys in `[dotfiles]` entries, `[dotfile_groups.*.entries]`, and `[bootstrap.hooks]` **warn** (the entry still applies), and a block/line edit that also sets a whole-file key (`variants`, `enabled`) warns and the edit is ignored (2026.11.9); `mise dot apply` warns before overwriting a `copy` target you edited since mise last wrote it (2026.11.8; `--dry-run` marks it `(edited since mise last wrote it)`), and **without a terminal and without `--yes` it refuses** to overwrite such targets (2026.11.7).

| New field (2026.9.13–9.16) | Rules |
|----------------------------|-------|
| `mode = "absent"` | Deletes a regular file or symlink (never follows the link; never removes a dir/socket/FIFO — errors even with `--force`). No `source`/`content`/edit keys, no globs. Works with destination `variants` (e.g. remove only on macOS). Status `absent` once gone, `would remove` while present. `mise dot unapply` skips it; `mise oci build` adds a whiteout. **This is the way to clean up a file you stopped managing** — merely deleting the entry leaves it in place. |
| `mode = "fnox"` (2026.10.23) | Whole-file contents stored in fnox (needs fnox ≥ 1.44.0, from `[tools]` since 2026.12.19 or on `PATH`; only `PATH` in safe mode). No `source`/`content`/`exclude`/`manifest`/`encrypt`/`remove_empty`/`create_if_missing`/`merge`/edit keys and no glob targets; accepts `permissions` (default `0600`) and `variants`. `mise dot edit` runs `fnox edit --file`; `mise dot add` won't capture it; `diff` never prints content; `--dry-run` never calls fnox; `unapply` removes it only while it still matches fnox unless `--force`; `mise oci build` skips it. |
| `create_if_missing` (2026.10.22) | `copy`/`template` file sources and inline `content`. Writes only when nothing exists at the target; an existing file (or symlink) is left alone and reports `applied`; a deleted target is re-created; a directory at the target is a conflict. `unapply` leaves it unless `--force`. |
| `permissions` | Works with `copy`, `template` (file source), inline `content`, `fnox`, and `merge` edits (only when the merge creates the file, 2026.10.22). **On its own** it manages only an existing target's permissions (missing target → warning, status `applied` with reason `target absent; permissions not applied`). Not with `symlink`/`symlink-each`/`track`/directory sources; ignored on Windows. |
| `remove_empty` | Template mode only. An empty/whitespace render removes the target if it still holds what mise last wrote (else conflict; `--force` overrides), plus now-empty parent dirs mise created inside `$HOME`. |
| `relative` | Relative symlink targets; requires `symlink`/`symlink-each`; overrides the `dotfiles.relative_symlinks` setting (default `false`). Ignored on Windows (junctions). |
| `dot_prefix` | Stow `--dotfiles`: source components `dot-<name>` deploy as `.<name>`. `exclude`/`manifest` match **source** names. A `dot-bashrc` + `.bashrc` collision fails. `mise dot add` refuses to capture into a `dot_prefix` entry (groups accept). |
| `include` (track) | Only matching paths are captured; `include = []` selects nothing. Selects credential-named files too (plaintext unless `encrypt = true`). New checkpoints use history schema v2, so **upgrade every machine** sharing the history first. |
| `allow_plaintext` (track) | Written by `mise dot track --allow-plaintext` — lets a directly tracked credential-named file be stored in plaintext. `--yes` does **not** imply it. |

**Ordering with `depends` (2026.11.0).** `mise dot apply` normally plans every entry before writing any, so a template or `fnox` entry can't read a file the same apply creates. `depends` lists dotfile **groups** (by name) and **whole-file entries** (by target path) to write first; mise applies in rounds.
```toml
[dotfile_groups.secrets]
root = "secrets"
mode = "copy"
target = "~/.config/fnox"

[dotfiles]
"~/.workrc" = { mode = "fnox", depends = ["secrets"] }
"~/.npmrc" = { mode = "fnox", depends = ["~/.ssh/encryption_ed25519"] }
"~/.ssh/encryption_ed25519" = { mode = "template", source = "ssh/encryption_ed25519.tera" }
```
- A group's `depends` also applies to its entries. A dependency the apply leaves out (e.g. not named in `mise dot apply <target>`) counts as already applied.
- An unknown name or a cycle is an error. If a round fails, earlier rounds stay written and mise lists what wasn't applied.
- `--dry-run` lists dependent entries without rendering them; the confirmation prompt appears once per round. Edits and `track` entries take no `depends`.

**Pattern matching (2026.9.15):** a leading `/` anchors a pattern to the entry root like `.gitignore` (`"/cache"` = top level only); `**` crosses directories; in `include` patterns `*` **never** crosses `/`. In `exclude` patterns containing `/`, `*` still crosses `/` but **warns** (deprecated 2026.9.13, removal **2027.9.13**) — write `**` instead.

- `encrypt = true` (track entries only) stores encrypted contents in Git while the live file stays plaintext. Shared recipients come from `[history].encryption.recipients`; re-encrypt existing history with `mise dot save --re-encrypt` (2026.10.6).
- `variants` are history **streams** in track mode, or optional **destinations** in deployment modes. A variant `target` needs an explicit `source` (or a safe relative entry key when every variant has a target) and is **not supported in track mode**.
- Templates (`mode = "template"`) can reference `[bootstrap.secrets]` via `{{ secret(name="…") }}` (2026.9.7+), and so can `merge = "missing"` + `template = "tera"` edits (2026.10.24; they prompt only for keys missing from the target, `status`/`diff` never prompt, and `mise bootstrap` doesn't preflight them, so an unavailable secret stops the run at that entry; enforced `merge = true` can't use `secret()`). Commands that render templates (`add`, `apply`, `diff`, `edit`, `status`, `unapply`) accept `--prompt-secrets`; without a value, rendering **fails closed**. Textual diffs redact resolved secret values.

> 🔒 `mise oci build` renders dotfile templates with a **restricted engine**: `secret()` is rejected and the `env` context, `get_env()`, `exec()`, and `read_file()` are unavailable, so ambient credentials cannot be baked into a publishable image layer.

**Modes:** `symlink` (default; one link for a file or whole directory) · `symlink-each` (directory source → per-file links, so the target dir can also hold unmanaged files; supports `exclude` globs, prunes stale mise-managed links, and records exact source→target pairs in a manifest under `$MISE_STATE_DIR/dotfiles` rather than recursively walking shared targets like `~`) · `copy` (a real file/dir; additive for directories and **never pruned**; a directory copy recreates source symlinks like `cp -P` since 2026.12.19, except a relative link leading out of the source to a file, which is copied as the file) · `template` (render the source through mise's Tera engine with `env`, `vars`, `exec()`; permissions mirror the source and are repaired on drift). `exec()` in dotfile templates finds installed `[tools]` without activation and prefers them over system copies (2026.12.19); it doesn't get `[env]`.

**Source resolution:** omitting `source` mirrors the home-relative target path under `dotfiles.root` (`~/.zshrc` → `~/.dotfiles/.zshrc`). Relative explicit sources resolve against the declaring config file's directory. Targets outside `$HOME` require an explicit `source`.

**Block edits** wrap content in marker comments (`# >>> mise:id >>>` … `# <<< mise:id <<<`); the comment style is inferred per file type (`#`, `--`, `//`, `;`, `"`) and can be overridden with `comment`. Strict JSON/XML cannot use blocks. **Line edits** append a single line if absent and never modify other content. Edit IDs allow letters, digits, `_`, `-`, `.`. A table with `source` + `template = "tera"` is unambiguously an edit; a table with only `source` is a whole-file entry.

```bash
mise dot status [--missing] [--json] [-v]   # default view lists only entries needing attention, grouped
                                            # into sections (2026.10.9/10.10) — scripts: use -v or --json
                                            # (alias: ls); JSON adds `reason` on differs + permission-only
mise dot apply [--dry-run] [--verbose] [--yes] [--force]
mise dot apply ~/.config/app                # 2026.12.19: apply/diff/status act on one file or directory
                                            # inside a copy/symlink-each group or directory entry
mise dot apply --prune                      # 2026.10.3: also remove files from deselected/deleted groups
mise dot add ~/.zshrc [--no-apply]          # capture a live file (applies by default); refuses a
                                            # mode = "template" target unless --force (2026.10.21)
mise dot add ~/.config/starship.toml --group home   # 2026.10.3: capture into a dotfile group
mise dot diff                               # changes needed to apply
mise dot edit [--apply] [--group NAME] ~/.zshrc
mise dot unapply [--group NAME]             # remove managed links/copies/templates/blocks (one group)
mise dot conflicts [PATH…] [--difftool]     # 2026.9.7+ inspect local vs remote before resolving
mise dot recover                            # recover an interrupted dotfile operation
mise dot capture                            # capture live changes back into sources
```

Status values: `applied`, `missing`, `differs`, `absent`, `would remove`, `source missing`, `tracked`, `not on this machine`, `ambiguous variants`, `orphaned`, `orphaned (changed since applied)`.

`mise dot apply`, the bootstrap dotfiles phase, and `mise dot pull` also run `[history.reload]` commands. Only `mise dot apply` and the bootstrap dotfiles step run the `pre-dotfiles`/`post-dotfiles` hooks (`dot add` and `dot edit --apply` don't). `mise bootstrap dotfiles …` is a hidden alias of `mise dot …`.

`conflicts` is read-only — a unified diff including file-mode changes by default, `--difftool` opens the configured Git `diff.tool` (falling back to `merge.tool`), `--tool <name>` picks one. Encrypted contents decrypt only into private temporary files, and inspection never modifies either side or marks the conflict resolved. Resolve with `--take-remote` or `--keep-local`.

Dotfiles are **manual-only** — never applied implicitly by `mise install` or `mise bootstrap packages`. A **real file at the target always needs `--force`** to become a symlink, even when its content matches. Since 2026.12.16 `--force`/`--force-dotfiles` **moves** a replaced file or directory (link over file/dir, dir over file, file over dir) to `$MISE_STATE_DIR/dotfiles-backups/<time>/<full path>`, never auto-deleted; a file overwritten by `copy`/`template`/`content` is **not** backed up, nor is what `unapply --force` or `--prune --force` removes. Since 2026.12.19 every path given to `apply`/`diff`/`status` must match something, else the command fails and `apply` writes nothing. `--dry-run` promises to execute nothing, so it **skips template rendering** and lists those entries as `(if changed)`. On Windows, `symlink` copies unless Windows allows the link, and `symlink-each` copies unless `dotfiles.windows_symlinks = true` (2026.10.15); directories use junctions. Safe mode ignores project `[dotfiles]`/`[dotfile_groups]`. Removing a config entry leaves files in place — replace it with `mode = "absent"` (or `[bootstrap.files."~/x"] state = "absent"`) to delete it on every machine, or run `unapply` locally.

### Dotfile Groups (`[dotfile_groups]`)

Added **2026.10.3**. Stow-package-style **named directory trees** under `dotfiles.root`, each deployed as a unit and selectable per machine:

```toml
[dotfile_groups.zsh]
root = "zsh"                 # defaults to the GROUP NAME (2026.11.12); relative = under dotfiles.root
                             # (~/.dotfiles), NOT the config dir

[dotfile_groups.home]
root = "home"
target = "~"                 # default "~"; absolute or ~/ — a Tera template since 2026.12.6 (env, xdg_config_home,
                             # config_root; no exec()/vars), e.g. "{{ env.HOME }}"; a bad render ignores the group
mode = "symlink-each"        # default; symlink-each | copy | symlink (whole tree)
dot_prefix = true            # default false
exclude = ["README.md"]
# manifest = "git"           # only files in Git's index
# relative = true            # overrides dotfiles.relative_symlinks

[dotfile_groups.home.entries]               # whole-file entries cut out of the walk
"~/.config/kitty" = { mode = "symlink" }    # link a directory as a whole
"~/.ssh/config" = { mode = "copy", permissions = "0600" }
"~/.gitconfig" = { source = "git/config.tmpl", mode = "template" }   # relative source starts at the group root
"~/.kitty-old.conf" = { mode = "absent" }
"~/.crossnote" = { source = "crossnote", mode = "symlink" }   # 2026.11.12: may deploy OUTSIDE the group's
                                            # target — needs an explicit source unless the mode takes none

# Per machine, e.g. ~/.config/mise/config.local.toml
[bootstrap]
dotfile_groups = ["home", "zsh"]   # unset = ALL declared groups apply; [dotfiles] entries always apply
```

**Groups without a table (2026.10.21):** a name in `[bootstrap] dotfile_groups` with no `[dotfile_groups.<name>]` table but a matching directory under `dotfiles.root` becomes a default group (that directory, target `~`, `symlink-each`). These exist **only while a list selects them**; a declared table always wins.

**Edits in groups (2026.10.23):** `[dotfile_groups.<n>.entries]` can hold block, line, and merge edits keyed `<path>/<id>`; they apply only while the group is selected:

```toml
[dotfile_groups.common]
root = "common"

[dotfile_groups.common.entries]
"~/.config/mise/conf.d/private.local.toml/defaults" = { source = "../templates/private.toml", merge = "missing", permissions = "0600" }
```

The edited file must be inside the group's target (no `..`); a relative `source` starts at the group root; a whole-file-only key such as `mode` on an edit makes mise **ignore the whole group** with a warning. Deselecting the group leaves what the edit wrote — run `mise dot unapply <path>` while the group is still selected to remove a block or line.

- Group names match `^[A-Za-z0-9_.-]+$`; a more-local config with the same group name **replaces** the whole group table.
- A group's `depends` (2026.11.0) names groups and entry targets to write first — see [Ordering with `depends`](#declarative-dotfiles-dotfiles).
- Two selected groups may not deploy the same file, nor may one link a directory whole while another places files in it — the conflict is reported before anything is written.
- Entries without `source` find it under the group root at the same relative path; entries without `mode` deploy like the group; walking entries inherit `dot_prefix`, `manifest`, and slash-less `exclude`s. Every entry must lie inside the group's `target`.
- **Deselecting or deleting a group leaves its files** — mise records deployments under `$MISE_STATE_DIR/dotfiles/groups` and `mise dot status` lists them as **`orphaned`**. Clean up with `mise dot apply --prune` (every group; asks unless `--yes`) or `mise dot unapply --group <name>`. Both only remove links still pointing at the source / copies still holding what mise wrote (`--force` for changed copies), and never remove through linked dirs or inside `dotfiles.root`.
- `mise dot add <file>` captures into the deepest containing group (choose with `--group` for a new file); `manifest = "git"` groups refuse `add`. `mise bootstrap --prune-dotfiles` (2026.10.15) also removes orphaned files.
- **Switching from GNU Stow (2026.10.21):** a directory Stow folded into one link is replaced by a real directory of per-file links without `--force`; a link into the group root that points at the wrong directory is refused even with `--force`.
- `mise oci build` does **not** include dotfile groups.

### Dotfiles History (`mise dot` / `[history]`)

mise saves versions of tracked configuration files as **ordinary Git commits** ("checkpoints") so you can inspect changes and restore an earlier version. History stays **local** until you connect a remote setup repository.

```bash
mise dot track ~/.zshrc                       # tracks and saves the first version immediately
mise dot track ~/.config/app/state.json --no-autosave
mise dot save ~/.zshrc                        # save one file
mise dot save --description "before theme change"   # save all tracked files
mise dot untrack ~/.zshrc
mise dot paths [--noisy]                      # what history tracks, and under which policies
mise dot track --dry-run ~/.config/app        # 2026.9.13: preview files/size/what is left out
mise dot paths --preview ~/.config/app        # same preview; warns above 5,000 files or 256 MiB
mise dot track --allow-plaintext ~/.config/app/token-limits.toml  # 2026.9.16: track a file that only LOOKS
                                              # like a credential by name; never use it for a real one
mise dot files ~/.config                      # 2026.11.5: each file's state — tracked, excluded,
                                              # omitted, untracked, partial, local (-r/--recursive,
                                              # --tracked, --untracked, -J/--json)
```

`track`/`untrack`/`add`/`edit` accept relative paths (home paths are stored as `~/…`, 2026.11.5). `mise dot sync` merges exclusions added on two machines (2026.11.4); removals and `!glob` changes on both sides still conflict. A SHA-1 vs SHA-256 object-format mismatch with the origin is converted automatically (2026.12.4; checkpoint numbers kept, the original kept as `$MISE_STATE_DIR/history/repo-<format>-<time>.git`; Git ≥ 2.41 needed to detect an empty origin's format). In `mise dot pull --take-remote/--keep-local <path>`, the path picks **which conflict** to decide; once none is undecided the same command writes all incoming changes (`--dry-run` to preview).

**When `~` moves (2026.12.6).** History refuses to save (including the watcher and rollback/pull checkpoints) while it holds files saved under an old home — after `MISE_TILDE_HOME` changes or a new home directory. Copy the files into the new home, then run `mise dot save --rehome` (no paths; refuses if a saved file is missing, unreadable, or over the size limits; per selected profile, e.g. `mise -E work dot save --rehome`). `mise dot status` suggests it. A history watcher service needs the variable in its own environment: `[bootstrap.services.mise-history] builtin = "history-watch"`, `environment = { MISE_TILDE_HOME = "…" }`, then `mise bootstrap services apply`. See `MISE_TILDE_HOME` in Key Environment Variables (`mise` skill, `references/settings.md`).

**Credential filtering is by filename, not contents:** `.netrc`, `*.age`, `*.key`, `*.pem`, `*.gpg`, `*.kdbx`, `id_*` (including `id_ed25519.pub`), `*token*`, `*secret*`, `credentials*`, `oauth*`, and under the mise config dir `github_tokens.toml`, `hosts.yml`, `age.txt`. `*.local.toml` is **always** omitted, even with encryption. `mise dot paths` lists omissions with reasons.

**Nested repositories (2026.9.13):** a directory containing `.git` inside a tracked directory is skipped and reported — track its root explicitly to save its working files (`.git` is always excluded).

**Cache directories (2026.11.15):** a directory holding a valid `CACHEDIR.TAG` is never read or saved; once a save reads 1,000+ files from such directories mise suggests `mise dot exclude node_modules`. `mise dot track`/`add` write to `write_targets.dotfiles`. Files changed together autosave as one checkpoint, and a repeat autosave of the same files replaces the newest unsynced automatic checkpoint (under 5 minutes old).

An ordinary `save` with no changes creates no commit; supplying `--description`, `--label`, or `--task` creates a checkpoint anyway. `save` **fails** if it can't save anything (Git missing, history disabled, path untracked) — use `--best-effort` in scripts to warn and continue.

**The watcher** is a background service saving changes made by any editor or command — a systemd user service on Linux, a LaunchAgent on macOS, a Scheduled Task on Windows:

```toml
[bootstrap.services.mise-history]
builtin = "history-watch"
```

```bash
mise bootstrap services apply
mise dot status
mise dot watch --once
```

A tracked path that doesn't exist yet is saved once it appears; the watcher rechecks every minute (2026.12.18).

**Comparing and restoring:**

```bash
mise dot history [--path ~/.zshrc]            # checkpoints, newest first
mise dot history show 12 [--files] [--json]
mise dot history diff 12 --patch --path ~/.zshrc
mise dot history diff 11 12 --patch           # between two checkpoints
mise dot history diff --path ~/.zshrc         # current file vs latest saved (add --exit-code)
mise dot rollback ~/.zshrc [--dry-run]
mise dot rollback --to latest~3 --all --dry-run
mise dot undo                                 # reverse the tracked-file changes of an operation
```

| Reference | Meaning |
|-----------|---------|
| `12` | Checkpoint with local ID 12 |
| `latest` | Most recent checkpoint |
| `latest~N` | N checkpoints back (with `--path`, counts only checkpoints where that path changed) |
| `commit:<sha>` | Git commit by full hash or unambiguous prefix |

Numeric IDs are **local and may change** if mise rebuilds its index — use a Git commit hash for a stable reference. Rollback saves current contents first, so `undo` can reverse it; both create new commits, so earlier versions stay available. `--all` selects everything in the chosen checkpoint, and a checkpoint that recorded a file as **absent** makes rollback **delete** it. Preview actions are `write`, `delete`, `remove if empty`, `unchanged`, `skip`, and `conflict`.

**Erasing a path from history (2026.10.18, destructive):** `mise dot untrack <path>`, stop the watcher, then `mise dot history purge [-n] [-y] [--backup] [--keep-objects] <PATH>…` — rewrites local history; refuses if the path was ever pushed to the origin; `--backup` keeps the old history under `refs/mise/purge-backup/`. Works with `mise dot --local`.

**Sharing** connects a setup repository:

```bash
mise dot origin set <url|OWNER/REPO>           # OWNER/REPO = GitHub (2026.12.17; refused if also a local
                                               # path); relative paths are saved absolute
mise dot sync                                  # publish, fetch, record what is pending
mise dot pull [--keep-local-all]               # restore incoming tracked paths into live files
mise dot pull --dry-run --json                 # 2026.12.9: the plan, with a `conflict` kind per path
                                               # (no PATH args since 2026.10.5)
```

`sync` **scans for secret-looking content before pushing** (2026.10.5) — bypass with `--allow-plaintext-history` or `history.allow_plaintext_history`. `mise dot untrack` on a path inside a tracked directory adds an exclude rule.

**`[history]` configuration:**

```toml
[history]
exclude = ["**/*.log", "!important.log"]       # last matching rule wins; a !glob re-includes inside an
                                               # excluded dir — but cannot override a per-entry `exclude`
git_name = "{hostname}"                        # 2026.11.15: author name (default "mise <mise@localhost>")
git_email = "mise@{hostname}"                  # 2026.9.17: author/committer for saves, autosaves, merges
                                               # ({hostname} expands per machine; default mise@localhost)

[history.encryption]
recipients = ["age1…", "ssh-ed25519 AAAA…"]    # shared age/SSH/age-plugin recipients; post-quantum age1pq1… /
                                               # age1tagpq1… accepted (2026.12.2) — never mix them with classic kinds

[history.reload]
"~/.zshrc" = "exec zsh"                        # run once after a rollback/undo/pull writes a matching path
                                               # (trusted GLOBAL or SYSTEM config only)

[history.origin]                               # machine-local; written by `mise dot origin set`
url = "git@github.com:me/setup.git"
branch = "main"
```

**`[settings.history]`:**

| Setting | Default | Description |
|---------|---------|-------------|
| `enabled` | `true` | Record Git commits for tracked files around bootstrap operations and on explicit saves |
| `sync` | `"sync"` | What the watcher does with a connected setup repo on its own: `sync` \| `fetch-only` \| `manual` |
| `sync_interval` | `"5m"` | How soon after a save the watcher publishes, at most this often |
| `fetch_interval` | `"15m"` | How often the watcher fetches the origin branch (values below 1s use 1s) |
| `notify` | `true` | Desktop notification when conflicts pause sharing (retries stay silent) |
| `allow_plaintext_history` | `false` | Allow publishing history containing unencrypted versions of files now marked for encryption (also bypasses the pre-push secret scan) |
| `describe_command` | `""` | Command that names commits the watcher saves (an agent, say); gets one JSON object on stdin |
| `lock_wait` | `"30s"` | **2026.11.6.** How long a command waits for another history operation before failing; `0` fails at once, values above `1h` count as `1h`. `mise dot watch` and `mise dot recover` never wait |
| `allow_secret_values` | `[]` | **2026.11.11, global-only.** Values the secret scan of saved versions accepts (a known placeholder) |
| `watch.debounce` | `"2s"` | Quiet period before the watcher saves a changed file |
| `watch.max_interval` | `"24h"` | Longest autosave interval a constantly-changing file is stretched to |
| `watch.reconcile` | `"10m"` | Full rescan for missed changes (`0` disables periodic reconciliation) |

Ordinary edits are saved after ~2s of quiet; constantly-changing files are stretched on their own schedule (doubling up to `max_interval`) and never delay the others. Explicit `save` is always immediate.

> 🔒 **`history.describe_command` is global-only (2026.9.7 security fix).** An implicitly trusted project could previously set it and have a later checkpoint execute the project-controlled command with **unencrypted tracked-file diffs**. It is now honored only from system/global config or `MISE_HISTORY_DESCRIBE_COMMAND`; project values are ignored with a warning.

> **Watcher self-restart (2026.9.18):** the history watcher checks every minute whether its executable was replaced; it saves pending work and exits non-zero so the service manager restarts it on the new version. Pre-safeguard watchers need one `mise bootstrap services apply` (`mise doctor`/`mise dot status` report a "stale watcher schema"). Warnings from background captures are stored and shown at the next `mise dot` command or `mise bootstrap`.

> Logs, caches, databases, and session state usually belong **outside** tracked files. For a file you want saved only on request, track it with `--no-autosave` and use explicit `mise dot save`.
