# Candidate Directive: DataLoader Thread Leak & IPC Starvation in Multi-GPU NCCL Training (BUG-REUSE-01)

- **Directive ID**: `CD-REV-3B5BC9`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-nvidia-nvidia-nemotronlabs-re-use`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-nvidia-nvidia-nemotronlabs-re-use-learnings.md`
- **Observed At**: 2026-12-17T00:16:16.770Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
High-concurrency audio pipelines with large prefetch factors must persist worker processes across epochs to eliminate IPC handle thrashing and `/dev/shm` exhaustion.
```

## Identified Root Cause / Problem
Python's `multiprocessing` queue allocations allocate tensors directly into `/dev/shm`. Without `persistent_workers=True`, garbage collection of POSIX shared memory segments lags behind process recreation, exhausting file descriptors and virtual memory under a high worker-to-GPU ratio (20:1).

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
