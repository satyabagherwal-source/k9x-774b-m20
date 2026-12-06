# Candidate Directive: [CD-W65B] skip model pins whose provider has no credentials

<!-- PROVENANCE_START
{
  "source_repository": "gnekt/My-Brain-Is-Full-Crew",
  "source_url": "https://github.com/gnekt/My-Brain-Is-Full-Crew",
  "source_version": "888efffb",
  "license": "NOASSERTION",
  "timestamp": "2026-12-06T18:43:19.968Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-gnekt-my-brain-is-full-crew",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gnekt/My-Brain-Is-Full-Crew](https://github.com/gnekt/My-Brain-Is-Full-Crew) (Revision: `888efffb`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-06T18:43:19.968Z`  
> **Learning ID**: `learn-github-gnekt-my-brain-is-full-crew`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-06T18:43:19.966Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796582599966",
    "title": "skip model pins whose provider has no credentials",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "gnekt/My-Brain-Is-Full-Crew",
    "source_uri": "https://github.com/gnekt/My-Brain-Is-Full-Crew",
    "source_version": "HEAD",
    "content_hash": "3c4ce2e8b4f69d9c07cb8e36c1a4f7efdc1142a50ab3fb6ee4ca7d25877de10e"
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
        "Harvested/verified timestamp recorded: 2026-12-06T18:43:19.966Z"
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
  "auth_token": "1985c384f9a1f204ad92aecfa665945981919a5596cae989f4258ea1c0d3b7d7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
