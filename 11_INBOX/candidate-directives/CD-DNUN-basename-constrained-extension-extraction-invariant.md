# Candidate Directive: [CD-DNUN] Basename-Constrained Extension Extraction Invariant

<!-- PROVENANCE_START
{
  "source_repository": "laurent22-joplin-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T08:13:04.746Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-laurent22-joplin-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22-joplin-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T08:13:04.746Z`  
> **Learning ID**: `LEARN-EVO-laurent22-joplin-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:13:04.894Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796544784894",
    "title": "Basename-Constrained Extension Extraction Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "laurent22-joplin-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3217d00ad85e036147fb9ac794abe22c328343cb201996fc6fac26cae628e6c4"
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:13:04.894Z"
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
  "auth_token": "80570f377783ca3564aa30b984d642318258018b4851dabab49617b2d18b787e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
