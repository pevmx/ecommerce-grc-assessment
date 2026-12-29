# Cybersecurity Risk Register

## 1. Purpose

The purpose of this Risk Register is to identify, evaluate, prioritize, and document cybersecurity risks affecting CyberShield Store.

## 2. Risk Scoring Methodology

Risk Score = Likelihood × Impact

Both Likelihood and Impact are rated on a scale of 1 to 5.

### Risk Classification

| Score | Risk Level |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–15 | High |
| 16–25 | Critical |

These thresholds are defined for this educational simulation.

## 3. Initial Risk Register

| Risk ID | Asset | Risk Description | Likelihood | Impact | Score | Risk Level |
|---|---|---|---|---|---|---|
| R-001 | Customer Database | Unauthorized access resulting in customer data exposure | 4 | 5 | 20 | Critical |
| R-002 | Employee Accounts | Compromised employee credentials | 4 | 4 | 16 | Critical |
| R-003 | E-Commerce Website | Website service disruption | 3 | 5 | 15 | High |
| R-004 | Cloud Infrastructure | Misconfigured cloud security settings | 3 | 5 | 15 | High |
| R-005 | Backup Storage | Backup failure resulting in data loss | 3 | 4 | 12 | High |
| R-006 | Payment Integration | Security weakness in payment integration | 3 | 5 | 15 | High |

## 4. Risk Analysis Example

### Risk ID: R-001

**Asset:** Customer Database

**Risk:** Unauthorized access resulting in customer data exposure.

**Threat:** External attacker.

**Vulnerability:** Inadequate access controls or weak authentication (assumed for simulation).

**Likelihood:** 4 – Likely.

**Impact:** 5 – Severe.

**Risk Score:** 20 – Critical.

**Potential Consequences:**
- Exposure of customer personal information.
- Financial and reputational damage.
- Potential regulatory consequences.

**Recommended Mitigation:**
- Enforce Multi-Factor Authentication (MFA).
- Apply Role-Based Access Control (RBAC).
- Encrypt sensitive customer information.
- Monitor database access logs.
- Perform periodic access reviews.

## 5. Important Assessment Note

All risks, scores, and vulnerabilities in this register are preliminary simulated scenarios. They are not confirmed findings from a real company or technical security assessment.

Risk ratings should be reviewed and validated using appropriate evidence.

## 6. Project References

- NCA Essential Cybersecurity Controls (ECC 2:2024).
- NIST Cybersecurity Framework 2.0.
