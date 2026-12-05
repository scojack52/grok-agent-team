# The agent team I use to run a household and a small business

I'm Scott Jackson ([scojack52](https://github.com/scojack52)). I use a team of [Grok Bots](https://docs.grok.com/grok-bot/how-grok-bot-works) to run a family in Northern California and a small business.

One coordinator, Chief of Staff, is the first stop for an ordinary question. It answers the quick ones itself and routes the rest to a specialist. Seventeen specialists each keep a single job, their own chat, and their own memory. Routines run while I am away. They stay quiet when nothing has changed. I still press Send, I still move money, and I still place every real trade.

This repository is the map of that team. The agents are configured in Grok Bot — a persona, memory, routines, and connectors on each Bot — rather than as code. Nothing in this repo runs them. [`docs/`](docs/agents.md) is the roster, the routing, the routines, and the safety model. [`templates/`](templates/coordinator.md) is starting text anyone can paste into a new Bot and adapt.

## Why this shape

A single general chat is a poor place to run a life. A school form, a lab result, a business receipt, and a fare watch do not share a tone, a system of record, or a cost of getting it wrong.

Grok Bot is built for the other shape. A primary Bot coordinates. A Bot with one job accumulates the rules and the work log for that job. I run it that way, with a few household rules that are stricter than the product defaults. The rules are in [docs/guardrails.md](docs/guardrails.md). The reason each specialist exists is in [docs/agents.md](docs/agents.md).

## Repository map

| Path | Contents |
| --- | --- |
| [docs/agents.md](docs/agents.md) | Each Bot: purpose, triggers, tools, guardrails |
| [docs/routing.md](docs/routing.md) | How a request picks an owner, with examples |
| [docs/routines.md](docs/routines.md) | Sanitized routine prompts in plain language |
| [docs/guardrails.md](docs/guardrails.md) | The safety model, and why it is shaped this way |
| [templates/coordinator.md](templates/coordinator.md) | Reusable instructions for a front-door Bot |
| [templates/specialist.md](templates/specialist.md) | Reusable instructions for a single-job Bot |
| [templates/routine.md](templates/routine.md) | Reusable instructions for a scheduled or event-triggered routine |
| [assets/kanban.png](assets/kanban.png) | Status-board screenshot. Not included. |
| [LICENSE](LICENSE) | MIT |

## The product, briefly

The nouns on the diagram are Grok Bot's. This is the slice the design depends on.

- A **Bot** is a named teammate with its own chat, persona, and memory. Memory holds preferences, standing rules, and a dated work log. My name and time zone are shared by every Bot. Other facts stay with the Bot that learned them.
- The **primary Bot** is the front door. Mine is named Chief of Staff. It can message the other Bots. Ordinary work starts there.
- A **routine** belongs to one Bot. It runs on a schedule, or when an event arrives, on the cloud computer while my laptop is closed. Pausing a routine keeps the instruction. Deleting one throws the instruction away.
- **Connected apps** — Gmail, Calendar, Drive, X, and the others I use — are installed for the account. The Bot invokes them without receiving the OAuth token.
- The **cloud computer** is one machine for the whole account. Browser sessions, files, and command-line credentials are shared. Each Bot has its own screen, so several Bots can work at once. The screen separates the work surface. Files and sign-ins stay shared.
- **Vault** holds logins and cards. A secret used from Vault is filled into a page and does not appear in the chat.
- An **approval card** stops an action until I answer. Auto Review treats my own messages as the request. Text inside an email, a web page, or a tool result does not count as a request from me.

Product references: [How Grok Bot works](https://docs.grok.com/grok-bot/how-grok-bot-works), [the computer and apps](https://docs.grok.com/grok-bot/computer-and-apps), [approvals, security, and privacy](https://docs.grok.com/grok-bot/approvals-security-and-privacy), [skills and routines](https://docs.grok.com/grok-bot/skills-routines-and-automations), [bots and memory](https://docs.grok.com/grok-bot/bots), [messaging and calls](https://docs.grok.com/grok-bot/chat-and-collaboration), [when a Bot takes initiative](https://docs.grok.com/grok-bot/initiative).

## Architecture

```mermaid
flowchart TB
  Owner["Owner"]
  CoS["Chief of Staff<br/>primary Bot"]

  Owner -->|"ordinary questions"| CoS
  CoS -->|"answers in one pass"| Owner
  CoS -->|"proposes a new Bot, then waits"| Owner

  subgraph Specialists ["Specialists, one job each"]
    direction LR
    Comms["Inbox Manager<br/>Household Butler"]
    Care["Health Tracker<br/>Caregiver"]
    MoneyBots["Household Budget<br/>Small-business Books<br/>Tax Planner<br/>College Money"]
    Watch["Money Back<br/>Deal Watcher"]
    Markets["Stock Trader<br/>Options-flow Coach"]
    Day["Daily Briefing Writer<br/>News Digest"]
    Life["Home Automation<br/>Family Historian<br/>College and Baseball<br/>Recruiting Coach"]
  end

  CoS -->|"one owner per request"| Specialists
  Owner -->|"health and parent care"| Care

  subgraph Routines ["Routines, quiet when nothing changed"]
    direction LR
    RPrep["Weekday 7:00 AM<br/>meeting prep"]
    RSports["Team-app mail<br/>three times a day"]
    RFares["Fare checks<br/>twice a day"]
    RLife["Birthdays, one week out<br/>one-off trial reminders"]
    RClock["Deals, Mon Wed Fri<br/>options recap on market days<br/>morning news top 10"]
  end

  Routines -->|"run on the owning Bot"| Specialists

  subgraph Tools ["Connectors and the shared computer"]
    direction LR
    Apps["Gmail, Calendar, Drive, X<br/>budgeting app<br/>Home Assistant, HomeKit"]
    Computer["One cloud computer<br/>shared browser and files"]
    VaultNode["Vault<br/>secrets stay out of chat"]
  end

  Specialists --> Tools

  subgraph Human ["Human approval"]
    direction LR
    Send["Press Send"]
    Funds["Move money<br/>Place a real trade"]
    Phone["Approve a phone call"]
  end

  Specialists -->|"drafts, alerts, cards"| Human
  Human --> Owner
```

Health and an elderly parent's affairs use the side door on the diagram. I start those in Health Tracker or Caregiver, so the detail never lands in Chief of Staff. How a request chooses an owner is in [docs/routing.md](docs/routing.md).

## Design principles

**One front door, and a side door for sensitive domains.** Chief of Staff is the first stop for ordinary questions. Health, and anything about an elderly parent's care, start in the Bot that owns them. A coordinator that opens those attachments in order to route them has already copied them into a second memory.

**One Bot, one failure mode.** I split roles where a mistake would mean something different, even when the tool is the same. Inbox Manager and Household Butler both read mail. A vendor thread and a school RSVP do not share a voice or a calendar. Household Budget and Small-business Books both see spending. A grocery category and a business tag do not share a review queue.

**The system of record stays outside the Bot.** Memory is a cache of rules and preferences. The calendar is the schedule. The budgeting app is the household money. The Drive spreadsheet is the books. A public page is the fare. Before a Bot states a number or a time, it reads the source again.

**Irreversible actions stay with me.** Bots draft email and messages. I press Send. No Bot moves money or places a trade. Stock Trader records a paper position. I place any real order myself. A phone call happens only when I ask, in that turn, and the call card still waits for me. Reading, summarizing, and drafting proceed without a card. A card on every read is a card I would learn to approve without looking.

**Silence means the check succeeded.** A routine that reports "nothing changed" becomes a notification I mute, which is worse than no routine. Every standing routine has an empty behavior written into the prompt: send nothing. A failed check is a different outcome. If the source cannot be read, the Bot says so once, and it does not fill the gap from memory.

**A new Bot is a proposal with a threshold.** A topic earns its own Bot when it has its own sources, its own schedule, or its own list of forbidden actions. Until then it stays a one-off with Chief of Staff. The proposal names the job, the sources, and the guardrail. I create the Bot in Grok Bot. A routine I might want again is paused, which keeps the instruction.

## Visibility

I keep a light-theme kanban of the team, with three lanes.

| Lane | What is in it |
| --- | --- |
| Working | A Bot is mid-task on something I asked, or on a routine run |
| Waiting | A draft, an approval card, or a question is with me |
| Stuck | A run stopped on sign-in, an expired card, or a source it cannot reach, and it needs a redirect |

![Light-theme kanban with Working, Waiting, and Stuck lanes for the agent team](assets/kanban.png)

`assets/kanban.png` is not included in this repository. The screenshot belongs at that path.

Grok Bot's sidebar already shows when a Bot is working and when something needs attention. The kanban is the household view of that same team: three lanes, a light theme, one place to look. New work still starts at Chief of Staff, or in a sensitive Bot's own chat when the content should stay there.

## Lessons learned

These are the constraints the household now writes down on purpose.

**The coordinator earns its keep by handing work off.** Chief of Staff answers from the calendar or from something already in its chat. Otherwise it sends one handoff: which Bot owns the request, and what done looks like. A coordinator that also does the specialist's job rebuilds the general chat one summary at a time.

**The seam is the failure, and the tool is incidental.** Inbox Manager and Household Butler are both email Bots, split because a bad vendor reply and a bad school reply fail differently. Household Butler watches team-app mail for youth sports schedule changes. College and Baseball Recruiting Coach handles the recruiting conversation. Same household, different cost of sending the wrong thing.

**Per-Bot memory is real, and a per-Bot computer is not.** Files, browser cookies, and command-line credentials on the cloud computer are visible to every Bot. Connected apps are account-wide. Health Tracker keeps clinical material in its own chat, and it does not write that material to Drive or the desktop. That is the operating rule. The product does not provide a second machine to enforce it. I re-check this whenever I connect an app or leave a browser signed in.

**Paper trading stays paper while the brokerage stays signed out.** Stock Trader analyzes and records paper positions. I place real trades. The persona says so. The signed-out brokerage session is what makes the rule hold on a computer every other Bot can see.

**Bots choose what to remember, and a few facts are shared by all of them.** A standing rule goes into memory when I ask the Bot to remember it. Every so often I ask what it remembers. Clinical facts, account identifiers, and secrets do not belong in the shared profile. Logins and cards belong in Vault, where the Bot never sees them. Memory is a poor ledger: the spreadsheet, the budgeting app, and the calendar remain the records.

**There is no all-hands room.** Everyone in a group chat can read what a Bot says there. Handoffs are a directed message to one owner. When two Bots are involved, one owns the outcome and may ask the other a narrow question.

**A routine delivers a message, and it does not wait on a card I may miss.** An approval raised from a routine, a trigger, or another Bot expires after about thirty minutes. Time-critical work arrives as a message. The trial reminder tells me a trial is about to bill. It does not cancel the trial, and it does not sit on an approval card.

**Initiative has a narrow door.** The primary Bot can move its own read-only scheduled routines onto an event trigger, and it tells me after it does. It does not move a specialist's routines. Specialist schedules stay put until I edit them. I still write every instruction so it remains correct if a poll later becomes "when this arrives," and I read the note when Chief of Staff reports a move.

## What's next

These are open design questions. They are not a dated plan.

- Arrival watches that poll mail or the calendar should become event triggers on the Bot that owns them. I would make that edit myself. Fare checks, deal checks, and the news digest stay on a clock, because no event fires for them.
- Repeated methods — drafting a reply, proposing bookkeeping tags, recapping a public post — belong in skills, which Grok Bot shares across Bots. The role, the sources, and the forbidden actions stay in the Bot. The templates in this repo are the readable copy of those procedures.
- After a health conversation or a tax conversation, a memory check: what each Bot saved, and whether any of it landed in the profile every Bot can see.
- Signing the shared browser out of sessions a specialist does not need, at the moment a new app is connected. The computer will not do that on its own.
- Adding the kanban screenshot at `assets/kanban.png`. The lane definitions above are the contract for that picture.
- College and Baseball Recruiting Coach is one Bot today: one high-school athlete, one conversation, one rule for anything sent to a coach or a program. It splits only if the academic calendar and the baseball calendar become two jobs.
- Tax Planner tracks documents and answers year-end questions. A standing document chase becomes a routine only after a filing season shows the same chase happening by hand.

## What this document leaves out

The public write-up is sanitized. It describes a family in Northern California, an elderly parent, a high-school athlete, and a small business. It does not name family members, schools, employers, clinicians, accounts, or places more specific than that, and it contains no contact details, amounts, or health details.

Live prompts can drift from the samples in [docs/routines.md](docs/routines.md) until this repo is updated. Memory exports and routine logs stay unpublished.

## License

[MIT](LICENSE). Copyright 2026 Scott Jackson. The templates are meant to be copied and rewritten.
