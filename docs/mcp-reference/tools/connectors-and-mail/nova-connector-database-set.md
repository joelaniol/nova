# `nova.connector_database_set`

Adds or changes a MySQL/MariaDB database on an SSH/SFTP connection, so `nova.db_query` can reach it.

---

## 1. Overview

A database entry names a database user and, optionally, the database and where it runs as seen from the SSH server. Without `databaseId` a new entry is created (`label` and `username` are required); with it, only the passed fields change and an empty string clears an optional one.

* **No password argument.** The user sets the password in Settings > Connectors > SFTP > Databases…, or the agent passes `passwordFromVault` with the id of a vault entry; the user confirms that copy and the agent never sees the password.
* **Where the database runs.** By default the client's local socket on the SSH server. Pass `host`/`port` for a database in a container or on another machine, or `socket` for a non-default socket path.
* **Encryption.** `tls` chooses how the database client connects over `host`/`port`: `default` leaves it to the client, `off` turns TLS off, `required` refuses a server without TLS, `verify` also checks the server certificate and the host name. `tlsCaPath` is the CA file on the SSH server for `required`/`verify`; a self-signed or company CA needs it. Nova gives the MariaDB and the MySQL client only the switches each one understands; a MariaDB client checks the certificate already with `required`, because it has no way to enforce TLS without the check.
* **Entries are listed** in [`nova.connector_list`](nova-connector-list.md) under `connectors[].databases[]`, with `hasPassword`, the detected engine, the server version and the last privilege check.

* **Subsystem Overview:** [Database Management (MySQL & MariaDB over SSH)](../../../core-features/connectors/database/README.md)

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `profileId` | `string` | Yes | — | — | SSH/SFTP connector id from nova.connector\_list. |
| `databaseId` | `string` | No | — | — | Existing entry to change; omit to create a new one. |
| `label` | `string` | No | — | ≤ 80 characters | How the user recognizes the database, e.g. 'Shop'. |
| `username` | `string` | No | — | ≤ 80 characters | Database user (letters, digits, \_ . @ % + -). A user that may only read is the safest choice. |
| `passwordFromVault` | `string` | No | — | — | Id of a Nova vault entry (nova.vault\_list) whose password becomes this database's password. The user confirms the copy; 'always' binds that entry to this server and database user. |
| `passwordFromFile` | `string` | No | — | — | **Upcoming release, not published yet.** Instead of password, when it already stands in a file on this computer (.env, notes, a list of logins): the file's full path. Do not open the file to get the password - Nova reads the one entry itself and you never see it. The user confirms each time in a dialog that shows the file, the entry and where the password goes; without a user -32033, declined -32036, and nothing is stored. Needs passwordFileEntry. The answer's passwordFile {line, took} says where the value stood and whether it was taken after the name or as the whole line. |
| `passwordFileEntry` | `string` | No | — | ≤ 200 characters | **Upcoming release, not published yet.** Which password in passwordFromFile: the name in front of it ('MAIL\_PASSWORD' for MAIL\_PASSWORD=..., 'Password' for Password: ... or a two-column table row), or the line number ('12') when several entries share a name. To find the name without seeing a value, print only the names: grep -n -o -E '^\[^=:\|\]+\[=:\]' \<file\>. |
| `defaultDatabase` | `string` | No | — | ≤ 64 characters | Database (schema) selected for queries, e.g. 'shop'. Letters, digits, \_ -. |
| `host` | `string` | No | — | ≤ 253 characters | Database host as seen from the SSH server (e.g. 127.0.0.1 or a container name). Omit to use the client's default socket. Not together with socket. |
| `port` | `integer` | No | — | 0–65535 | Database port with host (default 3306). 0 clears it. |
| `socket` | `string` | No | — | ≤ 201 characters | Absolute path of the server's database socket, e.g. /run/mysqld/mysqld.sock. Not together with host. |
| `tls` | `string` | No | `"default"` | `default`, `off`, `required`, `verify` | default: what the server's client does (MariaDB 11.4+ encrypts and checks the certificate and fails on a server without TLS; MySQL clients encrypt without checking). off: no TLS. required: TLS is a must (a MariaDB client can enforce it only with the certificate check). verify: TLS plus CA and host name check; a MySQL client needs tlsCaPath for it. required/verify need host. |
| `tlsCaPath` | `string` | No | — | ≤ 201 characters | With tls required/verify: absolute path of the CA file ON THE SSH SERVER that signed the database's certificate (own CA, self-signed). '' clears it. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `connector_ops` (load it with `nova.tools_bundle(bundle='connector_ops')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Examples

### JSON-RPC Request
```json
{
  "name": "nova.connector_database_set",
  "arguments": {
    "profileId": "cn_9f2c41",
    "label": "Shop",
    "username": "shop_readonly",
    "defaultDatabase": "shop"
  }
}
```

### Response (shortened)
```json
{
  "structuredContent": {
    "ok": true,
    "status": "created",
    "database": {
      "id": "db_4a7c19e2b0d1",
      "label": "Shop",
      "username": "shop_readonly",
      "defaultDatabase": "shop",
      "hasPassword": false
    },
    "approvalsReset": ["db.write"],
    "approvalsResetNote": "This entry names a new database target, so the connection's standing approvals for these stages went back to asking; the next such call asks the user again.",
    "next": "No password yet: the user sets it in Settings > Connectors > SFTP > Databases…, or pass passwordFromVault. Then run nova.db_query."
  }
}
```

---

## 4. Operational Best Practices

* **Prefer a read-only database user.** It is the boundary that holds even when a query slips past every other check. *Upcoming in 1.0.0-alpha.26, not published yet.* [`nova.db_query`](nova-db-query.md) with `mode='create_read_user'` creates one and saves it as an entry.
* **Ask the user for the password step**, or use `passwordFromVault` when the vault already holds the database login.
* **Expect a new question after a new target.** Creating an entry, or changing its user, host, port, socket, `defaultDatabase`, `tls` or `tlsCaPath`, takes back the connection's standing "always" and session approvals for `db.write` and `db.export`; `approvalsReset` lists the stages that had one. `db.read` approvals and blocks stay.

---

## 5. Related Tools

* [`nova.db_query`](nova-db-query.md) — Queries databases over SSH without password exposure
* [`nova.db_export`](nova-db-export.md) — Exports a database as an SQL dump on the server without exposing the password
* [`nova.connector_database_delete`](nova-connector-database-delete.md) — Removes database profiles and stored passwords
* [`nova.connector_list`](nova-connector-list.md) — Lists connections and database entries
* [`nova.vault_list`](../vault-and-security/nova-vault-list.md) — Lists Vault credentials available for `passwordFromVault`
