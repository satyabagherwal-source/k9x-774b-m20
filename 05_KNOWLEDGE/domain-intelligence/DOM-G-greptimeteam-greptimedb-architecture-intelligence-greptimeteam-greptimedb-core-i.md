# Domain G — Architecture Intelligence: Architecture Intelligence: GreptimeTeam/greptimedb Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "GreptimeTeam/greptimedb",
  "source_url": "https://github.com/GreptimeTeam/greptimedb",
  "source_version": "ced4828a",
  "license": "Apache-2.0",
  "timestamp": "2026-12-21T17:07:02.124Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-greptimeteam-greptimedb",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb) (Revision: `ced4828a`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-21T17:07:02.124Z`  
> **Learning ID**: `learn-github-greptimeteam-greptimedb`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), E (Creative Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from GreptimeTeam/greptimedb:

# Forensic Learning Record (Deep Inspection): GreptimeTeam/greptimedb

> **Canonical Artifact**: `07_PROJECT_LEARNING/greptimeteam-greptimedb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-21T17:06:59.683Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GreptimeTeam/greptimedb`
- **Description**: The open-source observability database. One columnar engine for metrics, logs, and traces, on object storage.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6908 stars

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
- **Issue #11503** (2026-12-21): **perf(mito2): cut allocation and label work in series index merges**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion  No prior issue.  ## What's changed and what's your intention?  ### Problem  Reading a series-index column chunk decoded each dictionary entry into its own heap `String`, then verified the stored `null_count` and `bounds` by scanning the row codes three more times. Merging also computed the sparse key size of every input row it compared, although only the row that is written needs its label sizes.  ### Change  - `codec::Dictionary` keeps its entries in one packed, UTF-8 validated arena addressed by `Range<u32>` spans instead of `Vec<Option<String>>`. Decoding a chunk now grows one string buffer rather than allocating per entry, and `retained_bytes()` reports the arena instead of summing per-entry capacities. - `decode_column_bytes` verifies a dictionary in one pass over the codes: it counts the null slot, marks the entries a row references, and compares `bounds` against the referenced entries only. Unreferenced entries are skipped instead of compared per row. - `MergeCursor` keeps only the ordering key in `Head`. `sparse_key_size` moves to the write site, so the inputs that only contribute counts and time bounds no longer walk their labels.  No format, manifest, or public API change: the encoded layout of a dictionary chunk is unchanged.  Review focus:  - `Dictionary::value` (`codec.rs`): spans are cut from the arena it validates, so `

- **Issue #11501** (2026-12-21): **perf(mito2): decode Narthex tag dictionaries without per-value allocations**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion  No prior issue  ## What's changed and what's your intention?  ### Problem  Narthex series-index tag columns are per-block dictionaries. Decoding one allocated a `String` per dictionary value, checked uniqueness with a SipHash `std::collections::HashSet`, and validated the column bounds by walking every row's code with two string comparisons. High-cardinality tags (instance, pod, container) have about one distinct value per row, so this cost lands on every row of every tag. Index merges and series discovery both decode through this path.  ### Change  - `columnar::codec::Dictionary` stores the values in one `String` with `u32` end offsets and exposes `value`, `value_len`, `label` and `values`. Uniqueness is checked with `hashbrown::HashSet`. - `decode_column_bytes` counts nulls and marks referenced codes in one pass over the codes, then compares the column bounds with the min/max of the distinct referenced values. - The merge sizes sparse keys from label lengths (`MergeBlock::label_lens`) without reading label bytes. `mito_codec::row_converter::sparse::sparse_key_size` now takes label lengths instead of `&str` labels. The merge in `series_index` is its only caller. - Adds `benchmark_tag_dictionary_decode`, an `#[ignore]` benchmark of merge and tag reads over four overlapping inputs.  The on-disk format and the set of rejected inputs are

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

### Incident Patch 1: `79ac65ec` (2026-12-21)
**Commit Message**: fix(servers): fix ingestion protocol and table batcher bugs (#11425)

* fix(servers): drain queued table batcher submissions on shutdown

On shutdown the table batch worker flushed its pending batch and exited,
dropping submissions still queued in its channel. Those writes were
already admitted, and with PENDING_ROWS_BATCH_SYNC=false already
acknowledged to the client.

Close the channel on shutdown and keep receiving until it is empty, as
the logical-table worker does, flushing inline so shutdown still does not
wait on in-flight flushes for a permit.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(servers): observe shutdown while the table batcher waits for a flush permit

The table worker subscribed to shutdown inside the spawned task, so a
shutdown sent before its first poll was missed. Subscribe before spawning,
as the logical-table worker does.

While waiting for a flush-limiter permit, the worker did not see shutdown
and stayed parked behind in-flight flushes. Select on shutdown during the
wait and switch to inline flushes, matching the logical-table worker.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(servers): return InvalidArgument for rejected OTLP/HTTP

**File**: `src/frontend/src/instance/otlp/trace_ingest.rs` (modified, +38/-3)
```diff
@@ -1033,10 +1033,12 @@ impl Instance {
         &self,
         pipeline: &PipelineWay,
         table_name: String,
-        groups: Vec<TraceSpanGroup>,
+        mut groups: Vec<TraceSpanGroup>,
         conventions: &str,
         ctx: QueryContextRef,
     ) -> ServerResult<TraceIngestOutcome> {
+        let mut failure_messages = TraceFailureMessages::default();
+        let rejected_spans = Self::reject_unrepresentable_spans(&mut groups, &mut failure_messages);
         let aux_limiter = self
             .trace_aux_limiter
             .as_ref()
@@ -1110,8 +1112,11 @@ impl Instance {
             needs_aux_write: aux_limiter.is_none() || aux_permit.is_some(),
             aux_data: TraceAuxData::default(),
             pending_aux_data: Vec::new(),
-            outcome: TraceIngestOutcome::default(),
-            failure_messages: TraceFailureMessages::default(),
+            outcome: TraceIngestOutcome {
+                rejected_spans,
+                ..Default::default()
+            },
+            failure_messages,
         };
 
         let main_result: ServerResult<()> = async {
@@ -1314,6 +1319,36 @@ impl Instance {
         Ok(ingest_state.outcome)
     }
 
+    /// Drops spans whose timestamps do not fit the signed nanoseconds stored in
+    /// trace tables, recording each as rejected, so every data model reports
+    /// them per span instead of failing a chunk after earlier chunks committed.
+    fn reject_unrepresentable_spans(
+        groups: &mut [TraceSpanGroup],
+        failure_messages: &mut TraceFailureMessages,
+    ) -> usize {
+        let mut rejected = 0;
+        for group in groups {
+            group.spans.retain(|span| match span.timestamps_nano() {
+                Ok(_) => true,
+                Err(err) => {
+                    rejected += 1;
+                    let (cause, shown_cause) = Self::trace_failure_cause(&err);
+                    Self::push_trace_failure_message(
+                        failure_messages,
+                        "span_rejected",
+                        &cause,
+                        format!(
+                            "Rejected span {}:{}: {}",
+                            span.trace_id, span.span_id, shown_cause
+                        ),
+                    );
+                    false
+                }
+            });
+        }
+        rejected
+    }
+
     fn prepare_trace_aux_write(
         &self,
         mut aux_data: TraceAuxData,
```

**File**: `src/pipeline/src/etl/ctx_req.rs` (modified, +4/-0)
```diff
@@ -223,6 +223,10 @@ impl ContextReq {
         self.req.values().flatten()
     }
 
+    pub fn all_req_mut(&mut self) -> impl Iterator<Item = &mut RowInsertRequest> {
+        self.req.values_mut().flatten()
+    }
+
     pub fn map_len(&self) -> usize {
         self.req.len()
     }
```

**File**: `src/servers-api/src/batcher/table.rs` (modified, +88/-8)
```diff
@@ -902,6 +902,10 @@ mod tests {
 
     impl WorkerTest {
         async fn new(max_rows: usize, max_flushes: usize) -> Self {
+            Self::with_capacity(max_rows, max_flushes, 1).await
+        }
+
+        async fn with_capacity(max_rows: usize, max_flushes: usize, capacity: usize) -> Self {
             let backend = prepare_mocked_backend().await;
             let partitions = create_partition_rule_manager(backend.clone()).await;
             let (entered_tx, entered) = mpsc::unbounded_channel();
@@ -928,7 +932,7 @@ mod tests {
             let table = Arc::new(new_test_table_info(1, "table_1", [1, 2, 3].into_iter()));
             let key = batch_key_from_ctx(&table.name, &QueryContext::arc());
             let workers = Arc::new(WorkerRegistry::new());
-            let (tx, rx) = mpsc::channel(1);
+            let (tx, rx) = mpsc::channel(capacity);
             workers.get_or_insert_with(key.clone(), || tx.clone()).await;
             let (shutdown, _) = broadcast::channel(1);
             start_worker(
@@ -966,6 +970,23 @@ mod tests {
             count: usize,
             changed_schema: bool,
             table_info: TableInfoRef,
+        ) -> oneshot::Receiver<common_query::WriteProgress> {
+            let response_rx = self.enqueue(count, changed_schema, table_info).await;
+            // With capacity one, this proves the submitted command was dequeued.
+            drop(
+                timeout(WORKER_TIMEOUT, self.tx.reserve())
+                    .await
+                    .unwrap()
+                    .unwrap(),
+            );
+            response_rx
+        }
+
+        async fn enqueue(
+            &self,
+            count: usize,
+            changed_schema: bool,
+            table_info: TableInfoRef,
         ) -> oneshot::Receiver<common_query::WriteProgress> {
             let mut input = rows(1);
             input.rows = vec![input.rows[0].clone(); count];
@@ -992,13 +1013,6 @@ mod tests {
                 }))
                 .await
                 .unwrap();
-            // With capacity one, this proves the submitted command was dequeued.
-            drop(
-                timeout(WORKER_TIMEOUT, self.tx.reserve())
-                    .await
-                    .unwrap()
-                    .unwrap(),
-            );
             response_rx
         }
 
@@ -1162,4 +1176,70 @@ mod tests {
             .into_result()
             .unwrap();
     }
+
+    #[tokio::test]
+    async fn test_shutdown_drains_queued_submissions() {
+        const QUEUED: usize = 16;
+        const MAX_ROWS: usize = QUEUED + 2;
+        let mut worker = WorkerTest::with_capacity(MAX_ROWS, 2, QUEUED + 1).await;
+        let first = worker.enqueue(MAX_ROWS, false, worker.table.clone()).await;
+        let first_release = worker.entered().await;
+        // The schema change parks the worker on the in-flight flush, so later
+        // submissions stay queued until shutdown is already pending.
+        let mut receivers = vec![worker.enqueue(1, true, worker.table.clone()).await];
+        timeout(WORKER_TIMEOUT, async {
+            while worker.tx.capacity() != worker.tx.max_capacity() {
+                tokio::task::yield_now().await;
+            }
+        })
+        .await
+        .unwrap();
+        for _ in 0..QUEUED {
+            receivers.push(worker.enqueue(1, true, worker.table.clone()).await);
+        }
+        worker.shutdown.send(()).unwrap();
+        first_release.send(()).unwrap();
+        worker.entered().await.send(()).unwrap();
+        timeout(WORKER_TIMEOUT, first)
+            .await
+            .unwrap()
+            .unwrap()
+            .into_result()
+            .unwrap();
+        for receiver in receivers {
+            let progress = timeout(WORKER_TIMEOUT, receiver)
+                .await
+                .unwrap()
+                .expect("queued submission was dropped on shutdown");
+            assert_eq!(1, progress.into_result().unwrap());
+        }
+        worker.stopped().await;
+    }
+
+    #[tokio::test]
+    async fn test_shutdown_stops_waiting_for_a_flush_permit() {
+        let mut worker = WorkerTest::new(1, 1).await;
+        let first = worker.submit(1, false).await;
+        let first_release = worker.entered().await;
+        // The only permit is held by the first flush, so the worker waits for it here.
+        let second = worker.submit(1, false).await;
+        worker.shutdown.send(()).unwrap();
+        // Shutdown flushes inline instead of waiting behind the held permit.
+        let second_release = worker.entered().await;
+        second_release.send(()).unwrap();
+        timeout(WORKER_TIMEOUT, second)
+            .await
+            .unwrap()
+            .unwrap()
+            .into_result()
+            .unwrap();
+        first_release.send(()).unwrap();
+        timeout(WORKER_TIMEOUT, first)
+            .await
+            .unwrap()
+            .unwrap()
+            .into_result()
+            .unwrap();
```

**File**: `src/servers-api/src/batcher/table/pending_worker.rs` (modified, +42/-11)
```diff
@@ -73,14 +73,16 @@ pub(in crate::batcher::table) fn start_worker(
     notifier: FlowNotifier,
     idle_timeout: Duration,
 ) {
+    // Subscribe before spawning so a shutdown sent before the worker's first poll is not missed.
+    let mut shutdown_rx = shutdown.subscribe();
     spawn_global(async move {
         let mut pending = PendingCore::new(flush_policy);
         let mut identity: Option<BatchIdentity> = None;
         // Handles are retained only for the table identity and schema transition barrier. Dropping
         // them on shutdown detaches writes, matching the Prom worker contract.
         let mut flushes: Vec<JoinHandle<()>> = Vec::new();
-        let mut shutdown_rx = shutdown.subscribe();
         let mut closing = false;
+        let mut shutting_down = false;
         let idle_timer = sleep_until(Instant::now() + idle_timeout);
         tokio::pin!(idle_timer);
         loop {
@@ -92,7 +94,7 @@ pub(in crate::batcher::table) fn start_worker(
                             let next_identity = BatchIdentity::new(&batch);
                             if identity.as_ref().is_some_and(|identity| *identity != next_identity) {
                                 if let Some(old) = drain_batch(&mut pending, None)
-                                    && let Some(task) = spawn_flush(old, &flush_limiter, inserter.clone(), notifier.clone()).await {
+                                    && let Some(task) = dispatch_flush(old, &mut shutting_down, &mut shutdown_rx, &mut rx, &flush_limiter, inserter.clone(), notifier.clone()).await {
                                     flushes.push(task);
                                 }
                                 // Finish writes from the previous table definition before switching.
@@ -126,17 +128,27 @@ pub(in crate::batcher::table) fn start_worker(
                     idle_timer.as_mut().reset(Instant::now() + idle_timeout);
                     None
                 }
-                _ = shutdown_rx.recv() => {
-                    if let Some(batch) = drain_batch(&mut pending, None) {
-                        flush_batch(batch, inserter.clone(), notifier.clone()).await;
-                    }
-                    break;
+                _ = shutdown_rx.recv(), if !shutting_down => {
+                    // Queued submissions were already admitted, and some may be
+                    // acknowledged. Drain them; `None` flushes the remainder.
+                    rx.close();
+                    closing = true;
+                    shutting_down = true;
+                    None
                 }
             };
             if let Some(batch) = batch {
                 flushes.retain(|task| !task.is_finished());
-                if let Some(task) =
-                    spawn_flush(batch, &flush_limiter, inserter.clone(), notifier.clone()).await
+                if let Some(task) = dispatch_flush(
+                    batch,
+                    &mut shutting_down,
+                    &mut shutdown_rx,
+                    &mut rx,
+                    &flush_limiter,
+                    inserter.clone(),
+                    notifier.clone(),
+                )
+                .await
                 {
                     flushes.push(task);
                 }
@@ -165,13 +177,32 @@ fn drain_batch(
     })
 }
 
-async fn spawn_flush(
+/// Flushes inline during shutdown instead of waiting behind in-flight flushes for a permit,
+/// including when shutdown arrives while waiting.
+async fn dispatch_flush(
     batch: Batch,
+    shutting_down: &mut bool,
+    shutdown_rx: &mut broadcast::Receiver<()>,
+    rx: &mut mpsc::Receiver<WorkerCommand>,
     limiter: &FlushLimiter,
     inserter: Arc<Inserter>,
     notifier: FlowNotifier,
 ) -> Option<JoinHandle<()>> {
-    match limiter.acquire().await {
+    if *shutting_down {
+        flush_batch(batch, inserter, notifier).await;
+        return None;
+    }
+    let permit = tokio::select! {
+        biased;
+        _ = shutdown_rx.recv() => {
+            rx.close();
+            *shutting_down = true;
+            flush_batch(batch, inserter, notifier).await;
+            return None;
+        }
+        permit = limiter.acquire() => permit,
+    };
+    match permit {
         Ok(permit) => Some(spawn_global(async move {
             let _permit = permit;
             flush_batch(batch, inserter, notifier).await;
```

**File**: `src/servers-api/src/grpc/context_auth.rs` (modified, +21/-1)
```diff
@@ -136,7 +136,7 @@ pub async fn check_auth(
         &[AUTHORIZATION_HEADER, http::header::AUTHORIZATION.as_str()],
     )?
     .map(|x| {
-        if x.len() > 5 && x[0..5].eq_ignore_ascii_case("Basic") {
+        if x.len() > 5 && x.as_bytes()[..5].eq_ignore_ascii_case(b"Basic") {
             x.try_into()
         } else {
             // compatible with old version
@@ -429,4 +429,24 @@ mod tests {
         );
         assert_eq!(ctx.current_schema(), "analytics");
     }
+
+    #[tokio::test]
+    async fn test_check_auth_rejects_multibyte_scheme_prefix() {
+        let provider: UserProviderRef = Arc::new(
+            auth::static_user_provider_from_option("static_user_provider:cmd:greptime=greptime")
+                .unwrap(),
+        );
+        let mut headers = MetadataMap::new();
+        // Byte 5 falls inside `é`.
+        headers.insert(
+            http::header::AUTHORIZATION.as_str(),
+            "abcdéZ3JlcHRpbWU6Z3JlcHRpbWU="
+                .as_bytes()
+                .try_into()
+                .unwrap(),
+        );
+        let ctx = create_query_context_from_grpc_metadata(&headers, &Default::default()).unwrap();
+        let err = check_auth(Some(provider), &headers, ctx).await.unwrap_err();
+        assert_eq!(err.code(), tonic::Code::Unauthenticated);
+    }
 }
```

**File**: `src/servers-api/src/opentsdb/codec.rs` (modified, +27/-1)
```diff
@@ -55,10 +55,36 @@ impl DataPoint {
         // 999999999999 (12 digits) is "Sun Sep 09 2001 01:46:39 UTC",
         // so timestamp digits less than 13 means we got seconds here.
         // (We are not expecting to store data that is 21 years ago, are we?)
-        if t.abs().to_string().len() < 13 {
+        if t.unsigned_abs() < 1_000_000_000_000 {
             t * 1000
         } else {
             t
         }
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    #[test]
+    fn test_timestamp_to_millis() {
+        assert_eq!(
+            DataPoint::timestamp_to_millis(999_999_999_999),
+            999_999_999_999_000
+        );
+        assert_eq!(
+            DataPoint::timestamp_to_millis(1_000_000_000_000),
+            1_000_000_000_000
+        );
+        assert_eq!(
+            DataPoint::timestamp_to_millis(-999_999_999_999),
+            -999_999_999_999_000
+        );
+        assert_eq!(
+            DataPoint::timestamp_to_millis(-1_000_000_000_000),
+            -1_000_000_000_000
+        );
+        assert_eq!(DataPoint::timestamp_to_millis(i64::MIN), i64::MIN);
+    }
+}
```

**File**: `src/servers-api/src/otlp/metrics.rs` (modified, +28/-16)
```diff
@@ -969,9 +969,12 @@ fn write_data_point_value(
     table: &mut TableData,
     row: &mut Vec<Value>,
     field: &str,
-    value: &Option<number_data_point::Value>,
+    data_point: &NumberDataPoint,
 ) -> Result<()> {
-    match value {
+    if has_no_recorded_value(data_point.flags) {
+        return row_writer::write_f64(table, field, f64::from_bits(PROMETHEUS_STALE_NAN_BITS), row);
+    }
+    match &data_point.value {
         Some(number_data_point::Value::AsInt(val)) => {
             // we coerce all values to f64
             row_writer::write_f64(table, field, *val as f64, row)?;
@@ -1066,7 +1069,7 @@ fn encode_gauge(
             metric_ctx,
         )?;
 
-        write_data_point_value(table, &mut row, greptime_value(), &data_point.value)?;
+        write_data_point_value(table, &mut row, greptime_value(), data_point)?;
         exemplars::append(
             exemplars,
             &data_point.exemplars,
@@ -1113,16 +1116,7 @@ fn encode_sum(
             metric_ctx,
         )?;
         write_temporality_tag(table, &mut row, is_delta)?;
-        if has_no_recorded_value(data_point.flags) {
-            row_writer::write_f64(
-                table,
-                greptime_value(),
-                f64::from_bits(PROMETHEUS_STALE_NAN_BITS),
-                &mut row,
-            )?;
-        } else {
-            write_data_point_value(table, &mut row, greptime_value(), &data_point.value)?;
-        }
+        write_data_point_value(table, &mut row, greptime_value(), data_point)?;
         exemplars::append(
             exemplars,
             &data_point.exemplars,
@@ -1400,6 +1394,14 @@ fn encode_summary(
     let sum_name = format!("{}{}", metric_name, SUM_TABLE_SUFFIX);
 
     for data_point in &summary.data_points {
+        let stale = has_no_recorded_value(data_point.flags);
+        let value_or_stale = |value: f64| {
+            if stale {
+                f64::from_bits(PROMETHEUS_STALE_NAN_BITS)
+            } else {
+                value
+            }
+        };
         {
             let quantile_table = table_writer.get_or_default_table_data(
                 metric_name,
@@ -1419,7 +1421,12 @@ fn encode_summary(
                     metric_ctx,
                 )?;
                 row_writer::write_tag(quantile_table, "quantile", quantile.quantile, &mut row)?;
-                row_writer::write_f64(quantile_table, greptime_value(), quantile.value, &mut row)?;
+                row_writer::write_f64(
+                    quantile_table,
+                    greptime_value(),
+                    value_or_stale(quantile.value),
+                    &mut row,
+                )?;
                 quantile_table.add_row(row);
             }
         }
@@ -1443,7 +1450,7 @@ fn encode_summary(
             row_writer::write_f64(
                 count_table,
                 greptime_value(),
-                data_point.count as f64,
+                value_or_stale(data_point.count as f64),
                 &mut row,
             )?;
 
@@ -1467,7 +1474,12 @@ fn encode_summary(
                 metric_ctx,
             )?;
 
-            row_writer::write_f64(sum_table, greptime_value(), data_point.sum, &mut row)?;
+            row_writer::write_f64(
+                sum_table,
+                greptime_value(),
+                value_or_stale(data_point.sum),
+                &mut row,
+            )?;
 
             sum_table.add_row(row);
         }
```

**File**: `src/servers-api/src/otlp/metrics/prepare.rs` (modified, +8/-5)
```diff
@@ -159,13 +159,10 @@ pub fn prepare_metrics(
                 };
                 match data {
                     metric::Data::Gauge(mut data) => {
-                        prepare_points!(data, Gauge, |point: &NumberDataPoint| point
-                            .value
-                            .is_none())
+                        prepare_points!(data, Gauge, number_point_omits_value)
                     }
                     metric::Data::Sum(mut data) => {
-                        prepare_points!(data, Sum, |point: &NumberDataPoint| point.value.is_none()
-                            && !has_no_recorded_value(point.flags))
+                        prepare_points!(data, Sum, number_point_omits_value)
                     }
                     metric::Data::Histogram(mut data) => {
                         prepare_points!(data, Histogram, |_| false)
@@ -181,6 +178,12 @@ pub fn prepare_metrics(
     Ok(prepared)
 }
 
+/// A stale point has no value but still writes StaleNaN, so it keeps the
+/// value-carrying layout.
+fn number_point_omits_value(point: &NumberDataPoint) -> bool {
+    point.value.is_none() && !has_no_recorded_value(point.flags)
+}
+
 fn scalar_attribute_names(attrs: &[KeyValue]) -> impl Iterator<Item = &str> {
     attrs.iter().filter_map(|attr| {
         matches!(
```

---

### Incident Patch 2: `0d3228e8` (2026-12-21)
**Commit Message**: fix(servers): stop dropping Flight DoPut responses when the channel is full (#11428)

* fix(servers): stop dropping Flight DoPut responses when the channel is full

DoPut pushed each per-request response with try_send on a 32-slot
channel and ignored TrySendError::Full. Hyper only polls the response
body while the client's HTTP/2 window has room, so a client that reads
responses late fills the channel and later responses are dropped. When
the dropped one is the error, the producer stops, the channel closes,
and the call ends with OK: the client sees success for a stream whose
remaining batches were never written.

Await send instead. A full channel now pauses request reading, so HTTP/2
flow control pushes back on the client. A disconnected client still
closes the receiver and ends the task.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(frontend): release the bulk insert memory guard before yielding the response

The DoPut stream kept each request's MemoryGuard alive across the yield of
its response, so a client that reads responses late held one batch of the
shared request memory quota while the handler waited to send. Other
requests could then fail with MemoryLimitExceed

**File**: `src/frontend/src/instance.rs` (modified, +51/-0)
```diff
@@ -3533,6 +3533,57 @@ mod tests {
         Ok(EmptyTable::from_table_info(&table_info))
     }
 
+    #[tokio::test]
+    async fn test_bulk_insert_releases_memory_quota_before_response_is_consumed() {
+        use common_grpc::flight::{FlightEncoder, FlightMessage};
+        use servers::query_handler::grpc::GrpcQueryHandler;
+        use servers_api::grpc::flight::PutRecordBatchRequestStream;
+        use servers_api::request_memory_limiter::ServerMemoryLimiter;
+
+        let table_info = test_table_info(1024, "bulk").unwrap();
+        let catalog = catalog::memory::MemoryCatalogManager::new_with_table(
+            test_table(1024, "bulk").unwrap(),
+        );
+        let kv = Arc::new(MemoryKvBackend::new());
+        let instance = FrontendBuilder::new(
+            FrontendOptions::default(),
+            kv.clone(),
+            test_cache_registry(kv).unwrap(),
+            catalog,
+            Arc::new(client::client_manager::NodeClients::default()),
+            Arc::new(NoopProcedureExecutor),
+            Arc::new(ProcessManager::new("bulk-memory".into(), None)),
+        )
+        .try_build()
+        .await
+        .unwrap();
+
+        let schema = table_info.meta.schema.arrow_schema().clone();
+        let mut schema_data = FlightEncoder::default().encode_schema(&schema);
+        schema_data.flight_descriptor = Some(arrow_flight::FlightDescriptor::new_path(vec![
+            "bulk".to_string(),
+        ]));
+        // An empty batch completes without a datanode, but its flight data still takes quota.
+        let batch = datafusion::arrow::record_batch::RecordBatch::new_empty(schema);
+        let mut flight_data = vec![schema_data];
+        flight_data.extend(FlightEncoder::default().encode(FlightMessage::RecordBatch(batch)));
+
+        let limiter = ServerMemoryLimiter::new(1 << 20, Default::default());
+        let requests = PutRecordBatchRequestStream::new(
+            futures::stream::iter(flight_data.into_iter().map(Ok)),
+            "greptime".to_string(),
+            "public".to_string(),
+            Some(limiter.clone()),
+        )
+        .await
+        .unwrap();
+        let mut responses = instance.handle_put_record_batch_stream(requests, QueryContext::arc());
+        responses.next().await.unwrap().unwrap();
+
+        // The stream is not polled again until the client reads this response.
+        assert_eq!(limiter.used_bytes(), 0);
+    }
+
     fn test_physical_table(table_id: u32, table_name: &str) -> TestResult<table::TableRef> {
         let mut table_info = test_table_info(table_id, table_name)?;
         table_info
```

**File**: `src/frontend/src/instance/grpc.rs` (modified, +17/-11)
```diff
@@ -548,17 +548,23 @@ impl Instance {
 
                 let request_id = request.request_id;
                 let start = Instant::now();
-                let rows = inserter
-                    .handle_bulk_insert(
-                        table_ref.clone().unwrap(),
-                        request.flight_data,
-                        request.record_batch,
-                        request.schema_bytes,
-                        ctx.skip_wal(),
-                        ctx.channel(),
-                    )
-                    .await
-                    .context(TableOperationSnafu)?;
+                let rows = {
+                    // Owning the request in this block releases its memory guard once the
+                    // insert finishes. Otherwise the guard lives across the `yield` until the
+                    // consumer polls again, which a client that reads responses late delays.
+                    let request = request;
+                    inserter
+                        .handle_bulk_insert(
+                            table_ref.clone().unwrap(),
+                            request.flight_data,
+                            request.record_batch,
+                            request.schema_bytes,
+                            ctx.skip_wal(),
+                            ctx.channel(),
+                        )
+                        .await
+                        .context(TableOperationSnafu)?
+                };
                 let elapsed_secs = start.elapsed().as_secs_f64();
                 yield DoPutResponse::new(request_id, rows, elapsed_secs);
             }
```

**File**: `src/servers-api/src/error.rs` (modified, +10/-1)
```diff
@@ -650,6 +650,13 @@ pub enum Error {
         location: Location,
     },
 
+    #[snafu(display("DoPut client has {pending} unread responses"))]
+    UnreadPutResponses {
+        pending: usize,
+        #[snafu(implicit)]
+        location: Location,
+    },
+
     #[snafu(transparent)]
     Operator {
         source: operator::error::Error,
@@ -810,7 +817,9 @@ impl ErrorExt for Error {
 
             Suspended { .. } => StatusCode::Suspended,
 
-            MemoryLimitExceeded { .. } | WriteRejected { .. } => StatusCode::RateLimited,
+            MemoryLimitExceeded { .. } | WriteRejected { .. } | UnreadPutResponses { .. } => {
+                StatusCode::RateLimited
+            }
 
             GreptimeProto { source, .. } => source.status_code(),
             Partition { source, .. } => source.status_code(),
```

**File**: `src/servers-api/src/grpc/flight.rs` (modified, +3/-11)
```diff
@@ -28,7 +28,7 @@ use arrow_flight::{
 use async_trait::async_trait;
 use bytes::{self, Bytes};
 use common_error::ext::ErrorExt;
-use common_grpc::flight::do_put::{DoPutMetadata, DoPutResponse};
+use common_grpc::flight::do_put::DoPutMetadata;
 use common_grpc::flight::{
     FLOW_EXTENSIONS_METADATA_KEY, FlightDecoder, FlightMessage, SNAPSHOT_SEQS_METADATA_KEY,
 };
@@ -48,8 +48,6 @@ use session::context::{Channel, QueryContextRef};
 use snafu::{IntoError, OptionExt, ResultExt, ensure};
 use table::requests::AUTO_CREATE_TABLE_KEY;
 use table::table_name::TableName;
-use tokio::sync::mpsc;
-use tokio_stream::wrappers::ReceiverStream;
 use tonic::{Request, Response, Status, Streaming};
 
 use crate::error::{InvalidParameterSnafu, InvalidQuerySnafu, Result, ToJsonSnafu};
@@ -266,21 +264,15 @@ impl FlightCraft for GreptimeRequestHandler {
         }
         context_auth::check_auth(self.user_provider.clone(), &headers, query_ctx.clone()).await?;
 
-        const MAX_PENDING_RESPONSES: usize = 32;
-        let (tx, rx) = mpsc::channel::<TonicResult<DoPutResponse>>(MAX_PENDING_RESPONSES);
-
         let stream = PutRecordBatchRequestStream::new(
             stream,
             query_ctx.current_catalog().to_string(),
             query_ctx.current_schema(),
             limiter,
         )
         .await?;
-        // Ack immediately when stream is created successfully (in Init state)
-        let _ = tx.send(Ok(DoPutResponse::new(0, 0, 0.0))).await;
-        self.put_record_batches(stream, tx, query_ctx).await;
-
-        let response = ReceiverStream::new(rx)
+        let response = self
+            .put_record_batches(stream, query_ctx)
             .and_then(|response| {
                 future::ready({
                     serde_json::to_vec(&response)
```

**File**: `src/servers-api/src/grpc/greptime_handler.rs` (modified, +175/-11)
```diff
@@ -37,21 +37,29 @@ use common_session::ReadPreference;
 use common_telemetry::tracing_context::{FutureExt, TracingContext};
 use common_telemetry::{debug, error, tracing, warn};
 use common_time::timezone::parse_timezone;
-use futures_util::{FutureExt as _, StreamExt};
+use futures_util::{FutureExt as _, Stream, StreamExt, future, stream};
 use session::context::{Channel, QueryContextBuilder, QueryContextRef};
 use session::hints::{INSERT_SKIP_WAL_HINT, READ_PREFERENCE_HINT, is_reserved_extension_key};
 use snafu::{OptionExt, ResultExt};
-use tokio::sync::mpsc;
 use tokio::sync::mpsc::error::TrySendError;
+use tokio::sync::{mpsc, oneshot};
+use tokio_stream::wrappers::ReceiverStream;
 use tokio_util::task::AbortOnDropHandle;
 use tonic::Status;
 
-use crate::error::{AuthSnafu, InvalidQuerySnafu, JoinTaskSnafu, Result, UnknownHintSnafu};
+use crate::error::{
+    AuthSnafu, InvalidQuerySnafu, JoinTaskSnafu, Result, UnknownHintSnafu, UnreadPutResponsesSnafu,
+};
 use crate::grpc::flight::PutRecordBatchRequestStream;
 use crate::grpc::{FlightCompression, TonicResult, context_auth};
 use crate::metrics::{self, METRIC_AUTH_FAILURE, METRIC_SERVER_GRPC_DB_REQUEST_TIMER};
 use crate::query_handler::grpc::ServerGrpcQueryHandlerRef;
 
+/// Responses a DoPut stream holds for a client that has not read them; past this the stream
+/// ends with `ResourceExhausted`. A queued response is 32 bytes (`Status` is boxed), so this
+/// caps a stream at about 32 KiB plus the messages of queued errors.
+const MAX_PENDING_PUT_RESPONSES: usize = 1024;
+
 #[derive(Clone)]
 pub struct GreptimeRequestHandler {
     handler: ServerGrpcQueryHandlerRef,
@@ -223,12 +231,17 @@ impl GreptimeRequestHandler {
         }
     }
 
-    pub(crate) async fn put_record_batches(
+    /// Returns an initial ack followed by one response per handled batch.
+    pub(crate) fn put_record_batches(
         &self,
         stream: PutRecordBatchRequestStream,
-        result_sender: mpsc::Sender<TonicResult<DoPutResponse>>,
         query_ctx: QueryContextRef,
-    ) {
+    ) -> impl Stream<Item = TonicResult<DoPutResponse>> + Send + 'static {
+        let (result_sender, result_receiver) = mpsc::channel(MAX_PENDING_PUT_RESPONSES);
+        let (exhausted_sender, exhausted_receiver) = oneshot::channel();
+        // Ack immediately when the stream is created successfully (in Init state).
+        let _ = result_sender.try_send(Ok(DoPutResponse::new(0, 0, 0.0)));
+
         let handler = self.handler.clone();
         let runtime = self
             .runtime
@@ -248,14 +261,32 @@ impl GreptimeRequestHandler {
                     }
                 }
 
-                if let Err(e) = result_sender.try_send(result.map_err(Status::from))
-                    && let TrySendError::Closed(_) = e
-                {
-                    warn!(r#""DoPut" client maybe unreachable, abort handling its message"#);
-                    break;
+                match result_sender.try_send(result.map_err(Status::from)) {
+                    Ok(()) => {}
+                    Err(TrySendError::Full(_)) => {
+                        warn!(r#""DoPut" client stopped reading responses, abort handling its message"#);
+                        let _ = exhausted_sender.send(Status::from(
+                            UnreadPutResponsesSnafu {
+                                pending: MAX_PENDING_PUT_RESPONSES,
+                            }
+                            .build(),
+                        ));
+                        break;
+                    }
+                    Err(TrySendError::Closed(_)) => {
+                        warn!(r#""DoPut" client maybe unreachable, abort handling its message"#);
+                        break;
+                    }
                 }
             }
         });
+
+        // The queue ends when the task above drops its sender, so the terminal error, if
+        // any, always comes after every queued response.
+        ReceiverStream::new(result_receiver).chain(
+            stream::once(exhausted_receiver)
+                .filter_map(|status| future::ready(status.ok().map(Err))),
+        )
     }
 }
 
@@ -734,6 +765,139 @@ mod tests {
         );
     }
 
+    struct PutResponsesHandler {
+        ok_responses: i64,
+        fail_last: bool,
+        stream_dropped: Arc<Notify>,
+    }
+
+    struct NotifyOnDrop(Arc<Notify>);
+
+    impl Drop for NotifyOnDrop {
+        fn drop(&mut self) {
+            self.0.notify_one();
+        }
+    }
+
+    #[async_trait]
+    impl GrpcQueryHandler for PutResponsesHandler {
+        async fn do_query(&self, _: QueryRequest, _: QueryContextRef) -> Result<Output> {
+            unreachable!()
+        }
+
+        fn handle_put_record_batch_stream(
+            &self,
+            _: PutRecordBatchRequestStream,
+            _: QueryContextRef,
+        ) -> BoxStream<'static, Result<DoPutResponse>> {
+            let guard = NotifyOnDrop(self.stream_dropped.clone());
+            let 
```

**File**: `src/servers-api/src/grpc/memory_limit.rs` (modified, +8/-5)
```diff
@@ -148,11 +148,9 @@ where
                         });
                     }
                     Err(e) => {
-                        return Ok(Status::resource_exhausted(format!(
-                            "request memory limit exceeded: {e}"
-                        ))
-                        .into_http::<axum::body::Body>()
-                        .into_response());
+                        return Ok(Status::from(e)
+                            .into_http::<axum::body::Body>()
+                            .into_response());
                     }
                 }
             }
@@ -171,6 +169,7 @@ mod tests {
 
     use axum::body::Body;
     use axum::response::IntoResponse;
+    use common_error::GREPTIME_DB_HEADER_ERROR_CODE;
     use common_memory_manager::OnExhaustedPolicy;
     use futures_util::future::BoxFuture;
     use http::{HeaderValue, StatusCode};
@@ -276,6 +275,10 @@ mod tests {
             Some("8"),
             "expected RESOURCE_EXHAUSTED grpc status"
         );
+        assert_eq!(
+            res.headers().get(GREPTIME_DB_HEADER_ERROR_CODE).unwrap(),
+            &(common_error::status_code::StatusCode::RateLimited as u32).to_string()
+        );
     }
 
     #[tokio::test]
```

---

### Incident Patch 3: `03cda27f` (2026-12-20)
**Commit Message**: test(promql): remove redundant kernel tests and fix tests that claim untested behavior (#11459)

* test(promql): check display child paths against the runtime registration

every_child_is_read_from_the_path_the_runtime_registers compared child_segments with literals, so a runtime path change went unnoticed. Build the execution state, register its metrics, and require every display path to find them. Also fold the without-grouping case into the aggregate test, assert the full instant line, and fail loudly when the window fixture is not a window.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* test(promql): fix map test docs that claim untested behavior

The map_time sparse-axis doc described a piece-cutting path the float kernel never takes; the comparison doc claimed NaN coverage with no NaN input (map_kernels_match_prometheus covers NaN comparisons). Also drop fixture-shape and duplicate assertions and use the shared reference helpers.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* test(promql): drop map tests of std and borrow guarantees

Remove the DataFusion UDF calibration sweep (abs/ceil/floor/sqrt are covered by the Prometheus fixtures and math_preserves_missing_and

**File**: `src/promql/src/grid_series/tests.rs` (modified, +6/-214)
```diff
@@ -12,7 +12,6 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
-use std::mem::size_of;
 use std::sync::Arc;
 
 use datafusion::arrow::array::{Float64Array, UInt32Array};
@@ -28,8 +27,8 @@ use rand::rngs::StdRng;
 use rand::{Rng, SeedableRng};
 
 use super::reference::{
-    Labels, OwnedHistogram, Points, assert_pieces_eq, assert_result_eq, field_schema, metric_of,
-    points_of, random_dense, run_ranges, series_of, stitch,
+    Labels, OwnedHistogram, Points, assert_pieces_eq, field_schema, metric_of, points_of,
+    random_dense, run_ranges, series_of, stitch,
 };
 use super::{GridSample, GridSeriesBuilder, merge_same_labelset};
 use crate::histogram_eval::float_histogram::FloatHistogram;
@@ -232,37 +231,6 @@ fn merge_keeps_every_row_of_many_disjoint_members() {
     );
 }
 
-#[test]
-fn merge_combines_disjoint_fields_at_one_point() {
-    let schema = grid_schema(2, 1);
-    let series = |row: [Option<f64>; 2]| {
-        let mut builder = GridSeriesBuilder::try_new(schema.clone()).unwrap();
-        builder.push(0, &row).unwrap();
-        builder
-            .finish(metric(0))
-            .unwrap()
-            .expect("the push retained one row")
-    };
-    let merged = merge_same_labelset(
-        &schema,
-        vec![series([Some(1.0), None]), series([None, Some(2.0)])],
-    )
-    .unwrap();
-    assert_eq!(merged.len(), 1);
-    assert_result_eq(
-        Some(&merged[0]),
-        &vec![vec![Some(1.0), Some(2.0)]],
-        &metric(0),
-    );
-    assert!(
-        merge_same_labelset(
-            &schema,
-            vec![series([Some(1.0), None]), series([Some(2.0), None])]
-        )
-        .is_err()
-    );
-}
-
 #[test]
 fn merge_keeps_histograms_and_rejects_any_doubled_field() {
     #[derive(Clone, Copy)]
@@ -431,33 +399,12 @@ fn runs_never_bridge_positions_without_a_value() {
     assert!(builder.has_pending());
 
     let series = builder.finish(metric(0)).unwrap().expect("two rows");
-    assert_eq!(
-        series.time.grid().expect("a grid series").spec().len as usize,
-        SPAN,
-        "the grid really holds a million positions"
-    );
     assert_eq!(run_ranges(&series), vec![(10, 1), (900_000, 1)]);
-    assert!(
-        !series.time.is_contiguous(),
-        "two far-apart rows are two runs"
-    );
-    assert_eq!(series.time.len(), 2, "two values, two rows");
-    assert_eq!(series.fields.len(), 1);
-    assert_eq!(
-        series.fields.as_slice()[0].len(),
-        2,
-        "the one field holds a row per value"
-    );
     let values = match series.fields.as_slice()[0].dense() {
         Some(DenseSamplesRef::Float(values)) => values,
         _ => panic!("expected float samples"),
     };
-    assert_eq!(values.len(), 2, "the value buffer holds one row per value");
     assert_eq!(values.values().as_ref(), &[1.0, 2.0]);
-    assert!(
-        std::mem::size_of_val(values.values().as_ref()) < SPAN / 1000,
-        "the value buffer is sized by the span, not by the values"
-    );
     assert_eq!(
         (series.time.timestamp(0), series.time.timestamp(1)),
         (Some(-5_000 + 10 * 1_000), Some(-5_000 + 900_000 * 1_000))
@@ -524,12 +471,7 @@ fn a_multi_run_series_keeps_one_row_per_value() {
         Some(DenseSamplesRef::Float(values)) => values,
         _ => panic!("expected float samples"),
     };
-    assert_eq!(values.len(), 6);
     assert_eq!(values.values().as_ref(), &[0.0, 1.0, 2.0, 3.0, 4.0, 5.0]);
-    assert_eq!(
-        std::mem::size_of_val(values.values().as_ref()),
-        6 * size_of::<f64>()
-    );
     let mut cursor = series.fields.as_slice()[0].cursor();
     let read: Vec<(usize, f64)> = series
         .time
@@ -862,15 +804,9 @@ fn merge_rejects_fragments_whose_fields_do_not_fill_their_axis() {
 mod acceptance {
     use std::sync::Arc;
 
-    use datafusion::arrow::array::Float64Array;
-    use datatypes::series::samples::{
-        DenseSamplesRef, SampleRef, Samples, Series, SeriesFields, SeriesSchema,
-    };
-    use datatypes::series::time::{GridSpan, TimeAxis};
+    use datatypes::series::samples::{DenseSamplesRef, SampleRef, Series, SeriesSchema};
 
-    use super::super::reference::{
-        Labels, OwnedHistogram, Points, expand, metric_of, run_ranges, sparse_series, stitch,
-    };
+    use super::super::reference::{OwnedHistogram, expand, run_ranges, stitch};
     use super::super::{GridSample, GridSeriesBuilder};
     use super::{grid_schema, metric};
 
@@ -1054,7 +990,7 @@ mod acceptance {
         let schema = grid_schema(2, POINTS as u64);
         let text = "0/0/0/3ff0000000000000/3ff0000000000000/0/1_1/3ff0000000000000///";
         let owned = OwnedHistogram::parse(text);
-        // Field 0 is mixed, field 1 all-histogram; positions 2, 4, 5 and 7 are holes.
+        // Field 0 holds floats, field 1 histograms; positions 2, 4, 5 and 7 are holes.
         let rows: [(usize, Option<f64>, bool); 4] = [
             (0, Some(0.0), false),
```

**File**: `src/promql/src/info/tests.rs` (modified, +5/-20)
```diff
@@ -15,12 +15,12 @@
 use std::collections::BTreeMap;
 use std::sync::Arc;
 
-use datatypes::series::samples::{FieldSpec, SampleRef, Series, SeriesSchema};
+use datatypes::series::samples::{SampleRef, Series, SeriesSchema};
 use datatypes::series::time::{EvalGrid, GridSpec};
 
 use crate::golden::blocks;
 use crate::grid_series::reference::{
-    Labels, OwnedHistogram, Points, labels_of, metric_of, points_of, sparse_series,
+    Labels, OwnedHistogram, Points, field_schema, labels_of, metric_of, points_of, sparse_series,
 };
 use crate::grid_series::{GridSample, GridSeriesBuilder};
 use crate::histogram_eval::float_histogram::FloatHistogram;
@@ -56,13 +56,7 @@ fn info_matches_prometheus() {
             keep_unmatched: spec[1] == "true",
             name_matchers: list(spec[2]).into_iter().map(name_matcher).collect(),
         };
-        let schema = Arc::new(SeriesSchema {
-            fields: vec![FieldSpec {
-                name: Arc::from("value"),
-            }]
-            .into(),
-            eval_grid: Some(Arc::new(EvalGrid::try_new(case.grid).unwrap())),
-        });
+        let schema = field_schema(1, &Arc::new(EvalGrid::try_new(case.grid).unwrap()));
         let (mut base, mut infos) = (Vec::new(), Vec::new());
         let mut expected: BTreeMap<Labels, Points> = BTreeMap::new();
         for line in &case.lines {
@@ -112,17 +106,8 @@ fn info_matches_prometheus() {
 }
 
 fn grid_schema(fields: usize) -> Arc<SeriesSchema> {
-    Arc::new(SeriesSchema {
-        fields: (0..fields)
-            .map(|field| FieldSpec {
-                name: Arc::from(format!("f{field}")),
-            })
-            .collect::<Vec<_>>()
-            .into(),
-        eval_grid: Some(Arc::new(
-            EvalGrid::try_new(GridSpec::try_new(0, 10_000, 1).unwrap()).unwrap(),
-        )),
-    })
+    let grid = GridSpec::try_new(0, 10_000, 1).unwrap();
+    field_schema(fields, &Arc::new(EvalGrid::try_new(grid).unwrap()))
 }
 
 fn one_point(
```

**File**: `src/promql/src/map/tests.rs` (modified, +2/-125)
```diff
@@ -22,12 +22,8 @@ mod prometheus;
 use std::sync::Arc;
 
 use common_query::prometheus::PROMETHEUS_STALE_NAN_BITS;
-use datafusion::functions::math;
-use datafusion_common::config::ConfigOptions;
-use datafusion_expr::{ColumnarValue, ScalarFunctionArgs};
-use datatypes::arrow::array::{AsArray, UInt32Array};
+use datatypes::arrow::array::UInt32Array;
 use datatypes::arrow::buffer::NullBuffer;
-use datatypes::arrow::datatypes::{DataType, Field, Float64Type};
 use datatypes::series::histogram::{
     BucketSideView, CounterResetHint, HistogramBatch, HistogramBatchBuilder, HistogramView,
 };
@@ -36,7 +32,7 @@ use datatypes::series::time::{EvalGrid, GridRange, GridSpan, GridSpec};
 use datatypes::series::{Label, SeriesLabels};
 
 use super::*;
-use crate::functions::IeeeSqrt;
+use crate::grid_series::reference::run_ranges;
 
 fn schema(names: &[&str]) -> SeriesSchema {
     SeriesSchema {
@@ -83,18 +79,6 @@ fn floats(samples: &[Option<f64>]) -> Samples {
     Samples::from_float(Float64Array::from(samples.to_vec()))
 }
 
-/// The `(start, len)` of every run of a mapped result, in grid order.
-fn run_ranges(result: &Series) -> Vec<(usize, usize)> {
-    if result.time.grid().is_none() {
-        panic!("lost grid axis: {:?}", result.time);
-    }
-    result
-        .time
-        .runs()
-        .map(|run| (run.position, run.len))
-        .collect()
-}
-
 /// The `(start, len)` of one run together with the field-`field` values it carries.
 type RunFloats = Vec<((usize, usize), Vec<Option<f64>>)>;
 
@@ -268,14 +252,8 @@ fn short_multifield_slices_keep_absolute_grid_and_labels() {
     assert!(Arc::ptr_eq(grid, schema.eval_grid.as_ref().unwrap()));
     assert_eq!(output.time.timestamp(0), Some(4500));
     assert_eq!(output.time.timestamp(2), Some(5500));
-    // Prometheus drops the name; main keeps it because its HTTP adapter follows Call arguments.
     assert_eq!(output.metric.name(), None);
     assert_eq!(output.metric.tags(), &input.metric.tags()[1..]);
-    assert_eq!(input.metric.name(), Some("requests"));
-    assert_floats(
-        input.fields.get(0).unwrap(),
-        &[Some(-1.2), None, Some(-3.2)],
-    );
     for (field, lengths) in output.fields.iter().zip([[2, 1], [1, 2]]) {
         assert_eq!(
             field
@@ -461,96 +439,6 @@ fn mismatched_schema_and_mutated_field_lengths_return_typed_errors() {
     );
 }
 
-fn ordinary_math(op: MathOp, input: Float64Array) -> Float64Array {
-    // Calibration against main's UDFs, whose values agree with Prometheus for these functions;
-    // the Prometheus engine's own results are checked in `prometheus`.
-    let number_rows = input.len();
-    let args = vec![ColumnarValue::Array(Arc::new(input))];
-    let udf = match op {
-        MathOp::Abs => math::abs(),
-        MathOp::Ceil => math::ceil(),
-        MathOp::Floor => math::floor(),
-        MathOp::Sqrt => Arc::new(IeeeSqrt::scalar_udf()),
-        _ => unreachable!("main agrees with Prometheus only for abs, ceil, floor and sqrt"),
-    };
-    let arg_fields = args
-        .iter()
-        .map(|arg| Arc::new(Field::new("value", arg.data_type(), true)))
-        .collect();
-    let output = udf
-        .invoke_with_args(ScalarFunctionArgs {
-            args,
-            arg_fields,
-            number_rows,
-            return_field: Arc::new(Field::new("output", DataType::Float64, true)),
-            config_options: Arc::new(ConfigOptions::default()),
-        })
-        .unwrap();
-    let ColumnarValue::Array(output) = output else {
-        panic!("expected array")
-    };
-    output.as_primitive::<Float64Type>().clone()
-}
-
-fn float_boundary_samples() -> Float64Array {
-    let mut samples = vec![
-        Some(-2.5),
-        Some((-0.5_f64).next_down()),
-        Some(-0.5),
-        Some((-0.5_f64).next_up()),
-        Some(0.5_f64.next_down()),
-        Some(0.5),
-        Some(0.5_f64.next_up()),
-        Some(2.5),
-        Some(123.456),
-    ];
-    // Both signs, every exponent, and mantissa boundaries cover zeros, subnormals, normal
-    // magnitudes, infinities, and signaling/quiet NaNs without a random seed or new dependency.
-    for exponent in 0..=0x7ff_u64 {
-        for mantissa in [0, 1, 1 << 51, (1 << 52) - 1] {
-            for sign in [0, 1_u64 << 63] {
-                samples.push(Some(f64::from_bits(sign | (exponent << 52) | mantissa)));
-            }
-        }
-        samples.push(None);
-    }
-    Float64Array::from(samples)
-}
-
-#[test]
-fn math_matches_main_udfs_across_float_boundaries() {
-    let input = float_boundary_samples();
-    let mut schema = schema(&["dense", "chunked"]);
-    let grid_len = u64::try_from(input.len() + 6).unwrap();
-    schema.eval_grid = Some(Arc::new(
-        EvalGrid::try_new(GridSpec::try_new(1000, 500, grid_len).unwrap()).unwrap(),
-    ));
-    let chunks = (0..input.len())
-        .step_by(61)
-        .map(|offset| Samples::from_float(input.slice(offset, 61.min(input.len() - offset))))
-        .c
```

**File**: `src/promql/src/map/tests/arithmetic.rs` (modified, +0/-1)
```diff
@@ -139,7 +139,6 @@ fn power_and_modulo_follow_go_special_cases() {
             .unwrap()
             .clone()
     };
-    // Main's DataFusion power fails on a zero base with a negative exponent.
     assert_floats(
         &field(ArithmeticOp::Power, ScalarOperand::Right(-1.0)),
         &[
```

**File**: `src/promql/src/map/tests/comparison.rs` (modified, +18/-71)
```diff
@@ -12,7 +12,12 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
+use datatypes::series::time::GridSpan;
+
 use super::*;
+use crate::grid_series::reference::{
+    Labels, Points, assert_result_eq, field_schema, metric_of, sparse_series,
+};
 
 #[test]
 fn filter_compares_fields_independently_and_trims_the_output() {
@@ -142,15 +147,6 @@ fn scalar_operations_produce_unlabelled_short_ranges() {
     assert_floats(output.fields.get(0).unwrap(), &[Some(f64::INFINITY); 3]);
     assert!(output.metric.name().is_none() && output.metric.tags().is_empty());
     assert!(matches!(&output.time, TimeAxis::Grid(actual) if actual == &range));
-    let output = constant_series(
-        &schema,
-        range.clone(),
-        f64::from(ComparisonOp::NotEqual.apply(f64::NAN, f64::NAN)),
-    )
-    .unwrap();
-    assert_floats(output.fields.get(0).unwrap(), &[Some(1.0); 3]);
-    assert!(output.metric.name().is_none() && output.metric.tags().is_empty());
-    assert!(matches!(&output.time, TimeAxis::Grid(actual) if actual == &range));
 }
 
 /// A histogram has no ordering against a scalar, so the literal comparison answers no value where
@@ -218,27 +214,11 @@ fn comparisons_reject_raw_axes_and_drop_histogram_positions() {
 /// `[(0, 2), (4, 1), (7, 1), (9, 1)]`.
 #[test]
 fn a_filter_over_runs_keeps_exactly_the_runs_that_pass() {
-    use datatypes::series::time::GridSpan;
-
     let grid = Arc::new(EvalGrid::try_new(GridSpec::try_new(0, 1_000, 12).unwrap()).unwrap());
-    let schema = Arc::new(SeriesSchema {
-        fields: vec![
-            FieldSpec {
-                name: Arc::from("a"),
-            },
-            FieldSpec {
-                name: Arc::from("b"),
-            },
-        ]
-        .into(),
-        eval_grid: Some(grid),
-    });
-    let labels =
-        crate::grid_series::reference::Labels::from([("host".to_string(), "a".to_string())]);
-    // Both fields carry the same row positions, so one `Points` map builds the fixture and each
-    // field gets its own values.
-    let mut a = crate::grid_series::reference::Points::new();
-    let mut b = crate::grid_series::reference::Points::new();
+    let schema = field_schema(2, &grid);
+    let labels = Labels::from([("host".to_string(), "a".to_string())]);
+    let mut a = Points::new();
+    let mut b = Points::new();
     // Only 0 and 9 pass in field 0 and only 4 in field 1; 1 and 7 fail in both, so they are the
     // positions a filter must drop rather than pad over.
     for (position, (first, second)) in [
@@ -263,27 +243,22 @@ fn a_filter_over_runs_keeps_exactly_the_runs_that_pass() {
         ],
     )
     .expect("the spans are ordered and inside the grid");
-    let field = |points: &crate::grid_series::reference::Points| {
+    let field = |points: &Points| {
         Samples::from_float(Float64Array::from(
             points
                 .values()
                 .map(|bits| f64::from_bits(*bits))
                 .collect::<Vec<_>>(),
         ))
     };
-    let metric = crate::grid_series::reference::metric_of(&labels);
     let input = Series::try_new(
         &schema,
-        metric.clone(),
+        metric_of(&labels),
         time,
         SeriesFields::try_from_vec(vec![field(&a), field(&b)])
             .expect("the two fields have the same length"),
     )
     .expect("the fields are aligned with the axis");
-    assert_eq!(
-        crate::grid_series::reference::run_ranges(&input),
-        vec![(0, 2), (4, 1), (7, 1), (9, 1)]
-    );
 
     // Greater than 4: field 0 keeps 5 at 0 and 6 at 9; field 1 keeps 8 at 4. Positions 1 and 7
     // fail in both fields.
@@ -301,52 +276,25 @@ fn a_filter_over_runs_keeps_exactly_the_runs_that_pass() {
         vec![(0, 1), (4, 1), (9, 1)],
         "a filter's output is a fragmented axis of exactly the kept runs"
     );
-    assert_eq!(output.time.len(), 3, "three kept positions, three rows");
-    assert_eq!(output.fields.len(), 2, "both fields survived the filter");
-    for (index, field) in output.fields.iter().enumerate() {
-        assert_eq!(
-            field.len(),
-            output.time.len(),
-            "field {index} is aligned with the axis"
-        );
-    }
     let mut expected = vec![vec![None; 2]; 12];
     expected[0] = vec![Some(5.0), None];
     expected[4] = vec![None, Some(8.0)];
     expected[9] = vec![Some(6.0), None];
-    crate::grid_series::reference::assert_result_eq(Some(&output), &expected, &input.metric);
-    // A padded envelope would have covered 0..=9 with rows at 1, 2, 3, 5, 6 and 8.
-    assert!(
-        output.time.len() < 10,
-        "the result carries {} rows, an envelope would carry 10",
-        output.time.len()
-    );
+    assert_result_eq(Some(&output), &expected, &input.metric);
 }
 
 /// A bool comparison keeps every position the input carries, so the output is the input's axis
-/// again -- and a comparison against NaN is false everywhere bu
```

**File**: `src/promql/src/map/tests/go_math.rs` (modified, +1/-4)
```diff
@@ -14,15 +14,12 @@
 
 use std::collections::BTreeMap;
 
+use crate::golden::hex;
 use crate::grid_series::reference::close;
 use crate::map::{ArithmeticOp, MathOp};
 
 const CASES: &str = include_str!("../go_math_cases.txt");
 
-fn hex(s: &str) -> f64 {
-    f64::from_bits(u64::from_str_radix(s, 16).unwrap())
-}
-
 /// Each function as the kernels evaluate it.
 fn evaluate(name: &str, args: &[f64]) -> f64 {
     let op = match (name, args) {
```

**File**: `src/promql/src/map/tests/math_functions.rs` (modified, +0/-2)
```diff
@@ -141,7 +141,6 @@ fn sgn_deg_and_rad_keep_prometheus_operation_order() {
             Some(f64::from_bits(0x40657c6513cad17a)),
         ],
     );
-    assert_ne!(11.0 * 180.0 / PI, 11.0_f64.to_degrees());
     assert_floats(
         &field(MathOp::Rad),
         &[
@@ -151,5 +150,4 @@ fn sgn_deg_and_rad_keep_prometheus_operation_order() {
             Some(f64::from_bits(0x3faacee9f37bebd5)),
         ],
     );
-    assert_ne!(3.0 * PI / 180.0, 3.0_f64.to_radians());
 }
```

**File**: `src/promql/src/map_label/tests.rs` (modified, +11/-31)
```diff
@@ -16,11 +16,15 @@ use std::collections::BTreeMap;
 use std::sync::Arc;
 
 use datafusion::error::Result;
-use datatypes::series::samples::{FieldSpec, Series, SeriesSchema};
+use datatypes::series::samples::{Series, SeriesSchema};
+use datatypes::series::time::{EvalGrid, GridSpec};
 
 use super::LabelRewrite;
 use crate::grid_series::merge_same_labelset;
-use crate::grid_series::reference::{canonical_bits, golden_cases, points_by_labels, series_of};
+use crate::grid_series::reference::{
+    Labels, Points, assert_result_eq, canonical_bits, field_schema, golden_cases, metric_of,
+    points_by_labels, run_ranges, series_of, sparse_series,
+};
 
 fn rewrite(
     schema: &Arc<SeriesSchema>,
@@ -40,13 +44,7 @@ fn label_functions_match_prometheus() {
     assert_eq!(cases.len(), 200);
     let (mut answers, mut merged, mut errors) = (0, 0, 0);
     for case in cases {
-        let schema = Arc::new(SeriesSchema {
-            fields: vec![FieldSpec {
-                name: Arc::from("value"),
-            }]
-            .into(),
-            eval_grid: Some(case.grid.clone()),
-        });
+        let schema = field_schema(1, &case.grid);
         let input = case
             .inputs
             .iter()
@@ -137,24 +135,9 @@ fn replacements_expand_like_go() {
 /// come back with the same runs and the same values, at the same absolute grid positions.
 #[test]
 fn a_label_function_keeps_the_runs_of_a_sparse_series() {
-    use crate::grid_series::reference::{
-        Dense, Labels, assert_result_eq, metric_of, run_ranges, sparse_series,
-    };
-
-    let grid = Arc::new(
-        datatypes::series::time::EvalGrid::try_new(
-            datatypes::series::time::GridSpec::try_new(0, 1_000, 10).unwrap(),
-        )
-        .unwrap(),
-    );
-    let schema = Arc::new(SeriesSchema {
-        fields: vec![FieldSpec {
-            name: Arc::from("value"),
-        }]
-        .into(),
-        eval_grid: Some(grid),
-    });
-    let mut points = crate::grid_series::reference::Points::new();
+    let grid = Arc::new(EvalGrid::try_new(GridSpec::try_new(0, 1_000, 10).unwrap()).unwrap());
+    let schema = field_schema(1, &grid);
+    let mut points = Points::new();
     for (position, value) in [(1, 1.0), (2, 2.0), (6, 6.0)] {
         points.insert(position, f64::to_bits(value));
     }
@@ -163,7 +146,6 @@ fn a_label_function_keeps_the_runs_of_a_sparse_series() {
         ("host".to_string(), "a.example.com".to_string()),
     ]);
     let input = sparse_series(&schema, &labels, &points).expect("three positions hold a value");
-    assert_eq!(run_ranges(&input), vec![(1, 2), (6, 1)]);
 
     let output = rewrite(
         &schema,
@@ -174,17 +156,15 @@ fn a_label_function_keeps_the_runs_of_a_sparse_series() {
     assert_eq!(output.len(), 1, "one input label set, one output");
     assert_eq!(
         run_ranges(&output[0]),
-        run_ranges(&input),
+        vec![(1, 2), (6, 1)],
         "a label function moved the rows"
     );
-    assert_eq!(output[0].time.len(), 3);
     assert_eq!(output[0].metric.get("instance"), Some("a"));
     // The value keeps its labels except the rewritten one, and the values are unchanged.
     let mut expected = vec![vec![None]; 10];
     expected[1] = vec![Some(1.0)];
     expected[2] = vec![Some(2.0)];
     expected[6] = vec![Some(6.0)];
-    let expected: Dense = expected;
     let mut metric = labels.clone();
     metric.insert("instance".to_string(), "a".to_string());
     assert_result_eq(Some(&output[0]), &expected, &metric_of(&metric));
```

#### Recent Merged Pull Requests:
- **PR #11503** (closed): perf(mito2): cut allocation and label work in series index merges (@v0y4g3r)
- **PR #11501** (2026-12-21): perf(mito2): decode Narthex tag dictionaries without per-value allocations (@killme2008)
- **PR #11500** (2026-12-21): chore(release): bump workspace version to 1.4.0-beta.2 (@discord9)
- **PR #11498** (closed): refactor(mito2): separate leader mode from region operations (@WenyXu)
- **PR #11496** (2026-12-21): fix(mito2): queue bulk inserts while entering staging (@WenyXu)
- **PR #11495** (2026-12-21): chore(release): sync v1.4.0-beta.2 with main at a3b732eff7d (@discord9)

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

## X. servers): fix ingestion protocol and table batcher bugs

**RULE**:
When implementing operations in `src/frontend/src/instance/otlp/trace_ingest.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GreptimeTeam/greptimedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `79ac65ec`: servers): fix ingestion protocol and table batcher bugs. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/frontend/src/instance/otlp/trace_ingest.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        mut groups: Vec<TraceSpanGroup>,
        let mut failure_messages = TraceFailureMessages::default();
        let rejected_spans = Self::reject_unrepresentable_spans(&mut groups, &mut failure_messages);
            outcome: TraceIngestOutcome {
                rejected_spans,
                ..Default::default()
            },
            failure_messages,
    /// Drops spans whose timestamps do not fit the signed nanoseconds stored in
    /// trace tables, recording each as rejected, so every data model reports
    /// them per span instead of failing a chunk after earlier chunks committed.
    fn reject_unrepresentable_spans(
        groups: &mut [TraceSpanGroup],
        failure_messages: &mut TraceFailureMessages,
    ) -> usize {
        let mut rejected = 0;
        for group in groups {
            group.spans.retain(|span| match span.timestamps_nano() {
                Ok(_) => true,
                Err(err) => {
                    rejected += 1;
                    let (cause, shown_cause) = Self::trace_failure_cause(&err);
                    Self::push_trace_failure_message(
                        failure_messages,
                        "span_rejected",
      
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        groups: Vec<TraceSpanGroup>,
            outcome: TraceIngestOutcome::default(),
            failure_messages: TraceFailureMessages::default(),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `79ac65ec` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
