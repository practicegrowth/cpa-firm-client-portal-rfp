# Security & Compliance Checklist

Use this checklist to evaluate the security and compliance posture of client portal vendors. This is especially critical for CPA firms handling sensitive tax documents and personal financial information.

## Pre-Evaluation Setup

Before evaluating vendors, confirm your firm's requirements:

- [ ] Identify all regulatory requirements (IRS, state boards, FTC, etc.)
- [ ] Document data classification levels (public, internal, confidential, restricted)
- [ ] Define acceptable risk tolerance
- [ ] Identify data residency requirements
- [ ] Review current security policies and procedures

---

## 1. Certifications & Attestations

### SOC 2 Type II
- [ ] Vendor has current SOC 2 Type II report (less than 12 months old)
- [ ] Report covers all relevant trust service criteria (Security, Availability, Processing Integrity, Confidentiality, Privacy)
- [ ] No material exceptions or qualified opinions
- [ ] Vendor willing to share full report under NDA
- [ ] Subservice organizations are identified and their controls evaluated

### Additional Certifications
- [ ] ISO 27001 (Information Security Management)
- [ ] ISO 27701 (Privacy Information Management)
- [ ] SOC 3 report available for public distribution
- [ ] State-specific compliance certifications (if applicable)

**Evaluation Notes:**
```
[Document certification status and any concerns]
```

---

## 2. Encryption Standards

### Data at Rest
- [ ] AES-256 encryption minimum for stored data
- [ ] Database-level encryption implemented
- [ ] File-level encryption for uploaded documents
- [ ] Backup encryption with separate key management
- [ ] Encryption keys stored in HSM (Hardware Security Module) or equivalent

### Data in Transit
- [ ] TLS 1.2 minimum (TLS 1.3 preferred)
- [ ] Strong cipher suites only (no SSL, no weak ciphers)
- [ ] Certificate pinning implemented (if mobile app)
- [ ] API endpoints enforce HTTPS
- [ ] Email encryption for sensitive communications (S/MIME, PGP, or secure portal links)

### Key Management
- [ ] Customer-managed encryption keys available (optional)
- [ ] Key rotation procedures documented
- [ ] Key storage meets industry standards (FIPS 140-2 Level 2 or higher)
- [ ] Key access is logged and audited

**Evaluation Notes:**
```
[Document encryption standards and any gaps]
```

---

## 3. Authentication & Access Control

### Multi-Factor Authentication (MFA)
- [ ] MFA supported for all users
- [ ] Multiple MFA methods available (TOTP, SMS, hardware keys, biometric)
- [ ] MFA can be enforced by admin policy
- [ ] MFA bypass options are limited and logged
- [ ] Adaptive MFA available (risk-based authentication)

### Single Sign-On (SSO)
- [ ] SAML 2.0 support
- [ ] OAuth 2.0 / OpenID Connect support
- [ ] Integration with common identity providers (Azure AD, Okta, Google Workspace, etc.)
- [ ] SCIM provisioning for automated user management
- [ ] SSO session management and timeout controls

### Password Policies
- [ ] Configurable password complexity requirements
- [ ] Password history enforcement
- [ ] Account lockout after failed attempts
- [ ] Password expiration policies (if required)
- [ ] Breached password detection

### Access Control
- [ ] Role-based access control (RBAC) with customizable roles
- [ ] Granular permissions (read, write, delete, share, admin)
- [ ] Client isolation (clients can only access their own data)
- [ ] IP allowlisting/blocklisting
- [ ] Time-based access restrictions
- [ ] Concurrent session limits

**Evaluation Notes:**
```
[Document authentication and access control capabilities]
```

---

## 4. Audit Logging & Monitoring

### Logging Capabilities
- [ ] All user actions logged (login, logout, file access, downloads, uploads, shares)
- [ ] Admin actions logged (user creation, permission changes, system configuration)
- [ ] API access logged
- [ ] Failed authentication attempts logged
- [ ] Logs include timestamp, user ID, IP address, action, and resource

### Log Management
- [ ] Logs are immutable (cannot be modified or deleted)
- [ ] Log retention period meets requirements (minimum 7 years for tax firms)
- [ ] Logs can be exported in standard formats (CSV, JSON)
- [ ] Log search and filtering capabilities
- [ ] Integration with SIEM systems (Splunk, Azure Sentinel, etc.)

### Monitoring & Alerting
- [ ] Real-time monitoring of suspicious activities
- [ ] Alerts for unusual login patterns (new location, new device)
- [ ] Alerts for bulk downloads or unusual data access
- [ ] Alerts for permission changes
- [ ] Dashboard for security metrics

**Evaluation Notes:**
```
[Document logging and monitoring capabilities]
```

---

## 5. Data Residency & Privacy

### Data Storage
- [ ] Data center locations identified (US-only, EU, etc.)
- [ ] Data residency guarantees in contract
- [ ] No data stored in non-compliant jurisdictions
- [ ] Backup locations also comply with residency requirements

### Data Processing
- [ ] Sub-processors identified and disclosed
- [ ] Sub-processors meet same security standards
- [ ] Data Processing Agreement (DPA) available
- [ ] GDPR compliance (if serving EU clients)
- [ ] CCPA/CPRA compliance (if serving California clients)
- [ ] State-specific privacy law compliance

### Data Portability & Deletion
- [ ] Data export in standard formats (CSV, JSON, PDF)
- [ ] Bulk data export capabilities
- [ ] Complete data deletion upon request
- [ ] Data deletion verification process
- [ ] Retention policies configurable per client

**Evaluation Notes:**
```
[Document data residency and privacy compliance]
```

---

## 6. Incident Response & Business Continuity

### Incident Response
- [ ] Documented incident response plan
- [ ] Breach notification timeline (24-72 hours maximum)
- [ ] Dedicated security team or contact
- [ ] Forensic investigation capabilities
- [ ] Post-incident reporting and root cause analysis
- [ ] Cybersecurity insurance coverage

### Business Continuity
- [ ] Business continuity plan documented and tested
- [ ] Disaster recovery plan with defined RTO and RPO
- [ ] Regular backup testing and verification
- [ ] Geographic redundancy (multi-region deployment)
- [ ] Uptime SLA (99.9% minimum)
- [ ] Status page for real-time incident communication

**Evaluation Notes:**
```
[Document incident response and business continuity capabilities]
```

---

## 7. Regulatory Compliance

### IRS Requirements
- [ ] IRS Publication 4557 compliance (Safeguarding Taxpayer Information)
- [ ] Written Information Security Plan (WISP) available
- [ ] Background checks for employees with data access
- [ ] Physical security controls for data centers
- [ ] Incident response procedures aligned with IRS requirements

### Professional Standards
- [ ] AICPA SOC for Service Organizations understanding
- [ ] State board of accountancy requirements met
- [ ] Professional liability insurance coverage
- [ ] Independence and conflict of interest policies

### Industry Standards
- [ ] NIST Cybersecurity Framework alignment
- [ ] CIS Controls implementation
- [ ] PCI DSS compliance (if processing payments)
- [ ] HIPAA compliance (if handling health information)

**Evaluation Notes:**
```
[Document regulatory compliance status]
```

---

## 8. Vendor Risk Management

### Vendor Due Diligence
- [ ] Financial stability assessment
- [ ] Company longevity and track record
- [ ] Customer references in similar industry
- [ ] Third-party risk assessments completed
- [ ] Vendor's vendor management program

### Contractual Protections
- [ ] Right to audit clause
- [ ] Data ownership clearly defined
- [ ] Breach notification obligations
- [ ] Indemnification for security failures
- [ ] Termination and data return provisions
- [ ] Change control procedures for security-impacting changes

**Evaluation Notes:**
```
[Document vendor risk assessment]
```

---

## Security Scorecard Summary

| Category | Score (1-5) | Weight | Weighted Score |
|----------|-------------|--------|----------------|
| Certifications & Attestations | ___ | 15% | ___ |
| Encryption Standards | ___ | 20% | ___ |
| Authentication & Access Control | ___ | 20% | ___ |
| Audit Logging & Monitoring | ___ | 15% | ___ |
| Data Residency & Privacy | ___ | 15% | ___ |
| Incident Response & BC | ___ | 10% | ___ |
| Regulatory Compliance | ___ | 5% | ___ |
| **TOTAL** | | **100%** | **___/5.0** |

## Security Recommendation

**Vendor Name:** _______________________________

**Security Score:** ___/5.0

**Critical Security Gaps:**
```
[List any critical or high-severity security gaps]
```

**Security Strengths:**
```
[List key security strengths]
```

**Risk Assessment:**
```
[Provide overall security risk assessment]
```

**Conditions for Approval:**
```
[List any security requirements that must be met before approval]
```

**Security Reviewer:** _______________________________

**Date:** _______________
