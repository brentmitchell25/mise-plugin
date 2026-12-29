## Upgrade Pull Requests (`mise upgrade --pr`) (Experimental)

**Contents**

- [Command and Flags](#command-and-flags)
- [Built-in Groups](#built-in-groups)
- [The Workflow](#the-workflow)
- [Tokens and Permissions](#tokens-and-permissions)
- [Groups ([upgrade_prs])](#groups-upgrade_prs)
- [Release Age](#release-age)
- [Pull Request Behavior](#pull-request-behavior)

> The usage-field rule in `SKILL.md` applies to every task example in this file.

**Experimental** (`experimental = true` / `MISE_EXPERIMENTAL=1`). Added **2026.12.9**. A Renovate/Dependabot replacement: upgrades, relocks `mise.lock`, commits, force-pushes to `origin`, and opens or updates a GitHub or GHES pull request. The checkout is left as it was.

### Command and Flags

```bash
mise upgrade --pr --dry-run [--json]     # plan only: branches, tools, packages
mise upgrade --pr                        # one PR per built-in or configured group
mise upgrade --bump --pr --pr-verify test    # one PR for everything (no groups)
mise deps upgrade github-actions --pr    # one dependency provider, branch mise/deps-<provider>
```

Flags: `--group <glob[,glob]>`, `--pr-conflicts` (2026.12.21; redo only mise PRs with merge conflicts, open none), `--pr-rebase <n>`, `--pr-base` (current branch), and for single-PR runs `--pr-branch` (default `mise/upgrade`), `--pr-title`, `--pr-verify <task>`. Needs a clean tree and a GitHub token; only project config is upgraded. A failing group is reported, the others still run, and the command exits non-zero.

**Single-PR mode:** without `[upgrade_prs.groups]`, passing `--bump`, `--deps`, `--vulnerable`, `--exclude`, `--pr-verify`, `--pr-branch`, `--pr-title`, or tool names puts everything in one PR on `mise/upgrade`. `--bump` moves tool requests only, not package manifests. With groups configured, `--bump`, `--deps`, `--exclude`, `--minimum-release-age`, `--pr-branch`, `--pr-title`, `--pr-verify`, and tool names are rejected.

### Built-in Groups

**2026.12.18.** A bare `mise upgrade --pr` needs no config. Each row opens its own PR when its inputs exist:

| Branch | Updates |
|---|---|
| `mise/upgrade-tools` | Tools, to their newest version (**past configured ranges**), and `[skills]` |
| `mise/upgrade-cargo`, `-npm` | Dependencies, including new majors (needs manifest and lockfile) |
| `mise/upgrade-go` | `go.mod`/`go.sum`, within the major version |
| `mise/upgrade-bundler`, `-uv` | The lockfile, within manifest ranges |
| `mise/upgrade-<name>` | Each `[deps.<name>.upgrade]` provider (one whose `files` list a lockfile such as `Cargo.lock` replaces that built-in group) |
| `mise/upgrade-github-actions` | Workflow actions; needs your own token |
| `mise/upgrade-docker` | Images in Dockerfiles, workflows, and Compose files (2026.12.21) |
| `mise/upgrade-git-submodule` | Submodules (2026.12.21) |
| `mise/upgrade-nix` | `flake.lock` inputs, Linux/macOS; `flake.nix` must be in the Git index (2026.12.21) |

Breaking package updates get a PR each. Actions and images stay on tags unless already pinned. `arbitre` (and `gh-actions-lock` when `actions.lock` is tracked) is installed if the project and `PATH` lack it. To keep a request such as `node = "24"`, define groups.

### The Workflow

```bash
mise generate github-action --upgrade-pr --token-secret UPGRADE_TOKEN --write
```

Writes `.github/workflows/mise-upgrade.yml`, which uses `jdx/mise-action/upgrade@v5` (2026.12.18; GitHub.com only, so GHES needs your own workflow running `mise upgrade --pr`, with `persist-credentials: false` on checkout). It runs Mondays and on manual dispatch, on pushes to the default branch (`--pr-conflicts`), and when a rebase box is ticked. Regenerate workflows made by an older mise, after adding groups, or after turning on `dashboard`.

Options: `--daily-group <glob>` (those groups run daily), `--name`, `--task <task>` (single-PR `--bump --pr-verify <task>` workflow; add `--deps` for lockfiles). If `origin`'s default branch is unknown, run `git remote set-head origin --auto` first.

### Tokens and Permissions

With the default `GITHUB_TOKEN`, PRs start no CI, GitHub Actions and workflow images are skipped with a warning (a custom group updating them fails), and the repository must allow Actions to create pull requests. Use a fine-grained token or a GitHub App instead:

| Permission | Needed for |
|---|---|
| `contents: write`, `pull-requests: write` | Always |
| `workflows: write` | Updating `.github/workflows/` |
| `issues: write` | `dashboard = true` |
| `packages: read` | Release ages of `ghcr.io` images |

- **Fine-grained token:** store it as a secret and pass its name to `--token-secret`.
- **GitHub App:** give the action `app_client_id` and `app_private_key` (plus `update_workflows: true` for workflow files) and set the job's `permissions` to read. The dashboard doesn't work with an App token.

Package managers and `verify` tasks run without GitHub token variables (except tool-only single-PR `--pr-verify` runs). Run this only in a trusted project.

### Groups ([upgrade_prs])

**2026.12.13.** Groups replace the built-in ones, one PR each on `mise/upgrade-<group>`. An `[upgrade_prs]` table without `groups` keeps the built-in groups and applies its settings to them (2026.12.18).

```toml
[upgrade_prs]
minimum_release_age = "7d"
automerge = true

[upgrade_prs.groups.tools]
tools = ["*"]

[upgrade_prs.groups.node-major]
tools = ["node"]
bump = true
automerge = false

[upgrade_prs.groups.cargo]
cargo = ["*"]
bump = true
breaking = "separate"
```

| Top-level key | Type | Default | Notes |
|---|---|---|---|
| `minimum_release_age` | string | unset | |
| `branch_prefix` | string | `"mise/upgrade-"` | |
| `commit_message` | string (Tera) | `"chore(deps): {{ summary }}"` | 2026.12.16. Commit subject and PR title of group PRs. Variables `summary`, `group`, `breaking`; one non-empty line. `"{{ summary \| capitalize }}"` drops the prefix |
| `automerge` | bool | `false` | 2026.12.16 at top level. GitHub auto-merge |
| `automerge_breaking` | bool | `false` | 2026.12.21. With `automerge`, also for split-off breaking PRs |
| `release_notes` | bool | `true` | 2026.12.21. Comments the GitHub release notes on each PR |
| `dashboard` | bool | `false` | 2026.12.21. Maintains a "Dependency dashboard" issue: open, age-held, closed, and failed per group. Report only |
| `fixup_authors` | string[] | `[]` | |
| `groups` | table | — | Matched in file order |

Older mise rejects unknown keys, so raise `min_version` when adopting a newer one.

| Group key | Type | Default | Notes |
|---|---|---|---|
| `tools`, `exclude_tools` | string[] (globs) | — | |
| `<provider>` | string[] (globs) | — | `cargo`, `npm`, `go`, `bundler`, `uv`, `docker`, `github-actions`, `git-submodule`, `nix`, custom. `uv`/`run` providers take `["*"]` and no `bump` |
| `bump` | bool | `false` | Past configured ranges |
| `pin` | bool | `false` | Exact versions; implies `bump` for tools |
| `breaking` | `"together"` \| `"separate"` | `"together"` | Separate PR per breaking package (never tools) |
| `dir` | string | project | Relative directory |
| `minimum_release_age` | string | top-level | A tool's own option wins |
| `age_exclude` | string[] | — | Crates, action repos, images, submodules |
| `exclude_paths` | string[] | — | Docker only; an error on a group without docker |
| `exclude_packages` | string[] | — | Actions, images, submodules, flake inputs |
| `source_urls` | string[] | — | Cargo crates by repository |
| `verify` | string | — | Task that must pass |
| `commit_message`, `automerge`, `automerge_breaking` | | top-level | Per-group overrides |

- First match wins in file order. A tool may be in one `bump`/`pin` group and one plain group.
- A cargo `bump` group also refreshes matched crates within their requirements; npm only when it takes every package, and an npm subset needs `bump`.
- Global config can't declare groups.
- `docker`, `github-actions`, `git-submodule`, and `nix` are reserved: a `[deps.<name>.upgrade]` with one of these names is ignored with a warning (2026.12.21).
- **Auto-merge** needs "Allow auto-merge" in the repository and required status checks, or the PR merges at once. Merge method: squash, else merge commit, else rebase. PRs with fixups, and split breaking PRs without `automerge_breaking`, wait for review. Removing `automerge` doesn't turn it off on an open PR.

### Release Age

Built-in groups wait **7 days** unless `[upgrade_prs].minimum_release_age` or the `minimum_release_age` setting says otherwise.

- `go`, `run` providers, and `nix` can't hold releases back: built-in groups use `"0s"`; a custom group taking them must set `minimum_release_age = "0s"`.
- Cargo needs 1.97+: older Cargo warns in built-in groups with no explicit age, and errors when an age is set.
- Git submodules go by commit and tag dates, which authors set.
- **Security fixes skip the wait** (2026.12.18): when OSV.dev has an advisory for a version in `Cargo.lock` or a JavaScript lockfile, the fixing release is taken at any age (later ones still wait). Only public-registry package names and versions are sent. If the lookup fails, everything waits.

### Pull Request Behavior

- A branch whose tip isn't mise's commit is left alone until you delete it.
- **Fixups:** commits ending `Mise-Upgrade-Fixup: <branch>`, or by a `fixup_authors` email (groups only), are kept until there is a new update.
- **Rebase box:** `mise upgrade --pr` comments a checkbox on each PR (a comment since 2026.12.16, so it works with merge conflicts); ticking it rebuilds that PR, replacing others' commits. The PR must target the default branch. `mise deps upgrade --pr` PRs have none.
- **Closed PRs stay closed** until something in the group has a newer version; reopen one to take its updates.
- A run with nothing to change closes mise's PR once its files match the base.

Docs: `https://mise.jdx.dev/dev-tools/upgrade-prs.html` (also `update-groups.html`, `update-automation.html`, `update-migration.html`)
