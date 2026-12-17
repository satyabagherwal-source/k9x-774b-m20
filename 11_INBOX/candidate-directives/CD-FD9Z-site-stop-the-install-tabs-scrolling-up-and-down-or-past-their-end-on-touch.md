# Candidate Directive: [CD-FD9Z] site): stop the install tabs scrolling up and down or past their end on touch

<!-- PROVENANCE_START
{
  "source_repository": "kubai087-kubai-icons-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T19:58:37.365Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kubai087-kubai-icons-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kubai087-kubai-icons-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T19:58:37.365Z`  
> **Learning ID**: `LEARN-EVO-kubai087-kubai-icons-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `site/src/components/install-tabs.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kubai087/kubai-icons. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1ccdd284`: site): stop the install tabs scrolling up and down or past their end on touch. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `site/src/components/install-tabs.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
    // Aim within the row's own range: some browsers overshoot a smooth scroll past its end and leave it blank.
    const past = Math.abs(el.scrollLeft);
    const to = Math.min(Math.max(past + (towardsEnd ? 1 : -1) * el.clientWidth * 0.6, 0), el.scrollWidth - el.clientWidth);
    el.scrollTo({ left: rtl ? -to : to, behavior: matchMedia("(prefers-reduced-motion: reduce)").matches ? "instant" : "smooth" });
        {/* The rule under the tabs is an inset shadow, not a border, so the underline can cover it without overflowing the row, which would let it scroll up and down. */}
        <div ref={row} style={{ maskImage: mask }} className="relative isolate flex gap-0.5 overflow-x-auto overflow-y-hidden overscroll-x-none px-1.5 pt-2 shadow-[inset_0_-1px_0_var(--color-border)] [scrollbar-width:none]">
              className={cn("group shrink-0 px-2 text-caption transition-colors pointer-coarse:pt-2", cur.id === p.id ? "text-foreground" : "text-muted-foreground hover:text-foreground")}
          <Glide line selector="[aria-pressed=true] > span" className="bottom-0 h-0.5 bg-foreground" />
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
    el.scrollBy({ left: (towardsEnd !== rtl ? 1 : -1) * el.clientWidth * 0.6, behavior: matchMedia("(prefers-reduced-motion: reduce)").matches ? "instant" : "smooth" });
        <div ref={row} style={{ maskImage: mask }} className="relative isolate flex gap-0.5 overflow-x-auto border-b px-1.5 pt-2 [scrollbar-width:none]">
              className={cn("group -mb-px shrink-0 px-2 text-caption transition-colors pointer-coarse:pt-2", cur.id === p.id ? "text-foreground" : "text-muted-foreground hover:text-foreground")}
          <Glide line selector="[aria-pressed=true] > span" className="-bottom-px h-0.5 bg-foreground" />
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1ccdd284` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T19:58:37.552Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797537517551",
    "title": "site): stop the install tabs scrolling up and down or past their end on touch",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kubai087-kubai-icons-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e065ae0a118703f5ec5c52e326b189745c68cf49178e90495377014503fc654e"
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
        "Harvested/verified timestamp recorded: 2026-12-17T19:58:37.552Z"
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
  "auth_token": "fbfc413c35a6768bf3a59241c26ba44d3e12d73a543c1f2dbbb138684dd57f2e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
