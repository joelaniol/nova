# `nova.server_backup`

Backs up a whole Linux server into a folder on the user's computer, an external disk or a network drive: every file system, all databases as SQL files and their raw files.

---

## 1. Overview

> [!NOTE]
> **Available from 1.0.0-alpha.26.**

A full server backup otherwise needs its own scripts, free space on the server and somebody who checks the result. `nova.server_backup` does it with one call.

* **Look first.** `action='plan'` changes nothing. It shows sizes, the archives that would be made, the database servers, the free space on the target and what would be missing.
* **One question.** `action='start'` asks the user once, with server, target and the note that the backup is readable.
* **Straight to the target.** `tar` and `gzip` run on the server and the data goes directly into the target folder. The server needs no space for the files. Only the packed SQL files lie there for a while and are removed afterwards.
* **Databases twice.** Every MySQL or MariaDB database becomes an SQL file, and the raw database files go into an archive of their own.
* **Checked twice.** Each archive is compared with the server's checksum and then read back from the target to its last byte. Only then it gets its final name.
* **Quiet in the background.** It runs with the lowest priority. Every few seconds the server looks whether other programs wait for the disk, and the backup pauses for them.
* **Goes on where it stopped.** Finished archives stay. `action='resume'` fetches only the rest. Nova carries the backup out itself: while Nova is closed it waits, and it goes on with the next start.
* **The user sees it.** The backup stands under **Active** with its step and the amount of data, and can be cancelled there. Nova wakes the agent when it has ended.

Besides the connection's `process.exec` permission it needs `db.export` for the SQL files and, for a target outside Downloads and the workspace, the permission to write local files. Nova asks for all of them together.

> [!IMPORTANT]
> The backup is not encrypted. Whoever can open its folder can read the passwords, keys and mails in it.

* **Subsystem Overview:** [Secure Shell (SSH) Execution Architecture](../../../core-features/connectors/ssh/README.md)

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `profileId` | `string` | No | — | — | SSH/SFTP connector id from nova.connector\_list; for plan and start. Best with a root login: what the SSH user may not read is missing. |
| `action` | `string` | No | — | `plan`, `start`, `status`, `stop`, `resume` | plan (default without backupId), start, status (default with backupId), stop or resume. |
| `targetFolder` | `string` | No | — | — | Absolute folder on this computer or a network drive. Nova makes a new folder for each backup in it. With plan: also shows its free space. With resume: only when Nova no longer knows the backup, the folder that holds its nova-backup.json. |
| `databaseIds` | `array` of `string` | No | — | — | Database entries (db\_...) whose databases are exported as SQL. Default: one entry for each database server of this connection, root before others. An empty list exports none. |
| `backupId` | `string` | No | — | — | The backup to look at, stop or go on with (sbk\_..., from the start). |
| `waitSeconds` | `integer` | No | `0` | 0–100 | status only: how long the call waits for the end. |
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
  "name": "nova.server_backup",
  "arguments": {
    "profileId": "cn_9f2c41",
    "action": "start",
    "targetFolder": "N:\\Backups"
  }
}
```

### Response at the end (shortened)
```json
{
  "structuredContent": {
    "ok": true,
    "backupId": "sbk_5c0e9a1f3b7d2e64",
    "state": "done",
    "complete": true,
    "folder": "N:\\Backups\\web-server-2027-01-02-1500-2e64",
    "parts": [
      { "file": "databases-sql-shop.tar.gz", "state": "done", "sha256": "…" },
      { "file": "database-files-mariadb.tar.gz", "state": "done", "consistent": false },
      { "file": "files-root.tar.gz", "state": "done", "entries": 133669 }
    ]
  }
}
```

---

## 4. Operational Best Practices

* **Read `complete`, not only `state`.** `done` with `complete: false` means that something could not be read or exported; `parts` names it.
* **Use a root login.** What the SSH user may not read is missing, and the plan says so.
* **Set up a database login first.** Without one in the connection there are no SQL files. A raw copy of a running database (`consistent: false`) may not fit together.
* **PostgreSQL** is saved as raw files only. Run `pg_dumpall` with `nova.ssh_job` before the backup for SQL files.
* **Do not poll.** The answer says whether Nova wakes the agent.
* **Keep `nova-backup.json`.** It lies in the backup's folder, describes every archive and is needed to go on with the backup. `server-info.txt` beside it tells how the disks were divided and what was installed.
* **Restore with `tar`.** As root on the new machine: `tar --extract --gzip --same-owner --numeric-owner --preserve-permissions --acls --xattrs --xattrs-include='*' --file files-root.tar.gz --directory /mnt`

---

## 5. Related Tools

* [`nova.db_export`](nova-db-export.md) — Exports one or all databases on the server
* [`nova.ssh_job`](nova-ssh-job.md) — Starts a long-running command of your own on the server
* [`nova.sftp_get`](nova-sftp-get.md) — Fetches single files and folders
* [`nova.connector_database_set`](nova-connector-database-set.md) — Sets up a database login
* [`nova.fastlane_subscribe`](../fastlanes/nova-fastlane-subscribe.md) — The waiter that wakes an agent, also for the end of a backup
