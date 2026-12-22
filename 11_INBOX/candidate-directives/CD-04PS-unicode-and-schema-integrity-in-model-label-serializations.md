# Candidate Directive: [CD-04PS] Unicode and Schema Integrity in Model Label Serializations

<!-- PROVENANCE_START
{
  "source_repository": "hf-prithivmlmods-gender-classifier-mini-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T11:17:14.616Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-prithivmlmods-gender-classifier-mini-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-prithivmlmods-gender-classifier-mini-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T11:17:14.616Z`  
> **Learning ID**: `LEARN-EVO-hf-prithivmlmods-gender-classifier-mini-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
Model configurations and client interfaces MUST NOT use un-escaped, un-normalized, or hardcoded string dictionaries that diverge from the canonical `id2label` mapping stored in `config.json`. All class mappings MUST deserialize through explicit Unicode normalization (NFC) and validate integer-keyed string representations against internal vocabulary indices.

**WHY**:
In `Gender-Classifier-Mini`, labels contain non-ASCII Unicode symbols: `"0": "Female \u2640"` (`Female ♀`) and `"1": "Male \u2642"` (`Male ♂`). Hardcoding string maps in downstream wrappers (`labels = {"0": "Female ♀", ...}`) introduces character encoding corruption (e.g., UTF-8 vs Latin-1 transcoding bugs on Windows runtime environments), leading to silent mapping lookup failures (`KeyError`) or corrupt logging output.

**WHEN TO APPLY**:
Whenever machine learning classification models utilize non-ASCII characters, emojis, or locale-sensitive symbols in class names, taxonomy definitions, or evaluation reports.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import unicodedata
from typing import Dict, Any

def extract_canonical_labels(model_config: Any) -> Dict[int, str]:
    """
    Extracts and normalizes id2label mappings from Hugging Face model config,
    preventing Unicode desynchronization and key type confusion.
    """
    if not hasattr(model_config, "id2label") or not model_config.id2label:
        raise ValueError("Model configuration missing valid 'id2label' mapping.")

    canonical_map: Dict[int, str] = {}
    for raw_id, label in model_config.id2label.items():
        try:
            int_id = int(raw_id)
        except (ValueError, TypeError) as exc:
            raise ValueError(f"Invalid non-integer label ID encountered: {raw_id}") from exc
        
        # Enforce canonical Unicode normalization (NFC)
        normalized_label = unicodedata.normalize("NFC", str(label)).strip()
        canonical_map[int_id] = normalized_label

    return canonical_map
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: NEVER WRITE THIS
# Hardcoding dictionary with divergent Unicode byte representations
labels = {"0": "Female ♀", "1": "Male ♂"}
# Direct string indexing without normalization or bounds checking
class_name = labels[str(predicted_index)] 
```

**VERIFICATION METHOD**:
Execute an assertion validating bidirectional equivalence:
```python
for key, val in model.config.id2label.items():

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T11:17:14.848Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797938234848",
    "title": "Unicode and Schema Integrity in Model Label Serializations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-prithivmlmods-gender-classifier-mini-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "030e872bcbd2f7fe4f394c2bdb6950ac57d55079b21bfc0b1e7ed2dd477c9415"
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
        "Harvested/verified timestamp recorded: 2026-12-22T11:17:14.848Z"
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
  "auth_token": "a5c1a67f3b1b0764270c0220fc23e77037da4a6e4841b437bd83454d7bc9d191"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
