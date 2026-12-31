# Zomato India: Post-Order Experience & Churn Drivers (Voice-of-Customer Case Study)

## Executive Summary
An end-to-end Product Analytics and Voice-of-Customer (VoC) case study analyzing *3,000 live Google Play Store reviews* for *Zomato* (com.application.zomato, India, Dec 25–30, 2026). By isolating *712 detractor reviews (1–3 stars; 23.7% dissatisfaction rate)* and running SQL root-cause cohort analysis, this project quantifies the primary drivers of customer churn and prioritizes high-ROI product interventions.

![Zomato Primary Drivers of Post-Order Dissatisfaction](zomato_complaint_drivers.png)

## Key Quantitative Findings (SQL Root-Cause Breakdown, n = 712 Detractors)
1. *Refunds, Cancellations & Pricing Friction (26.0% of detractors):* The single largest source of 1-star reviews—driven by opaque cancellation deduction policies, disputed refund timelines, and perceived platform/packaging fee inflation.
2. *Delivery Delays & Rider Logistics (14.0% of detractors):* Breached post-checkout ETAs, stacked order delays, and last-mile rider handoff friction.
3. *Food Quality & Order Accuracy (6.2% of detractors):* Cold/stale items, missing dishes, and restaurant-side packaging failures.
4. *App Bugs & Membership UX (4.2% of detractors):* Payment/OTP timeouts and Zomato Gold benefit confusion.
5. *Customer Support & Resolution (3.9% of detractors):* Frustration with automated chatbot loops during urgent post-order escalations.
(Remaining ~45.7% represent brief/non-specific 1–3 star ratings without granular category keywords.)

## Prioritized Product Recommendations (PM Roadmap)

| Priority | Pain Point | Proposed Product Intervention | Target North Star / Guardrail Metric |
| :--- | :--- | :--- | :--- |
| *P0* | *Cancellation & Refund Friction (26.0%)* | *Transparent Pre-Cancel Fee Breakdown & Instant Wallet Credits:* Show exact, itemized cancellation deductions before confirmation and offer instant 100% Zomato Money credits for restaurant/rider-caused delays. | Reduce refund-related 1-star reviews by 25%; improve 30-day repeat order rate post-cancellation. |
| *P1* | *Delivery ETA Breaches (14.0%)* | *Dynamic SLA Buffer & Proactive Delay Compensation:* Add kitchen-prep congestion buffers to checkout ETAs during peak hours and auto-trigger ₹50–₹75 apology vouchers when delays exceed +15 mins. | Reduce ETA-breach detractor share by 20%; maintain checkout conversion rate. |
| *P2* | *Support Escalation Loops (3.9%)* | *Priority Live-Agent Routing for Active Orders:* Bypass bot loops automatically for users with live orders >15 mins past ETA or missing-item claims with photo proof. | Cut median resolution time (MRT) on active order tickets by 40%. |

## Data Governance & Analytical Caveats
- *Geographic Attribution Guardrail:* Regex named-entity extraction across Tier-1 metros (Bengaluru, Delhi NCR, Mumbai, Hyderabad, Lucknow) showed <0.3% explicit city mentions in free text—proving review text cannot proxy regional order volume.
- *Seasonality Bias:* Sample reflects a late-December holiday window (Dec 25–30, 2026), capturing peak seasonal logistics load.


## Step 3: Proposed UI Solutions & Mini-PRD

### Feature 1 (P0): Transparent Pre-Cancellation Fee Breakdown & Instant Wallet Credit
![Proposed Zomato Pre-Cancel Transparency Screen](zomato_figma_refund.png)

- *Problem:* 26.0% of detractors cited opaque cancellation deductions and slow bank/UPI refund timelines.
- *Solution:* Replace generic warning pop-ups with an itemized fee split (separating sunk restaurant prep costs from unassigned rider fees) and default to an instant 1-click *Zomato Money* credit option alongside standard UPI refund.
- *Success Metrics:*
  - Primary: -25% reduction in cancellation/refund 1-star Play Store reviews within 30 days.
  - Secondary: >65% opt-in rate for instant Zomato Money credits (retaining GMV inside the ecosystem).
  - Guardrail: Overall order cancellation rate must not increase by >0.5% (preventing moral hazard).

### Feature 2 (P1): Dynamic Peak-Hour ETA Buffer & Proactive +15 Min SLA Credit
![Proposed Zomato Proactive Delay Credit Screen](zomato_figma_delay.png)

- *Problem:* 14.0% of detractors churned due to breached post-checkout ETAs and frustrating chatbot loops.
- *Solution:* Trigger an automated apology card directly on the live tracking screen the moment an order breaches +15 mins past promised ETA, unlocking an instant ₹60 voucher without requiring customer support escalation.
- *Success Metrics:*
  - Primary: -20% reduction in ETA-related detractor reviews; -35% drop in "Where is my order?" (WISMO) support tickets.
  - Guardrail: Net contribution margin per order remains positive via repeat-order lift.## Step 3: Proposed UI Solutions & Mini-PRD

### Feature 1 (P0): Transparent Pre-Cancellation Fee Breakdown & Instant Wallet Credit
![Proposed Zomato Pre-Cancel Transparency Screen](zomato_figma_refund.png)

- *Problem:* 26.0% of detractors cited opaque cancellation deductions and slow bank/UPI refund timelines.
- *Solution:* Replace generic warning pop-ups with an itemized fee split (separating sunk restaurant prep costs from unassigned rider fees) and default to an instant 1-click *Zomato Money* credit option alongside standard UPI refund.
- *Success Metrics:*
  - Primary: -25% reduction in cancellation/refund 1-star Play Store reviews within 30 days.
  - Secondary: >65% opt-in rate for instant Zomato Money credits (retaining GMV inside the ecosystem).
  - Guardrail: Overall order cancellation rate must not increase by >0.5% (preventing moral hazard).

### Feature 2 (P1): Dynamic Peak-Hour ETA Buffer & Proactive +15 Min SLA Credit
![Proposed Zomato Proactive Delay Credit Screen](zomato_figma_delay.png)

- *Problem:* 14.0% of detractors churned due to breached post-checkout ETAs and frustrating chatbot loops.
- *Solution:* Trigger an automated apology card directly on the live tracking screen the moment an order breaches +15 mins past promised ETA, unlocking an instant ₹60 voucher without requiring customer support escalation.
- *Success Metrics:*
  - Primary: -20% reduction in ETA-related detractor reviews; -35% drop in "Where is my order?" (WISMO) support tickets.
  - Guardrail: Net contribution margin per order remains positive via repeat-order lift.



## Repository Artifacts
- zomato_reviews_step1.ipynb — Live Play Store scraping, deduplication, and city-entity pipeline.
- zomato_reviews_step2.ipynb — SQLite cohort root-cause queries, taxonomy classification, and Matplotlib visualization.
- zomato_reviews_clean.csv — Schema-validated dataset of 712 detractor reviews.
- zomato_complaint_drivers.png — High-resolution root-cause distribution chart.
-
