# Releases

v0.1.0 - 2026-0x-xx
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
