# Candidate Directive: [CD-OZ4Z] Absolute Boundary Enforcement for Sandboxed Snapshot Ingestion

<!-- PROVENANCE_START
{
  "source_repository": "EL4CTEO/fast-anything",
  "source_url": "https://github.com/EL4CTEO/fast-anything",
  "source_version": "36630542",
  "license": "Apache-2.0",
  "timestamp": "2026-12-25T09:35:36.419Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-el4cteo-fast-anything",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) (Revision: `36630542`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-25T09:35:36.419Z`  
> **Learning ID**: `learn-github-el4cteo-fast-anything`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
File ingestion routines, directory pack engines, and automated patch delivery pipelines MUST reject target paths resolving to symlinks, directory junctions, NTFS reparse points, or relative parent navigations (`..`), and MUST enforce path containment checks strictly *prior* to opening file descriptors or invoking unpack/write routines.

**WHY**:
Autonomous coding agents frequently inject symlinks pointing outside the workspace (e.g., `ln -s /etc/passwd ./leak.txt` or `junction C:\Windows C:\project\win`), or craft patches containing directory traversal elements (`../../target`). If a snapshotting or patch-applying system traverses symlinks during packing, it leaks host secrets (SSH keys, cloud tokens) into snapshot artifacts. If it follows symlinks or directory junctions during unpacking/patch application, it overwrites files outside the repository boundary, compromising the host.

**WHEN TO APPLY**:
In all file packing, snapshotting, automated patching, and Git deliver/undo engines interacting with external or untrusted workspaces.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { lstatSync, realpathSync } from 'node:fs';
import { resolve, normalize, isAbsolute, relative } from 'node:path';

export function assertSafeWorkspacePath(root: string, candidateRelativePath: string): string {
  // 1. Disallow null bytes and malformed paths
  if (candidateRelativePath.includes('\0')) {
    throw new Error('Invalid path: null byte detected.');
  }

  // 2. Normalize and verify lack of upward directory traversal
  const normalized = normalize(candidateRelativePath);
  if (normalized.startsWith('..') || isAbsolute(normalized)) {
    throw new Error(`Invalid candidate path: "${candidateRelativePath}" escapes boundary.`);
  }

  const resolvedRoot = realpathSync(root);
  const targetAbsPath = resolve(resolvedRoot, normalized);

  // 3. Confirm path containment relative to real root
  const rel = relative(resolvedRoot, targetAbsPath);
  if (rel.startsWith('..') || isAbsolute(rel)) {
    throw new Error(`Refusing path traversal outside root: "${candidateRelativePath}".`);
  }

  // 4. Strict Symlink / Junction / Reparse Point Interception
  // Walk every path segment from root down to ensure no intermediate symlinks exist
  const segments = normalized.split(/[/\\]/);
  let current = resolvedRoot;

  for (const segment of segments) {
    current = resolve(current, segment);
    try {
      const stat = lstatSync(current);
      if (stat.isSymbolicLink()) {
        throw new Error(`Refusing linked path or submodule: "${candidateRelativePath}".`);
      }
    } catch (err: unknown) {
      const sysErr = err as NodeJS.ErrnoException;
      // It's acceptable for leaf nodes not to exist during pre-write validation
      if (sysErr.code === 'ENOENT') {
        break;
      }
      throw err;
    }
  }

  return targetAbsPath;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// INSECURE PATTERN: Relies on string prefix matching or standard statSync
function writeAttemptFile(rootDir: string, relPath: string, content: Buffer) {
  const fullPath = path.join(rootDir, relPath);
  // statSync follows symlinks! An attacker creates a symlink "linked -> /etc" in rootDir,
  // and statSync("rootDir/linked/shadow") validates while escaping rootDir.
  if (fullPath.startsWith(rootDir)) {
    fs.writeFileSync(fullPath, content); // CRITICAL REMOTE FILE OVERWRITE VULNERABILITY
  }
}
```

**VERIFICATION METHOD**:
Integration tests that construct directory symlinks and Windows NTFS junctions pointing to directories outside the test temporary directory, verify that snapshot ingestion aborts with a matching security error regex (`/Linked sources or submodules/`), and verify that patch deliver/undo operations leave external targets untouched.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:35:36.418Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798191336418",
    "title": "Absolute Boundary Enforcement for Sandboxed Snapshot Ingestion",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "EL4CTEO/fast-anything",
    "source_uri": "https://github.com/EL4CTEO/fast-anything",
    "source_version": "HEAD",
    "content_hash": "4d46dd098acb6e16163a8a04cdde03ef88043289707610eb39aef28cf5902869"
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:35:36.418Z"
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
  "auth_token": "bc04ab8fb8496a2366aa3ae3f29f4aa9c2a8cd009fc99cea7b2482f182ab3ecc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
