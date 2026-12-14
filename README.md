# Monitor – AI agent control app

**English** · [Polski](README.pl.md)

Monitor is the control room we use at **Code-Made** to run a network of AI agents. The agents look after our servers, client systems, sales, marketing, demo apps and QA. Two people (Jakub and Patryk) see every agent on one map. They talk to the agents in a chat and approve every change with a single click.

![Agent map](screenshots/02-mapa-agentow.png)

> All screenshots and the video use **made-up data**: fictional clients, hosts, tickets and leads. The UI is in Polish because the team is Polish.

▶ **[Watch the 44-second video](media/monitor-reel.mp4)**

[![Video](media/poster.png)](media/monitor-reel.mp4)

## What it does

| | |
|---|---|
| **Agent map** | A live graph: the main Agent at the centre, departments around it (Servers, Support, Sales, Social media, Demos, QA), and clients with an agent for each of their systems. A dashed line means one agent has delegated work to another. |
| **Health checks without AI** | A collector runs every minute and checks servers, Docker containers, services, cron jobs, websites, SSL certificates and client VPSs over SSH. These checks use no AI. Any check can be handed to the agent that owns it. |
| **Chat with any agent** | Agents run on the Claude Agent SDK with real tools: terminal, files, SSH, web, data sets and skills. Each conversation shows every tool call, cost and token count, plus a *chat map* of delegations. |
| **Approval cards** | Reading needs no approval. Every change shows up as a card: *what it will do* (written by the agent), *risk* (scored by Monitor) and the command, collapsed. Modes: Ask (default), Auto (low and medium risk) and Auto: everything. Critical actions always ask. |
| **Quests** | Agents assign tasks to **humans**, such as "call back the hot lead" or "publish 2 reels this week", with a priority, deadline and progress. A rejected quest teaches the agent not to raise it again for 14 days. → [docs/quests.md](docs/quests.md) |
| **Agent teams** | One click turns a conversation into a team: Lead + Builder + Reviewer. Each member runs on a different Claude account, they message each other directly, and the lead gets a copy of every message. |
| **Skills** | Each agent gets only the skills it needs: QA in a real browser, UI review, post-deploy canary, reels, copywriting, Word forms and more. → [docs/skills.md](docs/skills.md) |
| **Integrations** | Meta Graph, Google Ads, Microsoft Graph and Azure, Fireflies, Clarity, SMSAPI, ElevenLabs, TikTok, GitHub, Mobbin (MCP), SSH and a local LLM. → [docs/integrations.md](docs/integrations.md) |
| **Accounts and models** | Agents work across 3 Claude accounts. When one hits its limit, the same conversation resumes on the next free account. You can pick the model (Haiku, Sonnet, Opus or a local Qwen) and the reasoning effort for each agent. |
| **Security** | Sign-in with Microsoft (Entra ID SSO, OAuth 2.0 with MFA). On top of that, Monitor has a second password, using scrypt, rate limiting, idle lock and an access log. Agents can never read secrets or dump environment variables. Our agents run on **Claude subscription accounts, not LLM API keys**. If someone ever broke in, they couldn't burn a huge number of tokens on our bill, because the accounts have fixed limits. **Client** API keys go through a **LiteLLM** proxy that sets budgets and rate limits, so client keys are never exposed and their spending is capped. More on servers, SSH keys, databases and secrets: [docs/environment.md](docs/environment.md). |
| **Mobile and PWA** | Monitor installs as a desktop app and has a phone layout with bottom navigation. |

## Screenshots

| | |
|---|---|
| ![Dashboard](screenshots/01-pulpit.png) Dashboard: checks, map and pending approvals | ![Chat](screenshots/03-czat-z-agentem.png) Chat window opened from the map |
| ![Approval](screenshots/04-rozmowa-karta-zgody.png) Diagnosis and an approval card | ![Team](screenshots/05-zespol-agentow.png) A team of agents |
| ![Quests](screenshots/06-questy.png) Quests for humans | ![Approvals](screenshots/07-zgody.png) All pending approvals |
| ![Models](screenshots/08-modele-i-moc.png) Model and effort per agent | ![Notifications](screenshots/09-powiadomienia.png) Notifications and daily brief |
| ![Phone](screenshots/10-telefon-pulpit.png) Phone: dashboard | ![Phone chat](screenshots/11-telefon-czat.png) Phone: chat and approval |

## Architecture

![Architecture](diagrams/architektura-en.png)

Editable versions of both diagrams for **Obsidian** (JSON Canvas) are in [`canvas/`](canvas/).

## Ticket flow (example)

How a client's bug report becomes a tested, approved fix. Agents do the work, a human makes every decision.

![Ticket flow](diagrams/przeplyw-zgloszenia-en.png)

**Stack:** Python (Flask), MySQL, vanilla JS + SVG, Claude Agent SDK, systemd, Docker, nginx and Playwright (tests and recordings).

## Built with AI

Monitor was built **together with AI (Claude Code)**: the backend, UI, executor, permission rules, tests, the skills the agents use, and even this repository. The screenshots, the Obsidian diagrams and the video with captions were generated by an agent from fake data. We set the direction, made the decisions and approved every change. That is the same way Monitor itself works.

---

This repository is a **showcase**. The source code is private because it runs production systems. Want something like this for your company? → [codemade.pl](https://codemade.pl)
