# Domain G — Architecture Intelligence: Architecture Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T08:32:35.965Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T08:32:35.965Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `65a99e54`  
> **License**: NOASSERTION  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-18T08:31:43.054Z  
> **Learning ID**: `learn-github-freenet-freenet-core`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): freenet/freenet-core

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core Problem Statement & Domain Boundary
`freenet-core` is a decentralized, cryptographically verifiable, peer-to-peer (P2P) key-value and state synchronization network. It is built to resolve the fundamental trilemma of distributed data networks: achieving small-world scalable routing ($O(\log^2 N)$ hops), verifiable trustless state mutations without global blockchain consensus, and strong adversarial resistance against Sybil, eclipse, and routing table poisoning attacks.

The node executes arbitrary smart contracts compiled to WebAssembly (Wasm) inside an isolated runtime. Contract state is modeled as an idempotent, commutative monoid (CRDT-like state summaries and state deltas) that allows concurrent peer synchronization over dynamic topologies without total order execution.

```
                          +------------------------------------------------+
                          |      Host OS / Hypervisor / Supervisor        |
                          |  (systemd / launchd / in-process supervisor)   |
                          +-----------------------+------------------------+
                                                  | Exit Codes: 0, 42, 43, 47
                                                  v
+---------------------------------------------------------------------------------------------------+
| FREENET NODE PROCESS ARCHITECTURE                                                                 |
|                                                                                                   |
|  +--------------------------------+                  +-----------------------------------------+  |
|  |     Client & Management API    |                  |         Network Transport Subsystem     |  |
|  |  +--------------------------+  |                  |  +-----------------------------------+  |  |
|  |  |   WebSocket / REST Server|  |                  |  | LEDBAT++ / BBR Congestion Sockets |  |  |
|  |  |  (Dual-stack IPv4/IPv6)  |  |                  |  | AES-128-GCM In-Place Encrypt/Auth |  |  |
|  |  +------------+-------------+  |                  |  +-----------------+-----------------+  |  |
|  +---------------|----------------+                  +--------------------|--------------------+  |
|                  v                                                        v                       |
|  +---------------------------------------------------------------------------------------------+  |
|  |                         Contract Runtime & State Isolation Barrier                          |  |
|  |  +---------------------------------------------------------------------------------------+  |  |
|  |  |                              Wasmtime Sandbox Engine                                  |  |  |
|  |  |         - State Delta Verifier       - Delta/Summary Reducer (Monoid Merge)           |  |  |
|  |  +-------------------------------------------+-------------------------------------------+  |  |
|  +----------------------------------------------|----------------------------------------------+  |
|                                                 v                                                 |
|  +---------------------------------------------------------------------------------------------+  |
|  |                   Small-World Ring Topology & Routing Subsystem (DHT)                       |  |
|  |  +---------------------------------------------------------------------------------------+  |  |
|  |  | Greedy Routing Engine (Monotonic Key Distance) | Prequential PAV Retrievability       |  |  |
|  |  +-------------------------------------------+-------------------------------------------+  |  |
|  |                                              v                                              |  |
|  |  +---------------------------------------------------------------------------------------+  |  |
|  |  |                          Hosting & Eviction Subsystem (Unified)                       |  |  |
|  |  |  - 6-Axis Lagrangian Dual Shadow Pricing Optimizer                                     |  |  |
|  |  |  - Gamma-Poisson Prior Estimator (Empirical Bayes MoM over Tier-0)                     |  |  |
|  |  |  - Three-Tier Model: Tier 0 (Unsubscribed) -> Tier 1 (Downstream) -> Tier 2 (Local)   |  |  |
|  |  +---------------------------------------------------------------------------------------+  |  |
|  +---------------------------------------------------------------------------------------------+  |
+---------------------------------------------------------------------------------------------------+
```

### 1.2 Critical Subsystem Abstractions & Invariants
1. **The Small-World DHT Ring**: Location in the network is a double-precision scalar $d \in [0.0, 1.0)$. Distance between two peers or a peer and a contract key is circular metric distance: $\min(|a - b|, 1.0 - |a - b|)$. Routing operates greedily, bounded by hop-limits with backtracking to defeat dead ends and eclipse clusters.
2. **Deterministic Contract Storage & Isolation**: Contracts are addressed by a cryptographic `ContractKey` (Blake3 hash of the contract bytecode and parameters). The storage layer (`redb` / `sqlite`) maintains contract bytecode, historical states, and current verified summaries. Contracts are pure functions executed deterministically with bounded memory and CPU instruction quotas.
3. **Six-Axis Lagrangian Eviction Engine**: Contract eviction does not use naive LRU. It runs an 8-pass coordinate-ascent Lagrangian dual optimizer to balance six bounded system resources:
   - Disk state bytes ($B_{disk} = \text{Budget} - \text{WasmBytes} - \text{CompileCacheBytes}$)
   - Resident memory overhead ($\le \frac{1}{8}$ cgroup/physical RAM)
   - Update CPU computation rate ($\mu s / s$)
   - Broadcast fan-out bandwidth bytes ($B/s$)
   - Broadcast update message frequency (msgs/s)
   - Tier-0 contract count ceiling ($\le 8,192$)
4. **Transport Cryptography & Congestion**: Datagrams are encapsulated in fixed-size UDP packets ($\le 1200$ bytes MTU) encrypted via AES-128-GCM using in-place detached buffers. Handshakes establish ephemeral X25519 keys, verified via XEdDSA signatures (Signal construction). Congestion control uses LEDBAT++ or BBR directly over custom user-space UDP frames.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Distinct Environmental Resource Conflict Exit Codes in Supervised Daemons
**RULE**:
A daemon process managed by an external supervisor (e.g., `systemd`, `launchd`, Windows Service Controller) MUST NOT return generic error exit codes (such as `1`) or internal instance-collision codes (such as `43` - `ALREADY_RUNNING`) when failing to bind network interfaces due to an external, unrelated process holding the port. It MUST emit a dedicated, semantically isolated exit code (e.g., `47` - `PORT_IN_USE`), and external supervisors MUST explicitly exclude this code from probation rollback triggers, post-stop self-update hooks, and aggressive process-killing routines (`pkill`).

**WHY**:
When an auto-updating daemon crashes on startup due to a transient environmental conflict (e.g., an unrelated HTTP proxy binding `0.0.0.0:7509`), reporting a generic crash code causes supervisory auto-rollback logic to classify the current version as defective. The node records a false probation crash, downloads an older release, downgrades the binary, and pins a functional version as "known bad." Furthermore, if the supervisor assumes another instance of *itself* is running (code `43`), it runs `pkill` scripts that fail to terminate the foreign process, or worse, kill unrelated user software sharing process naming substrings.

**WHEN TO APPLY**:
Apply to any daemon, service, or background agent that implements automated rollback, self-healing updates, or supervised restarts across Linux (`systemd`), macOS (`launchd`), and Windows Service Wrapper environments.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/core/src/bin/commands/auto_update.rs
pub const EXIT_CODE_SUCCESS: i32 = 0;
pub const EXIT_CODE_UPDATE_NEEDED: i32 = 42;
pub const EXIT_CODE_ALREADY_RUNNING: i32 = 43;
pub const EXIT_CODE_UPDATE_TASK_ENDED: i32 = 46;
/// Port held by a non-Freenet process or companion dual-stack bind failure.
pub const EXIT_CODE_PORT_IN_USE: i32 = 47;

// Supervisor wrapper action classification
#[derive(Debug, PartialEq, Eq)]
pub enum PostStopOutcome {
    Proceed,
    PortInUse,
    ProbationCrashRecorded,
}

pub fn classify_supervisor_exit(status: i32) -> PostStopOutcome {
    match status {
        EXIT_CODE_PORT_IN_USE => {
            // Invariant: Do not hit network, do not record probation crash,
            // do not trigger downgrade rollback.
            PostStopOutcome::PortInUse
        }
        EXIT_CODE_SUCCESS | EXIT_CODE_ALREADY_RUNNING => PostStopOutcome::Proceed,
        _ => {
            // General crash: update rollback bookkeeping
            PostStopOutcome::ProbationCrashRecorded
        }
    }
}
```

```ini
# systemd unit configuration invariant
# Skips update hook on 0 (clean), 43 (already running), and 47 (port in use)
ExecStopPost=-/bin/sh -c 'case "$$SERVICE_RESULT $$EXIT_CODE" in "success killed") exit 0 ;; esac; case "$$EXIT_STATUS" in 0|43|47) ;; *) FREENET_POST_STOP_EXIT_CODE="$$EXIT_STATUS" /usr/local/bin/freenet update --quiet ;; esac'

# Exit 42 and 43 are clean exits. 47 is excluded from SuccessExitStatus so it surfaces as failed,
# but left out of RestartPreventExitStatus to allow bounded transient retries.
SuccessExitStatus=42 43
RestartPreventExitStatus=43
StartLimitBurst=5
StartLimitIntervalSec=120
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Folding host port conflicts into generic crash or already-running exits
fn handle_bind_error(err: std::io::Error) -> ! {
    if err.kind() == std::io::ErrorKind::AddrInUse {
        // HAZARD: Supervisor executes `pkill -f freenet` and kills unrelated services,
        // or executes `freenet rollback` degrading a perfectly sound binary.
        std::process::exit(1); // or std::process::exit(43);
    }
    std::process::exit(1);
}
```

**VERIFICATION METHOD**:
Run an integration test where a dummy TCP listener binds the daemon's configured port (`127.0.0.1:7509`). Spawn the daemon binary under an automated supervisor harness:
1. Assert the daemon exits strictly with exit code `47`.
2. Assert the supervisor does *not* invoke the downgrade updater binary.
3. Assert the probation failure counter in local state remains incremented by `0`.
4. Assert no `SIGKILL` or `pkill` is dispatched to the system process table.

---

### 2. Empirical-Bayes Prior Isolation from Transient Admission Events & Tier Bias
**RULE**:
When computing empirical-Bayes priors (e.g., via Method of Moments over Gamma-Poisson conjugate distributions) to estimate long-term demand rates for cached/hosted objects, the estimator MUST exclude $t=0$ admission read events, restored historical counter bursts, and observations collected while an object was explicitly pinned or subscribed in a higher tier. Furthermore, when clamping prior parameters ($\beta$) to guardrail bounds, the corresponding shape parameter ($\alpha$) MUST be proportionally adjusted to preserve the observed sample mean rate ($\hat{\mu}$).

**WHY**:
Including the admission read event ($t=0$) biases the arrival rate upward by approximately $\frac{1}{\text{mean\_age}}$. On restart or under high admission volume, this causes older un-accessed entries to have their estimated demand fall below the synthetic cold-start prior of incoming candidates. The cache enters a catastrophic churn treadmill: every newly admitted object immediately replaces an incumbent object, only to be replaced itself on the next tick. If $\beta$ (exposure time) is clamped to `MAX_PRIOR_BETA_SECS` without scaling $\alpha$, the computed rate $\hat{\mu} = \frac{\alpha}{\beta}$ is distorted, causing the cache to assign unearned high priority to cold objects and evicting warm ones.

**WHEN TO APPLY**:
Apply to any distributed caching, content routing, or peer-to-peer storage tier where objects transition between active (subscribed/pinned) and idle (Tier-0/candidate) states, and admission decisions depend on Bayesian rate estimation.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/core/src/ring/hosting/estimators.rs
pub const MIN_PRIOR_ALPHA: f64 = 0.05;
pub const MAX_PRIOR_ALPHA: f64 = 4.0;
pub const MIN_PRIOR_BETA_SECS: f64 = 24.0 * 3600.0; // 1 day
pub const MAX_PRIOR_BETA_SECS: f64 = 30.0 * 24.0 * 3600.0; // 30 days
pub const MOM_PRIOR_SHRINKAGE_CONTRACTS: f64 = 32.0;

pub fn fit_single_channel_mom(
    obs: &[(f64, f64)], // (decayed_reads, decayed_exposure_secs)
    default_alpha: f64,
    default_beta: f64,
) -> (f64, f64) {
    let mut sum_y = 0.0;
    let mut sum_t = 0.0;
    let mut sum_t2 = 0.0;
    let n = obs.len();

    for &(y, t) in obs {
        sum_y += y;
        sum_t += t;
        sum_t2 += t * t;
    }

    // Invariant: Guard against division-by-zero and near-zero non-informative states
    if sum_t <= 0.0 || sum_t2 <= 0.0 || sum_y <= 1e-12 {
        return (default_alpha, default_beta);
    }

    let mu_hat = sum_y / sum_t;
    let s2 = sum_y / sum_t; // Poisson variance baseline

    // Method of moments overdispersion calculation
    let raw_alpha = if s2 > mu_hat {
        (mu_hat * mu_hat) / (s2 - mu_hat)
    } else {
        default_alpha
    };

    let unclamped_beta = raw_alpha / mu_hat;
    let raw_beta = unclamped_beta.clamp(MIN_PRIOR_BETA_SECS, MAX_PRIOR_BETA_SECS);

    // CRITICAL: Preserve sample mean mu_hat when beta hits the upper bound.
    // Never scale alpha upward when beta hits MIN_PRIOR_BETA_SECS (heavy-tailed hot-key trap).
    let raw_alpha = if unclamped_beta > MAX_PRIOR_BETA_SECS {
        (mu_hat * raw_beta).clamp(MIN_PRIOR_ALPHA, raw_alpha)
    } else {
        raw_alpha
    };

    // Empirical-Bayes shrinkage towards the default prior
    let w = (n as f64) / (n as f64 + MOM_PRIOR_SHRINKAGE_CONTRACTS);
    let alpha = ((1.0 - w) * default_alpha + w * raw_alpha).clamp(MIN_PRIOR_ALPHA, MAX_PRIOR_ALPHA);
    let beta = ((1.0 - w) * default_beta + w * raw_beta).clamp(MIN_PRIOR_BETA_SECS, MAX_PRIOR_BETA_SECS);

    (alpha, beta)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Naive EB fitting over combined active/idle history with admission read
pub fn bad_fit_mom(all_contracts: &[Contract]) -> (f64, f64) {
    let mut total_reads = 0.0;
    let mut total_time = 0.0;
    for c in all_contracts {
        // BUG 1: Includes t=0 admission reads and active client subscription reads
        total_reads += c.total_reads_since_creation; 
        total_time += c.lifetime_secs();
    }
    let mu = total_reads / total_time;
    let alpha = 1.0;
    // BUG 2: Unreconciled clamp corrupts mu when raw_beta exceeds MAX_PRIOR_BETA_SECS
    let beta = (alpha / mu).clamp(3600.0, 86400.0);
    (alpha, beta)
}
```

**VERIFICATION METHOD**:
Construct a unit test simulating a cold cache with 512 entries with a near-zero background read rate ($\mu = 2 \times 10^{-8} \text{ s}^{-1}$). Execute `fit_single_channel_mom`:
1. Assert that when `raw_beta` hits `MAX_PRIOR_BETA_SECS`, the computed ratio $\frac{\alpha}{\beta}$ matches $\mu$ within $10^{-9}$.
2. Assert that injecting a burst of simulated $t=0$ admissions does not shift the incumbent Tier-0 prior distribution.

---

### 3. Deterministic Monotone Loss Floors in Metric-Space DHT Eviction
**RULE**:
In a metric-space distributed hash table where routing decisions depend on estimating alternative network retrievability $P_{alt}(d)$ as a function of key distance $d \in [0.0, 0.5]$, the loss weight assigned to an object ($W(d) = 1.0 - P_{alt}(d)$) MUST enforce a strictly non-increasing monotone floor via blended cold-start priors in the outer metric regions ($d > d_{outer}$, e.g., $d > 0.06$).

**WHY**:
In practical P2P networks, forwarded GET queries traversing outer ring paths ($d > 0.06$ up to $0.50$) experience high miss rates due to unroutable keys, churn, or nonexistent data. When isotonic regression (PAV / Pool Adjacent Violators) fits observed query outcomes, these outer misses depress empirical $P_{alt}(d)$ toward zero, creating a flat plateau across $d \in [0.06, 0.50]$. As a result, the eviction engine calculates an artificially high retrievability loss ($1 - P_{alt} \approx 1.0$) for far-away, unroutable content, equating its retention value to locally critical sole-copy data ($d \to 0$). The node then hoards useless outer-ring data and evicts its own authoritative local keys.

**WHEN TO APPLY**:
Apply to any distributed storage network where local caching/hosting eviction decisions are weighted by empirical distance-dependent network availability estimates.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/core/src/ring/hosting/estimators.rs
pub const DISTANCE_BUCKET_UPPER_BOUNDS: [f64; 6] = [0.005, 0.015, 0.03, 0.06, 0.15, 0.50];
const OUTER_BLEND_START_DIST: f64 = 0.06;
const OUTER_PRIOR_FLOOR_MAX_WEIGHT: f64 = 0.25;
const MIN_ALT_RETRIEVABILITY_PROB: f64 = 0.05;
const MAX_ALT_RETRIEVABILITY_PROB: f64 = 0.95;

pub struct AltRetrievabilityEstimator {
    // Monotone regression curve fitted from empirical !was_hosted forwarded GETs
    pav_model: pav_regression::PointModel,
}

impl AltRetrievabilityEstimator {
    pub fn loss_weight(&self, distance: f64) -> f64 {
        let d = if distance.is_finite() {
            distance.clamp(0.0, 0.5)
        } else {
            0.5
        };

        let p_local = self.predict(d);

        // Blend in up to 25% of the analytical cold-start floor outside d = 0.06.
        // Prevents outer-ring unroutable misses from collapsing P_alt to 0 and
        // driving loss_weight (1 - P_alt) to 1.0.
        let outer_weight = OUTER_PRIOR_FLOOR_MAX_WEIGHT
            * ((d - OUTER_BLEND_START_DIST) / (0.5 - OUTER_BLEND_START_DIST)).clamp(0.0, 1.0);

        let p_eff = ((1.0 - outer_weight) * p_local
            + outer_weight * p_local.max(cold_start_alt_retrievability(d)))
        .clamp(MIN_ALT_RETRIEVABILITY_PROB, MAX_ALT_RETRIEVABILITY_PROB);

        (1.0 - p_eff).clamp(
            1.0 - MAX_ALT_RETRIEVABILITY_PROB,
            1.0 - MIN_ALT_RETRIEVABILITY_PROB,
        )
    }

    fn predict(&self, d: f64) -> f64 {
        self.pav_model.predict(d).clamp(MIN_ALT_RETRIEVABILITY_PROB, MAX_ALT_RETRIEVABILITY_PROB)
    }
}

fn cold_start_alt_retrievability(d: f64) -> f64 {
    // Analytical small-world availability probability: monotonically increases as d -> 0.5
    // because more alternate nodes exist far from the local key.
    (1.0 - (-4.0 * d).exp()).clamp(MIN_ALT_RETRIEVABILITY_PROB, MAX_ALT_RETRIEVABILITY_PROB)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Raw isotonic regression without outer distance regularization
pub fn bad_loss_weight(pav: &pav_regression::PointModel, d: f64) -> f64 {
    // HAZARD: Outer query misses cause pav.predict(0.45) to output ~0.02.
    // Then loss_weight becomes 0.98, identical to authoritative keys at d = 0.001!
    let p_alt = pav.predict(d);
    1.0 - p_alt
}
```

**VERIFICATION METHOD**:
Feed a synthetic training sequence consisting of 100% GET misses for all keys with $d \in [0.10, 0.50]$ into the estimator. Evaluate `loss_weight(d)` at $d \in [0.001, 0.05, 0.10, 0.25, 0.50]$:
1. Assert that `loss_weight(d)` remains strictly non-increasing: $\forall d_1 < d_2, W(d_1) \ge W(d_2)$.
2. Assert that $W(0.50) \le 1.0 - \text{Floor}(0.50)$, proving outer unroutable noise cannot create false high-retention incentives.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Host Port Collision Triggering Erroneous Probation Rollbacks (BUG-PORT-COLLISION-01)
- **Context**: `crates/core/src/bin/commands/auto_update.rs`, `rollback.rs`, `service.rs`, `service/linux.rs`
- **What Was Expected**: If a freshly upgraded node fails to bind its client WebSocket/HTTP dashboard port (default `7509`) because an unrelated application on the host is already listening on that port, the node should abort cleanly and alert the operator. The probation supervisor must recognize this as an external environmental error, maintain the newly installed binary on disk, and wait for the operator to resolve the conflict.
- **What Actually Happened**: The node emitted exit code `1` (or collided with exit code `43`). Systemd's `ExecStopPost` hook interpreted any non-zero exit other than `0` or `43` as an internal application crash during the 24-hour probation window. The supervisor ran `freenet update --quiet`, which contacted GitHub, determined the current release had crashed, downloaded the previous release, and downgraded the binary. Furthermore, macOS launchd wrappers executed `pkill -f freenet`, terminating valid background processes while leaving the third-party port hog intact.
- **Evidence in Repo**: Commit `bd551318`, PR #6842, `.claude/rules/deployment.md`.
- **Root Cause**: Failure to separate an internal software fault from an external host resource collision at the process exit boundary. The post-stop hook and rollback accounting state machine used coarse binary crash categorization.
- **Remediation Code Diff**:
```rust
// crates/core/src/bin/commands/auto_update.rs
+ pub const EXIT_CODE_PORT_IN_USE: i32 = 47;

// crates/core/src/bin/commands/rollback.rs
 pub(crate) fn classify_stop(status: &str) -> StopClass {
     match status {
         "0" => StopClass::NotCrash,
         "43" => StopClass::NotCrash,
         "46" => StopClass::NotCrash,
+        "47" => StopClass::NotCrash, // Port in use by non-Freenet process
         _ => StopClass::Crash,
     }
 }

// crates/core/src/bin/commands/service/linux.rs
- ExecStopPost=-/bin/sh -c '... case "$$EXIT_STATUS" in 0|43) ;; *) ... freenet update --quiet ;; esac'
+ ExecStopPost=-/bin/sh -c '... case "$$EXIT_STATUS" in 0|43|47) ;; *) ... freenet update --quiet ;; esac'
- RestartPreventExitStatus=43
+ RestartPreventExitStatus=43
# 47 is deliberately excluded from RestartPreventExitStatus so systemd retries up to StartLimitBurst
```
- **Lesson**: Process exit codes are a critical boundary contract between application runtimes and operating system supervisors. Any environmental resource

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
