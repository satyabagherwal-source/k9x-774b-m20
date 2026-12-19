# Candidate Directive: [CD-Y43E] Multi-Phase Zero-Downtime TLS State Machine Invariant

<!-- PROVENANCE_START
{
  "source_repository": "tuist-tuist-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T10:00:40.806Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tuist-tuist-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tuist-tuist-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T10:00:40.806Z`  
> **Learning ID**: `LEARN-EVO-tuist-tuist-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When transitioning stateful clustered services (Distributed Erlang, Valkey, ClickHouse) from plaintext to mandatory mutual TLS, the deployment pipeline MUST traverse a staged, strictly monotone 4-state transition graph (`off` -> `accept`/`serve` -> `on`/`use` -> `only`). Skipping intermediate states or jumping across non-adjacent nodes in the state graph MUST be blocked at chart compilation/template validation time.

**WHY**:
In a distributed mesh (e.g., Erlang nodes running Distributed Mnesia or ClickHouse Keeper consensus), flipping directly from plaintext (`off`) to mutual TLS (`only`) causes rolling restart partitions: newly initialized TLS pods cannot communicate with un-migrated plaintext pods, destroying cluster quorum, triggering split-brain scenarios, and failing health probes.

**WHEN TO APPLY**:
Kubernetes Helm charts, Terraform configurations, or internal orchestration tooling managing stateful distributed systems upgrading network protocol encryption.

**VERIFIED IMPLEMENTATION PATTERN**:
```yaml
{{/* Helm Engine Staged Transition Validator */}}
{{- define "tuist.stagedModeGuard" -}}
  {{- $root := .root -}}
  {{- $modes := .modes -}} {{/* e.g., ["off", "accept", "on", "only"] */}}
  {{- $targetMode := .mode -}}
  {{- $annotationKey := .annotation -}}
  {{- $allowJump := .allowJump | default false -}}

  {{- if not $allowJump -}}
    {{- $livePodAnnotations := (lookup "apps/v1" "Deployment" $root.Release.Namespace (include "tuist.componentName" (dict "root" $root "component" "server"))).spec.template.metadata.annotations | default dict -}}
    {{- $liveMode := get $livePodAnnotations $annotationKey | default "off" -}}

    {{- $liveIndex := -1 -}}
    {{- $targetIndex := -1 -}}
    {{- range $i, $m := $modes -}}
      {{- if eq $m $liveMode }}{{ $liveIndex = $i }}{{ end -}}
      {{- if eq $m $targetMode }}{{ $targetIndex = $i }}{{ end -}}
    {{- end -}}

    {{- if or (eq $liveIndex -1) (eq $targetIndex -1) -}}
      {{- fail (printf "Invariant Violation: Unknown TLS mode configuration. Live: %s, Target: %s" $liveMode $targetMode) -}}
    {{- end -}}

    {{- $stepDiff := sub $targetIndex $liveIndex -}}
    {{- /* Enforce that transition step magnitude MUST NOT exceed 1 */}}
    {{- if or (gt $stepDiff 1) (lt $stepDiff -1) -}}
      {{- fail (printf "Illegal State Machine Transition: Moving from %q to %q violates staged invariant. Max step is 1. Traverse: %s" $liveMode $targetMode (join " -> " $modes)) -}}
    {{- end -}}
  {{- end -}}
{{- end -}}
```

**NEGATIVE CONSTRAINT**:
```yaml
# ANTI-PATTERN: Direct boolean toggle or single-step encryption flag
env:
  - name: ENABLE_TLS
    value: "true" # DANGEROUS: Forces immediate dual-sided TLS; breaks mid-rollout clusters!

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T10:00:41.017Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797674441017",
    "title": "Multi-Phase Zero-Downtime TLS State Machine Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tuist-tuist-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e71c844c73a5a9cb87406adf84587dded219f419b046efbe061e0309eb48d502"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-19T10:00:41.017Z"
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
  "auth_token": "75d313b76059b2ed5f8687e5e48a81e5f701e6b03e86cabac9fd21abecda2333"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
