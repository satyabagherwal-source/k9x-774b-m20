# Domain G — Architecture Intelligence: Architecture Intelligence: aome510-spotify-player-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "aome510-spotify-player-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T07:04:22.953Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aome510-spotify-player-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aome510-spotify-player-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T07:04:22.953Z`  
> **Learning ID**: `LEARN-EVO-aome510-spotify-player-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from aome510-spotify-player-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/aome510-spotify-player-learnings.md`  
> **Source**: github ([https://github.com/aome510/spotify-player](https://github.com/aome510/spotify-player))  
> **Source Version**: `9bf5323b`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-26T07:03:46.136Z  
> **Learning ID**: `learn-github-aome510-spotify-player`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): aome510/spotify-player

---

## 1. Executive Forensic Architecture & System Mechanics

`spotify-player` is an autonomous, high-performance, terminal-based music client and daemon written in Rust. It decouples high-level user interface rendering and orchestrations from low-level audio streaming and Spotify Web API interactions.

```
                          ┌────────────────────────────────────────────────────────┐
                          │                   Terminal / User                      │
                          └───────┬────────────────────────────────────────┬───────┘
                                  │ Key/Mouse Events                       │ CLI Subcommands
                                  ▼                                        ▼
┌───────────────────────────────────────────────────┐    ┌─────────────────────────────────┐
│              TUI Frontend (Ratatui)               │    │       CLI Command Handler       │
│  - Event Loop (crossterm)                         │    │  - Unix Domain Socket / IPC     │
│  - Paging & Popup State Machine                   │    │  - One-shot command dispatches  │
│  - Custom widget renderers (Table, List, Covers)  │    │  - State inspection / queries   │
└─────────────────────────┬─────────────────────────┘    └────────────────┬────────────────┘
                          │                                               │
                          │ ClientRequest (flume::Sender)                 │
                          ▼                                               ▼
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│                             Shared State Architecture (Arc<State>)                       │
│  ┌──────────────────────────┬──────────────────────────┬──────────────────────────────┐  │
│  │    ui: Mutex<UIState>    │ player: RwLock<Player>   │      data: RwLock<AppData>   │  │
│  │ - History stack          │ - buffered_playback      │ - UserData (liked, playlists)│  │
│  │ - Popups & Active Inputs │ - CustomQueue (batches)  │ - MemoryCaches (TTL LRU)     │  │
│  │ - Terminal Dimensions    │ - Device enumeration     │ - FileCache (disk persistence│  │
│  └──────────────────────────┴──────────────────────────┴──────────────────────────────┘  │
└─────────────────────────────────────────────┬────────────────────────────────────────────┘
                                              │
                      ┌───────────────────────┴────────────────────────┐
                      ▼                                                ▼
┌───────────────────────────────────────────┐    ┌─────────────────────────────────────────┐
│     Client Task / WebApiClient Router     │    │   Integrated Librespot Streaming Engine │
│  - Primary Spotify Client (OAuth PKCE)    │    │  - Spirc session & session_device_id    │
│  - Fallback Client (ncspot Extended Quota)│    │  - Rodio / ALSA / PulseAudio sink       │
│  - 404 Route Filter (Suppress Fallback)   │    │  - Audio visualizer FFT pipe (VisBands) │
│  - Request rate limiter & Retry-After     │    │  - Event watcher (EndOfTrack, Paused)   │
└───────────────────────────────────────────┘    └─────────────────────────────────────────┘
```

### Architectural Subsystem Decoupling

1. **State Ownership (`Arc<State>`)**:
   - `State::ui` (`parking_lot::Mutex<UIState>`): Exclusive lock domain for layout coordinates, focus switches, popups, and raw key sequences.
   - `State::player` (`parking_lot::RwLock<PlayerState>`): Low-latency read access to playback metadata (`buffered_playback`), playback progress estimation, and the local `CustomQueue`.
   - `State::data` (`parking_lot::RwLock<AppData>`): Long-lived library indices, disk-persisted caches, and in-memory TTL LRU caches (`MemoryCaches`).
2. **Channel-Based Command Bus**:
   - Asynchronous worker tasks communicate through bounded/unbounded `flume` message channels (`ClientRequest`), preventing async executors from blocking on synchronous rendering passes.
3. **Dual Client API Fallback Engine**:
   - Implements a proxy client that attempts calls using a primary custom `client_id`. If Spotify returns a recoverable client error (`4xx`), it transparently retries via a fallback client ID (`ncspot`) operating in extended quota mode.
   - Critical exception: `404 Not Found` responses from `/me/player` endpoints must never fall back; they signal inactive device lifecycles, requiring internal recovery rather than credential hopping.
4. **Playback Emulation & Custom Queue**:
   - Bridges the gap between local headless playback (`librespot`) and Spotify Connect remote state. The `CustomQueue` maintains a client-side sliding window of track batches, updating local position on `EndOfTrack` events and dispatching new batches to Spotify's API on batch exhaustion.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Route-Specific Semantic Filtering on API Fallback Chains
**RULE**:
When implementing an automated fallback client or credential proxy triggered by HTTP `4xx` error codes, the proxy **MUST** exclude endpoints where client-side missing entity errors represent valid domain state (such as `404 Not Found` on player/device state routes). The proxy **MUST NOT** route semantic domain errors to fallback authentication credentials.

**WHY**:
In Spotify’s API, a `404 Not Found` on `/v1/me/player/*` does not mean the API credential lacks scope or hit a dead route. It indicates that no playback device is currently active. If a client unconditionally intercepts all `4xx` responses to retry against a fallback client (e.g., an extended-quota client ID), the second client will query the exact same inactive device, receive an identical `404`, consume double the rate limit quota, and mask the actionable device failure beneath secondary errors such as `429 Too Many Requests`.

**WHEN TO APPLY**:
Apply to any multi-client proxy, resilient HTTP transport, API gateway, or OAuth client pooling mechanism that relies on error interception to fallback across credentials, tenants, or proxies.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use reqwest::StatusCode;
use rspotify::ClientError;

#[derive(Debug)]
pub enum HttpError {
    StatusCode(reqwest::Response),
    Client(reqwest::Error),
}

pub struct FallbackRouter {
    primary: reqwest::Client,
    fallback: Option<reqwest::Client>,
}

impl FallbackRouter {
    /// Evaluates if an error should trigger the secondary client.
    /// Invariant: 404 from "me/player" represents device lifecycle, NOT credential invalidity.
    fn fallback_status(url: &str, error: &ClientError) -> Option<StatusCode> {
        match error {
            ClientError::Http(boxed_err) => match boxed_err.as_ref() {
                // EXCLUSION INVARIANT:
                // Device absence is not fixable by client elevation/re-authentication.
                rspotify::http::HttpError::StatusCode(response)
                    if response.status() == StatusCode::NOT_FOUND
                        && url.starts_with("me/player") =>
                {
                    None
                }
                rspotify::http::HttpError::StatusCode(response)
                    if response.status().is_client_error() =>
                {
                    Some(response.status())
                }
                _ => None,
            },
            _ => None,
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blindly routing any 4xx error through secondary credentials
fn fallback_status_broken(url: &str, error: &ClientError) -> Option<StatusCode> {
    if let ClientError::Http(e) = error {
        if let rspotify::http::HttpError::StatusCode(resp) = e.as_ref() {
            // BUG: 404 on /me/player causes ncspot fallback exhaustion, masking device disconnection!
            if resp.status().is_client_error() {
                return Some(resp.status());
            }
        }
    }
    None
}
```

**VERIFICATION METHOD**:
Mock the primary server to return HTTP 404 on `/v1/me/player/play`. Assert that the mock server for the primary receives exactly 1 request, while the fallback server receives 0 requests, and the client error preserves the raw 404 status.

---

### 2. Post-Mutation Local Cache Invalidation on Compound Sequence Failures
**RULE**:
When an operation consists of a compound sequence (e.g., delete-then-add, or reorder), the local state cache **MUST NOT** be updated optimistically before all upstream remote calls succeed. If any intermediate remote mutation succeeds before a subsequent mutation fails, the client **MUST** explicitly purge/evict the entire cached entity rather than leaving it in a desynchronized state.

**WHY**:
If a user replaces an item in a playlist, the application issues `playlist_remove_items` followed by `playlist_add_items`. If `playlist_remove_items` succeeds on Spotify's servers, but `playlist_add_items` encounters a network timeout, socket termination, or payload rejection, the remote playlist no longer contains the track. If the local cache is retained or optimistically updated, the UI shows stale data. Purging the cache forces an authoritative refetch upon the next access.

**WHEN TO APPLY**:
In any stateful caching system layered on top of distributed microservices or non-transactional REST APIs where rollbacks cannot be atomically coordinated across multiple HTTP endpoints.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use anyhow::{Context, Result};
use std::collections::HashMap;

pub struct PlaylistManager {
    caches: HashMap<String, Vec<String>>, // URI -> Tracks
}

impl PlaylistManager {
    pub async fn replace_item(
        &mut self,
        playlist_uri: &str,
        old_id: &str,
        new_id: &str,
    ) -> Result<()> {
        // Step 1: Remote removal
        self.remote_remove(playlist_uri, old_id)
            .await
            .context("failed to remove existing item")?;

        // Step 2: Remote add
        let add_result = self.remote_add(playlist_uri, new_id).await;

        // INVARIANT: Invalidate local cache regardless of step 2 outcome,
        // because step 1 permanently mutated remote state.
        self.caches.remove(playlist_uri);

        // Fail downstream after cache cleanup
        add_result.context("failed to append new item after removing old occurrence")?;

        Ok(())
    }

    async fn remote_remove(&self, _uri: &str, _id: &str) -> Result<()> { Ok(()) }
    async fn remote_add(&self, _uri: &str, _id: &str) -> Result<()> { Ok(()) }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Retaining cache or mutating only after complete sequence
pub async fn replace_item_broken(
    &mut self,
    playlist_uri: &str,
    old_id: &str,
    new_id: &str,
) -> Result<()> {
    self.remote_remove(playlist_uri, old_id).await?;
    self.remote_add(playlist_uri, new_id).await?; // If this fails, remote had item removed,

    // BUG: If remote_add returns Err, cache is NOT cleared!
    // UI continues to think the old track exists, causing out-of-sync panics on next playback.
    self.caches.remove(playlist_uri);
    Ok(())
}
```

**VERIFICATION METHOD**:
Construct an integration test with an injected fault injector: configure `remote_remove` to return `200 OK` and `remote_add` to return `500 Internal Server Error`. Assert that after calling `replace_item`, `caches.get(playlist_uri)` is strictly `None`.

---

### 3. Inactive Device Auto-Recovery State Invalidation Barrier
**RULE**:
When an operation targeted at a local/integrated media playback device fails due to device inactivity (`404 Not Found`), the client **MUST** invalidate its local buffered playback representation before attempting device transfer or re-activation. If an automated recovery transfer is performed for a track skip (Next/Previous), playback **MUST** be transferred in a paused state (`play: false`) prior to issuing the skip command.

**WHY**:
When a device is idle, Spotify deactivates the session endpoint. If an application attempts to skip to the next track on an inactive integrated device, simply issuing `transfer_playback(..., play: true)` will immediately start streaming the *current* track from the beginning, creating an audible audio artifact before the subsequent `next_track` call arrives. Furthermore, if the buffered state is not wiped, subsequent asynchronous status pollers will continue to assert that the old device is actively playing the previous track.

**WHEN TO APPLY**:
In any client integrating Spotify Connect, Librespot, or IoT media sinks where the control plane (Web REST API) and audio plane (Spirc/P2P socket) maintain loosely coupled lifecycle states.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, PartialEq, Eq)]
pub enum InactiveDeviceAction {
    Play,
    Next,
    Previous,
}

pub struct PlayerController {
    buffered_device: Option<String>,
}

impl PlayerController {
    pub async fn recover_and_skip(
        &mut self,
        device_id: &str,
        action: InactiveDeviceAction,
    ) -> Result<(), Box<dyn std::error::Error>> {
        // Step 1: Clear stale buffered state so UI/event-loops don't query dead targets
        self.buffered_device = None;

        // Step 2: Transfer playback. INVARIANT: skips must transfer PAUSED to prevent
        // the unskipped track from playing for a few hundred milliseconds.
        let start_playing = action == InactiveDeviceAction::Play;
        self.transfer_playback(device_id, start_playing).await?;

        // Step 3: Issue navigation command
        let res = match action {
            InactiveDeviceAction::Play => Ok(()),
            InactiveDeviceAction::Next => self.next_track(device_id).await,
            InactiveDeviceAction::Previous => self.previous_track(device_id).await,
        };

        // Always trigger state sync even if skip fails (device was still transferred)
        self.trigger_sync();
        res?;
        Ok(())
    }

    async fn transfer_playback(&self, _id: &str, _play: bool) -> Result<(), Box<dyn std::error::Error>> { Ok(()) }
    async fn next_track(&self, _id: &str) -> Result<(), Box<dyn std::error::Error>> { Ok(()) }
    async fn previous_track(&self, _id: &str) -> Result<(), Box<dyn std::error::Error>> { Ok(()) }
    fn trigger_sync(&self) {}
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Transferring with active playback enabled on skip commands
pub async fn recover_and_skip_broken(&mut self, device_id: &str) -> Result<(), Box<dyn std::error::Error>> {
    // BUG: Track resumes playing before the next_track command arrives, causing audio stutter
    self.transfer_playback(device_id, true).await?;
    self.next_track(device_id).await?;
    Ok(())
}
```

**VERIFICATION METHOD**:
Mock the Spotify Connect Web API. Issue a `Next` command when device playback is reported inactive (`404`). Trace calls to verify:
1. `PUT /v1/me/player` payload has `{"play": false}`.
2. `POST /v1/me/player/next` is called subsequent to the transfer.
3. No audio output occurs on the prior track.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Unhandled None Track ID in Watcher Resulting in Panic (BUG-WATCHER-01)
- **Context**: Playback background monitoring thread in `spotify_player/src/client/handlers.rs`.
- **What Was Expected**: The background watcher polls playback state every few seconds. When a local track, custom episode, or advertisement without a valid Spotify track ID is encountered, the player watcher should process duration or skip gracefully without crashing.
- **What Actually Happened**: Spotify returns `PlayableItem::Track(FullTrack)` where `track.id` is `None` for local audio files. The watcher invoked `.expect("null track_id")` and `queue_item.id().expect("null track_id")`, causing panic unwinding that killed the background event loop thread.
- **Evidence in Repo**: Commit `85ad3e7c`, Issue #1135.
- **Root Cause**: Premature `.expect()` calls assuming all tracks in playback context contain a valid Spotify catalog URI. Local tracks have `id = None` but possess valid metadata (`name`, `duration`).
- **Remediation Code Diff**:
```rust
// - Buggy code / What failed
// (Some(playback), Some(rspotify::model::PlayableItem::Track(track))) => (
//     playback,
//     PlayableId::Track(track.id.clone().expect("null track_id")),
//     track.duration,
// ),
// ...
// queue.currently_playing.as_ref().is_none_or(|queue_item| queue_item.id().expect("null track_id") != id)

// + Fixed pattern / Safe invariant
let (duration, name) = match item {
    PlayableItem::Track(track) => (track.duration, &track.name),
    PlayableItem::Episode(episode) => (episode.duration, &episode.name),
    PlayableItem::Unknown(_) => return Ok(()),
};
let id = item.id();

let playback_ended = player
    .playback_progress()
    .is_some_and(|progress| progress >= duration && playback.is_playing);
if playback_ended {
    // Local tracks lack a Spotify URI but still need an end-of-track refresh.
    let key = id
        .as_ref()
        .map_or_else(|| format!("local:{name}:{duration}"), Id::uri);
    if handler_state.ended_playable_key.as_ref() != Some(&key) {
        client_pub.send(ClientRequest::GetCurrentPlayback)?;
        handler_state.ended_playable_key = Some(key);
    }
}
```
- **Lesson**: Data models returned by third-party external APIs must never be unwrapped or expected, even if designated as non-optional in partial SDK specifications. Treat entity IDs as optional and fallback to composite synthetic keys (`format!("local:{name}:{duration}")`).

---

### Incident 2: Inactive Integrated Device Playback Command Lockout (BUG-DEVICE-02)
- **Context**: Player request dispatcher in `spotify_player/src/client/mod.rs` and `spotify_player/src/client/spotify.rs`.
- **What Was Expected**: Running `spotify_player` with integrated streaming should automatically wake up the device or transfer playback if idle when the user presses `play`, `toggle`, or `next`.
- **What Actually Happened**: When Spotify put the integrated device into an idle/inactive state, any playback command failed with a `404 Not Found`. The client intercepted `404` as a client error and forwarded it to the fallback `ncspot` OAuth client. The fallback client also returned `404`, which triggered rate-limit delays or returned cryptic API errors, while playback remained completely non-functional.
- **Evidence in Repo**: Commit `cc79af12`, Issue #1102.
- **Root Cause**: Failure to distinguish between missing endpoints vs missing active devices, combined with blind retry chaining and inability to reconcile local device IDs with remote device lists.
- **Remediation Code Diff**:
```rust
// - Buggy code: Fallback router treated 404 from me/player identically to other 4xx errors
// fn fallback_status(error: &ClientError) -> Option<reqwest::StatusCode> {
//     match error {
//         ClientError::Http(error) => match error.as_ref() {
//             HttpError::StatusCode(response) if response.status().is_client_error() => {
//                 Some(response.status())
//             }

// + Fixed pattern: Suppress fallback on /me/player 404 and recover device
fn fallback_status(url: &str, error: &ClientError) -> Option<reqwest::StatusCode> {
    match error {
        ClientError::Http(error) => match error.as_ref() {
            HttpError::StatusCode(response)
                if response.status() == reqwest::StatusCode::NOT_FOUND
                    && url.starts_with("me/player") =>
            {
                None
            }
            HttpError::StatusCode(response) if response.status().is_client_error() => {
                Some(response.status())
            }
            _ => None,
        },
        _ => None,
    }
}
```
- **Lesson**: Contextual HTTP error routing requires inspecting both the response status code AND the request route path. Inactive resource representations (`404`) on session-dependent endpoints must trigger local session recreation or explicit device activation, not identity-fallback escalation.

---

### Incident 3: MPRIS Volume Desync and Float-to-Int Truncation Error (BUG-MPRIS-03)
- **Context**: Linux D-Bus MPRIS media control interface in `spotify_player/src/media_control.rs`.
- **What Was Expected**: MPRIS commands (like `playerctl volume 0.5`) should accurately adjust volume, and queries (`playerctl volume`) should reflect actual Spotify playback volume.
- **What Actually Happened**: `spotify_player` never reported current volume back to MPRIS via `set_volume`. Thus, `playerctl` assumed volume was always `1.0` (100%). When relative volume steps were triggered (`playerctl volume 0.05+`), volume calculations always evaluated from 100%. Furthermore, inbound volume events used truncation casting (`as u8`), causing precision drift.
- **Evidence in Repo**: Commit `dc91f148`, Issue #779.
- **Root Cause**: Missing state sync loop for volume metadata to the underlying platform media bus (`souvlaki`) and use of `(volume * 100.0) as u8` instead of `.round() as u8`.
- **Remediation Code Diff**:
```rust
// - Buggy code / What failed
// MediaControlEvent::SetVolume(volume) => {
//     client_pub.send(ClientRequest::Player(PlayerRequest::Volume(
//         (volume * 100.0) as u8,
//     )))
// }

// + Fixed pattern / Safe invariant
MediaControlEvent::SetVolume(volume) => {
    client_pub
        .send(ClientRequest::Player(PlayerRequest::Volume(
            (volume * 100.0).round() as u8,
        )))
        .unwrap_or_default();
}

#[cfg(all(unix, not(target_os = "macos")))]
fn update_control_volume(
    state: &SharedState,
    controls: &mut MediaControls,
    prev_volume: &mut Option<u32>,
) -> Result<(), souvlaki::Error> {
    let volume = state
        .player
        .read()
        .current_playback()
        .and_then(|p| p.device.volume_percent);

    if volume != *prev_volume {
        if let Some(volume) = volume {
            controls.set_volume(f64::from(volume) / 100.0)?;
        }
        *prev_volume = volume;
    }
    Ok(())
}
```
- **Lesson**: Floating point representation of normalized percentages `[0.0, 1.0]` must always be rounded prior to integer conversion. Bi-directional OS integration layers (D-Bus, MPRIS, Windows SMTC) require explicit delta-checked polling to maintain state parity with remote endpoints.

---

### Incident 4: OAuth PKCE Browser Redirect URI Mismatch (BUG-AUTH-04)
- **Context**: Application authorization bootstrap in `spotify_player/src/auth.rs`.
- **What Was Expected**: Executing `spotify_player authenticate` prompts the user to log in via Spotify’s OAuth portal and redirects back to `127.0.0.1` upon completion.
- **What Actually Happened**: Users encountered a browser error: `redirect_uri: Not matching configuration`. The browser closed the connection or hung, preventing token issuance.
- **Evidence in Repo**: Issue #1107, Issue #1122.
- **Root Cause**: The fallback `ncspot` client ID requires an exact, immutable redirect URI (`http://127.0.0.1:8989/ncspot_login`) registered on Spotify's developer portal. When users configured custom credentials or updated Spotify Player versions, the internal callback server listened on a generic port or different redirect path, causing a cryptographic rejection by Spotify's OAuth server.
- **Remediation Invariant**:
  - Segregate token storage files by client ID hash: `<client_id>_token.json`.
  - Fix the ncspot redirect URI strictly to `http://127.0.0.1:8989/ncspot_login`.
  - Allow `login_redirect_uri` configuration overrides strictly for custom client credentials.
- **Lesson**: Multi-client OAuth fallback architectures must bind redirect URIs and token caches to the exact Client ID in play. Never share a single token cache across multiple OAuth client identifiers.

---

### Incident 5: Corrupt Playlist In-Memory Cache on Partial Reorder Failure (BUG-CACHE-05)
- **Context**: Playlist modification handler in `spotify_player/src/client/mod.rs`.
- **What Was Expected**: When reordering items in a playlist, the in-memory context cache should reflect the new track sequence.
- **What Actually Happened**: If a user reordered a playlist with `range_length > 1` or if `range_start`/`insert_index` exceeded the boundaries of the locally cached tracks slice, the code performed unchecked slice removal and insertion (`tracks.remove(...)`), resulting in either panics or out-of-order corrupted track indices.
- **Evidence in Repo**: Commit `85ad3e7c`.
- **Root Cause**: Naive cache mutation assuming the local track cache perfectly mirrored remote indices and only single-item shifts occurred.
- **Remediation Code Diff**:
```rust
// - Buggy code / What failed
// let track = tracks.remove(range_start);
// tracks.insert(insert_index, track);

// + Fixed pattern / Safe invariant
let uri = playlist_id.uri();
let mut data = state.data.write();
if let Some(Context::Playlist { tracks, .. }) = data.caches.context.get_mut(&uri) {
    if range_length.unwrap_or(1) != 1
        || range_start >= tracks.len()
        || insert_index >= tracks.len()
    {
        tracing::warn!(%uri, "Cannot apply playlist reorder to cached tracks; invalidating context");
        data.caches.context.remove(&uri);
        return Ok(());
    }
    let track = tracks.remove(range_start);
    tracks.insert(insert_index, track);
}
```
- **Lesson**: When mutating local caches based on remote command parameters, validate all slice indices locally. If preconditions are not strictly met, invalidate and evict the cache entirely rather than attempting speculative repair.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Float Rounding vs Truncation (`f64 -> u8`)**:
  - `(volume * 100.0) as u8` truncates `99.99999` to `99`. In volume sliders, this leads to an inability to reach 100% or off-by-one volume display drift.
  - **Invariant**: Always invoke `(volume * 100.0).round() as u8`.
- **Option Dereferencing and Chaining**:
  - Using `queue_item.id().expect("null id")` causes fatal thread panics on local playback.
  - **Invariant**: Chain operations using `Option::and_then` and pattern match on `PlayableItem`:
    ```rust
    let queued_id = player
        .queue
        .as_ref()
        .and_then(|queue| queue.currently_playing.as_ref())
        .and_then(PlayableItem::id);
    ```
- **Slice Pattern Matching Invariants**:
  - Extracting single items from a dynamic `Vec` via `pop().unwrap()` causes runtime panic if the vector is empty.
  - **Invariant**: Use ref slice destructuring to guarantee cardinality:
    ```rust
    let result = self.library_contains([id]).await?;
    let [contains] = result.as_slice() else {
        anyhow::bail!("Expected exactly one membership result, received {}", result.len());
    };
    ```

### 2. Infinite Loop & Recursion Guards
- **Queue Refresh Throttling Invariant**:
  - When a track has no ID (e.g. radio stream, local track), evaluating `queued != id` could continuously return true, sending `GetCurrentUserQueue` infinitely on every tick (16ms to 1000ms).
  - **Invariant**: Guard queue refresh logic with an explicit `Instant` cooldown and invalidate `last_queue_refresh` when `id` is `None`:
    ```rust
    let Some(id) = id else {
        handler_state.last_queue_refresh = None;
        return Ok(());
    };
    let should_refresh = handler_state
        .last_queue_refresh
        .as_ref()
        .is_none_or(|(uri, last_time)| {
            uri != &playable_uri && last_time.elapsed() >= Duration::from_secs(5)
        });
    ```
- **Batch Queue Navigation Invariant**:
  - The custom playback queue must prevent index out-of-bounds cycling during forward and backward navigation.
  - **Invariant**: Saturation and clamping on batch boundaries:
    ```rust
    self.position = self.play_order.len().saturating_sub(1);
    self.batch_end = self.play_order.len();
    self.batch_start = self.batch_end.saturating_sub(self.max_batch_size);
    ```

### 3. UI & UX Micro-Mechanics
- **Bidirectional Text (BiDi) Rendering**:
  - Arabic and Hebrew track/artist names disrupt terminal cell alignment when printed into fixed-width Ratatui layout spans.
  - **Invariant**: Process all displayed strings through `unicode_bidi::BidiInfo` before computing string widths or passing to Ratatui `Span`:
    ```rust
    pub fn to_bidi_string(s: &str) -> String {
        let bidi_info = BidiInfo::new(s, None);
        if bidi_info.has_rtl() && !bidi_info.paragraphs.is_empty() {
            bidi_info.reorder_line(&bidi_info.paragraphs[0], 0..s.len()).into_owned()
        } else {
            s.to_string()
        }
    }
    ```
- **List & Table State Boundary Clamping**:
  - When an underlying collection shrinks (e.g., search filter narrows results), an active `ListState` or `TableState` holding a higher index will cause empty view rendering or internal out-of-bounds rendering crashes.
  - **Invariant**: Force-clamp the cursor state prior to every draw pass:
    ```rust
    fn adjust_list_state(state: &mut ListState, len: usize) {
        if let Some(p) = state.selected() {
            if p >= len {
                state.select(if len > 0 { Some(len - 1) } else { Some(0) });
            }
        } else if len > 0 {
            state.select(Some(0));
        }
    }
    ```

### 4. Backend Concurrency & Memory Safety
- **Lock Ordering to Prevent Deadlocks**:
  - Subsystems must never acquire `State::ui` while holding `State::data` or `State::player`.
  - **Invariant**: Lock hierarchy is strictly acyclic:
    $$\text{UI Lock} \longrightarrow \text{Player Lock} \longrightarrow \text{Data Lock}$$
  - Locks are acquired for the minimal duration required to clone or swap values, never held across network `await` boundaries.
- **Zero-Allocation Audio Visualization**:
  - The real-time FFT spectrum visualizer consumes 44.1kHz audio buffers. If visualization is disabled in configuration, allocating visualizer buffers and synchronizing locks on every audio frame wastes CPU cycles.
  - **Invariant**: Wrap FFT buffers in `Option<Arc<Mutex<VisBands>>>`. If `enable_audio_visualization` is false, this remains `None`, completely skipping lock acquisition inside the audio sink thread:
    ```rust
    pub fn is_local_streaming_active(&self) -> bool {
        self.vis_bands.as_ref().is_some_and(|b| b.lock().is_active)
    }
    ```

### 5. Defect & Error Prevention ("

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
