# job-search-autopilot

Give this repo to your AI agent and it will set up an automated job search with you.

| Part | What it does | Runs on |
|---|---|---|
| Outreach | Finds recruiters, writes emails in a style you pick, sends a capped number a day | Your agent + Apollo MCP + Gmail |
| Applications | Opens job pages, fills in the forms, submits | [Muse](https://muse.ai), Meta's agent |

There is no code to run. The repo is a set of instructions that your agent follows.

## Start

```bash
git clone https://github.com/MinhazCodes-R/job-search-autopilot.git
```

Open the folder in your agent (Claude Code, or any agent that can read files and use MCP servers) and say:

```text
Read AGENTS.md and set me up.
```

## What you need

- A resume (PDF)
- A Gmail account
- An [Apollo.io](https://www.apollo.io) account. Free works to start; finding email addresses spends credits.
- A Muse account. At launch Meta listed it as rolling out in the **US**, so check that you can open it before counting on the applications half.

## Before you turn it on

- **Emails go out under your name.** The default is draft-only: you read each one and press send.
- **Cold email has rules.** Laws such as CAN-SPAM (US) and CASL (Canada) may apply, and too many unwanted messages can get your Gmail account limited. The defaults are deliberately small.
- **Some job sites ban automation.** Check the terms of any site you point Muse at. LinkedIn and Indeed are excluded by default.
- **Your data stays in `my/`**, which git ignores. Don't force-add it.
