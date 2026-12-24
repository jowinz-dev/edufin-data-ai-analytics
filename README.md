# My Portfolio

I looked at 500,000 education loans worth ₹22,533.23 crore on Databricks. I found the risk, built tools to catch it, and told the bank what to do. This repo is my proof.

## What I Looked At

500,000 education loans from a bank in India worth ₹22,533.23 crore. Out of every 100 loans, 13.79 failed to come back. I analyzed borrower CIBIL scores, income levels, and loan statuses to find which active loans would default next and how much a stricter credit rule would cost.

## What I Built

*  Risk Watchlist (Day 2 Block A): Trained a Random Forest model on 153,930 finished loans to score 306,299 active loans, isolating the top 100 riskiest loans worth ₹1.51 crore (52.38% average default probability). https://github.com
*  Credit Cutoff Price Tag (Day 2 Block B): Priced the board's proposal to raise the CIBIL cutoff from 600 to 650 and found it would turn away 61,544 loans worth ₹3,867.12 crore just to avoid ₹430.13 crore in defaults. See it: https://github.com
*  I also built 3 interactive dashboards (Portfolio Health, Customer Risk, and Time Analysis) and 3 Genie AI agents that answer stakeholder questions in plain English. See them: https://github.com

## The Choice I Made

Out of every 100 rupees the bank lent, 12.00 rupees were lost to defaults. The board considered holding back ₹50 crore in new Q3 lending or raising the minimum CIBIL score from 600 to 650 until risk dropped. My price tag showed that raising the cutoff loses ₹9.00 in loan volume for every ₹1.00 saved in defaults. I recommended keeping the cutoff at 600, approving the ₹50 crore lending budget, and actively monitoring my top 100 watchlist instead.

## Proof of Work

- **Dashboards & Genie Agents:** [Pull Request #1](https://github.com)
- **Watchlist Model, Cutoff Price Tag & Rupee Memo:** [Pull Request #2](https://github.com) | [Rupee_Memo.md](https://github.com)
- **My Four Minute Video walkthrough.   https://app.clipchamp.com/consumer/editor?driveId=8EE415F5D62FAAF8&folderId=8EE415F5D62FAAF8%21s98255e68e850455bafc66935fb7227ae&itemId=8EE415F5D62FAAF8%21s702b2e56b0804f85be1ec44d8695aeea

## What Comes Next
My current model scores loans at origination with a 0.5577 ROC-AUC because it only sees application snapshots, not ongoing repayment behavior. Next, I would add monthly payment history and overdue delinquency streaks to catch defaults earlier, and automate weekly retraining and alerts.

## My Tools

Databricks, SQL, PySpark, Machine Learning, Dashboards, AI Agents
Built during the SkillAI Path EduFin 3-Day Analytics Program. The starting notebooks were given to me. The dashboards, the agents, the models, and the choices are my own work.
