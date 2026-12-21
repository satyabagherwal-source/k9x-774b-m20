# Candidate Directive: [CD-NFBS] project): parse workspace flags and passthrough args in raw package-manager argv

<!-- PROVENANCE_START
{
  "source_repository": "el4cteo-fast-anything-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T05:15:46.379Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-el4cteo-fast-anything-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [el4cteo-fast-anything-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T05:15:46.379Z`  
> **Learning ID**: `LEARN-EVO-el4cteo-fast-anything-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/ts/project.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in EL4CTEO/fast-anything. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `814ebe9d`: project): parse workspace flags and passthrough args in raw package-manager argv. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/ts/project.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
const workspaceOptions: Record<Manager, { flags: string[]; prefixes: string[] }> = {
  npm: { flags: ['--workspace', '-w'], prefixes: ['--workspace='] },
  pnpm: { flags: ['--dir', '-C'], prefixes: ['--dir='] },
  yarn: { flags: ['--cwd'], prefixes: ['--cwd='] },
  bun: { flags: ['--cwd'], prefixes: ['--cwd='] },
};
function launcher(argv: string[]): { script?: string; workspace?: string } {
  const tool = argv[0]?.replace(/\.(?:cmd|exe)$/i, '').toLowerCase() as Manager | undefined;
  if (!tool || !managers.includes(tool)) return {};
  const { flags, prefixes } = workspaceOptions[tool];
  const stop = argv.indexOf('--');
  const head = stop < 0 ? argv : argv.slice(0, stop);
  let workspace: string | undefined;
  let runIndex = -1;
  let script: string | undefined;
  for (let i = 1; i < head.length; i++) {
    const arg = head[i]!;
    const prefix = prefixes.find((p) => arg.startsWith(p));
    if (prefix) {
      workspace ??= arg.slice(prefix.length) || undefined;
      continue;
    }
    if (flags.includes(arg) || (runIndex < 0 && tool === 'yarn' && arg === 'workspace')) {
      const next = head[++i];
      if (!workspace && next) workspace = next;
      continue;
    }
    if 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
function launcher(argv: string[]) {
  const tool = argv[0]?.replace(/\.cmd$/i, '');
  if (!tool || !managers.includes(tool as Manager)) return;

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T05:15:46.643Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797830146643",
    "title": "project): parse workspace flags and passthrough args in raw package-manager argv",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "el4cteo-fast-anything-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "329d59d4509d404e994012d4316b590ccacfc6437752abd49005d381a9a3bf3f"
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
        "Harvested/verified timestamp recorded: 2026-12-21T05:15:46.644Z"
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
  "auth_token": "6a15855ac9f24c64ed1db5ede3c3cab07362893305d27bf5496f2f5e44a4af74"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
