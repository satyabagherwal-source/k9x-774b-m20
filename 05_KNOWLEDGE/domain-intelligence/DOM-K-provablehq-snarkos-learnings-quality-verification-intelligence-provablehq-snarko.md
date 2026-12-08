# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: provablehq-snarkos-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "provablehq-snarkos-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T22:32:53.751Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-provablehq-snarkos-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [provablehq-snarkos-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T22:32:53.751Z`  
> **Learning ID**: `LEARN-EVO-provablehq-snarkos-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from provablehq-snarkos-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/provablehq-snarkos-learnings.md`  
> **Source**: github ([https://github.com/ProvableHQ/snarkOS](https://github.com/ProvableHQ/snarkOS))  
> **Source Version**: `8d41a4ed`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T22:32:47.693Z  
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
> **Harvest Timestamp**: 2026-12-08T22:32:47.687Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `aleo-labs-protocol/snarkOS`
- **Description**: A Decentralized Operating System for ZK Applications
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4524 stars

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
use snarkos_node_bft_ledger_service::{
    LedgerService,
    check_deployment_not_frozen,
    deserialize_transaction_strict,
    is_deployment,
};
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

/// Where a transmission from a peer comes from. It decides which checks `Worker::insert_transmission_from_peer` applies.
#[derive(Copy, Clone, Debug, PartialEq, Eq)]
enum TransmissionSource {
    /// Fetched in response to a worker ping. The ready-queue capacity limit applies, and deployments
    /// are turned away while they are frozen.
    Ping,
    /// Fetched to materialize a peer's batch proposal before signing it. Every transmission is kept.
    PeerProposal,
}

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

    /// Removes and returns the transmission at the front of the re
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

/// Runs once the BFT worker has checked a queued transaction and added it to its ready queue.
pub type OnVerified = Box<dyn FnOnce() + Send + Sync>;

/// A queued transaction, and the callback to run once the BFT worker verifies it.
/// Evicting the entry drops the callback.
pub struct Queued<N: Network> {
    pub transaction: Transaction<N>,
    pub on_verified: OnVerified,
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

    /// Returns `true` if [`Self::insert`] would now admit a new transaction of the given kind and priority
    /// fee: the queue has room, or the priority fee is at least the lowest queued one, which it evicts.
    pub fn would_admit(&self, is_execute: bool, priority_fee: U64<N>) -> bool {
        match is_execute {
            true => self.executions.would_admit(priority_fee),
            false => self.deployments.would_admit(priority_fee),
        }
    }

    pub fn insert(
        &mut self,
        transaction_id: N::TransactionID,
        transaction: Transaction<N>,
        priority_fee: U64<N>,
        on_verified: OnVerified,
    ) -> Result<QueueInsertion<N::TransactionID>> {
        let is_execute = transaction.is_execute();
        let result = if is_execute {
            self.executions.insert(transaction_id, transaction, priority_fee, on_verified)
        } else {
            self.deployments.insert(transaction_id, transaction, priority_fee, on_verified)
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
        self.deployments.transactions().chain(self.executions.transactions()).collect::<Vec<_>>().into_iter()
    }
}

pub struct TransactionsQueueInner<N: Network> {
    capacity: usize,
    fifo_queue: LruCache<N::TransactionID, Queued<N>>,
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

    /// Returns the queued transactions.
    fn transactions(&self) -> impl Iterator<Item = (N::TransactionID, Transaction<N>)> + '_ {
        self.priority_queue
            .transactions
            .iter()
            .chain(self.fifo_queue.iter())
            .map(|(id, queued)| (*id, queued.transaction.clone()))
    }

    /// Returns `true` if `insert` would admit a new transaction with the given priority fee.
    fn would_admit(&self, priority_fee: U64<N>) -> bool {
        if self.len() < self.capacity {
            return true;
        }
        match (self.priority_queue.len() < self.capacity, *priority_fee) {
            (_, 0) => false,
            (true, _) => true,
            (false, _) => self.priority_queue.would_admit(priority_fee),
        }
    }

    fn insert(
        &mut self,
        transaction_id: N::TransactionID,
        transaction: Transaction<N>,
        priority_fee: U64<N>,
        on_verified: OnVerified,
    ) -> Result<QueueInsertion<N::TransactionID>> {
        let queued = Queued { transaction, on_verified };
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
                self.fifo_queue.put(transaction_id, queued);
            } else {
                self.priority_queue.insert(transaction_id, queued, priority_fee);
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

                self.priority_queue.insert(transaction_id, queued, priority_fee);
                evicted.map_or(QueueInsertion::Inserted, QueueInsertion::InsertedWithEviction)
            }
            // Invariant: if the queue is at capacity but the priority queue is
            // equal to the capacity, the low-priority queue must be empty.
            (false, _fee) => {
                debug_assert!(
                    self.fifo_queue.is_empty(),
                    "The low-priority queue must be empty when the priority queue is full"
                );

                let evicted = self.priority_queue.compare_insert(transaction_id, queued, priority_fee)?;
                evicted.map_or(QueueInsertion::Inserted, QueueInsertion::InsertedWithEviction)
            }
        };

        debug_assert!(self.len() <= self.capacity, "The mempool exceeded its capacity");
        Ok(insertion)
    }

    pub fn pop(&mut self) -> Option<(N::TransactionID, Queued<N>)> {
        self.priority_queue.pop().or_else(|| self.fifo_queue.pop_lru())
    }

    /// Pops the next transaction, without its callback.
    #[cfg(test)]
    fn pop_transaction(&mut self) -> Option<(N::TransactionID, Transaction<N>)> {
        self.pop().map(|(id, queued)| (id, queued.transaction))
    }

    /// Removes every transaction, and returns the IDs of those removed.
    pub fn clear(&mut self) -> Vec<N::TransactionID> {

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
- **Issue #4859** (2026-12-05): **Do not lose the first message behind the router handshake**
  *Symptoms*: ## Motivation  A node can lose the first message that a peer sends after the router handshake. If that message is the first `Ping`, the peer never learns the sender's block locators.  - The router handshake read through a `Framed` over the connection's stream. A `Framed` reads all bytes that the socket holds. - The handshake dropped the `Framed` and its buffer when it returned. The connection's reader then started with an empty buffer. - A dialing node sends its first `Ping` directly after its `ChallengeResponse`. When both arrive in one read, the `Ping` is lost. - `Ping` scheduled a peer again only when a `Pong` arrived. When a `Ping` or a `Pong` was lost, the node never pinged that peer again on that connection.  A client that only one validator dials can then stay at genesis. In Gauntlet devnets with 16 validators, both REST clients stayed at genesis in 5 of 6 stockpile replay runs on one commit. The node logs fit this cause, but no devnet run confirmed it yet.  Commits:  - `Ping a peer again even if it does not Pong`: a peer stays in the schedule until a ping to it fails to send. A new block pings the peers that answered their last ping. `MAX_PING_INTERVAL` after its last ping, a peer is pinged whether or not it answered. - `Read router handshake messages exactly`: the handshake reads the length prefix, checks the body size against the handshake limit, then reads exactly the body of the frame. - `Describe what the Pong handlers do`: the doc comments of the `pong` handlers

- **Issue #4825** (2026-12-02): **Tear down a banned peer when its connection closes**
  *Symptoms*: ## Motivation  Part of #4818.  [`ip_ban_peer`](https://github.com/aleo-labs-protocol/snarkOS/blob/d44d0f6c0e3242025728b547cc76e20011f7a673/node/network/src/peering.rs#L593-L609) removed the peer pool entry before the connection closed. The disconnect callback then got `false` from `downgrade_peer_to_candidate`. As a result, the resolver kept the peer's entries, and each node skipped its own cleanup. Nothing removed this state later.  The effects:  - Client: block sync kept the locators of the banned peer and could keep selecting it. - Validator: the gateway kept the banned validator's Aleo address in the resolver. The [handshake](https://github.com/aleo-labs-protocol/snarkOS/blob/d44d0f6c0e3242025728b547cc76e20011f7a673/node/bft/src/gateway.rs#L2162) then rejected that validator with `AlreadyConnectedToAleoAddress` after the ban expired. The gateway also skipped the block sync removal.  ### Design  - [`ip_ban_peer`](https://github.com/aleo-labs-protocol/snarkOS/blob/4a0eb075a/node/network/src/peering.rs#L599-L622) bans the IP and disconnects the peer. It leaves the pool entry of a peer with an open connection in place. The disconnect callback resolves the peer through that entry. - [`downgrade_peer_to_candidate`](https://github.com/aleo-labs-protocol/snarkOS/blob/00d0e79cc/node/network/src/peering.rs#L197-L232) takes its normal branch in the callback. It removes the resolver entries, including the BootstrapClient exception, and returns `true`. Each node then runs its own clea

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

### Incident Patch 1: `8d41a4ed` (2026-12-08)
**Commit Message**: Merge pull request #4612 from aleo-labs-protocol/feat/ledger-distribution-recovery

ledger-distribution: repair interrupted and stale buckets

**File**: `ledger-distribution/README.md` (modified, +16/-8)
```diff
@@ -31,7 +31,7 @@ The binary reads its credentials and its targets from the environment:
 | `BUCKET_URL` | yes | — | Target bucket: `gs://<bucket>` for Google Cloud Storage, or `s3://<bucket>` for an S3-compatible service. Objects go under `v0/` at the bucket's root; a path in the URL is rejected |
 | `LEDGER_PATH` | yes | — | The node's ledger directory, e.g. `~/.aleo/storage/ledger-0` |
 | `LEDGER_SECONDARY_PATH` | yes | — | A directory of its own, where RocksDB keeps the files of the read-only instance |
-| `GENESIS_PATH` | no | the network's genesis block | File holding the genesis block (as written by `snarkos start --dev`) that an empty bucket must start with |
+| `GENESIS_PATH` | no | the network's genesis block | File holding the genesis block (as written by `snarkos start --dev`) that the ledger and the bucket must start with |
 
 The bucket's credentials and other settings come from the environment variables that the
 [`object_store`](https://docs.rs/object_store) builders read:
@@ -60,17 +60,25 @@ touching the bucket.
 cargo test -p snarkos-ledger-distribution
 ```
 
-The test reads a ledger that another process keeps writing, uploads it to an in-process S3 server,
-then loads it back with `snarkos-node-cdn`, the client snarkOS nodes sync from the CDN with.
+`round_trip` reads a ledger that another process keeps writing, uploads it to an in-process S3
+server, then loads it back with `snarkos-node-cdn`, the client snarkOS nodes sync from the CDN with.
+`recovery` sets up the bucket states that an interrupted pass or a rollback of the ledger leaves
+behind, and checks that one pass repairs each.
 
 ## Procedure
 
-1. Catches up with the node's ledger, and checks its latest block height and that of the stored blocks in the bucket.
-    - If the ledger is ahead by more than 50 blocks, then continue.
-2. Read 50 blocks at a time from the ledger.
-3. Upload the 50 blocks and their checksum to the bucket.
+1. Catches up with the node's ledger, and checks its latest block height.
+2. Repairs the bucket, so that it holds complete chunks from height 0 that match the ledger:
+    - If the bucket goes past the ledger, it is left as it is until the ledger catches up.
+    - Looks down from the bucket's highest chunk file for the highest chunk that can be read and matches the ledger.
+    - If there are chunks above that one (stale after a rollback of the ledger, or broken), lowers `latest.json` to it. The upload steps below then replace those chunks in place.
+    - Uploads again any chunk below it that is missing, or missing either of its files.
+    - Fails, and changes nothing, if the ledger's first block is not the genesis block. The same goes when no chunk above the bucket's first chunk matches, if that chunk's `.blocks` file either starts with another block or cannot be read, with or without its checksum. A bucket without that file has nothing to check, so its chunks are replaced from the ledger. An error fetching from the bucket also fails the pass, which the next pass retries.
+3. If the ledger is ahead of the chunks that match it by more than 50 blocks, reads 50 blocks at a time from the ledger.
+4. Uploads the 50 blocks and their checksum to the bucket.
     - e.g. 0.50.blocks and 0.50.blocks.sum
     - Checksum is sha256(block_bytes)
-4. Fetch the newly uploaded blocks and checksum from the bucket and check that they are equivalent to the ledger's blocks.
+5. Fetches the newly uploaded blocks and checksum from the bucket, checks that they are equivalent to the ledger's blocks, and updates `latest.json`.
+6. Corrects `latest.json` if it does not describe the bucket's highest chunk, even when nothing was uploaded.
 
 When the bucket has caught up to the ledger, it checks every 30 seconds whether it needs to upload more block chunks.
```

**File**: `ledger-distribution/src/blocks_bucket.rs` (modified, +182/-89)
```diff
@@ -18,21 +18,84 @@ use snarkvm::{ledger::block::Block, prelude::*};
 
 use core::marker::PhantomData;
 use sha2::{Digest, Sha256};
-use std::time::Instant;
+use std::{collections::BTreeMap, time::Instant};
 
 /// The name of the directory containing blocks in the bucket.
 pub const DIRECTORY_NAME: &str = "v0/";
 
 /// The number of blocks to store in each chunk.
 pub const NUM_BLOCKS_PER_CHUNK: u32 = 50;
 
-#[derive(Deserialize, Serialize, Debug)]
+/// The path of the file that describes the bucket's highest chunk.
+const LATEST_STATE_PATH: &str = "v0/latest.json";
+
+#[derive(Deserialize, Serialize, Debug, PartialEq, Eq)]
 pub struct LatestState<N: Network> {
     pub exclusive_height: u32,
     pub inclusive_height: u32,
     pub hash: N::BlockHash,
 }
 
+impl<N: Network> LatestState<N> {
+    /// Returns the state of a bucket whose highest chunk ends with `latest_block`.
+    pub fn from_block(latest_block: &Block<N>) -> Self {
+        Self {
+            exclusive_height: latest_block.height().saturating_add(1),
+            inclusive_height: latest_block.height(),
+            hash: latest_block.hash(),
+        }
+    }
+}
+
+/// The files of one chunk that are present in the bucket.
+#[derive(Copy, Clone, Debug, Default, PartialEq, Eq)]
+pub struct ChunkFiles {
+    /// The `.blocks` file, holding the chunk's blocks.
+    pub blocks: bool,
+    /// The `.blocks.sum` file, holding the checksum of the `.blocks` file.
+    pub checksum: bool,
+}
+
+impl ChunkFiles {
+    /// Returns `true` if both of the chunk's files are present.
+    pub fn is_complete(&self) -> bool {
+        self.blocks && self.checksum
+    }
+}
+
+/// Returns the path of the `.blocks` file of the chunk starting at `start_height`. Its checksum is
+/// at the same path with `.sum` appended.
+pub fn chunk_path(start_height: u32) -> String {
+    format!("{DIRECTORY_NAME}{}.{}.blocks", start_height, start_height + NUM_BLOCKS_PER_CHUNK)
+}
+
+/// Returns the start height of the chunk that a `.blocks` or `.blocks.sum` path belongs to, and
+/// whether the path is the checksum, or `None` for any other path.
+///
+/// A chunk path that does not name a whole chunk, such as `v0/foo.blocks`, is an error.
+fn parse_chunk_path(path: &str) -> Result<Option<(u32, bool)>> {
+    let Some(name) = path.strip_prefix(DIRECTORY_NAME) else {
+        return Ok(None);
+    };
+    let (range, is_checksum) = match (name.strip_suffix(".blocks.sum"), name.strip_suffix(".blocks")) {
+        (Some(range), _) => (range, true),
+        (None, Some(range)) => (range, false),
+        (None, None) => return Ok(None),
+    };
+
+    let start = range.split_once('.').and_then(|(start, _)| start.parse::<u32>().ok());
+    match start {
+        Some(start)
+            if start.is_multiple_of(NUM_BLOCKS_PER_CHUNK)
+                && start.checked_add(NUM_BLOCKS_PER_CHUNK).is_some()
+                && path.strip_suffix(".sum").unwrap_or(path) == chunk_path(start) =>
+        {
+            Ok(Some((start, is_checksum)))
+        }
+        _ => bail!("Unexpected chunk file in the bucket: '{path}'"),
+    }
+}
+
 #[derive(Clone)]
 pub struct BlocksBucket<N: Network> {
     /// The storage bucket.
@@ -52,42 +115,42 @@ impl<N: Network> BlocksBucket<N> {
         self.bucket.name()
     }
 
-    /// Fetches the latest block height.
-    pub async fn latest_height(&self) -> Result<u32> {
-        // List all of the files.
-        let files = self.bucket.list_files().await?;
+    /// Returns the files present for each chunk in the bucket, by the chunk's start height.
+    pub async fn chunks(&self) -> Result<BTreeMap<u32, ChunkFiles>> {
+        let mut chunks = BTreeMap::<u32, ChunkFiles>::new();
+        for file in self.bucket.list_files().await? {
+            if let Some((start_height, is_checksum)) = parse_chunk_path(&file.file_path)? {
+                let files = chunks.entry(start_height).or_default();
+                if is_checksum {
+                    files.checksum = true;
+                } else {
+                    files.blocks = true;
+                }
+            }
+        }
+        Ok(chunks)
+    }
 
-        // Parse the block heights.
-        let block_heights = files
+    /// Fetches the latest block height: the exclusive end height of the highest `.blocks` file.
+    pub async fn latest_height(&self) -> Result<u32> {
+        let chunks = self.chunks().await?;
+        Ok(chunks
             .iter()
-            .filter(|file| file.file_path.starts_with(DIRECTORY_NAME))
-            .filter(|file| file.file_path.ends_with(".blocks"))
-            .map(|file| {
-                let sanitized_path = file.file_path.replace(DIRECTORY_NAME, "").replace(".blocks", "");
-                let block_range: Vec<_> = sanitized_path.split('.').collect();
-
-                block_range[1].parse::<u32>()
-            })
-            .collect::<Result<Vec<_>, _>>()?;
-
-        // Find the latest height of the stored blocks.
-        let latest_hei
```

**File**: `ledger-distribution/src/bucket.rs` (modified, +11/-14)
```diff
@@ -13,7 +13,7 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
-use anyhow::{Result, anyhow, bail};
+use anyhow::{Result, anyhow};
 use futures::TryStreamExt;
 use object_store::{
     Attribute,
@@ -110,13 +110,13 @@ impl Bucket {
         Ok(self.store.get(&Path::from(file_path)).await?.bytes().await?.to_vec())
     }
 
-    /// Inserts a new file at the given file path, if it does not exist.
-    pub async fn insert(&self, file_path: &str, file: &[u8]) -> Result<()> {
-        if self.exists(file_path).await? {
-            bail!("File already exists: {file_path}")
+    /// Returns a copy of an object at the given file path, or `None` if it does not exist.
+    pub async fn get_if_exists(&self, file_path: &str) -> Result<Option<Vec<u8>>> {
+        match self.get(file_path).await {
+            Ok(file) => Ok(Some(file)),
+            Err(error) if matches!(error.downcast_ref(), Some(object_store::Error::NotFound { .. })) => Ok(None),
+            Err(error) => Err(error),
         }
-
-        self.insert_or_update(file_path, file).await
     }
 
     /// Updates a file at the given file path, if it does not exist, create one.
@@ -130,15 +130,12 @@ impl Bucket {
         Ok(())
     }
 
-    /// Removes the object corresponding to the given file path.
+    /// Removes the object at the given file path, if it exists.
     pub async fn remove(&self, file_path: &str) -> Result<()> {
-        if !self.exists(file_path).await? {
-            bail!("File does not exist: {file_path}")
+        match self.store.delete(&Path::from(file_path)).await {
+            Ok(()) | Err(object_store::Error::NotFound { .. }) => Ok(()),
+            Err(error) => Err(error.into()),
         }
-
-        self.store.delete(&Path::from(file_path)).await?;
-
-        Ok(())
     }
 }
 
```

**File**: `ledger-distribution/src/main.rs` (modified, +2/-2)
```diff
@@ -43,7 +43,7 @@ fn open_ledger<N: Network>() -> Result<LedgerReader<N>> {
     LedgerReader::open(ledger_path, secondary_path)
 }
 
-/// The genesis block the bucket must start with: the block in the file at `GENESIS_PATH` if it
+/// The genesis block the ledger and the bucket must start with: the block in the file at `GENESIS_PATH` if it
 /// is set, which a development network needs, and the network's genesis block otherwise.
 fn genesis_block<N: Network>() -> Result<Block<N>> {
     match env::var("GENESIS_PATH") {
@@ -97,7 +97,7 @@ async fn main() -> Result<()> {
     // Check for dry-run flag
     let dry_run = args.iter().any(|arg| arg == "--dry-run");
     if dry_run {
-        info!("Running in DRY-RUN mode - no chunks will be removed from the bucket");
+        info!("Running in DRY-RUN mode - the bucket will not be repaired, but new chunks are still uploaded");
     }
 
     // Initialize the bucket.
```

**File**: `ledger-distribution/src/sync.rs` (modified, +156/-88)
```diff
@@ -13,88 +13,174 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
-use crate::{BlocksBucket, LedgerReader, NUM_BLOCKS_PER_CHUNK};
+use crate::{BlocksBucket, LatestState, LedgerReader, NUM_BLOCKS_PER_CHUNK};
 use snarkvm::{ledger::block::Block, prelude::*};
 
-use std::sync::{
-    Arc,
-    atomic::{AtomicBool, Ordering},
+use std::{
+    ops::ControlFlow,
+    sync::{
+        Arc,
+        atomic::{AtomicBool, Ordering},
+    },
 };
 
-/// Detect and recover from a blockchain rollback.
-async fn detect_and_recover_from_rollback<N: Network>(
+/// Returns `true` if the ledger, whose latest block is at `latest_ledger_height`, is past the
+/// chunk starting at `start_height`, which is when that chunk is uploaded.
+fn ledger_has_chunk(start_height: u32, latest_ledger_height: u32) -> bool {
+    start_height + NUM_BLOCKS_PER_CHUNK <= latest_ledger_height
+}
+
+/// Uploads a chunk of blocks, and checks that it reads back the same.
+async fn upload_chunk<N: Network>(blocks_bucket: &BlocksBucket<N>, blocks: &[Block<N>]) -> Result<()> {
+    blocks_bucket.insert_blocks(blocks).await?;
+    debug!("Checking that the bucket and ledger blocks match...");
+    ensure!(
+        blocks_bucket.get_blocks(blocks[0].height()).await? == blocks,
+        "The blocks from the bucket do not match the blocks from the ledger"
+    );
+    Ok(())
+}
+
+/// Writes `latest.json` for a bucket whose chunks end with `end_block`, or removes it if the
+/// bucket has no chunks.
+async fn write_latest_state<N: Network>(blocks_bucket: &BlocksBucket<N>, end_block: Option<&Block<N>>) -> Result<()> {
+    match end_block {
+        Some(block) => blocks_bucket.update_latest_state(block).await,
+        None => blocks_bucket.remove_latest_state().await,
+    }
+}
+
+/// Checks the blocks read from the bucket's first chunk, for a pass in which no chunk above it
+/// matches the ledger: the chunk must have been read, and must start with `genesis`.
+fn ensure_first_chunk_starts_with<N: Network>(blocks: Option<&[Block<N>]>, genesis: &Block<N>) -> Result<()> {
+    let Some(blocks) = blocks else {
+        bail!("The first chunk cannot be read, and no chunk above it matches the ledger");
+    };
+    ensure!(blocks[0].hash() == genesis.hash(), "The bucket's first block is not the genesis block");
+    Ok(())
+}
+
+/// Repairs what an interrupted pass or a rollback of the ledger leaves in the bucket.
+///
+/// It looks down from the bucket's highest chunk file for the highest chunk that can be read and
+/// matches the ledger. The chunks above that one are stale or broken, and the upload loop replaces
+/// them in place, once `latest.json` no longer points at them. A chunk below it that is missing,
+/// or missing either of its files, is written from the ledger. No chunk is removed.
+///
+/// A bucket that goes past the ledger is left as it is until the ledger catches up. If no chunk
+/// above the first one matches, a first chunk whose `.blocks` file starts with another block than
+/// `genesis`, or cannot be read, is an error, and the bucket is left as it is. With `dry_run`, the
+/// first repair needed is reported instead of made.
+///
+/// Returns the last block of the chunks that match the ledger, or `None` if none does, or `Break`
+/// if the pass stops here.
+async fn reconcile_bucket<N: Network>(
     blocks_bucket: &BlocksBucket<N>,
     ledger: &LedgerReader<N>,
-    latest_bucket_height: u32,
+    genesis: &Block<N>,
+    latest_ledger_height: u32,
+    shutdown_started: &AtomicBool,
     dry_run: bool,
-) -> Result<u32> {
-    if latest_bucket_height == 0 {
-        return Ok(0);
+) -> Result<ControlFlow<(), Option<Block<N>>>> {
+    let chunks = blocks_bucket.chunks().await?;
+    let Some(top_start) = chunks.last_key_value().map(|(start_height, _)| *start_height) else {
+        return Ok(ControlFlow::Continue(None));
+    };
+    let top_end = top_start + NUM_BLOCKS_PER_CHUNK;
+    if !ledger_has_chunk(top_start, latest_ledger_height) {
+        warn!(
+            "The bucket goes up to height {top_end}, past the ledger at height {latest_ledger_height}; waiting for the ledger"
+        );
+        return Ok(ControlFlow::Break(()));
     }
 
     info!("Checking for blockchain rollback...");
 
-    let mut current_height = latest_bucket_height;
-    let mut chunks_to_remove = Vec::new();
-
-    loop {
-        let chunk_start = current_height.saturating_sub(NUM_BLOCKS_PER_CHUNK);
-
-        let blocks = blocks_bucket.get_blocks(chunk_start).await?;
-        let bucket_block = blocks.last().unwrap().clone();
-        let bucket_block_height = bucket_block.height();
-        let ledger_block = ledger.get_block(bucket_block_height).await?;
-
-        if bucket_block.hash() == ledger_block.hash() {
-            info!("Found fork point at height {}", bucket_block_height);
-            break;
-        }
-
-        warn!("Hash mismatch at height {}.", bucket_block_height);
-  
```

**File**: `ledger-distribution/tests/common/mod.rs` (added, +263/-0)
```diff
@@ -0,0 +1,263 @@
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
+//! The node process, S3 server and bucket helpers that the integration tests share.
+
+#![allow(dead_code)]
+
+use snarkos_ledger_distribution::Bucket;
+use snarkvm::{
+    ledger::{
+        Ledger,
+        store::{
+            ConsensusStorage,
+            ConsensusStore,
+            StorageMode,
+            helpers::{memory::ConsensusMemory, rocksdb::ConsensusDB},
+        },
+    },
+    prelude::*,
+    synthesizer::VM,
+    utilities::TestRng,
+};
+
+use hyper_util::{
+    rt::{TokioExecutor, TokioIo},
+    server::conn::auto::Builder as ConnBuilder,
+};
+use object_store::aws::{AmazonS3, AmazonS3Builder};
+use s3s::{
+    S3Request,
+    S3Result,
+    access::{S3Access, S3AccessContext},
+    auth::SimpleAuth,
+    dto::DeleteObjectsInput,
+    path::S3Path,
+    s3_error,
+    service::S3ServiceBuilder,
+};
+use s3s_fs::FileSystem;
+use std::{
+    io::BufRead,
+    path::Path,
+    process::Stdio,
+    sync::{
+        Arc,
+        Mutex,
+        atomic::{AtomicBool, Ordering},
+    },
+};
+use tokio::{
+    io::{AsyncBufReadExt, AsyncWriteExt, BufReader, Lines},
+    process::{Child, ChildStdout, Command},
+};
+
+pub type CurrentNetwork = MainnetV0;
+
+/// The variable that gives the node process its ledger directory.
+const LEDGER_DIR_VAR: &str = "LEDGER_DISTRIBUTION_TEST_LEDGER_DIR";
+/// The prefix of the line the node process prints once it has written up to a height.
+const NODE_HEIGHT_PREFIX: &str = "ledger-distribution-test node height";
+/// The heights the node process writes up to, pausing after each: one full chunk of 50 blocks
+/// and part of the next, then two full chunks and part of a third.
+pub const NODE_HEIGHTS: [u32; 2] = [60, 110];
+
+pub const BUCKET_NAME: &str = "blocks";
+pub const ACCESS_KEY: &str = "access-key";
+pub const SECRET_KEY: &str = "secret-key";
+
+/// The seed of the genesis block of the node's chain, and of the forks of it.
+pub const NODE_GENESIS_SEED: u64 = 1;
+
+/// A chain, and the key and randomness that extend it.
+pub struct Chain<C: ConsensusStorage<CurrentNetwork>> {
+    pub ledger: Ledger<CurrentNetwork, C>,
+    private_key: PrivateKey<CurrentNetwork>,
+    rng: TestRng,
+}
+
+impl<C: ConsensusStorage<CurrentNetwork>> Chain<C> {
+    /// Starts a chain, with its ledger in `storage`. Chains with the same `genesis_seed` start with
+    /// the same genesis block, and then differ.
+    pub fn new(storage: StorageMode, genesis_seed: u64) -> Self {
+        let mut rng = TestRng::fixed(genesis_seed);
+        let private_key = PrivateKey::<CurrentNetwork>::new(&mut rng).unwrap();
+        let store =
+            ConsensusStore::<CurrentNetwork, ConsensusMemory<CurrentNetwork>>::open(StorageMode::new_test(None));
+        let genesis = VM::from(store.unwrap()).unwrap().genesis_beacon(&private_key, &mut rng).unwrap();
+        let ledger = Ledger::load(genesis, storage).unwrap();
+        Self { ledger, private_key, rng: TestRng::default() }
+    }
+
+    /// Extends the chain with empty blocks up to `height`.
+    pub fn advance_to(&mut self, height: u32) {
+        while self.ledger.latest_height() < height {
+            let block = self
+                .ledger
+                .prepare_advance_to_next_beacon_block(&self.private_key, vec![], vec![], vec![], &mut self.rng)
+                .unwrap();
+            self.ledger.advance_to_next_block(&block).unwrap();
+        }
+    }
+}
+
+/// Plays the node: writes a ledger to the directory in `LEDGER_DIR_VAR`, up to each height in
+/// `NODE_HEIGHTS` in turn. After each, it prints the height and waits for a line on stdin.
+///
+/// The ledger has to be written by another process, since snarkVM allows one open ledger
+/// database per process and `LedgerReader` opens one of its own.
+#[test]
+#[ignore = "run as a child process by the tests that spawn a `Node`"]
+fn node_writing_a_ledger() {
+    let Ok(ledger_dir) = std::env::var(LEDGER_DIR_VAR) else {
+        return;
+    };
+
+    let mut chain =
+        Chain::<ConsensusDB<CurrentNetwork>>::new(StorageMode::Custom(ledger_dir.into(), None), NODE_GENESIS_SEED);
+    let mut stdin = std::io::stdin().lock().lines();
+    for height in NODE_HEIGHTS {
+        chain.advance_to(height);
+        println!("{NODE_HEIGHT_PREFIX} {height}");
+        stdin.next();
+    }
+}
+
+/// The node pr
```

**File**: `ledger-distribution/tests/recovery.rs` (added, +287/-0)
```diff
@@ -0,0 +1,287 @@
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
+//! Repairs of the bucket states that an interrupted pass, or a rollback of the ledger, leaves
+//! behind. Each case sets up a bucket the way the interruption would leave it, and checks that
+//! one pass makes it match the ledger again.
+
+mod common;
+use common::*;
+
+use snarkos_ledger_distribution::{BlocksBucket, Bucket, LatestState, LedgerReader, sync_with_ledger};
+use snarkvm::{
+    ledger::{
+        block::Block,
+        store::{StorageMode, helpers::memory::ConsensusMemory},
+    },
+    prelude::*,
+};
+
+use std::sync::{
+    Arc,
+    atomic::{AtomicBool, Ordering},
+};
+
+/// The objects of a bucket holding the ledger's first two chunks.
+const SYNCED_PATHS: [&str; 5] =
+    ["v0/0.50.blocks", "v0/0.50.blocks.sum", "v0/50.100.blocks", "v0/50.100.blocks.sum", "v0/latest.json"];
+
+/// Returns the blocks of a chain up to height 149, which is past the node's ledger. With
+/// `NODE_GENESIS_SEED` it is a fork of the node's chain from its genesis block.
+fn chain_blocks(genesis_seed: u64) -> Vec<Block<CurrentNetwork>> {
+    let mut chain = Chain::<ConsensusMemory<CurrentNetwork>>::new(StorageMode::new_test(None), genesis_seed);
+    chain.advance_to(149);
+    (0..150).map(|height| chain.ledger.get_block(height).unwrap()).collect()
+}
+
+/// The node's ledger, and the S3 server the cases' buckets live on.
+struct Fixture {
+    ledger: LedgerReader<CurrentNetwork>,
+    /// The ledger's blocks up to height 99, which the bucket must hold after a pass.
+    blocks: Vec<Block<CurrentNetwork>>,
+    s3_root: tempfile::TempDir,
+    s3_url: String,
+    s3_faults: Arc<S3Faults>,
+}
+
+impl Fixture {
+    /// Returns an empty bucket of its own for the case named `name`.
+    fn bucket(&self, name: &str) -> (Bucket, BlocksBucket<CurrentNetwork>) {
+        let (_, bucket) = new_bucket(self.s3_root.path(), &self.s3_url, name);
+        (bucket.clone(), BlocksBucket::new(bucket))
+    }
+
+    /// Returns a bucket of its own for the case named `name`, after a pass from empty.
+    async fn synced_bucket(&self, name: &str) -> (Bucket, BlocksBucket<CurrentNetwork>) {
+        let (bucket, blocks_bucket) = self.bucket(name);
+        self.sync(&blocks_bucket).await.unwrap();
+        assert_eq!(object_paths(&bucket).await, SYNCED_PATHS);
+        (bucket, blocks_bucket)
+    }
+
+    async fn sync(&self, blocks_bucket: &BlocksBucket<CurrentNetwork>) -> anyhow::Result<()> {
+        self.sync_expecting_genesis(blocks_bucket, &self.blocks[0]).await
+    }
+
+    async fn sync_expecting_genesis(
+        &self,
+        blocks_bucket: &BlocksBucket<CurrentNetwork>,
+        genesis: &Block<CurrentNetwork>,
+    ) -> anyhow::Result<()> {
+        sync_with_ledger(blocks_bucket, &self.ledger, genesis, Arc::new(AtomicBool::new(false)), false).await
+    }
+
+    /// Runs a pass that may not delete any chunk's files, and checks that the bucket then holds the
+    /// ledger's first two chunks and a `latest.json` that describes them.
+    async fn assert_sync_repairs(&self, case: &str, bucket: &Bucket, blocks_bucket: &BlocksBucket<CurrentNetwork>) {
+        self.s3_faults.fail_chunk_deletes.store(true, Ordering::Relaxed);
+        let result = self.sync(blocks_bucket).await;
+        self.s3_faults.fail_chunk_deletes.store(false, Ordering::Relaxed);
+        if let Err(error) = result {
+            panic!("{case}: the pass failed: {error}");
+        }
+        assert_eq!(object_paths(bucket).await, SYNCED_PATHS, "{case}");
+        assert_eq!(blocks_bucket.get_blocks(0).await.unwrap(), self.blocks[0..50], "{case}");
+        assert_eq!(blocks_bucket.get_blocks(50).await.unwrap(), self.blocks[50..100], "{case}");
+        let expected = LatestState::from_block(&self.blocks[99]);
+        assert_eq!(blocks_bucket.get_latest_state().await.unwrap(), expected, "{case}");
+    }
+}
+
+/// Uploads the given blocks to the bucket as chunks of 50.
+async fn insert_chunks(blocks_bucket: &BlocksBucket<CurrentNetwork>, blocks: &[Block<CurrentNetwork>]) {
+    for chunk in blocks.chunks(50) {
+        blocks_bucket.insert_blocks(chunk).await.unwrap();
+    }
+}
+
+#[tokio::test(flavor = "multi_thread")]
+async fn sync_repairs_interrupted_and_stale_buckets() {
+    let ledger_dir = tempfile::tempdir().unwrap();
+    let secondary_dir = tempfile::tempdir().unwrap();
+ 
```

**File**: `ledger-distribution/tests/round_trip.rs` (modified, +9/-182)
```diff
@@ -17,177 +17,16 @@
 //! reading the ledger as the binary does, and loads them back with the client snarkOS nodes sync
 //! from the CDN with.
 
-use snarkos_ledger_distribution::{BlocksBucket, Bucket, LedgerReader, sync_with_ledger};
+mod common;
+use common::*;
+
+use snarkos_ledger_distribution::{BlocksBucket, LedgerReader, sync_with_ledger};
 use snarkos_node_cdn::load_blocks;
 use snarkos_utilities::SimpleStoppable;
-use snarkvm::{
-    ledger::{
-        Ledger,
-        store::{
-            BlockStorage,
-            ConsensusStore,
-            StorageMode,
-            helpers::{
-                memory::ConsensusMemory,
-                rocksdb::{BlockDB, ConsensusDB},
-            },
-        },
-    },
-    prelude::*,
-    synthesizer::VM,
-    utilities::TestRng,
-};
-
-use hyper_util::{
-    rt::{TokioExecutor, TokioIo},
-    server::conn::auto::Builder as ConnBuilder,
-};
-use object_store::{Attribute, ObjectStoreExt, aws::AmazonS3Builder, path::Path as ObjectPath};
-use s3s::{
-    S3Result,
-    access::{S3Access, S3AccessContext},
-    auth::SimpleAuth,
-    s3_error,
-    service::S3ServiceBuilder,
-};
-use s3s_fs::FileSystem;
-use std::{
-    io::BufRead,
-    path::Path,
-    process::Stdio,
-    sync::{Arc, Mutex, atomic::AtomicBool},
-};
-use tokio::{
-    io::{AsyncBufReadExt, AsyncWriteExt, BufReader, Lines},
-    process::{Child, ChildStdout, Command},
-};
-
-type CurrentNetwork = MainnetV0;
-
-/// The variable that gives the node process its ledger directory.
-const LEDGER_DIR_VAR: &str = "LEDGER_DISTRIBUTION_TEST_LEDGER_DIR";
-/// The prefix of the line the node process prints once it has written up to a height.
-const NODE_HEIGHT_PREFIX: &str = "ledger-distribution-test node height";
-/// The heights the node process writes up to, pausing after each: one full chunk of 50 blocks
-/// and part of the next, then two full chunks and part of a third.
-const NODE_HEIGHTS: [u32; 2] = [60, 110];
-
-const BUCKET_NAME: &str = "blocks";
-const ACCESS_KEY: &str = "access-key";
-const SECRET_KEY: &str = "secret-key";
-
-/// Plays the node: writes a ledger to the directory in `LEDGER_DIR_VAR`, up to each height in
-/// `NODE_HEIGHTS` in turn. After each, it prints the height and waits for a line on stdin.
-///
-/// The ledger has to be written by another process, since snarkVM allows one open ledger
-/// database per process and `LedgerReader` opens one of its own.
-#[test]
-#[ignore = "run as a child process by `uploaded_blocks_load_through_the_cdn_client`"]
-fn node_writing_a_ledger() {
-    let Ok(ledger_dir) = std::env::var(LEDGER_DIR_VAR) else {
-        return;
-    };
-
-    let rng = &mut TestRng::default();
-    let private_key = PrivateKey::<CurrentNetwork>::new(rng).unwrap();
-    let store = ConsensusStore::<CurrentNetwork, ConsensusMemory<CurrentNetwork>>::open(StorageMode::new_test(None));
-    let genesis = VM::from(store.unwrap()).unwrap().genesis_beacon(&private_key, rng).unwrap();
-    let ledger = Ledger::<CurrentNetwork, ConsensusDB<CurrentNetwork>>::load(
-        genesis,
-        StorageMode::Custom(ledger_dir.into(), None),
-    )
-    .unwrap();
+use snarkvm::ledger::store::{BlockStorage, StorageMode, helpers::rocksdb::BlockDB};
 
-    let mut stdin = std::io::stdin().lock().lines();
-    for height in NODE_HEIGHTS {
-        while ledger.latest_height() < height {
-            let block = ledger.prepare_advance_to_next_beacon_block(&private_key, vec![], vec![], vec![], rng).unwrap();
-            ledger.advance_to_next_block(&block).unwrap();
-        }
-        println!("{NODE_HEIGHT_PREFIX} {height}");
-        stdin.next();
-    }
-}
-
-/// The node process, running `node_writing_a_ledger`.
-struct Node {
-    child: Child,
-    stdout: Lines<BufReader<ChildStdout>>,
-}
-
-impl Node {
-    fn spawn(ledger_dir: &Path) -> Self {
-        let mut child = Command::new(std::env::current_exe().unwrap())
-            .args(["node_writing_a_ledger", "--exact", "--ignored", "--nocapture"])
-            .env(LEDGER_DIR_VAR, ledger_dir)
-            .stdin(Stdio::piped())
-            .stdout(Stdio::piped())
-            .kill_on_drop(true)
-            .spawn()
-            .unwrap();
-        let stdout = BufReader::new(child.stdout.take().unwrap()).lines();
-        Self { child, stdout }
-    }
-
-    /// Waits until the node has written up to the given height of `NODE_HEIGHTS`.
-    async fn wait_for_height(&mut self, height: u32) {
-        let expected = format!("{NODE_HEIGHT_PREFIX} {height}");
-        while let Some(line) = self.stdout.next_line().await.unwrap() {
-            if line == expected {
-                return;
-            }
-        }
-        panic!("The node process exited before reaching height {height}: {:?}", self.child.wait().await);
-    }
-
-    /// Lets the node write up to its next height.
-    async fn resume(&mut self) {
-        self.child.stdin.as_mut().unwrap().write_all(b"\n").await.unwrap();
-    }
-}
-
-/// Admits signed requests,
```

---

### Incident Patch 2: `f4386369` (2026-12-08)
**Commit Message**: Check a first chunk without its checksum against the genesis block

When no chunk above the first one matched the ledger, the pass checked
the bucket's first block against the genesis block only if the first
chunk had both of its files. A bucket of another chain whose first chunk
had lost its checksum skipped the check, and the pass replaced all of
its chunks from the ledger.

The check now runs whenever the first chunk's .blocks file is there. A
file that starts with another block, or does not decode, fails the pass
and leaves the bucket as it is. On the same chain the chunk is replaced
as before.

Also correct the upload threshold in the README: a chunk is uploaded
once the ledger is more than 50 blocks ahead of the chunks that match
it, not 50 or more.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `ledger-distribution/README.md` (modified, +2/-2)
```diff
@@ -73,8 +73,8 @@ behind, and checks that one pass repairs each.
     - Looks down from the bucket's highest chunk file for the highest chunk that can be read and matches the ledger.
     - If there are chunks above that one (stale after a rollback of the ledger, or broken), lowers `latest.json` to it. The upload steps below then replace those chunks in place.
     - Uploads again any chunk below it that is missing, or missing either of its files.
-    - Fails, and changes nothing, if the ledger's first block is not the genesis block. The same goes when no chunk above the bucket's first chunk matches, if that chunk is complete and either starts with another block or cannot be read. A bucket without a complete first chunk has nothing to check, so its chunks are replaced from the ledger. An error fetching from the bucket also fails the pass, which the next pass retries.
-3. If the ledger is ahead of the chunks that match it by 50 blocks or more, reads 50 blocks at a time from the ledger.
+    - Fails, and changes nothing, if the ledger's first block is not the genesis block. The same goes when no chunk above the bucket's first chunk matches, if that chunk's `.blocks` file either starts with another block or cannot be read, with or without its checksum. A bucket without that file has nothing to check, so its chunks are replaced from the ledger. An error fetching from the bucket also fails the pass, which the next pass retries.
+3. If the ledger is ahead of the chunks that match it by more than 50 blocks, reads 50 blocks at a time from the ledger.
 4. Uploads the 50 blocks and their checksum to the bucket.
     - e.g. 0.50.blocks and 0.50.blocks.sum
     - Checksum is sha256(block_bytes)
```

**File**: `ledger-distribution/src/blocks_bucket.rs` (modified, +8/-0)
```diff
@@ -215,6 +215,14 @@ impl<N: Network> BlocksBucket<N> {
         Ok(blocks.inspect_err(|error| warn!("The chunk at height {start_height} cannot be read: {error}")).ok())
     }
 
+    /// Fetches the block chunk with the given starting block height from its `.blocks` file alone,
+    /// without its checksum, or returns `None` if the file does not decode. Failing to fetch the
+    /// file is an error.
+    pub async fn get_blocks_without_checksum(&self, start_height: u32) -> Result<Option<Vec<Block<N>>>> {
+        let blocks = Self::decode_blocks(&self.bucket.get(&chunk_path(start_height)).await?);
+        Ok(blocks.inspect_err(|error| warn!("The chunk at height {start_height} cannot be read: {error}")).ok())
+    }
+
     fn decode_blocks(block_bytes: &[u8]) -> Result<Vec<Block<N>>> {
         let blocks: Vec<Block<N>> = bincode::deserialize(block_bytes)?;
 
```

**File**: `ledger-distribution/src/sync.rs` (modified, +26/-14)
```diff
@@ -50,6 +50,16 @@ async fn write_latest_state<N: Network>(blocks_bucket: &BlocksBucket<N>, end_blo
     }
 }
 
+/// Checks the blocks read from the bucket's first chunk, for a pass in which no chunk above it
+/// matches the ledger: the chunk must have been read, and must start with `genesis`.
+fn ensure_first_chunk_starts_with<N: Network>(blocks: Option<&[Block<N>]>, genesis: &Block<N>) -> Result<()> {
+    let Some(blocks) = blocks else {
+        bail!("The first chunk cannot be read, and no chunk above it matches the ledger");
+    };
+    ensure!(blocks[0].hash() == genesis.hash(), "The bucket's first block is not the genesis block");
+    Ok(())
+}
+
 /// Repairs what an interrupted pass or a rollback of the ledger leaves in the bucket.
 ///
 /// It looks down from the bucket's highest chunk file for the highest chunk that can be read and
@@ -58,7 +68,7 @@ async fn write_latest_state<N: Network>(blocks_bucket: &BlocksBucket<N>, end_blo
 /// or missing either of its files, is written from the ledger. No chunk is removed.
 ///
 /// A bucket that goes past the ledger is left as it is until the ledger catches up. If no chunk
-/// above the first one matches, a complete first chunk that starts with another block than
+/// above the first one matches, a first chunk whose `.blocks` file starts with another block than
 /// `genesis`, or cannot be read, is an error, and the bucket is left as it is. With `dry_run`, the
 /// first repair needed is reported instead of made.
 ///
@@ -93,24 +103,26 @@ async fn reconcile_bucket<N: Network>(
         let start_height = end_height - NUM_BLOCKS_PER_CHUNK;
         let files = chunks.get(&start_height).copied().unwrap_or_default();
         if files.is_complete() {
-            let Some(blocks) = blocks_bucket.get_blocks_if_valid(start_height).await? else {
-                ensure!(start_height > 0, "The first chunk cannot be read, and no chunk above it matches the ledger");
-                end_height = start_height;
-                continue;
-            };
+            let blocks = blocks_bucket.get_blocks_if_valid(start_height).await?;
             if start_height == 0 {
-                ensure!(blocks[0].hash() == genesis.hash(), "The bucket's first block is not the genesis block");
+                ensure_first_chunk_starts_with(blocks.as_deref(), genesis)?;
             }
-            let bucket_block = blocks.into_iter().last().unwrap();
-            let ledger_block = ledger.get_block(bucket_block.height()).await?;
-            if bucket_block.hash() == ledger_block.hash() {
-                info!("Found fork point at height {}", bucket_block.height());
-                end_block = Some(bucket_block);
-                break;
+            if let Some(blocks) = blocks {
+                let bucket_block = blocks.into_iter().last().unwrap();
+                let ledger_block = ledger.get_block(bucket_block.height()).await?;
+                if bucket_block.hash() == ledger_block.hash() {
+                    info!("Found fork point at height {}", bucket_block.height());
+                    end_block = Some(bucket_block);
+                    break;
+                }
+                warn!("Hash mismatch at height {}.", bucket_block.height());
             }
-            warn!("Hash mismatch at height {}.", bucket_block.height());
         } else {
             warn!("The chunk at height {start_height} is incomplete ({files:?})");
+            if start_height == 0 && files.blocks {
+                let blocks = blocks_bucket.get_blocks_without_checksum(start_height).await?;
+                ensure_first_chunk_starts_with(blocks.as_deref(), genesis)?;
+            }
         }
         end_height = start_height;
     }
```

**File**: `ledger-distribution/tests/recovery.rs` (modified, +28/-0)
```diff
@@ -175,6 +175,14 @@ async fn sync_repairs_interrupted_and_stale_buckets() {
     blocks_bucket.update_latest_state(&fork[99]).await.unwrap();
     fixture.assert_sync_repairs(case, &bucket, &blocks_bucket).await;
 
+    // The same, after an upload of the first chunk that stopped before its checksum.
+    let case = "rollback to genesis without the first checksum";
+    let (bucket, blocks_bucket) = fixture.bucket("rollback-to-genesis-without-checksum");
+    insert_chunks(&blocks_bucket, &fork[..100]).await;
+    blocks_bucket.update_latest_state(&fork[99]).await.unwrap();
+    bucket.remove("v0/0.50.blocks.sum").await.unwrap();
+    fixture.assert_sync_repairs(case, &bucket, &blocks_bucket).await;
+
     // A stale chunk above a hole, and no chunk that matches the ledger.
     let case = "stale chunk above a hole";
     let (bucket, blocks_bucket) = fixture.bucket("stale-above-hole");
@@ -238,6 +246,18 @@ async fn sync_repairs_interrupted_and_stale_buckets() {
     assert_eq!(blocks_bucket.get_blocks(50).await.unwrap(), other_chain[50..100]);
     assert_eq!(blocks_bucket.get_latest_state().await.unwrap(), LatestState::from_block(&other_chain[99]));
 
+    // The same, when the first chunk is missing its checksum.
+    let (bucket, blocks_bucket) = fixture.bucket("other-bucket-without-checksum");
+    insert_chunks(&blocks_bucket, &other_chain[..100]).await;
+    blocks_bucket.update_latest_state(&other_chain[99]).await.unwrap();
+    bucket.remove("v0/0.50.blocks.sum").await.unwrap();
+    let paths = object_paths(&bucket).await;
+    assert!(fixture.sync(&blocks_bucket).await.is_err());
+    assert_eq!(object_paths(&bucket).await, paths);
+    assert_eq!(blocks_bucket.get_blocks_without_checksum(0).await.unwrap().unwrap(), other_chain[0..50]);
+    assert_eq!(blocks_bucket.get_blocks(50).await.unwrap(), other_chain[50..100]);
+    assert_eq!(blocks_bucket.get_latest_state().await.unwrap(), LatestState::from_block(&other_chain[99]));
+
     // A first chunk that cannot be read, under chunks that do not match, could be of another chain.
     let (bucket, blocks_bucket) = fixture.bucket("first-chunk-unreadable");
     insert_chunks(&blocks_bucket, &fork[..100]).await;
@@ -248,6 +268,14 @@ async fn sync_repairs_interrupted_and_stale_buckets() {
     assert_eq!(blocks_bucket.get_blocks(50).await.unwrap(), fork[50..100]);
     assert_eq!(blocks_bucket.get_latest_state().await.unwrap(), LatestState::from_block(&fork[99]));
 
+    // The same, when the first chunk is also missing its checksum.
+    bucket.remove("v0/0.50.blocks.sum").await.unwrap();
+    let paths = object_paths(&bucket).await;
+    assert!(fixture.sync(&blocks_bucket).await.is_err());
+    assert_eq!(object_paths(&bucket).await, paths);
+    assert_eq!(blocks_bucket.get_blocks(50).await.unwrap(), fork[50..100]);
+    assert_eq!(blocks_bucket.get_latest_state().await.unwrap(), LatestState::from_block(&fork[99]));
+
     // A `.blocks` name that is not a chunk is reported, rather than panicking.
     let (bucket, blocks_bucket) = fixture.synced_bucket("unexpected-name").await;
     bucket.insert_or_update("v0/foo.blocks", b"").await.unwrap();
```

#### Recent Merged Pull Requests:
- **PR #4873** (2026-12-08): Bump crates with security advisories (@aleo-labs-merge-bot[bot])
- **PR #4872** (2026-12-08): Bump snarkVM to aleo-labs-protocol/snarkVM@7624941ee (@aleo-labs-merge-bot[bot])
- **PR #4871** (2026-12-08): Sync the missing previous certificates in the order of the batch header (@cbeck88)
- **PR #4870** (2026-12-07): build(deps): bump http from 1.5.0 to 1.6.0 in the cargo-minor group across 1 directory (@dependabot[bot])
- **PR #4869** (2026-12-07): build(deps): bump the github-actions group with 2 updates (@dependabot[bot])
- **PR #4868** (2026-12-07): Bump snarkVM to aleo-labs-protocol/snarkVM@80bcdd157 (@aleo-labs-merge-bot[bot])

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

## X. Empirical Invariant Guard in README.md

**RULE**:
When implementing operations in `ledger-distribution/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in aleo-labs-protocol/snarkOS. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8d41a4ed`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `ledger-distribution/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
| `GENESIS_PATH` | no | the network's genesis block | File holding the genesis block (as written by `snarkos start --dev`) that the ledger and the bucket must start with |
`round_trip` reads a ledger that another process keeps writing, uploads it to an in-process S3
server, then loads it back with `snarkos-node-cdn`, the client snarkOS nodes sync from the CDN with.
`recovery` sets up the bucket states that an interrupted pass or a rollback of the ledger leaves
behind, and checks that one pass repairs each.
1. Catches up with the node's ledger, and checks its latest block height.
2. Repairs the bucket, so that it holds complete chunks from height 0 that match the ledger:
    - If the bucket goes past the ledger, it is left as it is until the ledger catches up.
    - Looks down from the bucket's highest chunk file for the highest chunk that can be read and matches the ledger.
    - If there are chunks above that one (stale after a rollback of the ledger, or broken), lowers `latest.json` to it. The upload steps below then replace those chunks in place.
    - Uploads again any chunk below it that is missing, or missing either of its files.
    - Fails, and changes nothing, if the ledge
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
| `GENESIS_PATH` | no | the network's genesis block | File holding the genesis block (as written by `snarkos start --dev`) that an empty bucket must start with |
The test reads a ledger that another process keeps writing, uploads it to an in-process S3 server,
then loads it back with `snarkos-node-cdn`, the client snarkOS nodes sync from the CDN with.
1. Catches up with the node's ledger, and checks its latest block height and that of the stored blocks in the bucket.
    - If the ledger is ahead by more than 50 blocks, then continue.
2. Read 50 blocks at a time from the ledger.
3. Upload the 50 blocks and their checksum to the bucket.
4. Fetch the newly uploaded blocks and checksum from the bucket and check that they are equivalent to the ledger's blocks.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8d41a4ed` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
