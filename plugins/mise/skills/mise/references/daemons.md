## Project Daemons (`[daemons]`)

**Contents**

- [Declaring Daemons](#declaring-daemons)
- [Daemon Templates](#daemon-templates)
- [Restart After an Upgrade](#restart-after-an-upgrade)
- [Tasks That Require Daemons](#tasks-that-require-daemons)
- [Groups, Namespaces, and Cross-Project Daemons](#groups-namespaces-and-cross-project-daemons)
- [Shared Server Providers ([daemon_providers])](#shared-server-providers-daemon_providers)
- [Service Presets](#service-presets)
- [Container Daemons](#container-daemons)
- [Ports and Worktrees](#ports-and-worktrees)

> The usage-field rule in `SKILL.md` applies to every task example in this file.

**Experimental** (requires `experimental = true`) and requires **pitchfork** for process supervision. Added in **2026.9.6** and substantially expanded in **2026.9.12**.

Daemons are processes that keep running *between* task invocations — a database, message broker, or dev server. mise supplies the project configuration and tool environment; pitchfork owns the processes and readiness checks.

```toml
[settings]
experimental = true

[tools]
node = "24"

[daemons]
postgres = "18"

[tasks.dev]
daemons = "postgres"
run = "npm run dev"
```

`mise run dev` installs missing tools, starts PostgreSQL, waits for readiness, then runs the task. The preset exports `DATABASE_URL` and friends and keeps data between runs. The daemon stays up after the task exits.

### Declaring Daemons

Exactly one declaration style per entry:

| Declaration | Meaning |
|-------------|---------|
| `postgres = "18"` | Service preset whose **name matches the key** |
| `preset = "postgres"` + `version = "18"` | Named instance of a preset, with overrides |
| `run = "exec npm run dev"` | Custom shell command |
| `task = "dev:core"` | An existing mise task (optionally with `args`) |
| `project = "../other"` (+ `name`) | A daemon declared by **another project** |
| `provider = "local-postgres"` (+ `resource`) | A database/account on a **shared server** from global `[daemon_providers]` (2026.9.13) — see [Shared Server Providers](#shared-server-providers-daemon_providers) |
| `image = "postgres:18"` | A container run with Docker or Podman (2026.10.24) — see [Container Daemons](#container-daemons) |

```toml
[daemons.api]
run = "exec npm run dev"
ready_port = 3000

[daemons.analytics]
preset = "postgres"
version = "18"
port = 5433
```

| Field | Type | Notes |
|-------|------|-------|
| `extends` | string | **2026.12.16.** Name of a [daemon template](#daemon-templates) to inherit keys from. |
| `run` | string | Long-running command. Use `exec` so it receives stop signals directly. Mutually exclusive with `task`/`preset`. Since **2026.10.1** it may use `{{ env.X }}` / `{{ vars.X }}` (rendered by `mise x` at launch; `[env]` values are never written into the generated pitchfork file; needs pitchfork > 2.29.0). Pitchfork's own `{{ port }}`/`{{ url }}` still work. |
| `task` | string | mise task to supervise. `args` requires it. mise is already the entry point, so it is not wrapped again unless `init` is also set. |
| `args` | string[] | Passed to the task after `--`. Requires `task`. |
| `preset` | enum | `cockroachdb` \| `nats` \| `postgres` \| `redis` \| `spicedb`. Requires `version`. |
| `version` | string | Version request for the preset's tool. |
| `init` | string \| string[] | Idempotent setup run **before** the long-running process, on every start and restart. Shares a shell with the main command. |
| `mise` | bool | `false` disables the mise tool-environment wrapper for both setup and the main command. |
| `port` | int \| `"auto"` \| table | Fixed port, or per-worktree allocation. `run`/`task` daemons also accept pitchfork's structured port table (container daemons reject it). |
| `ports` | table | A preset's additional named ports (integer, or `{ auto = true, base, stride }` per worktree since 2026.10.24), or a container's extra published ports. |
| `options` | table | Preset-specific options. |
| `data_dir` | string | Persistent preset data directory (or the host side of a container's `data_mount`), relative to the declaring project root or absolute. Defaults to mise state storage. |
| `main_checkout` | bool | **2026.12.8.** In a linked worktree, use the main checkout's daemon. Not with `provider` or `project`. See [Ports and Worktrees](#ports-and-worktrees). |
| `proxy` | string \| bool | Reverse-proxy hostname label; `false` opts out, `true` uses the daemon's name, `"@"` serves the daemon at the checkout's own address (see [Ports and Worktrees](#ports-and-worktrees)). Only a daemon with a port is routed. |
| `proxy_tls` | enum | `terminate` \| `passthrough`. |
| `proxy_idle_timeout` | duration \| `false` | **2026.9.18** (pitchfork ≥ 2.27.0). Stop a **proxy-started** daemon after this long without traffic (`"30m"`, `"1h"`). Explicit starts (`mise daemons start`, shell hook, `boot_start`) and their deps are exempt; dependencies without their own value inherit the requester's; `false` (or `"0"`) exempts even from a global default (`PITCHFORK_PROXY_IDLE_TIMEOUT`). Open connections count as activity; direct-port traffic does not. |

Readiness is configured with pitchfork's own fields (`ready_port`, `ready_cmd`, `health_cmd`, `auto`, …). Since 2026.10.5 `ready_cmd`/`health_cmd` run **through `mise x`** (so project tools are on PATH) and may be argument arrays; `depends` references are rewritten to full daemon IDs. `depends` may name a daemon that a **parent config** declares, such as a monorepo root's (2026.12.16). `hooks` passes through to pitchfork: `hooks = { on_ready = "mise run ide:datasource" }` runs after each start that passes readiness (not when already running), in the background with output discarded and failures ignored; it sees the daemon's exported variables plus `PITCHFORK_PORT`, so make it safe to repeat. `auto = ["start", "stop"]` starts/stops daemons with the shell (needs `experimental` in **global** config). A preset daemon (and a `[daemon_providers]` entry) also accepts `tool`, which installs the server from a different tool than the preset's default. Readiness checks apply **after** `init`, so anything waiting on the daemon also waits for setup. Since **2026.12.4** a **preset** daemon waits at most **5 minutes** for its `ready_cmd` (first-start initialization and `init` steps included), then stops the daemon and reports failure — override with `ready_cmd = { run = "…", timeout = "15m" }`. Custom daemons have no deadline unless the check sets `timeout`. A task-backed daemon's `task =` resolves like `mise run` in the daemon's project (`dev:core` own project, `//other/project:dev:core` another; 2026.12.1). Since 2026.12.6 mise uses a pitchfork already on `PATH` or in an installed tool's bin dir before installing one (a version requested in `[tools]` is installed if missing).

> **Minimum pitchfork versions:** 2.25.0 base · 2.26.0 proxy · 2.27.0 `proxy_idle_timeout` · 2.28.0 task daemons · 2.30.0 `{{ env.X }}`/`{{ vars.X }}` in `run`, templated `image` · 2.39.0 `proxy = "@"`, `primary_label` · 2.41.0 `[daemons_settings] label`. Docs split into `/daemons/{data,presets,sharing,worktrees}.html`.

### Daemon Templates

**2026.12.16.** `[daemon_templates.<name>]` holds keys that several daemons share; a daemon takes them with `extends`. A template starts nothing on its own.

```toml
[daemon_templates.registry]
port = { auto = true, base = 5432 }
proxy = false
env = { POSTGRES_PASSWORD = "dev" }
ready_cmd = "{{ runtime }} exec {{ container }} pg_isready -U postgres"

[daemons.db]
extends = "registry"
image = "registry.example.com/team/db:3"

[daemons.reporting]
extends = "registry"
image = "registry.example.com/team/reporting:7"
port = { auto = true, base = 5532 }
env = { POSTGRES_DB = "reporting" }        # merged with the template's env
```

- **Merge:** a key on the daemon replaces the template's (lists such as `init` and `runtime_args` included); `env`, `ports`, and `options` merge by key.
- **Not allowed in a template:** `extends` (no chaining), `project`, `provider`, `resource` — config load fails.
- **Lookup:** the project, a parent directory, or global config; for one name the highest-precedence file wins. An unknown name is an error.
- A global template serves every project (relative paths resolve against the project that extends it), but teammates need it too. `auto` ports offset linked worktrees, not separate repositories, so give projects that run together non-overlapping `base` values.

### Tasks That Require Daemons

```toml
[daemons]
postgres = "18"
redis = "8"

[tasks.test]
daemons = ["postgres", "redis"]
run = "npm test"
```

Use a string for one, a list for several, or `true` for every daemon in the task's project configuration. Already-running daemons are reused. This replaces prerequisite tasks that launch background processes and poll for readiness.

- A task with `daemons` and no `run` just starts them: `[tasks."db:start"]` with `daemons = ["postgres"]` (`mise tasks validate` accepts it since 2026.12.10).
- Startup is part of **dependency handling**: `--skip-deps` and `task.skip_depends` skip it.
- `--dry-run` validates names and the experimental setting, and reports what would start without starting anything.
- **Safe mode blocks task daemon startup.**
- **Stop after the run (2026.12.16):** `daemons = [{ name = "api", stop = "after" }, "postgres"]` (or a single table) stops `api` when the whole run ends — `depends_post` included; success, failure, `--timeout`, or Ctrl-C. `"after"` is the only value. It stays up if you started it yourself, if any task in the same or an overlapping run requires it without `stop = "after"`, or if a daemon that stays up depends on it. Its own `depends` keep running unless listed with `stop = "after"` too. Overlapping runs share it and the last one stops it, including runs waiting on a task `lock` and worktrees sharing a `main_checkout` daemon (2026.12.20; all runs need that version). `SIGTERM`/`SIGKILL` on mise leaves the daemon running.
- In a monorepo each task resolves daemon names in its own project's hierarchy, including inherited declarations. `true` covers only the project's own daemons — it never reaches into a referenced project.
- Inspect with `mise tasks info <task>`.

> ⚠️ **Subtasks do not start daemons.** The requirement is honored for tasks a run resolves up front (including their `depends`). A subtask reached through a `run = [{ task = "…" }]` entry is resolved once the run is already executing, so its own `daemons` are **not** started. Declare the requirement on the task you invoke.

> A daemon's `task` is invoked via `mise run`, so that task's `depends` run first — but its own `daemons` are skipped, since starting those would restart this daemon.

### Groups, Namespaces, and Cross-Project Daemons

```toml
[daemon_groups]
default = ["postgres", "nats", "core"]
two-cluster = ["default", "core2"]        # groups expand in place

# equivalent table form
[daemon_groups.two-cluster]
daemons = ["default", "core2"]
```

```bash
mise daemons start two-cluster
mise daemons stop --group two-cluster
```

Members must be daemons or groups **in the same project** — a group can never select outside it. A group name may not repeat a daemon name in the same project, and needs at least one member. `mise daemons start` with no names starts the `default` group when one exists, otherwise every project daemon; `stop` without names always covers every project daemon. A bare positional name selects that project's group first, then a daemon of that name; `--group` only ever selects a group.

```toml
[daemons_settings]
namespace = "services"            # fixed pitchfork namespace, else derived from dir name + path hash
namespace_per_worktree = true     # default; appends a 16-hex suffix in a linked git worktree
label = "billing"                 # 2026.12.17 (pitchfork ≥ 2.41.0): hostname project label only
```

A daemon's full ID is `<namespace>/<name>`. Namespace resolution order: `[daemons_settings].namespace` → the project's `pitchfork.toml` → the generated default. Stop the project's daemons before changing its namespace. `[daemons_settings]` **merges per key** across config files (unlike `[daemons.<name>]`, where a higher-precedence declaration replaces the whole definition). **Global and system config cannot set `[daemons_settings]`** — mise ignores those tables with a warning.

`label` lets several repositories share one hostname (`api.billing.localhost`, `web.billing.localhost`): set the same `label` in each and keep their namespaces distinct, since daemon IDs still use `namespace`. Give daemons distinct names or `proxy` labels — a duplicate is routed for neither. Projects inheriting a `namespace` from a parent config share its hostname label; give their daemons distinct names (moving an already-registered namespace needs a pitchfork newer than 2.39.0).

```toml
# run a daemon defined in another checkout
[daemons.pipeline]
project = "../mirror-pipeline"
name = "worker"

[daemons.api]
run = "npm run dev"
depends = ["pipeline"]
```

A reference **exports the daemon's port and URL under the reference's name** (2026.11.12): `pipeline` above exports `PIPELINE_PORT` and, when the daemon has a stable or declared URL, `PIPELINE_URL` — same folding rules as local `<NAME>_PORT`/`<NAME>_URL`, and a variable one of your own daemons already exports keeps its value. With the reference in a daemon's `depends`, `{{ daemons.pipeline.url }}` works in `run`, `ready_cmd`, and `env` (pitchfork ≥ 2.36.0). Preset connection vars (`DATABASE_URL`, `NATS_URL`) still stay in the defining project.

The referenced checkout must already be **trusted** — `mise run` and `mise daemons start` never trust it for you. A reference table accepts only `project` and `name`, and cannot point at another reference. The imported daemon runs in *its own* project's environment, so a preset's `DATABASE_URL` does **not** join your application's environment (only the reference's `<REF>_PORT`/`<REF>_URL` do). A missing or untrusted checkout drops the import rather than breaking the rest of your config; naming it explicitly fails with the reason.

### Shared Server Providers (`[daemon_providers]`)

**Experimental, 2026.9.13.** Instead of one PostgreSQL per checkout, run **one shared server per machine** and give each project its own database (or NATS account) on it. Providers are declared **only in global config**:

```toml
# ~/.config/mise/config.toml
[daemon_providers.local-postgres]
preset = "postgres"        # required: postgres | cockroachdb | nats  (no redis / spicedb)
version = "18"             # required
port = "auto"              # the default: the preset's port plus a per-provider offset; also ports, options, data_dir, tool
ready_timeout = "15m"      # 2026.12.4: default 5 min, then the server is stopped and start fails
```

Projects consume a provider — a provider reference accepts **only** `provider` and `resource`:

```toml
# project mise.toml
[daemons.db]
provider = "local-postgres"   # gets a checkout-specific database (derived from checkout path + daemon name)
# resource = "shared_app"     # ^[a-z][a-z0-9_]{0,62}$ — same name in several consumers = one shared DB
                              # (names starting mise_ are reserved, 2026.12.4)
```

- Starting a consumer (`mise daemons start`, a task with `daemons = ["db"]`, or `depends = ["db"]`) waits for the server **and** the database to be provisioned. mise never runs migrations; it deletes a database only through `mise daemons prune` (below). The usual preset vars (`DATABASE_URL`, …) point at the selected database; explicit `[env]` wins.
- Providers run with their own tools and a **minimal env** (no project env/tools), are never idle-stopped, and aren't part of project groups. Data lives in `$MISE_STATE_DIR/daemon-providers/<name>/data`; pruning projects never deletes it. Change settings in global config, then `mise daemons providers restart <name>`.
- **NATS** providers give each resource its own **account** (separate subjects and JetStream). `NATS_URL` then embeds that account's username/password — treat it as a credential. Custom NATS config files and TLS are rejected for providers.
- A missing provider is an error (never auto-selected). Local superuser auth — **not a security boundary**. Shared server providers are **not supported on Windows**.

### Service Presets

Presets supply the command, required tool, readiness check, data directory, and connection variables. Preset tools install on the first `mise daemons start` (2026.9.18). NATS and SpiceDB also need `curl` on PATH for their HTTP readiness checks.

> **Windows (2026.10.2):** every preset **except `redis`** (no Windows build) now runs on Windows under pitchfork's default `cmd /C` (a custom `windows_shell` is unsupported). PostgreSQL stops cleanly only with pitchfork ≥ 2.29.0 and refuses to run elevated. Hyper-V/WSL reserved port ranges (`netsh interface ipv4 show excludedportrange protocol=tcp`) may force an explicit `port`. Task daemons start **without a shell** since 2026.10.1 (pitchfork ≥ 2.28.0) so args arrive exactly — except a task daemon with `init`, which shares one shell (`cmd /C` on Windows).

> **PostgreSQL refuses to run as root (2026.9.13)** — starting a postgres daemon or provider as root fails before installing anything. In containers, run mise as a regular `USER`.

| Preset | Tool | Default port | Additional listeners | Exports |
|--------|------|--------------|----------------------|---------|
| `postgres` | `postgres` | 5432 | — | `PGHOST`, `PGPORT`, `PGUSER`, `PGDATABASE`, `DATABASE_URL` |
| `redis` | `redis` | 6379 | — | `REDIS_URL` |
| `cockroachdb` | `cockroach` | 26257 | `http_port` 8080 | `COCKROACH_HOST`, `COCKROACH_URL`, `DATABASE_URL` |
| `nats` | `nats-server` | 4222 | `monitor_port` 8222 | `NATS_URL`, `NATS_MONITORING_URL` |
| `spicedb` | `spicedb` | 50051 | `http_port` 8443, `metrics_port` 9090 | `SPICEDB_ENDPOINT`, `SPICEDB_PRESHARED_KEY` |

**Preset options** (`options.*`; file paths resolve relative to the project root, `~/` expands):

- **postgres** — `database` (created on first init; defaults to `postgres`). Uses the `postgres` user with local trust auth.
- **redis** — append-only persistence; no options.
- **cockroachdb** — `database` (`"defaultdb"`, names the connection default, does **not** create), `databases` (`[]`, created on first init; `name=region` sets a primary region), `settings` (`[]`, each an assignment like `"sql.defaults.vectorize = 'off'"`, prefixed with `SET CLUSTER SETTING`), `locality`, `max_offset`.
- **nats** — `jetstream` (`true`), `config` (a config file takes over JetStream/storage and voids `jetstream`), `tls_cert`/`tls_key` (both required to enable TLS; `NATS_URL` then uses `tls://`), `tls_ca` (requires the other two).
- **spicedb** — `datastore_engine` (`"memory"`), `datastore_uri`, `datastore_daemon` (startup order only — it does **not** make `datastore_uri` follow an automatic port), `preshared_key` (`"mise-dev-key"`). Setting only one of engine/uri is an error. `spicedb migrate head` runs before every start on a persistent datastore.

> 🔴 **Local development only.** Preset defaults use loopback addresses with no authentication or a fixed development key. For shared or untrusted environments, write a custom daemon with real auth and network restrictions.

Options used during **first initialization** (database names, cluster settings) do not modify existing data when changed. An explicit `[tools]` version must satisfy the preset's request (`postgres = "18.1"` satisfies a preset asking for `"18"`); multiple instances sharing a tool must use the same request. Explicit `[env]` values override preset defaults, and when several instances export the same variable the **last declaration wins**.

### Container Daemons

**2026.10.24**, experimental like all daemons (same `experimental = true` + pitchfork requirement). A daemon with `image` runs as `<runtime> run --rm` in the foreground, so its output is `mise daemons logs`. Docs: https://mise.jdx.dev/daemons/containers.html

```toml
[daemons.postgres]
image = "postgres:18"
port = { auto = true, base = 5432 }
env = { POSTGRES_PASSWORD = "dev" }
data_mount = "/var/lib/postgresql"
ready_cmd = "{{ runtime }} exec {{ container }} pg_isready -U postgres"
proxy = false                                   # not HTTP

[daemons.cockroach]
image = "cockroachdb/cockroach:v25.1.0"
command = ["start-single-node", "--insecure"]
port = { auto = true, base = 26257 }
ports.http = { container = 8080, auto = true, base = 27000 }   # exports COCKROACH_HTTP_PORT
data_mount = "/cockroach/cockroach-data"
ready_cmd = "{{ runtime }} exec {{ container }} cockroach sql --insecure -e 'select 1'"
proxy = false
```

| Key | Type | Notes |
|-----|------|-------|
| `image` | string | Makes the daemon a container. Can't combine with `run`, `task`, `preset`, `project`, `args`, or `provider`. mise doesn't pull or build images (`docker run` pulls on first use) and doesn't start Docker Desktop / `podman machine`. |
| `command` | string \| string[] | Replaces the image's default command. A string is shell text (like `run`); an array is passed as-is. |
| `port` | int \| `{ auto = true, base, stride }` | Host port for the main container port. `port = "auto"` alone is **rejected** (needs `base`). |
| `container_port` | int | Port the container listens on for `port`. Defaults to `base` (auto) or the port itself. Requires `port`. |
| `ports.<name>` | int \| `{ container, host?, auto?, base?, stride? }` | Extra published ports. An integer uses the same number on host and container. In a table, `container` is required; `host` is a fixed host port (defaults to `container`); `auto = true` allocates per worktree (`base` defaults to `container`). `host` and `auto` are mutually exclusive. Names use letters, digits, `_` (no leading digit) and can't be `port`, `container`, or `runtime`. Exported as `<NAME>_<PORTNAME>_PORT`. |
| `env` | table | Passed into the container **by name** (`-e VAR`), so values stay off the command line. Project `[env]` is **not** passed in. |
| `volumes` | string[] | `source:target[:options]`. A source starting with `.`, `/`, or `~` is a host path (relative to the project root, created if missing); anything else is a named volume. |
| `data_mount` | string | Absolute path inside the container kept on the host. |
| `data_dir` | string | Host side of `data_mount` (relative to project root or absolute). Default: mise state dir per project root, so each worktree has its own; `mise daemons prune` removes it. Requires `data_mount`. |
| `runtime` | `"auto"` \| `"docker"` \| `"podman"` \| `"wslc"` | `auto` (default) uses docker if on PATH, else podman (on Windows: docker, podman, then `wslc`, 2026.12.1). `MISE_CONTAINER_RUNTIME` (any docker-compatible CLI, e.g. `nerdctl`) overrides it. Looked up inside the project's tool env, so a `[tools]`-installed runtime works. |
| `runtime_args` | string[] | Extra `<runtime> run` args placed before the image, e.g. `["--shm-size=1g"]`. |

- `command`, `container_port`, `data_mount`, `runtime`, `runtime_args`, and `volumes` on a non-`image` daemon are an error (`[daemons.X].<key> requires image`).
- `init`, `depends`, `ready_port`, `ready_cmd`, `health_cmd`, `proxy`, `proxy_tls`, `proxy_idle_timeout`, `mise`, and `stop_signal` work as on a custom daemon; `init` runs on the **host** before the container starts.
- `ready_cmd`/`health_cmd` placeholders: `{{ container }}`, `{{ runtime }}`, `{{ port }}` (host port of `port`), `{{ NAME }}` (host port of named port `NAME`). `{{ runtime }}` is shell text — use it in a string command or inside `["sh", "-c", "…"]`, not as an argv element. Prefer `ready_cmd` to `ready_port`: the host port opens before the server answers.
- Ports are published on **127.0.0.1 only**, TCP only, and every published host port must differ. Like any custom daemon with a port, a container gets a proxy hostname — set `proxy = false` for databases and brokers.
- Stop runs `<runtime> stop` (10 s grace); mise sets pitchfork's stop timeout to 15 s unless you set `stop_signal` (keep yours above 10 s). A stale container from a killed run is removed before the next start.
- **Windows (2026.12.1, experimental):** container daemons run on Windows with docker, podman, or `runtime = "wslc"` (WSL 2.9.3+); mise runs the container itself (hidden `mise daemons __container`), the default `stop_signal` is SIGINT, a string `command` is split POSIX-style with no variable/glob expansion (use an array or `["sh", "-c", …]`), and a `volumes` source starting `D:\` or `\` is a host path. Containers can't be shared-server providers (and providers still don't run on Windows).

```toml
[daemons.web]
image = "nginx:alpine"
runtime = "wslc"
port = 8080
container_port = 80
```

### Ports and Worktrees

```toml
[daemons.postgres]
preset = "postgres"
version = "18"
port = "auto"                                  # primary checkout keeps 5432

[daemons.api]
run = "exec npm run dev -- --port $API_PORT"
port = { auto = true, base = 3000 }            # base is REQUIRED for custom daemons
```

| Option | Meaning | Default |
|--------|---------|---------|
| `auto` | Enables automatic allocation. Must be `true`. | Required in table form |
| `base` | Port used by the primary checkout | The preset's default; **required for custom daemons** |
| `stride` | Spacing between allocation slots | `1` |

There are **511 worktree offsets**. With defaults, PostgreSQL uses 5433–5943 in linked worktrees and Redis 6380–6890. A preset's named ports move with its primary port; a named port you set to an **integer** is used exactly as written, while `ports.<name> = { auto = true, base = 27000 }` allocates per worktree (2026.10.24; `base` defaults to that port's preset default, and the slot follows the primary port when it is auto). All configured ports must be free — **mise never searches for a free port** — and two daemons in one project cannot share a port (reported at config load, including auto named ports and container ports; collisions across worktrees or projects aren't checked, so keep bases at least 512 apart). Resolved ports are saved in the project's generated `state.json` and reused; changing `base`/`stride` re-resolves, so restart the daemon.

Custom daemons with a port export `<NAME>_PORT` (uppercased, punctuation → underscores): `[daemons.api]` → `API_PORT`, `[daemons.web-ui]` → `WEB_UI_PORT`. Names that would collide (`web-ui` vs `web_ui`, or any two non-preset daemons that would export the same `*_PORT`, such as `api` with `ports.http` and a daemon named `api-http`) or start with a digit get no variable and a warning — the daemon still runs, and pitchfork still injects `$PORT`. Independent clones and non-Git projects keep the base port; worktrees of a bare repo all get offsets.

For a server mise doesn't run as a daemon, the `worktree_slot` template filter (2026.12.16) returns the same slot auto ports use — `0` in the main checkout, `1`–`511` in a linked worktree: `PORT = "{{ 3000 + (config_root | worktree_slot) }}"` in `[env]`. Not available in safe mode.

**Share one daemon across worktrees (`main_checkout = true`, 2026.12.8):** linked worktrees use the main checkout's daemon — one process, port, and data directory, with the same exported `PGPORT`/`DATABASE_URL`/`<NAME>_URL`. Other daemons stay per worktree.

```toml
[daemons.postgres]
preset = "postgres"
version = "18"
port = "auto"
main_checkout = true
```

- `start`/`stop`/`restart`/`logs` act on the shared daemon, so stopping it affects every worktree.
- The main checkout's declaration is the one that runs; it must declare the same name and be trusted. A bare-repo worktree warns and runs its own.
- Data isn't separated per checkout — use [shared providers](#shared-server-providers-daemon_providers) for that.
- **Nested worktrees (2026.12.16):** a worktree inside its main checkout (e.g. `.claude/worktrees/fix`) inherits that checkout's tools, env, and tasks, but **not its daemons** unless they set `main_checkout = true` (on the nearest declaration, `mise.local.toml` included). Daemons from configs above the main checkout and `project` references are inherited as usual.

**Named ports on custom daemons (2026.11.6)** — a `run`/`task` daemon (e.g. a Docker Compose stack) can declare several ports; an allocated one needs its own `base`:

```toml
[daemons.stack]
run = "docker compose up"
ports.app = { auto = true, base = 8080 }
ports.db = { auto = true, base = 5432 }
ports.admin = 9000                       # an integer is used exactly as written

[env]
APP_PORT = "{{ env.STACK_APP_PORT }}"    # exported as <DAEMON>_<NAME>_PORT before the daemon starts
```

Each linked worktree adds the same slot to every auto port, and named ports join the same collision checks: mise warns when a worktree slot moves one port onto a number the primary checkout uses for another, and on start it checks named ports against daemons other checkouts are running.

**Preset named ports (2026.9.18)** export as `<NAME>_<PORT_NAME>`: a `cockroachdb` daemon named `crdb` exports `CRDB_HTTP_PORT`; a `spicedb` named `authz` exports `AUTHZ_HTTP_PORT` and `AUTHZ_METRICS_PORT` — the port actually used (default, worktree offset, or `ports.<name>`).

**Stable URLs per worktree:** every proxied daemon (has a `port`, not `proxy = false`) also exports **`<NAME>_URL`** — its hostname URL, which never changes when a port moves — so services can point at each other without port arithmetic:

```toml
[daemons.api]
run = "exec npm run dev -- --port $API_PORT"
port = { auto = true, base = 3000 }

[env]
APP_BASE_URL = "{{ env.API_URL }}"
```

**Declare a URL (2026.11.13, needs pitchfork ≥ 2.36.0)** for a daemon the proxy doesn't serve (`proxy = false`, no `port`, or a hostname collision) — a template over `port`, `ports`, and `name` that mise exports as `<NAME>_URL` (any other variable exports nothing and warns):

```toml
[daemons.cache]
run = "exec redis-server --port $PORT"
port = 6380
proxy = false
url = "redis://127.0.0.1:{{ port }}/0"   # → CACHE_URL; pitchfork also sees {{ daemons.cache.url }}
```

`proxy_tls` with `proxy = false` or without a `port` is an error.

Set `proxy = false` on any custom daemon that doesn't speak HTTP (**every preset** opts out already and keeps exporting its connection vars such as `PGPORT`/`DATABASE_URL`/`REDIS_URL`). When a port is taken, mise's warning names the daemon, the port, and whether it is the base or a worktree offset.

```bash
mise daemons                 # list configured + previously managed daemons
mise daemons ls --json       # includes resolved `port` and `port_auto`
mise daemons start [NAME…]   # installs missing tools
mise daemons start --all     # 2026.9.18: every project daemon (incl. ones a `default` group omits);
                             # never reaches other projects; not combinable with names/--group
mise daemons stop | restart | status | logs | tui
mise daemons providers ls [--json] | start | stop | restart [NAMES]…   # shared servers (2026.9.13)
mise daemons register        # prepare for on-demand startup without starting
mise daemons urls            # each daemon's port and proxy hostname URL
mise daemons prune [-n]      # drop state from deleted project directories
```

> **`mise daemons prune` drops provider databases (2026.12.4):** for each deleted checkout it also drops the PostgreSQL/CockroachDB database mise named after that checkout on a shared provider — never one with an explicit `resource`, NATS accounts, or databases created by mise before 2026.12.4. The provider must be running (otherwise the state is kept until a later prune); PostgreSQL keeps the state while clients are connected, CockroachDB drops anyway. The preview lists each database next to its checkout.

> `mise daemons start|restart|register` implicitly trust the project config (like `mise run`); safe mode refuses `mise daemons` and ignores daemon declarations.

Hostnames are `<proxy>.<project>.<tld>` in the primary checkout and `<proxy>.<worktree>.<project>.<tld>` in a linked worktree:

- **Project:** `[daemons_settings] label`, else `namespace` without its worktree suffix, else the primary checkout's directory name (a namespace read from a pitchfork file isn't used).
- **Worktree:** the linked worktree's directory name; override with `worktree_label` in a pitchfork file there (e.g. `pitchfork.local.toml`). The primary checkout has none unless a pitchfork file sets `primary_label` (pitchfork ≥ 2.39.0). Both accept pitchfork templates (2026.12.17).
- **`proxy = "@"` (2026.12.17, pitchfork ≥ 2.39.0):** drops the daemon component (`https://shop.localhost`, `<NAME>_URL` follows), and with pitchfork's `proxy.wildcard` (default on) unclaimed subdomains such as `acme.shop.localhost` reach it. One daemon per checkout; if two ask, neither gets a URL.

### Restart After an Upgrade

`mise up` doesn't restart a running server. Run it as a pitchfork daemon (≥ 2.39, supervisor running) that watches the tool's `latest` directory, for a globally declared tool:

```toml
# ~/.config/pitchfork/config.toml
[daemons.my-server]
run = "my-server serve"
mise = true
boot_start = true
watch = ["~/.local/share/mise/installs/github-acme-my-server/latest"]
```

The directory name doesn't always match the tool name — list `installs/` to find it, and don't derive it from `mise where`. Start it once with `pitchfork start my-server`.
