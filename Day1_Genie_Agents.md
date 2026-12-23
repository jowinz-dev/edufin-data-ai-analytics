# Day 1: AI/BI Genie Q&A Agents

Three conversational Genie Q&A spaces were created in Databricks and connected to the `sap_dev.edufin_national` catalog (`loans`, `customers`, and `institutions` tables) to enable self-service executive analytics:

## 1. Portfolio Q&A
* **Target Audience:** CFO & Executive Leadership
* **Data Sources:** `sap_dev.edufin_national.loans`, `customers`, `institutions`
* **System Instructions:** Financial portfolio analyst answering questions about overall loan volume, active vs. defaulted counts, default rates, and exposure in INR (Lakhs and Crores).
* **Sample Verified Query:** *"What is the overall loan volume and default rate?"* (Verified 500,000 loans totaling ₹22,533.27 Cr).

## 2. Customer Risk Q&A
* **Target Audience:** Chief Risk Officer (CRO) & Underwriting Team
* **Data Sources:** `sap_dev.edufin_national.loans`, `customers`, `institutions`
* **System Instructions:** Credit risk analyst answering questions about borrower demographics, CIBIL score bands, income brackets, employment types, and high-risk segments.

## 3. Collections Q&A
* **Target Audience:** Collections & Recovery Operations
* **Data Sources:** `sap_dev.edufin_national.loans`, `customers`, `institutions`
* **System Instructions:** Collections strategy analyst answering questions about overdue loans, days past due, expected losses, institution default rates, and recovery priorities.