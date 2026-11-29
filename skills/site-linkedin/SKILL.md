---
name: site-linkedin
description: How to search and apply with LinkedIn Easy Apply in the candidate's own signed-in browser — URL filters, form quirks, character limits and stop signs. Use whenever the job-search-autopilot works on linkedin.com.
---

# LinkedIn (Easy Apply)

## Before the first application
- The candidate signs in. Upload every tailored CV in **Settings → Job application settings → Resumes** (https://www.linkedin.com/jobs/application-settings/). Easy Apply picks from these stored resumes; the in-form "Upload resume" opens a native file dialog that a browser agent often cannot use.
- Turn off "Notify network" before editing the profile.

## Search URL (build it, don't click filters)
`https://www.linkedin.com/jobs/search/?keywords=<kw>&geoId=<id>&f_TPR=<secs>&f_AL=true&f_WT=<mode>`
- `f_AL=true` = Easy Apply only.
- `f_TPR`: r86400 (24 h), r604800 (7 d), r1209600 (14 d), r2592000 (30 d).
- `f_WT`: 1 on-site, 2 remote, 3 hybrid (comma-separate for several).
- `geoId`: Egypt 106155005; EMEA 91000007. Typing "Worldwide" in the box may silently switch back to the home country, so check it.
- Jobs already applied show an "Applied" label: skip them.

## Form flow
1. Click **Easy Apply**. If a "job safety reminder" appears, choose **Continue applying**.
2. Pages: contact → resume → (cover letter) → experience → education → screening questions → review.
3. Select the resume that matches the role family.
4. Fix pre-filled values: LinkedIn often guesses years of experience wrongly.
5. Text fields: after setting a value, press a real key (End, then Space, then Backspace) so the form registers it.
6. **Character limit ~127** in many answer fields: use the short version of long answers (e.g. salary sentence).
7. On review, **untick "Follow company"**, then Submit.

## Stop signs
Security check, "unusual activity", repeated sign-in prompts → stop LinkedIn for the day and tell the candidate.
