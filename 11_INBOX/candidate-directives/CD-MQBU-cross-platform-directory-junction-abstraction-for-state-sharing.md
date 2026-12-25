# Candidate Directive: [CD-MQBU] Cross-Platform Directory Junction Abstraction for State Sharing

<!-- PROVENANCE_START
{
  "source_repository": "flyhero-antumi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T10:29:50.733Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-flyhero-antumi-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flyhero-antumi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T10:29:50.733Z`  
> **Learning ID**: `LEARN-EVO-flyhero-antumi-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When virtualizing user configurations across multiple managed accounts on Windows and POSIX systems where file-level symlinks require elevated permissions (`SeCreateSymbolicLinkPrivilege`), the synchronization engine **MUST** use NTFS directory junctions (`junction`) for directories on Windows and standard symbolic links (`file` / `dir`) on POSIX, and **MUST** implement pre-flight collision absorption: existing non-empty physical directories in the destination target must be scanned and their distinct files moved (`rename`) into the master source directory before unlinking and junctioning.

**WHY**:
Windows developer environments running under standard user privileges throw `EPERM` when invoking `fs.symlink(src, dst, 'file')` or `'dir'` unless Developer Mode is globally enabled. NTFS junctions (`junction`) bypass this restriction for directories. Furthermore, if an agent CLI runs before the junction is formed, it generates local scratch files in the target account directory; attempting to link over an existing directory triggers `EEXIST`. Without pre-absorption, either initial state is lost or the link fails, breaking cross-account session continuity.

**WHEN TO APPLY**:
Filesystem virtualization, configuration directory multiplexing, shared cache directories, and multi-tenant desktop applications running on Windows and Unix environments.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Pattern verified in packages/core/src/agent-account-home.ts
import { appendFile, lstat, mkdir, readdir, rename, rmdir, stat, symlink } from 'node:fs/promises'
import path from 'node:path'

export type SharedEntry = {
  name: string
  create?: 'dir' | 'file'
}

async function kind(file: string, follow = false): Promise<'link' | 'dir' | 'file' | null> {
  try {
    const found = await (follow ? stat : lstat)(file)
    return found.isSymbolicLink() ? 'link' : found.isDirectory() ? 'dir' : 'file'
  } catch {
    return null
  }
}

// Absorbs existing directory contents from target into master source before linking
async function absorb(dir: string, into: string): Promise<boolean> {
  for (const name of await readdir(dir)) {
    const target = path.join(into, name)
    if ((await kind(target)) === null) {
      await rename(path.join(dir, name), target)
    }
  }
  return rmdir(dir).then(() => true, () => false)
}

export async function linkShared(home: string, own: string, entries: readonly SharedEntry[]): Promise<void> {
  await mkdir(home, { recursive: true, mode: 0o700 })

  for (const entry of entries) {
    const source = path.join(own, entry.name)
    const link = path.join(home, entry.name)
    let found = await kind(source, true)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:29:50.921Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798194590921",
    "title": "Cross-Platform Directory Junction Abstraction for State Sharing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "flyhero-antumi-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "492c9e0cbf6d6b58964a10ff9535a6c531664e151b1eb940cc2c1efc1ea569f7"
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
        "Harvested/verified timestamp recorded: 2026-12-25T10:29:50.921Z"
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
  "auth_token": "b34333151a41df2c1a3c0a4fcb7c6d449e3a0773a73a9e8d366b823711b601b7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
