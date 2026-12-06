# Saath: Secondary Research Synthesis (Week 1)

Compiled on 6 December 2026. This document covers the research sprint in `saath_project_plan.md` §5.

> **Research integrity note.** This is **secondary (desk) research**: published interviews, press reports, official documents and product documentation. No one was interviewed or observed for this document.
> - The senior voices below are quoted from a published qualitative study and from news reports, and every quote is attributed to its source.
> - Present this work in the case study as **secondary research**. Do not label it as your own interviews.
> - The contextual-observation method cannot be done from a desk. §8 lists what is still open.

---

## 1. The scale of the problem

| Fact | Source |
|---|---|
| 28 lakh fraud reports worth ₹22,931 crore in 2025, up from 2.6 lakh (₹551 cr) in 2021 | RBI Discussion Paper, Apr 2026, para xi (NCRP data) |
| Transfers of ₹10,000 or more are ~45% of fraud cases by volume but **~98.5% by value** | RBI DP, para 1.2 |
| Transfers above ₹50,000 are **~92% of fraud value** | RBI DP, para 2.2 |
| 1,03,488 senior citizens filed financial cyber-fraud complaints worth ₹4,005 crore in 2025 | MHA reply in the Rajya Sabha, via Asianet Newsable (verify against the original reply) |
| In 45 of 60 active high-value digital-arrest cases in Delhi, the victims were elderly | Delhi IFSO, via ThePrint (Jun 2025) |
| Cybercrimes against the elderly rose 86% from 2020 to 2022 | NCRB, via ThePrint |
| Only ~8% of people aged 60+ know how to report cyber-fraud on the portal | CMS:T 2025 analysis, via ThePrint opinion (secondary) |
| ~66% of elderly people find digital tools confusing; 51% fear making mistakes | HelpAge India Report 2025, via press coverage |

**Key takeaway:** nearly all the money is lost in a small number of large transfers. A safeguard that adds friction **only above a threshold** would cover most of the losses without slowing the everyday ₹40 payment.

---

## 2. What seniors say (published primary data)

### 2a. Shanmugasundaram (2024): 17 semi-structured interviews with seniors in Tamil Nadu

*Licensed CC BY 4.0, so quoting with attribution is permitted. Quotes are verbatim, with interviewee numbers as given in the thesis.*

**Fear of making an irreversible mistake**
> "Even though it's convenient, I am scared that I might commit some mistake and money will go to some unknown person." (#9)

> "I'm afraid since it involves money. If I mistakenly send it to the wrong account, I will lose my money." (#16)

> "Because of neuro problems associated with my age, there's a chance I might accidentally type the wrong number… That's why I choose not to use it." (#1)

**Trust in family, not strangers**
> "If a reliable person like my son or someone close to me helps, I might be willing to give it a try. I would prefer that it's someone I trust, like my son, rather than a stranger." (#2)

> "I'll ask my children to be by my side when I do it to make it foolproof and eliminate any chances of mistakes." (#14)

**Family can also undermine confidence** (the autonomy risk)
> "I once asked my daughter to teach me how to use this app. But she said, 'It's very difficult for you to learn and remember all these things at your old age. You might make mistakes and end up losing money'." (#11)

> "Younger generation nowadays often discourages older adults… They advise them to avoid trying new things at their age and just stay home." (#13)

**Handing over control completely** (the current workaround)
> "My grandchildren withdraw cash and give it to me; I haven't seen the debit card also." (#5)

> "If I need their help with some payment, I will ask them to do it for me." (#4)

**Scams drive avoidance**
> "I don't have faith and trust in this technology. Nowadays, the elderly are getting scammed in many places. So, I feel cash transactions are the best for us." (#2)

> "We hear about so many account hacking cases in the newspaper and on TV news. We fear that our account could also be hacked." (#3)

**A way back if something goes wrong**
> "Even if, by mistake, a wrong entry is done, there should be an easy process of getting the money back instantly." (#10)

> "If we make a mistake, we should also know how to rectify it, right? That's why people are hesitant to accept it." (#2)

**Language and complexity**
> "Not everyone can read and use it in English." (#16)

> "I still struggle with understanding the sequential order of actions… sometimes I forget one of those steps." (#16)

> "If G Pay only involves two steps, then I would be interested in using it." (#16)

> "Even educated and retired people like me have difficulty in using it." (#1)

*Limitations stated by the author:* 17 participants from one state, mostly urban, educated and middle-class.

### 2b. Victims and families in the press

Source: ThePrint, "India's elderly are losing their savings to scams. And it's creating health problems", Shubhangi Misra, 9 Jun 2025.

- **Qamar Ali** was called by a fake "Mumbai Police constable" who claimed his son was held: *"The cop promised to release my son for a bribe of Rs 1 lakh."* He *"stayed on the phone for five hours"* while transferring ₹5 lakh, and the callers *"didn't let him hang up"* (reporter's text). He had never heard the term "digital arrest". He also said: *"I don't even use UPI!"*
- **Tapan Bhattacharya**, 75, is a retired banker who lost ₹20 lakh from fixed deposits after a fake credit-card agent called. His awareness of these scams was described as high.
- **His daughter Rakhi** said: *"We have decided to postpone my wedding…"* and *"I was alarmed when the fraudster told me he wouldn't talk to me and simply wanted to talk to my dad."*
- **Mahendra Prasad**, 82, a retired GoI secretary, lost ₹2 lakh to a fake electricity-bill link. He has since *"sworn off internet banking"*: *"There is no mobile app for me."*
- **Delhi IFSO chief**: *"Seniors living without kids are generally targeted."*

**Other reported cases.** Retired teacher, 72, Mumbai area: ₹1.61 cr lost to fake Mumbai Police. Retired employee, 71, Hyderabad: ~₹2 cr lost via fake FIRs shown on video. Retired government employee, 80, Delhi: ₹42 lakh lost on a continuous video call. Retired HMT employee, 83, Panchkula: ₹57.9 lakh lost over 3 days of video "surveillance". Retired professor, Indore: ₹33 lakh lost, ₹26.45 lakh later recovered. (Devdiscourse, NewsX, Gulf News, Tribune, Deccan Herald.)

---

## 3. How the scam works (compiled from police and press accounts)

1. **Impersonation of authority.** The caller claims to be police, CBI, customs, a bank or an electricity board, and backs this up with fake FIRs, uniforms and court papers on video.
2. **Fear.** "Your Aadhaar or parcel is linked to money laundering" or "your son has been arrested".
3. **Isolation.** The victim is told not to tell family or the bank, and that talking will "compromise the investigation". Some are told to move to a hotel room. (ISACA, Canadian Bankers Association, Securonix.)
4. **Continuous control.** The victim is kept on a video call for hours or days, and told not to hang up.
5. **Transfer.** Money goes to "safe" or "National Fund" accounts for "verification", often in several large transfers.
6. **Aftermath.** Victims feel shame and fear judgement from family, so they report late (YourStory opinion piece, Feb 2026). They also suffer health effects: stress, hypertension, cognitive decline (Koan Advisory's Safer Internet India report, via ThePrint).

**Design implication:** the scam's main weapon is **cutting off the senior from people they trust**. The product's job is to **reconnect them at the moment of payment**, which isolation-based scams currently prevent.

---

## 4. Competitor and analogue scan

| Product | What it does | What it doesn't do (the gap) |
|---|---|---|
| **UPI Circle** (NPCI, 2024; in BHIM, GPay, PhonePe) | The primary user lets up to 5 secondary users pay from *the primary's* account. **Partial delegation** means the primary approves each payment. Full delegation allows up to ₹15k/month. | It works the **wrong way round** for this problem. It protects the payer's account from a delegate, so a senior's *own* account gets no second check. It's designed for *giving* access, not *guarding* it. **Closest pattern to borrow:** its approval-request flow. |
| **BHIM 3.0 Family Mode** | Add family members, track shared expenses, assign payments; 15 languages | Budgeting only; no fraud check |
| **PhonePe Protect** (Nov 2025) | Warns before paying numbers flagged in DoT's Financial Fraud Risk Indicator | Only flags *known* bad numbers. It can't stop fresh mule accounts or a victim who is being coached, and it involves no human. |
| **Google Pay / Android screen-share alert** (pilot, Nov 2025; GPay, Paytm, Navi) | Alerts when a payment app is opened while screen-sharing with an unknown caller, with one tap to end the call. (A reported 30s delay is unconfirmed.) | Only catches screen-sharing scams. Digital-arrest victims type in the payment *themselves*. The alert can be dismissed and involves no trusted person. |
| **Google Messages scam detection** | AI flags scam SMS | Messages only; Pixel call detection is English-only at launch |
| **Truecaller fraud insurance** (with HDFC ERGO, 2024) | Up to ₹10,000 cover for Premium users | Pays after the loss, and covers only a small amount compared with the lakh-sized losses above |
| **Sanchar Saathi / Chakshu** (DoT) | Report suspected fraud calls and SMS *before* any loss; 39.43 lakh numbers disconnected | Reporting after the fact; no intervention at the moment of payment |
| **1930 helpline / cybercrime.gov.in** | Report *after* a loss; funds can be frozen if reported fast | Only ~8% of seniors know how to report. The ~24% recovery rate in Delhi in 2025 shows prevention beats recovery. |
| **Singapore Money Lock** (DBS, OCBC, UOB, 2023) | Locks a chosen amount so it can't be sent digitally; unlocking needs a branch or ATM visit plus a card and PIN. 61,000+ accounts and S$5.4bn locked by Feb 2024. | No family involvement, and it isn't flexible. **Pattern to borrow:** a "safe pot" with friction to unlock. |
| **UK Banking Protocol** (2016–) | Branch or call-centre staff spot a likely scam and police visit; £202.8m stopped by 2022 | Relies on staff and branches; doesn't scale to instant UPI. **Pattern to borrow:** a human interrupts the scam. |
| **US FINRA Rule 4512 Trusted Contact** | Brokers collect a trusted contact who can be called about suspected exploitation. That person gets **no authority** over the account. | Firm-initiated and slow. **Pattern to borrow:** a contact who supports the senior **without control** of the account. |
| Apple Recovery Contact, Google Family Link | Account-recovery helper; parental controls for children | Not reviewed in this sprint. Family Link is designed for children, which is exactly the framing to avoid with seniors. |

**Gap statement:** no product in India brings **a trusted human into the senior's own payment flow at the risky moment** while leaving the senior in control. The tools that exist either warn and leave the senior alone, act after the loss, or hand control away completely.

---

## 5. Policy: RBI Discussion Paper (9 April 2026)

*"Exploring safeguards in digital payments to curb frauds"* (rbi.org.in, PublicationsView id=23810). Comments closed on 8 May 2026. The next step is that RBI *"will consider issuing draft guidelines"*. None have been found as of 6 December 2026.

**Option 1: lagged credit**
- **Scope:** transfers of ₹10,000 or more made by individuals.
- **Hold:** a mandatory **1-hour** hold at the payer's bank. The amount is provisionally debited, and the payer can cancel *for any reason*.
- **Exempt:** merchant payments, e-mandates, NACH and cheques.
- **Whitelisting:** the payer can whitelist a payee or a single transaction to skip the lag.
- **Risk the paper itself flags:** fraudsters may persuade victims to bypass the safeguard, for example by whitelisting the scammer.

**Option 2: trusted person**
- **Who must use it:** people aged 70+ and persons with disabilities. It's optional for others.
- **Threshold:** transfers above **₹50,000**. The trusted person acts as an **additional authenticator**.
- **Changes:** changing the trusted person needs a **24-hour cooling period**. Opting out needs a **24-hour wait** after the bank explains the risks, with an easy way to re-enrol.

**What the paper leaves undefined.** These are the design opportunities:
- *how* the trusted person authenticates
- what happens if they **don't respond** (the paper only notes a "delay")
- how many trusted persons a customer can have
- **what the trusted person can see** (privacy)
- how to verify a trusted person who doesn't bank with the same bank (Q9)
- the legal concern that the trusted person has *"neither a legal nor beneficial interest"* in the account but still influences it

---

## 6. Key insights

**I-1. People already ask family before paying. Saath can make that habit part of the payment.**
Seniors want family at their side for risky payments (#2, #14), and stories show calling a relative can stop a scam. The current workaround, handing over cards or letting children pay (#4, #5), protects the money but takes away independence.

**I-2. Isolation is the scam's main tactic, so the safeguard should reconnect the senior with someone they trust.**
Digital-arrest scripts keep victims on the call and tell them to keep it secret (§3). A warning screen doesn't help much when the scammer is still on the line telling the senior to ignore it.

**I-3. Fear of irreversible mistakes stops seniors using UPI at all.**
"There is no mobile app for me." A visible **undo window**, such as the RBI's 1-hour cancel, and a clear "how to fix it" path (#2, #10, #17) could *increase* confidence, not just safety.

**I-4. Protection must not come across as "you're too old for this".**
Comments like #11's daughter's push seniors out of digital payments. The safeguard has to look like **a second pair of eyes that the senior chose**, never like parental controls.

**I-5. The trusted person is also a user, with their own limits.**
They are busy, in another city, and may be impersonated themselves: Rakhi was pushed aside by the fraudster. The paper leaves non-response undefined, and that is the hardest UX problem.

**I-6. Even educated, aware seniors get scammed.**
The victims include a retired banker, a GoI secretary, a professor and a doctor (SMO). Awareness campaigns alone don't stop scams; something has to interrupt the transfer itself.

### Updated problem statement (provisional)

> Elderly UPI users, especially those living apart from their children, can be **isolated and rushed by scammers into large transfers**. The tools that exist either warn them alone or take away their control. They need a way to **bring someone they trust into high-risk payments at the moment it matters**, without giving up independence over everyday money.

### HMW

> How might we let a senior **pull in their chosen person** before a risky payment, quickly enough to beat a scammer's pressure, while keeping everyday payments fast and keeping the senior in charge of their own money?

---

## 7. Design principles drawn from the evidence

1. **Ignore the small stuff.** No friction below the threshold. Losses are concentrated in large transfers.
2. **Pause, don't block.** The senior can still proceed after the hold, which preserves autonomy (FINRA/Ireland model of support without authority).
3. **A trusted person, not a guardian.** The senior chooses them, can see what they see, and can change them (with a 24h cooling period).
4. **See only what's needed.** The trusted person sees the *request* (amount, new payee, risk signals), not the balance or history.
5. **Plan for no reply.** Non-response must be designed for: a backup contact, an extended hold, or a bank callback.
6. **Designed for when the scammer is on the line.** Copy that works even when the scammer is coaching the senior, for example *"Real police never ask you to transfer money. This payment is paused for 1 hour."*
7. **Visible undo.** Always show "you can cancel until 4:35 PM".
8. **Native language, two steps, big targets.** Supported by #16, #3, #11 and the thesis's design guidelines.

---

## 8. Not covered by desk research (open gaps)

| Planned method | Status | Minimal fix (if possible before CA-3 submission) |
|---|---|---|
| Interviews with seniors | Replaced by a published study (n=17) and press accounts | 2–3 short phone calls with grandparents or neighbours to **test I-1 to I-4** |
| Interviews with adult children | **Thin.** Only Rakhi's quotes and the Wisconsin anecdote | 2 calls with adult children: test I-5 and response time |
| Contextual observation | **Not done.** It can't be done from a desk | Watch one senior make one small payment |
| Apple Recovery Contact, Family Link | Not reviewed | Optional |
| Whether RBI draft guidelines have been issued since May 2026 | Unknown | Check rbi.org.in before submission |

Even 3–4 short validation conversations would let the case study say *"secondary research, validated with N primary conversations"*, which is much stronger for both the brief and the portfolio.

---

## Sources

**Policy and data**
- RBI, *Discussion Paper: Exploring safeguards in digital payments to curb frauds*, 9 Apr 2026: https://rbi.org.in/Scripts/PublicationsView.aspx?id=23810
- MHA figures (seniors, 2025), via Asianet Newsable: https://newsable.asianetnews.com/india/senior-citizens-women-lost-rs-7-769-crore-to-cyber-fraud-in-2025-articleshow-u9oad8w

**Studies**
- Shanmugasundaram, R. (2024). *Exploring the factors influencing UPI adoption among senior citizens in India.* Master's thesis, University of Jyväskylä. CC BY 4.0. https://urn.fi/URN:NBN:fi:jyu-202406174709
- HelpAge India Report 2025 (coverage): https://www.deccanherald.com/amp/story/india%2Fkarnataka%2Fbengaluru%2F88-seniors-offline-helpage-urges-action-3585484

**Press: victim accounts**
- Misra, S. (2025, 9 Jun). ThePrint: https://theprint.in/feature/india-elderly-losing-savings-scams-health-problems/2651557
- Jain, H. (2026, 4 Feb). YourStory (opinion; author runs an age-tech firm): https://yourstory.com/2026/02/how-age-tech-can-solve-indias-silent-crisis-digital-fraud-targeting-seniors
- Devdiscourse (Mumbai): https://www.devdiscourse.com/article/law-order/3747603-elderly-man-falls-victim-to-digital-arrest-scam-in-mumbai
- NewsX (Hyderabad): https://www.newsx.com/india/71-year-old-hyderabad-man-falls-for-shocking-digital-arrest-trap-loses-nearly-rs-2-crore-in-a-terrifying-scam-twist-117776/
- Gulf News (Delhi): https://gulfnews.com/world/asia/india/elderly-delhi-man-loses-rs4-2m-in-digital-arrest-scam-1.500297795
- Tribune (Panchkula): https://www.tribuneindia.com/news/chandigarh/two-held-for-digital-arrest-fraud-with-83-year-old-in-panchkula
- Deccan Herald (Indore): https://www.deccanherald.com/amp/story/india%2Fmadhya-pradesh%2Findore-professor-loses-rs-33-lakh-in-digital-arrest-scam-gets-back-rs-2645-lakh-3431865
- Telangana Today (Hyderabad seniors): https://telanganatoday.com/most-digital-arrest-victims-are-senior-citizens-hyderabad-detective-department

**Scam mechanics**
- ISACA: https://www.isaca.org/resources/news-and-trends/industry-news/2025/trapped-virtually-understanding-digital-arrest-scams
- Canadian Bankers Association: https://cba.ca/article/digital-arrest-scams
- Securonix: https://www.securonix.com/blog/digital-arrest-scams-india-social-engineering

**Competitors and analogues**
- NPCI UPI Circle: https://www.npci.org.in/what-we-do/upi-circle/product-overview; PhonePe explainer: https://business.phonepe.com/articles/upi-circle-what-it-is-how-it-works-and-who-can-use-it; Razorpay: https://razorpay.com/blog/what-is-upi-circle/
- BHIM 3.0: https://www.business-standard.com/amp/finance/personal-finance/bhim-3-0-track-manage-split-expenses-with-support-in-15-languages-125032600331_1.html
- PhonePe Protect: https://www.phonepe.com/press/phonepe-rolls-out-phonepe-protect-to-safeguard-users-from-fraudulent-transactions/
- Google screen-share alert: https://www.business-standard.com/industry/news/google-fraud-warning-feature-epnv-otp-replacement-india-125112001218_1.html; TechCrunch: https://techcrunch.com/2025/11/20/google-steps-up-ai-scam-protection-in-india-but-gaps-remain
- Truecaller fraud insurance: https://truecallercare.freshdesk.com/support/solutions/articles/81000414013-fraud-insurance-on-truecaller
- Sanchar Saathi / Chakshu: https://sancharsaathi.gov.in/sfc/
- Singapore Money Lock: https://www.moneysense.gov.sg/scams/moneylock/; OCBC: https://www.ocbc.com/personal-banking/security/secure-banking-ways/ocbc-moneylock.page
- UK Banking Protocol: https://www.ukfinance.org.uk/news-and-insight/press-release/over-ps55-million-fraud-prevented-in-2022-rapid-response-scheme
- FINRA Rule 4512: https://www.finra.org/rules-guidance/rulebooks/finra-rules/4512
