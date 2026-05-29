# Setup Guide – AI Shopping Assistant Telegram Bot

This guide walks you through setting up the AI Shopping Assistant from scratch.

---

## Step 1: Create Your Telegram Bot

1. Open Telegram and search for **@BotFather**
2. Send the command `/newbot`
3. Follow the prompts:
   - Enter a display name (e.g., `My Shopping Assistant`)
   - Enter a username ending in `bot` (e.g., `myshoppingassistant_bot`)
4. BotFather gives you a **Bot Token** — save it (looks like `123456789:ABCdef...`)

---

## Step 2: Get Your Google Gemini API Key

1. Visit [Google AI Studio](https://aistudio.google.com/)
2. Sign in with your Google account
3. Click **Get API Key → Create API Key**
4. Copy and save your API key

---

## Step 3: Get Your Scraper API Key

1. Visit [scraperapi.com](https://www.scraperapi.com/)
2. Sign up for a free account (1,000 free API calls/month)
3. After login, go to your dashboard
4. Copy your **API Key** from the top of the page

---

## Step 4: Set Up n8n

### Option A: n8n Cloud (Easiest)
1. Visit [app.n8n.cloud](https://app.n8n.cloud/) and create a free account
2. You get a hosted n8n instance — no setup required

### Option B: Self-Hosted with Docker
```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```
Then open `http://localhost:5678` in your browser.

---

## Step 5: Import the Workflow

1. In n8n, go to **Workflows** (left sidebar)
2. Click **+ New** → **Import from file**
3. Upload `workflow/ai_shopping_assistant_workflow.json`
4. The workflow will open with all 5 nodes connected

---

## Step 6: Configure Credentials

### Telegram Credential
1. Click the **Telegram Trigger** node
2. Under **Credential**, click **Create New**
3. Enter your **Bot Token** from Step 1
4. Click **Save**
5. Repeat for the **Send a text message** node (use the same credential)

### Google Gemini Credential
1. Click the **Google Gemini Chat Model** node
2. Under **Credential**, click **Create New**
3. Enter your **Gemini API Key** from Step 2
4. Click **Save**

### Scraper API Key
1. Click the **HTTP Request** node
2. Under **Query Parameters**, find the `api_key` parameter
3. Replace the existing value with your **Scraper API Key** from Step 3
4. Click **Save**

---

## Step 7: Activate and Test

1. Click the **Activate** toggle (top right of the workflow editor)
2. Open Telegram and find your bot
3. Send: `/start` or `show me laptops under 50000`
4. The bot should respond within a few seconds

---

## Troubleshooting

| Issue | Solution |
|---|---|
| Bot not responding | Check that the workflow is **Active** in n8n |
| `401 Unauthorized` on Telegram | Verify your Bot Token is correct |
| Scraper API returns empty | Check your API key and remaining quota |
| Gemini errors | Verify your API key is valid and has quota remaining |
| Workflow import fails | Ensure you're using n8n version 1.x or higher |

---

## Updating the API Key Securely

Before pushing to GitHub, remove your real API keys:

In `ai_shopping_assistant_workflow.json`, find:
```json
{
  "name": "api_key",
  "value": "YOUR_ACTUAL_KEY_HERE"
}
```
Replace the value with `"YOUR_SCRAPER_API_KEY"` as a placeholder.

---

## Free Tier Limits

| Service | Free Limit |
|---|---|
| Scraper API | 1,000 API calls/month |
| Google Gemini | 15 RPM, 1 million tokens/day |
| n8n Cloud | 5 active workflows, 2,500 executions/month |
| Telegram Bot API | No limits for personal use |
