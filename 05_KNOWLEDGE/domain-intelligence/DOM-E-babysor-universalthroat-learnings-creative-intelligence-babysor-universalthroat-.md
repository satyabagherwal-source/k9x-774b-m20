# Domain E — Creative Intelligence: Creative Intelligence: babysor-universalthroat-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "babysor-universalthroat-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T15:09:53.313Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-babysor-universalthroat-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [babysor-universalthroat-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T15:09:53.313Z`  
> **Learning ID**: `LEARN-EVO-babysor-universalthroat-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain E (Creative Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from babysor-universalthroat-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/babysor-universalthroat-learnings.md`  
> **Source**: github ([https://github.com/babysor/UniversalThroat](https://github.com/babysor/UniversalThroat))  
> **Source Version**: `a81a427e`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T15:09:24.945Z  
> **Learning ID**: `learn-github-babysor-universalthroat`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): babysor/UniversalThroat

> **Canonical Artifact**: `07_PROJECT_LEARNING/babysor-universalthroat-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/babysor/UniversalThroat](https://github.com/babysor/UniversalThroat))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T15:09:24.817Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `babysor/UniversalThroat`
- **Description**: A voice you can play — real-time 3D physical vocal tract in Rust & WASM.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 36845 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/chimera-cli/src/compare/score.rs`
```
//! The CSD comparison as one number, and the verdict on a change.
//!
//! Each term is a song-level measure both voices have: her median H1−H2 in a song against the
//! synth's in the same song, her share of voiced frames against the synth's, and so on. A term's
//! gap is the mean over songs of |synth − singer|, divided by the spread of her own values over
//! the training songs (median absolute deviation, scaled to a standard deviation; taken from all
//! her notes, so nothing the synth does can move it). A gap within one spread is about as close
//! as two of her own songs are to each other and costs nothing; beyond that, the excess is the
//! term's cost. The score is the weighted mean of the costs: lower is better, and 0 means every
//! term is within her own variation.
//!
//! Every fifth song (en005, en010, …, in both keys) is held out. The spreads and the verdict use
//! the training songs only; the held-out songs are scored with the same spreads, as a check that
//! a change carries over to songs it was not tuned on.
//!
//! `--against <score.json>` compares the training score with an earlier run's. A change is
//! better when the score falls by at least `MARGIN`, no term's cost rises by more than
//! `TERM_SLACK`, and no guard breaks. The verdict compares like for like, note by note: each
//! song's value of each term is recomputed for both runs over the notes on which both runs give
//! it. A note that stops being measured (a stray voiced frame gone, a vibrato that no longer
//! reads as vibrato) leaves both runs alike, so it can neither lower nor raise the score; making
//! notes unmeasurable by not voicing them still costs, through the voiced share.

use super::{mean, median};
use serde_json::{Value, json};

pub const N_TERMS: usize = 13;

/// (name, weight). The weights give each group one share: spectrum, H1−H2, vibrato, voicing,
/// onsets and noise.
pub const TERMS: [(&str, f64); N_TERMS] = [
    ("level 0-.5k", 0.2),
    ("level .5-1k", 0.2),
    ("level 1-2k", 0.2),
    ("level 2-4k", 0.2),
    ("level 4-8k", 0.2),
    ("H1-H2", 1.0),
    ("vibrato share", 1.0 / 3.0),
    ("vibrato depth", 1.0 / 3.0),
    ("vibrato rate", 1.0 / 3.0),
    ("voiced share", 1.0),
    ("onset, vowel-initial", 0.5),
    ("onset, voiceless-initial", 0.5),
    ("aperiodicity", 1.0),
];

/// fewest training songs a spread is taken over
const MIN_SPREAD_SONGS: usize = 5;
/// fewest songs a gap is averaged over
const MIN_GAP_SONGS: usize = 3;
/// a change must lower the training score by this much to be better
pub const MARGIN: f64 = 0.01;
/// no term's cost may rise by more than this, whatever the score does
const TERM_SLACK: f64 = 0.25;
/// guards: largest rise in note MCD (dB) and synth pitch error (cents), largest fall in envelope
/// correlation
const MCD_SLACK: f64 = 0.1;
const PITCH_SLACK: f64 = 2.0;
const CORR_SLACK: f64 = 0.01;

/// One voice's measures on one note, in this order: the five band levels, H1−H2, long enough
/// to look for vibrato (1 or 0), vibrato depth and rate (NaN without vibrato), voiced share,
/// voice onset (NaN unless phrase-initial), aperiodicity, cents off the score.
pub const N_NOTE: usize = 13;
pub type NoteRow = [f64; N_NOTE];
const H1H2: usize = 5;
const ELIGIBLE: usize = 6;
const DEPTH: usize = 7;
const RATE: usize = 8;
const VOICED: usize = 9;
const ONSET: usize = 10;
const APER: usize = 11;
const CENTS: usize = 12;

/// What a note opens: 0 not a phrase, else a phrase on a vowel, a voiceless or a voiced consonant.
pub const PHRASE_VOWEL: u8 = 1;
pub const PHRASE_VOICELESS: u8 = 2;
pub const PHRASE_VOICED: u8 = 3;

/// Held out of tuning: every fifth song number, in both keys.
pub fn held_out(id: &str) -> bool {
    let digits: String = id.chars().filter(|c| c.is_ascii_digit()).collect();
    digits.parse::<u32>().is_ok_and(|n| n % 5 == 0)
}

/// Whether a voice's note gives term `k` a value.
fn gives(k: usize, row: &NoteRow, start: u8) -> bool {
    match k {
        6 => row[ELIGIBLE] == 1.0,
        7 | 8 => row[DEPTH].is_finite() && row[RATE].is_finite(),
        10 => start == PHRASE_VOWEL && row[ONSET].is_finite(),
        11 => start == PHRASE_VOICELESS && row[ONSET].is_finite(),
        _ => row[column(k)].is_finite(),
    }
}

fn column(k: usize) -> usize {
    match k {
        0..=4 => k,
        5 => H1H2,
        7 => DEPTH,
        8 => RATE,
        9 => VOICED,
        10 | 11 => ONSET,
        12 => APER,
        _ => unreachable!("term {k} has no single column"),
    }
}

/// A voice's value of term `k` in one song, over the notes `keep` admits (and that give it).
fn song_value(k: usize, rows: &[NoteRow], starts: &[u8], keep: &dyn Fn(usize) -> bool) -> f64 {
    let kept: Vec<usize> = (0..rows.len())
        .filter(|&i| keep(i) && gives(k, &rows[i], starts[i]))
        .collect();
    match k {
        // the share of the notes long enough for vibrato that have it
        6 => {
            if kept.is_empty() {
                f64::NAN
            } else {
                kept.iter().filter(|&&i| rows[i][DEPTH].is_finite()).count() as f64
                    / kept.len() as f64
            }
        }
        0..=4 | 9 => mean(&kept.iter().map(|&i| rows[i][column(k)]).collect::<Vec<_>>()),
        _ => median(&kept.iter().map(|&i| rows[i][column(k)]).collect::<Vec<_>>()),
    }
}

/// One song's inputs to the score: every annotated note, measured on both voices.
pub struct SongScore {
    pub id: String,
    /// per note: PHRASE_* or 0
    pub starts: Vec<u8>,
    /// per note: the planner placed its vowel on time, so it is compared
    pub aligned: Vec<bool>,
    pub singer: Vec<NoteRow>,
    pub synth: Vec<NoteRow>,
    pub dropped: u64,
    /// mean note MCD (dB) over the notes compared
    pub mcd: f64,
    pub env_corr: f64,
}

impl SongScore {
    fn misaligned(&self) -> usize {
        self.aligned.iter().filter(|a| !**a).count()
    }

    /// per term (singer, synth) over the notes compared
    fn pairs(&self) -> [(f64, f64); N_TERMS] {
        let keep = |i: usize| self.aligned[i];
        std::array::from_fn(|k| {
            (
                song_value(k, &self.singer, &self.starts, &keep),
                song_value(k, &self.synth, &self.starts, &keep),
            )
        })
    }

    /// per term, the singer's value over all her notes: the spreads are taken from these
    fn singer_all(&self) -> [f64; N_TERMS] {
        std::array::from_fn(|k| song_value(k, &self.singer, &self.starts, &|_| true))
    }

    /// the synth's median |cents| off the score over the notes compared that `keep` admits
    fn synth_pitch(&self, keep: &dyn Fn(usize) -> bool) -> f64 {
        median(
            &(0..self.synth.len())
                .filter(|&i| self.aligned[i] && keep(i))
                .map(|i| self.synth[i][CENTS].abs())
                .collect::<Vec<_>>(),
        )
    }
}

fn mad_sd(xs: &[f64]) -> f64 {
    let m = median(xs);
    1.4826 * median(&xs.iter().map(|x| (x - m).abs()).collect::<Vec<_>>())
}

/// The singer's spread of each term over these songs; NaN with too few songs or none at all.
fn spreads(train: &[&SongScore]) -> [f64; N_TERMS] {
    let all: Vec<[f64; N_TERMS]> = train.iter().map(|s| s.singer_all()).collect();
    std::array::from_fn(|k| {
        let h: Vec<f64> = all.iter().map(|v| v[k]).filter(|v| v.is_finite()).collect();
        let sd = mad_sd(&h);
        if h.len() >= MIN_SPREAD_SONGS && sd > 0.0 {
            sd
        } else {
            f64::NAN
        }
    })
}

fn r3(x: f64) -> Value {
    if x.is_finite() {
        json!((x * 1000.0).round() / 1000.0)
    } else {
        Value::Null
    }
}

fn r4(x: f64) -> Value {
    if x.is_finite() {
        json!((x * 10000.0).round() / 10000.0)
    } else {
        Value::Null
    }
}

/// A number, or null when it isn't finite (full precision: the verdict recomputes from these).
fn fin(x: f64) -> Value {
    if x.is_finite() { json!(x) } else { Value::Null }
}

/// A term's cost from its per-song gaps |synth − singer|: the mean gap in units, less one unit.
/// NaN with too few songs or no unit (`f64::max` would turn that into a cost of 0).
fn term_cost(gaps: &[f64], unit: f64) -> f64 {
    let z = if gaps.len() >= MIN_GAP_SONGS {
        mean(gaps) / unit
    } else {
        f64::NAN
    };
    if z.is_finite() {
        (z - 1.0).max(0.0)
    } else {
        f64::NAN
    }
}

/// Score and guards of a set of songs, with the spreads of the training songs; with `notes`,
/// every note's measures too, for a later verdict to compare against.
fn score_set(songs: &[&SongScore], spread: &[f64; N_TERMS], notes: bool) -> Value {
    let all_pairs: Vec<[(f64, f64); N_TERMS]> = songs.iter().map(|s| s.pairs()).collect();
    let mut terms = Vec::new();
    let (mut cost, mut weight) = (0.0, 0.0);
    for (k, (name, w)) in TERMS.iter().enumerate() {
        let pairs: Vec<(f64, f64)> = all_pairs
            .iter()
            .map(|p| p[k])
            .filter(|(h, s)| h.is_finite() && s.is_finite())
            .collect();
        let gaps: Vec<f64> = pairs.iter().map(|(h, s)| (s - h).abs()).collect();
        let gap = if gaps.len() >= MIN_GAP_SONGS {
            mean(&gaps)
        } else {
            f64::NAN
        };
        let excess = term_cost(&gaps, spread[k]);
        if excess.is_finite() {
            cost += w * excess;
            weight += w;
        }
        terms.push(json!({
            "name": name, "weight": r3(*w), "songs": pairs.len(),
            "singer": r4(median(&pairs.iter().map(|p| p.0).collect::<Vec<_>>())),
            "synth": r4(median(&pairs.iter().map(|p| p.1).collect::<Vec<_>>())),
            "gap": r4(gap), "spread": r4(spread[k]), "z": r3(gap / spread[k]), "cost": r3(excess),
        }));
    }
    let avg = |f: &dyn Fn(&SongScore) -> f64| mean(&songs.iter().map(|s| f(s)).collect::<Vec<_>>());
    let mut out = json!({
        "songs": songs.iter().map(|s| s.id.clone()).collect::<Vec<_>>(),
        "score": r3(if weight > 0.0 { 
```

### Core Architecture Module: `crates/chimera-cli/src/render.rs`
```
//! `chimera render …`: ports of `tools/render-{speech,text,song,beatbox,creature,vowels}.ts`.

use crate::js::{fixed, num, pad_end, pad_start};
use crate::{Ctx, FS, arg, body, body_mix, peak, repo_path, wav_name};
use chimera::analysis::lpc::{FormantOpts, estimate_formants};
use chimera::anatomy::human::{ArticKey, ArticPatch, BodyMix, N_ARTIC};
use chimera::analysis::pitch::{YinOpts, yin_pitch};
use chimera::control::beat_player::BeatPlayer;
use chimera::control::score::{Blended, ControlKey, Gesture, GestureScore, N_CONTROL, Targets};
use chimera::creatures::bio_cavity::BioCavityWeights;
use chimera::creatures::song::{CreatureNote, CreatureSongOpts};
use chimera::creatures::types::ParamRole;
use chimera::creatures::voice::CreatureVoice;
use chimera::creatures::{CREATURES, creature_by_id};
use chimera::math::{js_max, js_min, js_round, log10, pow};
use chimera::phonetics::beatbox::{BEAT_PRESETS, BEAT_SOUNDS, BeatStep, beat_ready, parse_beat};
use chimera::phonetics::conformer::{
    ConformerModel, EmotionProsodyConfig, ExternalProsodyOverride, ProsodyConfig,
    apply_emotion_prosody_with_anatomy, apply_external_override, apply_external_override_with_timing,
    build_cavity_text_spans, encode_english_phrases,
    encode_english_semantic_features, sample_plan_f0_frames,
};
use chimera::phonetics::english::{EnglishG2P, Phrase};
use chimera::phonetics::inventory::{Voicing, phoneme};
use chimera::phonetics::ipa::{skipped_ipa, tokenize_ipa};
use chimera::phonetics::planner::{
    PhraseInput, PlanOptions, expand, plan_phrases, plan_utterance, vowel_table,
};
use chimera::phonetics::sing::{
    LegatoFrom, NoteOnOptions, SongOptions, SungNote, midi_to_hz, plan_note_off, plan_note_on,
    plan_song,
};
use chimera::phonetics::songs::{DEMO_SONGS, DemoSong};
use chimera::phonetics::japanese::{self, is_kana};
use chimera::phonetics::mandarin::{self, MandarinLexicon, is_han};
use chimera::phonetics::syllables::{Lang, lyrics_in, lyrics_to_syllables};
use chimera::phonetics::finnish;
use chimera::phonetics::turkish;
use chimera::phonetics::{Plan, Syllable};
use chimera::voice::human_voice::{HumanVoice, SCOPE_POINTS, SourcePatch, SpokenV2Tuning, VoiceTelemetry};
use chimera::voice::profile::{Emotion, VoiceProfile};
use serde::Deserialize;
use std::borrow::Cow;
use std::io::Read;
use std::time::Instant;

/// Render `out.len()` samples in 128-sample blocks, as the tools did.
fn render_blocks(v: &mut HumanVoice, out: &mut [f32]) {
    for block in out.chunks_mut(128) {
        v.render(block);
    }
}

/// The CMU dictionary (`public/data/cmudict.txt.gz`) loaded into a G2P.
pub fn g2p() -> Result<EnglishG2P, String> {
    let path = repo_path("web/public/data/cmudict.txt.gz");
    let gz = std::fs::read(&path).map_err(|e| format!("{path}: {e}"))?;
    let mut text = String::new();
    flate2::read::GzDecoder::new(&gz[..])
        .read_to_string(&mut text)
        .map_err(|e| format!("{path}: {e}"))?;
    let mut g = EnglishG2P::new();
    g.load_dict(&text);
    let ng_path = repo_path("web/public/data/g2p-en.chgp.gz");
    if let Ok(bytes) = gunzip_bytes(&ng_path) {
        let _ = g.load_neural_g2p(&bytes);
    }
    Ok(g)
}

/// The Mandarin front end's lexicon (public/data/mandarin.txt.gz, from tools/build-mandarin.ts).
pub fn zh() -> Result<MandarinLexicon, String> {
    let path = repo_path("web/public/data/mandarin.txt.gz");
    let gz = std::fs::read(&path).map_err(|e| format!("{path}: {e}"))?;
    let mut text = String::new();
    flate2::read::GzDecoder::new(&gz[..]).read_to_string(&mut text).map_err(|e| format!("{path}: {e}"))?;
    let mut l = MandarinLexicon::new();
    l.load(&text);
    let seg = repo_path("web/public/data/nlp-zh.bin.gz");
    if let Ok(bytes) = gunzip_bytes(&seg) {
        l.load_segmenter(&bytes).map_err(|e| format!("{seg}: {e}"))?;
    }
    Ok(l)
}

fn gunzip_bytes(path: &str) -> Result<Vec<u8>, String> {
    let gz = std::fs::read(path).map_err(|e| format!("{path}: {e}"))?;
    let mut out = Vec::new();
    flate2::read::GzDecoder::new(&gz[..]).read_to_end(&mut out).map_err(|e| format!("{path}: {e}"))?;
    Ok(out)
}

/// Optional offline CHCF0002 neural prosody model (`--conformer` or `--conformer <path>`),
/// with optional `CHSM0001` neural semantic encoder (`--semantic <path>`, or auto-discovered
/// `sem-en.chsm.gz` next to `--conformer`).
/// A daemon reload must obey the same restrictions as initial load, even after unload.
struct ConformerState {
    no_cavity: bool,
    semantic: Option<std::sync::Arc<chimera::phonetics::semantic::SemanticModel>>,
    model: Option<ConformerModel>,
    plans: std::collections::HashMap<String, CachedPlan>,
}

impl ConformerState {
    fn launch(args: &[String]) -> Result<Self, String> {
        let flag_path = |flag: &str, default: &str| {
            args.iter().position(|s| s == flag).map(|pos| {
                args.get(pos + 1).filter(|p| !p.starts_with("--")).cloned()
                    .unwrap_or_else(|| repo_path(default))
            })
        };
        let mut state = Self {
            no_cavity: args.iter().any(|s| s == "--no-cavity"),
            semantic: None,
            model: None,
            plans: Default::default(),
        };
        if let Some(path) = flag_path("--semantic", "web/public/data/sem-en.chsm.gz") {
            state.semantic = Some(Self::load_semantic(&path)?);
        }
        if let Some(path) = flag_path("--conformer", "web/public/data/prosody-en.chcf.gz") {
            state.reload(&path)?;
        }
        Ok(state)
    }

    fn load_semantic(path: &str) -> Result<std::sync::Arc<chimera::phonetics::semantic::SemanticModel>, String> {
        chimera::phonetics::semantic::SemanticModel::from_bytes(&gunzip_bytes(path)?)
            .map(std::sync::Arc::new).map_err(|e| format!("{path}: {e}"))
    }

    fn reload(&mut self, path: &str) -> Result<(), String> {
        if path.is_empty() {
            self.model = None;
            self.plans.clear();
            return Ok(());
        }
        self.replace(path, &gunzip_bytes(path)?)
    }

    fn replace(&mut self, path: &str, bytes: &[u8]) -> Result<(), String> {
        let mut next = if self.no_cavity {
            ConformerModel::from_bytes_without_cavity(bytes)
        } else {
            ConformerModel::from_bytes(bytes)
        }.map_err(|e| format!("{path}: {e}"))?;
        if self.semantic.is_none() && next.prosody_sem_dim() == 72 {
            let candidate = std::path::Path::new(path).with_file_name("sem-en.chsm.gz");
            if candidate.is_file() {
                self.semantic = Some(Self::load_semantic(&candidate.to_string_lossy())?);
            }
        }
        next.set_semantic_model(self.semantic.clone());
        // The request loop owns both objects exclusively. A failed load keeps both intact.
        self.model = Some(next);
        self.plans.clear();
        Ok(())
    }
}

fn disable_flag(obj: &serde_json::Value) -> Result<bool, String> {
    obj.get("disable_cavity").map_or(Ok(false), |v| {
        v.as_bool().ok_or_else(|| "disable_cavity must be a boolean".to_string())
    })
}

fn validate_pcm(buf: &[f32], disabled: bool) -> Result<(), String> {
    if disabled && let Some(k) = buf.iter().position(|x| !x.is_finite()) {
        return Err(format!("nonfinite synthesis at sample {k}"));
    }
    Ok(())
}

fn validate_jobs(jobs: &[serde_json::Value], restricted: bool, writes_files: bool) -> Result<Vec<bool>, String> {
    let mut stems = std::collections::HashSet::new();
    jobs.iter().map(|job| {
        let stem = job.get("stem").and_then(|v| v.as_str()).unwrap_or("out");
        if writes_files && !stems.insert(std::path::PathBuf::from(format!("out/{stem}.wav"))) {
            return Err(format!("duplicate output stem {stem:?}"));
        }
        // Validate even if the launch/request restriction is already true.
        let local = disable_flag(job).map_err(|e| format!("{stem}: {e}"))?;
        Ok(restricted || local)
    }).collect()
}

/// Optional standalone cavity weights (`--cavity <path>`, e.g. `CHCR0001` or `CHCV0002..CHCV0008`),
/// overriding any cavity embedded in `--conformer`.
fn load_cavity_flag(a: &[String]) -> Result<Option<std::sync::Arc<chimera::voice::cavity::CavityWeights>>, String> {
    let Some(pos) = a.iter().position(|s| s == "--cavity") else {
        return Ok(None);
    };
    let Some(path) = a.get(pos + 1).map(|s| s.as_str()).filter(|p| !p.starts_with("--")) else {
        return Err("--cavity requires a path".into());
    };
    let bytes = if path.ends_with(".gz") {
        gunzip_bytes(path)?
    } else {
        std::fs::read(path).map_err(|e| format!("{path}: {e}"))?
    };
    chimera::voice::cavity::CavityWeights::from_bytes(&bytes).map(Some)
}

/// Optional dedicated native Mandarin `CHCV0008` acoustic cavity (`--cavity-zh <path>`, or
/// auto-discovered next to `--conformer` / `public/data/cavity-zh.chcv.gz`).
fn load_zh_cavity_flag(a: &[String]) -> Result<Option<std::sync::Arc<chimera::voice::cavity::CavityWeights>>, String> {
    if let Some(pos) = a.iter().position(|s| s == "--cavity-zh") {
        let path = match a.get(pos + 1).map(|s| s.as_str()) {
            Some(p) if !p.starts_with("--") => p.to_string(),
            _ => repo_path("web/public/data/cavity-zh.chcv.gz"),
        };
        let bytes = gunzip_bytes(&path)?;
        return chimera::voice::cavity::CavityWeights::from_bytes(&bytes).map(Some);
    }
    if let Some(pos) = a.iter().position(|s| s == "--conformer") {
        let conf_path = match a.get(pos + 1).map(|s| s.as_str()) {
            Some(p) if !p.starts_with("--") => p.to_string(),
            _ => repo_path("web/public/data/prosody-en.chcf.gz"),
        };
        if let Some(dir) = std::path::Path::new(&conf_path).parent() {
            let cand = dir.join("cavity-zh.chcv.gz");
            if cand.is_file() {
                if let Ok(bytes) = gunzip_bytes(&cand.to_string_lossy()) {
                    if let Ok(w) = chimera::voice::cavity:
```

### Core Architecture Module: `crates/chimera-plugin/src/core.rs`
```
//! The instrument on the audio thread, with no plugin-API types in it, so it can be tested
//! anywhere. [`Shared`] is everything it shares with the editor. See docs/plugin.md.
//!
//! Real time: [`Core::begin_block`], [`Core::event`], [`Core::render`], [`Core::end_block`] and
//! [`Core::reset`] don't block, allocate or free. The audio thread only `try_lock`s, and what it
//! replaces it hands back through [`Pending`] for the main thread to free.

use std::sync::Mutex;
use std::sync::atomic::{AtomicBool, AtomicI32, AtomicI64, AtomicU32, AtomicU64, Ordering};

use chimera::anatomy::human::{ArticKey, ArticPatch, BodyMix};
use chimera::control::score::{Gesture, Label};
use chimera::control::singer::{Singer, syllables_from};
use chimera::engine::{Engine, SUB_BLOCK};
use chimera::math::{exp, midi_to_hz, pow};
use chimera::phonetics::Syllable;
use chimera::phonetics::beatbox::{BEAT_PRESETS, BeatStep, parse_beat};
use chimera::phonetics::sing::LiveSyllable;
use chimera::phonetics::syllables::lyrics_to_syllables;
use chimera::voice::human_voice::{HumanVoice, SourcePatch, TELE_LABELS, VoiceTelemetry};
use serde::{Deserialize, Serialize};

use crate::close_mic::CloseMic;
use crate::g2p;
use crate::speech::{SpeechSettings, SpokenLine, plan_lines};

/// The lowest sample rate the engine is stable at (Hz): the airway gives NaN at 22.05 kHz.
pub const MIN_SAMPLE_RATE: f64 = 32000.0;
pub const DEFAULT_LYRICS: &str = "Hello there, I am a voice made of air.";
/// Notes from the on-screen keys waiting for the audio thread.
const MAX_UI_NOTES: usize = 256;
/// Pitch bend range, each way (semitones).
const BEND_RANGE: f64 = 2.0;
/// A note channel's pitch bend range in MPE, each way (semitones): the MPE default.
const MPE_BEND_RANGE: f64 = 48.0;
/// Full pressure raises the breath by this fraction of the Breath parameter.
const PRESSURE_DEPTH: f64 = 0.75;
/// How far a full slide moves the brightness from where the note started.
const SLIDE_DEPTH: f64 = 1.0;
/// A slide this soon after its note starts (s) is where the finger landed. A controller sends the
/// starting slide before the note, but clap-wrapper's VST3 layer passes on one value a block, at
/// the block's last one's time: after the note, by up to a block.
const SLIDE_LANDING: f64 = 0.05;
/// The Breath parameter's maximum (cmH2O): pressure doesn't push past it.
pub const BREATH_MAX: f32 = 22.0;
/// Pressure and brightness glide to a new value with this time constant (s), a step every this
/// many samples.
const EXPR_GLIDE: f64 = 0.012;
const EXPR_STEP: usize = 64;
/// Telemetry snapshots a second, while someone is watching (as the browser's ~60 Hz).
const TELEMETRY_RATE: f64 = 60.0;
/// A poll keeps telemetry flowing for this long (s).
const WATCH_TIME: f64 = 0.25;
/// Output samples kept for the editor's spectrum: more than a poll's worth at any sample rate.
const SCOPE_SAMPLES: usize = 16384;
/// The key that speaks at the body's natural pitch, and how far a key may move it (semitones).
const SPEECH_ROOT: f64 = 60.0;
const SPEECH_RANGE: f64 = 24.0;
/// A spoken line's time 0 comes this long after its note (s), as on the website.
const SPEECH_LEAD: f64 = 0.03;
/// What Beatbox reports as latency, and how far after its point on the timeline each hit lands (s):
/// a little more than the slowest sound's set-up (174 ms). See docs/plugin.md, "Beatbox".
pub const BEAT_LATENCY: f64 = 0.18;
/// Host notes from this one up hum, this many semitones down; below it they are pads.
const HUM_FROM: u8 = 60;
const HUM_DOWN: u8 = 24;
/// The tag of a hum held by a key (the singer's tags are positive), and how long it can last (s).
const HUM_TAG: f64 = -1.0;
const HUM_LEN: f64 = 3600.0;
const HUM: &str = "m";
/// A hit that isn't a step has no next step to last until (s), as on the website.
const BEAT_HIT_LEN: f64 = 0.18;
/// Pads pressed on the page waiting for the audio thread: more are dropped.
const MAX_UI_HITS: usize = 32;
/// [`Shared::spoken_line`]: nothing is being said.
pub const NOT_SPEAKING: i32 = -1;
/// [`Shared::spoken_line`]: the consonant chart's one-shot is being said.
pub const SAYING_PAD: i32 = -2;

/// What the MIDI keys do.
#[derive(Clone, Copy, Debug, Default, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "lowercase")]
pub enum Mode {
    /// each note sings the next syllable
    #[default]
    Sing,
    /// the keys set the pitch of the posture the user has set, and breathe it
    Play,
    /// each note says the next line
    Speak,
    /// the sequencer follows the host, and notes are pads or a hum
    Beatbox,
}

/// The sound a host note plays in Beatbox: General MIDI's drum kit on the ten mouth sounds.
pub fn drum_pad(midi: u8) -> Option<&'static str> {
    Some(match midi {
        35 | 36 => "B",
        37 => "K",
        38 => "Pf",
        39 => "!",
        40 => "^K",
        41 | 43 | 45 | 47 | 48 | 50 => "P!",
        42 | 44 | 51 | 53 | 59 => "t",
        46 => "tss",
        49 | 52 | 55 | 57 => "kch",
        _ => return None,
    })
}

/// A saved beat.
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase", default)]
pub struct BeatSettings {
    pub steps: Vec<Option<BeatStep>>,
    pub bpm: f64,
    pub swing: f64,
    /// the example it came from (none once edited)
    pub preset: Option<String>,
    /// the close-mic sound
    pub mic: bool,
    /// the sequencer follows the host's transport
    pub follow: bool,
}

impl Default for BeatSettings {
    fn default() -> Self {
        let p = &BEAT_PRESETS[0];
        BeatSettings { steps: parse_beat(p.text), bpm: p.bpm, swing: p.swing, preset: Some(p.name.to_string()), mic: true, follow: true }
    }
}

/// Who holds a key, in Beatbox: the same number means a different pitch from each.
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
enum Owner {
    Host,
    Ui,
}

/// A held key humming.
#[derive(Clone, Copy, Debug)]
struct Hum {
    owner: Owner,
    midi: u8,
    /// the pitch it sounds (MIDI)
    pitch: f64,
    accent: f64,
}

/// What a project saves besides the host parameters.
#[derive(Clone, Debug, PartialEq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase", default)]
pub struct Settings {
    pub version: u32,
    pub lyrics: String,
    pub body: BodyMix,
    pub mode: Mode,
    /// the articulators changed from neutral
    pub artic: ArticPatch,
    pub tip_free: bool,
    pub voiced: bool,
    /// the pitch set by hand, in Play mode (Hz)
    pub f0: f64,
    /// where the lyrics restart when the transport starts
    pub start_syllable: usize,
    pub speech: SpeechSettings,
    pub beat: BeatSettings,
}

impl Default for Settings {
    fn default() -> Self {
        Settings { version: 1, lyrics: DEFAULT_LYRICS.to_string(), body: BodyMix::MALE, mode: Mode::Sing, artic: ArticPatch::default(), tip_free: true, voiced: true, f0: 110.0, start_syllable: 0, speech: SpeechSettings::default(), beat: BeatSettings::default() }
    }
}

/// The host parameters' values for one block.
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct VoiceParams {
    pub vibrato: f32,
    pub vibrato_rate: f32,
    pub breath: f32,
    pub pressed: f32,
    pub bright: f32,
    pub breathy: f32,
    pub rough: f32,
    pub fry: f32,
    pub glide: f32,
    pub ring: f32,
    pub restart: bool,
    /// MIDI channels 1–15 are MPE note channels, each with its own bend and slide
    pub mpe: bool,
}

/// What the host says about the transport this block.
#[derive(Clone, Copy, Debug, Default, PartialEq)]
pub struct Transport {
    pub playing: bool,
    /// where it is (beats where the host gives them), to notice a loop or a seek
    pub position: Option<f64>,
    /// where it is in beats, and its tempo, if the host says
    pub beats: Option<f64>,
    pub tempo: Option<f64>,
    /// samples in this block
    pub samples: usize,
}

/// A host event, at the point in the block [`Core::event`] is called. Channels are 0–15.
#[derive(Clone, Copy, Debug, PartialEq)]
pub enum Event {
    /// `velocity` in MIDI units (0–127)
    NoteOn { midi: u8, velocity: f64, channel: u8 },
    NoteOff { midi: u8 },
    /// all notes off, all sound off, a choke
    AllOff,
    /// 0..1, 0.5 centred
    Bend { channel: u8, value: f32 },
    /// channel pressure, 0..1
    Pressure { channel: u8, value: f32 },
    /// poly pressure, 0..1
    KeyPressure { midi: u8, value: f32 },
    /// CC 74, 0..1
    Slide { channel: u8, value: f32 },
}

/// A note from the on-screen keys.
#[derive(Clone, Copy, Debug)]
pub struct UiNote {
    pub midi: u8,
    pub velocity: f64,
    pub on: bool,
}

/// What the editor has asked of the audio thread and it hasn't taken yet. Values merge, so a host
/// that stops processing can't make this grow; only notes queue, and they are bounded.
#[derive(Default)]
pub struct Pending {
    pub artic: ArticPatch,
    pub tip_free: Option<bool>,
    pub source: SourcePatch,
    pub hold: Option<bool>,
    pub mode: Option<Mode>,
    pub cursor: Option<usize>,
    pub speech_cursor: Option<usize>,
    /// say the next line (the Speak button)
    pub speak_next: bool,
    pub stop_speech: bool,
    pub beat_bpm: Option<f64>,
    pub beat_swing: Option<f64>,
    pub beat_playing: Option<bool>,
    pub mic: Option<bool>,
    pub follow_host: Option<bool>,
    beat_steps: Option<Vec<Option<BeatStep>>>,
    hits: Vec<BeatStep>,
    voice: Option<(Box<HumanVoice>, BodyMix)>,
    syllables: Option<Vec<LiveSyllable>>,
    speech: Option<NewSpeech>,
    pad: Option<(Vec<Gesture>, u32)>,
    notes: Vec<UiNote>,
    /// release every key the UI holds (the window closed, or notes were dropped)
    clear_ui_keys: bool,
    /// what the audio thread replaced, for the main thread to free
    retired_voice: Option<Box<HumanVoice>>,
    retired_syllables: Option<Vec<LiveSyllable>>,
    retired_speech: Option<Vec<Vec<Gesture>>>,
    retired_pad: Option<Vec<Gesture>>,
    retired_steps: Option<Vec<Option<BeatStep>>>,
    /// the rate a new voice must have (0: not active)
 
```

### Core Architecture Module: `crates/chimera-wasm/examples/render_scenarios.rs`
```
//! Render the voice scenarios of crates/chimera/tests/golden/voice.json natively, through the
//! same C ABI the browser uses, into target/native-render/<name>.f32. The wasm test
//! (tests/wasm-engine.test.ts) renders them through the wasm build and requires identical bytes.
use chimera::control::score::Gesture;
use chimera_wasm::*;
use serde_json::Value;

fn main() {
    let root = concat!(env!("CARGO_MANIFEST_DIR"), "/../..");
    let scenarios: Value = serde_json::from_str(&std::fs::read_to_string(format!("{root}/crates/chimera/tests/golden/voice.json")).unwrap()).unwrap();
    let out_dir = format!("{root}/target/native-render");
    std::fs::create_dir_all(&out_dir).unwrap();
    for s in scenarios.as_array().unwrap() {
        let name = s["name"].as_str().unwrap();
        let out = render(s);
        let bytes: Vec<u8> = out.iter().flat_map(|x| x.to_le_bytes()).collect();
        std::fs::write(format!("{out_dir}/{name}.f32"), bytes).unwrap();
        println!("{name}: {} samples", out.len());
    }
}

/// The scenario's operations through the engine ABI, one 128-frame quantum at a time.
fn render(s: &Value) -> Vec<f32> {
    let fs = s["fsOut"].as_f64().unwrap();
    let n = s["samples"].as_u64().unwrap() as usize;
    let h = engine_new(fs);
    unsafe {
        let (female, child) = match s["body"].as_str().unwrap() {
            "female" => (1.0, 0.0),
            "child" => (0.0, 1.0),
            _ => (0.0, 0.0),
        };
        if (female, child) != (0.0, 0.0) {
            engine_set_body(h, female, child);
        }
        let mut ops: Vec<&Value> = s["ops"].as_array().unwrap().iter().collect();
        ops.sort_by_key(|o| o["at"].as_u64().unwrap());
        let mut out = Vec::with_capacity(n);
        let mut oi = 0;
        while out.len() < n {
            while oi < ops.len() && ops[oi]["at"].as_u64().unwrap() as usize <= out.len() {
                apply(h, ops[oi]);
                oi += 1;
            }
            let next = if oi < ops.len() { ops[oi]["at"].as_u64().unwrap() as usize } else { usize::MAX };
            let m = 128.min(n - out.len()).min(next.max(out.len() + 1) - out.len());
            let p = engine_render(h, m);
            out.extend_from_slice(std::slice::from_raw_parts(p, m));
        }
        engine_free(h);
        out
    }
}

unsafe fn apply(h: *mut Handle, o: &Value) {
    unsafe {
        let vals = std::slice::from_raw_parts_mut(engine_values(h), 32);
        match o["op"].as_str().unwrap() {
            "gate" => engine_set_gate(h, o["level"].as_f64().unwrap()),
            "artic" => {
                vals.fill(f64::NAN);
                for (k, v) in o["values"].as_object().unwrap() {
                    let i = chimera::anatomy::human::ArticKey::from_name(k).unwrap().index();
                    vals[i] = v.as_f64().unwrap();
                }
                engine_set_artic(h, match o["tipFree"].as_bool() {
                    Some(false) => 0,
                    Some(true) => 1,
                    None => 2,
                });
            }
            "source" => {
                vals.fill(f64::NAN);
                let names = ["f0", "glide", "pressure", "breathiness", "tension", "fry", "roughness", "vibratoDepth", "vibratoRate", "drift", "voiced"];
                for (k, v) in o["values"].as_object().unwrap() {
                    let i = names.iter().position(|n| n == k).unwrap();
                    vals[i] = v.as_f64().unwrap_or_else(|| if v.as_bool().unwrap() { 1.0 } else { 0.0 });
                }
                engine_set_source(h);
            }
            "schedule" => {
                let gs: Vec<Gesture> = serde_json::from_value(o["gestures"].clone()).unwrap();
                let rec = std::slice::from_raw_parts_mut(engine_records(h), gs.len() * GESTURE_RECORD);
                for (i, g) in gs.iter().enumerate() {
                    write_gesture(g, &mut rec[i * GESTURE_RECORD..(i + 1) * GESTURE_RECORD]);
                }
                engine_schedule(h, gs.len(), o["offset"].as_f64().unwrap(), 0);
            }
            "release" => engine_release(h, o["tag"].as_f64().unwrap()),
            "cancel" => engine_stop_speech(h),
            op => panic!("{op}"),
        }
    }
}

```

### Core Architecture Module: `crates/chimera/examples/render_calls.rs`
```
//! Render each creature call in complete isolation (fresh `CreatureVoice` per call, no 1.2 s
//! test tone, no inter-call parameter bleed) plus a clean concatenated reel per creature.
//!
//! Usage: `cargo run --release -q -p chimera --example render_calls -- <outdir> [id ...]`

use chimera::creatures::{CREATURES, CreatureVoice, creature_by_id};
use std::env;
use std::fs::{self, File};
use std::io::{BufWriter, Write};
use std::path::Path;
use std::time::Instant;

const FS: f64 = 48000.0;

fn write_wav_pcm16(path: &Path, samples: &[f32], fs: u32) -> std::io::Result<()> {
    let mut w = BufWriter::new(File::create(path)?);
    let data_bytes = (samples.len() * 2) as u32;
    w.write_all(b"RIFF")?;
    w.write_all(&(36 + data_bytes).to_le_bytes())?;
    w.write_all(b"WAVEfmt ")?;
    w.write_all(&16u32.to_le_bytes())?;
    w.write_all(&1u16.to_le_bytes())?; // PCM
    w.write_all(&1u16.to_le_bytes())?; // mono
    w.write_all(&fs.to_le_bytes())?;
    w.write_all(&(fs * 2).to_le_bytes())?;
    w.write_all(&2u16.to_le_bytes())?;
    w.write_all(&16u16.to_le_bytes())?;
    w.write_all(b"data")?;
    w.write_all(&data_bytes.to_le_bytes())?;
    for &s in samples {
        let clamped = if s.is_finite() { s.clamp(-1.0, 1.0) } else { 0.0 };
        let v = (clamped * 32767.0).round() as i16;
        w.write_all(&v.to_le_bytes())?;
    }
    w.flush()
}

fn main() {
    chimera::creatures::init();
    let args: Vec<String> = env::args().skip(1).collect();
    let out_dir = args.first().map(String::as_str).unwrap_or("out/creatures_isolated");
    fs::create_dir_all(out_dir).expect("create out_dir");

    let ids: Vec<&str> = if args.len() > 1 {
        args[1..].iter().map(String::as_str).collect()
    } else {
        CREATURES.iter().map(|c| c.id).collect()
    };

    let gap = vec![0.0f32; (0.55 * FS) as usize];
    for id in ids {
        let def = creature_by_id(id).unwrap_or_else(|| panic!("unknown creature {id}"));
        let mut reel: Vec<f32> = Vec::new();
        let t0 = Instant::now();
        for (ci, call) in def.calls.iter().enumerate() {
            let mut v = CreatureVoice::new(def, FS, &[]);
            // 40 ms clean preroll so initial target smoothing never clicks
            let mut pre = vec![0.0f32; (0.04 * FS) as usize];
            v.render(&mut pre);
            v.play_call(ci, None, 1.0);
            let dur = call.keys.last().map_or(1.0, |k| k.t) + 0.45;
            let n = (dur * FS).round() as usize;
            let mut buf = vec![0.0f32; n];
            for block in buf.chunks_mut(128) {
                v.render(block);
            }
            let bad = buf.iter().filter(|x| !x.is_finite()).count();
            let peak = buf.iter().fold(0.0f64, |m, &x| m.max((x as f64).abs()));
            let rms = (buf.iter().map(|&x| (x as f64) * (x as f64)).sum::<f64>() / buf.len().max(1) as f64).sqrt();
            let rms_db = 20.0 * (rms + 1e-12).log10();
            let p = Path::new(out_dir).join(format!("{id}_{}.wav", call.id));
            write_wav_pcm16(&p, &buf, FS as u32).expect("write call wav");
            println!("{id:<10} {:<10} dur={dur:4.2}s  rms={rms_db:5.1} dB  peak={peak:.3}  bad={bad}", call.id);
            if ci > 0 {
                reel.extend_from_slice(&gap);
            }
            reel.extend_from_slice(&buf);
        }
        let reel_path = Path::new(out_dir).join(format!("{id}_reel.wav"));
        write_wav_pcm16(&reel_path, &reel, FS as u32).expect("write reel wav");
        let ms = t0.elapsed().as_secs_f64() * 1000.0;
        let rt = 100.0 * (ms / 1000.0) / (reel.len() as f64 / FS);
        println!("=> {id} reel: {:.2}s in {ms:.0} ms ({rt:.1}% RT)\n", reel.len() as f64 / FS);
    }
}


```

### Core Architecture Module: `crates/chimera/src/control/score.rs`
```
//! Gestural score (Articulatory-Phonology style). A gesture drives a subset of control keys
//! toward targets over an activation interval with smooth ramps and a blending strength.
//! At each control step, every key's target is the strength-weighted mean of the active
//! gestures' targets, blended with the performer's base value (weight 1 when nothing is active).
//! Consonant gestures use high strength on their articulators; vowel gestures are long and
//! overlapping, so the tongue body keeps moving vowel-to-vowel through consonants (coarticulation).
//!
//! Real time: a [`Gesture`] is `Copy` (its label is stored inline), the score keeps its
//! gestures in one `Vec` that is pruned in place, and blending all keys is one pass.

use crate::anatomy::human::{ArticKey, N_ARTIC};
use crate::math::{PI, acos, cos, js_max, js_min};
use serde::{Deserialize, Serialize};

/// Non-articulator control channels a gesture may drive.
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
#[repr(u8)]
pub enum SourceKey {
    /// extra glottal abduction (cm², body-scaled at use)
    Abduction,
    /// forced glottal closure 0..1 (glottal stop, ejectives)
    Closure,
    /// breath pressure multiplier (0 = no breath, 1 = performer's pressure, <0 = ingressive)
    Breath,
    /// pitch in Hz (absolute)
    F0,
    /// vibrato depth (cents): singers let it bloom a few hundred ms into a held note
    Vibrato,
}

pub const N_SOURCE: usize = 5;
/// Articulators then source channels.
pub const N_CONTROL: usize = N_ARTIC + N_SOURCE;

/// A control key: an articulator or a source channel, as one index 0..N_CONTROL.
#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
pub enum ControlKey {
    Artic(ArticKey),
    Source(SourceKey),
}

pub const SOURCE_NAMES: [&str; N_SOURCE] = ["abduction", "closure", "breath", "f0", "vibrato"];

impl ControlKey {
    pub const ABDUCTION: ControlKey = ControlKey::Source(SourceKey::Abduction);
    pub const CLOSURE: ControlKey = ControlKey::Source(SourceKey::Closure);
    pub const BREATH: ControlKey = ControlKey::Source(SourceKey::Breath);
    pub const F0: ControlKey = ControlKey::Source(SourceKey::F0);
    pub const VIBRATO: ControlKey = ControlKey::Source(SourceKey::Vibrato);

    #[inline]
    pub fn index(self) -> usize {
        match self {
            ControlKey::Artic(k) => k.index(),
            ControlKey::Source(s) => N_ARTIC + s as usize,
        }
    }
    pub fn from_index(i: usize) -> ControlKey {
        if i < N_ARTIC {
            ControlKey::Artic(ArticKey::ALL[i])
        } else {
            ControlKey::Source([SourceKey::Abduction, SourceKey::Closure, SourceKey::Breath, SourceKey::F0, SourceKey::Vibrato][i - N_ARTIC])
        }
    }
    pub fn name(self) -> &'static str {
        match self {
            ControlKey::Artic(k) => k.name(),
            ControlKey::Source(s) => SOURCE_NAMES[s as usize],
        }
    }
    pub fn from_name(s: &str) -> Option<ControlKey> {
        if let Some(k) = ArticKey::from_name(s) {
            return Some(ControlKey::Artic(k));
        }
        SOURCE_NAMES.iter().position(|n| *n == s).map(|i| ControlKey::from_index(N_ARTIC + i))
    }
}

impl From<ArticKey> for ControlKey {
    fn from(k: ArticKey) -> Self {
        ControlKey::Artic(k)
    }
}

/// `Partial<Record<ControlKey, number>>`: NaN marks an absent key.
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct Targets(pub [f64; N_CONTROL]);

impl Default for Targets {
    fn default() -> Self {
        Targets([f64::NAN; N_CONTROL])
    }
}

impl Targets {
    #[inline]
    pub fn get(&self, k: impl Into<ControlKey>) -> Option<f64> {
        let x = self.0[k.into().index()];
        if x.is_nan() { None } else { Some(x) }
    }
    #[inline]
    pub fn set(&mut self, k: impl Into<ControlKey>, x: f64) -> &mut Self {
        self.0[k.into().index()] = x;
        self
    }
    pub fn with(mut self, k: impl Into<ControlKey>, x: f64) -> Self {
        self.0[k.into().index()] = x;
        self
    }
    pub fn has(&self, k: impl Into<ControlKey>) -> bool {
        !self.0[k.into().index()].is_nan()
    }
    pub fn remove(&mut self, k: impl Into<ControlKey>) {
        self.0[k.into().index()] = f64::NAN;
    }
    pub fn iter(&self) -> impl Iterator<Item = (ControlKey, f64)> + '_ {
        self.0.iter().enumerate().filter(|(_, x)| !x.is_nan()).map(|(i, x)| (ControlKey::from_index(i), *x))
    }
    pub fn is_empty(&self) -> bool {
        self.0.iter().all(|x| x.is_nan())
    }
}

impl Serialize for Targets {
    fn serialize<S: serde::Serializer>(&self, s: S) -> Result<S::Ok, S::Error> {
        use serde::ser::SerializeMap;
        let mut m = s.serialize_map(None)?;
        for (k, x) in self.iter() {
            m.serialize_entry(k.name(), &x)?;
        }
        m.end()
    }
}

impl<'de> Deserialize<'de> for Targets {
    fn deserialize<D: serde::Deserializer<'de>>(d: D) -> Result<Self, D::Error> {
        let m: std::collections::BTreeMap<String, f64> = Deserialize::deserialize(d)?;
        let mut t = Targets::default();
        for (k, x) in m {
            if let Some(key) = ControlKey::from_name(&k) {
                t.set(key, x);
            }
        }
        Ok(t)
    }
}

/// A short label stored inline (UTF-8, at most 24 bytes, cut at a character boundary).
#[derive(Clone, Copy, PartialEq, Eq, Hash, Default)]
pub struct Label {
    len: u8,
    bytes: [u8; Label::CAP],
}

impl Label {
    pub const CAP: usize = 24;
    pub fn new(s: &str) -> Label {
        let mut n = s.len().min(Self::CAP);
        while !s.is_char_boundary(n) {
            n -= 1;
        }
        let mut bytes = [0u8; Self::CAP];
        bytes[..n].copy_from_slice(&s.as_bytes()[..n]);
        Label { len: n as u8, bytes }
    }
    pub fn from_bytes(b: &[u8]) -> Label {
        Label::new(core::str::from_utf8(b).unwrap_or(""))
    }
    pub fn as_str(&self) -> &str {
        core::str::from_utf8(&self.bytes[..self.len as usize]).unwrap_or("")
    }
    pub fn as_bytes(&self) -> &[u8] {
        &self.bytes[..self.len as usize]
    }
    pub fn is_empty(&self) -> bool {
        self.len == 0
    }
}

impl core::fmt::Debug for Label {
    fn fmt(&self, f: &mut core::fmt::Formatter<'_>) -> core::fmt::Result {
        write!(f, "{:?}", self.as_str())
    }
}

impl From<&str> for Label {
    fn from(s: &str) -> Self {
        Label::new(s)
    }
}

impl Serialize for Label {
    fn serialize<S: serde::Serializer>(&self, s: S) -> Result<S::Ok, S::Error> {
        s.serialize_str(self.as_str())
    }
}

impl<'de> Deserialize<'de> for Label {
    fn deserialize<D: serde::Deserializer<'de>>(d: D) -> Result<Self, D::Error> {
        let s: String = Deserialize::deserialize(d)?;
        Ok(Label::new(&s))
    }
}

#[derive(Clone, Copy, Debug, PartialEq, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct Gesture {
    pub t0: f64,
    pub t1: f64,
    pub ramp_in: f64,
    pub ramp_out: f64,
    pub strength: f64,
    pub targets: Targets,
    /// articulator speed multiplier while active and during `release_hold` seconds after t1
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub speed: Option<f64>,
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub release_hold: Option<f64>,
    /// label for visualisation (phoneme / gesture name)
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub label: Option<Label>,
    /// open-ended gestures (a sung note held until its key is released) end via release(tag)
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub tag: Option<f64>,
}

impl Gesture {
    pub fn new(t0: f64, t1: f64, ramp_in: f64, ramp_out: f64, strength: f64, targets: Targets) -> Gesture {
        Gesture { t0, t1, ramp_in, ramp_out, strength, targets, speed: None, release_hold: None, label: None, tag: None }
    }
    pub fn label(mut self, l: &str) -> Self {
        self.label = Some(Label::new(l));
        self
    }
    pub fn speed(mut self, s: f64) -> Self {
        self.speed = Some(s);
        self
    }
    pub fn release_hold(mut self, s: f64) -> Self {
        self.release_hold = Some(s);
        self
    }
    pub fn tag(mut self, t: f64) -> Self {
        self.tag = Some(t);
        self
    }
    /// The end of everything this gesture does (ramp-out and release hold included).
    #[inline]
    pub fn end(&self) -> f64 {
        self.t1 + self.ramp_out + self.release_hold.unwrap_or(0.0)
    }
    pub fn label_str(&self) -> &str {
        self.label.as_ref().map_or("", |l| l.as_str())
    }
}

#[derive(Clone, Copy, Debug, PartialEq)]
pub struct Blended {
    pub value: f64,
    /// total active weight (0 = no gesture controls this key)
    pub weight: f64,
    pub speed: f64,
}

impl Default for Blended {
    fn default() -> Self {
        Blended { value: 0.0, weight: 0.0, speed: 1.0 }
    }
}

/// Smooth activation 0..1..0 with cosine ramps.
#[inline]
pub fn activation(g: &Gesture, t: f64) -> f64 {
    if t <= g.t0 - g.ramp_in || t >= g.t1 + g.ramp_out {
        return 0.0;
    }
    if t < g.t0 {
        let u = (t - (g.t0 - g.ramp_in)) / js_max(1e-6, g.ramp_in);
        return 0.5 - 0.5 * cos(PI * u);
    }
    if t > g.t1 {
        let u = (t - g.t1) / js_max(1e-6, g.ramp_out);
        return 0.5 + 0.5 * cos(PI * u);
    }
    1.0
}

#[derive(Clone, Debug)]
pub struct GestureScore {
    gestures: Vec<Gesture>,
    /// end time of the latest gesture (s)
    pub end: f64,
    /// gestures refused because the score was full
    pub dropped: u64,
}

impl Default for GestureScore {
    fn default() -> Self {
        Self::new()
    }
}

impl GestureScore {
    /// Fixed capacity: the score never reallocates. Gestures added past it are dropped (and counted).
    pub const CAPACITY: usize = 16384;

    pub fn new() -> Self {
        GestureScore { gestures: Vec::with_capacity(Self::CAPACITY), end: 0.0, dropped: 0 }
    }

    pub fn add(&mut self, g: Gesture) {
        if self.gestures.len() >= Self::CAPACIT
```

### Core Architecture Module: `crates/chimera/src/engine.rs`
```
//! The instrument: one human voice (any body), the creatures, and the beatbox sequencer, driven by
//! commands. This is what the browser's AudioWorklet runs and what a DAW wraps as a source module.
//!
//! Contract (see docs/rust-engine.md):
//! - Commands take effect at once, between `render` calls. A host that needs sample accuracy
//!   splits its block at the event.
//! - `render` advances in 128-sample sub-blocks on an absolute sample count. The sequencer ticks at
//!   each sub-block boundary, so the output does not depend on the host's block size.
//! - Rendering, gestures, releases, artic/source/gate changes and beat edits allocate nothing once
//!   warm. A body or creature switch builds a new airway network (it allocates).

use crate::anatomy::human::{ArticPatch, BodyMix, BodyName};
use crate::control::beat_player::BeatPlayer;
use crate::control::score::{Gesture, GestureScore};
use crate::creatures::bio_cavity::BioCavityWeights;
use crate::creatures::clone::CreatureBodyProfile;
use crate::creatures::song::{CreatureNote, CreatureSongOpts};
use crate::creatures::types::{CallPlan, CreatureDef};
use crate::creatures::voice::{CreatureTelemetry, CreatureVoice};
use crate::phonetics::beatbox::{BeatStep, MAX_SOUND_GESTURES};
use crate::voice::cavity::CavityWeights;
use crate::voice::human_voice::{HumanVoice, SourcePatch, SpeechTuningPatch, VoiceTelemetry, oversample_for};
use crate::voice::profile::{Emotion, VoiceProfile};
use std::sync::Arc;

/// Samples per sub-block: the browser's render quantum, kept for every host.
pub const SUB_BLOCK: usize = 128;
/// Gestures taken from one schedule command (as the TypeScript worklet did).
pub const MAX_SCHEDULE: usize = 4000;

/// Default pitch per body (Hz): the presets', blended geometrically in between.
pub fn default_f0(body: impl Into<BodyMix>) -> f64 {
    let body = body.into();
    let f = |b: BodyName| match b {
        BodyName::Male => 110.0,
        BodyName::Female => 205.0,
        BodyName::Child => 260.0,
    };
    match body.preset() {
        Some(b) => f(b),
        None => crate::math::exp(body.blend(|b| crate::math::ln(f(b)))),
    }
}

/// Identity of the voice the engine is playing (the browser's "ready" message).
#[derive(Clone, Copy, Debug, PartialEq)]
pub struct VoiceInfo {
    pub body: BodyMix,
    pub n_ph: usize,
    pub n_or: usize,
}

pub struct Engine {
    pub sample_rate: f64,
    body: BodyMix,
    voice: HumanVoice,
    /// the performer's breath (the voice's own gate also follows the score)
    gate_level: f64,
    /// samples rendered so far (sub-block phase)
    pos: u64,
    scratch: Vec<Gesture>,
    beat: BeatPlayer,
    /// a creature playing instead of the human voice (whose clock then stands still)
    creature: Option<CreatureVoice>,
    /// optional spoken-English causal WOLA acoustic cavity weights (carried across body switches)
    cavity_weights: Option<Arc<CavityWeights>>,
    /// optional `CHCL0003` CJK LoRA acoustic cavity adapter weights (carried across body switches)
    cjk_lora_weights: Option<Arc<crate::voice::cavity::ChclWeights>>,
    /// optional dedicated native Mandarin `CHCV0008` cavity weights (carried across body switches)
    zh_cavity_weights: Option<Arc<CavityWeights>>,
    /// optional dedicated native Japanese `CHCV0008` cavity weights (carried across body switches)
    ja_cavity_weights: Option<Arc<CavityWeights>>,
    /// active cavity language (`0` = English bit-identical, `1` = Mandarin, `2` = Japanese)
    cavity_lang: u8,
    /// fast bypass switch for `cavity_weights` (default `true`; carried across body switches)
    cavity_enabled: bool,
    /// optional `CHBC0001`/`CHBC0002` 8-species streaming Bio-Cavity weights (carried across creature switches)
    bio_cavity_weights: Option<Arc<BioCavityWeights>>,
    bio_cavity_enabled: bool,
}

impl Engine {
    pub fn new(sample_rate: f64) -> Engine {
        crate::init();
        let body = BodyMix::MALE;
        Engine { sample_rate, body, voice: Self::make_voice(sample_rate, body), gate_level: 0.0, pos: 0, scratch: Vec::with_capacity(MAX_SCHEDULE), beat: BeatPlayer::new(), creature: None, cavity_weights: None, cjk_lora_weights: None, zh_cavity_weights: None, ja_cavity_weights: None, cavity_lang: 0, cavity_enabled: true, bio_cavity_weights: None, bio_cavity_enabled: true }
    }

    fn make_voice(fs: f64, body: BodyMix) -> HumanVoice {
        let mut v = HumanVoice::new(fs, body.body(), oversample_for(fs));
        v.set_source(&SourcePatch::f0(default_f0(body)));
        v
    }

    pub fn info(&self) -> VoiceInfo {
        VoiceInfo { body: self.body, n_ph: self.voice.airway.n_ph, n_or: self.voice.airway.n_or }
    }

    pub fn voice(&self) -> &HumanVoice {
        &self.voice
    }

    pub fn voice_mut(&mut self) -> &mut HumanVoice {
        &mut self.voice
    }

    /// Switch the human body. The performer's settings carry over: source (pitch reset to the
    /// new body's default), posture, breath. Allocates (a new airway network).
    pub fn set_body(&mut self, body: impl Into<BodyMix>) -> VoiceInfo {
        let body: BodyMix = body.into();
        let mut next = Self::make_voice(self.sample_rate, BodyMix::new(body.female, body.child));
        next.set_cavity_enabled(self.cavity_enabled);
        next.set_cavity_lang(self.cavity_lang);
        if let Some(l) = self.cjk_lora_weights.clone() {
            next.set_cjk_lora_weights(Some(l));
        }
        if let Some(z) = self.zh_cavity_weights.clone() {
            next.set_zh_cavity_weights(Some(z));
        }
        if let Some(j) = self.ja_cavity_weights.clone() {
            next.set_ja_cavity_weights(Some(j));
        }
        if let Some(w) = self.cavity_weights.clone() {
            next.set_cavity_weights(Some(w));
        }
        self.install_voice(&mut next, body)
    }

    /// Load or clear spoken-English causal WOLA acoustic cavity weights on the live human voice.
    pub fn set_cavity_weights(&mut self, weights: Option<Arc<CavityWeights>>) {
        self.cavity_weights = weights.clone();
        self.voice.set_cavity_weights(weights);
    }

    /// Enable or bypass the loaded acoustic cavity without dropping weights.
    pub fn set_cavity_enabled(&mut self, on: bool) {
        self.cavity_enabled = on;
        self.voice.set_cavity_enabled(on);
    }

    /// Attach or clear optional `CHCL0003` CJK LoRA acoustic cavity adapter weights.
    pub fn set_cjk_lora_weights(&mut self, lora: Option<Arc<crate::voice::cavity::ChclWeights>>) {
        self.cjk_lora_weights = lora.clone();
        self.voice.set_cjk_lora_weights(lora);
    }

    /// Attach or clear optional dedicated native Mandarin `CHCV0008` acoustic cavity weights.
    pub fn set_zh_cavity_weights(&mut self, zh: Option<Arc<CavityWeights>>) {
        self.zh_cavity_weights = zh.clone();
        self.voice.set_zh_cavity_weights(zh);
    }

    /// Attach or clear optional dedicated native Japanese `CHCV0008` acoustic cavity weights.
    pub fn set_ja_cavity_weights(&mut self, ja: Option<Arc<CavityWeights>>) {
        self.ja_cavity_weights = ja.clone();
        self.voice.set_ja_cavity_weights(ja);
    }

    /// Select active cavity language (`0` = English bit-identical, `1` = Mandarin, `2` = Japanese).
    pub fn set_cavity_lang(&mut self, lang: u8) {
        self.cavity_lang = lang.min(2);
        self.voice.set_cavity_lang(self.cavity_lang);
    }

    /// A voice ready for [`Engine::install_voice`] on an audio thread. Allocates, so build it
    /// elsewhere. It has rendered a moment of silence, because a voice's first control step sizes
    /// some of its buffers.
    pub fn prepare_voice(sample_rate: f64, body: impl Into<BodyMix>) -> Box<HumanVoice> {
        let body: BodyMix = body.into();
        let mut voice = Box::new(Self::make_voice(sample_rate, BodyMix::new(body.female, body.child)));
        voice.render(&mut [0.0; SUB_BLOCK]);
        voice
    }

    /// Switch to a voice built for this `body` and sample rate, as [`Engine::set_body`] does.
    /// Allocates and frees nothing: `voice` holds the old voice afterwards, for the caller to free
    /// where it may.
    pub fn install_voice(&mut self, voice: &mut HumanVoice, body: impl Into<BodyMix>) -> VoiceInfo {
        let body: BodyMix = body.into();
        let body = BodyMix::new(body.female, body.child);
        core::mem::swap(&mut self.voice, voice);
        let prev = voice;
        self.body = body;
        let mut src = SourcePatch::from_source(&prev.source);
        src.f0 = Some(default_f0(body));
        self.voice.set_source(&src);
        let mut target = ArticPatch::default();
        for (k, x) in prev.artic.target.to_array().iter().enumerate() {
            target.values[k] = Some(*x);
        }
        self.voice.set_articulation(&target, Some(prev.artic.tip_free));
        // the performer's breath, not the voice's (which includes breath from the score)
        self.voice.set_gate(self.gate_level);
        self.voice.bend = prev.bend;
        // the new voice's clock starts at zero: keep the beat's phase across the switch, and
        // queue again the hits the old voice's score was holding (built for the new body)
        self.beat.body = body;
        self.beat.rebase(self.voice.clock - prev.clock);
        self.beat.rewind(self.voice.clock);
        self.info()
    }

    pub fn set_artic(&mut self, values: &ArticPatch, tip_free: Option<bool>) {
        self.voice.set_articulation(values, tip_free);
    }

    pub fn set_source(&mut self, values: &SourcePatch) {
        self.voice.set_source(values);
    }

    /// Spoken-English voice profile on the live human voice, or the constructor defaults.
    /// See [`HumanVoice::set_spoken_english`].
    pub fn set_spoken_english(&mut self, on: bool) {
        self.voice.set_spoken_english(on);
    }

    /// Apply live spoken-English tuning overrides without allocating.
    pub fn set_speech_tuning(&mut self, values: &SpeechTuningPatch) {
        self.voice.set_sp
```

### Core Architecture Module: `crates/chimera/src/util/optimize.rs`
```
//! Nelder–Mead simplex minimiser with box bounds (clamped).

use crate::analysis::lpc::num_order;
use crate::math::{js_max, js_min};

/// Options of [`nelder_mead`]; `None` takes the default noted on each field.
#[derive(Clone, Debug, Default)]
pub struct NelderMeadOpts {
    /// initial simplex step per coordinate (default 0.1·|x0| or 0.05 near zero)
    pub step: Option<Vec<f64>>,
    /// lower bounds (default −∞)
    pub lo: Option<Vec<f64>>,
    /// upper bounds (default +∞)
    pub hi: Option<Vec<f64>>,
    /// default 400·n
    pub max_iter: Option<usize>,
    /// relative spread of the simplex values at which to stop (default 1e-7)
    pub tol: Option<f64>,
}

#[derive(Clone, Debug, PartialEq)]
pub struct NelderMeadResult {
    pub x: Vec<f64>,
    pub fx: f64,
    pub iters: usize,
}

/// Nelder–Mead simplex minimiser with box bounds (clamped).
pub fn nelder_mead(mut f: impl FnMut(&[f64]) -> f64, x0: &[f64], opts: NelderMeadOpts) -> NelderMeadResult {
    let n = x0.len();
    let lo = opts.lo.unwrap_or_else(|| vec![f64::NEG_INFINITY; n]);
    let hi = opts.hi.unwrap_or_else(|| vec![f64::INFINITY; n]);
    let clamp_x = |x: Vec<f64>| -> Vec<f64> { x.iter().enumerate().map(|(i, &v)| js_min(hi[i], js_max(lo[i], v))).collect() };
    let step = opts.step.unwrap_or_else(|| x0.iter().map(|v| if v.abs() > 1e-3 { 0.1 * v.abs() } else { 0.05 }).collect());
    let max_iter = opts.max_iter.unwrap_or(400 * n);
    let tol = opts.tol.unwrap_or(1e-7);
    let mut simplex: Vec<Vec<f64>> = vec![clamp_x(x0.to_vec())];
    for i in 0..n {
        let mut p = x0.to_vec();
        p[i] += step[i];
        simplex.push(clamp_x(p));
    }
    let mut values: Vec<f64> = simplex.iter().map(|x| f(x)).collect();
    let mut it = 0;
    while it < max_iter {
        // stable sort by value, as `sort((a, b) => values[a] - values[b])`
        let mut idx: Vec<usize> = (0..values.len()).collect();
        idx.sort_by(|&a, &b| num_order(values[a], values[b]));
        simplex = idx.iter().map(|&i| simplex[i].clone()).collect();
        values = idx.iter().map(|&i| values[i]).collect();
        if (values[n] - values[0]).abs() < tol * (values[0].abs() + 1e-12) {
            break;
        }
        let mut centroid = vec![0.0; n];
        for s in &simplex[..n] {
            for j in 0..n {
                centroid[j] += s[j] / n as f64;
            }
        }
        let worst = simplex[n].clone();
        let xr = clamp_x(centroid.iter().enumerate().map(|(j, &c)| c + (c - worst[j])).collect());
        let fr = f(&xr);
        if fr < values[0] {
            let xe = clamp_x(centroid.iter().enumerate().map(|(j, &c)| c + 2.0 * (c - worst[j])).collect());
            let fe = f(&xe);
            if fe < fr {
                simplex[n] = xe;
                values[n] = fe;
            } else {
                simplex[n] = xr;
                values[n] = fr;
            }
        } else if fr < values[n - 1] {
            simplex[n] = xr;
            values[n] = fr;
        } else {
            let xc = clamp_x(centroid.iter().enumerate().map(|(j, &c)| c + 0.5 * (worst[j] - c)).collect());
            let fc = f(&xc);
            if fc < values[n] {
                simplex[n] = xc;
                values[n] = fc;
            } else {
                for i in 1..=n {
                    let s0 = &simplex[0];
                    let shrunk = clamp_x(simplex[i].iter().enumerate().map(|(j, &v)| s0[j] + 0.5 * (v - s0[j])).collect());
                    simplex[i] = shrunk;
                    values[i] = f(&simplex[i]);
                }
            }
        }
        it += 1;
    }
    let mut best = 0;
    for i in 1..=n {
        if values[i] < values[best] {
            best = i;
        }
    }
    NelderMeadResult { x: simplex[best].clone(), fx: values[best], iters: it }
}

```

### Core Architecture Module: `crates/chimera/src/voice/unified36/render.rs`
```
/// Per-stream inputs. CTRL and SPEC have independent clocks. The number
/// of ticks is exactly the number of WHITE rows.
pub struct Inputs<'a> {
    pub ctrl: &'a [[R; CTRL]],
    pub fixed: &'a Fixed,
    pub glot_params: &'a [R; 25],
    pub spec: &'a [[R; SPEC]],
    pub white: &'a [[R; 5]],
    pub hop: usize,
}

/// Advance from rest into caller-owned buffers. No heap allocation.
pub fn forward(input: &Inputs<'_>, q: &mut [R], ag: &mut [R]) -> Result<(), &'static str> {
    let n = input.white.len();
    if n == 0
        || !matches!(input.hop, 1 | 128 | 480)
        || input.ctrl.len() != n.div_ceil(input.hop)
        || input.spec.len() != n.div_ceil(128)
        || q.len() != n
        || ag.len() != n
    {
        return Err("inconsistent clocks or buffer sizes");
    }
    for sp in input.spec {
        if !matches!(sp[11], 0. | 1. | 2.) {
            return Err("invalid jet count");
        }
        if sp[11] != 0.
            && (sp[13] <= 0.
                || sp[3..9]
                    .iter()
                    .any(|x| x.fract() != 0. || !(0.0..36.).contains(x))
                || sp[3] < 1.)
        {
            return Err("invalid active jet site, destination or gap");
        }
    }
    if input
        .ctrl
        .iter()
        .any(|x| x[108] <= 0. || x[109] <= 0. || x[113] <= 0. || x[130] <= 0.)
    {
        return Err("nonpositive length, fundamental or period scale");
    }
    let mut tract = acoustic::Tract::new(input.fixed);
    for t in 0..n {
        (q[t], ag[t]) = tract.tick(t, input)?;
    }
    Ok(())
}

// Coupled real/imaginary pole states realize the same biquad without
// subtracting near-equal unit coefficients in f32. Like Plan B, form
// the impulse-response coefficients in double before casting to R.
fn biquad(x: &mut [R], coeff: [f64; 5]) {
    let [b0, b1, b2, a1, a2] = coeff;
    let h1 = b1 - a1 * b0;
    let mut s = 0.;
    if a2 == 0. {
        for u in x {
            let input = *u;
            *u = b0 as R * input + s;
            s = h1 as R * input - a1 as R * s;
        }
        return;
    }
    let re = -0.5 * a1;
    let im = (a2 - re * re).sqrt();
    let g = -(b2 - a2 * b0 + re * h1) / im;
    let (re, im) = (re as R, im as R);
    let mut t = 0.;
    for u in x {
        let input = *u;
        *u = b0 as R * input + s;
        (s, t) = (
            re * s - im * t + h1 as R * input,
            im * s + re * t + g as R * input,
        );
    }
}

fn peak_limit(audio: &mut [R]) {
    let (mut peak, mut hold) = (0., 0);
    for x in audio {
        if x.abs() >= peak {
            peak = x.abs();
            hold = 1200;
        } else if hold != 0 {
            hold -= 1;
        } else {
            peak *= propagation::RELEASE as R;
        }
        if peak > 0.75 {
            *x *= 0.75 / peak;
        }
    }
}

/// Causal 49-tap FIR, odd phase decimation, Rust spoken gain, DC block,
/// five propagation sections, filtered room reflections, peak limiter.
pub fn radiate_and_propagate_48k(q: &[R], prop: &[R; 9], spoken_level: R) -> Vec<R> {
    radiate_and_propagate_48k_f64(q, prop.map(|v| v as f64), spoken_level)
}

pub fn radiate_and_propagate_48k_f64(q: &[R], p: [f64; 9], spoken_level: R) -> Vec<R> {
    assert!(!q.is_empty() && q.len() % 2 == 0);
    let mut diff = vec![0.; 48 + q.len()];
    let mut prev = 0.;
    for (v, &x) in diff[48..].iter_mut().zip(q) {
        *v = x - prev;
        prev = x;
    }
    let mut taps = propagation::fir().map(|v| v as R);
    taps.reverse();
    let gain = 0.0528 * spoken_level;
    let mut y = Vec::with_capacity(q.len() / 2);
    let (mut dc, mut last) = (0., 0.);
    for w in diff[1..].windows(49).step_by(2) {
        let x = w.iter().zip(&taps).map(|(a, b)| a * b).sum::<R>() * gain;
        dc = x - last + propagation::DC as R * dc;
        last = x;
        y.push(dc);
    }
    let rows = propagation::biquads(p);
    for &row in &rows[..5] {
        biquad(&mut y, row);
    }
    let mut echo = vec![0.; y.len()];
    for (delay, h) in propagation::reflections(p) {
        if delay < echo.len() {
            for (out, v) in echo[delay..].iter_mut().zip(&y) {
                *out += h as R * v;
            }
        }
    }
    biquad(&mut echo, rows[5]);
    for (v, wet) in y.iter_mut().zip(echo) {
        *v += wet;
    }
    peak_limit(&mut y);
    y
}

#[derive(Clone, Copy)]
struct StreamBiquad {
    b0: R,
    h1: R,
    a1: R,
    re: R,
    im: R,
    g: R,
    first_order: bool,
    s: R,
    t: R,
}

impl StreamBiquad {
    fn new(coeff: [f64; 5]) -> Self {
        let [b0, b1, b2, a1, a2] = coeff;
        let h1 = b1 - a1 * b0;
        if a2 == 0. {
            Self {
                b0: b0 as R,
                h1: h1 as R,
                a1: a1 as R,
                re: 0.,
                im: 0.,
                g: 0.,
                first_order: true,
                s: 0.,
                t: 0.,
            }
        } else {
            let re = -0.5 * a1;
            let im = (a2 - re * re).sqrt();
            let g = -(b2 - a2 * b0 + re * h1) / im;
            Self {
                b0: b0 as R,
                h1: h1 as R,
                a1: a1 as R,
                re: re as R,
                im: im as R,
                g: g as R,
                first_order: false,
                s: 0.,
                t: 0.,
            }
        }
    }

    #[inline(always)]
    fn step(&mut self, input: R) -> R {
        let out = self.b0 * input + self.s;
        if self.first_order {
            self.s = self.h1 * input - self.a1 * self.s;
        } else {
            let s = self.re * self.s - self.im * self.t + self.h1 * input;
            let t = self.im * self.s + self.re * self.t + self.g * input;
            self.s = s;
            self.t = t;
        }
        out
    }
}

/// Exact causal streaming equivalent of [`radiate_and_propagate_48k_f64`] (zero heap allocation per sample).
pub struct StreamRadiator {
    prev_q: R,
    fir_buf: [R; 49],
    fir_pos: usize,
    taps: [R; 49],
    gain: R,
    dc: R,
    dc_last: R,
    biquads: [StreamBiquad; 5],
    wet_lp: StreamBiquad,
    reflections: Vec<(usize, R)>,
    delay_buf: Vec<R>,
    delay_pos: usize,
    peak: R,
    hold: usize,
}

impl StreamRadiator {
    pub fn new(p: [f64; 9], spoken_level: R) -> Self {
        let mut taps = propagation::fir().map(|v| v as R);
        taps.reverse();
        let rows = propagation::biquads(p);
        let reflections: Vec<(usize, R)> = propagation::reflections(p)
            .into_iter()
            .map(|(d, h)| (d, h as R))
            .collect();
        Self {
            prev_q: 0.,
            fir_buf: [0.; 49],
            fir_pos: 0,
            taps,
            gain: 0.0528 * spoken_level,
            dc: 0.,
            dc_last: 0.,
            biquads: [
                StreamBiquad::new(rows[0]),
                StreamBiquad::new(rows[1]),
                StreamBiquad::new(rows[2]),
                StreamBiquad::new(rows[3]),
                StreamBiquad::new(rows[4]),
            ],
            wet_lp: StreamBiquad::new(rows[5]),
            reflections,
            delay_buf: vec![0.; 2048],
            delay_pos: 0,
            peak: 0.,
            hold: 0,
        }
    }

    /// Consume two consecutive 96 kHz flow samples `(q0, q1)` and emit one 48 kHz output sample.
    /// Exact odd-phase parity with `diff[1..].windows(49).step_by(2)`.
    #[inline]
    pub fn step_pair(&mut self, q0: R, q1: R) -> R {
        // Push diff[0] then diff[1]; odd phase reads window ending at diff[1].
        let d0 = q0 - self.prev_q;
        self.prev_q = q0;
        self.fir_buf[self.fir_pos] = d0;
        self.fir_pos = (self.fir_pos + 1) % 49;

        let d1 = q1 - self.prev_q;
        self.prev_q = q1;
        self.fir_buf[self.fir_pos] = d1;
        self.fir_pos = (self.fir_pos + 1) % 49;

        // `self.fir_pos` now points to the oldest element in the 49-sample window (oldest -> newest).
        let mut sum: R = 0.;
        let mut idx = self.fir_pos;
        for &tap in &self.taps {
            sum += self.fir_buf[idx] * tap;
            idx += 1;
            if idx == 49 {
                idx = 0;
            }
        }
        let x = sum * self.gain;
        self.dc = x - self.dc_last + propagation::DC as R * self.dc;
        self.dc_last = x;

        let mut dry = self.dc;
        for bq in &mut self.biquads {
            dry = bq.step(dry);
        }

        // Write `dry` into the 2048-sample circular reflection buffer before reading taps (`delay >= 0`).
        self.delay_buf[self.delay_pos] = dry;
        let mut echo: R = 0.;
        for &(delay, h) in &self.reflections {
            let ri = (self.delay_pos + 2048 - delay) & 2047;
            echo += h * self.delay_buf[ri];
        }
        self.delay_pos = (self.delay_pos + 1) & 2047;

        let wet = self.wet_lp.step(echo);
        let mut out = dry + wet;

        let abs_v = out.abs();
        if abs_v >= self.peak {
            self.peak = abs_v;
            self.hold = 1200;
        } else if self.hold != 0 {
            self.hold -= 1;
        } else {
            self.peak *= propagation::RELEASE as R;
        }
        if self.peak > 0.75 {
            out *= 0.75 / self.peak;
        }
        out
    }
}

/// Stateful 36-cell closed-loop FDTD vocal tract wrapper exposed for chunked live synthesis.
pub struct StreamTract {
    tract: acoustic::Tract,
}

impl StreamTract {
    pub fn new(fixed: &Fixed) -> Self {
        Self {
            tract: acoustic::Tract::new(fixed),
        }
    }

    #[allow(clippy::too_many_arguments)]
    #[inline]
    pub fn tick_at(
        &mut self,
        t: usize,
        c: &Fixed,
        glot_params: &[R; 25],
        a: &[R; CTRL],
        b: &[R; CTRL],
        r: R,
        spec: &[R; SPEC],
        white: &[R; 5],
    ) -> Result<(R, R), &'static str> {
        self.tract.tick_at(t, c, glot_params, a, b, r, spec, white, false)
    }
}

```

### Core Architecture Module: `examples/character_voices/render_scene.py`
```
#!/usr/bin/env python3
"""Render the 6-character Universal Throat voice pack + wolf howl cue into individual WAVs
and a single concatenated scene_mix.wav using only Python's standard library.

Usage:
    python3 examples/character_voices/render_scene.py
    python3 examples/character_voices/render_scene.py --out out/character_voices
"""

from __future__ import annotations

import argparse
import array
import json
import math
import os
import shutil
import subprocess
import sys
import time
import wave
from pathlib import Path

PACK_DIR = Path(__file__).resolve().parent
REPO_ROOT = PACK_DIR.parent.parent


def find_chimera_bin() -> Path:
    env_bin = os.environ.get("CHIMERA_BIN")
    if env_bin:
        p = Path(env_bin).expanduser()
        if p.is_file():
            return p
        raise SystemExit(f"CHIMERA_BIN not found: {p}")

    exe = "chimera.exe" if os.name == "nt" else "chimera"
    candidates = [
        REPO_ROOT / "target" / "release" / exe,
        REPO_ROOT / "target" / "prebuilt" / exe,
    ]
    for c in candidates:
        if c.is_file():
            return c

    which = shutil.which("chimera")
    if which:
        return Path(which)

    raise SystemExit(
        "chimera binary not found. Run `./tools/quickstart.sh` (downloads prebuilt binary or builds via cargo) "
        "or `cargo build --release -p chimera-cli` first."
    )


def analyze_wav(path: Path) -> tuple[float, float, float]:
    with wave.open(str(path), "rb") as w:
        assert w.getnchannels() == 1, f"{path}: expected mono"
        assert w.getsampwidth() == 2, f"{path}: expected 16-bit PCM"
        sr = w.getframerate()
        n = w.getnframes()
        raw = w.readframes(n)
    samples = array.array("h")
    samples.frombytes(raw)
    if sys.byteorder != "little":
        samples.byteswap()
    if not samples:
        raise RuntimeError(f"{path}: empty WAV")
    peak = max(abs(s) for s in samples) / 32768.0
    rms = math.sqrt(sum((s / 32768.0) ** 2 for s in samples) / len(samples))
    dur = len(samples) / sr
    if peak < 0.01:
        raise RuntimeError(f"{path}: audio appears silent (peak={peak:.5f})")
    return dur, peak, rms


def concat_wavs(wav_paths: list[Path], out_path: Path, gap_sec: float = 0.25) -> float:
    frames: list[bytes] = []
    sr = 48000
    for idx, p in enumerate(wav_paths):
        with wave.open(str(p), "rb") as w:
            if idx == 0:
                sr = w.getframerate()
            frames.append(w.readframes(w.getnframes()))
        if idx + 1 < len(wav_paths):
            frames.append(b"\x00\x00" * int(sr * gap_sec))

    out_path.parent.mkdir(parents=True, exist_ok=True)
    with wave.open(str(out_path), "wb") as w:
        w.setnchannels(1)
        w.setsampwidth(2)
        w.setframerate(sr)
        w.writeframes(b"".join(frames))
    return sum(len(b) for b in frames) / 2.0 / sr


def main() -> int:
    parser = argparse.ArgumentParser(description="Render 6-character physical vocal-tract demo scene.")
    parser.add_argument("--out", default=str(REPO_ROOT / "out" / "character_voices"), help="Output directory")
    args = parser.parse_args()

    out_dir = Path(args.out).resolve()
    out_dir.mkdir(parents=True, exist_ok=True)
    bin_path = find_chimera_bin()
    scene = json.loads((PACK_DIR / "scene.json").read_text(encoding="utf-8"))

    env = os.environ.copy()
    env["CHIMERA_ROOT"] = str(REPO_ROOT)

    rendered: list[Path] = []
    t_total = time.perf_counter()

    print(f"Using binary: {bin_path}")
    print(f"Output dir:   {out_dir}\n")

    for i, item in enumerate(scene, 1):
        t0 = time.perf_counter()
        if "creature" in item:
            stem = out_dir / f"{i:02d}_{item['creature']}_{item['call']}"
            cmd = [
                str(bin_path),
                "render",
                "creature-call",
                item["creature"],
                item["call"],
                str(stem),
            ]
            if item.get("bio_cavity", True):
                cmd.append("--bio-cavity")
            tag = f"{item['creature']}/{item['call']}"
            size_note = "pure FDTD + bio-cavity"
        else:
            vid = item["voice"]
            profile_path = PACK_DIR / f"{vid}.voice.json"
            if not profile_path.is_file():
                raise SystemExit(f"Missing voice profile: {profile_path}")
            stem = out_dir / f"{i:02d}_{vid}"
            cmd = [
                str(bin_path),
                "render",
                "text",
                str(stem),
                item["line"],
                item.get("body", "male"),
                "--conformer",
                "--profile",
                str(profile_path),
            ]
            tag = vid
            size_note = f"{profile_path.stat().st_size} B .voice.json"

        res = subprocess.run(cmd, env=env, capture_output=True, text=True)
        if res.returncode != 0:
            sys.stderr.write(res.stdout + "\n" + res.stderr + "\n")
            raise SystemExit(f"Render failed for {tag} (exit {res.returncode})")

        wav_path = Path(f"{stem}.wav")
        dur, peak, rms = analyze_wav(wav_path)
        ms = (time.perf_counter() - t0) * 1000.0
        rendered.append(wav_path)
        print(
            f"[{i}/{len(scene)}] {item['character']:30s} ({size_note:22s}) "
            f"-> {dur:4.2f}s WAV in {ms:5.0f} ms (peak={peak:.2f}, rms={rms:.3f})"
        )

    mix_path = out_dir / "scene_mix.wav"
    total_dur = concat_wavs(rendered, mix_path)
    wall = time.perf_counter() - t_total
    print(f"\nDone! Mixed {len(rendered)} clips -> {mix_path} ({total_dur:.2f}s audio in {wall:.2f}s wall, {total_dur/wall:.1f}x realtime).")
    return 0


if __name__ == "__main__":
    raise SystemExit(main())

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #624** (2022-06-18): **请问这段源码是不是有问题？**
  *Symptoms*: **Summary[问题简述（一句话）]** A clear and concise description of what the issue is.  中文说明对不上吧，extractor不是特征提取模型吗？  ![image](https://user-images.githubusercontent.com/10370433/174426187-61f32dee-872f-4ace-86f3-5660d4f1b101.png)   **Env & To Reproduce[复现与环境]** 描述你用的环境、代码版本、模型  master分支，mkgui/app_vc.py  **Screenshots[截图（如有）]** If applicable, add screenshots to help 
  **Post-Mortem & Fix Analysis**:
  > 已修复，下次可以试着直接改，发起pr，成为贡献者

- **Issue #584** (2026-12-27): **web端只能在windows下面用吗？**
  *Symptoms*:   File "/home/wiseatc/zzc/hugface/lib/python3.7/site-packages/streamlit/scriptrunner/script_runner.py", line 443, in _run_script     exec(code, module.__dict__)   File "/tmp/tmpm_oj5169.py", line 14, in <module>     render_streamlit_ui()   File "/home/wiseatc/MockingBird/mkgui/base/ui/streamlit_ui.py", line 838, in render_streamlit_ui     opyrator = getOpyrator(mode)   File "/home/wiseatc/MockingBird/mkgui/base/ui/streamlit_ui.py", line 818, in getOpyrator     from mkgui.app import synthesize   File "/home/wiseatc/MockingBird/mkgui/app.py", line 1, in <module>     from asyncio.windows_events import NULL   File "/usr/local/lib/python3.7/asyncio/windows_events.py", line 3, in <module>     import _overlapped ModuleNotFoundError: No module named '_overlapped' 
  **Post-Mortem & Fix Analysis**:
  > 请问是什么系统？
  > ubuntu16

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

### Incident Patch 1: `b7391ac1` (2026-12-29)
**Commit Message**: fix(web,v7): preserve caller BodyMix and clock offset on Pure-Physics V7 telemetry

V7's worker path tagged emitted telemetry frames with hardcoded
{ female: isFemale ? 1 : 0, child: 0 } instead of job.body. Because
AnatomyView3D, AnatomyView, TubeView, Stroboscope, and SpectrumView filter
telemetry via strict sameBody(engine.latest.body, st.body), any voice preset
with fractional blends — including the default English voice fa ({0.959, 0.041}),
fc ({0.873, 0.127}), mh ({0.35, 0}), or any age-morphed body — dropped 100% of
V7 telemetry frames and froze all vocal-tract animation.

Also anchor V7's speakStart planOffset to lead (matching V7's fresh HumanVoice
clock=0) so word/phoneme highlights stay synchronized after switching engines.

**File**: `web/src/worker/speakWorker.ts` (modified, +9/-4)
```diff
@@ -1080,11 +1080,14 @@ function startSpeak(req: SpeakRequestPayload): void {
     typeof x.engine_render_v7_phrase === "function";
 
   const latencySamples = useV7 ? 0 : cavityLatency();
+  // V7 constructs a fresh HumanVoice at clock=0 with gestures shifted by `lead`, so its
+  // telemetry clock and planned word/segment highlights always align to `lead` (not h.engine.clock).
+  const effectivePlanOffset = useV7 ? lead : planOffset;
   const mode: "stream" | "phrase" =
     useV7 || req.voiceClonePack || req.renderMode === "phrase" || (req.renderMode !== "stream" && hasNoncausalCavity())
       ? "phrase"
       : "stream";
-  const totalSamples = Math.max(1, Math.round(workerRate * (planOffset + req.end + tail)));
+  const totalSamples = Math.max(1, Math.round(workerRate * (effectivePlanOffset + req.end + tail)));
   const rawTotal = totalSamples + latencySamples;
   const body = bodyNow();
   const isFemale = (req.state.body.female ?? 0) >= 0.5 || (req.state.v7PlanF0 ?? req.state.source.f0 ?? 110) > 145;
@@ -1093,7 +1096,7 @@ function startSpeak(req: SpeakRequestPayload): void {
     streamId: req.streamId,
     planId: req.planId,
     renderMode: mode,
-    planOffset,
+    planOffset: effectivePlanOffset,
     planEnd: req.end,
     latencySamples,
     latencyToSkip: latencySamples,
@@ -1156,7 +1159,7 @@ function startSpeak(req: SpeakRequestPayload): void {
     streamId: req.streamId,
     planId: req.planId,
     sampleRate: workerRate,
-    planOffset,
+    planOffset: effectivePlanOffset,
     planEnd: req.end,
     segments: req.segments,
     totalSamples,
@@ -1310,7 +1313,9 @@ function tick(): void {
             const teleCount = ex.engine_v7_tele_count(h) >>> 0;
             const nPh = ex.engine_v7_tele_n_ph(h) >>> 0;
             const nOr = ex.engine_v7_tele_n_or(h) >>> 0;
-            const teleBody: BodyMix = { female: v7r.isFemale ? 1 : 0, child: 0 };
+            // Tag V7 telemetry with the caller's exact BodyMix (`job.body`) so `sameBody(latest.body, st.body)`
+            // matches presets with fractional blends (e.g. default `fa` = {0.959, 0.041}, `fc`, `mh`, age morph).
+            const teleBody: BodyMix = job.body;
             for (let i = 0; i < teleCount; i++) {
               const sIdx = ex.engine_v7_tele_sample(h, i) >>> 0;
               const bPtr = ex.engine_v7_tele_block_ptr(h, i);
```

**File**: `web/tests/speech-tuning-and-hud.test.ts` (modified, +6/-0)
```diff
@@ -978,6 +978,12 @@ describe("Spoken-English tuning presets & BiomechTracker", () => {
     expect(studioSrc).toContain("st-model-seg");
     expect(studioCss).toContain(".st-model-row");
     expect(studioCss).toContain(".st-model-seg");
+
+    // V7 pure-physics telemetry must preserve the active BodyMix (`job.body`) so `sameBody()`
+    // never drops 3D throat animation frames on blended presets like default `fa` ({0.959, 0.041}).
+    const workerSrc = readFileSync(new URL("../src/worker/speakWorker.ts", import.meta.url), "utf8");
+    expect(workerSrc).toContain("const teleBody: BodyMix = job.body;");
+    expect(workerSrc).not.toContain("const teleBody: BodyMix = { female: v7r.isFemale ? 1 : 0, child: 0 };");
   });
 
   test("Bestiary renders in-place 3D creature stage inside SpeakStudio", async () => {
```

---

### Incident Patch 2: `f55fb6e2` (2026-12-29)
**Commit Message**: feat(en,v7): make pure-physics V7 Unified (0 B) the browser GUI default with V7z/FP16 switcher

Port the 36-cell closed-loop 1D FDTD vocal tract (unified36) and pure-Rust/WASM
SIMD128 INT8 CHV70001 motor planner (PlannerV7, F0-aligned f0align_s60) onto
main, ship prosody-en-phys.chcf.gz (5.91 MiB, prosody-only) and
v7-unified-en.chv7.gz (5.86 MiB), and make Pure-Physics V7 (0 B neural
post-filter) the default English SpeakStudio engine with one-click switching
to V7z Stream (12 MB) or Legacy SOTA FP16 (80 MB).

Why:
- Eliminates neural post-filtering completely (0 B post-filter) for default
  spoken English while preserving ~12 MB offline browser loading and zero
  distilroberta download.
- Unseen held16 benchmarks: 3.588 strict 3-arm CHCV0008-anchored blind Astra
  MOS (M 3.725, F 3.450; 15-1 win over unaligned F0), pure-Rust end-to-end
  UTMOSv2 = 3.3579 (M 3.4846, F 3.2312), WER = 0.42% (M 0.81%, F 0.00%).
- Preserves all existing ut/main features (cat-test, dog/bestiary, holiday
  theme, CJK prosody/LoRA, voice cloning, and 0-alloc audio-thread ABI).

Verification:
- cargo test --release -p chimera --test v7_unified (2/2 PASS)
- cargo test --release -p chimera --test engine the

**File**: `README-CN.md` (modified, +1/-1)
```diff
@@ -16,7 +16,7 @@
 
 > [!TIP]
 > **你是从旧版 `MockingBird/README-CN.md` 链接跳转过来的？**
-> - **体验全新 v2（推荐）**：请查看完整中文主页 **[docs/README_ZH.md](docs/README_ZH.md)**，或直接零安装打开浏览器体验 **[Live 3D Studio](https://babysor.github.io/UniversalThroat/)**（11.81 MB 纯物理英文发声、5 秒 `~700 B` 本地克隆、67 字节可演奏人声 `?mode=sing`、8 种动物 & 15 个猫狗品种唱歌 `?mode=bestiary`、猫声盲听实验 `?mode=cat`）。
+> - **体验全新 v2（推荐）**：请查看完整中文主页 **[docs/README_ZH.md](docs/README_ZH.md)**，或直接零安装打开浏览器体验 **[Live 3D Studio](https://babysor.github.io/UniversalThroat/)**（默认 100% 纯物理 **V7 Unified** 英文发声 —— 0 B 神经后处理、~12 MB 离线加载并支持一键切换 V7z 流式 / SOTA FP16，5 秒 `~700 B` 本地克隆、67 字节可演奏人声 `?mode=sing`、8 种动物 & 15 个猫狗品种唱歌 `?mode=bestiary`、猫声盲听实验 `?mode=cat`）。
 > - **找回 2021 年旧版 PyTorch MockingBird (v1) 代码**：完整历史已无损保留在 `v1-legacy` 分支（请直接指定分支克隆，不要先 `--depth 1` 主干再 `checkout`）：
 >   ```bash
 >   git clone --depth 1 -b v1-legacy https://github.com/babysor/UniversalThroat.git
```

**File**: `README.md` (modified, +1/-1)
```diff
@@ -174,7 +174,7 @@ Voices can be cloned purely as **87-parameter physical vocal-tract anatomy (~700
 | Property | Measured Value | Enforced By |
 | :--- | :--- | :--- |
 | **WASM Engine Binary** | **SIMD128 Release** (`chimera.wasm`, `RUSTFLAGS="-C target-feature=+simd128"`) | `bun run wasm` |
-| **Offline Pure-Rust Assets** | `prosody-en.chcf.gz` (**11.81 MB**, 100% pure-physics `RouteA_v12 + V7z_ZeroText`, `n_text=0`, zero neural vocoder / zero WebGPU required for EN) + `sem-en.chsm.gz` (**8.14 MB**, `CHSM0001`) + `g2p-en.chgp.gz` (**1.03 MB**) + `cmudict.txt.gz` (**0.87 MB**) = **21.8 MB total EN** · `cavity-cjk-lora.chcl.gz` (**7.15 MiB**) · optional `CHCV0008` studio cavity for ZH/JA | Pure-Rust / WASM SIMD128 in Web Worker (~213 ms streaming latency); 0-alloc AudioWorklet |
+| **Offline Pure-Rust Assets** | Default **Pure-Physics V7 Unified (`0 B` neural post-filter)**: `prosody-en-phys.chcf.gz` (**5.91 MiB**, prosody-only) + `v7-unified-en.chv7.gz` (**5.86 MiB**, INT8 `CHV70001` motor planner + 36-cell closed-loop 1D FDTD, `0.42%` held16 WER) + `sem-en.chsm.gz` (**8.14 MB**, `CHSM0001`) + `g2p-en.chgp.gz` (**1.03 MB**) + `cmudict.txt.gz` (**0.87 MB**) · one-click switch to `V7z Stream` (`prosody-en.chcf.gz`, **11.81 MB**, `RouteA_v12 + V7z_ZeroText`) or `SOTA FP16` (`CHCV0008`) · `cavity-cjk-lora.chcl.gz` (**7.15 MiB**) for ZH/JA | Pure-Rust / WASM SIMD128 in Web Worker; 0-alloc AudioWorklet |
 | **Real-Time FDTD CPU Load** *(1 core, 128-sample block)* | **~34–36%** (`os=2`, 96 kHz FDTD) / **~16.8%** (`os=1`) | `cargo run --release --example bench` |
 | **Audio-Thread Heap Allocations** | **0 bytes** | `cargo test --test core_alloc` & `realtime` |
 | **Sample-Rate Stability** | **16 kHz – 96 kHz** (zero NaN, even Bluetooth headsets) | `cargo test --test engine the_voice_holds` |
```

**File**: `crates/chimera-wasm/src/lib.rs` (modified, +201/-0)
```diff
@@ -135,6 +135,15 @@ pub struct Handle {
     ctele_block: Vec<f64>,
     /// Active hybrid WASM-DSP + WebGPU-Neural `CHCV0008` phrase session.
     chcv8_gpu: Option<chimera::voice::cavity::Chcv8GpuSession>,
+    /// Optional pure-physics `CHV70001` V7 Unified motor planner (loaded in Speak Web Worker).
+    v7_unified: Option<std::sync::Arc<chimera::voice::v7_planner::V7UnifiedModel>>,
+    /// Most recent V7 Unified phrase PCM + telemetry snapshots (Speak Web Worker only).
+    v7_pcm: Vec<f32>,
+    v7_tele_samples: Vec<usize>,
+    v7_tele_blocks: Vec<Vec<f64>>,
+    v7_tele_labels: Vec<Vec<u8>>,
+    v7_tele_n_ph: usize,
+    v7_tele_n_or: usize,
 }
 
 #[unsafe(no_mangle)]
@@ -151,6 +160,13 @@ pub extern "C" fn engine_new(sample_rate: f64) -> *mut Handle {
         ctele: None,
         ctele_block: Vec::new(),
         chcv8_gpu: None,
+        v7_unified: None,
+        v7_pcm: Vec::new(),
+        v7_tele_samples: Vec::new(),
+        v7_tele_blocks: Vec::new(),
+        v7_tele_labels: Vec::new(),
+        v7_tele_n_ph: 0,
+        v7_tele_n_or: 0,
     });
     // size every telemetry buffer once, so later snapshots reuse them
     h.engine.telemetry(&mut h.tele);
@@ -1178,3 +1194,188 @@ pub unsafe extern "C" fn engine_score_json(h: *mut Handle) -> u32 {
     let h = handle!(h);
     api::set_result(serde_json::to_value(h.engine.score().gestures()).map_err(|e| e.to_string()))
 }
+
+// ------------------------------------------------------------------ V7 Unified pure-physics FDTD
+
+/// Load or clear pure-physics `CHV70001` V7 Unified motor planner weights (Speak Web Worker).
+/// Pass `ptr = null` or `len = 0` to clear. Returns 1 on success, 0 on parse failure.
+///
+/// # Safety
+/// `h` must be a live handle and `ptr[..len]` must be valid readable bytes when non-empty.
+#[unsafe(no_mangle)]
+pub unsafe extern "C" fn engine_set_v7_weights(h: *mut Handle, ptr: *const u8, len: usize) -> u32 {
+    let h = handle!(h);
+    if ptr.is_null() || len == 0 {
+        h.v7_unified = None;
+        h.v7_pcm.clear();
+        h.v7_tele_samples.clear();
+        h.v7_tele_blocks.clear();
+        h.v7_tele_labels.clear();
+        return 1;
+    }
+    let bytes = unsafe { core::slice::from_raw_parts(ptr, len) };
+    match chimera::voice::v7_planner::V7UnifiedModel::from_bytes(bytes) {
+        Ok(m) => {
+            h.v7_unified = Some(m);
+            1
+        }
+        Err(_) => 0,
+    }
+}
+
+/// Returns 1 when pure-physics `CHV70001` weights are loaded on this handle, 0 otherwise.
+///
+/// # Safety
+/// `h` must be a live handle.
+#[unsafe(no_mangle)]
+pub unsafe extern "C" fn engine_has_v7_weights(h: *mut Handle) -> u32 {
+    if handle!(h).v7_unified.is_some() { 1 } else { 0 }
+}
+
+/// Synthesize the most recently scheduled gesture list (`h.gestures`) through pure-physics
+/// `V7 Unified` (`CHV70001` + 36-cell closed-loop 1D FDTD, 0 B post-filter).
+/// `meta_ptr[..meta_len]` is UTF-8 JSON carrying `{segments, end, srcSpans, lead, tail, isFemale,
+/// planF0, f0Ratio, seed, teleHop}`. Returns rendered 48 kHz sample count (0 on failure).
+///
+/// # Safety
+/// `h` must be a live handle and `meta_ptr[..meta_len]` readable UTF-8 JSON.
+#[unsafe(no_mangle)]
+pub unsafe extern "C" fn engine_render_v7_phrase(
+    h: *mut Handle,
+    meta_ptr: *const u8,
+    meta_len: usize,
+) -> usize {
+    #[derive(serde::Deserialize)]
+    #[serde(rename_all = "camelCase")]
+    struct V7Meta {
+        segments: Vec<chimera::phonetics::PlannedSegment>,
+        end: f64,
+        #[serde(default)]
+        src_spans: Vec<[f64; 5]>,
+        lead: f64,
+        tail: f64,
+        is_female: bool,
+        plan_f0: f64,
+        f0_ratio: f32,
+        seed: u32,
+        tele_hop: usize,
+    }
+    let h = handle!(h);
+    h.v7_pcm.clear();
+    h.v7_tele_samples.clear();
+    h.v7_tele_blocks.clear();
+    h.v7_tele_labels.clear();
+    h.v7_tele_n_ph = 0;
+    h.v7_tele_n_or = 0;
+    let Some(model) = h.v7_unified.clone() else {
+        return 0;
+    };
+    if meta_ptr.is_null() || meta_len == 0 {
+        return 0;
+    }
+    let bytes = unsafe { core::slice::from_raw_parts(meta_ptr, meta_len) };
+    let Ok(meta) = serde_json::from_slice::<V7Meta>(bytes) else {
+        return 0;
+    };
+    let mut tele = VoiceTelemetry::default();
+    let mut tele_samples = Vec::new();
+    let mut tele_blocks = Vec::new();
+    let mut tele_labels = Vec::new();
+    let mut n_ph = 0usize;
+    let mut n_or = 0usize;
+    let res = model.synthesize_plan(
+        &h.gestures,
+        &meta.segments,
+        meta.end,
+        &meta.src_spans,
+        meta.lead,
+        meta.tail,
+        meta.is_female,
+        meta.plan_f0,
+        meta.f0_ratio,
+        meta.seed,
+        meta.tele_hop,
+        |sample_idx, voice| {
+            voice.telemetry(&mut tele);
+            if n_ph == 0 {
+                n_ph = voice.airway.n_ph;
+                n_or = voice.airway.n_or;
+            }
+            
```

**File**: `crates/chimera/src/airway/network.rs` (modified, +12/-0)
```diff
@@ -1131,6 +1131,14 @@ impl AirwayNetwork {
         self.sheen_gain
     }
 
+    pub(crate) fn sheen_open_gain(&self) -> f64 {
+        self.sheen_open_gain
+    }
+
+    pub(crate) fn open_asp_low_gain(&self) -> f64 {
+        self.asp_low_gain
+    }
+
     pub fn dual_area_enabled(&self) -> bool {
         self.dual_area
     }
@@ -2055,6 +2063,10 @@ impl AirwayNetwork {
         self.port_slit[branch]
     }
 
+    pub(crate) fn port_area_target(&self, branch: usize) -> f64 {
+        self.port_area_target[branch]
+    }
+
     /// Immediately set a port area (per-sample sources such as the glottis call this every sample).
     #[inline]
     pub fn set_port_area(&mut self, branch: usize, area: f64) {
```

**File**: `crates/chimera/src/lib.rs` (modified, +2/-0)
```diff
@@ -37,6 +37,8 @@ pub mod voice {
     pub mod human_airway;
     pub mod human_voice;
     pub mod profile;
+    pub mod unified36;
+    pub mod v7_planner;
 }
 
 pub mod analysis {
```

**File**: `crates/chimera/src/math.rs` (modified, +8/-0)
```diff
@@ -26,6 +26,14 @@ pub fn tan(x: f64) -> f64 {
 pub fn exp(x: f64) -> f64 {
     libm::exp(x)
 }
+#[inline(always)]
+pub fn expm1(x: f64) -> f64 {
+    libm::expm1(x)
+}
+#[inline(always)]
+pub fn erf(x: f64) -> f64 {
+    libm::erf(x)
+}
 /// Natural logarithm (`Math.log`).
 #[inline(always)]
 pub fn ln(x: f64) -> f64 {
```

**File**: `crates/chimera/src/sources/glottis.rs` (modified, +5/-0)
```diff
@@ -1106,6 +1106,11 @@ impl ParametricGlottis {
         }
     }
 
+    /// Current zipper closure sharpness (`0.45..1.5`).
+    pub fn zip_sharp(&self) -> f64 {
+        self.zip_sharp
+    }
+
     pub fn cycle_phase(&self) -> f64 {
         self.phase
     }
```

**File**: `crates/chimera/src/voice/human_airway.rs` (modified, +4/-0)
```diff
@@ -714,6 +714,10 @@ impl HumanAirway {
         self.spoken_pharynx_scale
     }
 
+    pub(crate) fn dual_volume_areas(&self) -> (&[f64], &[f64]) {
+        (&self.ph_vol, &self.or_vol)
+    }
+
     /// Enable (`true`, default) or close (`false`) velopharyngeal nasal-cavity coupling. No allocation.
     pub fn set_nasal_enabled(&mut self, on: bool) {
         self.nasal_enabled = on;
```

---

### Incident Patch 3: `84b80b3a` (2026-12-30)
**Commit Message**: docs,ui(cro): ship CRO Wave 2 across README_JA, README-CN, and animal-song share links

- Streamline docs/README_JA.md (341 -> 196 lines) to match README.md & README_ZH.md,
  removing Live Studio overlap and surfacing Quick Start, v2.0.1 CLI, ComfyUI, and Node/Bun.
- Upgrade legacy high-traffic README-CN.md with direct v2.0.1 CLI badge, ComfyUI, and Node/Bun quickstart.
- Add a subtle GitHub Star chip beside the ?song= deep-link play banner in CreatureSingStudio
  so viral shared animal-song links convert recipients back to babysor/UniversalThroat.

**File**: `README-CN.md` (modified, +17/-19)
```diff
@@ -1,44 +1,42 @@
 <div align="center">
 
-# Universal Throat v2.0（原 MockingBird 全面进化）
+# Universal Throat v2（原 MockingBird 全面进化）
 
-**五年前的 MockingBird 现已全面进化为 Universal Throat v2.0 —— 用 Rust / WASM SIMD128 / WebGPU 在浏览器里实时模拟 3D 物理声道（零声码器 · 100% 离线）。**
+**五年前的 MockingBird 现已全面进化为 Universal Throat v2 —— 基于 Rust · WASM SIMD128 · WebGPU 的 3D 物理声道引擎（默认纯物理 V7 零声码器 · 100% 离线）。**
 
-[![GitHub Stars](https://img.shields.io/github/stars/babysor/UniversalThroat?style=for-the-badge&logo=github&color=D97706&label=GitHub_Star)](https://github.com/babysor/UniversalThroat)
-&nbsp;
 [![在线体验 3D Studio](https://img.shields.io/badge/在线体验_3D_Studio-零安装直玩-0E7C66?style=for-the-badge&logo=googlechrome&logoColor=white)](https://babysor.github.io/UniversalThroat/)
 &nbsp;
-[![阅读完整中文文档](https://img.shields.io/badge/完整中文文档-README__ZH.md-3A5BC7?style=for-the-badge)](docs/README_ZH.md)
+[![下载预编译 CLI v2.0.1](https://img.shields.io/badge/下载预编译_CLI-v2.0.1-181715?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/babysor/UniversalThroat/releases/latest)
+&nbsp;
+[![完整中文文档](https://img.shields.io/badge/完整中文文档-README__ZH.md-3A5BC7?style=for-the-badge)](docs/README_ZH.md)
 
 </div>
 
 ---
 
 > [!TIP]
-> **你是从旧版 `MockingBird/README-CN.md` 链接跳转过来的？**
-> - **体验全新 v2（推荐）**：请查看完整中文主页 **[docs/README_ZH.md](docs/README_ZH.md)**，或直接零安装打开浏览器体验 **[Live 3D Studio](https://babysor.github.io/UniversalThroat/)**（默认 100% 纯物理 **V7 Unified** 英文发声 —— 0 B 神经后处理、~12 MB 按需离线加载并支持一键切换 V7z 流式，5 秒 `~700 B` 本地克隆、67 字节可演奏人声 `?mode=sing`、8 种动物 & 15 个猫狗品种唱歌 `?mode=bestiary`、猫声盲听实验 `?mode=cat`）。
-> - **找回 2021 年旧版 PyTorch MockingBird (v1) 代码**：完整历史已无损保留在 `v1-legacy` 分支（请直接指定分支克隆，不要先 `--depth 1` 主干再 `checkout`）：
+> **从旧版 `MockingBird/README-CN.md` 跳转过来？**
+> - **体验全新 v2（推荐）**：直接零安装打开 **[Live 3D Studio](https://babysor.github.io/UniversalThroat/)**（默认 100% 纯物理 **V7 Unified** 英文发声 ~12 MB 按需加载、中/日文离线合成、5 秒 `~700 B` 本地克隆、67 字节可演奏人声 `?mode=sing`、8 种动物与猫狗品种唱歌 `?mode=bestiary`、猫声盲听 `?mode=cat`），或查看完整中文文档 **[docs/README_ZH.md](docs/README_ZH.md)**。
+> - **找回 2021 年旧版 PyTorch MockingBird (v1)**：完整代码保存在 `v1-legacy` 分支：
 >   ```bash
 >   git clone --depth 1 -b v1-legacy https://github.com/babysor/UniversalThroat.git
 >   ```
 
-## 30 秒本地跑通 v2（Rust 原生 CLI / OpenAI 兼容 API / AI Agent Skill）
+## 30 秒本地跑通 v2（免装 Rust · OpenAI 兼容 API · ComfyUI）
 
 ```bash
-# 1. 浅克隆（跳过历史大包，省约 420 MB）并 30 秒生成本地 WAV
+# 1. 浅克隆（跳过历史大包，省约 420 MB）并 30 秒生成本地 WAV（自动拉取校验 v2.0.1 预编译二进制）
 git clone --depth 1 https://github.com/babysor/UniversalThroat.git
 cd UniversalThroat
-./tools/quickstart.sh
+./tools/quickstart.sh                                  # Windows: .\tools\quickstart.ps1
 
-# 2. 启动 OpenAI 兼容本地 TTS 服务（支持 Open WebUI 零 GPU 接入，详见 docs/open-webui.md）
+# 2. 启动 OpenAI 兼容本地 TTS 服务（支持 Open WebUI / SillyTavern 零 GPU 接入）
 ./tools/quickstart.sh --serve
+node examples/node-tts/speech.mjs "Every sound comes from air and geometry." --output speech.wav
 
-# 3. 批量生成游戏 NPC 多角色台词 + 生物音效包（离线并行）
-python3 examples/batch_npc_voices.py
-
-# 4. 为 Claude Code / Cursor / Codex / AI Agent 安装离线语音 Skill
-# （若已执行上方 --depth 1 克隆，目录内运行 `npx skills add .` 秒装；远程直接安装因含 ~204 MB 离线模型需约 60–90 秒）
-npx skills add .   # 或远程直接装: npx skills add babysor/UniversalThroat
+# 3. 安装为 ComfyUI 零显存节点（详见 docs/comfyui.md）或 AI Agent 离线语音 Skill
+cd ComfyUI/custom_nodes && git clone --depth 1 https://github.com/babysor/UniversalThroat.git
+npx skills add .   # 或远程直装: npx skills add babysor/UniversalThroat
 ```
 
-👉 **查看完整功能、基准评测与架构说明：[docs/README_ZH.md](docs/README_ZH.md)** · **English: [README.md](README.md)** · **日本語: [docs/README_JA.md](docs/README_JA.md)**
+👉 **完整中文主页：[docs/README_ZH.md](docs/README_ZH.md)** · **English: [README.md](README.md)** · **日本語: [docs/README_JA.md](docs/README_JA.md)** · **新手入门：[#1045](https://github.com/babysor/UniversalThroat/issues/1045)**
```

**File**: `docs/README_JA.md` (modified, +120/-259)
```diff
@@ -2,340 +2,201 @@
 
 [English](../README.md) · [简体中文](README_ZH.md) · **日本語**
 &nbsp;&nbsp;|&nbsp;&nbsp;
-[3D ライブプレビュー](#live-preview) · [6 つのモダリティ](#modalities) · [異種生物](#species) · [ベンチマーク](#benchmarks) · [アーキテクチャ](#architecture) · [クイックスタート](#quick-start) · [REST API](#rest-api)
+[3D Studio](https://babysor.github.io/UniversalThroat/) · [クイックスタート](#quick-start) · [エコシステム連携](#integrations) · [アーキテクチャ](#architecture)
 
 <br />
 
 <a href="https://storage.googleapis.com/noiz_video_public/universal-throat/Universal-Throat-Atlas-Web.mp4">
   <img src="banner.jpg" alt="Universal Throat — 映像を再生（音声オン）" width="100%" />
 </a>
 
-<br />
-
-<h3>ブラウザの中でリアルタイムに呼吸する 3D 物理声道エンジン（Rust · WASM SIMD128 · WebGPU）</h3>
-
-**インストール不要・Python 不要・録音サンプルゼロ**：ブラウザを開くだけで **5 秒のオフライン音声クローン**、キャラクタークリエイターのように声道解剖を自在に造形し、英語・中国語・日本語・IPA の発話、5 種類の感情表現、純物理歌唱、ビートボックス、そして鳴禽・猫・狼・象など **8 種類の生き物** へと変身します —— **100% オフライン実行**。
-
-[**初めての曲を歌っても、うちの猫だとわかる？**](https://babysor.github.io/UniversalThroat/?mode=cat) 合成した鳴き声か手元の録音を使い、同じメロディーを歌う三つの声を聴き比べます。
+<h3>Universal Throat — 演奏できる 3D 物理声道</h3>
 
-[**♫ 2026 忘年会ライブ（中国語）**](https://babysor.github.io/UniversalThroat/?mode=party) · タップで開演。ボタンを長押しすると同僚が合唱に加わります。シャッフルで次の曲へ。
+**Rust · WASM SIMD128 · WebGPU** で動作するリアルタイム物理声道エンジン —— **100% オフライン**・**オーディオスレッド確保 0 B**・録音サンプルゼロ。
 
-<br />
-
-[![GitHub Stars](https://img.shields.io/github/stars/babysor/UniversalThroat?style=for-the-badge&logo=github&color=D97706&label=GitHub_Star)](https://github.com/babysor/UniversalThroat)
-&nbsp;
-[![3D Studio を今すぐ試す](https://img.shields.io/badge/3D_Studio_を試す-インストール不要-0E7C66?style=for-the-badge&logo=googlechrome&logoColor=white)](https://babysor.github.io/UniversalThroat/)
+[![3D Studio を試す](https://img.shields.io/badge/3D_Studio_を試す-インストール不要-0E7C66?style=for-the-badge&logo=googlechrome&logoColor=white)](https://babysor.github.io/UniversalThroat/)
 &nbsp;
 [![映像を再生](https://img.shields.io/badge/映像を再生-音声オン-C4452D?style=for-the-badge&logo=youtube&logoColor=white)](https://storage.googleapis.com/noiz_video_public/universal-throat/Universal-Throat-Atlas-Web.mp4)
 &nbsp;
-[![クイックスタート](https://img.shields.io/badge/クイックスタート-CLI_%26_Web-181715?style=for-the-badge&logo=rust&logoColor=white)](#quick-start)
-&nbsp;
-[![REST API](https://img.shields.io/badge/REST_API-OpenAI_互換-3A5BC7?style=for-the-badge&logo=fastapi&logoColor=white)](#rest-api)
-
-<br />
-
-<picture>
-  <source media="(prefers-color-scheme: dark)" srcset="assets/kpi-strip-ja-dark.svg" />
-  <source media="(prefers-color-scheme: light)" srcset="assets/kpi-strip-ja-light.svg" />
-  <img alt="Universal Throat 主要指標：UTMOSv2 3.693、Seed-TTS 英語 2.09% norm WER、約 700 B 音声クローン、オーディオスレッド 0 B 確保、11.81 MB 純物理英語（合計 21.8 MB）" src="assets/kpi-strip-ja-light.svg" width="100%" />
-</picture>
+[![ビルド済み CLI v2.0.1](https://img.shields.io/badge/CLI_ダウンロード-v2.0.1-181715?style=for-the-badge&logo=rust&logoColor=white)](https://github.com/babysor/UniversalThroat/releases/latest)
+
+<sub>
+ブラウザで今すぐ試す：
+<a href="https://babysor.github.io/UniversalThroat/?mode=speak">読み上げ・5秒クローン</a> ·
+<a href="https://babysor.github.io/UniversalThroat/?mode=sing">声を演奏 (67 B)</a> ·
+<a href="https://babysor.github.io/UniversalThroat/?mode=bestiary">8種の生物 &amp; 犬猫品種</a> ·
+<a href="https://babysor.github.io/UniversalThroat/?mode=beatbox">FDTD ビートボックス</a> ·
+<a href="https://babysor.github.io/UniversalThroat/?mode=cat">猫ブラインド実験</a>
+&nbsp;·&nbsp;
+<a href="https://github.com/babysor/UniversalThroat/actions/workflows/ci.yml"><img src="https://github.com/babysor/UniversalThroat/actions/workflows/ci.yml/badge.svg" alt="Rust Engine CI" align="absmiddle" /></a>
+</sub>
 
 </div>
 
 ---
 
-<a id="live-preview"></a>
-## リアルタイム 3D 物理気道
+## なぜ発声器官そのものをシミュレートするのか？
+
+数 GB のニューラルボコーダーで波形を予測する代わりに、**Universal Throat** は決定論的な **96–192 kHz 分岐スタガードグリッド FDTD 気道**（肺、動的ジッパー声門／鳥類の双声鳴管、軟組織壁、側腔、舌、顎、唇）をリアルタイムで直接解きます：
 
-現代の TTS は声を波形や離散トークンの統計分布として扱い、巨大なサーバーを必要とし、未知の音素や極端なピッチ遷移、人間以外の声道に直面すると破綻します。**Universal Throat** は **器官そのもの** —— 肺、動的ジッパー声門または鳥類の双声鳴管（シリンックス）、軟組織の咽頭・口腔壁、側腔、舌、顎、唇 —— を、ヒープ確保ゼロの **96–192 kHz 分岐スタガードグリッド FDTD 気道** でリアルタイムに決定論的に解きます。
+- **純物理 V7 英語（デフォルト・オンデマンド約 12 MB）**：ニューラル後処理 **0 B**（`0.42%` held16 WER）。さらにオフラインの**日本語・中国語**と任意の **IPA** 発話に対応（サーバー・GPU 不要）。
+- **5 秒ブラウザ音声クローン（約 700 B `.voice.json`）**：WebGPU / CPU で 100% ローカル処理し 87 次元の物理声道レシピを抽出（スタジオ Top-1 ID `97.2%`、録音データ非保持）。
+- **67 バイトで演奏できる人声**：歌唱中に `M`（閉唇ハミング）／`O`（丸唇）／`X`（口鼻閉鎖）をリアルタイム入力し、3 声部合唱 WAV として書き出し可能（例：[`Atlas-Hum.json`](examples/Atlas-Hum.json)）。
+- **人間を超えて**：純物理ビートボックス、**8 種の生物**、**犬 8 品種・猫 7 品種・鳴禽 3 品種**、動物歌唱アレンジ、ローカル[猫ブラインド聴取実験](whose-meow.md)。
 
 <table>
   <tr>
     <td width="50%" align="center">
       <a href="https://babysor.github.io/UniversalThroat/">
         <img src="assets/demo-ct-airway.gif" alt="リアルタイム 3D CT 半透明声道と FDTD 気流シミュレーション" width="100%" />
       </a>
-      <br />
-      <strong>リアルタイム 3D CT 声道 &amp; 気流粒子</strong><br />
-      <sub>舌の立体運動、半透明 CT 気道、空力粒子 —— 録音サンプルゼロ。</sub>
+      <sub><strong>リアルタイム 3D CT 声道 &amp; 気流粒子</strong> —
```

**File**: `web/src/ui/components/CreatureSingStudio.tsx` (modified, +19/-7)
```diff
@@ -494,13 +494,25 @@ export function CreatureSingStudio() {
       </div>
 
       {pendingDeepLink && !singing && hasNotes && (
-        <button
-          type="button"
-          className="st-sing-deeplink-cta"
-          onClick={() => playMelody()}
-        >
-          {copy.deepLinkReady(activeSingerLabel, activeSongLabel)}
-        </button>
+        <div style={{ display: "flex", alignItems: "center", gap: 8, flexWrap: "wrap" }}>
+          <button
+            type="button"
+            className="st-sing-deeplink-cta"
+            style={{ flex: "1 1 auto" }}
+            onClick={() => playMelody()}
+          >
+            {copy.deepLinkReady(activeSingerLabel, activeSongLabel)}
+          </button>
+          <a
+            className="st-chip"
+            href="https://github.com/babysor/UniversalThroat"
+            target="_blank"
+            rel="noreferrer"
+            style={{ textDecoration: "none", whiteSpace: "nowrap" }}
+          >
+            {uiLang === "zh" ? "★ 点 Star" : "★ GitHub"}
+          </a>
+        </div>
       )}
 
       {/* Canine singing style toggle: Pitched-Bark ("Woof!") vs Melodic Howl */}
```

#### Recent Merged Pull Requests:
- **PR #1048** (2026-12-30): docs: add Node and Bun local TTS example (@Goldloli)
- **PR #1033** (closed): fix(synthesizer): fix accidental != comparison when updating num_chars in train.py (@luxiaoyu070)
- **PR #1030** (2026-01-07): Update README.md (@babysor)
- **PR #1028** (2025-11-13): Update README.md (@babysor)
- **PR #1023** (closed): Add Intel Gaudi HPU Support (@BartoszBLL)
- **PR #1022** (closed): Add support for Habana Gaudi HPU (@BartoszBLL)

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

## X. web,v7): preserve caller BodyMix and clock offset on Pure-Physics V7 telemetry

**RULE**:
When implementing operations in `web/src/worker/speakWorker.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in babysor/UniversalThroat. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b7391ac1`: web,v7): preserve caller BodyMix and clock offset on Pure-Physics V7 telemetry. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `web/src/worker/speakWorker.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  // V7 constructs a fresh HumanVoice at clock=0 with gestures shifted by `lead`, so its
  // telemetry clock and planned word/segment highlights always align to `lead` (not h.engine.clock).
  const effectivePlanOffset = useV7 ? lead : planOffset;
  const totalSamples = Math.max(1, Math.round(workerRate * (effectivePlanOffset + req.end + tail)));
    planOffset: effectivePlanOffset,
    planOffset: effectivePlanOffset,
            // Tag V7 telemetry with the caller's exact BodyMix (`job.body`) so `sameBody(latest.body, st.body)`
            // matches presets with fractional blends (e.g. default `fa` = {0.959, 0.041}, `fc`, `mh`, age morph).
            const teleBody: BodyMix = job.body;
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  const totalSamples = Math.max(1, Math.round(workerRate * (planOffset + req.end + tail)));
    planOffset,
    planOffset,
            const teleBody: BodyMix = { female: v7r.isFemale ? 1 : 0, child: 0 };
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b7391ac1` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
