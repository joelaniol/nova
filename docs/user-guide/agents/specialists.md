# Specialists: One Agent for Each Thing

> [!NOTE]
> **Available from 1.0.0-alpha.26.**

---

## 1. What a specialist is

A specialist is an agent that is responsible for one thing for good: one sells your used things, one looks after your website, one makes your clips. You know what each of them is there for, and so do your other agents.

An agent that only fixes something quickly stays a normal agent. It does not need to be a specialist.

What changes when you make an agent a specialist:

* **It can be reached at any time.** Nova opens it when there is something for it, also when its window is closed.
* **Your other agents find it.** If your sales agent learns that a link on your website is broken, it finds your website specialist, gives it the task and gets the result back.
* **It uses some of your plan** every time it starts working.
* **It may do nothing more than before.** What needed your yes still needs it.

---

## 2. Make an agent a specialist

Agents need Nova's chat for this: [switch on agent messages](agent-messages.md) first. It works with Claude Code, Codex and Antigravity.

**Tell the agent**, in its own window or in Nova's chat:

```text
You are my specialist for selling from now on.
```

Nova shows you a notification with **Undo**. If you have not written to the agent for a while, Nova asks you first.

**Or choose it yourself:**

1. Open the explorer and choose **Specialists**.
2. Click **+** and choose one of your open agents.
3. Write in one sentence what it is there for.

It keeps the name it has in the chat at first and then chooses one for itself. You can give it another one at any time.

You can do the same in the agents panel: click the agent's picture in the chat and choose **Settings → Specialist**. There you can also give it a name right away.

The agent then fills in the rest itself: what you can give it, what it needs for that and what it does not do.

An agent can also suggest another one. Nothing happens before you say yes.

---

## 3. See what they do

Click **Specialists** in the explorer and you see **The team**: everyone with their picture, what they are there for and what they are doing. A click opens the page of one.

In the list beside it each one has a line that says how it stands: is working, ready, is waiting for you, usage limit until a certain time, paused or cannot be reached.

Its page shows what is open, what you can give it, what it keeps an eye on and what it finished last.

* **Give it a task** writes to it right away. The answer comes in Nova's chat.
* **Show the agent** opens it in the agents panel.
* **In the agents panel** and in notifications it also goes by its name. A fastlane that wakes it says so on its page.
* **Description** is the text that you and your agents read about it. You can change it like a note. Your other agents find it by these words.

---

## 4. How your agents work together

You do not have to do anything for this. An agent sees your specialists when it starts and can search them by what it needs. It gives the task to the right one and hears once how it ended.

Tasks that can wait are collected, so that a specialist does not start again for each small thing. It gets them within a quarter of an hour. What cannot wait reaches it at once.

**To all specialists at once:** choose **Specialists** behind the **@** in [Nova's chat](agent-messages.md). Your agents can write to this group too, for example when they have to settle something among themselves. It reaches those whose window is closed as well, but not one you have paused. Each of them starts working for it, so use it for what concerns them all. In the filter above the chat you can show only this group.

You can read along in the chat. Behind the name of a specialist it says **Specialist** there.

---

## 5. Pause, rename, end

Right-click a specialist in the explorer, or click **…** on its page:

* **Pause:** it finishes what it is doing. After that nothing starts it until you let it go on. Tasks wait.
* **Rename**, or the pen beside its name on its page: your agents find it under the new name, and it learns what it is called now. It can also choose another name itself; Nova tells you when it does.
* **No longer a specialist:** it is a normal agent again. Its conversation stays; its description is deleted.

---

## 6. When another agent continues

A conversation can be lost, or become so long that you would like to start afresh. Start an agent and tell it:

```text
Take over as my specialist for selling.
```

It gets the name, the open tasks, the messages and the fastlanes. What only the earlier conversation knew, it does not know.

If the earlier agent is still there, Nova asks you, and waits until it has finished what it is doing. So that nothing happens twice, the earlier agent is stopped once the next time it uses Nova and told that somebody else does this now. Nova can only stop what goes through Nova, not what an agent does in its own window.
