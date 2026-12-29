## Best Practices by Topic

**Contents**

- [Tools, Backends, and Lockfiles](#tools-backends-and-lockfiles)
- [Bootstrap, Dotfiles, and Images](#bootstrap-dotfiles-and-images)
- [Agent Skills](#agent-skills)

> The usage-field rule in `SKILL.md` applies to every task example in this file. Rules for tasks, environments, security, and daemons are in the `mise` skill's `references/best-practices.md`.

### Tools, Backends, and Lockfiles

**Do:**

- Use `additional_asset_patterns` when several archives compose **one** tool; `[tool_alias]` when they are **independent** tools
- Use `version_order = "semver"` on aqua/github/gitlab/forgejo/http tools whose releases include backport lines, and `"published_at"` (github/gitlab/forgejo) for `prerelease = true` repos whose tags don't sort
- Use `mise lock --bump` to advance fuzzy selectors without touching `mise.toml`
- Prefer the **`packslip:`** backend when the publisher ships signed manifests — best provenance, plus version-matched completions, man pages, and agent skills
- Prefer **`pypi:`** over `pipx:` in new configs (they are separate tool identities — don't switch an existing pin casually)
- Use `lazy = true` for machine-wide tools you rarely invoke; declare `lazy_bins` for non-registry backends
- Commit the `.mise/locks/` sidecar directory alongside a revision-2+ `mise.lock` (`mise lock --sidecars` lists it)
- Keep global CLIs current with `auto_update` / `tool_update.global_auto` in **global** config (never in a project)
- Run `mise lock` before `--locked` CI — since 2026.11.0 locked mode fails on any URL entry without a checksum — and gate PRs with the offline `mise lock --check` (not `--dry-run`, which now hits the network)
- Gate CI on `mise audit` (exits 1 on OSV advisories; tools it can't check are listed, never passed as clean) and fix with `mise upgrade --vulnerable`
- Restrict a locked-down machine to trusted backends with `enable_backends = ["core", "aqua", "github"]` rather than enumerating `disable_backends`
- Pin `checksum` on a `github:`/`gitlab:`/`forgejo:` tool whose release checksum file is unreadable or lists the asset without a usable hash — since 2026.11.15 that install fails closed
- Set `task.ls_global = false` in global config to keep personal global tasks out of `mise tasks ls` in projects (`--include-global` shows them)
- Set `bump = false` on tools that must stay on their line (e.g. `node = { version = "lts", bump = false }`) so `mise upgrade --bump` leaves them alone
- Keep `npm.provenance` on (the default since 2026.11.1); commit the `provenance = { repository = … }` pins `mise install` writes into `mise.lock`
- In CI, cache `~/.cache/mise/downloads-cas` (verified) rather than installed tools, and `mise lock --platform …` every CI platform
- Use `--no-global` (or `--project`) on `ls`, `outdated`, `upgrade`, and `tasks ls` to leave out global config
- Anchor `version_regex` (`'^v\d+\.\d+\.\d+$'`) on github/gitlab/forgejo tools — it matches anywhere in the raw tag
- Set `registry_index = "priority"` on `pypi:` tools whose `registry_url` index hosts only your own packages — since 2026.12.17 a per-tool `registry_url` replaces PyPI for installs too
- Upload `mise audit --format sarif` to GitHub code scanning, and use `mise audit --monorepo` to check every config root
- Put cleanup for one tool in its own `postuninstall` option
- Write a digits-only or hex-looking Git tag as `refs/tags/<tag>` on Git-installed `npm:`/`pypi:`/`pipx:` tools — a possible commit ID needs `mise trust` (2026.12.17)
- Set `min_version` before sharing `exclude_bins`, `[tool_alias]` `os` lists, or `[completions]` `file`/`files` — older mise rejects or ignores them

**Don't:**

- Write `"latest"` or a bare version in `[packages]` — use `"*"`, `"==1.3.2"`, or `">=1.2"`; and don't commit its lockfile (`lockfile_version = 7`) before everyone is on mise **2026.12.15+**
- Rely on Bun's default trusted packages running their scripts under `npm:` tools — since 2026.12.11 list them in `allow_builds`
- Hand-place mise-looking shims in the shims directory — `mise reshim` replaces/removes entries it recognizes as its own (unrelated files are left alone)
- Use tool options — inline (`"tool[opt=…]"`) or a tool table with any option — in shared configs expecting them to load untrusted; they require `mise trust`
- Compute a version alias by running the same tool (`exec(command='node --version')`)
- Expect `bin_path` to support bare `{{os}}`/`{{arch}}` — use the `os()` / `arch()` functions
- Assume switching `pipx:` → `pypi:` is a rename — it creates a **separate installation and lock entry**
- Commit a new (revision-5) `mise.lock` before collaborators and CI are on mise **2026.11.15+** (revision 4 needs 2026.11.1+, revision 3 needs 2026.9.16+) — older versions cannot read it
- Assume `mise upgrade` frees disk immediately — replaced versions are kept for `upgrade.prune_after` (24h); use `--prune` to force
- Rely on the old HTTP dedup/symlink layout — own-directory extraction is the default since 2026.9.6; set `shared_extraction = true` to opt back in
- Assume the install script or `mise self-update` gets the newest release — both wait 24h unless `MISE_VERSION` is pinned
- Set `lockfile_mode = "merge"` — deprecated (warns from 2027.4.0, removed 2027.10.0); delete the line
- Set `MISE_USE_TOML=0` — deprecated (removed 2027.11.0); use `mise use --path .tool-versions` or `MISE_GLOBAL_CONFIG_FILE=~/.tool-versions`
- Pin Temurin hotfixes in the old encoded form (`temurin-25.0.4+101`) — since 2026.11.12 it's `temurin-25.0.4.1+1`
- Use `--local` / `-l` on `ls`, `outdated`, `upgrade`, or `tasks ls` — deprecated in favor of `--no-global` (removed 2027.7.0)
- Mix `env`/`vars` and `version` in one tool-option Tera expression (`{{ env.D ~ version }}`) — it renders at install time with `env`/`vars` empty; use separate `{{ }}` blocks
- Combine the npm `node = "26"` tool option with locked mode (`--locked`, `locked = true`, `[tool_config] locked`) — locked mode refuses the option
- Expect `.go-version`-less Go projects to pick up `go 1.22` from `go.mod` — minimum-version floors aren't read since 2026.11.0; add `toolchain goX.Y.Z` or pin in `mise.toml`

### Bootstrap, Dotfiles, and Images

**Do:**

- Use `mise bootstrap` with `[bootstrap]`/`[dotfiles]` to onboard developers and provision fresh machines in one command
- For fleets, use `mise bootstrap remote --rolling` with a `health_check` (or `--parallel`) to push, or `mise bootstrap pull` with SSH-signed commits so hosts converge on their own; template per-host differences with `{{ bootstrap.host.vars.* }}` and `[bootstrap.repeat]`
- Use `mise dot …` for dotfiles and history — `mise bootstrap dotfiles …` is a hidden alias since 2026.10.5
- Retire a managed dotfile with `mode = "absent"` rather than deleting its entry; organize Stow-style trees as `[dotfile_groups]` selected per machine; set `main_checkout = true` on symlinks whose source lives in a git worktree
- Write macOS preferences as `[bootstrap.settings.macos.*]` (2026.11.8) once every machine runs that mise — older mise ignores the new spelling; launchd agents stay under `[bootstrap.macos.launchd.agents]`
- Use unprefixed `[bootstrap.packages]` keys (`git = "latest"`, with `names = { apt = …, dnf = … }`) for cross-distro setups, and `system_packages.prefer` to choose the manager
- Replace `[bootstrap].config_roots` bundles with `conf.d` folder fragments
- Order dependent dotfiles with `depends` (an `fnox` entry that needs a key a group writes first); mark one that runs a `[tools]` program `requires_tools = true` (2026.12.19)
- Use `skip = true` to leave an inherited bootstrap entry alone on one machine, and `state = "absent"` to remove it (2026.12.16)
- Attach reload commands to `[bootstrap.files]` with `on_change` (2026.12.16), written to be safe to rerun
- Apply a `prune = true` merge entry once before deleting keys from its source (2026.12.19)
- Turn on `system_packages.pacman_full_upgrade` on Arch so `--update` isn't a partial upgrade

**Don't:**

- Run `mise bootstrap packages prune --manager apt|dnf|pacman|aur` without `--dry-run` first — it removes every undeclared package, including ones installed by hand
- Use `[[oci.copy]] source/dest` — the keys are `host`/`image`
- Use `[bootstrap.compose.*] path =` — Compose needs `project_dir` (absolute) + `files`
- Rely on `[bootstrap].config_roots` — deprecated 2026.9.3, removed 2027.3.3
- Use `mise bootstrap --from-git` — renamed to `--adopt`, **removed in 2026.10.0** (now an unknown-flag error)
- Use `state = "absent"` on `brew:`/`choco:`/… packages — only apt (2026.12.15), pacman, scoop, snap, zypper, macports (and dnf on rpm-ostree with `ostree = "layer"`) remove
- Put `encrypt = true` on symlink/copy/template dotfile entries — it applies to `mode = "track"` only
- Run `mise bootstrap` or `mise dot apply` with `CI` set expecting prompts — it answers them all (2026.12.21)
- Commit a `mise.lock` with a locked `[bootstrap.plugins]` commit (`lockfile_version = 8`) before collaborators and CI are on mise **2026.12.16+**

### Agent Skills

**Do:**

- Let `mise skills sync` choose `.agents/skills` (default since 2026.11.0, with a `.claude/skills` symlink); set `skills.dir` only to override
- Declare third-party agent skills in `[skills]` (experimental) with `mise skills add <url>` and commit `mise.lock`; use `version` to follow releases and `patches` instead of forking

**Don't:**

- Commit a `mise.lock` that records a declared skill (`lockfile_version = 6`) before collaborators and CI are on mise **2026.12.3+**
