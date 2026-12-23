# Releases

v0.15.2 - work in progress
* **Fixed the AS4 receipt message ID not being stored for successful outbound sending attempts.**
  The column `receipt_message_id` of the table `outbound_sending_attempt` was always `NULL`, although the receipt was received and is part of the sending report.
  Attempts stored before this fix are not updated.
  See [#159](https://github.com/phax/phoss-ap/issues/159)
* **Fixed the SMP circuit breaker being opened by lookups of receivers that are not registered in the SMP** (regression since 0.14.0).
  phase4 4.9.0 changed the text of the "no Service Metadata" exception, and phoss-ap recognised the negative answer of the SMP by that text, so an HTTP 404 of a healthy SMP was counted as an SMP failure and the SMP was suspended for all receivers after five such lookups.
  The classification now uses the new error code `Phase4SMPException.getErrorCode()` of phase4 4.9.4 instead of the exception message.
  Requires at least phase4 4.9.4.
  See [#158](https://github.com/phax/phoss-ap/issues/158)
* Requires at least peppol-reporting 5.1.0 for `IPeppolReportingBackend.isReady` - see [peppol-reporting#29](https://github.com/phax/peppol-reporting/issues/29)
* Requires at least peppol-ap-support 3.0.0 and ph-db 8.5.5.
  peppol-ap-support brings new Flyway migrations for the tables `peppol_report` and `peppol_sending_report`: `V3` adds a generated primary key column `id` and the column `repencoding`, and changes the payload columns to `LONGTEXT` on MySQL and to `clob(1G)` on DB2; `V4` converts both tables to `utf8mb4` on MySQL - see [peppol-ap-support#10](https://github.com/phax/peppol-ap-support/issues/10).
  Reports of at least 1 MiB are now stored GZip compressed.
  peppol-reporting converts the table `peppol_reporting_item` to `utf8mb4` on MySQL - see [peppol-reporting#30](https://github.com/phax/peppol-reporting/issues/30)
* **`/actuator/health` now checks the AP database and the Peppol Reporting backend.**
  Before, it answered `UP` while the database was unreachable, so a load balancer kept routing to such an instance.
  The new health indicators `database` and `peppolReporting` take a pooled connection and validate it (the Peppol Reporting check depends on the backend), and are reported as `DOWN` if they do not answer within the new property `management.health.database.timeout` (default `2s`) - also if the database hangs instead of refusing connections.
  Both are part of `/actuator/health` and of the readiness group `/actuator/health/readiness`, but not of the liveness group `/actuator/health/liveness`, so that a database outage takes the instance out of the load balancer without restarting it.
  See [Health Check](Running-phoss-AP#health-check) and [#152](https://github.com/phax/phoss-ap/issues/152)
* **Fixed "Illegal mix of collations" on MySQL and MariaDB if the default collation of the database is not the default collation of `utf8mb4`** (e.g. `utf8mb4_unicode_ci` on MySQL 8).
  The tables `ap_claim` and `as4_duplicate_item` were created without table options and got the default collation of the database, while all other tables use `DEFAULT CHARSET=utf8mb4`, so the query for missing outbound MLS failed.
  The new Flyway migration `V10` converts both tables to `utf8mb4` (on the other databases it is empty).
  See [#151](https://github.com/phax/phoss-ap/issues/151)
* **The Flyway migrations of the Peppol Report storage (`peppol.report.*`) now run at startup** and not only at the first report run.
  The tables `peppol_report` and `peppol_sending_report` exist right after deployment, and schema or connection problems of the report storage now stop the startup instead of failing the first scheduled report run.
  See [#153](https://github.com/phax/phoss-ap/issues/153)
* **New database indices to speed up the retry scheduler, the archive cleanup and the listing of received documents.**
  The selection of sent business documents with a missing MLS took more than a second with large live tables.
  The new Flyway migration `V11` adds indices on `outbound_transaction` (`status`, `mls_status`, `completed_dt`) and `inbound_transaction` (`status`, `mls_response_code`, `as4_timestamp`) for the scheduled MLS checks, on the transaction ID of `outbound_sending_attempt_archive` and `inbound_forwarding_attempt_archive` for the archive cleanup, on `sbdh_instance_id` of `outbound_transaction_archive` and `inbound_transaction_archive` for the lookups that include the archive, and on `received_dt` of `inbound_transaction` and `inbound_transaction_archive` for listing received documents by reception date.
  See [#155](https://github.com/phax/phoss-ap/issues/155) and [#162](https://github.com/phax/phoss-ap/issues/162)
* The table `peppol_reporting_item` gets a generated primary key column `id`, as MySQL Group Replication (InnoDB Cluster) rejects writes to tables without a primary key - see [peppol-reporting#31](https://github.com/phax/peppol-reporting/issues/31) and [#153](https://github.com/phax/phoss-ap/issues/153)

v0.15.1 - 2026-12-16
* Requires at least ph-commons 12.9.3
* `CPhossAPVersion` now reads the version via `BuildVersionInfo` from ph-commons 12.9.2
* Added a `SECURITY.md` describing the supported versions and how to report a vulnerability privately - see [#149](https://github.com/phax/phoss-ap/issues/149)
* **Security: fixed log injection (CWE-117) via unsanitised request parameters and received identifiers.**
  Values that are not under the control of the AP were written unchanged into the log, so an API client or a sending AP could forge log entries with line breaks.
  All such values are now escaped before they are logged (`\r`, `\n`, `\t` and `\uXXXX` for other control characters) with `LogEscapeHelper` from ph-commons 12.9.3.
  Single line values with control characters are now rejected:
  the REST APIs answer `400` for an SBDH Instance ID, transaction ID, circuit breaker key, `mlsTo`, `sbdhStandard`, `sbdhTypeVersion`, `sbdhType`, `payloadMimeType`, `requestedAS4MessageID`, S3 bucket or S3 key with control characters, and `POST /api/outbound/submit-sbd` rejects an SBD whose SBDH Instance Identifier contains them;
  a received AS4 message whose SBDH Instance Identifier or AS4 message ID contains control characters is answered with an AS4 error and nothing is stored.
  The free text fields `note` and `custom1` to `custom3` are stored unchanged and only escaped in the log.
  `c1CountryCode` (outbound submit APIs) and `c4CountryCode` (`POST /api/inbound/report`) are now upper-cased and must consist of two characters out of `A-Z` and `0-9`, otherwise the request is answered with `400`.
  See [GHSA-x93r-h5h5-ww6g](https://github.com/phax/phoss-ap/security/advisories/GHSA-x93r-h5h5-ww6g)

v0.15.0 - 2026-12-11
* **The AP now notifies when no MLS is received for a sent document.**
  If no MLS arrives for a successfully sent business document within the new property `mls.reception.timeout` (default `25m`, the MLS-2 SLA of the Peppol Network Policy; `0s` disables it), the retry scheduler calls the new notification method `IAPNotificationHandlerSPI.onOutboundMlsMissing` once per transaction, also in a multi-instance deployment.
  The OpenTelemetry metric `phoss.ap.outbound.mls.missing` counts these cases.
  Documents with the MLS type `FAILURE_ONLY` (no MLS is the regular outcome) and documents with a custom `MLS_TO` (the MLS is not necessarily sent to this AP) are not checked.
  New API `GET /api/mls/missing-outbound` lists all sent business documents still waiting for their MLS, optionally only the overdue ones with `overdue=true` - the counterpart of `GET /api/mls/missing` for the sending side.
  Each notification is claimed in `ap_claim` with the new claim type `outbound-mls-missing`; the claim is deleted when the outbound transaction is archived.
  New APIs `IOutboundTransactionManager.getAllWaitingForMls` and `getAllForMlsMissingNotification`.
  Fixed: a sent document could be archived before its MLS arrived, so a late MLS was reported as not correlatable.
  A sent document whose MLS is still pending is now only archived once `mls.reception.timeout` plus 1 hour has passed.
  `IOutboundTransactionManager.getAllForArchival` and `IArchivalManager.archiveOutboundTransaction` have the additional parameter `aMlsPendingCutoffDT`.
  **Breaking:** every custom `IAPNotificationHandlerSPI` implementation must implement the new method.
  See [Missing MLS of a sent document](Message-Level-Status#missing-mls-of-a-sent-document-since-v0150) and [#129](https://github.com/phax/phoss-ap/issues/129)
* **Fixed: in a multi-instance deployment, a duplicate on the SBDH level was not detected if it was received by two instances at the same time.**
  The check only looked for an existing inbound transaction, so both instances stored the document, even with `duplicate.detection.sbdh.mode=reject`.
  Now the receiving instance first claims the SBDH Instance Identifier in the table `ap_claim`, and only one of several concurrent receivers wins.
  The claim is released if the document is not stored, so that C2 can send it again.
  The claims are deleted after the new property `duplicate.detection.sbdh.retention` (default `90d`) by a new claim cleanup scheduler that runs hourly on every instance.
  Within that time, a duplicate is detected even if the first transaction was already archived.
  The job claim API of [#146](https://github.com/phax/phoss-ap/issues/146) was renamed before its first release: `IJobClaimManager` is now `IClaimManager`, `JobClaimResult` is `ClaimResult`, `EJobClaimStatus` is `EClaimStatus`, `APJdbcMetaManager.getJobClaimMgr ()` is `getClaimMgr ()`, and the table `ap_job_claim` with the columns `job_key` and `period_key` is now `ap_claim` with `claim_type` and `claim_key`.
  `IClaimManager` has the new method `deleteAllClaimedBefore`.
  See [Duplicate Detection](Architecture-Overview#duplicate-detection) and [#147](https://github.com/phax/phoss-ap/issues/147)
* **The MLS of a received document can now be followed via the API.**
  The response of `POST /api/mls/send` contains the new fields `mlsOutboundTransactionID` and `mlsSbdhInstanceID` of the created MLS, so the Receiver Backend can poll `GET /api/outbound/status/{sbdhInstanceID}` until the MLS reaches a final state.
  The inbound transaction responses (e.g. `GET /api/inbound/status/{sbdhInstanceID}`, `GET /api/mls/missing`) and the JSON metadata of the forwarders contain the new field `mlsOutboundTransactionID`.
  New API `GET /api/outbound/status-by-id/{transactionID}` to query an outbound transaction by its internal ID, e.g. an MLS that the AP created on its own.
  See [GET — Query Outbound Transaction Status by Internal ID](API-Specification#get--query-outbound-transaction-status-by-internal-id-since-v0150) and [#108](https://github.com/phax/phoss-ap/issues/108)
* **Fixed: the `RE` after a verification rejection and the `AB` after a permanent forwarding failure were lost if the instance stopped before sending them.**
  Both are now persisted as outbound transactions before the worker pool sends them, so the retry scheduler sends them after `recovery.grace-period.in-flight` if the instance stops.
  For the `RE` this happens before the AS4 receipt is returned.
  Every asynchronous MLS sending now claims the MLS first and sends nothing after the in-flight grace period, so it never runs in parallel to the retry scheduler.
  New API `IOutboundTransactionManager.claimForSending`.
  Fixed: if creating an MLS failed with an exception (e.g. storing the MLS document), the MLS claim of the inbound transaction was not released, and every later MLS for it was refused.
  Thanks to [@martinplank](https://github.com/martinplank) for the analysis and the implementation in [PR #143](https://github.com/phax/phoss-ap/pull/143).
  See [Recovering an MLS that was not sent](Message-Level-Status#recovering-an-mls-that-was-not-sent-since-v0150) and [#142](https://github.com/phax/phoss-ap/issues/142)
* **The Peppol Reporting is now sent only once in a multi-instance deployment.**
  The scheduled TSR/EUSR run can stay enabled on all instances: each run first claims the reporting period in the new table `ap_claim` (Flyway migration `V9`), and only the instance that wins the claim creates and sends the reports.
  The reporting items are now read only once for both reports.
  The API `/api/reporting/do-peppol-reporting/{year}/{month}` uses the same claim: if the reports of the period were already sent, it answers `200` without sending them again, unless the new query parameter `force=true` is used; while another run is sending them, it answers `409`.
  A claim of an instance that stopped during the run is taken over after the new property `peppol.reporting.claim.lease` (default `1h`, minimum `10m`).
  See [Reporting Submission](Architecture-Overview#reporting-submission-since-v0150) and [#146](https://github.com/phax/phoss-ap/issues/146)
* **Fixed: an outbound MLS was given up after `retry.sending.max-attempts`, or never.**
  An MLS got the retry budget of a business document, so with the defaults a short outage of the AP of C2 made it `permanently_failed` after about 9 minutes - an `RE` included.
  An MLS whose (default SPID) receiver is not registered in the SMP was instead retried forever, without any notification.
  Now every recoverable failure of an MLS is retried, independent of the number of attempts, until the MLS is older than the new property `mls.sending.retry-max-duration` (default `24h`, the time after which the MLS SPOG asks C3 to contact C2).
  Then the next failure makes it `permanently_failed` and `onOutboundPermanentSendingFailure` is invoked.
  Business documents are unchanged.
  Thanks to [@martinplank](https://github.com/martinplank) for the analysis and the implementation in [PR #141](https://github.com/phax/phoss-ap/pull/141).
  See [Retrying an outbound MLS](Message-Level-Status#retrying-an-outbound-mls-since-v0150) and [#140](https://github.com/phax/phoss-ap/issues/140)
* The Docker image is now based on `eclipse-temurin:25-alpine` (previously `eclipse-temurin:21-alpine`), carries the label `org.opencontainers.image.licenses`, and fails to build if the build argument `VERSION` is missing
* The list of the blocked eMudhra certificates is now part of the `Dockerfile`; `docker/emudhra-blocked-certs.txt` was removed, and the build context is no longer needed
* **The HTTP client of the phorm Validation Service calls is now configurable.**
  All ph-httpclient configuration keys can be used with the prefix `verification.phorm.`, e.g. `verification.phorm.http.timeout.connect` (default `5s`), `verification.phorm.http.timeout.response` (default `2m`), `verification.phorm.http.retry.count` or `verification.phorm.http.proxy.host`.
  Previously the HTTP client defaults of `5s` and `10s` were used, so a large document that phorm needs longer to validate was reported as "validation service unavailable".
  The verification of inbound documents runs before the AS4 receipt is returned, so it has its own response timeout `verification.phorm.inbound.http.timeout.response` (default `45s`) instead - a longer wait would make C2 run into its own timeout and send the document again.
  See [#144](https://github.com/phax/phoss-ap/issues/144)
* **An inbound MLS is now rejected if its SBDH sender is not the SPID of the sending Service Provider.**
  The sender must be a valid `0242` SPIS participant identifier whose 6-digit Main ID matches the Main ID of the Seat ID in the subject `CN` of the sending AP certificate - e.g. an AP with the Seat ID `PFR000920` must not send an MLS as `0242:000077-mls`.
  Such an MLS is answered with an AS4 error and no database entry is created.
  See [MLS sender check](Message-Level-Status#mls-sender-check-since-v0150)
* **Security: the Docker image disables the HotSpot Base64 intrinsic (`-XX:-UseBASE64Intrinsics`) as mitigation for CVE-2026-114938 ("Java2Shell").**
* **The `MLS_TYPE` of an outbound document can now be chosen per transmission.**
  The submit APIs `/submit`, `/submit-auto` and `/submit-s3` have the new optional parameter `mlsType` (`FAILURE_ONLY` or `ALWAYS_SEND`); without it the configured `mls.type` applies as before.
  For `/submit-sbd` the `MLS_TYPE` of the pre-built SBDH applies.
  The value is stored in the new nullable column `outbound_transaction.mls_type` and returned by the outbound status API.
  See [MLS_TYPE per transmission](Message-Level-Status#mls_type-per-transmission-since-v0150) and [#134](https://github.com/phax/phoss-ap/issues/134)
* **The Sender Backend can now request the AS4 message ID of the first sending attempt.**
  All four submit APIs have the new optional parameter `requestedAS4MessageID`.
  It must be a valid ebMS message ID and must not have been used before - otherwise the submission is rejected with `400`.
  Every retry still uses a new random AS4 message ID, because a receiver would reject a resend with the same ID as a duplicate.
  The value is stored in the new nullable column `outbound_transaction.requested_as4_message_id` and returned by the outbound status API.
  Thanks to [@BernhardK91](https://github.com/BernhardK91) for the idea and the first implementation in [PR #135](https://github.com/phax/phoss-ap/pull/135).
  See [Requested AS4 message ID](Sending-Process#requested-as4-message-id-since-v0150)
* **BREAKING - `IOutboundTransactionManager.create` has the two new trailing parameters `eMlsType` and `sRequestedAS4MessageID`**, and `IOutboundTransaction` has the two new methods `getMlsType ()` and `getRequestedAS4MessageID ()`.
  `OutboundOrchestrator.submitRawDocument` and `OutboundOrchestrator.submitPrebuiltSBD` have new trailing parameters as well.
* New builders `OutboundTransactionBuilder` and `InboundTransactionBuilder`, created via `IOutboundTransactionManager.newTransactionBuilder ()` and `IInboundTransactionManager.newTransactionBuilder ()`, as a readable alternative to the long parameter lists of the `create` methods
* New methods `IOutboundTransactionManager.containsRequestedAS4MessageIDIncludingArchive` and `IOutboundSendingAttemptManager.containsAS4MessageIDIncludingArchive`
* **BREAKING for custom manager implementations** - all new methods of the manager interfaces in this version must be implemented: `IOutboundTransactionManager.containsRequestedAS4MessageIDIncludingArchive`, `claimForSending`, `close`, `getAllWaitingForMls` and `getAllForMlsMissingNotification`, `IOutboundSendingAttemptManager.containsAS4MessageIDIncludingArchive`, `IInboundTransactionManager.close` and the new `IClaimManager`
* Flyway migration `V7` adds the two columns to `outbound_transaction` and `outbound_transaction_archive`, and indices for the AS4 message ID uniqueness check.
  On DB2 the row of `outbound_transaction` then exceeds 8 KB: a tablespace with 8K pages requires `EXTENDED_ROW_SZ=ENABLE` (the default since DB2 10.5) or a larger page size
* **Fixed the retry, recovery and claim queries on MySQL and MariaDB if the time zone of the JVM differs from the time zone of the database session.**
  The SQL function `NOW()` is replaced with the current date time of the AP as a bound parameter, because the `DATETIME` columns hold the local time of the JVM while `NOW()` uses the session time zone.
  Depending on the time zone difference, transactions were retried too early or too late, and could not be claimed when due.
  See [Database Design Notes](Database-Design-Notes#multi-instance-concurrency)
* **On MySQL and MariaDB all date time columns now store microseconds (`DATETIME(6)`)** like on the other databases, so that sending and forwarding attempts within the same second are returned in the correct order.
  This is part of the Flyway migration `V7`; MySQL rebuilds the affected tables, which can take a while for large archive tables.
* New class `S3ClientHelper` in `phoss-ap-basic` creates the S3 clients for document storage (`storage.s3.*`), S3 forwarding (`forwarding.s3.*`) and outbound S3 submission (`outbound.s3.*`), so all three interpret the S3 configuration in the same way.
  The configuration properties are unchanged.
* **Fixed the row locking on DB2.**
  The archival, the archive purge and the MLS watchdog lock their rows with `FOR UPDATE WITH RS SKIP LOCKED DATA` on DB2 now.
  With the plain `FOR UPDATE SKIP LOCKED`, DB2 released the lock right after reading the row, so several instances could archive, purge or answer the same transaction.
  `ArchivalManagerJdbc` and `InboundTransactionManagerJdbc` take the database system type as an additional constructor parameter.
  See [Multi-Instance Concurrency](Database-Design-Notes#multi-instance-concurrency)
* On DB2 an unset `error_details`, `verification_details` or `sending_report` (all `CLOB`) is read as `null` instead of an empty string.
* **Failed transactions (`rejected`, `permanently_failed`) are now archived as well.**
  Previously they stayed in the active tables for good, because the archival also required a completed Peppol Reporting, which a failed transaction never gets.
  A failed transaction is archived once an operator closed it via the new endpoints `POST /api/ops/outbound/{sbdhInstanceID}/close` and `POST /api/ops/inbound/{sbdhInstanceID}/close` (with an optional `note`), or after the new configuration property `archival.failed.delay` (default `30d`) has passed since it failed.
  A closed inbound transaction can still be replayed until it is archived; the replay reverts the closing.
  Failed transactions now get a `completed_dt` as well, and the status APIs return the new fields `closedDT` and `closedNote`.
  See [Close Failed Outbound Transaction](API-Specification#post--close-failed-outbound-transaction-since-v0150), [Archival Policy](Database-Design-Notes#archival-policy) and [#137](https://github.com/phax/phoss-ap/issues/137)
* Flyway migration `V8` adds the columns `closed_dt` and `closed_note` to `outbound_transaction`, `inbound_transaction` and their archive tables, and sets `completed_dt` of the existing failed transactions to the date time of their last attempt (or their creation or reception date time, if there was no attempt).
  So all failed transactions that failed more than `archival.failed.delay` ago are archived by the first archival run after the upgrade, and with `cleanup.scheduler.enabled=true` the ones older than the cleanup retention are then deleted, including their documents.
  Replay or export failed transactions that are still needed before upgrading
* **BREAKING - `IOutboundTransactionManager.getAllForArchival`, `IInboundTransactionManager.getAllForArchival`, `IArchivalManager.archiveOutboundTransaction` and `IArchivalManager.archiveInboundTransaction` have the new trailing parameter `aFailedCutoffDT`.**
  The two outbound methods have the further trailing parameter `aMlsPendingCutoffDT` (see the missing MLS entry above).
  The new methods `IOutboundTransactionManager.close` and `IInboundTransactionManager.close` must be added by custom manager implementations, and `IOutboundTransaction` and `IInboundTransaction` have the two new methods `getClosedDT ()` and `getClosedNote ()`.
  New methods `EOutboundStatus.isFailedFinalState ()` and `EInboundStatus.isFailedFinalState ()`.
  This requires ph-db 8.5.3.
* The Flyway migrations were tested against PostgreSQL 18, MySQL 8.4, MariaDB 11.8 (as database type `mysql` with the MySQL Connector/J driver) and DB2 12.1
* **Fixed the Peppol Reporting status if no reporting backend is available.**
  If no Peppol Reporting backend was found or it could not be initialised, the reporting item was not stored, but the transaction was still marked as `reported`.
  It now stays `pending` and the failure is reported to the notification handlers like any other storage failure.
* **Updated to peppol-reporting 5.0.0 and peppol-ap-support 2.5.0.**
  The Peppol Reporting backend is created once at startup by the new class `APPeppolReportingBackendManager`, shared by all threads and closed at shutdown; the deprecated `PeppolReportingBackend.getBackendService ()` and `withBackendDo (...)` are no longer used.
  If the backend cannot be created, the startup fails with the reason from peppol-reporting instead of a generic message.
  Each reporting item is stored with the transaction ID as its item ID, so that storing the same item again can be detected as a duplicate.
  If more than one backend is on the class path, the new property `peppol.reporting.backend` selects the one to use - see [Peppol Reporting SQL Backend](Configuration-Properties#peppol-reporting-sql-backend).
  A backend that cannot read reporting items (e.g. the `httpclient` backend of peppol-reporting) can store items, but the TSR and EUSR cannot be created with it.
* **The `filesystem` forwarder now writes the metadata JSON sidecar atomically** (`.tmp` then rename), like the SBD and like the `sftp` forwarder, so that a consumer never sees a partial sidecar.
  See [#139](https://github.com/phax/phoss-ap/issues/139)
* **The inbound transaction REST API and the metadata JSON sidecar contain the new field `c2SubjectName`**: the subject name of the signing certificate of the sending AP (C2) as RFC 2253 distinguished name, so that the sending service provider can be identified by the organisation (`O`) and country (`C`) of its certificate.
  It is taken from the already stored signing certificate subject, so it is also available for transactions received before this version.
  See [#138](https://github.com/phax/phoss-ap/issues/138)
* The default image `phelger/phoss-ap` is now built for linux/amd64 and linux/arm64.
  `phelger/phoss-ap-arm64` is still built for backwards compatibility only - use `phelger/phoss-ap` instead

v0.14.0 - 2026-11-16
* **BREAKING - three SPI callbacks now receive the `IOutboundTransaction` instead of its ID and SBDH Instance Identifier**, so that an extension can access the custom fields `custom1` to `custom3` of the outbound transaction without a lookup against the internal `phoss-ap-db` module.
  Affected are `IAPLifecycleEventSPI.onOutboundDocumentSent`, `IAPLifecycleEventSPI.onInboundMLSCorrelated` (for the correlated outbound transaction) and `IAPNotificationHandlerSPI.onOutboundPermanentSendingFailure`.
  The transaction reflects the state before the event; the other parameters carry the new values.
  See [Breaking SPI changes in 0.14.0](Runtime-Extensions#breaking-0140) and [#120](https://github.com/phax/phoss-ap/issues/120)
* **A document forwarder can now tell a correlated inbound MLS from an uncorrelated one.**
  `IForwardableDocument` has the new methods `correlatedOutboundTransactionID ()` and `correlatedOutboundTransaction ()`; both are `null` if the MLS was not correlated, and for all documents that are not an inbound MLS.
  The correlation is persisted in the new column `inbound_transaction.mls_correlated_outbound_transaction_id` (Flyway migration `V6`, mirrored into the archive table), so it survives a forwarding retry and is not lost when a later MLS for the same outbound document arrives.
  `ForwardableDocument` has two new record components and `ForwardableDocument.fromInbound` takes the correlated outbound transaction as a second parameter.
  See [What a forwarder receives](Forwarding-Process#what-a-forwarder-receives-since-v0120), [#120](https://github.com/phax/phoss-ap/issues/120) and [#121](https://github.com/phax/phoss-ap/issues/121)
* **Only the first MLS received for an outbound business document is considered now.**
  Before, a second, different MLS for an already answered document overwrote the MLS status, ID and inbound transaction reference of the first one.
  The Peppol specifications only require the first MLS to be considered, so every later MLS is now ignored: the outbound transaction is not modified and no `onInboundMLSCorrelated` is fired.
  The later MLS is still stored and forwarded to C4, but as an uncorrelated MLS.
  `IOutboundTransactionManager.updateMlsStatus` now only updates a transaction whose MLS status is still `pending`.
  See [Correlation](Message-Level-Status#correlation) and [#121](https://github.com/phax/phoss-ap/issues/121)
* **New property `forwarding.mls.skip-uncorrelated` to not forward an uncorrelated MLS to the primary forwarder.**
  It covers an MLS whose referenced outbound transaction is unknown, and every MLS after the first one for the same outbound document.
  Such an inbound transaction ends in the new final status `not_forwarded` (`EInboundStatus.NOT_FORWARDED`) without a forwarding attempt, and is archived like a forwarded one.
  The secondary forwarders still receive it, and it is still counted for Peppol Reporting.
  Whether a received MLS that was not forwarded to C4 must be counted is currently not covered by the Peppol specifications and needs clarification.
  The default is `false`, so nothing changes unless the property is set.
  See [Forwarding Configuration](Configuration-Properties#forwarding) and [#121](https://github.com/phax/phoss-ap/issues/121)
* **A document forwarder can now link the copy of a self-generated MLS to the business document it answers.**
  `IForwardableDocument` has the new methods `answeredInboundTransactionID ()` and `answeredInboundTransaction ()`, filled for `OUTBOUND_MLS_COPY` and `null` for all other kinds - the counterpart of `correlatedOutboundTransactionID ()` for an `INBOUND_MLS`.
  `ForwardableDocument` has two more record components and `ForwardableDocument.fromOutboundMlsCopy` takes the answered inbound transaction as a second parameter.
  See [MLS Copy](Forwarding-Process#mls-copy-since-v0120) and [#121](https://github.com/phax/phoss-ap/issues/121)
* New method `IOutboundTransactionManager.getByIDIncludingArchive` that also searches the archive table
* New methods `IInboundTransaction.getMlsCorrelatedOutboundTransactionID` and `IInboundTransactionManager.updateMlsCorrelatedOutboundTransactionID`
* **Fixed: with more than one instance on one database, the same transaction could be retried, re-verified or archived by two instances at once.**
  The `FOR UPDATE SKIP LOCKED` of the candidate queries did not protect anything, because the row locks ended with the query itself.
  A failed outbound transaction could therefore be sent to C3 twice, and a failed or deferred inbound document forwarded to C4 twice.
  Single-instance deployments were not affected.
  The retry scheduler now claims each transaction atomically right before processing it and skips it if another instance was faster: `failed` → `sending`, `forward_failed` → `forwarding`, and for a deferred verification a lease of `verification.deferred.retry-interval` on `next_retry_dt`.
  The archival locks the live row inside its own transaction and skips it if it is already archived or locked.
  The lease must be longer than a re-verification takes.
  A re-verification that fails without leaving `verification_deferred` is now repeated after the lease, not in the next scheduler cycle.
  The now ineffective `FOR UPDATE SKIP LOCKED` was removed from `getAllForRetry`, `getAllForVerificationRetry` and `getAllForArchival`.
  New methods `IOutboundTransactionManager.claimForRetry`, `IInboundTransactionManager.claimForRetry` and `IInboundTransactionManager.claimForVerificationRetry` - custom manager implementations must add them.
  `IArchivalManager.archiveOutboundTransaction` and `archiveInboundTransaction` now return `FAILURE` if the call did not archive the transaction itself.
  See [Work Distribution across Instances](Architecture-Overview#work-distribution-across-instances), [#113](https://github.com/phax/phoss-ap/issues/113) and [#114](https://github.com/phax/phoss-ap/pull/114)
* **Fixed: the archival did not re-check whether a transaction was still eligible for archival.**
  A transaction that changed after the candidate selection - e.g. one that was replayed via `POST /api/ops/inbound/{sbdhInstanceID}/replay`, or whose MLS claim was released because sending the MLS failed - could be archived anyway, even on a single instance.
  The archival now only locks and archives the row if it still fulfils exactly the criteria of `getAllForArchival`, otherwise it returns `FAILURE`.
  The criteria are shared by both, so they cannot diverge.
  **BREAKING:** `IArchivalManager.archiveInboundTransaction` has the new parameter `bExcludeMlsPending`, which must be the same value as for `IInboundTransactionManager.getAllForArchival`.
* **Fixed: a starting instance reset the in-flight transactions of other running instances, which could then be sent or forwarded twice.**
  The startup recovery could not tell the stale transactions of its own previous run from the ones another instance was processing right now.
  Stale transactions are now recovered by the retry scheduler instead: in every cycle it marks the outbound transactions in `pending` or `sending` and the inbound transactions in `forwarding` with the new status `recovering`, due for a retry after the new property `recovery.grace-period.in-flight` (default `30m`).
  A transaction that is still being processed leaves `recovering` again with its next regular status update; one that was left behind is retried once the grace period has passed.
  This also recovers outbound transactions stuck in `pending`, and the transactions of an instance that never comes back - both were never recovered before.
  The grace period must be longer than the longest possible AS4 sending or forwarding.
  **BREAKING:** new status value `recovering` in `EOutboundStatus` and `EInboundStatus` - clients that evaluate the status must handle it.
  New methods `IOutboundTransactionManager.markAllInFlightAsRecovering` and `IInboundTransactionManager.markAllInFlightAsRecovering`; `getAllForRetry` and `claimForRetry` also cover `recovering`.
  **BREAKING:** the default of `startup.recovery.enabled` changed from `true` to `false`.
  The immediate reset at startup is only safe in a single-instance deployment - set it to `true` there to avoid waiting for the grace period after a crash.
  It now also resets `pending` and `recovering` transactions.
  See [Stale Transaction Recovery](Architecture-Overview#stale-transaction-recovery) and [#123](https://github.com/phax/phoss-ap/issues/123)
* **Fixed: an inbound document whose receiving instance stopped before forwarding it stayed in `received` forever - even in a single-instance deployment.**
  The whole inbound processing runs before the AS4 Receipt is returned, so such a document was never forwarded and never answered, and with the default duplicate detection a resend from C2 is rejected - the document was effectively lost.
  In every retry scheduler cycle, inbound transactions in `received` are now marked with the new status `receive_recovering`, due after the new property `recovery.grace-period.received` (default `10m`).
  Once due, the processing is resumed like a deferred verification: the document is verified again, an MLS is correlated, the document is forwarded and the positive MLS is sent.
  An inbound MLS whose correlation had already been stored before the instance stopped is now recognised when it is correlated again, instead of being forwarded as uncorrelated.
  In that case `onInboundMLSCorrelated` is fired again (at-least-once).
  Accepted risk: the verifiers run a second time, and a different verdict than in a completed first run counts.
  **BREAKING:** new status value `receive_recovering` in `EInboundStatus`.
  New methods `IInboundTransactionManager.markAllReceivedAsRecovering`, `getAllForReceiveRecovery` and `claimForReceiveRecovery`.
  See [Stale Transaction Recovery](Architecture-Overview#stale-transaction-recovery) and [#125](https://github.com/phax/phoss-ap/issues/125)
* **Fixed: no positive MLS was sent when an inbound forwarding only succeeded on a retry, after a recovery or via a replay.**
  The positive MLS was only sent after a successful forwarding in the receive path and after a resumed deferred verification.
  A document forwarded by the retry scheduler (`forward_failed`, `recovering`) or via `POST /api/ops/inbound/{sbdhInstanceID}/replay` was delivered to C4, but C2 never got an answer, which breaks MLS-1 of the Peppol Network Policy.
  This affected `mls.sending.trigger=auto` with MLS type `ALWAYS_SEND`.
  Both now send the positive MLS after a successful forwarding.
  A second MLS is impossible, because every MLS claims the MLS slot of the transaction atomically.
  The line responses for the warnings of the verification are read back from the stored verification details, so a retried document gets the same MLS as one forwarded on the first attempt.
  New method `InboundOrchestrator.forwardDocumentAndSendMls` and new method `VerificationIssue.getFromJsonOrNull`.
  See [#127](https://github.com/phax/phoss-ap/issues/127) and [#128](https://github.com/phax/phoss-ap/pull/128)
* **The inbound replay is now restricted and claims the transaction atomically.**
  `POST /api/ops/inbound/{sbdhInstanceID}/replay` now answers 409 for a transaction that is archived, that is not verified yet (`received`, `receive_recovering`, `verification_deferred`), that is being forwarded right now (`forwarding`), or whose status changed while the replay was started - e.g. because the retry scheduler claimed it first.
  Before, a replay could forward an unverified document, or deliver a document to C4 a second time in parallel with a forwarding retry.
  As a consequence, a replay is no longer a manual fallback for a transaction stuck in `received` - only the receive recovery of the retry scheduler finishes it.
  New method `IInboundTransactionManager.claimForReplay` - custom manager implementations must add it.
  See [Replay Inbound Transaction](API-Specification#post--replay-inbound-transaction) and [#127](https://github.com/phax/phoss-ap/issues/127)
* **Fixed: the AS4 send timeouts were not configurable, and the phase4-internal HTTP retry was active.**
  The keys `phase4.send.timeout.connection.ms`, `phase4.send.timeout.request.ms` and `phase4.send.timeout.response.ms` documented in `application.properties` were read by nothing, so every AS4 send ran with the phase4 Peppol defaults (connect 10 s, response 120 s) plus one phase4 retry after 10 s from the reception awareness of the default Peppol PMode - up to 270 s for one sending attempt to a C3 that does not answer.
  New properties `phase4.send.timeout.connect` (default `10s`), `phase4.send.timeout.response` (default `120s`), `phase4.send.http-retry.max-retries` and `phase4.send.http-retry.interval` (default `10s`).
  The dead keys were removed from `application.properties`; as they never had an effect, there is nothing to migrate.
  **Behaviour change:** `phase4.send.http-retry.max-retries` defaults to `0`, so the phase4-internal retry is now disabled, as the wiki had always described it.
  Every retry is done by the retry scheduler as a new sending attempt with a new AS4 Message ID, and one sending attempt takes an estimated 130 s at most with the defaults.
  Set it to `1` to restore the previous behaviour.
  New startup check `phase4-sending`: timeouts below 1 ms, negative max retries and a negative interval are errors; a warning is logged if the estimated longest sending attempt is not shorter than `recovery.grace-period.in-flight`.
  See [Sending Configuration](Configuration-Properties#sending), [#131](https://github.com/phax/phoss-ap/issues/131) and [#132](https://github.com/phax/phoss-ap/pull/132)
* **The order of the inbound and outbound document verifiers is now defined.**
  `IDocumentVerifier` has the new method `getPriority ()` (default `IDocumentVerifier.DEFAULT_PRIORITY` = `0`); verifiers are invoked ascending by priority and by ID for the same priority.
  Before, the order depended on the classpath, so e.g. a virus scan could not reliably run before the document validation.
  The bundled phorm verifier uses priority `100`, so a verifier with the default priority runs before it.
  See [Runtime Extensions](Runtime-Extensions) and [#130](https://github.com/phax/phoss-ap/issues/130)
* **Security: updated to phase4 4.9.2, which updates WSS4J to 4.0.3** and fixes [CVE-2026-115690](https://ws.apache.org/wss4j/advisories/CVE-2026-115690.txt)
* **Updated from phase4 4.8.2 to 4.9.2, which makes the AS4 inbound processing stricter:**
  * A pushed UserMessage whose `eb:MessageId` is not a valid RFC 2822 `msg-id` (e.g. whitespace only, without `@` or with embedded whitespace) is rejected with `EBMS:0009`.
    Set `phase4.incoming.strict.messageids=false` to only log a warning instead, because senders in production do not always adhere to the rule.
  * An incoming Peppol message with more than one attachment is now rejected with `EBMS:0004` before any attachment is read.
    Before, the additional attachments were ignored and a Receipt was returned.
  * The Peppol check that the decrypting certificate is provided as a BinarySecurityToken now really tests the encryption instead of the signature, as required by section 4.7 of the Peppol AS4 profile.
    Messages using another key identifier type for the encryption are rejected with `EBMS:0103`.
    `phase4.peppol.inbound.reject-on-non-compliance=false` turns both Peppol checks into a logged error.
  * An incoming message is rejected with `EBMS:0102` if a decrypted attachment cannot be written to its temporary file.
    Before, this was only logged and the incomplete file was used.
* **phase4 4.9.x also changes the outbound HTTP handling:**
  * Fixed a regression of phase4 4.8.2 (used by v0.13.3) in the SOAP Fault detection of synchronous responses with a `multipart/related` Content-Type.
    See [phax/phase4#417](https://github.com/phax/phase4/issues/417)
  * The automatic retries of Apache HttpClient are disabled.
    Before, it additionally retried once on HTTP `429` and `503`, waiting for any `Retry-After` duration without a limit - independent of `phase4.send.http-retry.max-retries`.
  * If `phase4.send.http-retry.max-retries` is set above `0`, phase4 now only retries if the request could not have reached C3 or replaying is safe, and never after a SOAP Fault with a `PERMANENT` disposition.
    See [phax/phase4#416](https://github.com/phax/phase4/issues/416)
  * **Behaviour change:** phase4 fixed the retry feasibility of failed SMP lookups, which was largely inverted.
    phoss-ap already treats an unreachable SMP and an HTTP 5xx as retryable itself, but an SMP lookup failing with an HTTP status code like `400` or `403` was retried until now and is now a permanent failure.
  * The SMP client (peppol-commons 13.2.2) limits the waiting time requested by an HTTP `Retry-After` header of an SMP to 30 seconds; if the SMP requests longer, the lookup fails instead of blocking.
* Updated to ph-web 11.5.0, which contains security fixes.
  Relevant for the AS4 servlet: the `Authorization`, `Proxy-Authorization`, `Cookie` and `Set-Cookie` header values are no longer logged, and `TRACE` requests are now answered with `405 Method Not Allowed`
* Updated to ph-db 8.5.2, which adds the property `phossap.jdbc.pooling.min-connections` for the initial and minimum idle number of pooled database connections.
  The default stays `4`.
  See [Connection Pooling](Configuration-Properties#connection-pooling)
* Updated to ddd 0.9.4, so the document details of the Peppol Logistics document types are now detected, and the ZUGFeRD 1.0 Extended Profile CustomizationID is fixed
* Updated to peppol-reporting 4.5.0.
  The TSR and EUSR are now created via the new reporting item accumulators, so the reporting items of a month are no longer all kept in memory while the report is created.
* Updated to ph-commons 12.7.1 (BouncyCastle 1.87), peppol-commons 13.2.3 and phive 12.3.0
* Updated third-party dependencies: AWS SDK 2.59.1, Flyway 13.12.2, Jackson 3.3.0, OpenTelemetry 1.68.0, Sentry 8.64.0, Apache SSHD SFTP 2.20.1 and Commons Lang 3.22.0

v0.13.3 - 2026-10-27
* **The startup configuration checks now report all problems at once.**
  Previously the start failed on the first problem, so an operator with three misconfigurations needed three restarts to find them all.
  The checks now run in two phases: one before the database is touched (configuration only) and one after the AS4 setup (key store and AP certificate).
  Every phase reports all of its findings in a single `InitializationException` and stops the start if there is at least one error.
  Migrated checks: outbound TLS trust store, `peppol.stage`, `peppol.owner.seatid`, `peppol.owner.countrycode`, the properties required by `peppol.receiver-check.mode`, the AS4 key store and private key, the Peppol AP certificate, and the retry, archival, cleanup and directory sender scheduler settings.
  The scheduler settings are now checked before the database is touched, and not only when the scheduler starts.
  The retry and archival scheduler intervals must now be at least 1 ms; before, a zero interval failed later inside the JDK `Timer`.
  `peppol.receiver-check.mode=none` is reported as a startup warning.
  Also checked before the database is touched: the database type, the storage settings (incl. the SPI provider for `storage.mode=spi`), and the forwarding modes of the primary, secondary and MLS copy forwarders including the SPI provider for mode `spi`.
  The document verifier SPIs are now loaded before the AS4 Peppol setup, so that duplicate or empty verifier IDs stop the start early.
  See [Startup Checks](Running-phoss-AP#startup-checks)
* **New startup checks - an existing configuration may no longer start:**
  * `peppol.owner.seatid` must be the subject CN of the AP certificate.
    The Seat ID is sent as the AS4 PartyId, and the Peppol AS4 profile (section 4.5) requires the PartyId to be the subject CN of the AP certificate.
    A mismatch made every message be rejected by the other APs.
  * `phase4.api.requiredtoken` must be set.
    Without it, `/api/**` was open to everybody who can reach the port.
    A token shorter than 16 characters is a warning.
    The development token from the default `application.properties` is logged as an error in the production network and as a warning in the test network - it does not prevent the start.
  * An invalid `storage.mode` is now an error.
    Before, it silently fell back to `filesystem`.
  * `phase4.endpoint.address`, if set, must be an absolute URL using `https` on port 443 (Peppol AS4 profile section 4.2).
    In the production network a violation is an error, in the test network a warning.
  * The Peppol AP certificate must not be used as the TLS server certificate.
    This can only be checked if phoss AP terminates TLS itself (`server.ssl.*`); behind a reverse proxy a warning reminds you to ensure it there.
* New SPI `IAPStartupCheckSPI` so that extensions can add their own startup checks, e.g. to validate their own configuration.
  Findings are created with `APStartupCheckError`; errors stop the start, warnings are only logged.
  `phoss-ap-dirsender` uses it for its own configuration, and `phoss-ap-extension-demo` contains an example.
  See [Runtime Extensions](Runtime-Extensions#startup-checks)
* **Fixed: an inbound document whose SBDH Instance Identifier contains a `/` could not be stored with `storage.mode=filesystem`.**
  The Instance Identifier was used unchanged as the file name, so e.g. `IM 2026/10/4807678` was treated as nested directories and storing failed with a `NoSuchFileException`.
  Now every character that is not an ASCII letter, an ASCII digit, `.`, `-` or `_` is replaced with `_`, leading dots are removed, and Windows reserved names are prefixed with `_` - the same rules as for the forwarding filename pattern.
  This also prevents a sender provided Instance Identifier like `../../x` from pointing outside of the storage directory.
  The rules are now available as `APFilenameHelper` in `phoss-ap-api`.
  See [#117](https://github.com/phax/phoss-ap/issues/117)
* Updated to ph-commons 12.5.3, which fixes the certificate revocation check.
  It affects the checks of the Peppol AP certificates (when receiving, when sending and at startup) and of the SMP response signatures.
  The configured revocation check options were never applied, so the JDK default revocation checker was used instead: in the default mode `CRL_BEFORE_OCSP` every check contacted the OCSP responder twice, although the CRL was already cached.
  **`peppol.revocation.soft-fail=true` is only effective since this version** - before, an undeterminable revocation status always failed the check.
  If no CRL can be obtained via the CRL cache, the JDK now downloads the CRL from the distribution point itself.
  That download does not use the Peppol CRL HTTP client settings, but it does use the configured outbound proxy, which is installed as the JVM wide default `ProxySelector`.
  The `ocsp.enable` Java Security property no longer has any effect on the revocation check.
  See [phax/ph-commons#62](https://github.com/phax/ph-commons/pull/62)

v0.13.2 - 2026-10-22
* The HTTP forwarding modes `http_post_sync` and `http_post_async` now send the phoss-ap transaction ID in the new header `X-phoss-AP-Transaction-ID`, next to `X-SBDH-Instance-ID`.
  Unlike the SBDH Instance ID it is unique per transaction, so the Receiver Backend no longer needs a REST lookup to correlate a forwarded document.
  The value stays the same for all retries and replays of a transaction.
  See [#105](https://github.com/phax/phoss-ap/issues/105)
* **Fixed: the `MLS_TYPE` of an inbound SBDH was ignored.**
  Every received document got the MLS type configured in `mls.type`, so a C2 asking for `ALWAYS_SEND` did not get a positive MLS if the AP was configured with `FAILURE_ONLY`, and vice versa.
  Now the `MLS_TYPE` of the received SBDH applies; if it is missing or invalid, `FAILURE_ONLY` is used.
  The property `mls.type` is only used for outbound documents.
  See [#110](https://github.com/phax/phoss-ap/issues/110)
* **Fixed: with `mls.sending.trigger=api` an inbound transaction could be archived before its MLS was sent.**
  A forwarded business document waits with an empty MLS response code until the Receiver Backend calls `POST /api/mls/send` or the MLS watchdog sends the fallback MLS after `mls.sending.api.timeout`.
  If the archival scheduler ran during that wait, the transaction moved to the archive table, where neither `/api/mls/send` (404) nor the watchdog could find it - so no MLS was ever sent.
  Now the archival skips such documents while the MLS watchdog is active (`mls.sending.trigger=api` and `mls.sending.enabled=true`), using the same criteria as the watchdog.
  They are archived on the next run after their MLS was recorded.
  Documents that never wait for an MLS (MLS type `failure_only`, inbound MLS and MLR, rejected by the verification) are archived as before, and so is everything in the other modes.
  **API change:** `IInboundTransactionManager.getAllForArchival` got a second parameter `boolean bExcludeMlsPending`.
  See [#111](https://github.com/phax/phoss-ap/issues/111) and [#112](https://github.com/phax/phoss-ap/pull/112) - thx @DominikBrandys
* **Security: the Docker image now blocks the 16 compromised eMudhra intermediate CA certificates.**
  The private keys of 8 eMudhra intermediate CAs were compromised, and each of them is also cross-signed by Sectigo's AAA Certificate Services, which is still trusted by the JDK.
  The Java runtime does not check revocation by default, so outbound HTTPS connections relying on the JDK trust store could accept forged certificates.
  The `Dockerfile` now appends the SHA-256 hashes of all 16 certificates to the JDK `blocked.certs` file; the list is kept in `docker/emudhra-blocked-certs.txt`.
  The step is skipped if the base image already contains the entries.
  The Peppol AS4 and SMP trust stores do not contain these certificates and are not affected.
  Existing deployments must pull the new image, or add the hashes to the `blocked.certs` file of their own JDK.
  See [#115](https://github.com/phax/phoss-ap/issues/115) - thx @PontusPaulsson

v0.13.1 - 2026-10-02
* **Fixed: outbound transactions failing in the SMP lookup were retried forever, ignoring `retry.sending.max-attempts`.**
  The maximum number of attempts was only checked for failures of the AS4 transmission.
  A transaction that never got past the SMP lookup - e.g. because the SMP is unreachable or signs its responses with an untrusted certificate - stayed in status `failed` with an ever growing `attempt_count`.
  The same applied to transactions that hit an open circuit breaker for longer than `circuit-breaker.defer-max-duration`: from then on the attempts were counted, but never limited.
  All of them now end as `permanently_failed` once `retry.sending.max-attempts` is reached, and `onOutboundPermanentSendingFailure` is invoked.
  Unchanged: an MLS response whose (default SPID) receiver is not registered in the SMP is still retried without limit, as required by PNP rule MLS-4.
* **The outbound transaction `error_details` now contain the real reason of a failed SMP lookup or AS4 transmission.**
  Previously only the outermost exception message was stored, e.g. `Failed to resolve SMP endpoint (...)`.
  Now the messages of all causes are appended as `. Technical details: <SimpleClassName>: <message> - <SimpleClassName>: <message>`, so that for example the untrusted SMP signing certificate is visible without looking into the sending report.
* **The phorm document verification now uses the `phorm-client` library instead of its own HTTP and JSON code.**
  `PhormDocumentVerifier` talked to the verification service with a hand written `HttpPost`, parsed the answer with `JsonReader` and converted it with `PhiveJsonHelper`.
  All of that moved into **`com.helger:phorm-client` 1.0.0**, and the verifier keeps only what is specific to the AP: deciding whether a document goes to the regular `dd_and_validate` API or - for a Factur-X style non-XML payload - to the hybrid PDF API, extracting that PDF from the SBDH `BinaryContent` element, and mapping the phive findings to `VerificationIssue`s.
  Three defects of the hand written code are fixed by the move.
  A **rejected `X-Token`** (HTTP 403) was reported as *"Failed to parse Phorm response as JSON"*, because the check only ever tried to read the body as a phive result; it is now named as what it is.
  A **400 with a `text/plain` body** - what phorm answers for a payload that is not XML or an unresolvable VESID - lost that body entirely; it is now carried in the logged message.
  And the **response charset** was assumed instead of being taken from the `Content-Type` header.
  The verifier also distinguishes the three failure modes the client reports - a faulty request, an unavailable service and an unusable answer - which is what the `EVerificationFailMode` handling has always needed.
  A document is still never rejected because the verification service itself did not work.
* **The verification service is no longer contacted with a fresh connection pool per document.**
  Every call created and closed its own `HttpClientManager`, so every single inbound and outbound document paid a full TCP and TLS handshake.
  A process wide `PhormClient` is now shared by all verifications, in the same way `SMPClientManager` already shares one for the SMP queries.
  It is rebuilt when `verification.phorm.url` or `verification.phorm.token` changes, so a configuration change is never masked by a cached client.
  The document is streamed to phorm as before - `phorm-client` takes the payload as an `IHasInputStream`, so a large document is not read into memory to be sent.
  A document verifier may now implement `AutoCloseable` to release such a resource; `APCoreMetaManager.shutdown ()` closes every loaded verifier that does.
  Nothing changes for a verifier that does not.
* Requires **ddd 0.9.0** (was 0.8.10): `phorm-client` depends on the new `ddd-model` artifact, which carries `DocumentDetails` since the ddd 0.9.0 split, so keeping 0.8.10 would put that class on the classpath twice.
  `com.helger:ddd` itself is unchanged for its users.
* **Updated to phase4 4.8.0, which contains security relevant fixes:**
  * Updated to WSS4J 4.0.2 - fixes [CVE-2026-89238](https://github.com/advisories/GHSA-wm7f-562f-9g52)
  * The Peppol inbound message handling now compares the AS4 `CollaborationInfo/Service`, `CollaborationInfo/Service/@type` and `CollaborationInfo/Action` against the Process Identifier and the Document Type Identifier of the SBDH, as mandated by section 4.6 of the Peppol AS4 profile.
    A mismatch currently only emits a warning - in one of the next phase4 versions it will be elevated to an error that rejects the message
  * The new phase4 configuration property `phase4.incoming.security.enforcepmode` (default `false`) can be set in the AP configuration.
    If enabled, an incoming UserMessage must be signed and encrypted if the effective PMode leg defines a signature respectively an encryption algorithm - which the Peppol PMode does.
    Otherwise it is rejected with `EBMS:0103` (Policy Noncompliance) before it reaches the AP
  * Fixed the size of the encryption session key, which did not follow the configured encryption algorithm, so messages labelled as AES-256 were effectively encrypted with a 128-bit key.
    Peppol mandates AES-128-GCM, so the Peppol traffic of the AP was not affected
  * The PMode setting `ReceptionAwareness.DuplicateDetection` is now honoured for incoming messages.
    The default behaviour is unchanged
  * The sending report now contains the details of the TLS connection to C3 as `connection` (JSON) respectively `Connection` (XML), also in case of success
* Updated dependencies:
  * peppol-commons 13.1.0 → 13.1.1
  * AWS SDK 2.55.3 → 2.55.8
  * Apache Commons Lang 3.20.0 → 3.21.0
  * Flyway 13.7.0 → 13.8.1
  * H2 2.5.250 → 2.5.252
  * Apache MINA sshd-sftp 2.19.0 → 2.20.0

v0.13.0 - 2026-09-24
* **Fixed: starting with `otel.enabled=true` failed with `IllegalStateException: GlobalOpenTelemetry.set has already been called`** (issue #102).
  The first `GlobalOpenTelemetry.get ()` of a JVM permanently installs the official **no-op** instance as the global one, and every later `GlobalOpenTelemetry.set (...)` then throws.
  Up to 0.12.0 the SDK was installed by `OtelConfig` on the `ApplicationStartedEvent` - which fires *after* the context refresh - while the Flyway migration runs *during* the refresh, when the AS4 servlet bean is created, and is wrapped in a telemetry span by `ph-db-flyway`.
  So the no-op was always registered first and the AP could not start at all with OpenTelemetry enabled.
  `OtelConfig` is replaced by **`OtelBootstrapInitializer`**, an `ApplicationContextInitializer` registered in `META-INF/spring.factories`.
  Those run after the environment is prepared but **before the first bean is created**, so the SDK is now in place before anything can take a span.
  The same `otel.enabled` property and the same autoconfigure-based configuration apply - nothing changes for an existing deployment except that it starts.
  Resetting the global with `GlobalOpenTelemetry.resetForTest ()` is deliberately **not** used as the fix.
  It makes the startup succeed, but the ph-telemetry OTel bindings used to cache the tracer and the meter they resolved from `GlobalOpenTelemetry` on first use, so every span would silently stay a no-op for the lifetime of the JVM - and on an agent-instrumented deployment it would discard the agent's own SDK.
  The other half of the defect was fixed in the library instead, in **ph-telemetry 1.1.1**: `OtelTelemetryTracerSPI` and `OtelTelemetryMeterSPI` now resolve via `GlobalOpenTelemetry.getOrNoop ()` - the API that OpenTelemetry documents for instrumentation and that has no side effect on the global slot - and only cache the result once an instance is really registered.
  Taking a span before the SDK bootstrap can therefore no longer break that bootstrap, and no longer pins the no-op forever.
  The two fixes are independent: the library one makes an early span harmless, and the initializer makes it actually recorded.
  The SDK is now built **without** `setResultAsGlobal ()` and registered in a separate, guarded step.
  If a global instance is already present - realistically only when the **OpenTelemetry Java Agent** is attached - the AP keeps it, shuts down the SDK it just built and logs a warning, instead of aborting the startup and leaking the built SDK.
  With the agent, set `otel.enabled=false`.
  New: `OtelBootstrapInitializer` with the constant `CONFIG_KEY_OTEL_ENABLED`; **removed**: `OtelConfig`.
* **The circuit breakers no longer suspend healthy SMPs, and a suspension no longer burns retry attempts.**
  Operators saw outbound transactions fail with `SMP access limited by Circuit Breaker 'smp$<host>'`, always for the same large SMPs, while the SMP operators saw no failed requests at all - and changing the `circuit-breaker.*` properties had no visible effect.
  Four independent defects contributed to that.
  **A permit acquired in the half-open state was never released if a `RuntimeException` occurred.**
  Failsafe releases such a permit only in `recordSuccess` / `recordFailure`; there is no timeout.
  With the default `circuit-breaker.half-open-max-attempts=1` a single leak therefore left the circuit breaker stuck in `HALF_OPEN` forever: every call rejected, no further state change event in the log, and no way out but a restart - which is also why changing the properties appeared to do nothing.
  All three usages - the SMP lookup, the AS4 sending and the inbound forwarding - now record exactly one result for every acquired permit on every code path, including the "no document forwarder configured" branch that returned without recording anything at all.
  **"The receiver is not registered" counted as an SMP failure.**
  Every `Phase4Exception` from the lookup called `recordFailure`, so five lookups for unregistered receivers in a row suspended a large SMP for all of its participants.
  The new `SmpLookupFailureClassifier` tells a negative answer (HTTP 404, or no endpoint matching the process and transport profile) from a real infrastructure failure (connection failure, connect or read timeout, unknown host, HTTP 5xx, unparsable or badly signed response).
  A negative answer now records a **success** - the SMP answered, that is a valid answer - and reports the receiver as not registered.
  With the current phase4 version those two cases can only be recognised by their exception message, because both arrive as a cause-less `Phase4SMPException` with `retryFeasible=true`; the string matching is isolated in the classifier, marked with a TODO and covered by tests using the exact current messages.
  **An SMP timeout permanently failed the transaction.** phase4 classifies `SMPClientSMPUnavailableException` and `SMPClientHttpException` as "retry not feasible", because neither matches its list of retryable exceptions - so a read timeout against a busy SMP did not lead to a retry but straight to `permanently_failed`.
  The classifier now overrides the retry decision for both of the cases above: a negative answer is never retried against the same SMP, an infrastructure failure always is, independent of what `isRetryFeasible ()` says.
  This also fixes the MLS SPOG section 5.4 fallback in both directions: an unreachable custom MLS_TO receiver now correctly falls back to the default SPID receiver, and a transient SMP problem no longer triggers that fallback.
  **A rejection consumed a retry attempt.**
  A lookup or a send that the circuit breaker rejects never reaches the remote system, but it still incremented `attempt_count` and wrote a failed attempt row - so a transaction could reach `permanently_failed` without a single real attempt, and the inflated count made the first real AS4 error permanent.
  The outbound direction now does what the inbound forwarder already did: no attempt row, unchanged `attempt_count`, and `next_retry_dt` set to `now + max (remaining open duration, retry scheduler interval)`, so the retry happens as soon as the circuit breaker may grant a permit again.
  The rejection stays visible in `error_details` and in the sending report.
  The new property **`circuit-breaker.defer-max-duration`** (default `12h`) caps this: an older transaction falls back to the regular attempt counting, so a permanently unreachable SMP or AP cannot defer a transaction forever.
  **No database migration is needed** - `updateStatusAndRetry` already takes the attempt count as a parameter.
* **Circuit breaker rejections now say what is wrong and for how long.**
  Instead of `SMP access limited by Circuit Breaker 'smp$https://...'`, the log, the transaction `error_details` and the sending report carry e.g. `SMP access to 'https://smp.example.org' suspended by circuit breaker (state OPEN since 2026-09-14T10:12:03Z, 42s remaining) after 5 failures; last failure: SocketTimeoutException: Read timed out after 10000 ms`.
  `CircuitBreakerManager` tracks per key when the circuit breaker was opened and what the last failure was; the new `recordFailure (String, Throwable)` overload carries the cause (the old signature is kept), stored as the simple exception class name plus its message and truncated to 200 characters.
  `onOpen` moved from INFO to **WARN** and includes the last failure cause; `onHalfOpen` and `onClose` stay at INFO.
* **The failure thresholding can be made tolerant of short load peaks.**
  Five *consecutive* failures - the default - are easily reached while an otherwise healthy SMP is under load.
  Three new optional properties are added, all unset by default so that nothing changes unless they are configured: **`circuit-breaker.failure-executions`** measures the threshold over the last N executions instead of requiring the failures to be consecutive, **`circuit-breaker.failure-period`** measures it over a rolling time window, and **`circuit-breaker.failure-rate`** turns the absolute count into a failure rate in percent.
  Note that the first two **alone make the circuit breaker more sensitive, not less**, precisely because the failures no longer have to be consecutive - only the failure rate tolerates isolated failures.
  A tolerant configuration is `circuit-breaker.failure-rate=50`, `circuit-breaker.failure-executions=20`, `circuit-breaker.failure-period=5m`: open only if at least half of the last 20 or more executions within 5 minutes failed.
  An invalid combination is logged as an error and falls back to the consecutive-failure default, because a circuit breaker that cannot be built would take the whole sending down.
* **The SMP timeouts are configurable**, via the new **`peppol.smp.timeout.connect`** (default `5s`) and **`peppol.smp.timeout.response`** (default `10s`).
  Both defaults equal the values that were in effect before: `SMPClientManager` builds the shared `HttpClientManager` from a plain `SMPHttpClientSettings`, and because that shared manager takes precedence over the per-client settings, the `HttpClientSettings` defaults were the only timeouts an SMP query ever used - there was no way to change them.
  Raising the response timeout is the direct lever against an SMP circuit breaker that opens because of a slow, but working, SMP.
* **Circuit breakers are observable and resettable at runtime.**
  `GET /api/ops/circuit-breakers` lists every circuit breaker that was used at least once with its key, state, open-since timestamp, remaining delay, failure count and last failure cause; `POST /api/ops/circuit-breakers/{circuitKey}/reset` forgets a single one, so that the next call creates a new, closed one from the current configuration.
  That is also the way to apply a changed `circuit-breaker.*` property without a restart, because the configuration is only read when a circuit breaker is created.
  Both are part of the existing API token protected Operations API.
  Two new counters, both tagged with `phoss.ap.circuit_breaker.key` and `phoss.ap.circuit_breaker.state`: **`phoss.ap.circuit_breaker.rejections`** and **`phoss.ap.circuit_breaker.state_changes`**.
  The circuit breaker key is a deliberate exception to the "no high cardinality attributes on metrics" rule - it is bounded by the number of SMPs and remote APs this AP talks to, and without it the counters are not actionable.
  New: the code list `ECircuitBreakerState` (`closed` / `open` / `half_open`), the record `CircuitBreakerInfo`, the DTO `CircuitBreakerResponse`, `CircuitBreakerManager.getAllInfos ()`, `reset (String)`, `getRemainingDelay (String)` and `recordFailure (String, Throwable)`, the lookup state `CIRCUIT_OPEN`, the properties `APConfigurationProperties.CIRCUIT_BREAKER_DEFER_MAX_DURATION`, `CIRCUIT_BREAKER_FAILURE_EXECUTIONS`, `CIRCUIT_BREAKER_FAILURE_PERIOD`, `CIRCUIT_BREAKER_FAILURE_RATE`, `PEPPOL_SMP_TIMEOUT_CONNECT` and `PEPPOL_SMP_TIMEOUT_RESPONSE` with the matching `APCoreConfig` accessors, and the constants `CPhossAPOtel.METRIC_CIRCUIT_BREAKER_REJECTIONS`, `METRIC_CIRCUIT_BREAKER_STATE_CHANGES`, `ATTR_CIRCUIT_BREAKER_KEY` and `ATTR_CIRCUIT_BREAKER_STATE`.
* **The positive MLS can now be triggered by the Receiver Backend instead of by the successful forwarding**, via the new `mls.sending.trigger` property (issue #76).
  For a C3 that forwards to a middleware in front of C4 - the normal deployment, not the exception - the AP has always equated "the forwarding HTTP call returned 2xx" with "the document was delivered", and sent the MLS `AP` at that moment.
  In such a setup that MLS states a fact that has not happened yet: the middleware accepted the document, the delivery to C4 is still pending, and a later failure between middleware and C4 can no longer be reported at all, because the MLS for that message is already closed.
  The party that knows when the document reached C4 is the backend, and the AP already offers exactly this handshake for Peppol Reporting via `POST /api/inbound/report` - only the MLS counterpart was missing.
  The property is deliberately separate from `mls.type`, which maps 1:1 onto the Peppol enum `EPeppolMLSType` and should keep doing so - the trigger is an implementation concern of this AP, not a Peppol concept.
  `auto` (default) sends the positive MLS immediately after the successful forwarding, byte for byte the behaviour of all versions before 0.13.0; `api` defers it until the backend calls the new endpoint.
  **Only the success path is deferred.**
  The negative MLS (`RE`) of a failed inbound verification and the acknowledging MLS (`AB`) after exhausted forwarding retries are always sent automatically - in both cases the document never reached the backend, so the backend cannot report anything about it.
  Note that delaying the forwarding response until C4 confirms is *not* an alternative to this mode: the forwarding runs synchronously inside the AS4 request, so a pending HTTP response means no AS4 Receipt for C2 and therefore a retransmission.
  The new endpoint **`POST /api/mls/send`** takes the SBDH Instance Identifier plus the MLS status to report - `AP`, `AB` or `RE`, with an optional response text and any number of issues, which are mandatory for `RE` and optional for the positive codes, since MLS allows line responses there as well.
  It is secured by the existing API token filter and documented in the OpenAPI output.
  The answers are `200` with the status `sent` (or `recorded`, if `mls.type=FAILURE_ONLY` suppressed a positive MLS - unchanged semantics), `400` for an invalid body, `404` for an unknown SBDH Instance Identifier, `409` if an MLS was already determined for the transaction, `422` for an inbound MLS or MLR document and for a transaction that is not in the status `forwarded` - the backend can only have an outcome for a document that actually reached it - `500` if the MLS could not be created and `503` if `mls.sending.enabled=false`.
  The endpoint is not limited to the trigger mode `api`: in `auto` mode it works as well, as long as no MLS was determined yet, which is what lets a backend report an `RE` for a document it received but cannot process.
  The endpoint returns **as soon as the outbound MLS transaction is persisted**, and names its ID in the response message; the AS4 transmission and its retries then run in the background through the normal outbound path.
  That required splitting the MLS creation from the MLS sending: the new `MlsHandler.createInboundResultMls (...)` returns the new `MlsCreationResult`, and `MlsHandler.sendCreatedMlsAsync (...)` puts the transmission on the worker pool.
  `MlsHandler.triggerSendingInboundResultMls (...)` is unchanged in signature and behaviour - it is now the composition of both - so the three call sites in the receive path and their telemetry are untouched.
  A silent backend must not push the AP out of MLS-1 compliance - 99.5 % of all MLS responses within 20 minutes, measured from the reception of the business document - so the trigger mode `api` adds a **watchdog** to the retry scheduler cycle: every transaction in status `forwarded` without an `mls_response_code` whose `as4_timestamp` is older than `mls.sending.api.timeout` is answered with `mls.sending.api.timeout.code`.
  The default timeout is **`5m`** and not the 15 minutes originally proposed in the issue, because the fallback MLS still has to be built, sent and possibly retried inside the remaining SLA budget; whoever raises it takes on that risk.
  The default fallback code is `AB`, the semantically correct one - the document was accepted, the delivery was never confirmed - and `RE` is rejected as a value, because a rejection is a statement only the backend can make.
  The window is deliberately measured from the **reception** of the document and not from its forwarding, because that is where the MLS-1 clock starts.
  Anchoring on `completed_dt` would add the forwarding duration on top of the SLA budget instead of consuming it from it - a document that only reached C4 after 15 minutes of forwarding retries would then be answered at minute 20 at the earliest, and no configuration of the timeout could prevent that.
  A slow forwarding now shortens the window of the backend, and in the extreme case the fallback goes out with the first cycle after the forwarding, which is the correct answer when there is no budget left.
  A transaction with `mls.type=FAILURE_ONLY` is **excluded from the watchdog**.
  It never gets a positive MLS at all, so the fallback would put nothing on the wire and only record a response code - which would then block the `RE` the backend may still want to report for it.
  With `FAILURE_ONLY` the backend therefore keeps its window open indefinitely, exactly as in the trigger mode `auto`.
  **Exactly one MLS per business document is now enforced atomically.**
  Five parties can want to answer the same inbound transaction - the receive path after a successful forwarding, the exhausted forwarding retries, the verification rejection, the watchdog and the Receiver Backend - and they all create their MLS through the same method, which now **claims the MLS slot before it builds anything**: `UPDATE ... SET mls_response_code=? WHERE id=? AND mls_response_code IS NULL`.
  The first writer wins and every later one is told that the MLS is already decided.
  A check of the current response code could not do this: the transaction the receive path works with is a snapshot read *before* the forwarding call, so an outcome the backend reported in the meantime is not visible in it.
  The case that made this necessary: the middleware receives and processes the document but the HTTP response is lost, the AP goes to `forward_failed` and schedules a retry, the backend reports the outcome through the endpoint, and the exhausted retries would then send a second, contradicting MLS.
  A claim whose creation then fails is given back, so a later attempt can still answer C2 - and a response code that already belongs to a real MLS outbound transaction can never be erased by that.
  Both the endpoint and the watchdog honour the 0.12.0 rule that a document forwarded despite a verification rejection gets **exactly one** MLS, namely the `RE` of that rejection, and neither of them ever answers an inbound MLS or MLR.
  No database migration is needed - the existing `status`, `completed_dt`, `mls_response_code` and `verification_result` columns carry everything the watchdog selection needs - and `GET /api/mls/missing` already lists the transactions waiting for an API triggered MLS, so the backlog is observable without a new endpoint.
  New: the code list `EMlsSendingTrigger` (`auto` / `api`), the constants `APConfigurationProperties.MLS_SENDING_TRIGGER`, `MLS_SENDING_API_TIMEOUT` (+ `_DEFAULT`) and `MLS_SENDING_API_TIMEOUT_CODE`, the accessors `APCoreConfig.getMlsSendingTrigger ()`, `getMlsSendingApiTimeout ()` and `getMlsSendingApiTimeoutResponseCode ()`, the DTOs `MlsSendRequest` and `MlsSendIssue`, the manager methods `IInboundTransactionManager.getAllForMlsApiTimeout (int, OffsetDateTime)`, `claimMlsResponseCode (String, EPeppolMLSResponseCode)` and `releaseMlsResponseCodeClaim (String)`, the record `MlsCreationResult` - with the outcome `alreadyDetermined (...)` next to `created (...)`, `suppressed (...)` and `failure (...)` - and the scheduler telemetry name `mls-fallback` on the `phoss.ap.scheduler.cycle` span.
  `InboundOrchestrator.isMlsSuppressedAfterRejection (IInboundTransaction)` widened from package visibility to `public`, because the endpoint and the watchdog need the same verdict as the receive path.
* **Configured participant IDs can now be excluded from Peppol Reporting**, via the new `peppol.reporting.exclude.participant-ids` property (issue #73).
  Synthetic monitoring transactions - a daily automated end-to-end health check that is sent through the real Peppol network, with real document types and real participant IDs, so that SMP lookup, AS4 transport, validation and forwarding are all covered - ended up in the `reporting` database like any other transaction, and therefore in the monthly TSR and EUSR.
  The property takes a comma separated list of participant identifiers, each of them either URI encoded (`iso6523-actorid-upis::9915:test`) or in the default scheme notation (`9915:test`).
  A transaction is excluded if the configured identifier matches the **sender or the receiver**, in the inbound as well as in the outbound direction, so a monitoring participant is treated the same no matter which side it is on.
  The comparison is done on parsed identifiers and therefore respects the scheme specific case sensitivity - it is not a string comparison.
  A matching transaction is **not** stored in the Peppol Reporting backend and gets the new reporting status `excluded` instead of `reported`, so that the skip stays visible in the transaction table and via the status API.
  Archival treats `excluded` exactly like `reported`, so such a transaction is archived normally.
  An excluded inbound transaction is closed with `excluded` even if **no C4 country code could be determined** - the country code is only needed for the EUSR entry that is not written anyway.
  Such a transaction therefore no longer shows up in `GET /api/inbound/missing-c4-country-code` and no longer waits for an asynchronous C4 country code report before it can be archived.
  This is **opt-in** - nothing is excluded unless the property is set.
  The effective list is logged once at startup, and a value that cannot be parsed as a participant identifier is logged as an error once and ignored - meaning matching transactions are counted, which is the safe direction.
  **Note:** Peppol Network Reporting is meant to cover every transaction exchanged over the Peppol network, and a synthetic monitoring transaction is real network traffic.
  Excluding it is a deliberate deviation that the operator of the AP owns.
  New: `APConfigurationProperties.PEPPOL_REPORTING_EXCLUDE_PARTICIPANT_IDS`, `APCoreConfig.getPeppolReportingExcludedParticipantIDs ()`, `APPeppolReportingHelper.getAllExcludedParticipantIDs ()` and the code list value `EReportingStatus.EXCLUDED`.
* Updated dependencies:
  * ph-telemetry 1.1.0 → 1.1.1 (the OpenTelemetry bindings no longer claim the global `OpenTelemetry` slot when a span is taken before the SDK bootstrap, and no longer cache the no-op tracer / meter forever - see issue #102 above)

v0.12.0 - 2026-09-02
* **Every verifier and every document forwarder now has its own ID** (issue #80).
  `IDocumentVerifier` and `IDocumentForwarder` extend `IHasID <String>` now, so `getID ()` must be implemented by every verifier and every forwarder.
  Contrary to the existing `IDocumentVerifier.getVerifierName ()` - which is a human readable name that defaults to the local class name - the ID is a short, stable, machine readable identifier that is meant to end up in dashboards and alerting rules, so it should not change between releases.
  The IDs are checked for uniqueness at startup: verifier IDs must be unique over all inbound and all outbound verifiers, and forwarder provider IDs must be unique over all providers.
  A duplicate or an empty ID aborts the startup with an `InitializationException`.
  A verifier class that implements both the inbound and the outbound SPI - like the bundled phorm verifier - is loaded once per SPI and therefore contributes the same ID twice; that is explicitly not treated as a duplicate.
  The bundled verifier uses the ID `phorm` (`PhormDocumentVerifier.VERIFIER_ID`), and the built-in forwarders use the ID of their `EForwardingMode` - `http_post_sync`, `http_post_async`, `s3_link`, `sftp` and `filesystem`.
  A forwarder created by an `IDocumentForwarderProviderSPI` uses the ID of that provider.
  **Incompatible change**: `IInboundDocumentVerifierSPI` and `IOutboundDocumentVerifierSPI` are no longer functional interfaces, because of the second abstract method.
  That is irrelevant for real implementations - a `ServiceLoader` SPI must be a class with a public no-argument constructor anyway - but a lambda used in a test must become an anonymous class.
* The IDs are included in the telemetry, via the two new attributes `phoss.ap.verifier.id` (`CPhossAPOtel.ATTR_VERIFIER_ID`) and `phoss.ap.forwarder.id` (`CPhossAPOtel.ATTR_FORWARDER_ID`).
  The verifier ID is set on the `phoss.ap.verification` span of the inbound and of the outbound direction whenever a verifier rejected the document or was unavailable - a passed verification has no single responsible verifier and therefore no ID.
  It is carried there by the new `verifierID` component of the `VerifierResult` record, which is also available to every `IAPNotificationHandlerSPI`.
  The forwarder ID is set on the `phoss.ap.forwarder.dispatch` span, next to the existing `phoss.ap.forwarder.type`.
  The type keeps naming the kind of forwarder, so existing dashboards continue to work, whereas the ID identifies the concrete forwarder - which is what tells two forwarders provided via SPI apart.
* A configured outbound HTTP proxy is now also installed as the **JVM wide default `ProxySelector`** at startup, via the new method `APBasicConfig.installGlobalProxySelector ()`.
  Only the connections made through Apache HttpClient used the configured proxy so far.
  The certificate revocation check that the JSSE PKIX trust manager performs during a TLS handshake - SMP lookups as well as AS4 sending - downloads the CRL and contacts the OCSP responder through the JDK internal `URLConnection` instead, and that code path only honours the default `ProxySelector`.
  In a network where outbound traffic is only possible through a proxy, the TLS handshake therefore stalled on the CRL download and eventually failed with a `CertPathValidatorException`, even though the proxy was configured correctly.
  The proxy is derived from the existing `http.proxy.*` properties, so no new configuration is needed.
  Nothing is installed if no proxy host and port are configured, or if `http.proxy.enabled` is explicitly `false`.
  `http.proxy.nonProxyHosts` is honoured with the same exact-host-name matching as for the Apache HttpClient connections, and if `http.proxy.username` is set, the credentials are registered as the JVM default `Authenticator` for proxy authentication requests only.
* A **document that failed the inbound verification can now optionally still be forwarded to C4**, controlled by the new `verification.inbound.rejection-forwarding` property (issue #82).
  A verification failure used to be a dead end: the document was never forwarded and only C2 learned about it via the negative MLS.
  The UAE Peppol DCTCE / TDD-TDS model needs the opposite - C3 must be able to act on an invoice that failed the content validation, by generating a Tax Data Summary instead of a Tax Data Document, which means the failed document has to reach C4 while the rejection stays recorded.
  The property is deliberately an enum and not a boolean, following the `verification.verifier-fail-mode` idiom, so the delivery strength is selectable without adding a second key later:
  `none` (default) never forwards the document and ends in status `rejected` - byte-for-byte the pre-0.12.0 behaviour;
  `best-effort` dispatches a fire-and-forget copy to the primary and to all secondary forwarders and still ends in status `rejected`, without a forwarding attempt row and without any retry;
  `retry` runs the document through the regular forwarding state machine including the retries, so the transaction ends in `forwarded` or `permanently_failed` while `verification_result` stays `rejected`.
  This is **opt-in** - nothing changes unless the property is set.
  The mode applies to every rejection verdict, so also to a document rejected because a verifier was unavailable and the fail mode is `closed`, and to one whose `verification.deferred.max-duration` was exceeded.
  In the forwarding modes C2 receives **exactly one** MLS, namely the `RE` of the rejection: the positive `AP` / `AB` after a successful forwarding and the `acknowledging` MLS on exhausted retries are both suppressed.
  The suppression is derived from the persisted `verification_result` and not from a call parameter, so `forwardDocument (...)` keeps its signature and the retry scheduler and the operations endpoint behave exactly like the initial receive path.
  In mode `retry` a successfully forwarded rejected document **is** counted for Peppol Reporting, as any other forwarded document - the document was received over the Peppol network.
  Enabling that mode therefore moves the reported TSR figures upwards.
  `POST /api/ops/inbound/{sbdhInstanceID}/reverify-and-forward` is deliberately **not** widened: it still only accepts transactions in status `verification_deferred`, so a rejected document stays terminal for the operator API.
  In mode `retry` it ends in `forwarded` or `permanently_failed` anyway, and a deliberate re-delivery is still possible via the replay endpoint.
  New code list `EVerificationRejectionForwarding` (`none` / `best-effort` / `retry`) with the constant `APConfigurationProperties.VERIFICATION_INBOUND_REJECTION_FORWARDING` and the accessor `APCoreConfig.getVerificationRejectionForwarding ()`.
  An unsupported value falls back to `none` with a single warning, as for the fail mode.
  The `best-effort` dispatch emits the new OpenTelemetry span `phoss.ap.inbound.forward.rejected`, one per forwarder, with the attribute `phoss.ap.forwarder.index` - the same shape as the existing secondary forwarder span.
* **A copy of every MLS this AP generates itself can now be forwarded to C4** (issue #85), controlled by the new `forwarding.mls-copy.enabled` property.
  The asymmetry was easy to miss: an MLS *received* from another AP is forwarded to C4 like any other inbound document, but the `AP` / `AB` / `RE` that this AP sends back to C2 never left the AP.
  The payload has always existed on disk - `MlsHandler` stores it as a bare `ApplicationResponse` and links it via `inbound_transaction.mls_outbound_transaction_id` - it is exactly the input a Tax Data Summary builder needs, only the dispatch was missing.
  The sink is deliberately configured separately from the primary forwarder, because a reporting integration is normally not the same endpoint as the invoice inbox.
  It supports every `EForwardingMode` including `spi` under the `forwarding.mls-copy.` prefix; if no `forwarding.mls-copy.mode` is set, the whole primary forwarder configuration is reused, so `forwarding.mls-copy.enabled=true` alone is a valid setup.
  This is **opt-in** - disabled by default, with no configuration required and no log output at all in that case.
  The dispatch is fire-and-forget from the moment the outbound MLS transaction is created, so a failing sink affects neither the MLS sending to C2 nor the inbound transaction status, and is never retried.
  Note that the copy is therefore the MLS that was *generated*, not proof that C2 received it.
  The payload is the bare `ApplicationResponse` and deliberately **not** wrapped in an SBDH: the AP never materializes an SBD itself - phase4 adds the envelope during the AS4 transmission - so wrapping would mean generating and storing a second document per MLS.
  A consumer that handles received and sent MLS documents alike distinguishes them by `EForwardableKind` (`inbound-mls` versus `outbound-mls-copy`).
  For the same reason no metadata JSON sidecar is written for a copy.
  New: `APConfigurationProperties.FORWARDING_MLS_COPY_ENABLED` / `FORWARDING_MLS_COPY_MODE` / `FORWARDING_MLS_COPY_PREFIX`, `APCoreMetaManager.getMlsCopyForwarderOrNull ()`, `ForwardableDocument.fromOutboundMlsCopy (IOutboundTransaction)` and the OpenTelemetry span `phoss.ap.mls.forward.copy`.
* **The name under which a forwarded document is stored is configurable**, for the `sftp`, the `filesystem` and the `s3_link` forwarding (issue #90, PR #91).
  A downstream routing service that picks the documents up from a shared landing directory usually routes them by the receiver participant ID.
  Doing so meant opening every XML payload or reading the metadata sidecar, only because the name was hard-wired - `yyyyMMddHHmmss_(Incoming ID)` for SFTP, the SBDH Instance Identifier for the filesystem and for S3.
  The new properties `forwarding.sftp.filename-pattern`, `forwarding.filesystem.filename-pattern` and `forwarding.s3.filename-pattern` support the placeholders `{datetime}`, `{incoming-id}`, `{sbdh-instance-id}`, `{receiver-id}`, `{receiver-value}`, `{sender-id}`, `{sender-value}`, `{doctype-id}` and `{process-id}`.
  Note that only the `{name}` syntax works: `${name}` is the variable syntax of the configuration itself - such a value is replaced before the forwarder ever sees it - and is therefore rejected at startup with a dedicated error message.
  The resolved value is the base name, so the `.xml` of the document and the `.json` of the optional metadata sidecar are appended to it - and in the `per-transaction` filesystem layout it is the name of the subdirectory.
  The `*-value` placeholders drop the identifier scheme, so everything up to and including the `::`, and keep the ICD - `0151:35747532810` and not `35747532810`, because the same number in a different ICD is a different participant.
  Every default is the previous layout of that forwarder, so the configuration of an existing installation keeps producing the same names.
  Every character of the resolved name that is not a letter, a digit, `.`, `-` or `_` is replaced with `_`, and leading dots are removed.
  That is deliberately stricter and, contrary to the general filename sanitization, independent of the operating system - `:` is illegal on Windows only - so that the same document is named the same everywhere, and so that a sender provided value like the SBDH Instance Identifier can never point outside of the target directory.
  **Note:** this sanitization now also applies to the filesystem and to the S3 forwarding, which passed the SBDH Instance Identifier through almost unchanged before - a document whose Instance Identifier contains e.g. a `:` or a `/` is therefore stored under a slightly different name than in v0.11.0.
  Names longer than 200 characters - 900 for an S3 object key - are truncated.
  Only for `s3_link` the *literal* part of the pattern may contain `/`, so that an object key can span "folders" like `{receiver-value}/{datetime}_{incoming-id}`.
  A placeholder value never contributes a path separator, no matter which forwarder.
  The pattern is validated at startup: an empty pattern, an unknown placeholder, unbalanced braces, a `${name}` and - except for S3 - a path separator abort the startup with a configuration error, instead of ending up in every name.
  A pattern that contains neither `{incoming-id}` nor `{sbdh-instance-id}` is accepted but logs a warning, because it cannot guarantee unique names; the SFTP and the S3 upload silently overwrite an existing file, and only the filesystem forwarder resolves a collision itself by appending a numeric suffix.
  New in `phoss-ap-api`, and therefore usable by a forwarder provided via `IDocumentForwarderProviderSPI` as well: the class `ForwardingFilenamePattern` - which parses, validates and resolves a pattern - and the enum `EForwardingFilenamePlaceholder`, where each constant carries its ID as it is written in the pattern plus the function that takes its value out of the `IForwardableDocument`.
  Adding a placeholder is therefore a single enum constant.
  `isUniquePerDocument ()` marks the placeholders that make a resolved name unique, which is what the warning above is derived from.
  Plus `APConfigurationProperties.FORWARDING_SFTP_FILENAME_PATTERN_DEFAULT`, `FORWARDING_FILESYSTEM_FILENAME_PATTERN_DEFAULT` and `FORWARDING_S3_FILENAME_PATTERN_DEFAULT`.
* **BREAKING — a document forwarder no longer receives an `IInboundTransaction`, but the new neutral `IForwardableDocument`** (issue #84).
  Forwarding was hard-wired to a *received* document, which blocks forwarding anything the AP generates itself - a copy of an outbound MLS, for instance, where the thing to forward is an `IOutboundTransaction`.
  The new `phoss-ap-api` record `ForwardableDocument` describes a document to forward independently of where it came from: `id`, `kind`, `sbdhInstanceID`, `documentPath`, `documentSize`, `docTypeID`, `processID`, `senderID`, `receiverID`, `timestamp`, `localID`, `verificationResult`, `verificationDetails` and `metadataJson`.
  The new code list `EForwardableKind` (`inbound-document` / `inbound-mls` / `outbound-mls-copy`) carries the one thing the document itself cannot tell the receiver: C4 can distinguish an MLS it *received* from an MLS this AP *sent*, which matters as soon as both land on the same endpoint.
  `documentPath` is deliberately absolute, so the same forwarder serves the inbound and the outbound storage root without having to know which one it is.
  `metadataJson` is a `Supplier` and may be `null`, so the JSON sidecar of the `s3`, `sftp` and `filesystem` modes is only rendered by the forwarders that actually write one - as before, it is the very same `InboundTransactionResponse`.
  Note that the supplier makes two independently built records never `equals ()`.
  The contract of `IDocumentForwarder` is **deliberately broken** rather than kept compatible: `forwardDocument (IForwardableDocument)` is abstract, so a third-party forwarder that implements only `forwardDocument (IInboundTransaction)` no longer compiles.
  A `default` that silently does nothing for a self-generated document would have been the worse outcome - a compile error says exactly what needs attention.
  The adaptation itself is a one-liner, because `ForwardableDocument.fromInbound (IInboundTransaction)` is public API: an existing forwarder keeps its body and only changes what it reads its values from, and any code that holds an `IInboundTransaction` turns it into an `IForwardableDocument` with that single call.
  `forwardDocument (IInboundTransaction)` therefore remains as a `default` method that does exactly this and delegates, so every **caller** stays untouched - only implementors have to act.
  The wiki has the full before/after porting table of the accessors.
  The four built-in forwarders `http`, `s3`, `sftp` and `filesystem` were migrated; there is deliberately **no functional change** at all, the forwarded bytes and the sidecar content are identical.
* **BREAKING — the verification outcome is now exposed to the forwarders and to the SPI callbacks** (issue #83).
  Once the verdict is persisted, a downstream consumer that builds a report from it - e.g. a Tax Data Summary for a rejected invoice - should not have to call the REST API a second time to learn *why* the document was rejected.
  Two SPI signatures therefore changed; both are breaking for external implementors, and there is deliberately no default-method fallback, because a silently unimplemented callback is worse than a compile error:
  `IAPNotificationHandlerSPI.onInboundVerificationRejection (...)` gained the `MlsOutcome` of the rejection - the response code plus the individual issues, i.e. the very same data that is sent to C2 as the negative MLS.
  It is never `null` and is also handed out for a document that receives no MLS at all (an MLR or an MLS itself), because it describes the verdict and not the message that was sent.
  `IAPLifecycleEventSPI.onInboundDocumentForwarded (...)` gained the `EVerificationResult`, which is `null` if no verification was performed.
  A value of `rejected` means the document was forwarded despite its rejection, which only happens in the rejection forwarding mode `retry`.
  The verdict is available to every document forwarder, including a third-party `IDocumentForwarderProviderSPI` implementation, as `verificationResult ()` and `verificationDetails ()` on the `IForwardableDocument` it is handed (see issue #84 above).
  `HttpDocumentForwarder` now sends **`X-Verification-Result`** (`passed`, `rejected` or `unverified`) next to the existing `X-SBDH-Instance-ID`, as soon as a verdict exists - the absence of the header means that the verification is disabled or still deferred, so C4 can tell the three cases apart without a lookup.
  The findings themselves are opt-in via the new `forwarding.http.verification-details` property: if enabled, they are sent as base64 encoded JSON in **`X-Verification-Details`**.
  A header value is size bounded, so if the issue list does not fit into 4096 characters, the trailing issues are dropped until it does - what remains is still a valid JSON array - and **`X-Verification-Details-Truncated: true`** marks that case.
  The REST API stays the authoritative source for the complete list.
  New metric **`phoss.ap.inbound.verification.rejections.forwarded`**, a subset of `phoss.ap.inbound.forwarded`, counting the documents that reached C4 despite their rejection.
  It only counts the mode `retry`, because a `best-effort` copy never runs through the forwarding state machine.
  All in-tree implementations were adapted: `APMetricsNotificationHandler`, `APMetricsLifecycleEventHandler`, `SafeNotificationHandler`, `SafeLifecycleEventHandler`, `APNotificationHandlerSentry`, `DemoNotificationHandlerSPI` and `DemoLifecycleEventSPI`.
* **A Factur-X / ZUGFeRD PDF is now verified with the phorm hybrid validation** (issue #93).
  Such a document was effectively unverifiable before: the bundled `PhormDocumentVerifier` always POSTed the stored document to `/api/dd_and_validate/` as `application/xml`, and that endpoint needs XML - its document type detection cannot look into a `BinaryContent` business message and answers with an HTTP 400 and a plain text body.
  The AP could not read that as a validation result and reported the verifier as *unavailable*, so with a fail-closed or deferred configuration a perfectly fine Factur-X invoice was rejected or parked, and outbound sending of a PDF payload was blocked outright.
  The endpoint is now chosen per document: a document type ID with a **non-XML syntax specific ID** - `urn:peppol:doctype:pdf+xml` of the French Factur-X document types - whose payload is a PDF goes to `/api/hybrid_validate`, everything else keeps going to `/api/dd_and_validate/`. phorm validates the PDF carrier (PDF/A-3 conformance and the `BR-HYBRID-*` rules via kaltblut) plus the invoice XML embedded in it and returns both layers in the very same phive `ValidationResultList`, so `PhiveToVerificationMapper`, the MLS projection and the REST API are unchanged.
  All three storage shapes are covered: the bare PDF of an outbound payload-only submission is streamed as-is, and the base64 encoded PDF of an inbound document as well as of an outbound prebuilt SBD is taken from `PeppolSBDHData.getBusinessMessageAsBinaryContent ()`.
  The `BinaryContent` MIME type must be `application/pdf`.
  If the SBDH carries a syntactically valid C1 country code, it is passed on as the `country` query parameter - that is what activates the country specific `BR-HYBRID-DE-*` / `BR-HYBRID-FR-*` rules.
  It is deliberately not filtered against the countries phorm knows today, so a country added there later works without a change here.
  An outbound payload-only PDF has no SBDH yet - phase4 only creates the envelope during the AS4 transmission - so no country is sent and phorm falls back to its default.
  Anything that is not understood - an unparseable SBD, a business message that is not `BinaryContent`, a different MIME type - falls back to `/api/dd_and_validate/` with a warning, so no document is ever silently validated with fewer rules than before.
  **No configuration is needed** and nothing changes for an XML document.
  Note that this needs a phorm 2.1.0 or newer, because `/api/hybrid_validate` does not exist in older versions.
* Fixed: an inbound document was **stuck forever when the forwarder circuit breaker was open**.
  No forwarding was attempted in that case, but the transaction status was left untouched - and neither the retry scheduler (which only looks at `forward_failed`) nor the startup recovery (which only resets `forwarding`) ever picked such a transaction up again, so C2 never received an MLS for it.
  The transaction is now set to `forward_failed` with a `next_retry_dt` of one `retry.forwarding.initial-backoff`, and the situation is logged as a warning.
  No `inbound_forwarding_attempt` row is written and the `attempt_count` stays unchanged, because nothing was actually tried - so an open circuit breaker no longer consumes the retry budget either.
  With the deferred verification this was even more visible: a document that passed its re-verification while the breaker was open stayed in `verification_deferred` with a `next_retry_dt` in the past and was re-verified in every scheduler cycle, without ever reaching the maximum deferral duration.
* Fixed: if **no document forwarder was configured**, the inbound transaction went to `permanently_failed` silently - without an MLS to C2, without the `onInboundPermanentForwardingFailure (...)` notification and without error details in the database.
  All three now happen, as for any other permanent forwarding failure.
  The reason is stored as `No document forwarder configured`.
* Fixed: `POST /api/ops/inbound/{sbdhInstanceID}/reverify-and-forward` accepted transactions **in any status** and now answers `409 Conflict` for anything but `verification_deferred`.
  Re-verifying an already forwarded document delivered it to the Receiver Backend a second time, and - because the endpoint really re-runs the verifiers - a verifier that had become reachable again could send an MLS `RE` for a document for which an MLS `AP` had already been sent.
  A deliberate re-delivery is still possible via the replay endpoint.
* Fixed: a **Peppol Reporting item was created a second time** when an already reported inbound transaction was forwarded again - e.g. via the replay API - which over-reported the received document to the Peppol network.
  `APPeppolReportingHelper.createInboundPeppolReportingItem (...)` now returns success without storing anything, if the transaction is already in reporting status `reported`.
* Fixed: a completed inbound transaction kept the `next_retry_dt` and the `error_details` of the previous failure or deferral, so a successfully forwarded document still looked like it had a retry pending.
  Both columns are now cleared together with the status.
* Fixed: a re-verification was scheduled a full `verification.deferred.retry-interval` beyond `verification.deferred.max-duration`, so the final rejection could arrive one interval later than documented.
  The next re-verification is now clamped to the deadline.
* An inbound document verifier that violates its `@NonNull` contract and returns `null` no longer produces a `NullPointerException` that ends up as an AS4 error towards C2.
  Such an outcome is treated as a passed verification, as the pre-0.12.0 API defined for `null`.
* The re-verification cycle of the retry scheduler now opens a `phoss.ap.scheduler.cycle` OpenTelemetry span with `phoss.ap.scheduler.name = reverify`, like the inbound and the outbound retry cycles.
  It deliberately does not fire `IAPLifecycleEventSPI.onRetrySchedulerCycle (...)`, because that callback only distinguishes inbound from outbound.
* The **verdict of the inbound document verification is now persisted** in the two new `inbound_transaction` columns `verification_result` and `verification_details` (Flyway migration `V5`, mirrored into the archive table).
  Previously the verdict only existed as the transaction status `rejected` plus free text in `error_details`.
  That conflated two different things: the status describes the *lifecycle* of a transaction and is overwritten by every forwarding attempt, and since this release `updateStatusCompleted (...)` also clears `error_details` - so a verdict could not survive a forwarding at all.
  `verification_result` is one of `passed`, `rejected` or `unverified`, or `NULL` if no verification was performed (yet).
  `verification_details` carries the findings as a JSON array of `VerificationIssue` objects - the transport-neutral form, so it is the same shape the outbound submit API returns and the validation errors are available without a second lookup.
  It is filled for any verdict: on a passed verification the findings are the warnings.
  A document forwarded under `verification.verifier-fail-mode=open` is now recorded as `unverified` and is therefore no longer indistinguishable from a properly verified one; previously only a log line mentioned it.
  Both values are exposed by the REST API on the inbound transaction resource.
  This is the groundwork for forwarding a rejected document to C4 (issue #82) - the status is then free to follow the forwarding state machine while the rejection stays recorded.
* **BREAKING — outbound document verification no longer discards the validation detail (issue #74).**
  `IOutboundDocumentVerifierSPI.verifyOutboundDocument (...)` returned `ESuccess`, so a rejected outbound document produced nothing but the generic API answer `"Failed to submit outbound transaction"`.
  The actual phive validation errors existed inside the verifier and were thrown away, which made automated error handling on the client side impossible.
  It now returns the same `VerificationOutcome` as the inbound counterpart.
  Migration: `return ESuccess.SUCCESS` becomes `return VerificationOutcome.passed ()`, `return ESuccess.FAILURE` becomes `return VerificationOutcome.rejected (sMessage, aIssues)`.
* **BREAKING — a verifier no longer reports its findings as Peppol MLS data.**
  `VerificationOutcome` now carries a list of the new transport-neutral `VerificationIssue` instead of an `MlsOutcome`.
  MLS is how C3 answers C2 about a *received* document; it is meaningless for an outbound submission, and forcing phive results into it damaged them in several ways:
  the machine-readable rule ID was mashed into the human text as `[PEPPOL-EN16931-R001] ...`, severity and rule kind were crushed into a single status reason code (an XSD *warning* and an XSD *error* both became `SV`), an unknown location became the MLS sentinel `"NA"`, and every warning was dropped as soon as the document was valid.
  A `VerificationIssue` keeps `level` (`error` / `warning`), `type` (`syntax` / `business_rule`), `code`, `location` and `description` apart.
  A verifier now states *what is wrong with the document* and the AP decides how to report it — as an MLS response to C2 for an inbound document, and as JSON to the submitter for an outbound one.
  `MlsOutcome` itself is unchanged and is built from the issues via the new `MlsOutcomeIssue.fromVerificationIssue (...)`; the resulting **MLS wire format is identical to before**, because the rule ID is prefixed back into the description.
  Migration: `VerificationOutcome.rejected (MlsOutcome)` becomes `VerificationOutcome.rejected (sMessage, aIssues)`.
  The MLS-specific `PhiveToMlsMapper` became `PhiveToVerificationMapper.toVerificationIssues (...)`.
* **BREAKING — the outbound submit methods return `OutboundSubmitResult` instead of a nullable `IOutboundTransaction`.**
  `OutboundOrchestrator.submitRawDocument (...)` and `submitPrebuiltSBD (...)` returned `null` for "a verifier rejected the document" *and* "the payload could not be parsed" *and* "an internal error occurred" — indistinguishable, which is why all three ended up as the same generic API message.
  `OutboundSubmitResult` separates them and carries the verification detail.
  A verification rejection deliberately creates **no** outbound transaction: the document is never sent, so there is nothing to track, retry or report to the Peppol network.
* The outbound submit endpoints now answer with a JSON **object** carrying `errorMessage`, `verificationPerformed` and `verificationIssues` instead of a bare JSON string with a generic message.
  `verificationPerformed` distinguishes "the document is invalid" from "a verifier could not make a verdict at all" — outbound verification has no fail mode, so an unreachable verifier still blocks the submission, but the submitter is now told which of the two happened.
  The HTTP status codes of the individual endpoints are unchanged, including the pre-existing inconsistency that `/submit` and `/submit-s3` answer `422` while `/submit-sbd` and `/submit-auto` answer `400`.
* Verification **warnings on an accepted document are no longer dropped**, in both directions.
  Outbound they are reported back as `verificationWarnings` on the sending report; if there are none, the response is byte-identical to before.
  Inbound they are sent to C2 as line responses of the **positive** MLS — MLS allows details on the `AP` and `AB` response codes as well, so a warning does not require a rejection.
  `MlsOutcome.acceptance (...)` and `acknowledging (...)` accept an issue list for this.
  Previously every warning was discarded as soon as the document was valid, and the aggregation across multiple verifiers dropped them too.
* Fixed: the projection of verification findings onto MLS turned **any** finding into a rejection reason.
  A rejection is now only built from the findings if at least one of them has severity `error`; a verifier that rejects while reporting warnings only gets a synthesized fatal line response naming it, with the warnings appended.
  This only matters for contradictory verifier results, but it also means a passed verification can never be turned into a rejection by accident.
* The aggregated verification result — the outcome plus the name of the decisive verifier — is the new `VerifierResult` record in `phoss-ap-api`, shared by both directions.
  It was an implementation detail nested inside `InboundOrchestrator` before.
  The MLS projection deliberately did **not** move with it and stays in `InboundOrchestrator`: MLS is how C3 answers C2 about a *received* document, so putting it on a type that the outbound path also uses would reintroduce exactly the layering problem this release removes.
  As a result the **outbound rejection now names the verifier** that objected — in the log, in the `verifierName` field of the submit error body and in `onOutboundVerificationRejection (...)`, which carries the `VerifierResult`.
  Inbound already did this via the transaction error details and the MLS text.
* The two verifier SPIs share the new base interface `IDocumentVerifier`, which carries `getVerifierName ()`.
  This is not a merge — the verification methods stay separate, because inbound and outbound differ in fail modes, deferral and MLS.
  It only means that a verifier implementing both (like the bundled phorm verifier) inherits one name method instead of two unrelated defaults.
  It carries no `SPI` suffix on purpose: unlike its two sub-interfaces it is never loaded via `ServiceLoader`.
* **BREAKING — `IInboundDocumentVerifierSPI.verifyInboundDocument (...)` returns the new `VerificationOutcome` instead of `@Nullable MlsOutcome`.**
  `MlsOutcome` is the MLS *response* DTO; using it to say "I could not check this document" required a `REJECTION` response code for something that is not a rejection.
  The new return type states the three cases explicitly: `VerificationOutcome.passed ()`, `VerificationOutcome.rejected (aMlsOutcome)` (its issues still flow into the MLS response; there is also a message-only variant without MLS details) and `VerificationOutcome.serviceUnavailable (sMessage)` for "the verifier backend service was unavailable, so nothing was verified".
  The latter is deliberately **not** a rejection of the document any more - see the fail mode below.
  Migration: `return null` becomes `return VerificationOutcome.passed ()`, `return MlsOutcome.rejection (...)` becomes `return VerificationOutcome.rejected (MlsOutcome.rejection (...))`.
  `MlsOutcome` itself is unchanged.
  The SPI additionally got a `getVerifierName ()` method with a default implementation returning the local class name.
  That name is used in log messages, in the transaction `error_details` and in the generated MLS response, so a verifier can now present a stable name independent of its class name.
* Added a configurable **fail mode for unavailable inbound document verifiers**, controlled by the new `verification.verifier-fail-mode` property:
  `closed` (default, unchanged behaviour) rejects the document and sends a negative MLS to C2;
  `open` forwards the unverified document to C4 and logs a warning per document (the `onInboundVerificationAccepted` callback is deliberately not fired, because nothing was verified);
  `deferred` parks the document in the new inbound status `verification_deferred` and re-verifies it later, without sending an MLS in the meantime.
  All registered verifiers are now evaluated before the fail mode is applied, so an explicit **rejection always wins over an unavailability** - previously the first failing verifier ended the evaluation.
  In `deferred` mode the re-verification runs in the regular retry scheduler cycle every `verification.deferred.retry-interval` (default `5m`); after `verification.deferred.max-duration` (default `12h`, relative to the reception of the document) the document is rejected anyway, so that C2 always gets a final answer.
  Once the verification passes, the processing continues exactly where it was interrupted: an incoming MLS is correlated with its outbound transaction, the document is forwarded to C4 and the positive MLS is sent to C2.
  The **forwarding attempt count is never modified by a deferral** - deferred verification and forwarding retries are counted and scheduled independently.
  `POST /api/ops/inbound/{sbdhInstanceID}/reverify-and-forward` triggers the same resume manually.
  Unlike the replay endpoint it does not look into the archive.
  New status `verification_deferred` (no DB migration needed - the `status` column is untyped text) is included in `GET /api/inbound/in-processing`.
  See [#71](https://github.com/phax/phoss-ap/issues/71) and [#72](https://github.com/phax/phoss-ap/pull/72) - thx @dmaus2018, and the [[Receiving Process]] wiki page.
* **BREAKING — new `IAPNotificationHandlerSPI.onInboundVerificationDeferred (...)` callback.**
  It is deliberately **not** a `default` method, so every implementation must handle it - the SPI has other breaking changes in this version anyway.
  It carries the transaction ID, the SBDH Instance Identifier, the name of the verifier that made no verdict, the date and time of the next scheduled re-verification and the error details, and it is fired on **every** deferral, i.e. also on every unsuccessful re-verification.
  A deferred document is neither forwarded nor rejected and no MLS was sent to C2 yet, so this callback is the signal that a verifier needs operator attention - if nobody reacts within `verification.deferred.max-duration`, the document is rejected and the existing `onInboundVerificationRejection (...)` fires.
  The bundled implementations were extended accordingly: the OpenTelemetry handler increments the new `phoss.ap.inbound.verification.deferred` counter, the Sentry handler logs it as a **warning** (not an error - the document is not lost yet) and the demo extension logs it.
* The built-in `PhormDocumentVerifier` now reports a **failed phorm call as "service unavailable"** instead of rejecting the document itself.
  With the default fail mode `closed` the outcome is unchanged - the document is rejected and the MLS keeps the status reason code `BUSINESS_RULE_VIOLATION_FATAL` - but the new fail modes now work out of the box for the shipped verifier.
  phoss AP never sends the status reason code `FAILURE_OF_DELIVERY`: the PNP reserves it for a *permanent* inability to deliver, and every case in which phoss AP cannot deliver is assumed to be resolvable later.
  A call that could not be made at all (phorm not reachable, misconfigured URL or token, unreadable payload) is reported as unavailable as well, so in `deferred` mode a configuration error also parks the affected documents - see the [[Receiving Process]] wiki page.
* (Docker) The official image can now run as an **arbitrary non-root UID**, so it works in Kubernetes namespaces enforcing the `restricted` PodSecurity profile (`runAsNonRoot` / `runAsUser`) and on OpenShift.
  `/app.jar` was added from a remote URL and therefore had mode `0600 root:root`, so a non-root UID could not read it and startup failed with `cp: cannot open '/app.jar' for reading: Permission denied` - it is now added with `--chmod=0444`.
  Additionally `/ext` and `/var/phoss-ap/data` are now group owned by GID 0 with the group permissions mirroring the owner permissions, which is the group Kubernetes uses when `runAsGroup` is not set.
  The image still runs as `root` by default, so existing deployments are unaffected.
  See [#79](https://github.com/phax/phoss-ap/issues/79) - thx @walles12
* (Docker) The image now sets `GLOBAL_DATAPATH=/var/phoss-ap/data/`, so documents and AS4 dumps are written to the `/var/phoss-ap/data` volume that the image declares.
  Previously the `global.datapath=generated/` default of the bundled `application.properties` was resolved relative to the working directory `/`, so everything ended up in `/generated` inside the container - a location that is not covered by any volume and is therefore lost when the container is removed, and that is not writable for a non-root UID.
  Deployments that mounted `/var/phoss-ap/data` but did not set `GLOBAL_DATAPATH` themselves should check the old location for data before upgrading.
* Added a minimal **root page** (`index.html`) to the web application, so that opening the AP base URL in a browser no longer results in a "Whitelabel Error Page".
  It briefly states that the AP has no user interface and links to `/management/status`, `/actuator/health` and the OpenAPI specification at `/openapi/v3/api-docs`.
* Improved the **End User ID determination for Peppol Reporting** (EUSR), so that a single End User addressed via different Peppol identifier schemes is no longer counted multiple times.
  The End User ID (C1 when sending, C4 when receiving) is no longer the participant identifier as-is, but is now derived via the new `PeppolEndUserHelper` of peppol-commons 12.8.1 (through the new method `APPeppolReportingHelper.getEffectiveEndUserID (...)`).
  It unifies the identifier and maps the Belgian VAT numbers (`9925`) onto the Belgian enterprise numbers (`0208`, leading `BE` removed), the German VAT numbers (`9930`) onto the German Electronic Business Addresses (`0246`) and the removed Finnish OVT identifiers (`0037`) onto the Finnish OVT codes (`0216`) - so `9925:BE0123456789` and `0208:0123456789` now count as one single End User.
  The unification uses the identifier factory selected via `peppol.identifier.mode`, and deployments can add or remove mapping rules via `PeppolEndUserHelper`.
  Note: End User IDs of previously stored reporting items are not migrated, so a month that was partially recorded with the old logic may still contain both variants.
  See [phax/peppol-commons#80](https://github.com/phax/peppol-commons/issues/80) and the [[Peppol Specifics]] wiki page.
* Updated to peppol-commons 12.8.1
* **Breaking change**: the method `InboundTransactionResponse.getAsJson ()` was renamed to `InboundTransactionResponse.toJson ()`.
  The old name matched the JavaBean getter pattern, so Jackson picked it up as an additional `asJson` property, recursed into the returned ph-json `IJsonObject` and failed with `Could not write JSON: Conversion from type java.lang.String to type java.lang.Byte failed!`.
  Because of that **all inbound read APIs returned HTTP 500** — `GET /api/inbound/status/{sbdhInstanceID}`, `GET /api/inbound/missing-c4-country-code`, `GET /api/inbound/missing-c4-country-code/{sbdhInstanceID}`, `GET /api/ops/inbound/history`, `POST /api/ops/inbound/{sbdhInstanceID}/replay` and `GET /api/inbound/in-processing` (the latter only as soon as it had rows, which made an idle AP look healthy).
  The `@Schema (hidden = true)` marker added in 0.11.0 only removed the derived property from the OpenAPI document, but not from the runtime JSON serialization.
  Outbound APIs were never affected, because `OutboundTransactionResponse` has no such method.
  The JSON metadata sidecar files written by the filesystem, SFTP and S3 forwarders are unchanged.
  See [#77](https://github.com/phax/phoss-ap/issues/77) - thx @StefanKert
* The [[API Specification]] now documents the **actual JSON property names** of the inbound and outbound transaction responses.
  They are derived from the JavaBean getters, so the internal transaction ID is serialized as `ID` (and not as `id`), the AS4 Message ID of an inbound transaction as `AS4MessageID` (and not as `as4MessageID`), and the two inbound duplicate flags as `duplicateAS4` and `duplicateSBDH` (and not as `isDuplicateAS4` and `isDuplicateSBDH`).
  The JSON metadata sidecar files written by the filesystem, SFTP and S3 forwarders are not affected and keep using `id`, `as4MessageID`, `isDuplicateAS4` and `isDuplicateSBDH`.
  Additionally the documented response field lists were aligned with the fields the endpoints really return.
  The outbound submission endpoints, the inbound reporting endpoint and the Peppol Reporting endpoints now document their real response bodies and status codes — the outbound submissions return the phase4 `Phase4PeppolSendingReport` as JSON and not a `queued` / `not_queued` status — and the `/management/status` example was completed with `version.ddd`, `database.type`, `sentry.enabled`, `otel.enabled` and `dns.config.servers`.
* The outbound submission APIs now **reject incomplete SBDH parameters for non-XML document types** with a `400` instead of letting the transmission fail deep inside phase4.
  Document types whose syntax specific ID is not of the form `<root NS>::<local name>` — like `urn:peppol:doctype:pdf+xml`, used by the French Factur-X and the eB2B hybrid document types — carry neither an XML root element namespace URI nor a local name, so phase4 can derive none of the SBDH `Standard`, `TypeVersion` and `Type` values from them, and it must be told explicitly that the payload is not XML.
  Submitting such a document type without `payloadMimeType` previously failed with `Failed to parse payload InputStream to a DOM node`, and omitting `sbdhTypeVersion` produced an `INVALID_PARAMETERS` sending result with no exception attached at all — up to 0.10.3 both were additionally masked by `A Peppol Reporting item can only be created AFTER sending`.
  `POST /api/outbound/submit/...` and `POST /api/outbound/submit-s3` now require all four of `payloadMimeType`, `sbdhStandard`, `sbdhTypeVersion` and `sbdhType` for such document types and name the missing one in the error message.
  Providing a `payloadMimeType` for an XML document type is still accepted, but now logs a warning.
  See [#70](https://github.com/phax/phoss-ap/issues/70) - thx @RemyMarin

v0.11.0 - 2026-08-05
* Fixed the **SMP client caching**, so that repeated lookups of the same receiver no longer query the SMP server for every single message.
  Previously each outbound message created its own `CachingSMPClientReadOnly` with an instance local cache, so a cache hit was impossible.
  All SMP clients are now created by the new class `SMPClientManager`, which shares one process wide SMP response cache (`SMPClientCache` of peppol-commons 12.6.2) **and** one process wide HTTP connection pool between all SMP clients, so an SMP query no longer needs to establish a new TLS connection either.
  The cache can be configured via the new properties `peppol.smp.cache.enabled` (default `true`), `peppol.smp.cache.ttl` (default `15m`) and `peppol.smp.cache.max-size` (default `1000` entries per cache) - see [[Configuration Properties]].
  Note: inbound receiver checks in `peppol.receiver-check.mode=sml` still create one SMP client per message inside phase4 and are therefore not cached yet.
  See [#68](https://github.com/phax/phoss-ap/issues/68)
* Added a new set of **Operations APIs** below `/api/ops` for transaction history auditing, payload inspection and manual re-forwarding:
  `GET /api/ops/inbound/history` and `GET /api/ops/outbound/history` return the active transactions page-wise and newest first (`offset` / `limit` query parameters, default `0` / `50`);
  `GET /api/ops/inbound/size` and `GET /api/ops/outbound/size` return the number of active (non-archived) transactions;
  `GET /api/ops/inbound/{sbdhInstanceID}/payload` and `GET /api/ops/outbound/{sbdhInstanceID}/payload` return the stored raw document as `application/octet-stream` (looking into the archive table as well);
  `POST /api/ops/inbound/{sbdhInstanceID}/replay` re-forwards an existing inbound transaction through the regular forwarding pipeline.
  Backing this, `IInboundTransactionManager` and `IOutboundTransactionManager` received the new methods `getAllTransactions (int nOffset, int nLimit)` and `getTransactionCount ()`.
  The endpoints require the `X-Token` header like all other `/api/**` endpoints, but they expose complete document payloads and can trigger duplicate deliveries to the Receiver Backend — see the [[API Specification]] and [[Security Considerations]] wiki pages.
  See [#67](https://github.com/phax/phoss-ap/pull/67) / [#69](https://github.com/phax/phoss-ap/pull/69) - thx @dmaus2018
* The generated OpenAPI document no longer contains the derived `asJson` property in the inbound transaction schema (`InboundTransactionResponse.getAsJson ()` is now marked as hidden).
  Additionally the `sbdhInstanceID` path variables of the inbound status and "missing C4 country code" endpoints are now named explicitly, so their binding no longer relies on the compiler's `-parameters` flag.
* Implemented the MLS `MLS_TO` fallback for SMP lookup, following the Peppol Service Provider Operational Guideline on MLS (SPOG, sections 5.1 and 5.4).
  When acting as C3, an incoming `MLS_TO` is now only accepted if its SPID Main ID **correlates to the sending C2's Main ID** (from the AP certificate `CN`); a non-correlating `MLS_TO` is ignored (redirecting an MLS to a different Service Provider is not allowed) and the default SPID receiver is used.
  When a custom `MLS_TO` receiver cannot be resolved via SMP, the AP now fires the new `IAPNotificationHandlerSPI.onSpecialMlsToNotReachable()` notification and **falls back to the default SPID** receiver (`0242:<Main ID>`); if even the default SPID is not resolvable, the MLS is queued and retried (per PNP Rule MLS-4) instead of failing permanently.
  Retries reconstruct the same fallback automatically for `mls_response` transactions.
  The OpenTelemetry metrics handler exposes a new `phoss.ap.outbound.mls.special_to_not_reachable` counter.
  Regular business-document sending is unaffected (an unresolvable receiver remains a permanent failure).
  See [#66](https://github.com/phax/phoss-ap/issues/66) and the [[Message Level Status]] wiki page.
* Enriched the `IAPLifecycleEventSPI.onInboundMLSCorrelated()` lifecycle callback so integrations get the full context when an MLS is received.
  It now additionally provides the correlated outbound transaction ID, the resolved `EMlsReceptionStatus` (`RECEIVED_AP` / `RECEIVED_AB` / `RECEIVED_RE`), the MLS document ID, and the AS4 reception timestamp.
  The OpenTelemetry metrics handler now also breaks the `phoss.ap.inbound.mls.correlated` counter and the `phoss.ap.mls.roundtrip.duration` histogram down by the new `phoss.ap.mls.reception_status` attribute.
  See [#63](https://github.com/phax/phoss-ap/issues/63).
* Added three optional **custom fields** (`custom1`, `custom2`, `custom3`, max 255 characters each) to outbound transactions.
  They can be supplied on all outbound submit endpoints (`/api/outbound/submit/...`, `/submit-sbd`, `/submit-auto/...` as query parameters; `/submit-s3` in the JSON body), are stored in the `outbound_transaction` table (and mirrored into `outbound_transaction_archive`), and are returned by the outbound status APIs when set.
  Values longer than 255 characters are rejected with HTTP `400`.
  Existing database rows are filled with `NULL` via a new Flyway migration (`V4`).
  See [#64](https://github.com/phax/phoss-ap/issues/64).

v0.10.4 - 2026-07-21
* The deprecation warning for a legacy `.ms` configuration key (in `APCoreConfig` and `APDirSenderConfig`) is now logged only once per key, instead of on every access.
* Fixed outbound sending masking the real transport error with `Phase4PeppolException: A Peppol Reporting item can only be created AFTER sending`.
  `OutboundOrchestrator` called `createPeppolReportingItemAfterSending(...)` unconditionally right after the AS4 send — on a failed send (e.g. a TLS handshake failure) that call threw, and the resulting exception overwrote the actual transport exception (captured in `aCaughtSendingEx`) in the sending report, so the sending report and logs only showed the reporting error instead of the underlying `PKIX path building failed` / `SSLHandshakeException`.
  The Reporting item is now only created when sending actually succeeded, so failures surface the real transport exception and retry decisions are made on the real error.
  Affected both the `PAYLOAD_ONLY` and `PREBUILT_SBD` outbound paths.
  See [#58](https://github.com/phax/phoss-ap/issues/58) - thx @ajay2280
* Added a startup check that the TLS trust store used for outbound HTTPS connections (SMP lookup and AS4 sending) actually contains trust anchors.
  Since phase4 4.5.0 the AP HTTP client uses the JVM default trust store (honoring the `javax.net.ssl.trustStore` system property); if that store is overridden with an empty or invalid file, every outbound SMP lookup and AS4 transmission fails with `PKIX path building failed`.
  The application now fails fast at startup with a clear message instead of failing silently on every transmission.
  See [#58](https://github.com/phax/phoss-ap/issues/58)
* **Security fix:** the API token check was skipped for every `/api/**` request when the AP is deployed under a non-root servlet context path (`server.servlet.context-path`), leaving all API endpoints (outbound submit, status queries, MLS SLA reports, inbound reporting) **unauthenticated** in such deployments.
  `ApiTokenFilter` matched the context-absolute request URI (`getRequestURI()`, e.g. `/ap/api/...`) against `/api/`; it now matches the context-relative servlet path (`getServletPath()`), so the token check applies regardless of the context path.
  Root-context deployments were unaffected.
  See [#62](https://github.com/phax/phoss-ap/pull/62) - thx @karelkryda
* Added a **runtime extension mechanism** that lets you add custom SPI implementations (notification handlers, verifiers, document forwarders, …) and additional JDBC drivers to a deployment **without rebuilding the application jar**.
  The `phoss-ap-webapp` Spring Boot jar is now repackaged with the `ZIP` layout (using Spring Boot's `PropertiesLauncher`), and the Docker image sets `LOADER_PATH=/ext` and creates an `/ext` directory whose contents are appended to the runtime classpath on startup.
  Any thin jar dropped into `/ext` — bind-mounted from the host or baked into a derived image — is discovered via the standard `java.util.ServiceLoader`, with no further wiring.
  See the new [[Runtime Extensions]] wiki page.
  Addresses [#60](https://github.com/phax/phoss-ap/discussions/60).
* Added the new `phoss-ap-extension-demo` module — a minimal, logging-only example extension (implementing `IAPLifecycleEventSPI` and `IAPNotificationHandlerSPI`) with an example `Dockerfile` and `assemble.sh` / `run-docker-ph.sh` helper scripts, as a copy-paste starting point for writing your own extension.
* Added **experimental support for IBM DB2** (LUW) as a persistence backend, selected via `phossap.jdbc.database-type=db2`, including DB2 Flyway migration scripts.
  Because the IBM `jcc` driver is proprietary, it is **not bundled**: the driver and the `flyway-database-db2` dialect are supplied at runtime via the new `/ext` extension mechanism (see [[Runtime Extensions]]), keeping the default distribution lean and Apache-licensed.
  Timestamp parameters are converted to `java.sql.Timestamp` **only** when running on DB2 (whose JDBC driver rejects `OffsetDateTime` via `setObject()`); PostgreSQL, MySQL and H2 continue to bind `OffsetDateTime` unchanged, so their behavior is unaffected.
  The Peppol Reporting SQL backend also supports DB2 (since `peppol-reporting` 4.2.0), so the reporting database may run on DB2 too.
  See [#56](https://github.com/phax/phoss-ap/issues/56) / [#57](https://github.com/phax/phoss-ap/pull/57) - thx @dmaus2018
* Added a generic **custom document storage backend** extension point.
  Set `storage.mode=spi` and supply an `IDocumentPayloadManagerProviderSPI` implementation (selected by the `storage.spi.id` property, matched against the provider's `getID()`) to store document payloads in any backend — a relational database, an object store, a message queue, etc.
  The AP core makes no assumption about the storage technology; any technology-specific setup (schema, migrations, bucket provisioning) is the provider's own responsibility.
  The implementation is loaded via the `/ext` extension mechanism, exactly like the other provider SPIs (see [[Runtime Extensions]]).
  See [#59](https://github.com/phax/phoss-ap/pull/59) - thx @dmaus2018

v0.10.3 - 2026-07-05
* Updated to ph-commons 12.3.2 - security improvements on XML processing and bug fixing in background cache eviction
* Updated to peppol-reporting 4.1.5 - exclude MLS from EUSR

v0.10.2 - 2026-07-02
* Added an outbound dev loopback mode for local/test environments.
  When `outbound.dev-loopback.enabled=true` and `peppol.stage=test`, outbound sending skips the SMP/SML lookup and sends the generated AS4 message back to this AP's own `phase4.endpoint.address`, using the AP's own AS4 certificate as the receiver certificate.
  Disabled by default, opt-in only, and ignored on the production stage — production behaviour is unchanged.
  See [#49](https://github.com/phax/phoss-ap/pull/49) - thx @fmarslan
* HTTP forwarding now sends the SBDH Instance Identifier as the `X-SBDH-Instance-ID` request header, so the Receiver Backend can obtain it without deserializing the SBD stream (relevant e.g. for French PPF e-reporting).
  See [#51](https://github.com/phax/phoss-ap/pull/51) - thx @shetty-tejas
* SFTP forwarding can now optionally write a JSON metadata sidecar next to each uploaded SBD, mirroring the filesystem forwarder's metadata.
  Enabled via the new `forwarding.sftp.write-metadata` property (default `false`).
  The sidecar is written with the same base name as the SBD (`{name}.json`) and contains the full inbound transaction metadata (the same JSON as the inbound transaction REST API).
* S3 forwarding can now optionally write a JSON metadata sidecar object next to each uploaded SBD, mirroring the SFTP and filesystem forwarders' metadata.
  Enabled via the new `forwarding.s3.write-metadata` property (default `false`).
  The sidecar uses the same object key as the SBD but with a `.json` extension (`<key-prefix><sbdhInstanceID>.json`) and the same content.

v0.10.1 - 2026-06-25
* Fixed Phorm call result handling to handle negative validations properly
* MLS messages are no longer using status reason code `FD` but `AB` as we assume a temporary problem only
* Filtering out Saxon "transformation warnings" when creating MLS errors
* Fixed potential issues with S3 connection under load.
  See [#47](https://github.com/phax/phoss-ap/pull/47) - thx @gaboull

v0.10.0 - 2026-06-22
* Added new `IAPNotificationHandlerSPI.onInboundDuplicateRejected(...)` callback that is invoked when an inbound AS4 message is rejected because it was detected as a duplicate before an inbound transaction could be persisted.
  Carries the Peppol sender ID (C1), receiver ID (C4), document type ID, process ID, sender provider ID (C2, derived from the signing certificate common name), AS4 Message ID, SBDH Instance Identifier, the `bIsDuplicateAS4` / `bIsDuplicateSBDH` flags and the error detail sent back as the AS4 error.
  Declared as a `default`-method, so existing in-tree and external `IAPNotificationHandlerSPI` implementations remain source- and binary-compatible.
  See [#42](https://github.com/phax/phoss-ap/pull/42) - thx @fmarslan
* **BREAKING — `IInboundDocumentVerifierSPI` signature changed.**
  `verifyInboundDocument` now returns `@Nullable MlsOutcome` instead of `@NonNull ESuccess`.
  `null` (or any non-`REJECTION` outcome) means the verifier passes; a non-`null` `MlsOutcome` with response code `REJECTION` rejects the document and its `MlsOutcomeIssue` entries flow into the outbound MLS line responses.
  External implementations of this SPI must be updated; the in-tree `PhormDocumentVerifier` has been migrated.
  See [#38](https://github.com/phax/phoss-ap/issues/38).
* Added `PhiveToMlsMapper` in `phoss-ap-validation` that maps a phive `ValidationResultList` to a detailed `MlsOutcome`.
  Inbound rejections now carry one MLS line response per failed phive entry instead of a single generic `BV`/`NA` line:
  XSD validation failures become `SV` (Syntax Violation); Schematron and other failures become `BV` (Business Rule Violation, fatal) or `BW` (Business Rule Warning) based on phive severity;
  each issue's `errorField` carries the phive `errorFieldName` (typically the failed assertion's XPath context) with fallback to the formatted error location or `NA`;
  the issue description prefixes the rule ID where available (e.g. `[BR-CO-15] Sum mismatch`).
  Warnings are dropped when no errors are present (acceptance MLS responses do not carry line issues).
  See [Message Level Status — Verifier-driven issue mapping](Message-Level-Status#verifier-driven-issue-mapping-since-v0100).
* Fixed Peppol Reporting outbound `endUserID` being set to the receiver participant ID instead of the sender participant ID — affected both the `PEPPOL_SBDH` and `PREBUILT_SBD` outbound paths in `OutboundOrchestrator`, so EUSR reports submitted by an AP that also sends documents contained the wrong end-user identifier.
  See [#40](https://github.com/phax/phoss-ap/pull/40) - thx @DmitriiKhudiakov
* Added a machine-readable [OpenAPI 3 specification](API-Specification#openapi-specification-since-v092) of all REST endpoints, served by the running application at `GET /openapi/v3/api-docs` (JSON) and `GET /openapi/v3/api-docs.yaml` (YAML).
  Generated at runtime by springdoc-openapi from controller annotations — **no Swagger UI** is bundled (only the raw spec is exposed).
  Each endpoint carries an operation summary/description, parameter descriptions with examples, and the documented success / 4xx / 5xx response codes.
  The referenced request/response DTOs (`OutboundS3SubmitRequest`, `InboundTransactionResponse`, `OutboundTransactionResponse`, `MlsSlaReportResponse`, `MlsSlaEntryResponse`, `ReportResponse`) carry field-level descriptions, examples, required-vs-optional markers and allowed-value lists for enum-like fields (status, MLS response codes, …) so generated clients reflect the real contract.
  Declares the `X-Token` API-key security scheme on all `/api/**` endpoints so the auth requirement is visible to spec consumers and client generators; `/management/**` is unprotected.
  The base path is configurable via `springdoc.api-docs.path` (defaults to `/openapi/v3/api-docs`).
* All sending reports, also in case of error, now at least contain the SBDH Instance Identifier and the country of C1 to make sure a later alignment is possible.
  See [#44](https://github.com/phax/phoss-ap/issues/44) - thx @Robcio35
* Not sending MLS on MLR messages
* Not placing `MLS_TYPE` and `MLS_TO` SBDH parameters on MLR or MLS messages

v0.9.1 - 2026-05-29
* Replaced the in-tree tracing facade (`APTrace`, `IAPSpan`, `EAPSpanKind`, `IAPTracerSPI` in `phoss-ap-api`) with the new `ph-telemetry` submodule from ph-commons 12.2.6.
  `phoss-ap-otel` now provides the tracer via the `ITelemetryTracerSPI` service-loader contract instead of the in-tree SPI.
  Inbound / outbound / forwarding / MLS / scheduler / reporting code now uses `com.helger.telemetry.Telemetry` directly — no behavioural change, but consumers that only depended on the SPI now depend on ph-commons instead of `phoss-ap-api`.
* Updated dependencies:
  * Parent POM 3.0.3 → 3.0.5
  * ph-commons 12.2.5 → 12.2.6 (new `ph-telemetry` submodule providing a vendor-neutral tracing facade; `EErrorLevel.SUCCESS` deprecated in favour of `INFORMATION`)
  * ph-web 11.4.0 → 11.4.1 (proxy configuration via `http.proxy.host` / `http.proxy.port` no longer requires `http.proxy.enabled=true`; `http.proxy.enabled` now only acts as an explicit kill-switch)
  * phase4 4.5.0 → 4.5.1 (improved backwards compatibility around the AP TLS truststore default change and clearer error messages on TLS / PKIX failures pointing at the migration guide)
  * ddd 0.8.7 → 0.8.8 (added value-provider entries for the French CTC Extended-CTC-FR profile on `cii`, `ubl2-invoice` and `ubl2-creditnote`; added support for the French CTC CDAR D22B syntax)
  * peppol-reporting 4.1.3 → 4.1.4
  * AWS SDK 2.44.4 → 2.45.0
  * Flyway 12.6.1 → 12.6.2
  * JAXB 4.0.8 → 4.0.9
  * OpenTelemetry Instrumentation 2.27.0 → 2.28.1
  * Sentry 8.41.0 → 8.43.0
  * Apache MINA sshd-sftp 2.17.1 → 2.18.0
  * Added OkHttp 5.3.2 as a centrally managed dependency for the OpenTelemetry OTLP exporter runtime

v0.9.0 - 2026-05-17
* Added support for **secondary forwarders** — fire-and-forget fan-out of every successfully forwarded inbound document to any number of additional endpoints.
  Useful for duplicating from a TEST AP to both a Dev and a QA backend, or for adding a filesystem archive alongside an HTTP forward.
  Configured via indexed keys `forwarding.secondary.{n}.mode` / `forwarding.secondary.{n}.*` (up to 10 secondaries).
  Each secondary may use any supported mode (`http_post_*`, `s3_link`, `sftp`, `filesystem`) independently of the primary.
  Secondaries run only after the primary succeeded, have no retries, no SLA, no effect on the inbound transaction status, MLS response or circuit breaker; failures are logged only.
  Each dispatch is wrapped in a `phoss.ap.inbound.forward.secondary` OpenTelemetry span.
  See [#23](https://github.com/phax/phoss-ap/issues/23) and [Forwarding Process — Secondary Forwarders](Forwarding-Process#secondary-forwarders-since-v090).
* Added optional [OpenTelemetry integration](OpenTelemetry-Integration) in the new `phoss-ap-otel` module —
  emits metrics (failure counters, lifecycle counters and SLA histograms for forwarding / sending / MLS round-trip / scheduler cycles)
  and distributed traces across the inbound, outbound, MLS, SMP, verification, reporting, scheduler and archival flows.
  Disabled by default; enabled by setting `otel.enabled=true` and configuring the standard OTel environment variables (e.g. `OTEL_EXPORTER_OTLP_ENDPOINT`).
  Adds two new SPIs in `phoss-ap-api`: `IAPLifecycleEventSPI` (positive lifecycle events, complementing the existing failure-side `IAPNotificationHandlerSPI`)
  and `IAPTracerSPI` (tracing facade behind `APTrace` / `IAPSpan` / `EAPSpanKind`, so in-tree modules record spans without depending on the OpenTelemetry API jar).
  See [#33](https://github.com/phax/phoss-ap/pull/33)
* AS4 incoming duplicate detection is now backed by the configured database (PostgreSQL, MySQL, H2).
  Survives restarts and is shared across multiple AP instances.
  Adds Flyway V2 migration creating the `as4_duplicate_item` table.
  See [#19](https://github.com/phax/phoss-ap/issues/19)
* CRL downloads now use the dedicated `Phase4PeppolCRLHttpClientSettings` (pre-tuned timeouts) from phase4
* Added new configuration property `peppol.revocation.soft-fail` (default `false`) to globally enable certificate revocation soft-fail mode —
  when set, certificate validation succeeds even if the CRL/OCSP status cannot be determined (e.g. responder unreachable due to a network error).
  Maps to `CertificateRevocationCheckerDefaults.setAllowSoftFail(boolean)`.
* `/api/outbound/submit-sbd` now also runs Phorm validation when `verification.outbound.enabled=true`,
  matching the behavior of `/api/outbound/submit` and `/api/outbound/submit-auto`.
  See [#21](https://github.com/phax/phoss-ap/issues/21) - thx @roiLeo
* Added optional cleanup scheduler that periodically deletes archived inbound and outbound transactions (database row + document file)
  whose `completed_dt` is older than the configured retention.
  Operates only on archive tables; requires archival to be enabled.
  Configured via new properties `cleanup.scheduler.enabled` (default `false`), `cleanup.scheduler.interval` (default `24h`), `cleanup.scheduler.retention` (default `90d`, minimum `2d`), and `cleanup.scheduler.batch-size` (default `100`).
  Adds Flyway V3 migration creating indexes on `completed_dt` of the archive tables.
  See [#20](https://github.com/phax/phoss-ap/issues/20) - thx @thordw
* Switched all time-related configuration properties to use the [duration grammar](https://github.com/phax/ph-commons/wiki/ph-config#duration-values) (e.g. `5s`, `1m 30s`, `2d 12h`).
  The legacy `.ms` / `.millis` keys continue to be honored for backwards compatibility (with a deprecation warning) and **will be removed in v1.0.0**.
  See [Configuration Properties](Configuration-Properties#duration-values-since-024) for the duration grammar.
  Affected properties:
  * `retry.sending.initial-backoff(.ms)`
  * `retry.sending.max-backoff(.ms)`
  * `retry.forwarding.initial-backoff(.ms)`
  * `retry.forwarding.max-backoff(.ms)`
  * `retry.scheduler.interval(.ms)`
  * `circuit-breaker.open-duration(.ms)`
  * `archival.scheduler.interval(.ms)`
  * `dirsender.scan-interval(.ms)`
  * `dirsender.initial-delay(.ms)`
  * `shutdown.timeout(.ms)`
  * `phossap.jdbc.pooling.max-wait(.millis)`
  * `phossap.jdbc.pooling.between-evictions-runs(.millis)`
  * `phossap.jdbc.pooling.min-evictable-idle(.millis)`
  * `phossap.jdbc.pooling.remove-abandoned-timeout(.millis)`
  * `phossap.jdbc.execution-time-warning(.ms)`
* `GET /api/outbound/status/{sbdhInstanceID}` and `GET /api/inbound/status/{sbdhInstanceID}` now accept the optional query parameter `includeArchive=true` (default `false`).
  When set, the corresponding archive table is consulted if the transaction is no longer present in the active table.
  Adds the new DB API methods `IOutboundTransactionManager.getBySbdhInstanceIDIncludingArchive(String)` and `IInboundTransactionManager.getBySbdhInstanceIDIncludingArchive(String)`.
  See [#29](https://github.com/phax/phoss-ap/issues/29) - thx @Robcio35
* Removed the obsolete `&serverTimezone=UTC` parameter from the default MySQL JDBC URL in `application.properties` — the parameter has been a no-op since MySQL Connector/J 8.x and emits a deprecation warning.
  See [#18](https://github.com/phax/phoss-ap/issues/18)
* Fixed missing `return` statement in `PeppolReportingController` that caused the success response of the manual report trigger endpoint to be dropped, so a successful run was reported as an internal server error.
  See [#25](https://github.com/phax/phoss-ap/pull/25) - thx @gkoszegi
* Updated dependencies:
  * PostgreSQL JDBC driver 42.7.10 → 42.7.11 ([#26](https://github.com/phax/phoss-ap/pull/26), [#27](https://github.com/phax/phoss-ap/pull/27))

v0.2.3 - 2026-04-19
* Updated to BouncyCastle 1.84 (fixing CVE-2026-5588, CVE-2025-14813 and CVE-2026-5598)
* Made sure all time related activities use UTC timezone only

v0.2.2 - 2026-04-12
* Recommendation to use phorm 2.0.3+ as it support to extract payloads from SBDH payloads
* Added support for custom S3 endpoints and path-style access across all three S3 integration points (storage, outbound, forwarding), enabling use of S3-compatible providers like MinIO or Garage.
  See [#16](https://github.com/phax/phoss-ap/pull/16)
* Added new configuration properties: `storage.s3.endpoint`, `storage.s3.path-style-access`, `outbound.s3.endpoint`, `outbound.s3.path-style-access`, `forwarding.s3.endpoint`, `forwarding.s3.path-style-access`
* Added H2 support for integration tests, including a Flyway migration script for H2.
  See [#17](https://github.com/phax/phoss-ap/pull/17)
* Switched JAXB runtime from `com.sun.xml.bind:jaxb-impl` to `org.glassfish.jaxb:jaxb-runtime` (the maintained coordinates).
  Pinned `jaxb-impl` to `4.0.6` because `4.0.7` contains a regression.
* Added new configuration property `phossap.flyway.history-table` for customizing the Flyway schema history table name (from ph-db 8.1.3)
* Added new configuration properties `phossap.flyway.debug-mode` and `phossap.flyway.repair-mode` for Flyway diagnostics and history table repair (from ph-db 8.2.0)
* Updated dependencies:
  * peppol-commons 12.4.0 → 12.4.1 (eDEC Code Lists v9.6; `PeppolMLSBuilder` now has a customizable identifier factory)
  * phive 12.0.1 → 12.0.3 (avoid NPE; avoid infinite ZIP size handling; avoid automatic owner document selection)
  * ph-db 8.1.2 → 8.2.0 (customizable Flyway history table name; customizable JDBC pooling parameters; Flyway debug and repair modes)
  * ddd 0.8.2 → 0.8.5 (support for new Peppol TDD formats; ability to capture inner element; wrappers in result details)
  * peppol-reporting 4.1.2 → 4.1.3
  * peppol-ap-support 2.1.2 → 2.1.3
  * AWS SDK 2.42.22 → 2.42.32
  * Flyway 12.2.0 → 12.3.0
  * Jackson 3.1.0 → 3.1.1
  * Log4j 2.25.3 → 2.25.4

v0.2.1 - 2026-04-01
* Added MySQL 8.0+ as a supported database backend alongside PostgreSQL, including Flyway migration scripts for MySQL and MySQL JDBC driver dependency ([#14](https://github.com/phax/phoss-ap/issues/14))
* Fixed phase4 and SMP Client not sharing the same configuration sources
* Fixed missing `MLS_TO` and `MLS_TYPE` parameters when passing outbound transaction as params
* Fixed using the correct `MLS_TO` value from the inbound transaction
* Added field `database.type` to the status data

v0.2.0 - 2026-03-30
* Added new REST endpoint `POST /api/outbound/submit-auto/{senderID}/{receiverID}/{c1CountryCode}` for submitting raw XML documents with automatic document type and process detection via the DDD (Document Details Determinator) library — no need to specify `docTypeID` or `processID`
* Added `DDDHelper` utility in phoss-ap-core for DDD integration
* Added new `phoss-ap-dirsender` module — optional directory-based batch sender that watches a directory for pre-built SBD XML files, submits them via the normal outbound pipeline, and moves processed files to `success/` or `error/` subdirectories with JSON result files.
  Includes crash-safe `pending/` intermediate directory with startup recovery and periodic cleanup.
* Added new configuration properties: `dirsender.enabled`, `dirsender.directory`, `dirsender.scan-interval.ms`, `dirsender.initial-delay.ms`
* Added new forwarding mode `filesystem` — writes received SBDs to a local directory with a metadata JSON file alongside each document.
  Supports `flat` and `per-transaction` layout modes via `forwarding.filesystem.layout`.
  Atomic write pattern (`.tmp` → rename) prevents partial file reads.
* Added support for custom HTTP headers on forwarding requests via `forwarding.http.headers.{n}.name` / `.value` indexed configuration — useful for Bearer tokens, API keys, or custom metadata headers
* AS4 message dumps now include a `metadata.json` file with incoming message metadata (remote address, timestamps, unique ID, etc.) — applies to both `direction` and `grouped` dump modes
* Changed default document storage paths from `/var/phoss-ap/inbound` and `/var/phoss-ap/outbound` to `${user.home}/phoss-ap/inbound` and `${user.home}/phoss-ap/outbound`
* The management status endpoint now includes the DDD library version
* Added `ddd` library dependency (v0.8.2) for document type auto-detection

v0.1.3 - 2026-03-29
* Added configurable C4 country code determination modes via `forwarding.c4countrycode.modes` — supports `receiver_pid` (derive from receiver participant ID scheme) and `business_card` (look up from Peppol Directory Business Card via SMP).
  Multiple modes can be chained as a fallback sequence.
  The asynchronous reporting API always remains available as the final fallback.
* Added new REST endpoint `GET /api/inbound/missing-c4-country-code` to list all forwarded transactions still missing a C4 country code
* Added new REST endpoint `GET /api/inbound/missing-c4-country-code/{sbdhInstanceID}` to check if a specific transaction is missing a C4 country code (200 = missing, 204 = already set, 404 = not found)
* Added `c4CountryCode` field to the `InboundTransactionResponse` DTO — previously omitted from the JSON response
* Added management status endpoint `GET /management/status` returning non-sensitive configuration, version information, and runtime metadata as JSON ([#13](https://github.com/phax/phoss-ap/issues/13))
* Added new configuration property `peppol.receiver-check.mode` with values `none` (default), `smp`, and `sml` to explicitly control receiver check behavior.
  The `sml` mode uses dynamic per-participant SMP resolution via the SML ([#12](https://github.com/phax/phoss-ap/issues/12), requires phase4 4.4.2+)
* Added new configuration property `peppol.dns.servers` to specify custom DNS servers for Peppol NAPTR lookups
* Added new configuration property `management.status.enabled` (default `true`) to disable the status endpoint
* Changed default `retry.sending.initial-backoff.ms` from 60 seconds to 180 seconds (3 minutes)
* Fixed `HttpDocumentForwarder` not applying configured `HttpClientSettings` (proxy, timeouts, TLS) — the settings were loaded from configuration but never passed to the `HttpClientManager`
* Updated dependencies:
  * phase4 4.4.1 → 4.4.2

v0.1.2 - 2026-03-27
* Added new configuration property `mls.sending.enabled` (default `true`) to globally disable all outbound MLS sending — useful for testing or during initial rollout
* Added `"retry": "none"` support in `http_post_sync` forwarding responses — the Receiver Backend can now suppress retry attempts for permanently unprocessable documents
* Added new configuration property `archival.scheduler.batch-size` (default `100`) to control how many transactions are archived per scheduler cycle; values < 1 are rejected at startup
* Added new configuration property `retry.scheduler.batch-size` (default `50`) to control how many transactions are retried per scheduler cycle; values < 1 are rejected at startup
* Added MLS correlation tracking: incoming MLS responses now record the inbound transaction ID (`mls_inbound_transaction_id`) for full audit trail
* The `peppol.receiving.enabled=false` flag is now enforced — incoming AS4 messages are rejected immediately when receiving is disabled
* Added logging configuration template in `application.properties` with commented-out options for file output, daily rotation and retention
* Improved error diagnostics: AS4 private key loading failures now include the attempted key alias in the error message
* Improved `Phase4PeppolSendingReport` to always include the AS4 sending result code, even on failure
* Fixed NPE in `OutboundOrchestrator` when AS4 sending returns a negative result code without an accompanying exception
* Fixed NPE in `OutboundOrchestrator` error message construction when exception is null
* Fixed test backend to use configured country code for `http_post_async` forwarding responses instead of hardcoding `AT` (#10)
* Moved all client-relevant REST API DTOs from `phoss-ap-webapp` to new `com.helger.phoss.ap.api.dto` package in `phoss-ap-api`, so that API clients can depend on `phoss-ap-api` alone without pulling in the webapp or Spring Boot
  * `OutboundS3SubmitRequest` — S3 submission request body
  * `OutboundTransactionResponse` — outbound transaction status (includes `fromDomain()`)
  * `InboundTransactionResponse` — inbound transaction status (includes `fromDomain()`)
  * `ReportResponse` — inbound reporting response
  * `MlsSlaReportResponse` (with nested `MlsSlaEntryResponse`) — MLS SLA compliance report
* Updated dependencies:
  * Upgraded Jackson from 2.x to 3.1.0 (new `tools.jackson.core` groupId)
  * Spring Boot 4.0.3 → 4.0.5
  * phase4 4.3.2 → 4.4.1
  * peppol-commons 12.3.12 → 12.4.0
  * ph-web 11.2.4 → 11.2.5
  * Flyway 12.1.0 → 12.2.0
  * AWS SDK 2.42.13 → 2.42.22
  * Sentry 8.35.0 → 8.37.1
  * JAXB 4.0.6 → 4.0.7
  * commons-compress 1.28.0, commons-lang3 3.20.0
  * Imported parent POMs for `ph-db`, `phase4` and `peppol-reporting` for centralized dependency management

v0.1.1 - 2026-03-18
* Added S3 as an alternative document storage backend via `storage.mode=s3` (new `DocumentPayloadManagerS3` implementation of `IDocumentPayloadManager`)
* Document paths in the database are now opaque strings — either absolute filesystem paths or `s3://bucket/key` URIs depending on the configured storage mode
* Added new `EStorageMode` enum (`FILE_SYSTEM`, `S3`) for type-safe storage mode configuration
* Added new REST endpoint `POST /api/outbound/submit-s3` for submitting outbound documents by S3 reference instead of inlining the payload
* Added new `OutboundS3SubmitRequest` JSON DTO for the S3 submission endpoint
* Added configuration properties: `storage.mode`, `storage.s3.*` (bucket, region, access-key-id, secret-access-key), `outbound.s3.*` (enabled, bucket, region, access-key-id, secret-access-key)
* Changed `IDocumentPayloadManager.renameFile()` return type from `File` to `String` to support non-filesystem storage backends
* `storage.inbound.path` and `storage.outbound.path` are now used by all storage modes as base path components
* Added AWS S3 SDK dependency to `phoss-ap-basic` module

v0.1.0 - 2026-03-17
* Initial release as open-source
* Requires Java 21 or later
* Based on Spring Boot 4.x
* Uses [phase4](https://github.com/phax/phase4) 4.x for AS4 message exchange
* Uses [peppol-commons](https://github.com/phax/peppol-commons) 12.x for Peppol identifiers, SMP client and MLS
* Uses [peppol-reporting](https://github.com/phax/peppol-reporting) 4.x for Peppol Reporting
* PostgreSQL is the required backend database, schema managed via Flyway 12.x
* Inbound AS4 document reception with duplicate detection on AS4 Message ID and SBDH Instance Identifier
* Outbound document sending with automatic SMP lookup and SBDH creation
* Configurable document forwarding to backend systems via HTTP POST, AWS S3 or SFTP
* Retry with exponential backoff and per-endpoint circuit breaker (via Failsafe 3.x) for both sending and forwarding
* Optional document validation via external phive Validation Service
* MLS (Message Level Status) support with integrated SLA-1 and SLA-2 reporting
* Peppol Reporting with scheduled EUSR and TSR submission
* Automatic archival of completed transactions
* REST API for outbound submission, status queries and inbound reporting
* API token authentication
* Multi-instance safe via PostgreSQL `SKIP LOCKED` for concurrent job processing
* (Docker) Multi-stage Dockerfile with health check on `/actuator/health`
* (Docker) Docker Compose setup with PostgreSQL included
* Optional Sentry integration for error tracking
