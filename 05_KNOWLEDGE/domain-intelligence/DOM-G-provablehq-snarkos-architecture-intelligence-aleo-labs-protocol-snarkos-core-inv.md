# Domain G — Architecture Intelligence: Architecture Intelligence: aleo-labs-protocol/snarkOS Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "aleo-labs-protocol/snarkOS",
  "source_url": "https://github.com/ProvableHQ/snarkOS",
  "source_version": "16aba5e9",
  "license": "Apache-2.0",
  "timestamp": "2026-12-01T22:12:24.232Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aleo-labs-protocol-snarkos",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aleo-labs-protocol/snarkOS](https://github.com/ProvableHQ/snarkOS) (Revision: `16aba5e9`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-01T22:12:24.232Z`  
> **Learning ID**: `learn-github-aleo-labs-protocol-snarkos`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from aleo-labs-protocol/snarkOS:

# Forensic Learning Record (Deep Inspection): aleo-labs-protocol/snarkOS

> **Canonical Artifact**: `07_PROJECT_LEARNING/provablehq-snarkos-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/ProvableHQ/snarkOS](https://github.com/ProvableHQ/snarkOS))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T22:12:22.457Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `aleo-labs-protocol/snarkOS`
- **Description**: A Decentralized Operating System for ZK Applications
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4525 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `node/bft/events/src/worker_ping.rs`
```
// Copyright (c) 2019-2026 Provable Inc.
// This file is part of the snarkOS library.

// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at:

// http://www.apache.org/licenses/LICENSE-2.0

// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use super::*;

#[derive(Clone, Debug, PartialEq, Eq)]
pub struct WorkerPing<N: Network> {
    pub transmission_ids: IndexSet<TransmissionID<N>>,
}

impl<N: Network> WorkerPing<N> {
    /// Initializes a new ping event.
    pub fn new(transmission_ids: IndexSet<TransmissionID<N>>) -> Self {
        Self { transmission_ids }
    }
}

impl<N: Network> From<IndexSet<TransmissionID<N>>> for WorkerPing<N> {
    /// Initializes a new ping event.
    fn from(transmission_ids: IndexSet<TransmissionID<N>>) -> Self {
        Self::new(transmission_ids)
    }
}

impl<N: Network> EventTrait for WorkerPing<N> {
    /// Returns the event name.
    #[inline]
    fn name(&self) -> Cow<'static, str> {
        "WorkerPing".into()
    }
}

impl<N: Network> ToBytes for WorkerPing<N> {
    fn write_le<W: Write>(&self, mut writer: W) -> IoResult<()> {
        u16::try_from(self.transmission_ids.len()).map_err(error)?.write_le(&mut writer)?;
        for transmission_id in &self.transmission_ids {
            transmission_id.write_le(&mut writer)?;
        }
        Ok(())
    }
}

impl<N: Network> FromBytes for WorkerPing<N> {
    fn read_le<R: Read>(mut reader: R) -> IoResult<Self> {
        let num_transmissions = u16::read_le(&mut reader)?;
        let mut transmission_ids = IndexSet::new();
        for _ in 0..num_transmissions {
            transmission_ids.insert(TransmissionID::read_le(&mut reader)?);
        }
        Ok(Self { transmission_ids })
    }
}

#[cfg(any(test, feature = "test-helpers"))]
pub mod prop_tests {
    #![cfg_attr(not(test), allow(unused_imports))]
    use crate::{WorkerPing, prop_tests::any_transmission_id};
    use snarkvm::console::prelude::{FromBytes, ToBytes};

    use bytes::{Buf, BufMut, BytesMut};
    use proptest::{
        collection::hash_set,
        prelude::{BoxedStrategy, Strategy},
    };
    use test_strategy::proptest;

    type CurrentNetwork = snarkvm::prelude::MainnetV0;

    pub fn any_worker_ping() -> BoxedStrategy<WorkerPing<CurrentNetwork>> {
        hash_set(any_transmission_id(), 1..16).prop_map(|ids| WorkerPing::new(ids.into_iter().collect())).boxed()
    }

    #[proptest]
    fn serialize_deserialize(#[strategy(any_worker_ping())] original: WorkerPing<CurrentNetwork>) {
        let mut buf = BytesMut::default().writer();
        WorkerPing::write_le(&original, &mut buf).unwrap();

        let deserialized = WorkerPing::read_le(buf.into_inner().reader()).unwrap();
        assert_eq!(original, deserialized);
    }
}

```

### Core Architecture Module: `node/bft/src/worker.rs`
```
// Copyright (c) 2019-2026 Provable Inc.
// This file is part of the snarkOS library.

// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at:

// http://www.apache.org/licenses/LICENSE-2.0

// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#[cfg(not(test))]
use crate::Gateway;
use crate::{
    MAX_FETCH_TIMEOUT,
    MAX_WORKERS,
    ProposedBatch,
    ProposedBatchState,
    Transport,
    events::{Event, TransmissionRequest, TransmissionResponse},
    helpers::{Pending, Ready, Storage, WorkerReceiver, fmt_id, max_redundant_requests},
    spawn_blocking,
};
use snarkos_node_bft_ledger_service::{LedgerService, deserialize_transaction_strict};
use snarkos_utilities::locks::parking_lot::{Mutex, RwLock};
use snarkvm::{
    console::prelude::*,
    ledger::{
        Transaction,
        narwhal::{BatchHeader, Data, Transmission, TransmissionID},
        puzzle::{Solution, SolutionID},
    },
};

use anyhow::Context;
use indexmap::{IndexMap, IndexSet};
use rand::seq::IteratorRandom;

use std::{future::Future, net::SocketAddr, sync::Arc};
use tokio::{sync::oneshot, task::JoinHandle, time::timeout};

/// A worker's main role is maintaining a queue of verified ("ready") transmissions,
/// which will eventually be fetched by the primary when the primary generates a new batch.
#[derive(Clone)]
pub struct Worker<N: Network> {
    /// The worker ID.
    id: u8,
    /// The gateway.
    #[cfg(not(test))]
    gateway: Arc<Gateway<N>>,
    #[cfg(test)]
    gateway: Arc<dyn Transport<N>>,
    /// The storage.
    storage: Storage<N>,
    /// The ledger service.
    ledger: Arc<dyn LedgerService<N>>,
    /// The proposed batch.
    proposed_batch: Arc<ProposedBatch<N>>,
    /// The ready queue.
    ready: Arc<RwLock<Ready<N>>>,
    /// The pending transmissions queue.
    pending: Arc<Pending<TransmissionID<N>, Transmission<N>>>,
    /// The spawned handles.
    handles: Arc<Mutex<Vec<JoinHandle<()>>>>,
}

impl<N: Network> Worker<N> {
    /// Initializes a new worker instance.
    pub fn new(
        id: u8,
        #[cfg(not(test))] gateway: Arc<Gateway<N>>,
        #[cfg(test)] gateway: Arc<dyn Transport<N>>,
        storage: Storage<N>,
        ledger: Arc<dyn LedgerService<N>>,
        proposed_batch: Arc<ProposedBatch<N>>,
    ) -> Result<Self> {
        // Ensure the worker ID is valid.
        ensure!(id < MAX_WORKERS, "Invalid worker ID '{id}'");
        // Return the worker.
        Ok(Self {
            id,
            gateway,
            storage,
            ledger,
            proposed_batch,
            ready: Default::default(),
            pending: Default::default(),
            handles: Default::default(),
        })
    }

    /// Run the worker instance.
    pub fn run(&self, receiver: WorkerReceiver<N>) {
        info!("Starting worker instance {} of the memory pool...", self.id);
        // Start the worker handlers.
        self.start_handlers(receiver);
    }

    /// Returns the worker ID.
    pub const fn id(&self) -> u8 {
        self.id
    }

    /// Returns a reference to the pending transmissions queue.
    pub fn pending(&self) -> &Arc<Pending<TransmissionID<N>, Transmission<N>>> {
        &self.pending
    }
}

impl<N: Network> Worker<N> {
    /// The maximum number of transmissions allowed in a worker.
    pub const MAX_TRANSMISSIONS_PER_WORKER: usize =
        BatchHeader::<N>::MAX_TRANSMISSIONS_PER_BATCH / MAX_WORKERS as usize;
    /// The maximum number of transmissions allowed in a worker ping.
    pub const MAX_TRANSMISSIONS_PER_WORKER_PING: usize = BatchHeader::<N>::MAX_TRANSMISSIONS_PER_BATCH / 10;

    /// Returns the number of transmissions in the ready queue.
    pub fn num_transmissions(&self) -> usize {
        self.ready.read().num_transmissions()
    }

    /// Returns the number of ratifications in the ready queue.
    pub fn num_ratifications(&self) -> usize {
        self.ready.read().num_ratifications()
    }

    /// Returns the number of solutions in the ready queue.
    pub fn num_solutions(&self) -> usize {
        self.ready.read().num_solutions()
    }

    /// Returns the number of transactions in the ready queue.
    pub fn num_transactions(&self) -> usize {
        self.ready.read().num_transactions()
    }
}

impl<N: Network> Worker<N> {
    /// Returns the transmission IDs in the ready queue.
    pub fn transmission_ids(&self) -> IndexSet<TransmissionID<N>> {
        self.ready.read().transmission_ids()
    }

    /// Returns the transmissions in the ready queue.
    pub fn transmissions(&self) -> IndexMap<TransmissionID<N>, Transmission<N>> {
        self.ready.read().transmissions()
    }

    /// Returns the solutions in the ready queue.
    pub fn solutions(&self) -> impl '_ + Iterator<Item = (SolutionID<N>, Data<Solution<N>>)> {
        self.ready.read().solutions().into_iter()
    }

    /// Returns the transactions in the ready queue.
    pub fn transactions(&self) -> impl '_ + Iterator<Item = (N::TransactionID, Data<Transaction<N>>)> {
        self.ready.read().transactions().into_iter()
    }
}

impl<N: Network> Worker<N> {
    /// Clears the solutions from the ready queue.
    pub(super) fn clear_solutions(&self) {
        self.ready.write().clear_solutions()
    }
}

impl<N: Network> Worker<N> {
    // Helper to print the transmission ID and checksum (if any).
    fn format_transmission_id(&self, transmission_id: TransmissionID<N>) -> String {
        if let Some(checksum) = transmission_id.checksum() {
            // fmt_id will suffix with `..`, so we should not use `.`  as a separator.
            format!("{}:{}", fmt_id(transmission_id), fmt_id(checksum))
        } else {
            fmt_id(transmission_id)
        }
    }

    /// Returns `true` if the transmission ID exists in the ready queue, proposed batch, storage, or ledger.
    ///
    /// Note that the storage check is the retrievable one: an ID that BFT storage knows only as
    /// aborted holds no payload, so the worker still wants the bytes - to retain what a fetch just
    /// produced, and to serve them to peers. The ledger check is deliberately the wider one, since
    /// an ID the ledger knows - confirmed, rejected, or aborted - must not re-enter the queue.
    pub fn contains_transmission(&self, transmission_id: impl Into<TransmissionID<N>>) -> bool {
        let transmission_id = transmission_id.into();
        // Check if the transmission ID exists in the ready queue, proposed batch, storage, or ledger.
        self.ready.read().contains(transmission_id)
            || matches!(&*self.proposed_batch.read(), ProposedBatchState::Certifying(p) if p.contains_transmission(transmission_id))
            || self.storage.contains_retrievable_transmission(transmission_id)
            || self.ledger.contains_transmission(&transmission_id).unwrap_or(false)
    }

    /// Returns the transmission if it exists in the ready queue, proposed batch, storage.
    ///
    /// Note: We explicitly forbid retrieving a transmission from the ledger, as transmissions
    /// in the ledger are not guaranteed to be invalid for the current batch.
    pub fn get_transmission(&self, transmission_id: TransmissionID<N>) -> Option<Transmission<N>> {
        // Check if the transmission ID exists in the ready queue.
        if let Some(transmission) = self.ready.read().get(transmission_id) {
            return Some(transmission);
        }
        // Check if the transmission ID exists in storage.
        if let Some(transmission) = self.storage.get_transmission(transmission_id) {
            return Some(transmission);
        }
        // Check if the transmission ID exists in the proposed batch.
        if let Some(transmission) = match &*self.proposed_batch.read() {
            ProposedBatchState::Certifying(p) => p.get_transmission(transmission_id),
            _ => None,
        } {
            return Some(transmission.clone());
        }
        None
    }

    /// Returns the transmissions if it exists in the worker, or requests it from the specified peer.
    pub async fn get_or_fetch_transmission(
        &self,
        peer_ip: SocketAddr,
        transmission_id: TransmissionID<N>,
    ) -> Result<(TransmissionID<N>, Transmission<N>)> {
        // Attempt to get the transmission from the worker.
        if let Some(transmission) = self.get_transmission(transmission_id) {
            return Ok((transmission_id, transmission));
        }
        // Send a transmission request to the peer.
        let (candidate_id, transmission) = self.send_transmission_request(peer_ip, transmission_id).await?;
        // Ensure the transmission ID matches.
        ensure!(candidate_id == transmission_id, "Invalid transmission ID");
        // Return the transmission.
        Ok((transmission_id, transmission))
    }

    /// Inserts the transmission at the front of the ready queue.
    pub(crate) fn insert_front(&self, key: TransmissionID<N>, value: Transmission<N>) {
        self.ready.write().insert_front(key, value);
    }

    /// Removes and returns the transmission at the front of the ready queue.
    pub(crate) fn remove_front(&self) -> Option<(TransmissionID<N>, Transmission<N>)> {
        self.ready.write().remove_front()
    }

    /// Reinserts the specified transmission into the ready queue.
    pub(crate) fn reinsert(&self, transmission_id: TransmissionID<N>, transmission: Transmission<N>) -> bool {
        // Check if the transmission ID exists.
        if !self.contains_transmission(transmission_id) {
            // Insert the transmission into the ready queue.
            return self.ready.write().insert(transmission_
```

### Core Architecture Module: `node/consensus/src/transactions_queue.rs`
```
// Copyright (c) 2019-2026 Provable Inc.
// This file is part of the snarkOS library.

// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at:

// http://www.apache.org/licenses/LICENSE-2.0

// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use std::{
    cmp::Reverse,
    collections::{BTreeMap, HashMap, hash_map::Entry},
    num::NonZeroUsize,
};

use anyhow::{Result, bail};
use lru::LruCache;
use snarkvm::{ledger::Transaction, prelude::*};

use crate::{CAPACITY_FOR_DEPLOYMENTS, CAPACITY_FOR_EXECUTIONS};

/// The result of a successful insertion into the transactions queue.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum QueueInsertion<ID> {
    /// The transaction was added to the queue.
    Inserted,
    /// The transaction was added to the queue, and the lower-priority transaction with this ID was evicted.
    InsertedWithEviction(ID),
    /// The transaction was already in the queue; nothing changed.
    Duplicate,
}

pub struct TransactionsQueue<N: Network> {
    pub deployments: TransactionsQueueInner<N>,
    pub executions: TransactionsQueueInner<N>,
}

impl<N: Network> Default for TransactionsQueue<N> {
    fn default() -> Self {
        Self {
            deployments: TransactionsQueueInner::new(CAPACITY_FOR_DEPLOYMENTS),
            executions: TransactionsQueueInner::new(CAPACITY_FOR_EXECUTIONS),
        }
    }
}

impl<N: Network> TransactionsQueue<N> {
    pub fn contains(&self, transaction_id: &N::TransactionID) -> bool {
        self.executions.contains(transaction_id) || self.deployments.contains(transaction_id)
    }

    pub fn insert(
        &mut self,
        transaction_id: N::TransactionID,
        transaction: Transaction<N>,
        priority_fee: U64<N>,
    ) -> Result<QueueInsertion<N::TransactionID>> {
        let is_execute = transaction.is_execute();
        let result = if is_execute {
            self.executions.insert(transaction_id, transaction, priority_fee)
        } else {
            self.deployments.insert(transaction_id, transaction, priority_fee)
        };

        #[cfg(feature = "metrics")]
        {
            if let Ok(QueueInsertion::InsertedWithEviction(_)) = result {
                let kind = if is_execute { "execute" } else { "deploy" };
                metrics::increment_counter_1(metrics::consensus::MEMPOOL_EVICTED, "kind", kind);
            }
            metrics::gauge(metrics::consensus::DEPLOYMENTS_PRIORITY_QUEUE_SIZE, self.deployments.priority_len() as f64);
            metrics::gauge(metrics::consensus::DEPLOYMENTS_ZERO_FEE_QUEUE_SIZE, self.deployments.zero_fee_len() as f64);
            metrics::gauge(metrics::consensus::EXECUTIONS_PRIORITY_QUEUE_SIZE, self.executions.priority_len() as f64);
            metrics::gauge(metrics::consensus::EXECUTIONS_ZERO_FEE_QUEUE_SIZE, self.executions.zero_fee_len() as f64);
        }

        result
    }

    pub fn transactions(&self) -> impl Iterator<Item = (N::TransactionID, Transaction<N>)> + use<N> {
        self.deployments
            .priority_queue
            .transactions
            .clone()
            .into_iter()
            .chain(self.deployments.fifo_queue.clone())
            .chain(self.executions.priority_queue.transactions.clone())
            .chain(self.executions.fifo_queue.clone())
    }
}

pub struct TransactionsQueueInner<N: Network> {
    capacity: usize,
    fifo_queue: LruCache<N::TransactionID, Transaction<N>>,
    priority_queue: PriorityQueue<N>,
}

impl<N: Network> TransactionsQueueInner<N> {
    fn new(capacity: usize) -> Self {
        Self {
            capacity,
            fifo_queue: LruCache::new(NonZeroUsize::new(capacity).unwrap()),
            priority_queue: Default::default(),
        }
    }

    pub fn len(&self) -> usize {
        self.fifo_queue.len().saturating_add(self.priority_queue.len())
    }

    /// The number of transactions in the priority queue.
    #[cfg(feature = "metrics")]
    pub fn priority_len(&self) -> usize {
        self.priority_queue.len()
    }

    /// The number of transactions in the zero-fee queue.
    #[cfg(feature = "metrics")]
    pub fn zero_fee_len(&self) -> usize {
        self.fifo_queue.len()
    }

    fn contains(&self, transaction_id: &N::TransactionID) -> bool {
        self.fifo_queue.contains(transaction_id) || self.priority_queue.transactions.contains_key(transaction_id)
    }

    fn insert(
        &mut self,
        transaction_id: N::TransactionID,
        transaction: Transaction<N>,
        priority_fee: U64<N>,
    ) -> Result<QueueInsertion<N::TransactionID>> {
        // Duplicates are a no-op: they must not evict anything or refresh recency.
        // Note: the transaction ID is the root of the transaction tree, which includes a leaf for the fee
        // transition. A transaction with the same ID therefore always has the same priority fee, and a
        // resubmission with a higher fee has a different ID, so there is nothing to replace here.
        if self.contains(&transaction_id) {
            return Ok(QueueInsertion::Duplicate);
        }

        // If the queue is not full, insert in the appropriate queue.
        if self.len() < self.capacity {
            if priority_fee.is_zero() {
                self.fifo_queue.put(transaction_id, transaction);
            } else {
                self.priority_queue.insert(transaction_id, transaction, priority_fee);
            }

            debug_assert!(self.len() <= self.capacity, "The mempool exceeded its capacity");
            return Ok(QueueInsertion::Inserted);
        }

        let insertion = match (self.priority_queue.len() < self.capacity, *priority_fee) {
            (_, 0) => {
                #[cfg(feature = "metrics")]
                metrics::increment_counter(metrics::consensus::DROPPED_TRANSACTIONS);

                bail!("The memory pool is full")
            }
            // Invariant: if the queue is at capacity but the priority queue
            // isn't equal to the capacity, the low-priority queue must be non-empty.
            (true, _fee) => {
                debug_assert!(
                    !self.fifo_queue.is_empty(),
                    "The low-priority queue must be non-empty when the mempool is full"
                );

                // Remove an entry from the low-priority queue to make room for the high-priority transaction.
                let evicted = self.fifo_queue.pop_lru().map(|(evicted_id, _)| evicted_id);
                if evicted.is_some() {
                    #[cfg(feature = "metrics")]
                    metrics::increment_counter(metrics::consensus::DROPPED_TRANSACTIONS);
                }

                self.priority_queue.insert(transaction_id, transaction, priority_fee);
                evicted.map_or(QueueInsertion::Inserted, QueueInsertion::InsertedWithEviction)
            }
            // Invariant: if the queue is at capacity but the priority queue is
            // equal to the capacity, the low-priority queue must be empty.
            (false, _fee) => {
                debug_assert!(
                    self.fifo_queue.is_empty(),
                    "The low-priority queue must be empty when the priority queue is full"
                );

                let evicted = self.priority_queue.compare_insert(transaction_id, transaction, priority_fee)?;
                evicted.map_or(QueueInsertion::Inserted, QueueInsertion::InsertedWithEviction)
            }
        };

        debug_assert!(self.len() <= self.capacity, "The mempool exceeded its capacity");
        Ok(insertion)
    }

    pub fn pop(&mut self) -> Option<(N::TransactionID, Transaction<N>)> {
        self.priority_queue.pop().or_else(|| self.fifo_queue.pop_lru())
    }
}

struct PriorityQueue<N: Network> {
    /// A counter to ensure fifo ordering for transmissions with the same fee.
    counter: u64,
    /// A map of transmissions ordered by fee and by fifo sequence.
    transaction_ids: BTreeMap<(Reverse<U64<N>>, u64), N::TransactionID>,
    /// A map of transmission IDs to transmissions.
    transactions: HashMap<N::TransactionID, Transaction<N>>,
}

impl<N: Network> Default for PriorityQueue<N> {
    /// Initializes a new instance of the priority queue.
    fn default() -> Self {
        Self { counter: Default::default(), transaction_ids: Default::default(), transactions: Default::default() }
    }
}

impl<N: Network> PriorityQueue<N> {
    fn len(&self) -> usize {
        self.transactions.len()
    }

    fn insert(&mut self, transaction_id: N::TransactionID, transaction: Transaction<N>, fee: U64<N>) {
        if let Entry::Vacant(entry) = self.transactions.entry(transaction_id) {
            // Insert the transaction into the map.
            entry.insert(transaction);
            // Sort by fee (highest first) and counter (fifo).
            self.transaction_ids.insert((Reverse(fee), self.counter), transaction_id);
            // Increment the counter.
            self.counter += 1;
        }
    }

    fn compare_insert(
        &mut self,
        transaction_id: N::TransactionID,
        transaction: Transaction<N>,
        fee: U64<N>,
    ) -> Result<Option<N::TransactionID>> {
        // Make sure the collection isn't empty.
        if self.transaction_ids.is_empty() {
            return Ok(None);
        }

        // If the lowest fee in the collection is higher than the new fee, reject the new transaction.
        //
        // SAFETY: the empty check guarantees an item will be returned
        let ((Reverse(lowest_fee), _), _) = self.transaction_ids.last_key_value().expect("item must be present");
        if lowest_fe
```

### Core Architecture Module: `node/sync/src/block_sync/sync_state.rs`
```
// Copyright (c) 2019-2026 Provable Inc.
// This file is part of the snarkOS library.

// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at:

// http://www.apache.org/licenses/LICENSE-2.0

// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use super::MAX_BLOCKS_BEHIND;

use std::{cmp::Ordering, time::Instant};

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum SyncStatus {
    Unsynced, // Never synced or no peers
    Syncing,  // In progress
    Synced,   // Fully synced with peers
}

/// Whether the BFT layer is using fast-sync (outside the GC range) or DAG sync (within GC range).
///
/// This is `None` for nodes without a BFT layer (clients, provers).
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum BftSyncMode {
    /// Block-based synchronization when outside the GC range.
    /// Certificates are not inserted into the DAG.
    Fast,
    /// DAG-based synchronization when within the GC range.
    /// Certificates are inserted into the DAG and consensus runs normally.
    Dag,
}

#[derive(Clone)]
pub(super) struct SyncState {
    /// The height we synced to already
    /// Note: This can be greater than the current ledger height,
    ///       if blocks are not fully committed yet
    sync_height: u32,
    /// The largest height of a peer's block locator.
    /// Is `None` if we never received a peer locator.
    greatest_peer_height: Option<u32>,
    /// Are we synced?
    /// Allows keeping track of when the sync state changes.
    status: SyncStatus,
    /// Last time the sync state changed
    last_change: Instant,
    /// The BFT sync mode (fast or DAG), set by the BFT layer.
    /// `None` for nodes without a BFT layer (clients, provers).
    bft_sync_mode: Option<BftSyncMode>,
}

impl Default for SyncState {
    fn default() -> Self {
        // `status` is set to `Synced` by default to ensure validators of a newly created chain generate blocks.
        Self {
            sync_height: 0,
            greatest_peer_height: None,
            status: SyncStatus::Synced,
            last_change: Instant::now(),
            bft_sync_mode: None,
        }
    }
}

impl SyncState {
    /// Initialize the sync state at the given height.
    /// Useful, when starting a node that already has blocks in its local storage.
    pub fn new_with_height(height: u32) -> Self {
        Self { sync_height: height, ..Default::default() }
    }

    /// Did we catch up with the greatest known peer height?
    /// This will return false if we never synced from a peer.
    pub fn is_block_synced(&self) -> bool {
        self.status == SyncStatus::Synced
    }

    /// Returns `true` if there a blocks to sync from other nodes.
    /// Returns `false` if the node has fully caught up with the rest of the network.
    pub fn can_issue_new_block_requests(&self) -> bool {
        // Return true if sync state is false even if we there are no known blocks to fetch,
        // because otherwise nodes will never  switch to synced at startup.
        if let Some(num_behind) = self.num_blocks_behind() {
            num_behind > 0
        } else {
            debug!("Cannot block sync: the node has not received block locators yet");
            false
        }
    }

    /// Returns the sync height (this is always greater or equal than the ledger height).
    pub fn get_sync_height(&self) -> u32 {
        self.sync_height
    }

    // Compute the number of blocks that we are behind by.
    // Returns None, if there is no known peer height.
    pub fn num_blocks_behind(&self) -> Option<u32> {
        self.greatest_peer_height.map(|peer_height| peer_height.saturating_sub(self.sync_height))
    }

    /// Returns the greatest block height of any connected peer.
    pub fn get_greatest_peer_height(&self) -> Option<u32> {
        self.greatest_peer_height
    }

    /// Returns the BFT sync mode, or `None` if no BFT layer is attached.
    pub fn get_bft_sync_mode(&self) -> Option<BftSyncMode> {
        self.bft_sync_mode
    }

    /// Sets the BFT sync mode.
    ///
    /// # Returns
    /// The previous BFT sync mode (if any).
    pub fn set_bft_sync_mode(&mut self, mode: BftSyncMode) -> Option<BftSyncMode> {
        let prev = self.bft_sync_mode;
        self.bft_sync_mode = Some(mode);
        prev
    }

    /// Update the height we are synced to.
    /// If the value is lower than the current height, the sync height remains unchanged.
    pub fn set_sync_height(&mut self, sync_height: u32) {
        if sync_height <= self.sync_height {
            return;
        }

        trace!("Sync height increased from {old_height} to {sync_height}", old_height = self.sync_height);
        self.sync_height = sync_height;
        self.update_is_block_synced();
    }

    /// Update the greatest known height of a connected peer.
    pub fn set_greatest_peer_height(&mut self, peer_height: u32) {
        if let Some(old_height) = self.greatest_peer_height {
            match old_height.cmp(&peer_height) {
                Ordering::Equal => return,
                Ordering::Greater => warn!("Greatest peer height reduced from {old_height} to {peer_height}"),
                Ordering::Less => trace!("Greatest peer height increased from {old_height} to {peer_height}"),
            }
        } else {
            trace!("Greatest peer height set to {peer_height}");
        }

        self.greatest_peer_height = Some(peer_height);
        self.update_is_block_synced();
    }

    /// Remove the greatest peer height (used when all peers disconnect).
    pub fn clear_greatest_peer_height(&mut self) {
        // No-op if there is no change.
        if self.greatest_peer_height.is_none() {
            return;
        }

        self.greatest_peer_height = None;
        self.update_is_block_synced();
    }

    /// Updates the state of `is_block_synced` for the sync module.
    fn update_is_block_synced(&mut self) {
        let num_blocks_behind = self.num_blocks_behind();
        let old_status = self.status;

        // If there are no block locators, we consider ourselves synced.
        // Otherwise, validators will never propose certificates.
        let new_status = match num_blocks_behind {
            Some(num) if num <= MAX_BLOCKS_BEHIND => SyncStatus::Synced,
            Some(_) => SyncStatus::Syncing,
            None => SyncStatus::Unsynced,
        };

        // Return early if the state is unchanged
        if new_status == old_status {
            return;
        }

        // Measure how long sync took.
        let now = Instant::now();
        let elapsed = now.saturating_duration_since(self.last_change).as_secs();

        self.status = new_status;
        self.last_change = now;

        match self.status {
            SyncStatus::Synced => {
                if old_status == SyncStatus::Syncing {
                    let elapsed =
                        if elapsed < 60 { format!("{elapsed} seconds") } else { format!("{} minutes", elapsed / 60) };

                    debug!("Block sync state changed to \"synced\". It took {elapsed} to catch up with the network.");
                } else {
                    // If we move directly from unsynced to synced, it means we connected to a peer with a lower height.
                    // In this case it does not make sense to print how long sync took.
                    debug!("Block sync state changed to \"synced\".");
                }
            }
            SyncStatus::Syncing => {
                // num_blocks_behind should never be None at this point,
                // but we still use `unwrap_or` just in case.
                let behind_msg = num_blocks_behind.map(|n| n.to_string()).unwrap_or("unknown".to_string());

                debug!("Block sync state changed to \"syncing\". We are {behind_msg} blocks behind.");
            }
            SyncStatus::Unsynced => {
                debug!("Block sync state changed to \"unsynced\". Connect more peers to resume block sync.");
            }
        }

        // Update the `IS_SYNCED` metric.
        #[cfg(feature = "metrics")]
        metrics::gauge(metrics::bft::IS_SYNCED, self.status == SyncStatus::Synced);
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    /// A peer height that is far enough ahead to put the node out of sync.
    const WAY_AHEAD: u32 = 1_000;

    #[test]
    fn a_fresh_state_is_synced_so_a_new_chain_can_produce_blocks() {
        let state = SyncState::default();

        // This default is load-bearing: a validator on a newly created chain has no peer locators,
        // and would never propose a certificate if it started out unsynced.
        assert_eq!(state.status, SyncStatus::Synced);
        assert!(state.is_block_synced());
        assert_eq!(state.get_sync_height(), 0);
        assert_eq!(state.get_greatest_peer_height(), None);
        assert_eq!(state.get_bft_sync_mode(), None);
    }

    #[test]
    fn new_with_height_starts_synced_at_the_given_height() {
        let state = SyncState::new_with_height(42);

        assert_eq!(state.get_sync_height(), 42);
        assert!(state.is_block_synced());
        assert_eq!(state.get_greatest_peer_height(), None);
    }

    #[test]
    fn num_blocks_behind_is_unknown_until_a_peer_locator_arrives() {
        let mut state = SyncState::new_with_height(10);
        assert_eq!(state.num_blocks_behind(), None);

        state.set_greatest_peer_height(15);
        assert_eq!(state.num_blocks_behind(), Some(5));
    }

    #[test]
    fn num_blocks_behind_saturates_when_the_node_leads_every_peer() {
        let mut state = SyncState::new_with_height(100);
        
```

### Core Architecture Module: `utilities/src/callback_handle.rs`
```
// Copyright (c) 2019-2026 Provable Inc.
// This file is part of the snarkOS library.

// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at:

// http://www.apache.org/licenses/LICENSE-2.0

// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use crate::locks::parking_lot::{RwLock, RwLockReadGuard};
use anyhow::{Result, bail};
use std::sync::{Arc, Weak};

/// Helper struct to hold a reference to a callback struct.
pub struct CallbackHandle<C: Clone + Send + Sync> {
    callback: RwLock<Option<C>>,
}

impl<C: Send + Sync + Clone> Default for CallbackHandle<C> {
    /// By default, the handle holds no callback.
    fn default() -> Self {
        Self { callback: RwLock::new(None) }
    }
}

impl<C: Send + Sync + Clone> CallbackHandle<C> {
    /// Set a callback. Returns an error if a callback was already set.
    pub fn set(&self, callback: C) -> Result<()> {
        let prev = self.callback.write().replace(callback);

        if prev.is_some() {
            bail!("Callback was already set");
        }

        Ok(())
    }

    /// Get a cloned copy of the callback.
    /// Useful when the callback will be used across await-boundaries.
    #[inline]
    pub fn get(&self) -> Option<C> {
        self.callback.read().clone()
    }

    /// Get reference to the callback.
    /// Cannot be shared across await-boundaries.
    #[inline]
    pub fn get_ref(&self) -> RwLockReadGuard<'_, Option<C>> {
        self.callback.read()
    }

    /// Remove the callback.
    /// Used during shutdown, after which the callback is no longer invoked.
    pub fn clear(&self) {
        let _ = self.callback.write().take();
    }
}

impl<T: ?Sized + Send + Sync> CallbackHandle<Weak<T>> {
    /// Get the callback, if it is set and still alive.
    pub fn upgrade(&self) -> Option<Arc<T>> {
        self.callback.read().as_ref().and_then(Weak::upgrade)
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn a_fresh_handle_holds_no_callback() {
        let handle = CallbackHandle::<u8>::default();

        assert!(handle.get().is_none());
        assert!(handle.get_ref().is_none());
    }

    #[test]
    fn a_callback_can_be_set_once_and_read_back() {
        let handle = CallbackHandle::default();

        assert!(handle.set("callback".to_string()).is_ok());

        assert_eq!(handle.get(), Some("callback".to_string()));
        assert_eq!(handle.get_ref().as_deref(), Some("callback"));
    }

    #[test]
    fn setting_a_second_callback_is_an_error() {
        let handle = CallbackHandle::default();
        handle.set("first".to_string()).unwrap();

        assert!(handle.set("second".to_string()).is_err());
    }

    #[test]
    fn a_rejected_set_has_still_replaced_the_callback() {
        let handle = CallbackHandle::default();
        handle.set("first".to_string()).unwrap();

        let _ = handle.set("second".to_string());

        // `set` swaps the new callback in before deciding to report an error, so the rejection is
        // advisory: the handle holds the callback whose installation "failed". A caller that
        // ignores the error gets a silently swapped callback, not a no-op.
        assert_eq!(handle.get(), Some("second".to_string()));
    }

    #[test]
    fn clearing_makes_the_handle_settable_again() {
        let handle = CallbackHandle::default();
        handle.set("first".to_string()).unwrap();

        handle.clear();
        assert!(handle.get().is_none());

        // A cleared handle can be set again.
        assert!(handle.set("second".to_string()).is_ok());
        assert_eq!(handle.get(), Some("second".to_string()));
    }

    #[test]
    fn a_weak_callback_upgrades_while_its_owner_is_alive() {
        let handle = CallbackHandle::<Weak<String>>::default();
        assert!(handle.upgrade().is_none());

        let owner = Arc::new("callback".to_string());
        handle.set(Arc::downgrade(&owner)).unwrap();
        assert!(handle.upgrade().is_some_and(|callback| Arc::ptr_eq(&callback, &owner)));

        drop(owner);
        assert!(handle.upgrade().is_none());
    }

    #[test]
    fn clearing_an_empty_handle_is_a_no_op() {
        let handle = CallbackHandle::<u8>::default();

        handle.clear();
        handle.clear();

        assert!(handle.get().is_none());
    }
}

```

### Core Architecture Module: `utilities/src/lib.rs`
```
// Copyright (c) 2019-2026 Provable Inc.
// This file is part of the snarkOS library.

// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at:

// http://www.apache.org/licenses/LICENSE-2.0

// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

/// Utilities for signal and shutdown handling.
pub mod signals;

pub use signals::*;

pub mod node_data;
pub use node_data::*;

pub mod locks;

mod callback_handle;
pub use callback_handle::CallbackHandle;

#[cfg(any(test, feature = "test-helpers"))]
pub mod test_fixture;

/// Seed used for deterministic RNG in development mode.
pub const DEVELOPMENT_MODE_RNG_SEED: u64 = 1234567890u64;

/// Configuration for the deterministic dev committee hotswap (`--dev-on-prod`).
#[derive(Clone, Copy, Debug)]
pub struct DevHotswapConfig {
    /// Number of validators in the dev committee.
    pub dev_num_validators: u16,
}

```

### Core Architecture Module: `utilities/src/locks.rs`
```
// Copyright (c) 2019-2026 Provable Inc.
// This file is part of the snarkOS library.

// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at:

// http://www.apache.org/licenses/LICENSE-2.0

// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

//! The lock types that snarkOS crates use.
//!
//! Building with `--cfg locktick` swaps every lock for its instrumented counterpart from the
//! `locktick` crate, which records where each lock and guard is taken. `.cargo/config.toml`
//! defines the cargo aliases that set the cfg.
//!
//! `locktick` comes from snarkVM's re-export, `snarkvm::utilities::locktick`, so these locks and
//! snarkVM's register with one copy of the crate, and [`spawn_lock_reporter`] logs both. Hazard: a
//! direct dependency on `locktick` can build a second copy, whose `lock_snapshots` misses
//! snarkVM's locks.
//!
//! The submodules mirror the layout of `locktick`. A lock's methods return the guard alias of
//! its submodule in both builds. Under `--cfg locktick` that guard is a `locktick::LockGuard`
//! that dereferences to the plain guard. Code that passes a guard to an associated function of
//! the plain guard type, such as `parking_lot::MutexGuard::map`, compiles only without the cfg.
//!
//! `clippy.toml` disallows the lock types of `parking_lot`, `tokio` and `locktick` everywhere
//! else. Turning these type aliases into `pub use` re-exports would make that lint flag every
//! user of them.

#![allow(clippy::disallowed_types)]

#[cfg(not(locktick))]
type Guard<G> = G;
#[cfg(locktick)]
type Guard<G> = ::snarkvm::utilities::locktick::LockGuard<G>;

/// Synchronous locks from `parking_lot`.
pub mod parking_lot {
    use super::Guard;

    #[cfg(not(locktick))]
    use ::parking_lot as backend;
    #[cfg(locktick)]
    use ::snarkvm::utilities::locktick::parking_lot as backend;

    pub type Mutex<T> = backend::Mutex<T>;
    pub type RwLock<T> = backend::RwLock<T>;
    pub type MutexGuard<'a, T> = Guard<::parking_lot::MutexGuard<'a, T>>;
    pub type RwLockReadGuard<'a, T> = Guard<::parking_lot::RwLockReadGuard<'a, T>>;
    pub type RwLockWriteGuard<'a, T> = Guard<::parking_lot::RwLockWriteGuard<'a, T>>;
}

/// Asynchronous locks from `tokio::sync`.
pub mod tokio {
    use super::Guard;

    #[cfg(locktick)]
    use ::snarkvm::utilities::locktick::tokio as backend;
    #[cfg(not(locktick))]
    use ::tokio::sync as backend;

    pub type Mutex<T> = backend::Mutex<T>;
    pub type RwLock<T> = backend::RwLock<T>;
    pub type MutexGuard<'a, T> = Guard<::tokio::sync::MutexGuard<'a, T>>;
    pub type RwLockReadGuard<'a, T> = Guard<::tokio::sync::RwLockReadGuard<'a, T>>;
    pub type RwLockWriteGuard<'a, T> = Guard<::tokio::sync::RwLockWriteGuard<'a, T>>;
}

/// Under `--cfg locktick`, spawns a thread that logs every lock guard that is held or waited
/// for, every three seconds. Otherwise, does nothing.
pub fn spawn_lock_reporter() {
    #[cfg(locktick)]
    std::thread::spawn(|| {
        loop {
            tracing::info!("[locktick] checking for active lock guards");
            let ts = std::time::Instant::now();
            let mut infos = ::snarkvm::utilities::locktick::lock_snapshots();
            infos.sort_unstable_by(|l1, l2| l1.location.cmp(&l2.location));

            for lock in infos {
                let mut guards = lock.known_guards.values().filter(|g| g.is_in_use()).collect::<Vec<_>>();
                guards.sort_unstable_by(|g1, g2| g1.location.cmp(&g2.location));

                for guard in guards {
                    let location = &guard.location;
                    let kind = guard.kind;
                    let num_uses = guard.num_uses;
                    let active_users = guard.num_active_uses();
                    let avg_duration = guard.avg_duration();
                    let avg_wait_time = guard.avg_wait_time();
                    let num_waiting = guard.num_waiting();
                    tracing::info!(
                        "[locktick] {location} ({:?}): {num_uses}; {active_users} active; {num_waiting} waiting; avg d: {:?}; avg w: {:?}",
                        kind,
                        avg_duration,
                        avg_wait_time
                    );
                }
            }
            tracing::debug!("[locktick] finished the check in {:?}", ts.elapsed());
            std::thread::sleep(std::time::Duration::from_secs(3));
        }
    });
}

```

### Core Architecture Module: `utilities/src/node_data.rs`
```
// Copyright (c) 2019-2026 Provable Inc.
// This file is part of the snarkOS library.

// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at:

// http://www.apache.org/licenses/LICENSE-2.0

// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use std::path::{Path, PathBuf};

/// The filename of the gateway peer cache.
pub const GATEWAY_PEER_CACHE_FILE: &str = "gateway-peer-cache";
/// The old filename of the gateway peer cache.
pub const LEGACY_GATEWAY_PEER_CACHE_FILE: &str = "cached_gateway_peers";

/// The filename of the router peer cache.
pub const ROUTER_PEER_CACHE_FILE: &str = "router-peer-cache";
/// The old filename of the router peer cache.
pub const LEGACY_ROUTER_PEER_CACHE_FILE: &str = "cached_router_peers";

/// The filename of the proposal cache.
pub const CURRENT_PROPOSAL_CACHE_FILE: &str = "current-proposal-cache";

/// The filename of the consensus upgrade that validators require of this node.
pub const REQUIRED_CONSENSUS_UPGRADE_FILE: &str = "required-consensus-upgrade";

/// The filename used to persist the hotswapped dev committee's starting round.
pub const DEV_COMMITTEE_STATE_FILE: &str = "dev-committee-state";

/// The filename of the JWT secret for a given address.
pub fn jwt_secret_file<D: std::fmt::Display>(address: &D) -> PathBuf {
    PathBuf::from(format!("jwt_secret_{address}.txt"))
}

/// The old filename of the current proposal cache.
pub fn legacy_current_proposal_cache_file(network: u16, dev: Option<u16>) -> PathBuf {
    if let Some(dev) = dev {
        PathBuf::from(format!(".current-proposal-cache-{network}-{dev}"))
    } else {
        PathBuf::from(format!("current-proposal-cache-{network}"))
    }
}

/// Tracks information about where the node-specfic configuration files are stored.
#[derive(Clone, Debug, PartialEq, Eq)]
pub struct NodeDataDir {
    path: PathBuf,
}

impl NodeDataDir {
    /// Initializes the node data directory the given path.
    pub fn new(path: PathBuf) -> Self {
        Self { path }
    }

    /// Initializes the node data directory to a location suitable for unit/integration tests.
    pub fn new_test(dev: Option<u16>) -> Self {
        if let Some(dev) = dev {
            Self { path: PathBuf::from(format!(".node-data-test-{dev}")) }
        } else {
            Self { path: PathBuf::from(".node-data-test") }
        }
    }

    /// Initializes the node data directory path to the development path for the specified network and node index.
    pub fn new_development(network: u16, dev: u16) -> Self {
        // Use the current directory as the base path, and fall back to the
        // cargo manifest directory if the current directory is not available.
        let path = std::env::current_dir()
            .unwrap_or(PathBuf::from(env!("CARGO_MANIFEST_DIR")))
            .join(format!(".node-data-{network}-{dev}"));

        Self::new(path)
    }

    pub fn path(&self) -> &Path {
        &self.path
    }

    /// The location to store the previous peer cache.
    pub fn router_peer_cache_path(&self) -> PathBuf {
        self.path.join(ROUTER_PEER_CACHE_FILE)
    }

    pub fn gateway_peer_cache_path(&self) -> PathBuf {
        self.path.join(GATEWAY_PEER_CACHE_FILE)
    }

    /// The location to store the current proposal cache.
    pub fn current_proposal_cache_path(&self) -> PathBuf {
        self.path.join(CURRENT_PROPOSAL_CACHE_FILE)
    }

    /// The location to record the consensus upgrade that validators require of this node.
    pub fn required_consensus_upgrade_path(&self) -> PathBuf {
        self.path.join(REQUIRED_CONSENSUS_UPGRADE_FILE)
    }

    /// The location used to persist the hotswapped dev committee's starting round.
    pub fn dev_committee_state_path(&self) -> PathBuf {
        self.path.join(DEV_COMMITTEE_STATE_FILE)
    }

    /// The location to store the JWT secret for a given address.
    pub fn jwt_secret_path<D: std::fmt::Display>(&self, address: &D) -> PathBuf {
        self.path.join(jwt_secret_file(address))
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn the_cache_filenames_are_pinned() {
        // These are on-disk names. Renaming one does not fail anything at compile time; it just
        // orphans the file a running node already wrote, so the change should be deliberate.
        assert_eq!(ROUTER_PEER_CACHE_FILE, "router-peer-cache");
        assert_eq!(GATEWAY_PEER_CACHE_FILE, "gateway-peer-cache");
        assert_eq!(CURRENT_PROPOSAL_CACHE_FILE, "current-proposal-cache");
        assert_eq!(LEGACY_ROUTER_PEER_CACHE_FILE, "cached_router_peers");
        assert_eq!(LEGACY_GATEWAY_PEER_CACHE_FILE, "cached_gateway_peers");
    }

    #[test]
    fn the_legacy_filenames_are_distinct_from_the_current_ones() {
        assert_ne!(ROUTER_PEER_CACHE_FILE, LEGACY_ROUTER_PEER_CACHE_FILE);
        assert_ne!(GATEWAY_PEER_CACHE_FILE, LEGACY_GATEWAY_PEER_CACHE_FILE);
        assert_ne!(ROUTER_PEER_CACHE_FILE, GATEWAY_PEER_CACHE_FILE);
    }

    #[test]
    fn every_path_is_rooted_at_the_data_dir() {
        let dir = NodeDataDir::new(PathBuf::from("/var/lib/snarkos"));

        for path in [dir.router_peer_cache_path(), dir.gateway_peer_cache_path(), dir.current_proposal_cache_path()] {
            assert!(path.starts_with(dir.path()), "{path:?} escaped the data dir");
            assert_eq!(path.parent().unwrap(), dir.path());
        }
    }

    #[test]
    fn each_cache_path_is_a_distinct_file() {
        let dir = NodeDataDir::new(PathBuf::from("/var/lib/snarkos"));

        // The router and gateway caches hold different peer sets; sharing a filename would have
        // one silently overwrite the other.
        assert_ne!(dir.router_peer_cache_path(), dir.gateway_peer_cache_path());
        assert_ne!(dir.router_peer_cache_path(), dir.current_proposal_cache_path());
        assert_ne!(dir.gateway_peer_cache_path(), dir.current_proposal_cache_path());
    }

    #[test]
    fn the_jwt_secret_path_agrees_with_the_bare_filename_helper() {
        let dir = NodeDataDir::new(PathBuf::from("/var/lib/snarkos"));
        let address = "aleo1example";

        // `cli::commands::start` builds this path itself out of `path()` and `jwt_secret_file`
        // rather than calling `jwt_secret_path`, so the two constructions have to stay in step or
        // the node writes its JWT secret where the reader will not look.
        assert_eq!(dir.jwt_secret_path(&address), dir.path().join(jwt_secret_file(&address)));
    }

    #[test]
    fn the_jwt_secret_filename_is_scoped_to_the_address() {
        assert_eq!(jwt_secret_file(&"aleo1abc"), PathBuf::from("jwt_secret_aleo1abc.txt"));
        assert_ne!(jwt_secret_file(&"aleo1abc"), jwt_secret_file(&"aleo1def"));
    }

    #[test]
    fn the_legacy_proposal_cache_filename_switches_on_dev() {
        // note: the dev form is a hidden file and the non-dev form is not.
        assert_eq!(legacy_current_proposal_cache_file(1, Some(3)), PathBuf::from(".current-proposal-cache-1-3"));
        assert_eq!(legacy_current_proposal_cache_file(1, None), PathBuf::from("current-proposal-cache-1"));

        // Distinct dev indices must not collide.
        assert_ne!(legacy_current_proposal_cache_file(1, Some(0)), legacy_current_proposal_cache_file(1, Some(1)));
        // Neither must distinct networks.
        assert_ne!(legacy_current_proposal_cache_file(0, None), legacy_current_proposal_cache_file(1, None));
    }

    #[test]
    fn test_data_dirs_are_separated_by_dev_index() {
        assert_eq!(NodeDataDir::new_test(None).path(), Path::new(".node-data-test"));
        assert_eq!(NodeDataDir::new_test(Some(2)).path(), Path::new(".node-data-test-2"));

        // Two dev nodes running side by side must not share a data dir.
        assert_ne!(NodeDataDir::new_test(Some(0)), NodeDataDir::new_test(Some(1)));
        assert_ne!(NodeDataDir::new_test(None), NodeDataDir::new_test(Some(0)));
    }

    #[test]
    fn development_data_dirs_are_absolute_and_separated_by_network_and_index() {
        let first = NodeDataDir::new_development(1, 0);
        let second = NodeDataDir::new_development(1, 1);
        let other_network = NodeDataDir::new_development(2, 0);

        // The path is anchored at the current directory, so it must not be a bare relative name.
        assert!(first.path().is_absolute());
        assert_eq!(first.path().file_name().unwrap(), ".node-data-1-0");

        assert_ne!(first, second);
        assert_ne!(first, other_network);
    }
}

```

### Core Architecture Module: `utilities/src/signals.rs`
```
// Copyright (c) 2019-2026 Provable Inc.
// This file is part of the snarkOS library.

// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at:

// http://www.apache.org/licenses/LICENSE-2.0

// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use crate::locks::parking_lot::{Mutex, RwLock};

use std::sync::{
    Arc,
    atomic::{AtomicBool, Ordering},
};

use tokio::{runtime::Handle, sync::oneshot};

use tracing::{debug, error, trace};

/// Generic trait that can be queried for whether current process should be stopped.
/// This is implemented by `SignalHandler` and `SimpleStoppable`.
pub trait Stoppable: Send + Sync {
    /// Initiates shutdown of the node.
    fn stop(&self);

    /// Returns `true` if the node is (in the process of being) stopped.
    fn is_stopped(&self) -> bool;
}

/// Wrapper around `AtomicBool` that implements the `Stoppable` trait.
///
/// This is useful when no signal or complex shutdown handling is necessary (e.g., in a test environment).
pub struct SimpleStoppable {
    state: AtomicBool,
}

impl SimpleStoppable {
    pub fn new() -> Arc<Self> {
        Arc::new(Self { state: AtomicBool::new(false) })
    }
}

impl Stoppable for SimpleStoppable {
    fn stop(&self) {
        self.state.store(true, Ordering::SeqCst);
    }

    fn is_stopped(&self) -> bool {
        self.state.load(Ordering::SeqCst)
    }
}

/// Helper for signal handling that implements the `Stoppable` trait.
///
/// This struct will set itself to "stopped" as soon as the process receives Ctrl+C.
/// It can also be manually stopped (e.g., when the node encounters a fatal error)
pub struct SignalHandler {
    /// This sender is used to notify a waiting task that the node has been stopped.
    /// If this is `None`, the node is in the process of shutting down.
    stopped_sender: RwLock<Option<oneshot::Sender<()>>>,

    /// This receiver is used to wait for the node to be stopped.
    stopped_receiver: Mutex<Option<oneshot::Receiver<()>>>,

    /// The reason the node was stopped with, if the process should exit with an error.
    error: Mutex<Option<String>>,

    /// An optional tokio runtime handle.
    pub handle: Option<Handle>,
}

impl SignalHandler {
    /// Spawns a background tasks that listens for Ctrl+C and returns `Self`.
    pub fn new(handle: Option<Handle>) -> Arc<Self> {
        let (stopped_sender, stopped_receiver) = oneshot::channel();
        let obj = Arc::new(Self {
            stopped_sender: RwLock::new(Some(stopped_sender)),
            stopped_receiver: Mutex::new(Some(stopped_receiver)),
            error: Default::default(),
            handle,
        });

        {
            let obj = obj.clone();
            tokio::spawn(async move {
                obj.handle_signals().await;
            });
        }

        obj
    }

    /// Logic for the background task that waits for a signal.
    async fn handle_signals(&self) {
        #[cfg(target_family = "unix")]
        let signal_listener = async move {
            use tokio::signal::unix::{SignalKind, signal};

            // Handle SIGINT, SIGTERM, SIGQUIT, and SIGHUP.
            let mut s_int = signal(SignalKind::interrupt())?;
            let mut s_term = signal(SignalKind::terminate())?;
            let mut s_quit = signal(SignalKind::quit())?;
            let mut s_hup = signal(SignalKind::hangup())?;

            tokio::select!(
                _ = s_int.recv() => trace!("Received SIGINT"),
                _ = s_term.recv() => trace!("Received SIGTERM"),
                _ = s_quit.recv() => trace!("Received SIGQUIT"),
                _ = s_hup.recv() => trace!("Received SIGHUP"),
            );

            std::io::Result::<()>::Ok(())
        };

        #[cfg(not(target_family = "unix"))]
        let signal_listener = async move {
            tokio::signal::ctrl_c().await?;
            std::io::Result::<()>::Ok(())
        };

        // Block until we receive a signal.
        match signal_listener.await {
            Ok(()) => debug!("Received signal, shutting down..."),
            Err(error) => error!("tokio::signal encountered an error: {error}"),
        }

        self.stop();
    }

    /// Stops the node, and records `error` as the reason for the process to exit with an error.
    ///
    /// Only the first error is kept.
    pub fn stop_with_error(&self, error: String) {
        self.error.lock().get_or_insert(error);
        self.stop();
    }

    /// Returns the error the node was stopped with, if any.
    pub fn error(&self) -> Option<String> {
        self.error.lock().clone()
    }

    /// Waits until the signal handler was invoked or the stopped flag was set some other way.
    ///
    /// Note: This can only be called once, and must not be called concurrently.
    pub async fn wait_for_signals(&self) {
        let Some(receiver) = self.stopped_receiver.lock().take() else {
            panic!("wait_for_signals must be called at most once");
        };

        if let Err(err) = receiver.await {
            error!("wait_for_signals encountered an error: {err}");
        }
    }
}

impl Stoppable for SignalHandler {
    fn stop(&self) {
        if let Some(stopped_sender) = self.stopped_sender.write().take() {
            let _ = stopped_sender.send(());
        }
    }

    fn is_stopped(&self) -> bool {
        self.stopped_sender.read().is_none()
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn a_simple_stoppable_starts_running_and_latches_when_stopped() {
        let stoppable = SimpleStoppable::new();
        assert!(!stoppable.is_stopped());

        stoppable.stop();
        assert!(stoppable.is_stopped());

        // Stopping is idempotent; a second fatal error during shutdown must not misbehave.
        stoppable.stop();
        assert!(stoppable.is_stopped());
    }

    #[tokio::test]
    async fn a_signal_handler_can_be_stopped_without_a_signal() {
        let handler = SignalHandler::new(None);
        assert!(!handler.is_stopped());

        // The manual path, used when the node hits a fatal error rather than a Ctrl+C.
        handler.stop();
        assert!(handler.is_stopped());
    }

    #[tokio::test]
    async fn a_signal_handler_keeps_the_first_error_it_was_stopped_with() {
        let handler = SignalHandler::new(None);
        assert_eq!(handler.error(), None);

        handler.stop_with_error("first".to_string());
        handler.stop_with_error("second".to_string());

        assert!(handler.is_stopped());
        assert_eq!(handler.error().as_deref(), Some("first"));
    }

    #[tokio::test]
    async fn stopping_a_signal_handler_twice_is_harmless() {
        let handler = SignalHandler::new(None);

        handler.stop();
        handler.stop();

        assert!(handler.is_stopped());
    }

    #[tokio::test]
    async fn waiting_returns_once_the_handler_is_stopped() {
        let handler = SignalHandler::new(None);

        let waiter = handler.clone();
        let task = tokio::spawn(async move { waiter.wait_for_signals().await });

        handler.stop();

        // The wait must resolve off the manual stop, not only off a real signal.
        tokio::time::timeout(std::time::Duration::from_secs(10), task)
            .await
            .expect("wait_for_signals did not return after stop")
            .unwrap();
    }

    #[tokio::test]
    async fn waiting_returns_immediately_if_already_stopped() {
        let handler = SignalHandler::new(None);
        handler.stop();

        tokio::time::timeout(std::time::Duration::from_secs(10), handler.wait_for_signals())
            .await
            .expect("wait_for_signals did not return for an already-stopped handler");
    }
}

```

### Core Architecture Module: `.ci/rest_api_helper.py`
```
#!/usr/bin/env python3

import asyncio
import aiohttp
import random
import time
import sys

from sys import argv

BLOCK_HEIGHT_URL = "http://localhost:3030/v2/testnet/block/height/latest"
GET_BLOCK_BASE_URL = "http://localhost:3030/v2/testnet/block"
MIN_BLOCK = 1
MAX_BLOCK = 250
NUM_WORKERS = 8

# Statistics
stats = {
    'successful_requests': 0,
    'failed_requests': 0,
}


def write_results(mode, total_wait, endpoint):
    num_ops = stats['successful_requests']
    throughput = num_ops / total_wait

    print(f'🎉 REST benchmark "{mode}" done! It took {total_wait} seconds'
          f' for {num_ops} ops. Throughput was {throughput} ops/s.')

    with open('info.txt', 'r') as f:
        snapshot_info = f.read().replace('\n', '')

    with open("results.json", "a") as f:
        f.write(f'{{ "name": "rest-{mode}", "unit": "ops/s", '
                f'"value": {throughput}, "extra": "num_ops={num_ops}, '
                f'total_wait={total_wait}, endpoint={endpoint}, '
                f'{snapshot_info}" }},\n')


async def make_request(session, worker_id, mode):
    """Make a single async request to the block endpoint"""

    if mode == "get-block":
        # Checks that any block can be retrieved in a reasonable time.
        block_id = random.randint(MIN_BLOCK, MAX_BLOCK)
        url = f"{GET_BLOCK_BASE_URL}/{block_id}"
    elif mode == "get-latest-block":
        # Tests that the most recent block(s) are cached and can be retrieved even quicker.
        url = f"{GET_BLOCK_BASE_URL}/{MAX_BLOCK}"
    elif mode == "block-height":
        # Fetches the current block height as a basline for the REST API speed.
        url = BLOCK_HEIGHT_URL
    else:
        raise RuntimeError(f'Unknown REST mode "{mode}"')

    try:
        async with session.get(url, timeout=aiohttp.ClientTimeout(total=100)) as response:
            content = await response.read()

            if response.status == 200:
                stats['successful_requests'] += 1
                return True
            else:
                print(f"Request failed: {content}")
                stats['failed_requests'] += 1
                return False

    except asyncio.TimeoutError:
        print("ERROR: Request timed out!")
        stats['failed_requests'] += 1
        return False

    except Exception as err:
        print(f"ERROR: Got exception: {err}")
        stats['failed_requests'] += 1
        return False


async def worker(session, worker_id, mode, reqs_per_worker):
    """Worker coroutine that makes multiple requests"""
    print(f"Worker {worker_id} starting...")
    worker_successful = 0
    worker_failed = 0

    for i in range(reqs_per_worker):
        success = await make_request(session, worker_id, mode)

        if success:
            worker_successful += 1
            if (i+1) % 10 == 0:  # Log every 10th request
                print(f'Worker {worker_id}: Finished {i+1} of '
                      f'{reqs_per_worker} requests')
        else:
            worker_failed += 1
            break

    return worker_successful, worker_failed


async def main(mode, num_workers, reqs_per_worker):
    """Main async function to coordinate the workers"""

    if mode in ["get-block", "get-latest-block"]:
        base_url = GET_BLOCK_BASE_URL
    elif mode == "block-height":
        base_url = BLOCK_HEIGHT_URL
    else:
        raise RuntimeError(f'Unknown REST mode "{mode}"')

    print(f'Starting {num_workers} async workers for "{mode}", '
          f' each making {reqs_per_worker} requests...')
    print(f"Target endpoint: {base_url}")
    print("")

    start_time = time.time()

    # Create HTTP session with connection pooling
    connector = aiohttp.TCPConnector(
        limit=100,  # Total connection pool size
        limit_per_host=50,  # Max connections per host
        keepalive_timeout=30,
        enable_cleanup_closed=True
    )

    async with aiohttp.ClientSession(connector=connector) as session:
        # Create and run all workers concurrently
        tasks = [worker(session, i+1, mode, reqs_per_worker) for i in range(num_workers)]
        results = await asyncio.gather(*tasks, return_exceptions=True)

        # Process results
        for i, result in enumerate(results):
            if isinstance(result, Exception):
                print(f"Worker {i+1} failed with exception: {result}")
            else:
                worker_successful, worker_failed = result

    end_time = time.time()
    duration = end_time - start_time

    if stats['failed_requests'] > 0:
        print(f'REST benchmark "{mode}" failed')
        sys.exit(1)
    else:
        write_results(mode, duration, base_url)
        sys.exit(0)

if __name__ == "__main__":
    # what type of benchmark to run?
    mode = argv[1]
    # how many client tasks?
    num_workers = int(argv[2])
    # how many requests per client task?
    reqs_per_worker = int(argv[3])

    # Run the async main function
    asyncio.run(main(mode, num_workers, reqs_per_worker))

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4790** (2026-12-01): **Insert and remove certificates in one critical section**
  *Symptoms*: ## Motivation  `Storage` keeps a certificate in four maps: `rounds`, `certificates`, `batch_ids` and `transmissions`. Each map has its own lock. An insertion or a removal updated them one after the other. The review of #4788 found three results of this:  - A reader can find a certificate ID in `rounds` and not in `certificates`. Block sync can then skip a certificate as stored, and fail on the next round with `Missing previous certificate`. - Two tasks can both pass `check_certificate` and both insert. For two different certificates from one author in one round, storage keeps both. - Garbage collection can sweep a round between the GC check and the insertion. The certificate and its transmissions then stay in storage for good.  Commits:  1. Adds a `certificate_updates` mutex. Insertion, removal and the garbage collection sweep of a round hold it for the whole update. Readers do not take it. The three in-memory maps change together under the write lock of `rounds`. Transmissions are inserted before the certificate becomes visible, and removed after it is gone. 2. `insert_certificate_atomic` repeats the GC round, certificate ID and author checks under the mutex. It returns the same errors as `check_certificate`. Block sync handles the trusted and the untrusted path alike. 3. Garbage collection sweeps only the rounds in storage, not every round number up to the GC round. The checked insertion and the test-only insertion share one write path, `insert_certificate_locked`. The `_lo

- **Issue #4781** (2026-12-01): **Remove a block response that fails in client block sync, and ban its sender**
  *Symptoms*: ## Motivation  A client's peer can send a block that fails `check_next_block`. Client block sync then had two bad results:  - The block stayed buffered at the next height ([the error returned](https://github.com/aleo-labs-protocol/snarkOS/blob/04985e7d6/node/sync/src/block_sync.rs#L971-L974) before [the removal](https://github.com/aleo-labs-protocol/snarkOS/blob/04985e7d6/node/sync/src/block_sync.rs#L996)). No other peer could replace it, and the node never requested the height again. The client stopped until restart. - For a block with a round at or below the latest round, the ["ledger already advanced" skip](https://github.com/aleo-labs-protocol/snarkOS/blob/04985e7d6/node/sync/src/block_sync.rs#L965-L969) fired. The client dropped the block, moved the sync height past the ledger height, and never requested the skipped heights again.  What [`try_advancing_block_synchronization`](https://github.com/aleo-labs-protocol/snarkOS/blob/5883e1cda/node/sync/src/block_sync.rs#L940-L1059) does now:  - It removes a block that fails, so that the node requests its height again. - The ledger height decides the "ledger already advanced" skip, before the check runs. An error from `check_next_block` never causes a skip. - A response holds the peer that sent it. - [`AdvanceBlockSyncError`](https://github.com/aleo-labs-protocol/snarkOS/blob/5883e1cda/node/sync/src/block_sync.rs#L157-L171) says how the block failed:   - `InvalidBlock`: the block is a Beacon block. `check_next_block` rejects [ev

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

### Incident Patch 1: `afc32e7b` (2026-12-01)
**Commit Message**: Test the insertion races that the critical section closes

The concurrent test covered only one certificate inserted by several
threads. Two of the races had no concurrent test:

- different certificates from one author for one round;
- garbage collection of a round during insertions for that round.

Both new tests fail when the matching check under `certificate_updates`
is disabled.

`test_insert_certificate_atomic_errors` now also checks that garbage
collection removes the stored certificates and their transmissions.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `node/bft/src/helpers/storage.rs` (modified, +146/-0)
```diff
@@ -1931,6 +1931,8 @@ pub(crate) mod tests {
         let (certificate_3, transmissions_3) = sample_certificate();
         storage.garbage_collect_certificates(2).unwrap();
         assert_eq!(storage.gc_round(), 1);
+        // Garbage collection removed the certificates of round 1, and their transmissions.
+        assert_storage(&storage, &[], &[], &[], &Default::default());
         for trusted_ledger_certificate in [false, true] {
             let result = insert(&certificate_3, &transmissions_3, trusted_ledger_certificate);
             assert!(matches!(result, Err(CheckCertificateError::RoundTooLow { .. })));
@@ -1982,6 +1984,150 @@ pub(crate) mod tests {
         }
     }
 
+    /// Verify that exactly one of several concurrent insertions of distinct certificates from the
+    /// same author for the same round succeeds, that the others report
+    /// `CheckCertificateError::SameAuthorAndRound`, and that a refused certificate leaves nothing
+    /// in storage.
+    #[test]
+    fn test_insert_certificates_from_the_same_author_concurrently() {
+        const NUM_THREADS: usize = 4;
+
+        let rng = &mut TestRng::default();
+
+        // Sample a committee.
+        let (committee, private_keys) =
+            snarkvm::ledger::committee::test_helpers::sample_committee_and_keys_for_round(0, 10, rng);
+        // Initialize the ledger.
+        let ledger = Arc::new(MockLedgerService::new(committee));
+        // Initialize the storage.
+        let storage = Storage::<CurrentNetwork>::new(ledger, Arc::new(BFTMemoryService::new()), 1).unwrap();
+
+        for (num_stored, author) in private_keys.iter().enumerate() {
+            // Construct a distinct certificate for each thread, with a full quorum of signers.
+            let other_keys: Vec<_> = private_keys.iter().cloned().filter(|k| k != author).collect();
+            let candidates: Vec<_> = (0..NUM_THREADS)
+                .map(|_| {
+                    let certificate = sample_batch_certificate_for_round_with_committee(
+                        1,
+                        Default::default(),
+                        author,
+                        &other_keys,
+                        rng,
+                    );
+                    let (transmissions, _) = sample_transmissions(&certificate, rng);
+                    (certificate, transmissions)
+                })
+                .collect();
+
+            let barrier = std::sync::Barrier::new(NUM_THREADS);
+            let results: Vec<_> = std::thread::scope(|scope| {
+                let handles: Vec<_> = candidates
+                    .iter()
+                    .map(|(certificate, transmissions)| {
+                        let (storage, barrier) = (&storage, &barrier);
+                        scope.spawn(move || {
+                            barrier.wait();
+                            let result = storage.insert_certificate(
+                                certificate.clone(),
+                                transmissions.clone(),
+                                Default::default(),
+                            );
+                            (certificate, result)
+                        })
+                    })
+                    .collect();
+                handles.into_iter().map(|handle| handle.join().unwrap()).collect()
+            });
+
+            assert_eq!(results.iter().filter(|(_, result)| result.is_ok()).count(), 1);
+            for (certificate, result) in results {
+                match result {
+                    Ok(()) => assert_eq!(
+                        storage.get_certificate_for_round_with_author(1, certificate.author()).as_ref(),
+                        Some(certificate)
+                    ),
+                    Err(error) => {
+                        assert!(matches!(error, CheckCertificateError::SameAuthorAndRound { .. }), "{error:?}");
+                        assert!(!storage.contains_certificate(certificate.id()));
+                        for id in certificate.transmission_ids() {
+                            assert!(
+                                !storage.contains_retrievable_transmission(*id),
+                                "a refused certificate left a transmission"
+                            );
+                        }
+                    }
+                }
+            }
+            assert_eq!(storage.get_certificates_for_round(1).len(), num_stored + 1);
+        }
+    }
+
+    /// Verify that garbage collection that runs concurrently with insertions for the round it
+    /// sweeps leaves none of their certificates or transmissions in storage, whichever comes first.
+    #[test]
+    fn test_garbage_collect_certificates_and_insert_concurrently() {
+        const NUM_ITERATIONS: usize = 50;
+
+        let rng = &mut TestRng::default();
+
+        // Sample a committee.
+        let (committee, private_keys) =
+            snarkvm::ledger::committee::test_helpers::sample_committee_and_keys_for_round(0, 10,
```

---

### Incident Patch 2: `d44d0f6c` (2026-12-01)
**Commit Message**: Merge pull request #4788 from aleo-labs-protocol/fix/benign-cert-sync-race

Do not fail block sync when a certificate is stored concurrently

**File**: `.ci/test_full_upgrade.sh` (modified, +14/-2)
```diff
@@ -67,6 +67,9 @@ SNARKOS_CURRENT_BIN="${SNARKOS_CURRENT_BIN:-snarkos}"
 network_name=$(get_network_name "$network_id")
 log "Using network: $network_name (ID: $network_id)"
 
+# When each node started on the PR binary, as a Unix epoch timestamp.
+declare -a UPGRADED_AT=()
+
 # Handler that stops all nodes on shutdown.
 # shellcheck disable=SC2329
 exit_handler() {
@@ -560,6 +563,7 @@ for node_index in $(seq 0 $((total_validators+total_clients-1))); do
   log "=============================="
 
   stop_node "$node_index"
+  UPGRADED_AT[node_index]=$(epoch_now)
   start_node "$SNARKOS_CURRENT_BIN" "$node_index" "$role" "$log_file"
 
   description="upgraded ${role} ${idx_label} (node index ${node_index})"
@@ -631,10 +635,18 @@ done
 
 log "Upgrade test passed: all nodes upgraded to PR snarkos, the network kept advancing, and every node's consensus version matches the configured schedule."
 
+# Only the release binary may log the certificate sync race error. Clients do not sync certificates.
+for ((node_index = 0; node_index < total_validators; node_index++)); do
+  if log_has_error_since "$log_dir/validator-$node_index.log" "${UPGRADED_AT[node_index]}" "$RELEASE_CERTIFICATE_SYNC_RACE_ERROR"; then
+    log "❌ Test failed! Upgraded validator #${node_index} logged a certificate sync race as an error."
+    exit 1
+  fi
+done
+
+expected_errors="$RELEASE_CERTIFICATE_SYNC_RACE_ERROR"
 # A release validator logs this ERROR once two upgraded validators schedule the new version.
-expected_errors=""
 if [ -n "$NEW_VERSION_HEIGHT" ]; then
-  expected_errors="This node stops before building block [0-9]+, [0-9]+ blocks before that height; upgrade snarkOS before then"
+  expected_errors="$expected_errors|This node stops before building block [0-9]+, [0-9]+ blocks before that height; upgrade snarkOS before then"
 fi
 
 if check_logs "$log_dir" "$total_validators" "$total_clients" "$MAX_VALIDATOR_LOG_SIZE_BYTES" "$MAX_CLIENT_LOG_SIZE_BYTES" "" "$expected_errors"; then
```

**File**: `.ci/test_partial_upgrade.sh` (modified, +11/-2)
```diff
@@ -83,6 +83,8 @@ function wait_for_no_sync() {
 }
 
 declare -a PIDS
+# When each upgraded node started on the current binary, as a Unix epoch timestamp.
+declare -a UPGRADED_AT=()
 
 # Handler that stops all nodes on shutdown.
 # shellcheck disable=SC2329
@@ -263,6 +265,7 @@ log "Clearing ledger for node $last_node and starting with updated binary..."
 stop_node "$last_node"
 "$SNARKOS_RELEASE_BIN" clean "--dev=$last_node" "--network=$network_id"
 log_file="$log_dir/validator-$last_node.log"
+UPGRADED_AT[last_node]=$(epoch_now)
 start_node "$SNARKOS_CURRENT_BIN" "$last_node" "validator" "$log_file"
 
 # Wait and verify the node does NOT sync beyond the new consensus height.
@@ -277,6 +280,7 @@ log "✅ Confirmed: Node #$last_node correctly did not sync beyond new consensus
 #    up to the new consensus version's activation height.
 log "Starting node #$penultimate_index with updated binary..."
 log_file="$log_dir/validator-$penultimate_index.log"
+UPGRADED_AT[penultimate_index]=$(epoch_now)
 start_node "$SNARKOS_CURRENT_BIN" "$penultimate_index" "validator" "$log_file"
 
 # Wait for the last node to sync up to the new consensus version's activation height.
@@ -297,14 +301,19 @@ upgrade_stop="Validators holding at least a third of the stake run ConsensusVers
 outdated_peer="The peer's consensus version for height [0-9]+ is behind ours"
 # The release binary leaves a task running when it shuts down this way.
 surplus_tasks="There are [0-9]+ surplus live tasks"
-expected_errors="$upgrade_stop|$outdated_peer|$surplus_tasks"
+expected_errors="$upgrade_stop|$outdated_peer|$surplus_tasks|$RELEASE_CERTIFICATE_SYNC_RACE_ERROR"
 
-# Only the release validators may log the surplus task error.
+# Only the release validators may log the surplus task error, and only the release binary may log
+# the certificate sync race error.
 for ((node_index = penultimate_index; node_index < total_validators; node_index++)); do
   if grep -E "ERROR.*$surplus_tasks" "$log_dir/validator-$node_index.log"; then
     log "❌ Test failed! Upgraded validator #${node_index} left surplus live tasks."
     exit 1
   fi
+  if log_has_error_since "$log_dir/validator-$node_index.log" "${UPGRADED_AT[node_index]}" "$RELEASE_CERTIFICATE_SYNC_RACE_ERROR"; then
+    log "❌ Test failed! Upgraded validator #${node_index} logged a certificate sync race as an error."
+    exit 1
+  fi
 done
 
 if check_logs "$log_dir" "$total_validators" 0 "$MAX_VALIDATOR_LOG_SIZE_BYTES" "" "" "$expected_errors"; then
```

**File**: `.ci/utils.sh` (modified, +17/-0)
```diff
@@ -121,6 +121,16 @@ function log_lines_since() {
   ' "$log_file"
 }
 
+# Succeeds if the log file has an ERROR line that matches the extended regex, at or after the
+# given Unix epoch timestamp. Prints the matching lines.
+function log_has_error_since() {
+  local log_file=$1
+  local since_epoch=$2
+  local pattern=$3
+
+  log_lines_since "$log_file" "$since_epoch" | grep -E "ERROR.*($pattern)"
+}
+
 # Determine network name based on network_id
 function get_network_name() {
   local network_id=$1
@@ -811,6 +821,13 @@ function compute_throughput {
 # Helper functions to download and build latest stable snarkOS release
 ######################################################################
 
+# A node on the release binary that is catching up can log one of these ERRORs when block sync
+# races with the primary storing the same certificate, or with garbage collection. The node retries
+# and recovers. The current binary skips such a certificate and must not log the ERROR.
+# TODO Remove once the latest release contains #4788.
+# shellcheck disable=SC2034
+RELEASE_CERTIFICATE_SYNC_RACE_ERROR="Failed to insert certificate '[0-9]+\\.\\.' from block [0-9]+ — Certificate (with this author in round [0-9]+ is already in storage|round [0-9]+ already exists in storage|round [0-9]+ is at or below the GC round [0-9]+)"
+
 # Release binary will be installed here via `cargo install --root`.
 SNARKOS_RELEASE_DIR="${SNARKOS_RELEASE_DIR:-$PWD/.ci/release-snarkos}"
 SNARKOS_RELEASE_BIN="${SNARKOS_RELEASE_BIN:-$SNARKOS_RELEASE_DIR/bin/snarkos}"
```

**File**: `node/bft/src/helpers/storage.rs` (modified, +102/-13)
```diff
@@ -43,9 +43,12 @@ use tokio_util::sync::CancellationToken;
 
 /// Errors returned by [`Storage::check_certificate`] (and therefore [`Storage::insert_certificate`]).
 ///
-/// The `SameCertificate` and `SameAuthorAndRound` variants describe benign races: concurrent sync
-/// paths regularly try to insert the same certificate, and the loser of that race should treat its
-/// failure as a no-op (the certificate is in fact present in storage) rather than a hard error.
+/// The `SameCertificate` variant describes a benign race: concurrent sync paths regularly try to
+/// insert the same certificate, and the loser of that race should treat its failure as a no-op
+/// (the certificate is in storage, or another task is inserting it) rather than a hard error.
+///
+/// The `SameAuthorAndRound` variant means storage holds a different certificate by that author
+/// for that round.
 #[derive(Debug, thiserror::Error)]
 pub enum CheckCertificateError {
     #[error("Certificate round {round} already exists in storage (gc_round = {gc_round})")]
@@ -59,8 +62,10 @@ pub enum CheckCertificateError {
 }
 
 impl CheckCertificateError {
-    /// Whether the error indicates the certificate is already in storage (a benign sync race
-    /// rather than a hard failure). Callers should not log benign errors at ERROR.
+    /// Whether storage declined the certificate for a reason other than the certificate being
+    /// invalid. Callers should not log benign errors at ERROR.
+    ///
+    /// This includes `SameAuthorAndRound`, although storage then holds a different certificate.
     pub fn is_benign(&self) -> bool {
         matches!(self, Self::SameCertificate { .. } | Self::SameAuthorAndRound { .. } | Self::RoundTooLow { .. })
     }
@@ -365,6 +370,11 @@ impl<N: Network> Storage<N> {
         self.rounds.read().get(&round).is_some_and(|set| set.iter().any(|(_, a)| a == &author))
     }
 
+    /// Returns the ID of the certificate from the specified `author` in the given `round`, if there is one.
+    fn certificate_id_in_round_from(&self, round: u64, author: Address<N>) -> Option<Field<N>> {
+        self.rounds.read().get(&round)?.iter().find(|(_, a)| a == &author).map(|(id, _)| *id)
+    }
+
     /// Returns `true` if the storage contains the specified `certificate ID`.
     pub fn contains_unprocessed_certificate(&self, certificate_id: Field<N>) -> bool {
         // Check if the certificate ID exists in storage.
@@ -685,9 +695,10 @@ impl<N: Network> Storage<N> {
     /// - The signers have reached the quorum threshold (N - f).
     ///
     /// # Errors
-    /// Returns [`CheckCertificateError::SameCertificate`] or [`CheckCertificateError::SameAuthorAndRound`]
-    /// if the certificate (or one from the same author for the same round) is already in storage.
-    /// These are benign during concurrent sync; callers should not log them at ERROR.
+    /// Returns [`CheckCertificateError::SameCertificate`] if the certificate is already in storage,
+    /// which is benign during concurrent sync; callers should not log it at ERROR.
+    /// Returns [`CheckCertificateError::SameAuthorAndRound`] if storage holds a different certificate
+    /// from the same author for the same round.
     pub fn check_certificate(
         &self,
         certificate: &BatchCertificate<N>,
@@ -707,8 +718,14 @@ impl<N: Network> Storage<N> {
         }
 
         // Ensure the storage does not already contain a certificate for this author in this round.
-        if self.contains_certificate_in_round_from(round, certificate.author()) {
-            return Err(CheckCertificateError::SameAuthorAndRound { round, gc_round });
+        // It can be this certificate even though the check above passed: an insertion writes the
+        // round entry before the certificate entry, and another task can be in between the two.
+        if let Some(stored_id) = self.certificate_id_in_round_from(round, certificate.author()) {
+            return Err(if stored_id == certificate.id() {
+                CheckCertificateError::SameCertificate { round, gc_round }
+            } else {
+                CheckCertificateError::SameAuthorAndRound { round, gc_round }
+            });
         }
 
         // Ensure the batch header is well-formed.
@@ -1020,9 +1037,19 @@ impl<N: Network> Storage<N> {
             self.insert_certificate_atomic(certificate, aborted_transmissions, missing_transmissions);
             Ok(())
         } else {
-            self.insert_certificate(certificate, missing_transmissions, aborted_transmissions).with_context(|| {
-                format!("Failed to insert certificate '{certificate_id}' from block {}", block.height())
-            })
+            match self.insert_certificate(certificate, missing_transmissions, aborted_transmissions) {
+                // The checks at the top of this function are not atomic with the insertion: garbage
+                // collection can pass the round, or another task can store the certificate, in bet
```

---

### Incident Patch 3: `669db3f8` (2026-12-01)
**Commit Message**: Merge pull request #4781 from aleo-labs-protocol/fix/client-invalid-block-response

Remove a block response that fails in client block sync, and ban its sender

**File**: `node/bft/ledger-service/src/mock.rs` (modified, +70/-2)
```diff
@@ -21,12 +21,13 @@ use snarkvm::{
         PendingBlock,
         Transaction,
         committee::Committee,
-        narwhal::{BatchCertificate, Data, Transmission, TransmissionID},
+        narwhal::{BatchCertificate, Data, Subdag, Transmission, TransmissionID},
         puzzle::{Solution, SolutionID},
     },
     prelude::{Address, ConsensusVersion, Field, Network, Result, Zero, bail, consensus_config_value},
 };
 
+use indexmap::IndexMap;
 use snarkos_utilities::locks::parking_lot::Mutex;
 use std::{
     collections::{BTreeMap, HashSet},
@@ -44,6 +45,11 @@ pub struct MockLedgerService<N: Network> {
     known_transmission_ids: HashSet<TransmissionID<N>>,
     /// The transmission IDs for which the containment check returns an error, as a failed ledger read would.
     unreadable_transmission_ids: HashSet<TransmissionID<N>>,
+    /// The hashes of the blocks that `check_next_block` accepts.
+    valid_block_hashes: HashSet<N::BlockHash>,
+    /// The hashes of the blocks for which `advance_to_next_block` returns an error, as a failed ledger write
+    /// would.
+    unwritable_block_hashes: HashSet<N::BlockHash>,
 }
 
 impl<N: Network> MockLedgerService<N> {
@@ -54,6 +60,8 @@ impl<N: Network> MockLedgerService<N> {
             height_to_round_and_hash: Default::default(),
             known_transmission_ids: Default::default(),
             unreadable_transmission_ids: Default::default(),
+            valid_block_hashes: Default::default(),
+            unwritable_block_hashes: Default::default(),
         }
     }
 
@@ -75,6 +83,18 @@ impl<N: Network> MockLedgerService<N> {
         Self { known_transmission_ids, ..Self::new(committee) }
     }
 
+    /// Makes `check_next_block` accept the blocks with the given hashes.
+    pub fn with_valid_block_hashes(mut self, hashes: impl IntoIterator<Item = N::BlockHash>) -> Self {
+        self.valid_block_hashes.extend(hashes);
+        self
+    }
+
+    /// Makes `advance_to_next_block` fail for the blocks with the given hashes, as a failed ledger write would.
+    pub fn with_unwritable_block_hashes(mut self, hashes: impl IntoIterator<Item = N::BlockHash>) -> Self {
+        self.unwritable_block_hashes.extend(hashes);
+        self
+    }
+
     /// Makes the containment check fail for the given transmission IDs.
     pub fn with_unreadable_transmission_ids(
         mut self,
@@ -263,7 +283,7 @@ impl<N: Network> LedgerService<N> for MockLedgerService<N> {
 
     /// Begins a ledger update.
     fn begin_ledger_update<'a>(&'a self) -> Result<Box<dyn LedgerUpdateService<N> + 'a>, BeginLedgerUpdateError> {
-        unimplemented!();
+        Ok(Box::new(MockLedgerUpdate { ledger: self }))
     }
 
     /// Returns the spent cost for a transaction in microcredits.
@@ -281,3 +301,51 @@ impl<N: Network> LedgerService<N> for MockLedgerService<N> {
         false
     }
 }
+
+/// A ledger update on a [`MockLedgerService`]. `check_next_block` accepts only the blocks marked
+/// valid. It fails the others with `InvalidRound` if the round is not above the latest round, and
+/// with `VerificationFailed` otherwise.
+struct MockLedgerUpdate<'a, N: Network> {
+    ledger: &'a MockLedgerService<N>,
+}
+
+impl<N: Network> LedgerUpdateService<N> for MockLedgerUpdate<'_, N> {
+    fn check_block_subdag(
+        &self,
+        _block: Block<N>,
+        _prefix: &[PendingBlock<N>],
+    ) -> Result<PendingBlock<N>, CheckBlockError<N>> {
+        unimplemented!();
+    }
+
+    fn check_block_content(&self, _block: PendingBlock<N>) -> Result<Block<N>, CheckBlockError<N>> {
+        unimplemented!();
+    }
+
+    fn check_next_block(&self, block: Block<N>) -> Result<Block<N>, CheckBlockError<N>> {
+        if self.ledger.valid_block_hashes.contains(&block.hash()) {
+            return Ok(block);
+        }
+        let latest_round = self.ledger.get_block_round(self.ledger.latest_block_height())?;
+        if block.round() <= latest_round {
+            return Err(CheckBlockError::InvalidRound { new: block.round(), previous: latest_round });
+        }
+        Err(CheckBlockError::VerificationFailed { inner: anyhow::anyhow!("invalid block") })
+    }
+
+    fn prepare_advance_to_next_quorum_block(
+        &self,
+        _subdag: Subdag<N>,
+        _transmissions: IndexMap<TransmissionID<N>, Transmission<N>>,
+    ) -> Result<Block<N>, CheckBlockError<N>> {
+        unimplemented!();
+    }
+
+    fn advance_to_next_block(&self, block: &Block<N>) -> Result<()> {
+        if self.ledger.unwritable_block_hashes.contains(&block.hash()) {
+            bail!("failed ledger write");
+        }
+        self.ledger.height_to_round_and_hash.lock().insert(block.height(), (block.round(), block.hash()));
+        Ok(())
+    }
+}
```

**File**: `node/src/client/mod.rs` (modified, +8/-3)
```diff
@@ -23,7 +23,7 @@ use crate::{
 };
 
 use snarkos_account::Account;
-use snarkos_node_network::{ConnectionMode, NodeType};
+use snarkos_node_network::{ConnectionMode, NodeType, PeerPoolHandling};
 use snarkos_node_rest::{Rest, RestVerificationLimits};
 use snarkos_node_router::{
     Heartbeat,
@@ -33,7 +33,7 @@ use snarkos_node_router::{
     Routing,
     messages::{Message, UnconfirmedSolution, UnconfirmedTransaction},
 };
-use snarkos_node_sync::{BlockSync, Ping};
+use snarkos_node_sync::{AdvanceBlockSyncError, BlockSync, Ping};
 use snarkos_node_tcp::{
     P2P,
     protocols::{Disconnect, Handshake, OnConnect, Reading},
@@ -320,11 +320,16 @@ impl<N: Network, C: ConsensusStorage<N>> Client<N, C> {
 
     /// Client-side version of [`snarkvm_node_bft::Sync::try_advancing_block_synchronization`].
     async fn try_advancing_block_synchronization(&self) {
+        let height = self.ledger.latest_height();
         let has_new_blocks = match self.sync.try_advancing_block_synchronization().await {
             Ok(val) => val,
             Err(err) => {
                 error!("Block synchronization failed - {err}");
-                return;
+                if let AdvanceBlockSyncError::InvalidBlock { peer_ip, .. } = err {
+                    self.router().ip_ban_peer(peer_ip, Some(&err.to_string()));
+                }
+                // The pass can advance the ledger before it fails.
+                self.ledger.latest_height() > height
             }
         };
 
```

**File**: `node/sync/src/block_sync.rs` (modified, +258/-26)
```diff
@@ -32,7 +32,7 @@ use snarkos_utilities::locks::{
 
 use snarkvm::{
     console::network::{ConsensusVersion, Network},
-    ledger::{Block, CheckBlockError},
+    ledger::Block,
     utilities::flatten_error,
 };
 
@@ -112,9 +112,9 @@ type FailedRequests<H> = BTreeMap<u32, (Option<H>, Option<H>)>;
 struct OutstandingRequest<N: Network> {
     request: SyncRequest<N>,
     timestamp: Instant,
-    /// The corresponding response (if any).
+    /// The corresponding response (if any), and the peer that sent it.
     /// This is guaranteed to be Some if sync_ips for the given request are empty.
-    response: Option<Block<N>>,
+    response: Option<(Block<N>, SocketAddr)>,
 }
 
 /// A peer's block locators, and which of the blocks they advertise it serves.
@@ -158,6 +158,22 @@ pub struct BlockRequestsSummary {
     completed: String,
 }
 
+/// Why [`BlockSync::try_advancing_block_synchronization`] stopped at a block.
+#[derive(thiserror::Error, Debug)]
+pub enum AdvanceBlockSyncError {
+    /// The block that `peer_ip` sent is invalid whatever the state of this node: it is a Beacon
+    /// block after genesis.
+    #[error("Peer '{peer_ip}' sent an invalid block at height {height} - {error}")]
+    InvalidBlock { height: u32, peer_ip: SocketAddr, error: anyhow::Error },
+    /// The check of the block that `peer_ip` sent failed or stopped. The cause can be the block or
+    /// this node, e.g. a failed ledger read or a slow clock.
+    #[error("The block at height {height} from peer '{peer_ip}' failed the ledger check - {error}")]
+    FailedCheck { height: u32, peer_ip: SocketAddr, error: anyhow::Error },
+    /// The ledger update did not start, or the ledger did not store a block that passed the check.
+    #[error(transparent)]
+    Other(#[from] anyhow::Error),
+}
+
 #[derive(thiserror::Error, Debug)]
 pub enum InsertBlockResponseError<N: Network> {
     #[error("Empty block response")]
@@ -889,6 +905,11 @@ impl<N: Network> BlockSync<N> {
     /// or `None` otherwise. This does not remove the block from the `responses` map.
     #[inline]
     pub fn peek_next_block(&self, next_height: u32) -> Option<Block<N>> {
+        self.peek_next_response(next_height).map(|(block, _)| block)
+    }
+
+    /// Returns the next block (see [`Self::peek_next_block`]) and the peer that sent it.
+    fn peek_next_response(&self, next_height: u32) -> Option<(Block<N>, SocketAddr)> {
         // Determine if the request is complete:
         // either there is no request for `next_height`, or the request has no peer socket addresses left.
         if let Some(entry) = self.requests.read().get(&next_height) {
@@ -911,12 +932,16 @@ impl<N: Network> BlockSync<N> {
     ///
     /// Returns true, if new blocks were added to the ledger.
     ///
+    /// A block that fails is removed, so that its height is requested again. If the block is invalid
+    /// or fails the ledger check, the peer that sent it is removed with its other blocks, and the
+    /// error names it.
+    ///
     /// # Usage
     /// This is only called in [`Client::try_block_sync`] and should not be called concurrently by multiple tasks.
     /// Validators do not call this function, and instead invoke
     /// [`snarkos_node_bft::Sync::try_advancing_block_synchronization`] which also updates the BFT state.
     #[inline]
-    pub async fn try_advancing_block_synchronization(&self) -> Result<bool> {
+    pub async fn try_advancing_block_synchronization(&self) -> Result<bool, AdvanceBlockSyncError> {
         // Acquire the lock to ensure this function is called only once at a time.
         // If the lock is already acquired, return early.
         //
@@ -939,7 +964,7 @@ impl<N: Network> BlockSync<N> {
         loop {
             let next_height = current_height + 1;
 
-            let Some(block) = self.peek_next_block(next_height) else {
+            let Some((block, peer_ip)) = self.peek_next_response(next_height) else {
                 break;
             };
 
@@ -951,32 +976,33 @@ impl<N: Network> BlockSync<N> {
 
             let ledger = self.ledger.clone();
 
-            let (advanced, stop) = tokio::task::spawn_blocking(move || {
+            let result = tokio::task::spawn_blocking(move || {
                 let ledger_update = match ledger.begin_ledger_update() {
                     Ok(update) => update,
                     Err(BeginLedgerUpdateError::ShuttingDown) => {
                         info!("BlockSync cannot advance the ledger any more. The node is shutting down.");
                         return Ok((false, true));
                     }
                     Err(err) => {
-                        return Err(anyhow!("Unexpected error when beginning ledger update: {err}"));
+                        return Err(anyhow!("Unexpected error when beginning ledger update: {err}").into());
                     }
                 };
 
+                if ledger.latest_block_height() >= next_height {
+                    debug!("Skipping a blo
```

#### Recent Merged Pull Requests:
- **PR #4816** (2026-12-01): Bump crates with security advisories (@aleo-labs-merge-bot[bot])
- **PR #4815** (2026-12-01): Prepare snarkOS 5.0.0 for mainnet V23 (@snarkworld)
- **PR #4813** (2026-11-30): Bump built from 0.8.1 to 0.9.0 (@dependabot[bot])
- **PR #4812** (2026-11-30): Bump rlimit from 0.11.0 to 0.12.0 (@dependabot[bot])
- **PR #4811** (2026-11-30): Bump taiki-e/install-action from 2.90.6 to 2.90.11 in the github-actions group (@dependabot[bot])
- **PR #4810** (2026-11-30): Bump snarkVM to aleo-labs-protocol/snarkVM@e289eee60 (@aleo-labs-merge-bot[bot])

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

## X. Test the insertion races that the critical section closes

**RULE**:
When implementing operations in `node/bft/src/helpers/storage.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in aleo-labs-protocol/snarkOS. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `afc32e7b`: Test the insertion races that the critical section closes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `node/bft/src/helpers/storage.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        // Garbage collection removed the certificates of round 1, and their transmissions.
        assert_storage(&storage, &[], &[], &[], &Default::default());
    /// Verify that exactly one of several concurrent insertions of distinct certificates from the
    /// same author for the same round succeeds, that the others report
    /// `CheckCertificateError::SameAuthorAndRound`, and that a refused certificate leaves nothing
    /// in storage.
    #[test]
    fn test_insert_certificates_from_the_same_author_concurrently() {
        const NUM_THREADS: usize = 4;

        let rng = &mut TestRng::default();

        // Sample a committee.
        let (committee, private_keys) =
            snarkvm::ledger::committee::test_helpers::sample_committee_and_keys_for_round(0, 10, rng);
        // Initialize the ledger.
        let ledger = Arc::new(MockLedgerService::new(committee));
        // Initialize the storage.
        let storage = Storage::<CurrentNetwork>::new(ledger, Arc::new(BFTMemoryService::new()), 1).unwrap();

        for (num_stored, author) in private_keys.iter().enumerate() {
            // Construct a distinct certificate for each thread, with a full quorum of signers
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `afc32e7b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
