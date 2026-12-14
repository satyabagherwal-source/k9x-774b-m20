# Candidate Directive: [CD-PLX7] Euclidean Color Quantization for Serialized Text Emulation Streams

<!-- PROVENANCE_START
{
  "source_repository": "codewhale-hq/Codewhale",
  "source_url": "https://github.com/codewhale-hq/Codewhale",
  "source_version": "dd8238db",
  "license": "MIT",
  "timestamp": "2026-12-14T09:03:43.675Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-codewhale-hq-codewhale",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale) (Revision: `dd8238db`).  
> **License**: MIT | **Timestamp**: `2026-12-14T09:03:43.675Z`  
> **Learning ID**: `learn-github-codewhale-hq-codewhale`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    const last = compacted[compacted.length - 1];

    // INVARIANT: Neighboring cells coalesce only if decoration matches AND
    // colors are within tolerance of the run's anchor cell (last.style).
    const canJoin =
      last &&
      !style.wide &&
      !last.style.wide &&
      last.style.underline === style.underline &&
      last.style.strike === style.strike &&
      last.style.dim === style.dim &&
      isNear(last.style.bg, style.bg, COLOR_TOLERANCE) &&
      (!lined || isNear(last.style.fg, style.fg, COLOR_TOLERANCE)) &&
      (blank || last.blank || (last.style.bold === style.bold && isNear(last.style.fg, style.fg, COLOR_TOLERANCE)));

    if (canJoin) {
      if (last.blank && !blank) {
        last.style = { ...style, bg: last.style.bg, ...(lined ? { fg: last.style.fg } : {}) };
        last.blank = false;
      }
      last.text += char;
    } else {
      compacted.push({ text: char, style, blank });
    }
  }

  return compacted.map(({ text, style }) => ({ text, style }));
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// NEVER check distance against moving relative neighbor (causes unbounded drift),
// and NEVER emit 1:1 DOM nodes for terminal cell grids.
function compactVulnerable(cells: Array<{ char: string; style: CellStyle }>) {
  return cells.map(cell => {
    // ANTI-PATTERN: Generating a distinct <span> per cell ballooning DOM size to megabytes!
    return `<span style="background:${cell.style.bg};color:${cell.style.fg}">${cell.char}</span>`;
  }).join("");
}
```

**VERIFICATION METHOD**:
Run a regression test verifying that compacting a 100-column gradient bar with increments of 1 RGB unit per cell results in $\approx \lceil 100 / 4 \rceil \le 25$ runs rather than 100 distinct spans, and verify that the color delta between the original ANSI cell and the rendered span never exceeds `COLOR_TOLERANCE`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T09:03:43.675Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797239023675",
    "title": "Euclidean Color Quantization for Serialized Text Emulation Streams",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "codewhale-hq/Codewhale",
    "source_uri": "https://github.com/codewhale-hq/Codewhale",
    "source_version": "HEAD",
    "content_hash": "72449e0204016b2828ac95c5f478a5a67f6f8ea83a78773e74db4e7dc137ccb2"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-14T09:03:43.675Z"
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
  "auth_token": "ef43e24c376e748a4543fb524df6e2470af876c077155217b56a47b17c939e79"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
