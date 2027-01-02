# `nova.db_export`

Exports (backs up) a MySQL or MariaDB database that the user set up on an SSH/SFTP connection as an SQL dump file on the server - with the stored database login, without the agent ever seeing its password.

---

## 1. Overview

`nova.db_export` is the backup counterpart of `nova.db_query`. Running `mysqldump` through `nova.ssh_run` would need the database password in a command line, or root on the server; this tool runs the server's own dump client with the login stored in Nova and hands it the password itself.

* **A job on the server.** The call starts the dump and waits up to `waitSeconds`. The dump keeps running on the server if the connection drops. Call again with `exportId` to read its `state`: `running`, `finalizing`, `done`, `failed` or `lost` (the process is gone, nothing was published).
* **Servers that end a session's processes.** Some servers stop every process of an SSH session when it closes (logind `KillUserProcesses=yes`). Nova reads this when the job starts and reports it in `endsWithSession`. When it is `true`, the warning `may_die_on_logout` advises waiting for the end with `waitSeconds=120`; for longer dumps the server's admin has to add the user to `KillExcludeUsers` in `/etc/systemd/logind.conf`. `endsWithSession` stays empty where the server has no logind.
* **Private file, checked before it appears.** The file lands in `~/.nova-db-exports/<exportId>/` on the server, readable only by the SSH user. Nova publishes it only after the dump client and the writer ended without error, the gzip archive tests clean and the dump's last line reads `-- Dump completed`. `complete=true` sums that up.
* **Ready for phpMyAdmin.** No `CREATE DATABASE` or `USE`, so the import lands in the database selected in phpMyAdmin (or given to the `mysql` client). `format='sql.gz'` (default) or `format='sql'`.
* **Portable by default.** `portable=true` removes `DEFINER` clauses from views, triggers and routines and MariaDB's sandbox line, so the file imports for a user without the SUPER privilege, as on shared hosting, and on older servers. Row data is never changed.
* **Honest about what is missing.** `objectsOmitted` lists routines and events when they were not requested, and triggers when the database user lacks the TRIGGER privilege (the dump client then leaves them out without any error). `consistency` says whether all tables shared one snapshot (`innodb_snapshot`) or not (`mixed_engines`). `warnings` names collations another server may not know.
* **Its own permission.** Capability `db.export`, separate from `db.read`: the file is a full copy of the data.
* **Some tables only.** `tables=["orders","customers"]` exports just those tables or views (`scope='tables'`, file name `<db>-tables-...`); their triggers come along. A name that does not exist stops the start before anything runs (`db_export.table_not_found`). A view whose tables are not in the selection fails on import.
* **Every database at once.** `allDatabases=true` (available from 1.0.0-alpha.26) exports all databases the login can read, one checked file each in one folder, together with a `SHA256SUMS` file. `databases[]` lists file, size, checksum and number of tables, and marks empty ones. A database that cannot be exported does not stop the others: it stands in `failed[]` with the reason, and `complete` stays `false`. The export runs as a job that you see under **Active** and can cancel; the agent is told when it ends. `action='stop'` ends it too, and the finished files stay. Here routines, events and definers are kept unless the agent asks otherwise. Each database is a snapshot of its own moment.
* **Tidy up.** `action='list'` shows every export on the server with state, database, size and age; `action='delete'` with `exportId` removes one export folder. A running export is left alone.

* **Subsystem Overview:** [Database Management (MySQL & MariaDB over SSH)](../../../core-features/connectors/database/README.md)

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `profileId` | `string` | Yes | — | — | SSH/SFTP connector id from nova.connector\_list. |
| `databaseId` | `string` | No | — | — | Database entry id from nova.connector\_list (connectors\[\].databases\[\].id); required to start. The entry must name its database (defaultDatabase) unless allDatabases=true. |
| `exportId` | `string` | No | — | — | Id a previous call returned (dbx\_...): read that export's state instead of starting a new one (or the export to delete). |
| `action` | `string` | No | — | `start`, `status`, `stop`, `list`, `delete` | start (default without exportId), status (default with exportId), stop (ends a running export of all databases), list (all exports on the server) or delete (one export folder, needs exportId). |
| `allDatabases` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** Export every database of the server instead of the entry's own, without information\_schema, performance\_schema and sys. Needs a login that can read them all. Then portable is false and includeRoutines and includeEvents are true unless you say otherwise. |
| `tables` | `array` of `string` | No | — | 1–200 items | Export only these tables/views of the database (names of letters, digits, \_ and -). Omit for the whole database. |
| `format` | `string` | No | `"sql.gz"` | `sql.gz`, `sql` | sql.gz (gzip, much smaller) or sql (plain text). phpMyAdmin imports both. |
| `portable` | `boolean` | No | `true` | — | Drop DEFINER clauses and MariaDB's sandbox line so the dump imports on another server and for a user without SUPER. false keeps the dump exactly as the client wrote it. |
| `includeRoutines` | `boolean` | No | `false` | — | Also dump stored procedures and functions (needs further privileges; listed in objectsOmitted when off). |
| `includeEvents` | `boolean` | No | `false` | — | Also dump scheduled events (needs the EVENT privilege; listed in objectsOmitted when off). |
| `waitSeconds` | `integer` | No | `30` | 0–120 | How long the call waits for the job to finish before it returns state='running'; the job goes on either way. |
| `connectTimeoutSeconds` | `integer` | No | `15` | 1–60 | TCP and SSH handshake deadline in seconds. |
| `unattended` | `boolean` | No | `false` | — | Fail closed instead of asking the user; scheduled-task hosts enforce this even when omitted. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `connector_ops` (load it with `nova.tools_bundle(bundle='connector_ops')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.db_export",
  "arguments": {
    "profileId": "cn_9f2c41",
    "databaseId": "db_4a7c19e2b0d1",
    "format": "sql.gz"
  }
}
```

### Response (shortened)
```json
{
  "structuredContent": {
    "ok": true,
    "state": "done",
    "exportId": "dbx_5c0e9a1f3b7d2e64",
    "remotePath": "/home/deploy/.nova-db-exports/dbx_5c0e9a1f3b7d2e64/shop-20261027T090000Z-5c0e9a1f3b7d2e64.sql.gz",
    "bytes": 184213,
    "sha256": "…",
    "complete": true,
    "consistency": "innodb_snapshot",
    "objectsOmitted": ["routines", "events"],
    "warnings": [],
    "nextAction": "nova.sftp_get(remotePath, verifySha256=true)"
  }
}
```

---

## 4. Operational Best Practices

* **Fetch with a checksum.** `nova.sftp_get(remotePath, verifySha256=true)` compares the copy with the server's file.
* **Read `complete` and `warnings` before calling it a backup.** A dump without triggers or with a collation the target server lacks still imports partly or stops halfway.
* **Grant TRIGGER for complete exports.** A read-only user with `SELECT, SHOW VIEW, TRIGGER` is enough for tables, views and triggers.
* **Back up a whole server.** Use a login that can read every database, start with `allDatabases=true`, and fetch the folder with `nova.sftp_get(remotePath, recursive=true)`. Databases the login cannot see are not in the list.
* **Large databases.** The dump holds one long read transaction; run it outside peak hours and keep polling with `exportId` instead of starting again.
* **Old exports stay on the server.** List them with `action='list'` and remove the ones you fetched with `action='delete'`.

---

## 5. Related Tools

* [`nova.db_query`](nova-db-query.md) — Queries databases over SSH without password exposure
* [`nova.connector_database_set`](nova-connector-database-set.md) — Adds or updates database connection profiles
* [`nova.connector_database_delete`](nova-connector-database-delete.md) — Removes database profiles and stored credentials
* [`nova.sftp_get`](nova-sftp-get.md) — Downloads the exported SQL dump with checksum verification
* [`nova.sftp_delete`](nova-sftp-delete.md) — Removes old dump files from the server
* [`nova.connector_list`](nova-connector-list.md) — Lists connections and configured databases
* [`nova.vault_list`](../vault-and-security/nova-vault-list.md) — Lists Vault credentials available for database logins
