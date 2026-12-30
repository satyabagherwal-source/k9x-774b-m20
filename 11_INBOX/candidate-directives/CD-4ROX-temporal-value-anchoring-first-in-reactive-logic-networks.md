# Candidate Directive: [CD-4ROX] Temporal Value Anchoring (`@first`) in Reactive Logic Networks

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "68ec5dcf",
  "license": "Apache-2.0",
  "timestamp": "2026-12-30T08:46:15.345Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `68ec5dcf`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-30T08:46:15.345Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
In reactive, declarative, or forward-chaining state networks, any rule that classifies an entity's dynamic structural type (`kind`) based on properties mutated during subsequent state expansion MUST read those properties via immutable birth-state snapshots (genesis values / `@first`). The engine MUST NOT evaluate structural classifications over mutable live properties if the rule itself initiates state transitions that mutate those same properties.

**WHY**:
Evaluating classification conditions over mutable live properties triggers fatal oscillation loops or invalid de-classification. For example, if rule $R_1$ assigns `kind is l9100` when `volume < width * height`, and rule $R_2$ expands `width`, `height`, and `volume` to canvas capacity upon achieving `kind == l9100`, reading live values causes $R_1$ to fail on the subsequent iteration: `volume == width * height`. The object drops its `kind`, causing $R_2$ to deactivate, collapsing the object back to initial dimensions, which immediately re-triggers $R_1$.

**WHEN TO APPLY**:
- Declarative rule-based engines and logic systems.
- Reactive UI state graphs where derived states dictate entity layout or lifecycle.
- Symbolic world modeling engines in neuro-symbolic AI.

**VERIFIED IMPLEMENTATION PATTERN**:
```nuc
// Production-grade pattern from arc/dataset/dataset.05269061.json and arc/README.md
class Object(x: int, y: int, width: int, height: int, orientation: int, volume: int):
    this.x is x
    this.y is y
    this.width is width
    this.height is height
    this.orientation is orientation
    this.volume is volume

// Temporal genesis anchor (@first) breaks reactive feedback loop
$Object.kind is l9100 if $Object.volume@first < $Object.width@first * $Object.height@first else unknown

if $Object.kind is not l9100 or Object.length > 1:
    throw 'Pattern {{$Object.id}} must be the only object on its canvas and leave cells of its box empty'

if $Object.kind is l9100:
    $Object.stripe_period is 3
    $Object.x is 0
    $Object.y is 0
    $Object.width is canvas_width
    $Object.height is canvas_height
    $Object.volume is $Object.width * $Object.height
```

**NEGATIVE CONSTRAINT**:
```nuc
// ANTI-PATTERN: Reading mutable live properties creates oscillating de-classification
$Object.kind is l9100 if $Object.volume < $Object.width * $Object.height else unknown
// Failure mode: Once volume expands to full width * height, kind becomes 'unknown', 
// causing width/height to drop, triggering a cyclic dependency cascade.
```

**VERIFICATION METHOD**:
Assert via symbolic dependency graph cycle detector that classification edges terminating at `$Object.kind` contain incoming edges from `@first` snapshots rather than mutable dynamic slots:
```rust
#[test]
fn verify_classification_uses_immutable_anchor() {
    let mut runtime = NucleoidRuntime::new();
    runtime.load_declarations(r#"
        $Object.kind is l9100 if $Object.volume@first < $Object.width@first * $Object.height@first else unknown
    "#).expect("Parsing failed");
    
    let dependencies = runtime.get_dependencies("$Object.kind");
    assert!(dependencies.iter().all(|dep| dep.is_temporal_anchor()),
        "Violation: Classification rule depends on mutable runtime state instead of @first"
    );
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T08:46:15.344Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798620375344",
    "title": "Temporal Value Anchoring (`@first`) in Reactive Logic Networks",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "b4558686a993dfb40d61a87ea2e00d99a2892708fef87705edccb1ccb9f2ce61"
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
        "Harvested/verified timestamp recorded: 2026-12-30T08:46:15.344Z"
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
  "auth_token": "3a1b47502abcbe5d13ea51057944a5716612da0c728948ebe3e4730581365c82"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
