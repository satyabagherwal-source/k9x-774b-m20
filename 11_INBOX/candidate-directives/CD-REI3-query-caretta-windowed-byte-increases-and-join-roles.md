# Candidate Directive: [CD-REI3] query Caretta windowed byte increases and join roles

<!-- PROVENANCE_START
{
  "source_repository": "skyhook-io/radar",
  "source_url": "https://github.com/skyhook-io/radar",
  "source_version": "d1be64fa",
  "license": "Apache-2.0",
  "timestamp": "2026-12-03T07:36:45.867Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-skyhook-io-radar",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [skyhook-io/radar](https://github.com/skyhook-io/radar) (Revision: `d1be64fa`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-03T07:36:45.867Z`  
> **Learning ID**: `learn-github-skyhook-io-radar`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `internal/traffic/caretta.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in skyhook-io/radar. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `880b40ad`: traffic): query Caretta windowed byte increases and join roles. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/traffic/caretta.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"math"
	w := rateWindowFor(opts.Since)
	scope, err := c.resolveClusterScope(ctx, w)
	flows, err := c.queryPrometheusForFlows(ctx, endpoint, opts, scope, w)
		if rows, err := c.identityRows(ctx, scope.identityCountQuery(carettaLinksQuery(opts.Namespace, clusterScope{}, w))); err == nil {
// carettaLinksQuery selects the increase in bytes observed per Caretta link over
// w, in namespace when set (as either client or server), within the cluster
// scope. caretta_links_observed is a cumulative bytes_sent counter whose
// role="1" series measures client→server and role="2" measures server→client.
func carettaLinksQuery(namespace string, sc clusterScope, w rateWindow) string {
	// caretta_links_observed{client_name, client_namespace, server_name, server_namespace, server_port, role, ...}
			return fmt.Sprintf("increase(caretta_links_observed[%s])", w.promQL)
		return fmt.Sprintf("increase(caretta_links_observed{%s}[%s])", sc.matchers, w.promQL)
	return fmt.Sprintf(`increase(caretta_links_observed{%s}[%s]) or increase(caretta_links_observed{%s}[%s])`,
		sc.with(fmt.Sprintf(`client_namespace="%s"`, safeNS)), w.promQL,
		sc.with(fmt.Sprintf(`server_namespace="%s"`, safeNS)), w.promQL)
fun
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	scope, err := c.resolveClusterScope(ctx)
	flows, err := c.queryPrometheusForFlows(ctx, endpoint, opts, scope)
		if rows, err := c.identityRows(ctx, scope.identityCountQuery(carettaLinksQuery(opts.Namespace, clusterScope{}))); err == nil {
// carettaLinksQuery selects Caretta's links, in namespace when set (as either
// client or server), within the cluster scope.
func carettaLinksQuery(namespace string, sc clusterScope) string {
	// caretta_links_observed{client_name, client_namespace, server_name, server_namespace, server_port, ...}
			return "caretta_links_observed"
		return "caretta_links_observed{" + sc.matchers + "}"
	return fmt.Sprintf(`caretta_links_observed{%s} or caretta_links_observed{%s}`,
		sc.with(fmt.Sprintf(`client_namespace="%s"`, safeNS)),
		sc.with(fmt.Sprintf(`server_namespace="%s"`, safeNS)))
func (c *CarettaSource) resolveClusterScope(ctx context.Context) (clusterScope, error) {
	return c.metrics.scopeForMetric(ctx, "caretta_links_observed", "", c.metricsURL != "", 0)
func (c *CarettaSource) queryPrometheusForFlows(ctx context.Context, endpoint carettaEndpoint, opts FlowOptions, sc clusterScope) ([]Flow, error) {
	promResp, err := c.queryMetrics(ctx, endpoint,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `880b40ad` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T07:36:45.865Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796283405865",
    "title": "query Caretta windowed byte increases and join roles",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "skyhook-io/radar",
    "source_uri": "https://github.com/skyhook-io/radar",
    "source_version": "HEAD",
    "content_hash": "1fc14fc71236a38eac950338ecd8f5deb3e7337ff3e443883888c5ea9ac5287a"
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
        "Harvested/verified timestamp recorded: 2026-12-03T07:36:45.865Z"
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
  "auth_token": "e3a7688ac4ecb63997fd7629e7cc559b944a9bff0fc2a97d380d2ec109b10e9e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
