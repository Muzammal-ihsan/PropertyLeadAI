# PropertyLeadAI

**An AI-powered lead qualification and booking system for real estate agents — built to make sure no lead is ever lost to a slow reply or a missed call.**

![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![OpenAI](https://img.shields.io/badge/GPT--4o-412991?style=for-the-badge&logo=openai&logoColor=white)
![Twilio](https://img.shields.io/badge/Twilio-F22F46?style=for-the-badge&logo=twilio&logoColor=white)
![Google Calendar](https://img.shields.io/badge/Google_Calendar-4285F4?style=for-the-badge&logo=googlecalendar&logoColor=white)

---

## The Problem

71% of buyers and 81% of sellers end up working with whichever agent responds to them **first** — not the best agent, the fastest one. On top of that, real estate agents lose an average of 13 hours a week to manual admin and follow-up. A missed call at 7pm is a lost lead by morning.

## The Solution

PropertyLeadAI captures leads from three channels, reads every message with GPT-4o to qualify intent, and automatically books a call and notifies the agent — all within seconds, with zero manual effort.

## How It Works

```
Website/WhatsApp Form ──┐
Missed Phone Call ──────┼──► AI Qualification (GPT-4o) ──► Qualified?
Inbound SMS Reply ──────┘                                     │
                                              ┌────────────────┴────────────────┐
                                           YES │                              NO │
                                  Calendar booked                    Nurture reply sent
                                  Agent notified
                                  Lead confirmed
```

| Entry Point | What Happens |
|---|---|
| **Web form / WhatsApp** | Lead message is captured instantly via webhook |
| **Missed phone call** | Caller receives an automatic text-back within seconds asking what they need |
| **SMS reply** | Any reply flows into the same AI qualification pipeline |

Every qualified lead gets:
- A call automatically booked on the agent's Google Calendar
- An instant email to the agent with full lead details (budget, timeline, property type)
- A friendly, personalized confirmation reply

## Tech Stack

- **n8n** — workflow orchestration (self-hosted via Docker)
- **GPT-4o** — lead message qualification and reply generation
- **Twilio** — SMS + voice (missed-call detection, text-back)
- **Google Calendar API** — automated call booking
- **Gmail API** — instant agent notifications

## Setup

1. Import `real-estate-lead-bot.json` into your n8n instance
2. Connect credentials: OpenAI, Google Calendar, Gmail, Twilio
3. Point your Twilio number's Voice status callback and Messaging webhook to the corresponding n8n webhook URLs
4. Update the placeholder fields (agent email, Twilio number) to your own

## Status

✅ Fully tested end-to-end — web form, missed-call text-back, and SMS reply qualification all confirmed working with real bookings, emails, and SMS delivery.
✅ First client onboarded.

---

Built by [Muzammal Ihsan](https://github.com/Muzammal-ihsan) — Muzammal Automation Services (MAS)
