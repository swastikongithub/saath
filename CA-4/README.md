# Saath: CA-4 (Final UI, Prototype, Usability Test, Case Study)

Figma file: https://www.figma.com/design/GvwiRwPU2JIzElMLM31ote (pages 00 Foundations, 01 Screens, 02 Brand)

## Status

| # | Deliverable | Status |
|---|---|---|
| 1 | Final UI | **Done.** 15 hi-fi screens, logo, splash. Notes: `../UI-v2/README.md` |
| 2 | Interactive prototype | **Done.** See below |
| 3 | Usability test (3 seniors + 2 trusted persons) | **Kit ready; you run it.** Script: `usability_test_script.md`. Results: `usability_results.csv` |
| 4 | Iteration, before and after | Waiting for test results |
| 5 | UX case study (PDF, optional Behance) | Waiting for test results; written from real data only |

Your teacher's additions are done (6 Dec):
- the **logo** (02 · Brand)
- the **splash screen** with animation (S00a → S00)

## Prototype

Open 01 · Screens, choose a flow in the right panel, and press **▶ Present**. Use device **iPhone 13 / 14 (390×844)**.

| Flow | Starts at | What it shows |
|---|---|---|
| Demo · both sides | Splash | The splash animation, then Home → Pay UPI ID → Review → **Paused**. Press **A** to switch to Arjun's phone → Open → **Stop payment** → Confirm → back to Papa: **Stopped**. Press **H** for Home. |
| Tasks 1–2 · Home | S01 | Pay the shop ₹600 (Scan QR or Sharma row → Paid), and the ₹60,000 path |
| Task 3 · Change trusted person | S09 | Meera → Change → Confirm |
| Task 4 · Arjun gets the alert | T01 | Open → Request detail → Stop → Confirm |
| Extra flows | S06, S08, O01 | Scam call, no reply, onboarding |

**Splash animation (logo play):** the storyboard is above row A, frames S00·1 to S00·6, with S00 as the rest state. It runs about 3.8 s, plays once, and a tap anywhere skips it.
1. Two dots appear side by side: two people.
2. They step apart to opposite corners.
3. Each reaches out, and their bodies join in the middle to make the S. A soft ring pulses.
4. The S makes a half turn and lands as exactly the same shape: equal partners.
5. "saath" rises in, then साथ and the tagline.
6. After a 0.7 s rest, a soft fade to Home.

The shrink-into-the-card exit was removed on 6 Dec because it looked odd.

It uses Smart Animate.

**Not linked yet (no screen exists):**
- History and Help tabs
- call buttons
- Share receipt
- Ask the bank
- Approve / Hold longer on Arjun's side

Build these only if testing shows they're needed.

## What you need to do next

1. **Run the test.** Use the script, and record results in the CSV (or on a printout).
2. Send me the filled CSV, plus any quotes.
3. I'll fix the top 2–3 problems (keeping the before and after side by side) and write the case study from your data.
