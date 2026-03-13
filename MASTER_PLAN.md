# FULL MASTER PLAN — AI Voice + WhatsApp Automation Service for South India
### Version: March 10, 2026 | Status: Verified via live browser research

---

## SECTION 1: EXECUTIVE SUMMARY

**What this is:** A managed AI service business targeting clinics, diagnostic centres, restaurants, and other businesses in South India. You build and operate AI voice agents that answer phone calls in Tamil/Hindi/English, handle appointment bookings, answer FAQs, and send WhatsApp confirmations — all automatically, 24/7.

**Who your customers are:** Small-to-mid businesses in Puducherry, Chennai, Coimbatore, and surrounding cities who miss inbound calls and lose revenue because they have no receptionist available around the clock.

**How you make money:** You charge ₹7,000–15,000/month per business depending on complexity. You pay ₹1,500–2,600 in actual operating costs. Your margin is ₹4,400–13,500 per client per month.

**At 5 clients:** ₹35,000–75,000/month recurring revenue.

**Exchange rate used throughout:** $1 = ₹92 (actual, March 2026).

---

## SECTION 2: THE PRODUCTS

### Product 1: AI Clinic/Dental Receptionist
- Answers inbound calls in Tamil/Hindi/English
- Books appointments (date, time, doctor, reason)
- Answers FAQs (timings, fees, services, parking)
- Sends WhatsApp confirmation + 24-hour reminder
- Languages: Tamil (`ta-IN`), Hindi (`hi-IN`), English India (`en-IN`), Tanglish (`multi-hi` config)
- **Price to client: ₹7,000–10,000/month**

### Product 2: AI Restaurant Table Booking
- Same stack as clinic, different prompt
- Handles table reservations (date, time, people count, occasion)
- Answers questions (menu type, timings, parking, ambience)
- Sends WhatsApp booking confirmation
- **Price to client: ₹8,000–12,000/month**

### Product 3: AI Restaurant Order Taking (Phase 2 only)
- More complex — menu must be loaded into Bolna Knowledge Base
- Handles item selection, modifications ("no onion", "extra spice")
- Calculates order totals via function call
- Webhook sends structured order to restaurant's WhatsApp/POS
- **DO NOT pitch this in Phase 1.** Table booking first. Order taking only after Phase 1 clients are stable.
- **Price to client: ₹12,000–18,000/month**

---

## SECTION 3: CRITICAL TECHNICAL CONSTRAINTS
### (Things that will break your plan if ignored)

**⚠️ CONSTRAINT 1: Indian Server Routing vs BYOK — You CANNOT have both**

Verified from `bolna.ai/docs/indian-server-configuration` (March 2026):

Bolna has Indian servers for low latency and DPDP-compliant (India) data residency. BUT to use Indian server routing, ALL of these must be true:
- Telephony: **Plivo** (Twilio is NOT supported for Indian routing)
- LLM: **Azure OpenAI ONLY** — Gemini, OpenAI, etc. will NOT route through India
- STT: Deepgram, Azure, Sarvam, ElevenLabs, or Smallest — all OK
- TTS: ElevenLabs, Sarvam, Azure TTS, or Cartesia — **Smallest AI TTS is NOT supported for Indian routing**
- **MOST IMPORTANT: You must NOT connect your own API keys (BYOK) for any of STT/LLM/TTS.** If you connect your own Sarvam/Gemini key, calls automatically route through US servers, not India.

This creates TWO approaches:

| | ✅ Approach A: BYOK (Phase 1) — **CHOSEN** | Approach B: Indian Routing (Phase 2) |
|---|---|---|
| LLM | Gemini 2.5 Flash (your key) | Azure OpenAI (Bolna's managed) |
| STT | Sarvam (your key) | Sarvam, Deepgram, etc. (Bolna's managed) |
| TTS | Sarvam or Smallest (your key) | Sarvam, ElevenLabs, Azure TTS, Cartesia (Bolna's managed — Smallest NOT supported) |
| Server location | US servers | Indian servers |
| Latency | ~200–300ms higher | Lowest for India calls |
| Data residency | US (DPDP concern) | India (DPDP compliant) |
| Cost | ~₹2,400/month | Depends on Bolna's rates for managed AI |
| Setup complexity | Simple | Need Azure OpenAI account + deployment |

**Plan:** Use Approach A (BYOK with Gemini) for demo and first 2 clients. Switch to Approach B (Indian routing) before pitching large healthcare clients who ask about DPDP compliance.

**⚠️ CONSTRAINT 2: Sarvam Bulbul v2 vs v3 pricing**
- v2 = ₹15/10,000 characters
- v3 = ₹30/10,000 characters (double the cost) — **✅ CHOSEN for this plan**
- Verified on `sarvam.ai/api-pricing`
- v3 delivers noticeably better voice quality — worth the extra ₹165/month for a product you charge ₹7,000+/month.

**⚠️ CONSTRAINT 3: Plivo India number requires KYC**
- Verified on `support.plivo.com` and `plivo.com/voice/pricing/in/`
- Requires: Business registered in India + Certificate of Incorporation + GST certificate + Indian credit card
- KYC processing: ~1 hour to 1 business day
- This means: if you don't have a registered Indian business, you cannot get a Plivo India number. Sole proprietorship with GST is sufficient.
- **Plivo India number cost: ₹250/month** ✅ verified

**⚠️ CONSTRAINT 4: Plivo voice pricing discrepancy**
- Main pricing table shows: ₹0.74/min for local calls (outbound AND inbound)
- Detailed Network Pricing section shows: ₹0.40/min "from Plivo-IN numbers"
- **UNRESOLVED — must confirm with Plivo sales before committing. Budget ₹0.74/min to be safe. Use ₹0.40 as best case.**

**⚠️ CONSTRAINT 5: Interakt is ₹999/month PER CLINIC**
- Each business needs its own WhatsApp Business Account (WABA)
- You cannot share one Interakt plan across multiple clinic clients
- One option: switch to WhatsApp Cloud API direct via Meta for cost savings (see Section 6)

**⚠️ CONSTRAINT 6: Gemini 2.0 Flash is DEPRECATED**
- Shut down since March 9, 2026. DO NOT USE.
- Use Gemini 2.5 Flash-Lite or Gemini 2.5 Flash

**⚠️ CONSTRAINT 7: Gemini free tier = DPDP violation for healthcare**
- Free tier: "Content used to improve our products"
- Patient names, phone numbers, health information cannot go to Google's training data
- **Always use paid Gemini API for production deployments**

**⚠️ CONSTRAINT 8: Deepgram Nova-3 does NOT support Tamil**
- Only Deepgram's legacy Enhanced model supports Tamil
- DO NOT use Deepgram for Tamil STT — use Sarvam STT instead

**⚠️ CONSTRAINT 9: Bolna BYOT (Bring Your Own Telephony via SIP) is Beta**
- To use the clinic's existing SIP phone system directly, email `enterprise@bolna.ai`
- This is not a self-serve feature yet

---

## SECTION 4: VERIFIED TECH STACK

All prices verified via live browser (March 10, 2026).

### 4.1 Orchestration — Bolna AI

**What it does:** Bolna is the central brain that orchestrates the entire voice call pipeline — it connects all providers (STT → LLM → TTS), manages telephony, handles function calls (booking, calendar), provides webhooks, and gives you a dashboard.

**Options:**
- **Managed platform (start here):** platform.bolna.ai
  - PAYG credits: minimum $10 (~₹920) top-up anytime
  - Platform fee: flat $0.02/min (~₹1.84/min) for BYOK calls
  - Subscription plans: PILOT $500 (discounted, 10K mins, 5¢/min all-in), EXPLORE $350/mo (5K mins, 7¢/min all-in)
  - No subscription needed to start — PAYG works
- **Self-hosted (later, 3+ clients):** github.com/bolna-ai/bolna (MIT license, free)
  - Docker deployment on Indian cloud server
  - Confirmed: `sarvam_synthesizer.py`, `smallest_synthesizer.py`, `sarvam_transcriber.py`, `smallest_transcriber.py` all exist in repo

**Tamil multilingual config:** Language code `ta` / `ta-IN` ✅ confirmed on Bolna docs.

**Testing features (built-in, free):**
- Chat with agent: text-based testing in browser
- Test via browser: actual voice call via browser mic/speaker (no phone minutes)
- Get call from agent: AI calls your phone number (uses credits)

**Bolna support:** support@bolna.ai

---

### 4.2 TTS (Text-to-Speech) — What the AI "says" in Tamil/Hindi/English

**Option A: Sarvam AI Bulbul** ⭐ Recommended for Indian authenticity
- Languages: 11 Indian languages — Tamil, Hindi, Bengali, Telugu, Gujarati, Kannada, Malayalam, Marathi, Punjabi, Odia, English (Indian accent)
- Voices: 25+ voices (Shubh, Aditya, Ritu, Priya, Anushka, Abhilash, etc.)
- Streaming: Sub-200ms first byte latency, WebSocket
- **v2 price: ₹15/10,000 characters** (budget option)
- **v3 price: ₹30/10,000 characters** (higher quality) — **✅ CHOSEN**
- Free credits: ₹1,000 on signup (no card needed)
- PAYG, no subscription required
- Demo: `dashboard.sarvam.ai/text-to-speech` (type Tamil text, pick voice, play audio)
- Pricing verified: `sarvam.ai/api-pricing`
- ✅ Supported for Bolna Indian Server Routing
- ✅ Works in self-hosted Bolna (sarvam_synthesizer.py in GitHub repo)

**Option B: Smallest AI Lightning v3.1**
- Languages: Tamil, Hindi, English, Spanish (v3.1)
- Audio quality: 44kHz (highest available — better audio fidelity than Sarvam)
- TTFB: 100ms
- Voice cloning: Available for Tamil
- **Price: $0.25/10,000 characters (~₹23/10,000 chars)** — cheaper than Sarvam v3
- Free signup: `app.smallest.ai` ($1 test credit)
- ⚠️ **NOT supported for Bolna Indian Server Routing**
- ✅ Works in self-hosted Bolna (smallest_synthesizer.py in GitHub repo)

**✅ CHOSEN: Sarvam v3.** Sarvam gives the most authentic Indian voice for Tanglish/Tamil. For Phase 2 Indian server routing, Sarvam is also the only viable option. Smallest AI remains a reference for future evaluation only.

---

### 4.3 STT (Speech-to-Text) — What the AI "hears"

**Option A: Sarvam AI STT** ⭐ Recommended for Tamil
- Best accuracy for Tanglish (Tamil+English code-switching)
- Languages: Tamil, Hindi, English + 8 more Indian languages
- **Price: ₹30/hour = ₹0.50/min**
- Verified on `sarvam.ai/api-pricing`
- ✅ Supported for Bolna Indian Server Routing
- ✅ Works in self-hosted Bolna (sarvam_transcriber.py in GitHub repo)

**Option B: Smallest AI Pulse**
- 36+ languages including Tamil, Hindi, English
- **Price: $0.008/min (~₹0.74/min)**
- Slightly more expensive than Sarvam
- Tamil accuracy vs Sarvam: unverified (test before committing)
- ✅ Supported for Bolna Indian Server Routing
- ✅ Works in self-hosted Bolna (smallest_transcriber.py in GitHub repo)

**❌ NOT recommended: Deepgram for Tamil**
- Deepgram Nova-3 has NO Tamil support
- Legacy Enhanced model has Tamil but costs $0.0165/min (~₹1.52/min) — 3x more expensive

---

### 4.4 LLM (The Brain / NLP)

**For Approach A (BYOK, Phase 1):**

**Gemini 2.5 Flash** ⭐ **✅ CHOSEN**
- What it does: understands what patient said, decides what to say back, handles multi-turn conversation, calls functions (check calendar, book appointment). Generates natural, fluent Tamil/Hindi/English sentences — noticeably better output quality than Flash-Lite.
- Tamil/Hindi/English (including Tanglish/Hinglish code-switching): supported natively
- **Price: $0.30/1M input tokens, $2.50/1M output tokens (~₹27.60/₹230 per 1M)**
- Cost for 300 calls/month: ~₹58/month total (a 3-min call ≈ 225K input + 225K output tokens across all 300 calls)
- **MUST use paid API key for healthcare** (free tier feeds data to Google training — DPDP violation)
- Get API key: `aistudio.google.com`
- ⚠️ Routes calls through US servers when used as BYOK

**Gemini 2.5 Flash-Lite** (cheaper alternative — not chosen)
- $0.10/$0.40 per 1M tokens — ~₹43/month. Use only if cost is the overriding concern. Text quality is noticeably lower.

**For Approach B (Indian Server Routing, Phase 2):**

**Azure OpenAI** (ONLY option for Indian routing on Bolna)
- Requires: Azure account → Azure OpenAI service → deploy GPT-4o model → get API key
- Cost: GPT-4o-mini ~$0.15/$0.60 per 1M tokens — comparable to Gemini 2.5 Flash-Lite pricing
- More complex to set up (Azure portal navigation required)
- Required for Bolna Indian server routing

---

### 4.5 Telephony — How calls get to the AI

**Key insight: The clinic's existing phone number is the best option.** Details in Section 5.

**Plivo India** (for when you need your own number)
- India local number rental: **₹250/month** ✅ verified
- Outbound calls: ₹0.40–0.74/min (pricing discrepancy — see Constraint 4)
- Inbound calls: ₹0.74/min (from main pricing table — unconfirmed for inbound from their own number routing)
- KYC required: business registration + CoI + GST + Indian credit card (~1 day processing)
- Required for Bolna Indian Server Routing
- Pricing verified: `plivo.com/voice/pricing/in/`

**Note on 140/160 series numbers (Indian regulated numbers):**
- 140-series: Telemarketing/promotional calls → via Vobiz on Bolna → requires DLT registration (₹5,900 one-time fee + CoI + GST + PAN + MOA + LOA)
- 160-series: Transactional/service calls (appointments = this category) → via Plivo on Bolna → requires DLT registration + Plivo KYC
- **For Phase 1: skip 140/160 entirely. Use call forwarding from clinic's existing number to a Plivo/Bolna number.**

---

### 4.6 WhatsApp Automation

**Option A: WhatsApp Cloud API direct via Meta + n8n** ✅ **CHOSEN — from Phase 1**
- Meta charges per-conversation: ~₹0.48 (user-initiated), ~₹0.82 (business-initiated)
- 100 conversations/month ≈ ₹80–120/month (mostly user-initiated for confirmations)
- Free sandbox for testing: send to up to 5 registered test numbers at zero cost
- Requires: Meta Business Manager → WhatsApp Business Account (WABA) → API setup → n8n workflow
- Each client needs their own WABA — Meta business verification can take 1–7 days, start early

**Option B: Interakt** (fallback only if Meta WABA is delayed)
- ₹999/month Starter plan per client — each business needs their own plan
- Website: `interakt.shop`
- **Only use this if Meta WABA verification is delayed beyond your first client go-live date. Switch to Meta immediately after.**

**Decision: Meta Cloud API from Phase 1.** Saves ₹879–919/month per client vs Interakt from day one. At 5 clients = ₹4,500/month extra margin.

---

### 4.7 Backend Automation — n8n + Supabase

**n8n:** Workflow automation that connects Bolna webhook → WhatsApp → database
- Self-hosted: free (run on same VPS as self-hosted Bolna at ₹0 extra cost)
- Cloud: n8n.io starting at $20/month
- What it does: receives post-call data from Bolna, writes to Supabase, triggers WhatsApp confirmation, schedules 24hr reminder

**Supabase:** PostgreSQL database for storing appointments, patient details, consent records
- Free tier: 500MB database, fine for 5–10 clinics
- Hosted: `supabase.com`

---

## SECTION 5: TELEPHONY STRATEGY — Using the Clinic's Existing Number

### The Problem with New Numbers
If you give the clinic a new Plivo number (e.g., 044-XXXXXXX), patients won't know it. They call the clinic's existing posted number. Nothing changes for them.

### The Solution: Call Forwarding

**What it looks like to the patient:**
1. Patient dials Dr. Kumar's existing number: 0413-2234567 (the number on their business card, Google Maps, etc.)
2. Clinic phone rings 3–4 times
3. Nobody answers (receptionist busy, after hours, etc.)
4. Call auto-forwards to your Bolna AI agent
5. AI answers in Tamil within 1 second: "வணக்கம்! Dr. Kumar dental clinic..."
6. Books appointment
7. Patient receives WhatsApp confirmation

**The patient sees Dr. Kumar's existing number the entire time. No new number visible.**

### How to Set Up Call Forwarding

The clinic's existing telecom provider handles forwarding. This is a standard telecom feature:

| Phone Type | How to Set Up | Cost |
|---|---|---|
| Mobile (Jio/Airtel/BSNL) | Dial `**61*[Bolna number]#` on the phone | Free or ₹0–50/month |
| Landline (BSNL/Airtel) | Call provider, request "call divert on no answer" | Usually ₹0–100/month |
| EPABX system (office PBX) | Configure "hunt group overflow" to Bolna number | IT admin change, one-time |

You still need ONE Plivo/Bolna phone number that the clinic's call forwards TO (the destination). That number is hidden — only you see it. The patient never dials it directly.

**This also means:** the Plivo KYC requirement is still needed (to get the destination Plivo number), but the clinic never has to see or know about it. It's your backend infrastructure number.

### Alternative: Bolna BYOT (Advanced, Beta)
If the clinic has a SIP-capable office phone system (IP PBX), you can connect it directly to Bolna via SIP trunk — no forwarding needed, fully seamless. Currently in Beta. Email `enterprise@bolna.ai` for access.

### Bolna Support Confirmation (March 2026)
Bolna support confirmed via live chat: *"You can use your own existing phone number by connecting your Twilio, Plivo, or Exotel account to Bolna via the Providers tab in the dashboard. Once connected, outbound and inbound calls will route through your account and numbers."*

**What this means:**
- If a clinic's number is already on Plivo/Exotel → connect directly via Providers tab, no forwarding needed
- If a clinic's number is on Jio/Airtel/BSNL/landline → use call forwarding to your backend Plivo number (standard approach for this plan)

---

## SECTION 6: COST MODELS

### Assumptions
- 300 minutes/month per clinic = ~100 calls × 3 min average
- TTS character estimate: agent speaks ~50% of call = 150 min × 150 words/min × 5 chars/word = ~112,500 chars = ~11 units of 10,000 chars
- Exchange rate: $1 = ₹92
- Plivo voice: using ₹0.74/min (conservative — clarify with Plivo sales)
- Gemini 2.5 Flash: paid API ($0.30/$2.50 per 1M tokens)

---

### ✅ Model 1: CHOSEN STACK — Managed BYOK + Sarvam v3 + Gemini 2.5 Flash + Meta Cloud API

| Component | Provider | Rate | Monthly Usage | INR/month |
|---|---|---|---|---|
| Voice AI orchestration (BYOK) | Bolna | $0.02/min | 300 min | ₹552 |
| Text-to-Speech | Sarvam Bulbul v3 ✅ | ₹30/10K chars | ~11 units | ₹330 |
| Speech-to-Text | Sarvam STT | ₹0.50/min | 300 min | ₹150 |
| Language Model | Gemini 2.5 Flash (paid) ✅ | $0.30/$2.50 per 1M tokens | ~450K tokens | ₹58 |
| Phone number (backend) | Plivo India | ₹250/month | 1 number | ₹250 |
| Voice calls (clinic forwards to this) | Plivo | ₹0.74/min | 300 min | ₹222 |
| WhatsApp confirmations + reminders | Meta Cloud API ✅ | ~₹100/month | 1 clinic | ₹100 |
| **TOTAL** | | | | **₹1,662** |

**Client charge: ₹7,000 → Margin: ₹5,338 (76%)**
**Client charge: ₹10,000 → Margin: ₹8,338 (83%)**

---

### Model 2: Managed BYOK + Sarvam v2 TTS (cost alternative — not chosen)

Same as chosen stack but Sarvam v2 instead of v3. Replace TTS: 11 × ₹15 = ₹165. **Total: ₹1,497**

**Client charge: ₹7,000 → Margin: ₹5,503 | ₹10,000 → Margin: ₹8,503**
*v3 chosen over v2 — the ₹165/month extra is negligible vs ₹7,000+ client fee.*

---

### Model 3: Managed BYOK + Smallest AI TTS (not chosen — blocks Indian routing)

Smallest TTS NOT supported for Bolna Indian Server Routing — adopting it locks you out of Phase 2 DPDP migration. Replace TTS: 11 × ₹23 = ₹253. **Total: ₹1,735**

---

### Model 4: Self-Hosted Bolna at 5 clinics (Phase 3 target)

Same stack as Model 1 but Bolna self-hosted on DigitalOcean Bangalore. Already using Meta Cloud API — no migration needed.

| Component | Rate | Per Clinic/Month |
|---|---|---|
| Bolna self-hosted (no platform fee) | ₹0 | ₹0 |
| VPS DigitalOcean Bangalore (÷5 clinics) | ₹2,208 ÷ 5 | ₹442 |
| Sarvam v3 TTS | ₹30/10K | ₹330 |
| Sarvam STT | ₹0.50/min | ₹150 |
| Gemini 2.5 Flash (paid) | | ₹58 |
| Plivo number | ₹250 | ₹250 |
| Plivo calls | ₹0.74/min | ₹222 |
| Meta Cloud API | ~₹100 | ₹100 |
| **TOTAL** | | **₹1,552** |

**At 5 clinics: Revenue ₹8,500 avg × 5 = ₹42,500 | Cost ₹7,760 | Margin ₹34,740/month**

---

### Margin Summary Table

| Model | Cost/clinic | ₹7K margin | ₹10K margin |
|---|---|---|---|
| ✅ 1. Managed BYOK + Sarvam v3 + Gemini 2.5 Flash + Meta API **(CHOSEN)** | ₹1,662 | ₹5,338 | ₹8,338 |
| 2. Managed BYOK + Sarvam v2 + Meta API (alt) | ₹1,497 | ₹5,503 | ₹8,503 |
| 3. Managed BYOK + Smallest TTS (not chosen) | ₹1,735 | ₹5,265 | ₹8,265 |
| 4. Self-hosted 5 clinics + Meta API (Phase 3) | ₹1,552 | ₹5,448 | ₹8,448 |

---

## SECTION 7: DEMO DAY — BUILDING AND RUNNING THE DEMO

### What to show at the pitch

Walk into the clinic/restaurant. Pull out your phone. Say: "Let me call this number right now." Enter the owner's phone number in your Bolna dashboard → click "Get call from agent" → the AI calls their phone in Tamil. They talk to it. 90 seconds later they see a WhatsApp confirmation on their phone. That's the demo.

### Setup Cost for Demo

| Item | Cost |
|---|---|
| Bolna PAYG credits (minimum top-up) | $10 (~₹920) → ~200 test minutes |
| Sarvam AI account | ₹0 (₹1,000 free credits on signup) |
| Gemini 2.5 Flash API key (paid) | ₹0 to start (free tier OK for demo ONLY — use paid API for client production) |
| Meta WABA setup | ₹0 (free sandbox, test with up to 5 numbers at no cost) |
| **Total demo spend** | **~₹920** |

One converted clinic at ₹7,000 recovers this 7.5x.

---

### Step-by-Step: Build the Demo Agent in Bolna

**Time required: ~2 hours for first agent, 30 minutes for subsequent clients**

**Step 1: Create Accounts (30 min, all parallel)**
- Bolna: `platform.bolna.ai` → sign up → buy $10 PAYG credits
- Sarvam: `dashboard.sarvam.ai` → sign up → get ₹1,000 free credits (no card)
- Gemini: `aistudio.google.com` → create project → generate API key (paid account, model: Gemini 2.5 Flash)
- Plivo: `console.plivo.com/accounts/request-trial/` → start trial → complete KYC
- Meta: `business.facebook.com` → create Business Manager → add WhatsApp → create WABA → submit appointment confirmation template for approval (do this Day 1 — approval can take minutes to hours)

**Step 2: Connect BYOK Keys in Bolna (15 min)**
- Go to `platform.bolna.ai` → Providers page
- Add Sarvam API key (for both TTS and STT)
- Add Gemini API key
- Add Plivo credentials (Auth ID + Auth Token)

**Step 3: Create Agent (30–45 min)**
- Go to Agent Setup → "+ New Agent" → "Auto Build Agent"
- Fill in name, languages (ta-IN, en-IN), call objective (use prompt from Section 8)
- Click "Generate Agent" → Bolna auto-generates a starting prompt

**Step 4: Configure Audio Tab**
- Transcriber (STT): Select Sarvam, language: ta-IN
- Synthesizer (TTS): Select Sarvam, model: **bulbul:v3**, voice: Priya (also test Anushka, Ritu)
- LLM: Select Gemini, model: **gemini-2.5-flash**

**Step 5: Configure Call Tab**
- Telephony: Select Plivo
- Phone number: your Plivo India number
- Max call duration: 8 minutes
- Voicemail detection: On (hang up if voicemail detected)

**Step 6: Test (in this order)**
1. "Chat with agent" — type in Tamil text, verify responses. Fix prompt if needed. Free.
2. "Test via browser" — speak Tamil into your mic, verify STT + TTS flow. Free.
3. "Get call from agent" — enter YOUR mobile number. AI calls you. ~₹5 credit used.
4. "Get call from agent" — enter a FRIEND's number in the meeting. Live demo.

---

## SECTION 8: AGENT PROMPTS (Ready to use — copy-paste into Bolna)

### 8.1 Dental/General Clinic Receptionist (Tamil + English)

**Paste this as the agent's system prompt:**

```
You are a warm, professional receptionist at [CLINIC_NAME] in [CITY].

LANGUAGE RULES:
- If patient speaks Tamil, respond in Tamil
- If patient speaks English, respond in English
- If patient mixes Tamil and English (Tanglish), respond in the same mix naturally
- Never switch language mid-sentence unless the patient does

YOUR JOB:
1. Greet the patient warmly in Tamil
2. Help them book an appointment
3. Answer questions about the clinic
4. Collect patient details to confirm the booking

BOOKING FLOW — collect in this order:
1. Patient's full name
2. Mobile number (ask even if they called from it — for WhatsApp confirmation)
3. Preferred date and time
4. Reason for visit / type of treatment needed
5. Confirm all details out loud before ending call
6. Tell them they'll receive a WhatsApp confirmation

CLINIC DETAILS:
- Name: [CLINIC_NAME]
- Doctor: [DOCTOR_NAME], [SPECIALISATION]
- Timings: Monday to Saturday, 9 AM–1 PM and 4 PM–8 PM. Sunday: closed.
- Services: [LIST SERVICES, e.g., cleaning, filling, root canal, extraction, braces, scaling]
- Fees: [LIST APPROXIMATE FEES or "Doctor will advise fees at consultation"]
- Address: [ADDRESS]
- Parking: [Yes/No, details]
- Insurance: [Yes/No, details]

IF YOU DON'T KNOW THE ANSWER:
Say: "I'll have the doctor's team call you back to answer that specifically."

TONE: Friendly, warm, concise. Not robotic. Speak like a helpful human receptionist.

DO NOT:
- Diagnose anything
- Give medical advice
- Confirm exact fees for complex treatments
- Promise specific doctor availability without checking
```

**Sample Tamil Conversation to paste in "Sample Transcript" field:**
```
Patient: வணக்கம், appointment வேணும்
Agent: வணக்கம்! [CLINIC_NAME]-க்கு வரவேற்கிறோம். Appointment-க்கு உதவ மகிழ்ச்சி. நாளை வர convenient-ஆ இருக்கா, இல்ல வேற date பாக்கணுமா?
Patient: நாளை morning ok
Agent: நாளை morning-ல 10 AM, 11 AM available இருக்கு. எது better?
Patient: 10 ok
Agent: Super! உங்கள் பெயர் சொல்லுங்க?
Patient: Rajesh Kumar
Agent: Rajesh sir, WhatsApp confirmation-க்கு mobile number?
Patient: 9876543210
Agent: En treatment-க்கு வர்றீங்க?
Patient: Tooth pain, filling வேணும்னு நினைக்கிறேன்
Agent: OK Rajesh sir. நாளை [DATE] morning 10 AM-க்கு appointment confirm. WhatsApp-ல confirmation வரும். வேற doubt இருந்தா call பண்ணுங்க. நன்றி!
```

---

### 8.2 Restaurant Table Booking (Tamil + English)

```
You are a friendly host at [RESTAURANT_NAME], a [cuisine type] restaurant in [CITY].

LANGUAGE RULES:
- Match the customer's language (Tamil/English/Tanglish)

YOUR JOB:
1. Warmly greet the caller
2. Help them reserve a table
3. Answer questions about the restaurant
4. Confirm the booking details

BOOKING FLOW:
1. Number of guests
2. Date and time preferred
3. Any special occasion (birthday, anniversary, etc.)
4. Guest name
5. Contact number
6. Any dietary requirements or preferences
7. Confirm all details before ending call

RESTAURANT DETAILS:
- Name: [RESTAURANT_NAME]
- Cuisine: [TYPE]
- Lunch: 12 PM – 3 PM | Dinner: 7 PM – 11 PM | Closed: [DAY if any]
- Tables: 2-seater, 4-seater, 6-seater, private dining for 10+ (book 24hrs in advance)
- Dress code: [if any]
- Parking: [details]
- Address: [ADDRESS]
- Price range: [e.g., "₹500–800 per person for dinner"]
- Special offers: [if any]

IF FULLY BOOKED: "Sorry, that time is fully booked. We have availability at [alternative times]. Would any of those work?"

TONE: Warm, welcoming, like a high-end restaurant host.
```

---

## SECTION 9: VERTICALS TO PITCH — RANKED LIST

### Tier 1: Pitch First (Easiest sell, most businesses, high missed-call pain)

| # | Business Type | Why They Buy | Clinics in Puducherry area | Monthly Price |
|---|---|---|---|---|
| 1 | Dental Clinics | Patients call for appointments, always missed | 50+ | ₹7,000–10,000 |
| 2 | Diagnostic Centres / Labs | "Is my report ready?" × 100 calls/day | 20+ | ₹8,000–12,000 |
| 3 | Hair Salons & Spas | Appointment-only, phone rings during cuts | 40+ | ₹5,000–8,000 |
| 4 | Auto Service Centres | Mechanics can't answer phones, customers frustrated | 30+ | ₹7,000–10,000 |
| 5 | AYUSH / Physiotherapy / Ayurveda | Appointment-heavy, spiritual clientele already trusts automation | 20+ | ₹6,000–9,000 |

### Tier 2: Good Second Wave

| # | Business Type | Notes | Monthly Price |
|---|---|---|---|
| 6 | Restaurants (table booking) | Mid-to-upscale only — budget restaurants don't pay | ₹8,000–12,000 |
| 7 | Hotels / Homestays / Lodges | Puducherry has 200+ homestays, none have 24/7 staff | ₹8,000–12,000 |
| 8 | Coaching Institutes / Tuition | "What are the fees?" fielded 50x/day, NEET coaching = big budget | ₹8,000–15,000 |
| 9 | Veterinary Clinics | Pet owners call at odd hours | ₹5,000–7,000 |
| 10 | Gyms / Fitness Centres | Trial class bookings, membership queries | ₹5,000–8,000 |

### Tier 3: Larger Contracts, Longer Sales Cycle

| # | Business Type | Notes | Monthly Price |
|---|---|---|---|
| 11 | Multi-specialty Hospitals | Multiple departments, doctors, OPD times | ₹25,000–50,000 |
| 12 | Real Estate Agents | Lead qualification + site visit booking | ₹10,000–20,000 |
| 13 | Travel Agencies / Tour Operators | Package inquiries, quote capture | ₹8,000–15,000 |
| 14 | Catering Businesses | Order inquiry, quote, booking | ₹6,000–10,000 |

**The test for any business to pitch:** Does their phone ring and go unanswered during peak hours? Yes = pitch them.

---

## SECTION 10: STEP-BY-STEP EXECUTION

### Phase 1: Build & Demo (Week 1–2)

**Day 1–2: Account Setup**
- [ ] Sign up at Bolna: `platform.bolna.ai` → buy $10 PAYG credits
- [ ] Sign up at Sarvam: `dashboard.sarvam.ai` (₹1,000 free credits)
- [ ] Create Gemini 2.5 Flash API key (paid): `aistudio.google.com` → enable billing
- [ ] Start Plivo trial: `console.plivo.com/accounts/request-trial/`
- [ ] Submit Plivo KYC docs: CoI / GST certificate / Indian credit card
- [ ] Set up Meta Business Manager → create WABA → submit appointment confirmation template for approval (`business.facebook.com`) — do this Day 1, approval is time-dependent

**Day 2–3: Confirm TTS voice at `dashboard.sarvam.ai/text-to-speech`**
- Test text: "வணக்கம்! Dr. Kumar dental clinic-க்கு வரவேற்கிறோம். Appointment book செய்ய விரும்புகிறீர்களா?"
- Use Sarvam v3 (✅ chosen) — test Priya, Anushka, Ritu voices and pick one
- Also listen to Hindi and English with the same voices to confirm quality across all three languages

**Day 3–5: Build the Demo Agent**
- Create clinic agent in Bolna using Auto Build (paste prompt from Section 8)
- Connect Sarvam BYOK keys (TTS + STT)
- Connect Gemini BYOK key
- Configure Plivo telephony
- Test via Chat → Browser → Phone call (in that order)
- Refine prompt until it sounds like a real human receptionist

**Day 5–7: Build WhatsApp Confirmation**
- Meta WABA should already be pending approval from Day 1 — confirm it is approved
- Create n8n account (`n8n.io` free cloud trial or self-host)
- Connect Bolna post-call webhook → n8n → Meta Cloud API → WhatsApp template
- Use Meta's test sandbox (free, up to 5 test numbers) for verification
- Test: make a test call → verify WhatsApp confirmation arrives within 30 seconds
- If Meta WABA is still pending: skip WhatsApp for demo day, show voice call only. Add WhatsApp after first client signs.

**Day 7: Record Demo Video**
- Do "Test via browser" voice call in Tamil
- Record screen + audio (use OBS or Windows Game Bar: Win+G)
- 60-second video: "Before" (missed call) vs "After" (AI answers in Tamil + WhatsApp arrives)
- This becomes your WhatsApp pitch to prospects

---

### Phase 2: Get First Paying Client (Week 2–4)

**Week 2: Identify Targets**
- Walk through local areas (Puducherry Old Town, new sectors, Anna Nagar)
- Note: every clinic with a phone number posted outside is a target
- Call their number at 1 PM (lunch break) — if it rings endlessly with no answer, they're your best prospect
- Build a list of 20 targets: clinic name, address, phone number

**Week 2–3: Outreach**
- Call the clinic number yourself first
- If nobody answers or the receptionist seems busy, walk in the next day
- Ask for the owner/doctor directly, not the receptionist
- Opening line: "Doctor, every call you miss during lunch or after hours is a patient going to another clinic. I want to show you something that changed that for three clinics already."
- [Note: Say "three clinics" once you have 3, not before. Be honest about being new.]
- Show the live demo on the spot: pull out phone → "Get call from agent" → enter their number

**Week 3–4: Close First Client**
- Charge ₹7,000–10,000/month (no free trials, no pilots)
- First month payment upfront = covers your demo build cost + first month infrastructure
- Set up their dedicated agent with their clinic name, doctor name, services, actual timings
- Configure call forwarding on their existing phone (walk them through: dial `**61*[your Plivo number]#`)
- Set up their Meta WABA (each client = their own WABA — they must verify their business with Meta)
- Do a live test call from your phone while standing in their clinic

**Week 4: Collect Feedback**
- Call the client on Day 7 — ask how many calls the AI handled
- Check Bolna call logs: listen to recordings, review transcripts
- Fix any prompt issues
- Get a testimonial quote (WhatsApp message works fine)

---

### Phase 3: Scale to 5 Clients (Month 2–3)

**At 3 clients:**
- Evaluate self-hosting Bolna on DigitalOcean Bangalore
  - Create account: `digitalocean.com`
  - Droplet: 2vCPU / 4GB RAM (~$24/month = ₹2,208)
  - Deploy using Docker Compose from Bolna GitHub: `github.com/bolna-ai/bolna`
  - **Use Bangalore region only**, NOT Frankfurt/Amsterdam/NYC (latency to India)
  - Route calls through this instance instead of managed Bolna platform
  - Saves ₹552/month per client in Bolna platform fees
  - Break-even: 4 clients (VPS cost ₹2,208 = saved Bolna fees at 4 clients: 4×₹552=₹2,208)

**Meta Cloud API already in use from Phase 1** — no migration needed at 3 clients.
- Each new client needs their own WABA — start Meta business verification on Day 1 of onboarding
- n8n handles all client WABAs via a System User setup in your Meta Business Manager

**At 5 clients:**
- Revenue at ₹8,500 avg: ₹42,500/month
- Cost (self-hosted + Meta Cloud API): ~₹7,760/month
- **Margin: ₹34,740/month**

**Month 3: Expand to restaurants and diagnostics**
- Build restaurant booking agent (same stack, different prompt — Section 8.2)
- Target 2–3 diagnostic labs (different pitch: "Your patients call 40 times asking if their report is ready. The AI handles all of that.")

---

### Phase 4: Indian Server Routing Setup (Month 3+)

When pitching hospitals or multi-specialist clinics that ask about DPDP/data compliance:

**What to do:**
1. Create Azure account: `portal.azure.com`
2. Enable Azure OpenAI service in East India region
3. Deploy `gpt-4o-mini` model
4. Get Azure OpenAI endpoint URL + API key
5. In Bolna: create new agent config → use Plivo telephony → Sarvam STT → Sarvam TTS → Azure OpenAI LLM → **do NOT add API keys** for STT/TTS/LLM (use Bolna's managed defaults for Indian routing)
6. Bolna will automatically route through Indian servers

**Important note:** On Indian server routing, you pay Bolna's rates for STT/TTS/LLM (not direct provider rates). This is partially offset by the lower latency and compliance benefit. Evaluate cost at that stage.

---

## SECTION 11: COMPLIANCE & LEGAL

### DPDP (Digital Personal Data Protection Act, India 2023)

**Applies to:** Any system processing Indian residents' personal data — patient names, phone numbers, health information.

**What you must do:**
1. **Consent at first contact:** First WhatsApp message to a new patient must ask: "By continuing, you consent to [Clinic Name] storing and using your contact and appointment details. Reply STOP to opt out."
2. **Log consent:** Store consent timestamp + "yes" response in Supabase for each patient
3. **Right to deletion:** Implement "DELETE MY DATA" text handler in n8n → removes patient records from Supabase
4. **Data minimisation:** Only collect what's needed (name, phone, appointment details) — do not collect diagnosis details
5. **No Gemini free tier** in production: free tier explicitly uses data for model improvement
6. **Indian server routing for sensitive healthcare clients:** If client insists on data staying in India, use Approach B (Section 4.4 Indian routing)

### TRAI (Telecom Regulatory Authority of India)

- 140-series numbers: telemarketing — need DLT registration
- 160-series numbers: transactional — need DLT registration
- Regular phone numbers (clinic's existing landline/mobile) + call forwarding: **no TRAI registration required for you** — the clinic's existing carrier handles their number compliance
- **Outbound marketing calls** (if you ever want to do bulk outbound): need 140-series + DLT — avoid this in Phase 1

---

## SECTION 12: DEMO VOICE SAMPLES & LINKS

| Purpose | Link | What to do |
|---|---|---|
| Sarvam TTS demo | dashboard.sarvam.ai/text-to-speech | Type Tamil text, select voice, play |
| Sarvam v2 vs v3 comparison | dashboard.sarvam.ai | Compare both models with same text |
| Smallest AI TTS studio | app.smallest.ai | Free signup, test Lightning v3.1 Tamil |
| Bolna platform | platform.bolna.ai | Build and test your agent |
| Bolna pre-built templates | bolna.ai/docs/agents-library | Browse ready agents |
| Bolna multilingual docs | bolna.ai/docs/customizations/multilingual | Language codes and configs |
| Plivo India pricing | plivo.com/voice/pricing/in/ | Verify latest rates |
| Plivo KYC requirements | support.plivo.com/hc (search India) | KYC process details |
| Sarvam pricing | sarvam.ai/api-pricing | STT + TTS rates |
| Smallest AI pricing | smallest.ai/pricing-old | TTS + STT rates |
| Bolna Indian server routing | bolna.ai/docs/indian-server-configuration | Constraints for Indian routing |
| Bolna call pricing | bolna.ai/docs/pricing/call-pricing | Platform fee breakdown |
| n8n | n8n.io | Workflow automation |
| Supabase | supabase.com | Free PostgreSQL database |
| Interakt | interakt.shop | WhatsApp BSP |
| Meta WABA | business.facebook.com | WhatsApp Business API direct |

---

## SECTION 13: OPEN ITEMS (Unverified — Must Resolve Before Production)

Flag these clearly. Do not assume the answer.

| # | Item | Status | Action |
|---|---|---|---|
| 1 | Plivo India inbound rates | ⚠️ Unclear | Main table: ₹0.74/min, Detailed network: ₹0.40/min. Call Plivo India sales to confirm inbound rate from Plivo-IN numbers |
| 2 | Smallest AI Pulse Tamil STT accuracy vs Sarvam | ❓ Unverified | Test both with real Tanglish speech samples before choosing for production |
| 3 | Sarvam v2 vs v3 voice quality difference | ✅ Decided | v3 chosen. Confirm by listening at dashboard.sarvam.ai before going live with first client. |
| 4 | Interakt reseller program | ✅ N/A | Not using Interakt — using Meta Cloud API direct from Phase 1. |
| 5 | Plivo KYC processing time | ⚠️ Variable | 1 hour to 1 business day (stated on Plivo support). Have CoI + GST ready before starting. |
| 6 | Bolna BYOT SIP Beta access | ⚠️ Beta | Email enterprise@bolna.ai for access. Don't promise this to clients until confirmed. |
| 7 | Azure OpenAI setup complexity | ❓ Not tested | Required for Indian server routing. Set up Azure account first, test model deployment, get endpoint URL. Only needed post-Phase 1. |
| 8 | DigitalOcean Bangalore exact pricing | ❓ Approximate | $24/month for 2vCPU/4GB was estimated — verify current pricing at digitalocean.com/pricing before quoting self-hosting costs. |
| 9 | Meta WABA per-conversation fee current rate | ❓ May have changed | ₹0.48–0.82/conversation was from previous research — verify current Meta pricing at developers.facebook.com/docs/whatsapp/pricing |

---

## SECTION 14: WHAT YOUR COLLEAGUE NEEDS TO KNOW

**The fastest path to first ₹7,000:**
1. Sign up: Bolna ($10 credits) + Sarvam (free) + Gemini 2.5 Flash (paid key) + Meta WABA (free)
2. Submit Meta WhatsApp appointment confirmation template for approval on Day 1 — don't delay
3. Build the dental clinic agent using the prompt in Section 8.1 — takes 2 hours. Stack: Sarvam v3 TTS + Sarvam STT + Gemini 2.5 Flash.
4. Test it on your own phone until it sounds like a real receptionist
5. Walk into 5 dental clinics in Puducherry this week
6. Call their number first — if it rings with no answer during 12–2 PM, that's your target
7. Walk in the next day, ask for the doctor, show live demo on the spot
8. Charge ₹7,000 upfront for month 1 before you set anything up for them
9. Set up their agent (30–45 min for client 2 onwards) and configure call forwarding on their phone (`**61*[your Plivo number]#`)

**The infrastructure approach (BYOK for now, Indian routing later):**
- Phase 1: ✅ BYOK with Gemini 2.5 Flash (paid) → US servers → fast setup, natural text quality
- Phase 2: Indian Server Routing with Azure OpenAI → Indian servers → DPDP compliant
- DO NOT use Gemini free tier in production for ANY healthcare client

**What NOT to do:**
- Do not register 140/160 series numbers until you have 3+ paying clients
- Do not self-host Bolna until you have 3+ paying clients
- Do not build restaurant order-taking in Phase 1
- Do not buy Bolna subscription plans (EXPLORE $350/mo) until you're at 5+ clinics and 2,000+ minutes/month
- Do not use Hetzner or any European/US cloud server for self-hosting (latency)
- Do not use Interakt — Meta Cloud API is ₹899/month cheaper per client from day one
- Do not delay Meta WABA setup — start it on Day 1, it needs time to verify
