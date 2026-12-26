# Candidate Directive: [CD-BUR2] docs: retire FlowStudio and Music Studio guides with permanent redirects

<!-- PROVENANCE_START
{
  "source_repository": "beclab-olares-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T21:20:54.409Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-beclab-olares-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beclab-olares-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T21:20:54.409Z`  
> **Learning ID**: `LEARN-EVO-beclab-olares-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `docs/.vitepress/_redirects.nginx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in beclab/Olares. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e33d3eec`: docs: retire FlowStudio and Music Studio guides with permanent redirects. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/.vitepress/_redirects.nginx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
location = /use-cases/music-studio { return 301 /use-cases/ace-music; }
location = /zh/use-cases/music-studio { return 301 /zh/use-cases/ace-music; }
location = /use-cases/ace-step { return 301 /use-cases/ace-music; }
location = /zh/use-cases/ace-step { return 301 /zh/use-cases/ace-music; }
location = /use-cases/ace-step-1.5 { return 301 /use-cases/ace-music; }
location = /zh/use-cases/ace-step-1.5 { return 301 /zh/use-cases/ace-music; }
location = /use-cases/flowstudio { return 301 /use-cases/qwen-image-2.1; }
location = /zh/use-cases/flowstudio { return 301 /zh/use-cases/qwen-image-2.1; }
location = /use-cases/flowstudio-create { return 301 /use-cases/qwen-image-2.1; }
location = /zh/use-cases/flowstudio-create { return 301 /zh/use-cases/qwen-image-2.1; }
location = /use-cases/flowstudio-lares { return 301 /use-cases/lares-creative-studio; }
location = /zh/use-cases/flowstudio-lares { return 301 /zh/use-cases/lares-creative-studio; }
location = /one/ace-step { return 301 /use-cases/ace-music; }
location = /zh/one/ace-step { return 301 /zh/use-cases/ace-music; }
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
location = /use-cases/ace-step { return 301 /use-cases/music-studio; }
location = /zh/use-cases/ace-step { return 301 /zh/use-cases/music-studio; }
location = /use-cases/ace-step-1.5 { return 301 /use-cases/music-studio; }
location = /zh/use-cases/ace-step-1.5 { return 301 /zh/use-cases/music-studio; }
location = /use-cases/flowstudio-create { return 301 /use-cases/flowstudio; }
location = /zh/use-cases/flowstudio-create { return 301 /zh/use-cases/flowstudio; }
location = /one/ace-step { return 301 /use-cases/music-studio; }
location = /zh/one/ace-step { return 301 /zh/use-cases/music-studio; }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e33d3eec` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T21:20:54.633Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798320054633",
    "title": "docs: retire FlowStudio and Music Studio guides with permanent redirects",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beclab-olares-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "55d3a69295f4e804f9b8c55a831407d149be3518c2b66e2a0646d39d663bb135"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-26T21:20:54.634Z"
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
  "auth_token": "3f16d5220c86147d6419df0afc089fdf7fab7d326514cd389cdfa94192c93281"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
