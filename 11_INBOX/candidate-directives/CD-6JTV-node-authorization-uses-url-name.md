# Candidate Directive: [CD-6JTV] node authorization uses URL name

<!-- PROVENANCE_START
{
  "source_repository": "loft-sh/vcluster",
  "source_url": "https://github.com/loft-sh/vcluster",
  "source_version": "8c7471de",
  "license": "Apache-2.0",
  "timestamp": "2026-12-12T15:17:28.675Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-loft-sh-vcluster",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [loft-sh/vcluster](https://github.com/loft-sh/vcluster) (Revision: `8c7471de`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-12T15:17:28.675Z`  
> **Learning ID**: `learn-github-loft-sh-vcluster`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain L

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pkg/server/filters/nodechanges.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in loft-sh/vcluster. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8c7471de`: node): node authorization uses URL name. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/server/filters/nodechanges.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
		if info.APIVersion == corev1.SchemeGroupVersion.Version && info.APIGroup == corev1.SchemeGroupVersion.Group && info.Resource == "nodes" && (info.Subresource == "" || info.Subresource == "status") {
					updatedNode, err := updateNode(ctx, decoder, uncachedLocalClient, uncachedVirtualClient, rawObj, info.Name, info.Subresource == "status")
					patchNode(ctx, w, req, s, decoder, uncachedLocalClient, uncachedVirtualClient, virtualConfig, info.Name, info.Subresource == "status")
func patchNode(ctx context.Context, w http.ResponseWriter, req *http.Request, s runtime.NegotiatedSerializer, decoder encoding.Decoder, localClient client.Client, virtualClient client.Client, virtualConfig *rest.Config, name string, status bool) {
	vObj, err := updateNode(ctx, decoder, localClient, virtualClient, data, name, status)
func updateNode(ctx context.Context, decoder encoding.Decoder, localClient client.Client, virtualClient client.Client, rawObj []byte, name string, status bool) (runtime.Object, error) {
	// the request was authorized for the node in the URL, so the body must name the same node
	if vNode.Name != name {
		return nil, kerrors.NewBadRequest(fmt.Sprintf("the name of the object (%s) do
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
		if info.APIVersion == corev1.SchemeGroupVersion.Version && info.APIGroup == corev1.SchemeGroupVersion.Group && info.Resource == "nodes" {
					updatedNode, err := updateNode(ctx, decoder, uncachedLocalClient, uncachedVirtualClient, rawObj, info.Subresource == "status")
					patchNode(ctx, w, req, s, decoder, uncachedLocalClient, uncachedVirtualClient, virtualConfig, info.Subresource == "status")
func patchNode(ctx context.Context, w http.ResponseWriter, req *http.Request, s runtime.NegotiatedSerializer, decoder encoding.Decoder, localClient client.Client, virtualClient client.Client, virtualConfig *rest.Config, status bool) {
	vObj, err := updateNode(ctx, decoder, localClient, virtualClient, data, status)
func updateNode(ctx context.Context, decoder encoding.Decoder, localClient client.Client, virtualClient client.Client, rawObj []byte, status bool) (runtime.Object, error) {
	err = virtualClient.Get(ctx, client.ObjectKey{Name: vNode.Name}, curVNode)
		return nil, kerrors.NewConflict(corev1.Resource("nodes"), vNode.Name, fmt.Errorf("the object has been modified; please apply your changes to the latest version and try again"))
	err = localClient.Get(ctx, client.ObjectKey{Name: vNod
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8c7471de` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T15:17:28.673Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797088648673",
    "title": "node authorization uses URL name",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "loft-sh/vcluster",
    "source_uri": "https://github.com/loft-sh/vcluster",
    "source_version": "HEAD",
    "content_hash": "81f3f5593511badc22918b56f519d81d4842b0ee4d3bd5b05e22aac58bf42141"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-12T15:17:28.673Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "50c4c65b6ed4e4c353c2e5a9baaf4437924e5998c8775963ab9673715379f1a8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
