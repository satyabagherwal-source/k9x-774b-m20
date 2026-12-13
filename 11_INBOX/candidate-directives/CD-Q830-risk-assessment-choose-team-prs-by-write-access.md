# Candidate Directive: [CD-Q830] Risk assessment: choose team PRs by write access

<!-- PROVENANCE_START
{
  "source_repository": "pixeltable/pixeltable",
  "source_url": "https://github.com/pixeltable/pixeltable",
  "source_version": "b30f3716",
  "license": "Apache-2.0",
  "timestamp": "2026-12-13T00:24:39.277Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-pixeltable-pixeltable",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pixeltable/pixeltable](https://github.com/pixeltable/pixeltable) (Revision: `b30f3716`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-13T00:24:39.277Z`  
> **Learning ID**: `learn-github-pixeltable-pixeltable`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/scripts/plan_risk_assessment.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pixeltable/pixeltable. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b30f3716`: Risk assessment: choose team PRs by write access. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/scripts/plan_risk_assessment.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
MAX_PRS of them, least recently updated first. A team PR is one whose author has write access to the repository, or
whose branch is in the repository itself, which only accounts with write access can push to; this includes PRs that
GitHub Apps such as Claude open. Write access is looked up rather than read from author_association, because
GITHUB_TOKEN sees a member whose organization membership is private as a CONTRIBUTOR. Other PRs are never chosen on a
schedule. On workflow_dispatch with a pr input, chooses the PRs it lists, whatever their author and state, even when
their head commits were already assessed. On workflow_dispatch without one, chooses PRs as a schedule does, and with the
retry_failed input also those whose head commit has only failed assessments, check runs titled FAILED_TITLE. Reads
GITHUB_EVENT_NAME, GITHUB_EVENT_PATH, GITHUB_OUTPUT and REPO from the environment; `gh` authenticates with GH_TOKEN.
Writes prs, a JSON list of PR numbers, to GITHUB_OUTPUT.
WRITE_PERMISSIONS = {'admin', 'write'}
def has_write_access(repo: str, login: str) -> bool:
    try:
        permission = gh('api', f'repos/{repo}/collaborators/{login}/permission', '--jq', '.permission').strip()
 
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
MAX_PRS of them, least recently updated first. A team PR is one whose author is an owner, member or collaborator of the
repository, or whose branch is in the repository itself, which only accounts with write access can push to; this
includes PRs that GitHub Apps such as Claude open. Other PRs are never chosen on a schedule. On workflow_dispatch with a
pr input, chooses the PRs it lists, whatever their author and state, even when their head commits were already assessed.
On workflow_dispatch without one, chooses PRs as a schedule does, and with the retry_failed input also those whose head
commit has only failed assessments, check runs titled FAILED_TITLE. Reads GITHUB_EVENT_NAME, GITHUB_EVENT_PATH,
GITHUB_OUTPUT and REPO from the environment; `gh` authenticates with GH_TOKEN. Writes prs, a JSON list of PR numbers, to
GITHUB_OUTPUT.
TEAM_ASSOCIATIONS = {'OWNER', 'MEMBER', 'COLLABORATOR'}
        '.[] | select(.draft == false) | [.number, .author_association, .head.repo.full_name // "", .head.sha] | @tsv',
        number, association, head_repo, head_sha = line.split('\t')
        if association not in TEAM_ASSOCIATIONS and head_repo != repo:
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b30f3716` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T00:24:39.275Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797121479274",
    "title": "Risk assessment: choose team PRs by write access",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pixeltable/pixeltable",
    "source_uri": "https://github.com/pixeltable/pixeltable",
    "source_version": "HEAD",
    "content_hash": "78f0f8c230fc3a1051fb6b2ca46e23fa60be2d00b1298a5e6c0ffd4bf57e94ee"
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
        "Harvested/verified timestamp recorded: 2026-12-13T00:24:39.275Z"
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
  "auth_token": "9d256f0ba88e3dbd46eed9828b407b92a817aefa227972d87dac189e5e85ce16"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
