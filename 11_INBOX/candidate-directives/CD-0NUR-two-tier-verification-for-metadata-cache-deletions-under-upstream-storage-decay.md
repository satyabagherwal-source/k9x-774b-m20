# Candidate Directive: [CD-0NUR] Two-Tier Verification for Metadata Cache Deletions Under Upstream Storage Decay

<!-- PROVENANCE_START
{
  "source_repository": "tuist/tuist",
  "source_url": "https://github.com/tuist/tuist",
  "source_version": "dd8e51d0",
  "license": "NOASSERTION",
  "timestamp": "2026-12-16T03:39:44.451Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tuist-tuist",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tuist/tuist](https://github.com/tuist/tuist) (Revision: `dd8e51d0`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-16T03:39:44.451Z`  
> **Learning ID**: `learn-github-tuist-tuist`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

  @doc """
  Returns true ONLY if the storage backend explicitly confirms HTTP 404.
  Network timeouts, 500s, 503s, and provider exceptions MUST return false.
  """
  def object_definitively_missing?(object_key, actor) do
    case storage_provider(actor) do
      :s3 ->
        {config, bucket} = s3_credentials(actor)
        
        operation = ExAws.S3.head_object(bucket, object_key)
        case ExAws.request(operation, Keyword.merge(config, @metadata_http_opts)) do
          {:error, {:http_error, 404, _body}} -> true
          {:ok, _metadata} -> false
          {:error, {:http_error, status, _}} when status in [500, 502, 503, 504] -> false
          {:error, :timeout} -> false
          {:error, _transient} -> false
        end

      :azure_blob ->
        # When provider lacks precise distinguishing semantics, fail safe: assume retained.
        false
    end
  end
end
```

**NEGATIVE CONSTRAINT**:
```elixir
# ANTI-PATTERN: Indiscriminate error handling that wipes cache on transient outage,
# OR blindly updates last_used_at without physical verification.
def bad_touch(entry) do
  # Failure 1: If object_exists? fails on 500/timeout and returns false, valid cache is purged!
  if not Storage.object_exists?(entry.key) do
    Repo.delete!(entry)
  else
    # Failure 2: If the physical volume is dead, this keeps the zombie entry fresh forever!
    Repo.update_all(from(e in Entry, where: e.id == ^entry.id), set: [last_used_at: DateTime.utc_now()])
  end
end
```

**VERIFICATION METHOD**:
Run an automated boundary verification test simulating all upstream error tuples:
```elixir
for {network_response, expected_missing} <- [
      {{:error, {:http_error, 404, %{}}}, true},
      {{:ok, %{}}, false},
      {{:error, {:http_error, 503, %{}}}, false},
      {{:error, :timeout}, false},
      {{:error, :econnrefused}, false}
    ] do
  expect(ExAws, :request, fn _op, _opts -> network_response end)
  assert StorageCacheSync.object_definitively_missing?("test-key", :actor) == expected_missing
end
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T03:39:44.449Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797392384449",
    "title": "Two-Tier Verification for Metadata Cache Deletions Under Upstream Storage Decay",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tuist/tuist",
    "source_uri": "https://github.com/tuist/tuist",
    "source_version": "HEAD",
    "content_hash": "f61e49d4f3c8d6a68769d024348950b65c38f9d14b59e6ee943eba11e0babbec"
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
        "Harvested/verified timestamp recorded: 2026-12-16T03:39:44.449Z"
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
  "auth_token": "b06236d29ead56b63e64750e84a87f454754b8a4a86dc0085452af94d056669e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
