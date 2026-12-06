# Saath: CA-2 Persona & Empathy Map (one page)

| File | What it is |
|---|---|
| `saath_ca2_persona_empathy_map.html` | The page: A4 landscape, ready to print |
| `saath_ca2_persona_empathy_map.pdf` | PDF export, exactly 1 page |

## What's on the page

- **Primary persona.** Mohinder Pal Arora, 72, a retired teacher in Jalandhar. The section covers his goals, frustrations, behaviours and workarounds.
- **Secondary persona (the trusted person).** Arjun Arora, 38, his son in Pune.
- **Empathy map** of one scenario: a fake "CBI" video call demanding ₹3.8 lakh and secrecy. It has four parts (Says, Thinks, Does, Feels) and a strip of pains and gains.
- **Insight and How-Might-We**, which carry the work forward into CA-3.

## Evidence

The personas are **fictional composites**. Small grey codes such as `S2` or `F1` link each point to a documented account in the CA-1 report (§12), which draws on:

- a published interview study with 17 seniors (CC BY 4.0)
- ThePrint (2025)
- WBAY (2025)

All quotes on the page are illustrative and are labelled that way.

## Design

The design follows the ui-ux-pro-max recommendation for trust-sensitive fintech aimed at older users:

- **Colours:** calm blue `#0369A1` with ink `#0C4A6E`, green for gains, red for pains.
- **Type:** Atkinson Hyperlegible, a typeface designed for low-vision readers. It loads from Google Fonts; when offline, the page falls back to Segoe UI.
- **Graphics:** inline SVG icons and avatars, with no emoji and no images.

## Exporting to PDF

In Chrome or Edge, press Ctrl+P and set:

- Destination: Save as PDF
- Layout: Landscape
- Margins: None
- Background graphics: on

Or use headless Edge (adds a short delay so the font loads):

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --disable-gpu --no-pdf-header-footer --virtual-time-budget=5000 `
  --print-to-pdf="$PWD\saath_ca2_persona_empathy_map.pdf" "file:///$($PWD -replace '\\','/')/saath_ca2_persona_empathy_map.html"
```
