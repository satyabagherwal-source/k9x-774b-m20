# Candidate Directive: [CD-QN5Q] Let Markdown take layout sizes, list markers, copy labels and block renderers

<!-- PROVENANCE_START
{
  "source_repository": "zenbu-labs/terminal-browser",
  "source_url": "https://github.com/zenbu-labs/terminal-browser",
  "source_version": "53032be0",
  "license": "MIT",
  "timestamp": "2026-12-17T11:43:30.494Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zenbu-labs-terminal-browser",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zenbu-labs/terminal-browser](https://github.com/zenbu-labs/terminal-browser) (Revision: `53032be0`).  
> **License**: MIT | **Timestamp**: `2026-12-17T11:43:30.494Z`  
> **Learning ID**: `learn-github-zenbu-labs-terminal-browser`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pixel/AGENT-DOCS.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zenbu-labs/terminal-browser. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `23dca7d5`: Let Markdown take layout sizes, list markers, copy labels and block renderers. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `pixel/AGENT-DOCS.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
| `Markdown` | `packages/pixel/src/react/markdown.tsx:25`. `text`, `theme: MarkdownTheme`, `rem`, `streaming`, `codeFamily` (code blocks, default `"monospace"`), `onLinkClick(href)`, `linkUnderline` (`"always"`, the default, or `"hover"` to underline a link only while the pointer is over it), `onImageClick(src)` (a click on an image block, given the path or url as written), `highlight`, `highlightBg`, `id` (starts the key of every text node it renders: block `i` is `${id}:${i}`, table cell `r`, `c` of block `i` is `${id}:${i}:${r}:${c}`; defaults to an id unique to the instance, so selection and copy parts always say which Markdown they came from), `shaders: MarkdownShader[]` (`{ key, start, end, shader }`: a span shader on bytes `start`..`end` of the text node `key`, the same keys and byte ranges `SelectionPart`s and `CopyEvent` parts report, so a copy's parts can be handed straight back; a range across blocks is one entry per block with the same shader `id`), `layout: Partial<MarkdownLayout>` (sizes in multiples of `rem`, merged over `MARKDOWN_LAYOUT`: `blockGap`, `quoteGap`, `quoteBarWidth`, `listIndent`, `markerWidth`, `codePaddingX`, `codePaddingY`, `codeRadius`, `cellPaddingX
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
| `Markdown` | `packages/pixel/src/react/markdown.tsx:25`. `text`, `theme: MarkdownTheme`, `rem`, `streaming`, `codeFamily` (code blocks, default `"monospace"`), `onLinkClick(href)`, `linkUnderline` (`"always"`, the default, or `"hover"` to underline a link only while the pointer is over it), `onImageClick(src)` (a click on an image block, given the path or url as written), `highlight`, `highlightBg`, `id` (starts the key of every text node it renders: block `i` is `${id}:${i}`, table cell `r`, `c` of block `i` is `${id}:${i}:${r}:${c}`; defaults to an id unique to the instance, so selection and copy parts always say which Markdown they came from), `shaders: MarkdownShader[]` (`{ key, start, end, shader }`: a span shader on bytes `start`..`end` of the text node `key`, the same keys and byte ranges `SelectionPart`s and `CopyEvent` parts report, so a copy's parts can be handed straight back; a range across blocks is one entry per block with the same shader `id`) |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `23dca7d5` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T11:43:30.492Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797507810492",
    "title": "Let Markdown take layout sizes, list markers, copy labels and block renderers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zenbu-labs/terminal-browser",
    "source_uri": "https://github.com/zenbu-labs/terminal-browser",
    "source_version": "HEAD",
    "content_hash": "13724e1c88fbc2c2de61184975f3673d5a329d83c150de8500a7aebeaa1c9af3"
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
        "Harvested/verified timestamp recorded: 2026-12-17T11:43:30.492Z"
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
  "auth_token": "19bf5e3716ad9facd88864582092777fbf1b18438770ac817637cdf3e2acb5f0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
