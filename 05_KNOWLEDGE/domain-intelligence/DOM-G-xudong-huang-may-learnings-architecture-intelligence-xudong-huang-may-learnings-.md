# Domain G — Architecture Intelligence: Architecture Intelligence: xudong-huang-may-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xudong-huang-may-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T03:21:49.778Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xudong-huang-may-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xudong-huang-may-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T03:21:49.778Z`  
> **Learning ID**: `LEARN-EVO-xudong-huang-may-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), I (Content & Information Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xudong-huang-may-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xudong-huang-may-learnings.md`  
> **Source**: github ([https://github.com/Xudong-Huang/may](https://github.com/Xudong-Huang/may))  
> **Source Version**: `9554a86b`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T03:21:36.638Z  
> **Learning ID**: `learn-github-xudong-huang-may`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Xudong-Huang/may

> **Canonical Artifact**: `07_PROJECT_LEARNING/xudong-huang-may-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Xudong-Huang/may](https://github.com/Xudong-Huang/may))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-22T03:21:36.630Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Xudong-Huang/may`
- **Description**: rust stackful coroutine library
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 2451 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `examples/cqueue.rs`
```
extern crate generator;
#[macro_use]
extern crate may;

use std::cell::UnsafeCell;
use std::time::Duration;

use may::{coroutine, cqueue};

// this is wrapper to work around the compile error
// we are safe to share the data in bottom half since we run them orderly
struct SyncCell<T>(UnsafeCell<T>);
impl<T> SyncCell<T> {
    fn new(data: T) -> Self {
        Self(UnsafeCell::new(data))
    }

    unsafe fn get_mut(&mut self) -> &mut T {
        self.0.get_mut()
    }
}

// sum ten data resources
fn main() {
    let mut gv = vec![];
    let mut total = SyncCell::new(0);

    // create the event producers
    for i in 0..10 {
        let g = generator::Gn::new_scoped(move |mut s| {
            let mut data = 10;
            loop {
                coroutine::sleep(Duration::from_millis(500 * (i + 1)));
                // println!("coroutine{}: data = {:?}", i, data);
                s.yield_with(data);
                data += 10;
            }
        });

        gv.push(g);
    }

    // the select body that monitor the rx event and recalc the new total
    cqueue::scope(|cqueue| {
        // register select coroutines
        for t in 0..10 {
            go!(cqueue, t, |es| {
                let mut last = 0;
                let token = es.get_token();
                for data in gv[token].by_ref() {
                    // =====================================================
                    es.send(0);
                    // =====================================================

                    let delta = data - last;
                    let total = unsafe { total.get_mut() };
                    // bottom half that will run sequentially in the poller
                    println!("in selector: update from {token}, delta={delta}, last_total={total}");

                    *total += delta;
                    last = data;
                }
            });
        }

        // register timer for poller
        cqueue_add_oneshot!(cqueue, 9999, _ = coroutine::sleep(Duration::from_secs(10)) => {
            println!("poll time over!");
        });

        let total = unsafe { total.get_mut() };
        // poll the event
        while let Ok(ev) = cqueue.poll(None) {
            if ev.token == 9999 {
                break;
            }
            // print the new total
            println!("in poller: total={total}");
        }
    });

    println!("done");
}

```

### Core Architecture Module: `examples/loop_select.rs`
```
use std::time::Duration;

fn main() {
    may::go!(|| {
        // `loop_select!` re-runs the branch closures and borrows the
        // receivers, so use the multi-consumer channel (`mpsc::Receiver` is
        // `!Sync`).
        let (sx1, rx1) = may::sync::mpmc::channel();
        let (sx2, rx2) = may::sync::mpmc::channel();
        sx1.send(100i32).unwrap();
        sx2.send(200i32).unwrap();

        may::loop_select!(
            v1 = rx1.recv() => println!("v1={:?}", v1),
            v2 = rx2.recv() => println!("v2={:?}", v2)
        );
    });
    std::thread::sleep(Duration::from_secs(1));
}

```

### Core Architecture Module: `may_queue/src/atomic.rs`
```
use std::cell::UnsafeCell;
use std::fmt;
use std::ops::Deref;

// /// `AtomicU32` providing an additional `unsync_load` function.
// pub(crate) struct AtomicU32 {
//     inner: UnsafeCell<std::sync::atomic::AtomicU32>,
// }

// unsafe impl Send for AtomicU32 {}
// unsafe impl Sync for AtomicU32 {}

// impl AtomicU32 {
//     pub(crate) const fn new(val: u32) -> AtomicU32 {
//         let inner = UnsafeCell::new(std::sync::atomic::AtomicU32::new(val));
//         AtomicU32 { inner }
//     }

//     /// Performs an unsynchronized load.
//     ///
//     /// # Safety
//     ///
//     /// All mutations must have happened before the unsynchronized load.
//     /// Additionally, there must be no concurrent mutations.
//     pub(crate) unsafe fn unsync_load(&self) -> u32 {
//         core::ptr::read(self.inner.get() as *const u32)
//     }
// }

// impl Deref for AtomicU32 {
//     type Target = std::sync::atomic::AtomicU32;

//     fn deref(&self) -> &Self::Target {
//         // safety: it is always safe to access `&self` fns on the inner value as
//         // we never perform unsafe mutations.
//         unsafe { &*self.inner.get() }
//     }
// }

// impl fmt::Debug for AtomicU32 {
//     fn fmt(&self, fmt: &mut fmt::Formatter<'_>) -> fmt::Result {
//         self.deref().fmt(fmt)
//     }
// }

pub(crate) struct AtomicUsize {
    inner: UnsafeCell<std::sync::atomic::AtomicUsize>,
}

unsafe impl Send for AtomicUsize {}
unsafe impl Sync for AtomicUsize {}

impl AtomicUsize {
    pub(crate) const fn new(val: usize) -> AtomicUsize {
        let inner = UnsafeCell::new(std::sync::atomic::AtomicUsize::new(val));
        AtomicUsize { inner }
    }

    /// Performs an unsynchronized load.
    ///
    /// # Safety
    ///
    /// All mutations must have happened before the unsynchronized load.
    /// Additionally, there must be no concurrent mutations.
    pub(crate) unsafe fn unsync_load(&self) -> usize {
        // don't use `get_mut`, it would create a `&mut` that conflicts with concurrent atomic loads
        (*self.inner.get()).as_ptr().read()
    }
}

impl Deref for AtomicUsize {
    type Target = std::sync::atomic::AtomicUsize;

    fn deref(&self) -> &Self::Target {
        // safety: it is always safe to access `&self` fns on the inner value as
        // we never perform unsafe mutations.
        unsafe { &*self.inner.get() }
    }
}

impl fmt::Debug for AtomicUsize {
    fn fmt(&self, fmt: &mut fmt::Formatter<'_>) -> fmt::Result {
        self.deref().fmt(fmt)
    }
}

pub(crate) struct AtomicPtr<T> {
    inner: UnsafeCell<std::sync::atomic::AtomicPtr<T>>,
}

unsafe impl<T> Send for AtomicPtr<T> {}
unsafe impl<T> Sync for AtomicPtr<T> {}

impl<T> AtomicPtr<T> {
    pub(crate) const fn new(val: *mut T) -> AtomicPtr<T> {
        let inner = UnsafeCell::new(std::sync::atomic::AtomicPtr::new(val));
        AtomicPtr { inner }
    }

    /// Performs an unsynchronized load.
    ///
    /// # Safety
    ///
    /// All mutations must have happened before the unsynchronized load.
    /// Additionally, there must be no concurrent mutations.
    pub(crate) unsafe fn unsync_load(&self) -> *mut T {
        // don't use `get_mut`, it would create a `&mut` that conflicts with concurrent atomic loads
        (*self.inner.get()).as_ptr().read()
    }
}

impl<T> Deref for AtomicPtr<T> {
    type Target = std::sync::atomic::AtomicPtr<T>;

    fn deref(&self) -> &Self::Target {
        // safety: it is always safe to access `&self` fns on the inner value as
        // we never perform unsafe mutations.
        unsafe { &*self.inner.get() }
    }
}

impl<T> fmt::Debug for AtomicPtr<T> {
    fn fmt(&self, fmt: &mut fmt::Formatter<'_>) -> fmt::Result {
        self.deref().fmt(fmt)
    }
}

```

### Core Architecture Module: `may_queue/src/atomic_option.rs`
```
use crossbeam_utils::atomic::AtomicCell;
use std::ptr;
use std::sync::atomic::{AtomicPtr, Ordering};

/// A minimal atomic `Option<T>`.
///
/// Used by `may`'s synchronization primitives as a single-slot hand-off, and
/// by the mpsc list as the node value slot. When `Option<T>` fits
/// `AtomicCell`'s atomic path the value is stored inline and the cell is
/// lock-free. Otherwise the value is boxed behind an `AtomicPtr`, so the slot
/// is still lock-free instead of falling back to `AtomicCell`'s process-wide
/// sharded lock, and the pointer keeps its provenance instead of being
/// transmuted through an integer atomic (which strict-provenance tools such
/// as Miri reject). The boxed path pays one allocation per stored value; it
/// is only reached by the instantiations whose value is too big for an atomic
/// word (coroutine result packets, panic payloads and oversized queue values).
///
/// The operations carry the backing atomics' orderings: `store` is a release
/// store and `swap`/`take` are acq-rel read-modify-writes. They are not
/// sequentially consistent, so a two-sided handshake that must not let each
/// side miss the other (the io `wait`/`io_flag` handshake, for example) pairs
/// its operations with a `fence(SeqCst)` on both sides.
pub struct AtomicOption<T> {
    /// The inline, lock-free slot used when `Option<T>` fits an atomic word.
    cell: AtomicCell<Option<T>>,
    /// The pointer-sized fallback used otherwise.
    boxed: AtomicPtr<T>,
}

impl<T> AtomicOption<T> {
    /// Whether the inline `AtomicCell` path applies. When this is false the
    /// value is boxed instead. It is a constant for a given `T`, so every
    /// thread agrees on which representation a cell uses.
    pub const DIRECT_ATOMIC: bool = AtomicCell::<Option<T>>::is_lock_free();

    /// Create an empty slot.
    pub const fn none() -> AtomicOption<T> {
        AtomicOption {
            cell: AtomicCell::new(None),
            boxed: AtomicPtr::new(ptr::null_mut()),
        }
    }

    /// Create a slot containing `t`.
    ///
    /// Not a `const fn`: the boxed fallback allocates.
    pub fn some(t: T) -> AtomicOption<T> {
        let slot = AtomicOption::none();
        slot.store(t);
        slot
    }

    /// Store `t`, dropping any previous value.
    #[inline]
    pub fn store(&self, t: T) {
        if Self::DIRECT_ATOMIC {
            self.cell.store(Some(t));
        } else {
            let new = Box::into_raw(Box::new(t));
            let old = self.boxed.swap(new, Ordering::AcqRel);
            if !old.is_null() {
                drop(unsafe { Box::from_raw(old) });
            }
        }
    }

    /// Take the value out of the slot, leaving it empty.
    #[inline]
    pub fn take(&self) -> Option<T> {
        if Self::DIRECT_ATOMIC {
            self.cell.take()
        } else {
            let old = self.boxed.swap(ptr::null_mut(), Ordering::AcqRel);
            if old.is_null() {
                None
            } else {
                Some(unsafe { *Box::from_raw(old) })
            }
        }
    }

    /// Replace the value in the slot, returning the previous value.
    #[inline]
    pub fn swap(&self, t: T) -> Option<T> {
        if Self::DIRECT_ATOMIC {
            self.cell.swap(Some(t))
        } else {
            let new = Box::into_raw(Box::new(t));
            let old = self.boxed.swap(new, Ordering::AcqRel);
            if old.is_null() {
                None
            } else {
                Some(unsafe { *Box::from_raw(old) })
            }
        }
    }

    /// Empty the slot, dropping any value.
    #[inline]
    pub fn clear(&self) {
        if Self::DIRECT_ATOMIC {
            self.cell.store(None);
        } else {
            let old = self.boxed.swap(ptr::null_mut(), Ordering::AcqRel);
            if !old.is_null() {
                drop(unsafe { Box::from_raw(old) });
            }
        }
    }
}

impl<T> Drop for AtomicOption<T> {
    fn drop(&mut self) {
        let old = *self.boxed.get_mut();
        if !old.is_null() {
            drop(unsafe { Box::from_raw(old) });
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::any::Any;
    use std::sync::atomic::{AtomicUsize, Ordering};
    use std::sync::Arc;

    fn assert_send_sync<T: Send + Sync>() {}

    #[test]
    fn hand_off() {
        let slot = AtomicOption::none();
        assert!(slot.take().is_none());
        slot.store(1);
        assert_eq!(slot.take(), Some(1));
        assert!(slot.take().is_none());
        assert_eq!(slot.swap(2), None);
        assert_eq!(slot.swap(3), Some(2));
        slot.clear();
        assert!(slot.take().is_none());
        assert_eq!(AtomicOption::some(4).take(), Some(4));
    }

    // a value too large for an atomic word takes the boxed fallback
    #[test]
    fn boxed_hand_off() {
        const _: () = assert!(!AtomicOption::<[u64; 4]>::DIRECT_ATOMIC);
        let slot = AtomicOption::none();
        slot.store([1; 4]);
        assert_eq!(slot.take(), Some([1; 4]));
        assert_eq!(slot.swap([2; 4]), None);
        assert_eq!(slot.swap([3; 4]), Some([2; 4]));
        slot.clear();
        assert_eq!(slot.take(), None);
        assert_eq!(AtomicOption::some([4; 4]).take(), Some([4; 4]));
    }

    // the slot stays `Send + Sync` for a `Send` payload even when it is not
    // `Sync`, and the boxed fallback moves ownership without constraining `T`
    #[test]
    fn non_sync_payload() {
        assert_send_sync::<AtomicOption<Box<dyn Any + Send>>>();
        // a fat pointer is two words, so it takes the boxed fallback on every
        // pointer width
        const _: () = assert!(!AtomicOption::<Box<dyn Any + Send>>::DIRECT_ATOMIC);
        let slot = Arc::new(AtomicOption::none());
        slot.store(Box::new(7u32) as Box<dyn Any + Send>);
        assert_eq!(*slot.take().unwrap().downcast::<u32>().unwrap(), 7);
        slot.store(Box::new(8u32) as Box<dyn Any + Send>);
        assert_eq!(*slot.take().unwrap().downcast::<u32>().unwrap(), 8);
    }

    struct Tracked {
        tag: usize,
        drops: Arc<AtomicUsize>,
        // keep the value too large for the inline atomic word on any target
        _pad: u64,
    }

    impl Drop for Tracked {
        fn drop(&mut self) {
            self.drops.fetch_add(1, Ordering::Relaxed);
        }
    }

    #[test]
    fn boxed_drop_releases_value() {
        let drops = Arc::new(AtomicUsize::new(0));
        let slot = AtomicOption::some(Tracked {
            tag: 1,
            drops: drops.clone(),
            _pad: 0,
        });
        drop(slot);
        assert_eq!(drops.load(Ordering::Relaxed), 1);

        let slot = AtomicOption::none();
        slot.store(Tracked {
            tag: 2,
            drops: drops.clone(),
            _pad: 0,
        });
        slot.store(Tracked {
            tag: 3,
            drops: drops.clone(),
            _pad: 0,
        });
        assert_eq!(drops.load(Ordering::Relaxed), 2);
        drop(slot);
        assert_eq!(drops.load(Ordering::Relaxed), 3);
    }

    // concurrent swaps must hand every value to exactly one taker and drop
    // each value exactly once
    #[test]
    fn boxed_concurrent_hand_off() {
        const THREADS: usize = 4;
        const ROUNDS: usize = 10_000;
        let total = THREADS * ROUNDS;

        const _: () = assert!(!AtomicOption::<Tracked>::DIRECT_ATOMIC);
        let drops = Arc::new(AtomicUsize::new(0));
        let slot = Arc::new(AtomicOption::none());
        let threads: Vec<_> = (0..THREADS)
            .map(|t| {
                let slot = slot.clone();
                let drops = drops.clone();
                std::thread::spawn(move || {
                    let mut taken = Vec::new();
                    for i in 0..ROUNDS {
                        let item = Tracked {
                            tag: t * ROUNDS + i,
                            drops: drops.clone(),
                            _pad: 0,
                        };
                        if let Some(old) = slot.swap(item) {
                            taken.push(old.tag);
                        }
                    }
                    taken
                })
            })
            .collect();

        let mut seen = vec![false; total];
        for thread in threads {
            for tag in thread.join().unwrap() {
                assert!(!seen[tag], "tag {tag} was handed out twice");
                seen[tag] = true;
            }
        }
        if let Some(last) = slot.take() {
            assert!(!seen[last.tag], "tag {} was handed out twice", last.tag);
            seen[last.tag] = true;
        }
        assert!(seen.iter().all(|&s| s), "a value was lost");
        assert_eq!(drops.load(Ordering::Relaxed), total, "a value was leaked");
    }
}

```

### Core Architecture Module: `may_queue/src/lib.rs`
```
//! Lock-free queues used by `may`.
//!
//! The crate provides unbounded `spsc`, `mpsc`, and `spmc` queues, split
//! `Sender`/`Receiver` handles for each, and supporting primitives such as
//! [`atomic_option`] and [`mpsc_list_v1`].

#![cfg_attr(all(nightly, test), feature(test))]
#![deny(missing_docs)]

mod atomic;

/// A lock-free atomic `Option<T>` slot.
pub mod atomic_option;
/// An unbounded multi-producer, single-consumer queue and channel.
pub mod mpsc;
/// A linked-list multi-producer, single-consumer queue with removable entries.
pub mod mpsc_list_v1;
/// An unbounded single-producer, multi-consumer queue, channel, and local run
/// queue handles.
pub mod spmc;
/// An unbounded single-producer, single-consumer queue and channel.
pub mod spsc;

#[cfg(all(nightly, test))]
mod test_queue {
    pub trait ScBlockPop<T> {
        fn block_pop(&self) -> T;
    }
}

```

### Core Architecture Module: `may_queue/src/mpsc/legacy.rs`
```
//! Original packed-pointer mpsc backend used on 64-bit targets.
//!
//! The tail is a single atomic word packing the block address in the upper
//! bits and the slot id in the low [`BLOCK_SHIFT`](super::BLOCK_SHIFT) bits
//! (`BlockNode` is 64-byte aligned). The top pointer bit is a switch lock held
//! while the last-slot producer moves the tail to the next block.
//!
//! This is the fastest measured implementation (performance is the first
//! priority), with the caveats documented in `docs/queue_handoff.md`:
//!
//! * A recycled block address can make a stalled producer's CAS match a
//!   reused address plus the same slot id. Hardware still CASes the full
//!   packed `(block, id)` word, but strict Rust provenance (Miri) flags the
//!   pointer dance after block reuse.
//! * `push_index` must not dereference a stale tail-block snapshot from a
//!   non-consumer thread. A separate `block_start` atomic is kept for the
//!   current tail block, so safe `len`/`is_empty`/`peek` reads never touch a
//!   block pointer loaded from the packed tail.

use crossbeam_utils::{Backoff, CachePadded};
use smallvec::SmallVec;

use crate::atomic::{AtomicPtr, AtomicUsize};

use std::cell::UnsafeCell;
use std::cmp;
use std::marker::PhantomData;
use std::mem::MaybeUninit;
use std::ptr;
use std::sync::atomic::Ordering;

use super::{BLOCK_MASK, BLOCK_SIZE};

/// Top bit of the packed tail, used as the block-switch lock while the
/// last-slot producer installs the next block.
const TAIL_SWITCH: usize = 1usize << 63;

// `BlockNode` must be aligned enough for the low slot-id bits of a block
// pointer to be free, and the switch bit must not overlap the id.
const _: () = assert!(BLOCK_SIZE <= std::mem::align_of::<BlockNode<()>>());
const _: () = assert!(TAIL_SWITCH > BLOCK_SIZE);

/// A slot in a block.
struct Slot<T> {
    /// The value.
    value: UnsafeCell<MaybeUninit<T>>,
    ready: AtomicUsize,
}

impl<T> std::panic::RefUnwindSafe for Slot<T> {}

/// a block node contains a bunch of items stored in a array
/// this could make the malloc/free not that frequent, also
/// the array could speed up list operations
#[repr(align(64))]
struct BlockNode<T> {
    data: [Slot<T>; BLOCK_SIZE],
    next: AtomicPtr<BlockNode<T>>,
    /// Global index of slot 0 in this block.
    start: usize,
}

/// we don't implement the block node Drop trait
/// the queue is responsible to drop all the items
/// and would call its get() method for the dropping
impl<T> BlockNode<T> {
    /// Allocate the block directly on the heap.
    ///
    /// `Box::new(BlockNode { .. })` first materialises the whole node -
    /// BLOCK_SIZE slots of `T` - on the caller's stack and then moves it to
    /// the heap. With a large `T` on a small coroutine stack that is a
    /// guard-page hit at an arbitrary push, and a coroutine killed by stack
    /// overflow does not unwind, so the queue is left corrupted mid-push
    /// and every later consumer blocks forever.
    ///
    /// `alloc_zeroed` never touches the stack: zeroed memory is a valid
    /// state for every field here (atomics at 0 / null, `MaybeUninit`
    /// slots), and any non-zero field is written through a raw pointer, so
    /// no `BlockNode` value ever exists on the stack. Blocks are freed with
    /// `Box::from_raw`, which pairs with the global allocator used here.
    fn new_box(start: usize) -> *mut BlockNode<T> {
        unsafe {
            let layout = std::alloc::Layout::new::<BlockNode<T>>();
            let ptr = std::alloc::alloc_zeroed(layout).cast::<BlockNode<T>>();
            if ptr.is_null() {
                std::alloc::handle_alloc_error(layout);
            }
            ptr::addr_of_mut!((*ptr).start).write(start);
            ptr
        }
    }

    /// write index with data
    #[inline]
    fn set(&self, id: usize, v: T) {
        debug_assert!(id < BLOCK_SIZE);
        unsafe {
            let data = self.data.get_unchecked(id);
            data.value.get().write(MaybeUninit::new(v));

            // mark the data ready; the release store publishes the value
            data.ready.store(1, Ordering::Release);
        }
    }

    #[inline]
    fn try_get(&self, id: usize) -> Option<T> {
        debug_assert!(id < BLOCK_SIZE);
        let data = unsafe { self.data.get_unchecked(id) };
        if data.ready.load(Ordering::Acquire) != 0 {
            Some(unsafe { data.value.get().read().assume_init() })
        } else {
            None
        }
    }

    #[inline]
    fn get(&self, id: usize) -> T {
        debug_assert!(id < BLOCK_SIZE);
        let data = unsafe { self.data.get_unchecked(id) };
        while data.ready.load(Ordering::Acquire) == 0 {
            std::hint::spin_loop();
        }
        unsafe { data.value.get().read().assume_init() }
    }

    /// Peek the indexed value.
    ///
    /// # Safety
    ///
    /// Caller must ensure no pop/bulk_pop runs while the returned reference is
    /// held.
    #[inline]
    unsafe fn peek(&self, id: usize) -> &T {
        let data = unsafe { self.data.get_unchecked(id) };
        while data.ready.load(Ordering::Acquire) == 0 {
            std::hint::spin_loop();
        }
        (*data.value.get()).assume_init_ref()
    }

    #[inline]
    fn wait_next_block(&self) -> *mut BlockNode<T> {
        let mut next: *mut BlockNode<T> = self.next.load(Ordering::Acquire);
        while next.is_null() {
            std::hint::spin_loop();
            next = self.next.load(Ordering::Acquire);
        }
        next
    }

    #[inline]
    fn copy_to_bulk(&self, start: usize, end: usize) -> SmallVec<[T; BLOCK_SIZE]> {
        let len = end - start;
        let start = start & BLOCK_MASK;
        SmallVec::from_iter((start..start + len).map(|i| self.get(i)))
    }
}

/// return the bulk end with in the block
#[inline]
fn bulk_end(start: usize, end: usize) -> usize {
    let block_end = (start + BLOCK_SIZE) & !BLOCK_MASK;
    cmp::min(end, block_end)
}

#[inline]
fn unpack<T>(ptr: *mut BlockNode<T>) -> (*mut BlockNode<T>, usize) {
    let index = ptr.addr() & BLOCK_MASK;
    (ptr.map_addr(|a| a & !BLOCK_MASK), index)
}

#[inline]
fn pack<T>(ptr: *const BlockNode<T>, index: usize) -> *mut BlockNode<T> {
    ptr.cast_mut().map_addr(|a| a | index)
}

/// Consumer position. Only the single consumer updates it; the atomics exist
/// for interior mutability behind `&self` and for concurrent `len` reads.
#[derive(Debug)]
struct Head<T> {
    /// Global index of the next pop.
    index: AtomicUsize,

    /// Block containing the next pop index.
    block: AtomicPtr<BlockNode<T>>,
}

impl<T> Head<T> {
    fn new(block: *mut BlockNode<T>) -> Self {
        Head {
            index: AtomicUsize::new(0),
            block: AtomicPtr::new(block),
        }
    }
}

/// Multi-producer tail position. `ptr` is the packed `(block | id)` word with
/// `TAIL_SWITCH` set while the last-slot producer moves to the next block.
/// `block_start` tracks the current tail block's start index and is updated
/// while the switch blocks other producers, so `push_index` can be computed
/// without dereferencing a block snapshot.
#[derive(Debug)]
struct Tail<T> {
    ptr: AtomicPtr<BlockNode<T>>,
    block_start: AtomicUsize,
}

/// An unbounded multi-producer, single-consumer queue.
///
/// On 64-bit targets this uses the original packed-pointer tail algorithm;
/// see the [`mpsc`](super) module documentation for the accepted
/// provenance/ABA caveats.
#[derive(Debug)]
pub struct Queue<T> {
    // -----------------------------------------
    // use for push
    tail: CachePadded<Tail<T>>,

    // ----------------------------------------
    // use for pop
    head: Head<T>,

    // Used to delay the drop of the old block by one block, so a producer
    // that finished the previous block's last slot can still read its `next`
    // and `start` fields while the consumer advances.
    old_block: AtomicPtr<BlockNode<T>>,

    /// Indicates that dropping a `Queue<T>` may drop values of type `T`.
    _marker: PhantomData<T>,
}

unsafe impl<T: Send> Send for Queue<T> {}
unsafe impl<T: Send> Sync for Queue<T> {}

// The old_block field prevents deriving RefUnwindSafe.
impl<T> std::panic::RefUnwindSafe for Queue<T> {}

impl<T> Queue<T> {
    /// create an mpsc queue
    pub fn new() -> Self {
        let init_block = BlockNode::new_box(0);
        let next_block = BlockNode::new_box(BLOCK_SIZE);
        unsafe { &*init_block }
            .next
            .store(next_block, Ordering::Relaxed);
        Queue {
            head: Head::new(init_block),
            tail: CachePadded::new(Tail {
                ptr: AtomicPtr::new(init_block),
                block_start: AtomicUsize::new(0),
            }),
            old_block: AtomicPtr::new(ptr::null_mut()),
            _marker: PhantomData,
        }
    }

    /// push a value to the back of queue
    pub fn push(&self, v: T) {
        let backoff = Backoff::new();
        let mut tail = self.tail.ptr.load(Ordering::Acquire);

        loop {
            // Clear the switch bit so the expected value matches only when
            // no producer is at a block boundary; a CAS against a switched
            // tail fails and retries.
            tail = tail.map_addr(|a| a & !TAIL_SWITCH);
            // the block may be stale, only dereference it after the CAS succeeds
            let (block_ptr, id) = unpack(tail);

            let new_tail = if id < BLOCK_MASK {
                pack(block_ptr, id + 1)
            } else {
                tail.map_addr(|a| a | TAIL_SWITCH)
            };

            // Even if ABA happens because a freed block's address is reused
            // for a later block at the same slot id, the CAS is still safe:
            // the packed word fully encodes the claimed (block address, slot
            // id), so a successful CAS moves the tail from that exact position
            // to the next one and `block_ptr`/`id` still name the current tail
            // block and slot. Stri
```

### Core Architecture Module: `may_queue/src/mpsc/mod.rs`
```
//! An unbounded multi-producer, single-consumer queue and channel.
//!
//! Two backends are selected by pointer width:
//!
//! * 64-bit targets use the original packed-pointer tail algorithm
//!   (`legacy`), the fastest measured implementation. The tail packs a block
//!   pointer and slot id into one atomic word; a stalled producer can observe
//!   pointer ABA if a freed block address is reused at the same slot id.
//!   Hardware behaves correctly because the packed word encodes the full
//!   position, while strict-provenance tools such as Miri may report the
//!   recycled pointer. `len`/`is_empty`/`peek` use a separate block-start
//!   atomic and never dereference a block loaded from the packed tail.
//! * Other targets use the ring-index plus block-hint algorithm (`ring`),
//!   which only needs `usize` atomics and avoids pointer packing. Its index
//!   wraps every ~2^31 pushes on 32-bit; a thread stalled across a full cycle
//!   could revisit a block pointer, the same theoretical ABA window crossbeam
//!   accepts on its `usize` fallback.

#[cfg(target_pointer_width = "64")]
mod legacy;
#[cfg(not(target_pointer_width = "64"))]
mod ring;

#[cfg(target_pointer_width = "64")]
pub use legacy::Queue;
#[cfg(not(target_pointer_width = "64"))]
pub use ring::Queue;

use smallvec::SmallVec;

use std::cell::Cell;
use std::fmt;
use std::sync::Arc;

/// Number of slots in each block.
pub const BLOCK_SIZE: usize = 1 << BLOCK_SHIFT;
/// Mask for the slot offset within a block.
pub const BLOCK_MASK: usize = BLOCK_SIZE - 1;
/// Log2 of [`BLOCK_SIZE`].
pub const BLOCK_SHIFT: usize = 6;

/// The producing half of a split [`Queue`]. It is cloneable, `Send`, and
/// `Sync` for `T: Send`, so multiple producers can share it and push safely.
pub struct Sender<T> {
    queue: Arc<Queue<T>>,
}

impl<T> Clone for Sender<T> {
    fn clone(&self) -> Self {
        Sender {
            queue: self.queue.clone(),
        }
    }
}

// Matches `std::sync::mpsc`: `Debug` does not require `T: Debug`.
impl<T> fmt::Debug for Sender<T> {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "Sender {{ .. }}")
    }
}

// Matching `std::sync::mpsc`, both halves are unwind-safe regardless of `T`.
impl<T> std::panic::UnwindSafe for Sender<T> {}
impl<T> std::panic::RefUnwindSafe for Sender<T> {}

/// The consuming half of a split [`Queue`]. It is `Send` but not `Sync`.
///
/// ```compile_fail,E0277
/// fn assert_sync<T: Sync>() {}
/// assert_sync::<may_queue::mpsc::Receiver<i32>>();
/// ```
pub struct Receiver<T> {
    queue: Arc<Queue<T>>,
    // `Cell<bool>` is `!Sync`, keeping `Receiver` `!Sync`, and records an
    // active `peek_with` so reentrant pops cannot invalidate its reference.
    peeking: Cell<bool>,
}

/// Clears the receiver's active-peek flag when `peek_with` returns or panics.
struct PeekGuard<'a>(&'a Cell<bool>);

impl Drop for PeekGuard<'_> {
    fn drop(&mut self) {
        self.0.set(false);
    }
}

// Matching `std::sync::mpsc`, `Debug` and unwind safety are unconditional; the
// `Cell<bool>` peeking flag on `Receiver` only makes it `!Sync`.
impl<T> fmt::Debug for Receiver<T> {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "Receiver {{ .. }}")
    }
}

impl<T> std::panic::UnwindSafe for Receiver<T> {}
impl<T> std::panic::RefUnwindSafe for Receiver<T> {}

impl<T> Sender<T> {
    /// Push a value to the queue.
    pub fn push(&self, v: T) {
        self.queue.push(v)
    }

    /// The number of elements in the queue, approximate under concurrency.
    ///
    /// The value is approximate under concurrency and never underflows; see
    /// [`Queue::len`].
    pub fn len(&self) -> usize {
        self.queue.len()
    }

    /// Check if the queue is empty, approximate under concurrency.
    pub fn is_empty(&self) -> bool {
        self.queue.is_empty()
    }
}

impl<T> Receiver<T> {
    /// Pop a value from the queue.
    ///
    /// Panics if called while a [`Self::peek_with`] closure is running.
    pub fn pop(&self) -> Option<T> {
        assert!(
            !self.peeking.get(),
            "pop cannot run while peek_with is active"
        );
        // SAFETY: `Receiver` is `!Sync` and not cloneable, so `&self` cannot
        // be shared with another thread and no other consumer can run
        // concurrently.
        unsafe { self.queue.pop() }
    }

    /// Pop all the currently available values, up to one block's worth.
    ///
    /// The returned `SmallVec` stores up to `BLOCK_SIZE` values inline, so
    /// calling this with a large `T` on a small stack can use
    /// `size_of::<T>() * BLOCK_SIZE` bytes of stack.
    ///
    /// If the head slot has not been published yet, this may spin until the
    /// producer(s) that reserved the current block's slots publish them.
    ///
    /// Panics if called while a [`Self::peek_with`] closure is running.
    pub fn bulk_pop(&self) -> SmallVec<[T; BLOCK_SIZE]> {
        assert!(
            !self.peeking.get(),
            "bulk_pop cannot run while peek_with is active"
        );
        // SAFETY: `Receiver` is `!Sync` and not cloneable, so `&self` cannot
        // be shared with another thread and no other consumer can run
        // concurrently.
        unsafe { self.queue.bulk_pop() }
    }

    /// Peek at the head value without popping it.
    ///
    /// The returned reference borrows `self` mutably, so `pop`/`bulk_pop`
    /// cannot run while it is alive.
    ///
    /// ```compile_fail
    /// use may_queue::mpsc::channel;
    ///
    /// let (tx, mut rx) = channel::<i32>();
    /// tx.push(1);
    /// let v = rx.peek();
    /// let _ = rx.pop();
    /// assert!(v.is_some());
    /// ```
    pub fn peek(&mut self) -> Option<&T> {
        // SAFETY: `Receiver` is `!Sync`, and `&mut self` makes `self` the
        // unique consumer access, so no pop/bulk_pop can run while the borrow
        // is alive. The producer only writes tail slots and cannot free the
        // head block.
        unsafe { self.queue.peek() }
    }

    /// Call `f` with a reference to the head value without popping it.
    ///
    /// Returns `None` if the queue is empty. The reference is only valid for
    /// the duration of `f`, so no mutable receiver binding is needed; calling
    /// `pop`, `bulk_pop`, or `peek_with` from inside `f` panics.
    pub fn peek_with<F, R>(&self, f: F) -> Option<R>
    where
        F: FnOnce(&T) -> R,
    {
        if self.peeking.get() {
            panic!("peek_with is not reentrant");
        }
        self.peeking.set(true);
        let _guard = PeekGuard(&self.peeking);
        // SAFETY: `Receiver` is `!Sync` and `peeking` stays set while `f`
        // holds the reference, so pop/bulk_pop cannot run. The producer only
        // writes tail slots and cannot free the head block.
        unsafe { self.queue.peek().map(f) }
    }

    /// The number of elements in the queue, approximate under concurrency.
    ///
    /// The value is approximate under concurrency and never underflows; see
    /// [`Queue::len`].
    pub fn len(&self) -> usize {
        self.queue.len()
    }

    /// Check if the queue is empty, approximate under concurrency.
    pub fn is_empty(&self) -> bool {
        self.queue.is_empty()
    }
}

impl<T> Queue<T> {
    /// Split the queue into a multi-producer [`Sender`] and a single-consumer
    /// [`Receiver`].
    pub fn split(self) -> (Sender<T>, Receiver<T>) {
        let queue = Arc::new(self);
        (
            Sender {
                queue: queue.clone(),
            },
            Receiver {
                queue,
                peeking: Cell::new(false),
            },
        )
    }
}

/// Create a new multi-producer, single-consumer channel.
pub fn channel<T>() -> (Sender<T>, Receiver<T>) {
    Queue::new().split()
}

impl<T> Default for Queue<T> {
    fn default() -> Self {
        Queue::new()
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::sync::atomic::AtomicUsize as StdAtomicUsize;
    use std::sync::atomic::Ordering;
    use std::sync::Arc;
    use std::thread;

    #[test]
    fn split_traits() {
        fn is_send<S: Send>() {}
        fn is_sync<S: Sync>() {}
        fn is_clone<S: Clone>() {}
        fn is_debug<S: std::fmt::Debug>() {}
        fn is_unwind<S: std::panic::UnwindSafe + std::panic::RefUnwindSafe>() {}
        is_send::<Sender<usize>>();
        is_sync::<Sender<usize>>();
        is_clone::<Sender<usize>>();
        is_send::<Receiver<usize>>();
        // `T: Send` is enough even when `T` is `!Sync`
        is_send::<Sender<std::cell::Cell<u8>>>();
        is_sync::<Sender<std::cell::Cell<u8>>>();
        is_send::<Receiver<std::cell::Cell<u8>>>();
        // `Debug` and unwind safety are unconditional, like `std::sync::mpsc`
        is_debug::<Sender<*mut ()>>();
        is_debug::<Receiver<*mut ()>>();
        is_unwind::<Sender<*mut ()>>();
        is_unwind::<Receiver<*mut ()>>();
        is_unwind::<Sender<&'static mut ()>>();
        is_unwind::<Receiver<&'static mut ()>>();

        let (tx, rx) = channel::<*mut ()>();
        assert_eq!(format!("{tx:?}"), "Sender { .. }");
        assert_eq!(format!("{rx:?}"), "Receiver { .. }");
    }

    #[test]
    fn split_multi_producer() {
        let (tx, rx) = channel::<usize>();
        let tx2 = tx.clone();
        let h1 = thread::spawn(move || {
            for i in 0..500usize {
                tx.push(i);
            }
        });
        let h2 = thread::spawn(move || {
            for i in 500..1000usize {
                tx2.push(i);
            }
        });

        let mut count = 0;
        let mut sum = 0;
        while count < 1000 {
            if let Some(v) = rx.pop() {
                assert!(v < 1000);
                count += 1;
                sum += v;
            }
        }
        h1.join().unwrap();
        h2.join().unwrap();
        assert_eq!(sum, (0..1000).sum::<usize>());
    }

    #[test]
    fn queue_peek()
```

### Core Architecture Module: `may_queue/src/mpsc/ring.rs`
```
//! Index + block-hint mpsc backend used on non-64-bit targets.
//!
//! The tail position is a ring index in `0..TAIL_SWITCH` plus a block hint;
//! only the scalar index is CASed, so a recycled block address cannot cause
//! pointer ABA. The top bit of the index is a switch flag while the tail
//! moves to the next block.

use crossbeam_utils::{Backoff, CachePadded};
use smallvec::SmallVec;

use crate::atomic::{AtomicPtr, AtomicUsize};

use std::cell::UnsafeCell;
use std::cmp;
use std::marker::PhantomData;
use std::mem::MaybeUninit;
use std::ptr;
use std::sync::atomic::Ordering;

use super::{BLOCK_MASK, BLOCK_SIZE};

/// Top bit of the tail index, used while a producer moves the tail block
/// pointer to the next block.
///
/// The index itself is kept in `0..TAIL_SWITCH` and wraps to 0 via
/// `INDEX_MASK`. Since `BLOCK_SIZE` divides `TAIL_SWITCH`, the wrap lands on a
/// block boundary and reuses the same last-slot handoff. This gives ~2^63
/// pushes on 64-bit and ~2^31 on 32-bit before the numeric index repeats; a
/// producer stalled across a full cycle could still revisit a cached block
/// pointer, the same theoretical ABA window crossbeam accepts on its `usize`
/// fallback.
const TAIL_SWITCH: usize = 1 << (usize::BITS - 1);

/// Mask that keeps an index in `0..TAIL_SWITCH`.
const INDEX_MASK: usize = TAIL_SWITCH - 1;

/// Number of ring positions from `from` to `to`, wrapping at `TAIL_SWITCH`.
#[inline]
fn wrap_distance(from: usize, to: usize) -> usize {
    to.wrapping_sub(from) & INDEX_MASK
}

/// A slot in a block.
struct Slot<T> {
    /// The value.
    value: UnsafeCell<MaybeUninit<T>>,
    ready: AtomicUsize,
}

impl<T> std::panic::RefUnwindSafe for Slot<T> {}

/// a block node contains a bunch of items stored in a array
/// this could make the malloc/free not that frequent, also
/// the array could speed up list operations
#[repr(align(64))]
struct BlockNode<T> {
    data: [Slot<T>; BLOCK_SIZE],
    next: AtomicPtr<BlockNode<T>>,
}

/// we don't implement the block node Drop trait
/// the queue is responsible to drop all the items
/// and would call its get() method for the dropping
impl<T> BlockNode<T> {
    /// Allocate the block directly on the heap.
    ///
    /// `Box::new(BlockNode { .. })` first materialises the whole node -
    /// BLOCK_SIZE slots of `T` - on the caller's stack and then moves it to
    /// the heap. With a large `T` on a small coroutine stack that is a
    /// guard-page hit at an arbitrary push, and a coroutine killed by stack
    /// overflow does not unwind, so the queue is left corrupted mid-push
    /// and every later consumer blocks forever.
    ///
    /// `alloc_zeroed` never touches the stack: zeroed memory is a valid
    /// state for every field here (atomics at 0 / null, `MaybeUninit`
    /// slots), and any non-zero field is written through a raw pointer, so
    /// no `BlockNode` value ever exists on the stack. Blocks are freed with
    /// `Box::from_raw`, which pairs with the global allocator used here.
    fn new_box() -> *mut BlockNode<T> {
        unsafe {
            let layout = std::alloc::Layout::new::<BlockNode<T>>();
            let ptr = std::alloc::alloc_zeroed(layout).cast::<BlockNode<T>>();
            if ptr.is_null() {
                std::alloc::handle_alloc_error(layout);
            }
            ptr
        }
    }

    /// write index with data
    #[inline]
    fn set(&self, id: usize, v: T) {
        debug_assert!(id < BLOCK_SIZE);
        unsafe {
            let data = self.data.get_unchecked(id);
            data.value.get().write(MaybeUninit::new(v));

            // mark the data ready; the release store publishes the value
            data.ready.store(1, Ordering::Release);
        }
    }

    #[inline]
    fn try_get(&self, id: usize) -> Option<T> {
        debug_assert!(id < BLOCK_SIZE);
        let data = unsafe { self.data.get_unchecked(id) };
        if data.ready.load(Ordering::Acquire) != 0 {
            Some(unsafe { data.value.get().read().assume_init() })
        } else {
            None
        }
    }

    #[inline]
    fn get(&self, id: usize) -> T {
        debug_assert!(id < BLOCK_SIZE);
        let data = unsafe { self.data.get_unchecked(id) };
        while data.ready.load(Ordering::Acquire) == 0 {
            std::hint::spin_loop();
        }
        unsafe { data.value.get().read().assume_init() }
    }

    /// Peek the indexed value.
    ///
    /// # Safety
    ///
    /// Caller must ensure no pop/bulk_pop runs while the returned reference is
    /// held.
    #[inline]
    unsafe fn peek(&self, id: usize) -> &T {
        let data = unsafe { self.data.get_unchecked(id) };
        while data.ready.load(Ordering::Acquire) == 0 {
            std::hint::spin_loop();
        }
        (*data.value.get()).assume_init_ref()
    }

    /// Return the next block. `push` installs `next` before publishing a
    /// block's last slot ready, so a consumer at a block boundary always sees
    /// a non-null pointer.
    #[inline]
    fn next_block(&self) -> *mut BlockNode<T> {
        let next = self.next.load(Ordering::Acquire);
        debug_assert!(!next.is_null());
        next
    }

    #[inline]
    fn copy_to_bulk(&self, start: usize, len: usize) -> SmallVec<[T; BLOCK_SIZE]> {
        let start = start & BLOCK_MASK;
        SmallVec::from_iter((start..start + len).map(|i| self.get(i)))
    }
}

/// Consumer position. Only the single consumer updates it; the atomics exist
/// for interior mutability behind `&self` and for concurrent `len` reads.
/// Unlike `spmc::Head`, it is not `CachePadded` and has no switch bit.
#[derive(Debug)]
struct Head<T> {
    /// Global index of the next pop.
    index: AtomicUsize,

    /// Block containing the next pop index.
    block: AtomicPtr<BlockNode<T>>,
}

impl<T> Head<T> {
    fn new(block: *mut BlockNode<T>) -> Self {
        Head {
            index: AtomicUsize::new(0),
            block: AtomicPtr::new(block),
        }
    }
}

/// Multi-producer tail position. `index` is the next-push index in the
/// `0..TAIL_SWITCH` ring (top bit is `TAIL_SWITCH` while moving blocks) and is
/// the only field used in the CAS; `block` is a hint for the current block.
///
/// The two fields get separate cache lines. This is intentionally asymmetric
/// with `spmc::Head`, which keeps both fields in one `CachePadded` region:
/// here every producer CASes `index` while `block` is a separately written
/// boundary hint, and merging them onto one line measured 14-21% slower on
/// the multi-producer benchmarks.
#[derive(Debug)]
struct Tail<T> {
    index: CachePadded<AtomicUsize>,
    block: CachePadded<AtomicPtr<BlockNode<T>>>,
}

/// An unbounded multi-producer, single-consumer queue.
///
/// On non-64-bit targets this uses the ring-index plus block-hint algorithm;
/// see the [`mpsc`](super) module documentation for the theoretical
/// index-wrap ABA caveat.
#[derive(Debug)]
pub struct Queue<T> {
    // -----------------------------------------
    // use for push
    tail: Tail<T>,

    // ----------------------------------------
    // use for pop
    head: Head<T>,

    /// Indicates that dropping a `Queue<T>` may drop values of type `T`.
    _marker: PhantomData<T>,
}

unsafe impl<T: Send> Send for Queue<T> {}
unsafe impl<T: Send> Sync for Queue<T> {}

// The atomic fields contain `UnsafeCell`; `T` is never exposed via `&self`.
impl<T> std::panic::RefUnwindSafe for Queue<T> {}

impl<T> Queue<T> {
    /// create an mpsc queue
    pub fn new() -> Self {
        let init_block = BlockNode::new_box();
        let next_block = BlockNode::new_box();
        unsafe { &*init_block }
            .next
            .store(next_block, Ordering::Relaxed);
        Queue {
            head: Head::new(init_block),
            tail: Tail {
                index: AtomicUsize::new(0).into(),
                block: AtomicPtr::new(init_block).into(),
            },
            _marker: PhantomData,
        }
    }

    /// Install the block after `next_block` if it is not there yet.
    fn ensure_next_next(next_block: *mut BlockNode<T>) {
        let next = unsafe { &*next_block };
        if next.next.load(Ordering::Acquire).is_null() {
            let new_block = BlockNode::new_box();
            if next
                .next
                .compare_exchange(
                    ptr::null_mut(),
                    new_block,
                    Ordering::AcqRel,
                    Ordering::Acquire,
                )
                .is_err()
            {
                drop(unsafe { Box::from_raw(new_block) });
            }
        }
    }

    /// push a value to the back of queue
    pub fn push(&self, v: T) {
        let backoff = Backoff::new();
        let mut tail_index = self.tail.index.load(Ordering::Acquire);
        let mut cached_block_start = usize::MAX;
        let mut block_ptr = ptr::null_mut();

        loop {
            if tail_index & TAIL_SWITCH != 0 {
                backoff.spin();
                tail_index = self.tail.index.load(Ordering::Acquire);
                cached_block_start = usize::MAX;
                continue;
            }

            let block_start = tail_index & !BLOCK_MASK;
            if block_start != cached_block_start {
                block_ptr = self.tail.block.load(Ordering::Acquire);
                cached_block_start = block_start;
            }
            let id = tail_index & BLOCK_MASK;
            // Wrap within `0..TAIL_SWITCH`. Because BLOCK_SIZE divides
            // TAIL_SWITCH, the wrap from `TAIL_SWITCH - 1` to 0 happens at the
            // last slot of a block (`id == BLOCK_MASK`) and uses the normal
            // switch handoff with `new_index` already masked to 0.
            let new_index = (tail_index + 1) & INDEX_MASK;
            let target = if id == BLOCK_MASK {
                new_index | TAIL_SWITCH
            } else {
                new_index
            };

            match self.tail.index.compare_exchange_w
```

### Core Architecture Module: `may_queue/src/mpsc_list_v1.rs`
```
use std::cell::Cell;
use std::marker::PhantomData;
use std::ptr;
use std::sync::atomic::{AtomicPtr, AtomicUsize, Ordering};
use std::sync::Arc;

use crossbeam_utils::{Backoff, CachePadded};

use crate::atomic_option::AtomicOption;

struct Node<T> {
    next: AtomicPtr<Node<T>>,
    // The slot itself is the ownership token between the single consumer
    // (`pop`/`pop_if`/`peek_with`) and the `Entry` handles (`remove`),
    // which may run on different threads: a value is taken out with an atomic
    // swap, so only one of them can own it at a time.
    value: AtomicOption<T>,
    refs: AtomicUsize,
}
// bit 28 is the linked bit; the low 28 bits hold the ref count, initially 2
// for the handle and the list
const LINK_BIT: usize = 0x1000_0000;
const REF_COUNT_MASK: usize = LINK_BIT - 1;
const REF_INIT: usize = LINK_BIT | 2;

impl<T> Node<T> {
    fn new(v: Option<T>) -> *mut Node<T> {
        let value = match v {
            Some(v) => AtomicOption::some(v),
            None => AtomicOption::none(),
        };
        Box::into_raw(Box::new(Node {
            next: AtomicPtr::new(ptr::null_mut()),
            value,
            refs: AtomicUsize::new(REF_INIT),
        }))
    }

    /// true if the value was not taken out permanently yet
    #[inline]
    fn is_linked(&self) -> bool {
        self.refs.load(Ordering::Acquire) & LINK_BIT != 0
    }

    /// Takes the value out of the node.
    ///
    /// Returns `None` if the value is permanently gone (the node was popped or
    /// removed). A value that another thread holds transiently (a concurrent
    /// `pop`, `peek_with` or `remove`) is waited for and taken once it is put
    /// back.
    fn take_value(&self) -> Option<ValueGuard<'_, T>> {
        let backoff = Backoff::new();
        loop {
            if let Some(value) = self.value.take() {
                return Some(ValueGuard {
                    node: self,
                    value: Some(value),
                });
            }
            if !self.is_linked() {
                return None;
            }
            backoff.snooze();
        }
    }
}

/// Puts a value taken from a node back unless the caller commits it.
struct ValueGuard<'a, T> {
    node: &'a Node<T>,
    value: Option<T>,
}

impl<T> ValueGuard<'_, T> {
    #[inline]
    fn as_mut(&mut self) -> &mut T {
        self.value.as_mut().unwrap()
    }

    /// Keep the value instead of putting it back.
    #[inline]
    fn commit(mut self) -> T {
        self.value.take().unwrap()
    }
}

impl<T> Drop for ValueGuard<'_, T> {
    #[inline]
    fn drop(&mut self) {
        if let Some(value) = self.value.take() {
            self.node.value.store(value);
        }
    }
}

/// An owning handle to an entry in the queue.
///
/// Dropping the handle releases its reference to the entry; [`Entry::remove`]
/// claims the value and unlinks the entry unless it is the newest node.
pub struct Entry<T>(ptr::NonNull<Node<T>>);

// the handle is a reference-counted token: the value is reached by consuming
// it in `remove`, which may run on any thread, so `T: Send` is enough to share
// the handle
unsafe impl<T: Send> Sync for Entry<T> {}
unsafe impl<T: Send> Send for Entry<T> {}

impl<T> Entry<T> {
    /// judge if the node is still linked in the list
    #[inline]
    pub fn is_link(&self) -> bool {
        // SAFETY: `self` keeps the node alive
        unsafe { self.0.as_ref() }.is_linked()
    }

    /// Remove the entry from the queue and return its value.
    ///
    /// Returns `None` if the value was already popped or claimed by another
    /// [`Entry::remove`], or if this entry is the newest node, which is left
    /// in the list for the consumer.
    ///
    /// The value is claimed with an atomic swap and the node is only marked as
    /// removed (its link bit is cleared); it stays linked until the consumer
    /// reaches it, which retires it. The list reference is released by the
    /// consumer, so a concurrent `pop` can't free the node while this side is
    /// still touching it, and any number of handles may remove concurrently.
    pub fn remove(self) -> Option<T> {
        let node = unsafe { self.0.as_ref() };

        // claim the value: if it is gone, the consumer already popped the
        // node and there is nothing left to do
        let guard = node.take_value()?;

        // the newest node has no `next`; removing it would mean updating
        // the queue head, so leave it in the list (and leave its value to
        // the consumer, the guard puts it back)
        //
        // this is mainly used in the timer list, so it's rarely
        // the next is not contention for that we have wait some time already
        // leave the last node not removed also persist the queue for a while
        // that prevent frequent queue create and destroy
        if node.next.load(Ordering::Acquire).is_null() {
            return None;
        }

        // clear the link bit so `pop` retires the node instead of
        // delivering it; the list reference is released when the consumer
        // advances past it
        node.refs.fetch_and(REF_COUNT_MASK, Ordering::AcqRel);

        Some(guard.commit())
    }
}

impl<T> Drop for Entry<T> {
    // the node is released exactly when the last reference goes away: the
    // list reference is held until the consumer retires the node, so this can
    // run on any thread without freeing a node another thread is using
    fn drop(&mut self) {
        // SAFETY: this handle keeps the node alive until the count drops to 0
        let node = unsafe { self.0.as_ref() };
        if node.refs.fetch_sub(1, Ordering::AcqRel) == 1 {
            // SAFETY: the last reference is gone, no other thread can use it
            let _: Box<Node<T>> = unsafe { Box::from_raw(self.0.as_ptr()) };
        }
    }
}

/// Create a multi-producer single-consumer queue.
///
/// The returned [`Sender`] can be cloned and used from any thread. The
/// [`Receiver`] is not cloneable and not `Sync`, so the consuming operations
/// (`pop`/`pop_if`/`peek_with`) can only be used by the thread that owns the
/// receiver, or through a lock.
pub fn channel<T>() -> (Sender<T>, Receiver<T>) {
    let inner = Arc::new(Inner::new());
    (Sender(Arc::clone(&inner)), Receiver(inner, PhantomData))
}

/// The multi-producer handle.
///
/// `Sender` is cloneable, and `push` may be called from any thread.
pub struct Sender<T>(Arc<Inner<T>>);

impl<T> Clone for Sender<T> {
    #[inline]
    fn clone(&self) -> Self {
        Sender(Arc::clone(&self.0))
    }
}

impl<T> Sender<T> {
    /// Pushes a new value onto this queue.
    /// if the new node is head, indicate a true
    /// this is used to update the BH if it's a new head
    #[inline]
    pub fn push(&self, t: T) -> (Entry<T>, bool) {
        self.0.push(t)
    }
}

/// The single-consumer handle.
///
/// The receiver is not cloneable and not `Sync`, so there is exactly one handle
/// that can take values out of the queue, and it can only be used by one thread
/// at a time. It is `Send` and may be moved to the consuming thread.
pub struct Receiver<T>(Arc<Inner<T>>, PhantomData<Cell<()>>);

impl<T> Receiver<T> {
    /// if the queue is empty
    #[inline]
    pub fn is_empty(&self) -> bool {
        self.0.is_empty()
    }

    /// call `f` with the head value
    ///
    /// Removed nodes (tombstones) are skipped, so this returns the first value
    /// that is still queued instead of `None` for a node that `remove` already
    /// claimed. The value is taken out while `f` runs, and put back afterwards.
    ///
    /// Note that `f` must not call back into this queue, it would wait for the
    /// value that is currently taken out.
    #[inline]
    pub fn peek_with<F, R>(&self, f: F) -> Option<R>
    where
        F: FnOnce(&T) -> R,
    {
        self.0.peek_with(f)
    }

    /// Pops some data from this queue.
    #[inline]
    pub fn pop(&self) -> Option<T> {
        self.0.pop()
    }

    /// Pops the head value if the supplied predicate accepts it.
    #[inline]
    pub fn pop_if<F>(&self, f: &F) -> Option<T>
    where
        F: Fn(&T) -> bool,
    {
        self.0.pop_if(f)
    }
}

// the shared queue state behind a `Sender`/`Receiver` pair
struct Inner<T> {
    head: CachePadded<AtomicPtr<Node<T>>>,
    // only written by the consumer, but read by the producers
    tail: AtomicPtr<Node<T>>,
}

unsafe impl<T: Send> Send for Inner<T> {}
unsafe impl<T: Send> Sync for Inner<T> {}

impl<T> Inner<T> {
    /// Creates a new queue that is safe to share among multiple producers and
    /// one consumer.
    fn new() -> Inner<T> {
        let stub = Node::new(None);
        // there is no handle for the node, so it's ref should be 1 now
        // SAFETY: `stub` was just allocated
        unsafe { &*stub }.refs.store(1, Ordering::Relaxed);
        Inner {
            head: AtomicPtr::new(stub).into(),
            tail: AtomicPtr::new(stub),
        }
    }

    fn push(&self, t: T) -> (Entry<T>, bool) {
        let node = Node::new(Some(t));
        let prev = self.head.swap(node, Ordering::AcqRel);
        // SAFETY: `prev` was the queue head until the swap, and the queue keeps
        // it alive through its list reference until the consumer retires it
        unsafe { (*prev).next.store(node, Ordering::Release) };
        let tail = self.tail.load(Ordering::Relaxed);
        let is_head = std::ptr::eq(tail, prev);
        // SAFETY: `node` was just allocated, so the pointer is not null
        (Entry(unsafe { ptr::NonNull::new_unchecked(node) }), is_head)
    }

    /// if the queue is empty
    #[inline]
    fn is_empty(&self) -> bool {
        let tail = self.tail.load(Ordering::Relaxed);
        // the list is empty
        std::ptr::eq(self.head.load(Ordering::Acquire), tail)
    }

    /// call `f` with the head value
    ///
    /// Removed nodes (tombstones) are skipped, so this returns the first value
    /// that is still queued instead of `None` for 
```

### Core Architecture Module: `may_queue/src/spmc.rs`
```
use crossbeam_utils::{Backoff, CachePadded};
use smallvec::SmallVec;

use crate::atomic::{AtomicPtr, AtomicUsize};

use std::cell::{Cell, UnsafeCell};
use std::fmt;
use std::marker::PhantomData;
use std::mem::MaybeUninit;
use std::panic::{RefUnwindSafe, UnwindSafe};
use std::ptr;
use std::sync::atomic::Ordering;
use std::sync::Arc;

/// Number of slots in each block.
pub const BLOCK_SIZE: usize = 1 << BLOCK_SHIFT;
/// Mask for the slot offset within a block.
pub const BLOCK_MASK: usize = BLOCK_SIZE - 1;
/// Log2 of [`BLOCK_SIZE`].
pub const BLOCK_SHIFT: usize = 5;

/// High bit of `Head::index` used while a consumer moves the head pointer to
/// the next block. It prevents other consumers from reserving slots until the
/// block pointer is updated.
///
/// The index itself is kept in `0..HEAD_SWITCH` and wraps to 0 via
/// `INDEX_MASK`. Since `BLOCK_SIZE` divides `HEAD_SWITCH`, the wrap lands on a
/// block boundary and reuses the same last-slot handoff. This gives ~2^63
/// pushes on 64-bit and ~2^31 on 32-bit before the numeric index repeats; a
/// thread stalled across a full cycle could still revisit a cached block
/// pointer, the same theoretical ABA window crossbeam accepts on its `usize`
/// fallback.
const HEAD_SWITCH: usize = 1 << (usize::BITS - 1);

/// Mask that keeps an index in `0..HEAD_SWITCH`.
const INDEX_MASK: usize = HEAD_SWITCH - 1;

/// Number of ring positions from `from` to `to`, wrapping at `HEAD_SWITCH`.
#[inline]
fn wrap_distance(from: usize, to: usize) -> usize {
    to.wrapping_sub(from) & INDEX_MASK
}

/// A slot in a block.
struct Slot<T> {
    /// The value.
    value: UnsafeCell<MaybeUninit<T>>,
}

/// a block node contains a bunch of items stored in a array
/// this could make the malloc/free not that frequent, also
/// the array could speed up list operations
#[repr(align(32))]
struct BlockNode<T> {
    data: [Slot<T>; BLOCK_SIZE],
    used: AtomicUsize,
    next: AtomicPtr<BlockNode<T>>,
}

/// we don't implement the block node Drop trait
/// the queue is responsible to drop all the items
/// and would call its get() method for the dropping
impl<T> BlockNode<T> {
    /// Allocate the block directly on the heap.
    ///
    /// `Box::new(BlockNode { .. })` first materialises the whole node -
    /// BLOCK_SIZE slots of `T` - on the caller's stack and then moves it to
    /// the heap. With a large `T` on a small coroutine stack that is a
    /// guard-page hit at an arbitrary push, and a coroutine killed by stack
    /// overflow does not unwind, so the queue is left corrupted mid-push
    /// and every later consumer blocks forever.
    ///
    /// `alloc_zeroed` never touches the stack: zeroed memory is a valid
    /// state for every field here (atomics at 0 / null, `MaybeUninit`
    /// slots), and any non-zero field is written through a raw pointer, so
    /// no `BlockNode` value ever exists on the stack. Blocks are freed with
    /// `Box::from_raw`, which pairs with the global allocator used here.
    fn new() -> *mut BlockNode<T> {
        unsafe {
            let layout = std::alloc::Layout::new::<BlockNode<T>>();
            let ptr = std::alloc::alloc_zeroed(layout).cast::<BlockNode<T>>();
            if ptr.is_null() {
                std::alloc::handle_alloc_error(layout);
            }
            ptr::addr_of_mut!((*ptr).used).write(AtomicUsize::new(BLOCK_SIZE));
            ptr
        }
    }

    /// write index with data
    #[inline]
    fn set(&self, index: usize, v: T) {
        debug_assert!(index < BLOCK_SIZE);
        unsafe {
            let data = self.data.get_unchecked(index & BLOCK_MASK);
            data.value.get().write(MaybeUninit::new(v));
        }
    }

    /// read out indexed value
    /// this would make the underlying data dropped when it get out of scope
    #[inline]
    fn get(&self, id: usize) -> T {
        debug_assert!(id < BLOCK_SIZE);
        unsafe {
            let data = self.data.get_unchecked(id);
            data.value.get().read().assume_init()
        }
    }

    /// make a range slots read
    /// if all slots read, then we can safely free the block
    #[inline]
    fn mark_slots_read(&self, size: usize) -> bool {
        // AcqRel so the thread that frees the block sees all the reads from the other threads
        let old = self.used.fetch_sub(size, Ordering::AcqRel);
        old == size
    }

    #[inline]
    fn copy_to_bulk(&self, start: usize, len: usize) -> SmallVec<[T; BLOCK_SIZE]> {
        let start = start & BLOCK_MASK;
        (start..start + len).map(|id| self.get(id)).collect()
    }
}

/// Consumer position. `index` is a ring counter in `0..HEAD_SWITCH` and is the
/// only field used in the reservation CAS, so pointer reuse cannot cause ABA
/// within a cycle. `block` is a hint pointing to the block containing `index`;
/// it is updated under `HEAD_SWITCH`.
#[derive(Debug)]
struct Head<T> {
    /// Global index of the next pop (top bit is `HEAD_SWITCH` while moving).
    index: AtomicUsize,
    /// Block containing the next pop index.
    block: AtomicPtr<BlockNode<T>>,
}

/// Producer position. Only the single producer reads or writes `block`, and
/// only the producer writes `index`.
#[derive(Debug)]
struct Tail<T> {
    /// Global index of the next push.
    index: AtomicUsize,
    /// Block that receives the next push.
    block: AtomicPtr<BlockNode<T>>,
}

/// spmc unbounded queue
#[derive(Debug)]
pub struct Queue<T> {
    // ----------------------------------------
    // use for pop
    // Unlike `mpsc::Tail`, whose `index` and `block` each have their own cache
    // line, `Head` keeps both fields in one `CachePadded` region: every pop
    // touches both, and splitting them measured 3-9% slower.
    head: CachePadded<Head<T>>,

    // -----------------------------------------
    // use for push
    // Single producer, but kept on its own line because consumers load
    // `tail.index` on every pop.
    tail: CachePadded<Tail<T>>,

    /// Indicates that dropping a `Queue<T>` may drop values of type `T`.
    _marker: PhantomData<T>,
}

unsafe impl<T: Send> Send for Queue<T> {}
unsafe impl<T: Send> Sync for Queue<T> {}

// The atomic fields contain `UnsafeCell`; `T` is never exposed via `&self`.
impl<T> RefUnwindSafe for Queue<T> {}

impl<T> Queue<T> {
    /// create an spmc queue
    pub fn new() -> Self {
        let init_block = BlockNode::<T>::new();
        Queue {
            head: Head {
                index: AtomicUsize::new(0),
                block: AtomicPtr::new(init_block),
            }
            .into(),
            tail: Tail {
                index: AtomicUsize::new(0),
                block: AtomicPtr::new(init_block),
            }
            .into(),
            _marker: PhantomData,
        }
    }

    /// push a value to the back of queue
    ///
    /// # Safety
    ///
    /// This queue is single-producer: callers must guarantee that at most one
    /// thread calls `push` at a time, and that calls made from different
    /// threads are ordered by a happens-before edge (for example by moving the
    /// unique producer handle to the next thread). Concurrent producers race
    /// on the tail position and on the slot being written.
    ///
    /// Safe access is provided through [`Local::push_back`].
    pub unsafe fn push(&self, v: T) {
        // SAFETY: the caller guarantees there is no concurrent producer, and
        // all previous producer mutations happened-before this call.
        let push_index = unsafe { self.tail.index.unsync_load() };
        let block_ptr = unsafe { self.tail.block.unsync_load() };
        let block = unsafe { &*block_ptr };
        let id = push_index & BLOCK_MASK;
        // store the data
        block.set(id, v);

        let new_index = (push_index + 1) & INDEX_MASK;
        if new_index & BLOCK_MASK == 0 {
            // alloc new block node if the tail is full
            let new_block = BlockNode::new();
            // publish the next block before the tail index moves into it
            block.next.store(new_block, Ordering::Release);
            self.tail.block.store(new_block, Ordering::Relaxed);
        }

        // commit the push, this also publishes the stored value
        self.tail.index.store(new_index, Ordering::Release);
    }

    /// pop from the queue, if it's empty return None
    pub fn pop(&self) -> Option<T> {
        self.pop_with_tail(None)
    }

    /// pop from the queue, if it's empty return None
    fn local_pop(&self) -> Option<T> {
        // local pop only runs on the producer thread, so the tail is not changed
        let tail_index = unsafe { self.tail.index.unsync_load() };
        self.pop_with_tail(Some(tail_index))
    }

    /// Shared implementation of `pop` and `local_pop`.
    ///
    /// `local_tail` is `Some(tail_index)` only for the single-producer local
    /// path, whose unsynchronized tail snapshot never changes. `None` is the
    /// concurrent path: the tail is loaded after the head and refreshed after
    /// contention or a block handoff.
    fn pop_with_tail(&self, local_tail: Option<usize>) -> Option<T> {
        let backoff = Backoff::new();
        let mut head_index = self.head.index.load(Ordering::Acquire);
        let mut tail_index = match local_tail {
            Some(tail_index) => tail_index,
            None => self.tail.index.load(Ordering::Acquire),
        };
        let reload_tail = local_tail.is_none();
        loop {
            if head_index & HEAD_SWITCH != 0 {
                backoff.snooze();
                head_index = self.head.index.load(Ordering::Acquire);
                if reload_tail {
                    tail_index = self.tail.index.load(Ordering::Acquire);
                }
                continue;
            }
            if head_index == tail_index {
                return None;
            }
            let block_ptr = self.head.block.load(Ordering::Acquire);
            let id = head_index & BLOCK_MASK;
            let new_index = (hea
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #39** (2018-03-04): **support send io ojbect to thread context that was created in coroutine context**
  *Symptoms*: currently if send an io object that initialized in coroutine context to a thread context, it will trigger a core dump. This was caused by wrongly assuming the context when initialize the io object. however detect run time context every time call read/write would hurt the performance a little.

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

### Incident Patch 1: `77b574a7` (2026-12-21)
**Commit Message**: fix(queue): address 0.3.0 review findings

- Replace AtomicOption's boxed AtomicCell fallback with AtomicPtr and
  release boxed values in Drop, preserving pointer provenance for
  strict-provenance Miri while staying lock-free
- Make spmc::Local drop check emptiness without popping an entry
- Accumulate mpsc/spmc bench sums in u64 to avoid 32-bit overflow
- Fix mpsc_list_v1 link-bit constants/comment
- Document mpsc legacy/ring ABA caveats in public module docs

**File**: `CHANGES.md` (modified, +1/-0)
```diff
@@ -31,6 +31,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 
 ### Fixed
 
+- fix `may_queue`'s `AtomicOption` boxed fallback to store the boxed value behind an `AtomicPtr` instead of `AtomicCell<Option<Box<T>>>`, preserving pointer provenance for strict-provenance Miri while staying lock-free, and make `spmc::Local` drop check emptiness without popping an entry; also fix 32-bit overflow in `may_queue`'s nightly bench tests
 - fix a Windows io busy loop when an IOCP completion resumes the coroutine before `subscribe` returns: waiters are no longer moved out of their stack slot in `done` and drop their `DelayDrop` guard first, so the concurrent guard drop is observed instead of spinning in `yield_now`; add a deterministic regression test for the concurrent-resume race
 - apply the same waiter-race fix to the Linux `io_uring` adapters (keep waiters in place across `done` and drop `DelayDrop` first), covering cross-shard submissions from the plain-thread/proxy and timer-thread paths; add a matching concurrent-resume regression test
 - treat the generator's forced unwind of a dropped suspended coroutine as a coroutine cancellation, so the stack-local guards it drops do not poison the sync primitives (the existing `generator = "0.8.12"` requirement picks up the generator behavior automatically)
```

**File**: `docs/queue_handoff.md` (modified, +6/-4)
```diff
@@ -464,10 +464,12 @@ intentionally changing public `BLOCK_SIZE`.
    and documented in `TAIL_SWITCH`/`HEAD_SWITCH`). If strict soundness is
    required, revisit 64-bit `Index`/`AtomicIndex` (`AtomicU64` where
    available) or `portable-atomic`; see rejected approaches.
-5. **Full Miri**: `cargo +nightly miri test -p may_queue` still fails on the
-   pre-existing `atomic_option::tests::boxed_concurrent_hand_off` Miri issue
-   (unrelated). Targeted mpsc/spmc wrap and stress tests pass (see
-   commands below).
+5. **Full Miri**: the boxed `AtomicOption` fallback now stores the boxed value
+   behind an `AtomicPtr`, preserving pointer provenance, so the pre-existing
+   `atomic_option::tests::boxed_concurrent_hand_off` Miri failure is fixed;
+   `cargo +nightly miri test -p may_queue --lib` and
+   `cargo +nightly miri test -p may_queue --test block_alloc_stack` pass.
+   Targeted mpsc/spmc wrap and stress tests also pass (see commands below).
 6. **`mpsc_list_v1.rs`** remains untouched and was not reviewed for
    ABA/reclamation issues in this pass; `mpsc_list.rs` was removed.
 7. **Minor docs**: `mpsc::Queue::len` doc could note approximate under
```

**File**: `may_queue/CHANGES.md` (modified, +13/-0)
```diff
@@ -5,6 +5,19 @@ All notable changes to `may_queue` will be documented in this file.
 The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
 and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
 
+## [Unreleased]
+
+### Changed
+
+- Clarify the `mpsc` module and backend docs on the 64-bit packed-pointer provenance/ABA caveat and the non-64-bit theoretical index-wrap ABA window
+- Fix the `mpsc_list_v1` reference/link-bit comment and name the link-bit and reference-count mask constants explicitly
+
+### Fixed
+
+- Use an `AtomicPtr` for `AtomicOption`'s boxed fallback instead of `AtomicCell<Option<Box<T>>>`, preserving pointer provenance so the concurrent hand-off passes under strict-provenance Miri while remaining lock-free, and drop any boxed value in `AtomicOption::drop`
+- Make dropping a non-empty `spmc::Local` panic without popping and dropping one queued entry first
+- Accumulate popped values in `u64` in the `mpsc`/`spmc` nightly bench tests so they do not overflow `usize` on 32-bit targets
+
 ## [0.3.0] - 2026-12-21
 
 Breaking release. Redesigns `mpsc`/`spmc` for ABA-free safety, adds split
```

**File**: `may_queue/src/atomic_option.rs` (modified, +73/-20)
```diff
@@ -1,31 +1,30 @@
 use crossbeam_utils::atomic::AtomicCell;
-
-// the boxed fallback must itself be lock-free, otherwise it would serialize
-// through `AtomicCell`'s process-wide sharded lock just like the inline path
-const _: () = assert!(AtomicCell::<Option<Box<()>>>::is_lock_free());
+use std::ptr;
+use std::sync::atomic::{AtomicPtr, Ordering};
 
 /// A minimal atomic `Option<T>`.
 ///
 /// Used by `may`'s synchronization primitives as a single-slot hand-off, and
 /// by the mpsc list as the node value slot. When `Option<T>` fits
 /// `AtomicCell`'s atomic path the value is stored inline and the cell is
-/// lock-free. Otherwise the value is boxed, so the cell stores a pointer and
+/// lock-free. Otherwise the value is boxed behind an `AtomicPtr`, so the slot
 /// is still lock-free instead of falling back to `AtomicCell`'s process-wide
-/// sharded lock. The boxed path pays one allocation per stored value; it is
-/// only reached by the instantiations whose value is too big for an atomic
+/// sharded lock, and the pointer keeps its provenance instead of being
+/// transmuted through an integer atomic (which strict-provenance tools such
+/// as Miri reject). The boxed path pays one allocation per stored value; it
+/// is only reached by the instantiations whose value is too big for an atomic
 /// word (coroutine result packets, panic payloads and oversized queue values).
 ///
-/// The operations carry the backing `AtomicCell`'s orderings: `store` is a
-/// release store and `swap`/`take` are acq-rel read-modify-writes. They are
-/// not sequentially consistent, so a two-sided handshake that must not let
-/// each side miss the other (the io `wait`/`io_flag` handshake, for example)
-/// pairs its operations with a `fence(SeqCst)` on both sides.
+/// The operations carry the backing atomics' orderings: `store` is a release
+/// store and `swap`/`take` are acq-rel read-modify-writes. They are not
+/// sequentially consistent, so a two-sided handshake that must not let each
+/// side miss the other (the io `wait`/`io_flag` handshake, for example) pairs
+/// its operations with a `fence(SeqCst)` on both sides.
 pub struct AtomicOption<T> {
     /// The inline, lock-free slot used when `Option<T>` fits an atomic word.
     cell: AtomicCell<Option<T>>,
-    /// The pointer-sized fallback used otherwise; `Option<Box<T>>` is always
-    /// lock-free.
-    boxed: AtomicCell<Option<Box<T>>>,
+    /// The pointer-sized fallback used otherwise.
+    boxed: AtomicPtr<T>,
 }
 
 impl<T> AtomicOption<T> {
@@ -38,7 +37,7 @@ impl<T> AtomicOption<T> {
     pub const fn none() -> AtomicOption<T> {
         AtomicOption {
             cell: AtomicCell::new(None),
-            boxed: AtomicCell::new(None),
+            boxed: AtomicPtr::new(ptr::null_mut()),
         }
     }
 
@@ -57,7 +56,11 @@ impl<T> AtomicOption<T> {
         if Self::DIRECT_ATOMIC {
             self.cell.store(Some(t));
         } else {
-            self.boxed.store(Some(Box::new(t)));
+            let new = Box::into_raw(Box::new(t));
+            let old = self.boxed.swap(new, Ordering::AcqRel);
+            if !old.is_null() {
+                drop(unsafe { Box::from_raw(old) });
+            }
         }
     }
 
@@ -67,7 +70,12 @@ impl<T> AtomicOption<T> {
         if Self::DIRECT_ATOMIC {
             self.cell.take()
         } else {
-            self.boxed.take().map(|boxed| *boxed)
+            let old = self.boxed.swap(ptr::null_mut(), Ordering::AcqRel);
+            if old.is_null() {
+                None
+            } else {
+                Some(unsafe { *Box::from_raw(old) })
+            }
         }
     }
 
@@ -77,7 +85,13 @@ impl<T> AtomicOption<T> {
         if Self::DIRECT_ATOMIC {
             self.cell.swap(Some(t))
         } else {
-            self.boxed.swap(Some(Box::new(t))).map(|boxed| *boxed)
+            let new = Box::into_raw(Box::new(t));
+            let old = self.boxed.swap(new, Ordering::AcqRel);
+            if old.is_null() {
+                None
+            } else {
+                Some(unsafe { *Box::from_raw(old) })
+            }
         }
     }
 
@@ -87,7 +101,19 @@ impl<T> AtomicOption<T> {
         if Self::DIRECT_ATOMIC {
             self.cell.store(None);
         } else {
-            self.boxed.store(None);
+            let old = self.boxed.swap(ptr::null_mut(), Ordering::AcqRel);
+            if !old.is_null() {
+                drop(unsafe { Box::from_raw(old) });
+            }
+        }
+    }
+}
+
+impl<T> Drop for AtomicOption<T> {
+    fn drop(&mut self) {
+        let old = *self.boxed.get_mut();
+        if !old.is_null() {
+            drop(unsafe { Box::from_raw(old) });
         }
     }
 }
@@ -157,6 +183,33 @@ mod tests {
         }
     }
 
+    #[test]
+    fn boxed_drop_releases_value() {
+        let drops = Arc::new(AtomicUsize::new(0));
+        let slot = AtomicOption::some(Tracked {
+            tag: 1,
+            drops: drops.clone(),
+            _pad: 0,
+        
```

**File**: `may_queue/src/mpsc/legacy.rs` (modified, +3/-2)
```diff
@@ -208,8 +208,9 @@ struct Tail<T> {
 
 /// An unbounded multi-producer, single-consumer queue.
 ///
-/// On 64-bit targets this uses the original packed-pointer tail algorithm
-/// (see the backend source for the accepted provenance/ABA caveats).
+/// On 64-bit targets this uses the original packed-pointer tail algorithm;
+/// see the [`mpsc`](super) module documentation for the accepted
+/// provenance/ABA caveats.
 #[derive(Debug)]
 pub struct Queue<T> {
     // -----------------------------------------
```

**File**: `may_queue/src/mpsc/mod.rs` (modified, +20/-12)
```diff
@@ -3,10 +3,18 @@
 //! Two backends are selected by pointer width:
 //!
 //! * 64-bit targets use the original packed-pointer tail algorithm
-//!   (`legacy`), the fastest measured implementation; its provenance and ABA
-//!   caveats are documented in the backend source.
+//!   (`legacy`), the fastest measured implementation. The tail packs a block
+//!   pointer and slot id into one atomic word; a stalled producer can observe
+//!   pointer ABA if a freed block address is reused at the same slot id.
+//!   Hardware behaves correctly because the packed word encodes the full
+//!   position, while strict-provenance tools such as Miri may report the
+//!   recycled pointer. `len`/`is_empty`/`peek` use a separate block-start
+//!   atomic and never dereference a block loaded from the packed tail.
 //! * Other targets use the ring-index plus block-hint algorithm (`ring`),
-//!   which only needs `usize` atomics and avoids pointer packing.
+//!   which only needs `usize` atomics and avoids pointer packing. Its index
+//!   wraps every ~2^31 pushes on 32-bit; a thread stalled across a full cycle
+//!   could revisit a block pointer, the same theoretical ABA window crossbeam
+//!   accepts on its `usize` fallback.
 
 #[cfg(target_pointer_width = "64")]
 mod legacy;
@@ -577,7 +585,7 @@ mod test {
             let total_work: usize = if cfg!(miri) { 200 } else { 1_000_000 };
             // create worker threads that generate mono increasing index
             // in other thread the value should be still 100
-            let mut total = 0;
+            let mut total = 0u64;
 
             thread::scope(|s| {
                 let threads = 20;
@@ -593,12 +601,12 @@ mod test {
                 }
                 s.spawn(|| {
                     for _ in 0..total_work {
-                        total += q.block_pop();
+                        total += q.block_pop() as u64;
                     }
                 });
             });
             assert!(q.is_empty());
-            assert_eq!(total, (0..total_work).sum::<usize>());
+            assert_eq!(total, (0..total_work as u64).sum::<u64>());
         });
     }
 
@@ -609,7 +617,7 @@ mod test {
             let total_work: usize = if cfg!(miri) { 200 } else { 1_000_000 };
             // create worker threads that generate mono increasing index
             // in other thread the value should be still 100
-            let mut total = 0;
+            let mut total = 0u64;
 
             thread::scope(|s| {
                 let threads = 20;
@@ -625,12 +633,12 @@ mod test {
                 }
                 s.spawn(|| {
                     for _i in 0..total_work {
-                        total += q.block_pop();
+                        total += q.block_pop() as u64;
                     }
                 });
             });
             assert!(q.is_empty());
-            assert_eq!(total, (0..total_work).sum::<usize>());
+            assert_eq!(total, (0..total_work as u64).sum::<u64>());
         });
     }
 
@@ -667,7 +675,7 @@ mod test {
             let total_work: usize = if cfg!(miri) { 200 } else { 1_000_000 };
             // create worker threads that generate mono increasing index
             // in other thread the value should be still 100
-            let mut total = 0;
+            let mut total = 0u64;
 
             thread::scope(|s| {
                 let threads = 20;
@@ -688,13 +696,13 @@ mod test {
                         let v = unsafe { q.bulk_pop() };
                         size += v.len();
                         for data in v {
-                            total += data;
+                            total += data as u64;
                         }
                     }
                 });
             });
             assert!(q.is_empty());
-            assert_eq!(total, (0..total_work).sum::<usize>());
+            assert_eq!(total, (0..total_work as u64).sum::<u64>());
         });
     }
 }
```

**File**: `may_queue/src/mpsc/ring.rs` (modified, +5/-1)
```diff
@@ -189,7 +189,11 @@ struct Tail<T> {
     block: CachePadded<AtomicPtr<BlockNode<T>>>,
 }
 
-/// mpsc unbounded queue
+/// An unbounded multi-producer, single-consumer queue.
+///
+/// On non-64-bit targets this uses the ring-index plus block-hint algorithm;
+/// see the [`mpsc`](super) module documentation for the theoretical
+/// index-wrap ABA caveat.
 #[derive(Debug)]
 pub struct Queue<T> {
     // -----------------------------------------
```

**File**: `may_queue/src/mpsc_list_v1.rs` (modified, +6/-4)
```diff
@@ -17,9 +17,11 @@ struct Node<T> {
     value: AtomicOption<T>,
     refs: AtomicUsize,
 }
-// linked bit is MSB, ref count is 2 for handle and list
-const REF_INIT: usize = 0x1000_0002;
-const REF_COUNT_MASK: usize = 0x0FFF_FFFF;
+// bit 28 is the linked bit; the low 28 bits hold the ref count, initially 2
+// for the handle and the list
+const LINK_BIT: usize = 0x1000_0000;
+const REF_COUNT_MASK: usize = LINK_BIT - 1;
+const REF_INIT: usize = LINK_BIT | 2;
 
 impl<T> Node<T> {
     fn new(v: Option<T>) -> *mut Node<T> {
@@ -37,7 +39,7 @@ impl<T> Node<T> {
     /// true if the value was not taken out permanently yet
     #[inline]
     fn is_linked(&self) -> bool {
-        self.refs.load(Ordering::Acquire) & !REF_COUNT_MASK != 0
+        self.refs.load(Ordering::Acquire) & LINK_BIT != 0
     }
 
     /// Takes the value out of the node.
```

---

### Incident Patch 2: `03164ea0` (2026-12-21)
**Commit Message**: fix(queue): keep legacy mpsc tail block_start monotonic

**File**: `docs/queue_handoff.md` (modified, +6/-3)
```diff
@@ -17,9 +17,12 @@ two backends selected by pointer width:
   publishes the current tail block's start index (stored after the tail
   pointer store at a block handoff), so `push_index` — and therefore safe
   `len`/`is_empty`/`peek` from any thread — never dereferences a stale
-  packed-tail block snapshot. The accepted provenance/tail-ABA caveats of the
-  original algorithm remain (see the "Findings" and "Rejected approaches"
-  sections below).
+  packed-tail block snapshot. `block_start` is updated with `fetch_max` after
+  the tail pointer store so a producer delayed at a boundary handoff cannot
+  regress it to an older block start after another producer has already
+  filled the new block and published the following start. The accepted
+  provenance/tail-ABA caveats of the original algorithm remain (see the
+  "Findings" and "Rejected approaches" sections below).
 - `mpsc/ring.rs` (`cfg(not(target_pointer_width = "64"))`): the ring-index +
   block-hint algorithm described below, unchanged. Its wrap-specific tests
   (`index_wrap`, `drop_drops_every_value_once_across_wrap`) now live under
```

**File**: `may_queue/src/mpsc/legacy.rs` (modified, +10/-3)
```diff
@@ -197,8 +197,9 @@ impl<T> Head<T> {
 
 /// Multi-producer tail position. `ptr` is the packed `(block | id)` word with
 /// `TAIL_SWITCH` set while the last-slot producer moves to the next block.
-/// `block_start` mirrors the current tail block's start index so `push_index`
-/// can be computed without dereferencing a block snapshot.
+/// `block_start` tracks the current tail block's start index monotonically
+/// (updated with `fetch_max` at handoffs) so `push_index` can be computed
+/// without dereferencing a block snapshot.
 #[derive(Debug)]
 struct Tail<T> {
     ptr: AtomicPtr<BlockNode<T>>,
@@ -307,7 +308,13 @@ impl<T> Queue<T> {
                         // `block_start` before `ptr`, so a reader that sees
                         // this start must also see the new (id 0) tail and
                         // can never pair the new start with the old id 63.
-                        self.tail.block_start.store(next_start, Ordering::Release);
+                        // Use `fetch_max`: another producer can fill the new
+                        // tail block and publish the next start before this
+                        // delayed producer stores here, which must not regress
+                        // `block_start` to an older block.
+                        self.tail
+                            .block_start
+                            .fetch_max(next_start, Ordering::AcqRel);
                     }
                     return;
                 }
```

---

### Incident Patch 3: `9554a86b` (2026-12-21)
**Commit Message**: docs(changelog): fix generator version to 0.8.17

**File**: `CHANGES.md` (modified, +1/-1)
```diff
@@ -33,7 +33,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 - apply the same waiter-race fix to the Linux `io_uring` adapters (keep waiters in place across `done` and drop `DelayDrop` first), covering cross-shard submissions from the plain-thread/proxy and timer-thread paths; add a matching concurrent-resume regression test
 - treat the generator's forced unwind of a dropped suspended coroutine as a coroutine cancellation, so the stack-local guards it drops do not poison the sync primitives (the existing `generator = "0.8.12"` requirement picks up the generator behavior automatically)
 - detect a coroutine stack overflow from the `StackErr` the coroutine ended with, so the process always exits with `stack overflow detected`; the stack usage sample alone missed overflows whose frames did not write the bottom of the stack, and the process kept running with an abandoned coroutine
-- update `generator` to 0.8.16 and detect stack overflows solely with `Generator::is_overflowed`, dropping the stack usage sample check, so a body that panics with `StackErr` is not mistaken for an overflow; stack usage is now only queried for the debug print, not on every coroutine completion; run the stack-overflow test on Windows as well
+- update `generator` to 0.8.17 and detect stack overflows solely with `Generator::is_overflowed`, dropping the stack usage sample check, so a body that panics with `StackErr` is not mistaken for an overflow; stack usage is now only queried for the debug print, not on every coroutine completion; run the stack-overflow test on Windows as well
 
 ## [0.3.53] - 2026-12-02
 
```

#### Recent Merged Pull Requests:
- **PR #133** (2026-12-14): fix: detect a coroutine stack overflow from its StackErr (@casibbald)
- **PR #132** (2026-12-08): fix: remove timed-out waiters from the semaphore queue (@casibbald)
- **PR #131** (2026-10-28): spsc: add Receiver::recv_timeout (@casibbald)
- **PR #130** (2026-10-28): park: keep sub-millisecond timeouts instead of waiting forever (@casibbald)
- **PR #129** (2026-10-26): may_queue: keep block allocation and queue teardown off the calling stack (@casibbald)
- **PR #127** (2026-08-03): Update the generator-rs Version (@BersisSe)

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

## X. queue): address 0.3.0 review findings

**RULE**:
When implementing operations in `CHANGES.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Xudong-Huang/may. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `77b574a7`: queue): address 0.3.0 review findings. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGES.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- fix `may_queue`'s `AtomicOption` boxed fallback to store the boxed value behind an `AtomicPtr` instead of `AtomicCell<Option<Box<T>>>`, preserving pointer provenance for strict-provenance Miri while staying lock-free, and make `spmc::Local` drop check emptiness without popping an entry; also fix 32-bit overflow in `may_queue`'s nightly bench tests
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `77b574a7` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
