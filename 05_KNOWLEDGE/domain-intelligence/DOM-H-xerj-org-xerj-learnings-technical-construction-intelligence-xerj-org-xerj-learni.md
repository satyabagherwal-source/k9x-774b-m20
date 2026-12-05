# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: xerj-org-xerj-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xerj-org-xerj-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:31:58.350Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xerj-org-xerj-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xerj-org-xerj-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:31:58.350Z`  
> **Learning ID**: `LEARN-EVO-xerj-org-xerj-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xerj-org-xerj-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xerj-org-xerj-learnings.md`  
> **Source**: github ([https://github.com/xerj-org/xerj](https://github.com/xerj-org/xerj))  
> **Source Version**: `6dc137b1`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-05T08:30:39.396Z  
> **Learning ID**: `learn-github-xerj-org-xerj`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): xerj-org/xerj

---

## 1. Executive Forensic Architecture & System Mechanics

### Exact Technical Problem Solved
`xerj-org/xerj` is an AI-native search engine, local vector database, and Model Context Protocol (MCP) server implemented entirely in pure Rust. It eliminates JVM-dependent Elasticsearch/OpenSearch footprints while maintaining Elasticsearch HTTP/REST wire compatibility (`/_bulk`, `/_search`, `/_decide`, mapping schemas). It provides an in-process, zero-dependency hybrid search engine (BM25 + kNN dense vectors + ModernBERT sequence-pair decision heads) with local-first file discovery (`autoindex`), zero external egress requirements, and native agent memory facilities (`/_memory`).

### Architectural Boundaries & State Ownership
```
                               +------------------------------------------+
                               |              Clients / Agents            |
                               | (Claude Code, OpenCode, Gemini, Cursor)  |
                               +--------------------+---------------------+
                                                    |
                                         HTTP / REST / MCP Wire
                                                    v
+---------------------------------------------------------------------------------------------------------+
| XERJ Engine Runtime Boundary                                                                            |
|                                                                                                         |
|  +------------------------+      +--------------------------+      +---------------------------------+  |
|  |     xerj-autoindex     |      |       xerj-sources       |      |          xerj-cluster           |  |
|  | - Directory Watcher    | ---> | - Pure-Rust PgConn       |      | - Raft Log Replication          |  |
|  | - S3 / Cloud Ingest    |      | - Wire-level SCRAM/rustls|      | - Applied-Index State Machine   |  |
|  | - Vector DB Importers  |      | - Keyset Paginators      |      | - Shard Lifecycle Timers        |  |
|  +-----------+------------+      +--------------------------+      +----------------+----------------+  |
|              |                                                                      |                   |
|              v                                                                      v                   |
|  +---------------------------------------------------------------------------------------------------+  |
|  | xerj-engine Core Subsystem Boundary                                                               |  |
|  |                                                                                                   |  |
|  |  +-----------------------------------+                +----------------------------------------+  |  |
|  |  |           Index Segments          |                |            xerj-ai Pipeline            |  |  |
|  |  | - ZBM1 Segment Families           |                | - ModernBERT Sequence-Pair Decider     |  |  |
|  |  | - Inverted Index (BM25)           | <------------> | - Candle-based Neural Embedder         |  |  |
|  |  | - Dense Vector Store (HNSW/Flat)  |                | - Padded Cost Micro-Batcher            |  |  |
|  |  | - Schema Normalizers & Lock Gates |                | - Sentential Boundary Chunker          |  |  |
|  |  +-----------------------------------+                +----------------------------------------+  |  |
|  +---------------------------------------------------------------------------------------------------+  |
+---------------------------------------------------------------------------------------------------------+
```

### Critical Subsystem Abstractions & Invariant Contracts
1. **`TextChunker` (engine/crates/xerj-ai/src/chunker.rs)**:
   - *Contract*: Invariant sentence/word boundary detection over arbitrary UTF-8 streams. Splitting strictly obeys character boundaries via `.char_indices()`.
   - *Sliding Window Step Rule*: Next start must equal `break_char.saturating_sub(overlap).max(current_start + 1)`. Advance steps cannot use fixed `(chunk_size - overlap)` relative to the chunk start, or early break points will leak unindexed gaps.
2. **`DecideModel` & `group_by_padded_cost` (engine/crates/xerj-ai/src/decide.rs)**:
   - *Contract*: NLI-shaped sequence classification (hypothesis evaluation) where candidate options are formatted as: `"This example is {label}."` vs. `"This example is not {label}."`.
   - *Inference Budget Contract*: Maximum rows per pass capped at 64; activation tensor volume (`rows × max_padded_sequence_length`) capped strictly at 4,096 tokens to prevent out-of-memory (OOM) allocations on unbounded inputs.
3. **`PgConn` & Keyset Vector Ingest (engine/crates/xerj-sources)**:
   - *Contract*: Pure-Rust Postgres wire protocol client enforcing `rustls` TLS (`sslmode=require`) and deterministic keyset pagination (`WHERE id > $cursor ORDER BY id ASC LIMIT $page_size`). Rejects random-access `OFFSET` to guarantee $O(1)$ memory and deterministic linear traversal during high-volume ingestion.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Dynamic Window Step Anchor Rule
**RULE**:
When sliding a window across continuous sequences using variable-length chunking (e.g., breaking at sentence or word delimiters), the next window's start position MUST be computed relative to the **actual chosen break boundary**, NOT relative to the current window's theoretical start offset. Furthermore, the calculated start position MUST be strictly clamped to `max(current_start + 1)` to prevent infinite zero-step loops.

**WHY**:
Advancing a sliding window by a constant step derived from nominal window capacity (`start = current_start + (chunk_size - overlap)`) when an early boundary is chosen causes silent sequence truncation. The data between the early break boundary and the theoretical start point is dropped from subsequent windows. If the overlap is larger than the actual chunk length, advancing without `max(current_start + 1)` will regress or halt the cursor, triggering an infinite processing loop.

**WHEN TO APPLY**:
Any text-chunking engine, tokenizer, streaming audio segmenter, batch sliding-window log processor, or binary packet frame slicer where splits prefer logical semantic delimiters over raw offsets.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub fn chunk_stream(text: &str, chunk_size: usize, overlap: usize) -> Vec<(usize, usize)> {
    assert!(overlap < chunk_size, "overlap must be smaller than chunk_size");
    if text.is_empty() {
        return Vec::new();
    }

    let chars: Vec<(usize, char)> = text.char_indices().collect();
    let char_count = chars.len();
    let mut chunks = Vec::new();
    let mut chunk_start_char = 0usize;

    while chunk_start_char < char_count {
        let chunk_end_char = (chunk_start_char + chunk_size).min(char_count);

        // Resolve logical boundary (fallback to physical end)
        let break_char = if chunk_end_char >= char_count {
            char_count
        } else {
            find_logical_boundary(&chars, chunk_start_char, chunk_end_char)
                .unwrap_or(chunk_end_char)
        };

        let byte_start = chars[chunk_start_char].0;
        let byte_end = if break_char >= char_count {
            text.len()
        } else {
            chars[break_char].0
        };

        chunks.push((byte_start, byte_end));

        if break_char >= char_count {
            break;
        }

        // CRITICAL INVARIANT: Anchor next start to break_char, clamped to ensure forward motion.
        chunk_start_char = break_char
            .saturating_sub(overlap)
            .max(chunk_start_char + 1);
    }
    chunks
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Fixed-step progression from chunk_start_char.
// If break_char occurs at chunk_start_char + 100, and chunk_size - overlap == 448,
// then indices (chunk_start_char + 100)..(chunk_start_char + 448) are permanently DROPPED.
let step = chunk_size - overlap;
while chunk_start_char < char_count {
    let break_char = find_logical_boundary(&chars, chunk_start_char, chunk_start_char + chunk_size)
        .unwrap_or(chunk_start_char + chunk_size);
    emit(&text[chunk_start_char..break_char]);
    chunk_start_char += step; // DEFECT: Skips data or enters backward step when break is early!
}
```

**VERIFICATION METHOD**:
Implement a byte-coverage assertion across test inputs:
```rust
#[test]
fn verify_sliding_window_zero_gap_invariant() {
    let input = "Sentence 1. Sentence 2 is quite long. Sentence 3. End.";
    let chunks = chunk_stream(input, 20, 5);
    let mut covered = vec![false; input.len()];
    for (start, end) in chunks {
        for b in &mut covered[start..end] {
            *b = true;
        }
    }
    for (i, &is_covered) in covered.iter().enumerate() {
        let ch = input.as_bytes()[i] as char;
        if !ch.is_whitespace() {
            assert!(is_covered, "Byte index {i} ('{ch}') dropped by chunker!");
        }
    }
}
```

---

### 2. Padded Activation Volume Ceiling Rule
**RULE**:
When dispatching variable-length batches to deep learning inference engines or tensor matrix multipliers on CPU/GPU, batch partitioning MUST NOT bound only the row count (`batch_size`). It MUST enforce a hard ceiling on the **activation volume** defined as:
$$\text{Cost} = N_{\text{rows}} \times \max_{i}(L_i)$$
where $L_i$ is the padded sequence length of element $i$ in that sub-batch.

**WHY**:
Attention matrices and activation memory scale as $O(N \times L^2)$ or $O(N \times L)$. If an ingest path mixes 63 short lines (32 tokens) with 1 long payload (512 tokens), a simple limit of $N \le 64$ forces all 64 sequences to pad to 512 tokens. This results in $64 \times 512 = 32{,}768$ token activations instead of $63 \times 32 + 512 = 2{,}528$ activations—an allocation explosion of $12.9\times$ which causes allocator fragmentation and CPU micro-architectural thrashing.

**WHEN TO APPLY**:
Batch embedding generators, transformer cross-encoders, NLI classifier heads, or sequence-to-sequence inference pipelines processing mixed-length streams.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub fn group_by_padded_cost(
    lengths: &[usize],
    max_batch_rows: usize,
    max_padded_token_budget: usize,
) -> Vec<std::ops::Range<usize>> {
    let mut groups = Vec::new();
    let mut start = 0;

    while start < lengths.len() {
        let mut end = start;
        let mut current_max_len = 0;

        while end < lengths.len() && (end - start) < max_batch_rows {
            let next_len = lengths[end];
            let prospective_max_len = current_max_len.max(next_len);
            let prospective_rows = (end - start) + 1;
            let prospective_cost = prospective_rows * prospective_max_len;

            if prospective_cost > max_padded_token_budget && end > start {
                break;
            }

            current_max_len = prospective_max_len;
            end += 1;
        }

        groups.push(start..end);
        start = end;
    }
    groups
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Fixed chunking by row count alone.
// Exposes the runtime to OOM crashes when a 512-token document is scheduled alongside
// 63 small chunks inside a single forward pass.
for batch in items.chunks(64) {
    let max_len = batch.iter().map(|x| x.len()).max().unwrap(); // Evaluates to 512
    let tensor = allocate_tensor(batch.len(), max_len); // Allocates massive memory waste!
    model.forward(tensor)?;
}
```

**VERIFICATION METHOD**:
Property test enforcing that no partition breaches `PADDED_TOKEN_BUDGET`:
```rust
#[test]
fn test_padded_cost_never_exceeds_budget() {
    let lengths = vec![10, 512, 12, 14, 512, 10, 8, 512];
    let budget = 1024;
    let groups = group_by_padded_cost(&lengths, 64, budget);
    for range in groups {
        let sub = &lengths[range];
        let max_l = *sub.iter().max().unwrap();
        let cost = sub.len() * max_l;
        assert!(cost <= budget || sub.len() == 1, "Cost {cost} exceeded budget {budget}");
    }
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Silent Text Truncation in Semantic Chunker (BUG-CHUNK-01)
- **Context**: `engine/crates/xerj-ai/src/chunker.rs`
- **What Was Expected**: Long documents split into chunks must guarantee full non-whitespace byte coverage across the document length while honoring sentence boundaries.
- **What Actually Happened**: Chunker advanced via a fixed step `(chunk_size - overlap)`. When a sentence break was identified early (e.g., at offset 380 of a 512-byte target chunk), the next chunk began at $0 + (512 - 64) = 448$. The bytes between 380 and 448 were completely omitted from indexing, dropping critical sentences from embeddings and lexical indices.
- **Evidence in Repo**: Commit `6dc137b1` review artifacts, `engine/crates/xerj-ai/src/chunker.rs` comments citing `RC4 W2 item 18`.
- **Root Cause**: Advancing a dynamic sequence cursor with a static step calculated from maximum target dimensions rather than the dynamic termination offset.
- **Remediation Code Diff**:
```rust
- // Buggy: step is computed from the initial window parameters
- let step = self.chunk_size - self.overlap;
- chunk_start_char += step;

+ // Fixed: advance relative to the actual chosen break boundary
+ chunk_start_char = break_char
+     .saturating_sub(self.overlap)
+     .max(chunk_start_char + 1);
```
- **Lesson**: Cursor increments in boundary-aligned sliding windows must be derived from the dynamic split point, guarded by `.max(prev + 1)` to enforce termination.

---

### Incident 2: Flaky Cluster CI Failures Under Heavy Core Load (BUG-RAFT-02)
- **Context**: `engine/crates/xerj-api/tests/cluster_metadata_replicates.rs`, Issue #3496, PR #3494
- **What Was Expected**: Distributed test harnesses for election, refill, and replica backfill complete deterministically across multi-threaded test runners.
- **What Actually Happened**: At system load ~150 (running 12 parallel tests), 18 of 120 test suites failed on wall-clock timeouts (`wait_leader`, `wait_replica_title`, `wait_refilled`).
- **Evidence in Repo**: Closed issue #3496: `"cluster_metadata_replicates: election/backfill wall-clock waits still fail at load ~150"`.
- **Root Cause**: Asynchronous state machine tasks (raft log replication, backfill sync) lacked monotonic synchronization primitives. The test harness used `tokio::time::sleep(wall_clock)` loops. Under CPU starvation, execution deferred past wall-clock deadlines despite the Raft state machine operating correctly.
- **Remediation Code Diff**:
```rust
- // Buggy: wall-clock timeout poll
- tokio::time::timeout(Duration::from_secs(10), async {
-     while !node.is_leader() { tokio::time::sleep(Duration::from_millis(50)).await; }
- }).await.expect("timed out waiting for one raft leader");

+ // Fixed: wait on deterministic monotonic applied index & generation counters
+ node.wait_for_applied_index(expected_raft_index).await?;
+ node.wait_for_backfill_generation(target_gen).await?;
```
- **Lesson**: Distributed systems testing must never assert convergence using wall-clock deadlines. All asynchronous transitions require observable state-machine counters (applied indexes or monotonic generation counters).

---

### Incident 3: Unnormalized Inverted Segment Race Condition (BUG-SCHEMA-03)
- **Context**: Keyword normalizer residuals, Issue #3640 / PR #3565
- **What Was Expected**: Documents indexed into dynamic templates with keyword normalizers must produce normalized tokens across inverted indexes and doc-values.
- **What Actually Happened**: When a background thread executed `_flush` concurrently with dynamic schema registration, segments drained the first document unnormalized. Additionally, queries reconstructed `KeywordNormalizers::from_schema` on every invocation, causing high CPU overhead.
- **Evidence in Repo**: Issue #3640: `"Race: if a flush is draining the first document a template maps at the moment the schema gains the field, that segment can be written unnormalized."`
- **Root Cause**: Lack of unified synchronization between segment draining (memtable freeze) and schema mutation. Schema updates were non-atomic relative to the ongoing write buffer flush.
- **Remediation Code Diff**:
```rust
- // Buggy: flush drained under its own lock, reading schema independently
- let normalizer = self.schema.read().get_normalizer(field);
- memtable.drain_to_segment(&normalizer);

+ // Fixed: acquire normalizer construction and drain under the same synchronization lock
+ let mut state = self.engine_state.write();
+ let normalizers = state.get_or_build_normalizers_cached();
+ state.memtable.drain_to_segment(&normalizers);
```
- **Lesson**: Schema versioning and in-flight segment generation must share a synchronizing lock or atomic generation token; otherwise, newly applied type normalizers will race against active segment drains.

---

### Incident 4: Missing rustls Support in External Postgres Crates (BUG-DEPS-04)
- **Context**: `engine/crates/xerj-autoindex/Cargo.toml`, PR #2999
- **What Was Expected**: Vector DB importers for pgvector support TLS (`sslmode=require`) without inflating dependency tree or requiring C-libraries (`libpq`).
- **What Actually Happened**: Early prototypes introduced `tokio-postgres 0.19` and native TLS bindings, breaking air-gapped minimal compilation profiles and conflicting with the existing workspace lockfile.
- **Evidence in Repo**: Commit `6dc137b1`: `"Replaces postgres 0.19 (tokio-postgres) with xerj-sources::pg::wire::PgConn so pgvector supports rustls TLS without adding external crates to Cargo.lock."`
- **Root Cause**: Pulling redundant external dependencies for protocols already supported within internal workspace crates.
- **Remediation Code Diff**:
```toml
- # Buggy: external dependency introduction
- postgres = { version = "0.19", features = ["with-rustls"] }

+ # Fixed: internal workspace reuse
+ xerj-sources = { path = "../xerj-sources" }
```
- **Lesson**: High-assurance workspace architectures must enforce single-responsibility wire crates to prevent transitive dependency explosion across IO bridges.

---

### Incident 5: Memory Exhaustion via Unbounded Forward Attention (BUG-MEM-05)
- **Context**: `engine/crates/xerj-ai/examples/neural_throughput.rs`
- **What Was Expected**: Ingesting large text documents into `semantic_text` fields should execute within constant resident memory ($O(1)$ batch memory headroom).
- **What Actually Happened**: A 210 KB document generated hundreds of chunks that were admitted into a single forward pass via `semantic_embedding_window_end`. The transformer attention tensor scaled quadratically with the unconstrained sequence batch, allocating multiple gigabytes of resident memory and crashing smaller nodes.
- **Evidence in Repo**: Commit comments in `neural_throughput.rs`: `"One large document, every chunk in a single call... pre-fix this arm peaks at multiple GB of resident memory."`
- **Root Cause**: The embedding scheduler omitted a global batch token ceiling (`rows × max_len`), allowing single large documents to form oversized inference batches.
- **Remediation Code Diff**:
```rust
- // Buggy: batching by passage count only
- for chunk in texts.chunks(64) {
-     embedder.forward(chunk)?;
- }

+ // Fixed: batching bounded by total token slot capacity
+ for range in group_by_padded_cost(&lengths, MAX_BATCH_ROWS, PADDED_TOKEN_BUDGET) {
+     embedder.forward(&texts[range])?;
+ }
```
- **Lesson**: Machine learning inference paths inside production databases must bound total tensor volume, not merely item counts.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Multi-Byte Character Iteration**: Rust string indexing (`&text[start..end]`) panics if `start` or `end` does not land on a UTF-8 code point boundary. All slicing must map character positions to byte positions using `.char_indices()`.
  ```rust
  // VALIDATED PATTERN: Mapping char index to safe byte slice
  let chars: Vec<(usize, char)> = text.char_indices().collect();
  let byte_start = chars[char_idx].0;
  let byte_end = if char_idx + 1 < chars.len() {
      chars[char_idx + 1].0
  } else {
      text.len()
  };
  let safe_slice = &text[byte_start..byte_end];
  ```
- **Numeric Precision in Metric Evaluation**: When computing Rank or Error Calibration (`ECE`), casting integers to floating-point numbers requires protection against zero division using explicit `f64::max`:
  ```python
  # Precision guard against zero-division in ECE/accuracy metrics
  acc_at_high_conf = round(sum(hi) / max(len(hi), 1), 4)
  spam_f1 = round(2 * p * rc / max(p + rc, 1e-9), 3)
  ```

### 2. Infinite Loop & Recursion Guards
- **Sliding-Window Progress Guarantees**: A window advancing by variable break points can stall if `break_char == chunk_start_char`. The progress invariant is strictly guaranteed by applying `.max(chunk_start_char + 1)`:
  ```rust
  chunk_start_char = break_char
      .saturating_sub(self.overlap)
      .max(chunk_start_char + 1); // GUARANTEES TERMINATION
  ```
- **Graph Traversal Depth Cap**: Directory and link traversals in `corpus_passages` must cap traversal via explicit counters and work stacks:
  ```rust
  while let Some(path) = stack.pop() {
      if files >= max_files { break; } // HARD TERMINATION
      // Process entries...
  }
  ```

### 3. UI & UX Micro-Mechanics (CLI & MCP Interactions)
- **Atomic File Swapping for CLI Benchmarks**: Diagnostic and result files written by agent CLI tools must never write partial outputs to active file paths. Output must be written to `.tmp` files and committed via atomic operating system rename operations:
  ```python
  with open(results + ".tmp", "w", encoding="utf-8") as out:
      out.write("rank\texpected\tquery\ttop3\n")
      # write entries...
  os.replace(results + ".tmp", results)  # Atomic OS-level replace prevents partial reads
  ```

### 4. Backend Concurrency & Memory Safety
- **Safetensors Memory-Mapping Invariant**: When memory-mapping neural weights, the underlying file handle must remain pinned and read-only. Safe Rust abstractions must enforce that mmapped memory is unmapped cleanly before file removal:
  ```rust
  let vb = unsafe {
      VarBuilder::from_mmaped_safetensors(
          std::slice::from_ref(&weights_path),
          DType::F32,
          &device,
      )?
  };
  ```
- **Deterministic Keyset vs Offset Pagination**: To avoid connection pool starvation and quadratic CPU scans during large-scale database migrations (Qdrant/Chroma/Postgres imports), pagination queries must use keyset cursors:
  ```sql
  -- FORBIDDEN (quadratic degradation, locks pages):
  SELECT * FROM vectors ORDER BY id LIMIT 1000 OFFSET 50000;

  -- ENFORCED INVARIANT (O(1) index seek):
  SELECT id, embedding, payload FROM vectors WHERE id > $cursor ORDER BY id ASC LIMIT 1000;
  ```

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Payload Field Collision Shield**: When importing external collections into an internal index, user payload fields named `vector` or `document` would collide with internal indexing properties. The importer must defensively remap reserved identifiers:
  ```rust
  let safe_key = match key.as_str() {
      "vector" => "payload_vector",
      "document" => "payload_document",
      _ => key.as_str(),
  };
  ```

---

## 5. The 9 Deep Learning Dimensions

### 1. Architecture
- **Layered Decoupling**: Separation between `xerj-api` (HTTP/REST wire), `xerj-cluster` (consensus), `xerj-engine` (storage and indexing), `xerj-ai` (inference runtime), and `xerj-sources` (data ingestion).
- **Subsystem State Ownership**: Storage segments are immutable once written (ZBM1 format). Updates generate new segments; compaction handles segment merges in background worker pools.

### 2. Core Abstractions
- **`TextChunker`**: Deconstructs strings into semantic, sentence-delimited token slices with configurable char/overlap boundaries.
- **`DecideModel`**: ModernBERT-based zero-shot decision pipeline evaluating dynamic sequence-pair entailment without vocabulary retraining.
- **`PgConn`**: Pure-Rust, non-blocking wire engine implementing PostgreSQL network interactions and TLS negotiation without external C-runtime bindings.

### 3. Error Handling
- **Resumable Journals**: High-volume vector imports persist atomic checkpoint files (`~/.xerj/vecimport`) recording successfully committed batch offsets.
- **Fail-Safe Ingestion Verification**: Post-import verification performs reservoir sampling of imported vectors, confirming self-top-1 retrieval and 5% RMS-perturbed retrieval consistency. Mismatches trigger non-zero exit codes (`exit(1)`).

### 4. Testing
- **Perturbation Testing**: 100/100 top-1 agreement checks on perturbed query vectors ($v' = v + \mathcal{N}(0, 0.05 \cdot \text{RMS})$) ensuring indexing precision.
- **Synthetic Throughput Microbenchmarks**: Self-contained test drivers generating reproducible string corpuses via seeded PRNGs to measure passages/second and core utilization without external test fixtures.

### 5. Security
- **Air-Gapped Operation by Default**: Outbound internet traffic strictly prohibited unless explicitly configured. No model weight autodownloading in decision heads; models load exclusively from local directory structures (`config.json`, `tokenizer.json`, `model.safetensors`).
- **Encrypted Transport**: Importers enforce TLS using `rustls`, rejecting insecure connections when configured with `sslmode=require`.

### 6. Performance
- **Zero Allocations via Microbatching**: The `group_by_padded_cost` algorithm enforces that forward passes utilize minimal token padding slots.
- **SIMD/CPU Parallelism**: Candle-based neural modules optimize sequence matrix operations on CPU, yielding high multi-core throughput without external CUDA/ROCm dependencies.

### 7. Deployment
- **Single Static Binary**: Eliminates JVM dependencies, shared library bindings, and complex runtime configuration.
- **Local State Encapsulation**: Complete runtime configuration, index files, and resume journals reside under deterministic directories (`~/.xerj/`).

### 8. Agent Patterns
- **MCP Native Integration**: Exposes model context protocol primitives allowing agents (Claude Code, Gemini CLI, Cursor) to manage memory (`xerj_memory_*`), query docs, and introspect index topologies.
- **Zero-Shot Decider Primitives**: Agents invoke `/_decide` and `/v1/systemone` endpoints to classify dynamic text against ad-hoc criteria without fine-tuning.

### 9. Data Flow
- **Ingestion Pipeline**: Raw Input $\rightarrow$ `TextChunker` $\rightarrow$ `group_by_padded_cost` $\rightarrow$ `NeuralEmbedder` $\rightarrow$ Inverted/Vector Segments $\rightarrow$ Disk Commit $\rightarrow$ Resumable Checkpoint.
- **Query Flow**: Request $\rightarrow$ Query Normalizer $\rightarrow$ Hybrid BM25/kNN Retrieval $\rightarrow$ Reciprocal Rank Fusion (RRF) $\rightarrow$ ModernBERT Reranker $\rightarrow$ JSON Response.

---

## 6. The 8 Learning Extraction Artifacts

### 1. Pattern: Dynamic-Cost Padded Tensor Micro-Batcher
A production-grade chunk grouping algorithm that balances parallel throughput against activation memory consumption.
```rust
pub fn group_by_padded_cost(
    lengths: &[usize],
    max_batch_rows: usize,
    max_padded_token_budget: usize,
) -> Vec<std::ops::Range<usize>> {
    let mut groups = Vec::new();
    let mut start = 0;
    while start < lengths.len() {
        let mut end = start;
        let mut current_max_len = 0;
        while end < lengths.len() && (end - start) < max_batch_rows {
            let next_len = lengths[end];
            let prospective_max_len = current_max_len.max(next_len);
            let prospective_rows = (end - start) + 1;
            let prospective_cost = prospective_rows * prospective_max_len;
            if prospective_cost > max_padded_token_budget && end > start {
                break;
            }
            current_max_len = prospective_max_len;
            end += 1;
        }
        groups.push(start..end);
        start = end;
    }
    groups
}
```

### 2. Rule: Zero-Gap Invariant on Boundary-Aligned Slicing
When tokenizing or chunking sequences into discrete windows, sliding step computations MUST be anchored to the actual resolved boundary index, bounded by `.max(current_start + 1)`.

### 3. Architecture Principle: Monotonic Determinism Over Wall-Clock Synchronization
In distributed storage and consensus engines, asynchronous state transitions MUST be tracked and validated via monotonically increasing state counters (Raft applied indices, generation counters), never via wall-clock sleep loops.

### 4. Failure Mode: Activation Memory Quadratic Blowup
Batching items purely by element count allows long and short documents to be combined within a single tensor allocation. This forces universal padding up to the length of the longest item, resulting in memory spikes that crash memory-constrained nodes.

### 5. Reusable Skill: Vector Ingest Verification Workflow
A rigorous verification checklist for database synchronization pipelines:
1. Extract collection metadata (dimensions, distance metrics, total records).
2. Construct target schema with matching metric operations (`cosine`, `l2_norm`, `max_inner_product`).
3. Stream records via keyset pagination in fixed-size batches using atomic journal tracking.
4. Execute reservoir sampling ($N=100$) on imported items.
5. Query target index with selected samples to confirm self-top-1 recovery ($100\%$).
6. Perturb vectors by adding $5\%$ RMS noise and compare top-1 retrieval rankings across both source and target engines.

### 6. Decision: Rejection of PyTorch / libpq Runtimes
- *Decision*: Eliminate C-dependent runtimes (`libpq`, OpenSSL, PyTorch) in favor of pure Rust stacks (`rustls`, `candle`, internal `PgConn`).
- *Rationale*: Guarantees single-command static binary compilation, cross-compilation simplicity, eliminates dynamic linking conflicts, and minimizes CVE attack surfaces.

### 7. Anti-Pattern: Unbounded Wall-Clock Deadlines in Async State Tests
```rust
// FORBIDDEN: Highly unstable across varying CI runners
loop {
    if check_state_ready() { break; }
    tokio::time::sleep(Duration::from_millis(50)).await; // FAILS under high system load!
}
```

### 8. Verification Method: Property-Based Boundary Coverage Invariant
Verify that splitting an arbitrary UTF-8 document leaves zero non-whitespace characters unassigned:
```rust
assert!(
    {
        let mut covered = vec![false; text.len()];
        for c in &chunks {
            for b in &mut covered[c.start_offset..c.end_offset] {
                *b = true;
            }
        }
        text.char_indices().all(|(i, ch)| covered[i] || ch.is_whitespace())
    },
    "TextChunker dropped non-whitespace input between chunks"
);
```

---

## 7. Actionable Agent Skill & Implementation Checklist

```markdown
### AI Coding Agent Verification Checklist: Hybrid Search & Embedding Ingestion

- [ ] 1. Text Boundary Progression
  - [ ] Does the chunking engine clamp cursor progression using `.max(current_start + 1)`?
  - [ ] Are text slices formed using byte offsets derived from `.char_indices()` to prevent UTF-8 boundary panics?
  - [ ] Is there an automated test verifying that zero non-whitespace characters are dropped between windows?

- [ ] 2. Memory & Tensor Allocation Safeguards
  - [ ] Are tensor batching loops constrained by both maximum row count AND activation volume (`rows × max_len`)?
  - [ ] Is total memory-mapped weight consumption verified before initializing inference pipelines?
  - [ ] Are dynamic sequence lengths capped via hard truncations (e.g., `MAX_TOKENS = 512`)?

- [ ] 3. Data Ingestion & Wire Mechanics
  - [ ] Does pagination across databases utilize keyset pagination (`WHERE id > $cursor`) instead of `OFFSET`?
  - [ ] Are imported schema collisions avoided by remapping reserved field identifiers (`vector` -> `payload_vector`)?
  - [ ] Is an atomic file persistence mechanism used for resumable ingestion journals?

- [ ] 4. Distributed State & Concurrency Invariants
  - [ ] Are tests free of arbitrary wall-clock sleep loops (`tokio::time::sleep`)?
  - [ ] Do cluster test assertions poll monotonic applied indices or generation counters?
  - [ ] Are schema mutations and memtable segment flushes synchronized under unified lock guards?
```

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
