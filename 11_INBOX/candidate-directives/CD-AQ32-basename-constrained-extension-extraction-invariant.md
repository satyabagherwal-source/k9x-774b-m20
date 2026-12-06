# Candidate Directive: [CD-AQ32] Basename-Constrained Extension Extraction Invariant

<!-- PROVENANCE_START
{
  "source_repository": "laurent22/joplin",
  "source_url": "https://github.com/laurent22/joplin",
  "source_version": "f7a86f2f",
  "license": "NOASSERTION",
  "timestamp": "2026-12-06T08:10:47.822Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-laurent22-joplin",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22/joplin](https://github.com/laurent22/joplin) (Revision: `f7a86f2f`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-06T08:10:47.822Z`  
> **Learning ID**: `learn-github-laurent22-joplin`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence (LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path)
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
File extension parsing utilities MUST isolate the final path segment (`basename`) and strip search parameters or hash fragments BEFORE evaluating period (`.`) delimiter positions. They MUST NOT search backwards on full paths or unparsed URLs.

**WHY**:
Parent directory structures or URL hostnames frequently contain period characters (e.g., `/var/releases/v1.0.0/archive` or `https://sub.domain.com/notes`). Calling `path.lastIndexOf('.')` or `path.split('.').pop()` across the entire path causes parent directory dot segments to be erroneously returned as the file extension (e.g., returning `0/archive` instead of empty string). This leads to corrupted cache lookups, faulty MIME-type detections, and silent file format corruption when saving attachments.

**WHEN TO APPLY**:
Apply in all filesystem abstraction layers, URI resolution engines, resource downloaders, and file attachment handling routines.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
/**
 * Safely extracts the extension from a file path or URL string.
 * Ensures dots in directory paths, hostnames, query strings, or hashes do not pollute the result.
 */
export function safeFileExtension(inputPath: string): string {
  if (!inputPath || typeof inputPath !== 'string') return '';

  // 1. Strip protocol, queries, and hash fragments if present
  const sanitized = inputPath.split('#')[0].split('?')[0];

  // 2. Normalize path separators and isolate the final segment (basename)
  const lastSlashIndex = Math.max(
    sanitized.lastIndexOf('/'),
    sanitized.lastIndexOf('\\')
  );
  const baseName = lastSlashIndex !== -1 ? sanitized.slice(lastSlashIndex + 1) : sanitized;

  // 3. Reject dotfiles without extensions (e.g., ".gitignore", ".env")
  const dotIndex = baseName.lastIndexOf('.');
  if (dotIndex <= 0 || dotIndex === baseName.length - 1) {
    return '';
  }

  return baseName.slice(dotIndex + 1).toLowerCase();
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Scans whole path string; fails if directories contain periods
function unsafeFileExtension(fullPath: string): string {
  const parts = fullPath.split('.');
  return parts.length > 1 ? parts.pop()! : ''; // FAILS on "/my.dir/file_without_ext" -> returns "dir/file_without_ext"
}
```

**VERIFICATION METHOD**:
Parameterized test suite asserting boundary conditions across POSIX, Windows, and URI strings:
```typescript
test.each([
  ['/var/releases/v1.0.0/payload', ''],
  ['C:\\Users\\john.doe\\Documents\\report.pdf', 'pdf'],
  ['https://api.v2.domain.org/download/item.tar.gz', 'gz'],
  ['.env', ''],
  ['/home/user/.config/settings.json', 'json'],
  ['/path/to/folder.with.dots/', ''],
])('safeFileExtension("%s") should return "%s"', (path, expected) => {
  expect(safeFileExtension(path)).toBe(expected);
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:10:47.820Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence (LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path)",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.62,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 62%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=WARN, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796544647820",
    "title": "Basename-Constrained Extension Extraction Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "laurent22/joplin",
    "source_uri": "https://github.com/laurent22/joplin",
    "source_version": "HEAD",
    "content_hash": "976240c5137c3c9607ec72ee326a2b3d304be40642f2398c1a16d64fb361b95f"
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
      "status": "WARN",
      "score": 0.5,
      "is_generic_pattern": false,
      "has_local_paths": true,
      "findings": [
        "LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path"
      ],
      "details": [
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:10:47.820Z"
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
    "Repository-specific scope; not generalized for universal construction",
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "c73124be896d344f2027b9694b3185d32f3a01dd7b55f4139a4ac78e30250065"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
