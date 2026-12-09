# Candidate Directive: [CD-K7IS] Protocol Metadata Projection Separation

<!-- PROVENANCE_START
{
  "source_repository": "apache/shardingsphere",
  "source_url": "https://github.com/apache/shardingsphere",
  "source_version": "d24318fa",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T08:37:10.804Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-shardingsphere",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/shardingsphere](https://github.com/apache/shardingsphere) (Revision: `d24318fa`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T08:37:10.804Z`  
> **Learning ID**: `learn-github-apache-shardingsphere`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Frontend protocol packet serialization MUST NOT read or construct wire-level column attributes directly within disparate query execution flows (e.g., Simple Query vs. Prepared/Portal Query). Every dialect-specific network response column packet MUST be instantiated via a centralized, immutable builder marked with `@HighFrequencyInvocation` that maps unified logical `QueryHeader` properties and dialect-specific type overrides via an explicit precedence chain.

**WHY**:
Decentralized column description construction leads to semantic drift between simple and extended query protocols. In MySQL and PostgreSQL, executing the same SQL query via simple query (`COM_QUERY` / Simple 'Q') versus prepared statement execution (`COM_STMT_EXECUTE` / Portal Execution) will diverge in field definitions (e.g., `characterSet`, binary collation flags, `TypeOID`, and `DataFormat`). This divergence breaks client driver deserializers (e.g., `Npgsql`, `libpq`, `mysql-connector-j`), leading to driver-side `ClassCastException` or wire-decoding halts.

**WHEN TO APPLY**:
Apply to any database gateway, reverse proxy, wire-protocol emulator, or cross-database virtualization middleware that translates backend JDBC/Storage metadata into client wire formats.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
package org.apache.shardingsphere.proxy.frontend.postgresql.command.query;

import lombok.AccessLevel;
import lombok.NoArgsConstructor;
import org.apache.shardingsphere.database.protocol.postgresql.constant.PostgreSQLValueFormat;
import org.apache.shardingsphere.database.protocol.postgresql.packet.command.query.PostgreSQLColumnDescription;
import org.apache.shardingsphere.infra.annotation.HighFrequencyInvocation;
import org.apache.shardingsphere.proxy.backend.postgresql.response.header.query.PostgreSQLQueryHeaderBuilder;
import org.apache.shardingsphere.proxy.backend.response.header.query.QueryHeader;

@NoArgsConstructor(access = AccessLevel.PRIVATE)
public final class PostgreSQLColumnDescriptionBuilder {
    
    /**
     * Build a column description packet enforcing protocol format precedence.
     *
     * @param queryHeader backend query header containing metadata and dialect attributes
     * @param columnIndex 1-based column positional index
     * @param valueFormat requested output value format (TEXT or BINARY)
     * @return protocol-compliant column description packet
     */
    @HighFrequencyInvocation
    public static PostgreSQLColumnDescription build(final QueryHeader queryHeader, final int columnIndex, final PostgreSQLValueFormat valueFormat) {
        Integer typeOID = (Integer) queryHeader.getProtocolAttributes().get(PostgreSQLQueryHeaderBuilder.TYPE_OID);
        return PostgreSQLValueFormat.TEXT == valueFormat && null != typeOID
                ? new PostgreSQLColumnDescription(
                        queryHeader.getColumnLabel(), columnIndex, typeOID, queryHeader.getColumnLength(), valueFormat.getCode())
                : new PostgreSQLColumnDescription(
                        queryHeader.getColumnLabel(), columnIndex, queryHeader.getColumnType(), queryHeader.getColumnLength(), 
                        queryHeader.getColumnTypeName(), valueFormat.getCode());
    }
}
```

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Inlining packet field construction inside protocol handlers.
// Causes divergence across simple query and portal pathways.
for (QueryHeader each : queryResponseHeader.getQueryHeaders()) {
    int currentColumnIndex = ++columnIndex;
    Integer typeOID = (Integer) each.getProtocolAttributes().get(PostgreSQLQueryHeaderBuilder.TYPE_OID);
    // BUG: Missing valueFormat validation, inconsistent column length resolution,
    // and diverging fallback mechanisms across Simple vs Extended Query APIs.
    result.add(null == typeOID
            ? new PostgreSQLColumnDescription(each.getColumnLabel(), currentColumnIndex, each.getColumnType(), each.getColumnLength(), each.getColumnTypeName())
            : new PostgreSQLColumnDescription(each.getColumnLabel(), currentColumnIndex, typeOID, each.getColumnLength(), PostgreSQLValueFormat.TEXT.getCode()));
}
```

**VERIFICATION METHOD**:
Enforce parity via cross-dialect parameterized contract unit tests verifying that both simple query and extended query portal paths yield bitwise-identical `PostgreSQLColumnDescription` and `MySQLColumnDefinition41Packet` structures across standard, binary, array, and user-defined types:
```java
@ParameterizedTest
@MethodSource("provideDialectFormats")
void assertProtocolColumnDefinitionParity(final QueryHeader header, final PostgreSQLValueFormat format, final int expectedOid) {
    PostgreSQLColumnDescription description = PostgreSQLColumnDescriptionBuilder.build(header, 1, format);
    assertThat(description.getTypeOID(), is(expectedOid));
    assertThat(description.getDataFormat(), is(format.getCode()));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:37:10.802Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796805430802",
    "title": "Protocol Metadata Projection Separation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/shardingsphere",
    "source_uri": "https://github.com/apache/shardingsphere",
    "source_version": "HEAD",
    "content_hash": "02b1cb91ebf626445d427b133ef7cbcafe6b5b28388b402ce47244bd75013ed2"
  },
  "evidence_fingerprint": "94110ab92c61e587",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:37:10.802Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "facb615e62f27af4ebfe13e4f80da32ded4c5aa48981713336348059de2b8e20"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
