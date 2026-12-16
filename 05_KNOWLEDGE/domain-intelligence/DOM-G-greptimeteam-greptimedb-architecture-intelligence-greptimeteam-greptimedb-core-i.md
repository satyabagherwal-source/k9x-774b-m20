# Domain G — Architecture Intelligence: Architecture Intelligence: GreptimeTeam/greptimedb Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "GreptimeTeam/greptimedb",
  "source_url": "https://github.com/GreptimeTeam/greptimedb",
  "source_version": "503451c4",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T13:19:45.279Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-greptimeteam-greptimedb",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb) (Revision: `503451c4`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T13:19:45.279Z`  
> **Learning ID**: `learn-github-greptimeteam-greptimedb`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from GreptimeTeam/greptimedb:

# Forensic Learning Record (Deep Inspection): GreptimeTeam/greptimedb

> **Canonical Artifact**: `07_PROJECT_LEARNING/greptimeteam-greptimedb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T13:19:43.556Z  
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
- **Issue #11304** (2026-12-16): **fix(sql): preserve WITH clauses when formatting SQL statements**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion  No prior issue  ## What's changed and what's your intention?  ### Problem  When a repartition request fails, the frontend logs the formatted statement without its `WITH` clause. Operators cannot tell which timeout or wait mode the caller requested. Index DDL and queries with TQL common table expressions also lose information during formatting.  ### Change  - Share the trailing `WITH` formatter between `ALTER TABLE` and `TRUNCATE TABLE`. Keep credential masking and omit empty clauses. - Reuse the JSON2 index formatters for `SET FULLTEXT INDEX` and `SET SKIPPING INDEX`. - Render TQL and SQL CTEs in one `WITH` clause. Quote non-numeric TQL timestamps and the lookback duration and preserve the original TQL expressions when displaying stored flows.  ### Behavior changes  | Case | Before | After | | --- | --- | --- | | Partition, repartition, split and merge | The failure log ends at the partition list | Explicit options appear as `WITH (timeout = '25m', wait = 'true')` | | Bloom fulltext and skipping indexes | Formatting drops the false positive rate and Bloom fulltext granularity. Skipping indexes use the invalid key `index_type` | The SQL uses `type` for skipping indexes and retains the configured parameters | | TQL CTEs | Statement output omits TQL definitions | Both SQL and TQL definitions appear under one `WITH` |  ### Storage format 

- **Issue #11303** (2026-12-16): **refactor(build): narrow DataFusion dependencies in shared crates**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion  Part of #11274.  ## What's changed and what's your intention?  ### Problem  `common-recordbatch`, `common-query`, and `table` wait for the full `datafusion` crate to compile. This also delays `store-api` and `common-meta`, even though they can build with DataFusion component crates.  ### Change  - Use component crates from the existing DataFusion revision in the three libraries. Keep the full crate for tests and the `common-query/testing` fixtures. - Move the S3 and OSS connection key checks to `object-store`. Keep their existing exports in `common-datasource` and call them directly from `table`. - Build the `current_timestamp` default expression with the DataFusion `now` factory. Compare it with the function registered in a default `SessionContext` in `test_collect_columns_defaults`.  ### Verification  - Nextest passed 580 tests across `common-recordbatch`, `common-query`, `table`, `object-store`, and `common-datasource`. Two subprocess helpers were skipped. Their parent tests passed. - Clippy passed for all targets in those five packages with `-D warnings`. Formatting, license headers, and `make check-udeps` passed. Both revisions report the same redundant `sqlparser` ignore entry. - `cargo check --locked -p cmd --bin greptime --all-features -j 10` passed. - The default and all-feature `greptime` builds retain the same sets of Cargo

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

### Incident Patch 1: `8f49d3b7` (2026-12-15)
**Commit Message**: fix(common-datasource): split PackedWriter locks around Upload::open (#11142)

* fix(common-datasource): split PackedWriter locks around Upload::open

Signed-off-by: Sisyphus <[REDACTED_EMAIL]>

* test(common-datasource): prevent packed writer regression test from hanging

Signed-off-by: Sisyphus <[REDACTED_EMAIL]>

---------

Signed-off-by: Sisyphus <[REDACTED_EMAIL]>

**File**: `src/cli/src/data/export_v2/coordinator.rs` (modified, +0/-1)
```diff
@@ -984,7 +984,6 @@ mod tests {
                 &crate::data::progress::NoopProgress,
                 &mut stats,
                 |_, _| async {
-                    let mut packed = packed.lock().await;
                     let result = packed.finish(&token).await;
                     if result.is_err() {
                         packed.abort().await.unwrap();
```

**File**: `src/common/datasource/src/packed_writer.rs` (modified, +191/-62)
```diff
@@ -28,8 +28,8 @@ use crate::packed_snapshot::{ObjectKind, PACK_INDEX_FILE, PackIndex, PackObject,
 pub const WRITE_BYTES: usize = 8 * 1024 * 1024;
 
 /// One request owns this sink. Finishers retain their encoder admission while
-/// waiting on the mutex, bounding both completed buffers and pending appends.
-pub type PackedWriterRef = Arc<Mutex<PackedWriter>>;
+/// waiting on the pack mutex, bounding both completed buffers and pending appends.
+pub type PackedWriterRef = Arc<PackedWriter>;
 
 #[derive(Clone, Copy)]
 struct UploadLimits {
@@ -182,66 +182,78 @@ impl Upload {
     }
 }
 
+struct PackState {
+    pack: Option<Upload>,
+    next_pack: usize,
+}
+
 /// Pack/index metadata is accounted separately from retained Arrow payloads.
 pub struct PackedWriter {
     store: ObjectStore,
     limits: UploadLimits,
-    pack: Option<Upload>,
-    index: PackIndex,
-    next_pack: usize,
+    /// When both locks are needed, [`Self::pack`] is always acquired before [`Self::index`].
+    pack: Mutex<PackState>,
+    index: Mutex<PackIndex>,
 }
 
 impl PackedWriter {
     pub fn new(store: ObjectStore) -> Result<PackedWriterRef> {
         let limits = UploadLimits::for_store(&store)?;
-        Ok(Arc::new(Mutex::new(Self {
+        Ok(Self::with_limits(store, limits))
+    }
+
+    fn with_limits(store: ObjectStore, limits: UploadLimits) -> PackedWriterRef {
+        Arc::new(Self {
             store,
             limits,
-            pack: None,
-            index: PackIndex {
+            pack: Mutex::new(PackState {
+                pack: None,
+                next_pack: 0,
+            }),
+            index: Mutex::new(PackIndex {
                 version: 1,
                 objects: vec![],
                 tables: vec![],
-            },
-            next_pack: 0,
-        })))
+            }),
+        })
     }
 
-    async fn close_pack(&mut self) -> Result<()> {
-        if let Some(pack) = &mut self.pack {
+    async fn close_pack(&self, state: &mut PackState) -> Result<()> {
+        if let Some(pack) = &mut state.pack {
             pack.close().await?;
-            self.index.objects.push(PackObject {
+            self.index.lock().await.objects.push(PackObject {
                 path: pack.path.clone(),
                 kind: ObjectKind::Pack,
                 length: pack.length,
             });
-            self.pack = None;
+            state.pack = None;
         }
         Ok(())
     }
 
     async fn append(
-        &mut self,
+        &self,
         name: String,
         bytes: Bytes,
         rows: u64,
         token: Option<&CancellationToken>,
     ) -> Result<()> {
+        let mut state = self.pack.lock().await;
         check_cancelled(token)?;
-        if self
+        if state
             .pack
             .as_ref()
             .is_some_and(|p| bytes.len() as u64 > self.limits.object.saturating_sub(p.length))
         {
-            self.close_pack().await?;
+            self.close_pack(&mut state).await?;
         }
         check_cancelled(token)?;
-        if self.pack.is_none() {
-            let path = format!("pack-{:06}.bin", self.next_pack);
-            self.next_pack += 1;
-            self.pack = Some(Upload::open(&self.store, path, self.limits).await?);
+        if state.pack.is_none() {
+            let path = format!("pack-{:06}.bin", state.next_pack);
+            state.next_pack += 1;
+            state.pack = Some(Upload::open(&self.store, path, self.limits).await?);
         }
-        let pack = self.pack.as_mut().ok_or_else(|| {
+        let pack = state.pack.as_mut().ok_or_else(|| {
             error::InvalidPackedSnapshotSnafu {
                 reason: "missing pack writer",
             }
@@ -256,27 +268,32 @@ impl PackedWriter {
         };
         pack.write(bytes).await?;
         check_cancelled(token)?;
-        self.index.tables.push(table);
+        self.index.lock().await.tables.push(table);
         Ok(())
     }
 
     /// Publish the index only after every data object has closed successfully.
-    pub async fn finish(&mut self, token: &CancellationToken) -> Result<Vec<String>> {
+    pub async fn finish(&self, token: &CancellationToken) -> Result<Vec<String>> {
         check_cancelled(Some(token))?;
-        self.close_pack().await?;
+        {
+            let mut state = self.pack.lock().await;
+            check_cancelled(Some(token))?;
+            self.close_pack(&mut state).await?;
+        }
+        let mut index = self.index.lock().await;
         check_cancelled(Some(token))?;
-        self.index
+        index
             .tables
             .sort_unstable_by(|a, b| a.table_name.cmp(&b.table_name));
-        self.index.validate()?;
+        index.validate()?;
         let mut upload = Upload::open(&self.store, PACK_INDEX_FILE.into(), self.limits).await?;
         let result = async {
             upload
                 .write(Bytes::from_static(b"{\"version\":1,\"objects\":"))
                 .await?;
-            up
```

**File**: `src/operator/src/statement/export_database.rs` (modified, +0/-1)
```diff
@@ -281,7 +281,6 @@ impl StatementExecutor {
         })
         .await;
         if let Some(packed) = packed {
-            let mut packed = packed.lock().await;
             let result = match rows {
                 Ok(rows) => packed
                     .finish(cancellation)
```

**File**: `src/operator/src/statement/export_logical_tables/tests.rs` (modified, +3/-8)
```diff
@@ -360,7 +360,7 @@ async fn packed_destination_reuses_backend_with_local_access_disabled() {
     .unwrap();
     assert_eq!(summary.rows, 1);
     assert_eq!(summary.files, 3);
-    packed.lock().await.finish(&token).await.unwrap();
+    packed.finish(&token).await.unwrap();
     let index: PackIndex =
         serde_json::from_slice(&store.read(PACK_INDEX_FILE).await.unwrap().to_bytes()).unwrap();
     index
@@ -689,12 +689,7 @@ async fn supported_metric_types_parquet_roundtrip() {
                 .unwrap();
                 assert_eq!(summary.rows, 2);
                 let batches = if let Some(writer) = writer {
-                    writer
-                        .lock()
-                        .await
-                        .finish(&CancellationToken::new())
-                        .await
-                        .unwrap();
+                    writer.finish(&CancellationToken::new()).await.unwrap();
                     let index: PackIndex = serde_json::from_slice(
                         &store.read(PACK_INDEX_FILE).await.unwrap().to_bytes(),
                     )
@@ -898,7 +893,7 @@ async fn cancellation_drains_storage_and_preserves_committed_files() {
             Err(error::Error::LogicalTableExportCancelled { .. })
         ));
         if let Some(packed) = &packed {
-            packed.lock().await.abort().await.unwrap();
+            packed.abort().await.unwrap();
             assert!(!store.exists("pack-000000.bin").await.unwrap());
             assert!(!store.exists("pack-index.json").await.unwrap());
         }
```

---

### Incident Patch 2: `0e6dfe1f` (2026-12-15)
**Commit Message**: fix: return an error for invalid decimal types in gRPC column types (#10951)

* test: cover invalid decimals in gRPC column type conversion

Signed-off-by: dayan02dev <[REDACTED_EMAIL]>

* fix: convert gRPC column types to ConcreteDataType with TryFrom

Replace From<ColumnDataTypeWrapper> for ConcreteDataType with TryFrom so an out-of-range decimal precision or scale, including inside list, struct, dictionary and JSON native types and in modify column type, returns InvalidDecimalType instead of panicking. Callers use try_into() with their existing error context.

Signed-off-by: dayan02dev <[REDACTED_EMAIL]>

* test: cover invalid nested decimals in gRPC value decoding

Signed-off-by: dayan02dev <[REDACTED_EMAIL]>

* fix: return an error from pb_value_to_value_ref for invalid type extensions

Decimal, list and struct values with an invalid or missing type extension now return an error instead of panicking. Frontend, flow, partition and metric-engine callers propagate it; mito2 WriteRequest::new decodes list and struct values once so KeyValues only reads validated rows.

Signed-off-by: dayan02dev <[REDACTED_EMAIL]>

* test: cover a sparse put with an invalid decimal type

A sparse-hi

**File**: `src/api/src/error.rs` (modified, +27/-2)
```diff
@@ -89,20 +89,45 @@ pub enum Error {
         #[snafu(implicit)]
         location: Location,
     },
+
+    #[snafu(display("Invalid decimal precision {} or scale {}", precision, scale))]
+    InvalidDecimalType {
+        precision: i32,
+        scale: i32,
+        #[snafu(implicit)]
+        location: Location,
+    },
+
+    #[snafu(display("Invalid native JSON type: {source}"))]
+    InvalidJsonNativeType {
+        #[snafu(implicit)]
+        location: Location,
+        source: datatypes::error::Error,
+    },
+
+    #[snafu(display("Missing type extension for {} value", value_type))]
+    MissingTypeExtension {
+        value_type: &'static str,
+        #[snafu(implicit)]
+        location: Location,
+    },
 }
 
 impl ErrorExt for Error {
     fn status_code(&self) -> StatusCode {
         match self {
             Error::UnknownColumnDataType { .. }
             | Error::InvalidTimeUnit { .. }
-            | Error::InconsistentTimeUnit { .. } => StatusCode::InvalidArguments,
+            | Error::InconsistentTimeUnit { .. }
+            | Error::InvalidDecimalType { .. }
+            | Error::MissingTypeExtension { .. } => StatusCode::InvalidArguments,
             Error::IntoColumnDataType { .. } | Error::SerializeJson { .. } => {
                 StatusCode::Unexpected
             }
             Error::ConvertColumnDefaultConstraint { source, .. }
             | Error::InvalidColumnDefaultConstraint { source, .. }
-            | Error::InvalidColumnCompression { source, .. } => source.status_code(),
+            | Error::InvalidColumnCompression { source, .. }
+            | Error::InvalidJsonNativeType { source, .. } => source.status_code(),
         }
     }
 
```

**File**: `src/api/src/helper.rs` (modified, +195/-64)
```diff
@@ -24,7 +24,8 @@ use datatypes::json::value::{JsonNumber, JsonValue, JsonValueRef, JsonVariant, J
 use datatypes::prelude::{ConcreteDataType, ValueRef};
 use datatypes::types::json_type::JsonNativeType;
 use datatypes::types::{
-    IntervalType, JsonFormat, JsonType, StructField, StructType, TimeType, TimestampType,
+    Decimal128Type, IntervalType, JsonFormat, JsonType, StructField, StructType, TimeType,
+    TimestampType,
 };
 use datatypes::value::{ListValueRef, OrderedF32, OrderedF64, StructValueRef, Value};
 use datatypes::vectors::VectorRef;
@@ -109,9 +110,11 @@ pub fn timestamp_datatype(unit: TimeUnit) -> ColumnDataType {
     }
 }
 
-impl From<ColumnDataTypeWrapper> for ConcreteDataType {
-    fn from(datatype_wrapper: ColumnDataTypeWrapper) -> Self {
-        match datatype_wrapper.datatype {
+impl TryFrom<ColumnDataTypeWrapper> for ConcreteDataType {
+    type Error = error::Error;
+
+    fn try_from(datatype_wrapper: ColumnDataTypeWrapper) -> Result<Self> {
+        Ok(match datatype_wrapper.datatype {
             ColumnDataType::Boolean => ConcreteDataType::boolean_datatype(),
             ColumnDataType::Int8 => ConcreteDataType::int8_datatype(),
             ColumnDataType::Int16 => ConcreteDataType::int16_datatype(),
@@ -150,9 +153,10 @@ impl From<ColumnDataTypeWrapper> for ConcreteDataType {
                             datatype: type_ext.datatype(),
                             datatype_ext: type_ext.datatype_extension.clone().map(|d| *d),
                         };
-                        ConcreteDataType::json2(JsonNativeType::from(&ConcreteDataType::from(
-                            inner_type,
-                        )))
+                        let inner_type = ConcreteDataType::try_from(inner_type)?;
+                        let native_type = JsonNativeType::try_from(&inner_type)
+                            .context(error::InvalidJsonNativeTypeSnafu)?;
+                        ConcreteDataType::json2(native_type)
                     }
                     None => ConcreteDataType::Json(JsonType::null()),
                     _ => {
@@ -189,7 +193,13 @@ impl From<ColumnDataTypeWrapper> for ConcreteDataType {
                     .as_ref()
                     .and_then(|datatype_ext| datatype_ext.type_ext.as_ref())
                 {
-                    ConcreteDataType::decimal128_datatype(d.precision as u8, d.scale as i8)
+                    let decimal = Decimal128Type::try_new(d.precision, d.scale).context(
+                        error::InvalidDecimalTypeSnafu {
+                            precision: d.precision,
+                            scale: d.scale,
+                        },
+                    )?;
+                    ConcreteDataType::Decimal128(decimal)
                 } else {
                     ConcreteDataType::decimal128_default_datatype()
                 }
@@ -215,7 +225,8 @@ impl From<ColumnDataTypeWrapper> for ConcreteDataType {
                         datatype: d.datatype(),
                         datatype_ext: d.datatype_extension.clone().map(|d| *d),
                     };
-                    ConcreteDataType::list_datatype(Arc::new(item_type.into()))
+                    let item_type = ConcreteDataType::try_from(item_type)?;
+                    ConcreteDataType::list_datatype(Arc::new(item_type))
                 } else {
                     // invalid state: type extension not found
                     ConcreteDataType::null_datatype()
@@ -235,9 +246,10 @@ impl From<ColumnDataTypeWrapper> for ConcreteDataType {
                                 datatype: f.datatype(),
                                 datatype_ext: f.datatype_extension.clone(),
                             };
-                            StructField::new(f.name.clone(), field_type.into(), true)
+                            let field_type = ConcreteDataType::try_from(field_type)?;
+                            Ok(StructField::new(f.name.clone(), field_type, true))
                         })
-                        .collect::<Vec<_>>();
+                        .collect::<Result<Vec<_>>>()?;
                     ConcreteDataType::struct_datatype(StructType::new(Arc::new(fields)))
                 } else {
                     // invalid state: type extension not found
@@ -258,13 +270,16 @@ impl From<ColumnDataTypeWrapper> for ConcreteDataType {
                         datatype: d.value_datatype(),
                         datatype_ext: d.value_datatype_extension.clone().map(|ext| *ext),
                     };
-                    ConcreteDataType::dictionary_datatype(key_type.into(), value_type.into())
+                    ConcreteDataType::dictionary_datatype(
+                        ConcreteDataType::try_from(key_type)?,
+                        ConcreteDataType::try_from(value_type)?,
+                    )
                 } else {
                     // invalid state: type extension not found
                     ConcreteDataType::null_datatype()
        
```

**File**: `src/api/src/v1/column_def.rs` (modified, +3/-2)
```diff
@@ -59,7 +59,8 @@ pub fn try_as_column_schema(column_def: &ColumnDef) -> Result<ColumnSchema> {
     let data_type = ColumnDataTypeWrapper::try_new(
         column_def.data_type,
         column_def.datatype_extension.clone(),
-    )?;
+    )?
+    .try_into()?;
 
     let constraint = if column_def.default_constraint.is_empty() {
         None
@@ -77,7 +78,7 @@ pub fn try_as_column_schema(column_def: &ColumnDef) -> Result<ColumnSchema> {
     if !column_def.comment.is_empty() {
         metadata.insert(COMMENT_KEY.to_string(), column_def.comment.clone());
     }
-    let schema = ColumnSchema::new(&column_def.name, data_type.into(), column_def.is_nullable)
+    let schema = ColumnSchema::new(&column_def.name, data_type, column_def.is_nullable)
         .with_metadata(metadata);
     schema
         .compression_options()
```

**File**: `src/common/grpc-expr/src/alter.rs` (modified, +54/-7)
```diff
@@ -67,10 +67,14 @@ fn json_settings_from_proto(settings: api::v1::JsonSettings) -> Result<JsonSetti
         .type_hints
         .into_iter()
         .map(|hint| {
-            let data_type = ConcreteDataType::from(
-                ColumnDataTypeWrapper::try_new(hint.data_type, hint.datatype_extension)
-                    .context(error::ColumnDataTypeSnafu)?,
-            );
+            let data_type = ColumnDataTypeWrapper::try_new(hint.data_type, hint.datatype_extension)
+                .and_then(ConcreteDataType::try_from)
+                .map_err(|err| {
+                    InvalidJsonSettingsSnafu {
+                        err: err.to_string(),
+                    }
+                    .build()
+                })?;
 
             Ok(JsonTypeHint {
                 path: hint.path,
@@ -239,9 +243,13 @@ pub fn alter_expr_to_request(
             let modify_column_type_requests = modify_column_types
                 .into_iter()
                 .map(|cct| {
-                    let target_type =
-                        ColumnDataTypeWrapper::new(cct.target_type(), cct.target_type_extension)
-                            .into();
+                    let target_type = ConcreteDataType::try_from(ColumnDataTypeWrapper::new(
+                        cct.target_type(),
+                        cct.target_type_extension,
+                    ))
+                    .context(InvalidColumnDefSnafu {
+                        column: &cct.column_name,
+                    })?;
 
                     Ok(ModifyColumnTypeRequest {
                         column_name: cct.column_name,
@@ -450,6 +458,8 @@ mod tests {
         AddColumn, AddColumns, ColumnDataType, ColumnDef, DropColumn, ModifyColumnType,
         Option as PbOption, SemanticType, SetTableOptions, UnsetTableOptions,
     };
+    use common_error::ext::ErrorExt;
+    use common_error::status_code::StatusCode;
     use datatypes::prelude::ConcreteDataType;
     use table::requests::REPARTITION_COLUMN_HINT_KEY;
 
@@ -474,6 +484,22 @@ mod tests {
         }
     }
 
+    #[test]
+    fn test_json_settings_invalid_decimal_type_hint() {
+        let (_, decimal_extension) = ColumnDataTypeWrapper::decimal128_datatype(65, 30).to_parts();
+        let err = json_settings_from_proto(api::v1::JsonSettings {
+            type_hints: vec![api::v1::JsonTypeHint {
+                path: vec!["latency".into()],
+                data_type: ColumnDataType::Decimal128 as i32,
+                datatype_extension: decimal_extension,
+                ..Default::default()
+            }],
+            max_auto_expanded_paths: Some(0),
+        })
+        .unwrap_err();
+        assert_eq!(StatusCode::InvalidArguments, err.status_code(), "{err:?}");
+    }
+
     #[test]
     fn test_json_settings_skipping_options_from_proto() {
         for (granularity, rate, index_type, valid) in [
@@ -707,6 +733,27 @@ mod tests {
         );
     }
 
+    #[test]
+    fn test_modify_column_type_invalid_decimal_expr() {
+        let (_, decimal_extension) = ColumnDataTypeWrapper::decimal128_datatype(65, 30).to_parts();
+        let expr = AlterTableExpr {
+            catalog_name: "test_catalog".to_string(),
+            schema_name: "test_schema".to_string(),
+            table_name: "monitor".to_string(),
+
+            kind: Some(Kind::ModifyColumnTypes(ModifyColumnTypes {
+                modify_column_types: vec![ModifyColumnType {
+                    column_name: "mem_usage".to_string(),
+                    target_type: ColumnDataType::Decimal128 as i32,
+                    target_type_extension: decimal_extension,
+                }],
+            })),
+        };
+
+        let err = alter_expr_to_request(1, expr, None).unwrap_err();
+        assert_eq!(StatusCode::InvalidArguments, err.status_code(), "{err:?}");
+    }
+
     #[test]
     fn test_drop_column_expr() {
         let expr = AlterTableExpr {
```

**File**: `src/common/grpc-expr/src/util.rs` (modified, +28/-19)
```diff
@@ -266,14 +266,11 @@ mod tests {
         datatype: i32,
         nullable: bool,
     ) -> error::Result<ColumnSchema> {
-        let datatype_wrapper =
-            ColumnDataTypeWrapper::try_new(datatype, None).context(ColumnDataTypeSnafu)?;
+        let data_type = ColumnDataTypeWrapper::try_new(datatype, None)
+            .and_then(ConcreteDataType::try_from)
+            .context(ColumnDataTypeSnafu)?;
 
-        Ok(ColumnSchema::new(
-            column_name,
-            datatype_wrapper.into(),
-            nullable,
-        ))
+        Ok(ColumnSchema::new(column_name, data_type, nullable))
     }
 
     fn build_create_expr_from_insertion(
@@ -346,7 +343,7 @@ mod tests {
 
         assert_eq!(
             ConcreteDataType::string_datatype(),
-            ConcreteDataType::from(
+            ConcreteDataType::try_from(
                 ColumnDataTypeWrapper::try_new(
                     column_defs
                         .iter()
@@ -357,11 +354,12 @@ mod tests {
                 )
                 .unwrap()
             )
+            .unwrap()
         );
 
         assert_eq!(
             ConcreteDataType::float64_datatype(),
-            ConcreteDataType::from(
+            ConcreteDataType::try_from(
                 ColumnDataTypeWrapper::try_new(
                     column_defs
                         .iter()
@@ -372,11 +370,12 @@ mod tests {
                 )
                 .unwrap()
             )
+            .unwrap()
         );
 
         assert_eq!(
             ConcreteDataType::float64_datatype(),
-            ConcreteDataType::from(
+            ConcreteDataType::try_from(
                 ColumnDataTypeWrapper::try_new(
                     column_defs
                         .iter()
@@ -387,11 +386,12 @@ mod tests {
                 )
                 .unwrap()
             )
+            .unwrap()
         );
 
         assert_eq!(
             ConcreteDataType::time_datatype(TimeUnit::Millisecond),
-            ConcreteDataType::from(
+            ConcreteDataType::try_from(
                 ColumnDataTypeWrapper::try_new(
                     column_defs
                         .iter()
@@ -402,11 +402,12 @@ mod tests {
                 )
                 .unwrap()
             )
+            .unwrap()
         );
 
         assert_eq!(
             ConcreteDataType::interval_datatype(IntervalUnit::MonthDayNano),
-            ConcreteDataType::from(
+            ConcreteDataType::try_from(
                 ColumnDataTypeWrapper::try_new(
                     column_defs
                         .iter()
@@ -417,11 +418,12 @@ mod tests {
                 )
                 .unwrap()
             )
+            .unwrap()
         );
 
         assert_eq!(
             ConcreteDataType::timestamp_millisecond_datatype(),
-            ConcreteDataType::from(
+            ConcreteDataType::try_from(
                 ColumnDataTypeWrapper::try_new(
                     column_defs
                         .iter()
@@ -432,18 +434,20 @@ mod tests {
                 )
                 .unwrap()
             )
+            .unwrap()
         );
 
         let decimal_column = column_defs.iter().find(|c| c.name == "decimals").unwrap();
         assert_eq!(
             ConcreteDataType::decimal128_datatype(38, 10),
-            ConcreteDataType::from(
+            ConcreteDataType::try_from(
                 ColumnDataTypeWrapper::try_new(
                     decimal_column.data_type,
                     decimal_column.datatype_extension.clone(),
                 )
                 .unwrap()
             )
+            .unwrap()
         );
     }
 
@@ -475,59 +479,63 @@ mod tests {
         let host_column = &add_columns.add_columns[0];
         assert_eq!(
             ConcreteDataType::string_datatype(),
-            ConcreteDataType::from(
+            ConcreteDataType::try_from(
                 ColumnDataTypeWrapper::try_new(
                     host_column.column_def.as_ref().unwrap().data_type,
                     None
                 )
                 .unwrap()
             )
+            .unwrap()
         );
         assert!(host_column.add_if_not_exists);
 
         let memory_column = &add_columns.add_columns[1];
         assert_eq!(
             ConcreteDataType::float64_datatype(),
-            ConcreteDataType::from(
+            ConcreteDataType::try_from(
                 ColumnDataTypeWrapper::try_new(
                     memory_column.column_def.as_ref().unwrap().data_type,
                     None
                 )
                 .unwrap()
             )
+            .unwrap()
         );
         assert!(host_column.add_if_not_exists);
 
         let time_column = &add_columns.add_columns[2];
         assert_eq!(
             ConcreteDataType::time_datatype(TimeUnit::Millisecond),
-            ConcreteDataType::from(
+            ConcreteDataType::try_from(
                 ColumnDataTypeWrapper::try_new(
                     time_column.colum
```

**File**: `src/common/query/src/native_histogram.rs` (modified, +9/-6)
```diff
@@ -158,12 +158,15 @@ pub mod testing {
         let rows = values
             .iter()
             .map(|value_data| {
-                datatypes::value::Value::from(pb_value_to_value_ref(
-                    &Value {
-                        value_data: value_data.clone(),
-                    },
-                    schema.datatype_extension.as_ref(),
-                ))
+                datatypes::value::Value::from(
+                    pb_value_to_value_ref(
+                        &Value {
+                            value_data: value_data.clone(),
+                        },
+                        schema.datatype_extension.as_ref(),
+                    )
+                    .unwrap(),
+                )
             })
             .collect::<Vec<_>>();
         Helper::try_from_row_into_vector(&rows, native_histogram_value_type())
```

**File**: `src/datatypes/src/error.rs` (modified, +8/-0)
```diff
@@ -343,6 +343,13 @@ pub enum Error {
         location: Location,
     },
 
+    #[snafu(display("Type {data_type} can't be held by a native JSON type"))]
+    UnsupportedJsonNativeType {
+        data_type: ConcreteDataType,
+        #[snafu(implicit)]
+        location: Location,
+    },
+
     #[snafu(display("Invalid series: {reason}"))]
     InvalidSeries {
         reason: String,
@@ -379,6 +386,7 @@ impl ErrorExt for Error {
             | InvalidJson { .. }
             | InvalidJson2Layout { .. }
             | InvalidJson2Settings { .. }
+            | UnsupportedJsonNativeType { .. }
             | InvalidJsonb { .. }
             | InvalidVector { .. }
             | InvalidFulltextOption { .. }
```

**File**: `src/datatypes/src/json.rs` (modified, +13/-1)
```diff
@@ -102,6 +102,18 @@ pub struct JsonTypeHint {
     pub fulltext_index: Option<FulltextOptions>,
 }
 
+impl JsonTypeHint {
+    /// Returns the hint's data type as a native JSON type.
+    ///
+    /// # Panics
+    /// Panics for a data type that [`JsonSettings::try_new`] rejects; the hints of a
+    /// [`JsonSettings`] always convert.
+    pub fn native_type(&self) -> JsonNativeType {
+        JsonNativeType::try_from(&self.data_type)
+            .expect("JsonSettings::try_new only accepts scalar type hints")
+    }
+}
+
 /// Specifies how encoding handles a value that does not match its JSON2 type hint.
 #[derive(Debug, Clone, Copy, PartialEq, Eq)]
 pub enum TypeHintMismatchPolicy {
@@ -274,7 +286,7 @@ fn validate_type_hints(type_hints: &[JsonTypeHint]) -> Result<()> {
             | ConcreteDataType::UInt64(_)
             | ConcreteDataType::Int64(_)
             | ConcreteDataType::Float64(_)
-            | ConcreteDataType::String(_) => (&hint.data_type).into(),
+            | ConcreteDataType::String(_) => hint.native_type(),
             data_type => {
                 return InvalidJson2SettingsSnafu {
                     reason: format!("unsupported JSON2 type hint data type: {data_type}"),
```

---

### Incident Patch 3: `f9a49e56` (2026-12-15)
**Commit Message**: fix(promql): order equal instant values by label set (#11194)

* fix(promql): order nonzero instant value ties by label set

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* refactor(promql): compare borrowed labels and reserve tie sorting scratch

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* test(promql): reproduce excess sort reservations without ties

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* fix(promql): sort equal values in place without extra reservations

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* fix(promql): order zero and signed-zero instant ties by label

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* refactor(promql): compare instant ties with ordered label iterators

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* refactor(promql): keep grouping label collection unchanged

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* test(promql): expect Host before __name__ in rendered labels

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* refactor(promql): elide label iterator lifetimes

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* fix(promql): order NaN ties independently of arrival order

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* docs(promql): state the label iterator precon

**File**: `src/promql/src/select.rs` (modified, +34/-1)
```diff
@@ -501,6 +501,7 @@ pub fn sort_instant(
             go_sort::sort_by(&mut keyed, |(a, _), (b, _)| {
                 b.is_nan() || if descending { b < a } else { b > a }
             });
+            order_equal_runs(&mut keyed);
             Ok(keyed.into_iter().map(|(_, item)| item).collect())
         }
         SortOrder::ByLabel(labels) | SortOrder::ByLabelDesc(labels) => {
@@ -528,6 +529,23 @@ pub fn sort_instant(
     }
 }
 
+/// Orders each run of equal values by the full label set: both zero signs form one run, and NaNs
+/// form one too, ordered descending by label in both sort directions. Prometheus leaves a tie to
+/// the storage order; the label order keeps the result from changing with the order its series
+/// arrived in.
+fn order_equal_runs(keyed: &mut [(f64, Series)]) {
+    for run in keyed.chunk_by_mut(|(a, _), (b, _)| (a.is_nan() && b.is_nan()) || a == b) {
+        let descending = run[0].0.is_nan();
+        run.sort_unstable_by(|(_, a), (_, b)| {
+            if descending {
+                compare_labels(&b.metric, &a.metric)
+            } else {
+                compare_labels(&a.metric, &b.metric)
+            }
+        });
+    }
+}
+
 /// `series` without its histogram samples, `None` when nothing else is left. One field, as `sort`
 /// reads.
 fn float_samples(schema: &SeriesSchema, series: Series) -> Result<Option<Series>> {
@@ -659,7 +677,22 @@ fn labels_with_name(metric: &SeriesLabels) -> Vec<(Arc<str>, Arc<str>)> {
 
 /// Prometheus `labels.Compare`: label pairs in name order, then the shorter set first.
 fn compare_labels(a: &SeriesLabels, b: &SeriesLabels) -> Ordering {
-    labels_with_name(a).cmp(&labels_with_name(b))
+    labels_in_name_order(a).cmp(labels_in_name_order(b))
+}
+
+/// `SeriesLabels::tags` is sorted by name and excludes `__name__`.
+fn labels_in_name_order(metric: &SeriesLabels) -> impl Iterator<Item = (&str, &str)> {
+    let tags = metric.tags();
+    let at = tags.partition_point(|tag| tag.name.as_ref() < "__name__");
+    tags[..at]
+        .iter()
+        .map(|tag| (tag.name.as_ref(), tag.value.as_ref()))
+        .chain(metric.name().map(|name| ("__name__", name)))
+        .chain(
+            tags[at..]
+                .iter()
+                .map(|tag| (tag.name.as_ref(), tag.value.as_ref())),
+        )
 }
 
 /// `github.com/facette/natsort.Compare`, which `sort_by_label` uses: digit runs compare as
```

**File**: `src/promql/src/select/tests.rs` (modified, +99/-4)
```diff
@@ -968,11 +968,13 @@ fn sorts_instant_results_like_prometheus() {
     let descending = sort_instant(&SortOrder::Desc, &schema, series).unwrap();
     assert_eq!(rendered(&descending), ["host=a", "host=c", "host=b"]);
 
-    // Go compares with `<`, so the zeros tie and keep their order, and `Less` holds for every
-    // NaN on its left, so NaNs come out reversed.
-    let (schema, series) = instant(&[("host=a", Some(0.0)), ("host=b", Some(-0.0))]);
-    let ascending = sort_instant(&SortOrder::Asc, &schema, series).unwrap();
+    // Go compares with `<`, so a zero ties with its negative and the label set decides, and NaN
+    // ranks last for both directions.
+    let (schema, series) = instant(&[("host=b", Some(-0.0)), ("host=a", Some(0.0))]);
+    let ascending = sort_instant(&SortOrder::Asc, &schema, series.clone()).unwrap();
     assert_eq!(rendered(&ascending), ["host=a", "host=b"]);
+    let descending = sort_instant(&SortOrder::Desc, &schema, series).unwrap();
+    assert_eq!(rendered(&descending), ["host=a", "host=b"]);
     let (schema, series) = instant(&[
         ("host=a", Some(f64::NAN)),
         ("host=b", Some(1.0)),
@@ -1029,6 +1031,99 @@ fn sort_by_label_accepts_inconsistent_natural_order() {
     }
 }
 
+/// NaNs form one run after the numbers in both directions and follow descending label order, so
+/// their arrival order does not change the result.
+#[test]
+fn sort_orders_nan_runs_by_descending_labels_whatever_the_input_order() {
+    let values: Vec<(&str, Option<f64>)> = vec![
+        ("host=a", Some(f64::NAN)),
+        ("host=b", Some(2.0)),
+        ("host=c", Some(f64::NAN)),
+        ("host=d", Some(-0.0)),
+        ("host=e", Some(0.0)),
+        ("host=f", Some(f64::NAN)),
+        ("host=g", Some(1.0)),
+    ];
+    let mut reversed = values.clone();
+    reversed.reverse();
+
+    for (order, expected) in [
+        (
+            SortOrder::Asc,
+            vec![
+                "host=d", "host=e", "host=g", "host=b", "host=f", "host=c", "host=a",
+            ],
+        ),
+        (
+            SortOrder::Desc,
+            vec![
+                "host=b", "host=g", "host=d", "host=e", "host=f", "host=c", "host=a",
+            ],
+        ),
+    ] {
+        let (schema, series) = instant(&values);
+        let forward = sort_instant(&order, &schema, series).unwrap();
+        let (schema, series) = instant(&reversed);
+        let backward = sort_instant(&order, &schema, series).unwrap();
+
+        assert_eq!(rendered(&forward), expected, "{order:?}");
+        assert_eq!(rendered(&backward), expected, "{order:?}");
+    }
+}
+
+/// Only the ties move: the distinct values keep their ranks, and each run of equal values comes out
+/// in label order rather than in the order its members arrived in.
+#[test]
+fn sort_breaks_only_the_ties_between_equal_values() {
+    let (schema, series) = instant(&[
+        ("host=d", Some(2.0)),
+        ("host=b", Some(3.0)),
+        ("host=c", Some(2.0)),
+        ("host=a", Some(3.0)),
+        ("host=f", Some(1.0)),
+    ]);
+    let ascending = sort_instant(&SortOrder::Asc, &schema, series.clone()).unwrap();
+    assert_eq!(
+        rendered(&ascending),
+        ["host=f", "host=c", "host=d", "host=a", "host=b"]
+    );
+    let descending = sort_instant(&SortOrder::Desc, &schema, series).unwrap();
+    assert_eq!(
+        rendered(&descending),
+        ["host=a", "host=b", "host=c", "host=d", "host=f"]
+    );
+}
+
+/// A tie is decided by the whole label set `labels.Compare` reads, `__name__` included and the
+/// shorter set first, not by whichever label happens to differ.
+#[test]
+fn sort_breaks_ties_by_the_full_label_set() {
+    let (schema, series) = instant(&[
+        ("host=a,job=y", Some(1.0)),
+        ("host=b", Some(1.0)),
+        ("host=a,job=x", Some(1.0)),
+        ("__name__=n,host=a", Some(1.0)),
+        ("__name__=m,host=a", Some(1.0)),
+        ("__name__=m,Host=a", Some(1.0)),
+        ("Host=b", Some(1.0)),
+        ("host=a", Some(1.0)),
+    ]);
+    let ascending = sort_instant(&SortOrder::Asc, &schema, series).unwrap();
+    assert_eq!(
+        rendered(&ascending),
+        [
+            "Host=a,__name__=m",
+            "Host=b",
+            "__name__=m,host=a",
+            "__name__=n,host=a",
+            "host=a",
+            "host=a,job=x",
+            "host=a,job=y",
+            "host=b",
+        ]
+    );
+}
+
 #[test]
 fn natural_order_follows_natsort() {
     assert!(natural_less("a", "a1"));
```

#### Recent Merged Pull Requests:
- **PR #11304** (2026-12-16): fix(sql): preserve WITH clauses when formatting SQL statements (@WenyXu)
- **PR #11303** (2026-12-16): refactor(build): narrow DataFusion dependencies in shared crates (@WenyXu)
- **PR #11298** (2026-12-16): refactor(meta-client): decouple plugin traits from common-options (@WenyXu)
- **PR #11297** (2026-12-16): feat(mito2): gate SST preloading on ingest with an environment variable (@paomian)
- **PR #11296** (2026-12-16): test(log-store): drop redundant object store WAL tests and fix a flaky one (@fengjiachun)
- **PR #11288** (2026-12-16): refactor(servers): decouple logical table writes from metric-engine (@WenyXu)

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
