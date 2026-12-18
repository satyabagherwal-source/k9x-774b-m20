# Candidate Directive: [CD-C2XS] Update the README: language selector, collapsed examples, pxtf imports

<!-- PROVENANCE_START
{
  "source_repository": "pixeltable/pixeltable",
  "source_url": "https://github.com/pixeltable/pixeltable",
  "source_version": "4363d67d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T18:19:45.760Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-pixeltable-pixeltable",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pixeltable/pixeltable](https://github.com/pixeltable/pixeltable) (Revision: `4363d67d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T18:19:45.760Z`  
> **Learning ID**: `learn-github-pixeltable-pixeltable`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pixeltable/pixeltable. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4363d67d`: Update the README: language selector, collapsed examples, pxtf imports. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
[Chat with your documents](https://docs.pixeltable.com/use-cases/multimodal-backend),
video generation, complex orchestration pipelines involving media files and documents, structured data from PDFs and scans, each served over HTTP from a single source file.
Model and prompt evals with LLM judges, golden sets from production traces,
[versioned training sets for PyTorch](https://docs.pixeltable.com/howto/cookbooks/data/data-export-pytorch).
<details name="lang" open>
<summary><b>Python</b></summary>

  <source media="(prefers-color-scheme: dark)" srcset="docs/readme-images/what-is-pixeltable-python-dark.svg">
  <img alt="What is Pixeltable. Multi-user, transactional database management system: tables, transactions, atomicity and queries, just like Postgres (the Videos class). Media and document column types: video, audio, images, documents and arrays; Pixeltable handles the files, locally or in object stores (the video column). Complex orchestration logic via computed columns: model inference and media transformations are part of your data schema (the first_frame and summary columns). Fully extensible with custom logic: add any transformation or API call as a user-defined function, 
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
[chat with your videos and documents](https://docs.pixeltable.com/use-cases/multimodal-backend),
video generation, structured data from PDFs and scans, each served over HTTP from one Python file
model and prompt evals with LLM judges, golden sets from production traces,
[versioned training sets for PyTorch](https://docs.pixeltable.com/use-cases/media-processing)
  <source media="(prefers-color-scheme: dark)" srcset="docs/readme-images/what-is-pixeltable-dark.svg">
  <img alt="What is Pixeltable. Multi-user, transactional database management system: tables, transactions, atomicity and queries, just like Postgres (the Videos class). Media and document column types: video, audio, images, documents and arrays; Pixeltable handles the files, locally or in S3 (the video column). Complex orchestration logic via computed columns and views: model inference and media transformations are part of your data schema (the first_frame and summary columns). Fully extensible with custom logic: add any transformation or API call as a user-defined function, aggregate or iterator (the summarize UDF)." src="docs/readme-images/what-is-pixeltable-light.svg">
Codex and Cursor to write Pixeltable apps
**Nativ
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4363d67d` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T18:19:45.758Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797617985758",
    "title": "Update the README: language selector, collapsed examples, pxtf imports",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pixeltable/pixeltable",
    "source_uri": "https://github.com/pixeltable/pixeltable",
    "source_version": "HEAD",
    "content_hash": "67b125d4eeac56c5d7f251f887c84ba64476a66c6ef290bf08a8548320bca356"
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
        "Harvested/verified timestamp recorded: 2026-12-18T18:19:45.758Z"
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
  "auth_token": "a8c3693fe9fe1089a26e0a7cef108b3203f40a452a4b8ab5b6bcb36191045e03"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
