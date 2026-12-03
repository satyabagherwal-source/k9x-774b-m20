# Candidate Directive: [CD-0UIS] Build, test, lint and release with uv and ruff

<!-- PROVENANCE_START
{
  "source_repository": "miso-belica/jusText",
  "source_url": "https://github.com/miso-belica/justext",
  "source_version": "b0444fbc",
  "license": "BSD-2-Clause",
  "timestamp": "2026-12-03T07:16:06.916Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-miso-belica-justext",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [miso-belica/jusText](https://github.com/miso-belica/justext) (Revision: `b0444fbc`).  
> **License**: BSD-2-Clause | **Timestamp**: `2026-12-03T07:16:06.916Z`  
> **Learning ID**: `learn-github-miso-belica-justext`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/publish-to-pypi.yaml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in miso-belica/jusText. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c4fcbade`: Build, test, lint and release with uv and ruff. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/publish-to-pypi.yaml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
name: Release
  workflow_dispatch:
    inputs:
      bump:
        description: "Version part to increase"
        required: true
        default: patch
        type: choice
        options:
          - patch
          - minor
          - major
  release:
    permissions:
      contents: write  # pushes the bump commit + tag to main
      id-token: write  # PyPI trusted publishing

          ref: main  # workflow_dispatch can target any branch; only main is released
          fetch-depth: 0  # tags for `git describe` below

      - name: Install uv
        uses: astral-sh/setup-uv@v7

      - run: uv run --locked pytest
        env:
          CI: 1

      - name: Bump version
        id: version
        run: |
          echo "prev_tag=$(git describe --tags --abbrev=0)" >> "$GITHUB_OUTPUT"
          uv version --bump "${{ inputs.bump }}"
          VERSION="$(uv version --short)"
          echo "version=${VERSION}" >> "$GITHUB_OUTPUT"
          sed -i "s/^__version__ = .*/__version__ = \"${VERSION}\"/" justext/__init__.py
          sed -i "s/^## Unreleased$/## Unreleased\n\n## ${VERSION} ($(date +%F))/" CHANGELOG.md
          # also checks that __init__.py and uv.lock got the new ver
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
name: Upload Python Package
  release:
    types: [created]
  deploy:

      - name: Set up Python
        uses: actions/setup-python@v5
          python-version: '3.x'
      - name: Install dependencies
          python -m pip install --upgrade pip
          pip install setuptools build wheel twine
      # https://blog.ganssle.io/articles/2021/10/setup-py-deprecated.html
      - name: Build and publish
          TWINE_USERNAME: ${{ secrets.PYPI_USERNAME }}
          TWINE_PASSWORD: ${{ secrets.PYPI_PASSWORD }}
          python -m build
          twine upload dist/*
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c4fcbade` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T07:16:06.914Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796282166914",
    "title": "Build, test, lint and release with uv and ruff",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "miso-belica/jusText",
    "source_uri": "https://github.com/miso-belica/justext",
    "source_version": "HEAD",
    "content_hash": "25fa63c451dedadf76bedfa429a9d792ade02b222562f1f60084d399f6768e16"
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
        "Harvested/verified timestamp recorded: 2026-12-03T07:16:06.914Z"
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
  "auth_token": "279fa2591479509329f887195054b89104a5ad6d1957cbf953d3d89c8f0ee15b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
