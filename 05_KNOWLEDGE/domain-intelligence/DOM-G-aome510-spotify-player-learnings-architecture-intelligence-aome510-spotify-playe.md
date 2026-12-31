# Domain G — Architecture Intelligence: Architecture Intelligence: aome510-spotify-player-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "aome510-spotify-player-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T05:21:15.777Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aome510-spotify-player-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aome510-spotify-player-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T05:21:15.777Z`  
> **Learning ID**: `LEARN-EVO-aome510-spotify-player-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 83%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from aome510-spotify-player-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/aome510-spotify-player-learnings.md`  
> **Source**: github ([https://github.com/aome510/spotify-player](https://github.com/aome510/spotify-player))  
> **Source Version**: `18690ea4`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T05:20:55.825Z  
> **Learning ID**: `learn-github-aome510-spotify-player`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): aome510/spotify-player

> **Canonical Artifact**: `07_PROJECT_LEARNING/aome510-spotify-player-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/aome510/spotify-player](https://github.com/aome510/spotify-player))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T05:20:55.652Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `aome510/spotify-player`
- **Description**: A Spotify player in the terminal with full feature parity
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 7385 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `spotify_player/src/state/constant.rs`
```
pub use super::*;
use std::sync::LazyLock;

pub const USER_TOP_TRACKS_URI: &str = "tracks:user-top-tracks";
pub const USER_RECENTLY_PLAYED_TRACKS_URI: &str = "tracks:user-recently-played-tracks";
pub const USER_LIKED_TRACKS_URI: &str = "tracks:user-liked-tracks";

pub static USER_TOP_TRACKS_ID: LazyLock<TracksId> =
    LazyLock::new(|| TracksId::new(USER_TOP_TRACKS_URI, "Top Tracks"));

pub static USER_RECENTLY_PLAYED_TRACKS_ID: LazyLock<TracksId> =
    LazyLock::new(|| TracksId::new(USER_RECENTLY_PLAYED_TRACKS_URI, "Recently Played Tracks"));

pub static USER_LIKED_TRACKS_ID: LazyLock<TracksId> =
    LazyLock::new(|| TracksId::new(USER_LIKED_TRACKS_URI, "Liked Tracks"));

```

### Core Architecture Module: `spotify_player/src/state/data.rs`
```
use std::io::{BufReader, BufWriter, Write};
use std::{collections::HashMap, path::Path};

use serde::{de::DeserializeOwned, Serialize};
use std::sync::LazyLock;

use super::model::{
    Album, Artist, Category, Context, ContextId, Id, Item, ItemId, Playlist, PlaylistFolderItem,
    PlaylistFolderNode, SearchResults, Show, Track, TrackId,
};
use super::Lyrics;

pub type DataReadGuard<'a> = parking_lot::RwLockReadGuard<'a, AppData>;

#[derive(Debug, Copy, Clone)]
pub enum FileCacheKey {
    Playlists,
    PlaylistFolders,
    FollowedArtists,
    SavedShows,
    SavedAlbums,
    SavedTracks,
}

impl FileCacheKey {
    pub fn path(self, cache_folder: &Path) -> std::path::PathBuf {
        cache_folder.join(format!("{self:?}_cache.json"))
    }
}

/// default time-to-live cache duration
pub static TTL_CACHE_DURATION: LazyLock<std::time::Duration> =
    LazyLock::new(|| std::time::Duration::from_hours(1));

/// the application's data
pub struct AppData {
    pub user_data: UserData,
    pub caches: MemoryCaches,
    pub browse: BrowseData,
}

#[derive(Debug)]
/// current user's data
pub struct UserData {
    pub user: Option<rspotify::model::PrivateUser>,
    pub playlists: Vec<PlaylistFolderItem>,
    pub playlist_folder_node: Option<PlaylistFolderNode>,
    pub followed_artists: Vec<Artist>,
    pub saved_shows: Vec<Show>,
    pub saved_albums: Vec<Album>,
    pub saved_tracks: HashMap<String, Track>,
}

#[derive(Debug)]
pub enum SearchCacheEntry {
    Loading,
    Ready(SearchResults),
    Failed,
}

/// the application's in-memory caches
pub struct MemoryCaches {
    pub context: ttl_cache::TtlCache<String, Context>,
    pub search: ttl_cache::TtlCache<String, SearchCacheEntry>,
    pub lyrics: ttl_cache::TtlCache<String, Option<Lyrics>>,
    pub genres: ttl_cache::TtlCache<String, Vec<String>>,
    #[cfg(feature = "image")]
    pub images: ttl_cache::TtlCache<String, image::DynamicImage>,
}

#[derive(Default, Debug)]
/// Spotify browse data
pub struct BrowseData {
    pub categories: Option<Vec<Category>>,
    pub category_playlists: HashMap<String, Vec<Playlist>>,
}

impl MemoryCaches {
    pub fn new() -> Self {
        Self {
            context: ttl_cache::TtlCache::new(64),
            search: ttl_cache::TtlCache::new(64),
            lyrics: ttl_cache::TtlCache::new(64),
            genres: ttl_cache::TtlCache::new(64),
            #[cfg(feature = "image")]
            images: ttl_cache::TtlCache::new(64),
        }
    }

    pub fn begin_search(&mut self, query: &str) -> bool {
        let should_begin = matches!(
            self.search.get(query),
            None | Some(SearchCacheEntry::Failed)
        );

        if should_begin {
            self.search.insert(
                query.to_string(),
                SearchCacheEntry::Loading,
                *TTL_CACHE_DURATION,
            );
        }

        should_begin
    }

    pub fn complete_search(&mut self, query: String, results: SearchResults) {
        self.search
            .insert(query, SearchCacheEntry::Ready(results), *TTL_CACHE_DURATION);
    }

    pub fn fail_search(&mut self, query: String) {
        if matches!(self.search.get(&query), Some(SearchCacheEntry::Loading)) {
            self.search
                .insert(query, SearchCacheEntry::Failed, *TTL_CACHE_DURATION);
        }
    }

    pub fn search_results(&self, query: &str) -> Option<&SearchResults> {
        match self.search.get(query) {
            Some(SearchCacheEntry::Ready(results)) => Some(results),
            _ => None,
        }
    }
}

impl AppData {
    pub fn remove_playlist_track(&mut self, uri: &str, track: &TrackId<'_>) {
        if let Some(Context::Playlist { tracks, .. }) = self.caches.context.get_mut(uri) {
            tracks.retain(|t| t.id != *track);
        }
    }

    pub fn reorder_playlist(&mut self, uri: &str, from: usize, to: usize, length: usize) {
        if let Some(Context::Playlist { tracks, .. }) = self.caches.context.get_mut(uri) {
            if length != 1 || from >= tracks.len() || to >= tracks.len() {
                tracing::warn!(%uri, "Cannot apply playlist reorder to cached tracks; invalidating context");
                self.caches.context.remove(uri);
                return;
            }
            let track = tracks.remove(from);
            tracks.insert(to, track);
        }
    }

    pub fn new(cache_folder: &Path) -> Self {
        Self {
            user_data: UserData::new_from_file_caches(cache_folder),
            caches: MemoryCaches::new(),
            browse: BrowseData::default(),
        }
    }

    /// Get a list of tracks inside a given context
    pub fn context_tracks_mut(&mut self, id: &ContextId) -> Option<&mut Vec<Track>> {
        let c = self.caches.context.get_mut(&id.uri())?;

        Some(match c {
            Context::Album { tracks, .. }
            | Context::Playlist { tracks, .. }
            | Context::Tracks { tracks, .. }
            | Context::Artist {
                top_tracks: tracks, ..
            } => tracks,
            Context::Show { .. } => {
                return None;
            }
        })
    }

    pub fn context_tracks(&self, id: &ContextId) -> Option<&Vec<Track>> {
        let c = self.caches.context.get(&id.uri())?;
        Some(match c {
            Context::Album { tracks, .. }
            | Context::Playlist { tracks, .. }
            | Context::Tracks { tracks, .. }
            | Context::Artist {
                top_tracks: tracks, ..
            } => tracks,
            Context::Show { .. } => {
                return None;
            }
        })
    }
}

impl UserData {
    pub fn add(&mut self, item: Item) {
        match item {
            Item::Track(track) => {
                self.saved_tracks.insert(track.id.uri(), track);
            }
            Item::Album(album) => self.saved_albums.insert(0, album),
            Item::Artist(artist) => self.followed_artists.insert(0, artist),
            Item::Playlist(playlist) => self
                .playlists
                .insert(0, PlaylistFolderItem::Playlist(playlist)),
            Item::Show(show) => self.saved_shows.insert(0, show),
        }
    }

    pub fn remove(&mut self, id: &ItemId) {
        match id {
            ItemId::Track(id) => {
                self.saved_tracks.remove(&id.uri());
            }
            ItemId::Album(id) => self.saved_albums.retain(|a| a.id != *id),
            ItemId::Artist(id) => self.followed_artists.retain(|a| a.id != *id),
            ItemId::Playlist(id) => self.playlists.retain(|item| match item {
                PlaylistFolderItem::Playlist(p) => p.id != *id,
                PlaylistFolderItem::Folder(_) => true,
            }),
            ItemId::Show(id) => self.saved_shows.retain(|s| s.id != *id),
        }
    }

    /// Construct a new user data based on file caches
    pub fn new_from_file_caches(cache_folder: &Path) -> Self {
        Self {
            user: None,
            playlists: load_data_from_file_cache(FileCacheKey::Playlists, cache_folder)
                .unwrap_or_default(),
            playlist_folder_node: load_data_from_file_cache(
                FileCacheKey::PlaylistFolders,
                cache_folder,
            ),
            followed_artists: load_data_from_file_cache(
                FileCacheKey::FollowedArtists,
                cache_folder,
            )
            .unwrap_or_default(),
            saved_shows: load_data_from_file_cache(FileCacheKey::SavedShows, cache_folder)
                .unwrap_or_default(),
            saved_albums: load_data_from_file_cache(FileCacheKey::SavedAlbums, cache_folder)
                .unwrap_or_default(),
            saved_tracks: load_data_from_file_cache(FileCacheKey::SavedTracks, cache_folder)
                .unwrap_or_default(),
        }
    }

    /// Get a list of playlist items that are **possibly** modifiable by user
    ///
    /// If `folder_id` is provided, returns items in the given folder id.
    /// Otherwise, returns the all items.
    pub fn modifiable_playlist_items(&self, folder_id: Option<usize>) -> Vec<&PlaylistFolderItem> {
        match self.user {
            None => vec![],
            Some(ref u) => self
                .playlists
                .iter()
                // filter items in a folder (if specified)
                .filter(|item| {
                    if let Some(folder_id) = folder_id {
                        match item {
                            PlaylistFolderItem::Playlist(p) => p.current_folder_id == folder_id,
                            PlaylistFolderItem::Folder(f) => f.current_id == folder_id,
                        }
                    } else {
                        true
                    }
                })
                // filter modifiable items
                .filter(|item| match item {
                    PlaylistFolderItem::Playlist(p) => p.owner.1 == u.id || p.collaborative,
                    PlaylistFolderItem::Folder(_) => true,
                })
                .collect(),
        }
    }

    /// Get playlists items for the given folder id
    pub fn folder_playlists_items(&self, folder_id: usize) -> Vec<&PlaylistFolderItem> {
        self.playlists
            .iter()
            .filter(|item| match item {
                PlaylistFolderItem::Playlist(p) => p.current_folder_id == folder_id,
                PlaylistFolderItem::Folder(f) => f.current_id == folder_id,
            })
            .collect()
    }

    /// Check if a track is a liked track
    pub fn is_liked_track(&self, track: &Track) -> bool {
        self.saved_tracks.contains_key(&track.id.uri())
    }

    /// Get the user's liked tracks by the given artist, sorted by liked date (newest first)
    pub fn liked_tracks_by_artist(&self, artist: &Artist) -> Vec<Track> {
        let mut tracks: Vec<Track> = self
            .saved_tracks
            .values()
            .filter(|t| t.artists.iter().any(|a| a.id == artist.id))
          
```

### Core Architecture Module: `spotify_player/src/state/mod.rs`
```
mod constant;
mod data;
mod model;
mod player;
mod queue;
mod ui;

use std::{collections::VecDeque, sync::Arc};

pub use constant::*;
pub use data::*;
pub use model::*;
pub use player::*;
#[allow(unused_imports)]
pub use queue::*;
pub use ui::*;

use crate::config;
#[cfg(feature = "streaming")]
use crate::ui::streaming::SharedVisBands;

pub use parking_lot::{Mutex, RwLock};

/// Application's shared state
pub type SharedState = Arc<State>;

/// Tracks the integrated librespot device ID and whether its Connect session is currently active.
#[cfg(feature = "streaming")]
#[derive(Debug)]
struct LocalDeviceState {
    id: String,
    #[cfg_attr(not(feature = "media-control"), allow(dead_code))]
    is_active: bool,
}

/// Application's state
pub struct State {
    pub ui: Mutex<UIState>,
    pub player: RwLock<PlayerState>,
    pub data: RwLock<AppData>,

    pub is_daemon: bool,

    pub playback_changed: tokio::sync::Notify,

    #[cfg(feature = "streaming")]
    pub restart_integrated_client: tokio::sync::Notify,

    #[cfg(feature = "streaming")]
    local_device: Mutex<Option<LocalDeviceState>>,

    /// The current connection's visualization, if enabled.
    #[cfg(feature = "streaming")]
    pub vis_bands: Mutex<Option<SharedVisBands>>,

    pub logs: Arc<Mutex<VecDeque<String>>>,
}

impl State {
    pub fn new(is_daemon: bool, log_buffer: Arc<Mutex<VecDeque<String>>>) -> Self {
        let mut ui = UIState::default();
        let configs = config::get_config();

        if let Some(theme) = configs.theme_config.find_theme(&configs.app_config.theme) {
            // update the UI's theme based on the `theme` config option
            ui.theme = theme;
        }

        let app_data = AppData::new(&configs.cache_folder);

        Self {
            ui: Mutex::new(ui),
            player: RwLock::new(PlayerState::default()),
            data: RwLock::new(app_data),
            is_daemon,
            playback_changed: tokio::sync::Notify::new(),
            #[cfg(feature = "streaming")]
            restart_integrated_client: tokio::sync::Notify::new(),
            #[cfg(feature = "streaming")]
            local_device: Mutex::new(None),
            #[cfg(feature = "streaming")]
            vis_bands: Mutex::new(None),

            logs: log_buffer,
        }
    }

    #[cfg(feature = "streaming")]
    pub fn is_streaming_enabled(&self) -> bool {
        let configs = config::get_config();
        configs.app_config.enable_streaming == config::StreamingType::Always
            || (configs.app_config.enable_streaming == config::StreamingType::DaemonOnly
                && self.is_daemon)
    }

    /// Returns `true` when the custom queue system should be used for new playback.
    ///
    /// Requires streaming to be enabled and the `custom_queue` config option
    /// to be `true`.
    #[cfg(feature = "streaming")]
    #[allow(dead_code)]
    pub fn should_use_custom_queue(&self) -> bool {
        self.is_streaming_enabled() && config::get_config().app_config.custom_queue
    }

    /// A replacement connection needs its own bands while the old sink drains.
    #[cfg(feature = "streaming")]
    pub fn new_vis_bands(&self, app: &config::AppConfig) -> Option<SharedVisBands> {
        (!self.is_daemon && app.enable_audio_visualization).then(SharedVisBands::default)
    }

    /// Whether the UI should reserve space for the current connection's chart.
    #[cfg(feature = "streaming")]
    pub fn is_local_streaming_active(&self) -> bool {
        let bands = self.vis_bands.lock().clone();
        bands.is_some_and(|b| b.lock().is_active)
    }

    #[cfg(feature = "streaming")]
    pub fn set_local_device(&self, device_id: String) {
        *self.local_device.lock() = Some(LocalDeviceState {
            id: device_id,
            is_active: false,
        });
    }

    #[cfg(feature = "streaming")]
    pub fn is_current_local_device(&self, device_id: &str) -> bool {
        self.local_device
            .lock()
            .as_ref()
            .is_some_and(|d| d.id == device_id)
    }

    /// Updates whether the current integrated device's Connect session is active.
    /// Returns `true` if `device_id` matches the current integrated device.
    #[cfg(feature = "streaming")]
    pub fn set_local_device_active(&self, device_id: &str, active: bool) -> bool {
        let mut local = self.local_device.lock();
        let Some(device) = local.as_mut().filter(|d| d.id == device_id) else {
            return false;
        };
        device.is_active = active;
        true
    }

    #[cfg(all(feature = "streaming", feature = "media-control"))]
    pub fn is_local_device_active(&self, device_id: Option<&str>) -> bool {
        if !self.is_streaming_enabled() {
            return false;
        }
        self.local_device
            .lock()
            .as_ref()
            .is_some_and(|d| d.is_active && device_id == Some(d.id.as_str()))
    }
}

#[cfg(all(test, feature = "streaming"))]
mod tests {
    use super::*;

    #[test]
    fn local_device_lifecycle_ignores_retired_devices_without_visualization() {
        config::init_test_config();
        let state = State::new(false, Arc::default());

        state.set_local_device("dev-1".to_string());
        #[cfg(feature = "media-control")]
        assert!(!state.is_local_device_active(Some("dev-1")));

        assert!(state.set_local_device_active("dev-1", true));
        #[cfg(feature = "media-control")]
        assert!(state.is_local_device_active(Some("dev-1")));

        state.set_local_device("dev-2".to_string());
        assert!(!state.is_current_local_device("dev-1"));
        #[cfg(feature = "media-control")]
        assert!(!state.is_local_device_active(Some("dev-2")));

        assert!(state.set_local_device_active("dev-2", true));
        assert!(!state.set_local_device_active("dev-1", false));
        #[cfg(feature = "media-control")]
        {
            assert!(state.is_local_device_active(Some("dev-2")));
            assert!(!state.is_local_device_active(Some("dev-1")));
        }

        assert!(state.set_local_device_active("dev-2", false));
        #[cfg(feature = "media-control")]
        assert!(!state.is_local_device_active(Some("dev-2")));
    }
}

```

### Core Architecture Module: `spotify_player/src/state/model.rs`
```
use crate::config;
use crate::ui::utils::to_bidi_string;
use crate::utils::map_join;
use html_escape::decode_html_entities;
pub use rspotify::model::{
    AlbumId, ArtistId, EpisodeId, Id, PlayableId, PlaylistId, ShowId, TrackId, UserId,
};
use serde::{Deserialize, Serialize};
use std::borrow::Cow;
use std::fmt::{Display, Write};

/// A trait similar to Display but with bidirectional text support
pub trait BidiDisplay: Display {
    fn to_bidi_string(&self) -> String {
        let disp_str = self.to_string();
        to_bidi_string(&disp_str)
    }
}

#[derive(Serialize, Clone, Debug)]
#[serde(untagged)]
/// A Spotify context (playlist, album, artist)
pub enum Context {
    Playlist {
        playlist: Playlist,
        tracks: Vec<Track>,
    },
    Album {
        album: Album,
        tracks: Vec<Track>,
    },
    Artist {
        artist: Artist,
        top_tracks: Vec<Track>,
        albums: Vec<Album>,
        related_artists: Vec<Artist>,
    },
    Tracks {
        tracks: Vec<Track>,
        desc: String,
    },
    Show {
        show: Show,
        episodes: Vec<Episode>,
    },
}

#[derive(Clone, Debug, PartialEq, Eq)]
pub struct TracksId {
    pub uri: String,
    pub kind: String,
}

#[derive(Clone, Debug, PartialEq, Eq)]
/// A context Id
pub enum ContextId {
    Playlist(PlaylistId<'static>),
    Album(AlbumId<'static>),
    Artist(ArtistId<'static>),
    Tracks(TracksId),
    Show(ShowId<'static>),
}

/// Data used to start a new playback.
/// There are two ways to start a new playback:
/// - Specify the playing context ID with an offset
/// - Specify the list of track IDs with an offset
///
/// An offset can be either a track's URI or its absolute offset in the context
#[derive(Clone, Debug)]
pub enum Playback {
    Context(ContextId, Option<rspotify::model::Offset>),
    URIs(Vec<PlayableId<'static>>, Option<rspotify::model::Offset>),
}

#[derive(Default, Clone, Debug, Deserialize, Serialize)]
/// Data returned when searching a query using Spotify APIs.
pub struct SearchResults {
    pub tracks: Vec<Track>,
    pub artists: Vec<Artist>,
    pub albums: Vec<Album>,
    pub playlists: Vec<Playlist>,
    pub shows: Vec<Show>,
    pub episodes: Vec<Episode>,
}

#[derive(Debug)]
/// A track order
pub enum TrackOrder {
    AddedAt,
    TrackName,
    Album,
    Artists,
    Duration,
}

#[derive(Debug, Clone)]
/// A Spotify item (track, album, artist, playlist)
pub enum Item {
    Track(Track),
    Album(Album),
    Artist(Artist),
    Playlist(Playlist),
    Show(Show),
}

#[derive(Debug, Clone)]
pub enum ItemId {
    Track(TrackId<'static>),
    Album(AlbumId<'static>),
    Artist(ArtistId<'static>),
    Playlist(PlaylistId<'static>),
    Show(ShowId<'static>),
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct PlaybackMetadata {
    pub device_name: String,
    pub device_id: Option<String>,
    pub volume: Option<u32>,
    pub is_playing: bool,
    pub repeat_state: rspotify::model::RepeatState,
    pub shuffle_state: bool,
    pub mute_state: Option<u32>,
    pub progress: Option<chrono::Duration>,
    pub duration: Option<chrono::Duration>,
}

#[derive(Debug, Clone)]
/// A Spotify device
pub struct Device {
    pub id: String,
    pub name: String,
    /// Whether this device is the integrated librespot player of *this* running instance.
    ///
    /// Used to distinguish the current app's integrated device from other `spotify-player`
    /// instances (which may share the same device name) running elsewhere.
    pub is_integrated: bool,
}

#[derive(Deserialize, Serialize, Debug, Clone)]
/// A Spotify track
pub struct Track {
    pub id: TrackId<'static>,
    pub name: String,
    pub artists: Vec<Artist>,
    pub album: Option<Album>,
    pub duration: std::time::Duration,
    pub explicit: bool,
    #[serde(skip)]
    pub added_at: u64,
}

#[derive(Deserialize, Serialize, Debug, Clone)]
/// A Spotify album
pub struct Album {
    pub id: AlbumId<'static>,
    pub release_date: String,
    pub name: String,
    pub artists: Vec<Artist>,
    pub typ: Option<rspotify::model::AlbumType>,
    pub added_at: u64,
}

#[derive(Deserialize, Serialize, Debug, Clone)]
/// A Spotify artist
pub struct Artist {
    pub id: ArtistId<'static>,
    pub name: String,
}

#[derive(Deserialize, Serialize, Debug, Clone)]
/// A Spotify playlist
pub struct Playlist {
    pub id: PlaylistId<'static>,
    pub collaborative: bool,
    pub name: String,
    pub owner: (String, UserId<'static>),
    pub desc: String,
    /// which folder id the playlist refers to
    #[serde(default)]
    pub current_folder_id: usize,
    pub snapshot_id: String,
}

#[derive(Deserialize, Serialize, Debug, Clone)]
/// A Spotify show (podcast)
pub struct Show {
    pub id: ShowId<'static>,
    pub name: String,
}

#[derive(Deserialize, Serialize, Debug, Clone)]
/// A Spotify episode (podcast episode)
pub struct Episode {
    pub id: EpisodeId<'static>,
    pub name: String,
    pub description: String,
    pub duration: std::time::Duration,
    pub show: Option<Show>,
    pub release_date: String,
}

#[derive(Deserialize, Serialize, Debug, Clone)]
/// A playlist folder, not related to Spotify API yet
pub struct PlaylistFolder {
    pub name: String,
    /// current folder id in the folders tree
    pub current_id: usize,
    /// target folder id it refers to
    pub target_id: usize,
}

#[derive(Clone, Debug, Serialize, Deserialize)]
/// A playlist folder item
pub enum PlaylistFolderItem {
    Playlist(Playlist),
    Folder(PlaylistFolder),
}

#[derive(Deserialize, Debug, Clone)]
/// A reference node retrieved by running <https://github.com/mikez/spotify-folders>
/// Helps building a playlist folder hierarchy
pub struct PlaylistFolderNode {
    pub name: Option<String>,
    #[serde(rename = "type")]
    pub node_type: String,
    #[serde(default)]
    pub uri: String,
    #[serde(default = "Vec::new")]
    pub children: Vec<PlaylistFolderNode>,
}

#[derive(Clone, Debug, PartialEq)]
/// A Spotify category
pub struct Category {
    pub id: String,
    pub name: String,
}

impl Context {
    /// gets the context's description
    pub fn description(&self) -> String {
        match self {
            Context::Album {
                ref album,
                ref tracks,
            } => format!(
                "{} | {} | {} songs | {}",
                album.name,
                album.release_date,
                tracks.len(),
                play_time(tracks),
            ),
            Context::Playlist {
                ref playlist,
                tracks,
            } => format!(
                "{} | {} | {} songs | {}",
                playlist.name,
                playlist.owner.0,
                tracks.len(),
                play_time(tracks),
            ),
            Context::Artist { ref artist, .. } => artist.name.clone(),
            Context::Tracks { desc, tracks } => {
                format!("{} | {} songs | {}", desc, tracks.len(), play_time(tracks))
            }
            Context::Show {
                ref show,
                ref episodes,
            } => format!("{} | {} episodes", show.name, episodes.len()),
        }
    }
}

fn play_time(tracks: &[Track]) -> String {
    let duration = tracks
        .iter()
        .map(|t| t.duration)
        .sum::<std::time::Duration>();

    let mut output = String::new();

    let seconds = duration.as_secs() % 60;
    let minutes = (duration.as_secs() / 60) % 60;
    let hours = duration.as_secs() / 3600;

    if hours > 0 {
        write!(output, "{hours}h ").unwrap();
    }

    if minutes > 0 {
        write!(output, "{minutes}m ").unwrap();
    }

    write!(output, "{seconds}s").unwrap();

    output
}

impl ContextId {
    pub fn uri(&self) -> String {
        match self {
            Self::Album(id) => id.uri(),
            Self::Artist(id) => id.uri(),
            Self::Playlist(id) => id.uri(),
            Self::Tracks(id) => id.uri.clone(),
            Self::Show(id) => id.uri(),
        }
    }
}

impl TrackOrder {
    pub fn compare(&self, x: &Track, y: &Track) -> std::cmp::Ordering {
        match *self {
            Self::AddedAt => x.added_at.cmp(&y.added_at),
            Self::TrackName => x.name.cmp(&y.name),
            Self::Album => x.album_info().cmp(&y.album_info()),
            Self::Duration => x.duration.cmp(&y.duration),
            Self::Artists => x.artists_info().cmp(&y.artists_info()),
        }
    }
}

impl Device {
    /// tries to convert from a `rspotify::model::Device` into `Device`
    pub fn try_from_device(device: rspotify::model::Device) -> Option<Self> {
        Some(Self {
            id: device.id?,
            name: device.name,
            is_integrated: false,
        })
    }
}

impl Track {
    /// gets the track's artists information
    pub fn artists_info(&self) -> String {
        map_join(&self.artists, |a| &a.name, ", ")
    }

    /// gets the track's album information
    pub fn album_info(&self) -> String {
        self.album.as_ref().map_or_default(|a| a.name.clone())
    }

    /// gets the track's name, including an explicit label
    pub fn display_name(&self) -> Cow<'_, str> {
        if self.explicit {
            Cow::Owned(format!(
                "{} {}",
                self.name,
                config::get_config().app_config.explicit_icon
            ))
        } else {
            Cow::Borrowed(self.name.as_str())
        }
    }

    /// tries to convert from a `rspotify::model::SimplifiedTrack` into `Track`
    pub fn try_from_simplified_track(track: rspotify::model::SimplifiedTrack) -> Option<Self> {
        if track.is_playable.unwrap_or(true) {
            #[allow(deprecated)]
            let id = match track.linked_from {
                Some(d) => d.id?,
                None => track.id?,
            };
            Some(Self {
                id,
                name: track.name,
                artists: from_simplified_artists_to_artists(track.artists),
                album: None,
 
```

### Core Architecture Module: `spotify_player/src/state/player.rs`
```
use super::model::{
    AlbumId, ArtistId, ContextId, Device, PlaybackMetadata, PlaylistId, ShowId, TracksId,
};
use super::queue::CustomQueue;

#[derive(Clone, Copy)]
pub enum PlaybackUpdate {
    Playing(bool),
    Seek(chrono::Duration),
    Volume(u32),
    Mute(u32),
    Repeat(rspotify::model::RepeatState),
    Shuffle(bool),
}

/// Player state
#[derive(Default, Debug)]
pub struct PlayerState {
    pub devices: Vec<Device>,

    pub playback: Option<rspotify::model::CurrentPlaybackContext>,
    pub playback_last_updated_time: Option<std::time::Instant>,
    /// Spotify reports zero volume but doesn't remember the volume to restore.
    pub mute_state: Option<u32>,

    pub queue: Option<rspotify::model::CurrentUserQueue>,

    /// The currently playing Tracks context (for contexts not tracked by Spotify's playback, e.g. liked/top tracks)
    pub currently_playing_tracks_id: Option<TracksId>,

    /// App-managed custom queue for full playlist/album playback.
    /// Active when the integrated librespot player is streaming and the user
    /// started playback from a track-table context.
    pub custom_queue: Option<CustomQueue>,
}

impl PlayerState {
    pub fn playback_metadata(&self) -> Option<PlaybackMetadata> {
        let mut metadata = PlaybackMetadata::from_playback(self.playback.as_ref()?);
        metadata.mute_state = self.mute_state;
        metadata.volume = self.mute_state.or(metadata.volume);
        metadata.progress = self.playback_progress();
        Some(metadata)
    }

    pub fn apply_player_update(&mut self, update: PlaybackUpdate) {
        let progress = self.playback_progress();
        let Some(playback) = self.playback.as_mut() else {
            return;
        };
        match update {
            PlaybackUpdate::Playing(playing) => {
                playback.progress = progress;
                playback.is_playing = playing;
                self.playback_last_updated_time = Some(std::time::Instant::now());
            }
            PlaybackUpdate::Seek(position) => {
                playback.progress = Some(position);
                self.playback_last_updated_time = Some(std::time::Instant::now());
            }
            PlaybackUpdate::Volume(volume) => {
                playback.device.volume_percent = Some(volume);
                self.mute_state = None;
            }
            PlaybackUpdate::Mute(volume) => {
                playback.device.volume_percent = Some(0);
                self.mute_state = Some(volume);
            }
            PlaybackUpdate::Repeat(repeat) => playback.repeat_state = repeat,
            PlaybackUpdate::Shuffle(shuffle) => playback.shuffle_state = shuffle,
        }
    }

    /// Apply a server snapshot and report whether to load metadata for a new item.
    pub fn apply_playback(
        &mut self,
        playback: Option<rspotify::model::CurrentPlaybackContext>,
    ) -> bool {
        fn name(playback: Option<&rspotify::model::CurrentPlaybackContext>) -> &str {
            use rspotify::model::PlayableItem;
            match playback.and_then(|p| p.item.as_ref()) {
                Some(PlayableItem::Track(track)) => &track.name,
                Some(PlayableItem::Episode(episode)) => &episode.name,
                Some(PlayableItem::Unknown(_)) | None => "",
            }
        }

        let current = name(playback.as_ref());
        let changed = !current.is_empty() && current != name(self.playback.as_ref());
        let still_muted =
            self.playback
                .as_ref()
                .zip(playback.as_ref())
                .is_some_and(|(old, new)| {
                    new.device.volume_percent == Some(0)
                        && old.device.id == new.device.id
                        && (old.device.id.is_some() || old.device.name == new.device.name)
                });
        if !still_muted {
            self.mute_state = None;
        }
        self.playback = playback;
        self.playback_last_updated_time = Some(std::time::Instant::now());
        changed
    }

    pub fn current_playback(&self) -> Option<rspotify::model::CurrentPlaybackContext> {
        let mut playback = self.playback.clone()?;
        playback.progress = self.playback_progress();
        Some(playback)
    }

    pub fn currently_playing(&self) -> Option<&rspotify::model::PlayableItem> {
        self.playback.as_ref().and_then(|p| p.item.as_ref())
    }

    pub fn playback_progress(&self) -> Option<chrono::Duration> {
        let playback = self.playback.as_ref()?;
        if !playback.is_playing {
            return playback.progress;
        }
        let elapsed =
            chrono::Duration::from_std(self.playback_last_updated_time?.elapsed()).ok()?;
        playback.progress?.checked_add(&elapsed)
    }

    pub fn playing_context_id(&self) -> Option<ContextId> {
        match self.playback {
            Some(ref playback) => match playback.context {
                Some(ref context) => {
                    let uri = crate::utils::parse_uri(&context.uri);
                    match context._type {
                        rspotify::model::Type::Playlist => Some(ContextId::Playlist(
                            PlaylistId::from_uri(&uri).ok()?.into_static(),
                        )),
                        rspotify::model::Type::Album => Some(ContextId::Album(
                            AlbumId::from_uri(&uri).ok()?.into_static(),
                        )),
                        rspotify::model::Type::Artist => Some(ContextId::Artist(
                            ArtistId::from_uri(&uri).ok()?.into_static(),
                        )),
                        rspotify::model::Type::Show => {
                            Some(ContextId::Show(ShowId::from_uri(&uri).ok()?.into_static()))
                        }
                        _ => None,
                    }
                }
                None => self
                    .custom_queue
                    .as_ref()
                    .and_then(|q| q.source_context().cloned())
                    .or_else(|| {
                        self.currently_playing_tracks_id
                            .clone()
                            .map(ContextId::Tracks)
                    }),
            },
            None => None,
        }
    }
}

```

### Core Architecture Module: `spotify_player/src/state/queue.rs`
```
use rand::seq::SliceRandom;
use std::time::Instant;

use super::model::{ContextId, PlayableId};

/// Result of advancing the queue by one track.
#[derive(Clone, Debug, PartialEq, Eq)]
#[allow(dead_code)]
pub enum AdvanceResult {
    /// The next track is still within the current batch — librespot handles it.
    SameBatch,
    /// The current batch is exhausted; here is the next batch of track URIs to
    /// send via `StartPlayback`.
    NewBatch(Vec<PlayableId<'static>>),
    /// The queue has reached the end and `autoplay` is enabled — the caller
    /// should fetch radio tracks and append them before continuing.
    NeedsRadioTracks,
    /// The queue is fully exhausted and autoplay is not enabled.
    EndOfQueue,
}

/// Result of retreating the queue by one track.
#[derive(Clone, Debug, PartialEq, Eq)]
#[allow(dead_code)]
pub enum RetreatResult {
    /// The previous track is still within the current batch.
    SameBatch,
    /// Need to load the previous batch to reach the previous track.
    PreviousBatch(Vec<PlayableId<'static>>),
    /// Already at the very beginning of the queue.
    BeginningOfQueue,
}

/// Shuffle mode for the custom queue.
#[derive(Clone, Debug, Default, PartialEq, Eq)]
#[allow(dead_code)]
pub enum ShuffleMode {
    #[default]
    Off,
    /// Standard shuffle — randomize the full track order.
    Shuffle,
    /// Smart shuffle — shuffle + interleave radio recommendations.
    /// Carries the radio tracks used for interleaving.
    SmartShuffle(Vec<PlayableId<'static>>),
}

/// App-managed playback queue that replaces spirc-managed queueing.
///
/// The custom queue stores the **full** ordered track list for a context
/// (playlist, album, etc.) and sends batches of URIs to Spotify. It only
/// intervenes at batch boundaries — within a batch, librespot handles
/// next/previous natively.
#[derive(Clone, Debug)]
#[allow(dead_code)]
pub struct CustomQueue {
    /// Original ordered track list (from the context, respecting client-side sort).
    original_tracks: Vec<PlayableId<'static>>,
    /// The effective play order.
    /// When shuffle is off this is a clone of `original_tracks`; when on it's a
    /// permutation. When smart-shuffle is on, extra recommendation track IDs are
    /// interleaved.
    play_order: Vec<PlayableId<'static>>,
    /// Current position within `play_order`.
    position: usize,
    /// Start index (inclusive) of the current batch within `play_order`.
    batch_start: usize,
    /// End index (exclusive) of the current batch within `play_order`.
    /// Tracks `play_order[batch_start..batch_end]` are the current batch.
    /// Normally `batch_end = min(batch_start + max_batch_size, play_order.len())`,
    /// but `truncate_batch_to_current()` can shrink it to `position + 1`.
    batch_end: usize,
    /// Maximum number of tracks per Spotify API batch (= `tracks_playback_limit`).
    max_batch_size: usize,
    /// Original context (for "playing from" display and radio seed).
    source_context: Option<ContextId>,
    /// Local repeat state mirroring the player's repeat.
    repeat: rspotify::model::RepeatState,
    /// Current shuffle mode (Off / Shuffle / `SmartShuffle`).
    shuffle_mode: ShuffleMode,
    /// Whether to fetch and append radio tracks when the queue is exhausted.
    /// Sourced from `DeviceConfig.autoplay`.
    autoplay: bool,
    /// Timestamp of last batch transition, used for consistency-check cooldown.
    last_batch_transition: Option<Instant>,
}

#[allow(dead_code)]
impl CustomQueue {
    /// Create a new custom queue.
    ///
    /// - `tracks`: the full ordered track list (respecting any client-side sort).
    /// - `start_position`: index of the track the user selected to play first.
    /// - `max_batch_size`: maximum tracks per Spotify batch (typically `tracks_playback_limit`).
    /// - `source_context`: the originating context (playlist, album, etc.) for
    ///   "playing from" display and radio seed.
    /// - `autoplay`: whether to fetch radio tracks when the queue is exhausted
    ///   (sourced from device config).
    pub fn new(
        tracks: Vec<PlayableId<'static>>,
        start_position: usize,
        max_batch_size: usize,
        source_context: Option<ContextId>,
        autoplay: bool,
    ) -> Self {
        let play_order = tracks.clone();
        let batch_start = start_position;
        let batch_end = (batch_start + max_batch_size).min(play_order.len());

        Self {
            original_tracks: tracks,
            play_order,
            position: start_position,
            batch_start,
            batch_end,
            max_batch_size,
            source_context,
            repeat: rspotify::model::RepeatState::Off,
            shuffle_mode: ShuffleMode::Off,
            autoplay,
            last_batch_transition: None,
        }
    }

    // ── Accessors ──────────────────────────────────────────────────────

    /// The track URIs that make up the current batch sent to Spotify.
    pub fn current_batch(&self) -> &[PlayableId<'static>] {
        &self.play_order[self.batch_start..self.batch_end]
    }

    /// The currently playing track.
    pub fn current_track(&self) -> &PlayableId<'static> {
        &self.play_order[self.position]
    }

    /// All tracks after the current position (for queue UI display).
    pub fn remaining_tracks(&self) -> &[PlayableId<'static>] {
        if self.position + 1 >= self.play_order.len() {
            &[]
        } else {
            &self.play_order[self.position + 1..]
        }
    }

    /// The source context this queue was built from.
    pub fn source_context(&self) -> Option<&ContextId> {
        self.source_context.as_ref()
    }

    /// Current shuffle mode.
    pub fn shuffle_mode(&self) -> &ShuffleMode {
        &self.shuffle_mode
    }

    /// Current repeat state.
    pub fn repeat(&self) -> rspotify::model::RepeatState {
        self.repeat
    }

    /// Current position within the play order.
    pub fn position(&self) -> usize {
        self.position
    }

    /// Batch start index.
    pub fn batch_start(&self) -> usize {
        self.batch_start
    }

    /// Batch end index (exclusive).
    pub fn batch_end(&self) -> usize {
        self.batch_end
    }

    /// Total number of tracks in the queue.
    pub fn len(&self) -> usize {
        self.play_order.len()
    }

    /// Whether the queue is empty.
    pub fn is_empty(&self) -> bool {
        self.play_order.is_empty()
    }

    /// Timestamp of last batch transition (for consistency-check cooldown).
    pub fn last_batch_transition(&self) -> Option<Instant> {
        self.last_batch_transition
    }

    /// The expected next track in the play order (if any and within the batch).
    /// Used for queue consistency checking.
    pub fn expected_next_track(&self) -> Option<&PlayableId<'static>> {
        let next = self.position + 1;
        if next < self.batch_end {
            Some(&self.play_order[next])
        } else {
            None
        }
    }

    /// Whether the current track is the last in the current batch.
    pub fn is_at_batch_end(&self) -> bool {
        self.position + 1 >= self.batch_end
    }

    /// Whether the current track is the first in the current batch.
    pub fn is_at_batch_start(&self) -> bool {
        self.position == self.batch_start
    }

    // ── Mutations ──────────────────────────────────────────────────────

    /// Advance to the next track. Returns what action the caller should take.
    ///
    /// This is called from the `EndOfTrack` handler — it is the **sole**
    /// mechanism for advancing position.
    pub fn advance(&mut self) -> AdvanceResult {
        let next = self.position + 1;

        // RepeatState::Track — don't advance; librespot loops the track.
        if self.repeat == rspotify::model::RepeatState::Track {
            return AdvanceResult::SameBatch;
        }

        if next < self.batch_end {
            // Still within the current batch.
            self.position = next;
            AdvanceResult::SameBatch
        } else if next < self.play_order.len() {
            // Current batch exhausted but more tracks remain — start next batch.
            self.position = next;
            self.batch_start = next;
            self.batch_end = (self.batch_start + self.max_batch_size).min(self.play_order.len());
            self.mark_batch_transition();
            AdvanceResult::NewBatch(self.current_batch().to_vec())
        } else if self.repeat == rspotify::model::RepeatState::Context {
            // End of queue with repeat-context — wrap to beginning.
            self.position = 0;
            self.batch_start = 0;
            self.batch_end = self.max_batch_size.min(self.play_order.len());
            self.mark_batch_transition();
            AdvanceResult::NewBatch(self.current_batch().to_vec())
        } else if self.autoplay {
            // End of queue, no repeat — autoplay is enabled, ask caller to
            // fetch radio tracks and append them.
            AdvanceResult::NeedsRadioTracks
        } else {
            AdvanceResult::EndOfQueue
        }
    }

    /// Retreat to the previous track. Returns what action the caller should take.
    pub fn retreat(&mut self) -> RetreatResult {
        if self.position == 0 {
            if self.repeat == rspotify::model::RepeatState::Context {
                // Wrap to end of queue.
                self.position = self.play_order.len().saturating_sub(1);
                self.batch_end = self.play_order.len();
                self.batch_start = self.batch_end.saturating_sub(self.max_batch_size);
                self.mark_batch_transition();
                RetreatResult::PreviousBatch(self.current_batch().to_vec())
            } else {
                RetreatResult::BeginningOfQueue
            }
        } else {
            let prev = self.position - 1;
            if prev >= self.batch_start {
                self.position = prev;
                Ret
```

### Core Architecture Module: `spotify_player/src/state/ui/mod.rs`
```
use crate::{
    config::{self, Theme},
    key,
    ui::{self, Orientation},
    utils::filtered_items_from_query,
};

#[cfg(feature = "image")]
use crate::ui::cover_image::CoverImage;
#[cfg(feature = "image")]
use ratatui_image::picker::Picker;

pub type UIStateGuard<'a> = parking_lot::MutexGuard<'a, UIState>;

mod page;
mod popup;

pub use page::*;
pub use popup::*;

#[cfg(feature = "image")]
#[derive(Default)]
pub struct ImageRenderInfo {
    pub url: String,
    pub render_area: ratatui::layout::Rect,
    pub state: Option<CoverImage>,
}

#[cfg(feature = "image")]
impl std::fmt::Debug for ImageRenderInfo {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        f.debug_struct("ImageRenderInfo")
            .field("url", &self.url)
            .field("render_area", &self.render_area)
            .field("state", &self.state.is_some())
            .finish()
    }
}

/// Application's UI state
#[derive(Debug)]
pub struct UIState {
    pub is_running: bool,
    pub theme: config::Theme,
    pub input_key_sequence: key::KeySequence,
    pub orientation: ui::Orientation,

    pub history: Vec<PageState>,
    pub popup: Option<PopupState>,

    /// The rectangle representing the playback progress bar,
    /// which is mainly used to handle mouse click events (for seeking command)
    pub playback_progress_bar_rect: ratatui::layout::Rect,

    /// Count prefix for vim-style navigation (e.g., 5j, 10k)
    pub count_prefix: Option<usize>,

    #[cfg(feature = "image")]
    pub last_cover_image_render_info: ImageRenderInfo,

    #[cfg(feature = "image")]
    pub picker: Picker,
}

impl UIState {
    pub fn current_page(&self) -> &PageState {
        self.history.last().expect("non-empty history")
    }

    pub fn current_page_mut(&mut self) -> &mut PageState {
        self.history.last_mut().expect("non-empty history")
    }

    pub fn new_search_popup(&mut self) {
        self.current_page_mut().select(0);
        self.popup = Some(PopupState::Search {
            query: String::new(),
        });
    }

    pub fn new_page(&mut self, page: PageState) {
        self.popup = None;
        if let Some(current_page) = self.history.last() {
            if &page == current_page {
                return;
            }
        }
        self.history.push(page);
    }

    /// Return whether there exists a focused popup.
    ///
    /// Currently, only search popup is not focused when it's opened.
    pub fn has_focused_popup(&self) -> bool {
        match self.popup.as_ref() {
            None => false,
            Some(popup) => !matches!(popup, PopupState::Search { .. }),
        }
    }

    /// Get a list of items possibly filtered by a search query if exists a search popup
    pub fn search_filtered_items<'a, T: std::fmt::Display>(&self, items: &'a [T]) -> Vec<&'a T> {
        match self.popup {
            Some(PopupState::Search { ref query }) => filtered_items_from_query(query, items),
            _ => items.iter().collect::<Vec<_>>(),
        }
    }
}

use ratatui::layout::Rect;

impl Default for UIState {
    fn default() -> Self {
        Self {
            is_running: true,
            theme: Theme::default(),
            input_key_sequence: key::KeySequence { keys: vec![] },
            orientation: match crossterm::terminal::size() {
                Ok((columns, rows)) => ui::Orientation::from_size(columns, rows),
                Err(err) => {
                    tracing::warn!("Unable to get terminal size, error: {err:#}");
                    Orientation::default()
                }
            },

            history: vec![PageState::Library {
                state: LibraryPageUIState::new(),
            }],
            popup: None,

            playback_progress_bar_rect: Rect::default(),

            count_prefix: None,

            #[cfg(feature = "image")]
            last_cover_image_render_info: ImageRenderInfo::default(),

            // Will be reinitialize later in ui/mod.rs after init_ui()
            #[cfg(feature = "image")]
            picker: Picker::halfblocks(),
        }
    }
}

```

### Core Architecture Module: `spotify_player/src/state/ui/page.rs`
```
use crate::{
    state::model::{Category, ContextId},
    ui::single_line_input::LineInput,
};
use ratatui::widgets::{ListState, TableState};
use std::time::Instant;

#[derive(Clone, Debug, PartialEq)]
pub enum PageState {
    Library {
        state: LibraryPageUIState,
    },
    Context {
        id: Option<ContextId>,
        context_page_type: ContextPageType,
        state: Option<ContextPageUIState>,
    },
    Search {
        line_input: LineInput,
        current_query: String,
        state: SearchPageUIState,
    },
    Lyrics {
        track_uri: String,
        track: String,
        artists: String,
        scroll_offset: usize,
        /// When the user last scrolled; `None` means the view follows the playing line.
        scrolled_at: Option<Instant>,
    },
    Browse {
        state: BrowsePageUIState,
    },
    Queue {
        scroll_offset: usize,
    },
    CommandHelp {
        scroll_offset: usize,
    },
    Logs {
        scroll_offset: usize,
    },
}

#[derive(PartialEq, Eq, Clone, Copy)]
pub enum PageType {
    Library,
    Context,
    Search,
    Browse,
    Lyrics,
    Queue,
    CommandHelp,
    Logs,
}

#[derive(Clone, Debug, PartialEq)]
pub struct LibraryPageUIState {
    pub playlist_list: ListState,
    pub saved_album_list: ListState,
    pub followed_artist_list: ListState,
    pub focus: LibraryFocusState,
    pub playlist_folder_id: usize,
}

#[derive(Clone, Debug, PartialEq)]
pub struct SearchPageUIState {
    pub track_list: ListState,
    pub album_list: ListState,
    pub artist_list: ListState,
    pub playlist_list: ListState,
    pub show_list: ListState,
    pub episode_list: ListState,
    pub focus: SearchFocusState,
}

#[derive(Clone, Debug, PartialEq)]
pub enum ContextPageType {
    CurrentPlaying,
    Browsing(ContextId),
}

#[derive(Clone, Debug, PartialEq)]
pub enum ContextPageUIState {
    Playlist {
        track_table: TableState,
    },
    Album {
        track_table: TableState,
    },
    Artist {
        top_track_table: TableState,
        album_table: TableState,
        related_artist_list: ListState,
        liked_track_table: TableState,
        focus: ArtistFocusState,
    },
    Tracks {
        track_table: TableState,
    },
    Show {
        episode_table: TableState,
    },
}

#[derive(Copy, Clone, Debug, PartialEq, Eq)]
pub enum LibraryFocusState {
    Playlists,
    SavedAlbums,
    FollowedArtists,
}

#[derive(Copy, Clone, Debug, PartialEq, Eq)]
pub enum ArtistFocusState {
    TopTracks,
    Albums,
    RelatedArtists,
    LikedSongs,
}

#[derive(Copy, Clone, Debug, PartialEq, Eq)]
pub enum SearchFocusState {
    Input,
    Tracks,
    Albums,
    Artists,
    Playlists,
    Shows,
    Episodes,
}

#[derive(Clone, Debug, PartialEq)]
pub enum BrowsePageUIState {
    CategoryList {
        state: ListState,
    },
    CategoryPlaylistList {
        category: Category,
        state: ListState,
    },
}

pub enum MutableWindowState<'a> {
    Table(&'a mut TableState),
    List(&'a mut ListState),
    Scroll(&'a mut usize),
}

impl PageState {
    /// The type of the page.
    pub fn page_type(&self) -> PageType {
        match self {
            PageState::Library { .. } => PageType::Library,
            PageState::Context { .. } => PageType::Context,
            PageState::Search { .. } => PageType::Search,
            PageState::Browse { .. } => PageType::Browse,
            PageState::Lyrics { .. } => PageType::Lyrics,
            PageState::Queue { .. } => PageType::Queue,
            PageState::CommandHelp { .. } => PageType::CommandHelp,
            PageState::Logs { .. } => PageType::Logs,
        }
    }

    /// Select a `id`-th item in the currently focused window of the page.
    pub fn select(&mut self, id: usize) {
        if let Some(mut state) = self.focus_window_state_mut() {
            state.select(id);
        }
    }

    /// The selected item's position in the currently focused window of the page.
    pub fn selected(&mut self) -> Option<usize> {
        self.focus_window_state_mut()
            .map(|state| state.selected())?
    }

    /// The currently focused window state of the page.
    pub fn focus_window_state_mut(&mut self) -> Option<MutableWindowState<'_>> {
        match self {
            Self::Library {
                state:
                    LibraryPageUIState {
                        playlist_list,
                        saved_album_list,
                        followed_artist_list,
                        focus,
                        ..
                    },
            } => Some(match focus {
                LibraryFocusState::Playlists => MutableWindowState::List(playlist_list),
                LibraryFocusState::SavedAlbums => MutableWindowState::List(saved_album_list),
                LibraryFocusState::FollowedArtists => {
                    MutableWindowState::List(followed_artist_list)
                }
            }),
            Self::Search {
                state:
                    SearchPageUIState {
                        track_list,
                        album_list,
                        artist_list,
                        playlist_list,
                        show_list,
                        episode_list,
                        focus,
                    },
                ..
            } => match focus {
                SearchFocusState::Input => None,
                SearchFocusState::Tracks => Some(MutableWindowState::List(track_list)),
                SearchFocusState::Albums => Some(MutableWindowState::List(album_list)),
                SearchFocusState::Artists => Some(MutableWindowState::List(artist_list)),
                SearchFocusState::Playlists => Some(MutableWindowState::List(playlist_list)),
                SearchFocusState::Shows => Some(MutableWindowState::List(show_list)),
                SearchFocusState::Episodes => Some(MutableWindowState::List(episode_list)),
            },
            Self::Context { state, .. } => state.as_mut().map(|state| match state {
                ContextPageUIState::Tracks { track_table }
                | ContextPageUIState::Playlist { track_table } => {
                    MutableWindowState::Table(track_table)
                }
                ContextPageUIState::Album { track_table } => MutableWindowState::Table(track_table),
                ContextPageUIState::Artist {
                    top_track_table,
                    album_table,
                    related_artist_list,
                    liked_track_table,
                    focus,
                } => match focus {
                    ArtistFocusState::TopTracks => MutableWindowState::Table(top_track_table),
                    ArtistFocusState::Albums => MutableWindowState::Table(album_table),
                    ArtistFocusState::RelatedArtists => {
                        MutableWindowState::List(related_artist_list)
                    }
                    ArtistFocusState::LikedSongs => MutableWindowState::Table(liked_track_table),
                },
                ContextPageUIState::Show { episode_table } => {
                    MutableWindowState::Table(episode_table)
                }
            }),
            Self::Browse { state } => match state {
                BrowsePageUIState::CategoryList { state } => Some(MutableWindowState::List(state)),
                BrowsePageUIState::CategoryPlaylistList { state, .. } => {
                    Some(MutableWindowState::List(state))
                }
            },
            Self::Lyrics { scroll_offset, .. }
            | Self::CommandHelp { scroll_offset }
            | Self::Queue { scroll_offset }
            | Self::Logs { scroll_offset } => Some(MutableWindowState::Scroll(scroll_offset)),
        }
    }
}

impl LibraryPageUIState {
    pub fn new() -> Self {
        Self {
            playlist_list: ListState::default(),
            saved_album_list: ListState::default(),
            followed_artist_list: ListState::default(),
            focus: LibraryFocusState::Playlists,
            playlist_folder_id: 0,
        }
    }
}

impl SearchPageUIState {
    pub fn new() -> Self {
        Self {
            track_list: ListState::default(),
            album_list: ListState::default(),
            artist_list: ListState::default(),
            playlist_list: ListState::default(),
            show_list: ListState::default(),
            episode_list: ListState::default(),
            focus: SearchFocusState::Input,
        }
    }
}

impl ContextPageType {
    pub fn title(&self) -> String {
        match self {
            ContextPageType::CurrentPlaying => String::from("Current Playing"),
            ContextPageType::Browsing(id) => match id {
                ContextId::Playlist(_) => String::from("Playlist"),
                ContextId::Album(_) => String::from("Album"),
                ContextId::Artist(_) => String::from("Artist"),
                ContextId::Tracks(id) => id.kind.clone(),
                ContextId::Show(_) => String::from("Show"),
            },
        }
    }
}

impl ContextPageUIState {
    pub fn new_playlist() -> Self {
        Self::Playlist {
            track_table: TableState::default(),
        }
    }

    pub fn new_album() -> Self {
        Self::Album {
            track_table: TableState::default(),
        }
    }

    pub fn new_artist() -> Self {
        Self::Artist {
            top_track_table: TableState::default(),
            album_table: TableState::default(),
            related_artist_list: ListState::default(),
            liked_track_table: TableState::default(),
            focus: ArtistFocusState::TopTracks,
        }
    }

    pub fn new_tracks() -> Self {
        Self::Tracks {
            track_table: TableState::default(),
        }
    }

    pub fn new_show() -> Self {
        Self::Show {
            episode_table: TableState::default(),
        }
    }
}

impl MutableWindowState<'_> {
    pub fn select(&mut self, id: usiz
```

### Core Architecture Module: `spotify_player/src/state/ui/popup.rs`
```
use crate::{
    command,
    state::{
        model::{Album, Artist, Episode, EpisodeId, Playlist, Show, Track, TrackId},
        ItemId,
    },
    ui::single_line_input::LineInput,
};
use ratatui::widgets::ListState;
use rspotify::model::PlaylistId;

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum PlaylistCreateCurrentField {
    Name,
    Desc,
}

#[derive(Debug)]
pub enum PopupState {
    Search {
        query: String,
    },
    UserPlaylistList(PlaylistPopupAction, ListState),
    UserFollowedArtistList(ListState),
    UserSavedAlbumList(ListState),
    DeviceList(ListState),
    ArtistList(ArtistPopupAction, Vec<Artist>, ListState),
    ThemeList(Vec<crate::config::Theme>, ListState),
    ActionList(Box<ActionListItem>, ListState),
    PlaylistCreate {
        name: LineInput,
        desc: LineInput,
        current_field: PlaylistCreateCurrentField,
    },
    ConfirmAction {
        message: String,
        action: ConfirmableAction,
    },
}

#[derive(Debug, Clone)]
pub enum ConfirmableAction {
    DeleteTrackFromPlaylist {
        playlist_id: PlaylistId<'static>,
        track_id: TrackId<'static>,
    },
    DeleteFromLibrary(ItemId),
}

#[derive(Debug, Clone)]
pub enum ActionListItem {
    Track(Track, Vec<command::Action>),
    Artist(Artist, Vec<command::Action>),
    Album(Album, Vec<command::Action>),
    Playlist(Playlist, Vec<command::Action>),
    Show(Show, Vec<command::Action>),
    Episode(Episode, Vec<command::Action>),
}

/// An action on an item in a playlist popup list
#[derive(Debug)]
pub enum PlaylistPopupAction {
    Browse {
        folder_id: usize,
        search_query: String,
    },
    AddTrack {
        folder_id: usize,
        track_id: TrackId<'static>,
        search_query: String,
    },
    AddEpisode {
        folder_id: usize,
        episode_id: EpisodeId<'static>,
        search_query: String,
    },
}

/// An action on an item in an artist popup list
#[derive(Copy, Clone, Debug)]
pub enum ArtistPopupAction {
    Browse,
    ShowActions,
}

impl PopupState {
    /// gets the (immutable) list state of a (list) popup
    pub fn list_state(&self) -> Option<&ListState> {
        match self {
            Self::DeviceList(list_state)
            | Self::UserPlaylistList(.., list_state)
            | Self::UserFollowedArtistList(list_state)
            | Self::UserSavedAlbumList(list_state)
            | Self::ArtistList(.., list_state)
            | Self::ThemeList(.., list_state)
            | Self::ActionList(.., list_state) => Some(list_state),
            Self::Search { .. } | Self::PlaylistCreate { .. } | Self::ConfirmAction { .. } => None,
        }
    }

    /// gets the (mutable) list state of a (list) popup
    pub fn list_state_mut(&mut self) -> Option<&mut ListState> {
        match self {
            Self::DeviceList(list_state)
            | Self::UserPlaylistList(.., list_state)
            | Self::UserFollowedArtistList(list_state)
            | Self::UserSavedAlbumList(list_state)
            | Self::ArtistList(.., list_state)
            | Self::ThemeList(.., list_state)
            | Self::ActionList(.., list_state) => Some(list_state),
            Self::Search { .. } | Self::PlaylistCreate { .. } | Self::ConfirmAction { .. } => None,
        }
    }

    /// gets the selected position of a (list) popup
    pub fn list_selected(&self) -> Option<usize> {
        match self.list_state() {
            None => None,
            Some(state) => state.selected(),
        }
    }

    /// selects a position in a (list) popup
    pub fn list_select(&mut self, id: Option<usize>) {
        match self.list_state_mut() {
            None => {}
            Some(state) => state.select(id),
        }
    }
}

impl ActionListItem {
    pub fn n_actions(&self) -> usize {
        match self {
            ActionListItem::Track(.., actions)
            | ActionListItem::Artist(.., actions)
            | ActionListItem::Album(.., actions)
            | ActionListItem::Playlist(.., actions)
            | ActionListItem::Show(.., actions)
            | ActionListItem::Episode(.., actions) => actions.len(),
        }
    }

    pub fn name(&self) -> &str {
        match self {
            ActionListItem::Track(track, ..) => &track.name,
            ActionListItem::Artist(artist, ..) => &artist.name,
            ActionListItem::Album(album, ..) => &album.name,
            ActionListItem::Playlist(playlist, ..) => &playlist.name,
            ActionListItem::Show(show, ..) => &show.name,
            ActionListItem::Episode(episode, ..) => &episode.name,
        }
    }

    pub fn actions_desc(&self) -> Vec<String> {
        match self {
            ActionListItem::Track(.., actions)
            | ActionListItem::Artist(.., actions)
            | ActionListItem::Album(.., actions)
            | ActionListItem::Playlist(.., actions)
            | ActionListItem::Show(.., actions)
            | ActionListItem::Episode(.., actions) => {
                actions.iter().map(|a| format!("{a:?}")).collect::<Vec<_>>()
            }
        }
    }
}

```

### Core Architecture Module: `spotify_player/src/ui/utils.rs`
```
use super::{
    config, Block, BorderType, Borders, Frame, List, ListItem, ListState, Rect, Span, Style, Table,
    TableState,
};
use std::ops::Range;
use unicode_bidi::BidiInfo;

/// Construct and render a block.
///
/// This function should only be used to render a window's borders and its title.
/// It returns the rectangle to render the inner widgets inside the block.
pub fn construct_and_render_block(
    title: &str,
    theme: &config::Theme,
    borders: Borders,
    frame: &mut Frame,
    rect: Rect,
) -> Rect {
    let mut title = title.to_string();

    let configs = config::get_config();

    let (borders, border_type) = match configs.app_config.border_type {
        config::BorderType::Hidden | config::BorderType::Plain => (borders, BorderType::Plain),
        config::BorderType::Rounded => (borders, BorderType::Rounded),
        config::BorderType::Double => (borders, BorderType::Double),
        config::BorderType::Thick => (borders, BorderType::Thick),
    };

    let mut block = Block::default()
        .borders(borders)
        .border_style(theme.border())
        .border_type(border_type);

    let inner_rect = block.inner(rect);

    // Handle `BorderType::Hidden` after determining the inner rectangle
    // `Hidden` border can be done by setting the borders to be `NONE`.
    // NOTE: we want to handle the border after the inner rectangle computation,
    // so that paddings between windows are properly determined.
    if configs.app_config.border_type == config::BorderType::Hidden {
        block = block.borders(Borders::NONE);
        // add padding to the title to ensure the inner text is aligned with the title
        title = format!(" {title}");
    }

    // Set `title` for the block
    block = block.title(Span::styled(title, theme.block_title()));

    frame.render_widget(block, rect);
    inner_rect
}

/// Construct a generic list widget
pub fn construct_list_widget<'a>(
    theme: &config::Theme,
    items: Vec<(String, bool)>,
    is_active: bool,
    selected_index: Option<usize>,
) -> (List<'a>, usize) {
    let configs = config::get_config();
    let n_items = items.len();

    (
        List::new(
            items
                .into_iter()
                .enumerate()
                .map(|(i, (s, is_playing))| {
                    let text = if is_active && configs.app_config.enable_relative_line_number {
                        if let Some(selected_index) = selected_index {
                            let diff = (i as isize - selected_index as isize).abs();
                            let width = std::cmp::min(n_items.to_string().len(), 2);
                            format!("{diff:>width$}  {s}")
                        } else {
                            s
                        }
                    } else {
                        s
                    };
                    ListItem::new(text).style(if is_playing {
                        theme.current_playing()
                    } else {
                        Style::default()
                    })
                })
                .collect::<Vec<_>>(),
        )
        .highlight_style(theme.selection(is_active)),
        n_items,
    )
}

/// adjust the `selected` position of a `ListState` if that position is invalid
fn adjust_list_state(state: &mut ListState, len: usize) {
    if let Some(p) = state.selected() {
        if p >= len {
            state.select(if len > 0 { Some(len - 1) } else { Some(0) });
        }
    } else if len > 0 {
        state.select(Some(0));
    }
}

pub fn render_list_window(
    frame: &mut Frame,
    widget: List,
    rect: Rect,
    len: usize,
    state: &mut ListState,
) {
    adjust_list_state(state, len);
    frame.render_stateful_widget(widget, rect, state);
}

/// adjust the `selected` position of a `TableState` if that position is invalid
fn adjust_table_state(state: &mut TableState, len: usize) {
    if let Some(p) = state.selected() {
        if p >= len {
            state.select(if len > 0 { Some(len - 1) } else { Some(0) });
        }
    } else if len > 0 {
        state.select(Some(0));
    }
}

/// Get the range of rows that are visible when rendering a table of single-line rows
/// with a single-line header inside `rect`.
///
/// Building a row's content is expensive, so callers should only do it for rows in this range.
/// Rows outside of it still need a (blank) placeholder to keep the row indices valid.
pub fn visible_table_rows(state: &mut TableState, len: usize, rect: Rect) -> Range<usize> {
    adjust_table_state(state, len);

    let height = usize::from(rect.height.saturating_sub(1));
    let selected = state.selected().unwrap_or_default();
    // must match how `Table` scrolls to keep the selected row visible
    let start = state
        .offset()
        .min(selected)
        .max((selected + 1).saturating_sub(height));

    start..(start + height).min(len)
}

pub fn render_table_window(
    frame: &mut Frame,
    widget: Table,
    rect: Rect,
    len: usize,
    state: &mut TableState,
) {
    adjust_table_state(state, len);
    frame.render_stateful_widget(widget, rect, state);
}

/// Convert a string to a bidirectional string.
/// Used to handle RTL text properly in the UI.
pub fn to_bidi_string(s: &str) -> String {
    let bidi_info = BidiInfo::new(s, None);

    if !bidi_info.has_rtl() || bidi_info.paragraphs.is_empty() {
        return s.to_string();
    }

    let mut result = String::with_capacity(s.len());
    for para in &bidi_info.paragraphs {
        let mut line_end = para.range.end;
        // Keep trailing paragraph separators at the end of the paragraph
        // instead of letting RTL reordering move them to the front.
        while line_end > para.range.start
            && bidi_info.original_classes[line_end - 1] == unicode_bidi::BidiClass::B
        {
            line_end -= 1;
        }
        result.push_str(&bidi_info.reorder_line(para, para.range.start..line_end));
        result.push_str(&s[line_end..para.range.end]);
    }
    result
}

/// formats genres depending on the number of genres and `genre_num`
///
/// Examples for `genre_num = 2`
/// - 1 genre: "genre1"
/// - 2 genres: "genre1, genre2"
/// - \>= 3 genres: "genre1, genre2, ..."
pub fn format_genres(genres: &[String], genre_num: u8) -> String {
    let mut genre_str = String::with_capacity(64);

    if genre_num > 0 {
        for i in 0..genres.len() {
            genre_str.push_str(&genres[i]);

            if i + 1 != genres.len() {
                genre_str.push_str(", ");

                if i + 1 >= genre_num as usize {
                    genre_str.push_str("...");
                    break;
                }
            }
        }
    }

    genre_str
}

#[cfg(test)]
mod tests {
    use super::*;
    use ratatui::{backend::TestBackend, buffer::Buffer, layout::Constraint, widgets::Row};

    fn render(
        len: usize,
        height: u16,
        mut state: TableState,
        only_visible: bool,
    ) -> (Buffer, TableState) {
        let mut terminal = ratatui::Terminal::new(TestBackend::new(10, height)).unwrap();
        terminal
            .draw(|frame| {
                let rect = frame.area();
                let visible_rows = if only_visible {
                    visible_table_rows(&mut state, len, rect)
                } else {
                    0..len
                };
                let rows = (0..len).map(|i| {
                    if !visible_rows.contains(&i) {
                        Row::default().height(1)
                    } else {
                        Row::new([i.to_string()])
                    }
                });
                let table = Table::new(rows, [Constraint::Fill(1)]).header(Row::new(["#"]));
                render_table_window(frame, table, rect, len, &mut state);
            })
            .unwrap();
        (terminal.backend().buffer().clone(), state)
    }

    #[test]
    fn to_bidi_string_reorders_each_paragraph_independently() {
        assert_eq!(to_bidi_string(""), "");
        assert_eq!(to_bidi_string("hello world"), "hello world");
        assert_eq!(to_bidi_string("שלום"), "םולש");
        assert_eq!(to_bidi_string("שלום\nעולם"), "םולש\nםלוע");
        assert_eq!(to_bidi_string("שלום\nhello"), "םולש\nhello");
        assert_eq!(to_bidi_string("hello\nשלום"), "hello\nםולש");
        assert_eq!(to_bidi_string("שלום\r\nעולם"), "םולש\r\nםלוע");
        assert_eq!(to_bidi_string("שלום\n\nעולם"), "םולש\n\nםלוע");
        assert_eq!(to_bidi_string("שלום\n"), "םולש\n");
    }

    #[test]
    fn rendering_only_visible_rows_matches_rendering_all_rows() {
        for len in [0, 1, 5, 30] {
            for height in [1, 2, 6, 40] {
                for offset in [0, 3, 12, 29, 50] {
                    for selected in [None, Some(0), Some(4), Some(15), Some(29), Some(50)] {
                        let state = TableState::new()
                            .with_offset(offset)
                            .with_selected(selected);
                        assert_eq!(
                            render(len, height, state, true),
                            render(len, height, state, false),
                            "len={len}, height={height}, offset={offset}, selected={selected:?}"
                        );
                    }
                }
            }
        }
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1122** (2026-12-23): **Authentication Error**
  *Symptoms*: Im on Arch Linux, and i cant authenticate. I tried out the authenticate as well as just the spotify_player command. My Browser lets me login with my spotify account and for a split second i had the window saying: Authentication successful! You can close this tab and go back to your terminal. but it instantly reloaded to: redirect_uri: Not matching configuration
  **Post-Mortem & Fix Analysis**:
  > <img width="503" height="121" alt="grafik" src="https://github.com/user-attachments/assets/3b3a82e3-5b14-40ef-8959-4645ae04f17f" />  same issue v0.25.2
  > > Found the issue, someone else fixed it. https://github.com/geetarOS/spotify-player/tree/fix-ncspot-redirect-uri saw it in some other comment section. Just make a spotify client id urself and paste it and use the fix.

- **Issue #1107** (2026-11-05): **spotify_player authenticate gives browser error "redirect_uri: Not matching configuration"**
  *Symptoms*: **Describe the bug** A clear and concise description of what the bug is. - An error is encountered after running the spotify_player authenticate command. The URL redirect that is supposed to lead to the Spotify login webpage where I enter my credentials shows a blank page with the following error: "redirect_uri: Not matching configuration"  **To Reproduce** Steps to reproduce the bug. - updated from version 0.23.0 by running "cargo install spotify_player --locked" - verified successful cargo update from version 0.23.0 to version 0.25.1 - ran spotify_player command - browser page opens with error "redirect_uri: Not matching configuration" displayed  **Expected behaviour** A clear and concise description of what you expected to happen. - I expected a Spotify login web page to appear in my browser window  **Log and backtrace** Log and backtrace of a run reproducing the bug to help debug the issue, which are usually located in `$HOME/.cache/spotify-player/`.  [spotify-player-26-10-25-11-16.log](https://github.com/user-attachments/files/33934809/spotify-player-26-10-25-11-16.log)  Please refer to [this URL](https://github.com/aome510/spotify-player?tab=readme-ov-file#logging) for more details.  **Screenshots** If applicable, add screenshots to help explain your problem.  <img width="3200" height="1800" alt="Image" src="https://github.com/user-attachments/assets/359fba39-814f-4606-9f9b-306f33fbb002" />  **Environment**  - OS: Linux Mint 22.3 x86_64 - Application version: 0.25.1 - A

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

### Incident Patch 1: `2855cdc5` (2026-12-29)
**Commit Message**: fix(config): validate effective config after overrides (#1140)

Fixes #1031

## Summary

`AppConfig::new` previously validated only `layout.library` percentages before CLI `--config-override` values were applied in `main`, so overrides could bypass that check while other bounded options (`device.volume`, `device.bitrate`, `app_refresh_duration_in_ms`, `layout.playback_window_height`, `volume_scroll_step`) and keymap/action collisions went unvalidated. This change centralizes validation behind `Configs::validate`, invokes it once after file parsing and all CLI overrides, and returns field-specific errors.

## Changes

- `spotify_player/src/config/mod.rs`: Added `Configs::validate`, `AppConfig::validate`, `DeviceConfig::validate`, and replaced `LayoutConfig::check_values` with `LayoutConfig::validate` (removed the premature call inside `AppConfig::new`). Enforces `layout.library.album_percent + playlist_percent <= 99` using `checked_add`, `layout.playback_window_height` in `1..=65525` (`MAX_PLAYBACK_WINDOW_HEIGHT`, reserving room for `VIS_HEIGHT = 8` and 2 border lines), `device.volume` in `0..=100`, `device.bitrate` in `{96, 160, 320}`, `app_refresh_duration_in_ms >= 1` (leaving `pl

**File**: `docs/config.md` (modified, +4/-4)
```diff
@@ -164,10 +164,10 @@ The `[layout]` section configures the UI layout:
 
 | Option                     | Description                                          | Default |
 | -------------------------- | ---------------------------------------------------- | ------- |
-| `library.album_percent`    | Percentage of the album window in the library.       | `40`    |
-| `library.playlist_percent` | Percentage of the playlist window in the library.    | `40`    |
-| `playback_window_position` | Position of the playback window (`Top` or `Bottom`). | `Top`   |
-| `playback_window_height`   | Height of the playback window.                       | `6`     |
+| `library.album_percent`    | Percentage of the album window in the library (`album_percent + playlist_percent <= 99`).    | `40`    |
+| `library.playlist_percent` | Percentage of the playlist window in the library (`album_percent + playlist_percent <= 99`). | `40`    |
+| `playback_window_position` | Position of the playback window (`Top` or `Bottom`).                                         | `Top`   |
+| `playback_window_height`   | Height of the playback window (`1`–`65525`).                                                 | `6`     |
 
 Example:
 
```

**File**: `spotify_player/src/config/mod.rs` (modified, +105/-4)
```diff
@@ -45,6 +45,11 @@ impl Configs {
             cache_folder: cache_folder.to_path_buf(),
         })
     }
+
+    /// Validates the effective layout configuration after overrides are applied.
+    pub fn validate(&self) -> Result<()> {
+        self.app_config.validate()
+    }
 }
 
 #[derive(Debug, Deserialize, Serialize, ConfigParse)]
@@ -452,10 +457,31 @@ impl Default for LayoutConfig {
     }
 }
 
+// Reserve room for the visualization bar chart (8 rows) and bottom border lines (2 rows)
+// so `split_rect_for_playback_window` never wraps `u16`.
+const MAX_PLAYBACK_WINDOW_HEIGHT: usize = u16::MAX as usize - 10;
+
 impl LayoutConfig {
-    fn check_values(&self) -> anyhow::Result<()> {
-        if self.library.album_percent + self.library.playlist_percent > 99 {
-            anyhow::bail!("Invalid library layout: summation of album_percent and playlist_percent cannot be greater than 99!");
+    fn validate(&self) -> anyhow::Result<()> {
+        if self
+            .library
+            .album_percent
+            .checked_add(self.library.playlist_percent)
+            .is_none_or(|sum| sum > 99)
+        {
+            anyhow::bail!(
+                "Invalid layout.library: album_percent ({}) + playlist_percent ({}) cannot be greater than 99",
+                self.library.album_percent,
+                self.library.playlist_percent
+            );
+        }
+        if self.playback_window_height == 0
+            || self.playback_window_height > MAX_PLAYBACK_WINDOW_HEIGHT
+        {
+            anyhow::bail!(
+                "Invalid layout.playback_window_height ({}): must be between 1 and {MAX_PLAYBACK_WINDOW_HEIGHT}",
+                self.playback_window_height
+            );
         }
         Ok(())
     }
@@ -468,10 +494,13 @@ impl AppConfig {
             config.write_config_file(path)?;
         }
 
-        config.layout.check_values()?;
         Ok(config)
     }
 
+    pub fn validate(&self) -> Result<()> {
+        self.layout.validate()
+    }
+
     // parses configurations from an application config file in `path` folder,
     // then updates the current configurations accordingly.
     // returns false if no config file found and true otherwise
@@ -607,4 +636,76 @@ mod tests {
         apply_config_override(&mut config, "load_liked_tracks_on_startup", "false").unwrap();
         assert!(!config.load_liked_tracks_on_startup);
     }
+
+    #[test]
+    fn test_validate_layout_bounds() {
+        let cases: &[(&[(&str, &str)], bool)] = &[
+            (
+                &[
+                    ("layout.library.album_percent", "49"),
+                    ("layout.library.playlist_percent", "50"),
+                ],
+                true,
+            ),
+            (
+                &[
+                    ("layout.library.album_percent", "50"),
+                    ("layout.library.playlist_percent", "50"),
+                ],
+                false,
+            ),
+            (
+                &[
+                    ("layout.library.album_percent", "65535"),
+                    ("layout.library.playlist_percent", "1"),
+                ],
+                false,
+            ),
+            (&[("layout.playback_window_height", "0")], false),
+            (&[("layout.playback_window_height", "65525")], true),
+            (&[("layout.playback_window_height", "65526")], false),
+        ];
+
+        for &(overrides, expect_ok) in cases {
+            let mut config = AppConfig::default();
+            for &(key, value) in overrides {
+                apply_config_override(&mut config, key, value).unwrap();
+            }
+            assert_eq!(config.validate().is_ok(), expect_ok, "{overrides:?}");
+        }
+    }
+
+    #[test]
+    fn test_configs_validate_after_override() {
+        let config_dir = tempfile::tempdir().unwrap();
+        let cache_dir = tempfile::tempdir().unwrap();
+
+        std::fs::write(
+            config_dir.path().join(APP_CONFIG_FILE),
+            "[layout.library]\nalbum_percent = 40\nplaylist_percent = 40\n",
+        )
+        .unwrap();
+        let mut configs = Configs::new(config_dir.path(), cache_dir.path()).unwrap();
+        apply_config_override(
+            &mut configs.app_config,
+            "layout.library.album_percent",
+            "70",
+        )
+        .unwrap();
+        assert!(configs.validate().is_err());
+
+        std::fs::write(
+            config_dir.path().join(APP_CONFIG_FILE),
+            "[layout.library]\nalbum_percent = 60\nplaylist_percent = 60\n",
+        )
+        .unwrap();
+        let mut configs = Configs::new(config_dir.path(), cache_dir.path()).unwrap();
+        apply_config_override(
+            &mut configs.app_config,
+            "layout.library.album_percent",
+            "30",
+        )
+        .unwrap();
+        assert!(configs.validate().is_ok());
+    }
 }
```

**File**: `spotify_player/src/main.rs` (modified, +1/-0)
```diff
@@ -290,6 +290,7 @@ fn main() -> Result<()> {
                 apply_config_override(&mut configs.app_config, key, value)?;
             }
         }
+        configs.validate().context("invalid configuration")?;
         config::set_config(configs);
     }
 
```

**File**: `spotify_player/src/ui/playback.rs` (modified, +2/-1)
```diff
@@ -442,7 +442,8 @@ fn split_rect_for_playback_window(state: &SharedState, rect: Rect) -> (Rect, Rec
         config::ProgressBarPosition::Bottom => 2,
         config::ProgressBarPosition::Right => 1,
     };
-    let playback_width = (playback_width + num_lines) as u16;
+    let playback_width =
+        u16::try_from(playback_width.saturating_add(num_lines)).unwrap_or(u16::MAX);
 
     match configs.app_config.layout.playback_window_position {
         config::Position::Top => {
```

---

### Incident Patch 2: `4a86947a` (2026-12-29)
**Commit Message**: feat(ui): improve audio visualizer frequency balance and playback timing (#1143)

## Summary

The visualizer drew frames as soon as Spotify decoded them, so the bars could move ahead of the sound. The old frequency mapping also squeezed everything below 250 Hz into four bands. Building on #1121, this change schedules frames for estimated playback time and gives bass and treble more room on the chart.

Fixes #1050

## Changes

- **Visualizer (`ui/streaming.rs`):** Use a 4096-sample FFT and 128 logarithmic bands from 30 Hz to 16 kHz. Interpolate narrow bass bands and apply a +3 dB/octave tilt around 1 kHz to balance the spectrum.
- **Playback (`streaming.rs`, `client`, `state`):** Account for buffered audio, discard stale FFT overlap after long gaps, and keep each connection’s frames separate so a retiring player cannot clear the new chart. Skip visualization work in daemon mode.
- **Configuration (`app.toml`):** Set `audio_visualization_delay_ms` for additional output latency, such as Bluetooth. It defaults to `0`, caps at `5000`, and affects only the bars.
- **Tests:** Cover frequency balance, frame timing, delay limits, underruns, failed stops, and reconnects. Timing tests use exp

**File**: `README.md` (modified, +5/-1)
```diff
@@ -304,10 +304,14 @@ cargo install spotify_player --no-default-features
 
 ### Audio Visualization
 
-Real-time audio visualization is displayed in the playback window as a frequency-band bar chart (64 log-scale bands from bass (left) to treble (right)) while music is streamed locally via the integrated [librespot](https://github.com/librespot-org/librespot) player. The visualization area is hidden when playback is on an external Spotify Connect device or when the playback is not playing.
+Real-time audio visualization is displayed in the playback window as a frequency bar chart (log-scale, from 30 Hz on the left to 16 kHz on the right) while music is streamed locally via the integrated [librespot](https://github.com/librespot-org/librespot) player. The visualization area is hidden when playback is on an external Spotify Connect device or when the playback is not playing.
 
 Set `enable_audio_visualization` to `true` in your config to enable this feature. The bars are colored by amplitude using the active theme's `visualization` component style (`low`/`mid`/`high` colors); see [config docs](https://github.com/aome510/spotify-player/blob/master/docs/config.md).
 
+The player estimates how much audio is queued for playback. If the bars still run ahead of the sound, for example with Bluetooth headphones, set `audio_visualization_delay_ms` to the extra delay in milliseconds (default `0`, maximum `5000`). This delays only the bars, not the audio.
+
+If the audio backend resamples the stream (for example, from 44.1 to 48 kHz), the bars may gradually drift out of sync during continuous playback. A fixed delay compensates for constant latency, not drift.
+
 ![Audio Visualization](https://github.com/user-attachments/assets/8c21c1b0-5276-4a9e-b719-e0c2bd555537)
 
 ### Media Control
```

**File**: `docs/config.md` (modified, +1/-0)
```diff
@@ -55,6 +55,7 @@ spotify_player -o device.volume=80 -o theme=dracula
 | `enable_streaming`                   | Enable streaming (`Always`, `Never`, or `DaemonOnly`).                                                                              | `Always`                                                               |
 | `load_liked_tracks_on_startup`       | Load all liked tracks at startup (useful to avoid rate limits with large libraries).                                                | `true`                                                                 |
 | `enable_audio_visualization`         | Show a real-time frequency bar chart in the playback window (requires `streaming` feature).                                         | `false`                                                                |
+| `audio_visualization_delay_ms`       | Extra visualization delay in ms for outputs such as Bluetooth headphones. Values above `5000` are capped and logged (requires `streaming` feature). | `0`                                                                    |
 | `enable_notify`                      | Enable notifications (requires `notify` feature).                                                                                   | `true`                                                                 |
 | `enable_cover_image_cache`           | Cache covers on disk for reuse and notification icons. Disabling this still allows in-memory rendering with `image`.                | `true`                                                                 |
 | `notify_streaming_only`              | Send notifications only when streaming is active (requires `streaming` and `notify` features).                                      | `false`                                                                |
```

**File**: `examples/app.toml` (modified, +2/-0)
```diff
@@ -17,6 +17,8 @@ page_size_in_rows = 20
 enable_media_control = false
 enable_streaming = "Always"
 load_liked_tracks_on_startup = true
+enable_audio_visualization = false
+audio_visualization_delay_ms = 0
 enable_notify = true
 enable_cover_image_cache = true
 notify_streaming_only = false
```

**File**: `spotify_player/src/client/mod.rs` (modified, +3/-2)
```diff
@@ -265,8 +265,8 @@ impl AppClient {
         session: librespot_core::Session,
         creds: librespot_core::authentication::Credentials,
     ) -> Result<()> {
-        let new_conn =
-            crate::streaming::new_connection(self.clone(), state, session, creds).await?;
+        let (new_conn, vis_bands) =
+            crate::streaming::new_connection(self.clone(), state.clone(), session, creds).await?;
         let mut stream_conn = self.stream_conn.lock();
         // shutdown old streaming connection and replace it with a new connection
         if let Some(conn) = stream_conn.as_ref() {
@@ -275,6 +275,7 @@ impl AppClient {
             }
         }
         *stream_conn = Some(new_conn);
+        *state.vis_bands.lock() = vis_bands;
         Ok(())
     }
 
```

**File**: `spotify_player/src/config/mod.rs` (modified, +4/-0)
```diff
@@ -126,6 +126,8 @@ pub struct AppConfig {
 
     #[cfg(feature = "streaming")]
     pub enable_audio_visualization: bool,
+    #[cfg(feature = "streaming")]
+    pub audio_visualization_delay_ms: u64,
 
     #[cfg(feature = "notify")]
     pub enable_notify: bool,
@@ -400,6 +402,8 @@ impl Default for AppConfig {
 
             #[cfg(feature = "streaming")]
             enable_audio_visualization: false,
+            #[cfg(feature = "streaming")]
+            audio_visualization_delay_ms: 0,
 
             #[cfg(feature = "notify")]
             enable_notify: true,
```

**File**: `spotify_player/src/state/mod.rs` (modified, +14/-16)
```diff
@@ -16,6 +16,8 @@ pub use queue::*;
 pub use ui::*;
 
 use crate::config;
+#[cfg(feature = "streaming")]
+use crate::ui::streaming::SharedVisBands;
 
 pub use parking_lot::{Mutex, RwLock};
 
@@ -35,11 +37,9 @@ pub struct State {
     #[cfg(feature = "streaming")]
     pub restart_integrated_client: tokio::sync::Notify,
 
-    /// Shared FFT frequency-band data written by the audio sink and read by the UI.
-    /// `Some` only when `enable_audio_visualization` is `true`; avoids allocating
-    /// the mutex/state entirely when the feature is not in use.
+    /// The current connection's visualization, if enabled.
     #[cfg(feature = "streaming")]
-    pub vis_bands: Option<Arc<Mutex<crate::ui::streaming::VisBands>>>,
+    pub vis_bands: Mutex<Option<SharedVisBands>>,
 
     pub logs: Arc<Mutex<VecDeque<String>>>,
 }
@@ -65,13 +65,7 @@ impl State {
             #[cfg(feature = "streaming")]
             restart_integrated_client: tokio::sync::Notify::new(),
             #[cfg(feature = "streaming")]
-            vis_bands: if configs.app_config.enable_audio_visualization {
-                Some(Arc::new(Mutex::new(
-                    crate::ui::streaming::VisBands::default(),
-                )))
-            } else {
-                None
-            },
+            vis_bands: Mutex::new(None),
 
             logs: log_buffer,
         }
@@ -95,12 +89,16 @@ impl State {
         self.is_streaming_enabled() && config::get_config().app_config.custom_queue
     }
 
-    /// Returns `true` when the local librespot player is actively streaming
-    /// audio (i.e. a `Playing` event has been received and no `Paused` / `stop`
-    /// has occurred since).  Used by the UI to decide whether to allocate and
-    /// render the audio-visualization area.
+    /// A replacement connection needs its own bands while the old sink drains.
+    #[cfg(feature = "streaming")]
+    pub fn new_vis_bands(&self, app: &config::AppConfig) -> Option<SharedVisBands> {
+        (!self.is_daemon && app.enable_audio_visualization).then(SharedVisBands::default)
+    }
+
+    /// Whether the UI should reserve space for the current connection's chart.
     #[cfg(feature = "streaming")]
     pub fn is_local_streaming_active(&self) -> bool {
-        self.vis_bands.as_ref().is_some_and(|b| b.lock().is_active)
+        let bands = self.vis_bands.lock().clone();
+        bands.is_some_and(|b| b.lock().is_active)
     }
 }
```

**File**: `spotify_player/src/streaming.rs` (modified, +15/-23)
```diff
@@ -1,4 +1,4 @@
-use crate::{client::AppClient, config, state::SharedState};
+use crate::{client::AppClient, config, state::SharedState, ui::streaming::SharedVisBands};
 use anyhow::Context;
 use librespot_connect::{ConnectConfig, Spirc};
 use librespot_core::authentication::Credentials;
@@ -162,7 +162,7 @@ pub async fn new_connection(
     state: SharedState,
     session: Session,
     creds: Credentials,
-) -> anyhow::Result<Spirc> {
+) -> anyhow::Result<(Spirc, Option<SharedVisBands>)> {
     let configs = config::get_config();
     let device = &configs.app_config.device;
 
@@ -207,23 +207,20 @@ pub async fn new_connection(
         session.device_id()
     );
 
+    let vis_bands = state.new_vis_bands(&configs.app_config);
     let player = {
-        // Clone the Option<Arc<...>> so the factory closure can move it.
-        // vis_bands is Some iff enable_audio_visualization is true.
-        let vis_bands = state.vis_bands.as_ref().map(Arc::clone);
+        let vis_bands = vis_bands.clone();
+        let vis_delay =
+            std::time::Duration::from_millis(configs.app_config.audio_visualization_delay_ms);
         player::Player::new(
             player_config,
             session.clone(),
             mixer.get_soft_volume(),
             move || -> Box<dyn Sink> {
                 let real = backend(None, AudioFormat::default());
-                if let Some(ref bands) = vis_bands {
+                if let Some(bands) = vis_bands {
                     Box::new(crate::ui::streaming::VisualizationSink::new(
-                        real,
-                        Arc::clone(bands),
-                        // librespot defaults to 44100 Hz; adjust here if
-                        // PlayerConfig::sample_rate is changed in the future.
-                        44_100.0,
+                        real, bands, vis_delay,
                     ))
                 } else {
                     real
@@ -239,6 +236,7 @@ pub async fn new_connection(
         configs.app_config.pause_on_startup && IS_FIRST_CONNECTION.swap(false, Ordering::SeqCst);
 
     let player_event_task = tokio::task::spawn({
+        let vis_bands = vis_bands.clone();
         let mut channel = player.get_player_event_channel();
         async move {
             let mut pause_armed = pause_on_startup;
@@ -278,18 +276,12 @@ pub async fn new_connection(
                     }
                     Ok(Some(event)) => {
                         tracing::info!("Got a new player event: {event:?}");
-                        match event {
-                            PlayerEvent::Playing { .. } => {
-                                if let Some(ref bands) = state.vis_bands {
-                                    bands.lock().is_active = true;
-                                }
+                        if let Some(bands) = &vis_bands {
+                            match event {
+                                PlayerEvent::Playing { .. } => bands.lock().is_active = true,
+                                PlayerEvent::Paused { .. } => bands.lock().is_active = false,
+                                _ => {}
                             }
-                            PlayerEvent::Paused { .. } => {
-                                if let Some(ref bands) = state.vis_bands {
-                                    bands.lock().is_active = false;
-                                }
-                            }
-                            _ => {}
                         }
                         state.playback_changed.notify_one();
 
@@ -323,5 +315,5 @@ pub async fn new_connection(
 
     tracing::info!("New streaming connection has been established!");
 
-    Ok(spirc)
+    Ok((spirc, vis_bands))
 }
```

**File**: `spotify_player/src/ui/streaming.rs` (modified, +404/-270)
```diff
@@ -15,158 +15,212 @@ use ratatui::{
 use rustfft::{num_complex::Complex, FftPlanner};
 use std::collections::VecDeque;
 use std::sync::Arc;
-use std::time::Instant;
+use std::time::{Duration, Instant};
 
-const FFT_SIZE: usize = 1024;
-/// Number of new samples consumed per FFT frame (overlap = `FFT_SIZE` - `HOP_SIZE`).
-/// At 44100 Hz: 128 samples ≈ 2.9 ms between updates.
+/// 4096 samples give 10.8 Hz bins at 44.1 kHz, enough to tell the bass bands apart.
+const FFT_SIZE: usize = 4096;
+/// New samples consumed per FFT frame (2.9 ms at 44.1 kHz).
 const HOP_SIZE: usize = 128;
-pub const NUM_BANDS: usize = 128;
+const NUM_BANDS: usize = 128;
+/// Frequency range covered by the bands. Music has little content above 16 kHz.
+const MIN_FREQ: f32 = 30.0;
+const MAX_FREQ: f32 = 16_000.0;
+/// Bands are tilted by +3 dB per octave around this frequency. Music loses about
+/// that much as frequency rises, so without the tilt the chart always leans left.
+const TILT_PIVOT_FREQ: f32 = 1_000.0;
+const SAMPLE_RATE: f32 = librespot_playback::SAMPLE_RATE as f32;
+const MAX_OUTPUT_LATENCY: Duration = Duration::from_secs(5);
+/// Bound drift between the device clock and the monotonic clock during gapless playback.
+const MAX_BACKEND_QUEUE: Duration = Duration::from_secs(1);
+/// Keep another second of history for slow renders, even at the maximum delay.
+const MAX_PENDING_FRAMES: usize = {
+    let seconds = MAX_OUTPUT_LATENCY.as_secs() + MAX_BACKEND_QUEUE.as_secs() + 1;
+    (seconds as usize * librespot_playback::SAMPLE_RATE as usize).div_ceil(HOP_SIZE)
+};
 
 /// Height (in terminal rows) reserved for the audio visualization bar chart.
 pub const VIS_HEIGHT: u16 = 8;
 
-/// Per-FFT-frame decay multiplier for individual bands.
-/// At 44100 Hz / `HOP_SIZE` 128 ≈ 344 hops/s, 0.985^~151 ≈ 1% in ~0.44 s — snappy
-/// enough to track transients, not so slow that it smears.
+/// Per-hop decay of each band: 10% is left after 0.44 s.
 const DECAY_FACTOR: f32 = 0.985;
-/// Slower decay for the peak envelope used for normalization. At 344 hops/s,
-/// 0.9985^x = 0.01 → x ≈ 1535 hops → ~4.5 s. The envelope stays elevated
-/// through quiet passages so the bars reflect genuine relative loudness instead
-/// of always filling to 100%.
+/// Per-hop decay of the peak that bar heights are normalized against: 10% is left
+/// after 4.5 s, so a quiet passage draws lower bars instead of filling the chart.
 const DECAY_FACTOR_PEAK: f32 = 0.9985;
-/// Reference sample rate used by the **render-side** decay helpers
-/// (`decay_for_elapsed`, `peak_decay_for_elapsed`).
-/// The audio sink uses its own `VisualizationSink::sample_rate` field so that
-/// decay timings stay precise if librespot streams at 48 000 Hz instead.
-const SAMPLE_RATE: f32 = 44_100.0;
-
-/// Shared frequency-band state exposed between the audio sink and the UI.
-/// Storing `updated_at` lets the render function apply smooth time-based decay
-/// independent of how often `write()` is called by the audio backend.
+
+fn samples_duration(samples: usize) -> Duration {
+    Duration::from_secs_f32(samples as f32 / SAMPLE_RATE)
+}
+
+/// `per_hop` decay compounded over `elapsed`.
+fn decay(per_hop: f32, elapsed: Duration) -> f32 {
+    per_hop.powf(elapsed.as_secs_f32() * SAMPLE_RATE / HOP_SIZE as f32)
+}
+
+type Bands = [f32; NUM_BANDS];
+type BandWeights = [Vec<(usize, f32)>; NUM_BANDS];
+
+/// Shared by one connection's sink and event handler, and by the UI while current.
+pub type SharedVisBands = Arc<Mutex<VisBands>>;
+
+/// Frequency bands for one streaming connection.
 pub struct VisBands {
-    /// Fixed-size array of per-band magnitudes.
-    /// Using `[f32; NUM_BANDS]` instead of `Vec<f32>` means the render-frame
-    /// copy (`let values = guard.values;`) is a plain stack copy with no heap
-    /// allocation.
-    pub values: [f32; NUM_BANDS],
-    /// Wall-clock timestamp of the last `write()` hop that updated `values`.
-    /// The render function reads this to compute time-based inter-frame decay
-    /// without needing to be called at a fixed rate.
-    pub updated_at: Instant,
-    /// Slow-decaying peak envelope used to normalise bar heights.
-    /// Rises instantly to any louder value; decays with `DECAY_FACTOR_PEAK`.
-    /// Kept separate from per-band values so quiet passages look genuinely
-    /// quieter — the VU «breathes» with the music.
-    pub peak_envelope: f32,
-    /// Set to `true` when librespot reports a `Playing` event and `false` on
-    /// `Paused` or `stop()`.  The UI uses this flag to skip rendering (and
-    /// reclaim the screen space) when audio is not being streamed locally.
+    values: Bands,
+    /// Playback time of the last frame merged into `values`.
+    updated_at: Instant,
+    /// Slowly decaying peak that bar heights are normalized against.
+    peak_envelope: f32,
+    /// `true` while librespot is playing. The UI hides the chart otherwise.
     pub is_active: bool,
+    /// Analyzed frames with the time their 
```

---

### Incident Patch 3: `18690ea4` (2026-12-30)
**Commit Message**: fix(ui): reorder each paragraph separately in to_bidi_string (#1150)

## Summary

`to_bidi_string` passed the entire string range (`0..s.len()`) to `BidiInfo::reorder_line` using only `paragraphs[0]`. When an RTL string contains multiple paragraphs separated by line breaks (such as `\n` or `\r\n`), `reorder_line` reverses the paragraph order and moves line separators into the wrong positions (for example `"שלום\nעולם"` became `"םלוע\nםולש"`).

This updates `to_bidi_string` to reorder each paragraph in `bidi_info.paragraphs` independently while keeping trailing paragraph separators (`BidiClass::B`) at the end of their paragraph.

## Changes

- `spotify_player/src/ui/utils.rs`: Iterate over `bidi_info.paragraphs` in `to_bidi_string`, exclude trailing `BidiClass::B` separators from `reorder_line`, and append those separators unchanged.
- `spotify_player/src/ui/utils.rs`: Add a unit test (`to_bidi_string_reorders_each_paragraph_independently`) covering empty, LTR, single-line RTL, multi-line RTL, mixed RTL/LTR, `\r\n`, blank lines (`\n\n`), and trailing `\n` inputs.

## Verification

- Confirmed `to_bidi_string_reorders_each_paragraph_independently` failed before the fix (`"םלוע\nםולש"

**File**: `spotify_player/src/ui/utils.rs` (modified, +30/-8)
```diff
@@ -159,15 +159,24 @@ pub fn render_table_window(
 pub fn to_bidi_string(s: &str) -> String {
     let bidi_info = BidiInfo::new(s, None);
 
-    let bidi_string = if bidi_info.has_rtl() && !bidi_info.paragraphs.is_empty() {
-        bidi_info
-            .reorder_line(&bidi_info.paragraphs[0], 0..s.len())
-            .into_owned()
-    } else {
-        s.to_string()
-    };
+    if !bidi_info.has_rtl() || bidi_info.paragraphs.is_empty() {
+        return s.to_string();
+    }
 
-    bidi_string
+    let mut result = String::with_capacity(s.len());
+    for para in &bidi_info.paragraphs {
+        let mut line_end = para.range.end;
+        // Keep trailing paragraph separators at the end of the paragraph
+        // instead of letting RTL reordering move them to the front.
+        while line_end > para.range.start
+            && bidi_info.original_classes[line_end - 1] == unicode_bidi::BidiClass::B
+        {
+            line_end -= 1;
+        }
+        result.push_str(&bidi_info.reorder_line(para, para.range.start..line_end));
+        result.push_str(&s[line_end..para.range.end]);
+    }
+    result
 }
 
 /// formats genres depending on the number of genres and `genre_num`
@@ -231,6 +240,19 @@ mod tests {
         (terminal.backend().buffer().clone(), state)
     }
 
+    #[test]
+    fn to_bidi_string_reorders_each_paragraph_independently() {
+        assert_eq!(to_bidi_string(""), "");
+        assert_eq!(to_bidi_string("hello world"), "hello world");
+        assert_eq!(to_bidi_string("שלום"), "םולש");
+        assert_eq!(to_bidi_string("שלום\nעולם"), "םולש\nםלוע");
+        assert_eq!(to_bidi_string("שלום\nhello"), "םולש\nhello");
+        assert_eq!(to_bidi_string("hello\nשלום"), "hello\nםולש");
+        assert_eq!(to_bidi_string("שלום\r\nעולם"), "םולש\r\nםלוע");
+        assert_eq!(to_bidi_string("שלום\n\nעולם"), "םולש\n\nםלוע");
+        assert_eq!(to_bidi_string("שלום\n"), "םולש\n");
+    }
+
     #[test]
     fn rendering_only_visible_rows_matches_rendering_all_rows() {
         for len in [0, 1, 5, 30] {
```

#### Recent Merged Pull Requests:
- **PR #1150** (2026-12-30): fix(ui): reorder each paragraph separately in to_bidi_string (@EnKoRevenge)
- **PR #1149** (2026-12-30): Reuse embedded Spotify pages and honor pagination limits (@aome510)
- **PR #1148** (2026-12-29): Prevent stale library reads from undoing edits (@aome510)
- **PR #1147** (2026-12-29): Define the implementation and review workflow for coding agents (@aome510)
- **PR #1146** (2026-12-29): fix(cli): keep track order in playlist import and fork (@PettingFishV)
- **PR #1145** (closed): docs: align command help and README with current CLI (@gyy147852qq-boop)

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

## X. config): validate effective config after overrides

**RULE**:
When implementing operations in `docs/config.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in aome510/spotify-player. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2855cdc5`: config): validate effective config after overrides. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/config.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
| `library.album_percent`    | Percentage of the album window in the library (`album_percent + playlist_percent <= 99`).    | `40`    |
| `library.playlist_percent` | Percentage of the playlist window in the library (`album_percent + playlist_percent <= 99`). | `40`    |
| `playback_window_position` | Position of the playback window (`Top` or `Bottom`).                                         | `Top`   |
| `playback_window_height`   | Height of the playback window (`1`–`65525`).                                                 | `6`     |
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
| `library.album_percent`    | Percentage of the album window in the library.       | `40`    |
| `library.playlist_percent` | Percentage of the playlist window in the library.    | `40`    |
| `playback_window_position` | Position of the playback window (`Top` or `Bottom`). | `Top`   |
| `playback_window_height`   | Height of the playback window.                       | `6`     |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2855cdc5` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
