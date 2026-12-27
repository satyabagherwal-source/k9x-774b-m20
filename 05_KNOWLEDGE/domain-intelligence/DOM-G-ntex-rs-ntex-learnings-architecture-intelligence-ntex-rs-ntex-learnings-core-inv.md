# Domain G — Architecture Intelligence: Architecture Intelligence: ntex-rs-ntex-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "ntex-rs-ntex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T10:10:03.186Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ntex-rs-ntex-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ntex-rs-ntex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T10:10:03.186Z`  
> **Learning ID**: `LEARN-EVO-ntex-rs-ntex-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from ntex-rs-ntex-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/ntex-rs-ntex-learnings.md`  
> **Source**: github ([https://github.com/ntex-rs/ntex](https://github.com/ntex-rs/ntex))  
> **Source Version**: `cb064322`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-27T10:07:26.583Z  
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
> **Harvest Timestamp**: 2026-12-27T10:07:26.398Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ntex-rs/ntex`
- **Description**: framework for composable networking services 
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 2587 stars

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
        .map_or(Cow::Borrowed("crate"), |p| p.to_string_lossy());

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
    /// -
```

### Core Architecture Module: `ntex-io/src/io/state.rs`
```
use std::task::{Context, Poll};
use std::{fmt, future::poll_fn, hash, io, ptr};

#[cfg(feature = "tracker")]
use ntex_bytes::BytesTracker;
use ntex_bytes::{BytePageSize, BytesMut};
use ntex_service::cfg::Cfg;

use crate::buf::DiscardedOutput;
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

    /// Checks whether the filter chain is gone, usually because the `Io` was
    /// dropped.
    pub(crate) fn is_io_dropped(&self) -> bool {
        self.filter_kind.get() == super::FilterKind::Unset
    }

    pub(crate) fn notify_timeout(&self) {
        if self.flags.check_dispatcher_timeout_unset() {
            self.wake_dispatch_task();
            log::trace!("{}: Timer, notify dispatcher", self.cfg().tag());
        }
    }

    /// Records that the dispatcher timer expired and notifies the dispatcher.
    pub(crate) fn notify_timer_expired(&self) {
        self.flags.set_timer_expired();
        self.notify_timeout();
    }

    /// Wakes all registered waiters, including disconnect waiters.
    pub(crate) fn notify_disconnect(&self) {
        self.extensions.wake_all();
    }

    /// Returns the recorded I/O error.
    ///
    /// A copy stays recorded, so later calls return it too.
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

    /// Returns the recorded I/O error, or a `NotConnected` error if there is
    /// none.
    pub(crate) fn error_or_disconnected(&self) -> io::Error {
        self.error()
            .unwrap_or_else(|| io::Error::new(io::ErrorKind::NotConnected, "Disconnected"))
    }

    pub(crate) fn filters_stopped(&self) {
        // The shutdown deadline is not reset, so one `shutdown_timeout`
        // bounds both shutdown phases.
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

    /// Aborts the connection instead of closing it gracefully.
    ///
    /// This is the only way to make the transport see
    /// [`Readiness::Terminate`](crate::Readiness::Terminate). Failures go
    /// through [`terminate_connection`](Self::terminate_connection), which lets
    /// the transport close the connection gracefully.
    pub(crate) fn force_close_connection(&self) {
        self.begin_terminate(None, true);
    }

    pub(crate) fn terminate_connection(&self, err: Option<io::Error>) {
        self.begin_terminate(err, false);
    }

    /// Moves the connection onto the termination path.
    ///
    /// Only the first call runs the teardown work.
    fn begin_terminate(&self, err: Option<io::Error>, force: bool) {
        self.set_error(err);
        if self.flags.begin_terminate(force) {
            log::trace!("{}: Terminate io", self.cfg().tag());
            self.discard_inflight();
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

    /// Frees output that can no longer be delivered, see
    /// [`is_output_discarded`](Self::is_output_discarded).
    fn discard_output(&self) {
        self.discard_inflight();
        let res = self.buffer.discard_write();
        if res != DiscardedOutput::Empty {
            // see `discard_inflight`
            self.flags.unset_write_flush();
        }
        // with a buffer in use, its user updates the buffered size afterwards
        if res != DiscardedOutput::InUse {
            self.sync_write_buffered();
        }
    }

    /// Drops the accounting of buffers held by the transport, they are gone
    /// with it.
    ///
    /// A full flush waiting for that output has failed. The flush flag is
    /// cleared, otherwise `Io::poll_flush` takes the missing output for a
    /// flush that completed before the connection ended.
    fn discard_inflight(&self) {
        if self.wr_inflight.replace(0) != 0 {
            self.flags.unset_write_flush();
        }
    }

    /// Checks whether output can no longer be delivered, because the
    /// transport is gone or aborts the connection.
    pub(crate) fn is_output_discarded(&self) -> bool {
        self.flags.is_closed() || self.flags.is_force_closing()
    }

    /// Records that the local side closes the connection.
    ///
    /// Does nothing if the connection is already closing or the peer closed it
    /// first.
    pub(crate) fn set_closed_locally(&self) {
        if matches!(self.close.get(), Close::Unset)
            && self.flags.is_active()
            && !self.flags.is_read_eof()
        {
            self.close.set(Close::Local);
        }
    }

    /// Starts a graceful shutdown with the filter chain and wakes the read
    /// and write tasks.
    ///
    /// Does nothing unless the connection is active.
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

    /// Returns an empty read buffer of the current read page size, taken from
    /// the page cache.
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

    /// Switches the read buffer tracker to the mode of `cfg`, before `cfg`
    /// replaces the current config.
    ///
    /// The read buffers held by the stack are charged to the new tracker,
    /// unless the new mode is disabled.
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

    /// Res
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
    /// Bytes consumed by the last decode attempt if it produced no item, for
    /// example a partial frame the codec keeps internally. Otherwise 0.
    pub consumed: usize,
}

// capacity of the wake buffer kept for reuse
const MAX_SPARE_WAKERS: usize = 1024;

#[derive(Default)]
pub(crate) struct Extensions {
    // tasks waiting for I/O events by tag, allocated on first registration
    waiters: Cell<Option<Box<Waiters>>>,
    // filter callbacks for I/O events
    callbacks: Cell<Option<Rc<dyn IoCallbacks>>>,
}

impl Extensions {
    /// Runs `f` with the waiters, allocating them if needed.
    ///
    /// The waiters are taken out while `f` runs, so `f` must not run user
    /// code. Callers wake and drop wakers after `f` returns.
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

    /// Registers the waker of the waiter. A woken waiter gets a new entry.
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
    /// A reported wake clears the registration. The next poll registers again.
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
    /// Wakers are collected into a per-thread buffer reused across wakes. A
    /// nested wake allocates its own.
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
    /// The callbacks stay registered while `f` runs, and `f` may replace or
    /// take them. This call keeps them alive until `f` returns.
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

/// Deadline for a wait on output, started on the first poll.
pub(crate) struct WriteDeadline {
    timeout: Seconds,
    sleep: Option<Sleep>,
}

impl WriteDeadline {
    /// Creates a deadline. A zero timeout never expires.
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
        let wrapped = Waker::from(Arc::new(Wrapped {
     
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
/// Expiration returns `TimedOut`. Dropping the returned future drops the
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
/// identity. The transport must already be established.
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
/// The filter processes handshake records as they are read and written. The
/// `state` callback returns `true` while negotiation is in progress and `false`
/// on success. It must release backend state borrows before returning.
///
/// Pending output is flushed before each state check. Before returning a
/// handshake error reported by `state`, the helper tries to flush the whole
/// alert. A read carrying EOF gets one final state check, because it may also
/// contain the last handshake flight.
///
/// This helper applies neither a timeout nor a handshake-capacity limit. See
/// [`accept_slot`] for the limit.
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
        // flight, so check the handshake state once more before treating the
        // eof as a failure. If `process_read_buf` completed the handshake and
        // then reported an unauthenticated transport EOF, the handshake itself
        // succeeded, and the error surfaces on later reads.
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
/// The slot is taken in the poll that observes free capacity. Cancelling the
/// wait takes nothing.
pub(crate) async fn accept_slot() -> CounterGuard {
    match crate::MAX_SSL_ACCEPT_COUNTER.with(|c| c.try_get().ok_or_else(|| c.clone())) {
        Ok(guard) => guard,
        // the clone registers its own waker, so concurrent waiters don't overwrite each other
        Err(conns) => conns.acquire().await,
    }
}

/// Maps exactly `h2` to HTTP/2. Other ALPN values, or no value, fall back to HTTP/1.
pub(crate) fn http_protocol(alpn: Option<&[u8]>) -> HttpProtocol {
    if alpn == Some(crate::ALPN_H2.as_bytes()) {
        HttpProtocol::Http2
    } else {
        HttpProtocol::Http1
    }
}

/// Encodes ALPN protocols in wire format (length-prefixed).
///
/// Each protocol must be 1 to 255 bytes long, and the encoded list at most
/// 65535 bytes. Otherwise this fails with `InvalidInput`.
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
/// This only normalizes the syntax. It does not validate the host name, port,
/// or certificate.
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

    /// Registers an io for handshake callbacks and returns its index. The
    /// callbacks must be `Send + Sync`, so they refer to the io by this index.
    pub(crate) fn callback_io(io: IoRef) -> usize {
        CALLBACK_IO.with_borrow_mut(|ios| {
            ios.push(io);
            ios.len() - 1
        })
    }

    /// Queries a registered io fr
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

### Incident Patch 1: `acab845e` (2026-12-24)
**Commit Message**: Keep other polling streams open when a filter panics during a write

The polling reactor takes the stream slab out of its cell while it writes,
and a filter can run at that point. If the filter panicked and the
application caught the panic, the slab was dropped: all connections of the
worker were closed, and the worker stopped at the next access.

Put the slab back while unwinding too, so only the connection of the failed
filter is closed.

io-uring and IOCP still abort the process in this case, note that in the
ntex-io changelog.

**File**: `ntex-io/CHANGES.md` (modified, +1/-1)
```diff
@@ -16,7 +16,7 @@
 
 * A filter or transport that panics during a write terminates its own
   connection. Previously other connections with scheduled writes could stop
-  sending
+  sending. With io-uring and IOCP the panic can still abort the process
 
 ## [4.10.5] - 2026-12-18
 
```

**File**: `ntex-net/CHANGES.md` (modified, +4/-0)
```diff
@@ -21,6 +21,10 @@
 * io-uring: Report the cause when a worker ends because the kernel dropped
   completions. The panic said only "Invalid request descriptor"
 
+* polling: A filter that panics during a write closes only its own connection
+  if the application catches the panic. Previously all connections of the
+  worker were closed and the worker stopped
+
 ## [4.15.2] - 2026-12-17
 
 * io-uring: Batch provided buffer ring tail updates once per reactor tick
```

**File**: `ntex-net/src/polling/stream.rs` (modified, +99/-30)
```diff
@@ -113,6 +113,9 @@ pub(super) struct StreamItem {
     generation: u16,
 }
 
+/// The slab of all streams, `None` while it is in use or after cleanup.
+type Streams = Option<Box<Slab<StreamItem>>>;
+
 pub(crate) struct StreamOps(Rc<StreamOpsInner>);
 
 struct StreamOpsHandler {
@@ -125,7 +128,7 @@ struct StreamOpsInner {
     /// `DELETE_ON_EOF`, tests enable it on every poller
     delete_on_eof: Cell<bool>,
     delayed_feed: Queue<IdType>,
-    streams: Cell<Option<Box<Slab<StreamItem>>>>,
+    streams: Cell<Streams>,
     /// Generation of the next registered stream
     generation: Cell<u16>,
 }
@@ -386,6 +389,16 @@ impl Handler for StreamOpsHandler {
     }
 }
 
+/// Puts the slab back when dropped, unwinding included. A filter that panics
+/// would otherwise close all streams.
+struct PutBack<'a>(&'a Cell<Streams>, Streams);
+
+impl Drop for PutBack<'_> {
+    fn drop(&mut self) {
+        self.0.set(self.1.take());
+    }
+}
+
 impl StreamOpsInner {
     fn with<F, R>(&self, f: F) -> R
     where
@@ -401,20 +414,18 @@ impl StreamOpsInner {
     where
         F: FnOnce(&mut Slab<StreamItem>) -> R,
     {
-        let mut streams = self.streams.take()?;
-        let result = f(&mut streams);
-        self.streams.set(Some(streams));
-        Some(result)
+        let mut taken = PutBack(&self.streams, self.streams.take());
+        taken.1.as_deref_mut().map(f)
     }
 
     /// Initiate write operation for the stream
     fn write_stream(&self, id: u32) {
-        if let Some(mut streams) = self.streams.take() {
+        let written = self.try_with(|streams| {
             if let Some(item) = streams.get_mut(id as usize) {
                 self.write_item(id, item);
             }
-            self.streams.set(Some(streams));
-        } else {
+        });
+        if written.is_none() {
             // Write is initiated while `StreamOps` is handling an event
             // (e.g. a filter generated data during read processing).
             // Delay the write until the streams slab is released,
@@ -541,21 +552,20 @@ impl StreamOpsInner {
     }
 
     fn check_delayed_feed(&self) {
-        if !self.delayed_feed.is_empty()
-            && let Some(mut streams) = self.streams.take()
-        {
-            while let Some(id) = self.delayed_feed.pop() {
-                match id {
-                    IdType::Stream(id) => self.drop_stream(id, &mut streams),
-                    IdType::Weak(id) => StreamOpsInner::drop_weak_stream(id, &mut streams),
-                    IdType::Write(id) => {
-                        if let Some(item) = streams.get_mut(id as usize) {
-                            self.write_item(id, item);
+        if !self.delayed_feed.is_empty() {
+            self.try_with(|streams| {
+                while let Some(id) = self.delayed_feed.pop() {
+                    match id {
+                        IdType::Stream(id) => self.drop_stream(id, streams),
+                        IdType::Weak(id) => StreamOpsInner::drop_weak_stream(id, streams),
+                        IdType::Write(id) => {
+                            if let Some(item) = streams.get_mut(id as usize) {
+                                self.write_item(id, item);
+                            }
                         }
                     }
                 }
-            }
-            self.streams.set(Some(streams));
+            });
         }
     }
 
@@ -669,10 +679,10 @@ impl StreamCtl {
 
 impl Drop for StreamCtl {
     fn drop(&mut self) {
-        if let Some(mut streams) = self.inner.streams.take() {
-            self.inner.drop_stream(self.id, &mut streams);
-            self.inner.streams.set(Some(streams));
-        } else {
+        let dropped = self
+            .inner
+            .try_with(|streams| self.inner.drop_stream(self.id, streams));
+        if dropped.is_none() {
             self.inner.delayed_feed.push(IdType::Stream(self.id));
         }
     }
@@ -698,10 +708,10 @@ impl WeakStreamCtl {
 
 impl Drop for WeakStreamCtl {
     fn drop(&mut self) {
-        if let Some(mut streams) = self.inner.streams.take() {
-            StreamOpsInner::drop_weak_stream(self.id, &mut streams);
-            self.inner.streams.set(Some(streams));
-        } else {
+        let dropped = self
+            .inner
+            .try_with(|streams| StreamOpsInner::drop_weak_stream(self.id, streams));
+        if dropped.is_none() {
             self.inner.delayed_feed.push(IdType::Weak(self.id));
         }
     }
@@ -904,10 +914,11 @@ fn write_pages(fd: os::fd::RawFd, _tag: &str, wrt: &mut BytePages) -> io::Result
 
 #[cfg(test)]
 mod tests {
-    use std::mem;
     use std::os::{fd::FromRawFd, unix::net::UnixStream};
+    use std::panic::{AssertUnwindSafe, catch_unwind};
+    use std::{io::Read, mem, time::Duration};
 
-    use ntex_io::{Handle, Io, IoStream};
+    use ntex_io::{FilterBuf, FilterLayer, Handle, Io, IoStream};
     use ntex_service::cfg::SharedCfg;
 
     use super::*;
@@ -964,6 +975,64 
```

---

### Incident Patch 2: `27b35d26` (2026-12-23)
**Commit Message**: Hide credentials in HTTP Debug output and fix small http issues

- Redact `Authorization`, `Proxy-Authorization`, `Cookie` and `Set-Cookie`
  values in the `Debug` output of all request and response types
- Shut down the application service of a connection if its control service
  cannot be created
- Show the stream error in the message of `PayloadError::Http2Payload`
- Add `Response::Locked`, deprecate the misspelled `Response::Locaked`

**File**: `ntex/CHANGES.md` (modified, +10/-0)
```diff
@@ -44,6 +44,16 @@
   unfinished or malformed request, so the client does not lose the response to a
   connection reset, see RFC 9112 section 9.6
 
+* http: Shut down the application service of a connection if its control service
+  cannot be created
+
+* http: Hide `Authorization`, `Proxy-Authorization`, `Cookie` and `Set-Cookie`
+  values in the `Debug` output of requests and responses
+
+* http: Show the stream error in the message of `PayloadError::Http2Payload`
+
+* http: Add `Response::Locked`, deprecate the misspelled `Response::Locaked`
+
 ## [4.13.4] - 2026-12-21
 
 * client: Wait for a free HTTP/2 stream when the server lowers its stream limit
```

**File**: `ntex/src/client/request.rs` (modified, +2/-9)
```diff
@@ -9,6 +9,7 @@ use urly::Url;
 use crate::error::Error;
 use crate::http::error::HttpError;
 use crate::http::header::{self, HeaderMap, HeaderName, HeaderValue};
+use crate::http::helpers::fmt_headers;
 use crate::http::{ConnectionType, Method, Version, body::Body};
 use crate::{Cfg, PipelineBinding, time::Millis, util::Bytes, util::Stream};
 
@@ -573,15 +574,7 @@ impl fmt::Debug for ClientRequest {
             "\nClientRequest {:?} {}:{}",
             self.request.head.version, self.request.head.method, self.request.head.uri
         )?;
-        writeln!(f, "  headers:")?;
-        for (key, val) in &self.request.head.headers {
-            if key == header::AUTHORIZATION {
-                writeln!(f, "    {key:?}: <REDACTED>")?;
-            } else {
-                writeln!(f, "    {key:?}: {val:?}")?;
-            }
-        }
-        Ok(())
+        fmt_headers(f, &self.request.head.headers)
     }
 }
 
```

**File**: `ntex/src/client/response.rs` (modified, +14/-6)
```diff
@@ -11,7 +11,7 @@ use crate::Cfg;
 use crate::error::Error;
 use crate::http::header::{AsName, CONTENT_LENGTH, HeaderValue};
 use crate::http::{HeaderMap, HttpMessage, Payload, ResponseHead, StatusCode, Version};
-use crate::http::{error::PayloadError, helpers::take_trimmed};
+use crate::http::{error::PayloadError, helpers::fmt_headers, helpers::take_trimmed};
 use crate::time::{Deadline, Millis};
 use crate::util::{Bytes, BytesMut, Extensions, Stream};
 
@@ -245,11 +245,7 @@ impl From<ServiceResponse> for ClientResponse {
 impl fmt::Debug for ClientResponse {
     fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
         writeln!(f, "\nClientResponse {:?} {}", self.version(), self.status())?;
-        writeln!(f, "  headers:")?;
-        for (key, val) in self.headers() {
-            writeln!(f, "    {key:?}: {val:?}")?;
-        }
-        Ok(())
+        fmt_headers(f, self.headers())
     }
 }
 
@@ -594,6 +590,18 @@ mod tests {
     use crate::client::{error::ClientPayloadError, test::TestResponse};
     use crate::http::header;
 
+    /// STATEMENT: `ClientResponse` debug output redacts cookies.
+    ///
+    /// HOW:
+    /// - Format a response with a `Set-Cookie` header.
+    /// - Assert the header is printed with its value redacted.
+    #[test]
+    fn test_debug_redacts_cookies() {
+        let res = TestResponse::with_header(header::SET_COOKIE, "sid=secret").build();
+        let dbg = format!("{res:?}");
+        assert!(dbg.contains("\"set-cookie\": <REDACTED>"), "{dbg}");
+    }
+
     /// STATEMENT: Body collection validates length and size limits and returns a compact payload.
     ///
     /// HOW:
```

**File**: `ntex/src/http/error.rs` (modified, +6/-4)
```diff
@@ -191,7 +191,7 @@ pub enum PayloadError {
     #[error("The payload has already been taken.")]
     AlreadyTaken,
     /// Http2 payload error
-    #[error("")]
+    #[error("{0}")]
     Http2Payload(
         #[from]
         #[source]
@@ -420,11 +420,12 @@ mod tests {
         assert!(matches!(DecodeError::from(err), DecodeError::Utf8));
     }
 
-    /// STATEMENT: Cloned payload errors retain their display information across all exercised variants.
+    /// STATEMENT: Every payload error has a display message, and its clone has the same one.
     ///
     /// HOW:
-    /// - Clone incomplete, encoding, size, unknown-length, already-taken, HTTP/2, decode, and I/O failures
-    ///   and compare formatted messages.
+    /// - Format incomplete, encoding, size, unknown-length, already-taken, HTTP/2, decode, and I/O failures
+    ///   and check that no message is empty.
+    /// - Clone each error and compare the messages.
     #[test]
     fn test_payload_error_clone() {
         let errs = [
@@ -439,6 +440,7 @@ mod tests {
             PayloadError::Io(io::Error::other("io")),
         ];
         for err in &errs {
+            assert!(!err.to_string().is_empty(), "{err:?}");
             assert_eq!(err.to_string(), err.clone().to_string());
         }
     }
```

**File**: `ntex/src/http/h1/service.rs` (modified, +2/-5)
```diff
@@ -1,6 +1,6 @@
 use crate::error::IntoFailure;
 use crate::http::error::{DispatchError, ResponseError};
-use crate::http::{Request, Response, config::DispatcherConfig};
+use crate::http::{Request, Response, config::DispatcherConfig, service::create_control};
 use crate::io::{Filter, Io, types};
 use crate::service::pipeline::{Pipeline, PipelineFactory};
 use crate::service::{Ctx, IntoServiceFactory, RequestState, Service, ServiceFactory};
@@ -99,10 +99,7 @@ where
         let (st, io) = req.unpack();
 
         let svc = self.sf.create(st.clone()).await?;
-        let ctl = match &self.ctl {
-            Some(ctl) => Some(ctl.create(st).await?),
-            None => None,
-        };
+        let ctl = create_control(self.ctl.as_ref(), st, &svc).await?;
 
         let id = self.config.next_id();
         let (_guard, inflight) = self.config.insert_io(io.get_ref());
```

**File**: `ntex/src/http/h2/service.rs` (modified, +2/-4)
```diff
@@ -10,6 +10,7 @@ use crate::http::error::{DispatchError, H2Error, ResponseError};
 use crate::http::header::{self, HeaderMap, HeaderName, HeaderValue};
 use crate::http::helpers::{TargetPolicy, is_host_bytes, process_request_target};
 use crate::http::message::{CurrentIo, ResponseHead};
+use crate::http::service::create_control;
 use crate::http::{DateService, Method, Request, Response, StatusCode, Version};
 use crate::io::{Filter, Io, IoBoxed, IoRef, types};
 use crate::service::cfg::Configuration;
@@ -108,10 +109,7 @@ where
         let (st, io) = req.unpack();
 
         let svc = self.sf.create(st.clone()).await?;
-        let ctl = match &self.ctl {
-            Some(ctl) => Some(ctl.create(st).await?),
-            None => None,
-        };
+        let ctl = create_control(self.ctl.as_ref(), st, &svc).await?;
 
         let id = self.config.next_id();
         let (_guard, inflight) = self.config.insert_io(io.get_ref());
```

**File**: `ntex/src/http/helpers.rs` (modified, +54/-0)
```diff
@@ -1,5 +1,28 @@
+use std::fmt;
+
+use super::header::{self, HeaderMap};
 use crate::util::{Bytes, BytesMut};
 
+/// Writes `headers` for the `Debug` output of a message, without credentials.
+pub(crate) fn fmt_headers(f: &mut fmt::Formatter<'_>, headers: &HeaderMap) -> fmt::Result {
+    writeln!(f, "  headers:")?;
+    for (key, val) in headers {
+        if [
+            header::AUTHORIZATION,
+            header::PROXY_AUTHORIZATION,
+            header::COOKIE,
+            header::SET_COOKIE,
+        ]
+        .contains(key)
+        {
+            writeln!(f, "    {key:?}: <REDACTED>")?;
+        } else {
+            writeln!(f, "    {key:?}: {val:?}")?;
+        }
+    }
+    Ok(())
+}
+
 /// Checks target syntax and the method/protocol's target form without rewriting it.
 pub(crate) fn is_valid_target(
     method: &super::Method,
@@ -141,6 +164,37 @@ pub(crate) fn push_cookie(buf: &mut Vec<u8>, name: &str, value: &str) {
 #[cfg(test)]
 mod tests {
     use super::*;
+    use crate::http::{Request, header::HeaderValue};
+
+    /// STATEMENT: Debug output of headers hides the values of credential headers only.
+    ///
+    /// HOW:
+    /// - Format a request with `Authorization`, `Proxy-Authorization`, `Cookie`, `Set-Cookie`
+    ///   and `Host` headers.
+    /// - Check the first four are printed as redacted and the `Host` value is printed.
+    #[test]
+    fn debug_hides_credentials() {
+        let secret = [
+            header::AUTHORIZATION,
+            header::PROXY_AUTHORIZATION,
+            header::COOKIE,
+            header::SET_COOKIE,
+        ];
+        let mut req = Request::new();
+        for name in secret.clone() {
+            req.headers_mut()
+                .insert(name, HeaderValue::from_static("secret"));
+        }
+        req.headers_mut()
+            .insert(header::HOST, HeaderValue::from_static("localhost"));
+
+        let dbg = format!("{req:?}");
+        for name in secret {
+            assert!(dbg.contains(&format!("{name:?}: <REDACTED>")), "{dbg}");
+        }
+        assert!(!dbg.contains("secret"), "{dbg}");
+        assert!(dbg.contains("\"host\": \"localhost\""), "{dbg}");
+    }
 
     /// STATEMENT: Body extraction copies only when retaining the buffer would waste excessive capacity.
     ///
```

**File**: `ntex/src/http/httpcodes.rs` (modified, +7/-1)
```diff
@@ -60,7 +60,13 @@ impl Response {
     STATIC_RESP!(ExpectationFailed, StatusCode::EXPECTATION_FAILED);
     STATIC_RESP!(MisdirectedRequest, StatusCode::MISDIRECTED_REQUEST);
     STATIC_RESP!(UnprocessableEntity, StatusCode::UNPROCESSABLE_ENTITY);
-    STATIC_RESP!(Locaked, StatusCode::LOCKED);
+    STATIC_RESP!(Locked, StatusCode::LOCKED);
+    #[doc(hidden)]
+    #[deprecated(since = "4.13.5", note = "use `Response::Locked`")]
+    #[allow(non_snake_case)]
+    pub fn Locaked() -> ResponseBuilder {
+        Response::Locked()
+    }
     STATIC_RESP!(FailedDependency, StatusCode::FAILED_DEPENDENCY);
     STATIC_RESP!(TooEarly, StatusCode::TOO_EARLY);
     STATIC_RESP!(UpgradeRequired, StatusCode::UPGRADE_REQUIRED);
```

---

### Incident Patch 3: `ae90c024` (2026-12-25)
**Commit Message**: Fix clippy warnings reported by Rust 1.101

Pin futures in tests with pin! instead of Box::pin, and simplify two
expressions in ntex-error and ntex-util. No change in behavior.

**File**: `ntex-error/src/utils.rs` (modified, +1/-1)
```diff
@@ -245,7 +245,7 @@ fn module_root_from_file(mod_sep: &str, file_path: &str) -> (String, path::PathB
     let m = path
         .parent()
         .and_then(|p| p.file_name())
-        .map_or_else(|| Cow::Borrowed("crate"), |p| p.to_string_lossy());
+        .map_or(Cow::Borrowed("crate"), |p| p.to_string_lossy());
 
     (format!("{m}{mod_sep}"), path)
 }
```

**File**: `ntex-service/tests/unit/binding.rs` (modified, +23/-23)
```diff
@@ -739,7 +739,7 @@ fn raw_and_mixed_aggregates_reject_invalidated_sibling_success() {
         };
         let service = crate::and_then::AndThen::new(a.clone(), second);
         service.bind(BindCtx::new(waiters.scope()));
-        let mut ready = Box::pin(ctx.ready(&service));
+        let mut ready = pin!(ctx.ready(&service));
         let counter = Arc::new(Counter::default());
         let waker = Waker::from(counter.clone());
         let mut cx = Context::from_waker(&waker);
@@ -864,11 +864,11 @@ fn waiting_child_calls_observe_cache_success_before_an_unrelated_check_finishes(
         ));
         pair.bind(BindCtx::new(waiters.scope()));
         erased.bind(BindCtx::new(waiters.scope()));
-        let mut owner = Box::pin(owner_ctx.ready(&pair));
+        let mut owner = pin!(owner_ctx.ready(&pair));
         let mut cx = Context::from_waker(Waker::noop());
         assert!(owner.as_mut().poll(&mut cx).is_pending());
         b.0.changed.notify();
-        let mut call = Box::pin(async {
+        let mut call = pin!(async {
             match path {
                 0 => caller_ctx.call(&pair.b, 1).await,
                 1 => pair.b.call(1, caller_ctx.cast()).await,
@@ -967,7 +967,7 @@ fn aggregate_rechecks_completed_children_without_restarting_pending_siblings() {
             pending.0.available.set(false);
             let parent = ReadyBinding::new(compose_probes(a.clone(), b.clone(), use_then));
             parent.bind(BindCtx::new(waiters.scope()));
-            let mut ready = Box::pin(ctx.ready(&parent));
+            let mut ready = pin!(ctx.ready(&parent));
             let mut cx = Context::from_waker(Waker::noop());
             assert!(ready.as_mut().poll(&mut cx).is_pending());
             assert_eq!((completed.0.starts.get(), pending.0.starts.get()), (1, 1));
@@ -1014,7 +1014,7 @@ fn aggregate_success_revalidates_a_child_changed_by_a_later_poll() {
         }));
         let parent = ReadyBinding::new(compose_probes(a.clone(), b.clone(), use_then));
         parent.bind(BindCtx::new(waiters.scope()));
-        let mut ready = Box::pin(ctx.ready(&parent));
+        let mut ready = pin!(ctx.ready(&parent));
         let counter = Arc::new(Counter::default());
         let waker = Waker::from(counter.clone());
         let mut cx = Context::from_waker(&waker);
@@ -1056,7 +1056,7 @@ fn aggregate_cancellation_and_errors_release_each_child_checker() {
         service.bind(BindCtx::new(waiters.scope()));
         service.bind(BindCtx::new(other_waiters.scope()));
         let mut first = Box::pin(ctx.ready(&service));
-        let mut second = Box::pin(other_ctx.ready(&service));
+        let mut second = pin!(other_ctx.ready(&service));
         let counter = Arc::new(Counter::default());
         let waker = Waker::from(counter.clone());
         let mut cx = Context::from_waker(&waker);
@@ -1114,7 +1114,7 @@ fn combinators_recheck_second_child_errors_after_awaiting_the_first_call() {
         };
         let pl = Pipeline::new(State(10), service);
         let (tx, rx) = oneshot::channel();
-        let mut call = Box::pin(pl.call((1, rx)));
+        let mut call = pin!(pl.call((1, rx)));
         let mut cx = Context::from_waker(Waker::noop());
         assert!(call.as_mut().poll(&mut cx).is_pending());
         assert_eq!(b.0.starts.get(), 1);
@@ -1199,7 +1199,7 @@ fn apply_calls_reuse_readiness_until_the_inner_service_notifies() {
     assert_eq!(probe.0.starts.get(), 1);
     assert_eq!(probe.0.calls.get(), 3);
     probe.0.invalidate_call.set(true);
-    let mut next = Box::pin(pl.call(2));
+    let mut next = pin!(pl.call(2));
     let mut cx = Context::from_waker(Waker::noop());
     assert!(next.as_mut().poll(&mut cx).is_pending());
     assert_eq!(probe.0.calls.get(), 4);
@@ -1235,8 +1235,8 @@ fn pipeline_raw_roots_cache_all_call_entry_points_until_notification() {
         "root dispatch must not raw-check again"
     );
 
-    let mut owned = Box::pin(pl.call_static(6));
-    let mut bound_owned = Box::pin(binding.call_static(7));
+    let mut owned = pin!(pl.call_static(6));
+    let mut bound_owned = pin!(binding.call_static(7));
     probe.0.invalidate_call.set(true);
     assert_eq!(run(pl.call(8)), Ok(18));
     let mut cx = Context::from_waker(Waker::noop());
@@ -1312,7 +1312,7 @@ fn service_call_task_wakers_still_support_remote_wakes() {
     let pl = Pipeline::new((), service);
     let counter = Arc::new(Counter::default());
     let waker = Waker::from(counter.clone());
-    let mut call = Box::pin(pl.call(()));
+    let mut call = pin!(pl.call(()));
     assert!(
         call.as_mut()
             .poll(&mut Context::from_waker(&waker))
@@ -1335,7 +1335,7 @@ fn pipeline_callers_cancel_and_restart_one_checker_with_independent_observers()
     let pl = Pipeline::new(State(0), probe.clone());
     let binding = pl.bind();
     let mut first = Box::pin(pl.ready());
-    let mut second = Box::pin(pl.ready());
+    let mut second = pin!(pl.ready());
     let mut ca
```

**File**: `ntex-service/tests/unit/ctx.rs` (modified, +4/-4)
```diff
@@ -537,10 +537,10 @@ async fn test_ready_after_panic() {
 
     // the panicked check must not keep ownership of later checks
     changed.notify();
-    let mut fut = Box::pin(b.ready());
+    let mut fut = std::pin::pin!(b.ready());
     assert_eq!(fut.as_mut().poll(&mut cx), Poll::Ready(Ok(())));
     changed.notify();
-    let mut fut = Box::pin(srv.ready());
+    let mut fut = std::pin::pin!(srv.ready());
     assert_eq!(fut.as_mut().poll(&mut cx), Poll::Ready(Ok(())));
     assert_eq!(b.call("ok").await, Ok("ok"));
 }
@@ -941,14 +941,14 @@ async fn call_check_yields_when_waking_owner_invalidates_it() {
     let mut noop = Context::from_waker(Waker::noop());
 
     let caller = pl.bind();
-    let mut call = Box::pin(caller.call(()));
+    let mut call = std::pin::pin!(caller.call(()));
     assert!(call.as_mut().poll(&mut noop).is_pending());
 
     // The owner's waker invalidates the call's nested check on every wake.
     gate_h.close();
     WAKE_NOTIFIER.with(|n| *n.borrow_mut() = Some(inner_h.0.2.clone()));
     let owner = pl.bind();
-    let mut ready = Box::pin(owner.ready());
+    let mut ready = std::pin::pin!(owner.ready());
     let wakes = Arc::new(NotifyingWaker(AtomicUsize::new(0)));
     let waker = Waker::from(wakes.clone());
     assert!(
```

**File**: `ntex-util/src/services/buffer.rs` (modified, +4/-4)
```diff
@@ -924,7 +924,7 @@ mod tests {
         second.ready().await.unwrap();
         let mut cx = Context::from_waker(std::task::Waker::noop());
 
-        let mut active = Box::pin(first.call(()));
+        let mut active = pin::pin!(first.call(()));
         assert!(active.as_mut().poll(&mut cx).is_pending());
         let mut queued = Box::pin(second.call(()));
         assert!(queued.as_mut().poll(&mut cx).is_pending());
@@ -967,7 +967,7 @@ mod tests {
         assert!(buffer.shared.buf.borrow().is_empty());
         assert_eq!(srv.poll_ready(&mut cx), Poll::Ready(Ok(())));
 
-        let mut queued = Box::pin(srv.call(()));
+        let mut queued = pin::pin!(srv.call(()));
         assert!(queued.as_mut().poll(&mut cx).is_pending());
         panic_once.set(true);
         assert!(catch_unwind(AssertUnwindSafe(|| drop(active))).is_err());
@@ -994,9 +994,9 @@ mod tests {
         );
         let srv = Pipeline::new((), buffer.clone());
         let mut cx = Context::from_waker(std::task::Waker::noop());
-        let mut active = Box::pin(srv.call(()));
+        let mut active = pin::pin!(srv.call(()));
         assert!(active.as_mut().poll(&mut cx).is_pending());
-        let mut queued = Box::pin(srv.call(()));
+        let mut queued = pin::pin!(srv.call(()));
         assert!(queued.as_mut().poll(&mut cx).is_pending());
         srv.on_notify(&ReadyCallback::new(|_| panic!("shutdown notification")));
 
```

**File**: `ntex-util/src/services/mod.rs` (modified, +4/-4)
```diff
@@ -24,7 +24,7 @@ pub use self::extensions::Extensions;
 mod tests {
     use std::sync::{Arc, atomic::AtomicUsize, atomic::Ordering};
     use std::task::{Context, Poll, Wake};
-    use std::{cell::Cell, future::Future, future::poll_fn, rc::Rc};
+    use std::{cell::Cell, future::Future, future::poll_fn, pin::pin, rc::Rc};
     use std::{panic::AssertUnwindSafe, panic::catch_unwind};
 
     use ntex_service::{BindCtx, Ctx, Pipeline, ReadyCallback, ReadyNotifier, Service};
@@ -244,7 +244,7 @@ mod tests {
 
             let mut active = Box::pin(first.call(()));
             assert!(active.as_mut().poll(&mut cx1).is_pending());
-            let mut waiting = Box::pin(second.call(()));
+            let mut waiting = pin!(second.call(()));
             assert!(waiting.as_mut().poll(&mut cx2).is_pending());
             assert_eq!(probe.active.get(), 1);
             assert!(first.poll_ready(&mut cx1).is_pending());
@@ -290,7 +290,7 @@ mod tests {
             assert!(active.as_mut().poll(&mut cx).is_pending());
             assert_eq!(probe.checks.get(), 1);
             assert_eq!(probe.active.get(), 0);
-            let mut waiting = Box::pin(second.call(()));
+            let mut waiting = pin!(second.call(()));
             assert!(waiting.as_mut().poll(&mut cx).is_pending());
             drop(active);
 
@@ -353,7 +353,7 @@ mod tests {
             let mut cx = Context::from_waker(&waker);
             let mut active = Box::pin(first.call(()));
             assert!(active.as_mut().poll(&mut cx).is_pending());
-            let mut waiting = Box::pin(second.call(()));
+            let mut waiting = pin!(second.call(()));
             assert!(waiting.as_mut().poll(&mut cx).is_pending());
             let before = wakes.0.load(Ordering::Relaxed);
 
```

**File**: `ntex-util/src/services/retry.rs` (modified, +3/-7)
```diff
@@ -102,13 +102,9 @@ where
     Req: Clone,
 {
     async fn retry(&mut self, _: &Req, res: &Result<S::Res, S::Error>) -> bool {
-        if res.is_err() {
-            if self.0 == 0 {
-                false
-            } else {
-                self.0 -= 1;
-                true
-            }
+        if res.is_err() && self.0 > 0 {
+            self.0 -= 1;
+            true
         } else {
             false
         }
```

#### Recent Merged Pull Requests:
- **PR #1296** (2026-12-25): io-uring: wait for completions without iowait accounting (@emmettlu)
- **PR #1295** (2026-12-25): Http fixes (@fafhrd91)
- **PR #1294** (2026-12-21): Bump macros version (@fafhrd91)
- **PR #1293** (2026-12-21): Various fixes (@fafhrd91)
- **PR #1292** (2026-12-20): Prepare release (@fafhrd91)
- **PR #1291** (2026-12-19): rt improvements (@fafhrd91)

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

## X. Keep other polling streams open when a filter panics during a write

**RULE**:
When implementing operations in `ntex-io/CHANGES.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ntex-rs/ntex. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `acab845e`: Keep other polling streams open when a filter panics during a write. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `ntex-io/CHANGES.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  sending. With io-uring and IOCP the panic can still abort the process
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  sending
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `acab845e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
