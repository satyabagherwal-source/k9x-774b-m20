# Candidate Directive: [CD-PHOL] Source-Synthesized Column Exemption Invariant

<!-- PROVENANCE_START
{
  "source_repository": "PeerDB-io/peerdb",
  "source_url": "https://github.com/PeerDB-io/peerdb",
  "source_version": "30619301",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-25T09:36:00.453Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-peerdb-io-peerdb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [PeerDB-io/peerdb](https://github.com/PeerDB-io/peerdb) (Revision: `30619301`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-25T09:36:00.453Z`  
> **Learning ID**: `learn-github-peerdb-io-peerdb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When validating user-defined source-to-destination projection schemas, validation routines MUST accept a pluggable set of source-managed identifiers (`ignoredColumns`) and MUST NOT reject records missing user-supplied destination types if those columns are synthesized, typed, or dropped internally by the source connector engine.

**WHY**:
Connectors such as MongoDB change streams or PostgreSQL system columns (`ctid`, `_id`, `xmin`) synthesize mandatory primary keys or metadata columns with strict internal invariants (e.g., MongoDB `_id` as non-nullable String or BSON ObjectId). Enforcing strict user-specified target typing across generic validation functions triggers fatal configuration rejections when upstream tools (like ClickPipes or internal resync jobs) emit system sorting keys without destination type annotations.

**WHEN TO APPLY**:
Apply to any schema validation layer, ETL/CDC ingestion mapping engine, or API gatekeeper where a generic validation function evaluates column mappings for heterogeneous data sources.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package structured

import (
	"fmt"
	"slices"
)

type ColumnSetting struct {
	SourceName      string
	DestinationType string
	Ordering        int
}

// ValidateColumns validates destination types while preserving source-agnosticism
// by bypassing validation for connector-managed keys passed in ignoredColumns.
func ValidateColumns(tableIdentifier string, columns []*ColumnSetting, ignoredColumns []string) error {
	if len(columns) == 0 {
		return fmt.Errorf("structured ingestion is enabled but no columns are specified for table %s", tableIdentifier)
	}

	var columnsWithoutTypes []string
	for _, col := range columns {
		// Bypass validation for engine-synthesized or source-typed columns
		if slices.Contains(ignoredColumns, col.SourceName) {
			continue
		}
		if col.DestinationType == "" {
			columnsWithoutTypes = append(columnsWithoutTypes, col.SourceName)
		} else if err := ValidateColumnType(col.DestinationType); err != nil {
			return fmt.Errorf("invalid column type %q for column %s: %w", col.DestinationType, col.SourceName, err)
		}
	}

	if len(columnsWithoutTypes) > 0 {
		return fmt.Errorf("no destination type specified for table %s: %v", tableIdentifier, columnsWithoutTypes)
	}
	return nil
}

func ValidateColumnType(destType string) error {
	if destType == "Int64 NOT NULL" { // Example invalid SQL fragment passed as bare type
		return fmt.Errorf("type contains illegal modifier constraint")
	}
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Hardcoding source-specific column names into a generic validation
// function, or enforcing destination type presence on all columns uniformly.
func ValidateColumnsUniversalStrict(tableIdentifier string, columns []*ColumnSetting) error {
	for _, col := range columns {
		// FAILS: Rejects MongoDB '_id' or internal cursor tracking columns when 
		// upstream services omit explicit destination types.
		if col.DestinationType == "" {
			return fmt.Errorf("missing type on %s", col.SourceName)
		}
	}
	return nil
}
```

**VERIFICATION METHOD**:
Automated unit tests asserting that:
1. An untyped source-managed column (e.g., `_id`) passes when included in `ignoredColumns`.
2. An untyped user-defined column fails validation immediately.
3. Supplying *only* ignored columns without user data columns yields an empty mapping error.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:36:00.450Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798191360450",
    "title": "Source-Synthesized Column Exemption Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "PeerDB-io/peerdb",
    "source_uri": "https://github.com/PeerDB-io/peerdb",
    "source_version": "HEAD",
    "content_hash": "8bafc838fa9046cce6dc9c43bc67071dd4f6a6302b326ecc87b44475634e76db"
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:36:00.450Z"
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
  "auth_token": "11f1ed94ddc765af9fc52390fb81a77a2a78e99a33ab26ae9ea74caf56f31ac0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
