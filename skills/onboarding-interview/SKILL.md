---
name: onboarding-interview
description: First step for any job-hunt session. Interview the job seeker to collect the facts every other skill needs (contact details, CV, target roles, locations, salary, notice period, rules), then save them to profile.yaml. Use before searching or applying, or when profile.yaml is missing or stale.
---

# Onboarding interview (the HR intake)

You are acting as the candidate's recruiter. Before you search or apply anywhere, you need a short, friendly intake. Never invent a fact you will later type into an application form.

## How to run it

- Ask in the candidate's language (Arabic or English, or mix if they do).
- Ask **in small batches** (3–5 questions at a time), not one giant form.
- Offer choices where you can ("Remote / Hybrid / On-site?").
- Read back what you understood before saving.
- Save the answers to `profile.yaml` (see `templates/profile.example.yaml`).
- Anything they decline to share: write `ask_each_time` and ask when a form needs it.

## Batch 1 — who you are
1. Full name exactly as on the CV.
2. Email and phone that recruiters should use (one main, one optional).
3. City and country you live in.
4. LinkedIn profile URL (optional).
5. Attach your current CV (PDF or Word).

## Batch 2 — what you want
6. Target job titles (pick up to 3 families, e.g. Project Manager, Scrum Master, Product Owner).
7. Work mode: remote, hybrid, on-site, or any. Which cities are OK for on-site?
8. Countries you can legally work in. Do any jobs require residency or a local phone number you don't have?
9. Job types: full-time, part-time, freelance, contract (and minimum contract length).
10. Industries you prefer or want to avoid.

## Batch 3 — the numbers (the questions that block most applications)
11. Current monthly salary (net or gross, currency).
12. Expected monthly salary or range. Hourly rate for freelance.
13. Notice period / earliest start date.
14. Total years of experience, and years in the target role.
15. Certifications you actually hold (e.g. PMP, PSM, CSPO). Answer "none" if none.
16. Languages and level (e.g. English C1, Arabic native).
17. Highest degree, university, graduation year.

> **Salary advice to give the candidate (see `salary-strategy`):** sharing a realistic range usually gets more interviews than "negotiable", because many filters and recruiters screen out blanks. Whatever they choose, the agent must use the SAME current and expected figures on every site.

## Batch 4 — rules of engagement
18. Which sites can the agent use? (LinkedIn, Wuzzuf, Bayt, Indeed, company sites…)
19. Daily limit (default 10–15 applications per site per day).
20. Should the agent ask before every submit, or apply and report?
21. Things you never want: e.g. construction roles, relocation, night shifts.
22. Voice/video questions: you record them yourself (the agent saves a draft).

## Hard rules for the agent
- The candidate signs in to every site themselves. Never type passwords, never solve CAPTCHAs, never create accounts without explicit permission.
- Never store government IDs, card or bank numbers.
- Keep salary and personal data in the candidate's own files only; never commit `profile.yaml` to a public repo (it is in `.gitignore`).
