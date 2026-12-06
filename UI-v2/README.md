# Saath: UI v2 (high-fidelity redesign)

Figma: https://www.figma.com/design/GvwiRwPU2JIzElMLM31ote

This redesign of the 14 screens replaces the look of the CA-3 mid-fi wireframes. The CA-3 files are untouched and are still the CA-3 deliverable. This file is the start of CA-4 (final UI).

## Pages
- **00 · Foundations**
  - Design-language board: palette with roles, contrast ratios, type specimen, six screen rules
  - Variables: the "Saath tokens" collection
  - Text styles
  - Components: 27 Lucide icons, Button (Primary/Secondary/Quiet/Danger, with label, icon toggle and icon swap), StatusBar, TopBar, BottomNav (4 variants), Avatar (Arjun/Meera/Papa), ListRow, DesignNote
- **01 · Screens:** 390×844 frames, each with a design note beside it
  - Row A, Mohinder pays: S00 Splash (navy, stacked logo, goes to S01 by itself after 1.5 s; prototype start "Saath · demo"), S01 Home, S02 Enter amount, S03 Review, S05 Paused, S07 Stopped, S04 Paid ₹600
  - Row B, when things go wrong: S06 Scam call, S08 No reply, S09 Saath hub, O01 Add trusted person, S10 Change trusted person
  - Row C, Arjun's side: T01 Lock-screen alert, T02 Request detail (now with "Not sure? Hold it longer"), T03 Confirm stop sheet

- **02 · Brand:** the logo sheet "Saath · Logo", plus the `Saath mark` component.

## Logo (6 Dec)
- **Concept: "two people, one S".** Each half of the S ends in a head, so it shows the person paying and the person they trust.
- **Turned 180° it is the same shape.** Neither person sits above the other: a partner, not a ward.
- **No shield or padlock**, which fits the "a person, not a padlock" idea.
- **The name** is set as lowercase "saath" in Fraunces SemiBold, tracking −2%. The Hindi "साथ" is in Mukta SemiBold and appears only in the stacked lockup.
- **One colour only:** navy on light backgrounds, ivory on navy. Saffron is never used in the logo.
- **Sizes:** the smallest is 16 px. The app icon is a navy rounded square with an ivory mark.
- **Six rejected concepts** are shown on the sheet, each with its reason. They were sketched as SVG and compared at 16–200 px before one was chosen.
- **Before using it publicly,** run a trademark and image search. Similarity to existing logos has not been checked.

## Design direction
- **Concept:** "a person, not a padlock". Protection is shown as Arjun's face and name, never as a shield icon.
- **Colour:** two main colours plus one accent. Final choice, 6 Dec, picked from three options compared on page 01:
  - **Bank navy #142A4D** and **ivory #F8F5EE** do all the work. Cards are white; panels are #ECE7DC.
  - **Saffron #F6A21E** appears **only** on the one main button per screen, with navy text (6.8:1).
  - **Red #B42318** appears **only** on Arjun's "Stop payment" (white text, 6.6:1).
  - **Why navy:** it is ui-ux-pro-max's "traditional banking / trust" colour and familiar from Indian banks.
  - **Why saffron:** it is warm, Indian and unexpected, and clearly different from red, unlike coral.
  - **History:** teal on paper (v1), then ink + cream + marigold (v2), both rejected by the user.
- **Type:**
  - Fraunces for headlines and money; its zero has no slash
  - Atkinson Hyperlegible Next for body text, because it was designed for low-vision readers
  - Mukta for Hindi
- **Sizes for older users:** 18px body, 16px minimum, 60px buttons, 48px+ targets. One filled main action per screen.
- **The Paused screen** is the centrepiece. It says "You can cancel until 4:35 PM" and shows a safety-window bar, not a countdown.

## Skills used
- **design-taste-frontend**
  - Used: the palette deal, one button system, plain copy with a verb on every button, no captions, equal edges, no violet.
  - Not used: its website-only parts (hero deals, page gate, photos, motion). These screens are a mobile app in Figma, not a website.
- **ui-ux-pro-max:** touch targets, contrast, never colour alone, confirming destructive actions, a 4-tab bottom nav.

## What's changed from CA-3
- The real ₹ sign replaces "Rs".
- The "hold longer" option on T02 now exists.
- T01's date was corrected: 6 Dec 2026 is a Sunday.
- S06's time is now consistent (status bar 12:49, cancel until 1:49 PM).

## Still to do
- Have a native speaker check the Hindi lines on S01, S05 and S06.
- Small text in Atkinson Hyperlegible Next shows a slashed zero (₹50,000). This is the font's legibility feature. Test it with seniors; if it confuses them, set small amounts in Fraunces as well.
- Avatars use initials. Real photos would make it warmer, but none were generated, to save Figma AI credits.
- Prototype links (CA-4) are not wired yet.
