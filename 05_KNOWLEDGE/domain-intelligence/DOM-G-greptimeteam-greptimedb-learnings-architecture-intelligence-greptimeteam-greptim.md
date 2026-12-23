# Domain G — Architecture Intelligence: Architecture Intelligence: greptimeteam-greptimedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "greptimeteam-greptimedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T00:31:37.280Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-greptimeteam-greptimedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [greptimeteam-greptimedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T00:31:37.280Z`  
> **Learning ID**: `LEARN-EVO-greptimeteam-greptimedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from greptimeteam-greptimedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/greptimeteam-greptimedb-learnings.md`  
> **Source**: github ([https://github.com/GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb))  
> **Source Version**: `abca41ec`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T00:31:26.076Z  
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
> **Harvest Timestamp**: 2026-12-23T00:31:26.069Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GreptimeTeam/greptimedb`
- **Description**: The open-source observability database. One columnar engine for metrics, logs, and traces, on object storage.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6911 stars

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
- **Issue #11544** (2026-12-22): **perf(promql): locate a single instant candidate by binary search**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion  No prior issue  ## What's changed and what's your intention?  ### Problem  `select_instants` advances a cursor through earlier timestamps even when only one evaluation point can select a sample.  ### Change  For a single candidate point with positive lookback and dense fields, use `partition_point` on the ordered timestamps to locate the last sample at or before the offset-adjusted point. Check the exclusive lower bound and staleness at that row.  ### Constraints  Zero lookback retains all non-stale exact matches, including duplicates. Chunked fields and multiple candidate points keep the existing loop. This does not change storage reads or reduce the number of samples sent by a region.  ### Verification  - `rustfmt --check` and `git diff --check` passed. - Added tests for duplicate timestamps, offset, lookback boundaries, stale floats and histograms, and candidate sample inspection on a 5,000-row axis. The dense case asserts exactly one candidate read. - `mbx nextest run -p promql --retries 0` on 11b800016ac: 1,414 passed, 1 skipped. - A separate local comparison against the previous cursor implementation returned identical indices and timestamps in all 27 cases. - End-to-end latency and workspace lint checks are not verified.  ## PR Checklist Please convert it to a draft if some of the following conditions are not met.    - [ ] I ha
  **Post-Mortem & Fix Analysis**:
  > <!-- pr-open-limit --> > [!WARNING] > @discord9 has **44** open non-draft pull requests in this repository, over the limit of **5**.  Review is the scarcest resource here. Please land or close some of these before pushing this one forward.  - [PR 9463: fix\(flow\)\: clean up cross\-mode replacements without checker deadlocks](https://redirect.github.com/GreptimeTeam/greptimedb/pull/9463) - [PR 9496: test\: query option regressions separate from capability](https://redirect.github.com/GreptimeTeam/greptimedb/pull/9496) - [PR 10325: fix\(mito2\)\: keep old SSTs prunable when the partition column is missing](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10325) - [PR 10327: ci\: require the DataFusion pin to live on a merged fork branch](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10327) - [PR 10334: fix\(json\)\: encode JSON text into jsonb at the write boundary](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10334) - [PR 10533: feat\(query\)\: add table\

- **Issue #11543** (2026-12-22): **perf(promql): skip native scans for impossible missing-label matchers**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion  No prior issue  ## What's changed and what's your intention?  ### Problem  A missing label has the value `""` in PromQL. A selector such as `metric{missing=~".+"}` can still scan the table even though no series can match.  ### Change  For a named selector, the native planner checks the resolved scan schema and the matcher's empty-string semantics. It uses a typed empty input for the selector when a shared matcher rules out the table or every alternative is impossible. The empty input keeps the resolved table’s field layout. The first known layout still names the output time column. Each scan filters on its own time index.  ### Constraints  A nullable column is not a missing column. A matcher that accepts the empty string cannot rule out the scan by itself.  ### Verification  - Formatting and `git diff --check` passed. - `mbx nextest run -p query --retries 0` on 4e85a253027: all 1,462 tests passed. The set-operation test checks that only `other_metric` on the right is scanned. Other cases cover nullable labels, alternatives, shared physical tables, field layouts, `absent()` and `count()`. - The planner regression for `lhs{missing!=""} or rhs` failed before the time column fix (`event_ts` instead of `ts`) and passed afterward. Only the right table is scanned, using `event_ts`. - A local Narthex standalone run passed all 35 checks, inclu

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

### Incident Patch 1: `aebc328f` (2026-12-22)
**Commit Message**: fix(common-meta): drop a logical table's region on the current leader (#11410)

* fix(common-meta): drop a logical table's region on the current leader

A drop of a metric engine logical table sent its Drop to the datanode that
led the physical region when the procedure started, also on every retry.
After a region migration or failover that datanode answers success without
having the region, so DROP TABLE succeeded while the new leader kept it, and
the physical table could not be dropped any more.

Every attempt now loads the route of the physical table and holds its table
lock until the datanodes answer, so the leader can't change in between. It
is retried while a region has no leader or its leader is downgrading.

The physical regions outlive the logical table, so its drop neither
registers dropping guards for them nor deregisters their failure detectors.

Signed-off-by: jeremyhi <[REDACTED_EMAIL]>

* fix(common-meta): keep the reloaded routes of a logical drop local

An attempt to drop a logical table's region passes the current routes of the
physical table to the datanode requests and leaves the stored routes as they
are. If the physical route is gone at a later attempt, that a

**File**: `src/common/meta/src/ddl/drop_table.rs` (modified, +81/-9)
```diff
@@ -157,7 +157,13 @@ impl DropTableProcedure {
     }
 
     /// Register dropping regions if doesn't exist.
+    ///
+    /// Dropping a logical table keeps the physical regions and their route, so it registers none.
     fn register_dropping_regions(&mut self) -> Result<()> {
+        if self.data.parent_physical_table_id().is_some() {
+            return Ok(());
+        }
+
         let dropping_regions = operating_leader_region_roles(&self.data.physical_region_routes);
 
         if !self.dropping_regions.is_empty() {
@@ -284,8 +290,63 @@ impl DropTableProcedure {
         Ok(Status::executing(true))
     }
 
-    pub async fn on_datanode_drop_regions(&mut self, retrying: bool) -> Result<Status> {
-        if retrying {
+    /// Returns the current region routes of the physical table of a logical table, or the stored
+    /// ones with current addresses if the physical table has no route.
+    ///
+    /// Returns a retryable error if the physical table has a route in which a region has no leader
+    /// or its leader is downgrading.
+    async fn current_region_routes(&self, physical_table_id: TableId) -> Result<Vec<RegionRoute>> {
+        let storage = self
+            .context
+            .table_metadata_manager
+            .table_route_manager()
+            .table_route_storage();
+        let Some(table_route) = storage.get(physical_table_id).await? else {
+            // The physical table is being dropped too.
+            let mut region_routes = self.data.physical_region_routes.clone();
+            storage.remap_region_routes(&mut region_routes).await?;
+            return Ok(region_routes);
+        };
+        if let Some(route) = table_route
+            .region_routes()?
+            .iter()
+            .find(|route| route.leader_peer.is_none() || route.is_leader_downgrading())
+        {
+            let err_msg = format!("Region {} has no active leader", route.region.id);
+            return Err(error::Error::retry_later(
+                error::UnexpectedSnafu { err_msg }.build(),
+            ));
+        }
+        Ok(table_route.into_physical_table_route().region_routes)
+    }
+
+    /// Drops the leader regions on datanodes, then closes the follower regions on a best-effort
+    /// basis. A soft drop closed its regions in an earlier step and sends nothing here.
+    ///
+    /// For a logical table, the leaders come from the current route of its physical table, or from
+    /// the stored one if the physical table has no route. [`TableLock::Read`] of the physical
+    /// table, acquired through `ctx`, is held until the datanodes answer, so its leaders don't
+    /// change in the meantime. For any other table, the leaders come from the stored route, whose
+    /// peer addresses are refreshed if `retrying`.
+    ///
+    /// Retry:
+    /// - If a region of the physical table has no leader or its leader is downgrading (for logical
+    ///   table).
+    /// - If dropping a leader region returns a retryable error.
+    pub async fn on_datanode_drop_regions(
+        &mut self,
+        ctx: &ProcedureContext,
+        retrying: bool,
+    ) -> Result<Status> {
+        let mut _route_guard = None;
+        let mut current_region_routes = None;
+        if let Some(physical_table_id) = self.data.parent_physical_table_id() {
+            // Changing the leader of a region takes the write lock, so the leaders stay the same
+            // until the datanodes answer.
+            let table_lock = TableLock::Read(physical_table_id).into();
+            _route_guard = Some(ctx.provider.acquire_lock(&table_lock).await);
+            current_region_routes = Some(self.current_region_routes(physical_table_id).await?);
+        } else if retrying {
             info!(
                 "Remapping region routes addresses for retrying drop regions for table_id: {}",
                 self.data.table_id()
@@ -317,17 +378,22 @@ impl DropTableProcedure {
             .on_drop_regions(
                 &self.context.node_manager,
                 &self.context.leader_region_registry,
-                &self.data.physical_region_routes,
+                current_region_routes
+                    .as_ref()
+                    .unwrap_or(&self.data.physical_region_routes),
                 false,
                 false,
                 false,
             )
             .await?;
-        self.context
-            .deregister_failure_detectors(convert_region_routes_to_detecting_regions(
-                &self.data.physical_region_routes,
-            ))
-            .await;
+        // The physical regions of a logical table stay under failure detection.
+        if self.data.parent_physical_table_id().is_none() {
+            self.context
+                .deregister_failure_detectors(convert_region_routes_to_detecting_regions(
+                    &self.data.physical_region_routes,
+                ))
+                .await;
+        }
 
         self.data.state = DropTableState::DeleteTombs
```

**File**: `src/common/meta/src/ddl/drop_table/executor.rs` (modified, +7/-3)
```diff
@@ -384,9 +384,13 @@ impl DropTableExecutor {
             error!(err; "Failed to close follower regions on datanodes, table_id: {}", table_id);
         }
 
-        // Deletes the leader region from registry.
-        let region_ids = operating_leader_regions(region_routes);
-        leader_region_registry.batch_delete(region_ids.into_iter().map(|(region_id, _)| region_id));
+        // Deletes the dropped leader regions from registry. The routes of a logical table name the
+        // regions of its physical table, which are not dropped.
+        let region_ids = operating_leader_regions(region_routes)
+            .into_iter()
+            .map(|(region_id, _)| region_id)
+            .filter(|region_id| region_id.table_id() == table_id);
+        leader_region_registry.batch_delete(region_ids);
 
         Ok(())
     }
```

**File**: `src/common/meta/src/ddl/tests/drop_table.rs` (modified, +234/-49)
```diff
@@ -19,7 +19,6 @@ use std::sync::Arc;
 use std::sync::atomic::{AtomicBool, Ordering};
 use std::time::Duration;
 
-#[cfg(feature = "enterprise")]
 use api::region::RegionResponse;
 use api::v1::region::{RegionRequest, region_request};
 use async_trait::async_trait;
@@ -37,7 +36,6 @@ use store_api::storage::RegionId;
 use table::metadata::TableId;
 use tokio::sync::{Mutex, mpsc};
 
-#[cfg(feature = "enterprise")]
 use crate::ddl::DdlContext;
 use crate::ddl::create_logical_tables::CreateLogicalTablesProcedure;
 #[cfg(feature = "enterprise")]
@@ -56,25 +54,25 @@ use crate::ddl::test_util::{
 #[cfg(feature = "enterprise")]
 use crate::ddl::undrop_table::UndropTableProcedure;
 use crate::ddl::{DetectingRegion, RegionFailureDetectorController, TableMetadata};
-#[cfg(feature = "enterprise")]
 use crate::error::{self, Error};
 #[cfg(feature = "enterprise")]
-use crate::key::MetadataKey;
-#[cfg(feature = "enterprise")]
 use crate::key::schema_name::SchemaNameKey;
 #[cfg(feature = "enterprise")]
 use crate::key::table_name::TableNameKey;
-use crate::key::table_route::TableRouteValue;
+use crate::key::table_route::{TableRouteKey, TableRouteValue};
+use crate::key::{MetadataKey, MetadataValue};
 #[cfg(feature = "enterprise")]
 use crate::kv_backend::KvBackend;
 use crate::kv_backend::memory::MemoryKvBackend;
 use crate::peer::Peer;
+use crate::region_registry::{LeaderRegion, LeaderRegionManifestInfo};
 use crate::rpc::ddl::DropTableTask;
 #[cfg(feature = "enterprise")]
 use crate::rpc::ddl::{PurgeDroppedTableTask, UndropTableTask};
-use crate::rpc::router::{Region, RegionRoute};
+use crate::rpc::router::{LeaderState, Region, RegionRoute};
 #[cfg(feature = "enterprise")]
-use crate::rpc::store::{BatchDeleteRequest, PutRequest};
+use crate::rpc::store::BatchDeleteRequest;
+use crate::rpc::store::PutRequest;
 use crate::test_util::{MockDatanodeManager, new_ddl_context, new_ddl_context_with_kv_backend};
 
 #[cfg(feature = "enterprise")]
@@ -564,9 +562,14 @@ async fn test_on_datanode_drop_regions() {
 
     let task = new_drop_table_task(table_name, table_id, false);
     // Drop table
-    let mut procedure = DropTableProcedure::new(task, ddl_context);
+    let mut procedure = DropTableProcedure::new(task, ddl_context.clone());
     procedure.on_prepare().await.unwrap();
-    procedure.on_datanode_drop_regions(false).await.unwrap();
+    put_leader_report(&ddl_context, RegionId::new(table_id, 1));
+    procedure
+        .on_datanode_drop_regions(&new_test_procedure_context(), false)
+        .await
+        .unwrap();
+    assert!(!has_leader_report(&ddl_context, RegionId::new(table_id, 1)));
 
     let check = |peer: Peer,
                  request: RegionRequest,
@@ -639,7 +642,10 @@ async fn test_on_datanode_drop_regions_remaps_addresses_when_retrying() {
     put_datanode_address(&ddl_context, 1, "new-leader").await;
     put_datanode_address(&ddl_context, 5, "new-follower").await;
 
-    procedure.on_datanode_drop_regions(true).await.unwrap();
+    procedure
+        .on_datanode_drop_regions(&new_test_procedure_context(), true)
+        .await
+        .unwrap();
 
     let mut peers = Vec::new();
     for _ in 0..2 {
@@ -2803,48 +2809,43 @@ async fn test_memory_region_keeper_guard_dropped_on_procedure_done() {
     let ddl_context = new_ddl_context_with_kv_backend(node_manager, kv_backend);
 
     let physical_table_id = create_physical_table(&ddl_context, "t").await;
-    let logical_table_id = create_logical_table(ddl_context.clone(), physical_table_id, "s").await;
 
-    let inner_test = |task: DropTableTask| async {
-        let mut procedure = DropTableProcedure::new(task, ddl_context.clone());
-        execute_procedure_until(&mut procedure, |p| {
-            p.data.state == DropTableState::InvalidateTableCache
-        })
-        .await;
-
-        // Ensure that after running to the state `InvalidateTableCache`(just past `DeleteMetadata`),
-        // the dropping regions should be recorded:
-        let guards = &procedure.dropping_regions;
-        assert_eq!(guards.len(), 1);
-        let (datanode_id, region_id) = (0, RegionId::new(physical_table_id, 0));
-        assert_eq!(guards[0].info(), (datanode_id, region_id));
-        assert!(
-            ddl_context
-                .memory_region_keeper
-                .contains(datanode_id, region_id)
-        );
-        let operating_regions = ddl_context
-            .memory_region_keeper
-            .extract_operating_regions(datanode_id, &HashSet::from([region_id]));
-        assert_eq!(
-            operating_regions.get(&region_id).map(|region| region.role),
-            Some(RegionRole::Leader)
-        );
+    let task = new_drop_table_task("t", physical_table_id, false);
+    let mut procedure = DropTableProcedure::new(task, ddl_context.clone());
+    execute_procedure_until(&mut procedure, |p| {
+        p.data.state == DropTableState::InvalidateTableCache
+    })
+    .await;
 
-        execute_procedure_until_done(&mut procedure).await;
+
```

**File**: `src/meta-srv/src/procedure/region_migration/update_metadata/downgrade_leader_region.rs` (modified, +60/-0)
```diff
@@ -90,12 +90,20 @@ impl UpdateMetadata {
 mod tests {
     use std::assert_matches;
     use std::collections::HashMap;
+    use std::pin::pin;
     use std::sync::Arc;
 
+    use api::v1::region::{RegionRequest, region_request};
+    use common_meta::ddl::drop_table::{DropTableProcedure, DropTableState};
+    use common_meta::ddl::test_util::datanode_handler::DatanodeWatcher;
     use common_meta::key::test_utils::new_test_table_info;
     use common_meta::peer::Peer;
+    use common_meta::rpc::ddl::DropTableTask;
     use common_meta::rpc::router::{Region, RegionRoute};
+    use common_meta::test_util::{MockDatanodeManager, new_ddl_context_with_kv_backend};
+    use common_procedure::Procedure;
     use common_procedure_test::MockContextProvider;
+    use futures::poll;
     use store_api::storage::RegionId;
 
     use crate::error::Error;
@@ -215,4 +223,56 @@ mod tests {
 
         assert!(latest_table_route.region_routes().unwrap()[0].is_leader_downgrading());
     }
+
+    #[tokio::test]
+    async fn test_downgrade_waits_for_running_drop_of_logical_table() {
+        let env = TestingEnv::new();
+        let mut ctx = env.context_factory().new_context(new_persistent_context());
+        let region_routes = vec![RegionRoute {
+            region: Region::new_test(RegionId::new(1024, 1)),
+            leader_peer: Some(Peer::empty(1)),
+            ..Default::default()
+        }];
+        env.create_physical_table_metadata(new_test_table_info(1024), region_routes.clone())
+            .await;
+        let is_downgrading = async || {
+            let storage = env.table_metadata_manager().table_route_manager();
+            let (_, route) = storage.get_physical_table_route(1024).await.unwrap();
+            route.region_routes[0].is_leader_downgrading()
+        };
+
+        // The channel is full, so the datanode does not answer until the test receives.
+        let (tx, mut rx) = tokio::sync::mpsc::channel(1);
+        tx.try_send((Peer::default(), RegionRequest::default()))
+            .unwrap();
+        let node_manager = Arc::new(MockDatanodeManager::new(DatanodeWatcher::new(tx)));
+        let ddl_context = new_ddl_context_with_kv_backend(node_manager, env.kv_backend());
+        let task = DropTableTask {
+            catalog: "greptime".to_string(),
+            schema: "public".to_string(),
+            table: "logical".to_string(),
+            table_id: 1025,
+            drop_if_exists: false,
+        };
+        let mut drop_table = DropTableProcedure::new(task, ddl_context);
+        drop_table.data.state = DropTableState::DatanodeDropRegions;
+        drop_table.data.physical_table_id = Some(1024);
+        drop_table.data.physical_region_routes = region_routes;
+
+        let procedure_ctx = new_procedure_context();
+        let mut drop_regions = pin!(drop_table.execute(&procedure_ctx));
+        assert!(poll!(&mut drop_regions).is_pending());
+        let state = UpdateMetadata::Downgrade;
+        let mut downgrade = pin!(state.downgrade_leader_region(&mut ctx, &procedure_ctx.provider));
+        assert!(poll!(&mut downgrade).is_pending());
+        assert!(!is_downgrading().await);
+
+        rx.recv().await.unwrap();
+        drop_regions.await.unwrap();
+        let (peer, request) = rx.recv().await.unwrap();
+        assert_eq!(peer.id, 1);
+        assert_matches!(request.body, Some(region_request::Body::Drop(_)));
+        downgrade.await.unwrap();
+        assert!(is_downgrading().await);
+    }
 }
```

**File**: `tests-integration/src/cluster.rs` (modified, +45/-7)
```diff
@@ -73,7 +73,9 @@ use uuid::Uuid;
 
 pub use self::registration::wait_for_datanode_registration;
 pub use self::transport::DatanodeRpcStats;
-use crate::cluster::transport::{ActiveDoGet, build_datanode_clients, create_datanode_client};
+use crate::cluster::transport::{
+    ActiveDoGet, build_datanode_clients, create_datanode_client, create_offline_client,
+};
 use crate::test_util::{
     self, FileDirGuard, StorageType, TestGuard, create_datanode_opts,
     create_tmp_dir_and_datanode_opts,
@@ -205,6 +207,13 @@ impl GreptimeDbCluster {
 
         regions
     }
+
+    fn datanode_options(&self, node_id: DatanodeId) -> &DatanodeOptions {
+        self.datanode_options
+            .iter()
+            .find(|options| options.node_id == Some(node_id))
+            .unwrap()
+    }
 }
 
 pub struct GreptimeDbClusterBuilder {
@@ -232,6 +241,7 @@ pub struct GreptimeDbClusterBuilder {
     frontend_real_datanode_grpc: bool,
     query_options: query::options::QueryOptions,
     otlp_store_exemplars: bool,
+    region_failover: bool,
 }
 
 impl GreptimeDbClusterBuilder {
@@ -278,9 +288,18 @@ impl GreptimeDbClusterBuilder {
             frontend_real_datanode_grpc: false,
             query_options: query::options::QueryOptions::default(),
             otlp_store_exemplars: false,
+            region_failover: false,
         }
     }
 
+    /// Enables region failover with the default failure detector, which starts right away instead
+    /// of after the default initialization delay.
+    #[must_use]
+    pub fn with_region_failover(mut self) -> Self {
+        self.region_failover = true;
+        self
+    }
+
     /// Enables or disables OTLP exemplar persistence for frontends in this cluster.
     #[must_use]
     pub fn with_otlp_store_exemplars(mut self, store_exemplars: bool) -> Self {
@@ -456,6 +475,8 @@ impl GreptimeDbClusterBuilder {
             },
             gc: self.metasrv_gc_config.clone(),
             event_recorder: self.event_recorder_options.clone(),
+            enable_region_failover: self.region_failover,
+            region_failure_detector_initialization_delay: Duration::ZERO,
             ..Default::default()
         };
 
@@ -561,12 +582,29 @@ impl GreptimeDbClusterBuilder {
         let mut old = cluster.datanode_instances.remove(&node_id).unwrap();
         old.shutdown().await.unwrap();
         drop(old);
-        let options = cluster
-            .datanode_options
-            .iter()
-            .find(|options| options.node_id == Some(node_id))
-            .unwrap()
-            .clone();
+        self.start_datanode(cluster, node_id).await;
+    }
+
+    /// Takes one in-process datanode offline: new requests to it fail to connect. Returns the
+    /// datanode, which the caller has to stop.
+    pub async fn disconnect_datanode(
+        &self,
+        cluster: &mut GreptimeDbCluster,
+        node_id: DatanodeId,
+    ) -> Datanode {
+        assert!(!self.real_datanode_grpc_addr);
+        let addr = cluster.datanode_options(node_id).grpc.server_addr.clone();
+        let client = create_offline_client(&addr);
+        cluster
+            .datanode_clients
+            .insert_client(Peer::new(node_id, addr), client)
+            .await;
+        cluster.datanode_instances.remove(&node_id).unwrap()
+    }
+
+    /// Starts a datanode that is offline and connects the shared client pool to it.
+    pub async fn start_datanode(&self, cluster: &mut GreptimeDbCluster, node_id: DatanodeId) {
+        let options = cluster.datanode_options(node_id).clone();
         let instance = self
             .create_datanode(options.clone(), cluster.metasrv_connection.clone())
             .await;
```

**File**: `tests-integration/src/cluster/transport.rs` (modified, +16/-0)
```diff
@@ -250,6 +250,22 @@ pub(crate) async fn create_datanode_client(
     )
 }
 
+/// Creates a client of a datanode that refuses connections.
+pub(crate) fn create_offline_client(addr: &str) -> Client {
+    let channel_manager = ChannelManager::new();
+    channel_manager
+        .reset_with_connector(
+            addr,
+            service_fn(|_| async {
+                Err::<TokioIo<tokio::io::DuplexStream>, _>(std::io::Error::from(
+                    std::io::ErrorKind::ConnectionRefused,
+                ))
+            }),
+        )
+        .unwrap();
+    Client::with_query_and_control_managers(channel_manager.clone(), channel_manager, [addr])
+}
+
 /// Counts Flight `DoGet` requests received by the wrapped server.
 #[derive(Clone)]
 struct CountRequests<S> {
```

**File**: `tests-integration/tests/drop_table_region_move.rs` (added, +304/-0)
```diff
@@ -0,0 +1,304 @@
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
+//! `DROP TABLE` of a metric engine logical table while its physical region moves to another
+//! datanode.
+
+use std::sync::Arc;
+use std::time::Duration;
+
+use async_trait::async_trait;
+use common_meta::key::datanode_table::DatanodeTableKey;
+use common_meta::lock_key::RemoteWalLock;
+use common_meta::peer::Peer;
+use common_procedure::{
+    Context, LockKey, Procedure, ProcedureContext, ProcedureWithId, Result as ProcedureResult,
+    Status,
+};
+use common_query::Output;
+use common_test_util::temp_dir::create_temp_dir;
+use common_wal::config::kafka::common::{KafkaConnectionConfig, KafkaTopicConfig};
+use common_wal::config::kafka::{DatanodeKafkaConfig, MetasrvKafkaConfig};
+use common_wal::config::{DatanodeWalConfig, MetasrvWalConfig};
+use common_wal::maybe_skip_kafka_integration_test;
+use common_wal::options::WalOptions;
+use frontend::instance::Instance;
+use meta_srv::procedure::region_migration::{
+    RegionMigrationProcedureTask, RegionMigrationTriggerReason,
+};
+use servers::error::Result as ServerResult;
+use store_api::storage::RegionId;
+use tests_integration::cluster::migration::wait_for_region_leader_change;
+use tests_integration::cluster::{GreptimeDbCluster, GreptimeDbClusterBuilder};
+use tests_integration::test_util::{
+    PEER_PLACEHOLDER_ADDR, StorageType, TempDirGuard, execute_sql, get_test_store_config,
+    try_execute_sql,
+};
+use tokio::sync::Barrier;
+use tokio::task::JoinHandle;
+use uuid::Uuid;
+
+const WAIT_TIMEOUT: Duration = Duration::from_secs(60);
+
+/// Two datanodes with shared storage, and the logical tables `t1` and `t2` on the table `phy`.
+struct TestCluster {
+    builder: GreptimeDbClusterBuilder,
+    cluster: GreptimeDbCluster,
+    instance: Arc<Instance>,
+    /// The only region of `phy`.
+    physical: RegionId,
+    /// The only region of `t1`.
+    logical: RegionId,
+    /// The datanode that leads the regions at first.
+    source: u64,
+    _storage_guard: TempDirGuard,
+}
+
+impl TestCluster {
+    async fn start() -> Self {
+        let connection = KafkaConnectionConfig {
+            broker_endpoints: common_wal::test_util::get_kafka_endpoints(),
+            ..Default::default()
+        };
+        let (store_config, storage_guard) = get_test_store_config(&StorageType::File);
+        let builder = GreptimeDbClusterBuilder::new("drop-table-region-move")
+            .await
+            .with_datanodes(2)
+            .with_store_config(store_config)
+            .with_shared_home_dir(Arc::new(create_temp_dir("drop-table-region-move")))
+            .with_region_failover()
+            .with_metasrv_wal_config(MetasrvWalConfig::Kafka(MetasrvKafkaConfig {
+                connection: connection.clone(),
+                kafka_topic: KafkaTopicConfig {
+                    num_topics: 1,
+                    topic_name_prefix: Uuid::new_v4().to_string(),
+                    ..Default::default()
+                },
+                ..Default::default()
+            }))
+            .with_datanode_wal_config(DatanodeWalConfig::Kafka(DatanodeKafkaConfig {
+                connection,
+                ..Default::default()
+            }));
+        let cluster = builder.build(false).await;
+        let instance = cluster.fe_instance().clone();
+        for sql in [
+            "CREATE TABLE phy (ts TIMESTAMP TIME INDEX, val DOUBLE) ENGINE = metric WITH ('physical_metric_table' = '')",
+            "CREATE TABLE t1 (ts TIMESTAMP TIME INDEX, val DOUBLE, host STRING PRIMARY KEY) ENGINE = metric WITH ('on_physical_table' = 'phy')",
+            "CREATE TABLE t2 (ts TIMESTAMP TIME INDEX, val DOUBLE, job STRING PRIMARY KEY) ENGINE = metric WITH ('on_physical_table' = 'phy')",
+        ] {
+            execute_sql(&instance, sql).await;
+        }
+        let mut test = Self {
+            physical: find_region(&instance, "phy").await.unwrap(),
+            logical: find_region(&instance, "t1").await.unwrap(),
+            source: 0,
+            builder,
+            cluster,
+            instance,
+            _storage_guard: storage_guard,
+        };
+        test.source = test.leader().await.0;
+        assert!(test.has_region(test.source, test.logical));
+        test
+    }
+
+    /// Returns the datanode that leads the physical region and whether it is being downgraded.
+    async fn leader(&self) -> (u64, bool) {
+        let 
```

**File**: `tests-integration/tests/main.rs` (modified, +1/-0)
```diff
@@ -20,6 +20,7 @@ mod copy_database_schema_evolution;
 mod database_ddl_event;
 mod dict_groupby_sst;
 mod drain_datanode;
+mod drop_table_region_move;
 mod event_recorder_test_util;
 #[macro_use]
 mod grpc;
```

---

### Incident Patch 2: `803cac9e` (2026-12-22)
**Commit Message**: fix(datanode): answer a drop of a deregistering region with RegionBusy (#11392)

* fix(datanode): answer a drop of a deregistering region with RegionBusy

A Drop that reached the datanode while an earlier Drop or Close of the
same region was still running was answered as done without calling the
engine. When the metasrv retried a slow Drop after its RPC deadline, the
drop procedure finished even though the first Drop could still fail,
leaving the region behind.

Return the retryable RegionBusy for such a Drop instead. A Close of a
deregistering region and a Drop or Close of an absent region still
return success at once.

Signed-off-by: jeremyhi <[REDACTED_EMAIL]>

* fix(datanode): leave logical regions of other requests to a physical deregistration

A physical Drop or Close captured every registered logical region and,
on failure, put the captured statuses back. A logical region whose own
Drop was in flight was captured as Deregistering; if that Drop finished
before the physical request failed, the rollback put the region back as
Deregistering, and every later Drop of it got RegionBusy.

Capture and mark only Ready logical regions. A Registering or
Deregistering one belongs to anot

**File**: `src/datanode/src/region_server.rs` (modified, +306/-34)
```diff
@@ -1756,11 +1756,17 @@ impl RegionServerInner {
                     })?
                     .clone(),
             },
-            RegionChange::Deregisters => match current_region_status {
+            RegionChange::Close | RegionChange::Drop => match current_region_status {
                 Some(status) => match status.clone() {
                     RegionEngineWithStatus::Registering(_) => {
                         return error::RegionBusySnafu { region_id }.fail();
                     }
+                    // An earlier drop may still fail, so a later drop must not report success.
+                    RegionEngineWithStatus::Deregistering(_)
+                        if matches!(region_change, RegionChange::Drop) =>
+                    {
+                        return error::RegionBusySnafu { region_id }.fail();
+                    }
                     RegionEngineWithStatus::Deregistering(_) => {
                         return Ok(CurrentEngine::EarlyReturn(0));
                     }
@@ -2054,7 +2060,7 @@ impl RegionServerInner {
                 .collect::<Result<Vec<_>>>()?,
             BatchRegionDdlRequest::Drop(requests) => requests
                 .iter()
-                .map(|(region_id, _)| (*region_id, RegionChange::Deregisters))
+                .map(|(region_id, _)| (*region_id, RegionChange::Drop))
                 .collect::<Vec<_>>(),
             BatchRegionDdlRequest::Alter(requests) => requests
                 .iter()
@@ -2145,7 +2151,8 @@ impl RegionServerInner {
                 let attribute = parse_region_attribute(&clean_up.engine, &clean_up.options)?;
                 RegionChange::OfflineCleanup(attribute)
             }
-            RegionRequest::Close(_) | RegionRequest::Drop(_) => RegionChange::Deregisters,
+            RegionRequest::Close(_) => RegionChange::Close,
+            RegionRequest::Drop(_) => RegionChange::Drop,
             RegionRequest::Put(_) | RegionRequest::Delete(_) | RegionRequest::BulkInserts(_) => {
                 RegionChange::Ingest
             }
@@ -2166,7 +2173,7 @@ impl RegionServerInner {
             CurrentEngine::EarlyReturn(rows) => return Ok(RegionResponse::new(rows)),
         };
 
-        let logical_regions = if matches!(region_change, RegionChange::Deregisters) {
+        let logical_regions = if matches!(region_change, RegionChange::Close | RegionChange::Drop) {
             self.prepare_logical_regions_for_deregistration(&engine, region_id)
         } else {
             Vec::new()
@@ -2185,12 +2192,8 @@ impl RegionServerInner {
         match result {
             Ok(result) => {
                 for (logical_region, _) in logical_regions {
-                    self.set_region_status_ready(
-                        logical_region,
-                        engine.clone(),
-                        RegionChange::Deregisters,
-                    )
-                    .await?;
+                    self.set_region_status_ready(logical_region, engine.clone(), region_change)
+                        .await?;
                 }
                 // Sets corresponding region status to ready.
                 self.set_region_status_ready(region_id, engine.clone(), region_change)
@@ -2204,8 +2207,10 @@ impl RegionServerInner {
                 })
             }
             Err(err) => {
-                for (logical_region, status) in logical_regions {
-                    self.region_map.insert(logical_region, status);
+                for (logical_region, claimed) in logical_regions {
+                    if let Some(status) = claimed {
+                        self.region_map.insert(logical_region, status);
+                    }
                 }
                 // Removes the region status if the operation fails.
                 self.unset_region_status(region_id, &engine, region_change);
@@ -2259,7 +2264,7 @@ impl RegionServerInner {
                     RegionEngineWithStatus::Registering(engine.clone()),
                 );
             }
-            RegionChange::Deregisters => {
+            RegionChange::Close | RegionChange::Drop => {
                 self.region_map.insert(
                     region_id,
                     RegionEngineWithStatus::Deregistering(engine.clone()),
@@ -2281,7 +2286,7 @@ impl RegionServerInner {
                 self.region_map.remove(&region_id);
                 self.initializing_regions.remove(&region_id);
             }
-            RegionChange::Deregisters => {
+            RegionChange::Close | RegionChange::Drop => {
                 self.region_map
                     .insert(region_id, RegionEngineWithStatus::Ready(engine.clone()));
             }
@@ -2325,7 +2330,7 @@ impl RegionServerInner {
                     }
                 }
             }
-            RegionChange::Deregisters => {
+            RegionChange::Close | RegionChange::Drop => {
                 info!("Region {region_id} is deregistered from engine {engine_type}");
                 self.region_ma
```

---

### Incident Patch 3: `76963b55` (2026-12-22)
**Commit Message**: fix(mito2): remove stale query counters when regions close (#11290)

* fix(mito2): clear query load counters when a region leaves service

MergeScan labels its counters with the Display form of RegionId. Removing the numeric label left both series registered in the same process.

Remove the matching series on close, drop and worker shutdown. A stale instance may outlive a reopen, so its destructor must not erase the counters for the current owner. Exercise both counters across a close, reopen, late release, drop and engine shutdown with another region as a control.

Signed-off-by: 冰水泡枸杞 <[REDACTED_EMAIL]>

* fix(mito): preserve region query counters on live replacement

Use the existing RegionId display label through a shared helper for
MergeScan emission and Mito cleanup. Exercise a same-ID follower
catchup/reopen and assert both counters survive the replacement.
Preserve the separate MergeScan test IDs already on main from #11292.

Validated the Mito region lifecycle and live replacement tests and the
query_load tests on the rebased tree. Full workspace CI was not run.

Signed-off-by: 冰水泡枸杞 <[REDACTED_EMAIL]>

---------

Signed-off-by: 冰水泡枸杞 <[REDACTED_EMAIL]>

**File**: `src/mito2/src/engine/basic_test.rs` (modified, +125/-0)
```diff
@@ -2404,6 +2404,131 @@ async fn test_manifest_scan_table_filter() {
     drop(guard);
 }
 
+#[tokio::test]
+async fn test_region_query_load_metrics_lifecycle() {
+    use prometheus::core::Collector;
+    use store_api::metrics::{REGION_LABEL, REGION_QUERY_CPU_TIME, REGION_QUERY_SCANNED_BYTES};
+    use store_api::region_request::{RegionCloseRequest, RegionDropRequest};
+
+    let mut env = TestEnv::with_prefix("query-load-metrics").await;
+    let engine = env.create_engine(MitoConfig::default()).await;
+    let region_id = RegionId::new(u32::MAX, 71);
+    let other_id = RegionId::new(u32::MAX, 72);
+    let request = CreateRequestBuilder::new().build();
+    let record_load = |id: RegionId| {
+        // MergeScan exports the Display form of the physical region ID.
+        let label = id.to_string();
+        for counter in [&*REGION_QUERY_CPU_TIME, &*REGION_QUERY_SCANNED_BYTES] {
+            counter.with_label_values(&[&label]).inc();
+        }
+    };
+    let assert_present = |id: RegionId, expected: bool| {
+        let label = id.to_string();
+        for counter in [&*REGION_QUERY_CPU_TIME, &*REGION_QUERY_SCANNED_BYTES] {
+            // Looking up a counter by label would recreate a removed series.
+            let present = counter.collect().iter().any(|family| {
+                family.get_metric().iter().any(|metric| {
+                    metric
+                        .get_label()
+                        .iter()
+                        .any(|pair| pair.name() == REGION_LABEL && pair.value() == label)
+                })
+            });
+            assert_eq!(present, expected, "{label}");
+        }
+    };
+    for id in [region_id, other_id] {
+        engine
+            .handle_request(id, RegionRequest::Create(request.clone()))
+            .await
+            .unwrap();
+        record_load(id);
+        assert_present(id, true);
+    }
+
+    let old_region = engine.get_region(region_id).unwrap();
+    engine
+        .handle_request(
+            region_id,
+            RegionRequest::Close(RegionCloseRequest::default()),
+        )
+        .await
+        .unwrap();
+    assert_present(region_id, false);
+    assert_present(other_id, true);
+
+    reopen_region(&engine, region_id, request.table_dir, true, HashMap::new()).await;
+    record_load(region_id);
+    drop(old_region);
+    assert_present(region_id, true);
+
+    engine
+        .handle_request(
+            region_id,
+            RegionRequest::Drop(RegionDropRequest {
+                fast_path: false,
+                force: false,
+                partial_drop: false,
+            }),
+        )
+        .await
+        .unwrap();
+    assert_present(region_id, false);
+    assert_present(other_id, true);
+    engine.stop().await.unwrap();
+    assert_present(other_id, false);
+}
+
+#[tokio::test]
+async fn test_region_query_load_metrics_survive_live_replacement() {
+    use store_api::metrics::{
+        REGION_QUERY_CPU_TIME, REGION_QUERY_SCANNED_BYTES, region_query_load_label,
+    };
+    use store_api::region_request::RegionCatchupRequest;
+
+    let mut env = TestEnv::with_prefix("query-load-replacement").await;
+    let engine = env.create_engine(MitoConfig::default()).await;
+    let id = RegionId::new(u32::MAX, 73);
+    let request = CreateRequestBuilder::new().build();
+    let schema = rows_schema(&request);
+    engine
+        .handle_request(id, RegionRequest::Create(request))
+        .await
+        .unwrap();
+    // A non-empty memtable makes the follower catchup reopen the live region.
+    put_rows(
+        &engine,
+        id,
+        Rows {
+            schema,
+            rows: build_rows(0, 1),
+        },
+    )
+    .await;
+    engine.set_region_role(id, RegionRole::Follower).unwrap();
+    let old = engine.get_region(id).unwrap();
+    let label = region_query_load_label(id);
+    let labels = &[label.as_str()];
+    REGION_QUERY_CPU_TIME.with_label_values(labels).inc_by(7);
+    REGION_QUERY_SCANNED_BYTES
+        .with_label_values(labels)
+        .inc_by(43);
+
+    engine
+        .handle_request(id, RegionRequest::Catchup(RegionCatchupRequest::default()))
+        .await
+        .unwrap();
+    assert!(!Arc::ptr_eq(&old, &engine.get_region(id).unwrap()));
+    drop(old);
+    // Reacquire both counters: a handle retained across removal still has its old value.
+    assert_eq!(REGION_QUERY_CPU_TIME.with_label_values(labels).get(), 7);
+    assert_eq!(
+        REGION_QUERY_SCANNED_BYTES.with_label_values(labels).get(),
+        43
+    );
+    engine.stop().await.unwrap();
+}
+
 #[tokio::test]
 async fn test_region_manifest_size_metrics_lifecycle() {
     use crate::metrics::manifest_size::remove_region_manifest_size;
```

**File**: `src/mito2/src/region.rs` (modified, +9/-9)
```diff
@@ -41,7 +41,9 @@ use store_api::ManifestVersion;
 use store_api::codec::PrimaryKeyEncoding;
 use store_api::logstore::provider::Provider;
 use store_api::metadata::RegionMetadataRef;
-use store_api::metrics::{REGION_QUERY_CPU_TIME, REGION_QUERY_SCANNED_BYTES};
+use store_api::metrics::{
+    REGION_QUERY_CPU_TIME, REGION_QUERY_SCANNED_BYTES, region_query_load_label,
+};
 use store_api::region_engine::{
     RegionManifestInfo, RegionRole, RegionStatistic, SettableRegionRoleState,
 };
@@ -559,8 +561,12 @@ impl MitoRegion {
         }
     }
 
-    fn remove_region_metrics(&self) {
-        let region_id = self.region_id.as_u64().to_string();
+    /// Remove metrics when the worker stops serving this region ID. An old
+    /// instance may outlive a reopen and must not clear the new counters on drop.
+    pub(crate) fn deactivate_region_metrics(&self) {
+        self.deactivate_region_manifest_size_metric();
+
+        let region_id = region_query_load_label(self.region_id);
         let labels = &[region_id.as_str()];
         let _ = REGION_QUERY_CPU_TIME.remove_label_values(labels);
         let _ = REGION_QUERY_SCANNED_BYTES.remove_label_values(labels);
@@ -1840,12 +1846,6 @@ impl MitoRegion {
     }
 }
 
-impl Drop for MitoRegion {
-    fn drop(&mut self) {
-        self.remove_region_metrics();
-    }
-}
-
 /// Result of publishing rebuilt index metadata to the manifest.
 #[derive(Debug)]
 pub(crate) enum IndexPublication {
```

**File**: `src/mito2/src/worker.rs` (modified, +1/-1)
```diff
@@ -2193,7 +2193,7 @@ impl<S> RegionWorkerLoop<S> {
         // Closes remaining regions.
         let regions = self.regions.list_regions();
         for region in &regions {
-            region.deactivate_region_manifest_size_metric();
+            region.deactivate_region_metrics();
             region.stop().await;
         }
         // Another engine may open these regions from the same storage after the stop. Regions
```

**File**: `src/mito2/src/worker/handle_close.rs` (modified, +1/-1)
```diff
@@ -152,7 +152,7 @@ impl<S: LogStore> RegionWorkerLoop<S> {
         self.series_index_task_state.forget_wake(region_id);
         self.granted_leases.remove(region_id);
         self.deferred_lease_work.remove(&region_id);
-        region.deactivate_region_manifest_size_metric();
+        region.deactivate_region_metrics();
         self.cancel_tail_replay(region_id);
         self.fail_region_stalled_requests_as_not_found(&region_id);
         self.reject_region_requests_as_not_found(region_id);
```

**File**: `src/mito2/src/worker/handle_drop.rs` (modified, +1/-1)
```diff
@@ -123,7 +123,7 @@ where
         self.series_index_task_state.forget_wake(region_id);
         self.granted_leases.remove(region_id);
         self.deferred_lease_work.remove(&region_id);
-        region.deactivate_region_manifest_size_metric();
+        region.deactivate_region_metrics();
         self.cancel_tail_replay(region_id);
         self.dropping_regions.insert_region(region.clone());
         // The region is no longer served once it leaves the map, so unregister its
```

**File**: `src/query/src/dist_plan/merge_scan.rs` (modified, +4/-2)
```diff
@@ -65,7 +65,9 @@ use session::context::{
     SUPPORT_FLIGHT_METRICS_BEFORE_BATCH_EXTENSION_KEY,
 };
 use store_api::metric_engine_consts::DATA_SCHEMA_TABLE_ID_COLUMN_NAME;
-use store_api::metrics::{REGION_QUERY_CPU_TIME, REGION_QUERY_SCANNED_BYTES};
+use store_api::metrics::{
+    REGION_QUERY_CPU_TIME, REGION_QUERY_SCANNED_BYTES, region_query_load_label,
+};
 use store_api::storage::{RegionId, RegionNumber, ScanReadPolicy, TableId};
 use table::table_name::TableName;
 use tokio::sync::OnceCell;
@@ -1632,7 +1634,7 @@ fn region_scan_load(metrics: &RecordBatchMetrics) -> ReadItem {
 }
 
 fn report_region_query_load(region_id: RegionId, load: &ReadItem) {
-    let region_id = region_id.to_string();
+    let region_id = region_query_load_label(region_id);
     REGION_QUERY_CPU_TIME
         .with_label_values(&[&region_id])
         .inc_by(load.cpu_time);
```

**File**: `src/store-api/src/metrics.rs` (modified, +7/-0)
```diff
@@ -15,9 +15,16 @@
 use lazy_static::lazy_static;
 use prometheus::{HistogramVec, IntCounterVec, register_histogram_vec, register_int_counter_vec};
 
+use crate::storage::RegionId;
+
 /// Region id label.
 pub const REGION_LABEL: &str = "region_id";
 
+/// Prometheus label used to record and remove per-region query load.
+pub fn region_query_load_label(region_id: RegionId) -> String {
+    region_id.to_string()
+}
+
 lazy_static! {
     pub static ref CONVERT_REGION_BULK_REQUEST: HistogramVec = register_histogram_vec!(
         "greptime_datanode_convert_region_request",
```

#### Recent Merged Pull Requests:
- **PR #11544** (2026-12-22): perf(promql): locate a single instant candidate by binary search (@discord9)
- **PR #11543** (2026-12-22): perf(promql): skip native scans for impossible missing-label matchers (@discord9)
- **PR #11534** (2026-12-22): fix(ci): restore nightly JSONBench comparisons across busy periods (@MichaelScofield)
- **PR #11531** (2026-12-22): fix(meta): allow early repartitioning of Parquet metric tables (@WenyXu)
- **PR #11529** (2026-12-22): feat(servers): expose retry hint in HTTP error response header (@daviderli614)
- **PR #11524** (2026-12-22): perf(mito2): share manifest and SST file maps across snapshots (@WenyXu)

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

## X. common-meta): drop a logical table's region on the current leader

**RULE**:
When implementing operations in `src/common/meta/src/ddl/drop_table.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GreptimeTeam/greptimedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `aebc328f`: common-meta): drop a logical table's region on the current leader. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/common/meta/src/ddl/drop_table.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    ///
    /// Dropping a logical table keeps the physical regions and their route, so it registers none.
        if self.data.parent_physical_table_id().is_some() {
            return Ok(());
        }

    /// Returns the current region routes of the physical table of a logical table, or the stored
    /// ones with current addresses if the physical table has no route.
    ///
    /// Returns a retryable error if the physical table has a route in which a region has no leader
    /// or its leader is downgrading.
    async fn current_region_routes(&self, physical_table_id: TableId) -> Result<Vec<RegionRoute>> {
        let storage = self
            .context
            .table_metadata_manager
            .table_route_manager()
            .table_route_storage();
        let Some(table_route) = storage.get(physical_table_id).await? else {
            // The physical table is being dropped too.
            let mut region_routes = self.data.physical_region_routes.clone();
            storage.remap_region_routes(&mut region_routes).await?;
            return Ok(region_routes);
        };
        if let Some(route) = table_route
            .region_routes()?
            .iter()
     
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    pub async fn on_datanode_drop_regions(&mut self, retrying: bool) -> Result<Status> {
        if retrying {
                &self.data.physical_region_routes,
        self.context
            .deregister_failure_detectors(convert_region_routes_to_detecting_regions(
                &self.data.physical_region_routes,
            ))
            .await;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `aebc328f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
