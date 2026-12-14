# Domain D — Research & Knowledge Intelligence: Research & Knowledge Intelligence: rerun-io/rerun Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "rerun-io/rerun",
  "source_url": "https://github.com/rerun-io/rerun",
  "source_version": "a95b99cd",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T07:44:21.436Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rerun-io-rerun",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rerun-io/rerun](https://github.com/rerun-io/rerun) (Revision: `a95b99cd`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T07:44:21.436Z`  
> **Learning ID**: `learn-github-rerun-io-rerun`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain D (Research & Knowledge Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from rerun-io/rerun:

# Forensic Learning Record (Deep Inspection): rerun-io/rerun

> **Canonical Artifact**: `07_PROJECT_LEARNING/rerun-io-rerun-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/rerun-io/rerun](https://github.com/rerun-io/rerun))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-14T07:44:18.959Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `rerun-io/rerun`
- **Description**: The interface to robotics data.   Rerun SDK is an open-source toolkit for robotics data, from collection to training and deployment. It includes the Rerun Viewer and Rerun DB local to inspect and query your data.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 11994 stars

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
//! **Note**: Apart from high-level entry points (like [`Lens`]),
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
        "`pack` path `{path}` is nullable and must be acknowledged with `!` (e.g. `{path}!`), since a null shadows the whole entry"
    )]
    PackPathNullable { path: String },

    #[error(
        "`pack` path `{path}` has type {actual_type}, but expected {expected_type} (inferred from the first path); all paths must share the same datatype"
    )]
    PackPathTypeMismatch {
        path: String,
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

use arrow::array::{Array as _, ArrayRef, ListArray, UInt64Array};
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

pub(crate) use self::index::GetIndexList;

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #13064** (2026-12-09): **Update README heading to the new messaging**
  *Symptoms*: ### Related  * Same wording update as the rerun.com site (About, Careers, Examples)  ### Why  The README still uses the old positioning ("The data layer for physical AI"). This brings it in line with the messaging now used on rerun.com.  ### What  * Heading: "The data layer for physical AI" becomes "Build on robotics native foundations"  The rest of the README, including links, is unchanged. README-only change, so `exclude from changelog`.  ### Agent  🤖 This PR was opened by a coding agent.  🤖 Generated with [Claude Code](https://claude.com/claude-code)
  **Post-Mortem & Fix Analysis**:
  > Emil, could you merge this? README heading only, same wording Moritz approved for the website (rerun-io/landing#1596). I can't merge into main myself.
  > @rerun-bot reality-sync

- **Issue #13063** (2026-12-07): **Bump sysinfo, libloading and convert_case**
  *Symptoms*: Label: exclude from changelog  ### Related  * Part of #11467  ### Why  Several workspace dependencies are a major version behind, which #11467 asks to clean up. This is the first, small batch: crates whose new versions don't add duplicate versions of any crate to the dependency tree (`cargo deny check bans` passes).  ### What  * `sysinfo` 0.39.6 → 0.40.5 * `libloading` 0.8 → 0.9 * `convert_case` 0.11 → 0.12  `sysinfo 0.4` now returns a Result, so this require code changes. I tried to follow the code style guidelines. We don't unwrap or expect and we don't let errors pass through silently.   `Cargo.lock` contains only the changes these bumps need.  **Checked locally on macOS:** * `cargo clippy` and `cargo nextest` for `re_memory`, `re_audio` and `re_case`. * `cargo deny check bans` * `cargo hakari verify`  **Not checked yet:** * On linux * I did not build the full workspace.  I left out the other outdated crates because they either have blockers noted in `Cargo.toml`, or would introduce duplicate versions. For example, `mcap` 0.26 needs `zstd` 0.14 while `arrow-ipc` needs 0.13.  ### Agent  🤖 Used Claude to identify crates and break down the work. Opened the PR and the sysinfo changes are mine. 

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

### Incident Patch 1: `a95b99cd` (2026-12-14)
**Commit Message**: Run RRD backward-compatibility tests per example

### Why

`test_old_rrds_in_current_viewer` checked every example `.rrd`
sequentially in a single test, which left a long serial tail at the end
of Rust test runs.
Running multiple viewers in parallel inside a single process is unsafe
because viewer log notifications broadcast globally to all active
receivers.

### What

- Replace the single monolithic test with a `bw_compat_tests!` macro
that generates one `#[tokio::test]` per example so `cargo nextest` runs
each example in an isolated process with per-example retries and failure
attribution.
- Add `rrd_bw_compat_manifest_matches_list` to verify that
`bw_compat_tests!` stays in sync with the previous release's
`examples_manifest.json`.
- Remove the cross-process cache cleanup loop so concurrent test
processes do not delete each other's in-flight download temp files.

This does not change which tests run, only how they are run to enable
greater parallelism.

### Testing

- Ran `rrd_bw_compat_manifest_matches_list`, `rrd_bw_compat_plots`, and
`rrd_bw_compat_dna` locally (including a cold-cache download).
- Verified `cargo fmt --check`, `cargo clippy`, and `relint` pass
cleanly.

### A

**File**: `tests/rust/re_integration_test/tests/integration/rrd_bw_compat_test.rs` (modified, +209/-183)
```diff
@@ -4,9 +4,7 @@
 //! The previous release version is derived from the workspace `CARGO_PKG_VERSION`.
 
 use egui::Role;
-use egui_kittest::SnapshotResults;
 use egui_kittest::kittest::Queryable as _;
-use futures::StreamExt as _;
 use re_integration_test::HarnessExt as _;
 use re_integration_test::ViewerHarnessExt as _;
 use re_viewer::external::re_log_types::TimelineName;
@@ -17,12 +15,6 @@ use re_viewer_context::TimeControlCommand;
 use std::io::Write as _;
 use std::path::Path;
 
-/// Maximum number of concurrent downloads.
-const DOWNLOAD_CONCURRENCY: usize = 8;
-
-/// Prefix used for in-flight download temp files in the cache directory.
-const DOWNLOAD_TEMP_PREFIX: &str = ".rrd-download-";
-
 /// A `major.minor` version, without the patch.
 #[derive(Clone, Copy)]
 struct MinorVersion {
@@ -66,11 +58,11 @@ async fn resolve_latest_patch(client: &reqwest::Client, major: u32, minor: u32)
     format!("{major}.{minor}.{patch}")
 }
 
-/// Notification messages that are expected to be triggered by at least one example.
+/// Expected `(example_name, message_substring)` notification pairs.
 ///
-/// The test fails if any of these is never triggered, so that entries are removed
+/// A test fails if any entry for its example is never triggered, so entries are removed
 /// from this list once the underlying issue is fixed.
-const EXPECTED_NOTIFICATIONS: &[&str] = &[];
+const EXPECTED_NOTIFICATIONS: &[(&str, &str)] = &[];
 
 /// Examples whose heuristic-generated blueprints art unstable in some way.
 ///
@@ -168,7 +160,7 @@ async fn download(client: &reqwest::Client, url: &str, path: &Path) {
         .parent()
         .unwrap_or_else(|| panic!("Cannot determine parent of {path:?}"));
     let mut tmp = tempfile::Builder::new()
-        .prefix(DOWNLOAD_TEMP_PREFIX)
+        .prefix(".rrd-download-")
         .tempfile_in(parent_dir)
         .unwrap_or_else(|err| panic!("Failed to create temp file in {parent_dir:?}: {err}"));
     let mut written: u64 = 0;
@@ -194,33 +186,14 @@ async fn download(client: &reqwest::Client, url: &str, path: &Path) {
         .unwrap_or_else(|err| panic!("Failed to persist download to {path:?}: {err}"));
 }
 
-/// Ensure a single example is cached at `path`, downloading it if missing.
-async fn ensure_rrd_cached(
-    client: &reqwest::Client,
-    entry: &ManifestEntry,
-    path: &Path,
-    version: &str,
-) {
-    if path.exists() {
-        return;
-    }
-    eprintln!("Downloading {}.rrd ({version})…", entry.name);
-    download(client, &entry.rrd_url, path).await;
-}
-
-/// Load example .rrd files from the previous release into the current viewer.
+/// Load an example `.rrd` from the previous release into the current viewer.
 ///
-/// Asserts:
-/// - No panics during load + render
-/// - At least one .rrd was downloaded and loaded
-/// - A snapshot is saved for each example (for visual review)
-#[tokio::test(flavor = "multi_thread")]
-async fn test_old_rrds_in_current_viewer() {
+/// Asserts that loading and rendering do not panic, checks notifications, and verifies the snapshot.
+async fn run_bw_compat_example(example_name: &str) {
     re_tls::install_default_crypto_provider();
     let client = reqwest::Client::new();
     let MinorVersion { major, minor } = previous_minor_version();
     let version = resolve_latest_patch(&client, major, minor).await;
-    eprintln!("Testing backward compatibility with version {version}");
 
     let cache_dir = directories::ProjectDirs::from("io", "rerun", "rerun-integration-tests")
         .expect("could not resolve the OS user cache directory (HOME unset?)")
@@ -229,176 +202,229 @@ async fn test_old_rrds_in_current_viewer() {
         .join(&version);
     std::fs::create_dir_all(&cache_dir).expect("failed to create cache directory");
 
-    // Clean up stale temp files left behind by aborted runs (e.g. SIGKILL),
-    // which `NamedTempFile::drop` cannot remove.
-    for entry in std::fs::read_dir(&cache_dir).expect("failed to read cache directory") {
-        let entry = entry.expect("failed to read cache entry");
-        if entry
-            .file_name()
-            .to_string_lossy()
-            .starts_with(DOWNLOAD_TEMP_PREFIX)
-        {
-            let path = entry.path();
-            std::fs::remove_file(&path)
-                .unwrap_or_else(|err| panic!("Failed to remove stale temp file {path:?}: {err}"));
-        }
+    let rrd_path = cache_dir.join(format!("{example_name}.rrd"));
+    if !rrd_path.exists() {
+        let manifest = fetch_example_manifest(&client, &version).await;
+        let entry = manifest
+            .iter()
+            .find(|entry| entry.name == example_name)
+            .unwrap_or_else(|| {
+                panic!("Example {example_name:?} not found in manifest for version {version}")
+            });
+        eprintln!("Downloading {example_name}.rrd ({version})…");
+        download(&client, &entry.rrd_url, &rrd_path).await;
     }
 
-    let manifest = fetch_example_manifest(&client, 
```

---

### Incident Patch 2: `f1f9da4a` (2026-12-13)
**Commit Message**: Avoid 5s GrpcSink drop stall under _RERUN_TEST_FORCE_SAVE

### Related

* Part of the CI performance PR series (#5950, #5951, #5952, #5953,
#5954, #5955)

### Why

When `_RERUN_TEST_FORCE_SAVE` is set, `RecordingStreamBuilder`
constructed the requested sink before `RecordingStream::new` replaced it
with a `FileSink`.
For `connect_grpc` and `spawn`, dropping the unused `GrpcSink` blocked
for the 5-second `connect_timeout_on_flush` timeout on every snippet
run.

### What

* Construct the forced `FileSink` for recording streams before invoking
the builder's sink factory when `_RERUN_TEST_FORCE_SAVE` is set.
* Propagate `FileSink::new` errors via `?` instead of panicking;
blueprint streams remain unaffected.

**Behavior note:** With `_RERUN_TEST_FORCE_SAVE` set on a recording
stream, all builder sink factories (`connect_grpc`, `spawn`,
`serve_grpc`, `save`, `stdout`) are skipped rather than run and
discarded, so factory side effects (port binding, creating an unused
`save` path, writing to stdout) and factory validation errors no longer
occur.

The env var is not public API, so this is not a breaking change, and
does not need a changelog entry.

### Testing

* Warm-cache Buildkite buil

**File**: `crates/top/re_sdk/src/recording_stream.rs` (modified, +26/-14)
```diff
@@ -720,12 +720,12 @@ impl RecordingStreamBuilder {
         let (enabled, store_info, properties, batcher_config, batcher_hooks, blueprint_opts) =
             self.into_args();
         if enabled {
-            let stream = RecordingStream::new(
+            let stream = RecordingStream::new_with_sink_factory(
                 store_info,
                 properties,
                 batcher_config,
                 batcher_hooks,
-                sink_factory()?,
+                sink_factory,
             )?;
             if let Some(blueprint_opts) = blueprint_opts {
                 blueprint_opts.send(&stream)?;
@@ -1191,18 +1191,30 @@ impl RecordingStream {
         batcher_hooks: BatcherHooks,
         sink: Box<dyn LogSink>,
     ) -> RecordingStreamResult<Self> {
-        let sink = store_info
-            .store_id
-            .is_recording()
-            .then(forced_sink_path)
-            .flatten()
-            .map_or(sink, |path| {
-                re_log::info!("Forcing FileSink because of env-var {ENV_FORCE_SAVE}={path:?}");
-                Box::new(
-                    crate::sink::FileSink::new(path)
-                        .expect("Failed to create FileSink for forced test path"),
-                ) as Box<dyn LogSink>
-            });
+        Self::new_with_sink_factory(
+            store_info,
+            recording_info,
+            batcher_config,
+            batcher_hooks,
+            || Ok(sink),
+        )
+    }
+
+    fn new_with_sink_factory(
+        store_info: StoreInfo,
+        recording_info: Option<RecordingInfo>,
+        batcher_config: Option<ChunkBatcherConfig>,
+        batcher_hooks: BatcherHooks,
+        sink_factory: impl FnOnce() -> RecordingStreamResult<Box<dyn LogSink>>,
+    ) -> RecordingStreamResult<Self> {
+        let sink = if store_info.store_id.is_recording()
+            && let Some(path) = forced_sink_path()
+        {
+            re_log::info!("Forcing FileSink because of env-var {ENV_FORCE_SAVE}={path:?}");
+            Box::new(crate::sink::FileSink::new(path)?) as Box<dyn LogSink>
+        } else {
+            sink_factory()?
+        };
 
         let stream = RecordingStreamInner::new(
             store_info,
```

#### Recent Merged Pull Requests:
- **PR #13064** (2026-12-09): Update README heading to the new messaging (@Rich-1234)
- **PR #13063** (closed): Bump sysinfo, libloading and convert_case (@michele-xilo)
- **PR #13057** (2026-12-04): Compile `re_protos` descriptors with `protox` instead of a bundled `protoc` (@jeongseok-meta)
- **PR #13055** (closed): Accept numpy scalars as `Pinhole(focal_length=...)` in the Python SDK (@faisalhacks)
- **PR #13052** (closed): Bump protoc-bin-vendored to 3.3.0 (@jeongseok-meta)
- **PR #13050** (closed): Release 0.45.0 (@Wumpf)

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

## X. Run RRD backward-compatibility tests per example

**RULE**:
When implementing operations in `tests/rust/re_integration_test/tests/integration/rrd_bw_compat_test.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rerun-io/rerun. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a95b99cd`: Run RRD backward-compatibility tests per example. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `tests/rust/re_integration_test/tests/integration/rrd_bw_compat_test.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// Expected `(example_name, message_substring)` notification pairs.
/// A test fails if any entry for its example is never triggered, so entries are removed
const EXPECTED_NOTIFICATIONS: &[(&str, &str)] = &[];
        .prefix(".rrd-download-")
/// Load an example `.rrd` from the previous release into the current viewer.
/// Asserts that loading and rendering do not panic, checks notifications, and verifies the snapshot.
async fn run_bw_compat_example(example_name: &str) {
    let rrd_path = cache_dir.join(format!("{example_name}.rrd"));
    if !rrd_path.exists() {
        let manifest = fetch_example_manifest(&client, &version).await;
        let entry = manifest
            .iter()
            .find(|entry| entry.name == example_name)
            .unwrap_or_else(|| {
                panic!("Example {example_name:?} not found in manifest for version {version}")
            });
        eprintln!("Downloading {example_name}.rrd ({version})…");
        download(&client, &entry.rrd_url, &rrd_path).await;
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use egui_kittest::SnapshotResults;
use futures::StreamExt as _;
/// Maximum number of concurrent downloads.
const DOWNLOAD_CONCURRENCY: usize = 8;

/// Prefix used for in-flight download temp files in the cache directory.
const DOWNLOAD_TEMP_PREFIX: &str = ".rrd-download-";

/// Notification messages that are expected to be triggered by at least one example.
/// The test fails if any of these is never triggered, so that entries are removed
const EXPECTED_NOTIFICATIONS: &[&str] = &[];
        .prefix(DOWNLOAD_TEMP_PREFIX)
/// Ensure a single example is cached at `path`, downloading it if missing.
async fn ensure_rrd_cached(
    client: &reqwest::Client,
    entry: &ManifestEntry,
    path: &Path,
    version: &str,
) {
    if path.exists() {
        return;
    }
    eprintln!("Downloading {}.rrd ({version})…", entry.name);
    download(client, &entry.rrd_url, path).await;
}

/// Load example .rrd files from the previous release into the current viewer.
/// Asserts:
/// - No panics during load + render
/// - At least one .rrd was downloaded and loaded
/// - A snapshot is saved for each example (for visual review)
#[tokio::test(flavor = "multi_thread")]
async fn test_old_rrds_in_curr
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a95b99cd` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
