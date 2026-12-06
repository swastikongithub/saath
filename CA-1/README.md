# Saath: CA-1 Problem Discovery & Research (revised topic)

| File | What it is |
|---|---|
| `saath_ca1_problem_discovery.html` | The report: self-contained and print-ready on A4 |
| `saath_ca1_problem_discovery.pdf` | PDF export (12 pages, page numbers, clickable links) |

The original CA-1 (Group Project Bottleneck Detector) in `../../CA-1/` is left unchanged. The instructor approved the change of topic.

## How the report follows the PID803 CA-1 brief

| Brief step | Report section |
|---|---|
| 01 Horizontal research (5+ problem areas) | §4: seven areas, P1–P7 |
| 02 Vertical research (user, context, behaviour, pain point, workaround, evidence) | §5–7, covering P1, P2 and P4 |
| 03 Shortlist 3 problem statements | §8 |
| 04 Finalise one (impact, frequency, solution gap, feasibility) | §9: a scoring matrix; the selected problem is statement 1 |
| 05 Evidence to collect | §10–12 |

## To complete before submission

1. **User accounts log (§12).** This is now filled with 10 real documented accounts: 6 seniors and 2 family members from the 2024 interview study and ThePrint, plus 2 context sources. Each row is labelled secondary. It is still recommended to add 3–4 conversations of your own using `../research/interview_guide.md`.
2. **Horizontal observations (§4 note).** Add 2–3 things you saw at a market, bank or ATM, plus photographs of places (not people's screens).
3. **Cover.** Add your group partner's name.
4. **Verify:**
   - the MHA figure of ₹4,005 cr against the original Rajya Sabha answer
   - the title of reference [14]
   - whether RBI has issued draft guidelines since May 2026

Once the field data is in, re-export the PDF with headless Edge:

```powershell
& "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless=new --disable-gpu --no-pdf-header-footer `
  --print-to-pdf="$PWD\saath_ca1_problem_discovery.pdf" "file:///$($PWD -replace '\\','/')/saath_ca1_problem_discovery.html"
```

## Evidence integrity

- All evidence is secondary and labelled in the report:
  - a published interview study with 17 seniors (CC BY 4.0, quoted verbatim with interviewee numbers)
  - the RBI discussion paper
  - press and police reports
  - product documentation
- Quotes from press articles are kept short and attributed.
- The full desk-research notes are in `../research/secondary_research.md`.
