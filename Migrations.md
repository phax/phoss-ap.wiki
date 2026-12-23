This page lists what to consider when upgrading phoss AP from one minor version to the next.
The complete list of changes of every version is on the page [[News and noteworthy]].

Note: before version 1.0.0 even a micro version (as in `0.13.2` &rarr; `0.13.3`) may contain changes that require an action.
Such changes are listed in the section of their minor version, together with the micro version that introduced them.

All database schema changes are Flyway migrations that are applied automatically on startup (with `phossap.flyway.enabled=true`).
When upgrading over several minor versions, all sections in between apply.

# Upgrade from 0.14 to 0.15

No configuration property was removed or renamed and the existing REST API paths are unchanged.
The database gets the three new Flyway migrations `V7`, `V8` and `V9`.
Several defaults change the behaviour of an existing installation - read the [General](#general) section below.
The Java API changed in many places, which affects custom extensions, custom manager implementations and forks.

## General

* **Failed transactions are now archived.** Transactions in status `rejected` or `permanently_failed` are archived once an operator closed them via `POST /api/ops/{inbound|outbound}/{sbdhInstanceID}/close`, or after the new property `archival.failed.delay` (default `30d`).
  The migration `V8` sets the completion date time of all existing failed transactions, so **the first archival run after the upgrade archives all transactions that failed more than 30 days ago**.
  If `cleanup.scheduler.enabled=true`, the ones older than `cleanup.scheduler.retention` are then deleted, including their documents.
  An archived inbound transaction can no longer be replayed - replay or export the failed transactions you still need **before** upgrading, or raise `archival.failed.delay`.
* **New notification for a missing MLS, enabled by default.** If no MLS is received for a sent business document within `mls.reception.timeout` (default `25m`), `IAPNotificationHandlerSPI.onOutboundMlsMissing` is called once per transaction.
  Expect notifications (e.g. in Sentry) and the new metric `phoss.ap.outbound.mls.missing` for receivers whose AP does not send an MLS.
  `mls.reception.timeout=0s` disables the check.
  See [Missing MLS of a sent document](Message-Level-Status#missing-mls-of-a-sent-document-since-v0150).
* A sent business document whose MLS is still pending is only archived once `mls.reception.timeout` plus 1 hour has passed, so sent documents stay a bit longer in the live tables.
* **Outbound MLS retries changed.** An outbound MLS is now retried independent of `retry.sending.max-attempts` until it is older than `mls.sending.retry-max-duration` (default `24h`).
  Before, an MLS failed permanently after `retry.sending.max-attempts`, or was retried forever if its receiver was not registered in the SMP.
* **An inbound MLS is rejected if its SBDH sender is not the SPID of the sending Service Provider** (the Main ID must match the Seat ID of the sending AP certificate).
  Such an MLS is answered with an AS4 error and no transaction is created.
* **The phorm Validation Service timeouts changed.** The response timeout is now `2m` for outbound documents (was the HTTP client default of `10s`) and `45s` for inbound documents, because the inbound verification runs before the AS4 receipt is returned.
  They can be changed with `verification.phorm.http.timeout.response` and `verification.phorm.inbound.http.timeout.response`.
* **Multi-instance deployments:** the scheduled Peppol Reporting can now stay enabled on all instances - each reporting period is claimed in the new table `ap_claim`, so the reports are sent only once.
  A duplicate on the SBDH level that is received by two instances at the same time is now detected as well.
  The clocks of all instances must be synchronised, because the claims use leases.
* If no Peppol Reporting backend is available, a transaction now stays in reporting status `pending` instead of being marked as `reported` without a stored reporting item.
  If more than one reporting backend is on the class path, select one with the new property `peppol.reporting.backend`.
* **0.15.1 - identifiers with control characters are rejected.** A received AS4 message whose SBDH Instance Identifier or AS4 message ID contains a control character (like a line break) is answered with an AS4 error and not stored.
  The REST APIs reject such identifiers with `400` - see [REST API](#rest-api).
* **0.15.2 - `/actuator/health` is `DOWN` while a database is unreachable.** It now checks the AP database and the Peppol Reporting backend.
  Load balancers and the Docker `HEALTHCHECK` (which probe `/actuator/health`) therefore treat an instance without database as unhealthy.
  If your orchestration restarts unhealthy containers, probe `/actuator/health/liveness` for restarts and `/actuator/health/readiness` for traffic instead - see [Health Check](Running-phoss-AP#health-check).
* **0.15.2 - the Peppol Report storage is initialised at startup.** The Flyway migrations of `peppol.report.*` (tables `peppol_report` and `peppol_sending_report`) now run when the AP starts, not only at the first report run.
  A wrong `peppol.report.*` configuration or a failing migration now stops the startup.
* **0.15.1 - country codes are validated.** `c1CountryCode` and `c4CountryCode` are upper-cased and must consist of two characters out of `A-Z` and `0-9` (e.g. `AT`, `ZZ`, `1A`).
  Backends that sent other values (e.g. `AUT` or an empty value) get `400` now.

## Configuration

New properties, all with a default - nothing has to be set:

| Property | Default | Since |
|----------|---------|-------|
| `mls.reception.timeout` | `25m` | Missing MLS notification ([#129](https://github.com/phax/phoss-ap/issues/129)) |
| `mls.sending.retry-max-duration` | `24h` | Outbound MLS retries ([#140](https://github.com/phax/phoss-ap/issues/140)) |
| `archival.failed.delay` | `30d` | Archival of failed transactions ([#137](https://github.com/phax/phoss-ap/issues/137)) |
| `duplicate.detection.sbdh.retention` | `90d` | SBDH duplicate claims ([#147](https://github.com/phax/phoss-ap/issues/147)) |
| `peppol.reporting.claim.lease` | `1h` | Peppol Reporting claim ([#146](https://github.com/phax/phoss-ap/issues/146)) |
| `peppol.reporting.backend` | - | Only needed with more than one reporting backend |
| `verification.phorm.http.*` | connect `5s`, response `2m` | phorm HTTP client ([#144](https://github.com/phax/phoss-ap/issues/144)) |
| `verification.phorm.inbound.http.timeout.response` | `45s` | phorm response timeout for inbound documents |

See [[Configuration Properties]] for the details.

## Database

* `V7` adds the columns `mls_type` and `requested_as4_message_id` to `outbound_transaction` and its archive table.
  * **MySQL / MariaDB:** `V7` also changes all date time columns to `DATETIME(6)`. MySQL rebuilds the affected tables, so the migration can take a while for large (archive) tables.
  * **DB2:** the row of `outbound_transaction` then exceeds 8 KB. A tablespace with 8K pages requires `EXTENDED_ROW_SZ=ENABLE` (the default since DB2 10.5) or a larger page size.
* `V8` adds the columns `closed_dt` and `closed_note` to the inbound and outbound transaction tables and their archive tables, and sets `completed_dt` of the existing failed transactions (see [General](#general)).
* `V9` creates the table `ap_claim`.
  A development database that applied a pre-release `V9` (table `ap_job_claim`) must be repaired, e.g. by dropping `ap_job_claim` and removing the `V9` row from the Flyway history table.
* The migrations were tested against PostgreSQL 18, MySQL 8.4, MariaDB 11.8 and DB2 12.1.
* **0.15.2 - `V10`, MySQL / MariaDB only:** converts the tables `ap_claim` and `as4_duplicate_item` to the character set `utf8mb4`, so that they have the same collation as all other tables (see [#151](https://github.com/phax/phoss-ap/issues/151)).
  MySQL rebuilds both tables, which can take a while if `ap_claim` holds many SBDH duplicate detection claims (see `duplicate.detection.sbdh.retention`).
  On the other databases `V10` is empty.
* **0.15.2 - `V11`:** adds eight indices - for the selection of the sent documents with a missing MLS and of the received documents without an MLS response code by the retry scheduler, for the deletion of archived attempts by the cleanup, for the lookup of archived transactions by SBDH Instance Identifier (see [#155](https://github.com/phax/phoss-ap/issues/155)), and on the reception date of the active and archived received documents for listing them by date (see [#162](https://github.com/phax/phoss-ap/issues/162)).
  Creating them reads the whole tables and can take a while if the live or archive tables are large.
  On PostgreSQL the tables are blocked for writes while an index is created, so plan the upgrade for a quiet time.
* **0.15.2 - Peppol Reporting tables:** the updated libraries bring their own Flyway migrations, applied automatically like the ones of the AP.
  peppol-ap-support 3.0.0 adds a generated primary key column `id` and the column `repencoding` to `peppol_report` and `peppol_sending_report`, and changes their payload columns to `LONGTEXT` on MySQL and to `clob(1G)` on DB2 (`V3`).
  On MySQL / MariaDB it also converts both tables to `utf8mb4` (`V4`), and peppol-reporting 5.1.0 does the same for `peppol_reporting_item`.
  These tables are rebuilt on MySQL, which can take a while for a large `peppol_reporting_item` table.
  peppol-reporting 5.1.0 also adds a generated primary key column `id` to `peppol_reporting_item` (`V2`, see [peppol-reporting#31](https://github.com/phax/peppol-reporting/issues/31)), so that all tables have a primary key, as MySQL Group Replication (InnoDB Cluster) requires.
  If you added a primary key to one of these three tables by hand, drop it before upgrading, otherwise the migration fails because the table already has a primary key (see [#153](https://github.com/phax/phoss-ap/issues/153)).

## REST API

* `/api/reporting/do-peppol-reporting/{year}/{month}` no longer sends the reports of a period a second time: if they were already sent, it answers `200` without sending, unless the new query parameter `force=true` is used. While another run is sending them, it answers `409`.
* The submit APIs reject an invalid or already used `requestedAS4MessageID` with `400`.
* (0.15.1) All REST APIs answer `400` if a single line value contains a control character: the SBDH Instance ID (path, query parameter, JSON field or inside a pre-built SBD), the transaction ID, the circuit breaker key, `mlsTo`, `sbdhStandard`, `sbdhTypeVersion`, `sbdhType`, `payloadMimeType`, `requestedAS4MessageID`, `s3Bucket` and `s3Key`.
  The free text fields `note` and `custom1` to `custom3` may still contain line breaks.
* (0.15.1) `c1CountryCode` and `c4CountryCode` are validated as described in [General](#general), and the stored value is upper-cased.
* All other changes are additions: new optional submit parameters `mlsType` and `requestedAS4MessageID`, new endpoints `POST /api/ops/{inbound|outbound}/{sbdhInstanceID}/close`, `GET /api/outbound/status-by-id/{transactionID}` and `GET /api/mls/missing-outbound`, and new response fields (`closedDT`, `closedNote`, `mlsType`, `requestedAS4MessageID`, `mlsOutboundTransactionID`, `mlsSbdhInstanceID`, `c2SubjectName`).

## Docker

* The image is based on `eclipse-temurin:25-alpine` (was `eclipse-temurin:21-alpine`).
* The build argument `VERSION` is mandatory, and `docker/emudhra-blocked-certs.txt` was removed - the list is part of the `Dockerfile`.
* The image sets `-XX:-UseBASE64Intrinsics` as mitigation for CVE-2026-114938.
* `phelger/phoss-ap` is now built for linux/amd64 and linux/arm64 - switch from `phelger/phoss-ap-arm64` to `phelger/phoss-ap`.

## Custom extensions and forks

* `IAPNotificationHandlerSPI` has the new abstract method `onOutboundMlsMissing (IOutboundTransaction, Duration)` - every custom notification handler must implement it.
  See [Breaking SPI changes in 0.15.0](Runtime-Extensions#breaking-0150).
* Custom manager implementations must implement the new methods `IOutboundTransactionManager.containsRequestedAS4MessageIDIncludingArchive`, `claimForSending`, `close`, `getAllWaitingForMls` and `getAllForMlsMissingNotification`, `IOutboundSendingAttemptManager.containsAS4MessageIDIncludingArchive`, `IInboundTransactionManager.close` and the new `IClaimManager`.
* Changed signatures:
  * `IOutboundTransactionManager.create` has the new trailing parameters `eMlsType` and `sRequestedAS4MessageID` - the new `OutboundTransactionBuilder` (via `newTransactionBuilder ()`) is a readable alternative.
  * `IOutboundTransactionManager.getAllForArchival` and `IArchivalManager.archiveOutboundTransaction` have the new trailing parameters `aFailedCutoffDT` and `aMlsPendingCutoffDT`; `IInboundTransactionManager.getAllForArchival` and `IArchivalManager.archiveInboundTransaction` have the new trailing parameter `aFailedCutoffDT`.
  * `OutboundOrchestrator.submitRawDocument` and `submitPrebuiltSBD` have new trailing parameters.
  * `ArchivalManagerJdbc` and `InboundTransactionManagerJdbc` take the database system type as additional constructor parameter.
* `IOutboundTransaction` has the new methods `getMlsType ()`, `getRequestedAS4MessageID ()`, `getClosedDT ()` and `getClosedNote ()`; `IInboundTransaction` has `getClosedDT ()` and `getClosedNote ()`.
* Requires peppol-reporting 5.0.0, peppol-ap-support 2.5.0 and ph-db 8.5.3.
* **0.15.2 -** requires peppol-reporting 5.1.0, peppol-ap-support 3.0.0 and ph-db 8.5.5.

# Upgrade from 0.13 to 0.14

No configuration property in effect was removed and the existing REST API paths are unchanged.
The database gets the new Flyway migration `V6`.
Two defaults change, and two new status values must be handled by clients.

## General

* **The default of `startup.recovery.enabled` changed from `true` to `false`.**
  Stale in-flight transactions are now recovered by the retry scheduler after `recovery.grace-period.in-flight` (default `30m`), which is safe with several instances.
  In a single-instance deployment, set `startup.recovery.enabled=true` to resume them immediately after a crash.
  The grace period must be longer than the longest possible AS4 sending or forwarding.
* **New status values** `recovering` (inbound and outbound) and `receive_recovering` (inbound).
  Clients that evaluate the transaction status must handle them.
  Inbound transactions left in `received` are resumed after `recovery.grace-period.received` (default `10m`).
* **The phase4-internal HTTP retry is disabled** (`phase4.send.http-retry.max-retries` defaults to `0`).
  Every retry is done by the retry scheduler with a new AS4 Message ID. Set it to `1` to restore the previous behaviour.
* **phase4 4.9 processes incoming AS4 messages more strictly:**
  * An invalid `eb:MessageId` is rejected with `EBMS:0009` - set `phase4.incoming.strict.messageids=false` to only log a warning.
  * A message with more than one attachment is rejected with `EBMS:0004`.
  * A message whose encryption does not use a BinarySecurityToken is rejected with `EBMS:0103` - `phase4.peppol.inbound.reject-on-non-compliance=false` turns the Peppol checks into logged errors.
  * An SMP lookup failing with an HTTP status like `400` or `403` is now a permanent failure instead of being retried.
* Only the first MLS received for an outbound business document is considered; a later MLS is forwarded as uncorrelated.
* `POST /api/ops/inbound/{sbdhInstanceID}/replay` now answers `409` for archived, not yet verified and currently forwarded transactions.
  A transaction stuck in `received` is no longer finished by a replay, but by the receive recovery of the retry scheduler.
* The order of the document verifiers is now defined by `getPriority ()` (default `0`); the bundled phorm verifier uses `100`, so custom verifiers run before it.

## Configuration

* The keys `phase4.send.timeout.connection.ms`, `phase4.send.timeout.request.ms` and `phase4.send.timeout.response.ms` were removed from `application.properties`. They were never read, so there is nothing to migrate.
* New properties: `phase4.send.timeout.connect` (default `10s`), `phase4.send.timeout.response` (default `120s`), `phase4.send.http-retry.max-retries` (default `0`), `phase4.send.http-retry.interval` (default `10s`), `recovery.grace-period.in-flight` (default `30m`), `recovery.grace-period.received` (default `10m`), `forwarding.mls.skip-uncorrelated` (default `false`) and `phossap.jdbc.pooling.min-connections` (default `4`).
* The new startup check `phase4-sending` rejects invalid AS4 send timeouts and warns if the longest sending attempt is not shorter than `recovery.grace-period.in-flight`.

## Database

* `V6` adds the column `mls_correlated_outbound_transaction_id` to `inbound_transaction` and its archive table.

## Custom extensions and forks

* **Breaking SPI changes:** `IAPLifecycleEventSPI.onOutboundDocumentSent`, `IAPLifecycleEventSPI.onInboundMLSCorrelated` and `IAPNotificationHandlerSPI.onOutboundPermanentSendingFailure` receive the `IOutboundTransaction` instead of its ID and SBDH Instance Identifier.
  See [Breaking SPI changes in 0.14.0](Runtime-Extensions#breaking-0140).
* `IForwardableDocument` has the new methods `correlatedOutboundTransactionID ()`, `correlatedOutboundTransaction ()`, `answeredInboundTransactionID ()` and `answeredInboundTransaction ()`; `ForwardableDocument` has new record components, and `fromInbound` and `fromOutboundMlsCopy` take a second parameter.
* Custom manager implementations must implement the new methods `IOutboundTransactionManager.claimForRetry`, `markAllInFlightAsRecovering` and `getByIDIncludingArchive`, and `IInboundTransactionManager.claimForRetry`, `claimForVerificationRetry`, `claimForReplay`, `markAllInFlightAsRecovering`, `markAllReceivedAsRecovering`, `getAllForReceiveRecovery`, `claimForReceiveRecovery` and `updateMlsCorrelatedOutboundTransactionID`.
* `IArchivalManager.archiveInboundTransaction` has the new parameter `bExcludeMlsPending`, and both archive methods return `FAILURE` if the call did not archive the transaction itself.
* `IOutboundTransactionManager.updateMlsStatus` only updates a transaction whose MLS status is still `pending`.

# Upgrade from 0.12 to 0.13

No configuration property was removed and the database needs no migration.
**0.13.3 adds startup checks that may prevent an existing configuration from starting** - check them before upgrading.

## General

* **0.13.3 - new startup checks.** The start fails if:
  * `peppol.owner.seatid` is not the subject CN of the AP certificate,
  * `phase4.api.requiredtoken` is not set,
  * `storage.mode` has an invalid value (before, it silently fell back to `filesystem`),
  * `phase4.endpoint.address` is not an absolute `https` URL on port 443 (only an error in the production network),
  * the Peppol AP certificate is used as TLS server certificate (only checked if phoss AP terminates TLS itself), or
  * the retry or archival scheduler interval is below 1 ms.

  All problems are now reported at once. See [Startup Checks](Running-phoss-AP#startup-checks).
* **0.13.3 - certificate revocation:** with ph-commons 12.5.3 the configured revocation check options are applied for the first time, so `peppol.revocation.soft-fail=true` is only effective since this version, and the `ocsp.enable` Java Security property no longer has an effect.
* **0.13.3 - inbound storage:** an SBDH Instance Identifier is sanitised before it is used as file name (`storage.mode=filesystem`).
* **0.13.2 - inbound `MLS_TYPE`:** the `MLS_TYPE` of the received SBDH now decides whether a positive MLS is sent (`FAILURE_ONLY` if missing). `mls.type` only applies to outbound documents.
* **0.13.2 - Docker:** the image blocks the 16 compromised eMudhra intermediate CA certificates. If you run your own JDK, add the hashes to its `blocked.certs` file.
* **0.13.1 - SMP lookup failures** are now limited by `retry.sending.max-attempts` and end as `permanently_failed` with `onOutboundPermanentSendingFailure`; before, they were retried forever.
* **0.13.0 - circuit breakers:** a circuit breaker rejection no longer counts as a sending attempt; it is capped by the new `circuit-breaker.defer-max-duration` (default `12h`). An SMP answering "receiver not registered" no longer counts as an SMP failure, and an SMP timeout is now retried.
* **0.13.0 - OpenTelemetry:** with `otel.enabled=true` the AP can start again. If the OpenTelemetry Java Agent is attached, set `otel.enabled=false`.

## Configuration

New optional properties, whose defaults keep the previous behaviour: `mls.sending.trigger` (default `auto`), `mls.sending.api.timeout`, `mls.sending.api.timeout.code`, `peppol.reporting.exclude.participant-ids`, `circuit-breaker.defer-max-duration`, `circuit-breaker.failure-executions`, `circuit-breaker.failure-period`, `circuit-breaker.failure-rate`, `peppol.smp.timeout.connect` (default `5s`) and `peppol.smp.timeout.response` (default `10s`), and (0.13.1) the phase4 property `phase4.incoming.security.enforcepmode`.

## REST API

* New: `POST /api/mls/send`, `GET /api/ops/circuit-breakers` and `POST /api/ops/circuit-breakers/{circuitKey}/reset`; new reporting status `excluded`.
* (0.13.2) The HTTP forwarding sends the new header `X-phoss-AP-Transaction-ID`.

## Custom extensions and forks

* (0.13.0) `OtelConfig` was replaced by `OtelBootstrapInitializer`.
* (0.13.0) Custom manager implementations must implement the new methods `IInboundTransactionManager.getAllForMlsApiTimeout`, `claimMlsResponseCode` and `releaseMlsResponseCodeClaim`.
* (0.13.1) The phorm verifier uses `phorm-client`, which requires ddd 0.9.0 or later.
* (0.13.2) `IInboundTransactionManager.getAllForArchival` has the new parameter `bExcludeMlsPending`.
* (0.13.3) New optional SPI `IAPStartupCheckSPI` for custom startup checks.

# Upgrade from 0.11 to 0.12

No configuration property was removed.
The database gets the new Flyway migration `V5`.
This version contains many breaking changes of the extension SPIs and changes the error response of the outbound submit APIs.

## General

* **Docker: the data directory changed.** The image now sets `GLOBAL_DATAPATH=/var/phoss-ap/data/`, the declared volume.
  Before, documents and AS4 dumps were written to `/generated` inside the container, which is lost when the container is removed.
  If you did not set `GLOBAL_DATAPATH` yourself, **copy the data from the old location before upgrading**.
* A configured outbound HTTP proxy (`http.proxy.*`) is now also installed as the JVM wide default `ProxySelector`, so the CRL and OCSP requests of the TLS revocation check use it too.
* The `filesystem` and `s3_link` forwarders now sanitise the file name: a document whose SBDH Instance Identifier contains e.g. `:` or `/` is stored under a slightly different name than before.
* The EUSR End User ID is now unified (e.g. `9925:BE...` and `0208:...` count as one End User). Reporting items stored before are not migrated, so a month recorded partly with the old logic may contain both variants.
* A Factur-X / ZUGFeRD PDF is verified with the phorm hybrid validation, which requires phorm 2.1.0 or later.
* `POST /api/ops/inbound/{sbdhInstanceID}/reverify-and-forward` now answers `409` for every status but `verification_deferred`.

## Configuration

New optional properties, whose defaults keep the previous behaviour: `verification.verifier-fail-mode` (default `closed`), `verification.deferred.retry-interval`, `verification.deferred.max-duration`, `verification.inbound.rejection-forwarding` (default `none`), `forwarding.mls-copy.enabled` (default `false`), `forwarding.http.verification-details` and the `forwarding.{sftp|filesystem|s3}.filename-pattern` properties (the defaults are the previous names).

## Database

* `V5` adds the columns `verification_result` and `verification_details` to `inbound_transaction` and its archive table.

## REST API

* **The outbound submit APIs answer an error with a JSON object** (`errorMessage`, `verificationPerformed`, `verificationIssues`) instead of a bare JSON string. The HTTP status codes are unchanged.
* The submit APIs reject a non-XML document type without `payloadMimeType`, `sbdhStandard`, `sbdhTypeVersion` and `sbdhType` with `400`.
* The inbound read APIs returned HTTP 500 in 0.11.0 - this is fixed. The JSON property names are unchanged: `ID`, `AS4MessageID`, `duplicateAS4` and `duplicateSBDH`.
* The HTTP forwarding sends the new header `X-Verification-Result`.

## Custom extensions and forks

All in-tree implementations were adapted. See [Breaking SPI changes in 0.12.0](Runtime-Extensions#breaking-0120) for the details.

* `IDocumentVerifier` and `IDocumentForwarder` extend `IHasID <String>` - every verifier and forwarder must implement `getID ()`, and the IDs must be unique, otherwise the start fails.
* `IDocumentForwarder.forwardDocument (IForwardableDocument)` is abstract; `ForwardableDocument.fromInbound (IInboundTransaction)` converts an inbound transaction.
* `IInboundDocumentVerifierSPI.verifyInboundDocument` and `IOutboundDocumentVerifierSPI.verifyOutboundDocument` return `VerificationOutcome`, which carries `VerificationIssue`s instead of an `MlsOutcome`. `PhiveToMlsMapper` became `PhiveToVerificationMapper`.
* `IAPNotificationHandlerSPI.onInboundVerificationRejection` has the new parameter `MlsOutcome`, the new abstract method `onInboundVerificationDeferred` must be implemented, and `IAPLifecycleEventSPI.onInboundDocumentForwarded` has the new parameter `EVerificationResult`.
* `OutboundOrchestrator.submitRawDocument` and `submitPrebuiltSBD` return `OutboundSubmitResult` instead of a nullable `IOutboundTransaction`.
* `InboundTransactionResponse.getAsJson ()` was renamed to `toJson ()`.

# Upgrade from 0.10 to 0.11

No configuration property was removed.
The database gets the new Flyway migration `V4`.

## General

* **The SMP responses are now cached** (`peppol.smp.cache.enabled=true`, `peppol.smp.cache.ttl=15m`), so a change in an SMP may only be visible after up to 15 minutes.
* An `MLS_TO` sent by C2 is only accepted if its SPID Main ID matches the Main ID of the sending AP certificate; otherwise the default SPID receiver is used.
* The new Operations APIs below `/api/ops` expose complete document payloads and can trigger duplicate deliveries - restrict the access to the API token accordingly. See [[Security Considerations]].

## Database

* `V4` adds the columns `custom1`, `custom2` and `custom3` to `outbound_transaction` and its archive table.

## Custom extensions and forks

* `IAPLifecycleEventSPI.onInboundMLSCorrelated` has new parameters (correlated outbound transaction ID, MLS reception status, MLS document ID and reception date time).
* `IAPNotificationHandlerSPI` has the new abstract method `onSpecialMlsToNotReachable`.
* Custom manager implementations must implement the new methods `getAllTransactions` and `getTransactionCount` of `IInboundTransactionManager` and `IOutboundTransactionManager`.

# Upgrade from 0.9 to 0.10

No configuration property was removed and the database needs no migration.

## General

* **0.10.4 - security fix:** with a non-root servlet context path (`server.servlet.context-path`) the API token was not checked. Upgrade immediately if you use one.
* **0.10.4:** the start fails if the TLS trust store for outbound connections contains no trust anchors (e.g. `javax.net.ssl.trustStore` pointing to an empty file).
* **0.10.4:** the executable JAR uses the `ZIP` layout (`PropertiesLauncher`), and the Docker image adds `/ext` to the class path (`LOADER_PATH=/ext`) for [[Runtime Extensions]].
* 0.10.1: an MLS no longer uses `FD` but `AB`, because a delivery problem is assumed to be temporary.
* No MLS is sent for an MLR, and an MLR or MLS is sent without `MLS_TYPE` and `MLS_TO`.

## Custom extensions and forks

* `IInboundDocumentVerifierSPI.verifyInboundDocument` returns `MlsOutcome` instead of `ESuccess` (changed again in 0.12.0).
* `IAPNotificationHandlerSPI` has the new abstract method `onInboundDuplicateRejected`.

# Upgrade from 0.2 to 0.9

The database gets the new Flyway migrations `V2` and `V3`.

## Configuration

* **All time related properties use the duration grammar** (e.g. `5s`, `3m`, `24h`). The legacy keys ending with `.ms` / `.millis` still work with a deprecation warning, but **will be removed in v1.0.0** - rename them now:

| Legacy key | New key |
|------------|---------|
| `retry.sending.initial-backoff.ms` | `retry.sending.initial-backoff` |
| `retry.sending.max-backoff.ms` | `retry.sending.max-backoff` |
| `retry.forwarding.initial-backoff.ms` | `retry.forwarding.initial-backoff` |
| `retry.forwarding.max-backoff.ms` | `retry.forwarding.max-backoff` |
| `retry.scheduler.interval.ms` | `retry.scheduler.interval` |
| `circuit-breaker.open-duration.ms` | `circuit-breaker.open-duration` |
| `archival.scheduler.interval.ms` | `archival.scheduler.interval` |
| `dirsender.scan-interval.ms` | `dirsender.scan-interval` |
| `dirsender.initial-delay.ms` | `dirsender.initial-delay` |
| `shutdown.timeout.ms` | `shutdown.timeout` |
| `phossap.jdbc.pooling.max-wait.millis` | `phossap.jdbc.pooling.max-wait` |
| `phossap.jdbc.pooling.between-evictions-runs.millis` | `phossap.jdbc.pooling.between-evictions-runs` |
| `phossap.jdbc.pooling.min-evictable-idle.millis` | `phossap.jdbc.pooling.min-evictable-idle` |
| `phossap.jdbc.pooling.remove-abandoned-timeout.millis` | `phossap.jdbc.pooling.remove-abandoned-timeout` |
| `phossap.jdbc.execution-time-warning.ms` | `phossap.jdbc.execution-time-warning` |

* (0.9.1) An outbound proxy is now used as soon as `http.proxy.host` and `http.proxy.port` are set; `http.proxy.enabled` is only an explicit switch to turn it off.
* The parameter `&serverTimezone=UTC` was removed from the default MySQL JDBC URL; it has no effect with MySQL Connector/J 8 and can be removed from your configuration.

## General

* `/api/outbound/submit-sbd` now runs the outbound verification as well, if `verification.outbound.enabled=true`.

## Database

* `V2` creates the table `as4_duplicate_item`, so the AS4 duplicate detection survives a restart and is shared between instances.
* `V3` creates indexes on `completed_dt` of the archive tables.

## Custom extensions and forks

* (0.9.1) The tracing facade `APTrace`, `IAPSpan`, `EAPSpanKind` and `IAPTracerSPI` was replaced by `com.helger.telemetry.Telemetry` of ph-telemetry.

# Upgrade from 0.1 to 0.2

## General

* **0.2.0 - the default document storage paths changed** from `/var/phoss-ap/inbound` and `/var/phoss-ap/outbound` to `${user.home}/phoss-ap/inbound` and `${user.home}/phoss-ap/outbound`.
  If you relied on the old defaults, set `storage.inbound.path` and `storage.outbound.path` explicitly.
* 0.2.2: the Flyway scripts moved from `db/migrate-*` to `db/phoss-ap-flyway-*`. Their content is unchanged, so an existing database needs nothing.
* 0.2.3: all time related activities use UTC.

# Upgrade within 0.1.x

* 0.1.3: the default of `retry.sending.initial-backoff.ms` changed from 60 seconds to 3 minutes.
* 0.1.2: `peppol.receiving.enabled=false` is enforced - incoming AS4 messages are rejected.
* 0.1.2: the REST API DTOs moved to the package `com.helger.phoss.ap.api.dto` in `phoss-ap-api`, and Jackson was updated to 3.x (`tools.jackson.core`).
* 0.1.1: `IDocumentPayloadManager.renameFile ()` returns a `String` instead of a `File`.
