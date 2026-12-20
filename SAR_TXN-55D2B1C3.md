# FIU-IND Suspicious Transaction Report (STR / SAR) — TXN-55D2B1C3

**Generated:** 2026-12-19 08:36 UTC  
**Risk Score:** 99/100 (**CRITICAL**)  
**Recommended Action:** `BLOCK`  
**Suspected Typology:** Crypto Off-Ramp Laundering (Confidence: 99%)

---

## 1. Subject & Transaction Details
- **Customer:** snehajat (`ACC-8841`)
- **Amount:** INR ₹60,000.00 via IMPS
- **Merchant:** CoinDCX OTC Desk (Crypto / VDA Exchange)
- **Origin:** mumbai, NG (Home Country: IN)
- **Device / IP:** `dev_snehajat_404` (New Device: `True`) | IP `197.210.88.14`
- **1h Velocity:** 6 transaction(s)

## 2. Executive Risk Narrative
The transaction exhibits extreme risk indicators including an impossible geographic mismatch between Nigeria (NG) and India (IN), coupled with high-velocity activity and a newly registered device linked to a multi-account fraud ring. The destination is a high-risk crypto OTC desk attempting to rapidly off-ramp a substantial INR amount.

## 3. Triggered Rule Signals
- **Impossible Travel / Geo-Mismatch** (`+31 pts`): Origin NG (mumbai) mismatches home country IN.
- **Unrecognized Device Fingerprint** (`+18 pts`): Unrecognized device fingerprint (dev_snehajat_404) from IP 197.210.88.14.
- **High-Risk Merchant Category** (`+20 pts`): Merchant category 'Crypto / VDA Exchange' carries elevated fraud/AML exposure.
- **Shared Device / IP Fraud Ring** (`+31 pts`): Device dev_snehajat_404 / IP 197.210.88.14 linked across 4 distinct accounts.

## 4. Key Risk Indicators
- Impossible travel and geo-mismatch: IP originates from Nigeria while transaction claims Mumbai, India
- High velocity of 6 transactions in 1 hour combined with a high-risk crypto merchant category
- Linked device and IP address associated with an active fraud ring across 4 distinct accounts

## 5. Recommended Investigation Steps
1. Immediately block the transaction and freeze account ACC-8841 pending AML investigation
1. Place the device ID and IP address on the global fraud blacklist
1. Contact the customer via registered communication channels to verify recent account access
