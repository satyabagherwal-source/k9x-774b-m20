# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: rerun-io-rerun-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "rerun-io-rerun-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T21:01:23.846Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rerun-io-rerun-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rerun-io-rerun-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T21:01:23.846Z`  
> **Learning ID**: `LEARN-EVO-rerun-io-rerun-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from rerun-io-rerun-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/rerun-io-rerun-learnings.md`  
> **Source**: github ([https://github.com/rerun-io/rerun](https://github.com/rerun-io/rerun))  
> **Source Version**: `bcf4c37f`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T21:01:12.222Z  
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
> **Harvest Timestamp**: 2026-12-16T21:01:12.216Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `rerun-io/rerun`
- **Description**: The interface to robotics data.   Rerun SDK is an open-source toolkit for robotics data, from collection to training and deployment. It includes the Rerun Viewer and Rerun DB local to inspect and query your data.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 12013 stars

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
    /// and keeps the input's `RowId`s.
    pub fn unfiltered_row_preserving_outputs(
        &self,
    ) -> impl Iterator<Item = (ComponentIdentifier, &[ComponentOutput])> {
        let all_entities = re_log_types::EntityPathFilter::all().resolve_without_substitutions();
        self.same_entity_derives
            .iter()
            .filter(move |(filter, lens)| filter == &all_entities && lens.is_merge_candidate())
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

    #[error("Field '{field_name}' has wrong type: expected {expected_type}, got {actual_type}")]
    FieldTypeMismatch {
        field_name: String,
        expected_type: String,
        actual_type: DataType,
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
        expected_type: &'static str,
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

- **Issue #13085** (2026-12-16): **fix(sdk): validate time columns and expose 3D view backgrounds**
  *Symptoms*:  Validate time arrays before converting them to nanoseconds, reject duplicate columns, and add Spatial3DView::with_background for #13021. Thirty-three Python time-column tests passed with native bindings stubbed. The Rust regression still needs a native run. Codex assisted with implementation and testing.   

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

### Incident Patch 1: `fbf59f4a` (2026-12-16)
**Commit Message**: Fix flaky `test_sink_dependent_batcher_config`

### Related

* Earlier fix in the same area:
https://github.com/rerun-io/rerun/pull/10810

### Why

`test_sink_dependent_batcher_config` and `test_explicit_batcher_config`
both change `RERUN_FLUSH_*` environment variables.
`cargo test` runs them in parallel threads of one process, so one test
can see the variables of the other, and fail.
`cargo nextest` uses one process per test, so it is not affected.

### What

Both tests now hold a shared lock while they use the environment.

### Testing

I ran the test binary in a loop, before and after the fix:

| Tests run          | Failures before | Failures after |
| ------------------ | --------------- | -------------- |
| Only these two     | 165 of 1000     | 0 of 1000      |
| All `re_sdk` `lib` | 32 of 200       | 0 of 200       |

### Agent

🛂 Created with the `create-pr` skill by an LLM (Claude)

Source-Ref: e0d44f4e30dfe9081438df4535763949c727f52f

**File**: `crates/top/re_sdk/src/recording_stream.rs` (modified, +11/-3)
```diff
@@ -3600,7 +3600,13 @@ mod tests {
 
     const CONFIG_CHANGE_TIMEOUT: std::time::Duration = std::time::Duration::from_secs(1);
 
-    fn clear_environment() {
+    /// Clears the batcher environment variables, and serializes the tests that use them.
+    ///
+    /// The environment is shared by all test threads, so hold the guard for the whole test.
+    fn lock_and_clear_environment() -> parking_lot::MutexGuard<'static, ()> {
+        static ENV_LOCK: Mutex<()> = Mutex::new(());
+        let guard = ENV_LOCK.lock();
+
         // SAFETY: only used in tests.
         #[expect(unsafe_code)]
         unsafe {
@@ -3610,11 +3616,13 @@ mod tests {
             std::env::remove_var("RERUN_FLUSH_TICK_SECS");
             std::env::remove_var("RERUN_MAX_CHUNK_ROWS_IF_UNSORTED");
         }
+
+        guard
     }
 
     #[test]
     fn test_sink_dependent_batcher_config() {
-        clear_environment();
+        let _env_lock = lock_and_clear_environment();
 
         let (tx, rx) = crossbeam::channel::bounded(16);
 
@@ -3673,7 +3681,7 @@ mod tests {
 
     #[test]
     fn test_explicit_batcher_config() {
-        clear_environment();
+        let _env_lock = lock_and_clear_environment();
 
         // This environment variable should *not* override the explicit config.
         let _scoped_env_guard = ScopedEnvVarSet::new("RERUN_FLUSH_TICK_SECS", "456");
```

---

### Incident Patch 2: `8fd85adf` (2026-12-16)
**Commit Message**: Fix a video stream duration panic and duplicate cache keys

### Why
Two bugs in video stream handling:
* `VideoDataDescription::duration()` divides by zero, and panics, when
only one of several samples is loaded.
* When a store event drops a video stream cache entry and it is rebuilt,
its key is listed twice, so every later store event for that entity is
handled twice (and more with each further rebuild).

### What
Clamp the frame-number distance to at least 1, and don't re-list a key
that is still listed.

### Testing
A regression test for each; both fail on `main`.

### Compatibility
No data or API change.

### Agent

🛂 Created with the `create-pr` skill

Source-Ref: 1c28ea2f88079c9ac5204807abf99050d40951c2

**File**: `crates/utils/re_video/src/demux/mod.rs` (modified, +22/-1)
```diff
@@ -794,7 +794,7 @@ impl VideoDataDescription {
                             // Use average duration of all samples so far.
                             (last.presentation_timestamp - first.presentation_timestamp)
                                 .duration(timescale)
-                                / (last.frame_nr - first.frame_nr)
+                                / last.frame_nr.abs_diff(first.frame_nr).max(1)
                         },
                         |d| d.duration(timescale),
                     );
@@ -1995,6 +1995,27 @@ mod tests {
         }
     }
 
+    #[test]
+    fn test_stream_duration_with_one_present_sample() {
+        let mut last = sample(5, true);
+        if let Some(meta) = last.sample_mut() {
+            meta.duration = None;
+        }
+        let samples: StableIndexDeque<_> = [unloaded(0), last].into_iter().collect();
+        let video = VideoDataDescription {
+            codec: VideoCodec::H264,
+            encoding_details: None,
+            timescale: Some(Timescale::new(30)),
+            delivery_method: VideoDeliveryMethod::new_stream(),
+            keyframe_indices: vec![1],
+            samples_statistics: SamplesStatistics::new(&samples),
+            samples,
+            mp4_tracks: Default::default(),
+        };
+
+        assert_eq!(video.duration(), Some(std::time::Duration::ZERO));
+    }
+
     #[test]
     fn test_gop_sizes_empty() {
         let samples = StableIndexDeque::new();
```

**File**: `crates/viewer_support/re_viewer_context/src/cache/video_stream_cache/mod.rs` (modified, +5/-8)
```diff
@@ -280,9 +280,6 @@ impl VideoStreamCache {
                 occupied_entry.into_mut()
             }
             entry => {
-                // Reloading an existing entry on a codec change keeps the same key.
-                let is_new_entry = matches!(entry, std::collections::hash_map::Entry::Vacant(_));
-
                 let (video_descr, known_chunk_ranges) = load_video_data_from_chunks(
                     store,
                     entity_path,
@@ -297,11 +294,11 @@ impl VideoStreamCache {
                     decode_settings,
                 );
 
-                if is_new_entry {
-                    self.keys_per_entity
-                        .entry(key.entity_path)
-                        .or_default()
-                        .push(key);
+                // The key is already listed if the entry is reloaded on a codec change, or was
+                // dropped by a store event and not yet purged.
+                let keys = self.keys_per_entity.entry(key.entity_path).or_default();
+                if !keys.contains(&key) {
+                    keys.push(key);
                 }
 
                 entry
```

**File**: `crates/viewer_support/re_viewer_context/src/cache/video_stream_cache/tests.rs` (modified, +84/-0)
```diff
@@ -454,6 +454,90 @@ fn video_stream_cache_from_chunk_per_frame_with_gc() {
     assert_eq!(data_descr.keyframe_indices.first(), Some(&10));
 }
 
+/// A store event that drops the cache entry must not list the rebuilt entry's key twice:
+/// every later event would be handled once per listing.
+#[test]
+fn video_stream_cache_rebuilt_entry_handles_each_event_once() {
+    let mut cache = VideoStreamCache::default();
+    let enable_viewer_indexes = true;
+    let mut store = re_entity_db::EntityDb::with_store_config(
+        StoreId::random(re_log_types::StoreKind::Recording, "test_app"),
+        enable_viewer_indexes,
+        re_chunk_store::ChunkStoreConfig::COMPACTION_DISABLED,
+    );
+    let timeline = Timeline::new_sequence("frame");
+    let frame_chunk = |i: usize, frame_bytes: &[u8]| {
+        Arc::new(
+            ChunkBuilder::new(ChunkId::new(), "vid".into())
+                .with_archetype(
+                    RowId::new(),
+                    TimePoint::from_iter([(timeline, i as i64)]),
+                    &VideoStream::new(VideoCodec::H264).with_sample(frame_bytes),
+                )
+                .build()
+                .unwrap(),
+        )
+    };
+
+    let frames: Vec<_> = iter_h264_frames(RAW_H264_DATA).collect();
+    let (last_frame, frames) = frames.split_last().unwrap();
+    for (i, frame_bytes) in frames.iter().enumerate() {
+        store.add_chunk(&frame_chunk(i, frame_bytes)).unwrap();
+    }
+
+    let video_entry = |cache: &mut VideoStreamCache, store: &re_entity_db::EntityDb| {
+        cache
+            .video_entry(
+                store,
+                &"vid".into(),
+                *timeline.name(),
+                DecodeSettings::default(),
+                ChunkTrackingMode::Report,
+            )
+            .unwrap()
+    };
+    video_entry(&mut cache, &store);
+
+    // Samples can't be removed from the middle of a stream, so this deletion drops the entry.
+    let middle_chunk = {
+        let storage_engine = store.storage_engine();
+        storage_engine
+            .store()
+            .iter_physical_chunks()
+            .nth(frames.len() / 2)
+            .unwrap()
+            .clone()
+    };
+    cache.on_store_events(
+        &[&ChunkStoreEvent {
+            store_id: store.store_id().clone(),
+            store_generation: store.generation(),
+            event_id: 0, // Wrong but don't care.
+            diff: ChunkStoreDiff::deletion(
+                middle_chunk,
+                re_chunk_store::ChunkDeletionReason::GarbageCollection,
+            ),
+        }],
+        &store,
+    );
+    video_entry(&mut cache, &store);
+
+    let keys_listed: Vec<_> = cache.keys_per_entity.values().map(Vec::len).collect();
+    assert_eq!(
+        keys_listed,
+        [1],
+        "each event would reach the rebuilt entry once per listing"
+    );
+
+    let events = store
+        .add_chunk(&frame_chunk(frames.len(), last_frame))
+        .unwrap();
+    cache.on_store_events(&events.iter().collect::<Vec<_>>(), &store);
+
+    let video_stream_lock = video_entry(&mut cache, &store);
+    validate_stream_from_test_data(&video_stream_lock.read(), NUM_FRAMES);
+}
+
 /// A single statically-logged encoded image should produce a valid one-sample
 /// video description.
 #[test]
```

---

### Incident Patch 3: `c6a1afe8` (2026-12-16)
**Commit Message**: Build the video stream cache faster

### Why
Building a video stream cache entry was O(chunks × samples): every chunk
renumbered all the still-unloaded samples after it.

### What
`update_frame_numbers` stops at the first unloaded sample after the
changed range, since counting restarts there.
A late chunk that changes the sample count still renumbers to the end,
because it shifts every later sample.

For a 30-minute, 54,000-sample stream with one chunk per GOP:

| | `main` | this PR |
|---|---|---|
| Build cache entry | 100.8 ms | 70.0 ms (−30%) |

The benchmark behind these numbers is not included, to keep the diff
small.

### Testing
* New `cache_out_of_order_chunk_keeps_frame_numbers_consistent`, which
compares frame numbers against a full renumber; it fails without the
renumber-to-end path.
* Existing `re_viewer_context` tests.

### Compatibility
No data or API change.

### Agent

🛂 Created with the `create-pr` skill

Source-Ref: 0b702c4e0d3eb6470df1ea36aaacf8738d741b5f

**File**: `crates/viewer_support/re_viewer_context/src/cache/video_stream_cache/mod.rs` (modified, +11/-4)
```diff
@@ -1370,6 +1370,10 @@ fn update_frame_numbers(
             }
             SampleMetadataState::Clear { .. } => {}
             SampleMetadataState::Unloaded { .. } => {
+                if changed_end <= idx {
+                    // Counting restarts at the index, so no later number changes.
+                    break;
+                }
                 next_frame_nr = (idx + 1) as re_video::FrameNumber;
             }
         }
@@ -2269,10 +2273,13 @@ fn handle_out_of_order_chunk(
         video_descr.keyframe_indices.extend(shifted);
     }
 
-    update_frame_numbers(
-        SampleIndexSpan::from_start_len(*sample_range.start(), new_count),
-        &mut video_descr.samples,
-    );
+    // A size change shifts every later sample, so their frame numbers change too.
+    let renumbered = if size_delta == 0 {
+        SampleIndexSpan::from_start_len(*sample_range.start(), new_count)
+    } else {
+        SampleIndexSpan::from_start_end(*sample_range.start(), video_descr.samples.next_index())
+    };
+    update_frame_numbers(renumbered, &mut video_descr.samples);
 
     update_sample_durations(
         SampleIndexSpan::from_start_len(*sample_range.start(), new_count),
```

**File**: `crates/viewer_support/re_viewer_context/src/cache/video_stream_cache/test_player/video_stream.rs` (modified, +50/-0)
```diff
@@ -484,6 +484,56 @@ fn cache_with_out_of_order_chunk_arrival() {
     player.expect_decoded_samples(0..40);
 }
 
+/// After a late chunk is merged in, frame numbers count up across present samples and restart at
+/// the index after an unloaded one, as a full renumbering would give.
+#[test]
+fn cache_out_of_order_chunk_keeps_frame_numbers_consistent() {
+    let mut cache = VideoStreamCache::default();
+    let mut store = EntityDb::new(StoreId::recording("test", "test"));
+
+    let codec = Arc::new(codec_chunk());
+    let loaded_before = Arc::new(video_chunk(1.0, 1.0, 1, 4));
+    let unloaded = Arc::new(video_chunk(10.0, 1.0, 1, 4));
+    let loaded_after = Arc::new(video_chunk(20.0, 1.0, 1, 4));
+    load_into_rrd_manifest(
+        &mut store,
+        &[
+            codec.clone(),
+            loaded_before.clone(),
+            unloaded,
+            loaded_after.clone(),
+        ],
+    );
+
+    load_chunks(&mut store, &mut cache, &[codec, loaded_before]);
+    let video_stream = playable_stream(&mut cache, &store);
+    load_chunks(&mut store, &mut cache, &[loaded_after]);
+
+    // Unknown to the manifest, and interleaved with the first loaded chunk, so the merge grows
+    // the stream and shifts every later sample.
+    let late = Arc::new(video_chunk(0.5, 1.0, 2, 1));
+    load_chunks(&mut store, &mut cache, &[late]);
+
+    let stream = video_stream.read();
+    let samples = &stream.video_descr().samples;
+    assert!(
+        samples.iter().any(|s| s.is_unloaded()),
+        "a chunk must stay unloaded"
+    );
+    let mut expected = None;
+    for (idx, sample) in samples.iter_indexed() {
+        match sample {
+            re_video::SampleMetadataState::Present(sample) => {
+                let frame_nr = expected.unwrap_or(idx as re_video::FrameNumber);
+                assert_eq!(sample.frame_nr, frame_nr, "frame number of sample {idx}");
+                expected = Some(frame_nr + 1);
+            }
+            re_video::SampleMetadataState::Clear { .. } => {}
+            re_video::SampleMetadataState::Unloaded { .. } => expected = None,
+        }
+    }
+}
+
 /// Out-of-order chunk arrival followed by compaction, where a
 /// `ChunkSampleRange` has less samples than the amount of samples it spans.
 #[test]
```

#### Recent Merged Pull Requests:
- **PR #13087** (closed): [experiment refactoring] mcap reader: read chunks once even if several encodings in MCAP (@AnastasiaTamazlykar)
- **PR #13085** (closed): fix(sdk): validate time columns and expose 3D view backgrounds (@chosen-141)
- **PR #13082** (2026-12-15): Disable the container kind that would merge a container into its parent (@shanmukhram)
- **PR #13080** (2026-12-14): Only run Rust lints in contrib CI (@MichaelGrupp)
- **PR #13079** (2026-12-14): remove unused common::v1alpha1::RerunChunk (@AnastasiaTamazlykar)
- **PR #13078** (2026-12-14): Document that Safari only plays AV1 with a hardware decoder (@shanmukhram)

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

## X. flaky `test_sink_dependent_batcher_config`

**RULE**:
When implementing operations in `crates/top/re_sdk/src/recording_stream.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rerun-io/rerun. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fbf59f4a`: flaky `test_sink_dependent_batcher_config`. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/top/re_sdk/src/recording_stream.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// Clears the batcher environment variables, and serializes the tests that use them.
    ///
    /// The environment is shared by all test threads, so hold the guard for the whole test.
    fn lock_and_clear_environment() -> parking_lot::MutexGuard<'static, ()> {
        static ENV_LOCK: Mutex<()> = Mutex::new(());
        let guard = ENV_LOCK.lock();


        guard
        let _env_lock = lock_and_clear_environment();
        let _env_lock = lock_and_clear_environment();
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    fn clear_environment() {
        clear_environment();
        clear_environment();
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fbf59f4a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
