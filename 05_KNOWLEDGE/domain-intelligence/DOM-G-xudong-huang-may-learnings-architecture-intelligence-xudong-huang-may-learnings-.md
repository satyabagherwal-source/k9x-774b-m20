# Domain G — Architecture Intelligence: Architecture Intelligence: xudong-huang-may-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xudong-huang-may-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T11:35:12.529Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xudong-huang-may-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xudong-huang-may-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T11:35:12.529Z`  
> **Learning ID**: `LEARN-EVO-xudong-huang-may-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xudong-huang-may-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xudong-huang-may-learnings.md`  
> **Source**: github ([https://github.com/Xudong-Huang/may](https://github.com/Xudong-Huang/may))  
> **Source Version**: `e2398fce`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-20T11:34:55.364Z  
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
> **Harvest Timestamp**: 2026-12-20T11:34:53.117Z  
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

// the boxed fallback must itself be lock-free, otherwise it would serialize
// through `AtomicCell`'s process-wide sharded lock just like the inline path
const _: () = assert!(AtomicCell::<Option<Box<()>>>::is_lock_free());

/// A minimal atomic `Option<T>`.
///
/// Used by `may`'s synchronization primitives as a single-slot hand-off, and
/// by the mpsc list as the node value slot. When `Option<T>` fits
/// `AtomicCell`'s atomic path the value is stored inline and the cell is
/// lock-free. Otherwise the value is boxed, so the cell stores a pointer and
/// is still lock-free instead of falling back to `AtomicCell`'s process-wide
/// sharded lock. The boxed path pays one allocation per stored value; it is
/// only reached by the instantiations whose value is too big for an atomic
/// word (coroutine result packets, panic payloads and oversized queue values).
///
/// The operations carry the backing `AtomicCell`'s orderings: `store` is a
/// release store and `swap`/`take` are acq-rel read-modify-writes. They are
/// not sequentially consistent, so a two-sided handshake that must not let
/// each side miss the other (the io `wait`/`io_flag` handshake, for example)
/// pairs its operations with a `fence(SeqCst)` on both sides.
pub struct AtomicOption<T> {
    /// The inline, lock-free slot used when `Option<T>` fits an atomic word.
    cell: AtomicCell<Option<T>>,
    /// The pointer-sized fallback used otherwise; `Option<Box<T>>` is always
    /// lock-free.
    boxed: AtomicCell<Option<Box<T>>>,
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
            boxed: AtomicCell::new(None),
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
            self.boxed.store(Some(Box::new(t)));
        }
    }

    /// Take the value out of the slot, leaving it empty.
    #[inline]
    pub fn take(&self) -> Option<T> {
        if Self::DIRECT_ATOMIC {
            self.cell.take()
        } else {
            self.boxed.take().map(|boxed| *boxed)
        }
    }

    /// Replace the value in the slot, returning the previous value.
    #[inline]
    pub fn swap(&self, t: T) -> Option<T> {
        if Self::DIRECT_ATOMIC {
            self.cell.swap(Some(t))
        } else {
            self.boxed.swap(Some(Box::new(t))).map(|boxed| *boxed)
        }
    }

    /// Empty the slot, dropping any value.
    #[inline]
    pub fn clear(&self) {
        if Self::DIRECT_ATOMIC {
            self.cell.store(None);
        } else {
            self.boxed.store(None);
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

### Core Architecture Module: `may_queue/src/mpsc.rs`
```
use crossbeam_utils::{Backoff, CachePadded};
use smallvec::SmallVec;

use crate::atomic::{AtomicPtr, AtomicUsize};

use std::cell::{Cell, UnsafeCell};
use std::cmp;
use std::fmt;
use std::marker::PhantomData;
use std::mem::MaybeUninit;
use std::ptr;
use std::sync::atomic::Ordering;
use std::sync::Arc;

/// Number of slots in each block.
pub const BLOCK_SIZE: usize = 1 << BLOCK_SHIFT;
/// Mask for the slot offset within a block.
pub const BLOCK_MASK: usize = BLOCK_SIZE - 1;
/// Log2 of [`BLOCK_SIZE`].
pub const BLOCK_SHIFT: usize = 6;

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

/// mpsc unbounded queue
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

            match self.tail.index.compare_exchange_weak(
                tail_index,
                target,
                Ordering::AcqRel,
                Ordering::Acquire,
            ) {
                Ok(_) => {
                    let block = unsafe { &*block_ptr };
                    if id == BLOCK_MASK {
                        let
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
// linked bit is MSB, ref count is 2 for handle and list
const REF_INIT: usize = 0x1000_0002;
const REF_COUNT_MASK: usize = 0x0FFF_FFFF;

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
        self.refs.load(Ordering::Acquire) & !REF_COUNT_MASK != 0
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
    /// that is still queued instead of `None` for a node that `remove` already
    /// claimed. The value is taken out while `f` runs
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

### Core Architecture Module: `may_queue/src/spsc.rs`
```
use crossbeam_utils::CachePadded;
use smallvec::SmallVec;

use crate::atomic::{AtomicPtr, AtomicUsize};

use std::cell::Cell;
use std::cell::UnsafeCell;
use std::cmp;
use std::fmt;
use std::marker::PhantomData;
use std::mem::MaybeUninit;
use std::panic::{RefUnwindSafe, UnwindSafe};
#[cfg(feature = "inner_cache")]
use std::ptr;
use std::sync::atomic::Ordering;
use std::sync::Arc;

/// Number of slots in each block.
pub const BLOCK_SIZE: usize = 1 << BLOCK_SHIFT;
/// Mask for the slot offset within a block.
pub const BLOCK_MASK: usize = BLOCK_SIZE - 1;
/// Log2 of [`BLOCK_SIZE`].
pub const BLOCK_SHIFT: usize = 5;

/// A slot in a block.
struct Slot<T> {
    /// The value.
    value: UnsafeCell<MaybeUninit<T>>,
}

/// a block node contains a bunch of items stored in a array
/// this could make the malloc/free not that frequent, also
/// the array could speed up list operations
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
    fn new() -> *mut BlockNode<T> {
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
    fn set(&self, index: usize, v: T) {
        unsafe {
            let data = self.data.get_unchecked(index & BLOCK_MASK);
            data.value.get().write(MaybeUninit::new(v));
        }
    }

    /// peek the indexed value
    /// not safe if pop out a value when hold the data ref
    #[inline]
    unsafe fn peek(&self, index: usize) -> &T {
        let data = self.data.get_unchecked(index & BLOCK_MASK);
        (*data.value.get()).assume_init_ref()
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

    #[inline]
    fn copy_to_bulk(&self, start: usize, len: usize) -> SmallVec<[T; BLOCK_SIZE]> {
        let start = start & BLOCK_MASK;
        (start..start + len).map(|id| self.get(id)).collect()
    }
}

/// Return the end index and length of the next bulk within one block.
///
/// Indices are wrapped, so `end` may be numerically smaller than `start`
/// after the queue index wraps around.
#[inline]
fn bulk_range(start: usize, end: usize) -> (usize, usize) {
    let len = end.wrapping_sub(start);
    let block_remaining = BLOCK_SIZE - (start & BLOCK_MASK);
    let len = cmp::min(len, block_remaining);
    (start.wrapping_add(len), len)
}

/// A position in a queue.
#[derive(Debug)]
struct Position<T> {
    /// The index in the queue.
    index: AtomicUsize,

    /// The block in the linked list.
    block: AtomicPtr<BlockNode<T>>,
}

impl<T> Position<T> {
    fn new(block: *mut BlockNode<T>) -> Self {
        Position {
            index: AtomicUsize::new(0),
            block: AtomicPtr::new(block),
        }
    }
}

/// spsc unbounded queue
///
/// `Queue` is `Send` but not `Sync`: it can be moved to another thread, but
/// must not be shared between threads while it is in use. Use [`Queue::split`]
/// to obtain a [`Sender`]/[`Receiver`] pair for cross-thread use.
///
/// ```compile_fail,E0277
/// fn assert_sync<T: Sync>() {}
/// assert_sync::<may_queue::spsc::Queue<i32>>();
/// ```
#[derive(Debug)]
pub struct Queue<T> {
    // -----------------------------------------
    // use for push
    tail: CachePadded<Position<T>>,

    // ----------------------------------------
    // use for pop
    // padded so consumer head updates do not share a cache line with the
    // producer-only inner_cache fields below
    head: CachePadded<Position<T>>,

    // only used to track node, updated by producer
    #[cfg(feature = "inner_cache")]
    first: AtomicPtr<BlockNode<T>>,
    // node between first and head, update by producer
    #[cfg(feature = "inner_cache")]
    last_head: AtomicPtr<BlockNode<T>>,

    /// Indicates that dropping a `Queue<T>` may drop values of type `T`.
    _marker: PhantomData<T>,

    // `Cell<()>` is `Send` but `!Sync`. The producer and consumer sides use
    // unsynchronized loads/stores, so a `Queue` must never be shared.
    _not_sync: PhantomData<Cell<()>>,
}

// The atomic fields contain `UnsafeCell`; `T` is never exposed via `&self`.
impl<T> RefUnwindSafe for Queue<T> {}

impl<T> Queue<T> {
    /// create a spsc queue
    pub fn new() -> Self {
        let init_block = BlockNode::<T>::new();
        Queue {
            head: Position::new(init_block).into(),
            tail: Position::new(init_block).into(),
            #[cfg(feature = "inner_cache")]
            first: AtomicPtr::new(init_block),
            #[cfg(feature = "inner_cache")]
            last_head: AtomicPtr::new(init_block),

            _marker: PhantomData,
            _not_sync: PhantomData,
        }
    }

    #[inline]
    #[cfg(feature = "inner_cache")]
    fn alloc_node(&self) -> *mut BlockNode<T> {
        let first = unsafe { self.first.unsync_load() };
        let mut last_head = unsafe { self.last_head.unsync_load() };
        if !ptr::eq(first, last_head) {
            let next = unsafe { (*first).next.unsync_load() };
            self.first.store(next, Ordering::Relaxed);
            // first.next.store(ptr::null_mut(), Ordering::Relaxed);
            return first;
        }

        // the consumer updates the head concurrently, and has finished reading the blocks before it
        last_head = self.head.block.load(Ordering::Acquire);
        self.last_head.store(last_head, Ordering::Relaxed);

        if !ptr::eq(first, last_head) {
            let next = unsafe { (*first).next.unsync_load() };
            self.first.store(next, Ordering::Relaxed);
            // first.next.store(ptr::null_mut(), Ordering::Relaxed);
            first
        } else {
            BlockNode::new()
        }
    }

    /// push a value to the queue
    pub fn push(&self, v: T) {
        let tail = unsafe { &*self.tail.block.unsync_load() };
        let push_index = unsafe { self.tail.index.unsync_load() };
        // store the data
        tail.set(push_index, v);

        // alloc new block node if the tail is full
        let new_index = push_index.wrapping_add(1);
        if new_index & BLOCK_MASK == 0 {
            #[cfg(not(feature = "inner_cache"))]
            let new_tail = BlockNode::new();
            #[cfg(feature = "inner_cache")]
            let new_tail = self.alloc_node();
            tail.next.store(new_tail, Ordering::Relaxed);
            self.tail.block.store(new_tail, Ordering::Relaxed);
        }

        // commit the push, this also publishes the stored value
        self.tail.index.store(new_index, Ordering::Release);
    }

    /// Peek the head value.
    ///
    /// Returns `None` if the queue is empty. The producer may continue pushing
    /// to the tail while the returned reference is held.
    ///
    /// # Safety
    ///
    /// Caller must ensure single-consumer access and that no pop/bulk_pop runs
    /// while the returned reference is held.
    #[inline]
    pub unsafe fn peek(&self) -> Option<&T> {
        let index = unsafe { self.head.index.unsync_load() };
        let push_index = self.tail.index.load(Ordering::Acquire);
        if index == push_index {
            return None;
        }

        let head = unsafe { &*self.head.block.unsync_load() };
        Some(unsafe { head.peek(index) })
    }

    /// pop from the queue, if it's empty return None
    pub fn pop(&self) -> Option<T> {
        let index = unsafe { self.head.index.unsync_load() };
        let push_index = self.tail.index.load(Ordering::Acquire);
        if index == push_index {
            return None;
        }

        let head_ptr = unsafe { self.head.block.unsync_load() };
        let head = unsafe { &*head_ptr };
        // get the data
        let v = head.get(index & BLOCK_MASK);

        let new_index = index.wrapping_add(1);
        // we need to free the old head if it get empty
        if new_index & BLOCK_MASK == 0 {
            let new_head = head.next.load(Ordering::Relaxed);
            // assert!(!new_head.is_null());
            #[cfg(not(feature = "inner_cache"))]
            let _unused_head = unsafe { Box::from_raw(head_ptr) };
            self.head.block.store(new_head, Ordering::Release);
        }

        // commit the pop
        self.head.index.store(new_index, Ordering::Relaxed);

        Some(v)
    }

    /// Get the size of the queue.
    ///
    /// The result is approximate when the producer and consumer run
    /// concurrently: the head and tail indices are loaded separately.
    #[inline]
    pub fn len(&self) -> usize {
        let pop_index
```

### Core Architecture Module: `src/cqueue.rs`
```
//! A select-style event queue for scoped coroutines.
//!
//! [`scope`] creates a [`Cqueue`]. Each selector added with [`Cqueue::add`]
//! (usually through the `cqueue_add!` / `cqueue_add_oneshot!` macros) runs as
//! a coroutine: its *top half* runs until it calls [`EventSender::send`], which
//! queues an event and suspends the selector. [`Cqueue::poll`] later resumes
//! that selector's *bottom half* on the polling coroutine, so bottom halves
//! run sequentially and only on the poller.
//!
//! # Constraints
//!
//! * Only one coroutine/thread may call [`Cqueue::poll`] on a given cqueue: the
//!   event queue has a single consumer and `to_wake` holds a single waiter.
//! * Selectors must all be registered before polling starts, and the cqueue
//!   has a single owner: [`Cqueue::add`] must not run concurrently with
//!   another `add` or with `poll`. Debug builds assert this.
//! * An [`EventSender`] must only be used from the selector coroutine it was
//!   passed to. It is `Send` because the selector closure captures it, but
//!   `send` yields the *current* coroutine, so using it from another coroutine
//!   would resume the wrong one.
//! * A panic in a selector is re-raised by a later [`Cqueue::poll`], or by
//!   `Drop` after every selector has been cancelled and drained; only the
//!   first selector panic is propagated. If the thread is already unwinding,
//!   the panic is dropped instead of aborting the process.

use std::any::Any;
use std::panic;
use std::sync::atomic::{AtomicBool, AtomicUsize, Ordering};
use std::sync::Arc;
use std::time::{Duration, Instant};

use crate::cancel::Cancel;
use crate::coroutine_impl::{
    current_cancel_data, run_coroutine, Coroutine, CoroutineImpl, EventSource,
};
use crate::join::JoinHandle;
use crate::scoped::spawn_unsafe;
use crate::sync::Mutex;
use crate::sync::{AtomicOption, Blocker};
use crate::yield_now::yield_with;

use generator::Error;
use may_queue::mpsc::Queue;

/// The list of possible reasons that `poll` could not return an event.
#[derive(PartialEq, Eq, Clone, Copy, Debug)]
pub enum PollError {
    /// The cqueue has no ready event and the timeout expired; an event may
    /// become available in the future.
    Timeout,

    /// All select coroutines associated with this cqueue have finished, so no
    /// more events can be received unless new select coroutines are added with
    /// [`Cqueue::add`].
    Finished,
}

/// This enumeration is the list of the possible reasons that an event
/// is generated
#[derive(PartialEq, Eq, Clone, Copy, Debug)]
enum EventKind {
    /// the select coroutine has successfully generated an event from its top
    /// half, so its bottom half can be continued by `poll`
    Normal,

    /// indicates a select coroutine is finished
    Done,
}

/// The event that `poll` returns. Events are generated when a select coroutine
/// reaches [`EventSender::send`] in its top half.
///
/// Returned events never own the coroutine: the bottom half has already run by
/// the time `poll` returns it.
#[derive(Debug)]
pub struct Event {
    /// the token associated with the select coroutine
    pub token: usize,
    /// the select coroutine can use it to pass extra data with the caller
    pub extra: usize,
    /// id of the select coroutine, used internally to locate the JoinHandle
    id: usize,
    /// the event type
    kind: EventKind,
    // the suspended coroutine that will run the bottom half, if any
    co: Option<CoroutineImpl>,
}

impl Event {
    /// continue the select coroutine with its bottom half
    /// when `poll` got a Normal event, should always call it first
    fn continue_bottom(&mut self) {
        if let Some(co) = self.co.take() {
            run_coroutine(co);
        }
    }
}

/// A handle to a select coroutine.
///
/// Dropping the handle does not stop the coroutine: use [`Selector::remove`]
/// to cancel it. Cancellation is asynchronous, so events already queued may
/// still be delivered before the coroutine finishes.
pub struct Selector {
    co: Coroutine,
}

impl Selector {
    /// Terminate the select coroutine.
    ///
    /// This cancels the coroutine; it is removed from the cqueue
    /// asynchronously, once it reaches a cancellation point.
    pub fn remove(self) {
        unsafe { self.co.cancel() };
    }
}

/// Per-selector handle used to communicate with the cqueue.
///
/// Created by [`Cqueue::add`] and passed to the selector closure. It must only
/// be used by that selector coroutine.
pub struct EventSender<'a> {
    // index of the select coroutine
    id: usize,
    // associated token, passed from `add`
    token: usize,
    // the select coroutine can use it to pass extra data to the caller
    extra: AtomicUsize,
    // the mpsc event queue to collect the events
    cqueue: &'a Cqueue,
}

unsafe impl Send for EventSender<'_> {}

impl EventSender<'_> {
    /// Get the token.
    pub fn get_token(&self) -> usize {
        self.token
    }

    /// Publish an event and suspend until `poll` has run the bottom half.
    ///
    /// # Panics
    ///
    /// Panics if called outside a coroutine context.
    pub fn send(&self, extra: usize) {
        let cancel = current_cancel_data();
        cancel.check_cancel();
        self.extra.store(extra, Ordering::Relaxed);
        yield_with(self);
    }
}

impl EventSource for EventSender<'_> {
    fn subscribe(&mut self, co: CoroutineImpl) {
        // Publish before waking: the poller re-checks the queue after
        // registering its blocker, so either order is observed.
        self.cqueue.ev_queue.push(Event {
            id: self.id,
            token: self.token,
            extra: self.extra.load(Ordering::Relaxed),
            kind: EventKind::Normal,
            co: Some(co),
        });
        if let Some(w) = self.cqueue.to_wake.take() {
            w.unpark();
        }
    }

    fn yield_back(&self, _cancel: &'static Cancel) {
        // ignore the cancel to let the bottom half get processed
    }
}

impl Drop for EventSender<'_> {
    // when the select coroutine finishes this drop is triggered
    fn drop(&mut self) {
        self.cqueue.ev_queue.push(Event {
            id: self.id,
            token: self.token,
            extra: self.extra.load(Ordering::Relaxed),
            kind: EventKind::Done,
            co: None,
        });
        // Publish the done event before decrementing `cnt`: the polling side
        // reads `cnt` with acquire ordering and re-checks the queue, so it
        // cannot report `Finished` while this event is still invisible.
        self.cqueue.cnt.fetch_sub(1, Ordering::Release);
        if let Some(w) = self.cqueue.to_wake.take() {
            w.unpark();
        }
    }
}

/// Debug-only guard asserting that a cqueue has a single owner: `add` and
/// `poll` must not run concurrently.
#[cfg(debug_assertions)]
struct BusyGuard<'a>(&'a AtomicBool);

#[cfg(debug_assertions)]
impl<'a> BusyGuard<'a> {
    fn acquire(flag: &'a AtomicBool, what: &str) -> Self {
        if flag.swap(true, Ordering::SeqCst) {
            panic!("Cqueue::{what} called concurrently with add/poll, which is not supported");
        }
        BusyGuard(flag)
    }
}

#[cfg(debug_assertions)]
impl Drop for BusyGuard<'_> {
    fn drop(&mut self) {
        self.0.store(false, Ordering::SeqCst);
    }
}

/// The event queue for the select model.
///
/// Created by [`scope`]; a single coroutine/thread polls it while the select
/// coroutines publish events.
pub struct Cqueue {
    // the mpsc queue that transfers events
    ev_queue: Queue<Event>,
    // thread/coroutine for wake up
    to_wake: AtomicOption<Arc<Blocker>>,
    // track how many coroutines are left
    cnt: AtomicUsize,
    // store the select coroutine handles
    selectors: Mutex<Vec<Option<JoinHandle<()>>>>,
    // total created select coroutines
    total: AtomicUsize,
    // set once a selector panic has escaped through `poll`; later panics are
    // not re-raised
    is_panicking: AtomicBool,
    // set while `drop` cancels and drains the selectors; a selector panic is
    // recorded in `panic_data` instead of unwinding in the middle of the drain
    draining: AtomicBool,
    // the first selector panic recorded during the drain
    panic_data: AtomicOption<Box<dyn Any + Send>>,
    // debug-only guard that `add`/`poll` are not used concurrently
    #[cfg(debug_assertions)]
    busy: AtomicBool,
}

impl Cqueue {
    /// Register a select coroutine with the cqueue.
    ///
    /// The `cqueue_add!` and `cqueue_add_oneshot!` macros should be used to
    /// create select coroutines correctly. All `add` calls must be sequential
    /// and must not overlap with [`Cqueue::poll`]: debug builds assert this.
    pub fn add<'a, F>(&self, token: usize, f: F) -> Selector
    where
        F: FnOnce(EventSender) + Send + 'a,
    {
        #[cfg(debug_assertions)]
        let _busy = BusyGuard::acquire(&self.busy, "add");

        let sender = EventSender {
            id: self.total.load(Ordering::Relaxed),
            token,
            extra: 0.into(),
            cqueue: self,
        };
        let h = unsafe { spawn_unsafe(move || f(sender)) };
        let co = h.coroutine().clone();
        self.cnt.fetch_add(1, Ordering::Release);

        self.total.fetch_add(1, Ordering::Relaxed);
        self.selectors.lock().unwrap().push(Some(h));
        Selector { co }
    }

    // when the select coroutine is done, check the panic status
    // if it's panicked, re throw the panic data
    fn check_panic(&self, id: usize) {
        if self.is_panicking.load(Ordering::Relaxed) {
            return;
        }

        // Take the handle and release the `selectors` lock before joining:
        // `join` can park, and the `resume_unwind` below must not run while
        // the lock is held, otherwise the unwind poisons the mutex and a later
        // `lock().unwrap()` (e.g. in `Drop` while unwinding) aborts.
        let handle = {
            let mut selectors = se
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

### Incident Patch 1: `a58b531a` (2026-12-20)
**Commit Message**: fix(queue): harden mpsc ordering, docs, and drop/len tests

Use release stores for mpsc head index updates so concurrent len loads
cannot observe a stale tail index and wrap. Drop the redundant release
fence in BlockNode::set since the ready store already publishes the value.

Document approximate len semantics and bulk_pop stack/wait behavior,
expose BLOCK_MASK/BLOCK_SHIFT for parity with spsc/spmc, and explain the
item-wise Drop drain. Add tests for value drop accounting across block
boundaries and index wrap, concurrent len bounds, and reentrant
peek_with/bulk_pop panics.

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

**File**: `may_queue/src/mpsc.rs` (modified, +159/-12)
```diff
@@ -14,10 +14,10 @@ use std::sync::Arc;
 
 /// Number of slots in each block.
 pub const BLOCK_SIZE: usize = 1 << BLOCK_SHIFT;
-// block mask
-const BLOCK_MASK: usize = BLOCK_SIZE - 1;
-// block shift
-const BLOCK_SHIFT: usize = 6;
+/// Mask for the slot offset within a block.
+pub const BLOCK_MASK: usize = BLOCK_SIZE - 1;
+/// Log2 of [`BLOCK_SIZE`].
+pub const BLOCK_SHIFT: usize = 6;
 
 /// Top bit of the tail index, used while a producer moves the tail block
 /// pointer to the next block.
@@ -95,8 +95,7 @@ impl<T> BlockNode<T> {
             let data = self.data.get_unchecked(id);
             data.value.get().write(MaybeUninit::new(v));
 
-            std::sync::atomic::fence(Ordering::Release);
-            // mark the data ready
+            // mark the data ready; the release store publishes the value
             data.ready.store(1, Ordering::Release);
         }
     }
@@ -346,9 +345,11 @@ impl<T> Queue<T> {
             }
         };
 
+        // Release so concurrent `len` loads see this head position only after
+        // the matching tail index (and thus the popped slot) is visible.
         self.head
             .index
-            .store((pop_index + 1) & INDEX_MASK, Ordering::Relaxed);
+            .store((pop_index + 1) & INDEX_MASK, Ordering::Release);
 
         if id == BLOCK_MASK {
             let next_block = head.next_block();
@@ -390,7 +391,8 @@ impl<T> Queue<T> {
         }
 
         let new_index = (index + value.len()) & INDEX_MASK;
-        self.head.index.store(new_index, Ordering::Relaxed);
+        // Release pairs with `len`'s acquire load of the head index.
+        self.head.index.store(new_index, Ordering::Release);
 
         // free the old block node
         if new_index & BLOCK_MASK == 0 {
@@ -404,6 +406,13 @@ impl<T> Queue<T> {
 
     /// pop from the queue, if it's empty return None, or else return `SmallVec<[T; BLOCK_SIZE]>`
     ///
+    /// The returned `SmallVec` stores up to `BLOCK_SIZE` values inline, so
+    /// calling this with a large `T` on a small stack can use
+    /// `size_of::<T>() * BLOCK_SIZE` bytes of stack.
+    ///
+    /// If the head slot has not been published yet, this may spin until the
+    /// producer(s) that reserved the current block's slots publish them.
+    ///
     /// # Safety
     ///
     /// Only one thread may consume items from the queue at a time (this
@@ -431,7 +440,8 @@ impl<T> Queue<T> {
         let value = head.copy_to_bulk(pop_index, len);
 
         let new_index = end;
-        self.head.index.store(new_index, Ordering::Relaxed);
+        // Release pairs with `len`'s acquire load of the head index.
+        self.head.index.store(new_index, Ordering::Release);
 
         // free the old block node
         if new_index & BLOCK_MASK == 0 {
@@ -443,15 +453,20 @@ impl<T> Queue<T> {
         value
     }
 
-    /// get the size of queue
+    /// Get an approximate number of elements in the queue.
+    ///
+    /// The head and tail indices are not snapshotted atomically, so under
+    /// concurrent access the returned value may overestimate the length
+    /// (e.g. include elements popped between the two loads), but it never
+    /// underflows.
     #[inline]
     pub fn len(&self) -> usize {
         let pop_index = self.head.index.load(Ordering::Acquire);
         let push_index = self.push_index();
         wrap_distance(pop_index, push_index)
     }
 
-    /// if the queue is empty
+    /// Check whether the queue is empty, approximately under concurrency.
     #[inline]
     pub fn is_empty(&self) -> bool {
         self.len() == 0
@@ -544,6 +559,8 @@ impl<T> Sender<T> {
     }
 
     /// The number of elements in the queue, approximate under concurrency.
+    ///
+    /// May overestimate the length but never underflows; see [`Queue::len`].
     pub fn len(&self) -> usize {
         self.queue.len()
     }
@@ -575,6 +592,9 @@ impl<T> Receiver<T> {
     /// calling this with a large `T` on a small stack can use
     /// `size_of::<T>() * BLOCK_SIZE` bytes of stack.
     ///
+    /// If the head slot has not been published yet, this may spin until the
+    /// producer(s) that reserved the current block's slots publish them.
+    ///
     /// Panics if called while a [`Self::peek_with`] closure is running.
     pub fn bulk_pop(&self) -> SmallVec<[T; BLOCK_SIZE]> {
         assert!(
@@ -630,6 +650,8 @@ impl<T> Receiver<T> {
     }
 
     /// The number of elements in the queue, approximate under concurrency.
+    ///
+    /// May overestimate the length but never underflows; see [`Queue::len`].
     pub fn len(&self) -> usize {
         self.queue.len()
     }
@@ -670,7 +692,10 @@ impl<T> Default for Queue<T> {
 
 impl<T> Drop for Queue<T> {
     fn drop(&mut self) {
-        //  pop all the element to make sure the queue is empty
+        // Drain one item at a time. bulk_pop() returns
+        // SmallVec<[T; BLOCK_SIZE]>, which reserves BLOCK_SIZE payloads
+        // inline on the dropping stack - for a l
```

---

### Incident Patch 2: `c1c606ae` (2026-12-19)
**Commit Message**: fix(queue): handle spsc index wrap in bulk_pop

Compute the bulk length with wrapping_sub and derive the new head index with wrapping_add, avoiding overflow in bulk_end and underflow in copy_to_bulk when head/tail indices wrap. Add pop and bulk_pop tests positioned at the last block boundary before usize::MAX.

**File**: `CHANGES.md` (modified, +1/-0)
```diff
@@ -1,5 +1,6 @@
 ## Unreleased
 
+* handle `usize` index wrap in `spsc::Queue::bulk_pop` without overflow or underflow, and add wrap tests for `pop` and `bulk_pop`
 * cache-pad the `spsc` head position so consumer head updates do not false-share with the producer-only `inner_cache` fields
 * remove the redundant release fence from `spsc` pushes; the release store on `tail.index` already publishes the slot write
 * fix the unused `std::ptr` import warning when `may_queue` is built without the `inner_cache` feature
```

**File**: `may_queue/src/spsc.rs` (modified, +63/-10)
```diff
@@ -92,18 +92,22 @@ impl<T> BlockNode<T> {
     }
 
     #[inline]
-    fn copy_to_bulk(&self, start: usize, end: usize) -> SmallVec<[T; BLOCK_SIZE]> {
-        let len = end - start;
+    fn copy_to_bulk(&self, start: usize, len: usize) -> SmallVec<[T; BLOCK_SIZE]> {
         let start = start & BLOCK_MASK;
         (start..start + len).map(|id| self.get(id)).collect()
     }
 }
 
-/// return the bulk end with in the block
+/// Return the end index and length of the next bulk within one block.
+///
+/// Indices are wrapped, so `end` may be numerically smaller than `start`
+/// after the queue index wraps around.
 #[inline]
-fn bulk_end(start: usize, end: usize) -> usize {
-    let block_end = (start + BLOCK_SIZE) & !BLOCK_MASK;
-    cmp::min(end, block_end)
+fn bulk_range(start: usize, end: usize) -> (usize, usize) {
+    let len = end.wrapping_sub(start);
+    let block_remaining = BLOCK_SIZE - (start & BLOCK_MASK);
+    let len = cmp::min(len, block_remaining);
+    (start.wrapping_add(len), len)
 }
 
 /// A position in a queue.
@@ -314,10 +318,8 @@ impl<T> Queue<T> {
         let head = unsafe { &*head_ptr };
 
         // only pop within a block
-        let end = bulk_end(index, push_index);
-        let value = head.copy_to_bulk(index, end);
-
-        let new_index = end;
+        let (new_index, len) = bulk_range(index, push_index);
+        let value = head.copy_to_bulk(index, len);
 
         // free the old block node
         if new_index & BLOCK_MASK == 0 {
@@ -466,6 +468,20 @@ impl<T> Drop for Queue<T> {
 mod tests {
     use super::*;
 
+    /// Create a queue whose head and tail are positioned at the last block
+    /// boundary before `usize::MAX`, so a few pushes cross the wrap point.
+    fn queue_at_wrap() -> Queue<usize> {
+        let q = Queue::new();
+        let start = usize::MAX - (BLOCK_SIZE - 1);
+        assert_eq!(start & BLOCK_MASK, 0);
+        assert_eq!(start.wrapping_add(BLOCK_SIZE), 0);
+        q.head.index.store(start, Ordering::Relaxed);
+        q.tail.index.store(start, Ordering::Relaxed);
+        let block = q.head.block.load(Ordering::Relaxed);
+        q.tail.block.store(block, Ordering::Relaxed);
+        q
+    }
+
     #[test]
     fn split_send_not_sync() {
         fn is_send<S: Send>() {}
@@ -527,6 +543,43 @@ mod tests {
             assert_eq!(*item, i);
         }
     }
+
+    #[test]
+    fn index_wrap_bulk_pop() {
+        let q = queue_at_wrap();
+        let total = BLOCK_SIZE + 3;
+        for i in 0..total {
+            q.push(i);
+        }
+        assert_eq!(q.len(), total);
+
+        let vec = q.bulk_pop();
+        assert_eq!(vec.len(), BLOCK_SIZE);
+        for (i, item) in vec.iter().enumerate() {
+            assert_eq!(*item, i);
+        }
+
+        let v = q.bulk_pop();
+        assert_eq!(
+            v.iter().copied().collect::<Vec<_>>(),
+            vec![BLOCK_SIZE, BLOCK_SIZE + 1, BLOCK_SIZE + 2]
+        );
+        assert_eq!(q.len(), 0);
+    }
+
+    #[test]
+    fn index_wrap_pop() {
+        let q = queue_at_wrap();
+        let total = BLOCK_SIZE + 3;
+        for i in 0..total {
+            q.push(i);
+        }
+        for i in 0..total {
+            assert_eq!(q.pop(), Some(i));
+        }
+        assert_eq!(q.pop(), None);
+        assert_eq!(q.len(), 0);
+    }
 }
 
 #[cfg(all(nightly, test))]
```

---

### Incident Patch 3: `140068af` (2026-12-20)
**Commit Message**: fix(queue): clarify spmc contracts, dedupe pop, and expand tests

Document the inline SmallVec stack footprint on Queue::bulk_pop and
Steal::steal_into, clarify steal_into batch/ordering and same-queue
semantics, document Local's drop panic contract, and note approximate
len/is_empty and the intentional lack of peek APIs.

Share the reservation and block-handoff loop between pop and local_pop,
move non-bench spmc tests out of the nightly-only module, add directed
steal_into ordering coverage, and add an spmc small-stack regression test.

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

**File**: `may_queue/src/spmc.rs` (modified, +105/-79)
```diff
@@ -227,65 +227,37 @@ impl<T> Queue<T> {
 
     /// pop from the queue, if it's empty return None
     pub fn pop(&self) -> Option<T> {
-        let backoff = Backoff::new();
-        let mut head_index = self.head.index.load(Ordering::Acquire);
-        let mut tail_index = self.tail.index.load(Ordering::Acquire);
-        loop {
-            if head_index & HEAD_SWITCH != 0 {
-                backoff.snooze();
-                head_index = self.head.index.load(Ordering::Acquire);
-                tail_index = self.tail.index.load(Ordering::Acquire);
-                continue;
-            }
-            if head_index == tail_index {
-                return None;
-            }
-            let block_ptr = self.head.block.load(Ordering::Acquire);
-            let id = head_index & BLOCK_MASK;
-            let new_index = (head_index + 1) & INDEX_MASK;
-            let target = if id == BLOCK_MASK {
-                new_index | HEAD_SWITCH
-            } else {
-                new_index
-            };
-            match self.head.index.compare_exchange_weak(
-                head_index,
-                target,
-                Ordering::AcqRel,
-                Ordering::Acquire,
-            ) {
-                Ok(_) => {
-                    let block = unsafe { &*block_ptr };
-                    if id == BLOCK_MASK {
-                        let next = block.next.load(Ordering::Acquire);
-                        self.head.block.store(next, Ordering::Relaxed);
-                        self.head.index.store(new_index, Ordering::Release);
-                    }
-                    let v = block.get(id);
-                    if block.mark_slots_read(1) {
-                        let _unused_block = unsafe { Box::from_raw(block_ptr) };
-                    }
-                    return Some(v);
-                }
-                Err(i) => {
-                    head_index = i;
-                    backoff.spin();
-                    tail_index = self.tail.index.load(Ordering::Acquire);
-                }
-            }
-        }
+        self.pop_with_tail(None)
     }
 
     /// pop from the queue, if it's empty return None
     fn local_pop(&self) -> Option<T> {
         // local pop only runs on the producer thread, so the tail is not changed
         let tail_index = unsafe { self.tail.index.unsync_load() };
+        self.pop_with_tail(Some(tail_index))
+    }
+
+    /// Shared implementation of `pop` and `local_pop`.
+    ///
+    /// `local_tail` is `Some(tail_index)` only for the single-producer local
+    /// path, whose unsynchronized tail snapshot never changes. `None` is the
+    /// concurrent path: the tail is loaded after the head and refreshed after
+    /// contention or a block handoff.
+    fn pop_with_tail(&self, local_tail: Option<usize>) -> Option<T> {
         let backoff = Backoff::new();
         let mut head_index = self.head.index.load(Ordering::Acquire);
+        let mut tail_index = match local_tail {
+            Some(tail_index) => tail_index,
+            None => self.tail.index.load(Ordering::Acquire),
+        };
+        let reload_tail = local_tail.is_none();
         loop {
             if head_index & HEAD_SWITCH != 0 {
                 backoff.snooze();
                 head_index = self.head.index.load(Ordering::Acquire);
+                if reload_tail {
+                    tail_index = self.tail.index.load(Ordering::Acquire);
+                }
                 continue;
             }
             if head_index == tail_index {
@@ -321,13 +293,20 @@ impl<T> Queue<T> {
                 Err(i) => {
                     head_index = i;
                     backoff.spin();
+                    if reload_tail {
+                        tail_index = self.tail.index.load(Ordering::Acquire);
+                    }
                 }
             }
         }
     }
 
     /// Pop a batch of elements from the queue, or return an empty vec if the
     /// queue is empty. The batch never crosses a block boundary.
+    ///
+    /// The returned `SmallVec` stores up to `BLOCK_SIZE` values inline, so
+    /// calling this with a large `T` on a small stack can use
+    /// `size_of::<T>() * BLOCK_SIZE` bytes of stack.
     pub fn bulk_pop(&self) -> SmallVec<[T; BLOCK_SIZE]> {
         let backoff = Backoff::new();
         let mut head_index = self.head.index.load(Ordering::Acquire);
@@ -390,7 +369,7 @@ impl<T> Queue<T> {
         wrap_distance(head_index, tail_index)
     }
 
-    /// if the queue is empty
+    /// Check whether the queue is empty, approximately under concurrency.
     pub fn is_empty(&self) -> bool {
         let head_index = self.head.index.load(Ordering::Acquire) & INDEX_MASK;
         let tail_index = self.tail.index.load(Ordering::Acquire);
@@ -440,6 +419,10 @@ pub struct Sender<T> {
 
 /// The consuming half of a split [`Queue`]. It is cloneable and may be used
 /// from many threads concurrently.
+///
+/// Unlike the single-consumer `spsc`/`mpsc` re
```

**File**: `may_queue/tests/block_alloc_stack.rs` (modified, +9/-0)
```diff
@@ -44,6 +44,15 @@ fn mpsc_blocks_allocate_off_stack() {
     });
 }
 
+#[test]
+fn spmc_blocks_allocate_off_stack() {
+    on_small_stack("spmc-small-stack", || {
+        let q = may_queue::spmc::Queue::new();
+        // SAFETY: single-threaded test
+        hammer(|q, v| unsafe { q.push(v) }, |q| q.pop(), q);
+    });
+}
+
 #[test]
 fn spsc_blocks_allocate_off_stack() {
     on_small_stack("spsc-small-stack", || {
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

## X. queue): harden mpsc ordering, docs, and drop/len tests

**RULE**:
When implementing operations in `may_queue/src/mpsc.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Xudong-Huang/may. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a58b531a`: queue): harden mpsc ordering, docs, and drop/len tests. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `may_queue/src/mpsc.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// Mask for the slot offset within a block.
pub const BLOCK_MASK: usize = BLOCK_SIZE - 1;
/// Log2 of [`BLOCK_SIZE`].
pub const BLOCK_SHIFT: usize = 6;
            // mark the data ready; the release store publishes the value
        // Release so concurrent `len` loads see this head position only after
        // the matching tail index (and thus the popped slot) is visible.
            .store((pop_index + 1) & INDEX_MASK, Ordering::Release);
        // Release pairs with `len`'s acquire load of the head index.
        self.head.index.store(new_index, Ordering::Release);
    /// The returned `SmallVec` stores up to `BLOCK_SIZE` values inline, so
    /// calling this with a large `T` on a small stack can use
    /// `size_of::<T>() * BLOCK_SIZE` bytes of stack.
    ///
    /// If the head slot has not been published yet, this may spin until the
    /// producer(s) that reserved the current block's slots publish them.
    ///
        // Release pairs with `len`'s acquire load of the head index.
        self.head.index.store(new_index, Ordering::Release);
    /// Get an approximate number of elements in the queue.
    ///
    /// The head and tail indices are not snapshotted atomica
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// block mask
const BLOCK_MASK: usize = BLOCK_SIZE - 1;
// block shift
const BLOCK_SHIFT: usize = 6;
            std::sync::atomic::fence(Ordering::Release);
            // mark the data ready
            .store((pop_index + 1) & INDEX_MASK, Ordering::Relaxed);
        self.head.index.store(new_index, Ordering::Relaxed);
        self.head.index.store(new_index, Ordering::Relaxed);
    /// get the size of queue
    /// if the queue is empty
        //  pop all the element to make sure the queue is empty
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a58b531a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
