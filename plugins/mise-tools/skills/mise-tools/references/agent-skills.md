## Agent Skills (`[skills]`, `mise skills`)

**Contents**

- [Agent Skills ([skills], mise skills)](#agent-skills-skills-mise-skills)
  - [Skills Shipped by Tools](#skills-shipped-by-tools)
  - [Built-in mise Skill](#built-in-mise-skill)
  - [Linking Skills (mise skills sync)](#linking-skills-mise-skills-sync)
  - [Skill Settings](#skill-settings)
  - [Declared Skills ([skills], Experimental)](#declared-skills-skills-experimental)
  - [Adding Skills (mise skills add)](#adding-skills-mise-skills-add)
  - [Removing Skills (mise skills remove)](#removing-skills-mise-skills-remove)
  - [Following Releases (version)](#following-releases-version)
  - [Patching a Fetched Skill (patches)](#patching-a-fetched-skill-patches)
  - [Local Skills (path:)](#local-skills-path)
  - [npm Dependency Skills (node_modules:)](#npm-dependency-skills-node_modules)
  - [Locking Declared Skills](#locking-declared-skills)
  - [Upgrading Declared Skills](#upgrading-declared-skills)
  - [Safety](#safety)

A skill is a directory holding `SKILL.md` and its supporting files, in the Agent Skills format. mise gets skills from three places: its own [built-in skill](#built-in-mise-skill), tools installed through the [`packslip:` backend](dev-tools.md#packslip-backend-preferred-where-available) that ship a skill matching their version, and (since **2026.12.3**, experimental) skills you declare in `[skills]` from GitHub (Enterprise included), any git repository, an npm dependency, or a local directory. `mise skills sync` links them where your agent reads skills. Docs: `https://mise.jdx.dev/dev-tools/skills.html`.

### Skills Shipped by Tools

mise knows which tool version is active, so it hands an agent the skill for exactly that version. The publisher declares the skill in the packslip release manifest; an installation from another backend does **not** acquire it. A skill comes from the artifact, a separate signed asset (which must match its signed digest), or the source repository at the release commit; fetching never runs the tool. When the packslip lists per-file digests (packslip 1.13+), a changed repository file fails the install and unlisted files are left out (2026.12.19). A skill offered only as an `exec` command is generated at install time when `packslip.exec` is on.

```bash
mise skills ls [--json]                    # skills the active tools (and [skills]) provide
mise skills sync                           # link them where your agent looks (--dir, --prune, -g/--global)
```

> A packslip install fails when a declared skill is not found or doesn't match its digest. Since **2026.12.19** an unreachable or temporarily erroring skill host only warns: the tool (and its dependents) installs, and the next `mise install` fetches the missing skill. `mise skills ls`/`sync` name each declared-but-missing skill with the reason (`skills.fetch` off, exec-only with `packslip.exec` off, or a failed download — reinstall the tool). **usage 6.12** itself ships a version-matched skill: `mise use usage && mise skills sync`.

Set the tool option `skills = false` (2026.12.8) to keep a tool but not its skills.

### Built-in mise Skill

Since **2026.12.10** the binary carries a `mise` skill matching its own version (instructions plus every docs page as Markdown). `mise skills ls` lists it, but only `mise skills sync --global` or `--dir <DIR>` links it. `skills.builtin = false` turns it off; a declared or tool-shipped skill named `mise` replaces it.

### Linking Skills (`mise skills sync`)

Links are symlinks into the install (or into mise's skill store), not portable copies — don't commit them; each developer runs sync. mise records the links it owns in `.mise-skills.json` in each directory and replaces only links it made; user-created directories and unrelated links are left alone (conflicting names are reported as skipped). Inside a git repository, sync lists the links and `.mise-skills.json` in a `mise skills` block of `.git/info/exclude` (not in a linked worktree, and never through a `.git` that is a symlink).

**Which directory:** `--dir` for one run, else `skills.dirs` (every listed directory, 2026.12.4), else `skills.dir`, else (unset, 2026.11.0) `.agents/skills` if it exists, then `.claude/skills` if it exists; if neither exists, mise creates `.agents/skills` plus a `.claude/skills` symlink to it. Paths are under the nearest mise project root, or under `$HOME` with `--global` (`skills.global_dirs` there if set, else the project list). An absolute directory is used as written.

```toml
[settings.skills]
# under the project root
dirs = [".agents/skills", ".claude/skills", ".github/skills", ".windsurf/skills"]
# under $HOME, for `mise skills sync --global` and `mise use -g`
global_dirs = [".agents/skills", ".claude/skills", ".copilot/skills", ".codeium/windsurf/skills"]
auto_sync = true
prune = true
```

**`~/.claude/skills` link (2026.12.20):** with no directory settings, a global sync (automatic ones too) also symlinks `~/.claude/skills` to an existing `~/.agents/skills` (e.g. restored dotfiles); anything already at that path is left alone. To keep global skills out of Claude Code, set `skills.global_dirs = [".agents/skills"]` **before** the first global sync (existing links stay).

**Monorepos (2026.12.18):** `mise install --monorepo` syncs the root and each `[monorepo].config_roots` project with that project's own config and settings (`auto_sync = false` opts one out); a project gets its own skills plus those of configs above it. A sync with `prune` run in one project alone removes other projects' links from a directory they share.

mise no longer visits a directory you take off `skills.dirs` — remove its links yourself, or run `mise skills sync --dir <dir> --prune` with those skills removed.

**Global tools (2026.11.0):** with `skills.auto_sync`, `mise use -g` links a global tool's skills under `$HOME`, and `mise install`/`upgrade` keep those home links current. A project directory gets only the tools its own config declares (and any a `MISE_<TOOL>_VERSION` variable selects) — global-only tools link only under home (2026.11.2; stale project links stay until `mise skills sync --prune`). `mise skills sync --global` links only tools from global and system config. Automatic sync needs a mise project root; changing directories doesn't trigger it.

**`mise skills sync --agents-md` (2026.12.11)** adds one line pointing agents at [`mise status`](dev-tools.md#cli-commands-for-tools) to the project's `AGENTS.md` (or `CLAUDE.md` if only that exists; creates `AGENTS.md` if neither does). It does nothing when the file already mentions `mise status`.

### Skill Settings

| Setting | Type | Default | Description |
|---------|------|---------|-------------|
| `skills.fetch` | bool | `true` | Fetch the skills tools' packslips **and `[skills]`** declare. Turning it off skips future fetches; it doesn't delete fetched skills or links |
| `skills.dir` | path | unset | Directory `mise skills sync` links into (rule above) |
| `skills.dirs` | string[] | unset | **2026.12.4** (`MISE_SKILLS_DIRS`). Link into several directories instead of `skills.dir` |
| `skills.global_dirs` | string[] | unset | **2026.12.4** (`MISE_SKILLS_GLOBAL_DIRS`). Directories under `$HOME` for `--global` and `mise use -g`; defaults to `skills.dirs` |
| `skills.builtin` | bool | `true` | **2026.12.10** (`MISE_SKILLS_BUILTIN`). Offer mise's own `mise` skill |
| `skills.auto_sync` | bool | `false` | Sync after `mise install`, after `mise use` changes a version, and after `mise upgrade` (within a mise project) |
| `skills.prune` | bool | `false` | Remove links mise made for skills that are no longer active when syncing |
| `packslip.exec` | bool | `false` | Run the installed tool to generate an exec-only resource during installation |

### Declared Skills (`[skills]`, Experimental)

Added **2026.12.3**. `[skills.<name>]` declares a skill no tool ships. **Experimental** — without `experimental = true` mise warns `[skills] is experimental, so mise ignores it`. The table key is the name the skill is linked under (no `/ \ : < > " | ? *`, no leading `.`, no Windows reserved names). A skill in project config links into the project; one in global config links under `$HOME`. Where a tool ships a skill with the same name, the declared one is linked.

```toml
[settings]
experimental = true

[skills.web-design-guidelines]
source = "github:vercel-labs/agent-skills"     # required: github:owner/repo or path:<dir>
path = "skills/web-design-guidelines"          # dir holding SKILL.md; default skills/<name>; "." = repo root
ref = "main"                                   # branch, tag, or commit; default = the default branch

[skills.design-doc-mermaid]
source = "github:SpillwaveSolutions/design-doc-mermaid"
path = "."                                     # single-skill repo with SKILL.md at the root
```

| Key | Type | Default | Notes |
|-----|------|---------|-------|
| `source` | string | — (required) | `github:owner/repo`; `github:host/owner/repo` for a host in the global `github.enterprise_hosts` (2026.12.7); `git::<url>` for any git repository, using git's own auth (2026.12.8); `path:<dir>` for a [local skill](#local-skills-path) (2026.12.4); or `node_modules:<package>` for an [npm dependency's skill](#npm-dependency-skills-node_modules) (2026.12.17) |
| `path` | string | `skills/<name>` | Directory in the repo holding `SKILL.md`; `"."` is the repo root; `"skills/*"` takes every child directory with a `SKILL.md` (2026.12.8) |
| `ref` | string | default branch | Branch, tag, or commit. Can't be combined with `version` |
| `version` | string | — | **2026.12.4.** Follow GitHub releases: `latest`, a version, or a prefix. Not available for `git::` sources |
| `exclude` | string[] | `[]` | **2026.12.9.** Globs, relative to the skill directory, left out of the linked copy (applied before `patches`; matching `SKILL.md` is an error). The lock still pins all files |
| `frontmatter` | table | — | **2026.12.9.** Keys merged into the `SKILL.md` frontmatter after patches |
| `frontmatter_remove` | string[] | `[]` | **2026.12.9.** Frontmatter keys to remove |
| `dirs` | string[] | all | **2026.12.8.** Subset of `skills.dirs` (`global_dirs` for a global skill) to link into; `--dir` ignores it |
| `patches` | string[] | `[]` | **2026.12.6.** Unified diffs applied in order to a copy of the fetched skill |

A `path:` source takes none of `path`, `ref`, `version`, `exclude`, `patches`, or `frontmatter`.

**Directory entries** (`path = "skills/*"`, 2026.12.8) use one commit for all their skills. Each skill links under its directory name, and the table key is only a label. `exclude`, `frontmatter`, `ref`, and `version` apply to every member; `patches` isn't allowed — declare that skill on its own, which wins over the directory entry.

```bash
mise install       # with no tool argument, also fetches declared skills (a failed skill fails the command
                   # after the tools and other skills are installed)
mise skills ls
mise skills sync
```

### Adding Skills (`mise skills add`)

Added **2026.12.4**. `mise skills add [FLAGS] <SOURCE> [PATH]...` writes `[skills]` entries from a GitHub URL (a `/tree/<ref>/<dir>` URL or a `SKILL.md` URL, as the browser shows it) or from `github:owner/repo` plus the directories to add.

```bash
mise skills add https://github.com/anthropics/skills/tree/main/skills/pdf
#   → [skills.pdf] source = "github:anthropics/skills", ref = "main"
mise skills add github:jdx/hk skills/hk-configure skills/hk-debug
mise skills add --all github:jdx/hk          # 2026.12.8: one entry per skill in skills/ (else the whole repo)
mise skills add --global https://github.com/org/repo/tree/v1.2.0/skills/foo
mise skills add https://github.com/SpillwaveSolutions/design-doc-mermaid   # root skill → path = "."
```

Flags: `-g/--global`, `-p/--path <PATH>` (config file or directory — runs as if `--cd` there), `-e/--env <ENV>`, `--ref <REF>`, `--name <NAME>` (single skill), `-n/--dry-run`, `--minimum-release-age <DUR|DATE>`. Each skill is fetched **before** the config is written, so a path without `SKILL.md` leaves the config unchanged; the skill is recorded in `mise.lock` as `mise install` would. An entry with the same name is replaced; `path` is omitted when it's `skills/<name>`. A branch name containing `/` needs `--ref`.

### Removing Skills (`mise skills remove`)

Added **2026.12.11**. `mise skills remove <NAME>…` (alias `rm`; `-g`, `-p`, `-e`) deletes `[skills]` entries and keeps comments. Links go at the next `mise skills sync --prune` (at once with `skills.auto_sync` + `skills.prune`), and the lock entry at the next `mise lock`.

### Following Releases (`version`)

A `ref` naming a tag stays on that tag. `version` moves with GitHub releases, selected like a [`github:`](dev-tools.md#github-backend) tool's version: a leading `v` is stripped, prereleases are skipped unless named in full, and a release whose version is exactly what you wrote wins over longer ones. The release needs no assets (mise reads the skill from the source at its tag). Tags with no GitHub release, or other prefixes (`cli-2.0.0`), need `ref`.

```toml
[skills.hk-configure]
source = "github:jdx/hk"
version = "2"
```

**Bumping (2026.12.12):** `mise upgrade --bump` or `mise skills upgrade --bump [NAME]` rewrites `version` to the newest release at the same precision (`"2.12"` → `"2.17"`), respecting `minimum_release_age`; `mise outdated --bump` lists candidates. Skills with a `ref` and skills under `locked` are left alone.

### Patching a Fetched Skill (`patches`)

Added **2026.12.6**. Keep local changes (e.g. a narrower `description`) without forking:

```toml
[skills.web-design-guidelines]
source = "github:vercel-labs/agent-skills"
ref = "main"
patches = ["patches/web-design-guidelines.patch"]
```

- Patch file paths start at the config root; paths **inside** the diff are relative to the skill's directory under `a/`/`b/` (`a/SKILL.md`). Write one from inside the skill's directory with `git diff --relative`, or `diff -ruN original/ changed/` (without `-N`, added files appear as `Only in` lines and the patch is refused). Use `git diff` to delete a file. Binary files can't be patched.
- `mise install` applies the patches to a copy, which is what sync links; `mise.lock` still pins the commit and the digest of the fetched files. Run `mise install` again after editing a patch.
- A patch that no longer applies fails the command (naming patch, file, and hunk); `mise skills upgrade` then keeps the current commit and `mise lock --bump` writes nothing.

### Local Skills (`path:`)

Added **2026.12.4**. Link a directory where it is, so a skill kept in your repository reaches every skill directory without being published:

```toml
[skills.release-notes]
source = "path:skills/release-notes"   # relative to the declaring file's config root; absolute and ~ work
```

Nothing is fetched or locked — the agent sees edits at once; run `mise skills sync` after adding or renaming an entry. A source that goes through a link `mise skills sync` made is refused. `mise outdated` and `mise skills upgrade` ignore local skills, and `mise install` fails if the directory holds no `SKILL.md`. A skill kept inside one of the skill directories (`path:.agents/skills/release-notes`) stays there and is linked into the others.

`mise install` reads the directory after installing tools and running their hooks, so a tool that writes its own skill can do so in `postinstall` and be linked on the first run (2026.12.18).

### npm Dependency Skills (`node_modules:`)

Added **2026.12.17**. Links a skill shipped inside a package your project already has, so it matches the installed version:

```toml
[skills.foo]
source = "node_modules:@acme/foo"                         # node_modules/@acme/foo/skills/foo
frontmatter.description = "Use when changing foo config."  # 2026.12.19

[skills.toolkit]
source = "node_modules:@acme/toolkit"
path = "skills/*"                                          # every skill in the package
```

- Only named packages are looked at, in `node_modules` of the config root, then each parent up to the git root (hoisted and linked workspace packages work; Yarn PnP doesn't).
- `path` behaves as for a repository. Nothing is fetched or locked, and `outdated`/`skills upgrade` skip these. `ref`, `version`, `exclude`, `patches` aren't supported; `frontmatter`/`frontmatter_remove` are (2026.12.19).
- `mise install` before `npm install` just continues without the skill; run `mise skills sync` afterwards (e.g. from a `prepare` script), and again when a package adds, renames, or removes a skill.
- With frontmatter keys, sync links an edited **copy** (`node_modules` untouched): run sync after each package upgrade, relative references outside the skill directory break, and mise doesn't warn when upstream changes an overridden key.

### Locking Declared Skills

`mise.lock` pins each declared skill to a commit and a digest of the fetched files:

```toml
[[skills.web-design-guidelines]]
source = "github:vercel-labs/agent-skills"
path = "skills/web-design-guidelines"
ref = "main"
commit = "<the commit main named>"
checksum = "blake3:<digest of the files>"
# version/tag are also recorded for a skill with `version`
```

```bash
mise lock            # lock tools and skills
mise lock --global   # the skills of your global config
mise lock --check    # fail if a declared skill is not locked as configured
mise lock --bump     # move every tool and skill to the newest its config allows
```

- 🔴 A lockfile that records a skill has **`lockfile_version = 6`**; older mise can't read it, so update everyone sharing the file first. Writing the first skill moves a v5 file to 6, removing the last moves it back; a lockfile older than 5 needs `mise lock --upgrade` first. See [Lockfiles](dev-tools.md#lockfiles-miselock).
- For a public github.com skill locked here (or signed by a packslip), mise first asks mise-versions (`use_versions_host`) in one request and falls back to GitHub unless the files match the digest (2026.12.21).
- `mise install` adds skills to an existing lockfile (or creates one with `lockfile = true`). With an entry, mise fetches that commit and fails if the files don't match the digest. An entry stands while `source`, `path`, `ref`, and `version` are unchanged. Under `locked`, a declared skill with no entry is an error; `locked_scopes` applies by the declaring config, and `[tool_config] locked` needs an entry for each of that root's skills.
- Without a lockfile, mise remembers the commit a branch/tag/version first resolved to (no network) until you upgrade or change `ref`/`version`/`path`.
- Fetched copies are shared across projects and made **read-only** (Linux/macOS). If they're changed anyway, `mise skills ls` reports the skill missing and the next `mise install` refetches, moving the edited files to `.<name>.edited-<n>`. Use `patches` to change a skill and keep upstream updates.

### Upgrading Declared Skills

```bash
mise upgrade                       # tools and skills (not when tools are named, or with --interactive/--vulnerable)
mise skills upgrade                # every declared skill (-g, -n/--dry-run, -b/--bump, --minimum-release-age)
mise skills upgrade web-design-guidelines
mise outdated                      # lists skills as skill:<name> (--json: a shadowed global one is skill:<name>:global)
```

An upgrade re-resolves `ref`/`version`, fetches the new commit, and records it in `mise.lock`; a `ref` that is a full commit SHA never moves. Links follow with `skills.auto_sync`, otherwise run `mise skills sync` (`--global` for global skills). Since 2026.12.16, `skills upgrade`, `upgrade`, and `lock` warn once when upstream changed a `SKILL.md` key that `frontmatter`/`frontmatter_remove` overrides, showing old and new values (not `--dry-run` or `outdated`). **`minimum_release_age`** (24h by default) holds back new releases (by publish date) and new branch commits (by commit date, reading at most 1000 commits); a release named in full is taken whatever its age. Override with `--minimum-release-age 0s` or `minimum_release_age_excludes = ["github:owner/repo"]`.

### Safety

A skill is instructions (and often scripts) your coding agent acts on — read what you declare. mise downloads and links; it runs nothing from a skill. Symlinks and submodules are dropped, downloaded files aren't made executable, and a skill directory may hold at most 1024 entries (fewer than 1000 per directory). Private repos are read with your GitHub token. **Safe mode** ignores a project's `[skills]`, except that `mise lock` still pins them (2026.12.10; not `git::` sources or skills patched from outside the project); the `config` category of **paranoid mode** requires `ref` to be a full commit SHA (see Sandboxing (`mise` skill, `references/sandboxing.md`)).
