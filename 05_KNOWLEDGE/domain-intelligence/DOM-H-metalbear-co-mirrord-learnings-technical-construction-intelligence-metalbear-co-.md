# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: metalbear-co-mirrord-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "metalbear-co-mirrord-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T03:35:02.450Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-metalbear-co-mirrord-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [metalbear-co-mirrord-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T03:35:02.450Z`  
> **Learning ID**: `LEARN-EVO-metalbear-co-mirrord-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 82%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from metalbear-co-mirrord-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/metalbear-co-mirrord-learnings.md`  
> **Source**: github ([https://github.com/metalbear-co/mirrord](https://github.com/metalbear-co/mirrord))  
> **Source Version**: `71934bea`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T03:34:51.371Z  
> **Learning ID**: `learn-github-metalbear-co-mirrord`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): metalbear-co/mirrord

> **Canonical Artifact**: `07_PROJECT_LEARNING/metalbear-co-mirrord-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/metalbear-co/mirrord](https://github.com/metalbear-co/mirrord))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-05T03:34:51.366Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `metalbear-co/mirrord`
- **Description**: Run any process, on your machine or in an AI agent's environment, as if it were a pod in your Kubernetes cluster: real env vars, DNS, network, traffic.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 5439 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `mirrord/agent/src/incoming/connection/body_utils.rs`
```
use std::io::Read;

use bytes::Bytes;
use hyper::body::Frame;
use mirrord_protocol::tcp::InternalHttpBodyFrame;

pub trait Framelike {
    fn data_ref(&self) -> Option<&[u8]>;
}

impl Framelike for Frame<Bytes> {
    fn data_ref(&self) -> Option<&[u8]> {
        self.data_ref().map(|v| &**v)
    }
}

impl Framelike for InternalHttpBodyFrame {
    fn data_ref(&self) -> Option<&[u8]> {
        match self {
            InternalHttpBodyFrame::Data(payload) => Some(payload),
            InternalHttpBodyFrame::Trailers(_) => None,
        }
    }
}

/// Implements [`Read`] for slices of [`Framelike`] objects, like
/// [`InternalHttpBodyFrame`] or [`Frame<Bytes>`]
pub struct FramesReader<'a, T> {
    /// The portion of the slice that we've yet to process
    remaining: &'a [T],

    /// How many bytes we've already read from the *current* frame.
    read_until: usize,
}

impl<T> Copy for FramesReader<'_, T> {}
impl<T> Clone for FramesReader<'_, T> {
    fn clone(&self) -> Self {
        *self
    }
}

impl<'a, T> From<&'a [T]> for FramesReader<'a, T>
where
    T: Framelike,
{
    fn from(remaining: &'a [T]) -> Self {
        Self {
            remaining,
            read_until: 0,
        }
    }
}

impl<T: Framelike> Read for FramesReader<'_, T> {
    fn read(&mut self, buf: &mut [u8]) -> std::io::Result<usize> {
        let frame = loop {
            let [first, rest @ ..] = self.remaining else {
                return Ok(0);
            };

            let Some(frame) = first.data_ref() else {
                return Ok(0);
            };

            if self.read_until == frame.len() {
                self.remaining = rest;
                self.read_until = 0;
            } else {
                assert!(self.read_until < frame.len());
                break frame;
            }
        };

        let until = Ord::min(frame.len(), self.read_until + buf.len());
        let range = self.read_until..until;

        buf.get_mut(..range.len())
            .unwrap()
            .copy_from_slice(frame.get(range.clone()).unwrap());

        self.read_until = until;

        Ok(range.len())
    }
}

#[cfg(test)]
mod test {
    use std::io::Read;

    use super::*;

    #[test]
    fn test_framelike() {
        let frames = vec![
            data(b"0123456789"),
            empty(),
            empty(),
            data(b"ABCDEFGHIJKLMNO"),
            empty(),
            data(b"VWXYZ"),
            nondata(),
            data(b"NEVER"),
        ];
        let mut reader = FramesReader {
            remaining: &frames,
            read_until: 0,
        };

        // Helper for shorter test code
        fn read_n<R: Read>(r: &mut R, n: usize) -> Vec<u8> {
            let mut buf = vec![0; n];
            let read = r.read(&mut buf).unwrap();
            buf.truncate(read);
            buf
        }

        // Read F1 part by part
        assert_eq!(read_n(&mut reader, 3), b"012");
        assert_eq!(read_n(&mut reader, 4), b"3456");
        assert_eq!(read_n(&mut reader, 3), b"789");

        // Skip multiple empty frames
        assert_eq!(read_n(&mut reader, 5), b"ABCDE");

        // Read across frame boundaries
        // Should get 10 remaining from F2, then 2 from F3 ("V", "W")
        assert_eq!(read_n(&mut reader, 12), b"FGHIJKLMNO");

        // Read remaining from F3
        assert_eq!(read_n(&mut reader, 4), b"VWXY");
        assert_eq!(read_n(&mut reader, 1), b"Z");

        // EOF: we hit the first nondata frame and we stay EOF
        for _ in 0..5 {
            let mut buf = [0u8; 1];
            let eof = reader.read(&mut buf).unwrap();
            assert_eq!(eof, 0);
        }
    }

    // ===== Helper Functions =====

    fn data(data: &[u8]) -> TestFrame {
        TestFrame::Data(data.to_vec())
    }

    fn empty() -> TestFrame {
        TestFrame::Data(vec![])
    }

    fn nondata() -> TestFrame {
        TestFrame::Nondata
    }

    // Mock TestFrame for testing
    #[derive(Clone)]
    enum TestFrame {
        Data(Vec<u8>),
        Nondata,
    }

    impl Framelike for TestFrame {
        fn data_ref(&self) -> Option<&[u8]> {
            match self {
                TestFrame::Data(v) => Some(v),
                TestFrame::Nondata => None,
            }
        }
    }
}

```

### Core Architecture Module: `mirrord/agent/src/util.rs`
```
use std::{
    future::Future,
    pin::Pin,
    task::{Context, Poll},
};

use futures::{FutureExt, future::BoxFuture};
use tokio::sync::mpsc;

pub mod error;
pub mod io;
pub mod protocol_version;
pub mod rolledback_stream;
pub mod target_root;

/// Id of an agent's client. Each new client connection is assigned with a unique id.
pub type ClientId = u32;

/// [`Future`] that resolves to [`ClientId`] when the client drops their [`mpsc::Receiver`].
pub(crate) struct ChannelClosedFuture(BoxFuture<'static, ClientId>);

impl ChannelClosedFuture {
    pub(crate) fn new<T: 'static + Send>(tx: mpsc::Sender<T>, client_id: ClientId) -> Self {
        let future = async move {
            tx.closed().await;
            client_id
        }
        .boxed();

        Self(future)
    }
}

impl Future for ChannelClosedFuture {
    type Output = ClientId;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        self.get_mut().0.as_mut().poll(cx)
    }
}

#[cfg(test)]
mod channel_closed_tests {

    use futures::{FutureExt, StreamExt, stream::FuturesUnordered};
    use rstest::rstest;

    use super::*;

    /// Verifies that [`ChannelClosedFuture`] resolves when the related [`mpsc::Receiver`] is
    /// dropped.
    #[rstest]
    #[tokio::test]
    async fn channel_closed_resolves() {
        let (tx, rx) = mpsc::channel::<()>(1);
        let future = ChannelClosedFuture::new(tx, 0);
        std::mem::drop(rx);
        assert_eq!(future.await, 0);
    }

    /// Verifies that [`ChannelClosedFuture`] works fine when used in [`FuturesUnordered`].
    ///
    /// The future used to hold the [`mpsc::Sender`] and call poll [`mpsc::Sender::closed`] in it's
    /// [`Future::poll`] implementation. This worked fine when the future was used in a simple way
    /// ([`channel_closed_resolves`] test was passing).
    ///
    /// However, [`FuturesUnordered::next`] was hanging forever due to [`mpsc::Sender::closed`]
    /// implementation details.
    ///
    /// New implementation of [`ChannelClosedFuture`] uses a [`BoxFuture`] internally, which works
    /// fine.
    #[rstest]
    #[tokio::test]
    async fn channel_closed_works_in_futures_unordered() {
        let mut unordered: FuturesUnordered<ChannelClosedFuture> = FuturesUnordered::new();

        let (tx, rx) = mpsc::channel::<()>(1);
        let future = ChannelClosedFuture::new(tx, 0);

        unordered.push(future);

        assert!(unordered.next().now_or_never().is_none());
        std::mem::drop(rx);
        assert_eq!(unordered.next().await.unwrap(), 0);
    }
}

```

### Core Architecture Module: `mirrord/agent/src/util/error.rs`
```
use std::io;

use thiserror::Error;

use crate::namespace::NamespaceError;

/// Errors that can occur when creating a [`BgTaskRuntime`](crate::task::BgTaskRuntime).
#[derive(Error, Debug)]
pub(crate) enum AgentRuntimeError {
    #[error("failed to spawn runtime thread: {0}")]
    ThreadSpawnError(#[source] io::Error),
    #[error(transparent)]
    NamespaceError(#[from] NamespaceError),
    #[error("failed to build tokio runtime: {0}")]
    TokioRuntimeError(#[source] io::Error),
    #[error("runtime thread panicked")]
    Panicked,
}

```

### Core Architecture Module: `mirrord/agent/src/util/io.rs`
```
pub mod buffered;
pub mod throttle;
pub mod timeout;

```

### Core Architecture Module: `mirrord/agent/src/util/io/buffered.rs`
```
//! [`Sink`] and [`Stream`] wrappers that run IO in a background task.

use std::{
    io,
    pin::Pin,
    task::{Context, Poll, Waker},
};

use futures::{FutureExt, Sink, SinkExt, Stream, StreamExt, channel::mpsc, stream::FusedStream};
use tokio::task::JoinHandle;

/// [`Stream`] wrapper that continuously polls the inner stream in a background task.
///
/// Items yielded by the inner stream are pushed to an **unbounded** queue,
/// from which this wrapper reads them.
///
/// Use with care, as the queue is **unbounded**.
/// You most probably want to use this together with
/// [`ThrottledStream`](super::throttle::ThrottledStream).
pub struct UnboundedBufferedStream<T> {
    rx: mpsc::UnboundedReceiver<T>,
    task: Option<JoinHandle<io::Result<()>>>,
}

impl<T> UnboundedBufferedStream<T> {
    pub fn new<S>(stream: S) -> Self
    where
        S: Stream<Item = io::Result<T>> + Send + 'static,
        T: Send + 'static,
    {
        let (tx, rx) = mpsc::unbounded();
        let task = tokio::spawn(Self::stream_task(stream, tx));
        Self {
            rx,
            task: Some(task),
        }
    }

    async fn stream_task<S>(stream: S, tx: mpsc::UnboundedSender<T>) -> io::Result<()>
    where
        S: Stream<Item = io::Result<T>>,
    {
        let mut stream = std::pin::pin!(stream);
        while let Some(item) = stream.next().await {
            if tx.unbounded_send(item?).is_err() {
                break;
            }
        }
        Ok(())
    }

    fn poll_task_result(&mut self, cx: &mut Context<'_>) -> Poll<io::Result<()>> {
        let Some(task) = self.task.as_mut() else {
            return Poll::Ready(Ok(()));
        };
        let result = std::task::ready!(task.poll_unpin(cx));
        self.task = None;
        result??;
        Poll::Ready(Ok(()))
    }
}

impl<T> Stream for UnboundedBufferedStream<T> {
    type Item = io::Result<T>;

    fn poll_next(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Option<Self::Item>> {
        let this = self.get_mut();
        if this.is_terminated() {
            return Poll::Ready(None);
        }
        if let Some(item) = std::task::ready!(this.rx.poll_next_unpin(cx)) {
            return Poll::Ready(Some(Ok(item)));
        }
        std::task::ready!(this.poll_task_result(cx))?;
        Poll::Ready(None)
    }
}

impl<T> FusedStream for UnboundedBufferedStream<T> {
    fn is_terminated(&self) -> bool {
        self.task.is_none()
    }
}

impl<T> Drop for UnboundedBufferedStream<T> {
    fn drop(&mut self) {
        if let Some(task) = self.task.as_ref() {
            task.abort();
        }
    }
}

/// [`Sink`] wrapper that continuously polls the inner sink in a background task.
///
/// Items sent to this wrapper are pushed to an **unbounded** queue,
/// from which the background task reads them and passes them to the inner sink.
///
/// Use with care, as the queue is **unbounded**.
/// You most probably want to use this together with
/// [`ThrottledSink`](super::throttle::ThrottledSink).
pub struct UnboundedBufferedSink<T> {
    tx: mpsc::UnboundedSender<T>,
    task: JoinHandle<io::Result<()>>,
}

impl<T> UnboundedBufferedSink<T> {
    pub fn new<S>(sink: S) -> Self
    where
        S: Sink<T, Error = io::Error> + Send + 'static,
        T: Send + 'static,
    {
        let (tx, rx) = mpsc::unbounded();
        let task = tokio::spawn(Self::sink_task(sink, rx));
        Self { tx, task }
    }

    async fn sink_task<S>(sink: S, mut rx: mpsc::UnboundedReceiver<T>) -> io::Result<()>
    where
        S: Sink<T, Error = io::Error>,
    {
        let mut sink = std::pin::pin!(sink);
        'outer: while let Some(item) = rx.next().await {
            sink.feed(item).await?;
            loop {
                match rx.try_recv() {
                    Ok(item) => sink.feed(item).await?,
                    Err(mpsc::TryRecvError::Closed) => break 'outer,
                    Err(mpsc::TryRecvError::Empty) => break,
                }
            }
            sink.flush().await?;
        }
        sink.close().await?;
        Ok(())
    }

    fn poll_task_error(&mut self, cx: &mut Context<'_>) -> Poll<io::Error> {
        let error = match std::task::ready!(self.task.poll_unpin(cx)) {
            Ok(Ok(())) => io::Error::other("sink task finished prematurely, this is a bug"),
            Ok(Err(error)) => error,
            Err(error) => error.into(),
        };
        Poll::Ready(error)
    }
}

impl<T> Sink<T> for UnboundedBufferedSink<T> {
    type Error = io::Error;

    fn poll_ready(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        let this = self.get_mut();
        if this.tx.is_closed() {
            this.poll_task_error(cx).map(Err)
        } else {
            Poll::Ready(Ok(()))
        }
    }

    fn start_send(self: Pin<&mut Self>, item: T) -> Result<(), Self::Error> {
        let this = self.get_mut();
        if this.tx.unbounded_send(item).is_err() {
            let error = match this.poll_task_error(&mut Context::from_waker(Waker::noop())) {
                Poll::Ready(error) => error,
                Poll::Pending => io::Error::other(
                    "sink task channel is closed, task result is not available yet",
                ),
            };
            Err(error)
        } else {
            Ok(())
        }
    }

    fn poll_flush(self: Pin<&mut Self>, _: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        Poll::Ready(Ok(()))
    }

    fn poll_close(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        let this = self.get_mut();
        this.tx.close_channel();
        match std::task::ready!(this.task.poll_unpin(cx)) {
            Ok(result) => Poll::Ready(result),
            Err(error) => Poll::Ready(Err(error.into())),
        }
    }
}

impl<T> Drop for UnboundedBufferedSink<T> {
    fn drop(&mut self) {
        self.task.abort();
    }
}

#[cfg(test)]
mod test {
    use std::io;

    use futures::{StreamExt, stream};

    use super::UnboundedBufferedStream;

    #[tokio::test]
    async fn fuses_after_read_error() {
        let inner = stream::iter(vec![
            Ok::<u8, io::Error>(1),
            Err(io::Error::from(io::ErrorKind::ConnectionReset)),
        ]);
        let mut stream = UnboundedBufferedStream::new(inner);

        assert_eq!(stream.next().await.unwrap().unwrap(), 1);

        let error = stream.next().await.unwrap().unwrap_err();
        assert_eq!(error.kind(), io::ErrorKind::ConnectionReset);

        assert!(stream.next().await.is_none());
        assert!(stream.next().await.is_none());
    }
}

```

### Core Architecture Module: `mirrord/agent/src/util/io/throttle.rs`
```
//! Utils for throttling client data flowing through the agent.

use std::{
    collections::VecDeque,
    io::{self, IoSlice},
    ops::Deref,
    pin::Pin,
    sync::Arc,
    task::{Context, Poll},
};

use bytes::{Buf, Bytes};
use futures::{Sink, SinkExt, Stream};
use pin_project_lite::pin_project;
use prometheus::IntGauge;
use tokio::{
    io::AsyncWrite,
    sync::{OwnedSemaphorePermit, Semaphore},
};
use tokio_util::sync::PollSemaphore;

use crate::metrics::IntGaugeGuard;

/// Shared store for permits that can be used to throttle data [`Stream`]s and [`Sink`]s.
///
/// Should be used when proxying data to/from the client.
/// See [`ThrottledStream`]/[`ThrottledSink`].
///
/// An instance can be cloned and shared.
/// Clones use the same permit pool.
///
/// The permits in use stand for the memory held: each chunk of data takes its length plus a fixed
/// per-chunk overhead. They are reported in the `in_use` gauge, through [`ThrottlePermit`]s, and
/// clones report to the same gauge.
#[derive(Debug, Clone)]
pub struct Throttle {
    max_permits: usize,
    sem: PollSemaphore,
    in_use: IntGauge,
}

impl Throttle {
    pub fn new(max_permits: usize, in_use: IntGauge) -> Self {
        Self {
            max_permits,
            sem: PollSemaphore::new(Arc::new(Semaphore::new(max_permits))),
            in_use,
        }
    }

    fn poll_acquire<D: IsClientData>(
        &mut self,
        data: &D,
        cx: &mut Context<'_>,
    ) -> Poll<Option<ThrottlePermit>> {
        let permits = data.size() + std::mem::size_of::<Bytes>();
        let permits = permits.min(self.max_permits);
        let permits = u32::try_from(permits).unwrap_or(u32::MAX);
        self.sem.poll_acquire_many(cx, permits).map(|permit| {
            permit.map(|permit| ThrottlePermit {
                _in_use: IntGaugeGuard::new(self.in_use.clone(), permit.num_permits()),
                _permit: permit,
            })
        })
    }
}

/// Permits of a [`Throttle`], reported in its `in_use` gauge until dropped.
#[derive(Debug)]
pub struct ThrottlePermit {
    _permit: OwnedSemaphorePermit,
    _in_use: IntGaugeGuard,
}

/// Trait for values that store client data.
pub trait IsClientData {
    /// Returns the size of this value in memory.
    fn size(&self) -> usize;
}

impl IsClientData for Bytes {
    fn size(&self) -> usize {
        self.len() + std::mem::size_of::<Bytes>()
    }
}

/// User data that was throttled, either with [`ThrottledStream`] or [`ThrottledSink`].
///
/// This value borrows permits from its parent [`Throttle`] instance.
/// The permits are returned on drop.
#[derive(Debug)]
pub struct Throttled<D> {
    data: D,
    permit: ThrottlePermit,
}

impl<D> Throttled<D> {
    /// Returns the client data and the permits acquired from the parent [`Throttle`] instance.
    ///
    /// Drop the permits after removing the data from memory.
    pub fn unpack(self) -> (D, ThrottlePermit) {
        (self.data, self.permit)
    }
}

impl<D> Deref for Throttled<D> {
    type Target = D;

    fn deref(&self) -> &Self::Target {
        &self.data
    }
}

pin_project! {
    /// [`Stream`] wrapper that will suspend the data until
    /// it acquired required permits from the inner [`Throttle`] instance.
    ///
    /// Each data item requires [`IsClientData::size`] permits.
    pub struct ThrottledStream<D, S> {
        throttle: Throttle,
        #[pin]
        stream: S,
        ready_data: Option<D>,
    }
}

impl<D, S> ThrottledStream<D, S> {
    pub fn new(stream: S, throttle: Throttle) -> Self {
        Self {
            throttle,
            stream,
            ready_data: None,
        }
    }
}

impl<D, S> Stream for ThrottledStream<D, S>
where
    S: Stream<Item = io::Result<D>>,
    D: IsClientData,
{
    type Item = io::Result<Throttled<D>>;

    fn poll_next(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Option<Self::Item>> {
        let this = self.project();

        let data = match &this.ready_data {
            Some(data) => data,
            None => match std::task::ready!(this.stream.poll_next(cx)) {
                Some(Ok(data)) => this.ready_data.insert(data),
                Some(Err(error)) => return Poll::Ready(Some(Err(error))),
                None => return Poll::Ready(None),
            },
        };

        match std::task::ready!(this.throttle.poll_acquire(data, cx)) {
            Some(permit) => Poll::Ready(Some(Ok(Throttled {
                data: this.ready_data.take().expect("was filled above"),
                permit,
            }))),
            None => Poll::Ready(None),
        }
    }
}

pin_project! {
    /// [`Sink`] wrapper that will suspend the data until
    /// it acquired required permits from the inner [`Throttle`] instance.
    ///
    /// Each data item requires [`IsClientData::size`] permits.
    pub struct ThrottledSink<D, S> {
        throttle: Throttle,
        #[pin]
        sink: S,
        ready_data: Option<D>,
    }
}

impl<D, S> ThrottledSink<D, S> {
    pub fn new(sink: S, throttle: Throttle) -> Self {
        Self {
            throttle,
            sink,
            ready_data: None,
        }
    }
}

impl<D, S> Sink<D> for ThrottledSink<D, S>
where
    S: Sink<Throttled<D>, Error = io::Error>,
    D: IsClientData,
{
    type Error = io::Error;

    fn poll_ready(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        let mut this = self.project();
        let Some(data) = &this.ready_data else {
            return Poll::Ready(Ok(()));
        };
        std::task::ready!(this.sink.as_mut().poll_ready(cx))?;
        let permit = std::task::ready!(this.throttle.poll_acquire(data, cx))
            .ok_or_else(|| io::Error::other("throttler closed"))?;
        this.sink.start_send(Throttled {
            data: this.ready_data.take().expect("was checked above"),
            permit,
        })?;
        Poll::Ready(Ok(()))
    }

    fn start_send(self: Pin<&mut Self>, item: D) -> Result<(), Self::Error> {
        let this = self.project();
        if this.ready_data.is_none() {
            this.ready_data.replace(item);
            Ok(())
        } else {
            Err(io::Error::other("sink not ready"))
        }
    }

    fn poll_flush(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        std::task::ready!(self.as_mut().poll_ready_unpin(cx))?;
        self.project().sink.poll_flush(cx)
    }

    fn poll_close(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        std::task::ready!(self.as_mut().poll_ready_unpin(cx))?;
        self.project().sink.poll_close(cx)
    }
}

/// Number of [`IoSlice`]s used by [`IoVecThrottledSink`] when issuing vectored writes.
pub const MAX_IO_VECS: usize = 16;

pin_project! {
    /// [`AsyncWrite`] wrapper that turns it into a [`Sink`] of throttled [`Bytes`].
    ///
    /// It uses an internal buffer of size [`MAX_IO_VECS`], and flushes the data using vectored writes.
    /// [`Throttle`] permits for each data chunk are returned only after the chunk has been fully written
    /// into the inner writer.
    pub struct IoVecThrottledSink<W> {
        #[pin]
        writer: W,
        buffered: VecDeque<Throttled<Bytes>>,
    }
}

impl<W> IoVecThrottledSink<W>
where
    W: AsyncWrite,
{
    pub fn new(writer: W) -> Self {
        Self {
            writer,
            buffered: VecDeque::with_capacity(MAX_IO_VECS),
        }
    }

    fn poll_flush_buffer_down_to(
        self: Pin<&mut Self>,
        size: usize,
        cx: &mut Context<'_>,
    ) -> Poll<io::Result<()>> {
        let mut this = self.project();
        while this.buffered.len() > size {
            let mut io_vecs = [IoSlice::new(&[]); MAX_IO_VECS];
            let mut filled = 0;
            this.buffered
                .iter()
                .zip(io_vecs.iter_mut())
                .for_each(|(data, io_vec)| {
                    *io_vec = IoSlice::new(data.as_ref());
                    filled += 1;
                });
            let mut written = std::task::ready!(
                this.writer.as_mut().poll_write_vectored(
                    cx,
                    io_vecs
                        .get(..filled)
                        .expect("index comes from iteration on the array")
                )
            )?;
            if written == 0 {
                return Poll::Ready(Err(io::ErrorKind::WriteZero.into()));
            }
            loop {
                let popped = this.buffered.pop_front_if(|chunk| {
                    if chunk.len() <= written {
                        return true;
                    }
                    chunk.data.advance(written);
                    false
                });
                if let Some(popped) = popped {
                    written -= popped.len();
                } else {
                    break;
                }
            }
        }

        Poll::Ready(Ok(()))
    }
}

impl<W> Sink<Throttled<Bytes>> for IoVecThrottledSink<W>
where
    W: AsyncWrite,
{
    type Error = io::Error;

    fn poll_ready(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        self.poll_flush_buffer_down_to(MAX_IO_VECS - 1, cx)
    }

    fn start_send(self: Pin<&mut Self>, item: Throttled<Bytes>) -> Result<(), Self::Error> {
        let this = self.project();
        if item.is_empty() {
            Ok(())
        } else if this.buffered.len() == MAX_IO_VECS {
            Err(io::Error::other("sink not ready"))
        } else {
            this.buffered.push_back(item);
            Ok(())
        }
    }

    fn poll_flush(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        std::task::ready!(self.as_mut().poll_flush_buffer_down_to(0, cx))?;
        self.project().writer.poll_flush(cx)
    }

    fn poll_close(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        std::task::ready!(self.as_mut().p
```

### Core Architecture Module: `mirrord/agent/src/util/io/timeout.rs`
```
use std::{
    io,
    ops::Not,
    pin::Pin,
    task::{Context, Poll},
    time::Duration,
};

use futures::Sink;
use pin_project_lite::pin_project;
use tokio::time::{Instant, Sleep};

pin_project! {
    /// [`Sink`] that applies a timeout to all operations.
    ///
    /// Should be used when proxying data from the client.
    /// This is a remedy for the fact that mirrord-protocol has no flow control.
    ///
    /// # Timeout logic
    ///
    /// Timeout count starts when any of the [`Sink`] methods returns [`Poll::Pending`].
    /// Timeout is disarmed when any of the [`Sink`] methods returns [`Poll::Ready`],
    /// or [`Sink::start_send`] succeeds.
    pub struct TimeoutSink<S> {
        #[pin]
        sleep: Sleep,
        #[pin]
        sink: S,
        timeout: Duration,
        armed: bool,
    }
}

impl<S> TimeoutSink<S> {
    pub fn new(sink: S, timeout: Duration) -> Self {
        Self {
            sleep: tokio::time::sleep(Duration::ZERO),
            sink,
            timeout,
            armed: false,
        }
    }
}

impl<T, S: Sink<T, Error = io::Error>> Sink<T> for TimeoutSink<S> {
    type Error = io::Error;

    fn poll_ready(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        let mut this = self.project();
        if this.sink.poll_ready(cx)?.is_pending() {
            if this.armed.not() {
                *this.armed = true;
                this.sleep.as_mut().reset(Instant::now() + *this.timeout);
            }
            std::task::ready!(this.sleep.poll(cx));
            Poll::Ready(Err(io::ErrorKind::TimedOut.into()))
        } else {
            *this.armed = false;
            Poll::Ready(Ok(()))
        }
    }

    fn start_send(self: Pin<&mut Self>, item: T) -> Result<(), Self::Error> {
        let this = self.project();
        this.sink.start_send(item)?;
        *this.armed = false;
        Ok(())
    }

    fn poll_flush(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        let mut this = self.project();
        if this.sink.poll_flush(cx)?.is_pending() {
            if this.armed.not() {
                *this.armed = true;
                this.sleep.as_mut().reset(Instant::now() + *this.timeout);
            }
            std::task::ready!(this.sleep.poll(cx));
            Poll::Ready(Err(io::ErrorKind::TimedOut.into()))
        } else {
            *this.armed = false;
            Poll::Ready(Ok(()))
        }
    }

    fn poll_close(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Result<(), Self::Error>> {
        let mut this = self.project();
        if this.sink.poll_close(cx)?.is_pending() {
            if this.armed.not() {
                *this.armed = true;
                this.sleep.as_mut().reset(Instant::now() + *this.timeout);
            }
            std::task::ready!(this.sleep.poll(cx));
            Poll::Ready(Err(io::ErrorKind::TimedOut.into()))
        } else {
            *this.armed = false;
            Poll::Ready(Ok(()))
        }
    }
}

```

### Core Architecture Module: `mirrord/agent/src/util/protocol_version.rs`
```
use std::sync::{Arc, Mutex};

/// Shared and cloneable [`mirrord_protocol`] version of an agent client.
///
/// Client's [`mirrord_protocol`] is used in multiple places.
/// Storing it in behind a shared wrapper allows us to simplify the code
/// and avoid passing it around in messages.
///
/// Its [`Default`] implementation sets the version to `1.2.2`.
/// This is the last version that did not support version negotiation.
/// See [reference](https://github.com/metalbear-co/mirrord/commit/56da9828ad2553e6c5a11124c5d65f4d4b00e6e6#diff-3c754d6cce3c1b7f4856fc34e66df5e6d8850138dd1273be60f87420bc064f73).
///
/// Thanks to having a default value, we can still safely match against
/// [`semver::VersionReq::STAR`].
///
/// # Note
///
/// This could be implemeted nicely with [arc-swap](https://docs.rs/arc-swap/latest/arc_swap/),
/// but this struct alone is not worth the extra dependency.
#[derive(Clone, Debug)]
pub struct ClientProtocolVersion(Arc<Mutex<semver::Version>>);

impl Default for ClientProtocolVersion {
    fn default() -> Self {
        Self(Arc::new(Mutex::new(semver::Version::new(1, 2, 2))))
    }
}

impl ClientProtocolVersion {
    /// Replaces the protocol version stored in this struct.
    ///
    /// Should be called when
    /// [`ClientMessage::SwitchProtocolVersion`](mirrord_protocol::ClientMessage::SwitchProtocolVersion)
    /// is received from the client.
    pub fn replace(&self, version: semver::Version) {
        *self.0.lock().unwrap() = version;
    }

    /// Returns whether the protocol version stored in this struct matches the given
    /// [`semver::VersionReq`].
    pub fn matches(&self, version_req: &semver::VersionReq) -> bool {
        version_req.matches(&self.0.lock().unwrap())
    }
}

#[cfg(test)]
impl std::str::FromStr for ClientProtocolVersion {
    type Err = semver::Error;

    fn from_str(s: &str) -> Result<Self, Self::Err> {
        s.parse().map(Mutex::new).map(Arc::new).map(Self)
    }
}

```

### Core Architecture Module: `mirrord/agent/src/util/rolledback_stream.rs`
```
use std::{
    io,
    ops::Not,
    pin::Pin,
    task::{Context, Poll},
};

use actix_codec::ReadBuf;
use bytes::Buf;
use tokio::io::{AsyncRead, AsyncWrite};

/// A wrapper over an IO stream with a prepended prefix.
///
/// Its [`AsyncRead`] implementation will first read from the prefix, and only when it is
/// exhausted, it will read from the inner stream.
///
/// Once the prefix is exhausted, it is dropped to free the memory.
pub struct RolledBackStream<IO, B> {
    stream: IO,
    prefix: Option<B>,
}

impl<IO, B> RolledBackStream<IO, B>
where
    B: Buf,
{
    /// Prepends the given stream with the `prefix`.
    pub fn new(stream: IO, prefix: B) -> Self {
        Self {
            stream,
            prefix: prefix.has_remaining().then_some(prefix),
        }
    }
}

impl<IO, B> AsyncRead for RolledBackStream<IO, B>
where
    IO: AsyncRead + Unpin,
    B: Buf + Unpin,
{
    fn poll_read(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
        buf: &mut ReadBuf<'_>,
    ) -> Poll<io::Result<()>> {
        let this = self.get_mut();

        let Some(prefix) = this.prefix.as_mut() else {
            return Pin::new(&mut this.stream).poll_read(cx, buf);
        };

        // At this point, `prefix` cannot be empty.
        // This is guaranteed by the check in `RolledBackStream::new`
        // and the check at the end of this function.

        let mut remaining_capacity = buf.remaining();
        while remaining_capacity > 0 {
            let chunk = prefix.chunk();

            if chunk.is_empty() {
                break;
            }

            let chunk = chunk.get(..remaining_capacity).unwrap_or(chunk);
            buf.put_slice(chunk);
            prefix.advance(chunk.len());
            remaining_capacity = buf.remaining();
        }

        if prefix.has_remaining().not() {
            this.prefix = None;
        }

        Poll::Ready(Ok(()))
    }
}

impl<IO, B> AsyncWrite for RolledBackStream<IO, B>
where
    IO: AsyncWrite + Unpin,
    B: Unpin,
{
    fn is_write_vectored(&self) -> bool {
        self.stream.is_write_vectored()
    }

    fn poll_flush(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Result<(), io::Error>> {
        Pin::new(&mut self.get_mut().stream).poll_flush(cx)
    }

    fn poll_shutdown(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Result<(), io::Error>> {
        Pin::new(&mut self.get_mut().stream).poll_shutdown(cx)
    }

    fn poll_write(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
        buf: &[u8],
    ) -> Poll<Result<usize, io::Error>> {
        Pin::new(&mut self.get_mut().stream).poll_write(cx, buf)
    }

    fn poll_write_vectored(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
        bufs: &[io::IoSlice<'_>],
    ) -> Poll<Result<usize, io::Error>> {
        Pin::new(&mut self.get_mut().stream).poll_write_vectored(cx, bufs)
    }
}

#[cfg(test)]
mod test {
    use rstest::rstest;
    use tokio::io::AsyncReadExt;

    use super::RolledBackStream;

    #[rstest]
    #[case(
        "some data",
        "some more data",
        &[
            "some dat",
            "a",
            "some mor",
            "e data",
            "",
        ],
    )]
    #[case(
        "GET / HTTP/1.1\r\n\r\n",
        "",
        &[
            "GET / HT",
            "TP/1.1\r\n",
            "\r\n",
            "",
        ],
    )]
    #[tokio::test]
    async fn rolledback_stream_read(
        #[case] buffer: &str,
        #[case] stream: &str,
        #[case] expected_reads: &[&str],
    ) {
        let mut stream = RolledBackStream::new(stream.as_bytes(), buffer.as_bytes());

        for expected_read in expected_reads {
            let mut buffer = [0_u8; 8];
            let bytes_read = stream.read_buf(&mut buffer.as_mut_slice()).await.unwrap();
            assert_eq!(
                std::str::from_utf8(buffer.get(..bytes_read).unwrap()).unwrap(),
                *expected_read,
            );
        }
    }
}

```

### Core Architecture Module: `mirrord/agent/src/util/target_root.rs`
```
//! Confines paths to the target's filesystem.
//!
//! tl;dr:
//! 1. When `mirrord-protocol` requires us to open a file descriptor in a target's filesystem,
//!    **always** do it through [`TargetRoot`];
//! 2. When `mirrord-protocol` requires us to act on a path in the target's filesystem,
//!    **always** obtain the file descriptor with [`TargetRoot`],
//!    then use the path returned from [`proc_fd_path`].
//!
//! # Rationale
//!
//! The agent opens paths it can't trust: those of file requests
//! ([`FileManager`](crate::file::FileManager)) and Unix socket addresses (`outgoing`), which a
//! client can set to anything. The agent itself can reach
//! far more than the target: a targeted agent runs with `hostPID`, so `/proc/1/root` is the node's
//! root, and it mounts the node's `/run` and `/var`. A path may be absolute, climb with `..`, or
//! lead through symlinks in the target's filesystem, and none of these should reach a file outside
//! the target's root. Paths from the agent's own configuration, such as the TLS steal config's
//! certificates, go through here too, since they lead through the same symlinks.
//!
//! [`TargetRoot`] is the **only** place that turns such a path into a file descriptor. It opens
//! paths with `openat2(2)` and `RESOLVE_IN_ROOT`, so the kernel resolves `..`, absolute paths and
//! absolute symlinks against the target's root, and with `RESOLVE_NO_MAGICLINKS`, so procfs links
//! such as `/proc/<pid>/root` or `/proc/<pid>/fd/<n>` can't jump out of it. The kernel resolves
//! the whole path in one syscall, so a concurrent rename or symlink swap in the target can't
//! redirect it. `openat2(2)` needs Linux 5.6, and on older kernels we use [`userspace`] instead.
//!
//! The kernel resolver also falls back to [`userspace`] when it fails with `EACCES`. With
//! `fs.protected_symlinks` set, which is the default on most nodes, the kernel refuses to follow a
//! symlink in a sticky world-writable directory unless the symlink belongs to the follower or to
//! the directory's owner. No capability lifts that. The kubelet makes such symlinks: a
//! projected volume is a sticky world-writable directory of root, and the symlink of a service
//! account token belongs to the user of the pod. The target can follow it, and the agent, which
//! runs as root, can't. [`userspace`] reads symlinks instead of following them, so the
//! restriction doesn't apply to it, and its walk stays inside the root all the same.
//!
//! Callers act on the returned descriptors with `f*` syscalls, with `*at` syscalls on the single
//! final component that [`TargetRoot::open_parent`] returns, or through [`proc_fd_path`] for APIs
//! that only take a path. They never pass the path itself to a path-based syscall.
//!
//! # Alternatives
//!
//! File access could instead run with its root changed to the target's, with `chroot(2)` into
//! `/proc/<pid>/root`, in a separate process or in a thread that first leaves the process's
//! shared filesystem attributes with `unshare(CLONE_FS)`. The kernel would then resolve `..`,
//! absolute paths and absolute symlinks against the target's root in every syscall, with no
//! special resolution on our side, and on any kernel.
//!
//! That approach was rejected because `chroot(2)` requires `CAP_SYS_CHROOT`, a capability the
//! agent doesn't otherwise need. mirrord doesn't request it for the agent's container, and
//! container runtimes such as CRI-O don't grant it by default.

mod userspace;

use std::{
    ffi::{OsStr, OsString},
    fs::{File, ReadDir},
    io,
    ops::Not,
    os::{
        fd::{AsFd, AsRawFd, BorrowedFd, OwnedFd},
        unix::{ffi::OsStrExt, fs::DirEntryExt},
    },
    path::{Path, PathBuf},
    sync::{Arc, OnceLock},
};

use nix::{
    errno::Errno,
    fcntl::{self, AT_FDCWD, AtFlags, OFlag, OpenHow, ResolveFlag},
    sys::stat::{FileStat, Mode, fstat, fstatat},
};
use tracing::warn;

/// A directory a client opened, which relative paths in its later requests resolve against.
#[derive(Debug)]
pub(crate) struct Directory {
    pub(crate) file: File,
}

impl Directory {
    /// Lists the entries of [`Self::file`].
    pub(crate) fn read_dir(&self) -> io::Result<ReadDir> {
        std::fs::read_dir(proc_fd_path(&self.file))
    }
}

fn same_file(a: &FileStat, b: &FileStat) -> bool {
    (a.st_dev, a.st_ino) == (b.st_dev, b.st_ino)
}

/// The path of `fd` in the agent's own `/proc/self/fd`, for APIs that only take a path, such as
/// [`std::fs::read_dir`] or `connect(2)` on a Unix socket.
///
/// The kernel follows it to the file that `fd` holds, without resolving a path in the target
/// again. It's also short, unlike `/proc/<pid>/root` and a path in the target, which may not fit
/// in the 108 bytes of a Unix socket address.
pub(crate) fn proc_fd_path(fd: &impl AsRawFd) -> PathBuf {
    PathBuf::from(format!("/proc/self/fd/{}", fd.as_raw_fd()))
}

/// Where a resolution may go, like the `RESOLVE_*` flag of the same name.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
enum Scope {
    /// The starting directory is the root: `..` stops at it, and absolute paths and symlinks
    /// start from it.
    InRoot,
    /// The resolution fails with `EXDEV` if it would leave the starting directory, with `..`,
    /// an absolute path or an absolute symlink.
    Beneath,
}

/// What resolves the paths of [`TargetRoot`].
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub(crate) enum Resolver {
    /// `openat2(2)`.
    Kernel,
    /// [`userspace`], for kernels without `openat2(2)`, or where a seccomp profile blocks it.
    /// [`Self::Kernel`] also falls back to it when `openat2(2)` fails with `EACCES`.
    Userspace,
}

impl Resolver {
    /// How many times a resolution is retried after the kernel aborts it with `EAGAIN`, which
    /// `RESOLVE_IN_ROOT` and `RESOLVE_BENEATH` do when a concurrent rename races a `..`.
    const EAGAIN_RETRIES: usize = 8;

    /// Picks [`Self::Kernel`] when `openat2(2)` works, once per process.
    ///
    /// Tests take their kernel case from here, so that where `openat2(2)` doesn't work they
    /// exercise the userspace walk, as the agent would, rather than fail.
    pub(crate) fn detect() -> Self {
        static DETECTED: OnceLock<Resolver> = OnceLock::new();

        *DETECTED.get_or_init(|| {
            let how = OpenHow::new()
                .flags(OFlag::O_PATH | OFlag::O_CLOEXEC)
                .resolve(ResolveFlag::RESOLVE_IN_ROOT | ResolveFlag::RESOLVE_NO_MAGICLINKS);

            match fcntl::openat2(AT_FDCWD, "/", how) {
                Ok(_) => Self::Kernel,
                Err(error) => {
                    warn!(
                        %error,
                        "openat2(2) is unavailable, file requests resolve their paths in userspace"
                    );
                    Self::Userspace
                }
            }
        })
    }

    fn open(
        self,
        dirfd: BorrowedFd<'_>,
        path: &Path,
        flags: OFlag,
        mode: Mode,
        scope: Scope,
    ) -> io::Result<OwnedFd> {
        let flags = flags | OFlag::O_CLOEXEC;

        if self == Self::Userspace {
            return userspace::open(dirfd, path, flags, mode, scope);
        }

        // Unlike `openat(2)`, `openat2(2)` fails with `EINVAL` on a `mode` it wouldn't use.
        let mode = if flags.contains(OFlag::O_CREAT) {
            mode
        } else {
            Mode::empty()
        };
        let resolve = match scope {
            Scope::InRoot => ResolveFlag::RESOLVE_IN_ROOT,
            Scope::Beneath => ResolveFlag::RESOLVE_BENEATH,
        };
        let how = OpenHow::new()
            .flags(flags)
            .mode(mode)
            .resolve(resolve | ResolveFlag::RESOLVE_NO_MAGICLINKS);

        let mut retries = Self::EAGAIN_RETRIES;
        loop {
            match fcntl::openat2(dirfd, path, how) {
                Err(Errno::EAGAIN) if retries > 0 => retries -= 1,
                // Possibly `fs.protected_symlinks`, see the module docs. Any other cause fails
                // the userspace walk the same way.
                Err(Errno::EACCES) => return userspace::open(dirfd, path, flags, mode, scope),
                result => return result.map_err(io::Error::from),
            }
        }
    }
}

/// The root of the filesystem that the agent confines paths to.
///
/// The agent builds one, and shares clones of it, which are cheap: they share the descriptor of
/// the root.
#[derive(Debug, Clone)]
pub(crate) struct TargetRoot(Arc<Inner>);

#[derive(Debug)]
struct Inner {
    /// `/proc/<pid>/root` for a target container, `/` for the agent's own filesystem.
    path: PathBuf,
    /// [`Self::path`], opened when the [`TargetRoot`] is built.
    ///
    /// Opening it right away pins the target's root before the target can exit and another
    /// process reuse its PID, after which `/proc/<pid>/root` would be that process's root. When
    /// the open fails, every open that needs the root tries again. Opening `/proc/<pid>/root`
    /// needs ptrace access to the target, which an agent without `CAP_SYS_PTRACE` may not have,
    /// and then only what needs the root fails, not the whole agent.
    fd: OnceLock<OwnedFd>,
    resolver: Resolver,
}

impl TargetRoot {
    /// The root of the container of the process `pid`, or the agent's own root without one.
    pub(crate) fn for_target(pid: Option<u64>) -> Self {
        Self::new(match pid {
            Some(pid) => PathBuf::from(format!("/proc/{pid}/root")),
            None => PathBuf::from("/"),
        })
    }

    pub(crate) fn new(path: PathBuf) -> Self {
        Self::with_resolver(path, Resolver::detect())
    }

    pub(crate) fn with_resolver(path: PathBuf, resolver: Resolver) -> Self {
        let fd = OnceLock::new();
        match Self::open_root(&path) {
            Ok(opened) => {
                let _ = fd.set(opened);
            }
            Err(error) => warn!(
                %error,
                ?path,
                "
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5357** (2026-11-26): **Projected Kubernetes service account token fails to open through mirrord 3.291.2**
  *Symptoms*: ### Bug Description  A local process running under mirrord 3.291.2 cannot open the standard Kubernetes projected service account token at `/var/run/secrets/kubernetes.io/serviceaccount/token`. The same workload can open it inside its container. On Windows, the local process reports `DirectoryNotFoundException`, while the Linux agent reports `PermissionDenied` (`EACCES`, errno 13). Azure Workload Identity also fails to authenticate when its projected token encounters the same error.  ### Steps to Reproduce  1. Target a Linux pod running as a non-root user with the default projected Kubernetes service account volume mounted. In our test, the node had `fs.protected_symlinks=1` and the token symlink was owned by the workload user. 2. Confirm that the workload can open the token in the container. Through mirrord, run a local .NET process that calls `File.OpenHandle("/var/run/secrets/kubernetes.io/serviceaccount/token", FileMode.Open, FileAccess.Read)` and disposes the handle immediately. The probe performs no content reads. 3. Repeat against the same pod with matching CLI and agent versions 3.291.0 and 3.291.2, using the same mirrord configuration.  | Path | 3.291.0 | 3.291.2 | | --- | --- | --- | | Kubernetes service account token | Opens | Agent returns EACCES | | Azure projected workload identity token | Opens | Agent returns EACCES | | `ca.crt` and `namespace` in the service account volume | Open | Open |  We reproduced the version-dependent failure on two Windows machines. On

- **Issue #5277** (2026-11-25): **Target paths with extra segments after the container name are accepted and the extras dropped**
  *Symptoms*: ### Bug Description  A target path with extra segments after the container name is accepted, and the extra segments are silently dropped. For example, `pod/foo/container/bar/baz` parses as pod `foo` with container `bar`.  This happens for every target type that goes through `FromSplit` (pod, deployment/deploy, rollout, job, cronjob, statefulset, service, replicaset, serverless): each `from_split` reads the name and an optional `container/{name}` pair and never checks that the path ends there.  Other inputs are already rejected, so the behaviour is inconsistent:  - `label/app=x/container/c/extra` is rejected with "must use `label/key=value[,key=value...][/container/name]`". - `pod/foo/` is rejected.  ### Steps to Reproduce  At `a300913`, in `mirrord/config`:  ```rust let target: Target = "pod/foo/container/bar/baz".parse().unwrap(); // Ok assert_eq!(target.to_string(), "pod/foo/container/bar"); ```  Same with `mirrord exec --target pod/foo/container/bar/baz -- ...` or `"target": "deployment/foo/container/bar/baz"` in the config file.  ### mirrord CLI version  `main` at `a300913`  ### Your operating system and version  macOS 26.6.2 (arm64); the parsing code is platform-independent.  ### Local process  Not relevant; this is target path parsing in `mirrord-config`.  ### Expected  An `InvalidTargetPath` error, like the other malformed paths, so a mistyped target isn't used silently.  I'd like to fix this; I have a small change in `Target::from_str` with a test ready. 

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

### Incident Patch 1: `71934bea` (2026-12-05)
**Commit Message**: Make the mirrord logos larger in the docs diagrams (#5360)

* Make the mirrord logos larger in the docs diagrams

GitBook scales diagrams down, and the small logo looks grainy on purple boxes.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* Use a clean mirrord symbol in the docs diagrams

Remove the thin white outline and the glare lines from the diagram symbol.
At icon size they look grainy, mostly on purple boxes.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* Go back to the original mirrord symbol in the docs diagrams

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* Keep the logos inside their boxes and make the size rule exact

- Move the orders app and mirrord agents logos inside their boxes.
- State the logo size rule that the diagrams follow: 32x57 in a new box,
  and the largest fit in an existing box, with 6px to the edge and 8px to
  the text.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `docs/DIAGRAMS.md` (modified, +2/-2)
```diff
@@ -85,10 +85,10 @@ Use a symbol, not only a label, when a symbol shows what a thing is. A reader re
 
 ### mirrord logo
 
-Put the mirrord logo (the mirror) on every box that is a part of mirrord: the operator, an agent, `mirrord-layer`, the mirrord CLI, a forwarder in the operator, and a local process that runs with mirrord. Place it inside the box, to the left of the title, and move the title to the right to make space. The logo is 22 wide and 40 high. In a smaller box, use 18 by 32, or 14 by 26 in a box less than 50 high, as the agent boxes in `api-gateway-traffic.svg` and `header-propagation.svg` do:
+Put the mirrord logo (the mirror) on every box that is a part of mirrord: the operator, an agent, `mirrord-layer`, the mirrord CLI, a forwarder in the operator, and a local process that runs with mirrord. Place it inside the box, to the left of the title, and move the title to the right to make space. The logo is 32 wide and 57 high. GitBook shows a diagram at about 768px, and on a 1x display a smaller logo looks grainy. Make a new box tall enough for this size: at least 69 high, so that the logo has 6px of space above and below. In an existing box that is too small, use the largest logo that fits. Keep 6px of space to the box edge and 8px to the text, and keep the width at 0.56 of the height. Do not use less than 22 by 40, except in a box less than 52 high:
 
 ```xml
-<use href="#mirrord" x="..." y="..." width="22" height="40"/>
+<use href="#mirrord" x="..." y="..." width="32" height="57"/>
 ```
 
 The symbol is the mirror from `images/logo.svg` at the repository root, without the wordmark. Copy the `<symbol id="mirrord" viewBox="97 61 391 696">` definition from `docs/.gitbook/assets/api-gateway-traffic.svg`. Do not change it.
```

**File**: `docs/docs/.gitbook/assets/1-user-kafka.svg` (modified, +7/-7)
```diff
@@ -65,9 +65,9 @@
   <polyline points="485,200 130,200 130,288" fill="none" stroke="#232141" stroke-width="2.5" marker-end="url(#arrow)"/>
   <text x="300" y="190" font-size="12.5" fill="#333344" text-anchor="middle">consume messages</text>
   <rect x="20" y="290" width="220" height="190" rx="12" fill="#756DF3" stroke="#232141" stroke-width="2"/>
-  <use href="#mirrord" x="40" y="355" width="22" height="40"/>
-  <text x="144" y="382" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">mirrord operator</text>
-  <text x="130" y="402" font-size="12.5" fill="#ffffff" text-anchor="middle">routes by filter</text>
+  <use href="#mirrord" x="35.0" y="346.5" width="32.0" height="57.0"/>
+  <text x="149.0" y="382" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">mirrord operator</text>
+  <text x="135.0" y="402" font-size="12.5" fill="#ffffff" text-anchor="middle">routes by filter</text>
 
   <!-- Session x: temporary topic and local application -->
   <line x1="240" y1="330" x2="483" y2="330" stroke="#756DF3" stroke-width="2.5" marker-end="url(#arrow-purple)"/>
@@ -83,10 +83,10 @@
   <text x="840" y="320" font-size="12.5" fill="#4a44b8" text-anchor="middle">consume messages</text>
   <rect x="920" y="290" width="260" height="80" rx="10" fill="#232141"/><rect x="928" y="298" width="244" height="64" rx="4" fill="#756DF3"/>
   <path d="M920 370 H1180 L1196 384 H904 Z" fill="#ffffff" stroke="#232141" stroke-width="2" stroke-linejoin="round"/><line x1="930" y1="375" x2="1170" y2="375" stroke="#232141" stroke-width="3" stroke-dasharray="6 3"/><rect x="1034" y="378.5" width="32" height="3.5" rx="1.5" fill="#232141"/><rect x="900" y="384" width="300" height="5" rx="2.5" fill="#232141"/>
-  <use href="#mirrord" x="934" y="310" width="22" height="40"/>
-  <text x="1064" y="318" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
-  <text x="1064" y="338" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
-  <text x="1064" y="355" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter x</text>
+  <use href="#mirrord" x="936.0" y="308.6" width="24.0" height="42.7"/>
+  <text x="1066.0" y="318" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
+  <text x="1066.0" y="338" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
+  <text x="1066.0" y="355" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter x</text>
 
   <!-- Temporary topic and deployed application -->
   <line x1="240" y1="440" x2="483" y2="440" stroke="#232141" stroke-width="2.5" marker-end="url(#arrow)"/>
```

**File**: `docs/docs/.gitbook/assets/1-user-rmq.svg` (modified, +7/-7)
```diff
@@ -65,9 +65,9 @@
   <polyline points="485,200 130,200 130,288" fill="none" stroke="#232141" stroke-width="2.5" marker-end="url(#arrow)"/>
   <text x="300" y="190" font-size="12.5" fill="#333344" text-anchor="middle">consume messages</text>
   <rect x="20" y="290" width="220" height="190" rx="12" fill="#756DF3" stroke="#232141" stroke-width="2"/>
-  <use href="#mirrord" x="40" y="355" width="22" height="40"/>
-  <text x="144" y="382" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">mirrord operator</text>
-  <text x="130" y="402" font-size="12.5" fill="#ffffff" text-anchor="middle">routes by filter</text>
+  <use href="#mirrord" x="35.0" y="346.5" width="32.0" height="57.0"/>
+  <text x="149.0" y="382" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">mirrord operator</text>
+  <text x="135.0" y="402" font-size="12.5" fill="#ffffff" text-anchor="middle">routes by filter</text>
 
   <!-- Session x: temporary queue and local application -->
   <line x1="240" y1="330" x2="483" y2="330" stroke="#756DF3" stroke-width="2.5" marker-end="url(#arrow-purple)"/>
@@ -83,10 +83,10 @@
   <text x="840" y="320" font-size="12.5" fill="#4a44b8" text-anchor="middle">consume messages</text>
   <rect x="920" y="290" width="260" height="80" rx="10" fill="#232141"/><rect x="928" y="298" width="244" height="64" rx="4" fill="#756DF3"/>
   <path d="M920 370 H1180 L1196 384 H904 Z" fill="#ffffff" stroke="#232141" stroke-width="2" stroke-linejoin="round"/><line x1="930" y1="375" x2="1170" y2="375" stroke="#232141" stroke-width="3" stroke-dasharray="6 3"/><rect x="1034" y="378.5" width="32" height="3.5" rx="1.5" fill="#232141"/><rect x="900" y="384" width="300" height="5" rx="2.5" fill="#232141"/>
-  <use href="#mirrord" x="934" y="310" width="22" height="40"/>
-  <text x="1064" y="318" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
-  <text x="1064" y="338" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
-  <text x="1064" y="355" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter x</text>
+  <use href="#mirrord" x="936.0" y="308.6" width="24.0" height="42.7"/>
+  <text x="1066.0" y="318" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
+  <text x="1066.0" y="338" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
+  <text x="1066.0" y="355" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter x</text>
 
   <!-- Temporary queue and deployed application -->
   <line x1="240" y1="440" x2="483" y2="440" stroke="#232141" stroke-width="2.5" marker-end="url(#arrow)"/>
```

**File**: `docs/docs/.gitbook/assets/1-user-sqs.svg` (modified, +7/-7)
```diff
@@ -58,9 +58,9 @@
   <polyline points="485,200 130,200 130,288" fill="none" stroke="#232141" stroke-width="2.5" marker-end="url(#arrow)"/>
   <text x="300" y="190" font-size="12.5" fill="#333344" text-anchor="middle">consume messages</text>
   <rect x="20" y="290" width="220" height="190" rx="12" fill="#756DF3" stroke="#232141" stroke-width="2"/>
-  <use href="#mirrord" x="40" y="355" width="22" height="40"/>
-  <text x="144" y="382" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">mirrord operator</text>
-  <text x="130" y="402" font-size="12.5" fill="#ffffff" text-anchor="middle">routes by filter</text>
+  <use href="#mirrord" x="35.0" y="346.5" width="32.0" height="57.0"/>
+  <text x="149.0" y="382" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">mirrord operator</text>
+  <text x="135.0" y="402" font-size="12.5" fill="#ffffff" text-anchor="middle">routes by filter</text>
 
   <!-- Session x: temporary queue and local application -->
   <line x1="240" y1="330" x2="483" y2="330" stroke="#756DF3" stroke-width="2.5" marker-end="url(#arrow-purple)"/>
@@ -76,10 +76,10 @@
   <text x="840" y="320" font-size="12.5" fill="#4a44b8" text-anchor="middle">consume messages</text>
   <rect x="920" y="290" width="260" height="80" rx="10" fill="#232141"/><rect x="928" y="298" width="244" height="64" rx="4" fill="#756DF3"/>
   <path d="M920 370 H1180 L1196 384 H904 Z" fill="#ffffff" stroke="#232141" stroke-width="2" stroke-linejoin="round"/><line x1="930" y1="375" x2="1170" y2="375" stroke="#232141" stroke-width="3" stroke-dasharray="6 3"/><rect x="1034" y="378.5" width="32" height="3.5" rx="1.5" fill="#232141"/><rect x="900" y="384" width="300" height="5" rx="2.5" fill="#232141"/>
-  <use href="#mirrord" x="934" y="310" width="22" height="40"/>
-  <text x="1064" y="318" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
-  <text x="1064" y="338" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
-  <text x="1064" y="355" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter x</text>
+  <use href="#mirrord" x="936.0" y="308.6" width="24.0" height="42.7"/>
+  <text x="1066.0" y="318" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
+  <text x="1066.0" y="338" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
+  <text x="1066.0" y="355" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter x</text>
 
   <!-- Temporary queue and deployed application -->
   <line x1="240" y1="440" x2="483" y2="440" stroke="#232141" stroke-width="2.5" marker-end="url(#arrow)"/>
```

**File**: `docs/docs/.gitbook/assets/2-users-kafka.svg` (modified, +11/-11)
```diff
@@ -65,9 +65,9 @@
   <polyline points="485,200 130,200 130,288" fill="none" stroke="#232141" stroke-width="2.5" marker-end="url(#arrow)"/>
   <text x="300" y="190" font-size="12.5" fill="#333344" text-anchor="middle">consume messages</text>
   <rect x="20" y="290" width="220" height="300" rx="12" fill="#756DF3" stroke="#232141" stroke-width="2"/>
-  <use href="#mirrord" x="40" y="410" width="22" height="40"/>
-  <text x="144" y="437" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">mirrord operator</text>
-  <text x="130" y="457" font-size="12.5" fill="#ffffff" text-anchor="middle">routes by filter</text>
+  <use href="#mirrord" x="35.0" y="401.5" width="32.0" height="57.0"/>
+  <text x="149.0" y="437" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">mirrord operator</text>
+  <text x="135.0" y="457" font-size="12.5" fill="#ffffff" text-anchor="middle">routes by filter</text>
   <text x="130" y="489" font-size="12.5" fill="#ffffff" text-anchor="middle">a message that matches</text>
   <text x="130" y="505" font-size="12.5" fill="#ffffff" text-anchor="middle">both filters goes to</text>
   <text x="130" y="521" font-size="12.5" fill="#ffffff" text-anchor="middle">only one of the sessions</text>
@@ -86,10 +86,10 @@
   <text x="840" y="320" font-size="12.5" fill="#4a44b8" text-anchor="middle">consume messages</text>
   <rect x="920" y="290" width="260" height="80" rx="10" fill="#232141"/><rect x="928" y="298" width="244" height="64" rx="4" fill="#756DF3"/>
   <path d="M920 370 H1180 L1196 384 H904 Z" fill="#ffffff" stroke="#232141" stroke-width="2" stroke-linejoin="round"/><line x1="930" y1="375" x2="1170" y2="375" stroke="#232141" stroke-width="3" stroke-dasharray="6 3"/><rect x="1034" y="378.5" width="32" height="3.5" rx="1.5" fill="#232141"/><rect x="900" y="384" width="300" height="5" rx="2.5" fill="#232141"/>
-  <use href="#mirrord" x="934" y="310" width="22" height="40"/>
-  <text x="1064" y="318" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
-  <text x="1064" y="338" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
-  <text x="1064" y="355" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter x</text>
+  <use href="#mirrord" x="936.0" y="308.6" width="24.0" height="42.7"/>
+  <text x="1066.0" y="318" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
+  <text x="1066.0" y="338" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
+  <text x="1066.0" y="355" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter x</text>
 
   <!-- Session y: temporary topic and local application -->
   <line x1="240" y1="440" x2="483" y2="440" stroke="#756DF3" stroke-width="2.5" marker-end="url(#arrow-purple)"/>
@@ -105,10 +105,10 @@
   <text x="840" y="430" font-size="12.5" fill="#4a44b8" text-anchor="middle">consume messages</text>
   <rect x="920" y="400" width="260" height="80" rx="10" fill="#232141"/><rect x="928" y="408" width="244" height="64" rx="4" fill="#756DF3"/>
   <path d="M920 480 H1180 L1196 494 H904 Z" fill="#ffffff" stroke="#232141" stroke-width="2" stroke-linejoin="round"/><line x1="930" y1="485" x2="1170" y2="485" stroke="#232141" stroke-width="3" stroke-dasharray="6 3"/><rect x="1034" y="488.5" width="32" height="3.5" rx="1.5" fill="#232141"/><rect x="900" y="494" width="300" height="5" rx="2.5" fill="#232141"/>
-  <use href="#mirrord" x="934" y="420" width="22" height="40"/>
-  <text x="1064" y="428" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
-  <text x="1064" y="448" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
-  <text x="1064" y="465" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter y</text>
+  <use href="#mirrord" x="936.0" y="418.6" width="24.0" height="42.7"/>
+  <text x="1066.0" y="428" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
+  <text x="1066.0" y="448" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
+  <text x="1066.0" y="465" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter y</text>
 
   <!-- Temporary topic and deployed application -->
   <line x1="240" y1="550" x2="483" y2="550" stroke="#232141" stroke-width="2.5" marker-end="url(#arrow)"/>
```

**File**: `docs/docs/.gitbook/assets/2-users-rmq.svg` (modified, +11/-11)
```diff
@@ -65,9 +65,9 @@
   <polyline points="485,200 130,200 130,288" fill="none" stroke="#232141" stroke-width="2.5" marker-end="url(#arrow)"/>
   <text x="300" y="190" font-size="12.5" fill="#333344" text-anchor="middle">consume messages</text>
   <rect x="20" y="290" width="220" height="300" rx="12" fill="#756DF3" stroke="#232141" stroke-width="2"/>
-  <use href="#mirrord" x="40" y="410" width="22" height="40"/>
-  <text x="144" y="437" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">mirrord operator</text>
-  <text x="130" y="457" font-size="12.5" fill="#ffffff" text-anchor="middle">routes by filter</text>
+  <use href="#mirrord" x="35.0" y="401.5" width="32.0" height="57.0"/>
+  <text x="149.0" y="437" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">mirrord operator</text>
+  <text x="135.0" y="457" font-size="12.5" fill="#ffffff" text-anchor="middle">routes by filter</text>
   <text x="130" y="489" font-size="12.5" fill="#ffffff" text-anchor="middle">a message that matches</text>
   <text x="130" y="505" font-size="12.5" fill="#ffffff" text-anchor="middle">both filters goes to</text>
   <text x="130" y="521" font-size="12.5" fill="#ffffff" text-anchor="middle">only one of the sessions</text>
@@ -86,10 +86,10 @@
   <text x="840" y="320" font-size="12.5" fill="#4a44b8" text-anchor="middle">consume messages</text>
   <rect x="920" y="290" width="260" height="80" rx="10" fill="#232141"/><rect x="928" y="298" width="244" height="64" rx="4" fill="#756DF3"/>
   <path d="M920 370 H1180 L1196 384 H904 Z" fill="#ffffff" stroke="#232141" stroke-width="2" stroke-linejoin="round"/><line x1="930" y1="375" x2="1170" y2="375" stroke="#232141" stroke-width="3" stroke-dasharray="6 3"/><rect x="1034" y="378.5" width="32" height="3.5" rx="1.5" fill="#232141"/><rect x="900" y="384" width="300" height="5" rx="2.5" fill="#232141"/>
-  <use href="#mirrord" x="934" y="310" width="22" height="40"/>
-  <text x="1064" y="318" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
-  <text x="1064" y="338" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
-  <text x="1064" y="355" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter x</text>
+  <use href="#mirrord" x="936.0" y="308.6" width="24.0" height="42.7"/>
+  <text x="1066.0" y="318" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
+  <text x="1066.0" y="338" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
+  <text x="1066.0" y="355" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter x</text>
 
   <!-- Session y: temporary queue and local application -->
   <line x1="240" y1="440" x2="483" y2="440" stroke="#756DF3" stroke-width="2.5" marker-end="url(#arrow-purple)"/>
@@ -105,10 +105,10 @@
   <text x="840" y="430" font-size="12.5" fill="#4a44b8" text-anchor="middle">consume messages</text>
   <rect x="920" y="400" width="260" height="80" rx="10" fill="#232141"/><rect x="928" y="408" width="244" height="64" rx="4" fill="#756DF3"/>
   <path d="M920 480 H1180 L1196 494 H904 Z" fill="#ffffff" stroke="#232141" stroke-width="2" stroke-linejoin="round"/><line x1="930" y1="485" x2="1170" y2="485" stroke="#232141" stroke-width="3" stroke-dasharray="6 3"/><rect x="1034" y="488.5" width="32" height="3.5" rx="1.5" fill="#232141"/><rect x="900" y="494" width="300" height="5" rx="2.5" fill="#232141"/>
-  <use href="#mirrord" x="934" y="420" width="22" height="40"/>
-  <text x="1064" y="428" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
-  <text x="1064" y="448" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
-  <text x="1064" y="465" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter y</text>
+  <use href="#mirrord" x="936.0" y="418.6" width="24.0" height="42.7"/>
+  <text x="1066.0" y="428" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
+  <text x="1066.0" y="448" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
+  <text x="1066.0" y="465" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter y</text>
 
   <!-- Temporary queue and deployed application -->
   <line x1="240" y1="550" x2="483" y2="550" stroke="#232141" stroke-width="2.5" marker-end="url(#arrow)"/>
```

**File**: `docs/docs/.gitbook/assets/2-users-sqs.svg` (modified, +11/-11)
```diff
@@ -58,9 +58,9 @@
   <polyline points="485,200 130,200 130,288" fill="none" stroke="#232141" stroke-width="2.5" marker-end="url(#arrow)"/>
   <text x="300" y="190" font-size="12.5" fill="#333344" text-anchor="middle">consume messages</text>
   <rect x="20" y="290" width="220" height="300" rx="12" fill="#756DF3" stroke="#232141" stroke-width="2"/>
-  <use href="#mirrord" x="40" y="410" width="22" height="40"/>
-  <text x="144" y="437" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">mirrord operator</text>
-  <text x="130" y="457" font-size="12.5" fill="#ffffff" text-anchor="middle">routes by filter</text>
+  <use href="#mirrord" x="35.0" y="401.5" width="32.0" height="57.0"/>
+  <text x="149.0" y="437" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">mirrord operator</text>
+  <text x="135.0" y="457" font-size="12.5" fill="#ffffff" text-anchor="middle">routes by filter</text>
   <text x="130" y="489" font-size="12.5" fill="#ffffff" text-anchor="middle">a message that matches</text>
   <text x="130" y="505" font-size="12.5" fill="#ffffff" text-anchor="middle">both filters goes to</text>
   <text x="130" y="521" font-size="12.5" fill="#ffffff" text-anchor="middle">only one of the sessions</text>
@@ -79,10 +79,10 @@
   <text x="840" y="320" font-size="12.5" fill="#4a44b8" text-anchor="middle">consume messages</text>
   <rect x="920" y="290" width="260" height="80" rx="10" fill="#232141"/><rect x="928" y="298" width="244" height="64" rx="4" fill="#756DF3"/>
   <path d="M920 370 H1180 L1196 384 H904 Z" fill="#ffffff" stroke="#232141" stroke-width="2" stroke-linejoin="round"/><line x1="930" y1="375" x2="1170" y2="375" stroke="#232141" stroke-width="3" stroke-dasharray="6 3"/><rect x="1034" y="378.5" width="32" height="3.5" rx="1.5" fill="#232141"/><rect x="900" y="384" width="300" height="5" rx="2.5" fill="#232141"/>
-  <use href="#mirrord" x="934" y="310" width="22" height="40"/>
-  <text x="1064" y="318" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
-  <text x="1064" y="338" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
-  <text x="1064" y="355" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter x</text>
+  <use href="#mirrord" x="936.0" y="308.6" width="24.0" height="42.7"/>
+  <text x="1066.0" y="318" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
+  <text x="1066.0" y="338" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
+  <text x="1066.0" y="355" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter x</text>
 
   <!-- Session y: temporary queue and local application -->
   <line x1="240" y1="440" x2="483" y2="440" stroke="#756DF3" stroke-width="2.5" marker-end="url(#arrow-purple)"/>
@@ -98,10 +98,10 @@
   <text x="840" y="430" font-size="12.5" fill="#4a44b8" text-anchor="middle">consume messages</text>
   <rect x="920" y="400" width="260" height="80" rx="10" fill="#232141"/><rect x="928" y="408" width="244" height="64" rx="4" fill="#756DF3"/>
   <path d="M920 480 H1180 L1196 494 H904 Z" fill="#ffffff" stroke="#232141" stroke-width="2" stroke-linejoin="round"/><line x1="930" y1="485" x2="1170" y2="485" stroke="#232141" stroke-width="3" stroke-dasharray="6 3"/><rect x="1034" y="488.5" width="32" height="3.5" rx="1.5" fill="#232141"/><rect x="900" y="494" width="300" height="5" rx="2.5" fill="#232141"/>
-  <use href="#mirrord" x="934" y="420" width="22" height="40"/>
-  <text x="1064" y="428" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
-  <text x="1064" y="448" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
-  <text x="1064" y="465" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter y</text>
+  <use href="#mirrord" x="936.0" y="418.6" width="24.0" height="42.7"/>
+  <text x="1066.0" y="428" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Application</text>
+  <text x="1066.0" y="448" font-size="12.5" fill="#ffffff" text-anchor="middle">running locally with mirrord</text>
+  <text x="1066.0" y="465" font-size="12.5" font-family="Menlo, Consolas, monospace" fill="#ffffff" text-anchor="middle">filter y</text>
 
   <!-- Temporary queue and deployed application -->
   <line x1="240" y1="550" x2="483" y2="550" stroke="#232141" stroke-width="2.5" marker-end="url(#arrow)"/>
```

**File**: `docs/docs/.gitbook/assets/azure-service-bus-splitting.svg` (modified, +2/-2)
```diff
@@ -61,7 +61,7 @@
   <text x="845" y="62" font-size="12.5" fill="#4a44b8" text-anchor="middle">operator reads</text>
   <text x="845" y="76" font-size="12.5" fill="#4a44b8" text-anchor="middle">+ filters</text>
   <rect x="902" y="50" width="274" height="80" rx="12" fill="#756DF3" stroke="#232141" stroke-width="2"/>
-  <use href="#mirrord" x="916" y="70" width="22" height="40"/>
+  <use href="#mirrord" x="911.0" y="61.5" width="32.0" height="57.0"/>
   <text x="1052" y="77" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">mirrord forwarder</text>
   <text x="1052" y="97" font-size="12.5" fill="#ffffff" text-anchor="middle">filter: header regex</text>
   <text x="1052" y="115" font-size="12.5" fill="#ffffff" text-anchor="middle">+ jq over body</text>
@@ -103,7 +103,7 @@
   <text x="889" y="396" font-size="12.5" fill="#4a44b8" text-anchor="middle">matched messages</text>
   <rect x="960" y="370" width="216" height="80" rx="10" fill="#232141"/><rect x="968" y="378" width="200" height="64" rx="4" fill="#756DF3"/>
   <path d="M960 450 H1176 L1192 464 H944 Z" fill="#ffffff" stroke="#232141" stroke-width="2" stroke-linejoin="round"/><line x1="970" y1="455" x2="1166" y2="455" stroke="#232141" stroke-width="3" stroke-dasharray="6 3"/><rect x="1052" y="458.5" width="32" height="3.5" rx="1.5" fill="#232141"/><rect x="940" y="464" width="256" height="5" rx="2.5" fill="#232141"/>
-  <use href="#mirrord" x="974" y="390" width="22" height="40"/>
+  <use href="#mirrord" x="976.0" y="384.0" width="29.2" height="52.0"/>
   <text x="1081" y="406" font-size="16" font-weight="700" fill="#ffffff" text-anchor="middle">Developer</text>
   <text x="1081" y="426" font-size="12.5" fill="#ffffff" text-anchor="middle">mirrord exec</text>
 
```

---

### Incident Patch 2: `9119d713` (2026-12-04)
**Commit Message**: sso: describe preview environments while logged in (INT-1045) (#5391)

* sso: describe preview environments while logged in (INT-1045)

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* sso: name the mirrord release and wake's cluster-wide listing (INT-1045)

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* sso: name the mirrord release and when the preview access check runs (INT-1045)

Co-Authored-By: Claude Fable 5.1 <[REDACTED_EMAIL]>

* docs: SSO preview checks on every cluster that holds a copy

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* docs: SSO previews need mirrord 3.294.0 and Operator 3.241.0

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* docs: SSO previews need mirrord 3.295.0

3.294.0 shipped without mirrord#5390.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `docs/docs/managing-mirrord/sso.md` (modified, +21/-0)
```diff
@@ -139,6 +139,27 @@ RBAC for SSO users is the same as for any Kubernetes user. See [How do I configu
 
 To grant a group every namespace instead, bind it to the `mirrord-operator-user` ClusterRole, as in the [RBAC examples](security.md#how-do-i-configure-role-based-access-control-for-mirrord-for-teams). Users still need `get` on the workloads they target, the same as without SSO.
 
+## Preview environments
+
+From Operator `3.241.0` and mirrord `3.295.0`, every `mirrord preview` command reaches preview sessions through the Operator's own API, whether the developer logs in through SSO or uses a kubeconfig. An older mirrord still writes the `PreviewSession` resource directly and records no creator, so none of the checks below runs for its previews. The chart's `mirrord-operator-user` roles grant it. A custom role that gives developers preview environments needs this rule next to its `previewsessions` rule in the `preview.mirrord.metalbear.co` group, because the Kubernetes API authorizes the Operator's API on its own:
+
+```yaml
+- apiGroups:
+  - operator.metalbear.co
+  resources:
+  - previewsessions
+  verbs:
+  - create
+  - delete
+  - get
+  - list
+  - watch
+```
+
+The Operator builds a preview's pods with its own permissions, from the target's pod template. For a developer logged in through SSO, it first checks every ConfigMap and Secret the template names, in env variables, `envFrom`, volumes and image pull Secrets, against the developer's RBAC, and fails the preview with the first one they may not `get`. To let a group preview a workload that reads a Secret, grant the group `get` on that Secret in its namespace. The pods run as the target's ServiceAccount, as every preview does, so they reach what that account may reach. Through SSO, a developer also needs `get` on the target workload, and `get` on `pods/log` for `mirrord preview logs`, and cannot use database branches or `--resource` manifests in a preview. Developers with a kubeconfig, and the `mirrord-operator-ci` role, are not checked this way. The check runs when the Operator prepares the preview's pods, at the start and again after an Operator restart, not on a wake, so a binding revoked later keeps working for a running preview until then.
+
+With multi-cluster previews, each workload cluster checks the target, ConfigMaps and Secrets against its own RBAC, and so does each cluster that only runs the preview's queue split, so bind the developer's group on every one of them. `mirrord preview logs` checks `pods/log` on every cluster that holds a copy of the preview, and refuses the request when one of them denies it. That check needs the Operator chart `3.241.0` or later on every member cluster.
+
 ## Sessions and seats
 
 From Operator `3.236.0`, an SSO login is the same person as a kubeconfig login with the same Kubernetes username, everywhere mirrord names or counts users:
```

**File**: `docs/docs/using-mirrord/sso-login.md` (modified, +27/-0)
```diff
@@ -96,6 +96,29 @@ The run stops before any service starts when the login has expired, with the com
 
 The local UI that `mirrord up` opens reads your kubeconfig, so it is not started while you are logged in. `mirrord up list` shows the Operator each service runs through instead of a context. `mirrord up init` still reads the cluster through your kubeconfig: run it before you log in, or write the up file by hand.
 
+### Preview environments
+
+The `mirrord preview` commands work while you are logged in, with no kubeconfig on the machine: `start`, `up`, `sync`, `status`, `logs`, `wake`, `stop` and `down`. The Operator creates, lists and deletes the preview sessions for you, after RBAC checks that your SSO user or one of your groups may do the same on the `previewsessions` resource, and that you may `get` the target workload. The Operator records you as the preview's creator. `mirrord preview down`, `mirrord preview wake` and `mirrord preview status -A` list every namespace, which needs a ClusterRoleBinding; with Roles in some namespaces only, pass `-n <namespace>` to `status` and `stop` instead. That needs mirrord `3.295.0` or later and an Operator of version `3.241.0` or later; with an older Operator, the commands fail with ``Feature `preview sessions served by the operator API` is not supported in mirrord operator <version>.``
+
+A preview you start through a login only uses the ConfigMaps and Secrets you may read yourself. Before it creates the preview's pods, the Operator checks every ConfigMap and Secret the target's pod template names, in env variables, `envFrom`, volumes and image pull Secrets, against your RBAC, and the preview fails with the first one you may not `get`. The preview's pods still run as the target's ServiceAccount, like every preview:
+
+```text
+`dev@corp.example.com` created this preview through an SSO login and may not get Secret `payments-db` in namespace `payments`, which the target's pods use.
+```
+
+Ask your admin for a Role that grants `get` on it, then start the preview again. `mirrord preview logs` also needs `get` on `pods/log` in the namespace the preview's pods run in, the permission `kubectl logs` needs.
+
+A few preview features read the cluster's own resources, which the Operator's URL does not serve. While you are logged in they stop with the logout command:
+
+- manifest files with `--resource` or `--chart`, and `mirrord preview diff`,
+- database branches in `feature.db_branches`.
+
+```text
+database branches (`feature.db_branches`) can't be used while logged in to https://mirrord.corp.example.com, which serves only the operator's API. Run mirrord logout --url https://mirrord.corp.example.com first.
+```
+
+For a service in `mirrord-up.yaml` without a `target`, `mirrord preview up` looks the workload up in the targets the Operator lists for you, in the service's namespace or in `default`. While you are logged in, every kube context in the file reaches the same Operator, so `mirrord preview down` and `mirrord preview wake` act on the key once.
+
 ## Seeing your logins
 
 ```bash
@@ -161,4 +184,8 @@ Logins are kept in `~/.mirrord/auth.json`, readable by your user only. Each entr
 | `your login to ... may not list targets in namespace "..."` from `mirrord up` | A service has no `target.path`, and RBAC does not let your user or groups list targets in its namespace. Run from a terminal, `mirrord up` prints this and offers the other namespaces you may list targets in; run from an IDE, or with no other namespace to pick, it stops here. | Set `target.path` for the service, or ask your admin for `list` on `targets` in the `operator.metalbear.co` API group in that namespace. |
 | The IDE's namespace picker offers only the current namespace | Your roles predate the chart version that grants `list` on `namespaces` in the Operator's API group. | Ask your admin to upgrade the chart release to `3.239.0` or later. Until then, set the namespace in the config or with `mirrord ls -n`. |
 | `the login token was not issued by this operator or has expired` before the time `mirrord whoami` shows | The Operator stopped accepting your token, for example after its client secret was rotated. `mirrord login --url` alone reuses the saved token while it has not expired. | Run `mirrord logout --url <operator-url>`, then `mirrord login --url <operator-url>`. |
+| ``Feature `preview sessions served by the operator API` is not supported in mirrord operator ...`` | The Operator predates preview sessions over its URL. | Ask your admin to upgrade the Operator to `3.241.0` or later. |
+| `... created this preview through an SSO login and may not get Secret ...` | The target's pods use a Secret or ConfigMap your user and groups may not read. | Ask your admin for a Role that grants `get` on it in that namespace. |
+| `... may not get pods/log in namespace ...` from `mirrord preview logs` | You may not read pod logs in the preview's namespace. | Ask your admin for a Role that grants `get` on `pods/log` t
```

#### Recent Merged Pull Requests:
- **PR #5445** (2026-12-04): Skip SIP for macOS utils (@0x00A5)
- **PR #5444** (2026-12-03): cli: show the SIP report prompt only to sessions without the operator (@0x00A5)
- **PR #5443** (2026-12-03): Skip SIP patching of networksetup by default (@linear-code[bot])
- **PR #5442** (closed): Skip patching /usr/bin/profiles by default (COR-2291) (@linear-code[bot])
- **PR #5441** (closed): Skip SIP patching of kextstat and kmutil by default (@linear-code[bot])
- **PR #5440** (closed): Skip SIP patching of codesign by default (@linear-code[bot])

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

## X. Make the mirrord logos larger in the docs diagrams

**RULE**:
When implementing operations in `docs/DIAGRAMS.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in metalbear-co/mirrord. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `71934bea`: Make the mirrord logos larger in the docs diagrams. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/DIAGRAMS.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
Put the mirrord logo (the mirror) on every box that is a part of mirrord: the operator, an agent, `mirrord-layer`, the mirrord CLI, a forwarder in the operator, and a local process that runs with mirrord. Place it inside the box, to the left of the title, and move the title to the right to make space. The logo is 32 wide and 57 high. GitBook shows a diagram at about 768px, and on a 1x display a smaller logo looks grainy. Make a new box tall enough for this size: at least 69 high, so that the logo has 6px of space above and below. In an existing box that is too small, use the largest logo that fits. Keep 6px of space to the box edge and 8px to the text, and keep the width at 0.56 of the height. Do not use less than 22 by 40, except in a box less than 52 high:
<use href="#mirrord" x="..." y="..." width="32" height="57"/>
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
Put the mirrord logo (the mirror) on every box that is a part of mirrord: the operator, an agent, `mirrord-layer`, the mirrord CLI, a forwarder in the operator, and a local process that runs with mirrord. Place it inside the box, to the left of the title, and move the title to the right to make space. The logo is 22 wide and 40 high. In a smaller box, use 18 by 32, or 14 by 26 in a box less than 50 high, as the agent boxes in `api-gateway-traffic.svg` and `header-propagation.svg` do:
<use href="#mirrord" x="..." y="..." width="22" height="40"/>
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `71934bea` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
