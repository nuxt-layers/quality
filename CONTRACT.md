# Quality public contract

**Status:** Target contract, compatibility 1, package `@nuxt-layers/quality` (development identity 0.0.0). No implementation, published package, release, or independent/provider acceptance exists in this repository. This contract defines the Quality target against *Quality conceptual design* in [RESOURCES.md](RESOURCES.md). All guarantees below describe target behaviour.

## Install and compose

Select the compatible package in the host's normal artefact resolution and lockfile once implementation exists; no installation command is currently supported. Headless Node service uses compiled TypeScript; optional Nuxt contribution requires the accepted host framework compatibility set. No Nuxt, Vue or Nitro import is needed by a headless consumer. Public exports (target):

| Export | Use |
|---|---|
| `.` | createQuality and QualityService, lifecycle and published typed contracts |
| `./contracts` | Runtime-independent value, operation, event, permission and error definitions; canonical serialisable schemas and validation |
| `./nuxt` | Optional Nuxt contribution: versioned HTTP adapter, route-mounted QualityWorkspace, help and message contributions |

Compose once per installation using `createQuality(options: QualityOptions): QualityService`; no I/O during construction. `start(): Promise<void>` validates compatible bindings, scoped migration/runtime database availability and required settings; register declared permissions, settings, policies, handlers and resources, reconcile pending effects then admit operations. `stop(): Promise<void>` drains/checkpoints and releases owned resources. Host selects headless or elected HTTP/workspace (independently), mount path and brand/context, supplies the required public provider bindings and scoped database. No business logic in host; ≤50 lines capability-specific composition. The optional workspace requires compatible UI, Theme Manager and Help, and uses the same service and IAM decisions as headless. The host owns route placement and global context; no automatic inheritance or auth bypass. SourceBindings and ownerEffects are optional selected composition projections; the host binds owner-supplied public adapters or approved qualified ingress, not source business logic. A selected effect requires its destination binding or qualified owner intake and read-back; the native Quality recommendation can exist without it but never claims execution.

```ts
export interface QualityOptions {
  contractVersion: 1;
  installationId: string;
  utcAssurance: QualityUtcAssurance; // separately qualified host infrastructure observation
  database: QualityDatabase; // scoped host PostgreSQL runtime connection and separate migration lifecycle
  bindings: QualityBindings; // registered shared owner bindings, mapped in dependency table
  sourceBindings?: SourceBindings; // optional independently qualified source projections
  ownerEffects?: Readonly<Partial<Record<'inventory'|'manufacturing',OwnerEffectBinding>>>; // optional owner-native effect bindings
  http?: boolean; // default false
  workspace?: { mount: string }; // omitted = headless/no workspace
}
// Each object is exactly the owner public interface subset named in Shared provider composition mapping.
// Provider public member signatures are used verbatim; the host cannot supply a replacement business policy.
export type QualityBindings = Readonly<Record<'iam-integration'|'configuration'|'clock'|'error-normalisation'|'audit'|'logging', object>> & Readonly<Partial<Record<'media'|'policy'|'legal-compliance'|'privacy'|'workflow'|'integrations'|'message-queue'|'scheduler'|'notifications'|'observability'|'export'|'ui'|'theme-manager'|'help'|'localisation', object>>>; // object represents the actual provider-owned public binding, not arbitrary unvalidated input
export type QualityUtcObservation = {status:'qualified'|'degraded'|'unknown';installationId:string;
 observedAt:Instant;validUntil:Instant;reference:string};
export interface QualityUtcAssurance { observe(): Promise<QualityUtcObservation>; }
export interface QualityLifecycle {
  start(): Promise<void>;
  stop(): Promise<void>;
}
```

QualityDatabase is a PostgreSQL 18-compatible connection facility scoped to Quality-owned schema `quality` with separate owner migration identity and least-privilege runtime role, transactional execution and rollback; no schema-owner or bootstrap credentials in runtime options. Bind provider contracts via public owner exports or approved composition ports, not implementation imports. Configuration is the sole settings authority. HTTP paths below are fixed relative to the API prefix, independent of workspace mount. Browser never supplies authority/assurance; server resolves from authenticated session or registered workload. No infrastructure provisioning, global singleton or provider SDK leakage. Package versions evolve under ADR-0008; interfaces compatibility 1; additive optional responses accepted, unknown state is not a positive grant. Breaking removal, changed semantics, required fields, limits or narrowed inputs require new compatibility version, impact review and migration, preserve prior accepted consumers. No known released Quality consumers to migrate.

## 1. Purpose and ownership

**QTY-01–02.** Quality owns quality-management controls (including ISO 9001 quality-specific controls), method and plan revisions, sampling, inspection jobs, observations, technical verdicts, non-conformances, containment recommendations, dispositions, quality-specific internal management-system audit findings, CAPA and effectiveness evidence. It maintains their chronology, scope and provenance. It owns technical sign-off only for the designated quality gate; it neither certifies the organisation nor assumes its management accountability. NDT and specialised laboratory tests are method profiles, not separate capabilities. Inspectors capture results; qualified reviewers independently decide conformity; quality managers manage plans, exceptions and improvement; authorised partners submit evidence or receive limited disclosures.

| Responsibility outside Quality | Owner |
|---|---|
| Product identity, design, engineering limits, units and revisions | Product or designated subject owner |
| Production planning, native operational checks, work execution, continuation, rework instructions | Manufacturing |
| Stock identity, lot/serial genealogy, quantities, physical quarantine/release and recall execution | Inventory |
| Physical handling, transport and custody | Warehouse, Logistics |
| Party, purchase, customer obligations and complaint/dispute decisions | Party, Procurement/Order and respective case owner |
| Equipment, maintenance/calibration lifecycle, site safety | Asset, Facility |
| Competence awards, authenticity, legal accreditation and reserved certification | Qualification, Verification, competent issuer/body |
| Legal interpretation, organisational policy, generic mandated procedures, authority and entitlements | Legal Compliance, Policy, Workflow, IAM and the host's designated commercial authority |
| Files, generic delivery, cross-domain reporting and platform evidence custody | Media, Notifications, Reporting, Audit |

Manufacturing may perform its native checks where Quality is not designated. For a delegated gate, the effective designation binds subject, gate, source revision, authority and validity period; the Quality verdict is the sole technical verdict, and Manufacturing applies its own operational gate. Neither may override the other's refusal. Changes of designation are prospective, authorised, effective-dated and reconcile outstanding inspections and historical evidence. A recommendation for quarantine/release/rework is not a physical or operational commitment. Inventory and Manufacturing independently accept/refuse and confirm their own effects. Quality must work natively for services or manual subject identification without duplicating an existing source master.

## 2. Functional design and lifecycle

### Functional rules — QTY-03–04

All transitions are explicit, authorised and revision-checked (§3); a reason is mandatory for refusal, cancellation, correction, exceptional disposition, withdrawal and reopening. Record actor, context, time, source revisions, policy/procedure evidence and outcome. Drafts can be amended; submitted immutable evidence is rectified by linked replacement, never erased to make a failed test pass.

| Function / state transition | Trigger and preconditions | Behaviour and invariants | Result and certainty |
|---|---|---|---|
| Plan: draft → reviewed → effective → superseded/retired; profile: draft → approved/effective → superseded/retired | createPlan, revisePlan, reviewPlan, activatePlan, retirePlan, saveProfile, approveProfile, retireProfile; permitted criteria and qualified methods | Validate scope, product/contract floors, sample population/method, competencies, decision limits and validity; separate approval; one effective revision per plan or profile/scope/time; approving a successor supersedes the prior profile prospectively; retirement requires an effective or superseded profile, explicit reason and effective time, with independent approval and no retrospective rewriting; prevent new use at retirement, block affected prospective plan activation until a qualified replacement is approved, preserve pinned historical evidence; overlapping competing plans require explicit designation; pin jobs | Approved immutable revision; retirement bars new jobs |
| Inspection: requested → assigned → in-progress ↔ suspended | requestInspection, assignInspection, startInspection, suspendInspection; exact subject/gate and active plan | Stable request/source key prevents duplicate work; eligible assignment; create sample slots and criterion checklist; recheck instrument and competence at observation time; suspend reason; resumption revalidates eligibility | Assigned work, never verdict |
| Record / attest | recordObservation, attachEvidence, attestEvidence; job in progress or evidence-pending | Record sample, criterion, raw value, unit, source, observed time, method, uncertainty and evidence; accept authenticated lab report against exact request; unqualified data retained as provisional, not evidence of conformity; correction links original | Saved observation; eligibility qualified |
| Submit / review | submitInspection, reviewInspection; in progress/evidence-pending or submitted | Freeze submission; missing mandatory samples, calibration, competence or evidence → evidence-pending or indeterminate; deterministic calculated result below; reviewer validates submission and independent procedure; review records confirmed pass/fail/indeterminate, never arbitrary override; refusal returns to evidence-pending, dispute preserves the submitted result as ineligible. Dispute retains blocked gate | Submitted, reviewed or disputed; only current reviewed pass can satisfy designated gate |
| Complete / cancel / correct / retest | closeInspection, cancelInspection, correctInspection, requestRetest; applicable active or reviewed job | Close reviewed job once linked mandatory actions accounted for; cancel unfinished with reason and preserve evidence; reviewed result never cancelled to remove failure; correction immediately withdraws affected operative assertion, creates successor review, preserves original; retest new linked job, no replacement of failed first-pass result | Closed/cancelled/withdrawn or linked requested job, gate blocked pending qualified resolution |
| NCR: open → contained/assessed → proposed → approved/refused → action → verified/closed or reopened | openFinding, assessFinding, proposeDisposition, reviewDisposition, verifyFinding, closeFinding, reopenFinding | Manual complaint/process/audit finding or automatic NCR on confirmed failure (unique inspection/criterion/affected scope); record severity, root scope, affected units, impact, immediate containment and proposed actions. Critical findings flag urgent restrictions, not automatic stock mutation. Closure requires disposition, verified execution where required, linked CAPA and independent verification; reopening invalidates eligibility | Qualified finding and technical disposition; owner effect separately confirmed |
| Disposition | proposeDisposition, reviewDisposition | Options reject, retest, rework, repair, scrap recommendation, use-as-is concession; original fail retained; concession specifies quantity/scope, expiration, evidence, customer/issuer permission if binding, and any Workflow procedure. No concession may override a legal, safety or contractual non-waivable floor. A concession is limited technical permission, not a pass | Approved/refused scoped technical disposition |
| Restriction/rework | requestOwnerAction, reconcileOwnerAction | Send qualified request to exact owner with affected subject, revision, requested action, reason and stable key; release recommendation requires current qualifying review or explicitly applicable approved bounded concession and no known unresolved binding Quality restriction; owner independently evaluates all its own and other binding restrictions. Never infer effect from transport; accept trusted owner receipt only, same request/scope; conflicts need reconciliation | Requested/pending/committed/refused/unknown; committed only on owner confirmation |
| CAPA: initiated → cause assessed → plan approved → implemented → effectiveness checked → closed/ineffective/reopened | createCapa, assessCapa, approveCapa, recordCapaAction, verifyCapa, closeCapa, reopenCapa | Link one or more sources (NCR, audit, complaint, trend, preventive risk); distinguish immediate correction, root cause, preventive action and systemic corrective action. Assign action owner, outcome, due date, success measure, baseline, target and review window. Approval refusal leaves cause assessed with decision and reason; re-assess to revise before approval. Implemented requires all required action evidence and owner receipts. Closure requires all mandatory actions and independent effectiveness evidence; adverse/insufficient evidence leaves ineffective or pending; reopen with follow-up | Quality case outcome; cannot assert another owner's task complete without receipt |
| Quality audit programme and improvement | createAuditReview, recordAuditReview, closeAuditReview | Use approved plan criteria and review scope, independent reviewer, agenda, due date, sampled evidence, findings and management-review conclusions. Start planned review into in-progress; record evidence/revise conclusions in progress; complete only after required scope and mandatory evidence are accounted for or explicitly qualified unresolved. Close completed review on independent approval; refusal preserves completed review with reason and permits a new attributable in-progress revision. Link improvement/CAPA; unresolved critical actions explicitly carried forward. This is quality-management review, not platform Audit custody | Attributable quality audit/review and improvement evidence |
| Evidence disclosure and portability | queryQuality, getQuality, exportQuality, grantDisclosure, revokeDisclosure, importEvidence | Purpose-bound field projection and separately authorised export; external submissions are evidence only. Scoped recipient grants expire/revoke; no anonymous access, public index or unrestricted link | Authorised snapshot or bounded rejection; immutable signed issuer report remains distinguishable |
| Retention and recovery | manageRetention, reconcileQuality, runQualityTasks | Apply §4 holds, disposal and correction rules; resolve unknown owner acknowledgements, outstanding audits, due tasks and expired assertions. No inferred pass during recovery | Source-qualified outcomes and progress |

### Decision method

A plan specifies mandatory/optional criteria, criticality, acceptable values or inclusive lower/upper limits, unit and exact conversion/rounding rule, uncertainty handling, source and measurement method version, coverage and qualification requirements. For a numeric observation use decimal arithmetic and convert only using the pinned approved factor; compare the unrounded value and its declared expanded uncertainty interval against inclusive bounds. Entire interval inside → pass; entirely outside → fail; touching/overlapping outside → indeterminate (an interval wholly inside including equality passes). Exact value without uncertainty is only allowed if the approved method explicitly permits it. Boolean and categorical values use exact permitted sets; unknown or incompatible values → indeterminate. Preserve raw value and conversion provenance. No arbitrary scripts or spreadsheet expressions.

A full inspection requires each declared unit; sampling requires an approved population identity/size, selection method (all, random without replacement or approved deterministic stratification), required sample count, acceptance/rejection number per defect class, switching rule and edition where relevant. Record actual sample identities, selection seed/procedure and exceptions. Distinct sampled units only; count each defective unit once per class, not every defect. Fail if mandatory failure or rejection threshold is reached; pass only if all required sample slots and evidence are eligible and class acceptance limits satisfied; otherwise indeterminate. A plan using a specialist variables/SPC/NDT method must pin its complete qualified calculation, input bounds, rounding, acceptance rules and method/version; never automatically pass from an unverified method, trend or generic statistic. Maintain source revision and reproducible calculation evidence. Stricter applicable binding floor wins; contradictory mandatory requirements block until qualified resolution. Expiry, withdrawal, disputed source and corrected evidence affect prospective use, not historical facts. A retest may establish a new operative disposition for the same explicitly designated gate after review; previous failure remains visible. Following rework, identify new subject revision where applicable.

### Logical data model

Use a private Quality-owned relational namespace **quality**, atomic durable transactions, foreign-key-equivalent integrity and source-owner references, no private cross-owner joins. Each stored record has opaque ID, installation ID, owner scope (tenant/organisation or explicitly installation-owned), monotonically increasing revision, created/changed actor and UTC instant, classification and applicable retention/hold references. IDs unique within installation; all local relationships same authorised owning context except explicit disclosure records. A Ref is {owner, type, id, revision, scope}; validated against authoritative provenance. Quality-owned revision is a positive integer; external source revisions preserve the provider's exact opaque version (positive integer or non-empty version string), with no fabricated numeric coercion. Instant is Clock-qualified UTC; dates and display zones use Clock. Decimal is finite canonical decimal (up to 38 significant digits, 18 fractional digits); integer nonnegative unless specified; bounded text plain, max 4,000 characters; code max 96; arrays bounded below. '?' means optional; '*' means 0..limit; '+' means 1..limit. All fields required unless marked. Source evidence and approval history are immutable after commitment; personal data and sensitive evidence inherit restricted classification.

| Model and purpose | Fields (type/cardinality) and meaning, authority and constraints |
|---|---|
| SubjectScope (value) | subject Ref or locally described subject {kind: product/lot/service/process/repair/other, localKey, description}; gateKey? code, designationRef?, populationSize? positive integer, affectedUnitRefs* Ref, sourceRequirements* Ref; scope cannot claim another owner's identity; inspected population fixed at submission |
| StandardProfile (owned version) | profileId, edition/amendment/clauseRef codes, publisher/source URI, jurisdiction/contractRefs*, validity interval, transition status, method criteriaRefs+, competence/accreditation requirements*, state draft/effective/superseded/retired, predecessorRef?, approvalRef?; no copied standard text without rights |
| Plan (owned revision) | planId, title, subject selector (bounded kind/source/subject refs), state enum above, validFrom/To?, gateKey?, designationRef?, profileRefs*, criteria+ Criterion, sampling Sampling, reviewerRule (independent reviewer required), mandatory procedureRefs*, predecessorRef?, approvalRef?; immutable effective version |
| Criterion (owned value) | criterionId unique within revision, label, methodRef/version, type decimal/boolean/category, unit? code, bounds? decimal pair or allowedValues+ typed, uncertaintyRequired boolean default true for decimal, mandatory boolean, severity minor/major/critical, requiredEvidenceKinds*, competenceRefs*, instrumentRequired boolean, conversionFactor? exact decimal, roundingScale? integer, standardRefs*; bounds ordered, units compatible; no arbitrary executable content |
| Sampling (owned value) | mode full/random/stratified/specialist, population definition, sampleCount positive or full, selection rule/version, class limits {severity, accept, reject}+, switchingRule?, specialistMethodRef?; reject > accept, counts ≤ sampleCount, complete coverage required for pass |
| Inspection (owned aggregate) | planRef, SubjectScope, requesterRef, assigneeRef?, sourceRequestKey?, dueAt?, state, sampleSlots+ {id, unitRef/local ordinal, stratum?}, selectionEvidence?, submissionRef?, reviewRef?, derivedResult pass/fail/indeterminate?, operativeEligibility current/withdrawn/expired/disputed?, predecessorRef?, relatedFindingRefs*; no alternate current technical verdict per designated gate |
| Observation (owned evidence) | inspectionRef, sampleId, criterionId, typed value?, observedAt, recordedAt, unit?, uncertainty? nonnegative decimal, methodRef, instrumentRef?, calibrationEvidenceRef?, producerRef, competenceEvidenceRefs*, evidenceRefs*, eligibility qualified/provisional/withdrawn, computedResult?, correctionOf?; one eligible observation per criterion/sample in submission |
| Evidence (owned metadata) | parentRef, kind observation/report/photo/attestation/calibration/credential/receipt/other, sourceRef/issuer, sourceRevision, observedAt, issuedAt?, receivedAt, digest? plus algorithm, MediaRef? or bounded structured value, signatureVerificationRef?, validity interval?, status provisional/qualified/rejected/withdrawn, disclosureClass, correctionOf?; bytes external, never raw credentials |
| Review (owned immutable decision) | targetRef and exact frozen revision, actorRef, reviewerCompetenceRef?, decision approve/refuse/dispute, result?, basisRefs+, procedureOutcomeRefs*, assuranceRef, reason?, effectiveAt, expiresAt?, correctionOf?; reviewer not author/inspector for technical sign-off or CAPA effectiveness |
| Finding (owned NCR) | originRef?, subjectScope, severity, description, state, discoveredAt, impact/containment text?, affectedRefs*, dispositionRef?, actionRefs*, capaRefs*, verificationRef?, closureRef?; automatic finding unique by failed submission/criterion/scope |
| Disposition (owned revision) | findingRef, kind enum above, scope, reason, expiry?, evidenceRefs+, requiredProcedureRefs*, reviewRef?, status proposed/approved/refused/withdrawn/expired; concession not pass |
| OwnerAction (owned request metadata) | finding/inspectionRef, destinationOwner code, action hold/release/rework/repair/scrap, subjectScope, sourceRevision, stable requestId, state, sentAt?, receiptRef?, receiptRevision?, confirmedAt?, retryDueAt?, reason?; owner receipt is not Quality authority to change destination data |
| CAPA (owned aggregate) | originRefs+, cause?, risk/severity, state, action items+ {id, description, responsibleRef, dueAt, state planned/in-progress/done/refused, evidenceRefs*, externalOwnerRef?}, baseline and target typed measure, method, reviewFrom/To, effectivenessEvidenceRefs*, verifierRef?, reviewRef?, correctionOf?; actions must address cause or preventive risk |
| AuditReview (quality-specific) | planRef, subjectScope, kind internal-audit/management-review, reviewerRef, dueAt, agenda, sampledEvidenceRefs*, findingRefs*, conclusions?, state planned/in-progress/completed/closed, approvalRef? |
| Disclosure (owned grant metadata) | targetRefs+, recipient party/identity Ref, purpose code, field allowlist+, validFrom/To, status active/revoked/expired, approvalRef; IAM and current source rights still required |
| Operation / Outbox (technical owned) | operationId, key, payloadDigest, actor/context, command, status accepted/committed/rejected/pending/unknown/cancelled, resultRef?, safe error?, timestamps, retention; eventId, aggregateRef/revision, eventKind, payload, correlation, delivery attempts/receipt; never purge unresolved effects |

| Relationship | Target model / owner | Cardinality | Integrity and lifecycle rule |
|---|---|---|---|
| plan/profile, inspection/plan | local immutable revisions | N:1 or N:M | No deleting referenced versions; prospective supersession |
| inspection/observation/evidence/review | local parent aggregate | 1:N | Scope and revision checked; freeze submission; append correction |
| finding/disposition/CAPA/action | local case records | 1:N and N:M origins | Closure prerequisites; preserve links after disposal as permitted |
| owner action / receipt | destination owner | 1:N revisions | exact request key and qualified source acknowledgement |
| subject, calibration, competence, standards, files, procedures | relevant source owner | 0:N | provenance and validity checked; no cascade deletion or authority transfer |
| disclosure | source record and recipient | N:M | current source authorisation, expiration and revocation |

Derived queues, latest eligible decision, counts, sample coverage and measures are computed from authorised records; projections retain cutoff, revisions, freshness and completeness. No copied personal profiles, file store, stock ledger or generic process engine. Delete unsubmitted orphan drafts with no references through retention; signed/committed evidence is corrected, withdrawn or legally disposed, preserving minimum permitted lineage. Imports are validated versioned JSON batches (maximum 100) of observations/evidence, preview then atomic commit per batch; all-or-none, report row errors, no import of approval authority or private database restoration. Backup/restore preserves revisions, idempotency and outbox, reapplies erasure/hold decisions and reconciles inflight effects before readiness. Schema evolution preserves historical calculation and event versions, supports compatible additive changes and explicit migration/rollback; incompatible contracts refused, no silent reclassification.

## 3. Public interfaces

**QTY-05–06; Q1–Q5.** The headless typed contract is canonical; HTTP maps to the same authoritative operations. All commands receive trusted caller/context from IAM, requestId/idempotency key, expectedRevision (except create), correlation and applicable reason, evidence and procedure references. Never trust caller-supplied authority; re-evaluate policy, current access, scope, commercial eligibility, required Workflow procedure and assurance immediately before commitment. Reuse same key and same canonical digest returns stored result (reauthorise disclosure); changed digest conflicts. Concurrent stale write conflicts. Read operations accept authorised scope and purpose. Result envelope contains operationId, status committed/rejected/accepted/pending/unknown, recordRef/revision?, value?, safe error?, observedAt, source/certainty. A failed inspection is a business result, not an error. Async status available until terminal; accepted is not committed. Use stable typed codes, canonical common contracts under ADR-0022.

For compactness, Create inputs are the corresponding model's editable fields excluding server-generated identity, state, review/receipt and derived values; update inputs explicitly listed below. Ref parameter is an exact record reference. PageQuery: kind enum plan/profile/inspection/observation/evidence/review/finding/disposition/capa/audit-review/owner-action, optional exact subject/owner/state/severity/assignee/plan/time interval and bounded text search; kind-specific filters parentRef, inspectionRef, criterionId, sampleId, evidence kind, eligibility, finding origin, owner acknowledgement state, due-before/overdue and quality review state where applicable; sort createdAt/dueAt/severity/observedAt then id where supported, cursor scoped to query/caller/cutoff, count 1–100 default 25. Page contains permitted rows, nextCursor?, completeness, cutoff, eligible count only if authorised. Get returns scoped record/history and current eligibility. ExportQuery selects either PageQuery (including up to 100 explicit authorised record refs) or the same qualified MeasureQuery below, with format CSV/JSON or PDF when Export is enabled, selected allowlisted fields and purpose; snapshot limit 10,000 rows, explicit refusal or approved partition, never silently truncate. CSV UTF-8 escaped with spreadsheet-injection neutralisation; JSON typed decimals/refs and absence; manifest includes scope, units, filter, version, digest, cutoff, coverage and limitations. For PDF invoke Export's render-document interface with the same authorised result and visible limitations; stream the returned permitted file or deliver through the approved Media contract if retained. Unavailable PDF binding refuses that format; native CSV/JSON remain.

### Typed operation boundary

Types in this section and the model field catalogue above are jointly normative. Names are Quality-local types, not replacement definitions of any provider-owned contract. All read models are readonly, authorised projections; omitted field means not permitted or not applicable, not a positive or zero value. Every Ref's scope is verified; optional means absent (not null unless explicitly stated). For stored models the common record fields are server-generated, not write inputs.

```ts
export type Id = string;
export type Revision = number; // positive safe integer for Quality-owned state
export type SourceRevision = Revision|string; // original provider version, never coerced
export type Instant = string; // qualified UTC RFC 3339, millisecond precision
export type Decimal = string; // canonical exact decimal; no exponent, NaN or float
export type Scope = {installationId: Id; ownership: 'installation'|'tenant'|'organisation';
  tenantId?: Id; organisationId?: Id; groupId?: Id};
export type Ref = {owner: string; type: string; id: Id; revision: SourceRevision; scope: Scope};
export type Severity = 'minor'|'major'|'critical';
export type Verdict = 'pass'|'fail'|'indeterminate';
export type Eligibility = 'current'|'withdrawn'|'expired'|'disputed';
export type Decision = 'approve'|'refuse'|'dispute';
export type RecordKind = 'plan'|'profile'|'inspection'|'observation'|'evidence'|'review'|
 'finding'|'disposition'|'capa'|'audit-review'|'owner-action';
export type SubjectScope = {subject: Ref|{kind:'product'|'lot'|'service'|'process'|'repair'|'other';
 localKey: string; description: string}; gateKey?: string; designationRef?: Ref;
 populationSize?: number; affectedUnitRefs: readonly Ref[]; sourceRequirements: readonly Ref[]};
export type Criterion = {criterionId: Id; label:string; methodRef:Ref; methodVersion:string;
 mandatory:boolean; severity:Severity; requiredEvidenceKinds:readonly EvidenceKind[];
 competenceRefs:readonly Ref[]; instrumentRequired:boolean; standardRefs:readonly Ref[]} &
 ({type:'decimal'; unit:string; bounds:{lower?:Decimal;upper?:Decimal}; uncertaintyRequired?:boolean;
 conversionFactor?:Decimal; roundingScale?:number} |
 {type:'boolean'; allowedValues:readonly boolean[]} |
 {type:'category'; allowedValues:readonly string[]});
export type Sampling = {mode:'full'|'random'|'stratified'|'specialist';populationDefinition:string;
 sampleCount:number|'full';selectionRule:string;selectionVersion:string;
 classLimits:readonly {severity:Severity;accept:number;reject:number}[];
 switchingRule?:string;specialistMethodRef?:Ref};
export type PlanDefinition = {title:string;subjectSelector:{kind?:string;subjectRefs?:readonly Ref[];
 sourceOwner?:string};validFrom?:Instant;validTo?:Instant;gateKey?:string;designationRef?:Ref;
 profileRefs:readonly Ref[];criteria:readonly Criterion[];sampling:Sampling;
 reviewerRule:'independent';procedureRefs:readonly Ref[]};
export type ProfileDefinition = {edition:string;amendment?:string;clauseRef:string;
 sourceUri:string;jurisdictionRefs:readonly Ref[];contractRefs:readonly Ref[];validFrom:Instant;
 validTo?:Instant;transitionStatus:string;criteriaRefs:readonly Ref[];
 competenceRefs:readonly Ref[];accreditationRefs:readonly Ref[]};
export type EvidenceKind = 'observation'|'report'|'photo'|'attestation'|'calibration'|'credential'|'receipt'|'other';
export type ObservationInput = {sampleId:Id;criterionId:Id;value?:Decimal|boolean|string;
 observedAt:Instant;unit?:string;uncertainty?:Decimal;methodRef:Ref;instrumentRef?:Ref;
 calibrationEvidenceRef?:Ref;producerRef:Ref;competenceEvidenceRefs:readonly Ref[];
 evidenceRefs:readonly Ref[];correctionOf?:Ref};
export type EvidenceInput = {kind:EvidenceKind;sourceRef:Ref;issuer:Ref;sourceRevision:SourceRevision;
 observedAt:Instant;issuedAt?:Instant;digest?:{algorithm:string;value:string};
 mediaRef?:Ref;structuredValue?:JsonValue;signatureVerificationRef?:Ref;
 validFrom?:Instant;validTo?:Instant;disclosureClass:string;correctionOf?:Ref};
export type JsonValue = null|boolean|number|string|readonly JsonValue[]|{readonly [key:string]:JsonValue};
export type DispositionKind = 'reject'|'retest'|'rework'|'repair'|'scrap'|'use-as-is';
export type DispositionInput = {kind:DispositionKind;scope:SubjectScope;reason:string;expiry?:Instant;
 evidenceRefs:readonly Ref[];requiredProcedureRefs:readonly Ref[]};
export type ActionInput = {id:Id;description:string;responsibleRef:Ref;dueAt:Instant;externalOwnerRef?:Ref};
export type MeasureValue = {measure:MeasureCode;value:Decimal;unit?:string;methodRef:Ref;sourceRefs:readonly Ref[]};
export type AuditReviewInput = {planRef:Ref;subjectScope:SubjectScope;kind:'internal-audit'|'management-review';
 reviewerRef:Ref;dueAt:Instant;agenda:string};
export type DisclosureInput = {targetRefs:readonly Ref[];recipient:Ref;purpose:string;
 fields:readonly string[];validFrom:Instant;validTo:Instant;approvalRef:Ref};
export type ReadContext = {scope:Scope;purpose:string;correlationId:Id};
export type CommandContext = ReadContext & {requestId:Id;idempotencyKey:Id;expectedRevision?:Revision;
 reason?:string;evidenceRefs?:readonly Ref[];procedureRefs?:readonly Ref[]};
export type ResultStatus = 'committed'|'rejected'|'accepted'|'pending'|'unknown'|'cancelled';
export type QualityError = {source:'quality';code:string;messageKey:string;category:string;
 outcome:'rejected'|'pending'|'unknown'|'failed'|'timed_out';correlationId:Id;
 retry:'no'|'conditional'|'reconcile';safeFields?:Readonly<Record<string,string|number>>};
export type Result<T> = {operationId:Id;status:ResultStatus;recordRef?:Ref;revision?:Revision;
 value?:T;error?:QualityError;observedAt:Instant;source:'quality';certainty:'known'|'unknown'};
export type PageQuery = {kind:RecordKind;subject?:Ref;owner?:string;state?:string;severity?:Severity;
 assignee?:Ref;plan?:Ref;from?:Instant;to?:Instant;search?:string;parentRef?:Ref;inspectionRef?:Ref;
 criterionId?:Id;sampleId?:Id;evidenceKind?:EvidenceKind;eligibility?:string;originRef?:Ref;
 acknowledgementState?:string;dueBefore?:Instant;overdue?:boolean;reviewState?:string;
 sort?:'createdAt'|'dueAt'|'severity'|'observedAt';cursor?:string;count?:number};
export type Page<T> = {rows:readonly T[];nextCursor?:string;completeness:'complete'|'partial';
 cutoff:Instant;eligibleCount?:number};
export type MeasureCode = 'attempted-inspections'|'reviewed-outcomes'|'first-pass-yield'|'sample-coverage'|
 'defect-counts'|'open-ncr'|'overdue-ncr'|'open-capa'|'overdue-capa'|'age'|'closure-duration'|'effectiveness-rate';
export type MeasureQuery = {from:Instant;to:Instant;measure:MeasureCode;zone?:string;
 groupBy?:'day'|'week'|'month'|'plan'|'method'|'severity'|'subject-kind'|'site'|'organisation'|'supplier'|'criterion';
 plan?:Ref;criterionId?:Id;method?:Ref;subject?:Ref;findingState?:string;severity?:Severity;
 view?:'summary'|'trend'|'pareto'|'run'|'histogram'|'spc'|'effectiveness';sourceRevision?:Revision;cursor?:string};
export type ExportQuery = {selection:{kind:'records';query:PageQuery;refs?:readonly Ref[]}|
 {kind:'measures';query:MeasureQuery};format:'csv'|'json'|'pdf';fields:readonly string[]};
export type GateQuery = {subject:SubjectScope;planRef:Ref;sourceRevision:SourceRevision;asOf?:Instant};
export type Gate = {verdict?:Verdict;eligibility:Eligibility|'unknown';validFrom?:Instant;validTo?:Instant;
 provenance:readonly Ref[];requiredActions:readonly Ref[];ownerActionStates:readonly OwnerActionState[]};
export type OwnerActionState = 'requested'|'pending'|'committed'|'refused'|'unknown';
export type SourceEvidence = {source:Ref;eventId:Id;kind:string;revision:SourceRevision;
 observedAt:Instant;correlationId:Id;proof:Ref;payload:JsonValue;
 qualityProof?: AnySourceProof; ownerReceipt?: OwnerEffectReceipt};
export type SelectionEvidence = {unitRefs?:readonly Ref[];localOrdinals?:readonly number[];
 procedureRef:Ref;seed?:string;exceptions:readonly string[]};
export type TaskInput = {schedule:Ref;occurrence:Id;taskCode:string;deadline:Instant};
export type Settings = {'quality.retention':Readonly<Record<string,number>>;
 'quality.reviewWindow':number;'quality.capaWindow':number;'quality.externalTesting':boolean;
 'quality.offlineDrafts':boolean;'quality.taskInterval':number;'quality.exportLimit':number};
```

Scope must have an actual tenant for tenant ownership and actual tenant and organisation for organisation ownership; installation ownership excludes fabricated tenant/group. Group is delegated resource scope, not a separate owner or authority. Context passed to service is bound by IAM; production callers cannot instantiate a trusted context from a JSON body. Caller identity and assurance are resolved at invocation; types above express only requested scope and purpose. Quality-owned Ref revision must be a positive safe integer and match target for writes; expectedRevision must agree, and is required for non-create commands (operation ID and settings change use their current revision). All arrays are readonly; required nonempty arrays and maxima as specified in the logical data model and capacity rules. Record model catalogue specifies exact named fields and enum constraints; expose only applicable model fields; no raw persistence row or arbitrary PATCH.

### Model projections and events

The following model projections give named, typed fields to the authorised record projection. Each returned model carries its exact Ref, owning scope, cutoff and version; a field withheld by source/field authority is absent. Full authorised projections include every applicable required field; optional history contains the immutable revisions of the same record. A projected record is not permission to act. Model state tokens below are machine values corresponding to the lifecycle catalogue.

```ts
export type PlanState = 'draft'|'reviewed'|'effective'|'superseded'|'retired';
export type ProfileState = 'draft'|'effective'|'superseded'|'retired';
export type InspectionState = 'requested'|'assigned'|'in-progress'|'suspended'|'evidence-pending'|
 'submitted'|'reviewed'|'disputed'|'closed'|'cancelled'|'withdrawn';
export type FindingState = 'open'|'contained'|'assessed'|'proposed'|'approved'|'refused'|'action'|
 'verified'|'closed'|'reopened';
export type CapaState = 'initiated'|'cause-assessed'|'plan-approved'|'implemented'|
 'effectiveness-checked'|'closed'|'ineffective'|'reopened';
export type EvidenceStatus = 'provisional'|'qualified'|'rejected'|'withdrawn';
export type ModelFields = {
 plan:PlanDefinition & {planId:Id;state:PlanState;predecessorRef?:Ref;approvalRef?:Ref};
 profile:ProfileDefinition & {profileId:Id;state:ProfileState;predecessorRef?:Ref;approvalRef?:Ref};
 inspection:{planRef:Ref;subject:SubjectScope;requesterRef:Ref;assigneeRef?:Ref;sourceRequestKey?:Id;
 dueAt?:Instant;state:InspectionState;sampleSlots:readonly {id:Id;unitRef?:Ref;localOrdinal?:number;stratum?:string}[];
 selectionEvidence?:SelectionEvidence;submissionRef?:Ref;reviewRef?:Ref;derivedResult?:Verdict;
 operativeEligibility?:Eligibility;predecessorRef?:Ref;relatedFindingRefs:readonly Ref[]};
 observation:ObservationInput & {inspectionRef:Ref;recordedAt:Instant;
 eligibility:'qualified'|'provisional'|'withdrawn';computedResult?:Verdict};
 evidence:EvidenceInput & {parentRef:Ref;receivedAt:Instant;status:EvidenceStatus};
 review:{targetRef:Ref;actorRef:Ref;reviewerCompetenceRef?:Ref;decision:Decision;result?:Verdict;
 basisRefs:readonly Ref[];procedureOutcomeRefs:readonly Ref[];assuranceRef:Ref;reason?:string;
 effectiveAt:Instant;expiresAt?:Instant;correctionOf?:Ref};
 finding:{originRef?:Ref;subjectScope:SubjectScope;severity:Severity;description:string;state:FindingState;
 discoveredAt:Instant;impact?:string;containment?:string;affectedRefs:readonly Ref[];dispositionRef?:Ref;
 actionRefs:readonly Ref[];capaRefs:readonly Ref[];verificationRef?:Ref;closureRef?:Ref};
 disposition:DispositionInput & {findingRef:Ref;reviewRef?:Ref;
 status:'proposed'|'approved'|'refused'|'withdrawn'|'expired'};
 'owner-action':{parentRef:Ref;destinationOwner:string;action:'hold'|'release'|'rework'|'repair'|'scrap';
 subjectScope:SubjectScope;sourceRevision:SourceRevision;requestId:Id;state:OwnerActionState;sentAt?:Instant;
 receiptRef?:Ref;receiptRevision?:SourceRevision;confirmedAt?:Instant;retryDueAt?:Instant;reason?:string};
 capa:{originRefs:readonly Ref[];cause?:string;risk:Severity;state:CapaState;
 actions:readonly (ActionInput & {state:'planned'|'in-progress'|'done'|'refused';evidenceRefs:readonly Ref[]})[];
 baseline?:MeasureValue;target?:MeasureValue;methodRef?:Ref;reviewFrom?:Instant;reviewTo?:Instant;
 effectivenessEvidenceRefs:readonly Ref[];verifierRef?:Ref;reviewRef?:Ref;correctionOf?:Ref};
 'audit-review':AuditReviewInput & {sampledEvidenceRefs:readonly Ref[];findingRefs:readonly Ref[];
 conclusions?:string;state:'planned'|'in-progress'|'completed'|'closed';approvalRef?:Ref};
 disclosure:DisclosureInput & {status:'active'|'revoked'|'expired'};
};
export type Projected<K extends keyof ModelFields> = {kind:K;ref:Ref;cutoff:Instant;
 fields:Readonly<Partial<ModelFields[K]>>;history?:readonly Projected<K>[];eligibility?:Eligibility};
export type QualityEventKind = 'quality.plan-effective'|'quality.plan-retired'|'quality.profile-approved'|
 'quality.profile-retired'|'quality.inspection-requested'|'quality.inspection-submitted'|'quality.inspection-reviewed'|
 'quality.inspection-corrected'|'quality.inspection-closed'|'quality.inspection-cancelled'|'quality.finding-opened'|
 'quality.finding-changed'|'quality.disposition-decided'|'quality.owner-action-requested'|'quality.owner-action-reconciled'|
 'quality.capa-changed'|'quality.capa-effectiveness-decided'|'quality.quality-review-closed'|'quality.disclosure-changed'|
 'quality.retention-changed';
export type QualityEvent = {schemaVersion:1;eventId:Id;kind:QualityEventKind;source:Ref;
 subjectScope:SubjectScope;occurredAt:Instant;committedAt:Instant;actorRef:Ref;correlationId:Id;
 evidenceRefs:readonly Ref[];correctionOf?:Ref;outcome:{state?:string;verdict?:Verdict;
 eligibility?:Eligibility;ownerActionState?:OwnerActionState}};
```

The public event subject and evidence references must be safe for the recipient; qualify access or suppress delivery rather than expose concealed identifiers. Outbox replay and correction preserve original identifiers and source revision. No uncommitted event is distributed.

### Callable operations

Every operation below is asynchronous. In this interface `C<I,O> = (context: CommandContext, input: I) => Promise<Result<O>>` and `Q<I,O> = (context: ReadContext, input: I) => Promise<Result<O>>`. Each `Ref` parameter is the exact aggregate reference; `Target = {ref:Ref}`. Record outputs are scoped model projections defined in the logical model catalogue (with actual fields of the named model), not a raw private row. Status and safe error are always present as appropriate; a business fail remains a committed verdict. Evidence/approval fields use the common command context as well as operation-specific input and may not be silently substituted. For all decisions other than approval require reason; review checks independent actor and approved requirements. Every operation entry in the HTTP catalogue is implemented independent of HTTP.

```ts
type C<I,O> = (context:CommandContext,input:I)=>Promise<Result<O>>;
type Q<I,O> = (context:ReadContext,input:I)=>Promise<Result<O>>;
type Target = {ref:Ref};
type P<K extends keyof ModelFields = keyof ModelFields> = K extends keyof ModelFields ? Projected<K> : never;
type ReviewInput = Target & {decision:Decision;evidenceRefs:readonly Ref[];reason?:string};
type Reason = Target & {reason:string};
type EvidenceAction = Target & {evidenceRefs:readonly Ref[]};
type Interval = {validFrom:Instant;validTo?:Instant};
export interface QualityService extends QualityLifecycle {
 createPlan:C<PlanDefinition,P<'plan'>>;
 revisePlan:C<Target & {definition:PlanDefinition},P<'plan'>>;
 reviewPlan:C<ReviewInput,P<'review'>>;
 activatePlan:C<Target & Interval & {designationRef?:Ref},P<'plan'>>;
 retirePlan:C<Reason & {effectiveAt:Instant},P<'plan'>>;
 saveProfile:C<ProfileDefinition & {predecessorRef?:Ref},P<'profile'>>;
 approveProfile:C<Target & Interval & {evidenceRefs:readonly Ref[]},P<'profile'>>;
 retireProfile:C<Reason & {effectiveAt:Instant;approvalRef:Ref},P<'profile'>>;
 requestInspection:C<{planRef:Ref;subject:SubjectScope;dueAt?:Instant;sourceRequestKey?:Id},P<'inspection'>>;
 assignInspection:C<Target & {assigneeRef:Ref;dueAt?:Instant},P<'inspection'>>;
 startInspection:C<Target & {selection:SelectionEvidence},P<'inspection'>>;
 suspendInspection:C<Reason & {action:'suspend'|'resume'},P<'inspection'>>;
 recordObservation:C<Target & ObservationInput,P<'observation'>>;
 attachEvidence:C<{parentRef:Ref}&EvidenceInput,P<'evidence'>>;
 attestEvidence:C<EvidenceAction & {decision:'qualify'|'reject'|'withdraw'},P<'evidence'>>;
 submitInspection:C<Target & {observationRefs:readonly Ref[];evidenceRefs:readonly Ref[]},P<'inspection'>>;
 reviewInspection:C<ReviewInput,P<'review'>>;
 closeInspection:C<EvidenceAction,P<'inspection'>>;
 cancelInspection:C<Reason,P<'inspection'>>;
 correctInspection:C<Reason & {affectedEvidenceRefs:readonly Ref[]},P<'inspection'>>;
 requestRetest:C<Reason & {subject:SubjectScope;dueAt?:Instant},P<'inspection'>>;
 openFinding:C<{originRef?:Ref;subject:SubjectScope;severity:Severity;description:string},P<'finding'>>;
 assessFinding:C<Target & {impact:string;containment:string;affectedRefs:readonly Ref[];severity:Severity},P<'finding'>>;
 proposeDisposition:C<Target & DispositionInput,P<'disposition'>>;
 reviewDisposition:C<EvidenceAction & {decision:'approve'|'refuse'|'withdraw';reason?:string},P<'disposition'>>;
 verifyFinding:C<EvidenceAction,P<'finding'>>;
 closeFinding:C<EvidenceAction,P<'finding'>>;
 reopenFinding:C<Reason & {evidenceRefs:readonly Ref[]},P<'finding'>>;
 requestOwnerAction:C<{parentRef:Ref;destinationOwner:string;action:'hold'|'release'|'rework'|'repair'|'scrap';
 subject:SubjectScope;reason:string},P<'owner-action'>>;
 reconcileOwnerAction:C<Target & {receiptRef?:Ref;requery?:true},P<'owner-action'>>;
 createCapa:C<{originRefs:readonly Ref[];risk:Severity;actions:readonly ActionInput[]},P<'capa'>>;
 assessCapa:C<Target & {cause:string;actions:readonly ActionInput[];baseline:MeasureValue;target:MeasureValue;
 methodRef:Ref;reviewFrom:Instant;reviewTo:Instant},P<'capa'>>;
 approveCapa:C<ReviewInput,P<'capa'>>;
 recordCapaAction:C<Target & {actionId:Id;state:'planned'|'in-progress'|'done'|'refused';
 evidenceRefs:readonly Ref[];ownerReceipt?:Ref},P<'capa'>>;
 verifyCapa:C<EvidenceAction & {actual:MeasureValue},P<'capa'>>;
 closeCapa:C<EvidenceAction,P<'capa'>>;
 reopenCapa:C<Reason & {evidenceRefs:readonly Ref[]},P<'capa'>>;
 createAuditReview:C<AuditReviewInput,P<'audit-review'>>;
 recordAuditReview:C<Target & {action:'start'|'record'|'complete';sampledEvidenceRefs:readonly Ref[];
 conclusions?:string;findingRefs:readonly Ref[]},P<'audit-review'>>;
 closeAuditReview:C<ReviewInput,P<'audit-review'>>;
 queryQuality:Q<PageQuery,Page<P>>;
 getQuality:Q<Target & {includeHistory?:boolean},P>;
 getGate:Q<GateQuery,Gate>;
 queryMeasures:Q<MeasureQuery,MeasureSnapshot>;
 exportQuality:C<ExportQuery,ExportArtifact>;
 grantDisclosure:C<DisclosureInput,P<'disclosure'>>;
 revokeDisclosure:C<Reason,P<'disclosure'>>;
 queryDisclosures:Q<{targetRef?:Ref;cursor?:string;count?:number},Page<P<'disclosure'>>>;
 importEvidence:C<{schemaVersion:1;mode:'preview'|'commit';batch:readonly ImportRow[];previewDigest?:string},ImportResult>;
 getOperation:Q<{operationId:Id},OperationStatus>;
 cancelOperation:C<{operationId:Id;reason:string},OperationStatus>;
 manageRetention:C<{recordRefs:readonly Ref[];decision:'hold'|'release'|'archive'|'dispose';approvalRef:Ref},OperationStatus>;
 getSettings:Q<Record<never,never>,SettingsSnapshot>;
 changeSettings:C<{values:Partial<Settings>},ConfigurationReceipt>;
 getHealth:Q<Record<never,never>,Health>;
 reconcileQuality:C<{operationRef?:Ref;count?:number},OperationStatus>;
 receiveSourceEvidence:C<SourceEvidence,OperationStatus>;
 runQualityTasks:C<TaskInput,OperationStatus>;
 contributeQualityFacts:Q<MeasureQuery,MeasureSnapshot>;
 contributeQualityDiscovery:Q<{query?:PageQuery;watermark?:string},DiscoveryPage>;
}
export type MeasureRow = {group:string;value?:Decimal;unit?:string;numerator?:number;denominator?:number;
 eligible:number;missing:number;provisional:number;indeterminate:number;sourceRefs:readonly Ref[];
 methodRef?:Ref;baselineRef?:Ref;limitations:readonly string[]};
export type MeasureSnapshot = {query:MeasureQuery;rows:readonly MeasureRow[];cutoff:Instant;
 sourceRevision:SourceRevision;completeness:'complete'|'partial';nextCursor?:string;
 chart?:{kind:NonNullable<MeasureQuery['view']>;points:readonly MeasurePoint[];limitations:readonly string[]}};
export type MeasurePoint = {id:Id;group?:string;observedAt?:Instant;value?:Decimal;unit?:string;
 uncertainty?:Decimal;lower?:Decimal;upper?:Decimal;centre?:Decimal;controlLower?:Decimal;
 controlUpper?:Decimal;count?:number;cumulative?:Decimal;signal?:string;sourceRef?:Ref};
export type ExportArtifact = {format:ExportQuery['format'];mediaType:string;manifest:{
 scope:Scope;fields:readonly string[];cutoff:Instant;version:1;digest:string;
 coverage:string;limitations:readonly string[]};stream?:AsyncIterable<Uint8Array>;mediaRef?:Ref};
export type ImportRow = {kind:'observation';inspectionRef:Ref;value:ObservationInput}|
 {kind:'evidence';parentRef:Ref;value:EvidenceInput};
export type ImportResult = {previewDigest:string;issues:readonly {row:number;error:QualityError}[];
 records:readonly Ref[]};
export type OperationStatus = {operationId:Id;revision:Revision;status:ResultStatus;
 resultRef?:Ref;error?:QualityError;observedAt:Instant;progress?:{scanned:number;processed:number;
 refused:number;unknown:number};nextRun?:Instant};
export type SettingsSnapshot = {values:Partial<Settings>;revision:Revision;sourceRefs:readonly Ref[];
 missing:readonly (keyof Settings)[]};
export type ConfigurationReceipt = {ref:Ref;status:'committed'|'pending'|'rejected'|'unknown'};
export type Health = {state:'ready'|'degraded'|'unavailable';modes:Readonly<Record<string,string>>;
 pending:number;unknown:number;observedAt:Instant;limitations:readonly string[]};
export type DiscoveryPage = {rows:readonly {ref:Ref;title?:string;state?:string;metadata:JsonValue}[];
 watermark?:string;completeness:'complete'|'partial';cutoff:Instant};
```

Provider receipt, source event and discovery inputs are only admitted from registered and authorised bindings; a reference or asserted payload alone is never proof. `ConfigurationReceipt` above is a Quality projection of the owner receipt, not a substitute Configuration contract. A Quality-specific provider adapter may map a published owner operation into the required Quality effect only through that owner's public contract. The Qualified cross-owner exchange section defines the additive Quality-facing projections, including the conceptual targets for partial provider contracts; published owner operations and their original types remain unchanged.

### Operation and endpoint catalogue

Paths below are relative to /api/quality/v1. GET query parameters and path IDs validated against the model; POST accepts versioned JSON; canonical revision precondition from body or If-Match (conflict if inconsistent); no raw patches or generic state mutation. Return 200 query/commit, 201 new committed record, 202 accepted with operation ID; 400 invalid, 401 missing authentication, 403 denied (404 concealed resource), 409 state/revision/key conflict, 429 limits, 503 unavailable; uncertain effect returns explicit pending/unknown and reconciliation reference. Every route invokes its named operation under the listed permission (prefix quality.). Server-only operations have no HTTP route because they require trusted worker/source bindings, not browser authority.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| createPlan | POST /plans | plan.manage | Plan editable definition → draft Plan |
| revisePlan | POST /plans/:id/revisions | plan.manage | Ref, replacement definition → new draft |
| reviewPlan | POST /plans/:id/review | plan.approve | Ref, decision, reason, evidence → Review/reviewed or draft with recorded refusal |
| activatePlan | POST /plans/:id/activate | plan.approve | Ref, effective interval, designation → effective revision |
| retirePlan | POST /plans/:id/retire | plan.approve | Ref, effectiveAt, reason → retired revision |
| saveProfile | POST /profiles | plan.manage | StandardProfile definition, predecessor? → draft profile revision |
| approveProfile | POST /profiles/:id/approve | plan.approve | Ref, effective interval, evidence → approved profile |
| retireProfile | POST /profiles/:id/retire | plan.approve | Ref, effectiveAt, reason and approval evidence → retired profile |
| requestInspection | POST /inspections | inspection.manage | plan Ref, SubjectScope, dueAt?, sourceRequestKey? → requested Inspection |
| assignInspection | POST /inspections/:id/assign | inspection.manage | Ref, assigneeRef, dueAt? → assigned Inspection |
| startInspection | POST /inspections/:id/start | inspection.perform | Ref, selection evidence → in-progress Inspection |
| suspendInspection | POST /inspections/:id/suspend | inspection.perform | Ref, suspend/resume, reason → revised Inspection |
| recordObservation | POST /inspections/:id/observations | inspection.perform | Ref, Observation editable fields → Observation |
| attachEvidence | POST /evidence | evidence.submit | parentRef, Evidence editable metadata → Evidence |
| attestEvidence | POST /evidence/:id/attest | evidence.verify | Ref, verification evidence, qualify/reject/withdraw → evidence revision |
| submitInspection | POST /inspections/:id/submit | inspection.perform | Ref, selected observation/evidence refs → frozen submission/result |
| reviewInspection | POST /inspections/:id/review | inspection.approve | Ref, decision, evidence and reason → Review, verdict/eligibility |
| closeInspection | POST /inspections/:id/close | inspection.manage | Ref, closure evidence → closed Inspection |
| cancelInspection | POST /inspections/:id/cancel | inspection.manage | Ref, reason → cancelled Inspection |
| correctInspection | POST /inspections/:id/correct | inspection.approve | Ref, affected evidence, reason → linked successor, withdrawn verdict |
| requestRetest | POST /inspections/:id/retest | inspection.manage | Ref, scope, dueAt?, reason → linked requested Inspection |
| openFinding | POST /findings | finding.manage | originRef?, SubjectScope, severity, description → Finding |
| assessFinding | POST /findings/:id/assess | finding.manage | Ref, impact, containment, affectedRefs, severity → assessed Finding |
| proposeDisposition | POST /findings/:id/dispositions | finding.manage | Ref, Disposition editable fields → proposed Disposition |
| reviewDisposition | POST /dispositions/:id/review | finding.approve | Ref, approve/refuse/withdraw, approval evidence → Review/Disposition |
| verifyFinding | POST /findings/:id/verify | finding.approve | Ref, action/verification evidence → verified or unresolved |
| closeFinding | POST /findings/:id/close | finding.approve | Ref, closure evidence → closed Finding |
| reopenFinding | POST /findings/:id/reopen | finding.manage | Ref, reason and evidence → reopened Finding |
| requestOwnerAction | POST /owner-actions | finding.manage | parentRef, destinationOwner, action, SubjectScope, reason → OwnerAction |
| reconcileOwnerAction | POST /owner-actions/:id/reconcile | finding.approve | Ref, qualified receipt or requery request → confirmed/unknown status |
| createCapa | POST /capa | capa.manage | originRefs, risk, proposed actions → CAPA |
| assessCapa | POST /capa/:id/assess | capa.manage | Ref, cause, actions, baseline/target/method/window → assessed CAPA |
| approveCapa | POST /capa/:id/approve | capa.approve | Ref, decision, evidence → approved/refused plan |
| recordCapaAction | POST /capa/:id/actions/:actionId | capa.perform | Ref, action state, evidence/owner receipt → updated action |
| verifyCapa | POST /capa/:id/verify | capa.approve | Ref, measured effectiveness and evidence → effective/ineffective/unknown |
| closeCapa | POST /capa/:id/close | capa.approve | Ref, closure evidence → closed CAPA |
| reopenCapa | POST /capa/:id/reopen | capa.manage | Ref, reason/evidence → reopened CAPA |
| createAuditReview | POST /quality-reviews | review.manage | AuditReview editable fields → planned review |
| recordAuditReview | POST /quality-reviews/:id/record | review.manage | Ref, action start/record/complete, sampled evidence, conclusions, findingRefs → in-progress/completed review |
| closeAuditReview | POST /quality-reviews/:id/close | review.approve | Ref, decision, evidence → closed or refused |
| queryQuality | GET /records | view | PageQuery → Page |
| getQuality | GET /records/:kind/:id | view | Ref, purpose, includeHistory? → authorised projection |
| getGate | GET /gates/:gateKey | view | exact SubjectScope, plan/source revision, asOf? → verdict, eligibility, validity, provenance, required actions; unknown when unavailable |
| queryMeasures | GET /measures | report | MeasureQuery → bounded qualified MeasureSnapshot with table and optional chart-source projection |
| exportQuality | POST /exports | export | ExportQuery → stream or accepted operation producing authorised file |
| grantDisclosure | POST /disclosures | share | Disclosure editable fields → scoped grant, no IAM role |
| revokeDisclosure | POST /disclosures/:id/revoke | share | Ref, reason → revoked |
| queryDisclosures | GET /disclosures | share | scope, targetRef?, cursor → scoped grant page |
| importEvidence | POST /imports | evidence.submit | schemaVersion, preview/commit, batch, previewDigest? → validation or committed records |
| getOperation | GET /operations/:id | view | operationId → caller/authorised-resource scoped status |
| cancelOperation | POST /operations/:id/cancel | operate | operationId, reason → cancelled if not committed; else actual status |
| manageRetention | POST /retention | retain | scope, recordRefs, approved hold/release/archive/dispose decision → qualified operation |
| getSettings | GET /settings | settings.view | scope → effective settings and provenance |
| changeSettings | POST /settings | settings.manage | scope, setting values, expected revision → Configuration-owned receipt |
| getHealth | GET /health | operate | scope → bounded readiness and queue status, no business details |
| reconcileQuality | POST /reconcile | operate | scope, operationRef?, bounded batch → operation status |
| receiveSourceEvidence | Not Applicable — trusted server ingress | service | source envelope, event/receipt, revision, scope, correlation → qualified intake outcome |
| runQualityTasks | Not Applicable — registered server handler | service | schedule/occurrence, scope, task code, deadline → qualified run status |
| contributeQualityFacts | Not Applicable — source-bound typed query | report | authorised source selection, snapshot cursor → bounded source facts |
| contributeQualityDiscovery | Not Applicable — source-bound typed query | view | authorised scope, query/watermark → eligible source projections |

Read permissions do not imply mutation/export. For partner ingress attachEvidence and getQuality require recipient-specific grant and IAM-resolved principal; external issuer without account uses a trusted authenticated Integrations binding or scoped human submitter, never anonymous link. Revocation rechecked before each response or download. Operation status is not a way to retrieve otherwise denied information. Retention, settings and source owner links do not proxy unrelated owner commands.

### Errors

Stable source codes quality.<suffix>; messageKey equals code. Safe fields are approved IDs only when visible, field identifier, bounded limit and correlation token; no raw measurements, customer/specification names, provider messages or stacks. Error Normalisation maps trusted extracted code and source-asserted outcome, using generic fallback for unknown. Reject without mutation unless explicit pending/unknown; reconcile uncertain effects before retry.

| Code suffix | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| invalid-input, invalid-method, invalid-sampling, incompatible-unit | Invalid shape, unsupported rule or conversion; invalid | rejected; no | code; safe field |
| invalid-state, revision-conflict, duplicate-key | Transition, stale revision or changed replay; conflict | rejected; conditional after reread | code; safe revision |
| unauthenticated, access-denied, assurance-required, procedure-required | Missing caller (unauthenticated) or authority (forbidden) | rejected; no until resolved | generic if sensitive |
| not-found | Missing/concealed; not_found | rejected; no | generic |
| evidence-incomplete, competence-invalid, calibration-invalid, constraint-unresolved | Missing qualifying evidence; invalid/unavailable for unresolved source | rejected or indeterminate business result; conditional | safe reason |
| source-conflict, receipt-conflict | Contradictory evidence or acknowledgement; conflict | rejected or unknown; reconcile | code |
| hold-active, non-overridable | Disposal or concession barred; forbidden | rejected; no | generic |
| limit-exceeded | Capacity limit; throttled | rejected; conditional | limit |
| dependency-unavailable, clock-untrusted, audit-unavailable | Required provider/assurance absent; unavailable | rejected/pending; conditional | generic/code |
| timed-out, outcome-unknown | Deadline or effect unknown; unavailable/unclassified | timed_out/uncertain; unknown | correlation |
| operation-failed | Unexpected failure; internal | failed or unknown; conditional if known no effect | generic |

### Events, diagnostics, reporting and discovery

Committed outbox event names quality.plan-effective, plan-retired, profile-approved, profile-retired, inspection-requested, inspection-submitted, inspection-reviewed, inspection-corrected, inspection-closed, inspection-cancelled, finding-opened, finding-changed, disposition-decided, owner-action-requested, owner-action-reconciled, capa-changed, capa-effectiveness-decided, quality-review-closed, disclosure-changed, retention-changed. Common event carries schema version, eventId, source aggregate Ref/revision, subject scope, occurred/committed time, safe outcome, actor/service reference, correlation, permitted evidence references and correctionOf?; payload is relevant new state, verdict/eligibility or requested/confirmed status for that event, not raw test data. Persist event atomically with change. Deliver at least once through Message Queue if composed; deduplicate by event ID; order per aggregate revision; detect gaps and query source, ignore stale updates, reconcile conflicts. Retain undelivered outbox with bounded backpressure; no exactly-once or transport-as-effect claim. Consume qualified Product revision/withdrawal, Asset calibration withdrawal, Qualification/Verification revocation, Inventory/Manufacturing receipts and policy/hold changes via receiveSourceEvidence; reconcile affected active eligibility, never rewrite history; qualify source and refuse unauthorised or stale input.

Audit receives attributable approved/refused sign-offs, plans/profile/designation changes, NCR dispositions, override/concession, correction, CAPA approval/closure/reopening, disclosure/export, retention and privileged settings/recovery or denied critical access. Event includes actor, assurance, action, exact resource/revision, owning scope, time, purpose, outcome, safe evidence refs and correlation. Mandatory accountability durable with transaction; if required custody or evidence guarantee cannot be achieved, refuse controlled act before commitment; reconcile receipt separately and expose pending custody, never fabricate it. Logging receives quality.validation-failed (warning, aggregate rate), quality.dependency-failed (error), quality.reconciliation-required (warning), quality.delivery-failed (error), quality.integrity-failed (critical), quality.capacity-exceeded (warning), quality.recovered (info), with safe code, operation, duration, correlation and opaque context; no raw lab files, proprietary designs, secrets or identifiable worker analytics. Logging downtime does not roll back legitimate commit. Observability receives bounded latency, queue depth/age, rejection and error rates, readiness, correction and reconciliation counts; no tenant labels exposed outside authorised diagnostics.

Native measure definitions: attempted inspections (unique jobs submitted), reviewed pass/fail/indeterminate counts (latest eligible review at cutoff), first-pass yield = first reviewed pass / first reviewed determinate jobs, separately report unknown/indeterminate and missing coverage; sample coverage = eligible required slots / required slots; defect counts unique findings by class, distinct subject units where known; open/overdue NCR and CAPA counts, age from openedAt, closure duration, effectiveness rate = effective checked / determinate checked CAPA, separately pending/ineffective. Zero denominator → no value, not zero. Group by authorised period (UTC interval/local display zone), plan, method, severity, subject kind, site, organisation/supplier reference where permitted; no cross-tenant roll-up without explicit scope. Return source revisions, correction lineage, denominators, observed cutoff and coverage; no inferred business performance from logs. Reporting optionally consumes source snapshots, owns cross-domain aggregates and scheduled reports. Search optionally receives source-qualified IDs, safe titles/status and permitted metadata, not raw evidence; enforce source authority before ranking/counts and again on retrieval; correction, revocation and deletion invalidate contribution. Native lists and reports remain usable without Reporting/Search. No public database read interface: typed projections suffice.

**MeasureQuery / MeasureSnapshot.** Query accepts authorised scope, purpose, finite period, measure code, grouping (permitted period/day/week/month or dimensions above, or criterion for attributable findings), optional exact plan/criterion/method/subject/finding state/severity filters and view (summary, trend, pareto, run, histogram, spc, effectiveness), requested source revision and cursor where applicable. Omitted view is summary. Return numeric or typed absence values, group keys, applicable unit, numerator/denominator, eligible/missing/provisional/indeterminate counts, source revision and cutoff, method/baseline reference where relevant, completeness and safe filter/drill references. Maximum 100 aggregate groups and 1,000 ordered individual points per response; refuse excessive unaggregated requests or use explicit bounded pages with a consistent snapshot, never silently downsample. Derived projection is transient; no new user-owned report definition. Source-filter selection and aggregate population must respect current row/field authorisation before calculation and disclosure. No arbitrary formula or executable method input.

For Pareto, assign each eligible finding to one declared severity or uniquely attributable criterion, otherwise unclassified; sort by descending count and stable group ID, cumulative count divided by same population count, zero denominator absent. For run/histogram/SPC require one comparable criterion revision, unit and method; use approved exact conversions, only qualified current observations for computations, expose excluded counts and correction status; ordered run by observedAt then stable ID, include permitted raw values, uncertainty and specification bounds. Histogram uses ten equal-width bins spanning eligible min/max, half-open except final inclusive endpoint; all-equal values form one bin; exact comparisons use canonical decimals or rational boundaries before display rounding. Refuse incompatible or incomplete population rather than claim complete statistics. SPC is available only when the applicable approved specialist method produces complete ordered points, qualified baseline, centre/control limits and method-defined signals with reproducible version/evidence; return unavailable with reason otherwise. Do not substitute engineering tolerance limits for statistical control limits. No new unqualified statistical verdict or independent method selection. Effectiveness returns case's pinned comparable baseline, target and actual measured value with evaluation window, method, coverage and current independent decision. These projections supply §6 charts and accessible data tables and can be exported via exportQuality subject to separate permission.

## 4. Roles, permissions and data protection

**QTY-08–09.** Apply ADR-0003/0005/0007/0017/0018/0020 and Identity and Access, Security and Privacy Standards. Register the following permissions via IAM; organisational role names are not hard-coded. The trusted principal, owner, active scope, purpose, resource and field eligibility are checked inside every operation. Service identity is scoped to an approved ingress/handler, never impersonates a reviewer. Assignment is not a grant. No inferred membership or inherited cross-organisation access. Routine tenant administration cannot read customers' restricted evidence. Installation-level profiles are shared only by explicit publication to selected consuming contexts, no write-through; personal preferences may change display only. Groups can receive delegated resource rights through IAM, not local membership records. External parties receive only explicitly granted resources, including partner evidence upload; no public domain data or unrestricted bearer links. No cross-installation lookup; federation uses separately authorised source disclosures. Domain 1 infrastructure operators have no business rights.

| Permission (quality. prefix) | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| view | query/get/gate/status/discovery | permitted records, fields and purpose | authorised principal; external grant limits |
| plan.manage / plan.approve | draft and control profile/plan | owner context | approved competent plan reviewer distinct from author for approval |
| inspection.manage / inspection.perform / inspection.approve | assign, capture, submit, review, correct | contracted scope, assigned inspector/competent reviewer | assignment validated; independent technical reviewer |
| evidence.submit / evidence.verify | intake/attestation | explicit parent and evidence class | verified issuer, competence where required |
| finding.manage / finding.approve | assess/disposition/owner action | affected scope | independent approver for disposition/closure |
| capa.manage / capa.perform / capa.approve | plan, implement, verify and close | scoped action/case | only assigned actor/owner; effectiveness reviewer independent |
| review.manage / review.approve | quality audit/review | scoped plan | impartial review, approval separate |
| report / export | measures/source projection or export | authorised rows/fields, purpose | export separate from view; approvals and disclosure controls |
| share | grant, revoke, list disclosure | owned records and exact recipient | cannot grant access exceeding authority; current source checks |
| settings.view / settings.manage | effective settings / change | permitted configuration scope | Configuration owns activation |
| retain | archive, hold execution, disposal | record and legal scope | qualified retention/hold authority; no override |
| operate | health/reconcile/cancel jobs | scoped operational resources | no implied unrestricted records |
| service | source intake and scheduled handlers | registered non-human binding, limited command/scope | credential rotation and revocation; no human approval |

Require authenticated human, appropriate IAM assurance for ordinary protected activity; technical sign-off, concession, plan/profile activation, disclosure of confidential evidence, correction/withdrawal, destructive disposition and privileged retention/settings require phishing-resistant step-up and authentication within 5 minutes (stricter effective policy wins). Mandatory independent approvers and procedure evidence cannot be bypassed by typed/HTTP/worker paths; Policy/Legal Compliance qualify applicable obligations, Workflow owns generic mandated procedures, Quality owns the resulting technical decision. Refuse if identity, assurance, policy, source proof or required procedure cannot be established. Break-glass only through governing IAM emergency procedure, cannot waive non-overridable constraints or sign as another actor.

Restrict trade secrets, personal/health evidence and customer designs; no unauthorised surveillance. Use encrypted transport/storage, protected key custody and approved cryptographic verification; verify digests/signatures/issuer validity where required; no home-grown crypto. Media handles file scanning and permission-aware delivery; do not fetch arbitrary URL or execute embedded content. Limit inputs, rate and export budgets; prevent injection, replay, CSRF and identifier guessing. Disallow unrestricted free-text secrets, avoid profile data duplication. Record purpose, recipient and retention classification; privacy requests through Privacy, legal holds through qualified Legal Compliance. Configuration requires approved retention period per record class and jurisdiction/contract; no global arbitrary deletion. Archive read-only once operationally closed; restore only with authorised scope and compatible revision. On expiry dispose only after hold/reference review; erase eligible personal fields and retain minimal non-identifying lineage or restricted mandatory evidence according to qualified rule. Backups subject to recovery/erasure replay, no unrestricted restored data. Missing/conflicting rules stop affected disposal or disclosure, not unrelated inspections.

## 5. Dependencies and composition

**QTY-07, QTY-12.** No material conceptual ownership decision remains open for the specified scope; missing implemented contracts are later-gate delivery prerequisites, not claimed operational bindings. Public contracts below are conceptual boundary requirements, not claims of existing exports. Core headless service uses framework-independent compiled contracts; optional Nuxt contribution exposes HTTP, screens and native resources; default modular monolith. Host supplies bindings, routes, branding, enabled modes, context and lifecycle in one public composition entry; no Quality business logic or private imports in host, 50-line capability-specific limit. Apply ADR-0012 DEP-01–08 and ADR-0022. Required base dependencies are mandatory even headless; conditional provider must be available for the selected feature unless an explicitly allowed qualified source proof provides that fact. No artificial substitute provider for required production usage. Exchange of source-qualified facts can be via supplied immutable proof, without mandatory RPC to the subject owner or circular manufacturing dependency.

| Dependency or contribution | Public contract / resource | Required or optional / applicability | Inputs, outputs and behaviour when unavailable or failing |
|---|---|---|---|
| IAM Integration | caller-resolution, access-decision-port, rights-manifest | required | trusted caller, assurance, scope, permission declaration and current access; deny if unavailable |
| Configuration | setting-declaration, effective-settings, setting-change | required | typed settings and revision/activation; missing mandatory policy refuses affected act |
| Clock | current-time, temporal-validation, temporal-arithmetic | required | ordinary UTC readings, temporal validation, periods and deadlines; separately qualified Infrastructure UTC-01 observation required for time-sensitive commitment |
| Error Normalisation | normalise-error | required | local safe catalogue mapping, no service |
| Audit | evidence-intake | required | mandatory accountable evidence and receipt; refuse if durable guarantee absent |
| Logging | diagnostic-intake | required | bounded diagnostics, safe loss/health; ordinary outage does not undo commit |
| Media | media-intake, media-reference-admission, media-delivery | conditional file evidence | scoped reference, digest, scan/delivery outcome; no unsafe attachment or unqualified pass |
| Policy / Legal Compliance / Privacy / Workflow | policy-evaluation / qualified-constraint / disclosure-constraint / procedure-requirement-evidence and approval-outcome | conditional when applicable | qualified constraints/procedure/hold and disclosure, blocked if missing; no new generic policy/workflow |
| Product / Manufacturing / Inventory | product-revision / operation-execution / stock-operations, material-genealogy | conditional source cooperation | versioned subject/technical requirements, delegated gate and owner-specific receipt. No private store nor reverse mandatory call; accept qualified supplied proof, unknown blocks affected gate |
| Warehouse / Logistics / Asset / Facility / Party / Order / Qualification / Verification | receiving / delivery-evidence / asset-evidence / zone-governance / party-reference / commercial-obligation / award-decision, award-eligibility, scheme-definition / issuer-trust, qualified-finding | conditional source facts | receipt/custody, calibration, site, parties and obligation, competence/issuer evidence; missing mandatory facts indeterminate, no duplicated source masters |
| Integrations | provider-operation, callback-intake | optional external | lab submission/receipt and status, bounded verified request and result; unavailable stays pending; native qualified inspection unaffected |
| Message Queue | message-handoff | optional transport | committed outbox and receipt; no event-dependent guarantee without transport, typed source queries remain authoritative |
| Scheduler | schedule-registration | optional automatic jobs | registered scoped handler; without scheduling, due/expiry evaluated on read/write and operator can reconcile manually |
| Notifications | notice-intake | optional | due/review/critical findings restricted notices; no delivery claim without receipt |
| Reporting / Search | report-source / source-registration | optional consumer contributions | source-qualified rows/metadata, no reverse runtime dependency; native interrogation remains |
| Observability | signal-intake | optional | safe metrics; missing collector visible as degraded |
| Export | render-document | optional PDF report | pass authorised qualified evidence projection, no competing file rendering; native CSV/JSON mandatory |
| UI / Theme Manager / Help | component-library / effective-theme / contextual-help | required for optional workspace | semantic components/tokens/help resolution, no workspace activation without compatible providers; headless remains |
| Localisation | translation-request | optional content translation | source-authored translations remain; unavailable translated content explicitly marked, no invented translation |
| Infrastructure | scoped PostgreSQL connection, migration identity and runtime role; selected Media resources if enabled | required durable DB; conditional object bytes via Media | isolated schema, RLS where applicable, no bootstrap/provisioning power; readiness fails missing or unsafe resource |

No additional mandatory caching, direct storage, provider-specific client or generic approval engine. In-memory request-scoped calculation only; persistent cross-request permission/result caches Not Applicable because eligibility and evidence change and bounded indexed reads suffice; optional Search projection invalidation is source-qualified, not verdict cache. Source fact receipts contain only required snapshots, not duplicated masters. Data contribution to Reporting/Search, help and native messages does not require reverse runtime dependency. Supplier/Procurement/customer context comes through Party/Order or qualified source proof; no assumed repository/interface identifier for an absent owner. The selected infrastructure contract supplies scoped Postgres; G3 DB-01, DB-SEARCH-01 if selected Search provider, ST-01/02 where Media's selected storage requires them, UTC-01 for trusted UTC; APP-01–04 at installation integration. No provisioning, permanent allocations or production credentials here.

### Qualified cross-owner exchange (compatibility 1)

The following compatibility-1 boundary defines Quality's required interpretation and the minimum source-owned projections for cooperation. It is additive: it preserves each provider's existing interface, permissions, data model and outcome categories. The provider (or its provider-owned public adapter) maps its existing public service to the projection; where the public implementation is not yet available, the conceptual interface is the delivery specification, not a claim of a callable export. No additional provider endpoint, transport, mandatory reverse call or duplicate source master is required. Source proofs can be delivered through authenticated registered ingress instead of a synchronous lookup. Quality owns admission and technical interpretation, not the source assertion. An adapter must not manufacture missing fields or derive a positive fact from an unrelated operation.

**Exchange shapes.** Ref, Scope, Instant, Decimal and SubjectScope have the meanings in Quality's public model. Provider-specific opaque IDs, version strings and scope are preserved exactly in the source reference/proof; if a provider uses a different revision representation, retain that original immutable version in `sourceVersion` instead of converting it into a fabricated integer. Quality's local revision is independent. `evidence` references an authenticated, independently verifiable source assertion, not arbitrary JSON or a bearer credential. Effective intervals are start-inclusive, end-exclusive; `freshUntil` cannot extend source or policy validity. Historical observations remain historical; current positive reliance requires a current complete qualified projection immediately before consequential commit. Negative information is not concealed as positive; denied/absent responses do not disclose record existence.

```ts
export type SourceKind = 'product-revision'|'manufacturing-gate'|'inventory-stock'|
 'warehouse-receipt'|'logistics-delivery'|'asset-calibration'|'facility-zone'|
 'party-reference'|'commercial-obligation'|'qualification-award'|'verification-finding';
export type SourceTarget = {owner:string;type:string;id:string;sourceVersion:string|number;scope:Scope};
export type SourceSelection = {target:SourceTarget; subject:SubjectScope; at:Instant;
 purpose:string; correlationId:string; requiredEvidence:readonly Ref[]};
export type SourceBase = {target:SourceTarget;subject:SubjectScope;evidence:readonly Ref[];
 authority:Ref;observedAt:Instant;recordedAt:Instant;effectiveFrom:Instant;
 effectiveUntil?:Instant;freshUntil:Instant;limitations:readonly string[]};
export type SourceDetails = {
 'product-revision':{item:Ref;revision:Ref;state:'approved'|'withdrawn'|'retired'|'unknown';
  specificationRefs:readonly Ref[];technicalCriteria:readonly {id:string;sourceRef:Ref;type:'decimal'|'boolean'|'category';unit?:string;lower?:Decimal;upper?:Decimal;allowedValues?:readonly (boolean|string)[]}[];bindingFloorRefs:readonly Ref[]};
 'manufacturing-gate':{order:Ref;operation:Ref;definition:Ref;gateKey:string;
  designation:Ref;mode:'native'|'delegated';required:boolean;criteriaRefs:readonly Ref[];
  requiredScope:SubjectScope;quantity?:Decimal;unit?:string};
 'inventory-stock':{stockRefs:readonly Ref[];genealogyRefs:readonly Ref[];
  quantity?:Decimal;unit?:string;restrictions:readonly Ref[];condition:'known'|'unknown'};
 'warehouse-receipt':{work:Ref;lineRefs:readonly Ref[];confirmationRefs:readonly Ref[];
  custodyRefs:readonly Ref[];quantity:Decimal;unit:string;condition:'good'|'not-good'|'unknown';
  stockReceipt?:Ref};
 'logistics-delivery':{shipment:Ref;leg?:Ref;unitRefs:readonly Ref[];proofRefs:readonly Ref[];
  state:'confirmed'|'refused'|'pending'|'unknown';custodyRef?:Ref};
 'asset-calibration':{instrument:Ref;calibration:Ref;methodScopeRefs:readonly Ref[];
  result:'pass'|'fail'|'unknown';calibratedAt:Instant;validUntil:Instant;
  restrictions:readonly Ref[];issuer:Ref};
 'facility-zone':{site:Ref;zone:Ref;layoutRevision:Ref;use:string;
  result:'eligible'|'restricted'|'unknown';restrictionRefs:readonly Ref[]};
 'party-reference':{party:Ref;kind:'person'|'organisation';
  status:'usable'|'restricted'|'unknown';relationshipRefs:readonly Ref[]};
 'commercial-obligation':{order:Ref;line:Ref;acceptedRevision:Ref;
  status:'effective'|'cancelled'|'superseded'|'unknown';
  acceptanceRefs:readonly Ref[];nonWaivableRefs:readonly Ref[];quantity?:Decimal;unit?:string};
 'qualification-award':{award:Ref;decision:Ref;subject:Ref;issuer:Ref;mandate:Ref;
  schemeRevision:Ref;status:'active'|'suspended'|'withdrawn'|'superseded'|'disputed'|'unknown';
  finality:'final'|'non-final';outcome:'award'|'refuse'|'refer'|'correct'|'suspend'|'withdraw'|'reinstate';
  scopeEvidence:readonly Ref[]};
 'verification-finding':{finding:Ref;issuer:Ref;source:Ref;claim:string;
  status:'qualified'|'refused'|'invalid'|'revoked'|'expired'|'indeterminate';
  subjectBinding:Ref;profile:Ref;assurance:string;value?:boolean|string|number;
  restrictions:readonly string[]};
};
type SourceProof<K extends SourceKind> =
 | {kind:K;status:'complete';fact:SourceBase & SourceDetails[K]}
 | {kind:K;status:'partial'|'stale'|'pending'|'unknown'|'unavailable'|'denied'|'concealed';
    correlationId:string;reasonCode:string};
type SourceRead<K extends SourceKind> =
 (context:ReadContext,request:SourceSelection)=>Promise<SourceProof<K>>;
export type SourceBindings = {readonly [K in SourceKind]?: SourceRead<K>};
export type OwnerEffectRequest = {requestId:string;idempotencyKey:string;digest:string;
 origin:Ref;destination:'inventory'|'manufacturing';target:SourceTarget;
 action:'hold'|'release'|'rework'|'repair'|'scrap';subject:SubjectScope;
 technicalDecision:Ref;reason:string;expectedSourceVersion:string|number;deadline:Instant;
 priorRestriction?:Ref};
export type OwnerEffectReceipt =
 | {requestId:string;digest:string;destination:'inventory'|'manufacturing';
    state:'committed';effect:SourceTarget;receipt:Ref;subject:SubjectScope;
    action:OwnerEffectRequest['action'];observedAt:Instant;committedAt:Instant}
 | {requestId:string;digest:string;destination:'inventory'|'manufacturing';
    state:'refused'|'pending'|'unknown';receipt?:Ref;reasonCode:string;observedAt:Instant};
export type OwnerEffectBinding = {
 submit(context:CommandContext,request:OwnerEffectRequest):Promise<OwnerEffectReceipt>;
 readBack(context:ReadContext,request:OwnerEffectRequest):Promise<OwnerEffectReceipt>;
};
```

The source read and effect bindings are Quality consumer-facing composition projections, not new generic services or declarations that the providers already publish identically named methods. Initialise only configured bindings; a required fact may instead come from an exact source-qualified supplied proof. Adapters may do structural mapping only. Resolve caller/workload, target, scope, recipient, current purpose and field rights through provider authority, preserve proof/limitation references and qualified times, and refuse scope or provenance mismatch. Every requested proof must match the exact subject and selection; maximum 100 evidence/related refs per projection, up to 200 technical criteria, bounded work and pages under source limits. Missing or redacted mandatory fields return partial, not complete. A complete fact can be negative. Only an authorised trusted ingress may deliver the corresponding proof in receiveSourceEvidence; unknown kinds, stale duplicate versions and unqualified assertions do not change eligibility; conflicting same-source revisions are retained for reconciliation. No reverse dependency is introduced.

**Provider-specific reconciliation.** Existing published operations are used unchanged where available; the identified conceptual operations govern when the owner's published contract is partial. The following mappings define the delivered/exchanged fact, never permission to reproduce the owner's operation.

| Owner and interface | Existing/target source operations and precise mapping |
|---|---|
| Product — product-revision | Use Product getRevision for exact item/revision, validateSelection for prospective usability, and approved specification references/values from the returned revision or an authenticated Product-owned evidence contribution. Withdrawn, retired, stale or changed revision cannot establish current suitability. Do not infer engineering tolerances from arbitrary attributes or display text; explicit approved engineering criterion/unit and binding floor evidence required. Quality owns inspection method, sampling and verdict criteria, subject to those binding constraints. If the revision projection does not expose these fields, use the additive approved source proof above. Product retains design authority. Quality's plan pins the original revision. |
| Manufacturing — operation-execution / Quality inspection and disposition | Source getDefinition, getOrder, getOperation and requestInspection/recordGate in Manufacturing's conceptual catalogue. GateDefinition identifies native/delegated gate and exact pinned operation and definition; the source supplies the effective designation, prescribed criteria, population/quantity and validity. Manufacturing requests Quality inspection with exact gate/scope and stable source key, consumes getGate and qualified committed/revoked Quality facts. Its native recordGate remains unchanged for native gates; delegated gate records the Quality verdict reference only. Manufacturing alone decides operational continuation/rework. For owner effects map to pauseOperation/holdOrder, resumeOperation/resumeOrder, decideDisposition and createRework as applicable to exact scope and approved instructions. A refusal/pending result is not successful action, and no Quality pass commits operation completion. |
| Inventory — stock-operations, material-genealogy | Use getGenealogy and authorised stock/hold reads; map hold to placeHold with type quality, exact subjects and technical authority ref, release to releaseHold for the exact prior hold ID with current qualified authority. Inventory evaluates every applicable restriction and retains sole stock authority. Receipts identify the committed hold/release record and actual affected subjects; a transport receipt or absent hold does not establish release. Repair/rework/scrap recommendations require the applicable owner operation and independently confirmed inventory movement if any; no synthetic direct stock mutation. |
| Warehouse — receiving | Conceptual getWork and confirmed line/verified work/committed handover records (confirmLine, verifyWork, commitHandover). Supply exact work/site/line confirmations, actual counted units, condition, custody and separately confirmed Inventory receipt if applicable. Warehouse's ingestObservation accepts qualified Quality disposition, not proof of physical handling; refuse unconfirmed or mismatched reception. Native handling inspection remains separate; Quality consumes no private warehouse tables. |
| Logistics — delivery-evidence | Use getShipment/getTimeline and getProof/listProofs; preserve actual proof, shipment leg, handling-unit scope, status and custody acknowledgement. Failed/refused/pending delivery is not confirmed delivery. No inferred receipt from planned route or carrier dispatch. |
| Asset — asset-evidence | Use getAsset/listObservations/listObligations and listHistory for exact instrument, calibration observation, accepted outcome, applicable method/measurement scope, obligation/validity and restrictions. Only source-authored qualified calibration evidence grants prospective suitability under pinned Quality method; unknown/missing expiry/scope or withdrawal blocks affected use. No calibration lifecycle or certification created in Quality. |
| Facility — zone-governance | Use applicable source zone/layout revision, restrictions and public eligibility qualification; qualifySpace may be used only where its published scope/use semantics match the selected work. Otherwise use the additive source projection of approved zone constraints. No inference from geometry or an unqualified facility identifier; Facility retains site restrictions. |
| Party — party-reference | resolveParties/getSnapshot with registered purpose and minimum qualifying fields; use source status and qualified representation evidence where needed. Unknown/erased/concealed or inapplicable representation is not recipient or producer authority. Explicit Quality grant plus IAM and current source privacy rules remain required. |
| Order — commercial-obligation | Use getOrder with exact accepted revision and qualified obligation/line evidence. Only effective accepted obligations may supply acceptance requirements/non-waivable floors explicitly linked to the scope. If these are not exposed, consume signed source evidence from Order or qualified applicable legal/contract authority; do not treat commercial acceptance, payment or a generic order as technical conformity. |
| Qualification — award-decision, award-eligibility, scheme-definition | Use QualificationAwardV1.getAward with exact award, subject and issuer; match current final active award or positively confirmed corrective/reinstated award, decision, mandate, scheme revision and validity. Consume scheme/eligibility evidence only through the corresponding Qualification conceptual interfaces when required; history is obtained as an attributed award revision, not a separate award-history contract. Quality alone applies the plan's competence rule, including role/method/scope; a Qualification award is not authority to inspect or approve. Award status change/correction/withdrawal revokes prospective reliance; historical fact retained. No reverse required dependency. |
| Verification — issuer-trust and qualified-finding | Use EvaluateIssuerTrust, VerifyClaim, GetEvaluation and CheckAttestationStatus from the published compatibility-1 projection where the exact audience, purpose, issuer, mandate, profile, subject and claim can be bound. General Quality use follows the same conceptual operations and source-qualified findings; no expansion of an existing Credentials-only grant. Require current complete sufficient issuer and claim/status evidence where mandated, compatible assurance and no blocking caveats. Pending, negative, unknown or expired findings never imply verification. Quality does not issue legal accreditation or rewrite source evidence. |

Owner-effect requests are persisted before handoff; the technicalDecision reference identifies the exact applicable reviewed result, authorised finding/hold recommendation or approved disposition (release requires the qualifying result/concession and exact prior restriction). digest binds exact destination, target/source version, subject, action, technical decision, reason and restriction. `readBack` uses the original request identity, rejects conflicting payload/receipt, never repeats an uncertain action. No receipt is inferred from dispatch, Quality approval or an acknowledgement of receipt. Only destination-owned committed effect with matching request, digest, action and scope may move Quality OwnerAction to committed; if actual scope differs, remain unknown and reconcile. Admission and execution use independently verified authority; destination may refuse. Unsupported actions remain recommendations with refused/unavailable state, not fabricated effects. On correction, revocation, expiry or a new source revision revalidate prospective eligibility before use; protective holds stay in force until the owning authority independently permits release. Existing quality gate and event compatibility is unchanged. Provider operations may be implemented independently from Quality and vice versa.

**Source contributions.** Quality exposes its existing query/measure/discovery contracts. Reporting binds its ReportSource declaration/readSnapshot/readBatch/verifyCurrent (optional detail) to Quality's authorised query and measure projections; each sourceId/projectionId, schemaRevision, supported measure, field, grouping and purpose maps exactly to the Quality catalogue. Snapshot/cursor pinned to scope, filter, cutoff and watermark; changed, withdrawn, restricted or unknown validation invalidates downstream reliance. Reporting owns cross-owner calculation, never receives private Quality storage. Search registers a source describing only allowed metadata/fields and scopes, using the existing source-registration and source retrieval/restriction interfaces; supply committed source revisions, watermark, changes and invalidation from contributeQualityDiscovery. Authorise before ranking/counts and retrieval, never expose raw evidence. Both are optional inbound consumers; native interrogation/export remains independent. Quality declares help contexts and i18n resource contribution; Help resolves registered context and Localisation may translate attributed content only. No downstream package imports required for the core.

**Compatibility and verification obligations.** Preserve all published provider types, methods, error codes and scope/permission meanings. These projections add no new mandatory provider dependency or provider permission. Mapping unknown or unsupported source fields fails closed, not defaulted. Historical proof and operative current permission are distinct. Acceptance demonstrates qualified complete and negative evidence, withheld fields, invalid/expired proof, denial/concealment, cross-scope mismatch, conflicting duplicate, withdrawal, exact replay and ambiguous owner action, all native flows without source cooperation, and real provider mappings when selected. Unimplemented target facets are delivery prerequisites only, not runtime compatibility claims. The Quality contract defines these projection types and their consumer composition entry; provider implementation specifications must satisfy this conceptual boundary without changing their existing interfaces.

### Shared provider composition mapping (compatibility 1)

Clock supplies ordinary readings and arithmetic, not independently verified UTC confidence. The host supplies `utcAssurance.observe()` from the separately provisioned Infrastructure UTC-01 read-only assurance resource (`utc-synchronisation`). The result must identify the actual installation and protected observation/reference; the binding qualifies actual infrastructure status, policy revision, authenticated witness, offset/uncertainty, freshness and expiry under applicable Quality constraints. Require status qualified and current Clock reading at or after observedAt and strictly before validUntil; recheck immediately before time-dependent dispatch, approval, commitment and recovery. Missing, malformed, stale, degraded or unknown evidence blocks affected action; no local/system-clock fallback. Historical authorised facts remain labelled. The read has no time-administration authority.

The shared interface identifiers in the descriptor are conceptual discovery identifiers. The exact owner-side callable contract is the provider's public contract family below, not a newly named route or method on that provider. Bind one compatible provider instance at composition; route registered producer and user calls through the prevailing trusted scope. All mappings are provider-neutral, preserve source status, version, evidence and validity, and never widen rights or introduce a new mandatory mode. The provider's corresponding public types are authoritative. Where a public facet is target-only, implement its already approved semantics at the owner; no simulated production success.

| Binding | Provider public entry / operation | Exact Quality usage and result qualification |
|---|---|---|
| IAM Integration 1 | ScopedIAM.resolveScopedCaller / decideScoped, Authorisation's public CallerAssertion, DecisionInput, Decision, ResourceDescriptor, Scope and PermissionDefinition | Register each exact quality permission as resource/action with its owning risk/assurance, no guest/public grant. Trusted event resolves actual actor and calling workload; installation uses actual Domain 2 installation; tenant/organisation uses Domain 3 actual tenant and owning group; organisation is a domain selector, not new IAM scope. Resolve actual personal group through Identity if applicable; deny if not representable. Match caller, target, revision, requested action, scope, purpose, context and current assurance. Only current allow and satisfied obligations is allow; deny, step-up, unavailable, expired or unknown never grant. Independently check Quality business rules, separation of duties and grant expiry; register no invented group or membership. |
| Configuration 2 | defineConfigurationSetting / ConfigurationSettingDeclaration, resolveQualifiedScopeSnapshot for platform/tenant, getConfigurationResources().resolveEffective for registered exact resource context, requestChange | Declare seven quality.* keys with constraints/defaults in Settings, owner quality, declaration version 1, server visibility, no public/account override. Installation maps platform, tenant maps actual tenant; organisation maps only actual permitted owning group/resource context with authoritative scope (no invented organisation setting kind). Resolve atomically selected keys, complete effective values, source revision and validity; missing retention blocks activation. Use current revision at change; return Configuration receipt, pending not activation. No cast of workloads to humans; use published qualified service read where supported, otherwise block affected scheduled operation. |
| Clock 1 | Public now, arithmetic add, compare and qualified temporal validation | Read ordinary Clock UTC instant and separately qualified Infrastructure assurance, preserve canonical millisecond instant and known uncertainty; elapsed durations use Clock arithmetic, inclusive/exclusive validity as declared. No local clock substitution for consequential commit; unavailable, stale or untrusted blocks time-sensitive use. |
| Error Normalisation 1 | normaliseError({catalogue, inputCode, ...}) / published normalisation request | Register Quality error catalogue, map safe extracted codes with original source and known outcome; no stack or raw payload, no retry escalation by normalisation. Unknown provider error remains unknown where effect uncertain. |
| Audit 1 | Audit.submit, submitBatch, reconcileReceipt / createAuditRelay and createAuditIntake | Register source quality and attributable assertion types for controlled decisions, evidence and refusals; immutable source event ID, digest, origin, scope, qualified actor/time/action, resource/revision, permitted evidence and correlation. Quality first durably records required source accountability and outbox atomically, pre-admission must satisfy mandatory evidence/custody floor. Submit approved assertion with trusted producer; accepted independent custody distinct from source commit; reconcile same source event ID/fingerprint for uncertain receipt. Never fabricate accepted custody or weaken mandatory precondition. |
| Logging 1 | LoggingService.submit, submitDurable, getReceipt with DiagnosticDefinition / DiagnosticInput | Register only listed quality diagnostic codes, category/severity, bounded operation/duration/result attributes, classification, purpose and approved retention/disclosure/preservation refs; trusted producer scope. No measurements, names, evidence bytes or raw errors. Receipt distinguishes pending/filtered/accepted/rejected/throttled/unavailable/uncertain and unconfirmed/committed; ordinary logging outage degrades diagnostics, does not reverse source commit. |
| Media 1 | prepareUpload, claimUpload, resolveAssets, attachment toReference/eligibility, reserveUse, confirmUse, deliver | Use Media-owned verified intake, processing/scan, ready exact revision, permitted audience and use reservation; atomically persist Quality metadata/intent and confirm Media use against committed Quality source version, release reservation on refusal or reconcile uncertainty. File ref is not bytes or grant. Recheck current eligibility and authorised delivery after approval or revocation; no arbitrary external URL or direct storage. |
| Policy 1 | evaluatePolicy | Use exact definition, scope, typed facts (subject kind, designated gate, severity, method, eligibility, disposition, evidence completeness), operation and revision; return current applicable policy result, rule/definition revision, procedure/obligation requirements and validity. No inferred permissive result from unknown/conflict, no Quality policy engine or arbitrary formula. |
| Legal Compliance 1 | getQualifiedConstraints, listHolds/getHold | Supply exact scope, resource/action, category, purpose, jurisdiction, effective date and evidence refs; consume qualified constraint, mandatory floor, validity and hold. Contradictory or unresolved applicability blocks affected disclosure/disposal or concession. |
| Privacy 1 | resolveDisclosure, resolveRetention (resolveProcessing where applicable) | Provide exact controller/activity, subject/category, purpose, recipient, fields, scope, trigger and time; consume applicable permission/hold/retention and qualification. Unknown/missing mandatory decision cannot authorize disclosure/disposal; Quality executes only its own eligible record action. |
| Workflow 1 | procedure-requirement-evidence source binding, getOutcome / approval-outcome | Register source quality, exact immutable Quality operation, target/revision, action/key/digest, current procedure requirement/profile, policy revisions and independent participant conditions. Check outcome with exact CaseBinding and source current evidence; final approved procedure is one condition, not Quality sign-off or another owner effect. Refusal, stale, incomplete, pending or unknown blocks controlled action. |
| Integrations 1 | getOperationCapabilities, submitProviderOperation, getAttempt/getReceipt, reconcileAttempt, qualified callback intake | Bind approved external lab connection and immutable operation/version, scope, sample/criterion/plan revision, minimum permitted evidence and stable request/digest. Accept only authenticated callback/results for original attempt/source; submission receipt is pending, never a lab result or verdict. Reconcile original attempt before repeat. Validate method, issuer, calibration and competence independently. |
| Message Queue 1 | handoff(context, claim, source) / reconcileCustody and registered source claim/checkpoint | Quality owns the committed outbox and stable event/revision; expose immutable authorised claim and checkpoint after independent custody; MQ receipt is transport custody, not destination's effect. Use same original claim/digest on recovery; retain until confirmed, bounded backpressure, no direct provider transport. |
| Scheduler 1 | registerSchedule with Definition and Command, registered handler | Declare Quality task codes, scope, occurrence ID, deadline, actor/workload and revision; runQualityTasks rechecks current authority and deduplicates occurrence. No direct Temporal access. Missing mode uses on-access expiry and bounded operator recovery; scheduler acceptance never means job succeeded. |
| Notifications 1 | submitNotice and authorised listNotices/getNotice status via owner | Register notice type/purpose and approved recipient scope, opaque reference and template key; no confidential lab details or raw evidence. Custody receipt is not confirmed delivery; due state remains native. |
| Observability 1 | recorder(sourceId) / submitTelemetry | Register bounded operational instruments (latency, counts, queue age/depth, readiness and failure), no identity or raw Quality labels; preserve valid units, source registration and receipt; collector outage only degrades visibility. |
| Export 1 | renderDocument / renderPdf | Provide eligible typed report content/fields, qualified cutoff/coverage/limitations, selected locale and document format. Honour render limits and reported losses; PDF optional only, native CSV/JSON independent; delivered output is not a legal certificate. |
| UI 1 | published UI component library and provideUiContext/useUiContext | Compose public components, semantic primitives and accessible interactions; no direct cross-owner service or UI private imports. |
| Theme Manager 1 | SemanticPresentationTheme v1, useThemeRuntime().effectiveTheme, public presentation.css | Use existing semantic vocabulary and effective theme; host-selected fallback as owner's contract, no Quality theme state or competing override. The conceptual effective-theme label names this existing interface, not a new provider export. |
| Help 1 | composeHelp, native manifest/context contribution, resolveContext/getTopic | Register the Quality help contexts and permitted topic resources; current audience and help scope enforced. Essential action instructions remain available; no exposure of inaccessible examples. |
| Localisation 1 | requestTranslation and qualified result/read-back | Bind authorised source-revisioned text, source/target locale, purpose, rights and revision. Asynchronous or incomplete remains unavailable translated content, never changes source evidence or machine tokens. Native messages and source text remain usable. |

Reporting and Search are incoming consumers as specified in Qualified cross-owner exchange, not dependencies of Quality. Provider versions describe the current target compatibility family, not a package release. All public provider types remain owner-owned; Quality's projection is permitted only as a narrow structural mapping from public input and result, not a reimplementation. A required provider that cannot represent a selected scope or required field refuses the affected operation; no permissive adapter, fallback local authority or unknown-as-success. Where a provider publishes only a subset of its conceptual design, the shared mapping specifies the additive requirement in the design and does not alter any accepted provider interface. Real binding and compatibility acceptance remain G2–G4 delivery evidence, not an outstanding ownership or interaction design decision.

### Settings

Quality declares its permission, setting, policy-fact, handler and resource contributions at composition, using the designated public registration contracts. Policy facts include subject kind, gate designation, severity, method, eligibility, disposition kind and evidence completeness; values are source-qualified, with unknown explicit. Required procedures are carried by qualified policy evidence, not inferred from severity. No Quality-specific commercial product is required; where commercial entitlement applies, consume the host's authoritative policy/entitlement decision before operation. Quality declares settings to Configuration; getSettings/changeSettings resolve its public effective settings and change receipt, not a private settings store. Scope installation defaults then tenant and permitted organisation overrides; stricter qualified constraint always controls; no personal security overrides. Approved revisions effective prospectively, pinned to plan/job, with current revocation/security checked at use. Missing/invalid mandatory setting prevents affected activation; last-known policy is not authority for sensitive changes. No secrets in Quality settings; external connection secret refs owned by Integrations/Infrastructure.

| Setting | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| quality.retention | map record class → positive duration, no default | required prior to activation; legal hold overrides | settings.manage and qualified retention policy |
| quality.reviewWindow | days integer 1–365, 14 | tenant/organisation, due-time default, mandatory earlier deadline prevails | settings.manage, new records |
| quality.capaWindow | days 1–730, 30 | same; explicit case deadline may be stricter | same |
| quality.externalTesting | boolean false | installation/tenant; require approved provider mapping if true | settings.manage + approved binding |
| quality.offlineDrafts | boolean false | tenant; only managed devices where approved; expiry 8 hours maximum | settings.manage, no offline approval |
| quality.taskInterval | minutes integer 5–1440, 60 | selected scheduler only, no duplicate overlapping scope tasks | settings.manage |
| quality.exportLimit | integer 1–10000, 10000 | installation maximum and stricter tenant bound | settings.manage |

### Operational requirements

| Operational concern | Requirement / limit | Failure and recovery behaviour |
|---|---|---|
| Capacity | plan ≤ 200 criteria, job ≤ 10,000 sample/criterion observations, ≤100 evidence refs per observation, batch ≤100, bounded request ≤1 MiB metadata; larger approved work partitioned into linked jobs with explicit gate coverage | refuse exceeding budget, never truncate or split silently |
| Reference performance | Under 50 concurrent authorised users, 100,000 inspection records and 1 million observations on accepted development PostgreSQL, p95 native list/detail ≤500 ms, bounded synchronous metadata command ≤1 s excluding external calls; concurrent operations isolate tenants | long exports/reconciliation accepted asynchronously; report progress/timeout, no partial commitment |
| Execution | 30 s interactive deadline, 15 min export/reconcile batch; max 5 retries of transient safe operations with exponential backoff 1 min–1 h, owner-effect uncertainty always reconciled first; one occurrence per scope/task/time | missed jobs coalesce to due scan, no duplicate effects; cancel only uncommitted work |
| Recovery | host agreed DB RPO ≤ 24 h, RTO ≤ 4 h as baseline, stricter risk requirement prevails; verify scoped restore and source reconciliation | no readiness until migration compatibility, integrity, policy, clock and unresolved safety effects checked; mark uncertain and block only affected gate |
| Lifecycle | validate bindings/settings, migrate through owner migration role, register IAM/resources/handlers, reconcile outbox then readiness; stop intake, drain within 30 s or checkpoint, release scoped resources | expose degraded/unavailable per mode, no raw internals; recover by stable IDs |
| Scaling | stateless service instances over durable transaction boundary, bounded worker concurrency (default 4 per installation, per-context fair admission) | backpressure and retry advice; no cross-context queue disclosure |

Jobs scan due inspections/reviews/CAPA, expiry, pending source receipts and outbox/audit delivery, retention candidates (no automatic unauthorised disposal); record occurrence, progress scanned/processed/refused/unknown, last/next run, deadline and result. Recheck trusted authority at execution. No overlapping duplicate scope runs; cancellation checkpoints; restart resumes from durable progress. Notifications optional, overdue state computed even when absent. Offline mode stores only encrypted minimal draft observation intents (no confidential files unless approved), expiry 8 hours, reauthenticate/revalidate current revisions on sync, purge on sign-out/revocation/expiry, mark pending/refused/conflict/committed; never approve offline.

Use full applicable publicly inspectable commercial-use-permissive MIT, ISC, BSD or Apache-2.0 upstream implementations; no open-core paid-gated mandatory functionality. Prioritise Ajv or Zod (one canonical validation source), decimal.js for precision, simple-statistics for verified descriptive methods, ECharts or Chart.js (not both by default) for accessible charts through presentation, platform OpenTelemetry; conditional bounded rules evaluation only if appropriate, no generic engine approval; PDF through Export. No default Neo4j, Redis, Elasticsearch, maintenance-only ZXing implementation, unreviewed mathjs/jStat or inactive renderer. Exact pins, full release/source, transitive licensing/security and numerical evidence at G2/G3; no vendor types in contracts. Manual code entry remains mandatory if optional scanner absent.

## 6. Presentation, help and internationalisation

**QTY-10.** The optional Quality workspace is a complete, reusable, role-aware operational interface over §3; the headless service does not require it. When selected, all applicable functions below must be discoverable and operable. The host owns global navigation, context selection, branding and route placement; Quality owns its local workspace, domain presentation and interactions. Use the designated UI and Theme Manager contracts, the Presentation Standard UX-01–12 and the shared UI visual language. Use Configuration and Logging as approved adaptive/operational reference patterns, not as new dependencies or fixed layouts.

### Visual system and adaptive workspace

Provide one Quality entry in host capability navigation. Default workspace /quality, with relocatable subroutes below; no shared template edits. Use a rounded neutral workspace, a clear page title and current permitted context, a compact toolbar, and a local icon-led navigation row with text labels, semantic active fill and bottom indicator. Links navigate; buttons change in-place selections or execute actions. Group navigation into Overview, Plans, Inspections, Findings, CAPA, Reviews, Evidence and Measures; Settings and Operations are subordinate authorised destinations. On narrow containers, retain the selected destination, label and accessible menu for remaining routes; never require horizontal page scrolling. Breadcrumbs on details link to the authorised parent list, retaining filters and focus.

Use the public theme's semantic typography, spacing, surfaces, dividers, radius, density, focus and Fill/Pen pairs; no local hard-coded palette or competing global theme. Page title is strongest, followed by section headings, values and labels; secondary metadata is quiet but legible. Align comparable measurement values, use tabular numerals and explicit units. Avoid decorative cards, redundant borders, repeated headings, oversized metrics and unnecessary copy. Use whitespace to distinguish tasks, not to obscure useful content. Keep the primary action near the task; group secondary actions in a labelled menu only when space or action count justifies it. Destructive actions are separately placed, never the default. Use progressive disclosure for method details, provenance and history; mandatory safety/eligibility information remains visible.

| Meaning | Presentation |
|---|---|
| Confirmed pass / effective / accepted action | Success tone with explicit qualified label; distinguish reviewed verdict from stored observation and external owner effect |
| Fail / critical finding / failed command | Error tone with icon and text; show reason and next permitted action; a command failure is not a failed inspection |
| Indeterminate / stale / expired / provisional / incomplete | Warning tone with precise state wording and explanation; never visually combine unknown with pass |
| Awaiting review / attention due | Notification tone; explicit queue/action label |
| Requested / pending owner acknowledgement / processing | Info tone, timestamp/status and next check; never imply actual restriction or commit |
| Refused / withdrawn / disputed / cancelled / superseded | Explicit state plus appropriate error/warning/neutral meaning; preserve historic verdict separately |

Badges are passive classifications, not controls, permissions or proof of outcomes. Alerts communicate a current exception; confirmed absence alone permits an empty state. Do not rely on colour, position or icons alone. Verify light, dark, high-contrast, reduced-motion, enlarged text and user-controlled theme/density modes with accessible contrast and visible focus.

Adapt to the available **workspace container**, not device identity. At wide widths (approximately 1,100 CSS pixels and above) use a main work area and contextual panel where beneficial; at intermediate widths (approximately 700–1,099) use a two-column layout only when each panel remains usable; otherwise stack. On narrow containers, use one primary task column, compact contextual header, stacked fields, expandable evidence and full-width or wrapping action groups. These are layout targets, not fixed breakpoints; reflow earlier when content, locale or host sidebar demands it. A specialised comparison table may scroll only inside a labelled region with accessible row/card alternative and persistent meaning of headers. Do not truncate essential values; allow wrapping or a labelled reveal of full value. At mobile/tablet sizes use at least 44 × 44 CSS pixel touch targets wherever feasible; sticky task controls must never obscure content, focus, keyboard or errors. Use native input semantics and appropriate decimal/text keyboards; do not force numeric keypad when signs or decimal separator cannot be entered. No hover-only interaction, drag-only functionality or mandatory scan.

### Role-oriented workspaces and common interaction

Overview defaults to the current permitted user's actionable work, with an explicit scope label; managers can select an authorised wider scope, never infer a role or scope from a client preference. Inspectors see assigned due work and resumable inspections; qualified reviewers see ready and blocked submissions; quality managers see failed/indeterminate gates, overdue cases, measures and owner acknowledgements; auditors see permitted evidence/revision histories; administrators see settings and health only if explicitly authorised. A supplier/customer sees only the partner surface. Roles are presentation priorities derived from actual permissions, not extra roles or security authorities. Users may select an authorised view; no hidden grant or duplicated IAM preferences.

All lists use queryQuality, with a labelled search field, visible filter chips, a clear-all action, applied sort, result count where authorised, stable pagination and explicit cutoff when relevant. Filters are co-located with the results; narrower layouts present a labelled expandable filter panel. Tables lead with the identifying subject/title and actionable state, followed by contextual fields and latest timestamp; headers sort only supported fields, row links lead to the detail, separate buttons execute actions. On narrow screens cards display the same authorised essential fields and expandable secondary detail. No arbitrary bulk mutation; selected items may be used for authorised bounded export where supported. Empty state distinguishes confirmed no records from no matching filter, incomplete/unavailable source or insufficient permission. Return to list preserves filter/sort/page context within the authorised scope.

All detail screens show a compact header with identifier, permitted subject, status, active revision, due date if applicable, current allowed next action and contextual Help. Separate domain business outcome, workflow state, evidence eligibility, custody and actual external owner acknowledgement. Provide readable chronology with actor/reference only where disclosed, effective/observed/recorded times, corrections, reasons and source owner. A summary precedes expandable technical detail. Context switching, logout and permission revocation clear protected views, query cursors and local drafts for the old context. No protected data in URLs, titles, telemetry, caches or public bundles. Browser navigation and reload cannot cause duplicate commands.

Every form identifies required fields before input, uses meaningful labels and inline unit or format instructions, preserves entered values after a recoverable rejection, validates locally for immediate guidance but always commits through the canonical operation. Show field-level errors and an accessible focusable summary; preserve focus and announce pending/confirmed/error transitions without repetitive live output. Use confirmation for consequential changes: subject/scope, revision, reason, known effect, outstanding procedure and independent approval, including whether another owner's effect is only requested. Step-up at commit; cancellation returns to the prior task without committing. Disable repetitive activation while a request is pending, retain its stable idempotency key and use getOperation to reconcile uncertainty. No blind retry of uncertain effects. On conflict, show authorised current revision versus submitted intent, retain permitted draft, require explicit reload/reapply rather than overwrite. On stale/revoked evidence, mark dependent eligibility and disable affected action; refresh does not silently re-submit. Display loading, partial, stale, unavailable and denied states distinctly; skeletons must not suggest known records or counts. A user may always leave a blocking state and resume within authorised limits.

Interaction-only controls (tabs, expansion, field focus, input drafts, graph zoom, filters and layout) do not create domain operations or permissions; data retrieval uses queryQuality/getQuality/queryMeasures, and state-changing actions use the exact catalogue below. Store only transient view preferences within the active scope; durable global appearance preferences remain Theme Manager-owned. Do not require a new preference store.

### Screen and action catalogue

All routes below are relative to the host's Quality mount. Each list/detail uses queryQuality/getQuality with quality.view; each additional operation uses its exact §3 permission plus §4 resource, assurance and procedure constraints. Show related links only with applicable current authority; protect underlying calls regardless of visibility. Each screen provides its named help context, translated labels, validation, status and action messages.

| View / route | Composition, content and interaction | Typed operations beyond list/detail | Help context |
|---|---|---|---|
| Overview / | Header with active context and permitted work view; compact actionable metrics (due inspections, awaiting review, reviewed fail/indeterminate, overdue findings/CAPA, first-pass yield and coverage where authorised). Two-column wide layout: priority task queue left, exception/owner acknowledgement panel right; trend strip below. Each metric labels period, count/denominator and cutoff, opens a matching scoped list or measure view. No report permission means no metrics or counts derived to bypass it; queues still work with view. | queryMeasures, getGate | quality.overview |
| Plans /plans and /plans/:id | Searchable plan/profile library with revision, validity, subject and state. Detail uses a header and wizard-like labelled sections: scope and standards; criteria/methods; sampling; competence/instrument/evidence; review and activation. On wide screens criteria table and selected criterion editor sit side by side; narrow screens open the same editor in a dedicated section. | createPlan, revisePlan, reviewPlan, activatePlan, retirePlan, saveProfile, approveProfile, retireProfile | quality.plans |
| Inspections /inspections and /inspections/:id | Queue for assigned/ready/due/blocked work; columns subject, plan, inspector, progress, state, due and latest change. Workstation has identity/eligibility header, sample and criterion navigator, measurement editor and contextual evidence panel; tablet/mobile optimise sequential capture and resume. Separate review and correction views use same record/revision. | requestInspection, assignInspection, startInspection, suspendInspection, recordObservation, attachEvidence, attestEvidence, submitInspection, reviewInspection, closeInspection, cancelInspection, correctInspection, requestRetest, getGate | quality.inspections |
| Findings /findings and /findings/:id | Filter severity, subject, containment and case state; detail header separates technical finding and actual operational/stock restriction. Primary column: scope, impact, immediate containment, proposed disposition, verification and closure; secondary: owner requests, evidence, CAPA links and chronology. Conditional concession form shows quantity, expiry, evidence and non-waivable constraints; owner effect remains unconfirmed until verified receipt. | openFinding, assessFinding, proposeDisposition, reviewDisposition, verifyFinding, closeFinding, reopenFinding, requestOwnerAction, reconcileOwnerAction | quality.findings |
| CAPA /capa and /capa/:id | Queue prioritises due and ineffective cases. Detail follows origin/containment, cause, planned actions, independent approval, implementation, effectiveness and closure. Action table shows responsible party, deadline, status, evidence and external receipt, with permitted action-specific editing. Baseline, target, review window and actual effectiveness are aligned, missing/unknown explicit; show reopened/corrected history, not a falsely complete progress indicator. | createCapa, assessCapa, approveCapa, recordCapaAction, verifyCapa, closeCapa, reopenCapa, queryMeasures (if report permitted) | quality.capa |
| Reviews /reviews and /reviews/:id | Due review queue, approved plan and agenda; present sampled evidence, findings and conclusions in a coherent review sheet, unresolved actions and independent approval separately. | createAuditReview, recordAuditReview, closeAuditReview | quality.reviews |
| Evidence /evidence and /evidence/:id | Filter kind, status, parent and source. Detail separates source report/attachment preview from Quality metadata, digest, issuer, validity, correction history and permitted disclosure. Safe file handling via Media; import wizard previews eligible/invalid rows before atomic commit, shows original row errors and stable operation status; no silent partially imported batch. Disclosure editor previews exact recipient, field allowlist, purpose and expiry; list/revoke current grants. Export preview lists scope, format, field selection, cutoff and limits. | attachEvidence, attestEvidence, importEvidence, grantDisclosure, queryDisclosures, revokeDisclosure, exportQuality, getOperation | quality.evidence |
| Partner /shared/:id | Minimal workspace without admin navigation or global quality measures. Identify permitted inspected item, source/revision, current technical eligibility and any disclosure limitations. Display only authorised issuer evidence and redacted report fields; when entitled, submit report metadata/file against the nominated parent and see its intake status. Expiry/revocation produces a neutral unavailable screen without existence leakage. | getQuality, attachEvidence, exportQuality (independent export authority), getOperation (own authorised intake/export) | quality.partner |
| Measures /measures | Compact view of scope, period, group/measure controls, eligible/missing counts, provenance and refresh; metrics and chart/table pairs with drill to authorised contributing records. Wide screen aligns comparable charts in two columns when readable; narrow stacks with table alternative, never hides data. | queryMeasures, queryQuality, exportQuality, getGate | quality.measures |
| Settings /settings | Sectioned settings form grouped into retention/approval, timing, external testing, offline and operational limits. Show desired/effective revisions, inheritance and stricter qualified limits; preview validation and impact, invoke Configuration-owned change receipt. No secrets or provider configuration bypass. | getSettings, changeSettings, getOperation where applicable | quality.settings |
| Operations /operations | Health summary, degraded feature indicators, due/pending/uncertain operation queue, bounded progress, reconciliation and retry disposition. Retention panel lists authorised records, hold/protection and necessary approvals; explicit confirmation before permitted action. Scope data and diagnostics independently; no cross-tenant queue exposure. | getHealth, getOperation, cancelOperation, reconcileQuality, manageRetention | quality.operations |

Global context and unrelated source actions (for example Inventory release, qualification renewal or workflow approval) use the source owner's authorised component/link; Quality shows qualified status and never duplicates the operation. File evidence uses Media's approved intake/reference/delivery interfaces; optional scan can only populate a candidate subject/sample identifier resolved through the existing scoped query/inspection inputs, never commits or proves identity. No arbitrary external lookup. Source links are hidden or shown unavailable without revealing inaccessible names.

### Plan designer and inspection ergonomics

Plan creator begins with subject/context and uses existing approved source criteria or a locally described subject; selecting a source displays revision and effective scope, never silently updates an approved plan. The criterion editor shows type, label, versioned method, limits or allowable values, units, uncertainty, severity, mandatory status, conversion/rounding, source standards, required competence, instrument and evidence. Validate compatible types, ordered bounds, counts, distinct IDs and mandatory fields before review. Sampling panel shows population definition, mode, sample count, strata/selection rule, acceptance/rejection thresholds, switching/specialist method and expected coverage; explain why missing coverage blocks a pass. Show mandatory reviewer/procedure requirements and binding source restrictions. Provide editable draft preview of the resulting checklist (using the same pinned model and no persisted inspection, fictitious measurements or approval). Display a field-by-field revision comparison with predecessor, including added/removed criteria and affected coverage; no claim that a revised plan changes an existing job. Create/revise/saveProfile save draft; review/approve/activate/retire (including retireProfile) use their distinct operations with authority and effect. Confirmation summarises validity, exact revision and preserved historical inspections. Refusal returns to the permitted draft/review path with reason.

Inspection entry: select a queued job or request a new one with exact subject, plan and due time; scan optional, manual reference entry and confirmation mandatory alternative. Resolve identity through permitted source/Quality references, show pinned plan, subject/gate designation, batch/population, sample selection, inspector competence and instrument eligibility. Do not start or resume without required authority; where checks await evidence, show qualified blocked/provisional state. An assigned job never implies approval authority.

Workstation: on desktop use a compact left sample/criterion list with recorded/remaining/blocked counts, central task panel and right evidence/provenance context; on tablet use main panel and collapsible sample navigator/evidence section; on mobile use one measurement at a time with previous/next and explicit save/skip-to-item navigation, a visible sample and criterion position, and a summary before submission. Permit jumping to any eligible criterion without silently skipping required checks. Progress = durably recorded eligible slots / required slots with provisional/missing shown separately; it is not gate conformity. If sample selection or capacity changes, revalidate instead of discarding observations.

For decimal inputs align lower limit, expected nominal only if an authoritative source provides it, upper limit, unit, actual raw value and uncertainty. Where bounds and value are eligible, show a labelled tolerance strip with exact bounds, value marker and uncertainty interval, overflow indicator for outside values and textual equivalent; show explicit unknown/one-sided limits and no invented nominal. Compare using §2 server-calculated result, not rounded display or client calculation. A client may show syntactic validation and a clearly uncommitted preview of entered values but no pass/fail assertion before the authoritative response. Boolean/categorical criteria use clear mutually exclusive labelled choices, not defaults that imply an observation. Support keyboard tab/enter or explicit save-and-next; never auto-submit on scan or navigation. One active field and generous touch hit areas support gloved/tablet operation; no gesture-only input. Each evidence requirement is a checklist item with source, validity, pending upload/attestation, refusal and next permitted action. Record observation individually using stable keys; response marks saved/provisional/failed distinctly. Suspend/resume preserves the last confirmed slot, pending intent and authorised local draft per §5. Offline controls show persistent offline indicator, pending queue and expiry; reconcile after reconnect and do not permit review or sign-off offline.

Before submit show sample coverage, missing/provisional criteria, evidence and calibration/competence issues, reviewed versus computed status and affected scope; permit the §2 evidence-pending/indeterminate path, never represent incomplete mandatory evidence as success. Submission uses submitInspection and freezes revision. Reviewer view places calculated result and evidence alongside acceptance criteria, qualification, source and procedure evidence; provide explicit approve/refuse/dispute with required reasons, independent reviewer and step-up. No editable technical result field or override by a colour/status control. Sign-off confirmation shows exact revision and technical scope; getGate shows operative eligibility and separately owner request state. For a failed review, show related automatic finding(s) or openFinding where applicable, not an implied physical hold. Retest launches a new linked request; correction withdraws affected operative assertion and shows original/successor history; never edit an immutable result.

### Measure presentation and statistical interpretation

All chart values are derived via the authorised §3 measure/query projection; there is no separate analytics authority or browser-side determination of conformity. Native measure tables are mandatory; add the chart views below where compatible qualified data exists. Each chart shows title/measure, scope, units, period, cutoff, sample/denominator, known/missing/indeterminate coverage, method/version if applicable and source/correction notice. Distinguish failed observation, failed inspection and finding counts. Use theme semantic series, visible legends, line styles/markers and labelled axis scales; no 3D or misleading dual axes, truncated bar baselines, invented points or interpolated missing data. Keyboard-accessible point details or labelled table rows provide exact values and source-qualified drill-down; chart zoom/filter is view-only and reauthorises any new query. Exact values remain in the table and exported source rows. Avoid worker rankings or inferred performance.

| Visual | Qualified dataset and presentation |
|---|---|
| First-pass yield, reviewed outcomes, overdue trend | Time-bucketed §3 measures with separate denominators/unknowns; line/stacked bars with calendar interval and gap for no value; never plot zero for absent measure |
| Pareto | Unique finding counts by severity or attributable criterion, descending count and stable tie order; cumulative proportion of that same eligible population, separate count table and explicit unclassified/unknown category; drill to exact matching authorised findings |
| Tolerance strip / measurement run | Qualified numeric observations for one pinned criterion, compatible unit/method/revision and selected interval; actual value/uncertainty, inclusive specification limits, separate provisional/withdrawn data if authorised but excluded from calculated summaries. Chronological series with source-linked points and explicit gaps |
| Histogram | One comparable qualified numeric cohort, bounded equal-width bins and count per interval; exact endpoints, sample count, missing/provisional count and unit. No inferred normal distribution or conformity from shape |
| Statistical process control | Only where an approved specialist method supplies qualified ordered points, baseline revision, centre/control limits and any method-defined signals; draw control limits distinctly from engineering specification limits. If method/baseline/coverage not qualified, show run data or unavailable chart with reason, not estimated control limits, fabricated signals or a process-capability claim |
| CAPA effectiveness | Baseline/target/actual with same qualified measure, time window, method and coverage; unmet or missing target explicit; no automated closure from chart |

Do not add a separate dashboard persistence layer, generic chart builder or arbitrary formula execution. Charts, tables and summaries retain source authority; drill-down uses exact permitted filters and may return fewer eligible details only with explicit coverage/permission qualification. Export uses exportQuality with independent export permission, native CSV/JSON and optionally qualified PDF projection through Export. PDF is not a legal certificate; show issuer and accreditation limits. All graphics have useful accessible table or descriptive equivalent.

### Help, messages and integration

Each screen exposes contextual Help in the top right (or labelled equivalent in a narrow toolbar) using ADR-0011. Native root help/ contributes stable contexts from the screen catalogue, plus quality.plan-design, quality.sampling, quality.measurement, quality.uncertainty, quality.review, quality.concession, quality.owner-acknowledgement, quality.capa-effectiveness, quality.charts, quality.import-export, quality.offline and quality.recovery. Provide task guidance, definitions, source/authority distinctions, eligibility checks, error recovery and concise examples; essential instructions and field-level help remain available without opening contextual Help. Audience follows authorised operation and field visibility; no hidden example disclosure. Use en-GB and supported locale variants, versioned resource metadata; host composes through designated resource discovery. Developer root CONTRACT.md covers composition, roles, data, operations/endpoints/errors/events/settings, public presentation entry, supported chart/measure types, limits and minimal-host journeys.

Root i18n/ contributes en-GB and supported locales through public resource declarations; quality.screen.<screen>, quality.field.<model-field>, quality.action.<operation>, quality.state.<enum-token>, quality.result.<verdict>, quality.confirm.<operation>, quality.measure.<measure>, quality.chart.<visual>, quality.filter.<field>, quality.guidance.<help-context>, quality.feedback.<loading|empty|partial|stale|pending|denied|conflict|unavailable|unknown|offline|committed|rejected> and exact error keys in §3. Every exposed action, state, field, unit, chart label, filter, accessible name and guidance has an appropriate key, with parameters limited to permitted display label, safe field/code, count integer, decimal/unit, timestamp/zone, safe ID and limit. Use BCP 47, CLDR/ECMA-402 and Clock for qualified instants, locale-aware decimal input with canonical server representation, pluralisation, right-to-left layout, deterministic en-GB fallback and safe host overrides. No raw concatenation or change to machine values. Source evidence stays in original language, optional attributed content translation through Localisation; absence explicit. No compulsory translation service for native resources.

## 7. Acceptance criteria

**QTY-11–12.** Apply the four gates, governing standards and all applicable CDC-01–38. Design acceptance is distinct from implementation and provider acceptance; the following are observable implementation conditions, not execution results.

| Gate | Outcome / requirement reference | Acceptance condition |
|---|---|---|
| G2 | Complete owned behaviours QTY-01–09 | Every §2 transition and §3 operation implemented and documented with models, error mappings, permission checks, events, settings, variants, storage and public resource contributions; no placeholders or private cross-owner imports |
| G2 | Contract/compatibility Q1–Q5 | Reconcile every required function ↔ operation, route ↔ typed operation, protected operation/route/control ↔ permission, GUI action ↔ authorised operation, operation ↔ owner and dependency ↔ consumed interface and justified function; headless equivalence; safe schema validation, idempotency, exact decimals, source provenance and bounded work; compatible evolution and documented migration |
| G3 | Independent native quality QTY-03–04 | Incoming goods or repair without Manufacturing/Reporting/external lab succeeds from plan to qualified review, NCR/CAPA and report; precise pass/fail/indeterminate including uncertainty boundary, sample duplicate/missing, invalid calibration/qualification, corrected/retested historical verdict and expired concession |
| G3 | Quality governance | Independent review, profile effective date, retirement and revision pin, approved plan and quality audit through findings and CAPA; ineffective action reopens, mandatory procedure and non-waivable floor enforced by direct typed/API calls |
| G3 | Security/privacy QTY-08–09 | Cross-tenant and group isolation including lists/counts/search/export, partner consent/grant expiry/revocation, denied unsafe file and replay, separation and step-up, no leakage in error/log/event/metrics; privileged infrastructure access confers no business rights |
| G3 | Reliability | Competing review, repeated command, interruption before/after commit, timeout/unknown reconciliation, delayed duplicate/reordered event and missing audit custody; no false owner commitment or lost evidence; real database scoped roles, restore/erasure/hold replay and performance/capacity limits |
| G3 | Presentation QTY-10 — structure and visual quality | Independently consume from root CONTRACT.md within host budget, elected workspace on derived test host without template edits. Apply Presentation Standard screen checklist and UX-01–12; assess composed pages at 320, 390, 768, 1024, 1440 and 1920 CSS pixels, narrow host containers, tablet portrait/landscape, touch and keyboard, light/dark/high contrast, enlarged text, long locale and RTL; no clipping, inaccessible controls or unintended page overflow; no serious/critical axe findings; manual owner visual and usability acceptance separately recorded |
| G3 | Presentation QTY-10 — task journeys | Demonstrate role-specific authorised queues and all eleven screen families; plan draft through independent approval and revision comparison; native tablet inspection, sample navigation, precise decimal/unit/uncertainty entry, save/resume, missing evidence, independent review, failed/indeterminate verdict, owner acknowledgement, correction/retest, NCR disposition, ineffective CAPA and verified closure; accessible keyboard/manual alternative to scan; no client-only grant, approval, result or external owner effect |
| G3 | Presentation QTY-10 — interaction and data | Every actionable control maps to §3 operation or identified source component, with direct invocation parity; verify focus, confirmation/cancellation, recoverable validation, revision conflict, pending/unknown outcomes, context change, partner expiry/revocation, help and message coverage, and offline draft replay/purge if enabled. Verify equal chart/table values, exact measure inputs/denominators, Pareto, histogram boundaries, tolerance and uncertainty labels, chronological run, unavailable SPC without qualified method, approved SPC control-limit distinction and truthful export/cutoff. Keyboard/screen-reader equivalent for all visualisations; no charts without permission |
| G4 | Cross-owner QTY-02/06–07 | Delegated Manufacturing gate fails/blocks, Quality pass cannot release stock, Inventory separately confirms or refuses hold/release, native Manufacturing checks remain if Quality absent. Revised Product tolerance preserves history; calibration/qualification revocation blocks prospective affected use; external lab pending/unknown never treated as pass |
| G4 | Shared services and operations | Real accepted IAM/Configuration/Clock, Audit, logging and enabled queue, scheduler, Media, Reporting, Search and Integrations bindings; demonstrate scoped source facts, qualified acknowledgement, recovery, real-provider gates, redaction, native capability in optional absence and full host journeys |


## Conformance and substitute implementations

A substitute implements the same QualityService functions, model fields, literal states, errors, permissions and observable outputs, including exact decimal arithmetic, sample coverage and current gate eligibility. It must reproduce revision conflict, replay with changed digest, denied and concealed resources, unknown owner acknowledgement, expired evidence and independent approval; no mock-only public functions or production security bypass. Inject approved test provider bindings through the same composition entry. A deterministic fixture may control time through the Clock binding, never actual production time. In-memory persistence is permitted only in isolated doubles and cannot establish database acceptance. Contract verification checks every operation/route/permission mapping, input and output validation, stable errors, event envelope, settings precedence, isolation, permissions and source-owner effect separately. Review public model and operation schemas against the canonical information definitions; generate machine-readable schema and declarations with the implementation and verify equivalence. See the acceptance gates above. No such tests or builds have yet been executed.
