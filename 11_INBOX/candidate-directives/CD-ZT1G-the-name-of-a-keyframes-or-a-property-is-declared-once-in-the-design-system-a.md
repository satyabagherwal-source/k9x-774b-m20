# Candidate Directive: [CD-ZT1G] The name of a @keyframes or a @property is declared once in the design system, a

<!-- PROVENANCE_START
{
  "source_repository": "typicode-kachi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T14:49:39.051Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-typicode-kachi-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [typicode-kachi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T14:49:39.051Z`  
> **Learning ID**: `LEARN-EVO-typicode-kachi-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `DECISIONS.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in typicode/kachi. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `811d3adc`: The name of a @keyframes or a @property is declared once in the design system, and is not the name of a token: it is global to the page, and changed another component without an error. In the rule of a component go @media, @container, @supports and @starting-style, and no other at-rule: @scope styled another element. In React, @content text takes numbers too, {count} late, and an aria-* that is not declared is a type error, on a component and on a part. The README gives the scripts of package.json, with vite build before tsc. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `DECISIONS.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
- **Dans la règle d'un composant, les at-rules sont une liste** : `@media`, `@container`, `@supports`,
  `@starting-style`. Une liste de ce qui est refusé aurait laissé passer `@scope (.card)`, qui style un
  autre élément.
- **Un nom de `@keyframes` ou de `@property` n'est déclaré qu'une fois**, et n'est pas celui d'un token : il est
  global à la page, et le navigateur garde le dernier. Écrit dans la règle, `@keyframes` est ignoré par
  le navigateur : il va à côté.
- Un `aria-*` non déclaré est une erreur de tsc, par un type qui les nomme tous (`UndeclaredAria`) : TypeScript
  accepte sinon tout attribut à tiret, et le `aria-label` d'une vue se perdait sans rien dire.
- `animation: puls` n'est pas comparé aux `@keyframes`, et deux fichiers peuvent déclarer une `@font-face` de la
  même famille.
- Un `data-*` non déclaré (`data-testid`) ou un `aria-*` mal écrit (`aria-labl`) passe tsc et n'est pas écrit
  dans le HTML.
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
- Un attribut à tiret non déclaré, `<Badge aria-label="x">`, passe tsc et n'est pas écrit dans le HTML.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `811d3adc` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T14:49:39.264Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798814979264",
    "title": "The name of a @keyframes or a @property is declared once in the design system, a",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "typicode-kachi-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "810c9088a36b4791542adcfb0de149d6ec178a54112bdab820c6d0e333388fc7"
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
        "Harvested/verified timestamp recorded: 2027-01-01T14:49:39.264Z"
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
  "auth_token": "0f8400b6a12ea43414561d4b4bc81e8aa0892a02bf6d79eade3b641385c1422f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
