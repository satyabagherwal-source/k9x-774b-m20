# Candidate Directive: [CD-P9VQ] Isolated State Persistence for Cross-Session Distributed Coordinates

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
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave) (Revision: `3d17a234`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T09:12:27.206Z`  
> **Learning ID**: `learn-github-risingwavelabs-risingwave`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T09:12:27.205Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796980347205",
    "title": "Isolated State Persistence for Cross-Session Distributed Coordinates",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "risingwavelabs/risingwave",
    "source_uri": "https://github.com/risingwavelabs/risingwave",
    "source_version": "HEAD",
    "content_hash": "c2a1f220b68d7a0d2d6ca7c3e8ce892200a1e04d53d620d41c6937e605427a6b"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/4)",
        "Evidence-to-claim lexical alignment: 0%"
      ]
    },
    "technical_correctness": {
      "status": "PASS",
      "score": 1,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": false,
      "opposing_rule": null,
      "unsupported_assumptions": [],
      "findings": [],
      "details": [
        "No direct opposition with canonical operating directives",
        "Substantive technical content verified (> 40 chars)"
      ]
    },
    "reusability": {
      "status": "PASS",
      "score": 1,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Expresses generalized engineering invariants (2 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-11T09:12:27.205Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "PASS",
      "score": 1,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": false,
      "conflicting_rule": null,
      "findings": [],
      "details": []
    }
  },
  "detected_contradictions": [],
  "missing_information": [
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "af3d8133970cb021a51c20938cefa95b1266627cb6f5833885ca4cd589f0d72c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
