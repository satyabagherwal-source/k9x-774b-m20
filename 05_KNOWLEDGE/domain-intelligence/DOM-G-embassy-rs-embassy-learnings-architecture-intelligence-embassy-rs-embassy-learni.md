# Domain G — Architecture Intelligence: Architecture Intelligence: embassy-rs-embassy-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "embassy-rs-embassy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T23:57:36.527Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-embassy-rs-embassy-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [embassy-rs-embassy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T23:57:36.527Z`  
> **Learning ID**: `LEARN-EVO-embassy-rs-embassy-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), B (Product Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from embassy-rs-embassy-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/embassy-rs-embassy-learnings.md`  
> **Source**: github ([https://github.com/embassy-rs/embassy](https://github.com/embassy-rs/embassy))  
> **Source Version**: `e50e85ff`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T23:57:19.723Z  
> **Learning ID**: `learn-github-embassy-rs-embassy`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): embassy-rs/embassy

> **Canonical Artifact**: `07_PROJECT_LEARNING/embassy-rs-embassy-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/embassy-rs/embassy](https://github.com/embassy-rs/embassy))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T23:57:19.714Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `embassy-rs/embassy`
- **Description**: Modern embedded framework, using Rust and async.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 10229 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cyw43/src/util.rs`
```
#![allow(unused)]

use core::{mem, ops, ptr, slice};

use aligned::{A4, Aligned, Alignment};
use embassy_time::{Duration, Ticker};

use crate::WithContext;

/// Defines a `repr(u8)` enum and implements a `from()` associated function to instantiate it from
/// a `u8`, defaulting to the variant decorated with `#[default]`.
macro_rules! enum_from_u8 {
    (
        $( #[$enum_attr:meta] )*
        enum $enum:ident {
            // NOTE: The default variant must be the first variant.
            // Additionally, the `#[default]` attribute must be placed before any other attributes
            // on the variant, to avoid a parsing ambiguity.
            #[default]
            $( #[$default_variant_attr:meta] )*
            $default_variant:ident = $default_value:literal,
            $(
                $( #[$variant_attr:meta] )*
                $variant:ident = $value:literal
            ),+
            $(,)?
        }
    ) => {
        $( #[$enum_attr] )*
        #[repr(u8)]
        pub enum $enum {
            $( #[$default_variant_attr] )*
            $default_variant = $default_value,
            $(
                $( #[$variant_attr] )*
                $variant = $value
            ),+
        }

        impl $enum {
            pub fn from(value: u8) -> Self {
                match value {
                    $default_value => Self::$default_variant,
                    $( $value => Self::$variant ),+,
                    _ => Self::$default_variant,
                }
            }
        }
    };
}
pub(crate) use enum_from_u8;

pub(crate) fn is_aligned(a: u32, x: u32) -> bool {
    (a & (x - 1)) == 0
}

pub(crate) fn round_down(x: u32, a: u32) -> u32 {
    debug_assert!(a.is_power_of_two());

    x & !(a - 1)
}

pub(crate) fn round_up(x: u32, a: u32) -> u32 {
    debug_assert!(a.is_power_of_two());

    (x + (a - 1)) & !(a - 1)
}

pub(crate) async fn try_until(mut func: impl AsyncFnMut() -> bool, duration: Duration) -> crate::Result<()> {
    let tick = Duration::from_millis(1);
    let mut ticker = Ticker::every(tick);
    let ticks = duration.as_ticks() / tick.as_ticks();

    for _ in 0..ticks {
        if func().await {
            return Ok(());
        }

        ticker.next().await;
    }

    Err(crate::Error)
}

/// Buffer with space for a cmd
pub struct WriteBuffer {
    buf: Aligned<A4, [u8]>,
}

impl WriteBuffer {
    pub fn new(buf: &mut Aligned<A4, [u8]>) -> &mut Self {
        unsafe { &mut *(buf as *mut Aligned<A4, [u8]> as *mut Self) }
    }

    pub fn cmd(&mut self) -> &mut [u8] {
        &mut self.buf[..4]
    }

    pub fn buf(&mut self) -> &mut [u8] {
        &mut self.buf[4..]
    }

    pub fn cmd_buf(&self) -> &Aligned<A4, [u8]> {
        &self.buf
    }
}

impl ops::Index<ops::RangeTo<usize>> for WriteBuffer {
    type Output = Self;

    fn index(&self, mut range: ops::RangeTo<usize>) -> &Self::Output {
        range.end += 4;

        unsafe { &*(&self.buf[range] as *const Aligned<A4, [u8]> as *const [u8] as *const WriteBuffer) }
    }
}

impl ops::IndexMut<ops::RangeTo<usize>> for WriteBuffer {
    fn index_mut(&mut self, mut range: ops::RangeTo<usize>) -> &mut Self::Output {
        range.end += 4;

        unsafe { &mut *(&mut self.buf[range] as *mut Aligned<A4, [u8]> as *mut [u8] as *mut WriteBuffer) }
    }
}

// nvram text processing

const fn is_ws(b: u8) -> bool {
    // NOTE: str::trim_end() trims Unicode whitespace; this trims ASCII only.
    matches!(b, b' ' | b'\t' | b'\n' | b'\r' | 0x0b | 0x0c)
}

const fn put(out: &mut [u8], n: usize, b: u8) {
    if n < out.len() {
        out[n] = b;
    }
}

/// Convert an nvram text file to the blob the chip takes: strip `#` comments and trailing
/// whitespace, drop empty lines, NUL-terminate each line and end with a double NUL.
///
/// Writes as much of the blob as fits in `out` and returns its full length.
const fn nvram_process(input: &[u8], out: &mut [u8]) -> usize {
    let mut n = 0;
    let mut i = 0;
    while i < input.len() {
        let mut eol = i;
        while eol < input.len() && input[eol] != b'\n' {
            eol += 1;
        }

        let mut end = i;
        while end < eol && input[end] != b'#' {
            end += 1;
        }
        while end > i && is_ws(input[end - 1]) {
            end -= 1;
        }

        if end > i {
            while i < end {
                put(out, n, input[i]);
                n += 1;
                i += 1;
            }
            put(out, n, 0);
            n += 1;
        }
        i = eol + 1;
    }
    put(out, n, 0);
    put(out, n + 1, 0);
    n + 2
}

/// Length of the blob [`nvram_render`] makes from `input`. Used by [`nvram_bytes!`](crate::nvram_bytes).
pub const fn nvram_output_len(input: &[u8]) -> usize {
    nvram_process(input, &mut [])
}

/// Convert an nvram text file to the blob the chip takes. `N` must be [`nvram_output_len`] of
/// `input`. Used by [`nvram_bytes!`](crate::nvram_bytes).
pub const fn nvram_render<const N: usize>(input: &[u8]) -> [u8; N] {
    let mut out = [0u8; N];
    core::assert!(nvram_process(input, &mut out) == N);
    out
}

```

### Core Architecture Module: `embassy-executor-macros/src/util.rs`
```
use std::fmt::Display;

use proc_macro2::{TokenStream, TokenTree};
use quote::{ToTokens, TokenStreamExt};
use syn::meta::ParseNestedMeta;
use syn::parse::{Parse, ParseStream};
use syn::{AttrStyle, Attribute, Expr, ExprLit, Lit, LitStr, Signature, Token, Visibility, braced, bracketed, token};

pub fn token_stream_with_error(mut tokens: TokenStream, error: syn::Error) -> TokenStream {
    tokens.extend(error.into_compile_error());
    tokens
}

/// Parse the value of a `name = value` macro argument, which is either an expression
/// or a string literal containing one.
pub fn parse_expr_arg(meta: &ParseNestedMeta) -> syn::Result<Expr> {
    let mut expr: Expr = meta.value()?.parse()?;
    while let Expr::Group(g) = expr {
        expr = *g.expr;
    }
    match expr {
        Expr::Lit(ExprLit { lit: Lit::Str(s), .. }) => s.parse(),
        expr => Ok(expr),
    }
}

/// Parse the value of a `name = "value"` macro argument.
pub fn parse_str_arg(meta: &ParseNestedMeta) -> syn::Result<String> {
    let s: LitStr = meta.value()?.parse()?;
    Ok(s.value())
}

/// Store a parsed macro argument, erroring if it was already given.
pub fn set_arg<T>(meta: &ParseNestedMeta, slot: &mut Option<T>, value: T) -> syn::Result<()> {
    if slot.is_some() {
        return Err(meta.error("duplicate argument"));
    }
    *slot = Some(value);
    Ok(())
}

pub fn error<A: ToTokens, T: Display>(s: &mut TokenStream, obj: A, msg: T) {
    s.extend(syn::Error::new_spanned(obj.into_token_stream(), msg).into_compile_error())
}

/// Function signature and body.
///
/// Same as `syn`'s `ItemFn` except we keep the body as a TokenStream instead of
/// parsing it. This makes the macro not error if there's a syntax error in the body,
/// which helps IDE autocomplete work better.
#[derive(Clone)]
pub struct ItemFn {
    pub attrs: Vec<Attribute>,
    pub vis: Visibility,
    pub sig: Signature,
    pub brace_token: token::Brace,
    pub body: TokenStream,
}

impl Parse for ItemFn {
    fn parse(input: ParseStream) -> syn::Result<Self> {
        let mut attrs = input.call(Attribute::parse_outer)?;
        let vis: Visibility = input.parse()?;
        let sig: Signature = input.parse()?;

        let content;
        let brace_token = braced!(content in input);
        while content.peek(Token![#]) && content.peek2(Token![!]) {
            let content2;
            attrs.push(Attribute {
                pound_token: content.parse()?,
                style: AttrStyle::Inner(content.parse()?),
                bracket_token: bracketed!(content2 in content),
                meta: content2.parse()?,
            });
        }

        let mut body = Vec::new();
        while !content.is_empty() {
            body.push(content.parse::<TokenTree>()?);
        }
        let body = body.into_iter().collect();

        Ok(ItemFn {
            attrs,
            vis,
            sig,
            brace_token,
            body,
        })
    }
}

impl ToTokens for ItemFn {
    fn to_tokens(&self, tokens: &mut TokenStream) {
        tokens.append_all(self.attrs.iter().filter(|a| matches!(a.style, AttrStyle::Outer)));
        self.vis.to_tokens(tokens);
        self.sig.to_tokens(tokens);
        self.brace_token.surround(tokens, |tokens| {
            tokens.append_all(self.body.clone());
        });
    }
}

```

### Core Architecture Module: `embassy-executor-timer-queue/src/lib.rs`
```
//! Timer queue item for embassy-executor integrated timer queues
//!
//! `embassy-executor` provides the memory needed to implement integrated timer queues. This crate
//! exists to separate that memory from `embassy-executor` itself, to decouple the timer queue's
//! release cycle from `embassy-executor`.
//!
//! This crate contains two things:
//! - [`TimerQueueItem`]: The item type that can be requested from the executor. The size of this
//!   type can be configured using the `timer-item-size-N-words` Cargo features.
//! - The [`TimerQueueItemProvider`] trait, which must be implemented (by `embassy-executor`,
//!   most likely) to return the `TimerQueueItem` associated with a given waker. It is a
//!   [unitrait]: the implementation is registered globally with
//!   [`timer_queue_item_provider_impl`] and resolved at link time.
//!
//! As a queue implementor, you will need to choose one of the `timer-item-size-N-words` features to
//! select a queue item size. You can then define your own item type, which must be
//! `#[repr(align(8))]` (or less) and must fit into the size you selected.
//!
//! You can access the `TimerQueueItem` from a `Waker` using the [`from_embassy_waker`](TimerQueueItem::from_embassy_waker)
//! method. You can then use the [`as_ref`](TimerQueueItem::as_ref) and [`as_mut`](TimerQueueItem::as_mut)
//! methods to reinterpret the data stored in the item as your custom item type.
#![no_std]

use core::task::Waker;

unitrait::unitrait! {
    /// Provider of the [`TimerQueueItem`] associated with a waker.
    ///
    /// This trait is implemented by the executor (`embassy-executor`, most likely), which owns
    /// the storage for timer queue items.
    #[symbol_prefix = "__embassy_time_queue"]
    pub trait TimerQueueItemProvider {
        /// Retrieves the `TimerQueueItem` reference that belongs to the task of the waker.
        ///
        /// Panics if called with a non-embassy waker.
        ///
        /// # Safety
        ///
        /// The caller must ensure they are not violating Rust's aliasing rules - it is not allowed
        /// to use this method to create multiple mutable references to the same `TimerQueueItem` at
        /// the same time.
        ///
        /// This function must only be called in the context of a timer queue implementation.
        unsafe fn item_from_waker(waker: &core::task::Waker) -> &'static mut TimerQueueItem;

        /// Like [`item_from_waker`](TimerQueueItemProvider::item_from_waker), but returns `None`
        /// instead of panicking if the waker is not an embassy waker.
        ///
        /// # Safety
        ///
        /// Same as [`item_from_waker`](TimerQueueItemProvider::item_from_waker).
        #[symbol = "__try_embassy_time_queue_item_from_waker"]
        unsafe fn try_item_from_waker(waker: &core::task::Waker) -> Option<&'static mut TimerQueueItem>;
    }

    /// The global [`TimerQueueItemProvider`] implementation.
    pub struct TimerQueueItemProviderImpl;

    /// Register a type as the global [`TimerQueueItemProvider`] implementation.
    ///
    /// This must be done exactly once in the crate tree, by the executor.
    macro timer_queue_item_provider_impl(path = $crate);
}

const ITEM_WORDS: usize = if cfg!(feature = "timer-item-size-8-words") {
    8
} else if cfg!(feature = "timer-item-size-6-words") {
    6
} else if cfg!(feature = "timer-item-size-4-words") {
    4
} else {
    0
};

/// The timer queue item provided by the executor.
///
/// This type is opaque, it only provides the raw storage for a queue item. The queue implementation
/// is responsible for reinterpreting the contents of the item using [`TimerQueueItem::as_ref`] and
/// [`TimerQueueItem::as_mut`].
#[repr(align(8))]
pub struct TimerQueueItem {
    data: [usize; ITEM_WORDS],
}

impl TimerQueueItem {
    /// Creates a new, zero-initialized `TimerQueueItem`.
    pub const fn new() -> Self {
        Self { data: [0; ITEM_WORDS] }
    }

    /// Retrieves the `TimerQueueItem` reference that belongs to the task of the waker.
    ///
    /// Panics if called with a non-embassy waker.
    ///
    /// # Safety
    ///
    /// The caller must ensure they are not violating Rust's aliasing rules - it is not allowed
    /// to use this method to create multiple mutable references to the same `TimerQueueItem` at
    /// the same time.
    ///
    /// This function must only be called in the context of a timer queue implementation.
    pub unsafe fn from_embassy_waker(waker: &Waker) -> &'static mut Self {
        unsafe { TimerQueueItemProviderImpl::item_from_waker(waker) }
    }

    /// Access the data as a reference to a type `T`.
    ///
    /// Safety:
    ///
    /// - The type must be valid when zero-initialized.
    /// - The timer queue should only be interpreted as a single type `T` during its lifetime.
    pub unsafe fn as_ref<T>(&self) -> &T {
        const { validate::<T>() }
        unsafe { &*(self.data.as_ptr() as *const T) }
    }

    /// Access the data as a reference to a type `T`.
    ///
    /// Safety:
    ///
    /// - The type must be valid when zero-initialized.
    /// - The timer queue should only be interpreted as a single type `T` during its lifetime.
    pub unsafe fn as_mut<T>(&self) -> &mut T {
        const { validate::<T>() }
        unsafe { &mut *(self.data.as_ptr() as *mut T) }
    }
}

const fn validate<T>() {
    const {
        assert!(
            core::mem::size_of::<TimerQueueItem>() >= core::mem::size_of::<T>(),
            "embassy-executor-timer-queue item size is smaller than the requested type. Select a larger timer-item-size-N-words feature."
        );
        assert!(
            core::mem::align_of::<TimerQueueItem>() >= core::mem::align_of::<T>(),
            "the alignment of the requested type is greater than 8"
        );
    }
}

```

### Core Architecture Module: `embassy-executor/src/raw/run_queue.rs`
```
use core::ptr::{NonNull, addr_of_mut};

use cordyceps::Linked;
#[cfg(any(feature = "scheduler-priority", feature = "scheduler-deadline"))]
use cordyceps::SortedList;
use cordyceps::sorted_list::Links;

#[cfg(target_has_atomic = "ptr")]
type TransferStack<T> = cordyceps::TransferStack<T>;

#[cfg(not(target_has_atomic = "ptr"))]
type TransferStack<T> = MutexTransferStack<T>;

use super::{TaskHeader, TaskRef};

/// Use `cordyceps::sorted_list::Links` as the singly linked list
/// for RunQueueItems.
pub(crate) type RunQueueItem = Links<TaskHeader>;

/// Implements the `Linked` trait, allowing for singly linked list usage
/// of any of cordyceps' `TransferStack` (used for the atomic runqueue),
/// `SortedList` (used with the DRS scheduler), or `Stack`, which is
/// popped atomically from the `TransferStack`.
unsafe impl Linked<Links<TaskHeader>> for TaskHeader {
    type Handle = TaskRef;

    // Convert a TaskRef into a TaskHeader ptr
    fn into_ptr(r: TaskRef) -> NonNull<TaskHeader> {
        r.ptr
    }

    // Convert a TaskHeader into a TaskRef
    unsafe fn from_ptr(ptr: NonNull<TaskHeader>) -> TaskRef {
        TaskRef { ptr }
    }

    // Given a pointer to a TaskHeader, obtain a pointer to the Links structure,
    // which can be used to traverse to other TaskHeader nodes in the linked list
    unsafe fn links(ptr: NonNull<TaskHeader>) -> NonNull<Links<TaskHeader>> {
        let ptr: *mut TaskHeader = ptr.as_ptr();
        NonNull::new_unchecked(addr_of_mut!((*ptr).run_queue_item))
    }
}

/// Atomic task queue using a very, very simple lock-free linked-list queue:
///
/// To enqueue a task, task.next is set to the old head, and head is atomically set to task.
///
/// Dequeuing is done in batches: the queue is emptied by atomically replacing head with
/// null. Then the batch is iterated following the next pointers until null is reached.
///
/// Note that batches will be iterated in the reverse order as they were enqueued. This is OK
/// for our purposes: it can't create fairness problems since the next batch won't run until the
/// current batch is completely processed, so even if a task enqueues itself instantly (for example
/// by waking its own waker) can't prevent other tasks from running.
pub(crate) struct RunQueue {
    stack: TransferStack<TaskHeader>,
}

impl RunQueue {
    pub const fn new() -> Self {
        Self {
            stack: TransferStack::new(),
        }
    }

    /// Enqueues an item. Returns true if the queue was empty.
    ///
    /// # Safety
    ///
    /// `item` must NOT be already enqueued in any queue.
    #[inline(always)]
    pub(crate) unsafe fn enqueue(&self, task: TaskRef, _tok: super::state::Token) -> bool {
        self.stack.push_was_empty(
            task,
            #[cfg(not(target_has_atomic = "ptr"))]
            _tok,
        )
    }

    #[inline]
    fn definitely_empty(&self) -> bool {
        #[cfg(target_has_atomic = "ptr")]
        {
            self.stack.is_empty()
        }
        #[cfg(not(target_has_atomic = "ptr"))]
        {
            false
        }
    }

    /// # Standard atomic runqueue
    ///
    /// Empty the queue, then call `on_task` for each task that was in the queue.
    /// NOTE: It is OK for `on_task` to enqueue more tasks. In this case they're left in the queue
    /// and will be processed by the *next* call to `dequeue_all`, *not* the current one.
    #[cfg(not(any(feature = "scheduler-priority", feature = "scheduler-deadline")))]
    pub(crate) fn dequeue_all(&self, on_task: impl Fn(TaskRef)) {
        // Besides the saved write, this matters on RP2350, where any exclusive
        // access posts an event that keeps the idle `WFE` from ever sleeping.
        if self.definitely_empty() {
            return;
        }

        let taken = self.stack.take_all();
        for taskref in taken {
            on_task(taskref);
        }
    }

    /// # Earliest Deadline First Scheduler
    ///
    /// This algorithm will loop until all enqueued tasks are processed.
    ///
    /// Before polling a task, all currently enqueued tasks will be popped from the
    /// runqueue, and will be added to the working `sorted` list, a linked-list that
    /// sorts tasks by their deadline, with nearest deadline items in the front, and
    /// furthest deadline items in the back.
    ///
    /// After popping and sorting all pending tasks, the SOONEST task will be popped
    /// from the front of the queue, and polled by calling `on_task` on it.
    ///
    /// This process will repeat until the local `sorted` queue AND the global
    /// runqueue are both empty, at which point this function will return.
    #[cfg(any(feature = "scheduler-priority", feature = "scheduler-deadline"))]
    pub(crate) fn dequeue_all(&self, on_task: impl Fn(TaskRef)) {
        if self.definitely_empty() {
            return;
        }

        let mut sorted = SortedList::<TaskHeader>::new_with_cmp(|lhs, rhs| {
            // compare by priority first
            #[cfg(feature = "scheduler-priority")]
            {
                let lp = lhs.metadata.priority();
                let rp = rhs.metadata.priority();
                if lp != rp {
                    return lp.cmp(&rp).reverse();
                }
            }
            // compare deadlines in case of tie.
            #[cfg(feature = "scheduler-deadline")]
            {
                let ld = lhs.metadata.deadline();
                let rd = rhs.metadata.deadline();
                if ld != rd {
                    return ld.cmp(&rd);
                }
            }
            core::cmp::Ordering::Equal
        });

        loop {
            // For each loop, grab any newly pended items
            let taken = self.stack.take_all();

            // Sort these into the list - this is potentially expensive! We do an
            // insertion sort of new items, which iterates the linked list.
            //
            // Something on the order of `O(n * m)`, where `n` is the number
            // of new tasks, and `m` is the number of already pending tasks.
            sorted.extend(taken);

            // Pop the task with the SOONEST deadline. If there are no tasks
            // pending, then we are done.
            let Some(taskref) = sorted.pop_front() else {
                return;
            };

            on_task(taskref);
        }
    }
}

/// atomic state does not require a cs...
#[cfg(target_has_atomic = "ptr")]
#[inline(always)]
pub(crate) fn run_dequeue(taskref: &TaskRef) {
    taskref.header().state.run_dequeue();
}

/// ...while non-atomic state does
#[cfg(not(target_has_atomic = "ptr"))]
#[inline(always)]
pub(crate) fn run_dequeue(taskref: &TaskRef) {
    critical_section::with(|cs| {
        taskref.header().state.run_dequeue(cs);
    })
}

/// A wrapper type that acts like TransferStack by wrapping a normal Stack in a CS mutex
#[cfg(not(target_has_atomic = "ptr"))]
struct MutexTransferStack<T: Linked<cordyceps::stack::Links<T>>> {
    inner: critical_section::Mutex<core::cell::UnsafeCell<cordyceps::Stack<T>>>,
}

#[cfg(not(target_has_atomic = "ptr"))]
impl<T: Linked<cordyceps::stack::Links<T>>> MutexTransferStack<T> {
    const fn new() -> Self {
        Self {
            inner: critical_section::Mutex::new(core::cell::UnsafeCell::new(cordyceps::Stack::new())),
        }
    }

    /// Push an item to the transfer stack, returning whether the stack was previously empty
    fn push_was_empty(&self, item: T::Handle, token: super::state::Token) -> bool {
        // SAFETY: The critical-section mutex guarantees that there is no *concurrent* access
        // for the lifetime of the token, but does NOT protect against re-entrant access.
        // However, we never *return* the reference, nor do we recurse (or call another method
        // like `take_all`) that could ever allow for re-entrant aliasing. Therefore, the
        // presence of the critical section is sufficient to guarantee exclusive access to
        // the `inner` field for the purposes of this function.
        let inner = unsafe { &mut *self.inner.borrow(token).get() };
        let is_empty = inner.is_empty();
        inner.push(item);
        is_empty
    }

    fn take_all(&self) -> cordyceps::Stack<T> {
        critical_section::with(|cs| {
            // SAFETY: The critical-section mutex guarantees that there is no *concurrent* access
            // for the lifetime of the token, but does NOT protect against re-entrant access.
            // However, we never *return* the reference, nor do we recurse (or call another method
            // like `push_was_empty`) that could ever allow for re-entrant aliasing. Therefore, the
            // presence of the critical section is sufficient to guarantee exclusive access to
            // the `inner` field for the purposes of this function.
            let inner = unsafe { &mut *self.inner.borrow(cs).get() };
            inner.take_all()
        })
    }
}

```

### Core Architecture Module: `embassy-executor/src/raw/state_atomics.rs`
```
// Prefer pointer-width atomic operations, as narrower ones may be slower.
#[cfg(all(target_pointer_width = "32", target_has_atomic = "32"))]
type AtomicState = core::sync::atomic::AtomicU32;
#[cfg(not(all(target_pointer_width = "32", target_has_atomic = "32")))]
type AtomicState = core::sync::atomic::AtomicU8;

#[cfg(all(target_pointer_width = "32", target_has_atomic = "32"))]
type StateBits = u32;
#[cfg(not(all(target_pointer_width = "32", target_has_atomic = "32")))]
type StateBits = u8;

use core::sync::atomic::Ordering;

#[derive(Clone, Copy)]
pub(crate) struct Token(());

/// Creates a token and passes it to the closure.
///
/// This is a no-op replacement for `CriticalSection::with` because we don't need any locking.
pub(crate) fn locked<R>(f: impl FnOnce(Token) -> R) -> R {
    f(Token(()))
}

/// Task is spawned (has a future)
pub(crate) const STATE_SPAWNED: StateBits = 1 << 0;
/// Task is in the executor run queue
pub(crate) const STATE_RUN_QUEUED: StateBits = 1 << 1;

pub(crate) struct State {
    state: AtomicState,
}

impl State {
    pub const fn new() -> State {
        Self {
            state: AtomicState::new(0),
        }
    }

    /// If task is idle, mark it as spawned + run_queued and return true.
    #[inline(always)]
    pub fn spawn(&self) -> bool {
        self.state
            .compare_exchange(0, STATE_SPAWNED | STATE_RUN_QUEUED, Ordering::AcqRel, Ordering::Acquire)
            .is_ok()
    }

    /// Unmark the task as spawned.
    #[inline(always)]
    pub fn despawn(&self) {
        self.state.fetch_and(!STATE_SPAWNED, Ordering::AcqRel);
    }

    /// Mark the task as run-queued if it's spawned and isn't already run-queued. Run the given
    /// function if the task was successfully marked.
    #[inline(always)]
    pub fn run_enqueue(&self, f: impl FnOnce(Token)) {
        let prev = self.state.fetch_or(STATE_RUN_QUEUED, Ordering::AcqRel);
        if prev & STATE_RUN_QUEUED == 0 {
            locked(f);
        }
    }

    /// Unmark the task as run-queued. Return whether the task is spawned.
    #[inline(always)]
    pub fn run_dequeue(&self) {
        self.state.fetch_and(!STATE_RUN_QUEUED, Ordering::AcqRel);
    }
}

```

### Core Architecture Module: `embassy-executor/src/raw/state_atomics_arm.rs`
```
//! Task state for Cortex-M.
//!
//! The state is one 32-bit word:
//! - byte 0 is `RUN_QUEUED`
//! - byte 1 is `SPAWNED`
//!
//! This allows doing both
//! - 32-bit exclusive compare-and-swap across both flags
//! - plain byte loads/stores to one flag
//!
//! which is a bit faster than the pure-Rust implementation in `state_atomics.rs` which always
//! has to do 32-bit CAS.
//!
//! Racing accesses of different sizes are UB in the Rust memory model. So the
//! state is only accessed with inline assembly, never with Rust atomics.
//!
//! Mixing atomic widths on ARM-M is well-defined and does what you'd expect.
//!
//! ARMv8-M uses LDAEX/STREX
//! ARMv7-M uses LDREX/STREX + DMB, except if `unsafe-assume-single-core` is enabled the
//! DMB is skipped, which saves a few cycles.

use core::arch::asm;
use core::cell::UnsafeCell;

#[derive(Clone, Copy)]
pub(crate) struct Token(());

/// Creates a token and passes it to the closure.
///
/// This is a no-op replacement for `CriticalSection::with` because we don't need any locking.
pub(crate) fn locked<R>(f: impl FnOnce(Token) -> R) -> R {
    f(Token(()))
}

// The byte offsets below assume a little-endian word.
const _: () = core::assert!(cfg!(target_endian = "little"));

/// Task is in the executor run queue. Byte 0, so that the hot `run_enqueue`/`run_dequeue` can
/// use `ldaexb`/`stlb`, which take no offset.
const STATE_RUN_QUEUED: u32 = 1 << 0;
/// Task is spawned (has a future). Byte 1.
const STATE_SPAWNED: u32 = 1 << 8;

#[repr(C, align(4))]
pub(crate) struct State {
    state: UnsafeCell<u32>,
}

// Safety: all accesses are atomic, done with the inline assembly below.
unsafe impl Sync for State {}

impl State {
    pub const fn new() -> State {
        Self {
            state: UnsafeCell::new(0),
        }
    }

    /// If task is idle, mark it as spawned + run_queued and return true.
    #[inline(always)]
    pub fn spawn(&self) -> bool {
        // If the word is not 0, this leaves the exclusive monitor open, without a `clrex`. That is
        // fine: the next `strex` is always preceded by its own `ldrex`, and exception entry and
        // return clear the monitor.
        unsafe {
            asm!(
                "2:",
                #[cfg(armv8m)]
                "ldaex {tmp}, [{ptr}]",
                #[cfg(not(armv8m))]
                "ldrex {tmp}, [{ptr}]",
                "cmp {tmp}, #0",
                "bne {busy}",
                "strex {tmp}, {new}, [{ptr}]",
                "cmp {tmp}, #0",
                "bne 2b",
                #[cfg(not(any(armv8m, feature = "unsafe-assume-single-core")))]
                "dmb",
                ptr = in(reg) self.state.get(),
                new = in(reg) STATE_SPAWNED | STATE_RUN_QUEUED,
                tmp = out(reg) _,
                busy = label { return false },
                options(nostack),
            );
        }
        true
    }

    /// Unmark the task as spawned.
    #[inline(always)]
    pub fn despawn(&self) {
        unsafe { store_release_zero::<1>(self.state.get()) }
    }

    /// Mark the task as run-queued if it's spawned and isn't already run-queued. Run the given
    /// function if the task was successfully marked.
    #[inline(always)]
    pub fn run_enqueue(&self, f: impl FnOnce(Token)) {
        let old: u32;
        unsafe {
            asm!(
                #[cfg(not(any(armv8m, feature = "unsafe-assume-single-core")))]
                "dmb",
                "2:",
                #[cfg(armv8m)]
                "ldaexb {old}, [{ptr}]",
                #[cfg(armv8m)]
                "stlexb {tmp}, {one}, [{ptr}]",
                #[cfg(not(armv8m))]
                "ldrexb {old}, [{ptr}]",
                #[cfg(not(armv8m))]
                "strexb {tmp}, {one}, [{ptr}]",
                "cmp {tmp}, #0",
                "bne 2b",
                #[cfg(not(any(armv8m, feature = "unsafe-assume-single-core")))]
                "dmb",
                ptr = in(reg) self.state.get(),
                one = in(reg) 1u32,
                old = out(reg) old,
                tmp = out(reg) _,
                options(nostack),
            );
        }

        if old == 0 {
            locked(f);
        }
    }

    /// Unmark the task as run-queued.
    #[inline(always)]
    pub fn run_dequeue(&self) {
        unsafe {
            store_release_zero::<0>(self.state.get());
            #[cfg(not(feature = "unsafe-assume-single-core"))]
            asm!("dmb", options(nostack, preserves_flags));
        }
    }
}

/// Store 0 to byte `OFFSET` of the state word, with release ordering.
#[inline(always)]
unsafe fn store_release_zero<const OFFSET: usize>(state: *mut u32) {
    unsafe {
        // `stlb` has no offset form.
        #[cfg(armv8m)]
        asm!(
            "stlb {zero}, [{ptr}]",
            ptr = in(reg) state.cast::<u8>().add(OFFSET),
            zero = in(reg) 0u32,
            options(nostack, preserves_flags),
        );
        #[cfg(not(armv8m))]
        asm!(
            #[cfg(not(feature = "unsafe-assume-single-core"))]
            "dmb",
            "strb {zero}, [{ptr}, #{offset}]",
            ptr = in(reg) state,
            zero = in(reg) 0u32,
            offset = const OFFSET,
            options(nostack, preserves_flags),
        );
    }
}

```

### Core Architecture Module: `embassy-executor/src/raw/state_critical_section.rs`
```
use core::cell::Cell;

use critical_section::{CriticalSection, Mutex};
pub(crate) use critical_section::{CriticalSection as Token, with as locked};

#[cfg(target_arch = "avr")]
type StateBits = u8;
#[cfg(not(target_arch = "avr"))]
type StateBits = usize;

/// Task is spawned (has a future)
pub(crate) const STATE_SPAWNED: StateBits = 1 << 0;
/// Task is in the executor run queue
pub(crate) const STATE_RUN_QUEUED: StateBits = 1 << 1;

pub(crate) struct State {
    state: Mutex<Cell<StateBits>>,
}

impl State {
    pub const fn new() -> State {
        Self {
            state: Mutex::new(Cell::new(0)),
        }
    }

    fn update<R>(&self, f: impl FnOnce(&mut StateBits) -> R) -> R {
        critical_section::with(|cs| self.update_with_cs(cs, f))
    }

    fn update_with_cs<R>(&self, cs: CriticalSection<'_>, f: impl FnOnce(&mut StateBits) -> R) -> R {
        let s = self.state.borrow(cs);
        let mut val = s.get();
        let r = f(&mut val);
        s.set(val);
        r
    }

    /// If task is idle, mark it as spawned + run_queued and return true.
    #[inline(always)]
    pub fn spawn(&self) -> bool {
        self.update(|s| {
            if *s == 0 {
                *s = STATE_SPAWNED | STATE_RUN_QUEUED;
                true
            } else {
                false
            }
        })
    }

    /// Unmark the task as spawned.
    #[inline(always)]
    pub fn despawn(&self) {
        self.update(|s| *s &= !STATE_SPAWNED);
    }

    /// Mark the task as run-queued if it's spawned and isn't already run-queued. Run the given
    /// function if the task was successfully marked.
    #[inline(always)]
    pub fn run_enqueue(&self, f: impl FnOnce(Token)) {
        critical_section::with(|cs| {
            if self.update_with_cs(cs, |s| {
                let ok = *s & STATE_RUN_QUEUED == 0;
                *s |= STATE_RUN_QUEUED;
                ok
            }) {
                f(cs);
            }
        });
    }

    /// Unmark the task as run-queued. Return whether the task is spawned.
    #[inline(always)]
    pub fn run_dequeue(&self, cs: CriticalSection<'_>) {
        self.update_with_cs(cs, |s| *s &= !STATE_RUN_QUEUED)
    }
}

```

### Core Architecture Module: `embassy-executor/src/raw/util.rs`
```
use core::cell::UnsafeCell;
use core::mem::MaybeUninit;
use core::ptr;

pub(crate) struct UninitCell<T>(MaybeUninit<UnsafeCell<T>>);
impl<T> UninitCell<T> {
    pub const fn uninit() -> Self {
        Self(MaybeUninit::uninit())
    }

    pub unsafe fn as_mut_ptr(&self) -> *mut T {
        (*self.0.as_ptr()).get()
    }

    #[allow(clippy::mut_from_ref)]
    pub unsafe fn as_mut(&self) -> &mut T {
        &mut *self.as_mut_ptr()
    }

    #[inline(never)]
    pub unsafe fn write_in_place(&self, func: impl FnOnce() -> T) {
        ptr::write(self.as_mut_ptr(), func())
    }

    pub unsafe fn drop_in_place(&self) {
        ptr::drop_in_place(self.as_mut_ptr())
    }
}

unsafe impl<T> Sync for UninitCell<T> {}

#[repr(transparent)]
pub struct SyncUnsafeCell<T> {
    value: UnsafeCell<T>,
}

unsafe impl<T: Sync> Sync for SyncUnsafeCell<T> {}

impl<T> SyncUnsafeCell<T> {
    #[inline]
    pub const fn new(value: T) -> Self {
        Self {
            value: UnsafeCell::new(value),
        }
    }

    pub unsafe fn set(&self, value: T) {
        *self.value.get() = value;
    }

    pub unsafe fn get(&self) -> T
    where
        T: Copy,
    {
        *self.value.get()
    }
}

```

### Core Architecture Module: `embassy-nrf/src/crypto/pka/cryptocell/engine.rs`
```
//! CryptoCell PKA engine.
//!
//! The PKA is a big-integer coprocessor with a dedicated SRAM holding 32 registers. An
//! operation is one opcode word. It names the two operand registers, the result register,
//! and one of eight operand sizes from the sizes table. The engine runs it over the whole
//! register width.
//!
//! Modular operations use Barrett reduction. They need the modulus in register `N` and its
//! Barrett tag in register `NP`.
//!
//! The register file is virtual. A mapping table gives the SRAM address of each register.
//! The engine reserves registers 30 and 31 as its own temporaries.
//!
//! This follows the PKA layer of Arm's CryptoCell runtime library (`pka.c`, `pki.c`).

use core::sync::atomic::{AtomicBool, Ordering};

use crate::crypto::pka::Error;
use crate::pac;
use crate::pac::cc_pka::vals::{ConstA, ConstB, DiscardR, Opcode, PkaDoneStatus};

/// Width of a PKA word, the operand width of the hardware multiplier.
///
/// Both CryptoCell-310 and CryptoCell-312 have a 64x16 multiplier. Registers are a multiple
/// of this, and so are the Barrett tags.
const PKA_WORD_BITS: usize = 64;

/// A PKA word in 32-bit words.
const PKA_WORD_WORDS: usize = PKA_WORD_BITS / 32;
/// Extra bits every register carries, so unreduced intermediate results fit.
const EXTRA_BITS: usize = 8;
/// Usable size of the PKA SRAM, in 32-bit words.
///
/// This bounds how many registers of a given size an operation can use.
const SRAM_WORDS: usize = 4 * 1024 / 4;
/// Mapping table entry for a register that is not in use.
const ADDR_UNUSED: u32 = 0xFFC;

/// Register holding the modulus.
pub(super) const REG_N: u8 = 0;
/// Register holding the Barrett tag of the modulus.
pub(super) const REG_NP: u8 = 1;
/// Engine temporaries.
pub(super) const REG_T0: u8 = 30;
/// Engine temporaries.
pub(super) const REG_T1: u8 = 31;
/// Number of registers in the file.
pub(super) const REG_COUNT: usize = 32;

/// Sizes-table entry holding the exact modulus size.
pub(super) const LEN_N: u8 = 0;
/// Sizes-table entry holding the modulus size rounded up by one whole PKA word.
pub(super) const LEN_FULL: u8 = 1;
/// Sizes-table entry holding the size of the CRT primes.
pub(super) const LEN_PQ: u8 = 2;
/// Sizes-table entry holding the full register size.
pub(super) const LEN_MAX: u8 = 7;

fn wait_done() {
    while pac::CC_PKA.pka_done().read().status() != PkaDoneStatus::Completed {}
}

fn wait_pipe() {
    while !pac::CC_PKA.pka_pipe().read().status() {}
}

/// Number of 32-bit words in the operation size `bits`, rounded up by one whole PKA word.
const fn full_op_size_pka_words(bits: usize) -> usize {
    bits / PKA_WORD_BITS + (bits % PKA_WORD_BITS > 0) as usize + 1
}

/// Sets one entry of the sizes table.
pub(super) fn set_len(id: u8, bits: u32) {
    wait_done();
    pac::CC_PKA.pka_l(id as usize).write(|w| w.set_op_size(bits as u16));
}

/// Reads one entry of the sizes table.
pub(super) fn get_len(id: u8) -> u32 {
    wait_done();
    pac::CC_PKA.pka_l(id as usize).read().op_size() as u32
}

/// Sets the sizes-table entry `id` to the exact size and `id + 1` to the rounded-up size.
pub(super) fn set_len_pair(id: u8, bits: u32) {
    set_len(id, bits);
    set_len(id + 1, (PKA_WORD_BITS * full_op_size_pka_words(bits as usize)) as u32);
}

fn set_map(vreg: u8, addr: u32) {
    wait_done();
    pac::CC_PKA
        .memory_map(vreg as usize)
        .write_value(pac::cc_pka::regs::MemoryMap(addr));
}

fn get_map(vreg: u8) -> u32 {
    wait_done();
    pac::CC_PKA.memory_map(vreg as usize).read().0
}

/// Issues one operation.
#[allow(clippy::too_many_arguments)]
fn exec(op: Opcode, len: u8, a_const: bool, a: u8, b_const: bool, b: u8, discard: bool, res: u8, tag: u8) {
    let mut w = pac::cc_pka::regs::Opcode(0);
    w.set_opcode(op);
    w.set_len(len);
    w.set_const_a(if a_const { ConstA::Constant } else { ConstA::Register });
    w.set_reg_a(a);
    w.set_const_b(if b_const { ConstB::Constant } else { ConstB::Register });
    w.set_reg_b(b);
    w.set_discard_r(if discard { DiscardR::Discard } else { DiscardR::Register });
    w.set_reg_r(res);
    w.set_tag(tag);
    wait_pipe();
    pac::CC_PKA.opcode().write_value(w);
}

macro_rules! op_rr {
    ($(#[$m:meta])* $name:ident, $op:ident) => {
        $(#[$m])*
        pub(super) fn $name(len: u8, res: u8, a: u8, b: u8) {
            exec(Opcode::$op, len, false, a, false, b, false, res, 0);
        }
    };
}

macro_rules! op_ri {
    ($(#[$m:meta])* $name:ident, $op:ident) => {
        $(#[$m])*
        pub(super) fn $name(len: u8, res: u8, a: u8, imm: u8) {
            exec(Opcode::$op, len, false, a, true, imm, false, res, 0);
        }
    };
}

op_rr!(
    /// `res = a + b`
    add,
    AddInc
);
op_ri!(
    /// `res = a + imm`
    add_im,
    AddInc
);
op_rr!(
    /// `res = a - b`
    sub,
    SubDecNeg
);
op_ri!(
    /// `res = a - imm`
    sub_im,
    SubDecNeg
);
op_rr!(
    /// `res = (a + b) mod n`
    mod_add,
    ModAddInc
);
op_ri!(
    /// `res = (a + imm) mod n`
    mod_add_im,
    ModAddInc
);
op_rr!(
    /// `res = (a - b) mod n`
    mod_sub,
    ModSubDecNeg
);
op_ri!(
    /// `res = a & imm`
    and_im,
    Andtst0clr0
);
op_ri!(
    /// `res = a | imm`
    or_im,
    Orcopyset0
);
/// `res = a >> (shift + 1)`, shifting in zeros.
///
/// The shift count goes in the second operand field, without the immediate flag.
pub(super) fn shr0(len: u8, res: u8, a: u8, shift: u8) {
    exec(Opcode::Shr0, len, false, a, false, shift, false, res, 0);
}
op_rr!(
    /// `res = low half of a * b`
    mul_low,
    MulLow
);
op_rr!(
    /// `res = a * b mod n`
    mod_mul,
    ModMul
);
op_rr!(
    /// `res = a * b mod n`, leaving up to eight extra bits unreduced
    mod_mul_nfr,
    ModMulN
);
op_rr!(
    /// `res = a ^ b mod n`
    mod_exp,
    ModExp
);
op_rr!(
    /// `res = floor(a / b)`, replacing `a` with the remainder
    div,
    Division
);

/// `res = c + a * b mod n`, leaving up to eight extra bits unreduced.
pub(super) fn mod_mul_acc_nfr(len: u8, res: u8, a: u8, b: u8, c: u8) {
    exec(Opcode::ModMlacnr, len, false, a, false, b, false, res, c);
}

/// `res = a`
pub(super) fn copy(len: u8, res: u8, a: u8) {
    or_im(len, res, a, 0);
}

/// `res = a`, reducing it below the modulus.
pub(super) fn reduce(len: u8, res: u8, a: u8) {
    exec(Opcode::Reduction, len, false, a, false, 0, false, res, 0);
}

/// `res = 1 / b mod n`, for an odd modulus.
pub(super) fn mod_inv(len: u8, res: u8, b: u8) {
    exec(Opcode::ModInv, len, true, 1, false, b, false, res, 0);
}

/// Zeroes a register.
pub(super) fn clear(len: u8, reg: u8) {
    and_im(len, reg, reg, 0);
}

/// Zeroes a register including the bits above the operation size.
pub(super) fn clear2(len: u8, reg: u8) {
    clear(len, reg);
    clear(len, reg);
}

/// Sets a register to a small constant.
pub(super) fn set_value(reg: u8, value: u8) {
    and_im(LEN_FULL, reg, reg, 0);
    or_im(LEN_FULL, reg, reg, value);
}

/// Returns whether the two registers hold the same value.
pub(super) fn equal(len: u8, a: u8, b: u8) -> bool {
    exec(Opcode::Xorflp0invcmp, len, false, a, false, b, true, 0, 0);
    alu_out_zero()
}

/// Returns whether a register holds `imm`.
pub(super) fn equal_im(len: u8, a: u8, imm: u8) -> bool {
    exec(Opcode::Xorflp0invcmp, len, false, a, true, imm, true, 0, 0);
    alu_out_zero()
}

/// `res = 1 / a mod n` by exponentiation, for a prime modulus.
///
/// Unlike [`mod_inv`] this runs in a time that does not depend on `a`. `tmp` is overwritten.
pub(super) fn mod_inv_exp(res: u8, a: u8, tmp: u8) {
    sub_im(LEN_FULL, tmp, REG_N, 2);
    mod_exp(LEN_N, res, a, tmp);
}

fn alu_out_zero() -> bool {
    wait_done();
    pac::CC_PKA.pka_status().read().alu_out_zero()
}

/// Number of 32-bit words in one register.
pub(super) fn reg_words() -> usize {
    (get_len(LEN_MAX) as usize).div_ceil(32)
}

/// Writes a big-endian value into a register, zeroing the rest of it.
pub(super) fn write_be(vreg: u8, data: &[u8]) {
    let total = reg_words();
    let addr = get_map(vreg);
    wait_done();
    pac::CC_PKA.pka_sram_waddr().write_value(addr);
    let mut left = data.len();
    let mut written = 0;
    while left > 0 && written < total {
        let n = left.min(4);
        let mut w = [0u8; 4];
        w[4 - n..].copy_from_slice(&data[left - n..left]);
        pac::CC_PKA.pka_sram_wdata().write_value(u32::from_be_bytes(w));
        left -= n;
        written += 1;
    }
    for _ in written..total {
        pac::CC_PKA.pka_sram_wdata().write_value(0);
    }
}

/// Reads a register into a big-endian buffer.
pub(super) fn read_be(vreg: u8, out: &mut [u8]) {
    let addr = get_map(vreg);
    wait_done();
    pac::CC_PKA.pka_sram_raddr().write_value(addr);
    let mut left = out.len();
    for _ in 0..out.len().div_ceil(4) {
        let v = pac::CC_PKA.pka_sram_rdata().read().to_be_bytes();
        let n = left.min(4);
        out[left - n..left].copy_from_slice(&v[4 - n..]);
        left -= n;
    }
}

/// Reads one 32-bit word of a register.
pub(super) fn read_word(vreg: u8, index: usize) -> u32 {
    let addr = get_map(vreg);
    wait_done();
    pac::CC_PKA.pka_sram_raddr().write_value(addr + index as u32);
    pac::CC_PKA.pka_sram_rdata().read()
}

/// Writes one 32-bit word of a register. The other words of the same PKA word must be zero.
///
/// A write is only committed once the whole PKA word is written, so this rewrites the other
/// words too.
pub(super) fn write_word(vreg: u8, index: usize, value: u32) {
    let addr = get_map(vreg);
    let base = index - index % PKA_WORD_WORDS;
    wait_done();
    pac::CC_PKA.pka_sram_waddr().write_value(addr + base as u32);
    for i in 0..PKA_WORD_WORDS {
        pac::CC_PKA
            .pka_sram_wdata()
            .write_value(if base + i == index { value } else { 0 });
    }
}

/// Zeroes a block of registers, including the engine temporaries.
pub(super) fn clear_regs(first: u8, count: usize) {
    let words = reg_words();
    for i in 0..count as u8 {
  
```

### Core Architecture Module: `embassy-nrf/src/util.rs`
```
#![allow(dead_code)]

const SRAM_LOWER: usize = 0x2000_0000;
const SRAM_UPPER: usize = 0x3000_0000;

/// Does this slice reside entirely within RAM?
pub(crate) fn slice_in_ram<T>(slice: *const [T]) -> bool {
    if slice.is_empty() {
        return true;
    }

    let ptr = slice as *const T as usize;
    ptr >= SRAM_LOWER && (ptr + slice.len() * core::mem::size_of::<T>()) < SRAM_UPPER
}

/// Return an error if slice is not in RAM. Skips check if slice is zero-length.
pub(crate) fn slice_in_ram_or<T, E>(slice: *const [T], err: E) -> Result<(), E> {
    if slice_in_ram(slice) { Ok(()) } else { Err(err) }
}

/// Compute the maximum value of an EasyDMA `MAXCNT`-style register field.
///
/// Writes all-ones through the PAC's (masking) field setter and reads the field
/// back, so the result is exactly the largest value the hardware field can hold.
#[cfg(not(feature = "_nrf51"))]
macro_rules! easy_dma_max {
    ($reg:path, $set:ident, $get:ident) => {{
        let mut r = $reg(0);
        r.$set(!0);
        r.$get() as usize
    }};
}
#[cfg(not(feature = "_nrf51"))]
pub(crate) use easy_dma_max;

/// Bounce buffer size used when data is not in RAM (e.g. in flash) and has to be copied
/// before the DMA can read it.
const BOUNCE_LEN: usize = 256;

/// Calls `f` for consecutive chunks of `data` of at most `max` bytes, with each chunk
/// guaranteed to be in RAM. `max` must be a multiple of 16.
///
/// Data that is not in RAM is copied through a stack buffer, in chunks of at most 256 bytes.
pub(crate) fn for_each_ram_chunk(data: &[u8], max: usize, mut f: impl FnMut(&[u8])) {
    if slice_in_ram(data) {
        for chunk in data.chunks(max) {
            f(chunk);
        }
    } else {
        bounce_chunks(data, max, &mut f);
    }
}

#[inline(never)]
fn bounce_chunks(data: &[u8], max: usize, f: &mut dyn FnMut(&[u8])) {
    let mut buf = [0u8; BOUNCE_LEN];
    for chunk in data.chunks(max.min(BOUNCE_LEN)) {
        buf[..chunk.len()].copy_from_slice(chunk);
        f(&buf[..chunk.len()]);
    }
}

/// Like [`for_each_ram_chunk`], for an input/output pair of buffers that may alias
/// (in-place processing).
///
/// `input` and `output` must both point to `len` bytes. `f` is called with
/// `(input, output, len)` pointer pairs to chunks, with the input chunk guaranteed to be in
/// RAM. The output chunk is always the original location.
///
/// # Safety
///
/// `input` must be readable and `output` writable for `len` bytes. If they overlap, they
/// must be equal.
pub(crate) unsafe fn for_each_ram_chunk_inout(
    input: *const u8,
    output: *mut u8,
    len: usize,
    max: usize,
    mut f: impl FnMut(*const u8, *mut u8, usize),
) {
    if slice_in_ram(core::ptr::slice_from_raw_parts(input, len)) {
        let mut done = 0;
        while done < len {
            let n = (len - done).min(max);
            f(input.wrapping_add(done), output.wrapping_add(done), n);
            done += n;
        }
    } else {
        unsafe { bounce_chunks_inout(input, output, len, max, &mut f) };
    }
}

#[inline(never)]
unsafe fn bounce_chunks_inout(
    input: *const u8,
    output: *mut u8,
    len: usize,
    max: usize,
    f: &mut dyn FnMut(*const u8, *mut u8, usize),
) {
    let mut buf = [0u8; BOUNCE_LEN];
    let max = max.min(BOUNCE_LEN);
    let mut done = 0;
    while done < len {
        let n = (len - done).min(max);
        unsafe { core::ptr::copy_nonoverlapping(input.wrapping_add(done), buf.as_mut_ptr(), n) };
        f(buf.as_ptr(), output.wrapping_add(done), n);
        done += n;
    }
}

/// The frequency of the MCU power domain in Hz, which includes the CPU and the peripherals
/// clocked from it (UARTE00, SPIM00, USBHS). It is set by `PLL.FREQ`, see [`crate::config::ClockSpeed`].
#[cfg(feature = "_nrf54l")]
pub(crate) fn mcu_frequency() -> u32 {
    use crate::pac::oscillators::vals::Currentfreq;
    match crate::pac::OSCILLATORS.pll().currentfreq().read().currentfreq() {
        Currentfreq::Ck128m => 128_000_000,
        Currentfreq::Ck64m => 64_000_000,
        _ => unreachable!(),
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7840** (2026-12-16): **stm32/usb: send single-buffered isochronous IN at the next poll**
  *Symptoms*: Since #7722, isochronous IN writes on stm32 go out two polls late, which adds 2 ms to a 1 ms audio stream.  With one buffer, `write_transfer` now fills the buffer the next poll sends and waits for the host to take it, like embassy-rp and as embassy-usb-driver documents. Two or more buffers keep the #7722 queue.  On my STM32H523 the audio path goes from 4.99 ms on main to 2.98 ms, same in every run.  Known edge: if the host polls mid-write, it gets two empty packets and the packet goes out two polls late. A poll landing right as the packet is armed loses it.
  **Post-Mortem & Fix Analysis**:
  > 👋 Hi @buda-gotivac, welcome back! Heads up: Embassy now has an [AI policy](https://github.com/embassy-rs/embassy/blob/main/CONTRIBUTING.md#ai-policy). Please give it a read!   This pull request is a **draft**, so it isn't in the [review queue](https://bot.embassy.dev) yet. Mark it as **ready for review** when you'd like someone to look at it.
  > please check this passes the usb test https://github.com/embassy-rs/embassy/blob/main/tests/stm32/src/bin/usb.rs it doesn't run in CI yet, you have to run it manually. iso is super tricky, so easy to break things. Once you've confirmed it passes the test mark it as ready for review and I'll review.

- **Issue #7839** (2026-12-16): **embassy-net-wiznet: check MAC address after writing it**
  *Symptoms*: Last batch of changes as mentioned on https://github.com/embassy-rs/embassy/pull/7836 to restore performance on the W6300-Pico2 board.  Adding a variant to the public `InitError` enum is an API change, but I hope that's ok for next API-breaking embassy version.  Main reason behind this PR: Check whether the bus is health early during initialization instead of silently failing later due to corruption (i.e too high SPI speed). I'd usually not "read my writes", but this is a once-only operation and gives a good indication on whether we can carry comms on (on my tests, if bus was corrupt, it showed this early already).  After this PR, I can finally un-vendorise my embassy copy from https://github.com/brainstorm/ssh-stamp/pull/125 and get this board supported properly.  I'll be on the fence waiting for the next embassy release :D
  **Post-Mortem & Fix Analysis**:
  > I think this will break the 6100, since the MAC addr write isn't actually sticking because we aren't doing the unlock.  However, I'm not sure how needed this is. We already read VERSIONR as a simple check. Sure it's smaller and might not catch all corruption, but reading back the MAC addr isn't guaranteed to catch all corruption either.
  > Hm, fair point, I think that the previous PRs should have solved the main corruption issues anyway... the core issue was the RP PIO sync really and I'd hate to break other targets.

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

### Incident Patch 1: `bf4bdc62` (2026-12-10)
**Commit Message**: fix: stm32/ltdc, stm32/dma2d: line interrupt, RGB888 size and low-power

- ltdc: `set_buffer` panicked (`unreachable!`) after `wait_line`: LIE stayed
  enabled, so LIF was set again every frame. The line interrupt is now
  one-shot and `set_buffer` no longer looks at LIF.
- ltdc: an enabled LTDC keeps the chip in Sleep with `low-power`. In Stop
  the pixel clock stopped, the display froze and a reload never completed.
- dma2d: `PixelFormat::Rgb888` is 3 bytes (6 nibbles) per pixel, packed
  24-bit as in RM0517, so `Buffer2D::region` used wrong offsets.

**File**: `embassy-stm32/CHANGELOG.md` (modified, +5/-0)
```diff
@@ -22,6 +22,10 @@ H5:
 - feat: stm32/jpeg: enable the JPEG codec on STM32H5E/F. Its GPDMA transfers use 8-beat bursts on all GPDMA chips, as ST Cube does: with single beats the H5F5 codec stalled after a few hundred bytes.
 - feat: stm32/adc: ADC3 of STM32H5E/F has `Temperature`, `VrefInt` and `Vbat` internal channels.
 
+LTDC / DMA2D:
+- fix: stm32/ltdc: `set_buffer` no longer panics (`unreachable!`) after `wait_line`. The line interrupt is now one-shot and `set_buffer` ignores the line flag.
+- fix: stm32/dma2d: `PixelFormat::Rgb888` is 3 bytes (6 nibbles) per pixel, so `Buffer2D::region` points at the right pixel.
+
 NPU:
 - feat: stm32/npu: run a network compiled to streaming-engine epochs (without `--enable-epoch-controller`). `EpochBlock::streaming` carries the generated pre-op, post-op, and the output-engine wait mask. `Npu::run_streaming_epoch` arms that mask, runs the pre-op, and sleeps until those engines complete. `Npu::run_network` dispatches streaming-engine blocks the same way. The driver still does not program the NPU units; that sequence stays in the generated pre-op.
 - change: stm32/npu: `EpochBlock` has a `streng_mask` field. `hw`, `hw_with`, and `sw` set it to 0. A struct literal must include it.
@@ -35,6 +39,7 @@ Low-power:
 - change: stm32/low-power: DMA transfers and driver operations keep the chip in Sleep. Only USART reception with wake-up from Stop, I2C `listen_low_power` and HSEM/IPCC waits let it enter Stop, as deep as the peripheral keeps working with its kernel clock.
 - fix: stm32/rng: async `fill_bytes` keeps the chip in Sleep while it waits. The RNG kernel clock (HSI48 or a PLL) is off in Stop, so a wait in Stop ended with a clock error.
 - fix: stm32/dma2d: a transfer keeps the chip in Sleep, like a DMA transfer. Entering Stop during transfers made a 64 KiB fill on STM32H5F5 take 0.8 ms instead of 0.1 ms.
+- fix: stm32/ltdc: an enabled LTDC keeps the chip in Sleep. In Stop the pixel clock stopped and the display froze.
 - fix: stm32/aes, stm32/hash, stm32/saes, stm32/cryp: the drivers now disable their RCC clock on `Drop`, releasing the low-power Stop blocker. Previously a constructed driver (and, for `aes`, `hash`, `saes` and `cryp`, even one that had been dropped) kept `REFCOUNT_STOP2` elevated for the rest of the program, so the chip stayed in Stop1 instead of Stop2. `suspend` now gates the clock, and `resume` re-enables it without resetting the peripheral.
 - fix: stm32/aes, stm32/hash, stm32/saes, stm32/cryp: a live driver no longer holds a Stop blocker; each operation's context holds a `WakeGuard` while work is in flight. PKA already resumes per operation.
 - change: stm32/low-power: DMA transfers and driver operations keep the chip in Sleep. Only USART reception with wake-up from Stop, I2C `listen_low_power` and HSEM/IPCC waits let it enter Stop, as deep as the peripheral keeps working with its kernel clock.
```

**File**: `embassy-stm32/src/dma2d/mod.rs` (modified, +2/-2)
```diff
@@ -141,7 +141,7 @@ impl PixelFormat {
     pub const fn nibbles_per_pixel(&self) -> usize {
         match self {
             PixelFormat::Argb8888 => 8,
-            PixelFormat::Rgb888 => 8,
+            PixelFormat::Rgb888 => 6,
             PixelFormat::Rgb565 => 4,
             PixelFormat::Argb1555 => 4,
             PixelFormat::Argb4444 => 4,
@@ -160,7 +160,7 @@ impl PixelFormat {
     pub const fn bytes_per_pixel(&self) -> Option<usize> {
         match self {
             PixelFormat::Argb8888 => Some(4),
-            PixelFormat::Rgb888 => Some(4),
+            PixelFormat::Rgb888 => Some(3),
             PixelFormat::Rgb565 => Some(2),
             PixelFormat::Argb1555 => Some(2),
             PixelFormat::Argb4444 => Some(2),
```

**File**: `embassy-stm32/src/ltdc.rs` (modified, +15/-4)
```diff
@@ -15,6 +15,7 @@ use stm32_metapac::ltdc::vals::{Bf1, Bf2, Pf};
 use crate::gpio::{AfType, Flex, OutputType, Speed};
 use crate::interrupt::typelevel::Interrupt;
 use crate::interrupt::{self};
+use crate::rcc::{MaybeWakeGuard, PowerMode};
 use crate::{Peri, peripherals, rcc};
 
 static LTDC_WAKER: AtomicWaker = AtomicWaker::new();
@@ -142,6 +143,8 @@ pub struct Ltdc<'d, T: Instance, I: Interface = Rgb888> {
     _peri: Peri<'d, T>,
     _pins: Option<I::Pins<'d>>,
     _interface: PhantomData<I>,
+    // The display refresh needs the pixel clock, which stops in Stop modes.
+    wake_guard: MaybeWakeGuard,
 }
 
 /// LTDC interrupt handler.
@@ -260,6 +263,8 @@ pub enum LtdcLayer {
 impl<T: Instance> interrupt::typelevel::Handler<T::Interrupt> for InterruptHandler<T> {
     unsafe fn on_interrupt() {
         cortex_m::asm::dsb();
+        // The line interrupt is one-shot: left enabled, LIF would fire again every frame.
+        T::regs().ier().modify(|w| w.set_lie(false));
         Ltdc::<T>::enable_interrupts(false);
         LTDC_WAKER.wake();
     }
@@ -319,6 +324,7 @@ impl<'d, T: Instance> Ltdc<'d, T, Rgb565> {
             _peri: peri,
             _pins: Some(pins),
             _interface: PhantomData,
+            wake_guard: MaybeWakeGuard::new(PowerMode::Sleep),
         }
     }
 }
@@ -381,6 +387,7 @@ impl<'d, T: Instance> Ltdc<'d, T, Rgb666> {
             _peri: peri,
             _pins: Some(pins),
             _interface: PhantomData,
+            wake_guard: MaybeWakeGuard::new(PowerMode::Sleep),
         }
     }
 }
@@ -456,6 +463,7 @@ impl<'d, T: Instance> Ltdc<'d, T, Rgb888> {
             _peri: peri,
             _pins: Some(pins),
             _interface: PhantomData,
+            wake_guard: MaybeWakeGuard::new(PowerMode::Sleep),
         }
     }
 }
@@ -468,6 +476,7 @@ impl<'d, T: Instance> Ltdc<'d, T, DSI> {
             _peri: peri,
             _pins: None,
             _interface: PhantomData,
+            wake_guard: MaybeWakeGuard::new(PowerMode::Sleep),
         }
     }
 }
@@ -546,14 +555,16 @@ impl<'d, T: Instance, I: Interface> Ltdc<'d, T, I> {
     ///
     /// This does need to be called if init has already been called
     pub fn enable(&mut self) {
+        self.wake_guard.enable();
         T::regs().gcr().modify(|w| w.set_ltdcen(true));
         assert!(T::regs().gcr().read().ltdcen())
     }
 
     /// Unset the enable bit in the control register and assert that it has been disabled
     pub fn disable(&mut self) {
         T::regs().gcr().modify(|w| w.set_ltdcen(false));
-        assert!(!T::regs().gcr().read().ltdcen())
+        assert!(!T::regs().gcr().read().ltdcen());
+        self.wake_guard.disable();
     }
 
     /// Initialise and enable the layer
@@ -691,12 +702,12 @@ impl<'d, T: Instance, I: Interface> Ltdc<'d, T, I> {
         let mut bits = T::regs().isr().read();
 
         // if all clear
-        if !bits.fuif() && !bits.lif() && !bits.rrif() && !bits.terrif() {
+        if !bits.fuif() && !bits.rrif() && !bits.terrif() {
             // wait for interrupt
             poll_fn(|cx| {
                 // quick check to avoid registration if already done.
                 let bits = T::regs().isr().read();
-                if bits.fuif() || bits.lif() || bits.rrif() || bits.terrif() {
+                if bits.fuif() || bits.rrif() || bits.terrif() {
                     return Poll::Ready(());
                 }
 
@@ -716,7 +727,7 @@ impl<'d, T: Instance, I: Interface> Ltdc<'d, T, I> {
                 // need to check condition after register to avoid a race
                 // condition that would result in lost notifications.
                 let bits = T::regs().isr().read();
-                if bits.fuif() || bits.lif() || bits.rrif() || bits.terrif() {
+                if bits.fuif() || bits.rrif() || bits.terrif() {
                     Poll::Ready(())
                 } else {
                     Poll::Pending
```

---

### Incident Patch 2: `1766c8c0` (2026-12-16)
**Commit Message**: Merge pull request #7625 from Finomnis/stm32-ucpd-fixes

stm32/ucpd: fix TX hang after an aborted message, RX loss after an over-long frame, and reject invalid lengths

**File**: `embassy-stm32/CHANGELOG.md` (modified, +3/-0)
```diff
@@ -89,6 +89,9 @@ UCPD:
 - fix: stm32/ucpd: `PdPhy::transmit_with_sop` and `PdPhy::transmit_hardreset` return `TxError::HardReset` without transmitting if a Hard Reset was received that hasn't been reported yet. They started the transmission first, so a message was cut short when its DMA was stopped, or a Hard Reset was sent back.
 - fix: stm32/ucpd: a transmission after a cancelled `PdPhy::transmit` no longer loses its first byte. The cancelled message ran out of data, which left the TX DMA request for its next byte pending, so the next transmission's DMA wrote its first byte before the message started. Every following message was sent corrupted.
 - fix: stm32/ucpd: `PdPhy::transmit` no longer hangs after a cancelled `PdPhy::transmit_hardreset`. The Hard Reset is still sent, and while it is, the UCPD ignores a transmission request without reporting it. `transmit` now waits for the Hard Reset first.
+- fix: stm32/ucpd: `PdPhy::transmit` no longer hangs after a Hard Reset aborted a message. The abort left TXMSGABT set, and while it is, the UCPD ignores TXSEND.
+- fix: stm32/ucpd: a received frame longer than the receive buffer no longer costs the next message. It left a byte in RXDR, which the DMA put in front of the next message, so that one was dropped as `RxError::Overrun` too.
+- change: stm32/ucpd: `PdPhy::transmit_with_sop` returns the new `TxError::InvalidLength` for a message shorter than 2 or longer than 264 bytes. A 0-byte message panicked in the DMA, a 1-byte message always ran out of data, and a length above 1023 was silently truncated by TX_PAYSZR (breaking change).
 
 DTS:
 - change: stm32/dts n6: the driver is no longer available on N6, whose DTS is a different peripheral (breaking change).
```

**File**: `embassy-stm32/src/ucpd.rs` (modified, +38/-6)
```diff
@@ -509,6 +509,10 @@ pub enum TxError {
 
     /// Hard Reset received before or during transmission.
     HardReset,
+
+    /// The message is shorter than a message header (2 bytes) or longer than the largest PD
+    /// message (264 bytes).
+    InvalidLength,
 }
 
 /// Size of the largest message: header, extended header and 260 data bytes of an unchunked
@@ -517,10 +521,9 @@ const MAX_MESSAGE_LEN: usize = 264;
 
 /// Size of an RX buffer: one byte more than the largest message.
 ///
-/// An over-long frame fills the buffer and leaves its next byte in RXDR, which the DMA then puts
-/// at the start of the next buffer. Thanks to the spare byte, that byte always shows up in the
-/// byte count of the next message, even for a message of the largest size, which is then dropped
-/// instead of being returned shifted by one byte.
+/// An over-long frame fills the buffer and leaves its next byte in RXDR. Thanks to the spare byte,
+/// that happens only for frames that are longer than any message, which are dropped, and the
+/// byte left over is cleared up before the next message (see `RxState::on_message_end`).
 const RX_BUFFER_LEN: usize = MAX_MESSAGE_LEN + 1;
 
 /// How often `transmit` checks whether the DMA served a request left by an underrun. On the
@@ -585,6 +588,11 @@ impl<'d, T: Instance> PdPhy<'d, T> {
     /// is still waiting is dropped, and reported as [`RxError::Overrun`] after the waiting one. A
     /// received Hard Reset discards the waiting message, and is reported as [`RxError::HardReset`].
     ///
+    /// The SOP is read when the interrupt handles the end of a message, and the UCPD replaces it as
+    /// soon as the next message starts. If more than one kind of SOP is received and the UCPD
+    /// interrupt is held off for longer than the gap between messages (~300 us), a message may be
+    /// returned with the SOP of the next one.
+    ///
     /// Returns the start of packet type and number of received bytes or an error.
     pub async fn receive_with_sop(&mut self, buf: &mut [u8]) -> Result<(Sop, usize), RxError> {
         let msg = poll_fn(|cx| {
@@ -665,15 +673,26 @@ impl<'d, T: Instance> PdPhy<'d, T> {
         // Dropping `rx` stops the DMA and gives up both buffers.
     }
 
-    /// Transmits an SOP PD message.
+    /// Transmits an SOP PD message. See [`Self::transmit_with_sop`].
     pub async fn transmit(&mut self, buf: &[u8]) -> Result<(), TxError> {
         self.transmit_with_sop(Sop::Sop, buf).await
     }
 
     /// Transmits a PD message with a given SOP.
+    ///
+    /// `buf` holds the message without its CRC, which the UCPD adds: 2 to 264 bytes.
+    ///
+    /// `Ok` means that the message went out, not that the partner received it. On the STM32G071,
+    /// the first message after a Hard Reset that aborted a cancelled transmission may go out with a
+    /// bad CRC.
     pub async fn transmit_with_sop(&mut self, sop: Sop, buf: &[u8]) -> Result<(), TxError> {
         let r = T::REGS;
 
+        // No PD message is shorter than its header or longer than `MAX_MESSAGE_LEN`.
+        if !(2..=MAX_MESSAGE_LEN).contains(&buf.len()) {
+            return Err(TxError::InvalidLength);
+        }
+
         // When a previous transmission was dropped before it had finished it
         // might still be running because there is no way to abort an ongoing
         // message transmission. Wait for it to finish but ignore errors.
@@ -719,10 +738,13 @@ impl<'d, T: Instance> PdPhy<'d, T> {
             }
         }
 
-        // Clear the TX interrupt flags.
+        // Clear the TX interrupt flags. While TXMSGABT is set, which a Hard Reset that aborted a
+        // message leaves, the UCPD ignores TXSEND. If the aborted message had run out of data, the
+        // next message still goes out with a CRC of 0 on the STM32G071, so the partner drops it.
         T::REGS.icr().write(|w| {
             w.set_txmsgdisccf(true);
             w.set_txmsgsentcf(true);
+            w.set_txmsgabtcf(true);
             w.set_txundcf(true);
         });
 
@@ -1105,7 +1127,17 @@ impl RxState {
                 };
                 slot.get_or_insert(error.unwrap_or(RxError::Overrun));
                 self.spare = spare;
+                // A frame too long for the buffer leaves a byte in RXDR, with a DMA request that
+                // neither reading RXDR nor clearing RXNE cancels (seen on the STM32G071). Let the
+                // restarted DMA take it, then restart again, so that the next message starts at the
+                // start of the buffer. Like `stop_reception`, this relies on the request staying
+                // pending, and waits for the DMA to serve it.
+                let leftover = self.dma.received() == RX_BUFFER_LEN && r.sr().read().rxne();
                 self.dma.restart();
+                if leftover {
+                    while r.sr().read().rxne() {}
+                    self.dma.restart();
+                }
             }
         }
     }
```

**File**: `tests/stm32/src/bin/ucpd.rs` (modified, +108/-9)
```diff
@@ -11,7 +11,9 @@ use defmt::{assert, assert_eq};
 use embassy_executor::Spawner;
 use embassy_futures::join::join;
 use embassy_futures::{poll_once, yield_now};
-use embassy_stm32::ucpd::{self, ActivePdPhy, CcPhy, CcPull, CcSel, CcVState, PdPhy, RxBuffers, RxError, Ucpd};
+use embassy_stm32::ucpd::{
+    self, ActivePdPhy, CcPhy, CcPull, CcSel, CcVState, PdPhy, RxBuffers, RxError, TxError, Ucpd,
+};
 use embassy_stm32::{Peri, bind_interrupts, peripherals};
 use embassy_time::{Duration, Timer, block_for, with_timeout};
 
@@ -48,6 +50,10 @@ static LONG_MESSAGE: [u8; 264] = {
 /// Number of times reception is stopped in the middle of `LONG_MESSAGE`, at different points.
 const STOP_STEPS: u64 = 32;
 
+/// Lengths of frames longer than any message: one that fills the RX buffer, one that leaves a byte
+/// over, and longer ones up to the largest that the UCPD can count.
+const OVER_LONG_LENGTHS: [u16; 4] = [265, 266, 300, 1023];
+
 /// A notification between the source and the sink, which run in the same task.
 struct Flag(AtomicBool);
 
@@ -120,6 +126,47 @@ async fn expect_message_after_cancelled_transmission<T: ucpd::Instance>(pd_phy:
     }
 }
 
+/// Sends a frame of `len` bytes from UCPD2, past `transmit`, which rejects over-long frames.
+///
+/// It uses the TX DMA channel of the sink's `PdPhy` (DMA1 channel 4), which the driver has set up,
+/// and must only run while the driver isn't transmitting.
+async fn transmit_over_long(len: u16) {
+    use embassy_stm32::pac::bdma::vals::Dir;
+    use embassy_stm32::pac::ucpd::vals::Txmode;
+    use embassy_stm32::pac::{DMA1, UCPD2};
+
+    static BYTE: u8 = 0x55;
+    let ch = DMA1.ch(3);
+    ch.par().write_value(UCPD2.txdr().as_ptr() as u32);
+    ch.mar().write_value(&BYTE as *const u8 as u32);
+    ch.ndtr().write(|w| w.set_ndt(len.into()));
+    ch.cr().write(|w| {
+        w.set_dir(Dir::FromMemory);
+        w.set_en(true);
+    });
+
+    UCPD2.icr().write(|w| {
+        w.set_txmsgsentcf(true);
+        w.set_txmsgdisccf(true);
+        w.set_txundcf(true);
+    });
+    // SOP
+    UCPD2.tx_ordsetr().write(|w| w.set_txordset(0b10001_11000_11000_11000));
+    UCPD2.tx_payszr().write(|w| w.set_txpaysz(len));
+    UCPD2.cr().modify(|w| {
+        w.set_txmode(Txmode::Packet);
+        w.set_txsend(true);
+    });
+    while !UCPD2.sr().read().txmsgsent() {
+        assert!(!UCPD2.sr().read().txmsgdisc());
+        yield_now().await;
+    }
+    // An underrun would send the frame at its full length anyway, with other bytes.
+    assert!(!UCPD2.sr().read().txund());
+    assert_eq!(ch.ndtr().read().ndt(), 0);
+    ch.cr().write(|w| w.set_en(false));
+}
+
 async fn source(
     mut ucpd: Ucpd<'static, peripherals::UCPD1>,
     rx_dma: Peri<'static, peripherals::DMA1_CH1>,
@@ -133,11 +180,12 @@ async fn source(
     wait_for_vstate(ucpd.cc_phy(), CcVState::Low).await;
 
     // Advertise a higher current by changing the pull-up resistor.
+    SINK_READY.wait().await;
     debug!("source: sink detected, setting 3.0A current pull-up");
     ucpd.cc_phy().set_pull(CcPull::Source3_0A);
 
     let mut rx_buffers = RxBuffers::new();
-    let (_, mut pd_phy) = ucpd.split_pd_phy(rx_dma, tx_dma, Irqs, CcSel::Cc1, &mut rx_buffers);
+    let (_cc_phy, mut pd_phy) = ucpd.split_pd_phy(rx_dma, tx_dma, Irqs, CcSel::Cc1, &mut rx_buffers);
 
     // Listen for an incoming message
     debug!("source: wait for message from sink");
@@ -193,6 +241,33 @@ async fn source(
     let n = unwrap!(pd_phy.receive(snk_to_src_buf.as_mut()).await);
     assert_eq!(&snk_to_src_buf[..n], MESSAGES[2].as_slice());
 
+    // The sink's Hard Reset aborts a cancelled long message, and its next messages arrive. The
+    // first may go out with a bad CRC (see `transmit_with_sop`), the second must arrive intact.
+    debug!("source: receiving after a hard reset that aborted a message");
+    let mut r = pd_phy.receive(snk_to_src_buf.as_mut()).await;
+    if matches!(r, Err(RxError::Crc)) {
+        // The cut long message.
+        r = pd_phy.receive(snk_to_src_buf.as_mut()).await;
+    }
+    assert!(matches!(r, Err(RxError::HardReset)));
+    match pd_phy.receive(snk_to_src_buf.as_mut()).await {
+        Ok(n) => assert_eq!(&snk_to_src_buf[..n], MESSAGES[0].as_slice()),
+        r => assert!(matches!(r, Err(RxError::Crc))),
+    }
+    let n = unwrap!(pd_phy.receive(snk_to_src_buf.as_mut()).await);
+    assert_eq!(&snk_to_src_buf[..n], MESSAGES[1].as_slice());
+
+    // The sink sends frames longer than any message, and its message after each arrives intact.
+    // The buffer holds any frame that the driver could wrongly accept, so that `Overrun` can only
+    // mean that it rejected the frame.
+    debug!("source: receiving over-long frames");
+    let mut buf = [0_u8; 265];
+    for _ in OVER_LONG_LENGTHS {
+        assert!(matches!(pd_phy.receive(&mut buf).await, Err(RxError::Overrun)));
+        let n = unwrap!(pd_phy.receive(&mut buf).await);
+        assert_eq!(&buf[..n], MESSAGES[0].as_s
```

---

### Incident Patch 3: `ea66fbdf` (2026-12-16)
**Commit Message**: Merge pull request #7838 from brainstorm/wiznet-w6300-fixes

embassy-net-wiznet: W6300 MAC filter, 16 KiB socket buffers, single header write

**File**: `embassy-net-wiznet/CHANGELOG.md` (modified, +1/-0)
```diff
@@ -8,6 +8,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 <!-- next-header -->
 ## Unreleased - ReleaseDate
 
+- Fixed MAC filter, switch to 16KiB RX buffer and single header write.
 - Fixed a corrupted frame size header desynchronising RX: the received data is now discarded instead of skipped by the bogus size
 - Fixed the runner starving other tasks while waiting for TX buffer space, or while INTn is asserted but no frame can be read (e.g. controller held in reset or SPI failing)
 
```

**File**: `embassy-net-wiznet/src/chip/w6300.rs` (modified, +13/-26)
```diff
@@ -51,11 +51,10 @@ impl super::SealedChip for W6300 {
     // Sn_IRCLR (Sn_IR Clear Register)
     const SOCKET_INTR_CLR: Self::Address = (RegisterBlock::Socket0, 0x0028);
 
-    // MACRAW mode. See Page 57 of https://docs.wiznet.io/pdf-viewer?file=%2Fassets%2Ffiles%2F20251204_W6300_DS_V101E-4f4cd2e75de8d76f51a741f6a492ea01.pdf
-    // Note: Bit 7 is MAC filter. On the W5500 this is normally turned ON however the W6300 will not successfully retrieve an IP address with this enabled. Disabling for now and will have live with the extra noise.
-    const SOCKET_MODE_VALUE: u8 = 0b0000_0111;
+    // MACRAW mode with MAC filtering. See Page 57 of https://docs.wiznet.io/pdf-viewer?file=%2Fassets%2Ffiles%2F20251204_W6300_DS_V101E-4f4cd2e75de8d76f51a741f6a492ea01.pdf
+    const SOCKET_MODE_VALUE: u8 = 0b1000_0111;
 
-    const BUF_SIZE: u16 = 0x1000;
+    const BUF_SIZE: u16 = 0x4000;
     const AUTO_WRAP: bool = true;
 
     fn rx_addr(addr: u16) -> Self::Address {
@@ -71,30 +70,18 @@ impl super::SealedChip for W6300 {
         address: Self::Address,
         data: &mut [u8],
     ) -> Result<(), SPI::Error> {
-        let instruction_phase = [address.0 as u8];
-        let address_phase = address.1.to_be_bytes();
-        let dummy_phase = [0u8];
-        let operations = &mut [
-            Operation::Write(&instruction_phase),
-            Operation::Write(&address_phase),
-            Operation::Write(&dummy_phase),
-            Operation::TransferInPlace(data),
-        ];
-        spi.transaction(operations).await
+        let [addr_hi, addr_lo] = address.1.to_be_bytes();
+        // Instruction, address and dummy phases.
+        let header = [address.0 as u8, addr_hi, addr_lo, 0];
+        spi.transaction(&mut [Operation::Write(&header), Operation::Read(data)])
+            .await
     }
 
     async fn bus_write<SPI: SpiDevice>(spi: &mut SPI, address: Self::Address, data: &[u8]) -> Result<(), SPI::Error> {
-        // Set the Write Access Bit
-        let instruction_phase = [(address.0 as u8) | 0b0010_0000];
-        let address_phase = address.1.to_be_bytes();
-        let dummy_phase = [0u8];
-
-        let operations = &mut [
-            Operation::Write(&instruction_phase),
-            Operation::Write(&address_phase),
-            Operation::Write(&dummy_phase),
-            Operation::Write(data),
-        ];
-        spi.transaction(operations).await
+        let [addr_hi, addr_lo] = address.1.to_be_bytes();
+        // Instruction (with the Write Access Bit set), address and dummy phases.
+        let header = [(address.0 as u8) | 0b0010_0000, addr_hi, addr_lo, 0];
+        spi.transaction(&mut [Operation::Write(&header), Operation::Write(data)])
+            .await
     }
 }
```

#### Recent Merged Pull Requests:
- **PR #7840** (2026-12-16): stm32/usb: send single-buffered isochronous IN at the next poll (@buda-gotivac)
- **PR #7839** (closed): embassy-net-wiznet: check MAC address after writing it (@brainstorm)
- **PR #7838** (2026-12-16): embassy-net-wiznet: W6300 MAC filter, 16 KiB socket buffers, single header write (@brainstorm)
- **PR #7837** (2026-12-16): stm32/usb: keep the chip in Sleep while USB is in use (@Dirbaio)
- **PR #7836** (2026-12-16): rp/pio: Bypass the input syncroniser on MISO (SPI speed bottleneck on WizNet W6300 ICs). (@brainstorm)
- **PR #7835** (2026-12-16): nrf: change egu peripheral into per-channel type (@lulf)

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

## X. stm32/ltdc, stm32/dma2d: line interrupt, RGB888 size and low-power

**RULE**:
When implementing operations in `embassy-stm32/CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in embassy-rs/embassy. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bf4bdc62`: stm32/ltdc, stm32/dma2d: line interrupt, RGB888 size and low-power. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `embassy-stm32/CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
LTDC / DMA2D:
- fix: stm32/ltdc: `set_buffer` no longer panics (`unreachable!`) after `wait_line`. The line interrupt is now one-shot and `set_buffer` ignores the line flag.
- fix: stm32/dma2d: `PixelFormat::Rgb888` is 3 bytes (6 nibbles) per pixel, so `Buffer2D::region` points at the right pixel.

- fix: stm32/ltdc: an enabled LTDC keeps the chip in Sleep. In Stop the pixel clock stopped and the display froze.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bf4bdc62` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
