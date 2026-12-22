# Domain G — Architecture Intelligence: Architecture Intelligence: qdrant/qdrant Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "qdrant/qdrant",
  "source_url": "https://github.com/qdrant/qdrant",
  "source_version": "59dc45d1",
  "license": "Apache-2.0",
  "timestamp": "2026-12-22T02:12:31.584Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-qdrant-qdrant",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [qdrant/qdrant](https://github.com/qdrant/qdrant) (Revision: `59dc45d1`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-22T02:12:31.584Z`  
> **Learning ID**: `learn-github-qdrant-qdrant`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from qdrant/qdrant:

# Forensic Learning Record (Deep Inspection): qdrant/qdrant

> **Canonical Artifact**: `07_PROJECT_LEARNING/qdrant-qdrant-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/qdrant/qdrant](https://github.com/qdrant/qdrant))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-22T02:12:29.288Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `qdrant/qdrant`
- **Description**: Qdrant - High-performance, massive-scale Vector Database and Vector Search Engine for the next generation of AI. Also available in the cloud https://cloud.qdrant.io/
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 36130 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `lib/collection/src/collection/state_management.rs`
```
#[cfg(test)]
mod tests;

use std::collections::HashSet;
use std::num::NonZeroU32;

use ahash::AHashMap;
use common::ambient::AmbientFutureExt;
use common::reason::reason;
use futures::StreamExt as _;
use futures::stream::FuturesUnordered;

use crate::collection::Collection;
use crate::collection::payload_index_schema::PayloadIndexSchema;
use crate::collection_state::{ShardInfo, State};
use crate::config::{CollectionConfigInternal, CollectionParams};
use crate::operations::cluster_ops::ReshardingDirection;
use crate::operations::types::{CollectionError, CollectionResult};
use crate::shards::replica_set::ShardReplicaSet;
use crate::shards::resharding::ReshardState;
use crate::shards::shard::{PeerId, ShardId};
use crate::shards::shard_holder::ShardTransferChange;
use crate::shards::shard_holder::shard_mapping::ShardKeyMapping;
use crate::shards::shard_trait::WaitUntil;
use crate::shards::transfer::ShardTransfer;

impl Collection {
    pub async fn check_config_compatible(
        &self,
        config: &CollectionConfigInternal,
    ) -> CollectionResult<()> {
        self.collection_config
            .read()
            .await
            .params
            .check_compatible(&config.params)
    }

    pub async fn apply_state(
        &self,
        state: State,
        this_peer_id: PeerId,
        abort_transfer: impl FnMut(ShardTransfer),
    ) -> CollectionResult<()> {
        let State {
            config,
            shards,
            resharding,
            transfers,
            shards_key_mapping,
            payload_index_schema,
        } = state;

        // Used to detect which named vectors have changed after applying new config
        let old_collection_config = self.collection_config.read().await.params.clone();

        // Apply config first so that any replica created by apply_shard_info uses the target schema.
        let new_config = config.clone();

        // A higher shard_number is persisted in `apply_shard_info`, once the new shards exist
        let target_shard_number = config.params.shard_number;
        let mut config = config;
        config.params.shard_number = old_collection_config.shard_number.min(target_shard_number);

        self.apply_config(config).await?;
        self.apply_shard_transfers(transfers, this_peer_id, abort_transfer)
            .await?;
        self.mark_receivers_of_missed_abort(resharding.as_ref(), &shards)
            .await?;
        self.apply_reshard_state(resharding).await?;
        self.apply_shard_info(shards, shards_key_mapping, target_shard_number)
            .await?;
        self.apply_payload_index_schema(payload_index_schema)
            .await?;
        // Reconcile named vectors at the segment level to match the new config.
        // This ensures segments have the correct vector storages after a Raft snapshot.
        self.apply_vector_name_schema(old_collection_config, &new_config)
            .await?;
        // The snapshot may have ended transfers or a resharding that blocked a marked shard
        self.trigger_marker_cleanup();
        Ok(())
    }

    /// Mark receivers of a scale-down that consensus aborted while this peer was behind
    ///
    /// The regular abort marks them, but a Raft snapshot skips it.
    async fn mark_receivers_of_missed_abort(
        &self,
        new_resharding: Option<&ReshardState>,
        new_shards: &AHashMap<ShardId, ShardInfo>,
    ) -> CollectionResult<()> {
        let shard_holder = self.shards_holder.read().await;
        let Some(old) = shard_holder.resharding_state() else {
            return Ok(());
        };
        // A scale-down restarted with the same uuid restarts at an earlier stage or with another
        // key, its abort still left copies
        if old.direction != ReshardingDirection::Down
            || new_resharding.is_some_and(|new| new.continues(&old))
        {
            return Ok(());
        }
        // The leaving shard is gone if the scale-down finished
        if !new_shards.contains_key(&old.shard_id) {
            return Ok(());
        }

        log::info!(
            "Marking shards of collection {} for cleanup, consensus aborted resharding {} while this peer was behind",
            self.id,
            old.uuid,
        );
        shard_holder
            .mark_receivers(old.shard_key.as_ref(), old.shard_id)
            .await
    }

    async fn apply_shard_transfers(
        &self,
        shard_transfers: HashSet<ShardTransfer>,
        this_peer_id: PeerId,
        mut abort_transfer: impl FnMut(ShardTransfer),
    ) -> CollectionResult<()> {
        let old_transfers = self
            .shards_holder
            .read()
            .await
            .shard_transfers
            .read()
            .clone();
        for transfer in old_transfers.difference(&shard_transfers) {
            // This transfer finished or was aborted in consensus while this peer was too far
            // behind to receive the corresponding log entries, so the regular finish/abort
            // handlers never ran here. Clean up leftover transfer state explicitly. Otherwise, if
            // this peer is the transfer source, its local shard stays proxified forever and keeps
            // forwarding updates to a peer that may not have the shard anymore — which fails
            // snapshot application itself (on payload index updates) and prevents this peer from
            // ever catching up with consensus.
            log::debug!("Cleaning up stale shard transfer: {transfer:?}");

            self.transfer_tasks
                .lock()
                .await
                .stop_task(&transfer.key())
                .await;

            if transfer.from == this_peer_id {
                let shard_holder = self.shards_holder.read().await;
                if let Some(replica_set) = shard_holder.get_shard(transfer.shard_id) {
                    // Discard proxy state instead of flushing it to the remote: replica states in
                    // the same snapshot already reflect the transfer outcome, and the target may
                    // not have the shard anymore
                    replica_set.discard_proxy_local().await;
                }
            }

            // Notify any tasks waiting for this transfer to end
            let _ = self
                .shards_holder
                .read()
                .await
                .shard_transfer_changes
                .send(ShardTransferChange::Abort(transfer.key()));
        }
        for transfer in shard_transfers.difference(&old_transfers) {
            if transfer.from == this_peer_id {
                // Abort transfer as sender should not learn about the transfer from snapshot
                // If this happens it mean the sender is probably outdated and it is safer to abort
                abort_transfer(transfer.clone());
                // Since we remove the transfer from our list below, we don't invoke regular abort logic on this node
                // Do it here explicitly so we don't miss a silent abort change
                let _ = self
                    .shards_holder
                    .read()
                    .await
                    .shard_transfer_changes
                    .send(ShardTransferChange::Abort(transfer.key()));
            }
        }
        self.shards_holder
            .write()
            .await
            .shard_transfers
            .write(|transfers| *transfers = shard_transfers)?;
        Ok(())
    }

    async fn apply_reshard_state(&self, resharding: Option<ReshardState>) -> CollectionResult<()> {
        // We don't have to explicitly abort resharding or bump shard replica states, because:
        // - peers are not driving resharding themselves
        // - ongoing (resharding) shard transfers are explicitly updated
        // - shard replica set states are explicitly updated
        self.shards_holder
            .write()
            .await
            .resharding_state
            .write(|state| *state = resharding)?;
        Ok(())
    }

    async fn apply_config(&self, mut new_config: CollectionConfigInternal) -> CollectionResult<()> {
        let recreate_optimizers;

        {
            let mut config = self.collection_config.write().await;

            // A missing UUID on either side belongs to a collection created outside of consensus,
            // so take whichever UUID is known
            let is_uuid_assigned = match (config.uuid, new_config.uuid) {
                (Some(existing), Some(snapshot)) => {
                    if existing != snapshot {
                        return Err(CollectionError::service_error(format!(
                            "collection {} UUID mismatch: \
                             UUID of existing collection is different from UUID of collection in Raft snapshot: \
                             existing collection UUID: {existing}, Raft snapshot collection UUID: {snapshot}",
                            self.id,
                        )));
                    }
                    false
                }
                (Some(existing), None) => {
                    new_config.uuid = Some(existing);
                    false
                }
                (None, Some(_)) => true,
                (None, None) => false,
            };

            if let Err(err) = config.params.check_compatible(&new_config.params) {
                // Stop consensus with a service error, if new config is incompatible with current one.
                //
                // We expect that `apply_config` is only called when configs are compatible, otherwise
                // collection have to be *recreated*.
                return Err(CollectionError::service_error(err.to_string()));
            }

            // Destructure `new_config`, to ensure we compare all config fields. Compiler would
            // complain, if new field is added to `CollectionConfig` struct, but not destructured
            // explicitly. We
```

### Core Architecture Module: `lib/collection/src/collection_manager/segments_searcher/rescore.rs`
```
use std::sync::Arc;
use std::time::Duration;

use common::ambient;
use common::ambient::hw;
use futures::TryStreamExt;
use futures::stream::FuturesUnordered;
use segment::common::operation_error::OperationError;
use segment::data_types::query_context::FormulaContext;
use segment::types::ScoredPoint;
use shard::search_result_aggregator::BatchResultAggregator;
use shard::segment_holder::locked::LockedSegmentHolder;
use tokio_util::task::AbortOnDropHandle;

use super::SegmentsSearcher;
use crate::common::adaptive_handle::AdaptiveSearchHandle;
use crate::operations::types::{CollectionError, CollectionResult};

impl SegmentsSearcher {
    /// Rescore results with a formula that can reference payload values.
    ///
    /// Aggregates rescores from the segments.
    pub async fn rescore_with_formula(
        segments: LockedSegmentHolder,
        arc_ctx: Arc<FormulaContext>,
        runtime_handle: &AdaptiveSearchHandle,
        timeout: Duration,
    ) -> CollectionResult<Vec<ScoredPoint>> {
        let limit = arc_ctx.limit;

        let mut futures = {
            let segments: Vec<_> = {
                let Some(segments_guard) = segments.try_read_for(timeout) else {
                    return Err(CollectionError::timeout(timeout, "rescore_with_formula"));
                };
                // Collect the segments first so we don't lock the segment holder during the operations.
                segments_guard
                    .non_appendable_then_appendable_segments()
                    .collect()
            };

            segments
                .into_iter()
                .map(|segment| {
                    let handle = runtime_handle.spawn_blocking({
                        let arc_ctx = arc_ctx.clone();
                        let handoff = ambient::current();
                        let cpu_utilization = hw::cpu_utilization();
                        move || {
                            let _scope = handoff.enter_guard();
                            cpu_utilization
                                .measure(|| segment.get().read().rescore_with_formula(arc_ctx))
                        }
                    });
                    AbortOnDropHandle::new(handle)
                })
                .collect::<FuturesUnordered<_>>()
        };

        let mut segments_results = Vec::with_capacity(futures.len());
        while let Some(result) = futures.try_next().await? {
            segments_results.push(result?)
        }

        // use aggregator with only one "batch"
        let mut aggregator = BatchResultAggregator::new(std::iter::once(limit));
        aggregator.update_point_versions(segments_results.iter().flatten());
        aggregator.update_batch_results(0, segments_results.into_iter().flatten());
        let top =
            aggregator.into_topk().into_iter().next().ok_or_else(|| {
                OperationError::service_error("expected first result of aggregator")
            })?;

        Ok(top)
    }
}

```

### Core Architecture Module: `lib/collection/src/collection_manager/segments_searcher/shard_rescore.rs`
```
//! Rescoring of quantized search results once per shard, after merging the segments: the
//! shard side of [`SegmentSearch::Candidates`]. Which segments return candidates, and how
//! many, is decided in `search_plan`.
//!
//! 1. The shard merges the candidates of all segments, dropping outdated versions, and keeps
//!    the best `oversampling * limit` by quantized score. Quantized scores of different
//!    segments are compared here: they all approximate the same original score, as within
//!    one segment.
//! 2. Each kept candidate is rescored with its original vector, in the segment that found it
//!    ([`ReadSegmentEntry::rescore_at`]), one blocking task per segment for all requests.
//!    A segment reads payload and vectors for its best `limit` rescored points only.
//! 3. The rescored candidates are merged with the final results of the other segments.
//!
//! [`SegmentSearch::Candidates`]: super::search_plan::SegmentSearch::Candidates
//! [`ReadSegmentEntry::rescore_at`]: segment::entry::entry_point::ReadSegmentEntry::rescore_at

use std::time::Duration;

use segment::data_types::query_context::SegmentQueryContext;
use segment::data_types::vectors::QueryVector;
use segment::types::{PointAtOffset, ScoredPoint};
use shard::search::{BatchSearchParams, CoreSearchRequestBatch};

use super::BatchOffset;
use crate::collection_manager::holders::segment_holder::LockedSegment;
use crate::operations::types::{CollectionError, CollectionResult};

/// Candidates of one request to rescore in one segment.
pub(super) struct RescoreJob {
    pub batch_id: BatchOffset,
    pub points: Vec<PointAtOffset>,
}

/// Rescores candidates in the segment that found them, with the original vectors, and reads
/// their payload and vectors as the request asks.
///
/// Returns the rescored points of each job, best first. A candidate the segment no longer
/// holds as it found it is left out.
pub(super) fn rescore_in_segment(
    segment: LockedSegment,
    request: &CoreSearchRequestBatch,
    jobs: Vec<RescoreJob>,
    segment_query_context: &SegmentQueryContext,
    timeout: Duration,
) -> CollectionResult<Vec<(BatchOffset, Vec<ScoredPoint>)>> {
    if segment_query_context.is_stopped() {
        return Err(CollectionError::cancelled(
            "Rescoring in segment was cancelled",
        ));
    }

    let locked_segment = segment.get();
    let Some(read_segment) = locked_segment.try_read_for(timeout) else {
        return Err(CollectionError::timeout(timeout, "rescore"));
    };

    jobs.into_iter()
        .map(|RescoreJob { batch_id, points }| {
            let search = &request.searches[batch_id];
            let params = BatchSearchParams::from(search);
            let query_vector = QueryVector::from(search.query.clone());
            let rescored = read_segment.rescore_at(
                params.vector_name,
                &query_vector,
                &points,
                // The segment has no more points than that in the final results
                search.limit + search.offset,
                &params.with_payload,
                &params.with_vector,
                segment_query_context,
            )?;
            Ok((batch_id, rescored))
        })
        .collect()
}

```

### Core Architecture Module: `lib/collection/src/collection_state.rs`
```
use std::collections::{HashMap, HashSet};

use ahash::AHashMap;
use serde::{Deserialize, Serialize};

use crate::collection::payload_index_schema::PayloadIndexSchema;
use crate::config::CollectionConfigInternal;
use crate::shards::replica_set::replica_set_state::ReplicaState;
use crate::shards::resharding::ReshardState;
use crate::shards::shard::{PeerId, ShardId};
use crate::shards::shard_holder::shard_mapping::ShardKeyMapping;
use crate::shards::transfer::ShardTransfer;

#[derive(Debug, Serialize, Deserialize, Clone, PartialEq, Eq)]
pub struct ShardInfo {
    pub replicas: HashMap<PeerId, ReplicaState>,
}

#[derive(Debug, Serialize, Deserialize, Clone, PartialEq)]
pub struct State {
    pub config: CollectionConfigInternal,
    pub shards: AHashMap<ShardId, ShardInfo>,
    pub resharding: Option<ReshardState>,
    #[serde(default)]
    pub transfers: HashSet<ShardTransfer>,
    #[serde(default)]
    pub shards_key_mapping: ShardKeyMapping,
    #[serde(default)]
    pub payload_index_schema: PayloadIndexSchema,
}

```

### Core Architecture Module: `lib/collection/src/common/file_utils.rs`
```
use std::path::{Path, PathBuf};

use fs_err::tokio as tokio_fs;
use fs_extra::dir::CopyOptions;

use crate::operations::types::{CollectionError, CollectionResult};

/// Move directory from one location to another
///
/// Handles the case when the source and destination are on different filesystems.
/// If destination directory exists, the contents of the source directory are moved
/// into the destination directory, preserving existing files in the destination.
///
/// # Cancel safety
///
/// This function is cancel safe.
///
/// If the future is dropped, moving the directory will either fully complete or not start at all.
/// With the exception of file IO errors in which case data may be partially moved.
pub async fn move_dir(from: impl Into<PathBuf>, to: impl Into<PathBuf>) -> CollectionResult<()> {
    let from = from.into();
    let to = to.into();

    log::trace!("Renaming directory {} to {}", from.display(), to.display());

    let Err(err) = tokio_fs::rename(&from, &to).await else {
        return Ok(());
    };

    log::trace!(
        "Failed to rename directory {} to {}: {err}",
        from.display(),
        to.display(),
    );

    // TODO: Only retry to move directory, if error kind is `CrossesDevices` or `AlreadyExists`?
    //
    // match err.kind() {
    //     io::ErrorKind::AlreadyExists | io::ErrorKind::CrossesDevices => (),
    //     _ => {
    //         return Err(CollectionError::service_error(format!(
    //             "failed to rename directory {} to {}: {err}",
    //             from.display(),
    //             to.display(),
    //         )));
    //     }
    // }

    tokio::task::spawn_blocking(move || {
        if !to.exists() {
            log::trace!("Creating destination directory {}", to.display());

            fs_err::create_dir(&to).map_err(|err| {
                CollectionError::service_error(format!(
                    "failed to move directory {} to {}: \
                    failed to create destination directory: \
                    {err}",
                    from.display(),
                    to.display(),
                ))
            })?;
        }

        log::trace!("Moving directory {} to {}", from.display(), to.display());

        let opts = CopyOptions::new().content_only(true).overwrite(true);

        fs_extra::dir::move_dir(&from, &to, &opts).map_err(|err| {
            CollectionError::service_error(format!(
                "failed to move directory {} to {}: {err}",
                from.display(),
                to.display(),
            ))
        })
    })
    .await??;

    Ok(())
}

/// Move file from one location to another.
/// Handles the case when the source and destination are on different filesystems.
pub async fn move_file(from: impl AsRef<Path>, to: impl AsRef<Path>) -> CollectionResult<()> {
    let from = from.as_ref();
    let to = to.as_ref();

    // Try to rename first and fallback to copy to prevent TOCTOU.
    if let Ok(()) = tokio_fs::rename(from, to).await {
        return Ok(());
    }

    // If rename failed, try to copy.
    // It is possible that the source and destination are on different filesystems.
    if let Err(err) = tokio_fs::copy(from, to).await {
        cleanup_file(to).await;
        return Err(CollectionError::service_error(format!(
            "Can't move file from {} to {} due to {}",
            from.display(),
            to.display(),
            err
        )));
    }

    if let Err(err) = tokio_fs::remove_file(from).await {
        cleanup_file(to).await;
        return Err(CollectionError::service_error(format!(
            "Can't remove file {} due to {}",
            from.display(),
            err
        )));
    }

    Ok(())
}

/// Remove the file if it exists. Print a warning if the file can't be removed.
async fn cleanup_file(path: &Path) {
    if let Err(err) = tokio_fs::remove_file(path).await
        && err.kind() != std::io::ErrorKind::NotFound
    {
        log::warn!("Failed to remove file {}: {err}", path.display());
    }
}

```

### Core Architecture Module: `lib/collection/src/shards/local_shard/formula_rescore.rs`
```
use std::sync::Arc;
use std::time::Duration;

use common::types::ScoreType;
use segment::data_types::query_context::FormulaContext;
use segment::index::query_optimization::rescore_formula::parsed_formula::ParsedFormula;
use segment::types::ScoredPoint;
use shard::common::stopping_guard::StoppingGuard;

use super::LocalShard;
use crate::collection_manager::segments_searcher::SegmentsSearcher;
use crate::operations::types::{CollectionError, CollectionResult};

impl LocalShard {
    pub async fn rescore_with_formula(
        &self,
        formula: ParsedFormula,
        prefetches_results: Vec<Vec<ScoredPoint>>,
        limit: usize,
        score_threshold: Option<ScoreType>,
        timeout: Duration,
    ) -> CollectionResult<Vec<ScoredPoint>> {
        let stopping_guard = StoppingGuard::new();

        let ctx = FormulaContext {
            formula,
            prefetches_results,
            score_threshold,
            limit,
            is_stopped: stopping_guard.get_is_stopped(),
        };

        let arc_ctx = Arc::new(ctx);

        let future = SegmentsSearcher::rescore_with_formula(
            self.segments.clone(),
            arc_ctx,
            &self.search_runtime,
            timeout,
        );

        let res = tokio::time::timeout(timeout, future)
            .await
            .map_err(|_elapsed| CollectionError::timeout(timeout, "rescore_with_formula"))??;

        Ok(res)
    }
}

```

### Core Architecture Module: `lib/collection/src/shards/queue_proxy_shard.rs`
```
use std::path::Path;
use std::sync::Arc;
use std::sync::atomic::{AtomicU64, Ordering};
use std::time::Duration;

use api::grpc::UpdateBatchInternal;
use async_trait::async_trait;
use common::ambient::AmbientFutureExt;
use common::reason::reason;
use common::tar_ext;
use common::types::{DeferredBehavior, TelemetryDetail};
use parking_lot::Mutex as ParkingMutex;
use segment::data_types::facets::{FacetParams, FacetResponse};
use segment::index::field_index::CardinalityEstimation;
use segment::types::{
    ExtendedPointId, Filter, ScoredPoint, SizeStats, SnapshotFormat, StrictModeConfig, WithPayload,
    WithPayloadInterface, WithVector,
};
use shard::count::CountRequestInternal;
use shard::retrieve::record_internal::RecordInternal;
use shard::scroll::ScrollRequestInternal;
use shard::search::CoreSearchRequestBatch;
use shard::snapshots::snapshot_manifest::SnapshotManifest;
use shard::wal::SerdeWal;
use tokio::sync::{Mutex, MutexGuard};
use tokio_util::task::AbortOnDropHandle;

use super::remote_shard::RemoteShard;
use super::transfer::driver::MAX_RETRY_COUNT;
use super::transfer::transfer_tasks_pool::TransferTaskProgress;
use super::update_tracker::UpdateTracker;
use crate::collection_manager::optimizers::TrackerLog;
use crate::common::adaptive_handle::AdaptiveSearchHandle;
use crate::common::memory_reporter::CollectionMemoryReport;
use crate::operations::point_ops::WriteOrdering;
use crate::operations::types::{
    CollectionError, CollectionInfo, CollectionResult, CountResult, OptimizersStatus,
    PointRequestInternal, UpdateResult,
};
use crate::operations::universal_query::shard_query::{ShardQueryRequest, ShardQueryResponse};
use crate::operations::{CollectionUpdateOperations, OperationWithClockTag};
use crate::shards::local_shard::LocalShard;
use crate::shards::local_shard::shard_ops::{SubmitOutcome, await_update_result};
use crate::shards::shard_trait::{ShardOperation, WaitUntil};
use crate::shards::telemetry::LocalShardTelemetry;
use crate::wal_ack_pin::{WalAckPinGuard, WalAckPins};

/// Maximum total serialized byte size of a single transfer batch.
/// Each WAL operation can vary widely in size (a delete vs an upsert of many high-dimensional
/// vectors), so we use a byte budget rather than a fixed operation count.
const MAX_BATCH_BYTES: usize = 32 * 1024 * 1024; // 32 MiB

/// Maximum number of operations in a single transfer batch.
/// Caps memory usage and WAL lock duration when operations are small.
const MAX_BATCH_OPS: usize = 10_000;

/// Number of times to retry transferring updates batch
const BATCH_RETRIES: usize = MAX_RETRY_COUNT;

/// Largest batch at the end of the WAL that is transferred while holding `update_lock`.
/// A larger one is transferred without the lock first, so writes to the shard are only blocked
/// for the few operations that arrive meanwhile.
pub(crate) const MAX_LOCKED_TAIL_OPS: usize = 64;

/// Maximum number of times the end of the WAL is transferred without `update_lock`.
pub(crate) const MAX_UNLOCKED_TAIL_ROUNDS: usize = 4;

/// QueueProxyShard shard
///
/// QueueProxyShard is a wrapper type for a LocalShard.
///
/// It can be used to provide all read and write operations while the wrapped shard is being
/// snapshotted and transferred to another node. It keeps track of all collection updates since its
/// creation, and allows to transfer these updates to a remote shard at a given time to assure
/// consistency.
///
/// This keeps track of all updates through the WAL of the wrapped shard. It therefore doesn't have
/// any memory overhead while updates are accumulated. This type is called 'queue' even though it
/// doesn't use a real queue, just so it is easy to understand its purpose.
pub struct QueueProxyShard {
    /// Inner queue proxy shard.
    ///
    /// This is always `Some` until `finalize()` is called. This architecture is used to allow
    /// taking out the queue proxy shard for destructing when finalizing. Destructing the current
    /// type directly is not possible because it implements `Drop`.
    inner: Option<Inner>,
}

impl QueueProxyShard {
    /// Queue proxy the given local shard and point to the remote shard.
    ///
    /// This starts queueing all new updates on the local shard at the point of creation.
    ///
    /// `wal_lock` must be the locked WAL of `wrapped_shard`. It is taken by the caller so that
    /// this function doesn't have to await while owning the local shard.
    pub fn new(
        wrapped_shard: LocalShard,
        wal_lock: &MutexGuard<'_, SerdeWal<OperationWithClockTag>>,
        remote_shard: RemoteShard,
        wal_ack_pins: &WalAckPins,
        progress: Arc<ParkingMutex<TransferTaskProgress>>,
    ) -> Self {
        debug_assert_wal_of_shard(wal_lock, &wrapped_shard);

        let start_from = wal_lock.last_index() + 1;
        Self {
            inner: Some(Inner::new_from_version(
                wrapped_shard,
                remote_shard,
                wal_ack_pins,
                start_from,
                progress,
            )),
        }
    }

    /// Queue proxy the given local shard and point to the remote shard, from a specific WAL version.
    ///
    /// This queues all (existing) updates from a specific WAL `version` and onwards. In other
    /// words, this will ensure we transfer updates we already have and all new updates from a
    /// specific point in our WAL. The `version` may be in the past, but must always be within
    /// range of the current WAL.
    ///
    /// `wal_lock` must be the locked WAL of `wrapped_shard`. It is taken by the caller so that
    /// this function doesn't have to await while owning the local shard.
    ///
    /// # Errors
    ///
    /// This fails if the given `version` is not in bounds of our current WAL. If the given
    /// `version` is too old or too new, queue proxy creation is rejected.
    #[allow(clippy::result_large_err)]
    pub fn new_from_version(
        wrapped_shard: LocalShard,
        wal_lock: &MutexGuard<'_, SerdeWal<OperationWithClockTag>>,
        remote_shard: RemoteShard,
        wal_ack_pins: &WalAckPins,
        version: u64,
        progress: Arc<ParkingMutex<TransferTaskProgress>>,
    ) -> Result<Self, (LocalShard, CollectionError)> {
        debug_assert_wal_of_shard(wal_lock, &wrapped_shard);

        // If start version is not in current WAL bounds [first_idx, last_idx + 1], we cannot reliably transfer WAL
        // Allow it to be one higher than the last index to only send new updates
        let (first_idx, last_idx) = (wal_lock.first_closed_index(), wal_lock.last_index());
        if !(first_idx..=last_idx + 1).contains(&version) {
            return Err((
                wrapped_shard,
                CollectionError::service_error(format!(
                    "Cannot create queue proxy shard from version {version} because it is out of WAL bounds ({first_idx}..={last_idx})",
                )),
            ));
        }

        Ok(Self {
            inner: Some(Inner::new_from_version(
                wrapped_shard,
                remote_shard,
                wal_ack_pins,
                version,
                progress,
            )),
        })
    }

    /// Get the wrapped local shard
    pub(super) fn wrapped_shard(&self) -> Option<&LocalShard> {
        self.inner.as_ref().map(|inner| &inner.wrapped_shard)
    }

    /// Get inner queue proxy shard. Will panic if the queue proxy has been finalized.
    fn inner_unchecked(&self) -> &Inner {
        self.inner.as_ref().expect("Queue proxy has been finalized")
    }

    fn inner_mut_unchecked(&mut self) -> &mut Inner {
        self.inner.as_mut().expect("Queue proxy has been finalized")
    }

    pub async fn get_snapshot_creator(
        &self,
        temp_path: &Path,
        tar: &tar_ext::BuilderExt,
        format: SnapshotFormat,
        manifest: Option<SnapshotManifest>,
        save_wal: bool,
    ) -> CollectionResult<impl Future<Output = CollectionResult<()>> + use<>> {
        self.inner_unchecked()
            .wrapped_shard
            .get_snapshot_creator(temp_path, tar, format, manifest, save_wal)
            .await
    }

    pub async fn snapshot_manifest(&self) -> CollectionResult<SnapshotManifest> {
        self.inner_unchecked()
            .wrapped_shard
            .snapshot_manifest()
            .await
    }

    /// Transfer all updates that the remote missed from WAL
    ///
    /// # Cancel safety
    ///
    /// This method is cancel safe.
    ///
    /// If cancelled - none, some or all operations may be transmitted to the remote.
    ///
    /// The internal field keeping track of the last transfer and maximum acknowledged WAL version
    /// likely won't be updated. In the worst case this might cause double sending operations.
    /// This should be fine as operations are idempotent.
    pub async fn transfer_all_missed_updates(&self) -> CollectionResult<()> {
        self.inner_unchecked().transfer_all_missed_updates().await
    }

    /// Submit an update to `wrapped_shard` without waiting for it to complete
    ///
    /// The result can be awaited with [`await_update_result`] after releasing outer locks.
    ///
    /// # Cancel safety
    ///
    /// This method is cancel safe.
    pub async fn submit_update(
        &self,
        operation: OperationWithClockTag,
        wait: WaitUntil,
    ) -> CollectionResult<SubmitOutcome> {
        self.inner_unchecked().submit_update(operation, wait).await
    }

    pub async fn on_optimizer_config_update(&self) -> CollectionResult<()> {
        self.inner_unchecked()
            .wrapped_shard
            .on_optimizer_config_update()
            .await
    }

    pub fn on_strict_mode_config_update(&mut self, new_strict_mode: &StrictModeConfig) {
        self.inner_mut_unchecked()
            .wrapped_shard
            .on_strict_mode_config_update(new_strict_mode)
    }

    pub fn trigger_optimizers(&self) {
        self.inner_unchecked().wrapped_shard.trigger_optimizers();
    
```

### Core Architecture Module: `lib/collection/src/shards/replica_set/replica_set_state.rs`
```
use std::collections::HashMap;
use std::sync::LazyLock;

use schemars::JsonSchema;
use segment::common::anonymize::Anonymize;
use semver::Version;
use serde::{Deserialize, Serialize};

use crate::shards::shard::PeerId;

/// Service version, starting from which `ManualRecovery` state is supported.
pub static MANUAL_RECOVERY_SHARD_STATE_VERSION: LazyLock<Version> =
    LazyLock::new(|| Version::parse("1.16.4-dev").expect("valid version string"));

/// Represents a replica set state
#[derive(Debug, Deserialize, Serialize, Default, PartialEq, Eq, Clone)]
pub struct ReplicaSetState {
    pub is_local: bool,
    pub this_peer_id: PeerId,
    peers: HashMap<PeerId, ReplicaState>,
}

impl ReplicaSetState {
    pub fn get_peer_state(&self, peer_id: PeerId) -> Option<ReplicaState> {
        self.peers.get(&peer_id).copied()
    }

    /// Returns previous state if any
    pub fn set_peer_state(&mut self, peer_id: PeerId, state: ReplicaState) -> Option<ReplicaState> {
        self.peers.insert(peer_id, state)
    }

    pub fn remove_peer_state(&mut self, peer_id: PeerId) -> Option<ReplicaState> {
        self.peers.remove(&peer_id)
    }

    pub fn peers(&self) -> &HashMap<PeerId, ReplicaState> {
        &self.peers
    }

    pub fn check_peers_state_all<F>(&self, check: F) -> bool
    where
        F: Fn(ReplicaState) -> bool,
    {
        self.peers.values().all(|state| check(*state))
    }

    pub fn active_peers(&self) -> Vec<PeerId> {
        self.peers
            .iter()
            .filter_map(|(peer_id, state)| {
                // We consider `ReshardingScaleDown` to be `Active`!
                state.is_active().then_some(*peer_id)
            })
            .collect()
    }

    pub fn readable_peers(&self) -> Vec<PeerId> {
        self.peers
            .iter()
            .filter_map(|(peer_id, state)| state.is_readable().then_some(*peer_id))
            .collect()
    }

    pub fn active_or_resharding_peers(&self) -> impl Iterator<Item = PeerId> + '_ {
        self.peers.iter().filter_map(|(peer_id, state)| {
            matches!(
                state,
                ReplicaState::Active | ReplicaState::Resharding | ReplicaState::ReshardingScaleDown
            )
            .then_some(*peer_id)
        })
    }

    pub fn set_peers(&mut self, peers: HashMap<PeerId, ReplicaState>) {
        self.peers = peers;
    }

    /// Change current `this_peer_id` to a new one.
    pub fn switch_peer_id(&mut self, new_peer_id: PeerId) {
        let old_peer_id = self.this_peer_id;
        self.this_peer_id = new_peer_id;

        self.peers
            .remove(&old_peer_id)
            .and_then(|replica_state| self.peers.insert(new_peer_id, replica_state));
    }

    /// Remove all remote peers from the replica set state and activate local peer.
    pub fn force_local_active(&mut self) {
        self.peers.clear();
        self.peers.insert(self.this_peer_id, ReplicaState::Active);
    }
}

/// State of the single shard within a replica set.
#[derive(
    Debug, Deserialize, Serialize, JsonSchema, Default, PartialEq, Eq, Hash, Clone, Copy, Anonymize,
)]
pub enum ReplicaState {
    // Active and sound
    #[default]
    Active,
    // Failed for some reason
    Dead,
    // The shard is partially loaded and is currently receiving data from other shards
    Partial,
    // Collection is being created
    Initializing,
    // A shard which receives data, but is not used for search
    // Useful for backup shards
    Listener,
    // Deprecated since Qdrant 1.9.0, used in Qdrant 1.7.0 and 1.8.0
    //
    // Snapshot shard transfer is in progress, updates aren't sent to the shard
    // Normally rejects updates. Since 1.8 it allows updates if force is true.
    PartialSnapshot,
    // Shard is undergoing recovery by an external node
    // Normally rejects updates, accepts updates if force is true
    Recovery,
    // Points are being migrated to this shard as part of resharding up
    Resharding,
    // Points are being migrated to this shard as part of resharding down
    ReshardingScaleDown,
    // Active for readers, Partial for writers
    ActiveRead,
    // State for manually creation/recovery of a shard.
    // Usually when snapshot is uploaded.
    // This state is equivalent to `Partial`, except:
    // - it can't receive updates
    // - it is not treated as broken on startup
    ManualRecovery,
}

impl ReplicaState {
    /// Check if replica state is active
    /// Used to define if this replica can be used as a source of truth.
    pub fn is_active(self) -> bool {
        match self {
            ReplicaState::Active => true,
            ReplicaState::ReshardingScaleDown => true,

            ReplicaState::Dead
            | ReplicaState::Partial
            | ReplicaState::ManualRecovery
            | ReplicaState::Initializing
            | ReplicaState::Listener
            | ReplicaState::PartialSnapshot
            | ReplicaState::Recovery
            | ReplicaState::Resharding
            | ReplicaState::ActiveRead => false,
        }
    }

    /// Check that replica has full dataset, so it can be used for read operations.
    pub fn is_readable(self) -> bool {
        match self {
            ReplicaState::Active => true,
            ReplicaState::ReshardingScaleDown => true,
            ReplicaState::ActiveRead => true,
            // False from here on
            ReplicaState::Dead => false,
            ReplicaState::Partial => false,
            ReplicaState::ManualRecovery => false,
            ReplicaState::Initializing => false,
            ReplicaState::Listener => false,
            ReplicaState::PartialSnapshot => false,
            ReplicaState::Recovery => false,
            ReplicaState::Resharding => false,
        }
    }

    pub fn is_updatable(self) -> bool {
        match self {
            ReplicaState::Active => true,
            ReplicaState::Partial => true,
            ReplicaState::Initializing => true,
            ReplicaState::Listener => true,
            ReplicaState::Recovery | ReplicaState::PartialSnapshot => false,
            ReplicaState::Resharding | ReplicaState::ReshardingScaleDown => true,
            ReplicaState::Dead => false,
            ReplicaState::ActiveRead => true,
            ReplicaState::ManualRecovery => false,
        }
    }

    /// Check if this peer can be used as a source of truth within a shard_id.
    /// For instance:
    /// - It can be the only receiver of updates
    /// - It can be a primary replica for ordered writes
    pub fn can_be_source_of_truth(self) -> bool {
        match self {
            ReplicaState::Active => true,
            ReplicaState::ActiveRead => true, // Can be only one replica per shard_id
            ReplicaState::Resharding => true, // Can be only one replica per shard_id
            ReplicaState::ReshardingScaleDown => true, // Acts like Active, until resharding is committed
            // false from here on
            ReplicaState::Partial => false,
            ReplicaState::ManualRecovery => false,
            ReplicaState::Initializing => false,
            ReplicaState::Listener => false,
            ReplicaState::PartialSnapshot => false,
            ReplicaState::Recovery => false,
            ReplicaState::Dead => false,
        }
    }

    /// Check whether the replica state is active or listener or resharding.
    /// Healthy state means that replica does not require **automatic** recovery.
    pub fn is_healthy(self) -> bool {
        match self {
            ReplicaState::Active
            | ReplicaState::Listener
            | ReplicaState::Resharding
            | ReplicaState::ManualRecovery
            | ReplicaState::ReshardingScaleDown => true,

            ReplicaState::Dead
            | ReplicaState::Initializing
            | ReplicaState::Partial
            | ReplicaState::PartialSnapshot
            | ReplicaState::Recovery
            | ReplicaState::ActiveRead => false,
        }
    }

    /// Check if the replica state requires automatic recovery to be scheduled.
    pub fn requires_recovery(self) -> bool {
        match self {
            ReplicaState::Dead => true,
            ReplicaState::Active
            | ReplicaState::Partial
            | ReplicaState::Initializing
            | ReplicaState::Listener
            | ReplicaState::PartialSnapshot
            | ReplicaState::Recovery
            | ReplicaState::ManualRecovery
            | ReplicaState::Resharding
            | ReplicaState::ReshardingScaleDown
            | ReplicaState::ActiveRead => false,
        }
    }

    /// Check whether the replica state is partial or partial-like.
    ///
    /// In other words: is the state related to shard transfers?
    //
    // TODO(resharding): What's the best way to handle `ReshardingScaleDown` properly!?
    pub fn is_partial_or_recovery(self) -> bool {
        match self {
            ReplicaState::Partial
            | ReplicaState::ManualRecovery
            | ReplicaState::PartialSnapshot
            | ReplicaState::Recovery
            | ReplicaState::Resharding
            | ReplicaState::ReshardingScaleDown
            | ReplicaState::ActiveRead => true,

            ReplicaState::Active
            | ReplicaState::Dead
            | ReplicaState::Initializing
            | ReplicaState::Listener => false,
        }
    }

    /// Returns `true` if the replica state is resharding, either up or down.
    pub fn is_resharding(&self) -> bool {
        match self {
            ReplicaState::Resharding | ReplicaState::ReshardingScaleDown => true,

            ReplicaState::Partial
            | ReplicaState::ManualRecovery
            | ReplicaState::PartialSnapshot
            | ReplicaState::Recovery
            | ReplicaState::Active
            | ReplicaState::Dead
            | ReplicaState::Initializing
            | ReplicaState::Listener
            | ReplicaState::ActiveRead => false,
        }
    }

    pub fn is_listener(self) -> bool {
       
```

### Core Architecture Module: `lib/collection/src/update_workers/applied_seq.rs`
```
use std::path::{Path, PathBuf};
use std::sync::atomic::{AtomicU64, Ordering};

#[cfg(test)]
use common::fs::read_json;
use common::save_on_disk::SaveOnDisk;
use fs_err as fs;
use serde::{Deserialize, Serialize};
use shard::files::APPLIED_SEQ_FILE;

use crate::operations::types::CollectionResult;

/// How often the `applied_seq` is persisted
pub const APPLIED_SEQ_SAVE_INTERVAL: u64 = 64;

/// Data structure, used for (de)serialization of the `applied_seq` file
#[derive(Debug, Default, Clone, Serialize, Deserialize)]
struct AppliedSeq {
    pub op_num: u64,
}

impl AppliedSeq {
    fn new(op_num: u64) -> Self {
        Self { op_num }
    }
}

#[derive(Debug)]
pub struct AppliedSeqHandler {
    /// the AppliedSeq atomic file
    file: Option<SaveOnDisk<AppliedSeq>>,
    /// path of the underlying persisted file
    path: PathBuf,
    /// precise in-memory op_num (can be larger than value persisted in `file`)
    op_num: AtomicU64,
    /// tracking update for interval based persistence
    update_count: AtomicU64,
}

impl AppliedSeqHandler {
    /// Get the current in-memory op_num for the last_applied_seq.
    /// The value is likely larger than what is persisted in `file`.
    ///
    ///
    /// Returns None if the handler is not active.
    pub fn op_num(&self) -> Option<u64> {
        if self.file.is_some() {
            Some(self.op_num.load(Ordering::Relaxed))
        } else {
            None
        }
    }

    /// The last operation the update worker finished applying.
    ///
    /// Unlike [`AppliedSeqHandler::op_num`] this does not disappear for a handler running
    /// without its file: the in-memory value is maintained either way, and a flush needs the
    /// bound in both cases (see `StorageSegmentEntry::flusher`).
    ///
    /// Monotonic, and never ahead of the applied work: the update worker is serial and stores
    /// this after an operation is applied, so the value can lag by the moment between the two.
    /// Lagging only costs a re-flush on a later pass.
    pub fn applied_op_num(&self) -> u64 {
        self.op_num.load(Ordering::Relaxed)
    }

    /// Get the op_num upper bound for the last_applied_seq adjusted to the persistence interval
    ///
    /// Returns None if the handler is not active.
    pub fn op_num_upper_bound(&self) -> Option<u64> {
        if self.file.is_some() {
            let adjusted = self.op_num.load(Ordering::Relaxed) + APPLIED_SEQ_SAVE_INTERVAL + 1;
            Some(adjusted)
        } else {
            None
        }
    }

    /// Path for the applied_seq json file
    pub fn path(&self) -> &Path {
        self.path.as_path()
    }

    #[cfg(test)]
    fn persisted_op_num(&self) -> u64 {
        let persisted = read_json::<AppliedSeq>(&self.path).unwrap().op_num;
        debug_assert!(persisted <= self.op_num.load(Ordering::Relaxed));
        persisted
    }

    /// Test helper: force set the op_num and immediately persist to disk.
    /// This bypasses the interval-based persistence.
    #[cfg(test)]
    pub fn force_set_and_persist(&self, op_num: u64) -> CollectionResult<()> {
        self.op_num.store(op_num, Ordering::Relaxed);
        self.save(op_num)
    }

    /// Load or create the underlying applied seq file.
    pub fn load_or_init(shard_path: &Path, wal_last_index: u64) -> Self {
        let update_count = AtomicU64::new(0);
        let path = shard_path.join(APPLIED_SEQ_FILE);
        let file_was_already_present = path.exists();

        let loaded_file: Result<SaveOnDisk<AppliedSeq>, _> =
            SaveOnDisk::load_or_init(&path, || AppliedSeq::new(wal_last_index));
        match loaded_file {
            Ok(file) => {
                let persisted_applied_seq = file.read().op_num;
                debug_assert!(
                    persisted_applied_seq <= wal_last_index,
                    "last_applied_seq:{persisted_applied_seq} cannot be larger than last_wal_index:{wal_last_index}"
                );
                Self {
                    file: Some(file),
                    path,
                    op_num: AtomicU64::new(persisted_applied_seq),
                    update_count,
                }
            }
            Err(err) => {
                if file_was_already_present {
                    log::error!("Error while loading existing applied_seq at {path:?} {err}");
                    // delete file as it is malformed
                    if let Err(err) = fs::remove_file(&path) {
                        log::error!("Could not delete malformed applied_seq file {path:?} {err}");
                        Self {
                            file: None,
                            path,
                            op_num: AtomicU64::new(wal_last_index),
                            update_count,
                        }
                    } else {
                        // try again to create the file from scratch
                        Self::load_or_init(shard_path, wal_last_index)
                    }
                } else {
                    log::error!("Error while creating new applied_seq at {path:?} {err}");
                    Self {
                        file: None,
                        path,
                        op_num: AtomicU64::new(wal_last_index),
                        update_count,
                    }
                }
            }
        }
    }

    fn save(&self, op_num: u64) -> CollectionResult<()> {
        if let Some(file) = self.file.as_ref() {
            file.write(|current| current.op_num = op_num)?;
        }
        Ok(())
    }

    /// Update the underlying file every `APPLIED_SEQ_SAVE_INTERVAL` updates.
    /// Always update memory representation
    pub fn update(&self, op_num: u64) -> CollectionResult<()> {
        // update in-memory
        self.op_num.store(op_num, Ordering::Relaxed);
        let prev_count = self.update_count.fetch_add(1, Ordering::Relaxed);
        if prev_count == 0 {
            return Ok(());
        }
        // update on disk according to interval to amortize fsync
        if prev_count.is_multiple_of(APPLIED_SEQ_SAVE_INTERVAL) {
            self.save(op_num)?;
        }
        Ok(())
    }
}

#[cfg(test)]
mod tests {
    use std::io::Write;

    use tempfile::TempDir;

    use crate::update_workers::applied_seq::{APPLIED_SEQ_SAVE_INTERVAL, AppliedSeqHandler};

    #[test]
    fn nothing_persisted_on_init() {
        let dir = TempDir::with_prefix("applied_seq").unwrap();
        let handler = AppliedSeqHandler::load_or_init(dir.path(), 10);
        assert_eq!(handler.op_num(), Some(10));
        // nothing persisted yet because no updates observed
        assert!(!handler.path().exists());
    }

    #[test]
    fn persists_at_interval() {
        let dir = TempDir::with_prefix("applied_seq").unwrap();
        let handler = AppliedSeqHandler::load_or_init(dir.path(), 1);
        for i in 0..APPLIED_SEQ_SAVE_INTERVAL {
            handler.update(i).unwrap();
            assert_eq!(handler.op_num(), Some(i));
            // nothing persisted yet because less updates than interval
            assert!(!handler.path().exists(), "exists too early at {i}");
        }

        // one more update to reach APPLIED_SEQ_SAVE_INTERVAL
        let op_num = 12345;
        handler.update(op_num).unwrap();
        assert_eq!(handler.op_num(), Some(op_num));
        assert!(handler.path().exists());
        // ensure written to disk
        assert_eq!(handler.persisted_op_num(), op_num);
    }

    #[test]
    fn read_existing_value_on_init() {
        let dir = TempDir::with_prefix("applied_seq").unwrap();
        let handler = AppliedSeqHandler::load_or_init(dir.path(), 1);
        for i in 0..APPLIED_SEQ_SAVE_INTERVAL * 10 {
            handler.update(i).unwrap();
            assert_eq!(handler.op_num(), Some(i));
        }

        let op_num = 640;
        assert_eq!(APPLIED_SEQ_SAVE_INTERVAL * 10, op_num);

        handler.update(op_num).unwrap();
        assert_eq!(handler.op_num(), Some(op_num));
        assert!(handler.path().exists());
        // ensure written to disk
        assert_eq!(handler.persisted_op_num(), op_num);

        // drop and reload
        drop(handler);
        let handler = AppliedSeqHandler::load_or_init(dir.path(), 1000);
        assert_eq!(handler.op_num(), Some(op_num));
    }

    #[test]
    fn handles_file_corruption() {
        let dir = TempDir::with_prefix("applied_seq").unwrap();
        let handler = AppliedSeqHandler::load_or_init(dir.path(), 1);
        let path = handler.path.clone();

        for i in 0..APPLIED_SEQ_SAVE_INTERVAL * 10 {
            handler.update(i).unwrap();
            assert_eq!(handler.op_num(), Some(i));
        }

        let op_num = 640;
        assert_eq!(APPLIED_SEQ_SAVE_INTERVAL * 10, op_num);
        handler.update(op_num).unwrap();
        assert_eq!(handler.op_num(), Some(op_num));
        assert!(handler.path().exists());
        // ensure written to disk
        assert_eq!(handler.persisted_op_num(), op_num);

        // drop and reload
        drop(handler);

        // open in append mode
        let mut file = fs_err::OpenOptions::new()
            .read(true)
            .append(true)
            .open(path)
            .unwrap();

        // corrupt data on disk by appending random bytes
        file.write_all(&[0, 1, 0, 1, 0, 1]).unwrap();
        drop(file);

        // reopen handler without crashing
        let handler = AppliedSeqHandler::load_or_init(dir.path(), 650);

        // regenerate new file with correct WAL op_num
        assert!(handler.file.is_some());
        assert_eq!(handler.op_num(), Some(650));
    }
}

```

### Core Architecture Module: `lib/collection/src/update_workers/flush_workers.rs`
```
use std::cmp::min;
use std::path::PathBuf;
use std::sync::Arc;
use std::time::Duration;

use common::panic;
use segment::common::operation_error::OperationResult;
use segment::types::SeqNumberType;
use shard::segment_holder::FlushMode;
use shard::segment_holder::locked::LockedSegmentHolder;
use shard::wal::WalError;
use tokio::sync::oneshot;

use crate::shards::local_shard::LocalShardClocks;
use crate::update_workers::UpdateWorkers;
use crate::update_workers::applied_seq::AppliedSeqHandler;
use crate::wal_ack_pin::WalAckPins;
use crate::wal_delta::LockedWal;

/// The version to acknowledge in the WAL after a flush pass confirmed `confirmed_version` durable.
///
/// Never at or past the lowest live WAL acknowledge pin: those entries are still needed by
/// whoever holds the pin, such as a snapshot in progress that has not captured the WAL yet, or the
/// queue proxy shard replaying operations to a remote. Without pins everything confirmed is
/// acknowledged.
///
/// `None` means nothing may be acknowledged at all, because the very first entry is pinned.
pub(crate) fn wal_ack_version(
    confirmed_version: SeqNumberType,
    wal_ack_pins: &WalAckPins,
) -> Option<SeqNumberType> {
    match wal_ack_pins.lowest() {
        // If the very first message is pinned, we cannot acknowledge anything at all
        Some(0) => None,
        Some(lowest_pin) => Some(confirmed_version.min(lowest_pin - 1)),
        None => Some(confirmed_version),
    }
}

impl UpdateWorkers {
    /// Returns confirmed version after flush of all segments
    ///
    /// `applied_up_to` is the last operation the update worker finished applying. This pass runs
    /// concurrently with the update worker and can start between the phases of one operation, so
    /// no segment may claim a version past it. See [`StorageSegmentEntry::flusher`].
    ///
    /// # Errors
    /// Returns an error on flush failure
    fn flush_segments(
        segments: LockedSegmentHolder,
        applied_up_to: Option<SeqNumberType>,
    ) -> OperationResult<SeqNumberType> {
        let read_segments = segments.read();
        let flushed_version =
            read_segments.flush_all_up_to(FlushMode::Background, false, applied_up_to)?;
        Ok(match read_segments.failed_operation.iter().cloned().min() {
            None => flushed_version,
            Some(failed_operation) => min(failed_operation, flushed_version),
        })
    }

    pub(crate) fn flush_worker_internal(
        segments: LockedSegmentHolder,
        wal: LockedWal,
        wal_ack_pins: Arc<WalAckPins>,
        clocks: LocalShardClocks,
        shard_path: PathBuf,
        applied_seq_handler: Arc<AppliedSeqHandler>,
    ) {
        log::trace!("Attempting flushing");
        let wal_flush_job = wal.blocking_lock().flush_async();

        let wal_flush_res = match wal_flush_job.join() {
            Ok(Ok(())) => Ok(()),

            Ok(Err(err)) => Err(WalError::WriteWalError(format!(
                "failed to flush WAL: {err}"
            ))),

            Err(panic) => {
                let message = panic::downcast_str(&panic).unwrap_or("");
                let separator = if !message.is_empty() { ": " } else { "" };
                Err(WalError::WriteWalError(format!(
                    "failed to flush WAL: flush task panicked{separator}{message}"
                )))
            }
        };

        if let Err(err) = wal_flush_res {
            log::error!("{err}");
            segments.write().report_optimizer_error(err);
            return;
        }

        // Read before capturing anything: an operation that finishes during the flush must not
        // raise the cap for segments this pass already captured half of.
        let applied_up_to = applied_seq_handler.applied_op_num();

        let confirmed_version = Self::flush_segments(segments.clone(), Some(applied_up_to));
        let confirmed_version = match confirmed_version {
            Ok(version) => version,
            Err(err) => {
                // Since Self::flush_segments is flushing asynchronously, we can get the error
                // from the previous flush cycle, not necessarily this one.
                log::error!("Failed to flush: {err}");
                segments.write().report_optimizer_error(err);
                return;
            }
        };

        // Persist the clock maps before acknowledging, so the WAL is never truncated past clocks
        // that are still only in memory. A pin holds back the acknowledge, not this: the clocks
        // are durable state of their own, and a pin at the very first entry would otherwise
        // suppress persisting them for as long as it is held.
        if let Err(err) = clocks.store_if_changed(&shard_path) {
            log::warn!("Failed to store clock maps to disk: {err}");
            segments.write().report_optimizer_error(err);
        }

        // Read the pins under the WAL lock. Pins are taken under it too, so no pin can be taken
        // between reading the pins and acknowledging.
        let mut wal_lock = wal.blocking_lock();

        let Some(ack) = wal_ack_version(confirmed_version, &wal_ack_pins) else {
            return;
        };

        if let Err(err) = wal_lock.ack(ack) {
            log::warn!("Failed to acknowledge WAL version: {err}");
            segments.write().report_optimizer_error(err);
        }
    }

    #[allow(clippy::too_many_arguments)]
    pub async fn flush_worker_fn(
        segments: LockedSegmentHolder,
        wal: LockedWal,
        wal_ack_pins: Arc<WalAckPins>,
        clocks: LocalShardClocks,
        flush_interval_sec: u64,
        mut stop_receiver: oneshot::Receiver<()>,
        shard_path: PathBuf,
        applied_seq_handler: Arc<AppliedSeqHandler>,
    ) {
        loop {
            tokio::select! {
                biased;
                // Stop flush worker on signal or if sender was dropped
                _ = &mut stop_receiver => {
                    log::debug!("Stopping flush worker for shard {}", shard_path.display());
                    return;
                },
                // Flush at the configured flush interval
                _ = tokio::time::sleep(Duration::from_secs(flush_interval_sec)) => {},
            }

            let segments_clone = segments.clone();
            let wal_clone = wal.clone();
            let wal_ack_pins_clone = wal_ack_pins.clone();
            let clocks_clone = clocks.clone();
            let shard_path_clone = shard_path.clone();
            let applied_seq_handler_clone = applied_seq_handler.clone();

            tokio::task::spawn_blocking(move || {
                Self::flush_worker_internal(
                    segments_clone,
                    wal_clone,
                    wal_ack_pins_clone,
                    clocks_clone,
                    shard_path_clone,
                    applied_seq_handler_clone,
                )
            })
            .await
            .unwrap_or_else(|error| {
                log::error!("Flush worker failed: {error}",);
            });
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    /// Without pins everything a flush pass confirmed durable is acknowledged.
    #[test]
    fn test_acknowledges_everything_confirmed_without_pins() {
        let pins = WalAckPins::default();
        assert_eq!(wal_ack_version(100, &pins), Some(100));
    }

    /// A pin holds the acknowledge below itself, so its entries stay in the WAL. This is what a
    /// snapshot that includes the WAL relies on: it pins before copying the segment files and
    /// holds until the WAL is archived, so operations applied meanwhile stay replayable.
    #[test]
    fn test_pin_holds_acknowledge_below_itself() {
        let pins = WalAckPins::default();

        let pin = pins.pin(50);
        assert_eq!(
            wal_ack_version(100, &pins),
            Some(49),
            "a pin must hold the acknowledge below itself, even when more is durable",
        );

        // Confirmed below the pin is not raised to it
        assert_eq!(wal_ack_version(10, &pins), Some(10));

        drop(pin);
        assert_eq!(
            wal_ack_version(100, &pins),
            Some(100),
            "releasing the last pin lifts the hold",
        );
    }

    /// The lowest pin wins, and the hold lasts until the last one is released, in any order.
    #[test]
    fn test_lowest_pin_holds_the_acknowledge() {
        let pins = WalAckPins::default();

        let low = pins.pin(20);
        let high = pins.pin(80);
        assert_eq!(wal_ack_version(100, &pins), Some(19));

        drop(low);
        assert_eq!(wal_ack_version(100, &pins), Some(79));

        drop(high);
        assert_eq!(wal_ack_version(100, &pins), Some(100));
    }

    /// Pinning the very first entry means nothing may be acknowledged at all. A snapshot of a
    /// shard whose WAL was never acknowledged pins at index 0 and must not truncate anything.
    #[test]
    fn test_pinning_the_first_entry_acknowledges_nothing() {
        let pins = WalAckPins::default();
        let _pin = pins.pin(0);
        assert_eq!(wal_ack_version(100, &pins), None);
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #12128** (2026-12-21): **Exact facet on a sharded collection drops remote shards' counts for values outside their top `limit`**
  *Symptoms*: ## Current Behavior  On a collection whose shards sit on several nodes, an exact facet request with a `limit` can return the wrong top values. Each remote node cuts its exact counts down to the request's `limit` before the node handling the request adds the shards' counts together. A value that is frequent across all shards, but not in any single remote shard's top `limit`, loses those shards' counts. The approximate facet (`"exact": false`) gets the same data right, because it oversamples the per-shard limit.  Setup: three nodes with one shard each. I used custom sharding so the data layout is deterministic. Each shard holds 2 points with `city: "Paris"` and 3 points with a city of its own (Amsterdam, Berlin, Copenhagen). So Paris has 6 points in all and each other city has 3. Output of the script below on `qdrant/qdrant:v1.20.3`, the same on every node:  ``` points with city=Paris (count API): 6 node :16331  approximate, limit 1: {"Paris":6} node :16331  exact,       limit 1: {"Amsterdam":3} node :16331  exact,       limit 2: {"Paris":6,"Amsterdam":3} node :16332  approximate, limit 1: {"Paris":6} node :16332  exact,       limit 1: {"Amsterdam":3} node :16332  exact,       limit 2: {"Paris":6,"Amsterdam":3} node :16333  approximate, limit 1: {"Paris":6} node :16333  exact,       limit 1: {"Amsterdam":3} node :16333  exact,       limit 2: {"Paris":6,"Amsterdam":3} ```  It is not specific to custom sharding, and it happens with the default limit. I used automatic sharding (3 

- **Issue #12126** (2026-12-16): **Guard for protection against SIGSEGV**
  *Symptoms*: If `writable` is set to `false` when calling `write/write_batch`, a SIGSEGV will be triggered. A guard has been added by analogy for `append`
  **Post-Mortem & Fix Analysis**:
  > <!-- coderabbit-ai-generated:v1 -->  <!-- This is an auto-generated comment: summarize by coderabbit.ai --> <!-- review_stack_entry_start -->  <a href="https://app.coderabbit.ai/change-stack/qdrant/qdrant/pull/12126?scope=ghh_OusAJGA4HG8ljoOV0wJvVx8NmnZIjc2DdjmxOu0xZWA&amp;cs_source=review_comment"><picture><source media="(prefers-color-scheme: dark)" srcset="https://storage.googleapis.com/coderabbit_public_assets/review-stack-buttons-v1/explain-change-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://storage.googleapis.com/coderabbit_public_assets/review-stack-buttons-v1/explain-change.svg"><img src="https://storage.googleapis.com/coderabbit_public_assets/review-stack-buttons-v1/explain-change.svg" alt="Explain Change →" height="32"></picture></a>  <!-- review_stack_entry_end --> <!-- recent_review_status_start -->  No actionable comments were generated in the recent review.  <!-- recent_review_status_end --> <!-- walkthrough_start -->  <details> <summary><strong
  > Thanks — the guard is right. We'll take it from here: we'll adjust the test to use a non-empty file so it fails without the guard (with a zero-length file the write is already rejected as out of bounds).

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `2bbc1677` (2026-12-18)
**Commit Message**: fix(collection): keep collection config intact during snapshot vector schema reconciliation (#11774)

* fix(collection): avoid mutating collection config during snapshot vector schema reconciliation

Signed-off-by: bc15575202581 <[REDACTED_EMAIL]>

* [AI] Reconcile Raft snapshot vector schema from actual local shard segments

Inspect each local shard's actual segment vector configs against the target
schema instead of relying solely on old_collection_params vs target_config.
This ensures retrying apply_state with the same Raft snapshot after a
partial shard failure or crash still detects and repairs every divergent
shard, while avoiding redundant updates on already-converged shards.

Includes a 2-shard partial-failure retry regression test.

Signed-off-by: ApacheWang <[REDACTED_EMAIL]>

* Revert "[AI] Reconcile Raft snapshot vector schema from actual local shard segments"

This reverts commit 484cd5c2a721ebddd65e264adfa6208a6beb8f51.

* Trim snapshot vector schema tests to the config-intact regression test

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

---------

Signed-off-by: bc15575202581 <[REDACTED_EMAIL]>
Signed-off-by: ApacheWang <[REDACTED_EMAIL]>
Co-authored-by: Tim V

**File**: `lib/collection/src/collection/state_management.rs` (modified, +26/-9)
```diff
@@ -1,3 +1,6 @@
+#[cfg(test)]
+mod tests;
+
 use std::collections::HashSet;
 use std::num::NonZeroU32;
 
@@ -18,6 +21,7 @@ use crate::shards::resharding::ReshardState;
 use crate::shards::shard::{PeerId, ShardId};
 use crate::shards::shard_holder::ShardTransferChange;
 use crate::shards::shard_holder::shard_mapping::ShardKeyMapping;
+use crate::shards::shard_trait::WaitUntil;
 use crate::shards::transfer::ShardTransfer;
 
 impl Collection {
@@ -50,7 +54,7 @@ impl Collection {
         // Used to detect which named vectors have changed after applying new config
         let old_collection_config = self.collection_config.read().await.params.clone();
 
-        // Apply config first — this updates the collection-level vector definitions
+        // Apply config first so that any replica created by apply_shard_info uses the target schema.
         let new_config = config.clone();
 
         // A higher shard_number is persisted in `apply_shard_info`, once the new shards exist
@@ -501,18 +505,31 @@ impl Collection {
             }
         }
 
-        // Delete first (includes changed vectors), then create
-        for vector_name in to_delete {
-            self.delete_named_vector(vector_name).await?;
+        if to_delete.is_empty() && to_create.is_empty() {
+            return Ok(());
         }
 
-        for (vector_name, config) in to_create {
-            self.create_named_vector(vector_name, config)
-                .unmeasured(reason("Internal operation"))
-                .await?;
+        // The collection config already contains the target schema. Apply the changes only to
+        // shards, deleting old storages before creating replacements for the same names.
+        let update_result = async {
+            for vector_name in to_delete {
+                self.delete_named_vector_on_shards(vector_name, WaitUntil::Segment)
+                    .await?;
+            }
+
+            for (vector_name, config) in to_create {
+                self.create_named_vector_on_shards(vector_name, config, WaitUntil::Segment)
+                    .unmeasured(reason("Raft snapshot vector schema reconciliation"))
+                    .await?;
+            }
+
+            Ok(())
         }
+        .await;
 
-        Ok(())
+        // Refresh optimizers after segment updates, including when only some shards succeeded.
+        self.recreate_optimizers_background();
+        update_result
     }
 
     /// Truncate unapplied WAL records for all local shards in the collection.
```

**File**: `lib/collection/src/collection/state_management/tests.rs` (added, +101/-0)
```diff
@@ -0,0 +1,101 @@
+use std::collections::{BTreeMap, HashSet};
+use std::path::Path;
+use std::pin::pin;
+use std::sync::Arc;
+
+use ahash::AHashMap;
+use common::ambient;
+use common::budget::ResourceBudget;
+use segment::types::Distance;
+use tempfile::TempDir;
+
+use crate::collection::Collection;
+use crate::config::CollectionConfigInternal;
+use crate::operations::shared_storage_config::SharedStorageConfig;
+use crate::operations::types::VectorsConfig;
+use crate::operations::vector_params_builder::VectorParamsBuilder;
+use crate::shards::channel_service::ChannelService;
+use crate::shards::collection_shard_distribution::CollectionShardDistribution;
+use crate::shards::replica_set::ShardReplicaSet;
+use crate::shards::replica_set::replica_set_state::ReplicaState;
+use crate::shards::shard::{PeerId, ShardId};
+use crate::tests::fixtures::create_collection_config;
+
+const PEER_ID: PeerId = 1;
+const SHARD_ID: ShardId = 0;
+
+async fn collection_fixture(path: &Path, mut config: CollectionConfigInternal) -> Collection {
+    // Only schema operations should change the segments in these tests.
+    config.optimizer_config.max_optimization_threads = Some(0);
+    config.optimizer_config.flush_interval_sec = 30;
+
+    let collection = Collection::new(
+        "snapshot-vector-schema".to_owned(),
+        PEER_ID,
+        path,
+        &path.join("snapshots"),
+        &config,
+        Arc::new(SharedStorageConfig::default()),
+        CollectionShardDistribution {
+            shards: AHashMap::from_iter([(SHARD_ID, HashSet::from([PEER_ID]))]),
+        },
+        None,
+        ChannelService::default(),
+        Arc::new(|_, _, _| {}),
+        Arc::new(|_| {}),
+        Arc::new(|_, _| {}),
+        None,
+        None,
+        ResourceBudget::default(),
+        None,
+    )
+    .await
+    .unwrap();
+    collection
+        .set_shard_replica_state(SHARD_ID, PEER_ID, ReplicaState::Active, None)
+        .await
+        .unwrap();
+    collection
+}
+
+async fn local_replica(collection: &Collection) -> Arc<ShardReplicaSet> {
+    let holder = collection.shards_holder().read_owned().await;
+    Arc::clone(holder.get_shard(SHARD_ID).unwrap())
+}
+
+#[tokio::test]
+async fn snapshot_vector_schema_keeps_the_only_vector_config_during_reconciliation() {
+    let _scope = ambient::async_test_guard();
+    let dir = TempDir::new().unwrap();
+    let mut initial = create_collection_config();
+    initial.params.vectors = VectorsConfig::Multi(BTreeMap::from([(
+        "v1".to_owned(),
+        VectorParamsBuilder::new(4, Distance::Dot).build(),
+    )]));
+    let collection = collection_fixture(dir.path(), initial).await;
+    let mut target = collection.config().await;
+    let old_params = target.params.clone();
+    target.params.vectors = VectorsConfig::Multi(BTreeMap::from([(
+        "v1".to_owned(),
+        VectorParamsBuilder::new(8, Distance::Cosine).build(),
+    )]));
+    collection.apply_config(target.clone()).await.unwrap();
+
+    // Hold the local shard lock so that the first delete operation cannot finish.
+    // Poll through the synchronous part of reconciliation before reading the config.
+    let replica = local_replica(&collection).await;
+    let local_guard = replica.lock_local_for_test().await;
+    let mut reconcile = pin!(tokio::task::unconstrained(
+        collection.apply_vector_name_schema(old_params, &target),
+    ));
+    assert!(futures::poll!(reconcile.as_mut()).is_pending());
+    let config_during_reconciliation = collection.config().await;
+    let persisted_during_reconciliation = CollectionConfigInternal::load(dir.path()).unwrap();
+    drop(local_guard);
+
+    reconcile.await.unwrap();
+    collection.stop_gracefully().await;
+
+    assert_eq!(config_during_reconciliation, target);
+    assert_eq!(persisted_during_reconciliation, target);
+}
```

**File**: `lib/collection/src/collection/vector_name_schema.rs` (modified, +35/-19)
```diff
@@ -32,15 +32,8 @@ impl Collection {
             })
             .await?;
 
-        let operation = CollectionUpdateOperations::VectorNameOperation(
-            VectorNameOperations::CreateVectorName(CreateVectorName {
-                vector_name,
-                config,
-            }),
-        );
-
         let update_result = self
-            .update_all_local(operation, WaitUntil::from(false), true)
+            .create_named_vector_on_shards(vector_name, config, WaitUntil::Wal)
             .await;
 
         // Refresh shard optimizers so the cached `SegmentOptimizerConfig` picks up the
@@ -70,22 +63,13 @@ impl Collection {
         })
         .await?;
 
-        let operation = CollectionUpdateOperations::VectorNameOperation(
-            VectorNameOperations::DeleteVectorName(DeleteVectorName { vector_name }),
-        );
-
         // Wait until segments have the change, not until it is visible. Visible also waits for
         // deferred points, which only optimization makes visible. Until the optimizers are
         // refreshed below, they still expect the deleted vector, so they cancel every optimization
         // of a segment that lost it. With deferred points in such a segment, this would wait
         // forever and block consensus.
-        self.update_all_local(
-            operation,
-            WaitUntil::Segment,
-            true, // Delete even in dead shards
-        )
-        .unmeasured(reason("Schema changes aren't measured"))
-        .await?;
+        self.delete_named_vector_on_shards(vector_name, WaitUntil::Segment)
+            .await?;
 
         // Refresh shard optimizers so the cached `SegmentOptimizerConfig` drops the
         // removed vector. Without this, optimization keeps allocating storage for it
@@ -98,6 +82,38 @@ impl Collection {
         Ok(())
     }
 
+    pub(super) async fn create_named_vector_on_shards(
+        &self,
+        vector_name: VectorNameBuf,
+        config: VectorNameConfig,
+        wait: WaitUntil,
+    ) -> CollectionResult<()> {
+        let operation = CollectionUpdateOperations::VectorNameOperation(
+            VectorNameOperations::CreateVectorName(CreateVectorName {
+                vector_name,
+                config,
+            }),
+        );
+
+        self.update_all_local(operation, wait, true).await?;
+        Ok(())
+    }
+
+    pub(super) async fn delete_named_vector_on_shards(
+        &self,
+        vector_name: VectorNameBuf,
+        wait: WaitUntil,
+    ) -> CollectionResult<()> {
+        let operation = CollectionUpdateOperations::VectorNameOperation(
+            VectorNameOperations::DeleteVectorName(DeleteVectorName { vector_name }),
+        );
+
+        self.update_all_local(operation, wait, true) // Delete even in dead shards
+            .unmeasured(reason("Schema changes aren't measured"))
+            .await?;
+        Ok(())
+    }
+
     /// Apply a mutation to collection params and persist.
     ///
     /// Returns `true` if the mutation changed the params.
```

---

### Incident Patch 2: `be2ce7a0` (2026-12-18)
**Commit Message**: [AI] Build with PiPNN instead of healing an old graph (#12222)

* [AI] Build with PiPNN instead of healing an old graph that lacks or lost many points

Healing an old graph inserts the points it lacks with HNSW and replaces its
links to the points missing in the new segment. A PiPNN build of the whole
segment takes about as long as 0.2 HNSW insertions per point, so healing loses
once the old graph lacks about a fifth of the points, or lost about a tenth.

`select` now creates the method that builds from scratch first (PiPNN where it
applies, HNSW otherwise), and heals the old graph only where that is at least
as fast: over HNSW always, over PiPNN when healing seeds payload blocks from
the old links, or when lacking + 2 x missing <= 0.2 x points.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* [AI] Heal for payload blocks only if the old graph holds at least half of the points

Healing seeds payload blocks only from the points the old graph holds, so it
saves less on them the fewer it holds: with 10 to 20 tenants, healing broke
even with PiPNN at 45 to 60% coverage. Below 50% coverage, the main-graph
cost model decides.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

---

**File**: `lib/segment/src/index/hnsw_index/hnsw/build/graph_builder.rs` (modified, +135/-29)
```diff
@@ -1,6 +1,7 @@
 use std::sync::atomic::AtomicU64;
 
 use common::types::PointOffsetType;
+use log::debug;
 use rand::Rng;
 
 use super::block_budget::retain_within_budget;
@@ -22,7 +23,7 @@ use crate::index::hnsw_index::gpu::gpu_devices_manager::LockedGpuDevice;
 use crate::index::hnsw_index::graph_algorithm::MainGraphAlgorithm;
 use crate::index::hnsw_index::graph_layers_builder::GraphLayersBuilder;
 use crate::index::hnsw_index::hnsw::SINGLE_THREADED_HNSW_BUILD_THRESHOLD;
-use crate::index::hnsw_index::hnsw::old_index::OldIndex;
+use crate::index::hnsw_index::hnsw::old_index::{OldIndex, payload_links_reusable};
 #[cfg(feature = "gpu")]
 use crate::vector_storage::VectorStorageRead as _;
 
@@ -60,7 +61,8 @@ pub(super) trait GraphBuilderMethod {
 
 /// What `select` decides with.
 pub(super) struct GraphBuildOptions<'a> {
-    /// The graph of an older segment that `OldIndexCandidate::evaluate` found worth healing.
+    /// The graph of an older segment that `OldIndexCandidate::evaluate` found fit for healing.
+    /// `select` may still build from scratch, see its rule 3.
     pub old_index: Option<&'a OldIndex<'a>>,
     pub gpu_device: Option<&'a LockedGpuDevice<'a>>,
     /// Payload indexes whose blocks will be linked: the indexed fields with HNSW enabled, none
@@ -74,6 +76,107 @@ pub(super) struct GraphBuildOptions<'a> {
     pub main_graph: MainGraphAlgorithm,
 }
 
+/// About how many HNSW insertions replacing the links to one point missing in the new index
+/// takes, see [`FromScratchMethod::worth_healing`]. It grows with the share of the old graph
+/// that is missing, as the searches for replacements cross more missing points: measured at 0.8
+/// to 2 with 5% missing, and 1.7 to 2.4 with 15 to 20%. With 2, a graph holding every point of
+/// the new index is healed while it lost at most a tenth as many: healing broke even with PiPNN
+/// at 6 to 14%.
+const MISSING_POINT_INSERTIONS: f64 = 2.0;
+
+/// A PiPNN build takes about as long as this many HNSW insertions per point of the segment:
+/// healing an old graph that lacks this share of the points takes as long as a PiPNN build.
+/// Measured on 100,000 to 1,000,000 points of 25 to 2048 dimensions, with original, int8 and
+/// 4-bit TurboQuant vectors, healing broke even at 14 to 29% of the points lacking. With 0.2,
+/// every measured build that healing did faster heals, and PiPNN builds the rest, up to 3 times
+/// faster with half of the points lacking.
+const PIPNN_INSERTIONS_PER_POINT: f64 = 0.2;
+
+/// The least share of the points of the new index an old graph must hold for healing to be
+/// picked over PiPNN because it starts the payload blocks from the old links, see
+/// [`FromScratchMethod::worth_healing`]. Healing seeds only the points the old graph holds, so
+/// it saves less on the blocks the fewer it holds: with 10 to 20 tenants, healing broke even
+/// with PiPNN at 45 to 60% coverage.
+const MIN_PAYLOAD_SEEDING_COVERAGE: f64 = 0.5;
+
+/// How `select` builds the graph from scratch, without the old one: PiPNN if `main_graph` asks
+/// for it and it applies, see [`PipnnBuilder::new`], HNSW if not. Points keep their levels from
+/// the old graph.
+enum FromScratchMethod<'a> {
+    Hnsw(HnswBuilder<'a>),
+    Pipnn(PipnnBuilder<'a>),
+}
+
+impl<'a> FromScratchMethod<'a> {
+    fn new(local: LocalBuilder<'a>, main_graph: MainGraphAlgorithm) -> Self {
+        match main_graph {
+            MainGraphAlgorithm::Pipnn(settings) => match PipnnBuilder::new(local, settings) {
+                Ok(builder) => Self::Pipnn(builder),
+                Err(local) => Self::Hnsw(HnswBuilder(*local)),
+            },
+            MainGraphAlgorithm::Hnsw => Self::Hnsw(HnswBuilder(local)),
+        }
+    }
+
+    /// Whether to heal `old` instead. Over HNSW always: healing inserts only the points the old
+    /// graph lacks, HNSW all of them.
+    ///
+    /// Over PiPNN, if healing takes at most as long, counted in HNSW insertions: one for each
+    /// point the old graph lacks, and [`MISSING_POINT_INSERTIONS`] for each of its points missing
+    /// in the new index, against [`PIPNN_INSERTIONS_PER_POINT`] for each point. Also when
+    /// healing starts the payload blocks of the `payload_indexes` fields from the links of `old`,
+    /// which it does where the payload links keep their size, and `old` holds at least
+    /// [`MIN_PAYLOAD_SEEDING_COVERAGE`] of the points: PiPNN builds the blocks from scratch, and
+    /// they can take longer than the main graph. With one tenant field, healing a graph holding
+    /// half of the points was already about as fast as PiPNN, and twice as fast at 80%.
+    fn worth_healing(&self, old: &OldIndex<'_>, payload_indexes: usize) -> bool {
+        let local = match self {
+            Self::Hnsw(_) => return true,
+            Self::Pipnn(builder) => &builder.local,
+        };
+        let points = local.points.len();
+        if payload_indexes > 0
+            && payload_links_reusable(local.ctx.
```

**File**: `lib/segment/src/index/hnsw_index/hnsw/old_index.rs` (modified, +13/-0)
```diff
@@ -50,6 +50,8 @@ pub(in crate::index::hnsw_index) struct OldIndex<'a> {
     pub new_to_old: Vec<Option<PointOffsetType>>,
     /// Count of points of the new index found in the old graph.
     reused_points: usize,
+    /// Count of points of the old graph missing in the new index: deleted, or updated since.
+    missing_points: usize,
 }
 
 impl<'a> OldIndexCandidate<'a> {
@@ -236,6 +238,7 @@ impl<'a> OldIndexCandidate<'a> {
             old_to_new: self.old_to_new,
             new_to_old,
             reused_points: self.valid_points,
+            missing_points: self.missing_points,
         }
     }
 }
@@ -250,6 +253,16 @@ impl OldIndex<'_> {
         self.reused_points as f64 / point_count as f64
     }
 
+    /// Count of points of the new index found in the old graph.
+    pub fn reused_points(&self) -> usize {
+        self.reused_points
+    }
+
+    /// Count of points of the old graph missing in the new index: deleted, or updated since.
+    pub fn missing_points(&self) -> usize {
+        self.missing_points
+    }
+
     /// Read the links of the old graph into the page cache, the first time it is called. Call it
     /// before reading them in random order, as healing and seeding blocks do. Taking the levels
     /// of points does not need it. A graph `evaluate` had to reopen is cold; a graph that was
```

**File**: `lib/segment/src/index/hnsw_index/tests/test_pipnn_build.rs` (modified, +86/-17)
```diff
@@ -419,10 +419,14 @@ fn deleted_points_unlinked() {
     }
 }
 
-/// A PiPNN graph is healed like any other: after deleting a fifth of the points, the next
-/// build heals it instead of building a new one, and keeps its recall.
-#[test]
-fn heals_a_pipnn_graph() {
+/// A PiPNN graph is healed like any other, if it lost few points: after deleting a twentieth of
+/// the points, the next build heals it instead of building a new one, and keeps its recall.
+/// After deleting a fifth, it builds a new one with PiPNN: replacing the links to that many
+/// points takes longer.
+#[rstest]
+#[case::a_twentieth_deleted(20, true)]
+#[case::a_fifth_deleted(5, false)]
+fn heals_a_pipnn_graph_that_lost_few_points(#[case] delete_every: usize, #[case] heals: bool) {
     let _scope = ambient::test_guard();
     let dir = Builder::new().prefix("segment_dir").tempdir().unwrap();
     let mut segment = make_segment(dir.path(), Distance::Cosine, 42);
@@ -432,29 +436,94 @@ fn heals_a_pipnn_graph() {
     assert_eq!(method_of(&main_graph, POINTS), Method::Pipnn);
     let pipnn_recall = recall(&pipnn, 7);
 
-    for id in (0..POINTS as u64).step_by(5) {
+    for id in (0..POINTS as u64).step_by(delete_every) {
         segment
             .delete_point(POINTS as SeqNumberType, id.into())
             .unwrap();
     }
     let old_indices = [Arc::new(AtomicRefCell::new(VectorIndexEnum::Hnsw(pipnn)))];
-    let healed_dir = Builder::new().prefix("healed_dir").tempdir().unwrap();
-    // PiPNN would apply, but healing wins
-    let (healed, progress) =
-        build_index_from(&segment, healed_dir.path(), ANY_SIZE, 4, 1, &old_indices);
-    let migrate = find_progress(&progress, "migrate").expect("migrate progress");
-    assert!(
-        migrate.started_at.is_some(),
-        "the old graph wasn't healed: {progress:?}"
-    );
+    let next_dir = Builder::new().prefix("next_dir").tempdir().unwrap();
+    let (next, progress) =
+        build_index_from(&segment, next_dir.path(), ANY_SIZE, 4, 1, &old_indices);
+    let remaining = POINTS - POINTS.div_ceil(delete_every);
+    assert_eq!(healed(&progress, remaining), heals, "{progress:?}");
 
-    let healed_recall = recall(&healed, 7);
+    let next_recall = recall(&next, 7);
     assert!(
-        healed_recall >= pipnn_recall - 0.05,
-        "healed recall {healed_recall}, PiPNN {pipnn_recall}",
+        next_recall >= pipnn_recall - 0.05,
+        "recall {next_recall} after the next build, PiPNN {pipnn_recall}",
     );
 }
 
+/// After a merge, an old graph is healed only if it holds most of the points: healing one that
+/// lacks many of them takes longer than building a new one with PiPNN. Unless healing starts
+/// the payload blocks from its links, which PiPNN builds from scratch, and the old graph holds
+/// at least half of the points: below that, seeding saves too little.
+#[rstest]
+#[case::half_of_the_points(POINTS / 2, false, false)]
+#[case::almost_all_points(POINTS - POINTS / 20, false, true)]
+#[case::most_points_with_payload_blocks(POINTS * 3 / 5, true, true)]
+#[case::a_quarter_of_the_points_with_payload_blocks(POINTS / 4, true, false)]
+fn heals_only_an_old_graph_holding_most_points(
+    #[case] old_points: usize,
+    #[case] payload_blocks: bool,
+    #[case] heals: bool,
+) {
+    let _scope = ambient::test_guard();
+    // The first points of the new segment, as an indexed segment it was merged from
+    let old_dir = Builder::new().prefix("old_segment_dir").tempdir().unwrap();
+    let mut old_segment = make_segment_of(old_dir.path(), Distance::Cosine, 42, old_points);
+    if payload_blocks {
+        index_colors(&mut old_segment, old_points);
+    }
+    let old_hnsw_dir = Builder::new().prefix("old_hnsw_dir").tempdir().unwrap();
+    let (old_index, _) = build_index(&old_segment, old_hnsw_dir.path(), ANY_SIZE, 4, 1);
+    let old_indices = [Arc::new(AtomicRefCell::new(VectorIndexEnum::Hnsw(
+        old_index,
+    )))];
+
+    let dir = Builder::new().prefix("segment_dir").tempdir().unwrap();
+    let mut segment = make_segment(dir.path(), Distance::Cosine, 42);
+    if payload_blocks {
+        index_colors(&mut segment, POINTS);
+    }
+    let hnsw_dir = Builder::new().prefix("hnsw_dir").tempdir().unwrap();
+    let (index, progress) =
+        build_index_from(&segment, hnsw_dir.path(), ANY_SIZE, 4, 1, &old_indices);
+
+    assert_eq!(healed(&progress, POINTS), heals, "{progress:?}");
+    assert!(recall(&index, 7) >= 0.9);
+}
+
+/// Whether a build of `points` points healed an old graph, from its progress: healing counts
+/// the points it heals, and a build that doesn't heal drops the phase unused. Otherwise, PiPNN
+/// built the main graph.
+fn healed(progress: &ProgressTree, points: usize) -> bool {
+    let migrate = find_progress(progress, "migrate").expect("migrate progress");
+    let healed = migrate.total.is_some();
+    if !healed {
+        let main_graph = find_progress(progress, "main_graph").expect("main graph progress");
+   
```

---

### Incident Patch 3: `dcbff1bd` (2026-12-21)
**Commit Message**: [AI] fix(quantization): widen NEON u16 horizontal reductions in XOR-popcnt kernels (#12259)

**File**: `lib/quantization/cpp/neon.c` (modified, +25/-25)
```diff
@@ -68,7 +68,7 @@ EXPORT uint32_t impl_xor_popcnt_neon_uint64(
         query_ptr += 8;
         vector_ptr += 8;
     }
-    return (uint32_t)vaddv_u16(result);
+    return (uint32_t)vaddlv_u16(result);
 }
 
 EXPORT uint32_t impl_xor_popcnt_scalar8_neon_uint128(
@@ -108,14 +108,14 @@ EXPORT uint32_t impl_xor_popcnt_scalar8_neon_uint128(
         q_ptr += 128;
     }
 
-    uint32_t r1 = vaddvq_u16(result1);
-    uint32_t r2 = vaddvq_u16(result2);
-    uint32_t r3 = vaddvq_u16(result3);
-    uint32_t r4 = vaddvq_u16(result4);
-    uint32_t r5 = vaddvq_u16(result5);
-    uint32_t r6 = vaddvq_u16(result6);
-    uint32_t r7 = vaddvq_u16(result7);
-    uint32_t r8 = vaddvq_u16(result8);
+    uint32_t r1 = vaddlvq_u16(result1);
+    uint32_t r2 = vaddlvq_u16(result2);
+    uint32_t r3 = vaddlvq_u16(result3);
+    uint32_t r4 = vaddlvq_u16(result4);
+    uint32_t r5 = vaddlvq_u16(result5);
+    uint32_t r6 = vaddlvq_u16(result6);
+    uint32_t r7 = vaddlvq_u16(result7);
+    uint32_t r8 = vaddlvq_u16(result8);
 
     return r1 + (r2 << 1) + (r3 << 2) + (r4 << 3) + (r5 << 4) + (r6 << 5) + (r7 << 6) + (r8 << 7);
 }
@@ -145,10 +145,10 @@ EXPORT uint32_t impl_xor_popcnt_scalar4_neon_uint128(
         q_ptr += 64;
     }
 
-    uint32_t r1 = vaddvq_u16(result1);
-    uint32_t r2 = vaddvq_u16(result2);
-    uint32_t r3 = vaddvq_u16(result3);
-    uint32_t r4 = vaddvq_u16(result4);
+    uint32_t r1 = vaddlvq_u16(result1);
+    uint32_t r2 = vaddlvq_u16(result2);
+    uint32_t r3 = vaddlvq_u16(result3);
+    uint32_t r4 = vaddlvq_u16(result4);
     return r1 + (r2 << 1) + (r3 << 2) + (r4 << 3);
 }
 
@@ -315,14 +315,14 @@ EXPORT uint32_t impl_xor_popcnt_scalar8_neon_u8(
         dr8 += __builtin_popcount(x8);
     }
 
-    uint32_t r1 = vaddv_u16(result1) + dr1;
-    uint32_t r2 = vaddv_u16(result2) + dr2;
-    uint32_t r3 = vaddv_u16(result3) + dr3;
-    uint32_t r4 = vaddv_u16(result4) + dr4;
-    uint32_t r5 = vaddv_u16(result5) + dr5;
-    uint32_t r6 = vaddv_u16(result6) + dr6;
-    uint32_t r7 = vaddv_u16(result7) + dr7;
-    uint32_t r8 = vaddv_u16(result8) + dr8;
+    uint32_t r1 = vaddlv_u16(result1) + dr1;
+    uint32_t r2 = vaddlv_u16(result2) + dr2;
+    uint32_t r3 = vaddlv_u16(result3) + dr3;
+    uint32_t r4 = vaddlv_u16(result4) + dr4;
+    uint32_t r5 = vaddlv_u16(result5) + dr5;
+    uint32_t r6 = vaddlv_u16(result6) + dr6;
+    uint32_t r7 = vaddlv_u16(result7) + dr7;
+    uint32_t r8 = vaddlv_u16(result8) + dr8;
 
     return r1 + (r2 << 1) + (r3 << 2) + (r4 << 3) + (r5 << 4) + (r6 << 5) + (r7 << 6) + (r8 << 7);
 }
@@ -417,10 +417,10 @@ EXPORT uint32_t impl_xor_popcnt_scalar4_neon_u8(
         dr4 += __builtin_popcount(x4);
     }
 
-    uint32_t r1 = vaddv_u16(result1) + dr1;
-    uint32_t r2 = vaddv_u16(result2) + dr2;
-    uint32_t r3 = vaddv_u16(result3) + dr3;
-    uint32_t r4 = vaddv_u16(result4) + dr4;
+    uint32_t r1 = vaddlv_u16(result1) + dr1;
+    uint32_t r2 = vaddlv_u16(result2) + dr2;
+    uint32_t r3 = vaddlv_u16(result3) + dr3;
+    uint32_t r4 = vaddlv_u16(result4) + dr4;
     return r1 + (r2 << 1) + (r3 << 2) + (r4 << 3);
 }
 
```

**File**: `lib/quantization/src/encoded_vectors_binary.rs` (modified, +125/-0)
```diff
@@ -1485,4 +1485,129 @@ mod tests {
     fn test_encode_matches_reference_u128() {
         check_matches_reference::<u128>();
     }
+
+    fn reference_xor_popcnt_scalar_u128(
+        vector: &[u128],
+        query: &[u128],
+        query_bits_count: usize,
+    ) -> usize {
+        let mut result = 0usize;
+        for (&b1, b2_chunk) in vector.iter().zip(query.chunks_exact(query_bits_count)) {
+            for (i, &b2) in b2_chunk.iter().enumerate() {
+                result += ((b1 ^ b2).count_ones() as usize) << i;
+            }
+        }
+        result
+    }
+
+    fn reference_xor_popcnt_scalar_u8(
+        vector: &[u8],
+        query: &[u8],
+        query_bits_count: usize,
+    ) -> usize {
+        let mut result = 0usize;
+        for (&b1, b2_chunk) in vector.iter().zip(query.chunks_exact(query_bits_count)) {
+            for (i, &b2) in b2_chunk.iter().enumerate() {
+                result += ((b1 ^ b2).count_ones() as usize) << i;
+            }
+        }
+        result
+    }
+
+    #[test]
+    fn test_xor_popcnt_scalar_long_vectors_u128() {
+        let mut rng = StdRng::seed_from_u64(42);
+        // 512 words = 65,536 bits: the threshold where 16-bit horizontal reduction wraps.
+        for count in [511, 512, 1024] {
+            for query_bits_count in [4, 8] {
+                let zeros = vec![0u128; count];
+                let ones = vec![u128::MAX; count * query_bits_count];
+                let expected = reference_xor_popcnt_scalar_u128(&zeros, &ones, query_bits_count);
+                let actual = u128::xor_popcnt_scalar(&zeros, &ones, query_bits_count);
+                assert_eq!(
+                    actual, expected,
+                    "all-ones mismatch for u128 count={count}, bits={query_bits_count}",
+                );
+
+                for trial in 0..8 {
+                    let vector: Vec<u128> = (0..count).map(|_| rng.random::<u128>()).collect();
+                    let query: Vec<u128> = (0..count * query_bits_count)
+                        .map(|_| rng.random::<u128>())
+                        .collect();
+                    let expected =
+                        reference_xor_popcnt_scalar_u128(&vector, &query, query_bits_count);
+                    let actual = u128::xor_popcnt_scalar(&vector, &query, query_bits_count);
+                    assert_eq!(
+                        actual, expected,
+                        "random mismatch for u128 count={count}, bits={query_bits_count}, trial={trial}",
+                    );
+                }
+            }
+        }
+    }
+
+    #[test]
+    fn test_xor_popcnt_scalar_long_vectors_u8() {
+        let mut rng = StdRng::seed_from_u64(42);
+        // 8,192 bytes = 65,536 bits: the threshold where 16-bit horizontal reduction wraps.
+        // 8,195 also exercises the non-multiple-of-8 scalar tail alongside the wrap.
+        for count in [8176, 8192, 8195, 16384] {
+            for query_bits_count in [4, 8] {
+                let zeros = vec![0u8; count];
+                let ones = vec![u8::MAX; count * query_bits_count];
+                let expected = reference_xor_popcnt_scalar_u8(&zeros, &ones, query_bits_count);
+                let actual = u8::xor_popcnt_scalar(&zeros, &ones, query_bits_count);
+                assert_eq!(
+                    actual, expected,
+                    "all-ones mismatch for u8 count={count}, bits={query_bits_count}",
+                );
+
+                for trial in 0..4 {
+                    let vector: Vec<u8> = (0..count).map(|_| rng.random::<u8>()).collect();
+                    let query: Vec<u8> = (0..count * query_bits_count)
+                        .map(|_| rng.random::<u8>())
+                        .collect();
+                    let expected =
+                        reference_xor_popcnt_scalar_u8(&vector, &query, query_bits_count);
+                    let actual = u8::xor_popcnt_scalar(&vector, &query, query_bits_count);
+                    assert_eq!(
+                        actual, expected,
+                        "random mismatch for u8 count={count}, bits={query_bits_count}, trial={trial}",
+                    );
+                }
+            }
+        }
+    }
+
+    #[cfg(all(target_arch = "aarch64", target_feature = "neon"))]
+    #[test]
+    fn test_impl_xor_popcnt_neon_uint64_long_vectors() {
+        if !std::arch::is_aarch64_feature_detected!("neon") {
+            return;
+        }
+        let mut rng = StdRng::seed_from_u64(42);
+        // 1,024 8-byte words = 65,536 bits.
+        for count in [1023usize, 1024, 2048] {
+            let bytes = count * 8;
+            let zeros = vec![0u8; bytes];
+            let ones = vec![u8::MAX; bytes];
+            let expected = (bytes * 8) as u32;
+            let actual =
+                unsafe { impl_xor_popcnt_neon_uint64(ones.as_ptr(), zeros.as_ptr(), count as u32) };
+            assert_eq!(
+                actual, expected,
+                "all-ones misma
```

#### Recent Merged Pull Requests:
- **PR #12290** (2026-12-21): Bump edge packages (Python + Rust + FFI) to 0.10.0 (@generall)
- **PR #12281** (2026-12-21): Bump dev version to 1.21.1-dev (@timvisee)
- **PR #12280** (2026-12-21): Bump version to 1.21.0 (@timvisee)
- **PR #12278** (closed): Bump filelock from 4.1.0 to 4.3.0 in /tests (@dependabot[bot])
- **PR #12274** (2026-12-21): Report shard history in telemetry only, rename REST schema to ShardGeneration (@generall)
- **PR #12273** (closed): Document RescoringStrategy variants in the enum doc, like other REST enums (@generall)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. collection): keep collection config intact during snapshot vector schema reconci

**RULE**:
When implementing operations in `lib/collection/src/collection/state_management.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in qdrant/qdrant. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2bbc1677`: collection): keep collection config intact during snapshot vector schema reconciliation. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `lib/collection/src/collection/state_management.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
#[cfg(test)]
mod tests;

use crate::shards::shard_trait::WaitUntil;
        // Apply config first so that any replica created by apply_shard_info uses the target schema.
        if to_delete.is_empty() && to_create.is_empty() {
            return Ok(());
        // The collection config already contains the target schema. Apply the changes only to
        // shards, deleting old storages before creating replacements for the same names.
        let update_result = async {
            for vector_name in to_delete {
                self.delete_named_vector_on_shards(vector_name, WaitUntil::Segment)
                    .await?;
            }

            for (vector_name, config) in to_create {
                self.create_named_vector_on_shards(vector_name, config, WaitUntil::Segment)
                    .unmeasured(reason("Raft snapshot vector schema reconciliation"))
                    .await?;
            }

            Ok(())
        .await;
        // Refresh optimizers after segment updates, including when only some shards succeeded.
        self.recreate_optimizers_background();
        update_result
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        // Apply config first — this updates the collection-level vector definitions
        // Delete first (includes changed vectors), then create
        for vector_name in to_delete {
            self.delete_named_vector(vector_name).await?;
        for (vector_name, config) in to_create {
            self.create_named_vector(vector_name, config)
                .unmeasured(reason("Internal operation"))
                .await?;
        Ok(())
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2bbc1677` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
