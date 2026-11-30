# Claude Code Brief: Private AI Ops (kalgit28/ai-solutions)

How to use: open Claude Code in a clone of `kalgit28/ai-solutions` and paste:
"Read CLAUDE_CODE_BRIEF.md. Do Phase 0 only, then stop and report in 5 lines."
Then run one phase per session the same way. Never ask it to do all phases at once.

---

## 1. Context (keep this short in your head)
B2B AI consulting for $10M-$30M traditional firms with no CTO (contractors, clinics).
Model copied from Jon Cheney (GenAIPI): free AI readiness test opens the door, $15,000
company-wide assessment + staff workshop, then a Fractional Chief AI Officer retainer
($7,500 to $25,000/mo) that installs a sticky system: CEO Command Center, Slack agents,
and (our edge) a private AI server or BYOK zero-data-retention setup.
Sales framework: STE (Strategy, Transformation, Education). Already built: `index.html`,
`command-center.html` (4-tab demo), `pitch-hub.html` (phone playbook), `NEXT_STEPS.md`.

## 2. Token rules (follow every session)
1. Main session builds code itself. Only the 3 agents below exist. No other subagents.
2. Never read a whole HTML file. Use `grep -n` to find the spot, then read 40 lines around it.
3. Edit with small targeted replacements. Never rewrite a file that already works.
4. Agents fill templates; they never write outreach or reports from scratch.
5. Agents write results to CSV/JSON files, and reply in 3 lines max.
6. One phase per session. Stop at the end of the phase and report: files changed, checks run, next phase.
7. No planning documents, no summaries of the code, no re-explaining this brief.

## 3. Hard rules for every page
- Single-file HTML, Tailwind CDN, vanilla JS, mobile-first at 390px, dark slate/indigo theme.
- Zero em-dashes and en-dashes anywhere. Check: `grep -nP '[\x{2013}\x{2014}]' *.html *.md`
- No JS errors: extract inline scripts and run `node --check`; click-test with jsdom if available.
- Brand placeholder "Private AI Ops". Sample firms and numbers are labeled illustrative.
- Commit after each phase with a clear message. Push to `main` (this repo has no reviewers).

## 4. Agents (create these files in Phase 0)

`.claude/agents/prospector.md`
```
---
name: prospector
description: Weekly. Finds 50 target companies and appends them to data/prospects.csv.
tools: WebSearch, WebFetch, Read, Write, Bash
model: haiku
---
Find US companies with $10M-$30M revenue, 25-150 employees, no CTO or in-house IT leader,
in: commercial HVAC/mechanical, commercial electrical, general contractors, painting,
masonry, pool builders, multi-site clinics, dental groups. Prefer the region in
data/config.json. Skip any company already in data/prospects.csv.
Append rows: company,website,city,industry,est_revenue,owner_name,owner_linkedin,hook,status
"hook" = one specific fact (new location, hiring an admin/ops role, award, project).
status = "new". Stop at 50 new rows. Reply with only the count added.
```

`.claude/agents/personalizer.md`
```
---
name: personalizer
description: Daily. Fills outreach templates for 20 new prospects.
tools: Read, Write, Bash
model: haiku
---
Read data/config.json and the templates in templates/outreach/. Take the first 20 rows in
data/prospects.csv with status "new". For each, replace [First Name], [Company], [City],
[Industry], [Hook], [Your Name], [Demo Link] and write one row per message to
data/outreach.csv: company,channel,subject,body. Channels: linkedin, email, sms.
Do not change template wording except the placeholders. Set those prospects to "queued".
Reply with only the count filled.
```

`.claude/agents/delivery.md`
```
---
name: delivery
description: Per client. Turns assessment results into a report, tier pick and proposal.
tools: Read, Write
model: sonnet
---
Input: data/clients/<slug>/assessment.json (scores, headcount, revenue, data rules,
peak concurrent users). Fill templates/report.md and templates/proposal.md into
data/clients/<slug>/. Pick the private AI tier with the rules in templates/tiers.md.
Only fill placeholders and the 3 "findings" bullets. Reply with the two file paths.
```

## 5. Phases

**Phase 0: Repo cleanup and setup**
1. Delete the broken extension-less files if present: `index`, `command-center`, `pitch-hub`, `next-steps`.
2. Confirm `index.html`, `command-center.html`, `pitch-hub.html`, `NEXT_STEPS.md` exist and are full files
   (command-center.html is about 40 KB). If missing, stop and ask me to provide them.
3. Create the 3 agent files above, plus `data/config.json`
   (`{"your_name":"","region":"","demo_link":"https://kalgit28.github.io/ai-solutions/command-center.html","formspree_id":""}`)
   and an empty `data/prospects.csv` with the header row.
4. Commit and push.

**Phase 1: Outreach templates (makes the agents cheap)**
1. Using `grep`, copy the LinkedIn, email and SMS scripts out of `pitch-hub.html` into
   `templates/outreach/linkedin.txt`, `email.txt`, `sms.txt` (one message per block, separated by `---`).
2. Add `[Hook]` to the first line of the LinkedIn note and email 1.
3. Commit.

**Phase 2: Free assessment page (the door opener)**
Build `assessment.html`: 12 questions (8 AI skill, 4 data risk such as "Do staff paste customer data into
public AI tools?"), score 0-100 for each, band label, 3 recommendations, and a form (name, company, email,
headcount, revenue range) that posts to Formspree using `formspree_id` (mailto fallback if empty).
Results screen offers "Book your $15,000 company-wide assessment" linking to a placeholder Calendly URL.
Link it from `index.html` and `pitch-hub.html`. Commit.

**Phase 3: Private AI Tier Recommender (Tab 5 of command-center.html)**
Inputs: staff, peak concurrent users, main use (drafting / agents and long reports), strict data rules (y/n),
monthly AI seat price. Output: recommended path (BYOK, Hybrid or In-house) and tier:
- Tier 0 Starter Box: 5-15 staff, light use. Mac mini 64GB or Strix Halo 128GB, about $2k-$3k.
- Tier 1 Team Server: 15-40 staff. DGX Spark or Mac Studio 128GB, about $4.7k.
- Tier 2 Department Server: 40-100 staff, agents. 1-2x RTX PRO 6000 96GB, $20k-$35k.
- Tier 3 Premium Private Cloud: 100+ staff, heavy agents. 4-8x RTX PRO 6000, $60k-$150k+.
Show models it runs, install fee, monthly fee, and payback vs seat cost. Label prices "quote before selling".
Also save the same rules as `templates/tiers.md`. Commit.

**Phase 4: Delivery templates**
Create `templates/report.md` (assessment results report, 1 page) and `templates/proposal.md`
(Phase 1 $15,000 assessment + workshop, $2,500 pilot fallback, retainer tiers $7,500 / $10,000 /
$12,500 / $25,000 Fractional Chief AI Officer, private AI tier). Placeholders in [Brackets]. Commit.

**Phase 5: Run the machine (no building)**
- Weekly: `claude -p "Use the prospector agent."`
- Daily: `claude -p "Use the personalizer agent."` then I copy messages from data/outreach.csv.
- Per client: `claude -p "Use the delivery agent for <slug>."`

## 6. Done means
All pages load at https://kalgit28.github.io/ai-solutions/ with zero JS errors and zero em-dashes,
the three agents run, and each phase is one commit on `main`.
