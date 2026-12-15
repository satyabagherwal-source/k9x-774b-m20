# Candidate Directive: [CD-6LQH] Multi-Process Mutex via Atomic Filesystem Renaming with Fsync

<!-- PROVENANCE_START
{
  "source_repository": "bitterbot-ai-bitterbot-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T01:36:43.005Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-bitterbot-ai-bitterbot-desktop-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bitterbot-ai-bitterbot-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T01:36:43.005Z`  
> **Learning ID**: `LEARN-EVO-bitterbot-ai-bitterbot-desktop-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When persisting shared JSON state in multi-process or filesystem-backed agent systems, writers MUST write content to an isolated temporary file with a unique suffix on the SAME physical filesystem, flush and `fsync` the file descriptor, and execute an atomic rename (`renameSync` or `replace()`). Writers MUST NOT serialize directly to the target file path.

**WHY**:
Direct `fs.writeFileSync` or `open("w")` truncates the target file to 0 bytes before writing. If the process is terminated (OOM, SIGKILL, SIGTERM, power interruption), or if a concurrent child process reads the state at that microsecond, the JSON parser encounters an empty or half-written file, throwing `SyntaxError: Unexpected end of JSON input` and permanently corrupting agent state.

**WHEN TO APPLY**:
Every agent state file (scorecards, game history, active sessions, and local configuration).

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import fs from "node:fs";
import path from "node:path";
import crypto from "node:crypto";

export function writeJsonAtomic<T>(filepath: string, data: T): void {
  const dir = path.dirname(filepath);
  fs.mkdirSync(dir, { recursive: true });
  
  const tmpPath = path.join(dir, `.${path.basename(filepath)}.${crypto.randomUUID()}.tmp`);
  const content = JSON.stringify(data, null, 2);
  
  const fd = fs.openSync(tmpPath, "w", 0o600);
  try {
    fs.writeFileSync(fd, content, "utf8");
    fs.fsyncSync(fd);
  } finally {
    fs.closeSync(fd);
  }
  
  // Atomic POSIX rename within the same filesystem
  fs.renameSync(tmpPath, filepath);
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Direct synchronous or streamed write
export function writeJsonUnsafe(filepath: string, data: unknown): void {
  // Truncates file immediately to 0 bytes. Concurrent readers crash instantly!
  fs.writeFileSync(filepath, JSON.stringify(data, null, 2), "utf8");
}
```

**VERIFICATION METHOD**:
Property test asserting that concurrent readers never observe truncated or unparseable JSON during high-frequency writes:
```typescript
it("guarantees atomic reads during concurrent write pressure", async () => {
  const filePath = path.join(TMP_DIR, "state.json");

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T01:36:43.145Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797298603145",
    "title": "Multi-Process Mutex via Atomic Filesystem Renaming with Fsync",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bitterbot-ai-bitterbot-desktop-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "90205ca150cde75609d47088847e9a2edcc79d84192c52adadfa2c5f8c1ef628"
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
        "Harvested/verified timestamp recorded: 2026-12-15T01:36:43.145Z"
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
  "auth_token": "0bf6256220750e55fbbfb8aa23f0b79fc27eb9524933050f8dfb339c9e3251c5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
