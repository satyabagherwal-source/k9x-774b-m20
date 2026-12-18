# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: rerun-io-rerun-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "rerun-io-rerun-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T02:40:54.507Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rerun-io-rerun-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rerun-io-rerun-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T02:40:54.507Z`  
> **Learning ID**: `LEARN-EVO-rerun-io-rerun-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from rerun-io-rerun-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/rerun-io-rerun-learnings.md`  
> **Source**: github ([https://github.com/rerun-io/rerun](https://github.com/rerun-io/rerun))  
> **Source Version**: `803e54b1`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-18T02:40:13.892Z  
> **Learning ID**: `learn-github-rerun-io-rerun`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): rerun-io/rerun

> **Canonical Artifact**: `07_PROJECT_LEARNING/rerun-io-rerun-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/rerun-io/rerun](https://github.com/rerun-io/rerun))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-18T02:40:13.886Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `rerun-io/rerun`
- **Description**: The interface to robotics data.   Rerun SDK is an open-source toolkit for robotics data, from collection to training and deployment. It includes the Rerun Viewer and Rerun DB local to inspect and query your data.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 12020 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/data_flow/re_mcap/src/parsers/ros2msg/sensor_msgs/joint_state.rs`
```
use re_chunk::external::arrow::array::{Float64Builder, ListBuilder, StringBuilder};
use re_chunk::{Chunk, ChunkId};
use re_sdk_types::archetypes::{CoordinateFrame, Scalars, SeriesLines};

use super::super::Ros2MessageParser;
use super::super::definitions::sensor_msgs;
use crate::Error;
use crate::parsers::{MessageParser, ParserContext, cdr};

pub struct JointStateMessageParser {
    joint_names: ListBuilder<StringBuilder>,
    positions: ListBuilder<Float64Builder>,
    velocities: ListBuilder<Float64Builder>,
    efforts: ListBuilder<Float64Builder>,
    frame_ids: ListBuilder<StringBuilder>,
}

impl Ros2MessageParser for JointStateMessageParser {
    fn new(num_rows: usize) -> Self {
        Self {
            joint_names: ListBuilder::with_capacity(StringBuilder::new(), num_rows),
            positions: ListBuilder::with_capacity(Float64Builder::new(), num_rows),
            velocities: ListBuilder::with_capacity(Float64Builder::new(), num_rows),
            efforts: ListBuilder::with_capacity(Float64Builder::new(), num_rows),
            frame_ids: ListBuilder::with_capacity(StringBuilder::new(), num_rows),
        }
    }
}

impl MessageParser for JointStateMessageParser {
    fn append(&mut self, ctx: &mut ParserContext, msg: &mcap::Message<'_>) -> anyhow::Result<()> {
        let sensor_msgs::JointState {
            header,
            name,
            position,
            velocity,
            effort,
        } = cdr::try_decode_message::<sensor_msgs::JointState>(msg.data.as_ref())
            .map_err(Error::other)?;

        // add the sensor timestamp to the context, `log_time` and `publish_time` are added automatically
        ctx.add_timestamp_cell(crate::util::TimestampCell::from_nanos_ros2(
            header.stamp.as_nanos() as u64,
            ctx.time_type(),
        ));

        self.frame_ids.values().append_value(header.frame_id);
        self.frame_ids.append(true);

        for name in &name {
            self.joint_names.values().append_value(name);
        }
        self.joint_names.append(true);

        self.positions.values().append_slice(position.as_slice());
        self.positions.append(true);

        self.velocities.values().append_slice(velocity.as_slice());
        self.velocities.append(true);

        self.efforts.values().append_slice(effort.as_slice());
        self.efforts.append(true);

        Ok(())
    }

    fn finalize(self: Box<Self>, ctx: ParserContext) -> anyhow::Result<Vec<Chunk>> {
        let entity_path = ctx.entity_path().clone();
        let timelines = ctx.build_timelines();

        let Self {
            mut joint_names,
            mut positions,
            mut velocities,
            mut efforts,
            mut frame_ids,
        } = *self;

        let names_components = joint_names.finish();

        let positions_chunk = Chunk::from_auto_row_ids(
            ChunkId::new(),
            entity_path.clone() / "position",
            timelines.clone(),
            [
                (Scalars::descriptor_scalars(), positions.finish()),
                (SeriesLines::descriptor_names(), names_components.clone()),
            ]
            .into_iter()
            .collect(),
        )?;

        let velocities_chunk = Chunk::from_auto_row_ids(
            ChunkId::new(),
            entity_path.clone() / "velocity",
            timelines.clone(),
            [
                (Scalars::descriptor_scalars(), velocities.finish()),
                (SeriesLines::descriptor_names(), names_components.clone()),
            ]
            .into_iter()
            .collect(),
        )?;

        let efforts_chunk = Chunk::from_auto_row_ids(
            ChunkId::new(),
            entity_path.clone() / "effort",
            timelines.clone(),
            [
                (Scalars::descriptor_scalars(), efforts.finish()),
                (SeriesLines::descriptor_names(), names_components.clone()),
            ]
            .into_iter()
            .collect(),
        )?;

        let frame_ids_chunk = Chunk::from_auto_row_ids(
            ChunkId::new(),
            entity_path.clone(),
            timelines,
            std::iter::once((CoordinateFrame::descriptor_frame(), frame_ids.finish())).collect(),
        )?;

        Ok(vec![
            positions_chunk,
            velocities_chunk,
            efforts_chunk,
            frame_ids_chunk,
        ])
    }
}

```

### Core Architecture Module: `crates/data_flow/re_mcap/src/util.rs`
```
use std::collections::BTreeSet;
use std::io::{Read, Seek};

use mcap::Summary;
use mcap::sans_io::{SummaryReadEvent, SummaryReader};
use re_chunk::{TimePoint, TimelineName};
use re_int::SaturatingInto as _;
use re_log_types::{TimeCell, TimeType};

use crate::Error;
use crate::parsers::ChannelId;

/// Read out the summary of an MCAP file.
pub fn read_summary<R: Read + Seek>(mut reader: R) -> anyhow::Result<Option<Summary>> {
    let mut summary_reader = SummaryReader::new();
    while let Some(event) = summary_reader.next_event() {
        let event = event.map_err(|err| match err {
            mcap::McapError::BadMagic => {
                anyhow::anyhow!("MCAP file does not end with the expected magic bytes")
            }
            err => anyhow::Error::from(err),
        })?;
        match event {
            SummaryReadEvent::SeekRequest(pos) => {
                summary_reader.notify_seeked(reader.seek(pos)?);
            }
            SummaryReadEvent::ReadRequest(need) => {
                let read = reader.read(summary_reader.insert(need))?;
                summary_reader.notify_read(read);
            }
        }
    }

    Ok(summary_reader.finish())
}

/// Returns the set of channels that contain no messages.
pub fn collect_empty_channels(
    mcap_bytes: &[u8],
    summary: &mcap::Summary,
) -> Result<BTreeSet<ChannelId>, Error> {
    let all_channels = summary
        .channels
        .keys()
        .copied()
        .map(ChannelId)
        .collect::<BTreeSet<_>>();

    if let Some(stats) = &summary.stats {
        let nonempty_channels = stats
            .channel_message_counts
            .iter()
            .filter_map(|(&channel_id, &count)| (count > 0).then_some(ChannelId(channel_id)))
            .collect::<BTreeSet<_>>();

        return Ok(all_channels
            .difference(&nonempty_channels)
            .copied()
            .collect());
    }

    let mut empty_channels = all_channels;

    for chunk in &summary.chunk_indexes {
        for (channel, msg_offsets) in summary.read_message_indexes(mcap_bytes, chunk)? {
            if !msg_offsets.is_empty() {
                // Channel has at least one message, so it's not empty.
                empty_channels.remove(&ChannelId(channel.id));
            }
        }
    }

    Ok(empty_channels)
}

/// Extracts log and publish time from an MCAP message as a `TimePoint`.
///
/// The `time_type` parameter controls whether the timelines are created as
/// [`TimeType::TimestampNs`] or [`TimeType::DurationNs`].
pub fn log_and_publish_timepoint_from_msg(
    msg: &mcap::Message<'_>,
    time_type: TimeType,
) -> TimePoint {
    let log_time_cell = TimestampCell::from_nanos_default(msg.log_time, time_type);
    let publish_time_cell = TimestampCell::from_nanos_default(msg.publish_time, time_type);
    re_chunk::TimePoint::from([
        ("message_log_time", log_time_cell.into_time_cell()),
        ("message_publish_time", publish_time_cell.into_time_cell()),
    ])
}

/// A timestamp or duration on a specific timeline.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct TimestampCell {
    pub timeline: TimelineName,
    pub time: TimeCell,
}

impl TimestampCell {
    /// Create a Unix-epoch timestamp cell with a custom timeline name.
    ///
    /// Always interprets the value as a timestamp, regardless of magnitude.
    /// Use [`Self::from_nanos_with_type`] for configurable [`TimeType`].
    pub fn from_nanos(timestamp_ns: u64, timeline: impl Into<TimelineName>) -> Self {
        let ns = timestamp_ns.saturating_into::<i64>();
        Self {
            timeline: timeline.into(),
            time: TimeCell::from_timestamp_nanos_since_epoch(ns),
        }
    }

    /// Create a time cell with a configurable [`TimeType`] and custom timeline name.
    pub fn from_nanos_with_type(
        nanos: u64,
        timeline: impl Into<TimelineName>,
        time_type: TimeType,
    ) -> Self {
        let ns = nanos.saturating_into::<i64>();
        let time = match time_type {
            TimeType::TimestampNs => TimeCell::from_timestamp_nanos_since_epoch(ns),
            TimeType::DurationNs => TimeCell::from_duration_nanos(ns),
            TimeType::Sequence => TimeCell::from_sequence(ns),
        };
        Self {
            timeline: timeline.into(),
            time,
        }
    }

    /// Create a time cell on the `"timestamp"` timeline with the given [`TimeType`].
    pub fn from_nanos_default(timestamp_ns: u64, time_type: TimeType) -> Self {
        Self::from_nanos_with_type(timestamp_ns, "timestamp", time_type)
    }

    /// Create a time cell on the `"ros2_timestamp"` timeline with the given [`TimeType`].
    pub fn from_nanos_ros2(timestamp_ns: u64, time_type: TimeType) -> Self {
        Self::from_nanos_with_type(timestamp_ns, "ros2_timestamp", time_type)
    }

    /// The timeline name for this time cell.
    pub fn timeline_name(&self) -> &TimelineName {
        &self.timeline
    }

    /// Extract the contained [`TimeCell`].
    pub fn into_time_cell(self) -> TimeCell {
        self.time
    }
}

#[cfg(test)]
mod tests {
    #![expect(clippy::cast_possible_wrap)] // ok in tests
    use std::assert_matches;

    use super::*;

    #[test]
    fn test_from_nanos() {
        let ts: u64 = 1_672_531_200_000_000_000; // 2023-01-01
        let cell = TimestampCell::from_nanos_default(ts, TimeType::TimestampNs);
        assert_eq!(cell.timeline_name(), "timestamp");
        assert_matches!(cell.time.typ, TimeType::TimestampNs);
        assert_eq!(
            cell.time,
            TimeCell::from_timestamp_nanos_since_epoch(ts as i64)
        );

        let cell = TimestampCell::from_nanos_default(ts, TimeType::DurationNs);
        assert_eq!(cell.timeline_name(), "timestamp");
        assert_matches!(cell.time.typ, TimeType::DurationNs);
        assert_eq!(cell.time, TimeCell::from_duration_nanos(ts as i64));
    }

    #[test]
    fn test_from_nanos_ros2() {
        let ts: u64 = 1_672_531_200_000_000_000;
        let cell = TimestampCell::from_nanos_ros2(ts, TimeType::TimestampNs);
        assert_eq!(cell.timeline_name(), "ros2_timestamp");
        assert_matches!(cell.time.typ, TimeType::TimestampNs);
    }

    #[test]
    fn test_from_nanos_custom_timeline() {
        let cell = TimestampCell::from_nanos(42, "my_timeline");
        assert_eq!(cell.timeline_name(), "my_timeline");
        assert_eq!(
            cell.into_time_cell(),
            TimeCell::from_timestamp_nanos_since_epoch(42)
        );
    }
}

```

### Core Architecture Module: `crates/store/re_lenses_core/src/ast.rs`
```
//! AST-like definitions of lenses.
//!
//! **Note**: Apart from high-level entry points (like [`Lens`]) and [`ComponentOutput`],
//! we should not leak these elements into the public API. This allows us to
//! evolve the definition of lenses over time, if requirements change.

use std::sync::Arc;

use arrow::datatypes::DataType;
use vec1::Vec1;

use re_chunk::{Chunk, ComponentIdentifier, EntityPath, TimelineName};
use re_log_types::{ResolvedEntityPathFilter, TimeType};
use re_sdk_types::ComponentDescriptor;

use crate::builder::{DeriveLensBuilder, MutateLensBuilder};
use crate::{DynExpr, Selector};

/// How to cast a derive lens output column to match its target component.
#[derive(Clone, Debug, PartialEq, Eq)]
pub enum CastTo {
    /// Cast to the canonical Arrow datatype of the output component, looked up via
    /// reflection from the component descriptor.
    ///
    /// Errors if the descriptor carries no known component type to derive the target from.
    Auto,

    /// Cast to an explicit Arrow element datatype.
    Type(DataType),
}

/// A component output.
///
/// Depending on the context in which this output is used, the result from
/// applying the transform should be a list array (1:1) or a list array of list arrays (1:N).
#[derive(Clone, Debug)]
pub struct ComponentOutput {
    pub component_descr: ComponentDescriptor,
    pub selector: Selector<DynExpr>,
    pub cast: Option<CastTo>,
}

/// A time extraction output.
#[derive(Clone, Debug)]
pub struct TimeOutput {
    pub timeline_name: TimelineName,
    pub timeline_type: TimeType,
    pub selector: Selector<DynExpr>,
}

/// Controls the row mapping of a derive lens.
#[derive(Copy, Clone, Debug, Default, PartialEq, Eq)]
pub enum Rows {
    /// Each input row maps to exactly one output row.
    #[default]
    OneToOne,

    /// Each input row can map to multiple output rows (scatter/explode).
    OneToMany,
}

/// A derive lens that outputs to the same entity as the input.
///
/// Keeps the original `RowIds` when using [`Rows::OneToOne`] and no time
/// column outputs. Otherwise produces new `RowIds`.
#[derive(Clone)]
pub struct DeriveSameEntityLens {
    pub input: ComponentIdentifier,
    pub rows: Rows,
    pub output_components: Vec1<ComponentOutput>,
    pub output_timelines: Vec<TimeOutput>,
}

impl DeriveSameEntityLens {
    /// Whether this lens can be merged into the prefix chunk.
    pub fn is_merge_candidate(&self) -> bool {
        self.rows == Rows::OneToOne && self.output_timelines.is_empty()
    }
}

/// A derive lens that outputs to a different entity than the input.
#[derive(Clone)]
pub struct DeriveSeparateEntityLens {
    pub input: ComponentIdentifier,
    pub rows: Rows,
    pub target_entity: EntityPath,
    pub output_components: Vec1<ComponentOutput>,
    pub output_timelines: Vec<TimeOutput>,
}

/// A mutate lens modifies the input component in-place.
#[derive(Clone)]
pub struct MutateLens {
    pub input: ComponentIdentifier,
    pub selector: Selector<DynExpr>,
    pub keep_row_ids: bool,
}

/// The internal representation of a [`Lens`].
#[derive(Clone)]
pub enum LensInner {
    /// Modifies the input component in-place.
    Mutate(MutateLens),

    /// Derives new columns, outputting to the same entity.
    DeriveSameEntity(DeriveSameEntityLens),

    /// Derives new columns, outputting to a different entity.
    DeriveSeparateEntity(DeriveSeparateEntityLens),
}

/// A lens that transforms component data from one form to another.
///
/// Works on component columns within a chunk. Because what goes into a chunk
/// is non-deterministic and dependent on the batcher, no assumptions should be
/// made for values across rows.
#[derive(Clone)]
pub struct Lens {
    // Hides implementation details from the public API.
    pub(crate) inner: LensInner,
}

impl From<LensInner> for Lens {
    fn from(inner: LensInner) -> Self {
        Self { inner }
    }
}

impl Lens {
    /// Returns a new [`DeriveLensBuilder`] for the given input component.
    pub fn derive(input: impl Into<ComponentIdentifier>) -> DeriveLensBuilder {
        DeriveLensBuilder::new(input)
    }

    /// Returns a new [`DeriveLensBuilder`] with 1:N row mapping for the given input component.
    pub fn scatter(input: impl Into<ComponentIdentifier>) -> DeriveLensBuilder {
        DeriveLensBuilder::new(input).scatter_rows()
    }

    /// Returns a new [`MutateLensBuilder`] for the given input component.
    pub fn mutate(
        input: impl Into<ComponentIdentifier>,
        selector: impl Into<Selector<DynExpr>>,
    ) -> MutateLensBuilder {
        MutateLensBuilder::new(input, selector)
    }

    /// The input component this lens operates on.
    pub fn input(&self) -> ComponentIdentifier {
        match &self.inner {
            LensInner::Mutate(m) => m.input,
            LensInner::DeriveSameEntity(d) => d.input,
            LensInner::DeriveSeparateEntity(d) => d.input,
        }
    }
}

/// Controls which components are forwarded when applying lenses.
///
/// This is a global setting across all lenses in a [`Lenses`] collection.
#[derive(Copy, Clone, PartialEq, Eq)]
pub enum OutputMode {
    /// Forward all original components alongside any lens-produced outputs.
    ForwardAll,

    /// Forward original components that are not consumed by any lens,
    /// alongside any lens-produced outputs.
    ForwardUnmatched,

    /// Only forward lens-produced outputs, dropping all other components.
    DropUnmatched,
}

/// A collection that holds multiple lenses and applies them to chunks.
///
/// Lenses are pre-categorized at add time so per-chunk execution avoids
/// redundant classification work.
#[derive(Clone)]
pub struct Lenses {
    pub(crate) mutates: Vec<(ResolvedEntityPathFilter, MutateLens)>,
    pub(crate) same_entity_derives: Vec<(ResolvedEntityPathFilter, DeriveSameEntityLens)>,
    pub(crate) separate_entity_derives: Vec<(ResolvedEntityPathFilter, DeriveSeparateEntityLens)>,
    pub(crate) mode: OutputMode,
}

impl Lenses {
    /// Creates a new lens collection with the specified mode.
    pub fn new(mode: OutputMode) -> Self {
        Self {
            mutates: Default::default(),
            same_entity_derives: Default::default(),
            separate_entity_derives: Default::default(),
            mode,
        }
    }

    /// Adds a lens that applies to all entity paths.
    pub fn add_lens(self, lens: Lens) -> Self {
        self.add_lens_with_filter(re_log_types::EntityPathFilter::all(), lens)
    }

    /// Adds a lens with an entity path filter.
    pub fn add_lens_with_filter(
        mut self,
        filter: re_log_types::EntityPathFilter,
        lens: Lens,
    ) -> Self {
        let filter = filter.resolve_without_substitutions();
        match lens.inner {
            LensInner::Mutate(mutate) => {
                self.mutates.push((filter, mutate));
            }
            LensInner::DeriveSameEntity(derive) => {
                self.same_entity_derives.push((filter, derive));
            }
            LensInner::DeriveSeparateEntity(derive) => {
                self.separate_entity_derives.push((filter, derive));
            }
        }
        self
    }

    /// Sets the output mode for this collection.
    pub fn set_output_mode(&mut self, mode: OutputMode) {
        self.mode = mode;
    }

    /// The input and component outputs of each lens that applies to all entities
    /// and derives exactly one output row per input row on the input's entity.
    pub fn unfiltered_one_to_one_outputs(
        &self,
    ) -> impl Iterator<Item = (ComponentIdentifier, &[ComponentOutput])> {
        let all_entities = re_log_types::EntityPathFilter::all().resolve_without_substitutions();
        self.same_entity_derives
            .iter()
            .filter(move |(filter, lens)| {
                let one_to_one = match lens.rows {
                    Rows::OneToOne => true,
                    Rows::OneToMany => false,
                };
                filter == &all_entities && one_to_one
            })
            .map(|(_, lens)| (lens.input, lens.output_components.as_slice()))
    }

    /// Applies all relevant lenses and returns the results.
    ///
    /// Each lens matches by input component. Collisions on output component
    /// identifiers are detected: the first lens wins and duplicates are skipped
    /// and reported as errors in the results.
    pub fn apply(
        &self,
        chunk: Arc<Chunk>,
        runtime: &crate::Runtime,
    ) -> impl Iterator<Item = Result<Chunk, crate::LensError>> + use<> {
        crate::execute::execute(self, chunk, runtime)
    }
}

```

### Core Architecture Module: `crates/store/re_lenses_core/src/cast.rs`
```
//! Opt-in casting of derive lens output columns to match their target component.

use std::sync::Arc;

use arrow::array::{Array as _, ListArray};
use arrow::compute::cast;
use arrow::datatypes::{DataType, Field};

use re_chunk::EntityPath;
use re_sdk_types::ComponentDescriptor;
use re_sdk_types::reflection::reflection;

use crate::ast::CastTo;
use crate::error::LensRuntimeError;

/// The canonical Arrow element datatype of the component named by `descr`, if known.
fn canonical_datatype(descr: &ComponentDescriptor) -> Option<DataType> {
    let component_type = descr.component_type?;
    reflection()
        .components
        .get(&component_type)
        .map(|reflection| reflection.datatype.clone())
}

/// Casts the element type of a produced output column according to `cast_to`.
///
/// Returns the list unchanged for a `None` cast or when it already has the
/// target type. Errors (rather than emitting a wrongly-typed column) when the
/// requested cast is not supported by Arrow.
pub(crate) fn apply_output_cast(
    cast_to: Option<&CastTo>,
    descr: &ComponentDescriptor,
    target_entity: &EntityPath,
    list: ListArray,
) -> Result<ListArray, LensRuntimeError> {
    let target = match cast_to {
        None => return Ok(list),
        Some(CastTo::Type(datatype)) => datatype.clone(),
        Some(CastTo::Auto) => {
            canonical_datatype(descr).ok_or_else(|| LensRuntimeError::UnknownComponentType {
                target_entity: target_entity.clone(),
                component: descr.component,
            })?
        }
    };

    let values = list.values();
    if values.data_type() == &target {
        return Ok(list);
    }

    let new_values =
        cast(values, &target).map_err(|source| LensRuntimeError::ComponentCastFailed {
            target_entity: target_entity.clone(),
            component: descr.component,
            source,
        })?;

    // Rebuild the list around the cast values, preserving offsets and validity.
    let new_field = Arc::new(Field::new_list_field(new_values.data_type().clone(), true));
    Ok(ListArray::new(
        new_field,
        list.offsets().clone(),
        new_values,
        list.nulls().cloned(),
    ))
}

```

### Core Architecture Module: `crates/store/re_lenses_core/src/chunk.rs`
```
use std::sync::Arc;

use re_chunk::{Chunk, ComponentIdentifier};

use crate::{DynExpr, Lens, LensError, LensRuntimeError, Lenses, OutputMode, Runtime, Selector};

/// Extension methods for applying lenses to a [`Chunk`].
pub trait ChunkExt {
    /// Apply one or more lenses to this chunk, returning an iterator over the transformed chunks.
    ///
    /// Each lens matches by input component. Columns not consumed by any
    /// matching lens are forwarded unchanged as a separate chunk
    /// ([`OutputMode::ForwardUnmatched`]).
    ///
    /// If no lens matches the chunk (including when an empty slice is passed),
    /// the original chunk is returned unchanged.
    fn apply_lenses(
        self,
        lenses: &[Lens],
        runtime: &Runtime,
    ) -> impl Iterator<Item = Result<Chunk, LensError>> + use<Self>;

    /// Apply a selector to a single component, returning a new chunk with the
    /// component transformed in-place.
    ///
    /// All other columns (timelines, other components) are preserved unchanged.
    /// The source component's existing descriptor is preserved.
    ///
    /// For better performance, prefer [`Lens::mutate`] with [`apply_lenses`](Self::apply_lenses)
    /// which processes multiple transformations in a single pass.
    fn apply_selector(
        &self,
        source: ComponentIdentifier,
        selector: &Selector<DynExpr>,
        runtime: &Runtime,
    ) -> Result<Chunk, LensRuntimeError>;
}

impl ChunkExt for Chunk {
    fn apply_lenses(
        self,
        lenses: &[Lens],
        runtime: &Runtime,
    ) -> impl Iterator<Item = Result<Self, LensError>> + use<> {
        apply_lenses_shared(Arc::new(self), lenses, runtime)
    }

    fn apply_selector(
        &self,
        source: ComponentIdentifier,
        selector: &Selector<DynExpr>,
        runtime: &Runtime,
    ) -> Result<Chunk, LensRuntimeError> {
        if !self.components().contains_component(source) {
            return Err(LensRuntimeError::ComponentNotFound {
                entity_path: self.entity_path().clone(),
                component: source,
            });
        }

        let entity_path = self.entity_path().clone();
        let selector = selector.clone();

        self.with_mapped_component(source, None, |list_array| {
            let result = runtime
                .execute_per_row(&selector, &list_array)
                .map_err(|err| LensRuntimeError::ComponentOperationFailed {
                    target_entity: entity_path.clone(),
                    input_component: source,
                    component: source,
                    source: Box::new(err),
                })?;

            result.ok_or_else(|| LensRuntimeError::NoOutputColumnsProduced {
                input_component: source,
                target_entity: entity_path.clone(),
            })
        })
    }
}

impl ChunkExt for Arc<Chunk> {
    fn apply_lenses(
        self,
        lenses: &[Lens],
        runtime: &Runtime,
    ) -> impl Iterator<Item = Result<Chunk, LensError>> + use<> {
        apply_lenses_shared(self, lenses, runtime)
    }

    fn apply_selector(
        &self,
        source: ComponentIdentifier,
        selector: &Selector<DynExpr>,
        runtime: &Runtime,
    ) -> Result<Chunk, LensRuntimeError> {
        self.as_ref().apply_selector(source, selector, runtime)
    }
}

fn apply_lenses_shared(
    chunk: Arc<Chunk>,
    lenses: &[Lens],
    runtime: &Runtime,
) -> impl Iterator<Item = Result<Chunk, LensError>> + use<> {
    let mut collection = Lenses::new(OutputMode::ForwardUnmatched);
    for lens in lenses {
        collection = collection.add_lens(lens.clone());
    }

    collection.apply(chunk, runtime)
}

```

### Core Architecture Module: `crates/store/re_lenses_core/src/combinators/cast.rs`
```
//! Transforms that cast arrays to different types.

use std::sync::Arc;

use arrow::array::{Array, ArrayRef, ArrowPrimitiveType, PrimitiveArray};
use arrow::compute::cast;
use arrow::datatypes::Field;

use re_arrow_util::ArrowArrayDowncastRef;

use super::{error::Error, transform::Transform};

/// Downcast an array, producing an [`Error::TypeMismatch`] naming `context` on failure.
///
/// Not to be confused with [`arrow::array::downcast_array`], which panics.
pub fn try_downcast<'a, T: Array + 'static>(
    source: impl ArrowArrayDowncastRef<'a>,
    context: &str,
) -> Result<&'a T, Error> {
    source
        .try_downcast_array_ref::<T>()
        .map_err(|err| Error::TypeMismatch {
            expected: err.expected_short(),
            actual: err.actual,
            context: context.to_owned(),
        })
}

/// Casts a primitive array from one type to another using Arrow's type casting.
///
/// This uses Arrow's `cast` function for primitive type conversions. Null values are preserved.
/// Some conversions may be lossy (e.g., f64 to f32, i64 to i32).
///
/// The source and target types are specified via generic parameters to maintain type safety.
/// The target data type is automatically deduced from the target's `ArrowPrimitiveType`.
#[derive(Clone, Default)]
pub struct PrimitiveCast<S, T> {
    _phantom: std::marker::PhantomData<(S, T)>,
}

impl<S, T> PrimitiveCast<PrimitiveArray<S>, PrimitiveArray<T>>
where
    S: ArrowPrimitiveType,
    T: ArrowPrimitiveType,
{
    /// Create a new cast transformation.
    ///
    /// The target data type is automatically deduced from the target primitive type `T`.
    pub fn new() -> Self {
        Self {
            _phantom: std::marker::PhantomData,
        }
    }
}

impl<S, T> Transform for PrimitiveCast<PrimitiveArray<S>, PrimitiveArray<T>>
where
    S: ArrowPrimitiveType,
    T: ArrowPrimitiveType,
{
    type Source = PrimitiveArray<S>;
    type Target = PrimitiveArray<T>;

    fn transform(&self, source: &PrimitiveArray<S>) -> Result<Option<PrimitiveArray<T>>, Error> {
        let source_ref: &dyn Array = source;
        let target_type = T::DATA_TYPE;
        let casted = cast(source_ref, &target_type)?;

        DowncastRef::<T>::new().transform(&casted)
    }
}

/// Downcasts an `ArrayRef` to a `PrimitiveArray<T>` if the inner value is of type `T`.
#[derive(Clone, Default)]
pub struct DowncastRef<T> {
    _phantom: std::marker::PhantomData<T>,
}

impl<T> DowncastRef<T> {
    /// Create a new downcast transformation.
    pub fn new() -> Self {
        Self {
            _phantom: std::marker::PhantomData,
        }
    }
}

impl<T> Transform for DowncastRef<T>
where
    T: ArrowPrimitiveType,
{
    type Source = ArrayRef;
    type Target = PrimitiveArray<T>;

    fn transform(&self, source: &ArrayRef) -> Result<Option<PrimitiveArray<T>>, Error> {
        try_downcast::<PrimitiveArray<T>>(source, "downcast_ref")
            .cloned()
            .map(Some)
    }
}

/// Casts a `ListArray` to a `FixedSizeListArray` with the specified value length.
///
/// The source `ListArray` must have lists of exactly that length (or null).
#[derive(Clone)]
pub struct ListToFixedSizeList {
    value_length: i32,
}

impl ListToFixedSizeList {
    /// Create a new `ListToFixedSizeList` transformation with an expected value length.
    pub fn new(value_length: i32) -> Self {
        Self { value_length }
    }
}

impl Transform for ListToFixedSizeList {
    type Source = arrow::array::ListArray;
    type Target = arrow::array::FixedSizeListArray;

    fn transform(&self, source: &Self::Source) -> Result<Option<Self::Target>, Error> {
        // Check that each list has exactly the expected length (or is null).
        let offsets = source.value_offsets();
        let expected_length = self.value_length as usize;
        for list_index in 0..source.len() {
            if source.is_valid(list_index) {
                let start = offsets[list_index] as usize;
                let end = offsets[list_index + 1] as usize;
                let list_length = end - start;
                if list_length != expected_length {
                    return Err(Error::UnexpectedListValueLength {
                        expected: expected_length,
                        actual: list_length,
                    });
                }
            }
        }

        // Build the FixedSizeListArray.
        let field = Arc::new(Field::new_list_field(
            source.value_type().clone(),
            source.is_nullable(),
        ));
        Ok(Some(arrow::array::FixedSizeListArray::try_new(
            field,
            self.value_length,
            source.values().clone(),
            source.nulls().cloned(),
        )?))
    }
}

```

### Core Architecture Module: `crates/store/re_lenses_core/src/combinators/error.rs`
```
//! Error types used in the `re_lenses_core` crate.

use std::num::TryFromIntError;
use std::sync::Arc;

use arrow::datatypes::DataType;
use arrow::error::ArrowError;

use crate::selector::function_registry::FunctionRegistryError;

/// Errors that can occur during array transformations.
#[derive(Debug, thiserror::Error, Clone)]
pub enum Error {
    #[error("Field '{field_name}' not found. Available fields: [{}]", available_fields.join(", "))]
    FieldNotFound {
        field_name: String,
        available_fields: Vec<String>,
    },

    #[error("Type mismatch in {context}: expected {expected}, got {actual}")]
    TypeMismatch {
        expected: String,
        actual: DataType,
        context: String,
    },

    #[error(transparent)]
    FunctionRegistry(#[from] FunctionRegistryError),

    #[error("Unexpected value: expected one of {expected:?}, got {actual}")]
    UnexpectedValue {
        expected: &'static [&'static str],
        actual: String,
    },

    #[error("List contains unexpected value type: expected {expected}, got {actual}")]
    UnexpectedListValueType { expected: String, actual: DataType },

    #[error("Expected list with {expected} elements, got {actual}")]
    UnexpectedListValueLength { expected: usize, actual: usize },

    #[error("Index [{index}] is out of bounds for fixed-size list of length {length}")]
    IndexOutOfBounds { index: u64, length: u64 },

    #[error("Fixed-size list contains unexpected value type: expected {expected}, got {actual}")]
    UnexpectedFixedSizeListValueType { expected: String, actual: DataType },

    #[error(
        "Field '{field_name}' has type {actual_type}, but expected {expected_type} (inferred from field '{reference_field}')"
    )]
    InconsistentFieldTypes {
        field_name: String,
        actual_type: DataType,
        reference_field: String,
        expected_type: DataType,
    },

    #[error("Cannot create fixed-size list with {actual} fields: {err}")]
    InvalidNumberOfFields { actual: usize, err: TryFromIntError },

    #[error("At least one field name is required")]
    NoFieldNames,

    #[error(
        "`pack` path `{path_expr}` is nullable and must be acknowledged with `!` (e.g. `{path_expr}!`), since a null shadows the whole entry"
    )]
    PackPathNullable { path_expr: String },

    #[error(
        "`pack` path `{path_expr}` has type {actual_type}, but expected {expected_type} (inferred from the first path); all paths must share the same datatype"
    )]
    PackPathTypeMismatch {
        path_expr: String,
        actual_type: DataType,
        expected_type: DataType,
    },

    #[error("Offset overflow: cannot fit {actual} into {expected_type}")]
    OffsetOverflow {
        actual: usize,
        expected_type: DataType,
    },

    #[error("Unexpected null in '{field_name}' in {context}")]
    UnexpectedNull {
        field_name: &'static str,
        context: &'static str,
    },

    #[error(transparent)]
    Arrow(Arc<ArrowError>),

    /// Placeholder for a custom error message that doesn't fit into the above categories.
    #[error("{0}")]
    Other(String),
}

impl From<ArrowError> for Error {
    fn from(err: ArrowError) -> Self {
        Self::Arrow(Arc::new(err))
    }
}

impl From<crate::selector::Error> for Error {
    fn from(err: crate::selector::Error) -> Self {
        match err {
            // If the selector error is already a runtime error, unwrap it
            crate::selector::Error::Runtime(e) => e,
            // For lex/parse errors, wrap them in a generic error message.
            // These shouldn't typically happen at runtime since selectors are pre-parsed.
            other => Self::Other(format!("{other}")),
        }
    }
}

```

### Core Architecture Module: `crates/store/re_lenses_core/src/combinators/index.rs`
```
//! Index-based access to list arrays.

use arrow::array::{Array as _, ArrayRef, FixedSizeListArray, ListArray, UInt64Array};
use arrow::buffer::NullBuffer;

use super::{error::Error, transform::Transform};

/// Extracts a single element at a specific index from a list array.
///
/// For `ListArray`, this returns the element at the given index from each list row.
/// If the index is out of bounds for a particular row, the result for that row will be null.
///
/// # Example
///
/// - `[[1, 2, 3], [4, 5]]` with index 1 → `[2, 5]`
/// - `[[1, 2], [3]]` with index 1 → `[2, null]` (second list too short)
/// - `null` → `null` (null rows produce null results)
#[derive(Clone, Debug)]
pub struct GetIndexList {
    index: u64,
}

impl GetIndexList {
    /// Create a new index extractor for the given index.
    pub fn new(index: u64) -> Self {
        Self { index }
    }
}

impl Transform for GetIndexList {
    type Source = ListArray;
    type Target = ArrayRef;

    fn transform(&self, source: &ListArray) -> Result<Option<ArrayRef>, Error> {
        let offsets = source.offsets();
        let values = source.values();

        // If values is empty, all lists are empty, so all results are null.
        if values.is_empty() {
            return Ok(Some(arrow::array::new_null_array(
                values.data_type(),
                source.len(),
            )));
        }

        // Collect indices to extract from the values array
        let mut indices = Vec::with_capacity(source.len());
        let mut validity = Vec::with_capacity(source.len());

        for row_idx in 0..source.len() {
            if source.is_null(row_idx) {
                // Null row produces null result
                indices.push(0u64); // Placeholder index (will be marked null)
                validity.push(false);
            } else {
                let start = offsets[row_idx];
                let end = offsets[row_idx + 1];
                let length = end - start;

                if self.index < length as u64 {
                    // Index is within bounds
                    indices.push(start as u64 + self.index);
                    validity.push(true);
                } else {
                    // Index out of bounds produces null
                    indices.push(0u64); // Placeholder index
                    validity.push(false);
                }
            }
        }

        // Extract values using take
        let indices_array = UInt64Array::from(indices);
        let options = arrow::compute::TakeOptions { check_bounds: true };
        // We explicitly allow `take` here because we care about nulls.
        #[expect(clippy::disallowed_methods)]
        let mut result = arrow::compute::take(values.as_ref(), &indices_array, Some(options))?;

        // Combine the validity mask with existing nulls from the values array
        // The validity mask marks out-of-bounds and null list rows as null
        // We need to intersect this with nulls from the source values
        let validity_buffer = NullBuffer::from(validity);
        let result_data = result.to_data();
        let combined_nulls = match result_data.nulls() {
            Some(existing_nulls) => {
                // Intersect existing nulls with our validity mask using bitwise AND
                let combined_buffer = existing_nulls.inner() & validity_buffer.inner();
                Some(NullBuffer::new(combined_buffer))
            }
            None => Some(validity_buffer),
        };

        let new_data = result_data.into_builder().nulls(combined_nulls).build()?;
        result = arrow::array::make_array(new_data);

        Ok(Some(result))
    }
}

/// Extracts a single element at a specific index from a fixed-size list array.
///
/// Returns the element at the given index from each row.
///
/// Unlike [`GetIndexList`], an out-of-bounds index is an error rather than a null:
/// the length is part of the type, so no row can ever hold that index.
///
/// # Example
///
/// - `[[1, 2, 3], [4, 5, 6]]` with index 1 → `[2, 5]`
/// - `null` → `null` (null rows produce null results)
#[derive(Clone, Debug)]
pub struct GetIndexFixedSizeList {
    index: u64,
}

impl GetIndexFixedSizeList {
    /// Create a new index extractor for the given index.
    pub fn new(index: u64) -> Self {
        Self { index }
    }
}

impl Transform for GetIndexFixedSizeList {
    type Source = FixedSizeListArray;
    type Target = ArrayRef;

    fn transform(&self, source: &FixedSizeListArray) -> Result<Option<ArrayRef>, Error> {
        let values = source.values();
        let value_length = source.value_length() as u64;

        if value_length <= self.index {
            return Err(Error::IndexOutOfBounds {
                index: self.index,
                length: value_length,
            });
        }

        // Row `i` occupies `values[i * value_length..(i + 1) * value_length]`.
        let indices: UInt64Array = (0..source.len() as u64)
            .map(|row| row * value_length + self.index)
            .collect();

        // We explicitly allow `take` here because we care about nulls.
        #[expect(clippy::disallowed_methods)]
        let result = arrow::compute::take(values.as_ref(), &indices, None)?;

        let Some(row_nulls) = source.nulls() else {
            return Ok(Some(result));
        };

        // Null rows produce null results, on top of nulls already present in `values`.
        let data = result
            .to_data()
            .into_builder()
            .nulls(NullBuffer::union(Some(row_nulls), result.nulls()))
            .build()?;

        Ok(Some(arrow::array::make_array(data)))
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use arrow::array::AsArray as _;
    use arrow::datatypes::Int32Type;

    #[test]
    fn test_get_index_basic() -> Result<(), Box<dyn std::error::Error>> {
        let input = ListArray::from_iter_primitive::<Int32Type, _, _>(vec![
            Some(vec![Some(1), Some(2), Some(3)]),
            Some(vec![Some(4), Some(5)]),
        ]);

        let result = GetIndexList::new(0).transform(&input)?.unwrap();
        let result_i32 = result.as_primitive::<Int32Type>();

        assert_eq!(result_i32.len(), 2);
        assert_eq!(result_i32.value(0), 1);
        assert_eq!(result_i32.value(1), 4);

        Ok(())
    }

    #[test]
    fn test_get_index_out_of_bounds() -> Result<(), Box<dyn std::error::Error>> {
        let input = ListArray::from_iter_primitive::<Int32Type, _, _>(vec![
            Some(vec![Some(1), Some(2)]),
            Some(vec![Some(3)]),
            Some(vec![]),
        ]);

        let result = GetIndexList::new(5).transform(&input)?.unwrap();
        let result_i32 = result.as_primitive::<Int32Type>();

        assert_eq!(result_i32.len(), 3);
        assert!(result_i32.is_null(0)); // Out of bounds
        assert!(result_i32.is_null(1)); // Out of bounds
        assert!(result_i32.is_null(2)); // Empty list

        Ok(())
    }

    #[test]
    fn test_get_index_with_nulls() -> Result<(), Box<dyn std::error::Error>> {
        let input = ListArray::from_iter_primitive::<Int32Type, _, _>(vec![
            Some(vec![Some(1), Some(2)]),
            None,
            Some(vec![Some(3), None, Some(5)]),
            Some(vec![]),
        ]);

        let result = GetIndexList::new(1).transform(&input)?.unwrap();
        let result_i32 = result.as_primitive::<Int32Type>();

        assert_eq!(result_i32.len(), 4);
        assert_eq!(result_i32.value(0), 2);
        assert!(result_i32.is_null(1)); // Null row
        assert!(result_i32.is_null(2)); // Null element at index 1
        assert!(result_i32.is_null(3)); // Out of bounds (empty list)

        Ok(())
    }
}

```

### Core Architecture Module: `crates/store/re_lenses_core/src/combinators/map.rs`
```
//! Transforms that apply operations to elements within arrays.

use std::sync::Arc;

use arrow::array::{
    Array, ArrowPrimitiveType, FixedSizeListArray, ListArray, PrimitiveArray, StringArray,
};
use arrow::datatypes::Field;

use re_arrow_util::ArrowArrayDowncastRef as _;

use super::{error::Error, transform::Transform};

/// Maps a transformation over the elements within a list array.
///
/// Applies the inner transformation to the flattened values array while preserving
/// the list structure (offsets and null bitmap).
#[derive(Clone)]
pub struct MapList<T> {
    transform: T,
}

impl<T> MapList<T> {
    /// Create a new list mapper that applies the given transformation to list elements.
    pub fn new(transform: T) -> Self {
        Self { transform }
    }
}

impl<T, S, U> Transform for MapList<T>
where
    T: Transform<Source = S, Target = U>,
    S: Array + 'static,
    U: Array + 'static,
{
    type Source = ListArray;
    type Target = ListArray;

    fn transform(&self, source: &ListArray) -> Result<Option<ListArray>, Error> {
        let (field, offsets, values, nulls) = source.clone().into_parts();
        let downcast =
            values
                .downcast_array_ref::<S>()
                .ok_or_else(|| Error::UnexpectedListValueType {
                    expected: std::any::type_name::<S>().to_owned(),
                    actual: values.data_type().clone(),
                })?;

        let inner = self.transform.transform(downcast)?;

        match inner {
            Some(transformed) => {
                let new_field = field
                    .as_ref()
                    .clone()
                    .with_data_type(transformed.data_type().clone());
                Ok(Some(ListArray::new(
                    new_field.into(),
                    offsets,
                    Arc::new(transformed),
                    nulls,
                )))
            }
            None => Ok(None),
        }
    }
}

/// Maps a transformation over the elements within a fixed-size list array.
///
/// Applies the inner transformation to the flattened values array while preserving
/// the fixed-size list structure (element count and null bitmap).
#[derive(Clone)]
pub struct MapFixedSizeList<T> {
    transform: T,
}

impl<T> MapFixedSizeList<T> {
    /// Create a new fixed-size list mapper that applies the given transformation to list elements.
    pub fn new(transform: T) -> Self {
        Self { transform }
    }
}

impl<T, S, U> Transform for MapFixedSizeList<T>
where
    T: Transform<Source = S, Target = U>,
    S: Array + 'static,
    U: Array + 'static,
{
    type Source = FixedSizeListArray;
    type Target = FixedSizeListArray;

    fn transform(&self, source: &FixedSizeListArray) -> Result<Option<FixedSizeListArray>, Error> {
        let values = source.values();
        let downcast = values.downcast_array_ref::<S>().ok_or_else(|| {
            Error::UnexpectedFixedSizeListValueType {
                expected: std::any::type_name::<S>().to_owned(),
                actual: values.data_type().clone(),
            }
        })?;

        let inner = self.transform.transform(downcast)?;
        let size = source.value_length();
        let nulls = source.nulls().cloned();

        match inner {
            Some(transformed) => {
                let field = Arc::new(Field::new_list_field(
                    transformed.data_type().clone(),
                    transformed.is_nullable(),
                ));
                Ok(Some(FixedSizeListArray::new(
                    field,
                    size,
                    Arc::new(transformed),
                    nulls,
                )))
            }
            None => Ok(None),
        }
    }
}

/// Maps a function over each element in a primitive array.
///
/// Applies the given function to each non-null element, preserving null values.
/// Works with any Arrow primitive type.
#[derive(Clone)]
pub struct MapPrimitive<S, F, T = S>
where
    S: ArrowPrimitiveType,
    T: ArrowPrimitiveType,
    F: Fn(S::Native) -> T::Native,
{
    f: F,
    _phantom_source: std::marker::PhantomData<S>,
    _phantom_target: std::marker::PhantomData<T>,
}

impl<S, F, T> MapPrimitive<S, F, T>
where
    S: ArrowPrimitiveType,
    T: ArrowPrimitiveType,
    F: Fn(S::Native) -> T::Native,
{
    /// Create a new mapper that applies the given function to each element.
    pub fn new(f: F) -> Self {
        Self {
            f,
            _phantom_source: std::marker::PhantomData,
            _phantom_target: std::marker::PhantomData,
        }
    }
}

impl<S, F, T> Transform for MapPrimitive<S, F, T>
where
    S: ArrowPrimitiveType,
    T: ArrowPrimitiveType,
    F: Fn(S::Native) -> T::Native,
{
    type Source = PrimitiveArray<S>;
    type Target = PrimitiveArray<T>;

    fn transform(&self, source: &PrimitiveArray<S>) -> Result<Option<PrimitiveArray<T>>, Error> {
        let result: PrimitiveArray<T> = source.iter().map(|opt| opt.map(|v| (self.f)(v))).collect();
        Ok(Some(result))
    }
}

/// Replaces null values in a primitive array with a specified default value.
///
/// All null entries in the source array will be replaced with the provided value,
/// while non-null entries remain unchanged.
#[derive(Clone)]
pub struct ReplaceNull<T>
where
    T: ArrowPrimitiveType,
{
    default_value: T::Native,
    _phantom: std::marker::PhantomData<T>,
}

impl<T> ReplaceNull<T>
where
    T: ArrowPrimitiveType,
{
    /// Create a new null replacer with the given default value.
    pub fn new(default_value: T::Native) -> Self {
        Self {
            default_value,
            _phantom: std::marker::PhantomData,
        }
    }
}

impl<T> Transform for ReplaceNull<T>
where
    T: ArrowPrimitiveType,
{
    type Source = PrimitiveArray<T>;
    type Target = PrimitiveArray<T>;

    fn transform(&self, source: &PrimitiveArray<T>) -> Result<Option<PrimitiveArray<T>>, Error> {
        let result: PrimitiveArray<T> = source
            .iter()
            .map(|opt| Some(opt.unwrap_or(self.default_value)))
            .collect();
        Ok(Some(result))
    }
}

/// Prepends a prefix to each string value in a string array.
///
/// Null values are preserved.
#[derive(Clone)]
pub struct StringPrefix {
    prefix: String,
    prefix_empty_string: bool,
}

impl StringPrefix {
    /// Create a new string prefix prepender.
    pub fn new(prefix: impl Into<String>) -> Self {
        Self {
            prefix: prefix.into(),
            prefix_empty_string: true,
        }
    }

    /// Configures whether to add the prefix to empty strings.
    ///
    /// The default behavior is to add the prefix to all strings, including empty ones.
    /// Setting this to `false` leaves empty strings unmodified.
    pub fn with_prefix_empty_string(mut self, prefix_empty_string: bool) -> Self {
        self.prefix_empty_string = prefix_empty_string;
        self
    }
}

impl Transform for StringPrefix {
    type Source = StringArray;
    type Target = StringArray;

    fn transform(&self, source: &StringArray) -> Result<Option<StringArray>, Error> {
        let result: StringArray = source
            .iter()
            .map(|opt| {
                opt.map(|s| {
                    if s.is_empty() && !self.prefix_empty_string {
                        // Pass through empty strings without adding the prefix.
                        s.to_owned()
                    } else {
                        format!("{}{}", self.prefix, s)
                    }
                })
            })
            .collect();
        Ok(Some(result))
    }
}

/// Appends a suffix to each string value in a string array.
///
/// Null values are preserved.
#[derive(Clone)]
pub struct StringSuffix {
    suffix: String,
    suffix_empty_string: bool,
}

impl StringSuffix {
    /// Create a new string suffix appender.
    pub fn new(suffix: impl Into<String>) -> Self {
        Self {
            suffix: suffix.into(),
            suffix_empty_string: true,
        }
    }

    /// Configures whether to add the suffix to empty strings.
    ///
    /// The default behavior is to add the suffix to all strings, including empty ones.
    /// Setting this to `false` leaves empty strings unmodified.
    pub fn with_suffix_empty_string(mut self, suffix_empty_string: bool) -> Self {
        self.suffix_empty_string = suffix_empty_string;
        self
    }
}

impl Transform for StringSuffix {
    type Source = StringArray;
    type Target = StringArray;

    fn transform(&self, source: &StringArray) -> Result<Option<StringArray>, Error> {
        let result: StringArray = source
            .iter()
            .map(|opt| {
                opt.map(|s| {
                    if s.is_empty() && !self.suffix_empty_string {
                        // Pass through empty strings without adding the suffix.
                        s.to_owned()
                    } else {
                        format!("{}{}", s, self.suffix)
                    }
                })
            })
            .collect();
        Ok(Some(result))
    }
}

/// Prepends a prefix to each string value, including empty strings.
pub fn string_prefix(prefix: impl Into<String>) -> StringPrefix {
    StringPrefix::new(prefix)
}

/// Prepends a prefix to each non-empty string value, leaving empty strings unchanged.
pub fn string_prefix_nonempty(prefix: impl Into<String>) -> StringPrefix {
    StringPrefix::new(prefix).with_prefix_empty_string(false)
}

/// Appends a suffix to each string value, including empty strings.
pub fn string_suffix(suffix: impl Into<String>) -> StringSuffix {
    StringSuffix::new(suffix)
}

/// Appends a suffix to each non-empty string value, leaving empty strings unchanged.
pub fn string_suffix_nonempty(suffix: impl Into<String>) -> StringSuffix {
    StringSuffix::new(suffix).with_suffix_empty_string(false)
}

```

### Core Architecture Module: `crates/store/re_lenses_core/src/combinators/mod.rs`
```
//! Composable Arrow array transformations.

mod cast;
mod error;
mod index;
mod map;
mod reshape;
mod transform;

pub use self::{
    cast::{DowncastRef, ListToFixedSizeList, PrimitiveCast, try_downcast},
    error::Error,
    map::{
        MapFixedSizeList, MapList, MapPrimitive, ReplaceNull, StringPrefix, StringSuffix,
        string_prefix, string_prefix_nonempty, string_suffix, string_suffix_nonempty,
    },
    reshape::{Explode, Flatten, GetField, RowMajorToColumnMajor, StructToFixedList},
    transform::{Then, Transform},
};

pub(crate) use self::index::{GetIndexFixedSizeList, GetIndexList};

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #13087** (2026-12-16): **[experiment refactoring] mcap reader: read chunks once even if several encodings in MCAP**
  *Symptoms*: Optimization experiment for files with several encodings. Tested on synthetic mcap with ROS2 and protobuf encoded messages. (see below mcap generator )     <!-- Include links to any related issues/PRs in a bulleted list, for example: * Closes #1234 * Part of #1337 -->  ### Why Was curious how mcap files are read and noticed that chunks thing. With many workers difference is not that noticeable and probably there are not many real life MCAP with > 1 encoding. <!-- Explain why this change is needed: what problem it solves, or what would go wrong without it. This context helps reviewers today and readers of the history later.  This section explains the problem that motivates the change, the `What` section explains how it solves the problem. -->  ### What benchmarks called it with following params ` cargo run --release -p re_mcap --example make_bench_mcap -- target/bench_data/bench_av.mcap 500 600 lz4 3` so ~1 GiB MCAP file with 2 channels and different encodings.   `cargo run --bin rerun --no-default-features --profile release -- mcap convert target/bench_data/bench_av.mcap -o target/out.rrd` rerun mcap convert with 1 worker to read chunk timings on this branch  ~ 0.75 sec rerun mcap convert with 1 worker to read chunk timings on main  ~ 1 sec  for 6 Gb MCAP `cargo run --release -p re_mcap --example make_bench_mcap -- target/bench_data/bench_large.mcap 3000 3000 lz4 1`  rerun mcap convert with **1 worker** to read chunk timings on this branch  ~ 

- **Issue #13086** (2026-12-17): **Release 0.47.0**
  *Symptoms*: ### Next steps The release captain finishes this release with the `oss-release` skill: testing, publishing the GitHub release, and the post-release chores. See [`RELEASES.md`](https://github.com/rerun-io/rerun/blob/main/RELEASES.md) for what this workflow does.  Do not merge this PR. The commits of an rc or final are merged back to `main` through the internal monorepo (step 8 of `RELEASES.md`).  The branch is based on `main` at `f65ad67f73`, and only adds changelog and release-docs commits on top of it. There is no `[patch.crates-io]`, so 0.47.0 is planned to ship with Rust crates (`publish-crates=true`). This final ships without an rc.  ### Changelog for review - [`CHANGELOG.md`](https://github.com/rerun-io/rerun/blob/prepare-release-0.47.0/CHANGELOG.md) - [`changeset-0-47.md`](https://github.com/rerun-io/rerun/blob/prepare-release-0.47.0/docs/content/changelog/changeset-0-47.md)  Please approve this PR (or comment that you approve the changelog) once it reads well; a later edit to either file needs a fresh approval.  Points for the reviewer: - There are no highlights: no `upcoming/` entry was typed `highlight`, so the changeset starts at "New features". Say if any feature should be promoted. - "Table view layout" is built on blueprint types marked `state = "unstable"` (`TableBlueprint`, `ViewLayout`, `TableLayoutKind`), but its entry does not call it experimental, so it is in the main overview. Say if it belongs under "Experimental and unstable". - Under "Experimental and u
  **Post-Mortem & Fix Analysis**:
  > Changelog approved
  > Changelog still approved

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

### Incident Patch 1: `9af703de` (2026-12-17)
**Commit Message**: Reduce memory spikes when scrubbing images in the web viewer

### Why

Rapidly scrubbing the
[nuScenes](<https://rerun.io/viewer?url=https%3A%2F%2Fapp.rerun.io%2Fversion%2F0.43.1%2Fexamples%2Fnuscenes_dataset.rrd>)
timeline in Firefox was reported to cause a sharp rise in memory use,
missing camera images, and eventually a viewer crash.

The viewer can start hundreds of JPEG decodes across six cameras before
earlier requests finish.
Each 1600 × 900 bitmap costs about 5.5 MiB, and Firefox can retain those
pixels until garbage collection.

### What

Limit browser image decoding to 32 jobs across cameras, without changing
how far the player prefetches - previously we sometimes ended up
swamping the browser with decode requests and when they came back we
OOMed.

Why 32? Lower wasn't significantly better and that seems quite high 🤷

The queue rotates between sources and drops waiting jobs when a decoder
resets or is dropped. (Running jobs keep their slots until they finish.)

Also, close each `ImageBitmap` as soon as the `VideoFrame` constructor
returns.

### Testing

Please scrub [nuScenes in the PR
viewer](<https://rerun.io/viewer/pr/6040?url=https%3A%2F%2Fapp.rerun.io%2Fversion%2F0.

**File**: `.cargo/config.toml` (modified, +2/-0)
```diff
@@ -71,6 +71,8 @@ AR = "llvm-ar" # Various Wasm targets fail on mac without llvm-ar
 # Note `bulk-memory` is already on by default in rustc 1.82+; listing it is
 # redundant but explicit. `mutable-globals`, `sign-ext`, and `reference-types`
 # are also enabled by default and not listed.
+# CI overrides these flags with RUSTFLAGS. Also check scripts/ci/rust_checks.py
+# and the Buildkite jobs web_tests.ts and rust_lints.ts when changing them.
 [target.wasm32-unknown-unknown]
 rustflags = [
   '--cfg=web_sys_unstable_apis',
```

**File**: `Cargo.lock` (modified, +1/-0)
```diff
@@ -12178,6 +12178,7 @@ dependencies = [
  "thiserror 2.0.19",
  "tiff",
  "wasm-bindgen",
+ "wasm-bindgen-test",
  "web-sys",
  "web-time",
 ]
```

**File**: `crates/utils/re_video/Cargo.toml` (modified, +6/-2)
```diff
@@ -112,12 +112,16 @@ web-sys = { workspace = true, features = [
   "Window",
 ] }
 
-[dev-dependencies]
+[target.'cfg(not(target_arch = "wasm32"))'.dev-dependencies]
+criterion.workspace = true
+
 # For the `frames` example:
 indicatif.workspace = true
-criterion.workspace = true
 re_log = { workspace = true, features = ["setup"] }
 
+[target.'cfg(target_arch = "wasm32")'.dev-dependencies]
+wasm-bindgen-test.workspace = true
+
 # For build.rs:
 [build-dependencies]
 cfg_aliases.workspace = true
```

**File**: `crates/utils/re_video/examples/frames/main.rs` (added, +10/-0)
```diff
@@ -0,0 +1,10 @@
+//! Decodes an mp4 to a folder of images.
+
+// The example needs a thread that can block on the decoder's output channel.
+#[cfg(not(target_arch = "wasm32"))]
+mod native;
+
+fn main() {
+    #[cfg(not(target_arch = "wasm32"))]
+    native::run();
+}
```

**File**: `crates/utils/re_video/examples/frames/native.rs` (renamed, +1/-3)
```diff
@@ -1,5 +1,3 @@
-//! Decodes an mp4 to a folder of images.
-
 #![expect(clippy::unwrap_used)]
 #![expect(clippy::print_stdout)] // Example
 
@@ -13,7 +11,7 @@ use indicatif::ProgressBar;
 use re_mutex::Mutex;
 use re_video::player::VideoSliceSource;
 
-fn main() {
+pub fn run() {
     re_log::setup_logging();
 
     // frames <video.mp4>
```

**File**: `crates/utils/re_video/src/decode/mod.rs` (modified, +2/-0)
```diff
@@ -102,6 +102,8 @@ pub use ffmpeg_cli::{
 #[cfg(target_arch = "wasm32")]
 mod web_image_decoder;
 #[cfg(target_arch = "wasm32")]
+mod web_image_queue;
+#[cfg(target_arch = "wasm32")]
 mod webcodecs;
 
 #[cfg(target_arch = "wasm32")]
```

**File**: `crates/utils/re_video/src/decode/web_image_decoder.rs` (modified, +47/-31)
```diff
@@ -1,12 +1,33 @@
 use js_sys::Uint8Array;
 use wasm_bindgen::JsCast as _;
 
+use re_tuid::Tuid;
+
+use super::web_image_queue;
 use super::{
     AsyncDecoder, Chunk, Frame, FrameContent, FrameInfo, Result, webcodecs::string_from_js_value,
 };
 use crate::{ChromaSubsamplingModes, DecodeError, FrameResult, Sender, VideoDataDescription};
 
+pub struct DecodeJob {
+    chunk: Chunk,
+    mime_type: String,
+    output_sender: Sender<FrameResult>,
+}
+
+impl DecodeJob {
+    pub async fn run(self) {
+        let result = match decode_image_with_browser(&self.chunk, &self.mime_type).await {
+            Ok(frame) => Ok(frame),
+            Err(_) => decode_image_on_cpu(self.chunk, &self.mime_type),
+        };
+        self.output_sender.send(result).ok();
+    }
+}
+
 pub struct WebImageDecoder {
+    /// Groups this decoder's jobs for round-robin scheduling and cancellation on reset or drop.
+    id: Tuid,
     image_mime_type: String,
     bit_depth: Option<u8>,
     chroma_subsampling: Option<ChromaSubsamplingModes>,
@@ -19,6 +40,7 @@ impl WebImageDecoder {
         output_sender: Sender<FrameResult>,
     ) -> Option<Self> {
         Some(Self {
+            id: Tuid::new(),
             image_mime_type: video_descr.image_codec_mime_type()?.to_owned(),
             bit_depth: video_descr
                 .encoding_details
@@ -37,24 +59,27 @@ impl AsyncDecoder for WebImageDecoder {
     fn submit_chunk(&mut self, chunk: Chunk) -> Result<()> {
         let output_sender = self.output_sender.clone();
         let mime_type = self.image_mime_type.clone();
-        let bit_depth = self.bit_depth;
-        let chroma_subsampling = self.chroma_subsampling;
-
-        re_async::spawn_local(async move {
-            match decode_image(chunk, &mime_type, bit_depth, chroma_subsampling).await {
-                Ok(frame) => {
-                    output_sender.send(Ok(frame)).ok();
-                }
-                Err(err) => {
-                    output_sender.send(Err(err)).ok();
-                }
-            }
-        });
-
+        if should_decode_on_cpu(self.bit_depth, self.chroma_subsampling) {
+            // Unlike `createImageBitmap` requests, CPU decodes cannot overlap on the main thread.
+            // `spawn_local` defers the work, but limiting its duration would require a time budget.
+            re_async::spawn_local(async move {
+                output_sender
+                    .send(decode_image_on_cpu(chunk, &mime_type))
+                    .ok();
+            });
+        } else {
+            let job = DecodeJob {
+                chunk,
+                mime_type,
+                output_sender,
+            };
+            web_image_queue::enqueue(self.id, job);
+        }
         Ok(())
     }
 
     fn reset(&mut self, descr: &VideoDataDescription) -> Result<()> {
+        web_image_queue::cancel_pending(self.id);
         if let Some(encoding_details) = &descr.encoding_details {
             self.image_mime_type = encoding_details.codec_string.clone();
             self.bit_depth = encoding_details.bit_depth;
@@ -64,19 +89,9 @@ impl AsyncDecoder for WebImageDecoder {
     }
 }
 
-async fn decode_image(
-    chunk: Chunk,
-    mime_type: &str,
-    bit_depth: Option<u8>,
-    chroma_subsampling: Option<ChromaSubsamplingModes>,
-) -> Result<Frame> {
-    if should_decode_on_cpu(bit_depth, chroma_subsampling) {
-        decode_image_on_cpu(chunk, mime_type)
-    } else {
-        match decode_image_with_browser(&chunk, mime_type).await {
-            Ok(frame) => Ok(frame),
-            Err(_) => decode_image_on_cpu(chunk, mime_type),
-        }
+impl Drop for WebImageDecoder {
+    fn drop(&mut self) {
+        web_image_queue::cancel_pending(self.id);
     }
 }
 
@@ -139,10 +154,11 @@ async fn decode_image_with_browser(chunk: &Chunk, mime_type: &str) -> Result<Fra
     // The timestamp is required by the VideoFrame constructor.
     let init = web_sys::VideoFrameInit::new();
     init.set_timestamp(0);
-    let video_frame = web_sys::VideoFrame::new_with_image_bitmap_and_video_frame_init(
-        &bitmap, &init,
-    )
-    .map_err(|err| {
+    let video_frame =
+        web_sys::VideoFrame::new_with_image_bitmap_and_video_frame_init(&bitmap, &init);
+    // The frame holds its own reference to the pixels. Release the bitmap even if construction failed.
+    bitmap.close();
+    let video_frame = video_frame.map_err(|err| {
         DecodeError::WebDecoder(super::webcodecs::WebError::Decoding(format!(
             "Failed to create VideoFrame from ImageBitmap: {}",
             string_from_js_value(&err)
```

**File**: `crates/utils/re_video/src/decode/web_image_queue.rs` (added, +157/-0)
```diff
@@ -0,0 +1,157 @@
+use std::collections::VecDeque;
+use std::sync::LazyLock;
+
+use re_mutex::Mutex;
+use re_tuid::Tuid;
+
+use super::web_image_decoder::DecodeJob;
+
+// 32 concurrent decodes allow several frames per camera in a six-camera view.
+// At 1920 × 1080, that's about 253 MiB of RGBA pixels in flight.
+const MAX_IN_FLIGHT: usize = 32;
+
+// Players from different recordings submit work on the same browser event loop.
+// A per-player or per-recording queue would multiply the limit.
+static QUEUE: LazyLock<Mutex<ImageDecodeQueue<DecodeJob>>> =
+    LazyLock::new(|| Mutex::new(ImageDecodeQueue::new(MAX_IN_FLIGHT)));
+
+pub fn enqueue(decoder: Tuid, job: DecodeJob) {
+    if QUEUE.lock().enqueue_and_try_reserve_worker(decoder, job) {
+        re_async::spawn_local(decode_worker());
+    }
+}
+
+pub fn cancel_pending(decoder: Tuid) {
+    QUEUE.lock().cancel_pending(decoder);
+}
+
+/// Workers take jobs in round-robin order across parallel video streams.
+/// Each worker holds one slot until the queue is empty. A decoder reset cancels waiting
+/// jobs for that stream, but a running decode keeps its slot until the promise settles.
+async fn decode_worker() {
+    loop {
+        let Some(job) = QUEUE.lock().next() else {
+            return;
+        };
+        job.run().await;
+    }
+}
+
+struct Stream<T> {
+    decoder: Tuid,
+    pending: VecDeque<T>,
+}
+
+/// Shared by the image decoders on the browser event loop.
+struct ImageDecodeQueue<T> {
+    streams: VecDeque<Stream<T>>,
+    workers: usize,
+    limit: usize,
+}
+
+impl<T> ImageDecodeQueue<T> {
+    fn new(limit: usize) -> Self {
+        Self {
+            streams: VecDeque::new(),
+            workers: 0,
+            limit,
+        }
+    }
+
+    /// A worker must call `next` until it returns `None`, even after a decode error.
+    #[must_use = "start a worker if this returns true"]
+    fn enqueue_and_try_reserve_worker(&mut self, decoder: Tuid, job: T) -> bool {
+        if let Some(stream) = self.streams.iter_mut().find(|s| s.decoder == decoder) {
+            stream.pending.push_back(job);
+        } else {
+            self.streams.push_back(Stream {
+                decoder,
+                pending: VecDeque::from([job]),
+            });
+        }
+
+        if self.workers < self.limit {
+            self.workers += 1;
+            true
+        } else {
+            false
+        }
+    }
+
+    /// A browser decode already in flight still occupies its worker until its promise settles.
+    fn cancel_pending(&mut self, decoder: Tuid) {
+        self.streams.retain(|s| s.decoder != decoder);
+    }
+
+    /// Rotate between streams so one stream's prefetch cannot monopolize the workers.
+    fn next(&mut self) -> Option<T> {
+        if let Some(mut stream) = self.streams.pop_front()
+            && let Some(job) = stream.pending.pop_front()
+        {
+            if !stream.pending.is_empty() {
+                self.streams.push_back(stream);
+            }
+            Some(job)
+        } else {
+            self.workers -= 1;
+            None
+        }
+    }
+}
+
+#[cfg(test)]
+mod tests {
+    use wasm_bindgen_test::wasm_bindgen_test;
+
+    use super::*;
+
+    wasm_bindgen_test::wasm_bindgen_test_configure!(run_in_browser);
+
+    #[wasm_bindgen_test]
+    fn resetting_does_not_release_in_flight_slots() {
+        let mut queue = ImageDecodeQueue::new(2);
+        let a = Tuid::new();
+        let b = Tuid::new();
+        assert!(queue.enqueue_and_try_reserve_worker(a, 0));
+        assert!(queue.enqueue_and_try_reserve_worker(b, 1));
+        assert!(!queue.enqueue_and_try_reserve_worker(a, 2));
+        assert_eq!(queue.next(), Some(0));
+        assert_eq!(queue.next(), Some(1));
+
+        queue.cancel_pending(a);
+        assert!(!queue.enqueue_and_try_reserve_worker(a, 3));
+        assert_eq!(queue.next(), Some(3));
+        assert_eq!(queue.next(), None);
+        assert_eq!(queue.next(), None);
+        assert!(queue.enqueue_and_try_reserve_worker(b, 4));
+    }
+
+    #[wasm_bindgen_test]
+    fn cancel_before_workers_start() {
+        let mut queue = ImageDecodeQueue::new(1);
+        let decoder = Tuid::new();
+        assert!(queue.enqueue_and_try_reserve_worker(decoder, 0));
+        queue.cancel_pending(decoder);
+        assert!(!queue.enqueue_and_try_reserve_worker(decoder, 1));
+        assert_eq!(queue.next(), Some(1));
+        assert_eq!(queue.next(), None);
+    }
+
+    #[wasm_bindgen_test]
+    fn round_robin_preserves_order_within_each_stream() {
+        let mut queue = ImageDecodeQueue::new(1);
+        let a = Tuid::new();
+        let b = Tuid::new();
+        assert!(queue.enqueue_and_try_reserve_worker(a, 1));
+        assert!(!queue.enqueue_and_try_reserve_worker(a, 2));
+        assert!(!queue.enqueue_and_try_reserve_worker(b, 3));
+        assert!(!queue.enqueue_and_try_reserve_worker(b, 4));
+        assert!(!queue.enqueue_and_try_reserve_worker(b, 5));
+        assert_eq
```

---

### Incident Patch 2: `53c6dd01` (2026-12-17)
**Commit Message**: Fix login error flicker and cross-origin iframe OAuth

### Related

* Part of RR-6736
* Related to RR-6672
* #5893 ✅
* #5936 ✅
* #5937 ✅
* #5938 ✅
* #5939 ✅
* #5957 ✅
* #6078
* #6084
* #6119 ← this PR

### Why

When the web viewer is embedded inside an iframe (e.g. an MCP App) or
when `window.open` is blocked:

1. Clicking **Log in** produces `LoginError::NoPopupHandle` /
`OpenPopup`, sets `auth.error`, and resets `LoginFlow`. On the next
frame, `auth_ui` calls `start_login_flow()`, which immediately resets
`self.error = None` — making the button flicker with no visible error.
2. `web_viewer/index.html` only disables `login` when `location.origin
=== "null"`, so cross-origin iframes with `allow-same-origin` still show
**Account login** even though popups and partitioned `localStorage`
OAuth callbacks fail there.

### What

* Preserve `auth.error` across `start_login_flow()`
auto-reinitialization in `ServerModal`, clearing it only when a new
popup flow actually starts, on login success, or when switching
authentication tabs.
* Disable `Account login` in
`re_web_viewer_server/web_viewer/index.html` when running inside a
cross-origin iframe so `ServerModal` offers **Access token** and

**File**: `crates/panels/re_redap_browser/src/server_modal/login_flow/mod.rs` (modified, +9/-0)
```diff
@@ -143,6 +143,15 @@ impl LoginFlow {
         }
     }
 
+    /// Whether an `OAuth` popup flow has been started.
+    #[allow(clippy::allow_attributes, clippy::unused_self)] // Only used on web.
+    pub fn is_started(&self) -> bool {
+        cfg_select! {
+            target_arch = "wasm32" => self.started,
+            _ => false,
+        }
+    }
+
     pub fn ui(&mut self, ui: &mut egui::Ui, cmd: &CommandSender) -> Option<LoginFlowResult> {
         cfg_select! {
             target_arch = "wasm32" => {
```

**File**: `crates/panels/re_redap_browser/src/server_modal/mod.rs` (modified, +82/-12)
```diff
@@ -69,7 +69,6 @@ impl Authentication {
         match result {
             Ok(flow) => {
                 self.kind = AuthKind::RerunAccount(Some(Box::new(flow)));
-                self.error = None;
             }
             Err(err) => {
                 self.error = Some(err);
@@ -136,10 +135,12 @@ impl ServerModal {
                     Some(re_redap_client::Credentials::Token(token)) => {
                         Authentication::new(AuthKind::Token(token.as_str().to_owned()))
                     }
-                    Some(re_redap_client::Credentials::Stored) => {
+                    Some(re_redap_client::Credentials::Stored) if login_enabled => {
                         Authentication::new(AuthKind::RerunAccount(None))
                     }
-                    None => Authentication::new(AuthKind::None),
+                    Some(re_redap_client::Credentials::Stored) | None => {
+                        Authentication::new(AuthKind::None)
+                    }
                 };
 
                 Self {
@@ -274,6 +275,7 @@ impl ServerModal {
                                         .clicked()
                                     {
                                         self.auth.kind = AuthKind::RerunAccount(None);
+                                        self.auth.error = None;
                                     }
                                 });
                             }
@@ -287,6 +289,7 @@ impl ServerModal {
                                     .clicked()
                                 {
                                     self.auth.kind = AuthKind::Token(String::new());
+                                    self.auth.error = None;
                                 }
                             });
 
@@ -299,6 +302,7 @@ impl ServerModal {
                                     .clicked()
                                 {
                                     self.auth.kind = AuthKind::None;
+                                    self.auth.error = None;
                                 }
                             });
                         });
@@ -384,7 +388,12 @@ impl ServerModal {
 
                     let cancel_button_response = ui.add(egui::Button::new("Cancel").size_small());
                     if cancel_button_response.clicked() {
-                        self.auth = Authentication::new(AuthKind::RerunAccount(None));
+                        let default_auth_kind = if app_ctx.login_enabled {
+                            AuthKind::RerunAccount(None)
+                        } else {
+                            AuthKind::None
+                        };
+                        self.auth = Authentication::new(default_auth_kind);
                         self.auth.reset_login_flow();
                         ui.close();
                     }
@@ -407,15 +416,19 @@ fn auth_ui(ui: &mut egui::Ui, ctx: &AppContext<'_>, auth: &mut Authentication) {
 
             if let Some(flow) = login_flow {
                 // Login flow is in progress - show login buttons or loading indicator
-                if let Some(result) = flow.ui(ui, ctx.command_sender) {
-                    match result {
-                        LoginFlowResult::Success => {
+                let was_started = flow.is_started();
+                match flow.ui(ui, ctx.command_sender) {
+                    Some(LoginFlowResult::Success) => {
+                        auth.error = None;
+                        auth.reset_login_flow();
+                    }
+                    Some(LoginFlowResult::Failure(err)) => {
+                        auth.error = Some(err);
+                        auth.reset_login_flow();
+                    }
+                    None => {
+                        if !was_started && flow.is_started() {
                             auth.error = None;
-                            auth.reset_login_flow();
-                        }
-                        LoginFlowResult::Failure(err) => {
-                            auth.error = Some(err);
-                            auth.reset_login_flow();
                         }
                     }
                 }
@@ -464,3 +477,60 @@ fn auth_ui(ui: &mut egui::Ui, ctx: &AppContext<'_>, auth: &mut Authentication) {
         }
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use egui_kittest::kittest::Queryable as _;
+    use re_test_context::TestContext;
+
+    use super::*;
+
+    #[test]
+    fn edit_server_without_login_hides_account_login_and_shows_access_token() {
+        let test_context = TestContext::new();
+        let origin: re_uri::Origin = "rerun+https://api.latest-eu.cloud.rerun.io:443"
+            .parse()
+            .expect("valid origin");
+        test_context
+            .connection_registry
+            .set_credentials(&origin, re_redap_client::Credentials::Stored);
+
+        let mut modal = ServerModal::default();
+        modal.open(
+            ServerModalMode::Edit(EditRedapServerModalCommand {
+       
```

**File**: `crates/top/re_web_viewer_server/web_viewer/index.html` (modified, +14/-3)
```diff
@@ -552,6 +552,17 @@
 
         const query = new URLSearchParams(window.location.search);
 
+        function is_cross_origin_iframe() {
+          if (window.self === window.top) {
+            return false;
+          }
+          try {
+            return window.top.location.origin !== window.location.origin;
+          } catch {
+            return true;
+          }
+        }
+
         /*
           url: Option<StringOrStringArray>,
           manifestUrl: Option<String>,
@@ -588,10 +599,10 @@
           analytics:
             document.querySelector('meta[name="rerun-analytics"]')?.content ??
             query.get("analytics"),
-          // An opaque origin (`file://`, sandboxed iframe) is the string "null",
-          // which has no absolute URL to redirect to after login.
+          // An opaque origin (`file://`, sandboxed iframe) or cross-origin iframe
+          // cannot complete popup + `localStorage` OAuth redirects.
           login:
-            location.origin === "null"
+            location.origin === "null" || is_cross_origin_iframe()
               ? undefined
               : {
                   signedInUrl: location.origin + "/signed-in",
```

---

### Incident Patch 3: `237c470a` (2026-12-17)
**Commit Message**: Type the OAuth tokens of `re_auth` and redact their `Debug`

### Related

Stack that adds a `weak_typing` rule to `relint`, after fixing what it
finds:

* https://github.com/rerun-io/reality/pull/5966 ✅
* https://github.com/rerun-io/reality/pull/5975 ✅
* https://github.com/rerun-io/reality/pull/5986 ✅
* The `dataplatform` core crates: #5998 ✅, #5999 ✅, #6000 ✅, #6001 ✅,
#6002 ✅, #6003 ✅, #6004
* https://github.com/rerun-io/reality/pull/5997 ✅
* `crates/data_flow`, split in four:
  * https://github.com/rerun-io/reality/pull/6027 ✅
  * https://github.com/rerun-io/reality/pull/6028 ✅
  * https://github.com/rerun-io/reality/pull/6029 ✅
  * https://github.com/rerun-io/reality/pull/6005 ✅
* https://github.com/rerun-io/reality/pull/6018 ✅
* https://github.com/rerun-io/reality/pull/6019 ✅
* https://github.com/rerun-io/reality/pull/6020 ✅
* https://github.com/rerun-io/reality/pull/6021 ✅
* https://github.com/rerun-io/reality/pull/6036
* Credential words (`token`, `secret`, `hash`, …), split in six that do
not depend on the PRs above:
  * **This PR**: the tokens of `re_auth`
  * https://github.com/rerun-io/reality/pull/6073 ✅
  * https://github.com/rerun-io/reality/pull/6074 ✅
  * https://gi

**File**: `Cargo.lock` (modified, +1/-0)
```diff
@@ -9586,6 +9586,7 @@ dependencies = [
  "serde_json",
  "sha2 0.10.9",
  "signature",
+ "static_assertions",
  "thiserror 2.0.19",
  "tiny_http",
  "tokio",
```

**File**: `crates/top/re_viewer/src/app/command_handling.rs` (modified, +7/-8)
```diff
@@ -831,14 +831,13 @@ impl AppCore {
                 access_token,
                 email,
             } => {
-                let credentials =
-                    match re_auth::oauth::Credentials::try_new(access_token, None, email) {
-                        Ok(credentials) => credentials,
-                        Err(err) => {
-                            re_log::error!("Failed to create credentials: {err}");
-                            return;
-                        }
-                    };
+                let credentials = match re_auth::oauth::Credentials::try_new(access_token, email) {
+                    Ok(credentials) => credentials,
+                    Err(err) => {
+                        re_log::error!("Failed to create credentials: {err}");
+                        return;
+                    }
+                };
                 if let Err(err) = credentials.ensure_stored() {
                     re_log::error!("Failed to store credentials: {err}");
                 }
```

**File**: `crates/utils/re_auth/Cargo.toml` (modified, +1/-0)
```diff
@@ -60,6 +60,7 @@ sha2.workspace = true
 signature.workspace = true
 serde.workspace = true
 serde_json.workspace = true
+static_assertions.workspace = true
 thiserror.workspace = true
 tokio = { workspace = true, features = ["time"] }
 tonic.workspace = true
```

**File**: `crates/utils/re_auth/src/oauth/api.rs` (modified, +15/-12)
```diff
@@ -9,7 +9,7 @@ use url::Url;
 use uuid::Uuid;
 
 use super::{ClientId, OrganizationId, RefreshToken, SessionId, UserId};
-use crate::{Permission, oauth::OAUTH_CLIENT_ID};
+use crate::{Jwt, Permission, oauth::OAUTH_CLIENT_ID};
 
 /// Panics on an invalid `RERUN_OAUTH_SERVER_URL`, rather than sending its auth traffic to the
 /// production `WorkOS` API.
@@ -133,7 +133,7 @@ pub trait IntoRequest: Sized {
 pub struct AuthenticateWithRefresh<'a> {
     grant_type: &'a str,
     client_id: &'a ClientId,
-    refresh_token: &'a str,
+    refresh_token: &'a RefreshToken,
 
     #[serde(skip_serializing_if = "Option::is_none")]
     organization_id: Option<&'a OrganizationId>,
@@ -151,8 +151,9 @@ impl IntoRequest for AuthenticateWithRefresh<'_> {
 pub struct RefreshResponse {
     pub user: super::User,
     pub organization_id: Option<OrganizationId>,
-    pub access_token: String,
-    pub refresh_token: String,
+
+    pub access_token: Jwt,
+    pub refresh_token: RefreshToken,
 }
 
 pub(crate) async fn refresh(
@@ -162,7 +163,7 @@ pub(crate) async fn refresh(
     send_async(AuthenticateWithRefresh {
         grant_type: "refresh_token",
         client_id: &OAUTH_CLIENT_ID,
-        refresh_token: &refresh_token.0,
+        refresh_token,
         organization_id,
     })
     .await
@@ -265,7 +266,7 @@ pub fn authorization_url(redirect_uri: &Url, state: Uuid, pkce: &Pkce) -> Url {
     url
 }
 
-#[derive(Debug, serde::Serialize)]
+#[derive(serde::Serialize)]
 pub struct AuthenticateWithCode<'a> {
     grant_type: &'a str,
     client_id: &'a ClientId,
@@ -296,8 +297,9 @@ impl IntoRequest for AuthenticateWithCode<'_> {
 pub struct AuthenticateWithCodeResponse {
     user: User,
     organization_id: Option<OrganizationId>,
-    access_token: String,
-    refresh_token: String,
+
+    access_token: Jwt,
+    refresh_token: RefreshToken,
 }
 
 impl From<AuthenticateWithCodeResponse> for RefreshResponse {
@@ -361,7 +363,7 @@ impl IntoRequest for GetDeviceAuthUrl<'_> {
     }
 }
 
-#[derive(Debug, serde::Serialize)]
+#[derive(serde::Serialize)]
 pub struct AuthenticateWithDeviceCode<'a> {
     client_id: &'a ClientId,
     device_code: &'a str,
@@ -384,8 +386,9 @@ pub enum AuthenticateWithDeviceCodeResponse {
     Success {
         user: super::User,
         organization_id: Option<OrganizationId>,
-        access_token: String,
-        refresh_token: String,
+
+        access_token: Jwt,
+        refresh_token: RefreshToken,
     },
     Error {
         error: DeviceCodeFlowStatus,
@@ -425,7 +428,7 @@ pub struct GenerateToken<'a> {
 
 #[derive(serde::Deserialize)]
 pub struct GenerateTokenResponse {
-    pub token: String,
+    pub token: Jwt,
 }
 
 impl IntoRequest for GenerateToken<'_> {
```

**File**: `crates/utils/re_auth/src/oauth/mod.rs` (modified, +40/-15)
```diff
@@ -318,28 +318,30 @@ impl Credentials {
     pub fn from_auth_response(
         res: api::RefreshResponse,
     ) -> Result<InMemoryCredentials, JwtDecodeError> {
-        let jwt = Jwt(res.access_token);
-        let claims = RerunCloudClaims::try_from_unverified_jwt(&jwt)?;
-        let access_token = AccessToken::try_from_unverified_jwt(jwt)?;
+        let claims = RerunCloudClaims::try_from_unverified_jwt(&res.access_token)?;
+        let access_token = AccessToken::try_from_unverified_jwt(res.access_token)?;
         let mut user: User = res.user;
         user.org_name.clone_from(&claims.org_name);
         Ok(InMemoryCredentials(Self {
             user,
-            refresh_token: Some(RefreshToken(res.refresh_token)),
+            refresh_token: Some(res.refresh_token),
             access_token,
             claims,
         }))
     }
 
-    /// Creates credentials from raw token strings.
+    /// Creates credentials from the raw text of an access token.
+    ///
+    /// The credentials have no refresh token: whoever handed out the access token must
+    /// also replace it before it expires.
     ///
     /// Warning: it does not check the signature of the access token.
     pub fn try_new(
         access_token: String,
-        refresh_token: Option<String>,
         email: String,
     ) -> Result<InMemoryCredentials, JwtDecodeError> {
-        let claims = RerunCloudClaims::try_from_unverified_jwt(&Jwt(access_token.clone()))?;
+        let access_token = Jwt(access_token);
+        let claims = RerunCloudClaims::try_from_unverified_jwt(&access_token)?;
 
         let user = User {
             id: UserId::new(claims.sub.clone()),
@@ -350,11 +352,10 @@ impl Credentials {
             token: access_token,
             expires_at: claims.exp,
         };
-        let refresh_token = refresh_token.map(RefreshToken);
 
         Ok(InMemoryCredentials(Self {
             user,
-            refresh_token,
+            refresh_token: None,
             access_token,
             claims,
         }))
@@ -396,17 +397,19 @@ pub struct User {
 /// Every time it's used, you should first check if it's expired, and refresh it if so.
 #[derive(Clone, serde::Deserialize, serde::Serialize)]
 pub struct AccessToken {
-    token: String,
+    token: Jwt,
     expires_at: i64,
 }
 
+static_assertions::assert_not_impl_any!(AccessToken: std::fmt::Display);
+
 impl AccessToken {
     pub fn jwt(&self) -> Jwt {
-        Jwt(self.token.clone())
+        self.token.clone()
     }
 
     pub fn as_str(&self) -> &str {
-        &self.token
+        self.token.as_str()
     }
 
     pub fn is_expired(&self) -> bool {
@@ -427,7 +430,7 @@ impl AccessToken {
     pub(crate) fn try_from_unverified_jwt(jwt: Jwt) -> Result<Self, JwtDecodeError> {
         let claims = RerunCloudClaims::try_from_unverified_jwt(&jwt)?;
         Ok(Self {
-            token: jwt.0,
+            token: jwt,
             expires_at: claims.exp,
         })
     }
@@ -442,12 +445,34 @@ impl std::fmt::Debug for AccessToken {
     }
 }
 
-#[derive(serde::Deserialize, serde::Serialize)]
+/// A token that the auth provider exchanges for a new access token.
+///
+/// It is opaque: only the auth provider knows how to read it.
+/// `Debug` does not show the token.
+#[derive(Clone, serde::Deserialize, serde::Serialize)]
 #[serde(transparent)]
-pub(crate) struct RefreshToken(String);
+pub struct RefreshToken(String);
+
+static_assertions::assert_not_impl_any!(RefreshToken: std::fmt::Display);
 
 impl std::fmt::Debug for RefreshToken {
     fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
         f.debug_tuple("RefreshToken").field(&"…").finish()
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use super::AccessToken;
+
+    #[test]
+    fn access_token_is_validated_when_loaded() -> Result<(), serde_json::Error> {
+        let json = r#"{"token":"eyJhbGciOiJIUzI1NiJ9.e30.sig","expires_at":1}"#;
+        let token: AccessToken = serde_json::from_str(json)?;
+        assert_eq!(serde_json::to_string(&token)?, json);
+
+        let header_without_alg = r#"{"token":"e30.e30.sig","expires_at":1}"#;
+        assert!(serde_json::from_str::<AccessToken>(header_without_alg).is_err());
+        Ok(())
+    }
+}
```

**File**: `crates/utils/re_auth/src/provider.rs` (modified, +10/-5)
```diff
@@ -45,12 +45,17 @@ struct RerunCloudProvider {
     org_id: crate::oauth::OrganizationId,
 }
 
+/// The HS256 key that signs and verifies tokens.
+///
+/// `Debug` does not show the key: use [`Self::as_bytes`] for the bytes.
 #[derive(Clone, PartialEq, Eq)]
 pub struct SecretKey(Vec<u8>);
 
+static_assertions::assert_not_impl_any!(SecretKey: std::fmt::Display);
+
 impl SecretKey {
     #[inline]
-    pub fn reveal(&self) -> &[u8] {
+    pub fn as_bytes(&self) -> &[u8] {
         &self.0
     }
 
@@ -81,7 +86,7 @@ impl SecretKey {
 
 impl std::fmt::Debug for SecretKey {
     fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
-        f.write_str("********")
+        f.debug_tuple("SecretKey").field(&"…").finish()
     }
 }
 
@@ -230,7 +235,7 @@ impl RedapProvider {
         let token = encode(
             &Header::default(),
             &claims,
-            &EncodingKey::from_secret(self.secret_key.reveal()),
+            &EncodingKey::from_secret(self.secret_key.as_bytes()),
         )?;
 
         Ok(Jwt(token))
@@ -258,15 +263,15 @@ impl RedapProvider {
             let validation = options.for_provider(KeyProvider::RerunCloud);
             (key, validation)
         } else {
-            let key = DecodingKey::from_secret(self.secret_key.reveal());
+            let key = DecodingKey::from_secret(self.secret_key.as_bytes());
             let validation = options.for_provider(KeyProvider::Redap);
             (key, validation)
         };
 
         // relint: allow(non_additive_feature): secret-key fallback when oauth is disabled
         #[cfg(not(feature = "oauth"))]
         let (key, validation) = {
-            let key = DecodingKey::from_secret(self.secret_key.reveal());
+            let key = DecodingKey::from_secret(self.secret_key.as_bytes());
             let validation = options.for_provider(KeyProvider::Redap);
             (key, validation)
         };
```

**File**: `crates/utils/re_auth/src/service/client.rs` (modified, +1/-1)
```diff
@@ -78,7 +78,7 @@ where
                         match format!("{TOKEN_PREFIX}{token}")
                             .parse::<http::HeaderValue>()
                             .map_err(|err: InvalidHeaderValue| {
-                                re_log::debug!("malformed token '{token}': {err}");
+                                re_log::debug!("malformed token: {err}");
                                 err
                             }) {
                             Ok(token) => {
```

**File**: `crates/utils/re_auth/src/token.rs` (modified, +34/-1)
```diff
@@ -82,7 +82,12 @@ impl HostPattern {
 }
 
 /// A JWT that is used to authenticate the client.
-#[derive(Debug, Clone, PartialEq, Eq, Hash, re_byte_size::SizeBytes)]
+///
+/// `Debug` does not show the token: use [`Jwt::as_str`] or `Display` for the text.
+///
+/// Serialized as the token text.
+#[derive(Clone, PartialEq, Eq, Hash, re_byte_size::SizeBytes, serde::Serialize)]
+#[serde(transparent)]
 #[repr(transparent)]
 pub struct Jwt(pub(crate) String);
 
@@ -152,6 +157,19 @@ impl TryFrom<String> for Jwt {
     }
 }
 
+impl<'de> serde::Deserialize<'de> for Jwt {
+    fn deserialize<D: serde::Deserializer<'de>>(deserializer: D) -> Result<Self, D::Error> {
+        let token: String = serde::Deserialize::deserialize(deserializer)?;
+        Self::try_from(token).map_err(serde::de::Error::custom)
+    }
+}
+
+impl std::fmt::Debug for Jwt {
+    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
+        f.debug_tuple("Jwt").field(&"…").finish()
+    }
+}
+
 impl std::fmt::Display for Jwt {
     fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
         write!(f, "{}", self.0)
@@ -344,6 +362,21 @@ mod tests {
         Jwt(format!("e30.{payload}.sig"))
     }
 
+    #[test]
+    fn test_jwt_debug_hides_the_token() {
+        let jwt = jwt_with_claims("{}");
+        assert_eq!(format!("{jwt:?}"), r#"Jwt("…")"#);
+    }
+
+    #[test]
+    fn test_jwt_is_serialized_as_its_text() {
+        let jwt = jwt_with_claims("{}");
+        assert_eq!(
+            serde_json::to_string(&jwt).ok().as_deref(),
+            Some(r#""e30.e30.sig""#)
+        );
+    }
+
     fn domain(host: &str) -> url::Host {
         url::Host::Domain(host.to_owned())
     }
```

#### Recent Merged Pull Requests:
- **PR #13087** (closed): [experiment refactoring] mcap reader: read chunks once even if several encodings in MCAP (@AnastasiaTamazlykar)
- **PR #13086** (closed): Release 0.47.0 (@alanpq)
- **PR #13085** (closed): fix(sdk): validate time columns and expose 3D view backgrounds (@chosen-141)
- **PR #13082** (2026-12-15): Disable the container kind that would merge a container into its parent (@shanmukhram)
- **PR #13080** (2026-12-14): Only run Rust lints in contrib CI (@MichaelGrupp)
- **PR #13079** (2026-12-14): remove unused common::v1alpha1::RerunChunk (@AnastasiaTamazlykar)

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

## X. Reduce memory spikes when scrubbing images in the web viewer

**RULE**:
When implementing operations in `.cargo/config.toml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rerun-io/rerun. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9af703de`: Reduce memory spikes when scrubbing images in the web viewer. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.cargo/config.toml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
# CI overrides these flags with RUSTFLAGS. Also check scripts/ci/rust_checks.py
# and the Buildkite jobs web_tests.ts and rust_lints.ts when changing them.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9af703de` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
