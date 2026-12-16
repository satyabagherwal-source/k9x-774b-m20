# Candidate Directive: [CD-T4OK] support Alipay hot reload and stabilize WeChat rebuilds

<!-- PROVENANCE_START
{
  "source_repository": "NervJS/taro",
  "source_url": "https://github.com/NervJS/taro",
  "source_version": "bbf6918d",
  "license": "NOASSERTION",
  "timestamp": "2026-12-16T14:45:43.796Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nervjs-taro",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NervJS/taro](https://github.com/NervJS/taro) (Revision: `bbf6918d`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-16T14:45:43.796Z`  
> **Learning ID**: `learn-github-nervjs-taro`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/taro-framework-react/src/runtime/connect.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NervJS/taro. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `55fb6a8f`: mini): support Alipay hot reload and stabilize WeChat rebuilds. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/taro-framework-react/src/runtime/connect.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import { CONTAINER, Current, document, getPageInstance, incrementId, injectPageInstance, PAGE_INIT, perf, removePageInstance } from '@tarojs/runtime'
  return (Page: ReactPageComponent & {
    // 支付宝热更新页面提供的订阅入口。
    __taroHotSubscribe?: (notify: () => void) => () => void
  }): React.ComponentClass<PageProps> => {
    let instance: Instance | null = null
    // 热替换不会触发原生 onUnload，须在新页面注册生命周期前解绑旧实例。
    const inject = (node: Instance | null) => {
      if (node) {
        injectPageInstance(node, id)
      } else if (Page.__taroHotSubscribe && instance && getPageInstance(id) === instance) {
        removePageInstance(id)
      }
      instance = node
    }
    class PageWrapper extends R.Component<PageProps, { hasError: boolean }> {
      private unsubscribeHotUpdate?: () => void

        // 错误边界已卸载热更新组件，由仍挂载的外层页面等待下一次更新。
        this.unsubscribeHotUpdate?.()
        this.unsubscribeHotUpdate = Page.__taroHotSubscribe?.(() => {
          this.unsubscribeHotUpdate?.()
          this.unsubscribeHotUpdate = undefined
          this.setState({ hasError: false })
        })
      }

      componentWillUnmount () {
        this.unsubscribeHotUpdate?.()
        if (Page.__taroHotSubscribe)
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
import { CONTAINER, Current, document, getPageInstance, incrementId, injectPageInstance, PAGE_INIT, perf } from '@tarojs/runtime'
  return (Page: ReactPageComponent): React.ComponentClass<PageProps> => {
    const inject = (node?: Instance) => node && injectPageInstance(node, id)
    return class PageWrapper extends R.Component<PageProps, { hasError: boolean }> {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `55fb6a8f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T14:45:43.794Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797432343794",
    "title": "support Alipay hot reload and stabilize WeChat rebuilds",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NervJS/taro",
    "source_uri": "https://github.com/NervJS/taro",
    "source_version": "HEAD",
    "content_hash": "edde04a6f0b39d8de968fe38dbc811ab2fc653582fc9d4ae474556152a0c9fde"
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
        "Harvested/verified timestamp recorded: 2026-12-16T14:45:43.794Z"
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
  "auth_token": "1c8f72bec7a16df7060aac35a203112bdbb33a403054f0b1458e9142e336c2bc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
