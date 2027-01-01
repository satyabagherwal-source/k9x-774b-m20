# Candidate Directive: [CD-XV6M] POSIX-TZif Direct Binary Zone Recovery Rule

<!-- PROVENANCE_START
{
  "source_repository": "volcengine-openviking-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T08:16:13.896Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-volcengine-openviking-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine-openviking-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T08:16:13.896Z`  
> **Learning ID**: `LEARN-EVO-volcengine-openviking-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When resolving local system time zones in cross-platform daemons or container runtimes, systems MUST NOT rely exclusively on standard library ICU wrappers (e.g., Node's `Intl.DateTimeFormat().resolvedOptions().timeZone` or Python's `time.tzname`) if the environment variable `TZ` points to `/etc/localtime` or an alias symlink. Systems MUST evaluate `fs.realpathSync` against `/usr/share/zoneinfo`, and on link resolution failure, parse the binary file signature (`TZif`) and compare byte slices against canonical candidate entries in the system zoneinfo database before falling back to fixed UTC offsets.

**WHY**:
Containerized environments (Docker, Kubernetes) and minimal Linux base distributions (Alpine, Debian Slim) frequently mount `/etc/localtime` as a copied regular file rather than a symbolic link. ICU standard library engines cannot determine the canonical IANA zone name from a plain file descriptor and silently fall back to UTC or `Etc/Unknown`. In scheduled daemons, silent fallback results in cron-style schedules executing with severe offsets (e.g., UTC instead of Asia/Shanghai or America/New_York), corrupting task timing.

**WHEN TO APPLY**:
- Daemon services, cron workers, and timer orchestrators running in container environments.
- Applications built on Node.js, Go, or Python where schedule correctness depends on system local time.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Complete POSIX TZif Canonical Zoneinfo Resolver Pattern
import fs from 'node:fs';
import { performance } from 'node:perf_counter';

const LOCALTIME_MISS_MS = 1000;
let lastLocaltimeCache;

export function resolveHostLocaltimeZone() {
  const cached = lastLocaltimeCache;
  lastLocaltimeCache = undefined;

  try {
    const root = fs.realpathSync('/usr/share/zoneinfo') + '/';
    const target = fs.realpathSync('/etc/localtime');

    // 1. Direct Symlink Path Resolution
    if (target.startsWith(root)) {
      return target.slice(root.length);
    }

    // 2. Copied Regular File: Validate TZif Magic Header
    const data = fs.readFileSync('/etc/localtime');
    if (data.toString('ascii', 0, 4) !== 'TZif') {
      return null;
    }

    // 3. Fast Stat Cache Invalidation Check
    const { dev, ino, mtimeMs, ctimeMs } = fs.statSync(root);
    const version = `${dev}:${ino}:${mtimeMs}:${ctimeMs}`;

    const matchBuffer = (zone) => {
      try {
        return data.equals(fs.readFileSync(root + zone));
      } catch {
        return false;
      }
    };

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T08:16:14.107Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798791374107",
    "title": "POSIX-TZif Direct Binary Zone Recovery Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "volcengine-openviking-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ea1078be31f00132b7ca56c2e6e99563a679bb6be7e4c7a972ab6927a4c80677"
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
        "Harvested/verified timestamp recorded: 2027-01-01T08:16:14.108Z"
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
  "auth_token": "b563507ecd801a966e614522e8fc944d2ffe71ed609b72d4d66dc9e9479b3ab1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
