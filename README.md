# Bank Telemarketing Campaign: Customer Segmentation & Cost-Optimization EDA

## Project Overview
An exploratory data analysis (EDA) of **45,211 retail banking telemarketing records** (`bank-full.csv`) using **Python (Pandas & Plotly)**. Combining financial domain insights with customer segmentation, this project identifies high-converting customer profiles and demonstrates how capping excessive follow-up calls reduces call-center operating expenses.

## Tech Stack
- **Python 3**
- **Pandas** (Data cleaning, cohort grouping, financial aggregation)
- **Plotly Express** (Interactive dark-mode data visualizations)

## Key Business Questions & Findings
1. **Overall Baseline:** Out of **45,211** contacted clients (0 missing values, 0 duplicates), **11.7%** subscribed to a term deposit.
2. **Which Job Roles Convert Best?**
   - **Students (28.7%)** and **Retirees (22.8%)** convert at roughly double the bank average, while **blue-collar workers (7.3%)** and **entrepreneurs (8.3%)** convert the least.
3. **How Do Liquidity & Debt Impact Subscriptions?**
   - Customers with **high account balances (> €2,000) and no housing loan** convert at **22.8%**, whereas customers with a **housing loan and overdrawn balance (< €0)** convert at just **6.2%**.
4. **Where Is Campaign Budget Being Wasted?**
   - Conversion peaks on the **1st call (14.6%)**, holds steady through calls 2–3 (**11.2%**), and drops to **6.4%** on 5+ attempts.

## Financial Impact Simulation (Call Capping)
Assuming an average outbound call cost of **€2 per attempt**:
- **Current Strategy:** **124,956** total calls made across 45,211 clients.
- **Recommended Policy (Cap at 3 Calls):** Cuts **36,916** low-yield follow-up calls (**29.5% reduction in call volume**), saving roughly **€73,832** in operating costs while retaining **86.6%** (`4,580` of `5,289`) of all term deposit subscriptions.

## Actionable Recommendations
1. **Prioritize Debt-Free, High-Liquidity Leads:** Route top-tier agents to clients with account balances above €500 and no active housing loan.
2. **Enforce a 3-Call Limit:** Stop outbound follow-ups after 3 unanswered or declined attempts and reallocate agent hours to fresh leads.
3. **Tailor Messaging for Retirees & Students:** Launch dedicated savings campaigns targeting retirees and students, who show the highest propensity to subscribe.
