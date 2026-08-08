# Executive Innovation Brief: AI-Driven Campus Meal Demand Forecasting

## 1. Problem Statement
University dining facilities experience substantial operational inefficiencies and daily food waste due to static, unadjusted meal preparation volumes. Current planning relies on fixed quotas that fail to account for fluctuating student presence, seasonal variations, academic schedule disruptions, exam periods, and weather dynamics. This unoptimized approach leads to significant financial loss, inefficient resource allocation, and higher environmental impact, directly impeding the university’s sustainability goals.

## 2. Root Cause Analysis
* **Static Supply Planning:** Meal preparation schedules rely on historical averages and static baseline quotas rather than predictive demand modeling.
* **Data Silos across Campus Systems:** Point-of-Sale (POS) transactions, student attendance registries, academic calendars, and local weather metrics exist in isolation without dynamic data integration.
* **Absence of Real-Time Operational Feedback:** Kitchen management lacks early-warning mechanisms or intraday visibility into real-time student traffic, resulting in over-preparation during low-attendance days.

## 3. Evaluated Approaches

| Evaluation Criteria | Approach A: Time-Series Statistical Forecasting (ARIMA / Prophet) | Approach B: Machine Learning Ensemble Model (XGBoost / LightGBM) |
| :--- | :--- | :--- |
| **Model Architecture** | Univariate time-series analysis focusing on linear historical trends. | Multivariate gradient-boosted decision trees capturing non-linear patterns. |
| **Data Integration Scope** | Restricted primarily to historical sales and transactional volume. | Integrates multi-source features (POS data, academic events, timetables, weather, holidays). |
| **Forecast Accuracy** | Moderate baseline accuracy; highly sensitive to sudden schedule deviations. | Superior accuracy in detecting complex interactions and sudden demand shifts. |
| **Implementation Complexity** | Low development overhead and minimal resource requirements. | Requires robust data pipeline orchestration, feature engineering, and periodic retraining. |

## 4. Final Recommendation & Justification
**Recommended Solution:** **Approach B (Machine Learning Ensemble Model using LightGBM / XGBoost).**

**Justification:** Although Approach A presents a lower initial technical barrier, it cannot adapt to non-linear variables such as exam schedules, sudden weather shifts, or campus events. Approach B utilizes multi-source data ingestion to accurately project daily meal requirements. By dynamically aligning production with anticipated demand, Approach B guarantees the requisite accuracy to consistently surpass the target reduction in food waste while ensuring optimal food availability and maximum ROI.

## 5. Success Metrics
1. **Food Waste Reduction Rate:** Achieve a minimum of **30% reduction** in total unconsumed daily meal weight within 6 months of system deployment.
2. **Forecast Precision (MAPE):** Maintain a **Mean Absolute Percentage Error (MAPE) below 8%** for daily campus meal demand predictions.
3. **Inventory Cost Optimization:** Realize a **15% reduction** in raw food ingredient procurement costs per semester through targeted purchasing.

## 6. Risk Mitigation Strategy
* **Identified Operational Risk:** *Model Drift & Anomaly Sensitivity* (e.g., unexpected emergency closures, sudden schedule alterations, or extreme weather causing skewed forecasts).
* **Mitigation Protocol:** Implement an automated threshold alert system. If actual POS check-ins by 11:00 AM deviate by more than +/- 10% from the morning's AI prediction, the system automatically triggers a fallback buffer protocol. This alerts kitchen staff to adjust secondary batch preparation limits before final cooking cycles, preserving operational stability and preventing excessive waste.