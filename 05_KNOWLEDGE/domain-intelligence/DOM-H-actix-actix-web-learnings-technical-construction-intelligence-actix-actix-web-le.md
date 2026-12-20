# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: actix-actix-web-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "actix-actix-web-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T05:56:57.061Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-actix-actix-web-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [actix-actix-web-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T05:56:57.061Z`  
> **Learning ID**: `LEARN-EVO-actix-actix-web-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from actix-actix-web-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/actix-actix-web-learnings.md`  
> **Source**: github ([https://github.com/actix/actix-web](https://github.com/actix/actix-web))  
> **Source Version**: `1ff7db5e`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-20T05:56:35.018Z  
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
> **Harvest Timestamp**: 2026-12-20T05:56:35.007Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `actix/actix-web`
- **Description**: Actix Web is a powerful, pragmatic, and extremely fast web framework for Rust.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 25042 stars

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
            split_list_elements(h.as_bytes())
                .filter_map(|item| std::str::from_utf8(item).ok())
                .map(|item| item.trim_matches([' ', '\t']))
                .filter(|item| !item.is_empty())
                .filter_map(|item| item.parse().ok()),
        );
    }

    Ok(result)
}

/// Splits a field value on the commas that are outside quoted strings.
///
/// A backslash inside a quoted string escapes the next character (a quoted-pair), so an
/// escaped double quote does not end the quoted string.
fn split_list_elements(value: &[u8]) -> impl Iterator<Item = &[u8]> {
    let mut quoted = false;
    let mut escaped = false;

    value.split(move |&byte| {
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
            r#""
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
        File { file: Option<File>, },
        Future { #[pin] fut: Fut },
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
        state: ChunkedReadFileState::File { file: Some(file) },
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
            ChunkedReadFileStateProj::File { file } => {
                let size = *this.size;
                let offset = *this.offset;
                let counter = *this.counter;

                if size == counter {
                    Poll::Ready(None)
                } else {
                    let max_bytes = cmp::min(size.saturating_sub(counter), 65_536) as usize;

                    let file = file
                        .take()
                        .expect("ChunkedReadFile polled after completion");

                    let fut = (this.callback)(file, offset, max_bytes, *this.read_mode);

                    this.state
                        .project_replace(ChunkedReadFileState::Future { fut });

                    self.poll_next(cx)
                }
            }
            ChunkedReadFileStateProj::Future { fut } => {
                let (file, bytes) = ready!(fut.poll(cx))?;

                this.state
                    .project_replace(ChunkedReadFileState::File { file: Some(file) });

                *this.offset += bytes.len() as u64;
                *this.counter += bytes.len() as u64;

                Poll::Ready(Some(Ok(bytes)))
            }
        }
    }
}

```

### Core Architecture Module: `actix-files/src/directory.rs`
```
use std::{
    fmt::Write,
    fs::DirEntry,
    io,
    path::{Path, PathBuf},
};

use actix_web::{dev::ServiceResponse, HttpRequest, HttpResponse};
use percent_encoding::{utf8_percent_encode, AsciiSet, NON_ALPHANUMERIC};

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

/// Returns a percent encoded file URL path escaped for an HTML attribute.
///
/// ```plain
/// " => &quot;
/// & => &amp;
/// ' => &#x27;
/// < => &lt;
/// > => &gt;
/// ```
macro_rules! encode_file_url {
    ($path:ident) => {
        v_html5escape::escape_fmt(
            &$path
                .split('/')
                .map(|segment| utf8_percent_encode(segment, PATH_SEGMENT).to_string())
                .collect::<Vec<_>>()
                .join("/"),
        )
        .to_string()
    };
}

/// Returns HTML entity encoded formatter.
///
/// ```plain
/// " => &quot;
/// & => &amp;
/// ' => &#x27;
/// < => &lt;
/// > => &gt;
/// / => &#x2f;
/// ```
macro_rules! encode_file_name {
    ($entry:ident) => {
        v_htmlescape::escape_fmt(&$entry.file_name().to_string_lossy())
    };
}

pub(crate) fn directory_listing(
    dir: &Directory,
    req: &HttpRequest,
    path_filter: Option<&PathFilter>,
) -> Result<ServiceResponse, io::Error> {
    let index_of = format!("Index of {}", req.path());
    let mut body = String::new();
    let base = Path::new(req.path());

    for entry in dir.path.read_dir()? {
        if dir.is_visible(&entry) {
            let entry = entry.unwrap();
            let entry_path = entry.path();

            if let Some(filter) = path_filter {
                let Ok(relative_path) = entry_path.strip_prefix(&dir.base) else {
                    continue;
                };

                if !filter(relative_path, req.head()) {
                    continue;
                }
            }

            let p = match entry_path.strip_prefix(&dir.path) {
                Ok(p) if cfg!(windows) => base.join(p).to_string_lossy().replace('\\', "/"),
                Ok(p) => base.join(p).to_string_lossy().into_owned(),
                Err(_) => continue,
            };

            // if file is a directory, add '/' to the end of the name
            if let Ok(metadata) = entry.metadata() {
                if metadata.is_dir() {
                    let _ = write!(
                        body,
                        "<li><a href=\"{}\">{}/</a></li>",
                        encode_file_url!(p),
                        encode_file_name!(entry),
                    );
                } else {
                    let _ = write!(
                        body,
                        "<li><a href=\"{}\">{}</a></li>",
                        encode_file_url!(p),
                        encode_file_name!(entry),
                    );
                }
            } else {
                continue;
            }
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
- **Issue #4599** (2026-12-20): **fix(awc): bound the wait for 100 Continue**
  *Symptoms*: ## PR Type  Bug fix  ## PR Checklist  - [x] Tests for the changes have been added / updated. - [x] Documentation comments have been added / updated where applicable. No public API changes. - [x] A changelog entry has been made for the appropriate packages. - [x] (Team) Label with affected crates and semver status.  ## Overview  A server can omit `100 Continue`. Waiting indefinitely would leave the upload stalled until the request timed out.  For HTTP/1.1 requests with `Expect: 100-continue`, send the body after a 100 or a one-second wait. A final response during that wait stops the upload. Track whether the request completed so the connection pool never reuses a socket after a skipped body.  The one-second limit is a client choice. [RFC 9110 §10.1.1](https://www.rfc-editor.org/info/rfc9110#section-10.1.1) permits the client to proceed without a 100.  The new tests cover a silent server and a 417 after Early Hints.  Second of three PRs for #2109. Builds on #4598 and prepares the upload state used by #4596.  ## Verification  - `cargo test --locked --all-features -p awc` passed. - The `actix-http` integration tests `content_length` and `h1_expect` passed.

- **Issue #4598** (2026-12-20): **fix(awc): skip interim HTTP/1 responses**
  *Symptoms*: ## PR Type  Bug fix  ## PR Checklist  - [x] Tests for the changes have been added / updated. - [x] Documentation comments have been added / updated where applicable. No public API changes. - [x] A changelog entry has been made for the appropriate packages. - [x] (Team) Label with affected crates and semver status.  ## Overview  An HTTP/1 server can send several informational responses before the final response. Previously, `awc` could return the first `103 Early Hints` to the caller or mistake it for the end of an `Expect: 100-continue` exchange.  Read through interim responses on ordinary requests and tunnels. Preserve `101 Switching Protocols` and surface `100 Continue` to the upload when it is waiting for permission to send. Bound the work per poll.  The tests cover repeated hints, an unknown 1xx status, header isolation, and hints on both sides of a 100. The server's `content_length` test now reads the first response head directly because its fixture sends no final response after 100 or 102.  First of three PRs for #2109. The next layer bounds the wait for 100 Continue. The final layer, #4596, reads responses during uploads.  ## Verification  - `cargo test --locked --all-features -p awc` passed. - The `actix-http` integration tests `content_length` and `h1_expect` passed.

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

### Incident Patch 1: `9f52ba61` (2026-12-19)
**Commit Message**: fix(actix-http): limit buffering of pipelined HTTP/1 responses without a body (#4590)

* fix(actix-http): limit buffering of pipelined HTTP/1 responses without a body

* refactor(actix-http): reuse the HTTP/1 response drain loop for empty responses

* refactor(actix-http): track read EOF in the HTTP/1 dispatcher flags

* refactor(actix-http): reuse READ_DISCONNECT for HTTP/1 EOF

Stop socket reads at EOF and let the decoder finish buffered requests unless a dispatch error prevents it. Keep the connection active while a blocked flush stalls the pipeline.

* docs(actix-http): explain HTTP/1 pipeline backpressure and EOF handling

* refactor(actix-http): rename HTTP/1 dispatcher state to NoActiveRequest

Clarify that a completed response can leave queued requests and buffered output. Explain why a newly decoded request must wait for older requests in the queue.

* test(actix-http): cover a partial pipelined request head at EOF

Verify that blocked writes delay the second request and that the dispatcher closes after both complete responses without sending a 400 for the partial head. Document why the idle check allows buffered input at EOF.

* docs(actix-http): explain when HTTP/1 reque

**File**: `actix-http/CHANGES.md` (modified, +1/-0)
```diff
@@ -2,6 +2,7 @@
 
 ## Unreleased
 
+- Apply the HTTP/1 write buffer watermark to pipelined responses without a body.
 - Return `ParseError::Incomplete` if the connection closes partway through an HTTP/1 response head.
 
 ## 3.23.2
```

**File**: `actix-http/src/h1/dispatcher.rs` (modified, +131/-75)
```diff
@@ -59,7 +59,7 @@ bitflags! {
         /// Set if in shutdown procedure.
         const SHUTDOWN         = 0b0000_1000;
 
-        /// Set if read-half is disconnected.
+        /// Stop reading from the socket. At EOF, buffered requests can still be decoded.
         const READ_DISCONNECT  = 0b0001_0000;
 
         /// Set if write-half is disconnected.
@@ -189,7 +189,7 @@ pin_project! {
         // Encoded response heads and buffered body chunks, in wire order.
         //
         // Includes small fixed-length chunks and chunks from chunked or close-delimited bodies.
-        // Encoding a chunk can grow this buffer beyond `h1_write_buffer_size`.
+        // Encoding one head or chunk can grow this buffer beyond `h1_write_buffer_size`.
         // These bytes are written before any pending bytes in `write_body`.
         write_buf: BytesMut,
 
@@ -252,7 +252,9 @@ pin_project! {
         X: Service<Request, Response = Request>,
         B: MessageBody,
     {
-        None,
+        /// No service call or response body is in progress. The dispatcher can still have
+        /// requests in the queue, undecoded input, or response bytes waiting to be written.
+        NoActiveRequest,
         ExpectCall { #[pin] fut: X::Future },
         ServiceCall { #[pin] fut: S::Future },
         SendPayload { #[pin] body: B },
@@ -266,8 +268,8 @@ where
     X: Service<Request, Response = Request>,
     B: MessageBody,
 {
-    pub(super) fn is_none(&self) -> bool {
-        matches!(self, State::None)
+    pub(super) fn has_no_active_request(&self) -> bool {
+        matches!(self, State::NoActiveRequest)
     }
 }
 
@@ -279,7 +281,7 @@ where
 {
     fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
         match self {
-            Self::None => write!(f, "State::None"),
+            Self::NoActiveRequest => write!(f, "State::NoActiveRequest"),
             Self::ExpectCall { .. } => f.debug_struct("State::ExpectCall").finish_non_exhaustive(),
             Self::ServiceCall { .. } => {
                 f.debug_struct("State::ServiceCall").finish_non_exhaustive()
@@ -335,7 +337,7 @@ where
                     config: config.clone(),
                     error: None,
 
-                    state: State::None,
+                    state: State::NoActiveRequest,
                     payload: None,
                     payload_drainable: false,
                     messages: VecDeque::new(),
@@ -377,8 +379,12 @@ where
     U: Service<(Request, Framed<T, Codec>), Response = ()>,
     U::Error: fmt::Display,
 {
-    fn can_read(&self, cx: &mut Context<'_>) -> bool {
-        if self.flags.contains(Flags::READ_DISCONNECT) {
+    fn pipeline_needs_flush(&self) -> bool {
+        self.state.has_no_active_request() && self.write_buf.len() >= self.h1_write_buffer_size
+    }
+
+    fn can_decode(&self, cx: &mut Context<'_>) -> bool {
+        if self.error.is_some() {
             false
         } else if let Some(ref info) = self.payload {
             matches!(
@@ -615,7 +621,7 @@ where
                     this.flags.insert(Flags::FINISHED);
                 }
 
-                this.state.set(State::None);
+                this.state.set(State::NoActiveRequest);
             }
             _ => self
                 .as_mut()
@@ -666,7 +672,7 @@ where
                     this.flags.insert(Flags::FINISHED);
                 }
 
-                this.state.set(State::None);
+                this.state.set(State::NoActiveRequest);
             }
             _ => self
                 .as_mut()
@@ -695,7 +701,7 @@ where
         'res: loop {
             let mut this = self.as_mut().project();
             match this.state.as_mut().project() {
-                StateProj::None if this.flags.contains(Flags::DRAINING) => {
+                StateProj::NoActiveRequest if this.flags.contains(Flags::DRAINING) => {
                     this.messages.clear();
                     this.flags.remove(Flags::KEEP_ALIVE);
 
@@ -706,8 +712,18 @@ where
                     return Ok(PollResponse::DoNothing);
                 }
 
-                // no future is in InnerDispatcher state; pop next message
-                StateProj::None => match this.messages.pop_front() {
+                // For a response without a body, encoding the status line and headers returns
+                // us to State::NoActiveRequest. This skips the watermark check in the payload loop.
+                // Check here before taking another request from the queue so that a series of
+                // empty responses cannot keep growing the write buffer while writes are blocked.
+                StateProj::NoActiveRequest
+                    if this.write_buf.len() >= *this.h1_write_buffer_size =>
+                {
+                    return Ok(PollResponse::DrainWriteBuf);
+                }
+
+                // The dispatcher can now start the next queued request.
+                StateProj::NoActiveRequest => match this.messages.pop_front() {
   
```

**File**: `actix-http/src/h1/dispatcher_buffer_tests.rs` (modified, +181/-8)
```diff
@@ -1,26 +1,28 @@
 use std::{cell::Cell, convert::Infallible, pin::pin};
 
 use actix_service::fn_service;
+use futures_util::task::noop_waker_ref;
+use memchr::memmem;
 use tokio::io::ReadBuf;
-use tokio_test::assert_pending;
+use tokio_test::{assert_pending, assert_ready_ok};
 
 use super::*;
 use crate::{
     body::BodyStream,
     config::ServiceConfigBuilder,
     h1::{ExpectHandler, UpgradeHandler},
-    test::TestBuffer,
+    test::{test_services::ok_service, TestBuffer, TestSeqBuffer},
 };
 
 /// Stops accepting writes after a shared byte budget is exhausted.
 ///
 /// The test can restore the budget and poll the dispatcher again, as if the socket became writable.
-struct LimitedWriter {
-    io: TestBuffer,
+struct LimitedWriter<T> {
+    io: T,
     allowance: Rc<Cell<usize>>,
 }
 
-impl AsyncRead for LimitedWriter {
+impl<T: AsyncRead + Unpin> AsyncRead for LimitedWriter<T> {
     fn poll_read(
         mut self: Pin<&mut Self>,
         cx: &mut Context<'_>,
@@ -30,7 +32,7 @@ impl AsyncRead for LimitedWriter {
     }
 }
 
-impl AsyncWrite for LimitedWriter {
+impl<T: AsyncWrite + Unpin> AsyncWrite for LimitedWriter<T> {
     fn poll_write(
         mut self: Pin<&mut Self>,
         cx: &mut Context<'_>,
@@ -109,7 +111,7 @@ async fn check_buffer_retention(body_len: usize, threshold: usize, partial: bool
         OnConnectData::default(),
     );
     let mut dispatcher = pin!(dispatcher);
-    let mut cx = Context::from_waker(futures_util::task::noop_waker_ref());
+    let mut cx = Context::from_waker(noop_waker_ref());
 
     // Pending is expected even after a complete response: the keep-alive
     // connection stays open and waits for another request.
@@ -227,6 +229,177 @@ async fn buffer_above_configured_write_watermark_released() {
     check_buffer_retention(512 * 1024, 256 * 1024, false, true).await;
 }
 
+fn pipeline_dispatcher<S, B>(
+    io: TestSeqBuffer,
+    allowance: Rc<Cell<usize>>,
+    threshold: usize,
+    service: S,
+) -> Dispatcher<LimitedWriter<TestSeqBuffer>, S, B, ExpectHandler, UpgradeHandler>
+where
+    S: Service<Request, Response = Response<B>, Error = Error>,
+    B: MessageBody,
+{
+    Dispatcher::new(
+        LimitedWriter { io, allowance },
+        HttpFlow::new(service, ExpectHandler, None),
+        ServiceConfigBuilder::new()
+            .h1_write_buffer_size(threshold)
+            .build(),
+        None,
+        OnConnectData::default(),
+    )
+}
+
+#[tokio::test(flavor = "local")]
+async fn pipelined_empty_responses_respect_write_buffer_watermark() {
+    check_empty_response_pipeline(false);
+}
+
+#[tokio::test(flavor = "local")]
+async fn pipelined_empty_responses_finish_after_read_eof() {
+    check_empty_response_pipeline(true);
+}
+
+fn check_empty_response_pipeline(half_closed: bool) {
+    const THRESHOLD: usize = 4096;
+    const REQUESTS: usize = 512;
+
+    let request = "GET / HTTP/1.1\r\nHost: localhost\r\n\r\n";
+    let io = TestSeqBuffer::new(request.repeat(REQUESTS).as_str());
+    if half_closed {
+        // The dispatcher sees EOF before the first blocked write.
+        io.close_read();
+    }
+
+    let allowance = Rc::new(Cell::new(0));
+    let dispatcher = pipeline_dispatcher(io.clone(), allowance.clone(), THRESHOLD, ok_service());
+    let mut dispatcher = pin!(dispatcher);
+    let mut cx = Context::from_waker(noop_waker_ref());
+
+    assert_pending!(dispatcher.as_mut().poll(&mut cx));
+
+    let DispatcherState::Normal { inner } = &dispatcher.inner else {
+        panic!()
+    };
+
+    // Only the head that reaches the watermark can extend past it.
+    let head_len = memmem::find(&inner.write_buf, b"\r\n\r\n").unwrap() + 4;
+    assert_eq!(
+        inner.write_buf.len(),
+        THRESHOLD.div_ceil(head_len) * head_len
+    );
+
+    // Drop below the watermark while the rest of the write is still blocked.
+    allowance.set(head_len);
+    assert_pending!(dispatcher.as_mut().poll(&mut cx));
+    assert_eq!(io.write_buf().len(), head_len);
+
+    // No new input is needed to finish the pipeline.
+    allowance.set(usize::MAX);
+
+    let result = dispatcher.as_mut().poll(&mut cx);
+    if half_closed {
+        assert_ready_ok!(result);
+    } else {
+        assert_pending!(result);
+    }
+
+    let responses = io.take_write_buf();
+    assert_eq!(memmem::find_iter(&responses, b"\r\n\r\n").count(), REQUESTS);
+}
+
+#[tokio::test(flavor = "local")]
+async fn incomplete_request_head_at_eof_closes_without_a_400() {
+    // The third request is missing the blank line that terminates the headers.
+    let io = TestSeqBuffer::new(
+        "GET /1 HTTP/1.1\r\nHost: localhost\r\n\r\n\
+         GET /2 HTTP/1.1\r\nHost: localhost\r\n\r\n\
+         GET /3 HTTP/1.1\r\nHost: localhost\r\n",
+    );
+    io.close_read();
+
+    let calls = Cell::new(0);
+    let service = fn_service(|req: Request| {
+        let n = calls.get() + 1;
+        assert_eq!(req.path(), format!("/{n}"));
+        calls.set(n);
+        async { Ok
```

**File**: `actix-http/src/h1/dispatcher_tests.rs` (modified, +2/-2)
```diff
@@ -1167,7 +1167,7 @@ async fn handler_drop_payload() {
         );
 
         if let DispatcherStateProj::Normal { inner } = h1.as_mut().project().inner.project() {
-            assert!(inner.state.is_none());
+            assert!(inner.state.has_no_active_request());
         }
     })
     .await;
@@ -1428,7 +1428,7 @@ async fn allow_half_closed() {
     else {
         panic!("End dispatcher state should be Normal");
     };
-    assert!(inner.state.is_none());
+    assert!(inner.state.has_no_active_request());
 }
 
 #[tokio::test(flavor = "local")]
```

---

### Incident Patch 2: `874ede6e` (2026-12-19)
**Commit Message**: fix(files): apply path_filter to directory listings (#4238)

* fix(files): apply path_filter to directory listings

Directory listings from Files::show_files_listing previously ignored
Files::path_filter, so filtered files still appeared in the index page
even though they could not be fetched.

Attach the filter to Directory and honor it in the default listing
renderer. Custom renderers can use Directory::is_visible_for.

Closes #3207

* fix(files): preserve Directory API when filtering listings

* test(files): consolidate path filter listing tests

Apply review feedback: move the root listing case into the integration
test, cover root and nested listings, a rejected directory entry,
request headers, missing-index fallback and both builder orders in one
place; let dot-files through the filter so the hidden-file rule is
actually exercised; make the public API check a plain test; trim the
custom renderer test to the two-argument callback.

Co-Authored-By: Claude Fable 5.1 <[REDACTED_EMAIL]>

* ci: refresh GitHub Actions lockfile

Synchronize direct and transitive action pins with the workflow updates
inherited from main so PR workflows can pass lockfile validation.
Preserve the exist

**File**: `Cargo.lock` (modified, +1/-0)
```diff
@@ -40,6 +40,7 @@ dependencies = [
  "mime_guess",
  "percent-encoding",
  "pin-project-lite",
+ "static_assertions",
  "tempfile",
  "tokio",
  "tracing",
```

**File**: `actix-files/CHANGES.md` (modified, +4/-0)
```diff
@@ -2,6 +2,10 @@
 
 ## Unreleased
 
+- Apply `Files::path_filter()` to default directory listings. [#3207]
+
+[#3207]: https://github.com/actix/actix-web/issues/3207
+
 ## 0.7.10
 
 - Panic when `Files::new()` is given an empty serving path to prevent leaking files from the current working directory. [GHSA-xj67-r5px-3mrg](https://github.com/actix/actix-web/security/advisories/GHSA-xj67-r5px-3mrg)
```

**File**: `actix-files/Cargo.toml` (modified, +1/-0)
```diff
@@ -40,6 +40,7 @@ winapi-util = "0.1"
 actix-test = "0.1"
 actix-web = "4"
 filetime = "0.2"
+static_assertions = "1"
 tempfile = "3.2"
 tokio = { version = "1.51", features = ["macros", "rt"] }
 tracing = "0.1.30"
```

**File**: `actix-files/src/directory.rs` (modified, +17/-2)
```diff
@@ -9,6 +9,8 @@ use actix_web::{dev::ServiceResponse, HttpRequest, HttpResponse};
 use percent_encoding::{utf8_percent_encode, AsciiSet, NON_ALPHANUMERIC};
 use v_htmlescape::escape_fmt;
 
+use crate::PathFilter;
+
 /// A directory; responds with the generated directory listing.
 #[derive(Debug)]
 pub struct Directory {
@@ -43,7 +45,7 @@ impl Directory {
 }
 
 pub(crate) type DirectoryRenderer =
-    dyn Fn(&Directory, &HttpRequest) -> Result<ServiceResponse, io::Error>;
+    dyn Fn(&Directory, &HttpRequest, Option<&PathFilter>) -> Result<ServiceResponse, io::Error>;
 
 // Leave only RFC 3986 unreserved characters unencoded within each path segment.
 const PATH_SEGMENT: &AsciiSet = &NON_ALPHANUMERIC
@@ -87,6 +89,7 @@ macro_rules! encode_file_name {
 pub(crate) fn directory_listing(
     dir: &Directory,
     req: &HttpRequest,
+    path_filter: Option<&PathFilter>,
 ) -> Result<ServiceResponse, io::Error> {
     let index_of = format!("Index of {}", req.path());
     let mut body = String::new();
@@ -95,7 +98,19 @@ pub(crate) fn directory_listing(
     for entry in dir.path.read_dir()? {
         if dir.is_visible(&entry) {
             let entry = entry.unwrap();
-            let p = match entry.path().strip_prefix(&dir.path) {
+            let entry_path = entry.path();
+
+            if let Some(filter) = path_filter {
+                let Ok(relative_path) = entry_path.strip_prefix(&dir.base) else {
+                    continue;
+                };
+
+                if !filter(relative_path, req.head()) {
+                    continue;
+                }
+            }
+
+            let p = match entry_path.strip_prefix(&dir.path) {
                 Ok(p) if cfg!(windows) => base.join(p).to_string_lossy().replace('\\', "/"),
                 Ok(p) => base.join(p).to_string_lossy().into_owned(),
                 Err(_) => continue,
```

**File**: `actix-files/src/files.rs` (modified, +10/-3)
```diff
@@ -309,7 +309,7 @@ impl Files {
         for<'r, 's> F:
             Fn(&'r Directory, &'s HttpRequest) -> Result<ServiceResponse, io::Error> + 'static,
     {
-        self.renderer = Rc::new(f);
+        self.renderer = Rc::new(move |dir, req, _| f(dir, req));
         self
     }
 
@@ -352,8 +352,15 @@ impl Files {
     /// You can safely join this path with the `serve_from` path to get the real path.
     /// However, the real path may not exist since the filter is called before checking path existence.
     ///
-    /// When a path doesn't pass the filter, [`Files::default_handler`] is called if set, otherwise,
-    /// `404 Not Found` is returned.
+    /// If the filter rejects a request path, the service calls [`Files::default_handler()`] if set.
+    /// Otherwise, it returns `404 Not Found`.
+    ///
+    /// The default listing from [`Files::show_files_listing()`] also applies the filter to each
+    /// visible entry. It passes the path relative to the serving root and the request head for the
+    /// listing. Entry paths can contain non-UTF-8 names. If your filter requires UTF-8, return
+    /// `false` when [`Path::to_str()`] returns `None`. The listing omits rejected entries.
+    ///
+    /// Custom renderers set with [`Files::files_listing_renderer()`] must filter their own entries.
     ///
     /// # Examples
     /// ```
```

**File**: `actix-files/src/lib.rs` (modified, +142/-0)
```diff
@@ -75,6 +75,7 @@ mod tests {
         fmt::Write as _,
         fs,
         ops::Add,
+        panic::{RefUnwindSafe, UnwindSafe},
         path::PathBuf,
         str,
         time::{Duration, SystemTime},
@@ -94,10 +95,13 @@ mod tests {
         web::{self, Bytes},
         App, HttpResponse, Responder,
     };
+    use static_assertions::assert_impl_all;
 
     use super::*;
     use crate::named::File;
 
+    assert_impl_all!(Directory: Send, Sync, UnwindSafe, RefUnwindSafe, Unpin);
+
     #[tokio::test(flavor = "local")]
     async fn test_file_extension_to_mime() {
         let m = file_extension_to_mime("");
@@ -1957,6 +1961,144 @@ mod tests {
         assert!(body.contains("<a href=\"/nested/folder%20%26%20more\">folder &amp; more/</a>"));
     }
 
+    #[test]
+    fn directory_public_api() {
+        let dir = Directory {
+            base: "root".into(),
+            path: "root/sub".into(),
+        };
+        let dir = Directory {
+            path: "root/other".into(),
+            ..dir
+        };
+        let Directory { base, path } = dir;
+
+        assert_eq!(base, Path::new("root"));
+        assert_eq!(path, Path::new("root/other"));
+    }
+
+    /// Paths are relative to the serving root, for both requests and listing entries.
+    fn listing_filter(path: &Path, head: &RequestHead) -> bool {
+        let allow = head.headers.contains_key("x-allow");
+
+        // Listing requests for the root and `sub` pass; the `denied` directory does not.
+        path.as_os_str().is_empty()
+            || path == Path::new("sub")
+            // Dot-files are let through so the listing's own hidden-file rule is exercised.
+            || path == Path::new(".hidden")
+            || path == Path::new("sub/.hidden")
+            || (allow && (path == Path::new("allowed.txt") || path == Path::new("sub/allowed.txt")))
+    }
+
+    #[actix_web::test]
+    async fn default_listing_applies_path_filter() {
+        let root = tempfile::tempdir().unwrap();
+        fs::create_dir(root.path().join("sub")).unwrap();
+        // Rejected by the filter; stays empty since the listing does not recurse.
+        fs::create_dir(root.path().join("denied")).unwrap();
+        for dir in [root.path().to_path_buf(), root.path().join("sub")] {
+            for name in ["allowed.txt", "blocked.txt", ".hidden"] {
+                fs::write(dir.join(name), "contents").unwrap();
+            }
+        }
+
+        for (filter_first, fallback) in [(false, false), (false, true), (true, false), (true, true)]
+        {
+            // Builder order must not matter.
+            let files = if filter_first {
+                Files::new("/static", root.path())
+                    .path_filter(listing_filter)
+                    .show_files_listing()
+            } else {
+                Files::new("/static", root.path())
+                    .show_files_listing()
+                    .path_filter(listing_filter)
+            };
+            // A missing index file falls back to the listing, which must still be filtered.
+            let files = if fallback {
+                files.index_file("missing.html")
+            } else {
+                files
+            };
+            let app = test::init_service(App::new().service(files)).await;
+
+            for (uri, is_root) in [("/static/", true), ("/static/sub/", false)] {
+                for allow in [false, true] {
+                    let mut req = TestRequest::with_uri(uri);
+                    if allow {
+                        req = req.insert_header(("x-allow", "yes"));
+                    }
+                    let res = test::call_service(&app, req.to_request()).await;
+                    assert_eq!(res.status(), StatusCode::OK);
+                    let body = String::from_utf8(test::read_body(res).await.to_vec()).unwrap();
+
+                    assert_eq!(
+                        body.contains("allowed.txt"),
+                        allow,
+                        "{uri} allow={allow}: {body}"
+                    );
+                    assert!(!body.contains("blocked.txt"), "{uri}: {body}");
+                    assert!(!body.contains(".hidden"), "{uri}: {body}");
+                    if is_root {
+                        assert!(body.contains("sub/"), "{body}");
+                        assert!(!body.contains("denied"), "{body}");
+                    }
+                }
+            }
+        }
+    }
+
+    #[actix_web::test]
+    async fn custom_renderer_keeps_two_argument_callback() {
+        let root = tempfile::tempdir().unwrap();
+        fs::write(root.path().join("blocked.txt"), "contents").unwrap();
+
+        let app = test::init_service(
+            App::new().service(
+                Files::new("/static", root.path())
+                    .show_files_listing()
+                    // Custom renderers stay responsible for their own listing contents.
+                    .path_filter(|path, _| path.as_os_str().is_empty())
+     
```

**File**: `actix-files/src/service.rs` (modified, +2/-1)
```diff
@@ -207,7 +207,8 @@ impl FilesService {
 
         let (req, _) = req.into_parts();
 
-        (self.renderer)(&dir, &req).unwrap_or_else(|err| ServiceResponse::from_err(err, req))
+        (self.renderer)(&dir, &req, self.path_filter.as_deref())
+            .unwrap_or_else(|err| ServiceResponse::from_err(err, req))
     }
 }
 
```

---

### Incident Patch 3: `416afd32` (2026-12-19)
**Commit Message**: fix(actix-files): improve directory listing HTML escaping (#4419)

* fix(actix-files): improve directory listing HTML escaping

* Clean up unreleased section in CHANGES.md

Removed unreleased changes related to query string handling, error responses, and HTML escaping.

---------

Co-authored-by: Rob Ede <[REDACTED_EMAIL]>

**File**: `Cargo.lock` (modified, +28/-4)
```diff
@@ -45,6 +45,7 @@ dependencies = [
  "tokio",
  "tracing",
  "tracing-subscriber",
+ "v_html5escape",
  "v_htmlescape",
  "winapi-util",
 ]
@@ -1181,6 +1182,17 @@ version = "0.5.9"
 source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "9e9de72ce2ad1f90dc62fa25f0f430ef85eb4b0d8fa0be4f30373bc40a21d28e"
 
+[[package]]
+name = "derive-new"
+version = "0.7.0"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "2cdc8d50f426189eef89dac62fabfa0abb27d5cc008f25bf4156a0203325becc"
+dependencies = [
+ "proc-macro2",
+ "quote",
+ "syn 2.0.119",
+]
+
 [[package]]
 name = "derive_more"
 version = "2.1.1"
@@ -3548,15 +3560,27 @@ dependencies = [
 
 [[package]]
 name = "v_escape-base"
-version = "0.1.0"
+version = "1.1.0"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "f1212fce830b75af194b578e55b3db9049f2c8c45f58d397fb25602fdb50fb3d"
+checksum = "7897bbe638237baabf00e7532573c4bd654b8dcf285d1285d81fb3cf373479ac"
+dependencies = [
+ "derive-new",
+]
+
+[[package]]
+name = "v_html5escape"
+version = "1.1.0"
+source = "registry+https://github.com/rust-lang/crates.io-index"
+checksum = "1a027f8a715299553f018e487f050d4f513bf42cb188635c4557656de59e6dea"
+dependencies = [
+ "v_escape-base",
+]
 
 [[package]]
 name = "v_htmlescape"
-version = "0.17.0"
+version = "1.1.0"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "befb3d53c9e3ec641417685896cbc8cc5bd264d6a2e190c56aaef1af24740d99"
+checksum = "dd21759dc06249d7d3cd7ae488ca13f15afa62f21254d4078d04fee2e931e04f"
 dependencies = [
  "v_escape-base",
 ]
```

**File**: `actix-files/Cargo.toml` (modified, +2/-1)
```diff
@@ -31,7 +31,8 @@ mime = "0.3.9"
 mime_guess = "2.0.1"
 percent-encoding = "2.1"
 pin-project-lite = "0.2.7"
-v_htmlescape = "0.17"
+v_htmlescape = "1.1"
+v_html5escape = "1.1"
 
 [target.'cfg(windows)'.dependencies]
 winapi-util = "0.1"
```

**File**: `actix-files/src/directory.rs` (modified, +10/-5)
```diff
@@ -7,7 +7,6 @@ use std::{
 
 use actix_web::{dev::ServiceResponse, HttpRequest, HttpResponse};
 use percent_encoding::{utf8_percent_encode, AsciiSet, NON_ALPHANUMERIC};
-use v_htmlescape::escape_fmt;
 
 use crate::PathFilter;
 
@@ -55,18 +54,24 @@ const PATH_SEGMENT: &AsciiSet = &NON_ALPHANUMERIC
     .remove(b'~');
 
 /// Returns a percent encoded file URL path escaped for an HTML attribute.
+///
+/// ```plain
+/// " => &quot;
+/// & => &amp;
+/// ' => &#x27;
+/// < => &lt;
+/// > => &gt;
+/// ```
 macro_rules! encode_file_url {
     ($path:ident) => {
-        escape_fmt(
+        v_html5escape::escape_fmt(
             &$path
                 .split('/')
                 .map(|segment| utf8_percent_encode(segment, PATH_SEGMENT).to_string())
                 .collect::<Vec<_>>()
                 .join("/"),
         )
         .to_string()
-        // Slashes are safe in a quoted attribute. Keep path separators literal.
-        .replace("&#x2f;", "/")
     };
 }
 
@@ -82,7 +87,7 @@ macro_rules! encode_file_url {
 /// ```
 macro_rules! encode_file_name {
     ($entry:ident) => {
-        escape_fmt(&$entry.file_name().to_string_lossy())
+        v_htmlescape::escape_fmt(&$entry.file_name().to_string_lossy())
     };
 }
 
```

#### Recent Merged Pull Requests:
- **PR #4599** (2026-12-20): fix(awc): bound the wait for 100 Continue (@robjtede)
- **PR #4598** (2026-12-20): fix(awc): skip interim HTTP/1 responses (@robjtede)
- **PR #4597** (2026-12-19): fix(actix-http): keep the connection open for a queued request after an empty response (@r14dd)
- **PR #4594** (2026-12-19): fix(web): use ASCII filename fallbacks in Content-Disposition (@robjtede)
- **PR #4593** (2026-12-19): fix(http): follow RFC 8187 attr-char encoding (@robjtede)
- **PR #4591** (2026-12-19): fix(http): wake dispatcher for expired timers (@robjtede)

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

## X. actix-http): limit buffering of pipelined HTTP/1 responses without a body

**RULE**:
When implementing operations in `actix-http/CHANGES.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in actix/actix-web. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9f52ba61`: actix-http): limit buffering of pipelined HTTP/1 responses without a body. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `actix-http/CHANGES.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Apply the HTTP/1 write buffer watermark to pipelined responses without a body.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9f52ba61` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
