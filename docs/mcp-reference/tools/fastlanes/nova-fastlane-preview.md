# `nova.fastlane_preview`

> **Checks a fastlane contract without storing it and shows what the user will be asked to approve.**

* **Area:** [Fastlanes](README.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available since 1.0.0-alpha.21.**

A broken contract answers `status: "invalid_contract"` with every error at once, each with a code and a JSON path. A valid one answers with the complete contract (all defaults filled in), its `contractHash`, the plain-language confirmation (when / then without AI / with AI / access / limits) and a simulated event. Nothing is stored or sent.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `contract` | `object` | Yes | — | — | The fastlane as parts from nova.fastlane\_catalog, never code: {source:{kind:'net\_monitor', monitorIds:\[...\]} \| {kind:'time', schedule:'weekdays 07:30'\|'every 15m'\|'once 2026-12-28 09:00'\|..., timeZone, onMissed:'once'\|'skip'} \| {kind:'file', folder, pattern:'\*.csv', subfolders} \| {kind:'web\_notification', domains:\['ebay.de'\]} \| {kind:'custom', channel} (events raised with nova.fastlane\_emit or an emit action) \| {kind:'page\_watch', domains, urlMatches, staleAfterMinutes, target:{title:true}\|{selector, read:'text'\|'count'\|'exists'}\|{fetch:{path, everyMinutes 5-1440, pageAuth, jsonPath}}, surface:{url, sandbox, name}} (any element of a page open in a tab, or a JSON answer from its own site, asked with GET every N minutes; with surface Nova keeps that page open itself outside the tab bar and reads only there, never in the user's tabs) \| {kind:'mail', connectorId, folder:'INBOX', from, subject, everyMinutes 2-1440} (new mail in a folder of a mail connector with the standing read permission; header only), condition: per source - net\_monitor {kind:'on\_event'\|'event\_persists'\|'on\_recovery', eventKinds:\[...\], forSeconds}, time {kind:'on\_schedule'} (may be left out), file {kind:'on\_event', eventKinds:\['created'\|'changed'\|'deleted'\|'renamed'\], settleSeconds}, web\_notification {kind:'on\_event', titleMatches:'\*Nachricht\*', bodyMatches}, custom {kind:'on\_event', titleMatches, bodyMatches}, page\_watch {kind:'changes'\|'number\_increases'\|'appears'\|'disappears', textMatches}, mail {kind:'on\_event'} (may be left out), actions:\[{kind:'notify', title, windowsNotification:false (optional: Nova's notification center only, no Windows notification)} \| {kind:'http\_callback', url} \| {kind:'emit', channel} (pass the event on to fastlanes listening there)\], coalesce:{windowSeconds}, limits:{deliveriesPerHour}, delivery:{wake:'session', eventsInWake:true (optional: the line that wakes you already says what happened)} (optional: also wake this session; Nova binds it) \| {wake:'run'} with execution:{agent:'claude', task, tools:\[...\], limits:{runsPerDay, maxTurns, maxBudgetUsd, timeoutMinutes}, model (optional: any name the agent's CLI takes, Nova keeps no list - prefer an alias such as 'haiku'\|'sonnet'\|'opus', which follows the newest version; the smallest model that can do the job; left out = the user's default, usually their largest and most costly per run), replyContinuation:{maxFollowUps:1-3} (optional: the run may ask the user once with nova.notifications\_send(wake='run') and end; the answer starts a follow-up run; needs nova.notifications\_send in tools), recipe:{recipeId, tools:\[...\], perDay, maxEventAgeMinutes, timeoutSeconds, onFailure:'notify'\|'agent'} (optional: Nova runs the recipe's run(event, ctx) itself for each event, without an agent; ctx.call reaches only the listed tools, through the same checks as the run; needs domains for a tool Nova cannot bound; pinned like filter)} (Nova starts a run limited to the listed Nova tools; any Nova tool may be listed, the user approves the list), briefing:{text} (optional, with delivery: standing instructions up to 20000 characters for the woken agent, approved word for word and handed over by nova.fastlane\_claim; for a run it replaces execution.task), filter:{recipeId, revision (optional, default the newest), allowDrop (optional), follow:'latest' (optional: the recipe's newest revision decides, falling back to the last one that worked)} (optional: a recipe of nova.fastlane\_recipe whose onEvent decides per event, from the event alone, whether it goes on (wake), only reaches the notification center (quiet), waits for the agent's next wake (later) or only the log (drop, with allowDrop); Nova pins the revision by its sha256 for the approval; a recipe that fails passes the event on), onTrouble:{recipeId, tools:\[...\], credentials:{site}, timeoutSeconds} (optional: one try of the recipe's onTrouble before a blind source is reported, e.g. to sign in again)}. Several sources for one job (e.g. sales on four sites): instead of source, condition and onTrouble write sources:{'\<id\>':{name, source, condition, onTrouble}} (up to 12, id letters, digits, - and \_) - one briefing, delivery, filter, coalesce and limit for all; each source keeps its own state, trouble and pause, and each event carries sourceId and sourceName. An unknown field is an error. |
| `tryDetail` | `string` | No | — | — | **Upcoming release, not published yet.** Only with target.fetch.detail, for a contract with one source: the key of one entry of the list (its itemKey values joined with '\|'; an unknown key is answered with the keys there are). Nova reads the list, asks for that entry's detail and reads the list again: detailTry.changed shows what the request did to the entry, e.g. 'unread: true -\> false' = the site marks a message as read. Telling only with an unread entry, and that one may then count as read. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `fastlanes` (load it with `nova.tools_bundle(bundle='fastlanes')`).
Tool category: `safe` (lowest risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### JSON-RPC Request
```json
{
  "name": "nova.fastlane_preview",
  "arguments": {
    "contract": {
      "source": { "kind": "net_monitor", "monitorIds": ["mon_3f9a1c2b7d4e"] },
      "condition": { "kind": "event_persists", "eventKinds": ["outage"], "forSeconds": 30 },
      "actions": [ { "kind": "notify", "title": "Server down" } ]
    }
  }
}
```

---

## 4. Related Tools

* [`nova.fastlane_catalog`](nova-fastlane-catalog.md) - the parts a contract may use.
* [`nova.fastlane_create`](nova-fastlane-create.md) - sets up the checked contract.
