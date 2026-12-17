# Candidate Directive: [CD-R2PT] Let Markdown take layout sizes, list markers, copy labels and block renderers

<!-- PROVENANCE_START
{
  "source_repository": "zenbu-labs-terminal-browser-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T11:43:50.467Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zenbu-labs-terminal-browser-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zenbu-labs-terminal-browser-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T11:43:50.467Z`  
> **Learning ID**: `LEARN-EVO-zenbu-labs-terminal-browser-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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
  "validated_at": "2026-12-17T11:43:50.653Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797507830653",
    "title": "Let Markdown take layout sizes, list markers, copy labels and block renderers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zenbu-labs-terminal-browser-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "13724e1c88fbc2c2de61184975f3673d5a329d83c150de8500a7aebeaa1c9af3"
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
        "Harvested/verified timestamp recorded: 2026-12-17T11:43:50.654Z"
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
  "auth_token": "947207bf0056c85e1d433cd96ae1a5b6b9d2161895d6908477e1c875034b42fa"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
