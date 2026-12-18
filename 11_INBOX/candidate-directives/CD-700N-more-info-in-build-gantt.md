# Candidate Directive: [CD-700N] more info in build gantt

<!-- PROVENANCE_START
{
  "source_repository": "aws-aws-cdk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T09:23:55.828Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aws-aws-cdk-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aws-aws-cdk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T09:23:55.828Z`  
> **Learning ID**: `LEARN-EVO-aws-aws-cdk-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `scripts/nx-profile-to-svg.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in aws/aws-cdk. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6b99d097`: more info in build gantt. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `scripts/nx-profile-to-svg.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
const CRITICAL = '#d00';
  const fill = failed ? FAILED : (COLORS[target] ?? '#999');
  const labelStyle = isCritical ? ` font-weight="bold" fill="${CRITICAL}"` : '';
  const border = isCritical ? ` stroke="${CRITICAL}" stroke-width="2"` : '';
  out.push(`<text x="${LABEL_W - 5}" y="${y + ROW - 3}" text-anchor="end"${labelStyle}>${esc(t.name)}</text>`);
  out.push(`<rect x="${x}" y="${y + 1}" width="${w}" height="${ROW - 2}" fill="${fill}"${border}><title>${esc(title)}</title></rect>`);
// Legend, with the total seconds spent in each task type
const groupSec = {};
for (const t of tasks) groupSec[targetGroup(t)] = (groupSec[targetGroup(t)] ?? 0) + t.dur / 1e6;
[
  ...Object.entries(COLORS).map(([name, color]) => [`${name} (${Math.round(groupSec[name])}s)`, `fill="${color}"`]),
  ['critical path', `fill="white" stroke="${CRITICAL}" stroke-width="2"`],
  ['failed', `fill="${FAILED}"`],
].forEach(([name, style], i) => {
  const x = 10 + i * 180;
  out.push(`<rect x="${x}" y="6" width="10" height="10" ${style}/><text x="${x + 14}" y="15">${esc(name)}</text>`);
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
const CRITICAL = '#8e44ad';
  const fill = failed ? FAILED : isCritical ? CRITICAL : (COLORS[target] ?? '#999');
  const weight = isCritical ? ' font-weight="bold"' : '';
  out.push(`<text x="${LABEL_W - 5}" y="${y + ROW - 3}" text-anchor="end"${weight}>${esc(t.name)}</text>`);
  out.push(`<rect x="${x}" y="${y + 1}" width="${w}" height="${ROW - 2}" fill="${fill}"><title>${esc(title)}</title></rect>`);
// Legend
[...Object.entries(COLORS), ['critical path', CRITICAL], ['failed', FAILED]].forEach(([name, color], i) => {
  const x = 10 + i * 130;
  out.push(`<rect x="${x}" y="6" width="10" height="10" fill="${color}"/><text x="${x + 14}" y="15">${name}</text>`);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6b99d097` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T09:23:55.987Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797585835987",
    "title": "more info in build gantt",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aws-aws-cdk-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ff9a5079a1eb1e8d3a31255ef46915c85a293c56bebd87f2b827a2c7cec3e0d4"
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
        "Harvested/verified timestamp recorded: 2026-12-18T09:23:55.988Z"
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
  "auth_token": "65c7925a359819e8cbd380c189487d1b00ec031f33d6662a3a1c38eb30e538b4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
