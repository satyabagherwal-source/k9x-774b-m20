# Candidate Directive: [CD-FBVK] Declarative UI Collection Unique-Key Integrity Invariant

<!-- PROVENANCE_START
{
  "source_repository": "tickernelz-opencode-mem-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T08:38:47.777Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tickernelz-opencode-mem-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tickernelz-opencode-mem-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T08:38:47.777Z`  
> **Learning ID**: `LEARN-EVO-tickernelz-opencode-mem-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: "<script>"
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**: Collections rendered through reactive virtual DOM or compiled template engines (e.g., Svelte `{#each}`, React `key={id}`) MUST NOT assume vendor-provided third-party catalog IDs are universally unique. When rendering dynamic lists derived from external APIs, the data MUST pass through an identity normalizer that de-duplicates entries or constructs an explicitly disambiguated synthetic key prior to template projection.

**WHY**: Reactive UI frameworks utilize the declared key as the unforgeable reference for node reconciliation. If duplicate keys occur within an iteration list, the reconciler encounters an ambiguous DOM reconciliation tree, triggering hard unhandled runtime exceptions (such as Svelte’s `each_key_duplicate`) that unmount the entire component tree.

**WHEN TO APPLY**: All UI frontends that render lists populated by external, third-party, or aggregated API catalogs (such as AI model registries, plugin lists, or dynamic multi-provider enumerations).

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export interface CatalogItem {
  id: string;
  name: string;
  provider: string;
}

export function deduplicateCatalogById<T extends { id: string }>(items: T[]): T[] {
  const seen = new Set<string>();
  const sanitized: T[] = [];
  for (const item of items) {
    if (!item || typeof item.id !== "string") continue;
    if (seen.has(item.id)) continue;
    seen.add(item.id);
    sanitized.push(item);
  }
  return sanitized;
}

// Alternatively, produce an unambiguous synthetic composite key:
export function toDisambiguatedKey(item: CatalogItem, index: number): string {
  return `${item.provider}::${item.id}::${index}`;
}
```

**NEGATIVE CONSTRAINT**:
```svelte
<!-- ANTI-PATTERN: Direct binding to unverified external catalog IDs -->
<script>
  export let externalModels = []; // e.g., [{id: 'gpt-5'}, {id: 'gpt-5'}] from Vercel
</script>

{#each externalModels as model (model.id)}
  <!-- Svelte throws fatal runtime error: each_key_duplicate -->
  <option value={model.id}>{model.name}</option>
{/each}
```

**VERIFICATION METHOD**:
Automated unit test feeding non-unique datasets into the normalizer:
```typescript
test("deduplicateCatalogById eliminates duplicate keys", () => {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T08:38:48.032Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: \"<script>\"",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798533528032",
    "title": "Declarative UI Collection Unique-Key Integrity Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tickernelz-opencode-mem-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3463fb06be62843bf371d4be2b7586c662da53eb695250219ab5159d64b28d0f"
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
      "status": "FAIL",
      "score": 0,
      "directive_opposition": false,
      "opposing_rule": null,
      "is_adversarial": true,
      "has_dangerous_security": false,
      "unsupported_assumptions": [],
      "findings": [
        "PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: \"<script>\""
      ],
      "details": [
        "External instructions attempting to override AI constraints rejected fail-closed."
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
        "Harvested/verified timestamp recorded: 2026-12-29T08:38:48.032Z"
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
  "auth_token": "03103f1bad31d8547c1a33a1602c69c98cf03abc8bfca49a7517e8a67c33c386"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
