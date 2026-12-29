# Candidate Directive: [CD-F3W8] Declarative UI Collection Unique-Key Integrity Invariant

<!-- PROVENANCE_START
{
  "source_repository": "tickernelz/opencode-mem",
  "source_url": "https://github.com/tickernelz/opencode-mem",
  "source_version": "6befa228",
  "license": "MIT",
  "timestamp": "2026-12-29T08:38:37.688Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tickernelz-opencode-mem",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem) (Revision: `6befa228`).  
> **License**: MIT | **Timestamp**: `2026-12-29T08:38:37.688Z`  
> **Learning ID**: `learn-github-tickernelz-opencode-mem`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: "<script>"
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
  const raw = [
    { id: "openai/gpt-5", name: "GPT-5" },
    { id: "openai/gpt-5", name: "GPT-5 Flex" }
  ];
  const deduped = deduplicateCatalogById(raw);
  expect(deduped).toHaveLength(1);
  expect(deduped[0].name).toBe("GPT-5");
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T08:38:37.688Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: \"<script>\"",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798533517688",
    "title": "Declarative UI Collection Unique-Key Integrity Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tickernelz/opencode-mem",
    "source_uri": "https://github.com/tickernelz/opencode-mem",
    "source_version": "HEAD",
    "content_hash": "87551aca7592a3488ec98582f801d524953a8a1ca0faa98813149036b3cce7c0"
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
        "Harvested/verified timestamp recorded: 2026-12-29T08:38:37.688Z"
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
  "auth_token": "dc92de98b296ba99892dbb0faf4ec3c0a876ea0f6bc36d5b03f439476073197b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
