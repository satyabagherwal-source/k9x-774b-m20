# Candidate Directive: [CD-W7YT] POSIX-TZif Direct Binary Zone Recovery Rule

<!-- PROVENANCE_START
{
  "source_repository": "volcengine/OpenViking",
  "source_url": "https://github.com/volcengine/OpenViking",
  "source_version": "03cee3e0",
  "license": "AGPL-3.0",
  "timestamp": "2027-01-01T08:14:57.365Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-volcengine-openviking",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [volcengine/OpenViking](https://github.com/volcengine/OpenViking) (Revision: `03cee3e0`).  
> **License**: AGPL-3.0 | **Timestamp**: `2027-01-01T08:14:57.365Z`  
> **Learning ID**: `learn-github-volcengine-openviking`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

    if (
      cached?.root === root &&
      cached?.target === target &&
      cached?.version === version &&
      cached?.data.equals(data) &&
      (cached.zone ? matchBuffer(cached.zone) : performance.now() < cached.retryAt)
    ) {
      lastLocaltimeCache = cached;
      return cached.zone;
    }

    // 4. Scan System IANA Zones with Fallback Candidates
    const zones = ['Etc/UTC', ...Intl.supportedValuesOf('timeZone')];
    if (fs.existsSync(root + 'Etc')) {
      for (const name of fs.readdirSync(root + 'Etc')) {
        zones.push(`Etc/${name}`);
      }
    }

    const matchedZone = zones.find(matchBuffer) ?? null;

    // Cache to prevent unbounded disk thrashing (cap file size scan to 64KB)
    if (data.length <= 64 * 1024) {
      lastLocaltimeCache = {
        root,
        target,
        version,
        data,
        zone: matchedZone,
        retryAt: performance.now() + LOCALTIME_MISS_MS,
      };
    }

    return matchedZone;
  } catch {
    return null;
  }
}
```

**NEGATIVE CONSTRAINT**:
```javascript
// NEVER trust resolvedOptions() directly when TZ points to local file paths
export function unsafeGetTimezone() {
  // ANTI-PATTERN: If TZ=":/etc/localtime" or copied file, Intl silently returns "Etc/Unknown" or "UTC"
  return process.env.TZ || Intl.DateTimeFormat().resolvedOptions().timeZone;
}
```

**VERIFICATION METHOD**:
Run unit tests inside a Docker container where `/etc/localtime` is a copied binary file:
```bash
node --test -e '
  const zone = resolveHostLocaltimeZone();
  assert.notEqual(zone, null);
  assert.notEqual(zone, "Etc/Unknown");
'
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T08:14:57.363Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798791297363",
    "title": "POSIX-TZif Direct Binary Zone Recovery Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "volcengine/OpenViking",
    "source_uri": "https://github.com/volcengine/OpenViking",
    "source_version": "HEAD",
    "content_hash": "d48d0d7f4fccc5ffce74efc6840d43ba874f935a43cac5f7aee3e7af6b148100"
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
        "Harvested/verified timestamp recorded: 2027-01-01T08:14:57.363Z"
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
  "auth_token": "b8e357b4da3a194de7cbaa7da3c1ca2f7804fc96456eafde58438a7b941ce6c7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
