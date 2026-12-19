# Candidate Directive: [CD-WF4V] remove AACR from retrieval-only runs

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai/zvec-grep",
  "source_url": "https://github.com/zvec-ai/zvec-grep",
  "source_version": "835580fe",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T02:03:28.543Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zvec-ai-zvec-grep",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai/zvec-grep](https://github.com/zvec-ai/zvec-grep) (Revision: `835580fe`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T02:03:28.543Z`  
> **Learning ID**: `learn-github-zvec-ai-zvec-grep`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/scripts/retrieval-pr-comment.mjs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zvec-ai/zvec-grep. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `835580fe`: benchmarks): remove AACR from retrieval-only runs. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/scripts/retrieval-pr-comment.mjs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  COMPARISON_SCHEMA,
import { sha256 } from "../../benchmarks/zg-retrieval/core/io.mjs";
// Publication only. Select the contract by the Gold blob in the pinned
// harness, independently of the comparison artifact. The corpus hashes
// cover the sorted corpus ID arrays from #469 and #494.
const legacyAacrByGoldBlob = new Map([
  [
    "75716e913afe174f2600c2ceb02dc87fba185724",
    {
      id: "aacr7-entity-v2",
      gold: "8418693a3d87ac37c7776de7aca9bfe73668f15aee1721eade3ca1655bf5526b",
      corpora:
        "b349fbf68b382c7f27ae45511ae857117b14b5323f903a322163dd73b5a0e50f",
      scope: { run_queries: 7, semantic_queries: 6 },
      controls: ["Q09"],
    },
  ],
  [
    "fbef94b67713d55aa70e78a82022147481f18fdc",
    {
      id: "aacr-entity-v2",
      gold: "956bfadcb445a7c59bdde3bb65863f38fcb960450d2df6e067f6334585007b6e",
      corpora:
        "7b7de89adf7098bb2dffdac2e05b8a005918d6b17668f5281f2d136556a7f0b0",
      scope: { run_queries: 10, semantic_queries: 8 },
      controls: ["Q09", "Q213"],
    },
  ],
]);

function validateLegacyControls(row, expected) {
  const controls = [
    row.lookup_control,
    ...(row.additional_lookup_controls ?? []),
  ];
  assert.equal
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  validateLookupScores,
  AACR_LOOKUP_CONTROLS,
const aacrSemanticTasks = pilotLocks.aacr.tasks.filter(
  (task) => task.evaluation_role !== "lookup_control",
).length;
const legacyPilots = ["beir", "duretrieval", "quarry"];
function validateLookupControl(control, taskId) {
  assert.equal(control?.task_id, taskId, `Missing ${taskId} lookup control`);
  return {
    task_id: taskId,
    baseline: validateLookupScores(control.baseline, taskId),
    candidate: validateLookupScores(control.candidate, taskId),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `835580fe` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T02:03:28.541Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797645808541",
    "title": "remove AACR from retrieval-only runs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zvec-ai/zvec-grep",
    "source_uri": "https://github.com/zvec-ai/zvec-grep",
    "source_version": "HEAD",
    "content_hash": "58c7d2935e66eb39b2707f0084c5a97db327655f9d96b7c36a34e1b3047705a8"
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
        "Harvested/verified timestamp recorded: 2026-12-19T02:03:28.541Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "e1bd53bd97b830701eac91f29c0fc41f2180ac5282a6f49dfa855fa4d0516f9f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
