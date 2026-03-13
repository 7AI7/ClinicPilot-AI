# ClinicPilot-AI

ClinicPilot-AI is an end-to-end system architecture and business plan for a multilingual AI voice receptionist service tailored for clinics and SMBs in South India. 

The system leverages advanced STT (Speech-to-Text) and TTS (Text-to-Speech) pipelines combined with LLMs to fully automate front-desk operations: answering inbound phone calls, booking appointments, answering FAQs, and sending WhatsApp confirmations—operating 24/7 without human intervention.

## Core Capabilities

- **Multilingual Telephony:** Supports fluently spoken Tamil, Hindi, English, and complex code-switching ("Tanglish") to handle diverse patient demographics naturally.
- **Zero-Friction Adoption:** Integrates directly with a clinic's existing business phone via SIP call forwarding.
- **Omnichannel Follow-up:** Seamlessly transitions from Voice to Text by dispatching automated WhatsApp booking confirmations and 24-hour reminders.
- **DPDP Compliant Data Architecture:** Structured to comply with Indian data privacy regulations, keeping healthcare consent handlers and PII deletion policies at the forefront.

## Technology Stack & Unit Economics

The system is optimized for high margins (~80%) using the following stack:

- **Voice Orchestration:** Bolna AI (managed infrastructure)
- **Audio Models:** Sarvam AI Bulbul v3 (STT and TTS)
- **Logic / Knowledge Engine:** Google Gemini 2.5 Flash
- **Telephony Provider:** Plivo (SIP + DID)
- **Backend Automation:** n8n 
- **Database:** Supabase (PostgreSQL)
- **Messaging:** Meta WhatsApp Cloud API

## Architecture Overview

```mermaid
graph LR
    A[Patient Calls Clinic Number] --> B(Call Forwarded via SIP to Plivo)
    B --> C{Bolna AI Orchestrator}
    C <--> D[Sarvam AI STT & TTS]
    C <--> E[Gemini 2.5 Flash LLM]
    
    C -->|Booking Intent| F(Webhook Trigger)
    F --> G[n8n Automation]
    G --> H[(Supabase DB)]
    G --> I[WhatsApp API Message]
    I --> J[Patient receives Confirmation/Reminder]
```
