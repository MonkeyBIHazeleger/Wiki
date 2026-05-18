# Compliance Modes

**Summary**: Built-in compliance profiles in [[Ruflo]] v3.7.0 for regulated industries. Five modes provide HIPAA, SOC2, GDPR, and custom audit trails with automatic enforcement.

**Sources**: research-ruflo-2026-05-08.md

**Last updated**: 2026-05-08

---

## Concept

Compliance modes are pre-configured operational profiles that enforce regulatory requirements automatically. Rather than manually configuring audit logs, data residency, and access controls, users select a compliance mode and Ruflo enforces the corresponding policies. (source: research-ruflo-2026-05-08.md)

## Five Built-In Modes

### HIPAA Mode
For healthcare and protected health information (PHI):
- Automatic PHI detection and masking in logs
- Audit trail of all data access with timestamps and user IDs
- Data residency enforcement (US region-locked)
- Encryption at rest and in transit
- Access controls with role-based policies

(source: research-ruflo-2026-05-08.md)

### SOC2 Mode
For systems and organization controls compliance:
- Continuous automated compliance attestation
- Real-time incident logging and alerting
- Encryption and key management auditing
- User access review and approval workflows
- Annual audit report generation

(source: research-ruflo-2026-05-08.md)

### GDPR Mode
For European personal data protection:
- Right-to-be-forgotten: Data deletion on request with verification
- Data residency enforcement (EU data centers only)
- Consent tracking for all data processing
- Breach notification workflows (72-hour reporting)
- Data subject access request (DSAR) automation

(source: research-ruflo-2026-05-08.md)

### Custom Mode
User-defined audit trails and data handling rules:
- Define custom data classification (PII, sensitive, public)
- Set retention policies per data type
- Create custom audit log formats
- Implement organization-specific workflows

(source: research-ruflo-2026-05-08.md)

### Development Mode
Most permissive for local iteration:
- Minimal audit logging
- No encryption required
- Full agent transparency and inspection
- Fast iteration without compliance overhead

(source: research-ruflo-2026-05-08.md)

## Security & Privacy Features

**Complementary to compliance modes:**
- [[AIDefence]] protection against prompt injection, PII exposure, and command injection
- Zero-trust federation with mTLS and ed25519 signing for cross-organization collaboration
- Witness-based cryptographic verification of installed binaries

(source: research-ruflo-2026-05-07.md, research-ruflo-2026-05-08.md)

## Related pages

- [[tool-ruflo]]
- [[Agent federation]]
