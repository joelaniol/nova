# `nova.ssh_job`

Starts a long-running command on the server of an SSH/SFTP connection that keeps running by itself: without a connection, after the agent's session ends and while Nova is closed.

---

## 1. Overview

> [!NOTE]
> **Available from 1.0.0-alpha.26.**

Backups, big copies, upgrades and migrations take longer than an agent's call may last. `nova.ssh_run` ends with the call, and `nova.ssh_run_start` with its connection. `nova.ssh_job` hands the command to the server and only looks in on it.

* **One call to start.** `command` is a shell command or a whole script. It runs in `bash` where the server has it, in the home folder, without a terminal and without input.
* **The user sees it.** The job stands under **Active** in Nova's agent activity with server, agent, runtime and step, and can be cancelled there. It is also listed behind the server icon in the toolbar. Emergency stop ends it too.
* **No polling.** Nova watches the job and wakes the agent when it has ended. The answer says whether that works for this session.
* **Steps.** The command can say where it is: `echo '3/6 mails' > "$NOVA_JOB_STEP"`.
* **Quiet in the background.** `load='background'` gives it the lowest processor and disk priority. Some disk schedulers ignore the disk priority.
* **An honest end.** `ended` comes only with the exit code the server wrote down. When the process is gone and nobody saw the end, for example after a server restart, the state is `lost`: not finished. A server that does not answer says nothing about the job.
* **Stop means stopped.** `action='stop'` ends the job with everything it started, looks again and names what is still there (`stillThere`).
* **Found again.** After a restart Nova goes on watching the jobs it started.

Starting one needs the connection's `process.exec` permission, like `nova.ssh_run`.

* **Subsystem Overview:** [Secure Shell (SSH) Execution Architecture](../../../core-features/connectors/ssh/README.md)

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `profileId` | `string` | No | — | — | SSH/SFTP connector id from nova.connector\_list. Not needed with a jobId this Nova knows. |
| `action` | `string` | No | — | `start`, `status`, `stop`, `list`, `delete` | start (default with command), status (default with jobId), list (default without both), stop or delete (need jobId). |
| `command` | `string` | No | — | — | The command or script to start, up to 256 KB. Put no password in it: it lies in a file only the SSH user can read while the job runs. |
| `title` | `string` | No | — | ≤ 200 characters | What the user reads under Active, e.g. 'Backup of the web server'. Default: the command's first line. |
| `load` | `string` | No | `"normal"` | `normal`, `background` | background: lowest processor and disk priority, so the server's own services come first (lowPriority says what the server has). Some disk schedulers ignore the disk priority. |
| `jobId` | `string` | No | — | — | The job to look at, stop or delete (job\_..., from the start or action='list'). |
| `waitSeconds` | `integer` | No | — | 0–120 | How long the call waits for the end; the job goes on either way. Default 3 for a start (shows a command that fails at once), 0 for a status. Your client may drop a call after 60-120 s. |
| `outputBytes` | `integer` | No | `4000` | 0–65536 | How much of the end of its output comes back. |
| `graceSeconds` | `integer` | No | `10` | 1–60 | action='stop' only: how long its processes may take to end by themselves before they are killed. |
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
  "name": "nova.ssh_job",
  "arguments": {
    "profileId": "cn_9f2c41",
    "title": "Backup of the web server",
    "load": "background",
    "command": "set -e\necho '1/2 websites' > \"$NOVA_JOB_STEP\"\ntar -cf - /var/www | zstd -o ~/www.tar.zst\necho '2/2 check' > \"$NOVA_JOB_STEP\"\nzstd -t ~/www.tar.zst"
  }
}
```

### Response (shortened)
```json
{
  "structuredContent": {
    "ok": true,
    "action": "start",
    "jobId": "job_5c0e9a1f3b7d2e64",
    "state": "running",
    "step": "1/2 websites",
    "runtimeSeconds": 3,
    "outputPath": "/home/deploy/.nova-jobs/job_5c0e9a1f3b7d2e64/out",
    "lowPriority": { "cpu": true, "disk": true },
    "wakesYou": true
  }
}
```

---

## 4. Operational Best Practices

* **Start the script with `set -e`.** Otherwise a failed step in the middle still ends with the exit code of the last one.
* **Do not put a password into `command`.** It lies in a file on the server that only the SSH user can read, and is removed when the job ends.
* **Read `success`, not only `state`.** `ended` with `exitCode` 2 is a failure.
* **After `lost`, look before you start again.** Half a copy or a lock file may be left.
* **Servers that end a session's processes.** The warning `may_die_on_logout` names a server that kills everything when the SSH session closes (logind `KillUserProcesses=yes`). Its admin has to add the user to `KillExcludeUsers` in `/etc/systemd/logind.conf`.
* **Fetch long output as a file.** The answer carries only the end; `nova.sftp_get(outputPath)` fetches all of it.
* **Tidy up.** `action='list'` shows the jobs on a server, `action='delete'` removes one that is over.

---

## 5. Related Tools

* [`nova.ssh_run`](nova-ssh-run.md) — Runs commands that end within one call
* [`nova.ssh_run_start`](nova-ssh-run-start.md) — Runs a command you watch or feed live over an open connection
* [`nova.db_export`](nova-db-export.md) — Exports a database on the server without its password
* [`nova.sftp_get`](nova-sftp-get.md) — Fetches the result or the whole output
* [`nova.fastlane_subscribe`](../fastlanes/nova-fastlane-subscribe.md) — The waiter that wakes an agent, also for the end of a job
