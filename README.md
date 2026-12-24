# My Portfolio

I looked at 500,000 education loans worth ₹22,533.23 crore on Databricks. I found the risk, built tools to catch it, and told the bank what to do. This repo is my proof.

## What I Looked At

500,000 education loans from a bank in India worth ₹22,533.23 crore. Out of every 100 loans, 13.79 failed to come back. I analyzed borrower CIBIL scores, income levels, and loan statuses to find which active loans would default next and how much a stricter credit rule would cost.

## What I Built

*  Risk Watchlist (Day 2 Block A): Trained a Random Forest model on 153,930 finished loans to score 306,299 active loans, isolating the top 100 riskiest loans worth ₹1.51 crore (52.38% average default probability).
*  Credit Cutoff Price Tag (Day 2 Block B): Priced the board's proposal to raise the CIBIL cutoff from 600 to 650 and found it would turn away 61,544 loans worth ₹3,867.12 crore just to avoid ₹430.13 crore in defaults.
*  I also built 3 interactive dashboards (Portfolio Health, Customer Risk, and Time Analysis) and 3 Genie AI agents that answer stakeholder questions in plain English.

## The Choice I Made

With defaults consuming ₹12.00 per ₹100 lent, the board weighed freezing ₹50 crore in new Q3 lending or raising the minimum CIBIL score from 600 to 650. My analysis showed that raising the cutoff sacrifices **₹9.00 in loan volume for every ₹1.00 saved in defaults**. I recommended:

1. **Keeping the CIBIL cutoff at 600** to protect healthy loan volume.
2. **Approving the ₹50 crore Q3 lending budget** with targeted underwriting guardrails.
3. **Actively monitoring the Top 100 Risk Watchlist** to intervene early on high-probability defaults.

Read the full executive breakdown in my [One-Page Rupee Memo](https://github.com/jowinz-dev/edufin-data-ai-analytics/blob/main/Rupee_Memo.md).

## Proof of Work

- **Dashboards & Genie Agents:** [Pull Request #1](https://github.com/jowinz-dev/edufin-data-ai-analytics/pull/1)
- **Watchlist Model, Cutoff Price Tag & Rupee Memo:** [Pull Request #2](https://github.com/jowinz-dev/edufin-data-ai-analytics/pull/2) | [Rupee_Memo.md](https://github.com/jowinz-dev/edufin-data-ai-analytics/blob/main/Rupee_Memo.md)
- **My Four Minute Video walkthrough.   [video walkthrough](https://onedrive.live.com/my?viewid=d28ed9fa%2Df7aa%2D4ece%2Db8d3%2Dc128599d1035&id=%2Fpersonal%2F8ee415f5d62faaf8%2FDocuments%2FVideos%2FMy%20Edufin%20video%2Emp4&parent=%2Fpersonal%2F8ee415f5d62faaf8%2FDocuments%2FVideos)

## What Comes Next
My current model scores loans at origination with a 0.5577 ROC-AUC because it only sees application snapshots, not ongoing repayment behavior. Next, I would add monthly payment history and overdue delinquency streaks to catch defaults earlier, and automate weekly retraining and alerts.

## My Tools

Databricks, SQL, PySpark, Machine Learning, Dashboards, AI Agents
Built during the SkillAI Path EduFin 3-Day Analytics Program. The starting notebooks were given to me. The dashboards, the agents, the models, and the choices are my own work.
