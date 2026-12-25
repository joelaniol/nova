# `nova.vault_card_delete`

> **Deletes a stored payment card.**

---

## 1. Overview

> [!NOTE]
> **Available since 1.0.0-alpha.21.**

Works only when the user allowed agents to manage payment cards in Nova's settings, and needs the user's approval in a Nova dialog. A deleted card's id is never used again.

---

## 2. Parameter Reference

**Upcoming in 1.0.0-alpha.23, not published yet:** without `approvalWaitMinutes` the dialog waits as the user set it. Up to 1.0.0-alpha.22 it waits 10 minutes.

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `cardId` | `string` | Yes | — | — | Card id from nova.vault\_card\_list. |
| `approvalWaitMinutes` | `integer` | No | — | 1–240 | How long Nova's dialog waits for the user before it gives up, in minutes. Leave it out: then it waits as the user set it (normally until answered, at most a day), else 10. Inside run\_sequence the sequence's totalTimeoutMs (at most 30 min) still ends the wait; for a longer one call the tool directly and wait with nova.wait\_continue. |

**`_meta.intent` is required.** Pass a short reason for the call, e.g. `"_meta": { "intent": "why this call is needed" }`; calls without it are rejected.

Capability bundle: `vault_auth` (load it with `nova.tools_bundle(bundle='vault_auth')`).
Tool category: `high_impact` (highest risk class; Nova's agent permission settings can ask before it runs).
<!-- /generated:parameters -->

---

## 3. Example Call

```json
{
  "_meta": { "intent": "Remove the expired card" },
  "cardId": "3f2a9c..."
}
```
