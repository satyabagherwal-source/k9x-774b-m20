# Candidate Directive: [CD-QMI0] Source-Synthesized Column Exemption Invariant

<!-- PROVENANCE_START
{
  "source_repository": "peerdb-io-peerdb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T09:36:53.077Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-peerdb-io-peerdb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [peerdb-io-peerdb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T09:36:53.077Z`  
> **Learning ID**: `LEARN-EVO-peerdb-io-peerdb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:36:53.349Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798191413349",
    "title": "Source-Synthesized Column Exemption Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "peerdb-io-peerdb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "4de52715b8e564c8973933d885bb54f0dacd1120660f201708fbffbdb9e7e85f"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-25T09:36:53.350Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "5329cc5520e873fe7920a1c4081a7bfed2a13f8301acd094ed92fb64e3114542"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
