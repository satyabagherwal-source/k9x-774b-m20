# Domain G — Architecture Intelligence: Architecture Intelligence: grpc-grpc-rust-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "grpc-grpc-rust-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T07:04:21.665Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-grpc-grpc-rust-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [grpc-grpc-rust-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T07:04:21.665Z`  
> **Learning ID**: `LEARN-EVO-grpc-grpc-rust-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from grpc-grpc-rust-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/grpc-grpc-rust-learnings.md`  
> **Source**: github ([https://github.com/grpc/grpc-rust](https://github.com/grpc/grpc-rust))  
> **Source Version**: `43679483`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T07:03:59.384Z  
> **Learning ID**: `learn-github-grpc-grpc-rust`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): grpc/grpc-rust

> **Canonical Artifact**: `07_PROJECT_LEARNING/grpc-grpc-rust-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/grpc/grpc-rust](https://github.com/grpc/grpc-rust))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-29T07:03:59.211Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `grpc/grpc-rust`
- **Description**: A native gRPC client & server implementation with async/await support.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 12673 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `grpc-benchmark/src/worker.rs`
```
/*
 *
 * Copyright 2026 gRPC authors.
 *
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this software and associated documentation files (the "Software"), to
 * deal in the Software without restriction, including without limitation the
 * rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
 * sell copies of the Software, and to permit persons to whom the Software is
 * furnished to do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in
 * all copies or substantial portions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
 * FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
 * IN THE SOFTWARE.
 *
 */

use std::pin::Pin;
use std::result::Result;
use std::sync::Arc;
use std::thread::available_parallelism;

use tokio::sync::Notify;
use tokio_stream::Stream;
use tokio_stream::StreamExt;
use tonic::Request;
use tonic::Response;
use tonic::Status;
use tonic::Streaming;

use crate::client::BenchmarkClient;
use crate::generated::services::grpc::testing::ClientArgs;
use crate::generated::services::grpc::testing::ClientStatus;
use crate::generated::services::grpc::testing::CoreRequest;
use crate::generated::services::grpc::testing::CoreResponse;
use crate::generated::services::grpc::testing::ServerArgs;
use crate::generated::services::grpc::testing::ServerStatus;
use crate::generated::services::grpc::testing::Void;
use crate::generated::services::grpc::testing::client_args::Argtype as ClientArgType;
use crate::generated::services::grpc::testing::server_args::Argtype;
use crate::generated::services::grpc::testing::worker_service_server::WorkerService;
use crate::server::BenchmarkServer;

pub struct WorkerServer {
    quit_notify: Arc<Notify>,
}

impl WorkerServer {
    pub fn new(quit_notify: Arc<Notify>) -> Self {
        WorkerServer { quit_notify }
    }
}

fn core_count() -> Result<i32, Status> {
    let cores = available_parallelism()
        .map_err(|e| Status::internal(format!("failed to determine core count: {e}")))?
        .get() as i32;

    Ok(cores)
}

#[tonic::async_trait]
impl WorkerService for WorkerServer {
    // Server streaming response type for the RunServer method.
    type RunServerStream =
        Pin<Box<dyn Stream<Item = Result<ServerStatus, Status>> + Send + 'static>>;

    async fn run_server(
        &self,
        request: Request<Streaming<ServerArgs>>,
    ) -> Result<Response<Self::RunServerStream>, Status> {
        println!("Handling server stream.");
        let mut stream = request.into_inner();

        let output = async_stream::try_stream! {
            let mut benchmark_server: Option<BenchmarkServer> = None;

            while let Some(request) = stream.next().await {
                let request = request?;
                let mut reset_stats = false;

                let argtype = request.argtype
                    .ok_or_else(|| Status::invalid_argument("missing request.argtype"))?;

                match argtype {
                    Argtype::Setup(server_config) => {
                        println!("Server creation requested.");

                        if benchmark_server.is_some() {
                             Err(Status::already_exists("server already started"))?;
                        }

                        let server = BenchmarkServer::start(server_config).await.map_err(|status| {
                            println!("Error while creating server: {:?}", status);
                            status
                        })?;

                        benchmark_server = Some(server);
                    }
                    Argtype::Mark(mark) => {
                        println!("Server stats requested.");

                        benchmark_server.as_ref().ok_or_else(|| {
                            Status::invalid_argument("server does not exist when mark received")
                        })?;

                        reset_stats = mark.reset;
                    }
                };

                let server = benchmark_server.as_mut().unwrap();
                let stats = server.get_stats(reset_stats)?;

                yield ServerStatus {
                    stats: Some(stats),
                    cores: core_count()?,
                    port: server.port() as i32,
                };
            }
        };

        Ok(Response::new(Box::pin(output) as Self::RunServerStream))
    }

    type RunClientStream =
        Pin<Box<dyn Stream<Item = Result<ClientStatus, Status>> + Send + 'static>>;

    async fn run_client(
        &self,
        request: Request<Streaming<ClientArgs>>,
    ) -> Result<Response<Self::RunClientStream>, Status> {
        println!("Handling client stream.");
        let mut stream = request.into_inner();

        let output = async_stream::try_stream! {
            let mut benchmark_client: Option<BenchmarkClient> = None;
            while let Some(request) = stream.next().await {
                let request = request?;
                let mut reset_stats = false;
                let argtype = request.argtype
                    .ok_or(Status::invalid_argument("missing request.argtype"))?;
                match  argtype {
                    ClientArgType::Setup(client_config) => {
                        if benchmark_client.is_some() {
                             Err(Status::already_exists("client already started"))?;
                        }
                        match BenchmarkClient::start(client_config) {
                            Ok(client) => {
                                benchmark_client = Some(client);
                            },
                            Err(status) => {
                                println!("Error while creating client: {:?}", status);
                                Err(status)?;
                            }
                        }
                    },
                    ClientArgType::Mark(mark) => {
                        benchmark_client.as_ref()
                            .ok_or(Status::invalid_argument("client does not exist when mark received"))?;
                        reset_stats = mark.reset;
                    }
                };
                let stats = benchmark_client.as_mut().unwrap().get_stats(reset_stats).await?;
                yield ClientStatus {
                    stats: Some(stats),
                };
            }
        };

        Ok(Response::new(Box::pin(output) as Self::RunClientStream))
    }

    async fn core_count(
        &self,
        _request: Request<CoreRequest>,
    ) -> Result<Response<CoreResponse>, Status> {
        Ok(Response::new(CoreResponse {
            cores: core_count()?,
        }))
    }

    async fn quit_worker(&self, _request: Request<Void>) -> Result<Response<Void>, Status> {
        self.quit_notify.notify_one();
        Ok(Response::new(Void {}))
    }
}

```

### Core Architecture Module: `grpc-xds/src/dependency_manager/state.rs`
```
/*
 *
 * Copyright 2026 gRPC authors.
 *
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this software and associated documentation files (the "Software"), to
 * deal in the Software without restriction, including without limitation the
 * rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
 * sell copies of the Software, and to permit persons to whom the Software is
 * furnished to do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in
 * all copies or substantial portions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
 * FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
 * IN THE SOFTWARE.
 *
 */

//! The cached state of each watched xDS resource or DNS target.

use std::sync::Arc;

use xds_client::ProcessingDone;
use xds_client::ResourceEvent;

/// The latest known state of one watched resource or DNS target.
///
/// Follows gRFC A88: a *resource error* (the resource itself is bad) drops
/// the cached value, while an *ambient error* (such as a broken stream) keeps
/// it and only adds a note.
///
/// `T` may be unsized so that DNS watches can hold `[EndpointAddress]`
/// (`Arc<[EndpointAddress]>`).
#[derive(Debug, PartialEq, Eq)]
pub(super) enum WatchState<T: ?Sized> {
    /// The watch has started but nothing has been received yet.
    Pending,
    /// A usable value. `note` holds the latest ambient error, if any; the next
    /// valid update clears it.
    Ready {
        value: Arc<T>,
        note: Option<Arc<str>>,
    },
    /// Nothing usable: the resource does not exist, is invalid, or an error
    /// arrived before the first valid value.
    Failed(Arc<str>),
}

// Manual `Clone` avoids `#[derive(Clone)]`'s `T: Clone` bound, which unsized
// values like `[EndpointAddress]` cannot satisfy even though `Arc<T>: Clone`.
impl<T: ?Sized> Clone for WatchState<T> {
    fn clone(&self) -> Self {
        match self {
            Self::Pending => Self::Pending,
            Self::Ready { value, note } => Self::Ready {
                value: Arc::clone(value),
                note: note.clone(),
            },
            Self::Failed(reason) => Self::Failed(Arc::clone(reason)),
        }
    }
}

impl<T: ?Sized> WatchState<T> {
    /// Applies an XdsClient event, and returns its flow-control token.
    ///
    /// `describe` turns the event's error into the reason or note to store.
    pub(super) fn apply(
        &mut self,
        event: ResourceEvent<T>,
        describe: impl FnOnce(xds_client::Error) -> Arc<str>,
    ) -> ProcessingDone
    where
        T: Sized,
    {
        match event {
            ResourceEvent::ResourceChanged { result, done } => {
                self.on_changed(result.map_err(describe));
                done
            }
            ResourceEvent::AmbientError { error, done } => {
                self.on_ambient_error(describe(error));
                done
            }
        }
    }

    /// Applies a `ResourceChanged` event. An `Err` discards any cached value.
    fn on_changed(&mut self, result: Result<Arc<T>, Arc<str>>) {
        *self = match result {
            Ok(value) => Self::Ready { value, note: None },
            Err(reason) => Self::Failed(reason),
        };
    }

    /// Applies an `AmbientError` event: attaches `reason` to the cached value
    /// as a note.
    ///
    /// The XdsClient sends ambient errors only once a value is cached, and
    /// otherwise sends a `ResourceChanged` error (gRFC A88). Any other ambient
    /// error is ignored, so that it can't hide the reason a watch failed.
    fn on_ambient_error(&mut self, reason: Arc<str>) {
        if let Self::Ready { note, .. } = self {
            *note = Some(reason);
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[derive(Debug)]
    enum Event {
        Changed(Result<u32, &'static str>),
        Ambient(&'static str),
    }

    fn ready(value: u32, note: Option<&str>) -> WatchState<u32> {
        WatchState::Ready {
            value: Arc::new(value),
            note: note.map(Arc::from),
        }
    }

    fn failed(reason: &str) -> WatchState<u32> {
        WatchState::Failed(reason.into())
    }

    #[test]
    fn events_follow_a88_transitions() {
        use Event::Ambient;
        use Event::Changed;
        use WatchState::Pending;

        for (start, event, expected) in [
            // A valid resource always replaces the state and clears the note.
            (Pending, Changed(Ok(2)), ready(2, None)),
            (ready(1, Some("old")), Changed(Ok(2)), ready(2, None)),
            (failed("old"), Changed(Ok(2)), ready(2, None)),
            // A resource error always discards the cached value.
            (Pending, Changed(Err("gone")), failed("gone")),
            (ready(1, None), Changed(Err("gone")), failed("gone")),
            (failed("old"), Changed(Err("gone")), failed("gone")),
            // An ambient error keeps a cached value and only replaces its note.
            (ready(1, None), Ambient("down"), ready(1, Some("down"))),
            (
                ready(1, Some("old")),
                Ambient("down"),
                ready(1, Some("down")),
            ),
            // Without a cached value, it's ignored, keeping the failure reason.
            (Pending, Ambient("down"), Pending),
            (failed("gone"), Ambient("down"), failed("gone")),
        ] {
            let mut state = start.clone();
            match &event {
                Changed(result) => state.on_changed((*result).map(Arc::new).map_err(Arc::from)),
                Ambient(reason) => state.on_ambient_error(Arc::from(*reason)),
            }
            assert_eq!(state, expected, "{start:?} after {event:?}");
        }
    }

    #[test]
    fn supports_unsized_slice_values() {
        let mut state: WatchState<[u32]> = WatchState::Pending;
        state.on_changed(Ok(Arc::from([1, 2])));
        state.on_ambient_error(Arc::from("stale"));

        let cloned = state.clone();
        assert_eq!(
            cloned,
            WatchState::Ready {
                value: Arc::from([1, 2]),
                note: Some(Arc::from("stale")),
            }
        );
    }
}

```

### Core Architecture Module: `grpc/src/client/metadata_utils.rs`
```
/*
 *
 * Copyright 2026 gRPC authors.
 *
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this software and associated documentation files (the "Software"), to
 * deal in the Software without restriction, including without limitation the
 * rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
 * sell copies of the Software, and to permit persons to whom the Software is
 * furnished to do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in
 * all copies or substantial portions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
 * FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
 * IN THE SOFTWARE.
 *
 */

//! Interceptors providing client-side access to metadata.

use tokio::sync::oneshot;

use crate::client::CallOptions;
use crate::client::InvokeOnce;
use crate::client::RecvStream;
use crate::client::RequestHeaders;
use crate::client::interceptor::Intercept;
use crate::client::interceptor::InterceptOnce;
use crate::metadata::MetadataMap;

/// An interceptor that attaches metadata to outgoing RPC headers.
pub struct AttachHeadersInterceptor {
    md: MetadataMap,
}

impl AttachHeadersInterceptor {
    /// Creates a new interceptor that will attach `md` to the client's outgoing
    /// headers.
    pub fn new(md: MetadataMap) -> Self {
        Self { md }
    }
}

impl<I: InvokeOnce> Intercept<I> for AttachHeadersInterceptor {
    type SendStream = I::SendStream;
    type RecvStream = I::RecvStream;

    async fn intercept(
        &self,
        mut headers: RequestHeaders,
        options: CallOptions,
        next: I,
    ) -> (Self::SendStream, Self::RecvStream) {
        let incoming_meta = headers.metadata_mut();
        incoming_meta.reserve(self.md.len());
        for kv in self.md.iter() {
            match kv {
                crate::metadata::KeyAndValueRef::Ascii(key, value) => {
                    incoming_meta.append(key, value.clone());
                }
                crate::metadata::KeyAndValueRef::Binary(key, value) => {
                    incoming_meta.append_bin(key, value.clone());
                }
            }
        }
        next.invoke_once(headers, options).await
    }
}

/// An interceptor to read the metadata received in the server's headers.
pub struct CaptureHeadersInterceptor {
    tx: oneshot::Sender<MetadataMap>,
}

impl CaptureHeadersInterceptor {
    /// Creates an interceptor and a paired [`oneshot::Receiver`].  When the
    /// interceptor is attached to a call, the server headers' metadata is sent
    /// when it is available.  If the call completes without receiving headers
    /// (e.g. it times out or is a trailers-only response), the matching
    /// [`oneshot::Sender`] will be dropped and the `Receiver` will see an error
    /// instead.
    pub fn new() -> (Self, oneshot::Receiver<MetadataMap>) {
        let (tx, rx) = oneshot::channel();
        (Self { tx }, rx)
    }
}

impl<I: InvokeOnce> InterceptOnce<I> for CaptureHeadersInterceptor {
    type SendStream = I::SendStream;
    type RecvStream = CaptureHeadersRecvStream<I::RecvStream>;

    async fn intercept_once(
        self,
        headers: RequestHeaders,
        options: CallOptions,
        next: I,
    ) -> (Self::SendStream, Self::RecvStream) {
        let (tx, rx) = next.invoke_once(headers, options).await;
        (tx, CaptureHeadersRecvStream::new(rx, self.tx))
    }
}

/// The [`RecvStream`] portion of a [`CaptureHeadersInterceptor`].
pub struct CaptureHeadersRecvStream<R> {
    rx: R,
    tx: Option<oneshot::Sender<MetadataMap>>,
}

impl<R> CaptureHeadersRecvStream<R> {
    fn new(rx: R, tx: oneshot::Sender<MetadataMap>) -> Self {
        Self { rx, tx: Some(tx) }
    }
}

impl<R: RecvStream> RecvStream for CaptureHeadersRecvStream<R> {
    async fn recv(&mut self, msg: &mut dyn super::RecvMessage) -> super::ResponseStreamItem {
        let res = self.rx.recv(msg).await;
        if let super::ResponseStreamItem::Headers(headers) = &res
            && let Some(tx) = self.tx.take()
        {
            _ = tx.send(headers.metadata().clone());
        }
        res
    }
}

/// An interceptor to read the metadata received in the server's trailers.
pub struct CaptureTrailersInterceptor {
    tx: oneshot::Sender<MetadataMap>,
}

impl CaptureTrailersInterceptor {
    /// Creates an interceptor and a paired [`oneshot::Receiver`].  When the
    /// interceptor is attached to a call, the server trailers' metadata is sent
    /// when it is available.  If the call is terminated before trailers are
    /// received, the matching [`oneshot::Sender`] will be dropped, causing the
    /// `Receiver` to error.
    pub fn new() -> (Self, oneshot::Receiver<MetadataMap>) {
        let (tx, rx) = oneshot::channel();
        (Self { tx }, rx)
    }
}

impl<I: InvokeOnce> InterceptOnce<I> for CaptureTrailersInterceptor {
    type SendStream = I::SendStream;
    type RecvStream = CaptureTrailersRecvStream<I::RecvStream>;

    async fn intercept_once(
        self,
        headers: RequestHeaders,
        options: CallOptions,
        next: I,
    ) -> (Self::SendStream, Self::RecvStream) {
        let (tx, rx) = next.invoke_once(headers, options).await;
        (tx, CaptureTrailersRecvStream::new(rx, self.tx))
    }
}

/// The [`RecvStream`] portion of a [`CaptureTrailersInterceptor`].
pub struct CaptureTrailersRecvStream<R> {
    rx: R,
    tx: Option<oneshot::Sender<MetadataMap>>,
}

impl<R> CaptureTrailersRecvStream<R> {
    fn new(rx: R, tx: oneshot::Sender<MetadataMap>) -> Self {
        Self { rx, tx: Some(tx) }
    }
}

impl<R: RecvStream> RecvStream for CaptureTrailersRecvStream<R> {
    async fn recv(&mut self, msg: &mut dyn super::RecvMessage) -> super::ResponseStreamItem {
        let res = self.rx.recv(msg).await;
        if let super::ResponseStreamItem::Trailers(trailers) = &res
            && let Some(tx) = self.tx.take()
        {
            _ = tx.send(trailers.metadata().clone());
        }
        res
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use crate::client::ResponseHeaders;
    use crate::client::ResponseStreamItem;
    use crate::client::Trailers;
    use crate::client::test_util::MockInvoker;
    use crate::client::test_util::NopRecvMessage;
    use crate::metadata::BinaryMetadataValue;

    #[tokio::test]
    async fn test_attach_headers_interceptor() {
        // Create test interceptor with metadata to attach.
        let mut md = MetadataMap::new();
        md.insert("x-test-header", "test-value".parse().unwrap());
        md.insert_bin(
            "x-test-header-bin",
            BinaryMetadataValue::from_bytes(b"test-bin"),
        );
        let interceptor = AttachHeadersInterceptor::new(md);

        // Call the interceptor with additional headers in place.
        let (invoker, _) = MockInvoker::new();
        let mut initial_headers = RequestHeaders::default();
        initial_headers
            .metadata_mut()
            .insert("x-initial-header", "initial".parse().unwrap());
        let _ = interceptor
            .intercept(initial_headers, CallOptions::default(), &invoker)
            .await;

        // Verify the received headers include all values.
        let final_headers = invoker.req_headers.lock().unwrap().take().unwrap();
        assert_eq!(
            final_headers.metadata().get("x-test-header").unwrap(),
            "test-value"
        );
        assert_eq!(
            final_headers
                .metadata()
                .get_bin("x-test-header-bin")
                .unwrap(),
            b"test-bin".as_slice()
        );
        assert_eq!(
            final_headers.metadata().get("x-initial-header").unwrap(),
            "initial"
        );
    }

    #[tokio::test]
    async fn test_capture_headers_interceptor() {
        // Create test interceptor.
        let (interceptor, rx) = CaptureHeadersInterceptor::new();

        // Start a call through the interceptor.
        let (invoker, mut controller) = MockInvoker::new();
        let (_, mut recv_stream) = interceptor
            .intercept_once(RequestHeaders::default(), CallOptions::default(), &invoker)
            .await;

        // Send a Headers response on the call.
        let mut resp_md = MetadataMap::new();
        resp_md.insert("x-resp-header", "resp-value".parse().unwrap());
        let mut headers = ResponseHeaders::new(crate::core::test_connection_info());
        *headers.metadata_mut() = resp_md;
        controller
            .send_resp(ResponseStreamItem::Headers(headers))
            .await;

        // Receive the sent Headers response.
        let res = recv_stream.recv(&mut NopRecvMessage).await;
        assert!(matches!(res, ResponseStreamItem::Headers(_)));

        // Verify the received headers are correct.
        let captured_md = rx.await.unwrap();
        assert_eq!(captured_md.get("x-resp-header").unwrap(), "resp-value");
    }

    #[tokio::test]
    async fn test_capture_trailers_interceptor() {
        // Create test interceptor.
        let (interceptor, rx) = CaptureTrailersInterceptor::new();

        // Start a call through the interceptor.
        let (invoker, mut controller) = MockInvoker::new();
        let (_, mut recv_stream) = interceptor
            .intercept_once(RequestHeaders::default(), CallOptions::default(), &invoker)
            .await;

        // Send a Trailers response on the call.
        let mut trailers_md = MetadataMap::new();
        trailers_md.insert("x-trailer", "trailer-value".parse().unwrap());
        let mut trail
```

### Core Architecture Module: `grpc/src/client/stream_util.rs`
```
/*
 *
 * Copyright 2026 gRPC authors.
 *
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this software and associated documentation files (the "Software"), to
 * deal in the Software without restriction, including without limitation the
 * rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
 * sell copies of the Software, and to permit persons to whom the Software is
 * furnished to do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in
 * all copies or substantial portions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
 * FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
 * IN THE SOFTWARE.
 *
 */

//! Interceptors providing client-side stream validation.

use crate::StatusCodeError;
use crate::StatusError;
use crate::client::CallOptions;
use crate::client::InvokeOnce;
use crate::client::RecvStream;
use crate::client::RequestHeaders;
use crate::client::ResponseStreamItem;
use crate::client::SendOptions;
use crate::client::SendStream;
use crate::client::Trailers;
use crate::client::boxed::BoxRecvStream;
use crate::client::boxed::BoxSendStream;
use crate::client::interceptor::Intercept;
use crate::client::load_balancing::CallOutcome;
use crate::client::load_balancing::CompletionCallback;
use crate::core::ConnectionInfo;
use crate::core::RecvMessage;
use crate::core::SendMessage;
use crate::core::StreamEnded;

/// An interceptor that wraps the underlying invoker's [`RecvStream`] in a
/// [`RecvStreamValidator`].
#[derive(Clone)]
pub struct ResponseValidator {
    unary: bool,
}

impl ResponseValidator {
    /// Creates an instance of a `ResponseValidator` that simply wraps all
    /// invocations' [`RecvStream`s](InvokeOnce::RecvStream) in a
    /// [`RecvStreamValidator`] with `unary` propagated to it.
    pub fn new(unary: bool) -> Self {
        Self { unary }
    }
}

impl<I: InvokeOnce> Intercept<I> for ResponseValidator {
    type SendStream = I::SendStream;
    type RecvStream = RecvStreamValidator<I::RecvStream>;

    async fn intercept(
        &self,
        headers: RequestHeaders,
        options: CallOptions,
        next: I,
    ) -> (Self::SendStream, Self::RecvStream) {
        let (tx, rx) = next.invoke_once(headers, options).await;
        (tx, RecvStreamValidator::new(rx, self.unary))
    }
}

/// Wraps a client's [`RecvStream`] and performs protocol validation on it.
pub struct RecvStreamValidator<R> {
    recv_stream: R,
    state: RecvStreamState,
    unary: bool,
}

enum RecvStreamState {
    AwaitingHeaders,
    AwaitingMessagesOrTrailers,
    AwaitingTrailers,
    Done,
}

impl<R> RecvStreamValidator<R>
where
    R: RecvStream,
{
    /// Wraps `recv_stream` and performs protocol validation when it is
    /// accessed.
    ///
    /// If a protocol violation occurs, an error will be synthesized as
    /// [`Trailers`].  Any calls to the [`RecvStream::recv`] method beyond
    /// [`ResponseStreamItem::Trailers`] will not be propagated and will
    /// immediately return [`ResponseStreamItem::StreamClosed`].
    ///
    /// If `unary` is set, expects the server to send exactly one response
    /// message (after headers), or a trailers-only response.
    pub fn new(recv_stream: R, unary: bool) -> Self {
        Self {
            recv_stream,
            state: RecvStreamState::AwaitingHeaders,
            unary,
        }
    }

    /// Sets the state to Done and produces a synthesized trailer item
    /// containing the error message.
    fn error(&mut self, s: impl Into<String>) -> ResponseStreamItem {
        self.state = RecvStreamState::Done;
        ResponseStreamItem::Trailers(Trailers::new(Err(StatusError::new(
            StatusCodeError::Internal,
            s,
        ))))
    }
}

impl<R> RecvStream for RecvStreamValidator<R>
where
    R: RecvStream,
{
    async fn recv(&mut self, msg: &mut dyn RecvMessage) -> ResponseStreamItem {
        // Never call the underlying RecvStream if done.
        if matches!(self.state, RecvStreamState::Done) {
            return ResponseStreamItem::StreamClosed;
        }

        let item = self.recv_stream.recv(msg).await;

        match item {
            ResponseStreamItem::Headers(_) => {
                if matches!(self.state, RecvStreamState::AwaitingHeaders) {
                    self.state = RecvStreamState::AwaitingMessagesOrTrailers;
                    item
                } else {
                    self.error("stream received multiple headers")
                }
            }
            ResponseStreamItem::Message => {
                if matches!(self.state, RecvStreamState::AwaitingMessagesOrTrailers) {
                    if self.unary {
                        self.state = RecvStreamState::AwaitingTrailers;
                    }
                    item
                } else if matches!(self.state, RecvStreamState::AwaitingTrailers) {
                    self.error("unary stream received multiple messages")
                } else {
                    self.error("stream received messages without headers")
                }
            }
            ResponseStreamItem::Trailers(t) => {
                if self.unary
                    && !matches!(self.state, RecvStreamState::AwaitingTrailers)
                    && t.status().is_ok()
                {
                    return self.error("unary stream received zero messages");
                }
                // Always return a trailers result immediately - it is valid any
                // time but sets the stream's state to Done.
                self.state = RecvStreamState::Done;
                ResponseStreamItem::Trailers(t)
            }
            ResponseStreamItem::StreamClosed => {
                // Trailers were never received or we would be Done.
                self.error("stream ended without trailers")
            }
        }
    }
}

struct NopSendStream;

impl SendStream for NopSendStream {
    async fn send(
        &mut self,
        msg: &dyn SendMessage,
        options: SendOptions,
    ) -> Result<(), StreamEnded> {
        Err(StreamEnded)
    }
}

pub(crate) struct FailingRecvStream {
    status: Option<StatusError>,
    connection_info: Option<ConnectionInfo>,
}

impl RecvStream for FailingRecvStream {
    async fn recv(&mut self, msg: &mut dyn RecvMessage) -> ResponseStreamItem {
        match self.status.take() {
            Some(status) => ResponseStreamItem::Trailers(
                Trailers::new(Err(status)).with_connection_info(self.connection_info.take()),
            ),
            None => ResponseStreamItem::StreamClosed,
        }
    }
}

impl FailingRecvStream {
    pub(crate) fn new_stream_pair(
        status: StatusError,
        connection_info: Option<ConnectionInfo>,
    ) -> (BoxSendStream, BoxRecvStream) {
        (
            BoxSendStream::new(NopSendStream),
            BoxRecvStream::new(Self {
                status: Some(status),
                connection_info,
            }),
        )
    }
}

/// Wraps a client's [`RecvStream`] and invokes an LB policy's
/// [`CompletionCallback`] (from [`Pick::on_complete`]) exactly once when the
/// RPC completes.
///
/// The RPC is considered complete when trailers are received, in which case
/// the callback receives the trailers' status and metadata. If the stream is
/// closed without trailers, or dropped before completing (e.g. the RPC was
/// cancelled or abandoned by the application), the callback receives an error
/// status and no trailing metadata.
///
/// Note that an application that drops the stream after reading its last
/// message but before reading trailers is reported as `CANCELLED`, so LB
/// policies (e.g. for LRS load reports) count such RPCs as failed. This
/// matches gRPC C-core, where the call is likewise cancelled if the
/// application stops before receiving the status.
///
/// [`Pick::on_complete`]: crate::client::load_balancing::Pick::on_complete
pub(crate) struct CompletionRecvStream<R> {
    recv_stream: R,
    on_complete: Option<CompletionCallback>,
}

impl<R> CompletionRecvStream<R> {
    pub(crate) fn new(recv_stream: R, on_complete: CompletionCallback) -> Self {
        Self {
            recv_stream,
            on_complete: Some(on_complete),
        }
    }

    fn complete(&mut self, outcome: CallOutcome<'_>) {
        if let Some(on_complete) = self.on_complete.take() {
            on_complete(&outcome);
        }
    }

    fn complete_with_error(&mut self, code: StatusCodeError, message: &str) {
        if self.on_complete.is_some() {
            let status = Err(StatusError::new(code, message));
            self.complete(CallOutcome::new(&status));
        }
    }
}

impl<R> RecvStream for CompletionRecvStream<R>
where
    R: RecvStream,
{
    async fn recv(&mut self, msg: &mut dyn RecvMessage) -> ResponseStreamItem {
        let item = self.recv_stream.recv(msg).await;
        match &item {
            ResponseStreamItem::Trailers(trailers) => self.complete(
                CallOutcome::new(trailers.status()).with_trailing_metadata(trailers.metadata()),
            ),
            ResponseStreamItem::StreamClosed
            | ResponseStreamItem::Headers(_)
            | ResponseStreamItem::Message => {}
        }
        item
    }
}

impl<R> Drop for CompletionRecvStream<R> {
    fn drop(&mut self) {
        self.complete_with_error(
            StatusCodeError::Cancelled,
            "RPC abandoned before completion",
        );
    }
}

#[cfg(test)]
mod test {
    use std::mem::discriminant;
    use std::vec;

    use super::
```

### Core Architecture Module: `grpc/src/core/address.rs`
```
/*
 *
 * Copyright 2026 gRPC authors.
 *
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this software and associated documentation files (the "Software"), to
 * deal in the Software without restriction, including without limitation the
 * rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
 * sell copies of the Software, and to permit persons to whom the Software is
 * furnished to do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in
 * all copies or substantial portions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
 * FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
 * IN THE SOFTWARE.
 *
 */

use std::any::Any;
use std::any::TypeId;
use std::fmt;
use std::hash::Hash;
use std::hash::Hasher;
use std::io;
use std::net::SocketAddr;
use std::path::Path;
use std::path::PathBuf;
use std::sync::Arc;

use http::HeaderValue;

mod sealed {
    use std::any::Any;
    use std::any::TypeId;
    use std::hash::Hash;
    use std::hash::Hasher;

    #[diagnostic::on_unimplemented(
        message = "`{Self}` must implement `PartialEq`, `Eq`, and `Hash` to be an `Address`",
        label = "add `#[derive(PartialEq, Eq, Hash)]` to `{Self}`"
    )]
    pub trait DynEqHash: Any {
        fn dyn_eq(&self, other: &dyn Any) -> bool;
        fn dyn_hash(&self, state: &mut dyn Hasher);
    }

    impl<T: Eq + Hash + Any> DynEqHash for T {
        fn dyn_eq(&self, other: &dyn Any) -> bool {
            other.downcast_ref::<Self>() == Some(self)
        }

        fn dyn_hash(&self, mut state: &mut dyn Hasher) {
            TypeId::of::<Self>().hash(&mut state);
            self.hash(&mut state);
        }
    }
}

/// A network address used across gRPC clients, servers, listeners, and
/// [`ConnectionInfo`](super::ConnectionInfo).
///
/// Implementations must be `PartialEq + Eq + Hash` (typically derived), which
/// gives every [`ArcAddress`] structural equality and hashing.  Two addresses
/// of different concrete types never compare equal.  All implementations also
/// provide a human-readable representation via [`Display`](fmt::Display).
///
/// Addresses are passed around type-erased as [`ArcAddress`]; use
/// [`ArcAddress::downcast_ref`] to access the concrete type.
///
/// On the client, the concrete type of an address selects the transport used
/// to connect to it.
pub trait Address: sealed::DynEqHash + fmt::Debug + fmt::Display + Send + Sync + 'static {}

impl PartialEq for dyn Address + '_ {
    fn eq(&self, other: &Self) -> bool {
        self.dyn_eq(other)
    }
}

impl Eq for dyn Address + '_ {}

impl Hash for dyn Address + '_ {
    fn hash<H: Hasher>(&self, state: &mut H) {
        self.dyn_hash(state);
    }
}

// ---------------------------------------------------------------------------
// ArcAddress
// ---------------------------------------------------------------------------

/// A type-erased, cheaply cloneable [`Address`].
///
/// `ArcAddress` implements `Eq` and `Hash` by delegating to the underlying
/// address, so it may be used directly as a map key.  `Debug` and `Display`
/// are also delegated to the underlying address.
#[derive(Clone)]
pub struct ArcAddress(Arc<dyn Address>);

impl ArcAddress {
    /// Wraps `address` in an `ArcAddress`.
    pub fn new(address: impl Address) -> Self {
        Self(Arc::new(address))
    }

    /// Converts a shared `address` into an `ArcAddress` without allocating.
    pub fn from_arc(address: Arc<dyn Address>) -> Self {
        Self(address)
    }

    /// Returns a reference to the underlying address if its concrete type is
    /// `T`.
    pub fn downcast_ref<T: Address>(&self) -> Option<&T> {
        (&*self.0 as &dyn Any).downcast_ref()
    }

    /// Returns the [`TypeId`] of the underlying address's concrete type.
    pub(crate) fn address_type_id(&self) -> TypeId {
        (&*self.0 as &dyn Any).type_id()
    }
}

impl<T: Address> From<T> for ArcAddress {
    fn from(address: T) -> Self {
        Self::new(address)
    }
}

impl From<Arc<dyn Address>> for ArcAddress {
    fn from(address: Arc<dyn Address>) -> Self {
        Self::from_arc(address)
    }
}

impl AsRef<dyn Address> for ArcAddress {
    fn as_ref(&self) -> &dyn Address {
        &*self.0
    }
}

// `PartialEq` can't be derived for a field of type `Arc<dyn Trait>`
// (rust-lang/rust#31740), and deriving only `Hash` would trigger
// `clippy::derived_hash_with_manual_eq`.
impl PartialEq for ArcAddress {
    fn eq(&self, other: &Self) -> bool {
        *self.0 == *other.0
    }
}

impl Eq for ArcAddress {}

impl Hash for ArcAddress {
    fn hash<H: Hasher>(&self, state: &mut H) {
        self.0.hash(state);
    }
}

impl fmt::Debug for ArcAddress {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        fmt::Debug::fmt(&*self.0, f)
    }
}

impl fmt::Display for ArcAddress {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        fmt::Display::fmt(&*self.0, f)
    }
}

// ---------------------------------------------------------------------------
// TcpAddress
// ---------------------------------------------------------------------------

/// A TCP/IP network address wrapping [`std::net::SocketAddr`].
///
/// `Display`-formats as `<ip>:<port>` (e.g. `127.0.0.1:8080` or `[::1]:443`)
/// and `Debug`-formats as `TcpAddress(<ip>:<port>)`.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct TcpAddress(SocketAddr);

impl TcpAddress {
    /// Creates a new `TcpAddress` from a [`SocketAddr`].
    pub const fn new(addr: SocketAddr) -> Self {
        Self(addr)
    }

    /// Returns the underlying [`SocketAddr`].
    pub const fn socket_addr(&self) -> SocketAddr {
        self.0
    }
}

impl From<SocketAddr> for TcpAddress {
    fn from(addr: SocketAddr) -> Self {
        Self(addr)
    }
}

impl From<TcpAddress> for SocketAddr {
    fn from(addr: TcpAddress) -> Self {
        addr.0
    }
}

impl fmt::Display for TcpAddress {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{}", self.0)
    }
}

impl Address for TcpAddress {}

// ---------------------------------------------------------------------------
// UnixAddress
// ---------------------------------------------------------------------------

/// A Unix domain socket address.
///
/// Represents a filesystem pathname socket (e.g. `/tmp/grpc.sock`), a
/// Linux/Android abstract namespace socket, or an unnamed socket (such as an
/// unbound client peer).
///
/// `UnixAddress` is available on all platforms so that addresses can be
/// created, compared, and inspected portably.  However, connecting to and
/// listening on Unix domain sockets is currently only supported on Unix
/// platforms, and abstract namespace sockets only on Linux and Android.
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct UnixAddress {
    kind: UnixAddressKind,
}

#[derive(Debug, Clone, PartialEq, Eq, Hash)]
enum UnixAddressKind {
    Pathname(PathBuf),
    Abstract(Vec<u8>),
    Unnamed,
}

impl UnixAddress {
    /// Creates a pathname Unix domain socket address.
    ///
    /// Returns [`InvalidInput`](io::ErrorKind::InvalidInput) if `path` contains
    /// a NUL byte.  Use [`from_abstract_name`](Self::from_abstract_name)
    /// instead for abstract sockets.
    pub fn from_pathname(path: impl Into<PathBuf>) -> io::Result<Self> {
        let path = path.into();
        if path.as_os_str().as_encoded_bytes().contains(&0) {
            return Err(io::Error::new(
                io::ErrorKind::InvalidInput,
                "Unix socket paths must not contain NUL bytes",
            ));
        }
        Ok(Self {
            kind: UnixAddressKind::Pathname(path),
        })
    }

    /// Creates an abstract namespace Unix domain socket address (without a
    /// leading NUL byte).
    pub fn from_abstract_name(name: impl Into<Vec<u8>>) -> Self {
        Self {
            kind: UnixAddressKind::Abstract(name.into()),
        }
    }

    /// Creates an unnamed Unix domain socket address.
    pub fn unnamed() -> Self {
        Self {
            kind: UnixAddressKind::Unnamed,
        }
    }

    /// Creates a `UnixAddress` from a [`std::os::unix::net::SocketAddr`].
    #[cfg(unix)]
    pub fn from_socket_addr(addr: &std::os::unix::net::SocketAddr) -> Self {
        if let Some(path) = addr.as_pathname() {
            // Paths from the OS never contain NUL bytes.
            return Self {
                kind: UnixAddressKind::Pathname(path.to_path_buf()),
            };
        }
        #[cfg(any(target_os = "linux", target_os = "android"))]
        {
            #[cfg(target_os = "android")]
            use std::os::android::net::SocketAddrExt;
            #[cfg(target_os = "linux")]
            use std::os::linux::net::SocketAddrExt;
            if let Some(name) = addr.as_abstract_name() {
                return Self::from_abstract_name(name);
            }
        }
        Self::unnamed()
    }

    /// Returns the filesystem path if this is a pathname address.
    pub fn as_pathname(&self) -> Option<&Path> {
        match &self.kind {
            UnixAddressKind::Pathname(path) => Some(path.as_path()),
            _ => None,
        }
    }

    /// Returns the abstract socket name bytes (without a leading NUL byte) if
    /// this is an abstract namespace address.
    pub fn as_abstract_name(&self) -> Option<&[u8]> {
        match &self.kind {
            UnixAddressKind::Abstract(name) => Some(name.as_slice()),
            _ => None,
        }
    }

    /// Returns `true` if this is an
```

### Core Architecture Module: `grpc/src/core/downcast_compile_fail.rs`
```
/*
 *
 * Copyright 2026 gRPC authors.
 *
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this software and associated documentation files (the "Software"), to
 * deal in the Software without restriction, including without limitation the
 * rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
 * sell copies of the Software, and to permit persons to whom the Software is
 * furnished to do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in
 * all copies or substantial portions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
 * FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
 * IN THE SOFTWARE.
 *
 */

//! Doctests asserting soundness invariants of [`DowncastSlot`](super::DowncastSlot)
//! and message downcasting.  Only built when running doctests.
//!
//! These tests guard two things:
//! - `DowncastSlot<'s, 'b>` is invariant in `'b`.  That invariance is implicit
//!   (it comes from `&mut dyn ErasedSlot<'b>`), so a refactor could silently
//!   lose it without any ordinary test failing.
//! - Message implementations cannot shorten the lifetime of an invariant or
//!   mutably-borrowed stored view when filling a slot.
//!
//! A `compile_fail` test passes on *any* compile error, so each one differs
//! minimally from a counterpart in this baseline, which must compile.  (Error
//! codes are deliberately not pinned: rustdoc only checks them on nightly, and
//! the exact error may change between compiler versions.)
//!
//! ```
//! use std::sync::Mutex;
//! use bytes::Buf;
//! use grpc::core::{DowncastSlot, ViewKind, RecvMessage, SendMessage};
//!
//! // Counterpart of `_covariant_slot` and `_contravariant_slot`: passing a
//! // `DowncastSlot` through with the same `'b` compiles.
//! fn same_lifetime<'s, 'b>(slot: DowncastSlot<'s, 'b>) -> DowncastSlot<'s, 'b> {
//!     slot
//! }
//!
//! struct StringMut<'a>(&'a mut String);
//! struct StringMutType;
//! impl ViewKind for StringMutType {
//!     type View<'a> = StringMut<'a>;
//! }
//!
//! // Counterpart of `_mut_ref_to_stored_view`: a message that stores a view
//! // can offer a freshly reborrowed view of the same data.
//! struct StoredViewMsg<'a>(StringMut<'a>);
//! impl RecvMessage for StoredViewMsg<'_> {
//!     fn decode(&mut self, _: &mut dyn Buf) -> Result<(), String> {
//!         Ok(())
//!     }
//!     fn downcast_into<'b>(&'b mut self, slot: DowncastSlot<'_, 'b>) {
//!         slot.fill::<StringMutType>(StringMut(&mut *self.0.0));
//!     }
//! }
//!
//! // Counterpart of `_invariant_view`: an invariant view is fine when its
//! // lifetime does not need to be shortened.
//! struct MutexType;
//! impl ViewKind for MutexType {
//!     type View<'a> = &'a Mutex<String>;
//! }
//! struct MutexMsg(Mutex<String>);
//! impl SendMessage for MutexMsg {
//!     fn encode(&self) -> Result<Box<dyn Buf + Send + Sync>, String> {
//!         unimplemented!()
//!     }
//!     fn downcast_into<'b>(&'b self, slot: DowncastSlot<'_, 'b>) {
//!         slot.fill::<MutexType>(&self.0);
//!     }
//! }
//!
//! let mut s = String::from("x");
//! let mut m = StoredViewMsg(StringMut(&mut s));
//! let d: &mut dyn RecvMessage = &mut m;
//! d.downcast::<StringMutType>().unwrap().0.push('y');
//! assert_eq!(s, "xy");
//!
//! let m = MutexMsg(Mutex::new(String::from("x")));
//! let d: &dyn SendMessage = &m;
//! assert_eq!(*d.downcast::<MutexType>().unwrap().lock().unwrap(), "x");
//! ```

/// An implementation cannot hand out a mutable reference to its stored view
/// (`&'b mut StringMut<'a>`) as a shorter-lived `&'b mut StringMut<'b>`;
/// otherwise callers could store a short-lived view into the long-lived
/// message.  Compare `StoredViewMsg` in the baseline.
///
/// ```compile_fail
/// use bytes::Buf;
/// use grpc::core::{DowncastSlot, ViewKind, RecvMessage};
///
/// struct StringMut<'a>(&'a mut String);
/// struct SlotRefType;
/// impl ViewKind for SlotRefType {
///     type View<'a> = &'a mut StringMut<'a>;
/// }
///
/// struct StoredViewMsg<'a>(StringMut<'a>);
/// impl RecvMessage for StoredViewMsg<'_> {
///     fn decode(&mut self, _: &mut dyn Buf) -> Result<(), String> {
///         unimplemented!()
///     }
///     fn downcast_into<'b>(&'b mut self, slot: DowncastSlot<'_, 'b>) {
///         slot.fill::<SlotRefType>(&mut self.0);
///     }
/// }
/// ```
fn _mut_ref_to_stored_view() {}

/// An implementation cannot shorten the lifetime of an invariant view, since
/// callers could then store short-lived data in it.  Compare `MutexMsg` in the
/// baseline.
///
/// ```compile_fail
/// use std::sync::Mutex;
/// use bytes::Buf;
/// use grpc::core::{DowncastSlot, ViewKind, SendMessage};
///
/// struct MutexType;
/// impl ViewKind for MutexType {
///     type View<'a> = &'a Mutex<&'a str>;
/// }
/// struct MutexMsg<'a>(Mutex<&'a str>);
/// impl SendMessage for MutexMsg<'_> {
///     fn encode(&self) -> Result<Box<dyn Buf + Send + Sync>, String> {
///         unimplemented!()
///     }
///     fn downcast_into<'b>(&'b self, slot: DowncastSlot<'_, 'b>) {
///         slot.fill::<MutexType>(&self.0);
///     }
/// }
/// ```
fn _invariant_view() {}

/// `DowncastSlot<'s, 'b>` must not be covariant in `'b`: shortening `'b` would
/// let `downcast_into` fill a long-lived slot with a view borrowing a stack
/// local, producing a dangling reference in the caller.  Compare
/// `same_lifetime` in the baseline.
///
/// ```compile_fail
/// use grpc::core::DowncastSlot;
///
/// fn coerce_covariant<'s, 'long: 'short, 'short>(
///     slot: DowncastSlot<'s, 'long>,
/// ) -> DowncastSlot<'s, 'short> {
///     slot
/// }
/// ```
fn _covariant_slot() {}

/// `DowncastSlot<'s, 'b>` must not be contravariant in `'b`: lengthening `'b`
/// would let `downcast_into` fill a short-lived slot with a contravariant
/// `View<'static>` (e.g. `fn(&'static str)`), which the caller would receive
/// as `View<'b>` and could call with a non-`'static` borrow.  Compare
/// `same_lifetime` in the baseline.
///
/// ```compile_fail
/// use grpc::core::DowncastSlot;
///
/// fn coerce_contravariant<'s, 'long: 'short, 'short>(
///     slot: DowncastSlot<'s, 'short>,
/// ) -> DowncastSlot<'s, 'long> {
///     slot
/// }
/// ```
fn _contravariant_slot() {}

```

### Core Architecture Module: `grpc/src/core/mod.rs`
```
/*
 *
 * Copyright 2026 gRPC authors.
 *
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this software and associated documentation files (the "Software"), to
 * deal in the Software without restriction, including without limitation the
 * rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
 * sell copies of the Software, and to permit persons to whom the Software is
 * furnished to do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in
 * all copies or substantial portions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
 * FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
 * IN THE SOFTWARE.
 *
 */

//! Core gRPC types common to clients and servers.
//!
//! This module provides the fundamental types used in gRPC communication, such
//! as message traits.
//!
//! Most applications should not need to use these types directly, as they are
//! typically used by generated code.  However, they may be necessary when
//! implementing custom interceptors or advanced features.
//!
//! # Key Concepts
//!
//! - **[`Address`]:** Trait representing network addresses (with built-in
//!   [`TcpAddress`] and [`UnixAddress`]), passed around type-erased as
//!   [`ArcAddress`].
//! - **[`ConnectionInfo`]:** Local/remote addresses and security info for an
//!   established connection.
//! - **[`SendMessage`] / [`RecvMessage`]:** Traits for encoding and decoding
//!   messages.
//! - **[`StreamEnded`]:** Returned when sending on a stream that has ended.
//! - **[`StreamError`]:** Returned when receiving on a server stream that
//!   terminated early.

mod address;

use std::any::TypeId;
use std::fmt::Display;
use std::fmt::Formatter;
use std::fmt::Result as FmtResult;

use bytes::Buf;

use crate::credentials::SecurityInfo;
pub use address::Address;
pub use address::ArcAddress;
pub(crate) use address::HttpProxyAddress;
pub(crate) use address::ProxyOptions;
pub use address::TcpAddress;
pub use address::UnixAddress;

/// Represents a message sent by either a client or a server.
pub trait SendMessage: Send + Sync {
    /// Encodes the message (`self`) as binary data.
    fn encode(&self) -> Result<Box<dyn Buf + Send + Sync>, String>;

    /// Not intended to be called directly; call `downcast` on a `&dyn
    /// SendMessage` instead.  Codecs implement this to make their messages
    /// downcastable.
    ///
    /// Implementations call [`slot.fill::<T>(view)`](DowncastSlot::fill) with
    /// the [`ViewKind`] `T` they support, where `view` is borrowed from
    /// `self`.  The default implementation does nothing, meaning the message
    /// cannot be downcast.
    fn downcast_into<'b>(&'b self, slot: DowncastSlot<'_, 'b>) {
        let _ = slot;
    }
}

/// Represents a message received by either a client or a server.
pub trait RecvMessage: Send + Sync {
    /// Decodes `data` into `self`.
    fn decode(&mut self, data: &mut dyn Buf) -> Result<(), String>;

    /// Not intended to be called directly; call `downcast` on a `&mut dyn
    /// RecvMessage` instead.  Codecs implement this to make their messages
    /// downcastable.
    ///
    /// Implementations call [`slot.fill::<T>(view)`](DowncastSlot::fill) with
    /// the [`ViewKind`] `T` they support, where `view` is mutably borrowed
    /// from `self`.  The default implementation does nothing, meaning the
    /// message cannot be downcast.
    fn downcast_into<'b>(&'b mut self, slot: DowncastSlot<'_, 'b>) {
        let _ = slot;
    }
}

/// The error returned by stream send operations when the stream has ended.
///
/// This error carries no details.  On the client, the RPC's final status, which
/// explains why the stream ended, is reported separately on the
/// [`RecvStream`](crate::client::RecvStream).  On the server, the stream may
/// have been cancelled by the client, reached its deadline, or encountered an
/// I/O error.
#[derive(Debug, Clone, Copy, Default, PartialEq, Eq, Hash)]
pub struct StreamEnded;

impl Display for StreamEnded {
    fn fmt(&self, f: &mut Formatter<'_>) -> FmtResult {
        f.write_str("stream ended")
    }
}

impl std::error::Error for StreamEnded {}

/// The error returned by server stream receive operations when the RPC
/// terminated before the client closed its sending side of the stream.
///
/// This error carries no details.  Scenarios that could result in this error
/// include: the client cancelled the RPC, the deadline expired, an I/O error
/// occurred, or the server handler sent the trailers.
#[derive(Debug, Clone, Copy, Default, PartialEq, Eq, Hash)]
pub struct StreamError;

impl Display for StreamError {
    fn fmt(&self, f: &mut Formatter<'_>) -> FmtResult {
        f.write_str("stream terminated before client finished sending")
    }
}

impl std::error::Error for StreamError {}

/// Names a kind of message view that a [`SendMessage`] or [`RecvMessage`] can
/// be downcast to, e.g. by interceptors.
///
/// The implementing type is a `'static` marker that is never instantiated; it
/// only identifies the view type.  The view itself, [`View`](Self::View),
/// may borrow from the message, so it is parameterized by a lifetime.  For
/// example, a marker for protobuf message `M` might use `M::View<'a>` as its
/// `View<'a>`.
///
/// Markers are compared by their own [`TypeId`], so only the crate that
/// defines a marker can decide what it downcasts to.
pub trait ViewKind: 'static {
    /// The view type produced by downcasting, borrowed for `'a`.
    type View<'a>;
}

/// A destination for a downcast view, passed to [`SendMessage::downcast_into`]
/// and [`RecvMessage::downcast_into`].
///
/// The slot was created for exactly one [`ViewKind`] chosen by the caller.
/// Implementations provide views via [`fill`](Self::fill); non-matching
/// `ViewKind`s are ignored.
///
/// `'b` is the lifetime of the borrow of the message being downcast; views
/// passed to `fill` must be valid for at least that long.  `'s` is the lifetime
/// of the slot itself.
pub struct DowncastSlot<'s, 'b>(&'s mut dyn ErasedSlot<'b>);

/// The storage behind a [`DowncastSlot`] for marker type `T`.
struct TaggedSlot<'b, T: ViewKind>(Option<T::View<'b>>);

/// Erases `T` from a [`TaggedSlot`] so that [`DowncastSlot`] (and therefore
/// `downcast_into`) need not be generic.  Trait objects are invariant in their
/// lifetime parameters, so `'b` cannot change after erasure.
///
/// This trait is private and `TaggedSlot` is its only implementation, which
/// `DowncastSlot::fill` relies on for soundness.
trait ErasedSlot<'b> {
    /// Returns the `TypeId` of the marker type `T` of the `TaggedSlot`.
    fn marker_type_id(&self) -> TypeId;
}

impl<'b, T: ViewKind> ErasedSlot<'b> for TaggedSlot<'b, T> {
    fn marker_type_id(&self) -> TypeId {
        TypeId::of::<T>()
    }
}

impl<'b> DowncastSlot<'_, 'b> {
    /// Returns true if this slot is requesting a view of type `T`.
    //
    // Not public for now; it would only be needed to allow multiple view types
    // from one message, since a mutable view borrows `self` for `'b` and so
    // only one can be constructed.  Making it public later is non-breaking.
    fn is<T: ViewKind>(&self) -> bool {
        self.0.marker_type_id() == TypeId::of::<T>()
    }

    /// Provides `view` as the result of the downcast if this slot is
    /// requesting a view of type `T`; otherwise does nothing.
    pub fn fill<T: ViewKind>(self, view: T::View<'b>) {
        if self.is::<T>() {
            let erased: *mut dyn ErasedSlot<'b> = self.0;
            // SAFETY: `ErasedSlot` is private and only implemented by
            // `TaggedSlot<'b, U>`, whose `marker_type_id` is
            // `TypeId::of::<U>()`.  `is::<T>()` passed, so `U == T`, and
            // `DowncastSlot` is invariant in `'b`, so the pointee is a
            // `TaggedSlot<'b, T>`.
            let slot = unsafe { &mut *(erased as *mut TaggedSlot<'b, T>) };
            slot.0 = Some(view);
        }
    }
}

impl std::fmt::Debug for DowncastSlot<'_, '_> {
    fn fmt(&self, f: &mut Formatter<'_>) -> FmtResult {
        f.debug_struct("DowncastSlot").finish_non_exhaustive()
    }
}

impl dyn SendMessage + '_ {
    /// Returns a view of this message as `T::View`, if it supports `T`.
    pub fn downcast<T: ViewKind>(&self) -> Option<T::View<'_>> {
        let mut slot = TaggedSlot::<T>(None);
        self.downcast_into(DowncastSlot(&mut slot));
        slot.0
    }
}

impl dyn RecvMessage + '_ {
    /// Returns a view of this message as `T::View`, if it supports `T`.
    ///
    /// The message is mutably borrowed for as long as the view lives, so `T`
    /// may provide a mutable view (for example, a protobuf `Mut`).
    pub fn downcast<T: ViewKind>(&mut self) -> Option<T::View<'_>> {
        let mut slot = TaggedSlot::<T>(None);
        self.downcast_into(DowncastSlot(&mut slot));
        slot.0
    }
}

#[cfg(test)]
mod downcast_tests;

#[cfg(doctest)]
mod downcast_compile_fail;

/// Information about the connection to the RPC's peer (from the client/server
/// pair).
#[derive(Debug, Clone)]
pub struct ConnectionInfo {
    local_address: ArcAddress,
    remote_address: ArcAddress,
    security_info: SecurityInfo,
}

impl ConnectionInfo {
    /// Constructs a new instance with the given fields.
    pub fn new(
        local_address: ArcAddress,
        remote_address: ArcAddress,
        security_info: SecurityInfo,
    ) -> Self {
        Self {
            local_address,
            remote_address,
            security_info,
        }
    }

    /// Returns the co
```

### Core Architecture Module: `tonic-xds/src/client/loadbalance/channel_state.rs`
```
/*
 *
 * Copyright 2025 gRPC authors.
 *
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this software and associated documentation files (the "Software"), to
 * deal in the Software without restriction, including without limitation the
 * rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
 * sell copies of the Software, and to permit persons to whom the Software is
 * furnished to do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in
 * all copies or substantial portions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
 * FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
 * IN THE SOFTWARE.
 *
 */

//! Type-state wrappers for endpoint channel lifecycle management.
//!
//! Each state is a separate struct, and transitions consume the old state (move semantics).
//! This prevents using a channel in an invalid state at compile time.
//!
//! ```text
//!                +-----------+
//!                |           |
//!                v           |
//! Idle --> Connecting --> Ready <--+--> Ejected
//!                ^                       |
//!                |                       |
//!                +-----------------------+
//! ```
//!
//! State changes are all one-shot. [`ConnectingChannel`] and [`EjectedChannel`] are
//! [`Future`]. The caller (typically a pool) uses [`KeyedFutures`] to
//! manage multiple in-flight state changes and handle cancellation by key.
//!
//! The state types hold the raw service `S` directly. In-flight tracking and
//! load reporting are the inner service's concern (see
//! [`EndpointChannel`](crate::client::endpoint::EndpointChannel)).
//!
//! [`KeyedFutures`]: crate::client::loadbalance::keyed_futures::KeyedFutures

use std::future::Future;
use std::pin::Pin;
use std::sync::Arc;
use std::sync::atomic::{AtomicU32, AtomicU64, Ordering};
use std::task::{Context, Poll};
use std::time::{Duration, Instant};

use pin_project_lite::pin_project;
use tower::Service;
use tower::load::Load;

use crate::client::endpoint::{Connector, EndpointAddress, XdsEndpoint};
use crate::client::loadbalance::outlier_detection::OutlierStatsRegistry;
use crate::common::async_util::BoxFuture;

// ---------------------------------------------------------------------------
// EndpointCounters / OutlierChannelState
// ---------------------------------------------------------------------------

/// Lock-free success/failure counter for one endpoint. Records RPC
/// outcomes from the data path; the outlier-detection actor reads and
/// resets between intervals.
#[derive(Debug, Default)]
pub(crate) struct EndpointCounters {
    success: AtomicU64,
    failure: AtomicU64,
}

impl EndpointCounters {
    pub(crate) fn record_success(&self) {
        self.success.fetch_add(1, Ordering::Relaxed);
    }

    pub(crate) fn record_failure(&self) {
        self.failure.fetch_add(1, Ordering::Relaxed);
    }

    /// Read and zero both counters. The two swaps are not atomic against
    /// each other; bias from in-flight RPCs is bounded and well below
    /// the precision of the failure-percentage threshold.
    pub(crate) fn snapshot_and_reset(&self) -> (u64, u64) {
        let s = self.success.swap(0, Ordering::Relaxed);
        let f = self.failure.swap(0, Ordering::Relaxed);
        (s, f)
    }
}

/// Per-channel outlier-detection state, shared via `Arc` between the
/// data path (per-RPC outcome recording + threshold-based ejection)
/// and the housekeeping actor.
///
/// Ejection state is encoded in [`Self::ejected_at_nanos`]: zero means
/// not ejected, non-zero is the nanos-since-epoch of the ejection's
/// start. [`Self::try_eject`] / [`Self::try_uneject`] use CAS so callers
/// can update registry-level counters exactly once per transition.
#[derive(Debug)]
pub(crate) struct OutlierChannelState {
    addr: EndpointAddress,
    counters: EndpointCounters,
    /// Bumped on each ejection; decremented (saturating) on each
    /// healthy interval.
    ejection_multiplier: AtomicU32,
    /// `0` when not ejected; otherwise nanos since [`Self::epoch`] of
    /// the current ejection's start.
    ejected_at_nanos: AtomicU64,
    /// Origin for `ejected_at_nanos`. Set at construction.
    epoch: Instant,
}

impl OutlierChannelState {
    pub(crate) fn new(addr: EndpointAddress) -> Self {
        Self {
            addr,
            counters: EndpointCounters::default(),
            ejection_multiplier: AtomicU32::new(0),
            ejected_at_nanos: AtomicU64::new(0),
            epoch: Instant::now(),
        }
    }

    /// Endpoint address this state belongs to.
    pub(crate) fn addr(&self) -> &EndpointAddress {
        &self.addr
    }

    pub(crate) fn record_success(&self) {
        self.counters.record_success();
    }

    pub(crate) fn record_failure(&self) {
        self.counters.record_failure();
    }

    /// Per-RPC entry point. Bumps the success or failure counter
    /// depending on the RPC's outcome. Ejection decisions are deferred
    /// to the next sweep (gRFC A50 §6).
    pub(crate) fn record_outcome(&self, success: bool) {
        if success {
            self.record_success();
        } else {
            self.record_failure();
        }
    }

    /// Returns `(success, failure)` without resetting. The two reads
    /// are not atomic together; bias is bounded by in-flight RPCs.
    pub(crate) fn counters(&self) -> (u64, u64) {
        let s = self.counters.success.load(Ordering::Relaxed);
        let f = self.counters.failure.load(Ordering::Relaxed);
        (s, f)
    }

    /// Read and zero the counters. Returns `(success, failure)`.
    pub(crate) fn snapshot_and_reset(&self) -> (u64, u64) {
        self.counters.snapshot_and_reset()
    }

    /// Atomically mark this channel as ejected starting at `now`.
    /// Returns `true` on the not-ejected → ejected transition and
    /// bumps the multiplier; `false` if already ejected.
    pub(crate) fn try_eject(&self, now: Instant) -> bool {
        let nanos = now
            .saturating_duration_since(self.epoch)
            .as_nanos()
            .min(u64::MAX as u128) as u64;
        // 0 means "not ejected"; use 1 as a sentinel if the channel
        // was created at exactly `now`.
        let stamp = nanos.max(1);
        if self
            .ejected_at_nanos
            .compare_exchange(0, stamp, Ordering::AcqRel, Ordering::Relaxed)
            .is_err()
        {
            return false;
        }
        self.ejection_multiplier.fetch_add(1, Ordering::Relaxed);
        true
    }

    /// Atomically clear the ejection. Returns `true` on the
    /// ejected → not-ejected transition.
    pub(crate) fn try_uneject(&self) -> bool {
        self.ejected_at_nanos.swap(0, Ordering::AcqRel) != 0
    }

    /// Current ejection state.
    pub(crate) fn is_ejected(&self) -> bool {
        self.ejected_at_nanos.load(Ordering::Acquire) != 0
    }

    /// Returns the elapsed time since this channel was ejected, or
    /// `None` if it is not currently ejected.
    pub(crate) fn ejected_duration(&self, now: Instant) -> Option<Duration> {
        let nanos = self.ejected_at_nanos.load(Ordering::Relaxed);
        if nanos == 0 {
            return None;
        }
        let ejected_at = self.epoch + Duration::from_nanos(nanos);
        Some(now.saturating_duration_since(ejected_at))
    }

    /// Current ejection multiplier.
    pub(crate) fn ejection_multiplier(&self) -> u32 {
        self.ejection_multiplier.load(Ordering::Relaxed)
    }

    /// Decrement the multiplier, saturating at zero. Atomic against
    /// concurrent `try_eject` and other decrements.
    pub(crate) fn decrement_multiplier(&self) {
        // TODO: Switch to `try_update` and remove this allow once MSRV >= 1.95.
        #[allow(deprecated)]
        let _ = self
            .ejection_multiplier
            .fetch_update(Ordering::Relaxed, Ordering::Relaxed, |v| {
                if v > 0 { Some(v - 1) } else { None }
            });
    }

    /// Clear the multiplier. Only meant for the sweep task, which is the sole
    /// writer that raises it, so the plain store can't lose an ejection.
    pub(crate) fn reset_multiplier(&self) {
        self.ejection_multiplier.store(0, Ordering::Relaxed);
    }

    /// Test-only multiplier setter for driving housekeeping without
    /// going through `try_eject`.
    #[cfg(test)]
    pub(crate) fn set_ejection_multiplier(&self, value: u32) {
        self.ejection_multiplier.store(value, Ordering::Relaxed);
    }
}

/// Configuration for an ejected channel.
#[derive(Debug, Clone)]
pub(crate) struct EjectionConfig {
    /// How long the channel is ejected before it can return to service.
    pub timeout: Duration,
    /// Whether the channel needs a fresh connection after ejection expires (e.g. after consecutive timeouts).
    pub needs_reconnect: bool,
}

/// Result of an ejection expiring.
pub(crate) enum UnejectedChannel<S> {
    /// Cooldown elapsed; the original connection is reused with its
    /// outlier state reattached.
    Ready(ReadyChannel<S>),
    /// A fresh connection has been started.
    Connecting(ConnectingChannel<S>),
}

// ---------------------------------------------------------------------------
// IdleChannel
// ---------------------------------------------------------------------------

/// An idle channel that only stores its endpoint. It is the entry point for
/// starting a connection attempt.
pub(crate) struct IdleChannel {
    endpoint: Arc<XdsEndpoint>,
}

impl IdleChannel {
    #[cfg(test)]
  
```

### Core Architecture Module: `tonic-xds/src/common/async_util.rs`
```
/*
 *
 * Copyright 2025 gRPC authors.
 *
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this software and associated documentation files (the "Software"), to
 * deal in the Software without restriction, including without limitation the
 * rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
 * sell copies of the Software, and to permit persons to whom the Software is
 * furnished to do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in
 * all copies or substantial portions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
 * FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
 * IN THE SOFTWARE.
 *
 */

//! Utilities for async operations.

use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

use futures_core::Stream;
use tokio::sync::mpsc;
use tokio_stream::wrappers::ReceiverStream;

/// A pinned, boxed, `Send` future.
///
/// This is the boxed future type surfaced by the public transport (connector)
/// and load-balancing service interfaces (e.g. [`Connector::connect`]).
///
/// [`Connector::connect`]: crate::Connector::connect
pub type BoxFuture<T> = Pin<Box<dyn Future<Output = T> + Send + 'static>>;

/// A [`tokio::task::JoinHandle`] wrapper that aborts the task when dropped.
pub(crate) struct AbortOnDrop(pub(crate) tokio::task::JoinHandle<()>);

impl Drop for AbortOnDrop {
    fn drop(&mut self) {
        self.0.abort();
    }
}

/// A stream fed by a spawned producer task that the stream owns.
///
/// Dropping the stream aborts the producer.
pub(crate) struct TaskStream<T> {
    rx: ReceiverStream<T>,
    _task: AbortOnDrop,
}

impl<T> TaskStream<T> {
    /// Spawns `producer` with the sending half of a channel of `capacity`
    /// and returns the stream of what it sends.
    pub(crate) fn spawn<P, F>(capacity: usize, producer: P) -> Self
    where
        P: FnOnce(mpsc::Sender<T>) -> F,
        F: Future<Output = ()> + Send + 'static,
    {
        let (tx, rx) = mpsc::channel(capacity);
        let task = tokio::spawn(producer(tx));
        Self {
            rx: ReceiverStream::new(rx),
            _task: AbortOnDrop(task),
        }
    }
}

impl<T> Stream for TaskStream<T> {
    type Item = T;

    fn poll_next(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Option<T>> {
        Pin::new(&mut self.rx).poll_next(cx)
    }

    fn size_hint(&self) -> (usize, Option<usize>) {
        self.rx.size_hint()
    }
}

```

### Core Architecture Module: `tonic/benches-disabled/benchmarks/utils.rs`
```
/*
 *
 * Copyright 2025 gRPC authors.
 *
 * Permission is hereby granted, free of charge, to any person obtaining a copy
 * of this software and associated documentation files (the "Software"), to
 * deal in the Software without restriction, including without limitation the
 * rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
 * sell copies of the Software, and to permit persons to whom the Software is
 * furnished to do so, subject to the following conditions:
 *
 * The above copyright notice and this permission notice shall be included in
 * all copies or substantial portions of the Software.
 *
 * THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
 * IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
 * FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
 * AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
 * LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
 * FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS
 * IN THE SOFTWARE.
 *
 */

use rand::distributions::Alphanumeric;
use rand::{thread_rng, Rng};

pub fn generate_rnd_string(string_size: usize) -> Result<String, Box<dyn std::error::Error>> {
    let rand_name: String = thread_rng()
        .sample_iter(&Alphanumeric)
        .take(string_size)
        .collect();

    Ok(rand_name)
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3169** (2026-12-29): **grpc: fail RPCs instead of panicking on invalid channel targets**
  *Symptoms*: Contributes to: #2768  `ChannelBuilder::build()` panics if the target URI is invalid or no resolver is registered for its scheme. With RLS, the target of the out-of-band channel to the lookup service is part of the configuration sent by the control plane, so a bad config could panic the client. This PR avoids that: the channel is still created, but its RPCs fail with `UNAVAILABLE` and an error that names the target.  ## Behavior  - **Invalid targets:** The channel uses the existing `NopResolver` to report the error, as the built-in resolvers already do for targets they reject. It goes to `TRANSIENT_FAILURE` when it leaves idle. - **Wait-for-ready RPCs:** These also fail immediately, since the target can never work and they could otherwise hang forever. `NopResolver::new_with_err` now sets a config selector that fails every RPC. This also applies to targets rejected by the built-in resolvers, such as `unix://authority/path`, where these RPCs used to be queued. - **Targets without a scheme:** Targets such as `localhost:50051` used to panic and now fail RPCs. The `Channel::builder` docs said that they use `dns` by default, but this was never implemented, so I've removed that.  ## Alternatives considered  - **Return a `Result` from `build()`:** This reports the problem earlier, as Go does, but changes the API and makes every caller handle the error. C++ takes the same approach as this PR, returning a "lame" channel that fails all RPCs. 

- **Issue #3165** (2026-12-23): **grpc: add a ProducerSet to InternalSubchannel**
  *Symptoms*: InternalSubchannel now owns a ProducerSet and provides it as an attribute, so watches can find it.  State changes are passed to producers as the subchannel state changes.  Producers are provided an invoker with a weak subchannel reference to avoid a reference cycle.  The channel also creates a health checking service name watch (from service config), and gives each subchannel a receiver to use its producers.  It isn't updated by the channel yet, though.  ---  FYI, still to come is:  - Forward the service config's health check service name - The health producer implementation - The grpc-health crate implementing the proto stuff - The grpc-orca crate implementing the ORCA producer  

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

### Incident Patch 1: `43679483` (2026-12-29)
**Commit Message**: grpc: fail RPCs instead of panicking on invalid channel targets (#3169)

Contributes to: #2768

`ChannelBuilder::build()` panics if the target URI is invalid or no
resolver is registered for its scheme. With RLS, the target of the
out-of-band channel to the lookup service is part of the configuration
sent by the control plane, so a bad config could panic the client. This
PR avoids that: the channel is still created, but its RPCs fail with
`UNAVAILABLE` and an error that names the target.

## Behavior

- **Invalid targets:** The channel uses the existing `NopResolver` to
report the error, as the built-in resolvers already do for targets they
reject. It goes to `TRANSIENT_FAILURE` when it leaves idle.
- **Wait-for-ready RPCs:** These also fail immediately, since the target
can never work and they could otherwise hang forever.
`NopResolver::new_with_err` now sets a config selector that fails every
RPC. This also applies to targets rejected by the built-in resolvers,
such as `unix://authority/path`, where these RPCs used to be queued.
- **Targets without a scheme:** Targets such as `localhost:50051` used
to panic and now fail RPCs. The `Channel::builder` docs said that they
use `dns` b

**File**: `grpc/src/client/channel.rs` (modified, +153/-18)
```diff
@@ -26,7 +26,6 @@
 
 use core::panic;
 use std::error::Error;
-use std::str::FromStr;
 use std::sync::Arc;
 use std::time::Duration;
 use std::time::Instant;
@@ -73,6 +72,7 @@ use crate::client::load_balancing::subchannel::SubchannelState;
 use crate::client::load_balancing::subchannel_sharing::SubchannelSharing;
 use crate::client::load_balancing::{self};
 use crate::client::name_resolution::EndpointAddress;
+use crate::client::name_resolution::NopResolver;
 use crate::client::name_resolution::ResolverBuilder;
 use crate::client::name_resolution::ResolverUpdate;
 use crate::client::name_resolution::Target;
@@ -127,11 +127,9 @@ impl Channel {
     ///
     /// The [target name](https://github.com/grpc/grpc/blob/master/doc/naming.md)
     /// is a fully qualified, self contained URI defined by [rfc3986](https://datatracker.ietf.org/doc/html/rfc3986).
-    /// The target's scheme determines the name resolver used. If none is
-    /// detected the default name resolver ("dns") is used, unless overridden
-    /// by the user. Valid examples of target names include:
+    /// The target's scheme determines the name resolver used. Valid examples of
+    /// target names include:
     ///
-    /// "foo.googleapis.com:8080"
     /// "dns:///foo.googleapis.com:8080"
     /// "dns:///foo.googleapis.com"
     /// "dns:///10.0.0.213:8080"
@@ -140,6 +138,10 @@ impl Channel {
     /// "dns://8.8.8.8/foo.googleapis.com"
     /// "zookeeper://zk.example.com:9900/example_service"
     ///
+    /// If the target is not a valid URI, or no name resolver is registered for
+    /// its scheme, the channel is still created, but its RPCs fail with an
+    /// `UNAVAILABLE` status describing the problem.
+    ///
     /// Credentials must implement the [`ChannelCredentials`] trait.
     ///
     /// The runtime is used for all I/O, timers, and background tasks. Runtime
@@ -273,27 +275,25 @@ impl ChannelBuilder {
         // The design of PersistentChannel and how and where it is initialized
         // will be finalized with the 'Internal Channel Design' with
         // consideration for:
-        // - error handling (inc. always-failing resolvers due to invalid targets))
+        // - error handling
         // - testing (inc. credential and transport configuration)
 
-        // TODO(nathanielford): Return errors here instead of panicking.
-        let target = Target::from_str(self.target.as_str()).unwrap();
-        let resolver_builder = global_registry().get(target.scheme()).unwrap();
-        let resolver_builder = proxy_resolver::Builder::new_arc(resolver_builder);
+        let resolver_config = ResolverConfig::from_target(&self.target);
 
-        let authority = self
-            .authority
-            .unwrap_or_else(|| resolver_builder.default_authority(&target).to_owned());
+        let authority = self.authority.unwrap_or_else(|| match &resolver_config {
+            Ok(config) => config.builder.default_authority(&config.target),
+            // Never used: a channel without a resolver makes no connections.
+            Err(_) => String::new(),
+        });
         let security_opts = SecurityOpts {
             credentials: self.credentials,
             authority: Authority::from_host_port_str(&authority),
             handshake_info: ClientHandshakeInfo::default(),
         };
         let active_channel_builder = ActiveChannelBuilder {
-            target,
             security_opts,
             runtime: self.runtime.clone(),
-            resolver_builder,
+            resolver_config,
         };
         let persistent = PersistentChannel {
             idle: IdleManager::new(
@@ -388,15 +388,40 @@ impl Invoke for PersistentChannel {
     }
 }
 
+/// A channel's parsed target and the builder of the resolver that handles it.
+struct ResolverConfig {
+    target: Target,
+    builder: Arc<dyn ResolverBuilder>,
+}
+
+impl ResolverConfig {
+    /// Parses `target` and finds the resolver registered for its scheme.
+    fn from_target(target: &str) -> Result<Self, String> {
+        let parsed: Target = target
+            .parse()
+            .map_err(|err| format!("invalid target URI {target:?}: {err}"))?;
+        let builder = global_registry().get(parsed.scheme()).ok_or_else(|| {
+            format!(
+                "no resolver registered for scheme {:?} of target URI {target:?}",
+                parsed.scheme()
+            )
+        })?;
+        Ok(Self {
+            target: parsed,
+            builder: proxy_resolver::Builder::new_arc(builder),
+        })
+    }
+}
+
 /// Configuration used to build an [`ActiveChannel`] when exiting idle.
 struct ActiveChannelBuilder {
     // Configuration
-    target: Target,
     security_opts: SecurityOpts,
     runtime: GrpcRuntime,
 
     // Inferred Configuration
-    resolver_builder: Arc<dyn ResolverBuilder>,
+    /// If this is an error, the channel fails RPCs with it.
+    resolver_config: Result<ResolverConfig, String>,
 }
 
 impl ActiveStateBuilder fo
```

**File**: `grpc/src/client/name_resolution/mod.rs` (modified, +31/-6)
```diff
@@ -40,9 +40,14 @@ use percent_encoding::percent_decode_str;
 use percent_encoding::utf8_percent_encode;
 use url::Url;
 
+use crate::StatusCodeError;
+use crate::StatusError;
 use crate::attributes::AnyAttribute;
 use crate::attributes::Attributes;
 use crate::attributes::RawAttributes;
+use crate::client::name_resolution::config_selector::ConfigSelector;
+use crate::client::name_resolution::config_selector::RpcConfig;
+use crate::client::name_resolution::config_selector::SelectConfigOptions;
 use crate::client::service_config::ParseResult;
 use crate::client::service_config::ServiceConfig;
 use crate::core::ArcAddress;
@@ -442,7 +447,7 @@ impl Display for EndpointAddress {
 // A resolver that returns the same result every time its work method is called.
 // It can be used to return an error to the channel when a resolver fails to
 // build.
-struct NopResolver {
+pub(crate) struct NopResolver {
     pub update: Option<ResolverUpdate>,
 }
 
@@ -457,13 +462,17 @@ impl Resolver for NopResolver {
 }
 
 impl NopResolver {
-    fn new_with_err(err: String, options: ResolverOptions) -> Box<dyn Resolver> {
+    /// Returns a resolver that permanently fails with `err`. All RPCs fail,
+    /// including wait-for-ready ones, as waiting can't help.
+    pub(crate) fn new_with_err(err: String, options: ResolverOptions) -> Box<dyn Resolver> {
         options.work_scheduler.schedule_work();
+        let update = ResolverUpdate {
+            endpoints: Err(err.clone()),
+            ..Default::default()
+        }
+        .with_config_selector(Arc::new(FailingConfigSelector { error: err }));
         Box::new(NopResolver {
-            update: Some(ResolverUpdate {
-                endpoints: Err(err),
-                ..Default::default()
-            }),
+            update: Some(update),
         })
     }
 
@@ -481,6 +490,22 @@ impl NopResolver {
     }
 }
 
+/// Fails RPCs before the LB pick so even wait-for-ready calls fail when
+/// `NopResolver` reports a permanent error.
+#[derive(Debug)]
+struct FailingConfigSelector {
+    error: String,
+}
+
+impl ConfigSelector for FailingConfigSelector {
+    fn select_config(&self, _options: SelectConfigOptions<'_>) -> Result<RpcConfig, StatusError> {
+        Err(StatusError::new(
+            StatusCodeError::Unavailable,
+            self.error.clone(),
+        ))
+    }
+}
+
 #[cfg(test)]
 mod test {
     use std::collections::HashMap;
```

#### Recent Merged Pull Requests:
- **PR #3169** (2026-12-29): grpc: fail RPCs instead of panicking on invalid channel targets (@arjan-bal)
- **PR #3165** (2026-12-23): grpc: add a ProducerSet to InternalSubchannel (@dfawley)
- **PR #3164** (2026-12-23): grpc: wait for the server's initial SETTINGS before reporting READY (@dfawley)
- **PR #3163** (2026-12-24): Configure workspace lint to grpc's preferences (@ejona86)
- **PR #3162** (2026-12-22): grpc: use exponential backoff between subchannel connection attempts (@dfawley)
- **PR #3157** (2026-12-21): grpc-alts: add missing space in README (@dfawley)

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

## X. grpc: fail RPCs instead of panicking on invalid channel targets

**RULE**:
When implementing operations in `grpc/src/client/channel.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in grpc/grpc-rust. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `43679483`: grpc: fail RPCs instead of panicking on invalid channel targets. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `grpc/src/client/channel.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use crate::client::name_resolution::NopResolver;
    /// The target's scheme determines the name resolver used. Valid examples of
    /// target names include:
    /// If the target is not a valid URI, or no name resolver is registered for
    /// its scheme, the channel is still created, but its RPCs fail with an
    /// `UNAVAILABLE` status describing the problem.
    ///
        // - error handling
        let resolver_config = ResolverConfig::from_target(&self.target);
        let authority = self.authority.unwrap_or_else(|| match &resolver_config {
            Ok(config) => config.builder.default_authority(&config.target),
            // Never used: a channel without a resolver makes no connections.
            Err(_) => String::new(),
        });
            resolver_config,
/// A channel's parsed target and the builder of the resolver that handles it.
struct ResolverConfig {
    target: Target,
    builder: Arc<dyn ResolverBuilder>,
}

impl ResolverConfig {
    /// Parses `target` and finds the resolver registered for its scheme.
    fn from_target(target: &str) -> Result<Self, String> {
        let parsed: Target = target
            .parse()
            .map_err(|err| form
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use std::str::FromStr;
    /// The target's scheme determines the name resolver used. If none is
    /// detected the default name resolver ("dns") is used, unless overridden
    /// by the user. Valid examples of target names include:
    /// "foo.googleapis.com:8080"
        // - error handling (inc. always-failing resolvers due to invalid targets))
        // TODO(nathanielford): Return errors here instead of panicking.
        let target = Target::from_str(self.target.as_str()).unwrap();
        let resolver_builder = global_registry().get(target.scheme()).unwrap();
        let resolver_builder = proxy_resolver::Builder::new_arc(resolver_builder);
        let authority = self
            .authority
            .unwrap_or_else(|| resolver_builder.default_authority(&target).to_owned());
            target,
            resolver_builder,
    target: Target,
    resolver_builder: Arc<dyn ResolverBuilder>,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `43679483` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
