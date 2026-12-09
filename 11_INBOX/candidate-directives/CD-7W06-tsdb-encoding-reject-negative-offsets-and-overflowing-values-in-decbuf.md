# Candidate Directive: [CD-7W06] tsdb/encoding: reject negative offsets and overflowing values in Decbuf

<!-- PROVENANCE_START
{
  "source_repository": "prometheus/prometheus",
  "source_url": "https://github.com/prometheus/prometheus",
  "source_version": "a215d6e2",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T17:19:28.710Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-prometheus-prometheus",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [prometheus/prometheus](https://github.com/prometheus/prometheus) (Revision: `a215d6e2`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T17:19:28.710Z`  
> **Learning ID**: `learn-github-prometheus-prometheus`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tsdb/encoding/encoding.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in prometheus/prometheus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `24bcfb23`: tsdb/encoding: reject negative offsets and overflowing values in Decbuf. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `tsdb/encoding/encoding.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	bsLen := bs.Len()
	// Need at least a 4-byte length prefix and a 4-byte trailing checksum.
	if off < 0 || bsLen < 8 || off > bsLen-8 {
	l := binary.BigEndian.Uint32(b)
	maxLen := bsLen - off - 8
	if uint64(l) > uint64(maxLen) {
	b = bs.Range(off+4, off+4+int(l)+4)
	bsLen := bs.Len()
	if off < 0 || bsLen < binary.MaxVarintLen32 || off > bsLen-binary.MaxVarintLen32 {
	maxLen := bsLen - off - n - 4
	if maxLen < 0 || l > uint64(maxLen) {
	if length < 0 || bs.Len() < length {
func (d *Decbuf) Uvarint() int     { return int(d.Uvarint64()) }
func (d *Decbuf) Be32int() int     { return int(d.Be32()) }
func (d *Decbuf) Be64int64() int64 { return int64(d.Be64()) }

func (d *Decbuf) Uvarint32() uint32 {
	v := d.Uvarint64()
	if v > math.MaxUint32 {
		d.E = ErrInvalidSize
		return 0
	}
	return uint32(v)
}
	if d.E != nil {
		return
	}
	if l < 0 || len(d.B) < l {
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	if bs.Len() < off+4 {
	l := int(binary.BigEndian.Uint32(b))
	if bs.Len() < off+4+l+4 {
	b = bs.Range(off+4, off+4+l+4)
	if bs.Len() < off+binary.MaxVarintLen32 {
	if bs.Len() < off+n+int(l)+4 {
	if bs.Len() < length {
func (d *Decbuf) Uvarint() int      { return int(d.Uvarint64()) }
func (d *Decbuf) Uvarint32() uint32 { return uint32(d.Uvarint64()) }
func (d *Decbuf) Be32int() int      { return int(d.Be32()) }
func (d *Decbuf) Be64int64() int64  { return int64(d.Be64()) }
	if len(d.B) < l {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `24bcfb23` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T17:19:28.708Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796836768708",
    "title": "tsdb/encoding: reject negative offsets and overflowing values in Decbuf",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "prometheus/prometheus",
    "source_uri": "https://github.com/prometheus/prometheus",
    "source_version": "HEAD",
    "content_hash": "694302c7a0ca423b975896e90964651bac3f35fdd6a344ea8c293fe6534f6845"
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
        "Harvested/verified timestamp recorded: 2026-12-09T17:19:28.708Z"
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
  "auth_token": "b697b37df47da7210008d27906a4bb2247a7a203b2c5b1612cbbbe240683a489"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
