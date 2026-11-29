# SOLICOMM S1 — Communication Beyond Talking

Everyday smart glasses that read your brain signals and use AI to decode the words you
intend to say, then type them out hands-free, privately on-device — with no mic or camera
needed.

> Student innovation project (pre-production concept) — Group 5 · 3F11 ·
> Thapar Institute of Engineering & Technology.

## Live

| What | Link |
|---|---|
| Product website | <https://anantkrgupta.github.io/solicomm/> |
| Interactive teardown — S1 (latest) | <https://anantkrgupta.github.io/solicomm/teardown-neuro.html> |
| Interactive teardown — S1 (earlier revision) | <https://anantkrgupta.github.io/solicomm/teardown-s1.html> |

## How it works

1. **THINK** — just intend to say the words: dry, non-contact EEG over Broca's area
   (left inferior frontal gyrus, 10–20 sites FT9/FC5) picks up word-formulation ~300 ms
   before you articulate.
2. **SENSE** — the 60 GHz radar tracks silent lip, jaw and tongue motion while the 6-DoF
   IMU strips walking and head movement.
3. **ON-DEVICE AI** — the ESP32-S3 decodes EEG + radar into words, privately on the frame.
   English · Hindi · regional languages.
4. **TEXT OUT** — the message is ready to send over BLE / Wi-Fi to any device; bone
   conduction can say it aloud. Nothing ever leaves the frame but text.

Key numbers: 3× faster than typing · no mic, camera or skin electrodes · < 38 g target ·
Li-Po 100–300 mAh · on-device private processing, no cloud listening.

## Repository contents

| File | Description |
|---|---|
| `index.html` | Product website (self-contained, three.js inlined) |
| `teardown-neuro.html` | Interactive 3D teardown — 14 parts, exploded views, X-ray, per-part details |
| `teardown-s1.html` | Interactive 3D teardown of the earlier S1 revision |
| `docs/Solicomm_Report_UTA025_Group5.docx` / `.pdf` | Full project report |
| `docs/Solicomm_Poster_UTA025_*.pdf` / `*.png` | Showcase poster (A2) + previews |
| `docs/Solicomm_Business_Model_Canvas.pptx` / `docs/bmc.pdf` | Business Model Canvas |
| `docs/Opportunity Canvas.pdf` / `docs/Solicomm_Opportunity_Canvas_v2.pptx` | Opportunity Canvas |
| `docs/Solicomm_Startup_Blueprint.md` | Full technical + business blueprint |

## Cost & roadmap

Cost structure: ₹15,550 per unit (hardware 9,500 · AI/ML & software 1,800 · manufacturing
2,250 · compliance 1,000 · packaging 500 · others 500).

₹2.5 Cr pre-seed over 18 months — Phase 1 (M1–4, ₹30 L): prototype, 50-hour dataset,
3 patents · Phase 2 (M5–10, ₹75 L): pre-production glasses under 38 g with on-device AI +
100 beta users · Phase 3 (M11–18, ₹1.45 Cr): tooling, BIS/WPC certification, first 1,000
units. Projection: ₹1.8 Cr (Y1, 1,000 units, 42% GM) → ₹27 Cr (Y2, 12,000, 63%) →
₹60 Cr (Y3, 30,000, 72%).

## Team

Group 5 · 3F11 — Anant Kumar Gupta (1024060022) · Ishank Sahu (1024060023) ·
Harsimran Singh Bawa (1024060006) · Amod Sachdeva (1024060013) · Siddharth Kakuru
(1024060020) · Ketan Gill (1024060036)

## Disclaimer

Solicomm S1 is a student pre-production design. Every number on the site is an
engineering target from our current poster and blueprint, not a shipped-product claim.
EEG sensing is wellness-grade and non-diagnostic.
