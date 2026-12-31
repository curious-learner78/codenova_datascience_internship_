# Stakeholder Predictive Report (`total_spent`)

## Executive Summary
Random Forest baseline on 12,575 cleaned rows: **MAE = 0.55**, **RMSE = 6.14**, **R² = 0.9957**.

## Business Implications
- Channel alone (`In-Store` vs `Online`) does not justify separate pricing tiers.
- Audit flags from Task 1 help keep training targets clean.

## Recommendation
- Capture discount flags explicitly at checkout.
- Run a leakage-free check (excluding checkout math columns) before production use.
