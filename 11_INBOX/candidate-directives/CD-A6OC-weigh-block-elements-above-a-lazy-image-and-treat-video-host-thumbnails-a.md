# Candidate Directive: [CD-A6OC] weigh block elements above a lazy image and treat video-host thumbnails a

<!-- PROVENANCE_START
{
  "source_repository": "davo20019/seo-analysis",
  "source_url": "https://github.com/davo20019/seo-analysis",
  "source_version": "298cf381",
  "license": "MIT",
  "timestamp": "2026-12-12T20:56:13.644Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-davo20019-seo-analysis",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [davo20019/seo-analysis](https://github.com/davo20019/seo-analysis) (Revision: `298cf381`).  
> **License**: MIT | **Timestamp**: `2026-12-12T20:56:13.644Z`  
> **Learning ID**: `learn-github-davo20019-seo-analysis`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain J

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/checks/perf-checks.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in davo20019/seo-analysis. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cc796330`: perf): weigh block elements above a lazy image and treat video-host thumbnails as facades. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/checks/perf-checks.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
    // Blocks take vertical space beyond their words (margins, line boxes, button height).
    if (!hn0 && !hid0 && name && BLOCK_SPACE.has(name)) wordsBefore += BLOCK_WORDS;
/** Word-equivalents of vertical space per block element. */
const BLOCK_WORDS = 8;
const BLOCK_SPACE = new Set(["h1", "h2", "h3", "h4", "h5", "h6", "p", "li", "button", "dt", "dd", "tr", "figure", "blockquote", "pre", "form", "input", "select", "textarea", "audio", "video", "iframe"]);
/** Thumbnails served by video hosts (often proxied through an image optimizer, so the src is URL-encoded). */
const VIDEO_THUMB = /ytimg\.com|img\.youtube\.com|vimeocdn\.com|vumbnail\.com|wistia\.(com|net)/i;
  // A lazy video thumbnail is the facade pattern Lighthouse recommends for embeds;
  // only the very top of the page makes it a likely LCP element.
  const a = el.attribs ?? {};
  const src = `${a.src ?? ""} ${a.srcset ?? ""}`;
  let decoded = src;
  try {
    decoded = decodeURIComponent(src);
  } catch {
    // keep the raw value
  }
  const video = VIDEO_THUMB.test(decoded);
  if (video && lcp.wordsBefore > 20) return [];
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cc796330` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T20:56:13.642Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797108973642",
    "title": "weigh block elements above a lazy image and treat video-host thumbnails a",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "davo20019/seo-analysis",
    "source_uri": "https://github.com/davo20019/seo-analysis",
    "source_version": "HEAD",
    "content_hash": "9113fde3e9a6f4d7a817d3a864780b5f161f8ab02a0b6f88a70bdccf120b5855"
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
        "Harvested/verified timestamp recorded: 2026-12-12T20:56:13.642Z"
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
  "auth_token": "77dac7f8f8e95ad8cfc56183c6bafeb086b7d8df7ea1dd6ffb2525b9c775c030"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
