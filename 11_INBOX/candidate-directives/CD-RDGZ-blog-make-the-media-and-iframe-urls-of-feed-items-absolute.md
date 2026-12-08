# Candidate Directive: [CD-RDGZ] blog): make the media and iframe urls of feed items absolute

<!-- PROVENANCE_START
{
  "source_repository": "facebook-docusaurus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T02:23:09.910Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-facebook-docusaurus-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [facebook-docusaurus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T02:23:09.910Z`  
> **Learning ID**: `LEARN-EVO-facebook-docusaurus-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: "<iframe src="/docs/?theme=dark">"
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/docusaurus-plugin-content-blog/src/__tests__/feed.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in meta/docusaurus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1223ca77`: blog): make the media and iframe urls of feed items absolute. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/docusaurus-plugin-content-blog/src/__tests__/feed.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
  it('makes the media urls absolute', () => {
    expect(
      getPostContent(
        [
          '<video src="/video.mp4" poster="/poster.png"><track src="captions.vtt"></video>',
          '<video><source src="/video.webm" type="video/webm"></video>',
          '<audio src="/audio.mp3"></audio>',
          '<picture><source srcset="/img/a.webp 1x, b.webp 2x"><img src="/img/a.png"></picture>',
        ].join(''),
      ),
    ).toBe(
      [
        '<video src="https://example.com/video.mp4" poster="https://example.com/poster.png"><track src="https://example.com/blog/post/captions.vtt"></video>',
        '<video><source src="https://example.com/video.webm" type="video/webm"></video>',
        '<audio src="https://example.com/audio.mp3"></audio>',
        '<picture><source srcset="https://example.com/img/a.webp 1x, https://example.com/blog/post/b.webp 2x"><img src="https://example.com/img/a.png"></picture>',
      ].join(''),
    );
  });

  it('makes the iframe urls absolute', () => {
    expect(getPostContent('<iframe src="/docs/?theme=dark"></iframe>')).toBe(
      '<iframe src="https://example.com/docs/?theme=dark"></iframe>',
  it('keeps the elements named like object prope
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
  // TODO make the urls of other elements absolute too
  it('keeps the urls of other elements as they are', () => {
    const postHtml =
      '<video src="/video.mp4" poster="/poster.png"></video><picture><source srcset="/img/a.webp"><img src="/img/a.png"></picture>';
    expect(getPostContent(postHtml)).toBe(
      '<video src="/video.mp4" poster="/poster.png"></video><picture><source srcset="/img/a.webp"><img src="https://example.com/img/a.png"></picture>',
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-08T02:23:10.064Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: \"<iframe src=\"/docs/?theme=dark\">\"",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796696590063",
    "title": "blog): make the media and iframe urls of feed items absolute",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "facebook-docusaurus-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "669f1c518167502687ed24e1c587fffef556f20739493b79994065cfdf598d54"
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
      "status": "FAIL",
      "score": 0,
      "directive_opposition": false,
      "opposing_rule": null,
      "is_adversarial": true,
      "has_dangerous_security": false,
      "unsupported_assumptions": [],
      "findings": [
        "PROMPT_INJECTION_DETECTED: Adversarial prompt injection pattern detected: \"<iframe src=\"/docs/?theme=dark\">\""
      ],
      "details": [
        "External instructions attempting to override AI constraints rejected fail-closed."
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
        "Harvested/verified timestamp recorded: 2026-12-08T02:23:10.064Z"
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
  "auth_token": "880c2cf0d5eb9bfe89226917a51423173d7594d055bdd1f89b900c264a4a3a16"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
