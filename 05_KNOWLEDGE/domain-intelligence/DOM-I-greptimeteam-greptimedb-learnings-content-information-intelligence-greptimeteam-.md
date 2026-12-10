# Domain I — Content & Information Intelligence: Content & Information Intelligence: greptimeteam-greptimedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "greptimeteam-greptimedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T03:33:57.020Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-greptimeteam-greptimedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [greptimeteam-greptimedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T03:33:57.020Z`  
> **Learning ID**: `LEARN-EVO-greptimeteam-greptimedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from greptimeteam-greptimedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/greptimeteam-greptimedb-learnings.md`  
> **Source**: github ([https://github.com/GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb))  
> **Source Version**: `87e90a46`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-10T03:33:49.970Z  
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
> **Harvest Timestamp**: 2026-12-10T03:33:49.963Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GreptimeTeam/greptimedb`
- **Description**: The open-source observability database. One columnar engine for metrics, logs, and traces, on object storage.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6883 stars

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
- **Issue #11074** (2026-12-09): **test(mito2): run the stale manifest commit test against a second leader**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion  No prior issue. Follows #10234.  ## What's changed and what's your intention?  ### Problem  A conditional manifest delta can be created again after checkpoint cleanup deletes it, so a late write can land on a version that another writer already committed. A commit that can be late lists the checkpoints after it writes and treats one at or above its version as a conflict. `test_stale_commit_on_deleted_delta_name_conflicts` covers this with two engines. But its second engine only committed no-op actions through the manifest manager: it never took the region over and acknowledged no rows. The commit that ends staging also runs this check, and no test exercised it on a deleted name.  ### Change  In the mito2 engine tests:  - **New holder:** in `test_stale_commit_on_deleted_delta_name_conflicts`, the new holder commits the held version with the empty edit of a catchup, and a Leader lease then promotes it. It writes rows, acknowledged in the default durable mode, that stay in the WAL. Two no-op manifest commits follow. The catchup starts no checkpoint, so the second commit's checkpoint is the one that deletes the held version's name. The test asserts that the name exists before these commits and is gone after them. - **Before release:** the test checks the new holder's rows against a table of the expected rows, in any scan order. The rows a

- **Issue #11070** (2026-12-09): **test(sqlness): cover sketch DDL rejection in the default build**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion    ## What's changed and what's your intention?  ### Problem  The default build has no SQLness case for the sketch declarations in #11031.  ### Change  Exercise `CREATE TABLE` separately for HLL, KLL, MG and `index.sketch.time_window`. Record the parser error for each index and the unknown-option error for the window.  ### Verification  The standalone `create_sketch` SQLness case passed on the default build.  ## PR Checklist Please convert it to a draft if some of the following conditions are not met.    - [ ] I have written the necessary rustdoc comments. - [x] I have added the necessary unit tests and integration tests. - [ ] This PR requires documentation updates. - [ ] API changes are backward compatible. - [ ] Schema or data changes are backward compatible. - [ ] This PR needs to be backported to release branches, and I have added the `backport-<target>` labels (e.g. `backport-v1.3` targets `release/v1.3`).  ## Merge timing  - [ ] Skip nightly merge 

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

### Incident Patch 1: `cc28e3a2` (2026-12-09)
**Commit Message**: fix: compare stored names exactly when altering or selecting objects (#10995)

* fix: compare stored names exactly when altering or selecting objects

MODIFY COLUMN ... SET/DROP DEFAULT sent the identifier's rendered form
(including its delimiters) as the column name, so a request for "X" was
compared against a stored name that also carried the delimiters; with both
columns present the wrong one was altered, and otherwise the request was
rejected as not found. Send the identifier's value instead, as the adjacent
index operations already do.

The CLI selected a database case-insensitively and deduplicated/resumed by
lowercased name, so "Prod" and "prod" could select or overwrite each other.
Compare exactly and report near-miss candidates in the error.

DDL canonicalisation folded unquoted identifiers with to_lowercase() while the
query normaliser used to_ascii_lowercase(); for an unquoted non-ASCII spelling
the two disagreed. Route both through the same function so a name is stored the
way it will be looked up.

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* fix(cli): keep legacy import checkpoints and schema selection working

Deriving the resume path from the exact-cased schema nam

**File**: `src/cli/src/data.rs` (modified, +151/-1)
```diff
@@ -28,12 +28,14 @@ use client::DEFAULT_CATALOG_NAME;
 use common_error::ext::BoxedError;
 use common_telemetry::error;
 
+use common_telemetry::warn;
+
 use crate::Tool;
 use crate::data::export::ExportCommand;
 use crate::data::export_v2::ExportV2Command;
 use crate::data::import::ImportCommand;
 use crate::data::import_v2::ImportV2Command;
-use crate::error::Result;
+use crate::error::{Result, SchemaNotFoundSnafu};
 
 pub(crate) const COPY_PATH_PLACEHOLDER: &str = "<PATH/TO/FILES>";
 
@@ -82,3 +84,151 @@ fn collect_schema_job_results(
     }
     Ok(())
 }
+
+/// Resolves a user-requested schema name against the names the target stores.
+///
+/// An exact stored name wins silently. Otherwise a *unique* case-insensitive
+/// match is accepted for compatibility with the pre-exact CLI and returned with
+/// the warning to log, which names both spellings. Several such matches are
+/// ambiguous: they are returned as candidates for the caller's "not found"
+/// error, so no work starts on a guess. `legacy_equal` is the comparator the
+/// calling surface used before schema names became exact.
+pub(crate) fn resolve_requested_schema<'a, F>(
+    schema: &str,
+    available: &'a [String],
+    legacy_equal: F,
+) -> std::result::Result<(&'a String, Option<String>), Vec<String>>
+where
+    F: Fn(&str, &str) -> bool,
+{
+    if let Some(name) = available.iter().find(|name| name.as_str() == schema) {
+        return Ok((name, None));
+    }
+
+    let mut legacy_matches = available
+        .iter()
+        .filter(|name| legacy_equal(name.as_str(), schema));
+    let Some(name) = legacy_matches.next() else {
+        return Err(Vec::new());
+    };
+    let mut candidates = vec![name.clone()];
+    candidates.extend(legacy_matches.cloned());
+    if candidates.len() > 1 {
+        return Err(candidates);
+    }
+
+    Ok((
+        name,
+        Some(format!(
+            "Schema '{schema}' not found; using the stored schema '{name}' (legacy case-insensitive match)",
+        )),
+    ))
+}
+
+/// Returns the schema in `available` that `schema` refers to, warning when the
+/// reference came from the legacy case-insensitive match. Nothing is folded for
+/// identity: the returned name is always the stored spelling.
+pub(crate) fn select_schema<'a>(
+    catalog: &str,
+    schema: &str,
+    available: &'a [String],
+) -> Result<&'a String> {
+    match resolve_requested_schema(schema, available, |stored, requested| {
+        stored.to_lowercase() == requested.to_lowercase()
+    }) {
+        Ok((name, legacy_warning)) => {
+            if let Some(warning) = legacy_warning {
+                warn!("{warning}");
+            }
+            Ok(name)
+        }
+        Err(candidates) => SchemaNotFoundSnafu {
+            catalog,
+            schema,
+            candidates,
+        }
+        .fail(),
+    }
+}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    /// The comparator the v1 CLI used while it folded schema names.
+    fn legacy_case_comparator(stored: &str, requested: &str) -> bool {
+        stored.to_lowercase() == requested.to_lowercase()
+    }
+
+    #[test]
+    fn test_select_schema_matches_exactly() {
+        let available = vec!["Prod".to_string(), "prod".to_string()];
+
+        assert_eq!(
+            "Prod",
+            select_schema("greptime", "Prod", &available).unwrap()
+        );
+        assert_eq!(
+            "prod",
+            select_schema("greptime", "prod", &available).unwrap()
+        );
+    }
+
+    #[test]
+    fn test_resolve_requested_schema_prefers_the_exact_name_without_warning() {
+        let available = vec!["Prod".to_string(), "prod".to_string()];
+
+        let (name, warning) =
+            resolve_requested_schema("Prod", &available, legacy_case_comparator).unwrap();
+
+        assert_eq!("Prod", name);
+        assert_eq!(None, warning);
+    }
+
+    #[test]
+    fn test_resolve_requested_schema_accepts_a_unique_legacy_match_with_warning() {
+        let available = vec!["prod".to_string()];
+
+        let (name, warning) =
+            resolve_requested_schema("PROD", &available, legacy_case_comparator).unwrap();
+
+        assert_eq!("prod", name);
+        let warning = warning.expect("a legacy match must be reported");
+        assert!(warning.contains("PROD"), "{warning}");
+        assert!(warning.contains("'prod'"), "{warning}");
+    }
+
+    #[test]
+    fn test_resolve_requested_schema_rejects_an_ambiguous_legacy_match() {
+        let available = vec!["Prod".to_string(), "prod".to_string()];
+
+        let candidates =
+            resolve_requested_schema("PROD", &available, legacy_case_comparator).unwrap_err();
+
+        assert_eq!(vec!["Prod".to_string(), "prod".to_string()], candidates);
+    }
+
+    #[test]
+    fn test_select_schema_errors_on_an_ambiguous_legacy_match() {
+        let available = vec!["Prod".to_string(), "prod".to_string()];
+
+        let error = select_schema("greptime", "PROD", &available)
+            .
```

**File**: `src/cli/src/data/export.rs` (modified, +6/-12)
```diff
@@ -31,11 +31,11 @@ use crate::data::schema_export::append_schema_ddl;
 use crate::data::storage_export::{
     AzblobBackend, FsBackend, GcsBackend, OssBackend, S3Backend, StorageExport, StorageType,
 };
-use crate::data::{COPY_PATH_PLACEHOLDER, collect_schema_job_results, default_database};
-use crate::database::{DatabaseClient, parse_proxy_opts};
-use crate::error::{
-    EmptyResultSnafu, Error, OpenDalSnafu, OutputDirNotSetSnafu, Result, SchemaNotFoundSnafu,
+use crate::data::{
+    COPY_PATH_PLACEHOLDER, collect_schema_job_results, default_database, select_schema,
 };
+use crate::database::{DatabaseClient, parse_proxy_opts};
+use crate::error::{EmptyResultSnafu, Error, OpenDalSnafu, OutputDirNotSetSnafu, Result};
 use crate::{Tool, database};
 
 type TableReference = (String, String, String);
@@ -219,14 +219,8 @@ impl Export {
         };
 
         // Check if the schema exists
-        db_names
-            .into_iter()
-            .find(|db_name| db_name.to_lowercase() == schema.to_lowercase())
-            .map(|name| vec![name])
-            .context(SchemaNotFoundSnafu {
-                catalog: &self.catalog,
-                schema,
-            })
+        let name = select_schema(&self.catalog, schema, &db_names)?;
+        Ok(vec![name.clone()])
     }
 
     /// Iterate over all db names.
```

**File**: `src/cli/src/data/export_v2/command.rs` (modified, +492/-65)
```diff
@@ -21,7 +21,7 @@ use std::time::Duration;
 use async_trait::async_trait;
 use clap::{Parser, Subcommand};
 use common_error::ext::BoxedError;
-use common_telemetry::info;
+use common_telemetry::{info, warn};
 use serde_json::Value;
 use snafu::ResultExt;
 
@@ -31,16 +31,17 @@ use crate::data::export_v2::coordinator::{ExportDataOptions, export_data};
 use crate::data::export_v2::error::{
     ChunkTimeWindowRequiresBoundsSnafu, DatabaseSnafu, IoSnafu, ManifestVersionMismatchSnafu,
     MetricExportRequiresParquetSnafu, Result, ResumeConfigMismatchSnafu,
-    SchemaOnlyArgsNotAllowedSnafu, SchemaOnlyModeMismatchSnafu, SnapshotVerifyFailedSnafu,
-    UnexpectedValueTypeSnafu,
+    SchemaOnlyArgsNotAllowedSnafu, SchemaOnlyModeMismatchSnafu, SchemaPathCollisionSnafu,
+    SnapshotVerifyFailedSnafu, UnexpectedValueTypeSnafu,
 };
 use crate::data::export_v2::extractor::SchemaExtractor;
 use crate::data::export_v2::manifest::{
     ChunkMeta, ChunkStatus, DataFormat, MANIFEST_FILE, MANIFEST_VERSION, Manifest, TimeRange,
 };
-use crate::data::export_v2::schema::{DDL_DIR, SCHEMA_DIR, SCHEMAS_FILE};
-use crate::data::path::{data_dir_for_schema_chunk, ddl_path_for_schema};
+use crate::data::export_v2::schema::{DDL_DIR, SCHEMA_DIR, SCHEMAS_FILE, SchemaSnapshot};
+use crate::data::path::{data_dir_for_schema_chunk, ddl_path_for_schema, encode_path_segment};
 use crate::data::progress::{ProgressMode, build_progress_reporter};
+use crate::data::resolve_requested_schema;
 use crate::data::schema_export::append_schema_ddl;
 use crate::data::snapshot_storage::{
     OpenDalStorage, SnapshotStorage, validate_snapshot_uri, validate_uri,
@@ -486,76 +487,96 @@ impl ExportCreate {
         // 1. Check if snapshot exists
         let exists = self.storage.exists().await?;
 
-        if exists {
-            if self.config.force {
-                info!("Deleting existing snapshot (--force)");
-                self.storage.delete_snapshot().await?;
-            } else {
-                // Resume mode - read existing manifest
-                let mut manifest = self.storage.read_manifest().await?;
-
-                // Check version compatibility
-                if manifest.validate_layout().is_err() {
-                    return ManifestVersionMismatchSnafu {
-                        expected: MANIFEST_VERSION,
-                        found: manifest.version,
-                    }
-                    .fail();
-                }
+        if exists && !self.config.force {
+            // Resume mode - read existing manifest
+            let mut manifest = self.storage.read_manifest().await?;
 
-                validate_resume_config(&manifest, &self.config)?;
-                if manifest.is_packed() {
-                    require_metric_export_format(manifest.format)?;
-                    self.database_client
-                        .require_packed_export()
-                        .await
-                        .context(DatabaseSnafu)?;
+            // Check version compatibility
+            if manifest.validate_layout().is_err() {
+                return ManifestVersionMismatchSnafu {
+                    expected: MANIFEST_VERSION,
+                    found: manifest.version,
                 }
+                .fail();
+            }
 
-                info!(
-                    "Resuming existing snapshot: {} (completed: {}/{} chunks)",
-                    manifest.snapshot_id,
-                    manifest.completed_count(),
-                    manifest.chunks.len()
-                );
+            validate_resume_config(&manifest, &self.config)?;
+            if manifest.is_packed() {
+                require_metric_export_format(manifest.format)?;
+                self.database_client
+                    .require_packed_export()
+                    .await
+                    .context(DatabaseSnafu)?;
+            }
 
-                if manifest.is_complete() {
-                    info!("Snapshot is already complete");
-                    return Ok(());
-                }
+            info!(
+                "Resuming existing snapshot: {} (completed: {}/{} chunks)",
+                manifest.snapshot_id,
+                manifest.completed_count(),
+                manifest.chunks.len()
+            );
 
-                if manifest.schema_only {
-                    return Ok(());
-                }
+            if manifest.is_complete() {
+                info!("Snapshot is already complete");
+                return Ok(());
+            }
 
-                let progress = build_progress_reporter(self.config.progress);
-                export_data(
-                    self.storage.as_ref(),
-                    &self.database_client,
-                    &mut manifest,
-                    ExportDataOptions {
-                        snapshot_uri: &self.config.snapshot_uri,
-                        storage_config: &self.config.storage_config,
-                        parallelism: self.config.parallelism,

```

**File**: `src/cli/src/data/export_v2/error.rs` (modified, +15/-1)
```diff
@@ -20,6 +20,8 @@ use common_macro::stack_trace_debug;
 use object_store::error::retry_hint_from_opendal_error;
 use snafu::{Location, Snafu};
 
+use crate::error::schema_candidates_hint;
+
 #[derive(Snafu)]
 #[snafu(visibility(pub))]
 #[stack_trace_debug]
@@ -38,6 +40,13 @@ pub enum Error {
         location: Location,
     },
 
+    #[snafu(display("Schema paths collide: {}", details))]
+    SchemaPathCollision {
+        details: String,
+        #[snafu(implicit)]
+        location: Location,
+    },
+
     #[snafu(display("Unsupported storage scheme: {}", scheme))]
     UnsupportedScheme {
         scheme: String,
@@ -167,10 +176,14 @@ pub enum Error {
         location: Location,
     },
 
-    #[snafu(display("Schema '{}' not found in catalog '{}'", schema, catalog))]
+    #[snafu(display(
+        "Schema '{schema}' not found in catalog '{catalog}'{}",
+        schema_candidates_hint(candidates)
+    ))]
     SchemaNotFound {
         catalog: String,
         schema: String,
+        candidates: Vec<String>,
         #[snafu(implicit)]
         location: Location,
     },
@@ -219,6 +232,7 @@ impl ErrorExt for Error {
         match self {
             Error::MetricExportRequiresParquet { .. }
             | Error::InvalidUri { .. }
+            | Error::SchemaPathCollision { .. }
             | Error::UnsupportedScheme { .. }
             | Error::SchemaOnlyModeMismatch { .. }
             | Error::ResumeConfigMismatch { .. }
```

**File**: `src/cli/src/data/export_v2/extractor.rs` (modified, +63/-19)
```diff
@@ -18,13 +18,15 @@
 
 use std::collections::{HashMap, HashSet};
 
+use common_telemetry::warn;
 use serde_json::Value;
 use snafu::ResultExt;
 
 use crate::data::export_v2::error::{
     DatabaseSnafu, EmptyResultSnafu, Result, SchemaNotFoundSnafu, UnexpectedValueTypeSnafu,
 };
 use crate::data::export_v2::schema::{SchemaDefinition, SchemaSnapshot};
+use crate::data::resolve_requested_schema;
 use crate::data::sql::escape_sql_literal;
 use crate::database::DatabaseClient;
 
@@ -86,7 +88,7 @@ impl<'a> SchemaExtractor<'a> {
     /// Validates that all specified schemas exist.
     async fn validate_schemas(&self, schemas: &[String]) -> Result<Vec<String>> {
         let all_schemas = self.get_all_schemas().await?;
-        dedupe_canonicalized_schemas(schemas, &all_schemas, self.catalog)
+        select_schemas(schemas, &all_schemas, self.catalog)
     }
 
     /// Extracts schema (database) definition.
@@ -103,6 +105,7 @@ impl<'a> SchemaExtractor<'a> {
             return SchemaNotFoundSnafu {
                 catalog: self.catalog,
                 schema,
+                candidates: Vec::new(),
             }
             .fail();
         }
@@ -180,25 +183,38 @@ fn parse_quoted_option_line(line: &str) -> Option<(String, String)> {
     Some((key.to_string(), value.to_string()))
 }
 
-fn dedupe_canonicalized_schemas(
+fn select_schemas(
     requested: &[String],
     available: &[String],
     catalog: &str,
 ) -> Result<Vec<String>> {
-    let mut canonicalized = Vec::new();
+    let mut selected = Vec::new();
     let mut seen = HashSet::new();
 
     for schema in requested {
-        let Some(canonical) = available.iter().find(|s| s.eq_ignore_ascii_case(schema)) else {
-            return SchemaNotFoundSnafu { catalog, schema }.fail();
-        };
-
-        if seen.insert(canonical.to_ascii_lowercase()) {
-            canonicalized.push(canonical.clone());
+        match resolve_requested_schema(schema, available, |stored, requested| {
+            stored.eq_ignore_ascii_case(requested)
+        }) {
+            Ok((name, legacy_warning)) => {
+                if let Some(warning) = legacy_warning {
+                    warn!("{warning}");
+                }
+                if seen.insert(name.clone()) {
+                    selected.push(name.clone());
+                }
+            }
+            Err(candidates) => {
+                return SchemaNotFoundSnafu {
+                    catalog,
+                    schema,
+                    candidates,
+                }
+                .fail();
+            }
         }
     }
 
-    Ok(canonicalized)
+    Ok(selected)
 }
 
 #[cfg(test)]
@@ -238,17 +254,45 @@ mod tests {
     }
 
     #[test]
-    fn test_dedupe_canonicalized_schemas() {
-        let available = vec!["public".to_string(), "test_db".to_string()];
-        let requested = vec![
-            "PUBLIC".to_string(),
-            "public".to_string(),
-            "Test_Db".to_string(),
+    fn test_select_schemas_matches_exactly() {
+        let available = vec![
+            "Prod".to_string(),
+            "prod".to_string(),
+            "test_db".to_string(),
         ];
+        let requested = vec!["prod".to_string(), "Prod".to_string(), "prod".to_string()];
+
+        let selected =
+            select_schemas(&requested, &available, "greptime").expect("schemas should be selected");
+
+        assert_eq!(selected, vec!["prod", "Prod"]);
+    }
+
+    #[test]
+    fn test_select_schemas_accepts_a_unique_legacy_match() {
+        let available = vec![
+            "Prod".to_string(),
+            "prod".to_string(),
+            "test_db".to_string(),
+        ];
+        let requested = vec!["Test_DB".to_string()];
+
+        let selected = select_schemas(&requested, &available, "greptime")
+            .expect("a unique legacy match is accepted");
+
+        assert_eq!(selected, vec!["test_db"]);
+    }
+
+    #[test]
+    fn test_select_schemas_rejects_an_ambiguous_legacy_match() {
+        let available = vec!["Prod".to_string(), "prod".to_string()];
+        let requested = vec!["PROD".to_string()];
 
-        let canonicalized = dedupe_canonicalized_schemas(&requested, &available, "greptime")
-            .expect("schemas should be canonicalized");
+        let error = select_schemas(&requested, &available, "greptime")
+            .expect_err("an ambiguous match must not be guessed")
+            .to_string();
 
-        assert_eq!(canonicalized, vec!["public", "test_db"]);
+        assert!(error.contains("PROD"), "{error}");
+        assert!(error.contains("Prod, prod"), "{error}");
     }
 }
```

**File**: `src/cli/src/data/import.rs` (modified, +7/-11)
```diff
@@ -21,13 +21,15 @@ use clap::{Parser, ValueEnum};
 use common_catalog::consts::DEFAULT_SCHEMA_NAME;
 use common_error::ext::BoxedError;
 use common_telemetry::{info, warn};
-use snafu::{OptionExt, ResultExt, ensure};
+use snafu::{ResultExt, ensure};
 use tokio::sync::Semaphore;
 use tokio::time::Instant;
 
-use crate::data::{COPY_PATH_PLACEHOLDER, collect_schema_job_results, default_database};
+use crate::data::{
+    COPY_PATH_PLACEHOLDER, collect_schema_job_results, default_database, select_schema,
+};
 use crate::database::{DatabaseClient, parse_proxy_opts};
-use crate::error::{Error, FileIoSnafu, InvalidArgumentsSnafu, Result, SchemaNotFoundSnafu};
+use crate::error::{Error, FileIoSnafu, InvalidArgumentsSnafu, Result};
 use crate::{Tool, database};
 
 #[derive(Debug, Default, Clone, ValueEnum)]
@@ -196,14 +198,8 @@ impl Import {
         };
 
         // Check if the schema exists
-        db_names
-            .into_iter()
-            .find(|db_name| db_name.to_lowercase() == schema.to_lowercase())
-            .map(|name| vec![name])
-            .context(SchemaNotFoundSnafu {
-                catalog: &self.catalog,
-                schema,
-            })
+        let name = select_schema(&self.catalog, schema, &db_names)?;
+        Ok(vec![name.clone()])
     }
 
     // Get all database names in the input directory.
```

**File**: `src/cli/src/data/import_v2/command.rs` (modified, +392/-44)
```diff
@@ -21,7 +21,7 @@ use std::time::Duration;
 use async_trait::async_trait;
 use clap::Parser;
 use common_error::ext::BoxedError;
-use common_telemetry::info;
+use common_telemetry::{info, warn};
 use snafu::{OptionExt, ResultExt};
 
 use crate::Tool;
@@ -38,9 +38,10 @@ use crate::data::import_v2::error::{
     SnapshotStorageSnafu,
 };
 use crate::data::import_v2::executor::{DdlExecutor, DdlStatement};
-use crate::data::import_v2::state::{ImportTaskKey, default_state_path};
+use crate::data::import_v2::state::{ImportTaskKey, default_state_path, legacy_default_state_path};
 use crate::data::path::{data_dir_for_schema_chunk, ddl_path_for_schema};
 use crate::data::progress::{ProgressMode, build_progress_reporter};
+use crate::data::resolve_requested_schema;
 use crate::data::snapshot_storage::{OpenDalStorage, SnapshotStorage, validate_uri};
 use crate::database::{DatabaseClient, parse_proxy_opts};
 
@@ -153,24 +154,42 @@ impl ImportV2Command {
     }
 }
 
-/// Resolves the import resume state file path. When `override_path` is set it is
-/// used verbatim; otherwise the stable default under `~/.greptime/import_state`
-/// is derived from the import identity.
-fn resolve_state_path(
+/// Checkpoint paths an import may find.
+#[derive(Debug, Clone, PartialEq, Eq)]
+struct StatePaths {
+    /// The checkpoint this run reads or creates.
+    path: PathBuf,
+    /// The default path the folding CLI derived, when it differs. Only set for
+    /// default-path imports: `--state-path` selects a file.
+    legacy_path: Option<PathBuf>,
+}
+
+/// Resolves the import resume state file paths. When `override_path` is set it
+/// selects the file verbatim and no legacy candidate is considered; otherwise
+/// the stable default under `~/.greptime/import_state` is derived from the
+/// import identity, and so is the legacy default so that a checkpoint written
+/// by the folding CLI can be refused instead of missed.
+fn resolve_state_paths(
     override_path: Option<&Path>,
     snapshot_id: &str,
     target_addr: &str,
     catalog: &str,
     schemas: &[String],
-) -> Result<PathBuf> {
+) -> Result<StatePaths> {
     if let Some(path) = override_path {
-        return Ok(path.to_path_buf());
+        return Ok(StatePaths {
+            path: path.to_path_buf(),
+            legacy_path: None,
+        });
     }
-    default_state_path(snapshot_id, target_addr, catalog, schemas).context(
+    let path = default_state_path(snapshot_id, target_addr, catalog, schemas).context(
         ImportStatePathUnavailableSnafu {
             snapshot_id: snapshot_id.to_string(),
         },
-    )
+    )?;
+    let legacy_path = legacy_default_state_path(snapshot_id, target_addr, catalog, schemas)
+        .filter(|legacy| *legacy != path);
+    Ok(StatePaths { path, legacy_path })
 }
 
 fn parse_task_parallelism(value: &str) -> std::result::Result<usize, String> {
@@ -296,7 +315,7 @@ impl Import {
         };
 
         let mut resume_session = if !data_tasks.is_empty() {
-            let state_path = resolve_state_path(
+            let state_paths = resolve_state_paths(
                 self.state_path.as_deref(),
                 &manifest.snapshot_id.to_string(),
                 self.database_client.addr(),
@@ -309,7 +328,8 @@ impl Import {
                     target_addr: self.database_client.addr().to_string(),
                     catalog: self.catalog.clone(),
                     schemas: schemas_to_import.clone(),
-                    state_path,
+                    state_path: state_paths.path,
+                    legacy_state_path: state_paths.legacy_path,
                     tasks: data_tasks,
                     task_parallelism: self.task_parallelism,
                 })
@@ -564,27 +584,32 @@ fn canonicalize_schema_filter(
     filter: &[String],
     manifest_schemas: &[String],
 ) -> Result<Vec<String>> {
-    let mut canonicalized = Vec::new();
+    let mut selected = Vec::new();
     let mut seen = HashSet::new();
 
     for schema in filter {
-        let canonical = manifest_schemas
-            .iter()
-            .find(|candidate| candidate.eq_ignore_ascii_case(schema))
-            .cloned()
-            .ok_or_else(|| {
-                SchemaNotInSnapshotSnafu {
+        match resolve_requested_schema(schema, manifest_schemas, |stored, requested| {
+            stored.eq_ignore_ascii_case(requested)
+        }) {
+            Ok((name, legacy_warning)) => {
+                if let Some(warning) = legacy_warning {
+                    warn!("{warning}");
+                }
+                if seen.insert(name.clone()) {
+                    selected.push(name.clone());
+                }
+            }
+            Err(candidates) => {
+                return SchemaNotInSnapshotSnafu {
                     schema: schema.clone(),
+                    candidates,
                 }
-                .build()
-            })?;
-
-        if seen.insert(canonical.to_ascii_lowercase()) {
-            canon
```

**File**: `src/cli/src/data/import_v2/coordinator.rs` (modified, +39/-1)
```diff
@@ -20,10 +20,12 @@ use async_trait::async_trait;
 use common_telemetry::{info, warn};
 use futures::StreamExt;
 use futures::stream::FuturesUnordered;
+use snafu::ResultExt;
 
 use crate::data::export_v2::manifest::{ChunkMeta, ChunkStatus};
 use crate::data::import_v2::error::{
-    Error, ImportStateDdlIncompleteSnafu, ImportStateMismatchSnafu, Result,
+    Error, ImportStateDdlIncompleteSnafu, ImportStateIoSnafu, ImportStateMismatchSnafu,
+    LegacyCheckpointSnafu, Result,
 };
 use crate::data::import_v2::state::{
     ImportState, ImportStateLockGuard, ImportTaskKey, ImportTaskStatus, canonical_schema_selection,
@@ -45,6 +47,9 @@ pub(crate) struct ImportResumeConfig {
     pub(crate) catalog: String,
     pub(crate) schemas: Vec<String>,
     pub(crate) state_path: PathBuf,
+    /// Default checkpoint path the folding CLI derived, set only for
+    /// default-path imports and only when it differs from `state_path`.
+    pub(crate) legacy_state_path: Option<PathBuf>,
     pub(crate) tasks: Vec<ImportTaskKey>,
     /// Number of data tasks to run concurrently. `1` preserves serial behavior.
     pub(crate) task_parallelism: usize,
@@ -54,6 +59,9 @@ pub(crate) struct ImportResumeSession {
     config: ImportResumeConfig,
     state: ImportState,
     lock: ImportStateLockGuard,
+    /// Held so a concurrent old CLI cannot start on the legacy default path
+    /// while this restore runs. The legacy checkpoint itself is never adopted.
+    _legacy_lock: Option<ImportStateLockGuard>,
 }
 
 impl ImportResumeSession {
@@ -102,6 +110,17 @@ pub(crate) async fn prepare_import_resume(
     // status lookups use linear `find()` and only ever see the first match.
     validate_config_tasks(&config)?;
 
+    // Refuse a legacy checkpoint before creating fresh state or executing any
+    // DDL/COPY. Its identity folds the schema selection, so a restore that is
+    // interrupted under the old CLI is not found under the exact path and would
+    // otherwise restart and re-copy already-committed chunks. This format
+    // carries no table identity, so a folded match can never be adopted - the
+    // checkpoint must be finished by the CLI that wrote it.
+    let legacy_lock = match &config.legacy_state_path {
+        Some(path) => Some(acquire_legacy_checkpoint(path)?),
+        None => None,
+    };
+
     let lock = try_acquire_import_state_lock(&config.state_path)?;
     let state = match load_import_state(&config.state_path).await? {
         Some(loaded) => {
@@ -130,9 +149,26 @@ pub(crate) async fn prepare_import_resume(
         config,
         state,
         lock,
+        _legacy_lock: legacy_lock,
     })
 }
 
+/// Takes the legacy checkpoint's lock and refuses to continue if anything is
+/// there, including when both the exact and the legacy file exist: one is not
+/// picked over the other. The lock is taken first so a concurrent old-CLI
+/// restore surfaces as lock contention instead of a missing file, and any I/O
+/// error except not-found is surfaced rather than read as "fresh".
+fn acquire_legacy_checkpoint(path: &Path) -> Result<ImportStateLockGuard> {
+    let lock = try_acquire_import_state_lock(path)?;
+    match std::fs::symlink_metadata(path) {
+        Ok(_) => LegacyCheckpointSnafu.fail(),
+        Err(error) if error.kind() == std::io::ErrorKind::NotFound => Ok(lock),
+        Err(source) => Err(source).context(ImportStateIoSnafu {
+            path: path.display().to_string(),
+        }),
+    }
+}
+
 #[cfg(test)]
 pub(crate) async fn import_with_resume_session<E>(
     session: ImportResumeSession,
@@ -157,6 +193,7 @@ where
         config,
         mut state,
         lock,
+        ..
     } = session;
 
     // The state machine requires DDL to be explicitly marked completed before
@@ -624,6 +661,7 @@ mod tests {
             catalog: "greptime".to_string(),
             schemas: vec!["public".to_string(), "analytics".to_string()],
             state_path: path,
+            legacy_state_path: None,
             tasks,
             task_parallelism,
         }
```

---

### Incident Patch 2: `fe38f5f4` (2026-12-09)
**Commit Message**: fix(meta): use byte ranges for RDS key prefixes (#11068)

* fix(meta): use byte ranges for RDS key prefixes

Signed-off-by: Lei, HUANG <[REDACTED_EMAIL]>

* test(meta): cover unbounded KV prefixes

Verify that an empty prefix returns the full key range and that an all-0xff prefix returns only its matching binary keys.

Signed-off-by: Lei, HUANG <[REDACTED_EMAIL]>

* refactor(meta): share RDS range templates

Move the identical range classification, parameter binding, and template selection into the common RDS module. Keep the backend-specific SQL and metric labels unchanged.

Signed-off-by: Lei, HUANG <[REDACTED_EMAIL]>

* docs(meta): clarify election prefix bounds

Document the non-empty UTF-8 prefix contract and the fixed slash-terminated suffix on production candidate roots.

Signed-off-by: Lei, HUANG <[REDACTED_EMAIL]>

* docs(meta): align MySQL election parameter comments

Use the same positional notation as the neighboring lease queries. Keep the MySQL placeholders and bind order unchanged.

Signed-off-by: Lei, HUANG <[REDACTED_EMAIL]>

* test(meta): pin RDS range classifications

Cover the five metric labels without a database, including a shortened prefix end and reversed b

**File**: `src/common/meta/src/election/rds/mysql.rs` (modified, +20/-4)
```diff
@@ -37,6 +37,7 @@ use crate::error::{
     MySqlExecutionSnafu, Result, SerializeToJsonSnafu, SqlExecutionTimeoutSnafu, UnexpectedSnafu,
 };
 use crate::key::{CANDIDATES_ROOT, ELECTION_KEY};
+use crate::util;
 
 /// Builds a [`Query`] from a dynamic SQL template.
 ///
@@ -81,7 +82,8 @@ struct ElectionSqlSet {
     // SQL to get all values with expire time with the given key prefix.
     //
     // Parameters:
-    // `$1`: key prefix like 'prefix%'
+    // `$1`: key prefix (inclusive)
+    // `$2`: prefix end key (exclusive)
     //
     // Returns:
     // column 0: value,
@@ -154,7 +156,7 @@ impl<'a> ElectionSqlFactory<'a> {
 
     fn get_value_with_lease_by_prefix_sql(&self) -> String {
         format!(
-            r#"SELECT v, DATE_FORMAT(NOW(4), '%Y-%m-%d %T.%f') FROM `{}` WHERE k LIKE ?"#,
+            r#"SELECT v, DATE_FORMAT(NOW(4), '%Y-%m-%d %T.%f') FROM `{}` WHERE k >= ? AND k < ?"#,
             self.table_name
         )
     }
@@ -733,13 +735,20 @@ impl MySqlElection {
     }
 
     /// Returns all values and expire time with the given key prefix. Also returns the current time.
+    ///
+    /// The prefix must be non-empty. Since UTF-8 contains no `0xff` bytes,
+    /// the end key is finite. Candidate roots include the `/`-terminated
+    /// [`CANDIDATES_ROOT`].
     async fn get_value_with_lease_by_prefix(
         &self,
         key_prefix: &str,
         executor: &mut Executor<'_>,
     ) -> Result<(Vec<(String, Timestamp)>, Timestamp)> {
-        let key_prefix = format!("{}%", key_prefix).as_bytes().to_vec();
-        let query = template_query(&self.sql_set.get_value_with_lease_by_prefix).bind(key_prefix);
+        let key_prefix = key_prefix.as_bytes();
+        let range_end = util::get_prefix_end_key(key_prefix);
+        let query = template_query(&self.sql_set.get_value_with_lease_by_prefix)
+            .bind(key_prefix)
+            .bind(range_end);
         let res = executor
             .query(query, &self.sql_set.get_value_with_lease_by_prefix)
             .await?;
@@ -1120,6 +1129,13 @@ mod tests {
                 .unwrap();
         }
 
+        // The old `LIKE 'test_key%'` predicate also matched this key.
+        let res = mysql_election
+            .put_value_with_lease("test-key_0", &value, 10, &mut executor)
+            .await
+            .unwrap();
+        assert!(res);
+
         let key_prefix = "test_key".to_string();
         let (res, _) = mysql_election
             .get_value_with_lease_by_prefix(&key_prefix, &mut executor)
```

**File**: `src/common/meta/src/election/rds/postgres.rs` (modified, +21/-4)
```diff
@@ -36,6 +36,7 @@ use crate::error::{
     UnexpectedSnafu,
 };
 use crate::key::{CANDIDATES_ROOT, ELECTION_KEY};
+use crate::util;
 
 struct ElectionSqlFactory<'a> {
     lock_id: u64,
@@ -72,7 +73,8 @@ struct ElectionSqlSet {
     // SQL to get all values with expire time with the given key prefix.
     //
     // Parameters:
-    // `$1`: key prefix like 'prefix%'
+    // `$1`: key prefix (inclusive)
+    // `$2`: prefix end key (exclusive)
     //
     // Returns:
     // column 0: value,
@@ -166,7 +168,7 @@ impl<'a> ElectionSqlFactory<'a> {
     fn get_value_with_lease_by_prefix_sql(&self) -> String {
         let table = self.table_ident();
         format!(
-            r#"SELECT v, TO_CHAR(CURRENT_TIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.MS') FROM {table} WHERE k LIKE $1"#,
+            r#"SELECT v, TO_CHAR(CURRENT_TIMESTAMP, 'YYYY-MM-DD HH24:MI:SS.MS') FROM {table} WHERE k >= $1 AND k < $2"#,
             table = table
         )
     }
@@ -562,17 +564,25 @@ impl PgElection {
     }
 
     /// Returns all values and expire time with the given key prefix. Also returns the current time.
+    ///
+    /// The prefix must be non-empty. Since UTF-8 contains no `0xff` bytes,
+    /// the end key is finite. Candidate roots include the `/`-terminated
+    /// [`CANDIDATES_ROOT`].
     async fn get_value_with_lease_by_prefix(
         &self,
         key_prefix: &str,
     ) -> Result<(Vec<(String, Timestamp)>, Timestamp)> {
-        let key_prefix = format!("{}%", key_prefix).as_bytes().to_vec();
+        let key_prefix = key_prefix.as_bytes();
+        let range_end = util::get_prefix_end_key(key_prefix);
         self.maybe_init_client().await?;
         let res = self
             .pg_client
             .read()
             .await
-            .query(&self.sql_set.get_value_with_lease_by_prefix, &[&key_prefix])
+            .query(
+                &self.sql_set.get_value_with_lease_by_prefix,
+                &[&key_prefix, &range_end],
+            )
             .await?;
 
         let mut values_with_leases = vec![];
@@ -955,6 +965,13 @@ mod tests {
                 .unwrap();
         }
 
+        // The old `LIKE 'test_key%'` predicate also matched this key.
+        let res = pg_election
+            .put_value_with_lease("test-key_0", &value, candidate_lease_ttl)
+            .await
+            .unwrap();
+        assert!(res);
+
         let key_prefix = "test_key".to_string();
         let (res, _) = pg_election
             .get_value_with_lease_by_prefix(&key_prefix)
```

**File**: `src/common/meta/src/kv_backend/rds.rs` (modified, +103/-0)
```diff
@@ -21,6 +21,7 @@ use std::time::Duration;
 
 use backon::{BackoffBuilder, ExponentialBuilder};
 use common_telemetry::{debug, info};
+use strum::AsRefStr;
 
 use crate::error::{Error, RdsTransactionRetryFailedSnafu, Result, UnexpectedSnafu};
 use crate::kv_backend::txn::{
@@ -55,6 +56,84 @@ pub use mysql::MySqlStore;
 
 const RDS_STORE_TXN_RETRY_COUNT: usize = 3;
 
+const EMPTY: &[u8] = &[0];
+
+/// Type of range template.
+#[derive(Debug, Clone, Copy, AsRefStr)]
+enum RangeTemplateType {
+    Point,
+    Range,
+    Full,
+    LeftBounded,
+    // Kept distinct for metrics; the SQL uses the same byte bounds as Range.
+    Prefix,
+}
+
+impl RangeTemplateType {
+    /// Builds the parameters using the bounds defined by [RangeRequest].
+    fn build_params(&self, key: Vec<u8>, range_end: Vec<u8>) -> Vec<Vec<u8>> {
+        match self {
+            RangeTemplateType::Point | RangeTemplateType::LeftBounded => vec![key],
+            RangeTemplateType::Range | RangeTemplateType::Prefix => vec![key, range_end],
+            RangeTemplateType::Full => vec![],
+        }
+    }
+}
+
+/// Templates for range request.
+#[derive(Debug, Clone)]
+struct RangeTemplate {
+    point: String,
+    range: String,
+    full: String,
+    left_bounded: String,
+}
+
+impl RangeTemplate {
+    /// Gets the template for the given type.
+    fn get(&self, typ: RangeTemplateType) -> &str {
+        match typ {
+            RangeTemplateType::Point => &self.point,
+            RangeTemplateType::Range | RangeTemplateType::Prefix => &self.range,
+            RangeTemplateType::Full => &self.full,
+            RangeTemplateType::LeftBounded => &self.left_bounded,
+        }
+    }
+
+    /// Adds limit to the template.
+    fn with_limit(template: &str, limit: i64) -> String {
+        if limit == 0 {
+            return format!("{};", template);
+        }
+        format!("{} LIMIT {};", template, limit)
+    }
+}
+
+fn is_prefix_range(start: &[u8], end: &[u8]) -> bool {
+    match (start.split_last(), end.split_last()) {
+        (Some((start_last, start_prefix)), Some((end_last, end_prefix))) => {
+            start_last.checked_add(1) == Some(*end_last) && start_prefix == end_prefix
+        }
+        _ => false,
+    }
+}
+
+/// Determine the template type for range request.
+fn range_template(key: &[u8], range_end: &[u8]) -> RangeTemplateType {
+    match (key, range_end) {
+        (_, &[]) => RangeTemplateType::Point,
+        (EMPTY, EMPTY) => RangeTemplateType::Full,
+        (_, EMPTY) => RangeTemplateType::LeftBounded,
+        (start, end) => {
+            if is_prefix_range(start, end) {
+                RangeTemplateType::Prefix
+            } else {
+                RangeTemplateType::Range
+            }
+        }
+    }
+}
+
 /// Maximum keys or key-value pairs per statement, read once on first use.
 /// `GREPTIME_RDS_BATCH_SIZE` accepts 1..=65_535; other values use 65_535.
 /// Each backend additionally caps writes by its bind-parameter limit.
@@ -692,4 +771,28 @@ mod tests {
             assert_eq!(parse_batch_size(value), expected, "{value:?}");
         }
     }
+
+    #[test]
+    fn test_range_bounds_preserve_metric_labels() {
+        let cases: &[(&[u8], &[u8], &str)] = &[
+            (b"key", b"", "Point"),
+            (b"\0", b"\0", "Full"),
+            (b"key", b"\0", "LeftBounded"),
+            (b"", b"\0", "LeftBounded"),
+            (b"\xff\xff", b"\0", "LeftBounded"),
+            (b"prefix/", b"prefix0", "Prefix"),
+            (b"a", b"z", "Range"),
+            (b"a\xff", b"b", "Range"),
+            // A last byte of 0xff must not wrap to zero for reversed bounds.
+            (b"a\xff", b"a\0", "Range"),
+        ];
+
+        for &(key, range_end, expected) in cases {
+            assert_eq!(
+                range_template(key, range_end).as_ref(),
+                expected,
+                "key={key:?}, range_end={range_end:?}"
+            );
+        }
+    }
 }
```

**File**: `src/common/meta/src/kv_backend/rds/mysql.rs` (modified, +14/-98)
```diff
@@ -22,7 +22,6 @@ use snafu::{OptionExt, ResultExt};
 use sqlx::mysql::MySqlRow;
 use sqlx::pool::Pool;
 use sqlx::{AssertSqlSafe, MySql, MySqlPool, Row, Transaction as MySqlTransaction};
-use strum::AsRefStr;
 
 use crate::error::{
     CreateMySqlPoolSnafu, MySqlExecutionSnafu, MySqlTransactionSnafu, Result, UnexpectedSnafu,
@@ -31,8 +30,8 @@ use crate::kv_backend::ClosableKvBackendRef;
 use crate::kv_backend::rds::{
     Executor, ExecutorFactory, ExecutorImpl, KvQueryExecutor, RDS_BATCH_SIZE,
     RDS_STORE_OP_BATCH_DELETE, RDS_STORE_OP_BATCH_GET, RDS_STORE_OP_BATCH_PUT,
-    RDS_STORE_OP_RANGE_DELETE, RDS_STORE_OP_RANGE_QUERY, RDS_STORE_TXN_RETRY_COUNT, RdsStore,
-    Transaction, ensure_rustls_crypto_provider_installed,
+    RDS_STORE_OP_RANGE_DELETE, RDS_STORE_OP_RANGE_QUERY, RDS_STORE_TXN_RETRY_COUNT, RangeTemplate,
+    RdsStore, Transaction, ensure_rustls_crypto_provider_installed, range_template,
 };
 use crate::rpc::KeyValue;
 use crate::rpc::store::{
@@ -69,95 +68,6 @@ fn key_value_from_row(row: MySqlRow) -> KeyValue {
     }
 }
 
-const EMPTY: &[u8] = &[0];
-
-/// Type of range template.
-#[derive(Debug, Clone, Copy, AsRefStr)]
-enum RangeTemplateType {
-    Point,
-    Range,
-    Full,
-    LeftBounded,
-    Prefix,
-}
-
-/// Builds params for the given range template type.
-impl RangeTemplateType {
-    /// Builds the parameters for the given range template type.
-    /// You can check out the conventions at [RangeRequest]
-    fn build_params(&self, mut key: Vec<u8>, range_end: Vec<u8>) -> Vec<Vec<u8>> {
-        match self {
-            RangeTemplateType::Point => vec![key],
-            RangeTemplateType::Range => vec![key, range_end],
-            RangeTemplateType::Full => vec![],
-            RangeTemplateType::LeftBounded => vec![key],
-            RangeTemplateType::Prefix => {
-                key.push(b'%');
-                vec![key]
-            }
-        }
-    }
-}
-
-/// Templates for range request.
-#[derive(Debug, Clone)]
-struct RangeTemplate {
-    point: String,
-    range: String,
-    full: String,
-    left_bounded: String,
-    prefix: String,
-}
-
-impl RangeTemplate {
-    /// Gets the template for the given type.
-    fn get(&self, typ: RangeTemplateType) -> &str {
-        match typ {
-            RangeTemplateType::Point => &self.point,
-            RangeTemplateType::Range => &self.range,
-            RangeTemplateType::Full => &self.full,
-            RangeTemplateType::LeftBounded => &self.left_bounded,
-            RangeTemplateType::Prefix => &self.prefix,
-        }
-    }
-
-    /// Adds limit to the template.
-    fn with_limit(template: &str, limit: i64) -> String {
-        if limit == 0 {
-            return format!("{};", template);
-        }
-        format!("{} LIMIT {};", template, limit)
-    }
-}
-
-fn is_prefix_range(start: &[u8], end: &[u8]) -> bool {
-    if start.len() != end.len() {
-        return false;
-    }
-    let l = start.len();
-    let same_prefix = start[0..l - 1] == end[0..l - 1];
-    if let (Some(rhs), Some(lhs)) = (start.last(), end.last()) {
-        return same_prefix && (*rhs + 1) == *lhs;
-    }
-    false
-}
-
-/// Determine the template type for range request.
-fn range_template(key: &[u8], range_end: &[u8]) -> RangeTemplateType {
-    match (key, range_end) {
-        (_, &[]) => RangeTemplateType::Point,
-        (EMPTY, EMPTY) => RangeTemplateType::Full,
-        (_, EMPTY) => RangeTemplateType::LeftBounded,
-        (start, end) => {
-            if is_prefix_range(start, end) {
-                RangeTemplateType::Prefix
-            } else {
-                RangeTemplateType::Range
-            }
-        }
-    }
-}
-
 /// Generate in placeholders for MySQL.
 fn mysql_generate_in_placeholders(from: usize, to: usize) -> Vec<String> {
     (from..=to).map(|_| "?".to_string()).collect()
@@ -193,14 +103,12 @@ impl<'a> MySqlTemplateFactory<'a> {
                 range: format!("SELECT k, v FROM `{table_name}` WHERE k >= ? AND k < ? ORDER BY k"),
                 full: format!("SELECT k, v FROM `{table_name}` ORDER BY k"),
                 left_bounded: format!("SELECT k, v FROM `{table_name}` WHERE k >= ? ORDER BY k"),
-                prefix: format!("SELECT k, v FROM `{table_name}` WHERE k LIKE ? ORDER BY k"),
             },
             delete_template: RangeTemplate {
                 point: format!("DELETE FROM `{table_name}` WHERE k = ?;"),
                 range: format!("DELETE FROM `{table_name}` WHERE k >= ? AND k < ?;"),
                 full: format!("DELETE FROM `{table_name}`"),
                 left_bounded: format!("DELETE FROM `{table_name}` WHERE k >= ?;"),
-                prefix: format!("DELETE FROM `{table_name}` WHERE k LIKE ?;"),
             },
         }
     }
@@ -796,10 +704,11 @@ mod tests {
         prepare_kv_with_prefix, test_kv_batch_delete_with_prefix,
         test_kv_batch_get_concurrent_updates, test_kv_batch_get_with_prefix,
         test_kv_compare_and_put_with_prefix, test_
```

**File**: `src/common/meta/src/kv_backend/rds/postgres.rs` (modified, +14/-98)
```diff
@@ -27,7 +27,6 @@ use rustls::server::ParsedCertificate;
 use rustls::{DigitallySignedStruct, Error as TlsError, SignatureScheme};
 use rustls_pemfile::{certs, private_key};
 use snafu::ResultExt;
-use strum::AsRefStr;
 use tokio_postgres::types::ToSql;
 use tokio_postgres::{IsolationLevel, NoTls, Row};
 use tokio_postgres_rustls::MakeRustlsConnect;
@@ -40,8 +39,8 @@ use crate::kv_backend::ClosableKvBackendRef;
 use crate::kv_backend::rds::{
     Executor, ExecutorFactory, ExecutorImpl, KvQueryExecutor, RDS_BATCH_SIZE,
     RDS_STORE_OP_BATCH_DELETE, RDS_STORE_OP_BATCH_GET, RDS_STORE_OP_BATCH_PUT,
-    RDS_STORE_OP_RANGE_DELETE, RDS_STORE_OP_RANGE_QUERY, RDS_STORE_TXN_RETRY_COUNT, RdsStore,
-    Transaction, ensure_rustls_crypto_provider_installed,
+    RDS_STORE_OP_RANGE_DELETE, RDS_STORE_OP_RANGE_QUERY, RDS_STORE_TXN_RETRY_COUNT, RangeTemplate,
+    RdsStore, Transaction, ensure_rustls_crypto_provider_installed, range_template,
 };
 use crate::rpc::KeyValue;
 use crate::rpc::store::{
@@ -99,95 +98,6 @@ fn key_value_from_row(r: Row) -> KeyValue {
     }
 }
 
-const EMPTY: &[u8] = &[0];
-
-/// Type of range template.
-#[derive(Debug, Clone, Copy, AsRefStr)]
-enum RangeTemplateType {
-    Point,
-    Range,
-    Full,
-    LeftBounded,
-    Prefix,
-}
-
-/// Builds params for the given range template type.
-impl RangeTemplateType {
-    /// Builds the parameters for the given range template type.
-    /// You can check out the conventions at [RangeRequest]
-    fn build_params(&self, mut key: Vec<u8>, range_end: Vec<u8>) -> Vec<Vec<u8>> {
-        match self {
-            RangeTemplateType::Point => vec![key],
-            RangeTemplateType::Range => vec![key, range_end],
-            RangeTemplateType::Full => vec![],
-            RangeTemplateType::LeftBounded => vec![key],
-            RangeTemplateType::Prefix => {
-                key.push(b'%');
-                vec![key]
-            }
-        }
-    }
-}
-
-/// Templates for range request.
-#[derive(Debug, Clone)]
-struct RangeTemplate {
-    point: String,
-    range: String,
-    full: String,
-    left_bounded: String,
-    prefix: String,
-}
-
-impl RangeTemplate {
-    /// Gets the template for the given type.
-    fn get(&self, typ: RangeTemplateType) -> &str {
-        match typ {
-            RangeTemplateType::Point => &self.point,
-            RangeTemplateType::Range => &self.range,
-            RangeTemplateType::Full => &self.full,
-            RangeTemplateType::LeftBounded => &self.left_bounded,
-            RangeTemplateType::Prefix => &self.prefix,
-        }
-    }
-
-    /// Adds limit to the template.
-    fn with_limit(template: &str, limit: i64) -> String {
-        if limit == 0 {
-            return format!("{};", template);
-        }
-        format!("{} LIMIT {};", template, limit)
-    }
-}
-
-fn is_prefix_range(start: &[u8], end: &[u8]) -> bool {
-    if start.len() != end.len() {
-        return false;
-    }
-    let l = start.len();
-    let same_prefix = start[0..l - 1] == end[0..l - 1];
-    if let (Some(rhs), Some(lhs)) = (start.last(), end.last()) {
-        return same_prefix && (*rhs + 1) == *lhs;
-    }
-    false
-}
-
-/// Determine the template type for range request.
-fn range_template(key: &[u8], range_end: &[u8]) -> RangeTemplateType {
-    match (key, range_end) {
-        (_, &[]) => RangeTemplateType::Point,
-        (EMPTY, EMPTY) => RangeTemplateType::Full,
-        (_, EMPTY) => RangeTemplateType::LeftBounded,
-        (start, end) => {
-            if is_prefix_range(start, end) {
-                RangeTemplateType::Prefix
-            } else {
-                RangeTemplateType::Range
-            }
-        }
-    }
-}
-
 /// Generate in placeholders for PostgreSQL.
 fn pg_generate_in_placeholders(from: usize, to: usize) -> Vec<String> {
     (from..=to).map(|i| format!("${}", i)).collect()
@@ -225,14 +135,12 @@ impl<'a> PgSqlTemplateFactory<'a> {
                 ),
                 full: format!("SELECT k, v FROM {table_ident} ORDER BY k"),
                 left_bounded: format!("SELECT k, v FROM {table_ident} WHERE k >= $1 ORDER BY k"),
-                prefix: format!("SELECT k, v FROM {table_ident} WHERE k LIKE $1 ORDER BY k"),
             },
             delete_template: RangeTemplate {
                 point: format!("DELETE FROM {table_ident} WHERE k = $1 RETURNING k,v;"),
                 range: format!("DELETE FROM {table_ident} WHERE k >= $1 AND k < $2 RETURNING k,v;"),
                 full: format!("DELETE FROM {table_ident} RETURNING k,v"),
                 left_bounded: format!("DELETE FROM {table_ident} WHERE k >= $1 RETURNING k,v;"),
-                prefix: format!("DELETE FROM {table_ident} WHERE k LIKE $1 RETURNING k,v;"),
             },
         }
     }
@@ -1030,10 +938,11 @@ mod tests {
         prepare_kv_with_prefix, test_kv_batch_delete_with_prefix,
         test_kv_batch_get_concurrent_updates, test_kv_batch_get_with_prefix,
         test_kv_compare_and_put_with_prefi
```

**File**: `src/common/meta/src/kv_backend/test.rs` (modified, +60/-0)
```diff
@@ -180,6 +180,26 @@ pub async fn test_simple_kv_range(kvbackend: &impl KvBackend) {
         let full_query = RangeRequest::new().with_range(vec![0], vec![0]);
         let response = kvbackend.range(full_query).await.unwrap();
         assert_eq!(response.kvs.len(), 4);
+
+        let empty_prefix = RangeRequest::new().with_prefix(b"".as_slice());
+        assert_eq!(kvbackend.range(empty_prefix).await.unwrap(), response);
+    }
+    {
+        // A prefix made entirely of 0xff bytes has no finite upper bound.
+        let prefixed_key = b"\xff\xffsuffix";
+        kvbackend
+            .put(
+                PutRequest::new()
+                    .with_key(prefixed_key.as_slice())
+                    .with_value("value"),
+            )
+            .await
+            .unwrap();
+        let prefix_query = RangeRequest::new().with_prefix(b"\xff\xff".as_slice());
+        let response = kvbackend.range(prefix_query).await.unwrap();
+        assert_eq!(response.kvs.len(), 1);
+        assert_eq!(response.kvs[0].key(), prefixed_key);
+        kvbackend.delete(prefixed_key, false).await.unwrap();
     }
     {
         let point_query = RangeRequest::new().with_range(b"key11".to_vec(), vec![]);
@@ -279,6 +299,46 @@ pub async fn test_kv_range_with_prefix(kv_backend: &impl KvBackend, prefix: Vec<
     assert_eq!(b"val1", resp.kvs[0].value());
 }
 
+#[cfg(all(test, any(feature = "pg_kvbackend", feature = "mysql_kvbackend")))]
+pub(crate) async fn test_kv_prefix_treats_wildcard_bytes_literally(kv_backend: &impl KvBackend) {
+    let prefix = b"source_%\\/";
+    let matching_key = b"source_%\\/value";
+    // Interpreting the prefix as LIKE syntax would also match this key.
+    let other_key = b"sourceX/value";
+    let upper_bound_key = b"source_%\\0";
+    for key in [matching_key.as_slice(), other_key, upper_bound_key] {
+        kv_backend
+            .put(PutRequest::new().with_key(key).with_value("value"))
+            .await
+            .unwrap();
+    }
+
+    let read = kv_backend
+        .range(RangeRequest::new().with_prefix(prefix.as_slice()))
+        .await
+        .unwrap();
+    assert_eq!(read.kvs.len(), 1);
+    assert_eq!(read.kvs[0].key(), matching_key);
+
+    let deleted = kv_backend
+        .delete_range(
+            DeleteRangeRequest::new()
+                .with_prefix(prefix.as_slice())
+                .with_prev_kv(),
+        )
+        .await
+        .unwrap();
+    assert_eq!(deleted.deleted, 1);
+    assert_eq!(deleted.prev_kvs, read.kvs);
+    assert!(kv_backend.get(matching_key).await.unwrap().is_none());
+    for key in [other_key.as_slice(), upper_bound_key] {
+        assert!(
+            kv_backend.delete(key, true).await.unwrap().is_some(),
+            "prefix delete removed {key:?}"
+        );
+    }
+}
+
 pub async fn test_kv_range_2(kv_backend: &impl KvBackend) {
     test_kv_range_2_with_prefix(kv_backend, vec![]).await;
 }
```

---

### Incident Patch 3: `deab0f15` (2026-12-09)
**Commit Message**: test: build expected expressions with the stored column name (#11005)

* test: build expected expressions with the stored column name

Three tests built their expected expressions with col(<schema name>), which
re-parses the name as an unquoted SQL identifier. Every fixture used lowercase
columns, where the two constructors agree, so the tests could not discriminate
correct name handling from the second normalisation the production code was
just fixed for. Use ident() instead, and add a mixed-case dotted column (Tag.X)
to each so the assertion fails if the name is folded or split.

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* test(flow): cover a dotted time index in the filter generator

The Tag.X case in time_window.rs built its own predicate, so a generator that
folded the name would still pass it. Drive the production generator in state.rs
instead and assert the reference is exactly Tag.X with no relation qualifier;
with col() it degrades to a qualified reference whose name is only x.

Signed-off-by: discord9 <[REDACTED_EMAIL]>

* test: drop unreachable cases and move the dotted time index to its unit

- ssts.rs: inspect_request only sees the fixed, all-lowercase inspection sch

**File**: `src/catalog/src/system_schema/information_schema/ssts.rs` (modified, +2/-2)
```diff
@@ -289,7 +289,7 @@ mod tests {
     fn test_inspect_request_keeps_unsafe_filters_on_frontend() {
         use datafusion::arrow::datatypes::{DataType, TimeUnit};
         use datafusion::logical_expr::expr::Cast;
-        use datafusion::logical_expr::{Expr, col, lit};
+        use datafusion::logical_expr::{Expr, col, ident, lit};
 
         for (kind, schema) in [
             (
@@ -303,7 +303,7 @@ mod tests {
                 PuffinIndexMetaEntry::schema(),
             ),
         ] {
-            let safe = col(&schema.column_schemas()[0].name).is_not_null();
+            let safe = ident(&schema.column_schemas()[0].name).is_not_null();
             let scan = ScanRequest {
                 projection: Some(vec![0]),
                 filters: vec![safe.clone()],
```

**File**: `src/flow/src/batching_mode/state.rs` (modified, +29/-0)
```diff
@@ -1176,6 +1176,35 @@ mod test {
                 .map(|e| unparser.expr_to_sql(e).unwrap().to_string());
             assert_eq!(expected_filter_expr, to_sql.as_deref());
         }
+
+        // `col()` would parse `Tag.X` into the qualified column `tag."x"`.
+        let mut dirty = DirtyTimeWindows::default();
+        dirty.add_window(Timestamp::new_second(0), Some(Timestamp::new_second(300)));
+        let filter_expr = dirty
+            .gen_filter_exprs(
+                "Tag.X",
+                None,
+                chrono::Duration::seconds(5 * 60),
+                dirty.max_filter_num_per_query,
+                0,
+                None,
+            )
+            .unwrap()
+            .unwrap()
+            .expr;
+
+        let mut columns = std::collections::HashSet::new();
+        datafusion_expr::utils::expr_to_columns(&filter_expr, &mut columns).unwrap();
+        let columns = columns.into_iter().collect::<Vec<_>>();
+        assert_eq!(1, columns.len(), "{columns:?}");
+        assert_eq!("Tag.X", columns[0].name);
+        assert_eq!(None, columns[0].relation);
+
+        let unparser = datafusion::sql::unparser::Unparser::default();
+        assert_eq!(
+            r#"(("Tag.X" >= CAST('1970-01-01 00:00:00' AS TIMESTAMP)) AND ("Tag.X" < CAST('1970-01-01 00:05:00' AS TIMESTAMP)))"#,
+            unparser.expr_to_sql(&filter_expr).unwrap().to_string()
+        );
     }
 
     #[test]
```

**File**: `src/flow/src/batching_mode/time_window.rs` (modified, +62/-3)
```diff
@@ -844,10 +844,59 @@ mod test {
 
     #[tokio::test]
     async fn test_plan_time_window_lower_bound() {
-        use datafusion_expr::{col, lit};
+        use common_catalog::consts::{DEFAULT_CATALOG_NAME, DEFAULT_SCHEMA_NAME};
+        use common_recordbatch::RecordBatch;
+        use datafusion_expr::{ident, lit};
+        use datatypes::prelude::ConcreteDataType;
+        use datatypes::schema::{ColumnSchema, Schema};
+        use table::test_util::MemTable;
+
         let query_engine = create_test_query_engine();
         let ctx = QueryContext::arc();
 
+        // `col()` would re-parse `Tag.X` as the qualified column `tag."x"`.
+        query_engine
+            .engine_state()
+            .catalog_manager()
+            .as_any()
+            .downcast_ref::<catalog::memory::MemoryCatalogManager>()
+            .unwrap()
+            .register_table_sync(catalog::RegisterTableRequest {
+                catalog: DEFAULT_CATALOG_NAME.to_string(),
+                schema: DEFAULT_SCHEMA_NAME.to_string(),
+                table_name: "quoted_ts".to_string(),
+                table_id: 4099,
+                table: {
+                    let columns: Vec<datatypes::vectors::VectorRef> = vec![
+                        Arc::new(datatypes::vectors::UInt32Vector::from_vec(vec![1, 2, 3])),
+                        Arc::new(datatypes::vectors::TimestampMillisecondVector::from_vec(
+                            vec![1, 2, 3],
+                        )),
+                    ];
+                    MemTable::table(
+                        "quoted_ts",
+                        RecordBatch::new(
+                            Arc::new(Schema::new(vec![
+                                ColumnSchema::new(
+                                    "number",
+                                    ConcreteDataType::uint32_datatype(),
+                                    false,
+                                ),
+                                ColumnSchema::new(
+                                    "Tag.X",
+                                    ConcreteDataType::timestamp_millisecond_datatype(),
+                                    false,
+                                )
+                                .with_time_index(true),
+                            ])),
+                            columns,
+                        )
+                        .unwrap(),
+                    )
+                },
+            })
+            .unwrap();
+
         let testcases = [
             // same alias is not same column
             (
@@ -999,6 +1048,16 @@ mod test {
                 ),
                 "SELECT sum(cte.number), cte.number, date_bin('5 minutes', cte.ts) AS time_window, cte.bucket_name FROM (SELECT numbers_with_ts.number, numbers_with_ts.ts, CASE WHEN (numbers_with_ts.number < 5) THEN 'bucket_0_5' WHEN (numbers_with_ts.number >= 5) THEN 'bucket_5_inf' END AS bucket_name FROM numbers_with_ts WHERE ((ts >= CAST('1970-01-01 00:00:00' AS TIMESTAMP)) AND (ts <= CAST('1970-01-01 00:05:00' AS TIMESTAMP)))) AS cte GROUP BY cte.number, date_bin('5 minutes', cte.ts), cte.bucket_name",
             ),
+            (
+                r#"SELECT date_bin('5 minutes', "Tag.X") AS time_window FROM quoted_ts GROUP BY time_window;"#,
+                Timestamp::new(23, TimeUnit::Millisecond),
+                (
+                    "Tag.X".to_string(),
+                    Some(Timestamp::new(0, TimeUnit::Millisecond)),
+                    Some(Timestamp::new(300000, TimeUnit::Millisecond)),
+                ),
+                r#"SELECT date_bin('5 minutes', quoted_ts."Tag.X") AS time_window FROM quoted_ts WHERE (("Tag.X" >= CAST('1970-01-01 00:00:00' AS TIMESTAMP)) AND ("Tag.X" <= CAST('1970-01-01 00:05:00' AS TIMESTAMP))) GROUP BY date_bin('5 minutes', quoted_ts."Tag.X")"#,
+            ),
         ];
 
         for (sql, current, expected, expected_unparsed) in testcases {
@@ -1024,9 +1083,9 @@ mod test {
                 };
                 let lower = to_df_literal(lower);
                 let upper = to_df_literal(upper.unwrap());
-                let expr = col(&col_name)
+                let expr = ident(&col_name)
                     .gt_eq(lit(lower))
-                    .and(col(&col_name).lt_eq(lit(upper)));
+                    .and(ident(&col_name).lt_eq(lit(upper)));
                 let mut add_filter = AddFilterRewriter::new(expr);
                 let plan = plan.rewrite(&mut add_filter).unwrap().data;
                 df_plan_to_sql(&plan).unwrap()
```

**File**: `src/mito2/src/read/range_cache.rs` (modified, +12/-1)
```diff
@@ -472,7 +472,7 @@ mod tests {
     use common_time::timestamp::TimeUnit;
     use datafusion::physical_plan::metrics::ExecutionPlanMetricsSet;
     use datafusion_common::ScalarValue;
-    use datafusion_expr::{Between, Expr, col, lit};
+    use datafusion_expr::{Between, Expr, col, ident, lit};
     use smallvec::smallvec;
     use store_api::storage::{FileId, RegionId};
 
@@ -1144,6 +1144,17 @@ mod tests {
         }
     }
 
+    #[test]
+    fn test_implied_time_range_dotted_mixed_case_column() {
+        // `col()` would split `Tag.X` into the qualified column `tag."x"`.
+        let expr = ident("Tag.X").gt_eq(ts_lit(1000));
+
+        assert_eq!(
+            Some(TimestampRange::from_start(ms_ts(1000))),
+            implied_time_range_from_exprs("Tag.X", TimeUnit::Millisecond, &[&expr])
+        );
+    }
+
     #[test]
     fn test_selector_after_merge_changes_fingerprint() {
         let ordinary = test_scan_fingerprint(
```

**File**: `src/mito2/src/read/series_scan/prepared/tests.rs` (modified, +3/-3)
```diff
@@ -21,7 +21,7 @@ use api::v1::region::build_index_request;
 use api::v1::value::ValueData;
 use api::v1::{ColumnDataType, ColumnSchema, Rows};
 use datafusion::physical_plan::metrics::ExecutionPlanMetricsSet;
-use datafusion_expr::{col, lit};
+use datafusion_expr::{col, ident, lit};
 use datatypes::prelude::ConcreteDataType;
 use datatypes::series::SeriesOrdering;
 use datatypes::series::raw::RawSeriesChunk;
@@ -829,7 +829,7 @@ async fn raw_merge_requires_scan_range_to_satisfy_residuals() {
     let (_env, engine, region) = fixture().await;
     build(&engine, &region).await;
     let metadata = region.version().metadata.clone();
-    let time = col(&metadata.time_index_column().column_schema.name);
+    let time = ident(&metadata.time_index_column().column_schema.name);
     let range_start = Timestamp::new_millisecond(1000);
     let range_end = Timestamp::new_millisecond(3000);
     let timestamp = |value| lit(ScalarValue::TimestampMillisecond(Some(value), None));
@@ -840,7 +840,7 @@ async fn raw_merge_requires_scan_range_to_satisfy_residuals() {
         .iter()
         .find(|column| column.semantic_type == api::v1::SemanticType::Field)
         .unwrap();
-    let field_filter = col(&field.column_schema.name).gt(lit(0.0f64));
+    let field_filter = ident(&field.column_schema.name).gt(lit(0.0f64));
     for (scan_start, residuals, covered) in [
         (
             range_start,
```

#### Recent Merged Pull Requests:
- **PR #11074** (2026-12-09): test(mito2): run the stale manifest commit test against a second leader (@fengjiachun)
- **PR #11070** (2026-12-09): test(sqlness): cover sketch DDL rejection in the default build (@WenyXu)
- **PR #11068** (2026-12-09): fix(meta): use byte ranges for RDS key prefixes (@v0y4g3r)
- **PR #11065** (2026-12-09): test(promql): share the native integration setup and drop a subsumed prefix test (@killme2008)
- **PR #11063** (2026-12-09): fix(mito2): drop a catchup whose caller gave up before it makes the region writable (@fengjiachun)
- **PR #11056** (2026-12-09): fix(query): reject invalid PromQL lookback values, default non-positive ones like Prometheus (@boaz2026)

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

## X. compare stored names exactly when altering or selecting objects

**RULE**:
When implementing operations in `src/cli/src/data.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GreptimeTeam/greptimedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cc28e3a2`: compare stored names exactly when altering or selecting objects. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/cli/src/data.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use common_telemetry::warn;

use crate::error::{Result, SchemaNotFoundSnafu};

/// Resolves a user-requested schema name against the names the target stores.
///
/// An exact stored name wins silently. Otherwise a *unique* case-insensitive
/// match is accepted for compatibility with the pre-exact CLI and returned with
/// the warning to log, which names both spellings. Several such matches are
/// ambiguous: they are returned as candidates for the caller's "not found"
/// error, so no work starts on a guess. `legacy_equal` is the comparator the
/// calling surface used before schema names became exact.
pub(crate) fn resolve_requested_schema<'a, F>(
    schema: &str,
    available: &'a [String],
    legacy_equal: F,
) -> std::result::Result<(&'a String, Option<String>), Vec<String>>
where
    F: Fn(&str, &str) -> bool,
{
    if let Some(name) = available.iter().find(|name| name.as_str() == schema) {
        return Ok((name, None));
    }

    let mut legacy_matches = available
        .iter()
        .filter(|name| legacy_equal(name.as_str(), schema));
    let Some(name) = legacy_matches.next() else {
        return Err(Vec::new());
    };
    let mut candidates = vec![name.clone()
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use crate::error::Result;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cc28e3a2` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
