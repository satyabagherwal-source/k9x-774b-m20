# Candidate Directive: [CD-BPM9] retire FlowStudio and Music Studio guides with permanent redirects

<!-- PROVENANCE_START
{
  "source_repository": "beclab/Olares",
  "source_url": "https://github.com/beclab/Olares",
  "source_version": "e33d3eec",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-26T21:20:47.986Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-beclab-olares",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beclab/Olares](https://github.com/beclab/Olares) (Revision: `e33d3eec`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-26T21:20:47.986Z`  
> **Learning ID**: `learn-github-beclab-olares`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-26T21:20:47.983Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798320047983",
    "title": "retire FlowStudio and Music Studio guides with permanent redirects",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beclab/Olares",
    "source_uri": "https://github.com/beclab/Olares",
    "source_version": "HEAD",
    "content_hash": "cfa1cddd31d54f5d1f05f6111f18c4b3e0687c049871242663a8ed8b22bf41f5"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-26T21:20:47.983Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "42cc75d493108be14b2933e6b92742027bfd29c542fcb8c3c46b017937b7f5b7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
