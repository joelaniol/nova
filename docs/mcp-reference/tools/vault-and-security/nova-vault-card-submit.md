# `nova.vault_card_submit`

> **Clicks the pay button that was registered with a card fill and approved by the user.**

---

## 1. Overview

> [!NOTE]
> **Available since 1.0.0-alpha.21.**

Only the button named in `submit` of [`nova.vault_card_fill`](nova-vault-card-fill.md) can be clicked, only if it is still the same element, and only by the agent session that filled the card.

- **The user approved "fill and pay":** at most two clicks. The answer is always `status: accepted`, whether or not a click went out.
- **The user's purchase budget covered the order** (see [`nova.purchase_budget_status`](nova-purchase-budget-status.md)): one click. Nova reads the total again right before it. The answer is `status: accepted`, or `status: refused` with a `reasonCode` when Nova did not click, for example because the order changed, the budget no longer covers it, or the pay button changed. After a refusal do not retry and do not pay another way; tell the user.

Close the tab afterwards and check the order in a new tab of the same sandbox.

---

## 2. Parameter Reference

**Since 1.0.0-alpha.24:** if the shop still keeps its pay button locked, Nova waits up to 10 seconds for it. `card.submit_not_ready` means that nothing was clicked: call the tool once more, and tell the user if the button stays locked.

**Since 1.0.0-alpha.26:** while the tab stays locked after the click, `paymentSign` on the tab in `nova.tabs` says `card_form_gone` when the card fields are gone, or `confirmation_shown` when the page also confirms an order. It is a sign, not a proof: check the order in a new tab.

**Since 1.0.0-alpha.26:** an accepted click comes with a wait that ends by itself. Run the command in `wait` in the background, and when it ends call [`nova.wait_continue`](../downloads/nova-wait-continue.md) once. It tells how the payment ended, in fixed words and never with content of the page:

| `status` | Meaning |
| :--- | :--- |
| `tab_readable` | The tab moved on to a new page and is open to you again. Read the result there. |
| `confirmation_shown` | The page confirms an order. Check it in a new tab. |
| `card_form_gone` | The card fields are gone, nothing more is known. Check in a new tab. |
| `still_locked` | Nothing changed. Check in a new tab before you do anything else. |
| `tab_closed`, `tab_taken_over` | The user closed the tab or works in it. |

When the bank asks the user to confirm the payment, Nova notifies the user and keeps waiting, up to 15 minutes; `paymentSign` then says `bank_check_shown`. Do not pay again in the meantime.

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `targetId` | `string` | No | — | — | Tab ID of the checkout, or 'active'. |
| `agentId` | `string` | No | — | — | Optional agent identity for claim authorization at the MCP entry point. Defaults to 'default'. |

**`_meta.intent` is required.** Pass a short reason for the call, e.g. `"_meta": { "intent": "why this call is needed" }`; calls without it are rejected.

Capability bundle: `vault_auth` (load it with `nova.tools_bundle(bundle='vault_auth')`).
Tool category: `high_impact` (highest risk class; Nova's agent permission settings can ask before it runs).
<!-- /generated:parameters -->

---

## 3. Example Call

```json
{
  "_meta": { "intent": "Complete the approved payment" },
  "targetId": "tab-7"
}
```
