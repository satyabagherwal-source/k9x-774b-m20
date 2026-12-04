# Candidate Directive: [CD-CYHX] Upstream DDL Derivation Must Re-Verify Source Privileges

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs-risingwave-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T11:53:08.366Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-risingwavelabs-risingwave-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs-risingwave-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T11:53:08.366Z`  
> **Learning ID**: `LEARN-EVO-risingwavelabs-risingwave-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
Whenever a relational schema object is derived or materialized from another object (such as `CREATE TABLE ... FROM <source>`, `CREATE MATERIALIZED VIEW ... AS SELECT`, or `ALTER TABLE ...` schema rebuilds), the query planner MUST verify source access privileges (`AclMode::Select`) across all referenced upstream objects, NOT just creation privileges (`AclMode::Create`) on the target database or schema.

**WHY**:
Failing to re-check read privileges on the originating object creates a severe privilege escalation vulnerability: an unprivileged user possessing only table creation rights in a sandbox schema can steal, aggregate, or exfiltrate private CDC streaming data from internal or sensitive sources by simply binding a new derived table to that source.

**WHEN TO APPLY**:
All SQL compilers, streaming query planners, schema migration tools, and catalog managers where objects inherit or ingest schemas/data from existing persistent catalogs or data stream connections.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified Planner Pattern for DDL Source Resolution
impl FrontendCatalogPlanner {
    pub fn plan_create_table_from_source(
        &self,
        ctx: &mut PlanContext,
        target_schema_id: SchemaId,
        source_name: &str,
    ) -> Result<PlanRef> {
        let user = ctx.session_ctx().user_info();
        
        // 1. Verify target creation privilege
        self.check_privilege(user, target_schema_id, AclMode::Create)?;
        
        // 2. Resolve source catalog metadata
        let source = self.catalog().get_source_by_name(source_name)?;
        
        // 3. MANDATORY SECURITY INVARIANT: Verify explicit read/select privilege on the source
        self.check_privilege(user, source.id(), AclMode::Select)
            .map_err(|_| PermissionDenied(format!(
                "permission denied for source: user {} lacks SELECT privilege on {}",
                user.name, source_name
            )))?;
            
        // 4. Construct execution plan
        self.build_source_table_plan(ctx, source)
    }

    pub fn plan_alter_table_rebuild(
        &self,
        ctx: &mut PlanContext,
        table_id: TableId,
    ) -> Result<PlanRef> {
        let user = ctx.session_ctx().user_info();
        let table = self.catalog().get_table_by_id(table_id)?;
        
        // Table rebuild paths (ALTER TABLE ADD COLUMN / REFRESH) must re-verify upstream source ACL
        if let Some(source_id) = table.associated_source_id() {
            self.check_privilege(user, source_id, AclMode::Select)?;

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T11:53:08.517Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796385188517",
    "title": "Upstream DDL Derivation Must Re-Verify Source Privileges",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "risingwavelabs-risingwave-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "082eeb9decb95b5c6cc467380fc9c2df8187f65616b8ed0a32efa22305c02a63"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-04T11:53:08.517Z"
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
  "auth_token": "4a890e1d7fb6d04276c7f92d6b92002c6ae828548b4b389e5f0ca523196b1ef2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
