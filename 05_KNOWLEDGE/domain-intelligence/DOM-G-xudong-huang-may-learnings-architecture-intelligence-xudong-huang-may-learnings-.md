# Domain G — Architecture Intelligence: Architecture Intelligence: xudong-huang-may-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xudong-huang-may-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T12:09:06.623Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xudong-huang-may-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xudong-huang-may-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T12:09:06.623Z`  
> **Learning ID**: `LEARN-EVO-xudong-huang-may-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), I (Content & Information Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xudong-huang-may-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xudong-huang-may-learnings.md`  
> **Source**: github ([https://github.com/Xudong-Huang/may](https://github.com/Xudong-Huang/may))  
> **Source Version**: `592a8cad`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T12:08:50.925Z  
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
> **Harvest Timestamp**: 2026-12-29T12:08:50.707Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Xudong-Huang/may`
- **Description**: rust stackful coroutine library
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 2452 stars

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

### Core Architecture Module: `may_queue/examples/mpmc_stress.rs`
```
//! Long-running high-contention stress test for `mpmc::Queue` and
//! `crossbeam_queue::SegQueue`.
//!
//! The example runs producers, consumers (mixing `pop` and `bulk_pop`), and
//! `len`/`is_empty` observers against one shared queue. Every value carries a
//! magic tag, producer id, sequence number, random payload, and checksum; the
//! example verifies them on every pop and, at the end of a finite run, checks
//! per-producer counts/sums and value-drop accounting.
//!
//! The default backend is `may` (`may_queue::mpmc::Queue`); pass
//! `--backend crossbeam` to stress `crossbeam_queue::SegQueue`.
//!
//! Run:
//!
//! ```sh
//! cargo run --release -p may_queue --example mpmc_stress -- --seconds 604800
//! ```
//!
//! `--seconds 0` runs until interrupted. Status lines are printed every
//! `--status-interval` seconds; stalls print a full per-worker snapshot; any
//! validation failure or panic prints a detailed report (and writes
//! `mpmc_stress_failure.log`) before exiting with status 1.

use smallvec::SmallVec;
use std::fmt::Write as FmtWrite;
use std::io::Write as IoWrite;
use std::panic;
use std::sync::atomic::{AtomicBool, AtomicU64, Ordering};
use std::sync::{Arc, Mutex};
use std::thread;
use std::time::{Duration, Instant, SystemTime, UNIX_EPOCH};

use crossbeam_utils::CachePadded;

const MAX_OBSERVERS: usize = 16;

const MAGIC: u64 = 0x4d50_4d43_5155_4555; // "MPMCQUEU"

const OP_PUSH: u64 = 0;
const OP_POP: u64 = 1;
const OP_BULK: u64 = 2;
const OP_LEN: u64 = 3;
const OP_EXIT: u64 = 4;
const OP_NONE: u64 = u64::MAX;

static PANICKED: AtomicBool = AtomicBool::new(false);
static PANIC_INFO: Mutex<Option<String>> = Mutex::new(None);

thread_local! {
    static THREAD_DROPS: std::cell::Cell<u64> = const { std::cell::Cell::new(0) };
}

#[inline]
fn take_thread_drops() -> u64 {
    THREAD_DROPS.with(|c| c.replace(0))
}

fn unix_now() -> u64 {
    SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .map(|d| d.as_secs())
        .unwrap_or(0)
}

const BULK_BATCH: usize = 64;

/// Check the queue length for backpressure once every this many pushes.
const LEN_CHECK_INTERVAL: u64 = 1000;

/// Poll iterations to spin before backing off with a sleep.
const SPIN_LIMIT: usize = 64;

/// Sleep interval once the spin budget is exhausted.
const SLEEP_BACKOFF: Duration = Duration::from_micros(50);

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
enum BackendKind {
    May,
    SegQueue,
}

impl BackendKind {
    fn name(self) -> &'static str {
        match self {
            BackendKind::May => "may",
            BackendKind::SegQueue => "crossbeam",
        }
    }
}

enum Backend<T> {
    May(may_queue::mpmc::Queue<T>),
    SegQueue(crossbeam_queue::SegQueue<T>),
}

impl<T> Backend<T> {
    fn new(kind: BackendKind) -> Self {
        match kind {
            BackendKind::May => Backend::May(may_queue::mpmc::Queue::new()),
            BackendKind::SegQueue => Backend::SegQueue(crossbeam_queue::SegQueue::new()),
        }
    }

    #[inline]
    fn push(&self, v: T) {
        match self {
            Backend::May(q) => q.push(v),
            Backend::SegQueue(q) => q.push(v),
        }
    }

    #[inline]
    fn pop(&self) -> Option<T> {
        match self {
            Backend::May(q) => q.pop(),
            Backend::SegQueue(q) => q.pop(),
        }
    }

    #[inline]
    fn bulk_pop(&self) -> SmallVec<[T; BULK_BATCH]> {
        match self {
            Backend::May(q) => q.bulk_pop(),
            Backend::SegQueue(q) => {
                let mut batch = SmallVec::new();
                if let Some(v) = q.pop() {
                    batch.push(v);
                }
                batch
            }
        }
    }

    #[inline]
    fn len(&self) -> usize {
        match self {
            Backend::May(q) => q.len(),
            Backend::SegQueue(q) => q.len(),
        }
    }

    #[inline]
    fn is_empty(&self) -> bool {
        match self {
            Backend::May(q) => q.is_empty(),
            Backend::SegQueue(q) => q.is_empty(),
        }
    }
}

fn op_name(op: u64) -> &'static str {
    match op {
        OP_PUSH => "push",
        OP_POP => "pop",
        OP_BULK => "bulk_pop",
        OP_LEN => "len/is_empty",
        OP_EXIT => "exit",
        OP_NONE => "none",
        _ => "unknown",
    }
}

struct Rng(u64);

impl Rng {
    fn new(seed: u64) -> Self {
        Rng(seed)
    }

    #[inline]
    fn next(&mut self) -> u64 {
        self.0 = self.0.wrapping_add(0x9e37_79b9_7f4a_7c15);
        let mut z = self.0;
        z = (z ^ (z >> 30)).wrapping_mul(0xbf58_476d_1ce4_e5b9);
        z = (z ^ (z >> 27)).wrapping_mul(0x94d0_49bb_1331_11eb);
        z ^ (z >> 31)
    }
}

#[inline]
fn item_checksum(producer: u32, seq: u64, a: u64, b: u64) -> u64 {
    let mut x = MAGIC ^ (producer as u64).wrapping_mul(0x9e37_79b9_7f4a_7c15);
    x ^= seq.rotate_left(17);
    x ^= a.wrapping_mul(0xbf58_476d_1ce4_e5b9);
    x ^= b.rotate_left(31);
    let mut z = x.wrapping_add(0x9e37_79b9_7f4a_7c15);
    z = (z ^ (z >> 30)).wrapping_mul(0xbf58_476d_1ce4_e5b9);
    z = (z ^ (z >> 27)).wrapping_mul(0x94d0_49bb_1331_11eb);
    z ^ (z >> 31)
}

#[derive(Debug)]
struct Item {
    magic: u64,
    producer: u32,
    seq: u64,
    a: u64,
    b: u64,
    checksum: u64,
}

impl Item {
    #[inline]
    fn new(producer: u32, seq: u64, rng: &mut Rng) -> Self {
        let a = rng.next();
        let b = rng.next();
        let checksum = item_checksum(producer, seq, a, b);
        Item {
            magic: MAGIC,
            producer,
            seq,
            a,
            b,
            checksum,
        }
    }
}

impl Drop for Item {
    fn drop(&mut self) {
        THREAD_DROPS.with(|c| c.set(c.get().wrapping_add(1)));
    }
}

#[derive(Clone, Debug)]
struct Config {
    backend: BackendKind,
    producers: usize,
    consumers: usize,
    observers: usize,
    bulk_percent: u32,
    seed: u64,
    seconds: u64,
    status_interval: u64,
    stall_seconds: u64,
    max_len: usize,
}

fn available_cpus() -> usize {
    thread::available_parallelism()
        .map(|n| n.get())
        .unwrap_or(4)
}

impl Default for Config {
    fn default() -> Self {
        let cpus = available_cpus();
        Config {
            backend: BackendKind::May,
            producers: 4.min(cpus),
            consumers: 4.min(cpus),
            observers: 0,
            bulk_percent: 0,
            seed: 0x1234_5678_9abc_def0,
            seconds: 60,
            status_interval: 2,
            stall_seconds: 10,
            max_len: 10000,
        }
    }
}

fn usage() -> &'static str {
    "Usage: mpmc_stress [options]\n\
     \n\
     Options:\n\
       --backend NAME       queue backend: may or crossbeam/segqueue (default: may)\n\
       --producers N        producer threads (default: 4, max: available_parallelism)\n\
       --consumers N        consumer threads (default: 4, max: available_parallelism)\n\
       --observers N        len/is_empty observer threads (default: 0, max 16)\n\
       --bulk-percent P     percent of consumer calls that use bulk_pop (0..=100, default 0)\n\
       --seconds S          run duration in seconds; 0 = run until interrupted (default 60)\n\
       --status-interval S  print status every S seconds (default 2)\n\
       --stall-seconds S    warn if producer/consumer progress stalls for S seconds (default 10)\n\
       --max-len N          backpressure: producers wait while queue.len() >= N; 0 = unlimited (default 10000)\n\
       --seed N             RNG seed (default 0x123456789abcdef0)\n\
       --help               show this help\n"
}

fn parse_args() -> Result<Config, String> {
    let mut cfg = Config::default();
    let mut args = std::env::args().skip(1);
    while let Some(arg) = args.next() {
        let mut next = |name: &str| -> Result<String, String> {
            args.next()
                .ok_or_else(|| format!("missing value for {name}"))
        };
        match arg.as_str() {
            "--help" | "-h" => {
                print!("{}", usage());
                std::process::exit(0);
            }
            "--backend" => {
                cfg.backend = match next("--backend")?.as_str() {
                    "may" | "may_queue" => BackendKind::May,
                    "crossbeam" | "segqueue" => BackendKind::SegQueue,
                    other => return Err(format!("invalid --backend: {other}")),
                };
            }
            "--producers" => {
                cfg.producers = next("--producers")?
                    .parse()
                    .map_err(|_| "invalid --producers".to_string())?;
            }
            "--consumers" => {
                cfg.consumers = next("--consumers")?
                    .parse()
                    .map_err(|_| "invalid --consumers".to_string())?;
            }
            "--observers" => {
                cfg.observers = next("--observers")?
                    .parse()
                    .map_err(|_| "invalid --observers".to_string())?;
            }
            "--bulk-percent" => {
                cfg.bulk_percent = next("--bulk-percent")?
                    .parse()
                    .map_err(|_| "invalid --bulk-percent".to_string())?;
            }
            "--seconds" => {
                cfg.seconds = next("--seconds")?
                    .parse()
                    .map_err(|_| "invalid --seconds".to_string())?;
            }
            "--status-interval" => {
                cfg.status_interval = next("--status-interval")?
                    .parse()
                    .map_err(|_| "invalid --status-interval".to_string())?;
            }
            "--stall-seconds" => {
                cfg.stall_seconds = next("--stall-seconds")?
                    .parse()
                    .map_err(|_| "invalid --stall-seconds".to_string())?;
            }
            "--max-len" => {
                cfg.max_len = next("--max-len")?
                    .parse()
                    .map_err(|_| "invalid --ma
```

### Core Architecture Module: `may_queue/src/atomic.rs`
```
use std::cell::UnsafeCell;
use std::fmt;
use std::ops::Deref;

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
//! The crate provides unbounded `spsc`, `mpsc`, `spmc`, and `mpmc` queues,
//! split `Sender`/`Receiver` handles for `spsc`/`mpsc`/`spmc`, a shared
//! multi-producer/multi-consumer [`mpmc::Queue`], and supporting primitives
//! such as [`atomic_option`] and [`mpsc_list_v1`].

#![cfg_attr(all(nightly, test), feature(test))]
#![deny(missing_docs)]

mod atomic;

/// A lock-free atomic `Option<T>` slot.
pub mod atomic_option;
/// An unbounded multi-producer, multi-consumer queue.
pub mod mpmc;
/// An unbounded multi-producer, single-consumer queue and channel.
pub mod mpsc;
/// A linked-list multi-producer, single-consumer queue with removable entries.
pub mod mpsc_list_v1;
/// An unbounded single-producer, multi-consumer queue, channel, and local run
/// queue handles.
pub mod spmc;
/// An unbounded single-producer, single-consumer queue and channel.
pub mod spsc;

/// Number of `spin_loop` iterations used to pause small `bulk_pop` batches.
///
/// A tight bulk consumer can otherwise keep the queue at a few slots and
/// bounce the current slot cache line with the producer on every item; a
/// brief pause lets producers fill the line/block first.
#[cfg(feature = "adaptive_bulk_delay")]
pub(crate) const SMALL_BATCH_SPINS: usize = 64;

/// Number of small `bulk_pop` batches that reuse a detected concurrent-producer
/// pause before `progressed()` is polled again.
#[cfg(feature = "adaptive_bulk_delay")]
pub(crate) const SMALL_BATCH_DELAY_REARM: usize = 16;

/// Apply the small-batch `bulk_pop` pause to `delay` (a per-queue hint) when
/// `len < limit`.
///
/// `delay > 0` means a concurrent producer was recently observed advancing
/// while a small batch was claimed; the pause is then reused for the next
/// `SMALL_BATCH_DELAY_REARM` small batches without polling. Once it reaches 0,
/// `progressed()` decides whether the producer is advancing now and re-arms
/// the hint. Sparse/latency-sensitive consumers whose producer is not moving
/// leave the hint at 0 and skip the 64-spin pause.
#[cfg(feature = "adaptive_bulk_delay")]
#[inline]
pub(crate) fn delay_small_bulk_batch(
    len: usize,
    limit: usize,
    delay: &atomic::AtomicUsize,
    progressed: impl FnOnce() -> bool,
) {
    use std::sync::atomic::Ordering;

    if len >= limit {
        return;
    }
    let remaining = delay.load(Ordering::Relaxed);
    if remaining != 0 {
        delay.store(remaining - 1, Ordering::Relaxed);
    } else if progressed() {
        delay.store(SMALL_BATCH_DELAY_REARM - 1, Ordering::Relaxed);
    } else {
        return;
    }
    for _ in 0..SMALL_BATCH_SPINS {
        std::hint::spin_loop();
    }
}

/// No-op version of [`delay_small_bulk_batch`] when `adaptive_bulk_delay` is
/// disabled: small `bulk_pop` batches are neither paused nor checked for
/// producer progress.
#[cfg(not(feature = "adaptive_bulk_delay"))]
#[inline(always)]
pub(crate) fn delay_small_bulk_batch(
    _len: usize,
    _limit: usize,
    _delay: &atomic::AtomicUsize,
    _progressed: impl FnOnce() -> bool,
) {
}

/// Extra `spin_loop` iterations after a failed producer tail CAS.
const CONTENDED_PUSH_SPINS: usize = 16;

/// Back off after a producer push has already failed one tail CAS.
///
/// The first failure uses plain `Backoff::spin`, so an isolated collision pays
/// only the original backoff cost. If the retry also fails, `Backoff::spin`
/// caps at 64 iterations and is fresh on every push, so under many-producer
/// contention retries keep colliding on the shared tail word. Add a fixed
/// pause and yield so the producer that won the CAS can make progress, and so
/// contending producers stay fair.
#[inline]
pub(crate) fn contended_push_backoff(backoff: &crossbeam_utils::Backoff) {
    backoff.spin();
    for _ in 0..CONTENDED_PUSH_SPINS {
        std::hint::spin_loop();
    }
    std::thread::yield_now();
}

#[cfg(all(nightly, test))]
mod test_queue {
    pub trait ScBlockPop<T> {
        fn block_pop(&self) -> T;
    }
}

```

### Core Architecture Module: `may_queue/src/mpmc.rs`
```
//! An unbounded multi-producer, multi-consumer queue.
//!
//! The queue uses a hybrid algorithm: the head is a ring index plus a block
//! hint (only the scalar index is CASed, so a recycled block address cannot
//! let the head overtake the tail), while the tail packs a block pointer, slot
//! id, and switch bit into one atomic word. The tail's packed-pointer ABA is
//! benign on hardware because a matching stale tail CAS still claims the
//! current tail position's next push slot; strict provenance tools such as
//! Miri may report the recycled pointer. `len`/`is_empty` use separate
//! block-start atomics and never dereference a block loaded from the packed
//! tail or the head block hint.
//!
//! Slots carry a ready flag: a producer claims a slot by advancing the tail
//! and then publishes the value, so a consumer that has claimed the matching
//! head position may need to wait until that value is written. Blocks are
//! reference-counted by their unread slot count, and the consumer that reads
//! the last slot of a block frees it.
//!
//! The shared [`Queue`] is `Send` and `Sync` for `T: Send`, so producers and
//! consumers can share it directly (like `crossbeam_queue::SegQueue`); there
//! are no split handles.

//! The tail and head layouts are as follows.
//!
//! The tail is a single atomic word packing the block address in the upper
//! bits, the slot id in the low `BLOCK_SHIFT` bits, and a
//! switch lock in the bit just above the slot id (`BlockNode` is 128-byte
//! aligned so that bit is free on every target). The tail switch is held while
//! the last-slot producer moves the tail to the next block. A recycled block
//! address can make a stalled producer's tail CAS match a reused address plus
//! the same slot id, but that CAS still claims the current tail position's
//! next push slot, so it is benign on hardware; strict Rust provenance (Miri)
//! flags the pointer dance after block reuse.
//!
//! The head is a ring index (kept in `0..HEAD_HAS_NEXT`) plus a block hint.
//! Only the scalar index is CASed, so a recycled block address cannot make a
//! stalled consumer's CAS match a newer block and let the head overtake the
//! tail (which could move the head across a block boundary before that block's
//! `next` pointer is installed). The index wraps at `HEAD_HAS_NEXT` (~2^62
//! pushes on 64-bit, ~2^30 on 32-bit), the same theoretical stalled-thread ABA
//! window as the other ring-index backends. The head word also carries a has-next flag, set
//! when the head block is known to be fully claimed by producers. The head
//! switch is held while the last-slot consumer moves the head to the next
//! block.
//!
//! `len`/`is_empty` use separate block-start atomics and never dereference a
//! block pointer loaded from the packed tail or the head block hint.

/// Number of slots in each block.
const BLOCK_SIZE: usize = 1 << BLOCK_SHIFT;
/// Mask for the slot offset within a block.
const BLOCK_MASK: usize = BLOCK_SIZE - 1;
/// Log2 of [`BLOCK_SIZE`].
const BLOCK_SHIFT: usize = 6;
use crossbeam_utils::{Backoff, CachePadded};
use smallvec::SmallVec;

use crate::atomic::{AtomicPtr, AtomicUsize};

use std::cell::UnsafeCell;
use std::marker::PhantomData;
use std::mem::MaybeUninit;
use std::panic::RefUnwindSafe;
use std::ptr;
use std::sync::atomic::Ordering;

/// Bit just above the slot id in the packed tail, used as the block-switch
/// lock while the last-slot producer installs the next block.
const SWITCH: usize = 1usize << BLOCK_SHIFT;
/// Top bit of the head index word, held while the last-slot consumer moves the
/// head to the next block.
const HEAD_SWITCH: usize = 1usize << (usize::BITS - 1);
/// Bit below `HEAD_SWITCH`, set when the current head block is known to be
/// fully claimed by producers (the tail is in a later block). It travels in
/// the head index word so it is CASed together with the head position.
const HEAD_HAS_NEXT: usize = 1usize << (usize::BITS - 2);
/// Mask for the ring index stored in the low bits of the head word.
const HEAD_INDEX_MASK: usize = HEAD_HAS_NEXT - 1;

// `BlockNode` must be aligned enough for the low slot-id bits and the switch
// bit of a packed tail block pointer to be free, and the switch bit must not
// overlap the slot id.
const _: () = assert!(BLOCK_SIZE <= std::mem::align_of::<BlockNode<()>>());
const _: () = assert!(SWITCH > BLOCK_MASK);
const _: () = assert!(SWITCH < std::mem::align_of::<BlockNode<()>>());
// The head ring size must be a multiple of `BLOCK_SIZE` so a head wrap lands
// on a block boundary and reuses the normal block-switch handoff.
const _: () = assert!(HEAD_HAS_NEXT >= BLOCK_SIZE);

/// A slot in a block.
struct Slot<T> {
    /// The value.
    value: UnsafeCell<MaybeUninit<T>>,
    ready: AtomicUsize,
}

impl<T> RefUnwindSafe for Slot<T> {}

/// a block node contains a bunch of items stored in a array
/// this could make the malloc/free not that frequent, also
/// the array could speed up list operations
#[repr(align(128))]
struct BlockNode<T> {
    data: [Slot<T>; BLOCK_SIZE],
    /// Number of slots in this block that have not been read yet.
    used: AtomicUsize,
    next: AtomicPtr<BlockNode<T>>,
    /// Global index of slot 0 in this block, immutable after creation.
    start: usize,
    /// Preallocated block after `next`, installed by the last-slot producer
    /// without touching the next block from the slot-0 producer. Any leftover
    /// block is freed with this block.
    spare: AtomicPtr<BlockNode<T>>,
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
    fn new(start: usize) -> *mut BlockNode<T> {
        unsafe {
            let layout = std::alloc::Layout::new::<BlockNode<T>>();
            let ptr = std::alloc::alloc_zeroed(layout).cast::<BlockNode<T>>();
            if ptr.is_null() {
                std::alloc::handle_alloc_error(layout);
            }
            ptr::addr_of_mut!((*ptr).used).write(AtomicUsize::new(BLOCK_SIZE));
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
    fn get(&self, id: usize) -> T {
        debug_assert!(id < BLOCK_SIZE);
        let data = unsafe { self.data.get_unchecked(id) };
        if data.ready.load(Ordering::Acquire) == 0 {
            let backoff = Backoff::new();
            while data.ready.load(Ordering::Acquire) == 0 {
                backoff.snooze();
            }
        }
        unsafe { data.value.get().read().assume_init() }
    }

    /// make a range of slots read; returns `true` when this call read the
    /// last unread slot of the block, so the caller can free it
    #[inline]
    fn mark_slots_read(&self, size: usize) -> bool {
        // AcqRel so the thread that frees the block sees all the reads from
        // the other threads.
        let old = self.used.fetch_sub(size, Ordering::AcqRel);
        old == size
    }

    /// Return the next block. `push` installs `next` before a block can be
    /// filled or consumed, so the pointer is always non-null.
    #[inline]
    fn next_block(&self) -> *mut BlockNode<T> {
        let next = self.next.load(Ordering::Acquire);
        debug_assert!(!next.is_null());
        next
    }

    #[inline]
    fn copy_to_bulk(&self, start: usize, len: usize) -> SmallVec<[T; BLOCK_SIZE]> {
        let start = start & BLOCK_MASK;
        let mut out = SmallVec::<[T; BLOCK_SIZE]>::with_capacity(len);
        unsafe {
            // Fill in reverse order to preserve FIFO order while reading the
            // most recently claimed slots first (measured faster than forward
            // reads on the bulk benchmarks).
            let base = out.as_mut_ptr();
            for offset in (0..len).rev() {
                base.add(offset).write(self.get(start + offset));
            }
            out.set_len(len);
        }
        out
    }
}

#[inline]
fn unpack<T>(ptr: *mut BlockNode<T>) -> (*mut BlockNode<T>, usize) {
    let index = ptr.addr() & BLOCK_MASK;
    (ptr.map_addr(|a| a & !(BLOCK_MASK | SWITCH)), index)
}

#[inline]
fn pack<T>(ptr: *const BlockNode<T>, index: usize) -> *mut BlockNode<T> {
    ptr.cast_mut().map_addr(|a| a | index)
}

/// Consumer position. `index` is a ring counter in `0..HEAD_HAS_NEXT` with
/// `HEAD_SWITCH` set while a consumer moves to the next block and
/// `HEAD_HAS_NEXT` set when the head block is fully claimed by producers;
/// `block` is a hint pointing to the block containing `index`, updated under
/// the switch bit; `start` tracks the global start index of the head block so
/// `len`/`is_empty` can compute the pop index without dereferencing a block.
#[derive(Debug)]
struct Head<T>
```

### Core Architecture Module: `may_queue/src/mpsc/legacy.rs`
```
//! Original packed-pointer mpsc backend, used by default.
//!
//! The tail is a single atomic word packing the block address in the upper
//! bits, the slot id in the low [`BLOCK_SHIFT`](super::BLOCK_SHIFT) bits, and
//! a switch lock in the bit just above the slot id (`BlockNode` is
//! 128-byte aligned so that bit is free on every target). The switch lock is
//! held while the last-slot producer moves the tail to the next block.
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

use super::{BLOCK_MASK, BLOCK_SHIFT, BLOCK_SIZE, READY_SPINS};

/// Bit just above the slot id in the packed tail, used as the block-switch
/// lock while the last-slot producer installs the next block.
const TAIL_SWITCH: usize = 1usize << BLOCK_SHIFT;

// `BlockNode` must be aligned enough for the low slot-id bits and the switch
// bit of a block pointer to be free, and the switch bit must not overlap the
// slot id.
const _: () = assert!(BLOCK_SIZE <= std::mem::align_of::<BlockNode<()>>());
const _: () = assert!(TAIL_SWITCH > BLOCK_MASK);
const _: () = assert!(TAIL_SWITCH < std::mem::align_of::<BlockNode<()>>());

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
#[repr(align(128))]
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
    fn new(start: usize) -> *mut BlockNode<T> {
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
    fn is_ready(&self, id: usize) -> bool {
        debug_assert!(id < BLOCK_SIZE);
        let data = unsafe { self.data.get_unchecked(id) };
        data.ready.load(Ordering::Acquire) != 0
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
        if data.ready.load(Ordering::Acquire) == 0 {
            let backoff = Backoff::new();
            while data.ready.load(Ordering::Acquire) == 0 {
                backoff.snooze();
            }
        }
        unsafe { data.value.get().read().assume_init() }
    }

    /// Read the indexed value from a slot already observed ready.
    ///
    /// # Safety
    ///
    /// Caller must have observed the slot ready with Acquire ordering.
    #[inline]
    unsafe fn get_ready(&self, id: usize) -> T {
        debug_assert!(id < BLOCK_SIZE);
        let data = unsafe { self.data.get_unchecked(id) };
        debug_assert!(data.ready.load(Ordering::Acquire) != 0);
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

    /// Return the next block. `push` installs `next` before a block can be
    /// filled or consumed, so the pointer is always non-null.
    #[inline]
    fn next_block(&self) -> *mut BlockNode<T> {
        let next = self.next.load(Ordering::Acquire);
        debug_assert!(!next.is_null());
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
    (ptr.map_addr(|a| a & !(BLOCK_MASK | TAIL_SWITCH)), index)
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
    ///
    /// The consumer loads this with `Acquire` (not `unsync_load`): the first
    /// producer stores the initial block here during lazy initialization.
    block: AtomicPtr<BlockNode<T>>,

    /// Adaptive small-batch `bulk_pop` delay hint: `0` when idle, `> 0` while
    /// reusing a recent observation of a concurrently advancing producer.
    delay: AtomicUsize,
}

impl<T> Head<T> {
    const fn new(block: *mut BlockNode<T>) -> Self {
        Head {
            index: AtomicUsize::new(0),
            block: AtomicPtr::new(block),
            delay: AtomicUsize::new(0),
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
/// This is the default backend (selected when the `ring` feature is
/// disabled); it uses the original packed-pointer tail algorithm on all
/// targets. See the [`mpsc`](super) module documentation for the accepted
/// provenance/ABA caveats.
#[derive(Debug)]
pub struct Queue<T> {
    // -----------------------------------------
    // use for push
    tail: CachePadded<Tail<T>>,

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
    pub const fn new() -> Self {
        Queue {
            head: Head::new(ptr::null_mut()),
            tail: CachePadded::new(Tail {
                ptr: AtomicPtr::new(ptr::null_mut()),
                block_start: AtomicUsize::new(0),
            }),
            _marker: PhantomData,
        }
    }

    /// Install the block after `next_block` if it is not there yet.
    fn ensure_next_next(next_block: *mut BlockNode<T>) {
        let nex
```

### Core Architecture Module: `may_queue/src/mpsc/mod.rs`
```
//! An unbounded multi-producer, single-consumer queue and channel.
//!
//! Two backends are available, selected by the `ring` feature:
//!
//! * By default, all targets use the original packed-pointer tail algorithm
//!   (`legacy`), the fastest measured implementation. The tail packs a block
//!   pointer, slot id, and switch bit into one atomic word; a stalled producer
//!   can observe pointer ABA if a freed block address is reused at the same
//!   slot id. Hardware behaves correctly because the packed word encodes the
//!   full position, while strict-provenance tools such as Miri may report the
//!   recycled pointer. `len`/`is_empty`/`peek` use a separate block-start
//!   atomic and never dereference a block loaded from the packed tail.
//! * With the `ring` feature, the ring-index plus block-hint algorithm
//!   (`ring`) is used instead. It only needs `usize` atomics and avoids pointer
//!   packing. Its index wraps every ~2^31 pushes on 32-bit; a thread stalled
//!   across a full cycle could revisit a block pointer, the same theoretical
//!   ABA window crossbeam accepts on its `usize` fallback.

#[cfg(not(feature = "ring"))]
mod legacy;
#[cfg(feature = "ring")]
mod ring;

#[cfg(not(feature = "ring"))]
pub use legacy::Queue;
#[cfg(feature = "ring")]
pub use ring::Queue;

use smallvec::SmallVec;

use std::cell::Cell;
use std::fmt;
use std::sync::Arc;

/// Number of slots in each block.
const BLOCK_SIZE: usize = 1 << BLOCK_SHIFT;
/// Mask for the slot offset within a block.
const BLOCK_MASK: usize = BLOCK_SIZE - 1;
/// Log2 of [`BLOCK_SIZE`].
const BLOCK_SHIFT: usize = 6;
/// Number of `spin_loop` iterations `pop`/`bulk_pop` wait for a just-claimed
/// slot to become ready before consulting the tail index.
///
/// The producer claims a slot with the tail CAS and marks it ready a few
/// instructions later. Reading the tail to decide empty/claimed while the
/// consumer is chasing the producer touches the producer's hot tail cache
/// line, forcing a cross-core transfer on every push; a short ready spin
/// resolves the common case without touching the tail.
const READY_SPINS: usize = 4;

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
```

### Core Architecture Module: `may_queue/src/mpsc/ring.rs`
```
//! Index + block-hint mpsc backend, used with the `ring` feature.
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

use super::{BLOCK_MASK, BLOCK_SIZE, READY_SPINS};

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
    fn is_ready(&self, id: usize) -> bool {
        debug_assert!(id < BLOCK_SIZE);
        let data = unsafe { self.data.get_unchecked(id) };
        data.ready.load(Ordering::Acquire) != 0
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
        if data.ready.load(Ordering::Acquire) == 0 {
            let backoff = Backoff::new();
            while data.ready.load(Ordering::Acquire) == 0 {
                backoff.snooze();
            }
        }
        unsafe { data.value.get().read().assume_init() }
    }

    /// Read the indexed value from a slot already observed ready.
    ///
    /// # Safety
    ///
    /// Caller must have observed the slot ready with Acquire ordering.
    #[inline]
    unsafe fn get_ready(&self, id: usize) -> T {
        debug_assert!(id < BLOCK_SIZE);
        let data = unsafe { self.data.get_unchecked(id) };
        debug_assert!(data.ready.load(Ordering::Acquire) != 0);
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
    ///
    /// The consumer loads this with `Acquire` (not `unsync_load`): the first
    /// producer stores the initial block here during lazy initialization.
    block: AtomicPtr<BlockNode<T>>,

    /// Adaptive small-batch `bulk_pop` delay hint: `0` when idle, `> 0` while
    /// reusing a recent observation of a concurrently advancing producer.
    delay: AtomicUsize,
}

impl<T> Head<T> {
    const fn new(block: *mut BlockNode<T>) -> Self {
        Head {
            index: AtomicUsize::new(0),
            block: AtomicPtr::new(block),
            delay: AtomicUsize::new(0),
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
/// This is the `ring` feature backend; it uses the ring-index plus block-hint
/// algorithm on all targets. See the [`mpsc`](super) module documentation for
/// the theoretical index-wrap ABA caveat.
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
    pub const fn new() -> Self {
        Queue {
            head: Head::new(ptr::null_mut()),
            tail: Tail {
                index: CachePadded::new(AtomicUsize::new(0)),
                block: CachePadded::new(AtomicPtr::new(ptr::null_mut())),
            },
            _marker: PhantomData,
        }
    }

    /// Install the block after `next_block` if it is not there yet.
    fn ensure_next_next(next_block: *mut BlockNode<T>) {
        let next = unsafe { &*next_block };
        if next.next.load(Ordering::Acquire).is_null() {
            let new_block = BlockNode::new();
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
        let mut failed_once = false;
        let mut tail_index = self.tail.index.load(Ordering::Acquire);
        let mut cached_block_start = usize::MAX;
        let mut block_ptr = ptr::null_mut();

        loop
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

### Incident Patch 1: `f8fc6c09` (2026-12-29)
**Commit Message**: fix(queue): fix lazy head-block init data race found by Miri

- load consumer head.block atomically with Acquire in mpsc legacy/ring pop, bulk_pop, and peek, and spsc peek; the first producer publishes the initial block during lazy init
- clean up all-features clippy warnings and stale backend docs
- record full Miri verification and fresh Linux benchmark results in docs/queue_handoff.md and may_queue/CHANGES.md

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

**File**: `docs/queue_handoff.md` (modified, +118/-28)
```diff
@@ -9,8 +9,11 @@ Latest queue benchmark/example commit: `816312d` (`spsc` bench `Backoff`
 reset and `mpmc_stress` consumer backoff fix)
 Latest queue test commit: `ededa62`
 Latest queue docs/changelog commit: `16a6c09`
-Working tree (uncommitted): none; handoff updates since `d038ab0` are in
-`816312d` and `98ebb85`.
+Working tree (uncommitted): full-Miri data-race fix for lazy head-block
+initialization in `mpsc` (`legacy`/`ring`) and `spsc::Queue::peek`, clippy
+cleanups (`spmc/ring.rs`, `mpmc_stress.rs`), backend doc wording,
+`may_queue/CHANGES.md` `[Unreleased]` Fixed entry, and this handoff update;
+other source matches `98ebb85`.
 
 ## 2026-12-25 master state
 
@@ -872,12 +875,13 @@ legacy against origin/crossbeam before citing these ring rows. `mpsc`
    changes.
 2. **mpsc perf**: master now defaults to `legacy` (original packed-pointer tail
    + `block_start` + `ensure_next_next` + `READY_SPINS`), so the earlier ring
-   backend gap vs origin no longer applies directly. Run fresh alternating
-   rounds of `legacy` vs crossbeam controls on Linux and Windows (especially
-   Windows 1p1c) and record the numbers. The `ring` backend stays behind the
-   `ring` feature; its measured rows remain in "mpsc performance". Keep `mpsc`
-   `BLOCK_SHIFT` at 6. Working tree also carries the small-batch
-   `bulk_pop` adaptive delay for both mpsc backends (see below).
+   backend gap vs origin no longer applies directly. Fresh Linux alternating
+   rounds of `legacy` vs crossbeam controls were recorded in the 2026-12-28
+   section below; Windows rounds (especially 1p1c) are still pending. The
+   `ring` backend stays behind the `ring` feature; its measured rows remain in
+   "mpsc performance". Keep `mpsc` `BLOCK_SHIFT` at 6. The small-batch
+   `bulk_pop` adaptive delay for both mpsc backends is committed
+   (`668277f`/`9f49cd1`/`d038ab0`, feature-gated in `98ebb85`).
 3. **spmc**: master now defaults to `legacy`, recovering the original public
    `pop` `1p2c` performance (see the 2026-12-21 spmc update table: Windows
    23.75 ms vs crossbeam 56.91 ms; WSL2 25.6-26.3 ms vs crossbeam 46.3-47.8
@@ -887,8 +891,9 @@ legacy against origin/crossbeam before citing these ring rows. `mpsc`
    2026-12-25/26 `has_next` and small-batch `bulk_pop` delay optimizations are
    implemented in both backends (committed in `34014b3`/`47df108`/`7856d63`,
    see the sections below) and give a large `pop`/streaming-bulk win when the
-   producer is ahead. Fresh multi-round benchmarks of legacy on master
-   (Linux + Windows) are still worth recording.
+   producer is ahead. Fresh Linux alternating rounds of legacy on master are
+   recorded in the 2026-12-28 section below; Windows rounds are still worth
+   recording.
 4. **32-bit soundness**: the `ring` backends mask indices into the
    `0..SWITCH` ring, so indices repeat every ~2^31 pushes (`mpsc` ring) or
    ~2^30 pushes (`spmc` ring and `mpmc`) on 32-bit; a thread stalled across a
@@ -904,22 +909,33 @@ legacy against origin/crossbeam before citing these ring rows. `mpsc`
    `portable-atomic`; see rejected approaches.
 5. **Full Miri**: the boxed `AtomicOption` fallback stores the boxed value
    behind an `AtomicPtr`, preserving pointer provenance, so the pre-existing
-   `atomic_option::tests::boxed_concurrent_hand_off` Miri failure is fixed;
-   `cargo +nightly miri test -p may_queue --lib` and
-   `cargo +nightly miri test -p may_queue --test block_alloc_stack` pass
-   (re-verify after `527ae5e`/`3216652`/`7d67f9b`). Ring wrap tests require
-   `--features ring` and live at `mpsc::ring::tests::index_wrap` /
-   `spmc::ring::tests::index_wrap` (verified on this checkout). The default
-   legacy packed-pointer backends carry the accepted provenance/ABA caveat
-   documented in their module docs.
-6. **`mpsc_list_v1.rs`** remains untouched and was not reviewed for
-   ABA/reclamation issues in this pass; `mpsc_list.rs` was removed.
-7. **Minor docs**: `mpsc::Queue::len` now documents approximate semantics
-   (resolved). Some backend struct docs still say "On 64-bit targets this
-   uses..." in `mpsc/legacy.rs` and `spmc/legacy.rs` and "On non-64-bit
-   targets..." in the `ring` files even though backend selection is now the
-   `ring` feature on all targets; root `docs/` is excluded from published
-   crate package.
+   `atomic_option::tests::boxed_concurrent_hand_off` Miri failure is fixed.
+   Re-verified 2026-12-28: full Miri found a data race in `mpsc` (legacy and
+   ring) and `spsc::Queue::peek` between the consumer's `head.block`
+   `unsync_load` and the first producer's lazy-init `head.block` `Release`
+   store; the consumer now uses an atomic `Acquire` load (fixed in the
+   working tree, see the 2026-12-28 section below). After the fix,
+   `cargo +nightly miri test -p may_queue --lib` (86 passed),
+   `cargo +nightly miri test -p may_queue --test block_alloc_stack` (4 passed),
+   the ring wrap tests (`mpsc::ring::tests::index_wrap`,
+   `mpsc::ring::t
```

**File**: `may_queue/CHANGES.md` (modified, +1/-0)
```diff
@@ -24,6 +24,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 
 ### Fixed
 
+- Fix a data race found by Miri in `mpsc` (`legacy` and `ring` backends) and `spsc::Queue::peek`: the consumer read the head block pointer with `unsync_load` while the first producer published the initial block into it; the consumer now uses an atomic `Acquire` load of the head block
 - Reset the `Backoff` after each successful pop in the `spsc` `multi_1p1c_test` benchmark so empty-poll bursts do not leave it calling `yield_now()` on every miss (matching the fresh backoff per pop used by the other queue benchmarks)
 - Fix the `mpmc_stress` example's consumer empty-poll backoff: advance `empty_streak` on every empty poll so the spin-then-sleep ladder actually sleeps after `SPIN_LIMIT` spins, and use a separate streak for the 4-empty shutdown check after producers finish
 
```

**File**: `may_queue/examples/mpmc_stress.rs` (modified, +1/-1)
```diff
@@ -498,7 +498,7 @@ fn producer_worker(shared: Arc<Shared>, idx: usize, producer: usize, seed: u64)
 
         // Backpressure: check the length only every LEN_CHECK_INTERVAL pushes
         // and wait for consumers to drain when the queue is at/over the cap.
-        if shared.max_len != 0 && seq % LEN_CHECK_INTERVAL == 0 {
+        if shared.max_len != 0 && seq.is_multiple_of(LEN_CHECK_INTERVAL) {
             let mut wait_streak = 0usize;
             while queue.len() >= shared.max_len {
                 if shared.stopping() || shared.stop_producers.load(Ordering::Relaxed) {
```

**File**: `may_queue/src/mpsc/legacy.rs` (modified, +9/-5)
```diff
@@ -205,6 +205,9 @@ struct Head<T> {
     index: AtomicUsize,
 
     /// Block containing the next pop index.
+    ///
+    /// The consumer loads this with `Acquire` (not `unsync_load`): the first
+    /// producer stores the initial block here during lazy initialization.
     block: AtomicPtr<BlockNode<T>>,
 
     /// Adaptive small-batch `bulk_pop` delay hint: `0` when idle, `> 0` while
@@ -235,8 +238,9 @@ struct Tail<T> {
 
 /// An unbounded multi-producer, single-consumer queue.
 ///
-/// On 64-bit targets this uses the original packed-pointer tail algorithm;
-/// see the [`mpsc`](super) module documentation for the accepted
+/// This is the default backend (selected when the `ring` feature is
+/// disabled); it uses the original packed-pointer tail algorithm on all
+/// targets. See the [`mpsc`](super) module documentation for the accepted
 /// provenance/ABA caveats.
 #[derive(Debug)]
 pub struct Queue<T> {
@@ -415,7 +419,7 @@ impl<T> Queue<T> {
     /// includes `pop` and `bulk_pop`). The head position is updated with
     /// unsynchronized loads and stores.
     pub unsafe fn pop(&self) -> Option<T> {
-        let mut head_ptr = unsafe { self.head.block.unsync_load() };
+        let mut head_ptr = self.head.block.load(Ordering::Acquire);
         if head_ptr.is_null() {
             std::hint::cold_path();
             loop {
@@ -566,7 +570,7 @@ impl<T> Queue<T> {
 
     unsafe fn bulk_pop_inner<const DELAY: bool>(&self) -> SmallVec<[T; BLOCK_SIZE]> {
         let pop_index = unsafe { self.head.index.unsync_load() };
-        let mut head_ptr = unsafe { self.head.block.unsync_load() };
+        let mut head_ptr = self.head.block.load(Ordering::Acquire);
         if head_ptr.is_null() {
             std::hint::cold_path();
             loop {
@@ -655,7 +659,7 @@ impl<T> Queue<T> {
     /// while the returned reference is held.
     #[inline]
     pub unsafe fn peek(&self) -> Option<&T> {
-        let mut head_ptr = unsafe { self.head.block.unsync_load() };
+        let mut head_ptr = self.head.block.load(Ordering::Acquire);
         if head_ptr.is_null() {
             std::hint::cold_path();
             loop {
```

**File**: `may_queue/src/mpsc/ring.rs` (modified, +9/-6)
```diff
@@ -182,6 +182,9 @@ struct Head<T> {
     index: AtomicUsize,
 
     /// Block containing the next pop index.
+    ///
+    /// The consumer loads this with `Acquire` (not `unsync_load`): the first
+    /// producer stores the initial block here during lazy initialization.
     block: AtomicPtr<BlockNode<T>>,
 
     /// Adaptive small-batch `bulk_pop` delay hint: `0` when idle, `> 0` while
@@ -216,9 +219,9 @@ struct Tail<T> {
 
 /// An unbounded multi-producer, single-consumer queue.
 ///
-/// On non-64-bit targets this uses the ring-index plus block-hint algorithm;
-/// see the [`mpsc`](super) module documentation for the theoretical
-/// index-wrap ABA caveat.
+/// This is the `ring` feature backend; it uses the ring-index plus block-hint
+/// algorithm on all targets. See the [`mpsc`](super) module documentation for
+/// the theoretical index-wrap ABA caveat.
 #[derive(Debug)]
 pub struct Queue<T> {
     // -----------------------------------------
@@ -383,7 +386,7 @@ impl<T> Queue<T> {
     /// includes `pop` and `bulk_pop`). The head position is updated with
     /// unsynchronized loads and stores.
     pub unsafe fn pop(&self) -> Option<T> {
-        let mut head_ptr = unsafe { self.head.block.unsync_load() };
+        let mut head_ptr = self.head.block.load(Ordering::Acquire);
         let pop_index = unsafe { self.head.index.unsync_load() };
         if head_ptr.is_null() {
             std::hint::cold_path();
@@ -536,7 +539,7 @@ impl<T> Queue<T> {
 
     unsafe fn bulk_pop_inner<const DELAY: bool>(&self) -> SmallVec<[T; BLOCK_SIZE]> {
         let pop_index = unsafe { self.head.index.unsync_load() };
-        let mut head_ptr = unsafe { self.head.block.unsync_load() };
+        let mut head_ptr = self.head.block.load(Ordering::Acquire);
         if head_ptr.is_null() {
             std::hint::cold_path();
             loop {
@@ -631,7 +634,7 @@ impl<T> Queue<T> {
     #[inline]
     pub unsafe fn peek(&self) -> Option<&T> {
         let pop_index = unsafe { self.head.index.unsync_load() };
-        let mut head_ptr = unsafe { self.head.block.unsync_load() };
+        let mut head_ptr = self.head.block.load(Ordering::Acquire);
         if head_ptr.is_null() {
             std::hint::cold_path();
             loop {
```

**File**: `may_queue/src/spmc/legacy.rs` (modified, +4/-3)
```diff
@@ -210,9 +210,10 @@ struct Tail<T> {
 
 /// spmc unbounded queue
 ///
-/// On 64-bit targets this uses the original packed-pointer head algorithm; see
-/// the [`spmc`](super) module documentation for the accepted provenance/ABA
-/// caveats.
+/// This is the default backend (selected when the `ring` feature is
+/// disabled); it uses the original packed-pointer head algorithm on all
+/// targets. See the [`spmc`](super) module documentation for the accepted
+/// provenance/ABA caveats.
 #[derive(Debug)]
 pub struct Queue<T> {
     // ----------------------------------------
```

**File**: `may_queue/src/spmc/ring.rs` (modified, +7/-8)
```diff
@@ -165,9 +165,9 @@ struct Tail<T> {
 
 /// spmc unbounded queue
 ///
-/// On non-64-bit targets this uses the ring-index plus block-hint algorithm;
-/// see the [`spmc`](super) module documentation for the theoretical index-wrap
-/// ABA caveat.
+/// This is the `ring` feature backend; it uses the ring-index plus block-hint
+/// algorithm on all targets. See the [`spmc`](super) module documentation for
+/// the theoretical index-wrap ABA caveat.
 #[derive(Debug)]
 pub struct Queue<T> {
     // ----------------------------------------
@@ -379,20 +379,19 @@ impl<T> Queue<T> {
             let has_next = head_index & HEAD_HAS_NEXT != 0;
             let index = head_index & INDEX_MASK;
             let start = index & BLOCK_MASK;
-            let len;
-            if has_next {
+            let len = if has_next {
                 // The whole block is already pushed; consume the rest of it
                 // without loading the tail.
-                len = BLOCK_SIZE - start;
+                BLOCK_SIZE - start
             } else {
                 let tail_index = self.tail.index.load(Ordering::Acquire);
                 tail_snapshot = tail_index;
                 if index == tail_index {
                     return SmallVec::new();
                 }
                 let available = wrap_distance(index, tail_index);
-                len = std::cmp::min(available, BLOCK_SIZE - start);
-            }
+                std::cmp::min(available, BLOCK_SIZE - start)
+            };
 
             let block_ptr = self.head.block.load(Ordering::Acquire);
             let end = (index + len) & INDEX_MASK;
```

**File**: `may_queue/src/spsc.rs` (modified, +1/-1)
```diff
@@ -299,7 +299,7 @@ impl<T> Queue<T> {
             return None;
         }
 
-        let head = unsafe { &*self.head.block.unsync_load() };
+        let head = unsafe { &*self.head.block.load(Ordering::Acquire) };
         Some(unsafe { head.peek(index) })
     }
 
```

---

### Incident Patch 2: `816312d5` (2026-12-28)
**Commit Message**: fix(queue): reset spsc bench backoff and fix mpmc_stress empty backoff

- spsc multi_1p1c_test: reset Backoff after each successful pop so empty
  polls do not leave it calling yield_now() on every miss
- mpmc_stress: advance consumer empty_streak on every empty poll so the
  spin-then-sleep backoff works, with a separate done_empty_streak for the
  4-empty shutdown check
- record spsc 1p1c thread-placement findings from Windows, WSL2, and the
  Linux host in the queue handoff doc

**File**: `docs/queue_handoff.md` (modified, +63/-7)
```diff
@@ -1,14 +1,16 @@
 # may_queue queue redesign handoff
 
 Date: 2026-12-28
-Branch: `master` (HEAD `52ef96d`)
-Latest queue library commit: `52ef96d` (clippy fixes after `efb6f10` spsc published count)
+Branch: `master` (HEAD `d038ab0`)
+Latest queue library commit: `d038ab0` (adaptive progress-gated small-batch
+`bulk_pop` delay)
 Latest queue test commit: `ededa62`
 Latest queue docs/changelog commit: `16a6c09`
-Working tree (uncommitted): adaptive progress-gated small-batch `bulk_pop`
-delay across `spsc`/`mpsc`/`spmc`/`mpmc` (see "2026-12-28 adaptive
-small-batch bulk_pop delay" below) and the matching `may_queue/CHANGES.md`
-update; other source matches `52ef96d`.
+Working tree (uncommitted): `spsc` `multi_1p1c_test` benchmark `Backoff`
+reset fix, `mpmc_stress` consumer backoff fix, `may_queue/CHANGES.md`
+`[Unreleased]` notes, and this handoff section (see "2026-12-28 spsc 1p1c
+benchmark placement and Backoff fix" below); other source matches
+`d038ab0`.
 
 ## 2026-12-25 master state
 
@@ -1285,7 +1287,7 @@ Investigation of the slow `bulk_1p1c_bench`/`bulk_4p4c_test` (~42/48 ms vs
 
 The unconditional 64-spin small-batch delay added a large latency to sparse
 `bulk_pop` calls (one item per call). It is now progress-gated in all four
-queues (uncommitted working tree; see header):
+queues (committed in `d038ab0`):
 
 - Shared helper in `lib.rs`: `delay_small_bulk_batch(len, limit, delay_hint,
   progressed)` takes a per-queue `AtomicUsize` hint stored in the head cache
@@ -1345,6 +1347,60 @@ queues (uncommitted working tree; see header):
   cargo doc -p may_queue --no-deps` pass. `may_queue/CHANGES.md` `[Unreleased]`
   and this handoff section are the doc updates.
 
+## 2026-12-28 spsc 1p1c benchmark placement and `Backoff` fix
+
+Investigating why `spsc::bench::multi_1p1c_test` looks slower on WSL2 than on
+the native Windows host showed the gap is thread placement (shared-core vs
+separate-core cache-line transfer), not queue code, and uncovered a
+benchmark-only `Backoff` reuse bug:
+
+- Measurements (1M items, default features): Windows i7-12700H (6 P-cores with
+  SMT + 8 E-cores), WSL2 on the same host, and the native Linux i7-12700K host
+  (8 P-cores with SMT + 4 E-cores, Linux 5.15.0-139-generic, 20 logical CPUs):
+
+| Case | Windows | WSL2 | Linux host |
+|---|---:|---:|---:|
+| `multi_1p1c_test` unpinned | 4.65-5.04 ms | 6.13-6.75 ms | 9.57-13.44 ms |
+| `bulk_pop_1p1c_bench` unpinned | 2.37 ms | 2.08 ms | 3.99-4.48 ms |
+| `single_thread_test` | 1.54 ns | 1.39 ns | 1.23-1.26 ns |
+| `multi_1p1c_test` pinned SMT siblings | 1.5-2.2 ms (probe), 2.58-2.78 ms (bench) | 7.7-7.9 ms (guest `0,1`) | 1.55-1.58 ms |
+| `multi_1p1c_test` pinned E-core pair | 2.5-4.2 ms (`12,13`) | — | 2.28 ms (`16,17`) |
+| `multi_1p1c_test` pinned different P cores | 4.5-16 ms (median ~10) | ~6.4-7.9 ms (any 2 vCPUs) | 9.7-15.8 ms |
+| `multi_1p1c_test` pinned one CPU | 4.6-5.0 ms | 4.0 ms | 11.8 ms |
+| `bulk_pop_1p1c_bench` pinned siblings | — | — | 1.18 ms |
+
+- Cause: the per-item cross-thread `published`/data cache-line traffic is
+  ~5-10x cheaper when both threads share L1/L2 (SMT siblings on a P-core, or
+  two E-cores sharing the cluster L2) than when they run on separate cores.
+  Windows 11's scheduler (Thread Director / hybrid aware, active migration)
+  averages ~4.7 ms unpinned; Linux 5.15 spreads the two runnable threads onto
+  different P-cores (probe: consumer CPU 0/8, producer 2/3/6/12) so it is the
+  slowest unpinned. WSL2 sees a synthetic 10-core x 2-thread topology that
+  does not reflect the host's 6 P-core + 8 E-core layout, and guest affinity
+  cannot create host SMT sharing (`taskset -c 0,1` is no faster than other
+  2-vCPU masks). Pinned to SMT siblings the Linux host matches Windows
+  (1.55 ms; `single_thread_test` 1.26 vs 1.54 ns), so the queue
+  implementation is not slower.
+- Benchmark bug fixed: `multi_1p1c_test` created one `Backoff` before the 1M
+  loop and never called `reset()` on success, so after 6 empty polls every
+  `None` called `yield_now()`/`sched_yield()`; when both threads time-slice
+  on one CPU the Linux host paid ~58k yields per iteration (~3 ms snooze time
+  and ~11.8 ms total vs 4.0 ms on WSL). The benchmark now calls
+  `backoff.reset()` after each successful pop, matching the fresh
+  backoff-per-pop behavior of the other queues' `block_pop` helpers.
+- Recommendation: treat unpinned 1p1c numbers as scheduler-placement
+  measurements; for apples-to-apples comparisons pin both threads to SMT
+  siblings (`taskset -c 0,1` on Linux, process affinity mask `0x3` on Windows)
+  or compare single-thread/bulk paths.
+- Benchmark/example backoff audit: all other queue benches pop via
+  `ScBlockPop::block_pop()`, which creates a fresh `Backoff` per call (no
+  persistent state), the bulk benches do not use `Backoff`, and the root `may`
+  benches do not use `Backoff`. A separate `mpmc_stress` example bug was fixed
+  too: the consumer's `empty_streak` only adva
```

**File**: `may_queue/CHANGES.md` (modified, +5/-0)
```diff
@@ -18,6 +18,11 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 - Add a per-block `published` count to `spsc` so `pop`/`bulk_pop` read the head block's published slot count instead of the producer-hot tail index; `READY_SPINS = 4` retries a just-published slot before the tail fallback, `published == BLOCK_SIZE` acts as a full-block (`HAS_NEXT`) hint for `bulk_pop`, and small bulk batches use the shared adaptive delay. Producer stores `tail.index` before `published` so the consumer cannot advance past the committed tail, and `inner_cache` clears the count before reusing a block
 - Add `mpsc::Queue::bulk_pop_no_delay` (both backends) and use it from the scheduler's global-queue drain and `free_ev` cleanup; `spmc::Steal::steal_into` now uses the undelayed `bulk_pop` path too. The small-batch adaptive delay is intended for tight streaming bulk consumers and otherwise penalises latency-sensitive small-batch drains and work stealing
 
+### Fixed
+
+- Reset the `Backoff` after each successful pop in the `spsc` `multi_1p1c_test` benchmark so empty-poll bursts do not leave it calling `yield_now()` on every miss (matching the fresh backoff per pop used by the other queue benchmarks)
+- Fix the `mpmc_stress` example's consumer empty-poll backoff: advance `empty_streak` on every empty poll so the spin-then-sleep ladder actually sleeps after `SPIN_LIMIT` spins, and use a separate streak for the 4-empty shutdown check after producers finish
+
 ## [0.3.1] - 2026-12-25
 
 Performance, `const` initialization, and robustness release. Adds `mpmc`, makes
```

**File**: `may_queue/examples/mpmc_stress.rs` (modified, +9/-4)
```diff
@@ -542,6 +542,7 @@ fn consumer_worker(shared: Arc<Shared>, idx: usize, consumer: usize, seed: u64)
     let mut popped_sums = vec![0u64; shared.producers];
     let mut stored_ops = 0u64;
     let mut empty_streak = 0usize;
+    let mut done_empty_streak = 0usize;
 
     loop {
         if shared.stopping() {
@@ -553,15 +554,17 @@ fn consumer_worker(shared: Arc<Shared>, idx: usize, consumer: usize, seed: u64)
             let batch = queue.bulk_pop();
             if batch.is_empty() {
                 if shared.producers_done.load(Ordering::Relaxed) {
-                    empty_streak += 1;
-                    if empty_streak >= 4 {
+                    done_empty_streak += 1;
+                    if done_empty_streak >= 4 {
                         break;
                     }
                 }
                 wait_backoff(empty_streak);
+                empty_streak = empty_streak.saturating_add(1);
                 continue;
             }
             empty_streak = 0;
+            done_empty_streak = 0;
             bulk_ops += 1;
             ops += 1;
             let mut last_p = OP_NONE;
@@ -585,6 +588,7 @@ fn consumer_worker(shared: Arc<Shared>, idx: usize, consumer: usize, seed: u64)
             match queue.pop() {
                 Some(item) => {
                     empty_streak = 0;
+                    done_empty_streak = 0;
                     validate_item(&item, shared.producers, queue);
                     let p = item.producer as usize;
                     popped_counts[p] += 1;
@@ -598,12 +602,13 @@ fn consumer_worker(shared: Arc<Shared>, idx: usize, consumer: usize, seed: u64)
                 }
                 None => {
                     if shared.producers_done.load(Ordering::Relaxed) {
-                        empty_streak += 1;
-                        if empty_streak >= 4 {
+                        done_empty_streak += 1;
+                        if done_empty_streak >= 4 {
                             break;
                         }
                     }
                     wait_backoff(empty_streak);
+                    empty_streak = empty_streak.saturating_add(1);
                     continue;
                 }
             }
```

**File**: `may_queue/src/spsc.rs` (modified, +4/-1)
```diff
@@ -928,7 +928,10 @@ mod bench {
             for i in 0..total_work {
                 let v = loop {
                     match rx.pop() {
-                        Some(v) => break v,
+                        Some(v) => {
+                            backoff.reset();
+                            break v;
+                        }
                         None => backoff.snooze(),
                     }
                 };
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

## X. queue): fix lazy head-block init data race found by Miri

**RULE**:
When implementing operations in `docs/queue_handoff.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Xudong-Huang/may. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f8fc6c09`: queue): fix lazy head-block init data race found by Miri. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/queue_handoff.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
Working tree (uncommitted): full-Miri data-race fix for lazy head-block
initialization in `mpsc` (`legacy`/`ring`) and `spsc::Queue::peek`, clippy
cleanups (`spmc/ring.rs`, `mpmc_stress.rs`), backend doc wording,
`may_queue/CHANGES.md` `[Unreleased]` Fixed entry, and this handoff update;
other source matches `98ebb85`.
   backend gap vs origin no longer applies directly. Fresh Linux alternating
   rounds of `legacy` vs crossbeam controls were recorded in the 2026-12-28
   section below; Windows rounds (especially 1p1c) are still pending. The
   `ring` backend stays behind the `ring` feature; its measured rows remain in
   "mpsc performance". Keep `mpsc` `BLOCK_SHIFT` at 6. The small-batch
   `bulk_pop` adaptive delay for both mpsc backends is committed
   (`668277f`/`9f49cd1`/`d038ab0`, feature-gated in `98ebb85`).
   producer is ahead. Fresh Linux alternating rounds of legacy on master are
   recorded in the 2026-12-28 section below; Windows rounds are still worth
   recording.
   `atomic_option::tests::boxed_concurrent_hand_off` Miri failure is fixed.
   Re-verified 2026-12-28: full Miri found a data race in `mpsc` (legacy and
   ring) and `spsc::Queue::peek` between the consumer
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
Working tree (uncommitted): none; handoff updates since `d038ab0` are in
`816312d` and `98ebb85`.
   backend gap vs origin no longer applies directly. Run fresh alternating
   rounds of `legacy` vs crossbeam controls on Linux and Windows (especially
   Windows 1p1c) and record the numbers. The `ring` backend stays behind the
   `ring` feature; its measured rows remain in "mpsc performance". Keep `mpsc`
   `BLOCK_SHIFT` at 6. Working tree also carries the small-batch
   `bulk_pop` adaptive delay for both mpsc backends (see below).
   producer is ahead. Fresh multi-round benchmarks of legacy on master
   (Linux + Windows) are still worth recording.
   `atomic_option::tests::boxed_concurrent_hand_off` Miri failure is fixed;
   `cargo +nightly miri test -p may_queue --lib` and
   `cargo +nightly miri test -p may_queue --test block_alloc_stack` pass
   (re-verify after `527ae5e`/`3216652`/`7d67f9b`). Ring wrap tests require
   `--features ring` and live at `mpsc::ring::tests::index_wrap` /
   `spmc::ring::tests::index_wrap` (verified on this checkout). The default
   legacy packed-pointer backends carry the accepted provenance/ABA caveat
   documented in their module docs.
6. **`mpsc_li
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f8fc6c09` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
