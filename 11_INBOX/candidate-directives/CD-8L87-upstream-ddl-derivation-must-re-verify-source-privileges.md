# Candidate Directive: [CD-8L87] Upstream DDL Derivation Must Re-Verify Source Privileges

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs/risingwave",
  "source_url": "https://github.com/risingwavelabs/risingwave",
  "source_version": "a3bb7bbb",
  "license": "Apache-2.0",
  "timestamp": "2026-12-04T11:49:44.695Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-risingwavelabs-risingwave",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave) (Revision: `a3bb7bbb`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-04T11:49:44.695Z`  
> **Learning ID**: `learn-github-risingwavelabs-risingwave`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        }
        
        self.build_alter_plan(ctx, table)
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Resolving dependencies by name/ID without asserting access permissions
pub fn plan_create_table_vulnerable(&self, ctx: &PlanContext, src_name: &str) -> PlanRef {
    // Anti-pattern: Only checks if the current user can create tables in the destination schema
    self.check_schema_owner(ctx.current_schema());
    
    // Bypass: Resolving source without AclMode::Select check
    let source = self.catalog.get_source(src_name).unwrap();
    PlanRef::new_cdc_table(source) 
}
```

**VERIFICATION METHOD**:
Execute deterministic permission regression tests in an integration harness:
```sql
-- Step 1: Create source as superuser
CREATE SOURCE cdc_secret WITH (connector = 'postgres-cdc', ...);
REVOKE ALL ON SOURCE cdc_secret FROM public;

-- Step 2: Switch to unprivileged user possessing only schema create rights
SET ROLE unprivileged_worker;
-- Verification assertion: Must fail with permission denied
CREATE TABLE stolen_cdc FROM cdc_secret; -- MUST return ERR: permission denied for source

-- Step 3: Grant and verify success
SET ROLE superuser;
GRANT SELECT ON SOURCE cdc_secret TO unprivileged_worker;
SET ROLE unprivileged_worker;
CREATE TABLE stolen_cdc FROM cdc_secret; -- MUST succeed

-- Step 4: Revoke and verify ALTER TABLE rejection
SET ROLE superuser;
REVOKE SELECT ON SOURCE cdc_secret FROM unprivileged_worker;
SET ROLE unprivileged_worker;
ALTER TABLE stolen_cdc ADD COLUMN extra_field INT; -- MUST return ERR: permission denied
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T11:49:44.694Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796384984694",
    "title": "Upstream DDL Derivation Must Re-Verify Source Privileges",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "risingwavelabs/risingwave",
    "source_uri": "https://github.com/risingwavelabs/risingwave",
    "source_version": "HEAD",
    "content_hash": "1587ebfa7c9a3c75ff04032523338a7c1b911aadacd9a57c1b11b71619474c0b"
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
        "Harvested/verified timestamp recorded: 2026-12-04T11:49:44.694Z"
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
  "auth_token": "3e621467cc75d05571494a530874116c081ab99e170e526dc0d56b627d31d1f5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
