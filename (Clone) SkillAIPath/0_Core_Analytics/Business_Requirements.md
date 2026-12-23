# SkillAI Path - EduFin Analytics with AI

## Business Requirements Document

### 3-Day Self-Serve Analytics Experience

---

## Program Overview

You have joined an analytics team at an education lending company. The EduFin portfolio analysis is **complete and running** as an Analytics Job - three investigations have been solved with full SQL.

**Your role now:** Take this analysis to production. Build dashboards, Genie agents, and your Technical Impact / Business Impact build blocks on top of the solved analysis.

**Datasets (already populated):**

- Investigation 1: `sap_dev.edufin_regional.loans` (3,000 customers, 5,000 loans)
- Investigations 2 & 3: `sap_dev.edufin_national.loans` and `sap_dev.edufin_national.customers` (100,000 customers, 500,000 loans)

**How to use this document:**

- Each investigation below lists the business requirements that the solved SQL addresses
- When building dashboards, Genie agents, or your Day 1 quick win and Day 2 blocks, use these requirements to understand what KPIs to visualize, what questions stakeholders will ask, and what variables to model

---

# Investigation 1: Portfolio Health Analysis

## Background Context

Our education lending business has been operating for 3+ years. Recent board meetings raised concerns about portfolio performance. The Risk Committee has requested a full health assessment before approving next quarter's lending budget of ₹50 crores.

**Dataset:** `sap_dev.edufin_regional.loans`

---

## Requirement 1: Portfolio Composition Analysis

**From:** Chief Risk Officer

> "I need to understand our current loan portfolio breakdown by status. But don't just give me counts - I need to see this from multiple angles:
>
> * What percentage of our portfolio is in each status?
> * More importantly, what's the RUPEE VALUE distribution? A status with fewer loans but higher amounts is more concerning.
> * Which status represents our largest financial exposure?
>
> The board will ask: 'Are most of our problems concentrated in volume or in value?' I need both perspectives."

---

## Requirement 2: Business Scale & Customer Concentration

**From:** CFO

> "For our investor presentation, I need the full picture of our lending operations:
>
> * How many unique customers are we serving?
> * What's our total capital deployed across all loans?
> * What's the average ticket size?
> * But here's what's critical - I also need to know our **customer concentration risk**. On average, how many loans does each customer have? Are we diversified across many customers or heavily dependent on repeat customers?
>
> Investors will ask: 'If your top customers default, how much are you exposed?' Help me answer that."

---

## Requirement 3: Risk Segmentation by Loan Size

**From:** Head of Underwriting

> "We're revising our loan approval matrix. I need a complete risk profile by loan size segments:
>
> * Break loans into Small (<₹3L), Medium (₹3-6L), and Large (>₹6L)
> * For each segment, show me:
>   * How many total loans?
>   * How many defaulted?
>   * How many overdue (early warning)?
>   * How many are performing well (Active)?
>   * **Most important: What's the DEFAULT RATE (%) for each segment?**
>
> Don't just give me counts. I need to know: 'If I approve 100 small loans vs 100 large loans, which group is more likely to default?' That percentage is what drives our policy."

---

## Requirement 4: Financial Exposure & Recovery Potential

**From:** Finance Controller

> "For our quarterly provisions, I need the complete financial picture:
>
> * What's the total rupee value in each loan status?
> * Specifically, break it down: How much is safely earning (Active), how much is successfully recovered (Closed), how much is at-risk (Overdue), and how much is likely lost (Defaulted)?
> * **Critical question:** What's our total AT-RISK capital? (Combine Defaulted + Overdue - these both need provisions)
> * Rank the statuses by financial exposure. Where is most money stuck?
>
> The auditors will ask about our provision coverage. I need exact numbers."

---

## Requirement 5: Executive Health Dashboard

**From:** CEO

> "Board meeting is Monday morning. I need ONE full view that answers their key question: **'Is this portfolio healthy enough to justify expanding lending, or do we need to hit the brakes?'**
>
> Build me a dashboard showing:
>
> * Overall portfolio size (loans & value)
> * How many loans are performing vs troubled
> * **Total default rate (%)** - this is the single most important number
> * How much capital is at-risk (Defaulted + Overdue combined)
> * **Health Classification:** Based on industry standards:
>   * Below 5% default rate = HEALTHY (green light to grow)
>   * 5-10% = MODERATE RISK (proceed with caution)
>   * 10-15% = HIGH RISK (tighten underwriting immediately)
>   * Above 15% = CRITICAL (stop new lending)
>
> I need the classification logic built in. Board members aren't analysts - they want Red / Yellow / Green signals.
>
> **Final question I must answer:** Should we approve the ₹50 crore lending budget for next quarter?"

---

## Investigation 1 - How This Connects to Your 3-Day Build

| Track | What to Build Using These Requirements |
|------|----------------------------------------|
| <span style="color: #2563EB; font-weight: 600;">Dashboards</span> | Portfolio Health Dashboard with default rate gauge, status distribution (count + value), risk classification with Red/Yellow/Green signals |
| <span style="color: #16A34A; font-weight: 600;">Genie Agents</span> | Portfolio Q&A agent - "What's our default rate?", "What's our at-risk capital?", "Should we approve the expansion budget?" |
| <span style="color: #EA580C; font-weight: 600;">Technical Impact</span> | Day 2 Block A (Default Watchlist) - use loan size, status, and default rate as features to score the Active portfolio into a top-100 watchlist |

---

# Investigation 2: Customer Risk Analysis

## Background Context

The Collections team is overwhelmed. They're recovering less than 40% of defaulted loans because they're chasing everyone equally. **We need a data-driven customer segmentation strategy** to identify high-risk profiles and prioritize recovery efforts.

**Datasets:** `sap_dev.edufin_national.loans` and `sap_dev.edufin_national.customers`

---

## Requirement 1: Credit Score Risk Profile

**From:** Head of Credit Risk

> "Our underwriting team uses CIBIL scores to approve loans, but we've never analyzed if our thresholds are working. I need a complete risk breakdown by CIBIL segments:
>
> * Segment customers into CIBIL bands (<600, 600-650, 651-700, 701-750, 750+)
> * For each segment show:
>   * How many loans are in that segment?
>   * How many defaulted?
>   * What's the default rate (%) for each segment?
>   * **Critical addition:** What's the TOTAL RUPEE EXPOSURE in each segment? (Total loan value)
>   * **Critical addition:** What's the DEFAULTED RUPEE VALUE in each segment?
>
> **Key question:** 'Are low CIBIL scores (<600) causing most defaults by count OR by value?' If low scores have small loans, the volume risk is different from value risk.
>
> Also, rank segments from highest to lowest risk so I can present clear priorities to the board."

---

## Requirement 2: Age Demographics & Risk Patterns

**From:** Product Manager

> "We're designing new loan products for different age groups. I need to understand which age segments are profitable vs risky:
>
> * Break customers into age bands (18-24, 25-35, 36-45, 46-60, 60+)
> * For each age group show:
>   * Total loans
>   * How many defaulted?
>   * Default rate (%)
>   * Total exposure (loan value)
>   * **Critical addition:** What's the AVERAGE loan size in each age group?
>   * **Critical addition:** What's the total DEFAULTED AMOUNT per age group?
>
> **Key questions:**
>
> * 'Which age group has the highest default rate?'
> * 'Which age group has lost us the most money (defaulted value)?'
> * 'Are younger customers (18-24) taking smaller loans but defaulting more, or vice versa?'
>
> I need to know: Should we focus on certain age groups and avoid others? Or adjust loan sizes by age?"

---

## Requirement 3: Income Level Risk Analysis

**From:** VP of Lending Operations

> "We're revising our income eligibility criteria. Currently we approve anyone above ₹2L annual income, but I suspect low-income customers are defaulting more. Give me the complete picture:
>
> * Segment by annual income (<3L, 3L-6L, 6L-12L, 12L+)
> * For each income bracket:
>   * How many loans?
>   * How many defaults?
>   * Default rate (%)
>   * Total defaulted amount
>   * **Critical addition:** What PERCENTAGE of our TOTAL defaults come from each income segment?
>   * **Critical addition:** What's the ACTIVE (performing) loan value vs DEFAULTED value in each segment?
>
> **Decision I need to make:**
>
> * Should we stop lending to <3L income customers entirely?
> * Should we reduce loan amounts for low-income segments?
> * Is there an income threshold below which risk becomes unacceptable?
>
> Give me the data to justify changing our minimum income requirement from ₹2L to potentially ₹3L or ₹5L."

---

## Requirement 4: Employment Type & Income Cross-Analysis

**From:** Chief Underwriting Officer

> "We know employment type matters, but we've never looked at employment + income together. I need a matrix view:
>
> * Cross-tabulate: Employment Type (Salaried, Self-employed, Business, Student) vs Income Levels (<3L, 3L-6L, 6L-12L, 12L+)
> * For each combination show:
>   * Number of loans
>   * Number of defaults
>   * Default rate (%)
>   * **Critical addition:** RANK all combinations by default rate (highest to lowest)
>   * **Critical addition:** Show the TOP 5 riskiest combinations
>   * **Critical addition:** Show total RUPEE VALUE defaulted for each combination
>
> **Key question:** 'Is a Self-employed person with <3L income riskier than a Salaried person with <3L income?'
>
> I want to create a **Risk Matrix** for loan approvals. For example:
>
> * <span style="color: #16A34A; font-weight: 600;">GREEN:</span> Salaried + 12L+ income (auto-approve)
> * <span style="color: #D97706; font-weight: 600;">YELLOW:</span> Self-employed + 6-12L (manual review)
> * <span style="color: #DC2626; font-weight: 600;">RED:</span> Student + <3L (reject or require guarantor)
>
> Give me the data to build this matrix."

---

## Requirement 5: High-Risk Customer Prioritization

**From:** Collections Manager

> "My team can only make 50 calls per day. We're wasting time on customers who've defaulted ₹50K when there are customers who've defaulted ₹5L+. **I need a priority list of the TOP 50 riskiest customers to focus recovery efforts.**
>
> For EACH customer who has defaulted, calculate:
>
> * Customer ID
> * How many times they've defaulted (default count)
> * Total amount they've defaulted
> * Their CIBIL score
> * **Critical additions:**
>   * Customer NAME (from customers table)
>   * Customer AGE
>   * Customer EMPLOYMENT TYPE
>   * Customer ANNUAL INCOME
>   * Their CONTACT NUMBER or identifier
>   * A **RISK TIER classification:**
>     * TIER 1 (Critical): Multiple defaults + High amount + Low CIBIL
>     * TIER 2 (High): Either multiple defaults OR high amount
>     * TIER 3 (Medium): Single default with moderate amount
>
> **Priority scoring logic:** Consider BOTH frequency (how many loans defaulted) AND severity (total amount). A customer with 3 small defaults might be less priority than 1 large default.
>
> **Final output:** TOP 50 customers ranked by priority score, with all their details so my team can immediately start calling them.
>
> **Business impact:** If we recover even 30% from the top 50, we could save ₹2-3 crores this quarter."

---

## Investigation 2 - How This Connects to Your 3-Day Build

| Track | What to Build Using These Requirements |
|------|----------------------------------------|
| <span style="color: #2563EB; font-weight: 600;">Dashboards</span> | Customer Risk Dashboard with CIBIL band risk heatmaps, age/income/employment cross-analysis matrix, top 50 defaulters table |
| <span style="color: #16A34A; font-weight: 600;">Genie Agents</span> | Customer Risk Q&A - "Which segments have the highest defaults?", "Who are our top 50 defaulters?", "Should we stop lending to <3L income?" |
| <span style="color: #EA580C; font-weight: 600;">Technical Impact</span> | Day 2 Block A (Default Watchlist) - CIBIL score, age, income, employment type as model features; Day 2 Block B (Overdue Triage) - prioritize collections by expected loss and risk tier |

---

# Investigation 3: Time Analysis

## Background Context

The board is concerned about increasing defaults. **We need to understand WHEN problems happen** - are defaults accelerating? Which loan batches are failing? How long do loans survive before defaulting? This temporal analysis will help us predict future losses and adjust our lending calendar.

**Dataset:** `sap_dev.edufin_national.loans`

---

## Requirement 1: Monthly Default Trend Analysis

**From:** Chief Financial Officer

> "I need to present a trend story to the board. Are defaults increasing, decreasing, or stable over time?
>
> * Show defaults month-by-month
> * Calculate month-over-month change (both absolute numbers AND percentage change)
> * **Critical additions:**
>   * What's the RUPEE VALUE of defaults each month (not just count)?
>   * Calculate month-over-month PERCENTAGE CHANGE - is it getting worse by 5% or 50%?
>   * Identify the WORST month (highest defaults) and BEST month (lowest defaults)
>   * Show a 3-MONTH MOVING AVERAGE to smooth out noise and see the real trend
>
> **Key question:** 'Are we in a worsening trend or improving trend? Should the board be worried or relieved?'
>
> If defaults are growing >20% month-over-month consistently, that's a red alert. I need to see this clearly."

---

## Requirement 2: Institution Performance & Early Warning

**From:** Head of Partnerships

> "We partner with 50+ educational institutions. Some institutions' students default faster than others. I need to identify problematic institutions:
>
> * For each institution, show:
>   * Total defaults
>   * Average days from disbursement to default
>   * Total defaulted amount
>   * **Critical additions:**
>     * What's the OVERALL average days to default across all institutions?
>     * Which institutions default FASTER than average (early warning - risky partnerships)?
>     * Which institutions default SLOWER than average (stable partnerships)?
>     * Rank institutions: TOP 10 fastest defaulting vs TOP 10 slowest defaulting
>     * Show DEFAULT RATE per institution (what % of their students default?)
>
> **Business decision:**
>
> * Institutions with <90 days to default AND high default rates → Consider ending partnership
> * Institutions with >180 days AND low default rates → Expand partnership, offer better terms
>
> I need a clear RED (exit) vs GREEN (expand) list."

---

## Requirement 3: Loan Cohort Performance Tracking

**From:** VP of Risk Management

> "We've been lending for multiple years. I need to know which loan 'batches' are performing well vs badly:
>
> * Group loans by disbursement month (cohort analysis)
> * For each cohort show:
>   * Total loans disbursed
>   * How many defaulted
>   * Default rate
>   * Risk classification
>   * **Critical additions:**
>     * How OLD is each cohort (months since disbursement)?
>     * Which cohorts have the HIGHEST default rate (worst performers)?
>     * Which cohorts have the LOWEST default rate (best performers)?
>     * Calculate EXPECTED vs ACTUAL defaults - are recent cohorts performing better or worse than older ones?
>     * Show cohort MATURITY STATUS:
>       * Immature (<12 months old) - too early to judge
>       * Maturing (12-24 months) - trend becoming clear
>       * Mature (>24 months) - final performance visible
>
> **Key question:** 'Did our underwriting changes in 2024 work? Are recent cohorts better than 2023 cohorts?'
>
> If 2024 cohorts show lower default rates than 2023, our new policies are working. If higher, we need emergency action."

---

## Requirement 4: Financial Loss Trajectory & Forecasting

**From:** Finance Controller

> "I need to show the board our cumulative loss story and forecast future losses:
>
> * Show monthly default losses AND cumulative total
> * **Critical additions:**
>   * Calculate LOSS ACCELERATION: Is the monthly loss growing or shrinking?
>   * Compare monthly loss to monthly DISBURSEMENT - what's our loss-to-disbursement ratio?
>   * Identify the month with HIGHEST single-month loss
>   * Calculate QUARTERLY summaries (Q1, Q2, Q3, Q4 each year)
>   * Show YEAR-OVER-YEAR comparison: Is 2024 worse than 2023? By how much?
>   * Based on current trend, PROJECT next quarter's expected losses
>
> **Board will ask:**
>
> * 'How much have we lost totally?' (cumulative)
> * 'Is it getting worse each month?' (acceleration)
> * 'What should we provision for next quarter?' (forecast)
>
> If cumulative losses exceed ₹10 crores and accelerating, board may stop all lending. I need accurate numbers."

---

## Requirement 5: Repayment Success Patterns

**From:** Collections Strategy Manager

> "Not all loans fail. I need to understand successful repayment patterns to replicate them:
>
> * For each disbursement cohort, show:
>   * Total loans
>   * Closed (successfully repaid)
>   * Active (still paying)
>   * At-risk (Defaulted + Overdue)
>   * Closure rate percentage
>   * **Critical additions:**
>     * Calculate ACTIVE-TO-CLOSED RATIO - are loans maturing into closures or staying active too long?
>     * Identify cohorts with HIGHEST closure rates (best performing months to replicate)
>     * Identify cohorts with LOWEST closure rates (problem months to investigate)
>     * Calculate AVERAGE time to closure for successfully repaid loans
>     * Show TREND: Are recent cohorts closing faster or slower than old cohorts?
>     * Calculate HEALTHY PORTFOLIO % = (Closed + Active) / Total
>
> **Key questions:**
>
> * 'Which disbursement months produced loans that closed quickly and successfully?'
> * 'What was different about those months?' (Season? Underwriting? Institutions?)
> * 'Should we focus lending on certain months of the year?'
>
> If we find that loans disbursed in January-March have 80% closure rates vs 40% in July-September, that's actionable intelligence for planning."

---

## Investigation 3 - How This Connects to Your 3-Day Build

| Track | What to Build Using These Requirements |
|------|----------------------------------------|
| <span style="color: #2563EB; font-weight: 600;">Dashboards</span> | Time Analysis Dashboard with default trend lines (3-month moving average), cohort performance matrix, cumulative loss trajectory, institution RED/GREEN list |
| <span style="color: #16A34A; font-weight: 600;">Genie Agents</span> | Collections Q&A - "Who are our top 50 defaulters?", "Which institutions should we exit?", "What's our projected loss next quarter?" |
| <span style="color: #EA580C; font-weight: 600;">Business Impact</span> | Day 2 Block A (Cutoff Trade-off Curve) - price the CIBIL cutoff in rupees using monthly default trends; Day 2 Block C (Alert Automation) - monitor the default rate on a schedule |

---

# Final Program Deliverables

By the end of the 3-day self-serve experience, you should have completed:

<span style="color: #16A34A; font-weight: 600;">DONE</span> **PR #1 shipped** - Day 1 quick win: your 3 dashboards + 3 Genie Agents (Portfolio Health, Customer Risk, Time Analysis)

<span style="color: #16A34A; font-weight: 600;">DONE</span> **Technical + Business block PRs shipped** - your Day 2 blocks, with the rupee memo on the business PR

<span style="color: #16A34A; font-weight: 600;">DONE</span> **Both sessions watched** - Independent Engineer + Lead Engineer videos, with your POV/feedback posted

<span style="color: #16A34A; font-weight: 600;">DONE</span> **Video submitted** - recording uploaded to Google Drive, link submitted via the Google Form

<span style="color: #16A34A; font-weight: 600;">DONE</span> **Portfolio ready** - your own personalized version of the repo, referencing the sample - ready to apply

<span style="color: #16A34A; font-weight: 600;">DONE</span> **Referral + testimony posted** with **#EduFin_Presented**

<span style="color: #16A34A; font-weight: 600;">DONE</span> **GitHub commits pushed regularly** - share your PR links in the WhatsApp community

<span style="color: #16A34A; font-weight: 600;">DONE</span> **Experience Certificate - SkillAIPath: EduFin · Data & AI Analytics with Databricks and GitHub · 3 Days Experience** - 7 points within the 72-hour cycle

---

## Evaluation Criteria

Your work is evaluated on:

1. **Completeness:** Did you address ALL business requirements relevant to your chosen block?
2. **Accuracy:** Are your dashboards/agents/models producing valid results aligned with the SQL analysis?
3. **Business Insight:** Do your visualizations, Genie responses, and forecasts make sense based on the data?
4. **Code Quality:** Are your queries and code well-structured and commented?
5. **Professional Delivery:** Did you commit regularly to GitHub and document your work?

---

## Important Notes

<span style="color: #D97706; font-weight: 600;">NOTE:</span> **Analysis Already Solved:** The SQL notebooks are complete and running as an Analytics Job. Your job is to build on top - not to rewrite the SQL.

<span style="color: #D97706; font-weight: 600;">NOTE:</span> **Data Validation:** The first cell in each notebook is for validation only - it's NOT a business requirement.

<span style="color: #D97706; font-weight: 600;">NOTE:</span> **Real-World Simulation:** Treat this like a real job assignment. Management expects complete answers, not partial work.

---

## Support Resources

- **00_Start_Here.md** - Golden entry point: architecture, Day 1-3 builds with roadmaps, session videos, support model
- **0_Data_Setup notebook** - Environment setup (2-3 min)
- **WhatsApp Community** - https://chat.whatsapp.com/LCF1uMhYTCQIF18hm384RF - ask questions, share PRs, collaborate
- **WhatsApp Moderator** - Operational support (access, setup, environment) - not technical debugging
- **Tech Support Form** - Submit technical questions → invited to Arch Review + Sprint Plan + Tech Session (invite-only, last day)

---

*© 2026 SkillAIPath - EduFin Analytics with AI*
