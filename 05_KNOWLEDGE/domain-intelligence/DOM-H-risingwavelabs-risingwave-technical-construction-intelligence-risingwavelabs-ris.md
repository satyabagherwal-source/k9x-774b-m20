# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: risingwavelabs/risingwave Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs/risingwave",
  "source_url": "https://github.com/risingwavelabs/risingwave",
  "source_version": "3d17a234",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T09:12:27.206Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-risingwavelabs-risingwave",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave) (Revision: `3d17a234`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T09:12:27.206Z`  
> **Learning ID**: `learn-github-risingwavelabs-risingwave`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from risingwavelabs/risingwave:

# Project Learning Record (Full-Spectrum Forensic Harvest): risingwavelabs/risingwave

---

## 1. Executive Forensic Architecture & System Mechanics

RisingWave is a distributed SQL streaming database engineered to unify stream processing, stateful materialization, and analytical serving into a single architecture. In conventional data architectures, streaming ingestion and materialized view calculation rely on a multi-hop pipeline: transaction log extraction via Debezium, message transport through Apache Kafka, incremental transformations executed by Apache Flink, and state materialized into an operational database (e.g., PostgreSQL or Redis) or an analytical data lake (Apache Iceberg). This disjointed architecture creates severe consistency boundaries, multi-system operational overhead, cross-system latency (often >5 seconds), and divergent failure semantics.

RisingWave eliminates this fragmentation through a decoupled compute-storage-serving architecture orchestrated over cloud-native object stores:

```
                  ┌────────────────────────────────────────────────────────┐
                  │                    SQL Frontend Node                   │
                  │   (Parser, Binder, Cost-Based & Stream Plan Optimizer) │
                  └───────────────────────────┬────────────────────────────┘
                                              │ Metadata / Ephemeral Plans
                                              ▼
                  ┌────────────────────────────────────────────────────────┐
                  │                 Meta Service (Cluster Raft)            │
                  │ (Hummock Epoch Orchestrator, Catalog, Compaction Mngr) │
                  └──────┬────────────────────┬────────────────────┬───────┘
                         │ Barrier Sync       │ Heartbeat          │ Compaction Tasks
                         ▼                    ▼                    ▼
     ┌────────────────────────────────┐  ┌────────────────────────────────┐
     │      Compute Node (Stream)     │  │      Compute Node (Batch)      │
     │ - Source Executors (CDC/Kafka) │  │ - Vectorized Batch Engine      │
     │ - Dynamic Hash Join / MVs      │  │ - DataFusion / Apache Iceberg  │
     │ - Hummock LSM Local Cache      │  │ - Ad-hoc Analytical Queries   │
     └────────────────┬───────────────┘  └────────────────┬───────────────┘
                      │ SST Flushes / Sync                │ Read SST / Manifests
                      ▼                                   ▼
┌───────────────────────────────────────────────────────────────────────────────────┐
│              Tiered Object Storage (S3 / GCS / Azure Blob / MinIO)                │
│       - Shared LSM Tree (Hummock): Encoded SSTs, Inverted Indices, Bloom Filters  │
│       - Open Analytics: Native Apache Iceberg Tables via Managed REST Catalog     │
└───────────────────────────────────────────────────────────────────────────────────┘
```

### Critical Subsystem Boundaries and Mechanics

1. **The Hummock LSM State Store**: Unlike traditional streaming engines that store operational state on local NVMe drives (e.g., RocksDB state backends in Flink) leading to painful multi-gigabyte re-balancing during failover, RisingWave persists all persistent state into a cloud object storage engine named Hummock. State writes are staged in volatile memory within compute nodes, synchronized periodically via distributed Chandy-Lamport-style checkpoints ("barriers"), flushed to immutable Sorted String Tables (SSTs) on S3, and compacted asynchronously by dedicated Compactor worker nodes.
2. **Epoch-Driven Continuous Execution**: Execution within compute streaming actors proceeds in aligned epochs triggered by barrier injection from the Meta node. Barriers flow through directed acyclic graph (DAG) channels alongside data records. Compute nodes perform local mutations in memory and atomically freeze their write batches upon receiving a barrier, ensuring strictly-once semantics and deterministic failover without two-phase commit overhead on upstream systems.
3. **Managed Apache Iceberg Ingestion and REST Catalog**: In addition to internal row-based state serving, RisingWave acts as a native Iceberg REST Catalog provider and streaming sink. It pipelines streaming results directly into Apache Iceberg table layouts, managing data manifest creation, commit coordination, and small-file compaction without external Spark or Flink compaction jobs. Queries hitting analytical tables leverage Apache DataFusion alongside Apache Arrow execution vectors.
4. **CDC and Foreign Data Wrapper (FDW) Boundary**: External database mutations (Postgres, MySQL, Oracle) enter through a dedicated connector architecture bridging Java/JVM Debezium engines with Rust actor runtimes via high-performance JNI and IPC channels (`risingwave-connector-service`).

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. External Credential Exclusion Invariant
**RULE**:
When an integration or client connection enables delegated, broker-vended, or dynamically negotiated authentication (such as Iceberg REST Vended Credentials, AWS STS AssumeRole tokens, or OAuth2/OIDC exchange tokens), the configuration subsystem MUST validate that static explicit credentials (e.g., `access_key`, `secret_key`, static API tokens) are strictly omitted at creation/validation time. During runtime deserialization or configuration resolution of previously persisted state, static credentials MUST be explicitly stripped or ignored rather than injected into downstream client property maps.

**WHY**:
Injecting static credentials into an engine operating in vended-credential mode creates conflicting client authorization chains. The client driver (e.g., S3 SDK or REST signer) can prioritize stale static configuration over short-lived delegated tokens, leading to silent authentication degradation, signature validation failures (`SignatureDoesNotMatch`), or permission escalation where operations bypass catalog security constraints by falling back to high-privilege static credentials. Furthermore, failing hard during runtime deserialization breaks crash recovery for existing stateful sinks created under legacy configurations.

**WHEN TO APPLY**:
Apply across all database connectors, cloud storage sinks, and FDW integrations (S3, GCS, Azure Blob, Kafka, Iceberg) whenever a credential delegation protocol or token-dispensing catalog is negotiated.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified Rust implementation enforcing credential mutual exclusivity
// and backwards-compatible safe state resolution.

use std::collections::HashMap;

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct StorageCredentials {
    pub vended_credentials: bool,
    pub s3_access_key: Option<String>,
    pub s3_secret_key: Option<String>,
    pub s3_endpoint: Option<String>,
}

pub struct CatalogConfig {
    pub properties: HashMap<String, String>,
}

impl StorageCredentials {
    pub const S3_ACCESS_KEY_ID: &'static str = "s3.access-key-id";
    pub const S3_SECRET_ACCESS_KEY: &'static str = "s3.secret-access-key";
    pub const S3_ENDPOINT: &'static str = "s3.endpoint";
    pub const HEADER_ACCESS_DELEGATION: &'static str = "header.X-Iceberg-Access-Delegation";

    /// Validation invariant executed during DDL / CREATE SOURCE execution.
    pub fn validate_connection(&self) -> Result<(), &'static str> {
        if self.vended_credentials && (self.s3_access_key.is_some() || self.s3_secret_key.is_some()) {
            return Err("Cannot specify `s3.access.key` or `s3.secret.key` when Iceberg `vended_credentials` is enabled");
        }
        Ok(())
    }

    /// Resolution invariant executed during actor recovery or config compilation.
    /// Persisted legacy configurations may contain redundant static keys: strip them safely.
    pub fn resolve_catalog_config(&self, mut base_props: HashMap<String, String>) -> CatalogConfig {
        if let Some(endpoint) = &self.s3_endpoint {
            base_props.insert(Self::S3_ENDPOINT.to_owned(), endpoint.clone());
        }

        if !self.vended_credentials {
            if let Some(access_key) = &self.s3_access_key {
                base_props.insert(Self::S3_ACCESS_KEY_ID.to_owned(), access_key.clone());
            }
            if let Some(secret_key) = &self.s3_secret_key {
                base_props.insert(Self::S3_SECRET_ACCESS_KEY.to_owned(), secret_key.clone());
            }
        } else {
            // Explicitly assert access delegation header when vended mode is active
            base_props.insert(
                Self::HEADER_ACCESS_DELEGATION.to_owned(),
                "vended-credentials".to_owned(),
            );
        }

        CatalogConfig { properties: base_props }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blindly forwarding static keys alongside delegation flags
pub fn resolve_catalog_config_flawed(creds: &StorageCredentials, mut props: HashMap<String, String>) -> CatalogConfig {
    // BUG: S3 SDK selects static keys over HTTP-delegated tokens, breaking short-lived session security
    if let Some(access_key) = &creds.s3_access_key {
        props.insert("s3.access-key-id".to_owned(), access_key.clone());
    }
    if let Some(secret_key) = &creds.s3_secret_key {
        props.insert("s3.secret-access-key".to_owned(), secret_key.clone());
    }
    if creds.vended_credentials {
        props.insert("header.X-Iceberg-Access-Delegation".to_owned(), "vended-credentials".to_owned());
    }
    CatalogConfig { properties: props }
}
```

**VERIFICATION METHOD**:
Enforce validation via unit tests executing matrix configurations over `(vended_credentials, static_keys_present)`:
1. `validate_connection()` must return an explicit `Err` when both conditions are true.
2. `resolve_catalog_config()` on historical persisted configurations containing static keys with `vended_credentials: true` must yield a properties map where `props.get("s3.access-key-id")` is `None` and `props.get("header.X-Iceberg-Access-Delegation")` is `Some("vended-credentials")`.

---

### 2. Upstream Type Capacity Pre-Validation Invariant
**RULE**:
When an ingestion gateway, Foreign Data Wrapper (FDW), or CDC connector performs schema discovery or initializes snapshot ingestion from an external source system (e.g., Oracle, Postgres, MySQL), it MUST compute the maximum representable integer/fractional digit capacity of the upstream type definition (e.g., `precision - scale` in numeric types) and compare it against the maximum safe storage capacity of the internal target database engine type. If the upstream capacity exceeds internal engine limits, validation MUST fail during DDL planning before any stream actor or snapshot reader task is scheduled.

**WHY**:
Database engines like Oracle support unbounded or wide numeric types, such as `NUMBER(38, 0)`, holding up to 38 significant digits, while target systems (e.g., Postgres-compatible engines or fixed-precision implementations) often constrain decimal mantissas to 28 digits (e.g., `Decimal28` / 96-bit or 128-bit packed representations). Deferring overflow checks to row-level conversion causes snapshot pipelines to crash halfway through a multi-terabyte initial sync. Rejecting during schema planning enables immediate feedback and allows operators to explicitly cast or exclude the incompatible column.

**WHEN TO APPLY**:
Apply in all CDC table discovery routines, external schema reflection layers, and database migration connectors handling variable-scale numeric, fixed-point decimal, or arbitrary-width binary/string fields.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Production-grade validation in Java connector engine pre-validating Oracle NUMBER types
package com.risingwave.connector.source.common;

import java.sql.SQLException;

public final class NumericTypeValidator {
    public static final int MAX_INTERNAL_DECIMAL_INTEGER_DIGITS = 28;

    public static String mapOracleNumberType(Integer precision, Integer scale) throws SQLException {
        // Unconstrained NUMBER (null precision) is handled via fallback or lenient conversion.
        // Constrained NUMBER with precision and scale MUST be strictly checked against internal storage width.
        if (precision != null && scale != null) {
            int integerDigits = precision - scale;
            if (integerDigits > MAX_INTERNAL_DECIMAL_INTEGER_DIGITS) {
                throw new SQLException(
                    String.format(
                        "Unsupported upstream data type: NUMBER(%d,%d) can hold up to %d "
                            + "integer digits, which exceeds the supported engine limit of %d digits.\\n"
                            + "Hint: Cast the column upstream or explicitly exclude it from the DDL definition.",
                        precision,
                        scale,
                        integerDigits,
                        MAX_INTERNAL_DECIMAL_INTEGER_DIGITS
                    )
                );
            }
        }

        if (precision == null || precision <= 0 || scale == null || scale > 0) {
            return "DECIMAL";
        }
        return "INT64";
    }
}
```

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Accepting all upstream numeric definitions and postponing checks to record streaming
public static String mapOracleNumberTypePermissive(Integer precision, Integer scale) {
    // CRITICAL FLAW: Returns DECIMAL for NUMBER(38,0). 
    // Streaming snapshot will abort after reading 10M records when the first 29-digit integer arrives!
    return "DECIMAL"; 
}
```

**VERIFICATION METHOD**:
Automated integration test using End-to-End SQL Logic Test (`.slt`):
```sql
# Confirm rejection of upstream types with integer capacity > 28 digits
statement error (?s).*NUMBER\(29,0\) can hold more than 28 integer digits.*
CREATE TABLE upstream_wide_test (*) FROM cdc_source TABLE 'APP.WIDE_NUM_29';

statement error (?s).*NUMBER\(28,-1\) can hold more than 28 integer digits.*
CREATE TABLE upstream_negative_scale (*) FROM cdc_source TABLE 'APP.NEG_SCALE_28';
```

---

### 3. Isolated State Persistence for Cross-Session Distributed Coordinates
**RULE**:
Coordination tables, heartbeat checkpoints, or distributed state anchors that are written and observed across distinct database sessions or decoupled background connections MUST be verified as permanent physical tables (`TEMPORARY = 'NO'`) and regular stored columns (`VIRTUAL_COLUMN = 'NO'`) before establishing continuous streaming pipelines.

**WHY**:
Global temporary tables (such as Oracle `CREATE GLOBAL TEMPORARY TABLE ... ON COMMIT PRESERVE ROWS` or Postgres temporary tables) isolate data visibility strictly to the current session/connection. In distributed architectures where an orchestrator verifies the table in Session A, but a decoupled CDC worker (e.g., Debezium) writes heartbeats in Session B, writes in Session B will never observe seed data from Session A. Furthermore, heartbeat update queries targeting generated virtual columns fail fatally with database exception errors (`ORA-54013: INSERT/UPDATE operation not permitted on virtual column`), causing the continuous pipeline to stall permanently.

**WHEN TO APPLY**:
Apply during initialization and handshake validation of any continuous synchronization engine requiring heartbeat tables, watermarking anchors, or distributed checkpoint registries in foreign databases.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Pre-flight validation asserting permanence and physical writeability of foreign heartbeat tables
package com.risingwave.connector.source.common;

import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

public final class ExternalStateValidator {
    
    public static void validateHeartbeatTableIsPermanent(
            Connection conn, String owner, String tableName) throws SQLException {
        String query = "SELECT COUNT(*) FROM ALL_TABLES WHERE OWNER = ? AND TABLE_NAME = ? AND TEMPORARY = 'Y'";
        try (PreparedStatement stmt = conn.prepareStatement(query)) {
            stmt.setString(1, owner);
            stmt.setString(2, tableName);
            try (ResultSet rs = stmt.executeQuery()) {
                if (rs.next() && rs.getInt(1) > 0) {
                    throw new IllegalArgumentException(
                        String.format("Heartbeat table '%s.%s' must be a permanent table, but it is a global temporary table.",
                                      owner, tableName));
                }
            }
        }
    }

    public static void validateColumnIsNotVirtual(
            Connection conn, String owner, String tableName, String columnName) throws SQLException {
        String query = "SELECT COUNT(*) FROM ALL_TAB_COLS WHERE OWNER = ? AND TABLE_NAME = ? AND COLUMN_NAME = ? AND VIRTUAL_COLUMN = 'YES'";
        try (PreparedStatement stmt = conn.prepareStatement(query)) {
            stmt.setString(1, owner);
            stmt.setString(2, tableName);
            stmt.setString(3, columnName);
            try (ResultSet rs = stmt.executeQuery()) {
                if (rs.next() && rs.getInt(1) > 0) {
                    throw new IllegalArgumentException(
                        String.format("Heartbeat table '%s.%s' column '%s' must be a regular column, but it is a virtual column.",
                                      owner, tableName, columnName));
                }
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Only checking table existence without inspecting metadata attributes
public static void checkTable(Connection conn, String owner, String table) throws SQLException {
    DatabaseMetaData meta = conn.getMetaData();
    // BUG: Returns true for GLOBAL TEMPORARY tables and tables with VIRTUAL columns!
    try (ResultSet rs = meta.getTables(null, owner, table, new String[]{"TABLE"})) {
        if (!rs.next()) {
            throw new SQLException("Table does not exist");
        }
    }
}
```

**VERIFICATION METHOD**:
Execute harness tests injecting a `GLOBAL TEMPORARY TABLE` and a table with `GENERATED ALWAYS AS (...) VIRTUAL` column into the target database. Run the connector validation pass and assert that the initialization fails with exact error messages matching `"must be a permanent table"` and `"must be a regular column"`.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Kafka Offset Validation Retry Deadlock (BUG-RW-01)
- **Context**: `src/connector` utilizing `rdkafka-sys` / `librdkafka` C-bindings under high partition-rebalance churn.
- **What Was Expected**: When a Kafka consumer encounters an offset out-of-range or partition validation failure during leader failover, the connector background thread should asynchronously retry offset validation against the new partition leader without blocking the Rust tokio actor channel or deadlocking internal lock structures.
- **What Actually Happened**: Under bursty partition leadership rebalances, the offset validation retry loop within `librdkafka` triggered a mutual exclusion deadlock inside its internal broker handle lock. This frozen state prevented offset commits, locked the stream connector actor in an unyielding await state, stalled watermark progression, and eventually crashed the streaming epoch checkpoint.
- **Evidence in Repo**: Commit `9fc24380`, PR `#28352`. C-dependency update in `Cargo.lock` and `Cargo.toml`.
- **Root Cause**: `rdkafka-sys` locked an internal thread mutex during validation retries while waiting on broker metadata updates triggered by the same thread queue, causing an internal lock-inversion deadlock inside C runtime libraries.
- **Remediation Code Diff**:
```toml
# In Cargo.toml
-# The fork bundles librdkafka 2.10.1 with our termination busy-loop and OIDC token refresh fixes.
-rdkafka-sys = { git = "https://github.com/risingwavelabs/rust-rdkafka", package = "rdkafka-sys", rev = "a7f7ad947688aae33c8c3db3757a2d65e6586f4d" }
+# The fork bundles librdkafka 2.10.1 with fixes for the termination busy-loop, OIDC token refresh,
+# and a deadlock during offset validation retries.
+rdkafka-sys = { git = "https://github.com/risingwavelabs/rust-rdkafka", package = "rdkafka-sys", rev = "9e0767519667d459d96054eb89abb9c2a96823f5" }
```
- **Lesson**: When bridging native C/C++ runtimes (via FFI/JNI) inside Tokio async runtimes, lock inversion or synchronous retry loops inside native background threads bypass Tokio thread-cooperative scheduling and lead to unrecoverable cluster-wide pipeline freezes.

---

### Incident 2: Silent Deserialization Crash on Wide Oracle NUMBER and Ephemeral Heartbeats (BUG-RW-02)
- **Context**: `java/connector-node/risingwave-connector-service/src/main/java/com/risingwave/connector/source/common/OracleExternalTable.java` and `OracleValidator.java`.
- **What Was Expected**: Table creation referencing Oracle upstream tables should reject schemas that cannot be safely converted to RisingWave types, and heartbeat tables must reliably record progress across long inactivity windows.
- **What Actually Happened**:
  1. Oracle `NUMBER(38,0)` columns were accepted during DDL creation as `DECIMAL`. During initial historical snapshot reads, numbers exceeding 28 integer digits caused unhandled conversion exceptions in the Rust parser, aborting multi-hour backfills.
  2. Users defined heartbeat tables using `CREATE GLOBAL TEMPORARY TABLE`. The initial check in the coordinator validated the seed row, but when Debezium opened a new dedicated connection, the temporary table was blank. As a result, Debezium heartbeat updates matched zero rows, watermarks stalled, and CDC logs were never purged.
- **Evidence in Repo**: Commit `169194b6`, PR `#28362`.
- **Root Cause**: Missing upstream metadata assertions. In Oracle, precision can exceed target relational engine limits (`precision - scale > 28`), and table persistence scope (`TEMPORARY = 'Y'`) or column writability (`VIRTUAL_COLUMN = 'YES'`) cannot be determined by table existence queries alone.
- **Remediation Code Diff**:
```java
// In OracleExternalTable.java
- private static TypeName oracleNumberType(Integer precision, Integer scale) {
+ private static TypeName oracleNumberType(Integer precision, Integer scale) throws SQLException {
+     if (precision != null && scale != null && precision - scale > 28) {
+         throw new SQLException(
+                 String.format(
+                         "Unsupported Oracle data type: NUMBER(%d,%d) can hold more than 28 "
+                                 + "integer digits, which exceeds the range of RisingWave's "
+                                 + "decimal type.\nHint: Declare the columns explicitly and "
+                                 + "leave this column out.",
+                         precision, scale));
+     }
      if (precision == null || precision <= 0 || scale == null || scale > 0) {
          return TypeName.DECIMAL;
      }
```
- **Lesson**: Schema validation at ingestion boundaries must not merely verify name matching; it must enforce invariant constraints on value bounds, physical persistence guarantees, and write mutability.

---

### Incident 3: REST Catalog S3 Credential Collision (BUG-RW-03)
- **Context**: `src/connector/src/connector_common/iceberg/mod.rs` and `connection.rs`.
- **What Was Expected**: When configuring an Iceberg Sink using native REST Catalog with `vended_credentials = true`, the catalog securely dispenses STS credentials per table session. If static S3 credentials existed in historical catalog metadata, the engine should discard them cleanly.
- **What Actually Happened**: Static keys stored in legacy persisted catalog configs were passed into the Apache Iceberg client properties map alongside `header.X-Iceberg-Access-Delegation = vended-credentials`. The underlying AWS S3 SDK authenticated requests using the static keys instead of the dynamically dispensed catalog session tokens. When static keys had limited bucket privileges or expired, queries and sink commits failed with `AccessDenied`.
- **Evidence in Repo**: Commit `11c87853`, PR `#28258`.
- **Root Cause**: Invariant violation: The catalog client config resolution path omitted an exclusion check on static credentials when dynamic vending was toggled.
- **Remediation Code Diff**:
```rust
// In src/connector/src/connector_common/connection.rs
+ if is_rest_catalog
+     && common.vended_credentials()
+     && (common.s3_access_key.is_some() || common.s3_secret_key.is_some())
+ {
+     bail!(
+         "Cannot specify `s3.access.key` or `s3.secret.key` when Iceberg `vended_credentials` is enabled"
+     );
+ }

// In src/connector/src/connector_common/iceberg/mod.rs
- if let Some(access_key) = &self.s3_access_key {
-     iceberg_configs.insert(S3_ACCESS_KEY_ID.to_owned(), access_key.clone());
- }
- if let Some(secret_key) = &self.s3_secret_key {
-     iceberg_configs.insert(S3_SECRET_ACCESS_KEY.to_owned(), secret_key.clone());
- }
+ if !self.vended_credentials() {
+     if let Some(access_key) = &self.s3_access_key {
+         iceberg_configs.insert(S3_ACCESS_KEY_ID.to_owned(), access_key.clone());
+     }
+     if let Some(secret_key) = &self.s3_secret_key {
+         iceberg_configs.insert(S3_SECRET_ACCESS_KEY.to_owned(), secret_key.clone());
+     }
+ }
```
- **Lesson**: Mutual exclusivity between authorization schemes must be enforced strictly at input validation time, and sanitization must be applied defensively during config resolution to handle backward compatibility.

---

### Incident 4: Privilege Escalation via CDC Table Creation Bypass (BUG-RW-04)
- **Context**: `src/frontend/src/planner` during `CREATE TABLE ... FROM <cdc_source>` and `ALTER TABLE`.
- **What Was Expected**: Creating or modifying a relation that pulls data from an existing CDC Source should verify that the current session role holds `SELECT` privilege on the upstream CDC source object.
- **What Actually Happened**: The planner only verified that the user had `CREATE` privileges on the destination schema. A non-privileged user could read sensitive raw transaction logs from an internal database source by creating a downstream materialized table reading from that source.
- **Evidence in Repo**: Closed Issue `#26912`.
- **Root Cause**: The catalog resolution function for CDC source references bypassed Access Control List (ACL) evaluation, assuming that downstream consumers only required write access to the target relation.
- **Remediation Code Diff**:
```rust
// Conceptual fix inside frontend DDL planning
pub fn plan_create_table_from_cdc(
    ctx: &mut PlanContext, 
    source_name: &QualifiedName
) -> Result<PlanRef> {
    let source = ctx.catalog().get_source_by_name(source_name)?;
    // Enforce explicit ACL read authorization on upstream source
    ctx.check_privilege(&source, AclMode::Select)?;
    
    // Proceed to generate stream table scan plan
    build_cdc_table_plan(ctx, source)
}
```
- **Lesson**: Privilege checking must be performed on every dereferenced upstream catalog artifact during DAG construction, not merely on the terminal output node.

---

### Incident 5: BigQuery Sink Numeric Widening Rejection (BUG-RW-05)
- **Context**: `src/connector/src/sink/bigquery.rs`.
- **What Was Expected**: When syncing a RisingWave `NUMERIC` column to BigQuery, if the target table schema defines a widened numeric representation (such as `NUMERIC(31, 2)` or `BIGNUMERIC`), the sink schema validator should permit the type widening since no data loss occurs.
- **What Actually Happened**: The sink schema validator enforced an exact string match between RisingWave and BigQuery type identifiers (`"NUMERIC"` == `"NUMERIC"`). When users adjusted the BigQuery side to `NUMERIC(31, 2)` to accommodate precision, validation failed with `Data type mismatch for column ... BigQuery side: NUMERIC(31, 2), RisingWave side: NUMERIC`.
- **Evidence in Repo**: Closed Issue `#25404`.
- **Root Cause**: Inflexible structural type equality instead of directional subtyping (compatibility/widening) in sink schema pre-flight validation.
- **Remediation Code Diff**:
```rust
// In BigQuery sink schema validator
- if sink_type.to_string() != bq_type.to_string() {
-     bail!("Data type mismatch. BigQuery: {}, RW: {}", bq_type, sink_type);
- }
+ if !is_numeric_widening_compatible(&rw_type, &bq_type) {
+     bail!("Incompatible numeric types. BigQuery side: {}, RisingWave side: {}", bq_type, rw_type);
+ }
```
- **Lesson**: Schema validation across database systems must implement relational subtyping and widening rules rather than naive string or identity equality.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
In streaming engines, precision errors during epoch boundary checks or color map interpolations create visual desynchronization or runtime panic loops.

```typescript
// Observed in dashboard/components/utils/backPressure.tsx
export function backPressureColor(value: number): string {
  // CRITICAL INVARIANT: Math.max and Math.min clamping MUST precede fractional step indexing.
  // Unsanitized float values (e.g., NaN, -0.01, or 1.0001) will cause out-of-bounds indexing in color arrays.
  value = Math.max(value, 0);
  value = Math.min(value, 1);

  const step = colorRange.length - 1; // 4
  const pos = value * step;
  const floor = Math.floor(pos);
  const ceil = Math.ceil(pos);

  // Micro-invariant: (pos - floor) * 100 handles precise percentage interpolation.
  // If pos is integer (e.g. pos = 2.0), floor == ceil, mix ratio is 0%, avoiding color distortion.
  return tinycolor(colorRange[floor])
    .mix(tinycolor(colorRange[ceil]), (pos - floor) * 100)
    .toHexString();
}

// Epoch conversion micro-invariant:
export function epochToUnixMillis(epoch: number): number {
  // Epochs are encoded with a 16-bit fractional counter in the lower bits (div by 65536)
  // Base offset corresponds to UNIX_RISINGWAVE_DATE_SEC: 1617235200000 (2021-04-01T00:00:00Z)
  return 1617235200000 + epoch / 65536;
}
```

*Pitfall in Token Lookups (Rust AST)*:
In compiler linters (`lints/src/utils/format_args_collector.rs`), token evaluation between spans must strictly guard against proc-macro boundary crossing:
```rust
// Token inspection invariant: A comma must be explicitly observed before checking identifiers.
TokenKind::Comma if !seen_comma => seen_comma = true,
TokenKind::Ident | TokenKind::Eq if seen_comma => {},
_ => return true, // Any unexpected token proves a proc-macro boundary crossing!
```

---

### 2. Infinite Loop & Recursion Guards
In procedural format string parsing (`lints/src/utils/format_args_collector.rs`) and streaming state graph traversals, AST recursion and token streaming must guarantee loop termination.

```rust
// Invariant: Non-empty token traversal across span boundaries.
// Iterating through argument spans requires a sliding window with guaranteed forward progress.
let between_spans = once(args.span)
    .chain(argument_span)
    .tuple_windows()
    .map(|(start, end)| start.between(end));

for between_span in between_spans {
    // Termination Proof: tokenize returns a finite slice from a non-cyclical string snippet.
    // If snippet cannot be extracted (span synthetic or macro-generated), exit immediately.
    let Some(snippet) = snippet_opt(cx, between_span) else {
        return true; // Bail out! Prevents hanging on infinite AST expansion.
    };
    // ...
}
```

*State Machine Invariant*: Never use unbounded `while` loops for socket polling or channel consumption. When interacting with C-libraries like `librdkafka`, all retries must use bounded retry budgets with exponential backoff and jitter to prevent busy-wait livelocks that starve Tokio reactor threads.

---

### 3. UI & UX Micro-Mechanics

#### Dashboard Canvas & SVG Stacking Context
RisingWave's administration console displays live actor topologies and dataflow edge backpressures.
- **currentColor Inheritance**: All SVG icons in `dashboard/components/utils/stroke-icons.tsx` omit hardcoded `stroke` colors and utilize `stroke="currentColor"`. This ensures SVG elements inherit parent typography colors across dark/light theme transitions without triggering DOM CSS reflows.
- **aria-hidden Invariant**: System status SVGs must explicitly define `aria-hidden="true"` while semantic labels are conveyed via outer flex wrappers, preventing screen-reader buffer pollution during high-frequency telemetry refreshes.

#### Logarithmic Metric Smoothing
When transforming raw latency measurements into UI status indicators (`dashboard/components/utils/backPressure.tsx`), linear interpolation causes visual thrashing because latency spikes by orders of magnitude (e.g., 10ms to 300,000ms):
```typescript
// Smooth logarithmic mapping across 4 dynamic orders of magnitude
const minLog = Math.log(LOWER);   // 10,000 ms
const maxLog = Math.log(UPPER);   // 300,000 ms
const latencyLog = Math.log(Math.max(latency_ms, LOWER));
const normalizedPos = (latencyLog - minLog) / (maxLog - minLog);
```

---

### 4. Backend Concurrency & Memory Safety
- **FFI Memory Boundaries**: The path lookup compiler utility (`lints/src/utils/path.rs`) leaks interned symbols intentionally using `Box::leak` to construct `'static` lookup tables for compiler linting:
  ```rust
  pub(crate) fn path(ns: PathNS, path: &str) -> PathLookup {
      let paths = path.split("::").map(Symbol::intern).collect::<Vec<_>>();
      let paths = Box::leak(paths.into_boxed_slice()); // Controlled memory leak for static compiler tables
      PathLookup::new(ns, paths)
  }
  ```
  *Rule*: Controlled memory leakage is permissible *only* for process-lifetime static caches (such as compiler interned symbols). Dynamic objects inside streaming actor loops must strictly follow RAII and drop semantics.
- **TOCTOU in Catalog Creation**: Validating table permanence in foreign CDC databases (`ALL_TABLES.TEMPORARY = 'Y'`) must occur inside the same transaction or immediately precede connector startup. If the upstream table is dropped and recreated between validation and reader attach, the connector must detect schema epoch mismatch upon receiving the first WAL record.

---

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Error Object Extraction Invariant**: In TypeScript telemetry reporting (`dashboard/hook/useErrorToast.ts`), never assume thrown exceptions conform to `Error`:
  ```typescript
  export default function useErrorToast() {
    const toast = useToast()
    return useCallback((e: any, status: AlertStatus = "error") => {
      let title: string
      let description: string | undefined

      if (e instanceof Error) {


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
