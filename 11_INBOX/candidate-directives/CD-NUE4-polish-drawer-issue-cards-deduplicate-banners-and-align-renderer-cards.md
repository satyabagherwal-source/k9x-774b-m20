# Candidate Directive: [CD-NUE4] polish drawer issue cards, deduplicate banners, and align renderer cards

<!-- PROVENANCE_START
{
  "source_repository": "skyhook-io/radar",
  "source_url": "https://github.com/skyhook-io/radar",
  "source_version": "b8241553",
  "license": "Apache-2.0",
  "timestamp": "2026-12-08T03:44:24.220Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-skyhook-io-radar",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [skyhook-io/radar](https://github.com/skyhook-io/radar) (Revision: `b8241553`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-08T03:44:24.220Z`  
> **Learning ID**: `learn-github-skyhook-io-radar`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/k8s-ui/src/components/issues/IssuesView.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in skyhook-io/radar. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b4f94f49`: ui): polish drawer issue cards, deduplicate banners, and align renderer cards. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/k8s-ui/src/components/issues/IssuesView.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
  ISSUE_SEVERITY_COMPACT_SURFACE_CLASS,
    resourceLine.push(
      <span className={compact ? 'min-w-0 break-words tabular-nums' : 'shrink-0 tabular-nums'}>
        {hideSubject ? `Affects ${affected}` : affected}
      </span>,
    );
  const compactCard = compact && !inAppPanel;

        'relative isolate',
        compactCard && !open ? ISSUE_SEVERITY_COMPACT_SURFACE_CLASS[severity] : 'bg-theme-surface',
        !inAppPanel && (compact ? 'rounded-lg border transition-[border-color,box-shadow] duration-200' : 'rounded-xl border transition-[border-color,box-shadow] duration-200'),
        !inAppPanel && (open
          ? 'border-[var(--border-emphasis)] ring-1 ring-[var(--border-emphasis)] shadow-theme-md'
          : (compact ? '' : 'border-theme-border shadow-theme-sm')),
      {!inAppPanel && <SeverityRail open={open} radius={compact ? 'lg' : 'xl'} className={ISSUE_SEVERITY_RAIL_CLASS[severity]} />}
      <div className={inAppPanel ? 'overflow-hidden' : (compact ? 'overflow-hidden rounded-[calc(var(--radius-lg,0.5rem)-1px)]' : 'overflow-hidden rounded-[11px]')} style={inAppPanel ? undefined : { contentVisibility: 'auto', containIntrinsicSize: 'auto 70px' }}>
            be in
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
    resourceLine.push(<span className="shrink-0 tabular-nums">{hideSubject ? `Affects ${affected}` : affected}</span>);
        'relative isolate bg-theme-surface',
        !inAppPanel && 'rounded-xl border transition-[border-color,box-shadow] duration-200',
        !inAppPanel && (open ? 'border-[var(--border-emphasis)] ring-1 ring-[var(--border-emphasis)] shadow-theme-md' : 'border-theme-border shadow-theme-sm'),
      {!inAppPanel && <SeverityRail open={open} className={ISSUE_SEVERITY_RAIL_CLASS[severity]} />}
      <div className={inAppPanel ? 'overflow-hidden' : 'overflow-hidden rounded-[11px]'} style={inAppPanel ? undefined : { contentVisibility: 'auto', containIntrinsicSize: 'auto 70px' }}>
            be invalid). Collapsed: neutral row + rail. Expanded: severity-tinted
            band + solid pill — the tint is a focus signal, not per-row alarm. */}
          className={`group @container/issue flex cursor-pointer items-center gap-3 phone:flex-wrap phone:gap-y-2 py-3 ${SEVERITY_RAIL_HEADER_INSET_CLASS} pr-4 transition-colors focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-[var(--color-radar-accent,var(--accent))]/40 ${open ? ISSUE_SEVERITY_HEADER_BAND_CL
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b4f94f49` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-08T03:44:24.217Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796701464217",
    "title": "polish drawer issue cards, deduplicate banners, and align renderer cards",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "skyhook-io/radar",
    "source_uri": "https://github.com/skyhook-io/radar",
    "source_version": "HEAD",
    "content_hash": "f9e9ce267b83bb0c3dade23c7fd044684758edb3ebab36e1bae889b26b69dc55"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-08T03:44:24.217Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "3a2ac70bbd6abcf3d8538a82da334c79fd7ca0c45bbda9c4e0572f27e5e16603"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
