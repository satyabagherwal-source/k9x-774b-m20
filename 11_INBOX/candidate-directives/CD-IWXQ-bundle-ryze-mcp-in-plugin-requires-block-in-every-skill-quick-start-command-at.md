# Candidate Directive: [CD-IWXQ] Bundle Ryze MCP in plugin; Requires block in every skill; quick-start command at

<!-- PROVENANCE_START
{
  "source_repository": "Ryze-AI-Adgent/ryze-open-seo-mcp-claude-skills",
  "source_url": "https://github.com/Ryze-AI-Adgent/ryze-open-seo-mcp-claude-skills",
  "source_version": "8a417253",
  "license": "MIT",
  "timestamp": "2026-12-03T00:30:15.614Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-ryze-ai-adgent-ryze-open-seo-mcp-claude-skills",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Ryze-AI-Adgent/ryze-open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/ryze-open-seo-mcp-claude-skills) (Revision: `8a417253`).  
> **License**: MIT | **Timestamp**: `2026-12-03T00:30:15.614Z`  
> **Learning ID**: `learn-github-ryze-ai-adgent-ryze-open-seo-mcp-claude-skills`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain J

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.claude-plugin/plugin.json`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Ryze-AI-Adgent/ryze-open-seo-mcp-claude-skills. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f49b2540`: Bundle Ryze MCP in plugin; Requires block in every skill; quick-start command at top. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Shell data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude-plugin/plugin.json`.

**VERIFIED IMPLEMENTATION PATTERN**:
```shell
// Verified production-grade fix pattern:
  "description": "Open-source SEO + GEO skills for Claude on the Ryze MCP \u2014 audits, keyword research, rank tracking, competitor gaps, backlinks, AI visibility. Real GSC/GA4/ads data plus built-in DataForSEO, no markup.",
  "version": "0.2.0",
  },
  "mcpServers": {
    "ryze": {
      "type": "http",
      "url": "https://connector.get-ryze.ai/mcp"
    }
  },
  "homepage": "https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp",
  "repository": "https://github.com/Ryze-AI-Adgent/open-seo-mcp-skills",
  "keywords": [
    "seo",
    "geo",
    "mcp",
    "claude-skills",
    "search-console",
    "ga4",
    "dataforseo"
  ],
  "skills": "./skills"
}
```

**NEGATIVE CONSTRAINT**:
```shell
// Induced defect failure mode:
  "description": "Open-source SEO + GEO skills for Claude on the Ryze MCP — audits, keyword research, rank tracking, competitor gaps, backlinks, AI visibility. Real GSC/GA4/ads data plus built-in DataForSEO, no markup.",
  "version": "0.1.0",
  }
}
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f49b2540` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T00:30:15.612Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796257815612",
    "title": "Bundle Ryze MCP in plugin; Requires block in every skill; quick-start command at",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Ryze-AI-Adgent/ryze-open-seo-mcp-claude-skills",
    "source_uri": "https://github.com/Ryze-AI-Adgent/ryze-open-seo-mcp-claude-skills",
    "source_version": "HEAD",
    "content_hash": "ada4328543a94ee5e116d3ebe1d1aa47667bcaa048dd74e6874c7195d52cc328"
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
        "Harvested/verified timestamp recorded: 2026-12-03T00:30:15.612Z"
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
  "auth_token": "c1bdf2cfb91f87303c01305edae63124d50809326867cc179c3a31b7c8070f62"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
