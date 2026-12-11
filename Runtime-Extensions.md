# Runtime Extensions

*Since 0.10.4*

phoss-ap can be extended at runtime with your own code — custom SPI implementations (notification
handlers, verifiers, document forwarders, ...) and additional JDBC drivers — **without rebuilding the
application jar**. You compile a small, thin jar of your own classes and drop it into an *extension
directory* that the AP adds to its classpath on startup.

> **Requires phoss-ap 0.10.4 or later.**
> The mechanism relies on the Spring Boot `PropertiesLauncher` layout and the `LOADER_PATH`
> environment variable, both of which were introduced in **0.10.4**. On earlier versions the
> application jar uses the plain `JarLauncher` and ignores `LOADER_PATH`; extensions must instead be
> compiled into a custom build.

## Table of Contents

* [How it works](#how)
* [Available extension points](#spis)
* [Startup checks](#startup-checks)
* [Breaking SPI changes in 0.15.0](#breaking-0150)
* [Breaking SPI changes in 0.14.0](#breaking-0140)
* [Breaking SPI changes in 0.12.0](#breaking-0120)
* [Writing an extension](#writing)
* [Registering the SPI implementation](#registering)
* [Loading it — plain JVM / shell script](#load-shell)
* [Loading it — Docker bind mount](#load-mount)
* [Loading it — Docker baked into an image](#load-bake)
* [Confirming it is working](#confirm)
* [Custom JDBC drivers](#drivers)
* [Reference module: phoss-ap-extension-demo](#demo)

# <a name="how"></a>How it works

The `phoss-ap-webapp` Spring Boot jar is repackaged with the **`ZIP` layout**, which selects Spring
Boot's [`PropertiesLauncher`](https://docs.spring.io/spring-boot/specification/executable-jar/property-launcher.html)
instead of the default `JarLauncher`. `PropertiesLauncher` appends every location listed in the
**`LOADER_PATH`** environment variable (or the `-Dloader.path` system property) to the runtime
classpath. Directories are scanned recursively for `*.jar` files.

The official Docker image sets:

```dockerfile
ENV LOADER_PATH=/ext
```

and creates `/ext` as a plain directory. Any jar placed in `/ext` therefore joins the same
classpath as the application. Because all phoss-ap extension points are plain
[`java.util.ServiceLoader`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ServiceLoader.html)
lookups, an extension jar that carries the right `META-INF/services` entries is discovered
automatically — there is no further wiring, configuration flag, or restart hook.

```
+------------------------------+
|   phoss-ap-webapp.jar        |   BOOT-INF/lib  (application + shipped deps)
|   (PropertiesLauncher)       |
+--------------+---------------+
               |  LOADER_PATH=/ext
               v
+------------------------------+
|   /ext/my-extension.jar      |   your SPI implementations + META-INF/services
|   /ext/some-jdbc-driver.jar  |   optional extra JDBC driver
+------------------------------+
```

# <a name="spis"></a>Available extension points

All of the following are `java.util.ServiceLoader` SPIs defined in the `phoss-ap-api` module
(package `com.helger.phoss.ap.api.spi`). Implement one or more of them:

| SPI interface | Purpose | Cardinality |
|---------------|---------|-------------|
| `IAPLifecycleEventSPI` | Receive **success/lifecycle** callbacks — document received / forwarded / sent, reporting success, MLS correlation, scheduler cycle completions. `onInboundDocumentForwarded ()` also carries the `EVerificationResult` of the document *(since 0.12.0)*. `onOutboundDocumentSent ()` and `onInboundMLSCorrelated ()` carry the `IOutboundTransaction` incl. its custom fields *(since 0.14.0)*. | Many |
| `IAPNotificationHandlerSPI` | Receive **failure** callbacks — verification rejections, deferred verifications (`onInboundVerificationDeferred()`, since 0.12.0), duplicate rejection, MLS correlation error, MLS_TO fallback, permanent send/forward failures, unexpected exceptions. `onInboundVerificationRejection ()` also carries the `MlsOutcome` of the rejection *(since 0.12.0)*. `onOutboundPermanentSendingFailure ()` carries the `IOutboundTransaction` incl. its custom fields *(since 0.14.0)*. `onOutboundMlsMissing ()` is called once when no MLS was received for a sent document within `mls.reception.timeout` *(since 0.15.0)*. | Many |
| `IInboundDocumentVerifierSPI` | Optional verification of an inbound document. All registered verifiers must pass for the document to be accepted. Returns a `VerificationOutcome` — `passed ()`, `rejected (...)` or `serviceUnavailable (...)`; the latter is never an implicit rejection, it is handled per `verification.verifier-fail-mode`. `getVerifierName ()` (default: the local class name) names the verifier in logs, error details and MLS responses. The verifiers are invoked ascending by `getPriority ()` (default `0`, the bundled phorm verifier uses `100`) and by `getID ()` for the same priority; the first rejection stops the verification. *Return type and name method since 0.12.0, priority since 0.14.0.* | Many (all must pass) |
| `IOutboundDocumentVerifierSPI` | Optional verification of an outbound document before sending. All registered verifiers must pass. They are invoked in the same order as the inbound verifiers. | Many (all must pass) |
| `IPeppolReceiverCheckSPI` | Decide whether this AP services a given receiver participant. If not, the inbound AS4 message is rejected before database storage. | Many |
| `IDocumentForwarderProviderSPI` | Provide a deployment-specific document forwarder (e.g. a message queue). The AP selects one provider by matching its `getID()` against the configured `forwarding.spi.id` value. | One selected by ID |
| `IAPStartupCheckSPI` | Check the configuration or the environment when the AP starts. A finding at error level stops the start, a warning is only logged. See [Startup checks](#startup-checks). *Since 0.13.3.* | Many |
| `IDocumentPayloadManagerProviderSPI` | Provide a custom document **payload storage** backend (`IDocumentPayloadManager`) — database, object store, queue, anything. Selected when `storage.mode=spi` by matching `getID()` against `storage.spi.id`. Any technology-specific setup (schema, migrations, bucket provisioning) is the provider's own responsibility. *Since 0.10.4.* | One selected by ID |

The built-in modules `phoss-ap-otel` (`IAPLifecycleEventSPI` + `IAPNotificationHandlerSPI`),
`phoss-ap-sentry` (`IAPNotificationHandlerSPI`) and `phoss-ap-validation`
(`I*DocumentVerifierSPI`) are themselves implementations of these SPIs and can be used as
references.

# <a name="startup-checks"></a>Startup checks

*Since 0.13.3*

An `IAPStartupCheckSPI` runs once when the AP starts. It has three methods:

* `getCheckName ()` - a short name for the log, e.g. `my-extension-config`.
* `getPhase ()` - when the check runs, see the table below.
* `performCheck (ErrorList)` - add the findings to the list. Create them with
  `APStartupCheckError.create (sCheckName, sText)` (error - stops the start) or
  `APStartupCheckError.createWarning (sCheckName, sText)` (warning - only logged).
  An empty list means the check passed.

| Phase (`EAPStartupCheckPhase`) | Runs | What a check may use |
|---|---|---|
| `PRE_INIT` | After the global settings, before the database, the managers or the AS4 stack are initialised | The configuration and the environment only |
| `POST_INIT` | After the database, the managers and the AS4 setup (incl. the crypto factory), before the Peppol receiver setup, the startup recovery and the schedulers | Also the AS4 configuration and the crypto factory |

All checks of a phase run, even after the first error, and all findings are reported together. If
at least one finding is an error, the start stops after that phase with one
`InitializationException` that lists every error; `POST_INIT` is not run on top of a broken
configuration. A check that throws an exception counts as a failed check, never as a passed one.

The built-in checks run first (see [Startup Checks](Running-phoss-AP#startup-checks)), followed by
the SPI checks, ordered by `getCheckName ()`. Register the implementation in
`META-INF/services/com.helger.phoss.ap.api.spi.IAPStartupCheckSPI`. A single check cannot be switched
off by configuration.

```java
@IsSPIImplementation
public final class MyStartupCheckSPI implements IAPStartupCheckSPI
{
  public String getCheckName ()
  {
    return "my-extension-config";
  }

  public EAPStartupCheckPhase getPhase ()
  {
    return EAPStartupCheckPhase.PRE_INIT;
  }

  public void performCheck (final ErrorList aErrors)
  {
    if (StringHelper.isEmpty (APConfigProvider.getConfig ().getAsString ("myext.endpoint")))
      aErrors.add (APStartupCheckError.create (getCheckName (), "'myext.endpoint' must be configured"));
  }
}
```

# <a name="breaking-0150"></a>Breaking SPI changes in 0.15.0

Version 0.15.0 adds a callback for a sent document whose MLS did not arrive in time (issue
[#129](https://github.com/phax/phoss-ap/issues/129)). **Every external implementation must
implement it**, or it will no longer compile against `phoss-ap-api` 0.15.0.

| Interface | New method |
|-----------|------------|
| `IAPNotificationHandlerSPI` | `onOutboundMlsMissing (IOutboundTransaction, Duration aTimeout)` |

See [Missing MLS of a sent document](Message-Level-Status#missing-mls-of-a-sent-document-since-v0150).

# <a name="breaking-0140"></a>Breaking SPI changes in 0.14.0

Version 0.14.0 changes three callback signatures, so that an extension gets the full outbound
transaction - including the custom fields `custom1` to `custom3` that the Sender Backend provided on
submission - without a lookup against the internal `phoss-ap-db` module (issue
[#120](https://github.com/phax/phoss-ap/issues/120)). **Every external implementation must be
adapted**, or it will no longer compile against `phoss-ap-api` 0.14.0.

| Interface | Before 0.14.0 | Since 0.14.0 |
|-----------|---------------|--------------|
| `IAPLifecycleEventSPI` | `onOutboundDocumentSent (String sTransactionID, String sSbdhInstanceID, Duration, int)` | `onOutboundDocumentSent (IOutboundTransaction, Duration, int)` |
| `IAPLifecycleEventSPI` | `onInboundMLSCorrelated (String sMlsTransactionID, String sReferencedSbdhInstanceID, String sCorrelatedOutboundTransactionID, EPeppolMLSResponseCode, EMlsReceptionStatus, String, OffsetDateTime, Duration)` | `onInboundMLSCorrelated (String sMlsTransactionID, IOutboundTransaction, EPeppolMLSResponseCode, EMlsReceptionStatus, String, OffsetDateTime, Duration)` |
| `IAPNotificationHandlerSPI` | `onOutboundPermanentSendingFailure (String sTransactionID, String sSbdhInstanceID, String sErrorDetails)` | `onOutboundPermanentSendingFailure (IOutboundTransaction, String sErrorDetails)` |

The removed `String` parameters are available from the transaction: `getID ()` and
`getSbdhInstanceID ()`. The transaction is the state the AP held **before** the event, so its status,
attempt count, completion date time and MLS fields are not yet updated - the other callback
parameters carry the new values.

A document forwarder also gets the correlation of a received MLS on the `IForwardableDocument`:
`correlatedOutboundTransactionID ()` and `correlatedOutboundTransaction ()` - see
[What a forwarder receives](Forwarding-Process#what-a-forwarder-receives-since-v0120).

# <a name="breaking-0120"></a>Breaking SPI changes in 0.12.0

Version 0.12.0 changes five SPI signatures. **Every external implementation must be adapted**, or it
will no longer compile against `phoss-ap-api` 0.12.0. There is no default-method fallback on purpose:
a silently unimplemented callback is worse than a compile error.

| Interface | Before 0.12.0 | Since 0.12.0 |
|-----------|---------------|--------------|
| `IInboundDocumentVerifierSPI` | `@Nullable MlsOutcome verifyInboundDocument (...)` | `VerificationOutcome verifyInboundDocument (...)` |
| `IOutboundDocumentVerifierSPI` | `ESuccess verifyOutboundDocument (...)` | `VerificationOutcome verifyOutboundDocument (...)` |
| `IAPNotificationHandlerSPI` | `onInboundVerificationRejection (String, String, String)` | `onInboundVerificationRejection (String, String, String, MlsOutcome)` |
| `IAPLifecycleEventSPI` | `onInboundDocumentForwarded (String, String, Duration, boolean)` | `onInboundDocumentForwarded (String, String, Duration, boolean, EVerificationResult)` |
| `IDocumentForwarder` | `ForwardingResult forwardDocument (IInboundTransaction)` — abstract | `ForwardingResult forwardDocument (IForwardableDocument)` — abstract; the `IInboundTransaction` overload becomes an adapting `default` |

**`onInboundVerificationRejection` — the new `MlsOutcome`** carries the structured findings that led
to the rejection: the MLS response code plus the individual issues, i.e. the very same data that is
sent to C2 as the negative MLS. It is never `null`, and it is also handed out for a document that
receives no MLS at all (an MLR or an MLS itself), because it describes the *verdict* and not the
message that was sent. A downstream consumer that builds a report from a rejection no longer needs a
second lookup against the REST API.

**`IDocumentForwarder` — the new `IForwardableDocument`.** Forwarding was hard-wired to a *received*
document, which blocks forwarding anything the AP generates itself — a copy of an outbound MLS, for
instance. The document to forward is now described by a neutral
[`ForwardableDocument`](Code-Lists#forwardable-kind-since-v0120) record instead of an
`IInboundTransaction`.

A forwarder implements `forwardDocument (IForwardableDocument)`; the old
`forwardDocument (IInboundTransaction)` remains as a `default` method that adapts its argument via
`ForwardableDocument.fromInbound (...)` and calls the new one, so **callers** need no change at all.
**Implementors do**: the new method is abstract, so a forwarder that implements only the old
signature no longer compiles.

Porting is mechanical — the accessors are record components, not getters:

| Before | After |
|---|---|
| `aTx.getID ()` | `aDoc.id ()` |
| `aTx.getSbdhInstanceID ()` | `aDoc.sbdhInstanceID ()` |
| `aTx.getDocumentPath ()` | `aDoc.documentPath ()` |
| `aTx.getDocumentSize ()` | `aDoc.documentSize ()` |
| `aTx.getReceivedDT ()` | `aDoc.timestamp ()` |
| `aTx.getIncomingID ()` | `aDoc.localID ()` |
| `aTx.getVerificationResult ()` / `getVerificationDetails ()` | `aDoc.verificationResult ()` / `aDoc.verificationDetails ()` |
| `InboundTransactionResponse.fromDomain (aTx)...` | `aDoc.metadataJson ().get ()` |

`documentPath ()` is absolute, so the same forwarder serves the inbound and the outbound storage root
without knowing which it is. `metadataJson ()` is a `Supplier` and may be `null`: the JSON is only
rendered by the forwarders that actually write a sidecar. Because that supplier is a lambda, two
independently built `ForwardableDocument` instances are never `equals ()` — compare them component
wise if you ever need to.

**`onInboundDocumentForwarded` — the new `EVerificationResult`** is the persisted verdict of the
inbound verification, or `null` if no verification was performed. The interesting value is
`REJECTED`: it means the document was forwarded to C4 *despite* having been rejected, which only
happens when [`verification.inbound.rejection-forwarding`](Configuration-Properties#verification)
is set to `retry`. A `best-effort` copy never reaches this callback, because it deliberately bypasses
the forwarding state machine.

# <a name="writing"></a>Writing an extension

Create a normal Maven `jar` module. The single rule that matters is **dependency scope**: everything
the running AP already ships must be `provided`, so it is *not* bundled into your jar. The result is
a *thin* jar containing only your own classes — exactly what belongs in `/ext`.

```xml
<dependencies>
  <!-- Compile against the SPI interfaces, but do NOT bundle them: the AP provides them. -->
  <dependency>
    <groupId>com.helger.phoss.ap</groupId>
    <artifactId>phoss-ap-api</artifactId>
    <scope>provided</scope>
  </dependency>
  <!-- Bundle ONLY dependencies that the AP does not already ship. -->
</dependencies>
```

Apply `provided` to every shared dependency (`phoss-ap-*`, `phase4`, `ph-commons`, `slf4j`, the AWS
SDK, ...) and bundle only what is genuinely unique to your extension. This is what keeps the flat
classpath free of version conflicts. Because the phoss-ap parent POM is a Maven BOM, you can import
it to inherit aligned versions for the `provided` dependencies.

A minimal logging-only implementation of `IAPLifecycleEventSPI` looks like this:

```java
package com.example.myext;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import com.helger.annotation.style.IsSPIImplementation;
import com.helger.phoss.ap.api.spi.IAPLifecycleEventSPI;
// ... interface method parameter imports omitted for brevity

@IsSPIImplementation
public final class MyLifecycleEventSPI implements IAPLifecycleEventSPI
{
  private static final Logger LOGGER = LoggerFactory.getLogger (MyLifecycleEventSPI.class);

  public void onOutboundDocumentSent (final String sTransactionID,
                                      final String sSbdhInstanceID,
                                      final java.time.Duration aSendingDuration,
                                      final int nAttempts)
  {
    LOGGER.info ("Document " + sSbdhInstanceID + " sent after " + nAttempts + " attempt(s)");
    // ... your real integration goes here (message queue, webhook, custom store, ...)
  }

  // ... implement the remaining interface methods
}
```

# <a name="registering"></a>Registering the SPI implementation

Register each implementation the same way phoss-ap's own modules do — a plain text file under
`src/main/resources`, named after the fully-qualified interface name, listing your implementation
class(es), one per line:

```
src/main/resources/
  META-INF/services/
    com.helger.phoss.ap.api.spi.IAPLifecycleEventSPI     -> com.example.myext.MyLifecycleEventSPI
    com.helger.phoss.ap.api.spi.IAPNotificationHandlerSPI -> com.example.myext.MyNotificationHandlerSPI
```

The `@IsSPIImplementation` annotation is a documentation/validation marker; the `META-INF/services`
file is what `ServiceLoader` actually reads.

# <a name="load-shell"></a>Loading it — plain JVM / shell script

Point `LOADER_PATH` at a directory containing your extension jar(s) and launch the application jar
normally. This works because the 0.10.4+ jar uses `PropertiesLauncher`.

```bash
#!/bin/bash
set -euo pipefail

# 1. Build the thin extension jar
mvn -pl my-extension -am package

# 2. Stage it into a local extension directory
mkdir -p ./ext
cp my-extension/target/my-extension-*.jar ./ext/

# 3. Run the AP with the extension directory on the classpath
LOADER_PATH=./ext java -jar phoss-ap-webapp-0.10.4.jar
```

`LOADER_PATH` accepts a comma-separated list, so multiple directories/jars are possible, e.g.
`LOADER_PATH=./ext,./drivers`.

# <a name="load-mount"></a>Loading it — Docker bind mount

The official image already sets `LOADER_PATH=/ext`, so you only need to bind-mount a host directory
that contains your jar(s) at `/ext`:

```bash
mkdir -p ./ext
cp my-extension/target/my-extension-*.jar ./ext/

docker run --rm -p 8080:8080 \
  -v "$(pwd)/ext:/ext" \
  -e PHOSSAP_JDBC_URL=jdbc:postgresql://host.docker.internal:5432/phoss-ap \
  -e PHOSSAP_JDBC_USER=peppol \
  -e PHOSSAP_JDBC_PASSWORD=peppol \
  phelger/phoss-ap
```

`phelger/phoss-ap` is built for linux/amd64 and linux/arm64, so it also runs on Apple Silicon. Up to v0.14.0 it was for linux/amd64 only, and the `phelger/phoss-ap-arm64` image had to be used there - that image is still built for backwards compatibility only.

# <a name="load-bake"></a>Loading it — Docker baked into an image

To ship a self-contained image, layer your extension on top of a phoss-ap image and copy the jar
into `/ext`:

```dockerfile
ARG PHOSS_AP_IMAGE=phelger/phoss-ap:latest
FROM ${PHOSS_AP_IMAGE}

# Keep the image self-contained even on older bases
ENV LOADER_PATH=/ext

COPY target/my-extension-*.jar /ext/my-extension.jar
```

```bash
mvn -pl my-extension -am package
docker build -t phoss-ap-with-my-ext .
docker run --rm -p 8080:8080 \
  -e PHOSSAP_JDBC_URL=jdbc:postgresql://host.docker.internal:5432/phoss-ap \
  -e PHOSSAP_JDBC_USER=peppol \
  -e PHOSSAP_JDBC_PASSWORD=peppol \
  phoss-ap-with-my-ext
```

`/ext` is a plain directory (not a Docker `VOLUME`), so the `COPY` persists into the image and is
overridden cleanly if you later bind-mount a different `/ext`.

# <a name="confirm"></a>Confirming it is working

An SPI implementation is instantiated the first time the AP dispatches to it (and, if you log from
the constructor, at load time). Add a log line to prove the wiring, e.g.:

```
[my-ext] MyLifecycleEventSPI was loaded via SPI
[my-ext] Document 1234-... sent after 1 attempt(s)
```

If you see your log lines as documents flow through the AP, the extension is being loaded and
invoked. If you do **not**, check that:

1. You are running **0.10.4 or later** (earlier jars ignore `LOADER_PATH`).
2. `LOADER_PATH` points at the directory that actually contains the jar.
3. The `META-INF/services/<interface>` file exists in the jar and names the correct class.
4. The jar is *thin* — it must not re-bundle `phoss-ap-api` or other shipped classes.

For deeper diagnosis set `-Dloader.debug=true` (or `_LOADER_DEBUG=true` as an environment variable)
to have `PropertiesLauncher` print the classpath entries it adds.

# <a name="drivers"></a>Custom JDBC drivers

The same directory is the supported way to add a JDBC driver that is not shipped by default. Drop
the driver jar into `/ext` (or your `LOADER_PATH` directory) alongside any driver-specific Flyway
dialect module and configure the database via the standard properties. This keeps proprietary or
heavyweight drivers out of the base image while still making them available at runtime.

**Example — IBM DB2** (experimental, *since 0.10.4*). The IBM `jcc` driver is proprietary and is
therefore not bundled. To run the AP against DB2, place both jars in `/ext`:

```
/ext/jcc-11.5.9.0.jar               # com.ibm.db2:jcc      (JDBC driver)
/ext/flyway-database-db2-<v>.jar    # org.flywaydb:flyway-database-db2  (Flyway dialect)
```

and configure:

```properties
phossap.jdbc.database-type=db2
phossap.jdbc.url=jdbc:db2://<host>:50000/<db>
phossap.jdbc.user=...
phossap.jdbc.password=...
```

Both jars are discovered on the classpath the same way as any extension — the driver via JDBC
registration and the Flyway dialect via its own `ServiceLoader` plugin. Timestamp values are bound
as `java.sql.Timestamp` only on DB2; the other databases are unaffected.

> **Note:** the Peppol Reporting SQL backend (`peppol-reporting-backend-sql`) also supports DB2
> (since `peppol-reporting` 4.2.0), so the reporting database may run on DB2 as well — using the same
> `jcc` driver from `/ext`.

See [[Configuration Properties]] for the full list of database settings.

# <a name="demo"></a>Reference module: phoss-ap-extension-demo

The repository ships a complete, runnable example in the **`phoss-ap-extension-demo`** module. It
contains two logging-only SPI implementations (`DemoLifecycleEventSPI` and
`DemoNotificationHandlerSPI`), a startup check (`DemoStartupCheckSPI`, warns if the JVM default
charset is not UTF-8), their `META-INF/services` registrations, an example `Dockerfile`, and
two helper scripts:

* `assemble.sh` — builds the thin jar and, optionally, a Docker image with the extension baked in
  (it automatically selects the `-arm64` image name and base on macOS).
* `run-docker-ph.sh` — runs that image locally (also selecting the right image on macOS).

Copy that module as the starting point for your own extension. See also
[[Maven Module Structure]] for how it fits into the build, and [[OpenTelemetry Integration]] for a
production example of the lifecycle/notification SPIs in action.
