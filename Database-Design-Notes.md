# Database Design Notes

## Overview

PostgreSQL and MySQL are the supported database backends. Both outbound and inbound use a parent/child table design: the parent table holds the document and its metadata, while the child table records each individual attempt (sending or forwarding).

MySQL requires version 8.0 or later (for `FOR UPDATE SKIP LOCKED` support).

## Table Strategy

| Table | Purpose |
|-------|---------|
| `outbound_transaction` | The outbound document and its metadata (one row per document — both business documents and MLS responses) |
| `outbound_sending_attempt` | Each AS4 sending attempt for an outbound transaction (one row per try) |
| `outbound_transaction_archive` | Successfully completed outbound transactions |
| `outbound_sending_attempt_archive` | Sending attempts belonging to archived outbound transactions |
| `inbound_transaction` | Active inbound transactions — the received document and its metadata |
| `inbound_forwarding_attempt` | Each forwarding attempt for an inbound transaction (one row per try) |
| `inbound_transaction_archive` | Successfully completed inbound transactions |
| `inbound_forwarding_attempt_archive` | Forwarding attempts belonging to archived inbound transactions |
| `as4_duplicate_item` | Persistent record of incoming AS4 message IDs for duplicate detection (see [AS4 Duplicate Item](#as4-duplicate-item)) |
| `ap_claim` | Claims of work that must be done only once across all instances: the Peppol Reporting of a period and the SBDH duplicate detection (since 0.15.0, see [Claim](#claim)) |

## Archival Policy

Transactions are moved to the archive tables when they are **fully completed successfully**, or when they **failed and were handled** (since 0.15.0):

- **Outbound (business document)**: The transaction row and all its sending attempt rows are moved after successful AS4 sending AND outbound reporting record created AND (MLS response received OR sent longer than `mls.reception.timeout` plus 1 hour ago). The hold exists since 0.15.0: before, a sent document could be archived before its MLS arrived, so the late MLS could not be correlated (`onInboundMLSCorrelationError`). If the missing MLS check is disabled (`mls.reception.timeout=0s`), the default of `25m` is used for the hold.
- **Outbound (MLS response)**: The transaction row and its sending attempt rows are moved after successful AS4 sending.
- **Inbound**: The transaction row and all its forwarding attempt rows are moved after successful forwarding to Receiver Backend AND reporting record created AND MLS response sent (if applicable).

- **Failed (since 0.15.0)**: Transactions in status `rejected` or `permanently_failed` are moved once an operator closed them via the close API (`closed_dt` is set), or once `archival.failed.delay` (default 30 days) has passed since they failed (`completed_dt`). They never create a Peppol Reporting record, so their `reporting_status` stays `pending` and is not part of the condition.

Before 0.15.0 permanently failed and rejected transactions remained in the primary tables for good. An inbound transaction can only be replayed while it is in the primary tables, so a failed inbound transaction that may still need a replay should not be closed.

## Outbound Transaction Fields (one row per document)

The `outbound_transaction` table stores both regular business documents and MLS responses. The `transaction_type` column distinguishes them.

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| id | PK | no | Internal primary key |
| transaction_type | text | no | Type of outbound transaction: `business_document` or `mls_response` |
| sender_id | text | no | Peppol Participant ID of the sender |
| receiver_id | text | no | Peppol Participant ID of the receiver |
| doc_type_id | text | no | Peppol Document Type Identifier |
| process_id | text | no | Peppol Process Identifier |
| sbdh_instance_id | text | no | Peppol SBDH Instance Identifier |
| source_type | text | no | How the document was submitted: payload_only (AP creates SBDH) or prebuilt_sbd (SBDH already present) |
| document_path | text | no | Path to the document file — filesystem path or `s3://bucket/key` URI depending on `storage.mode` |
| document_size | bigint | no | Size of the document in bytes |
| document_hash | char(64) | no | SHA-256 hash of the document payload for integrity verification |
| c1_country_code | char(2) | no | Country of the sender (C1) |
| sbdh_standard | text | yes | SBDH Standard override for non-XML payloads (e.g. `urn:peppol:doctype:pdf+xml`). Null if auto-derived. |
| sbdh_type_version | text | yes | SBDH TypeVersion override (e.g. `0`). Null if auto-derived. |
| sbdh_type | text | yes | SBDH Type override (e.g. `factur-x`). Null if auto-derived. |
| payload_mime_type | text | yes | MIME type for binary payloads (e.g. `application/pdf`). Null for XML payloads. When set, the payload is wrapped in `<BinaryContent>`. |
| status | text | no | pending, rejected, sending, sent, failed, permanently_failed |
| attempt_count | int | no | Total number of sending attempts so far (default 0) |
| created_dt | timestamptz | no | When the transaction was initially created |
| completed_dt | timestamptz | yes | When the transaction reached its final state - successfully, or since 0.15.0 also by failing (`rejected`, `permanently_failed`) |
| reporting_status | text | no | Whether outbound reporting has been triggered (pending, reported, excluded) |
| next_retry_dt | timestamptz | yes | Planned date/time of the next sending retry (set when status is `failed`, cleared on success or permanent failure) |
| error_details | text | yes | Summary error from the permanently failed attempt |
| mls_to | text | yes | MLS_TO override — alternative Peppol participant ID to receive MLS response (only for business_document) |
| mls_status | text | yes | Status of MLS response reception: pending, received_ap, received_ab, received_re, not_applicable (only for business_document) |
| mls_received_dt | timestamptz | yes | When the MLS response was received (only for business_document) |
| mls_id | text | yes | The MLS message's own ID (cbc:ID) from the received MLS (only for business_document) |
| mls_inbound_transaction_id | FK | yes | References the `inbound_transaction.id` that triggered this MLS response (only for mls_response) |
| custom1 | varchar(255) | yes | Optional free-text custom field supplied at submission. Null if not set. Since 0.11.0 ([#64](https://github.com/phax/phoss-ap/issues/64)). |
| custom2 | varchar(255) | yes | Optional free-text custom field supplied at submission. Null if not set. Since 0.11.0 ([#64](https://github.com/phax/phoss-ap/issues/64)). |
| custom3 | varchar(255) | yes | Optional free-text custom field supplied at submission. Null if not set. Since 0.11.0 ([#64](https://github.com/phax/phoss-ap/issues/64)). |
| mls_type | text | yes | `MLS_TYPE` of this transaction (`FAILURE_ONLY` or `ALWAYS_SEND`). Null means the configured `mls.type` applies at sending time. For a pre-built SBD it is the `MLS_TYPE` of its SBDH, stored for information only. Since 0.15.0 ([#134](https://github.com/phax/phoss-ap/issues/134)). |
| requested_as4_message_id | text | yes | AS4 message ID requested by the submitter, only used for the first sending attempt. Null if a random one is used. Indexed, like `outbound_transaction_archive.requested_as4_message_id` and `outbound_sending_attempt_archive.as4_message_id`, for the uniqueness check at submission. Since 0.15.0. |
| closed_dt | timestamptz | yes | When an operator closed this failed transaction as handled. A closed transaction is archived with the next archival run. `NULL` if not closed. Since 0.15.0. |
| closed_note | text | yes | Optional note provided when closing. Since 0.15.0. |

## Outbound Sending Attempt Fields (one row per sending try)

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| id | PK | no | Internal primary key |
| outbound_transaction_id | FK | no | References `outbound_transaction.id` |
| as4_message_id | text | no | AS4 Message ID used for this specific attempt |
| as4_timestamp | timestamptz | no | AS4 `MessageInfo/Timestamp` from this attempt's AS4 message (UTC). For business documents this is MLS Milestone M1; for MLS responses this is MLS Milestone M2. |
| receipt_message_id | text | yes | AS4 Message ID from the synchronous receipt |
| http_status_code | int | yes | HTTP status code from the AS4 response |
| attempt_dt | timestamptz | no | Date and time of this sending attempt |
| attempt_status | text | no | Outcome of this attempt (success, failed) |
| error_details | text | yes | Error message or reason for failure |
| sending_report | text | yes | Phase4 Peppol sending report as JSON (contains full details of the AS4 exchange including lookup results, timing, and the AS4 receipt) |

## Inbound Transaction Fields (one row per received document)

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| id | PK | no | Internal primary key |
| incoming_id | text | no | Unique Incoming ID from phase4 |
| c2_seat_id | text | no | Peppol Seat ID of the sending AP (C2) |
| c3_seat_id | text | no | Peppol Seat ID of the receiving AP (C3, i.e., this AP) |
| signing_cert_cn | text | no | Subject CN of the signing certificate from the AS4 message |
| sender_id | text | no | Peppol Participant ID of the sender |
| receiver_id | text | no | Peppol Participant ID of the receiver |
| doc_type_id | text | no | Peppol Document Type Identifier |
| process_id | text | no | Peppol Process Identifier |
| document_path | text | no | Path to the document file — filesystem path or `s3://bucket/key` URI depending on `storage.mode` |
| document_size | bigint | no | Size of the received SBD in bytes |
| document_hash | char(64) | no | SHA-256 hash of the received SBD payload for integrity verification |
| as4_message_id | text | no | AS4 Message ID from the inbound message |
| as4_timestamp | timestamptz | no | AS4 `MessageInfo/Timestamp` from the incoming AS4 message (UTC). For business documents this is MLS Milestone M1 (from C2); for MLS messages this is MLS Milestone M2 (from C3). |
| sbdh_instance_id | text | no | Peppol SBDH Instance Identifier |
| c1_country_code | char(2) | yes | Country of the original sender (C1), set via reporting |
| c4_country_code | char(2) | yes | Country of the final receiver (C4), set via reporting |
| is_duplicate_as4 | boolean | no | Duplicate detected on AS4 Message ID level (default false) |
| is_duplicate_sbdh | boolean | no | Duplicate detected on SBDH Instance Identifier level (default false) |
| status | text | no | received, rejected, verification_deferred, forwarding, forwarded, forward_failed, permanently_failed, not_forwarded (since v0.14.0) |
| attempt_count | int | no | Total number of **forwarding** attempts so far (default 0). Deliberately not touched by a deferred verification |
| received_dt | timestamptz | no | When the message was received via AS4 |
| completed_dt | timestamptz | yes | When the transaction reached its final state - successfully, or since 0.15.0 also by failing (`rejected`, `permanently_failed`) |
| reporting_status | text | no | Whether reporting record has been created (pending, reported, excluded) |
| next_retry_dt | timestamptz | yes | Planned date/time of the next forwarding retry (status `forward_failed`) or of the next re-verification (status `verification_deferred`), cleared on success or permanent failure |
| error_details | text | yes | Summary error from the last failed forwarding attempt, or the reason of a deferred verification (`VERIFIER_UNAVAILABLE [...]`) or of a verification rejection (`VERIFICATION_REJECTED [...]`) |
| mls_to | text | yes | MLS_TO target participant ID extracted from SBDH extension |
| mls_type | text | no | MLS type of the received SBDH (FAILURE_ONLY if missing or invalid): FAILURE_ONLY or ALWAYS_SEND |
| mls_response_code | text | yes | MLS response code to be sent or already sent: RE, AP, AB |
| mls_outbound_transaction_id | FK | yes | References the `outbound_transaction.id` that represents the MLS response sending |
| verification_result | text | yes | Verdict of the inbound document verification: `passed`, `rejected` or `unverified`; `NULL` if not verified (yet). Independent of `status`, so it survives the forwarding state machine and is **not** cleared on completion (since v0.12.0) |
| verification_details | text | yes | The findings of the verification as a JSON array of `VerificationIssue` objects. `NULL` if the verifier provided none; on a passed verification the findings are warnings (since v0.12.0) |
| mls_correlated_outbound_transaction_id | FK | yes | Only for a received MLS: references the `outbound_transaction.id` of the business document the MLS was correlated with. `NULL` if not an MLS or not correlated (since v0.14.0) |
| closed_dt | timestamptz | yes | When an operator closed this failed transaction as handled. A closed transaction is archived with the next archival run. A replay reverts the closing. `NULL` if not closed. Since 0.15.0. |
| closed_note | text | yes | Optional note provided when closing. Since 0.15.0. |

## Inbound Forwarding Attempt Fields (one row per forwarding try)

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| id | PK | no | Internal primary key |
| inbound_transaction_id | FK | no | References `inbound_transaction.id` |
| attempt_dt | timestamptz | no | Date and time of this forwarding attempt |
| attempt_status | text | no | Outcome of this attempt (success, failed) |
| error_code | text | yes | Machine-readable error code classifying the failure (e.g., connection_refused, timeout, http_error) |
| error_details | text | yes | Error message or reason for failure |

## Archive Tables

The archive tables have the same column layout as their respective primary tables. Rows are moved (DELETE + INSERT) when the transaction is fully completed:

- `outbound_transaction_archive` mirrors `outbound_transaction`
- `outbound_sending_attempt_archive` mirrors `outbound_sending_attempt`
- `inbound_transaction_archive` mirrors `inbound_transaction`
- `inbound_forwarding_attempt_archive` mirrors `inbound_forwarding_attempt`

Archive tables intentionally have no foreign keys (unlike the primary tables, where attempt rows cascade-delete with their parent). Archival code deletes attempt rows before the parent row, and cleanup does the same.

## Two-stage Lifecycle: Active → Archived → Cleaned (since 0.9.0)

A transaction passes through three storage stages:

1. **Active** in the primary tables (`outbound_transaction` / `inbound_transaction`) while it progresses through the state machine: pending → sending/forwarding → sent/forwarded/failed/permanently_failed.
2. **Archived** when fully completed (successful terminal status AND `reporting_status` being `reported` or `excluded`; or since 0.15.0 failed terminal status AND either closed or older than `archival.failed.delay`). The archival scheduler moves the row plus its attempt children to the `*_archive` tables. Document files remain on disk untouched. See `archival.scheduler.*` properties.
3. **Cleaned** (optional) once `completed_dt` is older than `cleanup.scheduler.retention`. The cleanup scheduler deletes the archive row, the archived attempt rows, **and** the document file from storage. See `cleanup.scheduler.*` properties.

Cleanup operates only on archived rows — primary tables are never touched. To prevent orphan files, the document file is deleted before the database row; if file deletion fails (e.g. transient S3 outage) the row is left for the next cycle. To prevent races between archival and cleanup, the configured retention must be longer than `2 × archival.scheduler.interval.ms`.

## AS4 Duplicate Item

The `as4_duplicate_item` table backs phase4's `IAS4DuplicateManager`. Every incoming AS4 message ID is recorded here on receipt; subsequent receptions of the same ID are flagged as duplicates. Storing this in the database (rather than in memory) ensures duplicate detection survives a restart and works consistently across multiple AP instances sharing one database.

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| message_id | PK | no | The AS4 `MessageInfo/MessageId` of the incoming message |
| profile_id | text | yes | Active AS4 profile ID at time of reception (e.g. the Peppol profile ID) |
| pmode_id   | text | yes | Active AS4 PMode ID at time of reception |
| created_dt | timestamptz | no | When the message was first seen — used by retention/eviction |

Retention is controlled by the existing phase4 setting `phase4.incoming.duplicate.disposal.minutes`. phase4's built-in `AS4DuplicateCleanupJob` periodically calls `IAS4DuplicateManager.evictAllItemsBefore(...)` which deletes rows older than the configured threshold.

## Claim

The `ap_claim` table (since 0.15.0, Flyway migration `V9`) makes sure that work which must be done only once is done by only one instance of a multi-instance deployment. A claim is identified by its claim type and claim key:

| Claim type | Claim key | Used for |
|------------|-----------|----------|
| `peppol-reporting` | The reporting period, e.g. `2026-11` | Creating and sending the Peppol Reports of a period, see [Reporting Submission](Architecture-Overview#reporting-submission-since-v0150) ([#146](https://github.com/phax/phoss-ap/issues/146)) |
| `inbound-sbdh` | The SBDH Instance Identifier of a received document | The duplicate detection on the SBDH level, see [Duplicate Detection](Architecture-Overview#duplicate-detection) ([#147](https://github.com/phax/phoss-ap/issues/147)) |
| `outbound-mls-missing` | The ID of a sent outbound transaction | The notification that no MLS was received in time, see [Missing MLS of a sent document](Message-Level-Status#missing-mls-of-a-sent-document-since-v0150) ([#129](https://github.com/phax/phoss-ap/issues/129)) |

| Field | Type | Nullable | Description |
|-------|------|----------|-------------|
| claim_type | PK | no | The kind of work, e.g. `peppol-reporting` |
| claim_key | PK | no | The item within the claim type, e.g. `2026-11` |
| status | text | no | `claimed`, `done` or `failed` |
| claim_token | text | no | Random UUID of the run that won the claim; only that run may finish the claim |
| claimed_dt | timestamptz | no | When the claim was won |
| lease_end_dt | timestamptz | no | After this, another run may take over a claim that is still `claimed` |
| finished_dt | timestamptz | yes | When the claim was marked `done` or `failed` |

A run claims an item like this (`IClaimManager.tryClaim`):

- Without a row, it inserts one with the status `claimed`. When several instances insert at the same time, the primary key lets only one of them succeed; the others see the row of the winner.
- An existing row is taken over with a conditional `UPDATE`, which sets a new claim token and lease. The condition is checked by the database, so only one of several concurrent runs gets 1 row affected:

```sql
UPDATE ap_claim
   SET status = 'claimed', claim_token = ?, claimed_dt = :now, lease_end_dt = :leaseEnd, finished_dt = NULL
 WHERE claim_type = ? AND claim_key = ?
   AND (status = 'failed' OR (status = 'claimed' AND lease_end_dt <= :now) [OR status = 'done'])
```

The `status = 'done'` condition is only added when the caller forces a new run. A claim with an active lease is never taken over.

The run finishes its claim with `UPDATE ... SET status = 'done' | 'failed' ... WHERE ... AND claim_token = ? AND status = 'claimed'`. A run whose claim was taken over in the meantime gets 0 rows affected and logs a warning.

The claims of the type `peppol-reporting` are never deleted - there is one row per reporting period. The claims of the type `inbound-sbdh` - one row per received document - are deleted once their `claimed_dt` is older than `duplicate.detection.sbdh.retention` (default `90d`), independent of their status, by the claim cleanup scheduler. It runs hourly on every instance and cannot be configured; the deletion is idempotent. The index `idx_ap_claim_type_claimed_dt` supports this deletion. The claims of the type `outbound-mls-missing` are deleted in the same database transaction that archives their outbound transaction; the candidate selection of the check skips the transactions with a claim that is `done` or `claimed` with an active lease.

Before the first release the table was called `ap_job_claim`, with the columns `job_key` and `period_key`. A development database that already applied the old `V9` must be repaired, e.g. by dropping `ap_job_claim` and removing the `V9` row from the Flyway history table.

## Multi-Instance Concurrency

Multiple AP instances can run concurrently against the same database without leader election. The `SELECT` that picks up the work items of a scheduler cycle holds no row lock while they are processed, so each work item is claimed atomically right before it is processed (since v0.14.0):

```sql
-- Example: retry scheduler picking up eligible outbound transactions
SELECT * FROM outbound_transaction
 WHERE status IN ('failed', 'recovering')
   AND next_retry_dt <= :now
 ORDER BY next_retry_dt
 LIMIT :batchSize

-- ... and claiming each one right before sending it - only one instance gets 1 row affected
UPDATE outbound_transaction
   SET status = 'sending'
 WHERE id = ? AND status IN ('failed', 'recovering') AND next_retry_dt <= :now
```

`:now` is the current date time of the AP, bound as a parameter. Before v0.15.0 the SQL function `NOW()` was used, which made MySQL and MariaDB compare against the wrong time whenever the time zone of the JVM differed from the time zone of the database session: their `DATETIME` columns have no time zone and hold the local time of the JVM, while `NOW()` returns the time of the session time zone.

On MySQL and MariaDB all tables use the character set `utf8mb4` with its default collation (`ENGINE=InnoDB DEFAULT CHARSET=utf8mb4`, no explicit collation). The tables `ap_claim` and `as4_duplicate_item` were created without table options and got the default collation of the database; since v0.15.2 (Flyway migration `V10`) they are converted to `utf8mb4` as well, because comparing columns with different collations fails with "Illegal mix of collations" (see [#151](https://github.com/phax/phoss-ap/issues/151)). New MySQL tables must declare the same table options.

On MySQL and MariaDB all date time columns are `DATETIME(6)` since v0.15.0 (Flyway migration `V7`). Before, they were `DATETIME` with a precision of whole seconds, so the sending and forwarding attempts made within the same second came back in an arbitrary order. The other databases always stored microseconds.

Since v0.15.2 (Flyway migration `V11`, see [#155](https://github.com/phax/phoss-ap/issues/155)) the scheduled queries that run against large tables have indices that cover their equality conditions and their sort column: `idx_outbound_status_mls_compl` (`status`, `mls_status`, `completed_dt`) for the sent documents still waiting for their MLS, and `idx_inbound_status_mls_as4_ts` (`status`, `mls_response_code`, `as4_timestamp`) for the forwarded documents without an MLS response code. On MySQL and MariaDB the `TEXT` columns `mls_status` and `mls_response_code` are indexed with a prefix length of 20, which is longer than all their values. The archive tables got the indices of their live tables that the cleanup and the lookups including the archive need: `outbound_sending_attempt_archive.outbound_transaction_id`, `inbound_forwarding_attempt_archive.inbound_transaction_id` and `sbdh_instance_id` of both transaction archive tables.
`idx_inbound_received_dt` and `idx_inbnd_arch_received_dt` index `received_dt` of `inbound_transaction` and `inbound_transaction_archive`, for the paged list of received documents sorted and filtered by reception date (see [#162](https://github.com/phax/phoss-ap/issues/162)).

The archival locks the live row with `SELECT ... FOR UPDATE SKIP LOCKED` inside its own transaction instead. This syntax is supported by both PostgreSQL (9.5+) and MySQL (8.0+). On DB2 the AP uses `SELECT ... FOR UPDATE WITH RS SKIP LOCKED DATA` since v0.15.0: with its default isolation level "cursor stability" DB2 releases the lock of a row as soon as the cursor leaves it, so without "read stability" (`WITH RS`) the lock was not held until the end of the transaction and two instances could process the same row. See [Work Distribution across Instances](Architecture-Overview#work-distribution-across-instances) for all schedulers.

Duplicate detection is protected by the primary key of `as4_duplicate_item` on the AS4 level, and by the claims of the type `inbound-sbdh` in `ap_claim` on the SBDH level (since 0.15.0). The transaction tables have no unique constraints on `as4_message_id` and `sbdh_instance_id`, because `store_and_flag` stores duplicates.

## Open Considerations

- Index strategy for common query patterns (e.g., lookup by AS4 Message ID for reporting API, query failed transactions for retry scheduler, lookup by SBDH Instance ID)
- The history APIs added in 0.11.0 (`/api/ops/inbound/history`, `/api/ops/outbound/history`) sort by `received_dt` / `created_dt`, for which no index exists — with large active tables, either keep page sizes small or add an index
- Partitioning strategy if transaction volume is very high
