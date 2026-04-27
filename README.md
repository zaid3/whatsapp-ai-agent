# 📱 WhatsApp AI Agent

> **An open-source AI agent that turns WhatsApp messages into structured business data — powered by Claude AI**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Built with Claude](https://img.shields.io/badge/AI-Claude%20by%20Anthropic-blue)](https://anthropic.com)
[![Part of LocalPulse](https://img.shields.io/badge/Part%20of-LocalPulse%20AI-orange)](https://github.com/zaid3/local-ai-commerce)

---

## 🤔 Why I Built This

I kept running into the same problem. Small business owners — the kind who run corner shops, market stalls, local restaurants — they're not going to log into a dashboard to post their daily offers. It's just not how they work. But almost all of them are already on WhatsApp, using it every single day.

So I thought: what if posting a business offer was as simple as sending a WhatsApp message to a friend?

That's what this project solves. A shop owner sends a casual message like *"got mangoes today £1 for 6, come before 5, Green Lane N13"* — and the agent handles everything else. It extracts the offer, the location, the expiry time, and sends it to the platform. No forms. No apps. No technical knowledge needed.

---

## 🔄 How It Works

```
Business Owner sends WhatsApp message
              ↓
Evolution API receives the webhook
              ↓
n8n workflow triggers the agent
              ↓
Claude AI parses natural language
              ↓
Structured offer data saved to Supabase
              ↓
Offer appears live on LocalPulse map
```

---

## ✨ What the Agent Can Do

- 📨 **Receive** any natural language WhatsApp message
- 🧠 **Understand** unstructured text — no fixed format required from the sender
- 📍 **Extract** offer title, description, price, address, and expiry time
- 🗺️ **Geocode** addresses into precise GPS coordinates automatically
- ✅ **Validate** offers before saving — catches incomplete or spam messages
- 📊 **Categorise** offers by type (food, retail, services, etc.)
- 🔔 **Confirm** back to the business owner via WhatsApp reply
- 🔁 **Handle** offer updates and deletions via follow-up messages

---

## 🧠 The Claude AI Prompt Design

The core of this agent is how it prompts Claude. I spent a lot of time on this. The goal was to handle the messiest, most informal language possible — because that's what real business owners actually send.

The agent uses a structured extraction prompt with confidence scoring:

```javascript
const systemPrompt = `
You are a business offer extraction agent. 
Your job is to extract structured offer data from informal WhatsApp messages sent by small business owners.

Extract the following fields:
- title: short offer name (max 60 chars)
- description: full offer details
- price_offer: any price or discount mentioned
- address: the business location
- expires_at: when the offer ends (ISO format, assume today if "today")
- category: one of [food, retail, services, health, beauty, other]
- confidence: 0.0 to 1.0 — how confident you are in the extraction

If a field cannot be determined, set it to null.
If confidence is below 0.6, flag the message for human review.
Return only valid JSON. No explanation.
`;
```

---

## 📋 Example Extractions

**Input message:**
```
hey fresh strawberries picked this morning 
£2 a punnet only 20 left 
im on the high street nr the post office 
gone by 2pm today
```

**Agent output:**
```json
{
  "title": "Fresh Strawberries — This Morning's Pick",
  "description": "Fresh strawberries, £2 per punnet. Only 20 punnets available.",
  "price_offer": "£2 per punnet",
  "address": "High Street, near the post office",
  "expires_at": "2024-01-15T14:00:00Z",
  "category": "food",
  "confidence": 0.89
}
```

---

**Input message:**
```
30% off all haircuts today only book now
```

**Agent output:**
```json
{
  "title": "30% Off All Haircuts — Today Only",
  "description": "30% discount on all haircut services today.",
  "price_offer": "30% off",
  "address": null,
  "expires_at": "2024-01-15T23:59:59Z",
  "category": "beauty",
  "confidence": 0.61,
  "flag": "address_missing"
}
```

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| WhatsApp Bridge | Evolution API (self-hosted) |
| Workflow Automation | n8n |
| AI Parsing | Claude (Anthropic) |
| Geocoding | OpenStreetMap Nominatim |
| Database | Supabase (PostgreSQL) |
| Hosting | Coolify (self-hosted VPS) |

---

## 🚀 Setup

### Prerequisites
- Evolution API running and connected to a WhatsApp Business number
- n8n instance running
- Anthropic API key
- Supabase project

### 1. Clone the repo

```bash
git clone https://github.com/zaid3/whatsapp-ai-agent
cd whatsapp-ai-agent
npm install
```

### 2. Configure environment variables

```bash
cp .env.example .env
```

```env
ANTHROPIC_API_KEY=your_anthropic_key
SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_KEY=your_service_key
EVOLUTION_API_URL=http://your-vps:8080
EVOLUTION_API_KEY=your_evolution_key
WEBHOOK_SECRET=your_webhook_secret
```

### 3. Set up the webhook in Evolution API

Point your Evolution API webhook to:
```
POST http://your-server/webhook/whatsapp
```

### 4. Import the n8n workflow

Import `n8n/whatsapp-processor.json` into your n8n instance. This handles:
- Receiving the webhook from Evolution API
- Calling the Claude parsing agent
- Saving results to Supabase
- Sending confirmation reply to the business

### 5. Run the agent

```bash
npm start
```

---

## 📁 Project Structure

```
whatsapp-ai-agent/
├── src/
│   ├── agent/
│   │   ├── parser.js          # Claude AI extraction logic
│   │   ├── validator.js       # Offer validation rules
│   │   ├── geocoder.js        # Address → GPS coordinates
│   │   └── categoriser.js     # Auto-categorise offer type
│   ├── webhook/
│   │   └── handler.js         # Receives Evolution API webhooks
│   ├── db/
│   │   └── supabase.js        # Database operations
│   └── whatsapp/
│       └── reply.js           # Send confirmation messages
├── n8n/
│   └── whatsapp-processor.json  # n8n workflow export
├── tests/
│   └── parser.test.js         # Test cases for AI extraction
├── .env.example
└── README.md
```

---

## 🧪 Running Tests

```bash
npm test
```

The test suite includes 40+ real-world example messages to verify extraction accuracy across different languages, formats, and business types.

---

## 🗺️ Roadmap

- [x] Basic natural language offer extraction
- [x] Address geocoding
- [x] Confidence scoring and flagging
- [x] WhatsApp confirmation replies
- [ ] Image support — extract offers from photos
- [ ] Multi-language support (Arabic, Urdu, Somali)
- [ ] Offer editing via follow-up messages
- [ ] Spam detection
- [ ] Business verification flow

---

## 🤝 Part of the LocalPulse AI Platform

This agent is one component of the larger [LocalPulse AI](https://github.com/zaid3/local-ai-commerce) platform — an open-source hyperlocal commerce system for UK small businesses.

Other components:
- 🗺️ [local-ai-commerce](https://github.com/zaid3/local-ai-commerce) — Main platform & live map
- 📞 [voice-calling-agent](https://github.com/zaid3/voice-calling-agent) — AI phone agent
- 🗺️ [hyperlocal-map-api](https://github.com/zaid3/hyperlocal-map-api) — Geospatial API

---

## 👤 Author

**A Haque**
- AI/ML Engineer | MSc Data Science
- Member, Royal Statistical Society
- 🐙 GitHub: [@zaid3](https://github.com/zaid3)
- 📧 Email: [ahaque@atomicmail.io](mailto:ahaque@atomicmail.io)
- ✍️ Writing: [hackernoon.com/u/ahaque](https://hackernoon.com/u/ahaque)

---

## 📄 Licence

MIT — free to use, modify, and deploy.
