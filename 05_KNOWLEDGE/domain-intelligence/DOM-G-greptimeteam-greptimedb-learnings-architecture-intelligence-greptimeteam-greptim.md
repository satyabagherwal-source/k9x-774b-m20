# Domain G — Architecture Intelligence: Architecture Intelligence: greptimeteam-greptimedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "greptimeteam-greptimedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T19:46:23.623Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-greptimeteam-greptimedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [greptimeteam-greptimedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T19:46:23.623Z`  
> **Learning ID**: `LEARN-EVO-greptimeteam-greptimedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from greptimeteam-greptimedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/greptimeteam-greptimedb-learnings.md`  
> **Source**: github ([https://github.com/GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb))  
> **Source Version**: `df6e08dc`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T19:46:12.835Z  
> **Learning ID**: `learn-github-greptimeteam-greptimedb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): GreptimeTeam/greptimedb

> **Canonical Artifact**: `07_PROJECT_LEARNING/greptimeteam-greptimedb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-17T19:46:12.827Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GreptimeTeam/greptimedb`
- **Description**: The open-source observability database. One columnar engine for metrics, logs, and traces, on object storage.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6902 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `src/catalog/src/system_schema/utils.rs`
```
// Copyright 2023 Greptime Team
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

pub mod tables;

use std::sync::{Arc, Weak};

#[cfg(feature = "enterprise")]
use common_meta::key::TableMetadataManagerRef;
use common_query::logical_plan::is_lossless_substrait_type;
use datafusion::common::DFSchema;
use datafusion::common::tree_node::{TreeNode, TreeNodeRecursion};
use datafusion::logical_expr::ExprSchemable;
use datafusion::physical_plan::ExecutionPlan;
use datatypes::schema::SchemaRef;
use snafu::{OptionExt, ResultExt};
use store_api::storage::ScanRequest;

use crate::CatalogManager;
use crate::error::{
    GetInformationExtensionSnafu, ProjectSchemaSnafu, Result, UpgradeWeakCatalogManagerRefSnafu,
};
use crate::information_schema::{
    DatanodeInspectKind, DatanodeInspectRequest, InformationExtensionRef,
};
use crate::kvbackend::KvBackendCatalogManager;
use crate::system_schema::semantic_graph::EntityGraphProviderRef;

/// Adapts incremental system-table output, including one schema-bearing batch for an empty scan.
pub(crate) fn record_batch_stream(
    schema: &SchemaRef,
    batches: impl futures::Stream<Item = Result<common_recordbatch::RecordBatch>> + Send + 'static,
) -> common_recordbatch::DfSendableRecordBatchStream {
    use futures::TryStreamExt;

    let schema = schema.clone();
    let arrow_schema = schema.arrow_schema().clone();
    let stream = async_stream::try_stream!({
        let mut batches = std::pin::pin!(batches);
        let mut emitted = false;
        while let Some(batch) = batches.try_next().await? {
            if batch.num_rows() > 0 {
                emitted = true;
                yield batch.into_df_record_batch();
            }
        }
        if !emitted {
            yield common_recordbatch::RecordBatch::new_empty(schema).into_df_record_batch();
        }
    });
    Box::pin(datafusion::physical_plan::stream::RecordBatchStreamAdapter::new(arrow_schema, stream))
}

/// Projects an inspection table schema according to the scan request.
pub(crate) fn projected_schema(schema: &SchemaRef, request: &ScanRequest) -> Result<SchemaRef> {
    if let Some(p) = request.projection.as_deref() {
        Ok(Arc::new(schema.try_project(p).context(ProjectSchemaSnafu)?))
    } else {
        Ok(schema.clone())
    }
}

/// Builds a datanode inspection plan with the requested output schema.
pub(crate) fn inspect_plan(
    catalog_manager: &Weak<dyn CatalogManager>,
    kind: DatanodeInspectKind,
    schema: &SchemaRef,
    request: ScanRequest,
) -> Result<Option<Arc<dyn ExecutionPlan>>> {
    let projected_schema = projected_schema(schema, &request)?;
    let info_ext = information_extension(catalog_manager)?;
    let req = inspect_request(kind, schema, request)?;

    info_ext.inspect_datanode_plan(req, projected_schema)
}

/// System table predicates are inexact: the frontend keeps a residual filter. Dropping
/// an unsafe remote filter preserves correctness only if no remote limit truncates it.
pub(crate) fn inspect_request(
    kind: DatanodeInspectKind,
    schema: &SchemaRef,
    mut scan: ScanRequest,
) -> Result<DatanodeInspectRequest> {
    let schema =
        DFSchema::try_from(schema.arrow_schema().clone()).context(crate::error::DatafusionSnafu)?;
    let filter_count = scan.filters.len();
    scan.filters.retain(|filter| {
        let mut supported = true;
        let visited = filter.apply(|expr| {
            if !expr
                .get_type(&schema)
                .is_ok_and(|data_type| is_lossless_substrait_type(&data_type))
            {
                supported = false;
                return Ok(TreeNodeRecursion::Stop);
            }
            Ok(TreeNodeRecursion::Continue)
        });
        visited.is_ok() && supported
    });
    if scan.filters.len() != filter_count {
        scan.limit = None;
    }
    Ok(DatanodeInspectRequest { kind, scan })
}

/// Try to get the entity-graph provider from a `[CatalogManager]` weak reference.
/// Returns `None` when the manager is not the kv-backed one or the provider has
/// not been injected yet (the computed graph tables then stream empty).
pub fn entity_graph_provider(
    catalog_manager: &Weak<dyn CatalogManager>,
) -> Result<Option<EntityGraphProviderRef>> {
    let catalog_manager = catalog_manager
        .upgrade()
        .context(UpgradeWeakCatalogManagerRefSnafu)?;

    Ok(catalog_manager
        .as_any()
        .downcast_ref::<KvBackendCatalogManager>()
        .and_then(|manager| manager.entity_graph_provider()))
}

/// Try to get the `[InformationExtension]` from `[CatalogManager]` weak reference.
pub fn information_extension(
    catalog_manager: &Weak<dyn CatalogManager>,
) -> Result<InformationExtensionRef> {
    let catalog_manager = catalog_manager
        .upgrade()
        .context(UpgradeWeakCatalogManagerRefSnafu)?;

    let information_extension = catalog_manager
        .as_any()
        .downcast_ref::<KvBackendCatalogManager>()
        .map(|manager| manager.information_extension())
        .context(GetInformationExtensionSnafu)?;

    Ok(information_extension)
}

/// Try to get the `[TableMetadataManagerRef]` from `[CatalogManager]` weak reference.
#[cfg(feature = "enterprise")]
pub fn table_meta_manager(
    catalog_manager: &Weak<dyn CatalogManager>,
) -> Result<Option<TableMetadataManagerRef>> {
    let catalog_manager = catalog_manager
        .upgrade()
        .context(UpgradeWeakCatalogManagerRefSnafu)?;

    Ok(catalog_manager
        .as_any()
        .downcast_ref::<KvBackendCatalogManager>()
        .map(|manager| manager.table_metadata_manager_ref().clone()))
}

```

### Core Architecture Module: `src/catalog/src/system_schema/utils/tables.rs`
```
// Copyright 2023 Greptime Team
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use datatypes::prelude::ConcreteDataType;
use datatypes::schema::ColumnSchema;

pub fn string_columns(names: &[&'static str]) -> Vec<ColumnSchema> {
    names.iter().map(|name| string_column(name)).collect()
}

pub fn string_column(name: &str) -> ColumnSchema {
    ColumnSchema::new(
        str::to_lowercase(name),
        ConcreteDataType::string_datatype(),
        false,
    )
}

pub fn bigint_column(name: &str) -> ColumnSchema {
    ColumnSchema::new(
        str::to_lowercase(name),
        ConcreteDataType::int64_datatype(),
        false,
    )
}

pub fn timestamp_micro_column(name: &str) -> ColumnSchema {
    ColumnSchema::new(
        str::to_lowercase(name),
        ConcreteDataType::timestamp_microsecond_datatype(),
        false,
    )
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_string_columns() {
        let columns = ["a", "b", "c"];
        let column_schemas = string_columns(&columns);

        assert_eq!(3, column_schemas.len());
        for (i, name) in columns.iter().enumerate() {
            let cs = column_schemas.get(i).unwrap();

            assert_eq!(*name, cs.name);
            assert_eq!(ConcreteDataType::string_datatype(), cs.data_type);
        }
    }
}

```

### Core Architecture Module: `src/cli/src/data/import_v2/state.rs`
```
// Copyright 2023 Greptime Team
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use std::path::{Path, PathBuf};
use std::sync::atomic::{AtomicU64, Ordering};

use chrono::{DateTime, Utc};
use fs2::FileExt;
use serde::{Deserialize, Serialize};
use snafu::{IntoError, OptionExt, ResultExt};
use tokio::io::AsyncWriteExt;

use crate::data::import_v2::error::{
    ImportStateIoSnafu, ImportStateLockedSnafu, ImportStateParseSnafu, ImportStateUnknownTaskSnafu,
    Result,
};
use crate::data::path::encode_path_segment;

const IMPORT_STATE_ROOT: &str = ".greptime";
const IMPORT_STATE_DIR: &str = "import_state";
static IMPORT_STATE_TMP_ID: AtomicU64 = AtomicU64::new(0);

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub(crate) enum ImportTaskStatus {
    Pending,
    InProgress,
    Completed,
    Failed,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub(crate) struct ImportTaskKey {
    pub(crate) chunk_id: u32,
    pub(crate) schema: String,
}

impl ImportTaskKey {
    pub(crate) fn new(chunk_id: u32, schema: impl Into<String>) -> Self {
        Self {
            chunk_id,
            schema: schema.into(),
        }
    }
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub(crate) struct ImportTaskState {
    pub(crate) chunk_id: u32,
    pub(crate) schema: String,
    pub(crate) status: ImportTaskStatus,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub(crate) error: Option<String>,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub(crate) struct ImportState {
    pub(crate) snapshot_id: String,
    pub(crate) target_addr: String,
    pub(crate) catalog: String,
    pub(crate) schemas: Vec<String>,
    #[serde(default)]
    pub(crate) ddl_completed: bool,
    pub(crate) updated_at: DateTime<Utc>,
    // Tasks are (chunk-schema) tuples and can reach the tens of thousands;
    // linear scans here are accepted because per-task work is dominated by
    // network I/O and an fsync, but if the bound grows further this should be
    // backed by a HashMap<(chunk_id, schema), index> rebuilt after load.
    pub(crate) tasks: Vec<ImportTaskState>,
}

impl ImportState {
    pub(crate) fn new<I>(
        snapshot_id: impl Into<String>,
        target_addr: impl Into<String>,
        catalog: impl Into<String>,
        schemas: &[String],
        tasks: I,
    ) -> Self
    where
        I: IntoIterator<Item = ImportTaskKey>,
    {
        Self {
            snapshot_id: snapshot_id.into(),
            target_addr: target_addr.into(),
            catalog: catalog.into(),
            schemas: canonical_schema_selection(schemas),
            ddl_completed: false,
            updated_at: Utc::now(),
            tasks: tasks
                .into_iter()
                .map(|task| ImportTaskState {
                    chunk_id: task.chunk_id,
                    schema: task.schema,
                    status: ImportTaskStatus::Pending,
                    error: None,
                })
                .collect(),
        }
    }

    pub(crate) fn mark_ddl_completed(&mut self) {
        self.ddl_completed = true;
        self.updated_at = Utc::now();
    }

    pub(crate) fn task_status(&self, chunk_id: u32, schema: &str) -> Option<ImportTaskStatus> {
        self.tasks
            .iter()
            .find(|task| task.chunk_id == chunk_id && task.schema == schema)
            .map(|task| task.status)
    }

    pub(crate) fn set_task_status(
        &mut self,
        chunk_id: u32,
        schema: &str,
        status: ImportTaskStatus,
        error: Option<String>,
    ) -> Result<()> {
        let task = self
            .tasks
            .iter_mut()
            .find(|task| task.chunk_id == chunk_id && task.schema == schema)
            .context(ImportStateUnknownTaskSnafu {
                chunk_id,
                schema: schema.to_string(),
            })?;
        task.status = status;
        task.error = error;
        self.updated_at = Utc::now();
        Ok(())
    }
}

#[derive(Debug)]
pub(crate) struct ImportStateLockGuard {
    file: std::fs::File,
}

impl Drop for ImportStateLockGuard {
    fn drop(&mut self) {
        let _ = self.file.unlock();
    }
}

pub(crate) fn default_state_path(
    snapshot_id: &str,
    target_addr: &str,
    catalog: &str,
    schemas: &[String],
) -> Option<PathBuf> {
    let home = default_home_dir_with(|key| std::env::var_os(key));
    let cwd = std::env::current_dir().ok();
    default_state_path_with(
        home.as_deref(),
        cwd.as_deref(),
        snapshot_id,
        target_addr,
        catalog,
        schemas,
    )
}

fn default_home_dir_with<F>(get: F) -> Option<PathBuf>
where
    F: Fn(&str) -> Option<std::ffi::OsString>,
{
    get("HOME")
        .or_else(|| get("USERPROFILE"))
        .map(PathBuf::from)
        .or_else(|| {
            let drive = get("HOMEDRIVE")?;
            let path = get("HOMEPATH")?;
            Some(PathBuf::from(drive).join(path))
        })
}

/// Default checkpoint path for the legacy identity of `schemas`: the path the
/// CLI derived while it folded schema names. Earlier releases wrote their
/// checkpoints here.
pub(crate) fn legacy_default_state_path(
    snapshot_id: &str,
    target_addr: &str,
    catalog: &str,
    schemas: &[String],
) -> Option<PathBuf> {
    let home = default_home_dir_with(|key| std::env::var_os(key));
    let cwd = std::env::current_dir().ok();
    legacy_default_state_path_with(
        home.as_deref(),
        cwd.as_deref(),
        snapshot_id,
        target_addr,
        catalog,
        schemas,
    )
}

fn legacy_default_state_path_with(
    home: Option<&Path>,
    cwd: Option<&Path>,
    snapshot_id: &str,
    target_addr: &str,
    catalog: &str,
    schemas: &[String],
) -> Option<PathBuf> {
    default_state_path_for_file_with(
        home,
        cwd,
        legacy_import_state_file_name(snapshot_id, target_addr, catalog, schemas),
    )
}

fn default_state_path_with(
    home: Option<&Path>,
    cwd: Option<&Path>,
    snapshot_id: &str,
    target_addr: &str,
    catalog: &str,
    schemas: &[String],
) -> Option<PathBuf> {
    default_state_path_for_file_with(
        home,
        cwd,
        import_state_file_name(snapshot_id, target_addr, catalog, schemas),
    )
}

fn default_state_path_for_file_with(
    home: Option<&Path>,
    cwd: Option<&Path>,
    file_name: String,
) -> Option<PathBuf> {
    match (home, cwd) {
        (Some(home), _) => Some(
            home.join(IMPORT_STATE_ROOT)
                .join(IMPORT_STATE_DIR)
                .join(file_name),
        ),
        (None, Some(cwd)) => Some(cwd.join(file_name)),
        (None, None) => None,
    }
}

fn import_state_file_name(
    snapshot_id: &str,
    target_addr: &str,
    catalog: &str,
    schemas: &[String],
) -> String {
    import_state_file_name_for_hash(
        snapshot_id,
        target_addr,
        import_identity_hash(catalog, schemas),
    )
}

fn legacy_import_state_file_name(
    snapshot_id: &str,
    target_addr: &str,
    catalog: &str,
    schemas: &[String],
) -> String {
    import_state_file_name_for_hash(
        snapshot_id,
        target_addr,
        import_identity_hash_for(catalog, &legacy_canonical_schema_selection(schemas)),
    )
}

fn import_state_file_name_for_hash(snapshot_id: &str, target_addr: &str, hash: String) -> String {
    format!(
        ".import_state_{}_{}_{}.json",
        encode_path_segment(snapshot_id),
        encode_path_segment(target_addr),
        hash
    )
}

pub(crate) fn canonical_schema_selection(schemas: &[String]) -> Vec<String> {
    let mut canonicalized = schemas.to_vec();
    canonicalized.sort();
    canonicalized.dedup();
    canonicalized
}

/// The selection as the folding CLI derived it: each selected schema
/// ASCII-lowercased, then sorted and deduped.
///
/// Only used to locate - and refuse - a checkpoint written by that CLI. It
/// never identifies a selection we import, and never a task.
pub(crate) fn legacy_canonical_schema_selection(schemas: &[String]) -> Vec<String> {
    let mut canonicalized = schemas
        .iter()
        .map(|schema| schema.to_ascii_lowercase())
        .collect::<Vec<_>>();
    canonicalized.sort();
    canonicalized.dedup();
    canonicalized
}

/// FNV-1a over `(catalog, schemas)`. The output is part of the persisted state
/// filename, so we cannot use `std::collections::hash_map::DefaultHasher` -
/// Rust does not guarantee its algorithm across releases, which would make a
/// state file written by one toolchain undiscoverable by another.
fn import_identity_hash(catalog: &str, schemas: &[String]) -> String {
    import_identity_hash_for(catalog, &canonical_schema_selection(schemas))
}

fn import_identity_hash_for(catalog: &str, selection: &[String]) -> String {
    const FNV_OFFSET: u64 = 0xcbf29ce484222325;
    const FNV_PRIME: u64 = 0x100000001b3;

    fn hash_bytes(mut hash: u64, bytes: &[u8]) -> u64 {
        for byte in bytes {
            hash ^= u64::from(*byte);
            hash = hash.wrapping_mul(FNV_PRIME);
        }
        hash
    }

    let mut hash = FNV_OFFSET;
    hash = hash_bytes(hash, catalog.as_bytes());
    // 0xff cannot appear in valid UTF-8, so it works as an unambiguous
    // field separator between adjacent identifiers.
    hash = hash_bytes(hash, &[0xff]);
    for schema in selection {
        hash = hash_bytes(hash, schema.as_bytes());
    
```

### Core Architecture Module: `src/cli/src/metadata/control/utils.rs`
```
// Copyright 2023 Greptime Team
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use common_error::ext::BoxedError;
use common_meta::error::Result as CommonMetaResult;
use common_meta::key::table_name::{TableNameKey, TableNameManager};
use common_meta::rpc::KeyValue;
use serde::Serialize;
use store_api::storage::TableId;

/// Decodes a key-value pair into a string.
pub fn decode_key_value(kv: KeyValue) -> CommonMetaResult<(String, String)> {
    let key = String::from_utf8_lossy(&kv.key).to_string();
    let value = String::from_utf8_lossy(&kv.value).to_string();
    Ok((key, value))
}

/// Formats a value as a JSON string.
pub fn json_formatter<T>(pretty: bool, value: &T) -> String
where
    T: Serialize,
{
    if pretty {
        serde_json::to_string_pretty(value).unwrap()
    } else {
        serde_json::to_string(value).unwrap()
    }
}

/// Gets the table id by table name.
pub async fn get_table_id_by_name(
    table_name_manager: &TableNameManager,
    catalog_name: &str,
    schema_name: &str,
    table_name: &str,
) -> Result<Option<TableId>, BoxedError> {
    let table_name_key = TableNameKey::new(catalog_name, schema_name, table_name);
    let Some(table_name_value) = table_name_manager
        .get(table_name_key)
        .await
        .map_err(BoxedError::new)?
    else {
        return Ok(None);
    };
    Ok(Some(table_name_value.table_id()))
}

```

### Core Architecture Module: `src/cli/src/metadata/utils.rs`
```
// Copyright 2023 Greptime Team
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use std::collections::VecDeque;

use async_stream::try_stream;
use common_catalog::consts::METRIC_ENGINE;
use common_catalog::format_full_table_name;
use common_meta::key::TableMetadataManager;
use common_meta::key::table_name::TableNameKey;
use common_meta::key::table_route::TableRouteValue;
use common_meta::kv_backend::KvBackendRef;
use futures::Stream;
use snafu::{OptionExt, ResultExt};
use store_api::storage::TableId;
use table::metadata::TableInfo;

use crate::error::{Result, TableMetadataSnafu, UnexpectedSnafu};

/// The input for the iterator.
pub enum IteratorInput {
    TableIds(VecDeque<TableId>),
    TableNames(VecDeque<(String, String, String)>),
}

impl IteratorInput {
    /// Creates a new iterator input from a list of table ids.
    pub fn new_table_ids(table_ids: Vec<TableId>) -> Self {
        Self::TableIds(table_ids.into())
    }

    /// Creates a new iterator input from a list of table names.
    pub fn new_table_names(table_names: Vec<(String, String, String)>) -> Self {
        Self::TableNames(table_names.into())
    }
}

/// An iterator for retrieving table metadata from the metadata store.
///
/// This struct provides functionality to iterate over table metadata based on
/// either [`TableId`] and their associated regions or fully qualified table names.
pub struct TableMetadataIterator {
    input: IteratorInput,
    table_metadata_manager: TableMetadataManager,
}

/// The full table metadata.
pub struct FullTableMetadata {
    pub table_id: TableId,
    pub table_info: TableInfo,
    pub table_route: TableRouteValue,
}

impl FullTableMetadata {
    /// Returns true if it's [TableRouteValue::Physical].
    pub fn is_physical_table(&self) -> bool {
        self.table_route.is_physical()
    }

    /// Returns true if it's a metric engine table.
    pub fn is_metric_engine(&self) -> bool {
        self.table_info.meta.engine == METRIC_ENGINE
    }

    /// Returns the full table name.
    pub fn full_table_name(&self) -> String {
        format_full_table_name(
            &self.table_info.catalog_name,
            &self.table_info.schema_name,
            &self.table_info.name,
        )
    }
}

impl TableMetadataIterator {
    pub fn new(kvbackend: KvBackendRef, input: IteratorInput) -> Self {
        let table_metadata_manager = TableMetadataManager::new(kvbackend);
        Self {
            input,
            table_metadata_manager,
        }
    }

    /// Returns the next table metadata.
    ///
    /// This method handles two types of inputs:
    /// - TableIds: Returns metadata for a specific [`TableId`].
    /// - TableNames: Returns metadata for a table identified by its full name (catalog.schema.table).
    ///
    /// Returns `None` when there are no more tables to process.
    pub async fn next(&mut self) -> Result<Option<FullTableMetadata>> {
        match &mut self.input {
            IteratorInput::TableIds(table_ids) => {
                if let Some(table_id) = table_ids.pop_front() {
                    let full_table_metadata = self.get_table_metadata(table_id).await?;
                    return Ok(Some(full_table_metadata));
                }
            }

            IteratorInput::TableNames(table_names) => {
                if let Some(full_table_name) = table_names.pop_front() {
                    let table_id = self.get_table_id_by_name(full_table_name).await?;
                    let full_table_metadata = self.get_table_metadata(table_id).await?;
                    return Ok(Some(full_table_metadata));
                }
            }
        }

        Ok(None)
    }

    /// Converts the iterator into a stream of table metadata.
    pub fn into_stream(mut self) -> impl Stream<Item = Result<FullTableMetadata>> {
        try_stream!({
            while let Some(full_table_metadata) = self.next().await? {
                yield full_table_metadata;
            }
        })
    }

    async fn get_table_id_by_name(
        &mut self,
        (catalog_name, schema_name, table_name): (String, String, String),
    ) -> Result<TableId> {
        let key = TableNameKey::new(&catalog_name, &schema_name, &table_name);
        let table_id = self
            .table_metadata_manager
            .table_name_manager()
            .get(key)
            .await
            .context(TableMetadataSnafu)?
            .with_context(|| UnexpectedSnafu {
                msg: format!(
                    "Table not found: {}",
                    format_full_table_name(&catalog_name, &schema_name, &table_name)
                ),
            })?
            .table_id();
        Ok(table_id)
    }

    async fn get_table_metadata(&mut self, table_id: TableId) -> Result<FullTableMetadata> {
        let (table_info, table_route) = self
            .table_metadata_manager
            .get_full_table_info(table_id)
            .await
            .context(TableMetadataSnafu)?;

        let table_info = table_info
            .with_context(|| UnexpectedSnafu {
                msg: format!("Table info not found for table id: {table_id}"),
            })?
            .into_inner()
            .table_info;
        let table_route = table_route
            .with_context(|| UnexpectedSnafu {
                msg: format!("Table route not found for table id: {table_id}"),
            })?
            .into_inner();

        Ok(FullTableMetadata {
            table_id,
            table_info,
            table_route,
        })
    }
}

```

### Core Architecture Module: `src/cli/src/utils.rs`
```
// Copyright 2023 Greptime Team
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use std::env;
use std::path::Path;

use snafu::ResultExt;

use crate::error::{GetCurrentDirSnafu, Result};

/// Resolves the relative path to an absolute path.
pub fn resolve_relative_path(current_dir: impl AsRef<Path>, path_str: &str) -> String {
    let path = Path::new(path_str);
    if path.is_relative() {
        let path = current_dir.as_ref().join(path);
        common_telemetry::debug!("Resolved relative path: {}", path.to_string_lossy());
        path.to_string_lossy().to_string()
    } else {
        path_str.to_string()
    }
}

/// Resolves the relative path to an absolute path.
pub fn resolve_relative_path_with_current_dir(path_str: &str) -> Result<String> {
    let current_dir = env::current_dir().context(GetCurrentDirSnafu)?;
    Ok(resolve_relative_path(current_dir, path_str))
}

#[cfg(test)]
mod tests {
    use std::env;
    use std::path::PathBuf;

    use super::*;

    #[test]
    fn test_resolve_relative_path_absolute() {
        let abs_path = if cfg!(windows) {
            "C:\\foo\\bar"
        } else {
            "/foo/bar"
        };
        let current_dir = PathBuf::from("/tmp");
        let result = resolve_relative_path(&current_dir, abs_path);
        assert_eq!(result, abs_path);
    }

    #[test]
    fn test_resolve_relative_path_relative() {
        let current_dir = PathBuf::from("/tmp");
        let rel_path = "foo/bar";
        let expected = "/tmp/foo/bar";
        let result = resolve_relative_path(&current_dir, rel_path);
        // On Windows, the separator is '\', so normalize for comparison
        // '/' is as a normal character in Windows paths
        if cfg!(windows) {
            assert!(result.ends_with("foo/bar"));
            assert!(result.contains("/tmp\\"));
        } else {
            assert_eq!(result, expected);
        }
    }

    #[test]
    fn test_resolve_relative_path_with_current_dir_absolute() {
        let abs_path = if cfg!(windows) {
            "C:\\foo\\bar"
        } else {
            "/foo/bar"
        };
        let result = resolve_relative_path_with_current_dir(abs_path).unwrap();
        assert_eq!(result, abs_path);
    }

    #[test]
    fn test_resolve_relative_path_with_current_dir_relative() {
        let rel_path = "foo/bar";
        let current_dir = env::current_dir().unwrap();
        let expected = current_dir.join(rel_path).to_string_lossy().to_string();
        let result = resolve_relative_path_with_current_dir(rel_path).unwrap();
        assert_eq!(result, expected);
    }
}

```

### Core Architecture Module: `src/cmd/src/bin/query_perf_fixture/util.rs`
```
// Copyright 2023 Greptime Team
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use std::path::Path;

pub(super) fn case_name_from_path(path: &Path) -> String {
    path.parent()
        .and_then(Path::file_name)
        .and_then(|name| name.to_str())
        .unwrap_or("query_perf_case")
        .to_string()
}

```

### Core Architecture Module: `src/cmd/src/datanode/tool_util.rs`
```
// Copyright 2023 Greptime Team
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#[cfg(feature = "dev-tools")]
use std::fs::File;
use std::path::Path;
use std::sync::Arc;

use common_wal::config::DatanodeWalConfig;
use datanode::config::RegionEngineConfig;
use datanode::store;
use mito2::config::MitoConfig;
use object_store::ObjectStore;
#[cfg(feature = "dev-tools")]
use parquet::basic::Compression;
use parquet::file::metadata::{KeyValue, ParquetMetaData};
#[cfg(feature = "dev-tools")]
use parquet::file::metadata::{PageIndexPolicy, ParquetMetaDataReader};
use snafu::OptionExt;
#[cfg(feature = "dev-tools")]
use snafu::ResultExt;
use store_api::metadata::{RegionMetadata, RegionMetadataRef};
use store_api::region_request::PathType;
use store_api::storage::{FileId, RegionId};

use crate::datanode::{StorageConfig, StorageConfigWrapper};
use crate::error;

pub(crate) fn parse_config(
    config_path: &Path,
) -> error::Result<(StorageConfig, MitoConfig, DatanodeWalConfig)> {
    let cfg_str = std::fs::read_to_string(config_path).map_err(|e| {
        error::IllegalConfigSnafu {
            msg: format!("failed to read config {}: {e}", config_path.display()),
        }
        .build()
    })?;

    let store_cfg: StorageConfigWrapper = toml::from_str(&cfg_str).map_err(|e| {
        error::IllegalConfigSnafu {
            msg: format!("failed to parse config {}: {e}", config_path.display()),
        }
        .build()
    })?;

    let wal_config = store_cfg.wal;
    let storage_config = store_cfg.storage;
    let mito_engine_config = store_cfg
        .region_engine
        .into_iter()
        .find_map(|config| match config {
            RegionEngineConfig::Mito(mito) => Some(mito),
            _ => None,
        })
        .with_context(|| error::IllegalConfigSnafu {
            msg: format!("Engine config not found in {:?}", config_path),
        })?;

    Ok((storage_config, mito_engine_config, wal_config))
}

pub(crate) async fn build_object_store(config: &StorageConfig) -> error::Result<ObjectStore> {
    store::new_object_store(config.store.clone(), &config.data_home)
        .await
        .map_err(|e| {
            error::IllegalConfigSnafu {
                msg: format!("Failed to build object store: {e:?}"),
            }
            .build()
        })
}

pub(crate) fn extract_region_metadata(
    file_path: &str,
    metadata: &ParquetMetaData,
) -> error::Result<RegionMetadataRef> {
    let key_values: Option<&Vec<KeyValue>> = metadata.file_metadata().key_value_metadata();
    let Some(key_values) = key_values else {
        return Err(error::IllegalConfigSnafu {
            msg: format!("{file_path}: missing parquet key_value metadata"),
        }
        .build());
    };
    let json = key_values
        .iter()
        .find(|key_value| key_value.key == mito2::sst::parquet::PARQUET_METADATA_KEY)
        .and_then(|key_value| key_value.value.as_ref())
        .ok_or_else(|| {
            error::IllegalConfigSnafu {
                msg: format!(
                    "{file_path}: key {} not found or empty",
                    mito2::sst::parquet::PARQUET_METADATA_KEY
                ),
            }
            .build()
        })?;
    let region = RegionMetadata::from_json(json).map_err(|e| {
        error::IllegalConfigSnafu {
            msg: format!("invalid region metadata json: {e}"),
        }
        .build()
    })?;
    Ok(Arc::new(region))
}

pub(crate) fn parse_region_id(value: &str) -> error::Result<RegionId> {
    if let Some((table_id, region_number)) = value.split_once(':') {
        let table_id = table_id.parse().map_err(|e| {
            error::IllegalConfigSnafu {
                msg: format!("invalid table_id in region_id '{value}': {e}"),
            }
            .build()
        })?;
        let region_number = region_number.parse().map_err(|e| {
            error::IllegalConfigSnafu {
                msg: format!("invalid region_num in region_id '{value}': {e}"),
            }
            .build()
        })?;
        Ok(RegionId::new(table_id, region_number))
    } else {
        value.parse().map(RegionId::from_u64).map_err(|e| {
            error::IllegalConfigSnafu {
                msg: format!("invalid region_id '{value}': {e}"),
            }
            .build()
        })
    }
}

pub(crate) fn parse_file_id(value: &str) -> error::Result<FileId> {
    FileId::parse_str(value).map_err(|e| {
        error::IllegalConfigSnafu {
            msg: format!("invalid file_id '{value}': {e}"),
        }
        .build()
    })
}

pub(crate) fn parse_path_type(value: &str) -> error::Result<PathType> {
    match value.to_lowercase().as_str() {
        "bare" => Ok(PathType::Bare),
        "data" => Ok(PathType::Data),
        "metadata" => Ok(PathType::Metadata),
        _ => Err(error::IllegalConfigSnafu {
            msg: format!("invalid path_type '{value}', expected: bare, data, metadata"),
        }
        .build()),
    }
}

pub(crate) fn format_bytes(bytes: u64) -> String {
    const KIB: u64 = 1024;
    const MIB: u64 = 1024 * KIB;
    const GIB: u64 = 1024 * MIB;
    if bytes >= GIB {
        format!("{:.2} GiB", bytes as f64 / GIB as f64)
    } else if bytes >= MIB {
        format!("{:.2} MiB", bytes as f64 / MIB as f64)
    } else if bytes >= KIB {
        format!("{:.2} KiB", bytes as f64 / KIB as f64)
    } else {
        format!("{bytes} B")
    }
}

pub(crate) fn max_row_group_uncompressed_size(metadata: &ParquetMetaData) -> u64 {
    metadata
        .row_groups()
        .iter()
        .map(|row_group| {
            row_group
                .columns()
                .iter()
                .map(|column| column.uncompressed_size() as u64)
                .sum::<u64>()
        })
        .max()
        .unwrap_or(0)
}

#[cfg(feature = "dev-tools")]
pub(crate) fn load_local_parquet_metadata(path: &Path) -> error::Result<ParquetMetaData> {
    let file = File::open(path).context(error::FileIoSnafu)?;
    ParquetMetaDataReader::new()
        .with_page_index_policy(PageIndexPolicy::Optional)
        .parse_and_finish(&file)
        .map_err(|e| {
            error::IllegalConfigSnafu {
                msg: format!("read parquet metadata failed for {}: {e}", path.display()),
            }
            .build()
        })
}

#[cfg(feature = "dev-tools")]
pub(crate) fn compression_name(compression: Compression) -> &'static str {
    match compression {
        Compression::UNCOMPRESSED => "uncompressed",
        Compression::SNAPPY => "snappy",
        Compression::GZIP(_) => "gzip",
        Compression::LZO => "lzo",
        Compression::BROTLI(_) => "brotli",
        Compression::LZ4 => "lz4",
        Compression::ZSTD(_) => "zstd",
        Compression::LZ4_RAW => "lz4-raw",
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_parse_region_and_path_type() {
        assert_eq!(parse_region_id("1024:7").unwrap(), RegionId::new(1024, 7));
        assert_eq!(
            parse_region_id(&RegionId::new(1, 2).as_u64().to_string()).unwrap(),
            RegionId::new(1, 2)
        );
        assert_eq!(parse_path_type("bare").unwrap(), PathType::Bare);
        assert_eq!(parse_path_type("data").unwrap(), PathType::Data);
        assert_eq!(parse_path_type("metadata").unwrap(), PathType::Metadata);
    }
}

```

### Core Architecture Module: `src/common/batcher/src/pending_worker.rs`
```
// Copyright 2023 Greptime Team
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use tokio::time::Instant;

use crate::flush_policy::{FlushPolicy, FlushTrigger};
use crate::flush_timer::FlushTimer;
use crate::pending_batch::PendingBatch;

/// Batch state for one grouping key, independent of the caller's event loop.
///
/// The caller owns channels, idle/shutdown decisions, execution limits, task
/// spawning and business completion. Taking a batch transfers its items to the
/// caller; no background task is started by this worker.
pub struct PendingWorker<T, P> {
    batch: PendingBatch<T>,
    flush_policy: P,
    flush_timer: FlushTimer,
}

impl<T, P> PendingWorker<T, P> {
    /// Creates an empty worker without starting a timer or runtime task.
    pub fn new(flush_policy: P) -> Self {
        Self {
            batch: PendingBatch::new(),
            flush_policy,
            flush_timer: FlushTimer::new(),
        }
    }

    /// Returns whether the worker has no submissions, including zero-row items.
    pub fn is_empty(&self) -> bool {
        self.batch.is_empty()
    }

    /// Returns the pending row count before ownership is transferred to the caller.
    pub fn total_rows(&self) -> usize {
        self.batch.total_rows()
    }

    /// Waits for a timer wakeup without taking or executing the batch.
    ///
    /// Cancellation is safe: selecting another event does not lose items or
    /// reset the deadline. After a wakeup, call [`Self::take_ready`] with
    /// [`FlushTrigger::Deadline`]. An empty or unarmed worker stays pending.
    pub async fn wait_flush(&mut self) {
        self.flush_timer.wait().await;
    }

    /// Takes all pending submissions regardless of policy, for example on shutdown.
    ///
    /// Returns `None` for an empty batch. The caller decides whether to execute
    /// inline, acquire a flush permit or discard the returned items.
    pub fn take_pending(&mut self) -> Option<Vec<T>> {
        self.flush_timer.set_deadline(None);
        if self.batch.is_empty() {
            None
        } else {
            Some(self.batch.take())
        }
    }
}

impl<T, P: FlushPolicy> PendingWorker<T, P> {
    /// Appends one complete submission and arms the policy's deadline.
    ///
    /// Call [`Self::take_ready`] with [`FlushTrigger::Submission`] afterwards to
    /// check whether this submission triggered a flush. Timer-backed policies
    /// require a Tokio runtime with time enabled.
    ///
    /// # Panics
    ///
    /// Panics if arming a new timer outside a Tokio runtime with time enabled.
    pub fn submit(&mut self, item: T, total_rows: usize) {
        self.batch.push(item, total_rows, Instant::now());
        self.refresh_deadline();
    }

    /// Takes the batch only when the policy permits flushing for this event.
    ///
    /// Like [`Self::submit`], this may arm a timer and requires a time-enabled
    /// Tokio runtime when the policy starts using deadlines.
    pub fn take_ready(&mut self, trigger: FlushTrigger) -> Option<Vec<T>> {
        if !self.batch.is_empty()
            && self
                .flush_policy
                .should_flush(&self.batch, Instant::now(), trigger)
        {
            self.take_pending()
        } else {
            self.refresh_deadline();
            None
        }
    }

    fn refresh_deadline(&mut self) {
        let deadline = if self.batch.is_empty() {
            None
        } else {
            self.flush_policy.deadline(&self.batch)
        };
        self.flush_timer.set_deadline(deadline);
    }
}

#[cfg(test)]
mod tests {
    use std::future::Future;
    use std::task::Poll;
    use std::time::Duration;

    use super::*;
    use crate::flush_policy::timing::TimingFlushPolicy;

    fn worker(rows: usize) -> PendingWorker<i32, TimingFlushPolicy> {
        PendingWorker::new(TimingFlushPolicy::try_new(Duration::from_millis(10), rows).unwrap())
    }

    async fn assert_wait_pending<T, P>(worker: &mut PendingWorker<T, P>) {
        let wait = worker.wait_flush();
        tokio::pin!(wait);
        assert!(std::future::poll_fn(|cx| Poll::Ready(wait.as_mut().poll(cx).is_pending())).await);
    }

    #[tokio::test(start_paused = true)]
    async fn test_first_deadline_and_cancelled_wait() {
        let mut worker = worker(100);
        let start = Instant::now();
        worker.submit(1, 1);
        assert_wait_pending(&mut worker).await;
        tokio::time::advance(Duration::from_millis(5)).await;
        worker.submit(2, 1);
        assert!(worker.take_ready(FlushTrigger::Submission).is_none());
        assert_wait_pending(&mut worker).await;
        worker.wait_flush().await;
        assert_eq!(start + Duration::from_millis(10), Instant::now());
        assert_eq!(Some(vec![1, 2]), worker.take_ready(FlushTrigger::Deadline));
        assert!(worker.is_empty());
        assert_eq!(0, worker.total_rows());
        assert_wait_pending(&mut worker).await;
    }

    #[tokio::test(start_paused = true)]
    async fn test_submission_does_not_consume_expired_deadline() {
        let mut worker = worker(100);
        worker.submit(1, 1);
        tokio::time::advance(Duration::from_millis(10)).await;
        worker.submit(2, 1);
        assert!(worker.take_ready(FlushTrigger::Submission).is_none());
        worker.wait_flush().await;
        assert_eq!(Some(vec![1, 2]), worker.take_ready(FlushTrigger::Deadline));
    }

    #[tokio::test(start_paused = true)]
    async fn test_size_flush_and_rearm() {
        let mut worker = worker(2);
        worker.submit(1, 3);
        assert_eq!(3, worker.total_rows());
        assert_eq!(Some(vec![1]), worker.take_ready(FlushTrigger::Submission));
        tokio::time::advance(Duration::from_secs(1)).await;
        assert_wait_pending(&mut worker).await;
        let start = Instant::now();
        worker.submit(2, 1);
        worker.wait_flush().await;
        assert_eq!(start + Duration::from_millis(10), Instant::now());
        assert_eq!(Some(vec![2]), worker.take_ready(FlushTrigger::Deadline));
    }

    #[tokio::test(start_paused = true)]
    async fn test_take_pending_without_waiting() {
        let mut worker = worker(100);
        assert_eq!(None, worker.take_pending());
        worker.submit(1, 0);
        assert!(!worker.is_empty());
        let now = Instant::now();
        assert_eq!(Some(vec![1]), worker.take_pending());
        assert_eq!(now, Instant::now());
        tokio::time::advance(Duration::from_secs(1)).await;
        assert_wait_pending(&mut worker).await;
    }

    #[tokio::test(start_paused = true)]
    async fn test_row_threshold_ablation() {
        for (rows, early) in [(2, true), (100, false)] {
            let mut worker = worker(rows);
            let start = Instant::now();
            worker.submit(1, 1);
            tokio::time::advance(Duration::from_millis(5)).await;
            worker.submit(2, 1);
            let batch = worker.take_ready(FlushTrigger::Submission);
            if early {
                assert_eq!(Some(vec![1, 2]), batch);
                assert_eq!(start + Duration::from_millis(5), Instant::now());
            } else {
                assert!(batch.is_none());
                worker.wait_flush().await;
                assert_eq!(start + Duration::from_millis(10), Instant::now());
                assert_eq!(Some(vec![1, 2]), worker.take_ready(FlushTrigger::Deadline));
            }
        }
    }

    #[tokio::test]
    async fn test_non_timing_policy() {
        struct TwoSubmissionsPolicy;
        impl FlushPolicy for TwoSubmissionsPolicy {
            fn deadline<T>(&self, _: &PendingBatch<T>) -> Option<Instant> {
                None
            }
            fn should_flush<T>(
                &self,
                batch: &PendingBatch<T>,
                _: Instant,
                _: FlushTrigger,
            ) -> bool {
                batch.len() >= 2
            }
        }
        let mut worker = PendingWorker::new(TwoSubmissionsPolicy);
        worker.submit(1, 0);
        assert_wait_pending(&mut worker).await;
        assert!(worker.take_ready(FlushTrigger::Submission).is_none());
        worker.submit(2, 0);
        assert_eq!(
            Some(vec![1, 2]),
            worker.take_ready(FlushTrigger::Submission)
        );
    }

    #[tokio::test(start_paused = true)]
    async fn test_caller_owns_event_loop() {
        let mut worker = worker(100);
        let (tx, mut rx) = tokio::sync::mpsc::channel(1);
        tx.send(1).await.unwrap();
        tokio::select! {
            _ = worker.wait_flush() => panic!("empty worker must not wake"),
            item = rx.recv() => worker.submit(item.unwrap(), 1),
        }
        assert!(worker.take_ready(FlushTrigger::Submission).is_none());
        let start = Instant::now();
        tokio::select! {
            _ = worker.wait_flush() => {
                assert_eq!(Some(vec![1]), worker.take_ready(FlushTrigger::Deadline));
            }
            _ = rx.recv() => panic!("sender is still open without another submission"),
        }
        assert_eq!(start + Duration::from_millis(10), Instant::now());
    }
}

```

### Core Architecture Module: `src/common/batcher/src/worker_registry.rs`
```
// Copyright 2023 Greptime Team
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

use std::hash::Hash;

use dashmap::DashMap;
use dashmap::mapref::entry::Entry;
use tokio::sync::mpsc::{self, Receiver, Sender};

/// Registers worker senders by key, without owning workers or their execution.
///
/// Closed senders are replaced on lookup/creation. Cleanup checks channel
/// identity under the same lock as replacement, so an old worker cannot remove
/// a replacement registered under its key.
pub struct WorkerRegistry<K, T> {
    workers: DashMap<K, Sender<T>>,
}

impl<K: Eq + Hash, T> Default for WorkerRegistry<K, T> {
    fn default() -> Self {
        Self {
            workers: DashMap::new(),
        }
    }
}

impl<K: Eq + Hash, T> WorkerRegistry<K, T> {
    pub fn new() -> Self {
        Self::default()
    }

    /// Returns a live sender, if one is currently registered.
    /// The receiver can close after this method returns; callers must handle a
    /// failed send and retry worker lookup without discarding the unsent item.
    pub async fn get(&self, key: &K) -> Option<Sender<T>> {
        self.workers
            .get(key)
            .filter(|tx| !tx.is_closed())
            .map(|tx| tx.value().clone())
    }

    /// Returns the registered sender and, only when created, its receiver.
    ///
    /// Start the new worker before the next await so cancellation cannot leave
    /// a registered channel without a consumer. Existing channels retain their
    /// original capacity. New channel capacity must satisfy `mpsc::channel`.
    pub async fn get_or_create(&self, key: K, capacity: usize) -> (Sender<T>, Option<Receiver<T>>) {
        let mut receiver = None;
        let sender = self
            .get_or_insert_with(key, || {
                let (sender, rx) = mpsc::channel(capacity);
                receiver = Some(rx);
                sender
            })
            .await;
        (sender, receiver)
    }

    /// Reuses a live sender or atomically creates its replacement.
    ///
    /// `create` runs synchronously under the registry shard lock. It should only
    /// prepare the sender and capture any initialization state (such as the
    /// receiver) for the caller; start the worker after this method returns.
    /// Do not block or reenter the registry from `create`.
    pub async fn get_or_insert_with<F>(&self, key: K, create: F) -> Sender<T>
    where
        F: FnOnce() -> Sender<T>,
    {
        if let Some(tx) = self.get(&key).await {
            return tx;
        }

        match self.workers.entry(key) {
            Entry::Occupied(mut entry) => {
                if entry.get().is_closed() {
                    entry.insert(create());
                }
                entry.get().clone()
            }
            Entry::Vacant(entry) => entry.insert(create()).value().clone(),
        }
    }

    /// Removes the key only if it still points to this worker's channel.
    pub async fn remove_if_same(&self, key: &K, tx: &Sender<T>) -> bool {
        self.workers
            .remove_if(key, |_, current| current.same_channel(tx))
            .is_some()
    }

    /// Number of registered entries, including senders whose receivers closed.
    pub async fn len(&self) -> usize {
        self.workers.len()
    }

    pub async fn is_empty(&self) -> bool {
        self.workers.is_empty()
    }
}

#[cfg(test)]
mod tests {
    use std::sync::Arc;
    use std::sync::atomic::{AtomicUsize, Ordering};

    use tokio::sync::{Barrier, mpsc};

    use crate::worker_registry::WorkerRegistry;

    #[tokio::test]
    async fn test_live_lookup_uses_read_lock() {
        let registry = Arc::new(WorkerRegistry::<_, ()>::new());
        let (sender, _receiver) = registry.get_or_create(1, 1).await;
        let guard = registry.workers.get(&1).unwrap();
        let (result_tx, result_rx) = std::sync::mpsc::channel();
        let worker_registry = registry.clone();
        let runtime = tokio::runtime::Handle::current();
        let thread = std::thread::spawn(move || {
            let result = runtime.block_on(worker_registry.get_or_create(1, 1));
            let _ = result_tx.send(result);
        });
        // Release the read guard before joining, even if lookup needs a write lock.
        let result = result_rx.recv_timeout(std::time::Duration::from_secs(5));
        drop(guard);
        thread.join().unwrap();
        let (reused, receiver) = result.expect("live lookup must not wait for an exclusive lock");
        assert!(sender.same_channel(&reused));
        assert!(receiver.is_none());
    }

    #[tokio::test]
    async fn test_reuses_live_sender_and_returns_receiver_to_caller() {
        let registry = WorkerRegistry::new();
        assert!(registry.is_empty().await);
        assert!(registry.get(&1).await.is_none());
        let mut receiver = None;
        let first = registry
            .get_or_insert_with(1, || {
                let (tx, rx) = mpsc::channel(1);
                receiver = Some(rx);
                tx
            })
            .await;
        let second = registry
            .get_or_insert_with(1, || panic!("live worker must be reused"))
            .await;
        assert!(first.same_channel(&second));
        assert!(registry.get(&1).await.unwrap().same_channel(&first));
        first.send(7).await.unwrap();
        assert_eq!(Some(7), receiver.as_mut().unwrap().recv().await);
        assert_eq!(1, registry.len().await);
        assert!(registry.remove_if_same(&1, &first).await);
        assert!(!registry.remove_if_same(&1, &first).await);
        assert!(registry.is_empty().await);
    }

    #[tokio::test]
    async fn test_old_cleanup_does_not_remove_replacement() {
        let registry = WorkerRegistry::<_, ()>::new();
        let (first, mut receiver) = mpsc::channel(1);
        registry.get_or_insert_with("table", || first.clone()).await;
        receiver.close();
        assert!(registry.get(&"table").await.is_none());
        // Closed entries remain accounted until replacement or explicit removal.
        assert_eq!(1, registry.len().await);
        let (second, _receiver) = mpsc::channel(1);
        registry
            .get_or_insert_with("table", || second.clone())
            .await;
        assert!(!registry.remove_if_same(&"table", &first).await);
        assert!(registry.get(&"table").await.unwrap().same_channel(&second));
        assert_eq!(1, registry.len().await);
        assert!(registry.remove_if_same(&"table", &second).await);
    }

    #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
    async fn test_concurrent_lookup_initializes_once() {
        let registry = Arc::new(WorkerRegistry::<_, ()>::new());
        let barrier = Arc::new(Barrier::new(3));
        let count = Arc::new(AtomicUsize::new(0));
        let mut tasks = Vec::new();
        for _ in 0..2 {
            let registry = registry.clone();
            let barrier = barrier.clone();
            let count = count.clone();
            tasks.push(tokio::spawn(async move {
                barrier.wait().await;
                let mut receiver = None;
                let tx = registry
                    .get_or_insert_with(1, || {
                        count.fetch_add(1, Ordering::Relaxed);
                        let (tx, rx) = mpsc::channel(1);
                        receiver = Some(rx);
                        tx
                    })
                    .await;
                // Keep the newly created receiver alive while both lookups run.
                barrier.wait().await;
                (tx, receiver)
            }));
        }
        barrier.wait().await;
        barrier.wait().await;
        let first = tasks.remove(0).await.unwrap();
        let second = tasks.remove(0).await.unwrap();
        assert!(first.0.same_channel(&second.0));
        assert_eq!(1, count.load(Ordering::Relaxed));
        assert_eq!(1, registry.len().await);
    }
    #[tokio::test]
    async fn test_channel_creation_replacement_and_cleanup() {
        let registry = WorkerRegistry::<_, usize>::new();
        let (first, receiver) = registry.get_or_create(1, 2).await;
        let mut receiver = receiver.unwrap();
        let (reused, absent) = registry.get_or_create(1, 3).await;
        assert!(absent.is_none());
        assert!(first.same_channel(&reused));
        assert_eq!(2, reused.max_capacity());
        first.send(7).await.unwrap();
        assert_eq!(Some(7), receiver.recv().await);
        receiver.close();
        let (replacement, receiver) = registry.get_or_create(1, 3).await;
        assert!(receiver.is_some());
        assert_eq!(3, replacement.max_capacity());
        assert!(!first.same_channel(&replacement));
        assert!(!registry.remove_if_same(&1, &first).await);
        assert!(registry.get(&1).await.unwrap().same_channel(&replacement));
        assert!(registry.remove_if_same(&1, &replacement).await);
    }

    #[tokio::test(flavor = "multi_thread", worker_threads = 2)]
    async fn test_concurrent_channel_creation_returns_one_receiver() {
        let registry = Arc::new(WorkerRegistry::<_, ()>::new());
        let barrier = Arc::new(Barrier::new(3));
        let mut tasks = Vec::new();
        for _ in 0..2 {
            let registry = registry.clone();
            let barrier = barrier.clone();
            tasks.push(tokio::spawn(async move {
                barrier.wait().await;
                let channel = registry.get_or_create(1, 2).await;
                
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #11364** (2026-12-17): **ci: refresh the v1.3 compatibility window for v1.3.2**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Refer to a related PR or issue link (optional)  #11362 and the [failed check on #11355](https://github.com/GreptimeTeam/greptimedb/actions/runs/50014965421/job/154173678667).  ## What's changed and what's your intention?  The compatibility updater on `release/v1.3` expects the latest published patch of each supported minor line. After v1.3.2 shipped, the check still found v1.3.1 in `tests/compatibility/ci.toml`.  Regenerate the PR window with `python3 .github/scripts/update-compat-versions.py --update --published-only`. This keeps v1.2.1 and replaces v1.3.1 with v1.3.2. The downgrade window and anchor checks stay unchanged.  ### Verification  - `python3 .github/scripts/update-compat-versions.py --check --published-only --check-anchors` reported the stale window before the update and passed afterward. - `python3 -m unittest discover -s .github/scripts/tests -p 'test_*.py'` passed all 36 tests.  ## PR Checklist Please convert it to a draft if some of the following conditions are not met.  - [ ] I have written the necessary rustdoc comments. - [ ] I have added the necessary unit tests and integration tests. - [ ] This PR requires documentation updates. - [ ] API changes are backward compatible. - [ ] Schema or data changes are backward compatible. - [ ] This PR needs to be backported to release branches, and I have added the `backport-<target>` labels (e.g. `backpor
  **Post-Mortem & Fix Analysis**:
  > <!-- pr-open-limit --> > [!WARNING] > @WenyXu has **8** open non-draft pull requests in this repository, over the limit of **5**.  Review is the scarcest resource here. Please land or close some of these before pushing this one forward.  - [PR 10263: docs\(rfc\)\: introduce explicit index build plans](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10263) - [PR 10265: docs\(rfc\)\: propose a sketch reader framework](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10265) - [PR 11234: feat\(query\)\: bind catalog\-backed table functions asynchronously](https://redirect.github.com/GreptimeTeam/greptimedb/pull/11234) - [PR 11344: perf\(mito2\)\: reuse the committed local manifest for remapping](https://redirect.github.com/GreptimeTeam/greptimedb/pull/11344) - [PR 11345: perf\(mito2\)\: stream remapped manifests into bounded staging uploads](https://redirect.github.com/GreptimeTeam/greptimedb/pull/11345) - [PR 11346: perf\(mito2\)\: encode the file inventory once per regio

- **Issue #11361** (2026-12-17): **fix(mito2): allow series index compaction during ordinary edits**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion  No prior issue  ## What's changed and what's your intention?  ### Problem  A normal direct ingest or `edit_region` puts a region in `Leader(Editing)` until its manifest update completes. Series-index maintenance skips that state, and `ManifestContext::publish_series_indexes()` returns `RegionBusy` after reading and merging the index inputs. The work is discarded and repeated on a later trigger even when the inputs have not changed.  ### Change  - Store the edit kind (`Ordinary` or `Staging`) with the region runtime state in `src/mito2/src/region.rs`. `Editing` records whether the edit belongs to a staging session, independently of `staging_partition_info()`. - Allow `ManifestContext::publish_series_indexes()` for `Leader(Writable)` and non-staging `Leader(Editing)`. The manifest write lock and existing checks on manager state, input metadata, region metadata, truncation, and pending tails remain in place. Staged `Editing` still returns `RegionBusy`. - Allow `SeriesIndexTask::maintain_region()` under the same predicate and skip while the region awaits its Leader lease. - Derive `MitoRegion::in_staging_session()` from the recorded edit kind.  ### Behavior changes  | Case | Before | After | | --- | --- | --- | | Series-index maintenance runs while a normal edit has the region in `Leader(Editing)` | Maintenance returns early. A merge that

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

### Incident Patch 1: `a4309cef` (2026-12-17)
**Commit Message**: fix(meta-srv): stop acknowledging skipped GCs as fully listed (#10602)

* fix(meta-srv): stop acknowledging skipped GCs as fully listed

A full-listing GC pass that bailed out at the entry safety checks still
returned needs_retry: false, so the metasrv handler treated the region as
fully listed and reset last_full_listing_time. Regions that kept hitting
those checks (pending WAL tails, a newer manifest, a manifest version
mismatch, or a failed manifest update probe) could therefore postpone
orphan reclamation indefinitely.

- mito2: distinguish 'skipped at the entry checks' from 'ran to the end'
  via RegionGcOutcome::completed, and only acknowledge processed regions
  that actually completed. The manifest update probe error no longer uses
  needs_retry, which is consumed by repartition cleanup and would create
  an empty tombstone for an active region. Count skipped passes under
  GC_ERRORS_TOTAL with a dedicated label and stop counting them in
  GC_RUNS_TOTAL.
- meta-srv: require processed_regions when advancing the full listing
  time, and stop pre-stamping last_full_listing_time on the force path so
  a failed RPC no longer burns a whole interval.

Signed-off-by: discord9 <[RED

**File**: `src/meta-srv/src/gc/handler.rs` (modified, +131/-1)
```diff
@@ -401,7 +401,10 @@ impl GcScheduler {
             }
             let fully_listed_regions = need_full_list_regions
                 .into_iter()
-                .filter(|r| !combined_report.need_retry_regions.contains(r))
+                .filter(|r| {
+                    combined_report.processed_regions.contains(r)
+                        && !combined_report.need_retry_regions.contains(r)
+                })
                 .collect::<HashSet<_>>();
 
             (combined_report, fully_listed_regions)
@@ -511,3 +514,130 @@ fn dropped_region_stat(region_id: RegionId) -> RegionStat {
         has_pending_tails: false,
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use std::time::Duration;
+
+    use super::*;
+    use crate::gc::mock::{TestEnv, new_empty_report_with};
+
+    async fn process_regions(env: &TestEnv, regions: &[RegionId]) -> GcReport {
+        env.scheduler
+            .process_datanode_gc(
+                Peer::new(1, ""),
+                regions
+                    .iter()
+                    .map(|&region| (region.table_id(), dropped_candidate(region)))
+                    .collect(),
+                HashSet::new(),
+                HashMap::new(),
+                ProcedureContext::default(),
+            )
+            .await
+            .unwrap()
+    }
+
+    #[tokio::test]
+    async fn test_gc_skipped_full_listing_does_not_reset_timer() {
+        let mut env = TestEnv::new();
+        env.scheduler.config.full_file_listing_interval = Duration::ZERO;
+        let region = RegionId::new(1, 1);
+        let old = Instant::now();
+        env.scheduler.region_gc_tracker.lock().await.insert(
+            region,
+            RegionGcInfo {
+                last_gc_time: old,
+                last_full_listing_time: Some(old),
+            },
+        );
+        // A skipped region can still have an empty deleted-files entry, but is not processed.
+        env.ctx.gc_reports.lock().unwrap().insert(
+            region,
+            GcReport {
+                deleted_files: HashMap::from([(region, vec![])]),
+                ..Default::default()
+            },
+        );
+
+        let report = process_regions(&env, &[region]).await;
+        assert!(!report.processed_regions.contains(&region));
+        assert!(!report.need_retry_regions.contains(&region));
+        let tracker = env.scheduler.region_gc_tracker.lock().await;
+        assert_eq!(tracker[&region].last_full_listing_time, Some(old));
+        assert!(tracker[&region].last_gc_time > old);
+    }
+
+    /// Only a full listing that is processed *and* does not need retry advances the
+    /// full-listing timer; fast listings never touch it.
+    #[tokio::test]
+    async fn test_gc_full_listing_timer_only_advances_when_fully_listed() {
+        let mut env = TestEnv::new();
+        env.scheduler.config.full_file_listing_interval = Duration::from_secs(3600);
+        let full = RegionId::new(1, 1);
+        let retry = RegionId::new(1, 2);
+        let fast = RegionId::new(1, 3);
+        // Past the interval, so both regions are listed fully without forcing.
+        let due = Instant::now() - Duration::from_secs(7200);
+        let recent = Instant::now();
+        {
+            let mut tracker = env.scheduler.region_gc_tracker.lock().await;
+            tracker.insert(
+                full,
+                RegionGcInfo {
+                    last_gc_time: due,
+                    last_full_listing_time: Some(due),
+                },
+            );
+            tracker.insert(
+                retry,
+                RegionGcInfo {
+                    last_gc_time: due,
+                    last_full_listing_time: Some(due),
+                },
+            );
+            // Full listed recently, so it is fast listed this round.
+            tracker.insert(
+                fast,
+                RegionGcInfo {
+                    last_gc_time: recent,
+                    last_full_listing_time: Some(recent),
+                },
+            );
+        }
+        {
+            let mut reports = env.ctx.gc_reports.lock().unwrap();
+            reports.insert(full, new_empty_report_with([full]));
+            reports.insert(
+                retry,
+                GcReport {
+                    processed_regions: HashSet::from([retry]),
+                    need_retry_regions: HashSet::from([retry]),
+                    ..Default::default()
+                },
+            );
+            reports.insert(fast, new_empty_report_with([fast]));
+        }
+
+        let report = process_regions(&env, &[full, retry, fast]).await;
+        assert_eq!(report.processed_regions, HashSet::from([full, retry, fast]));
+        assert_eq!(report.need_retry_regions, HashSet::from([retry]));
+        // One fast batch and one full batch.
+        assert_eq!(*env.ctx.gc_regions_calls.lock().unwrap(), 2);
+        {
+            let tracker = env.scheduler.region_gc_tracker.lock().await;
+            assert!(tra
```

**File**: `src/meta-srv/src/gc/mock/basic.rs` (modified, +5/-3)
```diff
@@ -12,7 +12,7 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
-use std::collections::HashMap;
+use std::collections::{HashMap, HashSet};
 use std::sync::{Arc, Mutex};
 use std::time::Instant;
 
@@ -26,6 +26,7 @@ use store_api::storage::{FileId, FileRefsManifest, GcReport, RegionId};
 
 use crate::gc::mock::{
     MockSchedulerCtx, TEST_REGION_SIZE_200MB, TestEnv, mock_region_stat, new_candidate,
+    new_empty_report_with,
 };
 use crate::gc::{GcScheduler, GcSchedulerOptions};
 
@@ -71,6 +72,7 @@ async fn test_parallel_process_datanodes_with_candidates() {
         region_id,
         GcReport {
             deleted_files: HashMap::from([(region_id, deleted_files.clone())]),
+            processed_regions: HashSet::from([region_id]),
             ..Default::default()
         },
     );
@@ -135,7 +137,7 @@ async fn test_handle_tick() {
     let candidates = HashMap::from([(table_id, vec![new_candidate(region_id, 1.0)])]);
 
     let mut gc_reports = HashMap::new();
-    gc_reports.insert(region_id, GcReport::default());
+    gc_reports.insert(region_id, new_empty_report_with([region_id]));
     let file_refs = FileRefsManifest {
         manifest_version: HashMap::from([(region_id, 1)]),
         ..Default::default()
@@ -227,7 +229,7 @@ async fn test_handle_manual_gc_without_regions_records_manual_event_context() {
             )])))),
             gc_reports: Arc::new(Mutex::new(HashMap::from([(
                 region_id,
-                GcReport::default(),
+                new_empty_report_with([region_id]),
             )]))),
             candidates: Arc::new(Mutex::new(Some(candidates))),
             file_refs: Arc::new(Mutex::new(Some(file_refs))),
```

**File**: `src/meta-srv/src/gc/mock/concurrent.rs` (modified, +6/-5)
```diff
@@ -26,6 +26,7 @@ use store_api::storage::{FileId, FileRefsManifest, GcReport, RegionId};
 
 use crate::gc::mock::{
     MockSchedulerCtx, TEST_REGION_SIZE_200MB, mock_candidate, mock_region_stat, new_candidate,
+    new_empty_report_with,
 };
 use crate::gc::{GcScheduler, GcSchedulerOptions};
 
@@ -45,6 +46,7 @@ async fn test_concurrent_table_processing_limits() {
             region_id,
             GcReport {
                 deleted_files: HashMap::from([(region_id, vec![FileId::random()])]),
+                processed_regions: HashSet::from([region_id]),
                 ..Default::default()
             },
         );
@@ -141,6 +143,7 @@ async fn test_datanode_processes_tables_with_partial_gc_failures() {
         region1,
         GcReport {
             deleted_files: HashMap::from([(region1, vec![])]),
+            processed_regions: HashSet::from([region1]),
             ..Default::default()
         },
     );
@@ -241,6 +244,7 @@ async fn test_region_gc_concurrency_limit() {
                     region_id,
                     vec![FileId::random(), FileId::random()],
                 )]),
+                processed_regions: HashSet::from([region_id]),
                 ..Default::default()
             },
         );
@@ -352,6 +356,7 @@ async fn test_region_gc_concurrency_with_partial_failures() {
                         region_id,
                         vec![FileId::random(), FileId::random()],
                     )]),
+                    processed_regions: HashSet::from([region_id]),
                     ..Default::default()
                 },
             );
@@ -505,11 +510,7 @@ async fn test_region_gc_concurrency_with_retryable_errors() {
             (
                 region_id,
                 // mock the actual gc report with deleted files when succeeded(even no files to delete)
-                GcReport::new(
-                    HashMap::from([(region_id, vec![])]),
-                    Default::default(),
-                    HashSet::new(),
-                ),
+                new_empty_report_with([region_id]),
             )
         })
         .collect();
```

**File**: `src/meta-srv/src/gc/mock/full_list.rs` (modified, +3/-0)
```diff
@@ -40,6 +40,7 @@ async fn test_full_file_listing_first_time_gc() {
 
     let gc_report = GcReport {
         deleted_files: HashMap::from([(region_id, vec![FileId::random(), FileId::random()])]),
+        processed_regions: HashSet::from([region_id]),
         ..Default::default()
     };
 
@@ -114,6 +115,7 @@ async fn test_full_file_listing_interval_enforcement() {
 
     let gc_report = GcReport {
         deleted_files: HashMap::from([(region_id, vec![FileId::random(), FileId::random()])]),
+        processed_regions: HashSet::from([region_id]),
         ..Default::default()
     };
 
@@ -217,6 +219,7 @@ async fn test_full_file_listing_no_interval_passed() {
 
     let gc_report = GcReport {
         deleted_files: HashMap::from([(region_id, vec![FileId::random(), FileId::random()])]),
+        processed_regions: HashSet::from([region_id]),
         ..Default::default()
     };
 
```

**File**: `src/meta-srv/src/gc/mock/integration.rs` (modified, +2/-1)
```diff
@@ -12,7 +12,7 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
-use std::collections::HashMap;
+use std::collections::{HashMap, HashSet};
 use std::sync::{Arc, Mutex};
 use std::time::Instant;
 
@@ -52,6 +52,7 @@ async fn test_full_gc_workflow() {
         region_id,
         GcReport {
             deleted_files: HashMap::from([(region_id, vec![FileId::random(), FileId::random()])]),
+            processed_regions: HashSet::from([region_id]),
             ..Default::default()
         },
     );
```

**File**: `src/meta-srv/src/gc/mock/misc.rs` (modified, +5/-5)
```diff
@@ -19,9 +19,9 @@ use std::time::Instant;
 use common_meta::peer::Peer;
 use common_procedure::ProcedureContext;
 use common_telemetry::init_default_ut_logging;
-use store_api::storage::{FileRefsManifest, GcReport, RegionId};
+use store_api::storage::{FileRefsManifest, RegionId};
 
-use crate::gc::mock::{MockSchedulerCtx, new_candidate};
+use crate::gc::mock::{MockSchedulerCtx, new_candidate, new_empty_report_with};
 use crate::gc::{GcScheduler, GcSchedulerOptions};
 
 /// Edge Case Tests
@@ -115,9 +115,9 @@ async fn test_multiple_regions_per_table() {
     )]);
 
     let mut gc_reports = HashMap::new();
-    gc_reports.insert(region1, GcReport::default());
-    gc_reports.insert(region2, GcReport::default());
-    gc_reports.insert(region3, GcReport::default());
+    gc_reports.insert(region1, new_empty_report_with([region1]));
+    gc_reports.insert(region2, new_empty_report_with([region2]));
+    gc_reports.insert(region3, new_empty_report_with([region3]));
 
     let file_refs = FileRefsManifest {
         manifest_version: HashMap::from([(region1, 1), (region2, 1), (region3, 1)]),
```

**File**: `src/mito2/src/gc.rs` (modified, +44/-26)
```diff
@@ -390,6 +390,7 @@ impl LocalGcWorker {
                 removed_files,
                 extension_cleanup_failed,
                 snapshot_changed,
+                completed,
             } = outcome;
             let index_files = removed_files
                 .iter()
@@ -410,7 +411,9 @@ impl LocalGcWorker {
             } else {
                 deleted_files.insert(*region_id, data_files);
                 deleted_indexes.insert(*region_id, index_files);
-                processed_regions.insert(*region_id);
+                if completed {
+                    processed_regions.insert(*region_id);
+                }
             }
             debug!(
                 "GC for region {} took {} secs.",
@@ -434,9 +437,8 @@ impl LocalGcWorker {
 
 /// Per-region outcome of [`LocalGcWorker::do_region_gc`].
 ///
-/// `extension_cleanup_failed` records whether a registered extension's
-/// [`RegionHook::on_region_gc`] could not finish; the caller must then keep the
-/// region un-acknowledged (retry set) so the next GC pass replays the callback.
+/// An entry safety skip is neither completed nor retried; other unfinished
+/// work is retried through `extension_cleanup_failed` or `snapshot_changed`.
 pub(crate) struct RegionGcOutcome {
     /// Files physically deleted this pass.
     pub removed_files: Vec<RemovedFile>,
@@ -450,6 +452,9 @@ pub(crate) struct RegionGcOutcome {
     /// `true` if the manifest snapshot or leadership changed before deletion;
     /// the caller retries the region next pass.
     pub snapshot_changed: bool,
+    /// Whether GC proceeded past the entry safety checks. A skipped pass
+    /// reports `false` so the metasrv does not acknowledge it as fully listed.
+    pub completed: bool,
 }
 
 impl LocalGcWorker {
@@ -479,12 +484,6 @@ impl LocalGcWorker {
         region: Option<MitoRegionRef>,
         tmp_ref_files: &HashSet<FileRef>,
     ) -> Result<RegionGcOutcome> {
-        let mode = if self.full_file_listing {
-            "full_listing"
-        } else {
-            "fast"
-        };
-        GC_RUNS_TOTAL.with_label_values(&[mode]).inc();
         debug!(
             "Doing gc for region {}, {}",
             region_id,
@@ -531,26 +530,38 @@ impl LocalGcWorker {
                     removed_files: vec![],
                     extension_cleanup_failed: file_ref_manifest_version.is_none(),
                     snapshot_changed: false,
+                    completed: false,
                 });
             }
             // SSTs written for pending tails but not committed yet, and SSTs of a newer
             // manifest, are not in this snapshot, so a full listing would take them for orphans.
-            if self.full_file_listing
-                && (!manifest.pending_tails.is_empty()
-                    || manager.has_update().await.unwrap_or_else(|e| {
-                        warn!(e; "Failed to check manifest updates of region {}", region_id);
-                        true
-                    }))
-            {
-                info!(
-                    "Skip full listing GC for region {}: it has pending WAL tails or a newer manifest may exist",
-                    region_id
-                );
-                return Ok(RegionGcOutcome {
-                    removed_files: vec![],
-                    extension_cleanup_failed: false,
-                    snapshot_changed: false,
-                });
+            if self.full_file_listing {
+                let skip_reason = if !manifest.pending_tails.is_empty() {
+                    Some("pending_tails")
+                } else {
+                    match manager.has_update().await {
+                        Ok(true) => Some("newer_manifest"),
+                        Ok(false) => None,
+                        Err(e) => {
+                            warn!(e; "Failed to check manifest updates of region {}", region_id);
+                            Some("list_failed")
+                        }
+                    }
+                };
+                if let Some(reason) = skip_reason {
+                    info!("Skip full listing GC for region {}: {}", region_id, reason);
+                    GC_ERRORS_TOTAL.with_label_values(&[reason]).inc();
+                    // Leaving full listing unacknowledged keeps its previous timestamp,
+                    // so the next selected GC retries it. Reporting the region in
+                    // `need_retry_regions` instead would keep a repartition tombstone
+                    // for an active region that has never been repartitioned.
+                    return Ok(RegionGcOutcome {
+                        removed_files: vec![],
+                        extension_cleanup_failed: false,
+                        snapshot_changed: false,
+                        completed: false,
+                    });
+                }
             }
             Some(manifest)
         } else {
@@ -573,6 +584,12 @@ impl LocalGcWorker {
         } else {
             vec
```

**File**: `src/mito2/src/gc/worker_test.rs` (modified, +44/-8)
```diff
@@ -44,7 +44,7 @@ use crate::error::UnexpectedSnafu;
 use crate::gc::{DeletableFiles, GcConfig, LocalGcWorker, should_delete_file};
 use crate::manifest::action::{RegionEdit, RegionMetaAction, RegionMetaActionList, RemovedFile};
 use crate::manifest::storage::{delta_file, gen_path};
-use crate::metrics::GC_SKIPPED_UNPARSABLE_FILES;
+use crate::metrics::{GC_ERRORS_TOTAL, GC_SKIPPED_UNPARSABLE_FILES};
 use crate::region::{MitoRegionRef, RegionLeaderState};
 use crate::sst::file::{ColumnIndexMetadata, FileHandle, FileMeta, IndexType, RegionIndexId};
 use crate::sst::location;
@@ -663,6 +663,7 @@ impl oio::List for BlockingLister {
 #[case::pending_tails("pending_tails")]
 #[case::newer_manifest("newer_manifest")]
 #[case::manifest_list_failure("manifest_list_failure")]
+#[case::manifest_mismatch("manifest_mismatch")]
 #[tokio::test]
 async fn test_full_listing_gc_skips_region(#[case] cause: &str) {
     let fail_manifest_lists = Arc::new(AtomicBool::new(false));
@@ -698,17 +699,30 @@ async fn test_full_listing_gc_skips_region(#[case] cause: &str) {
         .await
         .unwrap();
     let region = engine.get_region(region_id).unwrap();
-    let run_gc = async || {
-        let file_ref_manifest = FileRefsManifest {
+    let run_gc = async |full_file_listing, mismatch| {
+        let mut file_ref_manifest = FileRefsManifest {
             file_refs: Default::default(),
             manifest_version: [(region_id, region.manifest_ctx.manifest_version().await)].into(),
             cross_region_refs: HashMap::new(),
         };
+        if mismatch {
+            let version = region.manifest_ctx.manifest_version().await;
+            file_ref_manifest
+                .manifest_version
+                .insert(region_id, version + 1);
+        }
         let regions = BTreeMap::from([(region_id, Some(region.clone()))]);
-        let gc_worker = create_gc_worker(&engine, regions, &file_ref_manifest, true).await;
-        gc_worker.run().await.unwrap();
+        let gc_worker =
+            create_gc_worker(&engine, regions, &file_ref_manifest, full_file_listing).await;
+        gc_worker.run().await.unwrap()
     };
-    run_gc().await;
+    let report = run_gc(true, false).await;
+    assert!(report.processed_regions.contains(&region_id));
+    let fast_report = run_gc(false, false).await;
+    assert!(
+        fast_report.processed_regions.contains(&region_id),
+        "a successful fast GC must still acknowledge the region as processed"
+    );
     assert_eq!(1, hook.gc_calls.load(Ordering::Relaxed));
 
     match cause {
@@ -724,11 +738,33 @@ async fn test_full_listing_gc_skips_region(#[case] cause: &str) {
             let object_store = region.access_layer.object_store();
             object_store.write(&path, b"".as_slice()).await.unwrap();
         }
-        _ => fail_manifest_lists.store(true, Ordering::Relaxed),
+        "manifest_list_failure" => fail_manifest_lists.store(true, Ordering::Relaxed),
+        "manifest_mismatch" => {}
+        _ => unreachable!(),
     }
-    run_gc().await;
+    let error_label = match cause {
+        "pending_tails" => "pending_tails",
+        "newer_manifest" => "newer_manifest",
+        "manifest_list_failure" => "list_failed",
+        "manifest_mismatch" => "manifest_mismatch",
+        _ => unreachable!(),
+    };
+    let errors = GC_ERRORS_TOTAL.with_label_values(&[error_label]).get();
+    let report = run_gc(true, cause == "manifest_mismatch").await;
 
     assert_eq!(1, hook.gc_calls.load(Ordering::Relaxed));
+    assert!(
+        !report.processed_regions.contains(&region_id),
+        "an incomplete GC must not acknowledge the region as processed"
+    );
+    assert!(
+        !report.need_retry_regions.contains(&region_id),
+        "only a missing manifest version sends a region through repartition retry"
+    );
+    assert!(
+        GC_ERRORS_TOTAL.with_label_values(&[error_label]).get() > errors,
+        "the matching error counter must increment"
+    );
 }
 
 /// A manifest edit committed while GC is listing objects (for example an
```

---

### Incident Patch 2: `c1c84d49` (2026-12-17)
**Commit Message**: fix(meta-srv): serialize batch GC with same-table repartition (#11350)

* fix(meta-srv): hold physical table read locks during batch GC

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* refactor(meta-srv): reuse the locked batch route snapshot for GC

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* refactor(meta-srv): share logical table GC errors and clarify lock scope

Signed-off-by: discord9 <[REDACTED_EMAIL]>

---------

Signed-off-by: discord9 <[REDACTED_EMAIL]>

**File**: `src/meta-srv/src/gc/mock/basic.rs` (modified, +72/-0)
```diff
@@ -267,3 +267,75 @@ async fn test_handle_manual_gc_without_regions_records_manual_event_context() {
         &[PersistentEventContext::new(TriggerReason::Manual)]
     );
 }
+
+#[tokio::test]
+async fn test_manual_gc_rejects_logical_table_regions_before_submission() {
+    use std::time::Duration;
+
+    init_default_ut_logging();
+
+    let physical_table_id = 1024;
+    let logical_table_id = 2048;
+    let physical_region = RegionId::new(physical_table_id, 1);
+    let logical_region = RegionId::new(logical_table_id, 1);
+    let peer = Peer::new(1, "");
+
+    let ctx = Arc::new(
+        MockSchedulerCtx {
+            gc_reports: Arc::new(Mutex::new(HashMap::from([(
+                physical_region,
+                new_empty_report_with([physical_region]),
+            )]))),
+            ..Default::default()
+        }
+        .with_table_routes(HashMap::from([
+            (
+                physical_table_id,
+                (physical_table_id, vec![(physical_region, peer.clone())]),
+            ),
+            (
+                logical_table_id,
+                (physical_table_id, vec![(physical_region, peer)]),
+            ),
+        ])),
+    );
+    let scheduler = GcScheduler {
+        ctx: ctx.clone(),
+        runtime_switch_manager: crate::gc::scheduler::new_test_runtime_switch_manager(),
+        receiver: GcScheduler::channel().1,
+        config: GcSchedulerOptions::default(),
+        region_gc_tracker: Arc::new(tokio::sync::Mutex::new(HashMap::new())),
+        last_tracker_cleanup: Arc::new(tokio::sync::Mutex::new(Instant::now())),
+    };
+
+    let err = scheduler
+        .handle_manual_gc(
+            Some(vec![physical_region, logical_region]),
+            Some(false),
+            Some(Duration::from_secs(1)),
+            ProcedureContext::default(),
+        )
+        .await
+        .unwrap_err();
+    assert!(
+        matches!(err, crate::error::Error::InvalidArguments { .. }),
+        "expected invalid arguments, got: {err:?}"
+    );
+    assert!(err.to_string().contains("logical table"), "{err}");
+    assert_eq!(
+        *ctx.gc_regions_calls.lock().unwrap(),
+        0,
+        "invalid logical region must be rejected before submitting GC"
+    );
+
+    scheduler
+        .handle_manual_gc(
+            Some(vec![physical_region]),
+            Some(false),
+            Some(Duration::from_secs(1)),
+            ProcedureContext::default(),
+        )
+        .await
+        .unwrap();
+    assert_eq!(*ctx.gc_regions_calls.lock().unwrap(), 1);
+}
```

**File**: `src/meta-srv/src/gc/procedure.rs` (modified, +411/-136)
```diff
@@ -27,7 +27,7 @@ use common_meta::instruction::{
 use common_meta::key::TableMetadataManagerRef;
 use common_meta::key::runtime_switch::RuntimeSwitchManagerRef;
 use common_meta::key::table_repart::TableRepartValue;
-use common_meta::key::table_route::PhysicalTableRouteValue;
+use common_meta::key::table_route::{PhysicalTableRouteValue, TableRouteValue};
 use common_meta::lock_key::{RegionLock, TableLock};
 use common_meta::peer::Peer;
 use common_meta::rpc::ddl::TriggerReason;
@@ -49,8 +49,8 @@ use table::metadata::TableId;
 
 use crate::error::{self, KvBackendSnafu, Result, SerializeToJsonSnafu, TableMetadataManagerSnafu};
 use crate::event::gc::{BATCH_GC_EVENT_TYPE, BatchGcEvent};
-use crate::gc::util::table_route_to_region;
-use crate::gc::{Peer2Regions, Region2Peers};
+use crate::gc::Region2Peers;
+use crate::gc::util::{logical_table_gc_error, table_route_to_region};
 use crate::handler::HeartbeatMailbox;
 use crate::metrics::{METRIC_META_GC_DATANODE_CALLS_TOTAL, METRIC_META_GC_FAILED_REGIONS_TOTAL};
 use crate::procedure::utils::{instruction_error_result, instruction_to_error};
@@ -390,74 +390,40 @@ impl BatchGcProcedure {
         self.data.gc_report = Some(report);
     }
 
-    async fn get_table_route(
+    /// Loads physical routes for the given tables and rejects missing or logical routes.
+    async fn load_physical_table_routes(
         &self,
-        table_id: TableId,
-    ) -> Result<(TableId, PhysicalTableRouteValue)> {
-        self.table_metadata_manager
-            .table_route_manager()
-            .get_physical_table_route(table_id)
-            .await
-            .context(TableMetadataManagerSnafu)
-    }
-
-    /// Return related regions for the given regions.
-    /// The returned map uses the input region as key, and all other regions
-    /// from the same table as values (excluding the input region itself).
-    async fn find_related_regions(
-        &self,
-        regions: &[RegionId],
-    ) -> Result<HashMap<RegionId, HashSet<RegionId>>> {
-        let table_ids: HashSet<TableId> = regions.iter().map(|r| r.table_id()).collect();
-        let table_ids = table_ids.into_iter().collect::<Vec<_>>();
-
+        table_ids: &[TableId],
+    ) -> Result<HashMap<TableId, PhysicalTableRouteValue>> {
         let table_routes = self
             .table_metadata_manager
             .table_route_manager()
-            .batch_get_physical_table_routes(&table_ids)
+            .table_route_storage()
+            .batch_get(table_ids)
             .await
             .context(TableMetadataManagerSnafu)?;
 
-        if table_routes.len() != table_ids.len() {
-            // batch_get_physical_table_routes returns a subset on misses; treat that as error
-            for table_id in &table_ids {
-                if !table_routes.contains_key(table_id) {
-                    // indicate is a logical table id
-                    return error::InvalidArgumentsSnafu {
-                    err_msg: format!(
-                        "Unexpected logical table route: table {} resolved to physical table regions",
-                        table_id
-                    ),
+        let mut physical_routes = HashMap::with_capacity(table_ids.len());
+        for (table_id, table_route) in table_ids.iter().copied().zip(table_routes) {
+            let table_route = match table_route {
+                Some(TableRouteValue::Physical(table_route)) => table_route,
+                Some(TableRouteValue::Logical(logical)) => {
+                    return Err(logical_table_gc_error(
+                        table_id,
+                        logical.physical_table_id(),
+                    ));
                 }
+                None => {
+                    return error::InvalidArgumentsSnafu {
+                        err_msg: format!("Table route not found for table {table_id}"),
+                    }
                     .fail();
                 }
-            }
-        }
-
-        let mut table_all_regions: HashMap<TableId, HashSet<RegionId>> = HashMap::new();
-        for (table_id, table_route) in table_routes {
-            let all_regions: HashSet<RegionId> = table_route
-                .region_routes
-                .iter()
-                .map(|r| r.region.id)
-                .collect();
-
-            table_all_regions.insert(table_id, all_regions);
-        }
-
-        let mut related_regions: HashMap<RegionId, HashSet<RegionId>> = HashMap::new();
-        for region_id in regions {
-            let table_id = region_id.table_id();
-            if let Some(all_regions) = table_all_regions.get(&table_id) {
-                let mut related: HashSet<RegionId> = all_regions.clone();
-                related.remove(region_id);
-                related_regions.insert(*region_id, related);
-            } else {
-                related_regions.insert(*region_id, Default::default());
-            }
+            };
+            physical_routes.insert(table_id, table_route);
         }
 
-  
```

**File**: `src/meta-srv/src/gc/scheduler.rs` (modified, +5/-2)
```diff
@@ -39,6 +39,7 @@ use crate::gc::ctx::SchedulerCtx;
 use crate::gc::dropped::DroppedRegionCollector;
 use crate::gc::options::{GcSchedulerOptions, TICKER_INTERVAL};
 use crate::gc::tracker::RegionGcTracker;
+use crate::gc::util::validate_physical_regions;
 #[cfg(feature = "enterprise")]
 use crate::metrics::METRIC_META_GC_SOFT_DROP_PURGES_TOTAL;
 use crate::metrics::{
@@ -326,6 +327,8 @@ impl GcScheduler {
         let full_listing = full_file_listing.unwrap_or(false);
         let gc_timeout = timeout.unwrap_or(self.config.mailbox_timeout);
 
+        validate_physical_regions(self.ctx.as_ref(), &regions).await?;
+
         let region_set: HashSet<RegionId> = regions.iter().copied().collect();
         let table_reparts = self.ctx.get_table_reparts().await?;
         let dropped_collector =
@@ -889,9 +892,9 @@ mod tests {
 
         async fn get_table_route(
             &self,
-            _table_id: TableId,
+            table_id: TableId,
         ) -> Result<(TableId, PhysicalTableRouteValue)> {
-            unreachable!("get_table_route should not be called in this test")
+            Ok((table_id, PhysicalTableRouteValue::default()))
         }
 
         async fn batch_get_table_route(
```

**File**: `src/meta-srv/src/gc/util.rs` (modified, +42/-0)
```diff
@@ -12,12 +12,54 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
+use std::collections::BTreeSet;
+
 use common_meta::key::table_route::PhysicalTableRouteValue;
 use common_telemetry::warn;
 use store_api::storage::RegionId;
+use table::metadata::TableId;
 
+use crate::error::{self, Result};
+use crate::gc::ctx::SchedulerCtx;
 use crate::gc::{Peer2Regions, Region2Peers};
 
+/// Builds the error rejecting GC for regions of a logical table.
+pub(crate) fn logical_table_gc_error(
+    table_id: TableId,
+    physical_table_id: TableId,
+) -> error::Error {
+    error::InvalidArgumentsSnafu {
+        err_msg: format!(
+            "Cannot GC regions of logical table {table_id}: its regions belong to physical table {physical_table_id}"
+        ),
+    }
+    .build()
+}
+
+/// Rejects region table IDs that resolve to a different physical table.
+pub(crate) fn ensure_physical_table_id(
+    table_id: TableId,
+    physical_table_id: TableId,
+) -> Result<()> {
+    if table_id != physical_table_id {
+        return Err(logical_table_gc_error(table_id, physical_table_id));
+    }
+    Ok(())
+}
+
+/// Validates that every region belongs to a physical table before GC submission.
+pub(crate) async fn validate_physical_regions(
+    ctx: &dyn SchedulerCtx,
+    region_ids: &[RegionId],
+) -> Result<()> {
+    let table_ids: BTreeSet<TableId> = region_ids.iter().map(|region| region.table_id()).collect();
+    for table_id in table_ids {
+        let (physical_table_id, _) = ctx.get_table_route(table_id).await?;
+        ensure_physical_table_id(table_id, physical_table_id)?;
+    }
+    Ok(())
+}
+
 pub fn table_route_to_region(
     table_route: &PhysicalTableRouteValue,
     table_regions: &[RegionId],
```

---

### Incident Patch 3: `15f84c43` (2026-12-16)
**Commit Message**: fix(common-recordbatch): push down literal IN on tag and timestamp columns (#11085)

* fix(common-recordbatch): treat IN list as an equality chain

`tag IN ('a','b')` now produces the same `SimplePredicate::OrEqChain` as
the equivalent `OR` of equalities, so it reaches the encoded-primary-key
fast path (`CompiledFastPath::InList`) instead of falling through to no
pruning at all. Only non-negated lists of non-NULL literals on a single
resolvable column are accepted; anything else keeps the previous behaviour.

Because the datanode pushdown classification is derived from the same
recognizer, a tag/timestamp IN list becomes Exact. That is sound: the gate
is restricted to Tag/Timestamp, where the OR form is already Exact, and the
two forms now produce an identical predicate and evaluation mask. Field
columns remain Inexact.

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* fix(common-recordbatch): decline IN lists the equality chain cannot reproduce

Two shapes reached the new `Expr::InList` lowering but are not equivalent to an
`OrEqChain`, so they now fall back to the residual filter:

* Floating point membership. DataFusion's physical `InList` compares float bit
  patterns, while the c

**File**: `.github/scripts/query-regression-run.py` (modified, +1/-0)
```diff
@@ -44,6 +44,7 @@
     "tests/perf/query_cases/promql_range_boundary/case.toml",
     "tests/perf/query_cases/promql_instant_last_row_9034/case.toml",
     "tests/perf/query_cases/mito_prefilter_all_match/case.toml",
+    "tests/perf/query_cases/sql_in_list_filter/case.toml",
 ]
 
 HEAVY_CASES = [
```

**File**: `src/common/recordbatch/src/filter.rs` (modified, +16/-10)
```diff
@@ -210,17 +210,23 @@ impl SimpleFilterEvaluator {
         Value::try_from(ScalarValue::try_from_array(literal.get().0, 0).ok()?).ok()
     }
 
-    /// Returns equality-OR literals, or None for other predicates or unsupported values.
+    /// Returns the literals of an equality `OR` chain or a standalone `IN` list, and none for a
+    /// mixed disjunction or any other predicate.
     pub fn literal_list_values(&self) -> Option<Vec<Value>> {
-        let SimplePredicate::OrEqChain { literals } = &self.predicate else {
-            return None;
-        };
-        literals
-            .iter()
-            .map(|literal| {
-                Value::try_from(ScalarValue::try_from_array(literal.get().0, 0).ok()?).ok()
-            })
-            .collect()
+        match &self.predicate {
+            SimplePredicate::OrEqChain { literals } => literals
+                .iter()
+                .map(|literal| {
+                    Value::try_from(ScalarValue::try_from_array(literal.get().0, 0).ok()?).ok()
+                })
+                .collect(),
+            SimplePredicate::InList(in_list) => in_list
+                .literals()
+                .iter()
+                .map(|literal| Value::try_from(literal.clone()).ok())
+                .collect(),
+            _ => None,
+        }
     }
 
     pub fn evaluate_scalar(&self, input: &ScalarValue) -> Result<bool> {
```

**File**: `src/common/recordbatch/src/filter/predicate.rs` (modified, +561/-12)
```diff
@@ -14,6 +14,7 @@
 
 //! Predicate recognition, execution, and lazily compiled regular expressions.
 
+use std::collections::HashSet;
 use std::fmt;
 #[cfg(test)]
 use std::sync::atomic::{AtomicUsize, Ordering};
@@ -25,11 +26,13 @@ use datafusion_common::arrow::buffer::BooleanBuffer;
 use datafusion_common::arrow::compute::kernels::cmp;
 use datafusion_common::cast::as_string_array;
 use datafusion_expr::{Expr, Operator};
+use datafusion_physical_expr::PhysicalExpr;
+use datafusion_physical_expr::expressions::{Column as PhysicalColumn, InListExpr};
 use datatypes::arrow::array::{
     Array, ArrayAccessor, ArrayData, BooleanArray, BooleanBufferBuilder, DictionaryArray,
-    StringArrayType,
+    RecordBatch, StringArrayType,
 };
-use datatypes::arrow::datatypes::{DataType, UInt32Type};
+use datatypes::arrow::datatypes::{DataType, Field, Schema, UInt32Type};
 use datatypes::arrow::error::ArrowError;
 use datatypes::compute::or_kleene;
 use regex_automata::Input;
@@ -50,6 +53,7 @@ pub(crate) enum SimplePredicate {
     OrEqChain {
         literals: Vec<Scalar<ArrayRef>>,
     },
+    InList(InList),
     IsNull {
         negated: bool,
     },
@@ -113,6 +117,19 @@ impl SimplePredicate {
                     regex_negative,
                 })
             }
+            Expr::InList(in_list) if !in_list.negated => {
+                Self::check_column(&in_list.expr, column_type)?;
+                let mut literals = Vec::with_capacity(in_list.list.len());
+                for member in &in_list.list {
+                    let Expr::Literal(literal, _) = member else {
+                        return None;
+                    };
+                    literals.push(literal.clone());
+                }
+                // Standalone IN only: a list nested in an `OR` stays an `Or` node, so a mixed
+                // disjunction never exposes a partial literal list to the primary-key codec.
+                Some(Self::InList(InList::try_new(literals, column_type)?))
+            }
             Expr::IsNull(column) | Expr::IsNotNull(column) => {
                 Self::check_column(column, column_type)?;
                 Some(Self::IsNull {
@@ -193,6 +210,7 @@ impl SimplePredicate {
                 }
                 Ok(result)
             }
+            Self::InList(in_list) => in_list.evaluate(input, len),
             Self::IsNull { negated } => {
                 let values = match input.get().0.logical_nulls() {
                     Some(nulls) if *negated => nulls.inner().clone(),
@@ -286,6 +304,193 @@ impl SimplePredicate {
     }
 }
 
+/// A standalone `col IN (...)` list, answered from a hash set of its literals.
+///
+/// Only value types whose equality is exact set membership are admitted: the integers, dates,
+/// booleans, the string variants and timestamps. Floats are declined because this evaluator
+/// treats `-0.0` and `+0.0` as equal while a `to_bits()` set would not; binary and nested types
+/// are declined as well, and so is any list with a `NULL` member, which would leave unmatched
+/// rows `NULL` instead of `false`.
+#[derive(Debug, Clone)]
+pub(crate) struct InList {
+    /// The admitted literals in SQL order.
+    literals: Vec<ScalarValue>,
+    /// The distinct literals, keyed for the single-value probes of metadata pruning and scalar
+    /// evaluation.
+    members: Arc<HashSet<ScalarValue>>,
+    /// The batch evaluator, built once from the literals in SQL order.
+    expr: Arc<InListExpr>,
+    /// Schema of a plain batch holding the list's value type.
+    schema: Arc<Schema>,
+}
+
+impl InList {
+    /// Builds an IN list, or `None` when the list cannot be answered from a hash set.
+    ///
+    /// `column_type` is the column's resolved type when the caller knows it; a dictionary column
+    /// matches through its value type, and the literals must then hold that type.
+    pub(crate) fn try_new(
+        literals: Vec<ScalarValue>,
+        column_type: Option<&DataType>,
+    ) -> Option<Self> {
+        let mut values = Vec::with_capacity(literals.len());
+        let mut value_type = None;
+        for literal in literals {
+            let value = match literal {
+                ScalarValue::Dictionary(_, value) => *value,
+                value => value,
+            };
+            if value.is_null() || !Self::supports(&value.data_type()) {
+                return None;
+            }
+            match &value_type {
+                Some(value_type) => {
+                    if value_type != &value.data_type() {
+                        return None;
+                    }
+                }
+                None => value_type = Some(value.data_type()),
+            }
+            values.push(value);
+        }
+        let value_type = value_type?;
+        if let Some(column_type) = column_type
+            && Self::value_type_of(column_type) != &value_type
+        {
+            return None;
+        }
+        let array = ScalarValue::iter_to_array(values.iter().
```

**File**: `src/common/recordbatch/src/filter/timestamp.rs` (modified, +57/-14)
```diff
@@ -18,9 +18,9 @@ use common_time::timestamp::div_mod_units;
 use datafusion_common::ScalarValue;
 use datafusion_common::arrow::array::{ArrayRef, Datum, Scalar};
 use datafusion_expr::Operator;
-use datatypes::arrow::datatypes::TimeUnit;
+use datatypes::arrow::datatypes::{DataType, TimeUnit};
 
-use crate::filter::predicate::SimplePredicate;
+use crate::filter::predicate::{InList, SimplePredicate};
 
 /// Builds a tz-naive timestamp literal for `value` in `unit`.
 pub fn timestamp_scalar_value(value: i64, unit: TimeUnit) -> ScalarValue {
@@ -70,25 +70,31 @@ impl SimplePredicate {
             Self::IsNull { .. } => Some(self.clone()),
             Self::Constant(value) => Some(Self::Constant(Some(value.unwrap_or(false)))),
             Self::OrEqChain { literals } => {
-                let mut converted = Vec::with_capacity(literals.len());
-                for literal in literals {
-                    let scalar = ScalarValue::try_from_array(literal.get().0, 0).ok()?;
-                    let (value, unit) = timestamp_scalar_parts(&scalar)?;
-                    let Some(value) = value else {
-                        continue;
-                    };
-                    let cast = div_mod_units(value, unit.into(), target_unit.into())?;
-                    if cast.remainder == 0 {
-                        converted.push(timestamp_scalar(cast.quotient, target_unit)?);
-                    }
-                }
+                let scalars = literals
+                    .iter()
+                    .map(|literal| ScalarValue::try_from_array(literal.get().0, 0).ok())
+                    .collect::<Option<Vec<_>>>()?;
+                let converted = cast_timestamp_literals(scalars.into_iter(), target_unit)?;
                 if converted.is_empty() {
                     return Some(Self::Constant(Some(false)));
                 }
+                let converted = converted
+                    .into_iter()
+                    .map(|literal| literal.to_scalar().ok())
+                    .collect::<Option<Vec<_>>>()?;
                 Some(Self::OrEqChain {
                     literals: converted,
                 })
             }
+            Self::InList(in_list) => {
+                let converted =
+                    cast_timestamp_literals(in_list.literals().iter().cloned(), target_unit)?;
+                if converted.is_empty() {
+                    return Some(Self::Constant(Some(false)));
+                }
+                let target = DataType::Timestamp(target_unit, None);
+                Some(Self::InList(InList::try_new(converted, Some(&target))?))
+            }
             Self::Comparison { literal, op, .. } => {
                 let scalar = ScalarValue::try_from_array(literal.get().0, 0).ok()?;
                 let (value, unit) = timestamp_scalar_parts(&scalar)?;
@@ -129,6 +135,29 @@ impl SimplePredicate {
     }
 }
 
+/// Converts the literals of a membership predicate to `target_unit`, dropping the ones no value
+/// stored in that unit can equal.
+///
+/// A literal that is not a tz-naive timestamp returns `None`: it doesn't compare against a
+/// tz-naive timestamp column at all.
+fn cast_timestamp_literals(
+    literals: impl Iterator<Item = ScalarValue>,
+    target_unit: TimeUnit,
+) -> Option<Vec<ScalarValue>> {
+    let mut converted = Vec::new();
+    for literal in literals {
+        let (value, unit) = timestamp_scalar_parts(&literal)?;
+        let Some(value) = value else {
+            continue;
+        };
+        let cast = div_mod_units(value, unit.into(), target_unit.into())?;
+        if cast.remainder == 0 {
+            converted.push(timestamp_scalar_value(cast.quotient, target_unit));
+        }
+    }
+    Some(converted)
+}
+
 /// Extracts the value and unit from a tz-naive timestamp scalar.
 fn timestamp_scalar_parts(scalar: &ScalarValue) -> Option<(Option<i64>, TimeUnit)> {
     let (value, unit, timezone) = match scalar {
@@ -372,6 +401,20 @@ mod tests {
         assert!(matches!(cast_to_ms(&expr), Some(TimestampUnitCast::Pruned)));
     }
 
+    #[test]
+    fn cast_timestamp_unit_in_list_drops_unrepresentable_literals() {
+        // Only 7_000_000us is a whole millisecond; 7_000_500us cannot equal any ms row.
+        let expr = col("ts").in_list(vec![lit(ts_us(7_000_500)), lit(ts_us(7_000_000))], false);
+        assert_eq!(
+            vec![false, true],
+            eval_ms_mask(cast_to_ms(&expr), &[6_999, 7_000])
+        );
+
+        // A list where no literal is representable matches nothing.
+        let expr = col("ts").in_list(vec![lit(ts_us(7_000_500)), lit(ts_us(6_000_500))], false);
+        assert!(matches!(cast_to_ms(&expr), Some(TimestampUnitCast::Pruned)));
+    }
+
     #[test]
     fn cast_timestamp_unit_null_literal_prunes() {
         // A NULL literal never compares true.
```

**File**: `src/mito-codec/src/primary_key_filter.rs` (modified, +61/-8)
```diff
@@ -12,6 +12,7 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
+use std::collections::HashSet;
 use std::sync::Arc;
 
 use api::v1::SemanticType;
@@ -131,7 +132,9 @@ enum CompiledFastPath {
     LtEq(Vec<u8>),
     Gt(Vec<u8>),
     GtEq(Vec<u8>),
-    InList(Vec<Vec<u8>>),
+    /// Encoded literals of `col IN (...)` or an equality disjunction, keyed for one lookup per
+    /// distinct primary key.
+    InList(HashSet<Vec<u8>>),
 }
 
 impl CompiledFastPath {
@@ -170,16 +173,15 @@ impl CompiledFastPath {
         } else if filter.is_gt_eq() {
             let value = filter.literal_value()?;
             Some(Self::GtEq(encoded(&value)?))
-        } else if filter.is_or_eq_chain() {
-            let values = filter.literal_list_values()?;
-            let mut list = Vec::with_capacity(values.len());
+        } else if let Some(values) = filter.literal_list_values() {
+            let mut list = HashSet::with_capacity(values.len());
             for value in values {
                 let bytes = encoded(&value)?;
                 // `NULL` never matches in equality comparisons (`NULL = x` is NULL).
                 if bytes.first() == Some(&0) {
                     continue;
                 }
-                list.push(bytes);
+                list.insert(bytes);
             }
             Some(Self::InList(list))
         } else {
@@ -216,9 +218,7 @@ impl CompiledFastPath {
             CompiledFastPath::GtEq(encoded_literal) => {
                 encoded_literal.first() != Some(&0) && encoded_value >= &encoded_literal[..]
             }
-            CompiledFastPath::InList(encoded_literals) => {
-                encoded_literals.iter().any(|lit| encoded_value == &lit[..])
-            }
+            CompiledFastPath::InList(encoded_literals) => encoded_literals.contains(encoded_value),
         }
     }
 }
@@ -605,6 +605,59 @@ mod tests {
         }
     }
 
+    #[test]
+    fn test_dense_primary_key_filter_in_list_fast_path() {
+        let metadata = setup_metadata();
+        let pk = encode_dense_pk(&metadata, create_test_row());
+        let codec = DensePrimaryKeyCodec::new(&metadata);
+        let pod = || Expr::Column(Column::from_name("pod"));
+
+        let matching = pod().in_list(
+            vec![
+                "greptime-frontend-6989d9899-22221".lit(),
+                "greptime-frontend-6989d9899-22222".lit(),
+            ],
+            false,
+        );
+        let filter = SimpleFilterEvaluator::try_new(&matching).unwrap();
+        let fast_path =
+            CompiledFastPath::try_new(&filter, &ConcreteDataType::string_datatype()).unwrap();
+        let CompiledFastPath::InList(encoded) = &fast_path else {
+            panic!("an IN list must compile to the encoded-key fast path");
+        };
+        assert_eq!(2, encoded.len());
+
+        let mut filter =
+            DensePrimaryKeyFilter::new(metadata.clone(), Arc::new(vec![filter]), codec.clone());
+        assert!(filter.matches(&pk).unwrap());
+
+        let non_matching = pod().in_list(
+            vec![
+                "greptime-frontend-6989d9899-22221".lit(),
+                "greptime-frontend-6989d9899-22223".lit(),
+            ],
+            false,
+        );
+        let filters = Arc::new(vec![SimpleFilterEvaluator::try_new(&non_matching).unwrap()]);
+        let mut filter = DensePrimaryKeyFilter::new(metadata, filters, codec);
+        assert!(!filter.matches(&pk).unwrap());
+
+        // A disjunction that mixes the list with a comparison exposes no literal list, so the
+        // codec has to evaluate the disjunction value by value.
+        let mixed = pod()
+            .in_list(
+                vec![
+                    "greptime-frontend-6989d9899-22221".lit(),
+                    "greptime-frontend-6989d9899-22222".lit(),
+                ],
+                false,
+            )
+            .or(pod().eq("greptime-frontend-6989d9899-22223".lit()));
+        let filter = SimpleFilterEvaluator::try_new(&mixed).unwrap();
+        assert!(filter.literal_list_values().is_none());
+        assert!(CompiledFastPath::try_new(&filter, &ConcreteDataType::string_datatype()).is_none());
+    }
+
     #[test]
     fn test_dense_primary_key_filter_float_eq_fallback() {
         let mut builder = RegionMetadataBuilder::new(RegionId::new(1, 1));
```

**File**: `src/query/src/dummy_catalog.rs` (modified, +1/-1)
```diff
@@ -800,7 +800,7 @@ mod tests {
                 TableProviderFilterPushDown::Exact,
                 TableProviderFilterPushDown::Inexact,
                 TableProviderFilterPushDown::Inexact,
-                TableProviderFilterPushDown::Inexact,
+                TableProviderFilterPushDown::Exact,
                 TableProviderFilterPushDown::Inexact,
             ]
         );
```

**File**: `tests/cases/standalone/common/filter/in_list_tag.result` (added, +83/-0)
```diff
@@ -0,0 +1,83 @@
+-- A five-value tag `IN` stays one scan filter (no `FilterExec` above the stage 1 scan),
+-- never matches a `NULL` tag, and sees those `NULL`s on both sides of the flush.
+CREATE TABLE in_list_tag (
+  host STRING,
+  ts TIMESTAMP(9) TIME INDEX,
+  v INTEGER,
+  PRIMARY KEY (host)
+);
+
+Affected Rows: 0
+
+INSERT INTO in_list_tag (host, ts, v) VALUES
+    ('host1', 0, 1),
+    ('host2', 1000000000, 2),
+    ('host9', 2000000000, 3),
+    (NULL, 3000000000, 4);
+
+Affected Rows: 4
+
+ADMIN flush_table('in_list_tag');
+
++----------------------------------+
+| ADMIN flush_table('in_list_tag') |
++----------------------------------+
+| 0                                |
++----------------------------------+
+
+INSERT INTO in_list_tag (host, ts, v) VALUES
+    ('host3', 0, 5),
+    ('host10', 1000000000, 6),
+    (NULL, 2000000000, 7);
+
+Affected Rows: 3
+
+SELECT host, v FROM in_list_tag
+WHERE host IN ('host1', 'host2', 'host3', 'host4', 'host5')
+ORDER BY v;
+
++-------+---+
+| host  | v |
++-------+---+
+| host1 | 1 |
+| host2 | 2 |
+| host3 | 5 |
++-------+---+
+
+SELECT host, v FROM in_list_tag
+WHERE host IS NULL
+ORDER BY v;
+
++------+---+
+| host | v |
++------+---+
+|      | 4 |
+|      | 7 |
++------+---+
+
+-- SQLNESS REPLACE (metrics.*) REDACTED
+-- SQLNESS REPLACE (RoundRobinBatch.*) REDACTED
+-- SQLNESS REPLACE (-+) -
+-- SQLNESS REPLACE (\s\s+) _
+-- SQLNESS REPLACE (peers.*) REDACTED
+-- SQLNESS REPLACE region=\d+\(\d+,\s+\d+\) region=REDACTED
+-- SQLNESS REPLACE \\?"(dyn_filters|time_range|file_summary|max_part_range)\\?":.* "$1":REDACTED
+EXPLAIN ANALYZE SELECT host, v FROM in_list_tag
+WHERE host IN ('host1', 'host2', 'host3', 'host4', 'host5');
+
++-+-+-+
+| stage | node | plan_|
++-+-+-+
+| 0_| 0_|_CooperativeExec REDACTED
+|_|_|_MergeScanExec: REDACTED
+|_|_|_|
+| 1_| 0_|_CooperativeExec REDACTED
+|_|_|_SeqScan: region=REDACTED, "partition_count":{"count":1, "mem_ranges":1, "files":1, "file_ranges":1}, "projection": ["host", "v"], "filters": ["host IN ([Dictionary(UInt32, Utf8(\"host1\")), Dictionary(UInt32, Utf8(\"host2\")), Dictionary(UInt32, Utf8(\"host3\")), Dictionary(UInt32, Utf8(\"host4\")), Dictionary(UInt32, Utf8(\"host5\"))])"], "time_range":REDACTED
+|_|_|_|
+|_|_| Total rows: 3_|
++-+-+-+
+
+DROP TABLE in_list_tag;
+
+Affected Rows: 0
+
```

**File**: `tests/cases/standalone/common/filter/in_list_tag.sql` (added, +42/-0)
```diff
@@ -0,0 +1,42 @@
+-- A five-value tag `IN` stays one scan filter (no `FilterExec` above the stage 1 scan),
+-- never matches a `NULL` tag, and sees those `NULL`s on both sides of the flush.
+
+CREATE TABLE in_list_tag (
+  host STRING,
+  ts TIMESTAMP(9) TIME INDEX,
+  v INTEGER,
+  PRIMARY KEY (host)
+);
+
+INSERT INTO in_list_tag (host, ts, v) VALUES
+    ('host1', 0, 1),
+    ('host2', 1000000000, 2),
+    ('host9', 2000000000, 3),
+    (NULL, 3000000000, 4);
+
+ADMIN flush_table('in_list_tag');
+
+INSERT INTO in_list_tag (host, ts, v) VALUES
+    ('host3', 0, 5),
+    ('host10', 1000000000, 6),
+    (NULL, 2000000000, 7);
+
+SELECT host, v FROM in_list_tag
+WHERE host IN ('host1', 'host2', 'host3', 'host4', 'host5')
+ORDER BY v;
+
+SELECT host, v FROM in_list_tag
+WHERE host IS NULL
+ORDER BY v;
+
+-- SQLNESS REPLACE (metrics.*) REDACTED
+-- SQLNESS REPLACE (RoundRobinBatch.*) REDACTED
+-- SQLNESS REPLACE (-+) -
+-- SQLNESS REPLACE (\s\s+) _
+-- SQLNESS REPLACE (peers.*) REDACTED
+-- SQLNESS REPLACE region=\d+\(\d+,\s+\d+\) region=REDACTED
+-- SQLNESS REPLACE \\?"(dyn_filters|time_range|file_summary|max_part_range)\\?":.* "$1":REDACTED
+EXPLAIN ANALYZE SELECT host, v FROM in_list_tag
+WHERE host IN ('host1', 'host2', 'host3', 'host4', 'host5');
+
+DROP TABLE in_list_tag;
```

#### Recent Merged Pull Requests:
- **PR #11364** (2026-12-17): ci: refresh the v1.3 compatibility window for v1.3.2 (@WenyXu)
- **PR #11361** (2026-12-17): fix(mito2): allow series index compaction during ordinary edits (@v0y4g3r)
- **PR #11360** (2026-12-17): perf(mito2): replay each object of the object store WAL with one read (@fengjiachun)
- **PR #11358** (2026-12-17): perf(mito): reuse parquet footer reads for deferred offset indexes [Backport release/v1.4] (@killme2008)
- **PR #11356** (2026-12-17): fix(meta-srv): consider small regions with pending file removals for GC [Backport release/v1.4] (@killme2008)
- **PR #11355** (2026-12-17): fix(meta-srv): consider small regions with pending file removals for GC [Backport release/v1.3] (@killme2008)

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

## X. meta-srv): stop acknowledging skipped GCs as fully listed

**RULE**:
When implementing operations in `src/meta-srv/src/gc/handler.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GreptimeTeam/greptimedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a4309cef`: meta-srv): stop acknowledging skipped GCs as fully listed. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/meta-srv/src/gc/handler.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                .filter(|r| {
                    combined_report.processed_regions.contains(r)
                        && !combined_report.need_retry_regions.contains(r)
                })

#[cfg(test)]
mod tests {
    use std::time::Duration;

    use super::*;
    use crate::gc::mock::{TestEnv, new_empty_report_with};

    async fn process_regions(env: &TestEnv, regions: &[RegionId]) -> GcReport {
        env.scheduler
            .process_datanode_gc(
                Peer::new(1, ""),
                regions
                    .iter()
                    .map(|&region| (region.table_id(), dropped_candidate(region)))
                    .collect(),
                HashSet::new(),
                HashMap::new(),
                ProcedureContext::default(),
            )
            .await
            .unwrap()
    }

    #[tokio::test]
    async fn test_gc_skipped_full_listing_does_not_reset_timer() {
        let mut env = TestEnv::new();
        env.scheduler.config.full_file_listing_interval = Duration::ZERO;
        let region = RegionId::new(1, 1);
        let old = Instant::now();
        env.scheduler.region_gc_tracker.lock().await.insert(
            region,
            R
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                .filter(|r| !combined_report.need_retry_regions.contains(r))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a4309cef` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
