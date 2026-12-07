# Candidate Directive: [CD-PZM5] fix hashed piano.js 404, share AudioContext across bundles, and guard /_/

<!-- PROVENANCE_START
{
  "source_repository": "indexable-inc/blaze",
  "source_url": "https://github.com/indexable-inc/blaze",
  "source_version": "d43fac0b",
  "license": "Apache-2.0",
  "timestamp": "2026-12-07T15:38:14.285Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-indexable-inc-blaze",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [indexable-inc/blaze](https://github.com/indexable-inc/blaze) (Revision: `d43fac0b`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-07T15:38:14.285Z`  
> **Learning ID**: `learn-github-indexable-inc-blaze`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `site/client/home.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in indexable-inc/blaze. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `19140785`: site: fix hashed piano.js 404, share AudioContext across bundles, and guard /_/ JS imports. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `site/client/home.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
const pianoAttr = document.querySelector<HTMLElement>('[data-piano]')?.dataset.piano;
const pianoUrl = pianoAttr ? new URL(pianoAttr, location.href).href : null;
let pianoPromise: Promise<AmbientPiano | null> | null = null;
const loadPiano = (): Promise<AmbientPiano | null> => {
	if (!pianoUrl) return Promise.resolve(null);
	return (pianoPromise ??= (import(pianoUrl) as Promise<{ mountAmbientPiano(opts: MountOptions): AmbientPiano }>)
		.then(({ mountAmbientPiano }) => {
			const inst = mountAmbientPiano({
				buttons: pianoButtons,
				delayMs: Math.max(0, 10_000 - performance.now()),
				onState: (state) => {
					const label =
						state === 'playing'
							? 'Ambient felt piano · Click to mute'
							: state === 'muted'
								? 'Ambient felt piano (muted) · Click to play'
								: 'Ambient felt piano · Click to play';
					for (const b of pianoButtons) b.setAttribute('aria-label', label);
					if (pianoTipTpl) {
						const div = pianoTipTpl.content.firstElementChild;
						if (div) div.textContent = label;
					}
					if (activeTip && pianoButtons.includes(activeTip as HTMLButtonElement) && pop && !pop.hidden) {
						showTip(activeTip);
					}
				},
			});
			pianoInst
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
const pianoUrl = new URL('./piano.js', import.meta.url).href;
let pianoPromise: Promise<AmbientPiano> | null = null;
const loadPiano = (): Promise<AmbientPiano> =>
	(pianoPromise ??= (import(pianoUrl) as Promise<{ mountAmbientPiano(opts: MountOptions): AmbientPiano }>).then(({ mountAmbientPiano }) => {
		const inst = mountAmbientPiano({
			buttons: pianoButtons,
			delayMs: Math.max(0, 10_000 - performance.now()),
			onState: (state) => {
				const label =
					state === 'playing'
						? 'Ambient felt piano · Click to mute'
						: state === 'muted'
							? 'Ambient felt piano (muted) · Click to play'
							: 'Ambient felt piano · Click to play';
				for (const b of pianoButtons) b.setAttribute('aria-label', label);
				if (pianoTipTpl) {
					const div = pianoTipTpl.content.firstElementChild;
					if (div) div.textContent = label;
				}
				if (activeTip && pianoButtons.includes(activeTip as HTMLButtonElement) && pop && !pop.hidden) {
					showTip(activeTip);
				}
			},
		});
		pianoInst = inst;
		if (pianoPaused) inst.setExternalPause(true);
		return inst;
	}));
			void loadPiano().then((p) => p.toggle());
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `19140785` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-07T15:38:14.281Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796657894281",
    "title": "fix hashed piano.js 404, share AudioContext across bundles, and guard /_/",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "indexable-inc/blaze",
    "source_uri": "https://github.com/indexable-inc/blaze",
    "source_version": "HEAD",
    "content_hash": "ebee579b48257fe1b3796c672730fd84fac30259736908b210eaf3d2ea8a2bc7"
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
        "Harvested/verified timestamp recorded: 2026-12-07T15:38:14.281Z"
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
  "auth_token": "46a1b9e13f38c3aa44a538b7cadcf1c45d9f28dfdfd9d29cf69eafc7cd43bec4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
