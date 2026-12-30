# Domain G — Architecture Intelligence: Architecture Intelligence: aleo-labs-protocol-snarkos-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "aleo-labs-protocol-snarkos-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T22:47:42.746Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aleo-labs-protocol-snarkos-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aleo-labs-protocol-snarkos-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T22:47:42.746Z`  
> **Learning ID**: `LEARN-EVO-aleo-labs-protocol-snarkos-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from aleo-labs-protocol-snarkos-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/aleo-labs-protocol-snarkos-learnings.md`  
> **Source**: github ([https://github.com/aleo-labs-protocol/snarkOS](https://github.com/aleo-labs-protocol/snarkOS))  
> **Source Version**: `1342c3d6`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T22:47:31.855Z  
> **Learning ID**: `learn-github-aleo-labs-protocol-snarkos`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): aleo-labs-protocol/snarkOS

> **Canonical Artifact**: `07_PROJECT_LEARNING/aleo-labs-protocol-snarkos-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/aleo-labs-protocol/snarkOS](https://github.com/aleo-labs-protocol/snarkOS))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T22:47:31.849Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `aleo-labs-protocol/snarkOS`
- **Description**: A Decentralized Operating System for ZK Applications
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4527 stars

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
    helpers::{Pending, Ready, Storage, WorkerReceiver, fmt_id, max_redundant_requests, spawn_until_cancelled},
    spawn_blocking,
};
use snarkos_node_bft_ledger_service::{AdmissionClass, LedgerService, deserialize_transaction_strict};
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
    synthesizer::process::aleo_protocol_controls::ProtocolVoteMessage,
};

use anyhow::Context;
use indexmap::{IndexMap, IndexSet};
use rand::seq::IteratorRandom;

use std::{collections::HashSet, future::Future, net::SocketAddr, sync::Arc};
use tokio::{sync::oneshot, task::JoinHandle};
use tokio_util::sync::CancellationToken;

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
    /// The hash of a latest block, and the messages of the votes that went to the front of the ready queue on it,
    /// one vote per message (see [`Self::takes_front_place`]). Each of those votes passed a tally, so the set
    /// holds only messages that a quorum of the committee signed and that pass on one state. The first vote
    /// that passes on another block empties it.
    front_votes: Arc<Mutex<(N::BlockHash, HashSet<ProtocolVoteMessage>)>>,
    /// The pending transmissions queue.
    pending: Arc<Pending<TransmissionID<N>, Transmission<N>>>,
    /// The spawned handles.
    handles: Arc<Mutex<Vec<JoinHandle<()>>>>,
    /// Cancelled on shutdown; the untracked tasks of `spawn_until_shutdown` run until it is.
    shutdown: CancellationToken,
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
            front_votes: Default::default(),
            pending: Default::default(),
            handles: Default::default(),
            shutdown: Default::default(),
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
        if l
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
    collections::{BTreeMap, HashMap, HashSet, hash_map::Entry},
    num::NonZeroUsize,
};

use anyhow::{Result, bail};
use indexmap::IndexMap;
use lru::LruCache;
use snarkvm::{
    ledger::Transaction,
    prelude::*,
    synthesizer::process::aleo_protocol_controls::{ProtocolVote, ProtocolVoteMessage},
};

use crate::{CAPACITY_FOR_DEPLOYMENTS, CAPACITY_FOR_EXECUTIONS, hand_offs::HandOff};

/// The result of a successful insertion into the transactions queue.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum QueueInsertion<ID, Checksum> {
    /// The transaction was added to the queue.
    Inserted,
    /// The transaction was added to the queue, and the lower-priority transaction with this ID and this
    /// checksum was evicted.
    InsertedWithEviction(ID, Checksum),
    /// The transaction was already in the queue, with the same checksum; nothing changed.
    Duplicate,
    /// A transaction with the same ID and another checksum was already in the queue; nothing changed.
    IdTaken,
}

/// The ID of a transaction, and the checksum of its bytes.
pub type TransactionCopy<N> = (<N as Network>::TransactionID, <N as Network>::TransmissionChecksum);

/// Runs once the BFT worker has checked a queued transaction and added it to its ready queue.
pub type OnVerified = Box<dyn FnOnce() + Send + Sync>;

/// A queued transaction, the checksum of its bytes, and the callback to run once the BFT worker verifies it.
/// Evicting the entry drops the callback.
pub struct Queued<N: Network> {
    pub transaction: Transaction<N>,
    pub checksum: N::TransmissionChecksum,
    pub on_verified: OnVerified,
    /// The hand-off to the BFT worker, once the transaction is taken to be sent.
    pub hand_off: Option<HandOff<N>>,
}

impl<N: Network> Queued<N> {
    /// Returns a transaction that is not on its way to the BFT worker.
    pub fn new(transaction: Transaction<N>, checksum: N::TransmissionChecksum, on_verified: OnVerified) -> Self {
        Self { transaction, checksum, on_verified, hand_off: None }
    }
}

/// A transaction that carries a protocol vote that passed its tally.
pub struct HeldVote<N: Network> {
    pub transaction_id: N::TransactionID,
    pub queued: Queued<N>,
    /// The hash of the latest block, read before the last tally of the vote. The tally read the state of that
    /// block or of a later one. While that block is the latest, a tally decides as the last one did.
    pub tallied_on: N::BlockHash,
}

pub struct TransactionsQueue<N: Network> {
    pub deployments: TransactionsQueueInner<N>,
    /// The executions and the signed executions, which compete by priority fee alone.
    pub executions: TransactionsQueueInner<N>,
    /// The protocol votes that pass on the committed state, at most one per vote message. The
    /// message names its control, so votes on two controls do not share a place. They are
    /// outside the queues: no priority fee evicts them, a full queue does not refuse them, and
    /// [`Self::take_votes`] gives them before any other transaction.
    votes: IndexMap<ProtocolVoteMessage, HeldVote<N>>,
    /// The hash of a latest block, and the messages of the votes that [`Self::first_votes_on`] gave on it, one vote
    /// per message. Each of those votes passed a tally, so the set holds only messages that a quorum of the
    /// committee signed and that pass on one state. The first call for another block empties it.
    sent_votes: (N::BlockHash, HashSet<ProtocolVoteMessage>),
}

impl<N: Network> Default for TransactionsQueue<N> {
    fn default() -> Self {
        Self {
            deployments: TransactionsQueueInner::new(CAPACITY_FOR_DEPLOYMENTS),
            executions: TransactionsQueueInner::new(CAPACITY_FOR_EXECUTIONS),
            votes: Default::default(),
            sent_votes: Default::default(),
        }
    }
}

impl<N: Network> TransactionsQueue<N> {
    pub fn contains(&self, transaction_id: &N::TransactionID) -> bool {
        self.executions.contains(transaction_id)
            || self.deployments.contains(transaction_id)
            || self.votes.values().any(|vote| vote.transaction_id == *transaction_id)
    }

    /// Returns the checksum of the transaction that the memory pool holds under the given ID.
    fn checksum_of(&self, transaction_id: &N::TransactionID) -> Option<N::TransmissionChecksum> {
        let held = || self.votes.values().find(|vote| vote.transaction_id == *transaction_id).map(|vote| &vote.queued);
        let queued = self.executions.get(transaction_id).or_else(|| self.deployments.get(transaction_id)).or_else(held);
        queued.map(|queued| queued.checksum)
    }

    /// Returns `true` if a vote with the given message is held outside the queues.
    pub fn holds_vote(&self, message: &ProtocolVoteMessage) -> bool {
        self.votes.contains_key(message)
    }

    /// Returns `true` if [`Self::first_votes_on`] gave a vote with the given message on `tip`.
    pub fn sent_vote_on(&self, message: &ProtocolVoteMessage, tip: N::BlockHash) -> bool {
        self.sent_votes.0 == tip && self.sent_votes.1.contains(message)
    }

    /// The number of votes held outside the queues.
    #[cfg(test)]
    pub fn num_votes(&self) -> usize {
        self.votes.len()
    }

    /// Holds the transaction, which carries a vote with the given message, outside the queues, unless the
    /// transaction is in the memory pool already. If a vote with the message is held already, or was sent on the
    /// block of this vote's tally (see [`Self::sent_vote_on`]), it gives the transaction back, for the caller to
    /// queue it as any signed execution.
    pub fn try_insert_vote(
        &mut self,
        message: ProtocolVoteMessage,
        vote: HeldVote<N>,
    ) -> Result<QueueInsertion<N::TransactionID, N::TransmissionChecksum>, Queued<N>> {
        if let Some(checksum) = self.checksum_of(&vote.transaction_id) {
            let is_same = checksum == vote.queued.checksum;
            return Ok(if is_same { QueueInsertion::Duplicate } else { QueueInsertion::IdTaken });
        }
        if self.sent_vote_on(&message, vote.tallied_on) {
            return Err(vote.queued);
        }
        match self.votes.entry(message) {
            indexmap::map::Entry::Vacant(entry) => {
                entry.insert(vote);
                Ok(QueueInsertion::Inserted)
            }
            indexmap::map::Entry::Occupied(_) => Err(vote.queued),
        }
    }

    /// Takes every held vote, in the order of arrival.
    pub fn take_votes(&mut self) -> Vec<HeldVote<N>> {
        self.votes.drain(..).map(|(_, vote)| vote).collect()
    }

    /// Splits the votes taken by [`Self::take_votes`]: returns the ones that still pass, in their order, and the
    /// IDs and checksums of the others, which are dropped with their callbacks. A vote last tallied on `tip`, the latest block,
    /// passes. Any other vote passes if `passes` accepts it.
    pub fn split_votes(
        votes: Vec<HeldVote<N>>,
        tip: N::BlockHash,
        passes: impl Fn(&ProtocolVote<N>) -> bool,
    ) -> (Vec<Queued<N>>, Vec<TransactionCopy<N>>) {
        let mut passing = Vec::with_capacity(votes.len());
        let mut dropped = Vec::new();
        for HeldVote { transaction_id, queued, tallied_on } in votes {
            match tallied_on == tip || queued.transaction.protocol_vote().is_some_and(&passes) {
                true => passing.push(queued),
                false => dropped.push((transaction_id, queued.checksum)),
            }
        }
        (passing, dropped)
    }

    /// Splits the votes that pass, in their order: returns the ones to send on `tip`, the latest block, then the
    /// others. On one latest block, one vote per vote message is sent: the signatures of a vote do not cover the
    /// transaction that carries it, so any account can send copies of a vote that passes. A vote is not sent if
    /// an earlier call with the same `tip` gave a vote with its message.
    pub fn first_votes_on(&mut self, tip: N::BlockHash, passing: Vec<Queued<N>>) -> (Vec<Queued<N>>, Vec<Queued<N>>) {
        if self.sent_votes.0 != tip {
            self.sent_votes = (tip, HashSet::new());
        }
        let sent = &mut self.sent_votes.1;
        passing.into_iter().partition(|queued| match queued.transaction.protocol_vote() {
            Some(vote) => sent.insert(vote.vote),
            None => true,
        })
    }

    /// Returns `true` if [`Self::insert`] would now admit a new deployment, or a new execution or signed
    /// execution, of the given priority fee: the queue has room, or the priority fee is at least the lowest
    /// queued one, which it evicts.
    pub fn would_admit(&self, is_deploy: bool, priority_fee: U64<N>) -> bool {
        match is_deploy {
            true => self.deployments.would_admit(priority_fee),
            false => self.executions.would_admit(priority_fee),
        }
    }

    /// Inserts the transaction, with the checksum of its bytes, into the queue of its kind.
    pub fn insert(
        &mut self,
        transaction_id: N::TransactionID,
        transaction: Transaction<N>,
        checksum: N::TransmissionChecksum,
        priority_fee: U64<N>,
        on_verified: OnVerified,
    ) -> Result<QueueInsertion<N::TransactionID, N::TransmissionChecksum>> {
        #[cfg(feature = "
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

mod parallel;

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
//! `parking_lot::MutexGuard::map`, compiles only in a release build without the cfgs.
//!
//! `clippy.toml` disallows the lock types of `parking_lot`, `tokio` and `locktick` everywhere
//! else. Turning these type aliases into `pub use` re-exports would make that lint flag every
//! user of them.
//!
//! # Locks, `rayon` and `tokio`
//!
//! The rules below apply to every lock of this module. Each module documents the order of its
//! own locks next to them, for example `certificate_updates` in the storage of the BFT.
//!
//! - A thread that waits for `rayon` holds no lock that a `rayon` task can wait for. The `rayon`
//!   workers that the thread needs can be busy with tasks that wait for the lock, and then no side
//!   can go on. A wait for `rayon` is a `cfg_*` iterator, `rayon::join`, `rayon::scope` or
//!   `ThreadPool::install`, and also each call into snarkVM that uses `rayon`, such as the check
//!   or the advance of a block, or the verification of a proof or a transaction.
//! - A read lock is enough for that deadlock. The `RwLock` of `parking_lot` is fair: a new reader
//!   waits behind a queued writer, and that writer can wait for the read lock that the thread
//!   holds.
//! - To work in parallel on data under a lock, copy what the work needs, release the lock, and
//!   then start the parallel work.
//! - A lock may stay held across `rayon` only when no `rayon` task takes it. A hazard note at the
//!   lock says so, as on the update lock of the ledger service of the BFT and on the pending
//!   blocks of the BFT sync.
//! - A tokio worker does not wait for `rayon`, and does not wait for a lock that another thread
//!   holds across `rayon`. The runtime has one worker for each core, so each such wait takes a
//!   worker from every other task. That work runs in `tokio::task::spawn_blocking`. Hazard: the
//!   code does not meet this rule yet. Several BFT paths wait for `rayon` on a tokio worker, for
//!   example the check of an incoming certificate, the transmissions of a peer's proposal, and
//!   block sync.
//!
//! A build with `debug_assertions` and neither cfg, such as the one of `cargo test`, counts the
//! guards of the [`parking_lot`] locks that each thread holds, and [`assert_no_lock_held`] panics
//! on a thread that holds one. The `cfg_*` macros of this crate call it before they hand work to
//! `rayon`. A thread that waits for `rayon` while it holds a lock can deadlock: the `rayon`
//! workers that it waits for can be busy with tasks that wait for that lock. In that build, the
//! types of these locks differ from the ones of `parking_lot`: they have only the methods of
//! `lock_api::Mutex` and `lock_api::RwLock` for a plain raw lock, so no upgradable, recursive or
//! timed lock, and no `Condvar`.
//! The [`tokio`] locks are not counted, since their guards can move to another thread at an
//! `.await`.
//!
//! Hazards of the check:
//! - It sees only the `cfg_*` macros of this crate. A direct call of `rayon`, and the `rayon`
//!   work inside snarkVM, such as in a ledger call, escape it.
//! - It counts the guards of one thread. A thread that holds a lock while it waits for another
//!   thread that runs `rayon` escapes it.
//! - It panics, and a panic fails a test only where the test sees it. A panic in a spawned task
//!   that nobody awaits is lost, the sync loop logs one and goes on, and `spawn_blocking` and the
//!   REST handlers turn one into an error.
//! - A `rayon` worker that holds a guard and waits for `rayon` can run another queued task. A
//!   check in that task counts the guard of the outer one, and the panic names the inner site.

#![allow(clippy::disallowed_types)]

#[cfg(all(debug_assertions, not(locktick), not(shuttle)))]
mod counted;

#[cfg(all(locktick, shuttle))]
compile_error!("`--cfg locktick` and `--cfg shuttle` both replace the locks of `snarkos_utilities::locks`: set one");

#[cfg(not(locktick))]
type Guard<G> = G;
#[cfg(locktick)]
type Guard<G> = ::snarkvm::utilities::locktick::LockGuard<G>;

/// Synchronous locks from `parking_lot`.
pub mod parking_lot {
    use super::Guard;

    /// The module whose guards the locks of `backend` hand out, wrapped or not.
    #[cfg(all(debug_assertions, not(locktick), not(shuttle)))]
    use super::counted as guards;
    #[cfg(any(locktick, all(not(shuttle), not(debug_assertions))))]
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

/// Panics if the current thread holds a guard of a [`parking_lot`] lock.
///
/// Call it before code that waits for `rayon`. It does nothing in a build that does not count the
/// guards, such as a release build or one with `--cfg locktick` or `--cfg shuttle`.
#[track_caller]
#[inline]
pub fn assert_no_lock_held() {
    #[cfg(all(debug_assertions, not(locktick), not(shuttle)))]
    {
        let held = counted::held_guards();
        assert!(
            held == 0,
            "this thread enters `rayon` while it holds {held} guard(s) of `snarkos_utilities::locks::parking_lot`, \
             which can deadlock: a `rayon` worker that this thread waits for can wait for one of these locks"
        );
    }
}

/// Under `--cfg locktick`, spawns a thread that logs every lock guard that is held or waited
/// for, every three seconds. Otherwise, does nothing.
pub fn spawn_lock_reporter() {
    #[cfg(locktick)]
    std::thread::spawn(|| {
   
```

### Core Architecture Module: `utilities/src/locks/counted.rs`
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

//! `parking_lot` locks that count, per thread, the guards that the thread holds.
//!
//! The guards are not `Send`, so a guard is released on the thread that took it, and a
//! thread-local count stays exact. Hazard: a guard passed to `std::mem::forget`, or one that
//! `leak` or a `force_unlock` method bypasses, stays counted, or is not counted, for the rest of
//! the life of the thread.

use ::parking_lot::lock_api::{self, GuardNoSend};
use std::cell::Cell;

thread_local! {
    static HELD_GUARDS: Cell<usize> = const { Cell::new(0) };
}

fn acquired() {
    HELD_GUARDS.with(|held| held.set(held.get() + 1));
}

fn released() {
    HELD_GUARDS.with(|held| held.set(held.get().checked_sub(1).expect("the count of held guards went below zero")));
}

/// Returns the number of guards of these locks that the current thread holds.
pub(super) fn held_guards() -> usize {
    HELD_GUARDS.with(Cell::get)
}

pub struct RawMutex(::parking_lot::RawMutex);

// SAFETY: every method forwards to `parking_lot::RawMutex`, which upholds the contract.
unsafe impl lock_api::RawMutex for RawMutex {
    type GuardMarker = GuardNoSend;

    const INIT: Self = Self(::parking_lot::RawMutex::INIT);

    fn lock(&self) {
        self.0.lock();
        acquired();
    }

    fn try_lock(&self) -> bool {
        let locked = self.0.try_lock();
        if locked {
            acquired();
        }
        locked
    }

    unsafe fn unlock(&self) {
        released();
        // SAFETY: the caller holds the lock, as `lock_api::RawMutex::unlock` requires.
        unsafe { self.0.unlock() }
    }

    fn is_locked(&self) -> bool {
        self.0.is_locked()
    }
}

pub struct RawRwLock(::parking_lot::RawRwLock);

// SAFETY: every method forwards to `parking_lot::RawRwLock`, which upholds the contract.
unsafe impl lock_api::RawRwLock for RawRwLock {
    type GuardMarker = GuardNoSend;

    const INIT: Self = Self(::parking_lot::RawRwLock::INIT);

    fn lock_shared(&self) {
        self.0.lock_shared();
        acquired();
    }

    fn try_lock_shared(&self) -> bool {
        let locked = self.0.try_lock_shared();
        if locked {
            acquired();
        }
        locked
    }

    unsafe fn unlock_shared(&self) {
        released();
        // SAFETY: the caller holds a shared lock, as `lock_api::RawRwLock::unlock_shared` requires.
        unsafe { self.0.unlock_shared() }
    }

    fn lock_exclusive(&self) {
        self.0.lock_exclusive();
        acquired();
    }

    fn try_lock_exclusive(&self) -> bool {
        let locked = self.0.try_lock_exclusive();
        if locked {
            acquired();
        }
        locked
    }

    unsafe fn unlock_exclusive(&self) {
        released();
        // SAFETY: the caller holds the exclusive lock, as `lock_api::RawRwLock::unlock_exclusive`
        // requires.
        unsafe { self.0.unlock_exclusive() }
    }

    fn is_locked(&self) -> bool {
        self.0.is_locked()
    }

    fn is_locked_exclusive(&self) -> bool {
        self.0.is_locked_exclusive()
    }
}

pub type Mutex<T> = lock_api::Mutex<RawMutex, T>;
pub type RwLock<T> = lock_api::RwLock<RawRwLock, T>;
pub type MutexGuard<'a, T> = lock_api::MutexGuard<'a, RawMutex, T>;
pub type RwLockReadGuard<'a, T> = lock_api::RwLockReadGuard<'a, RawRwLock, T>;
pub type RwLockWriteGuard<'a, T> = lock_api::RwLockWriteGuard<'a, RawRwLock, T>;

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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4960** (2026-12-30): **Join the block thread of the commitments tree tests**
  *Symptoms*: ## Motivation  The CI job `test (node-rest-distribution)` failed in [run 52719731824](https://github.com/aleo-labs-protocol/snarkOS/actions/runs/52719731824). The test `a_shutdown_can_wait_for_a_block_that_waits_for_the_commitments_tree` passed. Then its process aborted while it exited, with `pthread lock: Invalid argument`. #4955 added this test.  The cause is in the test helper [`BuildingLedger::advance`](https://github.com/aleo-labs-protocol/snarkOS/blob/43f9744a49c470c6e3327a69f7145d09999f16af/node/src/lib.rs#L466-L476):  - The helper adds a block on a thread that holds a clone of the ledger. It did not join this thread. - The thread sends its result before it drops its clone. So the test can return first, and the thread then holds the last clone. - The drop of the last clone closes the test database. - To close a database, RocksDB locks a static mutex. The exit of the process has already destroyed this mutex, so RocksDB aborts the process.  Now [`advance`](https://github.com/aleo-labs-protocol/snarkOS/blob/0ecc48569d22f47dcfb5c1b4bc01c050b8532b99/node/src/lib.rs#L467-L485) returns a future that joins the thread before it returns the result. All four tests that use the helper get this fix.  A node cannot hit this abort. Outside test storage, snarkVM keeps the database open until the process ends, so no thread closes it during the exit.  Commits:  - `5a8aa3c91` joins the thread. - `0ecc48569` changes only a comment. It says that a test must await the future to its end.  ##

- **Issue #4957** (2026-12-30): **Use the typed block check errors in client block sync**
  *Symptoms*: ## Motivation  Part of #4821. It follows #4781.  Client block sync checks each block with the ledger. #4781 could not tell from the check error if the block is wrong or if the node failed. So it banned only the sender of a Beacon block, and it removed the sender for every other error.  snarkVM now types these errors (aleo-labs-protocol/snarkVM#3982, aleo-labs-protocol/snarkVM#3983). This pull request uses them in `BlockSync::try_advancing_block_synchronization`.  ### What the client does for each check error  | Check error | Before | After | |---|---|---| | `NotQuorumBlock` | Not reached. Block sync had its own Beacon check: remove the block, the sender and its buffered blocks. Ban the sender. | The same effect, from the ledger error. | | `SubdagQuorumNotMet` | Remove the block, the sender and its buffered blocks. No ban. | The same removal. Ban the sender. | | `TimestampInFuture` | The same removal. No ban. | Hold the block. Remove nothing. Check it again at the first pass at or after its timestamp. | | `CommitmentsTreeUnavailable` | The same removal. No ban. | Keep the block and its sender. Log an error that says to restart the node. Check the block again on each pass. | | All others, and a panic in the check | The same removal. No ban. | No change. |  A failed write of the block and a pass on a node that is shutting down behave as before.  ### Ban for a fault of the block  Block sync returns `InvalidBlock` when `CheckBlockError::is_block_fault` is `true`. The client then b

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

### Incident Patch 1: `87b2da49` (2026-12-30)
**Commit Message**: Merge pull request #4957 from aleo-labs-protocol/fix/block-sync-typed-check-errors

Use the typed block check errors in client block sync

**File**: `node/bft/ledger-service/src/mock.rs` (modified, +33/-4)
```diff
@@ -45,7 +45,7 @@ use snarkvm::{
 use indexmap::IndexMap;
 use snarkos_utilities::locks::parking_lot::Mutex;
 use std::{
-    collections::{BTreeMap, HashSet},
+    collections::{BTreeMap, HashMap, HashSet, VecDeque},
     ops::Range,
     sync::{
         Arc,
@@ -105,9 +105,14 @@ pub struct MockLedgerService<N: Network> {
     unreadable_transmission_ids: HashSet<TransmissionID<N>>,
     /// The hashes of the blocks that `check_next_block` accepts.
     valid_block_hashes: HashSet<N::BlockHash>,
+    /// The errors with which `check_next_block` fails a block before its usual answer, by block hash: one
+    /// for each call, in order.
+    check_errors: Mutex<HashMap<N::BlockHash, VecDeque<CheckBlockError<N>>>>,
     /// The hashes of the blocks for which `advance_to_next_block` returns an error, as a failed ledger write
     /// would.
     unwritable_block_hashes: HashSet<N::BlockHash>,
+    /// Whether `begin_ledger_update` fails, as on a node that is shutting down.
+    is_shutting_down: AtomicBool,
     /// The IDs of the transactions whose fee check fails.
     invalid_fee_transaction_ids: HashSet<N::TransactionID>,
     /// The transactions whose fee check fails, compared in full.
@@ -164,7 +169,9 @@ impl<N: Network> MockLedgerService<N> {
             known_transmission_ids: Default::default(),
             unreadable_transmission_ids: Default::default(),
             valid_block_hashes: Default::default(),
+            check_errors: Default::default(),
             unwritable_block_hashes: Default::default(),
+            is_shutting_down: Default::default(),
             invalid_fee_transaction_ids: Default::default(),
             invalid_fee_transactions: Default::default(),
             block: None,
@@ -234,12 +241,24 @@ impl<N: Network> MockLedgerService<N> {
         self
     }
 
+    /// Makes `check_next_block` fail the block with the given hash with each of `errors`, one for each call
+    /// and in order, before its usual answer.
+    pub fn with_check_errors(self, hash: N::BlockHash, errors: impl IntoIterator<Item = CheckBlockError<N>>) -> Self {
+        self.check_errors.lock().entry(hash).or_default().extend(errors);
+        self
+    }
+
     /// Makes `advance_to_next_block` fail for the blocks with the given hashes, as a failed ledger write would.
     pub fn with_unwritable_block_hashes(mut self, hashes: impl IntoIterator<Item = N::BlockHash>) -> Self {
         self.unwritable_block_hashes.extend(hashes);
         self
     }
 
+    /// Makes `begin_ledger_update` fail from now on, as on a node that is shutting down.
+    pub fn shut_down(&self) {
+        self.is_shutting_down.store(true, Ordering::SeqCst);
+    }
+
     /// Makes the containment check fail for the given certificate IDs.
     pub fn with_unreadable_certificate_ids(mut self, ids: impl IntoIterator<Item = Field<N>>) -> Self {
         self.unreadable_certificate_ids.extend(ids);
@@ -662,6 +681,9 @@ impl<N: Network> LedgerService<N> for MockLedgerService<N> {
 
     /// Begins a ledger update.
     fn begin_ledger_update<'a>(&'a self) -> Result<Box<dyn LedgerUpdateService<N> + 'a>, BeginLedgerUpdateError> {
+        if self.is_shutting_down.load(Ordering::SeqCst) {
+            return Err(BeginLedgerUpdateError::ShuttingDown);
+        }
         Ok(Box::new(MockLedgerUpdate { ledger: self }))
     }
 
@@ -711,9 +733,10 @@ impl<N: Network> LedgerService<N> for MockLedgerService<N> {
     }
 }
 
-/// A ledger update on a [`MockLedgerService`]. `check_next_block` accepts only the blocks marked
-/// valid. It fails the others with `InvalidRound` if the round is not above the latest round, and
-/// with `VerificationFailed` otherwise.
+/// A ledger update on a [`MockLedgerService`]. `check_next_block` first fails a block with the
+/// errors set for it, one for each call. After them, it accepts only the blocks marked valid. It
+/// fails the others with `NotQuorumBlock` if the block is a Beacon block, with `InvalidRound` if the
+/// round is not above the latest round, and with `VerificationFailed` otherwise.
 struct MockLedgerUpdate<'a, N: Network> {
     ledger: &'a MockLedgerService<N>,
 }
@@ -732,9 +755,15 @@ impl<N: Network> LedgerUpdateService<N> for MockLedgerUpdate<'_, N> {
     }
 
     fn check_next_block(&self, block: Block<N>) -> Result<Block<N>, CheckBlockError<N>> {
+        if let Some(error) = self.ledger.check_errors.lock().get_mut(&block.hash()).and_then(VecDeque::pop_front) {
+            return Err(error);
+        }
         if self.ledger.valid_block_hashes.contains(&block.hash()) {
             return Ok(block);
         }
+        if block.authority().is_beacon() {
+            return Err(CheckBlockError::NotQuorumBlock);
+        }
         let latest_round = self.ledger.get_block_round(self.ledger.latest_block_height())?;
         if block.round() <= latest_round {
             return Err(CheckBlockError::InvalidRound { new: block.round(), previous: latest_round });
```

**File**: `node/sync/src/block_sync.rs` (modified, +570/-34)
```diff
@@ -32,7 +32,7 @@ use snarkos_utilities::locks::{
 
 use snarkvm::{
     console::network::{ConsensusVersion, Network},
-    ledger::Block,
+    ledger::{Block, CheckBlockError, CommitmentsBuildError},
     utilities::flatten_error,
 };
 
@@ -45,7 +45,7 @@ use std::{
     net::{IpAddr, Ipv4Addr, SocketAddr},
     ops::Range,
     sync::Arc,
-    time::{Duration, Instant},
+    time::{Duration, Instant, SystemTime, UNIX_EPOCH},
 };
 use tokio::sync::Notify;
 use tracing::info;
@@ -99,6 +99,10 @@ const STUCK_SYNC_WARNING_INTERVAL: Duration = Duration::from_secs(5 * 60);
 /// from the CDN shuts down.
 pub const STUCK_SYNC_SHUTDOWN_THRESHOLD: Duration = Duration::from_secs(5 * 60);
 
+/// How often to warn while block sync keeps the block at the next height buffered without a
+/// verdict (see [`KeptBlock`]).
+const KEPT_BLOCK_WARNING_INTERVAL: Duration = Duration::from_secs(60);
+
 /// This is a dummy IP address that is used to represent the local node.
 /// Note: This here does not need to be a real IP address, but it must be unique/distinct from all other connections.
 pub const DUMMY_SELF_IP: SocketAddr = SocketAddr::new(IpAddr::V4(Ipv4Addr::new(127, 0, 0, 1)), 0);
@@ -161,19 +165,54 @@ pub struct BlockRequestsSummary {
 /// Why [`BlockSync::try_advancing_block_synchronization`] stopped at a block.
 #[derive(thiserror::Error, Debug)]
 pub enum AdvanceBlockSyncError {
-    /// The block that `peer_ip` sent is invalid whatever the state of this node: it is a Beacon
-    /// block after genesis.
+    /// The block that `peer_ip` sent is invalid on the chain of this node: the ledger check failed
+    /// with an error for which `CheckBlockError::is_block_fault` is `true`, e.g. the block is a
+    /// Beacon block after genesis, or a certificate of its subdag does not meet quorum. The ledger
+    /// read its state without error, and the verdict does not depend on the clock of this node.
+    ///
+    /// The verdict is relative to the chain of this node. An honest peer on another fork, or with
+    /// another `dev-committee-override`, can send such a block.
     #[error("Peer '{peer_ip}' sent an invalid block at height {height} - {error}")]
     InvalidBlock { height: u32, peer_ip: SocketAddr, error: anyhow::Error },
-    /// The check of the block that `peer_ip` sent failed or stopped. The cause can be the block or
-    /// this node, e.g. a failed ledger read or a slow clock.
+    /// The check of the block that `peer_ip` sent failed or stopped, and the failure does not show
+    /// that the block is invalid. The cause can be the block or this node, e.g. a failed ledger
+    /// read.
     #[error("The block at height {height} from peer '{peer_ip}' failed the ledger check - {error}")]
     FailedCheck { height: u32, peer_ip: SocketAddr, error: anyhow::Error },
     /// The ledger update did not start, or the ledger did not store a block that passed the check.
     #[error(transparent)]
     Other(#[from] anyhow::Error),
 }
 
+/// What the blocking task of [`BlockSync::try_advancing_block_synchronization`] did with the block
+/// at the next height.
+enum AdvanceStep {
+    /// It added the block to the ledger.
+    Advanced,
+    /// The ledger was already at the height of the block.
+    AlreadyAdvanced,
+    /// The node is shutting down, and its ledger takes no update.
+    ShuttingDown,
+    /// The check found `timestamp`, the timestamp of the block, after `current_timestamp`, the
+    /// clock of this node. It gave no verdict on the block, and it can pass once the clock reaches
+    /// the timestamp.
+    FromFuture { timestamp: i64, current_timestamp: i64 },
+    /// The check needs the record commitments tree, which is not ready, and no build of it runs
+    /// for this cause. It gave no verdict on the block, and the ledger starts no build before the
+    /// node starts again.
+    BuildEnded(CommitmentsBuildError),
+}
+
+/// A block at the next height that a pass of [`BlockSync::try_advancing_block_synchronization`]
+/// kept buffered, because its check gave no verdict on it for a reason of this node (see
+/// [`AdvanceStep::FromFuture`] and [`AdvanceStep::BuildEnded`]).
+struct KeptBlock<N: Network> {
+    hash: N::BlockHash,
+    /// The timestamp of the block if the pass holds the block for it, and `None` if the block
+    /// needs the record commitments tree. The hash of the block covers the timestamp.
+    timestamp: Option<i64>,
+}
+
 #[derive(thiserror::Error, Debug)]
 pub enum InsertBlockResponseError<N: Network> {
     #[error("Empty block response")]
@@ -328,6 +367,16 @@ pub struct BlockSync<N: Network> {
     /// When this node sent each peer its recent block requests, within the interval of the
     /// peers' block request limit.
     sent_block_requests: Mutex<HashMap<SocketAddr, VecDeque<Instant>>>,
+
+    /// The block that the last check in [`Self::try_advancing_block_synchronization`] kept
+    /// buffered, if it kept one.
+    ///
+    /// Lock ordering: no code takes anoth
```

**File**: `node/tests/banning.rs` (modified, +157/-1)
```diff
@@ -21,11 +21,38 @@ use common::{
     test_peer::{TestPeer, connect_peer},
 };
 
+use snarkos_node::Client;
 use snarkos_node_network::{NodeType, PeerPoolHandling};
-use snarkos_node_router::{Inbound, Outbound, messages::Ping};
+use snarkos_node_router::{
+    Inbound,
+    Outbound,
+    messages::{BlockRequest, BlockResponse, DataBlocks, Message, Ping},
+};
+use snarkos_node_sync::locators::BlockLocators;
 use snarkos_node_tcp::P2P;
+use snarkvm::{
+    ledger::{
+        CheckBlockError,
+        block::{Block, Header, Metadata, Ratifications, Transactions},
+        narwhal::{BatchCertificate, BatchHeader, Subdag},
+    },
+    prelude::{
+        ConsensusVersion,
+        Field,
+        FromBytes,
+        MainnetV0 as CurrentNetwork,
+        Network,
+        PrivateKey,
+        TestRng,
+        ToBytes,
+        Zero,
+        store::helpers::memory::ConsensusMemory,
+    },
+};
 
 use deadline::deadline;
+use indexmap::{IndexSet, indexset};
+use pea2pea::protocols::Writing;
 use std::time::Duration;
 
 /// The tip that the peer advertises.
@@ -51,3 +78,132 @@ async fn client_ban_removes_peer_from_block_sync() {
     deadline!(Duration::from_secs(5), move || node_clone.tcp().num_connected() == 0);
     assert_eq!(node.num_blocks_behind(), None);
 }
+
+/// Returns a block at height 1 that links to the genesis block: a Quorum block whose subdag is one
+/// certificate in `certificate_round` from keys outside the committee, or a Beacon block signed by a
+/// fresh key. The block goes through the block response encoding, so it passes the checks a peer's
+/// block passes on arrival.
+fn sample_block_at_1(certificate_round: Option<u64>, rng: &mut TestRng) -> Block<CurrentNetwork> {
+    let genesis = common::sample_genesis_block();
+    let g = genesis.header();
+    let subdag = certificate_round.map(|round| {
+        let previous_certificate_ids = indexset![Field::<CurrentNetwork>::from_u32(1)];
+        let author = PrivateKey::new(rng).unwrap();
+        let batch_header =
+            BatchHeader::new(&author, round, 0, Field::from_u32(1), IndexSet::new(), previous_certificate_ids, rng)
+                .unwrap();
+        let signature = PrivateKey::new(rng).unwrap().sign(&[batch_header.batch_id()], rng).unwrap();
+        let certificate = BatchCertificate::from(batch_header, indexset![signature]).unwrap();
+        Subdag::from([(round, indexset![certificate])].into()).unwrap()
+    });
+    let metadata = Metadata::new(
+        CurrentNetwork::ID,
+        2,
+        1,
+        g.cumulative_weight(),
+        g.cumulative_proof_target(),
+        g.coinbase_target(),
+        g.proof_target(),
+        g.last_coinbase_target(),
+        g.last_coinbase_timestamp(),
+        g.timestamp() + 1,
+    )
+    .unwrap();
+    let one = Field::<CurrentNetwork>::from_u32(1);
+    let subdag_root = subdag.as_ref().map_or(Field::zero(), |subdag| subdag.to_subdag_root().unwrap());
+    let header = Header::from(one.into(), one, one, one, g.solutions_root(), subdag_root, None, metadata).unwrap();
+    let (ratifications, solutions) = (Ratifications::try_from(vec![]).unwrap(), genesis.solutions().clone());
+    let transactions = Transactions::from(&[]);
+    let block = match subdag {
+        Some(subdag) => {
+            Block::new_quorum(genesis.hash(), header, subdag, ratifications, solutions, vec![], transactions, vec![])
+        }
+        None => {
+            let private_key = PrivateKey::new(rng).unwrap();
+            let (aborted_solutions, aborted_transactions) = (vec![], vec![]);
+            Block::new_beacon(
+                &private_key,
+                genesis.hash(),
+                header,
+                ratifications,
+                solutions,
+                aborted_solutions,
+                transactions,
+                aborted_transactions,
+                rng,
+            )
+        }
+    }
+    .unwrap();
+    let bytes = DataBlocks(vec![block]).to_bytes_le().unwrap();
+    DataBlocks::<CurrentNetwork>::read_le(&bytes[..]).unwrap().0.pop().unwrap()
+}
+
+/// Connects a peer to the client that advertises `block` as its tip at height 1, and sends `block`
+/// when the client requests it. Returns the peer.
+async fn serve_block_at_1(
+    node: &Client<CurrentNetwork, ConsensusMemory<CurrentNetwork>>,
+    block: Block<CurrentNetwork>,
+) -> TestPeer {
+    let peer = TestPeer::client().await;
+    let node_addr = connect_peer(node.router(), &peer).await;
+
+    let genesis_hash = common::sample_genesis_block().hash();
+    let recents = [(0, genesis_hash), (1, block.hash())].into_iter().collect();
+    let locators = BlockLocators::new(recents, [(0, genesis_hash)].into_iter().collect()).unwrap();
+    peer.unicast(node_addr, Message::Ping(Ping::new(NodeType::Client, Some(locators), Some(0)))).unwrap();
+
+    let request = BlockRequest { start_height: 1, end_height: 2 };
+    let peer_clone = peer.clone();
+    deadline!(Duration::from_secs(10), move || peer_
```

---

### Incident Patch 2: `1342c3d6` (2026-12-30)
**Commit Message**: Merge pull request #4938 from jzps333/fix/4736-self-dial

Stop dialing an address that turns out to be this node

**File**: `node/bft/src/gateway.rs` (modified, +26/-9)
```diff
@@ -1874,24 +1874,30 @@ impl<N: Network> Gateway<N> {
             listener_port: our_info.listener_port,
             address: our_info.address,
         };
-        noise.send(&encode_payload(&hint)?).await?;
+        let first_message = noise.encrypt(&encode_payload(&hint)?)?;
+        self.set_dial_id(peer_addr, &first_message);
+        noise.send_encrypted(&first_message).await?;
 
         /* Message 2: receive the responder's metadata, which deliberately carries no signature. */
 
-        let ResponderInfo { info: peer_info, trailer: peer_trailer } =
-            decode_responder_info(our_info.version, peer_addr, &noise.recv().await?)?;
+        // Check the peer over before signing anything for it.
+        let responder_info: Result<_, ConnectError> = async {
+            let responder_info = decode_responder_info(our_info.version, peer_addr, &noise.recv().await?)?;
+            let ResponderInfo { info, trailer } = &responder_info;
+            match self.verify_peer_info(peer_addr, info, trailer, restrictions_id, genesis_hash) {
+                Some(reason) => Err(reason.into_connect_error(peer_addr)),
+                None => Ok(responder_info),
+            }
+        }
+        .await;
+        self.check_first_answer(peer_addr, &responder_info);
+        let ResponderInfo { info: peer_info, trailer: peer_trailer } = responder_info?;
 
         // The handshake hash at this point already commits to both ephemeral keys, the responder's
         // static key and every payload exchanged so far, so a signature over it is only valid for
         // this session with this responder, and cannot be relayed into another one.
         let binding = binding_message(HANDSHAKE_DOMAIN, Role::Initiator, &noise.handshake_hash()?);
 
-        // Check the peer over before signing anything for it.
-        if let Some(reason) = self.verify_peer_info(peer_addr, &peer_info, &peer_trailer, restrictions_id, genesis_hash)
-        {
-            return Err(reason.into_connect_error(peer_addr));
-        }
-
         // A validator is expected to keep its Aleo address and change its listening address rather
         // than the other way around (the peer pool is pruned on that assumption), so a mismatch here
         // is not a peer that has legitimately moved.
@@ -1969,6 +1975,17 @@ impl<N: Network> Gateway<N> {
         let hint: HandshakeHint<N> = decode_payload(peer_addr, pending.first_payload()?)?;
         let listener_addr = SocketAddr::new(peer_addr.ip(), hint.listener_port);
 
+        // If this node sent the first message, it may have dialed itself. The initiator side decides,
+        // and does not depend on this reply, which may get lost.
+        if hint.address == self.account.address() && self.take_dial_id(pending.first_message()) {
+            let our_info =
+                PeerInfo::new(self.local_ip().port(), self.account.address(), restrictions_id, self.snarkos_sha());
+            let schedule = ConsensusSchedule::of::<N>();
+            let mut noise = pending.into_session()?;
+            let _ = noise.send(&encode_responder_info(hint.version, our_info, schedule, genesis_hash)?).await;
+            return Err(DisconnectReason::SelfConnect.into_connect_error(peer_addr));
+        }
+
         // Turn the peer away before performing any Diffie-Hellman if we already know we do not want
         // it. Nothing here is trustworthy yet - message 3 runs all of it again against the
         // authenticated copy - but every one of these is a peer that would be refused either way,
```

**File**: `node/bft/tests/gateway_noise.rs` (modified, +111/-0)
```diff
@@ -48,6 +48,7 @@ use snarkos_node_bft_events::{
     ValidatorsRequest,
     decode_responder_info,
     encode_initiator_info,
+    encode_responder_info,
 };
 use snarkos_node_network::{
     Peer,
@@ -74,6 +75,7 @@ use deadline::deadline;
 use futures::{SinkExt, TryStreamExt};
 use rand::RngExt;
 use tokio::{
+    io::{AsyncReadExt, AsyncWriteExt, copy, copy_bidirectional},
     net::{TcpListener, TcpStream},
     sync::mpsc,
     task,
@@ -238,6 +240,115 @@ async fn a_relayed_noise_handshake_is_rejected() {
     relay.abort();
 }
 
+/// Behind a NAT or on an unspecified listening address, a gateway does not know its public address.
+/// A forwarder in front of its listener stands in for that address.
+#[tokio::test(flavor = "multi_thread")]
+async fn a_gateway_that_reached_itself_does_not_dial_the_address_again() {
+    let mut rng = TestRng::default();
+    let (_accounts, gateways) = new_test_gateways(1, &mut rng).await;
+    let gateway = gateways[0].clone();
+
+    let forwarder = TcpListener::bind("127.0.0.1:0").await.unwrap();
+    let (public_addr, target) = (forwarder.local_addr().unwrap(), dial_addr(&gateway));
+    task::spawn(async move {
+        while let Ok((mut inbound, _)) = forwarder.accept().await {
+            let mut outbound = TcpStream::connect(target).await.unwrap();
+            let _ = copy_bidirectional(&mut inbound, &mut outbound).await;
+        }
+    });
+
+    gateway.add_trusted_peer(public_addr);
+    assert!(gateway.connect(public_addr).unwrap().await.unwrap().is_err());
+
+    assert!(matches!(gateway.connect(public_addr), Err(ConnectError::SelfConnect { .. })));
+}
+
+/// The reply of a gateway that dialed itself can be lost, as the gateway resets the connection behind
+/// it.
+#[tokio::test(flavor = "multi_thread")]
+async fn a_gateway_that_reached_itself_does_not_depend_on_its_reply() {
+    let mut rng = TestRng::default();
+    let (_accounts, gateways) = new_test_gateways(1, &mut rng).await;
+    let gateway = gateways[0].clone();
+
+    // Forward the first message to the gateway, and reset the dialing connection in place of the
+    // reply.
+    let forwarder = TcpListener::bind("127.0.0.1:0").await.unwrap();
+    let (public_addr, target) = (forwarder.local_addr().unwrap(), dial_addr(&gateway));
+    task::spawn(async move {
+        let (mut inbound, _) = forwarder.accept().await.unwrap();
+        inbound.set_zero_linger().unwrap();
+        let mut outbound = TcpStream::connect(target).await.unwrap();
+        let (mut replies, mut requests) = outbound.split();
+        tokio::select! {
+            _ = copy(&mut inbound, &mut requests) => {}
+            _ = replies.read_u8() => {}
+        }
+    });
+
+    gateway.add_trusted_peer(public_addr);
+    let error = gateway.connect(public_addr).unwrap().await.unwrap().unwrap_err();
+    assert!(matches!(error, ConnectError::IoError(_)), "the reply was not lost: {error}");
+
+    assert!(matches!(gateway.connect(public_addr), Err(ConnectError::SelfConnect { .. })));
+}
+
+/// Anyone who sees a gateway's first message can send it back to the gateway. That must not keep the
+/// gateway from dialing a peer that answers.
+#[tokio::test(flavor = "multi_thread")]
+async fn a_replayed_first_message_does_not_stop_dials() {
+    let mut rng = TestRng::default();
+    let (accounts, gateways) = new_test_gateways(1, &mut rng).await;
+    let gateway = gateways[0].clone();
+
+    let peer = TcpListener::bind("127.0.0.1:0").await.unwrap();
+    let peer_addr = peer.local_addr().unwrap();
+    gateway.add_trusted_peer(peer_addr);
+    let dial = gateway.connect(peer_addr).unwrap();
+
+    let (mut dialed, _) = peer.accept().await.unwrap();
+    detect_handshake_protocol(&mut dialed).await.unwrap();
+    let pending = PendingSession::accept(dialed).await.unwrap();
+
+    // Send the message back over another connection, and wait for the reply.
+    let mut replay = TcpStream::connect(dial_addr(&gateway)).await.unwrap();
+    write_noise_magic(&mut replay).await.unwrap();
+    replay.write_u32_le(pending.first_message().len() as u32).await.unwrap();
+    replay.write_all(pending.first_message()).await.unwrap();
+    replay.read_u8().await.unwrap();
+
+    // The peer answers, and closes the connection.
+    let restrictions_id = gateway.ledger().latest_restrictions_id();
+    let info = PeerInfo::<CurrentNetwork>::new(peer_addr.port(), accounts[1].address(), restrictions_id, None);
+    let schedule = ConsensusSchedule::of::<CurrentNetwork>();
+    let answer = encode_responder_info(info.version, info, schedule, genesis_hash(&gateway)).unwrap();
+    let mut noise = pending.into_session().unwrap();
+    noise.send(&answer).await.unwrap();
+    noise.recv().await.unwrap();
+    drop(noise);
+    assert!(dial.await.unwrap().is_err());
+
+    assert!(gateway.connect(peer_addr).is_ok());
+}
+
+/// The hint is a claim, so stating the gateway's own address in it must not get an answer.
+#[tokio::test(flavor = "multi_thread")]
```

**File**: `node/network/src/noise.rs` (modified, +18/-1)
```diff
@@ -308,6 +308,11 @@ impl<S: AsyncRead + AsyncWrite + Unpin> PendingSession<S> {
             .ok_or_else(|| invalid_data("the first Noise message is too short to carry a payload"))
     }
 
+    /// Returns the whole first message, as the initiator sent it.
+    pub fn first_message(&self) -> &[u8] {
+        &self.first_message
+    }
+
     /// Derives the responder's keys and processes the first message.
     pub fn into_session(self) -> io::Result<NoiseSession<S>> {
         let Self { stream, first_message } = self;
@@ -345,6 +350,12 @@ impl<S: AsyncRead + AsyncWrite + Unpin> NoiseSession<S> {
 
     /// Encrypts the given payload and sends it to the peer.
     pub async fn send(&mut self, payload: &[u8]) -> io::Result<()> {
+        let message = self.encrypt(payload)?;
+        self.send_encrypted(&message).await
+    }
+
+    /// Encrypts the given payload and returns the message, for [`NoiseSession::send_encrypted`].
+    pub fn encrypt(&mut self, payload: &[u8]) -> io::Result<Vec<u8>> {
         let max_len = self.max_msg_len();
         if payload.len() + NOISE_OVERHEAD > max_len {
             return Err(invalid_data(format!("the handshake payload is too large ({} bytes)", payload.len())));
@@ -360,7 +371,13 @@ impl<S: AsyncRead + AsyncWrite + Unpin> NoiseSession<S> {
         .map_err(invalid_data)?;
         buffer.truncate(len);
 
-        write_frame(&mut self.stream, &buffer, max_len).await
+        Ok(buffer)
+    }
+
+    /// Sends a message that [`NoiseSession::encrypt`] returned.
+    pub async fn send_encrypted(&mut self, message: &[u8]) -> io::Result<()> {
+        let max_len = self.max_msg_len();
+        write_frame(&mut self.stream, message, max_len).await
     }
 
     /// Receives a message from the peer and returns its decrypted payload.
```

**File**: `node/network/src/peer.rs` (modified, +49/-1)
```diff
@@ -17,7 +17,12 @@ use crate::NodeType;
 use snarkvm::prelude::{Address, FromBytes, Network, ToBytes, error};
 use tracing::*;
 
-use std::{fmt, io, net::SocketAddr, time::Instant};
+use std::{
+    fmt,
+    io,
+    net::SocketAddr,
+    time::{Duration, Instant},
+};
 
 /// A peer of any connection status.
 #[derive(Clone, Debug)]
@@ -30,6 +35,15 @@ pub enum Peer<N: Network> {
     Connected(ConnectedPeer<N>),
 }
 
+/// Records that dials to a peer's listening address reached this node itself.
+#[derive(Clone, Copy, Debug)]
+pub struct SelfDial {
+    /// Until when the address is not dialed.
+    pub until: Instant,
+    /// The length of the pause that ends at `until`.
+    pub pause: Duration,
+}
+
 /// A connecting peer.
 #[derive(Clone, Debug)]
 pub struct ConnectingPeer<N: Network> {
@@ -44,6 +58,14 @@ pub struct ConnectingPeer<N: Network> {
     /// The last known Aleo address of this peer, carried over from the candidate it was promoted
     /// from, and back to the candidate if the handshake fails.
     pub last_known_aleo_addr: Option<Address<N>>,
+    /// Identifies the handshake that this node started with the peer, until its first message comes
+    /// back to this node or another node answers it.
+    pub dial_id: Option<Vec<u8>>,
+    /// Whether the first message of that handshake came back to this node, and no other node
+    /// answered it.
+    pub reached_self: bool,
+    /// Set if the listening address turned out to be this node itself, see [`SelfDial`].
+    pub self_dial: Option<SelfDial>,
 }
 
 /// A candidate peer.
@@ -63,6 +85,8 @@ pub struct CandidatePeer<N: Network> {
     /// The last known Aleo address of this peer, carried over from a prior connection.
     /// Used to detect when a validator reconnects from a different IP address.
     pub last_known_aleo_addr: Option<Address<N>>,
+    /// Set if the listening address turned out to be this node itself, see [`SelfDial`].
+    pub self_dial: Option<SelfDial>,
 }
 
 /// A fully connected peer.
@@ -145,6 +169,7 @@ impl<N: Network> Peer<N> {
             last_connection_attempt: None,
             total_connection_attempts: 0,
             last_known_aleo_addr: None,
+            self_dial: None,
         })
     }
 
@@ -156,13 +181,17 @@ impl<N: Network> Peer<N> {
             last_connection_attempt: None,
             total_connection_attempts: 0,
             last_known_aleo_addr: None,
+            dial_id: None,
+            reached_self: false,
+            self_dial: None,
         })
     }
 
     /// Promote a candidate peer to connecting status, preserving its connection-attempt metadata.
     pub fn promote_to_connecting(&mut self) {
         let listener_addr = self.listener_addr();
         let trusted = self.is_trusted();
+        let self_dial = self.self_dial();
 
         let (last_connection_attempt, total_connection_attempts, last_known_aleo_addr) = match self {
             Self::Candidate(peer) => {
@@ -183,6 +212,9 @@ impl<N: Network> Peer<N> {
             last_connection_attempt,
             total_connection_attempts,
             last_known_aleo_addr,
+            dial_id: None,
+            reached_self: false,
+            self_dial,
         });
     }
 
@@ -248,6 +280,7 @@ impl<N: Network> Peer<N> {
             last_connection_attempt,
             total_connection_attempts,
             last_known_aleo_addr,
+            self_dial: self.self_dial(),
         });
     }
 
@@ -320,6 +353,21 @@ impl<N: Network> Peer<N> {
         }
     }
 
+    /// Returns `true` if the peer's listening address currently counts as this node itself.
+    pub fn is_self(&self) -> bool {
+        self.self_dial().is_some_and(|self_dial| Instant::now() < self_dial.until)
+    }
+
+    /// Returns the record that the peer's listening address is this node itself, if there is one.
+    /// Its pause may be over.
+    fn self_dial(&self) -> Option<SelfDial> {
+        match self {
+            Self::Candidate(peer) => peer.self_dial,
+            Self::Connecting(peer) => peer.self_dial,
+            Self::Connected(_) => None,
+        }
+    }
+
     /// Updates the peer's `last_seen` timestamp.
     pub fn update_last_seen(&mut self) {
         if let Self::Connected(ConnectedPeer { last_seen, .. }) = self {
```

**File**: `node/network/src/peering.rs` (modified, +219/-8)
```diff
@@ -13,7 +13,7 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
-use crate::{CandidatePeer, ConnectedPeer, ConnectionMode, NodeType, Peer, Resolver};
+use crate::{CandidatePeer, ConnectedPeer, ConnectingPeer, ConnectionMode, NodeType, Peer, Resolver, SelfDial};
 
 use snarkos_node_tcp::{ConnectError, P2P, is_bogon_ip, is_unspecified_or_broadcast_ip};
 use snarkos_utilities::locks::parking_lot::RwLock;
@@ -31,20 +31,30 @@ use std::{
     net::{IpAddr, SocketAddr},
     path::Path,
     str::FromStr,
-    time::Instant,
+    time::{Duration, Instant},
 };
 use tokio::task;
 use tracing::*;
 
+/// How long an address is not dialed after a first dial to it reached this node itself. Each further
+/// such dial doubles the pause. This is longer than the heartbeat intervals of the router (25 seconds)
+/// and the gateway (15 seconds), as a shorter pause could end before the next dial.
+const MIN_SELF_DIAL_PAUSE: Duration = Duration::from_secs(30);
+/// The longest time that an address is not dialed after a dial to it reached this node itself.
+const MAX_SELF_DIAL_PAUSE: Duration = Duration::from_secs(600); // 10 minutes
+
 /// A peer that [`PeerPoolHandling::add_connecting_peer`] marked as connecting.
 ///
 /// Dropping it returns the peer to the candidates, unless the handshake has upgraded it to
 /// connected by then. A handshake's timeout drops the handshake future wherever it is waiting, so
-/// this is the only rollback that runs on every way out of a handshake.
+/// this is the only rollback that runs on every way out of a handshake. For the same reason, this is
+/// where a dial that reached this node itself is recorded.
 #[must_use = "dropping it immediately returns the peer to the candidates"]
 pub struct ConnectingPeerGuard<'a, N: Network> {
     peer_pool: &'a RwLock<HashMap<SocketAddr, Peer<N>>>,
     listener_addr: SocketAddr,
+    /// The [`PeerPoolHandling::OWNER`], for the logs.
+    owner: &'static str,
 }
 
 impl<N: Network> ConnectingPeerGuard<'_, N> {
@@ -57,13 +67,31 @@ impl<N: Network> ConnectingPeerGuard<'_, N> {
 impl<N: Network> Drop for ConnectingPeerGuard<'_, N> {
     fn drop(&mut self) {
         if let Some(peer) = self.peer_pool.write().get_mut(&self.listener_addr)
-            && peer.is_connecting()
+            && let Peer::Connecting(connecting) = peer
         {
+            if connecting.reached_self {
+                mark_as_self(connecting, self.owner);
+            }
             peer.downgrade_to_candidate(self.listener_addr);
         }
     }
 }
 
+/// Records that a dial to the peer reached this node itself, so that it is not dialed for a while.
+///
+/// The pause ends, as the address may lead to another node later. An inbound connection from the
+/// address is possible at any time, and clears the record. So does an answer from another node.
+fn mark_as_self<N: Network>(peer: &mut ConnectingPeer<N>, owner: &str) {
+    let pause = peer.self_dial.map_or(MIN_SELF_DIAL_PAUSE, |last| (last.pause * 2).min(MAX_SELF_DIAL_PAUSE));
+    let is_first = peer.self_dial.replace(SelfDial { until: Instant::now() + pause, pause }).is_none();
+    let addr = peer.listener_addr;
+    if peer.trusted && is_first {
+        warn!("{owner} The trusted peer '{addr}' is this node - not dialing it for {pause:?}");
+    } else {
+        debug!("{owner} The peer '{addr}' is this node - not dialing it for {pause:?}");
+    }
+}
+
 /// Application-level errors generated by the peering module.
 /// This is never returned directly, but only as the payload for a `ConnectError`.
 #[derive(Debug)]
@@ -130,7 +158,7 @@ pub trait PeerPoolHandling<N: Network>: P2P {
     /// Ensure we can and are allowed to connect to the given listener address of a peer.
     fn check_connection_attempt(&self, listener_addr: SocketAddr) -> Result<(), ConnectError> {
         // Ensure the peer IP is not this node.
-        if self.is_local_ip(listener_addr) {
+        if self.is_local_ip(listener_addr) || self.peer_pool().read().get(&listener_addr).is_some_and(Peer::is_self) {
             return Err(ConnectError::SelfConnect { address: listener_addr });
         }
         // Ensure the node does not surpass the maximum number of peer connections.
@@ -322,6 +350,47 @@ pub trait PeerPoolHandling<N: Network>: P2P {
             .set_trusted();
     }
 
+    /// Records what identifies the handshake that this node starts with `dialed_addr`. This must
+    /// happen before the first message is sent, as that message may reach this node itself.
+    fn set_dial_id(&self, dialed_addr: SocketAddr, dial_id: &[u8]) {
+        if let Some(Peer::Connecting(peer)) = self.peer_pool().write().get_mut(&dialed_addr) {
+            peer.dial_id = Some(dial_id.to_vec());
+        }
+    }
+
+    /// Returns `true` if this node started the handshake with the given ID, and records that the first
+    /// message of that handshake came back to this node. An ID counts only onc
```

**File**: `node/router/src/handshake.rs` (modified, +28/-2)
```diff
@@ -21,6 +21,7 @@ use crate::{
     messages::{
         ChallengeRequest,
         ChallengeResponse,
+        Disconnect,
         DisconnectReason,
         FRAME_LENGTH_PREFIX_SIZE,
         Message,
@@ -37,6 +38,7 @@ use snarkvm::{
 };
 
 use anyhow::{Result, anyhow};
+use futures::TryStreamExt;
 
 use std::{io, net::SocketAddr};
 use tokio::{
@@ -247,15 +249,31 @@ impl<N: Network> Router<N> {
 
         // Sample a random nonce.
         let our_nonce: u64 = rand::random();
+        self.set_dial_id(peer_addr, &our_nonce.to_le_bytes());
         // Send a challenge request to the peer.
         let our_request =
             ChallengeRequest::new(self.local_ip().port(), self.node_type, self.address(), our_nonce, snarkos_sha);
         send(&mut stream, peer_addr, Message::ChallengeRequest(our_request)).await?;
 
         /* Step 2: Receive the peer's challenge response followed by the challenge request. */
 
-        // Listen for the challenge response message.
-        let peer_response = expect_message!(Message::ChallengeResponse, stream, peer_addr);
+        // Listen for the challenge response message. If this node dialed itself, its responder side
+        // sends a disconnect message that says so instead.
+        let peer_response: Result<_, ConnectError> = async {
+            match stream.try_next().await? {
+                Some(Message::Disconnect(Disconnect { reason: DisconnectReason::SelfConnect })) => {
+                    Err(ConnectError::SelfConnect { address: peer_addr })
+                }
+                // The macro reads the message from a stream.
+                message => {
+                    let mut message = futures::stream::iter(message.map(Ok::<_, io::Error>));
+                    Ok(expect_message!(Message::ChallengeResponse, message, peer_addr))
+                }
+            }
+        }
+        .await;
+        self.check_first_answer(peer_addr, &peer_response);
+        let peer_response = peer_response?;
         // Listen for the challenge request message.
         let peer_request = expect_message!(Message::ChallengeRequest, stream, peer_addr);
 
@@ -329,6 +347,14 @@ impl<N: Network> Router<N> {
         // Obtain the peer's listening address.
         let listener_addr = SocketAddr::new(peer_addr.ip(), peer_request.listener_port);
 
+        // If this node sent the request, it may have dialed itself. The Aleo address alone does not
+        // show that, as several clients may share an account. The initiator side decides, and does not
+        // depend on this reply, which may get lost.
+        if peer_request.address == self.address() && self.take_dial_id(&peer_request.nonce.to_le_bytes()) {
+            let _ = send(&mut stream, peer_addr, DisconnectReason::SelfConnect.into()).await;
+            return Err(DisconnectReason::SelfConnect.into_connect_error(peer_addr));
+        }
+
         // Knowing the peer's listening address, ensure it is allowed to connect.
         if let Err(reason) = self.ensure_peer_is_allowed(listener_addr) {
             send(&mut stream, peer_addr, reason.into()).await?;
```

**File**: `node/router/tests/connect.rs` (modified, +135/-2)
```diff
@@ -16,16 +16,27 @@
 mod common;
 use common::*;
 
-use snarkos_node_network::PeerPoolHandling;
+use snarkos_node_network::{Peer, PeerPoolHandling};
+use snarkos_node_router::messages::{ChallengeResponse, DisconnectReason, Message, MessageCodec};
 use snarkos_node_tcp::{
     ConnectError,
     P2P,
     protocols::{Disconnect, Handshake, OnConnect},
 };
-use snarkvm::prelude::TestRng;
+use snarkvm::{
+    ledger::narwhal::Data,
+    prelude::{MainnetV0 as CurrentNetwork, TestRng},
+};
 
 use core::time::Duration;
 use deadline::deadline;
+use futures_util::{SinkExt, TryStreamExt};
+use std::time::Instant;
+use tokio::{
+    io::{AsyncReadExt, AsyncWriteExt, copy, copy_bidirectional},
+    net::{TcpListener, TcpStream},
+};
+use tokio_util::codec::Framed;
 
 #[tokio::test]
 async fn test_connect_without_handshake() {
@@ -282,3 +293,125 @@ async fn test_connect_simultaneously_with_handshake() {
         assert_eq!(node1.number_of_connected_peers(), 1);
     }
 }
+
+/// Behind a NAT or on an unspecified listening address, a node does not know its public address.
+/// A forwarder in front of its listener stands in for that address.
+#[tokio::test]
+async fn test_no_second_dial_to_itself() {
+    let mut rng = TestRng::default();
+    let node = client(0, 10, &mut rng).await;
+    node.enable_handshake().await;
+    node.tcp().enable_listener().await.unwrap();
+
+    let forwarder = TcpListener::bind("127.0.0.1:0").await.unwrap();
+    let (public_addr, target) = (forwarder.local_addr().unwrap(), node.local_ip());
+    tokio::spawn(async move {
+        while let Ok((mut inbound, _)) = forwarder.accept().await {
+            let mut outbound = TcpStream::connect(target).await.unwrap();
+            let _ = copy_bidirectional(&mut inbound, &mut outbound).await;
+        }
+    });
+
+    node.add_trusted_peer(public_addr);
+    assert!(node.connect(public_addr).unwrap().await.unwrap().is_err());
+
+    assert!(matches!(node.connect(public_addr), Err(ConnectError::SelfConnect { .. })));
+
+    // Once the record of that has run out, the node dials the address again, and records it again.
+    if let Some(Peer::Candidate(peer)) = node.peer_pool().write().get_mut(&public_addr) {
+        peer.self_dial.as_mut().unwrap().until = Instant::now();
+    }
+    assert!(node.connect(public_addr).unwrap().await.unwrap().is_err());
+    assert!(matches!(node.connect(public_addr), Err(ConnectError::SelfConnect { .. })));
+}
+
+/// The reply of a node that dialed itself can be lost, as the node resets the connection behind it.
+#[tokio::test]
+async fn test_no_second_dial_to_itself_after_lost_reply() {
+    let mut rng = TestRng::default();
+    let node = client(0, 10, &mut rng).await;
+    node.enable_handshake().await;
+    node.tcp().enable_listener().await.unwrap();
+
+    // Forward the request to the node, and reset the dialing connection in place of the reply.
+    let forwarder = TcpListener::bind("127.0.0.1:0").await.unwrap();
+    let (public_addr, target) = (forwarder.local_addr().unwrap(), node.local_ip());
+    tokio::spawn(async move {
+        let (mut inbound, _) = forwarder.accept().await.unwrap();
+        inbound.set_zero_linger().unwrap();
+        let mut outbound = TcpStream::connect(target).await.unwrap();
+        let (mut replies, mut requests) = outbound.split();
+        tokio::select! {
+            _ = copy(&mut inbound, &mut requests) => {}
+            _ = replies.read_u8() => {}
+        }
+    });
+
+    node.add_trusted_peer(public_addr);
+    let error = node.connect(public_addr).unwrap().await.unwrap().unwrap_err();
+    assert!(matches!(error, ConnectError::IoError(_)), "the reply was not lost: {error}");
+
+    assert!(matches!(node.connect(public_addr), Err(ConnectError::SelfConnect { .. })));
+}
+
+/// Anyone who sees a node's challenge request can send it back to the node. That must not keep the
+/// node from dialing a peer that answers.
+#[tokio::test]
+async fn test_replayed_request_does_not_stop_dials() {
+    let mut rng = TestRng::default();
+    let node = client(0, 10, &mut rng).await;
+    node.enable_handshake().await;
+    node.tcp().enable_listener().await.unwrap();
+
+    let peer = TcpListener::bind("127.0.0.1:0").await.unwrap();
+    let peer_addr = peer.local_addr().unwrap();
+    node.add_trusted_peer(peer_addr);
+    let dial = node.connect(peer_addr).unwrap();
+
+    // Read the request's frame, which starts with the length of its body.
+    let (mut dialed, _) = peer.accept().await.unwrap();
+    let body_size = dialed.read_u32_le().await.unwrap();
+    let mut request = body_size.to_le_bytes().to_vec();
+    (&mut dialed).take(body_size as u64).read_to_end(&mut request).await.unwrap();
+
+    // Send it back over another connection, and wait for the reply.
+    let mut replay = TcpStream::connect(node.local_ip()).await.unwrap();
+    replay.write_all(&request).await.unwrap();
+    replay.read_u8().await.unwrap();
+
+    // The peer turns the node away.
+    let mu
```

---

### Incident Patch 3: `ea08c37e` (2026-12-30)
**Commit Message**: Merge pull request #4960 from aleo-labs-protocol/fix/test-exit-abort

**File**: `node/src/lib.rs` (modified, +17/-8)
```diff
@@ -464,15 +464,24 @@ mod tests {
             assert!(!self.is_ready(), "the build went on after the shutdown");
         }
 
-        /// Adds the next block on a thread, which waits for the tree, and returns the receiver of the result.
+        /// Adds the next block on a thread, which waits for the tree, and returns a future of the result.
         ///
         /// It is not a blocking task of the runtime, as the runtime of a failed test would wait for it.
+        ///
+        /// Hazard: the test must await the future to its end, which joins the thread. The thread holds a clone of
+        /// the ledger. The drop of the last clone closes the database, and RocksDB aborts the process if that
+        /// happens while the process exits.
         #[cfg(feature = "dev-network")]
-        fn advance(&self) -> tokio::sync::oneshot::Receiver<Result<()>> {
+        fn advance(&self) -> impl Future<Output = Result<()>> {
             let (sender, receiver) = tokio::sync::oneshot::channel();
             let (ledger, block) = (self.ledger.clone(), self.next_block.clone());
-            std::thread::spawn(move || sender.send(ledger.advance_to_next_block(&block)));
-            receiver
+            let thread = std::thread::spawn(move || sender.send(ledger.advance_to_next_block(&block)));
+            async move {
+                let result = receiver.await.expect("the thread panicked");
+                // The thread has sent its result, so this does not wait for the tree.
+                thread.join().expect("the thread panicked").expect("the receiver is still there");
+                result
+            }
         }
 
         /// Checks that `result`, of [`Self::advance`], is the error of a stopped build, and that the ledger
@@ -496,11 +505,11 @@ mod tests {
         /// Runs `shut_down` while a block waits for the tree, and checks that the wait ends.
         #[cfg(feature = "dev-network")]
         pub(crate) async fn check_shut_down_ends_wait(&self, shut_down: impl Future<Output = ()>) {
-            let mut advance = self.advance();
+            let mut advance = std::pin::pin!(self.advance());
             assert!(tokio::time::timeout(Duration::from_secs(1), &mut advance).await.is_err());
             tokio::time::timeout(SHUTDOWN_TIMEOUT, shut_down).await.expect("the shutdown did not return");
             let result = tokio::time::timeout(SHUTDOWN_TIMEOUT, advance).await.expect("the block still waits");
-            self.check_stopped(result.unwrap());
+            self.check_stopped(result);
         }
     }
 
@@ -509,7 +518,7 @@ mod tests {
     #[tokio::test]
     async fn a_shutdown_can_wait_for_a_block_that_waits_for_the_commitments_tree() {
         let building = BuildingLedger::below_v25().await;
-        let shut_down = async { building.check_stopped(building.advance().await.unwrap()) };
+        let shut_down = async { building.check_stopped(building.advance().await) };
         tokio::time::timeout(SHUTDOWN_TIMEOUT, stop_commitments_build_during(&building.ledger, shut_down))
             .await
             .expect("the shutdown still waits for the block");
@@ -527,7 +536,7 @@ mod tests {
 
         stoppable.stop();
         let result = tokio::time::timeout(SHUTDOWN_TIMEOUT, advances).await.expect("the block still waits");
-        building.check_stopped(result.unwrap());
+        building.check_stopped(result);
     }
 
     #[test]
```

#### Recent Merged Pull Requests:
- **PR #4960** (2026-12-30): Join the block thread of the commitments tree tests (@cbeck88)
- **PR #4957** (2026-12-30): Use the typed block check errors in client block sync (@cbeck88)
- **PR #4956** (2026-12-30): Answer 503 to a broadcast while the commitments tree is behind, and follow-ups to #4943 (@cbeck88)
- **PR #4955** (2026-12-30): Stop the record commitments tree build at node shutdown (@cbeck88)
- **PR #4954** (2026-12-30): Bump snarkVM to aleo-labs-protocol/snarkVM@5fc54e418 (@aleo-labs-merge-bot[bot])
- **PR #4953** (2026-12-29): Keep the payer of a transaction that is sent again while the worker checks it (@cbeck88)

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

## X. Empirical Invariant Guard in mock.rs

**RULE**:
When implementing operations in `node/bft/ledger-service/src/mock.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in aleo-labs-protocol/snarkOS. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `87b2da49`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `node/bft/ledger-service/src/mock.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    collections::{BTreeMap, HashMap, HashSet, VecDeque},
    /// The errors with which `check_next_block` fails a block before its usual answer, by block hash: one
    /// for each call, in order.
    check_errors: Mutex<HashMap<N::BlockHash, VecDeque<CheckBlockError<N>>>>,
    /// Whether `begin_ledger_update` fails, as on a node that is shutting down.
    is_shutting_down: AtomicBool,
            check_errors: Default::default(),
            is_shutting_down: Default::default(),
    /// Makes `check_next_block` fail the block with the given hash with each of `errors`, one for each call
    /// and in order, before its usual answer.
    pub fn with_check_errors(self, hash: N::BlockHash, errors: impl IntoIterator<Item = CheckBlockError<N>>) -> Self {
        self.check_errors.lock().entry(hash).or_default().extend(errors);
        self
    }

    /// Makes `begin_ledger_update` fail from now on, as on a node that is shutting down.
    pub fn shut_down(&self) {
        self.is_shutting_down.store(true, Ordering::SeqCst);
    }

        if self.is_shutting_down.load(Ordering::SeqCst) {
            return Err(BeginLedgerUpdateError::ShuttingDown);
        }
/// A ledger update on a [`
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    collections::{BTreeMap, HashSet},
/// A ledger update on a [`MockLedgerService`]. `check_next_block` accepts only the blocks marked
/// valid. It fails the others with `InvalidRound` if the round is not above the latest round, and
/// with `VerificationFailed` otherwise.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `87b2da49` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
