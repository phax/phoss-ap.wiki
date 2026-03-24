# Releases

v0.1.2 - work in progress
* Upgraded Jackson from 2.x to 3.1.0 (new `tools.jackson.core` groupId)
* Moved all client-relevant REST API DTOs from `phoss-ap-webapp` to new `com.helger.phoss.ap.api.dto` package in `phoss-ap-api`, so that API clients can depend on `phoss-ap-api` alone without pulling in the webapp or Spring Boot
  * `OutboundS3SubmitRequest` — S3 submission request body
  * `OutboundTransactionResponse` — outbound transaction status (includes `fromDomain()`)
  * `InboundTransactionResponse` — inbound transaction status (includes `fromDomain()`)
  * `ReportResponse` — inbound reporting response
  * `MlsSlaReportResponse` (with nested `MlsSlaEntryResponse`) — MLS SLA compliance report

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
