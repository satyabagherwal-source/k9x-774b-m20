# Candidate Directive: [CD-01D2] dapp-request): skip simulation on chains where the backend can't simulate

<!-- PROVENANCE_START
{
  "source_repository": "rainbow-me-rainbow-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T05:45:51.402Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rainbow-me-rainbow-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rainbow-me-rainbow-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T05:45:51.402Z`  
> **Learning ID**: `LEARN-EVO-rainbow-me-rainbow-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/features/dapp-request/components/RequestSimulationCard.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rainbow-me/rainbow. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `afe1a970`: dapp-request): skip simulation on chains where the backend can't simulate. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/features/dapp-request/components/RequestSimulationCard.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
export type SimulationUnavailableReason = 'personalSign' | 'unsupportedChain' | 'failed';

const UNAVAILABLE_MESSAGE_KEY = {
  personalSign: i18n.l.walletconnect.simulation.simulation_card.messages.unavailable_personal_sign,
  unsupportedChain: i18n.l.walletconnect.simulation.simulation_card.messages.tx_api_error,
  failed: i18n.l.walletconnect.simulation.simulation_card.messages.tx_api_error,
} satisfies Record<SimulationUnavailableReason, string>;

  simulationUnavailableReason: SimulationUnavailableReason | undefined;
  simulationUnavailableReason,
    () => ({ isLoading, isPersonalSignRequest: simulationUnavailableReason === 'personalSign' }),
    [isLoading, simulationUnavailableReason]
    if (noChanges || simulationUnavailableReason) {
  }, [isBalanceEnough, isLoading, noChanges, simulationError, simulationScanResult, simulationUnavailableReason]);
    if (simulationUnavailableReason) {
  }, [isLoading, isBalanceEnough, simulationUnavailableReason, simulationScanResult, noChanges, simulationError, nativeAsset.symbol]);
    if (isLoading || simulationUnavailableReason === 'personalSign') {
      isBalanceEnough === false || (!isEmpty(simulation) && !noChanges) || !!simulation
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
  txSimulationApiError: unknown;
  isPersonalSignRequest: boolean;
  txSimulationApiError,
  isPersonalSignRequest,
    () => ({ isLoading, isPersonalSignRequest }),
    [isLoading, isPersonalSignRequest]
    if (noChanges || isPersonalSignRequest || txSimulationApiError) {
  }, [isBalanceEnough, isLoading, noChanges, simulationError, simulationScanResult, isPersonalSignRequest, txSimulationApiError]);
    if (txSimulationApiError || isPersonalSignRequest) {
  }, [
    isLoading,
    isBalanceEnough,
    txSimulationApiError,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-08T05:45:51.585Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796708751584",
    "title": "dapp-request): skip simulation on chains where the backend can't simulate",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rainbow-me-rainbow-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5ba304729f404aa8379cfe13d6cc9892e00421b31b7b4f5454cdc7f0db69c5ff"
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
        "Harvested/verified timestamp recorded: 2026-12-08T05:45:51.585Z"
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
  "auth_token": "110c21680344c55c232255cbca2f393a93aadda7a0e14dbf8ac9d388f130ff37"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
