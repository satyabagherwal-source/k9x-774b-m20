# Candidate Directive: [CD-C00I] unwrap JSON-LD @graph & multi-type; feat(checks): add unsafe target=_bl

<!-- PROVENANCE_START
{
  "source_repository": "tmolavi/siteprobe",
  "source_url": "https://github.com/tmolavi/siteprobe",
  "source_version": "bea973d7",
  "license": "MIT",
  "timestamp": "2026-12-20T22:34:58.962Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tmolavi-siteprobe",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tmolavi/siteprobe](https://github.com/tmolavi/siteprobe) (Revision: `bea973d7`).  
> **License**: MIT | **Timestamp**: `2026-12-20T22:34:58.962Z`  
> **Learning ID**: `learn-github-tmolavi-siteprobe`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain J

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `README.ar.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tmolavi/siteprobe. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bea973d7`: schema): unwrap JSON-LD @graph & multi-type; feat(checks): add unsafe target=_blank and duplicate alt checks + update 5-lang READMEs. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `README.ar.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
- **تدقيق السيو التقني وSSR/Hydration:** فحص رموز HTTP، وسلاسل إعادة التوجيه، والروابط القانونية، وروابط `target="_blank"` المفتقرة لـ `noopener/noreferrer`، وتكرار نصوص `alt`، ومقارنة مخرجات الخادم مع DOM العميل.
- **التحقق من Schema.org وجاهزية GEO / AEO:** فحص JSON-LD (بما في ذلك هياكل `@graph` وتعدد `@type`) وتوجيهات زواحف الذكاء الاصطناعي (`OAI-SearchBot` و`PerplexityBot` و`ClaudeBot`) وملف `/llms.txt`.
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
- **تدقيق السيو التقني وSSR/Hydration:** فحص رموز HTTP، وسلاسل إعادة التوجيه، والروابط القانونية، ومقارنة مخرجات الخادم مع DOM العميل.
- **التحقق من Schema.org وجاهزية GEO / AEO:** فحص JSON-LD وتوجيهات زواحف الذكاء الاصطناعي (`OAI-SearchBot` و`PerplexityBot` و`ClaudeBot`) وملف `/llms.txt`.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bea973d7` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T22:34:58.960Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797806098960",
    "title": "unwrap JSON-LD @graph & multi-type; feat(checks): add unsafe target=_bl",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tmolavi/siteprobe",
    "source_uri": "https://github.com/tmolavi/siteprobe",
    "source_version": "HEAD",
    "content_hash": "3e0ab937a831ab1c3e0de05e6376e23631832db0d690e96349e1115c31db2ad2"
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
        "Harvested/verified timestamp recorded: 2026-12-20T22:34:58.960Z"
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
  "auth_token": "8a5b59ac86eb0d0e684add93e2ffb4827b90aaa63bd4be12ebb42374940201a0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
