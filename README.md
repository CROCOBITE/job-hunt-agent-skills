# Job Hunt Agent Skills 🧭

**Open-source skills that turn an AI assistant into your personal HR agency: recruiter, CV writer and secretary.**
They search job sites, apply at a human pace with the right CV and truthful answers, and keep a bilingual (English / العربية) tracker with a CEO-style daily brief.

Built from real application rounds on LinkedIn, Wuzzuf, Bayt, Indeed, Workable and company career pages, in Egypt and remote. Works for anyone, anywhere.

> 🇪🇬🇸🇦 النسخة العربية: [README.ar.md](README.ar.md)

---

## What's inside

| Skill | What it does |
|---|---|
| [onboarding-interview](skills/onboarding-interview/SKILL.md) | The HR intake: asks you for everything forms need (contact, targets, salary, notice, rules) and saves `profile.yaml` |
| [job-search-autopilot](skills/job-search-autopilot/SKILL.md) | Search → filter → pick CV → answer → submit → log, at a safe human pace |
| [cv-tailoring](skills/cv-tailoring/SKILL.md) | One master CV → ATS-friendly versions per role, no invented facts |
| [cover-letter-voice](skills/cover-letter-voice/SKILL.md) | Short letters and answers that sound like you, not like an AI |
| [screening-qa-bank](skills/screening-qa-bank/SKILL.md) | Answer each question once; lookalike questions are merged and reused |
| [salary-strategy](skills/salary-strategy/SKILL.md) | Live market benchmarks, a realistic range, the same figures everywhere |
| [application-tracker](skills/application-tracker/SKILL.md) | Log + bilingual tracker: CEO brief, Q&A bank, dashboard, JSON/CSV export, read-aloud |

**Job sites**

| Site skill | Covers |
|---|---|
| [site-linkedin](skills/site-linkedin/SKILL.md) | Easy Apply URL filters, stored resumes, 127-char fields, Follow-company trap |
| [site-wuzzuf](skills/site-wuzzuf/SKILL.md) | Standard questions, typing quirk, voice questions, statuses, Cloudflare 1015 |
| [site-bayt](skills/site-bayt/SKILL.md) | Profile setup, CV parsing blockers, target job, Boost/alert pre-ticks |
| [site-indeed](skills/site-indeed/SKILL.md) | Smart Apply domain, numeric-only fields, resume upload |
| [site-workable](skills/site-workable/SKILL.md) | Hand-off forms used by many companies |
| [site-company-career-pages](skills/site-company-career-pages/SKILL.md) | ATS portals, what an agent may and may not do |

Every skill has an Arabic version next to it (`SKILL.ar.md`).

## Quick start

### With Claude (Claude.ai, Claude Code, Claude in Chrome)
1. Download this repo (Code → Download ZIP) or `git clone`.
2. Add the folders in `skills/` as skills (Claude.ai: Settings → Capabilities → Skills → upload each folder as a zip; Claude Code: copy them into `~/.claude/skills/`).
3. Say: **"Start my job hunt"**. Claude runs the onboarding interview first.

### With any other AI (ChatGPT, Gemini, Copilot, local models)
Give the model [AGENTS.md](AGENTS.md) plus the skill files you need, or paste them into a custom GPT / Gem's instructions. The skills are plain Markdown.

## Your data stays yours
- The repo contains **no personal data**. The examples use a fictional candidate ("Sara Ahmed").
- Your real `profile.yaml`, Q&A bank, applications log and CVs are listed in `.gitignore`. Don't commit them to a public repo.
- The agent never types passwords, never solves CAPTCHAs, never creates accounts or sends emails without your OK.

## Two pieces of advice that got more interviews
1. **Disclose a realistic salary range.** Blank or "negotiable" answers are often filtered out. Benchmark it (see `salary-strategy`) and use the **same** figures on every site.
2. **Quality over volume.** 10 well-matched applications a day beat 50 random ones, and they keep your accounts safe from rate limits.

## Respect the sites
Use these skills in your own signed-in browser, at a human pace, within each site's terms. No scraping APIs, no bulk bots. If a site shows a CAPTCHA or rate limit, the agent stops.

## 🤲 A waqf for the sake of God
This project is free and open source, offered as a **waqf (charitable endowment) for the sake of God**. If it helped you, help others: send your improvements, and please **remember us in your prayers**.

🌐 Website: https://crocobite.github.io/job-hunt-agent-skills/

## Contributing
See [CONTRIBUTING.md](CONTRIBUTING.md). New job sites (Glassdoor, Naukrigulf, GulfTalent, Forasna, Akhtaboot, …), new countries and translations are very welcome. Copy a `site-*` folder, keep the same sections, open a pull request.

## Credits
Created by **Walid (walid dot link)** with Claude. MIT licensed. Help someone get hired today. 🤝
