# Candidate Directive: [CD-S9MN] Released a short line's units from incoming when an over-shipment closes the ord

<!-- PROVENANCE_START
{
  "source_repository": "spree/spree",
  "source_url": "https://github.com/spree/spree",
  "source_version": "4354d35c",
  "license": "BSD-3-Clause",
  "timestamp": "2026-11-30T12:54:21.120Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-spree-spree",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [spree/spree](https://github.com/spree/spree) (Revision: `4354d35c`).  
> **License**: BSD-3-Clause | **Timestamp**: `2026-11-30T12:54:21.120Z`  
> **Learning ID**: `learn-github-spree-spree`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `spree/api/app/controllers/concerns/spree/api/v3/admin/stock_receipt_actions.rb`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in spree/spree. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c4e5a5da`: Released a short line's units from incoming when an over-shipment closes the order (V-3845). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Ruby data structures, boundary deserialization, API parsing, or resource lifecycles matching `spree/api/app/controllers/concerns/spree/api/v3/admin/stock_receipt_actions.rb`.

**VERIFIED IMPLEMENTATION PATTERN**:
```ruby
// Verified production-grade fix pattern:
            lines = lines_for_receipt(sent.pluck(:id))
                item: lines.fetch(item[:id]),
          # Every named line read through the document in one query, keyed by
          # the prefixed id the payload sent. One that is not the document's
          # is a 404, as a single lookup would make it.
          #
          # @param prefixed_ids [Array<String>]
          # @return [Hash{String => ActiveRecord::Base}]
          def lines_for_receipt(prefixed_ids)
            line_class = @parent.items.klass
            decoded = prefixed_ids.index_with { |prefixed_id| line_class.decode_prefixed_id(prefixed_id) }
            found = @parent.items.where(id: decoded.values.compact).index_by(&:id)

            decoded.transform_values do |id|
              found[id] || raise(ActiveRecord::RecordNotFound.new("Couldn't find #{line_class.name}", line_class.name))
            end
          end

```

**NEGATIVE CONSTRAINT**:
```ruby
// Induced defect failure mode:
                item: @parent.items.find_by_prefix_id!(item[:id]),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c4e5a5da` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-30T12:54:21.118Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796043261118",
    "title": "Released a short line's units from incoming when an over-shipment closes the ord",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "spree/spree",
    "source_uri": "https://github.com/spree/spree",
    "source_version": "HEAD",
    "content_hash": "8d8d049986136b12223ca9aa4fd3aeff162037ea163f45a61ad8b3c7c5ce69e8"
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
        "Harvested/verified timestamp recorded: 2026-11-30T12:54:21.118Z"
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
  "auth_token": "f30bde39621d698abf0f6657d468d99146d151550180f6c42fb4557675538251"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
