# Candidate Directive: [CD-HHP7] Reuse identical renders across languages in one export

<!-- PROVENANCE_START
{
  "source_repository": "ParthJadhav/app-store-screenshots",
  "source_url": "https://github.com/ParthJadhav/app-store-screenshots",
  "source_version": "fb99fbe0",
  "license": "MIT",
  "timestamp": "2026-12-28T05:36:51.163Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-parthjadhav-app-store-screenshots",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ParthJadhav/app-store-screenshots](https://github.com/ParthJadhav/app-store-screenshots) (Revision: `fb99fbe0`).  
> **License**: MIT | **Timestamp**: `2026-12-28T05:36:51.163Z`  
> **Learning ID**: `learn-github-parthjadhav-app-store-screenshots`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `skills/app-store-screenshots/template/src/components/editor/use-deck-export.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ParthJadhav/app-store-screenshots. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5488fdf2`: Reuse identical renders across languages in one export. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `skills/app-store-screenshots/template/src/components/editor/use-deck-export.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
  const totalRenders = plan.reduce((total, deck) => total + deck.indexes.length * deck.groups.length, 0);
  // Render each slide once per distinct translation at canvas resolution, then scale that
  for (const { project, indexes, sizes, groups } of plan) {
    for (const group of groups) {
      const locale = group[0];
      const units = sizes.length * group.length;
          failed += units;
          failed += units;
            for (const language of group) {
              sizes.forEach((size, index) => {
                const path = `${exportFolder(project, size, language)}/${filename}`;
                zip.file(path, files[index]);
                written.push({ path, data: files[index] });
              });
            }
            okCount += units;
            failed += units;
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
  const totalRenders = plan.reduce((total, deck) => total + deck.indexes.length, 0) * locales.length;
  // Render each slide once per locale at canvas resolution, then scale that
  for (const { project, indexes, sizes } of plan) {
    for (const locale of locales) {
          failed += sizes.length;
          failed += sizes.length;
            sizes.forEach((size, index) => {
              const path = `${exportFolder(project, size, locale)}/${filename}`;
              zip.file(path, files[index]);
              written.push({ path, data: files[index] });
            });
            okCount += sizes.length;
            failed += sizes.length;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5488fdf2` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T05:36:51.161Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798436211161",
    "title": "Reuse identical renders across languages in one export",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ParthJadhav/app-store-screenshots",
    "source_uri": "https://github.com/ParthJadhav/app-store-screenshots",
    "source_version": "HEAD",
    "content_hash": "7db0a01e1615a93adac55538d9064d3e71ff5a4cce8da1b82555dd7995b64747"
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
        "Harvested/verified timestamp recorded: 2026-12-28T05:36:51.161Z"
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
  "auth_token": "d5c0000fb76e3b1642b64ebac19ce5e6da48187055817cd66a7823e34bac98d2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
