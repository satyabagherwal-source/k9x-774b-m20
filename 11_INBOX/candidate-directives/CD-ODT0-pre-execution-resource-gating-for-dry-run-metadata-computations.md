# Candidate Directive: [CD-ODT0] Pre-Execution Resource-Gating for Dry-Run & Metadata Computations

<!-- PROVENANCE_START
{
  "source_repository": "saltstack/salt",
  "source_url": "https://github.com/saltstack/salt",
  "source_version": "e47a6ed4",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T09:08:25.188Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-saltstack-salt",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [saltstack/salt](https://github.com/saltstack/salt) (Revision: `e47a6ed4`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T09:08:25.188Z`  
> **Learning ID**: `learn-github-saltstack-salt`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
Run property-based benchmarks executing dry-runs on 500 MB randomized binary/text inputs with `show_changes=False`; assert memory peak remains under 10 MB and execution time stays under 100 milliseconds.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T09:08:25.188Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796807305188",
    "title": "Pre-Execution Resource-Gating for Dry-Run & Metadata Computations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "saltstack/salt",
    "source_uri": "https://github.com/saltstack/salt",
    "source_version": "HEAD",
    "content_hash": "1f48f5e72c256b8fce89e32704d75f920240d571a86808ad5ee55fa59b55aed3"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:08:25.188Z"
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
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "a646ba97d95ea8106f69e52be6db5b89e88feb7e19334fcce813964b065608bf"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
