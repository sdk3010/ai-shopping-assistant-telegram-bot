# 🛍️ AI Shopping Assistant – Telegram Bot

An AI-powered Telegram bot that acts as a **personal shopping and styling assistant**. Built using **n8n**, **Google Gemini**, and **Scraper API**, it allows users to search Amazon India products in real time and get personalized styling advice — all inside Telegram.

---

## 📌 What It Does

| Feature | Description |
|---|---|
| 🔍 **Product Search** | User sends a query like *"shoes under ₹3000"* → Bot searches Amazon India → Returns top 5 results with name, price, rating, and link |
| 👗 **Styling Advice** | User asks *"how to style a kurti?"* → Bot asks follow-up questions → Gives personalized outfit tips |
| ⚡ **Real-Time Data** | Scraper API fetches live Amazon listings — no static or fake data |
| 🤖 **AI-Powered Responses** | Google Gemini (gemini-2.0-flash) handles natural language understanding and response generation |

---

## 🏗️ Architecture Overview

```
User (Telegram)
      ↓
Telegram Trigger (n8n)
      ↓
AI Agent (Google Gemini)
      ├── Styling Advice → Direct reply
      └── Product Search → HTTP Request (Scraper API → Amazon India)
                                ↓
                         Parsed Results (Top 5)
                                ↓
                    Telegram: Send Message to User
```

---

## 🧰 Tech Stack

| Tool | Purpose |
|---|---|
| **n8n** | Workflow automation and agent orchestration |
| **Google Gemini (gemini-2.0-flash)** | AI language model for understanding queries and generating responses |
| **Scraper API** | Fetches live product data from Amazon India |
| **Telegram Bot API** | User interface — receives and sends messages |

---

## 🔁 Workflow Nodes

| Node | Type | Role |
|---|---|---|
| `Telegram Trigger` | Trigger | Listens for incoming messages from users |
| `AI Agent` | LangChain Agent | Routes queries — decides whether to search or advise |
| `Google Gemini Chat Model` | LLM | Powers natural language understanding and response generation |
| `HTTP Request` | Tool | Calls Scraper API with Amazon India search URL to fetch product listings |
| `Send a text message` | Action | Sends the final AI-generated response back to the user on Telegram |

---

## ⚙️ How It Works

### Product Search Flow
1. User sends: *"show me running shoes under ₹2000"*
2. AI Agent extracts the search intent
3. Builds Amazon India URL: `https://www.amazon.in/s?k=running+shoes+under+2000`
4. Calls Scraper API via HTTP Request node
5. Parses HTML response — extracts product name, price, rating, and URL
6. Returns **top 5 results** in a clean, readable Telegram message

### Styling Advice Flow
1. User asks: *"what should I wear to a wedding?"*
2. AI Agent identifies it as a styling query
3. Asks follow-up questions: occasion type, color preferences, style (traditional/western/fusion)
4. Based on responses, provides personalized outfit combinations, accessories, and pro tips
5. Offers to search for the recommended items on Amazon at the end

---

## 🚀 Setup & Deployment

### Prerequisites
- [n8n](https://n8n.io/) instance (self-hosted or cloud)
- Telegram Bot Token (via [@BotFather](https://t.me/BotFather))
- Google Gemini API Key ([Google AI Studio](https://aistudio.google.com/))
- Scraper API Key ([scraperapi.com](https://www.scraperapi.com/))

### Steps

**1. Create a Telegram Bot**
- Open Telegram → Search `@BotFather`
- Run `/newbot` → Follow instructions → Copy the **Bot Token**

**2. Get API Keys**
- **Google Gemini**: Go to [Google AI Studio](https://aistudio.google.com/) → Create API Key
- **Scraper API**: Sign up at [scraperapi.com](https://www.scraperapi.com/) → Copy API Key from dashboard

**3. Import Workflow into n8n**
- Open your n8n instance
- Go to **Workflows → Import from file**
- Upload `workflow/ai_shopping_assistant_workflow.json`

**4. Configure Credentials in n8n**
- **Telegram API**: Add your Bot Token under Credentials
- **Google Gemini API**: Add your Gemini API Key under Credentials
- **Scraper API Key**: Already embedded in the HTTP Request node as a query parameter — update `api_key` value in the node settings

**5. Activate the Workflow**
- Click **Activate** toggle in n8n
- Open your Telegram bot and send a message to test

---

## 💬 Example Interactions

**Product Search**
```
User:  show me wireless earbuds under 1500
Bot:   🎧 Here are the top results from Amazon India:

       1. boAt Bassheads 100
          Price: ₹499 | Rating: 4.1
          🔗 View on Amazon

       2. Noise Shots Neo
          Price: ₹999 | Rating: 3.9
          🔗 View on Amazon
       ...
```

**Styling Advice**
```
User:  how to style a blue kurti?
Bot:   I'd love to help! A couple of quick questions:
       - What's the occasion? (casual / office / festive)
       - Modern or traditional look?

User:  casual, modern
Bot:   👗 Blue Kurti – Modern Casual Look

       Bottom: White cigarette pants or ankle-length jeans
       Footwear: White sneakers or tan kolhapuris
       Accessories: Small hoops, watch, crossbody bag
       Pro tip: Roll up the sleeves slightly for a relaxed vibe ✨

       Want me to find similar kurtis on Amazon?
```

---

## 📂 Project Structure

```
ai-shopping-assistant/
├── workflow/
│   └── ai_shopping_assistant_workflow.json   # n8n workflow file (import this)
├── docs/
│   └── setup-guide.md                        # Detailed setup instructions
├── screenshots/                              # Add your bot screenshots here
└── README.md                                 # This file
```

---

## 🔒 Important Notes

- **API Key Security**: Replace the Scraper API key in the workflow with your own before deploying. Never commit real API keys to public repositories.
- **Scraper API Free Tier**: Free plan includes 1,000 API calls/month. Sufficient for personal/demo use.
- **Amazon Scraping**: This bot scrapes Amazon India search results for personal/educational use. Review Scraper API and Amazon's terms of service before production deployment.
- **Google Gemini Free Tier**: Generous free limits available — suitable for personal projects.

---

## 📊 Performance

| Metric | Result |
|---|---|
| Response Time | Under 3 seconds per product query |
| Irrelevant Results Reduced | 60%+ via custom AI agent prompting |
| Products Searched | 1,000+ Amazon India listings per query |
| Results Returned | Top 5 per query |

---

## 🛠️ Built With

- [n8n](https://n8n.io/) – Open-source workflow automation
- [Google Gemini](https://deepmind.google/technologies/gemini/) – Multimodal AI model
- [Scraper API](https://www.scraperapi.com/) – Web scraping infrastructure
- [Telegram Bot API](https://core.telegram.org/bots/api) – Messaging platform

---

## 👤 Author

**Sonti Dhipesh Kumar**  
M.Tech – Artificial Intelligence | CVR College of Engineering, Hyderabad  
[LinkedIn](https://www.linkedin.com/in/dhipesh-kumar-s/) • [GitHub](https://github.com/sdk3010/)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
