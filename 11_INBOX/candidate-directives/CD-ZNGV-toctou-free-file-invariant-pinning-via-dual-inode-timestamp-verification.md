# Candidate Directive: [CD-ZNGV] TOCTOU-Free File Invariant Pinning via Dual Inode/Timestamp Verification

<!-- PROVENANCE_START
{
  "source_repository": "minglink-dsh-infinite-gen-5-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T11:02:28.324Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-minglink-dsh-infinite-gen-5-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [minglink-dsh-infinite-gen-5-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T11:02:28.324Z`  
> **Learning ID**: `LEARN-EVO-minglink-dsh-infinite-gen-5-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When validating, parsing, or loading external, security-sensitive binaries, plugins, or configurations from untrusted disk paths, implementations MUST verify file system metadata (`dev`, `ino`, `size`, `mtimeNs`, `ctimeNs`) immediately BEFORE and AFTER opening and reading the file descriptor. Implementations MUST NOT rely on path-based stat checks prior to `open()`.

**WHY**:
Path-based validation prior to reading creates a Time-of-Check to Time-of-Use (TOCTOU) race condition. An unprivileged attacker or concurrent thread can replace an authorized target binary or configuration file with a malicious symlink or altered payload after the path check has succeeded, but before the file stream is consumed. Verifying file descriptor metadata against pre-open `lstat` guarantees atomicity.

**WHEN TO APPLY**:
Apply in all runtimes loading BYO (Bring-Your-Own) binaries, dynamic libraries (`.dll`, `.so`, `.dylib`), decompiler plugins, or cached analysis manifests where symlink spoofing or concurrent modification presents an escalation or poisoning hazard.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Sourced from engine_runtime.js
import fs from 'node:fs';
import path from 'node:path';

function sameFileIdentity(a, b) {
  return ['dev', 'ino', 'size', 'mtimeNs', 'ctimeNs'].every((key) => a[key] === b[key]);
}

export function readStableRegularFile(filename, maximumBytes) {
  const resolved = path.resolve(filename);
  
  // 1. Initial pre-check on path to disallow symbolic links
  const before = fs.lstatSync(resolved, { bigint: true });
  if (before.isSymbolicLink() || !before.isFile()) {
    throw new Error(`Target is not a regular file: ${resolved}`);
  }
  if (before.size > BigInt(maximumBytes)) {
    throw new Error(`File exceeds maximum bounded size of ${maximumBytes} bytes`);
  }

  // 2. Open file descriptor directly
  const fd = fs.openSync(resolved, 'r');
  try {
    // 3. Post-open verification: Verify FD matches the pre-check lstat
    const fdStat = fs.fstatSync(fd, { bigint: true });
    if (!sameFileIdentity(before, fdStat)) {
      throw new Error(`TOCTOU race detected: file changed before open`);
    }

    const data = Buffer.alloc(Number(before.size));
    let offset = 0;
    while (offset < data.length) {
      const bytesRead = fs.readSync(fd, data, offset, data.length - offset, null);
      if (bytesRead === 0) {
        throw new Error(`File unexpectedly truncated during read operations`);
      }
      offset += bytesRead;
    }

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T11:02:28.491Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796468548491",
    "title": "TOCTOU-Free File Invariant Pinning via Dual Inode/Timestamp Verification",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "minglink-dsh-infinite-gen-5-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a5e15f2d56668539fa40659e401a3d7585a750d798f20550a86fc4e2d3fa50da"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-05T11:02:28.492Z"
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
  "auth_token": "9a6b44cded46b9b3911347d54dc34587dc45258bddecbf13d97eb469efb3bd33"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
