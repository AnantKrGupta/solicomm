# SOLICOMM S1·Neuro — Communication Beyond Talking

Silent-speech smart glasses with sensors over **Broca's area** and a decoder that runs
**entirely on the glasses**. No microphone. No camera. No cloud.

> Student innovation project (pre-production concept) — Group 5 · 3F11_5 ·
> Thapar Institute of Engineering & Technology.

## Live

| What | Link |
|---|---|
| Product website | <https://anant-kumar-gupta.github.io/solicomm/> |
| Interactive teardown — S1·Neuro (Broca-gated) | <https://anant-kumar-gupta.github.io/solicomm/teardown-neuro.html> |
| Interactive teardown — S1 (original) | <https://anant-kumar-gupta.github.io/solicomm/teardown-s1.html> |

## What it does

Silent speech → text in four stages, all on the frame:

1. **INTENT** — a left-temple neuro-pod (3 dry EEG contacts + fNIRS optodes over the left
   inferior frontal gyrus, 10–20 sites FT9/FC5) catches word-formulation ~300 ms before
   you articulate.
2. **SENSE** — the bridge 60 GHz FMCW radar reads silent lip, jaw and tongue motion;
   dual IMUs strip walking and head motion.
3. **DECODE — on the glasses** — a Cortex-M55 + Ethos-U55 microNPU runs the 25 MB INT8
   Conformer-CTC + your personal LoRA from 32 GB local storage. English · Hindi · Hinglish.
4. **OUTPUT** — types into any paired device as a plain Bluetooth keyboard (output-only
   radio); bone conduction speaks "Speak For Me" for users who cannot.

Engineered targets: < 200 ms end-to-end · 180–200 WPM · ≈ 46 g · 400 mAh → 10–12 hr ·
0 network calls (airplane-mode proof) · DPDP-safe, zero cloud biometrics.

## Repository contents

| File | Description |
|---|---|
| `index.html` | Product website (self-contained, three.js inlined) |
| `teardown-neuro.html` | Interactive 3D teardown of the S1·Neuro — 15 parts, exploded views, per-part BOM data |
| `teardown-s1.html` | Interactive 3D teardown of the original S1 design |
| `docs/Solicomm_Report_UTA025_Group5.docx` / `.pdf` | Full project report |
| `docs/Solicomm_Poster_UTA025_*.pdf` / `*.png` | Showcase poster (A2) + previews |
| `docs/Solicomm_Business_Model_Canvas.pptx` / `docs/bmc.pdf` | Business Model Canvas |
| `docs/Opportunity Canvas.pdf` / `docs/Solicomm_Opportunity_Canvas_v2.pptx` | Opportunity Canvas |
| `docs/Solicomm_Startup_Blueprint.md` | Full technical + business blueprint (BOM, costs, GTM, roadmap) |

## Bill of materials (est.)

₹30,375 proto (10 u) → ₹14,080 pilot (1k) → ₹7,789 scale (25k), excl. NRE tooling —
see the blueprint for the full subsystem breakdown.

## Team

Anant Kumar Gupta · Ishank Sahu · Harsimran · Amod Sachdeva · Siddharth · Ketan Gill

## Disclaimer

S1·Neuro is a student pre-production design. Every number on the site is an engineering
target from our current blueprint, not a shipped-product claim. EEG sensing is
wellness-grade and non-diagnostic.
