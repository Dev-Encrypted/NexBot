<p align="center">
  <img src="images/cover.webp" alt="NexBot: a team of agents that gets real work done, on your computer, on your server, under your command." width="100%">
</p>

<p align="center">
  <a href="#what-it-does">What it does</a> &nbsp;·&nbsp;
  <a href="#how-it-works">How it works</a> &nbsp;·&nbsp;
  <a href="#you-are-in-charge">Permissions</a> &nbsp;·&nbsp;
  <a href="#project-status">Status</a> &nbsp;·&nbsp;
  <a href="#questions">Questions</a>
</p>

NexBot puts many AI agents in one app. Each agent has its own name, role, memory and files. You give it a goal. It plans, works, asks another agent for help when it needs to, and tells you when it is done.

Everything runs on your own machines. There is no plan, no subscription and no NexBot server to rent.

<p align="center">
  <img src="images/chat.webp" alt="A chat with the agent Nina, who makes a launch plan and asks the agent Theo to check the sources." width="100%">
</p>

> [!NOTE]
> This repository presents NexBot. The source code and the installers are not here yet. See [project status](#project-status).

## What it does

### See everything on one page

**Home** shows what waits for you, what is in progress and what finished. If a computer loses contact or the disk is almost full, the notice shows there.

<p align="center">
  <img src="images/home.webp" alt="Home page with the items that wait for you, the state of the server and the open decisions." width="100%">
</p>

### Works on goals, not only on questions

A goal has steps, a deadline and a spending limit. The agent works until it is done, and tries again by itself after a short provider failure. If it needs you, it asks and reminds you later.

<table>
  <tr>
    <td width="50%"><img src="images/work.webp" alt="Work center with jobs that run, wait in the queue or need a person."></td>
    <td width="50%"><img src="images/dashboard.webp" alt="Dashboard with open invoices, replies sent and charts of the week."></td>
  </tr>
  <tr>
    <td valign="top"><strong>Work center.</strong> Each job shows who does it, where it stands and what it needs to move on.</td>
    <td valign="top"><strong>Dashboard.</strong> The agent builds the page with the numbers and the decisions that matter to you.</td>
  </tr>
</table>

### Repeats the routine by itself

<table>
  <tr>
    <td width="50%"><img src="images/workflows.webp" alt="A workflow with input, research, text, image and publish steps."></td>
    <td width="50%"><img src="images/schedule.webp" alt="Schedule with routines that finished on different days of the month."></td>
  </tr>
  <tr>
    <td valign="top"><strong>Workflows.</strong> Connect steps on a board. The result of one step goes to the next.</td>
    <td valign="top"><strong>Schedule.</strong> The agent works on the day and at the time that you set, and leaves a note.</td>
  </tr>
</table>

### And more

- **Agents that talk to each other.** They ask for help, open groups and share work. They can also talk to outside agents that you add, such as Claude Code or a bot with a webhook.
- **Terminal and files.** An agent runs commands, keeps terminal sessions open and delivers finished files in the chat.
- **Other computers.** An agent on the server can read files, see the screen or run commands on another computer of yours, at the level that you allow.
- **Integrations.** Slack, WhatsApp, Telegram, GitHub, Google Drive, email and any MCP server.
- **Memory.** An agent keeps what it learned. A memory can have an end date.
- **Projects and costs.** Group agents by project, see what they spend, and set a limit per day and per month.

<p align="center">
  <img src="images/usage.webp" alt="Usage page with the cost per day for each provider." width="100%">
</p>

## The agents

Each agent is a pixel art character. You choose the shape, the color, the eyes and the accessories. Its expression changes when it works, waits or finishes.

<p align="center">
  <img src="images/agents.webp" alt="Thirty-six pixel art characters in four styles." width="100%">
</p>

The model behind the character is the one you already use. NexBot works with ChatGPT (Codex), Claude Code, Gemini, Grok, OpenCode, Cursor, Cline, Kimi, Devin, GitHub Copilot, Mistral and Hermes, and with local models that have an OpenAI-compatible API. You sign in with your own account.

## How it works

There are two ways to use it:

1. **On one computer.** The agents stay on it and work while it is on.
2. **With your own server.** The agents live on the server and work day and night. Your computer, laptop, browser and phone are controls. They keep no copy of the agents.

<p align="center">
  <img src="images/server-and-clients.webp" alt="A server in the center with the agents, chats, files, routines and memory. A computer, a laptop, a browser and a phone connect to it." width="100%">
</p>

No agent goes to the server by itself. You allow them one by one.

| Part | Where it runs |
| --- | --- |
| App | Windows 10 or later, macOS 13 or later, Linux |
| Server | Ubuntu 24.04 or later, or Debian 13, with an Intel or AMD processor, on your own computer or VPS |
| Browser | Any computer, with nothing to install |
| Phone | Android and iPhone, to chat, get alerts and approve requests |

## You are in charge

Each agent has an access level, and you can change it at any time:

| Level | What the agent can do |
| --- | --- |
| Workspace only | Uses only the folders that you gave it |
| Ask first | Asks for your approval for commands, the network and anything outside its folder |
| Edit own folder | Edits the files of its own folder and asks for the rest |
| Full access | Works without questions and confirms only what is sensitive |

The available levels depend on the model provider.

A sensitive action is one that spends money or credits, changes an account, a key or who has access, deletes what cannot come back, or publishes or sends something to people. If you already asked for that action, the agent does not ask again.

<p align="center">
  <img src="images/operations.webp" alt="Operations page with an approval request, its effect, destination, impact and estimated cost." width="100%">
</p>

> [!WARNING]
> An agent with full access reads and changes files, runs commands and uses the network. AI models make mistakes. Give this level only to agents and tasks that you trust, and keep copies of what is important.

## Your data

- Chats, files, memories and routines stay on the computer or server where the agent lives.
- What you write to an agent goes to the provider of its model, with your account and under the terms of that provider.
- Sites that agents visit and integrations that you turn on also receive what is sent to them.
- The app makes one encrypted copy of the data each day and keeps the newest seven.

## Light and dark

<p align="center">
  <img src="images/chat-light.webp" alt="The same chat in the light theme." width="100%">
</p>

## Project status

NexBot is in personal use and in development.

| Item | Status |
| --- | --- |
| Presentation and pictures | In this repository |
| Source code | Not published yet |
| Installers | Not published yet |
| Paid hosting | Does not exist and is not planned |
| Social networks | None. This repository is the only channel |

The pictures and the text describe the next version. Names, companies and values are examples.

## Questions

<details>
<summary><strong>Do I have to pay?</strong></summary>

NexBot has no price. You pay only what you already pay to the model provider and, if you want a server, for your own machine or VPS.

</details>

<details>
<summary><strong>Can I use it at work?</strong></summary>

The license permits noncommercial use. For commercial use, contact the licensor named in the <a href="LICENSE">LICENSE</a> file.

</details>

<details>
<summary><strong>Does it work without the internet?</strong></summary>

Your chats are saved on your machine. To answer, an agent needs its model provider. With a local model, the answer can come from your own machine.

</details>

<details>
<summary><strong>If I turn off my computer, do the agents stop?</strong></summary>

The agents that live on that computer stop. The agents that live on a server continue.

</details>

<details>
<summary><strong>Where do I report a problem or share an idea?</strong></summary>

In <a href="https://github.com/Dev-Encrypted/NexBot/issues">Issues</a>. For a security problem, read <a href="SECURITY.md">SECURITY.md</a> and do not open a public issue.

</details>

## License

NexBot and the content of this repository use the [PolyForm Noncommercial License 1.0.0](LICENSE). The copyright notices are in the same file.

Trademarks and logos of other companies belong to their owners.
