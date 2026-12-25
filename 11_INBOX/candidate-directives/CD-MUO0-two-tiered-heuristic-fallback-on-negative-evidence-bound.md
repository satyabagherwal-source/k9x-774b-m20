# Candidate Directive: [CD-MUO0] Two-Tiered Heuristic Fallback on Negative Evidence Bound

<!-- PROVENANCE_START
{
  "source_repository": "bee-san/Ciphey",
  "source_url": "https://github.com/bee-san/Ciphey",
  "source_version": "a949fd42",
  "license": "MIT",
  "timestamp": "2026-12-25T08:37:58.081Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-bee-san-ciphey",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bee-san/Ciphey](https://github.com/bee-san/Ciphey) (Revision: `a949fd42`).  
> **License**: MIT | **Timestamp**: `2026-12-25T08:37:58.081Z`  
> **Learning ID**: `learn-github-bee-san-ciphey`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When an optimization pipeline applies a greedy heuristic filter to prune a large candidate space to a $k$-element subset for expensive secondary refinement, the engine MUST NOT discard the remaining candidates if the empirical evidence metric of the top-ranked candidate falls below the baseline noise floor ($E < 0.0$). Instead, the system MUST conditionally trigger a full fallback refinement across the entire bounded candidate spectrum.

**WHY**:
Greedy statistical proxies (such as letter bigram frequencies or partial index of coincidence) exhibit high variance on short input texts ($N < 60$). When input text is short, an incorrect key candidate can easily outscore the ground-truth key during coarse bigram evaluation due to localized character clusters. In the Beaufort cipher analysis, letter pairs ranked the correct 6-letter key (`WINTER`, score $-23.6$) 5th out of 12 candidate key lengths, beneath three false keys. Because only the top 3 were refined with expensive quadgrams, the true key was pruned. By checking `keys.first().is_some_and(|k| k.evidence < 0.0)`, the engine detects that the top heuristic picks are indistinguishable from noise, triggering an exhaustive quadgram evaluation across all valid key lengths without penalizing execution time on long, unambiguous inputs.

**WHEN TO APPLY**:
Apply to all heuristic multi-stage search pipelines where:
- Primary pass uses a fast, low-order statistical approximation (e.g., bigrams, sketches, Bloom filters).
- Secondary pass executes an expensive, high-accuracy model (e.g., quadgrams, full parsing, deep neural verification).
- The input sample size is small enough that statistical noise can invert top-$k$ rankings.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub struct SearchCandidate {
    pub key_length: usize,
    pub rough_score: f64,
    pub evidence: f64,
}

pub fn search_bounded_candidates<FRefine>(
    min_len: usize,
    max_len: usize,
    default_top_k: usize,
    has_deterministic_anchor: bool,
    mut rough_rank: impl FnMut(usize) -> Vec<SearchCandidate>,
    mut refine_keys: FRefine,
) -> Vec<SearchCandidate>
where
    FRefine: FnMut(usize, usize) -> Vec<SearchCandidate>,
{
    // Step 1: Execute coarse ranking on the restricted top-k window
    let initial_k = if has_deterministic_anchor { max_len } else { default_top_k };
    let mut candidates = refine_keys(min_len, initial_k);

    // Step 2: Negative Evidence Bound Fallback.
    // If the highest-scoring candidate still has negative evidence,
    // the coarse heuristic failed to distinguish signal from noise.
    if !has_deterministic_anchor && candidates.first().is_some_and(|c| c.evidence < 0.0) {
        // Fall back to exhaustive secondary evaluation across all lengths
        candidates = refine_keys(min_len, max_len);
    }

    candidates
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER discard the search space based purely on top-k coarse ranking 
// when the score indicates no statistical confidence.
let mut keys = search.coarse_ranked(MIN_KEY_LENGTH..=longest);
keys.truncate(KEYS_REFINED); // HARD BUG: Dropped ground-truth key if it ranked 4th or 5th in short texts!
let results = keys.iter_mut().map(|k| refine_quadgrams(k)).collect::<Vec<_>>();
```

**VERIFICATION METHOD**:
```rust
#[test]
fn verify_fallback_triggered_on_noisy_short_samples() {
    let short_sample_with_low_evidence = "owhljjjczzllfejgtdiyncqxjfvzylsqupblwpvsg";
    let keys = search_keys(short_sample_with_low_evidence);
    // Assert that fallback broadened the search and surfaced the hidden optimal candidate
    assert!(keys.iter().any(|k| k.key == "WINTER"));
    assert!(keys.first().unwrap().evidence >= 0.0);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T08:37:58.078Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798187878078",
    "title": "Two-Tiered Heuristic Fallback on Negative Evidence Bound",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bee-san/Ciphey",
    "source_uri": "https://github.com/bee-san/Ciphey",
    "source_version": "HEAD",
    "content_hash": "75c648ec896b11e2734fafcd09fc192320b243f802c649114aa4987db28c21a5"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-25T08:37:58.078Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "c880f39f65bd1afb04a9e628137b2b14ed0195aaa4a52875808d48f832b62c02"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
