# Candidate Directive: [CD-KEJU] Dual-Phase Probe Isolation for Dynamic Symbol Trees

<!-- PROVENANCE_START
{
  "source_repository": "rollup-rollup-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T21:51:10.284Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rollup-rollup-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rollup-rollup-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T21:51:10.284Z`  
> **Learning ID**: `LEARN-EVO-rollup-rollup-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When resolving symbolic dependencies across dynamic or external namespaces with unconstrained export sets (e.g., `export * from 'external'`), resolution algorithms MUST separate non-mutating *Probing* from mutating *Binding/Inclusion*. A probe MUST NOT mark variables as referenced, MUST NOT populate importer dependency graphs, and MUST NOT suppress subsequent static link warnings.

**WHY**:
Eagerly binding during namespace traversal causes unreferenced external imports to be marked as used (`referenced = true`), suppressing essential `UNUSED_EXTERNAL_IMPORT` diagnostics. Conversely, treating an unknown external wildcard as a statically missing symbol causes compile errors or invalid static imports for names dynamically supplied at runtime.

**WHEN TO APPLY**:
Static analyzers, AST tree-shakers, module bundlers, and type-checkers resolving re-export chains containing opaque boundaries (externals, dynamic DLLs, runtime globals).

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified pattern from src/ExternalModule.ts and src/Module.ts
export class ExternalModule {
  getVariableForExportName(
    name: string,
    { importChain, probe = false }: { importChain: string[]; probe?: boolean }
  ): [variable: ExternalVariable] {
    const declaration = this.declarations.get(name);
    if (!probe) {
      for (const module of importChain) {
        getOrCreate(this.importersByExportedName, name, getNewSet).add(module);
      }
      if (declaration) {
        declaration.probed = false;
        return [declaration];
      }
    } else if (declaration) {
      return [declaration];
    }
    const externalVariable = new ExternalVariable(this, name);
    externalVariable.probed = probe;
    this.declarations.set(name, externalVariable);
    this.exportedVariables.set(externalVariable, name);
    return [externalVariable];
  }

  warnUnusedImports(): void {
    const unused = [...this.declarations]
      .filter(
        ([name, declaration]) =>
          name !== '*' &&
          !declaration.included &&
          !declaration.probed && // Probed-only variables are excluded from hiding warnings
          !this.reexported &&
          !declaration.referenced
      )
      .map(([name]) => name);
    // Emit UNUSED_EXTERNAL_IMPORT warnings...
  }

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T21:51:10.505Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797371470505",
    "title": "Dual-Phase Probe Isolation for Dynamic Symbol Trees",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rollup-rollup-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8bb744daf40dc0d255215e709d248065f1368ce1768a3319b164d2b9bbb12959"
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
        "Harvested/verified timestamp recorded: 2026-12-15T21:51:10.505Z"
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
  "auth_token": "6422808d46b8b998ca9e51d09ff4c4bf07ee9e6e1918e88e7b3bfcb41a6cfee2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
