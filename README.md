<div align="center">
  
# 🎙️ ClinicPilot-AI: Autonomous Voice Receptionist 

[![NodeJS](https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/)
[![Bolna](https://img.shields.io/badge/Bolna_AI-Voice_Framework-2B3467?style=for-the-badge)](https://bolna.dev)
[![Sarvam](https://img.shields.io/badge/Sarvam_AI-Indic_Audio-EA4335?style=for-the-badge)](https://sarvam.ai)
[![Google Gemini](https://img.shields.io/badge/Gemini_2.5_Flash-LLM_Engine-8E75B2?style=for-the-badge&logo=googlebard&logoColor=white)](https://ai.google.dev/)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Cloud_API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://developers.facebook.com/docs/whatsapp)

**A fully autonomous, polyglot AI voice infrastructure designed specifically for managing inbound operations for clinics and SMBs across South India. Integrates real-time conversational STT/TTS, CRM syncing, and omnichannel follow-ups.**

</div>

---

## 🌟 Executive Summary

**ClinicPilot-AI** represents a paradigm shift in front-desk administration. This repository outlines the complete system architecture, business logic, and deployment strategy for an AI receptionist capable of replacing traditional human operations at a fraction of the cost, operating 24/7/365. 

By intertwining ultra-low latency sub-models (Sarvam AI for localized Indian voice processing) with hyper-fast LLM engines (Gemini 2.5 Flash), the system delivers human-like conversational fluidity in English, Hindi, Tamil, and organic code-switching syntaxes (e.g., Tanglish).

### 📈 Unit Economics & Viability
The architecture is exceptionally optimized for high-margin SaaS deployments:
- **Operating Cost Base:** ₹1,662 per clinic/month.
- **Projected ARR Capture:** Designed to support B2B pricing models of ₹7,000–10,000/month per client.
- **Gross Margin:** **76% – 83%**, representing a profoundly scalable AI business framework.

---

## 🏗️ Technical Architecture

To achieve sub-600ms conversational latency while ensuring robust data mutation (appointment booking), the system completely decouples the synchronous voice streams from the asynchronous business logic. 

```mermaid
graph TD
    %% Telephony Ingress
    subgraph Telecom [Telephony & Carrier Network]
        Patient((Patient / Caller))
        SIP[Clinic Existing Phone System]
        Plivo[Plivo SIP DID]
    end

    Patient -->|Dial Clinic| SIP
    SIP -->|Call Forwarding| Plivo

    %% Orchestration
    subgraph VoiceEngine [Synchronous Real-Time Voice Engine]
        Bolna{Bolna AI Orchestrator}
        STT[Sarvam STT / Audio In]
        LLM[Gemini 2.5 Flash / Intent]
        TTS[Sarvam Bulbul v3 / Audio Out]
    end

    Plivo <-->|WebSockets / SIP| Bolna
    Bolna --> STT
    STT --> LLM
    LLM --> TTS
    TTS --> Bolna

    %% Async Backend
    subgraph AsyncBackend [Asynchronous CRM & Compliance Backplane]
        Webhook[Bolna End-of-Call Webhook]
        n8n{n8n Logic Router}
        DB[(Supabase PostgreSQL)]
        WA[Meta WhatsApp API]
    end

    Bolna -->|Call Transcripts & Extracted Intent| Webhook
    Webhook --> n8n
    n8n -->|Save Appointment & Consent| DB
    n8n -->|Dispatch Confirmation| WA
    WA -->|WhatsApp Message| Patient

    classDef telecom fill:#e0f7fa,stroke:#006064,stroke-width:2px;
    classDef voice fill:#f3e5f5,stroke:#4a148c,stroke-width:2px;
    classDef backend fill:#fff3e0,stroke:#e65100,stroke-width:2px;

    class Telecom,SIP,Plivo telecom;
    class VoiceEngine,Bolna,STT,LLM,TTS voice;
    class AsyncBackend,Webhook,n8n,DB,WA backend;
```

---

## 🛠️ Breakthrough Engineering Concepts

### 1. Organic Polyglot Sub-Routing
Standard models fail heavily on Indian accents or mid-sentence language switches (code-switching). ClinicPilot-AI utilizes **Sarvam AI APIs** exclusively tailored to the Indian acoustic landscape. This correctly parses patients starting a sentence in English and finishing in Tamil naturally, drastically reducing hallucinatory text transcriptions.

### 2. Zero-Friction Telephony Integration
Instead of forcing clinics to market a brand new "robot phone number," the architecture leverages standard SIP routing. The clinic maintains its primary landline/mobile marketing presence, utilizing standard carrier-level "Forward on Busy/Unanswered" rules to route overflow traffic instantaneously to the authorized Plivo SIP trunks.

### 3. Asynchronous Omnichannel Transitions
No one wants to write down an appointment time over a phone call. The system catches the end-of-call webhooks via `n8n`. By isolating the structured JSON entities (Name, Time, Procedure) extracted by the LLM during the voice call, the backend automatically generates a dynamic WhatsApp confirmation message to the caller within seconds, and schedules a 24-hour reminder job in the database.

### 4. DPDP Compliant Data Strategy
Architected specifically with India’s Digital Personal Data Protection (DPDP) Act in mind:
- Opts out of 'Bring Your Own Key' (BYOK) setups to ensure all LLM telemetry remains isolated via managed Enterprise endpoints (Azure/Google).
- Initial WhatsApp follow-up contains explicit digital consent handlers.
- Endpoints designed handling "Right to Erasure" triggers natively via database cascade deletes on patient PII.

---

## 💻 Technical Operations Stack

| Layer | Implementation | Purpose |
|-------|----------------|---------|
| **Voice Orchestration** | Bolna AI | Node-based websocket management, interrupt handling, voice activity detection (VAD). |
| **Acoustic Models** | Sarvam AI | Class-leading latency for STT/TTS in South Indian dialects. |
| **Logic Engine** | Google Gemini 2.5 Flash | Highly capable logical reasoning with ultra-low token generation latency. |
| **Telecom Infra** | Plivo | Enterprise-grade SIP trunking and inbound DID provisioning. |
| **Database & CRM** | Supabase | Highly scalable PostgreSQL for maintaining appointment state and patient profiles. |

---

## 🚀 Deployment Playbook

This repository serves as the blueprint. For local execution and demonstration:
1. Review the full `MASTER_PLAN.md` available in the root directory for specific API routing and payload structures.
2. Initialize your own respective endpoints for Plivo, Sarvam, and Gemini.
3. Configure the webhook URIs targeting your specific CRM/n8n deployment.

*(Note: Production cryptographic keys and live customer webhook URIs are inherently isolated from this blueprint.)*

---
*Designed by JAI J — AI Applications & Automation Engineer*
