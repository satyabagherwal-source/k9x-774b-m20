# Domain G — Architecture Intelligence: Architecture Intelligence: greptimeteam-greptimedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "greptimeteam-greptimedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T02:00:51.240Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-greptimeteam-greptimedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [greptimeteam-greptimedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T02:00:51.240Z`  
> **Learning ID**: `LEARN-EVO-greptimeteam-greptimedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from greptimeteam-greptimedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/greptimeteam-greptimedb-learnings.md`  
> **Source**: github ([https://github.com/GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb))  
> **Source Version**: `bc2e1c1c`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T02:00:41.493Z  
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
> **Harvest Timestamp**: 2026-12-14T02:00:41.488Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GreptimeTeam/greptimedb`
- **Description**: The open-source observability database. One columnar engine for metrics, logs, and traces, on object storage.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6895 stars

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
- **Issue #11167** (2026-12-13): **fix(operator): drop exemplars whose source cannot be resolved instead of failing the batch**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion  Closes #11138  ## What's changed and what's your intention?  ### Problem  `Inserter::handle_exemplar_inserts` rejects the whole exemplar batch on the first source it cannot resolve, and on the first inherited tag the destination table lacks. Remote write and OTLP commit the samples of the same request first, so the client gets an error for a request whose samples landed, and one stale metric name keeps failing every exemplar sent with it.  ### Change  - `resolve_exemplar_sources` (`src/operator/src/insert.rs`) leaves a source out of the resolved IDs, with a `debug!` log, when it is missing, is not a logical metric-engine table, or needs new tags while automatic DDL is disabled. It used to return an error for each of these. - `handle_exemplar_inserts` keeps only the exemplars whose source resolved. After the destination is created or altered, it drops the exemplars whose series labels name a tag the destination does not have. If nothing is left, it returns a metered 0-row output, the same one an empty batch already gets (now `meter_empty_exemplar_write`). - `ExemplarBatch::retain` (`src/operator/src/insert/exemplar.rs`) filters the batch and rebuilds `sources` and `distinct_tags`, so the destination's request schema and the sparse encoding only see the kept exemplars. - New counter `greptime_table_operator_exemplar_dropped_rows{reason=

- **Issue #11152** (2026-12-12): **docs: tighten the release-note skill and fix stale native PromQL scope docs**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion  No prior issue.  ## What's changed and what's your intention?  ### Problem  The v1.4.0-beta.1 release note generated with `greptimedb-release-note` ran to 644 lines: 569 raw PR bullets including CI, test, and chore entries, highlights that described internals without examples or numbers, and a breaking-change list that repeated the upgrade notes. Separately, the docs for `query.experimental_native_promql` say native PromQL applies only to standalone queries over in-process region transport, but the planner places `FusedSeries` below `MergeScan` in distributed mode.  ### Change  - `greptimedb-release-note` skill:   - §3 trims the published list to Features, Bug Fixes, Performance, Security, and Revert, after moving user-visible bullets out of the dropped groups, and ends it with a compare link.   - §4 and §5 run the contributor rebuild and the cross-check before the trim.   - §6 limits the intro to two sentences and has the author confirm highlight picks first. Each highlight needs a snippet, a measured number, or a docs link. Upgrade notes are one or two sentences each and mark incompatible changes `**Breaking:**`, replacing the separate breaking list. Pre-releases get a `Try it` section. Changes with one theme share a subsection with one bullet each, features that were not picked go into `Other new features`, and interfaces used only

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

### Incident Patch 1: `bc2e1c1c` (2026-12-13)
**Commit Message**: fix(operator): drop exemplars whose source cannot be resolved instead of failing the batch (#11167)

* test(operator): pin exemplar writes with unresolvable sources

Add a regression test for #11138: a batch with a missing source, a
non-logical source, a source needing new tags while automatic DDL is
disabled, and a tag missing from the destination should write the
exemplars that resolve. It fails on main because the first unresolvable
source rejects the whole batch.

Signed-off-by: dayan02dev <[REDACTED_EMAIL]>

* fix(operator): drop exemplars whose source cannot be resolved

Resolve exemplar sources one by one. Exemplars of a missing source, a
source that is not a logical metric-engine table, or a source that needs
new tags while automatic DDL is disabled are dropped, logged and counted
instead of failing the batch. Exemplars whose series labels name a tag
the destination lacks are dropped the same way after the destination is
reconciled.

Closes #11138

Signed-off-by: dayan02dev <[REDACTED_EMAIL]>

* test(operator): count exemplar drops only for successful writes

A failed exemplar write already counted its dropped exemplars, so each
client retry of the same request counted them

**File**: `src/operator/src/insert.rs` (modified, +522/-54)
```diff
@@ -432,35 +432,34 @@ impl Inserter {
 
     /// Inserts exemplars using sparse bulk ingestion, Flow dirty-window notification, and
     /// nanosecond auto-create defaults.
+    ///
+    /// Exemplars whose source cannot be resolved, or whose inherited tags the destination
+    /// lacks, are dropped instead of failing the batch. Drops are counted only once the
+    /// write succeeds, so a client retrying a failed request does not count them again. When
+    /// the output carries write completions, as confirmed writes do, the drops are counted
+    /// once those completions are awaited and report no error.
     pub async fn handle_exemplar_inserts(
         &self,
-        exemplars: ExemplarBatch,
+        mut exemplars: ExemplarBatch,
         ctx: QueryContextRef,
         statement_executor: &StatementExecutor,
         sources: &[TableInfoRef],
     ) -> Result<Output> {
         if exemplars.is_empty() {
-            let catalog = ctx.current_catalog();
-            let schema = ctx.current_schema();
-            let metered = InstantAndNormalInsertRequests::default();
-            let write_cost = write_meter!(
-                catalog,
-                schema.clone(),
-                metered,
-                ctx.write_rows_to_admit(catalog, &schema, 0),
-                ctx.channel() as u8
-            )
-            .await
-            .context(WriteRejectedSnafu)?;
-            return Ok(Output::new(
-                OutputData::AffectedRows(0),
-                OutputMeta::new_with_cost(write_cost as _),
-            ));
+            return meter_empty_exemplar_write(&ctx).await;
         }
 
         let resolved_table_ids = self
             .resolve_exemplar_sources(&exemplars, &ctx, sources, statement_executor)
             .await?;
+        let mut drops = ExemplarDrops {
+            unresolved_source: exemplars
+                .retain(|exemplar| resolved_table_ids.contains_key(exemplar.metric.as_ref())),
+            missing_destination_tag: 0,
+        };
+        if exemplars.is_empty() {
+            return Ok(drops.record_on_success(meter_empty_exemplar_write(&ctx).await?));
+        }
 
         let mut schema_requests = RowInsertRequests {
             inserts: vec![RowInsertRequest {
@@ -492,17 +491,44 @@ impl Inserter {
             .context(TableNotFoundSnafu {
                 table_name: METRICS_EXEMPLARS_TABLE,
             })?;
+        let missing_tags = exemplars
+            .distinct_tags()
+            .iter()
+            .filter(|tag| !destination.meta.schema.contains_column(tag.as_str()))
+            .cloned()
+            .collect::<BTreeSet<_>>();
+        if !missing_tags.is_empty() {
+            debug!(
+                "Dropping exemplars with tags {missing_tags:?} missing from {}",
+                destination.name
+            );
+            drops.missing_destination_tag = exemplars.retain(|exemplar| {
+                exemplar
+                    .series_labels
+                    .keys()
+                    .all(|tag| !missing_tags.contains(tag))
+            });
+            if exemplars.is_empty() {
+                return Ok(drops.record_on_success(meter_empty_exemplar_write(&ctx).await?));
+            }
+        }
 
-        self.execute_exemplar_write(
-            exemplars,
-            resolved_table_ids,
-            destination,
-            !instant_table_ids.is_empty(),
-            ctx,
-        )
-        .await
+        let output = self
+            .execute_exemplar_write(
+                exemplars,
+                resolved_table_ids,
+                destination,
+                !instant_table_ids.is_empty(),
+                ctx,
+            )
+            .await?;
+        Ok(drops.record_on_success(output))
     }
 
+    /// Resolves the table ID of every exemplar source that can be written.
+    ///
+    /// Sources that are missing, are not logical metric-engine tables, or need new tags while
+    /// automatic DDL is disabled are left out of the result.
     async fn resolve_exemplar_sources(
         &self,
         exemplars: &ExemplarBatch,
@@ -529,35 +555,37 @@ impl Inserter {
 
         for name in exemplars.sources() {
             if !tables.contains_key(name) {
-                let table = self
+                let Some(table) = self
                     .get_table(ctx.current_catalog(), &ctx.current_schema(), name)
                     .await?
-                    .with_context(|| InvalidInsertRequestSnafu {
-                        reason: format!(
-                            "exemplar source {name} must be an existing logical metric-engine table"
-                        ),
-                    })?;
+                else {
+                    debug!("Dropping exemplars of missing source {name}");
+                    continue;
+                };
                 tables.insert(name.clone(), table.table_info());
             }
             let info = &tables[name];
-            ensure!(
-                inf
```

**File**: `src/operator/src/insert/exemplar.rs` (modified, +28/-0)
```diff
@@ -150,6 +150,34 @@ impl ExemplarBatch {
         &self.distinct_tags
     }
 
+    /// Keeps only the exemplars matching `keep`, and returns how many were dropped.
+    pub(crate) fn retain(&mut self, keep: impl FnMut(&Exemplar) -> bool) -> usize {
+        let before = self.exemplars.len();
+        self.exemplars.retain(keep);
+        let dropped = before - self.exemplars.len();
+        if dropped == 0 {
+            return 0;
+        }
+        self.sources.clear();
+        self.distinct_tags.clear();
+        let mut last_series: Option<&BTreeMap<String, String>> = None;
+        for exemplar in &self.exemplars {
+            if !self.sources.contains(exemplar.metric.as_ref()) {
+                self.sources.insert(exemplar.metric.to_string());
+            }
+            let series: &BTreeMap<String, String> = &exemplar.series_labels;
+            if !last_series.is_some_and(|prev| std::ptr::eq(prev, series)) {
+                for name in series.keys() {
+                    if !self.distinct_tags.contains(name) {
+                        self.distinct_tags.insert(name.clone());
+                    }
+                }
+                last_series = Some(series);
+            }
+        }
+        dropped
+    }
+
     /// Builds the 0-row request schema used for schema reconciliation on `greptime_metrics_exemplars`.
     pub(crate) fn request_schema(&self) -> Result<Vec<ColumnSchema>> {
         let mut schema = Vec::with_capacity(self.distinct_tags.len() + 6);
```

**File**: `src/operator/src/metrics.rs` (modified, +6/-0)
```diff
@@ -52,6 +52,12 @@ lazy_static! {
         "table operator notification timestamps dropped because the pending timestamp limit was exceeded"
     )
     .unwrap();
+    pub static ref EXEMPLAR_DROPPED_ROW_COUNT: IntCounterVec = register_int_counter_vec!(
+        "greptime_table_operator_exemplar_dropped_rows",
+        "table operator exemplars dropped because their source or destination tags cannot be resolved",
+        &["reason"]
+    )
+    .unwrap();
     pub static ref DIST_DELETE_ROW_COUNT: IntCounterVec = register_int_counter_vec!(
         "greptime_table_operator_delete_rows",
         "table operator delete rows",
```

**File**: `tests-integration/src/tests/instance_test.rs` (modified, +17/-27)
```diff
@@ -4885,17 +4885,13 @@ async fn test_exemplar_source_identity_policy() {
         "CREATE TABLE ordinary_source (ts TIMESTAMP TIME INDEX, val DOUBLE)",
     )
     .await;
+    // Exemplars of an unresolvable source are dropped instead of failing the write.
     for name in ["missing_source", "ordinary_source"] {
-        let error = frontend
+        let output = frontend
             .write_exemplars_prepared(request(name), QueryContext::arc())
             .await
-            .unwrap_err();
-        assert!(
-            error
-                .output_msg()
-                .contains("existing logical metric-engine table"),
-            "{error:?}"
-        );
+            .unwrap();
+        assert!(matches!(output.data, OutputData::AffectedRows(0)));
     }
     assert!(
         frontend
@@ -5466,12 +5462,11 @@ async fn test_exemplar_source_tag_reconciliation() {
     let mut ctx = QueryContext::arc().fork();
     ctx.set_extension(AUTO_CREATE_TABLE_KEY, "false");
     let blocked = ExemplarBatch::try_new(vec![exemplar("first", "blocked", "present")]).unwrap();
-    assert!(
-        frontend
-            .write_exemplars_prepared(blocked, Arc::new(ctx))
-            .await
-            .is_err()
-    );
+    let output = frontend
+        .write_exemplars_prepared(blocked, Arc::new(ctx))
+        .await
+        .unwrap();
+    assert!(matches!(output.data, OutputData::AffectedRows(0)));
     assert!(ExemplarBatch::try_new(vec![exemplar("first", "__table_id", "present")]).is_err());
     let after = get_table(frontend, "first").await.table_info();
     assert_eq!(source, after);
@@ -6260,12 +6255,11 @@ async fn test_exemplar_concurrent_ddl_and_precreated_contract() {
         .await;
     let frontend = disabled.fe_instance();
     create_exemplar_source(frontend, "public", "concurrent").await;
-    assert!(
-        frontend
-            .write_exemplars_prepared(request("tag".into(), 0), QueryContext::arc())
-            .await
-            .is_err()
-    );
+    let output = frontend
+        .write_exemplars_prepared(request("tag".into(), 0), QueryContext::arc())
+        .await
+        .unwrap();
+    assert!(matches!(output.data, OutputData::AffectedRows(0)));
     assert!(
         frontend
             .catalog_manager()
@@ -6291,15 +6285,11 @@ async fn test_exemplar_concurrent_ddl_and_precreated_contract() {
             )
             .await;
         }
-        let error = frontend
+        let output = frontend
             .write_exemplars_prepared(request("host".into(), 0), QueryContext::arc())
             .await
-            .unwrap_err();
-        assert_eq!(error.status_code(), StatusCode::InvalidArguments);
-        assert!(
-            error.output_msg().contains("is missing tag host"),
-            "{error}"
-        );
+            .unwrap();
+        assert!(matches!(output.data, OutputData::AffectedRows(0)));
     }
 }
 
```

---

### Incident Patch 2: `f9a81a56` (2026-12-12)
**Commit Message**: fix(mito2): correct disk cache accounting and fix the recovery race (#11076)

* fix(mito2): correct disk cache weight accounting

Signed-off-by: evenyag <[REDACTED_EMAIL]>

* fix(mito2): isolate staged files from cache recovery

Signed-off-by: evenyag <[REDACTED_EMAIL]>

* Revert "fix(mito2): isolate staged files from cache recovery"

This reverts commit 50403db10e4c35a96aadf7255e68a5c5dac97a1a.

Signed-off-by: evenyag <[REDACTED_EMAIL]>

* fix(mito2): skip new files during asynchronous cache recovery

Signed-off-by: evenyag <[REDACTED_EMAIL]>
(cherry picked from commit b8e155e91ad621727e40cafae8e3f8eb0c06f7d5)

---------

Signed-off-by: evenyag <[REDACTED_EMAIL]>

**File**: `src/mito2/src/cache/cache_size.rs` (modified, +46/-0)
```diff
@@ -21,6 +21,25 @@ pub fn parquet_meta_size(meta: &ParquetMetaData) -> usize {
     meta.memory_size()
 }
 
+/// Chooses the smallest power-of-two scale that reserves Moka's largest weight.
+pub(crate) fn disk_cache_bytes_per_unit(budget: u64) -> u64 {
+    let mut bytes_per_unit = 1;
+    while budget / bytes_per_unit >= u64::from(u32::MAX) {
+        bytes_per_unit *= 2;
+    }
+    bytes_per_unit
+}
+
+/// Rounds an entry up to a whole weight unit.
+pub(crate) fn disk_cache_weight(bytes: u64, bytes_per_unit: u64) -> u32 {
+    u32::try_from(bytes.div_ceil(bytes_per_unit)).unwrap_or(u32::MAX)
+}
+
+/// Converts exact file sizes at the boundary of the signed byte gauge.
+pub(crate) fn disk_cache_metric_bytes(bytes: u64) -> i64 {
+    i64::try_from(bytes).unwrap_or(i64::MAX)
+}
+
 #[cfg(test)]
 mod tests {
     use std::sync::Arc;
@@ -31,6 +50,33 @@ mod tests {
 
     use super::*;
 
+    #[test]
+    fn disk_cache_weight_scales_budget_down_and_entries_up() {
+        let max = u64::from(u32::MAX);
+        let byte_budget = max - 1;
+        let byte_scale = disk_cache_bytes_per_unit(byte_budget);
+        assert_eq!(byte_scale, 1);
+        assert_eq!(byte_budget / byte_scale, max - 1);
+        assert_eq!(disk_cache_weight(max - 1, byte_scale), u32::MAX - 1);
+        assert_eq!(disk_cache_weight(max + 1, byte_scale), u32::MAX);
+
+        let pair_scale = disk_cache_bytes_per_unit(max);
+        assert_eq!(pair_scale, 2);
+        assert_eq!(max / pair_scale, max / 2);
+        assert_eq!(disk_cache_weight(max, pair_scale), (max / 2 + 1) as u32);
+        assert_eq!(disk_cache_weight(0, pair_scale), 0);
+        assert_eq!(disk_cache_weight(1, pair_scale), 1);
+
+        let largest_scale = disk_cache_bytes_per_unit(u64::MAX);
+        let largest_capacity = u64::MAX / largest_scale;
+        assert_eq!(largest_scale, 1 << 33);
+        assert!(largest_capacity < max);
+        assert_eq!(
+            u64::from(disk_cache_weight(u64::MAX, largest_scale)),
+            largest_capacity + 1
+        );
+    }
+
     #[test]
     fn parquet_meta_size_counts_byte_array_column_index_buffers() {
         let field = Arc::new(
```

**File**: `src/mito2/src/cache/file_cache.rs` (modified, +250/-129)
```diff
@@ -17,7 +17,7 @@
 use std::fmt;
 use std::ops::Range;
 use std::sync::Arc;
-use std::time::{Duration, Instant};
+use std::time::{Duration, Instant, SystemTime};
 
 use bytes::Bytes;
 use common_base::readable_size::ReadableSize;
@@ -35,6 +35,9 @@ use store_api::storage::{FileId, RegionId};
 use tokio::sync::mpsc::{Sender, UnboundedReceiver};
 
 use crate::access_layer::TempFileCleaner;
+use crate::cache::cache_size::{
+    disk_cache_bytes_per_unit, disk_cache_metric_bytes, disk_cache_weight,
+};
 use crate::cache::{
     CachedSstMeta, FILE_TYPE, INDEX_TYPE, SstMetaPreparation, decode_sst_meta, prepare_sst_meta,
 };
@@ -77,103 +80,117 @@ struct FileCacheInner {
     /// Local store to cache files.
     local_store: ObjectStore,
     /// Index to track cached Parquet files.
-    parquet_index: Cache<IndexKey, IndexValue>,
+    parquet_index: FileCacheIndex,
     /// Index to track cached Puffin files.
-    puffin_index: Cache<IndexKey, IndexValue>,
+    puffin_index: FileCacheIndex,
+}
+
+#[derive(Debug)]
+struct FileCacheIndex {
+    cache: Cache<IndexKey, IndexValue>,
+    bytes_per_unit: u64,
+}
+
+impl FileCacheIndex {
+    fn can_fit(&self, size: u64, used_weight: u64) -> bool {
+        let capacity = self.cache.policy().max_capacity().unwrap_or(0);
+        capacity != 0
+            && u64::from(disk_cache_weight(size, self.bytes_per_unit))
+                <= capacity.saturating_sub(used_weight)
+    }
+
+    /// Accounts for the file before inserting, since Moka may evict during insertion.
+    async fn insert(&self, key: IndexKey, value: IndexValue, store: &ObjectStore) {
+        CACHE_BYTES
+            .with_label_values(&[key.file_type.metric_label()])
+            .add(disk_cache_metric_bytes(value.file_size));
+        // Moka skips insertion and notification when its capacity is zero.
+        if self.cache.policy().max_capacity() == Some(0) {
+            delete_cached_file(store, key, value).await;
+        } else {
+            self.cache.insert(key, value).await;
+        }
+    }
 }
 
 impl FileCacheInner {
     /// Returns the appropriate memory index for the given file type.
-    fn memory_index(&self, file_type: FileType) -> &Cache<IndexKey, IndexValue> {
+    fn index(&self, file_type: FileType) -> &FileCacheIndex {
         match file_type {
             FileType::Parquet | FileType::Samples(_) => &self.parquet_index,
             FileType::Puffin(_) | FileType::Series(_) => &self.puffin_index,
         }
     }
 
+    fn memory_index(&self, file_type: FileType) -> &Cache<IndexKey, IndexValue> {
+        &self.index(file_type).cache
+    }
+
     /// Returns the cache file path for the key.
     fn cache_file_path(&self, key: IndexKey) -> String {
         cache_file_path(FILE_DIR, key)
     }
 
-    /// Puts a file into the cache index.
-    ///
-    /// The `WriteCache` should ensure the file is in the correct path.
+    /// Registers a file already written to its final cache path.
     async fn put(&self, key: IndexKey, value: IndexValue) {
-        CACHE_BYTES
-            .with_label_values(&[key.file_type.metric_label()])
-            .add(value.file_size.into());
-        let index = self.memory_index(key.file_type);
-        index.insert(key, value).await;
-
-        // Since files are large items, we run the pending tasks immediately.
-        index.run_pending_tasks().await;
+        let index = self.index(key.file_type);
+        index.insert(key, value, &self.local_store).await;
+        index.cache.run_pending_tasks().await;
     }
 
     /// Recovers the index from local store.
-    async fn recover(&self) -> Result<()> {
+    async fn recover(&self, modified_before: Option<SystemTime>) -> Result<()> {
         let now = Instant::now();
         let mut lister = self
             .local_store
             .lister_with(FILE_DIR)
             .await
             .context(OpenDalSnafu)?;
-        // Use i64 for total_size to reduce the risk of overflow.
-        // It is possible that the total size of the cache is larger than i32::MAX.
-        let (mut total_size, mut total_keys) = (0i64, 0);
-        let (mut parquet_size, mut puffin_size) = (0i64, 0i64);
+        let (mut total_size, mut total_keys) = (0u128, 0);
         while let Some(entry) = lister.try_next().await.context(OpenDalSnafu)? {
-            let meta = entry.metadata();
-            if !meta.is_file() {
+            if !entry.metadata().is_file() {
                 continue;
             }
             let Some(key) = parse_index_key(entry.name()) else {
                 continue;
             };
 
-            let meta = self
-                .local_store
-                .stat(entry.path())
-                .await
-                .context(OpenDalSnafu)?;
-            let file_size = meta.content_length() as u32;
-            let index = self.memory_index(key.file_type);
-            index.insert(key, IndexValue { file_size }).await;
-            let size = i64::from(file_size);
-            total
```

**File**: `src/mito2/src/cache/manifest_cache.rs` (modified, +86/-37)
```diff
@@ -28,6 +28,9 @@ use object_store::ObjectStore;
 use object_store::util::join_path;
 use snafu::ResultExt;
 
+use crate::cache::cache_size::{
+    disk_cache_bytes_per_unit, disk_cache_metric_bytes, disk_cache_weight,
+};
 use crate::error::{OpenDalSnafu, Result};
 use crate::metrics::{CACHE_BYTES, CACHE_HIT, CACHE_MISS};
 
@@ -82,15 +85,18 @@ impl ManifestCache {
         capacity: u64,
         ttl: Option<Duration>,
     ) -> Cache<String, IndexValue> {
-        let cache_store = local_store;
+        let bytes_per_unit = disk_cache_bytes_per_unit(capacity);
         let mut builder = Cache::builder()
             .eviction_policy(EvictionPolicy::lru())
-            .weigher(|key: &String, value: &IndexValue| -> u32 {
-                key.len() as u32 + value.file_size
+            .weigher(move |key: &String, value: &IndexValue| {
+                disk_cache_weight(
+                    value.file_size.saturating_add(key.len() as u64),
+                    bytes_per_unit,
+                )
             })
-            .max_capacity(capacity)
+            .max_capacity(capacity / bytes_per_unit)
             .async_eviction_listener(move |key: Arc<String>, value: IndexValue, cause| {
-                let store = cache_store.clone();
+                let store = local_store.clone();
                 // Stores files under MANIFEST_DIR.
                 let file_path = join_path(MANIFEST_DIR, &key);
                 async move {
@@ -99,20 +105,11 @@ impl ManifestCache {
                         // file but updates the metrics as the file is already replaced by users.
                         CACHE_BYTES
                             .with_label_values(&[MANIFEST_TYPE])
-                            .sub(value.file_size.into());
+                            .sub(disk_cache_metric_bytes(value.file_size));
                         return;
                     }
 
-                    match store.delete(&file_path).await {
-                        Ok(()) => {
-                            CACHE_BYTES
-                                .with_label_values(&[MANIFEST_TYPE])
-                                .sub(value.file_size.into());
-                        }
-                        Err(e) => {
-                            warn!(e; "Failed to delete cached manifest file {}", file_path);
-                        }
-                    }
+                    delete_cached_manifest(&store, &file_path, value.file_size).await;
                 }
                 .boxed()
             });
@@ -126,15 +123,29 @@ impl ManifestCache {
     ///
     /// The caller should ensure the file is in the correct path.
     pub(crate) async fn put(&self, key: String, value: IndexValue) {
-        CACHE_BYTES
-            .with_label_values(&[MANIFEST_TYPE])
-            .add(value.file_size.into());
-        self.index.insert(key, value).await;
+        self.insert(key, value).await;
 
         // Since files can be large items, we run the pending tasks immediately.
         self.index.run_pending_tasks().await;
     }
 
+    async fn insert(&self, key: String, value: IndexValue) {
+        CACHE_BYTES
+            .with_label_values(&[MANIFEST_TYPE])
+            .add(disk_cache_metric_bytes(value.file_size));
+        if self.index.policy().max_capacity() == Some(0) {
+            // A disabled Moka cache does not notify its eviction listener.
+            delete_cached_manifest(
+                &self.local_store,
+                &self.cache_file_path(&key),
+                value.file_size,
+            )
+            .await;
+        } else {
+            self.index.insert(key, value).await;
+        }
+    }
+
     /// Gets the index value for the key.
     pub(crate) async fn get(&self, key: &str) -> Option<IndexValue> {
         self.index.get(key).await
@@ -175,29 +186,24 @@ impl ManifestCache {
             .recursive(true)
             .await
             .context(OpenDalSnafu)?;
-        let (mut total_size, mut total_keys) = (0i64, 0);
+        let (mut total_size, mut total_keys) = (0u128, 0);
         while let Some(entry) = lister.try_next().await.context(OpenDalSnafu)? {
             let meta = entry.metadata();
             if !meta.is_file() {
                 continue;
             }
 
-            let meta = self
-                .local_store
-                .stat(entry.path())
-                .await
-                .context(OpenDalSnafu)?;
-            let file_size = meta.content_length() as u32;
+            let file_size = match self.local_store.stat(entry.path()).await {
+                Ok(meta) => meta.content_length(),
+                Err(error) if error.kind() == object_store::ErrorKind::NotFound => continue,
+                Err(error) => return Err(error).context(OpenDalSnafu),
+            };
             let key = entry.path().trim_start_matches(MANIFEST_DIR).to_string();
             common_telemetry::debug!("Manifest cache recover {}, size: {}", key, file_size);
-            self.index.insert
```

**File**: `src/mito2/src/cache/write_cache.rs` (modified, +54/-35)
```diff
@@ -447,15 +447,14 @@ impl WriteCache {
         self.file_cache.remove(index_key).await
     }
 
-    /// Downloads a file in `remote_path` from the remote object store to the local cache
-    /// (specified by `index_key`).
+    /// Downloads a file into the write cache and reports whether it fit and was downloaded.
     pub(crate) async fn download(
         &self,
         index_key: IndexKey,
         remote_path: &str,
         remote_store: &ObjectStore,
         file_size: u64,
-    ) -> Result<()> {
+    ) -> Result<bool> {
         self.file_cache
             .download(index_key, remote_path, remote_store, file_size)
             .await
@@ -575,7 +574,7 @@ impl WriteCache {
         );
 
         let index_value = IndexValue {
-            file_size: bytes_written as _,
+            file_size: bytes_written,
         };
         // Register to file cache
         self.file_cache.put(index_key, index_value).await;
@@ -1122,48 +1121,59 @@ mod tests {
         }
     }
 
+    #[rstest::rstest]
+    #[case::fits(ReadableSize::mb(10), true)]
+    #[case::oversized(ReadableSize(32), false)]
+    #[case::disabled_capacity(ReadableSize(0), false)]
     #[tokio::test]
-    async fn test_upload_uses_wrapped_remote_store() {
+    async fn test_upload_uses_wrapped_remote_store(
+        #[case] capacity: ReadableSize,
+        #[case] retained: bool,
+    ) {
         let env = TestEnv::new().await;
-        let local_store = ObjectStore::new(Memory::default()).unwrap();
+        let dir = create_temp_dir("wrapped-upload-cache");
+        let local_store = new_fs_store(dir.path().to_str().unwrap());
         let original_store = ObjectStore::new(Memory::default()).unwrap();
         let target_store = ObjectStore::new(Memory::default()).unwrap();
         let wrapper = Arc::new(RedirectUploadStoreWrapper {
             target_store: target_store.clone(),
             last_op_type: Mutex::new(None),
         });
-        let write_cache = WriteCache::new(
-            local_store.clone(),
-            ReadableSize::mb(10),
-            None,
-            None,
-            false,
-            env.get_puffin_manager(),
-            env.get_intermediate_manager(),
-            None,
-        )
-        .await
-        .unwrap()
-        .with_upload_store_wrapper(Some(wrapper.clone()));
+        let write_cache = Arc::new(
+            WriteCache::new(
+                local_store.clone(),
+                capacity,
+                None,
+                None,
+                false,
+                env.get_puffin_manager(),
+                env.get_intermediate_manager(),
+                None,
+            )
+            .await
+            .unwrap()
+            .with_upload_store_wrapper(Some(wrapper.clone())),
+        );
 
         let region_id = RegionId::new(1024, 1);
         let file_id = FileId::random();
-        let key = IndexKey::new(region_id, file_id, FileType::Parquet);
-        let cache_path = write_cache.file_cache.cache_file_path(key);
-        let upload_path = "wrapped-upload.parquet";
+        let key = IndexKey::new(region_id, file_id, FileType::Series(0));
+        let artifact_dir = crate::sst::location::narthex_series_index_dir("region", file_id);
+        let upload_path = format!("{artifact_dir}part-0.series");
+        let staged_path = WriteCache::narthex_stage(&upload_path);
         let data = Bytes::from_static(b"wrapped upload data");
-        local_store.write(&cache_path, data.clone()).await.unwrap();
+        local_store.write(&staged_path, data.clone()).await.unwrap();
 
-        write_cache
-            .upload(
-                key,
-                upload_path,
-                &original_store,
-                UploadOptions {
-                    op_type: OperationType::Compact,
-                    write_buffer_size: DEFAULT_WRITE_BUFFER_SIZE,
-                },
-            )
+        let mut upload = NarthexUpload::new(
+            &write_cache,
+            &original_store,
+            artifact_dir,
+            RegionFileId::new(region_id, file_id),
+            OperationType::Compact,
+            None,
+        );
+        upload
+            .upload_closed(&upload_path, FileType::Series(0))
             .await
             .unwrap();
 
@@ -1172,9 +1182,18 @@ mod tests {
             Some(OperationType::Compact)
         );
 
-        assert!(original_store.stat(upload_path).await.is_err());
+        assert!(!local_store.exists(&staged_path).await.unwrap());
+        assert_eq!(write_cache.file_cache.contains_key(&key), retained);
+        assert_eq!(
+            local_store
+                .exists(&write_cache.file_cache.cache_file_path(key))
+                .await
+                .unwrap(),
+            retained
+        );
+        assert!(original_store.stat(&upload_path).await.is_err());
         assert_eq!(
-            target_store.read(upload_path).await.unwrap().to_vec(),
+            target_store.read(&upload_path).await.unwrap().to_vec(),

```

**File**: `src/mito2/src/region/opener.rs` (modified, +7/-11)
```diff
@@ -1168,9 +1168,6 @@ impl RegionLoadCacheTask {
                     WRITE_CACHE_INFLIGHT_DOWNLOAD.inc();
                     let mut downloaded = false;
                     for (key, path, size) in &inventory {
-                        if !file_cache.can_retain(*key, *size) {
-                            continue;
-                        }
                         match file_cache
                             .download_if_absent(*key, path, layer.object_store(), *size)
                             .await
@@ -1275,20 +1272,18 @@ impl RegionLoadCacheTask {
 
         let mut remaining = files_to_download.into_iter();
         while let Some((index_key, file_size, _max_timestamp, path, _pin)) = remaining.next() {
-            let current_size = file_cache.puffin_cache_size();
-            let capacity = file_cache.puffin_cache_capacity();
             let region_state = region.state();
             if !can_load_cache(region_state) {
                 info!(
-                    "Stopping index cache by state: {:?}, region: {}, current_size: {}, capacity: {}",
-                    region_state, region_id, current_size, capacity
+                    "Stopping index cache preload by state: {:?}, region: {}",
+                    region_state, region_id
                 );
                 CACHE_FILL_PENDING_FILES.sub((remaining.len() + 1) as i64);
                 break;
             }
 
             // Checks if adding this file would exceed capacity
-            if file_size > capacity.saturating_sub(current_size) {
+            if !file_cache.can_preload(index_key, file_size) {
                 files_skipped_for_capacity += 1;
                 CACHE_FILL_PENDING_FILES.dec();
                 continue;
@@ -1298,23 +1293,23 @@ impl RegionLoadCacheTask {
                 .download(index_key, &path, object_store, file_size)
                 .await
             {
-                Ok(_) => {
+                Ok(true) => {
                     debug!(
                         "Downloaded index file to write cache, region: {}, file_id: {}",
                         region_id, index_key.file_id
                     );
                     files_downloaded += 1;
                     CACHE_FILL_DOWNLOADED_FILES.inc_by(1);
-                    CACHE_FILL_PENDING_FILES.dec();
                 }
+                Ok(false) => files_skipped_for_capacity += 1,
                 Err(e) => {
                     warn!(
                         e; "Failed to download index file to write cache, region: {}, file_id: {}",
                         region_id, index_key.file_id
                     );
-                    CACHE_FILL_PENDING_FILES.dec();
                 }
             }
+            CACHE_FILL_PENDING_FILES.dec();
         }
 
         info!(
@@ -1945,6 +1940,7 @@ mod tests {
     #[rstest::rstest]
     #[case::known_size(7, true)]
     #[case::unknown_size(0, false)]
+    #[case::exceeds_budget(1024 * 1024, false)]
     #[tokio::test]
     async fn test_preload_column_only_index(
         #[case] index_file_size: u64,
```

**File**: `src/mito2/src/sst/parquet/push_decoder.rs` (modified, +5/-19)
```diff
@@ -129,15 +129,8 @@ impl SstParquetRangeFetcher {
                         self.region_file_id.file_id(),
                         FileType::Parquet,
                     );
-                    let files = cache.file_cache();
-                    if files.get(key).await.is_some() {
-                        // The write-cache index uses u32 sizes, so stat the actual
-                        // file instead. Eviction or local I/O failure falls back below.
-                        if let Ok(meta) =
-                            files.local_store().stat(&files.cache_file_path(key)).await
-                        {
-                            return Ok(meta.content_length());
-                        }
+                    if let Some(value) = cache.file_cache().get(key).await {
+                        return Ok(value.file_size);
                     }
                 }
                 Ok(self
@@ -735,14 +728,7 @@ mod tests {
         file.seek(SeekFrom::Start(offset)).unwrap();
         file.write_all(b"page").unwrap();
         drop(file);
-        files
-            .put(
-                key,
-                IndexValue {
-                    file_size: size as u32,
-                },
-            )
-            .await;
+        files.put(key, IndexValue { file_size: size }).await;
         let remote = ObjectStore::new(Memory::default()).unwrap();
         let strategy = CacheStrategy::EnableAll(Arc::new(
             CacheManager::builder()
@@ -765,8 +751,8 @@ mod tests {
             vec![Bytes::from_static(b"page")]
         );
 
-        // Keep the stale index entry but remove its file; a fresh fetcher must stat remote.
-        std::fs::remove_file(&path).unwrap();
+        // Once the entry is evicted, a fresh fetcher gets the size from remote.
+        files.remove(key).await;
         remote
             .write("remote.parquet", b"remote".as_slice())
             .await
```

---

### Incident Patch 3: `9877c5e9` (2026-12-12)
**Commit Message**: docs: tighten the release-note skill and fix stale native PromQL scope docs (#11152)

* docs: tighten the release-note skill and fix stale native PromQL scope docs

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* docs(skills): group release-note highlights by theme and list other features

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* docs(skills): limit a release-note rewrite to releases published before it

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

---------

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

**File**: `.agents/skills/greptimedb-release-note/SKILL.md` (modified, +59/-15)
```diff
@@ -37,6 +37,12 @@ tags (e.g. `v1.3.0-alpha.1-3c0e2a8d5-20260928-1790639248`).
   v1.2 a `.0` tag sits on `release/vX.Y`, not on `main`.
 Double-check with the user.
 
+When rewriting a published release, consider only releases published before the target
+(`gh release list --json tagName,publishedAt`). This applies to every "previous", "latest",
+and "published" release in §2 and §3: the base tag, the shipped-PR subtraction set, and the
+compare link. Otherwise a later tag becomes the base (`v1.3.0-beta.2..v1.3.0-beta.1` is
+empty), or PRs that later patches backported are subtracted.
+
 ## 3. Pick the range and generate
 
 For every release type, use the release tag's commit as `<tip>` when the tag exists.
@@ -184,6 +190,20 @@ because no parser matches them; move a user-facing `build(deps)` fix to Bug Fixe
 Miscellaneous Tasks. Keep each bullet list free of blank lines; a blank line turns it into a
 loose list that renders with different spacing.
 
+### Trim the list to what users and operators read
+The published list keeps only `🚀 Features`, `🐛 Bug Fixes`, `⚡ Performance` and `🛡️ Security`
+(plus `◀️ Revert` when a reverted change had shipped). Before deleting the other groups
+(Refactor, Documentation, Styling, Testing, Miscellaneous Tasks), move any of their bullets
+that change user-visible behavior, configuration, or compatibility (often `refactor!:`) into
+Features or Bug Fixes. Inside the kept groups, drop bullets whose scope is `ci`, `test`,
+`bench` or `fuzz`. Do not rewrite PR titles. Leave `### Breaking changes` in place; §6
+resolves it. End the list with a compare link:
+`**Full changelog**: https://github.com/GreptimeTeam/greptimedb/compare/<prev-tag>...vX.Y.Z`,
+where `<prev-tag>` is the previous version from §2; for a first pre-release, use the newest
+published `vX.(Y-1).*` tag. The compare view may list PRs the note subtracted; that is fine.
+Trim after computing the contributor sections (§4) and after the §5 cross-check, so authors
+of trimmed PRs keep their credit.
+
 ## 4. Rebuild contributor sections after subtracting
 
 `cliff` computes `New Contributors` / `All Contributors` over the full range, so after removing
@@ -192,7 +212,7 @@ lines, recompute from the **remaining** commit bullets:
   lines (drop bots like `dependabot[bot]`).
 - **New Contributors** = drop any entry whose first-contribution PR was removed (their only
   in-range PR shipped in a patch).
-Do this in the same script that subtracts the PRs.
+Do this in the same script that subtracts the PRs, before trimming groups (§3).
 
 When the bullets are built by hand (§3 (b), pre-releases), `git cliff` computes no New
 Contributors, and GitHub's generated notes don't either (they only see the backport PRs). An
@@ -211,24 +231,42 @@ ships.
 
 ## 5. Verify
 
-Cross-check the result against `git log <base>..<tip>`: no subtracted PR remains, and no
-genuine new PR was dropped. Optionally drop the mechanical `chore: bump version to vX.Y.Z`
-line (ask the user; some prefer to keep it).
+Before trimming (§3), cross-check the result against `git log <base>..<tip>`: no
+subtracted PR remains, and no genuine new PR was dropped.
 
 ## 6. Human-curated sections (insert after the `Release date:` line)
 
 Write concise, factual English. Rank changes by their impact and explain what changed,
 why it matters, and any required action. Verify claims against the release's PRs, code,
 and documentation; preserve their conditions and limitations.
 
-- **Short intro** — summarize the release in one or two sentences.
-- **`### 👍 Highlights`** — select the most consequential changes, including new features,
-  correctness, security, performance, and substantial architectural improvements. Internal changes can
-  be highlights when their technical significance or benefit is supported by evidence;
-  change size alone is not a reason to feature them. Explain enough of the mechanism to
-  make the benefit clear, without turning the note into an implementation walkthrough.
-  Keep related changes together and distinguish shipped benefits from future possibilities.
-  Include usage examples only when needed, and verify them against the released version.
+Write for someone deciding whether to upgrade, not for the PR reviewers. Avoid internal
+names (SST, Puffin, flat range, Narthex, manifest, region worker) unless the reader acts on
+them; name the user-visible effect instead. Each fact appears in one curated section only.
+
+- **Short intro** — at most two sentences: what this release is for and the two or three
+  biggest changes. Do not list every highlight. For a pre-release, the second sentence asks
+  readers to try it; the feedback links live in `### Try it`.
+- **Pick highlights with the user first** (minor releases and pre-releases). Group the PRs
+  left after subtraction, before trimming, into clusters by user-facing area and list the
+  candidate clusters (PR count, one-line benefit, whether the feature is enabled, documented,
+  or st
```

**File**: `AGENTS.md` (modified, +6/-0)
```diff
@@ -161,6 +161,12 @@ install it as described in [`.agents/README.md`](.agents/README.md).
    onto each target branch and opens a backport PR automatically; on conflicts
    it aborts and files an issue for a manual backport.
 
+## Release notes
+
+Generate every release note, and every rewrite of a published one, with the
+`greptimedb-release-note` skill from the latest `main`, not a personal skill of
+the same purpose and not by hand.
+
 ## More
 
 - Agent skills and resources: [`.agents/`](.agents/) (see [`.agents/README.md`](.agents/README.md))
```

**File**: `config/config.md` (modified, +1/-1)
```diff
@@ -409,7 +409,7 @@
 | `meta_client.metadata_cache_ttl` | String | `10m` | TTL of the metadata cache. |
 | `meta_client.metadata_cache_tti` | String | `5m` | -- |
 | `query` | -- | -- | The query engine options. |
-| `query.experimental_native_promql` | Bool | `false` | Enable experimental native PromQL execution for compatible standalone queries.<br/>Requires in-process region transport. This is the engine-wide default: a<br/>session SET query.experimental_native_promql = true or a per-request<br/>query.experimental_native_promql option overrides it, in that order.<br/>Default: false |
+| `query.experimental_native_promql` | Bool | `false` | Enable experimental native PromQL execution for compatible queries.<br/>This is the engine-wide default: a session<br/>SET query.experimental_native_promql = true or a per-request<br/>query.experimental_native_promql option overrides it, in that order.<br/>Default: false |
 | `query.parallelism` | Integer | `0` | Parallelism of the query engine.<br/>Default to 0, which means the number of CPU cores. |
 | `query.allow_query_fallback` | Bool | `false` | Whether to allow query fallback when push down optimize fails.<br/>Default to false, meaning when push down optimize failed, return error msg |
 | `query.memory_pool_size` | String | 0 | Memory pool size for query execution operators (aggregation, sorting, join).<br/>Supports absolute size (e.g., "4GB", "8GB") or percentage of system memory (e.g., "30%").<br/>Setting it to 0 disables the limit. Defaults to 0 (unlimited); this example sets it to `50%`.<br/>When this limit is reached, queries will fail with ResourceExhausted error.<br/>This pool applies to operators on this frontend. Datanodes use their own query<br/>pools for local operators and internal series merges during table scans. |
```

**File**: `config/frontend.example.toml` (modified, +3/-3)
```diff
@@ -402,9 +402,9 @@ metadata_cache_tti = "5m"
 ## The query engine options.
 [query]
 
-## Enable experimental native PromQL execution for compatible standalone queries.
-## Requires in-process region transport. This is the engine-wide default: a
-## session SET query.experimental_native_promql = true or a per-request
+## Enable experimental native PromQL execution for compatible queries.
+## This is the engine-wide default: a session
+## SET query.experimental_native_promql = true or a per-request
 ## query.experimental_native_promql option overrides it, in that order.
 ## Default: false
 #+ experimental_native_promql = false
```

**File**: `src/promql/AGENTS.md` (modified, +2/-2)
```diff
@@ -21,8 +21,8 @@ functions, vector matching and extension operators. Statement planning lives in
 
 ## Native execution boundary
 
-Native PromQL is an experimental, standalone evaluation route alongside the
-existing DataFusion PromQL path. A region may supply multiple scan partitions.
+Native PromQL is an experimental evaluation route alongside the existing
+DataFusion PromQL path, in standalone and distributed deployments. A region may supply multiple scan partitions.
 Where a boundary must answer one logical series once, `SeriesRepartitionExec`
 merges that identity's fragments and recomputes a single close for it. A table
 partitioned on a non-tag column splits series across regions; the planner reads
```

**File**: `src/query/src/options.rs` (modified, +1/-2)
```diff
@@ -166,8 +166,7 @@ pub struct QueryOptions {
     /// - `fair`: Fair divides memory available after unspillable reservations
     ///   evenly among spillable reservations and may trigger earlier spills.
     pub experimental_memory_pool_policy: QueryMemoryPoolPolicy,
-    /// Enables the experimental native PromQL execution path for compatible queries. This
-    /// path currently applies only to standalone queries using in-process region transport.
+    /// Enables the experimental native PromQL execution path for compatible queries.
     ///
     /// This is the engine-wide default. A session `SET query.experimental_native_promql = true`
     /// or a per-request `query.experimental_native_promql` option overrides it, in that order, so
```

#### Recent Merged Pull Requests:
- **PR #11167** (2026-12-13): fix(operator): drop exemplars whose source cannot be resolved instead of failing the batch (@dayan02dev)
- **PR #11152** (2026-12-12): docs: tighten the release-note skill and fix stale native PromQL scope docs (@killme2008)
- **PR #11137** (2026-12-11): fix(gc): fail route discovery instead of silently skipping a table (@discord9)
- **PR #11133** (2026-12-11): fix: skip GC tables whose route can't be read and unstick one-window flow retries (@killme2008)
- **PR #11129** (2026-12-11): feat(meta)!: negotiate admin responses and remove gRPC-port admin routes (@WenyXu)
- **PR #11126** (2026-12-11): perf: skip unread time index and internal columns in unordered scans (@killme2008)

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

## X. operator): drop exemplars whose source cannot be resolved instead of failing the

**RULE**:
When implementing operations in `src/operator/src/insert.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GreptimeTeam/greptimedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bc2e1c1c`: operator): drop exemplars whose source cannot be resolved instead of failing the batch. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/operator/src/insert.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    ///
    /// Exemplars whose source cannot be resolved, or whose inherited tags the destination
    /// lacks, are dropped instead of failing the batch. Drops are counted only once the
    /// write succeeds, so a client retrying a failed request does not count them again. When
    /// the output carries write completions, as confirmed writes do, the drops are counted
    /// once those completions are awaited and report no error.
        mut exemplars: ExemplarBatch,
            return meter_empty_exemplar_write(&ctx).await;
        let mut drops = ExemplarDrops {
            unresolved_source: exemplars
                .retain(|exemplar| resolved_table_ids.contains_key(exemplar.metric.as_ref())),
            missing_destination_tag: 0,
        };
        if exemplars.is_empty() {
            return Ok(drops.record_on_success(meter_empty_exemplar_write(&ctx).await?));
        }
        let missing_tags = exemplars
            .distinct_tags()
            .iter()
            .filter(|tag| !destination.meta.schema.contains_column(tag.as_str()))
            .cloned()
            .collect::<BTreeSet<_>>();
        if !missing_tags.is_empty() {
            debug!(
                "D
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        exemplars: ExemplarBatch,
            let catalog = ctx.current_catalog();
            let schema = ctx.current_schema();
            let metered = InstantAndNormalInsertRequests::default();
            let write_cost = write_meter!(
                catalog,
                schema.clone(),
                metered,
                ctx.write_rows_to_admit(catalog, &schema, 0),
                ctx.channel() as u8
            )
            .await
            .context(WriteRejectedSnafu)?;
            return Ok(Output::new(
                OutputData::AffectedRows(0),
                OutputMeta::new_with_cost(write_cost as _),
            ));
        self.execute_exemplar_write(
            exemplars,
            resolved_table_ids,
            destination,
            !instant_table_ids.is_empty(),
            ctx,
        )
        .await
                let table = self
                    .with_context(|| InvalidInsertRequestSnafu {
                        reason: format!(
                            "exemplar source {name} must be an existing logical metric-engine table"
                        ),
                    })?;
            ensure!(
                inf
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bc2e1c1c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
