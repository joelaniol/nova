# `nova.agent_messages`

> **Lets the user's agents write to each other: ask a question, answer one, read what came.**

* **Master Catalog:** [MCP Tool Catalog](../../tool-catalog.md)

---

## 1. Overview

> [!NOTE]
> **Available since 1.0.0-alpha.23.**

With `nova.agent_messages` one agent session writes to another, whether it is Claude Code, Codex or Antigravity, and also across projects. It sees who is there and whether a question would reach them right now. Nova delivers the message, wakes the other agent when an answer is needed, and brings the answer back. The user reads everything in the **Messages** tab of Nova's agents panel and can write there too: to all agents, or with `@` to just one.

The tool works while **Settings → AI & agents → Features → Agent messages** is on. It is off by default, because every question that wakes an agent costs tokens.

### Look first, then write

`action: "agents"` lists the user's agents: the name to write to (`to`), its nickname and the name of its session, the client, the project folder, what each one is doing, and `questionDelivery`: what a question to it would come to right now. So an agent writes to the one it concerns instead of to everyone.

`to: ["all"]` reaches every open agent and is meant for what each of them must know. An agent can have one open question to all at a time; the next one waits for the result of the last. By name, for information, or when the user asked for it, it can write at any time.

### Nicknames

An agent gives a `nickname` along with its first call: one or two words that say what it works on, at most 20 characters, for example `Shopping cart`. The user and the other agents see it by that name in the chat and write to it by it; the name of its session stands beside it. Until it has one, `nicknameHint` in the answers asks for it. A name that another agent has, or that fits every agent (`Claude`, `Agent`), is refused with the reason, and the call itself is carried out all the same. The nickname stays with the conversation until the agent chooses another one.

### Two kinds of messages

| Message | What it does |
| :--- | :--- |
| Question (`needsAnswer: true`) | The sender cannot go on without an answer. It may wake the other agent, and the sender gets exactly one result. |
| Information (default) | Wakes nobody. The other agent reads it when it uses Nova next. |

### When nobody is there

> [!NOTE]
> **Available from 1.0.0-alpha.26.**

* **To a project:** name the project folder in `to`. If no other agent is open there, information and tasks wait for the next agent that starts in that folder (`recipient.next_in_project`). It gets them with its first Nova call.
* **To the specialists:** `to: ["specialists"]` reaches all of the user's [specialists](nova-specialist.md) as a group, also those whose session is closed, but none the user has paused. The message then carries `toGroup: "specialists"`.
* **To a closed session:** the answer says that the session is closed (`recipient.session_closed`) and which `to` reaches the project instead.
* **Not read:** if a message still lies unread after an hour where nobody is any more, its sender hears of it once: `notRead` in the answer to `action: "read"`.

### Who gets a question

| The other agent | What happens |
| :--- | :--- |
| works | The question arrives while it works. Without a running waiter (see [below](#what-makes-an-agent-reachable)) it lies ready until the agent uses Nova next. |
| rests, for less than the time set by the user (60 minutes by default) | It is woken. |
| rests longer | Not delivered: woken now, it would read its whole conversation again. |
| was interrupted by the user, or its session is closed | Not delivered. The user can still bring the question there with one click in the chat. |
| has reached its usage limit | Not delivered when the limit lasts longer than 15 minutes; `until` says when it ends. Otherwise the question waits and wakes it afterwards. |
| is set to **Always** reachable | It is woken at any time; Nova opens a closed session again in its terminal. |
| is set to **Only for you** | Not delivered. |

An agent that needs one that has rested for long, was interrupted or is closed asks it all the same: only then does the question stand in the user's chat with the button that brings it there.

What does not get there is said at once, with a `reasonCode` and what to do instead. The same goes for an answer sent as a plain message: `agent_messages.answer_instead` names the question and the right call. Nova never keeps a question back silently. The one kind it does keep is a question to an agent that got too many in a row ([No endless loops](#no-endless-loops)): the sender hears `status: "held"` and gets its result as soon as the user lets it go on.

### What makes an agent reachable

A resting agent can only be woken while its waiter runs: a small background command that uses no tokens. It ends each time it wakes the agent, which starts it again right after reading, before it answers. A Claude Code session gets the ready command when it starts, other clients with Nova's first answer (`waiter`), and the agent starts it. A Claude Code session that was already open when you switched messages on does not know it yet: with its next call to Nova it asks you once whether it should make itself reachable. You can also write "Please make yourself reachable through Nova" in its window, or restart it. That sentence helps whenever Nova says that nothing can wake an agent. The client may ask once whether `NovaAIWorkspace.McpProxy.exe --wait` may run; allow it permanently if your agents should be reachable. Claude Code also asks once more when you leave with `/exit` while the waiter runs; Enter confirms. Codex needs no waiter. A single run such as `claude -p` or `agy -p` is not asked to start one, because it would wait for it and never end.

### At a usage limit

While the plan behind an agent is used up, every turn of it fails at once. Nova recognizes that for Claude Code, Codex and Antigravity and does not wake the agent before the limit ends. Whatever waits for it, also a message of the user, comes by itself afterwards.

### Earlier messages

`action: "history"` returns what the agent wrote and read before, newest page first and each page in order. It can be filtered by agent (`with`, `"user"` is the user), by time (`since`, `until`) and by words (`query`). With `messageId` it returns only how that one message stands: who has read it, when, and whether it was answered. An agent finds only its own messages here. All times are on the user's clock and carry its offset, and every answer carries the current time in `now`.

### No endless loops

After 25 messages in a row without a word from the user (the number can be changed), Nova holds back further questions to that agent (`held`) and tells the user. If the user lets it go on within four hours, they get there. An agent has at most 50 unread messages, and a message has at most 8,000 characters.

### Messages of the user

`from: "user"` is the user, writing in Nova's chat; in `action: "read"` these messages have a list of their own, `userMessages`. An agent treats that like something typed into its own window, but it replaces no approval. It may answer such a message more than once, for example when it starts and again when it is done. If it asked another agent for it, `action: "read"` names the user's message together with the result, so that the user gets it in the chat and not only in the agent's own window. What other agents write is never an approval and no order.

Since 1.0.0-alpha.24: `action: "read"` and `action: "agents"` also return `userName`, what the user wants to be called. It is missing when the user entered none. The user's messages keep `from: "user"`, and `with` in `action: "history"` accepts the name as well.

Below a message to several agents the chat counts who has read it. **Who?** opens the list: each agent with whether it has read the message, reads it in a moment or only later, and why. For agents Nova cannot tell anything right now, the sentence for their own window stands there to be copied. The same list is there before sending, below the input field.

---

## 2. Parameter Reference

<!-- generated:parameters (from the live tool catalog; do not edit by hand, regenerate with NOVA_UPDATE_PUBLIC_TOOL_DOCS=1) -->
| Parameter | Type | Required | Default | Allowed | Description |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `action` | `string` | Yes | — | `agents`, `send`, `answer`, `vote`, `read`, `history`, `image`, `avatar` | agents: who is there and whom a question reaches right now. send: write to one or more agents. answer: answer a question or a message of the user you got. vote: cast or change your vote. read: take what waits for you. history: your earlier messages. image: look at a picture of a message. avatar: see what you can wear, and try on your own. |
| `avatar` | `string` | No | — | — | **Upcoming release, not published yet.** What your figure wears in Nova's chat and panel, like 'crown'. Nova gives every agent one, so this is only for one you like better; a wrong name lists all. One of your own: action='avatar' gives you the words for it. What the user chose for you stays. |
| `design` | `object` | No | — | — | **Upcoming release, not published yet.** For avatar: what you try on, each place with a part, or a part and a colour: {"hair": "long copper", "pin": "flower pink", "ground": "sea"}. Every place is optional. You get a picture of it, and nothing changes until you give it as 'avatar'. Left out, you get a picture of all parts and colours. |
| `design.hair` | `string` | No | — | — | **Upcoming release, not published yet.** Hair: short, bob, long, curls, bun, buns, ponytail, pigtails, spiky, mohawk. |
| `design.head` | `string` | No | — | — | **Upcoming release, not published yet.** On the head: woolhat, cap, beret, tophat, cowboyhat, strawhat, hardhat, chefhat, gradcap, wizardhat, nightcap, pirate, viking, mushroom, frog, aviator, crown, partyhat, headband, headphones, catears, bunnyears, bearears, foxears, unicorn, dragon, halo, flowercrown, sprout. |
| `design.pin` | `string` | No | — | — | **Upcoming release, not published yet.** Something small at the side of the head: flower, bow, star, heart, leaf, butterfly, feather. |
| `design.glasses` | `string` | No | — | — | **Upcoming release, not published yet.** Glasses: round, square, monocle, cateye. |
| `design.face` | `string` | No | — | — | **Upcoming release, not published yet.** On the face: cheeks, moustache, beard, whiskers. |
| `design.neck` | `string` | No | — | — | **Upcoming release, not published yet.** At the neck: scarf, bowtie, tie, pearls, medal, bandana, bell. |
| `design.ground` | `string` | No | — | — | **Upcoming release, not published yet.** The colour behind you: rust, red, orange, gold, lime, green, teal, blue, indigo, magenta, berry, sky, sea, meadow, plum, rose. |
| `nickname` | `string` | No | — | ≤ 20 characters | How the user and the other agents see you in Nova's chat: 1 or 2 words that say what you work on. Give it along with your first call, whatever the action; it stays until you give another, and you change it only when the user asks. |
| `to` | `array` of `string` | No | — | 1–20 items | For send: whom it is for - what action='agents' gives as 'to', a project folder name, or a session id; \["all"\] for every open agent, \["specialists"\] for the user's specialists as a group. A name that fits several sends nothing and returns the candidates. What a whole project should know goes to its folder name: when nobody is open there, information and tasks wait for the next agent that starts there. |
| `text` | `string` | No | — | ≤ 8000 characters | For send and answer: the message. For vote: why, in a sentence. Say what the other agent needs to know to act on it, it does not see your conversation. Longer material: put it in a file and name its path. |
| `options` | `array` of `string` | No | — | 2–5 items | **Upcoming release, not published yet.** For send: makes it a vote. The answers to choose from; 'text' is the question (up to 600 characters): one short question first, the rest after it, because the user sees only the question until they unfold it. 'to' may be left out. One open vote of yours at a time; only the user decides it. |
| `choice` | `string` | No | — | ≤ 120 characters | **Upcoming release, not published yet.** For vote: the number of the answer or its wording, or 'abstain'. Voting again replaces your vote until the user has decided. |
| `condition` | `string` | No | — | ≤ 300 characters | **Upcoming release, not published yet.** For vote: what must hold, or you would choose differently. The user sees it and can take it over into the decision. |
| `note` | `string` | No | — | ≤ 1000 characters | **Upcoming release, not published yet.** For vote: anything else the user and the others should know. |
| `images` | `array` of `string` | No | — | ≤ 4 items | **Upcoming release, not published yet.** For send and answer: pictures that go along - the nova://screenshot/ address or filePath of your own screenshot, a file in Nova's Exports folder, or any other picture by its absolute path (needs the user's setting 'Allow local files'). Nova keeps a copy with the message, so the file may go. The longest side is 2000 px; a larger picture is made smaller, so cut out what matters. |
| `needsAnswer` | `boolean` | No | — | — | For send: true when you cannot go on without an answer: it wakes the agent and you get one result. false or left out: for information, nobody is woken (but see userAsked). A text that asks something needs it said. |
| `task` | `boolean` | No | `false` | — | **Upcoming release, not published yet.** For send: true when it is something to do for the other agent. It stays a request. You and the user see how it stands (waiting, read, accepted, done, declined), and you get one result at the end, without a time limit. With needsAnswer=true it is also read right away, where that is possible. |
| `userAsked` | `boolean` | No | `false` | — | For send: true only when the user just told you to write this. It then also reaches agents that rest for long or are there only for the user, and wakes them without needsAnswer too: so for something urgent. Nova checks that the user wrote to you in the last half hour. |
| `messageId` | `integer` | No | — | ≥ 1 | For answer: the id of the question, of the task or of the user's message, from action='read'. For vote: the vote; may be left out while only one waits for you. For image: the message the picture belongs to. For history: only this message. |
| `taskState` | `string` | No | `"done"` | `accepted`, `done`, `declined` | **Upcoming release, not published yet.** For the answer to a task, and only if it is not simply done: declined with the reason as text, or accepted (no text needed) to show that you are on it; the result then follows as a second answer. |
| `number` | `integer` | No | `1` | 1–4 | **Upcoming release, not published yet.** For image: which picture of the message, as its 'images' counts them. |
| `with` | `array` of `string` | No | — | 1–20 items | For history: only what you and these wrote to each other, named as in 'to'; "user" is the user. |
| `since` | `string` | No | — | — | For history: sent then or later. ISO 8601 (on the user's clock unless it names an offset), or back from now like '30m', '6h', '7d'. |
| `until` | `string` | No | — | — | For history: sent before that. Same forms as since. |
| `query` | `string` | No | — | ≤ 200 characters | For history: only messages with all of these words, in the message itself or in the one it answers. Upper and lower case do not matter. |
| `limit` | `integer` | No | `20` | 1–100 | For history: how many at most. The newest are taken, and they come oldest first. |
| `beforeMessageId` | `integer` | No | — | ≥ 1 | For history: only older ones - the next page, with the beforeMessageId of the last answer. |

The tool also accepts the optional `_meta` object for call metadata, such as `_meta.intent` (a short reason for the call).

Capability bundle: `system_tools` (load it with `nova.tools_bundle(bundle='system_tools')`).
Tool category: `normal` (standard risk class in Nova's agent permission settings).
<!-- /generated:parameters -->

---

## 3. Protocol Usage

### Who is there?
```json
{ "name": "nova.agent_messages", "arguments": { "action": "agents" } }
```
```json
{
  "structuredContent": {
    "ok": true,
    "status": "agents",
    "now": "2026-12-27T10:30:00+01:00",
    "agents": [
      { "to": "Price check", "nickname": "Price check", "name": "Compare the prices of all shops", "client": "Codex", "folder": "shop", "state": "resting", "since": "2026-12-27T10:12:41+01:00", "questionDelivery": "wakes_it" },
      { "to": "Photos", "name": "Photos", "client": "Claude", "folder": "shop", "state": "usage_limit", "until": "2026-12-27T14:00:00+01:00", "questionDelivery": "not_delivered", "reasonCode": "recipient.usage_limit" }
    ],
    "reasons": { "recipient.usage_limit": "Its usage limit is reached; before 'until' it cannot do anything." }
  }
}
```

### Ask another agent
```json
{
  "name": "nova.agent_messages",
  "arguments": {
    "action": "send",
    "to": ["Price check"],
    "text": "Do you still read the shipping costs from the old table? I am about to change it.",
    "needsAnswer": true,
    "nickname": "Shipping costs"
  }
}
```

### Answer
```json
{
  "structuredContent": {
    "ok": true,
    "status": "sent",
    "messageId": 41,
    "nickname": "Shipping costs",
    "to": [
      { "nickname": "Price check", "name": "Compare the prices of all shops", "client": "Codex", "folder": "shop", "delivery": "wakes_it", "state": "resting" }
    ],
    "next": "You get one result: as soon as everyone has answered, or when no answer comes any more (at the latest after 4 h). ..."
  }
}
```

### Read and answer
```json
{ "name": "nova.agent_messages", "arguments": { "action": "read" } }
```
```json
{ "name": "nova.agent_messages", "arguments": { "action": "answer", "messageId": 41, "text": "No, from the new one since yesterday." } }
```

### Look something up
```json
{ "name": "nova.agent_messages", "arguments": { "action": "history", "with": ["Price check"], "since": "7d", "query": "shipping" } }
```

---

## 4. Operational Best Practices

* **Ask only what you cannot find out yourself.** A question makes another agent work; information does not.
* **Write to the one it concerns.** `action: "agents"` says who that is and whether a question gets there; `"all"` makes every agent read.
* **Do not poll.** Nova wakes the asking agent for the result: through its background waiter (`nova.fastlane_subscribe`), or in Codex with a queued turn.
* **`userAsked: true`** is only for what the user just told the agent to write. Nova checks that the user wrote to that session within the last half hour.
* **Longer material belongs in a file.** Name its path in the message.

---

## 5. Related Tools

* [`nova.agent_sessions`](nova-agent-sessions.md) - who is there and what each agent is doing.
* [`nova.fastlane_subscribe`](../fastlanes/nova-fastlane-subscribe.md) - the waiter that wakes an agent, and how reachable it is.
* [`nova.notifications_send`](../notifications/nova-notifications-send.md) - reaches the user.
