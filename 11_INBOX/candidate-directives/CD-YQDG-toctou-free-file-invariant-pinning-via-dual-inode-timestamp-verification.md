# Candidate Directive: [CD-YQDG] TOCTOU-Free File Invariant Pinning via Dual Inode/Timestamp Verification

<!-- PROVENANCE_START
{
  "source_repository": "Minglink/dsh-infinite-gen-5",
  "source_url": "https://github.com/Minglink/dsh-infinite-gen-5",
  "source_version": "1c023464",
  "license": "NOASSERTION",
  "timestamp": "2026-12-05T11:01:45.604Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-minglink-dsh-infinite-gen-5",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5) (Revision: `1c023464`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-05T11:01:45.604Z`  
> **Learning ID**: `learn-github-minglink-dsh-infinite-gen-5`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

    // 4. Post-read verification: Ensure file was not altered while reading
    const after = fs.lstatSync(resolved, { bigint: true });
    const postFdStat = fs.fstatSync(fd, { bigint: true });
    if (!sameFileIdentity(before, postFdStat) || !sameFileIdentity(before, after)) {
      throw new Error(`TOCTOU race detected: file modified concurrently during read`);
    }

    return data;
  } finally {
    fs.closeSync(fd);
  }
}
```

**NEGATIVE CONSTRAINT**:
```javascript
// ANTI-PATTERN: Prone to TOCTOU and symlink race attacks
function readUnsafeFile(filename) {
  const resolved = path.resolve(filename);
  // Vulnerable window starts here:
  if (fs.existsSync(resolved) && !fs.lstatSync(resolved).isSymbolicLink()) {
    // Attacker replaces resolved with a symlink or malicious payload right here!
    return fs.readFileSync(resolved);
  }
  throw new Error('Invalid file');
}
```

**VERIFICATION METHOD**:
Execute concurrency stress tests using an active file replacer thread:
1. Spin up an asynchronous worker loop that swaps a benign target file with a symlink pointing outside the root.
2. Call `readStableRegularFile` concurrently in a test harness.
3. Assert that every single read either succeeds with authentic bytes or throws `TOCTOU race detected` / `Target is not a regular file`, with zero leaks or reads from the target of the symlink.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T11:01:45.602Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796468505602",
    "title": "TOCTOU-Free File Invariant Pinning via Dual Inode/Timestamp Verification",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Minglink/dsh-infinite-gen-5",
    "source_uri": "https://github.com/Minglink/dsh-infinite-gen-5",
    "source_version": "HEAD",
    "content_hash": "376e418a478e3c576908464e5a56c1043da1a5fd94a2898b698caf957f3d4f13"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-05T11:01:45.602Z"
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
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "508e7df6ea8ae7cc3254201db1efb89212f70e27cf14e6ff89bde2d6bd0befcd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
