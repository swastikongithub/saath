# Saath: CA-3 content (IA, ideation, task flows, wireframes)

This is the source text for the CA-3 Figma and FigJam files. Every screen and flow in Figma traces back to a section here.

**Evidence labels used throughout**

| Label | Meaning |
|---|---|
| **[RBI]** | Stated in the RBI discussion paper of 9 Apr 2026 (see `../research/secondary_research.md` §5) |
| **[Ev]** | Supported by the evidence in CA-1 or `secondary_research.md` (insight codes I-1 to I-6, quote numbers #n) |
| **[Decision]** | Our design decision, where the RBI paper is silent or where we chose between options. Every decision is a hypothesis to test. |
| **[Assumption]** | Not yet verified, such as technical feasibility. It must be checked before CA-4. |

No primary research was done for CA-3. Card-sort and paper-test results are **plans**, not findings.

---

## 0. Scope and product framing

**[Decision] Saath is a safety layer inside the senior's own bank or UPI app, not a separate app.**
- The RBI paper places both safeguards at the **payer's bank** **[RBI]**, so the check has to run where the payment is made.
- The brand in the wireframes is a fictional bank app, "Kosh Bank". No real bank, NPCI or GPay styling is used.

**Two sides, one system**
- **Senior side:** Mohinder (CA-2 primary persona, 72). Saath shows up in the normal payment flow and in a "Saath" section of the app.
- **Trusted-person side:** Arjun (CA-2 secondary persona, 38). He receives requests in **his own** UPI or bank app, which can be at a different bank. **[Assumption]** This cross-bank delivery is an open question in the RBI paper (Q9) and would need NPCI-level support.

**The rules Saath designs around**

| Payment | What happens | Basis |
|---|---|---|
| Merchant/shop QR, any amount | No friction | [RBI] exempts merchant payments from the hold |
| To a person, under ₹10,000 | No friction | [RBI] the threshold, plus [Ev] 98.5% of fraud value is at ₹10k or more |
| To a person, ₹10,000–₹50,000 | 1-hour hold, which the senior can cancel. The senior may *choose* to ask their person. | [RBI] Option 1 |
| To a person, above ₹50,000 | 1-hour hold **and** the trusted person must approve | [RBI] Option 2 (70+ and PwD). Combining it with the Option 1 hold is a [Decision]. |
| To a **saved safe payee** | No hold | [RBI] whitelisting is allowed. [Decision] **adding** a safe payee needs the trusted person's approval, because the paper warns that scammers will push victims to whitelist them. |

---

## 1. Information architecture

### 1.1 Senior side (inside Kosh Bank app)

```
Home
├── Pay  (scan QR · to contact · to UPI ID)
│   ├── Enter amount
│   ├── Review → PIN
│   │   ├── [≤ threshold or merchant] Paid
│   │   └── [> threshold] Payment paused (Saath)
│   │       ├── Waiting for Arjun   (timer: "you can cancel until 4:35 PM")
│   │       ├── Arjun approved → Paid
│   │       ├── Arjun stopped it → Money not sent
│   │       ├── No reply → Choose: wait · ask backup · bank call
│   │       └── Cancel payment
├── Saath  (bottom tab)
│   ├── My trusted people   (primary · backup)
│   │   ├── Add / Change  → 24h cooling period
│   │   └── Remove        → 24h wait + risk explanation
│   ├── Safe payees        (add needs approval)
│   ├── Paused payments     (live holds)
│   ├── Request history     (what was asked, who answered)
│   ├── Ask my person       (voluntary check for any payment)
│   └── How Saath works
├── History
└── Help
    ├── I think I'm being scammed → call 1930 / cybercrime.gov.in
    └── Language · text size
```

**Top-level navigation is a [Decision]:** four bottom tabs (Home, Saath, History, Help). The ui-ux-pro-max rule `bottom-nav-limit` sets a maximum of 5. Every icon has a text label.

### 1.2 Trusted-person side (inside the trusted person's own app)

```
Notification: "Papa wants to send ₹60,000 to a new person"
└── Request detail
    ├── Call Papa  (one tap)
    ├── Approve    → confirm with own UPI PIN / biometric
    ├── Stop payment → reason (optional) → Papa is told kindly
    └── Not sure → "Hold longer" (extends to max allowed)
Saath (menu entry)
├── People I look out for   (Papa · invitations)
├── Request history         (only requests, never balance)
├── My backup               (who covers when I can't)
└── Availability            (e.g. "In a meeting until 3 PM" → routes to backup)
```

### 1.3 Shared objects

| Object | Key attributes | Who sees what |
|---|---|---|
| **Request** | id, amount, payee (name as per bank, UPI ID), payee new/known, risk signals, status (waiting/approved/stopped/expired/cancelled), hold ends at, responder | The senior sees everything. The trusted person sees only this request. **[Decision]**, from principle 4 *see only what's needed* |
| **Payee** | verified name, UPI ID, first-paid date, safe (yes/no), added-by-approval | Senior; trusted person only inside a request |
| **Rule** | thresholds (₹10k / ₹50k), hold length (1h), trusted people (primary, backup), cooling period (24h) | Senior (read and change with cooling); trusted person sees that they are primary or backup |
| **Alert** | to (trusted person / backup / senior / bank), channel (push, SMS fallback, call), sent at, read at | System; shown as the request's timeline |

**Never visible to the trusted person [Decision]:** balance, statements, other payments, PIN or OTP, location.

### 1.4 Card sort: plan (not yet run)

- **Method:** open card sort on paper, 4–5 seniors (60+). Use a closed follow-up with 2 trusted persons.
- **Cards (14):** Paused payment · Trusted person · Backup person · Safe payee · Cancel payment · Ask before paying · Request history · Change trusted person · Report fraud · 1930 helpline · Text size · Language · How it works · Bank call-back.
- **Labels to test**, where seniors' words should beat ours:
  - "Saath" vs "Family check" vs "Second opinion"
  - "Trusted person" vs "My person" vs "Bharosemand"
  - "Paused" vs "On hold" vs "Waiting"
- **Output for CA-4:** a similarity matrix and a renamed IA. The current labels are placeholders.

---

## 2. Ideation

### 2.1 Eight rapid ideas (Crazy 8s, written form)

| # | Idea | Outcome |
|---|---|---|
| 1 | **Pause + trusted-person approval** inside the bank app for high-risk payments | **Kept**, as the core concept |
| 2 | **Standalone companion app** that watches the senior's payments | Rejected. It can't sit inside another app's payment flow, and it needs broad phone permissions, so it would feel like surveillance (I-4). |
| 3 | **Call-aware nudge:** "You're on a call with an unknown number while paying" | **Kept as a signal**, not a feature on its own. A dismissible warning fails when the scammer is coaching (I-2). [Assumption] Feasibility depends on OS permissions; Google's Nov 2025 pilot covers screen-sharing only. |
| 4 | **"Ask my person" button** the senior can use on any payment | **Kept**, as a voluntary, senior-led feature. It supports autonomy (I-4). |
| 5 | **Family co-signs every payment** | Rejected. It adds friction to ₹40 payments and recreates the "hand it over" workaround (#4, #5). |
| 6 | **Safe pot** (like Singapore Money Lock): savings locked from digital transfer | Parked for later; it covers FDs and savings. Out of CA-3 scope. |
| 7 | **AI listens to calls** and detects scam scripts | Rejected. It raises privacy concerns, is weak in regional languages, and can't be built in this course. |
| 8 | **Bank call-back** when the trusted person can't be reached | **Kept as the fallback** for no-reply. It borrows the human-interrupt pattern from the UK Banking Protocol. |

### 2.2 Four concept directions, scored

**Scale:** 1–5, where 5 is best. **These scores are our analytical judgement, not user data.** The paper test should challenge them.

| Criterion | A. In-app pause + person | B. Standalone app | C. Call-aware nudge only | D. Ask-my-person only |
|---|---|---|---|---|
| Stops a scam while the scammer is coaching | 5 | 2 | 2 | 1 |
| Keeps the senior in control (respect) | 4 | 2 | 5 | 5 |
| No friction on everyday payments | 5 | 3 | 4 | 5 |
| Fits the RBI proposal | 5 | 1 | 2 | 2 |
| Feasible to prototype and to build | 4 | 2 | 2 | 5 |
| **Total (of 25)** | **23** | **10** | **15** | **18** |

- **Chosen:** A as the core, with C as a risk signal inside A and D as a voluntary feature inside A.
- **Why not D alone:** a coached victim is told "do not tell anyone", so they won't press a button themselves (I-2). Saath must bring the person in automatically above the threshold.

### 2.3 Key decisions and rejected alternatives

| Decision | Alternatives rejected | Why |
|---|---|---|
| The system notifies the trusted person automatically above ₹50k | The senior chooses whether to tell | Isolation is the scam's weapon (I-2). It also removes the social cost of "telling": *the bank* asked, not him. |
| The trusted person approves with **their own UPI PIN or biometric** | A link or OTP sent to the trusted person | The scammer could ask the senior to read out an OTP, or could impersonate the son (Rakhi's case, I-5). |
| Approval screen nudges **"Call Papa first"** | Approve with one tap | A human conversation breaks the scammer's script. Approving still works without a call, but needs one extra confirmation. |
| One primary and one backup trusted person | Only one; or up to five as in UPI Circle | One fails when that person is busy (I-5). More than two dilutes responsibility. The RBI paper leaves this open. |
| No reply → the payment **stays paused**, then a bank call-back | Auto-release after the timer; auto-cancel | Auto-release lets the scammer simply wait. Auto-cancel is paternalistic, and a call-back keeps a human check. |
| Changing the trusted person: **24h cooling period, and the old person is told** | Instant change | [RBI] requires the 24h. Telling the old person is our addition, because scammers may ask the victim to swap in their own number. |
| Copy speaks to the coached senior: "Real police never ask you to send money" | A generic "Beware of fraud" | Principle 6 *designed for when the scammer is on the line*. |
| The hold timer is **in the senior's favour** ("You can cancel until 4:35 PM") | A countdown that pressures the senior | No time pressure on the senior's screens (plan §7). No ui-ux-pro-max match for timing; the fallback rule is WCAG 2.2.1 *Timing Adjustable*. |

---

## 3. Task flows

The flows are drawn in FigJam. Each one lists its steps; a ◇ marks a decision point.

**F1. Onboarding: Mohinder nominates Arjun**
1. Mohinder opens the Saath tab → "Add trusted person"
2. Choose from contacts → Arjun
3. See what Arjun **will and won't** see
4. Confirm with UPI PIN
5. Arjun is invited
6. ◇ Does Arjun accept?
   - Yes → Saath is active, and both are told
   - No reply in 48h → remind, or choose someone else [Decision]
7. Optional: add a backup person (same steps)

**F2. ₹600 at the shop (known merchant)**
- Scan QR → amount → PIN → Paid. **No Saath screen.** ◇ Merchant, or under ₹10k → skip.

**F3. ₹60,000 to a new payee**
1. Enter UPI ID → name check shows "Ramesh Traders, new person"
2. Amount → Review → PIN
3. ◇ Over ₹50k to a person → payment paused
4. Arjun is notified, and Mohinder sees "Waiting for Arjun · you can cancel until 4:35 PM"
5. Arjun opens the request
6. ◇ Arjun calls Papa? (recommended)
7. ◇ Arjun's decision:
   - Approve with his PIN → **Paid.** (The 1-hour hold still applies **[RBI]**; [Decision] approval ends the hold early.)
   - Stop → money not sent; Mohinder sees kind copy and a "what to do next" path

**F4. Arjun doesn't respond**
1. From F3 step 4, Arjun hasn't replied for 15 min [Decision: time to test]
2. → Backup (Meera, his sister) is notified
3. ◇ Does the backup reply?
   - Yes → as in F3 step 7
   - No reply before the hold ends → the payment **stays paused**. Mohinder chooses: keep waiting · request a bank call-back · cancel.
4. Bank call-back: the bank calls Mohinder's registered number and asks if anyone told him to pay. ◇ Bank verifies → release or stop.

**F5. "Digital arrest" call in progress (scam-coached)**
1. "CBI officer" on a video call tells Mohinder to transfer ₹3.8 lakh and tell no one
2. Mohinder enters the amount → PIN
3. ◇ Risk signals: over ₹50k · new payee · [Assumption] on a call with an unsaved number
4. Paused screen: **"Real police never ask you to send money. This payment is paused."** No action is needed from Mohinder.
5. Arjun is notified **automatically**, with "Papa may be on a call right now" shown on the request
6. Arjun calls Papa; the scammer's script is broken
7. ◇ Arjun stops it → Mohinder gets the 1930 helpline and cybercrime.gov.in, plus "You did nothing wrong" copy
   - If the scammer coaches Mohinder to change his trusted person → F6, where the 24h cooling period blocks it

**F6. Change or remove a trusted person**
1. Saath → My trusted people → Change
2. Choose a new person
3. ◇ Explanation: "The change starts in 24 hours. Arjun will be told."
4. PIN
5. Pending for 24h, with Cancel change available at any time
6. After 24h → the new person is invited (F1 step 5)
7. **Remove:** the same, plus a risk explanation and an easy way to turn Saath back on [RBI]

---

## 4. Wireframe specification

- **Frame:** 360 × 800 (Android baseline).
- **Grid:** 4-column, 16 px margins and 8 px gutters. [Decision]
- **Type:** Atkinson Hyperlegible. Body 18, title 24, display 32 for amounts; the minimum on senior screens is 16 [Ev] (plan §7: body at least 18sp).
- **Touch targets:** at least 48 dp; primary buttons 56 dp; at least 8 px between targets. These follow ui-ux-pro-max *Touch Target Size* and *Touch Spacing*.
- **Colour:** CA-3 is greyscale. Status is never shown by colour alone; every status has an icon and text (ui-ux-pro-max *Color Only*).
- **Destructive actions** ("Stop payment", "Remove person") get a confirmation step (ui-ux-pro-max *Confirmation Dialogs*).
- **Language:** English-first in CA-3, with a Hindi secondary line on the key Saath labels to test length. Punjabi is planned for CA-4.

### Screen list

| ID | Screen | Flow | Fidelity |
|---|---|---|---|
| S01 | Home | F2, F3 | lo + mid |
| S02 | Enter amount (new payee) | F3 | mid |
| S03 | Review & pay | F3 | mid |
| S04 | Paid ₹600 | F2 | mid |
| S05 | Paused: waiting for Arjun | F3 | lo + mid |
| S06 | Paused during a call (scam-coached) | F5 | lo + mid |
| S07 | Arjun stopped it: what next | F3, F5 | mid |
| S08 | No reply: choose next step | F4 | mid |
| S09 | Saath hub | F1, F6 | lo + mid |
| S10 | Change trusted person: 24h | F6 | mid |
| O01 | Add trusted person: what they see | F1 | mid |
| T01 | Lock-screen notification | F3 | mid |
| T02 | Request detail | F3, F5 | lo + mid |
| T03 | Confirm stop | F3 | mid |

The lo-fi page also shows **two alternative layouts for S05**, labelled A and B, with the reason for the choice. This shows iteration.

### Plan for the paper test, to run before CA-4

- **Who:** 2–3 seniors and 1 adult child.
- **Tasks:**
  - pay ₹600
  - send ₹60,000 to a new payee
  - find out when you can cancel
  - change your trusted person
- **What to record:**
  - task success
  - where they hesitate
  - which labels confuse them
  - a "felt in control" rating from 1 to 5
- **Ethics:** see the ethics section in the project plan. Never use real PINs or account details.
