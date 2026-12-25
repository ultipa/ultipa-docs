# Release Notes

This page provides the release notes and upgrade guidance for Ultipa GQLDB (server engine and gRPC/Bolt serving layer). Entries are ordered reverse-chronologically by release and focus on user-visible features, breaking changes, upgrade actions, and behavioral fixes.

## 6.4.2 (2026-12-25)

GQLDB **6.4.2** is a feature and quality release over `6.4.1`, retaining full Data Format 7 compatibility across all `6.4.x` builds.

### Upgrade & Compatibility Notes

- **Bidirectional Format 7 compatibility with `6.4.0` and `6.4.1`:** GQLDB `6.4.2` keeps Data Format 7 unchanged. Existing `6.4.0` and `6.4.1` databases and backups work bidirectionally with `6.4.2` with no migration required.
- **Upgrading from `6.3.x` or older (one-way conversion, no downgrade):** back up your database with your current `6.3.x` or older binary before opening it read-write on `6.4.2`. First read-write open converts pre-`6.4` graphs automatically to Data Format 7 (`-32.23%` settled disk footprint verified on SNB SF10; requires temporary free disk space equal to one copy of a graph's edge data). Read-only opens do not convert or modify files. Pre-`6.4` builds refuse Format 7 databases and backups cleanly without modifying data files.
- **Driver compatibility:** Existing `6.4.1` official drivers (Go, Python, Java, Node.js, and C#) decode projected paths/nodes/edges and `SHOW SESSIONS` results over both gRPC and Bolt with no driver upgrade required.

### New Features & Improvements

#### GQL Language, Stored Procedures & Schema
- **Path and element inline property projection (`path{...}`, `n{...}`, `e{...}`):** Return only needed properties directly on paths, nodes, and edges in `RETURN` / `YIELD` (plus `.{...}` anywhere an expression is accepted) while preserving native types, `_id`, labels, and edge endpoints (`path{_id, name}`, `path{}`, `path{-embedding, -bio}`, `path{*}`), backed by planner property pushdown and Bolt protocol parity.
- **Stored procedure type coverage & query parity:** `CREATE PROCEDURE` parameter and `RETURNS` signatures now support `INT32`, `INT64`, `DOUBLE`, `BOOL`, `MAP`, `DATE`, `TIMESTAMP`, `POINT`, `VECTOR`, and `VECTOR(N)` alongside core and `LIST<T>` types. Procedure bodies now support `UNWIND`, `GROUP BY`, and `UNION` / `UNION ALL` / `UNION DISTINCT`.
- **DDL & DCL idempotency parity:** Added `CREATE EDGE TYPE IF NOT EXISTS`, `CREATE OR REPLACE EDGE TYPE`, `DROP EDGE TYPE [IF EXISTS] <name> [CASCADE] [ON GRAPH <g>]`, `TRUNCATE GRAPH IF EXISTS`, `CREATE USER IF NOT EXISTS`, and `CREATE OR REPLACE USER`.

#### Session Visibility & Administration
- **`SHOW SESSIONS` / `SHOW SESSION`:** Lists active authenticated client sessions across gRPC and Bolt (including idle sessions between queries) with columns `session_id` (exact 64-bit string), `username`, `roles`, `graph`, `created_at`, `last_access`, `idle_ms`, and `is_current`. With RBAC enabled, accounts holding `MANAGE_QUERY` see all sessions while other users see only their own; when RBAC is disabled, `0` rows are returned with the same column schema.
- **`KILL SESSION` / `STOP SESSION`:** Immediately terminates a session by string or integer ID and rolls back any open explicit transactions owned by that session. Enforces `MANAGE_QUERY` for terminating another account's session and is rejected cleanly on read-only servers.
- **Configurable unary response row cap (`-max-unary-rows` / `server.max_unary_rows`, default `10,000`):** Exposes the single-response `Gql` row ceiling (`RESOURCE_EXHAUSTED` for reads, automatically retried by official drivers over `GqlStream`; `FAILED_PRECONDITION` for writes).

#### Performance, Storage & Embedded Go API
- **Unbounded quantified walk pruning:** Extended narrow walk pruning to unbounded quantifiers (`*`, `+`, `{m,}`) with path-mode-aware bounds (`TRAIL`, `ACYCLIC`, `SIMPLE`, `WALK`).
- **Inline scalar parameter memoization:** Tight expression loops evaluating scalar parameters (`$p`) now use an inline cache, reducing heap allocations in multi-anchor walks.
- **Property-cache restart deltas after scattered deletes:** When numbering gaps prevent whole-image snapshot writes after scattered deletes, compute snapshots now persist incremental property deltas so warm restarts remain fast.
- **Tombstone reclamation during full compaction:** Explicit full compaction reclaims expired tombstones when no deeper level holds files while preserving active snapshot/retention bounds.
- **Shutdown write-amplification guard:** Graceful shutdown skips rewriting large L1 tables (`>= 16 MiB` at `>= 16x` write amplification) solely to drain tiny non-urgent L0 files (`<= 2 MiB`).
- **Consistent embedded Go timeout/cancellation errors:** `db.Query` / `tx.Query` checkpoints consistently wrap execution errors into structured engine codes (`5018` / `6001`) while preserving `errors.Is` and `WaitReason`.
- **Verified production upgrade benchmarks (`6.3.7` → `6.4.2`):** Across multi-graph production knowledge-graph deployments with full-text indexes, upgrading in place to `6.4.2` reduced total disk usage by **~9%–11%** (`33 GB → 30 GB` and `37 GB → 33 GB`, converting in ~5.4–8.5 min; edge-dense graphs see up to ~32%–39% savings), cut memory footprint by **35%–47%** (cgroup peak `46.0 → 26.5 GiB`, Go heap in use `22.03 → 11.61 GB`, resident RSS `18.7 → 12.2 GiB`) while eliminating cgroup `memory.high` throttling (`4,862–22,956 → 0`), and improved query performance by **~20% to 200%+** with zero regressions (`RETURN 1`: `1.0 → 0.4 ms`; fuzzy full-text search: `11.6 → 4.2 ms` and `13.7 → 4.6 ms`, first-hit `13.9 → 3.1 ms`; warm `CONTAINS`: `189.3 → 153.1 ms`, first-hit `431.2 → 163.9 ms`; production property/range-filter traversals: `49 → 9 ms`, `29 → 8 ms`, `20 → 15 ms`).

---

## 6.4.1 (2026-12-23)

GQLDB **6.4.1** focuses on large-result streaming across all official drivers, memory footprint reductions across full-text and edge-ID caches, GC/container tuning, and RBAC/algorithm correctness fixes.

### Breaking Changes & Upgrade Notes

- **Data Format 7 compatibility:** Uses the same Data Format 7 as `6.4.0` (bidirectional compatibility with `6.4.0` / `6.4.2`; one-way conversion from `6.3.x` or older with `-32.23%` verified settled disk reduction on SNB SF10 vs `6.3.9`).
- **Driver compatibility for large results:** Updated official drivers (Go, Python, Java, Node.js, and C#) automatically negotiate 4-byte result counts with `6.4.1`+ servers. Older drivers or servers continue using the prior 65,535-item limit (`OUT_OF_RANGE` above 65,535 items).

### Added & Performance Improvements

- **Large Query Results (`> 65,535` Items and Strings):** Lifted the 65,535-element and 65,535-byte query result limit across gRPC and all 5 official drivers (Go, Python, Java, Node.js, and C#). Lists, sets, maps, nodes, edges, paths, tables, and strings larger than 65,535 entries/bytes now stream up to `-max-msg-size`. Calendar year bounds (`-32768` to `32767`) and duration month limits remain enforced (`INVALID_ARGUMENT` on unreadable parameters; signed BCE years preserved).
- **Configurable GC Pacing (`--gogc`):** Precedence is `GOGC` environment variable > `--gogc` flag > default `50` when a memory limit is active (cutting transient heap headroom roughly in half) or `100` otherwise. Set `--gogc=-1` (`GOGC=off`) only alongside an explicit `GOMEMLIMIT`.
- **Container Cgroup v2 Memory Headroom:** Auto-detected container memory limits now target **80%** of cgroup v2 `memory.high` (down from 90%), leaving 20% headroom for memory-mapped SSTable page cache (`memory.max`, cgroup v1 limits, and the 75% host-memory default remain unchanged; `--mem-limit-bytes=-1` disables auto-detection).
- **Lower Full-Text, Edge-ID & WAL Memory Footprint:**
  - Redesigned in-memory full-text index structures, reducing live heap usage by **70.4%** while accelerating full-text loading by **18%–24%** and multi-term fuzzy search by up to **29%**.
  - Compacted in-memory edge-ID caches (`EDGE_ID ENABLED`), reducing memory consumption by **42%–61%** and skipping redundant startup work on empty or idle graphs.
  - Eliminated redundant WAL buffering and consolidated per-store background workers into shared coordinators across multi-graph servers.
- **Native Non-Admin SSD/NVMe Detection on Windows:** Windows servers detect local NVMe, SSD, and physical HDD volumes accurately without administrator privileges (virtual and network mounts retain conservative defaults unless `GQLDB_STORAGE_CLASS` is set).
- **Built-in Functions, Exact Integer Aggregates & Diagnostics:**
  - Added `TO_DECIMAL(val[, scale])` (round-half-to-even) alongside `ROUND()` (round-half-away-from-zero); documented `REPLACE(s, '', repl)` empty-search insertion; computed exact integer `SUM()` in 128-bit precision (`INT64` when it fits, nearest `FLOAT` beyond `INT64`, order-independent) and exact integer `AVG()`.
  - Clarified cross-type comparison rules (`<`, `<=`, `>`, `>=`, `=` false between numbers and strings; `ORDER BY`/`MIN`/`MAX` total ordering) and RBAC additive `ALLOW` union vs `DENY` precedence.
  - Added `fulltextReady` and `fulltextLoading` rows to `SHOW COMPUTE STATUS`, parameterized `EDGE_BY_ID_LOOKUP` (`~0.005 ms`), and `DB.PLAN_CACHE_STATS()` admission/parse counters.

### Bug Fixes

- **Graph-Level RBAC Enforcement on `INSERT OVERWRITE` & `UPSERT`:** Graph-level roles with `READ` and `INSERT` (without `UPDATE`) can no longer overwrite existing nodes or edges, matching `SET` and label-level behavior while still allowing net-new inserts. Also filtered/refused unauthorized graphs in `SHOW GRAPHS`, `SHOW COMPUTE GRAPHS`, `DESCRIBE GRAPH`, `SHOW GRAPH TYPES`, and `DESCRIBE GRAPH TYPE`.
- **Prompt Cancellation Across All Built-In Algorithms:** Added inner-loop cancellation checks across all built-in graph algorithms and ~1,000-node batch checkpoints in `algo.*.write` tasks so `KILL QUERY`, `STOP`, disconnects, and deadlines stop execution promptly and free slots.
- **Atomic Auto-Commit Procedure Statements:** Individual DML statements inside an un-transacted `CALL` now execute atomically in their own implicit transaction on failure, while earlier completed statements stay committed unless wrapped in `START TRANSACTION` or `ATOMIC {}`.
- **`AI.COSINE` Zero-Vector Handling:** Returns `NaN` when either input vector has zero magnitude instead of `0.0` (which indicates orthogonal non-zero vectors).
- **Property Indexes, Compute Status, Vector Bounds & Bolt Parity:** Fixed concurrent property-index readiness/teardown handling, eliminated brief torn `SHOW COMPUTE STATUS` snapshots, fixed `CALL ... ON <projection>` immediately after `SET COMPUTE REBUILD` / restore, fixed multi-property `SET ... RETURN properties(n)` false write conflicts, validated `VECTOR` dimensions against buffer length before allocation, preserved `CreateGraph` `description` metadata, and kept Bolt `tx_timeout` exact to the millisecond with `ROUTE {db: "system"}` support.

---

## 6.4.0 (2026-12-20)

GQLDB **6.4.0** introduces **Data Format 7** (node-numbered edge storage), **Backup Format V5**, persistent per-database task records, Personalized PageRank, and key compute/DDL behavioral changes.

### Breaking Changes & Upgrade Notes

#### 1. One-Way Data Format 7 & Backup Format V5 (No Downgrade)

- **Take a full backup with your existing `6.3.x` binary before starting `6.4` read-write.**
- On first read-write open, `6.4.0` automatically converts pre-`6.4` graphs to Data Format 7 (storing permanent node numbers in edge keys rather than hashed keys), reducing on-disk footprint by **31%–39%** (verified **-32.23%** on SNB SF10, `31.47 GiB → 21.33 GiB` in ~6m10s open+convert, with lower peak open RSS `52.54 → 42.49 GiB`; LiveJournal 69M edges ~52 s; Twitter 1.47B edges on HDD ~13 minutes). Keep temporary free disk space equal to one copy of each graph's edge data during conversion.
- Backups write **`"version": 5`** (restoring formats `"1.0"` through `5`). Every `6.3.x` or older binary refuses Format 7 databases and backups without modifying files. Read-only opens do not trigger conversion.

#### 2. `SET COMPUTE ENABLED` Persists Autoload by Default

- A graph enabled via `ALTER GRAPH <g> SET COMPUTE ENABLED` now automatically rebuilds its compute engine on every restart regardless of `-compute-default`, unless `ALTER GRAPH <g> SET COMPUTE AUTOLOAD OFF` is explicitly set.
- `MEMORY_LIMIT`, `TOPOLOGY_LIMIT`, `PROPERTY_LIMIT`, and `SET COMPUTE ENGINE` take effect on the next build (`ALTER GRAPH <g> SET COMPUTE REBUILD` if already loaded).
- Calling an algorithm on a compute-enabled graph whose topology is unloaded emits a warning explaining the reason (`AUTOLOAD OFF`, memory budget, or failed build).

#### 3. `COMPACT` Scope Changed to Current/Named Graph Only

- Both bare `COMPACT` and `COMPACT GRAPH <g>` now compact only the target (or current) graph rather than all graphs in the database. Whole-database compaction is reserved for administrators (`Admin.Compact` / embedded `DB.Compact()`). Compaction also continues past damaged SSTable blocks across healthy stores before reporting unreadable files.

### Added, Changed & Fixed

- **Personalized PageRank:** `algo.pagerank` accepts `sourceNodes` (aliases `source_nodes`, `seeds`) to bias teleportation toward seed nodes.
- **`YIELD *` & singular algorithm inspection:** `YIELD *` works across `CALL`, `NEXT YIELD`, and standalone `YIELD`; `SHOW ALGO` and `DESCRIBE ALGO` work alongside plural forms.
- **Per-database task ledger:** Finished `SHOW TASKS` records persist in per-database `tasks/` folders for ~1 hour after completion (or until `DELETE TASK`), isolated across databases and servers on the same host.
- **Algorithm & similarity guardrails:** Resolved the non-compute `algo.wcc` crash on graphs >10K nodes; capped unbounded `algo.similarity` calls at 1,000,000 candidate pairs (plus `topK` alias for `top_limit`); added clear missing-`propertyKeys` error reporting in `algo.kmeans`; improved deterministic ordering and multi-edge deduplication across `algo.wcc`, `algo.pagerank`, `algo.k1coloring`, `algo.maxflow`, and `algo.mincostflow`.
- **DDL, RBAC & backup/restore reliability:** `ALTER GRAPH old RENAME TO new` migrates all `GRANT`/`DENY` rules, active session default graphs, and projections; `DROP NODE ... CASCADE` removes dependent indexes/constraints/compute scopes and updates/drops referencing edge types cleanly; closed-graph `SET COMPUTE PROPERTY` routes node vs. edge labels from schema before data exists; `BACKUP`/`RESTORE` respect `KILL`/timeout/deadline cancellation and `-backup-dir` confinement across `DB.BACKUP`/`DB.RESTORE`/`DB.BACKUPS`; backups capture internal edge counters atomically so restored graphs never collide on `_uuid` numbers.

---

## 6.3.3 (2026-11-25)

GQLDB **6.3.3** is a major release covering changes since the **6.2.157** baseline. Review the breaking changes and upgrade actions below before upgrading an existing deployment.

### Breaking Changes & Upgrade Notes

#### 1. One-Way Data Format 4 & Backup Format v2 (No Downgrade)

- **Take a full backup with your existing 6.2 binary before starting 6.3.3 read-write.**
- On its first read-write open, 6.3.3 stamps `meta.json` (`"data_format": 4` plus a compatibility refusal marker) and begins writing format-4 SSTable files (slim edge records and bottom-level zero-sequence entries). Read-only opens do not write the marker.
- Backups taken by 6.3.3 record backup format `"version": 2`. GQLDB 6.3.3 restores both v2 backups and legacy `"1.0"` backups.
- **No downgrade:** every build prior to 6.3.3 (6.2.67 through 6.3.2) refuses to open a 6.3.3-marked database and refuses to restore a 6.3.3 backup without modifying any files. To roll back, restore the pre-upgrade backup using the earlier binary. Do not remove the format marker from `meta.json` by hand.
- Data files holding keys of 64 KiB or larger are written in format version 3 (supported on 6.3.2 and later), with explicit key and value write-size limits.

#### 2. File Export Lockdown (`-export-dir` & `EXPORT_FILE`) and Tighter Access Controls

- **`EXPORT ... TO <file>` is disabled by default** until an operator configures `-export-dir <dir>` (`database.export_dir`). The export directory must already exist and may neither contain nor lie inside the `-db` directory, or the server refuses to start. Destination paths must stay within `-export-dir` (symlinks escaping the root, `..`, Windows junctions, device names, and alternate data streams are refused).
- **New `EXPORT_FILE` privilege:** file exports require the database-scoped `EXPORT_FILE` right (`GRANT EXPORT_FILE ON DATABASE TO ROLE <role>`). Built-in administrators and `backup_admin` hold it; `BACKUP` alone does not imply `EXPORT_FILE`. `EXPORT` without `TO` still requires only `READ`.
- **Label-restricted accounts:** users whose read access is restricted to specific node or edge labels are now refused `EXPORT` statements and the bulk `Export` RPC (`PERMISSION_DENIED`), and AI functions/MCP tools expose only their permitted labels without counts.
- **Server-side file reads:** `LOAD DATA`, `LOAD ONTOLOGY`, and `LOAD PREFIX ALL` reading from a server file path (and `LoaderService` calls with a `source` and no upload) now require the database-scoped `RESTORE` privilege. `SHOW BACKUPS FROM '<folder>'` now requires the `BACKUP` privilege.

#### 3. Strict Stored Procedure Parameter & Return Types

- Stored procedure parameter and return-column types declared in `CREATE PROCEDURE` are now **strictly enforced** on both the interpreter and bytecode VM (including nested calls). Type mismatches now raise an error instead of emitting a warning and passing the value through.
- `NULL` is accepted for every type. Lossless numeric conversions remain allowed (whole `FLOAT` values in `[-2^63, 2^63)` for `INTEGER`, integers up to `2^53` in magnitude for `FLOAT`, and `INTEGER`/`FLOAT`/`DECIMAL` for `DECIMAL`). Strings are no longer coerced to numeric/boolean types, fractional floats are rejected for `INTEGER`, and non-strings are rejected for `STRING`.
- Two new signature types are supported: `DECIMAL` and `ANY`. Defaults of `NULL` and negative numbers (for example, `n: INTEGER = -3`) are now accepted.
- **Action before upgrading:** check existing procedure calls on 6.2 for type-mismatch warnings and update signatures (using `CREATE OR REPLACE PROCEDURE` or `ANY`) or add explicit casts (`TO_INTEGER`, `TO_FLOAT`, `TO_DECIMAL`, `TO_STRING`, `TO_BOOLEAN`).
- A stored procedure called `ON` a projection now executes on that projection or is refused if unsupported, instead of silently running on the full graph.

#### 4. `DEGRADED` Graph Open Behavior & Dry-Run `DB.REPAIR_STORAGE()`

- When a read-write open encounters a damaged or unopenable SSTable file, GQLDB sets the damaged file aside and serves the graph in **`DEGRADED`** state rather than leaving it wholly unavailable (read-only opens still mark the graph `UNAVAILABLE`). Every statement, non-query RPC, and MCP tool call targeting a `DEGRADED` graph returns a warning explaining that answers may be incomplete.
- **`DB.REPAIR_STORAGE('<graph>')` is now dry-run by default** and reports degraded/set-aside files without modifying anything. To accept the data loss and return the graph to `READY`, run `RETURN DB.REPAIR_STORAGE('<graph>', {confirm: true})`, or restore the graph from a backup taken before the damage.
- **Monitoring action:** gRPC `Health.Check` and `Health.Watch` keep `status = SERVING` while a graph is `DEGRADED` and surface affected graphs in the new `degraded_graphs`, `unavailable_graphs`, and `message` fields. Update health monitors to alert on non-empty `degraded_graphs` / `unavailable_graphs` and sign monitors in as an administrator so `__system__` is included. See <a href="/docs/operations/monitoring#Health-Checks" target="_blank">Monitoring → Health Checks</a>.

#### 5. Incremental Backup Chain Notice (Upgrading from 6.2.67–6.3.2)

- Incremental backups and restores on 6.2.67–6.3.2 could restore older values or deleted rows from delta files or allow incrementals after a `TRUNCATE GRAPH` / `DROP`+`CREATE` or bottom-level deletion drop.
- GQLDB 6.3.3 fixes incremental restore ordering by sequence number, refuses restoring an incremental onto a mismatched base, and automatically writes an unsafe incremental as a full backup with a warning.
- **Action:** take a fresh full backup after upgrading if you maintain incremental backup chains.

#### 6. Changed Defaults & Operational Behavior

- **Default memory soft limit (75% of host RAM):** when neither `GOMEMLIMIT`, `--mem-limit-bytes`, nor a cgroup memory limit is set (macOS, Windows, or Linux outside a limited cgroup), the server now sets its Go soft memory limit to **75% of machine memory** and reads host RAM on Windows. Pass `--mem-limit-bytes=-1` to run without a limit.
- **Per-graph query concurrency default:** raised from `cores / 2` (min 8) to match the server-wide limit (`2 × cores`, min 16). On multi-graph deployments where one graph should not take all slots, configure `-max-concurrent-queries-per-graph`.
- **Sustained write backpressure (L0):** non-bulk writes now throttle when LSM level 0 reaches `2 × l0-compaction-trigger` (default 8 files) and wait at `4 × trigger` (default 16 files), keeping L0 bounded under sustained disk pressure.
- **Server stop & in-flight index builds:** stopping the server no longer waits for queued or running `CREATE INDEX` / `ALTER INDEX ... REBUILD` jobs. Interrupted builds remain `pending` and rebuild automatically on next open.
- **Unbounded path quantifiers & path-result limits:** selectorless unbounded quantifiers (`*`, `+`, `{m,}`) cap at 10 hops by default (configurable via `-unbounded-quantifier-depth`) and emit a warning. Shortest/any selectors (`ANY SHORTEST`, `SHORTEST`, `ALL SHORTEST`, `ANY`, `KHOP`) now search unbounded depth between endpoints instead of silently stopping at 10 hops. When a path-result limit is configured, exceeding it now raises an error instead of silently truncating results.
- **Write-only trailing `CALL`:** a write statement ending in a write-only `CALL { ... }` that returns nothing now returns 0 rows (matching statements ending in `INSERT`).
- **MCP procedure tools:** `proc.*` tools now pass arguments positionally according to `x-gqldb-parameter-order` instead of packing arguments into a single JSON map, and only registered tools may be invoked.

#### 7. Post-Upgrade Optional Commands

- **Activate the never-written-property shortcut on existing/restored graphs:** run `RETURN DB.REBUILD_STATS()` once per graph so read-only queries filtering on a node property never written in that graph return 0 rows immediately with a warning.
- **Backfill the covering incoming-edge index on existing graphs:** run `RETURN DB.REPAIR_LABEL_INDEX()` once per graph so reverse edge traversals (`<-`) can resolve source node `_id` and edge `_id` directly from `edges_in` without random edge-record reads.

#### 8. Upgrading Directly from `6.2.142` or Earlier

- **Pre-6.2.142 SST key-order check:** run the new read-only `ultipa-gqldb-keyorder-check` utility before upgrading to estimate first-open repair time. On first read-write open, 6.3.3 proves key order on unstamped pre-6.2.142 SST files and rewrites any out-of-order files before serving (read-only opens refuse disordered stores until opened read-write once).
- **Pre-6.2.140 multi-property fulltext indexes:** automatically rebuilt once on first open (the 6.2.140–6.2.143 memory-limit collision with compute autoload is resolved).
- **Pre-6.2.142 prior data-integrity checks:** if upgrading from `≤ 6.2.141`, inspect databases for pre-existing wrong-graph algorithm writes or stripped node labels from concurrent procedure writes during compute rebuilds, and note that `UNIQUE` and `NOT NULL` constraints are enforced on updates.
- **Pre-6.2.144 clean-close log wording:** the first open of a cleanly closed database last saved by `≤ 6.2.143` now logs that it was saved by an older release (with no data at risk) rather than reporting that it was not closed cleanly.

---

### Added

#### Protocols, Connectivity & Server Operations

- **Optional Bolt protocol endpoint (`-bolt-listen` / `GQLDB_BOLT_LISTEN`, off by default):** supports Bolt 4.4 and 5.0–5.4 (`bolt://` and `neo4j://`), allowing existing Neo4j Bolt drivers and tooling to run GQL with GQLDB's RBAC, TLS, rate limits, and connection/request-memory guards. Do not expose without `-rbac` on untrusted networks.
- **Clean cross-platform server stop (`ultipa-gqldb -stop` / `-stop-timeout`):** stops a running server cleanly on Linux, macOS, and Windows (including `-mcp-stdio` mode) using `<db>/ultipa-gqldb.run` and `.stop` files, with exit codes `0` (stopped), `1` (error/unclean stop), `2` (timeout), and `3` (no server running).
- **Configurable query concurrency & per-user held slot caps:** added `-max-concurrent-queries` / `-max-concurrent-queries-per-graph` (`server.max_concurrent_queries` / `server.max_concurrent_queries_per_graph`), optional per-user held query slot cap `-max-held-query-slots-per-user` (`server.max_held_query_slots_per_user`, default `0`/off), 4 reserved administrative slots so `SHOW QUERIES`, `KILL QUERY`, `SHOW TRANSACTIONS`, `STOP`/`KILL TRANSACTION`, and `RESET TRANSACTIONS` execute even under slot saturation, and `SHOW QUERIES`/`TOP`/`KILL 'bolt-N'` management for Bolt connections holding slots.
- **Directory confinement & report bounds:** added `-backup-dir` (`database.backup_dir`) for backup/restore/verify path confinement, `-export-dir` (`database.export_dir`) + `EXPORT_FILE` privilege for file exports, and `-max-whole-graph-reports` (`database.max_whole_graph_reports`, default `2`) to bound concurrent `DB.VALIDATE_GRAPH()` and `EXPORT` operations.
- **Opt-in remembered sign-ins (`-login-cache-ttl` / `rbac.login_cache_ttl`, default `0`/off):** avoids repeated bcrypt cost for short-lived connections while still validating roles/permissions afresh and invalidating on password or account changes.
- **Standalone key-order checker (`ultipa-gqldb-keyorder-check`):** read-only CLI (`-json`, exit codes `0`/`1`/`2`) to inspect pre-6.2.142 data directories safely alongside a live server.
- **Opt-in low-latency request-path spin prototype (`-grpc-spin-us` / `GQLDB_GRPC_SPIN_US`, default `0`/off, Linux/macOS):** short busy-poll window on a connection reader for back-to-back single-client latency testing.
- **Experimental bounded crash recovery (`GQLDB_RECOVERY_CHECKPOINT_INTERVAL`, off by default):** checkpoint-based crash recovery on Unix/hard-link filesystems.

#### Observability & Health

- **Engine Prometheus metrics & plan-cache introspection:** `/metrics` now exports engine-level `ultipagqldb_*` metrics (including plan cache, parse cache, statement, heap, and goroutine series), and `RETURN DB.PLAN_CACHE_STATS()` returns per-graph plan cache counters.
- **Detailed `PROFILE` operator breakdown:** `PROFILE` now reports every executed operator with its `NEXT` stage, in-memory route, elapsed time, allocations, and row counts.
- **Extended gRPC health reporting & non-query warnings:** `Health.Check` and `Health.Watch` now expose `degraded_graphs`, `unavailable_graphs`, and `message` (RBAC-filtered; `Watch` polls every 5 s and terminates cleanly on server stop). Non-query RPCs (`Insert*`, `*BulkImport`, `Load*`, `UseGraph`, `GetGraphInfo`, `Compact`, `GetStatistics`, `Explain`, `Profile`) and MCP tool responses now carry graph/statement warnings.

#### Querying, Transactions & Computing Engine

- **Storage-level statement & transaction snapshots:** read-only statements outside transactions observe one atomic moment across nodes, labels, and edges; explicit `START TRANSACTION` / `BEGIN` captures repeatable-read snapshots on storage-backed graphs.
- **Never-written node property shortcut:** read-only non-transactional `MATCH` predicates referencing a node property never written in the graph return 0 rows immediately with a warning.
- **Configurable unbounded quantifier depth:** added `-unbounded-quantifier-depth` (`database.unbounded_quantifier_depth`, default `10`).
- **Database-wide compute default & memory budget:** added `-compute-default` / `database.compute.default` / `GQLDB_COMPUTE_DEFAULT` (shipped **off** by default), `-compute-memory-budget` / `database.compute.memory_budget` (default 50% of memory limit), and `enabledBy` reporting in `SHOW COMPUTE STATUS` / `SHOW COMPUTE CONFIG`.
- **Opt-in versioned compute reads (preview, off by default):** added `GQLDB_COMPUTE_VERSIONED_READS=on` (with `GQLDB_COMPUTE_VERSION_WAIT=1s`) to serve exact statement and transaction snapshots from the compute engine alongside concurrent writes, plus the fallback gate switch `GQLDB_COMPUTE_SNAPSHOT_READS=on` (off by default). *(Preview feature; large-scale mixed-workload performance has not yet been verified at scale.)*
- **Lakehouse compute edge property caching:** Lakehouse (Parquet) graphs can now cache edge properties in the compute engine via `SET COMPUTE PROPERTY` (which is now all-or-nothing across all graph types).
- **LZ4-compressed sealed restart images:** clean shutdowns write LZ4-compressed restart images (image format 2) for the compute topology (`GQLDB_TOPOLOGY_SNAPSHOT=off` disables), compute property caches, and node ID cache to accelerate restarts.

---

### Changed

- **Logging & block cache sizing:** normal per-request completion logs moved from `INFO` to `DEBUG` with buffered flushing (every 100 ms, on `WARN`, and on signals). The block cache is now auto-sized (2% of available memory, off-heap) and `-cache-size` acts as a minimum floor.
- **Compute-building fallback:** while a graph's compute engine is building, traversals and algorithms now fall back to storage with a warning instead of failing, and failed builds automatically retry up to 6 times.
- **AI per-account isolation:** `ai.gql` and `ai.read` conversations are now scoped per RBAC account, and label-restricted users see only permitted labels in AI schema snapshots.
- **Deterministic graph algorithms & defaults:** built-in algorithms now break ties deterministically by `_uuid` (or `_id` for similarity) across thread counts and storage/compute paths. LPA defaults `maxIterations` to `10` with convergence threshold `< 1e-4` and refuses `seed < -1`. Leiden has been rebuilt with full refinement to guarantee connected communities. Exact `algo.knn` compares all co-neighbours in both directions and writes per-node lists in write mode.

---

### Fixed

#### Backup, Restore & Storage Durability

- **Incremental backup & restore integrity:** fixed incremental restores returning older delta values or resurrected deleted rows, refused mismatched-base incremental restores, and automatically promoted unsafe incrementals (after `TRUNCATE`, `DROP`+`CREATE`, or bottom-level deletion drops) to full backups with a warning.
- **Bulk import crash recovery:** checksummed bulk undo records (format 2) prevent `SIGKILL` during writes from leaving zero-extended files marked damaged on reopen; unfinished bulk imports are hidden from reads while being discarded on recovery.
- **WAL durability, compaction & shutdown:** fixed async WAL kill windows losing more than 100 ms of acknowledged writes, prevented `COMPACT GRAPH` from rewriting files during an active backup, fixed a fulltext index crash window that could remove a live store folder, ensured `TRUNCATE GRAPH` background deletion completes on close, and fixed live-copied databases missing WAL records.
- **Licensing & platform fixes:** prevented a race creating unlocked license claim files, bounded macOS `system_profiler` calls during hardware fingerprint collection, and resolved Windows file-handle sharing and path formatting issues.

#### Query Execution & GQL Semantics

- **Correctness under `NEXT`, `CALL`, `MERGE`, and expressions:** fixed nodes/edges inside expressions (`collect(b)`, `[b]`, `{n: b}`, `CASE`) losing properties, outer properties not loading inside `CALL {}`/`FOREACH`/`EXISTS`/`COUNT`/`VALUE` and 3+ stage `NEXT` chains, query parameters lost in later `NEXT` stages, `MERGE` outline `WHERE` missing bound properties, and carried nodes ignored in subsequent `MATCH` stages with compute enabled.
- **Paths, quantifiers, and aggregates:** fixed quantified patterns with bound end nodes skipping end-pattern predicates, closed walks under `WALK`/`SIMPLE` shortest paths, `ALL SHORTEST ... LIMIT` failing past 1M paths or overflowing integer counts, `OPTIONAL MATCH`/`NEXT` inline `_id` and count/group-by shortcuts, exact `{n}` quantifier bounds, `count(n._id)` / `count(n._uuid)` returning `0`, duplicate entries in `_id IN [...]` lists returning duplicate matches, and `KHOP` inside writing transactions missing the transaction's own writes.
- **Data types & DDL:** fixed `DROP PROPERTY` so stored node/edge values are removed on disk, fixed exact `DECIMAL` arithmetic/`ABS`/`SUM`/`AVG` and `DISTINCT` normalization, accepted parenthesized path-mode prefixes and bare named inner paths, fixed value-type predicate spellings/aliases, and fixed edges with user `_id` matching `e:<number>` colliding with internal edge numbers.
- **Concurrency & indexes:** switched from striped to per-key node write locks so large `UPSERT` commits no longer stall unrelated small writes; fixed cross-store partial-commit visibility on non-transactional reads; fixed `ORDER BY ... LIMIT` on mixed integer/float indexes duplicating or dropping nodes during updates; fixed concurrent `EDGE_ID` replacement/enabling races; fixed non-transactional edge inserts targeting deleted nodes; fixed concurrent async fulltext index metadata conflicts; fixed ontology IRI index drift; and prevented `DB.OVERVIEW()`/`DB.LABEL_PROPERTY()` from triggering full-graph scans.

#### Lakehouse Graphs

- **Float predicate pruning (x86-64):** fixed Lakehouse queries with floating-point predicates missing rows due to untrusted Parquet row-group bounds.
- **Compute persistence & fallback:** fixed Lakehouse `SET COMPUTE` / `SET COMPUTE PROPERTY` (including autoload) settings persisting across restarts, and fixed `KHOP` uncached-property fallback and `NEXT` row-read error propagation.
- **Path confinement & network-share resilience:** confined symlinks and junctions in Parquet and SQL-backed lake engines to allowed roots; reported `EHOSTDOWN`/storage errors instead of treating them as missing paths; introduced engine code `5026` (`FAILED_PRECONDITION` / `STORAGE_UNAVAILABLE`) and explicit `.parquet` file or admission-wait reporting in timeout/cancellation messages; fixed `KILL QUERY` wording ("cancelled on the server"); fixed `SIGTERM` stalls on hung NFS mounts; and fixed response delivery margins when request timeout equals client deadline.

#### Computing Engine, Graph Algorithms, Stored Procedures & MCP

- **Computing engine:** fixed deleted nodes being counted during/after compute builds and across 35/40 algorithms on live topologies, fixed `algo.wcc.stats` under-counting components with compute on, fixed `SHORTEST`/`CHEAPEST` inside transactions missing transaction writes, fixed property caches exceeding `PROPERTY_LIMIT` on writes, fixed partial edge-property renames serving stale values, fixed `REBUILD` overtaking `DELETE` miscounting edges, fixed startup autoload waits, and fixed a snapshot pin race on statement completion.
- **Graph algorithms:** fixed HDBSCAN clustering only node 0's component, MST dropping reverse-stored edges, TextRank/SybilRank double-counting parallel edges, and link-prediction algorithms double-counting parallel edges with compute enabled or failing to error on nonexistent node `_id`s on storage.
- **Stored procedures & MCP:** fixed `FOR ... IN MATCH` returning empty without compute or ignoring edge labels with compute, fixed `PARALLEL FOR` and `SCAN()` skipping/nulling uncached properties/nodes, fixed VM vs. interpreter parity (node values, `WHILE` limits, uncaught `THROW` messages, scalar `MIN`/`MAX` overloads), fixed procedures missing post-build edges, and fixed MCP `proc.*` positional argument passing and integer/float preservation.
- **Vector functions & gRPC sessions:** fixed vector functions rejecting plain numeric list parameters; fixed short-deadline requests (≤ 5 s) with committed writes returning bare `DEADLINE_EXCEEDED` instead of `[5024] WRITES_COMMITTED`; and fixed gRPC `Login` with nonexistent default graphs leaking uncounted sessions and `-max-sessions` not freeing expired/closed sessions.
