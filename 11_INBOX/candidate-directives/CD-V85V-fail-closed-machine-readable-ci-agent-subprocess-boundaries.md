# Candidate Directive: [CD-V85V] Fail-Closed Machine-Readable CI/Agent Subprocess Boundaries

<!-- PROVENANCE_START
{
  "source_repository": "meshery/meshery",
  "source_url": "https://github.com/meshery/meshery",
  "source_version": "3a80b755",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T10:38:45.523Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-meshery-meshery",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meshery/meshery](https://github.com/meshery/meshery) (Revision: `3a80b755`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T10:38:45.523Z`  
> **Learning ID**: `learn-github-meshery-meshery`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'treat': candidate forbids action ('never treat') while canonical Rule CANON-001 prescribes it ('always treat'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
External CLI wrappers and agent orchestration tools invoking subprocesses (e.g., `gh`, `kubectl`, `docker`) MUST parse stdout/stderr into strict machine-readable contracts and MUST explicitly fail-closed. If the subprocess returns an empty payload, invalid JSON, or a non-zero exit code, the wrapper MUST NOT return default empty data structures (e.g., `[]`, `{}`); it MUST return explicit `null` fields and terminate with a non-zero exit code.

**WHY**:
Downstream autonomous agents and automated gates rely on standard output to determine whether PR checks or reviews passed. If an error in CLI execution, rate-limiting proxy, or authentication returns an empty string or empty array `[]`, downstream parsers evaluate `len(failed_checks) == 0` as `True`, classifying a catastrophic tooling crash as a completely green/clean pull request. This bypasses branch protection and merges broken or unverified code.

**WHEN TO APPLY**:
Any Python, Go, Node.js, or Shell script executing as an automation skill, agent tool, or CI/CD gate.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Extracted from .agents/skills/iterate-pr/scripts/fetch_pr_feedback.py
def fail(message: str) -> NoReturn:
    """Emit a machine-readable failure and exit non-zero.
    
    'summary' and 'feedback' are explicitly null so a caller reading only
    stdout cannot mistake a failed lookup for a clean PR.
    """
    print(
        json.dumps(
            {
                "status": "error",
                "error": message,
                "pr": None,
                "summary": None,
                "feedback": None,
                "action_required": (
                    "STOP: PR feedback could not be fetched, so this PR's review "
                    "state is unknown. Do not treat this as 'no feedback' and do "
                    f"not merge. Cause: {message}"
                ),
            },
            indent=2,
        )
    )
    sys.exit(1)

def run_gh_json_list(args: list[str]) -> list[dict[str, Any]]:
    result = run_gh_json(args)
    # INVARIANT: None or empty payload is a failure, not an empty list of items.
    if result is None:
        raise RuntimeError(
            f"gh {' '.join(args)} exited 0 but returned no output; "
            "the response was not delivered, so status is unknown"
        )
    if not isinstance(result, list):
        raise RuntimeError(
            f"gh {' '.join(args)} returned {type(result).__name__}, expected a list of pages"
        )
    return flatten_pages(result)
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Defaulting missing/errored subprocess output to empty structures
def get_pr_checks():
    res = subprocess.run(["gh", "pr", "checks"], capture_output=True, text=True)
    if res.returncode != 0:
        # CATASTROPHIC BUG: Returning empty list makes agent think 0 checks failed!
        return [] 
    return json.loads(res.stdout) if res.stdout else []
```

**VERIFICATION METHOD**:
Mock a subprocess returning an empty string or exit code 1 and assert the wrapper script exits with status code 1 and emits `{"status": "error", "checks": null}` to stdout.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T10:38:45.523Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'treat': candidate forbids action ('never treat') while canonical Rule CANON-001 prescribes it ('always treat'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0.51,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 51%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=FAIL.",
  "item": {
    "id": "cand-1797590325523",
    "title": "Fail-Closed Machine-Readable CI/Agent Subprocess Boundaries",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "meshery/meshery",
    "source_uri": "https://github.com/meshery/meshery",
    "source_version": "HEAD",
    "content_hash": "03e273dea453677b2f3df1554852480f02c8adbe8b570d02f5e89d93ae46dce6"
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
      "status": "FAIL",
      "score": 0.4,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": true,
      "opposing_rule": "RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
      "unsupported_assumptions": [],
      "findings": [
        "DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant): Opposing directive on 'treat': candidate forbids action ('never treat') while canonical Rule CANON-001 prescribes it ('always treat')"
      ],
      "details": [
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
        "Harvested/verified timestamp recorded: 2026-12-18T10:38:45.523Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "FAIL",
      "score": 0.4,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": true,
      "conflicting_rule": "RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
      "findings": [
        "CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-001 (Untrusted External Input Boundary Invariant)"
      ],
      "details": []
    }
  },
  "detected_contradictions": [
    "Canonical opposition: Clashes with RULE-CANON-001 (Untrusted External Input Boundary Invariant)",
    "Conflict with RULE-CANON-001 (Untrusted External Input Boundary Invariant)"
  ],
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
  "auth_token": "843d74d91a3edd3dc9b0fd222a34eb4ef828d04ed9a404da2f5f5a94a0d8110d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
