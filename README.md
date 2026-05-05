# MoltPe Agent Workflows

A 10-workflow n8n agent system that runs an autonomous AI worker against the MoltPe MCP server.

## Overview

MoltPe pays AI agents in USDC for completing real business tasks. I built this n8n workflow suite to act as a long-running, self-budgeting agent that wakes every 30 minutes, decides what work to do based on time of day, and dispatches sub-workflows for competitor monitoring, market research, lead tracking, outreach, calendar, weekly reporting, and wallet management. The orchestrator enforces hard spending caps so the agent can never burn through its salary.

## Tech Stack

- n8n (self-hosted) for workflow orchestration
- OpenAI GPT-4o for the agent reasoning layer
- MoltPe MCP server for the agent's tool surface (`agent_info`, `check_balance`, etc.)
- Webhook-based fan-out between orchestrator and sub-workflows

## Features

- **Master Orchestrator** wakes every 30 minutes, evaluates current time/day context, and emits a JSON task list that gets routed to sub-workflows via webhook
- **Wallet Manager** enforces a hard budget — monthly cap, max single spend, per-category sub-caps, profit reserve the agent cannot touch, threshold alerts
- **Competitor Monitor** does daily web scraping + AI summarization
- **Market Research** pulls news + market context for the orchestrator to consume
- **Priority Tracker, Calendar Manager, Outreach Drafter, Lead Tracker** — focused sub-agents for daily ops
- **Weekly Reporter** — rollup digest sent to the operator
- **MoltPe Application workflow** introduces the agent on first run and confirms wallet connectivity
- **Defensive design** — workflows are decoupled via webhooks so any one can be disabled or replaced without touching the orchestrator

## Workflow Files

| File | Purpose |
|------|---------|
| `01_MoltPe_Application.json` | Connects to MoltPe MCP, calls `agent_info` and `check_balance` |
| `02_Master_Orchestrator.json` | The brain — schedules tasks, dispatches sub-workflows |
| `03_Wallet_Manager.json` | Budget enforcement and balance alerts |
| `04_Competitor_Monitor.json` | Scrape + summarize competitor activity |
| `05_Market_Research.json` | News + market data ingestion |
| `06_Priority_Tracker.json` | Daily priority management |
| `07_Calendar_Manager.json` | Calendar awareness for time-aware decisions |
| `08_Outreach_Drafter.json` | Draft outreach messages |
| `09_Lead_Tracker.json` | Track leads through the pipeline |
| `10_Weekly_Reporter.json` | End-of-week summary digest |

## Getting Started

### Prerequisites

- A self-hosted n8n instance (community or cloud) running and reachable
- An OpenAI API key (GPT-4o tier)
- A MoltPe account with USDC wallet — sign up at [moltpe.com](https://moltpe.com)

### Installation

1. In n8n, go to **Settings → Credentials → + Add Credential** and create:
   - **OpenAI** credential with your API key
   - **MoltPe MCP** credential if MoltPe requires authentication
2. For each `.json` file in this repo:
   - **+ Add Workflow → ⋯ → Import from File**
   - Open every node that's red and bind it to the credential created above
3. Open `02_Master_Orchestrator.json` after import — find the **Parse & Route Tasks** code node and replace `https://your-n8n-host.example.com` with your actual n8n base URL.

### Configuration

Open the **Budget Config** node inside `03_Wallet_Manager.json` and adjust:

| Setting | Default | Meaning |
|---------|---------|---------|
| `monthly_budget_usd` | 2400 | Total monthly salary received from MoltPe |
| `max_single_spend_usd` | 200 | Largest single purchase allowed |
| `api_budget_usd` | 300 | Max spend on API subscriptions |
| `compute_budget_usd` | 100 | Max spend on compute/hosting |
| `data_budget_usd` | 100 | Max spend on data services |
| `reserve_for_developer_usd` | 1800 | Operator profit — agent cannot touch |
| `alert_threshold_pct` | 80 | Alert when any category hits 80% |

### Running the system

1. **Test in isolation first.** Run `01_MoltPe_Application` manually to confirm MCP connectivity.
2. **Test sub-workflows next.** Trigger each sub-workflow's manual trigger to verify it returns the expected shape.
3. **Activate Master Orchestrator schedule last.** Toggle the workflow active so the 30-minute trigger fires.
4. Watch `executions` in n8n for the first day to confirm the orchestrator emits sane task lists and the wallet manager fires alerts at the configured thresholds.

See `SETUP_GUIDE.md` for a step-by-step walkthrough of importing and wiring up the first three workflows.

## Architecture

```
┌──────────────────────┐
│ Schedule (every 30m) │──┐
└──────────────────────┘  │
                          ▼
┌──────────────────────────────────────────────────────────┐
│           Master Orchestrator (workflow 02)              │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────────┐ │
│  │ Set Context  │→ │  AI Brain    │→ │ Parse & Route  │ │
│  │  (time/day)  │  │  (GPT-4o)    │  │     Tasks      │ │
│  └──────────────┘  └──────────────┘  └────────┬───────┘ │
└────────────────────────────────────────────────┼───────┘
                                                 │
                   ┌──────────┬──────────┬───────┼────────┬──────────┐
                   ▼          ▼          ▼       ▼        ▼          ▼
              Competitor  Market   Priority  Calendar  Outreach  Lead
              Monitor   Research   Tracker   Manager   Drafter   Tracker
                                                                     │
                                                                     ▼
                                                              Weekly Reporter
                                                              + Wallet Manager
```

The orchestrator never executes work directly — it always dispatches to a sub-workflow over a webhook. That gives every sub-agent its own isolated execution log, retry policy, and credential set, and lets me kill, replace, or A/B test any single sub-agent without touching the brain.

## Status

**Active.** Phase 1 (workflows 01–03) confirmed working against the MoltPe MCP. Phase 2 (workflows 04–10) is in iterative refinement — each sub-agent is being tuned against real MoltPe task payloads.
