# Candidate Directive: [CD-EYC1] stop the install tabs scrolling up and down or past their end on touch

<!-- PROVENANCE_START
{
  "source_repository": "kubai087/kubai-icons",
  "source_url": "https://github.com/kubai087/kubai-icons",
  "source_version": "0a004c4b",
  "license": "NOASSERTION",
  "timestamp": "2026-12-17T19:58:18.193Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kubai087-kubai-icons",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kubai087/kubai-icons](https://github.com/kubai087/kubai-icons) (Revision: `0a004c4b`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-17T19:58:18.193Z`  
> **Learning ID**: `learn-github-kubai087-kubai-icons`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-17T19:58:18.190Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797537498190",
    "title": "stop the install tabs scrolling up and down or past their end on touch",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kubai087/kubai-icons",
    "source_uri": "https://github.com/kubai087/kubai-icons",
    "source_version": "HEAD",
    "content_hash": "193ba5980dee75cbefdc969679cc771e0097c4f797e74dc4ec2a03af51bdcbd4"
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
        "Harvested/verified timestamp recorded: 2026-12-17T19:58:18.190Z"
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
  "auth_token": "bdce0e1652023c5a4e9c099d78df45cfc965904ccd920f4763c53e2e1f9d40ab"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
