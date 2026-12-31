# Fastlanes: Let Nova React for You

> [!NOTE]
> **Available since 1.0.0-alpha.21.** What came later carries its version.
>
> **Verfügbar seit 1.0.0-alpha.21.** Was später dazukam, trägt seine Version.

---

## 1. What it is

A fastlane is an automation you ask your agent to set up once. Nova then does the rest on its own, without an agent having to keep watching. It can react to:

* **A network monitor**, for example when a server has been down for 30 seconds.
* **The clock**, for example every weekday at 07:30, every 15 minutes, or once at a set time.
* **A file that arrives or changes in a folder.** Nova looks at names, sizes and change times only, never at the content.
* **A web page** *(own background pages since 1.0.0-alpha.23)*, for example a new entry in a list or a price that changes.
* **A website's notification.**
* **New mail in a folder** *(since 1.0.0-alpha.23)*. Nova reads only sender, subject and time, and leaves the mail unread.

Then Nova shows a notification, or sends a message to a web address. No AI is involved in that. If a case needs thought, the fastlane can additionally wake the agent session that proposed it, or start a Claude run in the background with the task and tools you approved.

> Scheduled tasks were replaced by fastlanes. Existing scheduled tasks are not carried over; ask your agent to set the automation up again as a fastlane.

---

## 2. How to ask your agent

Type this in your agent conversation (Nova must be connected):

* "Tell me when my web-1 monitor has been down for 30 seconds."
* "Remind me every weekday at 07:30 to check the orders."
* "Notify me when a new CSV file lands in my Downloads folder."
* "Watch my messages on this marketplace and wake yourself when a new one comes in."
* "Set yourself an alarm for tomorrow at 9 to check the delivery."

The agent shows you what it plans. You do not have to write anything technical.

---

## 3. Where you approve

* A fastlane that only notifies you, wakes the session that proposed it, or calls an address on your PC or in your local network starts at once. Nova tells you, and you can pause or delete it any time.
* A fastlane that starts a run on your Claude account or calls an address on the internet asks you first. The question shows in plain words what happens when, and which tools a run may use. Tools Nova cannot limit to a fixed reach are named separately and are always asked.
* If a run is to start programs of your project, such as a script or git, the question names them. No others start. *(since 1.0.0-alpha.23)*
* Several fastlanes that belong together come in one dialog. *(since 1.0.0-alpha.23)*
* If you do not answer right away, the proposal waits in the agents panel and does nothing until you decide. Unanswered proposals expire after a week.

An agent can never approve its own fastlane.

---

## 4. Pause and delete

Open the [agents panel](../agents/agents-panel.md) to see your fastlanes, what they did lately and their state. There you can pause, resume and delete.

* Your agent may pause and delete a fastlane, too. If it wants to resume one that you paused, Nova asks you: **Resume** or **Keep it paused** *(since 1.0.0-alpha.26)*. After a no, Nova does not ask about this pause again for 12 hours.
* A fastlane that hits its hourly limit three hours in a row is paused by Nova, and you are told. It runs again only when you resume it.
* The **Emergency stop** halts all automations. See [Emergency stop](../../getting-started/emergency-stop.md).
* Events that happen while a fastlane is paused are not caught up later.

**Log** *(since 1.0.0-alpha.23)* shows what a fastlane did in the last 14 days: what triggered it, what the agent did with it, what went wrong and when that was over.

### In the explorer

> **Available since 1.0.0-alpha.23.**

Open the [explorer](explorer.md) with the folder button in Nova's toolbar and choose **Fastlanes**. What needs you stands on top, then what runs, sorted by project, then what you paused. Click a fastlane to see in plain words what it does, what it watches and what happened last; its log has a tab of its own. Right-click it for **Deactivate** and **Activate**.

---

The Settings card **Agent runs** now only holds the paths of the Claude and Codex programs.

---

## 5. Keep an agent always reachable

> **Available since 1.0.0-alpha.23.**

A fastlane can wake an agent only while its session is open. If an agent should be there at any time, keep it always reachable:

* **Ask the agent.** Type "Make yourself persistent" in its conversation. Nova confirms it with a notification, where you can undo it.
* **Or set it yourself.** Open the agents panel, click the agent and set **Reachable** to **Always**.

If its session is closed and something waits for it, Nova opens it again in its terminal, in the background, and the agent goes on in the same conversation. Nova never opens a conversation that is still open somewhere, and it opens nothing while the **Emergency stop** is on.

After a long rest, every wake-up costs many tokens, because the agent reads its whole conversation again. Set **Reachable** back to **Normal** when you no longer need it.

This works with Claude Code, Codex and Antigravity. Antigravity tells Nova which conversation it is only once the agent waits for its fastlanes; after that you can set it.

If a session that fastlanes wake is closed and not always reachable, Nova tells you once what waits for it. From that notification you can open the session, or choose to always open it. A new session in the same project can also take the fastlanes over, together with the events that waited.

---

## 6. Pages Nova watches in the background

> **Available since 1.0.0-alpha.23.**

Nova can keep a page open for a fastlane outside the tab bar, so you do not need a tab for it. At most 8 such pages are open at a time.

The eye in the toolbar counts them. Click it to see each page's state, the last value read and its memory and CPU use. Open a page's row to:

* **View** it, for example to sign in again. **Back to background** puts it away.
* **Reload** it.
* **Stop watching:** Nova closes the page, pauses the fastlanes that read there and tells the agent.

If Nova can no longer read a page, because you were signed out or the site was rebuilt, it says what is wrong and who is on it: Nova, your agent or you.

One fastlane can watch up to 12 sources for the same job, for example several marketplaces. You approve it once, and each source can be paused on its own.

---

## 7. Recipes: Nova decides without waking the agent

> **Available since 1.0.0-alpha.23.**

A recipe is a small script your agent writes once. Nova runs it for each event and decides, for example, "wake me only below this price". Some recipes do the whole job without an agent; you approve which tools they may use.

You find them in the explorer under **Fastlane recipes**: read them, see which fastlanes use them, compare two revisions and tidy up old ones.

---

## 8. Share a chat with your agent

> **Available since 1.0.0-alpha.23.**

When a fastlane watches a chat, you and the agent can take turns. Ask your agent to set it up so that:

* while you write there yourself, new messages do not wake the agent
* a word you choose wakes it anyway

To take over or hand back by hand, right-click the fastlane in the explorer and choose **Answer myself** or **Let the agent answer**.

---

## 9. Choose which notifications you get

> **Available since 1.0.0-alpha.23.**

Click the bell, then the gear. For each kind of fastlane message, and for each fastlane, you choose:

| Choice | What it does |
|---|---|
| **Show** | In the notification panel and as a Windows notification |
| **Center only** | Collected quietly in the panel |
| **Off** | Not at all. What waits for you and errors still show |

A fastlane's notification also says how it went on: agent woken, working on it, handled or not handled.

---

## Related Documentation

* [Explorer](explorer.md)
* [Agents panel](../agents/agents-panel.md)
* [Fastlanes (technical)](../../core-features/fastlanes/README.md)
* [Notes](notes.md)
* [Tools Overview](README.md)
* [Network Diagnostics & Discovery](network-and-diagnostics.md)
