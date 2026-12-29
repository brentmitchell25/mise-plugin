---
name: mise-tools
description: Use when installing or provisioning things with mise - adding, pinning, or upgrading [tools], choosing a backend, lockfiles, shims, tool audits and SBOMs; nix tools and native [packages]; [deps] and upgrade pull requests; [bootstrap] machine or fleet setup, dotfiles, and OCI images; agent [skills]; or using a different git, gh, npm, or Claude Code account per directory tree.
---

# mise Tools and Machine Setup

The companion of the `mise` skill. `mise` covers tasks, environments, hooks, daemons, and settings; this skill covers what mise installs: dev tools, native packages, project dependencies, whole machines, dotfiles, container images, and agent skills.

## Usage Field Required

Any task you write, including one inside a bootstrap or tool config, defines its arguments with the `usage` field (or `#USAGE` lines in a file task) and reads them from the `usage_*` environment variables. Never read task arguments through `$1`, `"$@"`, or inline Tera functions such as `{{arg()}}`. The `mise` skill has the full rule and the usage-spec reference.

```toml
[tasks.deploy]
usage = 'arg "<env>" help="Target environment" { choices "dev" "staging" "prod" }'
run = 'deploy.sh ${usage_env?}'
```

## Overview

> **Verified against mise 2026.12.21** (released 2026-12-28) and **usage-lib 7.7.0** (the version that mise bundles), using the live binary (`mise --help`, `mise backends ls`, `mise tasks info --json`, real `mise run` probes), the JSON schema and `settings.toml` at the `v2026.12.21` tag, the docs source at that tag (diffed against `v2026.12.15`), mise's Rust source for deprecation dates, and the `jdx/mise` release notes for every release from 2026.10.4 to 2026.12.21. Linux-only and Windows-only behavior, remote runs, and bootstrap applies come from the docs and release notes. Where docs and release notes disagree, release notes win; where both disagree with the binary, the binary wins.

## Reference Files

Before writing or reviewing config for a topic, read its file. Each one opens with a contents list. A pointer such as "(`mise` skill, `references/settings.md`)" names a file in the `mise` skill; if that skill isn't available, check `mise <command> --help` or `https://mise.jdx.dev` instead of guessing.

| File | Read when | Covers |
|------|-----------|--------|
| [`references/dev-tools.md`](references/dev-tools.md) | Adding or pinning tools, choosing a backend, lockfiles, shims, shell completions, mirror credentials, vulnerability audits, SBOMs, tool CLI commands | Backends Overview, TOML Syntax for Tools, Per-Tool Options, Backend-Specific Configuration, Lazy Tools, Lockfiles, Vulnerability Audit (mise audit)… |
| [`references/upgrade-prs.md`](references/upgrade-prs.md) | Automating tool and dependency upgrades as pull requests | `mise upgrade --pr`, built-in groups, the generated workflow, tokens and permissions, `[upgrade_prs]` groups, release age, automerge, dashboard, fixups |
| [`references/nix.md`](references/nix.md) | Installing `nix:` tools, loading a flake dev shell from `mise.toml`, or running flakes through mise | nix: Tools, Project Flake Shell (`[flake]`), Flake Shell for One Command, mise nix Commands, Builds, Network, Offline, The Store, Settings |
| [`references/packages.md`](references/packages.md) | Declaring native libraries (zlib, openssl) for a project or a task | `[packages]`, `mise packages`, Providers, Locking and Installing |
| [`references/agent-skills.md`](references/agent-skills.md) | Linking agent skills, or declaring skills from GitHub, a git repository, an npm package, or a local directory | Skills Shipped by Tools, Built-in mise Skill, Linking Skills (`mise skills sync`, `skills.dirs`), Skill Settings, Declared Skills (`[skills]`, Experimental), `mise skills add`, Following Releases, Patches, Local Skills, npm Dependency Skills (`node_modules:`), Locking (lockfile v6), Upgrading |
| [`references/per-tree-identity.md`](references/per-tree-identity.md) | Pinning a different git/gh/npm/Claude Code account per directory tree, sourcing two scripts in one tree, or giving a coding agent's shell the right tools and `[env]` after `cd` | Layout, One gh Login per Tree, Override Trees, Two `_.source` Scripts in One Tree, Git Identity (includeIf), npm and Claude Code Config per Tree, identity Task, Agent Shells (mise's `mise@mise` plugin, `SessionStart` `hook-env` hook, `--shims`)… |
| [`references/bootstrap.md`](references/bootstrap.md) | Provisioning a machine or fleet, macOS preferences and host settings, git config, SSH keys, dotfiles, dotfile groups, dotfiles history | [bootstrap] Configuration, Settings Plugins ([bootstrap.settings], Experimental), Git Config, Host Settings (hostname, timezone), SSH ([bootstrap.ssh]), Tools for Other Accounts, Repeated Resources ([bootstrap.repeat]), Plugins ([bootstrap.plugins]), Remote Bootstrap over SSH ([bootstrap.remote]) with Fleet Applies, Pull Mode (mise bootstrap pull), Declarative Dotfiles ([dotfiles]), Dotfile Groups ([dotfile_groups]), Dotfiles History (mise dot / [history]) |
| [`references/oci.md`](references/oci.md) | Building or pushing container images with mise tools | OCI Container Images |
| [`references/deps.md`](references/deps.md) | Project dependency installation with `[deps]`, or upgrading project lockfiles | Dependency Preparation ([deps]), Upgrading Dependencies (`mise deps upgrade`), Custom Upgrade Providers |
| [`references/best-practices.md`](references/best-practices.md) | Writing or reviewing config for any topic above | Do/Don't rules for tools, backends, and lockfiles; bootstrap, dotfiles, and images; agent skills |

## Best Practices

**Before you write or review config, a script, or a Dockerfile, also read the matching section of [`references/best-practices.md`](references/best-practices.md)**: many of its rules cover behavior that changed recently or fails silently. These apply to most requests:

**Do:**

- Prefer aqua backend for security (cosign/SLSA/attestation verification, all native)
- Use `[tool_alias]` (not deprecated `[alias]`)
- Pin tool versions with `mise.lock`; prefer **`[tool_config] locked = true`** for config-root scope over the invocation-wide `locked` setting
- Remember `minimum_release_age` is **already on at 24h** by default for **every** backend (2026.10.15); raise it (e.g. `"7d"`) to harden, or set `"0s"` to opt out — don't assume unset means off
- Give a digits-only or hex-looking Git tag as `refs/tags/<tag>` on Git-installed `npm:`/`pypi:`/`pipx:` tools — anything that could be a commit ID needs `mise trust` (2026.12.17)
- Write `mise use <tool>@latest` to install the newest release — a bare `mise use <tool>` reuses the newest installed version

**Don't:**

- Use `pkgx:` or `ubi:` tool specs — removed in 2026.9.13 and 2026.11.15 (any command naming a `ubi:` tool errors); move `ubi:` to `github:`/`gitlab:`, giving each binary its own `[tool_alias]`
- Use `ghcr.io/jdx/mise:latest` as a base image — since 2026.9.12 it is a **scratch** image with no shell; use the `debian` tag or `COPY --from=`
- Install new `asdf:` or `vfox:` plugins when aqua/github alternatives exist
- Use `[prepare.*]` — it no longer exists; use `[deps.*]`
- Leave typos or other backends' options in tool tables — since 2026.10.14 unknown options **fail the install**
