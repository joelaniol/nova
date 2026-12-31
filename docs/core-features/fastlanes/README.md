# Fastlanes: Event-Driven Automation

> [!NOTE]
> **Available since 1.0.0-alpha.21.** Fastlanes replace Nova's earlier scheduled tasks; existing scheduled tasks are not carried over.

A fastlane is an automation an agent describes once and Nova then runs on its own. Nova waits for an event (no polling), checks a fixed condition and runs the actions without AI. Only when an event needs thought does a fastlane involve an agent, and then only the one the user approved.

---

## 1. Overview

```mermaid
flowchart LR
    Source["Event source<br/>network monitor, clock, folder,<br/>web page, mail, channel"] --> Condition["Condition<br/>fixed, typed"]
    Condition --> Coalesce["Coalescing + hourly limit"]
    Coalesce --> Actions["Actions without AI<br/>notification, web call"]
    Coalesce -.->|optional| Wake["Wake the proposing agent session<br/>or start a windowless run"]
```

* **Event sources:**
  * **Network monitor:** events of Nova's long-term network monitors (`nova.net_monitor_*`), for example an outage, loss, latency or a route change. Conditions: react when an event starts, when it still persists after a given time, or when it recovers.
  * **Time:** a schedule such as `weekdays 07:30` or `every 15m` in a chosen time zone, or a single time such as `once 2026-12-28 09:00`, after which the fastlane deletes itself. Appointments missed while Nova was off or the PC asleep can be caught up once or skipped.
  * **Folder:** files created, changed, deleted or renamed in a folder. Nova reads names, sizes and change times only and never opens the files.
  * **Web page:** an element, a counter or a list on a page. Since 1.0.0-alpha.23 Nova can keep that page open itself, outside the tab bar (`source.surface`), or ask an address of the same site instead of reading the page (`target.fetch`).
  * **Website notification:** a notification a site sends while one of its pages is open.
  * **Mail** (since 1.0.0-alpha.23): new mail in a folder of a mail connector. Nova reads only sender, subject and time and leaves the mail unread.
  * **Channel:** events raised by an agent, a script or another fastlane, and since 1.0.0-alpha.23 Nova's own channels such as `nova.updated` and `nova.network`.
* **Several sources** (since 1.0.0-alpha.23): one fastlane can name up to 12 `sources` that share briefing, filter, delivery and limits. The user approves it once, and each source keeps its own state.
* **Recipes** (since 1.0.0-alpha.23): a script an agent wrote and the user approved. As a `filter` it decides for each event before anyone is woken; as `execution.recipe` it does a job without an agent; as `onTrouble` it tries to repair a watcher. A filter that fails lets the event through.
* **Actions without AI:** a Nova and Windows notification, or a web call (`http_callback`). The web call sends a fixed message; the agent cannot add its own text.
* **Optional agent involvement:** Nova can wake the agent session that proposed the fastlane, or start a windowless Claude run with an approved task and the Nova tools the agent listed.
* **Limits:** events of one disturbance are coalesced into a window, and every fastlane has an hourly limit for deliveries.

---

## 2. Approval

An agent can only propose; it cannot approve anything. What is approved is the exact contract, so a changed proposal needs a new answer.

| Fastlane | What happens |
| :--- | :--- |
| Only notifies, wakes the proposing session, or calls an address on this PC or in the local network | Active at once; Nova tells the user, who can pause or delete it. |
| Starts a run on the user's Claude account, or calls an address on the internet | Nova asks the user first, in the usual prompt or in the agents panel. Until answered it does nothing. |

Unanswered proposals expire after a week. Both questions can be switched off in Nova's settings. A run is limited to the Nova tools the user approved; tools Nova cannot bound to a fixed reach are named apart in the question and are always asked.

---

## 3. Control and Safety

* **Pause and delete:** agents may pause and delete fastlanes. What the user paused runs again only when the user says so; an agent can ask for it.
* **Overload protection:** a fastlane that reaches its hourly limit in each of three hours in a row is paused by Nova and reported to the user. Only the user resumes it.
* **Emergency stop:** while it is active, no fastlane runs, and what falls due in that time is not caught up afterwards. See [Emergency stop](../../getting-started/emergency-stop.md).
* **Changes:** a changed fastlane is a new revision. The approved revision keeps running until the user answers.
* **Settings:** the card **Agent runs** in Settings holds only the paths of the Claude and Codex programs.

---

## 4. MCP Tools

Capability bundle: `fastlanes`.

| Step | Tool |
| :--- | :--- |
| See what can be reacted to | [`nova.fastlane_catalog`](../../mcp-reference/tools/fastlanes/nova-fastlane-catalog.md) |
| Check a contract without storing it | [`nova.fastlane_preview`](../../mcp-reference/tools/fastlanes/nova-fastlane-preview.md) |
| Set up or change | [`nova.fastlane_create`](../../mcp-reference/tools/fastlanes/nova-fastlane-create.md), [`nova.fastlane_update`](../../mcp-reference/tools/fastlanes/nova-fastlane-update.md) |
| Read | [`nova.fastlane_list`](../../mcp-reference/tools/fastlanes/nova-fastlane-list.md), [`nova.fastlane_get`](../../mcp-reference/tools/fastlanes/nova-fastlane-get.md) |
| Recipes: save, find, test, compare (since 1.0.0-alpha.23) | [`nova.fastlane_recipe`](../../mcp-reference/tools/fastlanes/nova-fastlane-recipe.md) |
| Start an approved program from a run (since 1.0.0-alpha.23) | [`nova.fastlane_run_command`](../../mcp-reference/tools/fastlanes/nova-fastlane-run-command.md) |
| Report an event a fastlane missed (since 1.0.0-alpha.23) | [`nova.fastlane_report_miss`](../../mcp-reference/tools/fastlanes/nova-fastlane-report-miss.md) |
| Pause, resume, delete | [`nova.fastlane_set_state`](../../mcp-reference/tools/fastlanes/nova-fastlane-set-state.md), [`nova.fastlane_delete`](../../mcp-reference/tools/fastlanes/nova-fastlane-delete.md) |
| Receive events as the woken session | [`nova.fastlane_subscribe`](../../mcp-reference/tools/fastlanes/nova-fastlane-subscribe.md), [`nova.fastlane_claim`](../../mcp-reference/tools/fastlanes/nova-fastlane-claim.md), [`nova.fastlane_ack`](../../mcp-reference/tools/fastlanes/nova-fastlane-ack.md) |

Full tool reference: [Fastlanes tool area](../../mcp-reference/tools/fastlanes/README.md).

---

## 5. Replaces Scheduled Tasks

Scheduled tasks (cron jobs, run history, task workspaces, task secrets) are retired. Their tools are gone from the catalog and existing tasks are not carried over. Set the automation up again as a fastlane where it fits.

---

## Related Documentation

* [Fastlanes for users](../../user-guide/tools/fastlanes.md)
* [Network](../network/README.md) - the long-term monitors a fastlane can listen to
* [Notifications](../notifications/README.md)
* [Core Features Hub](../README.md)
