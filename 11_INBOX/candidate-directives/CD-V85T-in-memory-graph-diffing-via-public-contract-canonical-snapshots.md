# Candidate Directive: [CD-V85T] In-Memory Graph Diffing via Public-Contract Canonical Snapshots

<!-- PROVENANCE_START
{
  "source_repository": "meshery/meshery",
  "source_url": "https://github.com/meshery/meshery",
  "source_version": "3a80b755",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T10:38:45.521Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-meshery-meshery",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meshery/meshery](https://github.com/meshery/meshery) (Revision: `3a80b755`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T10:38:45.521Z`  
> **Learning ID**: `learn-github-meshery-meshery`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

	visitedFinal := make(map[legacycoremodel.Uuid]bool, len(response.Design.Relationships))
	changed := []*relationship.RelationshipDefinition{}

	// Detect Updates and Additions
	for _, rel := range response.Design.Relationships {
		if !isActiveRelationship(rel) || visitedFinal[rel.ID] {
			continue
		}
		visitedFinal[rel.ID] = true

		if previous, ok := before[rel.ID]; ok {
			current, err := json.Marshal(rel)
			if err != nil {
				return fmt.Errorf("compare relationship %s: %w", rel.ID, err)
			}
			// Strict byte-level equality on public contract
			if !bytes.Equal(previous, current) {
				changed = append(changed, rel)
			}
		} else {
			// Newly added relationship
			changed = append(changed, rel)
		}
	}

	// Detect Deletions: Present in 'before' but absent in 'after'
	for _, rel := range original {
		if visitedFinal[rel.id] {
			continue
		}
		visitedFinal[rel.id] = true

		var removed relationship.RelationshipDefinition
		if err := json.Unmarshal(rel.data, &removed); err != nil {
			return fmt.Errorf("restore removed relationship %s: %w", rel.id, err)
		}
		status := relationship.Deleted
		removed.Status = &status
		changed = append(changed, &removed)
	}

	response.Design.Relationships = changed
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Comparing pointer equality, internal fields, or blindly overwriting
func BadProjectEvaluationDiff(response *pattern.EvaluationResponse, original []*relationship.RelationshipDefinition) {
    changed := []*relationship.RelationshipDefinition{}
    for _, rel := range response.Design.Relationships {
        for _, orig := range original {
            // BUG 1: Pointer equality always fails if objects are re-allocated during hydration
            // BUG 2: Reflect.DeepEqual checks unexported and internal fields (e.g., ModelId, mutexes)
            if rel.ID == orig.ID && !reflect.DeepEqual(rel, orig) {
                changed = append(changed, rel)
            }
        }
    }
    // BUG 3: Deletions are completely ignored; the caller never receives tombstones
    response.Design.Relationships = changed
}
```

**VERIFICATION METHOD**:
Run automated regression round-trip verification:
```go
func TestEvaluationDiff_NoOpChangeProducesEmptyDiff(t *testing.T) {
	req := pattern.EvaluationRequest{ /* hydrated design */ }
	firstPass := evaluate(req)
	
	// Resubmit evaluated relationship unchanged
	roundTrip := req
	roundTrip.Design.Relationships = firstPass.Design.Relationships
	diffOnly := true
	roundTrip.Options = &pattern.Options{ReturnDiffOnly: &diffOnly}
	
	secondPass := evaluate(roundTrip)
	require.Empty(t, secondPass.Design.Relationships, "Unchanged graph must produce zero relationship deltas")
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T10:38:45.519Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797590325519",
    "title": "In-Memory Graph Diffing via Public-Contract Canonical Snapshots",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "meshery/meshery",
    "source_uri": "https://github.com/meshery/meshery",
    "source_version": "HEAD",
    "content_hash": "3448b2e8e9827ac3578d3bd5fe10bba6e21b09bdd9574f1a341eb56846b771a2"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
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
        "Direct empirical evidence ratio: 0% (0/5)",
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
        "Harvested/verified timestamp recorded: 2026-12-18T10:38:45.519Z"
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
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "f0b8fee512e692a5d950031feeb85bf8661fbda4365c8176d375cdcbfbdcd138"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
