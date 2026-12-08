# Domain G — Architecture Intelligence: Architecture Intelligence: greptimeteam-greptimedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "greptimeteam-greptimedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T01:29:27.531Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-greptimeteam-greptimedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [greptimeteam-greptimedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T01:29:27.531Z`  
> **Learning ID**: `LEARN-EVO-greptimeteam-greptimedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from greptimeteam-greptimedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/greptimeteam-greptimedb-learnings.md`  
> **Source**: github ([https://github.com/GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb))  
> **Source Version**: `e0c4f53c`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T01:29:20.510Z  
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
> **Harvest Timestamp**: 2026-12-08T01:29:20.341Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GreptimeTeam/greptimedb`
- **Description**: The open-source observability database. One columnar engine for metrics, logs, and traces, on object storage.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6875 stars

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
- **Issue #10972** (2026-12-07): **perf: collect heartbeat SST statistics in one pass on the blocking pool**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Refer to a related PR or issue link (optional)  ## What's changed and what's your intention?  Datanode heartbeats used to scan each region’s SST file map five times on a heartbeat worker. Mito now computes the time range across all visible SSTs and accumulates row counts, file counts, data bytes and index bytes for owned SSTs in one pass. It still scans the separate series-index map once for owned index bytes.  The datanode runs one region-stat collection per periodic heartbeat on the heartbeat runtime’s blocking pool. The sender awaits the result, so each request carries fresh statistics and other heartbeat tasks can run during collection. Mailbox messages handled by the same sender still wait for collection to finish.  In a standalone microbenchmark compiled with stable rustc 1.98.1 and `-O`, 8 million synthetic SST entries across 128 regions (25% externally owned) produced identical per-region results in four paired runs. Median aggregation time fell from 335 ms to 136 ms. With one of the two heartbeat workers deliberately occupied, a scheduling probe waited about 120 ms during the inline scan and under 0.07 ms with offloading. End-to-end heartbeat latency on a live datanode has not been measured.  Formatting and diff checks passed. The datanode and mito2 library suites passed with a 32 MiB test-thread stack (3,232 passed, one skipped).  ## PR Checklist  Pleas
  **Post-Mortem & Fix Analysis**:
  > <!-- pr-open-limit --> > [!WARNING] > @WenyXu has **7** open non-draft pull requests in this repository, over the limit of **5**.  Review is the scarcest resource here. Please land or close some of these before pushing this one forward.  - [PR 10263: docs\(rfc\)\: introduce explicit index build plans](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10263) - [PR 10265: docs\(rfc\)\: propose a sketch reader framework](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10265) - [PR 10296: feat\(mito2\)\: expose Region\-bound sketch readers](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10296) - [PR 10882: feat\(store\-api\)\: expose region index snapshots](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10882) - [PR 10955: fix\(meta\)\: prevent skip\-WAL alters from deadlocking with repartition](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10955) - [PR 10970: fix\(metric\-engine\)\: reject rows whose value count differs from the schema](https

- **Issue #10961** (2026-12-07): **perf(promql): batch ready float range windows and output**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## What's changed and what's your intention?  Gather ready windows for a single float field before calling its range kernel, then append the output column in one pass. Skip the division for counter zero extrapolation when the zero point cannot shorten the starting gap. The implementation preserves floating-point operation order for the values that use zero extrapolation.  ## Validation  The combined candidate passed the PromQL unit suite and returned exact GreptimeDB result digests for all 12 retained-data queries. The instrumented replay measured lower range operator self time on the representative rate queries. The paired benchmark evaluated a bundle of optimizations.  Workspace formatting and draft-branch integration checks passed. Full workspace lint and test runs are pending.  ## PR Checklist  - [x] I have written the necessary rustdoc comments. - [x] I have added the necessary unit tests and integration tests. - [ ] This PR requires documentation updates. - [x] API changes are backward compatible. - [x] Schema or data changes are backward compatible. - [ ] This PR needs to be backported to release branches, and I have added the `backport-<target>` labels.  ## Merge timing  - [ ] Skip nightly merge 
  **Post-Mortem & Fix Analysis**:
  > <!-- pr-open-limit --> > [!WARNING] > @evenyag has **6** open non-draft pull requests in this repository, over the limit of **5**.  Review is the scarcest resource here. Please land or close some of these before pushing this one forward.  - [PR 10953: perf\(mito2\)\: read dense Narthex blocks with row sequences](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10953) - [PR 10954: perf\(mito2\)\: filter sparse series keys before decoding labels](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10954) - [PR 10957: perf\(promql\)\: count evaluated samples from validity metadata](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10957) - [PR 10958: perf\(promql\)\: fold dense aggregate input in grid runs](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10958) - [PR 10960: perf\(promql\)\: gather dense instant output by grid run](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10960)  [View your open pull requests](https://github.com/GreptimeTeam/gre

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

### Incident Patch 1: `0c1bc8db` (2026-12-07)
**Commit Message**: fix(mito2): defer GC deletion when the manifest snapshot changes (#10950)

Full-listing GC snapshots the region manifest before listing objects. An ordinary /v1/sst/ingest admission can commit an SST while the listing runs, so the newly admitted file is still absent from the snapshot and may be selected as an orphan.

Before deleting a non-empty candidate set, recheck the manifest version, whether the manifest manager stopped, and whether the region is still a leader. Defer the batch and retry the region next pass when any of them changed. This restores the generic pre-delete guard removed with shared SST compaction, without the shared-compaction-specific protection lookup.

Add a GC test that blocks the object listing, admits an SST into the manifest while blocked, and asserts the pass defers deletion and keeps the object.

Signed-off-by: Lei, HUANG <[REDACTED_EMAIL]>

**File**: `src/mito2/src/gc.rs` (modified, +39/-10)
```diff
@@ -344,6 +344,7 @@ impl LocalGcWorker {
             let RegionGcOutcome {
                 removed_files,
                 extension_cleanup_failed,
+                snapshot_changed,
             } = outcome;
             let index_files = removed_files
                 .iter()
@@ -357,8 +358,9 @@ impl LocalGcWorker {
                 })
                 .collect();
             // Don't acknowledge the region as processed until extension cleanup
-            // succeeds; retry it next pass instead.
-            if extension_cleanup_failed {
+            // succeeds and the snapshot recheck allows deletion; retry it next
+            // pass instead.
+            if extension_cleanup_failed || snapshot_changed {
                 need_retry_regions.insert(*region_id);
             } else {
                 deleted_files.insert(*region_id, data_files);
@@ -396,6 +398,9 @@ pub(crate) struct RegionGcOutcome {
     /// `true` if a registered extension's `on_region_gc` returned `Err`; the
     /// caller retries the region next pass.
     pub extension_cleanup_failed: bool,
+    /// `true` if the manifest snapshot or leadership changed before deletion;
+    /// the caller retries the region next pass.
+    pub snapshot_changed: bool,
 }
 
 impl LocalGcWorker {
@@ -472,6 +477,7 @@ impl LocalGcWorker {
                 return Ok(RegionGcOutcome {
                     removed_files: vec![],
                     extension_cleanup_failed: false,
+                    snapshot_changed: false,
                 });
             }
             // SSTs written for pending tails but not committed yet, and SSTs of a newer
@@ -490,6 +496,7 @@ impl LocalGcWorker {
                 return Ok(RegionGcOutcome {
                     removed_files: vec![],
                     extension_cleanup_failed: false,
+                    snapshot_changed: false,
                 });
             }
             Some(manifest)
@@ -547,7 +554,7 @@ impl LocalGcWorker {
             .map(|file_ref| (file_ref.file_id, file_ref.index_version))
             .collect::<HashSet<_>>();
 
-        let deletable_files = self
+        let mut deletable_files = self
             .list_to_be_deleted_files(
                 region_id,
                 is_region_dropped,
@@ -584,13 +591,34 @@ impl LocalGcWorker {
         let _delete_timer = GC_DURATION_SECONDS
             .with_label_values(&["delete_files"])
             .start_timer();
-        self.delete_files(region_id, &deletable_files).await?;
-
-        debug!(
-            "Successfully deleted {} unused files for region {}",
-            deletable_files.len(),
-            region_id
-        );
+        // The manifest snapshot is taken before the object listing, so an
+        // ingestion (for example `/v1/sst/ingest`) can commit an SST while we
+        // list. Recheck the snapshot once more without holding the manifest
+        // lock across remote deletion. An empty candidate set takes neither the
+        // lock nor the recheck.
+        let snapshot_changed = !deletable_files.is_empty()
+            && if let (Some(region), Some(snapshot)) = (&region, &manifest) {
+                let manifest_guard = region.manifest_ctx.manifest_manager.read().await;
+                manifest_guard.is_stopped()
+                    || manifest_guard.manifest().manifest_version != snapshot.manifest_version
+                    || !matches!(region.state(), RegionRoleState::Leader(_))
+            } else {
+                false
+            };
+        if snapshot_changed {
+            debug!(
+                "gc: region {} changed after the manifest snapshot, deferring deletion",
+                region_id
+            );
+            deletable_files.clear();
+        } else {
+            self.delete_files(region_id, &deletable_files).await?;
+            debug!(
+                "Successfully deleted {} unused files for region {}",
+                deletable_files.len(),
+                region_id
+            );
+        }
 
         // Notify extensions so they can clean up sidecar files. Fire when there
         // are removed files, or on a full-listing pass (lets extensions reconcile
@@ -640,6 +668,7 @@ impl LocalGcWorker {
         Ok(RegionGcOutcome {
             removed_files: deletable_files,
             extension_cleanup_failed,
+            snapshot_changed,
         })
     }
 
```

**File**: `src/mito2/src/gc/worker_test.rs` (modified, +155/-0)
```diff
@@ -1460,6 +1460,26 @@ impl oio::List for FailingLister {
     }
 }
 
+/// Blocks the first `next()` call so a test can commit a manifest edit while
+/// GC is listing objects.
+struct BlockingLister {
+    inner: oio::Lister,
+    entered: Arc<tokio::sync::Notify>,
+    release: Arc<tokio::sync::Notify>,
+    blocked: bool,
+}
+
+impl oio::List for BlockingLister {
+    async fn next(&mut self) -> MockResult<Option<oio::Entry>> {
+        if !self.blocked {
+            self.blocked = true;
+            self.entered.notify_one();
+            self.release.notified().await;
+        }
+        self.inner.next().await
+    }
+}
+
 #[rstest::rstest]
 #[case::pending_tails("pending_tails")]
 #[case::newer_manifest("newer_manifest")]
@@ -1532,6 +1552,141 @@ async fn test_full_listing_gc_skips_region(#[case] cause: &str) {
     assert_eq!(1, hook.gc_calls.load(Ordering::Relaxed));
 }
 
+/// A manifest edit committed while GC is listing objects (for example an
+/// ordinary `/v1/sst/ingest` admission) must make GC skip the deletion batch
+/// and retry later, instead of deleting the just-admitted file as an orphan.
+#[tokio::test]
+async fn test_gc_defers_deletion_when_manifest_changes_during_listing() {
+    let entered = Arc::new(tokio::sync::Notify::new());
+    let release = Arc::new(tokio::sync::Notify::new());
+    let first_block = Arc::new(AtomicBool::new(true));
+    let entered_factory = entered.clone();
+    let release_factory = release.clone();
+    let first_block_factory = first_block.clone();
+    let region_id = RegionId::new(1, 1);
+    let region_dir_marker = format!(
+        "{}_{:010}",
+        region_id.table_id(),
+        region_id.region_sequence()
+    );
+    let mock_layer = MockLayerBuilder::default()
+        .lister_factory(Arc::new(move |path, _, inner| {
+            let blocks = path.contains(&region_dir_marker)
+                && !path.contains("/manifest")
+                && first_block_factory.swap(false, Ordering::Relaxed);
+            if blocks {
+                Box::new(BlockingLister {
+                    inner,
+                    entered: entered_factory.clone(),
+                    release: release_factory.clone(),
+                    blocked: false,
+                })
+            } else {
+                inner
+            }
+        }))
+        .build()
+        .unwrap();
+    let mut env = TestEnv::new().await.with_mock_layer(mock_layer);
+    let engine = env
+        .create_engine(MitoConfig {
+            schedule_compaction_after_edit: false,
+            gc: GcConfig {
+                enable: true,
+                lingering_time: None,
+                ..Default::default()
+            },
+            ..Default::default()
+        })
+        .await;
+    engine
+        .handle_request(
+            region_id,
+            RegionRequest::Create(CreateRequestBuilder::new().build()),
+        )
+        .await
+        .unwrap();
+    let region = engine.get_region(region_id).unwrap();
+    let file = FileMeta {
+        region_id,
+        file_id: FileId::random(),
+        ..Default::default()
+    };
+    let path = location::sst_file_path(
+        region.access_layer.table_dir(),
+        file.file_id(),
+        region.access_layer.path_type(),
+    );
+    region
+        .access_layer
+        .object_store()
+        .write(&path, Bytes::from_static(b"admitted SST"))
+        .await
+        .unwrap();
+    // Make the file a recently removed candidate so the pass would delete it.
+    engine
+        .edit_region(
+            region_id,
+            RegionEdit {
+                files_to_add: vec![file.clone()],
+                ..Default::default()
+            },
+        )
+        .await
+        .unwrap();
+    engine
+        .edit_region(
+            region_id,
+            RegionEdit {
+                files_to_remove: vec![file.clone()],
+                ..Default::default()
+            },
+        )
+        .await
+        .unwrap();
+
+    let version = region.manifest_ctx.manifest_version().await;
+    let file_ref_manifest = FileRefsManifest {
+        manifest_version: [(region_id, version)].into(),
+        file_refs: Default::default(),
+        cross_region_refs: HashMap::new(),
+    };
+    let regions = BTreeMap::from([(region_id, Some(region.clone()))]);
+    let worker = create_gc_worker(&engine, regions, &file_ref_manifest, true).await;
+
+    let tmp_ref_files = HashSet::new();
+    let (outcome, ()) = tokio::join!(
+        worker.do_region_gc(region_id, Some(region.clone()), &tmp_ref_files),
+        async {
+            entered.notified().await;
+            // Admit the same SST into the manifest while GC is still listing.
+            engine
+                .edit_region(
+                    region_id,
+                    RegionEdit {
+                        files_to_add: vec![file],
+                        ..Default::default()
+                    },
+                )
+                .await
+    
```

---

### Incident Patch 2: `7947a68c` (2026-12-07)
**Commit Message**: fix(meta): prevent skip-WAL alters from deadlocking with repartition (#10955)

fix(meta): acquire table locks before region locks for skip-WAL alters

Signed-off-by: WenyXu <[REDACTED_EMAIL]>

**File**: `src/common/meta/src/ddl/tests/alter_table.rs` (modified, +16/-10)
```diff
@@ -28,7 +28,7 @@ use common_catalog::consts::{DEFAULT_CATALOG_NAME, DEFAULT_SCHEMA_NAME, FILE_ENG
 use common_error::ext::ErrorExt;
 use common_error::status_code::StatusCode;
 use common_procedure::store::poison_store::PoisonStore;
-use common_procedure::{Procedure, ProcedureId, Status};
+use common_procedure::{Procedure, ProcedureId, Status, StringKey};
 use common_procedure_test::{MockContextProvider, execute_procedure_until_done};
 use common_wal::options::{KafkaWalOptions, ObjectStoreWalOptions, WalOptions};
 use datatypes::prelude::ConcreteDataType;
@@ -56,7 +56,7 @@ use crate::error::{Error, Result};
 use crate::key::datanode_table::DatanodeTableKey;
 use crate::key::table_name::TableNameKey;
 use crate::key::table_route::TableRouteValue;
-use crate::lock_key::RegionLock;
+use crate::lock_key::{RegionLock, TableLock};
 use crate::node_manager::NodeManagerRef;
 use crate::peer::Peer;
 use crate::poison_key::table_poison_key;
@@ -750,7 +750,7 @@ async fn test_skip_wal_rejects_file_engine_table() {
 }
 
 #[test]
-fn test_skip_wal_holds_region_locks() {
+fn test_skip_wal_locks_table_before_regions() {
     let table_id = 1024;
     let region_ids = vec![RegionId::new(table_id, 2), RegionId::new(table_id, 1)];
     let context = new_ddl_context(Arc::new(MockDatanodeManager::new(())));
@@ -777,13 +777,19 @@ fn test_skip_wal_holds_region_locks() {
         .unwrap();
 
         let lock_key = procedure.lock_key();
-        for region_id in &region_ids {
-            assert!(
-                lock_key
-                    .keys_to_lock()
-                    .any(|key| key == &RegionLock::Write(*region_id).into())
-            );
-        }
+        let write_locks = lock_key
+            .keys_to_lock()
+            .filter(|key| matches!(key, StringKey::Exclusive(_)))
+            .cloned()
+            .collect::<Vec<_>>();
+        assert_eq!(
+            write_locks,
+            vec![
+                TableLock::Write(table_id).into(),
+                RegionLock::Write(region_ids[1]).into(),
+                RegionLock::Write(region_ids[0]).into(),
+            ]
+        );
 
         let recovered =
             AlterTableProcedure::from_json(&procedure.dump().unwrap(), context.clone()).unwrap();
```

**File**: `src/common/meta/src/lock_key.rs` (modified, +4/-1)
```diff
@@ -25,7 +25,10 @@ const SCHEMA_LOCK_PREFIX: &str = "__schema_lock";
 const TABLE_LOCK_PREFIX: &str = "__table_lock";
 const TABLE_NAME_LOCK_PREFIX: &str = "__table_name_lock";
 const FLOW_NAME_LOCK_PREFIX: &str = "__flow_name_lock";
-const REGION_LOCK_PREFIX: &str = "__region_lock";
+// Sort region write locks after table write locks. Otherwise a skip-WAL alter
+// can hold region locks while waiting for a repartition parent that needs its
+// children to acquire those region locks.
+const REGION_LOCK_PREFIX: &str = "__table_region_lock";
 const FLOW_LOCK_PREFIX: &str = "__flow_lock";
 const REMOTE_WAL_LOCK_PREFIX: &str = "__remote_wal_lock";
 
```

---

### Incident Patch 3: `738455f5` (2026-12-07)
**Commit Message**: feat(flow): per-flow query memory budget (#10266)

* feat(query): run a flow's query against a per-flow memory scope

Adds a process-local memory scope to QueryContext and a node-nested,
per-flow DataFusion memory pool that a flow's query executes against:

- QueryMemoryScope carries a bounded MemoryPool inside the query context;
  it is never serialized or transported.
- QueryEngineState keeps the RuntimeEnv it built and can derive an
  environment that shares disk manager, cache manager and object store
  registry while swapping only the memory pool.
- new_flow_memory_pool builds the plain (non-metric) scoped pool so
  several scoped pools cannot overwrite the node-wide usage gauge.
- NestedMemoryPool charges every reservation to both the flow budget and
  the node-wide query.memory_pool_size pool, rolling back the node charge
  when the flow refuses, so flow budgets repartition the node pool instead
  of bypassing it.
- engine_context installs a flow pool from the flow.max_memory_bytes query
  extension (clamped to the node pool), keeping the explicit scope first.

A query without a declared budget keeps the engine pool exactly as before.

Signed-off-by: discord9 <[REDACTED_EMAI

**File**: `Cargo.lock` (modified, +1/-0)
```diff
@@ -13901,6 +13901,7 @@ dependencies = [
  "common-telemetry",
  "common-time",
  "datafusion-common",
+ "datafusion-execution",
  "derive_builder 0.20.2",
  "derive_more",
  "prost 0.14.1",
```

**File**: `src/cmd/Cargo.toml` (modified, +6/-1)
```diff
@@ -29,7 +29,12 @@ default = [
     "meta-srv/mysql_kvbackend",
 ]
 ai_functions = ["query/ai_functions"]
-enterprise = ["common-meta/enterprise", "frontend/enterprise", "meta-srv/enterprise"]
+enterprise = [
+    "common-meta/enterprise",
+    "flow/enterprise",
+    "frontend/enterprise",
+    "meta-srv/enterprise",
+]
 # Developer-only helper binaries and diagnostic datanode commands.
 # Kept out of `default` so normal/release builds don't compile them.
 dev-tools = []
```

**File**: `src/common/meta/src/ddl/create_flow.rs` (modified, +143/-2)
```diff
@@ -16,12 +16,14 @@ mod metadata;
 
 use std::collections::{BTreeMap, HashMap};
 use std::fmt;
+use std::str::FromStr;
 
 use api::v1::ExpireAfter;
 use api::v1::flow::flow_request::Body as PbFlowRequest;
 use api::v1::flow::{CreateRequest, FlowRequest, FlowRequestHeader};
 use async_trait::async_trait;
 use chrono::{DateTime, Utc};
+use common_base::readable_size::ReadableSize;
 use common_catalog::format_full_flow_name;
 use common_procedure::error::{FromJsonSnafu, ToJsonSnafu};
 use common_procedure::{
@@ -466,6 +468,95 @@ pub fn get_flow_type_from_options(flow_task: &CreateFlowTask) -> Result<FlowType
 /// The flow option key for creating pending flow metadata when source tables do not exist.
 pub const DEFER_ON_MISSING_SOURCE_KEY: &str = "defer_on_missing_source";
 
+/// The flow option key for the maximum memory one Flow's query execution may use.
+///
+/// The value is a `ReadableSize` string such as `"512MB"` (binary units, so
+/// `512MB` == 536870912 bytes), interpreted as the memory budget of this Flow's
+/// query execution. The parsed byte budget is persisted with the flow options
+/// and carried with every query the flow executes.
+pub const FLOW_MAX_MEMORY_OPTION_KEY: &str = "max_memory";
+
+/// The error message reported when [`FLOW_MAX_MEMORY_OPTION_KEY`] is used in a
+/// build that does not support it.
+///
+/// `max_memory` is an enterprise flow option, so a build compiled without the
+/// `enterprise` feature must reject it rather than silently run the flow without
+/// its budget. Shared with the query engine and the flownode so the wording
+/// cannot drift between the layers that have to refuse it.
+pub const FLOW_MAX_MEMORY_UNSUPPORTED_MSG: &str =
+    "flow option `max_memory` requires the enterprise edition";
+
+/// Parses and validates a [`FLOW_MAX_MEMORY_OPTION_KEY`] value into its positive
+/// byte budget.
+///
+/// This is the rule, not the acceptance gate: it is edition-independent so every
+/// layer that has to resolve the budget - meta at flow creation, the flownode
+/// when it recreates a flow from persisted options, the query engine on the
+/// request it executes - applies exactly the same values and wording. Whether
+/// `max_memory` is accepted at all stays where it was (the operator and meta
+/// allowlists, the flownode and query-engine refusals).
+///
+/// Accepts what [`ReadableSize`] accepts, including a plain decimal byte count
+/// such as `"1073741824"`. The error is a `String` rather than a `common-meta`
+/// error: the callers each report it through their own error type, and this must
+/// stay callable from crates that do not depend on those.
+pub fn validate_max_memory_budget(value: &str) -> std::result::Result<u64, String> {
+    let bytes = ReadableSize::from_str(value).map_err(|_| {
+        format!(
+            "Invalid flow option '{FLOW_MAX_MEMORY_OPTION_KEY}': {value}, expect a size like '512MB'"
+        )
+    })?;
+    match bytes.as_bytes() {
+        0 => Err(format!(
+            "Invalid flow option '{FLOW_MAX_MEMORY_OPTION_KEY}': {value}, the memory budget must be positive"
+        )),
+        bytes => Ok(bytes),
+    }
+}
+
+#[cfg(test)]
+mod max_memory_budget_tests {
+    use super::validate_max_memory_budget;
+
+    #[test]
+    fn accepts_a_positive_size_or_byte_count() {
+        for (value, expected) in [
+            ("512MB", 536_870_912_u64),
+            ("512MiB", 536_870_912),
+            ("1073741824", 1_073_741_824),
+            ("1GB", 1_073_741_824),
+            ("1", 1),
+        ] {
+            assert_eq!(
+                validate_max_memory_budget(value).unwrap(),
+                expected,
+                "unexpected byte budget for {value}"
+            );
+        }
+    }
+
+    #[test]
+    fn rejects_a_malformed_or_empty_budget() {
+        for value in ["not-a-size", "0", "0B", "-1MB", "", "512 MBs"] {
+            let err = validate_max_memory_budget(value).unwrap_err();
+            assert!(
+                err.contains("max_memory"),
+                "the refusal must name the option: {err}"
+            );
+        }
+    }
+}
+
+/// Flow options that only the `enterprise` feature supports, listed after the
+/// always supported ones in the unknown-option error.
+#[cfg(feature = "enterprise")]
+const ENTERPRISE_FLOW_OPTIONS: [&str; 1] = [FLOW_MAX_MEMORY_OPTION_KEY];
+
+/// The default build supports no enterprise-only flow option, so `max_memory` is
+/// never advertised as supported here.
+#[cfg(not(feature = "enterprise"))]
+const ENTERPRISE_FLOW_OPTIONS: [&str; 0] = [];
+
 /// Internal transient key used to pass the typed `EVAL OFFSET` (whole seconds)
 /// from the operator to meta through `CreateFlowExpr.flow_options`. Inserted by
 /// the operator only after user option validation; parsed and stripped by
@@ -518,6 +609,22 @@ pub fn defer_on_missing_source(flow_task: &CreateFlowTask) -> Result<bool> {
         .map(|value| value.unwrap_or(false))
 }
 
+/// The flow options this build supports, i
```

**File**: `src/common/meta/src/ddl/tests/create_flow.rs` (modified, +123/-1)
```diff
@@ -25,6 +25,8 @@ use common_procedure_test::execute_procedure_until_done;
 use table::table_name::TableName;
 
 use crate::ddl::DdlContext;
+#[cfg(feature = "enterprise")]
+use crate::ddl::create_flow::FLOW_MAX_MEMORY_OPTION_KEY;
 use crate::ddl::create_flow::{
     CreateFlowData, CreateFlowProcedure, CreateFlowState, DEFER_ON_MISSING_SOURCE_KEY,
     FLOW_EXPERIMENTAL_ENABLE_INCREMENTAL_READ_KEY, FlowType, ceil_to_whole_sec,
@@ -343,13 +345,133 @@ fn test_validate_flow_options_unknown_option_matches_invalid_sql_error() {
 
     let err = validate_flow_options(&task).unwrap_err();
     assert_eq!(StatusCode::InvalidArguments, err.status_code());
+    // `max_memory` is an enterprise-only flow option, so the supported list (and
+    // therefore the whole message) depends on the build.
+    let supported = if cfg!(feature = "enterprise") {
+        "defer_on_missing_source, experimental_enable_incremental_read, max_memory"
+    } else {
+        "defer_on_missing_source, experimental_enable_incremental_read"
+    };
     assert_eq!(
-        "Invalid SQL, error: unknown flow option 'foo', supported options: defer_on_missing_source, experimental_enable_incremental_read",
+        format!("Invalid SQL, error: unknown flow option 'foo', supported options: {supported}"),
         err.output_msg()
     );
     assert!(!err.output_msg().contains("sensitive-value"));
 }
 
+/// A default build does not support the `max_memory` flow option: it must be
+/// rejected as an unknown option, and the error must not advertise it.
+#[cfg(not(feature = "enterprise"))]
+#[test]
+fn test_validate_flow_options_rejects_max_memory_on_default_build() {
+    // The key is spelled out on purpose: the constant is only exported as a
+    // supported option by the enterprise build.
+    let mut task = test_create_flow_task(
+        "my_flow",
+        vec![],
+        TableName::new(DEFAULT_CATALOG_NAME, DEFAULT_SCHEMA_NAME, "my_sink_table"),
+        false,
+    );
+    task.flow_options
+        .insert("max_memory".to_string(), "512MB".to_string());
+
+    let err = validate_flow_options(&task).unwrap_err();
+    assert_eq!(StatusCode::InvalidArguments, err.status_code());
+    assert_eq!(
+        "Invalid SQL, error: unknown flow option 'max_memory', supported options: defer_on_missing_source, experimental_enable_incremental_read",
+        err.output_msg()
+    );
+    assert!(!err.output_msg().contains("max_memory, "));
+}
+
+#[cfg(feature = "enterprise")]
+#[test]
+fn test_validate_flow_options_accepts_max_memory() {
+    for value in ["512MB", "1073741824", "1GiB"] {
+        let mut task = test_create_flow_task(
+            "my_flow",
+            vec![],
+            TableName::new(DEFAULT_CATALOG_NAME, DEFAULT_SCHEMA_NAME, "my_sink_table"),
+            false,
+        );
+        task.flow_options
+            .insert(FLOW_MAX_MEMORY_OPTION_KEY.to_string(), value.to_string());
+
+        validate_flow_options(&task).unwrap();
+    }
+}
+
+#[cfg(feature = "enterprise")]
+#[test]
+fn test_validate_flow_options_rejects_invalid_max_memory() {
+    for value in ["not-a-size", "0", "0B"] {
+        let mut task = test_create_flow_task(
+            "my_flow",
+            vec![],
+            TableName::new(DEFAULT_CATALOG_NAME, DEFAULT_SCHEMA_NAME, "my_sink_table"),
+            false,
+        );
+        task.flow_options
+            .insert(FLOW_MAX_MEMORY_OPTION_KEY.to_string(), value.to_string());
+
+        let err = validate_flow_options(&task).unwrap_err();
+        assert_eq!(StatusCode::InvalidArguments, err.status_code());
+        assert!(
+            err.output_msg()
+                .contains(&format!("Invalid flow option 'max_memory': {value}")),
+            "unexpected error for {value}: {err}"
+        );
+    }
+}
+
+#[cfg(feature = "enterprise")]
+#[test]
+fn test_validate_flow_options_rejects_max_memory_for_streaming_flows() {
+    let mut streaming = test_create_flow_task(
+        "my_flow",
+        vec![],
+        TableName::new(DEFAULT_CATALOG_NAME, DEFAULT_SCHEMA_NAME, "my_sink_table"),
+        false,
+    );
+    streaming.flow_options.insert(
+        FlowType::FLOW_TYPE_KEY.to_string(),
+        FlowType::STREAMING.to_string(),
+    );
+    streaming
+        .flow_options
+        .insert(FLOW_MAX_MEMORY_OPTION_KEY.to_string(), "512MB".to_string());
+
+    let err = validate_flow_options(&streaming).unwrap_err();
+    assert_eq!(StatusCode::InvalidArguments, err.status_code());
+    assert!(
+        err.output_msg()
+            .contains("flow option 'max_memory' is only supported for batching flows"),
+        "unexpected error: {err}"
+    );
+
+    // The same option on a batching flow (explicit or default) stays accepted,
+    // with or without the `max_memory` option itself.
+    for flow_type in [Some(FlowType::BATCHING), None] {
+        let mut batching = test_create_flow_task(
+            "my_flow",
+            vec![],
+            TableName::new(DEFAULT_CATALOG_NAME, DEFAULT
```

**File**: `src/flow/src/batching_mode/engine.rs` (modified, +140/-1)
```diff
@@ -23,7 +23,7 @@ use catalog::CatalogManagerRef;
 use common_error::ext::BoxedError;
 use common_meta::ddl::create_flow::{
     FLOW_EXPERIMENTAL_ENABLE_INCREMENTAL_READ_KEY,
-    FLOW_EXPERIMENTAL_ENABLE_INCREMENTAL_READ_SEQUENCE_RANGE, FlowType,
+    FLOW_EXPERIMENTAL_ENABLE_INCREMENTAL_READ_SEQUENCE_RANGE, FLOW_MAX_MEMORY_OPTION_KEY, FlowType,
 };
 use common_meta::key::TableMetadataManagerRef;
 use common_meta::key::flow::FlowMetadataManagerRef;
@@ -513,6 +513,48 @@ impl BatchingEngine {
         Ok(Arc::new(batch_opts))
     }
 
+    /// Parse the per-flow `max_memory` option into the resolved byte budget
+    /// carried with every query this flow issues.
+    ///
+    /// Meta already validates the option with the same rule
+    /// ([`common_meta::ddl::create_flow::validate_max_memory_budget`]); this is
+    /// defense in depth: an unparsable or non-positive value fails flow creation
+    /// instead of being silently dropped.
+    ///
+    /// # Enterprise gating
+    ///
+    /// `max_memory` is an enterprise flow option. A build without the
+    /// `enterprise` feature must not start the flow unbudgeted either: a flownode
+    /// can be handed persisted flow options directly when it recreates flows
+    /// after a restart, which bypasses the meta validator, so the option is
+    /// refused with [`Error::Unsupported`] here. The refusal surfaces as that
+    /// flow's recovery error instead of as a running flow whose declared limit is
+    /// silently ignored.
+    pub(crate) fn max_memory_bytes_for_flow_options(
+        flow_options: &HashMap<String, String>,
+    ) -> Result<Option<u64>, Error> {
+        #[cfg(not(feature = "enterprise"))]
+        {
+            if flow_options.contains_key(FLOW_MAX_MEMORY_OPTION_KEY) {
+                return UnsupportedSnafu {
+                    reason: common_meta::ddl::create_flow::FLOW_MAX_MEMORY_UNSUPPORTED_MSG
+                        .to_string(),
+                }
+                .fail();
+            }
+            Ok(None)
+        }
+        #[cfg(feature = "enterprise")]
+        {
+            let Some(value) = flow_options.get(FLOW_MAX_MEMORY_OPTION_KEY) else {
+                return Ok(None);
+            };
+            common_meta::ddl::create_flow::validate_max_memory_budget(value)
+                .map(Some)
+                .map_err(|reason| InvalidQuerySnafu { reason }.build())
+        }
+    }
+
     fn table_options_enable_append_mode(extra_options: &HashMap<String, String>) -> bool {
         extra_options
             .get(APPEND_MODE_KEY)
@@ -630,6 +672,9 @@ impl BatchingEngine {
             .is_some_and(|value| value == FLOW_EXPERIMENTAL_ENABLE_INCREMENTAL_READ_SEQUENCE_RANGE);
         let batch_opts =
             self.batch_opts_for_flow_options(&flow_options, exact_sequence_range_required)?;
+        // Resolved from this create request's flow options only, so an OR
+        // REPLACE picks up the new value and never inherits the old task's.
+        let max_memory_bytes = Self::max_memory_bytes_for_flow_options(&flow_options)?;
 
         let mut source_table_names = Vec::with_capacity(2);
         for src_id in source_table_ids {
@@ -730,6 +775,7 @@ impl BatchingEngine {
             batch_opts,
             flow_eval_interval: eval_interval.map(|secs| Duration::from_secs(secs as u64)),
             eval_schedule,
+            max_memory_bytes,
         };
 
         let allow_sink_create = flow_options
@@ -1132,6 +1178,98 @@ mod tests {
         }
     }
 
+    /// `max_memory` is resolved from the flow options at creation time; an
+    /// absent option yields no budget, an unparsable or non-positive value
+    /// fails creation instead of silently dropping the limit.
+    #[cfg(feature = "enterprise")]
+    #[test]
+    fn test_max_memory_bytes_for_flow_options() {
+        assert_eq!(
+            BatchingEngine::max_memory_bytes_for_flow_options(&HashMap::new()).unwrap(),
+            None
+        );
+
+        for (value, expected) in [
+            ("512MB", 536_870_912_u64),
+            ("512MiB", 536_870_912),
+            ("1073741824", 1_073_741_824),
+            ("1GB", 1_073_741_824),
+        ] {
+            assert_eq!(
+                BatchingEngine::max_memory_bytes_for_flow_options(&HashMap::from([(
+                    FLOW_MAX_MEMORY_OPTION_KEY.to_string(),
+                    value.to_string(),
+                )]))
+                .unwrap(),
+                Some(expected),
+                "unexpected byte budget for {value}"
+            );
+        }
+
+        for value in ["not-a-size", "0", "0B", "-1MB"] {
+            let err = BatchingEngine::max_memory_bytes_for_flow_options(&HashMap::from([(
+                FLOW_MAX_MEMORY_OPTION_KEY.to_string(),
+                value.to_string(),
+            )]))
+            .unwrap_err();
+            assert!(
+                matches!(err, Error::InvalidQuery { .. }),
+                "unexpected error for {value}: {err:?}"
+       
```

**File**: `src/flow/src/batching_mode/frontend_client.rs` (modified, +129/-2)
```diff
@@ -364,12 +364,28 @@ impl FrontendClient {
         })
     }
 
-    /// Executes SQL with an optional timezone override.
+    /// Executes SQL with optional Flow budget extensions and an optional
+    /// timezone override.
+    ///
+    /// `timezone`, when set, overrides the session timezone for this statement.
+    ///
+    /// `extensions` are forwarded to the executing frontend exactly like
+    /// `query_with_terminal_metrics` does: as query context extensions in
+    /// standalone mode and as Flow extensions on the Flight request in
+    /// distributed mode.
+    ///
+    /// A flow-owned SQL statement must pass the budget extensions of the flow
+    /// that issues it (`flow.max_memory_bytes` together with `flow.flow_id`, as
+    /// returned by `BatchingTask::memory_budget_extensions`); a statement that
+    /// omits them while the flow declares a `max_memory` budget escapes that
+    /// budget and can run unbounded. Callers that issue a statement not owned by
+    /// a flow pass an empty slice.
     pub async fn sql(
         &self,
         catalog: &str,
         schema: &str,
         sql: &str,
+        extensions: &[(&str, &str)],
         timezone: Option<Timezone>,
     ) -> Result<Output, Error> {
         match self {
@@ -379,6 +395,8 @@ impl FrontendClient {
                     db.database.set_timezone(timezone.to_string());
                 }
                 db.database
+                    .flight_request()
+                    .with_flow_extensions(extensions)
                     .sql(sql)
                     .await
                     .map_err(BoxedError::new)
@@ -390,7 +408,12 @@ impl FrontendClient {
                 // Each request gets fresh query state, including read snapshots.
                 let mut ctx = QueryContextBuilder::default()
                     .current_catalog(catalog.to_string())
-                    .current_schema(schema.to_string());
+                    .current_schema(schema.to_string())
+                    .extensions(HashMap::from_iter(
+                        extensions
+                            .iter()
+                            .map(|(key, value)| ((*key).to_string(), (*value).to_string())),
+                    ));
                 if let Some(timezone) = timezone {
                     ctx = ctx.timezone(timezone);
                 }
@@ -738,6 +761,7 @@ impl std::fmt::Display for PeerDesc {
 #[cfg(test)]
 mod tests {
     use std::pin::Pin;
+    use std::sync::atomic::{AtomicUsize, Ordering};
     use std::task::{Context, Poll};
     use std::time::Duration;
 
@@ -814,6 +838,12 @@ mod tests {
     #[derive(Debug)]
     struct ExtensionAwareHandler;
 
+    /// Records the extensions of every standalone query context it receives.
+    struct CapturingExtensionHandler {
+        extensions: Arc<Mutex<HashMap<String, String>>>,
+        calls: Arc<AtomicUsize>,
+    }
+
     #[derive(Debug)]
     struct SnapshotBindingHandler;
 
@@ -891,6 +921,30 @@ mod tests {
         }
     }
 
+    #[async_trait::async_trait]
+    impl GrpcQueryHandlerWithBoxedError for CapturingExtensionHandler {
+        async fn do_query(
+            &self,
+            _query: Request,
+            ctx: QueryContextRef,
+        ) -> std::result::Result<Output, BoxedError> {
+            self.calls.fetch_add(1, Ordering::SeqCst);
+            *self.extensions.lock().unwrap() = ctx.extensions();
+            Ok(Output::new_with_affected_rows(0))
+        }
+    }
+
+    /// The sorted `flow.*` extension keys of a query context.
+    fn flow_extension_keys(extensions: &HashMap<String, String>) -> Vec<&str> {
+        let mut keys = extensions
+            .keys()
+            .filter(|key| key.starts_with("flow."))
+            .map(String::as_str)
+            .collect::<Vec<_>>();
+        keys.sort_unstable();
+        keys
+    }
+
     #[async_trait::async_trait]
     impl GrpcQueryHandlerWithBoxedError for SnapshotBindingHandler {
         async fn do_query(
@@ -1039,6 +1093,7 @@ mod tests {
                         "test_catalog",
                         "test_schema",
                         "SELECT to_unixtime('2026-01-01 00:00:00')",
+                        &[],
                         timezone.clone(),
                     )
                     .await
@@ -1095,6 +1150,78 @@ mod tests {
         );
     }
 
+    #[tokio::test]
+    async fn test_sql_forwards_given_extensions_in_standalone_mode() {
+        let extensions = Arc::new(Mutex::new(HashMap::new()));
+        let calls = Arc::new(AtomicUsize::new(0));
+        let handler: Arc<dyn GrpcQueryHandlerWithBoxedError> =
+            Arc::new(CapturingExtensionHandler {
+                extensions: extensions.clone(),
+                calls: calls.clone(),
+            });
+        let client =
+            FrontendClient::from_grpc_handler(Arc::downgrade(&handler), QueryOptions::default());
+
+        client
+            .sql(
+                "greptime",
+                "public",
+        
```

**File**: `src/flow/src/batching_mode/task.rs` (modified, +66/-2)
```diff
@@ -163,6 +163,16 @@ pub struct TaskConfig {
     pub flow_eval_interval: Option<Duration>,
     /// Typed schedule configuration, pre-parsed at task creation time.
     pub eval_schedule: Option<EvalSchedule>,
+    /// Resolved per-flow memory budget in bytes, parsed from the flow's
+    /// `max_memory` option at creation time. Carried to the frontend as the
+    /// `flow.max_memory_bytes` extension with every query this task issues.
+    ///
+    /// Never set on a build without the `enterprise` feature:
+    /// `BatchingEngine::max_memory_bytes_for_flow_options` refuses the option
+    /// there, so the field - and therefore the extension below - stays `None` /
+    /// empty. It is kept ungated because it is the mechanism the enterprise build
+    /// activates, and gating it would fork the task's runtime behaviour.
+    pub max_memory_bytes: Option<u64>,
     /// Whether the flow creator was authorized to auto-create the sink table when missing.
     pub allow_sink_create: bool,
 }
@@ -318,6 +328,9 @@ pub struct TaskArgs<'a> {
     pub flow_eval_interval: Option<Duration>,
     /// Typed schedule configuration pre-parsed from `CreateFlowArgs`.
     pub eval_schedule: Option<EvalSchedule>,
+    /// Resolved per-flow memory budget in bytes, parsed from the `max_memory`
+    /// flow option by the engine.
+    pub max_memory_bytes: Option<u64>,
 }
 
 pub struct PlanInfo {
@@ -418,6 +431,7 @@ impl BatchingTask {
             batch_opts,
             flow_eval_interval,
             eval_schedule,
+            max_memory_bytes,
         }: TaskArgs<'_>,
         exact_sequence_range_required: bool,
     ) -> Result<Self, Error> {
@@ -448,6 +462,7 @@ impl BatchingTask {
                 batch_opts,
                 flow_eval_interval,
                 eval_schedule,
+                max_memory_bytes,
                 allow_sink_create: true,
             }),
             state: Arc::new(RwLock::new(state)),
@@ -484,7 +499,8 @@ impl BatchingTask {
     }
 
     /// Collect flow-related extensions from the task's query context that should be
-    /// forwarded to the frontend (e.g. scheduled time).
+    /// forwarded to the frontend (e.g. scheduled time), plus the fixed per-flow
+    /// memory budget resolved at creation time.
     fn frontend_extensions(&self) -> HashMap<String, String> {
         let ctx = self.state.read().unwrap();
         let all = ctx.query_ctx.extensions();
@@ -497,9 +513,47 @@ impl BatchingTask {
                 v.clone(),
             );
         }
+        flow_exts.extend(self.memory_budget_extensions());
         flow_exts
     }
 
+    /// The per-flow memory budget extensions that every Flow-owned query
+    /// executed on a frontend must carry: `flow.max_memory_bytes` and the
+    /// `flow.flow_id` identity the budget is keyed on.
+    ///
+    /// The budget is part of the task config, not the mutable query context, so
+    /// the extensions are only returned when the flow was created with an
+    /// explicit `max_memory` option. The flow identity is returned together with
+    /// it so the execution side can key the budget on the flow, and is
+    /// deliberately absent otherwise: flows without the option keep sending
+    /// exactly the extensions they sent before.
+    ///
+    /// Every Flow-owned query path must merge these in (see
+    /// `frontend_extensions` and [`Self::capture_recovery_windows_since`], plus
+    /// flow-owned statements issued through `FrontendClient::sql`); a path that
+    /// drops them while a budget is configured escapes the budget and can run
+    /// unbounded.
+    ///
+    /// Unreachable on a build without the `enterprise` feature: a flow whose
+    /// options contain `max_memory` fails to be created or restored there, so
+    /// [`TaskConfig::max_memory_bytes`] is always `None`. Kept ungated because it
+    /// is the mechanism the enterprise build drives.
+    pub fn memory_budget_extensions(&self) -> Vec<(String, String)> {
+        let Some(max_memory_bytes) = self.config.max_memory_bytes else {
+            return Vec::new();
+        };
+        vec![
+            (
+                query::options::FLOW_MAX_MEMORY_BYTES.to_string(),
+                max_memory_bytes.to_string(),
+            ),
+            (
+                query::options::FLOW_ID.to_string(),
+                self.config.flow_id.to_string(),
+            ),
+        ]
+    }
+
     /// mark time window range (now - expire_after, now) as dirty (or (0, now) if expire_after not set)
     ///
     /// useful for flush_flow to flush dirty time windows range
@@ -865,11 +919,21 @@ impl BatchingTask {
             }
             .build()
         })?;
-        let extensions = [
+        let fixed_extensions = [
             (FLOW_RETURN_REGION_SEQ, "true"),
             (FLOW_INCREMENTAL_MODE, FLOW_INCREMENTAL_MODE_SEQUENCE_RANGE),
             (FLOW_INCREMENTAL_AFTER_SEQS, lower_json.as_str()),
         ];
+        // This is a Flow-owned query too: it mus
```

**File**: `src/flow/src/batching_mode/task/test.rs` (modified, +175/-2)
```diff
@@ -26,6 +26,8 @@ use common_catalog::consts::{DEFAULT_CATALOG_NAME, DEFAULT_SCHEMA_NAME};
 use common_error::ext::BoxedError;
 use common_error::mock::MockError;
 use common_error::status_code::StatusCode;
+#[cfg(feature = "enterprise")]
+use common_meta::ddl::create_flow::FLOW_MAX_MEMORY_OPTION_KEY;
 use common_query::Output;
 use common_recordbatch::RecordBatch;
 use common_recordbatch::adapter::{RecordBatchMetrics, RegionWatermarkEntry};
@@ -38,8 +40,9 @@ use datatypes::vectors::{
 use pretty_assertions::assert_eq;
 use prost::Message;
 use query::options::{
-    FLOW_INCREMENTAL_AFTER_SEQS, FLOW_INCREMENTAL_MODE, FLOW_INCREMENTAL_MODE_MEMTABLE_ONLY,
-    FLOW_SCHEDULED_TIME_MILLIS, FLOW_SINK_TABLE_ID, QueryOptions,
+    FLOW_ID, FLOW_INCREMENTAL_AFTER_SEQS, FLOW_INCREMENTAL_MODE,
+    FLOW_INCREMENTAL_MODE_MEMTABLE_ONLY, FLOW_MAX_MEMORY_BYTES, FLOW_SCHEDULED_TIME_MILLIS,
+    FLOW_SINK_TABLE_ID, QueryOptions,
 };
 use session::context::QueryContext;
 use snafu::ResultExt;
@@ -53,6 +56,8 @@ use crate::batching_mode::checkpoint::{
     CHECKPOINT_DECISION_ADVANCE, CHECKPOINT_DECISION_FALLBACK, CHECKPOINT_REASON_NONE,
     FlowCheckpointDecision, FlowQueryFallbackReason,
 };
+#[cfg(feature = "enterprise")]
+use crate::batching_mode::engine::BatchingEngine;
 use crate::batching_mode::eval_schedule::{FlowMissedTickPolicy, FlowScheduleConfig};
 use crate::batching_mode::state::CheckpointMode;
 use crate::batching_mode::time_window::find_time_window_expr;
@@ -559,6 +564,7 @@ async fn new_test_task_engine_and_plan_with_query_and_opts_and_required(
             batch_opts,
             flow_eval_interval: None,
             eval_schedule: None,
+            max_memory_bytes: None,
         },
         exact_sequence_range_required,
     )
@@ -633,6 +639,7 @@ async fn test_non_aggregate_scheduled_sql_honors_eval_offset_phase() {
         batch_opts: Arc::new(BatchingModeOptions::default()),
         flow_eval_interval: Some(Duration::from_secs(3600)),
         eval_schedule: Some(schedule),
+        max_memory_bytes: None,
     })
     .unwrap();
 
@@ -758,6 +765,7 @@ async fn new_time_window_test_task_with_query(query: &str) -> TestTaskParts {
         batch_opts: incremental_batch_opts(),
         flow_eval_interval: None,
         eval_schedule: None,
+        max_memory_bytes: None,
     })
     .unwrap();
 
@@ -1430,6 +1438,67 @@ impl crate::batching_mode::frontend_client::GrpcQueryHandlerWithBoxedError
     }
 }
 
+/// Asserts that recovery window capture carries the fixed sequence-range
+/// extensions plus exactly the per-flow memory budget extensions it expects:
+/// `flow.max_memory_bytes` and `flow.flow_id` when the flow declares
+/// `max_memory`, and neither of them otherwise.
+struct RecoveryBudgetCaptureHandler {
+    lower: String,
+    max_memory_bytes: Option<u64>,
+    flow_id: crate::FlowId,
+}
+
+#[async_trait::async_trait]
+impl crate::batching_mode::frontend_client::GrpcQueryHandlerWithBoxedError
+    for RecoveryBudgetCaptureHandler
+{
+    async fn do_query(
+        &self,
+        query: api::v1::greptime_request::Request,
+        ctx: QueryContextRef,
+    ) -> std::result::Result<Output, BoxedError> {
+        // The three fixed extensions are unchanged.
+        assert_eq!(ctx.extension(FLOW_INCREMENTAL_MODE), Some("sequence_range"));
+        assert_eq!(
+            ctx.extension(FLOW_INCREMENTAL_AFTER_SEQS),
+            Some(self.lower.as_str())
+        );
+        assert_eq!(
+            ctx.extension(query::options::FLOW_RETURN_REGION_SEQ),
+            Some("true")
+        );
+
+        match self.max_memory_bytes {
+            Some(max_memory_bytes) => {
+                let expected_max_memory = max_memory_bytes.to_string();
+                let expected_flow_id = self.flow_id.to_string();
+                assert_eq!(
+                    ctx.extension(FLOW_MAX_MEMORY_BYTES),
+                    Some(expected_max_memory.as_str())
+                );
+                assert_eq!(ctx.extension(FLOW_ID), Some(expected_flow_id.as_str()));
+            }
+            None => {
+                assert_eq!(ctx.extension(FLOW_MAX_MEMORY_BYTES), None);
+                assert_eq!(ctx.extension(FLOW_ID), None);
+            }
+        }
+
+        let api::v1::greptime_request::Request::Query(request) = query else {
+            panic!("recovery capture must issue a query request");
+        };
+        let Some(api::v1::query_request::Query::LogicalPlan(_plan)) = request.query else {
+            panic!("recovery capture must issue a logical plan read");
+        };
+        // Terminal proof that the requested bounds are already complete.
+        Ok(recovery_stream_output(
+            vec![],
+            Some(vec![(1, Some(10))]),
+            false,
+        ))
+    }
+}
+
 fn recovery_timestamp_schema() -> Arc<Schema> {
     Arc::new(Schema::new(vec![
         ColumnSchema::new("ts", CDT::timestamp_millisecond_datatype(), true).with_time_index(true),
@@ -1665,6 +1734,7 @@
```

#### Recent Merged Pull Requests:
- **PR #10972** (2026-12-07): perf: collect heartbeat SST statistics in one pass on the blocking pool (@WenyXu)
- **PR #10961** (2026-12-07): perf(promql): batch ready float range windows and output (@evenyag)
- **PR #10960** (2026-12-07): perf(promql): gather dense instant output by grid run (@evenyag)
- **PR #10958** (2026-12-07): perf(promql): fold dense aggregate input in grid runs (@evenyag)
- **PR #10957** (2026-12-07): perf(promql): count evaluated samples from validity metadata (@evenyag)
- **PR #10955** (2026-12-07): fix(meta): prevent skip-WAL alters from deadlocking with repartition (@WenyXu)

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

## X. mito2): defer GC deletion when the manifest snapshot changes

**RULE**:
When implementing operations in `src/mito2/src/gc.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GreptimeTeam/greptimedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0c1bc8db`: mito2): defer GC deletion when the manifest snapshot changes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/mito2/src/gc.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                snapshot_changed,
            // succeeds and the snapshot recheck allows deletion; retry it next
            // pass instead.
            if extension_cleanup_failed || snapshot_changed {
    /// `true` if the manifest snapshot or leadership changed before deletion;
    /// the caller retries the region next pass.
    pub snapshot_changed: bool,
                    snapshot_changed: false,
                    snapshot_changed: false,
        let mut deletable_files = self
        // The manifest snapshot is taken before the object listing, so an
        // ingestion (for example `/v1/sst/ingest`) can commit an SST while we
        // list. Recheck the snapshot once more without holding the manifest
        // lock across remote deletion. An empty candidate set takes neither the
        // lock nor the recheck.
        let snapshot_changed = !deletable_files.is_empty()
            && if let (Some(region), Some(snapshot)) = (&region, &manifest) {
                let manifest_guard = region.manifest_ctx.manifest_manager.read().await;
                manifest_guard.is_stopped()
                    || manifest_guard.manifest().manifest_version != snapshot.manifest_versi
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            // succeeds; retry it next pass instead.
            if extension_cleanup_failed {
        let deletable_files = self
        self.delete_files(region_id, &deletable_files).await?;

        debug!(
            "Successfully deleted {} unused files for region {}",
            deletable_files.len(),
            region_id
        );
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0c1bc8db` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
