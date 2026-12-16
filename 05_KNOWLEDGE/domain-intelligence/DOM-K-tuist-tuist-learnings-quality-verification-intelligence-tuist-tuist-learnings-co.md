# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: tuist-tuist-learnings Core Invariants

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
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tuist-tuist-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T03:39:49.793Z`  
> **Learning ID**: `LEARN-EVO-tuist-tuist-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tuist-tuist-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tuist-tuist-learnings.md`  
> **Source**: github ([https://github.com/tuist/tuist](https://github.com/tuist/tuist))  
> **Source Version**: `dd8e51d0`  
> **License**: NOASSERTION  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-16T03:39:40.412Z  
> **Learning ID**: `learn-github-tuist-tuist`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): tuist/tuist

---

## 1. Executive Forensic Architecture & System Mechanics

Tuist is an enterprise-scale polyglot build orchestration, remote compilation cache mesh, and managed continuous execution engine. It operates across Apple platforms (Swift, Xcode, macOS virtualization), Android/JVM ecosystems (Gradle plugin), systems programming toolchains (Rust/Bazel via Kura distributed cache mesh), and modern automated CI execution environments (GitHub Actions, GitLab CI, Buildkite, Bitrise).

```
 ┌────────────────────────────────────────────────────────────────────────────────────────────────────────┐
 │                                           TUIST MONOREPO ECOSYSTEM                                     │
 ├────────────────────────────────────────┬───────────────────────────────────┬───────────────────────────┤
 │            CLIENT RUNTIMES             │        EXECUTION / RUNNERS        │   DISTRIBUTED SERVER CORE │
 │  ┌──────────────────────────────────┐  │  ┌─────────────────────────────┐  │  ┌──────────────────────┐ │
 │  │ CLI (Swift)                      │  │  │ Tuist Runner Agents         │  │  │ Phoenix Server       │ │
 │  │ - Project Generation / Mapping   │  │  │ - macOS / Linux MicroVMs    │  │  │ - Cache Index (PG)   │ │
 │  │ - Selective Test Execution       │  │  │ - Ephemeral Worker Pools    │  │  │ - ClickHouse Ingest  │ │
 │  │ - CAS Plugin & Content Hasher    │  │  │ - Sharded Cache Mounts      │  │  │ - Webhook Broker     │ │
 │  ├──────────────────────────────────┤  │  ├─────────────────────────────┤  │  ├──────────────────────┤ │
 │  │ Native Desktop & Mobile Apps     │  │  │ Multi-Provider Telemetry    │  │  │ Kura Distributed    │ │
 │  │ - macOS MenuBar (SwiftUI/Combine)│  │  │ - GitHub Actions Stream     │  │  │ Mesh (Rust)          │ │
 │  │ - Android App (Kotlin/Compose)   │  │  │ - Buildkite / GitLab Parsers│  │  │ - Chunk Storage CAS │ │
 │  │ - Amp / MCP Agent Tooling        │  │  │ - Bitrise Poller Settlement │  │  │ - S3 / Azure Blob    │ │
 │  └──────────────────────────────────┘  │  └─────────────────────────────┘  │  └──────────────────────┘ │
 └────────────────────────────────────────┴───────────────────────────────────┴───────────────────────────┘
```

### Architectural Subsystems and Domain Primitives

1. **Deterministic Build Graph & CAS Content Hashing Engine (`cli/`)**:
   Projects are declared as pure Swift manifests (`ProjectDescription`). Tuist translates these declarations into directed acyclic dependency graphs (DAGs). The CAS (Content-Addressed Storage) hasher digests project settings, source trees, build settings, compiler flags, and transitive binary symbols into cryptographic keys. Binary artifacts are checked into and fetched from remote storage.

2. **Actions Cache & Orchestration Service (`server/lib/tuist/runners/`)**:
   Coordinates ephemeral runner pools across Linux and macOS hosts. Manages remote cache indices in PostgreSQL (`Repo`) and high-throughput append-only log/telemetry streams in ClickHouse (`IngestRepo`, using `ReplacingMergeTree`). Solves consistency hazards between relational database metadata and eventual-consistency object stores (AWS S3, Azure Blob, Ceph/Garage/RustFS).

3. **Multi-CI Provider Ingestion Pipeline (`server/lib/tuist/runners/{bitrise,buildkite,gitlab,github}`)**:
   Normalizes disparate CI engine lifecycles into a unified telemetry domain (`runner_jobs`, `runner_job_steps`, `runner_job_logs`). Handles streaming ANSI escape sequences, control-code boundary markers, and vendor API synchronization.

4. **Agent Integration & Webhook Control Plane (`.amp/plugins/tuist-webhooks.ts`)**:
   Provides toolchain instrumentation for autonomous coding agents (such as Amp and Model Context Protocol servers). Ingests test automation events (`automation.triggered`, `test_case.updated`) while maintaining strict sandbox isolation between webhook control tokens and model reasoning transcripts.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Two-Tier Verification for Metadata Cache Deletions Under Upstream Storage Decay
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

### 2. Backward/Forward Downgrade Serialization Barrier for Client State
**RULE**:
When an application's local state persistence schema expands from an implicit single-tenant/monolithic variant to a multi-variant configuration (e.g., adding self-hosted server profiles), the client **MUST NOT** reuse or overload existing serialization keys for the new variant. New architectural variants **MUST** encode into distinct, non-overlapping keys. Decoders **MUST** fail gracefully to an unauthenticated/safe default state when reading unrecognized keys rather than misinterpreting payloads under legacy schemas.

**WHY**:
If an app client serializes state using an existing key (e.g. `loggedIn` containing a new `server` payload), downgrading to a previous binary version or syncing state across heterogeneous versions results in one of two catastrophic outcomes:
1. Hard decoding crashes if the older version enforces strict decoding models without optional fields.
2. Security boundaries are bypassed if the older version ignores the new fields and connects to production endpoints using enterprise self-hosted credentials or vice versa.

**WHEN TO APPLY**:
Mobile apps (iOS/Android), desktop menu bar applications, CLI config stores, and local session caches that persist authentication state, server endpoints, or encryption contexts across binary upgrades and downgrades.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
import Foundation

public struct Account: Equatable, Codable {
    public let email: String
    public let handle: String
}

public struct AppServerConfiguration: Equatable, Codable {
    public let url: URL
}

public enum AuthenticationState: Equatable {
    case loggedIn(account: Account, server: AppServerConfiguration? = nil)
    case loggedOut
}

extension AuthenticationState: Codable {
    private enum CodingKeys: String, CodingKey {
        case loggedIn           // Legacy key: guarantees older clients parse only Tuist-hosted
        case loggedInSelfHosted // Net-new key: ignored by legacy clients, preventing schema collision
        case loggedOut
    }

    private struct Session: Codable {
        let account: Account
        let server: AppServerConfiguration?
    }

    public init(from decoder: Decoder) throws {
        let container = try decoder.container(keyedBy: CodingKeys.self)
        
        // Priority 1: Check net-new self-hosted schema
        if let session = try container.decodeIfPresent(Session.self, forKey: .loggedInSelfHosted) {
            self = .loggedIn(account: session.account, server: session.server)
        // Priority 2: Fallback to backwards-compatible legacy hosted schema
        } else if let session = try container.decodeIfPresent(Session.self, forKey: .loggedIn) {
            self = .loggedIn(account: session.account, server: nil)
        // Priority 3: Fallback to explicit loggedOut marker
        } else if container.contains(.loggedOut) {
            self = .loggedOut
        } else {
            // Downgrade protection: unknown schema forces safe sign-out rather than corrupted state
            self = .loggedOut
        }
    }

    public func encode(to encoder: Encoder) throws {
        var container = encoder.container(keyedBy: CodingKeys.self)
        switch self {
        case let .loggedIn(account, nil):
            // Encodes to legacy key for compatibility with older app versions
            try container.encode(Session(account: account, server: nil), forKey: .loggedIn)
        case let .loggedIn(account, server):
            // Encodes to isolated new key: older versions downgrade safely to loggedOut
            try container.encode(Session(account: account, server: server), forKey: .loggedInSelfHosted)
        case .loggedOut:
            try container.encode([String: String](), forKey: .loggedOut)
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Adding an optional field to an existing key without variant isolation.
// Older binaries deserializing this will drop `server` silently and send enterprise
// tokens to public infrastructure.
public func encode(to encoder: Encoder) throws {
    var container = encoder.container(keyedBy: CodingKeys.self)
    // BAD: Reuses .loggedIn for both public and on-premise configurations
    try container.encode(self.session, forKey: .loggedIn)
}
```

**VERIFICATION METHOD**:
Execute an automated bi-directional downgrade test harness:
```swift
func test_downgradeCompatibility_selfHostedFallsBackToLoggedOutOnOldSchema() throws {
    let selfHosted = AuthenticationState.loggedIn(
        account: Account(email: "eng@corp.com", handle: "corp"),
        server: AppServerConfiguration(url: URL(string: "https://tuist.internal")!)
    )
    let encodedData = try JSONEncoder().encode(selfHosted)

    // Simulate an older binary running a decoder that only knows CodingKeys.loggedIn and loggedOut
    struct LegacyAuthenticationStateDecoder: Decodable {
        let loggedIn: Account?
        let loggedOut: [String: String]?
    }

    let decoded = try JSONDecoder().decode(LegacyAuthenticationStateDecoder.self, from: encodedData)
    XCTAssertNil(decoded.loggedIn, "Legacy decoder must not parse self-hosted session as public session")
}
```

---

### 3. Strict Semantic Normalization of Compilation Flags in Content-Addressed Caching
**RULE**:
When generating cryptographic content hashes for build environments, any toolchain-injected flags or settings wrappers (such as `-cas-plugin-option` or `$(inherited)`) **MUST** undergo bidirectional normalization. If a project setting field is conceptually absent (`nil`), injecting and subsequent filtering of synthetic options **MUST NOT** leave empty containers, synthetic sentinel tokens, or default inheritance tokens (`["$(inherited)"]`) in the filtered settings map. A filtered collection that evaluates to an empty or default set **MUST** be normalized back to the exact canonical representation of an unset property (`nil`).

**WHY**:
In CAS-driven systems, an identical target built with caching enabled vs. disabled must produce the exact same module hash. When caching logic injects compiler plugin options into settings that previously had no flags (i.e. `OTHER_SWIFT_FLAGS = nil`), it frequently defaults the array to `["$(inherited)", "-plugin-arg", "..."]`. If the sanitizer later strips the plugin args but fails to collapse `["$(inherited)"]` back to `nil`, the hashed JSON payload changes. This causes 100% remote cache misses across an entire organization when toggling caching on.

**WHEN TO APPLY**:
Build systems, Xcode/Bazel/Gradle project generators, CAS compilers, and AST preprocessors where cache keys are derived from serialized flag collections.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
public struct SettingsContentHasher {
    public static func normalizeCompilerFlags(_ flags: [String]?) -> [String]? {
        guard let flags = flags else { return nil }

        // Step 1: Strip out synthetic engine options
        let filtered = filterEngineSpecificOptions(flags)

        // Step 2: Strip default inheritance sentinels if they stand alone
        let sanitized = filtered.filter { token in
            token != "$(inherited)" && !token.trimmingCharacters(in: .whitespaces).isEmpty
        }

        // Step 3: CRITICAL INVARIANT - Empty collection must normalize to nil
        return sanitized.isEmpty ? nil : sanitized
    }

    private static func filterEngineSpecificOptions(_ flags: [String]) -> [String] {
        var result: [String] = []
        var skipNext = false

        for flag in flags {
            if skipNext {
                skipNext = false
                continue
            }
            if flag == "-cas-plugin-option" {
                skipNext = true
                continue
            }
            result.append(flag)
        }
        return result
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Naive filtering that leaves trailing artifacts
public static func badFilter(_ flags: [String]?) -> [String]? {
    guard let flags = flags else { return nil }
    // BUG: If input was ["$(inherited)", "-cas-plugin-option", "x"], 
    // this leaves ["$(inherited)"], causing hash drift against a project where flags were nil!
    return flags.filter { $0 != "-cas-plugin-option" }
}
```

**VERIFICATION METHOD**:
Automated invariant assertion:
```swift
func test_compilerFlagNormalization_isIdempotentAndCanonical() {
    let unsetFlags: [String]? = nil
    let injectedFlags = ["$(inherited)", "-cas-plugin-option", "tuist-instance=prod"]
    
    let normalizedUnset = SettingsContentHasher.normalizeCompilerFlags(unsetFlags)
    let normalizedInjected = SettingsContentHasher.normalizeCompilerFlags(injectedFlags)

    XCTAssertEqual(normalizedUnset, normalizedInjected, "Toggling cache plugin options MUST produce identical hashes")
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Actions Cache Store Desynchronization & Zombie Lockout (BUG-ACTCACHE-01)
- **Context**: `server/lib/tuist/runners/actions_cache.ex` and `server/lib/tuist/storage.ex`
- **What Was Expected**: When a runner requests a cached build artifact, the server checks its index. If the cache volume was wiped on the physical node (e.g. host reinstall or ephemeral disk eviction), the lookup should fail, prune the index, and allow subsequent CI runs to upload a fresh cache archive for that key.
- **What Actually Happened**: When the physical store lost an object, the relational table `Entry` still retained the committed row. When runners queried the entry, the server responded with a cache hit. The runner attempted to fetch the blob, received a 404 from the storage provider, and fell back to compiling from scratch. However, the server's lookup executed `touch(entry)`, updating `last_used_at = now()`. This prevented database TTL eviction from ever deleting the row. Furthermore, database uniqueness constraints blocked runners from repopulating the key. The cache key became permanently poisoned.
- **Evidence in Repo**: Commit `dd8e51d0`, Amp Thread `T-01a27a77-31fe-73e8-9df4-d533e163fc27`.
- **Root Cause**: Unidirectional metadata assumption: the database assumed that once an entry was committed, the underlying blob existed forever. The metadata refresh operation (`touch`) did not verify physical existence, converting transient store losses into permanent deadlocks.
- **Remediation Code Diff**:
```elixir
@@ -443,14 +443,33 @@ defmodule Tuist.Runners.ActionsCache do
   defp touch(entry) do
     now = DateTime.utc_now()
 
-    if DateTime.diff(now, entry.last_used_at) > @touch_seconds do
-      Repo.update_all(from(e in Entry, where: e.id == ^entry.id), set: [last_used_at: now])
+    cond do
+      DateTime.diff(now, entry.last_used_at) <= @touch_seconds ->
+        :ok
+
+      lost?(entry) ->
+        Repo.delete_all(from(e in Entry, where: e.id == ^entry.id))
+        :lost
+
+      true ->
+        Repo.update_all(from(e in Entry, where: e.id == ^entry.id), set: [last_used_at: now])
+        :ok
     end
   end
 
+  defp lost?(entry) do
+    case actor(entry) do
+      {:ok, actor} -> Storage.object_missing?(object_key(entry), actor)
+      _ -> false
+    end
+  end
```
- **Lesson**: Read paths that update resource lifecycles must lazily revalidate storage backing at deterministic time windows, treating definitive missing statuses (404) as immediate triggers for metadata deletion.

---

### Incident 2: False Positive Invalidation Under Storage Provider Failures (BUG-STOR404-02)
- **Context**: `server/lib/tuist/storage.ex`
- **What Was Expected**: Verification checks against S3 or Azure Blob storage must isolate real missing objects from cloud outages or network blips.
- **What Actually Happened**: Standard existence checks (such as `not object_exists?`) returned `false` whenever an HTTP request threw a connection timeout, network reset, or 503 Service Unavailable. Using generic inverted existence logic in cache cleanup routines caused mass deletion of valid cache entries during transient AWS S3 API hiccups.
- **Evidence in Repo**: Commit `dd8e51d0`, files `server/lib/tuist/storage.ex` and `server/test/tuist/storage_test.exs`.
- **Root Cause**: Conflating "object does not exist" with "object store failed to respond".
- **Remediation Code Diff**:
```elixir
@@ -370,6 +370,27 @@ defmodule Tuist.Storage do
     exists
   end
 
+  @doc """
+  Whether the store answered that `object_key` does not exist. Unlike
+  `object_exists?/2`, an unreachable or failing store is not a missing object.
+  """
+  def object_missing?(object_key, actor) do
+    case storage_provider(actor) do
+      :azure_blob ->
+        false
+
+      :s3 ->
+        {config, bucket_name} = s3_config_and_bucket(actor)
+
+        case bucket_name
+             |> ExAws.S3.head_object(object_key)
+             |> ExAws.request(with_http_opts(config, @metadata_http_opts)) do
+          {:error, {:http_error, 404, _}} -> true
+          _ -> false
+        end
+    end
+  end
```
- **Lesson**: In destructive maintenance loops, verify failure conditions using positive identification of non-existence (HTTP 404), never the negation of a successful read (`!200`).

---

### Incident 3: Module Cache Invalidation via Injected CAS Compiler Flag Artifacts (BUG-SWIFTFLAGS-03)
- **Context**: Issue #15881, `cli/Sources/TuistHasher/SettingsContentHasher.swift` and `cli/Sources/TuistGenerator/Mappers/XcodeCacheSettingsProjectMapper.swift`.
- **What Was Expected**: Enabling build caching (`enableCaching: true`) must not alter the content hash of targets that do not declare project-level `OTHER_SWIFT_FLAGS`. Pre-warmed cache binaries should hit on both initial local builds and remote CI.
- **What Actually Happened**: When `enableCaching` was toggled on, Tuist injected the CAS plugin into Xcode settings via `XcodeCacheSettingsProjectMapper`. If `OTHER_SWIFT_FLAGS` was initially `nil`, it populated the build setting with `["$(inherited)", "-cas-plugin-option", "tuist-instance=<handle>"]`. During hash calculation, `SettingsContentHasher.filterCASPluginOptions` stripped `-cas-plugin-option <handle>`, but left `["$(inherited)"]`. Because `["$(inherited)"] != nil`, the settings hash changed, invalidating the entire organization's warm cache.
- **Evidence in Repo**: Issue #15881 (closed Dec 11, 2026).
- **Root Cause**: The flag filter failed to detect that an isolated `$(inherited)` flag in an array that previously did not exist is semantically identical to a `nil` setting.
- **Remediation Code Diff**:
```swift
// - Buggy filter behavior:
// flags.filter { $0 != "-cas-plugin-option" && $0 != instanceHandle }
// Result: ["$(inherited)"]

// + Fixed normalization:
var filteredFlags = stripCASOptions(flags)
if filteredFlags == ["$(inherited)"] || filteredFlags.isEmpty {
    filteredFlags = nil
}
return filteredFlags
```
- **Lesson**: When mutating compiler configurations to wire up system tooling, the inverse mapper/hasher must reduce the mutated AST/settings back to its canonical baseline identity.

---

### Incident 4: Database DDL Lock Contention on Active Mac Virtualization Tables (BUG-MIGLOCK-04)
- **Context**: `server/priv/repo/migrations/20261227090000_add_view_port_to_simulators.exs`
- **What Was Expected**: Adding a unique index across `[:sandbox_id, :view_port]` to the `simulators` table should execute without blocking live simulator stream sessions or failing CI migration checks.
- **What Actually Happened**: Running `create unique_index(...)` inside a standard PostgreSQL transaction took an exclusive table lock (`AccessExclusiveLock`) on `simulators`. Under high runner load, this blocked concurrent insertions and reads from worker daemons, and Credo linter checks failed CI.
- **Evidence in Repo**: Commit `d15e09af`, Amp Thread `T-01a275d0-3270-77db-87d4-962d61c10175`.
- **Root Cause**: Executing DDL index creation within an atomic migration transaction blocks all read/write traffic on PostgreSQL tables, and lacks idempotency for partial migration recoveries.
- **Remediation Code Diff**:
```elixir
@@ -1,13 +1,19 @@
 defmodule Tuist.Repo.Migrations.AddViewPortToSimulators do
   use Ecto.Migration
 
+  @disable_ddl_transaction true
+  @disable_migration_lock true
+
   def change do
     alter table(:simulators) do
-      add :view_port, :integer
+      add_if_not_exists :view_port, :integer
     end
 
-    create unique_index(:simulators, [:sandbox_id, :view_port], where: "view_port IS NOT NULL")
+    create_if_not_exists unique_index(:simulators, [:sandbox_id, :view_port],
+                           where: "view_port IS NOT NULL",
+                           concurrently: true
+                         )
   end
 end
```
- **Lesson**: Production database schema updates on high-velocity state tables must disable migration transactions (`@disable_ddl_transaction true`) and build indices concurrently (`concurrently: true`) using idempotent declarations (`create_if_not_exists`).

---

### Incident 5: Multi-Provider CI Step Ingestion and ANSI Marker Contamination (BUG-STEPINGEST-05)
- **Context**: `server/lib/tuist/runners/gitlab/log_parser.ex` and `server/lib/tuist/runners/buildkite/log_parser.ex`
- **What Was Expected**: Extracting CI execution steps from streaming runner stdout must accurately demarcate step start/end boundaries without injecting raw terminal escape sequences or capturing runner-internal polling pauses into user analytics.
- **What Actually Happened**: GitLab runner logs interleaves carriage returns (`\r`), ANSI foreground colors, section markers (`section_start:171000:step_name\r`), command echoes (`\e[32;1m$ make build\e[0;m`), and internal waiting routines (`tuist_waiting_for_runner`). Naive parsing exposed internal escape codes to users and recorded machine-acquisition wait times as active job execution time, corrupting customer step analytics and billing windows.
- **Evidence in Repo**: Commit `a6856035`, files `server/lib/tuist/runners/gitlab/log_parser.ex`, `server/lib/tuist/runners/buildkite/log_parser.ex`, and `server/data-export.md`.
- **Root Cause**: Log parsers treated lines as monolithic strings rather than parsing terminal streams as tokenized state machines containing ANSI delimiters, terminal control characters, and internal runner control signals.
- **Remediation Code Diff**:
```elixir
@@ -12,12 +28,30 @@ defmodule Tuist.Runners.GitLab.LogParser do
+    header = @ansi |> Regex.replace(message, "") |> String.trim()
+
+    sections =
+      @section_marker
+      |> Regex.scan(line, capture: :all_but

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
