# Candidate Directive: [CD-535C] The 8 Learning Extraction Artifacts

<!-- PROVENANCE_START
{
  "source_repository": "BuilderIO/builder",
  "source_url": "https://github.com/BuilderIO/builder",
  "source_version": "9a827f61",
  "license": "MIT",
  "timestamp": "2026-12-20T09:25:47.184Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-builderio-builder",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [BuilderIO/builder](https://github.com/BuilderIO/builder) (Revision: `9a827f61`).  
> **License**: MIT | **Timestamp**: `2026-12-20T09:25:47.184Z`  
> **Learning ID**: `learn-github-builderio-builder`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence (VAGUE_APPLICABILITY_SCOPE: Lacks explicit applicability conditions (WHEN TO APPLY); WHY: Missing technical rationale and root-cause justification; WHEN TO APPLY: Missing explicit triggering conditions)
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain M

## Original Learning Payload (100% Preserved)
| # | Artifact Type | Extracted Engineering Intelligence |
|---|---------------|------------------------------------|
| 1 | **Pattern** | Declarative Hydration Twin: Generating twin components specifically for hydration that declare events statically in templates while retaining dynamic slot projection. |
| 2 | **Rule** | Monorepos testing multiple incompatible major versions of an SSR framework MUST isolate workspace hoisting limits via `hoistingLimits: workspaces`. |
| 3 | **Architecture Principle** | Structural CMS separation: The document model (`BuilderBlock`) must never depend on the target rendering runtime; runtimes register factories against the model. |
| 4 | **Failure Mode** | Pre-Hydration Event Loss: Imperatively binding listeners (`renderer.listen`) drops clicks occurring between initial HTML render and client bundle execution. |
| 5 | **Reusable Skill** | Playwright Pre-Hydration Interception: Pausing script transfers to assert pre-hydration event queueing and post-hydration execution. |
| 6 | **Decision** | Retain custom lightweight `BehaviorSubject` in `@builder.io/core` instead of taking a dependency on `rxjs` to eliminate downstream bundle bloat. |
| 7 | **Anti-pattern** | Using `options.omit \|\| 'default'` which treats empty strings (`''`) as falsy and strips necessary metadata. |
| 8 | **Verification Method** | Cross-framework Playwright runner matching canonical test specifications across multiple framework targets via `SDK_MAP`. |

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T09:25:47.183Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence (VAGUE_APPLICABILITY_SCOPE: Lacks explicit applicability conditions (WHEN TO APPLY); WHY: Missing technical rationale and root-cause justification; WHEN TO APPLY: Missing explicit triggering conditions)",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.59,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 59%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=WARN, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797758747183",
    "title": "The 8 Learning Extraction Artifacts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "BuilderIO/builder",
    "source_uri": "https://github.com/BuilderIO/builder",
    "source_version": "HEAD",
    "content_hash": "1c0bf95f829dbd63000e2f6564e9c1d9b60692fe011796b139796686598ab72f"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
      "score": 0.7,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [
        "VAGUE_APPLICABILITY_SCOPE: Lacks explicit applicability conditions (WHEN TO APPLY)"
      ],
      "details": [
        "Free of local workstation path artifacts"
      ]
    },
    "completeness": {
      "status": "WARN",
      "score": 0.4,
      "has_rule": true,
      "has_why": false,
      "has_when": false,
      "missing_fields": [
        "WHY: Missing technical rationale and root-cause justification",
        "WHEN TO APPLY: Missing explicit triggering conditions"
      ],
      "details": [
        "Preserves normative RULE declaration"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-20T09:25:47.183Z"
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
    "WHY: Missing technical rationale and root-cause justification",
    "WHEN TO APPLY: Missing explicit triggering conditions",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "054d4d1de3aa44c7b0a307b5dfeea1bd5676b262efea2c2ab38377c23a678849"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
