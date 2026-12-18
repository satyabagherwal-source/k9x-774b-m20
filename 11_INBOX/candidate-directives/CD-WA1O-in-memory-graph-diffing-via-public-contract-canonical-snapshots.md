# Candidate Directive: [CD-WA1O] In-Memory Graph Diffing via Public-Contract Canonical Snapshots

<!-- PROVENANCE_START
{
  "source_repository": "meshery-meshery-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T10:39:34.417Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-meshery-meshery-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meshery-meshery-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T10:39:34.417Z`  
> **Learning ID**: `LEARN-EVO-meshery-meshery-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain J

## Original Learning Payload (100% Preserved)
**RULE**:
When computing state mutation deltas (diffs) across an multi-pass object evaluation engine, the engine MUST serialize the exact public wire-representation of the graph before mutation into immutable snapshots, and evaluate additions, deletions, and modifications using byte-level or structural comparisons exclusively on that public contract. Internal implementation identifiers, runtime-transient fields, and evaluation engine markers MUST NOT influence the delta calculation.

**WHY**:
In complex state graphs, multi-pass evaluation engines mutate internal metadata (e.g., `ModelId`, lookup indices, hydration timestamps). Comparing raw memory pointers, shallow struct fields, or internal struct fields results in phantom modifications being reported to consumers, triggering cascading client redraws, redundant database write cycles, and false-positive sync events. Furthermore, if deleted entities are dropped without explicit status markers, clients operating on incremental sync models enter an orphaned state where deleted nodes remain active indefinitely.

**WHEN TO APPLY**:
- Graph evaluation pipelines, policy engines, and schema hydration compilers where input models are mutated in place over multiple resolution iterations.
- REST/WebSocket patch endpoints that support a `returnDiffOnly` option for low-bandwidth synchronization.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Extracted from server/handlers/policy_relationship_handler.go
type relationshipSnapshot struct {
	id   legacycoremodel.Uuid
	data []byte
}

func isActiveRelationship(rel *relationship.RelationshipDefinition) bool {
	return rel != nil && (rel.Status == nil || *rel.Status != relationship.Deleted)
}

func snapshotActiveRelationships(relationships []*relationship.RelationshipDefinition) ([]relationshipSnapshot, error) {
	snapshots := make([]relationshipSnapshot, 0, len(relationships))
	for _, rel := range relationships {
		if !isActiveRelationship(rel) {
			continue
		}
		// Serialize to public JSON format to strip runtime Go memory pointers
		data, err := json.Marshal(rel)
		if err != nil {
			return nil, fmt.Errorf("snapshot relationship %s: %w", rel.ID, err)
		}
		snapshots = append(snapshots, relationshipSnapshot{id: rel.ID, data: data})
	}
	return snapshots, nil
}

func projectEvaluationDiff(
	response *pattern.EvaluationResponse,
	original []relationshipSnapshot,
	hydratedAdditionIDs map[legacycoremodel.Uuid]bool,
) error {
	before := make(map[legacycoremodel.Uuid][]byte, len(original))
	for _, rel := range original {
		if _, seen := before[rel.id]; !seen {
			before[rel.id] = rel.data
		}
	}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T10:39:34.617Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797590374617",
    "title": "In-Memory Graph Diffing via Public-Contract Canonical Snapshots",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "meshery-meshery-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "370e7f88179c8c5dc104a883fd5d369b6a6fe32175ac312676c927f013aa9da3"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-18T10:39:34.617Z"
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
  "auth_token": "cf6d06546796bd8757e2571dafbd43b114ae34ab623745f4e9b88faab4bb79cf"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
