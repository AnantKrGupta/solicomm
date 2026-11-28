# Solicomm: Communication Beyond Talking — Complete Indian Startup Blueprint & Pitch Deck Master

> **Tagline:** *Communication Beyond Talking*  
> **Category:** Made-in-India Non-Contact 60 GHz RF Silent-Speech Smart Eyewear & Edge-AI Input Platform  
> **Target Audience:** Universal Everyday Users — Built for Anyone Who Can Use It (Students, Commuters, Creators, Professionals, Homemakers, Seniors & Speech-Impaired Citizens)  
> **Date:** 20 November 2026 | **Version:** 2.0 (India)  
> **Companion Deliverables:** [business-model-canvas.ppt](file:///C:/Users/anant/Desktop/COLLEGE/3rd_year/innov/Presentation/business-model-canvas.ppt) & [Opportunity Canvas.pdf](file:///C:/Users/anant/Desktop/COLLEGE/3rd_year/innov/Presentation/Opportunity%20Canvas.pdf)

---

## 1. Executive Summary & Brand Identity

### Vision & Mission
- **Vision:** Make silent, private, thought-speed human-to-machine and human-to-human communication effortless for **anyone in India and worldwide**—removing the bottleneck of slow typing and the social friction of talking aloud in public.
- **Mission:** Engineer stylish, lightweight, prescription-ready **Made-in-India** smart glasses powered by ultra-low-power 60 GHz RF micro-radar, 6-axis IMU motion cancellation, and local multilingual Edge-AI (English, Hindi, Hinglish & regional languages) so **anyone** can type, chat, study, work, and prompt AI at **180–200 WPM** without uttering a single audible sound.

### Brand Positioning & Elevator Pitch
- **Name:** **Solicomm** (*Soliloquy / Silent + Communication*) — *Communication Beyond Talking*.
- **Elevator Pitch (30 seconds):**  
  *"AI thinks in milliseconds, yet over a billion smartphone and laptop users are still trapped typing at 40 words per minute—or awkward talking out loud to voice assistants inside crowded Indian metros, cafés, hostels, and offices. **Solicomm** solves human input for everyone. Our lightweight (<38g), prescription-ready **Solicomm S1** smart glasses use non-contact 60 GHz micro-radar and a 6-axis IMU to read silent lip, jaw, and tongue articulation—with zero microphones, zero cameras, and zero sticky skin electrodes. Paired with local on-device AI decoding English, Hindi, and Hinglish in under 200 ms, anyone can text, study, code, or communicate privately at up to 200 WPM—including people with vocal cord or speech disabilities—starting at ₹14,999."*

### Core Thesis (Why India & Why Now, 2026–2027)
1. **Universal Everyday Bottleneck:** Whether you are a college student taking silent notes, a commuter replying on WhatsApp in a noisy metro, a developer prompting an AI agent, a trader or doctor in a high-noise floor, or a person with speech impairment—everyone needs fast, silent input.
2. **Voice Dictation Breaks in Indian Realities:** Loud traffic, multi-speaker households, shared PGs/hostels, and Hinglish code-switching make public audio dictation both socially awkward and inaccurate.
3. **Affordable Make-in-India Deep-Tech:** By combining single-chip 60 GHz Antenna-on-Package (AoP) radar (`BGT60TR13C`), off-the-shelf mobile/BLE silicon, and Indian eyewear + EMS manufacturing, Solicomm slashes silent-speech hardware pricing from **₹58,000+ ($699)** down to an accessible **₹14,999–₹19,999** mass-market tier.

---

## 2. Benchmark Teardown: The Subvocal Company (`subvocal.company`)

Before designing Solicomm from scratch, we benchmarked **The Subvocal Company** (`subvocal.company`), the US pioneer validating global investor and consumer appetite for RF silent-speech smart glasses.

### Observed Facts & Metrics (`subvocal.company`)
- **Founders & Backing:** Founded by Aarush Yadav (CEO) and Arnav Kumar (CTO), former Georgia Tech CS students; **Y Combinator Fall 2026 (YC F26)**; raised **~$1.3M (~₹11 Cr) pre-seed** from Y Combinator and Afore Capital.
- **Technical Pivot:** Initially prototyped with surface electromyography (sEMG) skin electrodes (similar to MIT Media Lab's *AlterEgo*), then pivoted to **non-contact RF sensing** embedded in glasses after encountering skin-sweat variance and placement friction.
- **Disclosed Performance & UX:**
  - Tracks subtle tongue, lip, and soft-palate movements via low-power RF reflections (no microphones or cameras).
  - Claims **>200 WPM** prototype throughput, **~5% Word Error Rate (WER)** in controlled open-text testing, and **<500 ms** early unoptimized latency.
  - Requires a **20-sentence calibration** per user.
  - Triggers via an external desktop keyboard shortcut (holding `Alt`), streaming RF telemetry to a companion app backed by cloud/edge inference.
- **Commercial Model:** Opened early-bird US pre-orders at **$499 (~₹42,000)** with a **$199 refundable deposit**, **$699 (~₹58,500+) list price**, targeting **Q1 2027** shipments (prescription lenses extra).

### Five Strategic Gaps Solicomm Exploits from India
| Gap in First-Gen Global RF Eyewear | How Solicomm Wins for Everyone |
|---|---|
| **1. Expensive ₹58,000+ ($699) Price** | **₹14,999 Early-Bird / ₹19,999 Retail:** Engineered around streamlined Indian EMS assembly and zero waveguide display bloat so everyday students, consumers, and families can afford it. |
| **2. US-English Only Focus** | **Multilingual Indian Edge-AI:** Trained natively on **English, Hindi, Hinglish**, and phased regional phonetics (Tamil, Telugu, Bengali, Marathi) so anyone can speak naturally. |
| **3. Desktop `Alt`-Key Lock-In** | **Temple Capacitive Tap + TinyML Wake Gate:** True phone-first and hands-free usage on WhatsApp, Instagram, Notes, or laptops while commuting or relaxing—no keyboard needed. |
| **4. Cloud Privacy & ~500 ms Latency** | **Strict Local On-Device Decoder (<200 ms):** Raw RF facial articulation never leaves the user's phone or laptop, complying cleanly with India's DPDP Act. |
| **5. Unproven Walking / Traffic Motion Filter** | **Hardware Co-Located 6-Axis IMU (`BMI270`):** Real-time adaptive NLMS filtering cancels metro/auto vibrations, walking footsteps, and head turns. |

---

## 3. Complete Technical & Hardware Architecture (From Scratch)

### End-to-End System Architecture

```text
+-----------------------------------------------------------------------------------+
|                        SOLICOMM S1 SMART GLASSES (<= 38g)                         |
|                                                                                   |
|  [60 GHz mmWave Radar AoP]      [6-Axis IMU]       [Temple Capacitive + Haptic]   |
|  (Infineon BGT60TR13C)          (Bosch BMI270)     (Tap-to-Talk & Silent Alerts)  |
|           |                           |                         |                 |
|           +-------------+-------------+-------------------------+                 |
|                         v                                                         |
|        [Nordic nRF5340 Dual-Core SoC + nPM1300 PMIC + 2x140mAh Temple LiPo]       |
|        - Cortex-M33 App Core: Chirp framing, IMU sync, TinyML AAD gate            |
|        - Network Core: Low-latency BLE 5.3 Isochronous / L2CAP CoC stream         |
+-----------------------------------------+-----------------------------------------+
                                          | Encrypted BLE 5.3 Link (<8 ms transport)
                                          v
+-----------------------------------------------------------------------------------+
|                COMPANION EDGE-AI ENGINE (Android / iOS / Windows / macOS)         |
|                                                                                   |
|  1. Signal Conditioning: Range-Doppler / micro-phase unwrap + IMU motion removal  |
|  2. Multilingual Phoneme Encoder: Streaming Conformer + CTC (~25 MB INT8)         |
|  3. 90-Second Personalization: Lightweight LoRA speaker-anatomy adapter           |
|  4. Context Beam Rescorer: Quantized local SLM (English + Hindi + Hinglish)       |
|                                         |                                         |
|         +-------------------------------+-------------------------------+         |
|         v                                                               v         |
|  [Universal BLE HID Virtual Keyboard]                  [Solicomm SDK & Voice Out] |
|  Works natively in WhatsApp, ChatGPT,                  Optional TTS voice output  |
|  Cursor, Docs, Mail, UPI notes, Slack                  for speech-impaired users  |
+-----------------------------------------------------------------------------------+
```

### Detailed Hardware Bill of Materials (BOM) & Make-in-India Cost Scaling

| Subsystem | Selected Component / Spec | Technical Role | Proto (10u) | Pilot (1k) | Scale (5k) | Mass (25k) |
|---|---|---|---|---|---|---|
| **RF Micro-Radar** | Infineon `BGT60TR13C` (60 GHz FMCW 1Tx/3Rx AoP) | Non-contact sub-millimeter lip, jaw & soft-palate phase tracking | ₹2,000 | ₹1,200 | ₹820 | ₹600 |
| **Motion Sensor** | Bosch `BMI270` 6-axis IMU | Cancels walking, metro vibration & head-nod artifacts | ₹235 | ₹120 | ₹88 | ₹68 |
| **Compute & BLE** | Nordic `nRF5340` Dual-Core Cortex-M33 SoC | Real-time SPI radar DMA, TinyML AAD gating & BLE 5.3 streaming | ₹715 | ₹435 | ₹325 | ₹260 |
| **Power Mgmt** | Nordic `nPM1300` PMIC + USB-C magnetic pogo | Ultra-low-power duty cycling, fuel gauge & fast charging | ₹295 | ₹165 | ₹118 | ₹88 |
| **Batteries** | Dual curved `140 mAh` LiPo cells (280 mAh total) | Balanced temple weight; 8–10 hr everyday mixed wear | ₹925 | ₹520 | ₹380 | ₹285 |
| **UX & Feedback** | Capacitive touch slider + LRA micro-haptic + optional bone-conduction pad | Discreet wake, confirmation pulse & private audio feedback | ₹795 | ₹450 | ₹320 | ₹245 |
| **Frame & Radome** | Indian-molded TR90 / titanium hinges + RF-transparent bridge windows | Stylish everyday eyewear (<38g); prescription (Rx) ready | ₹4,400 | ₹2,100 | ₹1,450 | ₹1,050 |
| **PCBs & EMS** | Rigid-flex 6-layer RF PCB + passives + Indian EMS test & calibration | Impedance-matched RF routing & automated end-of-line test | ₹11,800 | ₹3,100 | ₹1,900 | ₹1,350 |
| **Packaging & Case** | Protective charging pouch / magnetic dock + retail box | Daily carry protection & top-up power | ₹1,700 | ₹850 | ₹560 | ₹410 |
| **Pure BOM / Unit** | **Excludes NRE tooling (~₹55L)** | **Target Retail: ₹19,999 (Early Bird: ₹14,999)** | **~₹22,865** | **~₹8,940*** | **~₹5,961** | **~₹4,356** |

*\*Note: Including amortized Indian tooling, BIS testing amortization, fulfillment, and payment gateway fees (~₹1,560/unit at 1k pilot), landed Pilot COGS is **~₹10,500/unit**, scaling cleanly to **~₹5,500/unit landed COGS** at 10k–25k volume (~60%–72% gross margin at ₹14,999–₹19,999).*

### Software & AI Decoding Pipeline
1. **RF Frame Acquisition & Phase Unwrapping:** `BGT60TR13C` runs duty-cycled FMCW chirps (100–200 Hz active, 10 Hz low-power standby) focusing energy across a short 3–12 cm near-field cone covering lips, cheeks, jaw, and submental tongue base.
2. **IMU Ego-Motion Cancellation:** Synchronized 200 Hz `BMI270` vectors drive an adaptive NLMS filter to strip walking, commuter bumps, chewing, and head rotation from the complex radar IQ phase stream.
3. **TinyML Articulation Activity Detector (AAD):** A compact (<150 KB) on-glasses 1D-CNN separates deliberate silent speech from breathing, smiling, or yawning—slashing battery drain and false triggers.
4. **Multilingual Conformer + CTC Phoneme Decoder:** On the user's phone or laptop, a quantized **25 MB Conformer-CTC** model maps micro-Doppler & phase spectrograms to English, Hindi, and Hinglish phoneme lattices in **<120 ms**.
5. **90-Second LoRA Personalization:** During onboarding, any new user silently mouths **15 guided phrases (~90 seconds)** in their preferred language; a <2 MB personal **LoRA adapter** tunes locally to their unique jaw and facial geometry.
6. **Universal OS Input & Assistive Speech Mode:** Works immediately as a standard **Bluetooth HID Keyboard** in WhatsApp, Telegram, Gmail, Notes, ChatGPT, Cursor, or any app—plus a one-tap **"Speak For Me"** phone-speaker / bone-conduction mode for speech-impaired users during real-world conversations.

---

## 4. Market Opportunity & Competitive Positioning (India + Global)

### Market Sizing (TAM / SAM / SOM)
- **Grounded Industry Baseline:** Global Speech & Voice Recognition sits at **~$18B–$31B (2025–2026)** and Conversational AI / VUI at **~$17.8B–$21.9B (2025–2026)**, while Silent Speech Interfaces (SSI) are emerging across wearable AI peripherals, assistive speech, and noisy enterprise environments.
- **TAM (Global Productivity, Wearable AI & Assistive Input) — ~$22B–$30B (~₹1.8L–₹2.5L Cr).**
- **SAM (Serviceable Addressable Market — India + English/Hindi Global Diaspora) — ~₹14,500 Cr/year:**
  - *Everyday Mobile-First Consumers, Students & Knowledge Workers:* ~25M urban/semi-urban smartphone/laptop power users in India (plus global early adopters) × 20% wearable upgrade fit × ₹19,999 hardware + ₹1,999/yr Pro = **~₹11,000 Cr**.
  - *Noisy / Private B2B Teams (Healthcare, Finance, IT/BPO, Aviation, Manufacturing):* ~1M target enterprise seats × ₹24,000 blended ACV = **~₹2,400 Cr**.
  - *Assistive Speech-Impaired Citizens (India + Global):* ~500K literate users with laryngectomy, dysphonia, or vocal strain × ₹22,000 ACV = **~₹1,100 Cr**.
- **SOM (Serviceable Obtainable Market — 3-Year Target) — ~₹128 Cr Cumulative / Year-3 Run Rate:**
  - Year 1: 1,000 Founder units + Pro conversions (**~₹1.7 Cr**).
  - Year 2: 12,000 consumer + 2,500 B2B seats (**~₹27.5 Cr**).
  - Year 3: 50,000 consumer + 15,000 B2B seats (**~₹128 Cr**).

### Competitive Positioning Matrix

| Dimension | **Solicomm S1 (India)** | **The Subvocal Co. (US)** | **MIT AlterEgo** | **Wispr Flow / Voice Apps** | **Phone / Physical Keyboard** |
|---|---|---|---|---|---|
| **Who Can Use It** | **Anyone** (everyday users, pros, speech-impaired) | Tech/AI power users | Lab subjects | Quiet-room users | Everyone |
| **Sensing Modality** | **60 GHz RF + 6-Axis IMU** | Low-power RF | Sticky sEMG electrodes | Audio microphone | Touch / keys |
| **Indian Languages (Hindi/Hinglish)** | **Yes (Native Edge AI)** | US English focus | Small vocab | Cloud-dependent | Manual typing |
| **100% Silent & Private** | **Yes (Local <200 ms)** | Partial (<500 ms) | Yes | **No** (audible) | Yes (slow) |
| **Walking / Metro Motion Filter** | **Yes (6-axis IMU)** | Unproven | Moderate | Fails in traffic noise | Hard while walking |
| **Target Speed / Accuracy** | **180–200 WPM / <5% WER** | >200 WPM / ~5% WER | Small command set | ~150 WPM | 35–60 WPM |
| **Price** | **₹14,999 early / ₹19,999 retail** | ₹42,000 early / ₹58,500+ list | Not sold | ₹1,000+/mo SaaS | ₹0–₹15,000 |

---

## 5. Startup Essentials Checklist (Indian Startup Execution Plan)

### A. Incorporation, Government Schemes & IP
- **Entity Structure:** Register as **Solicomm Technologies Pvt. Ltd.** in India + obtain **DPIIT Startup India Recognition** (unlocking tax holidays, fast-track patent fee rebates up to 80%, and GeM procurement eligibility).
- **Non-Dilutive Grants to Stack:** Apply to **Startup India Seed Fund (SISFS)**, **MeitY TIDE 2.0 / SAMRIDH**, and **BIRAC BIG** (for the assistive vocal-impairment medical track).
- **Patent Portfolio (Months 1–4):** File 3 Indian Provisional + PCT-track patents covering: (1) Eyewear bridge/rim 60 GHz AoP antenna placement, (2) Co-located IMU + mmWave adaptive motion filtering, and (3) 90-second multilingual LoRA facial-RF adaptation.
- **Privacy Compliance:** Full compliance with India's **Digital Personal Data Protection (DPDP) Act**—transient local RF processing with zero raw biometric cloud storage.

### B. Regulatory & Certification Roadmap (India & Export)
- **WPC ETA (Wireless Planning & Coordination — Equipment Type Approval):** Required for Bluetooth 5.3 and unlicensed 60 GHz (57–64 GHz) short-range radar compliance in India.
- **BIS (Bureau of Indian Standards) CRS:** Mandatory electronics & LiPo battery safety registration (`IS 13252` / `IS 16046`) before mass Indian consumer sales.
- **SAR / RF Exposure Pre-Compliance:** Independent accredited lab report verifying <1 mW average radiated power (well within DoT/ICNIRP safe limits) published transparently to reassure everyday buyers.
- **Export Readiness (Phase 2):** FCC Part 15.255 (US) & CE RED (EU) when scaling internationally.

### C. Financial Model & 18-Month Pre-Seed Budget (₹2.5 Crore)

| Phase & Window | Budget | Key Deliverables & Exit Gates |
|---|---|---|
| **Phase 1: Benchtop & IP** (Months 1–4) | **₹30 Lakhs** (12%) | Infineon `BGT60TR13C` + `BMI270` dev rig, 50-hr English/Hindi/Hinglish dataset, <8% WER decoder, 3 Indian provisional patents filed. |
| **Phase 2: EVT/DVT & Beta** (Months 5–10) | **₹75 Lakhs** (30%) | Custom rigid-flex eyewear PCBs, <38g optical frames, Android/iOS/Desktop local app (<200 ms), SAR pre-compliance pass, **100-user Indian beta** (students, commuters, clinicians). |
| **Phase 3: Tooling, Certs & Launch** (Months 11–18) | **₹1.45 Crore** (58%) | Indian EMS DFM & injection molds (₹45L), BIS/WPC ETA/SAR certifications (₹18L), **1,000-unit Pilot Production** (₹45L), core team & viral India GTM (₹37L). |

#### Unit Economics & 3-Year Pro-Forma Projection (INR)
- **Blended Hardware ASP:** ₹19,999 retail (Year-1 blended with ₹14,999 Founder pre-order: **₹16,500**).
- **Pilot COGS → Scale COGS:** **₹10,500** at 1k pilot → **₹5,500** at 10k+ scale (**~60%–72% gross margin**).
- **Solicomm Pro SaaS:** **₹199/month (₹1,999/year)** for regional language packs, custom domain lexicons, encrypted multi-device sync, and AI workflow macros (~45% attach rate, 85% gross margin).
- **LTV : CAC:** Blended 3-Year Gross Profit/User ~**₹13,500** vs. Target Indian CAC ~**₹2,800** → **4.8:1 LTV:CAC**, **<4-month payback**.

| Financial Metric | Year 1 (Pilot Launch) | Year 2 (India Scale) | Year 3 (Pan-India + Export) |
|---|---|---|---|
| **Hardware Units Shipped** | 1,000 units | 12,000 units | 50,000 units |
| **Active Paid Pro / B2B Seats** | 450 seats | 8,000 seats (incl. 2.5k B2B) | 38,000 seats (incl. 15k B2B) |
| **Hardware Revenue** | ₹1.65 Cr | ₹22.80 Cr | ₹92.00 Cr |
| **SaaS, B2B & Rx Lens Revenue** | ₹0.15 Cr | ₹4.70 Cr | ₹36.00 Cr |
| **Total Revenue** | **₹1.80 Cr** | **₹27.50 Cr** | **₹128.00 Cr** |
| **Blended Gross Margin** | ~42% (Pilot) | ~63% | ~72% |

### D. Go-To-Market Playbook (Built for India & Everyday Adoption)
1. **Stage 1 — Viral Everyday India Demos (Months 4–8):** Shoot raw unedited videos of students and commuters silently typing WhatsApp replies and AI prompts inside crowded Delhi/Bengaluru/Mumbai metros and college canteens without speaking a word.
2. **Stage 2 — Accessible Founder Pre-Orders (Months 8–12):** Open 1,000 Founder units at **₹14,999** (**₹1,999 refundable UPI/card booking**) backed by campus tech ambassadors across IITs/NITs/IIITs and creator communities.
3. **Stage 3 — Optical Retail Try-Ons & Speech Clinics (Months 12–20):** Partner with Indian eyewear chains for prescription fitting and live try-on kiosks, plus speech-pathology clinics/NGOs for assistive deployment.
4. **Stage 4 — B2B Enterprise Fleets (Months 15–30):** Deploy noisy/confidential team pilots (₹999/seat/mo + volume hardware) across hospitals, trading desks, logistics hubs, and factories.

---

## 6. Verified Reference Copy of All 19 Canvas Blocks (≤ 80 Words Each)

> Every block below matches the exact text inside [business-model-canvas.ppt](file:///C:/Users/anant/Desktop/COLLEGE/3rd_year/innov/Presentation/business-model-canvas.ppt) and [Opportunity Canvas.pdf](file:///C:/Users/anant/Desktop/COLLEGE/3rd_year/innov/Presentation/Opportunity%20Canvas.pdf), verified programmatically to be strictly ≤ 80 words.

### A. Opportunity Canvas (10 Colourful Blocks — 32 to 54 Words Each)
- **Header:** `OPPORTUNITY CANVAS | MADE IN INDIA • FOR ALL` — **Solicomm: Communication Beyond Talking** — `Date: 20/11/2026 | Iteration: v2.0 (India)`
1. **Users & Customers (51 words):**
   - **Everyday Consumers:** Anyone using phones, laptops, or AI—students, commuters, creators, gamers, and homemakers.
   - **Working Professionals:** Office staff, engineers, doctors, and traders messaging privately in noisy or shared spaces.
   - **Speech-Impaired Users:** Anyone with vocal cord or throat issues needing effortless silent speech.
   - **Pan-India Reach:** Built for English, Hindi, Hinglish, and regional speakers.
2. **Problems (38 words):**
   - **Slow Typing:** Keyboards cap speed at 40 WPM and tire hands on phones.
   - **Awkward Voice Input:** Talking aloud in Indian metros, libraries, or offices leaks privacy and fails in noise.
   - **Voice Loss:** Speech-impaired citizens lack discreet everyday tools.
3. **Solutions Today (33 words):**
   - **Keyboards & Touchscreens:** Slow, two-handed, and distracting while moving.
   - **Voice Apps (Siri, Whisper):** Audible, unprivate, and broken in traffic or crowd noise.
   - **Global Prototypes (Subvocal, AlterEgo):** Expensive (₹58K+), sticky electrodes, or US-English only.
4. **Solution Ideas (54 words):**
   - **Solicomm S1 Glasses:** Stylish, <38g prescription-ready Made-in-India eyewear with zero mics or cameras.
   - **60 GHz RF + IMU Sensing:** Reads silent lip, jaw, and tongue motion accurately even while walking.
   - **On-Device Indian AI:** Decodes English, Hindi & Hinglish locally in <200 ms after 90-sec setup.
   - **Plug-and-Play:** Universal Bluetooth typing + optional private audio feedback.
5. **User Value (37 words):**
   - **4× Faster Input:** Type and prompt AI silently at 180–200 WPM anywhere.
   - **100% Privacy & Calm:** Works seamlessly in loud Indian traffic, metros, hostels, and offices.
   - **Inclusive Freedom:** Empowers everyday multitaskers and people with voice disabilities alike.
6. **Adoption Strategy (36 words):**
   - **Viral India Demos:** Live silent-typing videos on metros, campuses, Instagram, YouTube & LinkedIn.
   - **Accessible Pre-Orders:** ₹14,999 Early-Bird launch (₹1,999 refundable booking) + college ambassadors.
   - **Omnichannel Scale:** Online D2C, Indian optical chains, B2B pilots & speech clinics.
7. **User Metrics (46 words):**
   - **Quick Activation:** >85% finish 90-sec setup and hit <7% error on Day 1.
   - **Speed & Accuracy:** ≥180 WPM output, <5% WER, and <200 ms latency.
   - **Daily Habit:** ≥3.5 hrs daily wear and 2,000+ silent words/day per user.
   - **Love & Retention:** ≥70% 90-day retention and NPS ≥55.
8. **Business Problems (46 words):**
   - **Untapped India Scale:** Hundreds of millions of mobile-first Indian users stay stuck with slow typing and noisy voice apps.
   - **Price & Language Gap:** Foreign silent-speech wearables cost ₹55K+ and ignore Indian languages.
   - **IP First-Mover Edge:** Owning affordable RF + multilingual Edge-AI builds a global Make-in-India leader.
9. **Budget (India) (32 words):**
   - **Highlight:** Pre-Seed: ₹2.5 Cr (Startup India / Angels)
   - **M1–M4 (₹30L):** RF+IMU rig, Indian speech dataset & patents.
   - **M5–M10 (₹75L):** EVT/DVT glasses, local AI & 100-user beta.
   - **M11–M18 (₹1.45Cr):** Tooling, BIS/WPC & 1,000-unit launch.
10. **Business Metrics (41 words):**
    - **Launch Traction:** 1,000+ Founder units in Yr 1; ≥60% hardware gross margin (COGS → ₹5,500 at scale).
    - **Recurring SaaS:** ≥45% Pro attach (₹199/mo), LTV:CAC ≥4:1, and <3% monthly churn.
    - **Scale & Moat:** ≥40% B2B/optical conversion, BIS/WPC approval, and 3 Indian/PCT patents.

### B. Business Model Canvas (9 Blocks — 42 to 73 Words Each)
- **Header:** Designed for: `Solicomm (India)` | Designed by: `Solicomm Founding Team` | Date: `20/11/2026` | Version: `2.0`
1. **Key Partners (63 words):** Silicon Partners, Make-in-India EMS, Research & Clinics, Compliance & Grants, Ecosystems *(see PPT Slide 1 for full bullets)*.
2. **Key Activities (49 words):** Hardware R&D, Multilingual AI, Software & SDK, Scale Ops.
3. **Key Resources (42 words):** Hardware IP, Indian Speech Dataset, Edge AI Models, Team & Stack.
4. **Value Propositions (73 words):** For Everyone, Made for India, Private Edge AI, Everyday Comfort, Inclusive Impact.
5. **Customer Relationships (44 words):** Fast Onboarding, Community Hub, Care & Warranty, OTA Upgrades.
6. **Channels (47 words):** Direct D2C, Social & Campus, Retail Optical, B2B & Clinics.
7. **Customer Segments (57 words):** Everyday Consumers (Mass), Professionals & Teams, Assistive Users, OEM Partners.
8. **Cost Structure (59 words):** Hardware & EMS (~₹10,500 pilot → ₹5,500 scale), R&D & Data, Compliance & IP, Growth & Ops.
9. **Revenue Streams (55 words):** Hardware Sales (₹19,999 retail / ₹14,999 early-bird + Rx), Solicomm Pro (₹199/mo), B2B Enterprise (₹999/seat/mo), OEM Licensing.

---

## 7. Complete 14-Slide Pitch Deck Blueprint (PPT Ready)

Use this colour-coordinated slide-by-slide blueprint to build your final presentation deck. Recommend matching the exact colour palette from your Opportunity Canvas (`#0F172A` Navy header, `#2563EB` Blue, `#0891B2` Teal, `#059669` Emerald, `#F97316` Saffron accents on clean `#F8FAFC` / `#FFFFFF` cards).

### Slide 1: Title & Hook
- **Title:** **SOLICOMM** — *Communication Beyond Talking*
- **Subtitle:** India's First Non-Contact Silent-Speech Smart Eyewear — Built for Everyone
- **Metadata:** Made in India | Pre-Seed Innovation Pitch | 20 November 2026
- **Visual Spec:** Deep Navy (`#0F172A`) hero slide with stylized Rx glasses wireframe, cyan 60 GHz wave arcs near the mouth/jaw, and subtle Saffron-White-Green underline bar.
- **Speaker Notes:** *"Every era of computing had its signature input—keyboard, mouse, touchscreen. Yet in 2026, over a billion people still type with two thumbs at 40 WPM or talk awkwardly to voice apps in crowded metros. Meet Solicomm: Communication Beyond Talking."*

### Slide 2: The Problem — Why Typing & Voice Both Fail Everyday Users
- **Title:** **Stuck Between Slow Typing & Loud Voice Apps**
- **On-Slide Cards (Rose `#E11D48` Accent):**
  - **Slow Typing (35–45 WPM):** Hurts thumbs, needs screens, and slows down students, writers, and workers.
  - **Voice Fails in Public:** Awkward in metros, buses, classrooms, hostels, and open offices—leaks private chats and breaks in traffic noise.
  - **Language & Accessibility Gap:** Voice tools struggle with Hinglish/regional accents, while speech-impaired citizens lack discreet everyday devices.
- **Visual Spec:** 3-panel illustrated pain-point strip (Metro Commuter squinting at tiny keyboard | Café patron embarrassed speaking aloud | Student struggling in silent library).
- **Speaker Notes:** *"You shouldn't have to announce your private WhatsApp message or AI prompt to an entire metro coach just to avoid typing on a tiny glass screen."*

### Slide 3: Why Now & Global Validation (`subvocal.company`)
- **Title:** **Category Validated Globally — Ready for India Scale**
- **On-Slide Cards (Orange `#EA580C` Accent):**
  - **Global Proof (`subvocal.company`):** YC F26 startup raised ~$1.3M proving consumer appetite for RF silent-speech glasses at **₹58,500+ ($699)**.
  - **Why India Wins Now:** Single-chip 60 GHz radar + local smartphone NPUs + Make-in-India eyewear assembly cut cost by **3×**.
  - **5 Solicomm Differentiators:** ₹14,999 accessible pricing, English/Hindi/Hinglish Edge-AI, hands-free temple tap (no desktop hotkey), 6-axis walking IMU filter, and strict local privacy.
- **Visual Spec:** Split comparison card: `US Gen-1 ($699 / Cloud / English-Only / Desk Hotkey)` vs. `Solicomm India (₹14,999 / Local <200 ms / Multilingual / Anywhere)`.
- **Speaker Notes:** *"The Subvocal Company validated the physics and demand in Silicon Valley—but at nearly ₹60,000 and designed for desks in English. Solicomm is engineered from day one for everyone on the move across India and the world."*

### Slide 4: The Solution — Solicomm S1 Smart Glasses
- **Title:** **Solicomm S1: Speak Without Sound — Built for Anyone**
- **On-Slide Cards (Teal `#0891B2` Accent):**
  - **Zero Mics, Zero Cameras:** Looks and feels like everyday <38g prescription-ready glasses.
  - **60 GHz RF + 6-Axis IMU:** Tracks silent lip, jaw, and tongue motion accurately—even while walking or commuting.
  - **180–200 WPM in <200 ms:** Decodes English, Hindi & Hinglish right on your phone or laptop after one 90-second setup.
  - **Universal Plug-and-Play:** Works over Bluetooth in WhatsApp, ChatGPT, Docs, Gmail, or Cursor + optional voice-out mode.
- **Visual Spec:** Clean exploded hardware diagram pointing to Nose-Bridge 60 GHz AoP Radar, Temple Capacitive Slider, 6-Axis IMU, Dual 140 mAh Temple LiPo cells, and Rx Lens Mount.
- **Speaker Notes:** *"Whether you want to reply silently on WhatsApp during a lecture, dictate notes on a train, prompt AI, or speak through a phone speaker if you've lost your voice—Solicomm S1 fits seamlessly into daily life."*

### Slide 5: How It Works — Hardware & Local Edge-AI Pipeline
- **Title:** **From Silent Lip Micro-Motion to Text in <200 ms**
- **On-Slide Flow (4 Colourful Step Cards):**
  1. **60 GHz Micro-Radar (`BGT60TR13C`):** Captures sub-millimeter lip, jaw & tongue phase shifts non-contact.
  2. **6-Axis IMU Cancellation (`BMI270`):** Strips walking bounce, metro vibration & head turns in real time.
  3. **90-Sec Multilingual LoRA:** Adapts locally on-device to your unique facial shape & accent.
  4. **Local Conformer + HID:** Streams text privately over Bluetooth—nothing recorded, nothing sent to cloud.
- **Visual Spec:** Horizontal 4-stage pipeline diagram with icons, waveform → cleaned Doppler spectrogram → phoneme lattice → WhatsApp/IDE output bubble.
- **Speaker Notes:** *"Our secret sauce is the co-located IMU motion filter combined with a tiny 25 MB local AI decoder. Your facial data stays 100% on your own phone or laptop."*

### Slide 6: Make-in-India BOM & Unit Cost Curve
- **Title:** **Designed for ₹5,500 Scale COGS & Healthy Margins**
- **On-Slide Metrics (Amber `#D97706` + Green `#16A34A`):**
  - **Zero Expensive AR Optics:** Uses off-the-shelf high-volume radar, IMU & BLE chips—no $400 waveguide displays.
  - **Pilot Landed COGS (1k units):** **~₹10,500** → **~58%–63% Gross Margin** at ₹14,999–₹19,999.
  - **Scale Landed COGS (10k–25k units):** Drops to **~₹5,500/unit** via Indian TR90 molding & local EMS assembly (**>72% Gross Margin**).
- **Visual Spec:** Clean step-down waterfall bar chart (`Proto ₹22.9K` → `1k Pilot ₹10.5K` → `5k Scale ₹7.0K` → `25k Mass ₹5.5K` vs. `₹19,999 Retail`).
- **Speaker Notes:** *"Because we skip heavy projection optics and leverage Indian optical frame manufacturing, Solicomm achieves SaaS-like hardware margins right from our early production batches."*

### Slide 7: Everyday User Experience — Built for Anyone
- **Title:** **90-Second Setup. Works Everywhere You Type.**
- **On-Slide Storyboard (4 Cards):**
  1. **Unbox & Pair:** Pairs via Bluetooth in seconds to any Android, iPhone, Windows, or Mac.
  2. **90-Sec Calibration:** Mouth 15 short phrases in English, Hindi, or Hinglish—once.
  3. **Tap & Silent-Speak:** Light temple tap activates capture; silently mouth words naturally.
  4. **Instant Output + Feedback:** Text types directly anywhere; optional haptic/bone-conduction confirmation or phone speaker readout.
- **Visual Spec:** 4-panel colourful UI/lifestyle storyboard showing a student, commuter, doctor, and speech-impaired user each completing the same simple flow.
- **Speaker Notes:** *"You don't need to be an engineer to use Solicomm. If you can put on glasses and silently mouth a sentence, you can use it in under two minutes."*

### Slide 8: Who Uses Solicomm? Universal Market & Segments
- **Title:** **A Product for Everyone: Mass Consumers, Pros & Assistive Impact**
- **On-Slide Cards (Royal Blue `#2563EB` Accent):**
  - **Everyday Consumers (Mass):** Students, metro commuters, creators, gamers, homemakers & seniors texting, writing, and using AI faster.
  - **Professionals & Teams (B2B):** IT/AI workers, doctors, traders, factory & retail staff in noisy or private spaces.
  - **Inclusive Assistive Impact:** Non-invasive, dignified communication for vocal cord paralysis, throat surgery & speech-loss users.
  - **Market Size:** **₹1.8L+ Cr** Global Speech/Input TAM | **₹14,500 Cr/yr** India+Diaspora SAM | **₹128 Cr Yr-3 SOM**.
- **Visual Spec:** Concentric TAM/SAM/SOM graphic alongside 4 colourful user persona badges.
- **Speaker Notes:** *"Solicomm isn't gated to a niche geek segment. Every smartphone user types daily, and India's bilingual public spaces create massive pent-up demand for silent input."*

### Slide 9: Competitive Edge & Defensible Moat
- **Title:** **Why Solicomm Leads in Price, Privacy & Multilingual AI**
- **On-Slide Visual Matrix:** Compact comparison table (Solicomm S1 vs. Subvocal vs. MIT AlterEgo vs. Voice Apps vs. Keyboard across *Price*, *Languages*, *Walking Filter*, *On-Device Privacy*, and *Everyday Comfort*).
- **Moat Pillars:**
  - **3 Provisional Patents:** Bridge RF antenna geometry, IMU motion cancellation, and 90-sec LoRA adaptation.
  - **Proprietary Indian Dataset:** Hard-to-replicate English/Hindi/Hinglish silent-speech RF corpus.
- **Speaker Notes:** *"Software voice apps cannot defeat noisy traffic or office silence. Sticky electrodes fail in Indian humidity. And foreign RF glasses priced above ₹58,000 miss the entire Indian multilingual market."*

### Slide 10: Business Model & Unit Economics
- **Title:** **Accessible Hardware + Sticky ₹199/mo SaaS Flywheel**
- **On-Slide Cards (Forest Green `#16A34A` Accent):**
  - **Hardware:** **₹19,999 Retail** (₹14,999 Early-Bird; ₹1,999 booking) + ₹2,499–₹4,999 Rx optical lenses.
  - **Solicomm Pro (₹199/mo or ₹1,999/yr):** Regional Indian language packs, custom dictionaries, encrypted device sync, and AI workflow macros.
  - **B2B Enterprise (₹999/seat/mo):** Volume glasses + custom medical/finance/industrial vocabularies & SLA.
  - **Economics:** ~₹13,500 3-Yr Gross Profit/User vs. ₹2,800 CAC → **4.8:1 LTV:CAC**, **<4-month payback**.
- **Visual Spec:** Revenue split chart + Unit Economics KPI scorecard (`₹14,999 Early Bird | 63–72% Scale GM | LTV:CAC 4.8:1`).
- **Speaker Notes:** *"An accessible consumer entry price drives rapid volume, while high-margin Pro subscriptions, prescription lenses, and B2B fleets compound recurring revenue."*

### Slide 11: Go-To-Market & Omnichannel Adoption Strategy
- **Title:** **Campus Virality → D2C Pre-Orders → Optical Retail & B2B**
- **On-Slide Milestones (Violet `#7C3AED` Accent):**
  - **M1–M6 (Viral Proof):** Unedited silent-typing Reels & YouTube Shorts inside Indian metros, libraries, and college campuses.
  - **M7–M12 (Founder Drop):** 1,000-unit ₹14,999 pre-order campaign + college tech ambassadors across top campuses.
  - **Yr 2 (Retail & Clinics):** Partner with Indian optical retail chains for live try-ons/Rx fitting + speech-therapy clinics.
  - **Yr 2–3 (Enterprise & OEM):** B2B floor pilots + licensing RF modules to eyewear/XR brands.
- **Visual Spec:** 4-stage colourful roadmap timeline with unit & revenue milestones (`100 Beta` → `1,000 Founder` → `12K Scale` → `50K Units`).
- **Speaker Notes:** *"Eyewear sells best when people can both see it go viral online and try a frame on in person—so we combine creator-led D2C virality with Indian optical retail partnerships."*

### Slide 12: Engineering, BIS/WPC Compliance & Risk Plan
- **Title:** **Built Safely for India: Certification & Technical De-Risking**
- **On-Slide Cards (Magenta `#DB2777` + Indigo `#4F46E5`):**
  - **Regulatory First:** WPC ETA (60 GHz & BLE), BIS CRS (`IS 13252`/`16046` electronics & LiPo), and independent SAR safety publication (<1 mW avg radiated power).
  - **Data Privacy:** Strict India **DPDP Act** compliance—all facial RF decoding stays on the user's device.
  - **Core Risk Mitigations:** 6-axis IMU cancels walking noise; TinyML wake-gate ensures 8–10 hr battery; standard TR90 frame styling avoids social awkwardness.
- **Visual Spec:** 18-Month Gantt Bar (`M1–M4 Benchtop & IP` → `M5–M10 EVT/Beta` → `M11–M18 Tooling, BIS/WPC & Launch`) + Certification Badge Row.
- **Speaker Notes:** *"Consumer hardware lives or dies on safety certification and reliability. We budget WPC, BIS, and SAR compliance explicitly before cutting hard production molds."*

### Slide 13: 3-Year Financial Projections (INR)
- **Title:** **Path from ₹1.8 Cr Launch to ₹128 Cr Revenue in Year 3**
- **On-Slide Table & Chart:**
  - **Year 1:** 1,000 units | 450 paid seats → **₹1.80 Cr Revenue** (~42% pilot GM).
  - **Year 2:** 12,000 units | 8,000 paid seats → **₹27.50 Cr Revenue** (~63% blended GM).
  - **Year 3:** 50,000 units | 38,000 paid seats → **₹128.00 Cr Revenue** (~72% blended GM).
- **Visual Spec:** Clustered bar + margin line chart showing hardware + recurring SaaS compounding from Year 1 to Year 3.
- **Speaker Notes:** *"As Indian manufacturing scales from 1,000 to 50,000 units and recurring Pro and Enterprise seats compound, gross margin expands cleanly from 42% in pilot to 72% by Year 3."*

### Slide 14: Team, ₹2.5 Crore Pre-Seed Ask & Closing Vision
- **Title:** **Join Us in Building Communication Beyond Talking**
- **On-Slide Cards (Deep Navy + Tricolor Accent):**
  - **Founding Capabilities:** RF/mmWave Hardware & Firmware + Multilingual Edge-AI Speech Modeling + Consumer Product/GTM *(insert team member names & roles)*.
  - **The Ask — ₹2.5 Crore Pre-Seed (18-Month Runway):**
    - **₹30L (12%)** Benchtop RF+IMU Rig, Indian Dataset & 3 Patents (M1–M4)
    - **₹75L (30%)** EVT/DVT Glasses, Local AI App & 100-User Beta (M5–M10)
    - **₹1.45 Cr (58%)** Tooling, BIS/WPC Certs & 1,000-Unit Launch (M11–M18)
  - **Non-Dilutive Stack:** DPIIT Startup India + SISFS / MeitY TIDE / BIRAC grants.
- **Visual Spec:** Bold **₹2.5 Crore Allocation Donut Chart**, Founding Team cards, and **Solicomm — Communication Beyond Talking** closing tagline.
- **Speaker Notes:** *"We are raising ₹2.5 Crore in pre-seed capital alongside Startup India grants to take Solicomm from benchtop validation to BIS/WPC certification and our first 1,000 shipped glasses across India. Let's give everyone communication beyond talking."*
