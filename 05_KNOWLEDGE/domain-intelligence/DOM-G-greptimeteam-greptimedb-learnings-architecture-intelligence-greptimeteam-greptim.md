# Domain G — Architecture Intelligence: Architecture Intelligence: greptimeteam-greptimedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "greptimeteam-greptimedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T12:18:13.380Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-greptimeteam-greptimedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [greptimeteam-greptimedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T12:18:13.380Z`  
> **Learning ID**: `LEARN-EVO-greptimeteam-greptimedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from greptimeteam-greptimedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/greptimeteam-greptimedb-learnings.md`  
> **Source**: github ([https://github.com/GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb))  
> **Source Version**: `3b934e74`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-27T12:13:15.529Z  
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
> **Harvest Timestamp**: 2026-12-27T12:13:15.523Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GreptimeTeam/greptimedb`
- **Description**: The open-source observability database. One columnar engine for metrics, logs, and traces, on object storage.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6925 stars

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
- **Issue #11689** (2026-12-27): **fix(query): apply an inner ORDER BY .. LIMIT across all partitions [Backport release/v1.4]**
  *Symptoms*: Backport of #11683 to release/v1.4.  --- Original PR: #11683 Merged by: @killme2008

- **Issue #11688** (2026-12-27): **perf(mito2): pick last rows before the merge when no file deletes them [Backport release/v1.4]**
  *Symptoms*: Backport of #11680 to release/v1.4.  --- Original PR: #11680 Merged by: @killme2008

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

### Incident Patch 1: `7a13e484` (2026-12-27)
**Commit Message**: fix(meta): fix COMMENT ON recovery, reconciliation rescans and DDL panics (#11589)

* fix(meta): reload metadata when COMMENT ON resumes after recovery

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(meta): reject alter database tasks without a kind

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(meta): reject DropLogicalTables tasks instead of panicking

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(meta): keep the retry hint of PostgreSQL pool errors

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(meta): accept replayed flow metadata writes

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(meta): update table info after reconciling regions to the latest columns

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(meta): rescan after scan errors in database and catalog reconciliation

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* test(meta): keep a table pending when the database scan fails

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(meta): keep column comments set by COMMENT ON when reconciling table info

COMMENT ON COLUMN updates only the table info, so a region may still
carry an older comment. Take the comment from th

**File**: `src/common/meta/src/ddl/alter_database.rs` (modified, +26/-6)
```diff
@@ -19,15 +19,15 @@ use common_procedure::{
 };
 use common_telemetry::tracing::info;
 use serde::{Deserialize, Serialize};
-use snafu::{ResultExt, ensure};
+use snafu::{OptionExt, ResultExt, ensure};
 use store_api::mito_engine_options::{TWCS_ACTIVE_WINDOW_TRIGGER_FILE_NUM, TWCS_TRIGGER_FILE_NUM};
 use strum::AsRefStr;
 
 use crate::cache_invalidator::Context;
 use crate::ddl::DdlContext;
 use crate::ddl::event::database::{ALTER_DATABASE_EVENT_TYPE, DatabaseDdlEvent};
 use crate::ddl::utils::map_to_procedure_error;
-use crate::error::{Result, SchemaNotFoundSnafu};
+use crate::error::{InvalidProtoMsgSnafu, Result, SchemaNotFoundSnafu};
 use crate::instruction::CacheIdent;
 use crate::key::DeserializedValueWithBytes;
 use crate::key::schema_name::{
@@ -243,7 +243,11 @@ impl AlterDatabaseData {
     pub fn new(task: AlterDatabaseTask) -> Result<Self> {
         Ok(Self {
             state: AlterDatabaseState::Prepare,
-            kind: AlterDatabaseKind::try_from(task.alter_expr.kind.unwrap())?,
+            kind: AlterDatabaseKind::try_from(task.alter_expr.kind.context(
+                InvalidProtoMsgSnafu {
+                    err_msg: "missing alter database kind",
+                },
+            )?)?,
             catalog_name: task.alter_expr.catalog_name,
             schema_name: task.alter_expr.schema_name,
             schema_value: None,
@@ -267,13 +271,29 @@ mod tests {
         TWCS_ACTIVE_WINDOW_TRIGGER_FILE_NUM, TWCS_TRIGGER_FILE_NUM,
     };
 
-    use crate::ddl::alter_database::build_new_schema_value;
+    use api::v1::AlterDatabaseExpr;
+
+    use crate::ddl::alter_database::{AlterDatabaseData, build_new_schema_value};
+    use crate::error::Error;
     use crate::key::schema_name::SchemaNameValue;
     use crate::rpc::ddl::{
-        AlterDatabaseKind, SetDatabaseOption, SetDatabaseOptions, UnsetDatabaseOption,
-        UnsetDatabaseOptions,
+        AlterDatabaseKind, AlterDatabaseTask, SetDatabaseOption, SetDatabaseOptions,
+        UnsetDatabaseOption, UnsetDatabaseOptions,
     };
 
+    #[test]
+    fn test_alter_database_task_without_kind_is_rejected() {
+        let task = AlterDatabaseTask {
+            alter_expr: AlterDatabaseExpr {
+                catalog_name: "greptime".to_string(),
+                schema_name: "public".to_string(),
+                kind: None,
+            },
+        };
+        let err = AlterDatabaseData::new(task).unwrap_err();
+        assert!(matches!(err, Error::InvalidProtoMsg { .. }), "{err:?}");
+    }
+
     #[test]
     fn test_build_new_schema_value() {
         let set_ttl = AlterDatabaseKind::SetDatabaseOptions(SetDatabaseOptions(vec![
```

**File**: `src/common/meta/src/ddl/comment_on.rs` (modified, +63/-43)
```diff
@@ -32,7 +32,9 @@ use table::table_name::TableName;
 use crate::cache_invalidator::Context;
 use crate::ddl::DdlContext;
 use crate::ddl::utils::map_to_procedure_error;
-use crate::error::{ColumnNotFoundSnafu, FlowNotFoundSnafu, Result, TableNotFoundSnafu};
+use crate::error::{
+    ColumnNotFoundSnafu, FlowNotFoundSnafu, InvalidProtoMsgSnafu, Result, TableNotFoundSnafu,
+};
 use crate::instruction::CacheIdent;
 use crate::key::flow::flow_info::{FlowInfoKey, FlowInfoValue};
 use crate::key::table_info::{TableInfoKey, TableInfoValue};
@@ -130,23 +132,17 @@ impl CommentOnProcedure {
                 .table_id()
         };
 
-        let table_info = self
-            .context
-            .table_metadata_manager
-            .table_info_manager()
-            .get(table_id)
-            .await?
-            .with_context(|| TableNotFoundSnafu {
-                table_name: format_full_table_name(
-                    &self.data.catalog_name,
-                    &self.data.schema_name,
-                    &self.data.object_name,
-                ),
-            })?;
+        let table_info = self.load_table_info(table_id).await?;
 
         // For column comments, validate the column exists
         if self.data.object_type == CommentObjectType::Column {
-            let column_name = self.data.column_name.as_ref().unwrap();
+            let column_name = self
+                .data
+                .column_name
+                .as_ref()
+                .context(InvalidProtoMsgSnafu {
+                    err_msg: "missing column name for column comment",
+                })?;
             let column_exists = table_info
                 .table_info
                 .meta
@@ -195,11 +191,41 @@ impl CommentOnProcedure {
             }
         }
 
-        self.data.table_info = Some(table_info);
-
         Ok(())
     }
 
+    async fn load_table_info(
+        &self,
+        table_id: TableId,
+    ) -> Result<DeserializedValueWithBytes<TableInfoValue>> {
+        self.context
+            .table_metadata_manager
+            .table_info_manager()
+            .get(table_id)
+            .await?
+            .with_context(|| TableNotFoundSnafu {
+                table_name: format_full_table_name(
+                    &self.data.catalog_name,
+                    &self.data.schema_name,
+                    &self.data.object_name,
+                ),
+            })
+    }
+
+    async fn load_flow_info(
+        &self,
+        flow_id: FlowId,
+    ) -> Result<DeserializedValueWithBytes<FlowInfoValue>> {
+        self.context
+            .flow_metadata_manager
+            .flow_info_manager()
+            .get_raw(flow_id)
+            .await?
+            .with_context(|| FlowNotFoundSnafu {
+                flow_name: format_full_flow_name(&self.data.catalog_name, &self.data.object_name),
+            })
+    }
+
     async fn prepare_flow(&mut self) -> Result<()> {
         let flow_id = if let Some(flow_id) = self.data.flow_id {
             flow_id
@@ -217,15 +243,7 @@ impl CommentOnProcedure {
                 })?
                 .flow_id()
         };
-        let flow_info = self
-            .context
-            .flow_metadata_manager
-            .flow_info_manager()
-            .get_raw(flow_id)
-            .await?
-            .with_context(|| FlowNotFoundSnafu {
-                flow_name: format_full_flow_name(&self.data.catalog_name, &self.data.object_name),
-            })?;
+        let flow_info = self.load_flow_info(flow_id).await?;
 
         self.data.flow_id = Some(flow_id);
 
@@ -236,8 +254,6 @@ impl CommentOnProcedure {
             self.data.is_unchanged = true;
         }
 
-        self.data.flow_info = Some(flow_info);
-
         Ok(())
     }
 
@@ -259,7 +275,7 @@ impl CommentOnProcedure {
     }
 
     async fn update_table_comment(&mut self) -> Result<()> {
-        let table_info_value = self.data.table_info.as_ref().unwrap();
+        let table_info_value = self.load_table_info(self.data.table_id.unwrap()).await?;
         let mut new_table_info = table_info_value.table_info.clone();
 
         new_table_info.desc = self.data.comment.clone();
@@ -270,7 +286,7 @@ impl CommentOnProcedure {
             new_table_info.desc.as_deref(),
         );
 
-        self.update_table_info(table_info_value, new_table_info)
+        self.update_table_info(&table_info_value, new_table_info)
             .await?;
 
         info!(
@@ -282,23 +298,26 @@ impl CommentOnProcedure {
     }
 
     async fn update_column_comment(&mut self) -> Result<()> {
-        let table_info_value = self.data.table_info.as_ref().unwrap();
+        let table_info_value = self.load_table_info(self.data.table_id.unwrap()).await?;
         let mut new_table_info = table_info_value.table_info.clone();
 
         let column_name = self.data.column_name.as_ref().unwrap();
         let mut column_schemas = new_table_info.meta.schema.column_schemas().to_vec();
         let column_schema = column_schemas
    
```

**File**: `src/common/meta/src/ddl/tests.rs` (modified, +1/-0)
```diff
@@ -14,6 +14,7 @@
 
 mod alter_logical_tables;
 mod alter_table;
+mod comment_on;
 mod create_flow;
 mod create_logical_tables;
 mod create_table;
```

**File**: `src/common/meta/src/ddl/tests/comment_on.rs` (added, +225/-0)
```diff
@@ -0,0 +1,225 @@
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
+use std::collections::HashMap;
+use std::sync::Arc;
+
+use common_catalog::consts::{DEFAULT_CATALOG_NAME, DEFAULT_SCHEMA_NAME};
+use common_procedure::{Procedure, Status};
+use common_procedure_test::new_test_procedure_context;
+use datatypes::schema::COMMENT_KEY;
+use table::table_name::TableName;
+
+use crate::ddl::DdlContext;
+use crate::ddl::comment_on::CommentOnProcedure;
+use crate::ddl::test_util::create_table::test_create_table_task;
+use crate::ddl::test_util::flownode_handler::NaiveFlownodeHandler;
+use crate::ddl::tests::create_flow::create_test_flow;
+use crate::key::table_route::TableRouteValue;
+use crate::rpc::ddl::{CommentObjectType, CommentOnTask};
+use crate::test_util::{MockFlownodeManager, new_ddl_context};
+
+fn comment_task(
+    object_type: CommentObjectType,
+    object_name: &str,
+    column_name: Option<&str>,
+) -> CommentOnTask {
+    CommentOnTask {
+        catalog_name: DEFAULT_CATALOG_NAME.to_string(),
+        schema_name: DEFAULT_SCHEMA_NAME.to_string(),
+        object_type,
+        object_name: object_name.to_string(),
+        column_name: column_name.map(str::to_string),
+        object_id: None,
+        comment: Some("recovered".to_string()),
+    }
+}
+
+/// Runs the prepare step, then restores the procedure from its persisted
+/// state, as a metasrv restart between the two steps would.
+async fn prepare_then_recover(ddl_context: &DdlContext, task: CommentOnTask) -> CommentOnProcedure {
+    let ctx = new_test_procedure_context();
+    let mut procedure = CommentOnProcedure::new(task, ddl_context.clone());
+    let status = procedure.execute(&ctx).await.unwrap();
+    assert!(matches!(status, Status::Executing { persist: true, .. }));
+    let json = procedure.dump().unwrap();
+    CommentOnProcedure::from_json(&json, ddl_context.clone()).unwrap()
+}
+
+async fn create_table(ddl_context: &DdlContext, name: &str, table_id: u32) {
+    let task = test_create_table_task(name, table_id);
+    ddl_context
+        .table_metadata_manager
+        .create_table_metadata(
+            task.table_info,
+            TableRouteValue::physical(vec![]),
+            HashMap::new(),
+        )
+        .await
+        .unwrap();
+}
+
+#[tokio::test]
+async fn test_comment_on_table_and_column_survive_recovery() {
+    let node_manager = Arc::new(MockFlownodeManager::new(NaiveFlownodeHandler));
+    let ddl_context = new_ddl_context(node_manager);
+    let table_id = 1024;
+    create_table(&ddl_context, "foo", table_id).await;
+    let ctx = new_test_procedure_context();
+
+    let mut procedure = prepare_then_recover(
+        &ddl_context,
+        comment_task(CommentObjectType::Table, "foo", None),
+    )
+    .await;
+    procedure.execute(&ctx).await.unwrap();
+
+    let mut procedure = prepare_then_recover(
+        &ddl_context,
+        comment_task(CommentObjectType::Column, "foo", Some("cpu")),
+    )
+    .await;
+    procedure.execute(&ctx).await.unwrap();
+
+    let table_info = ddl_context
+        .table_metadata_manager
+        .table_info_manager()
+        .get(table_id)
+        .await
+        .unwrap()
+        .unwrap()
+        .into_inner()
+        .table_info;
+    assert_eq!(table_info.desc.as_deref(), Some("recovered"));
+    let cpu = table_info.meta.schema.column_schema_by_name("cpu").unwrap();
+    assert_eq!(
+        cpu.metadata().get(COMMENT_KEY).map(String::as_str),
+        Some("recovered")
+    );
+}
+
+#[tokio::test]
+async fn test_comment_on_flow_survives_recovery() {
+    let node_manager = Arc::new(MockFlownodeManager::new(NaiveFlownodeHandler));
+    let ddl_context = new_ddl_context(node_manager);
+    create_table(&ddl_context, "source", 1024).await;
+    let flow_id = create_test_flow(
+        &ddl_context,
+        "my_flow",
+        vec![TableName::new(
+            DEFAULT_CATALOG_NAME,
+            DEFAULT_SCHEMA_NAME,
+            "source",
+        )],
+        TableName::new(DEFAULT_CATALOG_NAME, DEFAULT_SCHEMA_NAME, "sink"),
+    )
+    .await;
+
+    let mut procedure = prepare_then_recover(
+        &ddl_context,
+        comment_task(CommentObjectType::Flow, "my_flow", None),
+    )
+    .await;
+    procedure
+        .execute(&new_test_procedure_context())
+        .await
+        .unwrap();
+
+    let flow_info = ddl_context
+        .flow_metadata_manager
+        .flow_info_manager()
+        .get(f
```

**File**: `src/common/meta/src/ddl_manager.rs` (modified, +20/-1)
```diff
@@ -1060,7 +1060,10 @@ impl DdlManager {
                     )
                     .await
                 }
-                DropLogicalTables(_) => todo!(),
+                DropLogicalTables(_) => UnsupportedSnafu {
+                    operation: "drop logical tables",
+                }
+                .fail(),
                 CreateDatabase(create_database_task) => {
                     handle_create_database_task(self, create_database_task, procedure_context).await
                 }
@@ -2136,6 +2139,22 @@ mod tests {
         manager.procedure_manager.stop().await.unwrap();
     }
 
+    #[tokio::test]
+    async fn test_drop_logical_tables_task_is_unsupported() {
+        let ddl_manager = build_soft_drop_test_ddl_manager();
+        let err = ddl_manager
+            .submit_ddl_task(
+                ExecutorContext {
+                    query_context: Some(QueryContext::default()),
+                    ..Default::default()
+                },
+                SubmitDdlTaskRequest::new(DdlTask::DropLogicalTables(vec![])),
+            )
+            .await
+            .unwrap_err();
+        assert_eq!(err.status_code(), StatusCode::Unsupported);
+    }
+
     #[cfg(feature = "enterprise")]
     #[tokio::test]
     async fn test_reserved_sequence_range_is_rejected_before_custom_handler() {
```

**File**: `src/common/meta/src/error.rs` (modified, +0/-9)
```diff
@@ -829,14 +829,6 @@ pub enum Error {
         location: Location,
     },
 
-    #[cfg(feature = "pg_kvbackend")]
-    #[snafu(display("Failed to get Postgres connection from pool: {}", reason))]
-    GetPostgresConnection {
-        reason: String,
-        #[snafu(implicit)]
-        location: Location,
-    },
-
     #[cfg(feature = "pg_kvbackend")]
     #[snafu(display("Failed to get Postgres client"))]
     GetPostgresClient {
@@ -1482,7 +1474,6 @@ impl ErrorExt for Error {
             #[cfg(feature = "pg_kvbackend")]
             PostgresExecution { .. }
             | CreatePostgresPool { .. }
-            | GetPostgresConnection { .. }
             | GetPostgresClient { .. }
             | PostgresTransaction { .. }
             | PostgresTlsConfig { .. } => StatusCode::Internal,
```

**File**: `src/common/meta/src/key/flow.rs` (modified, +85/-2)
```diff
@@ -308,7 +308,8 @@ impl FlowMetadataManager {
                     ),
                 })?;
             let op_name = "creating flow";
-            ensure_values!(*remote_flow, flow_info, op_name);
+            let expected = with_timestamps_of(flow_info, &remote_flow);
+            ensure_values!(*remote_flow, expected, op_name);
         }
 
         Ok(())
@@ -409,7 +410,10 @@ impl FlowMetadataManager {
                     ),
                 })?;
             let op_name = "updating flow";
-            ensure_values!(*remote_flow, new_flow_info.clone(), op_name);
+            // `CREATE OR REPLACE FLOW` keeps the previous `created_time`.
+            let mut expected = new_flow_info.clone();
+            expected.updated_time = remote_flow.updated_time;
+            ensure_values!(*remote_flow, expected, op_name);
         }
 
         Ok(())
@@ -464,6 +468,14 @@ impl std::fmt::Debug for FlowMetadataManager {
     }
 }
 
+/// The procedure stamps a flow info when it builds it, so replaying a committed
+/// metadata step produces new timestamps; they do not tell two writes apart.
+fn with_timestamps_of(mut expected: FlowInfoValue, remote: &FlowInfoValue) -> FlowInfoValue {
+    expected.created_time = remote.created_time;
+    expected.updated_time = remote.updated_time;
+    expected
+}
+
 #[cfg(test)]
 mod tests {
     use std::assert_matches;
@@ -930,6 +942,77 @@ mod tests {
         assert!(mem_kv.is_empty())
     }
 
+    #[tokio::test]
+    async fn test_flow_metadata_replay_with_new_timestamps() {
+        let mem_kv = Arc::new(MemoryKvBackend::default());
+        let flow_metadata_manager = FlowMetadataManager::new(mem_kv);
+        let flow_id = 10;
+        let flow_value = test_flow_info_value("flow", [(0, 1u64)].into(), vec![1024]);
+        let flow_routes = vec![(
+            0u32,
+            FlowRouteValue {
+                peer: Peer::empty(1),
+            },
+        )];
+        let replayed = |value: &FlowInfoValue| {
+            let mut value = value.clone();
+            value.created_time += chrono::Duration::seconds(1);
+            value.updated_time += chrono::Duration::seconds(1);
+            value
+        };
+        let replayed_update = |value: &FlowInfoValue| {
+            let mut value = value.clone();
+            value.updated_time += chrono::Duration::seconds(1);
+            value
+        };
+
+        flow_metadata_manager
+            .create_flow_metadata(flow_id, flow_value.clone(), flow_routes.clone())
+            .await
+            .unwrap();
+        flow_metadata_manager
+            .create_flow_metadata(flow_id, replayed(&flow_value), flow_routes.clone())
+            .await
+            .unwrap();
+
+        let current = DeserializedValueWithBytes::from_inner(flow_value.clone());
+        let mut new_flow_value = flow_value.clone();
+        new_flow_value.raw_sql = "new".to_string();
+        flow_metadata_manager
+            .update_flow_metadata(flow_id, &current, &new_flow_value, flow_routes.clone())
+            .await
+            .unwrap();
+        flow_metadata_manager
+            .update_flow_metadata(
+                flow_id,
+                &current,
+                &replayed_update(&new_flow_value),
+                flow_routes.clone(),
+            )
+            .await
+            .unwrap();
+
+        // A replay must not accept a value that differs in anything else.
+        let mut other_sql = replayed_update(&new_flow_value);
+        other_sql.raw_sql = "other".to_string();
+        let other_created_time = replayed(&new_flow_value);
+        for other in [other_sql, other_created_time] {
+            let err = flow_metadata_manager
+                .update_flow_metadata(flow_id, &current, &other, flow_routes.clone())
+                .await
+                .unwrap_err();
+            assert_matches!(err, error::Error::Unexpected { .. });
+        }
+
+        let got = flow_metadata_manager
+            .flow_info_manager()
+            .get(flow_id)
+            .await
+            .unwrap()
+            .unwrap();
+        assert_eq!(got, new_flow_value);
+    }
+
     #[tokio::test]
     async fn test_update_flow_metadata() {
         let mem_kv = Arc::new(MemoryKvBackend::default());
```

**File**: `src/common/meta/src/kv_backend/rds/postgres.rs` (modified, +48/-19)
```diff
@@ -32,7 +32,7 @@ use tokio_postgres::{IsolationLevel, NoTls, Row};
 use tokio_postgres_rustls::MakeRustlsConnect;
 
 use crate::error::{
-    CreatePostgresPoolSnafu, GetPostgresConnectionSnafu, LoadTlsCertificateSnafu,
+    CreatePostgresPoolSnafu, GetPostgresClientSnafu, LoadTlsCertificateSnafu,
     PostgresExecutionSnafu, PostgresTlsConfigSnafu, PostgresTransactionSnafu, Result,
 };
 use crate::kv_backend::ClosableKvBackendRef;
@@ -301,13 +301,8 @@ pub struct PgExecutorFactory {
 
 impl PgExecutorFactory {
     async fn client(&self) -> Result<PgClient> {
-        match self.pool.get().await {
-            Ok(client) => Ok(PgClient(client)),
-            Err(e) => GetPostgresConnectionSnafu {
-                reason: e.to_string(),
-            }
-            .fail(),
-        }
+        let client = self.pool.get().await.context(GetPostgresClientSnafu)?;
+        Ok(PgClient(client))
     }
 }
 
@@ -782,17 +777,7 @@ impl PgStore {
         auto_create_schema: bool,
     ) -> Result<ClosableKvBackendRef> {
         // Ensure the postgres metadata backend is ready to use.
-        let client = match pool.get().await {
-            Ok(client) => client,
-            Err(e) => {
-                // We need to log the debug for the error to help diagnose the issue.
-                common_telemetry::error!(e; "Failed to get Postgres connection.");
-                return GetPostgresConnectionSnafu {
-                    reason: e.to_string(),
-                }
-                .fail();
-            }
-        };
+        let client = pool.get().await.context(GetPostgresClientSnafu)?;
 
         // Automatically create schema if enabled and schema_name is provided.
         if auto_create_schema
@@ -983,6 +968,50 @@ mod tests {
         assert!(result.is_err());
     }
 
+    #[tokio::test]
+    async fn test_pool_timeout_is_retryable() {
+        use common_error::ext::{ErrorExt, RetryHint};
+        use deadpool_postgres::{PoolConfig, Timeouts};
+
+        // The listener completes the TCP handshake but never answers the
+        // startup message, so creating a connection hits the pool timeout.
+        let listener = std::net::TcpListener::bind("127.0.0.1:0").unwrap();
+        let mut config = Config::new();
+        config.host = Some("127.0.0.1".to_string());
+        config.port = Some(listener.local_addr().unwrap().port());
+        config.user = Some("test".to_string());
+        config.dbname = Some("test".to_string());
+        config.pool = Some(PoolConfig {
+            timeouts: Timeouts {
+                wait: Some(std::time::Duration::from_millis(200)),
+                create: Some(std::time::Duration::from_millis(200)),
+                recycle: None,
+            },
+            ..PoolConfig::default()
+        });
+        let pool = config.create_pool(Some(Runtime::Tokio1), NoTls).unwrap();
+        let backend = PgStore {
+            max_txn_ops: 128,
+            txn_retry_count: RDS_STORE_TXN_RETRY_COUNT,
+            executor_factory: PgExecutorFactory { pool: pool.clone() },
+            sql_template_set: PgSqlTemplateFactory::new(None, "timeout_test").build(),
+            _phantom: PhantomData,
+        };
+
+        let err = backend
+            .range(RangeRequest::new().with_key(b"key".to_vec()))
+            .await
+            .unwrap_err();
+        assert_eq!(err.retry_hint(), RetryHint::Retryable, "{err:?}");
+
+        let err = PgStore::with_pg_pool(pool, None, "timeout_test", 128, false)
+            .await
+            .err()
+            .unwrap();
+        assert_eq!(err.retry_hint(), RetryHint::Retryable, "{err:?}");
+        drop(listener);
+    }
+
     #[tokio::test]
     async fn test_close_backend_with_checked_out_connection() {
         maybe_skip_postgres_integration_test!();
```

---

### Incident Patch 2: `fb8b92b8` (2026-12-26)
**Commit Message**: perf(query): reduce contention on the query memory pools (#11662)

* perf(query): shard consumer tracking of the bounded memory pool

With query.memory_pool_size set, every registration, growth and shrink in
the process takes the single lock of DataFusion's TrackConsumersPool. Spread
the tracked consumers over 64 locks by consumer ID. Limits, accounting and
the refusal message are unchanged.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* refactor(query): use crate visibility for the tracked pool

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* docs(query): note that the consumer report is not a snapshot

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* perf(query): count unbounded pool usage per thread

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* docs(query): update the comment on the unlimited pool

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(query): keep Narthex scan paths for the unlimited pool

Tagged pages and streamed last-row reads are chosen by the type of the pool, so replacing UnboundedMemoryPool turned both off. Move the new pool to store-api and check for either type.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

---------

Signed-off-by:

**File**: `src/mito2/src/read/series_scan/prepared.rs` (modified, +4/-6)
```diff
@@ -27,9 +27,7 @@ use std::time::Instant;
 use api::v1::{OpType, SemanticType};
 use common_error::ext::BoxedError;
 use common_recordbatch::filter::SimpleFilterEvaluator;
-use datafusion::execution::memory_pool::{
-    MemoryConsumer, MemoryPool, MemoryReservation, UnboundedMemoryPool,
-};
+use datafusion::execution::memory_pool::{MemoryConsumer, MemoryPool, MemoryReservation};
 use datafusion_common::tree_node::TreeNode;
 use datafusion_expr::{Expr, utils::split_conjunction};
 use datatypes::arrow::array::{
@@ -48,6 +46,7 @@ use futures::{StreamExt, TryStreamExt};
 #[cfg(test)]
 use mito_codec::row_converter::SparsePrimaryKeyCodec;
 use snafu::{IntoError, ResultExt};
+use store_api::memory_pool::is_unbounded;
 use store_api::metric_engine_consts::{
     DATA_SCHEMA_TABLE_ID_COLUMN_NAME, DATA_SCHEMA_TSID_COLUMN_NAME,
 };
@@ -1345,8 +1344,7 @@ impl PreparedData {
                         .is_none_or(|column| column.semantic_type != SemanticType::Tag)
                 }) || (explicit_labels
                     // Tagged pages can reserve more memory than the per-series path.
-                    // A wrapper may report an infinite limit but enforce a parent budget.
-                    && scan_pool.is::<UnboundedMemoryPool>()
+                    && is_unbounded(scan_pool.as_ref())
                     && output_keeps_tag_dictionary(&context)
                     && !has_large_tag));
             let mut filtered_selection: Option<MemoryReservation> = None;
@@ -1532,7 +1530,7 @@ impl PreparedData {
                         (0..samples.len()).map(|_| None).collect();
                     // Only this pool cannot deny later reads while buffered siblings
                     // are live. Other pools must be able to retry before any output.
-                    let unbounded = scan_pool.as_ref().is::<UnboundedMemoryPool>();
+                    let unbounded = is_unbounded(scan_pool.as_ref());
                     let mut remaining = selection.clone();
                     let buffer_reservation = Arc::new(
                         MemoryConsumer::new("ColumnarCrossSourceTail").register(&scan_pool),
```

**File**: `src/mito2/src/read/series_scan/prepared/tests.rs` (modified, +2/-0)
```diff
@@ -655,6 +655,8 @@ async fn last_row_overlapping_ssts_skip_only_strictly_newer_series() {
 
 #[tokio::test]
 async fn witness_soft_cap_replays_in_order_and_releases_on_drop() {
+    use datafusion::execution::memory_pool::UnboundedMemoryPool;
+
     let pool: Arc<dyn MemoryPool> = Arc::new(UnboundedMemoryPool::default());
     for early_drop in [false, true] {
         let inputs = [1, 2, 3].map(|tsid| RawInput::FloatPut {
```

**File**: `src/query/src/query_engine.rs` (modified, +1/-0)
```diff
@@ -18,6 +18,7 @@ pub mod options;
 pub mod runtime;
 mod state;
 mod table_function;
+mod tracked_pool;
 
 use std::any::Any;
 use std::sync::Arc;
```

**File**: `src/query/src/query_engine/runtime.rs` (modified, +4/-2)
```diff
@@ -19,6 +19,7 @@ use datafusion::execution::context::SessionConfig;
 use datafusion::execution::disk_manager::{DiskManagerBuilder, DiskManagerMode};
 use datafusion::execution::runtime_env::{RuntimeEnv, RuntimeEnvBuilder};
 use datafusion_common::config::SpillCompression;
+use store_api::memory_pool::StripedUnboundedPool;
 
 use crate::options::{QueryOptions, QuerySpillCompression, QuerySpillMode};
 use crate::query_engine::state::MetricsMemoryPool;
@@ -72,13 +73,14 @@ impl DefaultQueryRuntimeProvider {
         let mut builder = RuntimeEnvBuilder::new();
 
         // Attach the bounded metrics memory pool only when a limit is set
-        // (>0). When unbounded (0), keep the DataFusion default
-        // (UnboundedMemoryPool).
+        // (>0).
         if ctx.resolved_memory_pool_size > 0 {
             builder = builder.with_memory_pool(Arc::new(MetricsMemoryPool::new(
                 ctx.resolved_memory_pool_size,
                 ctx.query_options.experimental_memory_pool_policy,
             )));
+        } else {
+            builder = builder.with_memory_pool(Arc::new(StripedUnboundedPool::default()));
         }
 
         match ctx.query_options.experimental_spill_mode {
```

**File**: `src/query/src/query_engine/state.rs` (modified, +10/-11)
```diff
@@ -14,7 +14,6 @@
 
 use std::collections::HashMap;
 use std::fmt;
-use std::num::NonZeroUsize;
 use std::sync::{Arc, RwLock};
 
 use async_trait::async_trait;
@@ -38,7 +37,6 @@ use datafusion::execution::SessionStateBuilder;
 use datafusion::execution::context::{QueryPlanner, SessionConfig, SessionContext, SessionState};
 use datafusion::execution::memory_pool::{
     FairSpillPool, GreedyMemoryPool, MemoryConsumer, MemoryLimit, MemoryPool, MemoryReservation,
-    TrackConsumersPool,
 };
 use datafusion::execution::runtime_env::RuntimeEnv;
 use datafusion::physical_optimizer::PhysicalOptimizerRule;
@@ -107,6 +105,7 @@ use crate::query_engine::options::QueryOptions;
 use crate::query_engine::runtime::{
     DefaultQueryRuntimeProvider, QueryRuntimeContext, QueryRuntimeProvider, QueryRuntimeProviderRef,
 };
+use crate::query_engine::tracked_pool::ShardedTrackConsumersPool;
 use crate::range_select::planner::RangeSelectPlanner;
 use crate::region_query::RegionQueryHandlerRef;
 
@@ -966,15 +965,15 @@ pub(crate) fn bounded_memory_pool(
     limit: usize,
     policy: QueryMemoryPoolPolicy,
 ) -> Arc<dyn MemoryPool> {
-    // `POOL_TOP_CONSUMERS` is non-zero; `MIN` keeps this panic-free.
-    let top_n = NonZeroUsize::new(POOL_TOP_CONSUMERS).unwrap_or(NonZeroUsize::MIN);
     match policy {
-        QueryMemoryPoolPolicy::Greedy => {
-            Arc::new(TrackConsumersPool::new(GreedyMemoryPool::new(limit), top_n))
-        }
-        QueryMemoryPoolPolicy::Fair => {
-            Arc::new(TrackConsumersPool::new(FairSpillPool::new(limit), top_n))
-        }
+        QueryMemoryPoolPolicy::Greedy => Arc::new(ShardedTrackConsumersPool::new(
+            GreedyMemoryPool::new(limit),
+            POOL_TOP_CONSUMERS,
+        )),
+        QueryMemoryPoolPolicy::Fair => Arc::new(ShardedTrackConsumersPool::new(
+            FairSpillPool::new(limit),
+            POOL_TOP_CONSUMERS,
+        )),
     }
 }
 
@@ -2214,7 +2213,7 @@ mod tests {
 
     #[test]
     fn nested_memory_pool_with_unbounded_node_pool_enforces_only_the_flow_budget() {
-        // `query.memory_pool_size = 0` leaves the engine on DataFusion's
+        // `query.memory_pool_size = 0` leaves the engine on an
         // unbounded pool; the wrapper must then enforce nothing at node level
         // while still accounting every byte there.
         let node: Arc<dyn MemoryPool> =
```

**File**: `src/query/src/query_engine/tracked_pool.rs` (added, +230/-0)
```diff
@@ -0,0 +1,230 @@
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
+//! Consumer tracking for the bounded query memory pool.
+
+use std::collections::HashMap;
+use std::fmt;
+use std::sync::{Mutex, MutexGuard};
+
+use datafusion::error::{DataFusionError, Result as DfResult};
+use datafusion::execution::memory_pool::{
+    MemoryConsumer, MemoryLimit, MemoryPool, MemoryReservation, human_readable_size,
+};
+
+const SHARDS: usize = 64;
+
+struct TrackedConsumer {
+    name: String,
+    can_spill: bool,
+    reserved: usize,
+    peak: usize,
+}
+
+/// Aligned so that neighbouring locks do not share a cache line.
+#[derive(Default)]
+#[repr(align(128))]
+struct Shard(Mutex<HashMap<usize, TrackedConsumer>>);
+
+/// Names the largest consumers when `inner` refuses a reservation.
+///
+/// Does what DataFusion's `TrackConsumersPool` does, whose single lock is taken by every
+/// registration, growth and shrink in the process. Scans and PromQL operators make several of
+/// those per block, so the consumers are spread over [`SHARDS`] locks by ID here.
+pub(crate) struct ShardedTrackConsumersPool<I> {
+    inner: I,
+    top: usize,
+    shards: [Shard; SHARDS],
+}
+
+impl<I: MemoryPool> ShardedTrackConsumersPool<I> {
+    pub(crate) fn new(inner: I, top: usize) -> Self {
+        Self {
+            inner,
+            top,
+            shards: std::array::from_fn(|_| Shard::default()),
+        }
+    }
+
+    fn shard(&self, consumer: &MemoryConsumer) -> MutexGuard<'_, HashMap<usize, TrackedConsumer>> {
+        self.shards[consumer.id() % SHARDS].0.lock().unwrap()
+    }
+
+    fn track_grow(&self, reservation: &MemoryReservation, additional: usize) {
+        let consumer = reservation.consumer();
+        if let Some(tracked) = self.shard(consumer).get_mut(&consumer.id()) {
+            tracked.reserved += additional;
+            tracked.peak = tracked.peak.max(tracked.reserved);
+        }
+    }
+
+    /// Reads one shard at a time, so the listed sizes are not a snapshot of a single moment: bytes
+    /// that move between consumers meanwhile can be listed twice or not at all.
+    fn report_top(&self) -> String {
+        let mut consumers = Vec::new();
+        for shard in &self.shards {
+            let shard = shard.0.lock().unwrap();
+            consumers.extend(shard.iter().map(|(id, tracked)| {
+                (
+                    tracked.reserved,
+                    *id,
+                    tracked.name.clone(),
+                    tracked.can_spill,
+                    tracked.peak,
+                )
+            }));
+        }
+        consumers.sort_unstable_by_key(|consumer| std::cmp::Reverse(consumer.0));
+        let lines = consumers
+            .iter()
+            .take(self.top)
+            .map(|(reserved, id, name, can_spill, peak)| {
+                format!(
+                    "  {name}#{id}(can spill: {can_spill}) consumed {}, peak {}",
+                    human_readable_size(*reserved),
+                    human_readable_size(*peak)
+                )
+            })
+            .collect::<Vec<_>>();
+        lines.join(",\n") + "."
+    }
+}
+
+impl<I: MemoryPool> fmt::Debug for ShardedTrackConsumersPool<I> {
+    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
+        fmt::Display::fmt(self, f)
+    }
+}
+
+impl<I: MemoryPool> fmt::Display for ShardedTrackConsumersPool<I> {
+    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
+        write!(
+            f,
+            "{}(inner_pool: {}, num_of_top_consumers: {})",
+            self.name(),
+            self.inner,
+            self.top
+        )
+    }
+}
+
+impl<I: MemoryPool> MemoryPool for ShardedTrackConsumersPool<I> {
+    fn name(&self) -> &str {
+        "track_consumers"
+    }
+
+    fn register(&self, consumer: &MemoryConsumer) {
+        self.inner.register(consumer);
+        let tracked = TrackedConsumer {
+            name: consumer.name().to_string(),
+            can_spill: consumer.can_spill(),
+            reserved: 0,
+            peak: 0,
+        };
+        self.shard(consumer).insert(consumer.id(), tracked);
+    }
+
+    fn unregister(&self, consumer: &MemoryConsumer) {
+        self.inner.unregister(consumer);
+        self.shard(consumer).remove(&consumer.id());
+    }
+
+    fn grow(&self, reservation: &MemoryReservation, additional: usize) {
+        self.inner.grow(reservation, additional);
+        self.track
```

**File**: `src/store-api/src/lib.rs` (modified, +1/-0)
```diff
@@ -21,6 +21,7 @@ pub mod data_source;
 pub mod index_snapshot;
 mod inspect;
 pub mod logstore;
+pub mod memory_pool;
 pub mod metadata;
 pub mod metric_engine_consts;
 pub mod metrics;
```

**File**: `src/store-api/src/memory_pool.rs` (added, +130/-0)
```diff
@@ -0,0 +1,130 @@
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
+//! The query memory pool used when no limit is configured.
+
+use std::fmt;
+use std::sync::atomic::{AtomicUsize, Ordering};
+
+use datafusion_common::Result as DfResult;
+use datafusion_execution::memory_pool::{
+    MemoryLimit, MemoryPool, MemoryReservation, UnboundedMemoryPool, human_readable_size,
+};
+
+const STRIPES: usize = 64;
+
+/// Aligned so that neighbouring counters do not share a cache line.
+#[derive(Debug, Default)]
+#[repr(align(128))]
+struct Stripe(AtomicUsize);
+
+/// DataFusion's `UnboundedMemoryPool` with the usage spread over one counter per thread.
+///
+/// Scans and PromQL operators adjust reservations several times per series, so a single counter
+/// is written by every worker thread in the process.
+#[derive(Debug)]
+pub struct StripedUnboundedPool {
+    /// Each wraps on its own, as memory can be released on another thread than reserved it. Only
+    /// their wrapping sum is meaningful.
+    stripes: [Stripe; STRIPES],
+}
+
+impl Default for StripedUnboundedPool {
+    fn default() -> Self {
+        Self {
+            stripes: std::array::from_fn(|_| Stripe::default()),
+        }
+    }
+}
+
+impl StripedUnboundedPool {
+    fn stripe(&self) -> &AtomicUsize {
+        static NEXT: AtomicUsize = AtomicUsize::new(0);
+        thread_local! {
+            static INDEX: usize = NEXT.fetch_add(1, Ordering::Relaxed) % STRIPES;
+        }
+        &self.stripes[INDEX.with(|index| *index)].0
+    }
+}
+
+impl fmt::Display for StripedUnboundedPool {
+    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
+        write!(
+            f,
+            "{}(used: {})",
+            self.name(),
+            human_readable_size(self.reserved())
+        )
+    }
+}
+
+impl MemoryPool for StripedUnboundedPool {
+    fn name(&self) -> &str {
+        "unbounded"
+    }
+
+    fn grow(&self, _reservation: &MemoryReservation, additional: usize) {
+        self.stripe().fetch_add(additional, Ordering::Relaxed);
+    }
+
+    fn shrink(&self, _reservation: &MemoryReservation, shrink: usize) {
+        self.stripe().fetch_sub(shrink, Ordering::Relaxed);
+    }
+
+    fn try_grow(&self, reservation: &MemoryReservation, additional: usize) -> DfResult<()> {
+        self.grow(reservation, additional);
+        Ok(())
+    }
+
+    /// Not a snapshot of one moment while other threads reserve. A release seen without its
+    /// reservation would make the sum negative, which reads as nothing reserved.
+    fn reserved(&self) -> usize {
+        let sum = self.stripes.iter().fold(0usize, |sum, stripe| {
+            sum.wrapping_add(stripe.0.load(Ordering::Relaxed))
+        });
+        (sum as isize).max(0) as usize
+    }
+
+    fn memory_limit(&self) -> MemoryLimit {
+        MemoryLimit::Infinite
+    }
+}
+
+/// Whether `pool` never refuses a reservation.
+///
+/// Checks the type, as a wrapper can report an infinite limit and still enforce a parent budget.
+pub fn is_unbounded(pool: &dyn MemoryPool) -> bool {
+    pool.is::<UnboundedMemoryPool>() || pool.is::<StripedUnboundedPool>()
+}
+
+#[cfg(test)]
+mod tests {
+    use std::sync::Arc;
+
+    use datafusion_execution::memory_pool::MemoryConsumer;
+
+    use super::*;
+
+    #[test]
+    fn counts_memory_released_on_another_thread() {
+        let pool: Arc<dyn MemoryPool> = Arc::new(StripedUnboundedPool::default());
+        let reservation = MemoryConsumer::new("test").register(&pool);
+        reservation.try_grow(100).unwrap();
+        let moved = reservation.split(60);
+        std::thread::spawn(move || drop(moved)).join().unwrap();
+        assert_eq!(pool.reserved(), 40);
+        drop(reservation);
+        assert_eq!(pool.reserved(), 0);
+    }
+}
```

---

### Incident Patch 3: `0cf92c81` (2026-12-26)
**Commit Message**: fix(mito2): fix five read, write buffer, WAL, index cache and manifest bugs (#11585)

* fix(mito2): keep pre-merge last-row selection to append regions

The SQL last_value hint asks for LastRow { after_merge: false } on any
region. The file reader then keeps only the last row of each series in a
put-only row group, before newer sources are merged. When a newer source
deletes that row, the older put under it is already gone and the series
drops out of the result. The memtable side already requires append mode.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(mito2): release mutable write buffer usage when freezing a simple bulk memtable

freeze() never called done_allocating(), so the frozen memtable's bytes
stayed in mutable usage until it was dropped and the flush trigger kept
counting them as unflushed.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(mito2): skip WAL cleanup for regions on the noop WAL provider

Offline cleanup of a region whose WAL provider is noop failed: the
datanode log store rejects the noop provider in obsolete_all with
InvalidProvider, although such a region has no WAL to clean.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(mito2):

**File**: `src/mito2/src/cache/file_cache.rs` (modified, +74/-1)
```diff
@@ -226,6 +226,16 @@ impl FileCacheInner {
                 );
                 continue;
             }
+            // Older binaries cached the bytes of version 0 under the legacy name of a later
+            // version. This binary never writes that name, so it is stale at any age.
+            if matches!(key.file_type, FileType::Puffin(version) if version > 0)
+                && key.to_string() != entry.name()
+            {
+                if let Err(error) = self.local_store.delete(entry.path()).await {
+                    warn!(error; "Failed to delete stale cached index {}", entry.path());
+                }
+                continue;
+            }
 
             let index = self.index(key.file_type);
             if index.cache.contains_key(&key) {
@@ -1339,7 +1349,9 @@ impl fmt::Display for FileType {
             FileType::Samples(part) => write!(f, "{part}.samples"),
             FileType::Series(part) => write!(f, "{part}.series"),
             FileType::Parquet => write!(f, "parquet"),
-            FileType::Puffin(version) => write!(f, "{}.puffin", version),
+            FileType::Puffin(0) => write!(f, "0.puffin"),
+            // Distinct from the legacy `{version}.puffin`, see `FileCacheInner::recover`.
+            FileType::Puffin(version) => write!(f, "v{version}.puffin"),
         }
     }
 }
@@ -1353,6 +1365,13 @@ impl FileType {
         if let Some(part) = s.strip_suffix(".samples") {
             return part.parse().ok().map(Self::Samples);
         }
+        if let Some(version) = s.strip_prefix('v').and_then(|s| s.strip_suffix(".puffin")) {
+            return version
+                .parse()
+                .ok()
+                .filter(|version| *version > 0)
+                .map(Self::Puffin);
+        }
         crate::sst::location::SstObjectType::parse(s).map(Self::from)
     }
 
@@ -1617,6 +1636,54 @@ mod tests {
         assert!(cache.contains_key(&new));
     }
 
+    #[tokio::test]
+    async fn test_file_cache_recover_drops_legacy_index_versions() {
+        let dir = create_temp_dir("");
+        let store = new_fs_store(dir.path().to_str().unwrap());
+        let region = RegionId::new(2000, 0);
+        let file_id = FileId::random();
+        let v0 = IndexKey::new(region, file_id, FileType::Puffin(0));
+        let v2 = IndexKey::new(region, file_id, FileType::Puffin(2));
+        let legacy_v2 = format!("{FILE_DIR}{}.{file_id}.2.puffin", region.as_u64());
+        let cache = FileCache::new(store.clone(), ReadableSize::mb(10), None, None, false);
+        let past = SystemTime::now() - Duration::from_secs(60);
+        for path in [cache.cache_file_path(v0), legacy_v2.clone()] {
+            store.write(&path, b"data".as_slice()).await.unwrap();
+            std::fs::File::options()
+                .write(true)
+                .open(dir.path().join(path))
+                .unwrap()
+                .set_modified(past)
+                .unwrap();
+        }
+        // A legacy entry written right before the restart is still dropped by the
+        // async recovery, which skips recently modified files.
+        let fresh_legacy_v3 = format!("{FILE_DIR}{}.{file_id}.3.puffin", region.as_u64());
+        store
+            .write(&fresh_legacy_v3, b"data".as_slice())
+            .await
+            .unwrap();
+
+        cache
+            .inner
+            .recover(Some(SystemTime::now() - Duration::from_secs(2)))
+            .await
+            .unwrap();
+        assert!(cache.contains_key(&v0));
+        assert!(!cache.contains_key(&v2));
+        assert!(!store.exists(&legacy_v2).await.unwrap());
+        assert!(!store.exists(&fresh_legacy_v3).await.unwrap());
+
+        store
+            .write(&cache.cache_file_path(v2), b"data".as_slice())
+            .await
+            .unwrap();
+        let cache = FileCache::new(store.clone(), ReadableSize::mb(10), None, None, false);
+        cache.recover(true, None).await;
+        assert!(cache.contains_key(&v0));
+        assert!(cache.contains_key(&v2));
+    }
+
     #[cfg(unix)]
     #[tokio::test]
     async fn test_file_cache_recovers_large_parts_with_separate_budgets() {
@@ -2085,6 +2152,12 @@ mod tests {
             parse_index_key("5299989643269.3368731b-a556-42b8-a5df-9c31ce155095.42.puffin")
                 .unwrap()
         );
+        let v42 = IndexKey::new(region_id, file_id, FileType::Puffin(42));
+        assert_eq!(v42, parse_index_key(&v42.to_string()).unwrap());
+        assert!(
+            parse_index_key("5299989643269.3368731b-a556-42b8-a5df-9c31ce155095.v0.puffin")
+                .is_none()
+        );
         assert!(parse_index_key("").is_none());
         assert!(parse_index_key(".").is_none());
         assert!(parse_index_key("5299989643269").is_none());
```

**File**: `src/mito2/src/engine/open_test.rs` (modified, +49/-0)
```diff
@@ -149,6 +149,55 @@ async fn test_engine_offline_cleanup_closed_region() {
     assert_eq!(0, log_store.latest_entry_id(&provider).unwrap());
 }
 
+#[tokio::test]
+async fn test_engine_offline_cleanup_noop_wal_region() {
+    let mut env = TestEnv::with_prefix("offline-cleanup-noop-wal").await;
+    let engine = env.create_engine(MitoConfig::default()).await;
+
+    let region_id = RegionId::new(1, 1);
+    let mut request = CreateRequestBuilder::new().build();
+    request.options.insert(
+        common_wal::options::WAL_OPTIONS_KEY.to_string(),
+        serde_json::to_string(&common_wal::options::WalOptions::Noop).unwrap(),
+    );
+    let region_dir = region_dir_from_table_dir(&request.table_dir, region_id, request.path_type);
+    let object_store = env.get_object_store().unwrap();
+    engine
+        .handle_request(region_id, RegionRequest::Create(request.clone()))
+        .await
+        .unwrap();
+    put_rows(
+        &engine,
+        region_id,
+        Rows {
+            schema: rows_schema(&request),
+            rows: build_rows(0, 3),
+        },
+    )
+    .await;
+    engine
+        .handle_request(
+            region_id,
+            RegionRequest::Close(RegionCloseRequest::default()),
+        )
+        .await
+        .unwrap();
+
+    let cleanup_request = RegionCleanUpRequest {
+        engine: String::new(),
+        table_dir: request.table_dir,
+        path_type: request.path_type,
+        options: request.options,
+    };
+    for _ in 0..2 {
+        engine
+            .handle_request(region_id, RegionRequest::CleanUp(cleanup_request.clone()))
+            .await
+            .unwrap();
+    }
+    assert!(!object_store.exists(&region_dir).await.unwrap());
+}
+
 #[tokio::test]
 async fn test_engine_offline_cleanup_rejects_opened_region() {
     let mut env = TestEnv::with_prefix("offline-cleanup-opened").await;
```

**File**: `src/mito2/src/engine/row_selector_test.rs` (modified, +40/-0)
```diff
@@ -461,6 +461,46 @@ async fn test_last_row_returns_older_put_after_newest_delete_across_ssts() {
     }
 }
 
+/// SQL `last_value(.. ORDER BY ts) GROUP BY <tags>` asks for the last row before the merge. A
+/// newer delete must still expose the older put underneath it.
+#[tokio::test]
+async fn test_pre_merge_last_row_returns_older_put_after_newest_delete() {
+    for (flat_format, flush_delete) in [(false, false), (false, true), (true, false), (true, true)]
+    {
+        let (_env, engine, region_id, schema, delete_schema) =
+            new_merge_last_row_engine(flat_format).await;
+        put_rows(
+            &engine,
+            region_id,
+            Rows {
+                schema,
+                rows: vec![value_row("a", 1.0, 1000), value_row("a", 2.0, 2000)],
+            },
+        )
+        .await;
+        flush_region(&engine, region_id, None).await;
+        delete_rows(
+            &engine,
+            region_id,
+            Rows {
+                schema: delete_schema,
+                rows: build_delete_rows_for_key("a", 2, 3),
+            },
+        )
+        .await;
+        if flush_delete {
+            flush_region(&engine, region_id, None).await;
+        }
+
+        let scanner = last_row_scanner(&engine, region_id).await;
+        assert_eq!(
+            vec![("a".to_string(), 1.0, 1000)],
+            last_row_values(&scan_last_row_batches(&scanner).await),
+            "flat_format: {flat_format}, flush_delete: {flush_delete}"
+        );
+    }
+}
+
 #[tokio::test]
 async fn test_last_row_empty_region_returns_empty() {
     let (_env, engine, region_id, _schema, _delete_schema) = new_merge_last_row_engine(false).await;
```

**File**: `src/mito2/src/manifest/manager.rs` (modified, +18/-27)
```diff
@@ -404,41 +404,32 @@ impl RegionManifestManager {
         );
 
         let version = MIN_VERSION;
+        let region_id = metadata.region_id;
+        let change = RegionChange {
+            metadata,
+            sst_format,
+            append_mode: Some(append_mode),
+        };
+        let initial_edit = (flushed_entry_id > 0).then(|| RegionEdit {
+            flushed_entry_id: Some(flushed_entry_id),
+            ..Default::default()
+        });
+        // The in-memory manifest must match the persisted v0: a checkpoint built from it
+        // replaces v0 once later deltas are compacted.
         let mut manifest_builder = RegionManifestBuilder::new(file_metadata_interner.clone());
-        // set the initial metadata.
-        manifest_builder.apply_change(
-            version,
-            RegionChange {
-                metadata: metadata.clone(),
-                sst_format,
-                append_mode: Some(append_mode),
-            },
-        );
+        manifest_builder.apply_change(version, change.clone());
+        if let Some(edit) = &initial_edit {
+            manifest_builder.apply_edit(version, edit.clone());
+        }
         let manifest = manifest_builder.try_build()?;
-        let region_id = metadata.region_id;
 
         debug!(
             "Build region manifest in {}, manifest: {:?}",
             options.manifest_dir, manifest
         );
 
-        let mut actions = vec![RegionMetaAction::Change(RegionChange {
-            metadata,
-            sst_format,
-            append_mode: Some(append_mode),
-        })];
-        if flushed_entry_id > 0 {
-            actions.push(RegionMetaAction::Edit(RegionEdit {
-                files_to_add: vec![],
-                files_to_remove: vec![],
-                timestamp_ms: None,
-                compaction_time_window: None,
-                flushed_entry_id: Some(flushed_entry_id),
-                flushed_sequence: None,
-                committed_sequence: None,
-                ..Default::default()
-            }));
-        }
+        let mut actions = vec![RegionMetaAction::Change(change)];
+        actions.extend(initial_edit.map(RegionMetaAction::Edit));
 
         // Persist region change.
         let action_list = RegionMetaActionList::new(actions);
```

**File**: `src/mito2/src/manifest/tests/checkpoint.rs` (modified, +53/-0)
```diff
@@ -1321,3 +1321,56 @@ async fn manifest_cache_write_through_survives_reopen(#[case] compression: Compr
     assert_eq!(version, reopened.manifest().manifest_version);
     assert_eq!(usage, reopened.manifest_usage());
 }
+
+#[tokio::test]
+async fn initial_flushed_entry_id_survives_the_first_checkpoint() {
+    use common_test_util::temp_dir::create_temp_dir;
+    use object_store::ObjectStore;
+    use object_store::services::Fs;
+
+    use crate::manifest::manager::RegionManifestOptions;
+    use crate::sst::FormatType;
+
+    let dir = create_temp_dir("manifest-initial-flushed-entry-id");
+    let options = RegionManifestOptions {
+        file_metadata_interner: Default::default(),
+        manifest_dir: "region/".to_string(),
+        object_store: ObjectStore::new(Fs::default().root(dir.path().to_str().unwrap())).unwrap(),
+        compress_type: CompressionType::Uncompressed,
+        checkpoint_distance: 1,
+        remove_file_options: Default::default(),
+        manifest_cache: None,
+        conditional_publication: false,
+    };
+    let mut manager = RegionManifestManager::new(
+        Arc::new(basic_region_metadata()),
+        42,
+        options.clone(),
+        FormatType::PrimaryKey,
+        false,
+        &Default::default(),
+    )
+    .await
+    .unwrap();
+    assert_eq!(42, manager.manifest().flushed_entry_id);
+    // The checkpoint replaces version 0, which holds the initial edit.
+    for _ in 0..3 {
+        manager.update(nop_action(), false).await.unwrap();
+        wait_for_manifest_checkpoint(&manager).await;
+    }
+    assert!(
+        manager
+            .store()
+            .load_last_checkpoint()
+            .await
+            .unwrap()
+            .is_some()
+    );
+    manager.stop().await;
+
+    let reopened = RegionManifestManager::open(options, &Default::default())
+        .await
+        .unwrap()
+        .unwrap();
+    assert_eq!(42, reopened.manifest().flushed_entry_id);
+}
```

**File**: `src/mito2/src/memtable/simple_bulk_memtable.rs` (modified, +29/-0)
```diff
@@ -339,6 +339,7 @@ impl Memtable for SimpleBulkMemtable {
     }
 
     fn freeze(&self) -> error::Result<()> {
+        self.alloc_tracker.done_allocating();
         self.series.write().unwrap().freeze(&self.region_metadata);
         Ok(())
     }
@@ -523,6 +524,34 @@ mod tests {
         KeyValues::new(metadata, mutation).unwrap()
     }
 
+    #[test]
+    fn test_freeze_releases_mutable_usage() {
+        use crate::flush::WriteBufferManager;
+
+        let manager = Arc::new(crate::flush::WriteBufferManagerImpl::new(1 << 30));
+        let memtable = SimpleBulkMemtable::new(
+            1,
+            new_test_metadata(),
+            Some(manager.clone()),
+            false,
+            MergeMode::LastRow,
+        );
+        let rows = [(1, 1.0, "a".to_string())];
+        memtable
+            .write(&build_key_values(memtable.schema(), 0, &rows, OpType::Put))
+            .unwrap();
+        let used = manager.memory_usage();
+        assert!(used > 0);
+        assert_eq!(used, manager.mutable_usage());
+
+        memtable.freeze().unwrap();
+        assert_eq!(0, manager.mutable_usage());
+        assert_eq!(used, manager.memory_usage());
+
+        drop(memtable);
+        assert_eq!(0, manager.memory_usage());
+    }
+
     #[test]
     fn test_min_sequence_covers_single_and_batch_writes_and_fork() {
         let memtable = new_test_memtable(true, MergeMode::LastNonNull);
```

**File**: `src/mito2/src/read/scan_util.rs` (modified, +4/-1)
```diff
@@ -1982,8 +1982,11 @@ pub fn build_flat_file_range_scan_stream(
             let Some(mut reader) = range
                 .flat_reader_with_prefetched(
                     match stream_ctx.input.series_row_selector {
+                        // A newer source of a non-append region may delete the file's last
+                        // row, so only append regions can pick it before the merge.
                         Some(TimeSeriesRowSelector::LastRow { after_merge: false })
-                            if stream_ctx.input.sequence_range.is_none() =>
+                            if stream_ctx.input.append_mode
+                                && stream_ctx.input.sequence_range.is_none() =>
                         {
                             stream_ctx.input.series_row_selector
                         }
```

**File**: `src/mito2/src/sst/index.rs` (modified, +57/-1)
```diff
@@ -162,7 +162,7 @@ pub(crate) fn trigger_index_background_download(
             file_id.file_id(),
             FileType::Puffin(file_id.version),
         );
-        let remote_path = path_factory.build_index_file_path(file_id.file_id);
+        let remote_path = path_factory.build_index_file_path_with_version(*file_id);
         file_cache.maybe_download_background(
             index_key,
             remote_path,
@@ -5691,4 +5691,60 @@ mod tests {
             assert!(!scheduler.region_status.contains_key(&region_id));
         }
     }
+
+    #[tokio::test]
+    async fn test_background_download_fetches_the_versioned_index() {
+        let local = common_test_util::temp_dir::create_temp_dir("");
+        let file_cache = Arc::new(crate::cache::file_cache::FileCache::new(
+            crate::cache::test_util::new_fs_store(local.path().to_str().unwrap()),
+            ReadableSize::mb(16),
+            None,
+            None,
+            true,
+        ));
+        let store = ObjectStore::new(Memory::default()).unwrap();
+        let path_factory = RegionFilePathFactory::new(
+            "table".to_string(),
+            store_api::region_request::PathType::Bare,
+        );
+        let index_id =
+            RegionIndexId::new(RegionFileId::new(RegionId::new(1, 1), FileId::random()), 2);
+        let v0 = vec![0u8; 64];
+        let v2 = vec![2u8; 32];
+        store
+            .write(&path_factory.build_index_file_path(index_id.file_id), v0)
+            .await
+            .unwrap();
+        store
+            .write(
+                &path_factory.build_index_file_path_with_version(index_id),
+                v2.clone(),
+            )
+            .await
+            .unwrap();
+
+        trigger_index_background_download(
+            Some(&file_cache),
+            &index_id,
+            Some(v2.len() as u64),
+            &path_factory,
+            &store,
+        );
+        let key = IndexKey::new(
+            index_id.region_id(),
+            index_id.file_id(),
+            FileType::Puffin(2),
+        );
+        let reader = tokio::time::timeout(std::time::Duration::from_secs(10), async {
+            loop {
+                if let Some(reader) = file_cache.reader(key).await {
+                    break reader;
+                }
+                tokio::time::sleep(std::time::Duration::from_millis(10)).await;
+            }
+        })
+        .await
+        .unwrap();
+        assert_eq!(v2, reader.read(..).await.unwrap().to_vec());
+    }
 }
```

#### Recent Merged Pull Requests:
- **PR #11689** (2026-12-27): fix(query): apply an inner ORDER BY .. LIMIT across all partitions [Backport release/v1.4] (@killme2008)
- **PR #11688** (2026-12-27): perf(mito2): pick last rows before the merge when no file deletes them [Backport release/v1.4] (@killme2008)
- **PR #11684** (2026-12-27): fix(meta): fix COMMENT ON recovery, reconciliation rescans and DDL panics [Backport release/v1.4] (@killme2008)
- **PR #11683** (2026-12-27): fix(query): apply an inner ORDER BY .. LIMIT across all partitions (@killme2008)
- **PR #11680** (2026-12-27): perf(mito2): pick last rows before the merge when no file deletes them (@killme2008)
- **PR #11679** (2026-12-27): fix(mito2): fix five read, write buffer, WAL, index cache and manifest bugs [Backport release/v1.4] (@killme2008)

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

## X. meta): fix COMMENT ON recovery, reconciliation rescans and DDL panics

**RULE**:
When implementing operations in `src/common/meta/src/ddl/alter_database.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GreptimeTeam/greptimedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7a13e484`: meta): fix COMMENT ON recovery, reconciliation rescans and DDL panics. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/common/meta/src/ddl/alter_database.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use snafu::{OptionExt, ResultExt, ensure};
use crate::error::{InvalidProtoMsgSnafu, Result, SchemaNotFoundSnafu};
            kind: AlterDatabaseKind::try_from(task.alter_expr.kind.context(
                InvalidProtoMsgSnafu {
                    err_msg: "missing alter database kind",
                },
            )?)?,
    use api::v1::AlterDatabaseExpr;

    use crate::ddl::alter_database::{AlterDatabaseData, build_new_schema_value};
    use crate::error::Error;
        AlterDatabaseKind, AlterDatabaseTask, SetDatabaseOption, SetDatabaseOptions,
        UnsetDatabaseOption, UnsetDatabaseOptions,
    #[test]
    fn test_alter_database_task_without_kind_is_rejected() {
        let task = AlterDatabaseTask {
            alter_expr: AlterDatabaseExpr {
                catalog_name: "greptime".to_string(),
                schema_name: "public".to_string(),
                kind: None,
            },
        };
        let err = AlterDatabaseData::new(task).unwrap_err();
        assert!(matches!(err, Error::InvalidProtoMsg { .. }), "{err:?}");
    }

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use snafu::{ResultExt, ensure};
use crate::error::{Result, SchemaNotFoundSnafu};
            kind: AlterDatabaseKind::try_from(task.alter_expr.kind.unwrap())?,
    use crate::ddl::alter_database::build_new_schema_value;
        AlterDatabaseKind, SetDatabaseOption, SetDatabaseOptions, UnsetDatabaseOption,
        UnsetDatabaseOptions,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7a13e484` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
