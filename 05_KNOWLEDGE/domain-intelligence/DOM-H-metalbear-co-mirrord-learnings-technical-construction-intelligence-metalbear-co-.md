# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: metalbear-co-mirrord-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "metalbear-co-mirrord-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T05:21:42.437Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-metalbear-co-mirrord-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [metalbear-co-mirrord-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T05:21:42.437Z`  
> **Learning ID**: `LEARN-EVO-metalbear-co-mirrord-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 84%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from metalbear-co-mirrord-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/metalbear-co-mirrord-learnings.md`  
> **Source**: github ([https://github.com/metalbear-co/mirrord](https://github.com/metalbear-co/mirrord))  
> **Source Version**: `c1b110a2`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T05:20:49.269Z  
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
> **Harvest Timestamp**: 2026-12-23T05:20:49.264Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `metalbear-co/mirrord`
- **Description**: Run any process, on your machine or in an AI agent's environment, as if it were a pod in your Kubernetes cluster: real env vars, DNS, network, traffic.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 5473 stars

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

### Incident Patch 1: `f8c9cc43` (2026-12-22)
**Commit Message**: Move the step-by-step guides into the Guides space (#5565)

* Gather the step-by-step guides into one Guides section

The guides were in five places: CI guides under Use Cases, Playwright and
Cypress under Connecting Tools, the agent and sandbox guides in a list of
13 pages under Using mirrord with AI, the queue tutorials in a Tutorials
section, and the language, Kafka, SQS and AI guides in a separate Guides
space.

A new Guides section in the main space holds all of them, in six groups:
CI and preview environments, end-to-end tests, AI coding agents, AI
sandboxes, queues and workflows, and languages. Each group has a landing
page. Use Cases keeps the pages that say why, and Using mirrord with AI
keeps the concept pages and takes the three AI guides of the Guides space.
The mirrord up page moves to the top of Using mirrord, with a new title.

GitBook builds a URL from the place of a page in the table of contents,
so most pages stay in their folders, and their relative links keep
working. The pages of the Guides space and the queue tutorials move to
docs/guides/, so the language guides and the Kafka and SQS guides keep
their URLs. Each old URL gets a redirect in .gitbook.yaml.

The 

**File**: `docs/.gitbook.yaml` (modified, +0/-1)
```diff
@@ -52,7 +52,6 @@ redirects:
   coming-soon/preview-env/preview-env: use-cases/preview-environments.md
   coming-soon/preview-env: use-cases/preview-environments.md
   using-mirrord/preview-environments: use-cases/preview-environments.md
-  using-mirrord/preview-environments-in-ci: use-cases/preview-environments-in-ci.md
 
   # Installing mirrord section removed: install pages under Quick Start, IDE pages in IDE Extensions, the rest in Reference
   installing-mirrord: getting-started/install-mirrord.md
```

**File**: `docs/docs/README.md` (modified, +1/-1)
```diff
@@ -28,7 +28,7 @@ For the full list of coding agents, IDEs, CI systems, message queues, databases,
 
 To run mirrord from VS Code or a JetBrains IDE, see [Use mirrord in your IDE](getting-started/use-mirrord-in-your-ide.md).
 
-<table data-view="cards" data-card-size="large"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover data-type="files"></th></tr></thead><tbody><tr><td><strong>Quick Start</strong></td><td>Install mirrord and run your first session in minutes.</td><td><a href="getting-started/quick-start.md">getting-started/quick-start.md</a></td><td><a href=".gitbook/assets/card-quick-start.png">card-quick-start.png</a></td></tr><tr><td><strong>What is mirrord?</strong></td><td>Understand how mirrord works and how it's different from alternatives.</td><td><a href="getting-started/what-is-mirrord.md">getting-started/what-is-mirrord.md</a></td><td><a href=".gitbook/assets/card-what-is-mirrord.png">card-what-is-mirrord.png</a></td></tr><tr><td><strong>Use Cases</strong></td><td>Remocal development, CI/CD integration, using mirrord with AI agents, and more.</td><td><a href="use-cases/local-development.md">use-cases/local-development.md</a></td><td><a href=".gitbook/assets/card-use-cases.png">card-use-cases.png</a></td></tr><tr><td><strong>Guides</strong></td><td>Step-by-step guides for debugging microservices in Kubernetes with mirrord.</td><td><a href="https://metalbear.com/mirrord/docs/guides">https://metalbear.com/mirrord/docs/guides/</a></td><td><a href=".gitbook/assets/card-guides.png">card-guides.png</a></td></tr></tbody></table>
+<table data-view="cards" data-card-size="large"><thead><tr><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th><th data-hidden data-card-cover data-type="files"></th></tr></thead><tbody><tr><td><strong>Quick Start</strong></td><td>Install mirrord and run your first session in minutes.</td><td><a href="getting-started/quick-start.md">getting-started/quick-start.md</a></td><td><a href=".gitbook/assets/card-quick-start.png">card-quick-start.png</a></td></tr><tr><td><strong>What is mirrord?</strong></td><td>Understand how mirrord works and how it's different from alternatives.</td><td><a href="getting-started/what-is-mirrord.md">getting-started/what-is-mirrord.md</a></td><td><a href=".gitbook/assets/card-what-is-mirrord.png">card-what-is-mirrord.png</a></td></tr><tr><td><strong>Use Cases</strong></td><td>Remocal development, CI/CD integration, using mirrord with AI agents, and more.</td><td><a href="use-cases/local-development.md">use-cases/local-development.md</a></td><td><a href=".gitbook/assets/card-use-cases.png">card-use-cases.png</a></td></tr><tr><td><strong>Guides</strong></td><td>Step-by-step guides for AI agents, CI, end-to-end tests, queues, and languages.</td><td><a href="https://metalbear.com/mirrord/docs/guides">https://metalbear.com/mirrord/docs/guides/</a></td><td><a href=".gitbook/assets/card-guides.png">card-guides.png</a></td></tr></tbody></table>
 
 ## Open source vs Teams
 
```

**File**: `docs/docs/SUMMARY.md` (modified, +14/-38)
```diff
@@ -6,8 +6,8 @@
 
 * [What is mirrord?](getting-started/what-is-mirrord.md)
 * [Quick Start](getting-started/quick-start.md)
-  * [Use mirrord in your IDE](getting-started/use-mirrord-in-your-ide.md)
   * [Install mirrord](getting-started/install-mirrord.md)
+  * [Use mirrord in your IDE](getting-started/use-mirrord-in-your-ide.md)
   * [Onboarding Wizard](getting-started/onboarding-wizard.md)
   * [Starting your first session](getting-started/first-session.md)
   * [Install the Operator](getting-started/install-the-operator.md)
@@ -21,29 +21,19 @@
 
 * [Remocal Development](use-cases/local-development.md)
 * [CI/CD Integration](use-cases/mirrord-for-ci.md)
-  * [GitLab CI](use-cases/ci/gitlab-ci.md)
-  * [Jenkins](use-cases/ci/jenkins.md)
 * [Preview Environments](use-cases/preview-environments.md)
-  * [Preview Environments in CI](use-cases/preview-environments-in-ci.md)
   * [Sync Your Local Code to a Preview Environment](use-cases/preview-environments-code-sync.md)
 * [Chaos Testing](use-cases/chaos-testing.md)
 * [Using mirrord with AI](using-mirrord-with-ai/README.md)
   * [mirrord MCP Server](using-mirrord-with-ai/mcp-server.md)
   * [Agent Skills for mirrord](using-mirrord-with-ai/ai-skills-plugin.md)
-  * [Test Claude Code Changes Against Staging](using-mirrord-with-ai/claude-code.md)
-  * [Test Claude Ship Pull Requests Against Staging](using-mirrord-with-ai/claude-ship.md)
   * [Configure AI Agents to Use mirrord](using-mirrord-with-ai/the-meta-prompt.md)
   * [Agent-Started Trials](using-mirrord-with-ai/agent-started-trials.md)
-  * [Using mirrord with Cloud Agents](using-mirrord-with-ai/cloud-agents.md)
-  * [Test Devin Changes Against Staging](using-mirrord-with-ai/devin.md)
-  * [Test Factory Droid Changes Against Staging](using-mirrord-with-ai/factory.md)
   * [Run AI Sandbox Code Against Staging](using-mirrord-with-ai/sandboxes.md)
-    * [Test E2B Sandbox Code Against Staging](using-mirrord-with-ai/e2b.md)
-    * [Test Modal Sandbox Code Against Staging](using-mirrord-with-ai/modal.md)
-    * [Test Daytona Sandbox Code Against Staging](using-mirrord-with-ai/daytona.md)
 
 ## Using mirrord
 
+* [Running Several Services with mirrord up](using-mirrord/multiple-concurrent-sessions.md "mirrord up")
 * [Incoming Traffic](using-mirrord/incoming-traffic/README.md)
   * [Filtering Incoming Traffic](using-mirrord/incoming-traffic/filter-incoming-traffic.md)
     * [Filtering by JSON Body](using-mirrord/incoming-traffic/filtering-by-json-body.md)
@@ -59,8 +49,6 @@
 * [Connecting Tools to the Cluster](using-mirrord/connecting-tools/README.md)
   * [Web Browsing](using-mirrord/connecting-tools/web-browsing.md)
   * [Postman](using-mirrord/connecting-tools/postman.md)
-  * [Playwright](using-mirrord/connecting-tools/playwright.md)
-  * [Cypress](using-mirrord/connecting-tools/cypress.md)
 * [Running Without a Target](using-mirrord/targetless.md)
 * [Copying a Target](using-mirrord/copy-target.md)
 * [Local Containers](using-mirrord/local-container.md)
@@ -75,7 +63,6 @@
     * [ECS Sample App](using-mirrord/beyond-kubernetes/ecs-sample-app.md)
   * [AWS Batch](using-mirrord/beyond-kubernetes/aws-batch.md)
   * [Cloudflare Containers](using-mirrord/beyond-kubernetes/cloudflare-containers.md)
-* [Multiple concurrent sessions (mirrord up)](using-mirrord/multiple-concurrent-sessions.md)
 * [Targeting Pods by Label](using-mirrord/targeting-pods-by-label.md)
 * [Local UI](using-mirrord/local-ui.md)
 * [Subscribing to Events](using-mirrord/subscribe.md)
@@ -91,29 +78,29 @@
 * [Profiles](sharing-the-cluster/profiles.md)
 * [Queue Splitting](sharing-the-cluster/queue-splitting.md)
   * [Amazon SQS](sharing-the-cluster/queue-splitting/sqs.md)
-  * [Kafka](sharing-the-cluster/queue-splitting/kafka.md)
-  * [RabbitMQ](sharing-the-cluster/queue-splitting/rabbitmq.md)
-  * [Google Cloud Pub/Sub](sharing-the-cluster/queue-splitting/gcp-pubsub.md)
   * [Azure Service Bus](sharing-the-cluster/queue-splitting/azure-service-bus.md)
+  * [BullMQ](sharing-the-cluster/queue-splitting/bullmq.md)
+  * [Google Cloud Pub/Sub](sharing-the-cluster/queue-splitting/gcp-pubsub.md)
+  * [Kafka](sharing-the-cluster/queue-splitting/kafka.md)
   * [NATS](sharing-the-cluster/queue-splitting/nats.md)
+  * [RabbitMQ](sharing-the-cluster/queue-splitting/rabbitmq.md)
   * [Redis Pub/Sub](sharing-the-cluster/queue-splitting/redis-pubsub.md)
   * [Temporal](sharing-the-cluster/queue-splitting/temporal.md)
-  * [BullMQ](sharing-the-cluster/queue-splitting/bullmq.md)
+  * [Queue Splitting Status](sharing-the-cluster/queue-splitting/status.md)
   * [More](sharing-the-cluster/queue-splitting/more.md)
     * [Migrating to MirrordSplitConfig](sharing-the-cluster/queue-splitting/migrating-to-mirrordsplitconfig.md)
-  * [Queue Splitting Status](sharing-the-cluster/queue-splitting/status.md)
 * [Header Propagation](sharing-the-cluster/header-propagation.md)
 * [DB Branching](sharing-the-cluster/db-branching.md)
-  * [MySQL](sharing-the-cluster/db-branch
```

**File**: `docs/docs/getting-started/quick-start.md` (modified, +1/-1)
```diff
@@ -23,12 +23,12 @@ Get mirrord running against your cluster in a few minutes.
 
 ## Developers
 
-- **From VS Code or a JetBrains IDE:** [Use mirrord in your IDE](use-mirrord-in-your-ide.md): install the extension, then run or debug your app against your Kubernetes cluster or Amazon ECS service.
 - **From the terminal:**
   1. [Install mirrord](install-mirrord.md): the CLI.
   2. [mirrord MCP Server](../using-mirrord-with-ai/mcp-server.md) (optional): your AI agent generates mirrord configs, validates them deterministically, explains each option, and follows mirrord's skills and safe defaults, all offline.
   3. [Onboarding Wizard](onboarding-wizard.md) (optional): generate a `mirrord-up.yaml` for your services.
   4. [Starting your first session](first-session.md): run your local code in the context of your Kubernetes cluster or Amazon ECS service.
+- **From VS Code, Cursor or a JetBrains IDE:** [Use mirrord in your IDE](use-mirrord-in-your-ide.md): install the extension, then run or debug your app against your Kubernetes cluster or Amazon ECS service.
 
 ## Platform teams
 
```

**File**: `docs/docs/managing-mirrord/sso.md` (modified, +1/-1)
```diff
@@ -233,7 +233,7 @@ A Primary from `3.239.0` to `3.247.0` accepts a record a developer writes on a p
 
 `mirrord preview logs` follows the Primary's value: with `primary` it checks `pods/log` on the Primary only, with `eachCluster`, or on a Primary older than `3.248.0`, on every cluster that holds a copy of the preview, and refuses the request when one of them denies it. With `eachCluster`, that check needs the Operator chart `3.241.0` or later on every member cluster. From Operator `3.247.0`, on a primary that is not the Default cluster, the developer also needs `create` on `previewsessions` in the target's namespace on the primary, see [Access Control](../using-mirrord/multi-cluster.md#access-control).
 
-From Operator `3.245.0`, on a multi-cluster Primary that is not the [Default cluster](../using-mirrord/multi-cluster.md#default-cluster), which is always so with `managementOnly: true`, the chart default, the `pods/log` check of `mirrord preview logs` also covers developers with a kubeconfig and CI jobs with the `mirrord-operator-ci` role. There mirrord keeps previews in the Operator's namespace, and the pods run in the target's. With `creatorCheck: primary`, the default from Operator `3.248.0`, the Primary checks that the caller may `get` `pods/log` in the target's namespace on the Primary, which has to exist there to hold a RoleBinding. With `eachCluster`, and on `3.245.0` to `3.247.0`, every cluster that holds a copy of the preview, a cluster that only runs its queue split included, checks it, and one refusal fails the whole command, so grant it on every workload cluster. The check uses the user name and groups the Primary knows the caller by, so where the workload clusters check, a binding to a group there, such as `system:authenticated` or `system:serviceaccounts:staging`, grants it too. For a CI ServiceAccount, see the Role and RoleBinding in [Cluster Access for CI](../use-cases/preview-environments-in-ci.md#cluster-access-for-ci).
+From Operator `3.245.0`, on a multi-cluster Primary that is not the [Default cluster](../using-mirrord/multi-cluster.md#default-cluster), which is always so with `managementOnly: true`, the chart default, the `pods/log` check of `mirrord preview logs` also covers developers with a kubeconfig and CI jobs with the `mirrord-operator-ci` role. There mirrord keeps previews in the Operator's namespace, and the pods run in the target's. With `creatorCheck: primary`, the default from Operator `3.248.0`, the Primary checks that the caller may `get` `pods/log` in the target's namespace on the Primary, which has to exist there to hold a RoleBinding. With `eachCluster`, and on `3.245.0` to `3.247.0`, every cluster that holds a copy of the preview, a cluster that only runs its queue split included, checks it, and one refusal fails the whole command, so grant it on every workload cluster. The check uses the user name and groups the Primary knows the caller by, so where the workload clusters check, a binding to a group there, such as `system:authenticated` or `system:serviceaccounts:staging`, grants it too. For a CI ServiceAccount, see the Role and RoleBinding in [Cluster Access for CI](https://metalbear.com/mirrord/docs/guides/ci-and-preview-environments/preview-environments-in-ci#cluster-access-for-ci).
 
 The `pods/log` check runs on every `mirrord preview logs` read, not only when the preview starts. Without the grant, `mirrord preview logs` fails with `` ... may not get `pods/log` in namespace ... ``, and `mirrord preview start` prints no pod output when a preview fails. On a Primary that is its own Default cluster, previews stay in the target's namespace, and only SSO callers get the `pods/log` check.
 
```

**File**: `docs/docs/sharing-the-cluster/db-branching.md` (modified, +7/-7)
```diff
@@ -40,16 +40,16 @@ Pick yours to see the full guide:
 
 | Database | Config `type` | Branch location |
 | --- | --- | --- |
-| [MySQL](db-branching/mysql.md) | `"mysql"` | Remote (k8s) |
-| [MariaDB](db-branching/mariadb.md) | `"mariadb"` | Remote (k8s) |
-| [PostgreSQL](db-branching/postgresql.md) | `"pg"` | Remote (k8s) |
-| [MSSQL](db-branching/mssql.md) | `"mssql"` | Remote (k8s) |
-| [MongoDB](db-branching/mongodb.md) | `"mongodb"` | Remote (k8s) |
-| [Redis](db-branching/redis.md) | `"redis"` | Remote (k8s) or local |
-| [DynamoDB](db-branching/dynamodb.md) | `"dynamodb"` | Remote (k8s) |
 | [ClickHouse](db-branching/clickhouse.md) | `"clickhouse"` | Remote (k8s) |
 | [CockroachDB](db-branching/cockroachdb.md) | `"cockroachdb"` | Remote (k8s) |
+| [DynamoDB](db-branching/dynamodb.md) | `"dynamodb"` | Remote (k8s) |
 | [Google Spanner](db-branching/spanner.md) | `"spanner"` | Remote (k8s) |
+| [MariaDB](db-branching/mariadb.md) | `"mariadb"` | Remote (k8s) |
+| [MongoDB](db-branching/mongodb.md) | `"mongodb"` | Remote (k8s) |
+| [MSSQL](db-branching/mssql.md) | `"mssql"` | Remote (k8s) |
+| [MySQL](db-branching/mysql.md) | `"mysql"` | Remote (k8s) |
+| [PostgreSQL](db-branching/postgresql.md) | `"pg"` | Remote (k8s) |
+| [Redis](db-branching/redis.md) | `"redis"` | Remote (k8s) or local |
 | [S3](db-branching/s3.md) | `"s3"` | Remote (provider) |
 | [turbopuffer](db-branching/turbopuffer.md) | `"turbopuffer"` | Remote (provider) |
 | [Generic](db-branching/generic.md) (any other service, using your own image) | `"generic"` | Remote (k8s) |
```

**File**: `docs/docs/sharing-the-cluster/queue-splitting.md` (modified, +5/-5)
```diff
@@ -30,16 +30,16 @@ Queue splitting also works when your environment spans several Kubernetes cluste
 Setup and configuration differ per queue service. Pick the one you use to see the full guide:
 
 * [Amazon SQS](queue-splitting/sqs.md)
-* [Kafka](queue-splitting/kafka.md)
-* [RabbitMQ](queue-splitting/rabbitmq.md)
-* [Google Cloud Pub/Sub](queue-splitting/gcp-pubsub.md)
 * [Azure Service Bus](queue-splitting/azure-service-bus.md)
+* [BullMQ](queue-splitting/bullmq.md)
+* [Google Cloud Pub/Sub](queue-splitting/gcp-pubsub.md)
+* [Kafka](queue-splitting/kafka.md)
 * [NATS](queue-splitting/nats.md)
+* [RabbitMQ](queue-splitting/rabbitmq.md)
 * [Redis Pub/Sub](queue-splitting/redis-pubsub.md)
 * [Temporal](queue-splitting/temporal.md)
-* [BullMQ](queue-splitting/bullmq.md)
 
-For a walkthrough with a sample app, see the [queue and workflow tutorials](../tutorials/queues/README.md).
+For a walkthrough with a sample app, see the [queue and workflow tutorials](https://metalbear.com/mirrord/docs/guides/queue-guides/overview).
 
 ## How It Works
 
```

**File**: `docs/docs/sharing-the-cluster/queue-splitting/azure-service-bus.md` (modified, +1/-1)
```diff
@@ -7,7 +7,7 @@ tags:
 
 This page covers queue splitting for [Azure Service Bus](https://azure.microsoft.com/en-us/products/service-bus). For the general concepts and the message filter reference shared by all queue services, see the [Queue Splitting overview](../queue-splitting.md).
 
-For a walkthrough with a sample app, see the [tutorial](../../tutorials/queues/how-to-test-azure-service-bus-consumers.md).
+For a walkthrough with a sample app, see the [tutorial](https://metalbear.com/mirrord/docs/guides/queue-guides/how-to-test-azure-service-bus-consumers).
 
 {% hint style="info" %}
 Queue splitting for Azure Service Bus requires mirrord operator `3.170.0` or later and mirrord CLI `3.221.0` or later.
```

#### Recent Merged Pull Requests:
- **PR #5580** (2026-12-22): Keep IDE sessions alive while their start waits on the cluster (@MintSoup)
- **PR #5576** (2026-12-22): bazel: sort wildcard workspace members so test cache keys match across machines (@vladrbg)
- **PR #5575** (2026-12-22): ci: let Claude Code version the skills plugin by commit (@vladrbg)
- **PR #5573** (2026-12-22): config: name the config file and the reason when loading it fails (@meowjesty)
- **PR #5571** (2026-12-22): Allow Kafka branching in multi-cluster sessions (INT-1606) (@vladrbg)
- **PR #5570** (2026-12-21): skills: validate every mirrord config a skill generates (@MintSoup)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
