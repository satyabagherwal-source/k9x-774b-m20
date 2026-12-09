# Candidate Directive: [CD-LGAY] Invariant Canonical Identity Resolution for Aliased Multi-Phase Resource Updates

<!-- PROVENANCE_START
{
  "source_repository": "pulumi/pulumi",
  "source_url": "https://github.com/pulumi/pulumi",
  "source_version": "357c0573",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T08:38:08.842Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-pulumi-pulumi",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pulumi/pulumi](https://github.com/pulumi/pulumi) (Revision: `357c0573`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T08:38:08.842Z`  
> **Learning ID**: `learn-github-pulumi-pulumi`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```go
// ANTI-PATTERN: Asymmetric lookup keys between generation and enforcement
func (sg *StepGenerator) ValidateStepFlawed(s Step) error {
    // CRITICAL BUG: Lookups use s.URN() directly during enforcement...
    if sg.deployment.plan != nil {
        if resourcePlan, ok := sg.deployment.plan.ResourcePlans[s.URN()]; ok {
            // Fails for untargeted reparented resources!
        }
    }

    // ...but resolve aliases only during generation!
    if sg.deployment.opts.GeneratePlan {
        urn, isAliased := sg.aliased[s.URN()]
        if !isAliased {
            urn = s.URN()
        }
        if resourcePlan, ok := sg.deployment.newPlans.Get(urn); ok {
            resourcePlan.Ops = append(resourcePlan.Ops, s.Op())
        }
    }
    return nil
}
```

**VERIFICATION METHOD**:
Enforce dual execution testing:
1. Initialize resource $R$ with URN $U_1$.
2. Run targeted preview/plan with reparenting alias $U_2 \leftarrow U_1$, targeting an adjacent resource $R_2$.
3. Run `Update` with `--strict --plan <plan_file>`. Assert that untargeted resource $R$ completes with `OpSame` without triggering `unconsumed step` or `unexpected step` errors.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:38:08.840Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796805488840",
    "title": "Invariant Canonical Identity Resolution for Aliased Multi-Phase Resource Updates",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pulumi/pulumi",
    "source_uri": "https://github.com/pulumi/pulumi",
    "source_version": "HEAD",
    "content_hash": "6438aded20c96ccc6e47d0618c0f1f8b42251b532a9506e829ec69d9e2b4bc7f"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:38:08.840Z"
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
  "auth_token": "3ad11f8c3b7b74d238f1b2a42ea2e6f47d993ce5565800b4ed93eca53bcd1bf9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
