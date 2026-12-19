# Candidate Directive: [CD-X2NT] Multi-Phase Zero-Downtime TLS State Machine Invariant

<!-- PROVENANCE_START
{
  "source_repository": "tuist/tuist",
  "source_url": "https://github.com/tuist/tuist",
  "source_version": "216384e6",
  "license": "NOASSERTION",
  "timestamp": "2026-12-19T09:59:52.505Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tuist-tuist",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tuist/tuist](https://github.com/tuist/tuist) (Revision: `216384e6`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-19T09:59:52.505Z`  
> **Learning ID**: `learn-github-tuist-tuist`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```

**VERIFICATION METHOD**:
Run automated Helm template tests verifying rejection of invalid jumps:
```bash
helm template test-release infra/helm/tuist \
  --set server.cluster.tls.mode=only \
  --set server.cluster.tls.allowModeJump=false \
  # MUST fail with: "Illegal State Machine Transition: Moving from 'off' to 'only' violates staged invariant"
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:59:52.504Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797674392504",
    "title": "Multi-Phase Zero-Downtime TLS State Machine Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tuist/tuist",
    "source_uri": "https://github.com/tuist/tuist",
    "source_version": "HEAD",
    "content_hash": "0779afe329e210e39c0416590b84c594abb614b442a8efee9a1c13e26e81127d"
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:59:52.504Z"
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
  "auth_token": "e320ff18b929c6de64f929bf0ed6c8a21d5175cfaa21ac072b884b4cd937fb38"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
