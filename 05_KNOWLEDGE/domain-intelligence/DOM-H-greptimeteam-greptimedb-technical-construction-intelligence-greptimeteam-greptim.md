# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: GreptimeTeam/greptimedb Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "GreptimeTeam/greptimedb",
  "source_url": "https://github.com/GreptimeTeam/greptimedb",
  "source_version": "bf7b3b28",
  "license": "Apache-2.0",
  "timestamp": "2026-12-24T16:11:07.016Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-greptimeteam-greptimedb",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb) (Revision: `bf7b3b28`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-24T16:11:07.016Z`  
> **Learning ID**: `learn-github-greptimeteam-greptimedb`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from GreptimeTeam/greptimedb:

# Forensic Learning Record (Deep Inspection): GreptimeTeam/greptimedb

> **Canonical Artifact**: `07_PROJECT_LEARNING/greptimeteam-greptimedb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-24T16:11:04.790Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GreptimeTeam/greptimedb`
- **Description**: The open-source observability database. One columnar engine for metrics, logs, and traces, on object storage.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6919 stars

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
- **Issue #11619** (2026-12-24): **perf(mito2): don't split memtable batches of short series before a merge**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion  No prior issue. Follow-up to #7225, which added the split.  ## What's changed and what's your intention?  ### Problem  A scan that merges several sources can split their batches by series first, so the merge compares whole batches instead of rows. For memtables it does so whenever they hold fewer than 10,240 series in total, even with one row per series. The merge then handles one tiny batch per series, which costs more than merging the rows.  ### Change  - `should_split_flat_batches_for_merge` splits memtable batches only if the memtables average at least 8 rows per series (`MIN_MEM_SPLIT_ROWS`). - The rules for files are the same.  ### Behavior changes  The rows and their order are the same. Affected scans return fewer, larger batches.  | Case | Before | After | | --- | --- | --- | | Merge of overlapping memtable parts, fewer than 10,240 series, fewer than 8 rows per series, no file that causes a split | split by series | not split | | All other scans | | same as before |  ### Non-goals  - Memtables merged together with files that cause a split. - Files with short series.  ### Verification  - `cargo nextest run -p mito2` and clippy pass. The new test covers both sides of the threshold, the existing series limit, and a range where a file causes the split. - Scan benchmark (not in this PR): release build on macOS arm64, one region, me

- **Issue #11618** (2026-12-24): **fix(promql): pass the layout flag in the native frame planner test**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion  #11546 and #11569  ## What's changed and what's your intention?  ### Problem  `native_frame_request_plans_an_evaluated_vector` calls the test table provider helper without its new `narthex` argument. The `query` test target fails to compile with E0061.  ### Change  Pass `false` to keep the original table layout. The test still requests an evaluated PromQL series frame and checks the same plan.  ### Verification  - `cargo fmt -p query -- --check` passed. - `cargo nextest run --locked -p query` passed.  ## PR Checklist Please convert it to a draft if some of the following conditions are not met.  - [ ] I have written the necessary rustdoc comments. - [ ] I have added the necessary unit tests and integration tests. - [ ] This PR requires documentation updates. - [ ] API changes are backward compatible. - [ ] Schema or data changes are backward compatible. - [ ] This PR needs to be backported to release branches, and I have added the `backport-<target>` labels (e.g. `backport-v1.3` targets `release/v1.3`).  ## Merge timing  - [ ] Skip nightly merge
  **Post-Mortem & Fix Analysis**:
  > <!-- pr-open-limit --> > [!WARNING] > @WenyXu has **6** open non-draft pull requests in this repository, over the limit of **5**.  Review is the scarcest resource here. Please land or close some of these before pushing this one forward.  - [PR 10263: docs\(rfc\)\: introduce explicit index build plans](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10263) - [PR 10265: docs\(rfc\)\: propose a sketch reader framework](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10265) - [PR 11575: refactor\(meta\)\: unify datanode and flownode leases](https://redirect.github.com/GreptimeTeam/greptimedb/pull/11575) - [PR 11576: ci\: extend manual O11yBench comparisons for metrics\, logs and traces](https://redirect.github.com/GreptimeTeam/greptimedb/pull/11576) - [PR 11616: fix\(query\)\: refresh stale leader routes before the first batch](https://redirect.github.com/GreptimeTeam/greptimedb/pull/11616)  [View your open pull requests](https://github.com/GreptimeTeam/greptimedb/pulls?q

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

### Incident Patch 1: `4abbe914` (2026-12-24)
**Commit Message**: fix(meta-srv): preserve heartbeat leases during leader changes (#11601)

* feat(common-meta): stop starting listeners when leadership changes

Check the caller’s predicate between callbacks so a listener that has
already started can finish safely. Keep unconditional notification
for hosts without an election.

Signed-off-by: wenyxu <[REDACTED_EMAIL]>

* fix(meta-srv): admit heartbeats after resetting the leader store

Reset the shared store in the election loop and expose the current
term start through Metasrv::leader_since. The first heartbeat only
clears region reports, preserving leases from concurrent heartbeats.

Interrupt stale cache loads and resume after missed election events
so a rapid re-election cannot leave heartbeats blocked indefinitely.

Signed-off-by: wenyxu <[REDACTED_EMAIL]>

* fix(datanode): back off after a rejected heartbeat reconnect

Allow the initial handshake to race leader election. On reconnect,
check for NotLeader before starting the receiver so a rejected
stream cannot immediately trigger another attempt.

Reuse the existing retry timer and preserve mailbox and stream
notification handling.

Signed-off-by: wenyxu <[REDACTED_EMAIL]>

---------

Signed-o

**File**: `src/common/meta/src/leadership_notifier.rs` (modified, +20/-1)
```diff
@@ -80,7 +80,15 @@ impl LeadershipChangeNotifier {
 
     /// Notify all listeners that the node has become a leader.
     pub async fn notify_on_leader_start(&self) {
+        self.notify_on_leader_start_while(|| true).await;
+    }
+
+    /// Checks leadership before each callback and lets a running callback finish.
+    pub async fn notify_on_leader_start_while(&self, is_leader: impl Fn() -> bool) {
         for listener in &self.listeners {
+            if !is_leader() {
+                break;
+            }
             if let Err(err) = listener.on_leader_start().await {
                 error!(
                     err;
@@ -142,9 +150,14 @@ mod tests {
     #[tokio::test]
     async fn test_leadership_change_notifier() {
         let mut notifier = LeadershipChangeNotifier::default();
+        let first_started = Arc::new(AtomicBool::new(false));
+        let started = first_started.clone();
         let listener1 = Arc::new(MockListener {
             name: "listener1".to_string(),
-            on_leader_start_fn: None,
+            on_leader_start_fn: Some(Box::new(move || {
+                started.store(true, Ordering::Relaxed);
+                Ok(())
+            })),
             on_follower_start_fn: None,
         });
         let called_on_leader_start = Arc::new(AtomicBool::new(false));
@@ -172,6 +185,12 @@ mod tests {
         assert_eq!(listener1.name(), "listener1");
         assert_eq!(listener2.name(), "listener2");
 
+        notifier
+            .notify_on_leader_start_while(|| !first_started.load(Ordering::Relaxed))
+            .await;
+        assert!(first_started.load(Ordering::Relaxed));
+        assert!(!called_on_leader_start.load(Ordering::Relaxed));
+
         notifier.notify_on_leader_start().await;
         assert!(!called_on_follower_start.load(Ordering::Relaxed));
         assert!(called_on_leader_start.load(Ordering::Relaxed));
```

**File**: `src/datanode/src/heartbeat.rs` (modified, +60/-23)
```diff
@@ -40,7 +40,7 @@ use common_telemetry::{debug, error, info, trace, warn};
 use common_workload::DatanodeWorkloadType;
 use meta_client::MetaClientRef;
 use meta_client::client::heartbeat::HeartbeatConfig;
-use meta_client::client::{HeartbeatSender, MetaClient};
+use meta_client::client::{HeartbeatSender, HeartbeatStream, MetaClient};
 use servers_api::addrs;
 use snafu::{OptionExt as _, ResultExt};
 use tokio::sync::{Notify, mpsc, watch};
@@ -166,8 +166,28 @@ impl HeartbeatTask {
         leases_notifier: Option<Arc<Notify>>,
         quit_signal: Arc<Notify>,
     ) -> Result<(HeartbeatSender, HeartbeatConfig)> {
-        let client_id = meta_client.id();
-        let (tx, mut rx, config) = meta_client.heartbeat().await.context(MetaClientInitSnafu)?;
+        let streams = meta_client.heartbeat().await.context(MetaClientInitSnafu)?;
+        Self::start_streams(
+            streams,
+            local_gc_enabled,
+            running,
+            handler_executor,
+            mailbox,
+            leases_notifier,
+            quit_signal,
+        )
+    }
+
+    fn start_streams(
+        (tx, mut rx, config): (HeartbeatSender, HeartbeatStream, HeartbeatConfig),
+        local_gc_enabled: bool,
+        running: Arc<AtomicBool>,
+        handler_executor: HeartbeatResponseHandlerExecutorRef,
+        mailbox: MailboxRef,
+        leases_notifier: Option<Arc<Notify>>,
+        quit_signal: Arc<Notify>,
+    ) -> Result<(HeartbeatSender, HeartbeatConfig)> {
+        let client_id = rx.id();
         if config.gc_enabled != local_gc_enabled {
             return error::GcConfigMismatchSnafu {
                 metasrv_gc_enabled: config.gc_enabled,
@@ -539,17 +559,25 @@ impl HeartbeatTask {
                     enqueue_timer.observe_duration();
                     if let Err(e) = result {
                         error!(e; "Failed to send heartbeat to metasrv");
-                        match Self::create_streams(
-                            &meta_client,
-                            local_gc_enabled,
-                            running.clone(),
-                            handler_executor.clone(),
-                            mailbox.clone(),
-                            leases_notifier.clone(),
-                            quit_signal.clone(),
-                        )
-                        .await
-                        {
+                        // Startup can race the first election. On reconnect, a rejected
+                        // stream would wake the sender again if its receiver started.
+                        let reconnect = meta_client
+                            .heartbeat()
+                            .await
+                            .context(MetaClientInitSnafu)
+                            .and_then(|(tx, rx, config)| {
+                                rx.check_handshake().context(MetaClientInitSnafu)?;
+                                Self::start_streams(
+                                    (tx, rx, config),
+                                    local_gc_enabled,
+                                    running.clone(),
+                                    handler_executor.clone(),
+                                    mailbox.clone(),
+                                    leases_notifier.clone(),
+                                    quit_signal.clone(),
+                                )
+                            });
+                        match reconnect {
                             Ok((new_tx, new_config)) => {
                                 info!("Reconnected to metasrv, heartbeat config: {}", new_config);
                                 tx = new_tx;
@@ -911,7 +939,7 @@ mod tests {
 
     #[tokio::test]
     async fn test_leases_notifier_survives_reconnect() {
-        use std::sync::atomic::AtomicUsize;
+        use std::sync::Mutex;
 
         use api::v1::meta::heartbeat_server::{Heartbeat, HeartbeatServer};
         use api::v1::meta::{
@@ -925,11 +953,11 @@ mod tests {
         use store_api::region_engine::RegionEngine;
         use tonic::{Request, Response, Status, Streaming};
 
-        // The first stream acts as a metasrv that has not won the election yet: it answers
-        // the handshake as not leader and aborts. The second one grants the lease on release.
+        // The server rejects startup and two reconnects before granting the lease.
+        const RETRY_MS: u64 = 100;
         struct ReconnectingHeartbeatServer {
             addr: String,
-            connections: Arc<AtomicUsize>,
+            connections: Arc<Mutex<Vec<Instant>>>,
             non_lease_handled: mpsc::UnboundedSender<()>,
             release_lease: Arc<Notify>,
         }
@@ -939,7 +967,7 @@ mod tests {
                 header: Some(header),
                 heartbeat_config: Some(api::v1::meta::HeartbeatConfig {
                     heartbeat_interval_ms: 20,
-                    retry_interval_ms: 20,
+                    retry_interval_ms: RETRY_MS,
                
```

**File**: `src/meta-client/src/client/heartbeat.rs` (modified, +11/-5)
```diff
@@ -119,12 +119,14 @@ impl HeartbeatSender {
 pub struct HeartbeatStream {
     id: Id,
     stream: Streaming<HeartbeatResponse>,
+    not_leader: bool,
 }
 
 impl HeartbeatStream {
-    #[inline]
-    fn new(id: Id, stream: Streaming<HeartbeatResponse>) -> Self {
-        Self { id, stream }
+    /// Startup may tolerate a rejected handshake, but reconnects must back off.
+    pub fn check_handshake(&self) -> Result<()> {
+        ensure!(!self.not_leader, error::NoLeaderSnafu);
+        Ok(())
     }
 
     #[inline]
@@ -273,13 +275,17 @@ impl Inner {
         let config = HeartbeatConfig::from_response(&res);
 
         info!(
-            "Handshake successful with Metasrv at {}, received config: {}",
+            "Heartbeat handshake response from Metasrv at {}, config: {}",
             leader_addr, config
         );
 
         Ok((
             HeartbeatSender::new(self.id, self.role, sender),
-            HeartbeatStream::new(self.id, stream),
+            HeartbeatStream {
+                id: self.id,
+                stream,
+                not_leader: crate::client::util::is_not_leader(&res.header),
+            },
             config,
         ))
     }
```

**File**: `src/meta-srv/AGENTS.md` (modified, +5/-1)
```diff
@@ -40,7 +40,11 @@ abstraction, election, key encoding, and the DDL manager live in `common-meta`;
   runs the handler chain in `handler/`; responses carry mailbox messages (DDL
   results, cache invalidation). Heartbeats rejected by `CheckLeaderHandler` stop
   before node information or datanode/flownode leases are written to `in_memory`;
-  for admitted heartbeats, `OnLeaderStartHandler` runs before those writes.
+  the election loop resets `in_memory` before publishing the current term in
+  `State`. `Metasrv::leader_since` exposes the same admission time to services
+  using the shared store. On the first admitted heartbeat, `OnLeaderStartHandler`
+  clears only the leader region registry. Concurrent heartbeats may already
+  have renewed other nodes' leases in `in_memory`.
   Datanode statistics collection and flownode remapping share `handler/utils.rs`
   for per-node address persistence. Datanode address
   updates retain the statistics handler's per-node ordering. Address epochs are
```

**File**: `src/meta-srv/src/handler.rs` (modified, +162/-25)
```diff
@@ -783,9 +783,7 @@ impl HeartbeatHandlerGroupBuilder {
         self.add_handler_last(ResponseHeaderHandler);
         self.add_handler_last(CheckLeaderHandler);
         self.add_handler_last(OnLeaderStartHandler);
-        // Keep-lease handlers write to the leader-local `in_memory` store, so
-        // they must run after `CheckLeaderHandler` and `OnLeaderStartHandler`
-        // (which resets `in_memory` on leadership start).
+        // Keep-lease handlers write to the leader-local store after admission.
         self.add_handler_last(DatanodeKeepLeaseHandler);
         self.add_handler_last(FlownodeKeepLeaseHandler);
         self.add_handler_last(ExtractStatHandler);
@@ -1019,7 +1017,8 @@ mod tests {
     use common_meta::rpc::store::PutRequest;
     use common_meta::sequence::SequenceBuilder;
     use futures::future::poll_immediate;
-    use tokio::sync::mpsc;
+    use store_api::storage::RegionId;
+    use tokio::sync::{broadcast, mpsc, watch};
 
     use super::{
         HandleControl, HeartbeatAccumulator, HeartbeatHandler, HeartbeatHandlerGroupBuilder,
@@ -1031,7 +1030,9 @@ mod tests {
     use crate::handler::test_utils::TestEnv;
     use crate::handler::{HeartbeatHandlerGroup, HeartbeatMailbox, Pusher};
     use crate::key::{DatanodeLeaseKey, FlownodeLeaseKey, LeaseValue};
-    use crate::metasrv::Context;
+    use crate::metasrv::builder::MetasrvBuilder;
+    use crate::metasrv::{Context, MetasrvOptions};
+    use crate::procedure::test_util::new_leader_region;
     use crate::service::mailbox::{Channel, MailboxReceiver, MailboxRef};
 
     #[tokio::test]
@@ -1597,13 +1598,27 @@ mod tests {
     }
 
     struct TestElection {
+        is_leader: AtomicBool,
         in_infancy: AtomicBool,
+        changes: broadcast::Sender<LeaderChangeMessage>,
+        stopped: watch::Sender<bool>,
     }
 
     impl TestElection {
+        async fn wait_for_stop(&self) {
+            self.stopped
+                .subscribe()
+                .wait_for(|stopped| *stopped)
+                .await
+                .unwrap();
+        }
+
         fn new_leader_in_infancy() -> Self {
             Self {
+                is_leader: AtomicBool::new(true),
                 in_infancy: AtomicBool::new(true),
+                changes: broadcast::channel(4).0,
+                stopped: watch::channel(false).0,
             }
         }
     }
@@ -1613,14 +1628,15 @@ mod tests {
         type Leader = LeaderValue;
 
         fn is_leader(&self) -> bool {
-            true
+            self.is_leader.load(Ordering::Acquire)
         }
 
         fn in_leader_infancy(&self) -> bool {
             self.in_infancy.swap(false, Ordering::AcqRel)
         }
 
         async fn register_candidate(&self, _: &MetasrvNodeInfo) -> common_meta::error::Result<()> {
+            self.wait_for_stop().await;
             Ok(())
         }
 
@@ -1629,6 +1645,7 @@ mod tests {
         }
 
         async fn campaign(&self) -> common_meta::error::Result<()> {
+            self.wait_for_stop().await;
             Ok(())
         }
 
@@ -1640,8 +1657,8 @@ mod tests {
             Ok(())
         }
 
-        fn subscribe_leader_change(&self) -> tokio::sync::broadcast::Receiver<LeaderChangeMessage> {
-            tokio::sync::broadcast::channel(1).1
+        fn subscribe_leader_change(&self) -> broadcast::Receiver<LeaderChangeMessage> {
+            self.changes.subscribe()
         }
     }
 
@@ -1672,27 +1689,68 @@ mod tests {
     async fn test_first_heartbeat_after_leader_election_keeps_lease() {
         for (role, req, lease_key) in keep_lease_cases() {
             let expected_addr = req.peer.as_ref().unwrap().addr.clone();
-            let group = HeartbeatHandlerGroupBuilder::new(Pushers::default())
-                .add_default_handlers()
-                .build()
-                .unwrap();
-
-            let mut ctx = TestEnv::new().ctx();
-            ctx.election = Some(Arc::new(TestElection::new_leader_in_infancy()));
-            ctx.in_memory
-                .put(PutRequest {
-                    key: b"stale_key".to_vec(),
-                    value: b"stale_value".to_vec(),
-                    prev_kv: false,
+            let election = Arc::new(TestElection::new_leader_in_infancy());
+            let builder = MetasrvBuilder::new()
+                .options(MetasrvOptions {
+                    enable_telemetry: false,
+                    ..Default::default()
                 })
+                .election(Some(election.clone()));
+            let builder = if role == Role::Flownode {
+                builder.heartbeat_handler(
+                    HeartbeatHandlerGroupBuilder::new(Pushers::default()).add_default_handlers(),
+                )
+            } else {
+                builder
+            };
+            let metasrv = builder.build().await.unwrap();
+            metasrv.try_start().await.unwrap();
+            let group = metasrv.handler_group().unwrap();
+            let ctx = metasrv.new_ctx();

```

**File**: `src/meta-srv/src/handler/check_leader_handler.rs` (modified, +3/-3)
```diff
@@ -19,6 +19,7 @@ use crate::error::Result;
 use crate::handler::{HandleControl, HeartbeatAccumulator, HeartbeatHandler};
 use crate::metasrv::Context;
 
+/// Admits heartbeats once the current leader has reset its in-memory state.
 pub struct CheckLeaderHandler;
 
 #[async_trait::async_trait]
@@ -37,13 +38,12 @@ impl HeartbeatHandler for CheckLeaderHandler {
             return Ok(HandleControl::Continue);
         };
 
-        if election.is_leader() {
+        if crate::state::leader_since(&ctx.state, election).is_some() {
             return Ok(HandleControl::Continue);
         }
 
         warn!(
-            "A heartbeat was received {:?}, however, since the current node is not the leader,\
-            this heartbeat will be disregarded.",
+            "Ignoring heartbeat {:?} because this node is not ready to serve as leader",
             req.header
         );
 
```

**File**: `src/meta-srv/src/handler/on_leader_start_handler.rs` (modified, +5/-4)
```diff
@@ -18,6 +18,7 @@ use crate::error::Result;
 use crate::handler::{HandleControl, HeartbeatAccumulator, HeartbeatHandler};
 use crate::metasrv::Context;
 
+/// Clears region reports on the first admitted heartbeat of a term.
 pub struct OnLeaderStartHandler;
 
 #[async_trait::async_trait]
@@ -38,10 +39,10 @@ impl HeartbeatHandler for OnLeaderStartHandler {
 
         if election.in_leader_infancy() {
             ctx.is_infancy = true;
-            // TODO(weny): Unifies the multiple leader state between Context and Metasrv.
-            // we can't ensure the in-memory kv has already been reset in the outside loop.
-            // We still use heartbeat requests to trigger resetting in-memory kv.
-            ctx.reset_in_memory();
+            // A heartbeat admitted in the previous term can finish after the election
+            // loop reset. Clear only region reports here. Concurrent heartbeats
+            // may already have renewed other nodes' leases in the shared store.
+            ctx.leader_region_registry.reset();
         }
 
         Ok(HandleControl::Continue)
```

**File**: `src/meta-srv/src/handler/test_utils.rs` (modified, +5/-2)
```diff
@@ -12,8 +12,8 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
-use std::sync::Arc;
 use std::sync::atomic::{AtomicUsize, Ordering};
+use std::sync::{Arc, RwLock};
 
 use common_meta::cache_invalidator::{
     CacheInvalidator, CacheInvalidatorRef, Context as InvalidationContext, DummyCacheInvalidator,
@@ -32,6 +32,7 @@ use crate::handler::{HeartbeatMailbox, Pushers};
 use crate::metasrv::Context;
 use crate::service::mailbox::MailboxRef;
 use crate::service::store::cached_kv::LeaderCachedKvBackend;
+use crate::state::State;
 
 pub struct TestEnv {
     in_memory: ResettableKvBackendRef,
@@ -82,14 +83,16 @@ impl TestEnv {
 
     /// Returns a new context for testing.
     pub fn ctx(&self) -> Context {
+        let server_addr = "127.0.0.1:0000".to_string();
         Context {
             in_memory: self.in_memory.clone(),
             kv_backend: self.kv_backend.clone(),
             leader_cached_kv_backend: self.leader_cached_kv_backend.clone(),
-            server_addr: "127.0.0.1:0000".to_string(),
+            server_addr: server_addr.clone(),
             meta_peer_client: self.meta_peer_client.clone(),
             mailbox: self.mailbox.clone(),
             election: None,
+            state: Arc::new(RwLock::new(State::leader(server_addr, true))),
             is_infancy: false,
             table_metadata_manager: self.table_metadata_manager.clone(),
             cache_invalidator: self.cache_invalidator.clone(),
```

---

### Incident Patch 2: `e538b1f3` (2026-12-24)
**Commit Message**: perf(common-cache): fix load pool collapse under many callers (#11598)

* perf(common-cache): bound cache loads with a semaphore

LoadPool collapsed once callers outnumbered its workers plus queue
slots. Every dequeue woke all blocked callers to race for one slot, and
workers dequeued one at a time through a shared Mutex<Receiver>.

Spawn one task per load and let it wait on a fair semaphore, so a freed
slot wakes one waiter and nothing serializes dispatch. The task waits
rather than the caller, so a paused reader still cannot hold a slot.

A job that calls run() on its own task now runs the nested job inline
instead of deadlocking when outer jobs hold every slot.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* refactor(mito2): give Narthex cache loads their own concurrency default

The load pool reused DEFAULT_MAX_CONCURRENT_SCAN_FILES, the limit above
which a scan is rejected. Tuning that limit would also have resized the
pool. The value stays at 384.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* feat(mito2): scale the default SST meta cache with memory

The auto-sized default stopped at 512MB on any machine with more than
4GB of memory, and decoded metadata gets half o

**File**: `config/config.md` (modified, +2/-2)
```diff
@@ -207,7 +207,7 @@
 | `region_engine.mito.global_write_buffer_size` | String | Auto | Global write buffer size for all regions. If not set, it's default to 1/8 of OS memory with a max limitation of 1GB. |
 | `region_engine.mito.global_write_buffer_reject_size` | String | Auto | Global write buffer size threshold to reject write requests. If not set, it's default to 2 times of `global_write_buffer_size`. |
 | `region_engine.mito.default_region_write_buffer_size` | String | `0` | Default write buffer size for each region. Regions stall at this size and reject writes at twice this size. Setting it to 0 disables both limits unless the table specifies `write_buffer_size`. |
-| `region_engine.mito.sst_meta_cache_size` | String | Auto | Cache size for SST metadata. Setting it to 0 to disable the cache.<br/>If not set, it's default to 1/8 of OS memory with a max limitation of 512MB. |
+| `region_engine.mito.sst_meta_cache_size` | String | Auto | Cache size for SST metadata. Setting it to 0 to disable the cache.<br/>If not set, it's default to 1/8 of OS memory with a max limitation of 512MB or 1/64 of OS memory, whichever is larger. |
 | `region_engine.mito.vector_cache_size` | String | Auto | Cache size for vectors and arrow arrays. Setting it to 0 to disable the cache.<br/>If not set, it's default to 1/16 of OS memory with a max limitation of 512MB. |
 | `region_engine.mito.page_cache_size` | String | Auto | Cache size for pages of SST row groups. Setting it to 0 to disable the cache.<br/>If not set, it's default to 1/8 of OS memory. |
 | `region_engine.mito.selector_result_cache_size` | String | Auto | Cache size for time series selector (e.g. `last_value()`). Setting it to 0 to disable the cache.<br/>If not set, it's default to 1/16 of OS memory with a max limitation of 512MB. |
@@ -732,7 +732,7 @@
 | `region_engine.mito.global_write_buffer_size` | String | Auto | Global write buffer size for all regions. If not set, it's default to 1/8 of OS memory with a max limitation of 1GB. |
 | `region_engine.mito.global_write_buffer_reject_size` | String | Auto | Global write buffer size threshold to reject write requests. If not set, it's default to 2 times of `global_write_buffer_size` |
 | `region_engine.mito.default_region_write_buffer_size` | String | `0` | Default write buffer size for each region. Regions stall at this size and reject writes at twice this size. Setting it to 0 disables both limits unless the table specifies `write_buffer_size`. |
-| `region_engine.mito.sst_meta_cache_size` | String | Auto | Cache size for SST metadata. Setting it to 0 to disable the cache.<br/>If not set, it's default to 1/8 of OS memory with a max limitation of 512MB. |
+| `region_engine.mito.sst_meta_cache_size` | String | Auto | Cache size for SST metadata. Setting it to 0 to disable the cache.<br/>If not set, it's default to 1/8 of OS memory with a max limitation of 512MB or 1/64 of OS memory, whichever is larger. |
 | `region_engine.mito.vector_cache_size` | String | Auto | Cache size for vectors and arrow arrays. Setting it to 0 to disable the cache.<br/>If not set, it's default to 1/16 of OS memory with a max limitation of 512MB. |
 | `region_engine.mito.page_cache_size` | String | Auto | Cache size for pages of SST row groups. Setting it to 0 to disable the cache.<br/>If not set, it's default to 1/8 of OS memory. |
 | `region_engine.mito.selector_result_cache_size` | String | Auto | Cache size for time series selector (e.g. `last_value()`). Setting it to 0 to disable the cache.<br/>If not set, it's default to 1/16 of OS memory with a max limitation of 512MB. |
```

**File**: `config/datanode.example.toml` (modified, +1/-1)
```diff
@@ -642,7 +642,7 @@ auto_flush_interval = "10m"
 #+ default_region_write_buffer_size = "0"
 
 ## Cache size for SST metadata. Setting it to 0 to disable the cache.
-## If not set, it's default to 1/8 of OS memory with a max limitation of 512MB.
+## If not set, it's default to 1/8 of OS memory with a max limitation of 512MB or 1/64 of OS memory, whichever is larger.
 ## @toml2docs:none-default="Auto"
 #+ sst_meta_cache_size = "512MB"
 
```

**File**: `config/standalone.example.toml` (modified, +1/-1)
```diff
@@ -906,7 +906,7 @@ auto_flush_interval = "10m"
 #+ default_region_write_buffer_size = "0"
 
 ## Cache size for SST metadata. Setting it to 0 to disable the cache.
-## If not set, it's default to 1/8 of OS memory with a max limitation of 512MB.
+## If not set, it's default to 1/8 of OS memory with a max limitation of 512MB or 1/64 of OS memory, whichever is larger.
 ## @toml2docs:none-default="Auto"
 #+ sst_meta_cache_size = "512MB"
 
```

**File**: `src/common/cache/src/cache.rs` (modified, +111/-49)
```diff
@@ -20,56 +20,58 @@ use std::time::Duration;
 
 use futures::FutureExt;
 use futures::future::BoxFuture;
-use tokio::sync::{Mutex, Notify, mpsc};
+use tokio::sync::Semaphore;
 
 use crate::metrics::{CacheMetrics, CacheSizeMetric, CacheSizeRegistration};
 
-/// Bounded workers that drive cache misses independently of downstream readers.
+type SpawnFn = dyn Fn(BoxFuture<'static, ()>) -> tokio::task::JoinHandle<()> + Send + Sync;
+
+/// Drives cache misses on their own tasks, independently of downstream readers,
+/// and bounds how many run at once.
 pub struct LoadPool {
-    jobs: mpsc::Sender<BoxFuture<'static, ()>>,
-    space: Arc<Notify>,
+    permits: Arc<Semaphore>,
+    spawn: Box<SpawnFn>,
 }
 
 impl LoadPool {
-    /// Starts a fixed number of workers and buffers up to one job per worker.
-    /// Dropping the pool closes the queue and lets the workers exit.
+    /// Creates a pool that runs at most `max_concurrency` jobs at a time.
+    /// Tasks waiting on the semaphore receive permits in FIFO order.
     pub fn new(
-        workers: NonZeroUsize,
-        mut spawn: impl FnMut(BoxFuture<'static, ()>) -> tokio::task::JoinHandle<()>,
+        max_concurrency: NonZeroUsize,
+        spawn: impl Fn(BoxFuture<'static, ()>) -> tokio::task::JoinHandle<()> + Send + Sync + 'static,
     ) -> Self {
-        let (jobs, receiver) = mpsc::channel::<BoxFuture<'static, ()>>(workers.get());
-        let receiver = Arc::new(Mutex::new(receiver));
-        let space = Arc::new(Notify::new());
-        for _ in 0..workers.get() {
-            let space = space.clone();
-            let receiver = receiver.clone();
-            spawn(Box::pin(async move {
-                loop {
-                    let job = receiver.lock().await.recv().await;
-                    let Some(job) = job else { break };
-                    space.notify_waiters();
-                    job.await;
-                }
-            }));
+        Self {
+            permits: Arc::new(Semaphore::new(max_concurrency.get())),
+            spawn: Box::new(spawn),
         }
-        Self { jobs, space }
     }
 
-    /// Drives a load until it returns or its caller is dropped. A closed queue
-    /// or lost worker reply lets the caller retry directly from storage.
+    /// Drives a load until it returns or its caller is dropped. Returns `None` if
+    /// the job panics or its task is lost, so the caller can retry directly from storage.
+    ///
+    /// A job must not wait for another `run` on the same pool, directly or through a
+    /// task it spawns. Once such jobs hold every permit, none of them can finish.
     pub async fn run<T: Send + 'static>(
         &self,
         job: impl Future<Output = T> + Send + 'static,
     ) -> Option<T> {
-        let slot = self.reserve().await?;
+        let job = std::panic::AssertUnwindSafe(job).catch_unwind();
         let (mut reply, result) = tokio::sync::oneshot::channel();
-        slot.send(
+        let permits = self.permits.clone();
+        // The spawned task waits for the permit, not the caller. A fair semaphore
+        // hands a permit to a waiter before it is polled, so a paused reader waiting
+        // here would hold the permit without using it.
+        (self.spawn)(
             async move {
+                let load = async move {
+                    let _permit = permits.acquire_owned().await.ok()?;
+                    job.await.ok()
+                };
                 tokio::select! {
                     biased;
                     _ = reply.closed() => {}
-                    output = std::panic::AssertUnwindSafe(job).catch_unwind() => {
-                        if let Ok(value) = output {
+                    value = load => {
+                        if let Some(value) = value {
                             let _ = reply.send(value);
                         }
                     }
@@ -79,25 +81,6 @@ impl LoadPool {
         );
         result.await.ok()
     }
-
-    async fn reserve(&self) -> Option<mpsc::Permit<'_, BoxFuture<'static, ()>>> {
-        loop {
-            // Subscribe before checking capacity so a concurrent dequeue wakes us.
-            // An async channel reservation could grant the only free slot to a
-            // paused reader. Reserve only in the poll that actually submits the job.
-            let space = self.space.notified();
-            match self.jobs.try_reserve() {
-                Ok(slot) => return Some(slot),
-                Err(mpsc::error::TrySendError::Closed(_)) => return None,
-                Err(mpsc::error::TrySendError::Full(_)) => {
-                    tokio::select! {
-                        _ = space => (),
-                        _ = self.jobs.closed() => return None,
-                    }
-                }
-            }
-        }
-    }
 }
 
 /// Reason for releasing an entry from the cache.
@@ -303,6 +286,9 @@ where
 #[cfg(test)]
 mod tests {
     use std::sync::atomic::{AtomicUsize, Ordering};
+    use 
```

**File**: `src/mito2/src/access_layer.rs` (modified, +2/-1)
```diff
@@ -1380,7 +1380,8 @@ mod tests {
                 SstWriteContext {
                     guard: Some(Arc::new(uncommitted.clone())),
                     cancellation: Some(cancellation),
-                    ..Default::default()
+                    #[cfg(feature = "enterprise")]
+                    remote_write: None,
                 },
             )
             .await;
```

**File**: `src/mito2/src/cache.rs` (modified, +8/-5)
```diff
@@ -1314,6 +1314,9 @@ pub struct CacheManager {
 
 pub type CacheManagerRef = Arc<CacheManager>;
 
+/// Default number of Narthex cache loads that run at once.
+const DEFAULT_NARTHEX_LOAD_WORKERS: NonZeroUsize = NonZeroUsize::new(384).unwrap();
+
 /// Internal override, read once when the engine starts its Narthex load pool.
 const NARTHEX_LOAD_WORKERS_ENV: &str = "GREPTIME_NARTHEX_CACHE_LOAD_WORKERS";
 
@@ -1324,9 +1327,9 @@ fn narthex_load_workers(value: Option<&str>) -> NonZeroUsize {
         {
             return workers;
         }
-        warn!("Invalid {NARTHEX_LOAD_WORKERS_ENV}={value:?}; using the scan I/O default");
+        warn!("Invalid {NARTHEX_LOAD_WORKERS_ENV}={value:?}; using {DEFAULT_NARTHEX_LOAD_WORKERS}");
     }
-    NonZeroUsize::new(crate::config::DEFAULT_MAX_CONCURRENT_SCAN_FILES).unwrap_or(NonZeroUsize::MIN)
+    DEFAULT_NARTHEX_LOAD_WORKERS
 }
 
 impl CacheManager {
@@ -2307,11 +2310,11 @@ mod tests {
 
     #[test]
     fn test_narthex_load_workers() {
-        let default = crate::config::DEFAULT_MAX_CONCURRENT_SCAN_FILES;
-        assert_eq!(narthex_load_workers(None).get(), default);
+        let default = DEFAULT_NARTHEX_LOAD_WORKERS;
+        assert_eq!(narthex_load_workers(None), default);
         assert_eq!(narthex_load_workers(Some("3")).get(), 3);
         for invalid in ["0", "-1", "many", &usize::MAX.to_string()] {
-            assert_eq!(narthex_load_workers(Some(invalid)).get(), default);
+            assert_eq!(narthex_load_workers(Some(invalid)), default);
         }
     }
 
```

**File**: `src/mito2/src/cache/columnar.rs` (modified, +1/-1)
```diff
@@ -941,7 +941,7 @@ mod tests {
     #[tokio::test]
     async fn lost_worker_reply_retries_metadata_without_caching() {
         let manager = CacheManager::builder().sst_meta_cache_size(8192).build();
-        // The second load must succeed on the same worker that ran the panicking job.
+        // The second load needs the only slot back from the panicking job.
         manager
             .narthex_load_pool
             .get_or_init(|| LoadPool::new(std::num::NonZeroUsize::MIN, tokio::spawn));
```

**File**: `src/mito2/src/config.rs` (modified, +12/-3)
```diff
@@ -46,6 +46,9 @@ pub(crate) const DEFAULT_MAX_CONCURRENT_SCAN_FILES: usize = 384;
 const GLOBAL_WRITE_BUFFER_SIZE_FACTOR: u64 = 8;
 /// Use `1/SST_META_CACHE_SIZE_FACTOR` of OS memory size as SST meta cache size in default mode
 const SST_META_CACHE_SIZE_FACTOR: u64 = 8;
+/// SST meta cache sizes above 512MB are limited to `1/LARGE_SST_META_CACHE_SIZE_FACTOR` of OS memory
+/// in default mode
+const LARGE_SST_META_CACHE_SIZE_FACTOR: u64 = 64;
 /// Use `1/PREFILTER_RESULT_CACHE_SIZE_FACTOR` of OS memory size as prefilter result cache size in default mode
 const PREFILTER_RESULT_CACHE_SIZE_FACTOR: u64 = 32;
 /// Use `1/INDEX_METADATA_CACHE_SIZE_FACTOR` of OS memory size as index metadata cache size in default mode
@@ -457,10 +460,13 @@ impl MitoConfig {
         // Use 2x of global write buffer size as global write buffer reject size.
         let global_write_buffer_reject_size = global_write_buffer_size * 2;
         // Page-index-bearing SST metadata can be much larger than footers alone.
-        // Keep the auto-sized default bounded, but allow a larger warm working set.
+        // Keep the auto-sized default bounded, but let the bound grow on large machines.
         let sst_meta_cache_size = cmp::min(
             sys_memory / SST_META_CACHE_SIZE_FACTOR,
-            ReadableSize::mb(512),
+            cmp::max(
+                ReadableSize::mb(512),
+                sys_memory / LARGE_SST_META_CACHE_SIZE_FACTOR,
+            ),
         );
         let prefilter_result_cache_size = cmp::min(
             sys_memory / PREFILTER_RESULT_CACHE_SIZE_FACTOR,
@@ -568,8 +574,11 @@ mod tests {
         assert_eq!(ReadableSize::mb(128), config.sst_meta_cache_size);
         assert_eq!(ReadableSize::mb(32), config.prefilter_result_cache_size);
 
-        config.adjust_buffer_and_cache_size(ReadableSize::gb(64));
+        config.adjust_buffer_and_cache_size(ReadableSize::gb(32));
         assert_eq!(ReadableSize::mb(512), config.sst_meta_cache_size);
+
+        config.adjust_buffer_and_cache_size(ReadableSize::gb(256));
+        assert_eq!(ReadableSize::gb(4), config.sst_meta_cache_size);
         assert_eq!(ReadableSize::mb(128), config.prefilter_result_cache_size);
     }
 
```

---

### Incident Patch 3: `e74cfd4d` (2026-12-24)
**Commit Message**: fix(cli): replace the local snapshot manifest atomically (#11474)

* fix(cli): replace the local snapshot manifest atomically

`export-v2 create` rewrites `manifest.json` before and after every chunk.
On `file://` the file was truncated and written in place, so a crash during
the write could leave a manifest that neither a resume nor an import can
read. Write a temporary file and rename it over the manifest.

Signed-off-by: jeremyhi <[REDACTED_EMAIL]>

* fix(cli): build the manifest rename error context lazily

Signed-off-by: jeremyhi <[REDACTED_EMAIL]>

---------

Signed-off-by: jeremyhi <[REDACTED_EMAIL]>

**File**: `src/cli/src/data/snapshot_storage.rs` (modified, +46/-2)
```diff
@@ -24,7 +24,7 @@ use async_trait::async_trait;
 use common_datasource::packed_writer::WRITE_BYTES;
 use futures::TryStreamExt;
 use object_store::services::{Azblob, Fs, Gcs, Oss, S3};
-use object_store::util::{with_instrument_layers, with_retry_layers};
+use object_store::util::{is_object_storage, with_instrument_layers, with_retry_layers};
 use object_store::{
     AzblobConnection, ErrorKind, GcsConnection, ObjectStore, OssConnection, S3Connection,
 };
@@ -43,6 +43,9 @@ use crate::data::export_v2::schema::SchemaDefinition;
 use crate::data::export_v2::schema::{SCHEMA_DIR, SCHEMAS_FILE, SchemaSnapshot};
 use crate::data::path::data_dir_for_schema_chunk;
 
+/// Temporary file that replaces the manifest on the local file system.
+const MANIFEST_TMP_FILE: &str = "manifest.json.tmp";
+
 struct RemoteLocation {
     bucket_or_container: String,
     root: String,
@@ -711,7 +714,19 @@ impl SnapshotStorage for OpenDalStorage {
 
     async fn write_manifest(&self, manifest: &Manifest) -> Result<()> {
         let data = serde_json::to_vec_pretty(manifest).context(ManifestSerializeSnafu)?;
-        self.write_file(MANIFEST_FILE, data).await
+        if is_object_storage(&self.object_store) {
+            return self.write_file(MANIFEST_FILE, data).await;
+        }
+
+        // A local write truncates the file first, so an interrupted one would
+        // leave an unreadable manifest. Renaming replaces it atomically.
+        self.write_file(MANIFEST_TMP_FILE, data).await?;
+        self.object_store
+            .rename(MANIFEST_TMP_FILE, MANIFEST_FILE)
+            .await
+            .with_context(|_| StorageOperationSnafu {
+                operation: format!("rename {} to {}", MANIFEST_TMP_FILE, MANIFEST_FILE),
+            })
     }
 
     async fn write_schema(&self, schema: &SchemaSnapshot) -> Result<()> {
@@ -1134,6 +1149,35 @@ mod tests {
         assert_eq!(loaded.snapshot_id, manifest.snapshot_id);
     }
 
+    #[tokio::test]
+    async fn test_local_manifest_is_replaced_instead_of_overwritten() {
+        let dir = tempdir().unwrap();
+        let storage = make_storage_with_rooted_fs(dir.path());
+        let mut manifest = Manifest::new_full(
+            "greptime".to_string(),
+            vec!["public".to_string()],
+            TimeRange::unbounded(),
+            DataFormat::Parquet,
+        );
+        storage.write_manifest(&manifest).await.unwrap();
+
+        // The link keeps the old file reachable: it changes only if the file is
+        // written in place.
+        let old_manifest = dir.path().join("old.json");
+        std::fs::hard_link(dir.path().join(MANIFEST_FILE), &old_manifest).unwrap();
+        let old_content = std::fs::read(&old_manifest).unwrap();
+        // An interrupted write leaves its temporary file behind.
+        let tmp_manifest = dir.path().join(MANIFEST_TMP_FILE);
+        std::fs::write(&tmp_manifest, "x".repeat(64 * 1024)).unwrap();
+
+        manifest.catalog = "replaced".to_string();
+        storage.write_manifest(&manifest).await.unwrap();
+
+        assert_eq!(std::fs::read(&old_manifest).unwrap(), old_content);
+        assert_eq!(storage.read_manifest().await.unwrap().catalog, "replaced");
+        assert!(!tmp_manifest.exists());
+    }
+
     #[tokio::test]
     async fn test_schema_round_trip() {
         let dir = tempdir().unwrap();
```

#### Recent Merged Pull Requests:
- **PR #11619** (2026-12-24): perf(mito2): don't split memtable batches of short series before a merge (@fengjiachun)
- **PR #11618** (2026-12-24): fix(promql): pass the layout flag in the native frame planner test (@WenyXu)
- **PR #11609** (2026-12-24): feat(mito): expose merge inputs from serialized picker output (@WenyXu)
- **PR #11604** (2026-12-24): perf(mito2): convert small writes of a last_non_null batch together (@fengjiachun)
- **PR #11603** (closed): fix(mito2): keep the first labels for unsorted series candidates (@discord9)
- **PR #11602** (2026-12-24): fix(promql): resolve native grouping keys against series labels (@discord9)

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

## X. meta-srv): preserve heartbeat leases during leader changes

**RULE**:
When implementing operations in `src/common/meta/src/leadership_notifier.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GreptimeTeam/greptimedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4abbe914`: meta-srv): preserve heartbeat leases during leader changes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/common/meta/src/leadership_notifier.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        self.notify_on_leader_start_while(|| true).await;
    }

    /// Checks leadership before each callback and lets a running callback finish.
    pub async fn notify_on_leader_start_while(&self, is_leader: impl Fn() -> bool) {
            if !is_leader() {
                break;
            }
        let first_started = Arc::new(AtomicBool::new(false));
        let started = first_started.clone();
            on_leader_start_fn: Some(Box::new(move || {
                started.store(true, Ordering::Relaxed);
                Ok(())
            })),
        notifier
            .notify_on_leader_start_while(|| !first_started.load(Ordering::Relaxed))
            .await;
        assert!(first_started.load(Ordering::Relaxed));
        assert!(!called_on_leader_start.load(Ordering::Relaxed));

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            on_leader_start_fn: None,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4abbe914` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
