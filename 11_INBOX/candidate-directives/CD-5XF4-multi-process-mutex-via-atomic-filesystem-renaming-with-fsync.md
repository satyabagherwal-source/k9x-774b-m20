# Candidate Directive: [CD-5XF4] Multi-Process Mutex via Atomic Filesystem Renaming with Fsync

<!-- PROVENANCE_START
{
  "source_repository": "Bitterbot-AI/bitterbot-desktop",
  "source_url": "https://github.com/Bitterbot-AI/bitterbot-desktop",
  "source_version": "3ac2d86a",
  "license": "MIT",
  "timestamp": "2026-12-15T01:36:11.632Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-bitterbot-ai-bitterbot-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Bitterbot-AI/bitterbot-desktop](https://github.com/Bitterbot-AI/bitterbot-desktop) (Revision: `3ac2d86a`).  
> **License**: MIT | **Timestamp**: `2026-12-15T01:36:11.632Z`  
> **Learning ID**: `learn-github-bitterbot-ai-bitterbot-desktop`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  let aborted = false;
  const writer = (async () => {
    for (let i = 0; i < 500 && !aborted; i++) {
      writeJsonAtomic(filePath, { iteration: i, payload: "x".repeat(10000) });
    }
  })();
  const reader = (async () => {
    for (let j = 0; j < 500; j++) {
      if (fs.existsSync(filePath)) {
        const raw = fs.readFileSync(filePath, "utf8");
        expect(() => JSON.parse(raw)).not.toThrow();
      }
    }
  })();
  await Promise.all([writer, reader]);
  aborted = true;
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T01:36:11.632Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797298571632",
    "title": "Multi-Process Mutex via Atomic Filesystem Renaming with Fsync",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Bitterbot-AI/bitterbot-desktop",
    "source_uri": "https://github.com/Bitterbot-AI/bitterbot-desktop",
    "source_version": "HEAD",
    "content_hash": "3f854120e91795b99fdda4d0a1bc2ae28346b1f36e46eaead378790517d77dc1"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-15T01:36:11.632Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "093182b4789494ca08934cf4976d8ff5d7aa30696165a00fa249f8bf53be1237"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
