# Candidate Directive: [CD-I0CN] Mutual Temporal Exclusion (Cannot-Link) Clustering Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-pyannote-speaker-diarization-community-1-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T08:44:27.151Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-pyannote-speaker-diarization-community-1-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-pyannote-speaker-diarization-community-1-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T08:44:27.151Z`  
> **Learning ID**: `LEARN-EVO-hf-pyannote-speaker-diarization-community-1-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When clustering speaker representations derived from multi-label local segmentation tracks, the clustering affinity matrix MUST enforce dynamic cannot-link constraints: any pair of embeddings $(\mathbf{e}_i, \mathbf{e}_j)$ whose corresponding temporal activations overlap in time within the same raw signal window MUST be assigned an infinite distance or penalization factor ($D_{ij} = \infty$). They MUST NOT be merged into the same speaker cluster under any metric distance threshold.

**WHY**:
Multi-speaker neural segmentation separates co-occurring voices into separate tracks within identical sliding windows. Without explicit cannot-link constraints, Agglomerative Hierarchical Clustering with an aggressive stopping threshold will merge two tracks spoken simultaneously by distinct individuals into a single speaker ID if their acoustic timbres share frequency characteristics (e.g., cross-talk between two family members or pitch-matched speakers), fundamentally violating the physical impossibility of a single human vocal tract producing two distinct, un-harmonized polyphonic voices at identical millisecond intervals.

**WHEN TO APPLY**:
Any diarization pipeline employing overlapping segment models (PyanNet, EEND, TS-VAD) connected to an offline or online clustering stage.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import numpy as np

def build_constrained_cosine_distance_matrix(
    embeddings: np.ndarray,
    overlapping_pairs: set[tuple[int, int]],
    cannot_link_penalty: float = 1e6
) -> np.ndarray:
    """
    Computes pairwise cosine distance and injects hard cannot-link constraints.
    
    Args:
        embeddings: Normalized ndarray of shape (N, D)
        overlapping_pairs: Set of (i, j) tuple indices that overlap temporally
        cannot_link_penalty: Infeasible high distance to block cluster merging
        
    Returns:
        dist_matrix: (N, N) distance matrix with cannot-link pairs forced to penalty
    """
    num_items = embeddings.shape[0]
    
    # Compute base Cosine Distance: 1.0 - (u . v)
    similarity = np.dot(embeddings, embeddings.T)
    # Numerical clip to avoid precision drift beyond [-1.0, 1.0]
    similarity = np.clip(similarity, -1.0, 1.0)
    dist_matrix = 1.0 - similarity

    # Set self-distance strictly to 0.0
    np.fill_diagonal(dist_matrix, 0.0)

    # Impose cannot-link invariants
    for i, j in overlapping_pairs:
        if i != j:
            dist_matrix[i, j] = cannot_link_penalty
            dist_matrix[j, i] = cannot_link_penalty

    # Verify symmetry
    assert np.allclose(dist_matrix, dist_matrix.T), "Distance matrix must be symmetric."
    return dist_matrix

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:44:27.334Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796546667334",
    "title": "Mutual Temporal Exclusion (Cannot-Link) Clustering Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-pyannote-speaker-diarization-community-1-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ac8ab753b011cf4b5236eb6153760604699d7e501d96a615026ebd71ce98fe6a"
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:44:27.334Z"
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
  "auth_token": "7a134d600beadeede132f1dd79ff7b440cddd8dfea7781e96351c9875137f084"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
