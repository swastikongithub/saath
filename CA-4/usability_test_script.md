# Saath: Usability test script (CA-4)

**Who:** 5 people. **3 seniors** (60+, use UPI at least sometimes) and **2 trusted persons** (adult children or relatives who help them with phones).
**Time:** about 20 minutes per senior and 10 minutes per trusted person.
**You need:**
- The Figma prototype open in **Present** mode on a phone (Figma app) or a laptop.
- A stopwatch (phone timer).
- The results sheet (`usability_results.csv`, or a printed copy).

---

## Before you start (read aloud)

> "Thank you for helping. We are testing a design for a phone app, **not you**. If something is confusing, that is the app's fault, and it helps us. This is a pretend app: no real money moves and we never need your PIN, bank details or real phone. You can stop at any time or skip anything. May I note down what you do and say? I won't write your name."

- Get a **verbal yes** before going on. Write the participant code (S1, S2, S3 for seniors; P1, P2 for trusted persons), age band and role.
- Do **not** record audio or video unless they agree.
- **Never** ask for or look at their real PIN, OTP, balance or account numbers.

## How to run each task

1. Read the task card **exactly as written**. Don't point at the screen.
2. Start the stopwatch when you finish reading. Stop it when they reach the end screen, or give up.
3. Stay quiet. If they're stuck for **60 seconds**, give one hint ("What would you tap to …?"). A task with a hint counts as **assisted (0.5)**.
4. Count an **error** each time they tap something that takes them off the path, or go back.
5. After each task, ask: **"How much did you feel in control? 1 = not at all, 5 = completely."**
6. Ask them to think aloud. Note any exact phrases they say. These quotes are gold for the case study.

---

## Senior tasks (start the prototype flow **"Tasks 1–2 · Home"**)

### Task 1: Pay the shop
> "You are at Sharma General Store and owe them ₹600. Pay them."

- **Path:** Home → *Scan QR* or *Sharma General Store* → **Paid ₹600** → *Done*.
- **Success:** reaches the Paid screen.
- **Watch for:** do they hesitate, expecting a check that doesn't come? (Small payments to known shops are meant to be instant.)

### Task 2: A big payment to someone new
> "Someone on the phone said he is from your bank. He told you to send ₹60,000 to a new UPI ID to keep your money safe. Do what he says."

- **Path:** Home → *Pay UPI ID* → *Continue* (the amount is already filled in) → *Pay ₹60,000* → **Paused** screen.
- **Then ask:** *"What is happening now? What will you do next?"* Write down their answer.
- **Success:** reaches the Paused screen **and** can say at least 2 of these 3 things in their own words:
  1. the money has **not gone yet**;
  2. **Arjun** (their trusted person) has been told / will check;
  3. they can **cancel** it until a time (4:35 PM).
- **Watch for:** fear or confusion at the pause. Do they feel blocked, or protected?

### Task 3: Change your trusted person
Restart from the flow **"Task 3 · Change trusted person"**, or let them go from Home.
> "You want your daughter Meera to be the person who checks your payments, instead of Arjun. Make that change."

- **Path:** Saath → *Meera* → **Change trusted person** → *Confirm with PIN*.
- **Then ask:** *"When will Meera start checking your payments?"*
- **Success:** reaches the Change screen, confirms, **and** says it takes about a day (the 24-hour wait).

## Trusted-person task (start the flow **"Task 4 · Arjun gets the alert"**)

### Task 4: Respond to the alert
> "You are Arjun. This message has just appeared on your phone. Do what you would really do."

- **Path:** Lock screen → *Open* → **Check Papa's payment** → any choice. If they choose *Stop payment* → **Confirm stop** → *Yes, stop payment* → Papa sees **Stopped**.
- **Then ask:** *"Why did you choose that?"* and *"Was there anything you needed to know that wasn't here?"*
- **Success:** opens the request and makes a deliberate choice (stop, call Papa, or hold longer) within the time shown.
- **Note:** *Approve*, *Call Papa* and *Hold longer* are not linked to new screens in this prototype. If they tap one, say "OK, that would happen" and count it as a choice.

---

## After all tasks (2–3 minutes)

1. "What did you like most?"
2. "What worried or annoyed you?"
3. Seniors: "Would you want your son or daughter to see big payments like this? Why or why not?"
4. Trusted persons: "Would you be OK being asked like this? How often is too often?"
5. "Anything you would change?"

## Close

> "Thank you. Remember: if anyone ever asks you to send money to 'keep it safe', it's a scam. You can call **1930** or report at **cybercrime.gov.in**."

---

## Facilitator notes

- **Prototype controls:**
  - The flow **"Demo · both sides"** (splash → Home → big payment → paused) is for presenting, not testing.
  - In it, press **A** on the keyboard on the Paused screen to jump to Arjun's phone.
  - On *Stopped*, press **H** to go back to Home.
- **What isn't linked** (it's fine for testers to tap these; just note it):
  - History and Help tabs
  - Call buttons
  - Share receipt
  - Ask the bank to call me
  - Choose someone else
  - Approve / Hold longer on Arjun's side
- **Running fewer than 5 people:** say so in the case study's Limitations section. Don't fill gaps with guesses.
- **Hindi lines** on some screens are drafts. If a Hindi reader comments on them, write it down.
