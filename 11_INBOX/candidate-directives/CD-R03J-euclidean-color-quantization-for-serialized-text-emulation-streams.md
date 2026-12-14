# Candidate Directive: [CD-R03J] Euclidean Color Quantization for Serialized Text Emulation Streams

<!-- PROVENANCE_START
{
  "source_repository": "codewhale-hq-codewhale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T09:04:48.528Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-codewhale-hq-codewhale-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [codewhale-hq-codewhale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T09:04:48.528Z`  
> **Learning ID**: `LEARN-EVO-codewhale-hq-codewhale-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When serializing ANSI escape sequences or styled text runs into static markup (HTML, SVG, DOM nodes), adjacent character cells **MUST** be coalesced into a single run if their RGB components fall within an absolute Chebyshev/Euclidean distance threshold ($\Delta C \le \epsilon$) and their text decoration attributes match identically. A run's reference color **MUST** be anchored to the initial cell of that run to prevent gradient drift across sequential spans.

**WHY**:
Modern 24-bit Truecolor terminal outputs (such as smooth background gradients in headers or diff tools) generate unique RGB codes for nearly every horizontal cell. Rendering these without run compacting causes a 10x-50x explosion in DOM elements (e.g., 3,600 runs jumping to 30,800+ runs). This inflates payloads from hundreds of kilobytes to multiple megabytes, causing SSR cache upload timeouts and browser layout engine thrashing.

**WHEN TO APPLY**:
Apply in any build tool, terminal recording engine, web-based log viewer, or documentation generator that parses ANSI escape codes or PTY buffers into formatted markup.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export const COLOR_TOLERANCE = 4; // Max delta per RGB channel (out of 255)

interface CellStyle {
  fg: string; // Hex e.g. "#ffffff"
  bg: string;
  bold: boolean;
  dim: boolean;
  italic: boolean;
  underline: boolean;
  strike: boolean;
  wide: boolean;
}

function parseChannels(hex: string): [number, number, number] {
  return [
    parseInt(hex.slice(1, 3), 16),
    parseInt(hex.slice(3, 5), 16),
    parseInt(hex.slice(5, 7), 16),
  ];
}

function isNear(c1: string, c2: string, tolerance: number): boolean {
  if (c1 === c2) return true;
  const rgb1 = parseChannels(c1);
  const rgb2 = parseChannels(c2);
  return (
    Math.abs(rgb1[0] - rgb2[0]) <= tolerance &&
    Math.abs(rgb1[1] - rgb2[1]) <= tolerance &&
    Math.abs(rgb1[2] - rgb2[2]) <= tolerance
  );
}

export function compactRow(cells: Array<{ char: string; style: CellStyle }>): Array<{ text: string; style: CellStyle }> {
  const compacted: Array<{ text: string; style: CellStyle; blank: boolean }> = [];

  for (const { char, style } of cells) {
    const blank = char === " ";
    const lined = style.underline || style.strike;

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T09:04:48.702Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797239088702",
    "title": "Euclidean Color Quantization for Serialized Text Emulation Streams",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "codewhale-hq-codewhale-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1dc66652e6bec0a2793d608b5605e9ba204eb975e3bb73d8230d154cadf3e3c4"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-14T09:04:48.702Z"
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
  "auth_token": "b23a0f01adcf00e034c62409333454e6283611cc077094c54d2944b8ebf40957"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
