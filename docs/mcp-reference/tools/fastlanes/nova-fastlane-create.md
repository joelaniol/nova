# `nova.fastlane_create`

> **Sets up a fastlane; one that starts a run or calls the internet asks the user first.**

* **Area:** [Fastlanes](README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available since 1.0.0-alpha.21.**

A fastlane that only notifies, wakes the calling session or calls an address on this PC or in the local network runs at once (`status: "active"`, `approvedBy: "policy"`); Nova tells the user, who can pause or delete it. One that starts a run on the user's Claude account or calls an address on the internet asks the user in Nova's usual prompt during this call: `active` when allowed, `rejected` when refused, `pending_user_approval` when the user has not answered within about 20 seconds: the prompt stays open, and the answer, given there or later in the agents panel, takes effect by itself. The user can switch either question off in Nova's settings; an agent cannot approve anything. Once running, Nova waits for the event itself and runs the actions the moment it happens. The same contract still waiting answers `already_proposed` with that fastlane, so a repeated call after a timeout does no harm. Each agent session may have a few proposals waiting at once; unanswered proposals expire after a week.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `name` | `string` | No | — | ≤ 80 characters | Short name the user sees in the approval and the list, e.g. 'web-1 down for 30 s'. With contract; not with fastlanes. |
| `contract` | `object` | No | — | — | The fastlane as parts from nova.fastlane\_catalog, never code: {source:{kind:'net\_monitor', monitorIds:\[...\]} \| {kind:'time', schedule:'weekdays 07:30'\|'every 15m'\|'once 2026-12-28 09:00'\|..., timeZone, onMissed:'once'\|'skip'} \| {kind:'file', folder, pattern:'\*.csv', subfolders} \| {kind:'web\_notification', domains:\['ebay.de'\]} \| {kind:'custom', channel} (events raised with nova.fastlane\_emit or an emit action) \| {kind:'page\_watch', domains, urlMatches, staleAfterMinutes, target:{title:true}\|{selector, read:'text'\|'count'\|'exists'}\|{fetch:{path, everyMinutes 5-1440, pageAuth, jsonPath}}, surface:{url, sandbox, name}} (any element of a page open in a tab, or a JSON answer from its own site, asked with GET every N minutes; with surface Nova keeps that page open itself outside the tab bar and reads only there, never in the user's tabs) \| {kind:'mail', connectorId, folder:'INBOX', from, subject, everyMinutes 2-1440} (new mail in a folder of a mail connector with the standing read permission; header only), condition: per source - net\_monitor {kind:'on\_event'\|'event\_persists'\|'on\_recovery', eventKinds:\[...\], forSeconds}, time {kind:'on\_schedule'} (may be left out), file {kind:'on\_event', eventKinds:\['created'\|'changed'\|'deleted'\|'renamed'\], settleSeconds}, web\_notification {kind:'on\_event', titleMatches:'\*Nachricht\*', bodyMatches}, custom {kind:'on\_event', titleMatches, bodyMatches}, page\_watch {kind:'changes'\|'number\_increases'\|'appears'\|'disappears', textMatches}, mail {kind:'on\_event'} (may be left out), actions:\[{kind:'notify', title, windowsNotification:false (optional: Nova's notification center only, no Windows notification)} \| {kind:'http\_callback', url} \| {kind:'emit', channel} (pass the event on to fastlanes listening there)\], coalesce:{windowSeconds}, limits:{deliveriesPerHour}, delivery:{wake:'session', eventsInWake:true (optional: the line that wakes you already says what happened)} (optional: also wake this session; Nova binds it) \| {wake:'run'} with execution:{agent:'claude', task, tools:\[...\], limits:{runsPerDay, maxTurns, maxBudgetUsd, timeoutMinutes}, model (optional: any name the agent's CLI takes, Nova keeps no list - prefer an alias such as 'haiku'\|'sonnet'\|'opus', which follows the newest version; the smallest model that can do the job; left out = the user's default, usually their largest and most costly per run), replyContinuation:{maxFollowUps:1-3} (optional: the run may ask the user once with nova.notifications\_send(wake='run') and end; the answer starts a follow-up run; needs nova.notifications\_send in tools), recipe:{recipeId, tools:\[...\], perDay, maxEventAgeMinutes, timeoutSeconds, onFailure:'notify'\|'agent'} (optional: Nova runs the recipe's run(event, ctx) itself for each event, without an agent; ctx.call reaches only the listed tools, through the same checks as the run; needs domains for a tool Nova cannot bound; pinned like filter)} (Nova starts a run limited to the listed Nova tools; any Nova tool may be listed, the user approves the list), briefing:{text} (optional, with delivery: standing instructions up to 20000 characters for the woken agent, approved word for word and handed over by nova.fastlane\_claim; for a run it replaces execution.task), filter:{recipeId, revision (optional, default the newest), allowDrop (optional), follow:'latest' (optional: the recipe's newest revision decides, falling back to the last one that worked)} (optional: a recipe of nova.fastlane\_recipe whose onEvent decides per event, from the event alone, whether it goes on (wake), only reaches the notification center (quiet), waits for the agent's next wake (later) or only the log (drop, with allowDrop); Nova pins the revision by its sha256 for the approval; a recipe that fails passes the event on), onTrouble:{recipeId, tools:\[...\], credentials:{site}, timeoutSeconds} (optional: one try of the recipe's onTrouble before a blind source is reported, e.g. to sign in again)}. Several sources for one job (e.g. sales on four sites): instead of source, condition and onTrouble write sources:{'\<id\>':{name, source, condition, onTrouble}} (up to 12, id letters, digits, - and \_) - one briefing, delivery, filter, coalesce and limit for all; each source keeps its own state, trouble and pause, and each event carries sourceId and sourceName. An unknown field is an error. |
| `fastlanes` | `array` of `object` | No | — | 2–10 items | **Upcoming release, not published yet.** Instead of name + contract: several fastlanes approved with one answer, each {name, contract}. |
| `group` | `string` | No | — | ≤ 60 characters | **Upcoming release, not published yet.** With fastlanes: a label shown with each of them, e.g. 'Sales platforms'. Grants nothing. |
| `replaces` | `array` of `string` | No | — | 1–12 items | **Upcoming release, not published yet.** With name + contract: the fastlanes this one takes over (merged into its sources). They end when it is approved, never before. |
| `restore` | `string` | No | — | ≤ 32 characters | **Upcoming release, not published yet.** Instead of contract: the id of a deleted or merged fastlane to set up again (nova.fastlane\_list(state='deleted') lists them). |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `fastlanes` (load it with `nova.tools_bundle(bundle='fastlanes')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.fastlane_create",
  "arguments": {
    "name": "web-1 down for 30 s",
    "contract": {
      "source": { "kind": "net_monitor", "monitorIds": ["mon_3f9a1c2b7d4e"] },
      "condition": { "kind": "event_persists", "eventKinds": ["outage"], "forSeconds": 30 },
      "actions": [ { "kind": "notify", "title": "web-1 is down" } ]
    }
  }
}
```

---

## 4. Related Tools

* [`nova.fastlane_preview`](nova-fastlane-preview.md) - check the contract first.
* [`nova.fastlane_get`](nova-fastlane-get.md) - see whether it runs and who approved it.
