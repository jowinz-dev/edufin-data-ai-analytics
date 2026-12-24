# My Portfolio

I looked at 500,000 education loans worth ₹22,533.23 crore on Databricks. I found the risk, built tools to catch it, and told the bank what to do. This repo is my proof.

## What I Looked At

500,000 education loans from a bank in India worth ₹22,533.23 crore. Out of every 100 loans, 13.79 failed to come back. I analyzed borrower CIBIL scores, income levels, and loan statuses to find which active loans would default next and how much a stricter credit rule would cost.

## What I Built

*  Risk Watchlist (Day 2 Block A): Trained a Random Forest model on 153,930 finished loans to score 306,299 active loans, isolating the top 100 riskiest loans worth ₹1.51 crore (52.38% average default probability).<img width="951" height="466" alt="image" src="https://github.com/user-attachments/assets/d70f6e2c-03d2-46a8-9da7-a010ca26c212" />


*  Credit Cutoff Price Tag (Day 2 Block B): Priced the board's proposal to raise the CIBIL cutoff from 600 to 650 and found it would turn away 61,544 loans worth ₹3,867.12 crore just to avoid ₹430.13 crore in defaults. See it: Pull Request #2
*  I also built 3 interactive dashboards (Portfolio Health, Customer Risk, and Time Analysis) and 3 Genie AI agents that answer stakeholder questions in plain English. See them: Pull Request #1

## The Choice I Made

Out of every 100 rupees the bank lent, 12.00 rupees were lost to defaults. The board considered holding back ₹50 crore in new Q3 lending or raising the minimum CIBIL score from 600 to 650 until risk dropped. My price tag showed that raising the cutoff loses ₹9.00 in loan volume for every ₹1.00 saved in defaults. I recommended keeping the cutoff at 600, approving the ₹50 crore lending budget, and actively monitoring my top 100 watchlist instead.

## My Proof

Recruiters click links, not promises. Give them things to open.
• My dashboards & Genie agents: Pull Request #1
• My first pull request: Dashboard & Agents PR #1
• My second pull request: Watchlist, Cutoff Price Tag & Money Memo PR #2. It holds my one page money memo.
• My video: 4-Minute Walkthrough. four minutes, on camera.

## What Comes Next
My current model scores loans at origination with a 0.5577 ROC-AUC because it only sees application snapshots, not ongoing repayment behavior. Next, I would add monthly payment history and overdue delinquency streaks to catch defaults earlier, and automate weekly retraining and alerts.

## My Tools

Databricks, SQL, PySpark, Machine Learning, Dashboards, AI Agents
Built during the SkillAI Path EduFin 3-Day Analytics Program. The starting notebooks were given to me. The dashboards, the agents, the models, and the choices are my own work.
