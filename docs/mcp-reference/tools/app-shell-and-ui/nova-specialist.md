# `nova.specialist`

> **Says which agent of the user is responsible for something, and makes an agent a specialist.**

* **User Guide:** [Specialists](../../../user-guide/agents/specialists.md)
* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Upcoming in v1.0.0-alpha.26 - not in a published release yet.** The current setup does not have this tool.

A specialist is an agent (Claude Code, Codex or Antigravity) that is responsible for one field for good, such as selling or the web pages. It has a fixed name and a description, and Nova opens its session when there is something for it. With `nova.specialist` an agent finds the one that is responsible, describes itself, or continues for another one. The work itself is given with [`nova.agent_messages`](nova-agent-messages.md) and `task: true`.

The tool works while **Settings → AI & agents → Features & plugins → Agent messages** is on.

### Actions

| `action` | What it does |
| :--- | :--- |
| `find` (default) | Who is responsible, by what has to be done or by the address of a page. Without `query`: all of them. |
| `get` | Everything about one. About the calling agent itself also its playbook, its handover and what the user agreed with it. |
| `become` | The calling agent becomes a specialist, when the user wants that. |
| `propose` | Asks the user whether another agent should be one. |
| `update` | Changes the caller's own description. What is given replaces what stood there; the rest stays. Also writes its playbook and its handover. |
| `learn` | Adds one thing the caller learned to its playbook, with the date. |
| `agree` | Asks the user to settle something for good; they get the wording with yes and no. |
| `take_over` | Continues as a specialist whose conversation has ended or has become too long. |
| `step_down` | The caller becomes a normal agent again, when the user says so. |

### Who decides

The user does. `become`, `step_down` and a new `name` need a word of the user to this agent within the last half hour; otherwise Nova asks the user (`status: "user_asked"`) or says that only the user decides this. `propose` always asks. The answer `user_asked` is not a failure: nothing has to be called again, because a yes takes effect at once.

Being a specialist allows an agent nothing new.

### What a specialist knows

The **playbook** says how the specialist works and what it has learned. The **handover** says what is going on right now. Both belong to the role and not to a conversation: after a compaction, in a new conversation or when another agent takes over, `get` brings them back. Only the specialist and the user read and write them; other agents get neither with `get`.

`agreedWithUser` in the answer of `get` lists what the user settled with the specialist. Only the user adds to it or takes something back. An agreement is the user's word to the agent. It does not switch off any question Nova asks itself.

When the user changes one of these on the specialist's page, the agent hears so once with its next Nova answer.

### When another agent continues

`take_over` brings the name, the playbook, the handover, what the user agreed, the open tasks, the messages and the fastlanes to the calling agent. If the specialist's conversation can still be opened, this needs the user's word or their yes. If the earlier agent is working, the change waits until it has finished its turn. The first call of the earlier agent afterwards is not carried out and returns `specialist.handed_over`, so that nothing is done twice.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `action` | `string` | No | `"find"` | `find`, `get`, `become`, `propose`, `update`, `learn`, `agree`, `take_over`, `step_down` | find: who is responsible for something. get: one of them, or yourself. become: you are one from now on. propose: another agent should be one. update: change what stands about you, your playbook or your handover. learn: add one thing to your playbook. agree: let the user confirm something that is to hold from now on. take\_over: continue for another one. step\_down: stop being one. |
| `query` | `string` | No | — | ≤ 300 characters | For find: what has to be done, in your own words, or the address of a page. Left out: all of them. |
| `name` | `string` | No | — | ≤ 20 characters | For get and take\_over: the specialist. For become and propose: what the user and everyone else call it, 1 or 2 words for the field ('Technik', 'Sales'). For update: a name you would rather have or the user wants for you; one the user gave you you keep, unless they want another. The user is told. |
| `agent` | `string` | No | — | ≤ 300 characters | For propose: the agent, as nova.agent\_messages(action='agents') gives it in 'to', or its session id. |
| `summary` | `string` | No | — | ≤ 200 characters | What it is there for, in one sentence and in words the user would use: 'Looks after the web pages and repairs what does not work.' Everyone reads this first. |
| `special` | `string` | No | — | ≤ 400 characters | What it knows or can do that no other agent does. |
| `tasks` | `array` of `object` | No | — | ≤ 12 items | What others can give it to do. By these it is found. |
| `notTasks` | `array` of `string` | No | — | ≤ 12 items | What it does not do, and who does: 'Ads: that is Werbung'. |
| `places` | `array` of `string` | No | — | ≤ 12 items | The sites and folders it looks after: 'example.com'. |
| `playbook` | `string` | No | — | ≤ 24000 characters | For update: how you work, as a whole text in Markdown; it replaces the one before, so read that first (action='get'). What a new conversation of yours must know to do it as well as you: steps, accounts and folders to use, how the user likes it, traps. It may name files instead of repeating them. No passwords: they belong in Nova's vault. Only you and the user read and write it. |
| `handover` | `string` | No | — | ≤ 8000 characters | For update: what is going on right now, as a whole text: each running thing with its next step, what you promised to whom and until when, what went out already, what is unclear, what you asked the user. Write it before you stop in the middle of something and when it has changed; if nothing is open, say so. |
| `text` | `string` | No | — | ≤ 600 characters | For learn: what you learned, one sentence that is understood without this conversation. For agree: the wording that is to hold, one sentence of at most 300 characters in the user's language. |
| `words` | `array` of `string` | No | — | ≤ 24 items | Other words somebody would search for, also in the user's language. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `system_tools` (load it with `nova.tools_bundle(bundle='system_tools')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### Who repairs web pages?
```json
{ "name": "nova.specialist", "arguments": { "action": "find", "query": "a link on the web page does not work" } }
```
```json
{
  "structuredContent": {
    "ok": true,
    "status": "found",
    "count": 3,
    "specialists": [
      { "name": "Web pages", "summary": "Looks after the web pages and repairs what does not work.", "fits": "Repair a page", "needs": "the address and what is wrong", "state": "resting" }
    ],
    "next": "Give it the whole thing, it does not see your conversation: nova.agent_messages(action='send', to=['Web pages'], task=true, text='...'). ..."
  }
}
```

### Give it the task
That is a call of [`nova.agent_messages`](nova-agent-messages.md) with `action: "send"`, `to: ["Web pages"]`, `task: true` and the whole task as `text`, for example: "The link 'Shipping' at www.example.com/shop leads to an error page."

### Become one
```json
{
  "name": "nova.specialist",
  "arguments": {
    "action": "become",
    "name": "Sales",
    "summary": "Sells what the user does not need any more.",
    "tasks": [{ "what": "Sell something", "needs": "photos and the price you have in mind" }],
    "notTasks": ["Repairs on the web page: that is Web pages"]
  }
}
```

### Keep what you learned
```json
{ "name": "nova.specialist", "arguments": { "action": "learn", "text": "The shop's cache needs a purge after each change, or buyers see the old price." } }
```

### Write down what is going on
```json
{ "name": "nova.specialist", "arguments": { "action": "update", "handover": "Running: new shipping page, waits for the logo from the user (asked today). Promised: online by Friday. Already out: the mail to the printer." } }
```

---

## 4. Operational Best Practices

* **Look before you do something outside your own task on the side.** The one that is responsible knows the matter already.
* **Say what you can be given in the words of whoever needs it.** By these words you are found.
* **`maybe: true`** means that only a word or so fits. Read `summary` and `notTasks` before you give it anything.
* **Read before you write the playbook anew.** `playbook` replaces the whole text. If the caller has not read the text as it stands, nothing is changed and the answer brings it in `current`.
* **No passwords in the playbook.** They belong in Nova's vault.
* **After `take_over`, read first.** A task may be half done.

### Reason codes

| Code | Meaning |
| :--- | :--- |
| `specialist.user_decides` | Only the user decides this; Nova asks them or names what is missing. |
| `specialist.name_taken`, `specialist.name_not_usable` | The name belongs to another agent, or it fits every agent. |
| `specialist.holds_another` | One agent is at most one specialist. |
| `specialist.unknown`, `specialist.agent_unknown` | There is no specialist or agent of that name. |
| `specialist.not_yours`, `specialist.already_yours` | The caller is no specialist, or it is this one already. |
| `specialist.playbook_not_read` | The caller had not read the text it wanted to replace; `current` has it. |
| `specialist.text_too_long`, `specialist.playbook_full` | The text is longer than allowed, or the playbook has no room left. Nothing was changed. |
| `specialist.already_there` | This is learned or agreed already, word for word. |
| `specialist.too_many_agreements` | Three proposals wait for the user, or 30 agreements exist. |
| `specialist.handed_over` | Another agent has the role now; the call was not carried out. |
| `specialist.session_not_verifiable` | Nova cannot tell which agent is calling. |

---

## 5. Related Tools

* [`nova.agent_messages`](nova-agent-messages.md) - gives a specialist its tasks and brings the result.
* [`nova.agent_sessions`](nova-agent-sessions.md) - who is there and what each agent is doing.
* [`nova.fastlane_subscribe`](../fastlanes/nova-fastlane-subscribe.md) - the waiter that wakes an agent.
