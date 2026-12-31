# Zomato App Reviews Analysis — Customer Pain-Point Discovery (Step 1)

## Overview
An end-to-end product analytics project analyzing recent Google Play Store reviews for *Zomato* (com.application.zomato) in India to uncover primary drivers of customer dissatisfaction (1–3 star ratings) and prioritize product improvements.

## Dataset Snapshot (Step 1: Scraping & Cleaning)
- *Source:* Google Play Store (lang="en", country="in", Sort.NEWEST)
- *Collection Window:* December 25, 2026 – December 30, 2026
- *Total Clean Reviews:* 3,000
- *Negative Reviews (1–3 Stars):* 712 (23.7% of total sample)

## Early Observations & Data Caveats
- *Emerging Pain Points:* Initial sampling of 1-star reviews highlights three recurring friction areas: delivery delays beyond promised ETAs, restaurant food quality mismatches, and disputed refund deductions on cancelled orders.
- *City Attribution Limitation:* Out of 712 negative reviews, only 2 explicitly mentioned a city name (Hyderabad: 1, Chennai: 1; Unknown: 710). Geographic tags derived from free-text reviews should not be used as a proxy for city-level order volume.
- *Seasonality Caveat:* Data covers a 5-day late-December window, which may reflect heightened holiday-week delivery demand.

## Repository Structure
- zomato_reviews_step1.ipynb — Python pipeline for scraping, deduplication, rating segmentation, and city-entity extraction.
- zomato_reviews_clean.csv — Cleaned dataset of 712 negative (1–3 star) reviews ready for SQL and topic modeling.
-
