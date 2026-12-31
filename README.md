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

## Repository Artifacts
- zomato_reviews_step1.ipynb — Live Play Store scraping, deduplication, and city-entity pipeline.
- zomato_reviews_step2.ipynb — SQLite cohort root-cause queries, taxonomy classification, and Matplotlib visualization.
- zomato_reviews_clean.csv — Schema-validated dataset of 712 detractor reviews.
- zomato_complaint_drivers.png — High-resolution root-cause distribution chart.
-
