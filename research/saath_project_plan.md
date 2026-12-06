# Saath (working name): Project Plan for CA-3 and CA-4

**Pivot:** from the Group Project Bottleneck Detector (CA-1/CA-2) to a family-backed scam shield for elderly UPI users. The pivot is approved by the instructor.

## 1. One-line pitch

Designing the experience of a **"trusted person" safeguard** for elderly UPI users. The safeguard creates a calm pause at risky moments and brings a family member into the decision, without taking away the senior's control over their own money.

## 2. Why this problem (for the case study's "Background" section)

**Scale.** In 2025, 1,03,488 senior citizens filed financial cyber-fraud complaints worth about ₹4,005 crore. This is the MHA figure given in the Rajya Sabha, as reported by Asianet Newsable. Verify it against the original Rajya Sabha answer before quoting it.

**Mechanism.** Scams such as "digital arrest", fake KYC calls and fake officials work through three tactics:

- **Panic:** "your Aadhaar is linked to a crime"
- **Isolation:** "do not tell anyone"
- **Urgency:** "pay now or be arrested"

Generic warnings in apps don't break any of these.

**Policy moment.** In April 2026 the RBI published a discussion paper with two proposals:

- a one-hour cancellable delay on fast-payment transfers above ₹10,000
- a mandatory **trusted-person authentication** for customers aged 70 and above, and for persons with disabilities, on transfers above ₹50,000

Comments closed on 8 May 2026. No draft guidelines have been found yet, and the final scope is unclear. **The proposal defines the rule but not the experience, which is the gap this project fills.**

**Gap.** Desk research found no trusted-contact or senior mode in GPay, PhonePe or BHIM. Re-check this on each app's official help pages in Week 1.

> Framing for the CV: *"Designed the end-to-end experience for a trusted-person fraud safeguard for elderly UPI users, anticipating RBI's 2026 proposal."*

## 3. The core design tension (carried over from CA-2)

| Protect | vs. | Respect |
|---|---|---|
| Stop the payment before the money is gone | | The senior keeps control and dignity, and isn't treated as incapable |
| The trusted person can step in | | No ongoing monitoring of the senior's spending |
| Add friction at risky moments | | Don't slow down ₹40 sabzi payments |

CA-2's HMW already contained this tension ("…without making anyone feel monitored"). Name that link in the case study, because it shows your thinking developing across the course.

## 4. Users

- **Primary: the senior** (65+). Uses UPI for everyday payments, has low-to-medium digital confidence, and may prefer Hindi or a regional language.
- **Secondary: the trusted person.** Usually an adult child, often living in another city and busy at work. Sometimes a neighbour or sibling.
- **Antagonist (design around them):** the scammer, who is often *on the call while the payment happens* and coaching the victim.

## 5. Research sprint (Week 1): this comes before any design

The CA-1 rule is that the problem must be based on evidence, not assumptions. So start here.

| Method | Target | Output |
|---|---|---|
| Interviews with seniors | 5–6 (grandparents, neighbours, retired campus staff) | Quotes, current habits, past scam encounters |
| Interviews with adult children | 3–4 (relatives, faculty, campus staff) | How they help today, how much involvement they want |
| Contextual observation | 2–3 seniors making a *real small payment* (for example, to a shopkeeper) | Where they hesitate, who they ask, what they read |
| Competitor and analogue scan | GPay, PhonePe, BHIM, Paytm, a bank app; Truecaller; Sanchar Saathi / Chakshu; 1930 helpline; analogues: Apple Recovery Contact, Google Family Link, US banks' "Trusted Contact Person" | A matrix of what exists and what's missing |
| Policy reading | RBI discussion paper (April 2026) | Constraints: thresholds, 24h opt-out cooling period, opt-out rules |

Interview guides are in `interview_guide.md`.

> **Status (6 Dec 2026):** the desk research is done and written up in `secondary_research.md`, covering published senior interviews, victim accounts, the competitor scan, the RBI paper, insights and the HMW. Its §8 lists what is still open: short primary validation and observation.

**Synthesis outputs** (these also act as a bridge from CA-2):

- an affinity map
- 3–5 key insights
- an updated persona pair (senior and trusted person), **replacing** the CA-2 persona
- a refined problem statement and HMW

## 6. CA-3 deliverables

1. **Information architecture**
   - Two apps or modes: the **Senior side** and the **Trusted-person side**.
   - A sitemap for each, plus the shared objects: *Request*, *Payee*, *Rule*, *Alert*.
   - A **card sort** with 4–5 users to name the sections. Seniors' language beats designers' language.
2. **Ideation**
   - Crazy 8s or 3–4 divergent concepts. Possible directions:
     - (a) a feature inside an existing UPI app, as the RBI proposal implies
     - (b) a standalone companion app
     - (c) a call-aware nudge: "You're on a call with an unknown number while paying"
     - (d) an "ask my person" button the senior triggers themselves
   - Evaluate them against the tension in §3. Record the **rejected options and the reasons**, because reviewers look for that.
3. **Task flows.** Cover at least these:
   - Onboarding: the senior nominates a trusted person, and the trusted person accepts.
   - A ₹600 payment to a known shopkeeper: zero friction.
   - A ₹60,000 transfer to a new payee: pause, then a trusted-person check, then approve or decline.
   - The trusted person doesn't respond in time. Is the fallback a timeout, a second contact, or the bank?
   - A "digital arrest" call is in progress. This is the scam-coached case.
   - The senior wants to change or remove their trusted person: a 24h cooling period.
4. **Wireframes**
   - Low-fidelity for all the flows above, then mid-fidelity for the key screens.
   - **Do a quick paper or grey-box test with 2–3 seniors before CA-4.**

## 7. CA-4 deliverables

1. **Final UI**
   - Accessibility is the core of the work here, not polish:
     - body text at least 18sp
     - touch targets at least 48dp
     - WCAG AA contrast
     - Hindi and English plus one regional language
     - icons with text labels, never icons alone
     - no time pressure on the senior's screens
   - Use a **fictional brand**, not GPay, PhonePe, NPCI or a real bank's styling.
2. **Interactive prototype** (Figma). Link both sides so you can demo a request moving from the senior to the trusted person and back.
3. **Usability test.** 5 participants (3 seniors and 2 trusted persons). Measure:
   - task success
   - time on task
   - errors
   - a "felt in control" rating from 1 to 5

   Iterate once, and show the before and after.
4. **UX case study** (Behance, plus a PDF backup). Structure:
   1. Problem
   2. Research
   3. Insights
   4. Tension
   5. IA and flows
   6. Key decisions and rejected options
   7. UI
   8. Test results
   9. Iteration
   10. What I'd do next
   11. Limitations

## 8. Timeline (assumes about 4 weeks; adjust to the real deadlines)

| Week | Work | Output |
|---|---|---|
| 1 | Recruitment, interviews, observation, competitor scan, RBI paper | Raw notes and a competitor matrix |
| 2 | Synthesis, personas, problem statement, IA and card sort, ideation | **CA-3 part 1** |
| 3 | Task flows, wireframes, quick paper test | **CA-3 submission** |
| 4 | Final UI, prototype, usability test, iteration | — |
| 5 | Case study write-up and polish | **CA-4 submission** and portfolio |

## 9. Ethics and safety in research

- Get verbal consent and explain that participation is voluntary. Don't record anyone without permission.
- **Never** ask for or look at PINs, balances, account numbers or OTPs. Observe only small payments the person was already going to make.
- Some participants may have been scammed. Be gentle, let them skip any question, and don't blame. Share the 1930 helpline and cybercrime.gov.in at the end.
- Anonymise everyone in the case study (for example "S1, 72, retired teacher") and use photos only with permission.

## 10. Risks

- **The RBI's final rules may differ.** Frame the work as "designed around the April 2026 proposal" and state this in Limitations.
- **The scammer may coach the senior to approve or pressure the trusted person.** This is your hardest edge case, so treat it as a design highlight rather than hiding it.
- **Small sample.** 8–10 interviews give qualitative insight, not statistics. Say so in the case study.
