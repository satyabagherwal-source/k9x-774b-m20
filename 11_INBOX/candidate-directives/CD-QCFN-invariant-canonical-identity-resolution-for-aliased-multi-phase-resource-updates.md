# Candidate Directive: [CD-QCFN] Invariant Canonical Identity Resolution for Aliased Multi-Phase Resource Updates

<!-- PROVENANCE_START
{
  "source_repository": "pulumi-pulumi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T08:41:56.979Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pulumi-pulumi-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pulumi-pulumi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T08:41:56.979Z`  
> **Learning ID**: `LEARN-EVO-pulumi-pulumi-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain J

## Original Learning Payload (100% Preserved)
**RULE**:
When an entity's immutable identity key (URN) is subject to mutation through aliases, reparenting, or renaming across execution phases (Preview $\to$ Plan Generation $\to$ Plan Enforcement $\to$ Execution), lookups into operational enforcement tables MUST resolve both current and target identifiers through the canonical alias lookup table. Enforcing components MUST NOT query raw, un-aliased runtime keys against alias-keyed state stores.

**WHY**:
In targeted execution modes, untargeted resources retain their legacy identifiers in the state store while the program registers them under updated names or parent URNs. The plan generator records required validation operations under the new aliased program URNs. If enforcement checks look up operations using the legacy runtime URN, the lookup misses. The validator assumes an unpermitted step occurred or a planned step was left unconsumed, causing the transaction to fail under `--strict` enforcement.

**WHEN TO APPLY**:
Apply to any distributed declarative system, ORM, IaC engine, or schema migration pipeline where domain objects undergo identity renaming, hierarchical reparenting, or aliasing while maintaining state lineage across planning and execution boundaries.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Step generator / plan validator invariant pattern
type StepGenerator struct {
    aliased    map[resource.URN]resource.URN // Maps OldURN -> ProgramURN
    deployment *Deployment
}

func (sg *StepGenerator) ValidateStep(s Step) error {
    // Invariant: Resolve the canonical URN for both generation and enforcement
    urn, isAliased := sg.aliased[s.URN()]
    if !isAliased {
        urn = s.URN()
    }

    // Enforcement: Check against pre-computed plan using resolved URN
    if sg.deployment.plan != nil {
        if resourcePlan, ok := sg.deployment.plan.ResourcePlans[urn]; ok {
            if len(resourcePlan.Ops) == 0 {
                return fmt.Errorf("%v is not allowed by the plan: no more steps were expected for %s", s.Op(), urn)
            }
            if resourcePlan.Ops[0] != s.Op() {
                return fmt.Errorf("%v is not allowed by the plan: expected %v for %s", s.Op(), resourcePlan.Ops[0], urn)
            }
            // Consume planned step
            resourcePlan.Ops = resourcePlan.Ops[1:]
        }
    }

    // Generation: Record operation into new plan using identical resolved URN
    if sg.deployment.opts.GeneratePlan {
        if resourcePlan, ok := sg.deployment.newPlans.Get(urn); ok {
            resourcePlan.Ops = append(resourcePlan.Ops, s.Op())
        }
    }
    return nil
}
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:41:57.105Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796805717105",
    "title": "Invariant Canonical Identity Resolution for Aliased Multi-Phase Resource Updates",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pulumi-pulumi-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ae296bf1023faf386bddac8e5b96fa51b6eda3813d45d74fcc0364a901d95916"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:41:57.106Z"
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
  "auth_token": "443d05febb8abd49ffa378b7c040a321250c5d81d52aaf58dab708318f4d5dc2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
