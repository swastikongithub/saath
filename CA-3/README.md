# Saath: CA-3 (IA, Ideation, Task Flow, Wireframes)

CA-3 is two Figma files, plus a written source document in this folder.

| What | Where |
|---|---|
| IA sitemaps, shared objects, card-sort plan, ideation (8 ideas, concept scoring, decisions), task flows F1–F6 | FigJam: https://www.figma.com/board/Ppv7a5vYitkbjBtmE4A2bH |
| Cover and foundations (tokens, text styles, components); lo-fi page; mid-fi wireframes (14 screens with notes) | Figma Design: https://www.figma.com/design/MIkl8SybNEFmzPuJT2h5kw |
| All CA-3 content in writing; every Figma screen traces back to it | `saath_ca3_content.md` |

## What's in the Figma files

**FigJam board**
- **IA 1:** senior side.
- **IA 2:** trusted-person side.
- **IA 3:** shared objects: Request, Payee, Rule, Alert.
- **Card-sort plan.** It has not been run; it is shown as a plan.
- **Ideation:**
  - eight ideas, marked kept, parked or rejected
  - a scoring table for four concepts, A to D
  - a table of key decisions and rejected alternatives
- **Task flows:**
  - F1: onboarding
  - F2: ₹600 shop payment
  - F3: ₹60,000 to a new payee
  - F4: no reply
  - F5: digital-arrest call
  - F6: changing the trusted person

**Design file**

The Starter plan allows only three pages, so the file uses three:

- **00 · Cover, Foundations & Components**
  - Variables: the "Wireframe tokens" collection with colour, spacing, radius and size.
  - Text styles: Senior, Hindi and Doc.
  - Components: 18 icons, Button (Primary/Secondary/Danger), StatusBar, AppBar, ListRow, BottomNav (4 variants), Note.
- **01 · Lo-fi**
  - Six grey-box screens.
  - Two layouts for the Paused screen: S05 A (rejected) and S05 B (chosen), with the reason.
- **02 · Mid-fi wireframes**
  - Row A, the senior's main path: S01 Home, S04 Paid ₹600, S02 Enter amount, S03 Review, S05 Paused, S07 Stopped.
  - Row B, edge cases and settings: S06 Scam call in progress, S08 No reply, S09 Saath hub, O01 Add trusted person, S10 Change trusted person.
  - Row C, the trusted person: T01 Notification, T02 Request detail, T03 Confirm stop.

## Evidence integrity

Every claim in the files carries one of these labels:

| Label | Meaning |
|---|---|
| **[RBI]** | Stated in the RBI paper |
| **[Ev]** | Backed by CA-1 or the secondary research |
| **[Decision]** | Our design choice: a hypothesis to test |
| **[Assumption]** | Not yet verified |

Other honesty notes:
- The concept scores are **analytical judgement**, not user data.
- **No primary research** was done for CA-3.
- The card sort and the paper test are **plans**, not results.

## Before submitting

1. **Export PDFs.**
   - In Figma, select the frames on each page, then **File → Export frames to PDF**.
   - In FigJam, use **File → Export → PDF**.
2. **Check the Hindi.** Ask a native speaker to check the lines on S01, S05 and S06. They are drafts.
3. **Run the paper test** if you can: 2–3 seniors and 1 adult child, using the lo-fi screens. The tasks are in `saath_ca3_content.md` §4. The results would turn several [Decision] labels into evidence for CA-4.
4. **Optional:** run the card sort and rename the IA labels.

## Known limitations

- Amounts use "Rs" because the original Atkinson Hyperlegible font may not include a ₹ glyph. Check this for CA-4, or switch to Atkinson Hyperlegible Next.
- The font draws zero with a slash (0 looks like Ø). This is a legibility feature: it keeps 0 and O apart.
- On 6 Dec, T02 gained the "Not sure? Hold it longer" text action, and T01's date was corrected to Sunday, 6 December.
- The icons are simple hand-drawn wireframe SVGs. Figma's AI icon generator wasn't used, to avoid spending AI credits.
