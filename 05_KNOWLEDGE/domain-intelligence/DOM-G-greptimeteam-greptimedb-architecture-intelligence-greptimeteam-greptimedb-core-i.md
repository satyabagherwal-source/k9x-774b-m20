# Domain G — Architecture Intelligence: Architecture Intelligence: GreptimeTeam/greptimedb Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "GreptimeTeam/greptimedb",
  "source_url": "https://github.com/GreptimeTeam/greptimedb",
  "source_version": "de06ec1f",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T02:03:41.549Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-greptimeteam-greptimedb",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb) (Revision: `de06ec1f`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T02:03:41.549Z`  
> **Learning ID**: `learn-github-greptimeteam-greptimedb`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from GreptimeTeam/greptimedb:

# Forensic Learning Record (Deep Inspection): GreptimeTeam/greptimedb

> **Canonical Artifact**: `07_PROJECT_LEARNING/greptimeteam-greptimedb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-19T02:03:39.527Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GreptimeTeam/greptimedb`
- **Description**: The open-source observability database. One columnar engine for metrics, logs, and traces, on object storage.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6904 stars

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
- **Issue #11403** (2026-12-18): **chore(ci): update compatibility versions**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Refer to a related PR or issue link (optional)  Automated after a stable release or the daily fallback.  ## What's changed and what's your intention?  Updates `tests/compatibility/ci.toml` from checked-out `main` tags that have published release assets. The PR window keeps the latest patch of the two most recent stable minor lines; exact `=vX.Y.Z` case anchors are validated nightly instead of being added to the PR window.  ## PR Checklist  - [ ] I have written the necessary rustdoc comments. - [ ] I have added the necessary unit tests and integration tests. - [ ] This PR requires documentation updates. - [x] API changes are backward compatible. - [x] Schema or data changes are backward compatible.

- **Issue #11402** (2026-12-18): **feat: update dashboard to v0.14.10**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Refer to a related PR or issue link (optional)  ## What's changed and what's your intention?  AS TITLE  https://github.com/GreptimeTeam/dashboard/releases/tag/v0.14.10  ## Checklist  - [ ]  I have written the necessary rustdoc comments. - [ ]  I have added the necessary unit tests and integration tests. - [x]  This PR does not require documentation updates.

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

### Incident Patch 1: `02e91e2a` (2026-12-18)
**Commit Message**: fix: keep a WAL for the metadata of metric tables created with skip_wal (#11307)

* test: cover metadata WAL of metric physical tables created with skip_wal

Signed-off-by: jeremyhi <[REDACTED_EMAIL]>

* fix: keep a WAL for the metadata of metric tables created with skip_wal

A metric physical table created with `skip_wal` got the Noop WAL provider,
which its metadata region shares. A crash lost the logical tables whose
metadata was not flushed yet, though their creation was acknowledged.

- Allocate a real WAL for metric physical tables. The data region still
  skips it through its own `skip_wal` option.
- Advance `topic_latest_entry_id` when a region has no unflushed WAL entry,
  so a region that only gets rows without the WAL doesn't block pruning.
- Flush the metadata region when closing a table whose data region skips
  the WAL, as the close flushes the rows.

Signed-off-by: jeremyhi <[REDACTED_EMAIL]>

* test(metric-engine): cover the closes that need the metadata flush

- A failed metadata flush still fails a close that requests it, and one
  whose metadata region has no WAL.
- The docs of `topic_latest_entry_id` say which WAL entries a replay
  doesn't need.

Signed-off-by:

**File**: `src/common/meta/src/ddl/table_meta.rs` (modified, +74/-3)
```diff
@@ -16,6 +16,7 @@ use std::sync::Arc;
 
 use common_telemetry::{debug, info};
 use snafu::ensure;
+use store_api::metric_engine_consts::is_metric_engine;
 use store_api::storage::{RegionNumber, TableId};
 
 use crate::ddl::TableMetadata;
@@ -157,9 +158,12 @@ impl TableMetadataAllocator {
             .iter()
             .map(|route| route.region.id.region_number())
             .collect::<Vec<_>>();
-        let region_wal_options = self
-            .create_wal_options(&region_numbers, task.table_info.meta.options.skip_wal)
-            .await?;
+        // A metric physical table always gets a WAL, as its metadata region writes to it. The data
+        // region still skips the WAL through its own `skip_wal` option.
+        let table_info = &task.table_info;
+        let skip_wal = table_info.meta.options.skip_wal
+            && !(is_metric_engine(&table_info.meta.engine) && table_info.is_physical_table());
+        let region_wal_options = self.create_wal_options(&region_numbers, skip_wal).await?;
 
         debug!(
             "Allocated region wal options {:?} for table {}",
@@ -188,3 +192,70 @@ impl TableMetadataAllocator {
         self.region_routes_allocator.clone()
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use common_wal::options::WalOptions;
+    use store_api::metric_engine_consts::PHYSICAL_TABLE_METADATA_KEY;
+
+    use super::*;
+    use crate::ddl::test_util::create_table::test_create_table_task;
+    use crate::ddl::test_util::test_create_physical_table_task;
+    use crate::kv_backend::memory::MemoryKvBackend;
+    use crate::sequence::SequenceBuilder;
+    use crate::wal_provider::WalProvider;
+
+    fn skip_wal(mut task: CreateTableTask, physical: bool) -> CreateTableTask {
+        let options = &mut task.table_info.meta.options;
+        options.skip_wal = true;
+        if physical {
+            options
+                .extra_options
+                .insert(PHYSICAL_TABLE_METADATA_KEY.to_string(), String::new());
+        }
+        task
+    }
+
+    /// The metadata region of a metric physical table needs a WAL even if the rows skip it.
+    #[tokio::test]
+    async fn test_wal_options_of_skip_wal_tables() {
+        let allocator = TableMetadataAllocator::new(
+            // The table ids of the tasks must be out of the sequence's range.
+            Arc::new(
+                SequenceBuilder::new("test", Arc::new(MemoryKvBackend::new()))
+                    .initial(2048)
+                    .build(),
+            ),
+            Arc::new(WalProvider::RaftEngine),
+        );
+        for (case, task, expected) in [
+            (
+                "metric physical table",
+                skip_wal(test_create_physical_table_task("phy"), true),
+                WalOptions::RaftEngine,
+            ),
+            (
+                "metric table without the physical table option",
+                skip_wal(test_create_physical_table_task("metric"), false),
+                WalOptions::Noop,
+            ),
+            (
+                "mito table",
+                skip_wal(test_create_table_task("mito", 1024), false),
+                WalOptions::Noop,
+            ),
+            (
+                "mito table with the physical table option",
+                skip_wal(test_create_table_task("mito_physical", 1025), true),
+                WalOptions::Noop,
+            ),
+        ] {
+            let metadata = allocator.create(&task).await.unwrap();
+            assert_eq!(
+                RegionWalOptions::from([(0, expected)]),
+                metadata.region_wal_options,
+                "{case}"
+            );
+        }
+    }
+}
```

**File**: `src/common/meta/src/region_registry.rs` (modified, +3/-3)
```diff
@@ -166,9 +166,9 @@ impl LeaderRegionManifestInfo {
 
     /// A region is considered inactive if the flushed entry id is less than the topic's latest entry id.
     ///
-    /// The `topic_latest_entry_id` of a region is updated only when its memtable is empty during a flush.
-    /// This means that within the range `[flushed_entry_id, topic_latest_entry_id]`,
-    /// there is no data written to the memtable.
+    /// The `topic_latest_entry_id` of a region is updated only when its memtables are empty or all its
+    /// WAL entries are flushed. This means that a replay of the region needs no WAL entry within the
+    /// range `(flushed_entry_id, topic_latest_entry_id]`, though it may hold rows written without the WAL.
     /// Therefore, such a region can be considered inactive.
     pub fn is_inactive(&self) -> bool {
         match *self {
```

**File**: `src/meta-srv/src/procedure/repartition/allocate_region.rs` (modified, +2/-2)
```diff
@@ -218,8 +218,8 @@ impl ExecutePlan {
                 get_region_wal_options(&ctx.table_metadata_manager, &table_route_value, table_id)
                     .await
                     .context(error::AllocateWalOptionsSnafu { table_id })?;
-            // A table disabled after creation keeps its real providers. A table
-            // created with skip_wal has Noop providers and must keep them.
+            // New regions follow the providers of the existing ones, which are
+            // Noop or real depending on how the table was created.
             !table_route_value
                 .region_routes()
                 .unwrap()
```

**File**: `src/metric-engine/src/engine.rs` (modified, +341/-4)
```diff
@@ -828,20 +828,27 @@ impl MetricEngineInner {
 mod test {
     use std::assert_matches;
     use std::collections::HashMap;
+    use std::sync::atomic::{AtomicBool, AtomicUsize, Ordering};
 
     use api::v1::Rows;
+    use common_meta::ddl::table_meta::TableMetadataAllocator;
+    use common_meta::ddl::test_util::test_create_physical_table_task;
+    use common_meta::kv_backend::memory::MemoryKvBackend;
+    use common_meta::sequence::SequenceBuilder;
+    use common_meta::wal_provider::{WalProvider, serialize_wal_options};
     use common_recordbatch::RecordBatches;
     use common_telemetry::info;
     use common_wal::options::{KafkaWalOptions, WalOptions};
     use mito2::sst::location::region_dir_from_table_dir;
     use mito2::test_util::{kafka_log_store_factory, prepare_test_for_kafka_log_store};
     use rstest::rstest;
     use store_api::metric_engine_consts::PHYSICAL_TABLE_METADATA_KEY;
-    use store_api::mito_engine_options::WAL_OPTIONS_KEY;
+    use store_api::mito_engine_options::{SKIP_WAL_KEY, WAL_OPTIONS_KEY};
     use store_api::region_request::{
-        PathType, RegionCancelCompactionRequest, RegionCleanUpRequest, RegionCloseRequest,
-        RegionDiscardPendingTailsRequest, RegionDropRequest, RegionFlushRequest, RegionOpenRequest,
-        RegionPutRequest, RegionRequest, RegionTruncateRequest,
+        AlterKind, PathType, RegionAlterRequest, RegionCancelCompactionRequest,
+        RegionCleanUpRequest, RegionCloseRequest, RegionDiscardPendingTailsRequest,
+        RegionDropRequest, RegionFlushRequest, RegionOpenRequest, RegionPutRequest, RegionRequest,
+        RegionTruncateRequest, SetRegionOption,
     };
 
     use super::*;
@@ -1279,6 +1286,336 @@ mod test {
         );
     }
 
+    async fn open_finds_logical_region(
+        env: &TestEnv,
+        physical_region_id: RegionId,
+        logical_region_id: RegionId,
+        options: Vec<(String, String)>,
+        skip_wal_replay: bool,
+    ) -> bool {
+        let mut request = open_default_physical_region_request();
+        request.options.extend(options);
+        request.skip_wal_replay = skip_wal_replay;
+        let engine = env.metric();
+        engine
+            .handle_request(physical_region_id, RegionRequest::Open(request))
+            .await
+            .unwrap();
+        engine.is_logical_region(logical_region_id)
+    }
+
+    /// A crash keeps the logical tables of a physical table created with `skip_wal`, whose rows
+    /// it may lose.
+    #[tokio::test]
+    async fn test_crash_keeps_logical_region_of_skip_wal_physical_table() {
+        let mut env = TestEnv::new().await;
+        // The periodic metadata flush must not persist the logical region before the crash.
+        env.metric().inner.flush_task.stop().await.unwrap();
+
+        let mut task = test_create_physical_table_task("phy");
+        let table_options = &mut task.table_info.meta.options;
+        table_options.skip_wal = true;
+        table_options
+            .extra_options
+            .insert(PHYSICAL_TABLE_METADATA_KEY.to_string(), String::new());
+        let allocator = TableMetadataAllocator::new(
+            Arc::new(SequenceBuilder::new("test", Arc::new(MemoryKvBackend::new())).build()),
+            Arc::new(WalProvider::RaftEngine),
+        );
+        let metadata = allocator.create(&task).await.unwrap();
+        let [route] = metadata.table_route.region_routes.as_slice() else {
+            panic!("the table must have a single region");
+        };
+        let physical_region_id = route.region.id;
+        // A logical region is routed to the physical region with its region number.
+        let logical_region_id = RegionId::new(
+            env.default_logical_region_id().table_id(),
+            physical_region_id.region_number(),
+        );
+        let mut options = HashMap::from(&task.table_info.meta.options);
+        serialize_wal_options(
+            &mut options,
+            physical_region_id,
+            &metadata.region_wal_options,
+        )
+        .unwrap();
+        assert_eq!(
+            Some(&serde_json::to_string(&WalOptions::RaftEngine).unwrap()),
+            options.get(WAL_OPTIONS_KEY)
+        );
+        let options = options.into_iter().collect::<Vec<_>>();
+
+        env.create_physical_region(
+            physical_region_id,
+            &TestEnv::default_table_dir(),
+            options.clone(),
+        )
+        .await;
+        env.create_logical_region(physical_region_id, logical_region_id)
+            .await;
+        env.metric()
+            .handle_request(
+                logical_region_id,
+                RegionRequest::Put(RegionPutRequest {
+                    skip_wal: false,
+                    rows: Rows {
+                        schema: row_schema_with_tags(&["job"]),
+                        rows: build_rows(1, 3),
+                    },
+                    hint: None,
+                    partition_expr_version: None,
+                }),
+      
```

**File**: `src/metric-engine/src/engine/close.rs` (modified, +38/-3)
```diff
@@ -14,10 +14,12 @@
 
 //! Close a metric region
 
-use common_telemetry::{debug, info};
+use common_telemetry::{debug, info, warn};
 use snafu::ResultExt;
 use store_api::region_engine::{RegionEngine, RegionRole};
-use store_api::region_request::{AffectedRows, RegionCloseRequest, RegionRequest};
+use store_api::region_request::{
+    AffectedRows, RegionCloseRequest, RegionFlushRequest, RegionRequest,
+};
 use store_api::storage::RegionId;
 
 use crate::engine::MetricEngineInner;
@@ -74,7 +76,15 @@ impl MetricEngineInner {
         // between. The close then releases the region's WAL only up to its flushed entry id, so
         // unflushed rows that are in a WAL are kept; a region without a WAL loses them, as on any
         // close of a region that cannot flush.
-        let data_region_closed = !self.mito.is_region_exists(data_region_id);
+        // Read before the close, which drops the region and its memtables. The block drops the
+        // handle of the region, so it doesn't outlive the close.
+        let (data_region_closed, rows_skip_wal) = {
+            let data_region = self.mito.find_region(data_region_id);
+            let rows_skip_wal = !flush_on_close
+                && (data_region.as_ref().is_some_and(|region| region.skip_wal())
+                    || self.mito.has_skip_wal_writes(data_region_id));
+            (data_region.is_none(), rows_skip_wal)
+        };
         self.mito
             .handle_request(
                 data_region_id,
@@ -91,6 +101,31 @@ impl MetricEngineInner {
                 metadata_region_id
             );
         }
+        // Flush the metadata of a data region that skips the WAL or holds rows written without it,
+        // so a node that opens the region without this node's local WAL finds the logical tables
+        // of the rows in its SSTs. The metadata is still in the WAL if that fails, so the close
+        // goes on. Metadata that has no WAL, or whose flush the caller requests, is left to the
+        // close below.
+        let flush_metadata = rows_skip_wal
+            && matches!(
+                self.mito.role(metadata_region_id),
+                Some(RegionRole::Leader | RegionRole::DowngradingLeader)
+            )
+            && self
+                .mito
+                .find_region(metadata_region_id)
+                .is_some_and(|region| !region.skip_wal());
+        if flush_metadata
+            && let Err(e) = self
+                .mito
+                .handle_request(
+                    metadata_region_id,
+                    RegionRequest::Flush(RegionFlushRequest::default()),
+                )
+                .await
+        {
+            warn!(e; "Failed to flush metadata region {} before closing it", metadata_region_id);
+        }
         self.mito
             .handle_request(
                 metadata_region_id,
```

**File**: `src/mito2/src/engine/flush_test.rs` (modified, +212/-5)
```diff
@@ -38,20 +38,21 @@ use rstest_reuse::{self, apply};
 use store_api::ManifestVersion;
 use store_api::metadata::RegionMetadataRef;
 use store_api::mito_engine_options::WRITE_BUFFER_SIZE_KEY;
-use store_api::region_engine::{RegionEngine, RegionRole};
+use store_api::region_engine::{RegionEngine, RegionManifestInfo, RegionRole};
 use store_api::region_request::{
-    AlterKind, PathType, RegionAlterRequest, RegionCloseRequest, RegionCompactRequest,
-    RegionFlushRequest, RegionOpenRequest, RegionPutRequest, RegionRequest, ReplayCheckpoint,
-    SetRegionOption, UnsetRegionOption,
+    AlterKind, PathType, RegionAlterRequest, RegionCatchupRequest, RegionCloseRequest,
+    RegionCompactRequest, RegionFlushRequest, RegionOpenRequest, RegionPutRequest, RegionRequest,
+    ReplayCheckpoint, SetRegionOption, UnsetRegionOption,
 };
 use store_api::storage::{RegionId, ScanRequest, consts};
 use tokio::sync::Notify;
+use tokio::task::JoinHandle;
 
 use crate::access_layer::AccessLayerRef;
 use crate::config::MitoConfig;
 use crate::engine::MitoEngine;
 use crate::engine::compaction_test::ManifestWriteFailure;
-use crate::engine::listener::{EventListener, FlushListener, StallListener};
+use crate::engine::listener::{AlterFlushListener, EventListener, FlushListener, StallListener};
 use crate::engine::region_hook::{RegionGcInfo, RegionHook, RegionHookRef, SstFileInfo};
 use crate::error::Error;
 use crate::manifest::action::RegionMetaActionList;
@@ -2234,6 +2235,212 @@ async fn test_update_topic_latest_entry_id(factory: Option<LogStoreFactory>) {
     assert_eq!(region.topic_latest_entry_id.load(Ordering::Relaxed), 1);
 }
 
+/// Rows written without the WAL don't hold back the topic's prunable entry id, while an unflushed
+/// WAL entry does, also when a flush runs or the memtable mixes both kinds of rows.
+#[apply(single_kafka_log_store_factory)]
+async fn test_topic_latest_entry_id_with_skip_wal_rows(factory: Option<LogStoreFactory>) {
+    common_telemetry::init_default_ut_logging();
+    let Some(factory) = factory else {
+        return;
+    };
+    let listener = Arc::new(AlterFlushListener::default());
+    let mut env = TestEnv::new().await.with_log_store_factory(factory.clone());
+    let engine = env
+        .create_engine_with(MitoConfig::default(), None, Some(listener.clone()), None)
+        .await;
+    // Two regions share the topic.
+    let topic = prepare_test_for_kafka_log_store(&factory).await;
+    let request = CreateRequestBuilder::new().kafka_topic(topic).build();
+    let schema = rows_schema(&request);
+    let (region_id, other_region_id) = (RegionId::new(1, 1), RegionId::new(1, 2));
+    for region_id in [region_id, other_region_id] {
+        engine
+            .handle_request(region_id, RegionRequest::Create(request.clone()))
+            .await
+            .unwrap();
+    }
+    let region = engine.get_region(region_id).unwrap();
+    let last_entry_id = |region_id| {
+        let region = engine.get_region(region_id).unwrap();
+        region.version_control.current().last_entry_id
+    };
+    let put = async |region_id, start: usize, skip_wal| {
+        let rows = Rows {
+            schema: schema.clone(),
+            rows: build_rows(start, start + 1),
+        };
+        engine
+            .handle_request(
+                region_id,
+                RegionRequest::Put(RegionPutRequest {
+                    skip_wal,
+                    rows,
+                    hint: None,
+                    partition_expr_version: None,
+                }),
+            )
+            .await
+            .unwrap();
+    };
+    // Starts a flush, which updates the id before and after it runs, and writes to the region while
+    // the flush runs, so the memtable is empty at neither update.
+    let flush_during_write = async |start: usize, skip_wal| {
+        let mut flush = tokio::spawn({
+            let engine = engine.clone();
+            async move { flush_region(&engine, region_id, None).await }
+        });
+        wait_flush_begin(&listener, &mut flush).await;
+        let id_at_begin = region.topic_latest_entry_id.load(Ordering::Relaxed);
+        put(region_id, start, skip_wal).await;
+        put(other_region_id, start, false).await;
+        listener.wake_flush();
+        flush.await.unwrap();
+        assert!(!region.version().memtables.is_empty());
+        (
+            id_at_begin,
+            region.topic_latest_entry_id.load(Ordering::Relaxed),
+        )
+    };
+
+    put(region_id, 0, true).await;
+    put(other_region_id, 0, false).await;
+    let latest = last_entry_id(other_region_id);
+    let (at_begin, before_entry) = flush_during_write(1, true).await;
+    assert_eq!(latest, at_begin);
+    assert_eq!(last_entry_id(other_region_id), before_entry);
+    assert!(before_entry > latest);
+
+    // The memtable holds a WAL entry between rows written without the WAL.
+    put(region_id, 2, false).await;
+    let unflushed = last_entry_id(region_id);
+    p
```

**File**: `src/mito2/src/region.rs` (modified, +4/-4)
```diff
@@ -373,10 +373,10 @@ pub struct MitoRegion {
     /// **Only used for remote WAL pruning.**
     ///
     /// The value will be updated to the latest offset of the topic
-    /// if region receives a flush request or schedules a periodic flush task
-    /// and the region's memtable is empty.
+    /// if region receives a flush request or schedules a periodic flush task,
+    /// no write is in flight and the region's memtables are empty or all its WAL entries are flushed.
     ///
-    /// There are no WAL entries in range [flushed_entry_id, topic_latest_entry_id] for current region,
+    /// A replay of current region needs no WAL entries in range (flushed_entry_id, topic_latest_entry_id],
     /// which means these WAL entries maybe able to be pruned up to `topic_latest_entry_id`.
     pub(crate) topic_latest_entry_id: AtomicU64,
     /// Latest sampled storage usage for heartbeat reports.
@@ -657,7 +657,7 @@ impl MitoRegion {
     }
 
     /// Returns whether writes to this region should skip WAL.
-    pub(crate) fn skip_wal(&self) -> bool {
+    pub fn skip_wal(&self) -> bool {
         self.provider == Provider::Noop || self.version().options.skip_wal
     }
 
```

**File**: `src/mito2/src/worker/handle_flush.rs` (modified, +13/-6)
```diff
@@ -395,7 +395,7 @@ impl<S: LogStore> RegionWorkerLoop<S> {
             return;
         }
 
-        // `update_topic_latest_entry_id` updates `topic_latest_entry_id` when memtables are empty.
+        // `update_topic_latest_entry_id` also updates `topic_latest_entry_id` when memtables are empty.
         // But the flush is skipped if memtables are empty. Thus should update the `topic_latest_entry_id`
         // when handling flush request instead of in `schedule_flush` or `flush_finished`.
         self.update_topic_latest_entry_id(&region);
@@ -474,8 +474,8 @@ impl<S: LogStore> RegionWorkerLoop<S> {
             self.update_topic_latest_entry_id(region);
             // A staging region, whose rows must stay in the WAL until staging ends, or a region
             // that awaits its Leader lease, which it needs to commit a flush, pins its topic's
-            // prune point while it has rows: the update above only keeps the id fresh while the
-            // memtable is empty.
+            // prune point while it has rows in the WAL: the update above only keeps the id fresh
+            // while a replay of the region needs no WAL entry.
             if region.defers_background_flush() {
                 continue;
             }
@@ -654,13 +654,20 @@ impl<S: LogStore> RegionWorkerLoop<S> {
         self.listener.on_flush_success(region_id);
     }
 
-    /// Updates the latest entry id since flush of the region.
+    /// Updates the latest entry id since flush of the region, unless a replay needs its WAL entries.
     /// **This is only used for remote WAL pruning.**
     pub(crate) fn update_topic_latest_entry_id(&mut self, region: &MitoRegionRef) {
-        // The WAL's latest entry may be a write in flight.
+        let can_advance = || {
+            // Rows written without the WAL don't advance the last entry id, so they hold back no
+            // entry. The flushed entry id can exceed it after a follower installed a newer manifest.
+            let current = region.version_control.current();
+            current.version.memtables.is_empty()
+                || current.last_entry_id <= current.version.flushed_entry_id
+        };
+        // The WAL's latest entry may be a write in flight, which the last entry id doesn't cover.
         if region.provider.is_remote_wal()
             && region.region_stats.inflight_write_bytes() == 0
-            && region.version().memtables.is_empty()
+            && can_advance()
         {
             let latest_offset = self
                 .wal
```

---

### Incident Patch 2: `11fe6f00` (2026-12-18)
**Commit Message**: feat(export): add row-group parquet file assembler and export memory (#11333)

* perf(datasource): allocate packed table buffers lazily

PackedTableWriter reserved 8 MiB for every open table. Grow the buffer with the bytes written and report what an open table retains, including the parts that OpenDAL holds back for an unfinished upload.

Signed-off-by: jeremyhi <[REDACTED_EMAIL]>

* feat(datasource): assemble parquet files from encoded row groups

RowGroupEncoder encodes row groups on any thread and RowGroupFile splices them in order, so an open file holds no encoder. ParquetOutput now owns the destination and its abort rules for both this and ParquetFileWriter.

Signed-off-by: jeremyhi <[REDACTED_EMAIL]>

* feat(operator): add process-wide export memory and encoder pool

ExportMemory charges each scan batch once, admits encoders together with their memory, and tracks encoded bytes waiting for upload. Exports do not use it yet.

Signed-off-by: jeremyhi <[REDACTED_EMAIL]>

* feat(cli): warn when a resume keeps the packed layout

Resuming a packed snapshot without --pack-metric-data continues with the packed layout. Tell the user how to switch to standalone files.

Signed-off-by: je

**File**: `Cargo.lock` (modified, +1/-0)
```diff
@@ -10497,6 +10497,7 @@ dependencies = [
  "api",
  "arrow 59.2.0",
  "arrow-schema 59.2.0",
+ "arrow-select 59.2.0",
  "async-stream",
  "async-trait",
  "axum 0.8.4",
```

**File**: `src/cli/src/data/export_v2/command.rs` (modified, +73/-0)
```diff
@@ -918,9 +918,23 @@ fn validate_resume_config(manifest: &Manifest, config: &ExportConfig) -> Result<
         .fail();
     }
 
+    if let Some(warning) = packed_layout_warning(manifest, config) {
+        warn!("{warning}");
+    }
     Ok(())
 }
 
+/// Warns that a resume cannot switch a packed snapshot to the standalone layout.
+fn packed_layout_warning(manifest: &Manifest, config: &ExportConfig) -> Option<String> {
+    (manifest.is_packed() && !manifest.schema_only && !config.packed).then(|| {
+        format!(
+            "Resuming snapshot {} keeps its packed data layout although --pack-metric-data is not set. \
+             To export standalone files, use a new --to directory, or --force to recreate the snapshot.",
+            manifest.snapshot_id
+        )
+    })
+}
+
 /// Maps requested spellings onto the names the snapshot stores: an exact name
 /// wins, otherwise a unique case-insensitive match is accepted.
 fn resolve_schema_selection(
@@ -2000,6 +2014,65 @@ mod tests {
         }
     }
 
+    fn capture_logs(f: impl FnOnce()) -> String {
+        #[derive(Clone, Default)]
+        struct Buffer(std::sync::Arc<std::sync::Mutex<Vec<u8>>>);
+
+        impl std::io::Write for Buffer {
+            fn write(&mut self, bytes: &[u8]) -> std::io::Result<usize> {
+                self.0.lock().unwrap().extend_from_slice(bytes);
+                Ok(bytes.len())
+            }
+
+            fn flush(&mut self) -> std::io::Result<()> {
+                Ok(())
+            }
+        }
+
+        let buffer = Buffer::default();
+        let writer = buffer.clone();
+        let subscriber = common_telemetry::tracing_subscriber::fmt()
+            .with_writer(move || writer.clone())
+            .finish();
+        common_telemetry::tracing::subscriber::with_default(subscriber, f);
+        let logs = buffer.0.lock().unwrap().clone();
+        String::from_utf8(logs).unwrap()
+    }
+
+    #[test]
+    fn test_validate_resume_config_warns_when_packed_layout_is_kept() {
+        let validate = |packed_snapshot: bool, schema_only: bool, packed_flag: bool| {
+            let mut manifest = Manifest::new_for_export(
+                "greptime".to_string(),
+                vec!["public".to_string()],
+                schema_only,
+                TimeRange::unbounded(),
+                DataFormat::Parquet,
+                None,
+            )
+            .unwrap();
+            if packed_snapshot {
+                manifest.version = 2;
+                manifest.data_layout =
+                    Some(common_datasource::packed_snapshot::PACKED_LAYOUT.into());
+            }
+            let mut config = resume_config(None);
+            config.schema_only = schema_only;
+            config.packed = packed_flag;
+            capture_logs(|| validate_resume_config(&manifest, &config).unwrap())
+        };
+
+        let logs = validate(true, false, false);
+        assert!(logs.contains("WARN"), "{logs}");
+        assert!(logs.contains("keeps its packed data layout"), "{logs}");
+        assert!(logs.contains("--to"), "{logs}");
+        assert!(logs.contains("--force"), "{logs}");
+
+        assert_eq!(validate(true, false, true), "");
+        assert_eq!(validate(true, true, false), "");
+        assert_eq!(validate(false, false, false), "");
+    }
+
     /// The snapshot stores `Prod`; resuming with `--schemas prod` selects that
     /// schema, so the spelling alone must not reject the resume.
     #[test]
```

**File**: `src/common/datasource/src/error.rs` (modified, +9/-0)
```diff
@@ -282,6 +282,14 @@ pub enum Error {
         error: parquet::errors::ParquetError,
     },
 
+    #[snafu(display("Invalid Parquet row group, path: {}, reason: {}", path, reason))]
+    InvalidRowGroup {
+        path: String,
+        reason: String,
+        #[snafu(implicit)]
+        location: Location,
+    },
+
     #[snafu(transparent)]
     DataFusion {
         #[snafu(implicit)]
@@ -328,6 +336,7 @@ impl ErrorExt for Error {
             | MergeSchema { .. } => StatusCode::InvalidArguments,
 
             JoinHandle { .. }
+            | InvalidRowGroup { .. }
             | ReadRecordBatch { .. }
             | WriteRecordBatch { .. }
             | EncodeRecordBatch { .. }
```

**File**: `src/common/datasource/src/lib.rs` (modified, +1/-0)
```diff
@@ -21,6 +21,7 @@ pub mod lister;
 pub mod object_store;
 pub mod packed_snapshot;
 pub mod packed_writer;
+pub mod parquet_row_group;
 pub mod parquet_writer;
 pub mod share_buffer;
 #[cfg(test)]
```

**File**: `src/common/datasource/src/packed_writer.rs` (modified, +314/-7)
```diff
@@ -343,11 +343,7 @@ impl PackedTableWriter {
             shared,
             name,
             path: format!("table-{id}.parquet"),
-            buffer: if ordinary {
-                Vec::new()
-            } else {
-                Vec::with_capacity(WRITE_BYTES)
-            },
+            buffer: Vec::new(),
             ordinary,
             standalone: None,
             written: Arc::default(),
@@ -365,6 +361,19 @@ impl PackedTableWriter {
         &self.path
     }
 
+    /// Returns the encoded bytes this stream retains in memory until it finishes.
+    pub fn buffered_bytes(&self) -> usize {
+        match &self.standalone {
+            Some(upload) => upload_retained_bytes(
+                &upload.store,
+                upload.conditional,
+                upload.length,
+                upload.limits.part,
+            ),
+            None => self.buffer.capacity(),
+        }
+    }
+
     pub(crate) async fn write(&mut self, bytes: Bytes) -> Result<()> {
         let len = bytes.len() as u64;
         if self.standalone.is_none()
@@ -382,6 +391,8 @@ impl PackedTableWriter {
             }
             upload.write(bytes).await?;
         } else {
+            // Amortized growth could retain twice the bytes of every open table.
+            self.buffer.reserve_exact(bytes.len());
             self.buffer.extend_from_slice(&bytes);
         }
         self.written.fetch_add(len, Ordering::Relaxed);
@@ -415,7 +426,7 @@ impl PackedTableWriter {
                 .append(
                     self.name.clone(),
                     // OpenDAL may retain each slice until the pack part fills.
-                    // Release the encoder's 8 MiB capacity before queuing it.
+                    // Release the buffer's spare capacity before queuing it.
                     Bytes::from(std::mem::take(&mut self.buffer).into_boxed_slice()),
                     rows,
                     token,
@@ -433,6 +444,37 @@ impl PackedTableWriter {
     }
 }
 
+/// Returns the bytes OpenDAL retains for an open upload of `length` bytes that
+/// has a concurrency of one. It queues the last part until more bytes arrive,
+/// and the backend holds back the parts before it: two for the resumable upload
+/// that GCS uses for conditional writes, one for every other multipart writer.
+///
+/// This bound assumes a streaming/multipart export backend (such as `fs`, `s3`,
+/// `gcs`, `azblob`, or `oss`); in-memory test backends like OpenDAL's `memory`
+/// service buffer the entire object until `close` and are not bounded by this
+/// estimate.
+///
+/// `secure_fs` reports the same scheme as OpenDAL's `fs`, so it is charged for a
+/// held part although it only keeps the tail of its last write.
+pub(crate) fn upload_retained_bytes(
+    store: &ObjectStore,
+    conditional: bool,
+    length: u64,
+    part: usize,
+) -> usize {
+    let part = part as u64;
+    let queued = match length % part {
+        0 => part,
+        tail => tail,
+    };
+    let held = if conditional && store.info().scheme() == "gcs" {
+        2 * part
+    } else {
+        part
+    };
+    length.min(queued + held) as usize
+}
+
 fn check_cancelled(token: Option<&CancellationToken>) -> Result<()> {
     ensure!(
         token.is_none_or(|t| !t.is_cancelled()),
@@ -451,12 +493,16 @@ mod tests {
     use object_store::layers::mock::{
         Metadata, MockLayerBuilder, MockWriterFactory, ObservedWriter, WriterObservations, oio,
     };
+    use object_store::services;
+    use object_store::test_util::{MockHttpServer, http_response};
     use parquet::arrow::ParquetRecordBatchStreamBuilder;
     use parquet::arrow::arrow_reader::ParquetRecordBatchReaderBuilder;
 
     use super::*;
     use crate::file_format::parquet::packed_reader::{PackReadWindows, PackedParquetReader};
-    use crate::parquet_writer::{ParquetFileWriter, ParquetWriterLimits};
+    use crate::parquet_writer::{
+        ParquetCreationPolicy, ParquetFileWriter, ParquetOutput, ParquetWriterLimits,
+    };
 
     #[tokio::test]
     async fn independent_streams_empty_and_spilled_roundtrip() {
@@ -580,6 +626,159 @@ mod tests {
         }
     }
 
+    #[tokio::test]
+    async fn open_tables_retain_only_the_bytes_written() {
+        let store = ObjectStore::new(object_store::services::Memory::default()).unwrap();
+        let shared = PackedWriter::new(store).unwrap();
+        let mut table = PackedTableWriter::new(shared, "t".into(), 0, false);
+        assert_eq!(table.buffered_bytes(), 0);
+        // Amortized growth would double the buffer on the second write.
+        table.write(vec![0; 1000].into()).await.unwrap();
+        table.write(vec![0; 1].into()).await.unwrap();
+        assert_eq!(table.buffered_bytes(), 1001);
+    }
+
+    /// Counts the bytes of its allocation as live until the last reference drops.
+    struct LiveBytes(Vec<u8>, Arc<AtomicU64>);
+
+    impl LiveBytes {
+        fn allocate(len: usize, live: &Arc<AtomicU64>) -> Bytes {
+          
```

**File**: `src/common/datasource/src/parquet_row_group.rs` (added, +941/-0)
```diff
@@ -0,0 +1,941 @@
+// Copyright 2023 Greptime Team
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+//     http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+//! Parquet files whose row groups are encoded independently of the file.
+//!
+//! A [`RowGroupEncoder`] encodes row groups on any thread and in any order. The
+//! [`RowGroupFile`] it was opened with splices them in ordinal order, so an open
+//! file holds no encoder. The output is identical to
+//! [`ParquetFileWriter`](crate::parquet_writer::ParquetFileWriter)'s for the same
+//! row groups.
+
+use std::collections::BTreeMap;
+use std::io::Write;
+use std::sync::Arc;
+
+use arrow::datatypes::SchemaRef;
+use arrow::record_batch::RecordBatch;
+use bytes::Bytes;
+use object_store::ObjectStore;
+use parquet::arrow::arrow_writer::{
+    ArrowColumnChunk, ArrowRowGroupWriterFactory, InMemoryPageStore, PageKey, PageStore,
+    PageStoreArgs, PageStoreFactory, compute_leaves,
+};
+use parquet::errors::ParquetError;
+use parquet::file::writer::SerializedFileWriter;
+use snafu::{IntoError, ResultExt, ensure};
+use tokio_util::sync::CancellationToken;
+
+use crate::error::{self, Result};
+use crate::packed_writer::{PackedTableWriter, WRITE_BYTES};
+use crate::parquet_writer::{
+    ParquetCreationPolicy, ParquetOutput, ParquetWriterLimits, build_encoder, check_cancelled,
+};
+
+/// One encoded row group, ready to be pushed into its [`RowGroupFile`].
+pub struct EncodedRowGroup {
+    /// Position of the row group in its file.
+    pub ordinal: usize,
+    pub rows: u64,
+    /// Column chunks in leaf order.
+    pub chunks: Vec<ArrowColumnChunk>,
+    /// Encoded size of all column chunks, which is also the memory their pages use.
+    pub encoded_bytes: usize,
+}
+
+/// Encodes row groups of one file. Clones share the same immutable state.
+#[derive(Clone)]
+pub struct RowGroupEncoder {
+    factory: Arc<ArrowRowGroupWriterFactory>,
+    schema: SchemaRef,
+    path: Arc<str>,
+    limits: Option<ParquetWriterLimits>,
+}
+
+impl RowGroupEncoder {
+    /// Returns the path of the file, used as an error label.
+    pub fn path(&self) -> &str {
+        &self.path
+    }
+
+    /// Encodes `batches` as the row group at `ordinal`. This is CPU-bound, so
+    /// async callers run it on a blocking runtime.
+    pub fn encode(
+        &self,
+        ordinal: usize,
+        batches: Vec<RecordBatch>,
+        cancellation: Option<&CancellationToken>,
+    ) -> Result<EncodedRowGroup> {
+        let rows = batches.iter().map(RecordBatch::num_rows).sum::<usize>();
+        ensure!(
+            self.limits
+                .is_none_or(|limits| rows <= limits.row_group_rows),
+            error::ParquetWriterResourceSnafu {
+                reason: "Parquet row group exceeds its row limit"
+            }
+        );
+        let mut writers = self
+            .factory
+            .create_column_writers(ordinal)
+            .context(error::WriteParquetSnafu { path: &*self.path })?;
+        for batch in batches {
+            ensure!(
+                batch.num_columns() == self.schema.fields().len(),
+                error::InvalidRowGroupSnafu {
+                    path: &*self.path,
+                    reason: format!(
+                        "expected {} columns, got {}",
+                        self.schema.fields().len(),
+                        batch.num_columns()
+                    ),
+                }
+            );
+            let mut writers = writers.iter_mut();
+            for (field, column) in self.schema.fields().iter().zip(batch.columns()) {
+                ensure!(
+                    field.is_nullable() || column.logical_null_count() == 0,
+                    error::InvalidRowGroupSnafu {
+                        path: &*self.path,
+                        reason: format!("column '{}' is not nullable", field.name()),
+                    }
+                );
+                let leaves = compute_leaves(field, column)
+                    .context(error::WriteParquetSnafu { path: &*self.path })?;
+                for (leaf, writer) in leaves.iter().zip(&mut writers) {
+                    check_cancelled(cancellation)?;
+                    writer
+                        .write(leaf)
+                        .context(error::WriteParquetSnafu { path: &*self.path })?;
+                }
+            }
+        }
+        let mut chunks = Vec::with_capacity(writers.len());
+        let mut encoded_bytes = 0;
+        for writer in writers {
+            check_cancelled(cancell
```

**File**: `src/common/datasource/src/parquet_writer.rs` (modified, +133/-68)
```diff
@@ -12,6 +12,8 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
+use std::io::Write;
+
 use arrow::datatypes::{DataType, SchemaRef};
 use arrow::record_batch::RecordBatch;
 use bytes::Bytes;
@@ -28,7 +30,7 @@ use tokio_util::sync::CancellationToken;
 
 use crate::DEFAULT_WRITE_BUFFER_SIZE;
 use crate::error::{self, Result};
-use crate::packed_writer::PackedTableWriter;
+use crate::packed_writer::{PackedTableWriter, upload_retained_bytes};
 
 /// Destination creation policy; conditional failures never authorize path deletion.
 #[derive(Clone, Copy, Debug, PartialEq, Eq)]
@@ -53,17 +55,9 @@ pub struct ParquetWriterLimits {
 /// operation can leave a filesystem worker running after cleanup.
 pub struct ParquetFileWriter {
     encoder: Option<ArrowWriter<Vec<u8>>>,
-    sink: ParquetSink,
+    output: ParquetOutput,
     rows: u64,
-    path: String,
     limits: Option<ParquetWriterLimits>,
-    creation: ParquetCreationPolicy,
-    close_started: bool,
-}
-
-enum ParquetSink {
-    Object { writer: Writer, store: ObjectStore },
-    Packed(Box<PackedTableWriter>),
 }
 
 impl ParquetFileWriter {
@@ -97,24 +91,11 @@ impl ParquetFileWriter {
         creation: ParquetCreationPolicy,
     ) -> Result<Self> {
         let encoder = build_encoder(schema, limits, path)?;
-        let sink = store
-            .writer_with(path)
-            .concurrent(concurrency)
-            .chunk(DEFAULT_WRITE_BUFFER_SIZE.as_bytes() as usize)
-            .if_not_exists(creation == ParquetCreationPolicy::IfNotExists)
-            .await
-            .context(error::WriteObjectSnafu { path })?;
         Ok(Self {
             encoder: Some(encoder),
-            sink: ParquetSink::Object {
-                writer: sink,
-                store,
-            },
+            output: ParquetOutput::open(store, path, concurrency, creation).await?,
             rows: 0,
-            path: path.to_owned(),
             limits,
-            creation,
-            close_started: false,
         })
     }
 
@@ -124,15 +105,11 @@ impl ParquetFileWriter {
         limits: Option<ParquetWriterLimits>,
         packed: PackedTableWriter,
     ) -> Result<Self> {
-        let path = packed.path().to_owned();
         Ok(Self {
-            encoder: Some(build_encoder(schema, limits, &path)?),
-            sink: ParquetSink::Packed(Box::new(packed)),
+            encoder: Some(build_encoder(schema, limits, packed.path())?),
+            output: ParquetOutput::packed(packed),
             rows: 0,
-            path,
             limits,
-            creation: ParquetCreationPolicy::IfNotExists,
-            close_started: false,
         })
     }
 
@@ -146,15 +123,17 @@ impl ParquetFileWriter {
         while offset < batch.num_rows() {
             check_cancelled(cancellation)?;
             let mut encoder = self.encoder.take().ok_or_else(|| {
-                error::WriteParquetSnafu { path: &self.path }
-                    .into_error(ParquetError::General("Parquet writer is closed".into()))
+                error::WriteParquetSnafu {
+                    path: &self.output.path,
+                }
+                .into_error(ParquetError::General("Parquet writer is closed".into()))
             })?;
             let len = self.limits.map_or(batch.num_rows() - offset, |limits| {
                 (limits.row_group_rows - encoder.in_progress_rows()).min(batch.num_rows() - offset)
             });
             let slice = batch.slice(offset, len);
             let limits = self.limits;
-            let path = self.path.clone();
+            let path = self.output.path.clone();
             let (encoder, bytes) = common_runtime::spawn_blocking_global(move || {
                 if let Some(limits) = limits {
                     ensure!(
@@ -183,38 +162,24 @@ impl ParquetFileWriter {
             .context(error::JoinHandleSnafu)??;
             self.encoder = Some(encoder);
             check_cancelled(cancellation)?;
-            self.write_bytes(bytes).await?;
+            self.output.write(bytes.into()).await?;
             check_cancelled(cancellation)?;
             self.rows += len as u64;
             offset += len;
         }
         Ok(())
     }
 
-    async fn write_bytes(&mut self, bytes: Vec<u8>) -> Result<()> {
-        let bytes = Bytes::from(bytes);
-        let sink = match &mut self.sink {
-            ParquetSink::Packed(packed) => return packed.write(bytes).await,
-            ParquetSink::Object { writer, .. } => writer,
-        };
-        let chunk = DEFAULT_WRITE_BUFFER_SIZE.as_bytes() as usize;
-        // Slices retain the complete encoded allocation until its last submission.
-        for offset in (0..bytes.len()).step_by(chunk) {
-            sink.write(bytes.slice(offset..(offset + chunk).min(bytes.len())))
-                .await
-                .context(error::WriteObjectSnafu { path: &self.path })?;
-        }
-        Ok(())
-    }
-
     /// 
```

**File**: `src/common/datasource/tests/row_group_memory.rs` (added, +110/-0)
```diff
@@ -0,0 +1,110 @@
+// Copyright 2023 Greptime Team
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+//     http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+//! Compares the memory that encoded row groups report with the heap they use.
+
+use std::alloc::{GlobalAlloc, Layout, System};
+use std::sync::Arc;
+use std::sync::atomic::{AtomicUsize, Ordering};
+
+use arrow::array::{ArrayRef, Int64Array, StringArray};
+use arrow::record_batch::RecordBatch;
+use common_datasource::packed_writer::WRITE_BYTES;
+use common_datasource::parquet_row_group::{RowGroupEncoder, RowGroupFile};
+use common_datasource::parquet_writer::ParquetCreationPolicy;
+
+static LIVE: AtomicUsize = AtomicUsize::new(0);
+static PEAK: AtomicUsize = AtomicUsize::new(0);
+
+struct CountingAllocator;
+
+// Safety: every call is forwarded to the system allocator unchanged.
+unsafe impl GlobalAlloc for CountingAllocator {
+    unsafe fn alloc(&self, layout: Layout) -> *mut u8 {
+        let live = LIVE.fetch_add(layout.size(), Ordering::SeqCst) + layout.size();
+        PEAK.fetch_max(live, Ordering::SeqCst);
+        unsafe { System.alloc(layout) }
+    }
+
+    unsafe fn dealloc(&self, pointer: *mut u8, layout: Layout) {
+        LIVE.fetch_sub(layout.size(), Ordering::SeqCst);
+        unsafe { System.dealloc(pointer, layout) }
+    }
+}
+
+#[global_allocator]
+static ALLOCATOR: CountingAllocator = CountingAllocator;
+
+async fn open(batch: &RecordBatch, directory: &str) -> (RowGroupFile, RowGroupEncoder) {
+    let store = object_store::secure_fs::SecureFsRoot::open(directory)
+        .unwrap()
+        .build_operator();
+    RowGroupFile::open_with_creation(
+        batch.schema(),
+        store,
+        "file.parquet",
+        None,
+        0,
+        ParquetCreationPolicy::Overwrite,
+    )
+    .await
+    .unwrap()
+}
+
+/// Both checks share one test, since they measure the heap of the process.
+#[tokio::test]
+async fn encoded_row_groups_use_the_memory_they_report() {
+    let directory = common_test_util::temp_dir::create_temp_dir("row-group-memory");
+    let directory = directory.path().to_str().unwrap();
+
+    // The dictionary page holds almost 1 MiB and compresses to a few KiB.
+    let padding = "a".repeat(10_000);
+    let values = (0..100).map(|value| format!("{padding}{value:02}"));
+    let values = Arc::new(StringArray::from_iter_values(values)) as ArrayRef;
+    let batch = RecordBatch::try_from_iter([("tag", values)]).unwrap();
+    let (_file, encoder) = open(&batch, directory).await;
+    let before = LIVE.load(Ordering::SeqCst);
+    let group = encoder.encode(0, vec![batch.clone()], None).unwrap();
+    let used = LIVE.load(Ordering::SeqCst) - before;
+    let uncompressed = group.chunks[0].close().metadata.uncompressed_size() as usize;
+    assert!(uncompressed > 1_000_000, "{uncompressed}");
+    assert!(group.encoded_bytes < 100_000, "{}", group.encoded_bytes);
+    // Column statistics keep a few copies of the smallest and largest value.
+    let metadata = 10 * padding.len();
+    assert!(
+        used <= group.encoded_bytes + metadata,
+        "{used} {}",
+        group.encoded_bytes
+    );
+
+    // Appending a row group of several parts moves its memory instead of copying it.
+    let mut state = 17u64;
+    let values = (0..4 * WRITE_BYTES / size_of::<i64>()).map(|_| {
+        state ^= state << 13;
+        state ^= state >> 7;
+        state ^= state << 17;
+        state as i64
+    });
+    let values = Arc::new(Int64Array::from_iter_values(values)) as ArrayRef;
+    let batch = RecordBatch::try_from_iter([("value", values)]).unwrap();
+    let (mut file, encoder) = open(&batch, directory).await;
+    let group = encoder.encode(0, vec![batch], None).unwrap();
+    assert!(group.encoded_bytes > 3 * WRITE_BYTES);
+    let before = LIVE.load(Ordering::SeqCst);
+    PEAK.store(before, Ordering::SeqCst);
+    file.push_encoded(group, None).await.unwrap();
+    let extra = PEAK.load(Ordering::SeqCst) - before;
+    assert!(extra < 2 * WRITE_BYTES, "{extra}");
+    file.abort().await.unwrap();
+}
```

---

### Incident Patch 3: `00446429` (2026-12-18)
**Commit Message**: fix(promql): evaluate quantile windows with per-step parameters (#11230)

* fix(promql): evaluate quantile windows with per-step parameters

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* test(promql): format distributed window plans directly in assertions

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* refactor(promql): separate grid accounting from dynamic quantiles

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* fix(promql): validate window parameters and count shared queued buffers once

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* test(promql): compare shared and independent frames under one fixed budget

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* test(promql): assert the decoded window quantile at each grid point

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* fix(promql): count inline raw chunks only once in the pending queue

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* test(promql): isolate pending queue growth from source buffering

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* test(promql): verify pending input is released before executor drop

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* fix(promql): account for held allocation map capacity until drain

Signed-off-by:

**File**: `src/promql/src/extension_plan/fused_series.rs` (modified, +11/-3)
```diff
@@ -1297,7 +1297,8 @@ fn same_source(node: &NativeNode) -> Option<usize> {
         | NativeExpr::ScalarOf { .. }
         | NativeExpr::ParameterizedTopK { .. }
         | NativeExpr::ParameterizedHistogram { .. }
-        | NativeExpr::ParameterizedAggregate { .. } => None,
+        | NativeExpr::ParameterizedAggregate { .. }
+        | NativeExpr::ParameterizedWindow { .. } => None,
     }
 }
 
@@ -1425,6 +1426,9 @@ fn needs_vector_matching(node: &NativeNode) -> bool {
         // needs its match keys co-located, wherever it sits.
         NativeExpr::ParameterizedAggregate {
             input, parameter, ..
+        }
+        | NativeExpr::ParameterizedWindow {
+            input, parameter, ..
         } => needs_vector_matching(input) || needs_vector_matching(parameter),
         NativeExpr::Set { left, right, .. } => {
             needs_vector_matching(left) || needs_vector_matching(right)
@@ -1583,10 +1587,14 @@ fn state_routing(root: &NativeNode) -> Option<(StateGroup, SeriesRouting)> {
             }
             // A fold whose argument is read per point folds its group's whole sample set, and the
             // state it reads may sit under either child: as the vector it folds, or as the series
-            // its `scalar()` argument is answered from. Either way this node reads across groups,
-            // so neither half may be left to another owner.
+            // its `scalar()` argument is answered from (or, for a grid-bound window parameter,
+            // the parameter itself). Either way this node reads across groups, so neither half
+            // may be left to another owner.
             NativeExpr::ParameterizedAggregate {
                 input, parameter, ..
+            }
+            | NativeExpr::ParameterizedWindow {
+                input, parameter, ..
             } => find(input, histogram, true).or_else(|| find(parameter, histogram, true)),
             NativeExpr::Instant { input, .. }
             | NativeExpr::Window { input, .. }
```

**File**: `src/promql/src/extension_plan/fused_series/tests.rs` (modified, +122/-0)
```diff
@@ -654,6 +654,9 @@ fn declaring_orderings(tree: &NativeTree, orderings: &[SeriesOrdering]) -> Nativ
             }
             | NativeExpr::ParameterizedAggregate {
                 input, parameter, ..
+            }
+            | NativeExpr::ParameterizedWindow {
+                input, parameter, ..
             } => {
                 **input = rewrite(input, orderings, seen);
                 **parameter = rewrite(parameter, orderings, seen);
@@ -11387,3 +11390,122 @@ async fn the_two_entry_points_cannot_be_mixed_on_one_execution() {
     assert!(message.contains("already read as frames"), "{message}");
     assert!(message.contains("cannot read it as chunks"), "{message}");
 }
+
+/// The tree for `quantile_over_time(<parameter>, m[5m])` over `points` positions, every evaluated
+/// node on the one grid the compiler binds for the statement.
+fn parameterized_window_tree(
+    points: u64,
+    parameter: impl FnOnce(&Arc<EvalGrid>) -> NativeNode,
+) -> (NativeTree, Arc<EvalGrid>) {
+    let grid = Arc::new(
+        EvalGrid::try_deferred(
+            GridSpec::try_new(GRID_START, GRID_STEP, points).expect("the grid spec is legal"),
+        )
+        .expect("the grid is legal"),
+    );
+    let raw = NativeType::Samples(raw_schema());
+    let output = NativeType::Samples(Arc::new(SeriesSchema {
+        fields: raw_schema().fields.clone(),
+        eval_grid: Some(Arc::clone(&grid)),
+    }));
+    let tree = NativeTree::try_new(NativeNode {
+        expr: NativeExpr::ParameterizedWindow {
+            input: Box::new(NativeNode {
+                expr: NativeExpr::Input(BoundInput {
+                    output: raw.clone(),
+                    source_index: 0,
+                    ordering: SeriesOrdering::Contiguous,
+                    time_unit: Default::default(),
+                }),
+                output: raw,
+            }),
+            op: BoundWindow {
+                function: RangeFunction::QuantileOverTime(0.0),
+                window: RangeWindow {
+                    range_ms: RANGE_MS,
+                    offset_ms: 0,
+                    anchor_ms: None,
+                    modifier: None,
+                },
+                // The input is raw samples, so it has no grid of its own.
+                input_grid: None,
+                output_grid: Arc::clone(&grid),
+            },
+            parameter: Box::new(parameter(&grid)),
+        },
+        output,
+    })
+    .expect("a parameterized window is a legal tree");
+    (tree, grid)
+}
+
+/// `tree` through the wire a distributed plan travels: the node's own envelope, decoded again.
+fn round_tripped(tree: NativeTree) -> FusedSeries {
+    let node = fused(tree);
+    let bytes = node.serialize().expect("the node encodes");
+    FusedSeries::deserialize(&bytes).expect("the node decodes")
+}
+
+/// The wire encodes a grid by its spec, so the decoded parameter's grid is an instance of its own.
+/// Every point folds the one sample set all five windows hold, so only the point's own φ separates
+/// the answers: `time() / 600` is 0.5 through 0.9 at those points, and each answers differently.
+#[tokio::test]
+async fn a_round_tripped_parameterized_window_folds_each_point_with_its_own_parameter() {
+    let (tree, _) = parameterized_window_tree(GRID_LEN, |grid| {
+        let scalar = |value| NativeNode {
+            expr: NativeExpr::Scalar(BoundScalar { value }),
+            output: NativeType::Scalar(Arc::clone(grid)),
+        };
+        NativeNode {
+            expr: NativeExpr::Binary {
+                left: Box::new(NativeNode {
+                    expr: NativeExpr::EvalTime { date: None },
+                    output: NativeType::Scalar(Arc::clone(grid)),
+                }),
+                right: Box::new(scalar(600.0)),
+                matching: BinaryMatching {
+                    op: BinaryOp::Div,
+                    return_bool: false,
+                    labels: MatchingLabels::Ignoring(Vec::new()),
+                    cardinality: Cardinality::OneToOne,
+                    fill: FillValues::default(),
+                },
+            },
+            output: NativeType::Scalar(Arc::clone(grid)),
+        }
+    });
+    let samples = [
+        (250_000, 1.0),
+        (260_000, 2.0),
+        (270_000, 3.0),
+        (280_000, 4.0),
+        (290_000, 5.0),
+    ];
+    let exec = plan_of(
+        round_tripped(tree),
+        memory_exec(frames(&[series_chunk("web-1", &samples, true)])),
+    )
+    .expect("the decoded node runs");
+    let answer = rows(
+        &collect(exec, SessionContext::default().task_ctx())
+            .await
+            .expect("the decoded node answers"),
+    );
+    assert_eq!(
+        grid_timestamps(),
+        answer.iter().map(|row| row.0).collect::<Vec<_>>()
+    );
+    let values = answer
+        .iter()
+        .map(|row| row.1.expect("every grid point answers"))
+        .collect::<Vec<_>>();
+    let expected = [3.0, 3.4, 3.8, 4.2, 4.
```

**File**: `src/promql/src/native/canonicalize.rs` (modified, +13/-0)
```diff
@@ -160,6 +160,19 @@ fn rewrite(
             op: op.clone(),
             parameter: Box::new(rewrite(parameter, source_tags, source_metrics)?),
         },
+        NativeExpr::ParameterizedWindow {
+            input,
+            op,
+            parameter,
+        } => NativeExpr::ParameterizedWindow {
+            input: Box::new(canonical(
+                rewrite(input, source_tags, source_metrics)?,
+                source_tags,
+                source_metrics,
+            )),
+            op: op.clone(),
+            parameter: Box::new(rewrite(parameter, source_tags, source_metrics)?),
+        },
         NativeExpr::Vector { input, op } => NativeExpr::Vector {
             input: Box::new(canonical(
                 rewrite(input, source_tags, source_metrics)?,
```

**File**: `src/promql/src/native/canonicalize/tests.rs` (modified, +3/-0)
```diff
@@ -322,6 +322,9 @@ fn merges(tree: &NativeTree) -> usize {
             | NativeExpr::Vector { input, .. } => vec![input.as_ref()],
             NativeExpr::ParameterizedAggregate {
                 input, parameter, ..
+            }
+            | NativeExpr::ParameterizedWindow {
+                input, parameter, ..
             } => vec![input.as_ref(), parameter.as_ref()],
             NativeExpr::Binary { left, right, .. }
             | NativeExpr::Set { left, right, .. }
```

**File**: `src/promql/src/native/display.rs` (modified, +14/-2)
```diff
@@ -168,6 +168,10 @@ fn describe(node: &NativeNode) -> String {
             text
         }
         NativeExpr::Window { op, .. } => window(op),
+        // The bound `φ` is unused, so it is left out.
+        NativeExpr::ParameterizedWindow { op, .. } => {
+            format!("{}, parameter per point", unbound_window(op))
+        }
         NativeExpr::Merge { .. } => "canonical label-set merge".to_string(),
         NativeExpr::Timestamp { .. } => "evaluation time".to_string(),
         NativeExpr::Map { op, .. } => {
@@ -319,9 +323,13 @@ fn aggregate_name(kind: AggregateKind) -> &'static str {
 
 /// A window: what it runs, over which range, and where it lands.
 fn window(op: &BoundWindow) -> String {
+    format!("{} {}", function(op.function), unbound_window(op))
+}
+
+/// The window's range, offset, anchor and output grid, without the function folded over it.
+fn unbound_window(op: &BoundWindow) -> String {
     format!(
-        "{} [{}ms]{} offset {} anchor {} on grid {}",
-        function(op.function),
+        "[{}ms]{} offset {} anchor {} on grid {}",
         op.window.range_ms,
         match op.window.modifier {
             Some(modifier) => format!(" {} lookback {}ms", modifier.name(), modifier.before_ms()),
@@ -442,6 +450,7 @@ fn kind(expr: &NativeExpr) -> &'static str {
         NativeExpr::Scalar(_) => "Scalar",
         NativeExpr::Instant { .. } => "Instant",
         NativeExpr::Window { .. } => "Window",
+        NativeExpr::ParameterizedWindow { .. } => "ParameterizedWindow",
         NativeExpr::Merge { .. } => "Merge",
         NativeExpr::Map { .. } => "Map",
         NativeExpr::Timestamp { .. } => "Timestamp",
@@ -490,6 +499,9 @@ fn child_segments(node: &NativeNode) -> Vec<(&NativeNode, Cow<'static, str>)> {
         }
         NativeExpr::ParameterizedAggregate {
             input, parameter, ..
+        }
+        | NativeExpr::ParameterizedWindow {
+            input, parameter, ..
         } => {
             child(&mut children, "input", input);
             child(&mut children, "parameter", parameter);
```

**File**: `src/promql/src/native/execute.rs` (modified, +362/-86)
```diff
@@ -156,6 +156,30 @@ pub(crate) fn chunk_bytes_beside_samples(series: &Series) -> usize {
         .saturating_sub(std::mem::size_of::<Series>())
 }
 
+/// [`raw_bytes`] without the key, timestamp and sample buffers, the histogram tables it
+/// references and the chunk itself: its labels and its field descriptors. For [`HeldInput`], whose
+/// deque slot counts the struct and which bills those allocations once.
+fn raw_chunk_bytes_beside_allocations(chunk: &RawSeriesChunk) -> usize {
+    chunk
+        .metric
+        .as_ref()
+        .map_or(0, metric_bytes)
+        .saturating_add(fields_descriptor_bytes(&chunk.fields))
+}
+
+/// The bytes of a field collection's descriptors, without the Arrow buffers behind its samples.
+fn fields_descriptor_bytes(fields: &SeriesFields) -> usize {
+    fields
+        .iter()
+        .map(|field| {
+            field
+                .segments()
+                .len()
+                .saturating_mul(std::mem::size_of::<Samples>() + std::mem::size_of::<usize>())
+        })
+        .fold(0usize, usize::saturating_add)
+}
+
 /// The bytes one chunk retained by a binary operand holds: [`chunk_bytes_beside_samples`] plus the
 /// `Series` struct plus the rows its sample slices cover, so a series split into many slices of one
 /// buffer is not billed that buffer per chunk. Histogram tables are excluded; the operand bills
@@ -201,31 +225,36 @@ fn sample_slice_bytes(fields: &SeriesFields) -> usize {
         .fold(0usize, usize::saturating_add)
 }
 
-/// Every Arrow allocation (values and validity bitmaps) `series`' samples live in, once, with its
-/// bytes: full capacity plus one identity slot. A retained slice keeps its whole allocation
-/// resident, so it is billed in full.
+/// Every Arrow allocation (values and validity bitmaps) `fields`' samples live in, once, with its
+/// bytes: full capacity. A retained slice keeps its whole allocation resident, so it is billed in
+/// full.
 ///
 /// The identity is [`Buffer::data_ptr`], shared by every slice of one allocation; it stays unique
 /// while remembered because the retained chunk keeps the allocation alive.
-fn sample_allocations(series: &Series) -> Vec<(usize, usize)> {
+fn sample_allocations(fields: &SeriesFields) -> Vec<(usize, usize)> {
     let mut allocations = Vec::new();
-    for field in series.fields.iter() {
+    sample_allocations_into(fields, &mut allocations);
+    allocations
+}
+
+/// Adds [`sample_allocations`] of `fields` to `allocations`.
+fn sample_allocations_into(fields: &SeriesFields, allocations: &mut Vec<(usize, usize)>) {
+    for field in fields.iter() {
         for segment in field.segments() {
             match segment.dense() {
-                Some(DenseSamplesRef::Float(values)) => array_allocations(values, &mut allocations),
+                Some(DenseSamplesRef::Float(values)) => array_allocations(values, allocations),
                 Some(DenseSamplesRef::Histogram(histograms)) => {
-                    array_allocations(histograms.indices(), &mut allocations)
+                    array_allocations(histograms.indices(), allocations)
                 }
                 Some(DenseSamplesRef::Mixed(mixed)) => {
-                    array_allocations(mixed.floats(), &mut allocations);
-                    array_allocations(mixed.histograms().indices(), &mut allocations);
+                    array_allocations(mixed.floats(), allocations);
+                    array_allocations(mixed.histograms().indices(), allocations);
                 }
                 // `segments` hands out dense segments only, so a nested chunk never reaches here.
                 None => {}
             }
         }
     }
-    allocations
 }
 
 /// [`sample_allocations`] for a sample array's values and validity bitmap.
@@ -249,15 +278,14 @@ fn buffer_allocation(buffer: &Buffer, allocations: &mut Vec<(usize, usize)>) {
     if allocations.iter().any(|(seen, _)| *seen == identity) {
         return;
     }
-    allocations.push((identity, held.saturating_add(std::mem::size_of::<usize>())));
+    allocations.push((identity, held));
 }
 
-/// Every histogram table `series` references, once, with its [`table_bytes`] plus one identity
-/// slot. The identity is the `Arc`'s address, unique while the retained chunk keeps the table
-/// alive.
-fn table_allocations(series: &Series) -> Vec<(usize, usize)> {
+/// Every histogram table `fields` references, once, with its [`table_bytes`]. The identity is the
+/// `Arc`'s address, unique while the retained chunk keeps the table alive.
+fn table_allocations(fields: &SeriesFields) -> Vec<(usize, usize)> {
     let mut tables: Vec<(usize, usize)> = Vec::new();
-    for field in series.fields.iter() {
+    for field in fields.iter() {
         for segment in field.segments() {
             let table = match segment.dense() {
                 Some(DenseSamplesRef::Histogram(histograms)) => histograms.batch(),
@@ -268,23 +296,23 @@ fn table_allocations(series: &Series) ->
```

**File**: `src/promql/src/native/execute/tests.rs` (modified, +657/-5)
```diff
@@ -43,11 +43,11 @@ fn is_resources_exhausted(error: &DataFusionError) -> bool {
 }
 
 use super::{
-    BinaryRuntime, InputId, InputSlot, InstantRuntime, NativeChunk, NativeExecutionState,
-    NativeExecutor, NodeState, PairKernel, Reader, RetainedInput, RuntimeNode, RuntimeOp, Side,
-    SourceFacts, TreeBuilder, buffered_fields, buffered_time, evaluated_bytes, grid_chunk_bytes,
-    grid_end_ms, grid_position, map_chunk, map_workspace_bytes, raw_bytes, vector_series_with_k,
-    vector_workspace_bytes,
+    BinaryRuntime, HeldChunk, HeldInput, InputId, InputSlot, InstantRuntime, NativeChunk,
+    NativeExecutionState, NativeExecutor, NodeState, PairKernel, Reader, RetainedInput,
+    RuntimeNode, RuntimeOp, Side, SourceFacts, TreeBuilder, buffered_fields, buffered_time,
+    evaluated_bytes, grid_chunk_bytes, grid_end_ms, grid_position, map_chunk, map_workspace_bytes,
+    raw_bytes, vector_series_with_k, vector_workspace_bytes,
 };
 use crate::evaluated::EvaluatedChunk;
 use crate::extension_plan::FieldKind;
@@ -2081,6 +2081,9 @@ fn node_metrics(execution: &NativeExecutor) -> Vec<Weak<NodeMetrics>> {
             }
             | RuntimeOp::ParameterizedAggregate {
                 input, parameter, ..
+            }
+            | RuntimeOp::ParameterizedWindow {
+                input, parameter, ..
             } => {
                 walk(input, out);
                 if let Some(parameter) = parameter {
@@ -11616,6 +11619,655 @@ fn a_quantile_over_no_input_answers_nothing() {
     assert_eq!(pool.reserved(), 0);
 }
 
+/// A window folding a φ read at every point folds its one anchored window with that point's φ: a
+/// window holding 1, 2 and 3 answers the φ-quantile of each point's φ.
+///
+/// The φ is a whole grid of scalars, which only arrives once the input ended: the raw samples are
+/// read first, held, and folded when the φ is installed. The pool is empty again afterwards.
+#[test]
+fn a_parameterized_window_folds_its_window_with_each_points_parameter() {
+    let out = grid(0, 1_000, 3);
+    // One series of 1, 2 and 3 at 0s, 1s and 2s; the window is anchored at 2s and 10s wide, so it
+    // holds all three samples at every point.
+    let schema = raw_schema();
+    let rows = [(0, 1.0), (1_000, 2.0), (2_000, 3.0)];
+    let chunk = raw_chunk(
+        &schema,
+        &rows.iter().map(|(ts, _)| *ts).collect::<Vec<_>>(),
+        &rows.iter().map(|(_, value)| *value).collect::<Vec<_>>(),
+        true,
+    );
+    let quantiles = [0.0, 0.5, 1.0];
+    // The φ of each point, read from a second source: 0, 0.5 and 1.
+    let phi = evaluated_chunk_of(
+        &evaluated_schema(Arc::clone(&out)),
+        metric(),
+        0,
+        quantiles.iter().map(|quantile| Some(*quantile)).collect(),
+        true,
+    );
+    let tree = NativeTree::try_new(parameterized_window(
+        input(),
+        RangeFunction::QuantileOverTime(0.0),
+        10_000,
+        Some(2_000),
+        scalar_of(evaluated_input_with_source_index(Arc::clone(&out), 1)),
+        Arc::clone(&out),
+    ))
+    .expect("the fixture is a legal tree");
+    let pool = bounded_pool(1 << 20);
+    let mut execution = executor(&tree, Arc::clone(&pool));
+    execution.push_evaluated(InputId::new(1), phi).unwrap();
+    execution.push_raw(InputId::new(0), chunk).unwrap();
+    let output = execution.finish().unwrap();
+    assert_eq!(pool.reserved(), 0, "the fold left the pool holding input");
+    // The window holds 1, 2 and 3 at every point, so only the point's φ decides its answer.
+    assert_eq!(
+        decided(&output),
+        vec![(0, Some(1.0)), (1, Some(2.0)), (2, Some(3.0))]
+    );
+}
+
+/// A window folding `function` whose parameter is read at each output grid point, as
+/// `quantile_over_time(scalar(a), m[5m])` is bound.
+fn parameterized_window(
+    inner: NativeNode,
+    function: RangeFunction,
+    range_ms: i64,
+    anchor_ms: Option<i64>,
+    parameter: NativeNode,
+    output_grid: Arc<EvalGrid>,
+) -> NativeNode {
+    let fields = inner
+        .output
+        .samples()
+        .expect("a window reads samples")
+        .fields
+        .clone();
+    let output = NativeType::Samples(Arc::new(SeriesSchema {
+        fields,
+        eval_grid: Some(Arc::clone(&output_grid)),
+    }));
+    NativeNode {
+        expr: NativeExpr::ParameterizedWindow {
+            input: Box::new(inner),
+            op: BoundWindow {
+                function,
+                window: RangeWindow {
+                    range_ms,
+                    offset_ms: 0,
+                    anchor_ms,
+                    modifier: None,
+                },
+                input_grid: None,
+                output_grid,
+            },
+            parameter: Box::new(parameter),
+        },
+        output,
+    }
+}
+
+/// The scalar a window reads its per-point φ from is still reserved when the values are built, so
+/// the pool has to admit them beside it. A pool that cannot refuses the query 
```

**File**: `src/promql/src/native/plan.rs` (modified, +100/-31)
```diff
@@ -82,7 +82,7 @@ pub fn fused_output_tags(node: &NativeNode, source_tags: &[Vec<String>]) -> Opti
                 | InstantValue::InfoTimestamp => tags,
             })
         }
-        NativeExpr::Window { input, op } => {
+        NativeExpr::Window { input, op } | NativeExpr::ParameterizedWindow { input, op, .. } => {
             let tags = fused_output_tags(input, source_tags)?;
             Some(if op.function.drops_metric_name() {
                 without_metadata_labels(tags)
@@ -500,7 +500,8 @@ impl NativeNode {
             | NativeExpr::EvalTime { .. }
             | NativeExpr::VectorOf { .. }
             | NativeExpr::Timestamp { .. } => Some(FieldKind::Float),
-            NativeExpr::Window { input, op } => {
+            NativeExpr::Window { input, op }
+            | NativeExpr::ParameterizedWindow { input, op, .. } => {
                 let inner = kind_of(input)?;
                 (!op.function.yields_histograms())
                     .then_some(FieldKind::Float)
@@ -983,6 +984,14 @@ pub enum NativeExpr {
         op: BoundAggregate,
         parameter: Box<NativeNode>,
     },
+    /// A range function that reads a parameter at each output grid point, as
+    /// `quantile_over_time(scalar(a), m[5m])` does. `op` is a `QuantileOverTime` whose own φ is
+    /// ignored, and the window is replayed at every point of its output grid.
+    ParameterizedWindow {
+        input: Box<NativeNode>,
+        op: BoundWindow,
+        parameter: Box<NativeNode>,
+    },
 }
 
 /// One node of a bound tree.
@@ -1021,6 +1030,9 @@ impl NativeExpr {
             }
             | NativeExpr::ParameterizedAggregate {
                 input, parameter, ..
+            }
+            | NativeExpr::ParameterizedWindow {
+                input, parameter, ..
             } => vec![input, parameter],
             NativeExpr::Binary { left, right, .. } | NativeExpr::Set { left, right, .. } => {
                 vec![left, right]
@@ -1075,6 +1087,11 @@ impl NativeExpr {
                 op: op.clone(),
                 parameter: Box::new(next()),
             },
+            NativeExpr::ParameterizedWindow { op, .. } => NativeExpr::ParameterizedWindow {
+                input: Box::new(next()),
+                op: op.clone(),
+                parameter: Box::new(next()),
+            },
             NativeExpr::ParameterizedHistogram { op, parameters, .. } => {
                 NativeExpr::ParameterizedHistogram {
                     input: Box::new(next()),
@@ -1227,7 +1244,7 @@ pub fn duplicates_canonical_labels(
                 && !metadata_labels_keep_series_apart(input, source_tags, source_metrics))
                 || duplicates_canonical_labels(input, source_tags, source_metrics)
         }
-        NativeExpr::Window { input, op } => {
+        NativeExpr::Window { input, op } | NativeExpr::ParameterizedWindow { input, op, .. } => {
             (op.function.drops_metric_name()
                 && !metadata_labels_keep_series_apart(input, source_tags, source_metrics))
                 || duplicates_canonical_labels(input, source_tags, source_metrics)
@@ -1414,7 +1431,7 @@ fn drops_metadata_labels_over_one_metric(
             op.value == InstantValue::Timestamp && decided_by_the_keys(input)
         }
         NativeExpr::Timestamp { input } => decided_by_the_keys(input),
-        NativeExpr::Window { input, op } => {
+        NativeExpr::Window { input, op } | NativeExpr::ParameterizedWindow { input, op, .. } => {
             op.function.drops_metric_name() && decided_by_the_keys(input)
         }
         NativeExpr::ParameterizedMap { input, .. } => decided_by_the_keys(input),
@@ -1506,6 +1523,9 @@ fn single_source_metric(
             }
             NativeExpr::ParameterizedAggregate {
                 input, parameter, ..
+            }
+            | NativeExpr::ParameterizedWindow {
+                input, parameter, ..
             } => {
                 pending.push(input);
                 pending.push(parameter);
@@ -1543,7 +1563,9 @@ fn single_metric_name(node: &NativeNode, source_metrics: &[Option<Arc<str>>]) ->
         NativeExpr::Instant { input, op } if op.value != InstantValue::Timestamp => {
             single_metric_name(input, source_metrics)
         }
-        NativeExpr::Window { input, op } if !op.function.drops_metric_name() => {
+        NativeExpr::Window { input, op } | NativeExpr::ParameterizedWindow { input, op, .. }
+            if !op.function.drops_metric_name() =>
+        {
             single_metric_name(input, source_metrics)
         }
         NativeExpr::Map { input, op }
@@ -1563,9 +1585,11 @@ fn single_metric_name(node: &NativeNode, source_metrics: &[Option<Arc<str>>]) ->
 /// Whether `node` reads the whole input vector at a point rather than one series at a time.
 ///
 /// Aggregates, vector-vector binaries, sets, `info`, vector operations, `scalar()`, per-point
-/// `topk`/histogram functions and `Merge` do; so does a window over an input that may 
```

#### Recent Merged Pull Requests:
- **PR #11403** (2026-12-18): chore(ci): update compatibility versions (@killme2008)
- **PR #11402** (2026-12-18): feat: update dashboard to v0.14.10 (@sunchanglong)
- **PR #11401** (2026-12-18): refactor(mito2): clarify manifest remapping and codec naming (@WenyXu)
- **PR #11389** (2026-12-18): perf(mito2): index encoded Narthex dictionary bytes in place (@evenyag)
- **PR #11388** (2026-12-18): perf(mito2): submit each Narthex series block in one write (@evenyag)
- **PR #11387** (2026-12-18): perf(mito2): size and encode Narthex blocks by active tags (@evenyag)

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

## X. keep a WAL for the metadata of metric tables created with skip_wal

**RULE**:
When implementing operations in `src/common/meta/src/ddl/table_meta.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GreptimeTeam/greptimedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `02e91e2a`: keep a WAL for the metadata of metric tables created with skip_wal. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/common/meta/src/ddl/table_meta.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use store_api::metric_engine_consts::is_metric_engine;
        // A metric physical table always gets a WAL, as its metadata region writes to it. The data
        // region still skips the WAL through its own `skip_wal` option.
        let table_info = &task.table_info;
        let skip_wal = table_info.meta.options.skip_wal
            && !(is_metric_engine(&table_info.meta.engine) && table_info.is_physical_table());
        let region_wal_options = self.create_wal_options(&region_numbers, skip_wal).await?;

#[cfg(test)]
mod tests {
    use common_wal::options::WalOptions;
    use store_api::metric_engine_consts::PHYSICAL_TABLE_METADATA_KEY;

    use super::*;
    use crate::ddl::test_util::create_table::test_create_table_task;
    use crate::ddl::test_util::test_create_physical_table_task;
    use crate::kv_backend::memory::MemoryKvBackend;
    use crate::sequence::SequenceBuilder;
    use crate::wal_provider::WalProvider;

    fn skip_wal(mut task: CreateTableTask, physical: bool) -> CreateTableTask {
        let options = &mut task.table_info.meta.options;
        options.skip_wal = true;
        if physical {
            options
                .extra_options
                .
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        let region_wal_options = self
            .create_wal_options(&region_numbers, task.table_info.meta.options.skip_wal)
            .await?;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `02e91e2a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
