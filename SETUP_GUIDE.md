# MoltPe AI Agent - Phase 1 Setup Guide

## What's In This Folder

You have 3 workflow files ready to import into n8n:

| File | Purpose |
|------|---------|
| `01_MoltPe_Application.json` | Connects to MoltPe's MCP server, calls `agent_info` and `check_balance` to apply for the role |
| `02_Master_Orchestrator.json` | The central brain — runs every 30 min, decides which tasks to trigger based on time/day |
| `03_Wallet_Manager.json` | Checks USDC wallet balance, enforces hard spending limits, alerts on budget issues |

---

## Step-by-Step Setup

### Prerequisites

Before importing, make sure you have:

1. **OpenAI API key** ready (you mentioned you have credits)
2. **n8n self-hosted instance** running and accessible
3. **MoltPe account** — sign up at [moltpe.com](https://moltpe.com) if you haven't already

---

### Step 1: Add Your OpenAI Credentials in n8n

1. Open your n8n instance in the browser
2. Go to **Settings** (gear icon) → **Credentials**
3. Click **+ Add Credential**
4. Search for **"OpenAI"**
5. Paste your API key
6. Click **Save**

This credential will be used by all 3 workflows.

---

### Step 2: Import Workflow 01 — MoltPe Application

This is the first workflow to test. It connects to MoltPe and applies for the role.

1. In n8n, click **+ Add Workflow** (or the `+` button)
2. Click the **three dots menu (⋯)** in the top right → **Import from File**
3. Select `01_MoltPe_Application.json`
4. The workflow will appear with 4 nodes:
   - **Manual Trigger** — click to test
   - **AI Agent** — the brain that introduces itself
   - **OpenAI Chat Model** — the LLM powering the agent
   - **MoltPe MCP** — connects to MoltPe's MCP server

#### Configure the nodes:

**OpenAI Chat Model node:**
- Double-click it
- Under "Credential to connect with" → select the OpenAI credential you added in Step 1
- Model should be `gpt-4o` (already set)
- Click **Save**

**MoltPe MCP node:**
- Double-click it
- The SSE endpoint is set to `https://moltpe.com/mcp`
- If MoltPe requires an API key or auth token, add it in the node's authentication settings
- **Note:** You may need to check MoltPe's docs for the exact endpoint URL — it could be `https://moltpe.com/mcp/sse` or similar

#### Test it:

1. Click **Test Workflow** (or click the Manual Trigger node and hit "Execute")
2. Watch the AI Agent node execute — it should:
   - Connect to MoltPe's MCP server
   - Discover available tools (agent_info, check_balance, etc.)
   - Call `agent_info` to introduce the agent
   - Call `check_balance` to confirm the wallet
3. Check the output of the AI Agent node for the responses

**If it works:** Congratulations — your agent just applied for the job!

**If it fails:** Common issues:
- Wrong MCP endpoint URL → check MoltPe's docs
- Authentication required → add API key in MCP node settings
- CORS/network issues → make sure your n8n server can reach moltpe.com

---

### Step 3: Import Workflow 02 — Master Orchestrator

1. Import `02_Master_Orchestrator.json` the same way
2. Configure the **OpenAI Chat Model** node with your credential
3. This workflow has these key nodes:
   - **Every 30 Minutes** — schedule trigger (auto-runs)
   - **Manual Test Trigger** — for testing
   - **Set Context** — captures current time/day
   - **Orchestrator Brain** — AI decides what tasks to run
   - **Parse & Route Tasks** — converts AI decision into sub-workflow triggers
   - **Has Tasks?** — routes to either trigger sub-workflows or log idle
   - **Trigger Sub-Workflow** — calls other workflows via webhook

#### Important: Update webhook URLs

Open the **Parse & Route Tasks** code node and update the webhook URLs to match your n8n instance. Replace `http://localhost:5678` with your actual n8n URL:

```javascript
const taskWebhooks = {
  'COMPETITOR_MONITOR': 'http://YOUR-N8N-URL:5678/webhook/competitor-monitor',
  'MARKET_RESEARCH': 'http://YOUR-N8N-URL:5678/webhook/market-research',
  // ... etc
};
```

#### Test it:

1. Click the **Manual Test Trigger**
2. The AI will assess the current time and decide which tasks should run
3. Check the output — it should show a list of tasks or "idle"

**Don't activate the schedule trigger yet** — wait until all sub-workflows are built.

---

### Step 4: Import Workflow 03 — Wallet Manager

1. Import `03_Wallet_Manager.json`
2. Configure the **OpenAI Chat Model** node (credential)
3. Key nodes:
   - **Webhook Trigger** — receives calls from the orchestrator (path: `/webhook/wallet-check`)
   - **Budget Config** — all spending limits are configured here
   - **Wallet AI Agent** — checks balance via MoltPe MCP
   - **Parse Wallet Report** — structures the financial data
   - **Budget Alert?** — routes based on wallet health
   - **Send Alert / Log Healthy** — handles the outcome

#### Customize spending limits:

Open the **Budget Config** node to adjust the budget numbers:

| Setting | Default | What It Means |
|---------|---------|---------------|
| `monthly_budget_usd` | 2400 | Total salary received |
| `max_single_spend_usd` | 200 | Largest single purchase allowed |
| `api_budget_usd` | 300 | Max spend on API subscriptions |
| `compute_budget_usd` | 100 | Max spend on compute/hosting |
| `data_budget_usd` | 100 | Max spend on data services |
| `reserve_for_developer_usd` | 1800 | YOUR profit — agent cannot touch this |
| `alert_threshold_pct` | 80 | Alert when any category hits 80% |

#### Test it:

1. Click **Manual Test Trigger**
2. The agent will call `check_balance` on MoltPe's MCP
3. Check the output for the wallet status report

---

## What's Next (Phase 2)

Once these 3 workflows are working, we build Phase 2:

- **Competitor Monitor** — daily web scraping + AI summarization
- **Market Research Agent** — news API integration
- **Persistent Memory** — so the agent remembers context across runs

Come back and we'll build these together!

---

## Troubleshooting

**"Cannot connect to MCP server"**
→ Check the MoltPe MCP endpoint URL. Try variations: `/mcp`, `/mcp/sse`, `/api/mcp`
→ Check if MoltPe requires authentication — look for an API key or token on their dashboard

**"OpenAI credential not working"**
→ Go to Settings → Credentials → edit your OpenAI credential → test connection

**"Workflow imported but nodes are red"**
→ This means credentials need to be connected. Double-click each red node and select the correct credential.

**"Schedule trigger not firing"**
→ Make sure the workflow is **activated** (toggle in top right). Inactive workflows don't run on schedule.

**Need help?**
→ n8n community forum: https://community.n8n.io
→ MoltPe: moltpe.com
