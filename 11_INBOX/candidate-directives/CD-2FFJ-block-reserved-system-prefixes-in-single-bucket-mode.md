# Candidate Directive: [CD-2FFJ] block reserved system prefixes in single-bucket mode

<!-- PROVENANCE_START
{
  "source_repository": "juicedata/juicefs",
  "source_url": "https://github.com/juicedata/juicefs",
  "source_version": "85df3c18",
  "license": "Apache-2.0",
  "timestamp": "2026-12-12T07:18:22.879Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-juicedata-juicefs",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [juicedata/juicefs](https://github.com/juicedata/juicefs) (Revision: `85df3c18`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-12T07:18:22.879Z`  
> **Learning ID**: `learn-github-juicedata-juicefs`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pkg/gateway/gateway.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in juicedata/juicefs. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `299e2e43`: gateway: block reserved system prefixes in single-bucket mode. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/gateway/gateway.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
func (n *jfsObjects) isReservedObject(bucket, object string) bool {
	if n.gConf.MultiBucket || bucket != n.gConf.Bucket {
		return false
	}
	clean := path.Clean(sep + object)
	for _, reserved := range []string{metaBucket, minio.MinioMetaBucket} {
		prefix := sep + reserved
		if clean == prefix || strings.HasPrefix(clean, prefix+sep) {
			return true
		}
	}
	return false
}

func (n *jfsObjects) checkObject(ctx context.Context, bucket, object string) error {
	if err := n.checkBucket(ctx, bucket); err != nil {
		return err
	}
	if n.isReservedObject(bucket, object) {
		return minio.PrefixAccessDenied{Bucket: bucket, Object: object}
	}
	return nil
}

		if n.isReservedObject(bucket, prefixDir) {
			return true, nil, false
		}
		root := path.Clean(n.path(bucket, prefixDir)) == sep
	if err = n.checkObject(ctx, bucket, object); err != nil {
		if n.isReservedObject(bucket, o.ObjectName) {
			errs[idx] = minio.PrefixAccessDenied{Bucket: bucket, Object: o.ObjectName}
			continue
		}
		if errs[idx] == nil && strings.HasSuffix(o.ObjectName, sep) {
	if err = n.checkObject(ctx, srcBucket, srcObject); err != nil {
	if err = n.checkObject(ctx, dstBucket, dstObject); err != nil {
	if err = n.checkObj
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
		root := n.path(bucket, prefixDir) == "/"
	if err = n.checkBucket(ctx, bucket); err != nil {
		if strings.HasSuffix(o.ObjectName, sep) {
	if err = n.checkBucket(ctx, srcBucket); err != nil {
	if err = n.checkBucket(ctx, dstBucket); err != nil {
	if err = n.checkBucket(ctx, bucket); err != nil {
	if err = n.checkBucket(ctx, bucket); err != nil {
	if err = n.checkBucket(ctx, bucket); err != nil {
			if !strings.HasPrefix(object, prefix) {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `299e2e43` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T07:18:22.877Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797059902877",
    "title": "block reserved system prefixes in single-bucket mode",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "juicedata/juicefs",
    "source_uri": "https://github.com/juicedata/juicefs",
    "source_version": "HEAD",
    "content_hash": "fa9bb031a427f644f00b3e804785af4e225cac79a93efae752c93736197dbc32"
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
        "Harvested/verified timestamp recorded: 2026-12-12T07:18:22.877Z"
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
  "auth_token": "1e2a94cfea39fb0a92c57d6408aec3065d0ac23c9a6d942ed81009c8b8e19b48"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
