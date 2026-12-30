# Domain G — Architecture Intelligence: Architecture Intelligence: GreptimeTeam/greptimedb Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "GreptimeTeam/greptimedb",
  "source_url": "https://github.com/GreptimeTeam/greptimedb",
  "source_version": "bd64fcd2",
  "license": "Apache-2.0",
  "timestamp": "2026-12-30T15:27:17.105Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-greptimeteam-greptimedb",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb) (Revision: `bd64fcd2`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-30T15:27:17.105Z`  
> **Learning ID**: `learn-github-greptimeteam-greptimedb`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from GreptimeTeam/greptimedb:

# Forensic Learning Record (Deep Inspection): GreptimeTeam/greptimedb

> **Canonical Artifact**: `07_PROJECT_LEARNING/greptimeteam-greptimedb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T15:27:14.038Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GreptimeTeam/greptimedb`
- **Description**: The open-source observability database. One columnar engine for metrics, logs, and traces, on object storage.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6935 stars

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
use common_query::logical_plan::{is_lossless_substrait_type, is_substrait_encodable_expr};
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
    QueryOptionValueProviderRef,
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
/// a filter the remote side cannot evaluate or encode preserves correctness only if no
/// remote limit truncates the residual result.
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
            if !is_substrait_encodable_expr(expr)
                || !expr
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

/// Returns the `query.*` option resolver, or `None` before the frontend injects
/// it; `information_schema.session_variables` then omits those options.
pub fn query_option_value_provider(
    catalog_manager: &Weak<dyn CatalogManager>,
) -> Option<QueryOptionValueProviderRef> {
    catalog_manager
        .upgrade()?
        .as_any()
        .downcast_ref::<KvBackendCatalogManager>()?
        .query_option_value_provider()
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

#[cfg(unix)]
pub(crate) fn profiler_guard_builder() -> pprof::ProfilerGuardBuilder {
    let builder = pprof::ProfilerGuardBuilder::default().frequency(99);
    // `pprof` provides the blocklist only on these architectures.
    #[cfg(any(
        target_arch = "x86_64",
        target_arch = "aarch64",
        target_arch = "riscv64",
        target_arch = "loongarch64"
    ))]
    let builder = builder.blocklist(&["libc", "libgcc", "pthread", "vdso"]);
    builder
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

use std::future::Future;
use std::hash::Hash;
use std::time::Duration;

use dashmap::DashMap;
use dashmap::mapref::entry::Entry;
use tokio::sync::broadcast;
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

    /// Enqueues an item, retrying with the original payload if a worker retires.
    /// The callback starts the worker synchronously so cancellation cannot strand its receiver.
    ///
    /// # Panics
    ///
    /// Panics when creating or replacing a worker if `capacity` is zero or exceeds
    /// [`tokio::sync::Semaphore::MAX_PERMITS`].
    pub async fn submit(
        &self,
        key: &K,
        capacity: usize,
        mut item: T,
        mut start: impl FnMut(Sender<T>, Receiver<T>),
    ) where
        K: Clone,
    {
        loop {
            let (tx, rx) = self.get_or_create(key.clone(), capacity).await;
            if let Some(rx) = rx {
                start(tx.clone(), rx);
            }
            match tx.send(item).await {
                Ok(()) => return,
                Err(err) => item = err.0,
            }
        }
    }

    /// Executes one batch at a time, taking up to the channel capacity without
    /// waiting for more items. Submissions during execution form the next batch.
    ///
    /// Signal shutdown after stopping submissions. A signal or a closed
    /// shutdown channel closes admission and drains accepted sends, including
    /// outstanding permits, without interrupting an executing batch.
    ///
    /// On idle expiry, reserving the whole channel excludes both queued items
    /// and outstanding send permits. Close it while holding the reservation so
    /// a replacement can never execute alongside a draining worker.
    pub async fn run_serial_worker<F, Fut>(
        &self,
        key: K,
        tx: Sender<T>,
        mut rx: Receiver<T>,
        idle_timeout: Duration,
        mut shutdown: broadcast::Receiver<()>,
        mut execute: F,
    ) where
        F: FnMut(Vec<T>) -> Fut,
        Fut: Future<Output = ()>,
    {
        let capacity = tx.max_capacity();
        loop {
            let mut batch = Vec::new();
            tokio::select! {
                biased;
                _ = shutdown.recv(), if !rx.is_closed() => rx.close(),
                count = rx.recv_many(&mut batch, capacity) => {
                    if count == 0 {
                        break;
                    }
                    execute(batch).await;
                }
                _ = tokio::time::sleep(idle_timeout), if !rx.is_closed() => {
                    if let Ok(_reservation) = tx.try_reserve_many(capacity) {
                        rx.close();
                        break;
                    }
                }
            }
        }
        self.remove_if_same(&key, &tx).await;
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
    use std::time::Duration;

    use tokio::sync::{Barrier, broadcast, mpsc};

    use crate::worker_registry::WorkerRegistry;

    #[tokio::test]
    async fn test_submit_retries_after_blocked_send_loses_receiver() {
        let workers = WorkerRegistry::new();
        let (old, receiver) = workers.get_or_create(1, 1).await;
        old.send(1).await.unwrap();
        let mut replacement = None;
        {
            let send = workers.submit(&1, 1, 2, |_, rx| replacement = Some(rx));
            tokio::pin!(send);
            assert!(futures::poll!(&mut send).is_pending());
            drop(receiver);
            send.await;
        }
        assert_eq!(replacement.unwrap().recv().await, Some(2));
        assert!(!workers.remove_if_same(&1, &old).await);
    }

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
        let (second, _receiver) = mpsc::chann
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #11944** (2026-12-30): **refactor(mito2): extract RegionContext into its own module**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion  Follow-up to #11507. This is the base for #11943.  ## What's changed and what's your intention?  ### Problem  `ManifestContext` already shares region state and shutdown signals with background tasks. Its name only describes the manifest, and its implementation sits alongside `MitoRegion` in `region.rs`.  ### Change  - Rename `ManifestContext` and its reference alias to `RegionContext` and `RegionContextRef`. - Rename `manifest_ctx` handles to `region_ctx` in Mito2 and its tests. - Move the implementation to `region/context.rs` and re-export the types from the region module.  ### Non-goals  This PR keeps the existing manifest access and publication rules. #11943 encapsulates publication and fixes two error reporting cases.  ### Verification  - `git diff --check`, package formatting, license headers and enterprise license checks passed. - The `mito2` library tests and package Clippy passed with the `enterprise` feature enabled. - No references to `ManifestContext` or `manifest_ctx` remain in Mito2.  ### Why this approach  Separating the rename and module move lets reviewers inspect the publication changes in #11943 without the file move obscuring the diff.  ## PR Checklist Please convert it to a draft if some of the following conditions are not met.  - [x] I have written the necessary rustdoc comments. - [ ] I have added the necessary u

- **Issue #11942** (2026-12-30): **perf(mito2): stop building per-tag codecs for memtable scans [Backport release/v1.4]**
  *Symptoms*: Backport of #11928 to release/v1.4.  --- Original PR: #11928 Merged by: @killme2008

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

### Incident Patch 1: `c889c76a` (2026-12-30)
**Commit Message**: fix(meta): stop RDS election leaders before their lease expires (#11831)

* fix(meta): stop RDS election leaders before their lease expires

A PostgreSQL candidate took over as soon as it acquired the advisory
lock, which happens when the previous leader's session ends and can be
before that leader's lease expires. A PostgreSQL or MySQL leader that
could not reach the database kept acting as the leader until its next
campaign round failed, up to half a TTL plus the execution timeout after
its last renewal, past the lease expiry.

A leader now has a local deadline: the send time of its last successful
lease write plus the TTL, minus a small margin. is_leader() returns false
once the deadline passes, and campaign() announces the step-down at the
deadline even while a campaign round is blocked on the database. A PostgreSQL
candidate that acquires the lock waits for another node's unexpired
lease before it takes over.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(meta): change the RDS leader flag only on the campaign task

is_leader() announced the step-down from request threads. Its flag
change and event send are not atomic, so a renewal on the campaign task
could slip betwe

**File**: `src/common/meta/src/election/rds.rs` (modified, +190/-0)
```diff
@@ -17,9 +17,16 @@ pub mod mysql;
 #[cfg(feature = "pg_kvbackend")]
 pub mod postgres;
 
+use std::convert::Infallible;
+use std::sync::atomic::{AtomicBool, AtomicU64, Ordering};
+use std::time::Duration;
+
+use common_telemetry::warn;
 use common_time::Timestamp;
 use itertools::Itertools;
 use snafu::OptionExt;
+use tokio::sync::Notify;
+use tokio::time::Instant;
 
 use crate::election::LeaderKey;
 use crate::error::{Result, UnexpectedSnafu};
@@ -88,3 +95,186 @@ struct Lease {
     // `origin` is the original value of the lease, used for CAS.
     origin: String,
 }
+
+/// Taken off the leader deadline to cover the truncated expire time stored in the
+/// database and the clock rate difference between this node and the database.
+const LEADER_DEADLINE_MARGIN: Duration = Duration::from_millis(100);
+
+/// The latest time this node may act as the leader without another successful lease write.
+///
+/// The database computes the expire time of a lease from its own clock when it runs the
+/// write, which is no earlier than when this node sent it. Counting from the send time ends
+/// the deadline before another candidate can see the lease expire and take over, even
+/// while this node cannot reach the database to learn that.
+///
+/// The leader flag and leader change events are written only by the campaign task: the
+/// campaign rounds, [watch_leader_deadline] polled next to them, and `reset_campaign` after
+/// them. Readers use [LeaderDeadline::holds], which has no side effects.
+///
+/// A renewal sent before the deadline and finished after it continues the term: the write
+/// compares against the previous lease value, so no other candidate took over meanwhile.
+/// Readers see `holds` return false until the renewal is recorded, and subscribers may or
+/// may not see a `StepDown` and `Elected` pair for that interval.
+struct LeaderDeadline {
+    base: Instant,
+    /// Nanoseconds after `base`.
+    deadline: AtomicU64,
+    renewed: Notify,
+}
+
+impl LeaderDeadline {
+    fn new() -> Self {
+        Self {
+            base: Instant::now(),
+            deadline: AtomicU64::new(0),
+            renewed: Notify::new(),
+        }
+    }
+
+    /// Returns whether this node may act as the leader.
+    fn holds(&self, is_leader: &AtomicBool) -> bool {
+        is_leader.load(Ordering::Acquire) && !self.expired()
+    }
+
+    /// Moves the deadline after a lease write sent at `sent_at` with `lease_ttl_secs`
+    /// succeeded, and calls `elect` if this node is not the leader yet.
+    ///
+    /// Returns false for a write that finished after its own deadline. Such a write elects
+    /// nobody, since the lease may expire before this node could act on it, and the caller
+    /// must leave the campaign for [late_lease_write_backoff].
+    #[must_use]
+    fn record_lease_write(
+        &self,
+        sent_at: Instant,
+        lease_ttl_secs: u64,
+        is_leader: &AtomicBool,
+        elect: impl FnOnce(),
+    ) -> bool {
+        let deadline = (sent_at.saturating_duration_since(self.base)
+            + Duration::from_secs(lease_ttl_secs))
+        .saturating_sub(LEADER_DEADLINE_MARGIN);
+        self.deadline
+            .store(deadline.as_nanos() as u64, Ordering::Release);
+        // The watcher runs on this task, so it sees the flag `elect` sets below.
+        self.renewed.notify_one();
+        if self.expired() {
+            warn!("The lease write finished after the leader deadline");
+            return false;
+        }
+        if !is_leader.load(Ordering::Acquire) {
+            elect();
+        }
+        true
+    }
+
+    fn expired(&self) -> bool {
+        self.base.elapsed().as_nanos() as u64 >= self.deadline.load(Ordering::Acquire)
+    }
+
+    fn remaining(&self) -> Duration {
+        Duration::from_nanos(self.deadline.load(Ordering::Acquire))
+            .saturating_sub(self.base.elapsed())
+    }
+}
+
+/// How long a node stays out of the campaign after a late lease write. Its last lease
+/// expires within one TTL, and the other candidates, polling every half TTL, get at least
+/// two rounds after that.
+///
+/// A node whose writes keep finishing late never acts as the leader, but its valid lease
+/// (and the PostgreSQL lock) would keep a healthy candidate from taking over.
+fn late_lease_write_backoff(meta_lease_ttl: Duration) -> Duration {
+    meta_lease_ttl * 2
+}
+
+/// Calls `step_down` when the leader deadline passes, even while the campaign round is
+/// blocked on the database. Must be polled by the campaign task, next to the campaign rounds.
+async fn watch_leader_deadline(
+    deadline: &LeaderDeadline,
+    is_leader: &AtomicBool,
+    step_down: impl Fn(),
+) -> Infallible {
+    loop {
+        let renewed = deadline.renewed.notified();
+        if !is_leader.load(Ordering::Acquire) {
+            renewed.await;
+            continue;
+        }
+        if deadline.expired() {
+            warn!("Leader lease was not renewed before the local 
```

**File**: `src/common/meta/src/election/rds/mysql.rs` (modified, +302/-54)
```diff
@@ -16,17 +16,20 @@ use std::sync::Arc;
 use std::sync::atomic::{AtomicBool, Ordering};
 use std::time::Duration;
 
-use common_telemetry::{error, info, warn};
+use common_telemetry::{info, warn};
 use common_time::Timestamp;
 use snafu::{OptionExt, ResultExt, ensure};
 use sqlx::mysql::{MySqlArguments, MySqlDatabaseError, MySqlRow};
 use sqlx::pool::PoolConnection;
 use sqlx::query::Query;
 use sqlx::{AssertSqlSafe, Connection, MySql, MySqlConnection, MySqlPool, MySqlTransaction, Row};
 use tokio::sync::{Mutex, MutexGuard, broadcast};
-use tokio::time::MissedTickBehavior;
+use tokio::time::{Instant, MissedTickBehavior};
 
-use crate::election::rds::{LEASE_SEP, Lease, RdsLeaderKey, parse_value_and_expire_time};
+use crate::election::rds::{
+    LEASE_SEP, LeaderDeadline, Lease, RdsLeaderKey, late_lease_write_backoff,
+    parse_value_and_expire_time, watch_leader_deadline,
+};
 use crate::election::{
     Election, ElectionRef, LeaderChangeMessage, LeaderValue, MetasrvNodeInfo, listen_leader_change,
     send_leader_change_and_set_flags,
@@ -536,6 +539,7 @@ pub struct MySqlElection {
     leader_value: String,
     client: Mutex<ElectionMysqlClient>,
     is_leader: AtomicBool,
+    leader_deadline: LeaderDeadline,
     leader_infancy: AtomicBool,
     leader_watcher: broadcast::Sender<LeaderChangeMessage>,
     store_key_prefix: String,
@@ -560,6 +564,7 @@ impl MySqlElection {
             leader_value,
             client: Mutex::new(client),
             is_leader: AtomicBool::new(false),
+            leader_deadline: LeaderDeadline::new(),
             leader_infancy: AtomicBool::new(false),
             leader_watcher: tx,
             store_key_prefix,
@@ -587,7 +592,7 @@ impl Election for MySqlElection {
     type Leader = LeaderValue;
 
     fn is_leader(&self) -> bool {
-        self.is_leader.load(Ordering::Relaxed)
+        self.leader_deadline.holds(&self.is_leader)
     }
 
     fn in_leader_infancy(&self) -> bool {
@@ -684,27 +689,27 @@ impl Election for MySqlElection {
     }
 
     async fn campaign(&self) -> Result<()> {
-        let mut keep_alive_interval = tokio::time::interval(self.meta_lease_ttl / 2);
-        keep_alive_interval.set_missed_tick_behavior(MissedTickBehavior::Delay);
-        loop {
-            self.do_campaign().await?;
-            keep_alive_interval.tick().await;
+        tokio::select! {
+            result = self.campaign_rounds() => result,
+            never = watch_leader_deadline(
+                &self.leader_deadline,
+                &self.is_leader,
+                || self.notify_step_down(),
+            ) => match never {},
         }
     }
 
     async fn reset_campaign(&self) {
         info!("Resetting campaign");
         if self.is_leader.load(Ordering::Relaxed) {
-            if let Err(err) = self.step_down_without_lock().await {
-                error!(err; "Failed to step down without lock");
-            }
+            self.notify_step_down();
             info!("Step down without lock successfully, due to reset campaign");
         }
         self.client.lock().await.reset_client();
     }
 
     async fn leader(&self) -> Result<Self::Leader> {
-        if self.is_leader.load(Ordering::Relaxed) {
+        if self.is_leader() {
             Ok(self.leader_value.as_bytes().into())
         } else {
             let key = self.election_key();
@@ -713,6 +718,12 @@ impl Election for MySqlElection {
             let mut executor = Executor::Default(client);
             if let Some(lease) = self.get_value_with_lease(&key, &mut executor).await? {
                 ensure!(lease.expire_time > lease.current, ElectionNoLeaderSnafu);
+                // Our own lease outlives our local deadline; we cannot serve as the leader
+                // unless we were elected while reading it.
+                ensure!(
+                    lease.leader_value != self.leader_value || self.is_leader(),
+                    ElectionNoLeaderSnafu
+                );
                 Ok(lease.leader_value.as_bytes().into())
             } else {
                 ElectionNoLeaderSnafu.fail()
@@ -730,6 +741,15 @@ impl Election for MySqlElection {
 }
 
 impl MySqlElection {
+    async fn campaign_rounds(&self) -> Result<()> {
+        let mut keep_alive_interval = tokio::time::interval(self.meta_lease_ttl / 2);
+        keep_alive_interval.set_missed_tick_behavior(MissedTickBehavior::Delay);
+        loop {
+            self.do_campaign().await?;
+            keep_alive_interval.tick().await;
+        }
+    }
+
     /// Returns value, expire time and current time.
     async fn get_value_with_lease(
         &self,
@@ -876,41 +896,47 @@ impl MySqlElection {
                 .await?
         };
 
-        let is_leader = self.is_leader();
+        // Reads the flag, not `is_leader()`: a leader past its local deadline renews or
+        // steps down by the lease below.
+        let is_leader = self.is_leader.load(Ordering::Acquire);
         // If current leader value is
```

**File**: `src/common/meta/src/election/rds/postgres.rs` (modified, +493/-108)
```diff
@@ -21,11 +21,14 @@ use common_time::Timestamp;
 use deadpool_postgres::{Manager, Pool};
 use snafu::{OptionExt, ResultExt, ensure};
 use tokio::sync::{RwLock, broadcast};
-use tokio::time::MissedTickBehavior;
+use tokio::time::{Instant, MissedTickBehavior};
 use tokio_postgres::Row;
 use tokio_postgres::types::ToSql;
 
-use crate::election::rds::{LEASE_SEP, Lease, RdsLeaderKey, parse_value_and_expire_time};
+use crate::election::rds::{
+    LEASE_SEP, LeaderDeadline, Lease, RdsLeaderKey, late_lease_write_backoff,
+    parse_value_and_expire_time, watch_leader_deadline,
+};
 use crate::election::{
     Election, ElectionRef, LeaderChangeMessage, LeaderValue, MetasrvNodeInfo, listen_leader_change,
     send_leader_change_and_set_flags,
@@ -239,13 +242,24 @@ impl ElectionPgClient {
     }
 
     async fn reset_client(&mut self) -> Result<()> {
+        self.close_session();
+        self.maybe_init_client().await
+    }
+
+    fn session(&self) -> Result<&deadpool::managed::Object<Manager>> {
+        self.current.as_ref().context(UnexpectedSnafu {
+            err_msg: "The PostgreSQL election session is closed",
+        })
+    }
+
+    /// Ends the session, which releases its advisory locks.
+    fn close_session(&mut self) {
         if let Some(client) = self.current.take() {
             // Remove the connection from deadpool and drop it,
             // forcing TCP close and backend termination.
             let inner = deadpool::managed::Object::<deadpool_postgres::Manager>::take(client);
             drop(inner);
         }
-        self.maybe_init_client().await
     }
 
     async fn maybe_init_client(&mut self) -> Result<()> {
@@ -263,44 +277,35 @@ impl ElectionPgClient {
         Ok(())
     }
 
-    /// Returns the result of the query.
-    ///
-    /// # Panics
-    /// if `current` is `None`.
+    /// Fails if no session is open: another task may close it between its own
+    /// `maybe_init_client` and this call.
     async fn execute(&self, sql: &str, params: &[&(dyn ToSql + Sync)]) -> Result<u64> {
-        let result = tokio::time::timeout(
-            self.execution_timeout,
-            self.current.as_ref().unwrap().execute(sql, params),
-        )
-        .await
-        .map_err(|_| {
-            SqlExecutionTimeoutSnafu {
-                sql: sql.to_string(),
-                duration: self.execution_timeout,
-            }
-            .build()
-        })?;
+        let result =
+            tokio::time::timeout(self.execution_timeout, self.session()?.execute(sql, params))
+                .await
+                .map_err(|_| {
+                    SqlExecutionTimeoutSnafu {
+                        sql: sql.to_string(),
+                        duration: self.execution_timeout,
+                    }
+                    .build()
+                })?;
 
         result.context(PostgresExecutionSnafu { sql })
     }
 
-    /// Returns the result of the query.
-    ///
-    /// # Panics
-    /// if `current` is `None`.
+    /// Fails if no session is open, see [Self::execute].
     async fn query(&self, sql: &str, params: &[&(dyn ToSql + Sync)]) -> Result<Vec<Row>> {
-        let result = tokio::time::timeout(
-            self.execution_timeout,
-            self.current.as_ref().unwrap().query(sql, params),
-        )
-        .await
-        .map_err(|_| {
-            SqlExecutionTimeoutSnafu {
-                sql: sql.to_string(),
-                duration: self.execution_timeout,
-            }
-            .build()
-        })?;
+        let result =
+            tokio::time::timeout(self.execution_timeout, self.session()?.query(sql, params))
+                .await
+                .map_err(|_| {
+                    SqlExecutionTimeoutSnafu {
+                        sql: sql.to_string(),
+                        duration: self.execution_timeout,
+                    }
+                    .build()
+                })?;
 
         result.context(PostgresExecutionSnafu { sql })
     }
@@ -311,6 +316,7 @@ pub struct PgElection {
     leader_value: String,
     pg_client: RwLock<ElectionPgClient>,
     is_leader: AtomicBool,
+    leader_deadline: LeaderDeadline,
     leader_infancy: AtomicBool,
     leader_watcher: broadcast::Sender<LeaderChangeMessage>,
     store_key_prefix: String,
@@ -351,6 +357,7 @@ impl PgElection {
             leader_value,
             pg_client: RwLock::new(pg_client),
             is_leader: AtomicBool::new(false),
+            leader_deadline: LeaderDeadline::new(),
             leader_infancy: AtomicBool::new(false),
             leader_watcher: tx,
             store_key_prefix,
@@ -378,7 +385,7 @@ impl Election for PgElection {
     type Leader = LeaderValue;
 
     fn is_leader(&self) -> bool {
-        self.is_leader.load(Ordering::Relaxed)
+        self.leader_deadline.holds(&self.is_leader)
     }
 
     fn in_leader_infancy(&self) -> bool {
@@ -446,6 +453,58 @@ impl Election for PgElection {
         Ok(valid_candidates)
     }
 
+   
```

---

### Incident Patch 2: `30adb780` (2026-12-30)
**Commit Message**: build: trim proc-macro/build deps, dev debuginfo, and Send/Sync checks (#11899)

* build(common-macro): drop greptime-proto and once_cell from proc-macro deps

Replace greptime-proto enum references in ToRow/IntoRow/Schema derives with wire-frozen local discriminants and move greptime-proto to dev-dependencies, reducing common-macro normal host dependencies from 94 crates to 4. Add discriminant parity tests against greptime-proto.

Signed-off-by: Lei, HUANG <[REDACTED_EMAIL]>

* build(common-version): remove git2 and cargo-manifest build-dependencies

Rewrite src/common/version/build.rs with std and the git CLI, removing libgit2-sys (31s C build), git2, and cargo-manifest from build-dependencies and Cargo.lock.

Signed-off-by: Lei, HUANG <[REDACTED_EMAIL]>

* build(deps): remove test/mock dependency leaks and trim derive_more features

Move mockall (index) and common-test-util (puffin) to dev-dependencies, gate #[mockall::automock] and MockFileAccessor under #[cfg(test)], remove testing feature leaks from mito2/common-meta/cli normal dependencies, make mito2's dotenv optional under feature test, and narrow workspace derive_more features from full to [debug, display, eq].

Signed-of

**File**: `Cargo.lock` (modified, +0/-41)
```diff
@@ -1472,17 +1472,6 @@ dependencies = [
  "rustix 1.0.7",
 ]
 
-[[package]]
-name = "cargo-manifest"
-version = "0.19.1"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "a1d8af896b707212cd0e99c112a78c9497dd32994192a463ed2f7419d29bd8c6"
-dependencies = [
- "serde",
- "thiserror 2.0.21",
- "toml 0.8.23",
-]
-
 [[package]]
 name = "cast"
 version = "0.3.0"
@@ -2455,7 +2444,6 @@ name = "common-macro"
 version = "1.4.0-beta.1"
 dependencies = [
  "greptime-proto",
- "once_cell",
  "proc-macro2",
  "quote",
  "syn 2.0.117",
@@ -2854,9 +2842,7 @@ dependencies = [
 name = "common-version"
 version = "1.4.0-beta.1"
 dependencies = [
- "cargo-manifest",
  "const_format",
- "git2",
  "serde",
 ]
 
@@ -6031,19 +6017,6 @@ dependencies = [
  "stable_deref_trait",
 ]
 
-[[package]]
-name = "git2"
-version = "0.20.4"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "7b88256088d75a56f8ecfa070513a775dd9107f6530ef14919dac831af9cfe2b"
-dependencies = [
- "bitflags 2.12.1",
- "libc",
- "libgit2-sys",
- "log",
- "url",
-]
-
 [[package]]
 name = "glob"
 version = "0.3.2"
@@ -7919,18 +7892,6 @@ dependencies = [
  "cc",
 ]
 
-[[package]]
-name = "libgit2-sys"
-version = "0.18.3+1.9.2"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "c9b3acc4b91781bb0b3386669d325163746af5f6e4f73e6d2d630e09a35f3487"
-dependencies = [
- "cc",
- "libc",
- "libz-sys",
- "pkg-config",
-]
-
 [[package]]
 name = "libloading"
 version = "0.8.8"
@@ -8006,7 +7967,6 @@ source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "8b70e7a7df205e92a1a4cd9aaae7898dac0aa555503cc0a649494d0d60e7651d"
 dependencies = [
  "cc",
- "libc",
  "pkg-config",
  "vcpkg",
 ]
@@ -15562,7 +15522,6 @@ version = "0.8.23"
 source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "dc1beb996b9d83529a9e75c17a1686767d148d70663143c7854d8b4a09ced362"
 dependencies = [
- "indexmap 2.14.2",
  "serde",
  "serde_spanned",
  "toml_datetime",
```

**File**: `Cargo.toml` (modified, +11/-1)
```diff
@@ -168,7 +168,7 @@ datasketches = { git = "https://github.com/WenyXu/datasketches-rust.git", rev =
 deadpool = "0.12"
 deadpool-postgres = "0.14"
 derive_builder = "0.20"
-derive_more = { version = "2.1", features = ["full"] }
+derive_more = { version = "2.1", features = ["debug", "display", "eq"] }
 dotenv = "0.15"
 either = "1.15"
 etcd-client = { version = "0.17", features = [
@@ -459,6 +459,16 @@ pprof = { git = "https://github.com/tikv/pprof-rs", rev = "01cff82dbe6fe110a707b
 # includes the fix. See GreptimeTeam/jemalloc#1.
 tikv-jemalloc-sys = { git = "https://github.com/GreptimeTeam/jemallocator", rev = "e254a7eaf13a9ede04953ddefd173b5303018530" }
 
+[profile.dev]
+# Keep file and line numbers in backtraces while cutting DWARF size, disk usage,
+# and debug link times substantially. Override with CARGO_PROFILE_DEV_DEBUG=2 when
+# full variable-level DWARF is needed for gdb/lldb.
+debug = "line-tables-only"
+
+[profile.dev.package."*"]
+# Omit debug info for third-party dependencies in dev builds.
+debug = 0
+
 [profile.release]
 debug = 1
 
```

**File**: `docs/style-guide.md` (modified, +7/-0)
```diff
@@ -134,3 +134,10 @@ error!(e; "Failed to do something");
 - Avoid manual `unsafe impl Send` or `unsafe impl Sync`. Prefer expressing the
   required bounds in trait declarations or redesigning ownership so Rust can
   derive the auto traits safely.
+- Narrow compile-time exception: explicit `unsafe impl Send` / `unsafe impl Sync`
+  is permitted on large non-generic error enums (via `#[stack_trace_debug]`) or
+  high-fanout hub types when `-Zself-profile` shows repeated `rustc` auto-trait
+  obligation traversal is a material compile-time bottleneck. Each such impl
+  must include a `SAFETY` comment and an accompanying compile-time `const`
+  assertion that exhaustively destructures every field and variant (no `..` or
+  `_` wildcards) and checks the corresponding `Send` / `Sync` bounds.
```

**File**: `src/cli/Cargo.toml` (modified, +1/-1)
```diff
@@ -21,7 +21,7 @@ async-trait.workspace = true
 base64.workspace = true
 chrono.workspace = true
 clap.workspace = true
-client = { workspace = true, features = ["testing"] }
+client.workspace = true
 common-base.workspace = true
 common-catalog.workspace = true
 common-datasource.workspace = true
```

**File**: `src/common/error/src/ext.rs` (modified, +23/-0)
```diff
@@ -231,6 +231,29 @@ pub trait ErrorExt: StackError {
     }
 }
 
+/// Error stack trait implemented by `#[common_macro::stack_trace_debug]`.
+///
+/// Non-generic error enums annotated with `#[stack_trace_debug]` must have all
+/// variant fields implement `Send + Sync`, even if a field attempts to shadow
+/// internal macro identifiers:
+///
+/// ```compile_fail,E0277
+/// use std::any::Any;
+/// use std::rc::Rc;
+///
+/// use common_macro::stack_trace_debug;
+/// use snafu::Snafu;
+///
+/// #[derive(Snafu)]
+/// #[stack_trace_debug]
+/// enum NonSendError {
+///     #[snafu(display("example"))]
+///     Shadowing {
+///         __assert_send_sync: fn(&dyn Any),
+///         data: Rc<()>,
+///     },
+/// }
+/// ```
 pub trait StackError: std::error::Error {
     fn debug_fmt(&self, layer: usize, buf: &mut Vec<String>);
 
```

**File**: `src/common/macro/Cargo.toml` (modified, +1/-2)
```diff
@@ -11,8 +11,6 @@ proc-macro = true
 workspace = true
 
 [dependencies]
-greptime-proto.workspace = true
-once_cell.workspace = true
 proc-macro2 = "1.0.66"
 quote = "1.0"
 syn = { version = "2.0", features = [
@@ -21,3 +19,4 @@ syn = { version = "2.0", features = [
 ] }
 
 [dev-dependencies]
+greptime-proto.workspace = true
```

**File**: `src/common/macro/src/row/attribute.rs` (modified, +7/-22)
```diff
@@ -12,9 +12,6 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
-use std::collections::HashMap;
-
-use once_cell::sync::Lazy;
 use syn::meta::ParseNestedMeta;
 use syn::spanned::Spanned;
 use syn::{Attribute, LitStr, Meta, Result};
@@ -63,18 +60,6 @@ pub(crate) fn parse_column_attribute(attr: &Attribute) -> Result<ColumnAttribute
     }
 }
 
-type ParseColumnAttributeField = fn(&ParseNestedMeta, &mut ColumnAttribute) -> Result<()>;
-
-static PARSE_COLUMN_ATTRIBUTE_FIELDS: Lazy<HashMap<&str, ParseColumnAttributeField>> =
-    Lazy::new(|| {
-        HashMap::from([
-            (META_KEY_NAME, parse_name_field as _),
-            (META_KEY_DATATYPE, parse_datatype_field as _),
-            (META_KEY_SEMANTIC, parse_semantic_field as _),
-            (META_KEY_SKIP, parse_skip_field as _),
-        ])
-    });
-
 fn parse_name_field(meta: &ParseNestedMeta<'_>, attribute: &mut ColumnAttribute) -> Result<()> {
     let value = meta.value()?;
     let s: LitStr = value.parse()?;
@@ -116,11 +101,11 @@ fn parse_column_attribute_field(
     let Some(ident) = meta.path.get_ident() else {
         return Err(meta.error(format!("expected `{META_KEY_COL}({META_KEY_NAME} = \"...\", {META_KEY_DATATYPE} = \"...\", {META_KEY_SEMANTIC} = \"...\")`")));
     };
-    let Some(parse_column_attribute) =
-        PARSE_COLUMN_ATTRIBUTE_FIELDS.get(ident.to_string().as_str())
-    else {
-        return Err(meta.error(format!("unexpected attribute: {ident}")));
-    };
-
-    parse_column_attribute(meta, attribute)
+    match ident.to_string().as_str() {
+        META_KEY_NAME => parse_name_field(meta, attribute),
+        META_KEY_DATATYPE => parse_datatype_field(meta, attribute),
+        META_KEY_SEMANTIC => parse_semantic_field(meta, attribute),
+        META_KEY_SKIP => parse_skip_field(meta, attribute),
+        _ => Err(meta.error(format!("unexpected attribute: {ident}"))),
+    }
 }
```

**File**: `src/common/macro/src/row/schema.rs` (modified, +8/-116)
```diff
@@ -12,16 +12,14 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
-use greptime_proto::v1::ColumnDataTypeExtension;
-use greptime_proto::v1::column_data_type_extension::TypeExt;
 use proc_macro2::{Span, TokenStream as TokenStream2};
 use quote::quote;
 use syn::spanned::Spanned;
 use syn::{DeriveInput, Result};
 
 use crate::row::utils::{
-    ColumnDataTypeWithExtension, ParsedField, convert_semantic_type_to_proto_semantic_type,
-    extract_struct_fields, get_column_data_type, parse_fields_from_fields_named,
+    ColumnDataTypeExtension, ColumnDataTypeWithExtension, JSON_TYPE_EXTENSION_JSON_BINARY,
+    ParsedField, extract_struct_fields, get_column_data_type, parse_fields_from_fields_named,
 };
 use crate::row::{META_KEY_COL, META_KEY_DATATYPE};
 
@@ -67,10 +65,10 @@ fn impl_schema_method(fields: &[ParsedField<'_>]) -> Result<TokenStream2> {
             let name = syn::LitStr::new(&name, ident.span());
             let column_data_type =
                 syn::LitInt::new(&(data_type as i32).to_string(), ident.span());
-            let semantic_type_val = convert_semantic_type_to_proto_semantic_type(column_attribute.semantic_type) as i32;
+            let semantic_type_val = column_attribute.semantic_type as i32;
             let semantic_type = syn::LitInt::new(&semantic_type_val.to_string(), ident.span());
             let extension = match extension {
-                Some(ext) => column_data_type_extension_to_tokens(&ext, ident.span()),
+                Some(ext) => column_data_type_extension_to_tokens(ext, ident.span()),
                 None => quote! { None },
             };
 
@@ -94,123 +92,17 @@ fn impl_schema_method(fields: &[ParsedField<'_>]) -> Result<TokenStream2> {
 }
 
 fn column_data_type_extension_to_tokens(
-    extension: &ColumnDataTypeExtension,
+    extension: ColumnDataTypeExtension,
     span: Span,
 ) -> TokenStream2 {
-    match extension.type_ext.as_ref() {
-        Some(TypeExt::DecimalType(ext)) => {
-            let precision = syn::LitInt::new(&ext.precision.to_string(), span);
-            let scale = syn::LitInt::new(&ext.scale.to_string(), span);
-            quote! {
-                Some(ColumnDataTypeExtension {
-                    type_ext: Some(TypeExt::DecimalType(DecimalTypeExtension {
-                        precision: #precision,
-                        scale: #scale,
-                    })),
-                })
-            }
-        }
-        Some(TypeExt::JsonType(ext)) => {
-            let json_type = syn::LitInt::new(&ext.to_string(), span);
+    match extension {
+        ColumnDataTypeExtension::JsonBinary => {
+            let json_type = syn::LitInt::new(&JSON_TYPE_EXTENSION_JSON_BINARY.to_string(), span);
             quote! {
                 Some(ColumnDataTypeExtension {
                     type_ext: Some(TypeExt::JsonType(#json_type)),
                 })
             }
         }
-        Some(TypeExt::VectorType(ext)) => {
-            let dim = syn::LitInt::new(&ext.dim.to_string(), span);
-            quote! {
-                Some(ColumnDataTypeExtension {
-                    type_ext: Some(TypeExt::VectorType(VectorTypeExtension { dim: #dim })),
-                })
-            }
-        }
-        Some(TypeExt::ListType(ext)) => {
-            let datatype = syn::LitInt::new(&ext.datatype.to_string(), span);
-            let datatype_extension = ext
-                .datatype_extension
-                .as_deref()
-                .map(|ext| column_data_type_extension_to_tokens(ext, span))
-                .unwrap_or_else(|| quote! { None });
-            quote! {
-                Some(ColumnDataTypeExtension {
-                    type_ext: Some(TypeExt::ListType(Box::new(ListTypeExtension {
-                        datatype: #datatype,
-                        datatype_extension: #datatype_extension,
-                    }))),
-                })
-            }
-        }
-        Some(TypeExt::StructType(ext)) => {
-            let fields = ext.fields.iter().map(|field| {
-                let field_name = &field.name;
-                let datatype = syn::LitInt::new(&field.datatype.to_string(), span);
-                let datatype_extension = field
-                    .datatype_extension
-                    .as_ref()
-                    .map(|ext| column_data_type_extension_to_tokens(ext, span))
-                    .unwrap_or_else(|| quote! { None });
-                quote! {
-                    greptime_proto::v1::StructField {
-                        name: #field_name.to_string(),
-                        datatype: #datatype,
-                        datatype_extension: #datatype_extension,
-                    }
-                }
-            });
-            quote! {
-                Some(ColumnDataTypeExtension {
-                    type_ext: Some(TypeExt::StructType(StructTypeExtension {
-                        fields: vec![#(#fields),*],
-          
```

---

### Incident Patch 3: `130cdc1a` (2026-12-30)
**Commit Message**: ci: require the DataFusion pin to live on a merged fork branch (#10327)

* ci: require the DataFusion pin to live on a merged fork branch

The pin in this PR was `cc5534492`, the head of GreptimeTeam/datafusion#37's PR
branch rather than a commit on `greptimedb-55.1-thin-fork`. Nothing enforced
that, so bumping to the branch head silently dropped #37 and GT's
`partition_pruning_cast` regression came back.

Add `scripts/check-datafusion-pin.sh` and a job in `check-git-deps.yml` that
fails when the pinned revision is not an ancestor of an allowed branch. The
branch is configured per workflow through `DATAFUSION_ALLOWED_BRANCHES`, so a
branch that has to pin somewhere else changes the value instead of the check.

The job runs on `main` and `release/v*` whenever `Cargo.toml` or the script
changes. It fails closed on ambiguity: several different pins, an unreachable
API, or a commit that has diverged from the branch all fail.

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* ci: parse DataFusion pins as TOML and isolate the ancestry check

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* ci: recognize equivalent DataFusion URLs only in Cargo dependency tables

Signed-off-by: discord9 <[REDACT

**File**: `.github/actions/github-script-tests/action.yml` (modified, +3/-0)
```diff
@@ -57,3 +57,6 @@ runs:
         python3 tests/perf/test_ci_runner_scripts.py
         python3 tests/perf/test_agent_observability_summary.py
         python3 tests/perf/test_tracesbench_summary.py
+    - name: Run DataFusion pin check tests
+      shell: bash
+      run: python3 scripts/check-datafusion-pin-test.py
```

**File**: `.github/workflows/check-datafusion-pin.yml` (added, +33/-0)
```diff
@@ -0,0 +1,33 @@
+name: Check DataFusion Pin
+
+on:
+    pull_request:
+        types: [opened, synchronize, reopened, ready_for_review]
+        branches: [main, 'release/v*']
+        paths:
+            - 'Cargo.toml'
+            - 'scripts/check-datafusion-pin.py'
+    push:
+        branches: [main, 'release/v*']
+        paths:
+            - 'Cargo.toml'
+            - 'scripts/check-datafusion-pin.py'
+
+permissions:
+    contents: read
+
+jobs:
+    check-datafusion-pin:
+        if: ${{ github.event_name != 'pull_request' || github.event.pull_request.draft == false }}
+        runs-on: ubuntu-latest
+
+        steps:
+            - name: Checkout repository
+              uses: actions/checkout@v6
+              with:
+                  persist-credentials: false
+
+            - name: Check the DataFusion pin is on an allowed fork branch
+              env:
+                  GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
+              run: python3 scripts/check-datafusion-pin.py Cargo.toml
```

**File**: `scripts/check-datafusion-pin-test.py` (added, +178/-0)
```diff
@@ -0,0 +1,178 @@
+# Copyright 2023 Greptime Team
+#
+# Licensed under the Apache License, Version 2.0 (the "License");
+# you may not use this file except in compliance with the License.
+# You may obtain a copy of the License at
+#
+#     http://www.apache.org/licenses/LICENSE-2.0
+#
+# Unless required by applicable law or agreed to in writing, software
+# distributed under the License is distributed on an "AS IS" BASIS,
+# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+# See the License for the specific language governing permissions and
+# limitations under the License.
+
+import importlib.util
+import io
+import json
+import os
+import tempfile
+import textwrap
+import unittest
+from pathlib import Path
+from unittest import mock
+
+SCRIPT_PATH = Path(__file__).resolve().parent / "check-datafusion-pin.py"
+
+spec = importlib.util.spec_from_file_location("check_datafusion_pin", SCRIPT_PATH)
+checker = importlib.util.module_from_spec(spec)
+spec.loader.exec_module(checker)
+
+REV = "cc5534492d5408831395609cdafb6520c7d514b7"
+OTHER_REV = "1a30dcbfc215923ed8de0e80d8d9dbe1fc7917b6"
+FORK = "https://github.com/GreptimeTeam/datafusion"
+FORK_GIT = f"{FORK}.git"
+PATCH = "[patch.crates-io]\ndatafusion = "
+TOPIC_PIN = f'{{ git = "{FORK_GIT}", branch = "topic" }}'
+
+
+def run_cli(source, fetch="ahead", env=None):
+    with tempfile.TemporaryDirectory() as temp_dir:
+        path = Path(temp_dir) / "Cargo.toml"
+        path.write_text(textwrap.dedent(source).lstrip(), encoding="utf-8")
+        stdout, stderr = io.StringIO(), io.StringIO()
+        environ = {"DATAFUSION_ALLOWED_BRANCHES": "", "DATAFUSION_REPO": "", "GITHUB_TOKEN": ""}
+        environ.update(env or {})
+        with mock.patch.dict(os.environ, environ):
+            if callable(fetch):
+                patcher = mock.patch.object(checker, "fetch_compare_status", side_effect=fetch)
+            else:
+                patcher = mock.patch.object(checker, "fetch_compare_status", return_value=fetch)
+            with patcher as mocked, mock.patch("sys.stdout", stdout), mock.patch("sys.stderr", stderr):
+                code = checker.main([str(path)])
+        return code, stdout.getvalue(), stderr.getvalue(), mocked
+
+
+PIN_ERROR_CASES = [
+    ("missing-rev", PATCH + f'{{ git = "{FORK_GIT}" }}', "patch.crates-io.datafusion: missing `rev`"),
+    ("short-rev", PATCH + f'{{ git = "{FORK_GIT}", rev = "{REV[:12]}" }}', "patch.crates-io.datafusion: `rev` must be a full 40-character commit hash"),
+    ("branch-only", PATCH + TOPIC_PIN, "patch.crates-io.datafusion: `branch` pins are not allowed"),
+    ("branch-https-port", PATCH + '{ git = "https://github.com:443/GreptimeTeam/datafusion.git", branch = "topic" }', "patch.crates-io.datafusion: `branch` pins are not allowed"),
+    ("branch-ssh", PATCH + '{ git = "ssh://git@github.com/GreptimeTeam/datafusion.git", branch = "topic" }', "patch.crates-io.datafusion: `branch` pins are not allowed"),
+    ("branch-dot-segment", PATCH + '{ git = "https://github.com/GreptimeTeam/./datafusion.git", branch = "topic" }', "patch.crates-io.datafusion: `branch` pins are not allowed"),
+    ("branch-trailing-space", PATCH + '{ git = "https://github.com/GreptimeTeam/datafusion.git ", branch = "topic" }', "patch.crates-io.datafusion: `branch` pins are not allowed"),
+    ("tag", PATCH + f'{{ git = "{FORK_GIT}", rev = "{REV}", tag = "v1" }}', "patch.crates-io.datafusion: `tag` pins are not allowed"),
+    ("mixed-revisions", PATCH + f'{{ git = "{FORK_GIT}", rev = "{REV}" }}\ndatafusion-common = {{ git = "{FORK}", rev = "{OTHER_REV}" }}', "2 different revisions are pinned"),
+    ("workspace-dependencies", f"[workspace.dependencies]\ndatafusion = {TOPIC_PIN}", "workspace.dependencies.datafusion: `branch` pins are not allowed"),
+    ("patch-table", f'[patch.crates-io.datafusion]\ngit = "{FORK_GIT}"\nbranch = "topic"', "patch.crates-io.datafusion: `branch` pins are not allowed"),
+    ("replace-table", f'[replace]\n"datafusion:55.1.0" = {TOPIC_PIN}', "replace.datafusion:55.1.0: `branch` pins are not allowed"),
+]
+
+VALID_CASES = [
+    ("inline-patch", PATCH + f'{{ git = "{FORK_GIT}", rev = "{REV}" }}', "PASS", True),
+    ("mixed-case-sha", PATCH + f'{{ git = "{FORK_GIT}", rev = "{REV.upper()}" }}\ndatafusion-common = {{ git = "{FORK}", rev = "{REV}" }}', "PASS", True),
+    ("multiline-patch", f'[patch.crates-io.datafusion]\ngit = "{FORK}"\nrev = "{REV}"', "PASS", True),
+    ("metadata-ignored", f'[workspace.metadata.example]\ndatafusion = {{ git = "{FORK_GIT}" }}', "nothing to check", False),
+    ("metadata-with-pin", PATCH + f'{{ git = "{FORK}", rev = "{REV}" }}\n[workspace.metadata.example]\ndatafusion = {TOPIC_PIN}', "PASS", True),
+    ("no-fork", f'[patch.crates-io]\nsubstrait = {{ git = "https://github.com/GreptimeTeam/substrait-rs.git", rev = "{OTHER_REV}" }}', "nothing to check", False),
+]
+
+
+class PinTest(unittest.TestCase):
+    def test_invalid_pins_fail_with_diagnostics_an
```

**File**: `scripts/check-datafusion-pin.py` (added, +243/-0)
```diff
@@ -0,0 +1,243 @@
+# Copyright 2023 Greptime Team
+#
+# Licensed under the Apache License, Version 2.0 (the "License");
+# you may not use this file except in compliance with the License.
+# You may obtain a copy of the License at
+#
+#     http://www.apache.org/licenses/LICENSE-2.0
+#
+# Unless required by applicable law or agreed to in writing, software
+# distributed under the License is distributed on an "AS IS" BASIS,
+# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+# See the License for the specific language governing permissions and
+# limitations under the License.
+
+"""Verify DataFusion fork pins point at a full commit on an allowed branch.
+
+Usage: python3 scripts/check-datafusion-pin.py [Cargo.toml]
+Requires Python 3.11+ (tomllib).
+
+Environment:
+    DATAFUSION_ALLOWED_BRANCHES  comma/space separated allowed branch names
+    DATAFUSION_REPO              GitHub owner/repo of the DataFusion fork
+    GITHUB_TOKEN                 token for the GitHub compare API; without it
+                                 the local `gh` CLI is used
+"""
+
+import json
+import os
+import posixpath
+import re
+import shutil
+import subprocess
+import sys
+import tomllib
+import urllib.error
+import urllib.parse
+import urllib.request
+
+DEFAULT_REPO = "GreptimeTeam/datafusion"
+DEFAULT_ALLOWED_BRANCHES = "greptimedb-55.1-thin-fork"
+FULL_REV = re.compile(r"[0-9a-fA-F]{40}")
+PASS_STATUSES = frozenset({"ahead", "identical"})
+
+
+class PinError(ValueError):
+    pass
+
+
+class CompareError(RuntimeError):
+    pass
+
+
+def is_fork_url(url, repo):
+    try:
+        parsed = urllib.parse.urlsplit(url.strip())
+    except ValueError:
+        return False
+    hostname = (parsed.hostname or "").lower()
+    path = posixpath.normpath(urllib.parse.unquote(parsed.path)).lower()
+    if path.endswith(".git"):
+        path = path[: -len(".git")]
+    return hostname == "github.com" and path == f"/{repo}".lower()
+
+
+def dependency_tables(manifest):
+    workspace = manifest.get("workspace")
+    if isinstance(workspace, dict):
+        entries = workspace.get("dependencies")
+        if isinstance(entries, dict):
+            yield "workspace.dependencies", entries
+
+    patches = manifest.get("patch")
+    if isinstance(patches, dict):
+        for source, entries in patches.items():
+            if isinstance(entries, dict):
+                yield f"patch.{source}", entries
+
+    replace = manifest.get("replace")
+    if isinstance(replace, dict):
+        yield "replace", replace
+
+
+def check_fork_pins(manifest, repo):
+    errors = []
+    revisions = set()
+    found = False
+    for table, entries in dependency_tables(manifest):
+        for name, spec in entries.items():
+            if not isinstance(spec, dict):
+                continue
+            git = spec.get("git")
+            if not isinstance(git, str) or not is_fork_url(git, repo):
+                continue
+            found = True
+            location = f"{table}.{name}"
+            if spec.get("branch") is not None:
+                errors.append(f"{location}: `branch` pins are not allowed; pin a full commit `rev`")
+            if spec.get("tag") is not None:
+                errors.append(f"{location}: `tag` pins are not allowed; pin a full commit `rev`")
+            rev = spec.get("rev")
+            if rev is None:
+                errors.append(f"{location}: missing `rev`")
+            elif not isinstance(rev, str) or not FULL_REV.fullmatch(rev):
+                errors.append(f"{location}: `rev` must be a full 40-character commit hash, got {rev!r}")
+            else:
+                revisions.add(rev.lower())
+    if not found:
+        return None
+    if errors:
+        raise PinError("\n".join(errors))
+    if len(revisions) != 1:
+        details = "\n".join(f"  {rev}" for rev in sorted(revisions))
+        raise PinError(
+            f"{len(revisions)} different revisions are pinned:\n{details}\n"
+            "All DataFusion pins must move together."
+        )
+    return revisions.pop()
+
+
+def parse_allowed_branches(raw):
+    value = (raw or "").strip() or DEFAULT_ALLOWED_BRANCHES
+    branches = tuple(branch for branch in re.split(r"[,\s]+", value) if branch)
+    if not branches:
+        raise PinError("no allowed DataFusion branches configured")
+    return branches
+
+
+def compare_api_path(repo, rev, branch):
+    return (
+        f"repos/{repo}/compare/"
+        f"{urllib.parse.quote(rev, safe='')}...{urllib.parse.quote(branch, safe='')}"
+    )
+
+
+def parse_compare_status(body):
+    try:
+        data = json.loads(body)
+    except json.JSONDecodeError as error:
+        raise CompareError(f"invalid compare response: {error}") from error
+    status = data.get("status") if isinstance(data, dict) else None
+    if isinstance(status, str) and status:
+        return status
+    message = data.get("message", "no status in response") if isinstance(data, dict) else "no status in
```

#### Recent Merged Pull Requests:
- **PR #11944** (2026-12-30): refactor(mito2): extract RegionContext into its own module (@WenyXu)
- **PR #11942** (2026-12-30): perf(mito2): stop building per-tag codecs for memtable scans [Backport release/v1.4] (@killme2008)
- **PR #11938** (2026-12-30): perf(table): build the scan schema once per table (@killme2008)
- **PR #11933** (2026-12-30): refactor(servers): share submit and flush dispatch between pending-row batchers (@killme2008)
- **PR #11929** (2026-12-30): fix(frontend): share Flow delivery and rate-limit queue drop logs (@WenyXu)
- **PR #11928** (2026-12-30): perf(mito2): stop building per-tag codecs for memtable scans (@killme2008)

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

## X. meta): stop RDS election leaders before their lease expires

**RULE**:
When implementing operations in `src/common/meta/src/election/rds.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GreptimeTeam/greptimedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c889c76a`: meta): stop RDS election leaders before their lease expires. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/common/meta/src/election/rds.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::convert::Infallible;
use std::sync::atomic::{AtomicBool, AtomicU64, Ordering};
use std::time::Duration;

use common_telemetry::warn;
use tokio::sync::Notify;
use tokio::time::Instant;

/// Taken off the leader deadline to cover the truncated expire time stored in the
/// database and the clock rate difference between this node and the database.
const LEADER_DEADLINE_MARGIN: Duration = Duration::from_millis(100);

/// The latest time this node may act as the leader without another successful lease write.
///
/// The database computes the expire time of a lease from its own clock when it runs the
/// write, which is no earlier than when this node sent it. Counting from the send time ends
/// the deadline before another candidate can see the lease expire and take over, even
/// while this node cannot reach the database to learn that.
///
/// The leader flag and leader change events are written only by the campaign task: the
/// campaign rounds, [watch_leader_deadline] polled next to them, and `reset_campaign` after
/// them. Readers use [LeaderDeadline::holds], which has no side effects.
///
/// A renewal sent before the deadline and finished after it continues the term: the 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c889c76a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
