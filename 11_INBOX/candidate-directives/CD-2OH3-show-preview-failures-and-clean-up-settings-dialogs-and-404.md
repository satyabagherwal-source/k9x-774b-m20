# Candidate Directive: [CD-2OH3] show preview failures and clean up settings, dialogs and 404

<!-- PROVENANCE_START
{
  "source_repository": "anymorph-ai/morph-code",
  "source_url": "https://github.com/anymorph-ai/morph-code",
  "source_version": "52acd590",
  "license": "MIT",
  "timestamp": "2026-12-06T13:40:27.880Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-anymorph-ai-morph-code",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [anymorph-ai/morph-code](https://github.com/anymorph-ai/morph-code) (Revision: `52acd590`).  
> **License**: MIT | **Timestamp**: `2026-12-06T13:40:27.880Z`  
> **Learning ID**: `learn-github-anymorph-ai-morph-code`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `app/[project_id]/chat/page.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in anymorph-ai/morph-code. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `60a7c82b`: ui): show preview failures and clean up settings, dialogs and 404. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `app/[project_id]/chat/page.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import { useEffect, useState, useRef, useCallback, useMemo, useDeferredValue, type ChangeEvent, type KeyboardEvent, type UIEvent } from 'react';
import { notFound, useRouter, useSearchParams, useParams } from 'next/navigation';
  const [projectMissing, setProjectMissing] = useState(false);
  const [previewStartFailed, setPreviewStartFailed] = useState(false);
        console.error('API Error:', errorText);
          console.error('Deployment failed:', status);
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
import { useEffect, useState, useRef, useCallback, useMemo, useDeferredValue, type ChangeEvent, type CSSProperties, type KeyboardEvent, type UIEvent } from 'react';
import { useRouter, useSearchParams, useParams } from 'next/navigation';
// Claudable symbol rendered in the brand coral through a CSS mask
const BRAND_SYMBOL_STYLE: CSSProperties = {
  backgroundColor: '#DE7356',
  mask: 'url(/Symbol_white.png) no-repeat center/contain',
  WebkitMask: 'url(/Symbol_white.png) no-repeat center/contain',
};

const PREVIEW_GLOW =
  'radial-gradient(60% 50% at 50% 100%, rgba(222, 115, 86, 0.16) 0%, rgba(222, 115, 86, 0.06) 45%, rgba(222, 115, 86, 0) 75%)';

  const [previewInitializationMessage, setPreviewInitializationMessage] = useState('Starting development server...');
        console.error('❌ API Error:', errorText);
    console.log('🔍 Monitoring deployment:', depId);
    
          console.log('🔍 Deployment completed - no active deployment');

            console.log('🔍 Deployment complete! URL:', url);
        // Log only status changes
        if (status && status !== 'QUEUED') {
          console.log('🔍 Deployment status:', status);
        }
        
          console.error('�
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `60a7c82b` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T13:40:27.878Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796564427878",
    "title": "show preview failures and clean up settings, dialogs and 404",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "anymorph-ai/morph-code",
    "source_uri": "https://github.com/anymorph-ai/morph-code",
    "source_version": "HEAD",
    "content_hash": "25008d3e0c7baadaf02b0766d05169528730fbfe606ac23e40a82b4879bd0ff0"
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
        "Harvested/verified timestamp recorded: 2026-12-06T13:40:27.878Z"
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
  "auth_token": "bae1924bc6bc63cea0dc7d8f0456a3fee1e42d714c2411fab9c84fe9c0f47bd5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
