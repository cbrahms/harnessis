---
name: threat-modeling
description: "Guide to threat modeling methodologies such as STRIDE, DREAD, and Attack Trees, and to threat identification, assessment, and response strategy. Use this skill for system threat analysis, such as 'STRIDE', 'DREAD', 'threat modeling', 'attack tree', 'attack surface', 'threat identification', or 'security design'. Strengthens the threat analysis capabilities of security-consultant and pentest-reporter. Note: executing real penetration tests and CVE scanning are outside this skill's scope."
---

# Threat Modeling — Threat Modeling Methodology Guide

A framework for systematically identifying and assessing a system's security threats.

## STRIDE Threat Classification

| Threat | Description | Security Property | Mitigation Pattern |
|--------|-------------|-------------------|-------------------|
| **S**poofing | Identity impersonation | Authentication | MFA, certificates |
| **T**ampering | Data modification | Integrity | HMAC, digital signatures, checksums |
| **R**epudiation | Denying an action | Non-repudiation | Audit logs, timestamps |
| **I**nformation Disclosure | Information leakage | Confidentiality | Encryption, access control |
| **D**enial of Service | Service denial | Availability | Rate limiting, autoscaling |
| **E**levation of Privilege | Privilege escalation | Authorization | RBAC, principle of least privilege |

## Applying STRIDE

### Step 1: Decompose the System (Draw a DFD)

```
┌─────────┐    HTTPS     ┌──────────┐    SQL     ┌─────────┐
│ Browser │ ──────────→ │ Web App  │ ────────→ │   DB    │
│(external)│ ←────────── │(Trust    │ ←──────── │(Trust   │
└─────────┘             │ Boundary)│           │Boundary)│
                        └────┬─────┘           └─────────┘
                             │ REST API
                             ▼
                        ┌──────────┐
                        │ External │
                        │ payment  │
                        │ gateway  │
                        └──────────┘

Threats arise at Trust Boundaries.
```

### Step 2: STRIDE Analysis per Element

```markdown
## Browser → Web App (HTTPS)
| Threat | Scenario | Risk | Mitigation |
|--------|----------|------|-----------|
| S | Session hijacking | High | HttpOnly, Secure cookies |
| T | Man-in-the-middle | High | TLS 1.3, HSTS |
| R | Anonymous requests | Medium | Request logging, mandatory auth |
| I | Eavesdropping in transit | High | TLS |
| D | DDoS | High | WAF, rate limiting |
| E | Admin API access | High | Role-based access control |
```

## DREAD Risk Assessment

```
Score each item 1–10:

D (Damage): Scale of damage
R (Reproducibility): Ease of reproduction
E (Exploitability): Ease of attack
A (Affected Users): Share of users affected
D (Discoverability): Ease of discovery

Risk = (D + R + E + A + D) / 5

Ratings:
├── 8–10: Critical (respond immediately)
├── 5–7: High (planned fix)
├── 3–4: Medium (monitor)
└── 1–2: Low (accept)
```

### Example Assessment

```
Threat: SQL Injection in Login API
├── Damage: 9 (entire DB can be exfiltrated)
├── Reproducibility: 8 (automated tools exist)
├── Exploitability: 7 (many public PoCs)
├── Affected Users: 10 (all users)
├── Discoverability: 9 (found by automated scanners)
└── Risk: (9+8+7+10+9)/5 = 8.6 → Critical
```

## Attack Tree

```
Goal: Obtain administrator privileges
├── OR: Authentication bypass
│   ├── AND: SQL Injection + weak password hashing
│   ├── Session hijacking
│   │   ├── OR: Steal cookie via XSS
│   │   └── OR: Network sniffing (HTTP)
│   └── Default admin account
├── OR: Privilege escalation
│   ├── IDOR (call admin API directly)
│   ├── JWT tampering (role field)
│   └── API Gateway bypass
└── OR: Social engineering
    ├── Phishing an administrator
    └── Insider collusion
```

## Attack Surface Analysis

### Web Application Attack Surface

| Surface | Elements | Check Items |
|---------|----------|-------------|
| **External API** | REST/GraphQL endpoints | Authentication, authorization, input validation |
| **Authentication** | Login, tokens, sessions | Brute force, session management |
| **File upload** | Profile, attachments | File type validation, path manipulation |
| **Third-party integrations** | OAuth, webhooks, APIs | SSRF, token exposure |
| **Admin interfaces** | Admin panel, API | Access control, network segregation |
| **Data storage** | DB, cache, logs | Encryption, access control |

## Threat Modeling Report Template

```markdown
# Threat Modeling Report

## System Overview
- Architecture diagram (DFD)
- Trust boundary identification

## Threat List
| ID | STRIDE | Threat Scenario | DREAD Score | Current Mitigation | Residual Risk |
|----|--------|----------------|-------------|-------------------|---------------|
| T1 | S | Session hijacking | 7.2 | HttpOnly cookies | Medium |
| T2 | I | SQL Injection | 8.6 | Parameterized queries | Low |

## Attack Surface Summary
## Prioritized Response Plan
## Accepted Residual Risk List
```
