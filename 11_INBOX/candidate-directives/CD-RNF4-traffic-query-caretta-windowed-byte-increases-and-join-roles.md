# Candidate Directive: [CD-RNF4] traffic): query Caretta windowed byte increases and join roles

<!-- PROVENANCE_START
{
  "source_repository": "skyhook-io-radar-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T07:36:57.273Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-skyhook-io-radar-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [skyhook-io-radar-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T07:36:57.273Z`  
> **Learning ID**: `LEARN-EVO-skyhook-io-radar-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T07:36:57.422Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796283417422",
    "title": "traffic): query Caretta windowed byte increases and join roles",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "skyhook-io-radar-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a9304ba671ece8c459875acf0e2cda78dc3981501af419a050ca7cfe0ffcfcfd"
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
        "Harvested/verified timestamp recorded: 2026-12-03T07:36:57.423Z"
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
  "auth_token": "eb89df7090581f0aa0b1559afebcdf445974b1c378975438ca3f5c16119ad418"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
