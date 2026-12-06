# Saath (साथ): a trusted-person scam shield for older UPI users

**Saath** ("together" / "with") is a concept design for India's UPI payments. Before an older person sends a big payment to someone new, a person they trust (a son, a daughter) sees it and can check it with them. Small payments to known shops go straight through.

It is designed around the **RBI discussion paper of April 2026**, which proposes a mandatory "trusted person" for customers aged 70+ on transfers above ₹50,000. The paper doesn't say how that should work for people, and Saath is one answer.

> Student project for **PID803 Product Design Studio-II** by Swastik Singh. Instructor: Shreeya Singh.
> Saath is a **fictional brand**. It is not affiliated with any bank, NPCI or UPI app.

![Saath final screens](UI-v2/saath_final_screens.png)

## Design in Figma

| What | Link |
|---|---|
| **Final UI, logo and clickable prototype** (UI v2) | https://www.figma.com/design/GvwiRwPU2JIzElMLM31ote |
| CA-3 wireframes (lo-fi and mid-fi) | https://www.figma.com/design/MIkl8SybNEFmzPuJT2h5kw |
| CA-3 board: IA, ideation, task flows | https://www.figma.com/board/Ppv7a5vYitkbjBtmE4A2bH |

**To try the prototype,** open UI v2 → page **01 · Screens** → flow **"Demo · both sides"** → ▶ Present, with the device set to iPhone 13/14. The demo shows:
1. the splash
2. Mohinder sends ₹60,000 to a new payee
3. the payment pauses
4. press **A** to switch to Arjun's phone
5. Arjun stops the payment
6. Mohinder sees "Stopped"

## How the rules work (as designed)

| Payment | What happens |
|---|---|
| To a shop / merchant | Goes straight through |
| Under ₹10,000 | No friction |
| ₹10,000 – ₹50,000 to someone new | A 1-hour hold the sender can cancel |
| Over ₹50,000 to someone new (70+) | The trusted person must check it |
| Changing the trusted person | A 24-hour cooling period |

## Repository map

| Folder | Contents |
|---|---|
| [`CA-1/`](CA-1/) | Problem discovery report (HTML + PDF) |
| [`CA-2/`](CA-2/) | Paired persona and empathy map (HTML + PDF) |
| [`CA-3/`](CA-3/) | IA, ideation, task flows and wireframes: written source for the Figma files |
| [`UI-v2/`](UI-v2/) | Notes on the hi-fi redesign, plus [all final screens](UI-v2/saath_final_screens.png) |
| [`CA-4/`](CA-4/) | Case study ([PDF](CA-4/case_study.pdf), [text](CA-4/case_study.md), [images](CA-4/case_study_images/)), prototype guide, test script |
| [`brand/`](brand/) | Logo sheet (PDF/PNG) and the mark as SVG |
| [`research/`](research/) | Project plan, interview guides, secondary research synthesis |

## Design system at a glance

- **Colour:**
  - bank navy `#142A4D` and ivory `#F8F5EE`
  - saffron `#F6A21E` only on the one main button per screen
  - red `#B42318` only on "Stop payment"
- **Type:**
  - Fraunces for headlines and amounts
  - Atkinson Hyperlegible Next for body text, because it was designed for low-vision readers
  - Mukta for Hindi
- **For older eyes and hands:**
  - 18 px body text
  - 60 px buttons
  - 48 px+ touch targets
  - WCAG AA contrast
  - text labels on every icon
  - no countdowns on the senior's screens
- **Logo, "two people, one S":** an S whose two ends are heads. It looks the same upside down, because neither person is above the other.

## Research integrity

- Every design claim is labelled **[RBI]** (from the RBI paper), **[Ev]** (evidence), **[Decision]** (a design hypothesis) or **[Assumption]**.
- Personas are **fictional composites** built from published, cited accounts.
- No primary research has been faked. CA-4's evaluation is an **expert review** by the designer. The usability test with users is **planned, not yet run**.

## Status

- **Done:** CA-1, CA-2, CA-3, CA-4 (final UI, logo, splash animation, prototype, expert review, iteration 1, and the case study in [`CA-4/case_study.md`](CA-4/case_study.md)).
- **Open:** the usability test with 3 seniors and 2 trusted persons. The script is ready; results will be added only once they are real.

---

AI assistance (Claude) was used to help draft documents and build the Figma files, under the student's direction.
