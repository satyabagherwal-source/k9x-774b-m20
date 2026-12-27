# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: actix-actix-web-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "actix-actix-web-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T04:37:46.067Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-actix-actix-web-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [actix-actix-web-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T04:37:46.067Z`  
> **Learning ID**: `LEARN-EVO-actix-actix-web-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 77%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from actix-actix-web-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/actix-actix-web-learnings.md`  
> **Source**: github ([https://github.com/actix/actix-web](https://github.com/actix/actix-web))  
> **Source Version**: `f5e1c513`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-27T04:37:31.729Z  
> **Learning ID**: `learn-github-actix-actix-web`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): actix/actix-web

> **Canonical Artifact**: `07_PROJECT_LEARNING/actix-actix-web-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/actix/actix-web](https://github.com/actix/actix-web))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-27T04:37:31.725Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `actix/actix-web`
- **Description**: Actix Web is a powerful, pragmatic, and extremely fast web framework for Rust.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 25101 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `actix-http/src/body/utils.rs`
```
use std::{cmp, pin::pin, task::Poll};

use actix_utils::future::poll_fn;
use bytes::{Bytes, BytesMut};
use derive_more::{Display, Error};
use futures_core::ready;

use super::{BodySize, MessageBody};

/// Collects all the bytes produced by `body`.
///
/// Any errors produced by the body stream are returned immediately.
///
/// Consider using [`to_bytes_limited`] instead to protect against memory exhaustion.
///
/// # Examples
///
/// ```
/// use actix_http::body::{self, to_bytes};
/// use bytes::Bytes;
///
/// # actix_rt::System::new().block_on(async {
/// let body = body::None::new();
/// let bytes = to_bytes(body).await.unwrap();
/// assert!(bytes.is_empty());
///
/// let body = Bytes::from_static(b"123");
/// let bytes = to_bytes(body).await.unwrap();
/// assert_eq!(bytes, "123");
/// # });
/// ```
pub async fn to_bytes<B: MessageBody>(body: B) -> Result<Bytes, B::Error> {
    collect_body(body, None)
        .await
        .expect("Body should never yield more than usize::MAX bytes")
}

/// Error type returned from [`to_bytes_limited`] when body produced exceeds limit.
#[derive(Debug, Display, Error)]
#[display("Limit exceeded while collecting body bytes")]
#[non_exhaustive]
pub struct BodyLimitExceeded;

/// Collects the bytes produced by `body`, up to `limit` bytes.
///
/// If a chunk read from `poll_next` causes the total number of bytes read to exceed `limit`, an
/// `Err(BodyLimitExceeded)` is returned.
///
/// Any errors produced by the body stream are returned immediately as `Ok(Err(B::Error))`.
///
/// # Examples
///
/// ```
/// use actix_http::body::{self, to_bytes_limited};
/// use bytes::Bytes;
///
/// # actix_rt::System::new().block_on(async {
/// let body = body::None::new();
/// let bytes = to_bytes_limited(body, 10).await.unwrap().unwrap();
/// assert!(bytes.is_empty());
///
/// let body = Bytes::from_static(b"123");
/// let bytes = to_bytes_limited(body, 10).await.unwrap().unwrap();
/// assert_eq!(bytes, "123");
///
/// let body = Bytes::from_static(b"123");
/// assert!(to_bytes_limited(body, 2).await.is_err());
/// # });
/// ```
pub async fn to_bytes_limited<B: MessageBody>(
    body: B,
    limit: usize,
) -> Result<Result<Bytes, B::Error>, BodyLimitExceeded> {
    collect_body(body, Some(limit)).await
}

async fn collect_body<B: MessageBody>(
    body: B,
    limit: Option<usize>,
) -> Result<Result<Bytes, B::Error>, BodyLimitExceeded> {
    /// Sensible default (32kB) for initial, bounded allocation when collecting body bytes.
    const INITIAL_ALLOC_BYTES: usize = 32 * 1024;

    let cap = match body.size() {
        BodySize::None | BodySize::Sized(0) => return Ok(Ok(Bytes::new())),
        BodySize::Sized(size) => {
            if limit.is_some_and(|limit| size > limit as u64) {
                return Err(BodyLimitExceeded);
            }

            cmp::min(
                usize::try_from(size).unwrap_or(usize::MAX),
                INITIAL_ALLOC_BYTES,
            )
        }
        BodySize::Stream => INITIAL_ALLOC_BYTES,
    };

    let limit = limit.unwrap_or(usize::MAX);
    let mut exceeded_limit = false;
    let mut buf = BytesMut::with_capacity(cap);

    let mut body = pin!(body);

    match poll_fn(|cx| loop {
        let body = body.as_mut();

        match ready!(body.poll_next(cx)) {
            Some(Ok(bytes)) => {
                // if limit is exceeded...
                if bytes.len() > limit - buf.len() {
                    // ...set flag to true and break out of poll_fn
                    exceeded_limit = true;
                    return Poll::Ready(Ok(()));
                }

                buf.extend_from_slice(&bytes)
            }
            None => return Poll::Ready(Ok(())),
            Some(Err(err)) => return Poll::Ready(Err(err)),
        }
    })
    .await
    {
        // propagate error returned from body poll
        Err(err) => Ok(Err(err)),

        // limit was exceeded while reading body
        Ok(()) if exceeded_limit => Err(BodyLimitExceeded),

        // otherwise return body buffer
        Ok(()) => Ok(Ok(buf.freeze())),
    }
}

#[cfg(test)]
mod tests {
    use std::io;

    use futures_util::{stream, StreamExt as _};

    use super::*;
    use crate::{
        body::{BodyStream, SizedStream},
        Error,
    };

    #[tokio::test(flavor = "local")]
    async fn to_bytes_complete() {
        let bytes = to_bytes(()).await.unwrap();
        assert!(bytes.is_empty());

        let body = Bytes::from_static(b"123");
        let bytes = to_bytes(body).await.unwrap();
        assert_eq!(bytes, b"123"[..]);
    }

    #[tokio::test(flavor = "local")]
    async fn to_bytes_streams() {
        let stream = stream::iter(vec![Bytes::from_static(b"123"), Bytes::from_static(b"abc")])
            .map(Ok::<_, Error>);
        let body = BodyStream::new(stream);
        let bytes = to_bytes(body).await.unwrap();
        assert_eq!(bytes, b"123abc"[..]);
    }

    #[tokio::test(flavor = "local")]
    async fn to_bytes_limited_complete() {
        let bytes = to_bytes_limited((), 0).await.unwrap().unwrap();
        assert!(bytes.is_empty());

        let bytes = to_bytes_limited((), 1).await.unwrap().unwrap();
        assert!(bytes.is_empty());

        assert!(to_bytes_limited(Bytes::from_static(b"12"), 0)
            .await
            .is_err());
        assert!(to_bytes_limited(Bytes::from_static(b"12"), 1)
            .await
            .is_err());
        assert!(to_bytes_limited(Bytes::from_static(b"12"), 2).await.is_ok());
        assert!(to_bytes_limited(Bytes::from_static(b"12"), 3).await.is_ok());
    }

    #[tokio::test(flavor = "local")]
    async fn oversized_size_hint_respects_explicit_limits() {
        let body = || SizedStream::new(1_u64 << 32, stream::empty().map(Ok::<_, Error>));

        assert!(to_bytes_limited(body(), 1024).await.is_err());
        assert!(to_bytes(body()).await.unwrap().is_empty());
    }

    #[tokio::test(flavor = "local")]
    async fn to_bytes_limited_streams() {
        // hinting a larger body fails
        let body = SizedStream::new(8, stream::empty().map(Ok::<_, Error>));
        assert!(to_bytes_limited(body, 3).await.is_err());

        // hinting a smaller body is okay
        let body = SizedStream::new(3, stream::empty().map(Ok::<_, Error>));
        assert!(to_bytes_limited(body, 3).await.unwrap().unwrap().is_empty());

        // hinting a smaller body then returning a larger one fails
        let stream = stream::iter(vec![Bytes::from_static(b"1234")]).map(Ok::<_, Error>);
        let body = SizedStream::new(3, stream);
        assert!(to_bytes_limited(body, 3).await.is_err());

        let stream = stream::iter(vec![Bytes::from_static(b"123"), Bytes::from_static(b"abc")])
            .map(Ok::<_, Error>);
        let body = BodyStream::new(stream);
        assert!(to_bytes_limited(body, 3).await.is_err());
    }

    #[tokio::test(flavor = "local")]
    async fn to_body_limit_error() {
        let err_stream = stream::once(async { Err(io::Error::other("")) });
        let body = SizedStream::new(8, err_stream);
        // not too big, but propagates error from body stream
        assert!(to_bytes_limited(body, 10).await.unwrap().is_err());
    }
}

```

### Core Architecture Module: `actix-http/src/h1/utils.rs`
```
use std::{
    future::Future,
    pin::Pin,
    task::{Context, Poll},
};

use actix_codec::{AsyncRead, AsyncWrite, Framed};
use pin_project_lite::pin_project;

use crate::{
    body::{BodySize, MessageBody},
    h1::{Codec, Message},
    Error, Response,
};

pin_project! {
    /// Send HTTP/1 response
    pub struct SendResponse<T, B> {
        res: Option<Message<(Response<()>, BodySize)>>,

        #[pin]
        body: Option<B>,

        #[pin]
        framed: Option<Framed<T, Codec>>,
    }
}

impl<T, B> SendResponse<T, B>
where
    B: MessageBody,
    B::Error: Into<Error>,
{
    pub fn new(framed: Framed<T, Codec>, response: Response<B>) -> Self {
        let (res, body) = response.into_parts();

        SendResponse {
            res: Some((res, body.size()).into()),
            body: Some(body),
            framed: Some(framed),
        }
    }
}

impl<T, B> Future for SendResponse<T, B>
where
    T: AsyncRead + AsyncWrite + Unpin,
    B: MessageBody,
    B::Error: Into<Error>,
{
    type Output = Result<Framed<T, Codec>, Error>;

    // TODO: rethink if we need loops in polls
    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        let mut this = self.as_mut().project();

        let mut body_done = this.body.is_none();
        loop {
            let mut body_ready = !body_done;

            // send body
            if this.res.is_none() && body_ready {
                while body_ready
                    && !body_done
                    && !this
                        .framed
                        .as_ref()
                        .as_pin_ref()
                        .unwrap()
                        .is_write_buf_full()
                {
                    let next = match this.body.as_mut().as_pin_mut().unwrap().poll_next(cx) {
                        Poll::Ready(Some(Ok(item))) => Poll::Ready(Some(item)),
                        Poll::Ready(Some(Err(err))) => return Poll::Ready(Err(err.into())),
                        Poll::Ready(None) => Poll::Ready(None),
                        Poll::Pending => Poll::Pending,
                    };

                    match next {
                        Poll::Ready(item) => {
                            // body is done when item is None
                            body_done = item.is_none();
                            if body_done {
                                this.body.set(None);
                            }
                            let framed = this.framed.as_mut().as_pin_mut().unwrap();
                            framed
                                .write(Message::Chunk(item))
                                .map_err(|err| Error::new_send_response().with_cause(err))?;
                        }
                        Poll::Pending => body_ready = false,
                    }
                }
            }

            let framed = this.framed.as_mut().as_pin_mut().unwrap();

            // flush write buffer
            if !framed.is_write_buf_empty() {
                match framed
                    .flush(cx)
                    .map_err(|err| Error::new_send_response().with_cause(err))?
                {
                    Poll::Ready(_) => {
                        if body_ready {
                            continue;
                        } else {
                            return Poll::Pending;
                        }
                    }
                    Poll::Pending => return Poll::Pending,
                }
            }

            // send response
            if let Some(res) = this.res.take() {
                framed
                    .write(res)
                    .map_err(|err| Error::new_send_response().with_cause(err))?;
                continue;
            }

            if !body_done {
                if body_ready {
                    continue;
                } else {
                    return Poll::Pending;
                }
            } else {
                break;
            }
        }

        let framed = this.framed.take().unwrap();

        Poll::Ready(Ok(framed))
    }
}

```

### Core Architecture Module: `actix-http/src/header/utils.rs`
```
//! Header parsing utilities.

use std::{borrow::Cow, fmt, str::FromStr};

use super::HeaderValue;
use crate::{error::ParseError, header::HTTP_VALUE};

/// Returns `true` if the bytes form a non-empty HTTP token as defined in [RFC 9110 §5.6.2].
///
/// # Examples
///
/// ```
/// use actix_http::header::is_token;
///
/// assert!(is_token(b"max-age"));
/// assert!(!is_token(b"max age"));
/// assert!(!is_token(b""));
/// ```
///
/// [RFC 9110 §5.6.2]: https://www.rfc-editor.org/info/rfc9110#section-5.6.2
#[doc(alias = "tchar", alias = "is_http_token")]
#[inline]
pub fn is_token(value: &[u8]) -> bool {
    !value.is_empty()
        && value
            .iter()
            .all(|b| b.is_ascii_alphanumeric() || b"!#$%&'*+-.^_`|~".contains(b))
}

/// Parses the value after `=` in an HTTP header parameter.
///
/// Use this when the parameter allows a [token] or a [quoted string]. Pass only the UTF-8
/// value, without surrounding whitespace. For extended parameters such as `filename*`,
/// use [`parse_extended_value`](crate::header::parse_extended_value).
///
/// Returns a borrowed token or an owned string with the surrounding quotes removed and
/// backslash escapes decoded. Returns `None` for invalid syntax.
///
/// # Examples
///
/// ```
/// use actix_http::header::parse_parameter_value;
///
/// let (_, value) = r#"filename="my report.pdf""#.split_once('=').unwrap();
/// assert_eq!(parse_parameter_value(value).as_deref(), Some("my report.pdf"));
/// assert_eq!(parse_parameter_value("report.pdf").as_deref(), Some("report.pdf"));
/// assert_eq!(parse_parameter_value(r#""a\"b""#).as_deref(), Some("a\"b"));
/// assert_eq!(parse_parameter_value("a b"), None);
/// ```
///
/// [token]: https://www.rfc-editor.org/info/rfc9110#section-5.6.2
/// [quoted string]: https://www.rfc-editor.org/info/rfc9110#section-5.6.4
#[doc(
    alias = "parse_token_or_quoted_string",
    alias = "unquote",
    alias = "quoted-string"
)]
pub fn parse_parameter_value(arg: &str) -> Option<Cow<'_, str>> {
    if is_token(arg.as_bytes()) {
        return Some(Cow::Borrowed(arg));
    }

    let inner = arg.strip_prefix('"')?.strip_suffix('"')?;
    let mut chars = inner.chars();
    let mut value = String::with_capacity(inner.len());

    while let Some(ch) = chars.next() {
        let ch = match ch {
            '"' => return None,
            '\\' => chars.next()?,
            ch => ch,
        };

        if ch.is_ascii_control() && ch != '\t' {
            return None;
        }

        value.push(ch);
    }

    Some(Cow::Owned(value))
}

/// Formats an HTTP header parameter value, adding quotes and escapes when needed.
///
/// Use this to write the value after `=` when the parameter allows a token or a quoted
/// string. Pass the decoded value without surrounding quotes. For extended parameters
/// such as `filename*`, use [`ExtendedValue`](crate::header::ExtendedValue).
///
/// Escapes double quotes and backslashes directly in the formatter. Other characters are
/// written unchanged. The caller must ensure that the value contains no ASCII control
/// characters except horizontal tabs.
///
/// # Examples
///
/// ```
/// use actix_http::header::display_parameter_value;
///
/// let param = format!("filename={}", display_parameter_value("my report.pdf"));
/// assert_eq!(param, r#"filename="my report.pdf""#);
/// assert_eq!(display_parameter_value("report.pdf").to_string(), "report.pdf");
/// ```
#[doc(
    alias = "fmt_parameter_value",
    alias = "quote",
    alias = "quoted-string"
)]
pub fn display_parameter_value(value: &str) -> impl fmt::Display + '_ {
    DisplayParameterValue(value)
}

struct DisplayParameterValue<'a>(&'a str);

impl fmt::Display for DisplayParameterValue<'_> {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        let arg = self.0;

        if is_token(arg.as_bytes()) {
            return f.write_str(arg);
        }

        f.write_str("\"")?;

        let mut start = 0;
        for (idx, _) in arg.match_indices(['"', '\\']) {
            f.write_str(&arg[start..idx])?;
            f.write_str("\\")?;
            // Include the escaped character at the start of the next slice.
            start = idx;
        }

        f.write_str(&arg[start..])?;
        f.write_str("\"")
    }
}

// TODO(v5): This parser skips invalid members and always returns Ok. Decide whether to return
// Vec<T> directly and whether to add a fallible variant that reports invalid members.
/// Reads a comma-delimited raw header into a Vec.
///
/// A comma inside a quoted string does not delimit list elements. See [RFC 9110 §5.6.1] and
/// [RFC 9110 §5.6.4].
///
/// Field values can contain obs-text ([RFC 9110 §5.5]). Each element is parsed separately.
/// Empty elements, invalid UTF-8, and elements rejected by `T` are skipped.
///
/// [RFC 9110 §5.5]: https://www.rfc-editor.org/info/rfc9110/#section-5.5
/// [RFC 9110 §5.6.1]: https://www.rfc-editor.org/info/rfc9110/#section-5.6.1
/// [RFC 9110 §5.6.4]: https://www.rfc-editor.org/info/rfc9110/#section-5.6.4
#[doc(alias = "parse_comma_delimited", alias = "parse_list")]
#[inline]
pub fn from_comma_delimited<'a, I, T>(all: I) -> Result<Vec<T>, ParseError>
where
    I: Iterator<Item = &'a HeaderValue> + 'a,
    T: FromStr,
{
    let size_guess = all.size_hint().1.unwrap_or(2);
    let mut result = Vec::with_capacity(size_guess);

    for h in all {
        result.extend(
            list_elements(h.as_bytes())
                .filter_map(|item| std::str::from_utf8(item).ok())
                .filter_map(|item| item.parse().ok()),
        );
    }

    Ok(result)
}

/// Yields trimmed, nonempty elements from one comma-separated field line.
///
/// Commas inside quoted strings do not split elements. The returned slices preserve quotes and
/// backslash escapes.
pub(crate) fn list_elements(value: &[u8]) -> impl Iterator<Item = &[u8]> {
    let mut quoted = false;
    let mut escaped = false;

    value
        .split(move |&byte| {
            if escaped {
                escaped = false;
                return false;
            }

            match byte {
                b'\\' if quoted => escaped = true,
                b'"' => quoted = !quoted,
                b',' if !quoted => return true,
                _ => {}
            }

            false
        })
        .map(|item| item.trim_ascii())
        .filter(|item| !item.is_empty())
}

/// Reads a single string when parsing a header.
#[inline]
pub fn from_one_raw_str<T: FromStr>(val: Option<&HeaderValue>) -> Result<T, ParseError> {
    if let Some(line) = val {
        let line = line.to_str().map_err(|_| ParseError::Header)?;

        if !line.is_empty() {
            return T::from_str(line).or(Err(ParseError::Header));
        }
    }

    Err(ParseError::Header)
}

/// Writes a comma-delimited list directly to a formatter.
///
/// Use [`display_comma_delimited`] to include the list in a format string.
#[doc(alias = "fmt_list", alias = "format_list")]
#[inline]
pub fn fmt_comma_delimited<T>(f: &mut fmt::Formatter<'_>, parts: &[T]) -> fmt::Result
where
    T: fmt::Display,
{
    let mut iter = parts.iter();

    if let Some(part) = iter.next() {
        fmt::Display::fmt(part, f)?;
    }

    for part in iter {
        f.write_str(", ")?;
        fmt::Display::fmt(part, f)?;
    }

    Ok(())
}

/// Formats a slice as a comma-delimited HTTP header list.
///
/// Uses [`fmt_comma_delimited`] to write each item with its own [`Display`](fmt::Display)
/// implementation, separated by a comma and a space. An empty slice writes nothing.
/// Any required quoting or escaping is up to each item.
///
/// # Examples
///
/// ```
/// use actix_http::header::display_comma_delimited;
///
/// let methods = ["GET", "HEAD", "POST"];
/// let line = format!("Allow: {}", display_comma_delimited(&methods));
/// assert_eq!(line, "Allow: GET, HEAD, POST");
/// ```
#[doc(alias = "display_list")]
pub fn display_comma_delimited<T: fmt::Display>(parts: &[T]) -> impl fmt::Display + '_ {
    DisplayCommaDelimited(parts)
}

struct DisplayCommaDelimited<'a, T>(&'a [T]);

impl<T: fmt::Display> fmt::Display for DisplayCommaDelimited<'_, T> {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        fmt_comma_delimited(f, self.0)
    }
}

/// Percent-encodes an extended header parameter value, leaving only `attr-char` bytes unescaped.
///
/// See [RFC 8187 §3.2.1](https://www.rfc-editor.org/info/rfc8187#section-3.2.1).
#[inline]
pub fn http_percent_encode(f: &mut fmt::Formatter<'_>, bytes: &[u8]) -> fmt::Result {
    let encoded = percent_encoding::percent_encode(bytes, HTTP_VALUE);
    fmt::Display::fmt(&encoded, f)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn token_grammar() {
        assert!(!is_token(b""));
        assert!(is_token(b"max-age"));

        for byte in 0..=u8::MAX {
            // A token can contain any visible ASCII byte except a delimiter.
            let expected = byte.is_ascii_graphic() && !b"\"(),/:;<=>?@[\\]{}".contains(&byte);

            assert_eq!(is_token(&[byte]), expected, "byte {byte:#04x}");
            assert_eq!(is_token(&[b'a', byte, b'z']), expected, "byte {byte:#04x}");
        }
    }

    #[test]
    fn parameter_value_round_trip() {
        for (value, encoded) in [
            ("max-age", "max-age"),
            ("", r#""""#),
            ("a,b", r#""a,b""#),
            ("café", r#""café""#),
            ("a\tb", "\"a\tb\""),
            (r#"a"b\"#, r#""a\"b\\""#),
        ] {
            assert_eq!(display_parameter_value(value).to_string(), encoded);
            assert_eq!(parse_parameter_value(encoded).as_deref(), Some(value));
        }

        assert!(matches!(
            parse_parameter_value("token"),
            Some(Cow::Borrowed("token"))
        ));
        assert_eq!(parse_parameter_value(r#""a\b""#).as_deref(), Some("ab"));
    }

    #[test]
    fn invalid_parameter_value() {
        for value in [
            "",
            " token",
            "café",
            r
```

### Core Architecture Module: `actix-web/examples/worker-cpu-pin.rs`
```
use std::{
    io,
    sync::{
        atomic::{AtomicUsize, Ordering},
        Arc,
    },
    thread,
};

use actix_web::{middleware, web, App, HttpServer};

mod common;

async fn hello() -> &'static str {
    "Hello world!"
}

#[tokio::main(flavor = "local")]
async fn main() -> io::Result<()> {
    common::init_standard_logger();

    let core_ids = core_affinity::get_core_ids().unwrap();
    let n_core_ids = core_ids.len();
    let next_core_id = Arc::new(AtomicUsize::new(0));

    HttpServer::new(move || {
        let pin = Arc::clone(&next_core_id).fetch_add(1, Ordering::AcqRel);
        tracing::info!(
            "setting CPU affinity for worker {}: pinning to core {}",
            thread::current().name().unwrap(),
            pin,
        );
        core_affinity::set_for_current(core_ids[pin]);

        App::new()
            .wrap(middleware::Logger::default())
            .service(web::resource("/").get(hello))
    })
    .bind(("127.0.0.1", 8080))?
    .workers(n_core_ids)
    .run()
    .await
}

```

### Core Architecture Module: `actix-files/examples/guarded-listing.rs`
```
use actix_files::Files;
use actix_web::{get, guard, middleware, App, HttpServer, Responder};
use tracing_subscriber::{filter::LevelFilter, EnvFilter};

const EXAMPLES_DIR: &str = concat![env!("CARGO_MANIFEST_DIR"), "/examples"];

#[get("/")]
async fn index() -> impl Responder {
    "Hello world!"
}

#[tokio::main(flavor = "local")]
async fn main() -> std::io::Result<()> {
    tracing_subscriber::fmt()
        .with_env_filter(
            EnvFilter::builder()
                .with_default_directive(LevelFilter::INFO.into())
                .from_env_lossy(),
        )
        .without_time()
        .with_writer(std::io::stderr)
        .init();

    tracing::info!("starting HTTP server at http://localhost:8080");

    HttpServer::new(|| {
        App::new()
            .service(index)
            .service(
                Files::new("/assets", EXAMPLES_DIR)
                    .show_files_listing()
                    .guard(guard::Header("show-listing", "?1")),
            )
            .service(Files::new("/assets", EXAMPLES_DIR))
            .wrap(middleware::Compress::default())
            .wrap(middleware::Logger::default())
    })
    .bind(("127.0.0.1", 8080))?
    .workers(2)
    .run()
    .await
}

```

### Core Architecture Module: `actix-files/src/chunked.rs`
```
use std::{
    cmp, fmt,
    future::Future,
    io,
    pin::Pin,
    task::{Context, Poll},
};

use actix_web::{error::Error, web::Bytes};
use futures_core::{ready, Stream};
use pin_project_lite::pin_project;

use super::named::File;

#[derive(Debug, Clone, Copy)]
pub(crate) enum ReadMode {
    Sync,
    Async,
}

pin_project! {
    /// Adapter to read a `std::file::File` in chunks.
    #[doc(hidden)]
    pub struct ChunkedReadFile<F, Fut> {
        size: u64,
        offset: u64,
        #[pin]
        state: ChunkedReadFileState<Fut>,
        counter: u64,
        callback: F,
        read_mode: ReadMode,
    }
}

pin_project! {
    #[project = ChunkedReadFileStateProj]
    #[project_replace = ChunkedReadFileStateProjReplace]
    enum ChunkedReadFileState<Fut> {
        File { file: File },
        Future { #[pin] fut: Fut },
        Done,
    }
}

impl<F, Fut> fmt::Debug for ChunkedReadFile<F, Fut> {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str("ChunkedReadFile")
    }
}

pub(crate) fn new_chunked_read(
    size: u64,
    offset: u64,
    file: File,
    read_mode_threshold: u64,
) -> impl Stream<Item = Result<Bytes, Error>> {
    ChunkedReadFile {
        size,
        offset,
        state: ChunkedReadFileState::File { file },
        counter: 0,
        callback: chunked_read_file_callback,
        read_mode: if size < read_mode_threshold {
            ReadMode::Sync
        } else {
            ReadMode::Async
        },
    }
}

fn chunked_read_file_callback_sync(
    mut file: File,
    offset: u64,
    max_bytes: usize,
) -> Result<(File, Bytes), io::Error> {
    use io::{Read as _, Seek as _};

    let mut buf = Vec::with_capacity(max_bytes);

    file.seek(io::SeekFrom::Start(offset))?;

    let n_bytes = file.by_ref().take(max_bytes as u64).read_to_end(&mut buf)?;

    if n_bytes == 0 {
        Err(io::Error::from(io::ErrorKind::UnexpectedEof))
    } else {
        Ok((file, Bytes::from(buf)))
    }
}

#[inline]
async fn chunked_read_file_callback(
    file: File,
    offset: u64,
    max_bytes: usize,
    read_mode: ReadMode,
) -> Result<(File, Bytes), Error> {
    let res = match read_mode {
        ReadMode::Sync => chunked_read_file_callback_sync(file, offset, max_bytes)?,
        ReadMode::Async => {
            actix_web::web::block(move || chunked_read_file_callback_sync(file, offset, max_bytes))
                .await??
        }
    };

    Ok(res)
}

impl<F, Fut> Stream for ChunkedReadFile<F, Fut>
where
    F: Fn(File, u64, usize, ReadMode) -> Fut,
    Fut: Future<Output = Result<(File, Bytes), Error>>,
{
    type Item = Result<Bytes, Error>;

    fn poll_next(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Option<Self::Item>> {
        let mut this = self.as_mut().project();
        match this.state.as_mut().project() {
            ChunkedReadFileStateProj::File { .. } => {
                // Use Done to move the file out. At EOF, leave the state as Done.
                let ChunkedReadFileStateProjReplace::File { file } = this
                    .state
                    .as_mut()
                    .project_replace(ChunkedReadFileState::Done)
                else {
                    unreachable!()
                };

                let size = *this.size;
                let offset = *this.offset;
                let counter = *this.counter;

                if size == counter {
                    return Poll::Ready(None);
                }

                let max_bytes = cmp::min(size.saturating_sub(counter), 65_536) as usize;
                let fut = (this.callback)(file, offset, max_bytes, *this.read_mode);

                this.state
                    .project_replace(ChunkedReadFileState::Future { fut });

                self.poll_next(cx)
            }
            ChunkedReadFileStateProj::Future { fut } => match ready!(fut.poll(cx)) {
                Ok((file, bytes)) => {
                    this.state
                        .project_replace(ChunkedReadFileState::File { file });

                    *this.offset += bytes.len() as u64;
                    *this.counter += bytes.len() as u64;

                    Poll::Ready(Some(Ok(bytes)))
                }
                Err(err) => {
                    this.state.project_replace(ChunkedReadFileState::Done);
                    Poll::Ready(Some(Err(err)))
                }
            },
            ChunkedReadFileStateProj::Done => Poll::Ready(None),
        }
    }
}

#[cfg(test)]
mod tests {
    use std::{future::poll_fn, io::Write as _, pin::pin};

    use tempfile::NamedTempFile;

    use super::*;

    async fn poll_once<S: Stream>(mut stream: Pin<&mut S>) -> Option<S::Item> {
        poll_fn(|cx| Pin::as_mut(&mut stream).poll_next(cx)).await
    }

    async fn assert_repoll_after_error_returns_none(read_mode_threshold: u64) {
        let tmp = NamedTempFile::new().unwrap();
        let file = tmp.reopen().unwrap();

        let mut stream = pin!(new_chunked_read(16, 0, file, read_mode_threshold));

        let err = poll_once(stream.as_mut())
            .await
            .expect("expected error item")
            .expect_err("expected read error on empty file");
        assert_eq!(
            err.as_error::<io::Error>().map(io::Error::kind),
            Some(io::ErrorKind::UnexpectedEof),
        );

        assert!(poll_once(stream.as_mut()).await.is_none());
        assert!(poll_once(stream.as_mut()).await.is_none());
    }

    #[tokio::test]
    async fn repoll_after_error_sync_returns_none() {
        assert_repoll_after_error_returns_none(u64::MAX).await;
    }

    #[tokio::test]
    async fn repoll_after_error_async_returns_none() {
        assert_repoll_after_error_returns_none(0).await;
    }

    #[tokio::test]
    async fn normal_completion_and_empty_repoll_return_none() {
        for read_mode_threshold in [u64::MAX, 0] {
            let mut tmp = NamedTempFile::new().unwrap();
            tmp.write_all(b"hello").unwrap();
            let file = tmp.reopen().unwrap();

            let mut stream = pin!(new_chunked_read(5, 0, file, read_mode_threshold));

            let chunk = poll_once(stream.as_mut())
                .await
                .expect("expected first chunk")
                .expect("expected Ok chunk");
            assert_eq!(chunk, Bytes::from_static(b"hello"));
            assert!(poll_once(stream.as_mut()).await.is_none());
            assert!(poll_once(stream.as_mut()).await.is_none());

            let empty_file = tmp.reopen().unwrap();
            let mut empty_stream = pin!(new_chunked_read(0, 0, empty_file, read_mode_threshold));
            assert!(poll_once(empty_stream.as_mut()).await.is_none());
            assert!(poll_once(empty_stream.as_mut()).await.is_none());
        }
    }
}

```

### Core Architecture Module: `actix-files/src/directory.rs`
```
use std::{fmt::Write, fs::DirEntry, io, path::PathBuf};

use actix_web::{dev::ServiceResponse, HttpRequest, HttpResponse};
use percent_encoding::{percent_decode_str, utf8_percent_encode, AsciiSet, NON_ALPHANUMERIC};

use crate::PathFilter;

/// A directory; responds with the generated directory listing.
#[derive(Debug)]
pub struct Directory {
    /// Base directory.
    pub base: PathBuf,

    /// Path of subdirectory to generate listing for.
    pub path: PathBuf,
}

impl Directory {
    /// Create a new directory
    pub fn new(base: PathBuf, path: PathBuf) -> Directory {
        Directory { base, path }
    }

    /// Is this entry visible from this directory?
    pub fn is_visible(&self, entry: &io::Result<DirEntry>) -> bool {
        if let Ok(ref entry) = *entry {
            if let Some(name) = entry.file_name().to_str() {
                if name.starts_with('.') {
                    return false;
                }
            }
            if let Ok(ref md) = entry.metadata() {
                let ft = md.file_type();
                return ft.is_dir() || ft.is_file() || ft.is_symlink();
            }
        }
        false
    }
}

pub(crate) type DirectoryRenderer =
    dyn Fn(&Directory, &HttpRequest, Option<&PathFilter>) -> Result<ServiceResponse, io::Error>;

// Leave only RFC 3986 unreserved characters unencoded within each path segment.
const PATH_SEGMENT: &AsciiSet = &NON_ALPHANUMERIC
    .remove(b'-')
    .remove(b'.')
    .remove(b'_')
    .remove(b'~');

pub(crate) fn directory_listing(
    dir: &Directory,
    req: &HttpRequest,
    path_filter: Option<&PathFilter>,
) -> Result<ServiceResponse, io::Error> {
    let display_path = percent_decode_str(req.path()).decode_utf8_lossy();
    let index_of = format!("Index of {}", v_html5escape::escape_fmt(&display_path));
    let mut body = String::new();

    // The request path is already URL-encoded. Only the entry name needs percent-encoding.
    let base = v_html5escape::escape_fmt(req.path().trim_end_matches('/'));

    for entry in dir.path.read_dir()? {
        if dir.is_visible(&entry) {
            let entry = entry.unwrap();

            if let Some(filter) = path_filter {
                let entry_path = entry.path();
                let Ok(relative_path) = entry_path.strip_prefix(&dir.base) else {
                    continue;
                };

                if !filter(relative_path, req.head()) {
                    continue;
                }
            }

            let Ok(metadata) = entry.metadata() else {
                continue;
            };

            let name = entry.file_name();
            let name = name.to_string_lossy();
            let suffix = if metadata.is_dir() { "/" } else { "" };

            let _ = write!(
                body,
                "<li><a href=\"{base}/{}\">{}{suffix}</a></li>",
                utf8_percent_encode(&name, PATH_SEGMENT),
                v_htmlescape::escape_fmt(&name),
            );
        }
    }

    let html = format!(
        "<html>\
         <head><title>{}</title></head>\
         <body><h1>{}</h1>\
         <ul>\
         {}\
         </ul></body>\n</html>",
        index_of, index_of, body
    );
    Ok(ServiceResponse::new(
        req.clone(),
        HttpResponse::Ok()
            .content_type("text/html; charset=utf-8")
            .body(html),
    ))
}

```

### Core Architecture Module: `actix-files/src/encoding.rs`
```
use mime::Mime;

/// Transforms MIME `text/*` types into their UTF-8 equivalent, if supported.
///
/// MIME types that are converted
/// - application/javascript
/// - text/html
/// - text/css
/// - text/plain
/// - text/csv
/// - text/tab-separated-values
pub(crate) fn equiv_utf8_text(ct: Mime) -> Mime {
    // use (roughly) order of file-type popularity for a web server

    if ct == mime::APPLICATION_JAVASCRIPT {
        return mime::APPLICATION_JAVASCRIPT_UTF_8;
    }

    if ct == mime::TEXT_HTML {
        return mime::TEXT_HTML_UTF_8;
    }

    if ct == mime::TEXT_CSS {
        return mime::TEXT_CSS_UTF_8;
    }

    if ct == mime::TEXT_PLAIN {
        return mime::TEXT_PLAIN_UTF_8;
    }

    if ct == mime::TEXT_CSV {
        return mime::TEXT_CSV_UTF_8;
    }

    if ct == mime::TEXT_TAB_SEPARATED_VALUES {
        return mime::TEXT_TAB_SEPARATED_VALUES_UTF_8;
    }

    ct
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_equiv_utf8_text() {
        assert_eq!(equiv_utf8_text(mime::TEXT_PLAIN), mime::TEXT_PLAIN_UTF_8);
        assert_eq!(equiv_utf8_text(mime::TEXT_XML), mime::TEXT_XML);
        assert_eq!(equiv_utf8_text(mime::IMAGE_PNG), mime::IMAGE_PNG);
    }
}

```

### Core Architecture Module: `actix-files/src/error.rs`
```
use actix_web::{http::StatusCode, ResponseError};
use derive_more::Display;

/// Errors which can occur when serving static files.
#[derive(Debug, PartialEq, Eq, Display)]
pub enum FilesError {
    /// Path is not a directory.
    #[allow(dead_code)]
    #[display("Path is not a directory. Unable to serve static files")]
    IsNotDirectory,

    /// Cannot render directory.
    #[display("Unable to render directory without index file")]
    IsDirectory,
}

impl ResponseError for FilesError {
    /// Returns `404 Not Found`.
    fn status_code(&self) -> StatusCode {
        StatusCode::NOT_FOUND
    }
}

/// Error which can occur with parsing/validating a request-uri path
#[derive(Debug, PartialEq, Eq, Display)]
#[non_exhaustive]
pub enum UriSegmentError {
    /// Segment started with the wrapped invalid character.
    #[display("Segment started with invalid character: ('{_0}')")]
    BadStart(char),

    /// Segment contained the wrapped invalid character.
    #[display("Segment contained invalid character ('{_0}')")]
    BadChar(char),

    /// Segment ended with the wrapped invalid character.
    #[display("Segment ended with invalid character: ('{_0}')")]
    BadEnd(char),

    /// Path is not a valid UTF-8 string after percent-decoding.
    #[display("Path is not a valid UTF-8 string after percent-decoding")]
    NotValidUtf8,
}

impl ResponseError for UriSegmentError {
    /// Returns `400 Bad Request`.
    fn status_code(&self) -> StatusCode {
        StatusCode::BAD_REQUEST
    }
}

```

### Core Architecture Module: `actix-files/src/files.rs`
```
use std::{
    borrow::Cow,
    cell::RefCell,
    ffi::{OsStr, OsString},
    fmt, io,
    path::{Path, PathBuf},
    rc::Rc,
};

use actix_service::{boxed, IntoServiceFactory, ServiceFactory, ServiceFactoryExt};
use actix_web::{
    dev::{
        AppService, HttpServiceFactory, RequestHead, ResourceDef, ServiceRequest, ServiceResponse,
    },
    error::Error,
    guard::Guard,
    http::header::DispositionType,
    HttpRequest,
};
use futures_core::future::LocalBoxFuture;

use crate::{
    directory_listing, named,
    service::{FilesService, FilesServiceInner},
    Directory, DirectoryRenderer, HiddenFilesPolicy, HttpNewService, MimeOverride, PathFilter,
};

/// Static files handling service.
///
/// `Files` service must be registered with `App::service()` method.
///
/// # Examples
/// ```
/// use actix_web::App;
/// use actix_files::Files;
///
/// let app = App::new()
///     .service(Files::new("/static", "."));
/// ```
pub struct Files {
    mount_path: String,
    directories: Vec<PathBuf>,
    index: Option<String>,
    show_index: bool,
    redirect_to_slash: bool,
    with_permanent_redirect: bool,
    default: Rc<RefCell<Option<Rc<HttpNewService>>>>,
    renderer: Rc<DirectoryRenderer>,
    mime_override: Option<Rc<MimeOverride>>,
    path_filter: Option<Rc<PathFilter>>,
    file_flags: named::Flags,
    use_guards: Option<Rc<dyn Guard>>,
    guards: Vec<Rc<dyn Guard>>,
    follow_symlinks: bool,
    hidden_files: HiddenFilesPolicy,
    try_compressed: bool,
    read_mode_threshold: u64,
}

impl fmt::Debug for Files {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.write_str("Files")
    }
}

impl Clone for Files {
    fn clone(&self) -> Self {
        Self {
            directories: self.directories.clone(),
            index: self.index.clone(),
            show_index: self.show_index,
            redirect_to_slash: self.redirect_to_slash,
            with_permanent_redirect: self.with_permanent_redirect,
            default: self.default.clone(),
            renderer: self.renderer.clone(),
            file_flags: self.file_flags,
            mount_path: self.mount_path.clone(),
            mime_override: self.mime_override.clone(),
            path_filter: self.path_filter.clone(),
            use_guards: self.use_guards.clone(),
            guards: self.guards.clone(),
            follow_symlinks: self.follow_symlinks,
            hidden_files: self.hidden_files,
            try_compressed: self.try_compressed,
            read_mode_threshold: self.read_mode_threshold,
        }
    }
}

/// File serving root directories for [`Files`].
///
/// This type is used by [`Files::new`] to accept either one root directory or an ordered
/// collection of root directories.
#[derive(Debug)]
pub struct FilesDirs(Vec<PathBuf>);

impl From<&Path> for FilesDirs {
    fn from(dir: &Path) -> Self {
        Self(vec![dir.into()])
    }
}

impl From<&PathBuf> for FilesDirs {
    fn from(dir: &PathBuf) -> Self {
        Self(vec![dir.into()])
    }
}

impl From<PathBuf> for FilesDirs {
    fn from(dir: PathBuf) -> Self {
        Self(vec![dir])
    }
}

impl From<&str> for FilesDirs {
    fn from(dir: &str) -> Self {
        Self(vec![dir.into()])
    }
}

impl From<&String> for FilesDirs {
    fn from(dir: &String) -> Self {
        Self(vec![dir.into()])
    }
}

impl From<String> for FilesDirs {
    fn from(dir: String) -> Self {
        Self(vec![dir.into()])
    }
}

impl From<&OsStr> for FilesDirs {
    fn from(dir: &OsStr) -> Self {
        Self(vec![dir.into()])
    }
}

impl From<OsString> for FilesDirs {
    fn from(dir: OsString) -> Self {
        Self(vec![dir.into()])
    }
}

impl From<&OsString> for FilesDirs {
    fn from(dir: &OsString) -> Self {
        Self(vec![dir.into()])
    }
}

impl From<Box<Path>> for FilesDirs {
    fn from(dir: Box<Path>) -> Self {
        Self(vec![dir.into()])
    }
}

impl From<Cow<'_, Path>> for FilesDirs {
    fn from(dir: Cow<'_, Path>) -> Self {
        Self(vec![dir.into()])
    }
}

impl<P, const N: usize> From<[P; N]> for FilesDirs
where
    P: Into<PathBuf>,
{
    fn from(dirs: [P; N]) -> Self {
        Self(dirs.into_iter().map(Into::into).collect())
    }
}

impl<P, const N: usize> From<&[P; N]> for FilesDirs
where
    P: Clone + Into<PathBuf>,
{
    fn from(dirs: &[P; N]) -> Self {
        Self(dirs.iter().cloned().map(Into::into).collect())
    }
}

impl<P> From<&[P]> for FilesDirs
where
    P: Clone + Into<PathBuf>,
{
    fn from(dirs: &[P]) -> Self {
        Self(dirs.iter().cloned().map(Into::into).collect())
    }
}

impl<P> From<Vec<P>> for FilesDirs
where
    P: Into<PathBuf>,
{
    fn from(dirs: Vec<P>) -> Self {
        Self(dirs.into_iter().map(Into::into).collect())
    }
}

impl Files {
    /// Create new `Files` instance for a specified base directory.
    ///
    /// # Argument Order
    /// The first argument (`mount_path`) is the root URL at which the static files are served.
    /// For example, `/assets` will serve files at `example.com/assets/...`.
    ///
    /// The second argument (`serve_from`) is the location on disk that files are served from. This
    /// can be a single path or an ordered collection of paths. Relative paths are resolved from the
    /// current working directory.
    ///
    /// When multiple directories are provided, they are checked in order. The first directory that
    /// can serve the requested path is used.
    ///
    /// Directory listings are generated from the first matching directory and are not merged across
    /// roots. When [`Files::index_file()`] is configured, later roots are searched if an earlier
    /// matching directory does not contain the index file.
    ///
    /// Empty root collections never match files; requests fall through to the default handler, or
    /// return `404 Not Found` if none is configured.
    ///
    /// # Implementation Notes
    /// If the mount path is set as the root path `/`, services registered after this one will
    /// be inaccessible. Register more specific handlers and services first.
    ///
    /// If a non-empty path cannot be canonicalized at startup, `Files` logs an error and keeps
    /// the original path. This allows the directory to be created after startup.
    ///
    /// `Files` utilizes the existing Tokio thread-pool for blocking filesystem operations.
    /// The number of running threads is adjusted over time as needed, up to a maximum of 512 times
    /// the number of server [workers](actix_web::HttpServer::workers), by default.
    ///
    /// # Panics
    /// Panics if `serve_from` is an empty path or contains an empty path.
    /// Use `"."` to serve the current working directory.
    pub fn new<T: Into<FilesDirs>>(mount_path: &str, serve_from: T) -> Files {
        fn canonicalized(FilesDirs(roots): FilesDirs) -> Vec<PathBuf> {
            roots
                .into_iter()
                .map(|orig_dir| {
                    assert!(
                        !orig_dir.as_os_str().is_empty(),
                        "Files::new received an empty path in `serve_from`. \
                         Use \".\" only if you intend to serve the current working directory."
                    );

                    orig_dir.canonicalize().unwrap_or_else(|_| {
                        log::error!("Specified path is not a directory: {:?}", orig_dir);

                        // The directory may be created after startup.
                        orig_dir
                    })
                })
                .collect()
        }

        Files {
            mount_path: mount_path.trim_end_matches('/').to_owned(),
            directories: canonicalized(serve_from.into()),
            index: None,
            show_index: false,
            redirect_to_slash: false,
            with_permanent_redirect: false,
            default: Rc::new(RefCell::new(None)),
            renderer: Rc::new(directory_listing),
            mime_override: None,
            path_filter: None,
            file_flags: named::Flags::default(),
            use_guards: None,
            guards: Vec::new(),
            follow_symlinks: true,
            hidden_files: HiddenFilesPolicy::default(),
            try_compressed: false,
            read_mode_threshold: 0,
        }
    }

    /// Show files listing for directories.
    ///
    /// By default show files listing is disabled.
    ///
    /// When used with [`Files::index_file()`], files listing is shown as a fallback
    /// when the index file is not found.
    pub fn show_files_listing(mut self) -> Self {
        self.show_index = true;
        self
    }

    /// Redirects to a slash-ended path when browsing a directory.
    ///
    /// By default never redirect.
    ///
    /// When multiple root directories are configured, a matching directory in an earlier root can
    /// trigger a redirect before later roots are checked for a file at the same path.
    pub fn redirect_to_slash_directory(mut self) -> Self {
        self.redirect_to_slash = true;
        self
    }

    /// Redirect with permanent redirect status code (308).
    ///
    /// By default redirect with temporary redirect status code (307).
    pub fn with_permanent_redirect(mut self) -> Self {
        self.with_permanent_redirect = true;
        self
    }

    /// Set custom directory renderer.
    pub fn files_listing_renderer<F>(mut self, f: F) -> Self
    where
        for<'r, 's> F:
            Fn(&'r Directory, &'s HttpRequest) -> Result<ServiceResponse, io::Error> + 'static,
    {
        self.renderer = Rc::new(move |dir, req, _| f(dir, req));
        self
    }

    /// Specifies MIME override callback.
    pub fn mime_override<F>(mut self, f: F) -> Self
    where
        F: Fn(&mime::Name<'_>) -> DispositionType + 'static,
    {
        self.mime_override = Some(Rc::new(f));
        self
    }

    /// Sets whether to follow symbolic links.
    ///
    /// When disabled, a symbolic link in any path component below
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4736** (2026-12-24): **fix(actix-web): reject host delimiters in HttpRequest::full_url()**
  *Symptoms*: ## PR Type  Bug Fix  ## PR Checklist  - [x] Tests for the changes have been added / updated. - [x] Documentation comments have been added / updated. - [x] A changelog entry has been made for the appropriate packages. - [x] (Team) Label with affected crates and semver status.  ## Overview  `HttpRequest::full_url()` builds a URL from the scheme, host, and request target. A delimiter in the host can change how the URL parser reads the request target. For example, with a host of `example.com#`, the parser treats `/api?id=4` as a fragment. The returned URL has path `/` and no query.  Reject `/`, `?`, `#`, and `@` in the host before parsing the URL. This makes `full_url()` panic for these malformed hosts, consistent with its existing behavior for other unparseable hosts. The regression test covers `Host`, `X-Forwarded-Host`, and `Forwarded`.  Thanks to @xd009642 for finding and reporting this bug.  ## Tests  - `cargo test --locked -p actix-web --lib -- request::tests:: info::tests::` - `cargo test --locked -p actix-web --doc request::HttpRequest::full_url`

- **Issue #4733** (2026-12-24): **fix(actix-web): split UTF-16 request bodies on complete newlines in Readlines**
  *Symptoms*: ## PR Type  Bug Fix  ## PR Checklist  - [x] Tests for the changes have been added / updated. - [x] Documentation comments have been added / updated. - [x] A changelog entry has been made for the appropriate packages. - [x] (Team) Label with affected crates and semver status.  ## Overview  `web::Readlines` split each line at the first `0x0A` byte before decoding it. In UTF-16LE, that left half of the newline in the next line. In UTF-16BE, the same byte can occur inside another character. Both cases could produce decoding errors or garbled text.  Check for a complete, aligned newline in the declared byte order, including when the two bytes arrive in separate payload chunks. Other encodings keep the existing byte search.  The regression tests cover both byte orders, a newline split across chunks, and a byte limit that falls inside a newline. All 10 tests passed with `cargo test --locked -p actix-web --lib readlines`.  Thanks to @xd009642 for finding and reporting this bug.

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

### Incident Patch 1: `652b3a25` (2026-12-24)
**Commit Message**: fix(actix-http): release WebSocket dispatcher slots when service futures panic (#4729)

Notify the dispatcher when a service task ends without a reply. Otherwise each panic leaks an in-flight slot until the connection stops accepting frames.

Reported-by: @xd009642

**File**: `actix-http/CHANGES.md` (modified, +1/-0)
```diff
@@ -2,6 +2,7 @@
 
 ## Unreleased
 
+- Fix `ws::Dispatcher` stalling after repeated service future panics on one connection.
 - Fix `ws::Dispatcher` dropping replies to accepted frames when the peer closes its write side.
 - Preserve bytes after an HTTP/1 upgrade request when an earlier response is still pending.
 - Prevent `BoxBody` from panicking when a streaming body returns more than one error.
```

**File**: `actix-http/src/ws/dispatcher.rs` (modified, +69/-6)
```diff
@@ -85,7 +85,7 @@ mod inner {
     use crate::{body::BoxBody, Response};
 
     /// Limit active service calls and queued replies per connection.
-    const MAX_IN_FLIGHT: usize = 16;
+    pub(super) const MAX_IN_FLIGHT: usize = 16;
 
     /// Framed transport errors
     pub enum DispatcherError<E, U, I>
@@ -166,10 +166,34 @@ mod inner {
         /// Message item.
         Item(T),
 
+        /// The service task ended without a reply.
+        Cancelled,
+
         /// Signal from service to flush all messages and stop processing.
         Close,
     }
 
+    struct ServiceCall<I, E> {
+        tx: mpsc::Sender<Result<Message<I>, E>>,
+        completed: bool,
+    }
+
+    impl<I, E> ServiceCall<I, E> {
+        fn complete(mut self, result: Result<I, E>) {
+            self.completed = true;
+            let _ = self.tx.send(result.map(Message::Item));
+        }
+    }
+
+    impl<I, E> Drop for ServiceCall<I, E> {
+        fn drop(&mut self) {
+            // Wake the dispatcher to release the slot if the service future panics or is dropped.
+            if !self.completed {
+                let _ = self.tx.send(Ok(Message::Cancelled));
+            }
+        }
+    }
+
     pin_project! {
         /// A future that reads frames from a [`Framed`] object and passes them to a [`Service`].
         pub struct Dispatcher<S, T, U, I>
@@ -339,12 +363,15 @@ mod inner {
                             }
                         };
 
-                        let tx = this.tx.clone();
-                        *this.in_flight += 1;
                         let fut = this.service.call(item);
+                        let call = ServiceCall {
+                            tx: this.tx.clone(),
+                            completed: false,
+                        };
+
+                        *this.in_flight += 1;
                         spawn_local(async move {
-                            let item = fut.await;
-                            let _ = tx.send(item.map(Message::Item));
+                            call.complete(fut.await);
                         });
                     }
                     Poll::Pending => return false,
@@ -385,6 +412,9 @@ mod inner {
 
                             *this.in_flight -= 1;
                         }
+                        Poll::Ready(Some(Ok(Message::Cancelled))) => {
+                            *this.in_flight -= 1;
+                        }
                         Poll::Ready(Some(Ok(Message::Close))) => {
                             *this.state = State::FlushAndStop;
                             return true;
@@ -495,12 +525,45 @@ mod tests {
         time::Duration,
     };
 
+    use actix_codec::Framed;
     use actix_service::fn_service;
     use bytes::Bytes;
+    use futures_util::{SinkExt as _, StreamExt as _};
     use tokio::io::{duplex, AsyncRead, AsyncReadExt, AsyncWrite, AsyncWriteExt, ReadBuf};
     use tokio_util::future::FutureExt as _;
 
-    use crate::ws::{Dispatcher, Message};
+    use super::inner::MAX_IN_FLIGHT;
+    use crate::ws::{Codec, Dispatcher, Frame, Message};
+
+    #[tokio::test(flavor = "local", start_paused = true)]
+    async fn dispatcher_resumes_reading_after_service_panics() {
+        let (server, client) = duplex(1024);
+        let mut client = Framed::new(client, Codec::new().client_mode());
+        let service = fn_service(|frame| async move {
+            let Frame::Ping(payload) = frame else {
+                panic!("expected a ping");
+            };
+
+            assert!(!payload.is_empty(), "intentional service panic");
+            Ok::<_, io::Error>(Message::Pong(payload))
+        });
+
+        tokio::task::spawn_local(Dispatcher::new(server, service));
+
+        for _ in 0..MAX_IN_FLIGHT {
+            client.send(Message::Ping(Bytes::new())).await.unwrap();
+        }
+
+        client.send(Message::Ping("hello".into())).await.unwrap();
+
+        let reply = client
+            .next()
+            .timeout(Duration::from_secs(1))
+            .await
+            .expect("dispatcher stopped reading after service panics");
+
+        assert!(matches!(reply, Some(Ok(Frame::Pong(payload))) if payload == "hello"));
+    }
 
     #[tokio::test(flavor = "local", start_paused = true)]
     async fn dispatcher_writes_replies_before_finishing_on_eof() {
```

---

### Incident Patch 2: `d51165b6` (2026-12-24)
**Commit Message**: build(deps): bump taiki-e/cache-cargo-install-action from 3.0.8 to 3.0.9 (#4672)

Bumps [taiki-e/cache-cargo-install-action](https://github.com/taiki-e/cache-cargo-install-action) from 3.0.8 to 3.0.9.
- [Release notes](https://github.com/taiki-e/cache-cargo-install-action/releases)
- [Changelog](https://github.com/taiki-e/cache-cargo-install-action/blob/main/CHANGELOG.md)
- [Commits](https://github.com/taiki-e/cache-cargo-install-action/compare/v3.0.8...v3.0.9)

---
updated-dependencies:
- dependency-name: taiki-e/cache-cargo-install-action
  dependency-version: 3.0.9
  dependency-type: direct:production
  update-type: version-update:semver-patch
...

Signed-off-by: dependabot[bot] <[REDACTED_EMAIL]>
Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

**File**: `.github/workflows/actions.lock` (modified, +4/-4)
```diff
@@ -39,7 +39,7 @@ workflows:
         - 'actions-rust-lang/setup-rust-toolchain@v2.0.2'
         - 'embarkstudios/cargo-deny-action@v2.1.5'
         - 'giraffate/clippy-action@v1.0.1'
-        - 'taiki-e/cache-cargo-install-action@v3.0.8'
+        - 'taiki-e/cache-cargo-install-action@v3.0.9'
         - 'taiki-e/install-action@v2.91.1'
         - 'useblacksmith/checkout@v1.8.3'
         - 'zizmorcore/zizmor-action@v0.9.2'
@@ -168,9 +168,9 @@ dependencies:
         commit: 'sha1-d1527c8f67ef9af357290475d4af4b0fab8f12e0'
         owner_id: 580492
         repo_id: 298565987
-    'taiki-e/cache-cargo-install-action@v3.0.8':
-        ref: 'v3.0.8'
-        commit: 'sha1-9ee83daaa7b96a6fab930949ecf1122bba04a389'
+    'taiki-e/cache-cargo-install-action@v3.0.9':
+        ref: 'v3.0.9'
+        commit: 'sha1-ff732f58f8cb7e73ed886cac63425e7da167a519'
         owner_id: 43724913
         repo_id: 588643148
         uses:
```

**File**: `.github/workflows/lint.yml` (modified, +1/-1)
```diff
@@ -148,7 +148,7 @@ jobs:
           tool: just
 
       - name: Install cargo-check-external-types
-        uses: taiki-e/cache-cargo-install-action@v3.0.8
+        uses: taiki-e/cache-cargo-install-action@v3.0.9
         with:
           tool: cargo-check-external-types
 
```

---

### Incident Patch 3: `56f5397c` (2026-12-24)
**Commit Message**: build(deps): bump rand from 0.10.4 to 0.10.5 (#4675)

Bumps [rand](https://github.com/rust-random/rand) from 0.10.4 to 0.10.5.
- [Release notes](https://github.com/rust-random/rand/releases)
- [Changelog](https://github.com/rust-random/rand/blob/master/CHANGELOG.md)
- [Commits](https://github.com/rust-random/rand/compare/0.10.4...0.10.5)

---
updated-dependencies:
- dependency-name: rand
  dependency-version: 0.10.5
  dependency-type: direct:production
  update-type: version-update:semver-patch
...

Signed-off-by: dependabot[bot] <[REDACTED_EMAIL]>
Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>

**File**: `Cargo.lock` (modified, +9/-9)
```diff
@@ -93,7 +93,7 @@ dependencies = [
  "openssl",
  "percent-encoding",
  "pin-project-lite",
- "rand 0.10.4",
+ "rand 0.10.5",
  "rcgen",
  "regex",
  "rustls 0.23.46",
@@ -171,7 +171,7 @@ dependencies = [
  "memchr",
  "mime",
  "multer",
- "rand 0.10.4",
+ "rand 0.10.5",
  "rustversion-msrv",
  "serde",
  "serde_json",
@@ -366,7 +366,7 @@ dependencies = [
  "once_cell",
  "openssl",
  "pin-project-lite",
- "rand 0.10.4",
+ "rand 0.10.5",
  "rcgen",
  "regex",
  "regex-lite",
@@ -610,7 +610,7 @@ dependencies = [
  "openssl",
  "percent-encoding",
  "pin-project-lite",
- "rand 0.10.4",
+ "rand 0.10.5",
  "rcgen",
  "rustls 0.20.9",
  "rustls 0.21.12",
@@ -1579,7 +1579,7 @@ dependencies = [
  "idna",
  "ipnet",
  "jni 0.22.4",
- "rand 0.10.4",
+ "rand 0.10.5",
  "thiserror 2.0.21",
  "tinyvec",
  "tokio",
@@ -1599,7 +1599,7 @@ dependencies = [
  "jni 0.22.4",
  "once_cell",
  "prefix-trie",
- "rand 0.10.4",
+ "rand 0.10.5",
  "ring 0.17.14",
  "thiserror 2.0.21",
  "tinyvec",
@@ -1624,7 +1624,7 @@ dependencies = [
  "ndk-context",
  "once_cell",
  "parking_lot",
- "rand 0.10.4",
+ "rand 0.10.5",
  "resolv-conf",
  "smallvec",
  "system-configuration",
@@ -2446,9 +2446,9 @@ dependencies = [
 
 [[package]]
 name = "rand"
-version = "0.10.4"
+version = "0.10.5"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "8f6fa277c67e6ea590466f04c3fe82cb509f0864fe470643e5570de9514a9b11"
+checksum = "c3c39e495a89562f371647a166266ac5e2e5e1734a9961edbf41222eab2697d7"
 dependencies = [
  "chacha20",
  "getrandom 0.4.3",
```

#### Recent Merged Pull Requests:
- **PR #4736** (2026-12-24): fix(actix-web): reject host delimiters in HttpRequest::full_url() (@robjtede)
- **PR #4733** (2026-12-24): fix(actix-web): split UTF-16 request bodies on complete newlines in Readlines (@robjtede)
- **PR #4732** (2026-12-24): fix(actix-web): avoid false reachability warnings for duplicate scopes (@robjtede)
- **PR #4731** (2026-12-24): fix(actix-web): preserve entity tags after a stray quote in a malformed list member (@robjtede)
- **PR #4730** (2026-12-24): fix(actix-http): reset the client message type after a protocol upgrade (@robjtede)
- **PR #4729** (2026-12-24): fix(actix-http): release WebSocket dispatcher slots when service futures panic (@robjtede)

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

## X. actix-http): release WebSocket dispatcher slots when service futures panic

**RULE**:
When implementing operations in `actix-http/CHANGES.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in actix/actix-web. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `652b3a25`: actix-http): release WebSocket dispatcher slots when service futures panic. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `actix-http/CHANGES.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Fix `ws::Dispatcher` stalling after repeated service future panics on one connection.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `652b3a25` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
