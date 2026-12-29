## Per-Tree Identity (git, gh, npm, Claude Code)

**Contents**

- [When to Use This](#when-to-use-this)
- [Layout](#layout)
- [Global Default](#global-default)
- [One gh Login per Tree](#one-gh-login-per-tree)
- [Override Trees](#override-trees)
- [Two `_.source` Scripts in One Tree](#two-_source-scripts-in-one-tree)
- [Git Identity (`includeIf`)](#git-identity-includeif)
- [npm and pnpm Config per Tree](#npm-and-pnpm-config-per-tree)
- [Claude Code Config Dir per Tree](#claude-code-config-dir-per-tree)
- [Verify: an `identity` Task](#verify-an-identity-task)
- [AI Agent Shells Ignore the Tree After `cd`](#ai-agent-shells-ignore-the-tree-after-cd)
- [Checklist](#checklist)

> The usage-field rule in `SKILL.md` applies to every task example in this file.

### When to Use This

Use this recipe when one machine holds work for more than one account, such as personal and work GitHub accounts, two npm registries, or two Claude Code logins, and each directory tree should use its own account automatically. mise points gh, npm, and Claude Code at a separate config directory or file per tree, and each tool keeps its own login there. No credential passes through mise or the environment. git's own `includeIf` handles commit identity, and an `identity` task checks that both agree.

Verified on mise 2026.10.25 with git 2.56.0, npm 11.20.0, and pnpm 12.17.0. The `GH_CONFIG_DIR` behavior was checked in the gh 2.108.0 source.

### Layout

```text
~/.config/mise/config.toml          # default identity for every directory
~/.config/gh                        # default gh login
~/.config/gh-work                   # gh login for the work tree
~/.config/mise/tasks/identity       # reports and verifies the identity in effect
~/work/mise.toml                    # override tree: work account, own gh, npm, and Claude config
~/work/.npmrc
~/personal/mise.toml                # optional: restates the default and adds its own .npmrc
~/.gitconfig                        # includeIf rules: git's side of the same split
```

A project config wins over the global config, and a tree's `mise.toml` applies to every directory below it, so one file per tree is enough. Trust each tree once with `mise trust ~/work/mise.toml`. An untrusted config fails with `Config files in … are not trusted`.

### Global Default

```toml
# ~/.config/mise/config.toml
[tools]
gh = "latest"

[env]
# Declares the identity for every directory without its own override.
EXPECTED_GIT_EMAIL = "you@example.com"
EXPECTED_GH_USER = "personal-user"
```

- **`EXPECTED_*`**: these are plain variables. The `identity` task compares both against what git and gh actually use.
- gh, npm, and Claude Code use their own default locations here, so nothing else is needed.

### One gh Login per Tree

`GH_CONFIG_DIR` moves gh's config, including which account is active, to another directory. Set it in the override tree and log in once from there:

```bash
cd ~/work && gh auth login     # writes to ~/.config/gh-work
gh auth status                 # shows the account this tree uses
```

- **Why not `gh auth switch`:** it changes one active account shared by every shell. A config directory per tree keeps each tree on its own account, and nothing needs switching.
- **Credentials stay in gh.** gh looks up the credential for the active user of its own config directory. Don't export it into `[env]`: every process started in the tree would then see it.
- **An exported GitHub token wins.** If `GH_TOKEN` or `GITHUB_TOKEN` is set in the shell, gh uses it instead of the tree's login. Remove the export from your shell profile.
- **git over HTTPS:** run `gh auth setup-git` once so git asks gh for credentials. gh then answers for the `GH_CONFIG_DIR` in effect, which a system `git` sees only in a fully activated shell. SSH remotes with a key per identity avoid that dependency.

### Override Trees

```toml
# ~/work/mise.toml
[env]
EXPECTED_GIT_EMAIL = "you@work.example.com"
EXPECTED_GH_USER = "work-user"
GH_CONFIG_DIR = "{{ env.HOME }}/.config/gh-work"
NPM_CONFIG_USERCONFIG = "{{ config_root }}/.npmrc"
CLAUDE_CONFIG_DIR = "{{ env.HOME }}/.claude-work"
```

A tree that matches the default can still restate it (`~/personal/mise.toml`). That's useful when the tree needs its own `.npmrc`, or when you want `identity` to show the expectation explicitly.

### Two `_.source` Scripts in One Tree

A tree sometimes needs a second, different script, such as one that sets up a proxy next to one that sets build flags. Two `_.source` keys in one `[env]` table are invalid TOML:

```text
× Invalid TOML in config file
 6 │ _.source = { path = "b.sh", tools = true, redact = true }
   ·   ───┬──
   ·      ╰── duplicate key
```

mise then rejects the **whole file**: `mise env` exits 1, and every shimmed command in that tree fails. Two forms work, and both keep per-script options:

```toml
# A: one [env] table; an array whose items are directive tables
[env]
PROXY_PROFILE = "work"
_.source = [
  { path = "{{ env.HOME }}/.config/mise/scripts/proxy.sh", redact = true },
  { path = "{{ env.HOME }}/.config/mise/scripts/other.sh", tools = true, redact = true },
]
```

```toml
# B: [[env]] blocks, resolved in order (the whole file must use [[env]])
[[env]]
PROXY_PROFILE = "work"
_.source = { path = "{{ env.HOME }}/.config/mise/scripts/proxy.sh", redact = true }

[[env]]
_.source = { path = "{{ env.HOME }}/.config/mise/scripts/other.sh", tools = true, redact = true }
```

Forms that look similar but behave differently:

| Form | Result |
|------|--------|
| `_.source = ["a.sh", "b.sh"]` | Both run in order, but plain strings carry **no options**: no `tools`, no `redact` |
| `_.source = { path = ["a.sh", "b.sh"], tools = true }` | The same options apply to **every** script |
| `[env]` and `[[env]]` in the same file | Parse error at `[[env]]` (`duplicate key`). Convert the whole file |
| `_.source` written below a `[tasks.*]` header | Belongs to that task. Uncommented, it is a parse error (`unknown field '_'`). Commented out, it silently does nothing. Keep every `[env]`/`[[env]]` block above the first `[tasks.*]` table |

**Order:** plain variables and scripts without `tools = true` resolve in the order written. A script only sees variables above it, whether earlier in the table or in an earlier `[[env]]` block (verified). Scripts with `tools = true` run after every plain entry, so they see later ones too. Still declare the variable a script reads above it, so the file reads correctly and survives dropping `tools = true`.

### Git Identity (`includeIf`)

Commit identity belongs in git config, not mise. Every git client honors it, including GUI clients and a system `git` that no mise shim wraps.

```ini
# ~/.gitconfig
[user]
	name = Your Name
	email = you@example.com
# Includes apply top to bottom and the last match wins:
# tree -> work remotes cloned elsewhere -> personal exceptions inside the work tree.
[includeIf "gitdir:~/work/"]
	path = ~/.gitconfig-work
[includeIf "hasconfig:remote.*.url:git@github.com:work-org/**"]
	path = ~/.gitconfig-work
[includeIf "hasconfig:remote.*.url:git@github.com:personal-user/**"]
	path = ~/.gitconfig-personal
```

- **`gitdir:`** with a trailing `/` matches every repository below the directory, including a fresh `git init` before any remote exists.
- **`gitdir:` only applies inside a repository.** In a plain directory under `~/work/`, `git config user.email` returns the default (verified). Don't treat that as the identity a new repo there would get.
- **`hasconfig:remote.*.url:`** matches by remote URL, so it catches work repos cloned outside the tree. It needs a remote.
- Put `user.email`, `user.signingkey`, and signing settings in the included files, so each identity signs with its own key.

### npm and pnpm Config per Tree

`NPM_CONFIG_USERCONFIG` replaces `~/.npmrc` as the **user** config. npm 11.20.0 and pnpm 12.17.0 both read the registry from the file it names (verified). Other clients may not, so check yours.

```ini
# ~/work/.npmrc
registry=https://npm.work.example.com/
```

Run `npm login` once inside the tree. npm saves the login to the file `NPM_CONFIG_USERCONFIG` names, so keep that file out of git and out of tracked dotfiles. A project-level `.npmrc` inside a repo still applies on top.

### Claude Code Config Dir per Tree

`CLAUDE_CONFIG_DIR` (default `~/.claude`) moves Claude Code's settings, session history, and plugins to another directory, giving a tree its own login. Run `claude` in the tree once and use `/login`.

- **Read at launch.** It follows the directory where `claude` **starts**. A session started elsewhere keeps its own config dir after a `cd`.
- **Set it in the shell, not in project settings.** Claude Code ignores it in project and local settings, so mise `[env]` is the right place. Write an absolute path; `{{ env.HOME }}` renders one.
- **`claude` is not a mise tool,** so no shim applies `[env]` to it. Start it from a fully activated shell in the tree, or with `mise x -- claude` from a shims-only shell. `mise x` applies the current directory's `[env]` to any command.

### Verify: an `identity` Task

A global file task reports what git and gh actually use and compares it with the tree's `EXPECTED_*` values:

```bash
#!/usr/bin/env bash
#MISE description="Report the git and gh identity in effect for the current directory"
#MISE dir="{{cwd}}"
#USAGE flag "-s --strict" help="Exit non-zero when the identity in effect differs from the tree's EXPECTED_* values"
#USAGE flag "-n --no-net" help="Skip the GitHub API call; report local configuration only"
set -uo pipefail

want_email="${EXPECTED_GIT_EMAIL:-}"
want_gh="${EXPECTED_GH_USER:-}"
mismatch=0

echo "cwd         $PWD"
echo "declares    ${want_email:-<no EXPECTED_GIT_EMAIL>} / ${want_gh:-<no EXPECTED_GH_USER>}"

# git: includeIf "gitdir:" rules are only evaluated inside a repository
if git rev-parse --git-dir >/dev/null 2>&1; then
  email=$(git config user.email || true)
  echo "git email   ${email:-<unset>}  ($(git config --show-origin user.email | cut -f1))"
  if [ -n "$want_email" ] && [ "$email" != "$want_email" ]; then
    echo "  MISMATCH  expected $want_email"
    mismatch=1
  fi
else
  echo "git email   skipped: not a repository (gitdir: rules don't apply here)"
fi

# gh: each tree has its own config directory
echo "gh config   ${GH_CONFIG_DIR:-default}"
if [ "${usage_no_net:-false}" != "true" ]; then
  login=$(gh api user --jq .login 2>/dev/null || true)
  echo "gh account  ${login:-<gh api call failed>}"
  if [ -n "$want_gh" ] && [ "$login" != "$want_gh" ]; then
    echo "  MISMATCH  expected $want_gh"
    mismatch=1
  fi
fi

if [ "$mismatch" -eq 0 ]; then
  echo "identity matches this tree"
else
  echo "identity does NOT match this tree"
  [ "${usage_strict:-false}" = "true" ] && exit 1
fi
exit 0
```

Save it as `~/.config/mise/tasks/identity`, make it executable, and run `mise run identity` (add `--strict` in scripts and hooks).

- **`dir="{{cwd}}"` is required.** A global file task otherwise runs in `~` even though its `[env]` comes from the directory you ran it in (verified). Without it, the git checks would inspect the wrong directory.
- A personal repo inside the work tree, kept personal by an `includeIf` exception, reports a git mismatch by design. Add a `mise.toml` in that repo that restates the personal `EXPECTED_*` values.

### AI Agent Shells Ignore the Tree After `cd`

**Symptom:** inside Claude Code, `gh` uses the wrong account in a pinned tree, while `mise run identity` in a normal terminal reports a match.

**Cause:** at session start, Claude Code sources `~/.zshrc` (or `~/.bashrc`) once. It saves the resulting functions, aliases, options, and `PATH` in a snapshot and replays it before every command, and no prompt hooks run afterward. Full `mise activate` produces two problems:

- **The env is frozen at the start directory.** Variables come from the start directory's environment, and a later `cd ~/work` never runs `hook-env`, so the tree's `mise.toml` never applies.
- **Shims are bypassed.** The snapshot's `PATH` lists tool install dirs **ahead of** the shims dir, so even the shims don't run.

The same steps reproduced in isolation: a command after `cd` into an override tree still saw the start tree's values.

**Fix (recommended): run `mise hook-env` before every command.** Claude Code sources the file named by `$CLAUDE_ENV_FILE` before each Bash command, and a `SessionStart` hook can write to it. Two ways to get that hook (docs: `https://mise.jdx.dev/agents/shells.html`):

- **mise's own plugin (2026.12.18):** `/plugin marketplace add https://mise.jdx.dev/claude-code/marketplace.json`, then `/plugin install mise@mise`, and start a new session. It adds the hook (picks bash or zsh itself, does nothing when `mise` isn't on the agent shell's PATH) and a short skill pointing at the docs built into your mise. It doesn't install mise or tools and never trusts config. Remove a hand-added hook, or `hook-env` can run twice. Each `CLAUDE_CONFIG_DIR` has its own plugins, so install it in every tree that sets one. Cloud sessions: add `jdx/mise` as a marketplace on claude.ai, install `mise` from it, and put `npm install -g mise` in the environment's setup script.
- **By hand:** copy the `SessionStart` hook from that page into `~/.claude/settings.json` (or a project's `.claude/settings.json`). It appends one line to `$CLAUDE_ENV_FILE` that evaluates the output of `mise hook-env -s bash`.

> **Name clash:** that plugin is also named `mise`, like the plugin in this marketplace. Both install and upstream's hook runs either way, but two `mise:mise` skills collide and only the **first installed** one is offered (observed with mise's plugin 1.0.1 next to this one). To keep this skill and upstream's hook, install this one first; or skip mise's plugin and add the hook by hand.

- The appended line (use `-s zsh` if Claude Code runs zsh) runs before **every** command, so it follows `cd`: the next command after `cd ~/work` gets the work tree's `[env]` and tools, and leaving the tree removes them. Unlike shims, the values are real shell variables — `echo $GH_CONFIG_DIR` and non-mise binaries (system `git`, `curl`) see them. In a non-interactive bash with no `mise activate`, running `hook-env` in tree A, then `cd` to tree B (still A's values), then `hook-env` again switched to B's values, and `hook-env` after `cd /` unset them (verified on mise 2026.11.13 — a simulation, not a live Claude Code session).
- It does **not** refresh mid-command: in `cd sub && node --version`, `node` is still the parent tree's. When nothing changed since the last command, `hook-env` prints nothing and costs a few milliseconds.
- The line must find `mise`. If `~/.local/bin` isn't on the agent shell's PATH, add it, or use the hand-written hook with the absolute path (`~/.local/bin/mise hook-env -s bash`).
- For a **fixed** environment for the whole session instead, write `mise env -s bash >> "$CLAUDE_ENV_FILE"` once — evaluated in the start directory, it does not follow `cd`.
- mise doesn't install missing tools here (run `mise install` first), and an untrusted config is not loaded. Worktrees need nothing extra — `hook-env` reads whichever directory the command runs in.
- Restart the agent session after editing `settings.json`.

**Other agents (2026.12.20):** mise ships plugins for them (install steps on the same page). OpenCode and Pi load the tree's env into each command with `mise env --json --require-trust`: only explicitly trusted config, even in CI; it adds and overrides variables but can't unset inherited ones, so `GH_CONFIG_DIR` inherited from the tree the agent was launched in stays. Codex, Copilot CLI, and Cursor get only a skill telling the agent to use `mise exec`/`mise run`.

**Alternative: shims-only activation** — for agents without a per-command env-file hook (Codex runs commands through the login shell). Use it when `CLAUDECODE` is set (Claude Code sets it to `1` in the shells it spawns):

In `~/.zshrc`, wrap the activation line that `mise activate --help` prints in a check: when `CLAUDECODE` is set, use `mise activate zsh --shims`, which only prepends the shims dir to `PATH`. Otherwise, use plain `mise activate zsh`.

Each shim resolves the tool **and** the `[env]` of its current directory for that one process. `gh` run in `~/work` uses the work login, and in `~` the default. Use the same pattern with `mise activate bash --shims` in `~/.bashrc`.

- **Only shimmed tools see the values.** `echo $GH_CONFIG_DIR` in the agent shell prints nothing. mise tools and `mise run`/`mise x` get the tree's env, but non-mise binaries (system `git`, `curl`) don't. That is why git identity lives in `includeIf`.
- **Cost:** every shimmed call recomputes the environment and runs every `_.source` script. A bare shim adds tens of milliseconds. A script that shells out to another CLI can add more than 100 ms per call, and a second copy of it adds the same again. Source each script once, and time a shimmed command (`time gh --version`) after changing `[env]`.
- **`env_cache` does not help.** The cache only works with a session key that full `mise activate` or `mise exec` puts in the environment, and `activate --shims` doesn't. With `env_cache` and `env_cache_redacted` both on, three shim calls still ran the script three times (verified).
- **Restart the agent session** after editing the rc file. The snapshot is taken once at start, and a session started before the edit keeps full activation.
- **IDE terminals.** Claude Code's docs say IDE extensions also set `CLAUDECODE` in their integrated terminals, so those terminals get shims-only activation too. Start `claude` there with `mise x -- claude` so it picks up the tree's `CLAUDE_CONFIG_DIR`.
- **Other agents and IDEs** that set up a shell once and reuse it may hit the same problem. If commands ignore a tree's `[env]` after `cd`, check whether the tool snapshots its shell.

### Checklist

- Define `EXPECTED_*` in the global config and in each override tree, and set `GH_CONFIG_DIR` in each override tree
- Run `gh auth login` and `npm login` once inside each override tree
- Run `mise trust` on each tree's `mise.toml`
- Give a tree that needs two scripts one array of directive tables, or convert the file to `[[env]]`. Never write two `_.source` keys in one table
- Keep `[env]`/`[[env]]` above the first `[tasks.*]` header
- Route commit identity with `includeIf "gitdir:…"` plus `hasconfig:remote.*.url:` rules, with personal exceptions last
- Use `NPM_CONFIG_USERCONFIG = "{{ config_root }}/.npmrc"` for a per-tree npm/pnpm user config
- Use `CLAUDE_CONFIG_DIR` for a per-tree Claude Code login. It is read when `claude` starts
- In Claude Code, install mise's `mise@mise` plugin or add its `SessionStart` hook by hand; for agents without such a hook, use `mise activate <shell> --shims` when `CLAUDECODE` is set. Restart agent sessions afterwards
- Check any directory with `mise run identity --strict`
