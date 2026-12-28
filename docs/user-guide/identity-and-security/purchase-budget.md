# Purchase Budget: Let Agents Buy Up to an Amount

> [!NOTE]
> The budget itself is available since 1.0.0-alpha.21. The limit per order and the monthly budget are **available since 1.0.0-alpha.23.**

---

## 1. What it is

Without a budget, every purchase by an agent asks you. With one, agents may buy up to your limits on their own. A dearer order asks you as before.

Agents never see the card number. Only you can set the limits.

> [!IMPORTANT]
> These are limits Nova keeps, not limits of your card or your bank. Choose amounts you are comfortable with, and switch the budget off when you do not need it.

---

## 2. Store a card

1. Open **Settings → Passwords & autofill → Payment cards**.
2. Choose **Set PIN**. With this Nova PIN you approve payments with a stored card.
3. Choose **Add card**.

If you leave out the security code, Nova asks for it at each fill. Cards are encrypted for your Windows account and never go into a backup.

---

## 3. Set your limits

On the same page, under **Purchase budget**, choose **Set limits**:

1. **At most per order:** what one order may cost. Empty means no limit per order.
2. **At most per month** or **At most in total:** what all orders together may cost.
3. **Budget applies:** *every month anew* (full again on the 1st, nothing left over is carried along) or *once, until used up*.
4. Choose **Save and turn on**.

The switch **Agents may buy on their own up to these limits** turns it off again at any time. The budget stays when Nova restarts.

---

## 4. When Nova still asks

Nova asks you even with a budget when:

* the order is above your limit per order, or more than what is left
* it is in another currency than the budget
* it is a subscription or another recurring charge
* Nova cannot read a clear final total on the page
* the page hands on an amount it does not show, or Nova suspects manipulated text
* the agent does not buy through a click Nova can check
* the agent already has three purchases under way

The dialog names the reason.

---

## 5. See what was bought

**Purchases by agents** lists the purchases with their state, for example *purchase started* or *outcome unclear*. If nothing was charged, choose **Purchase did not happen** to put the amount back into the budget.

---

## 6. The tab is locked after a card was filled in

While card data is in a tab, agents get nothing out of that tab. The lock ends by itself once the tab has left the card page, so the agent can read the order confirmation.

---

## Related documentation

* [Questions and approvals](../agents/questions-and-approvals.md)
* [Passwords & vault](passwords-and-vault.md)
* [Acceptable Use Policy](../../../ACCEPTABLE-USE.md)
* [`nova.purchase_budget_status`](../../mcp-reference/tools/vault-and-security/nova-purchase-budget-status.md) (for agents and developers)

---

[Back to Identity & Security](README.md) · [All user guides](../README.md)
