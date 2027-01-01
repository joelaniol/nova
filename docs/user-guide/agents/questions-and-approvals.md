# Questions and Approvals: Answer Your Agent

When an agent wants to do something that needs your yes, Nova shows a dialog. Its header says who is asking.

> [!NOTE]
> A message with your answer, the gear in the dialog and the notice for a waiting sign-in are **available since 1.0.0-alpha.23.**

---

## 1. Your answers

Not every dialog offers all of these:

| Button | What it does |
|---|---|
| **Allow once** | Yes, for this one time |
| **For this session** | Yes, and do not ask again in this session |
| **Always allow** | Yes, permanently. The button says what it covers |
| **Deny** | No |
| **Later** | Hides the dialog. The question stays open and the agent keeps waiting |

If Nova is set to ask every time about a kind of action, the dialog leaves out **For this session**, because Nova would ask again anyway. You change that in **Settings → AI & agents → Access & rules → Access permissions**.

---

## 2. Tell the agent why

Click **Add a message** and write what you want instead, for example "too expensive, take the other one". The agent gets it together with your yes or no, so you do not have to switch to its window.

---

## 3. When you do not answer

Click the gear in the dialog. You choose between:

* **Wait for my answer:** the question stays open until you decide, and the agent goes on after that. This is how Nova starts out. The dialog for a saved payment card stays open for up to a day.
* **Deny if unanswered after (seconds):** Nova says no after a time you choose, from 5 to 3600 seconds.

The same choice is in **Settings → AI & agents → Access & rules → Access permissions**.

Questions about a connection password, a new SSH server, website data and plugin access wait for you as well.

---

## 4. Purchases

A yes to a purchase counts only for the amounts the dialog showed. If the page shows another amount afterwards, Nova asks again and names the earlier one.

To let agents buy smaller things without asking, set a [purchase budget](../identity-and-security/purchase-budget.md).

---

## 5. When a sign-in needs you

An agent can sign in for you with a saved login. If the website then wants your confirmation on the phone, a code or a passkey, Nova tells you at once and shows until when. Do that step yourself. The agent waits and goes on by itself.

---

## 6. When a page asks whether you are human

Some sites first check whether a person is there, for example with an "I am not a robot" box. The agent stops there and asks you, and Nova shows a notification that opens the tab. Solve the check yourself; the agent keeps the tab.

> **Available since 1.0.0-alpha.24:** once you have solved it, the agent goes on by itself, even if it had already stopped working (Claude Code, Codex and Antigravity). Up to alpha.23 you had to tell it.

Agents may tick such a box themselves only if you allow it: **Let agents answer captchas** in the [AI & agents settings](../settings/ai-and-agents.md).

---

## Related documentation

* [Website and agent permissions](../identity-and-security/permissions.md)
* [AI & agents settings](../settings/ai-and-agents.md)
* [Taking over and emergency stop](taking-over-and-emergency-stop.md)

---

[Back to Agents](README.md) · [All user guides](../README.md)
