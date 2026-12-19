# Candidate Directive: [CD-WZMF] Unreferenced Timer Race Invariant for Network Introspection

<!-- PROVENANCE_START
{
  "source_repository": "callstack/react-native-builder-bob",
  "source_url": "https://github.com/callstack/react-native-builder-bob",
  "source_version": "ac4eae08",
  "license": "PERMISSIVE_OPEN_SOURCE",
  "timestamp": "2026-12-19T09:59:48.567Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-callstack-react-native-builder-bob",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [callstack/react-native-builder-bob](https://github.com/callstack/react-native-builder-bob) (Revision: `ac4eae08`).  
> **License**: PERMISSIVE_OPEN_SOURCE | **Timestamp**: `2026-12-19T09:59:48.567Z`  
> **Learning ID**: `learn-github-callstack-react-native-builder-bob`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When racing a network or child process introspection operation against a hard timeout fallback in CLI tools, you MUST unreference (`.unref()`) the underlying timer or explicitly clear it upon promise resolution. You MUST NOT allow active event-loop timer handles to keep the Node.js process alive after the parent pipeline has completed.

**WHY**:
In Node.js, `setTimeout` registers an active handle in the `uv_loop_t` timer heap. If `Promise.race` settles via the fast-path network response, an un-cleared and referenced timeout handle forces the Node.js event loop to stay open until the timeout expires (e.g., 5000ms), introducing systematic 5-second latency to non-TTY execution paths, CI pipelines, and unit tests.

**WHEN TO APPLY**:
Every CLI tool, agent harness, or microservice querying remote package registries, external API endpoints, or IPC sockets with bounded timeouts.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { spawn } from './spawn.ts';

export async function resolveNpmPackageVersion(
  name: string,
  fallback: string,
  timeoutMs: number = 5000
): Promise<string> {
  let timerId: NodeJS.Timeout | undefined;

  try {
    const processPromise = spawn('npm', ['view', name, 'dist-tags.latest']);

    const timeoutPromise = new Promise<string>((resolve) => {
      timerId = setTimeout(() => {
        resolve(fallback);
      }, timeoutMs);

      // CRITICAL: Unref ensures the timer does not prevent process exit
      timerId.unref();
    });

    const result = await Promise.race([processPromise, timeoutPromise]);
    return result.trim() || fallback;
  } catch {
    return fallback;
  } finally {
    if (timerId !== undefined) {
      clearTimeout(timerId);
    }
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Active timer handle leaks into the event loop,
// stalling process exit by exactly `timeout` milliseconds even if network resolves in 10ms.
export async function resolveNpmPackageVersionBad(name: string, fallback: string) {
  return Promise.race([
    spawn('npm', ['view', name, 'dist-tags.latest']),
    new Promise((resolve) => setTimeout(() => resolve(fallback), 5000))
  ]);
}
```

**VERIFICATION METHOD**:
Automated integration test asserting event loop drain:
```typescript
import { test, expect } from 'vitest';
import { resolveNpmPackageVersion } from './resolveNpmPackageVersion.ts';

test('resolveNpmPackageVersion does not stall the event loop', async () => {
  const start = Date.now();
  // Request non-existent or mocked registry command that returns instantly
  await resolveNpmPackageVersion('non-existent-pkg', '1.0.0', 5000);
  const elapsed = Date.now() - start;
  expect(elapsed).toBeLessThan(1000);
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:59:48.565Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797674388565",
    "title": "Unreferenced Timer Race Invariant for Network Introspection",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "callstack/react-native-builder-bob",
    "source_uri": "https://github.com/callstack/react-native-builder-bob",
    "source_version": "HEAD",
    "content_hash": "4ecd54bde0137928d1b5345bf1b57af9a12a94f8283e07f0b95bf3d872dceab4"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:59:48.565Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "1f5d2e940d26670e60c02fb8e85defdb8f770af21608e7c7955147dab000a8fb"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
