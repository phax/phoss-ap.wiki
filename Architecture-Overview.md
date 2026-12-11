# Architecture Overview

phoss-ap is an open-source Peppol Access Point built on [phase4](https://github.com/phax/phase4) and Spring Boot.

## Key Components

| Component | Technology | Purpose |
|-----------|-----------|---------|
| AS4 Engine | phase4 | AS4 message sending and receiving |
| Database | PostgreSQL or MySQL | Persistent storage of transaction metadata, file path references, and reporting data |
| API | Spring Boot REST | Inbound API for triggering sends and reporting |
| Document Storage | `IDocumentPayloadManager` | Reading, writing, and deleting document files (filesystem or S3, selected via `storage.mode`) |
| Verification | Pluggable SPI (optional) | Validation of outbound and inbound documents before processing |
| Forwarding | `IDocumentForwarder` (`forwarding.mode`) | Delivering received documents to the Receiver Backend |
| Retry | Customizable Java interfaces | Automatic retry of failed sends and failed forwarding |
| Notifications | Generic Java interface | Alerting on permanent failures |
| Reporting | peppol-reporting | Peppol TSR/EUSR generation |

## Peppol 4-Corner Model Context

```
C1 (Sender) --> C2 (Sender AP) --> C3 (Receiver AP) --> C4 (Receiver)
```

phoss-ap operates exclusively on the **C2-to-C3 boundary**. It does not implement C1 or C4 functionality. The systems that interact with the AP on either side are:

- **Sender Backend**: An internal system within C2 that submits documents to the AP for outbound transmission.
- **Receiver Backend**: An internal system within C3 that receives documents from the AP after inbound reception.

```
[Sender Backend (C2)] --> [phoss-ap (C2)] --AS4--> [Remote AP (C3)]
[Remote AP (C2)] --AS4--> [phoss-ap (C3)] --> [Receiver Backend (C3)]
```

## Sending Input Modes

The AP accepts outbound documents from the Sender Backend via its API in three forms:

1. **Raw business document + metadata**: The AP creates the SBDH envelope. The Sender Backend provides sender ID, receiver ID, document type ID, process ID, and C1 country code as API parameters.
2. **Pre-built SBD**: The Sender Backend provides a complete Standard Business Document (with SBDH). All metadata (including C1 country code) is extracted from the SBDH.
3. **S3 reference + metadata**: The Sender Backend uploads the document to an S3 bucket and calls the AP with a JSON body containing Peppol identifiers and the S3 bucket/key reference. The AP fetches the document from S3 and processes it like a raw document submission. Requires `outbound.s3.enabled=true`.

## Receiving Forwarding Modes

Received documents are forwarded to the Receiver Backend. The forwarding mode is selected at runtime via the `forwarding.mode` configuration property. All implementations are included in a single `phoss-ap-forwarding` module. Valid modes:

1. **HTTP POST (async reporting)**: Document is POSTed to the Receiver Backend. The Receiver Backend calls the reporting API asynchronously later.
2. **HTTP POST (sync reporting)**: Document is POSTed to the Receiver Backend. The Receiver Backend responds synchronously with the C4 country code, and the AP triggers reporting immediately.
3. **S3 + link forwarding**: Document is stored in S3, and a link/reference is forwarded to the Receiver Backend. Reporting is asynchronous.
4. **SFTP**: Document is uploaded via SFTP. Reporting is asynchronous.
5. **Filesystem**: Document is written to a local directory. Reporting is asynchronous.

## Receiver Verification

Before processing an inbound document, the AP verifies that it actually services the addressed receiver participant for the given document type and process. This check is implemented via a pluggable SPI (`IReceiverCheck` or similar) defined in phoss-ap-api.

Possible implementations include:
- Querying the AP's own SMP registration
- Checking a local configuration or database

If the receiver is not serviced, the AP returns an AS4 error with code `EBMS:0004` / `PEPPOL:NOT_SERVICED` to the sending AP (C2). No database entry is created for rejected messages.

This check occurs **before** database storage and document verification, ensuring that unserviced messages are rejected as early as possible with the correct Peppol-defined error code.

## Document Verification

Both outbound and inbound documents can optionally be verified before further processing. Verification is implemented via two SPIs in `phoss-ap-api`: `IOutboundDocumentVerifierSPI` and `IInboundDocumentVerifierSPI`.

- **Outbound**: After storing the document to disk, the verification plugin is invoked **before** the outbound transaction is created and before AS4 sending. **Since v0.12.0**, `IOutboundDocumentVerifierSPI.verifyOutboundDocument` returns a `VerificationOutcome` (was `ESuccess`), so the individual `VerificationIssue`s are reported back to the submitter instead of being discarded. If verification fails, **no outbound transaction is created** — the document is never sent, so there is nothing to track or retry — a notification is triggered and the submit endpoint answers with the issues as JSON. Outbound verification has no fail mode: a verifier that cannot make a verdict stays fail-closed, but the response states which of the two happened.
- **Inbound**: After storing the received document to disk and recording its path in the database, the verification plugin is invoked before forwarding to the Receiver Backend. **Since v0.10.0**, `IInboundDocumentVerifierSPI.verifyInboundDocument` returns a verification outcome rather than `ESuccess`; a rejection carries the individual findings, which are propagated into the outbound MLS line responses. If verification fails, the transaction is marked as `rejected`, a notification is triggered, an MLS response with code RE (Rejection) is sent back to C2, and no forwarding attempt is made. See [[Message Level Status#verifier-driven-issue-mapping-since-v0100|Message Level Status — verifier-driven issue mapping]] for the issue-mapping details.

The verification step is optional — if no plugin is configured, processing continues without verification. Multiple verification plugins can be chained; the first rejecting inbound verifier wins (fail-fast).

**Since v0.12.0**, `verifyInboundDocument` returns a `VerificationOutcome` (`passed` / `rejected` / `serviceUnavailable`) instead of a `@Nullable MlsOutcome`, so an inbound verifier can report that its backend service is **unavailable** without pretending to reject the document. That is not a verdict about the document: the remaining verifiers are still evaluated (a real rejection wins over an unavailability), and the configured `verification.verifier-fail-mode` (`closed` / `open` / `deferred`) decides whether the document is rejected, forwarded unverified, or parked in the new status `verification_deferred` for a later re-verification. See [[Receiving Process]] for the full flow.

### Built-in Validation Service Integration

The `phoss-ap-validation` module provides a built-in verification implementation that calls the "phorm Validation Service". It uses the `/api/dd_and_validate/` endpoint which auto-detects the document type and validates it against the appropriate Peppol BIS rules. **Since v0.13.1** the call itself is made with the `phorm-client` library, which also converts the response into a phive `ValidationResultList`; before that the module did the HTTP and JSON handling itself. `PhiveToVerificationMapper` maps that `ValidationResultList` to transport-neutral `VerificationIssue`s, in both directions. The MLS projection happens only when an MLS response is actually built (`MlsOutcomeIssue.fromVerificationIssue`), so a validation service never needs to know what an MLS is.

**Since v0.12.0** a document with a non-XML payload — a French Factur-X PDF is the typical case — is sent to the `/api/hybrid_validate` endpoint instead. `/api/dd_and_validate/` cannot handle such a document at all: its document type detection needs XML and answers with an HTTP 400 for a `BinaryContent` business message, which the AP could only report as "verifier unavailable". The hybrid endpoint validates the PDF carrier (PDF/A-3 conformance and the `BR-HYBRID-*` rules) and the invoice XML embedded in it, and returns both layers in the very same phive `ValidationResultList`, so nothing downstream changes.

The endpoint is chosen per document, without any configuration:

| Stored document | Document type ID | Endpoint |
|---|---|---|
| Anything | XML syntax specific ID | `/api/dd_and_validate/` |
| Bare PDF (outbound payload-only submission) | non-XML syntax specific ID | `/api/hybrid_validate` |
| SBD with a `BinaryContent` business message of MIME type `application/pdf` (inbound, and outbound prebuilt SBD) | non-XML syntax specific ID | `/api/hybrid_validate` |
| Anything else | non-XML syntax specific ID | `/api/dd_and_validate/` (with a warning) |

The PDF is taken from `PeppolSBDHData.getBusinessMessageAsBinaryContent ()` and sent as the raw request body. If the SBDH carries a syntactically valid C1 country code, it is passed on as the `country` query parameter, which is what activates the country specific `BR-HYBRID-DE-*` / `BR-HYBRID-FR-*` rules in phorm. An outbound payload-only PDF has no SBDH yet — the envelope is only created by phase4 during the AS4 transmission — so no country is sent in that case and phorm falls back to its default.

This implementation is shared for both inbound and outbound verification — both SPI interfaces are implemented by the same class (`PhormDocumentVerifier`).

**Since v0.13.1** all verifications share one `PhormClient`, held by `PhormClientHolder`, so the HTTP connection pool towards phorm is reused instead of being created and closed per document. It is rebuilt when `verification.phorm.url` or `verification.phorm.token` changes, and since v0.15.0 also when the configuration object is replaced. Since v0.15.0 its HTTP client settings are read from the ph-httpclient configuration keys with the prefix `verification.phorm.` (e.g. `verification.phorm.http.timeout.response`), with phorm specific timeout defaults of `5s` (connect) and `2m` (response). The verification of inbound documents uses a separate client with the response timeout `verification.phorm.inbound.http.timeout.response` (default `45s`), because it runs before the AS4 receipt is returned. Because the verifier SPIs carry no lifecycle of their own, a verifier may implement `AutoCloseable` to release such a resource — `APCoreMetaManager.shutdown ()` closes every loaded verifier that does.

## Duplicate Detection

Duplicate detection operates on two independent levels:

1. **AS4 Message ID**: Detects retransmission of the exact same AS4 message.
2. **SBDH Instance Identifier**: Detects the same Peppol business envelope sent again (potentially with a different AS4 Message ID).

Each level is tracked independently in the database. The behavior on detection is configurable:
- **Reject**: Duplicate messages are rejected at the AS4 level.
- **Store and flag**: Duplicates are stored in the DB but flagged per level.

AS4 Message ID duplicate detection is backed by the `as4_duplicate_item` table (phase4's `IAS4DuplicateManager` JDBC implementation). This means duplicate state survives restarts and is shared across multiple AP instances pointing at the same database. Retention is governed by `phase4.incoming.duplicate.disposal.minutes`, enforced by phase4's built-in cleanup job.

SBDH Instance Identifier duplicate detection is backed by claims of the type `inbound-sbdh` in the `ap_claim` table (since v0.15.0, see [Claim](Database-Design-Notes#claim) and [#147](https://github.com/phax/phoss-ap/issues/147)). Before v0.15.0 it only checked the existing inbound transactions, so the same document received by two instances at the same time was stored twice even in `reject` mode.

- Right after the AS4 level check, the receiving instance claims the SBDH Instance Identifier with a lease of 10 minutes. Only one of several concurrent receivers wins the claim; the others treat the document as a duplicate.
- The claim is marked `done` as soon as the inbound transaction is created - before the verification and the forwarding. A later document with the same SBDH Instance Identifier finds the `done` claim and is a duplicate.
- If the document is not stored (e.g. rejected by a check, or the storage failed), the claim is marked `failed`, so that C2 can send the document again. If the instance stops while receiving, the lease ends and the document can be received again.
- The existing inbound transactions are still checked as well, for documents received before v0.15.0 and after their claims were deleted.
- The claims are deleted after `duplicate.detection.sbdh.retention` (default `90d`) by the claim cleanup scheduler, which runs hourly on every instance and cannot be configured. Within that time an SBDH Instance Identifier is recognised even if its transaction was already archived or cleaned up.

## Peppol Message Level Status (MLS)

MLS is an asynchronous response mechanism defined by Peppol that allows the receiving AP (C3) to inform the sending AP (C2) about the processing outcome of a received document.

### MLS Response Codes

| Code | Meaning | When sent |
|------|---------|-----------|
| RE | Rejection | Document failed verification (status reason `SV`, `BV` and/or `BW` per issue) or permanent forwarding failure to C4 (status reason `FD`) |
| AP | Approved | Successful delivery with confirmation — used when forwarding mode is HTTP (`http_post_sync`, `http_post_async`) |
| AB | Accepted Blind | Document forwarded without delivery confirmation — used when forwarding mode is SFTP or S3 |

### MLS Flow

1. C2 sends a business document to C3 via AS4.
2. C3 receives the document, forwards it to the Receiver Backend, and determines the outcome.
3. C3 generates an MLS response and sends it back to C2 as a separate AS4 message.
4. C2 receives the MLS and correlates it with the original outbound transaction via the SBDH Instance Identifier.

MLS messages are themselves regular Peppol documents sent via AS4, so they reuse the existing outbound transaction infrastructure (including retry logic).

### MLS Configuration

- **MLS_TO**: An alternative Peppol participant ID where C3 should send the MLS response. Configurable **per outbound transaction** (set by the Sender Backend via the API). Useful when C2 operates multiple access points.
- **MLS_TYPE**: Controls when MLS is sent — `FAILURE_ONLY` (only on rejection) or `ALWAYS_SEND` (for all outcomes). For inbound documents the value of the received SBDH applies (`FAILURE_ONLY` if missing or invalid) and is captured per inbound transaction at reception time. The configured `mls.type` is only used for outbound documents.

### MLS and the AP

- **As C2 (sending)**: The AP receives MLS responses asynchronously via AS4, correlates them with outbound transactions, and updates the MLS status.
- **As C3 (receiving)**: After determining the forwarding outcome, the AP generates and sends an MLS response back to C2. The MLS sending is tracked as an `outbound_transaction` with `transaction_type = mls_response`.

### MLS Timing and SLA Measurement

The Peppol Network Policy defines three MLS milestones based on AS4 `MessageInfo/Timestamp` values (all UTC):

| Milestone | Definition | Where captured |
|-----------|------------|----------------|
| M1 | AS4 Timestamp when the original business document transmission is initiated at C2 | `outbound_sending_attempt.as4_timestamp` (outbound) or `inbound_transaction.as4_timestamp` (inbound) |
| M2 | AS4 Timestamp when the MLS message transmission is initiated at C3 | `outbound_sending_attempt.as4_timestamp` on the MLS response's sending attempt |
| M3 | Date/time when the MLS message is received at C2 | `outbound_transaction.mls_received_dt` |

**Service Level Requirements** (per Peppol Network Policy, monthly measurement, for payloads < 10 MB):

| SLR | Constraint | Measurement |
|-----|------------|-------------|
| SLR MLS-1 (Latest MLS Sending) | 99.5% of MLS messages: M2 - M1 <= 20 minutes | `inbound_transaction.as4_timestamp` (M1) vs MLS `outbound_sending_attempt.as4_timestamp` (M2) |
| SLR MLS-2 (Latest MLS Reception) | 99.5% of MLS messages: M3 - M1 <= 25 minutes | `inbound_transaction.as4_timestamp` (M1) vs `outbound_transaction.mls_received_dt` (M3) |

## Multi-Instance Deployment

phoss-ap supports running multiple instances against the same database (PostgreSQL or MySQL) for high availability and horizontal scaling.

### Work Distribution across Instances

All DB-based schedulers run on every instance, without leader election. The `SELECT` that picks up the candidates of a scheduler cycle runs as a statement of its own and holds no row lock while the candidates are processed, so several instances may get the same candidate. Therefore each transaction is claimed atomically right before it is processed, and only the instance whose claim succeeds processes it (since v0.14.0, see [#113](https://github.com/phax/phoss-ap/issues/113)):

- **Retry scheduler** (outbound sending and inbound forwarding): `IOutboundTransactionManager.claimForRetry` runs `UPDATE ... SET status = 'sending' WHERE id = ? AND status = 'failed' AND next_retry_dt <= ?` - the parameter being the current date time of the AP (it was the SQL function `NOW()` before v0.15.0); `IInboundTransactionManager.claimForRetry` does the same from `forward_failed` to `forwarding`. A transaction whose claim fails is skipped. The `next_retry_dt` condition keeps an instance that is still working through an older batch from retrying a transaction that another instance has retried - and that failed again - in the meantime.
- **Deferred verification**: there is no in-flight status for a re-verification, so `claimForVerificationRetry` moves `next_retry_dt` to now + `verification.deferred.retry-interval` and leaves the status unchanged (a lease). If the claiming instance dies, another instance picks the document up once the lease has ended. The lease must therefore be longer than a re-verification takes.
- **MLS watchdog**: `claimMlsResponseCode` lets only one instance record the fallback response code.
- **Archival scheduler**: the archival transaction first locks the live row with `SELECT ... FOR UPDATE SKIP LOCKED` (supported by PostgreSQL and MySQL 8.0+) and only then copies it to the archive table and deletes it. The lock is only taken if the row still fulfils the criteria of the candidate selection, because it may have changed since - e.g. by a replay, or by a released MLS claim. A row that is already archived, no longer eligible, or locked by the archival of another instance, is skipped without waiting - `archiveOutboundTransaction` / `archiveInboundTransaction` return `FAILURE` and the transaction is not counted as archived.
- **Duplicate detection**: On the AS4 level, the primary key of `as4_duplicate_item` lets only one instance register an AS4 Message ID. On the SBDH level, the claim of the SBDH Instance Identifier in `ap_claim` lets only one instance store a document (since v0.15.0, see [Duplicate Detection](Architecture-Overview#duplicate-detection)). The transaction tables themselves have no unique constraints on these columns, because `store_and_flag` stores duplicates.
- **MLS correlation**: DB-based lookup by SBDH Instance Identifier. No instance-affinity required.

#### Running the Schedulers on a Single Instance

As an alternative, the archival and the cleanup scheduler can be enabled on one instance only: `archival.scheduler.enabled` and `cleanup.scheduler.enabled`. `startup.recovery.enabled` must stay `false` on all instances of a multi-instance deployment, see [Stale Transaction Recovery](Architecture-Overview#stale-transaction-recovery). This is a static configuration, not a leader election - while that instance is down, nothing is archived or cleaned up. The atomic claims stay in place nevertheless, because the manual operations endpoints (e.g. `replay` and `reverify-and-forward`) run on whichever instance receives the request.

The **retry scheduler always runs on every instance and deliberately cannot be disabled.** Besides the outbound and inbound retries, it runs the stale transaction recovery, the receive recovery, the re-verification of deferred documents and the MLS watchdog. Without it, nothing would recover the interrupted transactions of an instance, and a document stuck in `received` could not be finished at all - not even via the replay endpoint. A switch would only allow a setup without failover that puts MLS-1 of the Peppol Network Policy at risk, while the atomic claims already make it safe to run everywhere. Do not add such a switch.

### Reporting Submission (since v0.15.0)

Peppol reporting (TSR/EUSR) submission must happen exactly once per reporting period. Since v0.15.0 the scheduled run stays enabled on all instances, and the instances coordinate via a claim in the `ap_claim` table (see [Claim](Database-Design-Notes#claim) and [#146](https://github.com/phax/phoss-ap/issues/146)):

- All instances trigger at the configured time and try to claim the reporting period (claim type `peppol-reporting`, claim key e.g. `2026-11`). The primary key of the claim lets only one of them succeed. The others log that the reports are currently sent by another run and do nothing.
- The winner reads the reporting items once, creates, validates, stores and sends both the TSR and the EUSR, and marks the claim `done` - or `failed`, if one of the two reports could not be created or sent.
- A `failed` claim is not retried automatically - the notification handlers are invoked as before. Use the [do-peppol-reporting API](API-Specification#get--create-validate-store-and-send-reports) to send the reports of the period again; it uses the same claim. The claim covers both reports, so a TSR that was sent successfully before the EUSR failed is sent a second time.
- If the instance stops during the run, its claim stays `claimed`. Once `peppol.reporting.claim.lease` (default `1h`) has ended, another run may take it over.
- The host name of the instance is logged when it takes over a claim; the other claim outcomes are logged at debug level.

**`peppol.reporting.schedule.enabled`** can still disable the scheduled run on an instance. Before v0.15.0 it had to be `true` on exactly one instance and `false` on all others.

### Circuit Breaker (Per-Instance, In-Memory)

The per-C3 circuit breaker is held in-memory per instance. Each instance independently tracks the health of C3 endpoints it communicates with. This is acceptable — each instance protects itself, and a restart clears all breaker state (which acts as a natural recovery).

### Notifications

Notifications are triggered by the instance that performs the action (e.g., the instance that exhausts retries triggers the permanent failure notification). Since the atomic claim (see above) ensures that only one instance handles a given transaction, duplicate notifications do not occur.

## Archival

Transactions that are fully completed successfully are moved from the primary DB tables to backup/archive tables to prevent table bloat. The archive rows reference the same document files on disk via `document_path`. Since 0.15.0 failed transactions (`rejected`, `permanently_failed`) are archived as well, once an operator closed them via the close API or once `archival.failed.delay` (default 30 days) has passed - see [Archival Policy](Database-Design-Notes#archival-policy). Archived documents are removed by the optional cleanup scheduler.

## Graceful Shutdown

The AP uses Spring Boot's built-in graceful shutdown (`server.shutdown=graceful`) combined with Spring `SmartLifecycle` for phased, orderly termination.

### Shutdown Phases

Shutdown proceeds in three phases:

1. **Stop schedulers** — The retry scheduler (outbound + inbound), archival scheduler, and reporting submission (if leader) are stopped. No new work is picked up from the database. Any work items not yet claimed remain in the DB with their `next_retry_dt` intact and will be picked up after restart (or by another instance).

2. **Stop accepting new requests** — Spring Boot's graceful shutdown stops the servlet container from accepting new HTTP connections. This covers both the REST API (new outbound submissions, reporting calls) and the phase4 AS4 servlet (new inbound AS4 messages). Requests already being processed continue to completion.

3. **Await in-flight operations** — The bounded `ExecutorService` thread pools used for outbound AS4 sending and inbound forwarding are shut down via `shutdown()` + `awaitTermination(timeout)`. This gives in-flight operations time to complete within the configured timeout (`shutdown.timeout.ms`). If the timeout expires, `shutdownNow()` interrupts remaining tasks.

### Stale Transaction Recovery

If a shutdown is not clean (e.g., process kill, timeout exceeded, crash), some transactions may be left in transient states that no instance is actively processing: outbound `pending` or `sending`, inbound `forwarding`. No row lock is held while a transaction is processed, so the database cannot tell such a stale row from one that another, still running instance is processing right now.

**Recovery in the retry scheduler (since v0.14.0, see [#123](https://github.com/phax/phoss-ap/issues/123)).** At the start of every retry scheduler cycle, all outbound transactions in `pending` or `sending` and all inbound transactions in `forwarding` are marked as `recovering`, with `next_retry_dt = NOW() + recovery.grace-period.in-flight` (default `30m`):

- A transaction that is still being processed leaves `recovering` again with its next regular status update (e.g. `sent`, `failed`, `forwarded`), because these updates do not depend on the previous status. Nothing is sent twice.
- A transaction that was left behind stays in `recovering`. Once `next_retry_dt` is reached, the retry scheduler claims it (`recovering` → `sending` / `forwarding`) exactly like a failed one, and sends or forwards it again.
- A transaction that is already `recovering` is not marked again, so its grace period is neither extended nor shortened.

This needs neither an instance identity nor a leader, and it also recovers the transactions of an instance that never comes back. The grace period must be longer than the longest possible AS4 sending or forwarding - a transaction that is still being processed when its grace period ends is sent or forwarded a second time. It also delays the recovery after a crash: an MLS that was stuck in `sending` is sent at the earliest after the grace period, which may be too late for MLS-1 of the Peppol Network Policy.

**Received inbound transactions (since v0.14.0, see [#125](https://github.com/phax/phoss-ap/issues/125)).** The complete inbound processing - verification, MLS correlation, forwarding and the positive MLS - runs inside the AS4 request, before the AS4 Receipt is returned to C2. A transaction that is still `received` was therefore neither forwarded to C4, nor answered with an MLS or a Receipt. A resend from C2 does not help: phase4 registers the AS4 Message ID before the document is processed, and phoss-ap rejects a resend with the same SBDH Instance Identifier, so with the default duplicate detection the document would never be processed. phoss-ap therefore resumes it itself:

- In every retry scheduler cycle, all inbound transactions in `received` are marked as `receive_recovering`, with `next_retry_dt = NOW() + recovery.grace-period.received` (default `10m` - shorter than the in-flight grace period, because MLS-1 is measured from the reception). As above, a transaction that is still being processed leaves that status again with its next regular status update.
- Once it is due, the retry scheduler claims it back to `received` - so it is marked again if this instance stops as well - and resumes it exactly like a deferred verification: the document is verified again, an MLS is correlated, the document is forwarded and the positive MLS is sent.
- An inbound MLS that had already been correlated before the instance stopped is correlated again: its own earlier correlation is recognised, the link to the outbound transaction is completed and `onInboundMLSCorrelated` is fired again, because it is unknown whether it was fired before (at-least-once).
- **Accepted risk:** the verifiers run a second time and fire their callbacks again. If a verifier comes to a different verdict than in a first run that completed before the instance stopped, the second verdict counts.
- C2 may meanwhile have resent the document and received a duplicate error, although phoss-ap delivers it after the recovery. The positive MLS tells C2 the final outcome.

**Immediate recovery at startup (single instance only).** With `startup.recovery.enabled=true`, the AP additionally resets all outbound `pending`, `sending` and `recovering` transactions to `failed`, all inbound `forwarding` and `recovering` transactions to `forward_failed`, and all inbound `received` and `receive_recovering` transactions to `receive_recovering`, each with `next_retry_dt = NOW()`, once at boot before the schedulers are started. This avoids waiting for the grace period, but it is only safe if no other instance uses the same database - otherwise it resets the in-flight transactions of the other instances. Therefore the default is `false` since v0.14.0.

### Configuration

| Property | Description | Default |
|----------|-------------|---------|
| `server.shutdown` | Spring Boot shutdown mode. Set to `graceful`. | `immediate` |
| `spring.lifecycle.timeout-per-shutdown-phase` | Spring Boot timeout for the servlet container drain phase. | `30s` |
| `shutdown.timeout.ms` | Maximum time in milliseconds to wait for in-flight sending/forwarding operations to complete. | `30000` |

## Forwarding Payload

The AP forwards the complete **SBD** (Standard Business Document = SBDH + business document) to the Receiver Backend. The Receiver Backend is responsible for parsing the SBDH and extracting the business document if needed.

## Notifications

A generic Java interface is provided for failure notifications. Concrete implementations are deployment-specific (e.g., email, Slack, monitoring system webhook). Notification triggers include:
- Outbound document verification rejection
- Inbound document verification rejection
- Permanent sending failure (max retries exhausted)
- Permanent forwarding failure on the receiving side
