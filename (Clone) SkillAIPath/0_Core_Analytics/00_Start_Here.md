# EduFin - Data Analytics with AI



**SkillAIPath: EduFin · 72 Hours · Experience Certificate: Data & AI Analytics with Databricks and GitHub**



**WhatsApp Community:** https://chat.whatsapp.com/LCF1uMhYTCQIF18hm384RF



---



## System Architecture



```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                       EDUFIN - DATA ANALYTICS WITH AI                                       │
│                         72-Hour Experience · At Your Own Speed · 7 Points to Certify                        │
├────────────────────────────────┬──────────────────────────────┬─────────────────────────────────────────────┤
│  1 · DATA  (Done)              │  2 · ANALYSIS  (Solved)      │  3 · YOUR BUILD  (You Build)                │
│                                │                              │                                             │
│  0_Data_Setup                  │  1_Portfolio Health          │  DAY 1 · QUICK WIN (everyone)               │
│  Loads the loan book:          │  2_Customer Risk             │    > 3 dashboards (PH · CR · TA)            │
│  5K loans (dev)                │  3_Time Analysis             │    > 3 Genie Q&A Agents                     │
│  500K loans (main)             │  4_Cost Tracking             │    > Independent Engineer Recording Session │
│                                │  Runs as ONE Analytics Job   │  -> Ship PR #1 (3 pts)                      │
│  Tables:                       │  (deployed, one-click re-run)│  ------------------------------             │
│  sap_dev.edufin_regional.loans │  of the whole foundation.    │  DAY 2 · ONE TECH + ONE BUSINESS BLOCK      │
│  sap_dev.edufin_national.loans │                              │  TECHNICAL (pick one or more)               │
│  + customers                   │                              │    > A - Default Watchlist                  │
│                                │                              │    > B - Overdue Triage                     │
│                                │                              │    > C - Alert Automation                   │
│                                │                              │    > D - Institution League Table           │
│                                │                              │  BUSINESS (pick one or more)                │
│                                │                              │    > A - CIBIL Cutoff Trade-off             │
│                                │                              │    > B - Expansion Stress Test (Rs 50 cr)   │
│                                │                              │    > C - Agent Bricks Knowledge Assistant   │
│                                │                              │    > D - Where to Deploy the Rs 50 cr       │
│                                │                              │  Lead Engineer Recording Session (1 pt)     │
│                                │                              │  -> Ship PRs (3 pts)                        │
│                                │                              │  ------------------------------             │
│                                │                              │  DAY 3 · PRESENT & CERTIFY                  │
│                                │                              │    > Catch up on missed wins                │
│                                │                              │    > Present Portfolio + Findings (1 pt)    │
│                                │                              │  7 pts = certificate · 72-hour cycle        │
└────────────────────────────────┴──────────────────────────────┴─────────────────────────────────────────────┘
```



**You are here.** You're an analytics engineer for **EduFin**, an education lender with ₹22,458 crore deployed across 500,000 loans. The CFO needs a portfolio assessment before approving ₹50 crore of new lending.



> **Your task:** Take the completed portfolio analysis to production in one 72-hour cycle, at your own speed.



---



## What's Already Done (The Foundation)



- The EduFin portfolio analysis is **complete and running** as an Analytics Job (`00_Master_Start_SkillAI_Data_Analytics dev`)
- Find it under Jobs - view its runs and re-run it anytime

Three investigations have been solved with full SQL:



| # | Investigation | Key Outputs | Dataset |
|---|---|---|---|
| 1 | **Portfolio Health** | Default rates, risk segmentation, financial exposure, health classification | `sap_dev.edufin_regional.loans` |
| 2 | **Customer Risk** | CIBIL risk, age demographics, income patterns, top 50 defaulters | `sap_dev.edufin_national.loans` + `customers` |
| 3 | **Time Analysis** | Monthly trends, institution performance, cohort tracking, loss forecasting | `sap_dev.edufin_national.loans` |



> **The Analytics Job runs the whole foundation in one click:**

>

> `01_SQL_Fundamentals` → `0_Data_Setup` → `1_Portfolio Health` · `2_Customer Risk` · `3_Time Analysis` · `4_Cost_Tracking` (the four analyses run in parallel)



> <span style="color: #7C3AED; font-weight: 700;">Full business requirements</span> - See `Business_Requirements.md` for all stakeholder quotes, KPI definitions, and how each investigation connects to your builds.



**Your job now:** Build what an engineer builds after the SQL is done.



---



## Optional: SQL Refresher



New to SQL? Run `01_SQL_Fundamentals` first (3-4 hours). Covers JOINs, WHERE, GROUP BY, HAVING, CTEs.

Then return here and begin the 72-hour cycle.



---



## EduFin - Execution Plan

**Duration:**

- 72-hour cycle · ~9-12 focused hours, at your own speed
- The sessions are for everyone: Independent Engineer Recording Session released at 3 hours, Lead Engineer Recording Session at 24 hours, live invite-only session on the last day (Arch Review + Sprint Plan + Tech Session)
- Certification is for the Market Portfolio track - Data & AI Analytics Enthusiasts

**How it works:**

- Everything launches at once - all builds, videos, and links are live from the start, you go at your own speed
- The 72-hour cycle is the only clock
- Day 1: the quick win - 3 dashboards + 3 Genie Agents (PH · CR · TA)
- Day 2: the build day - one Technical block + one Business block + the Lead Engineer Recording Session
- Day 3: present - and cover anything missed
- The sessions are for everyone - on the Market Portfolio track they carry 2 of the 7 points
- Every deliverable ships as a PR
- The SQL analysis and Analytics Job are already completed - do not rebuild them, use them as the foundation for everything below

Every win you finish earns points - see **Points & Certification** below.

Everything you need to read lives in this one document.

**How submission works:**

- Push your PR to submit each block - PRs are submissions, not code reviews
- After you submit, take the answer key and self-check your numbers
- Your attempt first, the key second - always
- On Day 3 you defend your choices on camera - the key cannot speak for you

### Day 1 - Quick Win: 3 Dashboards + 3 Genie Agents

**Goal:** Build your first working artifacts fast and see how a modern engineering team operates - a business request all the way to production.

- **Quick win (~2-3 hours, 2 points):** Replicate the solved analyses into 3 dashboards + 3 Genie Agents - Portfolio Health, Customer Risk, Time Analysis - the two build guides below, 1 point per set. With AI assistance they land fast.
- **Compare against the solved analysis:** your numbers must match the existing solution - if any differ, note what you found.
- **Business context (30 min):** Read `Business_Requirements.md`. Review what `1_Portfolio Health`, `2_Customer Risk`, `3_Time Analysis`, and `4_Cost Tracking` solved - and, more importantly, what they never touched.
- **Independent Engineer Recording Session (1 point):** a business request through the full Data & AI production lifecycle - watch the recording (released 3 hours after you onboard), then post your POV/feedback. See the SkillAIPath Experience section below.
- **Ship PR #1** - the 3 dashboards + 3 Genie Agents (PH · CR · TA), and Day 1 is worth 3 points.

Want to see where this ends? Open `03_Portfolio_Kit/1_Sample_Portfolio.md`. By Day 3, that page is yours.

### Day 2 - Build: One Technical Block + One Business Block

**Goal:** Build one working artifact, then make or save EduFin actual money and defend the number.

- **Pick ONE Technical Impact block (1-1.5 hrs):**
  - **A - Default Watchlist:** score all 306,023 Active loans (₹14,145 cr) using historical default patterns - SQL band rates earn a pass; a PySpark ML model earns the nod → publish the top 100 by expected default amount
    *First move:* join `loans` + `customers` (the join is in `2_Customer Risk`). Only finished loans can teach you the pattern.
  - **B - Overdue Triage:** rank the 39,785 Overdue loans (₹1,797.5 cr) - never analyzed on their own - by expected loss → the collections call order for tomorrow morning
    *First move:* filter `loans` to `loan_status = 'Overdue'`, then rank by what you would lose.
  - **C - Alert Automation:** make the analysis self-monitoring - a monitor query + a scheduled SQL alert that fires if the default rate crosses the board's 15% risk-appetite line, plus a 5-line runbook for whoever receives it
    *First move:* one query - defaulted rupees / total rupees. `1_Portfolio Health` shows the pieces.
  - **D - Institution League Table:** rank the 50 lending institutions by rupee default rate and flag every one above the board's 15% risk-appetite line → name the top 3 to watch and the top 3 to copy
    *First move:* `loans` alone, grouped by `institution_id`, rupee-weighted rate.
- **Ship your technical block PR** - the block + its writeup, before the day ends.

#### Technical block roadmaps (pick yours, walk it end to end)

**A - Default Watchlist**

| Step | Time | Action |
|---|---|---|
| 1 | 10 min | Join `loans` + `customers` on `customer_id` (the join is in `2_Customer Risk`). Keep `loan_id`, `full_name`, `cibil_score`, `annual_income`, `age`, `loan_amount`, `interest_rate`, `loan_status`. |
| 2 | 15 min | Build the training set: finished loans only (`Closed` + `Defaulted`). Label each loan 1 if `Defaulted`, else 0. |
| 3 | 30 min | Pick your scorer. A pass: historical default rate per CIBIL band. The nod: a logistic regression on `cibil_score`, `annual_income`, `age`, `loan_amount`, `interest_rate`. |
| 4 | 20 min | Score the `Active` loans. Expected loss = p(default) × `loan_amount`. Sort by expected loss, take the top 100. |
| 5 | 10 min | Write it up: total rupees in the top 100, your method in one line, one honest limit. Push your PR. |

**B - Overdue Triage**

| Step | Time | Action |
|---|---|---|
| 1 | 10 min | Filter `loans` to `loan_status = 'Overdue'`. Join `customers` for scores and names. |
| 2 | 20 min | Estimate p(default) for each overdue loan: band rates, or the same finished-loans model as Block A. |
| 3 | 15 min | Expected loss = p(default) × `loan_amount`. Sort descending. The top of the list is tomorrow morning's first call. |
| 4 | 15 min | Sanity check: total rupees in your top 100 calls against the ₹1,797.5 cr overdue book. One line on what collections does first. |
| 5 | 10 min | Write it up: the number, the method, one limit. Push your PR. |

**C - Alert Automation**

| Step | Time | Action |
|---|---|---|
| 1 | 15 min | Write the monitor query: defaulted rupees / total rupees, one number (`1_Portfolio Health` shows the pieces). |
| 2 | 20 min | Make it a scheduled SQL alert: refresh schedule, threshold at the board's 15% line, destination. |
| 3 | 15 min | Test it honestly: drop the threshold below the current rate so it fires once, then put it back to 15. |
| 4 | 10 min | Write the 5-line runbook for whoever receives it: what the number means, what to check first, who to tell. |
| 5 | 10 min | Screenshot the fired alert with the runbook. Push your PR. |

**D - Institution League Table**

| Step | Time | Action |
|---|---|---|
| 1 | 15 min | Group `loans` by `institution_id`: total `loan_amount` lent and total `loan_amount` defaulted. Rupee rate = defaulted / lent. |
| 2 | 10 min | Keep institutions with real volume (at least ₹100 cr lent) so small books do not top the table. |
| 3 | 15 min | Sort by rupee rate. Flag every institution above the 15% risk-appetite line. |
| 4 | 15 min | Name the top 3 to watch (worst rates) and the top 3 to copy (best rates at volume). |
| 5 | 10 min | One table, one line of judgment. Push your PR. |

- **Pick ONE Business Impact block (1-1.5 hrs):**
  - **A - Cutoff Trade-off Curve:** price the stated-but-never-proven 600→650 CIBIL recommendation - for cutoffs 600/625/650/675 compute volume declined (₹) vs defaults avoided (₹), then recommend your cutoff
    *First move:* band `cibil_score` the way `2_Customer Risk` does, then group by band.
  - **B - Expansion Stress Test:** simulate the ₹50 crore decision at the current lending mix vs a tightened mix → expected new defaults and the resulting portfolio default rate → approve / pause / counter-offer
    *First move:* compute the default rate of today's mix, then re-run it with your tightened mix.
  - **C - Agent Bricks Delivery:** build a Knowledge Assistant over the business documents, validate it against ground-truth numbers, then price the engineer-hours saved and define the delivery SLA
    *First move:* your test set is the ground-truth numbers in `Business_Requirements.md`.
  - **D - Where to Deploy:** the board approved the ₹50 cr. Rank the cities by historical default rate and recommend where the money goes → state the expected default rate on your ₹50 cr and how much it saves against the current mix
    *First move:* join `customers` (it holds `city_id`) to `loans`, rupee default rate per city.
- **Ship your business block PR** - the block + a 1-page rupee memo (problem → number → recommendation → trade-off).
- **Lead Engineer Recording Session (1 point):** the recording releases 24 hours after you onboard - see the SkillAIPath Experience section below.

#### Business block roadmaps (pick yours, walk it end to end)

**A - Cutoff Trade-off Curve**

| Step | Time | Action |
|---|---|---|
| 1 | 15 min | Join `loans` + `customers`. Band `cibil_score` the way `2_Customer Risk` does. Historical default rate per band. |
| 2 | 30 min | For each cutoff (600 / 625 / 650 / 675): the rupees that would have been declined, and the defaulted rupees that would have been avoided, if loans below that cutoff had been rejected. |
| 3 | 15 min | Both rows in one table. The trade: rupees of business given up per rupee of default avoided. |
| 4 | 15 min | Recommend your cutoff in one line, with the trade-off stated out loud. |
| 5 | 15 min | Write the 1-page memo: problem, number, recommendation, trade-off. Push your PR. |

**B - Expansion Stress Test**

| Step | Time | Action |
|---|---|---|
| 1 | 15 min | Current lending mix: each CIBIL band's share of rupees lent, and each band's historical default rate. |
| 2 | 30 min | Spread the ₹50 cr across the current mix. Expected new defaults = sum of (share × ₹50 cr × band rate). New portfolio default rate on the enlarged book. |
| 3 | 20 min | Build a tightened mix (shift share away from the weakest bands) and run the same math. |
| 4 | 15 min | Verdict: approve / pause / counter-offer. Expected defaults both ways, portfolio rate both ways. |
| 5 | 10 min | Memo, then push your PR. |

**C - Agent Bricks Delivery**

| Step | Time | Action |
|---|---|---|
| 1 | 20 min | Create a Knowledge Assistant over `Business_Requirements.md` and this file. |
| 2 | 30 min | Validate it against ground truth: ask the CFO, CRO, and collections questions and check every answer against the numbers in the BRD. Log what it gets right and wrong. |
| 3 | 20 min | Price it: which recurring questions it replaces, and the engineer-hours saved per month. |
| 4 | 15 min | Define the delivery SLA: what it answers, how fast, who owns it, when it escalates to a human. |
| 5 | 15 min | Memo, then push your PR. |

**D - Where to Deploy the ₹50 cr**

| Step | Time | Action |
|---|---|---|
| 1 | 15 min | Join `customers` (it holds `city_id`) to `loans`. Rupee default rate per city. |
| 2 | 10 min | Keep cities with real lending history (at least ₹50 cr) so tiny books do not win. |
| 3 | 20 min | Rank the cities, pick the best five, place ₹10 cr in each. |
| 4 | 15 min | Expected defaults on your ₹50 cr = sum of (₹10 cr × city rate). Compare against the current mix. State the saving. |
| 5 | 10 min | Memo: where the money goes, the rate you expect, the rupees it saves. Push your PR. |

### Day 3 - Showcase & Certification

**Goal:** Prove it - on camera. The video *is* the presentation - and Day 3 is your catch-up: cover any wins you missed on Day 1 or Day 2, no gates.

**Record your showcase video (2-3 minutes, 1 point)** - camera on, screen shared, one take is fine. Upload it to Google Drive; you will submit the link through the Google Form at the end of the cycle:

| Segment | Time | What you say |
|---|---|---|
| The problem | ~20 sec | The business ask you picked (e.g. "₹50 cr expansion on the table, and nobody had priced it") |
| What you built | ~60 sec | Show the artifact - watchlist, alert, trade-off table, memo - on screen |
| The number | ~30 sec | The one rupee number that carries your recommendation - said clearly, once |
| The recommendation | ~30 sec | Your verdict and the trade-off you accepted - like you're telling the board |
| What's next | ~20 sec | What a senior engineer would ask before trusting it - your own stated limitation |

**Rules:** no reading code line-by-line, no tool walkthroughs. Decisions and numbers, not features. If your video could have been recorded before you built anything, re-record it.

**Why this matters:** most new graduates show school projects that sit still and never run again. Your repo runs. It holds your choices, your rupee numbers, and your name. That is what gets you called in.

**Adapt your portfolio - make the repo yours.** When the program ends, your GitHub copy becomes your portfolio:

- **Keep:** the two cover READMEs (root and `02_EduFin`) and the five solved analysis notebooks - the foundation your work stands on
- **Remove:** `01_SQL_Fundamentals`, `00_Start_Here.md`, `Business_Requirements.md`, and the `03_Portfolio_Kit/` folder - your portfolio shows your work, not our instructions
- **Personalize:** rename the repo and write both READMEs in your own words. Build from `03_Portfolio_Kit/0_Portfolio_Template.md`. Look at `03_Portfolio_Kit/1_Sample_Portfolio.md` (Vivek Rathore's version) to see how good it should be. Do not copy him. Your blocks and your numbers make yours different.
- **Pin it:** add the repo to your GitHub profile's pinned repositories - the first thing every recruiter sees

**Submit feedback:** what felt like real work vs a course exercise, where you hit the wall, what you'd want next. The feedback link is posted in the WhatsApp community after the showcase.

**Post your testimony:** once Days 1 and 2 are done, your session lead posts the referral form and your referral link in the WhatsApp community. Pick a sample from `03_Portfolio_Kit/2_Testimony_Samples.md`, put your numbers in it, and post it on LinkedIn, Instagram, or WhatsApp with **#EduFin_Presented**. Every post ends with your referral link.

**Certification:** 7 points within the 72-hour cycle - for the Market Portfolio track, Data & AI Analytics Enthusiasts. Full points table in **Points & Certification** below. Upload your presentation recording to Google Drive and submit the link through the Google Form: https://forms.gle/xgCPa2jwcjCib6G49.

## Points & Certification

**Certification is for the Market Portfolio track - Data & AI Analytics Enthusiasts.** Everything is engagement - 7 points close the Experience Certificate inside the 72-hour cycle. The sessions themselves are for everyone.

**Day 1 - Quick Win - 3 points**

| Win | Points |
|---|---|
| 3 analysis dashboards (PH · CR · TA) | 1 |
| 3 Genie Q&A Agents | 1 |
| Watch the Independent Engineer Recording Session + your POV/feedback | 1 |

**Day 2 - Build - 3 points**

| Win | Points |
|---|---|
| One Technical Impact block (A / B / C / D) | 1 |
| One Business Impact block (A / B / C / D) | 1 |
| Watch the Lead Engineer Recording Session + your POV/feedback | 1 |

**Day 3 - Showcase - 1 point**

| Win | Points |
|---|---|
| Present your portfolio + findings | 1 |

- **7 points = Experience Certificate, inside the 72-hour cycle**
- Cover any missed Day 1 or Day 2 wins on Day 3 - no gates
- Provide your testimony and referral link to close the cycle
- Extra Technical or Business blocks earn 1 point each

---

## Quick Win: 3 Dashboards + 3 Genie Agents

- Complete **both build guides** below - at least 3 dashboards + 3 Genie Agents (Portfolio Health, Customer Risk, Time Analysis)
- This is the Quick Win, full stop - Day 2 is where the blocks begin

---



### <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#2563EB" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="vertical-align: middle;"><rect x="3" y="3" width="7" height="9" rx="1"/><rect x="14" y="3" width="7" height="5" rx="1"/><rect x="14" y="12" width="7" height="9" rx="1"/><rect x="3" y="16" width="7" height="5" rx="1"/></svg> 3 Analysis Dashboards (Quick Win)



**Goal:** Turn the solved SQL into executive-grade dashboards the board can use.



**What you build:**



- **Portfolio Health Dashboard** - Default rate gauge, status distribution (count + rupee value), Red/Yellow/Green health classification

- **Customer Risk Dashboard** - CIBIL band risk heatmaps, age/income/employment cross-analysis, top 50 defaulters table

- **Time Analysis Dashboard** - Default trend lines with 3-month moving average, cohort performance matrix, cumulative loss trajectory



> **Business question:** **Can the board approve the ₹50 crore expansion budget?**



#### Roadmap



| Step | Time | Action |
|---|---|---|
| 1 | 30 min | Review solved SQL in each investigation notebook and understand what data each query produces. |
| 2 | 1 hr | Create dashboard datasets by adapting SQL queries from the solved notebooks. Point them at `sap_dev.edufin_national` - that is the book the board asks about. |
| 3 | 1.5 hr | Build the Portfolio Health Dashboard, starting with the CEO's Requirement 5 (Executive Health view). |
| 4 | 1.5 hr | Build the Customer Risk Dashboard with CIBIL bands, income segments, and the top 50 defaulters. |
| 5 | 1 hr | Build the Time Analysis Dashboard with monthly trends, cohort matrix, and loss trajectory. |
| 6 | 30 min | Test stakeholder questions, verify filters, and polish the layout. |
| 7 | 15 min | Commit changes to GitHub and share the PR or record an explanation. |


#### Lead Engineer Guidance



- **Start with the CEO's dashboard** (Investigation 1, Requirement 5) - it's the single most impactful view. If the CEO can answer "Should we approve ₹50 crore?" from one screen, you've delivered.

- **Show BOTH count and rupee value** for status distribution - the CRO specifically asked for this dual view. A status with 10 loans but ₹2 crore exposure is different from 100 loans at ₹20 lakh.

- **Use the health classification as a big-number widget:** below 5% = green, 5-10% = yellow, 10-15% = orange, >15% = red. Board members want Red/Yellow/Green, not decimals.

- **Don't recreate the SQL** - copy from the solved notebooks and adapt. The queries are already correct.

- **Widget mapping:** Counter widgets for totals (loans, value, default rate, at-risk capital). Bar charts for distributions (status, loan size, CIBIL bands). Line charts for trends (monthly defaults, 3-month moving average). Table widget for top 50 defaulters.

- **Add filters:** Institution, loan size segment, time period. Let stakeholders drill down.

- **Test:** Can the CEO answer the ₹50 crore question by looking at your dashboard? If yes, ship it.



---



### <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#16A34A" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" style="vertical-align: middle;"><path d="M12 3l1.9 5.8a2 2 0 0 0 1.3 1.3L21 12l-5.8 1.9a2 2 0 0 0-1.3 1.3L12 21l-1.9-5.8a2 2 0 0 0-1.3-1.3L3 12l5.8-1.9a2 2 0 0 0 1.3-1.3L12 3z"/></svg> 3 Genie Q&A Agents (Quick Win)



**Goal:** Create self-serve analytics for non-technical stakeholders.



**What you build:**



- **Genie Agent 1: Portfolio Q&A** - "What's our default rate?", "What's our at-risk capital?", "Should we approve expansion?"

- **Genie Agent 2: Customer Risk Q&A** - "Which segments have the highest defaults?", "Who are our top 50 defaulters?", "Should we stop lending to <3L income?"

- **Genie Agent 3: Collections Q&A** - "Which institutions should we exit?", "What's the projected loss next quarter?", "Rank customers by risk tier"



> **Business question:** **Can stakeholders get answers without waiting on engineering?**



#### Roadmap



| Step | Time | Action |
|---|---|---|
| 1 | 30 min | Review solved SQL and identify stakeholder questions from `Business_Requirements.md`. |
| 2 | 1 hr | Create Genie Space 1: Portfolio Q&A. Add tables, configure the system prompt, and test. |
| 3 | 1 hr | Create Genie Space 2: Customer Risk Q&A. Add tables, configure the system prompt, and test. |
| 4 | 1 hr | Create Genie Space 3: Collections Q&A. Add tables, configure the system prompt, and test. |
| 5 | 45 min | Test all three Genie Spaces using stakeholder questions from the BRD. |
| 6 | 15 min | Commit changes to GitHub and share the PR or record an explanation. |



#### Lead Engineer Guidance



- **Write clear system prompts** - tell each agent what tables are available, what business context it should use, and what the data means. A good prompt: "You are a portfolio risk analyst for an education lending company. Tables: loans, customers. Default rate = defaulted loans / total loans. Health classification: <5% healthy, 5-10% moderate, 10-15% high, >15% critical."

- **Test with the real stakeholder quotes** from `Business_Requirements.md` - those are the actual questions the CFO, CRO, and Collections Manager will ask. If the Genie can't answer them, adjust the prompt.

- **Verify:** Can the CFO ask "What's our default rate?" in plain English and get an accurate, data-backed answer without writing SQL? If yes, ship it.



---



## SkillAIPath Experience

**The sessions are for everyone** - you do not need to build the Market Portfolio to join.



### Session 1: Independent Engineer Recording Session



**The recording releases 3 hours after you onboard - posted in the WhatsApp community.**



- Where your current path stands against the market - what the market actually demands
- How AI assists engineers - what you need to own



| Area | Knowing the Tool | Operating It |
|---|---|---|
| Databricks | Run a notebook | Schedule, monitor, and recover the job |
| PySpark | Transform a DataFrame | Choose full load or incremental MERGE |
| SQL | Write a query | Own the model behind the dashboard |
| AI Agents | Prompt a model | Review and ship what AI drafted |


**See what it means to operate independently rather than simply know individual tools.**



---



### Session 2: Lead Engineer Recording Session



**The recording releases 24 hours after you onboard - posted in the WhatsApp community.**



- What to build
- Multi AI agent execution
- Handling multiple teams
- Ownership beyond your own work:
  - Efficient task allocation
  - Technical training
  - Team profile improvement
  - Client meetings and updates
  - Escalations, blockers and SLAs



**Build the habit of documenting your own work first, then extend it to the team.**



---



### Session 3: Arch Review + Sprint Plan + Tech Session (invite-only)



**Live on the last day - your invite lands in the WhatsApp community.**



---



## Support Model



```

┌──────────────────────────┐  ┌──────────────────────────┐  ┌──────────────────────────┐

│  WhatsApp Community      │  │  WhatsApp Moderator      │  │  Redirection Support     │

│  (Questions & Community) │  │  (Operational Support)   │  │  (How-to Questions)      │

│                          │  │                          │  │                          │

│  Ask questions           │  │  Access issues           │  │  Ask how to build it     │

│  Share PRs               │  │  Setup problems          │  │  → We point you to the   │

│  Collaborate             │  │  Environment questions   │  │    right prompt, video   │

│                          │  │  (NOT tech debugging)    │  │    or direction          │

└──────────────────────────┘  └──────────────────────────┘  └──────────────────────────┘

```



**No code review and no debugging here - redirection only.** Ask how to build something and we point you to the right prompt, video, or direction. Technical support is reserved for our advanced program.



---



## What You Get



| What | Details |
|---|---|
| Independent Engineer Recording Session | Released 3 hours after onboarding |
| Lead Engineer Recording Session | Released 24 hours after onboarding |
| Arch Review + Sprint Plan + Tech Session | Live on the last day - invite-only |
| EduFin Self-Serve Build | 72-hour cycle, at your own speed |
| Experience Certificate - SkillAIPath: EduFin · Data & AI Analytics with Databricks and GitHub · 3 Days Experience | 7 points within the cycle |
| Redirection Support | The right prompt, video, or direction - fast |


---



## Engineering Mindset



**Always:**



- Recommend even with uncertainty

- Justify with data and trade-off analysis

- Show your work (SQL + interpretation)

- Ask "what assumptions am I making?"

- Write clean PR updates (2-3 sentences explaining what changed)

- Document your work: **Did** / **Decided** / **Learned** / **Next**



---



## What Makes This Different



**This is how engineering decisions are made.**



### <span style="color: #DC2626; font-weight: 700;">Homework</span>



**Default Rate = 14%**



### <span style="color: #16A34A; font-weight: 700;">Engineering</span>



*Default rate is 14%, which is 2x the 7% industry median for edu loans.

I recommend pausing expansion until we:*



**1. Tighten CIBIL cutoff from 600 → 650 (reduces defaults to 9%, costs ₹8 crore revenue)**



**2. Cap loan size at ₹5L (protects from tail risk, costs ₹2 crore revenue)**



**Trade-off: Slower growth vs safer portfolio. Given 14% current rate, I prioritize safety.**

> **This is the recommendation you will price and defend yourself** in Business Block A - including whether that ₹8 crore figure survives contact with the data.



---



**The difference:** Judgment, trade-offs, recommendations.



---



## Next Steps



| Step | Action |
|---|---|
| 1 | Run `0_Data_Setup`, browse the solved notebooks, read `Business_Requirements.md`. |
| 2 | Follow the Execution Plan above - Day 1, Day 2, then Day 3. |
| 3 | 7 points inside the 72-hour cycle = Experience Certificate - for the Market Portfolio track. |

**Your roadmap** - two tracks, in parallel:

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│  1 · EDUFIN EXPERIENCE - MARKET PORTFOLIO                                                   │
│    > For Data & AI Analytics Enthusiasts                                                    │
│    > Build at your own speed - 72-hour cycle                                                │
│    > 7 points = Experience Certificate                                                      │
│                                                                                             │
│  2 · THE SESSIONS - FOR EVERYONE                                                            │
│    > Independent Engineer Recording Session - released at 3 hours                           │
│    > Lead Engineer Recording Session - released at 24 hours                                 │
│    > Live session on the last day - Arch Review + Sprint Plan + Tech Session (invite-only)  │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
```

- The sessions are for everyone - join them whether or not you build
- The EduFin experience is the Market Portfolio track, for Data & AI Analytics Enthusiasts - 7 points close the Experience Certificate
- Certificate: **SkillAIPath: EduFin · Data & AI Analytics with Databricks and GitHub · 3 Days Experience**
- What comes next is shared in the WhatsApp community


---



## Need Help?



- All support channels are in the **Support Model** section above
- PRs are submissions, not reviews - share yours as you finish each task
