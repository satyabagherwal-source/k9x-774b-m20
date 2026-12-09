# Candidate Directive: [CD-K7IT] Unsigned 64-Bit Protocol Little-Endian Invariant

<!-- PROVENANCE_START
{
  "source_repository": "apache/shardingsphere",
  "source_url": "https://github.com/apache/shardingsphere",
  "source_version": "d24318fa",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T08:37:10.805Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-shardingsphere",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/shardingsphere](https://github.com/apache/shardingsphere) (Revision: `d24318fa`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T08:37:10.805Z`  
> **Learning ID**: `learn-github-apache-shardingsphere`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serializing auto-generated keys or integer metrics across database network protocols (such as the MySQL protocol integer encoding spec), systems MUST NOT truncate, cast to primitive signed `long`, or map values > `Long.MAX_VALUE` (`2^63 - 1`) to negative integers. Unsigned 64-bit integer values exceeding `Long.MAX_VALUE` MUST be decoded as `BigInteger` and encoded over the wire using the explicit MySQL length-encoded integer 9-byte sequence (`0xFE` prefix followed by 8 little-endian bytes).

**WHY**:
Treating unsigned 64-bit keys (`BIGINT UNSIGNED` in MySQL) as standard signed Java `long` primitives corrupts auto-increment IDs once the ID counter crosses `9,223,372,036,854,775,807`. The client receives a negative number, OR attempts to fit the high-bit number into signed protocol packets, triggering JDBC runtime parsing exceptions, broken relational foreign keys, and replication desynchronization.

**WHEN TO APPLY**:
Any proxy, JDBC wrapper, migration pipeline, or protocol serializer handling MySQL/MariaDB generated keys, packet payload length calculations, or transaction log coordinate offsets.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
package org.apache.shardingsphere.database.protocol.mysql.packet;

import io.netty.buffer.ByteBuf;
import java.math.BigInteger;

public final class MySQLLengthEncodedIntegerSerializer {
    
    private static final BigInteger UNSIGNED_LONG_LIMIT = BigInteger.valueOf(Long.MAX_VALUE);
    private static final BigInteger UINT64_MAX = new BigInteger("18446744073709551615");

    /**
     * Serializes an unsigned 64-bit integer according to the MySQL Client/Server Protocol.
     *
     * @param byteBuf target Netty outbound buffer
     * @param value numeric value (Number, Long, or BigInteger)
     */
    public static void writeLengthEncodedInteger(final ByteBuf byteBuf, final Number value) {
        if (value instanceof BigInteger) {
            BigInteger bigInt = (BigInteger) value;
            if (bigInt.compareTo(BigInteger.ZERO) < 0 || bigInt.compareTo(UINT64_MAX) > 0) {
                throw new IllegalArgumentException("Integer value out of MySQL uint64 bounds: " + value);
            }
            if (bigInt.compareTo(UNSIGNED_LONG_LIMIT) > 0) {
                byteBuf.writeByte(0xFE);
                long longValue = bigInt.longValue();
                for (int i = 0; i < 8; i++) {
                    byteBuf.writeByte((byte) ((longValue >>> (i * 8)) & 0xFF));
                }
                return;
            }
        }
        long longValue = value.longValue();
        if (longValue < 0) {
            throw new IllegalArgumentException("Negative value passed to unsigned protocol field: " + longValue);
        }
        if (longValue < 251) {
            byteBuf.writeByte((byte) longValue);
        } else if (longValue < (1 << 16)) {
            byteBuf.writeByte(0xFC);
            byteBuf.writeShortLE((short) longValue);
        } else if (longValue < (1 << 24)) {
            byteBuf.writeByte(0xFD);
            byteBuf.writeMediumLE((int) longValue);
        } else {
            byteBuf.writeByte(0xFE);
            byteBuf.writeLongLE(longValue);
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Blindly writing value.longValue() into 8 bytes or passing it to primitive signed structures.
// Causes high-bit truncation and negative keys for IDs > Long.MAX_VALUE.
public static void writeBrokenLengthEncodedInteger(final ByteBuf byteBuf, final Number value) {
    long longValue = value.longValue();
    if (longValue > 250) {
        byteBuf.writeByte(0xFE);
        byteBuf.writeLongLE(longValue); // Emits signed representation; loses uint64 semantics
    }
}
```

**VERIFICATION METHOD**:
Run unit tests asserting that `BigInteger("18446744073709551615")` produces the exact byte array: `[0xFE, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF]`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:37:10.804Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796805430804",
    "title": "Unsigned 64-Bit Protocol Little-Endian Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/shardingsphere",
    "source_uri": "https://github.com/apache/shardingsphere",
    "source_version": "HEAD",
    "content_hash": "47ea6d6caace41827ae451e5477502c07be0f41a1d08401f830b1b9fc30e9829"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:37:10.805Z"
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
  "auth_token": "2c829b21cb20797700ea83464b0b1af911d39441040d3130c15b84657d448f5e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
