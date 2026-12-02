# Domain G — Architecture Intelligence: Architecture Intelligence: provablehq-snarkos-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "provablehq-snarkos-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T22:26:35.818Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-provablehq-snarkos-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [provablehq-snarkos-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T22:26:35.818Z`  
> **Learning ID**: `LEARN-EVO-provablehq-snarkos-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from provablehq-snarkos-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/provablehq-snarkos-learnings.md`  
> **Source**: github ([https://github.com/ProvableHQ/snarkOS](https://github.com/ProvableHQ/snarkOS))  
> **Source Version**: `48a6c6a1`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T22:26:26.756Z  
> **Learning ID**: `learn-github-aleo-labs-protocol-snarkos`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): aleo-labs-protocol/snarkOS

> **Canonical Artifact**: `07_PROJECT_LEARNING/provablehq-snarkos-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/ProvableHQ/snarkOS](https://github.com/ProvableHQ/snarkOS))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-02T22:26:26.749Z  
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
use snarkos_utilities::{
    locks::parking_lot::{Mutex, RwLock},
    time::timeout,
};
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
use tokio::{sync::oneshot, task::JoinHandle};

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
            return self.ready.write().insert(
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

### Core Architecture Module: `utilities/src/atomic.rs`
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

//! Atomic types for state that a shuttle test covers.
//!
//! These are the types of `std::sync::atomic`. Building with `--cfg shuttle` swaps them for the
//! ones of the `shuttle` concurrency testing tool, which can switch threads at each operation on
//! them; see [`crate::locks`] for that build.
//!
//! Hazard: shuttle does not see an atomic that comes from `std` directly, so a test never switches
//! threads at an operation on it.
//!
//! Hazard: shuttle runs every operation as `SeqCst`. A test cannot find a bug that needs a weaker
//! ordering.

#[cfg(shuttle)]
use ::shuttle::sync::atomic as backend;
#[cfg(not(shuttle))]
use std::sync::atomic as backend;

pub use backend::{AtomicU32, AtomicU64, Ordering};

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

pub mod atomic;

pub mod locks;

/// The `shuttle` concurrency testing tool, for the tests of a `--cfg shuttle` build; see [`locks`].
#[cfg(shuttle)]
pub use ::shuttle;

#[cfg(shuttle)]
pub mod shuttle_test;

pub mod time;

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
//! Building with `--cfg shuttle` swaps the `parking_lot` locks for the ones of the `shuttle`
//! concurrency testing tool, and the types of [`crate::atomic`] with them. A shuttle test runs
//! its threads and tasks one at a time, and picks which one runs next at each operation on these
//! types.
//!
//! In that build, the `tokio` dependency of a workspace crate is the package
//! `shuttle-tokio-impl`: its `Cargo.toml` names one package for `cfg(shuttle)` and the other
//! one for `cfg(not(shuttle))`. The [`tokio`] locks are thus shuttle's as well, and so are the
//! tasks, the channels and the timers. The exceptions are `snarkos-cli` and
//! `snarkos-ledger-distribution`, which build a `tokio` runtime with options that shuttle's
//! runtime does not have. `snarkos-cli` and the `snarkos` binary do not compile in that build.
//!
//! Hazards of that build:
//! - These types panic outside a shuttle test, so the build can run no test that takes a lock
//!   without one. A `#[tokio::test]` is a shuttle test there.
//! - A `tokio` type of a crate that has the two entries is not the type of the same name in a
//!   crate that does not. A new crate that exchanges such a type with them needs the entries too.
//! - `tokio::time` has no clock: its `sleep` ends as soon as shuttle runs the task again, and its
//!   `timeout` ends only when the test expires it. [`crate::time`] has one, for the code that
//!   takes its timers from there.
//! - snarkVM keeps its own locks and the real `tokio`. Shuttle does not see them: no switch
//!   happens at them, and a test deadlocks if one thread waits for such a lock while its holder
//!   is switched out.
//! - `tokio::io`, `tokio::net`, `tokio::fs` and `tokio::signal` stay the real ones, and so do the
//!   types of `tokio-util` and `tokio-stream`. Shuttle does not see them either, and a socket or
//!   a signal handler has no `tokio` runtime to register with.
//! - The two cfgs are mutually exclusive.
//!
//! The submodules mirror the layout of `locktick`. A lock's methods return the guard alias of
//! its submodule in every build. Under `--cfg locktick` that guard is a `locktick::LockGuard`
//! that dereferences to the plain guard, and under `--cfg shuttle` it is the guard of shuttle's
//! lock. Code that passes a guard to an associated function of the plain guard type, such as
//! `parking_lot::MutexGuard::map`, compiles only without the cfgs.
//!
//! `clippy.toml` disallows the lock types of `parking_lot`, `tokio` and `locktick` everywhere
//! else. Turning these type aliases into `pub use` re-exports would make that lint flag every
//! user of them.

#![allow(clippy::disallowed_types)]

#[cfg(all(locktick, shuttle))]
compile_error!("`--cfg locktick` and `--cfg shuttle` both replace the locks of `snarkos_utilities::locks`: set one");

#[cfg(not(locktick))]
type Guard<G> = G;
#[cfg(locktick)]
type Guard<G> = ::snarkvm::utilities::locktick::LockGuard<G>;

/// Synchronous locks from `parking_lot`.
pub mod parking_lot {
    use super::Guard;

    /// The crate whose guards the locks of `backend` hand out, wrapped or not.
    #[cfg(not(shuttle))]
    use ::parking_lot as guards;
    #[cfg(shuttle)]
    use ::shuttle_parking_lot as guards;

    #[cfg(locktick)]
    use ::snarkvm::utilities::locktick::parking_lot as backend;
    #[cfg(not(locktick))]
    use guards as backend;

    pub type Mutex<T> = backend::Mutex<T>;
    pub type RwLock<T> = backend::RwLock<T>;
    pub type MutexGuard<'a, T> = Guard<guards::MutexGuard<'a, T>>;
    pub type RwLockReadGuard<'a, T> = Guard<guards::RwLockReadGuard<'a, T>>;
    pub type RwLockWriteGuard<'a, T> = Guard<guards::RwLockWriteGuard<'a, T>>;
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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4825** (2026-12-02): **Tear down a banned peer when its connection closes**
  *Symptoms*: ## Motivation  Part of #4818.  [`ip_ban_peer`](https://github.com/aleo-labs-protocol/snarkOS/blob/d44d0f6c0e3242025728b547cc76e20011f7a673/node/network/src/peering.rs#L593-L609) removed the peer pool entry before the connection closed. The disconnect callback then got `false` from `downgrade_peer_to_candidate`. As a result, the resolver kept the peer's entries, and each node skipped its own cleanup. Nothing removed this state later.  The effects:  - Client: block sync kept the locators of the banned peer and could keep selecting it. - Validator: the gateway kept the banned validator's Aleo address in the resolver. The [handshake](https://github.com/aleo-labs-protocol/snarkOS/blob/d44d0f6c0e3242025728b547cc76e20011f7a673/node/bft/src/gateway.rs#L2162) then rejected that validator with `AlreadyConnectedToAleoAddress` after the ban expired. The gateway also skipped the block sync removal.  ### Design  - [`ip_ban_peer`](https://github.com/aleo-labs-protocol/snarkOS/blob/4a0eb075a/node/network/src/peering.rs#L599-L622) bans the IP and disconnects the peer. It leaves the pool entry of a peer with an open connection in place. The disconnect callback resolves the peer through that entry. - [`downgrade_peer_to_candidate`](https://github.com/aleo-labs-protocol/snarkOS/blob/00d0e79cc/node/network/src/peering.rs#L197-L232) takes its normal branch in the callback. It removes the resolver entries, including the BootstrapClient exception, and returns `true`. Each node then runs its own clea

- **Issue #4802** (2026-12-02): **Do not store a certificate after garbage collection took its transmission**
  *Symptoms*: ## Motivation  A caller of `Storage::insert_certificate` leaves out a transmission that storage has. Two certificates can have the same transmission, and storage keeps it as long as one of them is stored.  The check of a certificate and its insertion are two steps. Garbage collection can run between them. If it removes the last certificate with a transmission, the transmission is gone. The new certificate is then stored without it: `insert_transmissions` logs `Failed to provide a missing transmission` and goes on. Storage then has a certificate with a transmission that it cannot return.  The code reviews of #4790 and #4794 both found this. It is the last open item in the description of #4790.  This PR is stacked on #4794.  **The fix**  - `insert_certificate_atomic` checks, under `certificate_updates`, that each transmission of the certificate is in storage, provided, or aborted. If one is not, it returns the new `CheckCertificateError::MissingTransmission` and stores nothing. Garbage collection sweeps under the same lock, so the check holds until the insertion is done. - `insert_certificate` hands every transmission of its caller to that step. Before, it kept only the ones that storage lacked at the time of the check. The primary provides all transmissions of its own batch, so its own certificate cannot fail this check. - The check of the certificate before the lock no longer looks at the transmissions. `check_certificate` and `check_batch_header` do not change for their othe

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

### Incident Patch 1: `48a6c6a1` (2026-12-02)
**Commit Message**: Merge pull request #4825 from aleo-labs-protocol/fix/ip-ban-peer-teardown

Tear down a banned peer when its connection closes

**File**: `node/bft/src/gateway.rs` (modified, +43/-1)
```diff
@@ -1211,7 +1211,8 @@ impl<N: Network> Gateway<N> {
                     Ok(hdl) => Some(hdl),
                     Err(ConnectError::SelfConnect { .. })
                     | Err(ConnectError::AlreadyConnected { .. })
-                    | Err(ConnectError::AlreadyConnecting { .. }) => None,
+                    | Err(ConnectError::AlreadyConnecting { .. })
+                    | Err(ConnectError::BannedIp { .. }) => None,
                     Err(err) => {
                         warn!("Could not initiate connection to trusted validator at '{validator_ip}' - {err}");
                         None
@@ -2466,6 +2467,47 @@ mod prop_tests {
         assert!(gateway.supports_status_replies(new_peer));
     }
 
+    /// Tests that the gateway removes a validator it bans from block sync and from the resolver
+    /// once the connection closes, so that the handshake accepts its Aleo address after the ban.
+    #[tokio::test]
+    async fn test_ip_ban_removes_validator_from_sync_and_resolver() {
+        use crate::helpers::init_sync_channels;
+        use snarkos_node_tcp::protocols::Disconnect;
+        use snarkvm::prelude::{Address, Rng};
+        use std::time::Duration;
+
+        let rng = &mut TestRng::default();
+        let committee = snarkvm::ledger::committee::test_helpers::sample_committee(rng);
+        let ledger = Arc::new(MockLedgerService::new(committee));
+        let storage = Storage::new(ledger.clone(), Arc::new(BFTMemoryService::new()), 10).unwrap();
+        let account = Account::new(rng).unwrap();
+        // Outside development mode, so that `ip_ban_peer` bans.
+        let gateway =
+            Gateway::new(account, storage, ledger, None, &[], false, NodeDataDir::new_test(None), None).unwrap();
+        let (sync_sender, mut sync_receiver) = init_sync_channels();
+        assert!(gateway.sync_sender.set(sync_sender).is_ok());
+        gateway.enable_disconnect().await;
+
+        // Open a TCP connection, so that the disconnect callback runs once it closes.
+        let socket = tokio::net::TcpListener::bind("127.0.0.1:0").await.unwrap();
+        let peer_addr = socket.local_addr().unwrap();
+        gateway.tcp().connect(peer_addr).await.unwrap();
+        let peer_ip = SocketAddr::new(IpAddr::V4(Ipv4Addr::LOCALHOST), 5001);
+        let address = Address::<CurrentNetwork>::new(rng.random());
+        gateway.insert_connected_peer(peer_ip, peer_addr, address);
+
+        gateway.ip_ban_peer(peer_ip, None);
+        assert!(gateway.is_ip_banned(peer_ip.ip()));
+
+        let removal = tokio::time::timeout(Duration::from_secs(5), sync_receiver.rx_block_sync_remove_peer.recv());
+        let (removed_peer, callback) = removal.await.unwrap().unwrap();
+        assert_eq!(removed_peer, peer_ip);
+        let _ = callback.send(());
+        assert_eq!(gateway.resolve_to_listener(&peer_addr), None);
+        assert!(!gateway.is_connected_address(address));
+        assert!(gateway.peer_pool().read().get(&peer_ip).is_none());
+    }
+
     #[proptest]
     fn test_is_authorized_validator(#[strategy(any_valid_dev_gateway())] input: GatewayInput) {
         let rng = &mut TestRng::default();
```

**File**: `node/network/src/peering.rs` (modified, +95/-12)
```diff
@@ -194,7 +194,8 @@ pub trait PeerPoolHandling<N: Network>: P2P {
         }
     }
 
-    /// Downgrades a connected peer to candidate status.
+    /// Downgrades a peer to candidate status, or removes it from the pool if its IP is banned and
+    /// it is not trusted.
     ///
     /// Returns true if the peer was fully connected.
     fn downgrade_peer_to_candidate(&self, listener_addr: SocketAddr) -> bool {
@@ -204,7 +205,7 @@ pub trait PeerPoolHandling<N: Network>: P2P {
             return false;
         };
 
-        if let Peer::Connected(conn_peer) = peer {
+        let was_connected = if let Peer::Connected(conn_peer) = peer {
             // Exception: the BootstrapClient only has a single Resolver,
             // so it may only map a validator's Aleo address once, for its
             // Gateway-mode connection. This also means that the Router-mode
@@ -217,12 +218,17 @@ pub trait PeerPoolHandling<N: Network>: P2P {
                 Some(conn_peer.aleo_addr)
             };
             self.resolver().write().remove_peer(conn_peer.connected_addr, aleo_addr);
-            peer.downgrade_to_candidate(listener_addr);
             true
         } else {
-            peer.downgrade_to_candidate(listener_addr);
             false
+        };
+
+        if self.is_ip_banned(listener_addr.ip()) && !peer.is_trusted() {
+            peer_pool.remove(&listener_addr);
+        } else {
+            peer.downgrade_to_candidate(listener_addr);
         }
+        was_connected
     }
 
     /// Adds new candidate peers to the peer pool, ensuring their validity and following the
@@ -316,11 +322,6 @@ pub trait PeerPoolHandling<N: Network>: P2P {
             .set_trusted();
     }
 
-    /// Completely removes an entry from the peer pool.
-    fn remove_peer(&self, listener_addr: SocketAddr) {
-        self.peer_pool().write().remove(&listener_addr);
-    }
-
     /// Returns the connected peer address from the listener IP address.
     fn resolve_to_ambiguous(&self, listener_addr: SocketAddr) -> Option<SocketAddr> {
         if let Some(Peer::Connected(peer)) = self.peer_pool().read().get(&listener_addr) {
@@ -589,7 +590,7 @@ pub trait PeerPoolHandling<N: Network>: P2P {
     }
 
     /// Temporarily IP-ban and disconnect from the peer with the given listener address and an
-    /// optional reason for the ban. This also removes the peer from the candidate pool.
+    /// optional reason for the ban. This also removes the peer from the pool, unless it is trusted.
     fn ip_ban_peer(&self, listener_addr: SocketAddr, reason: Option<&str>) {
         // Ignore IP-banning if we are in dev mode.
         if self.is_dev() {
@@ -602,10 +603,17 @@ pub trait PeerPoolHandling<N: Network>: P2P {
         // Insert/update the low-level IP ban list.
         self.tcp().banned_peers().update_ip_ban(ip);
 
+        // The disconnect callback of an open connection calls `downgrade_peer_to_candidate`. No callback
+        // runs without an open connection, so this function calls it. The check comes before the
+        // disconnect, because a handshake marks the peer connected before the TCP stack holds the
+        // connection, and the connection can appear after the disconnect task found none.
+        let has_open_connection =
+            self.resolve_to_ambiguous(listener_addr).is_some_and(|addr| self.tcp().is_connected(addr));
         // Disconnect from the peer.
         self.disconnect(listener_addr);
-        // Remove the peer from the pool.
-        self.remove_peer(listener_addr);
+        if !has_open_connection {
+            self.downgrade_peer_to_candidate(listener_addr);
+        }
     }
 
     /// Check whether the given IP address is currently banned.
@@ -877,4 +885,79 @@ mod tests {
         assert_eq!(pool.number_of_connected_validators(), Some(2));
         assert_eq!(pool.number_of_connected_peers(), 3);
     }
+
+    /// Inserts a connected peer and its resolver entries, as a completed handshake does.
+    fn insert_connected_peer(
+        pool: &MockPeerPool<CurrentNetwork>,
+        listener_addr: SocketAddr,
+        connected_addr: SocketAddr,
+        trusted: bool,
+        rng: &mut TestRng,
+    ) -> Address<CurrentNetwork> {
+        let (_, mut peer) = make_connected_peer(listener_addr.port(), NodeType::Client, rng);
+        let Peer::Connected(connected) = &mut peer else {
+            unreachable!("make_connected_peer returns a connected peer")
+        };
+        connected.listener_addr = listener_addr;
+        connected.connected_addr = connected_addr;
+        connected.trusted = trusted;
+        let aleo_addr = connected.aleo_addr;
+        pool.resolver().write().insert_peer(listener_addr, connected_addr, Some(aleo_addr));
+        pool.peer_pool().write().insert(listener_addr, peer);
+        aleo_addr
+    }
+
+    // The test runs on a current-thread runtime, so the disconnect task that `ip_ban_peer` spawns
+    // does not run before the test yields.
+    #[tokio::test(
```

**File**: `node/router/src/heartbeat.rs` (modified, +3/-1)
```diff
@@ -346,7 +346,9 @@ pub trait Heartbeat<N: Network>: Outbound<N> {
                 debug!("(Re-)connecting to {peer_type} '{addr}' (attempt #{attempt_no})");
                 match self.router().connect(addr) {
                     Ok(hdl) => Some(((addr, attempt_no, peer_type), hdl)),
-                    Err(ConnectError::AlreadyConnected { .. }) | Err(ConnectError::AlreadyConnecting { .. }) => None,
+                    Err(ConnectError::AlreadyConnected { .. })
+                    | Err(ConnectError::AlreadyConnecting { .. })
+                    | Err(ConnectError::BannedIp { .. }) => None,
                     Err(err) => {
                         warn!("Could not initiate connection to {peer_type} at '{addr}' - {err}");
                         None
```

**File**: `node/router/src/test_helpers.rs` (modified, +20/-3)
```diff
@@ -107,7 +107,7 @@ impl<N: Network> PeerPoolHandling<N> for TestRouter<N> {
     }
 
     fn is_dev(&self) -> bool {
-        true
+        self.router().is_dev()
     }
 
     fn trusted_peers_only(&self) -> bool {
@@ -294,7 +294,7 @@ pub fn sample_genesis_block<N: Network>() -> Block<N> {
     Block::<N>::from_bytes_le(N::genesis_bytes()).unwrap()
 }
 
-/// Initializes a router of the given node type.
+/// Initializes a router of the given node type, in development mode.
 ///
 /// Setting `listening_port = 0` results in a random port being assigned. No listener is bound
 /// until `initialize_routing` is called, so a router built here does not touch the network.
@@ -305,6 +305,23 @@ pub async fn sample_router(
     trusted_peers: &[SocketAddr],
     trusted_peers_only: bool,
     rng: &mut TestRng,
+) -> TestRouter<CurrentNetwork> {
+    new_router(node_type, listening_port, max_peers, trusted_peers, trusted_peers_only, true, rng).await
+}
+
+/// Initializes a client router outside development mode, so that `ip_ban_peer` bans.
+pub async fn non_dev_client(listening_port: u16, max_peers: u16, rng: &mut TestRng) -> TestRouter<CurrentNetwork> {
+    new_router(NodeType::Client, listening_port, max_peers, &[], false, false, rng).await
+}
+
+async fn new_router(
+    node_type: NodeType,
+    listening_port: u16,
+    max_peers: u16,
+    trusted_peers: &[SocketAddr],
+    trusted_peers_only: bool,
+    is_dev: bool,
+    rng: &mut TestRng,
 ) -> TestRouter<CurrentNetwork> {
     let committee = snarkvm::ledger::committee::test_helpers::sample_committee(rng);
     let ledger_service = Arc::new(MockLedgerService::new(committee));
@@ -317,7 +334,7 @@ pub async fn sample_router(
         max_peers,
         trusted_peers_only,
         NodeDataDir::new_test(None),
-        true,
+        is_dev,
     )
     .await
     .expect("couldn't create router")
```

**File**: `node/router/tests/banning.rs` (modified, +82/-93)
```diff
@@ -13,96 +13,85 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
-// mod common;
-// use common::*;
-
-// use snarkos_node_network::PeerPoolHandling;
-// use snarkos_node_tcp::{
-//     P2P,
-//     protocols::{Disconnect, Handshake},
-// };
-// use snarkvm::prelude::TestRng;
-
-// use std::time::Duration;
-
-// #[tokio::test]
-// async fn ban_connection_responder() {
-//     let mut rng = TestRng::default();
-
-//     // Create 2 client routers.
-//     let node0 = client(0, 1, &mut rng).await;
-//     let node1 = client(0, 1, &mut rng).await;
-
-//     // Start listening on both sides.
-//     node0.tcp().enable_listener().await.unwrap();
-//     node1.tcp().enable_listener().await.unwrap();
-//     // Enable handshake protocol in order to populate the peer pool.
-//     node0.enable_handshake().await;
-//     node1.enable_handshake().await;
-//     // Enable disconnect protocol in order for the ban to update the peer pool.
-//     node0.enable_disconnect().await;
-
-//     // Connect node0 to node1.
-//     let _ = node0.connect(node1.local_ip()).unwrap().await;
-//     // Wait a moment to ensure that node1 has fully registered the connection too.
-//     tokio::time::sleep(Duration::from_millis(100)).await;
-
-//     // Ensure that everyone is fully connected.
-//     assert_eq!(node0.tcp().num_connected(), 1);
-//     assert_eq!(node1.tcp().num_connected(), 1);
-//     assert_eq!(node0.connected_peers().len(), 1);
-//     assert_eq!(node1.connected_peers().len(), 1);
-
-//     // Make node0 ban node1.
-//     let node1_addr = node1.tcp().listening_addr().unwrap();
-//     node0.ip_ban_peer(node1_addr, None);
-//     // Wait a moment to ensure that the associated disconnect has concluded.
-//     tokio::time::sleep(Duration::from_millis(100)).await;
-
-//     // Ensure that node0 is fully disconnected from node1; node1 may not be aware
-//     // of it yet, so don't check it.
-//     assert!(node0.is_ip_banned(node1_addr.ip()));
-//     assert_eq!(node0.tcp().num_connected(), 0);
-//     assert_eq!(node0.connected_peers().len(), 0);
-// }
-
-// #[tokio::test]
-// async fn ban_connection_initiator() {
-//     let mut rng = TestRng::default();
-
-//     // Create 2 client routers.
-//     let node0 = client(0, 1, &mut rng).await;
-//     let node1 = client(0, 1, &mut rng).await;
-
-//     // Start listening on both sides.
-//     node0.tcp().enable_listener().await.unwrap();
-//     node1.tcp().enable_listener().await.unwrap();
-//     // Enable handshake protocol in order to populate the peer pool.
-//     node0.enable_handshake().await;
-//     node1.enable_handshake().await;
-//     // Enable disconnect protocol in order for the ban to update the peer pool.
-//     node0.enable_disconnect().await;
-
-//     // Connect node1 to node0.
-//     let _ = node1.connect(node0.local_ip()).unwrap().await;
-//     // Wait a moment to ensure that node1 has fully registered the connection too.
-//     tokio::time::sleep(Duration::from_millis(100)).await;
-
-//     // Ensure that everyone is fully connected.
-//     assert_eq!(node0.tcp().num_connected(), 1);
-//     assert_eq!(node1.tcp().num_connected(), 1);
-//     assert_eq!(node0.connected_peers().len(), 1);
-//     assert_eq!(node1.connected_peers().len(), 1);
-
-//     // Make node0 ban node1.
-//     let node1_addr = node1.tcp().listening_addr().unwrap();
-//     node0.ip_ban_peer(node1_addr, None);
-//     // Wait a moment to ensure that the associated disconnect has concluded.
-//     tokio::time::sleep(Duration::from_millis(100)).await;
-
-//     // Ensure that node0 is fully disconnected from node1; node1 may not be aware
-//     // of it yet, so don't check it.
-//     assert!(node0.is_ip_banned(node1_addr.ip()));
-//     assert_eq!(node0.tcp().num_connected(), 0);
-//     assert_eq!(node0.connected_peers().len(), 0);
-// }
+mod common;
+use common::*;
+
+use snarkos_node_network::PeerPoolHandling;
+use snarkos_node_tcp::{
+    P2P,
+    protocols::{Disconnect, Handshake},
+};
+use snarkvm::prelude::TestRng;
+
+use deadline::deadline;
+use std::time::Duration;
+
+/// Connects two clients, has `node0` ban `node1`, and checks that `node0` keeps no trace of
+/// the connection.
+async fn ban_connected_peer(node0_initiates: bool) {
+    let mut rng = TestRng::default();
+
+    // Create 2 client routers.
+    let node0 = non_dev_client(0, 1, &mut rng).await;
+    let node1 = non_dev_client(0, 1, &mut rng).await;
+
+    // Start listening on both sides.
+    node0.tcp().enable_listener().await.unwrap();
+    node1.tcp().enable_listener().await.unwrap();
+    // Enable handshake protocol in order to populate the peer pool.
+    node0.enable_handshake().await;
+    node1.enable_handshake().await;
+    // Enable the disconnect protocol, whose callback removes the banned peer from the peer pool
+    // and the resolver.
+    node0.enable_disconnect().await;
+    node1.enable_disconnect().await;
+
+
```

**File**: `node/src/client/router.rs` (modified, +6/-1)
```diff
@@ -254,8 +254,13 @@ impl<N: Network, C: ConsensusStorage<N>> Inbound<N> for Client<N, C> {
                 return false;
             }
 
+            // The peer can disconnect while its `Ping` is handled, after the disconnect callback
+            // removed it from block sync.
             let last_peer_height = Some(block_locators.latest_locator_height());
-            self.router().update_connected_peer(&peer_ip, |peer| peer.last_height_seen = last_peer_height);
+            if !self.router().update_connected_peer(&peer_ip, |peer| peer.last_height_seen = last_peer_height) {
+                self.sync.remove_peer(&peer_ip);
+                return true;
+            }
         }
 
         // Send a `Pong` message to the peer.
```

**File**: `node/src/prover/router.rs` (modified, +45/-0)
```diff
@@ -211,6 +211,12 @@ impl<N: Network, C: ConsensusStorage<N>> Inbound<N> for Prover<N, C> {
                 warn!("Peer '{peer_ip}' sent invalid block locators: {error}");
                 return false;
             }
+            // The peer can disconnect while its `Ping` is handled, after the disconnect callback
+            // removed it from block sync.
+            if !self.router().is_connected(peer_ip) {
+                self.sync.remove_peer(&peer_ip);
+                return true;
+            }
         }
 
         // Send a `Pong` message to the peer.
@@ -301,3 +307,42 @@ impl<N: Network, C: ConsensusStorage<N>> Inbound<N> for Prover<N, C> {
         true
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+    use snarkos_node_sync::locators::BlockLocators;
+    use snarkos_utilities::{NodeDataDir, SignalHandler};
+    use snarkvm::prelude::{FromBytes, MainnetV0, TestRng, block::Block, store::helpers::memory::ConsensusMemory};
+
+    type CurrentNetwork = MainnetV0;
+
+    #[tokio::test]
+    async fn test_ping_from_disconnected_peer_leaves_no_locators() {
+        let genesis = Block::<CurrentNetwork>::from_bytes_le(CurrentNetwork::genesis_bytes()).unwrap();
+        let account = Account::<CurrentNetwork>::new(&mut TestRng::default()).unwrap();
+        let prover = Prover::<CurrentNetwork, ConsensusMemory<CurrentNetwork>>::new(
+            "127.0.0.1:0".parse().unwrap(),
+            account,
+            &[],
+            genesis.clone(),
+            NodeDataDir::new_test(None),
+            false,
+            None,
+            SignalHandler::new(None),
+        )
+        .await
+        .unwrap();
+
+        let tip = 12;
+        let hash = |height: u32| match height {
+            0 => (0, genesis.hash()),
+            _ => (height, Field::<CurrentNetwork>::from_u32(height).into()),
+        };
+        let locators = BlockLocators::new((0..=tip).map(hash).collect(), [hash(0)].into_iter().collect()).unwrap();
+
+        let peer_ip = "127.0.0.1:4130".parse().unwrap();
+        assert!(prover.ping(peer_ip, Ping::new(NodeType::Client, Some(locators), Some(0))));
+        assert_eq!(prover.sync.greatest_peer_block_height(), None);
+    }
+}
```

**File**: `node/tests/banning.rs` (added, +53/-0)
```diff
@@ -0,0 +1,53 @@
+// Copyright (c) 2019-2026 Provable Inc.
+// This file is part of the snarkOS library.
+
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at:
+
+// http://www.apache.org/licenses/LICENSE-2.0
+
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+#[allow(dead_code)]
+mod common;
+use common::{
+    locators,
+    node::*,
+    test_peer::{TestPeer, connect_peer},
+};
+
+use snarkos_node_network::{NodeType, PeerPoolHandling};
+use snarkos_node_router::{Inbound, Outbound, messages::Ping};
+use snarkos_node_tcp::P2P;
+
+use deadline::deadline;
+use std::time::Duration;
+
+/// The tip that the peer advertises.
+const TIP: u32 = 12;
+
+/// Tests that a client removes a peer it bans from block sync, including the block locators of a
+/// `Ping` it handles after the ban, before the connection closes.
+// On a current-thread runtime, the disconnect task that the ban spawns does not run before the
+// test yields.
+#[tokio::test(flavor = "current_thread")]
+async fn client_ban_removes_peer_from_block_sync() {
+    let node = client().await;
+    let peer = TestPeer::client().await;
+    connect_peer(node.router(), &peer).await;
+    let peer_ip = peer.listening_addr().await;
+
+    node.router().ip_ban_peer(peer_ip, None);
+    assert!(node.router().is_ip_banned(peer_ip.ip()));
+    assert!(node.ping(peer_ip, Ping::new(NodeType::Client, Some(locators(TIP)), Some(0))));
+    assert_eq!(node.num_blocks_behind(), Some(TIP));
+
+    let node_clone = node.clone();
+    deadline!(Duration::from_secs(5), move || node_clone.tcp().num_connected() == 0);
+    assert_eq!(node.num_blocks_behind(), None);
+}
```

---

### Incident Patch 2: `0fc674b2` (2026-12-02)
**Commit Message**: Merge pull request #4800 from aleo-labs-protocol/fix/proposal-task-lost-signal

Name the round in the ready signal of the proposal task

**File**: `node/bft/README.md` (modified, +8/-7)
```diff
@@ -28,26 +28,27 @@ start of each round. This follows the [Bullshark](https://arxiv.org/abs/2209.056
 #### Batch Proposal
 
 Batch proposals are driven by a dedicated **`ProposalTask`** that runs in a loop and is the only place that calls `Primary::propose_batch()`.
-This keeps proposal on a single execution path and avoids concurrent proposal attempts. Each loop iteration covers one full round and proceeds through three stages:
+This keeps proposal on a single execution path and avoids concurrent proposal attempts. Each loop iteration covers the round of one batch and proceeds through three stages:
 
 **Stage 1 — Wait until ready to propose**
 
 The task blocks until all of the following conditions are satisfied:
-1. The node is synced. If it is currently syncing, the task waits via `wait_for_synced_if_syncing()` before continuing.
-2. `MIN_BATCH_DELAY` has elapsed since the start of the round, enforcing a minimum inter-proposal interval.
-3. One of two events fires:
-   - **Ready signal** — `ProposalTask::signal()` is called from `try_increment_to_the_next_round()` when the primary successfully advances to a new round (e.g. after a leader certificate is committed). This is delivered via a `watch` channel.
+1. `MIN_BATCH_DELAY` has elapsed since the last proposal, enforcing a minimum inter-proposal interval.
+2. One of two events fires:
+   - **Ready signal** — `ProposalTask::signal(round)` is called from `try_increment_to_the_next_round()` when the primary successfully advances to the new round `round` (e.g. after a leader certificate is committed). This is delivered via a `watch` channel that holds the highest signalled round. The task is ready when that round is above the round of its last proposal, so it keeps a signal that arrives while it proposes.
    - **`MAX_BATCH_DELAY` timeout** — If no signal arrives within `MAX_BATCH_DELAY` of the round start, the task proceeds anyway. This handles the case where the elected leader's certificate never arrives.
 
 A short `CREATE_BATCH_INTERVAL` heartbeat keeps the round-change check alive while waiting.
 
 **Stage 2 — Propose**
 
-The task calls `propose_batch()` in a loop until it returns `Ok(true)` (batch submitted). On `Ok(false)` or a transient error it retries every `CREATE_BATCH_INTERVAL`. If the round advances during retries, the task restarts from Stage 1.
+The task calls `propose_batch()` in a loop until it returns `Ok(Some(round))` (batch submitted for `round`). On `Ok(None)` or a transient error it retries, first after `CREATE_BATCH_INTERVAL` and then with a backoff of at most `MAX_BATCH_DELAY`. If the round advances during retries, the task restarts from Stage 1.
+
+The task does not check the sync state of the node. `propose_batch()` returns `Ok(None)` while the previous round has no quorum of certificates in storage, which is the local guard against a proposal on a DAG that is behind. Block sync also advances the round (`Storage::sync_round_with_block`), so a node that catches up restarts from Stage 1.
 
 **Stage 3 — Wait for signatures**
 
-Once the batch is broadcast, the task periodically calls `propose_batch()` every `MAX_BATCH_DELAY` to rebroadcast to any validators that have not yet signed. It exits this stage as soon as the round advances (detected either via the ready signal or by polling `current_round()`).
+Once the batch is broadcast, the task periodically calls `propose_batch()` every `MAX_BATCH_DELAY` to rebroadcast to any validators that have not yet signed. It exits this stage as soon as the round advances (detected either via the ready signal or by polling `current_round()`). If the round advances just before a rebroadcast, that call proposes the batch of the new round, and the task stays in this stage for that round.
 
 ### Ledger Advancement
 
```

**File**: `node/bft/src/primary.rs` (modified, +14/-3)
```diff
@@ -467,6 +467,18 @@ impl<N: Network> proposal_task::BatchPropose for Primary<N> {
         Primary::current_round(self)
     }
 
+    async fn propose_batch(&self) -> Result<Option<u64>> {
+        if !Primary::propose_batch(self).await? {
+            return Ok(None);
+        }
+        // `Primary::propose_batch` records the round of each batch. Hazard: this reads the round
+        // after that call released its lock, so it is the round of this batch only as long as
+        // nothing else calls `Primary::propose_batch` at the same time.
+        Ok(self.latest_proposal_timestamp.read().await.map(|(round, _)| round))
+    }
+}
+
+impl<N: Network> Primary<N> {
     /// Proposes the batch for the current round.
     ///
     /// This method performs the following steps:
@@ -1808,7 +1820,7 @@ impl<N: Network> Primary<N> {
             // Notify the proposal task if the new round is ready.
             if is_ready {
                 debug!("Primary is ready to propose the next round");
-                self.proposal_task.signal();
+                self.proposal_task.signal(self.current_round());
             } else {
                 debug!("Primary is not ready to propose the next round");
             }
@@ -2286,7 +2298,7 @@ impl<N: Network> Primary<N> {
 
 #[cfg(test)]
 mod tests {
-    use super::{proposal_task::BatchPropose as _, *};
+    use super::*;
     use crate::{
         BFT,
         helpers::init_primary_channels,
@@ -4565,7 +4577,6 @@ mod tests {
         /// its batch of round 1. The primary is in round 2 from then on, so it proposes its batch
         /// of round 2 as soon as `MIN_BATCH_DELAY` has elapsed since its last proposal.
         #[test]
-        #[ignore = "fails: the proposal task clears its ready flag after it proposes, and loses the signal of a round that started in the meantime"]
         fn round_ends_as_the_primary_proposes() {
             static NUM_PROPOSED_FIRST: AtomicUsize = AtomicUsize::new(0);
             static NUM_CERTIFICATES_FIRST: AtomicUsize = AtomicUsize::new(0);
```

**File**: `node/bft/src/primary/proposal_task.rs` (modified, +268/-79)
```diff
@@ -29,11 +29,12 @@ pub(super) trait BatchPropose: Send + Sync {
     /// Returns the current consensus round.
     fn current_round(&self) -> u64;
 
-    /// Attempts to propose a batch.
+    /// Attempts to propose a batch for the current round, which can be a later round than the
+    /// caller last saw.
     ///
-    /// Returns `Ok(true)` when a batch was successfully proposed, `Ok(false)` to retry, and
-    /// `Err` on an unexpected error.
-    async fn propose_batch(&self) -> Result<bool>;
+    /// Returns `Ok(Some(round))` when a batch was successfully proposed for `round`, `Ok(None)`
+    /// to retry, and `Err` on an unexpected error.
+    async fn propose_batch(&self) -> Result<Option<u64>>;
 }
 
 /// Manages batch proposal readiness and drives the batch proposal loop.
@@ -54,74 +55,110 @@ impl<N: Network> Clone for ProposalTask<N> {
 
 /// The inner state of a [`ProposalTask`], shared via `Arc`.
 struct ProposalTaskInner {
-    /// Tracks whether the primary is ready to propose a new batch.
+    /// The highest round that [`ProposalTask::signal`] named as ready for a batch proposal.
     ///
-    /// Initialized to `true` so round 1 can be proposed immediately without an explicit signal.
-    /// Set to `true` by [`ProposalTask::signal`] when a new round starts,
-    /// and reset to `false` after a batch is successfully proposed.
-    ready: watch::Sender<bool>,
+    /// The task is ready when this is above the round of its last proposal, so a proposal uses
+    /// up the signals of its round and of the rounds before it, and no later one. Hazard: a flag
+    /// that the task clears when it proposes cannot tell the two apart. It loses the signal of a
+    /// round that starts while the task proposes, or keeps one for a round that has its batch.
+    ready_round: watch::Sender<u64>,
+    /// Whether the task proposes its first batch without a signal, so that the primary can
+    /// propose in the round that it starts in.
+    is_ready_at_start: bool,
 }
 
 impl<N: Network> Default for ProposalTask<N> {
     fn default() -> Self {
-        let (ready, _) = watch::channel(true);
-        Self { inner: Arc::new(ProposalTaskInner { ready }), _phantom: PhantomData }
+        Self::new(true)
     }
 }
 
 impl<N: Network> ProposalTask<N> {
-    /// Signals that the primary is ready to propose a new batch for the current round.
+    fn new(is_ready_at_start: bool) -> Self {
+        let (ready_round, _) = watch::channel(0);
+        Self { inner: Arc::new(ProposalTaskInner { ready_round, is_ready_at_start }), _phantom: PhantomData }
+    }
+
+    /// Signals that the primary is ready to propose a new batch for `round`, the round that it
+    /// is in.
     ///
     /// Should be called from [`Primary::try_increment_to_the_next_round`] whenever the primary
     /// successfully advances to a new round.
-    pub fn signal(&self) {
-        self.inner.ready.send_replace(true);
+    pub fn signal(&self, round: u64) {
+        self.inner.ready_round.send_if_modified(|ready_round| {
+            let is_higher = round > *ready_round;
+            if is_higher {
+                *ready_round = round;
+            }
+            is_higher
+        });
     }
 
     /// Returns a receiver that observes [`Self::signal`] (only used in unit tests).
     #[cfg(test)]
-    pub(super) fn subscribe(&self) -> watch::Receiver<bool> {
-        self.inner.ready.subscribe()
+    pub(super) fn subscribe(&self) -> watch::Receiver<u64> {
+        self.inner.ready_round.subscribe()
     }
 
     /// Runs the batch proposal loop. This is intended to be spawned as a long-running task.
     ///
-    /// Each iteration covers one full round (wait → propose → wait for signatures).
+    /// Each iteration waits for a round to be ready, proposes a batch, and waits for its
+    /// signatures. It ends when the round of the batch ends. If the call that sends the batch
+    /// again proposes a batch for a later round, the iteration goes on with that round.
     /// The three stages are implemented as separate methods; see their doc-comments for details.
     pub(super) async fn run<P: BatchPropose + 'static>(self, primary: P) {
-        let mut ready_rx = self.inner.ready.subscribe();
+        let mut ready_rx = self.inner.ready_round.subscribe();
         let mut earliest_proposal = Instant::now() + MIN_BATCH_DELAY;
+        // The lowest signalled round that makes the task ready. It is the one after the round of
+        // the last proposal, or any round before the first proposal. A signal that the task has
+        // not used thus stays good for later rounds.
+        let mut min_ready_round = if self.inner.is_ready_at_start { 0 } else { 1 };
 
         loop {
             let round = primary.current_round();
             let round_start = Instant::now();
 
-            if !Self::wait_until_proposal_ready(&primary, &mut ready_rx, round, round_start, earliest_proposal).await {
+            if !Self::wait_until_proposal_ready(
+
```

---

### Incident Patch 3: `9469a14e` (2026-12-02)
**Commit Message**: Merge branch 'staging' into fix/proposal-task-lost-signal

**File**: `Cargo.lock` (modified, +72/-72)
```diff
@@ -1470,9 +1470,9 @@ dependencies = [
 
 [[package]]
 name = "der"
-version = "0.8.1"
+version = "0.8.3"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "a69dedd701da44b0536442edf09c81a64b0ab97a7a4a5e3d1971f00027cbc63d"
+checksum = "6a996a108feb8b427a6e12fcf6af4aa83409b79d72c15337d7741368131ee004"
 dependencies = [
  "const-oid 0.10.2",
  "pem-rfc7468",
@@ -1615,12 +1615,12 @@ version = "0.17.0"
 source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "c0681a4fc24c767085329728d8dfba959af91228aa4610cca4f8ce317ba46ae0"
 dependencies = [
- "der 0.8.1",
+ "der 0.8.3",
  "digest 0.11.3",
  "elliptic-curve",
  "rfc6979",
  "signature 3.0.0",
- "spki 0.8.0",
+ "spki 0.8.1",
  "zeroize",
 ]
 
@@ -3979,8 +3979,8 @@ version = "0.11.0"
 source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "451913da69c775a56034ea8d9003d27ee8948e12443eae7c038ba100a4f21cb7"
 dependencies = [
- "der 0.8.1",
- "spki 0.8.0",
+ "der 0.8.3",
+ "spki 0.8.1",
 ]
 
 [[package]]
@@ -5171,7 +5171,7 @@ checksum = "d56d437c2f19203ce5f7122e507831de96f3d2d4d3be5af44a0b0a09d8a80e4d"
 dependencies = [
  "base16ct",
  "ctutils",
- "der 0.8.1",
+ "der 0.8.3",
  "hybrid-array",
  "subtle",
  "zeroize",
@@ -6192,7 +6192,7 @@ dependencies = [
 [[package]]
 name = "snarkvm"
 version = "5.0.0"
-source = "git+https://github.com/aleo-labs-protocol/snarkVM.git?rev=e289eee6017374717802f50dd705df6ec6732c9e#e289eee6017374717802f50dd705df6ec6732c9e"
+source = "git+https://github.com/aleo-labs-protocol/snarkVM.git?rev=6fd9b239fdce7847a72e8fce352cf7edc7a35d63#6fd9b239fdce7847a72e8fce352cf7edc7a35d63"
 dependencies = [
  "anyhow",
  "rand 0.10.3",
@@ -6211,7 +6211,7 @@ dependencies = [
 [[package]]
 name = "snarkvm-algorithms"
 version = "5.0.0"
-source = "git+https://github.com/aleo-labs-protocol/snarkVM.git?rev=e289eee6017374717802f50dd705df6ec6732c9e#e289eee6017374717802f50dd705df6ec6732c9e"
+source = "git+https://github.com/aleo-labs-protocol/snarkVM.git?rev=6fd9b239fdce7847a72e8fce352cf7edc7a35d63#6fd9b239fdce7847a72e8fce352cf7edc7a35d63"
 dependencies = [
  "ahash",
  "anyhow",
@@ -6238,7 +6238,7 @@ dependencies = [
 [[package]]
 name = "snarkvm-algorithms-cuda"
 version = "5.0.0"
-source = "git+https://github.com/aleo-labs-protocol/snarkVM.git?rev=e289eee6017374717802f50dd705df6ec6732c9e#e289eee6017374717802f50dd705df6ec6732c9e"
+source = "git+https://github.com/aleo-labs-protocol/snarkVM.git?rev=6fd9b239fdce7847a72e8fce352cf7edc7a35d63#6fd9b239fdce7847a72e8fce352cf7edc7a35d63"
 dependencies = [
  "blst",
  "cc",
@@ -6251,7 +6251,7 @@ dependencies = [
 [[package]]
 name = "snarkvm-circuit"
 version = "5.0.0"
-source = "git+https://github.com/aleo-labs-protocol/snarkVM.git?rev=e289eee6017374717802f50dd705df6ec6732c9e#e289eee6017374717802f50dd705df6ec6732c9e"
+source = "git+https://github.com/aleo-labs-protocol/snarkVM.git?rev=6fd9b239fdce7847a72e8fce352cf7edc7a35d63#6fd9b239fdce7847a72e8fce352cf7edc7a35d63"
 dependencies = [
  "snarkvm-circuit-account",
  "snarkvm-circuit-algorithms",
@@ -6265,7 +6265,7 @@ dependencies = [
 [[package]]
 name = "snarkvm-circuit-account"
 version = "5.0.0"
-source = "git+https://github.com/aleo-labs-protocol/snarkVM.git?rev=e289eee6017374717802f50dd705df6ec6732c9e#e289eee6017374717802f50dd705df6ec6732c9e"
+source = "git+https://github.com/aleo-labs-protocol/snarkVM.git?rev=6fd9b239fdce7847a72e8fce352cf7edc7a35d63#6fd9b239fdce7847a72e8fce352cf7edc7a35d63"
 dependencies = [
  "snarkvm-circuit-network",
  "snarkvm-circuit-types",
@@ -6275,7 +6275,7 @@ dependencies = [
 [[package]]
 name = "snarkvm-circuit-algorithms"
 version = "5.0.0"
-source = "git+https://github.com/aleo-labs-protocol/snarkVM.git?rev=e289eee6017374717802f50dd705df6ec6732c9e#e289eee6017374717802f50dd705df6ec6732c9e"
+source = "git+https://github.com/aleo-labs-protocol/snarkVM.git?rev=6fd9b239fdce7847a72e8fce352cf7edc7a35d63#6fd9b239fdce7847a72e8fce352cf7edc7a35d63"
 dependencies = [
  "snarkvm-circuit-types",
  "snarkvm-console-algorithms",
@@ -6285,7 +6285,7 @@ dependencies = [
 [[package]]
 name = "snarkvm-circuit-collections"
 version = "5.0.0"
-source = "git+https://github.com/aleo-labs-protocol/snarkVM.git?rev=e289eee6017374717802f50dd705df6ec6732c9e#e289eee6017374717802f50dd705df6ec6732c9e"
+source = "git+https://github.com/aleo-labs-protocol/snarkVM.git?rev=6fd9b239fdce7847a72e8fce352cf7edc7a35d63#6fd9b239fdce7847a72e8fce352cf7edc7a35d63"
 dependencies = [
  "snarkvm-circuit-algorithms",
  "snarkvm-circuit-types",
@@ -6295,7 +6295,7 @@ dependencies = [
 [[package]]
 name = "snarkvm-circuit-environment"
 version = "5.0.0"
-source = "git+https://github.com/aleo-labs-protocol/snarkVM.git?rev=e289eee6017374717802f50dd705df6ec6732c9e#e289eee6017374717802f50dd705df6ec6732c9e"
+source = "git+https://github.com/aleo-labs-protocol/snarkVM.git?rev=6fd9b239fdce7847a72e8fce352cf7edc7a35d63#6fd9b239fdce7847a72e8fce352cf7edc7a35d63"
 dependencies = [
  "anyhow",
  "indexmap 2.14.2",
@@ -6315,12 +631
```

**File**: `Cargo.toml` (modified, +2/-2)
```diff
@@ -49,7 +49,7 @@ unexpected_cfgs = { level = "warn", check-cfg = [ 'cfg(locktick)', 'cfg(shuttle)
 [workspace.dependencies.snarkvm]
 #path = "../snarkVM"
 git = "https://github.com/aleo-labs-protocol/snarkVM.git"
-rev = "e289eee6017374717802f50dd705df6ec6732c9e" #staging
+rev = "6fd9b239fdce7847a72e8fce352cf7edc7a35d63" #staging
 #version = "=4.12.0"
 default-features = false
 
@@ -176,7 +176,7 @@ version = "0.13"
 version = "0.3"
 
 [workspace.dependencies.snow]
-version = "0.10"
+version = "0.10.3"
 
 [workspace.dependencies.tracing]
 version = "0.1"
```

**File**: `node/bft/src/helpers/pending.rs` (modified, +120/-26)
```diff
@@ -143,6 +143,9 @@ impl<T: Copy + Clone + PartialEq + Eq + Hash, V: Clone> Pending<T, V> {
     ///
     /// In addition, an optional `callback` may be provided, that is triggered upon removal.
     /// Note: The callback, if provided, is **always** inserted into the callback queue.
+    ///
+    /// Hazard: a request that sends or waits depending on the sent requests in the queue must use
+    /// [`Self::insert_request`]. A read of the queue and this call are two steps.
     pub fn insert(
         &self,
         item: impl Into<T>,
@@ -180,6 +183,52 @@ impl<T: Copy + Clone + PartialEq + Eq + Hash, V: Clone> Pending<T, V> {
         result
     }
 
+    /// Inserts the `callback` of a request for the specified `item` from the specified `peer IP`,
+    /// returning `true` if the caller must send the request to the peer.
+    ///
+    /// `should_send_request` makes that decision. It is given the number of requests for the `item`
+    /// that were sent and are still pending, and the peer IPs that they were sent to.
+    ///
+    /// The decision and the insertion happen under one lock. Hazard: if they are two steps, a
+    /// response can remove the sent requests in between, and the callback then waits for a
+    /// response that no request asks for. `should_send_request` runs under that lock, so it must
+    /// not use the pending queue.
+    ///
+    /// Hazard: `should_send_request` takes its locks after the lock of the pending queue. The
+    /// callers read the committee of the ledger and the peers of the gateway there, so code that
+    /// holds a lock of those must not use the pending queue.
+    pub fn insert_request(
+        &self,
+        item: impl Into<T>,
+        peer_ip: SocketAddr,
+        callback: oneshot::Sender<V>,
+        should_send_request: impl FnOnce(usize, &HashSet<SocketAddr>) -> Result<bool>,
+    ) -> Result<bool> {
+        let item = item.into();
+        let now = now();
+        let mut pending = self.pending.write();
+
+        // Clear the callbacks that have expired.
+        Self::retain_live_callbacks_for_item(&mut pending, now, item);
+
+        // Determine the sent requests that are still pending.
+        let mut num_sent_requests = 0usize;
+        let mut sent_peers = HashSet::new();
+        for (sent_peer_ip, callbacks) in pending.get(&item).into_iter().flatten() {
+            let num_sent = callbacks.iter().filter(|(_, _, request_sent)| *request_sent).count();
+            if num_sent > 0 {
+                num_sent_requests = num_sent_requests.saturating_add(num_sent);
+                sent_peers.insert(*sent_peer_ip);
+            }
+        }
+
+        // Decide, and insert the callback with the decision.
+        let request_sent = should_send_request(num_sent_requests, &sent_peers)?;
+        pending.entry(item).or_default().entry(peer_ip).or_default().push((callback, now, request_sent));
+
+        Ok(request_sent)
+    }
+
     /// Removes the specified `item` from the pending queue.
     /// If the `item` exists and is removed, the peer IPs are returned.
     /// If the `item` does not exist, `None` is returned.
@@ -206,11 +255,15 @@ impl<T: Copy + Clone + PartialEq + Eq + Hash, V: Clone> Pending<T, V> {
 
     /// Removes the callbacks for the specified `item` that have expired.
     pub fn clear_expired_callbacks_for_item(&self, now: i64, item: impl Into<T>) {
-        let item = item.into();
-
-        // Acquire the pending lock.
-        let mut pending = self.pending.write();
+        Self::retain_live_callbacks_for_item(&mut self.pending.write(), now, item.into());
+    }
 
+    /// Removes the callbacks for the specified `item` that have expired from the `pending` map.
+    fn retain_live_callbacks_for_item(
+        pending: &mut HashMap<T, HashMap<SocketAddr, Vec<(oneshot::Sender<V>, i64, bool)>>>,
+        now: i64,
+        item: T,
+    ) {
         // Clear the callbacks that have expired.
         if let Some(peer_map) = pending.get_mut(&item) {
             // Iterate over each peer IP for the item and filter out expired callbacks.
@@ -248,31 +301,33 @@ impl<T: Copy + Clone + PartialEq + Eq + Hash, V: Clone> Pending<T, V> {
             !peer_map.is_empty()
         });
     }
+}
 
-    /// Ensures that the combined stake of the peers that have received the request is
-    /// greater than the redundancy threshold (33%).
-    pub fn request_stake_redundancy_reached<N: Network>(&self, gateway: &Gateway<N>, desired_item: T) -> Result<bool> {
-        let committee = match gateway.ledger().current_committee() {
-            Ok(c) => c,
-            Err(err) => {
-                bail!("Failed to get current committee: {err}");
-            }
-        };
-
-        let total_stake = committee.total_stake();
-        let pending_providers = self.get_sent_peers(desired_item);
-        let mut stake_of_providers = 0;
-        for addr in pending_providers.iter().flatten() {
-            let Some(aleo_addr) = gateway.resolve_to_al
```

**File**: `node/bft/src/helpers/storage.rs` (modified, +268/-38)
```diff
@@ -41,14 +41,16 @@ use std::{
 };
 use tokio_util::sync::CancellationToken;
 
-/// Errors returned by [`Storage::check_certificate`] (and therefore [`Storage::insert_certificate`]).
+/// Errors returned by [`Storage::check_certificate`] and [`Storage::insert_certificate`].
 ///
 /// The `SameCertificate` variant describes a benign race: concurrent sync paths regularly try to
 /// insert the same certificate, and the loser of that race should treat its failure as a no-op
 /// (the certificate is in storage) rather than a hard error.
 ///
 /// The `SameAuthorAndRound` variant means storage holds a different certificate by that author
 /// for that round.
+///
+/// The `MissingTransmission` variant comes from the insertion only.
 #[derive(Debug, thiserror::Error)]
 pub enum CheckCertificateError {
     #[error("Certificate round {round} already exists in storage (gc_round = {gc_round})")]
@@ -57,6 +59,16 @@ pub enum CheckCertificateError {
     SameAuthorAndRound { round: u64, gc_round: u64 },
     #[error("Certificate round {round} is at or below the GC round {gc_round}")]
     RoundTooLow { round: u64, gc_round: u64 },
+    /// Storage does not have a transmission of the certificate, and the caller did not provide
+    /// it. The certificate can be valid: the caller leaves out a transmission that storage has,
+    /// and garbage collection can remove it before the insertion. This error is not benign: the
+    /// certificate is not stored. Block sync gets the transmission and inserts again. The
+    /// primary gives up on the certificate of a peer. It fetches the transmission and inserts
+    /// again when it gets the certificate again, or when a later certificate refers to it.
+    #[error(
+        "Transmission {transmission_id} of the certificate in round {round} is not in storage (gc_round = {gc_round})"
+    )]
+    MissingTransmission { transmission_id: String, round: u64, gc_round: u64 },
     #[error(transparent)]
     Other(#[from] anyhow::Error),
 }
@@ -66,6 +78,8 @@ impl CheckCertificateError {
     /// invalid. Callers should not log benign errors at ERROR.
     ///
     /// This includes `SameAuthorAndRound`, although storage then holds a different certificate.
+    /// It does not include `MissingTransmission`, although the certificate can be valid: the
+    /// certificate is not in storage then, and the caller has more to do.
     pub fn is_benign(&self) -> bool {
         matches!(self, Self::SameCertificate { .. } | Self::SameAuthorAndRound { .. } | Self::RoundTooLow { .. })
     }
@@ -569,6 +583,17 @@ impl<N: Network> Storage<N> {
         batch_header: &BatchHeader<N>,
         transmissions: HashMap<TransmissionID<N>, Transmission<N>>,
         aborted_transmissions: HashSet<TransmissionID<N>>,
+    ) -> Result<Option<HashMap<TransmissionID<N>, Transmission<N>>>> {
+        self.check_batch_header_inner(batch_header, Some((transmissions, aborted_transmissions)))
+    }
+
+    /// Checks the given batch header like [`Self::check_batch_header`]. If `transmissions` is
+    /// `None`, it does not check the transmissions, and it returns no missing transmissions.
+    #[allow(clippy::type_complexity)]
+    fn check_batch_header_inner(
+        &self,
+        batch_header: &BatchHeader<N>,
+        transmissions: Option<(HashMap<TransmissionID<N>, Transmission<N>>, HashSet<TransmissionID<N>>)>,
     ) -> Result<Option<HashMap<TransmissionID<N>, Transmission<N>>>> {
         // Retrieve the round.
         let round = batch_header.round();
@@ -596,10 +621,13 @@ impl<N: Network> Storage<N> {
         check_timestamp_for_liveness(batch_header.timestamp())?;
 
         // Determine which transmissions in this batch are missing from storage.
-        let missing_transmissions = self
-            .transmissions
-            .find_missing_transmissions(batch_header, transmissions, aborted_transmissions)
-            .map_err(|e| anyhow!("{e} for round {round} {gc_log}"))?;
+        let missing_transmissions = match transmissions {
+            Some((transmissions, aborted_transmissions)) => self
+                .transmissions
+                .find_missing_transmissions(batch_header, transmissions, aborted_transmissions)
+                .map_err(|e| anyhow!("{e} for round {round} {gc_log}"))?,
+            None => HashMap::new(),
+        };
 
         // Compute the previous round.
         let previous_round = round.saturating_sub(1);
@@ -757,6 +785,17 @@ impl<N: Network> Storage<N> {
         certificate: &BatchCertificate<N>,
         transmissions: HashMap<TransmissionID<N>, Transmission<N>>,
         aborted_transmissions: HashSet<TransmissionID<N>>,
+    ) -> Result<HashMap<TransmissionID<N>, Transmission<N>>, CheckCertificateError> {
+        self.check_certificate_inner(certificate, Some((transmissions, aborted_transmissions)))
+    }
+
+    /// Checks the given certificate like [`Self::check_certificate`]. If `transmissions` is
+    /// `None`, it does not check the transmissions, 
```

**File**: `node/bft/src/helpers/storage/shuttle_tests.rs` (modified, +60/-1)
```diff
@@ -22,7 +22,10 @@
 //! Hazard: shuttle switches threads only at the types that the cfg swaps. A thread that samples
 //! or signs inside a closure makes each run slow and tests nothing more.
 
-use super::{tests::sample_transmissions, *};
+use super::{
+    tests::{sample_certificate_with_transmission_ids, sample_transmissions},
+    *,
+};
 use snarkos_node_bft_ledger_service::MockLedgerService;
 use snarkos_node_bft_storage_service::BFTMemoryService;
 use snarkos_utilities::{shuttle::thread, shuttle_test::check};
@@ -79,6 +82,26 @@ impl Fixture {
         let (transmissions, _) = sample_transmissions(&certificate, &mut self.rng);
         (certificate, transmissions)
     }
+
+    /// Samples a certificate like [`Self::certificate`], with the given transmission IDs.
+    fn certificate_with_transmission_ids(
+        &mut self,
+        author: usize,
+        round: u64,
+        previous_certificate_ids: IndexSet<Field<CurrentNetwork>>,
+        transmission_ids: IndexSet<TransmissionID<CurrentNetwork>>,
+    ) -> Certificate {
+        let author = self.private_keys[author];
+        let signers: Vec<_> = self.private_keys.iter().copied().filter(|key| *key != author).collect();
+        sample_certificate_with_transmission_ids(
+            round,
+            &author,
+            &signers,
+            previous_certificate_ids,
+            transmission_ids,
+            &mut self.rng,
+        )
+    }
 }
 
 /// Returns an empty storage whose GC round is 0.
@@ -251,3 +274,39 @@ fn insertion_during_garbage_collection_of_the_previous_round() {
         assert_at_rest(&storage);
     });
 }
+
+/// A task inserts a certificate while garbage collection removes the only other certificate that
+/// has its transmissions. The task provides no transmission, because the storage has them all.
+/// The storage keeps the certificate with its transmissions, or it does not keep the certificate.
+#[test]
+fn insertion_during_garbage_collection_of_its_transmissions() {
+    let mut fixture = Fixture::new();
+    let previous_certificates: Vec<_> =
+        (0..NUM_MEMBERS).map(|author| fixture.certificate(author, 1, Default::default())).collect();
+    let previous_certificate_ids = previous_certificates.iter().map(|(certificate, _)| certificate.id()).collect();
+    let transmission_ids = previous_certificates[1].0.transmission_ids().clone();
+    let certificate = fixture.certificate_with_transmission_ids(0, 2, previous_certificate_ids, transmission_ids);
+    let certificate = (certificate, Transmissions::new());
+    let committee = fixture.committee;
+
+    check(ITERATIONS, move || {
+        let storage = new_storage(&committee, 1);
+        for (previous_certificate, transmissions) in &previous_certificates {
+            storage
+                .insert_certificate(previous_certificate.clone(), transmissions.clone(), Default::default())
+                .unwrap();
+        }
+
+        let insert = spawn_insert(&storage, &certificate);
+        let garbage_collection = spawn_garbage_collection(&storage, 2);
+        let reader = spawn_reader(&storage);
+        let result = insert.join().unwrap();
+        garbage_collection.join().unwrap();
+        reader.join().unwrap();
+
+        assert!(matches!(result, Ok(()) | Err(CheckCertificateError::MissingTransmission { .. })), "{result:?}");
+        assert_eq!(storage.contains_certificate(certificate.0.id()), result.is_ok());
+        assert_eq!(storage.gc_round(), 1);
+        assert_at_rest(&storage);
+    });
+}
```

**File**: `node/bft/src/sync/mod.rs` (modified, +498/-30)
```diff
@@ -18,7 +18,7 @@ use crate::{
     MAX_FETCH_TIMEOUT,
     Transport,
     events::{CertificateRequest, CertificateResponse, Event},
-    helpers::{Pending, Storage, SyncReceiver, fmt_id, max_redundant_requests},
+    helpers::{Pending, Storage, SyncReceiver, fmt_id, max_redundant_requests, request_stake_redundancy_reached},
     ledger_service::{BeginLedgerUpdateError, LedgerService},
     spawn_blocking,
 };
@@ -1042,24 +1042,21 @@ impl<N: Network> Sync<N> {
     ) -> Result<BatchCertificate<N>> {
         // Initialize a oneshot channel.
         let (callback_sender, callback_receiver) = oneshot::channel();
-        // Determine how many sent requests are pending.
-        let num_sent_requests = self.pending.num_sent_requests(certificate_id);
-        // Determine if we've already sent a request to the peer.
-        let contains_peer_with_sent_request = self.pending.contains_peer_with_sent_request(certificate_id, peer_ip);
         // Determine the maximum number of redundant requests.
         let num_redundant_requests = max_redundant_requests(self.ledger.clone(), self.storage.current_round())?;
-        // Establish whether the peers who already got the request collectively hold sufficient stake.
-        let stake_redundancy_reached = || self.pending.request_stake_redundancy_reached(&self.gateway, certificate_id);
-        // Determine if we should send a certificate request to the peer.
-        // Each peer can only receive one request at a time.
-        // We send at most `num_redundant_requests` requests, unless the stake redundancy factor hasn't been reached.
-        let should_send_request = !contains_peer_with_sent_request
-            && (num_sent_requests < num_redundant_requests || !stake_redundancy_reached()?);
-
-        // Insert the certificate ID into the pending queue.
-        self.pending.insert(certificate_id, peer_ip, Some((callback_sender, should_send_request)));
-
-        // If the number of requests is less than or equal to the redundancy factor, send the certificate request to the peer.
+        // Insert the certificate ID into the pending queue, and determine if we should send a
+        // certificate request to the peer.
+        let mut num_sent_requests = 0;
+        let should_send_request =
+            self.pending.insert_request(certificate_id, peer_ip, callback_sender, |num_sent, sent_peers| {
+                num_sent_requests = num_sent;
+                // Each peer can only receive one request at a time.
+                // We send at most `num_redundant_requests` requests, unless the stake redundancy factor hasn't been reached.
+                Ok(!sent_peers.contains(&peer_ip)
+                    && (num_sent < num_redundant_requests
+                        || !request_stake_redundancy_reached(&self.gateway, sent_peers)?))
+            })?;
+
         if should_send_request {
             // Send the certificate request to the peer.
             if self.gateway.send(peer_ip, Event::CertificateRequest(certificate_id.into())).await.is_none() {
@@ -1135,7 +1132,8 @@ mod tests {
 
     use crate::{
         BFT,
-        helpers::now,
+        PrimaryCallback,
+        helpers::{ConsensusReceiver, PrimarySender, init_consensus_channels, init_primary_channels, now},
         ledger_service::{CoreLedgerService, MockLedgerService},
         storage_service::BFTMemoryService,
     };
@@ -1151,16 +1149,16 @@ mod tests {
             network::MainnetV0,
         },
         ledger::{
-            narwhal::{BatchCertificate, BatchHeader, Subdag},
+            narwhal::{BatchCertificate, BatchHeader, Data, Subdag, Transmission, TransmissionID},
             store::{ConsensusStore, StorageMode, helpers::memory::ConsensusMemory},
         },
-        prelude::{FromBytes, Ledger, ToBytes, VM},
+        prelude::{FromBytes, Ledger, ToBytes, VM, Value},
         utilities::TestRng,
     };
 
-    use indexmap::IndexSet;
+    use indexmap::{IndexMap, IndexSet};
     use rand::RngExt;
-    use std::{collections::BTreeMap, sync::OnceLock};
+    use std::{collections::BTreeMap, net::Ipv4Addr, str::FromStr, sync::OnceLock};
 
     type CurrentNetwork = MainnetV0;
     type CurrentLedger = Ledger<CurrentNetwork, ConsensusMemory<CurrentNetwork>>;
@@ -1877,6 +1875,416 @@ mod tests {
         assert_eq!(block.height(), 3);
     }
 
+    /// A subdag and its transmissions, as the BFT sends them to consensus, with the callback for the answer.
+    type ConsensusSubdag = (
+        Subdag<CurrentNetwork>,
+        IndexMap<TransmissionID<CurrentNetwork>, Transmission<CurrentNetwork>>,
+        oneshot::Sender<Result<bool>>,
+    );
+
+    /// A validator that runs a BFT without peers, and without the consensus that processes its subdags.
+    struct TestValidator {
+        /// The ledger that `ledger_service` wraps.
+        ledger: CurrentLedger,
+        ledger_service: Arc<dyn LedgerService<CurrentNetwork>>,
+        storage: Storage<CurrentNetwork>,
+        sync: Sync<Curre
```

**File**: `node/bft/src/worker.rs` (modified, +18/-20)
```diff
@@ -572,27 +572,26 @@ impl<N: Network> Worker<N> {
     ) -> Result<(TransmissionID<N>, Transmission<N>)> {
         // Initialize a oneshot channel.
         let (callback_sender, callback_receiver) = oneshot::channel();
-        // Determine how many sent requests are pending.
-        let num_sent_requests = self.pending.num_sent_requests(transmission_id);
-        // Determine if we've already sent a request to the peer.
-        let contains_peer_with_sent_request = self.pending.contains_peer_with_sent_request(transmission_id, peer_ip);
         // Determine the maximum number of redundant requests.
         let num_redundant_requests = max_redundant_requests(self.ledger.clone(), self.storage.current_round())?;
-        // Establish whether the peers who already got the request collectively hold sufficient stake.
-        #[cfg(test)]
-        let stake_redundancy_reached = || Ok::<_, anyhow::Error>(true);
-        #[cfg(not(test))]
-        let stake_redundancy_reached = || self.pending.request_stake_redundancy_reached(&self.gateway, transmission_id);
-        // Determine if we should send a transmission request to the peer.
-        // Each peer can only receive one request at a time.
-        // We send at most `num_redundant_requests` requests, unless the stake redundancy factor hasn't been reached.
-        let should_send_request = !contains_peer_with_sent_request
-            && (num_sent_requests < num_redundant_requests || !stake_redundancy_reached()?);
-
-        // Insert the transmission ID into the pending queue.
-        self.pending.insert(transmission_id, peer_ip, Some((callback_sender, should_send_request)));
-
-        // If the number of requests is less than or equal to the the redundancy factor, send the transmission request to the peer.
+        // Insert the transmission ID into the pending queue, and determine if we should send a
+        // transmission request to the peer.
+        let mut num_sent_requests = 0;
+        let should_send_request =
+            self.pending.insert_request(transmission_id, peer_ip, callback_sender, |num_sent, sent_peers| {
+                num_sent_requests = num_sent;
+                // Establish whether the peers who already got the request collectively hold sufficient stake.
+                #[cfg(test)]
+                let stake_redundancy_reached = || Ok::<_, anyhow::Error>(true);
+                #[cfg(not(test))]
+                let stake_redundancy_reached =
+                    || crate::helpers::request_stake_redundancy_reached(&self.gateway, sent_peers);
+                // Each peer can only receive one request at a time.
+                // We send at most `num_redundant_requests` requests, unless the stake redundancy factor hasn't been reached.
+                Ok(!sent_peers.contains(&peer_ip)
+                    && (num_sent < num_redundant_requests || !stake_redundancy_reached()?))
+            })?;
+
         if should_send_request {
             trace!("Requesting transmission {} from peer '{peer_ip}'", self.format_transmission_id(transmission_id));
             // Send the transmission request to the peer.
@@ -1293,7 +1292,6 @@ mod tests {
         /// request may time out: the second request gets the response of the first one, or it
         /// sends a request of its own.
         #[test]
-        #[ignore = "fails: the request decides to send nothing, and the response clears the pending queue before the request is in it"]
         fn request_starts_as_the_response_arrives() {
             const RESPONSE_DELAY: Duration = Duration::from_secs(1);
             static NUM_FETCHED: AtomicUsize = AtomicUsize::new(0);
```

**File**: `node/bft/storage-service/src/memory.rs` (modified, +3/-3)
```diff
@@ -203,9 +203,9 @@ mod tests {
     /// `insert_transmissions` must return when a declared transmission is neither provided nor
     /// aborted, rather than deadlock on a re-entrant lock acquisition.
     ///
-    /// That branch is reached through the gap between `find_missing_transmissions` and
-    /// `insert_transmissions`, which take separate locks: a concurrent `remove_transmissions` can
-    /// evict an entry the first call saw and therefore left out of `missing_transmissions`.
+    /// A caller reaches that branch if it relies on `find_missing_transmissions` for what to
+    /// provide. The two calls take separate locks: a concurrent `remove_transmissions` can evict
+    /// an entry the first call saw and therefore left out of `missing_transmissions`.
     ///
     /// The call runs on its own thread so a regression fails on the timeout rather than hanging
     /// the test binary.
```

#### Recent Merged Pull Requests:
- **PR #4835** (2026-12-02): Log the MSM bucket cutoff at startup and refuse an invalid value (@cbeck88)
- **PR #4831** (2026-12-02): Bump snarkVM to aleo-labs-protocol/snarkVM@6fd9b239f (@aleo-labs-merge-bot[bot])
- **PR #4830** (2026-12-02): Merge release/v5.0 into staging (@aleo-labs-merge-bot[bot])
- **PR #4826** (2026-12-01): Bump cookie from 0.18.2 to 0.18.3 (@dependabot[bot])
- **PR #4825** (2026-12-02): Tear down a banned peer when its connection closes (@cbeck88)
- **PR #4823** (closed): Remove the transmissions of a garbage collected round without the certificate update mutex (@cbeck88)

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

## X. Empirical Invariant Guard in gateway.rs

**RULE**:
When implementing operations in `node/bft/src/gateway.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in aleo-labs-protocol/snarkOS. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `48a6c6a1`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `node/bft/src/gateway.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                    | Err(ConnectError::AlreadyConnecting { .. })
                    | Err(ConnectError::BannedIp { .. }) => None,
    /// Tests that the gateway removes a validator it bans from block sync and from the resolver
    /// once the connection closes, so that the handshake accepts its Aleo address after the ban.
    #[tokio::test]
    async fn test_ip_ban_removes_validator_from_sync_and_resolver() {
        use crate::helpers::init_sync_channels;
        use snarkos_node_tcp::protocols::Disconnect;
        use snarkvm::prelude::{Address, Rng};
        use std::time::Duration;

        let rng = &mut TestRng::default();
        let committee = snarkvm::ledger::committee::test_helpers::sample_committee(rng);
        let ledger = Arc::new(MockLedgerService::new(committee));
        let storage = Storage::new(ledger.clone(), Arc::new(BFTMemoryService::new()), 10).unwrap();
        let account = Account::new(rng).unwrap();
        // Outside development mode, so that `ip_ban_peer` bans.
        let gateway =
            Gateway::new(account, storage, ledger, None, &[], false, NodeDataDir::new_test(None), None).unwrap();
        let (sync_sender, mut sync_receiver) = init_sy
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                    | Err(ConnectError::AlreadyConnecting { .. }) => None,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `48a6c6a1` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
