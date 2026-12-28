# `nova.vault_card_list`

> **Lists the payment cards stored in Nova without their numbers.**

---

## 1. Overview

> [!NOTE]
> **Available since 1.0.0-alpha.21.**

Use it to pick the `cardId` for [`nova.vault_card_fill`](nova-vault-card-fill.md). Each card comes with its label, brand, last 4 digits, expiry, whether it has expired (`expired`; an expired card is refused by the fill) and whether a security code is stored. The card number and the security code are never returned. An empty list means the user has not stored a card yet; they add cards in Nova's settings.

---

## 2. Parameter Reference

**Since 1.0.0-alpha.24:** `releasedForBudget` is `true` on the card the user released for the purchase budget. It pays without a PIN while the order fits the limits.

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
This tool takes no parameters.

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `vault_auth` (load it with `nova.tools_bundle(bundle='vault_auth')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Example Call

```json
{
  "_meta": { "intent": "Pick the card for the checkout" }
}
```
