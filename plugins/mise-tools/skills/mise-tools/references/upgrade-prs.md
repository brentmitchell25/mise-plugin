## Upgrade Pull Requests (`mise upgrade --pr`) (Experimental)

**Contents**

- [What It Does](#what-it-does)
- [Command and Flags](#command-and-flags)
- [The Workflow](#the-workflow)
- [Groups ([upgrade_prs])](#groups-upgrade_prs)
- [Fixups, Rebase Box, Stale PRs](#fixups-rebase-box-stale-prs)

> The usage-field rule in `SKILL.md` applies to every task example in this file.

### What It Does

**Experimental** (`experimental = true` / `MISE_EXPERIMENTAL=1`). Added **2026.12.9**. A Renovate/Dependabot replacement: upgrades, relocks `mise.lock`, commits config and lockfiles to `mise/upgrade`, force-pushes to `origin`, opens or updates a GitHub (or GHES) PR. The checkout is left as it was.

### Command and Flags

```bash
mise upgrade --bump --pr --pr-verify test
mise upgrade --bump --deps --pr          # include project lockfiles (2026.12.11)
mise deps upgrade github-actions --pr    # one dependency provider (2026.12.13)
```

Flags: `--pr-branch` (default `mise/upgrade`), `--pr-base` (current branch), `--pr-title`, `--pr-verify <task>`, `--pr-rebase <n>`, `--group <glob[,glob]>` (comma lists 2026.12.15), `--json` (with `--pr --dry-run`). Needs a clean tree and a GitHub token. Only project config is upgraded. PR mode hides GitHub token variables from package managers and verify tasks.

### The Workflow

```bash
mise generate github-action --upgrade-pr --write      # weekly, Mondays
```

Options with `--upgrade-pr`: `--deps`, `--task`, `--token-secret <NAME>` (default `GITHUB_TOKEN`, whose PRs don't start CI), `--daily-group <glob>`. Enable "Allow GitHub Actions to create pull requests".

### Groups ([upgrade_prs])

**2026.12.13.** One PR per group, on `mise/upgrade-<group>`.

```toml
[upgrade_prs]
minimum_release_age = "7d"

[upgrade_prs.groups.tools]
tools = ["*"]
automerge = true

[upgrade_prs.groups.node-major]
tools = ["node"]
bump = true

[upgrade_prs.groups.cargo]
cargo = ["*"]
bump = true
breaking = "separate"
```

| Top-level key | Type | Default |
|---|---|---|
| `minimum_release_age` | string | unset |
| `branch_prefix` | string | `"mise/upgrade-"` |
| `fixup_authors` | string[] | `[]` (2026.12.15) |
| `groups` | table | — |

| Group key | Type | Default | Notes |
|---|---|---|---|
| `tools`, `exclude_tools` | string[] (globs) | — | |
| `<provider>` | string[] (globs) | — | `cargo`, `npm`, `go`, `bundler`, `uv`, `docker`, `github-actions`, custom. `uv`/`run` providers take `["*"]` |
| `bump` | bool | `false` | |
| `pin` | bool | `false` | Exact versions; implies `bump` for tools |
| `breaking` | `"together"` \| `"separate"` | `"together"` | Separate PR per breaking package (never tools) |
| `dir` | string | project | Relative directory |
| `minimum_release_age` | string | top-level | A tool's own option wins (2026.12.14) |
| `age_exclude`, `exclude_paths` | string[] | — | `exclude_paths` is docker only |
| `exclude_packages` | string[] | — | Actions/images (2026.12.14) |
| `source_urls` | string[] | — | Cargo crates by repository (2026.12.14) |
| `verify` | string | — | Task that must pass |
| `automerge` | bool | `false` | GitHub auto-merge, squash first (2026.12.15); needs "Allow auto-merge"; merges at once if nothing is required; split breaking PRs and PRs with fixups wait for review |

- First match wins in file order. A tool may be in one `bump`/`pin` group and one plain group (2026.12.14).
- A cargo `bump` group also refreshes matched crates within their requirements (2026.12.14); npm only when it takes every package.
- Go and `run` providers can't honor a release age: set the group's to `"0s"`.
- With `[upgrade_prs]` present, `--bump`, `--deps`, tool names, `--pr-branch` etc. are rejected. Global config can't declare groups. Regenerate the workflow after adding groups.

```bash
mise upgrade --pr --dry-run --json
```

### Fixups, Rebase Box, Stale PRs

- A branch whose tip isn't mise's commit is left alone until deleted (2026.12.13).
- **Fixups** (2026.12.15): commits ending `Mise-Upgrade-Fixup: <branch>` or by a `fixup_authors` email are kept until there is a new update.
- Each `upgrade --pr` PR ends with a rebase checkbox (2026.12.13); ticking it rebuilds that PR, replacing others' commits. `deps upgrade --pr` PRs have none. GitHub runs no workflow for a conflicted PR.
- A run with nothing to change closes mise's PR once its files match the base.

Docs: `https://mise.jdx.dev/dev-tools/upgrade-prs.html`
