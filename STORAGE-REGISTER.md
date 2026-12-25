# Storage register

**Target storage inventory; no resources provisioned or implementation accepted.** Apply Privacy Standard and Security Standard, identified in [RESOURCES.md](RESOURCES.md). Quality uses the host-supplied scoped PostgreSQL schema `quality`; separate migration and runtime roles, RLS and authorised record/field projection. Configuration owns effective scoped settings and activation; legal and privacy authorities qualify retention and hold constraints. No default retention period for owned classes: configure an approved period before activation.

| Store / data | Owner / purpose | Protection, retention and disposal |
|---|---|---|
| Plans, profiles, sample selection and inspections | Quality: immutable effective method/revision and technical result provenance | Restricted customer designs/trade secrets, revision pin, scoped authority; archive closed records; preserve required historical lineage |
| Observations, evidence metadata and reviews | Quality: raw values, instrument/competence proofs, attributable sign-off | Restricted or sensitive where applicable; correction links supersede, never overwrite committed evidence; apply hold/authority and approved retention |
| Findings, dispositions, owner action receipts, CAPA, quality reviews | Quality: scope, effects, chronology and effectiveness | Restricted records, independent approval, no private source store; qualify disposal and preserve minimum required lineage |
| Disclosure grant metadata | Quality: recipient, purpose, allowlist, expiry and approval | Revoke/expire access; no role grant, re-authorise each delivery |
| Operations, idempotency keys, outbox and accountability evidence | Quality: safe replay, delivery, recovery and qualified decisions | Atomic with source change; no purge of uncertain effects; redact and retain minimum permitted audit evidence |
| Optional offline draft intents | Quality: encrypted minimal uncommitted drafts on approved managed devices | Default off; maximum 8h; purge on sign-out, revocation or expiry. No offline approval or confidential files unless specifically approved |
| File bytes and delivery | Media: optional evidence intake and storage | Quality holds qualified reference/digest only; Media owns byte custody, scanning, delivery and storage lifecycle |
| Export stream or authorised retained file | Quality projection; optional retained Media file | Purpose-bound selected fields, independent export permission, accountable disclosure, no anonymous links; no separate analytics datastore |
| Backup and recovery | Infrastructure/host controls; Quality owns scoped restore integrity | RPO ≤24h, RTO ≤4h unless stricter; encrypted protected backups, reapply hold/erasure and reconcile unresolved effects before readiness |
| Diagnostic and custody records | Logging and Audit: independently owned records | Safe opaque identifiers, bounded evidence, no raw measurements/credentials; their own retention and disclosure apply |

No direct object store, third-party analytics, tracking cookie, persistent permission cache or generic worker profile is authorised. Actual retention period, location, processing jurisdiction, policy revision and any applicable legal basis must be established by the responsible controller/host before deployment; no operational claim follows from this register.
