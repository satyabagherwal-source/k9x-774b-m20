# Candidate Directive: [CD-102V] add dynamic service groups, traffic adjustments and HTTPS certificate reloads /

<!-- PROVENANCE_START
{
  "source_repository": "nezhahq/nezha",
  "source_url": "https://github.com/nezhahq/nezha",
  "source_version": "3bd7853e",
  "license": "WTFPL",
  "timestamp": "2026-12-22T03:50:01.639Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nezhahq-nezha",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nezhahq/nezha](https://github.com/nezhahq/nezha) (Revision: `3bd7853e`).  
> **License**: WTFPL | **Timestamp**: `2026-12-22T03:50:01.639Z`  
> **Learning ID**: `learn-github-nezhahq-nezha`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `cmd/dashboard/controller/alertrule.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in nezhahq/nezha. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3bd7853e`: add dynamic service groups, traffic adjustments and HTTPS certificate reloads / 支持动态分组监控、流量校准和证书热更新. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `cmd/dashboard/controller/alertrule.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	return singleton.CopyAlertRules(), nil
				if len(rule.CycleAdjustments) > 0 {
					return singleton.Localizer.ErrorT("unsupported rule type")
				}
				if err := validateCycleAdjustments(c, r.GetUserID(), rule); err != nil {
					return err
				}

func validateCycleAdjustments(c *gin.Context, owner uint64, rule *model.Rule) error {
	if len(rule.CycleAdjustments) == 0 {
		return nil
	}
	start := rule.GetTransferDurationStart()
	for id, adjustment := range rule.CycleAdjustments {
		if adjustment.Bytes == 0 || (!adjustment.PeriodStart.IsZero() && adjustment.PeriodStart.Before(start)) {
			delete(rule.CycleAdjustments, id)
			continue
		}
		if adjustment.Bytes < -model.MaxCycleAdjustmentBytes || adjustment.Bytes > model.MaxCycleAdjustmentBytes || adjustment.PeriodStart.After(start) {
			return singleton.Localizer.ErrorT("invalid rule thresholds")
		}
		server, ok := singleton.ServerShared.Get(id)
		if !ok || server == nil || !server.HasPermission(c) ||
			(server.GetUserID() != owner && (model.OwnerIsAdminLookup == nil || !model.OwnerIsAdminLookup(owner))) {
			return singleton.Localizer.ErrorT("permission denied")
		}
		if rule.Ignore[id] != (rule.Cover == model.RuleCoverIgnoreAll) 
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	"github.com/jinzhu/copier"
	singleton.AlertsLock.RLock()
	defer singleton.AlertsLock.RUnlock()

	var ar []*model.AlertRule
	if err := copier.Copy(&ar, &singleton.Alerts); err != nil {
		return nil, err
	}
	return ar, nil
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3bd7853e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T03:50:01.637Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797911401637",
    "title": "add dynamic service groups, traffic adjustments and HTTPS certificate reloads /",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nezhahq/nezha",
    "source_uri": "https://github.com/nezhahq/nezha",
    "source_version": "HEAD",
    "content_hash": "741e39a91336280326f7c747dbfeb38f46e860b4306bcbe1fce34bd20b49fc2b"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-22T03:50:01.637Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "8bf982f08793282954b4dd26e7fba63d49cb3afbd2f323ac7e7ad67fb20ea4ea"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
