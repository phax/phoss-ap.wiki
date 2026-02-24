# Receiving Process

## Overview

The receiving process handles inbound Peppol documents arriving at the AP (C3) via AS4 from a remote sending AP (C2) and forwards them to the Receiver Backend (an internal system within C3).

## Process Steps

1. **Receive via AS4** - phase4 servlet receives the AS4 message. Duplicate detection is applied (configurable: reject or store-and-flag).
2. **Store in database** - The document, metadata, and phase4 Incoming ID are persisted to the `inbound_transaction` table in PostgreSQL.
3. **If storage fails** - Respond with an AS4 error to the remote sending AP (C2). The transaction is not recorded.
4. **Forward to Receiver Backend** - Deliver the document via the configured forwarding mode (per AP instance):
   - HTTP POST (async reporting)
   - HTTP POST with sync response (C4 country code in response)
   - S3 + link forwarding
   - SFTP
5. **Record forwarding attempt** - Insert a row into `inbound_forwarding_attempt` with the outcome (success or failure + error details). Update the parent `inbound_transaction` status accordingly.
6. **If forwarding fails** - The document will be retried by a periodic scheduler. Each retry creates a new `inbound_forwarding_attempt` row.
7. **Reporting** - Either triggered synchronously (from HTTP POST response containing C4 country code) or asynchronously (Receiver Backend calls reporting API with SBDH Instance ID + C4 country code).
8. **On permanent forwarding failure** - Notification via generic interface.

## Sequence Diagram: Receiving and Forwarding

```mermaid
sequenceDiagram
    participant RA as Remote AP (C2)
    participant PS as phase4 Servlet
    participant DB as DB
    participant FM as Forwarding Module
    participant RB as Receiver Backend

    RA->>PS: AS4 UserMessage

    PS->>DB: 1. Duplicate check
    DB-->>PS: result
    note over PS: If duplicate and reject mode: return AS4 error

    PS->>DB: 2. Store doc in inbound_transaction
    note over PS: If store fails: return AS4 error
    DB-->>PS: stored OK

    PS-->>RA: AS4 Receipt

    PS->>FM: 3. Forward
    FM->>RB: Deliver SBD
    RB-->>FM: Response (sync mode: C4 country in response)

    PS->>DB: 4. Insert forwarding attempt row
    PS->>DB: 5. Update inbound_transaction status

    opt Sync reporting mode
        PS->>DB: Store reporting record
    end
```

### Async Reporting Flow (separate API call from Receiver Backend)

```mermaid
sequenceDiagram
    participant RB as Receiver Backend
    participant API as Reporting API
    participant DB as DB

    RB->>API: Report message (SBDH Instance ID, C4 country code)
    API->>DB: Lookup inbound transaction by SBDH Instance ID
    DB-->>API: transaction data
    API->>DB: Store reporting record (C4 country + data from SBDH)
    API-->>RB: OK
```

### Forwarding Retry Flow (periodic scheduler)

```mermaid
sequenceDiagram
    participant S as Scheduler
    participant DB as DB
    participant FM as Forwarding Module
    participant RB as Receiver Backend

    S->>DB: Query inbound_transaction where status = failed
    DB-->>S: list of pending

    loop For each failed transaction
        S->>FM: Forward
        FM->>RB: Deliver SBD
        RB-->>FM: result
        FM-->>S: result

        S->>DB: Insert forwarding attempt row
        S->>DB: Update inbound_transaction status

        opt Max retries exhausted
            S->>S: Trigger notification
        end
    end
```

## Inbound Message Metadata

### `inbound_transaction` (one row per received document)

| Field | Description |
|-------|-------------|
| Incoming ID | Unique ID assigned by phase4 on receipt |
| AS4 Message ID | The AS4 Message ID from the inbound message |
| SBDH Instance ID | The Peppol SBDH Instance Identifier |
| Business Document ID | Optional: the ID from the business document itself |
| Receiving timestamp | Date and time when the message was received |
| Document bytes | The raw received document payload |
| Transaction Status | Current state (received, forwarded, forward_failed, permanently_failed) |
| Duplicate flag | Whether this message was detected as a duplicate |
| Reporting status | Whether the reporting record has been created (pending, reported) |
| C4 Country Code | Country of the final receiver (C4), provided via reporting API or sync response |

### `inbound_forwarding_attempt` (one row per forwarding try)

| Field | Description |
|-------|-------------|
| Inbound Transaction ID | FK to the parent inbound transaction |
| Attempt timestamp | Date and time of this forwarding attempt |
| Attempt status | Outcome of this attempt (success, failed) |
| Error details | Error message or reason for failure (null on success) |
