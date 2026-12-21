# `nova.fastlane_run_command`

> **Inside a fastlane run: starts one of the programs the user approved for this fastlane and waits for it.**

* **Area:** [Fastlanes](README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.23 - not in a published release yet.** The current setup does not have this tool.

A run that a fastlane starts (`delivery: {wake: 'run'}`) has Nova's tools only, no shell of its own. When its job needs the project's own scripts or git - a sync script every six hours, then a commit - the fastlane lists those programs in its contract: `execution.workDir` (the folder they start in) and `execution.commands`, for example `[{id: 'sync', program: 'python', args: ['tools/sync.py']}, {id: 'commit', program: 'git', args: ['commit', '-m', '{message}', '--', 'data/orders.json']}]`. When the fastlane is set up, Nova turns a program name into the full path of the `.exe` it finds now and writes it into the contract, and the user approves the folder and every program. A program is always a `.exe`; a shell, a `.cmd`, `.bat` or `.ps1` is refused. An argument written as `{name}` is a parameter.

The run then calls this tool with `commandId` and the parameter values. Nova starts exactly the approved program with the approved arguments in the approved folder: without a shell (each argument stays one argument, `&` or `;` in a value are plain text), with a clean environment plus the environment variables the contract names, with no input, and with a time limit. A parameter value never starts with `-`, so it cannot turn into an option. If the folder or the program no longer leads to what was approved, Nova starts nothing and does not look for another one.

The answer carries `status` (`completed`, `timed_out` or `cancelled`), `success` (exit code 0), `exitCode`, the last 64 KB of `stdout` and `stderr`, and `durationMs`. Nova ends the program and everything it started at the time limit, at the emergency stop, and when the run may no longer act (the user paused or changed the fastlane). One command runs at a time, at most 20 per run. The fastlane's log in the agents panel shows each start and how it ended, never the values or the output.

The programs run with the user's Windows rights: Nova limits which programs start, not what they read, change or send.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `commandId` | `string` | Yes | — | 1–32 characters | id of an approved command; nova.fastlane\_claim lists them with their parameters. |
| `parameters` | `object` | No | — | — | One text per parameter of the command, e.g. {"message": "Pulse 18:00"}: 1..2000 characters, no control characters except line breaks and tabs, never starting with '-'. |
| `timeoutSeconds` | `integer` | No | — | 1–3600 | Time limit for this command; default 600, never longer than what is left of the run. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `fastlanes` (load it with `nova.tools_bundle(bundle='fastlanes')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.fastlane_run_command",
  "arguments": { "commandId": "commit", "parameters": { "message": "Sales pulse 18:00" } }
}
```

---

## 4. Related Tools

* [`nova.fastlane_create`](nova-fastlane-create.md) - sets up the fastlane with `execution.workDir` and `execution.commands`.
* [`nova.fastlane_claim`](nova-fastlane-claim.md) - the run's first call; its answer lists the approved commands and their parameters.
* [`nova.fastlane_catalog`](nova-fastlane-catalog.md) - describes the contract fields.
