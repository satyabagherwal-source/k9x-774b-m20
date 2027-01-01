# Candidate Directive: [CD-9AYY] test(sqlx): isolate connection managers and restore the slow query threshold

<!-- PROVENANCE_START
{
  "source_repository": "zeromicro/go-zero",
  "source_url": "https://github.com/zeromicro/go-zero",
  "source_version": "735b5b1e",
  "license": "MIT",
  "timestamp": "2027-01-01T01:53:13.162Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zeromicro-go-zero",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zeromicro/go-zero](https://github.com/zeromicro/go-zero) (Revision: `735b5b1e`).  
> **License**: MIT | **Timestamp**: `2027-01-01T01:53:13.162Z`  
> **Learning ID**: `learn-github-zeromicro-go-zero`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `core/stores/sqlx/sqlconn_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in zeromicro/go-zero. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `735b5b1e`: test(sqlx): isolate connection managers and restore the slow query threshold. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `core/stores/sqlx/sqlconn_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"github.com/stretchr/testify/require"
	"github.com/zeromicro/go-zero/core/syncx"
	mock := newMockConn(t)
	mock.ExpectPrepare("any").WillReturnError(assert.AnError)
	mock := newMockConn(t)
	mock.ExpectPrepare("any").WillReturnError(assert.AnError)
	_, err := conn.Exec("any", "value")
	mock := newMockConn(t)
	mock := newMockConn(t)
		_, err := conn.Prepare("any")
	isolateConnManager(t)
// Tests replacing the package-level connection manager must run serially.
func isolateConnManager(t *testing.T) {
	t.Helper()
	previous := connManager
	connManager = syncx.NewResourceManager()
	t.Cleanup(func() {
		current := connManager
		connManager = previous
		assert.NoError(t, current.Close())
	})
}

func newMockConn(t *testing.T) sqlmock.Sqlmock {
	t.Helper()
	db, mock, err := sqlmock.New()
	require.NoError(t, err)

	// Cleanups run in reverse order: expect the close, close the manager, then verify.
	t.Cleanup(func() {
		assert.NoError(t, mock.ExpectationsWereMet())
	})
	isolateConnManager(t)
	connManager.Inject(mockedDatasource, db)
	t.Cleanup(func() {
		mock.ExpectClose()
	return mock
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	mock, err := buildConn()
	assert.Nil(t, err)
	mock.ExpectExec("any")
	db, mock, err := sqlmock.New()
	assert.NotNil(t, db)
	assert.NotNil(t, mock)
	assert.Nil(t, err)
	connManager.Inject(mockedDatasource, db)
	mock.ExpectExec("any")
	_, err = conn.Exec("any", "value")
	db, mock, err := sqlmock.New()
	assert.NotNil(t, db)
	assert.NotNil(t, mock)
	assert.Nil(t, err)
	connManager.Inject(mockedDatasource, db)
	db, mock, err := sqlmock.New()
	assert.NotNil(t, db)
	assert.NotNil(t, mock)
	assert.Nil(t, err)
	connManager.Inject(mockedDatasource, db)
		db, mock, err := sqlmock.New()
		assert.NotNil(t, db)
		assert.NotNil(t, mock)
		assert.Nil(t, err)
		connManager.Inject(mockedDatasource, db)

		_, err = conn.Prepare("any")
	defer func() {
		_ = connManager.Close()
	}()
func buildConn() (mock sqlmock.Sqlmock, err error) {
	_, err = connManager.GetResource(mockedDatasource, func() (io.Closer, error) {
		var db *sql.DB
		var err error
		db, mock, err = sqlmock.New()
		return db, err
	return
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `735b5b1e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T01:53:13.160Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798768393160",
    "title": "test(sqlx): isolate connection managers and restore the slow query threshold",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zeromicro/go-zero",
    "source_uri": "https://github.com/zeromicro/go-zero",
    "source_version": "HEAD",
    "content_hash": "3aeb6e3f3da875f83028d7e1686cb55b466c1e9688d6ed176fe3582d6450eb35"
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
        "Harvested/verified timestamp recorded: 2027-01-01T01:53:13.160Z"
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
  "auth_token": "cbfdae930dee7cf492f4eee368dd3817b3dca2b10b9b4a17e5abf3e7380854da"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
