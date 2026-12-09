# Candidate Directive: [CD-QKWQ] Pre-Execution Resource-Gating for Dry-Run & Metadata Computations

<!-- PROVENANCE_START
{
  "source_repository": "saltstack-salt-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T09:10:07.558Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-saltstack-salt-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [saltstack-salt-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T09:10:07.558Z`  
> **Learning ID**: `LEARN-EVO-saltstack-salt-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
In operations supporting a dry-run or verification mode (`test=True`, `dry_run=True`), high-cost transformation, serialization, or calculation routines (such as deep structural diffs, checksum validations, or image rendering) MUST be short-circuited if their outputs are suppressed or not consumed downstream (e.g., `show_changes=False`).

**WHY**:
Failing to gate expensive diff calculations on downstream consumer flags turns dry-run auditing into a Denial of Service attack vector. Diffs between multi-hundred-megabyte files generate gigabytes of heap allocations and lock execution engines for hours, despite the downstream report discarding the calculated diff.

**WHEN TO APPLY**:
Apply to configuration management engines, diff engines, audit loggers, RPC handlers, and API serializers where verbose diffs or deep copies can be requested or suppressed by flags.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
def check_file_changes(
    source_path: str,
    target_path: str,
    test_mode: bool = False,
    show_changes: bool = True,
) -> dict:
    source_stat = os.stat(source_path)
    target_stat = os.stat(target_path)

    changes = {}
    if (
        source_stat.st_size != target_stat.st_size
        or source_stat.st_mtime != target_stat.st_mtime
    ):
        # Always report change boolean
        changes["modified"] = True

        if show_changes:
            # GATED: Only compute the multi-megabyte diff if strictly requested
            changes["diff"] = compute_streaming_unified_diff(source_path, target_path)
        else:
            changes["diff"] = "<changes_omitted>"

    return changes
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Unconditionally executing expensive diffs and discarding at return
def check_file_meta_unsafe(show_changes=False):
    # Generates gigabytes of garbage on large LDIF/DB files during dry-run!
    diff = generate_heavy_text_diff(src, dst)
    if not show_changes:
        return "<changes_suppressed>"
    return diff
```

**VERIFICATION METHOD**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T09:10:07.706Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796807407706",
    "title": "Pre-Execution Resource-Gating for Dry-Run & Metadata Computations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "saltstack-salt-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d822fa8811115446aeaecdb918b864055a40050a43e38d090ea57d307bc8a6d9"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:10:07.706Z"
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
  "auth_token": "6500ed82f6017223218147bbec7f9a665fca09a8cbc872d0d105f3cf96f00055"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
