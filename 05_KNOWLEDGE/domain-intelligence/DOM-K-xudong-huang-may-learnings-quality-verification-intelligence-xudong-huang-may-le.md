# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: xudong-huang-may-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xudong-huang-may-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T19:28:59.757Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xudong-huang-may-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xudong-huang-may-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T19:28:59.757Z`  
> **Learning ID**: `LEARN-EVO-xudong-huang-may-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), B (Product Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xudong-huang-may-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xudong-huang-may-learnings.md`  
> **Source**: github ([https://github.com/Xudong-Huang/may](https://github.com/Xudong-Huang/may))  
> **Source Version**: `cac328cf`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-18T19:28:38.354Z  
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
> **Harvest Timestamp**: 2026-12-18T19:28:38.346Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Xudong-Huang/may`
- **Description**: rust stackful coroutine library
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 2450 stars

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
#![cfg_attr(all(nightly, test), feature(test))]

mod atomic;

pub mod atomic_option;
pub mod mpsc;
pub mod mpsc_list;
pub mod mpsc_list_v1;
pub mod spmc;
pub mod spsc;

#[cfg(test)]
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

use std::cell::UnsafeCell;
use std::cmp;
use std::marker::PhantomData;
use std::mem::MaybeUninit;
use std::ptr;
use std::sync::atomic::Ordering;

// size for block_node
pub const BLOCK_SIZE: usize = 1 << BLOCK_SHIFT;
// block mask
const BLOCK_MASK: usize = BLOCK_SIZE - 1;
// block shift
const BLOCK_SHIFT: usize = 6;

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
    start: usize, // start index of the block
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
    fn new_box(index: usize) -> *mut BlockNode<T> {
        unsafe {
            let layout = std::alloc::Layout::new::<BlockNode<T>>();
            let ptr = std::alloc::alloc_zeroed(layout).cast::<BlockNode<T>>();
            if ptr.is_null() {
                std::alloc::handle_alloc_error(layout);
            }
            ptr::addr_of_mut!((*ptr).start).write(index);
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

            std::sync::atomic::fence(Ordering::Release);
            // mark the data ready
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

    /// peek the indexed value
    /// not safe if pop out a value when hold the data ref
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

#[derive(Debug)]
struct BlockPtr<T>(AtomicPtr<BlockNode<T>>);

impl<T> BlockPtr<T> {
    #[inline]
    fn new(block: *mut BlockNode<T>) -> Self {
        BlockPtr(AtomicPtr::new(block))
    }

    #[inline]
    fn unpack(ptr: *mut BlockNode<T>) -> (*mut BlockNode<T>, usize) {
        let index = ptr.addr() & BLOCK_MASK;
        (ptr.map_addr(|a| a & !BLOCK_MASK), index)
    }

    #[inline]
    fn pack(ptr: *const BlockNode<T>, index: usize) -> *mut BlockNode<T> {
        ptr.cast_mut().map_addr(|a| a | index)
    }
}

/// mpsc unbounded queue
#[derive(Debug)]
pub struct Queue<T> {
    // -----------------------------------------
    // use for push
    tail: CachePadded<BlockPtr<T>>,

    // ----------------------------------------
    // use for pop
    head: Position<T>,
    // used to delay the drop of the old block
    old_block: AtomicPtr<BlockNode<T>>,

    /// Indicates that dropping a `Queue<T>` may drop values of type `T`.
    _marker: PhantomData<T>,
}

unsafe impl<T: Send> Send for Queue<T> {}
unsafe impl<T: Send> Sync for Queue<T> {}

// the old_block prevent RefUnwindSafe
impl<T> std::panic::RefUnwindSafe for Queue<T> {}

impl<T> Queue<T> {
    /// create a spsc queue
    pub fn new() -> Self {
        let init_block = BlockNode::new_box(0);
        let next_block = BlockNode::new_box(BLOCK_SIZE);
        unsafe { &*init_block }
            .next
            .store(next_block, Ordering::Relaxed);
        Queue {
            head: Position::new(init_block),
            tail: BlockPtr::new(init_block).into(),
            old_block: AtomicPtr::new(ptr::null_mut()),
            _marker: PhantomData,
        }
    }

    /// push a value to the back of queue
    pub fn push(&self, v: T) {
        let backoff = Backoff::new();
        let mut tail = self.tail.0.load(Ordering::Acquire);

        loop {
            tail = tail.map_addr(|a| a & !(1 << 63));
            // the block may be stale, only dereference it after the CAS succeeds
            let (block_ptr, id) = BlockPtr::unpack(tail);

            let new_tail = if id < BLOCK_MASK {
                BlockPtr::pack(block_ptr, id + 1)
            } else {
                tail.map_addr(|a| a | (1 << 63))
            };

            match self.tail.0.compare_exchange_weak(
                tail,
                new_tail,
                Ordering::AcqRel,
                Ordering::Acquire,
            ) {
                Ok(_) => {
                    let block = unsafe { &*block_ptr };
                    // set the data
                    block.set(id, v);
                    // the block may be released here by the consumer,
                    // so we need to use old_block to delay the drop
                    if id == BLOCK_MASK {
                        let new_block = BlockNode::new_box(block.start + BLOCK_SIZE * 2);
                        let next_block = block.wait_next_block();
                        // install the next-next block
                        unsafe { &*next_block }
                            .next
                            .store(new_block, Ordering::Release);
                        self.tail.0.store(next_block, Ordering::Release);
                    }
                    return;
                }
                Err(old) => {
                    tail = old;
                    backoff.spin();
                }
            }
        }
    }

    #[inline]
    fn push_index(&self) -> usize {
        let tail = self.tail.0.load(Ordering::Acquire);
        let (tail_block, id) = BlockPtr::unpack(tail);
        let tail_block = tail_block.map_addr(|a| a & !(1 << 63));
        unsafe { &*tail_block }.start + id
    }

    /// pop from the queue, if it's empty return None
    pub fn pop(&self) -> Option<T> {
        let head_ptr = unsafe { self.head.block.unsync_load() };
        let head = unsafe { &*head_ptr };
        let pop_index = unsafe { self.head.index.unsync_load() };
        let id = pop_index & BLOCK_MASK;

        // get the data
        let data = match head.try_get(id) {
            Some(v) => v,
            None => {
                if pop_index >= self.push_index() {
                    return None;
                } else {
                    head.get(id)
                }
            }
        };

        self.head.index.store(pop_index + 1, Ordering::Relaxed);

        if id == BLOCK_MASK {
            // we need to delay the drop of the block to let the push's `wait_next_block` return
            self.swap_and_free_old_block(head_ptr);

            let next_block = head.wait_next_block();
            self.head.block.store(next_block, Ordering::Relaxed);
        }

        Some(data)
    }

    /// fast pop from the queue, if it's empty return None, or else return `SmallVec<[T; BLOCK_SIZE]>`
    /// don't check the push index, but only the ready flag
    #[inline]
    fn fast_bulk_pop(
        &self,
        index: usize,
        head_ptr: *mut BlockNode<T>,
    ) -> SmallVec<[T; BLOCK_SIZE]> {
        let head = unsafe { &*head_ptr };
        // only pop within a block
        let bloc
```

### Core Architecture Module: `may_queue/src/mpsc_list.rs`
```
use std::cell::UnsafeCell;
use std::ptr;
use std::sync::atomic::{AtomicPtr, Ordering};

use crossbeam_utils::{Backoff, CachePadded};

struct Node<T> {
    next: AtomicPtr<Node<T>>,
    value: Option<T>,
}

impl<T> Node<T> {
    unsafe fn new(v: Option<T>) -> *mut Node<T> {
        Box::into_raw(Box::new(Node {
            next: AtomicPtr::new(ptr::null_mut()),
            value: v,
        }))
    }
}

/// The multi-producer single-consumer structure. This is not cloneable, but it
/// may be safely shared so long as it is guaranteed that there is only one
/// popper at a time (many pushers are allowed).
pub struct Queue<T> {
    head: CachePadded<AtomicPtr<Node<T>>>,
    tail: UnsafeCell<*mut Node<T>>,
}

unsafe impl<T: Send> Send for Queue<T> {}
unsafe impl<T: Send> Sync for Queue<T> {}

impl<T> Queue<T> {
    /// Creates a new queue that is safe to share among multiple producers and
    /// one consumer.
    pub fn new() -> Queue<T> {
        let stub = unsafe { Node::new(None) };
        Queue {
            head: AtomicPtr::new(stub).into(),
            tail: UnsafeCell::new(stub),
        }
    }

    pub fn push(&self, t: T) {
        unsafe {
            let node = Node::new(Some(t));
            let prev = self.head.swap(node, Ordering::AcqRel);
            (*prev).next.store(node, Ordering::Release);
        }
    }

    /// if the queue is empty
    #[inline]
    pub fn is_empty(&self) -> bool {
        let tail = unsafe { *self.tail.get() };
        // the list is empty
        std::ptr::eq(self.head.load(Ordering::Acquire), tail)
    }

    /// Pops some data from this queue.
    pub fn pop(&self) -> Option<T> {
        unsafe {
            let tail = *self.tail.get();

            // the list is empty
            if std::ptr::eq(self.head.load(Ordering::Acquire), tail) {
                return None;
            }

            // spin until tail next become non-null
            let mut next;
            let backoff = Backoff::new();
            loop {
                next = (*tail).next.load(Ordering::Acquire);
                if !next.is_null() {
                    break;
                }
                backoff.snooze();
            }
            // value is not an atomic operation it may read out old shadow value
            // assert!((*tail).value.is_none());
            assert!((*next).value.is_some());
            // we tack the next value, this is why use option to host the value
            let ret = (*next).value.take().unwrap();
            let _: Box<Node<T>> = Box::from_raw(tail);

            // move the tail to next
            *self.tail.get() = next;

            Some(ret)
        }
    }
}

impl<T> Default for Queue<T> {
    fn default() -> Self {
        Queue::new()
    }
}

impl<T> Drop for Queue<T> {
    fn drop(&mut self) {
        while self.pop().is_some() {}
        // release the stub
        let _: Box<Node<T>> = unsafe { Box::from_raw(*self.tail.get()) };
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::sync::mpsc::channel;
    use std::sync::Arc;
    use std::thread;

    #[test]
    fn test_queue() {
        let q: Queue<usize> = Queue::new();
        assert_eq!(q.pop(), None);
        q.push(1);
        q.push(2);
        assert_eq!(q.pop(), Some(1));
        assert_eq!(q.pop(), Some(2));
        assert!(q.is_empty());
    }

    #[test]
    fn test() {
        let nthreads = 8;
        let nmsgs = 1000;
        let q = Queue::new();
        match q.pop() {
            None => {}
            Some(..) => panic!(),
        }
        let (tx, rx) = channel();
        let q = Arc::new(q);

        for _ in 0..nthreads {
            let tx = tx.clone();
            let q = q.clone();
            thread::spawn(move || {
                for i in 0..nmsgs {
                    q.push(i);
                }
                tx.send(()).unwrap();
            });
        }

        let mut i = 0;
        while i < nthreads * nmsgs {
            match q.pop() {
                None => {}
                Some(_) => i += 1,
            }
        }
        drop(tx);
        for _ in 0..nthreads {
            rx.recv().unwrap();
        }
    }
}

#[cfg(all(nightly, test))]
mod bench {
    extern crate test;
    use self::test::Bencher;
    use super::*;

    use std::sync::Arc;
    use std::thread;

    use crate::test_queue::ScBlockPop;

    impl<T: Send> ScBlockPop<T> for super::Queue<T> {
        fn block_pop(&self) -> T {
            let backoff = Backoff::new();
            loop {
                match self.pop() {
                    Some(v) => return v,
                    None => backoff.snooze(),
                }
            }
        }
    }

    #[test]
    fn queue_sanity() {
        let q = Queue::<usize>::new();
        assert!(q.is_empty());
        for i in 0..100 {
            q.push(i);
        }
        // assert_eq!(q.len(), 100);
        // println!("{q:?}");

        for i in 0..100 {
            assert_eq!(q.pop(), Some(i));
        }
        assert_eq!(q.pop(), None);
        assert!(q.is_empty());
    }

    #[bench]
    fn single_thread_test(b: &mut Bencher) {
        let q = Queue::new();
        let mut i = 0;
        b.iter(|| {
            q.push(i);
            assert_eq!(q.pop(), Some(i));
            i += 1;
        });
    }

    #[bench]
    fn multi_1p1c_test(b: &mut Bencher) {
        b.iter(|| {
            let q = Arc::new(Queue::new());
            let total_work: usize = if cfg!(miri) { 200 } else { 1_000_000 };
            // create worker threads that generate mono increasing index
            let _q = q.clone();
            // in other thread the value should be still 100
            thread::spawn(move || {
                for i in 0..total_work {
                    _q.push(i);
                }
            });

            for i in 0..total_work {
                let v = q.block_pop();
                assert_eq!(i, v);
            }
        });
    }

    #[bench]
    fn multi_2p1c_test(b: &mut Bencher) {
        b.iter(|| {
            let q = Arc::new(Queue::new());
            let total_work: usize = if cfg!(miri) { 200 } else { 1_000_000 };
            // create worker threads that generate mono increasing index
            // in other thread the value should be still 100
            let mut total = 0;

            thread::scope(|s| {
                let threads = 20;
                for i in 0..threads {
                    let q = q.clone();
                    s.spawn(move || {
                        let len = total_work / threads;
                        let start = i * len;
                        for v in start..start + len {
                            q.push(v);
                        }
                    });
                }
                s.spawn(|| {
                    for _ in 0..total_work {
                        total += q.block_pop();
                    }
                });
            });
            assert!(q.is_empty());
            assert_eq!(total, (0..total_work).sum::<usize>());
        });
    }

    // #[bench]
    // fn bulk_1p2c_test(b: &mut Bencher) {
    //     b.iter(|| {
    //         let q = Arc::new(Queue::new());
    //         let total_work: usize = 1_000_000;
    //         // create worker threads that generate mono increasing index
    //         // in other thread the value should be still 100
    //         for i in 0..total_work {
    //             q.push(i);
    //         }

    //         let total = Arc::new(AtomicUsize::new(0));

    //         thread::scope(|s| {
    //             let threads = 20;
    //             for _ in 0..threads {
    //                 let q = q.clone();
    //                 let total = total.clone();
    //                 s.spawn(move || {
    //                     while !q.is_empty() {
    //                         if let Some(v) = q.bulk_pop() {
    //                             total.fetch_add(v.len(), Ordering::AcqRel);
    //                         }
    //                     }
    //                 });
    //             }
    //         });
    //         assert!(q.is_empty());
    //         assert_eq!(total.load(Ordering::Acquire), total_work);
    //     });
    // }
}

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

    // remove the entry from it's list and return the contained value
    //
    // The value is claimed with an atomic swap and the node is only marked as
    // removed (its link bit is cleared); it stays linked until the consumer
    // reaches it, which retires it. The list reference is released by the
    // consumer, so a concurrent `pop` can't free the node while this side is
    // still touching it, and any number of handles may remove concurrently.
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
    /// claimed. The value is taken out while `f` runs, and put back afterwards.
    #[inline]
    fn peek_with<F, R>(&self, f: F) -> Option<R>
    where
        F: FnOnce(&T) -> R,
    {
        let backoff = Backoff::new();
        let mut next;
        // spin until tail next become non-null
        loop {
            let tail = self.tail.load(Ordering::Relaxed);
            // the list is empty
            if std::ptr::eq(self.head.load(Ordering::A
```

### Core Architecture Module: `may_queue/src/spmc.rs`
```
use crossbeam_utils::{Backoff, CachePadded};
use smallvec::SmallVec;

use crate::atomic::{AtomicPtr, AtomicUsize};

use std::cell::UnsafeCell;
use std::marker::PhantomData;
use std::mem::MaybeUninit;
use std::ptr;
use std::sync::atomic::Ordering;
use std::sync::Arc;

// size for block_node
pub const BLOCK_SIZE: usize = 1 << BLOCK_SHIFT;
// block mask
pub const BLOCK_MASK: usize = BLOCK_SIZE - 1;
// block shift
pub const BLOCK_SHIFT: usize = 5;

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
    start: AtomicUsize, // start index of the block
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
    fn new(index: usize) -> *mut BlockNode<T> {
        unsafe {
            let layout = std::alloc::Layout::new::<BlockNode<T>>();
            let ptr = std::alloc::alloc_zeroed(layout).cast::<BlockNode<T>>();
            if ptr.is_null() {
                std::alloc::handle_alloc_error(layout);
            }
            ptr::addr_of_mut!((*ptr).used).write(AtomicUsize::new(BLOCK_SIZE));
            ptr::addr_of_mut!((*ptr).start).write(AtomicUsize::new(index));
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
    fn copy_to_bulk(&self, start: usize, end: usize) -> SmallVec<[T; BLOCK_SIZE]> {
        let len = end - start;
        let start = start & BLOCK_MASK;
        (start..start + len).map(|id| self.get(id)).collect()
    }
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

#[derive(Debug)]
struct BlockPtr<T>(AtomicPtr<BlockNode<T>>);

impl<T> BlockPtr<T> {
    #[inline]
    fn new(block: *mut BlockNode<T>) -> Self {
        BlockPtr(AtomicPtr::new(block))
    }

    #[inline]
    fn unpack(ptr: *mut BlockNode<T>) -> (*mut BlockNode<T>, usize) {
        let index = ptr.addr() & BLOCK_MASK;
        (ptr.map_addr(|a| a & !BLOCK_MASK), index)
    }

    #[inline]
    fn pack(ptr: *const BlockNode<T>, index: usize) -> *mut BlockNode<T> {
        ptr.cast_mut().map_addr(|a| a | index)
    }
}

/// spmc unbounded queue
#[derive(Debug)]
pub struct Queue<T> {
    // ----------------------------------------
    // use for pop
    head: CachePadded<BlockPtr<T>>,

    // -----------------------------------------
    // use for push
    tail: CachePadded<Position<T>>,

    /// Indicates that dropping a `Queue<T>` may drop values of type `T`.
    _marker: PhantomData<T>,
}

unsafe impl<T: Send> Send for Queue<T> {}
unsafe impl<T: Send> Sync for Queue<T> {}

impl<T> Queue<T> {
    /// create a spsc queue
    pub fn new() -> Self {
        let init_block = BlockNode::<T>::new(0);
        Queue {
            head: BlockPtr::new(init_block).into(),
            tail: Position::new(init_block).into(),
            _marker: PhantomData,
        }
    }

    /// push a value to the back of queue
    pub fn push(&self, v: T) {
        let tail = unsafe { &*self.tail.block.unsync_load() };
        let push_index = unsafe { self.tail.index.unsync_load() };
        // store the data
        tail.set(push_index, v);
        // need this to make sure the data is stored before the index is updated
        std::sync::atomic::fence(Ordering::Release);

        // alloc new block node if the tail is full
        let new_index = push_index.wrapping_add(1);
        if new_index & BLOCK_MASK == 0 {
            let new_tail = BlockNode::new(new_index);
            // when other thread access next, we already Acquire the container node
            tail.next.store(new_tail, Ordering::Release);
            self.tail.block.store(new_tail, Ordering::Relaxed);
        }

        // commit the push
        self.tail.index.store(new_index, Ordering::Release);
    }

    /// pop from the queue, if it's empty return None
    pub fn pop(&self) -> Option<T> {
        let backoff = Backoff::new();
        let mut head = self.head.0.load(Ordering::Acquire);
        let mut push_index = self.tail.index.load(Ordering::Acquire);
        let mut tail_block = self.tail.block.load(Ordering::Acquire);

        loop {
            head = head.map_addr(|a| a & !(1 << 63));
            let (block, id) = BlockPtr::unpack(head);
            if std::ptr::eq(block, tail_block) && id >= (push_index & BLOCK_MASK) {
                return None;
            }

            let new_head = if id != BLOCK_MASK {
                BlockPtr::pack(block, id + 1)
            } else {
                head.map_addr(|a| a | (1 << 63))
            };

            // commit the pop
            match self.head.0.compare_exchange_weak(
                head,
                new_head,
                Ordering::AcqRel,
                Ordering::Acquire,
            ) {
                Ok(_) => {
                    // the block may be stale before the CAS, only deref it after success
                    let block_ptr = block;
                    let block = unsafe { &*block_ptr };
                    let block_start = block.start.load(Ordering::Relaxed);
                    let pop_index = block_start + id;
                    if id == BLOCK_MASK {
                        push_index = self.tail.index.load(Ordering::Acquire);
                        // we need to check if there is enough data
                        if pop_index >= push_index {
                            // recover the old head, and return None
                            self.head.0.store(head, Ordering::Release);
                            return None;
                        }

                        let next = block.next.load(Ordering::Acquire);
                        self.head.0.store(next, Ordering::Release);
                    } else {
                        // we have to wait if there is enough data
                        // if no any more produce, this will be a dead loop
                        while pop_index >= self.tail.index.load(Ordering::Acquire) {
                            std::thread::sleep(std::time::Duration::from_millis(10));
                        }
                    }
                    // get the data
                    let v = block.get(id);

                    if block.mark_slots_read(1) {
                        // we need to free the old block
                        let _unused_block = unsafe { Box::from_raw(block_ptr) };
                    }
                    return Some(v);
                }
                Err(i) => {
                    head = i;
                    backoff.spin();
                    push_index = self.tail.index.load(Ordering::Acquire);
                    tail_block = self.tail.block.load(Ordering::Acquire);
                }
            }
        }
    }

    /// pop from the queue, if it's empty return None
    fn local_pop(&self) -> Option<T> {
        let backoff = Backoff::new();
        let mut head = self.head.0.load(Ordering::Acquire);
        // this is used for local pop, we can sure that push_index is not changed
        let push_index = unsafe { self.tail.index.unsync_load() };
        let tail_block = unsafe { self.tail.block.unsync_load() };

        loop {
            head = head.map_addr(|a| a & !(1 << 63));
            let (block, id) = BlockPtr::unpack(head);
            if std::ptr::eq(block, tail_block) && id >= (push_index & BLOCK_MASK) {
                return None;
            }

            let new_head = if id != BLOCK_MASK {
                BlockPtr::pack(block, id + 1)
            } else {
                head.map_addr(|a| a | (1 << 63))
            };

            // commit the pop
           
```

### Core Architecture Module: `may_queue/src/spsc.rs`
```
use crossbeam_utils::CachePadded;
use smallvec::SmallVec;

use crate::atomic::{AtomicPtr, AtomicUsize};

use std::cell::Cell;
use std::cell::UnsafeCell;
use std::cmp;
use std::marker::PhantomData;
use std::mem::MaybeUninit;
use std::ptr;
use std::sync::atomic::Ordering;
use std::sync::Arc;

// size for block_node
pub const BLOCK_SIZE: usize = 1 << BLOCK_SHIFT;
// block mask
pub const BLOCK_MASK: usize = BLOCK_SIZE - 1;
// block shift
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
        // make sure the data is stored before the index is updated
        std::sync::atomic::fence(Ordering::Release);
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
    fn copy_to_bulk(&self, start: usize, end: usize) -> SmallVec<[T; BLOCK_SIZE]> {
        let len = end - start;
        let start = start & BLOCK_MASK;
        (start..start + len).map(|id| self.get(id)).collect()
    }
}

/// return the bulk end with in the block
#[inline]
fn bulk_end(start: usize, end: usize) -> usize {
    let block_end = (start + BLOCK_SIZE) & !BLOCK_MASK;
    cmp::min(end, block_end)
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
#[derive(Debug)]
pub struct Queue<T> {
    // -----------------------------------------
    // use for push
    tail: CachePadded<Position<T>>,

    // ----------------------------------------
    // use for pop
    head: Position<T>,

    // only used to track node, updated by producer
    #[cfg(feature = "inner_cache")]
    first: AtomicPtr<BlockNode<T>>,
    // node between first and head, update by producer
    #[cfg(feature = "inner_cache")]
    last_head: AtomicPtr<BlockNode<T>>,

    /// Indicates that dropping a `Queue<T>` may drop values of type `T`.
    _marker: PhantomData<T>,
}

// Sync implementation for Queue does not allow for unsynchronised concurrent push/pop operations.
// unsafe impl<T: Send> Send for Queue<T> {}
// unsafe impl<T: Send> Sync for Queue<T> {}

impl<T> Queue<T> {
    /// create a spsc queue
    pub fn new() -> Self {
        let init_block = BlockNode::<T>::new();
        Queue {
            head: Position::new(init_block),
            tail: Position::new(init_block).into(),
            #[cfg(feature = "inner_cache")]
            first: AtomicPtr::new(init_block),
            #[cfg(feature = "inner_cache")]
            last_head: AtomicPtr::new(init_block),

            _marker: PhantomData,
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

        self.tail.index.store(new_index, Ordering::Release);
    }

    /// peek the head
    ///
    /// # Safety
    ///
    /// not safe if you pop out the head value when hold the data ref
    pub unsafe fn peek(&self) -> Option<&T> {
        let index = self.head.index.unsync_load();
        let push_index = self.tail.index.load(Ordering::Acquire);
        if index == push_index {
            return None;
        }

        let head = &*self.head.block.unsync_load();
        Some(head.peek(index))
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

    /// get the size of queue
    #[inline]
    pub fn len(&self) -> usize {
        let pop_index = self.head.index.load(Ordering::Relaxed);
        let push_index = self.tail.index.load(Ordering::Acquire);
        push_index.wrapping_sub(pop_index)
    }

    /// if the queue is empty
    #[inline]
    pub fn is_empty(&self) -> bool {
        self.len() == 0
    }

    // bulk pop as much as possible
    pub fn bulk_pop(&self) -> SmallVec<[T; BLOCK_SIZE]> {
        // self.bulk_pop_expect(0, vec)
        let index = unsafe { self.head.index.unsync_load() };
        let push_index = self.tail.index.load(Ordering::Acquire);
        if index == push_index {
            return SmallVec::new();
        }

        let head_ptr = unsafe { self.head.block.unsync_load() };
        let head = unsafe { &*head_ptr };

        // only pop within a block
        let end = bulk_end(index, push_index);
        let value = head.copy_to_bulk(index, end);

        let new_index = end;

        // free the old block node
        if new_index & BLOCK_MASK == 0 {
            let new_head = head.next.load(Ordering::Relaxed);
            // assert!(!new_head.is_null());
            #[cfg(not(feature = "inner_cache"))]
            let _unused_head = unsafe { Box::from_raw(head_ptr) };
            self.head.block.store(new_head, Ordering::Release);
        }

        // commit the pop
        self.head.index.store(new_index, Ordering::Relaxed);

        value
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

### Incident Patch 1: `59124585` (2026-12-17)
**Commit Message**: feat(windows): support regular file offsets in CoIo and fix io waiter race

* track the sequential offset of disk handles in Windows CoIo and pass it
  through OVERLAPPED for each ReadFile/WriteFile request; treat EOF
  completions as zero-byte reads and sync the handle file pointer in
  into_inner
* add regular-file CoIo tests and the windows_file_read/windows_file_copy
  examples
* keep Windows io waiters in their stack slot across done() and drop the
  DelayDrop guard first so a concurrent subscribe guard drop is observed
  instead of spinning in yield_now; add a deterministic regression test
* add a TODO note about using the generator overflowed flag later

**File**: `CHANGES.md` (modified, +2/-0)
```diff
@@ -1,5 +1,7 @@
 ## Unreleased
 
+* support regular files in Windows `CoIo`: disk handles are tracked as a sequential offset and each `OVERLAPPED` request carries it (pipes ignore it); end-of-file completions read as zero bytes, and `into_inner` syncs the handle's file pointer to the reached position; add regular-file tests and the `windows_file_read`/`windows_file_copy` examples
+* fix a Windows io busy loop when an IOCP completion resumes the coroutine before `subscribe` returns: waiters are no longer moved out of their stack slot in `done` and drop their `DelayDrop` guard first, so the concurrent guard drop is observed instead of spinning in `yield_now`; add a deterministic regression test for the concurrent-resume race
 * fold the panic payload slot into `Join`, removing the extra `Arc<AtomicOption<...>>` allocation per spawned coroutine (internal cleanup, no API change)
 * make the `JoinHandle` constructor a crate-private `JoinHandle::new` instead of a free `make_join_handle` function (internal cleanup, no API change)
 * make `JoinHandle` `Send + Sync` regardless of the result type `T`, matching `std::thread::JoinHandle`; every spawn API still requires `T: Send`
```

**File**: `README.md` (modified, +10/-0)
```diff
@@ -104,6 +104,12 @@ ignore `O_NONBLOCK`, so their reads and writes are always submitted as
 worker thread instead of blocking it. See [parallel file
 reads][uring_file_read] and [parallel file copy][uring_file_copy].
 
+On Windows, `CoIo` can wrap regular files opened with `FILE_FLAG_OVERLAPPED`
+(for example via `std::os::windows::fs::OpenOptionsExt::custom_flags`); `CoIo`
+tracks the sequential file offset and supplies it in each overlapped request.
+See [parallel file reads on Windows][windows_file_read] and [parallel file copy
+on Windows][windows_file_copy].
+
 ----------
 
 ## More examples
@@ -120,6 +126,8 @@ reads][uring_file_read] and [parallel file copy][uring_file_copy].
 * [WebSockets][websocket]
 * [Parallel file reads with io_uring][uring_file_read]
 * [Parallel file copy with io_uring][uring_file_copy]
+* [Parallel file reads with CoIo on Windows][windows_file_read]
+* [Parallel file copy with CoIo on Windows][windows_file_copy]
 
 
 ----------
@@ -173,6 +181,8 @@ May is licensed under either of the following, at your option:
 [websocket]:examples/websocket.rs
 [uring_file_read]:examples/uring_file_read.rs
 [uring_file_copy]:examples/uring_file_copy.rs
+[windows_file_read]:examples/windows_file_read.rs
+[windows_file_copy]:examples/windows_file_copy.rs
 [cls]:docs/CLS_instead_of_TLS.md
 [go]:https://tour.golang.org/concurrency/1
 [tokio]:https://github.com/tokio-rs/tokio/blob/master/examples/echo.rs
```

**File**: `examples/windows_file_copy.rs` (added, +258/-0)
```diff
@@ -0,0 +1,258 @@
+//! Copy a regular file in parallel through `CoIo` on Windows.
+//!
+//! Each job coroutine owns one source `File` and one destination `File`, and
+//! moves one segment of the file. The handles are opened with
+//! `FILE_FLAG_OVERLAPPED`; `CoIo` submits their reads and writes as
+//! overlapping `ReadFile`/`WriteFile` requests on an I/O completion port, so a
+//! job waiting on storage yields instead of blocking its worker thread.
+//!
+//! Run it with:
+//!
+//! ```text
+//! cargo run --release --example windows_file_copy -- [options] [<src>] [<dst>]
+//! ```
+//!
+//! With no arguments a large temporary source file is generated and copied to
+//! a temporary destination, and the copy throughput is printed.
+//!
+//! Each job opens its own file handles and seeks them to the segment start;
+//! `CoIo` reads the initial file position from the handle and tracks the
+//! per-request offset in `OVERLAPPED`.
+
+#[cfg(windows)]
+#[macro_use]
+extern crate may;
+
+#[cfg(windows)]
+extern crate docopt;
+#[cfg(windows)]
+#[macro_use]
+extern crate serde_derive;
+
+#[cfg(windows)]
+mod example {
+    use std::fs::{File, OpenOptions};
+    use std::io::{self, Read, Seek, SeekFrom, Write};
+    use std::os::windows::fs::OpenOptionsExt;
+    use std::path::{Path, PathBuf};
+    use std::time::Instant;
+
+    use docopt::Docopt;
+    use may::coroutine;
+    use may::io::CoIo;
+    use windows_sys::Win32::Storage::FileSystem::FILE_FLAG_OVERLAPPED;
+
+    const VERSION: &str = "0.1.0";
+
+    const USAGE: &str = "
+    Copy a regular file in parallel through CoIo on Windows.
+
+    Usage:
+      windows_file_copy [-t <threads>] [-j <jobs>] [-c <chunk>] [-s <size>] [<src>] [<dst>]
+      windows_file_copy (-h | --help)
+      windows_file_copy (-v | --version)
+
+    Options:
+      -h --help       Show this screen.
+      -v --version    Show version.
+      -t <threads>    worker threads [default: 4].
+      -j <jobs>       concurrent copy coroutines [default: 8].
+      -c <chunk>      bytes per CoIo read in KiB [default: 64].
+      -s <size>       size of the generated source file in MiB when <src> is omitted [default: 256].
+    ";
+
+    #[derive(Debug, Deserialize)]
+    struct Args {
+        flag_t: usize,
+        flag_j: usize,
+        flag_c: usize,
+        flag_s: usize,
+        flag_v: bool,
+        arg_src: Option<String>,
+        arg_dst: Option<String>,
+    }
+
+    /// Open `path` with `FILE_FLAG_OVERLAPPED` so `CoIo` can register it with
+    /// the I/O completion port.
+    fn open_overlapped(path: &Path, read: bool, write: bool) -> io::Result<File> {
+        OpenOptions::new()
+            .read(read)
+            .write(write)
+            .custom_flags(FILE_FLAG_OVERLAPPED)
+            .open(path)
+    }
+
+    /// Create a file of `size` bytes so the example can run without input.
+    fn generate_file(path: &Path, size: u64) -> io::Result<()> {
+        let mut file = File::create(path)?;
+        let block = vec![0x5au8; 1024 * 1024];
+        let mut left = size;
+        while left > 0 {
+            let n = left.min(block.len() as u64) as usize;
+            file.write_all(&block[..n])?;
+            left -= n as u64;
+        }
+        file.sync_all()
+    }
+
+    fn copy_segment(
+        mut src: CoIo<File>,
+        mut dst: CoIo<File>,
+        len: u64,
+        chunk: usize,
+    ) -> io::Result<u64> {
+        let mut buf = vec![0u8; chunk];
+        let mut copied = 0u64;
+        while copied < len {
+            let want = (len - copied).min(chunk as u64) as usize;
+            let n = src.read(&mut buf[..want])?;
+            if n == 0 {
+                return Err(io::Error::new(
+                    io::ErrorKind::UnexpectedEof,
+                    "source ended before the segment was copied",
+                ));
+            }
+            dst.write_all(&buf[..n])?;
+            copied += n as u64;
+        }
+        Ok(copied)
+    }
+
+    pub fn main() -> io::Result<()> {
+        let args: Args = Docopt::new(USAGE)
+            .and_then(|d| d.deserialize())
+            .unwrap_or_else(|e| e.exit());
+
+        if args.flag_v {
+            println!("windows_file_copy: {VERSION}");
+            return Ok(());
+        }
+
+        may::config().set_workers(args.flag_t.max(1));
+
+        let temp_src = if args.arg_src.is_none() {
+            let file = tempfile::Builder::new()
+                .prefix("may-win-copy-src-")
+                .suffix(".bin")
+                .tempfile()?;
+            generate_file(file.path(), args.flag_s as u64 * 1024 * 1024)?;
+            Some(file)
+        } else {
+            None
+        };
+        let src = match &temp_src {
+            Some(file) => file.path().to_path_buf(),
+            None => PathBuf::from(args.arg_src.as_deref().unwrap()),
+        };
+
+        let temp_dst = if args.arg_dst.is_none() {
+            Some(
+                tempfile::Builder::new()
+                    .prefi
```

**File**: `examples/windows_file_read.rs` (added, +223/-0)
```diff
@@ -0,0 +1,223 @@
+//! Read a regular file in parallel through `CoIo` on Windows.
+//!
+//! Each reader coroutine owns its own `File` and `CoIo` and reads one segment
+//! of the file. The handle is opened with `FILE_FLAG_OVERLAPPED`; `CoIo`
+//! submits each read as an overlapping `ReadFile` request on an I/O completion
+//! port, so a reader waiting on storage yields its worker thread instead of
+//! blocking it. Several readers can therefore keep several device requests in
+//! flight at the same time.
+//!
+//! Run it with:
+//!
+//! ```text
+//! cargo run --release --example windows_file_read -- [options] [path]
+//! ```
+//!
+//! Without a path, a temporary file is generated so the example is
+//! self-contained. Generated data is served from the page cache, so pass a
+//! real (preferably cold) file to measure storage throughput.
+
+#[cfg(windows)]
+#[macro_use]
+extern crate may;
+
+#[cfg(windows)]
+extern crate docopt;
+#[cfg(windows)]
+#[macro_use]
+extern crate serde_derive;
+
+#[cfg(windows)]
+mod example {
+    use std::fs::{File, OpenOptions};
+    use std::io::{self, Read, Seek, SeekFrom, Write};
+    use std::os::windows::fs::OpenOptionsExt;
+    use std::path::{Path, PathBuf};
+    use std::time::Instant;
+
+    use docopt::Docopt;
+    use may::coroutine;
+    use may::io::CoIo;
+    use windows_sys::Win32::Storage::FileSystem::FILE_FLAG_OVERLAPPED;
+
+    const VERSION: &str = "0.1.0";
+
+    const USAGE: &str = "
+    Read a regular file in parallel through CoIo on Windows.
+
+    Usage:
+      windows_file_read [-t <threads>] [-j <readers>] [-c <chunk>] [-s <size>] [<path>]
+      windows_file_read (-h | --help)
+      windows_file_read (-v | --version)
+
+    Options:
+      -h --help       Show this screen.
+      -v --version    Show version.
+      -t <threads>    worker threads [default: 4].
+      -j <readers>    concurrent reader coroutines [default: 16].
+      -c <chunk>      bytes per CoIo read in KiB [default: 64].
+      -s <size>       size of the generated file in MiB when <path> is omitted [default: 256].
+    ";
+
+    #[derive(Debug, Deserialize)]
+    struct Args {
+        flag_t: usize,
+        flag_j: usize,
+        flag_c: usize,
+        flag_s: usize,
+        flag_v: bool,
+        arg_path: Option<String>,
+    }
+
+    /// Open `path` with `FILE_FLAG_OVERLAPPED` so `CoIo` can register it with
+    /// the I/O completion port.
+    fn open_overlapped(path: &Path) -> io::Result<File> {
+        OpenOptions::new()
+            .read(true)
+            .custom_flags(FILE_FLAG_OVERLAPPED)
+            .open(path)
+    }
+
+    /// Create a file of `size` bytes so the example can run without input.
+    fn generate_file(path: &Path, size: u64) -> io::Result<()> {
+        let mut file = File::create(path)?;
+        let block = vec![0x5au8; 1024 * 1024];
+        let mut left = size;
+        while left > 0 {
+            let n = left.min(block.len() as u64) as usize;
+            file.write_all(&block[..n])?;
+            left -= n as u64;
+        }
+        file.sync_all()
+    }
+
+    /// Read `len` bytes from `io`, which was created over a file positioned at
+    /// the start of the segment.
+    fn read_segment(mut io: CoIo<File>, len: u64, chunk: usize) -> io::Result<u64> {
+        let mut buf = vec![0u8; chunk];
+        let mut read = 0u64;
+        while read < len {
+            let want = (len - read).min(chunk as u64) as usize;
+            let n = io.read(&mut buf[..want])?;
+            if n == 0 {
+                return Err(io::Error::new(
+                    io::ErrorKind::UnexpectedEof,
+                    "file ended before the segment was read",
+                ));
+            }
+            read += n as u64;
+        }
+        Ok(read)
+    }
+
+    pub fn main() -> io::Result<()> {
+        let args: Args = Docopt::new(USAGE)
+            .and_then(|d| d.deserialize())
+            .unwrap_or_else(|e| e.exit());
+
+        if args.flag_v {
+            println!("windows_file_read: {VERSION}");
+            return Ok(());
+        }
+
+        may::config().set_workers(args.flag_t.max(1));
+
+        let temp_file = if args.arg_path.is_none() {
+            let file = tempfile::Builder::new()
+                .prefix("may-win-read-")
+                .suffix(".bin")
+                .tempfile()?;
+            generate_file(file.path(), args.flag_s as u64 * 1024 * 1024)?;
+            Some(file)
+        } else {
+            None
+        };
+        let path = match &temp_file {
+            Some(file) => file.path().to_path_buf(),
+            None => PathBuf::from(args.arg_path.as_deref().unwrap()),
+        };
+
+        let file_len = std::fs::metadata(&path)?.len();
+        let readers = args.flag_j.max(1);
+        let chunk = args.flag_c.max(1) * 1024;
+        let segment = file_len.div_ceil(readers as u64);
+
+        // Open one independent overlapped handle per reader and seek it to the
+        // segment start. `CoIo` p
```

**File**: `src/coroutine_impl.rs` (modified, +5/-0)
```diff
@@ -683,6 +683,11 @@ pub(crate) fn run_coroutine(mut co: CoroutineImpl) {
             let local = unsafe { &mut *get_co_local(&co) };
             let join = local.get_join();
             // set the panic data
+            // TODO: once the generator crate exposes the context's `overflowed`
+            // flag (e.g. an `is_overflowed()` accessor, in the next release),
+            // read it instead of matching `Error::StackErr` below: the flag is
+            // only set by the overflow handler, while `Error` is public and a
+            // body could panic with `StackErr` itself.
             let mut overflowed = false;
             if let Some(panic) = co.get_panic_data() {
                 overflowed = matches!(
```

**File**: `src/io/sys/windows/co_io.rs` (modified, +78/-4)
```diff
@@ -14,17 +14,57 @@ use crate::io as io_impl;
 #[cfg(feature = "io_timeout")]
 use crate::sync::atomic_dur::AtomicDuration;
 use crate::yield_now::yield_with_io;
+use windows_sys::Win32::Foundation::HANDLE;
+use windows_sys::Win32::Storage::FileSystem::{
+    GetFileType, SetFilePointerEx, FILE_BEGIN, FILE_CURRENT, FILE_TYPE_DISK,
+};
+
+/// Query the current file position if `handle` refers to a disk file.
+///
+/// Pipes, consoles and sockets have no byte offset and ignore the
+/// `Offset`/`OffsetHigh` members of `OVERLAPPED`, so `None` is returned for
+/// them. Overlapped reads and writes on a disk handle use the offset in
+/// `OVERLAPPED` instead of the handle's file pointer and do not advance the
+/// file pointer, so [`CoIo`] tracks the position itself.
+fn query_file_offset(handle: RawHandle) -> io::Result<Option<u64>> {
+    // SAFETY: `handle` is an open handle owned by the caller.
+    if unsafe { GetFileType(handle as HANDLE) } != FILE_TYPE_DISK {
+        return Ok(None);
+    }
+    let mut pos: i64 = 0;
+    // A zero-distance move from FILE_CURRENT only queries the file pointer.
+    // SAFETY: `handle` is valid and `pos` is a valid out pointer.
+    if unsafe { SetFilePointerEx(handle as HANDLE, 0, &mut pos, FILE_CURRENT) } == 0 {
+        return Err(io::Error::last_os_error());
+    }
+    match u64::try_from(pos) {
+        Ok(pos) => Ok(Some(pos)),
+        Err(_) => Err(io::Error::new(
+            io::ErrorKind::InvalidData,
+            "negative file offset",
+        )),
+    }
+}
 
 /// Generic wrapper for any type that can be converted to raw `fd/HANDLE`
 /// this type can be used in coroutine context without blocking the thread
 ///
 /// On Windows `Read`/`Write` go through `ReadFile`/`WriteFile`, which do not
 /// work on socket handles. Use the [`crate::net`] types for sockets; this
 /// wrapper is for files and pipes.
+///
+/// A regular file handle must be opened with `FILE_FLAG_OVERLAPPED` (for
+/// example with [`std::os::windows::fs::OpenOptionsExt::custom_flags`]) so it
+/// can be registered with the I/O completion port. `CoIo` keeps track of the
+/// file offset for disk handles and fills it into each request; the offset of
+/// pipes is ignored by the system.
 #[derive(Debug)]
 pub struct CoIo<T: AsRawHandle> {
     inner: T,
     io: io_impl::IoData,
+    /// Current sequential offset of a disk file handle, `None` for pipes and
+    /// other handles without a byte offset.
+    file_offset: Option<u64>,
     #[cfg(feature = "io_timeout")]
     read_timeout: AtomicDuration,
     #[cfg(feature = "io_timeout")]
@@ -54,11 +94,17 @@ impl<T: AsRawHandle> CoIo<T> {
             }
         }
 
-        let handle = CoHandle(io.as_raw_handle());
+        let raw_handle = io.as_raw_handle();
+        let file_offset = match query_file_offset(raw_handle) {
+            Ok(offset) => offset,
+            Err(e) => return Err(Error::new(e, io)),
+        };
+        let handle = CoHandle(raw_handle);
         match io_impl::add_socket(&handle) {
             Ok(io_data) => Ok(CoIo {
                 inner: io,
                 io: io_data,
+                file_offset,
                 #[cfg(feature = "io_timeout")]
                 read_timeout: AtomicDuration::new(None),
                 #[cfg(feature = "io_timeout")]
@@ -86,8 +132,24 @@ impl<T: AsRawHandle> CoIo<T> {
     }
 
     /// convert back to original type
-    #[inline]
     pub fn into_inner(self) -> T {
+        // Overlapped operations used the offset in OVERLAPPED and left the
+        // handle's file pointer untouched; move it to the position `CoIo`
+        // reached before handing the handle back.
+        if let Some(pos) = self.file_offset {
+            if let Ok(dist) = i64::try_from(pos) {
+                // SAFETY: `self.inner` owns a valid handle and the pointer
+                // argument may be null when only setting the position.
+                unsafe {
+                    SetFilePointerEx(
+                        self.inner.as_raw_handle() as HANDLE,
+                        dist,
+                        std::ptr::null_mut(),
+                        FILE_BEGIN,
+                    );
+                }
+            }
+        }
         self.inner
     }
 
@@ -121,28 +183,40 @@ impl<T: AsRawHandle> CoIo<T> {
 impl<T: AsRawHandle + Read> Read for CoIo<T> {
     fn read(&mut self, buf: &mut [u8]) -> io::Result<usize> {
         self.io.reset();
+        let offset = self.file_offset.unwrap_or(0);
         let reader = PipeRead::new(
             self,
             buf,
+            offset,
             #[cfg(feature = "io_timeout")]
             self.read_timeout.get(),
         );
         yield_with_io(&reader, reader.is_coroutine);
-        reader.done()
+        let n = reader.done()?;
+        if let Some(pos) = self.file_offset.as_mut() {
+            *pos += n as u64;
+        }
+        Ok(n)
     }
 }
 
 impl<T: AsRawHandle + Write> Write for CoIo<T> {
     fn write(&mut self, buf:
```

**File**: `src/io/sys/windows/iocp.rs` (modified, +6/-1)
```diff
@@ -248,18 +248,23 @@ impl Selector {
             // info!("select got overlapped, status = {}", overlapped.Internal);
 
             const STATUS_CANCELLED_U32: u32 = STATUS_CANCELLED as u32;
+            const STATUS_END_OF_FILE_U32: u32 = STATUS_END_OF_FILE as u32;
             // check the status
             match overlapped.Internal as u32 {
                 ERROR_OPERATION_ABORTED | STATUS_CANCELLED_U32 => {
                     warn!("coroutine timeout, stat=0x{:x}", overlapped.Internal);
                     set_co_para(&mut co, io::Error::new(io::ErrorKind::TimedOut, "timeout"));
                     // timer data is popped already
                 }
-                NO_ERROR => {
+                NO_ERROR | STATUS_END_OF_FILE_U32 => {
                     // do nothing here
                     // need a way to detect timeout, it's not safe to del timer here
                     // according to windows API it's can't cancel the completed io operation
                     // the timeout function would remove the timer handle
+                    //
+                    // STATUS_END_OF_FILE is a normal completion for a read at
+                    // the end of a file, with zero bytes transferred
+                    // (InternalHigh is 0), so the read returns 0.
                 }
                 err => {
                     error!("iocp err=0x{err:08x}");
```

**File**: `src/io/sys/windows/miow.rs` (modified, +10/-0)
```diff
@@ -848,9 +848,14 @@ pub unsafe fn pipe_read_overlapped(
     handle: RawHandle,
     buf: &mut [u8],
     overlapped: *mut OVERLAPPED,
+    offset: u64,
 ) -> io::Result<Option<usize>> {
     let wait = FALSE;
     let len = std::cmp::min(buf.len(), u32::MAX as usize) as u32;
+    // Regular files read at the offset in OVERLAPPED and do not use or
+    // advance the handle's file pointer; pipes ignore these fields.
+    (*overlapped).Anonymous.Anonymous.Offset = offset as u32;
+    (*overlapped).Anonymous.Anonymous.OffsetHigh = (offset >> 32) as u32;
     let res = cvt_ret({
         ReadFile(
             handle as HANDLE,
@@ -886,9 +891,14 @@ pub unsafe fn pipe_write_overlapped(
     handle: RawHandle,
     buf: &[u8],
     overlapped: *mut OVERLAPPED,
+    offset: u64,
 ) -> io::Result<Option<usize>> {
     let wait = FALSE;
     let len = std::cmp::min(buf.len(), u32::MAX as usize) as u32;
+    // Regular files write at the offset in OVERLAPPED and do not use or
+    // advance the handle's file pointer; pipes ignore these fields.
+    (*overlapped).Anonymous.Anonymous.Offset = offset as u32;
+    (*overlapped).Anonymous.Anonymous.OffsetHigh = (offset >> 32) as u32;
     let res = cvt_ret({
         WriteFile(
             handle as HANDLE,
```

---

### Incident Patch 2: `ca9a906f` (2026-12-17)
**Commit Message**: fix(io_uring): keep io waiters in place across done()

Apply the same concurrent-resume race fix as the Windows IOCP backend to
the Linux io_uring waiters: take &self/&mut self in done() instead of
moving the waiter, and drop the DelayDrop guard first so a subscribe
guard on the original address is observed.

Cross-shard submissions (plain-thread/proxy I/O and coroutines resumed
on the timer thread) can be resumed by the ring owner before subscribe
returns, exposing the copied DelayDrop state and the field drop order.
Also add a deterministic cross-shard concurrent-resume regression test.

**File**: `CHANGES.md` (modified, +1/-0)
```diff
@@ -2,6 +2,7 @@
 
 * support regular files in Windows `CoIo`: disk handles are tracked as a sequential offset and each `OVERLAPPED` request carries it (pipes ignore it); end-of-file completions read as zero bytes, and `into_inner` syncs the handle's file pointer to the reached position; add regular-file tests and the `windows_file_read`/`windows_file_copy` examples
 * fix a Windows io busy loop when an IOCP completion resumes the coroutine before `subscribe` returns: waiters are no longer moved out of their stack slot in `done` and drop their `DelayDrop` guard first, so the concurrent guard drop is observed instead of spinning in `yield_now`; add a deterministic regression test for the concurrent-resume race
+* apply the same waiter-race fix to the Linux `io_uring` adapters (keep waiters in place across `done` and drop `DelayDrop` first), covering cross-shard submissions from the plain-thread/proxy and timer-thread paths; add a matching concurrent-resume regression test
 * fold the panic payload slot into `Join`, removing the extra `Arc<AtomicOption<...>>` allocation per spawned coroutine (internal cleanup, no API change)
 * make the `JoinHandle` constructor a crate-private `JoinHandle::new` instead of a free `make_join_handle` function (internal cleanup, no API change)
 * make `JoinHandle` `Send + Sync` regardless of the result type `T`, matching `std::thread::JoinHandle`; every spawn API still requires `T: Send`
```

**File**: `src/io/sys/linux_uring/net/socket_peek.rs` (modified, +7/-2)
```diff
@@ -16,11 +16,13 @@ use crate::scheduler::get_scheduler;
 use crate::sync::delay_drop::DelayDrop;
 
 pub struct SocketPeek<'a> {
+    // Must be dropped first: it waits for a possibly still-running subscribe
+    // before the other fields it accesses are torn down.
+    can_drop: DelayDrop,
     event_data: Arc<EventData>,
     buf: &'a mut [u8],
     #[cfg(feature = "io_timeout")]
     timeout: Option<Duration>,
-    can_drop: DelayDrop,
     pub(crate) is_coroutine: bool,
 }
 
@@ -40,7 +42,10 @@ impl<'a> SocketPeek<'a> {
         }
     }
 
-    pub fn done(self) -> io::Result<usize> {
+    // Takes `&self` rather than `self`: moving the waiter would move its
+    // address-based `DelayDrop`, so a concurrent `subscribe` would reset the
+    // old copy while the moved copy spins forever in `DelayDrop::wait`.
+    pub fn done(&self) -> io::Result<usize> {
         co_io_result(&self.event_data, self.is_coroutine)
     }
 }
```

**File**: `src/io/sys/linux_uring/net/socket_read.rs` (modified, +133/-2)
```diff
@@ -15,12 +15,24 @@ use crate::io::AsIoData;
 use crate::scheduler::get_scheduler;
 use crate::sync::delay_drop::DelayDrop;
 
+/// Test-only hook called after a read request has been submitted, before the
+/// subscribe guard is released. Used to hold the submitting worker open while
+/// another worker resumes the coroutine for the concurrent-resume race test.
+#[cfg(test)]
+type AfterSubmitHook = Box<dyn FnOnce(usize) + Send>;
+
+#[cfg(test)]
+pub(crate) static AFTER_SUBMIT_HOOK: std::sync::Mutex<Option<AfterSubmitHook>> =
+    std::sync::Mutex::new(None);
+
 pub struct SocketRead<'a> {
+    // Must be dropped first: it waits for a possibly still-running subscribe
+    // before the other fields it accesses are torn down.
+    can_drop: DelayDrop,
     event_data: Arc<EventData>,
     buf: &'a mut [u8],
     #[cfg(feature = "io_timeout")]
     timeout: Option<Duration>,
-    can_drop: DelayDrop,
     pub(crate) is_coroutine: bool,
 }
 
@@ -40,7 +52,10 @@ impl<'a> SocketRead<'a> {
         }
     }
 
-    pub fn done(self) -> io::Result<usize> {
+    // Takes `&self` rather than `self`: moving the waiter would move its
+    // address-based `DelayDrop`, so a concurrent `subscribe` would reset the
+    // old copy while the moved copy spins forever in `DelayDrop::wait`.
+    pub fn done(&self) -> io::Result<usize> {
         co_io_result(&self.event_data, self.is_coroutine)
     }
 }
@@ -75,6 +90,19 @@ impl EventSource for SocketRead<'_> {
         #[cfg(not(feature = "io_cancel"))]
         submit_co!(s, &self.event_data, co, entry);
 
+        #[cfg(test)]
+        {
+            // Keep the `DelayDrop` guard alive while another worker resumes
+            // the coroutine, to exercise the concurrent-resume wait path.
+            let hook = AFTER_SUBMIT_HOOK
+                .lock()
+                .unwrap_or_else(|e| e.into_inner())
+                .take();
+            if let Some(hook) = hook {
+                hook(&self.can_drop as *const _ as usize);
+            }
+        }
+
         #[cfg(feature = "io_cancel")]
         {
             cancel.set_io(CancelIoData::new(&event_data));
@@ -84,3 +112,106 @@ impl EventSource for SocketRead<'_> {
         }
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+    use crate::io::CoIo;
+    use crate::scheduler::get_scheduler;
+    use crate::sync::delay_drop::test_probe;
+    use crate::yield_now::yield_with_io;
+    use std::io::Write;
+    use std::os::unix::net::UnixStream;
+    use std::sync::atomic::Ordering;
+    use std::sync::mpsc;
+    use std::time::{Duration, Instant};
+
+    /// Regression test for the concurrent-resume race.
+    ///
+    /// Force a request onto another worker's ring shard so its completion is
+    /// handled concurrently with `subscribe`; the resumed coroutine must wait
+    /// in `DelayDrop::wait` for the guard on the waiter's original address.
+    #[test]
+    fn concurrent_resume_waits_for_subscribe_guard() {
+        if crate::io::Selector::new(1).is_err() {
+            eprintln!("skipping concurrent resume test: io_uring ring unavailable");
+            return;
+        }
+        let workers = get_scheduler().workers;
+        if workers < 2 {
+            eprintln!("skipping concurrent resume test: need at least 2 workers");
+            return;
+        }
+
+        let (sock, mut peer) = UnixStream::pair().unwrap();
+        peer.write_all(b"test").unwrap();
+
+        test_probe::WATCH_ADDR.store(0, Ordering::Release);
+        test_probe::WAIT_OBSERVED.store(0, Ordering::Release);
+
+        let (addr_tx, addr_rx) = mpsc::channel::<usize>();
+        let (release_tx, release_rx) = mpsc::channel::<()>();
+        let hook: AfterSubmitHook = Box::new(move |addr: usize| {
+            test_probe::WATCH_ADDR.store(addr, Ordering::Release);
+            let _ = addr_tx.send(addr);
+            let _ = release_rx.recv();
+        });
+        *AFTER_SUBMIT_HOOK.lock().unwrap_or_else(|e| e.into_inner()) = Some(hook);
+
+        let (result_tx, result_rx) = mpsc::channel();
+        let handle = unsafe {
+            crate::coroutine::Builder::new().id(0).spawn(move || {
+                let io = CoIo::new(sock).unwrap();
+                let mut buf = [0u8; 4];
+                let res = {
+                    let mut reader = SocketRead::new(
+                        &io,
+                        &mut buf,
+                        #[cfg(feature = "io_timeout")]
+                        None,
+                    );
+                    // Put the request on worker 1's ring so worker 0, which is
+                    // running `subscribe`, is not the shard owner.
+                    Arc::get_mut(&mut reader.event_data)
+                        .expect("unique request")
+                        .shard = 1;
+                    yield_with_io(&reader, reader.is_coroutine);
+                    reader.done()
+                };
+                let _ = result_tx.send(res.map(|n| (n, buf)));
+            })
+
```

**File**: `src/io/sys/linux_uring/net/tcp_listener_accept.rs` (modified, +7/-2)
```diff
@@ -18,9 +18,11 @@ use crate::scheduler::get_scheduler;
 use crate::sync::delay_drop::DelayDrop;
 
 pub struct TcpListenerAccept<'a> {
+    // Must be dropped first: it waits for a possibly still-running subscribe
+    // before the other fields it accesses are torn down.
+    can_drop: DelayDrop,
     event_data: Arc<EventData>,
     socket: &'a std::net::TcpListener,
-    can_drop: DelayDrop,
     pub(crate) is_coroutine: bool,
 }
 
@@ -34,7 +36,10 @@ impl<'a> TcpListenerAccept<'a> {
         })
     }
 
-    pub fn done(self) -> io::Result<(TcpStream, SocketAddr)> {
+    // Takes `&self` rather than `self`: moving the waiter would move its
+    // address-based `DelayDrop`, so a concurrent `subscribe` would reset the
+    // old copy while the moved copy spins forever in `DelayDrop::wait`.
+    pub fn done(&self) -> io::Result<(TcpStream, SocketAddr)> {
         let fd = co_io_result(&self.event_data, self.is_coroutine)? as libc::c_int;
         // Accept returns the new socket; SOCK_NONBLOCK | SOCK_CLOEXEC were
         // passed with the Accept SQE.
```

**File**: `src/io/sys/linux_uring/net/tcp_stream_connect.rs` (modified, +23/-9)
```diff
@@ -20,13 +20,15 @@ use crate::scheduler::get_scheduler;
 use crate::sync::delay_drop::DelayDrop;
 
 pub struct TcpStreamConnect {
+    // Must be dropped first: it waits for a possibly still-running subscribe
+    // before the other fields it accesses are torn down.
+    can_drop: DelayDrop,
     event_data: Arc<EventData>,
-    io_data: IoData,
-    stream: Socket,
+    io_data: Option<IoData>,
+    stream: Option<Socket>,
     addr: SockAddr,
     #[cfg(feature = "io_timeout")]
     timeout: Option<Duration>,
-    can_drop: DelayDrop,
     pub(crate) is_coroutine: bool,
 }
 
@@ -50,8 +52,8 @@ impl TcpStreamConnect {
 
         Ok(TcpStreamConnect {
             event_data,
-            io_data: io,
-            stream: socket,
+            io_data: Some(io),
+            stream: Some(socket),
             addr: addr.into(),
             #[cfg(feature = "io_timeout")]
             timeout,
@@ -67,10 +69,18 @@ impl TcpStreamConnect {
         Ok(false)
     }
 
-    pub fn done(self) -> io::Result<TcpStream> {
+    // Takes `&mut self` rather than `self`: moving the waiter would move its
+    // address-based `DelayDrop`, so a concurrent `subscribe` would reset the
+    // old copy while the moved copy spins forever in `DelayDrop::wait`.
+    pub fn done(&mut self) -> io::Result<TcpStream> {
         co_io_result(&self.event_data, self.is_coroutine)?;
-        let stream: std::net::TcpStream = self.stream.into();
-        Ok(TcpStream::from_stream(stream, self.io_data))
+        let stream = self.stream.take().expect("connect waiter already finished");
+        let stream: std::net::TcpStream = stream.into();
+        let io_data = self
+            .io_data
+            .take()
+            .expect("connect waiter already finished");
+        Ok(TcpStream::from_stream(stream, io_data))
     }
 }
 
@@ -86,8 +96,12 @@ impl EventSource for TcpStreamConnect {
             s.get_selector().add_io_timer(&self.event_data, dur);
         }
 
+        let stream = self
+            .stream
+            .as_ref()
+            .expect("connect waiter already finished");
         let entry = opcode::Connect::new(
-            types::Fd(self.stream.as_raw_fd()),
+            types::Fd(stream.as_raw_fd()),
             self.addr.as_ptr() as *const libc::sockaddr,
             self.addr.len(),
         )
```

**File**: `src/io/sys/linux_uring/net/udp_recv_from.rs` (modified, +7/-2)
```diff
@@ -18,6 +18,9 @@ use crate::scheduler::get_scheduler;
 use crate::sync::delay_drop::DelayDrop;
 
 pub struct UdpRecvFrom<'a> {
+    // Must be dropped first: it waits for a possibly still-running subscribe
+    // before the other fields it accesses are torn down.
+    can_drop: DelayDrop,
     event_data: Arc<EventData>,
     _buf: &'a mut [u8],
     _socket: &'a std::net::UdpSocket,
@@ -26,7 +29,6 @@ pub struct UdpRecvFrom<'a> {
     msg: Option<libc::msghdr>,
     #[cfg(feature = "io_timeout")]
     timeout: Option<Duration>,
-    can_drop: DelayDrop,
     pub(crate) is_coroutine: bool,
 }
 
@@ -51,7 +53,10 @@ impl<'a> UdpRecvFrom<'a> {
         }
     }
 
-    pub fn done(self) -> io::Result<(usize, SocketAddr)> {
+    // Takes `&self` rather than `self`: moving the waiter would move its
+    // address-based `DelayDrop`, so a concurrent `subscribe` would reset the
+    // old copy while the moved copy spins forever in `DelayDrop::wait`.
+    pub fn done(&self) -> io::Result<(usize, SocketAddr)> {
         let n = co_io_result(&self.event_data, self.is_coroutine)?;
         let msg = self
             .msg
```

**File**: `src/io/sys/linux_uring/net/unix_listener_accept.rs` (modified, +7/-2)
```diff
@@ -18,9 +18,11 @@ use crate::scheduler::get_scheduler;
 use crate::sync::delay_drop::DelayDrop;
 
 pub struct UnixListenerAccept<'a> {
+    // Must be dropped first: it waits for a possibly still-running subscribe
+    // before the other fields it accesses are torn down.
+    can_drop: DelayDrop,
     event_data: Arc<EventData>,
     socket: &'a net::UnixListener,
-    can_drop: DelayDrop,
     pub(crate) is_coroutine: bool,
 }
 
@@ -34,7 +36,10 @@ impl<'a> UnixListenerAccept<'a> {
         })
     }
 
-    pub fn done(self) -> io::Result<(UnixStream, SocketAddr)> {
+    // Takes `&self` rather than `self`: moving the waiter would move its
+    // address-based `DelayDrop`, so a concurrent `subscribe` would reset the
+    // old copy while the moved copy spins forever in `DelayDrop::wait`.
+    pub fn done(&self) -> io::Result<(UnixStream, SocketAddr)> {
         let fd = co_io_result(&self.event_data, self.is_coroutine)? as libc::c_int;
         let stream = unsafe { net::UnixStream::from_raw_fd(fd) };
         stream.set_nonblocking(true)?;
```

**File**: `src/io/sys/linux_uring/net/unix_recv_from.rs` (modified, +7/-2)
```diff
@@ -24,13 +24,15 @@ use crate::sync::delay_drop::DelayDrop;
 /// the datagram with the std `recv_from`, which returns the address. Only this
 /// Unix-datagram path pays the extra syscall.
 pub struct UnixRecvFrom<'a> {
+    // Must be dropped first: it waits for a possibly still-running subscribe
+    // before the other fields it accesses are torn down.
+    can_drop: DelayDrop,
     event_data: Arc<EventData>,
     buf: &'a mut [u8],
     socket: &'a std::os::unix::net::UnixDatagram,
     peek: [u8; 1],
     #[cfg(feature = "io_timeout")]
     timeout: Option<Duration>,
-    can_drop: DelayDrop,
     pub(crate) is_coroutine: bool,
 }
 
@@ -48,7 +50,10 @@ impl<'a> UnixRecvFrom<'a> {
         }
     }
 
-    pub fn done(self) -> io::Result<(usize, SocketAddr)> {
+    // Takes `&mut self` rather than `self`: moving the waiter would move its
+    // address-based `DelayDrop`, so a concurrent `subscribe` would reset the
+    // old copy while the moved copy spins forever in `DelayDrop::wait`.
+    pub fn done(&mut self) -> io::Result<(usize, SocketAddr)> {
         co_io_result(&self.event_data, self.is_coroutine)?;
         self.socket.recv_from(self.buf)
     }
```

---

### Incident Patch 3: `f09ff090` (2026-12-18)
**Commit Message**: refactor: only query stack usage for debug logging

Detect stack overflows solely from Generator::is_overflowed; the stack usage sample is only needed for the debug print, so fetch name and usage only when that logging is enabled and use the stored stack size for the pool check.

**File**: `CHANGES.md` (modified, +1/-1)
```diff
@@ -10,7 +10,7 @@
 * update `rcu_cell` to 1.3.4 and clear the io_uring active-request slot with its safe `RcuWeak::compare_exchange_raw` (the exact 1.2.5 pin is no longer needed); update `windows-sys` to 0.101
 * treat the generator's forced unwind of a dropped suspended coroutine as a coroutine cancellation, so the stack-local guards it drops do not poison the sync primitives (the existing `generator = "0.8.12"` requirement picks up the generator behavior automatically)
 * detect a coroutine stack overflow from the `StackErr` the coroutine ended with, so the process always exits with `stack overflow detected`; the stack usage sample alone missed overflows whose frames did not write the bottom of the stack, and the process kept running with an abandoned coroutine
-* update `generator` to 0.8.16 and detect stack overflows with `Generator::is_overflowed` instead of matching `Error::StackErr`, so a body that panics with `StackErr` is not mistaken for an overflow; run the stack-overflow test on Windows as well
+* update `generator` to 0.8.16 and detect stack overflows solely with `Generator::is_overflowed`, dropping the stack usage sample check, so a body that panics with `StackErr` is not mistaken for an overflow; stack usage is now only queried for the debug print, not on every coroutine completion; run the stack-overflow test on Windows as well
 * simplify the internal io waiter types: remove the `OptionCell` wrapper, make every waiter's `done` consume `self`, and unify the connect `check_connected` interface across backends (internal cleanup, no API change)
 * store `EventSubscriber`'s event source as a thin pointer plus a type-erased subscribe function, removing the `transmute` lifetime erasure from the `yield_with` helpers (internal cleanup, no API change)
 * enable `#![deny(missing_docs)]` and document the remaining public API items (documentation only, no API change)
```

**File**: `src/coroutine_impl.rs` (modified, +9/-11)
```diff
@@ -8,6 +8,7 @@ use std::time::Duration;
 use crate::cancel::Cancel;
 use crate::config::config;
 use crate::join::{Join, JoinHandle};
+use crate::likely::unlikely;
 use crate::local::get_co_local_data;
 use crate::local::CoroutineLocal;
 use crate::park::Park;
@@ -86,23 +87,20 @@ impl Done {
         // just consume the coroutine
         // destroy the local storage
         let local = unsafe { Box::from_raw(get_co_local(&co)) };
-        let name = local.get_co().name();
-
-        // recycle the coroutine
-        let (size, used) = co.stack_usage();
-        // The usage check alone misses most overflows: without full usage
-        // tracking (odd stack size) only a few words at the bottom of the
-        // stack are sampled, and an overflowing frame need not write them.
-        if overflowed || used == size {
-            eprintln!("stack overflow detected, size={size}");
+        let stack_size = local.get_co().stack_size();
+        if unlikely(overflowed) {
+            eprintln!("stack overflow detected, size={stack_size}");
             ::std::process::exit(1);
         }
         // show the actual used stack size in debug log
-        if local.get_co().stack_size() & 1 == 1 {
+        if stack_size & 1 == 1 {
+            let name = local.get_co().name();
+            let (size, used) = co.stack_usage();
             println!("coroutine name = {name:?}, stack size = {size},  used size = {used}");
         }
 
-        if size == config().get_stack_size() {
+        // recycle the coroutine
+        if stack_size == config().get_stack_size() {
             get_scheduler().pool.put(co);
         }
     }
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

## X. windows): support regular file offsets in CoIo and fix io waiter race

**RULE**:
When implementing operations in `CHANGES.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Xudong-Huang/may. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `59124585`: windows): support regular file offsets in CoIo and fix io waiter race. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGES.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
* support regular files in Windows `CoIo`: disk handles are tracked as a sequential offset and each `OVERLAPPED` request carries it (pipes ignore it); end-of-file completions read as zero bytes, and `into_inner` syncs the handle's file pointer to the reached position; add regular-file tests and the `windows_file_read`/`windows_file_copy` examples
* fix a Windows io busy loop when an IOCP completion resumes the coroutine before `subscribe` returns: waiters are no longer moved out of their stack slot in `done` and drop their `DelayDrop` guard first, so the concurrent guard drop is observed instead of spinning in `yield_now`; add a deterministic regression test for the concurrent-resume race
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `59124585` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
