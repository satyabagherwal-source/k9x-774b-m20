# Candidate Directive: [CD-PMGB] Absolute Boundary Enforcement for Sandboxed Snapshot Ingestion

<!-- PROVENANCE_START
{
  "source_repository": "el4cteo-fast-anything-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T09:36:06.355Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-el4cteo-fast-anything-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [el4cteo-fast-anything-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T09:36:06.355Z`  
> **Learning ID**: `LEARN-EVO-el4cteo-fast-anything-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:36:06.634Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798191366634",
    "title": "Absolute Boundary Enforcement for Sandboxed Snapshot Ingestion",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "el4cteo-fast-anything-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "de51b4d46bdebb7ea245357168523905dfd2e0073eeea08487c807d59c8f42fb"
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:36:06.634Z"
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
  "auth_token": "84be0a0bfaa7624cd9442da91bf181abdf29f4185bfa8ae85a387caf4ed679c7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
