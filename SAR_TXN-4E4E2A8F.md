# FIU-IND Suspicious Transaction Report (STR / SAR) — TXN-4E4E2A8F

**Generated:** 2026-12-19 08:33 UTC  
**Risk Score:** 5/100 (**LOW**)  
**Recommended Action:** `APPROVE`  
**Suspected Typology:** Legitimate Activity (Confidence: 95%)

---

## 1. Subject & Transaction Details
- **Customer:** snehajat (`ACC-44874`)
- **Amount:** INR ₹2,500.00 via UPI (GPay)
- **Merchant:** Swiggy Instamart (Retail & Groceries)
- **Origin:** Mumbai, IN (Home Country: IN)
- **Device / IP:** `dev_acc-44874` (New Device: `False`) | IP `49.36.84.34`
- **1h Velocity:** 1 transaction(s)

## 2. Executive Risk Narrative
The transaction exhibits standard behavioral patterns with a known domestic merchant (Swiggy Instamart) using a familiar payment method (UPI via GPay) from a recognized device and home country. Velocity metrics and geo-location parameters show no anomalies, indicating a standard low-risk retail purchase.

## 3. Triggered Rule Signals
- None triggered

## 4. Key Risk Indicators
- Familiar merchant category (Retail & Groceries)
- Consistent device ID and home country match
- Normal hourly velocity (1 transaction in the last hour)

## 5. Recommended Investigation Steps
1. Proceed with standard transaction processing
1. Monitor for any subsequent sudden velocity spikes
