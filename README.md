## Ato Sam

I build Claude Code systems that take over repeat work and keep the knowledge behind it organised and current.

Most of what I build runs my own week first. If it doesn't earn its place there, it doesn't ship.

### The system I run on

My working system is built on Claude Code. It's private because it touches my inbox and my leads, but here is what it holds:

- **37 custom skills.** Each one is a written procedure with a goal, checks that pass or fail, and rules that carry the reason behind them.
- **141 Python tools,** command-line scripts built stdlib-first, so the core keeps working without Claude Code.
- **374 logged working sessions.** Hooks record each session and bring up the loose ends at the start of the next one.
- **A friction loop.** Every skill ends with a short debrief of what was slow or broke. When the same problem is flagged twice, its rule gets fixed before the next use, and a weekly audit counts the open flags.
- **Scheduled runs:**
  - a morning brief that sorts two inboxes, lists the day's calendar and clears follow-up reminders once a reply arrives
  - a job-search pipeline that scores postings against my CV and drafts tailored applications
  - an outreach engine that puts every message on a review page so a person approves each send

### Public work

| Repo | What it is |
|------|------------|
| [openGym](https://github.com/DuarteSantos8/openGym) | Open-source gym tracker (25k+ stars). [My commit](https://github.com/DuarteSantos8/openGym/commit/6164e9f) mapping 12 more Hevy exercise titles to its catalogue is merged into main |
| [lead-research-agent](https://github.com/theatosam/lead-research-agent) | Scores B2B prospects against a written client profile and drafts one email per qualified lead for review. Python + Claude |
| [lead-capture-crm](https://github.com/theatosam/lead-capture-crm) | Form to Google Sheets CRM to confirmation email to a day 3 and day 7 follow-up, with no duplicate sends. Python + Flask |
| [ato-sam-landing](https://github.com/theatosam/ato-sam-landing) | Source for [theatosam.com](https://theatosam.com). Static HTML and CSS, with structured data for search and AI answers |

### Live sites

- [theatosam.com](https://theatosam.com): my writing and work
- [feedingforchrist.org](https://feedingforchrist.org): site and donor documents for a mission charity
- [ncce-aan.vercel.app](https://ncce-aan.vercel.app): a public office's report archive, turned into structured data on 103,082 people reached

**Stack:** Python, Claude Code (skills, hooks, MCP servers, subagents), Claude API, HTML/CSS, Google Workspace APIs, Playwright, Git

Accra, Ghana · [LinkedIn](https://linkedin.com/in/theatosam)
