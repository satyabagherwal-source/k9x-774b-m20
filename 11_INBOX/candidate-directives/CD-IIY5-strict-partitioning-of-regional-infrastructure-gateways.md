# Candidate Directive: [CD-IIY5] Strict Partitioning of Regional Infrastructure Gateways

<!-- PROVENANCE_START
{
  "source_repository": "hf-minimaxai-minimax-h3-image-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T08:16:37.835Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-minimaxai-minimax-h3-image-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-minimaxai-minimax-h3-image-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T08:16:37.835Z`  
> **Learning ID**: `LEARN-EVO-hf-minimaxai-minimax-h3-image-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Client and ingestion adapters interfacing with dual-region API backends (e.g., Global `.io` vs. Domestic `.cn`) MUST dynamically isolate authorization credentials, base URLs, and telemetry pipelines; cross-environment credential fallback or silent URL normalization MUST NOT occur.

**WHY**:
Silently falling back across domestic and international routing endpoints leaks sensitive prompt payloads and generated intellectual property across jurisdictional boundaries, violating data compliance frameworks (e.g., CAC algorithm filing requirements in CN, GDPR/CCPA in Global regions). Furthermore, cross-routing causes 401/403 cascading failures due to token cryptographic key mismatch.

**WHEN TO APPLY**:
Any SDK, automated client, worker pipeline, or deployment script communicating with localized foundation model endpoints (specifically MiniMax Global vs. CN platforms).

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export enum Region {
  GLOBAL = 'GLOBAL',
  CN = 'CN'
}

interface EndpointConfig {
  readonly baseUrl: string;
  readonly authHeader: string;
  readonly maxPayloadBytes: number;
}

const REGION_REGISTRY: Readonly<Record<Region, EndpointConfig>> = Object.freeze({
  [Region.GLOBAL]: Object.freeze({
    baseUrl: 'https://api.minimax.io/v1',
    authHeader: 'Bearer',
    maxPayloadBytes: 25 * 1024 * 1024, // 25 MB
  }),
  [Region.CN]: Object.freeze({
    baseUrl: 'https://api.minimax.cn/v1',
    authHeader: 'Bearer',
    maxPayloadBytes: 20 * 1024 * 1024, // 20 MB
  }),
});

export class MiniMaxGatewayClient {
  private readonly config: EndpointConfig;
  private readonly apiKey: string;

  constructor(region: Region, apiKey: string) {
    if (!apiKey || apiKey.trim().length === 0) {
      throw new Error("API key must be a non-empty, sanitized string.");
    }
    const targetConfig = REGION_REGISTRY[region];
    if (!targetConfig) {
      throw new Error(`Unsupported region provided: ${region}`);
    }
    this.config = targetConfig;
    this.apiKey = apiKey.trim();

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T08:16:37.997Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798704997997",
    "title": "Strict Partitioning of Regional Infrastructure Gateways",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-minimaxai-minimax-h3-image-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b2abe1576190bfdf6c443a9c18ecb2a25c00280cd0546efb69feca0cf6cb8638"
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
        "Harvested/verified timestamp recorded: 2026-12-31T08:16:37.997Z"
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
  "auth_token": "def38e10a4a788d13fd6bc7fc9324d88aafb1c7fb69f3161673b49e9c0cf5ac3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
