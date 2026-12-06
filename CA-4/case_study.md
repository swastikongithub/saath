# Saath (साथ): bringing a trusted person into risky UPI payments

**A UX case study**
- **Author:** Swastik Singh
- **Course:** PID803 Product Design Studio-II
- **Instructor:** Shreeya Singh
- **Date:** December 2026

**Figma links**
- [Final UI and prototype](https://www.figma.com/design/GvwiRwPU2JIzElMLM31ote)
- [CA-3 wireframes](https://www.figma.com/design/MIkl8SybNEFmzPuJT2h5kw)
- [IA and flows board](https://www.figma.com/board/Ppv7a5vYitkbjBtmE4A2bH)

> **How to read this.** Every claim is tagged:
> - **[RBI]**: stated in the RBI discussion paper of 9 April 2026
> - **[Ev]**: backed by published evidence (CA-1, `research/secondary_research.md`)
> - **[Decision]**: a design choice, which is a hypothesis to test
> - **[Assumption]**: not yet verified
>
> **No usability test with users has been run yet** (see §8 and §11). The evaluation in this study is an expert review, and it is labelled as such.

---

## 1. Problem

Scammers in India increasingly use **"digital arrest"** calls. A fake police or CBI officer keeps an older person on a video call for hours, tells them to keep it secret, and pushes them to transfer lakhs "to keep the money safe".

- Fraud reports rose to **28 lakh cases worth ₹22,931 crore in 2025**, up from 2.6 lakh in 2021. **[Ev]** RBI DP, NCRP data
- Transfers above **₹50,000 are ~92% of fraud value**. **[RBI]**
- **1,03,488 senior citizens** reported financial cyber-fraud worth **₹4,005 crore** in 2025. **[Ev]** MHA, via press
- Victims include a retired banker, a GoI secretary and a professor. **Awareness alone doesn't stop it.** **[Ev]**

The RBI's April 2026 discussion paper proposes two safeguards:
- a **1-hour hold** on larger transfers
- for customers **aged 70+**, a **trusted person** who must approve transfers above ₹50,000 **[RBI]**

The paper defines the rule. It does not say **how a 72-year-old and his son should experience it**, which is the design gap this project works on.

## 2. Research

**Method: secondary (desk) research only.** No interviews or observation were conducted for this project.

The sources were:
- A published interview study: Shanmugasundaram (2024), with **17 seniors** in Tamil Nadu, CC BY 4.0.
- Press accounts from victims and their families (ThePrint, WBAY and others).
- Police and press descriptions of how the scam works.
- The RBI discussion paper.
- A scan of existing tools:
  - Truecaller fraud cover
  - Sanchar Saathi / Chakshu
  - the 1930 helpline
  - UPI Circle
  - Singapore's Money Lock
  - the UK Banking Protocol

**Personas (CA-2)** are **fictional composites** built from these sources:
- **Mohinder Pal Arora, 72**, a retired teacher in Jalandhar.
- **Arjun, 38**, his son in Pune.

Each persona point links back to a cited account.

## 3. Insights

| # | Insight | Source |
|---|---|---|
| I-1 | Seniors **already ask family** before risky payments. The workaround (handing over cards) protects money but removes independence. | [Ev] |
| I-2 | **Isolation is the scam's weapon.** A warning screen fails while the scammer is on the line telling the senior to ignore it. | [Ev] |
| I-3 | **Fear of irreversible mistakes** keeps seniors off UPI entirely ("There is no mobile app for me"). A visible undo builds confidence. | [Ev] |
| I-4 | Protection must **never feel like "you're too old for this"**. It must look like a second pair of eyes the senior chose. | [Ev] |
| I-5 | **The trusted person is a user too**: busy, in another city, and possibly impersonated themselves. No reply is the hardest case. | [Ev] |
| I-6 | Even aware, educated seniors get scammed, so **something must interrupt the transfer itself.** | [Ev] |

**How might we** let a senior pull in their chosen person before a risky payment, fast enough to beat a scammer's pressure, while keeping everyday payments instant and the senior in charge of their own money?

## 4. Tension

The core tension is **safety against dignity**.
- **Too little friction**, and a coached senior sends ₹3.8 lakh in minutes.
- **Too much friction**, and it becomes parental control. Seniors either quit digital payments (I-3) or feel humiliated (I-4).
- The trusted person faces a parallel tension: they must be **involved but not burdened**. They should see the request and nothing else.

Saath resolves this with four moves:
1. **Ignore the small stuff:** no friction below ₹10,000 or at shops.
2. **Pause, don't block:** a pause, not a block, with the senior able to cancel at any time.
3. **Bring the person in automatically** only where the money really is (above ₹50,000 to someone new).
4. **Show only the request**, never the balance.

## 5. IA and flows

**Product framing [Decision]:** Saath is a **safety layer inside the senior's own bank app** (a fictional "Kosh Bank"), not a separate app. The RBI places both safeguards at the payer's bank. **[RBI]**

**The rules as designed:**

| Payment | What happens | Basis |
|---|---|---|
| Shop / merchant QR | Straight through | [RBI] merchant exemption |
| To a person, under ₹10,000 | No friction | [RBI] threshold, [Ev] 98.5% of fraud value is at ₹10k+ |
| ₹10,000–₹50,000 to someone new | 1-hour hold, which the senior can cancel | [RBI] |
| Over ₹50,000 to someone new | Held until the trusted person checks it | [RBI] + [Decision] |
| Changing the trusted person | 24-hour cooling period, and the old person is told | [RBI] + [Decision] |

**IA:**
- **Senior side:** four tabs (Home, Saath, History, Help).
- **Trusted-person side:** inside their own app, it's a notification → Request detail → Call / Approve / Stop / Hold longer.
- **Shared objects:** Request, Payee, Rule, Alert.

**Six task flows:**
- F1 onboarding
- F2 ₹600 shop payment
- F3 ₹60,000 to a new payee
- F4 no reply
- F5 digital-arrest call in progress
- F6 changing the trusted person

The diagrams are on the [IA and flows board](https://www.figma.com/board/Ppv7a5vYitkbjBtmE4A2bH).

## 6. Key decisions and rejected options

**Concepts compared.** Scores are analytical judgement, not user data.

| Concept | Score /25 | Outcome |
|---|---|---|
| A. In-app pause + trusted person | **23** | **Chosen** |
| B. Standalone watchdog app | 10 | Rejected: it can't sit in the payment flow and feels like surveillance (I-4) |
| C. Call-aware nudge only | 15 | Kept only as a risk signal inside A: a dismissible warning fails under coaching (I-2) |
| D. "Ask my person" button only | 18 | Kept as a voluntary extra: a coached victim won't press it (I-2) |

**Key decisions:**

| Decision | Rejected alternative | Why |
|---|---|---|
| Notify the trusted person **automatically** above ₹50k | The senior chooses whether to tell | Isolation is the weapon (I-2). It also removes the social cost: *the bank* asked, not him. |
| The trusted person approves with **their own PIN** | A link or OTP | The scammer could ask the senior to read out an OTP (I-5). |
| The approval screen nudges **"Call Papa first"** | One-tap approve | A human conversation breaks the script. |
| **No reply → it stays paused**, then a bank call-back | Auto-release, or auto-cancel | Auto-release lets the scammer wait it out. Auto-cancel is paternalistic. |
| The timer is **in the senior's favour**: "You can cancel until 4:35 PM" | A countdown | No time pressure on the senior's screens (WCAG 2.2.1). |
| Copy is written for the coached senior: "Real police never ask you to send money" | "Beware of fraud" | It has to work while the scammer is on the line. |

## 7. UI

**Visual direction.** "A person, not a padlock": protection is shown as Arjun's face and name, never as a shield.

**Colour.** Two main colours plus one accent:

| Colour | Hex | Where |
|---|---|---|
| Bank navy | `#142A4D` | All main surfaces; chosen for trust |
| Ivory | `#F8F5EE` | All main surfaces |
| Saffron | `#F6A21E` | **Only** on the one main button per screen, with navy text at 6.8:1 |
| Red | `#B42318` | **Only** on "Stop payment" |

**Colour history:** teal was tried, then ink + cream + marigold; both were rejected during the project.

**Type:**
- **Fraunces** for headlines and money.
- **Atkinson Hyperlegible Next** for body text, because it was designed for low-vision readers.
- **Mukta** for Hindi.

**Sizes for older users:**
- 18 px body text, 16 px minimum
- 60 px buttons and 48 px+ touch targets
- WCAG AA contrast throughout (navy on ivory ≈ 13:1)
- a text label on every icon
- one filled main action per screen

**Logo: "two people, one S".** It's an S whose two ends are heads: the person paying and the person they trust.
- **Turned 180°, it's the same shape:** neither person is above the other.
- It reads at 16 px.
- Six concepts were rejected along the way, including a "shelter" mark that made the senior look dependent.

**Splash.** The logo animates its own story in about 3.8 s:
1. two dots appear
2. they step apart
3. they reach out and join into the S
4. the S makes a half turn and lands the same
5. the name rises in
6. a soft fade to Home

It plays once, and a tap anywhere skips it.

**Screens (15).**
- **Senior's main path:**
  - S00 Splash
  - S01 Home
  - S02 Enter amount
  - S03 Review
  - S05 Paused ("Your ₹60,000 is safe and waiting")
  - S07 Stopped
  - S04 Paid
- **Edge cases:** S06 Scam call in progress, S08 No reply, S09 Saath hub, O01 Add trusted person, S10 Change trusted person.
- **Trusted person:** T01 Lock-screen alert, T02 Request detail, T03 Confirm stop.

**Prototype.** Seven Figma flows. The main demo moves a request from Mohinder's phone to Arjun's and back.

## 8. Evaluation: expert review (not a user test)

**What was done.**
- **The method:** a heuristic review of all 15 screens against Nielsen's 10 usability heuristics and WCAG 2.2 AA, carried out on 6 Dec 2026.
- **The walkthrough:** the designer (me) went through all seven prototype flows.
- **Severity:** rated on Nielsen's 0–4 scale, as **expert judgement**.

**What was not done.** The planned usability test with 3 seniors and 2 trusted persons (script in `CA-4/usability_test_script.md`) **has not been run yet**. The review therefore has **no task-success, time-on-task or "felt in control" data**.

| # | Finding | Screen | Heuristic | Severity (0–4) |
|---|---|---|---|---|
| 1 | No way back to Home from Paused or Stopped: a dead end at the most stressful moment | S05, S07 | H3 User control and freedom | 3 |
| 2 | The button says **"Pay ₹60,000"**, but the money is held, not paid. The label promises something the system doesn't do. | S03 | H2 Match between system and the real world | 3 |
| 3 | The review screen says the money waits **"up to 1 hour"**, but the rule is that it **stays paused until Arjun replies** | S03 | H4 Consistency; H1 Visibility of system status | 3 |
| 4 | Overlapping avatars **hide initials** ("MP" reads as "MI") | S01, S09 | H8 Aesthetic design; legibility | 2 |
| 5 | The change starts "7 Dec at **3:48 PM**", but it's 3:35, so 24 hours later should be 3:35 PM | S10 | H4 Consistency | 2 |
| 6 | Atkinson Hyperlegible Next draws **slashed zeros** (₹50,ØØØ) in small text. It may read as "Ø". | Several | Legibility | 2: **left for the user test** |
| 7 | Some buttons lead nowhere in the prototype (History, Help, Call buttons, Approve, Hold longer) | Several | Prototype scope | 1: noted for testers |

## 9. Iteration

**Iteration 1, driven by the expert review on 6 Dec.** The before versions are kept in Figma ("Iteration 1 · BEFORE", to the right of row A).

| Finding | Before | After |
|---|---|---|
| 1 Dead ends | S05 and S07 had only Call / Cancel | A quiet **"Go to Home"** added; the payment stays paused |
| 2 Misleading label | "Pay ₹60,000" | **"Send ₹60,000 for Arjun's check"** |
| 3 Wrong rule on screen | "waits safely for up to 1 hour"; "cancel any time in that hour" | "**It is not sent until Arjun says yes.**" and "You can cancel it any time before it is sent." |
| 4 Clipped initials | Avatars overlapped by 10–12 px | The overlap is reduced to 2–4 px, so the initials are fully visible |
| 5 Wrong time | 3:48 PM | 3:35 PM |

Iteration 2 should come from the **user test**, not from more expert opinion.

## 10. What I'd do next

1. **Run the usability test** (script ready): 3 seniors + 2 trusted persons. Measure:
   - task success
   - time
   - errors
   - "felt in control" (1–5)
2. **Run the card sort** to rename labels in seniors' own words: "Saath" vs "Family check", "Paused" vs "On hold".
3. **Add Punjabi**, and have native speakers check the Hindi.
4. **Test the slashed zero** with seniors. If it confuses them, set small amounts in Fraunces.
5. **Design the missing screens:**
   - Approved
   - Hold longer
   - the backup person's view
   - the trusted person's availability ("In a meeting until 3 PM")
6. **Feasibility:**
   - **Cross-bank delivery** to a trusted person at another bank would need NPCI support. **[Assumption]**
   - **Call detection** depends on OS permissions. **[Assumption]**

## 11. Limitations

- **No primary research.** The insights come from one published study (n=17), press accounts and policy documents.
- **No user testing yet.** The evaluation is an expert review by the designer, who is not neutral. The findings show where problems are likely, not whether real seniors succeed.
- **Concept scores and severity ratings are analytical judgement**, not data.
- **The Hindi lines are drafts**, not checked by a native speaker.
- **The prototype is partial**: fixed amounts and some unlinked actions.
- **The logo has not been checked for trademark conflicts.**
- **The RBI paper is a discussion paper.** Thresholds and rules may change in the final regulation.
- **Saath is a fictional brand.** It is not affiliated with any bank, NPCI or UPI app.

---

*AI assistance (Claude) was used to help draft documents and build the Figma files, under the student's direction.*
