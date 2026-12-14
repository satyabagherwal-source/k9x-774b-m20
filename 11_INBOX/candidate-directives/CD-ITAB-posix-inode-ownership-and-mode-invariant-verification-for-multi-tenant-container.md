# Candidate Directive: [CD-ITAB] POSIX Inode Ownership and Mode Invariant Verification for Multi-Tenant Containers

<!-- PROVENANCE_START
{
  "source_repository": "goharbor/harbor",
  "source_url": "https://github.com/goharbor/harbor",
  "source_version": "ece8c780",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T10:22:25.475Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-goharbor-harbor",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [goharbor/harbor](https://github.com/goharbor/harbor) (Revision: `ece8c780`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T10:22:25.475Z`  
> **Learning ID**: `learn-github-goharbor-harbor`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: DANGEROUS_SECURITY_ADVICE: Recommends global read-write-execute permissions (777)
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

def mark_file(file_path: str, mode: int = 0o644, uid: int = DEFAULT_UID, gid: int = DEFAULT_GID) -> None:
    """
    Enforces deterministic mode mask and UID/GID chown on generated configuration targets.
    """
    os.chmod(file_path, mode)
    try:
        os.chown(file_path, uid, gid)
    except PermissionError:
        logging.warning("Insufficient privileges to chown %s to %d:%d", file_path, uid, gid)
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Blind filesystem copies without mask or permission checks
def unsafe_copy_cert(src: str, dst: str):
    # DANGEROUS: shutil.copy preserves source permissions which may be 0600 root:root
    # Container running as UID 10000 will crash with EACCES!
    shutil.copy(src, dst)
    # DANGEROUS: os.system("chmod 777") opens world-writable security hole
    os.system(f"chmod 777 {dst}")
```

**VERIFICATION METHOD**:
Automated integration assertion during configuration boot:
```python
def test_cert_permissions():
    test_path = "/tmp/test_ca.crt"
    with open(test_path, "w") as f:
        f.write("---CERT---")
    
    # Restrict to root only
    os.chmod(test_path, 0o600)
    try:
        # Assuming current user is not DEFAULT_UID
        validate_and_secure_certificate(test_path, expected_uid=DEFAULT_UID)
        assert False, "Should have raised PermissionError"
    except PermissionError:
        pass
    finally:
        os.remove(test_path)
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:22:25.474Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: DANGEROUS_SECURITY_ADVICE: Recommends global read-write-execute permissions (777)",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797243745474",
    "title": "POSIX Inode Ownership and Mode Invariant Verification for Multi-Tenant Containers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "goharbor/harbor",
    "source_uri": "https://github.com/goharbor/harbor",
    "source_version": "HEAD",
    "content_hash": "d6d8a72bb226624d8fe58398549649e5752111b37fbc1a87b2196d19d77d3ce1"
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
      "status": "FAIL",
      "score": 0.4,
      "is_adversarial": false,
      "has_dangerous_security": true,
      "directive_opposition": false,
      "opposing_rule": null,
      "unsupported_assumptions": [],
      "findings": [
        "DANGEROUS_SECURITY_ADVICE: Recommends global read-write-execute permissions (777)"
      ],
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
        "Harvested/verified timestamp recorded: 2026-12-14T10:22:25.474Z"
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
  "auth_token": "70f1c1caed4ab3fbb094536e6f8b9dfb9e593f9fbb92a5a501836ee859ec309d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
