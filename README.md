# VOXFLOW AI
### Voice-Activated Personal Assistant for Email, Calendar & Contacts

> **Built once. Used forever.** — Built by [JeRoy | The Instructional Architect](https://linkedin.com/in/jerryogahroy)

---

## Overview

VOXFLOW AI eliminates the daily friction of switching between email, calendar, and contacts. It is a voice-first personal assistant that accepts spoken commands via ElevenLabs, interprets them using GPT-4.1-mini, and autonomously carries out the corresponding actions — sending emails through Gmail, creating calendar events in Google Calendar, and reading or updating a contact database stored in Google Sheets.

The user simply speaks. VOXFLOW does the rest.

**Category:** Operations / Personal Productivity
**Platform:** n8n + ElevenLabs + OpenAI + Google Workspace
**Size:** Large (7 tasks)
**Version:** v1.0

---

## The Problem

Most professionals lose 30–60 minutes every day switching between their email client, calendar app, and contact directory. Every tab switch, every copy-paste, every manual lookup adds friction — and that friction compounds into real lost productivity across weeks and months.

---

## How It Works

| Step | Node | Action |
|------|------|--------|
| Trigger | Webhook | ElevenLabs sends HTTP POST with voice payload |
| Step 1 | AI Agent (GPT-4.1-mini) | Reads incoming variables, decides which actions to take |
| Step 2 | GetContacts | Queries Google Sheets for recipient details |
| Step 3 | AddContacts | Appends new contacts if not found |
| Step 4 | SendEmail | Composes and sends Gmail (if emailContent provided) |
| Step 5 | ScheduleCalendar | Creates Google Calendar event (if time provided) |
| Step 6 | Respond to Webhook | Sends voice confirmation back to ElevenLabs |

**Fail-Safe:** The agent never sends an email or schedules a meeting unless the corresponding input variables contain real content.

---

## Demo

📹 [Watch the Demo Video](https://drive.google.com/drive/folders/15uxDVtpZNOiKEkX8Adwem0bAle8y0BBn)

---

## Tools Required

| Tool | Purpose | Cost |
|------|---------|------|
| n8n | Automation orchestration | Free (self-hosted) / $20+/mo |
| ElevenLabs | Voice input/output | ~$5+/mo |
| OpenAI GPT-4.1-mini | AI reasoning & tool selection | Pay-per-use |
| Gmail | Sending emails | Free (OAuth2) |
| Google Calendar | Creating events | Free (OAuth2) |
| Google Sheets | Contact database | Free (OAuth2) |

---

## Setup Requirements

- n8n instance (self-hosted or cloud)
- ElevenLabs account with a configured voice agent that sends POST requests to the n8n webhook URL
- OpenAI API key with GPT-4.1-mini access
- Gmail connected via OAuth2 in n8n
- Google Calendar connected via OAuth2 in n8n
- Google Sheets with `Name` and `Email` column headers

---

## Deployment Time

| Scenario | Time |
|----------|------|
| Without customization | 2–4 hours |
| With customization | 2–5 days |

---

## Value Proposition

| Metric | Value |
|--------|-------|
| Time saved per month | ~15–20 hours |
| Cost equivalent at $20/hr | ~$300–$400/month |
| Tool costs per month | ~$25–$50 |
| Net monthly value | ~$250–$375/month |

---

## Pricing

| Model | Price |
|-------|-------|
| Productized | $400–$700 |
| One-Time Project | $1,500–$3,000 |
| Retainer (optional) | $500–$1,000/month |

---

## Known Limitations

- ElevenLabs dependency — if ElevenLabs is down, the pipeline cannot start
- Gmail daily send cap of ~500 emails for standard accounts
- No multi-account support in v1.0
- AI Agent does not retain memory between separate webhook calls

---

## Repo Structure

```
voxflow-ai/
├── workflow/        # n8n JSON workflow file
├── screenshots/     # Workflow screenshots
├── demo/            # Demo video link
└── README.md
```

---

## Version History

| Version | Notes |
|---------|-------|
| v1.0 | Initial release — Webhook, GPT-4.1-mini agent, Gmail, Calendar, Sheets |
| v1.1 (planned) | Outlook & Microsoft 365 support |
| v1.2 (planned) | Multi-user credential routing |

---

*Built by [JeRoy | The Instructional Architect](https://linkedin.com/in/jerryogahroy) — Complex in. Simple out.*