# Candidate Directive: [CD-WAZ3] Invariant Separation of Static Format Strings and Dynamic Error Notes in K8s Event Recorders

<!-- PROVENANCE_START
{
  "source_repository": "rook/rook",
  "source_url": "https://github.com/rook/rook",
  "source_version": "ec3bb6e5",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T08:16:17.295Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rook-rook",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rook/rook](https://github.com/rook/rook) (Revision: `ec3bb6e5`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T08:16:17.295Z`  
> **Learning ID**: `learn-github-rook-rook`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**: 
When logging or recording Kubernetes events via `record.EventRecorder.Eventf(object, eventType, reason, messageFmt, args...)`, callers **MUST NEVER** pass pre-formatted strings containing user or system error messages directly into the `messageFmt` parameter. Callers **MUST** pass a static format string `"%s"` and supply the error message or pre-formatted text as a trailing variadic parameter.

**WHY**: 
Kubernetes event recorders evaluate `messageFmt` using Go's `fmt.Sprintf` semantics. If an error string originates from external sources—such as HTTP error responses, URI-encoded strings, JSON-encoded Ceph CLI output, or disk UUIDs containing literal percent signs (e.g., `"%20"`, `"%C"`, `"%s"`)—the format parser attempts to evaluate these characters as format verbs. Missing arguments cause `fmt.Sprintf` to emit error strings like `%!C(MISSING)` or crash format execution, corrupting operator status conditions and breaking automated downstream event scrapers.

**WHEN TO APPLY**: 
Any Golang subsystem using `client-go/tools/record`, `controller-runtime/pkg/recorder`, or logger abstractions (`zap.SugaredLogger.Infof`, `capnslog`) where error objects are converted to strings before emission.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// CORRECT: Dynamic error strings are isolated behind a static format specifier
func ReportReconcileFailure(recorder record.EventRecorder, obj runtime.Object, reason string, err error) {
    if err == nil {
        return
    }
    errorMsg := err.Error()
    // The format verb is strictly static; dynamic content is isolated as a variadic parameter
    recorder.Eventf(obj, corev1.EventTypeWarning, reason, "%s", errorMsg)
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Pre-formatted string passed directly to Eventf format argument
func BadReportReconcileFailure(recorder record.EventRecorder, obj runtime.Object, reason string, err error) {
    errorMsg := fmt.Sprintf("Failed to reconcile resource: %v", err)
    // If err contains "%20" or "%C" (e.g., from an S3 URL or hex disk ID),
    // Eventf treats %20 or %C as format verbs and mangles output to "%!C(MISSING)"
    recorder.Eventf(obj, corev1.EventTypeWarning, reason, errorMsg)
}
```

**VERIFICATION METHOD**:
Implement a static code analysis check (via custom `golangci-lint` analyzer or `go vet`) ensuring that the 4th argument of any method call matching `recorder.Eventf` is an untruncated string literal containing format verbs, matching the count of subsequent arguments:
```bash
go vet -vettool=$(which printf) ./...
```
Add unit tests supplying URLs with encoded percent signs (`https://rgw.storage.internal:8000/bucket?prefix=%20test%2F`) into error reconciliation paths to verify that `%!v(MISSING)` does not appear in recorded events.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:16:17.293Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797408977293",
    "title": "Invariant Separation of Static Format Strings and Dynamic Error Notes in K8s Event Recorders",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rook/rook",
    "source_uri": "https://github.com/rook/rook",
    "source_version": "HEAD",
    "content_hash": "b12994b2bbd4df167a932e5b8f16f520f505fa57fa2f2cb2c3ea782fcf9736e5"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:16:17.293Z"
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
  "auth_token": "e2ce6198cc597ce411bf5e6e63ea095ce958b6accd2981c7e5ad7e6026703965"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
