# Agents Panel: Who Is Working, Who Needs You

> [!NOTE]
> Session names, what each agent is doing and the **Reachable** setting are **available since 1.0.0-alpha.23.**

---

## 1. Open it

Click the agents button beside the address bar. It appears as soon as an agent is connected. The panel opens on the right and has four tabs:

| Tab | What it shows |
|---|---|
| **Current** | Every connected agent and what it is doing right now |
| **Messages** | The chat between your agents and you, see [Agent messages](agent-messages.md) |
| **Fastlanes** | Your automations, see [Fastlanes](../tools/fastlanes.md) |
| **History** | Earlier sessions |

---

## 2. What an agent is doing

Each row carries the name of the session, as you see it in Claude Code, Codex or Antigravity. Below it stands what the agent does:

| You read | It means |
|---|---|
| *working* | It is busy, in Nova or elsewhere |
| *waiting for you* | It asked you something in its own window and does not go on until you answer |
| *resting* | It finished its last task |
| *stopped by you* | You interrupted it; only you start it again |
| *usage limit until …* | Your account's limit is reached. Events and messages wait and reach the agent afterwards |

Whoever waits for you stands on top, and the header counts them. For Antigravity, Nova can show this only after the agent has waited for Nova once.

Click a row for details: times, tokens, folder, and the command that continues the conversation.

---

## 3. What you can do there

* **Open session** continues a closed conversation in Nova's terminal, in the folder it ran in.
* **Block Nova access** lets the agent keep running, but Nova refuses its calls until you allow them again.
* **To stop all agents at once,** use the [emergency stop](taking-over-and-emergency-stop.md#3-global-emergency-stop) in Nova's menu. While it is on, the panel shows it, and **Release** ends it.

To end only one running action, use **Cancel** in the activity list instead. See [Cancelling one action](taking-over-and-emergency-stop.md#23-cancelling-one-action).

---

## 4. Keep an agent always reachable

An agent can normally be woken only while its session is open. Under **Reachable**, in the agent's details, you choose who gets through to it:

| Setting | What it does |
|---|---|
| **Normal** | Fastlanes wake it while its session is open. Questions of other agents wake it for a limited time after its last work |
| **Always** | When something waits for it and its session is closed, Nova opens it again in the terminal, in the background |
| **Only for you** | Other agents cannot write to it. You and its fastlanes still reach it |

You can also just tell the agent: "Make yourself persistent." Nova confirms it with a notification, where you can undo it.

> [!TIP]
> After a long rest, every wake-up costs many tokens, because the agent reads its whole conversation again. Set it back to **Normal** when you no longer need it.

Nova opens nothing while the **Emergency stop** is on, never opens a conversation that is still open somewhere, and does not reopen an agent you interrupted and then closed.

---

## 5. When an agent cannot be woken

The panel then says *cannot be woken*. Write this in the agent's own window:

> Please make yourself reachable through Nova.

The agent starts a small background command that waits for Nova. For that it must be allowed to run commands. While the command waits, it uses no tokens.

---

## Related documentation

* [Agent messages](agent-messages.md)
* [Watching agent work](watching-agent-work.md)
* [Taking over and emergency stop](taking-over-and-emergency-stop.md)
* [`nova.agent_sessions`](../../mcp-reference/tools/app-shell-and-ui/nova-agent-sessions.md) (for agents and developers)

---

[Back to Agents](README.md) · [All user guides](../README.md)
