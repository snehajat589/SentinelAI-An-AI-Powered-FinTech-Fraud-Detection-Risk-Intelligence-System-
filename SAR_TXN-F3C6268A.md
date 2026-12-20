# FIU-IND Suspicious Transaction Report (STR / SAR) — TXN-F3C6268A

**Generated:** 2026-12-19 04:53 UTC  
**Risk Score:** 60/100 (**HIGH**)  
**Recommended Action:** `BLOCK`  
**Suspected Typology:** Card Testing Burst (Confidence: 95%)

---

## 1. Subject & Transaction Details
- **Customer:** sneha jat (`ACC-47357`)
- **Amount:** INR ₹800.00 via UPI (GPay)
- **Merchant:** Swiggy Instamart (Retail & Groceries)
- **Origin:** Mumbai, IN (Home Country: IN)
- **Device / IP:** `dev_acc-47357` (New Device: `False`) | IP `49.36.167.46`
- **1h Velocity:** 1 transaction(s)

## 2. Executive Risk Narrative
The transaction exhibits extreme velocity anomalies with 17 rapid transactions occurring within a single hour, signaling automated card testing or account compromise. Although the merchant is a standard local grocery service using domestic UPI, the sheer volume of transactions within a 60-minute window severely breaches normal behavioral patterns.

## 3. Triggered Rule Signals
- **Rapid Velocity Burst (1h)** (`+34 pts`): 17 transactions in 1h exceeds limit (4).

## 4. Key Risk Indicators
- 17 transactions executed within a 1-hour window
- High velocity trigger (Rule: VELOCITY_BURST, score 34/100)
- Rapid succession of low-to-medium value retail charges

## 5. Recommended Investigation Steps
1. Temporarily freeze the account to prevent automated draining
1. Contact the customer via registered phone or email to verify recent activity
1. Review all 17 rapid transactions in the 1h window for potential chargebacks or unauthorized status
