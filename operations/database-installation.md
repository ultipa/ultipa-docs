# Database Installation

Install GQLDB on a Linux, macOS, or Windows host by downloading the distribution, placing the license file, and starting the database service. The distribution is delivered as a native executable for the target platform, there is no container runtime required and no separate service stack to install. Windows is supported for the Community Edition (Windows 10/11); production deployments run on Linux.

## System Requirements

| Resource | Minimum (single-node, evaluation) | Recommended (production, single-node) |
| -- | -- | -- |
| **OS** | Linux (kernel ≥ 4.x), macOS (Darwin), or Windows 10/11 (Community Edition) | Linux x86_64 or arm64 |
| **CPU** | 2 cores | 8+ cores |
| **Memory** | 4 GB RAM | 32 GB+ RAM (sized to graph + compute cache) |
| **Disk** | 10 GB free, local SSD strongly preferred | NVMe SSD; size = 3× raw data for headroom (LSM compaction + WAL + backups) |
| **File descriptors** | `ulimit -n 4096` | `ulimit -n 65536` |
| **Network** | One open TCP port for the gRPC service (default 60061) | Same; additional ports if running HA, see <a href="/docs/operations/deployment-topologies" target="_blank">Deployment Topologies</a> |

Witness nodes in HA mode have far smaller resource needs (~50 MB RSS, tens of MB to a few GB disk depending on write rate), see <a href="/docs/operations/deployment-topologies" target="_blank">Deployment Topologies</a> for the full sizing matrix.

## Quick Install (Community Edition)

The install script downloads the latest GQLDB Community server for your platform and installs it as the `ultipa-gqldb` command.

**Linux / macOS** (in a terminal):

```bash
curl -fsSL https://download.ultipa.com/gqldb/install.sh | sh
```

**Windows 10/11** (in PowerShell):

```powershell
irm https://download.ultipa.com/gqldb/install.ps1 | iex
```

After the script completes, verify the command is on your PATH:

```bash
ultipa-gqldb -version
```

On macOS the executable is flagged by Gatekeeper on first download; if the command above fails with a quarantine error, clear the attribute:

```bash
xattr -d com.apple.quarantine "$(command -v ultipa-gqldb)" 2>/dev/null
```

This installs the **Community Edition** of GQLDB, intended for evaluation, learning, and non-commercial use. For commercial deployments, obtain the appropriate licensed distribution from your Ultipa account team. See <a href="#Commercial-Install">Commercial Install</a> below.

## Commercial Install

For production / commercial deployments, the licensed GQLDB distribution is delivered through your Ultipa account team rather than the public install script. Contact your account team to obtain:

- The signed GQLDB server distribution for your platform.
- The commercial license file matching your purchased capacity (database cap, HA membership, supported nodes).
- Any feature-specific entitlements your contract includes.

Once you have the distribution, the install steps are the same as Manual Install below.

## License

A license file is **optional**. The database starts and runs without one, it falls back to the **Free Tier** limits below. To unlock higher capacity or HA, place a license file alongside the server executable (or anywhere readable) and pass its path with `-license-file`.

| Limit | Free Tier (no license file) | Paid Tier (with valid license file) |
| -- | -- | -- |
| Max databases (graphs) | 3 | Unlimited (or as licensed) |
| Max nodes per graph | 1 million | Unlimited (or as licensed) |
| Max edges per graph | 1 million | Unlimited (or as licensed) |
| Max CPU cores used | 2 | Unlimited (or as licensed) |
| HA mode | Not available | Available with HA-entitled license |

When you start without `-license-file`, you'll see a warning in the startup log:

<p tit="Log"></p>

```
[license] WARN: no license file specified — running with free-tier limits (3 graphs, 2 cores). Use WithLicenseFile() to enable a paid license.
```

This is informational, not an error; the database is running. If you intend to stay on the Free Tier, you can ignore the warning.

> Edition vs Tier: the *edition* (Community vs Commercial) is the distribution you obtained; the *tier* (Free vs Paid) is the runtime mode, determined by whether `-license-file` points at a valid signed license. A Commercial distribution launched without a license still runs at Free Tier limits; a Community distribution given a valid license file runs at the licensed limits.

## First Boot

The minimal launch command. The executable name depends on how you installed.

**1. Community Edition:** the script installs `ultipa-gqldb` as a command, so invoke it directly:

```bash
ultipa-gqldb -db ./my.gdb -rbac -admin-pass <strong-password> -port 60123
```

**2. Direct Download / Commercial Distribution:** the executable arrives with a versioned name (`ultipa-gqldb-<version>-<platform>`); launch it from its directory:

```bash
./ultipa-gqldb-1.x.y-linux-amd64 \
  -db ./my.gdb \
  -rbac \
  -admin-pass <strong-password> \
  -port 60123 \
  -license-file ./your.license
```

Both examples include `-rbac` (along with `-admin-pass`) so the database boots with authentication enabled. Without `-rbac`, the database starts with no auth and `-admin-pass` is silently ignored — fine for a throwaway local sandbox, not for anything else.

The `-admin-pass` value only takes effect on the **first boot** of a `-db` directory — that's when the `admin` user is created. On every later restart of the same `-db`, the persisted password is what's checked at login, so you don't have to pass `-admin-pass` again (and if you do, the value is ignored). Change the password through `ALTER USER` while logged in, or use `-reset-admin-pass` for offline recovery if you've forgotten it.

So a **restart** of an already-initialized `-db` is typically simpler — drop `-admin-pass` entirely:

```bash
ultipa-gqldb -db ./my.gdb -rbac -port 60123
```

The remaining examples in this page use `ultipa-gqldb`; substitute the versioned form if your install delivers one.

### Important Flags

| Flag | Default | Purpose |
| -- | -- | -- |
| `-db` | — | **Required**. Database directory. Created on first boot. Holds all graphs, indexes, WAL, backups. |
| `-port` | `60061` | gRPC listen port. |
| `-license-file` | — | Path to license file. |
| `-rbac` | off | **Boolean toggle (no argument).** Enables role-based access control. Without it, the database runs with no auth and any client can connect. Turn it on for anything beyond a local sandbox. Must be paired with `-admin-pass` on first boot. |
| `-admin-user` | `admin` | Used with `-rbac` to set the username of the admin account **on the very first boot** of a `-db` directory. On every subsequent restart, this flag is silently ignored. |
| `-admin-pass` | — | Used with `-rbac` to seed the admin user's password **on the very first boot** of a `-db` directory. On every subsequent restart of the same `-db`, this flag is silently ignored. If you've forgotten the password, use `-reset-admin-pass` (below) for offline recovery. |
| `-log-level` | `info` | `debug` / `info` / `warn` / `error`. |
| `-log-file` | (stderr) | Log directory path. Empty means stderr only. |
| `-log-max-size` | `100` | Max log file size in MB before rotation. |
| `-log-max-files` | `10` | Max number of rotated log files to keep. |
| `-tls-cert`, `-tls-key` | — | TLS certificate and private key. Both required for TLS. |
| `-max-msg-size` | (gRPC default, 4 MB) | Max size in bytes for a single gRPC message, applies to **both** the incoming request and the outgoing response. Raise it if large `INSERT` payloads or `RETURN` result sets are being rejected with `ResourceExhausted`. The matching client-side limit must be raised too. |
| `-config` | — | YAML or JSON config file. Command-line flags override file values. Recommended for production. See <a href="#Using-a-Config-File">Using a Config File</a>. |
| `-generate-config` | — | Write a template config to `./gqldb.example.yml` (applying any other flags as initial values) and exit. Use this to bootstrap a config file with all keys and defaults visible. |
| `-cache-size` | auto (2% of memory, off-heap) | Minimum floor for the off-heap block cache. When unset, the block cache auto-sizes to 2% of available memory (min 302 MB, max 8 GB); setting `-cache-size` raises the floor. |
| `-mem-limit-bytes` | `0` (auto) | Soft memory limit. `0` = auto (**80%** of cgroup v2 `memory.high` — leaving 20% headroom for SSTable page cache — or **90%** of cgroup v2 `memory.max` / cgroup v1, otherwise **75% of host RAM**, including on Windows); `-1` = disabled. |
| `-gogc` | auto (`50` / `100`) | Go GC target percentage (`GOGC`). Precedence: `GOGC` env var > `--gogc` flag > default `50` when a memory limit is active, else Go's default `100`. Pass `--gogc=off` / `-1` only alongside an explicit `GOMEMLIMIT`. |
| `-max-unary-rows` | `0` (`10000`) | Maximum rows returned by a single-response `Gql` unary RPC (`server.max_unary_rows`). `0` uses the default `10,000`; `GqlStream` has no row limit. |
| `-bolt-listen` | off (`""`) | Optional Bolt protocol listen address (e.g., `:7687`; also `GQLDB_BOLT_LISTEN`). Lets Neo4j Bolt drivers (4.4 / 5.0–5.4, `bolt://` and `neo4j://` with `ROUTE {db: "system"}`) send GQL using existing RBAC, TLS, exact millisecond `tx_timeout`, `path{...}` property projection, and `SHOW SESSIONS`/`KILL SESSION` parity. Do not expose on untrusted networks without `-rbac`. |
| `-export-dir` | off (`""`) | Required directory for `EXPORT ... TO <file>` (`database.export_dir`). File exports are refused until set; must exist and neither hold nor lie inside `-db`. |
| `-backup-dir` | off (`""`) | Optional confinement directory (`database.backup_dir`) for `BACKUP ... TO`, `RESTORE ... FROM`, `SHOW BACKUPS FROM`, and `VERIFY BACKUP`. |
| `-max-concurrent-queries` | `0` (auto) | Server-wide concurrent query cap (`server.max_concurrent_queries`). `0` = `2 × CPU cores` (minimum 16). |
| `-max-concurrent-queries-per-graph` | `0` (auto) | Per-graph concurrent query cap (`server.max_concurrent_queries_per_graph`). `0` = matches the server-wide limit; set a lower value on multi-graph servers to isolate noisy neighbors. |
| `-max-held-query-slots-per-user` | `0` (off) | Optional cap (`server.max_held_query_slots_per_user`) on query slots one account may hold between requests (open transactions and unread Bolt results). |
| `-compute-default` | `false` | Database-wide compute default (`database.compute.default` / `GQLDB_COMPUTE_DEFAULT`) for graphs without an explicit compute setting. Pair with `-compute-memory-budget` (default 50% of memory limit). |
| `-unbounded-quantifier-depth` | `10` | Default max hop depth (`database.unbounded_quantifier_depth`) for selectorless unbounded path quantifiers (`*`, `+`, `{m,}`). |
| `-max-whole-graph-reports` | `2` | Maximum concurrent whole-graph reports (`DB.VALIDATE_GRAPH()` and `EXPORT`) for non-admins (`database.max_whole_graph_reports`). |
| `-login-cache-ttl` | `0` (off) | Optional TTL (`rbac.login_cache_ttl`, e.g. `2m`) to cache verified password digests in memory for short-lived clients while still re-checking roles/permissions. |
| `-stop`, `-stop-timeout` | `5m` | Cleanly stop the running server on `-db` (or `-config`) on Linux, macOS, and Windows without killing it. Exits `0` (stopped), `1` (error/unclean stop), `2` (timeout), or `3` (not running). |
| `-readonly` | off | Open the database in read-only mode (analysis / migration). |
| `-reset-admin-pass` | — | Offline emergency recovery — resets the admin password and exits. Stop any running server on the same `-db` path first. |
| `-version` / `-v` | — | Show version and exit. |

### See All Flags

The list above covers the flags most operators need to know. For the complete set — including timeouts, log rotation, RBAC TTLs, compaction tuning, gRPC reflection, plugin loading, MCP mode, and any build-specific options — run:

```bash
ultipa-gqldb -help
```

### Using a Config File

To query Parquet files as read-only graphs, configure `database.lake_allowed_roots` in the config file or pass `-lake-allowed-roots /srv/lake` at startup. Lake declarations are disabled by default. Start with <a href="/docs/gql/lakehouse-graphs" target="_blank">Lakehouse Graphs</a>, then see <a href="/docs/gql/lakehouse-reference" target="_blank">Lakehouse Reference</a> for all mapping options, permissions, and recovery behavior.

For anything beyond a quick local run, prefer a config file over a long string of CLI flags. The server accepts a YAML or JSON file via `-config <path>`; CLI flags override file values when both are present. Some settings — notably the `rbac.ldap` block — have no flat CLI equivalent and can **only** be configured through the file.

#### Generate a Template

The fastest way to discover the full schema and defaults is to ask the server to print one. `-generate-config` writes a fully-commented template at `./gqldb.example.yml` and exits — no other flags are required:

```bash
ultipa-gqldb -generate-config
```

The generated file ships with `database.path: ""` (you must set it before launching) and every other key at its default. To pre-bake your starting values into the template, pass them alongside `-generate-config` — each recognized flag becomes the initial value of its corresponding YAML key:

```bash
ultipa-gqldb -generate-config \
  -db /var/lib/gqldb \
  -port 60123 \
  -rbac \
  -log-level info
```

Open `gqldb.example.yml`, edit the keys you care about (the ones you don't set keep their defaults), then launch:

```bash
ultipa-gqldb -config ./gqldb.example.yml
```

#### What's in the File

The template is grouped into top-level sections — overview only; check the generated file for every key and default:

| Section | What it controls |
| -- | -- |
| `server` | listen address, port, message size, connection / keepalive / request timeouts, gRPC reflection, graceful shutdown |
| `database` | `path` (required), `read_only`, cache size, flush interval, license file, WAL sync mode, compaction tuning, plugin directory |
| `rbac` | `enabled`, admin seed user / password, session and permission-cache TTLs, and the nested `ldap` block — see <a href="/docs/rbac/ldap-authentication" target="_blank">LDAP / Active Directory</a> |
| `tls` | TLS cert and key paths |
| `logging` | level, format (`text` / `json`), slow-query threshold, log file path, rotation size and count |
| `rate_limit` | per-window request quota, window length, cleanup period |
| `transaction` | server-side transaction TTL and cleanup interval |
| `bulk_import` | per-session timeout, concurrent session caps per graph and globally |
| `metrics` | Prometheus endpoint port and path, pprof toggle |
| `audit` | audit log path and per-event toggles (`login`, `logout`, `query`, `data_modification`, `graph_operation`, `admin_operation`, `permission_denied`) |

### Precedence

When the same setting appears in multiple places, the order is:

1. **CLI flags** (highest — override the file)
2. **Config file** (`-config <path>`)
3. **Built-in defaults** (lowest — what the template ships with)

For secrets — admin password seed, the LDAP bind password — prefer environment variables (e.g. `GQLDB_LDAP_BIND_PASSWORD`) or CLI flags over the file so the secret doesn't end up in version control.

For production, foreground it under your service manager (systemd, launchd, supervisord). For ad-hoc local testing, run it under `nohup`:

```bash
nohup ultipa-gqldb \
  -db ./my.gdb -admin-pass admin11 -port 60123 \
  -license-file ./your.license -rbac \
  > gqldb.log 2>&1 &
```

The `> gqldb.log 2>&1` is shell redirection (not `-log-file`). It captures **everything** the process writes — stderr logs, stdout banners, panic traces — into a single flat file. Convenient for `tail -f` on a local sandbox. For production, prefer `-log-file <dir>` so the server's structured logs land in rotated files (governed by `-log-max-size` / `-log-max-files`), and let the service manager handle stderr/stdout separately.

## Verifying the Install

Connect with the CLI or any driver and run:

```gql
RETURN db.version()
```

If the call returns a version string, the install is functional. To confirm the license:

```gql
RETURN db.license()
```

If `db.license()` returns "not configured" or similar, the `-license-file` flag wasn't picked up.

## Stopping the Database

Use `ultipa-gqldb -stop` with the same `-db` (or `-config`) path to stop a running server cleanly on Linux, macOS, and Windows (including `-mcp-stdio` mode):

```bash
ultipa-gqldb -stop -db ./my.gdb
```

`-stop` writes a stop token beside `<db>/ultipa-gqldb.run` and waits up to `-stop-timeout` (default `5m`) for the server to finish active requests, flush writes, and close the database cleanly. It never kills the process and exits with `0` (stopped), `1` (error or unclean stop), `2` (timed out while still running), or `3` (no server running on that database).

Under a service manager, you can also use the service manager's stop command (e.g., `systemctl stop gqldb`), which sends SIGTERM. Stopping no longer waits for queued or running `CREATE INDEX` / `ALTER INDEX ... REBUILD` jobs — interrupted builds stay `pending` and rebuild automatically on the next open. SIGKILL is only safe in HA mode where another replica holds the durable state — on a single-node install, SIGKILL can lose the last `SyncAsync` window (typically ~100 ms of writes; see <a href="/docs/operations/backup-restore" target="_blank">Backup & Restore</a> for durability options).

## Updating

> **Upgrading from 6.3.x to 6.4 is one-way (Data Format 7 & Backup Format V5).** Take a full database backup with your existing binary before starting 6.4 read-write. On its first read-write open, 6.4 automatically converts edge stores to permanent node-numbered keys (`"data_format": 7`, saving ~31–39% disk space; ensure free space ≥ the size of each graph's `edges` and `edges_in` folders) and stamps `meta.json` so earlier builds (6.3.x and pre-6.4 builds) refuse converted databases and V5 backups cleanly without modifying any files. Native non-admin disk classification covers local Windows SSD/NVMe/HDD volumes in 6.4; on unclassified virtual or cloud volumes that default compute builds to the conservative HDD path, set `GQLDB_STORAGE_CLASS=ssd` (or `nvme`). Review <a href="/docs/operations/release-notes" target="_blank">Release Notes</a> and <a href="/docs/operations/diagnostics-and-repair" target="_blank">Diagnostics and Repair</a> before upgrading.

The update procedure differs between editions:

**1. Community Edition:** re-run the install script. It's idempotent and pulls the latest Community release.

On Linux / macOS:

```bash
curl -fsSL https://download.ultipa.com/gqldb/install.sh | sh
```

On Windows 10/11 (PowerShell):

```powershell
irm https://download.ultipa.com/gqldb/install.ps1 | iex
```

**2. Commercial Edition:** obtain the new distribution from your account team and replace the existing executable in place.

In both cases: stop the running database, replace the server executable, and restart with the same flags. Storage and on-disk format are backward-compatible across minor versions; major-version upgrades occasionally require a lazy migration.

For HA clusters, perform rolling upgrades. Update followers one at a time, then step down the leader. See <a href="/docs/operations/deployment-topologies" target="_blank">Deployment Topologies</a>.

## Where Things Live on Disk

Inside `-db <path>`:

| Path | Contents |
| -- | -- |
| `graphs/<name>/` | Per-graph LSM storage, WAL, property indexes |
| `tasks/` | Per-database task ledger for `SHOW TASKS` (survives restarts ~1 hour or until `DELETE TASK`) |
| `backups/` | Default location for `db.backup()` output (configurable per call) |
| `license/` | Cached license artifacts |
| `meta/` | Cluster metadata, RBAC store, ontology prefix table |

The `.gdb` directory is the entire authoritative state. Backing it up offline (with the process stopped or after a `FLUSH`) is a valid disaster-recovery strategy alongside `db.backup()` — see <a href="/docs/operations/backup-restore" target="_blank">Backup & Restore</a>.
