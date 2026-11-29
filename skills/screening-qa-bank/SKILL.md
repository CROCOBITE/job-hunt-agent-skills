---
name: screening-qa-bank
description: Keep one bank of screening questions and the candidate's approved answers, merge lookalike questions, and reuse answers consistently across job sites. Use when filling any application form, or to review which questions come up most.
---

# Screening Q&A bank

Job sites ask the same questions in different words. Answer once, reuse everywhere, and stay consistent.

## Data format (`qa-bank.json`)
```json
[
  {"topic": "notice_period", "question": "What is your notice period?",
   "variants": ["Notice period", "When can you start?"],
   "answer": "1 month", "role_family": "any",
   "sites": ["LinkedIn", "Wuzzuf"], "times_asked": 12, "approved": true}
]
```

## Topics that cover most forms
salary (current, expected, currency, net/gross) · notice period / start date · total years / years in role · location & work mode · relocation · certifications (PMP, PSM…) · tools (Jira, Azure DevOps…) · English level · degree · visa / residency · "why us" / "why you" · cover letter.

## Matching a new question
1. Normalise: lowercase, drop punctuation and stop-words.
2. Try topic keywords first (salary|pay|compensation → salary; notice|start|join → notice …).
3. Otherwise compare token overlap (Jaccard ≥ 0.6) with existing questions **of the same role family**.
4. Matched and `approved: true` → reuse the answer. Adapt only the format (numbers-only field, character limit, units).
5. No match → answer from `profile.yaml` if the fact is there; otherwise **ask the candidate**, then add it to the bank.

## Rules
- Numeric-only fields: put the agreed number; never type text into them.
- Character limits (e.g. LinkedIn ~127): use the short version of the answer.
- Yes/No: truthful. "Do you have PMP?" → No, if they don't.
- Wuzzuf and similar sites repeat a standard set of questions: prepare those answers once during onboarding.
- Count `times_asked`; the most-asked questions are what the candidate should polish first.
