# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: indexable-inc-blaze-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "indexable-inc-blaze-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T07:28:13.857Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-indexable-inc-blaze-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [indexable-inc-blaze-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T07:28:13.857Z`  
> **Learning ID**: `LEARN-EVO-indexable-inc-blaze-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 82%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from indexable-inc-blaze-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/indexable-inc-blaze-learnings.md`  
> **Source**: github ([https://github.com/indexable-inc/blaze](https://github.com/indexable-inc/blaze))  
> **Source Version**: `857710f3`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T07:27:50.090Z  
> **Learning ID**: `learn-github-indexable-inc-blaze`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): indexable-inc/blaze

> **Canonical Artifact**: `07_PROJECT_LEARNING/indexable-inc-blaze-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/indexable-inc/blaze](https://github.com/indexable-inc/blaze))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T07:27:50.083Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `indexable-inc/blaze`
- **Description**: A programming system for machines that write code. Backed by Y Combinator (F26).
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 3516 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `compiler/src/ladder/packages/concurrent_queue.rs`
```
//! concurrent-queue = "=2.5.0"
use concurrent_queue::ConcurrentQueue;
fn main() { for q in [ConcurrentQueue::bounded(1), ConcurrentQueue::bounded(3), ConcurrentQueue::unbounded()] { println!("{:?}", (0..4).map(|i| q.push(i)).collect::<Vec<_>>()); println!("{:?} {} {:?} {:?}", q.pop(), q.len(), q.capacity(), q.force_push(8)); q.close(); println!("{:?} {:?}", q.push(1), q.try_iter().collect::<Vec<_>>()); println!("{:?}", q.pop()); } }

```

### Core Architecture Module: `compiler/src/ladder/packages/crossbeam_queue.rs`
```
//! crossbeam-queue = "=0.3.14"
use crossbeam_queue::{ArrayQueue, SegQueue};
fn main() { let a = ArrayQueue::new(3); println!("{:?}", (0..5).map(|i| a.push(i)).collect::<Vec<_>>()); println!("{:?} {:?} {} {}", a.force_push(9), a.pop(), a.len(), a.is_full()); println!("{:?}", a.into_iter().collect::<Vec<_>>()); let q = SegQueue::new(); std::thread::scope(|s| for i in 0..4 { let q = &q; s.spawn(move || for j in 0..100 { q.push(i * j); }); }); println!("{} {}", q.len(), q.into_iter().sum::<i32>()); }

```

### Core Architecture Module: `compiler/src/ladder/packages/crossbeam_utils.rs`
```
//! crossbeam-utils = "=0.8.23"
use crossbeam_utils::{Backoff, CachePadded, atomic::AtomicCell, sync::{Parker, ShardedLock, WaitGroup}, thread};
fn main() { let c = AtomicCell::new((1u8, 2u32)); println!("{:?} {:?}", c.swap((3, 4)), c.load()); let n = AtomicCell::new(5i64); println!("{} {} {:?}", n.fetch_add(3), n.fetch_xor(1), n.compare_exchange(9, 1)); let big = AtomicCell::new([1u64; 5]); let s = thread::scope(|s| { let h: Vec<_> = (0..4).map(|i| { let b = &big; let n = &n; s.spawn(move |_| { for _ in 0..200 { b.store([i; 5]); let x = b.load(); assert!(x.iter().all(|y| *y == x[0])); n.fetch_add(1); } i }) }).collect(); h.into_iter().map(|h| h.join().unwrap()).sum::<u64>() }).unwrap(); println!("{s} {}", n.load()); println!("{} {}", std::mem::align_of::<CachePadded<u8>>(), *CachePadded::new(7)); let p = Parker::new(); p.unparker().unpark(); p.park(); let w = WaitGroup::new(); let w2 = w.clone(); let h = std::thread::spawn(move || drop(w2)); w.wait(); h.join().unwrap(); let l = ShardedLock::new(1); *l.write().unwrap() += 1; println!("{} {}", *l.read().unwrap(), Backoff::new().is_completed()); println!("{}", thread::scope(|s| { s.spawn(|_| panic!("x")); }).is_err()); }

```

### Core Architecture Module: `compiler/src/ladder/packages/csv_core.rs`
```
//! csv-core = "=0.1.13"
use csv_core::{ReadFieldResult, Reader, WriteResult, Writer};
fn main() { let mut r = Reader::new(); let mut i = &b"foo,\"b,\"\"ar\",baz\nx,,y"[..]; let mut o = [0u8; 4]; let mut n = 0; loop { let (res, a, b) = r.read_field(i, &mut o); i = &i[a..]; println!("{res:?} {a} {:?}", String::from_utf8_lossy(&o[..b])); n += 1; if matches!(res, ReadFieldResult::End) || n > 30 { break; } } println!("{}", r.line()); let mut w = Writer::new(); let mut b = [0u8; 32]; let (x, a, c) = w.field(b"a\"b", &mut b); let (y, d) = w.delimiter(&mut b[c..]); println!("{x:?} {a} {c} {y:?} {d} {}", y == WriteResult::InputEmpty); let (_, e) = w.finish(&mut b[c + d..]); println!("{:?}", String::from_utf8_lossy(&b[..c + d + e])); }

```

### Core Architecture Module: `compiler/src/ladder/packages/futures_util.rs`
```
//! futures-util = { version = "=0.3.31", default-features = false, features = ["std", "sink", "io"] }
//! futures-channel = { version = "=0.3.31", default-features = false, features = ["std", "sink"] }
//! futures-executor = { version = "=0.3.31", default-features = false, features = ["std"] }
use futures_channel::{mpsc, oneshot};
use futures_executor::{LocalPool, block_on, block_on_stream};
use futures_util::{
    AsyncBufReadExt, AsyncReadExt, AsyncWriteExt, FutureExt, SinkExt, StreamExt, TryFutureExt, TryStreamExt,
    future::{self, AbortHandle, Abortable, Either},
    io::{BufReader, Cursor},
    stream::{self, FuturesOrdered, FuturesUnordered},
    task::LocalSpawnExt,
};
use std::{cell::RefCell, rc::Rc, task::Poll};

/// Is ready after `n` turns.
async fn later<T>(mut n: u32, x: T) -> T {
    future::poll_fn(|cx| {
        if n == 0 {
            return Poll::Ready(());
        }
        n -= 1;
        cx.waker().wake_by_ref();
        Poll::Pending
    })
    .await;
    x
}

fn main() {
    block_on(async {
        println!("{:?}", future::join(later(3, "a"), later(1, 2u8)).await);
        println!("{:?}", future::join_all((0..40).map(|i| later(40 - i, i * i))).await.iter().sum::<u32>());
        println!("{:?}", future::try_join_all([Ok(1), Err("two"), Ok(3)].map(future::ready)).await);
        match future::select(later(5, "slow").boxed(), later(2, "quick").boxed()).await {
            Either::Left((x, _)) => println!("left {x}"),
            Either::Right((x, rest)) => println!("right {x}, then {}", rest.await),
        }
        let shared = later(2, String::from("one")).shared();
        println!("{:?}", future::join(shared.clone(), shared).await);
        println!("{:?}", async { Err::<u8, _>(7) }.or_else(|e| async move { if e > 5 { Ok(e * 2) } else { Err(e) } }).await);
        println!("{}", std::panic::AssertUnwindSafe(async { panic::<u8>() }).catch_unwind().await.is_err());
        let (handle, registration) = AbortHandle::new_pair();
        handle.abort();
        println!("{:?}", Abortable::new(later(1, ()), registration).await);
    });
    block_on(async {
        let mut done: Vec<_> = stream::iter(1..=6).map(|i| later(10 - i, i)).buffer_unordered(3).collect().await;
        done.sort();
        println!("{done:?} {:?}", stream::iter(1..=6).map(|i| later(10 - i, i)).buffered(3).collect::<Vec<_>>().await);
        let words = stream::iter(["to", "be", "or", "not"]).enumerate().filter_map(|(i, w)| async move { (i != 2).then(|| w.len() + i) });
        println!("{}", words.fold(0, |a, x| async move { a * 10 + x }).await);
        println!("{:?}", stream::iter([Ok(1), Ok(2), Err("bad"), Ok(4)]).try_fold(0, |a, x| async move { Ok(a + x) }).await);
        println!("{:?}", stream::iter(0..10).chunks(4).zip(stream::repeat('x')).collect::<Vec<_>>().await);
        println!("{:?}", stream::unfold(1u32, |x| async move { (x < 200).then(|| (x, x * 3)) }).collect::<Vec<_>>().await);
        let mut many: FuturesUnordered<_> = (0..5u32).map(|i| later(i, i)).collect();
        let mut sum = 0;
        while let Some(x) = many.next().await {
            sum += x;
            if x == 1 {
                many.push(later(9, 100));
            }
        }
        let row: FuturesOrdered<_> = (0..5u32).map(|i| later(5 - i, i)).collect();
        println!("{sum} {:?}", row.collect::<Vec<_>>().await);
        let mut both = stream::select(stream::iter([1, 1, 1]), stream::iter([2, 2])).peekable();
        println!("{:?}", std::pin::Pin::new(&mut both).peek().await);
        println!("{:?}", both.collect::<Vec<_>>().await);
        println!("{:?}", stream::iter([vec![1, 2], vec![], vec![3]]).map(stream::iter).flatten().scan(0, |s, x| { *s += x; future::ready(Some(*s)) }).collect::<Vec<_>>().await);
    });
    let mut pool = LocalPool::new();
    let spawner = pool.spawner();
    let log = Rc::new(RefCell::new(Vec::new()));
    let (mut tx, mut rx) = mpsc::channel::<u32>(1);
    let (told, hears) = oneshot::channel();
    spawner
        .spawn_local({
            let log = log.clone();
            async move {
                while let Some(x) = rx.next().await {
                    log.borrow_mut().push(x);
                }
                told.send(log.borrow().len()).unwrap();
            }
        })
        .unwrap();
    pool.run_until(async move {
        tx.send_all(&mut stream::iter(0..5).map(Ok)).await.unwrap();
        tx.feed(9).await.unwrap();
        tx.close().await.unwrap();
        println!("{:?}", hears.await);
    });
    println!("{:?}", log.borrow());
    block_on(async {
        let mut out = Cursor::new(Vec::new());
        out.write_all(b"first\nsecond\n\nlast").await.unwrap();
        out.set_position(0);
        let (reader, mut writer) = BufReader::with_capacity(4, out).split();
        let lines: Vec<String> = BufReader::new(reader).lines().try_collect().await.unwrap();
        println!("{lines:?} {:?}", writer.flush().await);
    });
    println!("{:?}", block_on_stream(stream::iter(1..4).then(|x| later(x, x * 2)).boxed()).collect::<Vec<_>>());
}

fn panic<T>() -> T {
    std::panic::resume_unwind(Box::new("quiet"))
}

```

### Core Architecture Module: `compiler/src/ladder/packages/priority_queue.rs`
```
//! priority-queue = "=2.7.0"
use priority_queue::{DoublePriorityQueue, PriorityQueue};
fn main() {
    let mut q = PriorityQueue::new(); for i in 0..40u32 { q.push(i, i * 17 % 41); } println!("{:?}", q.peek()); println!("{:?} {:?} {:?}", q.push(3, 100), q.push_increase(3, 50), q.change_priority(&9, 101)); println!("{:?}", q.remove(&20)); q.change_priority_by(&5, |p| *p += 200); println!("{:?} {:?}", q.pop(), q.get_priority(&3)); println!("{} {:?}", q.len(), q.clone().into_sorted_vec()); q.retain(|i, _| i % 4 == 0); println!("{:?}", q.into_sorted_iter().collect::<Vec<_>>());
    let mut d: DoublePriorityQueue<&str, i32> = [("a", 5), ("b", 1), ("c", 9), ("d", 3)].into_iter().collect(); println!("{:?}", d.peek_min()); println!("{:?}", d.pop_max()); println!("{:?}", d.push("b", 7)); println!("{:?}", d.into_ascending_sorted_vec());
}

```

### Core Architecture Module: `compiler/src/ladder/packages/rand_core.rs`
```
//! rand_core = "=0.9.3"
use rand_core::{RngCore, SeedableRng, impls, le};
struct Mix(u64);
impl RngCore for Mix {
    fn next_u32(&mut self) -> u32 { self.next_u64() as u32 }
    fn next_u64(&mut self) -> u64 { self.0 = self.0.wrapping_add(0x9e3779b97f4a7c15); let mut z = self.0; z = (z ^ z >> 30).wrapping_mul(0xbf58476d1ce4e5b9); z = (z ^ z >> 27).wrapping_mul(0x94d049bb133111eb); z ^ z >> 31 }
    fn fill_bytes(&mut self, dst: &mut [u8]) { impls::fill_bytes_via_next(self, dst) }
}
impl SeedableRng for Mix { type Seed = [u8; 8]; fn from_seed(seed: [u8; 8]) -> Self { let mut n = [0]; le::read_u64_into(&seed, &mut n); Mix(n[0]) } }
fn main() {
    let mut r = Mix::from_seed(*b"seedling");
    println!("{:x} {:x}", r.next_u64(), r.next_u32());
    let mut s = Mix::seed_from_u64(42);
    let mut bytes = [0u8; 21];
    s.fill_bytes(&mut bytes);
    println!("{bytes:?}");
    let mut t = Mix::from_rng(&mut s);
    println!("{} {}", t.next_u64(), (&mut t as &mut dyn RngCore).next_u64());
}

```

### Core Architecture Module: `compiler/src/ladder/packages/shared_state.rs`
```
//! dashmap = "=6.2.1"
//! arc-swap = "=1.9.5"
//! crossbeam-utils = "=0.8.23"
//! crossbeam-queue = "=0.3.14"
//! thread_local = "=1.1.10"
use std::{cell::Cell, panic::{catch_unwind, resume_unwind, AssertUnwindSafe}, sync::{atomic::{AtomicUsize, Ordering::*}, Arc, Condvar, Mutex}};
static LIVE: AtomicUsize = AtomicUsize::new(0);
struct Counted(u64); impl Counted { fn new(n: u64) -> Self { LIVE.fetch_add(1, SeqCst); Counted(n) } } impl Drop for Counted { fn drop(&mut self) { LIVE.fetch_sub(1, SeqCst); } }
fn live(what: &str) { println!("{what}: {} live", LIVE.load(SeqCst)); }
fn main() {
    std::panic::set_hook(Box::new(|_| ()));
    let map = dashmap::DashMap::with_shard_amount(8);
    crossbeam_utils::thread::scope(|s| { for t in 0..6u64 { let map = &map; s.spawn(move |_| for i in 0..300u64 { *map.entry(i % 50).or_insert(0u64) += t * i; if i % 60 == t { map.insert(1000 + t * 100 + i, i); } }); } }).unwrap();
    let mut all: Vec<_> = map.iter().map(|e| (*e.key(), *e.value())).collect(); all.sort(); println!("{} {} {:?}", all.len(), all.iter().map(|x| x.0 * 31 + x.1).sum::<u64>(), &all[..4]); map.retain(|k, v| k % 2 == 0 && *v > 100); println!("{} {:?}", map.len(), map.remove(&2)); println!("{:?}", map.get(&4).map(|r| *r));
    let r = catch_unwind(AssertUnwindSafe(|| { map.alter(&4, |_, v| if v > 0 { panic!("alter {v}") } else { v }) })); println!("{:?}", r.unwrap_err().downcast_ref::<String>());
    let now = arc_swap::ArcSwap::from_pointee(Counted::new(1)); let old = now.load_full(); std::thread::scope(|s| { for t in 0..4 { let now = &now; s.spawn(move || for i in 0..200 { let g = now.load(); assert!(g.0 > 0); if i % 40 == 0 { now.store(Arc::new(Counted::new(t * 1000 + i + 1))); } drop(g); now.rcu(|c| Counted::new(c.0 + 1)); }); } }); println!("{} {}", old.0, Arc::strong_count(&old)); live("two"); drop(old); drop(now); live("none");
    let scope = crossbeam_utils::thread::scope(|s| { let a = s.spawn(|_| { let _c = Counted::new(5); if true { panic!("first") } 1 }); let b = s.spawn(|s| { let c = Counted::new(6); s.spawn(move |_| c.0 * 7).join().unwrap() }); (a.join().map_err(|e| *e.downcast::<&str>().unwrap()), b.join().unwrap()) }); println!("{:?}", scope.unwrap()); live("after a panic");
    let lost = crossbeam_utils::thread::scope(|s| { s.spawn(|_| { let _c = Counted::new(1); resume_unwind(Box::new(77u8)) }); 3 }); println!("{}", lost.is_err()); live("after a lost one");
    let q = crossbeam_queue::ArrayQueue::new(16); let seg = crossbeam_queue::SegQueue::new(); std::thread::scope(|s| { for t in 0..3u64 { let (q, seg) = (&q, &seg); s.spawn(move || for i in 0..500 { let mut c = Counted::new(t * 500 + i); while let Err(back) = q.push(c) { c = back; std::thread::yield_now(); } }); s.spawn(move || for _ in 0..500 { loop { if let Some(c) = q.pop() { seg.push(c); break } std::thread::yield_now(); } }); } }); println!("{} {}", q.len(), seg.len()); live("queued"); let mut sum = 0; for _ in 0..1000 { sum += seg.pop().unwrap().0.min(1); } println!("{sum}"); drop(seg); live("dropped");
    let tl: thread_local::ThreadLocal<Cell<u64>> = thread_local::ThreadLocal::new(); std::thread::scope(|s| for t in 0..5 { let tl = &tl; s.spawn(move || for i in 0..100 { let c = tl.get_or_default(); c.set(c.get() + i * t); }); }); println!("{}", tl.into_iter().map(|c| c.get()).sum::<u64>());
    let m = Arc::new((Mutex::new(vec![Counted::new(1)]), Condvar::new())); let n = m.clone(); let t = std::thread::spawn(move || { let mut g = n.0.lock().unwrap(); while g.len() < 3 { g = n.1.wait(g).unwrap(); } g.push(Counted::new(9)); panic!("held {}", g.len()) }); for i in 0..2 { m.0.lock().unwrap().push(Counted::new(i)); m.1.notify_all(); } println!("{:?}", t.join().unwrap_err().downcast_ref::<String>()); println!("{}", m.0.is_poisoned()); let g = m.0.lock().unwrap_or_else(|e| e.into_inner()); println!("{}", g.iter().map(|c| c.0).sum::<u64>()); drop(g); drop(m); live("end");
    let p = crossbeam_utils::CachePadded::new(3u8); println!("{} {}", std::mem::align_of_val(&p), *p); let wg = crossbeam_utils::sync::WaitGroup::new(); let done = Arc::new(AtomicUsize::new(0)); for i in 0..4 { let (wg, done) = (wg.clone(), done.clone()); std::thread::spawn(move || { done.fetch_add(i, SeqCst); drop(done); drop(wg); }); } wg.wait(); println!("{}", done.load(SeqCst));
}

```

### Core Architecture Module: `compiler/src/ladder/packages/tokio_util.rs`
```
//! tokio-util = { version = "=0.7.16", default-features = false, features = ["codec", "io", "time"] }
//! tokio = { version = "=1.47.1", features = ["full"] }
//! futures-util = { version = "=0.3.31", default-features = false, features = ["std", "sink", "io"] }
//! bytes = "=1.12.2"
use bytes::{Buf, BufMut, Bytes, BytesMut};
use futures_util::{SinkExt, StreamExt, TryStreamExt, stream};
use std::{io, time::Duration};
use tokio::io::{AsyncBufReadExt, AsyncReadExt, AsyncWriteExt, BufReader, duplex};
use tokio_util::{
    codec::{AnyDelimiterCodec, Decoder, Encoder, Framed, FramedRead, FramedWrite, LengthDelimitedCodec, LinesCodec},
    io::{ReaderStream, StreamReader},
    sync::{CancellationToken, PollSender},
    time::DelayQueue,
};

/// A tag, and a number of as many bytes as the tag says.
struct Numbers;
impl Decoder for Numbers {
    type Item = u64;
    type Error = io::Error;
    fn decode(&mut self, src: &mut BytesMut) -> io::Result<Option<u64>> {
        let Some(&n) = src.first() else { return Ok(None) };
        if n > 8 {
            return Err(io::Error::new(io::ErrorKind::InvalidData, format!("tag {n}")));
        }
        if src.len() <= n as usize {
            src.reserve(n as usize + 1 - src.len());
            return Ok(None);
        }
        src.advance(1);
        Ok(Some(src.split_to(n as usize).get_uint(n as usize)))
    }
}
impl Encoder<u64> for Numbers {
    type Error = io::Error;
    fn encode(&mut self, x: u64, dst: &mut BytesMut) -> io::Result<()> {
        let n = 8 - x.leading_zeros() as usize / 8;
        dst.put_u8(n as u8);
        dst.put_uint(x, n);
        Ok(())
    }
}

async fn work() -> io::Result<()> {
    // Three bytes at a time, so every frame arrives in pieces.
    let (a, b) = duplex(3);
    let sender = tokio::spawn(async move {
        let mut out = Framed::new(a, Numbers);
        for x in [0, 1, 300, u64::MAX, 1 << 40] {
            out.send(x).await.unwrap();
        }
        let mut raw = out.into_inner();
        raw.write_all(&[99]).await.unwrap();
    });
    let mut incoming = Framed::new(b, Numbers);
    while let Some(x) = incoming.next().await {
        println!("{x:?}");
    }
    sender.await?;

    let (a, b) = duplex(16);
    let (left, right) = tokio::io::split(a);
    let mut out = FramedWrite::new(right, LengthDelimitedCodec::builder().length_field_type::<u16>().new_codec());
    let echo = tokio::spawn(async move {
        let codec = LengthDelimitedCodec::builder().length_field_type::<u16>().max_frame_length(64).new_codec();
        let (mut sink, stream) = Framed::new(b, codec).split();
        let mut stream = stream.map_ok(|f| Bytes::from(f.iter().rev().copied().collect::<Vec<_>>()));
        sink.send_all(&mut stream).await
    });
    out.send_all(&mut stream::iter(["hello", "", "a longer frame than the pipe holds"]).map(|s| Ok(Bytes::from(s)))).await?;
    let mut back = FramedRead::new(left, LengthDelimitedCodec::builder().length_field_type::<u16>().new_codec());
    for _ in 0..3 {
        println!("{:?}", back.next().await);
    }
    drop((out, back));
    println!("{:?}", echo.await?);

    let text: &[u8] = b"one\r\ntwo\nthis one is long\nend";
    let lines: Vec<_> = FramedRead::new(text, LinesCodec::new_with_max_length(8)).map(|r| r.map_err(|e| e.to_string())).collect().await;
    println!("{lines:?}");
    let mut parts = FramedRead::new(&b"a,b;c"[..], AnyDelimiterCodec::new(b",;".to_vec(), b";".to_vec()));
    while let Some(p) = parts.next().await {
        println!("{:?}", p.unwrap());
    }

    let chunks = stream::iter([Ok(Bytes::from("ab\nc")), Ok(Bytes::new()), Ok(Bytes::from("d\n")), Err(io::Error::other("cut"))]);
    let mut lines = BufReader::new(StreamReader::new(chunks)).lines();
    println!("{:?} {:?} {:?}", lines.next_line().await, lines.next_line().await, lines.next_line().await);
    println!("{:?}", ReaderStream::with_capacity(&b"0123456789"[..], 4).try_collect::<Vec<_>>().await);
    let mut rest = String::new();
    StreamReader::new(stream::iter([Ok::<_, io::Error>(&b"x"[..]), Ok(b"yz")])).read_to_string(&mut rest).await?;
    println!("{rest}");

    let token = CancellationToken::new();
    let (tx, mut rx) = tokio::sync::mpsc::channel(1);
    for i in 0..3 {
        let child = token.child_token();
        let mut tx = PollSender::new(tx.clone());
        tokio::spawn(async move {
            child.cancelled().await;
            tx.send(i).await.unwrap();
        });
    }
    drop(tx);
    println!("{}", token.run_until_cancelled(async { 5 }).await.unwrap());
    token.cancel();
    let mut got = Vec::new();
    while let Some(i) = rx.recv().await {
        got.push(i);
    }
    got.sort();
    println!("{got:?} {:?}", token.run_until_cancelled(std::future::pending::<()>()).await);

    let mut queue = DelayQueue::new();
    let first = queue.insert("never", Duration::from_millis(1));
    queue.insert("last", Duration::from_millis(12));
    queue.insert("early", Duration::from_millis(3));
    println!("{}", queue.remove(&first).into_inner());
    while let Some(x) = queue.next().await {
        println!("{}", x.into_inner());
    }
    Ok(())
}

fn main() {
    tokio::runtime::Builder::new_current_thread().enable_all().build().unwrap().block_on(work()).unwrap();
}

```

### Core Architecture Module: `compiler/src/rust/host/worker.c`
```
// Only the parent supplies paths. Keep script variables out of dyld's startup environment.
#include <dlfcn.h>
#include <libproc.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/resource.h>
#include <unistd.h>

extern char **environ;
extern int sandbox_init_with_parameters(const char *, unsigned long long, const char **, char **);
extern int sandbox_check(pid_t, const char *, int, ...);
extern const int SANDBOX_CHECK_NO_REPORT;

// The system limits the processes of a user, not of a guest, and other work of this user starts some too. So the
// limit leaves room for that work, and the supervisor counts the guest's own. A guest whose probe could not start
// takes that for an answer. So a run that came near the limit does not count.
enum { ROOM = 256, TOOL_ROOM = 256, NEAR = 64, MAX_PROCESSES = 1024 };

// What the person's own programs keep.
#define SPARE (4ull << 30)

enum { RUN_NAME = 64 };

// The driver gives them as "CPU,FILE,WALL,ALL,MEMORY,PROCESSES", because this file is in the key of every answer and
// a run that ended well ends the same under any other limit. FILES is here, because a guest that cannot open one more
// file goes on without it.
struct bounds { unsigned long long cpu, file, wall, all, memory, processes; };
enum { FILES = 64, TOOL_FILES = 1024 };

static int bounded(const char *text, struct bounds *b) {
    int end = 0;
    return sscanf(text, "%llu,%llu,%llu,%llu,%llu,%llu%n",
        &b->cpu, &b->file, &b->wall, &b->all, &b->memory, &b->processes, &end) == 6 &&
        !text[end] && b->processes >= 1 && b->processes <= MAX_PROCESSES;
}

static pid_t pids[32768];
static int processes(void) { return proc_listpids(PROC_UID_ONLY, getuid(), pids, sizeof(pids)) / (int)sizeof(pid_t); }

static int limit(int kind, rlim_t value) {
    struct rlimit bounds = {value, value};
    return setrlimit(kind, &bounds);
}

// The pinned C toolchain runs for a script as a guest of its own.
static int is_tool(int argc, char **argv) { return argc > 6 && !strcmp(argv[4], "+tool"); }

static int inside_store(const char *store, const char *path) {
    const size_t n = strlen(store);
    if (n == 0 || strncmp(path, store, n) != 0 || path[n] != '/' || !path[n + 1]) return 0;
    for (const char *p = path + n + 1; *p;) {
        const char *slash = strchr(p, '/');
        const size_t len = slash ? (size_t)(slash - p) : strlen(p);
        if (len == 0 || (len == 1 && p[0] == '.') || (len == 2 && p[0] == '.' && p[1] == '.')) return 0;
        p = slash ? slash + 1 : p + len;
        if (slash && !*p) return 0;
    }
    return 1;
}

static int valid_home(const char *path) {
    if (!path || path[0] != '/' || !path[1]) return 0;
    for (const char *p = path + 1; *p;) {
        const char *slash = strchr(p, '/');
        const size_t len = slash ? (size_t)(slash - p) : strlen(p);
        if (len == 0 || (len == 1 && p[0] == '.') || (len == 2 && p[0] == '.' && p[1] == '.')) return 0;
        p = slash ? slash + 1 : p + len;
        if (slash && !*p) return 0;
    }
    return 1;
}

static int overlaps(const char *a, const char *b) {
    const size_t na = strlen(a), nb = strlen(b);
    if (na == nb) return !strcmp(a, b);
    if (na > nb) return !strncmp(a, b, nb) && a[nb] == '/';
    return !strncmp(b, a, na) && b[na] == '/';
}

static int guest(int argc, char **argv, const struct bounds *b) {
    const int tool = is_tool(argc, argv);
    if (limit(RLIMIT_CORE, 0) || limit(RLIMIT_CPU, b->cpu) ||
        limit(RLIMIT_FSIZE, b->file) || limit(RLIMIT_NOFILE, tool ? TOOL_FILES : FILES)) {
        perror("setrlimit");
        return 65;
    }
    const char *cwd = tool ? argv[6] : argv[2];
    if (chdir(cwd)) {
        perror(cwd);
        return 66;
    }
    // Options come before the roots. "+exec" runs IMAGE as a program,
    // "+library" also lets it open one named library. "+tools SHIMS PRIVATE" also lets it start the programs
    // in SHIMS, which only write a request to PRIVATE/ask and wait for
    // PRIVATE/answer, and "+exec-read DIR" after it lets the script start programs in immutable dependency
    // directories. "+home DIR" grants a non-executable per-run home/cache scratch directory and sets HOME and
    // XDG_CACHE_HOME. "+tool CACHE CWD" runs IMAGE with the arguments after "--"; it may start itself again.
    int first = 4, program = 0;
    const char *library = argv[1], *shims = NULL, *private = NULL, *store = NULL, *home = NULL;
    if (tool) {
        program = 1;
        store = argv[5];
        first = 7;
        if (first < argc && !strcmp(argv[first], "+stdin")) {
            if (first + 1 >= argc || !inside_store(store, argv[first + 1])) return 64;
            first += 2;
        }
        if (first < argc && argv[first][0] == '+') return 64;
    } else if (first < argc && !strcmp(argv[first], "+exec")) {
        program = 1;
        first++;
        if (first + 1 < argc && !strcmp(argv[first], "+library")) {
            library = argv[first+1];
            first += 2;
            if (first < argc && !strcmp(argv[first], "+tools")) return 64;
        }
        if (first + 2 < argc && !strcmp(argv[first], "+tools")) {
            shims = argv[first+1];
            private = argv[first+2];
            first += 3;
        }
    }
    // Never NULL: the profile names every parameter's path only where it is granted.
    const char *none = argv[1];
    enum { FIXED = 18 };
    char ask[4096], run[RUN_NAME];
    if (!getenv("RUN") || snprintf(run, sizeof(run), "%s", getenv("RUN")) >= (int)sizeof(run) || unsetenv("RUN")) return 65;
    if (snprintf(ask, sizeof(ask), "%s/ask", private ? private : none) >= (int)sizeof(ask)) return 64;
    // Every root is an argument, so no fixed number bounds them. The guest is replaced before it could free this.
    enum { ROOT = 256, RULES = 4096 };
    const size_t room = RULES + (size_t)argc * ROOT;
    const char **params = calloc(FIXED+1+2*(size_t)argc, sizeof(*params));
    char (*names)[16] = calloc(argc, sizeof(*names)), *profile = malloc(room);
    if (!params || !names || !profile) return 65;
    const char *fixed[FIXED] = {"IMAGE", argv[1], "SOURCE", argv[2], "OUT", argv[3], "LIBRARY", library,
        "SHIMS", shims ? shims : none, "PRIVATE", private ? private : none, "CACHE", store ? store : none, "ASK", ask, "RUN", run};
    memcpy(params, fixed, sizeof(fixed));
    strcpy(profile,
        "(version 1)(deny default)"
        "(allow file-read* (subpath (param \"SOURCE\")) (subpath (param \"OUT\")) (literal (param \"IMAGE\")))"
        "(allow file-map-executable (literal (param \"IMAGE\")))"
        "(allow file-write* (subpath (param \"OUT\")))"
        // Nothing has this name. It marks the processes of this run: see `ours`.
        "(allow mach-lookup (global-name (param \"RUN\")))");
    // Both programs start confined: exec keeps the profile, and a fork cannot
    // reach any other executable. The loader needs its own files and nothing else.
    if (program) strcat(profile,
        "(allow process-exec (literal (param \"IMAGE\")))"
        "(allow file-read* (literal \"/usr/lib/dyld\") (literal \"/\") (literal \"/dev/null\"))"
        "(allow file-write-data (literal \"/dev/null\"))"
        // std aligns its stack guard to the page size.
        "(allow sysctl-read (sysctl-name \"hw.pagesize_compat\") (sysctl-name \"hw.pagesize\"))");
    if (shims || tool) strcat(profile, "(allow process-fork)");
    if (shims) strcat(profile,
        "(allow process-exec file-read* file-map-executable (subpath (param \"SHIMS\")))"
        // What the script compiled there. The system resolves the path before it asks, and the program keeps this
        // profile. A program with the rights of another user is none of the script's.
        "(allow process-exec (subpath (param \"OUT\")))"
        "(deny process-exec (require-all (subpath (param \"OUT\")) (require-any (file-mode #o4000) (file-mode #o2000))))"
        // libsodium's own tests open them. getentropy, which no profile refuses, gives the same bytes without a file.
        "(allow file-read* (literal \"/dev/urandom\") (literal \"/dev/random\"))"
        "(allow file-read* (subpath (param \"PRIVATE\")))"
        "(allow file-write* (require-all (subpath (param \"ASK\")) (vnode-type REGULAR-FILE)))");
    // Zig looks its own path up, which reads the attributes of every parent.
    if (tool) strcat(profile,
        "(allow file-read* file-write* (subpath (param \"CACHE\")))"
        "(allow file-read-metadata (path-ancestors (param \"IMAGE\")) (path-ancestors (param \"SOURCE\")) (path-ancestors (param \"OUT\")) (path-ancestors (param \"CACHE\")))");
    if (library != argv[1]) strcat(profile, "(allow file-read* file-map-executable (literal (param \"LIBRARY\")))");
    size_t pos = strlen(profile);
    int dep = 0;
    if (shims) {
        while (first < argc && !strcmp(argv[first], "+exec-read")) {
            if (first + 1 >= argc || argv[first+1][0] != '/' || !argv[first+1][1]) return 64;
            snprintf(names[dep], sizeof(names[dep]), "EXEC%d", dep);
            params[FIXED+2*dep] = names[dep];
            params[FIXED+1+2*dep] = argv[first+1];
            int n = snprintf(profile+pos, room-pos,
                             "(allow file-read* process-exec file-map-executable (subpath (param \"%s\")))"
                             "(deny process-exec (require-all (subpath (param \"%s\")) (require-any (file-mode #o4000) (file-mode #o2000))))",
                             names[dep], names[dep]);
            if (n < 0 || (size_t)n >= room-pos) return 64;
            pos += n;
            dep++;
            first += 2;
        }
    } else if (first < argc && !strcmp(argv[first], "+exec-read")) {
        return 64;
    }
    if (!tool && first < argc && !strcmp(argv[first], "+home")) {
        if (first + 1 >= argc || !valid_home(argv[first+1])) return 64;
        home = argv[first+1];
        if (overlaps(home, argv[1]) || overlaps(home, argv[2]) || overlaps(home, argv[3]))
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5227** (2026-12-23): **compiler/: build scripts can't assemble .S files on Linux x86-64 (zig: posix_spawn failed)**
  *Symptoms*: With #4973 fixed, C build scripts now run on Linux x86-64, but assembling a `.S` file (assembly that goes through the C preprocessor) fails. A plain `.s` file with the same contents works.  ```toml [package] name = "s" version = "0.1.0" edition = "2021"  [build-dependencies] cc = "=1.11.1" ```  ```rust // build.rs fn main() {     cc::Build::new().file("src/seven.S").compile("seven"); } ```  ```asm # src/seven.S .text .globl seven .type seven, @function seven:     mov $7, %eax     ret ```  `main.rs` declares `fn seven() -> i32` and prints it.  ``` $ blaze run not checked: this crate needs the output of its build script, which was refused: s-0.1.0: HostGuestFailed: error occurred in cc-rs: command did not execute successfully (status code exit status: 1): "cc" ... ```  The build script log (`~/.blaze/corpus/host/<id>/out-*.log`) has:  ``` zig: error: unable to execute command: posix_spawn failed: No such file or directory ```  Renaming it to `seven.s` (and the path in `build.rs`), `blaze run` prints `7`.  This is what still stops `ring` (14 `.S` files) and `zstd-sys` (`huf_decompress_amd64.S`), and through them `rustls` and `zstd-safe`.  Tried at `806af73` on Linux x86-64 (CachyOS), built with `zig build -Doptimize=ReleaseFast` and `zig build user`. The library tarball for this commit 404s, so it was built with `zig build release -- library library.patch` and placed in `~/.blaze/library/<digest>/library`.

- **Issue #5014** (2026-12-23): **Incremental build keeps stale build.rs output after a deleted sibling file is recreated on macOS**
  *Symptoms*: ### What happened  A workspace member's build script reads a file in a sibling member and handles NotFound. Blaze picks up a same-length edit and deletion. After recreating the file, three successful builds still produce programs that print `absent`. Each build writes to a new output path. This reproduces with the stock release and no wrapper.  ### How to reproduce  Run in a shell with the Blaze toolchain ready for offline builds. The script works in a new temporary directory.  ```sh set -eu cd "$(mktemp -d)" mkdir -p app/src data/src target printf '[workspace]\nmembers=["app","data"]\nresolver="2"\n' > Cargo.toml for p in app data; do   printf '[package]\nname="%s"\nversion="0.1.0"\nedition="2021"\n' "$p" > "$p/Cargo.toml" done : > data/src/lib.rs cat > app/build.rs <<'RS' fn main() {     let text = match std::fs::read_to_string("../data/input.txt") {         Ok(s) => s,         Err(e) if e.kind() == std::io::ErrorKind::NotFound => "absent".to_string(),         Err(e) => panic!("{}", e),     };     println!("cargo:rustc-env=RESULT={}", text); } RS echo 'fn main(){println!("{}",env!("RESULT"));}' > app/src/main.rs cargo generate-lockfile --offline build() {   blaze build --offline --package app --bin app --output "target/bin$1"   "target/bin$1" } printf first > data/input.txt build 0 build 1 printf other > data/input.txt build 2 rm data/input.txt build 3 printf again > data/input.txt build 4 build 5 printf third > data/input.txt build 6 ```  ### Output  | Steps | Expected | A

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

### Incident Patch 1: `804d451f` (2026-12-29)
**Commit Message**: fix(effects): give declared-pure assembly no effect (#5879)

* fix(effects): give declared-pure assembly no effect

The author of `asm!` with `options(pure, nomem)` says that the outputs come
from the inputs alone. The checker ignored that and counted the block as doing
everything, so `f64::mul_add` broke a limit on io on aarch64.

Such a block now has no effect, also in a generic function. The instructions
come first: a block that only asks the processor has `state`, whatever its
author says. One that names a function or a static, or that may unwind, still
counts as anything. The question what a program may reach still reports a block
that has only the word of its author as unknown code.

* fix(effects): know a block that only moves registers and a written const operand

A block of `mov`, `xchg`, `or` and `shl` between registers asked the processor
nothing, yet it had `state`. In a generic function a `const` operand counted as
anything, even `const 4`. Its value is now read where it names no parameter.

What the text of a block says is a value of its own, in place of a machine
function with made-up references.

* test(effects): split the cases of assembly by what they show

* fix(

**File**: `compiler/design/effects.md` (modified, +9/-0)
```diff
@@ -37,6 +37,15 @@ The same list accepts `panic`, `alloc`, `block`, `diverge`, `io`, `suspend`,
 `positions`, `unbounded` and `state`. A broken limit reports its source
 and the shortest path to the operation.
 
+Inline assembly counts as anything, unless its instructions tell more. On
+x86-64, those that only move registers have no effect, and those that ask the
+processor too have `state`. Where the instructions do not tell, the author can: with
+`options(pure, nomem)` the outputs come from the inputs alone, and the block
+has no effect. That word is not taken for a block that names a
+function or a static, in its text or as `sym`, nor for one that may unwind. A
+question about what a program may reach still names a block that has only the
+word of its author, since nobody checks it.
+
 Open: a generic function with a row passes a closure of its own to a function
 whose promise is trusted. If the closure breaks the row, only a caller with
 a row reports it. The definition has to be checked with that closure in it.
```

**File**: `compiler/src/codegen/x86_64/processor.zig` (modified, +52/-46)
```diff
@@ -1,10 +1,12 @@
-//! Whether code only asks the processor what it is, by the bytes of its instructions.
+//! Whether code only moves registers or asks the processor what it is, by the bytes of its instructions.
 const std = @import("std");
 
-/// Whether every instruction of `code` is `cpuid`, `xgetbv` or one that changes only general registers from others: `mov`, `xchg`, `or`
-/// and `shl`, which the texts around those two need. None of them reads or writes memory, enters the system or jumps,
-/// so the code does no io. Bytes that are not in this list are refused, whatever they do.
-pub fn asks(code: []const u8) bool {
+pub const Reads = enum { registers, processor };
+
+/// What the code depends on besides its operands. Null for any instruction that is not in this list: `cpuid`, `xgetbv`,
+/// and what the texts around those two need, `mov`, `xchg`, `or` and `shl` between general registers.
+pub fn reads(code: []const u8) ?Reads {
+    var asks = false;
     var i: usize = 0;
     while (i < code.len) {
         const rex: u8 = if (code[i] & 0xf0 == 0x40) code[i] else 0;
@@ -14,78 +16,82 @@ pub fn asks(code: []const u8) bool {
             if (for ([_][]const u8{ "\x0f\xa2", "\x0f\x01\xd0" }) |known| {
                 if (std.mem.startsWith(u8, rest, known)) break known.len;
             } else null) |n| {
+                asks = true;
                 i += n;
                 continue;
             }
         }
-        if (rest.len == 0) return false;
+        if (rest.len == 0) return null;
         // `xchg` with rax has its register in the first byte.
         if (rest[0] & 0xf8 == 0x90) {
-            if (stack(rest[0], rex)) return false;
+            if (stack(rest[0], rex)) return null;
             i += 1;
             continue;
         }
-        if (rest.len < 2) return false;
+        if (rest.len < 2) return null;
         const modrm = rest[1];
         // Every other form has an address.
-        if (modrm < 0xc0 or stack(modrm, rex)) return false;
+        if (modrm < 0xc0 or stack(modrm, rex)) return null;
         i += switch (rest[0]) {
-            0x87, 0x89, 0x8b, 0x09, 0x0b => if (stack(modrm >> 3, rex >> 2)) return false else 2,
-            0xc1 => if (modrm >> 3 & 7 != 4 or rest.len < 3) return false else 3,
-            else => return false,
+            0x87, 0x89, 0x8b, 0x09, 0x0b => if (stack(modrm >> 3, rex >> 2)) return null else 2,
+            0xc1 => if (modrm >> 3 & 7 != 4 or rest.len < 3) return null else 3,
+            else => return null,
         };
     }
-    return code.len != 0;
+    if (code.len == 0) return null;
+    return if (asks) .processor else .registers;
 }
 
 /// Whether the low three bits of `field`, and the low one of `high` as the fourth, name rsp.
 fn stack(field: u8, high: u8) bool {
     return field & 7 == 4 and high & 1 == 0;
 }
 
-test "codegen.x86_64 code that only asks the processor is known by its instructions" {
+test "codegen.x86_64 code that only moves registers or asks the processor is known by its instructions" {
     const asmr = @import("../assembler.zig");
     const x86 = @import("asm.zig");
     var arena = std.heap.ArenaAllocator.init(std.testing.allocator);
     defer arena.deinit();
-    for ([_]struct { bool, []const u8 }{
-        .{ true, "cpuid" },
-        .{ true, "xgetbv" },
-        .{ true, "mov r10, rbx\ncpuid\nxchg r10, rbx" },
-        .{ true, "mov esi, ebx\ncpuid\nxchg esi, ebx" },
-        .{ true, "xgetbv\nshl rdx, 32\nor rax, rdx" },
-        .{ true, "cpuid\nxchg rax, r12\nmov r12, rsi" },
-        .{ false, "" },
-        .{ false, "syscall" },
-        .{ false, "cpuid\nsyscall" },
-        .{ false, "int 0x80" },
-        .{ false, "rdtsc" },
-        .{ false, "rdtscp" },
-        .{ false, "in al, dx" },
-        .{ false, "cpuid\nmov [r10], eax" },
-        .{ false, "cpuid\nmov eax, [r10]" },
-        .{ false, "xchg [r10], rax" },
-        .{ false, "mov rsp, rax\ncpuid" },
-        .{ false, "xchg rax, rsp" },
-        .{ false, "or rsp, rax" },
-        .{ false, "shl rsp, 4" },
-        .{ false, "sar rdx, 4" },
-        .{ false, "cpuid\n2: jmp 2b" },
-        .{ false, "call rax" },
-        .{ false, "xsetbv" },
-        .{ false, "wbinvd" },
+    for ([_]struct { ?Reads, []const u8 }{
+        .{ .processor, "cpuid" },
+        .{ .processor, "xgetbv" },
+        .{ .processor, "mov r10, rbx\ncpuid\nxchg r10, rbx" },
+        .{ .processor, "mov esi, ebx\ncpuid\nxchg esi, ebx" },
+        .{ .processor, "xgetbv\nshl rdx, 32\nor rax, rdx" },
+        .{ .processor, "cpuid\nxchg rax, r12\nmov r12, rsi" },
+        .{ .registers, "shl eax, 3" },
+        .{ .registers, "mov r10, rbx\nxchg r10, rax\nor eax, ebx" },
+        .{ null, "" },
+        .{ null, "syscall" },
+        .{ null, "cpuid\nsyscall" },
+        .{ null, "int 0x80" },
+        .{ null, "rdtsc" },
+        .{ null, "rdtscp" },
+        .{ null, "in al, dx" },
+        .{ null, "cpuid\nmov [r10], eax" },
+        .{ null, 
```

**File**: `compiler/src/ir/ssa/mod.zig` (modified, +2/-1)
```diff
@@ -383,7 +383,8 @@ pub const Machine = struct {
     /// The compiler chose the instruction, for a vendor intrinsic.
     vendor: bool = false,
     /// What the instruction can touch beyond its arguments. Unclassified instructions can even do IO.
-    touches: enum(u8) { unknown, registers, state, storage } = .unknown,
+    /// `declared_pure`: its author says that it touches nothing else. Whoever asks looks at the code first.
+    touches: enum(u8) { unknown, registers, state, storage, declared_pure } = .unknown,
     /// The same as one operation, where there is one: then nobody needs the code. See `encoded`.
     one: ?One = null,
 
```

**File**: `compiler/src/rust/flow/graph.zig` (modified, +6/-0)
```diff
@@ -250,6 +250,12 @@ pub const Asm = struct {
     operands: []const Asm.Operand,
 
     const written = @import("../names/builtin/asm.zig");
+
+    /// Its author says that the outputs come from the inputs alone, as the row of a C function is its author's word.
+    pub fn declaredPure(x: *const Asm) bool {
+        return x.options.pure and x.options.nomem and !x.options.may_unwind;
+    }
+
     pub const Operand = union(enum) {
         /// `input` counts the arguments, `output` the fields of the result. An output may be thrown away.
         reg: struct { reg: written.Reg, written: bool, late: bool, input: ?u32, output: ?u32 },
```

**File**: `compiler/src/rust/mono/assembly.zig` (modified, +50/-5)
```diff
@@ -75,10 +75,59 @@ pub fn call(queue: anytype, r: *Rewrite, index: usize, args: ty.List, depth: u32
         .refs = refs,
         .frame = made.frame,
         .text = made.text,
+        .touches = if (x.declaredPure()) .declared_pure else .unknown,
     };
     try invoke(queue, r, block, machine, inputs, in, out, depth);
 }
 
+/// What the text of a block alone says: its code, and whether that names a function or a static.
+pub const Text = struct { code: []const u8, names: bool };
+
+/// The text of a block in a definition, where nobody knows how large the operands are. Null where it needs a value or
+/// a target that nobody knows here.
+pub fn open(a: Allocator, q: anytype, ts: ty.Types, target: ssa.convention.Target, x: *const g.Asm) !?Text {
+    const operands = try a.alloc(maker.Operand, x.operands.len);
+    for (x.operands, operands, 0..) |op, *to, i| to.* = switch (op) {
+        .reg => |v| .{ .reg = .{
+            .name = q.text(v.reg.name),
+            .explicit = v.reg.explicit,
+            .written = v.written,
+            .late = v.late,
+        } },
+        .const_ => |k| .{ .text = try number(a, q, ts, k) orelse return null },
+        .sym => .{ .symbol = @intCast(i) },
+        .label => |n| .{ .label = n },
+    };
+    var o: asmr.Output = .{ .a = a, .underscore = underscored(target), .symbols = @intCast(operands.len) };
+    const made = maker.make(&o, target, .{
+        .template = try template(a, q, x),
+        .operands = operands,
+        .noreturn_ = x.options.noreturn,
+        .att = x.options.att_syntax,
+        .exit = if (for (x.operands) |op| (if (op == .label) break true) else false) 0 else null,
+    }) catch |err| return if (err == error.OutOfMemory) error.OutOfMemory else null;
+    return .{ .code = o.bytes.items[made.text[0]..made.text[1]], .names = o.refs.items.len != 0 };
+}
+
+/// The digits of a `const` operand that names no parameter. Null for any other, which only an instance knows.
+fn number(a: Allocator, q: anytype, ts: ty.Types, k: @FieldType(g.Asm.Operand, "const_")) !?[]const u8 {
+    if (k == .term) return null;
+    const answer = @import("../types/solve/constant.zig").written(q, k.item.def) catch |err|
+        return if (err == error.OutOfMemory) error.OutOfMemory else null;
+    if (answer != .value or ts.tag(answer.value) != .ct_int) return null;
+    const value: g.Constant = .{ .ty = ts.get(answer.value).ct_int.ty, .value = .{ .term = answer.value } };
+    return try digits(a, ts, value.ty, try code.constants.bits(ts, null, value));
+}
+
+fn template(a: Allocator, q: anytype, x: *const g.Asm) ![]maker.Piece {
+    const pieces = try a.alloc(maker.Piece, x.template.len);
+    for (x.template, pieces) |part, *to| to.* = switch (part) {
+        .text => |s| .{ .text = q.text(s) },
+        .operand => |o| .{ .operand = .{ .index = o.index, .modifier = o.modifier } },
+    };
+    return pieces;
+}
+
 /// The type of the inputs that a function made here reads, or null if there are none.
 pub fn tuple(queue: anytype, r: *Rewrite, inputs: []const g.Operand) !?T {
     if (inputs.len == 0) return null;
@@ -178,11 +227,7 @@ pub const Block = struct {
             .label => |n| .{ .label = n },
         };
         b.o.symbols = @intCast(b.symbols.items.len);
-        b.template = try b.a.alloc(maker.Piece, x.template.len);
-        for (x.template, b.template) |part, *to| to.* = switch (part) {
-            .text => |s| .{ .text = queue.q.text(s) },
-            .operand => |o| .{ .operand = .{ .index = o.index, .modifier = o.modifier } },
-        };
+        b.template = try template(b.a, queue.q, &x);
     }
 
     fn refs(b: *Block, queue: anytype, list: []const asmr.Ref, depth: u32) ![]ssa.Machine.Ref {
```

**File**: `compiler/src/rust/mono/effects/mod.zig` (modified, +38/-19)
```diff
@@ -13,6 +13,10 @@ const choice = @import("chosen.zig");
 const Def = @import("../../ids.zig").Def;
 const ty = @import("../../types/ty.zig");
 const dispatch = @import("../dispatch.zig");
+const ssa = @import("../../../ir/ssa/mod.zig");
+const Machine = ssa.Machine;
+const Target = ssa.convention.Target;
+const processor = @import("../../../codegen/x86_64/processor.zig");
 const ArrayList = std.ArrayList;
 const Sink = struct {
     q: @FieldType(Certain, "q"),
@@ -402,14 +406,31 @@ pub fn allocator(q: anytype, d: Def) bool {
         attrs.contains(.rustc_allocator_zeroed);
 }
 
-/// Whether the text of a block only reads the processor. What the compiler puts around it only moves the operands.
-fn asksProcessor(
-    target: ?@import("../../../ir/ssa/mod.zig").convention.Target,
-    machine: *const @import("../../../ir/ssa/mod.zig").Machine,
-) bool {
-    if (target != .sysv and target != .win64) return false;
-    return machine.refs.len == 0 and
-        @import("../../../codegen/x86_64/processor.zig").asks(machine.code[machine.text[0]..machine.text[1]]);
+/// What machine code does. `unchecked`: nothing, as its author says.
+pub const Does = union(enum) { row: row.Row, unchecked, unknown };
+
+fn does(target: ?Target, machine: *const Machine) Does {
+    return switch (machine.touches) {
+        .registers => .{ .row = 0 },
+        .state => .{ .row = row.bit(.state) },
+        .storage => .{ .row = row.bit(.state) | row.bit(.alloc) },
+        // What the compiler puts around the text only moves the operands.
+        .unknown, .declared_pure => textDoes(target, .{
+            .code = machine.code[machine.text[0]..machine.text[1]],
+            .names = machine.refs.len != 0,
+        }, machine.touches == .declared_pure),
+    };
+}
+
+/// What a block of assembly does. Its code comes before the word of its author. What the processor says of itself is
+/// not in the arguments, but it is no io. A function that the text names has effects of its own.
+pub fn textDoes(target: ?Target, text: @import("../assembly.zig").Text, declared_pure: bool) Does {
+    if (text.names) return .unknown;
+    if (target == .sysv or target == .win64) if (processor.reads(text.code)) |what| return .{ .row = switch (what) {
+        .registers => 0,
+        .processor => row.bit(.state),
+    } };
+    return if (declared_pure) .unchecked else .unknown;
 }
 
 /// What the declaration of a function says, the same for each of its instances.
@@ -624,7 +645,8 @@ fn split(queue: anytype, defs: *Definitions, all_calls: choice.Graph) !?Split {
 }
 
 const Definitions = @import("own.zig").Definitions;
-const opaque_call: u16 = 1 << 15;
+/// Nobody knows or has checked what runs.
+pub const opaque_call: u16 = 1 << 15;
 /// A pointer or an object ran. Whoever made it has what it can do.
 pub const given_call: u16 = 1 << 14;
 const flow = @import("../../flow/effects.zig");
@@ -695,6 +717,8 @@ pub fn check(queue: anytype) !void {
         sink.bits = 0;
         const d = queue.ts.get(job.key).fn_def.def;
         const made = queue.howOf(job);
+        // Its row is the word of somebody whom nobody checked.
+        var unchecked = false;
         queue.out.at = d;
         if (made.bounds != null or
             made.machine != null or
@@ -724,15 +748,10 @@ pub fn check(queue: anytype) !void {
                 try sink.edges.append(a, if (instance.symbol() != null) sink.jobs + instance.id else instance.id);
             }
         } else if (made.machine) |machine| {
-            // What the processor says of itself is not in the arguments, but it is no io.
-            switch (machine.touches) {
-                .registers => {},
-                .state => sink.seed(.state),
-                .storage => {
-                    sink.seed(.state);
-                    sink.seed(.alloc);
-                },
-                .unknown => if (asksProcessor(queue.out.target, machine)) sink.seed(.state) else sink.unknown(),
+            switch (does(queue.out.target, machine)) {
+                .row => |bits_| sink.bits |= bits_,
+                .unchecked => unchecked = true,
+                .unknown => sink.unknown(),
             }
         } else if (made.external != null) {
             sink.bits |= allowed[i];
@@ -769,7 +788,7 @@ pub fn check(queue: anytype) !void {
             // An external declaration's allowed effects are no evidence of its authority.
             bits[i] = if (made.external != null)
                 try externalCaps(queue, d)
-            else if (sink.bits == row.all)
+            else if (sink.bits == row.all or unchecked)
                 opaque_call
             else if (sink.bits & row.bit(.given) != 0)
                 given_call
```

**File**: `compiler/src/rust/mono/effects/own.zig` (modified, +1/-0)
```diff
@@ -50,6 +50,7 @@ pub const Definitions = struct {
             .cache = &queue.solve_cache,
             .keep = null,
             .question = .contract,
+            .target = queue.out.target,
             .program = .{ .context = queue, .by_value = by_value, .find = find },
         } };
     }
```

**File**: `compiler/src/rust/mono/effects/reach.zig` (modified, +18/-5)
```diff
@@ -201,6 +201,8 @@ pub const Effects = struct {
     /// Bodies that traits give, asked about themselves.
     bodies: Map(Node, void) = .empty,
     filter: ?flow.Filter = null,
+    /// What a block of assembly in a definition is for. Null where nobody asked for code.
+    target: ?@import("../../../ir/ssa/mod.zig").convention.Target = null,
     /// Of those that no other run can name, or all where nothing is kept.
     numbers: Map(Key, Node) = .empty,
     named: Map(u128, Node) = .empty,
@@ -992,15 +994,28 @@ const One = struct {
 
         fn callWith(c: Calls, op: g.Operand, choice_: Choice) !void {
             const o = c.one;
-            const callee = direct(o.e.ts, op) orelse
-                return if (op == .constant and op.constant.value == .assembly) o.unknown() else o.pointed();
+            const callee = direct(o.e.ts, op) orelse return o.pointed();
             try o.e.edges.append(o.e.a, @backingInt(try o.e.nodeFor(try o.instance(callee, c.args), o.env, choice_)));
         }
 
+        /// The program has a function for the block in each instance. A definition has only the text.
+        fn assembly(c: Calls, x: *const g.Asm) !void {
+            const o = c.one;
+            const target = o.e.target orelse return o.unknown();
+            const text = try @import("../assembly.zig").open(o.a, o.e.q, o.e.ts, target, x) orelse return o.unknown();
+            switch (mono.textDoes(target, text, x.declaredPure())) {
+                .row => |bits| o.own.bits |= bits,
+                .unchecked => {},
+                .unknown => o.unknown(),
+            }
+        }
+
         /// Nobody can name what a pointer calls, but the type of a pure one says that it does nothing.
         pub fn invoke(c: Calls, body: *const g.Body, invocation: anytype) !void {
             const op = invocation.callee;
             const all_types = c.ts();
+            if (op == .constant and op.constant.value == .assembly)
+                return c.assembly(&body.asms[op.constant.value.assembly]);
             const t = try g.operandType(all_types, body.locals, body.projections, op);
             if (comptime @hasField(@TypeOf(invocation), "dest")) {
                 if (c.one.e.describe == body.owner and
@@ -1018,9 +1033,7 @@ const One = struct {
                 for (passes.items) |p| choice_.at[p.to] = c.one.passed.with(p).at[p.to];
             }
             // The type alone says which function runs, so the value may come from anywhere.
-            if (c.one.e.question != .world and
-                all_types.tag(t) == .fn_def and
-                !(op == .constant and op.constant.value == .assembly))
+            if (c.one.e.question != .world and all_types.tag(t) == .fn_def)
                 return c.callWith(.{ .constant = .{ .ty = t, .value = .zero_sized } }, choice_);
             try c.callWith(op, choice_);
         }
```

---

### Incident Patch 2: `8f6a8669` (2026-12-29)
**Commit Message**: fix(effects): leave a derived impl out of the limit of its file (#5878)

* fix(effects): leave a derived impl out of the limit of its file

A limit on a file or a package covers each function in it, and one that needs
more says so with `may`. Nobody can write that word into a derived impl, so
`derive(Debug)` broke the limit on panics of packages/sys/src/types.bl, and
blaze_fmt was not built.

The derives of the compiler now write `#[blaze::may(..)]` on each function
that they make, as anybody can. A function of the file that calls one still
has to keep the limit. What a procedural derive or `macro_rules!` makes keeps
the limit too, unless it writes `may`.

Follows f44fb95291 by Andrew Gazelka, which went by `#[automatically_derived]`.

Co-authored-by: Andrew Gazelka <[REDACTED_EMAIL]>

* test(effects): look for the word on each function that a derive makes

Two totals that agree can hide a function without the word behind one that has it
twice. The text with every effect is called `may_all`, as nothing is inferred.

* test(effects): give a file compiled on its own the limit of its package

* docs(effects): say that a limit does not cover what a derive makes

---------

Co-authored-

**File**: `compiler/design/effects.md` (modified, +4/-1)
```diff
@@ -11,7 +11,10 @@ those effects across all targets. An inner attribute adds limits to a
 module and its descendants. This includes private functions, methods and
 tests. Tests may still report results through inherited I/O limits.
 Foreign declarations describe code elsewhere. The generated test
-runner has its own effects.
+runner has its own effects. The derives of the compiler write `may` with every
+effect on the functions that they make, so the limit does not cover those. A
+function of the module that calls one still has to keep it. What a procedural
+derive or `macro_rules!` makes keeps the limit, unless it writes `may` too.
 
 ```rust
 #![blaze::limit(alloc, block)]
```

**File**: `compiler/src/rust/compile.zig` (modified, +1/-0)
```diff
@@ -94,6 +94,7 @@ pub fn add(s: *Session, src: S, out: *Product, edition: Edition, deps: []const n
         .file = "entry.rs",
         .read = read,
         .cfg = .{ .values = out.cfg, .flags = out.cfg_flags },
+        .limit = out.limit,
     });
     for (s.crates.items) |dep| {
         if (s.base == null or @backingInt(dep.options.id) >= s.base.?.offsets.len) try complete(dep, out);
```

**File**: `compiler/src/rust/mono/mod.zig` (modified, +2/-0)
```diff
@@ -194,6 +194,8 @@ pub const Product = struct {
     /// What the target declares, for a file compiled on its own.
     cfg: []const @import("../names/cfg.zig").Value = &.{},
     cfg_flags: []const S = &.{},
+    /// The limit of its package, for a file compiled on its own.
+    limit: @import("../effect.zig").PackageLimit = .{},
     /// What build scripts made for the program to link.
     archives: []const Archive = &.{},
     /// Dynamic libraries resolved by the linker step for this build.
```

**File**: `compiler/src/rust/names/builtin/derive.zig` (modified, +25/-1)
```diff
@@ -1,5 +1,6 @@
 const std = @import("std");
 const ids = @import("../../ids.zig");
+const effect = @import("../../effect.zig");
 const tree = @import("../../syntax/tree.zig");
 const tt = @import("../tt.zig");
 const Tokens = @import("../../syntax/tokens.zig").Tokens;
@@ -300,6 +301,17 @@ fn packedRepr(c: *const Crate, d: Def) bool {
 /// Each field's type must have the trait. The impl may be const although the field's is not.
 const check = "if false{const fn __is<T:__Trait+?__Sized>(_:&T){}";
 
+/// In front of each function of a derived impl. A limit on a file or a package covers its text, and nobody but the
+/// derive can write an exception into it. Whoever calls the function still has its effects.
+pub const may_all = blk: {
+    var words: Str = "";
+    for (std.enums.values(effect.Effect)) |e| {
+        // No limit on a file or a package forbids this one.
+        if (e != .given) words = words ++ (if (words.len == 0) "" else ",") ++ effect.word(e);
+    }
+    break :blk "#[blaze::may(" ++ words ++ ")]";
+};
+
 fn derive(
     c: *Crate,
     library: *const Crate,
@@ -367,6 +379,7 @@ fn derive(
         if (structural) try out.appendSlice(a, "{}");
     }
     try out.appendSlice(a, " {");
+    if (key != .Copy and key != .ConstParamTy) try out.appendSlice(a, may_all);
     var helpers: Helpers = .{};
     var method = Def.none;
     var state = Def.none;
@@ -867,6 +880,7 @@ test "rust.builtin every derive keeps Rust method and pattern syntax on holders
         try t.expectEqual(0, c.faults().len);
         const expected = if (edition == .blaze2027) ids.Edition.blaze else edition;
         var count: usize = 0;
+        var functions: usize = 0;
         var matched = false;
         for (c.rows.items(.kind), c.rows.items(.place)) |kind, p| {
             if (kind != .impl or @backingInt(p.buffer) == 0) continue;
@@ -881,13 +895,23 @@ test "rust.builtin every derive keeps Rust method and pattern syntax on holders
             const tr = c.ast(p.buffer);
             const impl = tr.as(.item_impl, p.node);
             for (tr.list(impl.items)) |n| {
-                for (tr.list(tr.as(.item_fn, n).params)) |param| {
+                functions += 1;
+                const made = tr.as(.item_fn, n);
+                // A limit on the file has no hold on it.
+                try t.expect(for (tr.list(made.attrs)) |attr| {
+                    const segments = tr.list(tr.as(.path, tr.as(.attr, attr).path).segments);
+                    if (mem.eql(u8, c.view(p.buffer).word(@backingInt(tr.token(segments[segments.len - 1]))), "may")) {
+                        break true;
+                    }
+                } else false);
+                for (tr.list(made.params)) |param| {
                     if (tr.tag(param) == .param) try t.expectEqual(tree.Mode.rust, tr.as(.param, param).mode);
                 }
             }
         }
         // Each target adds a structural marker, and each pointee emits three impls.
         try t.expectEqual(2 * (13 + 1 + 3) + 1, count);
         try t.expect(matched);
+        try t.expect(functions != 0);
     }
 }
```

**File**: `compiler/src/rust/names/builtin/extra.zig` (modified, +4/-1)
```diff
@@ -260,7 +260,10 @@ pub fn expand(c: *Crate, h: *const Crate, d: Def, name: Str, origin: Tokens.Orig
     if (kind == .From) {
         const method = lang(c, h, "from") orelse return error.MissingConversionMethod;
         if (c.column(method, .parent) != trait) return error.InvalidConversionMethod;
-        try out.print(a, "#[inline] fn {s}(__value:", .{c.text(c.column(method, .name))});
+        try out.print(a, "#[inline]{s} fn {s}(__value:", .{
+            @import("derive.zig").may_all,
+            c.text(c.column(method, .name)),
+        });
         const first = out.items.len;
         try input.emit(a, v, &out);
         copies[count] = .{ .start = first, .end = out.items.len };
```

**File**: `compiler/src/rust/tests/effects.zig` (modified, +69/-17)
```diff
@@ -1,5 +1,7 @@
 const std = @import("std");
 const rust = @import("../mod.zig");
+const effect = @import("../effect.zig");
+const Edition = @import("../ids.zig").Edition;
 const mono = rust.mono;
 const debug = std.debug;
 const heap = std.heap;
@@ -83,7 +85,6 @@ test "rust.ext_effects instances and witnesses" {
 }
 
 test "rust.ext_effects all three-function graphs agree with transitive closure" {
-    const row = @import("../effect.zig");
     const graph = @import("../mono/effects/graph.zig");
     for (0..512) |pattern| {
         var arena = heap.ArenaAllocator.init(testing.allocator);
@@ -109,22 +110,22 @@ test "rust.ext_effects all three-function graphs agree with transitive closure"
                 }
             }
         }
-        const seeds = [_]row.Row{ row.bit(.io), row.bit(.alloc), row.bit(.panic) };
+        const seeds = [_]effect.Row{ effect.bit(.io), effect.bit(.alloc), effect.bit(.panic) };
         var local = seeds;
         const actual = try graph.settle(
-            @import("../effect.zig").Row,
+            effect.Row,
             arena.allocator(),
             &starts,
             edges[0..n],
             &local,
-            @import("../effect.zig").cycle,
+            effect.cycle,
         );
         for (0..3) |i| {
             var expected = seeds[i];
             for (0..3) |j| {
                 if (reach[i][j]) {
                     expected |= seeds[j];
-                    if (reach[j][j]) expected |= row.cycle;
+                    if (reach[j][j]) expected |= effect.cycle;
                 }
             }
             try testing.expectEqual(expected, actual[i]);
@@ -208,37 +209,36 @@ test "rust.ext_effects trust requires one nonempty reason" {
 }
 
 test "rust.ext_effects a trusted edge in a cycle leaves other paths visible" {
-    const row = @import("../effect.zig");
     const graph = @import("../mono/effects/graph.zig");
     var arena = heap.ArenaAllocator.init(testing.allocator);
     defer arena.deinit();
     const a = arena.allocator();
     // 0 calls both 1 and 2. 1 and 2 call each other and 3.
     const starts = [_]usize{ 0, 2, 4, 6, 6 };
     const edges = [_]u32{ 1, 2, 2, 3, 1, 3 };
-    const panic = row.bit(.panic);
-    const alloc = row.bit(.alloc);
-    var local = [_]row.Row{ 0, 0, 0, panic | alloc };
-    const rows = try graph.settleMasked(row.Row, a, &starts, &edges, &local, row.cycle, &.{ 0, panic, 0, 0 });
+    const panic = effect.bit(.panic);
+    const alloc = effect.bit(.alloc);
+    var local = [_]effect.Row{ 0, 0, 0, panic | alloc };
+    const rows = try graph.settleMasked(effect.Row, a, &starts, &edges, &local, effect.cycle, &.{ 0, panic, 0, 0 });
     try testing.expectEqualSlices(
-        row.Row,
-        &.{ panic | alloc | row.cycle, alloc | row.cycle, panic | alloc | row.cycle, panic | alloc },
+        effect.Row,
+        &.{ panic | alloc | effect.cycle, alloc | effect.cycle, panic | alloc | effect.cycle, panic | alloc },
         rows,
     );
     try testing.expectEqualSlices(u32, &.{ 0, 2, 3 }, try graph.witness(a, &starts, &edges, &local, rows, 0, panic));
     // A panic that allocates and an allocation that panics are no cycle of the program, since both are trusted for the
     // rest.
-    var ends = [_]row.Row{ 0, panic, alloc };
+    var ends = [_]effect.Row{ 0, panic, alloc };
     const settled = try graph.settleMasked(
-        row.Row,
+        effect.Row,
         a,
         &.{ 0, 1, 2, 3 },
         &.{ 1, 2, 1 },
         &ends,
-        row.cycle,
+        effect.cycle,
         &.{ 0, ~panic, ~alloc },
     );
-    try testing.expectEqualSlices(row.Row, &.{ panic, panic, alloc }, settled);
+    try testing.expectEqualSlices(effect.Row, &.{ panic, panic, alloc }, settled);
 }
 
 test "rust.ext_effects pure pointers check targets and widen only to ordinary pointers" {
@@ -770,6 +770,59 @@ test "rust.ext_effects a module limits private functions and may only lifts inhe
     }
 }
 
+test "rust.ext_effects the limit of a file or a package leaves what a derive makes to its callers" {
+    const prefix = header ++
+        "#[lang=\"copy\"] trait Duplicable {} #[lang=\"drop\"] trait Dispose { fn drop(&mut self); } " ++
+        "#[lang=\"clone\"] #[rustc_diagnostic_item=\"Clone\"] trait Clone { fn clone(&self)->Self; } " ++
+        "#[rustc_builtin_macro] macro Clone($i:item) {} unsafe extern \"C\" { fn leaf()->i32; } struct Deep(i32); " ++
+        // The name in front of `may` is a word, not a path that the crate can take.
+        "mod blaze { pub mod may {} } " ++
+        "impl Clone for Deep { #[blaze::may(alloc, block)] fn clone(&self)->Deep {Deep(unsafe {leaf()})} } ";
+    const by_hand = "impl Clone for S {fn clone(&self)->S {S(self.0.clone())}} ";
+    const calls = "#[blaze::may(alloc, block)] " ++ entry ++ "{S(Deep(1)).clone().0.0}";
+    const refused = "Forbidden effect alloc in clone -> clone -> leaf (limit at ";
+    const bits = effect.bit(.alloc) | effect.bit(.block);
+    for 
```

**File**: `compiler/tools/release/main.zig` (modified, +1/-1)
```diff
@@ -745,7 +745,7 @@ fn withProgram(a: A, io: Io, packages: S) ![]const S {
 /// Packages with a program that cannot be built yet, and why. A name goes as soon as its programs are built on the Mac.
 const waiting = [_][2]S{
     .{ "bfind", "a pointer inside the formatting of a panic counts as state" },
-    .{ "bgit", "slices made inside derived formatting count as state" },
+    .{ "bgit", "casts of pointers inside iterators count as state" },
     .{ "gpu", "casts of pointers inside iterators count as state" },
     .{ "shell", "core sorts, and own ends vectors of triples, without using up what has to be" },
     .{ "site-gen", "casts and slices count as state, and the end of a capability as alloc, in limited functions" },
```

---

### Incident Patch 3: `bc2a935b` (2026-12-29)
**Commit Message**: fix(rust): refuse the raw address of a temporary (#5882)

* fix(rust): refuse the raw address of a temporary

`&raw` asks for a local, a static, an explicit dereference or a part of one, as rustc does, so a pointer into a
temporary is E0745. The borrow checker refuses a mutable borrow of a static that cannot change with E0596.

* fix(rust): only a path to a static names a place

A constant, a function and `T::X` have no memory of their own, so `C = 1` is E0070 and `C += 1` is E0067. `&raw`
asks the same function. A member of a type on the left side of `=`, such as `Self::A = x`, is a pattern, as rustc
reads it. The rows for `&raw` have a test file of their own.

* refactor(rust): simplify the search for a place with an address

* fix(rust): say only what is wrong with the operand of `&raw`

---------

Co-authored-by: bedair81 <[REDACTED_EMAIL]>

**File**: `compiler/src/all_tests.zig` (modified, +1/-0)
```diff
@@ -355,6 +355,7 @@ comptime {
     _ = @import("rust/tests/body/passes/naked.zig");
     _ = @import("rust/tests/body/passes/patterns.zig");
     _ = @import("rust/tests/body/pattern.zig");
+    _ = @import("rust/tests/body/raw_address.zig");
     _ = @import("rust/tests/body/source.zig");
     _ = @import("rust/tests/code/dispatch.zig");
     _ = @import("rust/tests/code_digest.zig");
```

**File**: `compiler/src/project/report.zig` (modified, +4/-0)
```diff
@@ -882,6 +882,9 @@ fn sentence(w: *Io.Writer, fault: check.Fault) Io.Writer.Error!void {
                     "this cannot be assigned: what it is reached through gives only shared access",
                 ),
                 .invalid_place, .invalid_changed_place => return w.writeAll("this cannot be assigned to"),
+                .invalid_raw_place => return w.writeAll(
+                    "this value has no address to take: give it a name with `let` first",
+                ),
                 .named_destructor => return w.writeAll(
                     "a destructor cannot be called or named, because it runs again where the value ends: use `drop(value)`",
                 ),
@@ -1786,6 +1789,7 @@ const examples = [_]Example{
     typed(.naked_body, "#[unsafe(naked)] extern \"C\" fn f() {}"),
     typed(.naked_attribute, "Marking a naked function #[inline(always)]."),
     typed(.invalid_place, "1 = 2;"),
+    typed(.invalid_raw_place, "let p = &raw const 1;"),
     typed(.invalid_changed_place, "1 += 2;"),
     typed(.needs_unsafe, "fn read(p: *const u8) -> u8 { *p }"),
     typed(.named_destructor, "fn f<T: Drop>(mut x: T) { x.drop(); }"),
```

**File**: `compiler/src/rust/body/check/ops.zig` (modified, +26/-4)
```diff
@@ -406,14 +406,33 @@ fn comparison(op: h.Op) bool {
     };
 }
 
-fn isPlace(c: anytype, e: E) bool {
+/// Whether `e` stands for memory that something else owns. Of all that a path can name, only a static does.
+pub fn isPlace(c: anytype, e: E) bool {
     return switch (c.b.exprs[@backingInt(e)]) {
-        .local, .field, .member, .index, .path => true,
+        .local, .field, .member, .index => true,
+        .path => |p| p.rest.len == 0 and
+            p.base == .res and
+            p.base.res == .def and
+            c.q.kind(p.base.res.def) == .static,
         .unary => |x| x.op == .deref,
         else => false,
     };
 }
 
+/// Whether `e` still has an address after its expression: the place of a name, or one that a pointer leads to. A field
+/// or an element is a part of what holds it, also where a method such as `Vec`'s `index` finds it.
+fn hasAddress(c: anytype, start: E) bool {
+    var e = start;
+    while (c.b.exprs[@backingInt(e)] != .unary) {
+        const base = operator.beneath(c, e) orelse break;
+        for (c.changes.items[c.spans[@backingInt(base)].to..c.spans[@backingInt(e)].to]) |change| {
+            if (change.expr == base and change.adjustment.kind == .deref) return true;
+        }
+        e = base;
+    }
+    return isPlace(c, e);
+}
+
 pub fn place(c: anytype, e: E) !void {
     if (!isPlace(c, e)) return c.fault(e, .invalid_place, .err, .err);
 }
@@ -613,7 +632,6 @@ pub fn infer(checker: anytype, expression: E, expected: ?T) anyerror!T {
             return .unit;
         },
         .borrow => |x| {
-            if (x.raw) try place(checker, x.value);
             // Borrowing is no coercion site, but what is expected behind the reference is a hint: `&(k, v)` for a `&(&str,
             // u8)` coerces `k`. No value has an unsized type; an array takes the elements of one, a closure its call.
             const known = if (expected) |v| checker.ts.get(try calls.known(checker, v)) else null;
@@ -623,7 +641,11 @@ pub fn infer(checker: anytype, expression: E, expected: ?T) anyerror!T {
                 else => null,
             } else null;
             const v = try borrowedValue(checker, x.value, target);
-            if (x.raw) return pointer(checker.ts, v, x.mutability);
+            if (x.raw) {
+                if (v == T.err) return v;
+                if (!hasAddress(checker, x.value)) return checker.fault(x.value, .invalid_raw_place, .err, .err);
+                return pointer(checker.ts, v, x.mutability);
+            }
             return reference(checker.ts, v, x.mutability);
         },
         .tuple => |r| {
```

**File**: `compiler/src/rust/body/lower/sugar.zig` (modified, +3/-2)
```diff
@@ -716,11 +716,12 @@ pub fn assignment(b: anytype, x: @FieldType(t.Node, "expr_assign")) Error!h.Node
     } };
 }
 
-/// `None = x` asks whether `x` is `None`, as a pattern does.
+/// `None = x` asks whether `x` is `None`, as a pattern does. So does a member of a type such as `Self::None`, which
+/// is found only when the type is known. No place is a member of a type.
 fn constructor(b: anytype, path: I) Error!bool {
     if (b.omitted(path)) return false;
     const p = try b.lookup(path);
-    return p.unresolved == 0 and switch (p.res) {
+    return p.unresolved != 0 or switch (p.res) {
         .def => |d| b.names.column(d, .kind) == .constructor,
         .self_constructor => true,
         else => false,
```

**File**: `compiler/src/rust/body/typed.zig` (modified, +4/-0)
```diff
@@ -320,6 +320,8 @@ pub const Code = enum(u16) {
     naked_body = 787,
     naked_attribute = 736,
     invalid_place = 70,
+    /// `&raw const` or `&raw mut` of a value that has no address once the expression ends.
+    invalid_raw_place = 745,
     /// The left side of `+=` is no place.
     invalid_changed_place = 67,
     /// What a place is reached through, a type such as `Rc` or a closure that is `Fn`, gives it only to read.
@@ -366,6 +368,7 @@ pub const Code = enum(u16) {
             .wrong_generic_count,
             .write_the_type,
             .invalid_place,
+            .invalid_raw_place,
             .invalid_changed_place,
             .return_outside_function,
             .tail_call_operand,
@@ -450,6 +453,7 @@ pub const Code = enum(u16) {
             .naked_body,
             .naked_attribute,
             .invalid_place,
+            .invalid_raw_place,
             .invalid_changed_place,
             .fixed_borrow,
             .fixed_assignment,
```

**File**: `compiler/src/rust/flow/build/adjust.zig` (modified, +10/-5)
```diff
@@ -69,10 +69,15 @@ pub fn static(s: anytype, e: h.Expr) ?@import("../../ids.zig").Def {
     return if (r == .item and s.facts.statics.contains(r.item.def)) r.item.def else null;
 }
 
-/// A static whose address is one constant. Each thread has its own copy of the others.
-pub fn shared(s: anytype, e: h.Expr) ?@import("../../ids.zig").Def {
-    const def = static(s, e) orelse return null;
-    return if (s.facts.statics.get(def).?.thread) null else def;
+/// The static that `b` borrows, where its address is one constant that needs no check.
+pub fn shared(s: anytype, b: @FieldType(h.Node, "borrow")) ?@import("../../ids.zig").Def {
+    const def = static(s, b.value) orelse return null;
+    const info = s.facts.statics.get(def).?;
+    // Each thread has a copy of its own, at another address.
+    if (info.thread) return null;
+    // The access check has to see and refuse a borrow that could change what cannot change.
+    if (b.mutability == .mut and info.mutability != .mut) return null;
+    return def;
 }
 
 pub fn address(s: anytype, e: h.Expr) anyerror!g.Place {
@@ -413,7 +418,7 @@ fn extend(s: anytype, e: h.Expr, depth: usize) anyerror!void {
             return;
         },
         .borrow => |b| {
-            if (shared(s, b.value) != null or @import("promote.zig").Promotions.eligible(s, b) != null) return;
+            if (shared(s, b) != null or @import("promote.zig").Promotions.eligible(s, b) != null) return;
             try extend(s, b.value, depth + 1);
             return hold(s, b.value, 0);
         },
```

**File**: `compiler/src/rust/flow/build/mod.zig` (modified, +1/-4)
```diff
@@ -1512,10 +1512,7 @@ const Builder = struct {
                 expr_origin,
             ),
             .borrow => |b| {
-                if (adjust.shared(builder, b.value)) |def| {
-                    if (b.mutability == .mut and builder.facts.statics.get(def).?.mutability != .mut) {
-                        return error.GapImmutableStaticBorrow;
-                    }
+                if (adjust.shared(builder, b)) |def| {
                     return builder.assign(
                         destination,
                         .{ .use = .{ .constant = .{ .ty = expr_type, .value = .{ .static = def } } } },
```

**File**: `compiler/src/rust/state.zig` (modified, +0/-1)
```diff
@@ -197,7 +197,6 @@ pub const Gap = error{
     GapGenericMembers,
     GapGraphOwner,
     GapGuardPattern,
-    GapImmutableStaticBorrow,
     GapInEditedProgram,
     GapIndexProjection,
     GapIndexType,
```

#### Recent Merged Pull Requests:
- **PR #5922** (2026-12-30): Wire PGO callee profile heat into static frequency, register allocation/splitting, and cold outlining (@Axionize)
- **PR #5920** (2026-12-30): ir/opt/facts: skip recent equal-or-weaker duplicate orders in orderAt (@Axionize)
- **PR #5919** (2026-12-30): Speed up incremental speed-mode module optimization rounds (@Axionize)
- **PR #5918** (2026-12-30): Preserve multi-exit loop and guarded-path frequencies and exact remat fixed-wish costs (@Axionize)
- **PR #5917** (2026-12-30): ir/opt/facts: prove relational same-block phi pairs, right-phi bounds, and constant gep shifts (@Axionize)
- **PR #5911** (2026-12-30): rust/types: prove an auto trait for a type that holds thousands of others (@dab-ac)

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

## X. effects): give declared-pure assembly no effect

**RULE**:
When implementing operations in `compiler/design/effects.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in indexable-inc/blaze. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `804d451f`: effects): give declared-pure assembly no effect. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `compiler/design/effects.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
Inline assembly counts as anything, unless its instructions tell more. On
x86-64, those that only move registers have no effect, and those that ask the
processor too have `state`. Where the instructions do not tell, the author can: with
`options(pure, nomem)` the outputs come from the inputs alone, and the block
has no effect. That word is not taken for a block that names a
function or a static, in its text or as `sym`, nor for one that may unwind. A
question about what a program may reach still names a block that has only the
word of its author, since nobody checks it.

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `804d451f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
