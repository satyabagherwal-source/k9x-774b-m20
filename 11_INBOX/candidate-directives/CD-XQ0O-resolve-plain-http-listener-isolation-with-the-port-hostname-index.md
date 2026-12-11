# Candidate Directive: [CD-XQ0O] resolve plain HTTP listener isolation with the port hostname index

<!-- PROVENANCE_START
{
  "source_repository": "kgateway-dev/kgateway",
  "source_url": "https://github.com/kgateway-dev/kgateway",
  "source_version": "90fb51d0",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T10:15:00.600Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kgateway-dev-kgateway",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kgateway-dev/kgateway](https://github.com/kgateway-dev/kgateway) (Revision: `90fb51d0`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T10:15:00.600Z`  
> **Learning ID**: `learn-github-kgateway-dev-kgateway`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pkg/kgateway/translator/listener/gateway_listener_translator.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kgateway-dev/kgateway. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `263f5e4f`: listener): resolve plain HTTP listener isolation with the port hostname index. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/kgateway/translator/listener/gateway_listener_translator.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	merged.sniListeners = append(merged.sniListeners, portListener{name: mfc.gatewayListenerName, listener: listener})
	merged.sniListeners = append(merged.sniListeners, portListener{
// portListener is a Gateway listener of a port that it shares with other
// listeners by hostname: the HTTP listeners of a port, or its HTTPS and TLS
// listeners.
type portListener struct {
func (l portListener) hostname() string {
// portHostnames indexes the Gateway listeners that share a port by hostname,
// to answer which listener a hostname belongs to under listener
	byHostname map[string]*portListener
func newPortHostnames(listeners []portListener) *portHostnames {
		byHostname:   make(map[string]*portListener, len(listeners)),
func (p *portHostnames) owner(hostname string) *portListener {
// ownedHostnames returns the route hostnames of the listener that it serves
// under listener isolation: those that do not belong to a more specific
// listener of the port.
func (p *portHostnames) ownedHostnames(listener ir.Listener, routeHostnames []string) []string {
	owned := make([]string, 0, len(routeHostnames))
	for _, hostname := range routeHostnames {
		if !p.ownedByMoreSpecificListener(listener, hos
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
		attachedPolicies:    listener.AttachedPolicies,
	merged.sniListeners = append(merged.sniListeners, sniListener{name: mfc.gatewayListenerName, listener: listener})
	merged.sniListeners = append(merged.sniListeners, sniListener{
// sniListener is an HTTPS or TLS Gateway listener of a port. Its hostname selects
// its filter chains by SNI.
type sniListener struct {
func (l sniListener) hostname() string {
// portHostnames indexes the HTTPS and TLS Gateway listeners of a port by
// hostname, to answer which listener a hostname belongs to under listener
	byHostname map[string]*sniListener
func newPortHostnames(listeners []sniListener) *portHostnames {
		byHostname:   make(map[string]*sniListener, len(listeners)),
func (p *portHostnames) owner(hostname string) *sniListener {
func rej
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `263f5e4f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T10:15:00.597Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796984100597",
    "title": "resolve plain HTTP listener isolation with the port hostname index",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kgateway-dev/kgateway",
    "source_uri": "https://github.com/kgateway-dev/kgateway",
    "source_version": "HEAD",
    "content_hash": "3229174aee8d9d28a49103e1c540fb64b7152a3f9aeed6c8c855c8d0443ecf52"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T10:15:00.597Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "cc1800a3b77184124b2efa3a931c446fb8e8edca4666f21b82edb3207c869c62"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
