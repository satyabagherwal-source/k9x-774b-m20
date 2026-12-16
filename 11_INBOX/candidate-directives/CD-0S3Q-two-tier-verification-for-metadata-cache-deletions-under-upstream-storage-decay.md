# Candidate Directive: [CD-0S3Q] Two-Tier Verification for Metadata Cache Deletions Under Upstream Storage Decay

<!-- PROVENANCE_START
{
  "source_repository": "tuist-tuist-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T03:39:49.793Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tuist-tuist-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tuist-tuist-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T03:39:49.793Z`  
> **Learning ID**: `LEARN-EVO-tuist-tuist-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an indexing database tracks external object storage blobs (e.g., S3, Azure Blob, GCS), cache entries **MUST NOT** be pruned or invalidated upon generalized I/O errors, network timeouts, or 5xx server faults. Invalidation **MUST** require an explicit, authoritative 404 Not Found status code. Furthermore, cache invalidation verification **MUST** be rate-limited per key (e.g., maximum once per hour) and executed asynchronously or lazily during lookups to eliminate network read amplification and thundering herds.

**WHY**:
Treating connection timeouts, DNS lookup failures, or transient cloud storage 503s as "missing objects" causes complete cache evictions during minor infrastructure hiccups. Conversely, caching metadata indefinitely without validating physical blob existence leads to "zombie entries": if an underlying object store loses its volume (e.g., during host re-provisioning or hardware swap), every read is a cache hit in the DB, but returns a 404 from the object store. If the client updates the metadata's `last_used_at` timestamp on each hit, the entry never expires, and unique key constraints block runners from ever repopulating the lost artifact.

**WHEN TO APPLY**:
Apply to any distributed architecture where relational database metadata acts as a fast-path index for an underlying object store, CAS (Content-Addressed Storage), or blob repository (S3, MinIO, GCS, Azure Blob).

**VERIFIED IMPLEMENTATION PATTERN**:
```elixir
defmodule Core.StorageCacheSync do
  @moduledoc """
  Guards against zombie cache entries without dropping valid entries on storage degradation.
  """
  import Ecto.Query
  alias Core.Repo

  @touch_interval_seconds 3600
  @metadata_http_opts [receive_timeout: 2000, connect_timeout: 1000]

  def restorable_entry(entry_id, actor) do
    with %Entry{} = entry <- Repo.get(Entry, entry_id),
         :ok <- verify_and_touch(entry, actor) do
      {:ok, entry}
    else
      :lost -> {:error, :cache_object_lost}
      nil -> {:error, :not_found}
    end
  end

  defp verify_and_touch(%Entry{id: id, last_used_at: last_used, object_key: key}, actor) do
    now = DateTime.utc_now()

    cond do
      DateTime.diff(now, last_used) <= @touch_interval_seconds ->
        :ok

      object_definitively_missing?(key, actor) ->
        # Explicit 404 confirmed: prune DB record to clear the uniqueness constraint
        Repo.delete_all(from(e in Entry, where: e.id == ^id))
        :lost

      true ->
        # Object exists OR store returned transient error (503, timeout). Retain record.
        Repo.update_all(from(e in Entry, where: e.id == ^id), set: [last_used_at: now])
        :ok
    end
  end

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T03:39:49.954Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797392389954",
    "title": "Two-Tier Verification for Metadata Cache Deletions Under Upstream Storage Decay",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tuist-tuist-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "21dcc519cf1aa66f3ed6bacf0545ff17ac014bceb1f132dbbf0c8097d8331ca0"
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
        "Harvested/verified timestamp recorded: 2026-12-16T03:39:49.954Z"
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
  "auth_token": "3761a3e28aabdfc9c5a58cc12114ff0feb893d35d9061c92c9e3ee501bb8fb88"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
