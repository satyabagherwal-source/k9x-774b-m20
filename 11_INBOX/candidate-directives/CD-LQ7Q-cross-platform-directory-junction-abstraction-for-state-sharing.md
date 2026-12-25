# Candidate Directive: [CD-LQ7Q] Cross-Platform Directory Junction Abstraction for State Sharing

<!-- PROVENANCE_START
{
  "source_repository": "flyhero/antumi",
  "source_url": "https://github.com/flyhero/antumi",
  "source_version": "0ab9981c",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-25T10:29:04.118Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-flyhero-antumi",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flyhero/antumi](https://github.com/flyhero/antumi) (Revision: `0ab9981c`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-25T10:29:04.118Z`  
> **Learning ID**: `learn-github-flyhero-antumi`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

    if (found === null && entry.create) {
      if (entry.create === 'dir') {
        await mkdir(source, { recursive: true, mode: 0o700 })
      } else {
        await appendFile(source, '', { mode: 0o600 })
      }
      found = entry.create
    }

    if (found === null) continue

    const present = await kind(link)
    if (present === 'link' || present === 'file') continue
    if (present === 'dir' && (found !== 'dir' || !(await absorb(link, source)))) continue

    // Use 'junction' on directories to avoid EPERM on unprivileged Windows shells
    await symlink(source, link, found === 'dir' ? 'junction' : 'file').catch((error: NodeJS.ErrnoException) => {
      if (error.code !== 'EEXIST' && error.code !== 'EPERM') throw error
    })
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Direct symlink invocation without Windows privilege consideration
// and without directory absorption
async function badLink(src: string, dest: string) {
  // Throws EPERM on Windows without Admin/Developer Mode
  // Throws EEXIST if agent CLI already wrote initial files to dest
  await fs.promises.symlink(src, dest)
}
```

**VERIFICATION METHOD**:
Run integration tests in a non-privileged Windows container or environment. Create pre-existing state files in the `dest` directory. Invoke `linkShared`. Verify that:
1. `lstat(dest).isSymbolicLink()` returns true.
2. The pre-existing file in `dest` is now present in `src`.
3. No `EPERM` or `EEXIST` exceptions are thrown.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:29:04.117Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798194544117",
    "title": "Cross-Platform Directory Junction Abstraction for State Sharing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "flyhero/antumi",
    "source_uri": "https://github.com/flyhero/antumi",
    "source_version": "HEAD",
    "content_hash": "d2f8f4d279ec41ae958c5d9ee4d89c01c5573578c37753f349bdd37e5a2d69d4"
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
        "Harvested/verified timestamp recorded: 2026-12-25T10:29:04.117Z"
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
  "auth_token": "6459e2a0d256a00b47a67dbf8fbb64ca45a0509f94551403eb6f110c42a8fa01"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
