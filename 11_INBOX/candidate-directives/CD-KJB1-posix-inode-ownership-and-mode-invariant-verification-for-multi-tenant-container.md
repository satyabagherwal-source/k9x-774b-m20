# Candidate Directive: [CD-KJB1] POSIX Inode Ownership and Mode Invariant Verification for Multi-Tenant Containers

<!-- PROVENANCE_START
{
  "source_repository": "goharbor-harbor-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T10:23:45.657Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-goharbor-harbor-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [goharbor-harbor-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T10:23:45.657Z`  
> **Learning ID**: `LEARN-EVO-goharbor-harbor-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Configuration bootstrapper and container initialization engines MUST explicitly verify both POSIX filesystem ownership (UID/GID) and permissions (`st_mode`) for external secrets and CA certificates before reading or mounting them into service daemons. They MUST enforce restrictive execution flags (`0o600` for private keys, `0o640` / `0o644` for CA bundles) and prevent world-writable or unreadable configurations.

**WHY**:
Non-root containers (e.g., Harbor running services under UID `10000`, PostgreSQL under UID `999`) fail silently or crash in infinite restart loops if user-supplied certificates or storage configs cannot be read due to file ownership mismatches. Conversely, overly permissive masks (`0o777`) on private keys leak credentials to unauthorized container processes sharing the host mount.

**WHEN TO APPLY**:
Applies to container entrypoint bootstrap scripts, Python/Bash initialization daemons, Helm chart init-containers, and Kubernetes storage mount orchestrators.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Production Python configuration verification pattern
import os
import stat
import logging

DEFAULT_UID = 10000
DEFAULT_GID = 10000

def owner_can_read(mode: int) -> bool:
    return bool(mode & stat.S_IRUSR)

def other_can_read(mode: int) -> bool:
    return bool(mode & stat.S_IROTH)

def validate_and_secure_certificate(file_path: str, expected_uid: int = DEFAULT_UID) -> None:
    """
    Asserts file existence, ownership, and read permissions for daemon access.
    """
    if not os.path.exists(file_path):
        raise FileNotFoundError(f"Certificate file not found: {file_path}")

    st = os.stat(file_path)

    # Inode must be a regular file, never a directory or FIFO
    if not stat.S_ISREG(st.st_mode):
        raise ValueError(f"Path {file_path} is not a regular file")

    # Invariant: Owner must have read permissions
    if st.st_uid == expected_uid:
        if not owner_can_read(st.st_mode):
            raise PermissionError(f"File {file_path} owned by UID {expected_uid} lacks read permission")
    else:
        # If owned by different UID (e.g. host root), others MUST have read permissions
        if not other_can_read(st.st_mode):
            raise PermissionError(
                f"File {file_path} is owned by UID {st.st_uid}; "
                f"it must have read permission for others (o+r) to allow UID {expected_uid} access"
            )

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:23:45.852Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797243825852",
    "title": "POSIX Inode Ownership and Mode Invariant Verification for Multi-Tenant Containers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "goharbor-harbor-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "37f1e11cc1586474390b826aa42594ac4a4998dcb472b5830e2d0c2e68e7e89a"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-14T10:23:45.853Z"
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
  "auth_token": "b011a1bfb5510fc23e41d79e4c7de029d2b7146e282b75c94223889bbc8b85a5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
