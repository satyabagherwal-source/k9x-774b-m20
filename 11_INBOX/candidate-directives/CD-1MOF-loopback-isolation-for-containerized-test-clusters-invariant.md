# Candidate Directive: [CD-1MOF] Loopback Isolation for Containerized Test Clusters Invariant

<!-- PROVENANCE_START
{
  "source_repository": "nginx/kubernetes-ingress",
  "source_url": "https://github.com/nginx/kubernetes-ingress",
  "source_version": "f1832325",
  "license": "Apache-2.0",
  "timestamp": "2026-12-22T08:30:27.087Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nginx-kubernetes-ingress",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nginx/kubernetes-ingress](https://github.com/nginx/kubernetes-ingress) (Revision: `f1832325`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-22T08:30:27.087Z`  
> **Learning ID**: `learn-github-nginx-kubernetes-ingress`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When spinning up local or CI test clusters (such as `kind` or `k3d`) with host port bindings on test runner nodes, the container runtime port mappings **MUST NOT** bind to wildcard interfaces (`0.0.0.0` or `::`). Port mappings **MUST** explicitly specify loopback binding (`127.0.0.1` and `::1`).

**WHY**:
Modern multi-tenant CI runners (e.g., Azure-hosted GitHub Actions runners) run background auxiliary proxies, telemetry sidecars, or network interceptors (e.g., `/opt/hca/outbound-proxy`) bound to secondary loopback addresses such as `127.0.0.2:443` or other interfaces. On Linux, a process binding to `0.0.0.0:443` attempts to capture `INADDR_ANY`. If another process has bound an individual IP within `127.0.0.0/8` on that port without `SO_REUSEPORT`, the wildcard bind fails with `EADDRINUSE` (`bind: address already in use`). Binding strictly to `127.0.0.1` avoids conflicting with secondary loopback bindings and eliminates flaky container startup failures.

**WHEN TO APPLY**:
Apply to all KinD configs, Docker Compose manifests, Vagrant environments, and automated CI test pipelines mapping host ports 80, 443, 8080, or standard ingress listening ports.

**VERIFIED IMPLEMENTATION PATTERN**:
```yaml
# Kind cluster configuration enforcing explicit loopback interface pinning
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  extraPortMappings:
  # Invariant: Explicitly bind to 127.0.0.1 instead of default 0.0.0.0
  - containerPort: 80
    hostPort: 80
    listenAddress: "127.0.0.1"
    protocol: TCP
  - containerPort: 443
    hostPort: 443
    listenAddress: "127.0.0.1"
    protocol: TCP
  - containerPort: 32345
    hostPort: 32345
    listenAddress: "127.0.0.1"
    protocol: TCP
```

**NEGATIVE CONSTRAINT**:
```yaml
# ANTI-PATTERN: Omitting listenAddress defaults to 0.0.0.0:hostPort
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
- role: control-plane
  extraPortMappings:
  # VIOLATION: Wildcard bind collides with 127.0.0.2 outbound proxies
  - containerPort: 443
    hostPort: 443
    protocol: TCP
```

**VERIFICATION METHOD**:
Add a CI linter script running `yamllint` with an ast-grep or yq check verifying that every entry under `extraPortMappings` contains `listenAddress: "127.0.0.1"`:
```bash
! yq eval '.nodes[].extraPortMappings[] | select(.listenAddress != "127.0.0.1")' tests/ci-files/ci-kind-config.yaml | grep -q "containerPort"
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T08:30:27.087Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797928227087",
    "title": "Loopback Isolation for Containerized Test Clusters Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nginx/kubernetes-ingress",
    "source_uri": "https://github.com/nginx/kubernetes-ingress",
    "source_version": "HEAD",
    "content_hash": "2210764d9c597a83402f39216a4aab0de709bf57ad95f941db86fae335915a0b"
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
        "Harvested/verified timestamp recorded: 2026-12-22T08:30:27.087Z"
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
  "auth_token": "f7f2340680d89ed94a3dda8f6c9da42cb35b11f50d5696dbf01da121ebc3a1fa"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
