# Domain G — Architecture Intelligence: Architecture Intelligence: bee-san-ciphey-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "bee-san-ciphey-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T02:30:12.907Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-bee-san-ciphey-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bee-san-ciphey-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T02:30:12.907Z`  
> **Learning ID**: `LEARN-EVO-bee-san-ciphey-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), B (Product Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from bee-san-ciphey-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/bee-san-ciphey-learnings.md`  
> **Source**: github ([https://github.com/bee-san/Ciphey](https://github.com/bee-san/Ciphey))  
> **Source Version**: `8df2681f`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T02:29:14.841Z  
> **Learning ID**: `learn-github-bee-san-ciphey`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): bee-san/Ciphey

> **Canonical Artifact**: `07_PROJECT_LEARNING/bee-san-ciphey-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/bee-san/Ciphey](https://github.com/bee-san/Ciphey))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-26T02:29:14.685Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `bee-san/Ciphey`
- **Description**: ⚡ Automatically decrypt encryptions without knowing the key or cipher, decode encodings, and crack hashes ⚡
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 21861 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, Cargo.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `src/bin/ciphey-mcp/worker.rs`
```
//! Runs tool calls in worker processes.
//!
//! [`ProcessRunner`] starts this executable again with `--worker`, writes a [`WorkerRequest`]
//! as one line of JSON to its stdin and reads the response, `{"Ok": <result>}` or
//! `{"Err": <message>}`, from the last lines of its stdout. The worker ([`run`]) configures
//! the library for that one request, runs it, and exits.
//!
//! If there is a graph to draw, the worker prints it after the response, as an SVG and as a PNG,
//! each on a line of its own ([`PictureLine`]). So whatever goes wrong while it draws, the server
//! has the response.

use std::io::Read;
use std::path::PathBuf;
use std::process::{ExitCode, Output, Stdio};
use std::sync::{Mutex, PoisonError};
use std::thread;
use std::time::{Duration, Instant};

use ciphey::agent::{DecodeOutput, DecodeStatus, DecodeWithOutput, DetectOutput};
use ciphey::config::Config;
use ciphey::graph_svg::DecodeGraph;
use ciphey::SearchReport;
use serde::de::DeserializeOwned;
use serde::{Deserialize, Serialize};
use serde_json::Value;
use tokio::io::AsyncWriteExt;
use tokio::sync::Semaphore;

use crate::decode_with::{self, DecodeWithRequest};
use crate::detect::{self, DetectRequest};
use crate::graph::{self, Answer};
use crate::server::{BoxFuture, Runner};
use crate::tools::ToolJob;

/// How long a worker may run past its time limit before it is killed. Covers process
/// start-up and a worker too stuck to stop itself.
const KILL_GRACE: Duration = Duration::from_secs(5);
/// How long after its time limit a decode may still draw the graph. That takes well under a
/// second, and has to end before [`KILL_GRACE`] does: a worker that is killed has no answer.
const DRAW_GRACE: Duration = Duration::from_secs(3);
/// Decodes allowed to run at once. Each worker already spreads its search over every core.
const MAX_CONCURRENT_DECODES: usize = 2;
/// Calls of the tools other than `decode` allowed to run at once. They have slots of their
/// own, so that two long decodes don't hold them up.
const MAX_CONCURRENT_QUICK_CALLS: usize = 4;
/// How long a call waits for a free slot. With the 30 s search limit and [`KILL_GRACE`] a
/// call takes at most 45 s, under the ~60 s tool-call timeout of many MCP clients.
const QUEUE_TIMEOUT: Duration = Duration::from_secs(10);
/// How long a `decode_with` call may run. The slowest crackers, the rail fence and ROT47,
/// take up to 10 s on 65,536 characters in a release build.
pub const DECODE_WITH_TIME_LIMIT: Duration = Duration::from_secs(30);
/// How long a `detect_plaintext` call may run. The checks take well under a second on
/// 65,536 characters.
pub const DETECT_TIME_LIMIT: Duration = Duration::from_secs(10);
/// Resident memory a decode may use before it is stopped. A search that finds nothing grows
/// until its timeout: a few kilobytes of input can otherwise reach several gigabytes.
const DECODE_MEMORY_LIMIT: u64 = 1 << 30;
/// Resident memory a call of a tool other than `decode` may use before it is stopped.
/// The most any decoder used on 65,536 characters was 40 MiB, cracking ROT47.
const QUICK_CALL_MEMORY_LIMIT: u64 = 256 << 20;
/// How much of a failed worker's stderr to put in the error message.
const STDERR_TAIL_CHARS: usize = 1_000;
/// How often a worker checks its memory use.
const MEMORY_POLL_INTERVAL: Duration = Duration::from_millis(50);

/// What the server sends a worker: one job, and the limits it runs under.
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct WorkerRequest {
    /// The tool call to run.
    pub job: Job,
    /// Resident memory, in bytes, at which the worker gives up.
    pub max_memory_bytes: u64,
    /// Milliseconds after which the worker gives up. `None` for a decode, which the
    /// library's own timer stops.
    pub time_limit_ms: Option<u64>,
}

/// A tool call for a worker to run.
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(tag = "tool", rename_all = "snake_case")]
pub enum Job {
    /// `decode`: the whole search.
    Decode(CrackRequest),
    /// `decode_with`: one decoder.
    DecodeWith(DecodeWithRequest),
    /// `detect_plaintext`: the plaintext checks.
    DetectPlaintext(DetectRequest),
    /// `identify`, `extract`, `guard`, `explain`, `encode` or `verify`, tagged by its own `tool`.
    #[serde(untagged)]
    Tool(ToolJob),
}

impl Job {
    /// The tool the job is for, for messages.
    fn tool(&self) -> &'static str {
        match self {
            Job::Decode(_) => "decode",
            Job::DecodeWith(_) => "decode_with",
            Job::DetectPlaintext(_) => "detect_plaintext",
            Job::Tool(job) => job.tool(),
        }
    }
}

/// A validated `decode` call, sent from the server to a worker.
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct CrackRequest {
    /// The text to decode.
    pub text: String,
    /// Seconds the search may run.
    pub timeout_secs: u32,
    /// Only accept plaintext that matches this regex.
    pub regex: Option<String>,
    /// Whether to draw the graph of what was found.
    pub has_picture: bool,
}

/// What a worker prints: the job's result, or a message saying why it failed.
type WorkerResponse<T> = Result<T, String>;

/// A line that a worker prints after the response if there is a graph.
#[derive(Debug, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
enum PictureLine {
    /// The graph as an SVG.
    Svg(String),
    /// The same as a PNG, in Base64.
    Png(String),
}

/// Entry point of `ciphey-mcp --worker`: reads one [`WorkerRequest`] line from stdin and
/// prints one response line to stdout.
///
/// The server keeps stdin open until the worker is done, so the worker exits as soon as it
/// sees EOF: the server is gone, and nobody would read the result.
pub fn run() -> ExitCode {
    let mut line = String::new();
    match std::io::stdin().read_line(&mut line) {
        Ok(_) => {
            exit_on_eof();
            match serde_json::from_str::<WorkerRequest>(&line) {
                Ok(request) => run_job(request),
                Err(error) => fail(format!("invalid worker request: {error}")),
            }
        }
        Err(error) => fail(format!("could not read the worker request: {error}")),
    }
}

/// Ends the worker once stdin reaches EOF (see [`run`]).
fn exit_on_eof() {
    thread::spawn(|| {
        let mut buffer = [0; 64];
        // Nothing follows the request, so this blocks until the server closes stdin.
        while matches!(std::io::stdin().read(&mut buffer), Ok(read) if read > 0) {}
        std::process::exit(1);
    });
}

/// Runs `request`'s job under its limits and prints the result. Works once per process: the
/// library's config can only be set once.
fn run_job(request: WorkerRequest) -> ExitCode {
    let started = Instant::now();
    watch_memory(
        request.max_memory_bytes,
        over_memory(&request.job, request.max_memory_bytes),
    );
    if let Some(limit) = request.time_limit_ms {
        watch_time(request.job.tool(), Duration::from_millis(limit));
    }
    // Without a database path every connection opens a new, empty in-memory database, so the
    // cache is effectively off and the worker never touches ~/.ciphey/database.sqlite.
    let _ = ciphey::storage::database::DB_PATH.set(None);
    match request.job {
        Job::Decode(request) => {
            let limit = Duration::from_secs(u64::from(request.timeout_secs)) + DRAW_GRACE;
            let response = crack(request);
            let time_left = limit.saturating_sub(started.elapsed());
            respond_and_draw(response, || watch_time("decode", time_left))
        }
        Job::DecodeWith(request) => {
            // The decoders' checks follow the config's crib, as they do in a search.
            ciphey::config::set_global_config(Config {
                regex: request.regex.clone(),
                ..quiet_config()
            });
            // It draws within the call's time limit, which is being watched already
            respond_and_draw(decode_with::run(request), || ())
        }
        Job::DetectPlaintext(request) => {
            // detect_plaintext takes its crib from the request, not the config.
            ciphey::config::set_global_config(quiet_config());
            respond(&detect::run(&request))
        }
        Job::Tool(job) => {
            ciphey::config::set_global_config(quiet_config());
            respond(&job.run())
        }
    }
}

/// Prints the result in `response`, and then the picture of its graph if it has one. Calls
/// `before_drawing` in between.
///
/// A watchdog that ends the worker while it draws doesn't change the response: see
/// [`respond`].
fn respond_and_draw<T: Serialize>(
    response: WorkerResponse<(T, Option<DecodeGraph>)>,
    before_drawing: impl FnOnce(),
) -> ExitCode {
    let (output, graph) = match response {
        Ok(result) => result,
        Err(message) => return fail(message),
    };
    let code = respond(&WorkerResponse::Ok(output));
    if let Some(graph) = graph {
        before_drawing();
        let print = |line| {
            if let Ok(line) = serde_json::to_string(&line) {
                println!("{line}");
            }
        };
        print(PictureLine::Svg(graph::svg(&graph)));
        if let Some(png) = graph::png(&graph) {
            print(PictureLine::Png(png));
        }
    }
    code
}

/// Prints `response` as the worker's response line. Only the first call prints: the
/// watchdogs can race the job to respond.
fn respond<T: Serialize>(response: &WorkerResponse<T>) -> ExitCode {
    static RESPONDED: Mutex<bool> = Mutex::new(false);
    let mut responded = RESPONDED.lock().unwrap_or_else(PoisonError::into_inner);
    if std::mem::replace(&mut *responded, true) {
        return ExitCode::SUCCESS;
    }
    match serde_json::to_string(response) {
        Ok(line) => {
            println!("{line}");
            ExitCode::SUCCESS
        }
        Err(error) => {
            eprintl
```

### Core Architecture Module: `src/decoders/core_socialist_values_decoder.rs`
```
//! Decode the Core Socialist Values encoding (社会主义核心价值观编码), which writes the
//! UTF-8 bytes of a message as base-12 digits, each digit one of the twelve two-character
//! values:
//!
//! ```text
//! 0 富强  1 民主  2 文明  3 和谐  4 自由  5 平等  6 公正  7 法治  8 爱国  9 敬业  10 诚信  11 友善
//! ```
//!
//! The encoder takes the upper-case hex of the bytes. A hex digit from 0 to 9 is one value.
//! A digit from A to F is two: 诚信 (10) and then the digit minus 10, or 友善 (11) and then
//! the digit minus 6, chosen at random for each digit, so one text has many encodings. In
//! `hello world`, which starts 公正爱国公正平等公正友善公正, `h` is 0x68 (公正 爱国) and
//! `l` is 0x6C (公正, then 友善 公正 for C).
//!
//! The reference decoder skips every character that isn't one of the 24 and reads only the
//! first character of each value. This one is strict, so that it only fires on text that
//! is this encoding: ASCII whitespace is skipped, but any other character, a value split
//! across two others (`强民`), an escape followed by a digit the encoder never writes after
//! it, or a leftover digit fails.
//!
//! Reference: `valuesEncode` and `valuesDecode` in sym233/core-values-encoder
//! <https://github.com/sym233/core-values-encoder/blob/a419ea532629782ebe7442a8682b72bb5ae3eab5/src/index.js>
//! (ISC; the algorithm is ported, not copied) and its web page
//! <https://sym233.github.io/core-values-encoder/>.

use crate::checkers::CheckerTypes;
use crate::decoders::interface::check_string_success;

use super::crack_results::CrackResult;
use super::interface::Crack;
use super::interface::Decoder;

use log::{debug, info, trace};

/// The Core Socialist Values decoder, call:
/// `let decoder = Decoder::<CoreSocialistValuesDecoder>::new()` to create a new instance
/// And then call:
/// `result = decoder.crack(input)` to decode a Core Socialist Values string
/// The struct generated by new() comes from interface.rs
/// ```
/// use ciphey::decoders::core_socialist_values_decoder::CoreSocialistValuesDecoder;
/// use ciphey::decoders::interface::{Crack, Decoder};
/// use ciphey::checkers::{athena::Athena, CheckerTypes, checker_type::{Check, Checker}};
///
/// let decoder = Decoder::<CoreSocialistValuesDecoder>::new();
/// let athena_checker = Checker::<Athena>::new();
/// let checker = CheckerTypes::CheckAthena(athena_checker);
///
/// let result = decoder
///     .crack(
///         "公正爱国公正平等公正友善公正公正友善公正公正诚信平等文明富强法治法治公正诚信平等法治文明公正诚信文明公正自由",
///         &checker,
///     )
///     .unencrypted_text;
/// assert!(result.is_some());
/// assert_eq!(result.unwrap()[0], "hello world");
/// ```
pub struct CoreSocialistValuesDecoder;

/// The fewest characters (four values) the decoder accepts. One byte takes two to four
/// values, and the search rejects results of two bytes or fewer anyway.
const MIN_CHARS: usize = 8;

impl Crack for Decoder<CoreSocialistValuesDecoder> {
    fn new() -> Decoder<CoreSocialistValuesDecoder> {
        Decoder {
            name: "Core Socialist Values",
            description: "Core Socialist Values encoding (社会主义核心价值观): UTF-8 bytes written as base-12 digits using the twelve two-character values",
            link: "https://github.com/sym233/core-values-encoder",
            tags: vec!["core_socialist_values", "chinese", "ctf", "base", "decoder"],
            // Common in Chinese CTF warm-ups and rare anywhere else. It costs nothing on
            // other input: everything that isn't these 24 characters fails at once.
            popularity: 0.3,
            phantom: std::marker::PhantomData,
        }
    }

    /// Decodes `text` as Core Socialist Values and checks the result with `checker`.
    /// `unencrypted_text` is `None` when `text` isn't this encoding or doesn't decode to
    /// text.
    fn crack(&self, text: &str, checker: &CheckerTypes) -> CrackResult {
        trace!("Trying Core Socialist Values with text {:?}", text);
        let mut results = CrackResult::new(self, text.to_string());

        let Some(bytes) = decode_core_socialist_values(text) else {
            debug!("Failed to decode Core Socialist Values because the text isn't made of the twelve values");
            return results;
        };

        // Strict UTF-8, as the reference's decodeURIComponent is
        let Ok(decoded_text) = String::from_utf8(bytes) else {
            debug!("Failed to decode Core Socialist Values because the bytes aren't UTF-8");
            return results;
        };
        trace!("Decoded text for Core Socialist Values: {:?}", decoded_text);

        if !is_text(&decoded_text) {
            debug!("Failed to decode Core Socialist Values because the bytes are control characters or only whitespace");
            return results;
        }

        if !check_string_success(&decoded_text, text) {
            info!(
                "Failed to decode Core Socialist Values because check_string_success returned false on string {}",
                decoded_text
            );
            return results;
        }

        let checker_result = checker.check(&decoded_text);
        results.unencrypted_text = Some(vec![decoded_text]);
        results.update_checker(&checker_result);

        results
    }

    /// Gets all tags for this decoder
    fn get_tags(&self) -> &Vec<&str> {
        &self.tags
    }
    /// Gets the name for the current decoder
    fn get_name(&self) -> &str {
        self.name
    }
    /// Gets the popularity for the current decoder
    fn get_popularity(&self) -> f32 {
        self.popularity
    }
    /// Gets the description for the current decoder
    fn get_description(&self) -> &str {
        self.description
    }
    /// Gets the link for the current decoder
    fn get_link(&self) -> &str {
        self.link
    }
}

/// Reads the values back into the bytes they stand for, or returns `None` if `text` isn't
/// the Core Socialist Values encoding.
///
/// ASCII whitespace anywhere is skipped. Everything else must be one of the 24 characters,
/// in the pairs that make the twelve values, and the values must make whole hex digits
/// and whole bytes.
fn decode_core_socialist_values(text: &str) -> Option<Vec<u8>> {
    // Every value is two Han characters, so ASCII text (Base64, hex, English, ...) isn't
    // this encoding. Almost every text a search tries stops here.
    if text.is_ascii() {
        return None;
    }

    let mut bytes = Vec::new();
    // The first character of the value being read, as its index in `char_index`
    let mut first_half: Option<u8> = None;
    // A 10 or 11 waiting for the digit after it
    let mut escape: Option<u8> = None;
    // The high nibble of the byte being read
    let mut high_nibble: Option<u8> = None;
    let mut chars = 0;

    for c in text.chars() {
        if c.is_ascii_whitespace() {
            continue;
        }
        // Fails on the first character that isn't one of the 24, so Chinese prose, emoji,
        // Braille and Base65536 stop at their first character, before anything is
        // allocated
        let index = char_index(c)?;
        chars += 1;

        let Some(first) = first_half.take() else {
            // 富, 民, 文, ... start a value; 强, 主, 明, ... end one
            if !index.is_multiple_of(2) {
                return None;
            }
            first_half = Some(index);
            continue;
        };
        // The second half of the same value: 富强, not 富民 or 富富
        if index != first + 1 {
            return None;
        }

        let digit = first / 2;
        let nibble = match escape.take() {
            None if digit < 10 => digit,
            None => {
                escape = Some(digit);
                continue;
            }
            // 诚信 then 富强 to 平等 is A to F
            Some(10) if digit <= 5 => digit + 10,
            // 友善 then 自由 to 敬业 is A to F
            Some(11) if (4..=9).contains(&digit) => digit + 6,
            // The encoder never writes these: the reference would make a wrong hex digit or
            // one past F
            Some(_) => return None,
        };
        match high_nibble.take() {
            None => high_nibble = Some(nibble),
            Some(high) => bytes.push(high << 4 | nibble),
        }
    }

    // Half a value, an escape with nothing after it, or half a byte left over
    if chars < MIN_CHARS || first_half.is_some() || escape.is_some() || high_nibble.is_some() {
        return None;
    }
    Some(bytes)
}

/// Whether `text` is Core Socialist Values code. The twelve values are words of Chinese.
pub(crate) fn is_core_socialist_values(text: &str) -> bool {
    decode_core_socialist_values(text).is_some()
}

/// Where `c` is in 富强民主文明和谐自由平等公正法治爱国敬业诚信友善 (0 to 23), so the value
/// for digit `d` is the characters at `2d` and `2d + 1`. `None` for any other character.
fn char_index(c: char) -> Option<u8> {
    Some(match c {
        '富' => 0,
        '强' => 1,
        '民' => 2,
        '主' => 3,
        '文' => 4,
        '明' => 5,
        '和' => 6,
        '谐' => 7,
        '自' => 8,
        '由' => 9,
        '平' => 10,
        '等' => 11,
        '公' => 12,
        '正' => 13,
        '法' => 14,
        '治' => 15,
        '爱' => 16,
        '国' => 17,
        '敬' => 18,
        '业' => 19,
        '诚' => 20,
        '信' => 21,
        '友' => 22,
        '善' => 23,
        _ => return None,
    })
}

/// Whether decoded bytes are text: no control characters except tabs and line breaks
/// (U+007F and the C1 controls count as control characters), and not only whitespace.
fn is_text(text: &str) -> bool {
    !text.trim().is_empty()
        && !text
            .chars()
            .any(|c| c.is_control() && !matches!(c, '\t' | '\n' | '\r'))
}

#[cfg(test)]
mod tests {
    use super::{decode_core_socialist_values, CoreSocialistValuesDecoder};
    use crate::checkers::athena::Athena;
    use crate::checkers::checker_type::{Check, Checker};
    use crate::checkers::CheckerTypes;
    use crate::decoders::interface::{Crack, Decoder};
    use crate::decoders::{DecoderType, DECODER_MAP};
    
```

### Core Architecture Module: `web/engine/identify/src/lib.rs`
```
//! pyWhat in the browser: this module is pywhat's `wasm` feature (`identify`, `tags`,
//! `version`), whose exports come from the crate itself.
pub use pywhat;

```

### Core Architecture Module: `web/engine/language/src/lib.rs`
```
//! gibberish-or-not in the browser: this module is its `wasm` feature (`detect`, `score`,
//! `isGibberish`, `isPassword`, `languages`), whose exports come from the crate itself.
pub use gibberish_or_not;

```

### Core Architecture Module: `web/src/decode/engines.ts`
```
// Two engines that answer questions: pyWhat (what is this text?), and a second Ciphey worker
// that runs single decoders for the panel and draws the steps as an SVG. The search has a
// worker of its own in main.ts.

import type { DecodeEvent, DecodeOptions, DecoderInfo, DecodeRequest, Decoding, Identified, IdentifyEvent, IdentifyRequest, PictureNode, ReplayStep } from "../lib/protocol";
import type { Settings } from "../lib/settings";
import { EngineClient } from "../shell/engine";

export const cipheyWorker = (): Worker => new Worker(new URL("../workers/decode.worker.ts", import.meta.url), { type: "module", name: "ciphey" });

/** pyWhat, one text after another. */
export class Identifier {
  private readonly client = new EngineClient<IdentifyRequest, IdentifyEvent>(
    () => new Worker(new URL("../workers/identify.worker.ts", import.meta.url), { type: "module", name: "pywhat" }),
    "pyWhat",
  );
  private readonly waiting = new Map<number, (found: Identified | null) => void>();
  private nextId = 1;
  /** pyWhat's tags, once it has loaded. */
  tags: string[] = [];

  constructor() {
    this.client.on((event) => {
      if (event.type === "ready") this.tags = event.tags;
      else if (event.type === "identified") this.settle(event.id, event);
      else if (event.id !== null && !event.crashed) this.settle(event.id, null);
      else {
        // It didn't load, or it crashed: the page goes on without its answers
        for (const id of [...this.waiting.keys()]) this.settle(id, null);
        this.client.stop();
      }
    });
  }

  start(): void {
    this.client.start();
  }

  private settle(id: number, found: Identified | null): void {
    this.waiting.get(id)?.(found);
    this.waiting.delete(id);
  }

  /** The formats pyWhat finds in `text`, or null if it can't run. */
  identify(text: string, settings: Settings): Promise<Identified | null> {
    const id = this.nextId++;
    return new Promise((resolve) => {
      this.waiting.set(id, resolve);
      this.client.post({
        type: "identify",
        id,
        text,
        options: { minRarity: settings.minRarity, maxRarity: 1, include: [], exclude: settings.ignore, boundaryless: true },
      });
    });
  }
}

/** Ciphey's decoders one at a time, and its pictures. */
export class Bench {
  private readonly client = new EngineClient<DecodeRequest, DecodeEvent>(cipheyWorker, "Ciphey");
  private readonly answers = new Map<number, (event: DecodeEvent | null) => void>();
  private nextId = 1;
  private trying: { id: number; onEach: (decoder: string, decodings: Decoding[], last: boolean) => void } | null = null;

  constructor() {
    this.client.on((event) => {
      if (event.type === "tried") {
        if (event.id === this.trying?.id) this.trying.onEach(event.decoder, event.decodings, event.last);
      } else if (event.type === "replayed" || event.type === "drawn" || event.type === "crib-checked" || (event.type === "error" && event.id !== null && !event.kind)) {
        this.settle(event.id as number, event);
      } else if (event.type === "error") {
        this.stop();
      }
    });
  }

  private settle(id: number, event: DecodeEvent | null): void {
    this.answers.get(id)?.(event);
    this.answers.delete(id);
  }

  private ask(request: DecodeRequest): Promise<DecodeEvent | null> {
    return new Promise((resolve) => {
      this.answers.set(request.id, resolve);
      this.client.post(request);
    });
  }

  /** Runs `decoders` on `text`; `onEach` gets each one's texts as they come. A new call replaces this one. */
  tryAll(text: string, decoders: readonly DecoderInfo[], options: DecodeOptions, onEach: (decoder: string, decodings: Decoding[], last: boolean) => void): void {
    const id = this.nextId++;
    this.trying = { id, onEach };
    this.client.post({ type: "try", id, text, decoders: decoders.map((d) => d.name), options });
  }

  /** Forgets the last `tryAll`, and stops the worker if nothing else waits for it: a slow decoder may still be running. */
  stopTrying(): void {
    if (!this.trying) return;
    this.trying = null;
    if (this.answers.size === 0) this.client.stop();
  }

  /** The whole text at the end of `steps`, or null if they don't lead there. */
  async replay(input: string, steps: ReplayStep[], options: DecodeOptions): Promise<string | null> {
    const answer = await this.ask({ type: "replay", id: this.nextId++, input, steps, options });
    return answer?.type === "replayed" ? answer.text : null;
  }

  /** The SVG of `nodes`, or null if it can't be drawn. */
  async draw(nodes: PictureNode[]): Promise<string | null> {
    const answer = await this.ask({ type: "draw", id: this.nextId++, nodes });
    return answer?.type === "drawn" ? answer.svg : null;
  }

  /** Whether Ciphey can read `regex`; null if it can't say. */
  async cribIsValid(regex: string): Promise<boolean | null> {
    const answer = await this.ask({ type: "check-crib", id: this.nextId++, regex });
    return answer?.type === "crib-checked" ? answer.ok : null;
  }

  private stop(): void {
    this.trying = null;
    for (const id of [...this.answers.keys()]) this.settle(id, null);
    this.client.stop();
  }
}

```

### Core Architecture Module: `web/src/shell/engine.ts`
```
// The page's side of an engine worker: starts it, forwards its events, restarts it (to
// cancel a search, or after a crash), and for as-you-type tools keeps one request in flight,
// sending only the latest text once the worker is free.

type WithId = { id: number };
type Event = { type: string; id?: number | null };

export class EngineClient<Req extends WithId, Ev extends Event> {
  private worker: Worker | null = null;
  private readonly listeners = new Set<(event: Ev) => void>();

  constructor(
    private readonly create: () => Worker,
    private readonly name: string,
  ) {}

  /** Starts the worker if it isn't running (it loads its WebAssembly module right away). */
  start(): void {
    if (this.worker) return;
    const worker = this.create();
    worker.onmessage = (e: MessageEvent<Ev>) => this.emit(e.data);
    worker.onerror = (e: ErrorEvent) => {
      e.preventDefault();
      this.emit({ type: "error", id: null, message: `${this.name} stopped: ${e.message || "the worker failed to start"}` } as unknown as Ev);
    };
    this.worker = worker;
  }

  post(request: Req): void {
    this.start();
    this.worker?.postMessage(request);
  }

  /** Stops the worker (and whatever it was doing). The next request starts a fresh one. */
  stop(): void {
    this.worker?.terminate();
    this.worker = null;
  }

  /** Stops the worker (and whatever it was doing) and starts a fresh one. */
  restart(): void {
    this.stop();
    this.start();
  }

  on(listener: (event: Ev) => void): () => void {
    this.listeners.add(listener);
    return () => this.listeners.delete(listener);
  }

  private emit(event: Ev): void {
    for (const l of this.listeners) l(event);
  }
}

/**
 * Latest-wins requests for as-you-type tools: while one request is with the worker, newer
 * ones replace each other, and only the last is sent when the reply comes. So a slow text
 * never queues up stale work behind it.
 */
export class LatestRequest<Req extends WithId> {
  private nextId = 1;
  private inFlight: number | null = null;
  private waiting: Req | null = null;

  constructor(private readonly send: (request: Req) => void) {}

  /** Queues `make(id)`; returns its id. */
  request(make: (id: number) => Req): number {
    const req = make(this.nextId++);
    if (this.inFlight === null) {
      this.inFlight = req.id;
      this.send(req);
    } else {
      this.waiting = req;
    }
    return req.id;
  }

  /**
   * Call with the id of every reply (or error). Returns whether it answers the newest request,
   * i.e. whether the page should show it.
   */
  settle(id: number | null | undefined): boolean {
    if (id !== this.inFlight) return false;
    this.inFlight = null;
    if (this.waiting) {
      const next = this.waiting;
      this.waiting = null;
      this.inFlight = next.id;
      this.send(next);
      return false;
    }
    return true;
  }

  /** Forgets everything in flight (after the worker restarted). */
  reset(): void {
    this.inFlight = null;
    this.waiting = null;
  }
}

```

### Core Architecture Module: `web/src/workers/decode.worker.ts`
```
// The home page's worker: loads Ciphey's WebAssembly module (the ciphey-wasm crate, see
// docs/wasm.md) and runs a search a step at a time, posting the tree's new nodes after each
// step, so the page draws the search as it happens and stays responsive. Between steps it
// reads its messages, so a "cancel" stops the search; the page terminates the worker if a
// step takes too long to get there. A second worker of the same kind runs single decoders for
// the panel beside the tree, and draws the steps as an SVG, so neither waits for a search.

import init, { cipheyVersion, detectPlaintext, listDecoders, renderGraphSvg, Search, type SearchOptions, type SearchProgress, type SearchResult } from "../wasm/decode/ciphey_wasm.js";
import wasmUrl from "../wasm/decode/ciphey_wasm_bg.wasm?url";
import {
  type DecodeErrorKind,
  type DecodeEvent,
  type DecodeOptions,
  type DecodeRequest,
  type DecodeResult,
  type DecoderInfo,
  type Decoding,
  type Made,
  NOTHING_ACCEPTED,
  PREVIEW_CHARS,
  type ReplayStep,
  type TreeNode,
} from "../lib/protocol";

declare const self: DedicatedWorkerGlobalScope;

/** Why the module didn't load, in words for the page. */
function loadFailure(error: unknown, name: string): string {
  return error instanceof WebAssembly.CompileError
    ? `This browser can’t run ${name}. Try a recent Chrome, Firefox or Safari.`
    : `Couldn’t download ${name}. Check the connection, then press Try Again.`;
}
const post = (event: DecodeEvent) => self.postMessage(event);

/** How long one step searches before it reports back: about 25 updates a second. */
const STEP_MS = 40;
/** If the page gives no budget (it always does), the desktop one. */
const DEFAULT_MEMORY_LIMIT = 2 * 1024 ** 3;

type Decode = Extract<DecodeRequest, { type: "decode" }>;

let current: { id: number; search: Search; texts: Map<number, { parent: number | null; text: string }> } | null = null;
let memory: WebAssembly.Memory | null = null;
let dead = false;
/** Searches cancelled before they started (the page doesn't send these, but be safe). */
const cancelled = new Set<number>();

const memoryBytes = () => memory?.buffer.byteLength ?? 0;

// Ciphey's panic hook writes "ciphey: panicked at ..." to the console before the module
// aborts. A failed allocation aborts without a word. So an abort after that line is a bug,
// and one without it is the module running out of memory.
let panicked = false;
const consoleError = console.error.bind(console);
console.error = (...args: unknown[]) => {
  if (args.some((a) => /panicked/.test(String(a)))) panicked = true;
  consoleError(...args);
};

function describe(error: unknown): { message: string; kind?: DecodeErrorKind } {
  const text = error instanceof Error ? error.message : String(error);
  // An abort throws a RuntimeError ("unreachable"), and the instance is unusable from then on
  if (error instanceof WebAssembly.RuntimeError || /unreachable|out of memory/i.test(text)) {
    dead = true;
    if (panicked) {
      return {
        message: "Ciphey crashed on this input. That’s a bug in Ciphey: please report it, with the input, at github.com/bee-san/Ciphey/issues.",
        kind: "crash",
      };
    }
    return { message: "Ciphey ran out of memory. Try a shorter time limit, or give it part of the answer in Settings.", kind: "memory" };
  }
  return { message: text };
}

const ready = init({ module_or_path: wasmUrl })
  .then((output) => {
    memory = output.memory;
    const decoders = (listDecoders() as DecoderInfo[]).map((d) => ({ name: d.name, tags: d.tags, description: d.description, link: d.link, aliases: d.aliases, keyFormat: d.keyFormat }));
    post({ type: "ready", version: cipheyVersion(), decoders, live: true, reusable: true });
    return true;
  })
  .catch((error: unknown) => {
    // The detail (a URL, a status) is for the console; the page says what to do
    console.error(error);
    post({ type: "error", id: null, message: loadFailure(error, "Ciphey") });
    return false;
  });

const searchOptions = (o: DecodeOptions): SearchOptions => ({
  timeout: o.timeout,
  regex: o.regex === "" ? undefined : o.regex,
  topResults: o.topResults,
  sensitivity: o.sensitivity,
  wordlist: o.wordlist.length ? o.wordlist : undefined,
  previewChars: PREVIEW_CHARS,
});

// --- Single decoders ----------------------------------------------------------------------

const pause = () => new Promise((resolve) => setTimeout(resolve, 0));
/** The newest "try": an older one stops at its next decoder. */
let trying = 0;

async function tryDecoders(request: Extract<DecodeRequest, { type: "try" }>): Promise<void> {
  const { id, text, decoders, options } = request;
  trying = id;
  const search = new Search("", searchOptions(options));
  try {
    for (const [i, decoder] of decoders.entries()) {
      const decodings = search
        .runDecoder(decoder, text)
        .filter((d) => d.text !== text)
        .map((d): Decoding => {
          const chars = Array.from(d.text);
          return {
            key: d.key,
            text: chars.slice(0, PREVIEW_CHARS).join(""),
            length: chars.length,
            checker: d.checker,
            checkerName: d.checkerName,
            description: d.description,
          };
        });
      post({ type: "tried", id, decoder, decodings, last: i === decoders.length - 1 });
      await pause();
      if (trying !== id) return;
    }
  } finally {
    if (!dead) search.free();
  }
}

/** The whole text at the end of `steps`, or null if the decoders don't make those texts (any more). */
function replay(input: string, steps: readonly ReplayStep[], options: DecodeOptions): string | null {
  let text = input;
  for (const step of steps) {
    let next: string | undefined;
    for (const regex of [options.regex, NOTHING_ACCEPTED]) {
      const search = new Search("", searchOptions({ ...options, regex }));
      try {
        next = search.runDecoder(step.decoder, text).find((d) => d.text.startsWith(step.text) && Array.from(d.text).length === step.length)?.text;
      } finally {
        if (!dead) search.free();
      }
      if (next !== undefined) break;
    }
    if (next === undefined) return null;
    text = next;
  }
  return text;
}

/** Every whole text one decoder makes of `text`. Throws what Ciphey says of a decoder or key it can't use. */
function runOne({ text, decoder, key, options }: Extract<DecodeRequest, { type: "run" }>): Made[] {
  const search = new Search("", searchOptions(options));
  try {
    return search
      .runDecoder(decoder, text, key)
      .filter((d) => d.text !== text)
      .map((d) => ({ key: d.key, text: d.text, checker: d.checker, checkerName: d.checkerName, description: d.description }));
  } finally {
    if (!dead) search.free();
  }
}

function cribIsValid(regex: string): boolean {
  try {
    detectPlaintext("", { regex });
    return true;
  } catch {
    return false;
  }
}

/** The output of each step of a result's path, from the nodes on its branch. */
function withStepTexts(r: SearchResult, texts: Map<number, { parent: number | null; text: string }>): DecodeResult {
  // The branch from the input down to the node the plaintext was decoded from: node i on it
  // is the output of step i (node 0 is the input), and the last step's output is the plaintext
  const branch: string[] = [];
  for (let id = r.nodeId; id !== null && texts.has(id); id = texts.get(id)?.parent ?? null) {
    branch.unshift(texts.get(id)?.text ?? "");
  }
  const path = r.path.map((step, i) => ({
    decoder: step.decoder,
    key: step.key,
    text: i === r.path.length - 1 ? r.plaintext : (branch[i + 1] ?? null),
    checker: step.checker,
    checkerName: step.checkerName,
    description: step.description,
    confidence: step.confidence,
  }));
  return {
    plaintext: r.plaintext,
    path,
    checker: r.checker,
    checkerName: r.checkerName,
    description: r.description,
    confidence: r.confidence,
    deepPass: r.deepPass,
    elapsedMs: r.elapsedMs,
    nodeId: r.nodeId,
  };
}

async function run(request: Decode): Promise<void> {
  const { id, input, options } = request;
  const budget = request.memoryLimit || DEFAULT_MEMORY_LIMIT;
  let search: Search;
  try {
    search = new Search(input, searchOptions(options));
  } catch (error) {
    const d = describe(error);
    // Options Ciphey rejects: with a crib set, a crib that doesn't compile
    const kind = d.kind ?? (options.regex && /regex/i.test(d.message) ? "crib" : undefined);
    post({ type: "error", id, message: d.message, kind });
    return;
  }
  const texts = new Map<number, { parent: number | null; text: string }>();
  // The most one step has grown the memory: the next may grow it as much
  let stepGrowth = 0;
  current = { id, search, texts };
  try {
    for (;;) {
      const before = memoryBytes();
      const p: SearchProgress = search.step(STEP_MS);
      if (current?.search !== search) return; // cancelled or replaced while stepping
      stepGrowth = Math.max(stepGrowth, memoryBytes() - before);
      // Stop before the module runs out of memory, if the next step could take it past the
      // budget (it can't give memory back: the page starts a new worker for the next search)
      const full = p.status === "running" && memoryBytes() + stepGrowth > budget;
      const nodes: TreeNode[] = p.nodes.map((n) => ({
        id: n.id,
        parent: n.parent,
        depth: n.depth,
        decoder: n.decoder,
        key: n.key,
        text: n.text,
        length: n.length,
        cost: n.cost,
        queuedChildren: n.children,
      }));
      for (const n of nodes) texts.set(n.id, { parent: n.parent, text: n.text });
      post({
        type: "update",
        id,
        update: {
          status: full ? "memory_full" : p.status,
          elapsedMs: p.elapsedMs,
          expanded: p.expanded,
          queued: p.queued,
          seen: p.seen,
          depth: p.depth,
          nodes,
          results: p.results.map((r) =>
```

### Core Architecture Module: `web/src/workers/identify.worker.ts`
```
// The Identify page's worker: loads pyWhat's WebAssembly module and identifies text in the
// background, so typing stays smooth on large texts.
//
// pyWhat's output repeats each format's whole entry for every match (its URL regex alone is
// 18,056 characters): about 11 KB of JSON per match on average and 41 KB per URL. One call on
// 100,000 characters dense with identifiers makes over 100 MB of it. So a long text goes to
// pyWhat in pieces of about 10,000 characters, cut at line ends (or spaces), and the worker
// stops at MAX_MATCHES. A match that would cross a cut is missed; with lines, rarely.

import init, { identify, tags, version } from "../wasm/identify/identify.js";
import wasmUrl from "../wasm/identify/identify_bg.wasm?url";
import type { IdentifyEvent, IdentifyMatch, IdentifyRequest } from "../lib/protocol";
import { MAX_MATCHES, pieces } from "../lib/pieces";
import { flattenMatches, identifyOptionsJson } from "../lib/pywhat";

declare const self: DedicatedWorkerGlobalScope;
const post = (event: IdentifyEvent) => self.postMessage(event);

/** Why the module didn't load, in words for the page. */
function loadFailure(error: unknown, name: string): string {
  return error instanceof WebAssembly.CompileError
    ? `This browser can’t run ${name}. Try a recent Chrome, Firefox or Safari.`
    : `Couldn’t download ${name}. Check the connection, then press Try Again.`;
}

const PIECE = 10_000;

const ready = init({ module_or_path: wasmUrl })
  .then(() => {
    post({ type: "ready", version: version(), tags: JSON.parse(tags()) as string[] });
    return true;
  })
  .catch((error: unknown) => {
    // The detail (a URL, a status) is for the console; the page says what to do
    console.error(error);
    post({ type: "error", id: null, message: loadFailure(error, "pyWhat") });
    return false;
  });

self.onmessage = async (event: MessageEvent<IdentifyRequest>) => {
  if (!(await ready)) return;
  const { id, text, options } = event.data;
  const started = performance.now();
  const json = identifyOptionsJson(options);
  const matches: IdentifyMatch[] = [];
  const regexes = new Map<string, string>();
  let capped = false;
  try {
    for (const piece of pieces(text, PIECE, !options.boundaryless)) {
      const found = flattenMatches(identify(piece, json), regexes);
      if ("error" in found) {
        post({ type: "error", id, message: found.error });
        return;
      }
      for (const m of found) {
        matches.push({ ...m, id: matches.length });
        if (matches.length >= MAX_MATCHES) break;
      }
      if (matches.length >= MAX_MATCHES) {
        capped = true;
        break;
      }
    }
    post({ type: "identified", id, matches, regexes, capped, elapsedMs: performance.now() - started });
  } catch (error) {
    // A panic aborts the module: the page starts a new worker
    const crashed = error instanceof WebAssembly.RuntimeError;
    post({ type: "error", id, message: crashed ? "pyWhat crashed on this text. Try a smaller part of it." : `pyWhat failed on this text: ${String(error)}`, crashed });
  }
};

```

### Core Architecture Module: `web/src/workers/language.worker.ts`
```
// The language page's worker: loads gibberish-or-not's WebAssembly module and scores text.

import init, { detect, isPassword, languages } from "../wasm/language/language.js";
import wasmUrl from "../wasm/language/language_bg.wasm?url";
import type { LanguageEvent, LanguageRequest } from "../lib/protocol";

declare const self: DedicatedWorkerGlobalScope;

/** Why the module didn't load, in words for the page. */
function loadFailure(error: unknown, name: string): string {
  return error instanceof WebAssembly.CompileError
    ? `This browser can’t run ${name}. Try a recent Chrome, Firefox or Safari.`
    : `Couldn’t download ${name}. Check the connection, then press Try Again.`;
}
const post = (event: LanguageEvent) => self.postMessage(event);

const ready = init({ module_or_path: wasmUrl })
  .then(() => {
    post({ type: "ready", languages: languages() });
    return true;
  })
  .catch((error: unknown) => {
    // The detail (a URL, a status) is for the console; the page says what to do
    console.error(error);
    post({ type: "error", id: null, message: loadFailure(error, "gibberish-or-not") });
    return false;
  });

self.onmessage = async (event: MessageEvent<LanguageRequest>) => {
  if (!(await ready)) return;
  const { id, text, sensitivity } = event.data;
  const started = performance.now();
  try {
    const d = detect(text, sensitivity);
    const verdict = { isLanguage: d.isLanguage, language: d.language ?? null, score: d.score, isPassword: isPassword(text) };
    d.free();
    post({ type: "detected", id, verdict, elapsedMs: performance.now() - started });
  } catch (error) {
    // A panic aborts the module: the page starts a new worker
    const crashed = error instanceof WebAssembly.RuntimeError;
    post({ type: "error", id, message: crashed ? "gibberish-or-not crashed on this text." : `gibberish-or-not failed on this text: ${String(error)}`, crashed });
  }
};

```

### Core Architecture Module: `benches/checkers.rs`
```
//! The plaintext checkers: English (gibberish detection), LemmeKnow (regex database of
//! known formats), the common-password list, and Athena, which runs them in turn and is
//! what every decoder calls on every candidate.
//!
//! Misses matter most: during a search almost every candidate is rejected, and a
//! rejected candidate pays for every checker Athena runs.
//!
//! The regex and wordlist checkers need a different global config, see `crib.rs`.
//!
//! Run: `cargo bench --bench checkers` (add `-- athena` to run one checker).

mod common;

use ciphey::checkers::athena::Athena;
use ciphey::checkers::checker_type::{Check, Checker};
use ciphey::checkers::english::EnglishChecker;
use ciphey::checkers::lemmeknow_checker::LemmeKnow;
use ciphey::checkers::password::PasswordChecker;
use ciphey::checkers::CheckerTypes;
use common::CheckerFixtures;
use criterion::{criterion_group, criterion_main, BenchmarkId, Criterion, Throughput};
use std::hint::black_box;
use std::time::Duration;

fn checkers(c: &mut Criterion) {
    common::init(common::bench_config());
    let fixtures: CheckerFixtures = common::load("checkers.toml");

    let mut group = c.benchmark_group("checkers");
    group
        .warm_up_time(Duration::from_millis(500))
        .measurement_time(Duration::from_secs(2));

    for case in fixtures.case.iter().filter(|c| !c.crib) {
        let text = fixtures.input(&case.input);
        let checker = match case.checker.as_str() {
            "english" => CheckerTypes::CheckEnglish(Checker::<EnglishChecker>::new()),
            "lemmeknow" => CheckerTypes::CheckLemmeKnow(Checker::<LemmeKnow>::new()),
            "password" => CheckerTypes::CheckPassword(Checker::<PasswordChecker>::new()),
            "athena" => CheckerTypes::CheckAthena(Checker::<Athena>::new()),
            other => panic!("unknown checker {other:?} in checkers.toml"),
        }
        .with_sensitivity(common::sensitivity(case.sensitivity.as_deref()));

        let name = case.bench_name();
        assert_eq!(
            checker.check(text).is_identified,
            case.identified,
            "{name} on {}: is_identified changed",
            case.input
        );
        group.throughput(Throughput::Bytes(text.len() as u64));
        group.bench_with_input(BenchmarkId::new(name, &case.input), text, |b, text| {
            b.iter(|| checker.check(black_box(text)))
        });
    }
    group.finish();
}

criterion_group!(benches, checkers);
criterion_main!(benches);

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1256** (2026-12-24): **Inputs with no plaintext that still get an answer: 2 of 39 (Hill, Null cipher, Baconian, T9)**
  *Symptoms*: Since #1163 Ciphey seldom answers an input that has no plaintext, but it still does for 2 of the 39 `no_answer` cases of the end-to-end corpus (`run.py --category no_answer`, master at `8e072cb4`, 0.13.0), with a high confidence:  | Input | Answer | Path | Confidence | |---|---|---|---:| | `DONKESRPQONFYCDHCFHK` (random letters) | `WRONSOTOWEHAWGHETHEF` | Hill | 0.9 | | `trand t cte was leaitst versulloums gre` (English-like letters) | `FLUB` | rot47 → Baconian | 0.81 |  390 more inputs made by the corpus's generator with ten other seeds get 6 answers:  | Input | Answer | Path | |---|---|---| | `qzvfmtmjfzhhuckdsssg` | `nmondenwilitaclacioo` | Hill | | `. . .... .-.. .- -. . ...- .-- -- --- .. . .-- -. .--- --. .` | `GUNWANCHEGOSOURACEWNWISH` | Morse Code → Hill | | `relomerorl ilorntid uine on rleryourrsatw sthealencliou wied` | `LONEHEEYER` | Null cipher | | `yrou tntnopepami ihwt eth tsednit is no tydrhaus at rtehe` | `YTIETINTAR` | Null cipher | | `on kn hem therove iscou thenkithemouleree ivathache f whe t ` | `CKNERLATITHDUGA` | rot47 → Baconian | | `uerous am the e whered be s men ttomullyseasththeveve pe of` | the input itself | - |  `cargo bench --bench plaintext -- --e2e` has one more: T9 reads the card number `4961120871966029` as `496 a us won by`.  **What they have in common.** One key-fitting cracker is enough for the plaintext checks to pass by chance, and the rule only looks at two or more free steps.  - **Hill** tries all 157,248 2x2 keys from 20 letters on, 

- **Issue #1254** (2026-12-24): **Vigenère: 28 of 100 sentences found, 62 before #1163 (and 0 of 100 reversed)**
  *Symptoms*: Ciphey 0.13.0 finds fewer than half as many plain Vigenère ciphertexts as master did before #1163, and none of the reversed ones measured below.  ``` $ ciphey -d -t 'Elq hepeeiep me phcmqr hyhqf gsi azq zew hepi zsnc xts etzqf oj xts ocmpur' ⛔️ ciphey has failed to decode the text. ```  This is Vigenère with the key `LEMON`, one of the 20 cases of #1031. Master at `4936513e`, just before #1163, answers `The treasure is buried under the old oak tree near the river by the bridge` via `atbash → Beaufort`.  **Cause.** The Vigenère decoder's own key search doesn't find `LEMON` here. Beaufort's does: Atbash and then Beaufort undoes Vigenère, with every key letter `k` replaced by `25 - k` (`OVNLM`). The search used to get there by itself. #1163's rule (`src/decoders/freedom.rs`) rejects a key-fitting cracker behind a transform, and this path is one.  **How much it costs.** 100 held-out sentences from `benches/data/plaintext/gutenberg.tsv` (30 to 79 letters), each encrypted with one of `KEY`, `LEMON`, `CIPHER`, `SECRET` and `CRYPTO`; 5 s timeout, no crib:  | | `4936513e` (before) | `8e072cb4` (0.13.0) | |---|---:|---:| | Vigenère: right | 62 | 28 | | ... of them via `Vigenere` / `atbash → Beaufort` | 28 / 34 | 28 / 0 | | Vigenère, then reversed: right | 62 | 0 | | wrong answers, both sets (200 inputs) | 11 | 1 |  `docs/benchmark-e2e.md` gave the cost as Vigenère under Reverse only (6 of 32 before, 0 after). Corpus v1 has four Vigenère cases and all four still pass, so it doesn't show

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

### Incident Patch 1: `8df2681f` (2026-12-25)
**Commit Message**: [ImgBot] Optimize images (#1264)

* [ImgBot] Optimize images

*Total -- 1,896.89kb -> 1,576.77kb (16.88%)

/web/screenshots/home-result-mobile.png -- 106.81kb -> 78.92kb (26.12%)
/web/public/og.png -- 76.72kb -> 58.93kb (23.19%)
/web/screenshots/home-first-visit-mobile.png -- 92.15kb -> 71.02kb (22.93%)
/web/screenshots/identify-light-mobile.png -- 86.03kb -> 67.88kb (21.1%)
/web/screenshots/home-theme-capptucin.png -- 101.38kb -> 83.32kb (17.82%)
/web/screenshots/home-theme-darcula.png -- 101.48kb -> 83.82kb (17.41%)
/web/screenshots/identify-dark-desktop.png -- 125.04kb -> 103.47kb (17.25%)
/web/screenshots/home-result-dark.png -- 162.41kb -> 134.87kb (16.96%)
/web/screenshots/home-theme-girly.png -- 101.52kb -> 84.52kb (16.74%)
/web/screenshots/home-first-visit.png -- 108.50kb -> 90.66kb (16.44%)
/web/screenshots/home-result.png -- 161.86kb -> 135.95kb (16.01%)
/web/screenshots/language-dark-desktop.png -- 108.56kb -> 91.65kb (15.58%)
/web/screenshots/identify-light-desktop.png -- 122.73kb -> 103.89kb (15.35%)
/web/screenshots/home-hash.png -- 63.16kb -> 53.74kb (14.91%)
/web/screenshots/home-settings.png -- 87.20kb -> 75.48kb (13.44%)
/web/screenshots/language-light-desktop.png

**File**: `web/src/styles/barbie/charms.svg` (modified, +1/-1)
```diff
@@ -1 +1 @@
-<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 196 764" width="196" height="764"><path d="M18 0V234M58 0V374M98 0V484M138 0V614M178 0V744" stroke="#ffa3d1" stroke-width="1.5"/><path d="M18 47.3C12.7 43.1 10 40.4 10 37.1C10 34.5 11.9 32.7 14.3 32.7C15.8 32.7 17.2 33.5 18 34.7C18.8 33.5 20.2 32.7 21.7 32.7C24.1 32.7 26 34.5 26 37.1C26 40.4 23.3 43.1 18 47.3Z" fill="#ffa3d1"/><circle cx="18" cy="88" r="4" fill="#ffa3d1"/><path d="M18 125C18.8 132 22 135.2 29 136C22 136.8 18.8 140 18 147C17.2 140 14 136.8 7 136C14 135.2 17.2 132 18 125Z" fill="#ffa3d1"/><circle cx="18" cy="184" r="4" fill="#ffa3d1"/><path d="M18 248.7C7.3 240.1 2 234.8 2 228.1C2 223.1 5.9 219.3 10.5 219.3C13.6 219.3 16.4 220.9 18 223.5C19.6 220.9 22.4 219.3 25.5 219.3C30.1 219.3 34 223.1 34 228.1C34 234.8 28.7 240.1 18 248.7Z" fill="#e0218a"/><circle cx="58" cy="64" r="4" fill="#ffa3d1"/><path d="M58 101C58.8 108 62 111.2 69 112C62 112.8 58.8 116 58 123C57.2 116 54 112.8 47 112C54 111.2 57.2 108 58 101Z" fill="#ffa3d1"/><circle cx="58" cy="160" r="4" fill="#ffa3d1"/><path d="M58 215.3C52.7 211.1 50 208.4 50 205.1C50 202.5 51.9 200.7 54.3 200.7C55.8 200.7 57.2 201.5 58 202.7C58.8 201.5 60.2 200.7 61.7 200.7C64.1 200.7 66 202.5 66 205.1C66 208.4 63.3 211.1 58 215.3Z" fill="#ffa3d1"/><circle cx="58" cy="256" r="4" fill="#ffa3d1"/><path d="M58 293C58.8 300 62 303.2 69 304C62 304.8 58.8 308 58 315C57.2 308 54 304.8 47 304C54 303.2 57.2 300 58 293Z" fill="#ffa3d1"/><path d="M58 350C59.5 362.7 65.3 368.5 78 370C65.3 371.5 59.5 377.3 58 390C56.5 377.3 50.7 371.5 38 370C50.7 368.5 56.5 362.7 58 350Z" fill="#ff69b4"/><path d="M98 17C98.8 24 102 27.2 109 28C102 28.8 98.8 32 98 39C97.2 32 94 28.8 87 28C94 27.2 97.2 24 98 17Z" fill="#ffa3d1"/><circle cx="98" cy="76" r="4" fill="#ffa3d1"/><path d="M98 131.3C92.7 127.1 90 124.4 90 121.1C90 118.5 91.9 116.7 94.3 116.7C95.8 116.7 97.2 117.5 98 118.7C98.8 117.5 100.2 116.7 101.7 116.7C104.1 116.7 106 118.5 106 121.1C106 124.4 103.3 127.1 98 131.3Z" fill="#ffa3d1"/><circle cx="98" cy="172" r="4" fill="#ffa3d1"/><path d="M98 209C98.8 216 102 219.2 109 220C102 220.8 98.8 224 98 231C97.2 224 94 220.8 87 220C94 219.2 97.2 216 98 209Z" fill="#ffa3d1"/><circle cx="98" cy="268" r="4" fill="#ffa3d1"/><path d="M98 323.3C92.7 319.1 90 316.4 90 313.1C90 310.5 91.9 308.7 94.3 308.7C95.8 308.7 97.2 309.5 98 310.7C98.8 309.5 100.2 308.7 101.7 308.7C104.1 308.7 106 310.5 106 313.1C106 316.4 103.3 319.1 98 323.3Z" fill="#ffa3d1"/><circle cx="98" cy="364" r="4" fill="#ffa3d1"/><path d="M98 401C98.8 408 102 411.2 109 412C102 412.8 98.8 416 98 423C97.2 416 94 412.8 87 412C94 411.2 97.2 408 98 401Z" fill="#ffa3d1"/><path d="M98 498.7C87.3 490.1 82 484.8 82 478.1C82 473.1 85.9 469.3 90.5 469.3C93.6 469.3 96.4 470.9 98 473.5C99.6 470.9 102.4 469.3 105.5 469.3C110.1 469.3 114 473.1 114 478.1C114 484.8 108.7 490.1 98 498.7Z" fill="#e0218a"/><circle cx="138" cy="52" r="4" fill="#ffa3d1"/><path d="M138 107.3C132.7 103.1 130 100.4 130 97.1C130 94.5 131.9 92.7 134.3 92.7C135.8 92.7 137.2 93.5 138 94.7C138.8 93.5 140.2 92.7 141.7 92.7C144.1 92.7 146 94.5 146 97.1C146 100.4 143.3 103.1 138 107.3Z" fill="#ffa3d1"/><circle cx="138" cy="148" r="4" fill="#ffa3d1"/><path d="M138 185C138.8 192 142 195.2 149 196C142 196.8 138.8 200 138 207C137.2 200 134 196.8 127 196C134 195.2 137.2 192 138 185Z" fill="#ffa3d1"/><circle cx="138" cy="244" r="4" fill="#ffa3d1"/><path d="M138 299.3C132.7 295.1 130 292.4 130 289.1C130 286.5 131.9 284.7 134.3 284.7C135.8 284.7 137.2 285.5 138 286.7C138.8 285.5 140.2 284.7 141.7 284.7C144.1 284.7 146 286.5 146 289.1C146 292.4 143.3 295.1 138 299.3Z" fill="#ffa3d1"/><circle cx="138" cy="340" r="4" fill="#ffa3d1"/><path d="M138 377C138.8 384 142 387.2 149 388C142 388.8 138.8 392 138 399C137.2 392 134 388.8 127 388C134 387.2 137.2 384 138 377Z" fill="#ffa3d1"/><circle cx="138" cy="436" r="4" fill="#ffa3d1"/><path d="M138 491.3C132.7 487.1 130 484.4 130 481.1C130 478.5 131.9 476.7 134.3 476.7C135.8 476.7 137.2 477.5 138 478.7C138.8 477.5 140.2 476.7 141.7 476.7C144.1 476.7 146 478.5 146 481.1C146 484.4 143.3 487.1 138 491.3Z" fill="#ffa3d1"/><circle cx="138" cy="532" r="4" fill="#ffa3d1"/><path d="M138 590C139.5 602.7 145.3 608.5 158 610C145.3 611.5 139.5 617.3 138 630C136.5 617.3 130.7 611.5 118 610C130.7 608.5 136.5 602.7 138 590Z" fill="#ff69b4"/><path d="M178 43.3C172.7 39.1 170 36.4 170 33.1C170 30.5 171.9 28.7 174.3 28.7C175.8 28.7 177.2 29.5 178 30.7C178.8 29.5 180.2 28.7 181.7 28.7C184.1 28.7 186 30.5 186 33.1C186 36.4 183.3 39.1 178 43.3Z" fill="#ffa3d1"/><circle cx="178" cy="84" r="4" fill="#ffa3d1"/><path d="M178 121C178.8 128 182 131.2 189 132C182 132.8 178.8 136 178 143C177.2 136 174 132.8 167 132C174 131.2 177.2 128 178 121Z" fill="#ffa3d1"/><circle cx="178" cy="180" r="4" fill="#ffa3d1"/><path d="M178 235.3C172.7 231.1 170 228.4 170 225.1C170 222.5 171.9 220.7 174.3 220.7C175.8 220.7 177.2 221.5 178 222.7C178.8 221.5 180.2 220.7 181.7 220.7C184.1 220.7 186 222.5 186 225.1C186 228.4 183.3 231.
```

**File**: `web/src/styles/barbie/heart.svg` (modified, +1/-1)
```diff
@@ -1 +1 @@
-<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 22" width="24" height="22"><path d="M12 22C4 15.6 0 11.6 0 6.6C0 2.8 2.9 0 6.4 0C8.7 0 10.8 1.2 12 3.1C13.2 1.2 15.3 0 17.6 0C21.1 0 24 2.8 24 6.6C24 11.6 20 15.6 12 22Z"/></svg>
+<svg xmlns="http://www.w3.org/2000/svg" width="24" height="22" viewBox="0 0 24 22"><path d="M12 22C4 15.6 0 11.6 0 6.6C0 2.8 2.9 0 6.4 0C8.7 0 10.8 1.2 12 3.1C13.2 1.2 15.3 0 17.6 0C21.1 0 24 2.8 24 6.6C24 11.6 20 15.6 12 22Z"/></svg>
\ No newline at end of file
```

**File**: `web/src/styles/barbie/mirror.svg` (modified, +1/-1)
```diff
@@ -1 +1 @@
-<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 76 76" width="76" height="76"><path d="M24 0H52A24 24 0 0 1 76 24V52A24 24 0 0 1 52 76H24A24 24 0 0 1 0 52V24A24 24 0 0 1 24 0ZM24 16A8 8 0 0 0 16 24V52A8 8 0 0 0 24 60H52A8 8 0 0 0 60 52V24A8 8 0 0 0 52 16Z" fill="#e0218a"/><g fill="#fff3c4"><circle cx="38" cy="8" r="4"/><circle cx="38" cy="68" r="4"/><circle cx="8" cy="38" r="4"/><circle cx="68" cy="38" r="4"/><circle cx="12.5" cy="12.5" r="4"/><circle cx="63.5" cy="12.5" r="4"/><circle cx="12.5" cy="63.5" r="4"/><circle cx="63.5" cy="63.5" r="4"/></g></svg>
+<svg xmlns="http://www.w3.org/2000/svg" width="76" height="76" viewBox="0 0 76 76"><path fill="#e0218a" d="M24 0H52A24 24 0 0 1 76 24V52A24 24 0 0 1 52 76H24A24 24 0 0 1 0 52V24A24 24 0 0 1 24 0ZM24 16A8 8 0 0 0 16 24V52A8 8 0 0 0 24 60H52A8 8 0 0 0 60 52V24A8 8 0 0 0 52 16Z"/><g fill="#fff3c4"><circle cx="38" cy="8" r="4"/><circle cx="38" cy="68" r="4"/><circle cx="8" cy="38" r="4"/><circle cx="68" cy="38" r="4"/><circle cx="12.5" cy="12.5" r="4"/><circle cx="63.5" cy="12.5" r="4"/><circle cx="12.5" cy="63.5" r="4"/><circle cx="63.5" cy="63.5" r="4"/></g></svg>
\ No newline at end of file
```

**File**: `web/src/styles/evangelion/hexagons.svg` (modified, +1/-1)
```diff
@@ -1 +1 @@
-<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 42 72" width="42" height="72"><path d="M10.5 18V42L31.5 54V78M10.5 42L-10.5 54M31.5 54L52.5 42M31.5-18V6L10.5 18L-10.5 6M31.5 6L52.5 18" fill="none" stroke="#4b2c78"/></svg>
+<svg xmlns="http://www.w3.org/2000/svg" width="42" height="72" viewBox="0 0 42 72"><path fill="none" stroke="#4b2c78" d="M10.5 18V42L31.5 54V78M10.5 42L-10.5 54M31.5 54L52.5 42M31.5-18V6L10.5 18L-10.5 6M31.5 6L52.5 18"/></svg>
\ No newline at end of file
```

**File**: `web/src/styles/lumon/grid.svg` (modified, +1/-1)
```diff
@@ -1 +1 @@
-<svg xmlns="http://www.w3.org/2000/svg" width="468" height="288" viewBox="0 0 468 288"><defs><path id="n0" d="M1 35H-1Q-9 35 -13 31Q-18 26 -18 18V-18Q-18 -26 -13 -31Q-9 -35 -1 -35H1Q9 -35 13 -31Q18 -26 18 -18V18Q18 26 13 31Q9 35 1 35ZM1 -28H-1Q-5 -28 -7 -25Q-9 -23 -9 -20V7L9 -20Q9 -23 7 -25Q5 -28 1 -28ZM-1 28H1Q5 28 7 25Q9 23 9 20V-7L-9 20Q-9 23 -7 25Q-5 28 -1 28Z"/><path id="n1" d="M-3 28V-27L-17 -22V-30L-4 -35H6V28H17V35H-16V28Z"/><path id="n2" d="M0 3Q3 -1 4 -3Q5 -5 5 -7Q6 -9 6 -13V-20Q6 -23 4 -25Q1 -27 -2 -27H-14V-35H-4Q5 -35 10 -31Q14 -26 14 -18V-14Q14 -9 14 -6Q13 -3 12 0Q10 2 8 6L-7 27H16V35H-16V26Z"/><path id="n3" d="M-2 35H-15V28H-1Q3 28 4 26Q6 24 6 20V10Q6 7 4 5Q2 3 -1 3H-12V-5H-2Q1 -5 3 -7Q5 -9 5 -12V-20Q5 -24 3 -26Q2 -28 -2 -28H-15V-35H-3Q5 -35 10 -31Q14 -28 14 -19V-13Q14 -5 8 -2Q15 2 15 11V19Q15 28 11 31Q7 35 -2 35Z"/><path id="n4" d="M2 35V19H-18V11L-8 -35H0L-10 12H2V-11H11V12H18V19H11V35Z"/><path id="n5" d="M-2 35H-15V28H-1Q3 28 5 26Q6 24 6 20V8Q6 4 4 2Q2 0 -1 0H-14V-35H14V-28H-6V-7H-2Q6 -7 11 -3Q15 0 15 8V19Q15 28 11 31Q7 35 -2 35Z"/><path id="n6" d="M2 35H-2Q-8 35 -13 31Q-17 26 -17 18V-18Q-17 -26 -13 -31Q-8 -35 0 -35H13V-27H0Q-4 -27 -6 -25Q-9 -23 -9 -20V-9H1Q10 -9 14 -5Q18 -1 18 7V18Q18 26 13 31Q9 35 2 35ZM-1 28H2Q5 28 7 25Q9 23 9 20V5Q9 2 7 0Q6 -2 2 -2H-9V20Q-9 23 -7 25Q-5 28 -1 28Z"/><path id="n7" d="M8 -28H-17V-35H16V-25L-2 35H-11Z"/><path id="n8" d="M1 35H-1Q-10 35 -14 31Q-18 28 -18 19V11Q-18 2 -12 -2Q-17 -5 -17 -13V-19Q-17 -27 -13 -31Q-9 -35 -1 -35H1Q9 -35 13 -31Q17 -27 17 -19V-13Q17 -5 12 -2Q18 2 18 11V19Q18 28 14 31Q10 35 1 35ZM-8 -20V-12Q-8 -9 -7 -7Q-5 -5 -2 -5H1Q4 -5 6 -7Q8 -9 8 -12V-20Q8 -24 7 -26Q5 -28 1 -28H-2Q-6 -27 -7 -26Q-8 -24 -8 -20ZM2 3H-2Q-6 3 -8 5Q-10 7 -10 10V20Q-10 24 -8 26Q-6 28 -3 28H2Q6 28 8 26Q10 24 10 20V10Q10 7 8 5Q6 3 2 3Z"/><path id="n9" d="M-2 -35H2Q9 -35 13 -31Q18 -26 18 -18V18Q18 26 13 31Q9 35 0 35H-12V27H1Q5 27 7 25Q9 23 9 20V9H-1Q-9 9 -13 5Q-17 1 -17 -7V-18Q-17 -26 -13 -31Q-8 -35 -2 -35ZM1 -28H-1Q-5 -28 -7 -25Q-9 -23 -9 -20V-5Q-9 -2 -7 0Q-5 2 -2 2H9V-20Q9 -23 7 -25Q5 -28 1 -28Z"/></defs><g fill="#1f3b50" transform="scale(.13)"><use href="#n3" x="62" y="115"/><use href="#n4" x="262" y="115"/><use href="#n1" x="462" y="115"/><use href="#n6" x="662" y="115"/><use href="#n7" x="862" y="115"/><use href="#n2" x="1062" y="115"/><use href="#n1" x="1262" y="115"/><use href="#n1" x="1462" y="115"/><use href="#n0" x="1662" y="115"/><use href="#n6" x="1862" y="115"/><use href="#n8" x="2062" y="115"/><use href="#n4" x="2262" y="115"/><use href="#n0" x="2462" y="115"/><use href="#n3" x="2662" y="115"/><use href="#n8" x="2862" y="115"/><use href="#n8" x="3062" y="115"/><use href="#n5" x="3262" y="115"/><use href="#n4" x="3462" y="115"/><use href="#n2" x="62" y="300"/><use href="#n1" x="262" y="300"/><use href="#n4" x="462" y="300"/><use href="#n3" x="662" y="300"/><use href="#n0" x="862" y="300"/><use href="#n4" x="1062" y="300"/><use href="#n4" x="1262" y="300"/><use href="#n3" x="1462" y="300"/><use href="#n2" x="1662" y="300"/><use href="#n4" x="1862" y="300"/><use href="#n4" x="2062" y="300"/><use href="#n5" x="2262" y="300"/><use href="#n1" x="2462" y="300"/><use href="#n9" x="2662" y="300"/><use href="#n5" x="2862" y="300"/><use href="#n6" x="3062" y="300"/><use href="#n8" x="3262" y="300"/><use href="#n3" x="3462" y="300"/><use href="#n2" x="62" y="485"/><use href="#n3" x="262" y="485"/><use href="#n7" x="462" y="485"/><use href="#n4" x="662" y="485"/><use href="#n1" x="862" y="485"/><use href="#n8" x="1062" y="485"/><use href="#n4" x="1262" y="485"/><use href="#n0" x="1462" y="485"/><use href="#n4" x="1662" y="485"/><use href="#n9" x="1862" y="485"/><use href="#n4" x="2062" y="485"/><use href="#n8" x="2262" y="485"/><use href="#n3" x="2462" y="485"/><use href="#n6" x="2662" y="485"/><use href="#n6" x="2862" y="485"/><use href="#n9" x="3062" y="485"/><use href="#n4" x="3262" y="485"/><use href="#n6" x="3462" y="485"/><use href="#n7" x="62" y="669"/><use href="#n2" x="262" y="669"/><use href="#n3" x="462" y="669"/><use href="#n4" x="662" y="669"/><use href="#n4" x="862" y="669"/><use href="#n0" x="1062" y="669"/><use href="#n1" x="1262" y="669"/><use href="#n0" x="1462" y="669"/><use href="#n7" x="1662" y="669"/><use href="#n4" x="1862" y="669"/><use href="#n8" x="2062" y="669"/><use href="#n8" x="2262" y="669"/><use href="#n7" x="2462" y="669"/><use href="#n5" x="2662" y="669"/><use href="#n2" x="2862" y="669"/><use href="#n3" x="3062" y="669"/><use href="#n1" x="3262" y="669"/><use href="#n6" x="3462" y="669"/><use href="#n3" x="62" y="854"/><use href="#n7" x="262" y="854"/><use href="#n4" x="462" y="854"/><use href="#n2" x="662" y="854"/><use href="#n5" x="862" y="854"/><use href="#n6" x="1062" y="854"/><use href="#n9" x="1262" y="854"/><use href="#n5" x="1462" y="854"/><use href="#n8" x="1662" y="854"/><use href="#n3" x="1862" y="854"/><use href="#n5" x="2062" y="854"/><use href="#n1" x="2262" y="854"/><use href="#n0" x="2462" y="854"/><use href="#n
```

**File**: `web/src/styles/lumon/hex.svg` (modified, +1/-1)
```diff
@@ -1 +1 @@
-<svg xmlns="http://www.w3.org/2000/svg" width="127" height="12" viewBox="0 0 127 12"><path fill="#9cc3cf" d="M3.4 10.2H3.1Q2.2 10.2 1.7 9.7Q1.1 9.2 1.1 8.2V3.8Q1.1 2.8 1.6 2.3Q2.2 1.8 3.1 1.8H3.4Q4.3 1.8 4.8 2.3Q5.4 2.8 5.4 3.8V8.2Q5.4 9.2 4.8 9.7Q4.3 10.2 3.4 10.2ZM3.4 2.7H3.1Q2.7 2.7 2.4 3Q2.1 3.2 2.1 3.6V6.9L4.4 3.6Q4.4 3.2 4.1 3Q3.8 2.7 3.4 2.7ZM3.1 9.3H3.4Q3.8 9.3 4.1 9Q4.4 8.8 4.4 8.4V5.1L2.1 8.4Q2.1 8.8 2.4 9Q2.7 9.3 3.1 9.3ZM8.6 10.2H7.5L9.3 7.1L7.6 4.2H8.8L9.9 6.2L11.1 4.2H12.2L10.5 7.1L12.4 10.2H11.2L9.9 7.9ZM16.9 10.2V8.3H14.4V7.3L15.7 1.8H16.7L15.4 7.5H16.9V4.7H17.9V7.5H18.8V8.3H17.9V10.2ZM23 10.2H21.5V9.3H23.1Q23.6 9.3 23.8 9.1Q24 8.9 24 8.4V7.2Q24 6.8 23.8 6.6Q23.5 6.3 23.1 6.3H21.9V5.4H23Q23.4 5.4 23.7 5.2Q23.9 4.9 23.9 4.5V3.6Q23.9 3.1 23.7 2.9Q23.5 2.7 23 2.7H21.5V1.8H22.9Q23.9 1.8 24.4 2.2Q24.9 2.7 24.9 3.7V4.4Q24.9 5.4 24.3 5.8Q25.1 6.3 25.1 7.3V8.3Q25.1 9.3 24.6 9.8Q24.1 10.2 23 10.2ZM30.2 10.2V8.3H27.8V7.3L29 1.8H30L28.8 7.5H30.2V4.7H31.3V7.5H32.2V8.3H31.3V10.2ZM36.4 1.8H36.9Q37.7 1.8 38.2 2.3Q38.8 2.9 38.8 3.8V8.2Q38.8 9.2 38.2 9.7Q37.7 10.2 36.6 10.2H35.2V9.3H36.7Q37.2 9.3 37.5 9Q37.7 8.8 37.7 8.4V7.1H36.6Q35.5 7.1 35 6.6Q34.6 6.2 34.6 5.2V3.8Q34.6 2.9 35.1 2.3Q35.6 1.8 36.4 1.8ZM36.8 2.7H36.5Q36.1 2.7 35.8 3Q35.6 3.2 35.6 3.6V5.4Q35.6 5.8 35.8 6Q36 6.2 36.4 6.2H37.7V3.6Q37.7 3.2 37.5 3Q37.2 2.7 36.8 2.7ZM43.1 10.2H41.5V9.3H43.2Q43.6 9.3 43.9 9.1Q44.1 8.9 44.1 8.4V6.9Q44.1 6.5 43.8 6.3Q43.6 6 43.2 6H41.6V1.8H44.9V2.7H42.6V5.1H43.1Q44.1 5.1 44.6 5.6Q45.1 6 45.1 7V8.3Q45.1 9.3 44.6 9.8Q44.2 10.2 43.1 10.2ZM50.1 10.2H49.9Q49 10.2 48.4 9.7Q47.9 9.2 47.9 8.2V3.8Q47.9 2.8 48.4 2.3Q48.9 1.8 49.9 1.8H50.1Q51.1 1.8 51.6 2.3Q52.1 2.8 52.1 3.8V8.2Q52.1 9.2 51.6 9.7Q51 10.2 50.1 10.2ZM50.1 2.7H49.9Q49.4 2.7 49.2 3Q48.9 3.2 48.9 3.6V6.9L51.1 3.6Q51.1 3.2 50.8 3Q50.6 2.7 50.1 2.7ZM49.9 9.3H50.1Q50.6 9.3 50.8 9Q51.1 8.8 51.1 8.4V5.1L48.9 8.4Q48.9 8.8 49.2 9Q49.4 9.3 49.9 9.3ZM64 4.2V5.4H62.8V4.2ZM64 9V10.2H62.8V9ZM76.8 10.2H76.6Q75.7 10.2 75.1 9.7Q74.6 9.2 74.6 8.2V3.8Q74.6 2.8 75.1 2.3Q75.7 1.8 76.6 1.8H76.8Q77.8 1.8 78.3 2.3Q78.9 2.8 78.9 3.8V8.2Q78.9 9.2 78.3 9.7Q77.8 10.2 76.8 10.2ZM76.8 2.7H76.6Q76.2 2.7 75.9 3Q75.6 3.2 75.6 3.6V6.9L77.8 3.6Q77.8 3.2 77.6 3Q77.3 2.7 76.8 2.7ZM76.6 9.3H76.8Q77.3 9.3 77.6 9Q77.8 8.8 77.8 8.4V5.1L75.6 8.4Q75.6 8.8 75.9 9Q76.2 9.3 76.6 9.3ZM82.1 10.2H80.9L82.8 7.1L81.1 4.2H82.3L83.4 6.2L84.6 4.2H85.7L83.9 7.1L85.8 10.2H84.6L83.4 7.9ZM90.4 10.2V8.3H87.9V7.3L89.2 1.8H90.1L88.9 7.5H90.4V4.7H91.4V7.5H92.3V8.3H91.4V10.2ZM96.9 10.2H96.6Q95.5 10.2 95 9.8Q94.6 9.3 94.6 8.3V7.3Q94.6 6.3 95.3 5.8Q94.7 5.4 94.7 4.4V3.7Q94.7 2.7 95.2 2.3Q95.7 1.8 96.6 1.8H96.9Q97.8 1.8 98.3 2.3Q98.8 2.7 98.8 3.7V4.4Q98.8 5.4 98.2 5.8Q99 6.3 99 7.3V8.3Q99 9.3 98.5 9.8Q98 10.2 96.9 10.2ZM95.7 3.6V4.5Q95.7 4.9 96 5.2Q96.2 5.4 96.5 5.4H96.9Q97.3 5.4 97.5 5.2Q97.8 4.9 97.8 4.5V3.6Q97.8 3.1 97.6 2.9Q97.4 2.7 96.9 2.7H96.5Q96.1 2.7 95.9 2.9Q95.7 3.1 95.7 3.6ZM97 6.3H96.5Q96.1 6.3 95.8 6.6Q95.6 6.8 95.6 7.2V8.4Q95.6 8.9 95.8 9.1Q96 9.3 96.4 9.3H97Q97.5 9.3 97.7 9.1Q97.9 8.9 97.9 8.4V7.2Q97.9 6.8 97.7 6.6Q97.4 6.3 97 6.3ZM103.7 10.2V8.3H101.2V7.3L102.5 1.8H103.5L102.3 7.5H103.7V4.7H104.7V7.5H105.6V8.3H104.7V10.2ZM109.9 10.2H108.3V9.3H110Q110.4 9.3 110.7 9.1Q110.9 8.9 110.9 8.4V6.9Q110.9 6.5 110.6 6.3Q110.4 6 110 6H108.4V1.8H111.7V2.7H109.4V5.1H109.9Q110.9 5.1 111.4 5.6Q111.9 6 111.9 7V8.3Q111.9 9.3 111.4 9.8Q111 10.2 109.9 10.2ZM116.6 10.2H115V9.3H116.7Q117.1 9.3 117.3 9.1Q117.6 8.9 117.6 8.4V6.9Q117.6 6.5 117.3 6.3Q117.1 6 116.7 6H115.1V1.8H118.4V2.7H116.1V5.1H116.6Q117.5 5.1 118.1 5.6Q118.6 6 118.6 7V8.3Q118.6 9.3 118.1 9.8Q117.6 10.2 116.6 10.2ZM123.3 1.8H123.7Q124.5 1.8 125.1 2.3Q125.6 2.9 125.6 3.8V8.2Q125.6 9.2 125.1 9.7Q124.5 10.2 123.5 10.2H122.1V9.3H123.6Q124 9.3 124.3 9Q124.6 8.8 124.6 8.4V7.1H123.4Q122.4 7.1 121.9 6.6Q121.4 6.2 121.4 5.2V3.8Q121.4 2.9 121.9 2.3Q122.5 1.8 123.3 1.8ZM123.6 2.7H123.3Q122.9 2.7 122.7 3Q122.4 3.2 122.4 3.6V5.4Q122.4 5.8 122.6 6Q122.9 6.2 123.3 6.2H124.6V3.6Q124.6 3.2 124.3 3Q124.1 2.7 123.6 2.7Z"/></svg>
+<svg xmlns="http://www.w3.org/2000/svg" width="127" height="12" viewBox="0 0 127 12"><path fill="#9cc3cf" d="M3.4 10.2H3.1Q2.2 10.2 1.7 9.7Q1.1 9.2 1.1 8.2V3.8Q1.1 2.8 1.6 2.3Q2.2 1.8 3.1 1.8H3.4Q4.3 1.8 4.8 2.3Q5.4 2.8 5.4 3.8V8.2Q5.4 9.2 4.8 9.7Q4.3 10.2 3.4 10.2ZM3.4 2.7H3.1Q2.7 2.7 2.4 3Q2.1 3.2 2.1 3.6V6.9L4.4 3.6Q4.4 3.2 4.1 3Q3.8 2.7 3.4 2.7ZM3.1 9.3H3.4Q3.8 9.3 4.1 9Q4.4 8.8 4.4 8.4V5.1L2.1 8.4Q2.1 8.8 2.4 9Q2.7 9.3 3.1 9.3ZM8.6 10.2H7.5L9.3 7.1L7.6 4.2H8.8L9.9 6.2L11.1 4.2H12.2L10.5 7.1L12.4 10.2H11.2L9.9 7.9ZM16.9 10.2V8.3H14.4V7.3L15.7 1.8H16.7L15.4 7.5H16.9V4.7H17.9V7.5H18.8V8.3H17.9V10.2ZM23 10.2H21.5V9.3H23.1Q23.6 9.3 23.8 9.1Q24 8.9 24 8.4V7.2Q24 6.8 23.8 6.6Q23.5 6.3 23.1 6.3H21.9V5.4H23Q23.4 5.4 23.7 5.2Q23.9 4.9 23.9 4.5V3.6Q23.9 3.1 23.7 2.9Q23.5 2.7 23 2.7H21.5V1.8H22.9Q23.9 1.8 24.4 2.2Q24.9 2.7 24.9 3.7V4.4Q24.9 5.4 24.3 5.8Q25.1 6.3 25.1 7.3V8.3Q25.1 9.3 24.6 9.8Q24.1 10.2 23 10.2ZM30.2 10.2V8.3H27.8V7.3L29 1.8H30L28.8 7.5H30.
```

**File**: `web/src/styles/lumon/mark.svg` (modified, +1/-1)
```diff
@@ -1 +1 @@
-<svg xmlns="http://www.w3.org/2000/svg" width="112" height="64" viewBox="0 0 112 64"><g fill="none" stroke="#2e6f6a" stroke-width="2"><ellipse cx="56" cy="32" rx="54" ry="30"/><path d="M40 4.4C20 12 20 52 40 59.6M72 4.4C92 12 92 52 72 59.6M2 32h22.5M87.5 32H110M12.5 14.5h16M83.5 14.5h16M12.5 49.5h16M83.5 49.5h16"/></g></svg>
+<svg xmlns="http://www.w3.org/2000/svg" width="112" height="64" viewBox="0 0 112 64"><g fill="none" stroke="#2e6f6a" stroke-width="2"><ellipse cx="56" cy="32" rx="54" ry="30"/><path d="M40 4.4C20 12 20 52 40 59.6M72 4.4C92 12 92 52 72 59.6M2 32h22.5M87.5 32H110M12.5 14.5h16M83.5 14.5h16M12.5 49.5h16M83.5 49.5h16"/></g></svg>
\ No newline at end of file
```

**File**: `web/src/styles/lumon/numbers.svg` (modified, +1/-1)
```diff
@@ -1 +1 @@
-<svg xmlns="http://www.w3.org/2000/svg" width="312" height="338" viewBox="0 0 312 338"><defs><path id="n0" d="M1 35H-1Q-9 35 -13 31Q-18 26 -18 18V-18Q-18 -26 -13 -31Q-9 -35 -1 -35H1Q9 -35 13 -31Q18 -26 18 -18V18Q18 26 13 31Q9 35 1 35ZM1 -28H-1Q-5 -28 -7 -25Q-9 -23 -9 -20V7L9 -20Q9 -23 7 -25Q5 -28 1 -28ZM-1 28H1Q5 28 7 25Q9 23 9 20V-7L-9 20Q-9 23 -7 25Q-5 28 -1 28Z"/><path id="n1" d="M-3 28V-27L-17 -22V-30L-4 -35H6V28H17V35H-16V28Z"/><path id="n2" d="M0 3Q3 -1 4 -3Q5 -5 5 -7Q6 -9 6 -13V-20Q6 -23 4 -25Q1 -27 -2 -27H-14V-35H-4Q5 -35 10 -31Q14 -26 14 -18V-14Q14 -9 14 -6Q13 -3 12 0Q10 2 8 6L-7 27H16V35H-16V26Z"/><path id="n3" d="M-2 35H-15V28H-1Q3 28 4 26Q6 24 6 20V10Q6 7 4 5Q2 3 -1 3H-12V-5H-2Q1 -5 3 -7Q5 -9 5 -12V-20Q5 -24 3 -26Q2 -28 -2 -28H-15V-35H-3Q5 -35 10 -31Q14 -28 14 -19V-13Q14 -5 8 -2Q15 2 15 11V19Q15 28 11 31Q7 35 -2 35Z"/><path id="n4" d="M2 35V19H-18V11L-8 -35H0L-10 12H2V-11H11V12H18V19H11V35Z"/><path id="n5" d="M-2 35H-15V28H-1Q3 28 5 26Q6 24 6 20V8Q6 4 4 2Q2 0 -1 0H-14V-35H14V-28H-6V-7H-2Q6 -7 11 -3Q15 0 15 8V19Q15 28 11 31Q7 35 -2 35Z"/><path id="n6" d="M2 35H-2Q-8 35 -13 31Q-17 26 -17 18V-18Q-17 -26 -13 -31Q-8 -35 0 -35H13V-27H0Q-4 -27 -6 -25Q-9 -23 -9 -20V-9H1Q10 -9 14 -5Q18 -1 18 7V18Q18 26 13 31Q9 35 2 35ZM-1 28H2Q5 28 7 25Q9 23 9 20V5Q9 2 7 0Q6 -2 2 -2H-9V20Q-9 23 -7 25Q-5 28 -1 28Z"/><path id="n7" d="M8 -28H-17V-35H16V-25L-2 35H-11Z"/><path id="n8" d="M1 35H-1Q-10 35 -14 31Q-18 28 -18 19V11Q-18 2 -12 -2Q-17 -5 -17 -13V-19Q-17 -27 -13 -31Q-9 -35 -1 -35H1Q9 -35 13 -31Q17 -27 17 -19V-13Q17 -5 12 -2Q18 2 18 11V19Q18 28 14 31Q10 35 1 35ZM-8 -20V-12Q-8 -9 -7 -7Q-5 -5 -2 -5H1Q4 -5 6 -7Q8 -9 8 -12V-20Q8 -24 7 -26Q5 -28 1 -28H-2Q-6 -27 -7 -26Q-8 -24 -8 -20ZM2 3H-2Q-6 3 -8 5Q-10 7 -10 10V20Q-10 24 -8 26Q-6 28 -3 28H2Q6 28 8 26Q10 24 10 20V10Q10 7 8 5Q6 3 2 3Z"/><path id="n9" d="M-2 -35H2Q9 -35 13 -31Q18 -26 18 -18V18Q18 26 13 31Q9 35 0 35H-12V27H1Q5 27 7 25Q9 23 9 20V9H-1Q-9 9 -13 5Q-17 1 -17 -7V-18Q-17 -26 -13 -31Q-8 -35 -2 -35ZM1 -28H-1Q-5 -28 -7 -25Q-9 -23 -9 -20V-5Q-9 -2 -7 0Q-5 2 -2 2H9V-20Q9 -23 7 -25Q5 -28 1 -28Z"/></defs><g fill="#3f6b80"><use href="#n0" transform="translate(13 13)scale(.15)"/><use href="#n8" transform="translate(39 13)scale(.15)"/><use href="#n1" transform="translate(65 13)scale(.15)"/><use href="#n8" transform="translate(91 13)scale(.15)"/><use href="#n3" transform="translate(117 13)scale(.15)"/><use href="#n6" transform="translate(143 13)scale(.15)"/><use href="#n5" transform="translate(169 13)scale(.15)"/><use href="#n8" transform="translate(195 13)scale(.15)"/><use href="#n4" transform="translate(221 13)scale(.15)"/><use href="#n9" transform="translate(247 13)scale(.15)"/><use href="#n2" transform="translate(273 13)scale(.15)"/><use href="#n9" transform="translate(299 13)scale(.15)"/><use href="#n4" transform="translate(13 39)scale(.15)"/><use href="#n1" transform="translate(39 39)scale(.15)"/><use href="#n4" transform="translate(65 39)scale(.15)"/><use href="#n6" transform="translate(91 38.9)scale(.15)"/><use href="#n5" transform="translate(116.9 38.9)scale(.15)"/><use href="#n4" transform="translate(143 38.8)scale(.15)"/><use href="#n1" transform="translate(169 38.7)scale(.15)"/><use href="#n5" transform="translate(195 38.8)scale(.15)"/><use href="#n4" transform="translate(221.1 38.9)scale(.15)"/><use href="#n0" transform="translate(247 38.9)scale(.15)"/><use href="#n9" transform="translate(273 39)scale(.15)"/><use href="#n9" transform="translate(299 39)scale(.15)"/><use href="#n3" transform="translate(13 65)scale(.15)"/><use href="#n1" transform="translate(39 65)scale(.15)"/><use href="#n3" transform="translate(64.9 64.9)scale(.15)"/><use href="#n1" transform="translate(90.9 64.8)scale(.15)"/><use href="#n8" transform="translate(116.8 64.5)scale(.15)"/><use href="#n7" transform="translate(142.8 64.2)scale(.16)"/><use href="#n6" transform="translate(169 64)scale(.16)"/><use href="#n1" transform="translate(195.2 64.2)scale(.16)"/><use href="#n1" transform="translate(221.2 64.5)scale(.16)"/><use href="#n6" transform="translate(247.2 64.8)scale(.15)"/><use href="#n0" transform="translate(273.1 64.9)scale(.15)"/><use href="#n1" transform="translate(299 65)scale(.15)"/><use href="#n9" transform="translate(13 91)scale(.15)"/><use href="#n6" transform="translate(39 91)scale(.15)"/><use href="#n6" transform="translate(64.8 90.9)scale(.15)"/><use href="#n7" transform="translate(90.5 90.5)scale(.16)"/><use href="#n3" transform="translate(247.5 90.5)scale(.16)"/><use href="#n8" transform="translate(273.2 90.8)scale(.15)"/><use href="#n9" transform="translate(299.1 91)scale(.15)"/><use href="#n1" transform="translate(13 117)scale(.15)"/><use href="#n3" transform="translate(38.9 117)scale(.15)"/><use href="#n6" transform="translate(64.5 116.8)scale(.15)"/><use href="#n0" transform="translate(273.5 116.7)scale(.16)"/><use href="#n7" transform="translate(299.1 116.9)scale(.15)"/><use href="#n7" transform="translate(13 143)scale(.15)"/><use href="#n9" transform="translat
```

#### Recent Merged Pull Requests:
- **PR #1298** (2026-12-25): Release 0.14.0 (@bee-san)
- **PR #1297** (2026-12-25): Rules for text in other languages, before their packs are compiled in (@bee-san)
- **PR #1296** (2026-12-25): Skill: what to do when decode finds nothing (@bee-san)
- **PR #1295** (2026-12-25): MCP: a server whose file was replaced goes on answering (@bee-san)
- **PR #1294** (2026-12-25): feat(web): a silent clip shows a first visit what the page is for (@bee-san)
- **PR #1293** (2026-12-25): A README made of films and pictures (@bee-san)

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
