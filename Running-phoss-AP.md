# Running phoss AP

This page describes how to build and run the phoss AP application.

## Prerequisites

- **Java 21** or later
- **Apache Maven 3.9+**
- **PostgreSQL 14+** or **MySQL 8.0+** (as the database backend)
- **Docker** (optional, for database or containerized deployment)

## Building from Source

```bash
git clone https://github.com/phax/phoss-ap.git
cd phoss-ap
mvn clean package
```

This produces an executable Spring Boot JAR at `phoss-ap-webapp/target/phoss-ap-webapp-<version>.jar`.

To skip tests during the build:

```bash
mvn clean package -DskipTests
```

## Database Setup

phoss AP requires either a PostgreSQL or a MySQL database. The schema is created automatically via Flyway on first startup.

### Option 1: Docker (recommended for development)

A Docker Compose file is included for quickly starting both PostgreSQL and MySQL instances:

```bash
docker compose -f unittest-db-docker-compose.yml up -d
```

This starts:
- **PostgreSQL** on port 5432 — Database: `phoss-ap`, User: `peppol`, Password: `peppol`
- **MySQL** on port 3306 — Database: `phoss-ap`, User: `peppol`, Password: `peppol`

To stop and remove the databases:

```bash
docker compose -f unittest-db-docker-compose.yml down
```

### Option 2: Existing PostgreSQL

Create a database and user manually:

```sql
CREATE DATABASE "phoss-ap";
CREATE USER peppol WITH PASSWORD 'peppol';
GRANT ALL PRIVILEGES ON DATABASE "phoss-ap" TO peppol;
```

Then configure the connection in `application.properties`:

```properties
phossap.jdbc.database-type=postgresql
phossap.jdbc.driver=org.postgresql.Driver
phossap.jdbc.url=jdbc:postgresql://your-host:5432/phoss-ap
phossap.jdbc.user=peppol
phossap.jdbc.password=peppol
phossap.jdbc.schema=ap
```

### Option 3: Existing MySQL

Create a database and user manually:

```sql
CREATE DATABASE `phoss-ap` DEFAULT CHARACTER SET utf8mb4;
CREATE USER 'peppol'@'%' IDENTIFIED BY 'peppol';
GRANT ALL PRIVILEGES ON `phoss-ap`.* TO 'peppol'@'%';
```

All tables of phoss AP are created with the character set `utf8mb4` and its default collation (`utf8mb4_0900_ai_ci` on MySQL 8).
Creating the database with `DEFAULT CHARACTER SET utf8mb4` and no other collation keeps the tables of other components (Peppol Reporting, Flyway history) consistent with them.

Then configure the connection in `application.properties`:

```properties
phossap.jdbc.database-type=mysql
phossap.jdbc.driver=com.mysql.cj.jdbc.Driver
phossap.jdbc.url=jdbc:mysql://your-host:3306/phoss-ap?useUnicode=true&useJDBCCompliantTimezoneShift=true&useLegacyDatetimeCode=false
phossap.jdbc.user=peppol
phossap.jdbc.password=peppol
```

---

## Running the Application

### Standalone JAR

The simplest way to run phoss AP (replace `x.y.z` with the actual version number, e.g. `0.2.0`):

```bash
java -jar phoss-ap-webapp/target/phoss-ap-webapp-x.y.z.jar
```

The application starts on port 8080 by default. The AS4 endpoint is available at `http://localhost:8080/as4`.

### Custom Configuration

phoss AP uses the [ph-config](https://github.com/phax/ph-commons/wiki/ph-config) configuration resolution. Properties can be provided in several ways:

**1. Private properties file** (recommended for secrets):

Create `application-private.properties` in the classpath or working directory:

```properties
peppol.owner.seatid=POP000306
org.apache.wss4j.crypto.merlin.keystore.file=/path/to/your-keystore.p12
org.apache.wss4j.crypto.merlin.keystore.password=your-password
phase4.api.requiredtoken=your-secret-token
sentry.dsn=https://key@sentry.io/project
```

Run with the Spring profile:

```bash
java -jar phoss-ap-webapp/target/phoss-ap-webapp-x.y.z.jar \
  --spring.profiles.active=private
```

**2. System properties** (command line):

```bash
java -Dpeppol.owner.seatid=POP000306 \
     -Dphossap.jdbc.url=jdbc:postgresql://db-host:5432/phoss-ap \
     -jar phoss-ap-webapp/target/phoss-ap-webapp-x.y.z.jar
```

**3. Environment variables**:

Properties can also be provided as environment variables by replacing dots with underscores and uppercasing (Spring Boot relaxed binding):

```bash
export PHOSSAP_JDBC_URL=jdbc:postgresql://db-host:5432/phoss-ap
export PEPPOL_OWNER_SEATID=POP000306
java -jar phoss-ap-webapp/target/phoss-ap-webapp-x.y.z.jar
```

### JVM Tuning

For production deployments:

```bash
java -Xms512m -Xmx2g \
     -Djava.security.egd=file:/dev/urandom \
     -jar phoss-ap-webapp/target/phoss-ap-webapp-x.y.z.jar
```

---

## Docker Deployment

### Building the Docker Image

The `Dockerfile` downloads the executable JAR of a released version from the GitHub release - a local build is never used, and no local build tools are required.
The build argument `VERSION` is required:

```bash
docker build --build-arg VERSION=0.15.1 -t phelger/phoss-ap .
```

`docker/build-all.sh [version]` builds and pushes the image `phelger/phoss-ap` for linux/amd64 and linux/arm64; without the parameter, the version set in the script is used.
The image `phelger/phoss-ap-arm64` (linux/arm64 only) is still built for backwards compatibility only - use `phelger/phoss-ap` instead (up to v0.14.0, `phelger/phoss-ap` was for linux/amd64 only).

### Running with Docker

```bash
docker run -d \
  --name phoss-ap \
  -p 8080:8080 \
  -e PHOSSAP_JDBC_URL=jdbc:postgresql://host.docker.internal:5432/phoss-ap \
  -e PHOSSAP_JDBC_USER=peppol \
  -e PHOSSAP_JDBC_PASSWORD=peppol \
  -e PEPPOL_OWNER_SEATID=POP000306 \
  -v /path/to/keystore:/config/keystore.p12:ro \
  -v /path/to/data:/var/phoss-ap/data \
  phelger/phoss-ap
```

### Docker Compose (full stack)

A `docker-compose.yml` for running phoss AP with PostgreSQL:

```yaml
services:
  postgres:
    image: postgres:latest
    restart: always
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: phoss-ap
      POSTGRES_USER: peppol
      POSTGRES_PASSWORD: peppol
    volumes:
      - pg18data:/var/lib/postgresql

  phoss-ap:
    image: phelger/phoss-ap
    restart: always
    ports:
      - "8080:8080"
    environment:
      PHOSSAP_JDBC_URL: jdbc:postgresql://postgres:5432/phoss-ap
      PHOSSAP_JDBC_USER: peppol
      PHOSSAP_JDBC_PASSWORD: peppol
      PEPPOL_STAGE: test
      PEPPOL_OWNER_SEATID: POP000306
      PHASE4_ENDPOINT_ADDRESS: https://your-ap.example.com/as4
      FORWARDING_MODE: http_post_async
      FORWARDING_HTTP_ENDPOINT: http://your-backend:8888/forwarding
    volumes:
      - ap-data:/var/phoss-ap/data
      - ./keystore.p12:/config/keystore.p12:ro
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://localhost:8080/actuator/health || exit 1"]
      interval: 30s
      timeout: 5s
      retries: 3
    depends_on:
      - postgres

volumes:
  pg18data:
  ap-data:
```

Start:

```bash
docker compose up -d
```

#### Using an `application.properties` file instead of environment variables

Instead of passing every property as an environment variable, the properties can be provided in a file that is mounted into the container.
The image's entrypoint is fixed, so the file is registered via the `config.file` system property, which is passed through the standard `JAVA_TOOL_OPTIONS` environment variable (see [ph-config](https://github.com/phax/ph-commons/wiki/ph-config)).

The file has priority 200, so it overrides the defaults of the bundled `application.properties`.
You only need to list the properties you want to change.
Note that environment variables (priority 300) and system properties (priority 400) still take precedence over the file.

`docker-compose.yml`:

```yaml
services:
  postgres:
    image: postgres:latest
    restart: always
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: phoss-ap
      POSTGRES_USER: peppol
      POSTGRES_PASSWORD: peppol
    volumes:
      - pg18data:/var/lib/postgresql

  phoss-ap:
    image: phelger/phoss-ap
    restart: always
    ports:
      - "8080:8080"
    environment:
      JAVA_TOOL_OPTIONS: -Dconfig.file=/config/application.properties
    volumes:
      - ap-data:/var/phoss-ap/data
      - ./application.properties:/config/application.properties:ro
      - ./keystore.p12:/config/keystore.p12:ro
    healthcheck:
      test: ["CMD-SHELL", "wget -qO- http://localhost:8080/actuator/health || exit 1"]
      interval: 30s
      timeout: 5s
      retries: 3
    depends_on:
      - postgres

volumes:
  pg18data:
  ap-data:
```

`application.properties` (next to the `docker-compose.yml`):

```properties
phossap.jdbc.url=jdbc:postgresql://postgres:5432/phoss-ap
phossap.jdbc.user=peppol
phossap.jdbc.password=peppol

peppol.stage=test
peppol.owner.seatid=POP000306
phase4.endpoint.address=https://your-ap.example.com/as4

org.apache.wss4j.crypto.merlin.keystore.file=/config/keystore.p12
org.apache.wss4j.crypto.merlin.keystore.password=your-password
org.apache.wss4j.crypto.merlin.keystore.alias=your-alias
org.apache.wss4j.crypto.merlin.keystore.private.password=your-password

forwarding.mode=http_post_async
forwarding.http.endpoint=http://your-backend:8888/forwarding
```

Start:

```bash
docker compose up -d
```

### Data Directory

*Since 0.12.0.* The image sets `GLOBAL_DATAPATH=/var/phoss-ap/data/`, so all runtime data — stored
documents and AS4 dumps — is written below the `/var/phoss-ap/data` volume that the image declares.
Mount a named volume or a host directory there to keep the data across container recreations.

Before 0.12.0 the image had no such default, and the `global.datapath=generated/` value of the
bundled `application.properties` was resolved relative to the working directory `/`. Data therefore
ended up in `/generated` inside the container — outside of every volume, and lost when the container
was removed. If you are upgrading from an older image and mounted `/var/phoss-ap/data` without also
setting `GLOBAL_DATAPATH`, check the old location for data first.

### Running as a non-root User

*Since 0.12.0.* The image runs as `root` by default, but can be run as an arbitrary non-root UID, as
required by Kubernetes namespaces enforcing the `restricted` PodSecurity profile and by OpenShift:

```bash
docker run -d --name phoss-ap -p 8080:8080 \
  --user 10001:0 \
  -e PHOSSAP_JDBC_URL=jdbc:postgresql://host.docker.internal:5432/phoss-ap \
  -e PHOSSAP_JDBC_USER=peppol \
  -e PHOSSAP_JDBC_PASSWORD=peppol \
  phelger/phoss-ap
```

The Kubernetes equivalent:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - ALL
```

`/app.jar` is world readable, and `/ext` and `/var/phoss-ap/data` are group owned by GID 0 with the
group permissions mirroring the owner permissions — GID 0 is the group Kubernetes uses when
`runAsGroup` is not set. Run with that group (`--user <uid>:0` in Docker) or make the mounted data
volume writable for the pod in another way, e.g. via `fsGroup`.

A **bind-mounted** host directory keeps its host ownership, so it must be writable for the UID the
container runs as. This does not apply to named volumes, which inherit the ownership from the image.

---

## Extensions and Custom Drivers

*Since 0.10.4.* Custom SPI implementations (notification handlers, verifiers, document forwarders, …) and additional JDBC drivers can be added **without rebuilding the application jar**. Drop a thin jar into the extension directory that the AP puts on its classpath at startup:

* **Standalone JAR** — set `LOADER_PATH` to a directory of extra jars:

  ```bash
  LOADER_PATH=./ext java -jar phoss-ap-webapp-x.y.z.jar
  ```

* **Docker** — the image already sets `LOADER_PATH=/ext`, so bind-mount a directory of jars:

  ```bash
  docker run -d --name phoss-ap -p 8080:8080 \
    -v /path/to/ext:/ext \
    ... \
    phelger/phoss-ap
  ```

See [[Runtime Extensions]] for the full mechanism, the list of available SPIs, packaging rules, and a Docker "bake into a derived image" recipe.

---

## Minimum Configuration for Production

The following properties **must** be configured before running in production:

| Property | Description |
|----------|-------------|
| `peppol.stage` | Set to `prod` for the production Peppol network |
| `peppol.owner.seatid` | Your assigned Peppol Seat ID (e.g. `POP000306`) |
| `peppol.owner.countrycode` | 2-letter country code of the AP operator |
| `phase4.endpoint.address` | The public AS4 endpoint URL (e.g. `https://ap.example.com/as4`) |
| `org.apache.wss4j.crypto.merlin.keystore.file` | Path to your Peppol AP certificate keystore |
| `org.apache.wss4j.crypto.merlin.keystore.password` | Keystore password |
| `org.apache.wss4j.crypto.merlin.keystore.alias` | Key alias within the keystore |
| `org.apache.wss4j.crypto.merlin.keystore.private.password` | Private key password |
| `org.apache.wss4j.crypto.merlin.truststore.file` | Set to `truststore/2025/ap-prod-truststore.p12` for production |
| `smpclient.truststore.path` | Set to `truststore/2025/smp-prod-truststore.p12` for production |
| `phossap.jdbc.database-type` | `PostgreSQL` or `MySQL` |
| `phossap.jdbc.url` | Database JDBC URL |
| `phossap.jdbc.user` | Database user |
| `phossap.jdbc.password` | Database password |
| `phase4.api.requiredtoken` | A strong, random API token |
| `forwarding.mode` | One of: `http_post_sync`, `http_post_async`, `s3_link`, `sftp`, `filesystem` |
| `forwarding.http.endpoint` | (if HTTP mode) URL of the Receiver Backend |

See [Configuration Properties](Configuration-Properties) for the full reference.

---

## Health Check

The Spring Boot Actuator health endpoint is available at:

```
GET http://localhost:8080/actuator/health
```

This can be used for Docker health checks, load balancer probes, and monitoring.
It answers HTTP `200` with `{"status":"UP"}` if all checks pass and HTTP `503` with `{"status":"DOWN"}` otherwise.

Since v0.15.2 it contains these checks of phoss AP:

| Name | Checks |
|------|--------|
| `database` | A connection from the pool of the AP database (`phossap.jdbc.*`) is taken and validated |
| `peppolReporting` | The Peppol Reporting backend can reach its storage (`peppol.reporting.*`) |

Each check is reported as `DOWN` if it does not answer within `management.health.database.timeout` (default `2s`), also when the database hangs instead of refusing connections.
A still running check is not started again by the next request, so a hanging database does not block more and more threads.

Spring Boot additionally offers two groups of checks, which are meant for Kubernetes:

| Endpoint | Contains | Consequence of `DOWN` |
|----------|----------|------------------------|
| `/actuator/health/readiness` | `readinessState`, `database`, `peppolReporting` | The instance gets no traffic until it is `UP` again |
| `/actuator/health/liveness` | `livenessState` only | The instance is restarted |

The databases are intentionally not part of the liveness group: restarting the AP does not fix a database outage.
Use them like this in a Kubernetes deployment:

```yaml
readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
  periodSeconds: 10
  timeoutSeconds: 5
livenessProbe:
  httpGet:
    path: /actuator/health/liveness
    port: 8080
  periodSeconds: 30
  timeoutSeconds: 5
```

The official Docker image already defines a `HEALTHCHECK` on this endpoint:

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health || exit 1
```

---

## Multi-Instance Deployment

phoss AP supports running multiple instances against the same database (PostgreSQL or MySQL). All schedulers (retry, archival) run on every instance; each transaction is claimed atomically before it is processed, so no two instances process the same one. See [Architecture Overview](Architecture-Overview#multi-instance-deployment) for details.

Key settings for multi-instance:
- **`peppol.reporting.schedule.enabled`**: Set to `true` on exactly one instance to submit Peppol reports. Set to `false` on all other instances.
- **`startup.recovery.enabled`**: Must be `false` on all instances (default since v0.14.0) - in-flight transactions of a stopped instance are recovered by the retry scheduler after `recovery.grace-period.in-flight` (received documents after `recovery.grace-period.received`). See [Stale Transaction Recovery](Architecture-Overview#stale-transaction-recovery).

---

## Reverse Proxy

When running behind a reverse proxy (nginx, Apache, etc.), configure:

```properties
server.forward-headers-strategy=native
phase4.endpoint.address=https://your-public-hostname/as4
```

Example nginx configuration:

```nginx
server {
    listen 443 ssl;
    server_name ap.example.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        client_max_body_size 100M;
    }
}
```

---

## Troubleshooting

### <a name="startup-checks"></a>Startup Checks

*Since 0.13.3*

At startup the AP checks its configuration in two phases and reports **all** findings of a phase at
once, instead of stopping at the first problem. If at least one finding is an error, the start stops
with an `InitializationException` that lists every error, e.g.:

```
phoss AP does not start: 2 error(s) in the pre-init startup checks - fix the configuration
  * peppol-seat-id: The configured Peppol Seat ID 'XYZ' does not match the syntactical requirements.
  * peppol-receiver-check: Receiver check mode 'smp' requires configuration property 'peppol.smp.url' to be set
```

Warnings are logged with the prefix `Startup check '<name>'` and do not stop the start.

| Check | Phase | Verifies |
|---|---|---|
| `outbound-tls-truststore` | pre-init | The JVM trust store for outbound HTTPS (`javax.net.ssl.trustStore` or the JRE default) can be loaded and contains trust anchors |
| `peppol-stage` | pre-init | `peppol.stage` is set and valid |
| `peppol-seat-id` | pre-init | `peppol.owner.seatid` is a syntactically valid Seat ID |
| `peppol-owner-country` | pre-init | `peppol.owner.countrycode` is a syntactically valid country code |
| `peppol-receiver-check` | pre-init | Mode `smp` requires `peppol.smp.url` and `phase4.endpoint.address`, mode `sml` requires `phase4.endpoint.address`. Mode `none` is a **warning** |
| `phase4-endpoint-address` | pre-init | If set: `phase4.endpoint.address` is an absolute URL using `https` on port 443. An **error** in the production network, a **warning** in the test network |
| `api-token` | pre-init | `phase4.api.requiredtoken` is set. Shorter than 16 characters is a **warning**. The development token from the default `application.properties` is logged as an error in the production network (the start is not prevented) and is a **warning** in the test network |
| `database-type` | pre-init | `phossap.jdbc.database-type` is set and supported |
| `storage` | pre-init | `storage.mode` is valid. `filesystem`: the paths are set, and an existing path is a writable directory. `s3`: region and bucket are set. `spi`: `storage.spi.id` is set and a provider with that ID exists |
| `forwarding` | pre-init | The modes of the primary, the secondary and the MLS copy forwarders are valid, at most 10 secondary forwarders, the forwarder provider SPI IDs are set and unique, and every forwarder with mode `spi` references an existing provider |
| `retry-scheduler` | pre-init | `retry.scheduler.batch-size` >= 1 and `retry.scheduler.interval` >= 1 ms |
| `phase4-sending` | pre-init | `phase4.send.timeout.connect` and `phase4.send.timeout.response` >= 1 ms, `phase4.send.http-retry.max-retries` >= 0 and `phase4.send.http-retry.interval` >= 0. A **warning** if the estimated longest sending attempt is not shorter than `recovery.grace-period.in-flight` |
| `archival-scheduler` | pre-init | If enabled: `archival.scheduler.batch-size` >= 1 and `archival.scheduler.interval` >= 1 ms |
| `cleanup-scheduler` | pre-init | If enabled: the archival scheduler is enabled, `cleanup.scheduler.retention` is at least 2 days and greater than 2x the archival interval, batch size >= 1, interval >= 1 ms |
| `dirsender-configuration` | pre-init | If enabled: `dirsender.directory` is set and is an existing directory (only if `phoss-ap-dirsender` is on the classpath) |
| `as4-keystore` | post-init | The AS4 key store and the private key with the configured alias can be loaded |
| `peppol-ap-certificate` | post-init | The certificate of the AS4 private key is a Peppol AP certificate of the configured stage |
| `peppol-seat-id-certificate` | post-init | `peppol.owner.seatid` equals the subject CN of the AP certificate, because it is sent as the AS4 PartyId |
| `document-verifiers` | post-init | The IDs of the inbound and outbound document verifier SPIs are set and unique |
| `tls-certificate-separation` | post-init | The TLS server certificate of the embedded web server (`server.ssl.*`) does not use the key of the Peppol AP certificate. If TLS is terminated in front of phoss AP, a **warning** says that it could not be checked |

The pre-init checks run before the database is touched. If one of them fails, the post-init checks
are not run. Extensions can add their own checks, see
[Runtime Extensions](Runtime-Extensions#startup-checks).

### Database Connection Failures

If the AP fails to start with a database connection error:
1. Verify the database (PostgreSQL or MySQL) is running and accessible on the configured host/port
2. Check that the database, user, and schema exist
3. If using Docker, ensure the database container is fully started before the AP container

### AS4 Message Dumps

Enable AS4 message dumps for debugging:

```properties
phase4.dump.path=/var/phoss-ap/data/phase4-dumps/
```

This writes all incoming and outgoing AS4 messages to disk for inspection.

### Debug Logging

Enable SQL and transaction debug logging:

```properties
phossap.jdbc.debug.sql=true
phossap.jdbc.debug.transactions=true
phossap.jdbc.debug.connections=true
```
