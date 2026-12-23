# Candidate Directive: [CD-P50A] ui): preview a private report, recover scoped chat receipts and guard stopped ta

<!-- PROVENANCE_START
{
  "source_repository": "bitterbot-ai-bitterbot-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T02:32:29.183Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-bitterbot-ai-bitterbot-desktop-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bitterbot-ai-bitterbot-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T02:32:29.183Z`  
> **Learning ID**: `LEARN-EVO-bitterbot-ai-bitterbot-desktop-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `LIMITATIONS.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Bitterbot-AI/bitterbot-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `50715647`: ui): preview a private report, recover scoped chat receipts and guard stopped task wakeups. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `LIMITATIONS.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
- **Platforms.** See the [release support table](docs/start/install-script.md#supported-machines).
  Archives cover Apple silicon and Intel Macs and Linux x64/arm64 with
  glibc 2.28 or newer. Use Docker on musl or older glibc. Windows installs
- **Size.** Allow room for both the download and unpacked release.
  Browser automation and model weights may need extra downloads. GPU builds of
- Supported paths include Docker, release archives, npm and source.
  Since 1.6.2 the [npm launcher](docs/start/npm.md) needs Node 18+ and
  downloads the same signed archive on first use. It includes Node and the
  local embedding runtime. A source checkout needs Node 22.12+ and pnpm.
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
- **Platforms.** Tarballs exist for Linux x64/arm64 with glibc 2.28 or newer
  (the bundled Node 22's floor) and Apple-silicon macOS, from release 1.5.0
  on. Intel Macs, musl Linux and older glibc use Docker. Windows installs
- **Size.** A tarball is about 390 MB to download and 1.5 GB unpacked (the
  Claude Agent SDK's bundled binary alone is about 230 MB). GPU builds of
- Supported install paths: Docker, the installer (release tarballs, from
  1.5.0), `npm install -g bitterbot` (from 1.6.0, Node 22.12 or newer), and
  a source checkout, where `bitterbot update` tracks your git checkout. An
  npm install leaves out the optional `node-llama-cpp` (local embeddings,
  about 700 MB); without it, memory search needs a remote embeddings key
  until you run `npm install -g node-llama-cpp@3.15.1`.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `50715647` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T02:32:29.337Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797993149337",
    "title": "ui): preview a private report, recover scoped chat receipts and guard stopped ta",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bitterbot-ai-bitterbot-desktop-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f62875ae1db7b152c9882f66c18acd852b91f0a848716736a4bc26d165d1bf4a"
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
        "Harvested/verified timestamp recorded: 2026-12-23T02:32:29.337Z"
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
  "auth_token": "2c75819dd717d69b2c20d1a8fea5aeff0c05733a637888c1873d11e0806287d8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
