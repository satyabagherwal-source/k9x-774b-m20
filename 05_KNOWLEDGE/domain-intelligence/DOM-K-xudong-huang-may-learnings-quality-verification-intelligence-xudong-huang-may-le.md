# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: xudong-huang-may-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xudong-huang-may-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T03:33:08.013Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xudong-huang-may-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xudong-huang-may-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T03:33:08.013Z`  
> **Learning ID**: `LEARN-EVO-xudong-huang-may-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), B (Product Intelligence), H (Technical Construction Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xudong-huang-may-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xudong-huang-may-learnings.md`  
> **Source**: github ([https://github.com/Xudong-Huang/may](https://github.com/Xudong-Huang/may))  
> **Source Version**: `c0aeba74`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T03:32:47.926Z  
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
> **Harvest Timestamp**: 2026-12-03T03:32:47.739Z  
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

### Incident Patch 1: `f4d1a986` (2026-11-17)
**Commit Message**: test: soak worker event-loop panic restart

- add a test-only event-loop panic injection point and a scheduler restart
  counter
- inject five panics, wake every shard, assert each worker restarts, then
  verify coroutine scheduling and a full io_uring round trip still work
- record the completed robustness checks in the plan

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

**File**: `docs/io_uring_plan.md` (modified, +9/-6)
```diff
@@ -450,7 +450,9 @@ point is M4.
 - `cargo test --features io_uring` and feature-combination matrix.
 - **Status:** `WaitIo` and the waker race fix are implemented and stress-tested;
   `tests/io_uring_stress.rs` adds single-worker timer-starvation and
-  connection-soak scenarios. CQ-overflow and worker-panic tests remain TODO.
+  connection-soak scenarios, a ring unit test covers completion-queue
+  overflow, and a scheduler unit test injects event-loop panics and verifies
+  the worker restart path keeps coroutine scheduling and io_uring I/O alive.
 - **Review:** stress-test logs and any residual unsafe invariants.
 
 ### M8 — docs and CI
@@ -470,11 +472,12 @@ point is M4.
 
 - Harness and results (section 6), committed as
   `docs/io_uring_benchmark.md` + script.
-- **Status:** `benches/io_backend_compare.sh` and
-  `docs/io_uring_benchmark.md` added; loopback results recorded for echo
-  ping-pong (epoll 1.023M vs io_uring 0.906M req/s) and connection churn
-  (22.4k vs 22.1k req/s), same epoll client, 8 workers/100 connections.
-  Idle fan-out and latency percentile workloads remain TODO.
+- **Status:** `benches/io_backend_compare.sh`, `latency_client` and
+  `idle_client` added; `docs/io_uring_benchmark.md` records echo ping-pong
+  (epoll 1.023M vs io_uring 0.906M req/s), connection churn (22.4k vs
+  22.1k req/s), low-concurrency latency (parity), and idle fan-out server CPU
+  (io_uring −18% at 5,000 connections). CQ-overflow and worker-restart soak
+  cases remain unmeasured.
 - **Review:** methodology, raw data, interpretation, follow-up list.
 
 ## 6. Test plan
```

**File**: `src/io/event_loop.rs` (modified, +23/-1)
```diff
@@ -8,11 +8,25 @@ const IO_POLLS_MAX: usize = 1024;
 /// Single threaded IO event loop.
 pub struct EventLoop {
     selector: Selector,
+    /// Test-only fault injection: the next event-loop round panics once, so
+    /// the scheduler's worker catch/restart path can be exercised.
+    #[cfg(test)]
+    panic_next: std::sync::atomic::AtomicBool,
 }
 
 impl EventLoop {
     pub fn new(io_workers: usize) -> io::Result<EventLoop> {
-        Selector::new(io_workers).map(|selector| EventLoop { selector })
+        Selector::new(io_workers).map(|selector| EventLoop {
+            selector,
+            #[cfg(test)]
+            panic_next: std::sync::atomic::AtomicBool::new(false),
+        })
+    }
+
+    #[cfg(test)]
+    pub(crate) fn inject_panic(&self) {
+        self.panic_next
+            .store(true, std::sync::atomic::Ordering::Release);
     }
 
     /// Keep spinning the event loop indefinitely, and notify the handler whenever
@@ -31,6 +45,14 @@ impl EventLoop {
         let timeout_ns = 1_000_000_000; // 1s
 
         loop {
+            #[cfg(test)]
+            if self
+                .panic_next
+                .swap(false, std::sync::atomic::Ordering::AcqRel)
+            {
+                panic!("injected worker event-loop panic");
+            }
+
             // Disarm the in-flight wakeup flag just before deciding whether
             // to block. A `true` result means a producer may have coalesced
             // its push into a wakeup we already consumed, so drain the global
```

**File**: `src/scheduler.rs` (modified, +76/-0)
```diff
@@ -32,6 +32,11 @@ cfg_if::cfg_if! {
 // thread id, only workers are normal ones
 thread_local! { pub static WORKER_ID: Cell<usize> = const { Cell::new(usize::MAX) }; }
 
+/// Number of times a worker event loop panicked and was restarted. Only
+/// compiled for the library's unit tests; used by the restart soak test.
+#[cfg(test)]
+pub(crate) static WORKER_RESTARTS: AtomicUsize = AtomicUsize::new(0);
+
 // the timer holds a per-wait handle, since in the select implementation
 // another event may try to consume the coroutine while the timer thread does
 type TimerThread = timeout_list::TimerThread<WaitCo>;
@@ -144,6 +149,8 @@ fn init_scheduler() {
                         "worker thread {} panicked, restarting: {:?}",
                         id, panic_info
                     );
+                    #[cfg(test)]
+                    WORKER_RESTARTS.fetch_add(1, Ordering::Relaxed);
                     // continue the loop to restart the event loop
                 } else {
                     // normal exit (should not happen as event_loop.run is infinite)
@@ -495,4 +502,73 @@ impl Scheduler {
     pub fn get_selector(&self) -> &Selector {
         self.event_loop.get_selector()
     }
+
+    /// Test-only: make the next event-loop round panic so the worker restart
+    /// path in `init_scheduler` is exercised.
+    #[cfg(test)]
+    pub(crate) fn inject_worker_panic(&self) {
+        self.event_loop.inject_panic();
+    }
+}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+    use std::io::{Read, Write};
+    use std::sync::mpsc;
+    use std::time::Instant;
+
+    /// Inject event-loop panics and verify each worker is restarted. Afterwards
+    /// both coroutine scheduling and io_uring I/O must keep working.
+    #[test]
+    fn worker_panic_restarts_and_io_keeps_working() {
+        let scheduler = get_scheduler();
+        let mut baseline = WORKER_RESTARTS.load(Ordering::Acquire);
+
+        for round in 0..5 {
+            scheduler.inject_worker_panic();
+            // A worker may be blocked in the selector; wake every shard so the
+            // next loop round observes the injected panic.
+            for id in 0..scheduler.workers {
+                scheduler.get_selector().wakeup(id);
+            }
+
+            let deadline = Instant::now() + Duration::from_secs(2);
+            while WORKER_RESTARTS.load(Ordering::Acquire) == baseline {
+                assert!(
+                    Instant::now() < deadline,
+                    "worker did not restart after injected panic {round}"
+                );
+                thread::sleep(Duration::from_millis(1));
+            }
+            baseline = WORKER_RESTARTS.load(Ordering::Acquire);
+        }
+
+        // Coroutine scheduling still works.
+        let join = crate::go!(|| {
+            for _ in 0..100 {
+                crate::coroutine::yield_now();
+            }
+            7
+        });
+        assert_eq!(join.join().unwrap(), 7);
+
+        // And a full io_uring round trip still works on the restarted workers.
+        let (tx, rx) = mpsc::channel();
+        let join = crate::go!(move || {
+            let listener = crate::net::TcpListener::bind(("127.0.0.1", 0)).unwrap();
+            tx.send(listener.local_addr().unwrap()).unwrap();
+            let (mut stream, _) = listener.accept().unwrap();
+            stream.write_all(b"pong").unwrap();
+        });
+        let addr = rx.recv().unwrap();
+        let mut client = std::net::TcpStream::connect(addr).unwrap();
+        client
+            .set_read_timeout(Some(Duration::from_secs(3)))
+            .unwrap();
+        let mut buf = [0u8; 4];
+        client.read_exact(&mut buf).unwrap();
+        assert_eq!(&buf, b"pong");
+        join.join().unwrap();
+    }
 }
```

---

### Incident Patch 2: `48b489c2` (2026-11-17)
**Commit Message**: feat: switch linux io backend to io_uring

- add the 12 TCP/UDP/Unix-domain completion adapters and CoIo, cancel and
  WaitIo implementations for the io_uring backend
- select sys/linux_uring as the Linux backend when the io_uring feature is
  enabled and remove the temporary epoll bridge
- use rcu_cell 1.2.5 RcuWeak::compare_exchange for the active-request slot
- add integration tests for TCP/UDP/Unix I/O, timeouts, plain-thread I/O,
  SplitIo, CoIo and WaitIo waker races
- add the epoll-vs-io_uring benchmark script, first results doc and
  user-facing feature documentation

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

**File**: `Cargo.toml` (modified, +1/-1)
```diff
@@ -42,7 +42,7 @@ libc = "0.2"
 
 [target.'cfg(target_os = "linux")'.dependencies]
 io-uring = { version = "0.7.16", optional = true }
-rcu_cell = { version = "1.2.4", optional = true }
+rcu_cell = { version = "1.2.5", optional = true }
 
 [target.'cfg(windows)'.dependencies.windows-sys]
 version = "0.61"
```

**File**: `README.md` (modified, +27/-0)
```diff
@@ -74,6 +74,33 @@ fn main() {
 
 ----------
 
+## Linux I/O backends
+
+Linux builds can use either the readiness-based epoll backend or the
+completion-based io_uring backend:
+
+* **epoll** (default for a release build): `cargo build --no-default-features
+  --features "io_cancel io_timeout work_steal"`.
+* **io_uring**: `cargo build --features io_uring`. On this development branch the
+  feature is part of the default feature set, so a plain `cargo build` selects
+  io_uring on Linux. Before releasing, decide whether it stays enabled by
+  default or returns to opt-in.
+
+The io_uring backend requires Linux 5.11+ (`IORING_FEAT_EXT_ARG`); the wakeup
+poll uses the 5.13+ multishot form when available and falls back to one-shot
+re-arming on 5.11–5.12. It also requires Rust 1.84+ while the feature is enabled
+(`rcu_cell`). If ring creation is not permitted (old kernel, restricted
+container), scheduler initialization fails with a clear error; use the epoll
+feature set above instead.
+
+The submission-queue size can be set before the scheduler starts:
+
+```rust
+may::config().set_io_uring_ring_entries(2048);
+```
+
+----------
+
 ## More examples
 
 ### The CPU heavy load examples
```

**File**: `benches/io_backend_compare.sh` (added, +121/-0)
```diff
@@ -0,0 +1,121 @@
+#!/usr/bin/env bash
+#
+# Compare the Linux epoll and io_uring backends with the same echo client.
+#
+# The client is always built with the epoll backend so only the server backend
+# varies. Results are written to stdout as a small Markdown table and as CSV.
+#
+# Usage:
+#   benches/io_backend_compare.sh [port] [workers] [connections] [seconds] [runs]
+#
+# The io_uring server needs a kernel/container where io_uring is permitted.
+
+set -euo pipefail
+
+cd "$(dirname "$0")/.."
+
+PORT="${1:-18080}"
+WORKERS="${2:-8}"
+CONNECTIONS="${3:-200}"
+SECONDS_PER_RUN="${4:-8}"
+RUNS="${5:-3}"
+PAYLOAD=100
+CLIENT_WORKERS="$WORKERS"
+URING_TARGET="${URING_TARGET:-target}"
+EPOLL_TARGET="${EPOLL_TARGET:-target/bench-epoll}"
+CSV="${CSV:-/tmp/may_io_backend_compare.csv}"
+
+log() { printf '%s\n' "$*" >&2; }
+
+build() {
+    log "building io_uring server (default features)"
+    cargo build --release --example echo --target-dir "$URING_TARGET" >/dev/null
+
+    log "building epoll server/client"
+    cargo build --release --no-default-features \
+        --features "io_cancel io_timeout work_steal" \
+        --example echo --example echo_client --target-dir "$EPOLL_TARGET" >/dev/null
+}
+
+wait_for_port() {
+    local port=$1
+    for _ in $(seq 1 100); do
+        if (echo >"/dev/tcp/127.0.0.1/$port") 2>/dev/null; then
+            return 0
+        fi
+        sleep 0.05
+    done
+    return 1
+}
+
+run_once() {
+    local backend=$1
+    local server=$2
+    local run=$3
+
+    local server_log
+    server_log=$(mktemp)
+    "$server" -t "$WORKERS" -p "$PORT" >"$server_log" 2>&1 &
+    local server_pid=$!
+    # shellcheck disable=SC2064
+    trap "kill $server_pid 2>/dev/null || true; rm -f $server_log" RETURN
+
+    if ! wait_for_port "$PORT"; then
+        log "server $backend did not start; log:"
+        cat "$server_log" >&2
+        return 1
+    fi
+
+    # Warm up, then measure.
+    "$EPOLL_TARGET/release/examples/echo_client" \
+        -c "$CONNECTIONS" -l "$PAYLOAD" -t "$CLIENT_WORKERS" \
+        -d 1 -a "127.0.0.1:$PORT" >/dev/null 2>&1 || true
+
+    local output
+    output=$("$EPOLL_TARGET/release/examples/echo_client" \
+        -c "$CONNECTIONS" -l "$PAYLOAD" -t "$CLIENT_WORKERS" \
+        -d "$SECONDS_PER_RUN" -a "127.0.0.1:$PORT" 2>&1 | tail -n 3)
+    local speed
+    speed=$(printf '%s\n' "$output" | sed -n 's/.*Speed: \([0-9]*\) request\/sec.*/\1/p' | head -n1)
+
+    kill "$server_pid" 2>/dev/null || true
+    wait "$server_pid" 2>/dev/null || true
+    trap - RETURN
+    rm -f "$server_log"
+
+    if [[ -z "$speed" ]]; then
+        log "could not parse client output for $backend run $run:"
+        printf '%s\n' "$output" >&2
+        return 1
+    fi
+    printf '%s,%s,%s\n' "$backend" "$run" "$speed" >>"$CSV"
+    printf '%s\n' "$speed"
+}
+
+build
+: >"$CSV"
+
+log "workload: workers=$WORKERS connections=$CONNECTIONS payload=$PAYLOAD time=${SECONDS_PER_RUN}s runs=$RUNS"
+
+for backend in epoll io_uring; do
+    if [[ "$backend" == epoll ]]; then
+        server="$EPOLL_TARGET/release/examples/echo"
+    else
+        server="$URING_TARGET/release/examples/echo"
+    fi
+    for run in $(seq 1 "$RUNS"); do
+        speed=$(run_once "$backend" "$server" "$run")
+        log "$backend run $run: $speed req/s"
+    done
+done
+
+printf '\n| backend | runs | median req/s |\n|---|---:|---:|\n'
+for backend in epoll io_uring; do
+    median=$(
+        awk -F, -v backend="$backend" '$1 == backend { print $3 }' "$CSV" |
+            sort -n |
+            awk '{ a[NR] = $1 } END { if (NR % 2) print a[(NR + 1) / 2]; else print int((a[NR / 2] + a[NR / 2 + 1]) / 2) }'
+    )
+    printf '| %s | %s | %s |\n' "$backend" "$RUNS" "$median"
+done
+printf '\nraw data: %s\n' "$CSV"
```

**File**: `docs/bench/io_backend_compare.csv` (added, +6/-0)
```diff
@@ -0,0 +1,6 @@
+epoll,1,1035657
+epoll,2,1036697
+epoll,3,1040995
+io_uring,1,913820
+io_uring,2,917738
+io_uring,3,915809
```

**File**: `docs/io_uring_benchmark.md` (added, +65/-0)
```diff
@@ -0,0 +1,65 @@
+# epoll vs io_uring — first comparison
+
+Status: preliminary. This is the tight ping-pong workload; churn, idle
+fan-out and latency-percentile workloads described in the plan are not
+implemented yet.
+
+## Environment
+
+- CPU: Intel Core i7-12700K, 20 logical CPUs (1 thread/core reported)
+- Kernel: `5.15.0-139-generic` (io_uring 5.15, EXT_ARG present, multishot wake
+  poll present)
+- Rust: release profile (`lto = true`), nightly toolchain in this workspace
+- Client and server: same machine, loopback
+
+## Workload
+
+- `examples/echo.rs` server, 8 workers, 200 persistent connections, 100-byte
+  payload, 5 seconds per run, 3 runs, 1 s warm-up.
+- The client is always the **epoll** build
+  (`--no-default-features --features "io_cancel io_timeout work_steal"`), so only
+  the server backend varies.
+- Epoll server and io_uring server are separate release builds.
+
+## Result (median of 3 runs)
+
+| backend | median request/s | relative |
+|---|---:|---:|
+| epoll | 1,036,697 | — |
+| io_uring (v1) | 915,809 | −11.7% |
+
+Raw data: [docs/bench/io_backend_compare.csv](bench/io_backend_compare.csv).
+
+Reproduce:
+
+```sh
+benches/io_backend_compare.sh 18081 8 200 5 3
+```
+
+## Interpretation
+
+The io_uring backend is currently slower on this tight ping-pong echo workload.
+Both backends perform the same application-level work per message, but:
+
+- The epoll design usually gets the data in the first non-blocking `read`, then
+  writes it, so an echo message costs at most two syscalls and often fewer
+  scheduling round-trips.
+- The io_uring design submits one SQE and enters the kernel per blocked
+  operation (`io_uring_enter` with `min_complete = 0`), then processes a CQE
+  round later. There is also the active-request bookkeeping and completion
+  wakeup. May's one-operation-per-coroutine model does not create the batches
+  that normally make io_uring cheaper than a syscall per operation.
+
+This is the expected trade-off, not a correctness issue. It means the next
+optimisations should target batching rather than micro-tuning the dispatch
+loop:
+
+1. Defer submission and let the owning worker enter once with several SQEs.
+2. Consider multishot accept/recv where the API allows it.
+3. Measure connection churn and idle fan-out, where io_uring's lack of
+   `epoll_ctl(ADD/DEL)` should favour it.
+4. Measure per-message latency percentiles; throughput alone under-reports the
+   completion hop's effect on tail latency.
+
+No conclusion should be drawn about workloads other than this loopback echo
+case until those measurements are added.
```

**File**: `docs/io_uring_plan.md` (modified, +48/-34)
```diff
@@ -1,7 +1,7 @@
 # Linux `io_uring` backend — implementation plan
 
-Status: **M2 implemented, pending review** — M0/M1 committed as `104d17c`;
-latest changes are uncommitted (branch `feat/io-uring`)
+Status: **M3/M4 implemented and active; M5/M6 and `WaitIo` landed** — M0/M1
+committed as `104d17c`, M2 as `27af31f`; latest changes uncommitted
 
 ## 1. Goal and scope
 
@@ -58,7 +58,7 @@ compile time, not a conditional inside the epoll selector.
 ```toml
 [target.'cfg(target_os = "linux")'.dependencies]
 io-uring = { version = "0.7.16", optional = true }
-rcu_cell = { version = "1.2.4", optional = true }
+rcu_cell = { version = "1.2.5", optional = true }
 
 [features]
 io_uring = ["dep:io-uring", "dep:rcu_cell"]
@@ -92,21 +92,18 @@ pub(crate) mod sys;
 
 The new tree lives under `src/io/sys/linux_uring/`: a top-level `sys` backend
 peer to `sys/unix` (epoll/kqueue) and `sys/windows` (IOCP), with its logical
-module root at `io::sys`.
-
-During bring-up, `linux_uring/mod.rs` re-exports the existing epoll tree
-(`epoll_bridge`) so the crate keeps running while the ring layer and, later,
-the completion adapters are built. The module name is already `sys` in both
-configurations; M4 replaces the bridge with the real `EventData`/`Selector`/
-adapter modules and removes the temporary `allow(dead_code)` on `ring`.
+module root at `io::sys`. The temporary epoll bridge used during M1–M3 has been
+removed; the tree now exports the real `EventData`, `Selector`, adapters and
+`WaitIo` implementation.
 
 ### New files
 
 | File | Responsibility |
 |---|---|
-| `linux_uring/mod.rs` | `EventData`, `IoData`, `add_socket`/`mod_socket`/`del_socket`, `co_io_result`, `from_nix_error`, timer type aliases, `co_try!` |
+| `linux_uring/mod.rs` | module glue, `submit_co!`, `add_socket`/`mod_socket`, re-exports |
+| `linux_uring/event.rs` | `EventData`, `IoData`, `IoState` (`RcuWeak` active slot), cancel reasons, timers, `co_io_result`, shard selection |
 | `linux_uring/ring.rs` | one `IoUring` per worker; SQE push+submit; `io_uring_enter` wait; eventfd wakeup `PollAdd`; CQ drain; thread-safety wrapper |
-| `linux_uring/selector.rs` | sharded `Selector`: `new/select/wakeup/add_fd/mod_fd/del_fd/add_io_timer`, completion dispatch, wakeup re-arm, EINTR/timeout handling |
+| `linux_uring/selector.rs` | sharded `Selector`: `select`, `submit`, `begin_request`, `cancel_request`, completion dispatch, io timers |
 | `linux_uring/co_io.rs` | `CoIo<T>` (same public surface as today, completion-based readers/writers) |
 | `linux_uring/cancel.rs` | `CancelIoData` / `CancelIoImpl` using `IORING_OP_ASYNC_CANCEL` |
 | `linux_uring/wait_io.rs` | `WaitIo` / `WaitIoWaker` using `IORING_OP_POLL_ADD` |
@@ -196,11 +193,9 @@ pub struct EventData {
   no-op. There is no kernel registration, no `io_flag`, no `publish_co`.
   `RcuWeak` gives wait-free reads and lockless writes, so submission and
   completion never block each other on this slot; the slot holds only a `Weak`
-  (no cycle), and clearing a request checks the weak pointer before taking it.
-  The check-then-take is not one atomic operation; a concurrent replacement can
-  only degrade the misuse diagnostic, never memory safety.
-  TODO(rcu_cell): replace it with `RcuWeak::compare_exchange` once that method
-  exists, making the clear atomic.
+  (no cycle). Clearing a completed request uses `RcuWeak::compare_exchange`
+  (rcu_cell 1.2.5), so it atomically removes only its own registration and can
+  never clear a newer wait.
 - Each `EventData` keeps a clone of `IoData`'s `Arc<IoState>`, so a completion
   can clear the active slot when it still points at the completing request.
   A second slow-path wait swaps in its own request, marks the previous one
@@ -382,7 +377,7 @@ point is M4.
   (Linux + feature only), with invalid-value handling.
 - Unit tests: submit/complete a `Nop` or `Read` on a pipe, wakeup round-trip,
   timeout round-trip, thread-safety smoke test (submit from two threads).
-- **Status:** implemented and unit-tested; pending review.
+- **Status:** implemented and unit-tested; committed as `104d17c`.
 - **Review:** unsafe/thread-safety rationale, locking, error handling.
 
 ### M2 — request state and selector core
@@ -392,16 +387,13 @@ point is M4.
 - `linux_uring/selector.rs`: sharded selector, `select`, completion dispatch,
   timer list, `sleep_until`, wakeup, `begin_request` concurrent-wait detection,
   `cancel_request`.
-- `co_io.rs` is deferred to M4: it implements the crate's active `AsIoData` and
-  therefore cannot compile while the epoll bridge is still selected.
+- `co_io.rs` landed with the M4 switch (it implements the crate's active
+  `AsIoData`, which was not available while the epoll bridge was selected).
 - **Review:** `select` ordering, completion lifetime, timer integration.
-- **Status:** implemented and unit-tested; pending review.
-- Compile state: `linux_uring` is already selected as `sys`, but its `mod.rs`
-  still re-exports the `epoll_bridge`. The new 
```

**File**: `src/io/README.txt` (modified, +7/-1)
```diff
@@ -1,3 +1,9 @@
 I/O event loop implementations
 
-currently support Linux, MacOs and Windows
+Linux:
+  - epoll: readiness based (sys/unix, selected without the io_uring feature)
+  - io_uring: completion based (sys/linux_uring, selected with the io_uring
+    feature; enabled by default on the feat/io-uring development branch)
+
+macOS/BSD: kqueue (sys/unix)
+Windows: IOCP (sys/windows)
```

**File**: `src/io/sys/linux_uring/cancel.rs` (added, +57/-0)
```diff
@@ -0,0 +1,57 @@
+use std::io;
+use std::sync::Arc;
+
+use super::event::{EventData, CANCEL_USER};
+use crate::cancel::CancelIo;
+use crate::scheduler::get_scheduler;
+use crate::sync::AtomicOption;
+
+// Keeps the pending `EventData` alive via `Arc`; the cancellation completion
+// resumes the coroutine only after the kernel has stopped touching its buffers.
+pub struct CancelIoData {
+    ev_data: Arc<EventData>,
+}
+
+impl CancelIoData {
+    pub fn new(ev_data: &Arc<EventData>) -> Self {
+        CancelIoData {
+            ev_data: ev_data.clone(),
+        }
+    }
+
+    pub fn cancel(&self) -> io::Result<()> {
+        // Claim the reason before submitting. If the request is not submitted
+        // yet, `Selector::cancel_request` is a no-op and the adapter finishes
+        // the cancellation after its submission (`Selector::submit`). The
+        // fence pairs with `submit`'s set_submitted + fence + reason check.
+        self.ev_data.mark_cancel_reason(CANCEL_USER);
+        std::sync::atomic::fence(std::sync::atomic::Ordering::SeqCst);
+        get_scheduler().get_selector().cancel_request(&self.ev_data)
+    }
+}
+
+pub struct CancelIoImpl(AtomicOption<CancelIoData>);
+
+impl CancelIo for CancelIoImpl {
+    type Data = CancelIoData;
+
+    fn new() -> Self {
+        CancelIoImpl(AtomicOption::none())
+    }
+
+    fn set(&self, data: CancelIoData) {
+        self.0.store(data);
+    }
+
+    fn clear(&self) {
+        self.0.take();
+    }
+
+    fn cancel(&self) -> bool {
+        // A successful `AsyncCancel` submission means the request's own
+        // completion will resume the coroutine, so the cancel is handled. On
+        // submission failure the coroutine stays parked until its natural
+        // completion; the cancel bit still makes `yield_back` raise Cancel.
+        self.0.take().is_some_and(|d| d.cancel().is_ok())
+    }
+}
```

---

### Incident Patch 3: `4f9ecb51` (2026-11-17)
**Commit Message**: test: allow the io_uring stress test without io_timeout

The starvation scenario needs set_read_timeout, so gate it on the feature
and keep the connection soak compiling in an io_uring-only build.

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

**File**: `tests/io_uring_stress.rs` (modified, +7/-3)
```diff
@@ -6,9 +6,7 @@
 //! and connection-soak cases need. Keep this file to one test so the scheduler
 //! is initialized once with one worker.
 
-use std::io::{ErrorKind, Read, Write};
-use std::sync::mpsc;
-use std::time::Duration;
+use std::io::{Read, Write};
 
 #[macro_use]
 extern crate may;
@@ -34,13 +32,19 @@ fn timer_starvation_and_connection_soak() {
     // Must run before any may API initializes the scheduler.
     may::config().set_workers(1);
 
+    #[cfg(feature = "io_timeout")]
     timer_starvation();
     connection_soak();
 }
 
 /// A short io timeout must fire even while the same (single) shard is parked
 /// on a much later deadline from another request.
+#[cfg(feature = "io_timeout")]
 fn timer_starvation() {
+    use std::io::ErrorKind;
+    use std::sync::mpsc;
+    use std::time::Duration;
+
     let listener = TcpListener::bind(("127.0.0.1", 0)).unwrap();
     let addr = listener.local_addr().unwrap();
 
```

#### Recent Merged Pull Requests:
- **PR #131** (2026-10-28): spsc: add Receiver::recv_timeout (@casibbald)
- **PR #130** (2026-10-28): park: keep sub-millisecond timeouts instead of waiting forever (@casibbald)
- **PR #129** (2026-10-26): may_queue: keep block allocation and queue teardown off the calling stack (@casibbald)
- **PR #127** (2026-08-03): Update the generator-rs Version (@BersisSe)
- **PR #126** (2026-10-28): Fix/spsc lost wakeup (@casibbald)
- **PR #125** (2026-07-17): Fix/wsa connrefused mapping (@casibbald)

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

## X. test: soak worker event-loop panic restart

**RULE**:
When implementing operations in `docs/io_uring_plan.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Xudong-Huang/may. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f4d1a986`: test: soak worker event-loop panic restart. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/io_uring_plan.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  connection-soak scenarios, a ring unit test covers completion-queue
  overflow, and a scheduler unit test injects event-loop panics and verifies
  the worker restart path keeps coroutine scheduling and io_uring I/O alive.
- **Status:** `benches/io_backend_compare.sh`, `latency_client` and
  `idle_client` added; `docs/io_uring_benchmark.md` records echo ping-pong
  (epoll 1.023M vs io_uring 0.906M req/s), connection churn (22.4k vs
  22.1k req/s), low-concurrency latency (parity), and idle fan-out server CPU
  (io_uring −18% at 5,000 connections). CQ-overflow and worker-restart soak
  cases remain unmeasured.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  connection-soak scenarios. CQ-overflow and worker-panic tests remain TODO.
- **Status:** `benches/io_backend_compare.sh` and
  `docs/io_uring_benchmark.md` added; loopback results recorded for echo
  ping-pong (epoll 1.023M vs io_uring 0.906M req/s) and connection churn
  (22.4k vs 22.1k req/s), same epoll client, 8 workers/100 connections.
  Idle fan-out and latency percentile workloads remain TODO.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f4d1a986` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
