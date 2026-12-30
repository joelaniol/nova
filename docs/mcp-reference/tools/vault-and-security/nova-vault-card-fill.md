# `nova.vault_card_fill`

> **Fills a stored payment card into a checkout form, including card fields inside an embedded payment frame of another site.**

---

## 1. Overview

> [!NOTE]
> **Available since 1.0.0-alpha.21.**

You name the card fields and their roles (`number`, `expiry` or `expMonth`/`expYear`, `cvc`, `holder`) with a CSS selector and, for fields inside a frame, the `frameId` from `nova.perceive(deep=true)`. Nova checks the fields itself, asks the user to approve the fill with their Nova PIN, and types the values. The card number, expiry and security code never reach the agent.

From the moment the user is asked, the checkout tab gives agents nothing: no screenshot, page text, DOM, network data or script results. Close it with `nova.tab_close` when you are done and read the order result in a new tab of the same sandbox. With `submit` you register the pay button: the user approves "fill and pay" in one dialog, and [`nova.vault_card_submit`](nova-vault-card-submit.md) then clicks exactly that button.

When the user has set a purchase budget (see [`nova.purchase_budget_status`](nova-purchase-budget-status.md)) and it covers the order total, a fill with `submit` needs no PIN and no dialog; only a security code that is not stored is still asked. An order the budget does not cover goes to the dialog with the reason.

If Nova cannot tell the final total, it asks the agent before the user *(since 1.0.0-alpha.26)*: the answer is `refused` with `purchase.total_not_found`, and nothing was typed. Repeat the call with `orderTotal`. Nova checks the amount on the page, and again right before the pay click. `purchase.total_not_confirmed` says what did not fit. A second call without `orderTotal` asks the user.

The answer names the roles that were filled and a `status` (`completed`, `partial`, `refused`) with a `reasonCode`, never values. A fill is refused while a screen recording runs and for a card that has expired (`card.expired`).

---

## 2. Parameter Reference

**Since 1.0.0-alpha.23:** without `approvalWaitMinutes` the dialog waits as the user set it. Up to 1.0.0-alpha.22 it waits 10 minutes.

**Since 1.0.0-alpha.24:** `submit` also takes a pay button that is still greyed out or below the visible part of the page; up to 1.0.0-alpha.23 it must be clickable at once. Without `cardId` the card released for the purchase budget is used. Within the budget only that card is filled without asking the user, with or without `submit`.

**Since 1.0.0-alpha.26:** `orderTotal` is available. Up to 1.0.0-alpha.25 Nova refuses the call with it.

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | — | — | Tab ID of the checkout, or 'active'. The tab is locked for agents from the approval on. |
| `cardId` | `string` | No | — | — | Card id from nova.vault\_card\_list. Optional when exactly one card is stored, or when the user released one for the purchase budget: then that one is used. |
| `fields` | `array` of `object` | No | — | 1–6 items | Leave it out: Nova finds the fields (reasonCode card.no\_card\_fields when there is none). Only to name them yourself: each role once; a number field is required; all embedded fields must belong to one payment provider. |
| `submit` | `object` | No | — | — | Optional pay button to register. It may still be greyed out or below the visible part of the page: shops often release it only once the card is in, and nova.vault\_card\_submit waits for that. The user approves 'fill and pay' in one dialog; afterwards nova.vault\_card\_submit clicks exactly this button (twice at most; once when the purchase budget covers the order). |
| `submit.selector` | `string` | Yes | — | — | CSS selector of the pay button (button, input type=submit, or link); it should match only that one. |
| `submit.frameId` | `string` | No | — | — | Frame of the button, when it sits in a frame. |
| `submit.label` | `string` | No | — | — | The button's visible text, shown to the user in the dialog (e.g. 'Jetzt kaufen'). |
| `orderTotal` | `object` | No | — | — | **Upcoming release, not published yet.** The final total as you read it, for a purchase from the user's budget. Needed only after purchase.total\_not\_found. Nova checks it itself: the element shows exactly this amount and the page no higher one that could be the total; it reads it again right before the pay click and does not click when it changed. |
| `orderTotal.amount` | `number` | Yes | — | — | **Upcoming release, not published yet.** Everything this order costs, with shipping and tax, e.g. 12.5. Not a subtotal. |
| `orderTotal.currency` | `string` | Yes | — | `EUR`, `USD`, `GBP`, `CHF` | **Upcoming release, not published yet.** Its currency. |
| `orderTotal.selector` | `string` | Yes | — | — | **Upcoming release, not published yet.** CSS selector of the one shown element whose text is this amount with its currency. |
| `approvalWaitMinutes` | `integer` | No | — | 1–240 | How long Nova's dialog waits for the user before it gives up, in minutes. Leave it out: then it waits as the user set it (normally until answered, at most a day), else 10. Inside run\_sequence the sequence's totalTimeoutMs (at most 30 min) still ends the wait; for a longer one call the tool directly and wait with nova.wait\_continue. |
| `agentId` | `string` | No | — | — | Optional agent identity for claim authorization at the MCP entry point. Defaults to 'default'. |

**`_meta.intent` is required.** Pass a short reason for the call, e.g. `"_meta": { "intent": "why this call is needed" }`; calls without it are rejected.

Capability bundle: `vault_auth` (load it with `nova.tools_bundle(bundle='vault_auth')`).
Tool category: `high_impact` (highest risk class; Nova's agent permission settings can ask before it runs).
<!-- /generated:parameters -->

---

## 3. Example Call

```json
{
  "_meta": { "intent": "Pay the order the user asked for" },
  "targetId": "tab-7",
  "cardId": "3f2a9c...",
  "fields": [
    { "role": "number", "selector": "#credit-card-number", "frameId": "F1" },
    { "role": "expiry", "selector": "#expiration", "frameId": "F2" },
    { "role": "cvc", "selector": "#cvv", "frameId": "F3" }
  ],
  "submit": { "selector": "button.pay-now", "label": "Jetzt kaufen" }
}
```
