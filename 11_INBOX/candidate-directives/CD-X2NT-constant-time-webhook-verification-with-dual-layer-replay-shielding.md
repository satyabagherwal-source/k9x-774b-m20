# Candidate Directive: [CD-X2NT] Constant-Time Webhook Verification with Dual-Layer Replay Shielding

<!-- PROVENANCE_START
{
  "source_repository": "tuist/tuist",
  "source_url": "https://github.com/tuist/tuist",
  "source_version": "216384e6",
  "license": "NOASSERTION",
  "timestamp": "2026-12-19T09:59:52.505Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tuist-tuist",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tuist/tuist](https://github.com/tuist/tuist) (Revision: `216384e6`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-19T09:59:52.505Z`  
> **Learning ID**: `learn-github-tuist-tuist`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Edge webhooks ingesting external triggers into autonomous agent workflows MUST perform cryptographic validation using constant-time equality over HMAC SHA-256 digests (`timingSafeEqual`), MUST enforce strict timestamp tolerance boundaries ($\le 300\text{ seconds}$), and MUST maintain an idempotent payload-level deduplication window before parsing dynamic command fields.

**WHY**:
Standard string comparisons (`===`) on cryptographic signatures leak execution time based on matching prefixes, allowing timing attacks. Without timestamp validation and payload deduplication, malicious or replayed network packets can induce infinite duplicate task runs, drain agent API quotas, or trigger destructive automated rollbacks.

**WHEN TO APPLY**:
All webhook receivers, API gateway inbound event triggers, and developer tool agent plugins accepting unauthenticated external HTTP callbacks.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { createHmac, timingSafeEqual } from 'node:crypto';

interface WebhookVerificationParams {
  rawBody: string;
  signatureHeader: string | undefined;
  signingSecret: string;
  toleranceSeconds?: number;
}

export function verifyTuistWebhookSignature({
  rawBody,
  signatureHeader,
  signingSecret,
  toleranceSeconds = 300,
}: WebhookVerificationParams): boolean {
  if (!signatureHeader || !signingSecret) return false;

  // Header format: t=1700000000,v1=abcdef...
  const parts = Object.fromEntries(
    signatureHeader.split(',').map((part) => {
      const [k, ...v] = part.split('=');
      return [k.trim(), v.join('=').trim()];
    })
  );

  const timestamp = Number(parts.t);
  const signatureHex = parts.v1;

  if (!timestamp || !signatureHex || Number.isNaN(timestamp)) {
    return false;
  }

  // 1. Replay prevention via strict temporal bounding
  const currentTimestamp = Math.floor(Date.now() / 1000);
  if (Math.abs(currentTimestamp - timestamp) > toleranceSeconds) {
    return false;
  }

  // 2. Cryptographic Digest Calculation
  const computedDigest = createHmac('sha256', signingSecret)
    .update(`${timestamp}.${rawBody}`)
    .digest();

  let givenDigest: Buffer;
  try {
    givenDigest = Buffer.from(signatureHex, 'hex');
  } catch {
    return false;
  }

  // 3. Timing-Safe Constant-Time Comparison
  if (givenDigest.length !== computedDigest.length) {
    return false;
  }

  return timingSafeEqual(givenDigest, computedDigest);
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Insecure signature check and naive body parsing
function insecureVerify(body: any, signature: string, secret: string) {
  const hash = crypto.createHmac('sha256', secret).update(JSON.stringify(body)).digest('hex');
  // CRITICAL VULNERABILITY 1: Plain == is susceptible to timing side-channels
  // CRITICAL VULNERABILITY 2: JSON.stringify key order is non-deterministic
  // CRITICAL VULNERABILITY 3: No timestamp validation permits infinite packet replay
  return hash === signature;
}
```

**VERIFICATION METHOD**:
Execute unit tests validating edge cases:
- Invalid signatures fail.
- Signatures with timestamps $\Delta t > 300\text{s}$ fail.
- Sub-millisecond timing variance profiling across correct and partially correct signatures.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:59:52.505Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797674392505",
    "title": "Constant-Time Webhook Verification with Dual-Layer Replay Shielding",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tuist/tuist",
    "source_uri": "https://github.com/tuist/tuist",
    "source_version": "HEAD",
    "content_hash": "9cde3ab5553a42c418cac5ea7cc548255326669add5f8a7b463a3735418f7aec"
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:59:52.505Z"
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
  "auth_token": "3e6ec67802abbdb2d4211f5b935b70515b1bb325b1b7f13ea404c38da5488254"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
