# Candidate Directive: [CD-IAFH] Dual-Phase Probe Isolation for Dynamic Symbol Trees

<!-- PROVENANCE_START
{
  "source_repository": "rollup/rollup",
  "source_url": "https://github.com/rollup/rollup",
  "source_version": "d9deae0e",
  "license": "NOASSERTION",
  "timestamp": "2026-12-15T21:49:31.853Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rollup-rollup",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rollup/rollup](https://github.com/rollup/rollup) (Revision: `d9deae0e`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-15T21:49:31.853Z`  
> **Learning ID**: `learn-github-rollup-rollup`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Side-effecting traversal during speculation
function traceExport(name: string) {
  const variable = externalModule.getVariable(name);
  variable.referenced = true; // BUG: Speculative check eagerly marks external symbol as used!
  importersByExportedName.get(name).add(currentModule);
  return variable;
}
```

**VERIFICATION METHOD**:
Construct a test case with an unused named import from an external dependency that is also targeted by an internal wildcard probe. Assert that the unused import diagnostic is emitted and not masked by the probe traversal:
```typescript
assert.deepStrictEqual(warnings, [
  { code: 'UNUSED_EXTERNAL_IMPORT', message: "'foo' is imported from external module 'bar' but never used" }
]);
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T21:49:31.852Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797371371852",
    "title": "Dual-Phase Probe Isolation for Dynamic Symbol Trees",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rollup/rollup",
    "source_uri": "https://github.com/rollup/rollup",
    "source_version": "HEAD",
    "content_hash": "60d59ed9d8d3980309fba4644a4a35b00d847937b30dbe1a29dca50bcb4dc218"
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
        "Harvested/verified timestamp recorded: 2026-12-15T21:49:31.852Z"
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
  "auth_token": "46abf20a20dbaed87fda1d01fbfb5548d1ab0c6462e659df695533939e9b18f2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
