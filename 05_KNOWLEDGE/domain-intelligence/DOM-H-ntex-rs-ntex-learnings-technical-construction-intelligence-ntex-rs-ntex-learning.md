# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: ntex-rs-ntex-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ntex-rs-ntex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T23:58:46.587Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ntex-rs-ntex-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ntex-rs-ntex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T23:58:46.587Z`  
> **Learning ID**: `LEARN-EVO-ntex-rs-ntex-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), F (Design Intelligence), B (Product Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ntex-rs-ntex-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/ntex-rs-ntex-learnings.md`  
> **Source**: github ([https://github.com/ntex-rs/ntex](https://github.com/ntex-rs/ntex))  
> **Source Version**: `92e1c1d4`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-13T23:58:35.967Z  
> **Learning ID**: `learn-github-ntex-rs-ntex`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): ntex-rs/ntex

> **Canonical Artifact**: `07_PROJECT_LEARNING/ntex-rs-ntex-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/ntex-rs/ntex](https://github.com/ntex-rs/ntex))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-13T23:58:35.962Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ntex-rs/ntex`
- **Description**: framework for composable networking services 
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 2575 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `ntex-error/src/utils.rs`
```
use std::task::{Context, Poll};
use std::{borrow::Cow, cell::RefCell, convert, error::Error as StdError, fmt, io, path, pin::Pin};

use ntex_bytes::ByteString;

use crate::{Error, ErrorDiagnostic, ResultType};

/// The retry policy of the error.
pub trait Retryable {
    /// Returns `true` if the failed operation can be retried.
    fn is_retryable(&self) -> bool;
}

impl<E: Retryable> Retryable for Error<E> {
    fn is_retryable(&self) -> bool {
        self.inner.error.is_retryable()
    }
}

impl<T, E> Retryable for Result<T, E>
where
    E: Retryable,
{
    fn is_retryable(&self) -> bool {
        match self {
            Ok(_) => false,
            Err(err) => err.is_retryable(),
        }
    }
}

/// Helper type holding a result classification signature.
#[derive(Copy, Clone, Debug, PartialEq, Eq)]
pub struct ResultSignature(pub &'static str);

impl ResultSignature {
    /// Creates a new `ResultSignature`.
    pub fn new(sig: &'static str) -> Self {
        Self(sig)
    }

    /// Returns a stable identifier for the result classification.
    pub fn signature(self) -> &'static str {
        self.0
    }
}

impl<'a, E: ErrorDiagnostic> From<&'a E> for ResultSignature {
    fn from(err: &'a E) -> Self {
        ResultSignature::new(err.signature())
    }
}

impl<'a, T, E: ErrorDiagnostic> From<&'a Result<T, E>> for ResultSignature {
    fn from(result: &'a Result<T, E>) -> Self {
        match result {
            Ok(_) => ResultSignature(ResultType::Success.as_str()),
            Err(err) => ResultSignature(err.signature()),
        }
    }
}

impl ErrorDiagnostic for convert::Infallible {
    fn signature(&self) -> &'static str {
        unreachable!()
    }
}

impl ErrorDiagnostic for io::Error {
    fn signature(&self) -> &'static str {
        match self.kind() {
            io::ErrorKind::InvalidData => "std-io-InvalidData",
            io::ErrorKind::InvalidInput => "std-io-InvalidInput",
            io::ErrorKind::Unsupported => "std-io-Unsupported",
            io::ErrorKind::UnexpectedEof => "std-io-UnexpectedEof",
            io::ErrorKind::BrokenPipe => "std-io-BrokenPipe",
            io::ErrorKind::ConnectionReset => "std-io-ConnectionReset",
            io::ErrorKind::ConnectionAborted => "std-io-ConnectionAborted",
            io::ErrorKind::NotConnected => "std-io-NotConnected",
            io::ErrorKind::TimedOut => "std-io-TimedOut",
            _ => "std-io-Error",
        }
    }
}

/// Marker diagnostic type representing a successful result.
///
/// Its signature is [`ResultType::Success`].
#[derive(Copy, Clone, PartialEq, Eq, Hash, Debug)]
pub struct Success;

impl StdError for Success {}

impl ErrorDiagnostic for Success {
    fn signature(&self) -> &'static str {
        ResultType::Success.as_str()
    }
}

impl fmt::Display for Success {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "Success")
    }
}

/// Executes a future and ensures an error service is set.
///
/// If the error does not already have a service, the provided service is assigned.
pub fn with_service<F, T, E>(svc: &'static str, fut: F) -> impl Future<Output = F::Output>
where
    F: Future<Output = Result<T, Error<E>>>,
    E: ErrorDiagnostic + Clone,
{
    WithService { fut, svc }
}

pin_project_lite::pin_project! {
    struct WithService<F> {
        #[pin]
        fut: F,
        svc: &'static str,
    }
}

impl<F, T, E> Future for WithService<F>
where
    F: Future<Output = Result<T, Error<E>>>,
    E: ErrorDiagnostic + Clone,
{
    type Output = F::Output;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        let this = self.project();
        let svc = *this.svc;
        this.fut.poll(cx).map_err(|err| {
            if err.service().is_none() {
                err.with_service(svc)
            } else {
                err
            }
        })
    }
}

/// Generates a Rust module path from the given source file path.
///
/// The path is resolved relative to the crate directory (the parent of `src`),
/// e.g. `/p/my-crate/src/net/io.rs` becomes `my_crate::net::io`.
pub fn module_path(file_path: &str) -> ByteString {
    module_path_ext("", "", "::", "", file_path)
}

/// Generates a Rust module path from the given source file path,
/// prepending `prefix`.
pub fn module_path_prefix(prefix: &'static str, file_path: &str) -> ByteString {
    module_path_ext(prefix, "", "::", "", file_path)
}

/// Generates a `/`-separated file path relative to the crate's parent directory.
///
/// e.g. `/p/my-crate/src/net/io.rs` becomes `my-crate/src/net/io.rs`.
pub fn module_path_fs(file_path: &str) -> ByteString {
    module_path_ext("", "/src", "/", ".rs", file_path)
}

fn module_path_ext(
    prefix: &'static str,
    mod_sep: &'static str,
    sep: &'static str,
    suffix: &'static str,
    file_path: &str,
) -> ByteString {
    type HashMap<K, V> = std::collections::HashMap<K, V, foldhash::fast::RandomState>;
    type Key = (&'static str, &'static str, &'static str, &'static str);
    thread_local! {
        static CACHE: RefCell<HashMap<Key, HashMap<String, ByteString>>> = RefCell::new(HashMap::default());
    }

    let key = (prefix, mod_sep, sep, suffix);
    let cached = CACHE.with(|cache| {
        if let Some(c) = cache.borrow().get(&key) {
            c.get(file_path).cloned()
        } else {
            None
        }
    });

    if let Some(cached) = cached {
        cached
    } else {
        let normalized_file_path = normalize_file_path(file_path);
        let (module_name, module_root) = module_root_from_file(mod_sep, &normalized_file_path);
        let module = module_path_from_file_with_root(
            prefix,
            sep,
            &normalized_file_path,
            &module_name,
            &module_root,
            suffix,
        );

        let _ = CACHE.with(|cache| {
            cache
                .borrow_mut()
                .entry(key)
                .or_default()
                .insert(file_path.to_string(), module.clone())
        });
        module
    }
}

fn normalize_file_path(file_path: &str) -> String {
    let path = path::Path::new(file_path);
    if path.is_absolute() {
        return path.to_string_lossy().into_owned();
    }

    match std::env::current_dir() {
        Ok(cwd) => cwd.join(path).to_string_lossy().into_owned(),
        Err(_) => file_path.to_string(),
    }
}

fn module_root_from_file(mod_sep: &str, file_path: &str) -> (String, path::PathBuf) {
    let normalized = file_path.replace('\\', "/");
    if let Some((root, _)) = normalized.rsplit_once("/src/") {
        let mut root = path::PathBuf::from(root);
        let mod_name = root
            .file_name()
            .map_or(Cow::Borrowed("crate"), |s| s.to_string_lossy());
        let mod_name = if mod_sep.is_empty() {
            mod_name.replace('-', "_")
        } else {
            mod_name.to_string()
        };
        root.push("src");
        return (format!("{mod_name}{mod_sep}"), root);
    }

    let path = path::Path::new(file_path)
        .parent()
        .map_or_else(|| path::PathBuf::from("."), path::Path::to_path_buf);

    let m = path
        .parent()
        .and_then(|p| p.file_name())
        .map_or_else(|| Cow::Borrowed("crate"), |p| p.to_string_lossy());

    (format!("{m}{mod_sep}"), path)
}

fn module_path_from_file(sep: &str, file_path: &str) -> String {
    let normalized = file_path.replace('\\', "/");
    let relative = normalized
        .split_once("/src/")
        .map_or(normalized.as_str(), |(_, tail)| tail);

    if relative == "lib.rs" || relative == "main.rs" {
        return relative.to_string();
    }

    let without_ext = relative.strip_suffix(".rs").unwrap_or(relative);
    if without_ext.ends_with("/mod") {
        let parent = without_ext.strip_suffix("/mod").unwrap_or(without_ext);
        let parent = parent.trim_matches('/');
        return parent.replace('/', sep);
    }

    let module = without_ext.trim_matches('/').replace('/', sep);
    if module.is_empty() {
        "crate".to_string()
    } else {
        module
    }
}

fn module_path_from_file_with_root(
    prefix: &str,
    sep: &str,
    file_path: &str,
    module_name: &str,
    module_root: &path::Path,
    suffix: &str,
) -> ByteString {
    let normalized = file_path.replace('\\', "/");
    let module_root_norm = module_root.to_string_lossy().replace('\\', "/");
    // filesystem roots (`/`, `C:/`) already end with a separator
    let module_root_norm = module_root_norm.trim_end_matches('/');

    let Some(relative) = normalized.strip_prefix(&(module_root_norm.to_string() + "/")) else {
        return format!(
            "{prefix}{module_name}{sep}{}{suffix}",
            module_path_from_file(sep, file_path)
        )
        .into();
    };
    if relative == "lib.rs" || relative == "main.rs" {
        return ByteString::from(format!("{prefix}{module_name}{sep}{relative}"));
    }

    let without_ext = relative.strip_suffix(".rs").unwrap_or(relative);
    if without_ext.ends_with("/mod") {
        let parent = without_ext.strip_suffix("/mod").unwrap_or(without_ext);
        let parent = parent.trim_matches('/');
        return format!(
            "{prefix}{module_name}{sep}{}{sep}mod{suffix}",
            parent.replace('/', sep)
        )
        .into();
    }

    let module = without_ext.trim_matches('/').replace('/', sep);
    if module.is_empty() {
        ByteString::from(format!("{prefix}{module_name}{suffix}"))
    } else {
        format!("{prefix}{module_name}{sep}{module}{suffix}").into()
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    /// STATEMENT: `module_path` maps a source file path to a Rust module path, and
    /// `module_path_fs` to a crate-relative file path, on Unix and Windows separators.
    ///
    /// HOW:
    /// - Convert `lib.rs`, `main.rs`, `mod.rs`, nested and degenerate paths; expect the
    ///   documented module names, including the `crate` fallback.
 
```

### Core Architecture Module: `ntex-io/src/io/state.rs`
```
use std::task::{Context, Poll};
use std::{fmt, future::poll_fn, hash, io, ptr};

#[cfg(feature = "tracker")]
use ntex_bytes::BytesTracker;
use ntex_bytes::{BytePageSize, BytesMut};
use ntex_service::cfg::Cfg;

#[cfg(feature = "tracker")]
use crate::cfg::BufTracker;
use crate::cfg::IoConfig;
use crate::metrics::IoMetrics;
use crate::ops::Id;
use crate::utils::{WriteDeadline, write_timed_out};
use crate::waiters::{TAG_WRITE, WriteGuard};

use super::{Close, IoState, RD_SHRINK_BATCHES};

impl IoState {
    pub(crate) fn id(&self) -> Id {
        self.id.get()
    }

    /// Returns the connection's I/O configuration.
    ///
    /// The reference must not be used after [`Io::set_config`](crate::Io::set_config).
    #[inline]
    pub(crate) fn cfg(&self) -> &Cfg<IoConfig> {
        // SAFETY: replaced only by `Io::set_config()`, which requires that no
        // reference into the previous configuration is live
        unsafe { &*self.cfg.get() }
    }

    pub(crate) fn tag(&self) -> &'static str {
        self.cfg().tag()
    }

    /// Checks whether the `Io` that owned the filter chain has been dropped.
    pub(crate) fn is_io_dropped(&self) -> bool {
        self.filter_kind.get() == super::FilterKind::Unset
    }

    pub(crate) fn notify_timeout(&self) {
        if self.flags.check_dispatcher_timeout_unset() {
            self.wake_dispatch_task();
            log::trace!("{}: Timer, notify dispatcher", self.cfg().tag());
        }
    }

    /// Notifies the dispatcher about the expiry of its registered timer.
    pub(crate) fn notify_timer_expired(&self) {
        self.flags.set_timer_expired();
        self.notify_timeout();
    }

    /// Wakes the disconnect waiters and all public waker slots.
    pub(crate) fn notify_disconnect(&self) {
        self.extensions.wake_all();
    }

    /// Get the current I/O error.
    pub(crate) fn error(&self) -> Option<io::Error> {
        if let Some(err) = self.error.take() {
            let cloned = if let Some(code) = err.raw_os_error() {
                io::Error::from_raw_os_error(code)
            } else {
                io::Error::new(err.kind(), format!("{err}"))
            };
            self.error.set(Some(cloned));
            Some(err)
        } else {
            None
        }
    }

    /// Returns the current I/O error, or creates a `NotConnected` error.
    pub(crate) fn error_or_disconnected(&self) -> io::Error {
        self.error()
            .unwrap_or_else(|| io::Error::new(io::ErrorKind::NotConnected, "Disconnected"))
    }

    pub(crate) fn filters_stopped(&self) {
        // the shutdown deadline carries over into the transport shutdown
        // phase, so that a single `shutdown_timeout` bounds both phases
        self.flags.enter_transport_shutdown();
        self.wake_read_task();
        self.wake_write_task();
        self.wake_dispatch_task();
        self.wake_write_waiters();
    }

    fn set_error(&self, err: Option<io::Error>) {
        if let Some(err) = err {
            if let Some(current) = self.error.take() {
                self.error.set(Some(current));
            } else {
                self.error.set(Some(err));
            }
        }
    }

    pub(crate) fn set_shutdown_error(&self, err: io::Error) {
        self.set_error(Some(err));
    }

    /// Force-closes the connection, aborting it instead of closing gracefully.
    ///
    /// This is the only path that makes the transport report
    /// [`Readiness::Terminate`](crate::Readiness::Terminate). Terminations that
    /// come from a failure rather than from an explicit request go through
    /// [`terminate_connection`](Self::terminate_connection) and let the
    /// transport close the connection gracefully.
    pub(crate) fn force_close_connection(&self) {
        self.begin_terminate(None, true);
    }

    pub(crate) fn terminate_connection(&self, err: Option<io::Error>) {
        self.begin_terminate(err, false);
    }

    /// Moves the connection onto the termination path and runs the teardown
    /// work, which only the first call to get here performs.
    fn begin_terminate(&self, err: Option<io::Error>, force: bool) {
        self.set_error(err);
        if self.flags.begin_terminate(force) {
            log::trace!("{}: Terminate io", self.cfg().tag());
            // buffers held by the transport are gone with it
            self.wr_inflight.set(0);
            self.wake_read_task();
            self.wake_write_task();
            self.wake_dispatch_task();
            self.wake_write_waiters();
            self.handle.take();
        }
        if force {
            // an aborted transport does not write buffered output
            self.discard_output();
        }
    }

    pub(crate) fn stop_connection(&self, err: Option<io::Error>) {
        if !self.flags.is_closed() {
            log::trace!("{}: Stop io with error {:?}", self.cfg().tag(), err);
            self.set_error(err);
            self.flags.set_stopped();
            // nothing can deliver buffered output anymore, buffers held by
            // the transport are gone with it
            self.discard_output();
            self.wake_read_task();
            self.wake_write_task();
            self.wake_dispatch_task();
            self.wake_write_waiters();
            self.notify_disconnect();
            self.handle.take();
        }
    }

    /// Frees output that can not be delivered anymore, see
    /// [`is_output_discarded`](Self::is_output_discarded).
    fn discard_output(&self) {
        self.wr_inflight.set(0);
        // with a buffer in use, its user updates the buffered size afterwards
        if self.buffer.discard_write() {
            self.sync_write_buffered();
        }
    }

    /// Whether the transport is gone or aborts the connection, so that output
    /// can not be delivered anymore.
    pub(crate) fn is_output_discarded(&self) -> bool {
        self.flags.is_closed() || self.flags.is_force_closing()
    }

    /// Gracefully shuts down the read and write I/O tasks.
    pub(crate) fn start_shutdown(&self) {
        if self.flags.is_active() {
            log::trace!(
                "{}: Initiate io shutdown {:?}",
                self.cfg().tag(),
                self.flags
            );
            self.flags.enter_filters_stopping();
            self.wake_read_task();
            self.wake_write_task();
        }
    }

    /// Acquires an empty read buffer of the connection's read page size from
    /// the thread-local page cache.
    pub(crate) fn get_read_buf(&self) -> BytesMut {
        #[cfg(feature = "tracker")]
        if let Some(t) = self.buf_tracker() {
            return BytesMut::with_page_size_in(self.rd_size.get(), t);
        }
        BytesMut::with_page_size(self.rd_size.get())
    }

    /// Returns the tracker charged with new read buffers.
    ///
    /// A shared tracker is borrowed from the config, a per-connection
    /// tracker is created on first use. The reference must not be used after
    /// [`Io::set_config`](crate::Io::set_config).
    #[cfg(feature = "tracker")]
    pub(crate) fn buf_tracker(&self) -> Option<&BytesTracker> {
        match self.cfg().buf_tracker() {
            BufTracker::Disabled => None,
            BufTracker::Shared(t) => Some(t),
            BufTracker::PerConnection => {
                let slot = self.rd_tracker.get();
                // SAFETY: the slot is written only while it is empty or by
                // `set_config`, so no reference to its value is live
                unsafe {
                    if (*slot).is_none() {
                        *slot = Some(BytesTracker::new());
                    }
                    (*slot).as_ref()
                }
            }
        }
    }

    /// Switches the read buffer tracker to the mode of `cfg`, before it
    /// replaces the current config.
    ///
    /// The read buffers held by the stack are charged to the new tracker.
    #[cfg(feature = "tracker")]
    pub(super) fn update_buf_tracker(&self, cfg: &IoConfig) {
        // SAFETY: `set_config` requires that no reference obtained from
        // `buf_tracker` is live
        let slot = unsafe { &mut *self.rd_tracker.get() };
        match cfg.buf_tracker() {
            BufTracker::Disabled => *slot = None,
            BufTracker::Shared(t) => {
                *slot = None;
                self.buffer.set_buf_tracker(t);
            }
            BufTracker::PerConnection => {
                if !matches!(self.cfg().buf_tracker(), BufTracker::PerConnection) {
                    let t = slot.insert(BytesTracker::new());
                    self.buffer.set_buf_tracker(t);
                }
            }
        }
    }

    /// Returns the page size of new read buffers.
    #[cfg(test)]
    pub(crate) fn read_size(&self) -> BytePageSize {
        self.rd_size.get()
    }

    /// Resets the read page size to the configured min.
    pub(super) fn reset_read_size(&self) {
        self.rd_size.set(self.cfg().read_size_min());
        self.rd_batch.set(0);
        self.rd_small.set(0);
    }

    /// Adapts the read page size to a transport read of `nbytes`.
    ///
    /// Reads that fill their buffer most likely leave more input behind, so
    /// they and the read that follows them form one batch. A batch larger
    /// than the page capacity grows the page size to fit it, up to the
    /// configured max. After [`RD_SHRINK_BATCHES`] batches in a row that fit
    /// in half of the next smaller page, the page size shrinks by one step,
    /// down to the configured min.
    pub(crate) fn track_read(&self, nbytes: usize, full: bool) {
        let batch = self.rd_batch.get().saturating_add(as_u32(nbytes));
        let size = self.rd_size.get();
        if full {
            self.rd_batch.set(batch);
            if batch as usize > size.capacity() {
                self.grow_read_size(batch as usize);
            }
            return;
        }

        self.rd_batch.set(0);
        
```

### Core Architecture Module: `ntex-io/src/utils.rs`
```
use std::cell::Cell;
use std::io;
use std::rc::Rc;
use std::task::{Context, Poll, Waker};

use ntex_rt::LocalWaker;
use ntex_service::state::{RequestState, State};
use ntex_util::time::{Seconds, Sleep};

use crate::waiters::{WaiterEntry, Waiters};
use crate::{Filter, Io, IoBoxed, IoCallbacks};

/// Result of a single decode attempt.
#[derive(Clone, Debug, Eq, PartialEq, Ord, PartialOrd, Hash)]
pub struct Decoded<T> {
    /// The decoded item, or `None` when the codec needs more input.
    pub item: Option<T>,
    /// Bytes left in the application-facing read buffer after the attempt.
    pub remains: usize,
    /// Bytes consumed from the read buffer by the attempt.
    pub consumed: usize,
}

/// Result of decoding buffered items into a `Vec`.
///
/// Returned by [`IoRef::decode_items`](crate::IoRef::decode_items) and
/// [`Io::poll_recv_decode_items`](crate::Io::poll_recv_decode_items).
#[derive(Copy, Clone, Debug, Default, Eq, PartialEq, Hash)]
pub struct DecodedItems {
    /// Number of items appended to the destination.
    pub items: usize,
    /// Bytes left in the application-facing read buffer after decoding.
    pub remains: usize,
    /// Bytes consumed by the last decode attempt when it produced no item,
    /// for example a partial frame the codec keeps internally, otherwise 0.
    pub consumed: usize,
}

// capacity of the wake buffer kept for reuse
const MAX_SPARE_WAKERS: usize = 1024;

#[derive(Default)]
pub(crate) struct Extensions {
    // tasks waiting for io events, by tag, allocated on first registration
    waiters: Cell<Option<Box<Waiters>>>,
    // filter callbacks registered for io events
    callbacks: Cell<Option<Rc<dyn IoCallbacks>>>,
}

impl Extensions {
    /// Runs `f` with the waiters, allocating them if needed.
    ///
    /// The waiters are taken out while `f` runs, so `f` must not run user
    /// code, wakers are woken and dropped by the caller after `f`.
    fn with_waiters<F, R>(&self, f: F) -> R
    where
        F: FnOnce(&mut Waiters) -> R,
    {
        let mut waiters = self.waiters.take().unwrap_or_default();
        let result = f(&mut waiters);
        self.waiters.set(Some(waiters));
        result
    }

    /// Runs `f` with the waiters if they are allocated, see [`Self::with_waiters`].
    fn with_waiters_opt<F, R>(&self, f: F) -> Option<R>
    where
        F: FnOnce(&mut Waiters) -> R,
    {
        let mut waiters = self.waiters.take()?;
        let result = f(&mut waiters);
        self.waiters.set(Some(waiters));
        Some(result)
    }

    /// Registers the waker of the waiter, a woken waiter gets a new entry.
    pub(super) fn register_waker(&self, waiter: &WaiterEntry, waker: &Waker) {
        let replaced = self.with_waiters(|waiters| {
            if let Some(id) = waiter.id.get()
                && let Some(replaced) = waiters.update(id, waker)
            {
                replaced
            } else {
                waiter.id.set(Some(waiters.register(waiter.tag, waker)));
                None
            }
        });
        drop(replaced);
    }

    /// Registers the waiter, or reports that its registration was woken.
    ///
    /// A reported wake clears the registration, the next poll registers again.
    pub(super) fn poll_waker(&self, waiter: &WaiterEntry, waker: &Waker) -> Poll<()> {
        let (result, replaced) = self.with_waiters(|waiters| match waiter.id.get() {
            None => {
                waiter.id.set(Some(waiters.register(waiter.tag, waker)));
                (Poll::Pending, None)
            }
            Some(id) => {
                if let Some(replaced) = waiters.update(id, waker) {
                    (Poll::Pending, replaced)
                } else {
                    waiter.id.set(None);
                    (Poll::Ready(()), None)
                }
            }
        });
        drop(replaced);
        result
    }

    /// Removes the waiter entry unless it is woken.
    pub(super) fn remove_waker(&self, waiter: &WaiterEntry) {
        if let Some(id) = waiter.id.take() {
            let waker = self.with_waiters_opt(|waiters| waiters.remove(id, waiter.tag));
            drop(waker);
        }
    }

    /// Wakes and removes all wakers of the tag.
    pub(super) fn wake(&self, tag: usize) {
        self.wake_with(|waiters, wakers| waiters.take(tag, wakers));
    }

    /// Wakes and removes all wakers.
    pub(super) fn wake_all(&self) {
        self.wake_with(Waiters::take_all);
    }

    /// Collects wakers with `f` and wakes them once the waiters are put back.
    ///
    /// The wakers are collected into a per-thread buffer that is reused
    /// across wakes, a nested wake allocates its own.
    fn wake_with<F>(&self, f: F)
    where
        F: FnOnce(&mut Waiters, &mut Vec<LocalWaker>),
    {
        thread_local! {
            // boxed, so taking and returning the buffer moves a single pointer
            #[allow(clippy::box_collection)]
            static WAKERS: Cell<Option<Box<Vec<LocalWaker>>>> = const { Cell::new(None) };
        }

        let Some(mut waiters) = self.waiters.take() else {
            return;
        };
        let mut wakers = WAKERS
            .try_with(Cell::take)
            .ok()
            .flatten()
            .unwrap_or_default();
        f(&mut waiters, &mut wakers);
        self.waiters.set(Some(waiters));

        wakers.drain(..).for_each(LocalWaker::wake);
        if wakers.capacity() <= MAX_SPARE_WAKERS {
            let _ = WAKERS.try_with(|spare| spare.set(Some(wakers)));
        }
    }

    #[cfg(test)]
    pub(super) fn wakers_len(&self) -> usize {
        self.with_waiters_opt(|waiters| waiters.len()).unwrap_or(0)
    }

    pub(super) fn register_filter_callbacks<T: IoCallbacks + 'static>(&self, cb: T) {
        drop(self.callbacks.replace(Some(Rc::new(cb))));
    }

    pub(super) fn take_callbacks(&self) -> Option<Rc<dyn IoCallbacks>> {
        self.callbacks.take()
    }

    /// Calls `f` with the registered callbacks.
    ///
    /// The callbacks stay registered while `f` runs, they may be replaced
    /// or taken by `f` and are dropped once `f` returns.
    pub(crate) fn with_callbacks<F>(&self, f: F)
    where
        F: FnOnce(&dyn IoCallbacks),
    {
        let callbacks = self.callbacks.take();
        let cb = callbacks.clone();
        self.callbacks.set(callbacks);
        if let Some(cb) = cb {
            f(cb.as_ref());
        }
    }
}

impl<F> RequestState<Io<F>> for Io<F> {
    type State = ();

    #[inline]
    fn unpack(self) -> ((), Io<F>) {
        ((), self)
    }
}

impl<F: Filter> RequestState<IoBoxed> for Io<F> {
    type State = ();

    #[inline]
    fn unpack(self) -> ((), IoBoxed) {
        ((), self.boxed())
    }
}

impl RequestState<IoBoxed> for IoBoxed {
    type State = ();

    #[inline]
    fn unpack(self) -> ((), IoBoxed) {
        ((), self)
    }
}

impl<F: Filter, St: 'static> RequestState<IoBoxed> for State<St, Io<F>> {
    type State = St;

    #[inline]
    fn unpack(self) -> (St, IoBoxed) {
        let State { req, state } = self;
        (state, req.boxed())
    }
}

/// Deadline for a wait on output, started lazily on the first wait.
pub(crate) struct WriteDeadline {
    timeout: Seconds,
    sleep: Option<Sleep>,
}

impl WriteDeadline {
    /// Creates a deadline, a zero timeout never expires.
    pub(crate) fn new(timeout: Seconds) -> Self {
        Self {
            timeout,
            sleep: None,
        }
    }

    pub(crate) fn poll_expired(&mut self, cx: &mut Context<'_>) -> bool {
        if self.timeout.is_zero() {
            false
        } else {
            let timeout = self.timeout;
            self.sleep
                .get_or_insert_with(|| Sleep::new(timeout.into()))
                .poll_elapsed(cx)
                .is_ready()
        }
    }
}

pub(crate) fn write_timed_out() -> io::Error {
    io::Error::new(io::ErrorKind::TimedOut, "Write timeout")
}

#[cfg(test)]
mod tests {
    use std::sync::{Arc, atomic::AtomicUsize, atomic::Ordering};
    use std::task::Wake;

    use ntex_bytes::BytePageSize;
    use ntex_service::cfg::SharedCfg;

    use super::*;
    use crate::{Sealed, buf::Stack, filter::NullFilter, testing::IoTest};

    #[derive(Debug)]
    struct NoopNotify;

    impl ntex_rt::Notify for NoopNotify {
        fn notify(&self) -> io::Result<()> {
            Ok(())
        }
    }

    struct Wrapped {
        inner: Waker,
        notifications: Arc<AtomicUsize>,
    }

    impl Wake for Wrapped {
        fn wake(self: Arc<Self>) {
            self.notifications.fetch_add(1, Ordering::Relaxed);
            self.inner.wake_by_ref();
        }
    }

    /// STATEMENT: Local waiter delivery, removal, and runtime shutdown release native task handles.
    ///
    /// HOW:
    /// - Register three runtime tasks, replace one waker with a wrapper, and wake its tag.
    /// - Check selective completion, remove and re-register the remaining waiter, then shut down.
    /// - Verify all tasks finish and no task-owned extension references remain.
    #[test]
    fn local_waiters_deliver_and_release_native_handles() {
        let rt = ntex_rt::Runtime::new(Box::new(NoopNotify));
        let ext = Rc::new(Extensions::default());
        let slots = [7, 7, crate::waiters::TAG_WRITE].map(|tag| Rc::new(WaiterEntry::new(tag)));
        let sources = slots.each_ref().map(|_| Rc::new(Cell::new(None)));
        let tasks: Vec<_> = slots
            .iter()
            .zip(&sources)
            .map(|(slot, source)| {
                let (ext, slot, source) = (ext.clone(), slot.clone(), source.clone());
                rt.spawn(std::future::poll_fn(move |cx| {
                    source.set(Some(cx.waker().clone()));
                    ext.poll_waker(&slot, cx.waker())
                }))
            })
            .collect();
        rt.poll();
        assert_eq!(ext.wakers_len(), 3);

        let notifications = Arc::new(AtomicUsize::new(0));
        let wrapped = Waker::f
```

### Core Architecture Module: `ntex-rt/src/rt/queue.rs`
```
//! Run queues of a runtime, shared by the runtime and the tasks.
use std::sync::atomic::{AtomicPtr, AtomicU64, Ordering};
use std::time::{Duration, Instant};
use std::{borrow::Cow, cell::Cell, fmt, future::Future, io, panic::Location, ptr, sync::Arc};

#[cfg(not(ntex_loom))]
use std::{
    sync::atomic::{AtomicBool, AtomicUsize},
    thread::yield_now,
};

#[cfg(ntex_loom)]
use loom::{
    sync::atomic::{AtomicBool, AtomicUsize},
    thread::yield_now,
};

use crate::handle::{JoinHandle, SpawnLocation};
use crate::{busy::BusyClock, driver::Notify, metrics::AtomicHistogram};

use super::task::{self, LocalQueue, Remote as RemoteTask, Runnable as Task, TaskList};
use super::wake::{self, WakeEntry, WakeQueue};
use super::{LOG_TARGET, REPORTED, RuntimeBuilder, TaskStats, ThreadId, current_thread_id};

const MAX_SELF_WAKES: u32 = task::MAX_SELF_WAKES;

/// Remote commands run per turn, besides `event_interval` overflow commands.
const REMOTE_BATCH: usize = 128;

/// The remaining bits count remote publications admitted before shutdown.
const CLOSED: usize = 1 << (usize::BITS - 1);

#[repr(C)]
pub(crate) struct RunnableQueue {
    /// Immutable owner-thread identity, also read by remote scheduling code.
    pub(crate) id: ThreadId,
    /// Never-reused identity of this queue's registered wake endpoint.
    pub(crate) runtime_id: wake::RuntimeId,
    /// Driver notifier, callable from the owner and remote producers.
    pub(super) handle: Box<dyn Notify>,
    /// Epoch for per-task self-wake streak timestamps.
    pub(super) epoch: Instant,
    /// Minimum streak duration before a possible busy loop is reported.
    self_wake_time: Duration,
    /// Local task budget per turn; also contributes to remote drain budgets.
    event_interval: usize,
    /// Minimum self-wake count to report; zero disables per-task streak tracking.
    self_wake_limit: u32,
    /// Aligns producer-written state away from the read-only fields.
    _remote: [CacheLine; 0],
    /// Coalesces remote driver notifications until the next scheduler drain.
    notified: AtomicBool,
    /// Closed bit and count of admitted remote submissions still in flight.
    admission: AtomicUsize,
    /// Submission, reference and wake commands, processed in FIFO order by the owner.
    pub(crate) wake_queue: WakeQueue,
    /// Aligns owner-written scheduling state away from producer-written fields.
    _local: [CacheLine; 0],
    /// Idle state used for driver notifications and busy-time accounting.
    pub(super) idle: Cell<bool>,
    /// Start of the current runtime turn, meaningful while the runtime is busy.
    pub(super) poll_start: Cell<Instant>,
    /// Cached `poll_start` offset from the epoch, in wrapping milliseconds.
    pub(super) self_wake_clock: Cell<Option<u32>>,
    /// Shared wall-clock busy-time totals and current-turn timing.
    pub(super) busy: BusyClock,
    /// Non-stopped scheduler polls; written by the owner and read across threads.
    pub(super) polls: AtomicU64,
    /// Scheduler polls that left queued work; written by the owner.
    pub(super) polls_again: AtomicU64,
    /// Shared histogram of scheduler poll durations.
    pub(super) poll_histogram: AtomicHistogram,
    /// Total self-wakes observed during task polls; written by the owner.
    pub(super) self_wakes: AtomicU64,
    /// Spawn location of the running task, null between tasks.
    pub(super) current: AtomicPtr<Location<'static>>,
    /// Owner-only FIFO of runnables, each holding a task reference.
    pub(super) local_queue: LocalQueue,
    /// Non-owning list of unfinished tasks whose futures shutdown must drop.
    pub(crate) tasks: TaskList,
    /// Counts task allocations without keeping the queue's allocation alive.
    #[cfg(test)]
    pub(super) task_allocations: Arc<()>,
}

/// Aligns the next field to a cache line, 128 bytes covers the adjacent line
/// prefetcher on x86 and the line size on Apple cores.
#[derive(Debug)]
#[repr(align(128))]
struct CacheLine;

// SAFETY: Non-owner threads use only immutable or synchronized fields; the owner drains all local state.
unsafe impl Send for RunnableQueue {}
// SAFETY: Local queues and cells are accessed only by the owner; cross-thread operations use synchronization.
unsafe impl Sync for RunnableQueue {}

impl RunnableQueue {
    /// Initializes an idle queue with this thread as its owner.
    pub(super) fn new(builder: &RuntimeBuilder, handle: Box<dyn Notify>) -> Self {
        let now = Instant::now();
        Self {
            handle,
            event_interval: builder.event_interval,
            id: current_thread_id(),
            runtime_id: wake::runtime_id(),
            idle: Cell::new(true),
            poll_start: Cell::new(now),
            self_wake_clock: Cell::new(None),
            notified: AtomicBool::new(false),
            admission: AtomicUsize::new(0),
            busy: BusyClock::new(),
            polls: AtomicU64::new(0),
            polls_again: AtomicU64::new(0),
            poll_histogram: AtomicHistogram::default(),
            self_wakes: AtomicU64::new(0),
            self_wake_limit: builder.self_wake_limit,
            self_wake_time: builder.self_wake_time,
            epoch: now,
            current: AtomicPtr::new(ptr::null_mut()),
            local_queue: LocalQueue::new(),
            tasks: TaskList::new(),
            wake_queue: WakeQueue::new(),
            #[cfg(test)]
            task_allocations: Arc::new(()),
            _remote: [],
            _local: [],
        }
    }

    /// Spawns a task on this queue.
    ///
    /// # Safety
    ///
    /// The caller should ensure the captured lifetime is long enough.
    /// The caller must be on the runtime thread.
    pub(super) unsafe fn spawn<F: Future>(
        self: &Arc<Self>,
        future: F,
        location: SpawnLocation,
    ) -> JoinHandle<F::Output> {
        // SAFETY: The caller guarantees owner-thread access and the captured data's required lifetime.
        JoinHandle::new(unsafe { task::spawn(future, self, location) })
    }

    /// Spawns a task on this queue without a join handle.
    ///
    /// # Safety
    ///
    /// The caller should ensure the captured lifetime is long enough.
    /// If `LOCAL` is true, the caller must be on the runtime thread.
    /// Otherwise, the future must be `Send`.
    pub(super) unsafe fn spawn_detached<F: Future, const LOCAL: bool>(
        self: &Arc<Self>,
        future: F,
        location: SpawnLocation,
    ) {
        // SAFETY: The caller guarantees the captured lifetime and owner locality or a `Send` submission.
        unsafe { task::spawn_detached::<_, LOCAL>(future, self, location) }
    }

    /// Enqueues a runnable on the owner thread and wakes an idle driver if needed.
    pub(crate) fn schedule_local(&self, runnable: Task) {
        self.local_queue.push(runnable);
        if self.idle.get() {
            // starts a busy period, `awake` does not reset it
            self.start_busy();
            // the poll running a task picks up tasks it schedules, a notify
            // could reenter the runtime and free the running task
            if self.current.load(Ordering::Relaxed).is_null() {
                self.notify();
            }
        }
    }

    /// Owner releases bypass the registry, including during shutdown cleanup.
    pub(crate) fn owner_entry(&self, entry: WakeEntry) {
        if self.admission.load(Ordering::Acquire) == CLOSED && self.wake_queue.is_empty() {
            drop(entry.into_runnable(self));
        } else {
            self.wake_queue.push(entry);
            if self.idle.get() && !self.is_closed() {
                self.start_busy();
                if self.current.load(Ordering::Relaxed).is_null() {
                    self.notify();
                }
            }
        }
    }

    /// Acquires remote wake publications without claiming another notification.
    pub(crate) fn acquire_wakes(&self) {
        // A later wake may have published writes behind an earlier FIFO entry.
        // Acquire the latest publication without resetting notification ownership.
        self.notified.fetch_or(false, Ordering::Acquire);
    }

    /// Notifies the driver, retrying interruptions and aborting on other failures.
    pub(super) fn notify(&self) {
        /// Aborts when a failed notification could strand queued work.
        #[cold]
        fn failed(err: &io::Error) -> ! {
            log::error!(target: LOG_TARGET, "Failed to notify runtime driver: {err}; aborting");
            std::process::abort();
        }

        // Aborts if the notifier unwinds, producers coalesced behind this
        // wakeup would never be woken.
        let guard = crate::AbortOnUnwind("Runtime notifier panicked");
        // Keep responsibility for this wakeup: other producers may already
        // have coalesced behind it, even if no later submission arrives.
        while let Err(err) = self.handle.notify() {
            if err.kind() != io::ErrorKind::Interrupted {
                failed(&err);
            }
        }
        guard.disarm();
    }

    /// Reserves a submission or wake before publication or acquiring a task queue reference.
    /// `owned` keeps the queue alive if publication releases the caller's reference.
    pub(crate) fn admit(self: &Arc<Self>, owned: bool) -> Option<RemotePermit<'_>> {
        let mut state = self.admission.load(Ordering::Acquire);
        loop {
            if state & CLOSED != 0 {
                return None;
            }
            if state == CLOSED - 1 {
                std::process::abort();
            }
            match self.admission.compare_exchange_weak(
                state,
                state + 1,
                Ordering::Acquire,
                Ordering::Acquire,
            ) {
                Ok(_) => {
                    return Some(RemotePermit {
                        queue: Some(if owned {
                            Cow::Owned(self.clone())
                        } el
```

### Core Architecture Module: `ntex-server/src/state.rs`
```
#![allow(clippy::unused_async_trait_impl)]
use std::io;

/// Creates application state independently for each server worker.
pub trait ServerAppConfig: Sync + Send + 'static {
    /// State stored by each worker.
    type State: Clone;

    /// Creates state for one worker.
    async fn create(&self) -> io::Result<Self::State>;
}

/// Application configuration that creates unit state.
#[derive(Copy, Clone, Default, Debug)]
pub struct NoConfig;

impl ServerAppConfig for NoConfig {
    type State = ();

    async fn create(&self) -> io::Result<()> {
        Ok(())
    }
}

impl<F, Cfg> ServerAppConfig for F
where
    F: AsyncFn() -> io::Result<Cfg> + Sync + Send + 'static,
    Cfg: Clone,
{
    type State = Cfg;

    async fn create(&self) -> io::Result<Cfg> {
        (*self)().await
    }
}

```

### Core Architecture Module: `ntex-service/src/map_state.rs`
```
use crate::{Ctx, IntoService, IntoServiceFactory, Service, ServiceFactory};

/// Wraps a service with a fixed state value.
///
/// The wrapped service uses `st` instead of the state from its outer pipeline.
/// This changes the state passed to operations, not the service's readiness
/// identity. A shared binding keeps one gate across mapped state values.
pub fn map_state<S, St, Req>(st: St, s: impl IntoService<S, St, Req>) -> MapState<S, St>
where
    S: Service<St, Req>,
{
    MapState {
        st,
        s: s.into_service(),
    }
}

/// Wraps a service factory with a fixed state value.
///
/// The fixed state is used both to create services and to process their calls.
pub fn map_state_factory<Sf, St, Req>(
    st: St,
    sf: impl IntoServiceFactory<Sf, St, Req>,
) -> MapStateFactory<Sf, St>
where
    Sf: ServiceFactory<St, Req>,
    St: Clone,
{
    MapStateFactory {
        st,
        sf: sf.into_factory(),
    }
}

#[derive(Clone, Debug)]
/// A service that substitutes fixed state for the outer pipeline state.
///
/// Readiness and lifecycle subscriptions retain the wrapped service's scope.
/// Cloning follows the wrapped service: a [`crate::ReadyBinding`] clone gets
/// fresh readiness, while an explicitly shared handle keeps its existing gate.
pub struct MapState<S, St> {
    s: S,
    st: St,
}

impl<OtSt, S, St, Req> Service<OtSt, Req> for MapState<S, St>
where
    S: Service<St, Req>,
{
    type Res = S::Res;
    type Error = S::Error;

    fn bind(&self, ctx: crate::BindCtx<'_>) {
        ctx.bind(&self.s);
    }

    #[inline]
    #[allow(clippy::manual_async_fn)]
    fn call(
        &self,
        req: Req,
        ctx: Ctx<'_, Self, OtSt>,
    ) -> impl Future<Output = Result<S::Res, S::Error>> {
        // See `ready`.
        async move { self.s.call(req, ctx.map_state(&self.st).cast()).await }
    }

    #[inline]
    #[allow(clippy::manual_async_fn)]
    fn ready(&self, ctx: Ctx<'_, Self, OtSt>) -> impl Future<Output = Result<(), S::Error>> {
        // An `async fn` would store `ctx` twice; `map_state` borrows `ctx`,
        // so the mapped context must be created inside the block.
        async move { self.s.ready(ctx.map_state(&self.st).cast()).await }
    }

    #[inline]
    #[allow(clippy::manual_async_fn)]
    fn shutdown(&self, ctx: Ctx<'_, Self, OtSt>) -> impl Future<Output = ()> {
        // See `ready`.
        async move { self.s.shutdown(ctx.map_state(&self.st).cast()).await }
    }
}

#[derive(Clone, Debug)]
/// A factory that creates [`MapState`] services using fixed state.
pub struct MapStateFactory<Sf, St> {
    sf: Sf,
    st: St,
}

impl<OtSt, Sf, St, Req> ServiceFactory<OtSt, Req> for MapStateFactory<Sf, St>
where
    Sf: ServiceFactory<St, Req>,
    St: Clone,
{
    type Res = Sf::Res;
    type Error = Sf::Error;

    type Service = MapState<Sf::Service, St>;
    type InitError = Sf::InitError;

    #[inline]
    async fn create(&self, _: &OtSt) -> Result<Self::Service, Self::InitError> {
        Ok(MapState {
            s: self.sf.create(&self.st).await?,
            st: self.st.clone(),
        })
    }
}

#[cfg(test)]
#[path = "../tests/unit/map_state.rs"]
mod tests;

```

### Core Architecture Module: `ntex-service/src/pl_state.rs`
```
use std::{fmt, future::poll_fn, marker::PhantomPinned, ptr, rc::Rc, task::Context, task::Poll};

use crate::ctx::{NO_SLOT, WaitersRef};
use crate::ready_call::ReadyThenCall;
use crate::util::{BoxFuture, CallFuture, CallPool, PoolOwner};
use crate::{BindCtx, Ctx, IntoService, ReadyCallback, ReadyLink, Service};

use crate::pipeline::PipelineBinding;
use crate::pl_inner::{PipelineApi, PipelineInternalApi, PipelineReadiness, detach};
use crate::readiness::ReadyScope;

/// Execution container for a service whose state is supplied per operation.
///
/// Unlike [`crate::Pipeline`], this type does not own a state value. Callers
/// provide a state reference when checking readiness, calling, or shutting
/// down the service.
///
/// All bindings share one readiness cache and checker, including bindings with
/// different state values. Readiness may inspect state, but must describe the
/// shared pipeline-wide gate. Independent gates require separate pipelines.
///
/// Shutdown is advisory, as for [`crate::Pipeline`]: readiness checks return
/// `Ok(())` once shutdown has started, and calls are still forwarded to the
/// service. Callers that must stop admitting work check
/// [`PipelineState::is_shutdown`].
pub struct PipelineState<St, Req, Res, Err> {
    api: Rc<dyn PipelineStateApi<St, Req, Res, Err>>,
}

impl<St, Req, Res, Err> PipelineState<St, Req, Res, Err>
where
    St: 'static,
    Req: 'static,
    Res: 'static,
    Err: 'static,
{
    #[inline]
    /// Creates a state-independent pipeline containing `service`.
    pub fn new<S>(service: impl IntoService<S, St, Req>) -> Self
    where
        S: Service<St, Req, Res = Res, Error = Err> + 'static,
        St: 'static,
    {
        let waiters = WaitersRef::new();
        let s = service.into_service();
        s.bind(BindCtx::new(waiters.scope()));
        PipelineState {
            api: Rc::new(PipelineInner {
                s,
                readiness: PipelineReadiness::new(waiters.scope()),
                waiters,
                _pinned: PhantomPinned,
                pool: CallPool::new(),
            }),
        }
    }

    #[inline]
    /// Returns when the pipeline is ready to process requests.
    ///
    /// Successful readiness is shared and reused until a subscribed
    /// [`crate::ReadyNotifier`] invalidates it. Calls do not consume it.
    /// Reusing valid readiness does not allocate a readiness future.
    ///
    /// The first caller that finds readiness invalid runs the shared check in its
    /// own future, and other waiters wait for it. Like a held lock, a pending
    /// future must be polled or dropped: keeping it alive without polling stalls
    /// every other readiness waiter on this pipeline.
    /// Returns successfully if pipeline shutdown has started.
    pub fn ready<'a>(&'a self, st: &'a St) -> impl Future<Output = Result<(), Err>> {
        let mut check = None;
        poll_fn(move |cx| {
            let check = match check {
                Some(ref mut check) => check,
                None if self.is_ready() || self.is_shutdown() => return Poll::Ready(Ok(())),
                None => check.insert(self.api.ready(0, st)),
            };
            check.as_mut().poll(cx)
        })
    }

    #[inline]
    /// Returns `true` while the pipeline's shared readiness is valid.
    ///
    /// Does not run or register a readiness check. `false` means readiness is
    /// unknown or was invalidated, not that the service is not ready.
    pub fn is_ready(&self) -> bool {
        self.api.scope().is_ready()
    }

    #[inline]
    /// Waits for readiness, then calls the service with `st`.
    ///
    /// Reuses valid shared readiness without consuming it. Calls are forwarded
    /// even after shutdown has started; see [`PipelineState`].
    pub fn call<'a>(&'a self, req: Req, st: &'a St) -> impl Future<Output = Result<Res, Err>> {
        self.api.call(req, st)
    }

    #[inline]
    /// Shuts down the enclosed service.
    ///
    /// Marks the pipeline as shutting down, then waits for the service's
    /// shutdown. Later calls are not rejected; see [`PipelineState`].
    pub fn shutdown<'a>(&'a self, st: &'a St) -> impl Future<Output = ()> {
        self.api.shutdown(0, st)
    }

    #[inline]
    /// Checks whether pipeline shutdown has been initiated.
    ///
    /// The pipeline does not reject calls after shutdown; callers use this to
    /// stop admitting new work.
    pub fn is_shutdown(&self) -> bool {
        self.api.is_shutdown()
    }

    #[inline]
    /// Returns `Ready` when the pipeline is ready to process requests.
    ///
    /// Registers the task for readiness changes and reuses valid shared
    /// readiness. A pending check is retained by the pipeline, even if this
    /// task stops polling; other callers can continue driving it.
    /// The retained check and its wake sources run on this pipeline's thread.
    /// Its checker wakers must also be finally dropped on that thread, even
    /// after the pipeline is dropped; foreign wakes or final drops panic.
    /// Returns `Ready(Ok(()))` if pipeline shutdown has started, like
    /// [`crate::Pipeline::poll_ready`].
    pub fn poll_ready(&self, cx: &mut Context<'_>, st: &St) -> Poll<Result<(), Err>>
    where
        St: Clone,
    {
        if self.is_shutdown() {
            Poll::Ready(Ok(()))
        } else {
            self.api.poll_ready(cx, st)
        }
    }

    #[inline]
    /// Creates a binding that accepts state per call.
    ///
    /// The binding can be used to call the service.
    pub fn bind(&self) -> PipelineStateBinding<St, Req, Res, Err> {
        PipelineStateBinding {
            idx: self.api.reg(),
            api: self.api.clone(),
        }
    }

    #[inline]
    /// Creates a standard pipeline binding by attaching an owned state value.
    ///
    /// The binding can be used to call the service.
    pub fn bind_state(&self, st: St) -> PipelineBinding<Req, Res, Err>
    where
        St: Clone,
    {
        let internal = PipelineInternal {
            st,
            api: self.api.clone(),
        };

        PipelineBinding::with(self.api.reg(), PipelineApi::with(internal))
    }

    #[inline]
    /// Registers a callback for notifications reaching this pipeline's scope.
    ///
    /// Registration is shared by all bindings, regardless of their state, and
    /// persists until the scope is dropped. Repeated registration of the same
    /// handle is idempotent. The callback receives `0` for this root scope.
    /// See [`ReadyCallback`] for notification semantics.
    pub fn on_notify(&self, callback: &ReadyCallback) {
        self.api.scope().on_notify(callback);
    }

    #[inline]
    /// Registers this pipeline as a readiness dependency of the enclosing service.
    ///
    /// Call from [`Service::bind`] so changes to this pipeline's readiness also
    /// invalidate the enclosing scope. Repeated registration is idempotent and
    /// does not rebind the inner service or create another runtime handle.
    pub fn bind_to(&self, ctx: &BindCtx<'_>) {
        ctx.subscribe_pipeline(&self.readiness_link());
    }

    /// Returns this pipeline's readiness endpoint, shared by all state bindings.
    ///
    /// Register with [`BindCtx::subscribe_pipeline`]. The link propagates
    /// invalidation without checking readiness or retaining the pipeline.
    pub fn readiness_link(&self) -> ReadyLink {
        self.api.scope().readiness_link()
    }
}

impl<St, Req, Res, Err> Drop for PipelineState<St, Req, Res, Err> {
    #[inline]
    fn drop(&mut self) {
        self.api.unreg(0);
    }
}

// ========================== `PipelineStateBinding` ===========================

/// An independently registered handle to a [`PipelineState`].
pub struct PipelineStateBinding<St, Req, Res, Err> {
    idx: u32,
    api: Rc<dyn PipelineStateApi<St, Req, Res, Err>>,
}

impl<St, Req, Res, Err> Drop for PipelineStateBinding<St, Req, Res, Err> {
    #[inline]
    fn drop(&mut self) {
        self.api.unreg(self.idx);
    }
}

impl<St, Req, Res, Err> Clone for PipelineStateBinding<St, Req, Res, Err> {
    #[inline]
    fn clone(&self) -> Self {
        PipelineStateBinding {
            idx: self.api.reg(),
            api: self.api.clone(),
        }
    }
}

impl<St, Req, Res, Err> PipelineStateBinding<St, Req, Res, Err>
where
    St: 'static,
    Req: 'static,
    Res: 'static,
    Err: 'static,
{
    #[inline]
    /// Waits for readiness, then calls the service with `st`.
    ///
    /// Reuses valid shared readiness without consuming it, regardless of `st`.
    /// Calls are forwarded even after shutdown has started; see [`PipelineState`].
    pub fn call<'a>(&'a self, req: Req, st: &'a St) -> impl Future<Output = Result<Res, Err>> {
        self.api.call(req, st)
    }

    #[inline]
    /// Checks whether pipeline shutdown has been initiated.
    ///
    /// See [`PipelineState::is_shutdown`].
    pub fn is_shutdown(&self) -> bool {
        self.api.is_shutdown()
    }

    #[inline]
    /// Registers a callback on the shared pipeline scope, independently of state.
    ///
    /// The callback receives `0` for this root scope.
    /// Dropping this binding does not remove the registration.
    /// See [`PipelineState::on_notify`] and [`ReadyCallback`] for details.
    pub fn on_notify(&self, callback: &ReadyCallback) {
        self.api.scope().on_notify(callback);
    }

    #[inline]
    /// Registers this handle's pipeline as a readiness dependency.
    ///
    /// Call from [`Service::bind`]. See [`PipelineState::bind_to`] for details.
    pub fn bind_to(&self, ctx: &BindCtx<'_>) {
        ctx.subscribe_pipeline(&self.readiness_link());
    }

    /// Returns the shared pipeline's readiness endpoint.
    ///
    /// See [`PipelineState::readiness_link`] and [`ReadyLink`].
    pub fn readiness_link(&self) -> ReadyLink {
        self.api.scope().readiness_link()
    }
}

// ========================== `PipelineApi` ======
```

### Core Architecture Module: `ntex-service/src/state.rs`
```
//! Requests that carry state for a service call.
//!
//! [`RequestState`] splits an input into `(state, request)`. Both the named
//! [`State<St, Req>`] wrapper and the tuple `(St, Req)` implement it, allowing
//! protocol boundaries to accept either representation.
//!
//! These types package data; they do not create a pipeline or automatically
//! change its state. After unpacking, the caller can pass the state to a
//! [`crate::pipeline::PipelineState`] operation or use it to construct a
//! [`crate::Pipeline`]. A service accesses the supplied state through
//! [`crate::Ctx::st`].
//!
//! # Example
//!
//! ```
//! use ntex_service::state::{RequestState, State};
//!
//! let input = State {
//!     state: "connection-1",
//!     req: 42,
//! };
//! let (state, request) = input.unpack();
//! assert_eq!(state, "connection-1");
//! assert_eq!(request, 42);
//!
//! assert_eq!(("connection-2", 7).unpack(), ("connection-2", 7));
//! ```
//!
//! # Framework guide
//!
//! See [Carrying state with a request](https://docs.ntex.rs/3-state.html#carrying-state-with-a-request).

/// A request that carries state for a service call.
#[diagnostic::on_unimplemented(
    message = "`{Self}` does not carry state for `{Req}` requests",
    label = "expected `State {{ state, req }}` or a `(state, req)` tuple",
    note = "pair the request with its state using `State {{ state, req: {Req} }}` or `(state, req)`"
)]
pub trait RequestState<Req> {
    /// State extracted from the request.
    type State: 'static;

    /// Splits this value into its state and request components.
    fn unpack(self) -> (Self::State, Req);
}

/// A request paired with state for the duration of a service call.
#[derive(Copy, Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub struct State<St, Req> {
    /// Request passed to the service.
    pub req: Req,
    /// State made available while processing the request.
    pub state: St,
}

impl<Req, St: 'static> RequestState<Req> for State<St, Req> {
    type State = St;

    #[inline]
    fn unpack(self) -> (St, Req) {
        let State { state, req } = self;
        (state, req)
    }
}

impl<Req, St: 'static> RequestState<Req> for (St, Req) {
    type State = St;

    #[inline]
    fn unpack(self) -> (St, Req) {
        (self.0, self.1)
    }
}

```

### Core Architecture Module: `ntex-service/src/util.rs`
```
use std::alloc::{self, Layout};
use std::task::{Context, Poll};
use std::{cell::Cell, future::Future, future::poll_fn, marker::PhantomData, mem, pin, pin::Pin};
use std::{mem::MaybeUninit, ptr, ptr::NonNull};

use crate::{Ctx, Service, readiness::Generation};

pub(crate) type BoxFuture<'a, R> = Pin<Box<dyn Future<Output = R> + 'a>>;

/// A heap-allocated, type-erased pipeline call or pipeline create future.
///
/// Experimental: pipeline calls keep the blocks of finished call futures in a
/// per-pipeline [`CallPool`] for reuse, and `PipelineFactory` does the same for
/// create futures. This may change or be reverted.
///
/// Unlike [`BoxFuture`], dropping the future returns its block to the
/// [`CallPool`] of its owner.
pub(crate) struct CallFuture<'a, R> {
    ptr: NonNull<u8>,
    // A reference would require `R: 'a`, which `BoxFuture` does not
    vtable: NonNull<CallVTable<R>>,
    // Same auto traits, variance and drop check as `BoxFuture`
    _marker: PhantomData<BoxFuture<'a, R>>,
}

struct CallVTable<R> {
    poll: unsafe fn(NonNull<u8>, &mut Context<'_>) -> Poll<R>,
    release: unsafe fn(NonNull<u8>),
}

impl<'a, R> CallFuture<'a, R> {
    /// Builds the future with `f` in a block taken from the pool of `owner`.
    ///
    /// The future keeps `owner`. Dropping the future returns the block to the
    /// pool of `owner` before `owner` is dropped. Taking the block before `f`
    /// runs lets the future be written directly into the block instead of
    /// being built on the stack and copied.
    #[inline]
    pub(crate) fn pooled<F, O>(owner: O, f: impl FnOnce(&O) -> F) -> Self
    where
        F: Future<Output = R> + 'a,
        O: PoolOwner + 'a,
    {
        let block = owner
            .pool()
            .take(const { block_layout::<WithOwner<F, O>>() });
        let fut = f(&owner);
        // SAFETY: the block fits `WithOwner<F, O>`
        unsafe {
            block
                .ptr
                .cast::<WithOwner<F, O>>()
                .write(WithOwner { fut, owner });
        };
        Self {
            ptr: block.into_ptr(),
            vtable: NonNull::from(
                const {
                    &CallVTable {
                        poll: poll_block::<WithOwner<F, O>>,
                        release: release_block::<F, O>,
                    }
                },
            ),
            _marker: PhantomData,
        }
    }
}

impl<R> Future for CallFuture<'_, R> {
    type Output = R;

    #[inline]
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<R> {
        // SAFETY: `vtable` is a constant, and `ptr` holds the future it was built for
        unsafe { (self.vtable.as_ref().poll)(self.ptr, cx) }
    }
}

impl<R> Drop for CallFuture<'_, R> {
    #[inline]
    fn drop(&mut self) {
        // SAFETY: `vtable` is a constant, and `ptr` holds the future it was built for
        unsafe { (self.vtable.as_ref().release)(self.ptr) }
    }
}

/// # Safety
///
/// `ptr` must hold a pinned `F`.
unsafe fn poll_block<F: Future>(ptr: NonNull<u8>, cx: &mut Context<'_>) -> Poll<F::Output> {
    // SAFETY: guaranteed by the caller
    unsafe { Pin::new_unchecked(ptr.cast::<F>().as_mut()) }.poll(cx)
}

/// # Safety
///
/// `ptr` must hold a `WithOwner<F, O>` in a block built by [`CallFuture::pooled`].
unsafe fn release_block<F, O: PoolOwner>(ptr: NonNull<u8>) {
    // Releases the block and the owner even if dropping the future panics
    struct Release<O: PoolOwner> {
        ptr: NonNull<u8>,
        owner: *mut O,
        layout: Layout,
    }

    impl<O: PoolOwner> Drop for Release<O> {
        fn drop(&mut self) {
            // SAFETY: `owner` is initialized and is not used after this read
            let owner = unsafe { self.owner.read() };
            // SAFETY: the block was allocated with `layout`, and the future in it
            // has been dropped. The pool outlives `owner`, which is dropped last.
            unsafe { owner.pool().put(self.ptr, self.layout) };
        }
    }

    let fut = ptr.cast::<WithOwner<F, O>>().as_ptr();
    let _release = Release {
        ptr,
        // SAFETY: guaranteed by the caller
        owner: unsafe { &raw mut (*fut).owner },
        layout: const { block_layout::<WithOwner<F, O>>() },
    };
    // SAFETY: guaranteed by the caller
    unsafe { ptr::drop_in_place(&raw mut (*fut).fut) };
}

/// Provides the pool that a pooled call future returns its block to.
pub(crate) trait PoolOwner {
    fn pool(&self) -> &CallPool;
}

const POOL_CAP: usize = 4;

/// Blocks of dropped call futures, reused by later calls.
///
/// A sequential caller reuses one block. Up to `POOL_CAP` blocks are kept,
/// and all of them have the layout of the last returned block.
pub(crate) struct CallPool {
    blocks: [Cell<NonNull<u8>>; POOL_CAP],
    len: Cell<usize>,
    layout: Cell<Layout>,
}

impl CallPool {
    pub(crate) fn new() -> Self {
        Self {
            blocks: [const { Cell::new(NonNull::dangling()) }; POOL_CAP],
            len: Cell::new(0),
            layout: Cell::new(Layout::new::<()>()),
        }
    }

    /// Takes a block of `layout`, or allocates one if the pool has none.
    #[inline]
    fn take(&self, layout: Layout) -> Block {
        let len = self.len.get();
        if len > 0 && self.layout.get() == layout {
            self.len.set(len - 1);
            Block {
                ptr: self.blocks[len - 1].get(),
                layout,
            }
        } else {
            Block::alloc(layout)
        }
    }

    /// Keeps a block for a later call, or frees it if the pool cannot keep it.
    ///
    /// # Safety
    ///
    /// `ptr` must be a block allocated with `layout` and must not be used again.
    #[inline]
    unsafe fn put(&self, ptr: NonNull<u8>, layout: Layout) {
        let len = self.len.get();
        if len < POOL_CAP && (len == 0 || self.layout.get() == layout) {
            self.blocks[len].set(ptr);
            self.layout.set(layout);
            self.len.set(len + 1);
        } else {
            drop(Block { ptr, layout });
        }
    }
}

impl Drop for CallPool {
    fn drop(&mut self) {
        let layout = self.layout.get();
        for block in &self.blocks[..self.len.get()] {
            drop(Block {
                ptr: block.get(),
                layout,
            });
        }
    }
}

/// An allocated block, freed on drop.
struct Block {
    ptr: NonNull<u8>,
    layout: Layout,
}

impl Block {
    fn alloc(layout: Layout) -> Self {
        // SAFETY: `block_layout` never returns a zero-sized layout
        let ptr = unsafe { alloc::alloc(layout) };
        match NonNull::new(ptr) {
            Some(ptr) => Self { ptr, layout },
            None => alloc::handle_alloc_error(layout),
        }
    }

    fn into_ptr(self) -> NonNull<u8> {
        let ptr = self.ptr;
        mem::forget(self);
        ptr
    }
}

impl Drop for Block {
    fn drop(&mut self) {
        // SAFETY: the block was allocated with `layout`
        unsafe { alloc::dealloc(self.ptr.as_ptr(), self.layout) }
    }
}

/// Returns the layout of a block that holds `F` at its start.
///
/// A future whose size fills a mimalloc size class that is not a power of two
/// is padded, see [`misses_aligned_fast_path`].
const fn block_layout<F>() -> Layout {
    assert!(size_of::<F>() > 0, "call futures are never zero-sized");
    if needs_padding::<F>() {
        Layout::new::<Padded<F>>()
    } else {
        Layout::new::<F>()
    }
}

/// Adds trailing padding to `F`, which moves its block to the next size class.
#[repr(C)]
struct Padded<F> {
    _fut: F,
    _pad: MaybeUninit<[u8; 8]>,
}

/// Returns `true` if a box of `F` always misses mimalloc's aligned fast path
/// and a box of `Padded<F>` does not.
const fn needs_padding<F>() -> bool {
    misses_aligned_fast_path(size_of::<F>(), align_of::<F>())
        && !misses_aligned_fast_path(size_of::<Padded<F>>(), align_of::<Padded<F>>())
}

/// Returns `true` if allocating `size` bytes aligned to `align` never takes
/// mimalloc's aligned fast path.
///
/// The `mimalloc` crate allocates every layout with `mi_malloc_aligned`. Its
/// fast path reuses a free block from the size class of `size`. Otherwise,
/// unless the class size is a power of two, it over-allocates `size + align - 1`
/// bytes. When `size` fills a class, that over-allocation comes from the next
/// class, so the class of `size` never gets free blocks and every allocation
/// takes the slow path.
const fn misses_aligned_fast_path(size: usize, align: usize) -> bool {
    // `MI_SMALL_SIZE_MAX`, larger sizes never take the fast path
    const SMALL_MAX: usize = 128 * size_of::<usize>();

    if align <= 1 || align > size || size > SMALL_MAX {
        return false;
    }
    let class = mi_class_size(size);
    !class.is_power_of_two() && size + align - 1 > class
}

/// Returns the block size of the mimalloc size class for `size`, see `mi_bin`.
const fn mi_class_size(size: usize) -> usize {
    const WORD: usize = size_of::<usize>();

    let words = size.div_ceil(WORD);
    if words == 0 {
        WORD
    } else if words <= 8 {
        words * WORD
    } else {
        // Four classes per power of two
        let step = 1 << ((words - 1).ilog2() - 2);
        words.next_multiple_of(step) * WORD
    }
}

pin_project_lite::pin_project! {
    /// Keeps `owner` alive until `fut` is dropped.
    pub(crate) struct WithOwner<F, O> {
        // Declared first so it is dropped before `owner`.
        #[pin]
        pub(crate) fut: F,
        pub(crate) owner: O,
    }
}

impl<F: Future, O> Future for WithOwner<F, O> {
    type Output = F::Output;

    #[inline]
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        self.project().fut.poll(cx)
    }
}

pin_project_lite::pin_project! {
    /// Maps the output of `fut` with `f`.
    pub struct MapOutput<F, M> {
        #[pin]
        fut: F,
        f: Option<M>,
    }
}

impl<F, M, O> Future for MapOutput<F, M>
w
```

### Core Architecture Module: `ntex-tls/src/utils.rs`
```
//! Handshake driving, timeout mapping, and metadata normalization shared by TLS backends.
#![allow(dead_code)]
use std::{future::Future, io, pin::Pin, task::Context, task::Poll};

use ntex_error::Error;
use ntex_io::{Io, types::HttpProtocol};
use ntex_net::connect::ConnectError;
use ntex_service::cfg::Cfg;
use ntex_util::{services::CounterGuard, time::Millis, time::Sleep};

use crate::TlsConfig;

/// Runs a handshake with a deadline, preserving its original result.
///
/// Zero disables the deadline. The deadline starts on the first poll.
/// Expiration returns `TimedOut`; dropping the returned future drops the
/// handshake, so no separate background handshake is left running.
pub(crate) fn with_timeout<F, R>(timeout: Millis, fut: F) -> WithTimeout<F>
where
    F: Future<Output = io::Result<R>>,
{
    WithTimeout {
        fut,
        timeout,
        delay: None,
    }
}

pin_project_lite::pin_project! {
    /// Future returned by [`with_timeout`].
    pub(crate) struct WithTimeout<F> {
        #[pin]
        fut: F,
        timeout: Millis,
        delay: Option<Sleep>,
    }
}

impl<F, R> Future for WithTimeout<F>
where
    F: Future<Output = io::Result<R>>,
{
    type Output = io::Result<R>;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        let this = self.project();
        if this.delay.is_none() && !this.timeout.is_zero() {
            *this.delay = Some(Sleep::new(*this.timeout));
        }

        if let Poll::Ready(res) = this.fut.poll(cx) {
            return Poll::Ready(res);
        }

        match this.delay {
            Some(delay) if delay.poll_elapsed(cx).is_ready() => Poll::Ready(Err(io::Error::new(
                io::ErrorKind::TimedOut,
                "TLS Handshake timeout",
            ))),
            _ => Poll::Pending,
        }
    }
}

/// Runs a client handshake with timeout and configuration-scoped diagnostics.
///
/// Maps TLS and timeout errors into `ConnectError` and attaches the TLS service
/// identity. Transport establishment must already have completed.
pub(crate) fn connect<'a, F, R>(cfg: &Cfg<TlsConfig>, host: &'a str, fut: F) -> TlsConnect<'a, F>
where
    F: Future<Output = io::Result<R>>,
{
    log::trace!("{}: TLS Handshake start for: {host:?}", cfg.tag());
    TlsConnect {
        fut: with_timeout(cfg.handshake_timeout(), fut),
        tag: cfg.tag(),
        service: cfg.service(),
        host,
    }
}

pin_project_lite::pin_project! {
    /// Future returned by [`connect`].
    pub(crate) struct TlsConnect<'a, F> {
        #[pin]
        fut: WithTimeout<F>,
        tag: &'static str,
        service: &'static str,
        host: &'a str,
    }
}

impl<F, R> Future for TlsConnect<'_, F>
where
    F: Future<Output = io::Result<R>>,
{
    type Output = Result<R, Error<ConnectError>>;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        let this = self.project();
        match this.fut.poll(cx) {
            Poll::Ready(Ok(io)) => {
                log::trace!("{}: TLS Handshake success: {:?}", this.tag, this.host);
                Poll::Ready(Ok(io))
            }
            Poll::Ready(Err(e)) => {
                log::trace!("{}: TLS Handshake error: {e:?}", this.tag);
                Poll::Ready(Err(
                    Error::from(ConnectError::from(e)).with_service(this.service)
                ))
            }
            Poll::Pending => Poll::Pending,
        }
    }
}

/// Drives a handshake performed by the filter.
///
/// The filter processes handshake records as they are read and written,
/// `state` returns `true` while negotiation is in progress and `false` on success.
/// The callback must release backend state borrows before returning.
///
/// Flushes pending output before checking state, and attempts a full alert flush
/// before returning a reported handshake error. A read carrying EOF gets one
/// final state check because it may also contain the last handshake flight.
/// This helper imposes neither a timeout nor a handshake-capacity limit; see
/// [`accept_slot`].
pub(crate) async fn handshake<F>(
    io: &Io<F>,
    state: impl Fn() -> io::Result<bool>,
) -> io::Result<()> {
    let mut eof = false;
    loop {
        if let Err(err) = io.flush(false).await {
            if err.kind() == io::ErrorKind::UnexpectedEof {
                match state() {
                    Ok(false) => return Ok(()),
                    Err(hs_err) => {
                        let _ = io.flush(true).await;
                        return Err(hs_err);
                    }
                    Ok(true) => {}
                }
            }
            return Err(err);
        }
        match state() {
            Ok(true) => {}
            Ok(false) => return Ok(()),
            Err(err) => {
                // make sure the alert reaches the peer before the io is dropped
                let _ = io.flush(true).await;
                return Err(err);
            }
        }
        if eof {
            return Err(io::Error::new(io::ErrorKind::UnexpectedEof, "disconnected"));
        }
        // The read that reports eof may also carry the peer's last handshake
        // flight, so the handshake state is checked once more before the eof
        // is treated as a failure. If `process_read_buf` completed the handshake
        // and then reported an unauthenticated transport EOF, the handshake
        // itself succeeded and the error surfaces to subsequent reads.
        match io.read_notify().await {
            Ok(Some(())) => {}
            Ok(None) => eof = true,
            Err(err) if err.kind() == io::ErrorKind::UnexpectedEof => match state() {
                Ok(false) => return Ok(()),
                Err(hs_err) => {
                    let _ = io.flush(true).await;
                    return Err(hs_err);
                }
                Ok(true) => return Err(err),
            },
            Err(err) => return Err(err),
        }
    }
}

/// Takes a slot of the per-thread handshake limit, waiting while it is full.
///
/// Used by the server handshake functions, which acceptor services call too.
/// The slot is taken in the poll that observes free capacity; cancelling the
/// wait takes nothing.
pub(crate) async fn accept_slot() -> CounterGuard {
    match crate::MAX_SSL_ACCEPT_COUNTER.with(|c| c.try_get().ok_or_else(|| c.clone())) {
        Ok(guard) => guard,
        // the clone registers its own waker, concurrent waiters don't overwrite each other
        Err(conns) => conns.acquire().await,
    }
}

/// Maps exactly `h2` to HTTP/2; absent or other ALPN values fall back to HTTP/1.
pub(crate) fn http_protocol(alpn: Option<&[u8]>) -> HttpProtocol {
    if alpn == Some(crate::ALPN_H2.as_bytes()) {
        HttpProtocol::Http2
    } else {
        HttpProtocol::Http1
    }
}

/// Encodes ALPN protocols in wire format (length-prefixed).
///
/// Each protocol must be 1 to 255 bytes long and the list at most 65535 bytes;
/// otherwise fails with `InvalidInput`.
pub(crate) fn alpn_wire(protocols: &[Vec<u8>]) -> io::Result<Vec<u8>> {
    let mut wire = Vec::new();
    for proto in protocols {
        let len = u8::try_from(proto.len())
            .ok()
            .filter(|len| *len > 0)
            .ok_or_else(|| {
                io::Error::new(
                    io::ErrorKind::InvalidInput,
                    format!("ALPN protocol length must be 1..=255, got {}", proto.len()),
                )
            })?;
        wire.push(len);
        wire.extend_from_slice(proto);
    }
    if wire.len() > usize::from(u16::MAX) {
        return Err(io::Error::new(
            io::ErrorKind::InvalidInput,
            "ALPN protocol list is too long",
        ));
    }
    Ok(wire)
}

/// Strips the port and IPv6 brackets from a connect host.
///
/// Accepts `host`, `host:port`, `[v6]`, `[v6]:port` and a bare `v6` address.
/// This is syntactic normalization, not hostname, port, or certificate validation.
pub(crate) fn server_name(host: &str) -> &str {
    if let Some(rest) = host.strip_prefix('[') {
        rest.split_once(']').map_or(host, |(ip, _)| ip)
    } else {
        match host.split_once(':') {
            Some((name, port)) if !port.contains(':') => name,
            _ => host,
        }
    }
}

#[cfg(test)]
pub(crate) mod testing {
    use std::{
        cell::{Cell, RefCell},
        pin::pin,
        rc::Rc,
        sync::Arc,
        task::{Context, Poll, Wake, Waker},
    };

    use ntex::codec::BytesCodec;
    use ntex_bytes::Bytes;
    use ntex_io::{Filter, Handle, IoContext, IoRef, IoStream, Readiness, types::HttpProtocol};
    use ntex_service::cfg::SharedCfg;

    use super::*;

    thread_local! {
        static TLS_BORROWS: Cell<usize> = const { Cell::new(0) };
        static ON_WAKE: RefCell<Option<Box<dyn FnOnce()>>> = RefCell::default();
        static CALLBACK_IO: RefCell<Vec<IoRef>> = RefCell::default();
        static CALLBACK_QUERIES: RefCell<Vec<(usize, bool)>> = RefCell::default();
    }

    /// Calls the inner service without checking its readiness, as a pipeline
    /// with cached readiness can.
    pub(crate) struct NoReady<S>(pub(crate) S);

    impl<S: ntex_service::Service<(), ntex_io::Io>> ntex_service::Service<(), ntex_io::Io>
        for NoReady<S>
    {
        type Res = S::Res;
        type Error = S::Error;

        async fn call(
            &self,
            io: ntex_io::Io,
            ctx: ntex_service::Ctx<'_, Self>,
        ) -> Result<S::Res, S::Error> {
            ctx.call(&self.0, io).await
        }
    }

    /// Registers an io for handshake callbacks, which must be `Send + Sync`
    /// and therefore refer to it by the returned index.
    pub(crate) fn callback_io(io: IoRef) -> usize {
        CALLBACK_IO.with_borrow_mut(|ios| {
            ios.push(io);
            ios.len() - 1
        })
    }

    /// Queries a registered io from a handshake callback and records whether
    /// the always-available `HttpProtocol` i
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #130** (2022-07-14): **Fix transported protocol error on ping request**
  *Symptoms*: Pong response is being encoded as a transported binary message by WS filter
  **Post-Mortem & Fix Analysis**:
  > # [Codecov](https://codecov.io/gh/ntex-rs/ntex/pull/130?src=pr&el=h1&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=ntex-rs) Report > Merging [#130](https://codecov.io/gh/ntex-rs/ntex/pull/130?src=pr&el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=ntex-rs) (2091e0f) into [master](https://codecov.io/gh/ntex-rs/ntex/commit/d808574b97b09b4ebb7e143603668ae192baaeee?el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=ntex-rs) (d808574) will **increase** coverage by `0.04%`. > The diff coverage is `0.00%`.  ```diff @@            Coverage Diff             @@ ##           master     #130      +/-   ## ========================================== + Coverage   86.88%   86.92%   +0.04%      ==========================================   Files         187      187                 Lines       21404    21404               =======================================
  > thanks. i made new release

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

### Incident Patch 1: `6995a38d` (2026-12-12)
**Commit Message**: iocp: Shut down the reactor when a task or a handler panics

The runtime catches the panic of a task or a completion handler, and the
IOCP reactor was then dropped without its shutdown, with operations still
in flight, so the kernel could complete them into freed memory. A handler
panic also dropped the handlers taken for the dispatch, and a panicking
handler factory left the reactor without handlers, so the next
registration panicked.

The handlers are now taken through a guard that puts them back when
unwinding, and `Driver::run()` catches a panic of its loop, runs the
shutdown and resumes the panic. A panic during the shutdown aborts, since
unwinding out of it would drop handlers with operations in flight. As with
io-uring, completions dequeued in the same batch after a panicking handler
are not dispatched: the shutdown waits for them up to its timeout, then
leaks their memory.

Document why the stream ops stay live across a dispatch that drops the
stream's handle: the io task is dropped without its shutdown only when its
poll panics or the runtime is dropped, and in both cases the reactor
dispatches nothing more to the io layer. The SAFETY comments of the read
and write complet

**File**: `ntex-net/CHANGES.md` (modified, +5/-0)
```diff
@@ -20,6 +20,11 @@
   then. A connect never completed, and a stream could start a send that the
   kernel still owned when its memory was freed
 
+* iocp: Run the reactor shutdown when a task or a completion handler panics.
+  The runtime catches the panic, and the reactor was dropped with operations
+  in flight, so the kernel could complete them into freed memory. A panicking
+  handler factory also left the reactor without handlers
+
 * iocp: Keep the stream and connect handlers per reactor instead of per
   thread. With several IOCP reactors on one thread, for example outside a
   `System`, a reactor used the handlers of another: its connects never
```

**File**: `ntex-net/src/iocp/ops.rs` (modified, +13/-5)
```diff
@@ -409,9 +409,17 @@ impl ReadOperation {
         if let Some((ctx, err)) = failed {
             ctx.with_read_buf(|_| Poll::Ready(Err(err)));
         } else {
-            // SAFETY: the op stays live, its item is freed only once
-            // `StreamCtl` is dropped, and `optr` is its kernel header. No
-            // borrow of the op is held.
+            // `read()` does not take the completion as readiness, a blocking
+            // socket is re-checked with another zero-byte recv first. This
+            // costs one call per input on the blocking fallback only, and a
+            // recv cancelled from outside reports no input, so reading after
+            // it would block the reactor.
+            //
+            // SAFETY: `optr` is the op's kernel header, and no borrow of the
+            // op is held. The op stays live even if the read drops the
+            // stream's `Handle`: the item is freed only once `StreamCtl` is
+            // dropped too, which does not happen while a stream that is not
+            // closing is dispatched, see `StreamOpsStorage::drop_stream()`.
             unsafe { Self::read(this, optr.cast()) };
         }
         None
@@ -593,8 +601,8 @@ impl WriteOperation {
         };
 
         let status = ctx.update_write_status(st);
-        // SAFETY: the op stays live, its item is freed only once `StreamCtl`
-        // is dropped, and the io task that owns it does not run from here.
+        // SAFETY: the op stays live even if the write drops the stream's
+        // `Handle`, as for a read completion, see `ReadOperation::completed()`.
         // No borrow of the op is held.
         if unsafe { (*this).resume(status) } {
             // SAFETY: as above, `optr` is the op's kernel header
```

**File**: `ntex-net/src/iocp/reactor.rs` (modified, +204/-53)
```diff
@@ -1,4 +1,6 @@
+use std::ops::{Deref, DerefMut};
 use std::os::windows::io::{AsRawHandle, AsRawSocket, FromRawHandle, OwnedHandle, RawHandle};
+use std::panic::{self, AssertUnwindSafe};
 use std::sync::{Arc, OnceLock, atomic::AtomicU8, atomic::Ordering};
 use std::time::{Duration, Instant};
 use std::{cell::Cell, cell::OnceCell, fmt, io, mem, net, ptr};
@@ -61,6 +63,48 @@ pub(crate) trait Handler {
     fn cleanup(&mut self) {}
 }
 
+#[allow(clippy::box_collection)]
+type Handlers = Box<Vec<Box<dyn Handler>>>;
+
+/// Handlers taken out of the reactor, put back when dropped.
+///
+/// Handlers own the memory of their in-flight operations. Put back while
+/// unwinding, they are released by the reactor shutdown once the kernel is
+/// done with it, instead of being dropped with the panic.
+struct TakenHandlers<'a> {
+    slot: &'a Cell<Option<Handlers>>,
+    handlers: Option<Handlers>,
+}
+
+impl<'a> TakenHandlers<'a> {
+    /// Returns `None` if the handlers are taken already, by a registration
+    /// or a dispatch that is in progress.
+    fn new(slot: &'a Cell<Option<Handlers>>) -> Option<Self> {
+        let handlers = Some(slot.take()?);
+        Some(Self { slot, handlers })
+    }
+}
+
+impl Deref for TakenHandlers<'_> {
+    type Target = Vec<Box<dyn Handler>>;
+
+    fn deref(&self) -> &Self::Target {
+        self.handlers.as_ref().unwrap()
+    }
+}
+
+impl DerefMut for TakenHandlers<'_> {
+    fn deref_mut(&mut self) -> &mut Self::Target {
+        self.handlers.as_mut().unwrap()
+    }
+}
+
+impl Drop for TakenHandlers<'_> {
+    fn drop(&mut self) {
+        self.slot.set(self.handlers.take());
+    }
+}
+
 /// IOCP reactor api.
 pub(crate) struct ReactorApi {
     hnd: u32,
@@ -104,8 +148,7 @@ pub struct Reactor {
     hid: Cell<u32>,
     #[allow(clippy::struct_field_names)]
     reactor: Arc<ReactorInner>,
-    #[allow(clippy::box_collection, clippy::type_complexity)]
-    handlers: Cell<Option<Box<Vec<Box<dyn Handler>>>>>,
+    handlers: Cell<Option<Handlers>>,
     /// The reactor has shut down, see [`Reactor::check_running()`]
     stopped: Cell<bool>,
     /// Registered on first use, see [`StreamOps::get()`]. The ops belong to
@@ -144,16 +187,14 @@ impl Reactor {
     where
         F: FnOnce(ReactorApi) -> Box<dyn Handler>,
     {
-        let mut handlers = self
-            .handlers
-            .take()
+        let mut handlers = TakenHandlers::new(&self.handlers)
             .expect("Cannot register an IOCP handler during registration or dispatch");
         let hnd = self.hid.get() + 1;
         handlers.push(f(ReactorApi {
             hnd,
             reactor: self.reactor.clone(),
         }));
-        self.handlers.set(Some(handlers));
+        drop(handlers);
         self.hid.set(hnd);
     }
 }
@@ -258,48 +299,55 @@ impl ntex_rt::Driver for Reactor {
         // the reactor sends scheduled writes after running tasks
         let writes = ntex_io::DriverWrites::enable();
 
-        let result = loop {
-            let timeout = match crate::helpers::poll(rt, &writes) {
-                PollResult::Pending(Some(timeout)) => {
-                    // round up, a shorter wait would poll before the timers are due
-                    let ms = timeout.as_nanos().div_ceil(1_000_000);
-                    u32::try_from(ms).unwrap_or(INFINITE - 1).min(INFINITE - 1)
-                }
-                PollResult::Pending(None) => INFINITE,
-                PollResult::PollAgain => 0,
-                PollResult::Ready => break Ok(()),
-            };
-
-            let result = syscall!(
-                BOOL,
-                GetQueuedCompletionStatusEx(
-                    self.reactor.port.as_raw_handle().cast(),
-                    events.as_mut_ptr().cast(),
-                    512,
-                    &raw mut recv_count,
-                    timeout,
-                    0
-                )
-            );
-            // tasks woken until the runtime is polled do not need to notify
-            rt.awake();
-
-            if let Err(err) = result {
-                if err.raw_os_error() != Some(WAIT_TIMEOUT.cast_signed()) {
-                    break Err(err);
+        // A panic of a task or a handler must not skip the shutdown, which
+        // releases handlers only after the kernel is done with their memory.
+        let result = panic::catch_unwind(AssertUnwindSafe(|| {
+            loop {
+                let timeout = match crate::helpers::poll(rt, &writes) {
+                    PollResult::Pending(Some(timeout)) => {
+                        // round up, a shorter wait would poll before the timers are due
+                        let ms = timeout.as_nanos().div_ceil(1_000_000);
+                        u32::try_from(ms).unwrap_or(INFINITE - 1).min(INFINITE - 1)
+                    }
+                    PollResult::Pending(None) => INFINITE,
+                    PollResult::PollAgain => 0,
+                    PollResult::Ready => break Ok(()),
+        
```

**File**: `ntex-net/src/iocp/stream.rs` (modified, +16/-1)
```diff
@@ -469,7 +469,8 @@ impl Handler for StreamOpsHandler {
                 .map(|item| (item.ops.read_ptr(), item.ops.read_overlapped()))
         });
         if let Some((op, overlapped)) = op {
-            // SAFETY: see `StreamCtl::read()`
+            // SAFETY: as in `StreamCtl::read()`. The item is not closing, so
+            // its `StreamCtl` is alive, see `StreamOpsStorage::drop_stream()`.
             unsafe { ops::ReadOperation::notified(op, overlapped) };
         }
     }
@@ -777,6 +778,20 @@ impl StreamItem {
 }
 
 impl StreamOpsStorage {
+    /// Marks the io task's handle dropped. The item is freed once the
+    /// `Handle` is dropped too and no operation is in flight.
+    ///
+    /// The ops are not paused here. A dispatch that reaches the io layer can
+    /// drop the `Handle`, so it relies on `StreamCtl` staying alive. Tasks
+    /// are not polled from a dispatch, and the io task is dropped only:
+    /// - after its `shutdown()` started the close, completions are then
+    ///   handled without the io layer and notifications skip the item,
+    /// - when its poll panics. ntex-rt does not catch task panics, the
+    ///   panic ends the reactor's run loop, and the reactor shuts down
+    ///   without dispatching to the io layer again, see `Driver::run()`,
+    /// - when the runtime is dropped, after the reactor has shut down.
+    ///
+    /// A runtime that catches the panics of its tasks would break this.
     fn drop_stream(&mut self, id: usize) {
         // Dropping while `StreamOps` handling event. The item is gone if
         // `cleanup()` already released it.
```

---

### Incident Patch 2: `ef791950` (2026-12-12)
**Commit Message**: Fix aliasing of the IOCP read op when a read ends the connection

ReadOperation::read() took &mut self and kept it while IoContext calls
ran filters, woke tasks and terminated the connection. A read that
fails, after a peer reset for example, terminates the connection, which
drops the stream's handle during the read. Its drop reads the op: the
trace log in drop_weak_stream() takes its tag, and release_if_done()
checks is_pending() in every build. Both alias the live &mut, which is
undefined behavior.

read() and notified() now take a raw pointer, like
WriteOperation::write(), and borrow the op only to update its flags,
never across an IoContext call. The socket, the fixed blocking and
notify flags and a clone of the context are taken up front, so the recv
closure does not touch the op. completed() ends its borrow before it
reports an error through a cloned context or resumes the read.

A test-only recv override fails the next recv without a syscall, which
Miri cannot make. miri_read_reset_handle_drop_does_not_alias reads the
op from the handle's drop during a reset read. Miri reports the
protected &mut self of the old read() and passes with this change,
under both stacked and tree 

**File**: `ntex-net/CHANGES.md` (modified, +4/-0)
```diff
@@ -6,6 +6,10 @@
   as errors instead of zero-byte transfers or successful connects, and a send
   to a shut down socket as `BrokenPipe`
 
+* iocp: Fix undefined behavior when a read terminates the connection, for
+  example after a peer reset: the read held a mutable borrow of its operation
+  while the stream's handle, dropped by the termination, read it
+
 ## [4.14.1] - 2026-12-04
 
 * The io-uring, polling and IOCP reactors send the writes that connections
```

**File**: `ntex-net/src/iocp/ops.rs` (modified, +186/-60)
```diff
@@ -5,11 +5,16 @@ use windows_sys::Win32::{
     Foundation::{ERROR_IO_PENDING, ERROR_NOT_FOUND, ERROR_OPERATION_ABORTED, GetLastError},
     Networking::WinSock::{
         SOCKET_ERROR, WSABUF, WSAECONNABORTED, WSAECONNRESET, WSAENETRESET, WSAETIMEDOUT,
-        WSAEWOULDBLOCK, WSARecv, WSASend, recv,
+        WSAEWOULDBLOCK, WSARecv, WSASend,
     },
     System::IO::{CancelIoEx, OVERLAPPED},
 };
 
+#[cfg(test)]
+use tests::recv;
+#[cfg(not(test))]
+use windows_sys::Win32::Networking::WinSock::recv;
+
 use ntex_bytes::{BufMut, BytePages};
 use ntex_io::{IoContext, IoTaskStatus};
 use ntex_rt::syscall;
@@ -141,16 +146,19 @@ impl ReadOperation {
     }
 
     /// Input is available, reads it unless reading is paused or closing.
-    pub(crate) fn notified(&mut self, overlapped: *mut OVERLAPPED) {
+    ///
+    /// # Safety
+    ///
+    /// Same as for [`read`](Self::read).
+    pub(crate) unsafe fn notified(this: *mut Self, overlapped: *mut OVERLAPPED) {
+        // SAFETY: the caller guarantees `this` is live and not borrowed, the
+        // borrow ends before the read
+        let rd = unsafe { &*this };
         #[cfg(feature = "trace")]
-        log::trace!(
-            "{}: RcvNotify({}) {:?}",
-            self.ctx.tag(),
-            self.io,
-            self.flags
-        );
-        if !self.flags.intersects(Flags::PAUSED | Flags::CLOSING) {
-            self.read(overlapped);
+        log::trace!("{}: RcvNotify({}) {:?}", rd.ctx.tag(), rd.io, rd.flags);
+        if !rd.flags.intersects(Flags::PAUSED | Flags::CLOSING) {
+            // SAFETY: guaranteed by the caller
+            unsafe { Self::read(this, overlapped) };
         }
     }
 
@@ -237,28 +245,48 @@ impl ReadOperation {
     ///
     /// `overlapped` is the read op's kernel header, null for a socket read
     /// through notifications, which never waits with a recv.
-    pub(crate) fn read(&mut self, overlapped: *mut OVERLAPPED) {
-        self.flags.remove(Flags::PAUSED);
-        if self.flags.contains(Flags::WAITING) {
-            return;
-        }
+    ///
+    /// `IoContext` calls run filters and wake tasks, and can terminate the
+    /// connection, which drops its handle. These can access the op, so it is
+    /// never borrowed across them, as for [`WriteOperation::write_with`].
+    ///
+    /// # Safety
+    ///
+    /// `this` must point to a live read op that is not borrowed for the
+    /// duration of the call, and `overlapped` must be its kernel header, or
+    /// null if it has none.
+    pub(crate) unsafe fn read(this: *mut Self, overlapped: *mut OVERLAPPED) {
+        let (io, ctx, blocking, notify) = {
+            // SAFETY: the caller guarantees `this` is live and not borrowed,
+            // the borrow ends before anything else runs
+            let rd = unsafe { &mut *this };
+            rd.flags.remove(Flags::PAUSED);
+            if rd.flags.contains(Flags::WAITING) {
+                return;
+            }
 
-        #[cfg(feature = "trace")]
-        log::trace!("{}: Rcv({})", self.ctx.tag(), self.io);
+            #[cfg(feature = "trace")]
+            log::trace!("{}: Rcv({})", rd.ctx.tag(), rd.io);
+
+            // both are fixed once the stream is registered
+            let blocking = rd.flags.contains(Flags::BLOCKING);
+            let notify = rd.flags.contains(Flags::NOTIFY);
+            (rd.io, rd.ctx.clone(), blocking, notify)
+        };
 
         // A blocking socket is only read once it has been reported readable
-        let mut readable = !self.flags.contains(Flags::BLOCKING);
+        let mut readable = !blocking;
         loop {
             if readable {
                 // a read that fills the buffer is likely to leave more input
                 // behind, a shorter one most likely drained the socket
                 let mut drained = false;
                 let mut ended = Flags::empty();
-                let st = self.ctx.with_read_buf(|buf| {
+                let st = ctx.with_read_buf(|buf| {
                     let chunk = buf.chunk_mut();
                     let len = i32::try_from(chunk.len()).unwrap_or(i32::MAX);
                     // SAFETY: The live socket writes at most `len` bytes into this borrowed spare chunk.
-                    let res = unsafe { recv(self.io as _, chunk.as_mut_ptr(), len, 0) };
+                    let res = unsafe { recv(io as _, chunk.as_mut_ptr(), len, 0) };
                     if res == SOCKET_ERROR {
                         let err = io::Error::last_os_error();
                         if err.raw_os_error() == Some(WSAEWOULDBLOCK) {
@@ -275,27 +303,29 @@ impl ReadOperation {
                         let size = usize::try_from(res).unwrap_or_default();
                         // a queued FIN raises no edge after a short read, so a
                         // notified socket is read until it would block
-                        drained = res < len && !self.flags.contains(Flags::NOTIFY);
+                        drained = res < le
```

**File**: `ntex-net/src/iocp/stream.rs` (modified, +9/-6)
```diff
@@ -243,8 +243,9 @@ struct StreamItem {
     addr: Option<net::SocketAddr>,
     // Boxed so that a reference to the item does not cover them: a recv that
     // completes immediately runs the read filters inside `ReadOperation::read()`,
-    // and a write they issue borrows the item while that `&mut` is live. This
-    // also keeps their addresses stable while the slab grows and moves items.
+    // and a write they issue borrows the item while the read is in progress.
+    // This also keeps their addresses stable while the slab grows and moves
+    // items.
     ops: OpPairBox<ops::ReadOperation, ops::WriteOperation>,
     close: Option<pool::Sender<io::Result<()>>>,
 }
@@ -459,7 +460,7 @@ impl Handler for StreamOpsHandler {
         });
         if let Some((op, overlapped)) = op {
             // SAFETY: see `StreamCtl::read()`
-            unsafe { (*op).notified(overlapped) };
+            unsafe { ops::ReadOperation::notified(op, overlapped) };
         }
     }
 
@@ -676,9 +677,11 @@ impl StreamCtl {
             // stable. It is only freed once this handle is dropped or the
             // reactor stops. A close only starts from `shutdown()`, never from
             // within the read.
-            // A write issued from within the read borrows the item, which does
-            // not overlap the boxed payload. Neither borrow covers the header.
-            unsafe { (*op).read(overlapped) };
+            // No borrow of the op is taken here, and the read holds none while
+            // it runs filters, wakes tasks or terminates the connection, so the
+            // stream's handle and a write issued from within the read can
+            // access the item.
+            unsafe { ops::ReadOperation::read(op, overlapped) };
         }
     }
 
```

---

### Incident Patch 3: `92e1c1d4` (2026-12-13)
**Commit Message**: Drop futures spawned without a runtime instead of panicking

spawn(), spawn_detached(), rt::spawn(), rt::spawn_detached() and
spawn_sendable() no longer panic when no runtime is active on the
current thread. The future is dropped without running, a warning with
the caller's location is logged, and the returned handle is finished
and resolves to JoinError.

**File**: `Cargo.toml` (modified, +1/-1)
```diff
@@ -64,7 +64,7 @@ ntex-io = "4.10.1"
 ntex-macros = "4.8.0"
 ntex-net = "4.14.2"
 ntex-router = "2.3.0"
-ntex-rt = "4.11.0"
+ntex-rt = "4.12.0"
 ntex-server = "4.8.1"
 ntex-service = "5.10.2"
 ntex-tls = "4.12.0"
```

**File**: `docs/4-runtime.md` (modified, +5/-2)
```diff
@@ -79,8 +79,11 @@ async fn main() {
 ```
 
 Neither the future nor its result needs to be `Send`. The future must be
-`'static`, so use `async move` when it captures owned values. Calling `spawn()`
-outside a running ntex runtime panics.
+`'static`, so use `async move` when it captures owned values. Outside a running
+runtime, `spawn()` does not panic: it drops the future without running it and
+logs a warning, and awaiting the returned handle gives a `JoinError`. With the
+Tokio backend, calling it inside a Tokio runtime but outside a `LocalSet` still
+panics; ntex systems always run one.
 
 Await the returned [`JoinHandle`] when you need the task's output. If you no
 longer need the work, call `cancel()`. Use `is_finished()` to check whether it
```

**File**: `ntex-rt/CHANGES.md` (modified, +8/-0)
```diff
@@ -1,5 +1,13 @@
 # Changes
 
+## [4.12.0] - 2026-12-14
+
+* `spawn()`, `spawn_detached()`, `rt::spawn()`, `rt::spawn_detached()` and
+  `spawn_sendable()` no longer panic without a runtime on the current thread.
+  They drop the future without running it and log a warning, and the returned
+  handle resolves to `JoinError`. With the `tokio` feature this applies outside
+  any Tokio runtime; inside one, spawning outside a `LocalSet` still panics
+
 ## [4.11.0] - 2026-12-03
 
 * Add a precise timer wheel with 1 ms precision at any delay,
```

**File**: `ntex-rt/Cargo.toml` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 [package]
 name = "ntex-rt"
-version = "4.11.0"
+version = "4.12.0"
 authors = ["ntex contributors <team@ntex.rs>"]
 description = "ntex runtime"
 keywords = ["network", "framework", "async", "futures"]
```

**File**: `ntex-rt/src/handle.rs` (modified, +24/-8)
```diff
@@ -13,15 +13,22 @@ pub(crate) type SpawnLocation = &'static Location<'static>;
 /// the handle detaches the task unless [`cancel_on_drop`](Self::cancel_on_drop)
 /// is enabled.
 /// Awaiting it yields the task's output, or an error if no output is available,
-/// for example after cancellation, a task panic, or runtime shutdown.
+/// for example after cancellation, a task panic, runtime shutdown, or spawning
+/// without a runtime.
 #[derive(Debug)]
 pub struct JoinHandle<T> {
-    task: Task<T>,
+    // `None` if the future was dropped because no runtime was active
+    task: Option<Task<T>>,
 }
 
 impl<T> JoinHandle<T> {
     pub(crate) fn new(task: Task<T>) -> Self {
-        JoinHandle { task }
+        JoinHandle { task: Some(task) }
+    }
+
+    /// Returns a finished handle without a task, it resolves to [`JoinError`].
+    pub(crate) fn empty() -> Self {
+        JoinHandle { task: None }
     }
 
     /// Requests cancellation when this handle is dropped instead of detaching the task.
@@ -31,7 +38,9 @@ impl<T> JoinHandle<T> {
     /// method still overrides this setting.
     #[must_use]
     pub fn cancel_on_drop(self) -> Self {
-        self.task.set_cancel_on_drop(true);
+        if let Some(task) = &self.task {
+            task.set_cancel_on_drop(true);
+        }
         self
     }
 
@@ -40,7 +49,9 @@ impl<T> JoinHandle<T> {
     /// The future is dropped when the runtime next processes the task, or
     /// during runtime shutdown. A running poll is not interrupted.
     pub fn cancel(self) {
-        self.task.cancel();
+        if let Some(task) = self.task {
+            task.cancel();
+        }
     }
 
     /// Detaches the task so it continues running independently.
@@ -51,20 +62,25 @@ impl<T> JoinHandle<T> {
         note = "Drop the handle instead if cancel_on_drop() is not enabled"
     )]
     pub fn detach(self) {
-        self.task.set_cancel_on_drop(false);
+        if let Some(task) = &self.task {
+            task.set_cancel_on_drop(false);
+        }
     }
 
     /// Returns `true` if the task completed or was closed without an output.
     pub fn is_finished(&self) -> bool {
-        self.task.is_finished()
+        self.task.as_ref().is_none_or(Task::is_finished)
     }
 }
 
 impl<T> Future for JoinHandle<T> {
     type Output = Result<T, JoinError>;
 
     fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
-        self.task.poll_join(cx).map(|out| out.ok_or(JoinError))
+        match &mut self.task {
+            Some(task) => task.poll_join(cx).map(|out| out.ok_or(JoinError)),
+            None => Poll::Ready(Err(JoinError)),
+        }
     }
 }
 
```

**File**: `ntex-rt/src/lib.rs` (modified, +3/-1)
```diff
@@ -5,7 +5,9 @@
 //! thread, allowing tasks to use types that are not `Send`.
 //!
 //! Use [`System::build()`] to configure a system, [`spawn()`] to start a local
-//! task, and [`spawn_blocking()`] for blocking work.
+//! task, and [`spawn_blocking()`] for blocking work. Without a runtime on the
+//! current thread, [`spawn()`] drops the future without running it, and its
+//! handle resolves to [`JoinError`].
 //!
 //! Local [`JoinHandle`]s are neither `Send` nor `Sync`, even for `Send` outputs.
 //! They detach on drop by default. Use [`JoinHandle::cancel_on_drop()`] to
```

**File**: `ntex-rt/src/rt/mod.rs` (modified, +20/-10)
```diff
@@ -3,8 +3,9 @@
 //! This module always uses the native scheduler, regardless of which runtime
 //! backend is selected at the crate root. Its spawning functions and handles
 //! are re-exported at the crate root when neither `tokio` nor `compio` is enabled.
-//! The free spawning functions require an active [`Runtime`], not an active
-//! [`System`](crate::System).
+//! The free spawning functions use the active [`Runtime`], not the active
+//! [`System`](crate::System). Without one, they drop the future without
+//! running it.
 //!
 //! A [`Driver`] supplies the event loop and interprets the [`PollResult`]
 //! returned by [`Runtime::poll`]. [`Runtime::block_on`] installs the native
@@ -87,18 +88,23 @@ pub fn now() -> Instant {
 /// the join handle is held, the task stays pending instead. The Tokio and
 /// Compio adapters keep such tasks until the runtime shuts down.
 ///
-/// # Panics
-///
-/// Panics if no native runtime is active on the current thread.
+/// Without a native runtime on the current thread, or while the runtime shuts
+/// down, the future is dropped without running, a warning is logged, and the
+/// returned handle is finished and resolves to [`JoinError`].
 #[track_caller]
 pub fn spawn<F>(fut: F) -> JoinHandle<F::Output>
 where
     F: Future + 'static,
 {
     let location = Location::caller();
+    if !CURRENT_RUNTIME.is_set() {
+        crate::task::no_runtime(location);
+        drop(fut);
+        return JoinHandle::empty();
+    }
     let fut = crate::task::wrap(fut);
     // SAFETY: The current runtime is owner-local, and the wrapped future is `'static`.
-    Runtime::with_current(|rt| unsafe { rt.spawn_at(fut, location) })
+    CURRENT_RUNTIME.with(|rt| unsafe { rt.spawn_at(fut, location) })
 }
 
 /// Spawns a future on the current thread without a join handle.
@@ -108,18 +114,22 @@ where
 /// does not create a join handle. Without a handle, the task is cancelled as
 /// soon as it is pending and no clone of its waker is stored, see [`spawn()`].
 ///
-/// # Panics
-///
-/// Panics if no native runtime is active on the current thread.
+/// Without a native runtime on the current thread, or while the runtime shuts
+/// down, the future is dropped without running and a warning is logged.
 #[track_caller]
 pub fn spawn_detached<F>(fut: F)
 where
     F: Future + 'static,
 {
     let location = Location::caller();
+    if !CURRENT_RUNTIME.is_set() {
+        crate::task::no_runtime(location);
+        drop(fut);
+        return;
+    }
     let fut = crate::task::wrap(fut);
     // SAFETY: The current runtime is owner-local, and the wrapped future is `'static`.
-    Runtime::with_current(|rt| unsafe { rt.spawn_detached_at(fut, location) });
+    CURRENT_RUNTIME.with(|rt| unsafe { rt.spawn_detached_at(fut, location) });
 }
 
 /// Log target of the scheduler, also used by its submodules.
```

**File**: `ntex-rt/src/rt_compio.rs` (modified, +27/-14)
```diff
@@ -1,3 +1,4 @@
+use std::panic::Location;
 use std::sync::{Arc, atomic::AtomicU64, atomic::Ordering};
 use std::task::{Context, Poll, ready};
 use std::time::{Duration, Instant};
@@ -117,12 +118,10 @@ pub fn set_stopping(stopping: bool) {
 /// without one no task callbacks are applied.
 ///
 /// If the runtime is shutting down, the future is dropped without running and
-/// the returned handle resolves to [`JoinError`].
-///
-/// # Panics
-///
-/// Panics if no Compio runtime is active when a task must be spawned.
+/// the returned handle resolves to [`JoinError`]. Outside a Compio runtime,
+/// the future is dropped the same way and a warning is logged.
 #[inline]
+#[track_caller]
 pub fn spawn<F>(f: F) -> JoinHandle<F::Output>
 where
     F: Future + 'static,
@@ -132,20 +131,25 @@ where
         return JoinHandle::new(None);
     }
 
-    JoinHandle::new(Some(compio_runtime::spawn(crate::task::wrap(f))))
+    match compio_runtime::Runtime::try_with_current(|rt| rt.spawn(crate::task::wrap(f))) {
+        Ok(task) => JoinHandle::new(Some(task)),
+        Err(spawn) => {
+            crate::task::no_runtime(Location::caller());
+            drop(spawn);
+            JoinHandle::new(None)
+        }
+    }
 }
 
 #[inline]
+#[track_caller]
 /// Spawns a future on the current thread without a join handle.
 ///
 /// Like [`spawn()`], this applies registered task callbacks and supports
 /// non-`Send` futures and outputs. The output is discarded on completion, and no
 /// ntex join handle is returned. If the runtime is shutting down, the future
-/// is dropped without running.
-///
-/// # Panics
-///
-/// Panics if no Compio runtime is active when a task must be spawned.
+/// is dropped without running. Outside a Compio runtime, the future is dropped
+/// the same way and a warning is logged.
 pub fn spawn_detached<F>(f: F)
 where
     F: Future + 'static,
@@ -154,7 +158,14 @@ where
         drop(f);
         return;
     }
-    compio_runtime::spawn(crate::task::wrap(f)).detach();
+
+    match compio_runtime::Runtime::try_with_current(|rt| rt.spawn(crate::task::wrap(f))) {
+        Ok(task) => task.detach(),
+        Err(spawn) => {
+            crate::task::no_runtime(Location::caller());
+            drop(spawn);
+        }
+    }
 }
 
 /// Error returned when a Compio-backed task ends without an output.
@@ -176,7 +187,8 @@ impl std::error::Error for JoinError {}
 ///
 /// Returned by [`spawn()`]. Dropping the handle detaches the task unless
 /// [`cancel_on_drop`](Self::cancel_on_drop) is enabled.
-/// Awaiting it returns the task output or [`JoinError`] if the task ends without one.
+/// Awaiting it returns the task output or [`JoinError`] if the task ends without one,
+/// including when it was spawned outside a Compio runtime.
 #[derive(Debug)]
 pub struct JoinHandle<T> {
     task: Option<compio_runtime::JoinHandle<T>>,
@@ -225,7 +237,8 @@ impl<T> JoinHandle<T> {
         self.cancel_on_drop = false;
     }
 
-    /// Returns `true` if the task has finished or was rejected during shutdown.
+    /// Returns `true` if the task has finished, or was rejected during shutdown
+    /// or because no Compio runtime was active.
     pub fn is_finished(&self) -> bool {
         match &self.task {
             Some(t) => t.is_finished(),
```

#### Recent Merged Pull Requests:
- **PR #1273** (2026-12-13): Drop futures spawned without a runtime instead of panicking (@fafhrd91)
- **PR #1272** (2026-12-13): x509: expose `OpensslCaCerts` (under the `openssl` feature) to use Op… (@fafhrd91)
- **PR #1271** (closed): Srv backlog (@fafhrd91)
- **PR #1270** (2026-12-13): Request large listen backlogs with SOMAXCONN_HINT on Windows (@fafhrd91)
- **PR #1269** (2026-12-13): Rename the secure TLS APIs to tls (@fafhrd91)
- **PR #1268** (2026-12-12): Iocp hardening (@fafhrd91)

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

## X. iocp: Shut down the reactor when a task or a handler panics

**RULE**:
When implementing operations in `ntex-net/CHANGES.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ntex-rs/ntex. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6995a38d`: iocp: Shut down the reactor when a task or a handler panics. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `ntex-net/CHANGES.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
* iocp: Run the reactor shutdown when a task or a completion handler panics.
  The runtime catches the panic, and the reactor was dropped with operations
  in flight, so the kernel could complete them into freed memory. A panicking
  handler factory also left the reactor without handlers

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6995a38d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
