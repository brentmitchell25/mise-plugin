## Project Diagnostics (`[doctor]`)

**Contents**

- [Project Diagnostics ([doctor])](#project-diagnostics-doctor)

> The usage-field rule in `SKILL.md` applies to every task example in this file.

`mise doctor project` runs named checks from the project's configuration — for requirements tool versions alone cannot establish, like whether a compiler can find a native library or a database accepts connections.

```toml
[doctor.checks.openssl]
description = "OpenSSL development files are discoverable"
run = "pkg-config --exists openssl"
hint = "Run `mise bootstrap packages apply` to install the declared build dependencies."
timeout = "5s"
os = ["linux", "macos"]

[doctor.checks.database]
description = "PostgreSQL accepts connections"
run = "pg_isready --quiet"

# 2026.10.18: ordering — a check whose dependency failed reports `blocked`
[doctor.checks."examplectl:auth"]
run = "examplectl auth status"

[doctor.checks."examplectl:project"]
depends = ["examplectl:auth"]
run = 'test -n "$(examplectl config get project)"'
hint = "Run `examplectl config set project {{ vars.project }}`"   # 2026.10.17: run/description/hint are Tera
```

```bash
mise doctor project
mise doctor project --json
```

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `run` | string | *required* | Diagnostic command. **Exit zero passes**; any other code fails. Tera-rendered (2026.10.17). |
| `skip_if` | string | — | **2026.12.21** (older mise rejects the field). Command run first; **exit 0 reports `skipped`** without running `run`. Any other exit (missing command included) runs the check; a timeout, output overflow, spawn failure, or signal is `error`. Tera-rendered; same shell, dir, env, and `timeout` (applied separately). |
| `description` | string | the check name | Human-readable requirement. Tera-rendered. |
| `hint` | string | — | Remediation shown on failure. **Never executed.** Tera-rendered. |
| `depends` | string \| string[] | — | **2026.10.18.** Checks that must succeed first. A failed one makes this check `blocked`; a skipped one (`os`, `skip_if`) makes it `skipped` (2026.12.21). Unknown names or cycles are errors. |
| `timeout` | duration | `10s` | Positive duration (`500ms`, `5s`) |
| `dir` | string | the declaring config's root | Relative paths resolve from that root; `~/` and absolute used as given |
| `shell` | string | mise's inline task shell | Includes the command flag, e.g. `"bash -c"`, `"pwsh -Command"` |
| `os` | string \| string[] | run everywhere | Same selectors/aliases as tool filters (`darwin`, `win`, `amd64`, `linux/arm64`). **`os = []` is rejected.** |

- Ordinary `mise doctor` diagnoses mise itself and does **not** run these. Checks never run on directory entry or before a task — there are no implicit checks.
- Checks run **concurrently**, bounded by `jobs` (`MISE_JOBS`); set `jobs = 1` for sequential. Results stay in name order and a failure doesn't stop the others.
- A higher-precedence definition **replaces the entire check** of the same name, including its hint and dir.
- Commands get the project's environment and tool paths. Diagnostics do **not** install tools or run task dependencies/hooks. Checks are **not sandboxed**.
- Each command has a deadline and a combined **64 KiB** stdout/stderr cap; output is captured and **discarded** so a probe can't print a credential into the report. Use `description`/`hint` to explain; run the command directly for detail.
- Templates are **not rendered** in `dir`. Checks that apply to the current platform report errors in safe mode. Empty or fully platform-excluded check lists still succeed.
- Unknown `[doctor]` container options **warn** (forward compatibility); **unknown check fields are rejected** to catch typos.
- `skip_if` runs after `depends` pass, and `run` is rendered only if the check isn't skipped, so `run` may use a value that is missing where the check doesn't apply. `exec()` in a template runs outside the timeout and output cap.
- Statuses: `pass`, `fail`, `error`, `blocked`, `skipped`; the report ends with `N passed, M failed, K skipped` (skipped includes blocked) and prints hints as `hint: …` (2026.10.21). Safe mode refuses `[doctor.checks]`.
- Ordinary `mise doctor` no longer reports uninstalled `lazy = true` tools as problems (it marks them `(lazy)`, 2026.10.21) or tools installed with an explicit backend the registry lists for them (2026.10.20).
- JSON report has `checks` and `errors` arrays; config-loading errors populate top-level `errors` with `checks` empty. Plain `mise doctor --json` also prints its report with the failure in `errors` when a config fails to load (2026.12.16; config-dependent keys may be missing).

> With the experimental `verify_installs` (`mise-tools` skill, `references/dev-tools.md`) setting on, plain `mise doctor` compares installed tools with the digests in `mise.lock` and exits 1 when files differ (2026.12.12). It also warns about deprecated registry tools (2026.12.9).

> Plain `mise doctor` gained checks too: it warns when an installed plugin differs from its `[plugins]` URL/ref (2026.9.15) and when a dotfiles-history watcher is stale or outdated (2026.9.18 / 2026.10.0), with recovery advice.
