# `nova.agent_sessions`

> **Lists the agent sessions connected to Nova, what each one is doing and whether it is still connected.**

* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available since 1.0.0-alpha.21.**

`nova.agent_sessions` shows which agent sessions (Claude Code, Codex, Antigravity and other MCP clients that connect through Nova's connector) talk to Nova: the name you see for them in their client, what each one is doing, and its connection.

`work.state` is what the agent itself is doing. Nova reads it from the files the agent's program keeps about itself (from 1.0.0-alpha.23):

| `work.state` | Meaning |
| :--- | :--- |
| `working` | It is working, whether or not it uses Nova for that. |
| `waiting_for_user` | It stands at a prompt in its own window. `waitingFor` says `question`, `approval` or `other`. |
| `resting` | Its turn is over. `backgroundCommand: true` means a command it started in the background still runs. |
| `stopped_by_user` | You interrupted it. Only you start it again. |
| `usage_limit` | The plan behind it is used up: every turn fails until the time in `until`. After that it counts as resting. |
| `silent` | Codex only: its turn is open, but it has written nothing for 10 minutes. |
| `unknown` | The program keeps its state in a way this Nova does not know; `problem` names it. |

`work` is `null` when the program says nothing Nova can read (Antigravity, until it once waited for Nova in the background) and for ended sessions. `since` says since when the state holds.

All times are on your clock and carry its offset (from 1.0.0-alpha.23). Up to 1.0.0-alpha.22 they were UTC, and the fields had `Utc` in their names: `lastSeenUtc`, `firstSeenUtc`, `registeredAtUtc`, `usage.asOfUtc`, `end.endedAtUtc`, and in the history `startUtc`, `endUtc`, `dataSinceUtc`.

`state` is only the connection to Nova. An agent that builds for an hour without a Nova call is `idle` here and still `working` above:

| State | Meaning |
| :--- | :--- |
| `active` | The session called Nova within the last 2 minutes. |
| `idle` | The agent's processes are alive, but it has not called Nova for a while. |
| `disconnected` | The agent is still running, but its connection to Nova is gone. |
| `exited` | The agent session has ended. |
| `unknown` | Nova cannot check this session, for example an older connector (`relay: "legacy_unverified"`). |

**Since 1.0.0-alpha.23:** three more fields say what an agent calls itself and whether an event can reach its session.

| Field | Meaning |
| :--- | :--- |
| `nickname` | The one or two words the agent chose for itself in Nova's chat ([`nova.agent_messages`](nova-agent-messages.md)). Missing until it has chosen one. |
| `reachable` | `always`: the user keeps this agent reachable at any time, so Nova opens its closed session again when something waits for it. `normal`: events wake it only while its session is open. |
| `specialist` | The name of your [specialist](../../../user-guide/agents/specialists.md) this agent is, or `null` (from 1.0.0-alpha.26). |
| `wakeable` | Whether an event can wake the session right now, which needs its background waiter. `null` when the session is closed. |

An agent that is always reachable stays in the list after its session ended, also after a Nova restart.

Nova checks each session's processes itself instead of trusting what the session reports. Sessions appear as soon as their connector talks to Nova; after a Nova restart a session shows up again with its next call (from 1.0.0-alpha.23 at once, as long as its connector still runs).

Your own session (`isCaller: true`) comes with its folder, conversation id and process details. Other sessions are only summarized: name, `work`, state, client and folder name.

Every session also shows what it used:

| Field | Meaning |
| :--- | :--- |
| `callCount` | Nova calls of this session since Nova started. |
| `currentTool` | The Nova call running right now, or `null`. |
| `usage.tokens` | Tokens the model processed for this session: new input, input written to the prompt cache, and output. Read from the agent's own conversation file (Claude Code, Codex). Cache reads are listed separately in `usage.cacheReadTokens`. |
| `usage.status` | `ok`, `pending` (Nova is still reading the file), `not_supported` (this client keeps no file Nova can find, e.g. Antigravity), `no_conversation`, `transcript_not_found`. |

The same numbers appear in Nova's toolbar: an agents button next to the address bar shows up while agents are connected and opens a side panel that lists them by name with what each one is doing, calls and tokens; agents that wait for you stand on top. Clicking a session shows its details, including the token breakdown, how it ended and the command that resumes its conversation. To stop all agents at once, use **Emergency stop** in Nova's main menu; while it is on, the panel shows it and releases it. Nova keeps a history of the sessions on your PC for 30 days, also across Nova restarts; a session that was still open when Nova closed is marked as unknown rather than ended. **Clear history** at the bottom of the panel deletes it.

An ended session carries `end`:

| Field | Meaning |
| :--- | :--- |
| `reason` | `graceful` (the agent exited with code 0), `suspected_failure` (any other exit code, for example a crash or a closed terminal), `unclassified` (Nova only knew the connector, not the agent). |
| `exitCode` | The agent's exit code, when Nova knew the agent's process. |
| `openWork` | Why the end looks unfinished: `tool_call_in_flight:<tool>` (a Nova call was still running) or `active_until_end` (the session was working with Nova within its last 2 minutes). |
| `interrupted` | `true` when the session ended uncleanly with work open. |

When a session you started yourself is interrupted, Nova shows a notification with the folder and, for Claude Code and Codex, the command that resumes exactly that conversation. Runs that Nova started itself (scheduled tasks) are reported by the scheduler instead. `startedByNova` tells the two apart.

### Usage history

`action: "history"` answers how much Nova was used in a period, from the history Nova keeps on your PC (sessions 30 days, totals 13 months). These are the numbers the agents panel shows under **Usage**.

| Parameter | Meaning |
| :--- | :--- |
| `range` | `today` (local hours since midnight), `7d` or `30d` (local calendar days including today). |
| `scope` | `self`: your own session, identified by Nova's connector, never by an argument. `summary`: all sessions, only as totals per client family and project folder name. |
| `series` | With `scope: "self"`: also return one bar per hour (today) or per day. A summary never has a time series. |

`calls` counts Nova work calls; looking up sessions does not count. `tokens` are the tokens counted from the agents' own conversation files while they worked with Nova. Calls of a client without such a file (for example Antigravity) are counted in `untrackedCalls`, so `tokenCoverage` says how complete `tokens` is: `complete`, `partial` (a lower bound), `unavailable` (`tokens` is `null`) or `no_calls`. A single session's detail is kept for 8 days; `dataSince` says from when a 30-day answer is complete. If the history file cannot be read, the result is `ok: false` with `reasonCode: "history_unavailable"`.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `action` | `string` | No | `"list"` | `list`, `get`, `history` | list: all sessions known since Nova started. get: one session (default: your own). history: Nova calls and counted tokens over a period, kept across Nova restarts (sessions 30 days, totals 13 months). |
| `sessionId` | `string` | No | — | — | For action=get: the session to show. Omit for your own session. Not accepted by action=history, which always means your own session or the summary. |
| `range` | `string` | No | `"today"` | `today`, `7d`, `30d` | For action=history: today (local hours since midnight), 7d or 30d (local calendar days including today). |
| `scope` | `string` | No | `"self"` | `self`, `summary` | For action=history: self = your own session (needs Nova's connector); summary = all sessions as totals per client family and project folder name, without a time series. |
| `series` | `boolean` | No | `false` | — | For action=history with scope=self: also return the bars (one per local hour for today, per local day otherwise). |

Capability bundle: `system_tools` (load it with `nova.tools_bundle(bundle='system_tools')`).
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova_agent_sessions",
  "arguments": { "action": "list" }
}
```

### JSON-RPC Response
```json
{
  "content": [
    { "type": "text", "text": "2 agent session(s): 1 active, 1 idle; what they do: 1 resting, 1 working." }
  ],
  "structuredContent": {
    "callerSessionId": "0123456789abcdef0123456789abcdef",
    "count": 2,
    "stateCounts": { "active": 1, "idle": 1 },
    "workCounts": { "resting": 1, "working": 1 },
    "sessions": [
      {
        "sessionId": "0123456789abcdef0123456789abcdef",
        "isCaller": true,
        "name": "Tidy up the shop",
        "work": {
          "state": "working",
          "since": "2026-11-08T11:12:31+01:00",
          "waitingFor": null,
          "backgroundCommand": false,
          "problem": null,
          "_source": "claude_session_file",
          "asOf": "2026-11-08T11:15:00+01:00"
        },
        "state": "active",
        "relay": "registered",
        "client": { "name": "claude-code", "version": "2.1.0" },
        "conversation": { "id": "5d2c...", "_source": "claude_session_file", "_binding_generation": 1 },
        "folder": { "path": "C:\\Projects\\shop", "_source": "proxy_cwd" },
        "lastSeen": "2026-11-08T11:15:00+01:00"
      },
      {
        "sessionId": "fedcba9876543210fedcba9876543210",
        "isCaller": false,
        "name": "Price check",
        "work": { "state": "resting", "since": "2026-11-08T10:58:20+01:00", "backgroundCommand": false, "_source": "codex_rollout" },
        "state": "idle",
        "relay": "registered",
        "client": "codex-mcp-client",
        "folderName": "shop",
        "hasConversation": true,
        "lastSeen": "2026-11-08T10:58:00+01:00"
      }
    ]
  }
}
```

### History request
```json
{
  "name": "nova_agent_sessions",
  "arguments": { "action": "history", "scope": "summary", "range": "7d" }
}
```

### History response
```json
{
  "structuredContent": {
    "scope": "summary",
    "range": "7d",
    "start": "2026-11-03T00:00:00+01:00",
    "end": "2026-11-10T00:00:00+01:00",
    "timeZone": "W. Europe Standard Time",
    "calls": 412,
    "untrackedCalls": 37,
    "tokens": 1830000,
    "tokenCoverage": "partial",
    "callsByClientFamily": { "claude": 301, "codex": 74, "antigravity": 37 },
    "projects": [
      { "name": "shop", "calls": 288, "untrackedCalls": 0, "tokens": 1410000, "clientFamilies": ["claude", "codex"] }
    ]
  }
}
```

---

## 4. Operational Best Practices

* **Before taking over work:** look at `work.state` of the session that started it. `working` and `waiting_for_user` mean it is still on it, `resting` that its turn is over. Without `work`, only `exited` in `state` means nobody is working on it any more; `disconnected` means the agent is still running but cannot reach Nova.
* **Before waiting for another agent:** one that is `stopped_by_user` or `waiting_for_user` does not go on before its user acts, and one at its `usage_limit` not before the time in `until`.
* **Your own id:** `action: "get"` without `sessionId` returns your own session, including the `sessionId` other tools can refer to.
* **`unknown` is not `exited`:** an older connector cannot be checked. Treat it as possibly still working.
* **Your own usage:** `action: "history"` without further arguments returns your session's calls and tokens for today. Nova does not tell agents to save tokens; the numbers are there when you or the user ask for them.
* **Picking up after a crash:** an `exited` session with `end.interrupted: true` left work unfinished. Check what it last did (folder, `openWork`) before continuing it.

---

## 5. Related Tools

* [`nova.agent_messages`](nova-agent-messages.md) - write to one of these sessions (since 1.0.0-alpha.23).
* [`nova.agent_activity_summary`](nova-agent-activity-summary.md)
* [`nova.app_info`](nova-app-info.md)
