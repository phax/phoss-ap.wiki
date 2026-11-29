# Forwarding Process

## Overview

After an inbound document is received and stored, the AP forwards it to the Receiver Backend (C4). The forwarding mode is selected once per AP instance via the `forwarding.mode` configuration property. Six modes are available, each with different trade-offs regarding delivery confirmation, infrastructure requirements, and reporting flow.

## Forwarding Modes

| Mode | Config value | Transport | Delivery confirmation | Reporting trigger |
|------|-------------|-----------|----------------------|-------------------|
| HTTP POST Async | `http_post_async` | HTTP POST | Yes (HTTP 200) | Asynchronous callback |
| HTTP POST Sync | `http_post_sync` | HTTP POST | Yes (HTTP 200 + JSON) | Synchronous (C4 country code in response) |
| S3 | `s3_link` | Amazon S3 PutObject | No | Asynchronous callback |
| SFTP | `sftp` | SFTP file upload | No | Asynchronous callback |
| Filesystem | `filesystem` | Local file write | No | Asynchronous callback |
| SPI (since v0.10.0) | `spi` | Deployment-provided `IDocumentForwarderProviderSPI` | Declared by the implementation | Implementation-specific |

<a name="delivery-confirmation"></a>The delivery confirmation flag determines the MLS response code sent back to C2 on successful forwarding:
- **With delivery confirmation** (HTTP modes, and SPI forwarders that declare it): MLS response code **AP** (Approved)
- **Without delivery confirmation** (S3, SFTP, Filesystem, and SPI forwarders that do not declare it): MLS response code **AB** (Accepted Blind)

For the `spi` mode, the answer is read at runtime from the provider's `IDocumentForwarder#isWithDeliveryConfirmation()` (default: `false`). See [SPI Forwarding](#spi-forwarding-since-v0100) below.

---

## HTTP POST Async (`http_post_async`)

The SBD is POSTed to the Receiver Backend. The AP only checks for a successful HTTP status code (2xx). The response body is ignored.

### Request

- **Method**: `POST`
- **URL**: Configured via `forwarding.http.endpoint`
- **Content-Type**: `application/xml`
- **Body**: The raw SBD XML (SBDH envelope + business document)
- **Headers**: `X-SBDH-Instance-ID`, `X-phoss-AP-Transaction-ID` *(since v0.13.2)*, plus `X-Verification-Result` as soon as an inbound verification produced a verdict, and optionally `X-Verification-Details` / `X-Verification-Details-Truncated` *(since v0.12.0)* — see [Automatic HTTP Headers](Configuration-Properties#automatic-http-headers). Custom headers are added on top.

### Expected Response

- **HTTP Status**: `2xx` (any successful status)
- **Body**: Ignored

### Reporting

The Receiver Backend must call back to the AP's inbound reporting API to provide the C4 country code:

```
POST /api/inbound/report?sbdhInstanceID={id}&c4CountryCode={code}
```

with the `X-Token` header set to the configured API token. This triggers the Peppol Reporting record creation.

### Configuration

| Property | Required | Description |
|----------|----------|-------------|
| `forwarding.mode` | Yes | `http_post_async` |
| `forwarding.http.endpoint` | Yes | Target URL of the Receiver Backend |

---

## HTTP POST Sync (`http_post_sync`)

The SBD is POSTed to the Receiver Backend. The response must contain a JSON object with the C4 country code, enabling immediate Peppol Reporting without a separate callback.

### Request

- **Method**: `POST`
- **URL**: Configured via `forwarding.http.endpoint`
- **Content-Type**: `application/xml`
- **Body**: The raw SBD XML (SBDH envelope + business document)
- **Headers**: `X-SBDH-Instance-ID`, `X-phoss-AP-Transaction-ID` *(since v0.13.2)*, plus `X-Verification-Result` as soon as an inbound verification produced a verdict, and optionally `X-Verification-Details` / `X-Verification-Details-Truncated` *(since v0.12.0)* — see [Automatic HTTP Headers](Configuration-Properties#automatic-http-headers). Custom headers are added on top.

### Expected Response

- **HTTP Status**: `2xx`
- **Content-Type**: `application/json`
- **Body**: A JSON object containing at minimum the `countryCodeC4` field

#### Minimal response example

```json
{
  "countryCodeC4": "DE"
}
```

#### Full response example (as returned by the phoss-ap test backend)

```json
{
  "countryCodeC4": "AT",
  "documentId": "a4f7e2b1-8c3d-4e5f-9a6b-1c2d3e4f5a6b",
  "status": "received"
}
```

Only the `countryCodeC4` and `retry` fields are read by the AP. Any additional fields are ignored.

#### Suppressing retries

If the Receiver Backend determines that a document cannot be processed and retrying would not help (e.g., invalid content, duplicate document, permanent rejection), it can return an HTTP 2xx response with `"retry": "none"` to prevent the AP from scheduling retry attempts:

```json
{
  "retry": "none",
  "errorMessage": "Duplicate document — already processed"
}
```

When the AP receives `"retry": "none"`, the transaction immediately transitions to **PERMANENTLY_FAILED** without any retry, and an MLS rejection (RE) is sent back to C2. The optional `errorMessage` field is recorded as the failure reason.

| Field | Required | Description |
|-------|----------|-------------|
| `retry` | No | Set to `"none"` to suppress retries. If absent or any other value, normal retry behavior applies. |
| `errorMessage` | No | Human-readable reason for the failure. Recorded in the forwarding attempt details. |

#### Error response example

If the Receiver Backend cannot process the document, it can also return an HTTP error status (4xx or 5xx). Optionally, a JSON body can be included:

```json
{
  "error-source": "Sbdh parsing",
  "error-message": "Invalid SBDH envelope",
  "status": "rejected"
}
```

The AP treats any non-2xx status as a forwarding failure and schedules a retry. To prevent retries, use a 2xx response with `"retry": "none"` instead (see above).

### Reporting

Triggered immediately and automatically by the AP when the forwarding response contains a `countryCodeC4` value. No separate callback is needed.

### Configuration

| Property | Required | Description |
|----------|----------|-------------|
| `forwarding.mode` | Yes | `http_post_sync` |
| `forwarding.http.endpoint` | Yes | Target URL of the Receiver Backend |

---

## S3 (`s3_link`)

The SBD is uploaded to an Amazon S3 bucket. The Receiver Backend is expected to pick up documents from S3 independently (e.g., via S3 event notifications or polling).

### Upload Details

- **Bucket**: Configured via `forwarding.s3.bucket`
- **Key**: `{key-prefix}{sbdhInstanceID}.xml` (e.g., `inbound/550e8400-e29b-41d4-a716-446655440000.xml`)
- **Content-Type**: `application/xml`
- **Authentication**: Either explicit access key + secret, or IAM role-based (if credentials are omitted)

### Reporting

The Receiver Backend must call back to the AP's inbound reporting API after processing:

```
POST /api/inbound/report?sbdhInstanceID={id}&c4CountryCode={code}
```

### Configuration

| Property | Required | Description |
|----------|----------|-------------|
| `forwarding.mode` | Yes | `s3_link` |
| `forwarding.s3.bucket` | Yes | S3 bucket name |
| `forwarding.s3.region` | Yes | AWS region (e.g., `eu-central-1`) |
| `forwarding.s3.access-key-id` | No | AWS access key. If empty, IAM role-based auth is used. |
| `forwarding.s3.secret-access-key` | No | AWS secret key. Paired with `access-key-id`. |
| `forwarding.s3.key-prefix` | No | Optional prefix for S3 keys (e.g., `inbound/`). A trailing `/` is auto-appended if missing. |

---

## SFTP (`sftp`)

The SBD is uploaded to the Receiver Backend via SFTP. An atomic write pattern is used: the file is first written with a `.tmp` extension and renamed after the transfer completes, so the Receiver Backend never sees partial files.

### Upload Details

- **Target directory**: Configured via `forwarding.sftp.uploaddir`
- **Filename**: `{yyyyMMddHHmmss}_{incomingID}.xml` (e.g., `20260327143052_abc123.xml`)
- **Transfer pattern**: Write to `filename.xml.tmp`, then rename to `filename.xml`

### Reporting

The Receiver Backend must call back to the AP's inbound reporting API after processing:

```
POST /api/inbound/report?sbdhInstanceID={id}&c4CountryCode={code}
```

### Configuration

| Property | Required | Description |
|----------|----------|-------------|
| `forwarding.mode` | Yes | `sftp` |
| `forwarding.sftp.host` | Yes | SFTP server hostname |
| `forwarding.sftp.port` | Yes | SFTP server port (typically `22`) |
| `forwarding.sftp.user` | Yes | SFTP username |
| `forwarding.sftp.password` | Yes | SFTP password |
| `forwarding.sftp.uploaddir` | Yes | Remote directory for uploads |

---

## Filesystem (`filesystem`) (since v0.2.0)

The SBD is written to a local directory on the filesystem. The Receiver Backend is expected to pick up documents independently (e.g., via a file watcher or polling mechanism). A metadata JSON file is written alongside each SBD.

### File Layout

Two layout modes are available, selected via `forwarding.filesystem.layout`:

**Flat layout** (default):

```
{directory}/
├── 550e8400-e29b-41d4-a716-446655440000.xml
├── 550e8400-e29b-41d4-a716-446655440000.json
├── a593a0aa-6ff7-48b0-8906-5534fa5212e0.xml
└── a593a0aa-6ff7-48b0-8906-5534fa5212e0.json
```

**Per-transaction layout**:

```
{directory}/
├── 550e8400-e29b-41d4-a716-446655440000/
│   ├── sbd.xml
│   └── metadata.json
└── a593a0aa-6ff7-48b0-8906-5534fa5212e0/
    ├── sbd.xml
    └── metadata.json
```

### Write Pattern

Files are written atomically: the SBD is first written with a `.tmp` extension and renamed to the final name after the transfer completes. Since v0.15.0 the metadata JSON sidecar is written the same way. This prevents the Receiver Backend from seeing partial files. The sidecar is written after the SBD, so it may appear shortly after the SBD.

### Uniqueness

Filenames are based on the SBDH Instance Identifier. If a collision occurs (e.g., duplicate detection in `store_and_flag` mode), a numeric suffix is appended (`-1`, `-2`, ...) to guarantee uniqueness.

### Reporting

The Receiver Backend must call back to the AP's inbound reporting API after processing:

```
POST /api/inbound/report?sbdhInstanceID={id}&c4CountryCode={code}
```

### Configuration

| Property | Required | Description |
|----------|----------|-------------|
| `forwarding.mode` | Yes | `filesystem` |
| `forwarding.filesystem.directory` | Yes | Absolute path of the target directory |
| `forwarding.filesystem.layout` | No | `flat` (default) or `per-transaction` |

---

## <a name="spi-forwarding-since-v0100"></a>SPI (`spi`) (since v0.10.0)

The SBD is forwarded by a deployment-provided `IDocumentForwarderProviderSPI` implementation. This mode is intended for deployments whose Receiver Backend is reached over a transport that is not covered by the built-in modes (proprietary message bus, message queue, custom HTTP variant, etc.).

### Provider lookup

The provider is discovered via `java.util.ServiceLoader` from `META-INF/services/com.helger.phoss.ap.api.spi.IDocumentForwarderProviderSPI`. The AP iterates all registered providers, matches the configured `forwarding.spi.id` against each provider's `getID()`, and instantiates the forwarder returned by `createDocumentForwarder()`. The AP fails to start if no provider matches the configured ID.

After creation, the AP calls `initFromConfiguration(config, "forwarding.")` on the forwarder. The SPI-provided forwarder may read any additional `forwarding.*` keys it needs.

### What a forwarder receives (since v0.12.0)

A forwarder implements `ForwardingResult forwardDocument (IForwardableDocument)`. `IForwardableDocument` describes the document to forward without tying it to a *received* one, so a document the AP generates itself can be forwarded through the same code path. Its `kind ()` — see [Forwardable Kind](Code-Lists#forwardable-kind-since-v0120) — tells C4 whether this is a business document, an MLS received from the network, or a copy of an MLS this AP sent.

`documentPath ()` is absolute, so the same forwarder serves the inbound and the outbound storage root. `metadataJson ()` is a lazily evaluated supplier of the JSON sidecar that the `s3`, `sftp` and `filesystem` modes write; it may be `null`.

An MLS received from the network is forwarded whether it could be correlated with an outbound transaction or not. Since v0.14.0 a forwarder can tell the two cases apart: for an `inbound-mls`, `correlatedOutboundTransactionID ()` is the ID of the outbound business document transaction the MLS was correlated with, and `null` if it was not correlated. `correlatedOutboundTransaction ()` is that transaction itself - e.g. for its custom fields `custom1` to `custom3` - looked up in the active and the archive table; it is `null` if there is no correlation or the transaction no longer exists. The correlation is persisted in `inbound_transaction.mls_correlated_outbound_transaction_id`, so it is also available on a forwarding retry. Both are always `null` for the other kinds.

The reverse link exists for the copy of an MLS this AP sent itself *(since v0.14.0)*: for an `outbound-mls-copy`, `answeredInboundTransactionID ()` is the ID of the received business document the MLS answers, and `answeredInboundTransaction ()` is that inbound transaction itself (or `null` if it could not be found). Both are always `null` for the other kinds.

Instead of filtering in the forwarder, the primary forwarding of an uncorrelated MLS can be switched off completely with [`forwarding.mls.skip-uncorrelated`](Configuration-Properties#forwarding) *(since v0.14.0)*. The inbound transaction then ends in status `not_forwarded`; the secondary forwarders still receive it.

The former `forwardDocument (IInboundTransaction)` remains as an adapting `default` method, so **calling** code is unaffected — but implementing only that signature no longer compiles. See [Breaking SPI changes in 0.12.0](Runtime-Extensions#breaking-0120) for the porting table.

### Delivery confirmation

The MLS response code sent back to C2 follows the value returned by `IDocumentForwarder#isWithDeliveryConfirmation()` on the SPI-provided forwarder:

- Provider returns `true` → MLS **AP** (Approved). The provider must guarantee that the document has been accepted by C4 (or an equivalent authoritative store) before its `forwardDocument(...)` returns `ForwardingResult.success()`.
- Provider returns `false` (default) → MLS **AB** (Accepted Blind). The Receiver Backend must call back to the AP's inbound reporting API to complete reporting (see [C4 Country Code Determination](#c4-country-code-determination-since-v013)).

### Reporting

If the SPI-provided forwarder does not synchronously yield a C4 country code, the configured `forwarding.c4countrycode.modes` and the asynchronous `POST /api/inbound/report` API apply unchanged.

### Configuration

| Property | Required | Description |
|----------|----------|-------------|
| `forwarding.mode` | Yes | `spi` |
| `forwarding.spi.id` | Yes | Stable provider ID matching `IDocumentForwarderProviderSPI#getID()` |

The SPI-provided forwarder may define additional `forwarding.*` keys; refer to the provider's own documentation.

### Secondary forwarders

The `spi` mode is also valid for secondary forwarders. See [Secondary Forwarders](Configuration-Properties#forwarding-secondary).

---

## <a name="mls-copy-since-v0120"></a>MLS Copy (since v0.12.0)

Besides the primary and the secondary forwarders there is a third, separately configured sink: it receives a copy of every MLS this AP **generates itself** (`AP`, `AB` and `RE`). MLS documents *received* from other APs already travel the normal inbound forwarding path; only the self-generated ones never left the AP before v0.12.0.

The sink is built with the same `EForwardingMode` values as the primary forwarder, including `spi`, under the `forwarding.mls-copy.` prefix — or reusing the primary configuration entirely when only `forwarding.mls-copy.enabled=true` is set. The dispatch is fire-and-forget from the MLS creation, with the same contract as the secondary forwarders: no retries, no `inbound_forwarding_attempt` rows, and no effect on the inbound transaction status — nor on the MLS sending to C2.

The forwarded payload is the bare `ApplicationResponse` XML and the `kind` is `outbound-mls-copy`. Since v0.14.0 a forwarder can link the copy to the received business document it answers via `answeredInboundTransactionID ()` / `answeredInboundTransaction ()`. Full details in [MLS Copy Forwarding](Configuration-Properties#forwarding-mls-copy).

---

## C4 Country Code Determination (since v0.1.3)

The C4 country code is required for Peppol Reporting (TSR/EUSR). In `http_post_sync` mode, the Receiver Backend provides it in the response. For all other modes (and as a fallback for `http_post_sync`), additional automatic determination modes can be configured via `forwarding.c4countrycode.modes`.

### Determination Order

After a successful forwarding, the AP determines the C4 country code as follows:

1. **Synchronous response** — If the forwarding response contains a `countryCodeC4` value (`http_post_sync` mode only), it is used immediately.
2. **Configured automatic modes** — If no country code was obtained from step 1, the modes listed in `forwarding.c4countrycode.modes` are tried in order:
   - `receiver_pid` — Derives the country code from the receiver's Peppol Participant Identifier scheme. The first 4 digits of the receiver value (the ISO 6523 code) are mapped to a country code via the predefined participant identifier scheme registry. Only works for country-specific schemes (e.g. `0007` → SE for Sweden). International schemes like `0088` (EAN/GTIN) do not yield a country code.
   - `business_card` — Looks up the receiver's Peppol Directory Business Card from the SMP (resolved via SML). The country code of the first business entity is returned. Business Cards are cached for 1 hour. Requires `peppol.stage` to be configured.
3. **Asynchronous reporting API** — If no country code was determined by the above, the Receiver Backend must provide it via the reporting API:
   ```
   POST /api/inbound/report?sbdhInstanceID={id}&c4CountryCode={code}
   ```

When a country code is determined (from any source), the AP immediately stores it and creates the Peppol Reporting record.

### Configuration Example

```properties
# Try participant ID scheme first, then Business Card, with async API as final fallback
forwarding.c4countrycode.modes=receiver_pid,business_card
```

### Querying Missing C4 Country Codes

Two API endpoints are available to monitor which transactions are still missing a C4 country code:

- `GET /api/inbound/missing-c4-country-code` — Returns all forwarded transactions where the C4 country code has not yet been determined.
- `GET /api/inbound/missing-c4-country-code/{sbdhInstanceID}` — Returns the transaction details for a specific SBDH Instance ID (check the `c4CountryCode` field — `null` means missing).

---

## Secondary Forwarders (since v0.9.0)

In addition to the (mandatory) primary forwarder, up to **10 secondary forwarders** can be configured. They receive a copy of every successfully forwarded inbound document.

```
                  primary success ──┐
                                    │   (async, fire-and-forget)
                                    ▼
                          secondary #1 ──> secondary #2 ──> ...
```

| Aspect | Primary | Secondary |
|--------|---------|-----------|
| Required | Yes | No |
| Drives transaction status | Yes (`FORWARDED` / `PERMANENTLY_FAILED`) | No (no effect) |
| Drives MLS response | Yes | No |
| Retries on failure | Yes (`retry.forwarding.*`) | No |
| Circuit breaker | Yes (`phoss-ap-forwarder`) | No |
| Persisted attempt records | Yes (`inbound_forwarding_attempt`) | No (log only) |
| OpenTelemetry span | `phoss.ap.inbound.forward` | `phoss.ap.inbound.forward.secondary` |
| Triggered on primary failure | n/a | Never — only after primary success |

Secondaries are dispatched asynchronously, one task per inbound transaction, iterating sequentially across all configured secondaries. A failure in one secondary does not block the others. See [Configuration Properties — Secondary Forwarders](Configuration-Properties#forwarding-secondary) for the configuration keys.

## Forwarding Lifecycle

Every forwarding attempt follows the same lifecycle regardless of mode:

```
RECEIVED  ──>  FORWARDING  ──>  FORWARDED           (success)
                    │
                    └──>  FORWARD_FAILED             (retry scheduled)
                              │
                              └──>  PERMANENTLY_FAILED  (max retries exhausted)
```

1. **RECEIVED** — Document stored, awaiting forwarding.
2. **FORWARDING** — Forwarding attempt in progress.
3. **FORWARDED** — Successfully delivered to Receiver Backend.
4. **FORWARD_FAILED** — Attempt failed, retry scheduled with exponential backoff.
5. **PERMANENTLY_FAILED** — Maximum retries exhausted. An MLS rejection (RE) with status reason FD (Failure of Delivery) is sent back to C2.

Each attempt (success or failure) is recorded in the `inbound_forwarding_attempt` table with:
- `attempt_dt` — When the attempt occurred
- `attempt_status` — `success` or `failed`
- `error_code` — Machine-readable error classification (null on success)
- `error_details` — Human-readable error description (null on success)

## Error Codes

Each forwarding mode produces specific error codes on failure:

| Mode | Error code | Meaning |
|------|-----------|---------|
| HTTP | `http_status` | Non-2xx HTTP status code |
| HTTP | `http_response_error` | Response body could not be parsed as JSON (sync mode) |
| HTTP | `http_sync_no_retry` | Receiver returned `"retry": "none"` in sync response (no retry) |
| HTTP | `http_io_error` | Network or I/O error during HTTP communication |
| HTTP | `http_error` | Unexpected exception during HTTP forwarding |
| HTTP | `http_configuration_error` | Invalid forwarding mode configuration |
| S3 | `s3-error` | S3 SDK HTTP response indicates failure |
| S3 | `s3_error` | Exception during S3 upload |
| SFTP | `sftp_execution` | SFTP upload command failed |
| SFTP | `sftp_error` | JSch connection or transmission error |
| SFTP | `sftp_exception` | Unexpected exception during SFTP upload |
| General | `forward_exception` | Internal exception caught by the orchestrator |

## Retry Configuration

Failed forwarding attempts are retried with exponential backoff. A periodic scheduler checks for retry-eligible transactions.

| Property | Default | Description |
|----------|---------|-------------|
| `retry.forwarding.max-attempts` | `3` | Maximum number of forwarding attempts before permanent failure |
| `retry.forwarding.initial-backoff.ms` | `60000` (1 min) | Delay before the first retry |
| `retry.forwarding.backoff-multiplier` | `2.0` | Multiplier applied to the backoff for each subsequent retry |
| `retry.forwarding.max-backoff.ms` | `3600000` (1 hour) | Upper bound on retry delay |
| `retry.scheduler.interval.ms` | `60000` (1 min) | How often the scheduler checks for retry-eligible transactions |

The retry scheduler claims each transaction atomically right before forwarding it (`forward_failed` → `forwarding`), so multiple AP instances can process retries concurrently without forwarding a document twice. See [Work Distribution across Instances](Architecture-Overview#work-distribution-across-instances).

## Circuit Breaker

Forwarding is protected by a circuit breaker (`phoss-ap-forwarder`) that temporarily halts forwarding attempts when repeated failures are detected, preventing cascading failures.

| Property | Default | Description |
|----------|---------|-------------|
| `circuit-breaker.failure-threshold` | `5` | Consecutive failures before the circuit opens |
| `circuit-breaker.open-duration.ms` | `60000` (1 min) | How long the circuit stays open before allowing a test request |
| `circuit-breaker.half-open-max-attempts` | `1` | Number of test requests allowed in half-open state |
