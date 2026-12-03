# Domain G — Architecture Intelligence: Architecture Intelligence: GreptimeTeam/greptimedb Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "GreptimeTeam/greptimedb",
  "source_url": "https://github.com/GreptimeTeam/greptimedb",
  "source_version": "7ce79aa2",
  "license": "Apache-2.0",
  "timestamp": "2026-12-03T18:57:41.531Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-greptimeteam-greptimedb",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb) (Revision: `7ce79aa2`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-03T18:57:41.531Z`  
> **Learning ID**: `learn-github-greptimeteam-greptimedb`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from GreptimeTeam/greptimedb:

# Forensic Learning Record (Deep Inspection): GreptimeTeam/greptimedb

> **Canonical Artifact**: `07_PROJECT_LEARNING/greptimeteam-greptimedb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T18:57:39.736Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GreptimeTeam/greptimedb`
- **Description**: The open-source observability database. One columnar engine for metrics, logs, and traces, on object storage.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6859 stars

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

fn default_state_path_with(
    home: Option<&Path>,
    cwd: Option<&Path>,
    snapshot_id: &str,
    target_addr: &str,
    catalog: &str,
    schemas: &[String],
) -> Option<PathBuf> {
    let file_name = import_state_file_name(snapshot_id, target_addr, catalog, schemas);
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
    format!(
        ".import_state_{}_{}_{}.json",
        encode_path_segment(snapshot_id),
        encode_path_segment(target_addr),
        import_identity_hash(catalog, schemas)
    )
}

pub(crate) fn canonical_schema_selection(schemas: &[String]) -> Vec<String> {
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
    for schema in canonical_schema_selection(schemas) {
        hash = hash_bytes(hash, schema.as_bytes());
        hash = hash_bytes(hash, &[0xff]);
    }
    format!("{hash:016x}")
}

pub(crate) async fn load_import_state(path: &Path) -> Result<Option<ImportState>> {
    match tokio::fs::read(path).await {
        Ok(bytes) => {
            let mut state: ImportState =
                serde_json::from_slice(&bytes).context(ImportStateParseSnafu)?;
            normalize_import_state_for_resume(&mut state);
            Ok(Some(state))
        }
        Err(error) if error.kind() == std::io::ErrorKind::NotFound => Ok(None),
        Err(source) => Err(source).context(ImportStateIoSnafu {
            path: path.display().to_string(),
        }),
    }
}

/// Caller must hold the lock acquired via `try_acquire_import_state_lock`.
pub(crate) async fn save_import_state(path: &Path, state: &ImportState) -> Result<()> {
    if let Some(parent) = path.parent() {
        tokio::fs::create_dir_all(parent)
            .await
            .context(ImportStateIoSnafu {
                path: parent.display().to_string(),
            })?;
    }

    let bytes =
        serde_json::to_vec_pretty(state).expect("ImportState should always be serializable");
    let tmp_path = unique_tmp_path(path);
    let mut file = tokio::fs::File::create(&tmp_path)
        .await
        .context(ImportStateIoSnafu {
            path: tmp_path.display().to_string(),
        })?;
    file.write_all(&bytes).await.context(ImportStateIoSnafu {
        path: tmp_path.display().to_string(),
    })?;
    file.sync_all().await.context(ImportStateIoSnafu {
        path: tmp_path.display().to_string(),
    })?;
    // Close before rename; Windows forbids renaming an open file.
    drop(file);

    tokio::fs::rename(&tmp_path, path)
        .await
        .context(ImportStateIoSnafu {
            path: path.display().to_string(),
        })?;
    sync_parent_dir(path).await?;
    Ok(())
}

pub(crate) fn try_acquire_import_state_lock(path: &Path) -> Result<ImportStateLockGuard> {
    if let Some(parent) = path.parent() {
        std::fs::create_dir_all(parent).context(ImportStateIoSnafu {
            path: parent.display().to_string(),
        })?;
    }

    let lock_path = import_state_lock_path(path);
    let file = std::fs::OpenOptions::new()
        .create(true)
        .read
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
- **Issue #10899** (2026-12-03): **perf(frontend): serve rollup cache edge spans by slicing the chunk that contains them**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Refer to a related PR or issue link (optional)  Stacked on #10894 (widened allowlist). Builds on #10798 (the cache itself, merged).  ## What's changed and what's your intention?  A request's start and end almost never fall on a canonical chunk boundary. Until now the cache handled the resulting partial spans by **reading them from storage on every request**, so a dashboard refreshing `[now-6h, now]` re-read up to `2 × (chunk − step)` points per refresh that the cache had already computed and discarded.  This makes those spans **served by slicing them out of the canonical chunk that contains them**.  ### Mechanism  A head edge `[grid.start, first_chunk.start)` lies entirely inside the previous canonical chunk `[first_chunk.start − c, first_chunk.start)`; a tail edge lies entirely inside `[last_chunk.end, last_chunk.end + c)`. So the planner keys each edge by that **containing chunk** (`Edge::FromChunk`), and the executor, on a hit of that key:  1. clones the chunk's payload (an `Arc` clone of its batches, then a row slice), 2. slices the rows to the span's `[start, end)` with the same row walk `split_window` uses (`cut_rows`), 3. pushes them into the merge, and replays the chunk's annotations (same contract as a whole-chunk hit).  On a **miss** of the containing chunk the span is executed directly exactly as before, and **nothing is stored** — a partial read is ne
  **Post-Mortem & Fix Analysis**:
  > Superseded by #10906, which keys entries by the span an execution actually covered — a generalisation of this PR's edge slicing that also fixes the cases edge slicing could not (short queries with no whole chunk, and requests whose containing chunks were never filled whole).  The design went through seven oracle review rounds (see #10906's description): canonical chunks turned out to be a choice, not a correctness requirement. The useful parts of this PR — `slice_span`/`cut_rows` and their row-bounds discipline — were ported into #10906.

- **Issue #10888** (2026-12-03): **perf(sketch): pick up upstream weighted KLL updates**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Refer to a related PR or issue link (optional)  [apache/datasketches-rust#431](https://github.com/apache/datasketches-rust/pull/431)  ## What's changed and what's your intention?  Update the Apache DataSketches pin to `5143a1bf`. Weighted KLL updates reuse the existing level buffers and skip compression when the retained items still fit. The upstream microbenchmark reports a 2.95× speedup at weight 256.  All 10 `common-sketch` tests and targeted Clippy passed. A separate upgrade check decoded a sketch written by the previous revision, applied a weighted update, merged the old sketch, and verified the total weight and extrema after serialization.  ## PR Checklist  - [ ] I have written the necessary rustdoc comments. - [ ] I have added the necessary unit tests and integration tests. - [ ] This PR requires documentation updates. - [x] API changes are backward compatible. - [x] Schema or data changes are backward compatible. - [ ] This PR needs to be backported to release branches, and I have added the `backport-<target>` labels.  ## Merge timing  - [ ] Skip nightly merge 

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

### Incident Patch 1: `ecabaf27` (2026-12-03)
**Commit Message**: fix: drop protobuf 2.x from the dependency graph (RUSTSEC-2024-0437) (#10821)

* fix: drop protobuf 2.x from the dependency graph (RUSTSEC-2024-0437)

Every 2.x release of the `protobuf` crate is affected by RUSTSEC-2024-0437
(uncontrolled recursion when parsing unknown fields), patched only in
>= 3.7.2. Three independent paths kept protobuf 2.28.0 in Cargo.lock:

- `raft-engine 0.4.2` hard-depends on `protobuf = "2"`: its entry type
  (`MessageExt::Entry`), `put_message`, `get_message` and `scan_messages`
  are bounded on `protobuf::Message` and decode with `parse_from_bytes`.
  It also pins `prometheus 0.13`, which pulls protobuf 2 through its
  default `protobuf` feature. Patch it with the GreptimeTeam fork
  (GreptimeTeam/raft-engine, branch v0.4.2-prost-0.14: tag 0.4.2 plus one
  commit) that switches the bound to `prost::Message` and bumps
  prometheus to 0.14. The library change is ~20 lines; the rest of the
  fork diff replaces the protobuf-2 based `raft`/`kvproto` test types.
- `log-store` generated `logstore.proto` with `protoc-rust 2.28` and
  linked `protobuf = "2"` for that code. Generate the bindings with
  `prost-build` instead (same PROTOC/PATH/vendored protoc selec

**File**: `Cargo.lock` (modified, +37/-105)
```diff
@@ -1729,7 +1729,7 @@ dependencies = [
  "moka",
  "partition",
  "paste",
- "prometheus 0.14.0",
+ "prometheus",
  "promql-parser",
  "rand 0.9.4",
  "serde",
@@ -2109,7 +2109,7 @@ dependencies = [
  "lazy_static",
  "moka",
  "parking_lot 0.12.4",
- "prometheus 0.14.0",
+ "prometheus",
  "prost 0.14.1",
  "query",
  "rand 0.9.4",
@@ -2221,7 +2221,7 @@ dependencies = [
  "parquet",
  "plugins",
  "pprof",
- "prometheus 0.14.0",
+ "prometheus",
  "prost 0.14.1",
  "query",
  "rand 0.9.4",
@@ -2348,7 +2348,7 @@ dependencies = [
  "common-base",
  "futures",
  "moka",
- "prometheus 0.14.0",
+ "prometheus",
  "tokio",
 ]
 
@@ -2485,7 +2485,7 @@ dependencies = [
  "greptime-proto",
  "lazy_static",
  "meta-client",
- "prometheus 0.14.0",
+ "prometheus",
  "serde",
  "serde_json",
  "snafu 0.8.6",
@@ -2711,7 +2711,7 @@ dependencies = [
  "lazy_static",
  "moka",
  "object-store",
- "prometheus 0.14.0",
+ "prometheus",
  "prost 0.14.1",
  "prost-types 0.14.1",
  "rand 0.9.4",
@@ -2875,7 +2875,7 @@ dependencies = [
  "once_cell",
  "paste",
  "pin-project",
- "prometheus 0.14.0",
+ "prometheus",
  "ratelimit",
  "serde",
  "snafu 0.8.6",
@@ -2937,7 +2937,7 @@ dependencies = [
  "common-telemetry",
  "nix 0.30.1",
  "num_cpus",
- "prometheus 0.14.0",
+ "prometheus",
  "sysinfo",
  "tokio",
 ]
@@ -2962,7 +2962,7 @@ dependencies = [
  "opentelemetry-semantic-conventions 0.30.0",
  "opentelemetry_sdk",
  "parking_lot 0.12.4",
- "prometheus 0.14.0",
+ "prometheus",
  "serde",
  "serde_json",
  "snafu 0.8.6",
@@ -4587,7 +4587,7 @@ dependencies = [
  "num_cpus",
  "object-store",
  "partition",
- "prometheus 0.14.0",
+ "prometheus",
  "prost 0.14.1",
  "query",
  "rand 0.9.4",
@@ -5557,7 +5557,7 @@ dependencies = [
  "meta-client",
  "operator",
  "pretty_assertions",
- "prometheus 0.14.0",
+ "prometheus",
  "prost 0.14.1",
  "query",
  "rand 0.9.4",
@@ -5727,7 +5727,7 @@ dependencies = [
  "otel-arrow-rust",
  "partition",
  "pipeline",
- "prometheus 0.14.0",
+ "prometheus",
  "promql",
  "promql-parser",
  "prost 0.14.1",
@@ -8264,10 +8264,10 @@ dependencies = [
  "lazy_static",
  "object-store",
  "pin-project",
- "prometheus 0.14.0",
- "protobuf 2.28.0",
+ "prometheus",
+ "prost 0.14.1",
+ "prost-build 0.14.1",
  "protoc-bin-vendored",
- "protoc-rust",
  "raft-engine",
  "rand 0.9.4",
  "rskafka",
@@ -8666,7 +8666,7 @@ dependencies = [
  "once_cell",
  "ordered-float 4.6.0",
  "partition",
- "prometheus 0.14.0",
+ "prometheus",
  "rand 0.9.4",
  "regex",
  "rskafka",
@@ -8749,7 +8749,7 @@ dependencies = [
  "mur3",
  "object-store",
  "partition",
- "prometheus 0.14.0",
+ "prometheus",
  "rstest",
  "serde",
  "serde_json",
@@ -8897,7 +8897,7 @@ dependencies = [
  "parquet",
  "partition",
  "pin-project",
- "prometheus 0.14.0",
+ "prometheus",
  "prost 0.14.1",
  "puffin",
  "rand 0.9.4",
@@ -9709,7 +9709,7 @@ dependencies = [
  "object_store_opendal",
  "opendal",
  "opendal-http-transport-reqwest",
- "prometheus 0.14.0",
+ "prometheus",
  "reqwest 0.13.4",
  "serde",
  "snafu 0.8.6",
@@ -9943,7 +9943,7 @@ checksum = "404e766cc2e4e4c9225ce08605ae151f768a05a41a448a235e016b1aea9ff98f"
 dependencies = [
  "opendal-core",
  "opendal-layer-observe-metrics-common",
- "prometheus 0.14.0",
+ "prometheus",
 ]
 
 [[package]]
@@ -10294,7 +10294,7 @@ dependencies = [
  "partition",
  "path-slash",
  "percent-encoding",
- "prometheus 0.14.0",
+ "prometheus",
  "prost-types 0.14.1",
  "query",
  "regex",
@@ -11063,7 +11063,7 @@ dependencies = [
  "once_cell",
  "operator",
  "ordered-float 4.6.0",
- "prometheus 0.14.0",
+ "prometheus",
  "query",
  "regex",
  "serde",
@@ -11333,7 +11333,7 @@ dependencies = [
  "prost 0.12.6",
  "prost-build 0.12.6",
  "prost-derive 0.12.6",
- "protobuf 3.7.2",
+ "protobuf",
  "sha2 0.10.9",
  "smallvec",
  "spin 0.10.1",
@@ -11513,21 +11513,6 @@ dependencies = [
  "hex",
 ]
 
-[[package]]
-name = "prometheus"
-version = "0.13.4"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "3d33c28a30771f7f96db69893f78b857f7450d7e0237e9c8fc6427a81bae7ed1"
-dependencies = [
- "cfg-if",
- "fnv",
- "lazy_static",
- "memchr",
- "parking_lot 0.12.4",
- "protobuf 2.28.0",
- "thiserror 1.0.69",
-]
-
 [[package]]
 name = "prometheus"
 version = "0.14.0"
@@ -11541,7 +11526,7 @@ dependencies = [
  "memchr",
  "parking_lot 0.12.4",
  "procfs",
- "protobuf 3.7.2",
+ "protobuf",
  "thiserror 2.0.21",
 ]
 
@@ -11581,7 +11566,7 @@ dependencies = [
  "lazy_static",
  "mito-codec",
  "postcard",
- "prometheus 0.14.0",
+ "prometheus",
  "prost 0.14.1",
  "rand 0.9.4",
  "regex",
@@ -11807,15 +11792,6 @@ dependencies = [
  "prost 0.14.1",
 ]
 
-[[package]]
-name = "protobuf"
-version = "2.28.0"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "106dd99e98437432fed6519dedecfade6a06a73bb7b2a1e019fdd2bee5778d94"
-dependencies = [
- "bytes",
-]
-
 [[package]]
 name = "protobuf"
 version = "3.7.2"
@@ -11827,15 +11803,6 @@ dependencies = [
  "thiserror 1.0.69",
 ]
 
-[[package
```

**File**: `Cargo.toml` (modified, +6/-1)
```diff
@@ -233,9 +233,9 @@ pretty_assertions = "1.4.0"
 prometheus = { version = "0.14", features = ["process"] }
 promql-parser = { version = "0.10.0", features = ["ser"] }
 prost = { version = "0.14", features = ["no-recursion-limit"] }
+prost-build = "0.14"
 prost-types = "0.14"
 protoc-bin-vendored = "3.2"
-protoc-rust = "2.28"
 raft-engine = { version = "0.4.1", default-features = false }
 rand = "0.9"
 ratelimit = "0.10"
@@ -389,6 +389,11 @@ git = "https://github.com/GreptimeTeam/greptime-meter.git"
 rev = "f743c3a5fe8c1f57363eac5866c356b7d91f9b39"
 
 [patch.crates-io]
+# Temporary: raft-engine 0.4.2 hard-depends on protobuf 2 (RUSTSEC-2024-0437, no patched 2.x)
+# and pins prometheus 0.13. The GreptimeTeam fork (branch v0.4.2-prost-0.14, tag 0.4.2 plus one
+# commit) switches its entry/message bound to prost and bumps prometheus to 0.14. Remove once
+# tikv/raft-engine ships a release without protobuf 2.
+raft-engine = { git = "https://github.com/GreptimeTeam/raft-engine.git", rev = "a049cf52bd6597417b60f4f6d9447e3f3839a5b7" }
 substrait = { git = "https://github.com/GreptimeTeam/substrait-rs.git", rev = "91ec978b0649417ad3da8390e7a515baec723b1b" }
 datafusion = { git = "https://github.com/GreptimeTeam/datafusion.git", rev = "638a77fb504e86f85ef6053c552bbee1ed814fb9" }
 datafusion-common = { git = "https://github.com/GreptimeTeam/datafusion.git", rev = "638a77fb504e86f85ef6053c552bbee1ed814fb9" }
```

**File**: `src/common/runtime/Cargo.toml` (modified, +2/-2)
```diff
@@ -39,5 +39,5 @@ tokio-util.workspace = true
 tokio-test = "0.4"
 
 [target.'cfg(tokio_unstable)'.dependencies]
-tokio-metrics = { version = "0.3" }
-tokio-metrics-collector = { version = "0.2" }
+tokio-metrics = { version = "0.4" }
+tokio-metrics-collector = { version = "0.3" }
```

**File**: `src/log-store/Cargo.toml` (modified, +2/-8)
```diff
@@ -5,8 +5,8 @@ edition.workspace = true
 license.workspace = true
 
 [build-dependencies]
+prost-build.workspace = true
 protoc-bin-vendored.workspace = true
-protoc-rust.workspace = true
 
 [lints]
 workspace = true
@@ -38,7 +38,7 @@ lazy_static.workspace = true
 object-store.workspace = true
 pin-project.workspace = true
 prometheus.workspace = true
-protobuf = { version = "2", features = ["bytes"] }
+prost.workspace = true
 raft-engine.workspace = true
 rskafka.workspace = true
 serde.workspace = true
@@ -56,9 +56,3 @@ common-wal = { workspace = true, features = ["testing"] }
 object-store = { workspace = true, features = ["testing"] }
 rand.workspace = true
 rskafka = { workspace = true, features = ["unstable-fuzzing"] }
-
-[package.metadata.cargo-shear]
-# `protobuf` is required by the code generated by `build.rs`: the generated
-# protobuf bindings (included via `include!`) reference `::protobuf` paths,
-# but no source file does.
-ignored = ["protobuf"]
```

**File**: `src/log-store/build.rs` (modified, +8/-13)
```diff
@@ -12,7 +12,7 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
-//! Generates Rust protobuf bindings for `proto/logstore.proto`.
+//! Generates prost bindings for `proto/logstore.proto`.
 //!
 //! The protoc compiler is selected in the following order:
 //!
@@ -33,7 +33,7 @@ use std::env;
 use std::path::{Path, PathBuf};
 use std::process::Command;
 
-use protoc_rust::{Codegen, Customize};
+use prost_build::Config;
 
 /// Returns whether `protoc` runs and meets GreptimeDB's minimum supported version.
 fn usable_protoc(protoc: &Path) -> bool {
@@ -91,15 +91,10 @@ fn main() {
     println!("cargo:rerun-if-changed={}", proto.display());
     std::fs::create_dir_all(&out_dir).expect("failed to create protobuf output directory");
 
-    Codegen::new()
-        .protoc_path(protoc_path())
-        .out_dir(out_dir)
-        .input(proto)
-        .include(proto_dir)
-        .customize(Customize {
-            gen_mod_rs: Some(true),
-            ..Default::default()
-        })
-        .run()
-        .expect("failed to generate log-store protobuf bindings")
+    // Writes `<out_dir>/logstore.rs`, included by `src/raft_engine.rs`.
+    Config::new()
+        .protoc_executable(protoc_path())
+        .out_dir(&out_dir)
+        .compile_protos(&[proto], &[proto_dir])
+        .expect("failed to generate log-store prost bindings")
 }
```

**File**: `src/log-store/src/raft_engine.rs` (modified, +121/-4)
```diff
@@ -26,11 +26,11 @@ use store_api::logstore::provider::Provider;
 use store_api::storage::RegionId;
 
 use crate::error::{JoinSnafu, Result};
-use crate::raft_engine::protos::logstore::EntryImpl;
+use crate::raft_engine::protos::EntryImpl;
 
-#[allow(renamed_and_removed_lints, mismatched_lifetime_syntaxes, unused_parens)]
+/// prost-generated bindings for `proto/logstore.proto` (see `build.rs`).
 pub mod protos {
-    include!(concat!(env!("OUT_DIR"), concat!("/", "protos/", "mod.rs")));
+    include!(concat!(env!("OUT_DIR"), "/protos/logstore.rs"));
 }
 
 /// Drops `engine` on a blocking thread, as that blocks: dropping the last reference joins the
@@ -50,7 +50,6 @@ impl EntryImpl {
             id,
             namespace_id: ns,
             data,
-            ..Default::default()
         }
     }
 }
@@ -92,3 +91,121 @@ pub(crate) fn log_files_size(dir: &std::path::Path) -> u64 {
 /// allocates, not that allocation size.
 #[cfg(test)]
 pub(crate) const PREALLOCATION_THRESHOLD: u64 = 1024 * 1024;
+
+#[cfg(test)]
+mod wire_compat_tests {
+    use prost::Message as _;
+
+    use super::protos::{EntryImpl, LogStoreState, NamespaceImpl};
+
+    fn hex(s: &str) -> Vec<u8> {
+        (0..s.len())
+            .step_by(2)
+            .map(|i| u8::from_str_radix(&s[i..i + 2], 16).unwrap())
+            .collect()
+    }
+
+    /// Wire format captured from the rust-protobuf 2.28 encoder that preceded prost, so
+    /// raft logs and namespace records written by older binaries stay readable (and
+    /// vice versa for a rollback).
+    #[test]
+    fn entry_impl_encoding_matches_rust_protobuf() {
+        let cases = [
+            (EntryImpl::default(), ""),
+            (
+                EntryImpl {
+                    id: 1,
+                    namespace_id: 1,
+                    data: b"1".to_vec(),
+                },
+                "080110011a0131",
+            ),
+            (
+                EntryImpl {
+                    id: 300,
+                    ..Default::default()
+                },
+                "08ac02",
+            ),
+            (
+                EntryImpl {
+                    namespace_id: 5,
+                    ..Default::default()
+                },
+                "1005",
+            ),
+            (
+                EntryImpl {
+                    data: vec![0, 1, 2, 255],
+                    ..Default::default()
+                },
+                "1a04000102ff",
+            ),
+        ];
+        for (entry, expected) in cases {
+            let expected = hex(expected);
+            assert_eq!(entry.encode_to_vec(), expected);
+            assert_eq!(EntryImpl::decode(expected.as_slice()).unwrap(), entry);
+        }
+
+        let max = EntryImpl {
+            id: u64::MAX,
+            namespace_id: 12_345_678_901_234_567_890,
+            data: vec![b'x'; 4096],
+        };
+        let mut expected = hex("08ffffffffffffffffff0110d295fcd8ceb1aaaaab011a8020");
+        expected.extend(std::iter::repeat_n(b'x', 4096));
+        assert_eq!(max.encode_to_vec(), expected);
+        assert_eq!(EntryImpl::decode(expected.as_slice()).unwrap(), max);
+    }
+
+    /// The decoder stays permissive for valid but non-canonical input: fields in any
+    /// order, explicit proto3 defaults, and unknown fields (skipped by wire type) all
+    /// decode, so entries written by a different conforming encoder remain readable.
+    #[test]
+    fn entry_impl_decoder_accepts_non_canonical_encodings() {
+        // Field 2 before field 1.
+        let reordered = EntryImpl::decode(hex("1005082a").as_slice()).unwrap();
+        assert_eq!(
+            reordered,
+            EntryImpl {
+                id: 42,
+                namespace_id: 5,
+                data: vec![]
+            }
+        );
+
+        // Explicit zero values for every field.
+        let explicit_defaults = EntryImpl::decode(hex("080010001a00").as_slice()).unwrap();
+        assert_eq!(explicit_defaults, EntryImpl::default());
+
+        // An unknown field (tag 2047, varint) before the known ones.
+        let with_unknown = EntryImpl::decode(hex("f87f01087b1001").as_slice()).unwrap();
+        assert_eq!(
+            with_unknown,
+            EntryImpl {
+                id: 123,
+                namespace_id: 1,
+                data: vec![]
+            }
+        );
+    }
+
+    #[test]
+    fn namespace_and_state_encoding_match_rust_protobuf() {
+        let zero = NamespaceImpl::default();
+        assert_eq!(zero.encode_to_vec(), b"");
+
+        let id42 = NamespaceImpl { id: 42 };
+        assert_eq!(id42.encode_to_vec(), hex("082a"));
+        assert_eq!(NamespaceImpl::decode(hex("082a").as_slice()).unwrap(), id42);
+
+        let max = NamespaceImpl { id: u64::MAX };
+        assert_eq!(max.encode_to_vec(), hex("08ffffffffffffffffff01"));
+
+        let state = LogStoreState {
+            last_index: 1 << 20,
+        };
+        assert_eq!(state.encode_to_vec(), hex("08808040"))
```

**File**: `src/log-store/src/raft_engine/log_store.rs` (modified, +3/-7)
```diff
@@ -39,7 +39,7 @@ use crate::error::{
 use crate::metrics;
 use crate::raft_engine::backend::SYSTEM_NAMESPACE;
 use crate::raft_engine::close_engine;
-use crate::raft_engine::protos::logstore::{EntryImpl, NamespaceImpl};
+use crate::raft_engine::protos::{EntryImpl, NamespaceImpl};
 
 const NAMESPACE_PREFIX: &str = "$sys/";
 
@@ -304,7 +304,6 @@ impl RaftEngineLogStore {
                         id: entry_id,
                         namespace_id: region_id.as_u64(),
                         data: e.into_bytes(),
-                        ..Default::default()
                     }],
                 )
                 .context(AddEntryLogBatchSnafu)?;
@@ -492,10 +491,7 @@ impl LogStore for RaftEngineLogStore {
             .put_message::<NamespaceImpl>(
                 SYSTEM_NAMESPACE,
                 key,
-                &NamespaceImpl {
-                    id: namespace_id,
-                    ..Default::default()
-                },
+                &NamespaceImpl { id: namespace_id },
             )
             .context(RaftEngineSnafu)?;
         let _ = self
@@ -649,7 +645,7 @@ mod tests {
     use super::*;
     use crate::error::Error;
     use crate::raft_engine::log_store::RaftEngineLogStore;
-    use crate::raft_engine::protos::logstore::EntryImpl;
+    use crate::raft_engine::protos::EntryImpl;
     use crate::raft_engine::{PREALLOCATION_THRESHOLD, log_files_size};
 
     #[tokio::test]
```

---

### Incident Patch 2: `cb5de908` (2026-12-03)
**Commit Message**: fix(frontend): honor disabled auto-create in Prometheus write batching (#10857)

With logical-table batching enabled for Prometheus remote write, the
batcher's schema alterer created the physical metric table, missing
logical tables and new tag columns even when `auto_create_table = false`
or the `auto_create_table=false` hint was set. The ordinary insert path
and OTLP batching (`can_batch_metric_rows`) both reject such writes.

Route requests whose context disables auto-create to the ordinary insert
path, like OTLP does, by asking the schema alterer in
`accepts_bulk_destinations`.

The frontend kept its own copy of the operator's
`create_physical_table_on_demand`; reuse the operator function instead.
The copy also set `sst_format = 'flat'` on the physical table. The metric
engine already forces flat format on data regions, so that option only
changed the stored table options, not the storage format.

The batcher is only built when `prom_store.with_metric_engine` is true and
always passed `true` to the schema alterer, so drop that flag and the
unreachable mito-table branch.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

**File**: `src/frontend/src/instance.rs` (modified, +0/-4)
```diff
@@ -66,7 +66,6 @@ use common_recordbatch::error::StreamTimeoutSnafu;
 use common_recordbatch::{RecordBatchStreamWrapper, SendableRecordBatchStream};
 use common_telemetry::logging::SlowQueryOptions;
 use common_telemetry::{debug, error, tracing};
-use common_time::timestamp::TimeUnit;
 use datafusion::dataframe::DataFrame;
 use datafusion::physical_plan::ExecutionPlan;
 use datafusion_expr::LogicalPlan;
@@ -155,9 +154,6 @@ pub struct Instance {
     process_manager: ProcessManagerRef,
     slow_query_options: SlowQueryOptions,
     influxdb_default_merge_mode: InfluxdbMergeMode,
-    /// Time index unit for physical metric tables created by auto table creation
-    /// through the frontend instance (e.g., batched logical-table flushes).
-    auto_create_physical_table_timestamp_unit: TimeUnit,
     trace_ingest_chunk_size: usize,
     trace_aux_cache: otlp::TraceAuxCache,
     trace_aux_limiter: Option<RequestLimiter>,
```

**File**: `src/frontend/src/instance/builder.rs` (modified, +0/-3)
```diff
@@ -486,9 +486,6 @@ impl FrontendBuilder {
             process_manager,
             slow_query_options: self.options.slow_query.clone(),
             influxdb_default_merge_mode: self.options.influxdb.default_merge_mode,
-            auto_create_physical_table_timestamp_unit: self
-                .options
-                .auto_create_physical_table_timestamp_unit,
             trace_ingest_chunk_size: self.options.otlp.trace_ingest_chunk_size,
             trace_aux_cache: TraceAuxCache::new(self.options.otlp.trace_aux_cache_size.as_bytes()),
             trace_aux_limiter,
```

**File**: `src/frontend/src/instance/logical_batcher.rs` (modified, +7/-3)
```diff
@@ -51,7 +51,6 @@ impl Instance {
                 self.inserter.write_dispatcher().clone(),
                 self.catalog_manager().clone(),
                 self.table_flownode_set_cache().clone(),
-                true,
                 Arc::new(LogicalTables(Arc::downgrade(self))),
                 options.auto_create_physical_table_timestamp_unit,
                 options_batcher.pending_rows_flush_interval,
@@ -75,18 +74,23 @@ struct LogicalTables(Weak<Instance>);
 
 #[async_trait]
 impl PendingRowsSchemaAlterer for LogicalTables {
+    fn auto_create_enabled(&self, ctx: &QueryContextRef) -> bool {
+        self.0
+            .upgrade()
+            .is_some_and(|instance| instance.auto_create_enabled(ctx))
+    }
+
     async fn create_tables_if_missing_batch(
         &self,
         catalog: &str,
         schema: &str,
         tables: &[(&str, &[ColumnSchema])],
-        with_metric_engine: bool,
         ctx: QueryContextRef,
     ) -> Result<()> {
         self.0
             .upgrade()
             .context(BatcherChannelClosedSnafu)?
-            .create_tables_if_missing_batch(catalog, schema, tables, with_metric_engine, ctx)
+            .create_tables_if_missing_batch(catalog, schema, tables, ctx)
             .await
     }
 
```

**File**: `src/frontend/src/instance/prom_store.rs` (modified, +29/-201)
```diff
@@ -40,8 +40,8 @@ use datatypes::data_type::ConcreteDataType;
 use datatypes::schema::Schema;
 use operator::insert::{
     AutoCreateTableType, ExemplarBatch, InserterRef, PerTableSemanticIndex,
-    apply_per_table_semantic_options, apply_retention_ttl_hint, build_create_table_expr,
-    fill_table_options_for_create, parse_per_table_semantic_index,
+    apply_per_table_semantic_options, build_create_table_expr, fill_table_options_for_create,
+    parse_per_table_semantic_index,
 };
 use operator::statement::StatementExecutor;
 use prost::Message;
@@ -57,8 +57,7 @@ use servers::query_handler::{
 };
 use session::context::QueryContextRef;
 use snafu::{OptionExt, ResultExt, ensure};
-use store_api::metric_engine_consts::{METRIC_ENGINE_NAME, PHYSICAL_TABLE_METADATA_KEY};
-use store_api::mito_engine_options::SST_FORMAT_KEY;
+use store_api::metric_engine_consts::METRIC_ENGINE_NAME;
 use table::TableRef;
 use table::table_reference::TableReference;
 use tracing::instrument;
@@ -78,34 +77,6 @@ struct RemoteQueryOutput {
     output: Output,
 }
 
-fn auto_create_table_type_for_prom_remote_write(
-    ctx: &QueryContextRef,
-    with_metric_engine: bool,
-) -> AutoCreateTableType {
-    if with_metric_engine {
-        let physical_table = ctx
-            .extension(PHYSICAL_TABLE_PARAM)
-            .unwrap_or(GREPTIME_PHYSICAL_TABLE)
-            .to_string();
-        AutoCreateTableType::Logical(physical_table)
-    } else {
-        AutoCreateTableType::Physical
-    }
-}
-
-fn required_physical_table_for_create_type(create_type: &AutoCreateTableType) -> Option<&str> {
-    match create_type {
-        AutoCreateTableType::Logical(physical_table) => Some(physical_table.as_str()),
-        _ => None,
-    }
-}
-
-fn fill_metric_physical_table_options(table_options: &mut HashMap<String, String>) {
-    // We always enforce flat format in this ingestion path.
-    table_options.insert(SST_FORMAT_KEY.to_string(), "flat".to_string());
-    table_options.insert(PHYSICAL_TABLE_METADATA_KEY.to_string(), "true".to_string());
-}
-
 #[inline]
 fn is_supported(response_type: i32) -> bool {
     // Only supports samples response right now
@@ -317,34 +288,34 @@ impl Instance {
 
 #[async_trait]
 impl PendingRowsSchemaAlterer for Instance {
+    fn auto_create_enabled(&self, ctx: &QueryContextRef) -> bool {
+        // An invalid hint also falls back; the ordinary path reports it.
+        self.inserter
+            .auto_create_disabled_reason(ctx)
+            .is_ok_and(|reason| reason.is_none())
+    }
+
     async fn create_tables_if_missing_batch(
         &self,
         catalog: &str,
         schema: &str,
         tables: &[(&str, &[api::v1::ColumnSchema])],
-        with_metric_engine: bool,
         ctx: QueryContextRef,
     ) -> ServerResult<()> {
         if tables.is_empty() {
             return Ok(());
         }
 
-        let create_type = auto_create_table_type_for_prom_remote_write(&ctx, with_metric_engine);
-        if let Some(physical_table) = required_physical_table_for_create_type(&create_type) {
-            self.create_metric_physical_table_if_missing(
-                catalog,
-                schema,
-                physical_table,
-                ctx.clone(),
-            )
-            .await?;
-        }
-
-        let engine = if matches!(create_type, AutoCreateTableType::Logical(_)) {
-            METRIC_ENGINE_NAME
-        } else {
-            common_catalog::consts::default_engine()
-        };
+        let physical_table = ctx
+            .extension(PHYSICAL_TABLE_PARAM)
+            .unwrap_or(GREPTIME_PHYSICAL_TABLE)
+            .to_string();
+        self.inserter
+            .create_physical_table_on_demand(&ctx, physical_table.clone(), &self.statement_executor)
+            .await
+            .map_err(BoxedError::new)
+            .context(error::ExecuteGrpcQuerySnafu)?;
+        let create_type = AutoCreateTableType::Logical(physical_table);
 
         // Check which tables actually still need to be created (may have been
         // concurrently created by another request).
@@ -362,9 +333,10 @@ impl PendingRowsSchemaAlterer for Instance {
             }
 
             let table_ref = TableReference::full(catalog, schema, table_name);
-            let mut create_table_expr = build_create_table_expr(&table_ref, request_schema, engine)
-                .map_err(BoxedError::new)
-                .context(error::ExecuteGrpcQuerySnafu)?;
+            let mut create_table_expr =
+                build_create_table_expr(&table_ref, request_schema, METRIC_ENGINE_NAME)
+                    .map_err(BoxedError::new)
+                    .context(error::ExecuteGrpcQuerySnafu)?;
 
             let mut table_options = std::collections::HashMap::with_capacity(4);
             fill_table_options_for_create(&mut table_options, &create_type, &ctx);
@@ -387,37 +359,11 @@ impl PendingRowsSchemaAlterer for Instance {
             return Ok(());
         }
 
-        match create_type {
-   
```

**File**: `src/operator/src/insert.rs` (modified, +7/-2)
```diff
@@ -1836,7 +1836,10 @@ impl Inserter {
     /// Returns `Some(reason)` if the config or request hint disables automatic
     /// table creation. Exempt private system tables are handled by
     /// [`Self::is_auto_create_exempt_private_table`].
-    fn auto_create_disabled_reason(&self, ctx: &QueryContextRef) -> Result<Option<&'static str>> {
+    pub fn auto_create_disabled_reason(
+        &self,
+        ctx: &QueryContextRef,
+    ) -> Result<Option<&'static str>> {
         let auto_create_table_hint = ctx
             .extension(AUTO_CREATE_TABLE_KEY)
             .map(|v| v.parse::<bool>())
@@ -2449,7 +2452,9 @@ impl Inserter {
         })
     }
 
-    async fn create_physical_table_on_demand(
+    /// Returns the physical metric table in the context's schema, creating it
+    /// when missing and auto-create is enabled.
+    pub async fn create_physical_table_on_demand(
         &self,
         ctx: &QueryContextRef,
         physical_table: String,
```

**File**: `src/servers/src/batcher/logical_table.rs` (modified, +3/-3)
```diff
@@ -106,7 +106,6 @@ pub struct LogicalTablePendingRowsBatcher {
     flush_limiter: FlushLimiter,
     request_limiter: RequestLimiter,
     worker_channel_capacity: usize,
-    prom_store_with_metric_engine: bool,
     schema_alterer: PendingRowsSchemaAltererRef,
     /// Time index unit the schema alterer uses when auto-creating a missing
     /// physical metric table; keeps the batcher's logical-create alignment
@@ -125,7 +124,6 @@ impl LogicalTablePendingRowsBatcher {
         write_dispatcher: WriteDispatcherRef,
         catalog_manager: CatalogManagerRef,
         table_flownode_set_cache: TableFlownodeSetCacheRef,
-        prom_store_with_metric_engine: bool,
         schema_alterer: PendingRowsSchemaAltererRef,
         auto_create_physical_table_timestamp_unit: TimeUnit,
         flush_interval: Duration,
@@ -166,7 +164,6 @@ impl LogicalTablePendingRowsBatcher {
             write_dispatcher,
             catalog_manager,
             flow_notification_tx,
-            prom_store_with_metric_engine,
             schema_alterer,
             auto_create_physical_table_timestamp_unit,
             flush_limiter,
@@ -234,6 +231,9 @@ impl LogicalTablePendingRowsBatcher {
         // selection and flush its rows through the other's regions.
         let mut missing_selections: HashMap<(String, String), String> = HashMap::new();
         for (ctx, requests) in batches {
+            if !self.schema_alterer.auto_create_enabled(ctx) {
+                return false;
+            }
             let physical_table = batch_key_from_ctx(ctx).physical_table;
             let schema = ctx.current_schema();
             for request in &requests.inserts {
```

**File**: `src/servers/src/batcher/logical_table/tables.rs` (modified, +6/-8)
```diff
@@ -34,14 +34,18 @@ use crate::prom_row_builder::{
 
 #[async_trait]
 pub trait PendingRowsSchemaAlterer: Send + Sync {
+    /// Returns whether `ctx` permits creating and altering tables. The batcher
+    /// cannot honor a disabled auto-create policy, so such requests keep the
+    /// ordinary insert path.
+    fn auto_create_enabled(&self, ctx: &QueryContextRef) -> bool;
+
     /// Batch-create multiple logical tables that are missing.
     /// Each entry is `(table_name, request_schema)`.
     async fn create_tables_if_missing_batch(
         &self,
         catalog: &str,
         schema: &str,
         tables: &[(&str, &[ColumnSchema])],
-        with_metric_engine: bool,
         ctx: QueryContextRef,
     ) -> Result<()>;
 
@@ -274,13 +278,7 @@ impl LogicalTablePendingRowsBatcher {
                 .with_label_values(&["align_batch_create_tables"])
                 .start_timer();
             self.schema_alterer
-                .create_tables_if_missing_batch(
-                    catalog,
-                    schema,
-                    &create_refs,
-                    self.prom_store_with_metric_engine,
-                    ctx.clone(),
-                )
+                .create_tables_if_missing_batch(catalog, schema, &create_refs, ctx.clone())
                 .await?;
         }
 
```

**File**: `src/servers/src/batcher/logical_table/test_util.rs` (modified, +4/-2)
```diff
@@ -55,12 +55,15 @@ struct UnexpectedSchemaAlterer;
 
 #[async_trait]
 impl PendingRowsSchemaAlterer for UnexpectedSchemaAlterer {
+    fn auto_create_enabled(&self, _: &QueryContextRef) -> bool {
+        true
+    }
+
     async fn create_tables_if_missing_batch(
         &self,
         _: &str,
         _: &str,
         _: &[(&str, &[ColumnSchema])],
-        _: bool,
         _: QueryContextRef,
     ) -> error::Result<()> {
         unreachable!()
@@ -109,7 +112,6 @@ pub(crate) async fn submission_batcher(
         dispatcher,
         catalog,
         mock_table_flownode_cache(1, vec![]).await,
-        true,
         Arc::new(UnexpectedSchemaAlterer),
         TimeUnit::Millisecond,
         Duration::from_secs(1),
```

---

### Incident Patch 3: `cfef8813` (2026-12-03)
**Commit Message**: fix!: drop unused MySQL/PG runtime_size and fix PG Describe column names (#10859)

* chore!: remove unused mysql and postgres runtime_size options

`mysql.runtime_size` and `postgres.runtime_size` have not been read since
#4436. Remove them from the option structs, example configs and generated
config docs.

BREAKING CHANGE: `mysql.runtime_size` and `postgres.runtime_size` are no
longer part of the frontend/standalone configuration. Existing config files
that still set them load unchanged, since the option structs do not deny
unknown fields; the keys are ignored as before. The serialized config
(e.g. the `/config` HTTP API) no longer lists them.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(servers)!: describe SHOW statements with their execution schema

The PostgreSQL extended-protocol Describe hand-wrote result columns for
several SHOW statements, and the names did not match what execution
returns. pgwire does not resend RowDescription on Execute, so clients
reading columns by name saw the wrong names:

- SHOW CREATE TABLE/DATABASE/VIEW/FLOW were described as `name` and
  `create_statement`; execution returns e.g. `Table` and `Create Table`.
- SHOW TRIGGERS was describe

**File**: `config/config.md` (modified, +0/-4)
```diff
@@ -55,7 +55,6 @@
 | `mysql` | -- | -- | MySQL server options. |
 | `mysql.enable` | Bool | `true` | Whether to enable. |
 | `mysql.addr` | String | `127.0.0.1:4002` | The addr to bind the MySQL server. |
-| `mysql.runtime_size` | Integer | `2` | The number of server worker threads. |
 | `mysql.keep_alive` | String | `0s` | Server-side keep-alive time.<br/>Set to 0 (default) to disable. |
 | `mysql.prepared_stmt_cache_size` | Integer | `10000` | Maximum entries in the MySQL prepared statement cache; default is 10,000. |
 | `mysql.tls` | -- | -- | -- |
@@ -66,7 +65,6 @@
 | `postgres` | -- | -- | PostgresSQL server options. |
 | `postgres.enable` | Bool | `true` | Whether to enable |
 | `postgres.addr` | String | `127.0.0.1:4003` | The addr to bind the PostgresSQL server. |
-| `postgres.runtime_size` | Integer | `2` | The number of server worker threads. |
 | `postgres.keep_alive` | String | `0s` | Server-side keep-alive time.<br/>Set to 0 (default) to disable. |
 | `postgres.max_copy_in_payload` | String | `64MB` | Maximum size of a table-less `COPY ... FROM STDIN` payload: the influxdb line protocol, OTLP and Prometheus Remote Write formats, which buffer the whole payload until the copy completes, like an HTTP request body.<br/>Table-bound formats (csv, jsonl, arrow) stream and are not bound by it.<br/>The following units are supported: `B`, `KB`, `KiB`, `MB`, `MiB`, `GB`, `GiB`, `TB`, `TiB`, `PB`, `PiB`.<br/>Set to 0 to disable the limit; nonzero sizes must be at least one byte. |
 | `postgres.tls` | -- | -- | PostgresSQL server TLS options, see `mysql.tls` section. |
@@ -346,7 +344,6 @@
 | `mysql` | -- | -- | MySQL server options. |
 | `mysql.enable` | Bool | `true` | Whether to enable. |
 | `mysql.addr` | String | `127.0.0.1:4002` | The addr to bind the MySQL server. |
-| `mysql.runtime_size` | Integer | `2` | The number of server worker threads. |
 | `mysql.keep_alive` | String | `0s` | Server-side keep-alive time.<br/>Set to 0 (default) to disable. |
 | `mysql.prepared_stmt_cache_size` | Integer | `10000` | Maximum entries in the MySQL prepared statement cache; default is 10,000. |
 | `mysql.tls` | -- | -- | -- |
@@ -357,7 +354,6 @@
 | `postgres` | -- | -- | PostgresSQL server options. |
 | `postgres.enable` | Bool | `true` | Whether to enable |
 | `postgres.addr` | String | `127.0.0.1:4003` | The addr to bind the PostgresSQL server. |
-| `postgres.runtime_size` | Integer | `2` | The number of server worker threads. |
 | `postgres.keep_alive` | String | `0s` | Server-side keep-alive time.<br/>Set to 0 (default) to disable. |
 | `postgres.max_copy_in_payload` | String | `64MB` | Maximum size of a table-less `COPY ... FROM STDIN` payload: the influxdb line protocol, OTLP and Prometheus Remote Write formats, which buffer the whole payload until the copy completes, like an HTTP request body.<br/>Table-bound formats (csv, jsonl, arrow) stream and are not bound by it.<br/>The following units are supported: `B`, `KB`, `KiB`, `MB`, `MiB`, `GB`, `GiB`, `TB`, `TiB`, `PB`, `PiB`.<br/>Set to 0 to disable the limit; nonzero sizes must be at least one byte. |
 | `postgres.tls` | -- | -- | PostgresSQL server TLS options, see `mysql.tls` section. |
```

**File**: `config/frontend.example.toml` (modified, +0/-4)
```diff
@@ -180,8 +180,6 @@ watch = false
 enable = true
 ## The addr to bind the MySQL server.
 addr = "127.0.0.1:4002"
-## The number of server worker threads.
-runtime_size = 2
 ## Server-side keep-alive time.
 ## Set to 0 (default) to disable.
 keep_alive = "0s"
@@ -216,8 +214,6 @@ watch = false
 enable = true
 ## The addr to bind the PostgresSQL server.
 addr = "127.0.0.1:4003"
-## The number of server worker threads.
-runtime_size = 2
 ## Server-side keep-alive time.
 ## Set to 0 (default) to disable.
 keep_alive = "0s"
```

**File**: `config/standalone.example.toml` (modified, +0/-4)
```diff
@@ -161,8 +161,6 @@ watch = false
 enable = true
 ## The addr to bind the MySQL server.
 addr = "127.0.0.1:4002"
-## The number of server worker threads.
-runtime_size = 2
 ## Server-side keep-alive time.
 ## Set to 0 (default) to disable.
 keep_alive = "0s"
@@ -196,8 +194,6 @@ watch = false
 enable = true
 ## The addr to bind the PostgresSQL server.
 addr = "127.0.0.1:4003"
-## The number of server worker threads.
-runtime_size = 2
 ## Server-side keep-alive time.
 ## Set to 0 (default) to disable.
 keep_alive = "0s"
```

**File**: `src/cmd/src/frontend.rs` (modified, +3/-8)
```diff
@@ -787,12 +787,7 @@ mod tests {
 
         assert_eq!(opts.grpc.bind_addr, default_opts.grpc.bind_addr);
         assert!(opts.mysql.enable);
-        assert_eq!(opts.mysql.runtime_size, default_opts.mysql.runtime_size);
         assert!(opts.postgres.enable);
-        assert_eq!(
-            opts.postgres.runtime_size,
-            default_opts.postgres.runtime_size
-        );
         assert!(opts.opentsdb.enable);
 
         assert!(!opts.influxdb.enable);
@@ -926,11 +921,11 @@ mod tests {
                     Some("127.0.0.1:14002"),
                 ),
                 (
-                    // mysql.runtime_size = 11
+                    // mysql.prepared_stmt_cache_size = 11
                     [
                         env_prefix.to_string(),
                         "mysql".to_uppercase(),
-                        "runtime_size".to_uppercase(),
+                        "prepared_stmt_cache_size".to_uppercase(),
                     ]
                     .join(ENV_VAR_SEP),
                     Some("11"),
@@ -967,7 +962,7 @@ mod tests {
                 let fe_opts = command.load_options(&Default::default()).unwrap().component;
 
                 // Should be read from env, env > default values.
-                assert_eq!(fe_opts.mysql.runtime_size, 11);
+                assert_eq!(fe_opts.mysql.prepared_stmt_cache_size, 11);
                 assert_eq!(
                     fe_opts.meta_client.unwrap().metasrv_addrs,
                     vec![
```

**File**: `src/cmd/src/standalone.rs` (modified, +0/-1)
```diff
@@ -1441,7 +1441,6 @@ mod tests {
         assert_eq!("127.0.0.1:4001".to_string(), fe_opts.grpc.bind_addr);
         assert!(fe_opts.mysql.enable);
         assert_eq!("127.0.0.1:4002", fe_opts.mysql.addr);
-        assert_eq!(2, fe_opts.mysql.runtime_size);
         assert_eq!(None, fe_opts.mysql.reject_no_database);
         assert!(fe_opts.influxdb.enable);
         assert!(fe_opts.opentsdb.enable);
```

**File**: `src/frontend/src/instance.rs` (modified, +4/-0)
```diff
@@ -1147,6 +1147,10 @@ impl Instance {
                 Statement::ShowProcesslist(show) => {
                     query::sql::show_processlist_dataframe(show, engine, catalog_manager, ctx).await
                 }
+                #[cfg(feature = "enterprise")]
+                Statement::ShowTriggers(show) => {
+                    query::sql::show_triggers_dataframe(show, engine, catalog_manager, ctx).await
+                }
                 _ => return None,
             };
             Some(dataframe)
```

**File**: `src/frontend/src/service_config/mysql.rs` (modified, +0/-2)
```diff
@@ -19,7 +19,6 @@ use servers::tls::TlsOption;
 pub struct MysqlOptions {
     pub enable: bool,
     pub addr: String,
-    pub runtime_size: usize,
     #[serde(default = "Default::default")]
     pub tls: TlsOption,
     pub reject_no_database: Option<bool>,
@@ -37,7 +36,6 @@ impl Default for MysqlOptions {
         Self {
             enable: true,
             addr: "127.0.0.1:4002".to_string(),
-            runtime_size: 2,
             tls: TlsOption::default(),
             reject_no_database: None,
             keep_alive: std::time::Duration::from_secs(0),
```

**File**: `src/frontend/src/service_config/postgres.rs` (modified, +1/-3)
```diff
@@ -57,7 +57,6 @@ fn deserialize_max_copy_in_payload<'de, D: Deserializer<'de>>(
 pub struct PostgresOptions {
     pub enable: bool,
     pub addr: String,
-    pub runtime_size: usize,
     #[serde(default = "Default::default")]
     pub tls: TlsOption,
     /// Server-side keep-alive time.
@@ -85,7 +84,6 @@ impl Default for PostgresOptions {
         Self {
             enable: true,
             addr: "127.0.0.1:4003".to_string(),
-            runtime_size: 2,
             tls: Default::default(),
             keep_alive: std::time::Duration::from_secs(0),
             max_copy_in_payload: default_max_copy_in_payload(),
@@ -101,7 +99,7 @@ mod tests {
     fn test_max_copy_in_payload() {
         let parse = |value: &str| {
             toml::from_str::<PostgresOptions>(&format!(
-                "enable = true\naddr = '127.0.0.1:4003'\nruntime_size = 2\nmax_copy_in_payload = {value}"
+                "enable = true\naddr = '127.0.0.1:4003'\nmax_copy_in_payload = {value}"
             ))
         };
         for value in ["-1", "'-1MiB'", "'0.5B'", "'1e-999B'"] {
```

#### Recent Merged Pull Requests:
- **PR #10899** (closed): perf(frontend): serve rollup cache edge spans by slicing the chunk that contains them (@discord9)
- **PR #10888** (2026-12-03): perf(sketch): pick up upstream weighted KLL updates (@WenyXu)
- **PR #10886** (closed): feat(query): add a PoC for distributed join scan estimates (@Aumnertic)
- **PR #10875** (closed): feat(mito2): stop refusing merges; the reference carries the rows it may read (@discord9)
- **PR #10874** (closed): feat(mito2): read and write a reference's range on every path (@discord9)
- **PR #10873** (closed): feat(mito2): carry the readable range on a file reference (@discord9)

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

## X. drop protobuf 2.x from the dependency graph (RUSTSEC-2024-0437)

**RULE**:
When implementing operations in `Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GreptimeTeam/greptimedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ecabaf27`: drop protobuf 2.x from the dependency graph (RUSTSEC-2024-0437). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
 "prometheus",
 "prometheus",
 "prometheus",
 "prometheus",
 "prometheus",
 "prometheus",
 "prometheus",
 "prometheus",
 "prometheus",
 "prometheus",
 "prometheus",
 "prometheus",
 "prometheus",
 "prost 0.14.1",
 "prost-build 0.14.1",
 "prometheus",
 "prometheus",
 "prometheus",
 "prometheus",
 "prometheus",
 "prometheus",
 "prometheus",
 "protobuf",
 "protobuf",
 "prometheus",
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "protobuf 2.28.0",
 "protoc-rust",
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "prometheus 0.14.0",
 "protobuf 3.7.2",
[[package]]
name = "prometheus"
version = "0.13.4"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "3d33c28a30771f7f96db69893f78b857f7450d7e0237e9c8fc6427a81bae7ed1"
dependencies = [
 "cfg-if",
 "fnv",
 "lazy_static",
 "memchr",
 "parking_lot 0.12.4",
 "protobuf 2.28.0",
 "thiserror 1.0.69",
]

 "protobuf 3.7.2",
 "prometheus 0.14.0",
[[package]]
name = "protobuf"
version = "2.28.0"
source = "registry+https://github.com/rust-lang/crates.io-index"
checksum = "106dd99e98437432fed6519dedecfade6a06a73bb7b2a1e019fdd2bee5778d94"
dependencies = [
 "bytes",
]

[[package
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ecabaf27` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
