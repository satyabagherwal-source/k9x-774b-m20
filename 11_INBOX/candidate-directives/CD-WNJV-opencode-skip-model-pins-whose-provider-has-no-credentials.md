# Candidate Directive: [CD-WNJV] opencode): skip model pins whose provider has no credentials

<!-- PROVENANCE_START
{
  "source_repository": "gnekt-my-brain-is-full-crew-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T18:43:42.375Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-gnekt-my-brain-is-full-crew-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gnekt-my-brain-is-full-crew-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T18:43:42.375Z`  
> **Learning ID**: `LEARN-EVO-gnekt-my-brain-is-full-crew-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain J

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `adapters/opencode/adapter.sh`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in gnekt/My-Brain-Is-Full-Crew. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d1ae6641`: opencode): skip model pins whose provider has no credentials. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Shell data structures, boundary deserialization, API parsing, or resource lifecycles matching `adapters/opencode/adapter.sh`.

**VERIFIED IMPLEMENTATION PATTERN**:
```shell
// Verified production-grade fix pattern:
# Providers this machine can actually reach, read from the auth store that
# `opencode auth login` writes. Empty output means "cannot determine" — callers
# must then keep the legacy behavior instead of guessing.
#
# Why this exists: oc_model_to_provider maps the neutral tiers low/mid/high to
# anthropic/*. On a machine with no Anthropic credentials that id is unresolvable,
# and OpenCode refuses to start the subagent with "Model unavailable" before it
# reads a single line of the prompt. Dropping the line makes the agent inherit
# the session model, which always works.
oc_configured_providers() {
  local auth="${OPENCODE_AUTH_FILE:-$HOME/.local/share/opencode/auth.json}"
  [[ -f "$auth" ]] || return 0
  if command -v jq >/dev/null 2>&1; then
    jq -r 'keys[]' "$auth" 2>/dev/null && return 0
  fi
  # No jq: fall back to top-level keys only (0 or 2 spaces of indentation).
  sed -n 's/^[[:space:]]\{0,2\}"\([^"]*\)"[[:space:]]*:.*/\1/p' "$auth" | sort -u
}

# True when a qualified "provider/model" id points at a provider this install
# does not have credentials for. Returns false when the provider list is
# unknown, so an unreadable auth store never silently unpins every agent.
oc_mo
```

**NEGATIVE CONSTRAINT**:
```shell
// Induced defect failure mode:
      echo "model: $model_out"
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d1ae6641` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T18:43:42.520Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796582622519",
    "title": "opencode): skip model pins whose provider has no credentials",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "gnekt-my-brain-is-full-crew-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "89b0664451a220881769739ef365b3407f69a7570cfd2f9690dd6cbd6cb20bde"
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
        "Harvested/verified timestamp recorded: 2026-12-06T18:43:42.520Z"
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
  "auth_token": "79840f5531340803f45a22e542b01ff9030ca52f38d15e2749edb8a10b06f074"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
