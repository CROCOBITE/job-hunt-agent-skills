---
name: application-tracker
description: Log every application and turn the log into a bilingual (English/Arabic) tracker with a CEO-style brief, Q&A bank, dashboard and JSON/CSV export. Use after each application round, or when the candidate asks "where do I stand?".
---

# Application tracker + CEO brief

## The record (one per application) — `applications.json`
```json
{"id": 1, "status": "submitted|needs_you|viewed|in_consideration|rejected",
 "company": "Example Co", "role": "Senior Project Manager", "role_family": "Project Manager",
 "portal": "LinkedIn", "location": "Cairo, hybrid", "job_url": "https://…",
 "cv_used": "Project Manager CV", "applied_at": "2026-11-22",
 "questions": [{"q": "Notice period", "a": "1 month"}], "note": ""}
```
Log right after each submit. Update the status when the site shows "Viewed", "In consideration" or "Not selected".

## The tracker page (`templates/tracker.html`)
Fill `DATA` with the records and open or publish the page. Tabs:
1. **CEO Brief:** hot leads, what's waiting on the candidate (with links), salary benchmark vs what they told employers, top merged questions, a combined profile per role family (where, which portals, fit, gaps, every post with its link), recommendations and interview prep.
2. **Applications:** filter by portal and status, search, each job's Q&A with Copy buttons.
3. **Q&A Bank:** lookalike questions merged, ★ rating by how often asked, best answer to reuse.
4. **Dashboard & Data:** charts plus JSON/CSV export and the record schema, so others can build tools on it.
Every tab works in English and Arabic (RTL) and can be read aloud.

## Writing the brief (act as secretary + HR + recruiter)
- Lead with what needs the candidate today, with direct links.
- Flag inconsistencies (different salary figures, different emails across sites).
- Recommendations must come from the data: most-asked missing certificates, portals that give feedback, locations that convert.
- Always include links.
