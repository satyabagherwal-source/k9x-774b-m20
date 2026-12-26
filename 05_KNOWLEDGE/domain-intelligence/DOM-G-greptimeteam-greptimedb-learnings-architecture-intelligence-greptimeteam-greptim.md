# Domain G — Architecture Intelligence: Architecture Intelligence: greptimeteam-greptimedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "greptimeteam-greptimedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T01:40:50.935Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-greptimeteam-greptimedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [greptimeteam-greptimedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T01:40:50.935Z`  
> **Learning ID**: `LEARN-EVO-greptimeteam-greptimedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), B (Product Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from greptimeteam-greptimedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/greptimeteam-greptimedb-learnings.md`  
> **Source**: github ([https://github.com/GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb))  
> **Source Version**: `cdb8bc03`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T01:40:35.200Z  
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
> **Harvest Timestamp**: 2026-12-26T01:40:35.195Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GreptimeTeam/greptimedb`
- **Description**: The open-source observability database. One columnar engine for metrics, logs, and traces, on object storage.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6921 stars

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
- **Issue #11660** (2026-12-26): **revert(release): retain beta.2 fulltext and OTLP metric behavior**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion  Part of #11635. [Scope decision](https://github.com/GreptimeTeam/greptimedb/issues/11635#issuecomment-8071442909). Separate from the version bump in #11659.  ## What's changed and what's your intention?  ### Problem  The snapshot in #11652 changes which rows `matches()` returns and replaces Tantivy indexes. The native upgrade cases do not cover beta.2. The snapshot also rejects OTLP metric points with more than 256 distinct scalar labels in one attribute set.  ### Change  Reverse #11440, #11439, #11413, #11326 and #11412 on `release/v1.4` only. The workspace version stays at beta.2 in this PR.  The restored Tantivy reader calls `RowGroupSelection::from_row_ids`. #11586 removed that method after #11412 removed its caller. Restore the method, its two helpers and five tests from beta.2. Keep the unrelated range-selector cleanup.  Review focus:  - `src/mito2/src/read/scan_region.rs`: restore the SeqScan split condition and retain the newer time-range handling. - `src/index/src/fulltext_index`: restore Tantivy readers and writers. `Cargo.lock` restores their dependencies. - `src/servers-api/src/otlp/metrics.rs`: retain scalar conversion without flattening nested attributes. - `json2_fulltext_index.result`: retain the later `RepartitionExec` plan lines.  ### Behavior changes  | Case | Before | After | | --- | --- | --- | | `matches('terror'

- **Issue #11659** (2026-12-26): **chore(release): bump version to 1.4.0-beta.3**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion  Part of #11635. Follows #11652.  ## What's changed and what's your intention?  ### Problem  `release/v1.4` still reports `1.4.0-beta.2`. The release workflow rejects a tag that differs from the workspace version.  ### Change  Set the workspace version to `1.4.0-beta.3` and update the 81 local package entries and five qualified `substrait` references in `Cargo.lock`.  ### Verification  - `cargo metadata --locked --no-deps --format-version 1` reports all 81 packages at `1.4.0-beta.3`. - `.github/scripts/create-version.sh` with a simulated tag push returns `v1.4.0-beta.3`. - `taplo fmt --check Cargo.toml` and `git diff --check` passed. - Full Rust tests and Clippy were not run locally.  ## PR Checklist Please convert it to a draft if some of the following conditions are not met.   - [ ] I have written the necessary rustdoc comments. - [ ] I have added the necessary unit tests and integration tests. - [ ] This PR requires documentation updates. - [ ] API changes are backward compatible. - [ ] Schema or data changes are backward compatible. - [ ] This PR needs to be backported to release branches, and I have added the `backport-<target>` labels (e.g. `backport-v1.3` targets `release/v1.3`).  ## Merge timing  - [ ] Skip nightly merge  
  **Post-Mortem & Fix Analysis**:
  > <!-- pr-open-limit --> > [!WARNING] > @discord9 has **9** open non-draft pull requests in this repository, over the limit of **8**.  Review is the scarcest resource here. Please land or close some of these before pushing this one forward.  - [PR 10929: fix\(mito2\)\: protect in\-flight Narthex artifacts from GC](https://redirect.github.com/GreptimeTeam/greptimedb/pull/10929) - [PR 11006: fix\(perf\)\: report per\-iteration range\-cache hits and misses](https://redirect.github.com/GreptimeTeam/greptimedb/pull/11006) - [PR 11111: feat\(mito2\)\: use regex branches in fulltext OR pruning](https://redirect.github.com/GreptimeTeam/greptimedb/pull/11111) - [PR 11315: fix\(promql\)\: route discovery and Narthex queries to native execution](https://redirect.github.com/GreptimeTeam/greptimedb/pull/11315) - [PR 11375: fix\(mito2\)\: respect unknown file retention for dropped regions](https://redirect.github.com/GreptimeTeam/greptimedb/pull/11375) - [PR 11525: perf\(servers\)\: encode Prometheus 
  > I recommend reverting five changes from #11652 on `release/v1.4` before tagging beta.3.  - #11412, #11413, #11439 and #11440 change which rows `matches()` returns and replace Tantivy with native postings. The upgrade tests skip beta.2, leaving reads of existing indexes unverified across a rebuild. - #11326 turns nested OTLP metric attributes into labels and can increase series cardinality. The new 256-label limit per attribute set can also reject previously accepted scalar-only writes.  Please keep this PR focused on the version bump and handle the reverts separately. I posted the [release scope proposal](https://github.com/GreptimeTeam/greptimedb/issues/11635#issuecomment-8071442909) in #11635.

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

### Incident Patch 1: `286b383f` (2026-12-25)
**Commit Message**: fix(file-engine): use per-region lifecycle locks (#11612)

* fix(file-engine): use per-region lifecycle locks

Signed-off-by: Sisyphus <[REDACTED_EMAIL]>

* test(file-engine): cover region lock cleanup

Signed-off-by: Sisyphus <[REDACTED_EMAIL]>

* test(file-engine): cancel last queued region lock waiter

Signed-off-by: Sisyphus <[REDACTED_EMAIL]>

---------

Signed-off-by: Sisyphus <[REDACTED_EMAIL]>

**File**: `src/file-engine/Cargo.toml` (modified, +1/-0)
```diff
@@ -38,3 +38,4 @@ tokio.workspace = true
 [dev-dependencies]
 api.workspace = true
 common-test-util.workspace = true
+object-store = { workspace = true, features = ["testing"] }
```

**File**: `src/file-engine/src/engine.rs` (modified, +190/-12)
```diff
@@ -14,7 +14,7 @@
 
 use std::any::Any;
 use std::collections::HashMap;
-use std::sync::{Arc, RwLock};
+use std::sync::{Arc, Mutex as StdMutex, RwLock};
 use std::time::Instant;
 
 use api::region::RegionResponse;
@@ -37,7 +37,7 @@ use store_api::region_request::{
     RegionRequest, RegionRequirements,
 };
 use store_api::storage::{RegionId, ScanRequest, SequenceNumber};
-use tokio::sync::Mutex;
+use tokio::sync::{Mutex, OwnedMutexGuard, RwLock as AsyncRwLock, RwLockReadGuard};
 
 use crate::config::EngineConfig;
 use crate::error::{
@@ -202,12 +202,18 @@ impl RegionEngine for FileRegionEngine {
 struct EngineInner {
     /// All regions opened by the engine.
     ///
-    /// Writing to `regions` should also hold the `region_mutex`.
+    /// Writing to `regions` requires the region's lock from `lock_region`, or
+    /// `lifecycle` held exclusively. `region_locks` is never held while waiting
+    /// for a per-region mutex.
     regions: RwLock<HashMap<RegionId, FileRegionRef>>,
 
-    /// Region mutex is used to protect the operations such as creating/opening/closing
-    /// a region, to avoid things like opening the same region simultaneously.
-    region_mutex: Mutex<()>,
+    /// Only held while registering or removing a per-region lock.
+    region_locks: StdMutex<HashMap<RegionId, Arc<Mutex<()>>>>,
+
+    /// Region operations share this lock. Only stop needs exclusive access.
+    ///
+    /// Acquired before any region lock.
+    lifecycle: AsyncRwLock<()>,
 
     object_store: ObjectStore,
 
@@ -218,6 +224,31 @@ struct EngineInner {
 
 type EngineInnerRef = Arc<EngineInner>;
 
+struct RegionGuard<'a> {
+    // Release the mutex before checking whether the registration is still in use.
+    _lock: OwnedMutexGuard<()>,
+    _registration: RegionRegistration<'a>,
+}
+
+/// Removes an idle lock when the operation finishes or a waiter is cancelled.
+struct RegionRegistration<'a> {
+    engine: &'a EngineInner,
+    region_id: RegionId,
+    _running: RwLockReadGuard<'a, ()>,
+}
+
+impl Drop for RegionRegistration<'_> {
+    fn drop(&mut self) {
+        let mut locks = self.engine.region_locks.lock().unwrap();
+        // Holders and waiters each own a reference in addition to the map's.
+        if let Some(lock) = locks.get(&self.region_id)
+            && Arc::strong_count(lock) == 1
+        {
+            locks.remove(&self.region_id);
+        }
+    }
+}
+
 fn ensure_region_requirements(
     requirements: RegionRequirements,
     object_store: &ObjectStore,
@@ -244,7 +275,8 @@ impl EngineInner {
     ) -> Self {
         Self {
             regions: RwLock::new(HashMap::new()),
-            region_mutex: Mutex::new(()),
+            region_locks: StdMutex::default(),
+            lifecycle: AsyncRwLock::new(()),
             object_store,
             local_file_access,
             remote_storage_access,
@@ -269,8 +301,25 @@ impl EngineInner {
         result.map(RegionResponse::new)
     }
 
+    async fn lock_region(&self, region_id: RegionId) -> RegionGuard<'_> {
+        let registration = RegionRegistration {
+            engine: self,
+            region_id,
+            _running: self.lifecycle.read().await,
+        };
+        let mutex = {
+            let mut locks = self.region_locks.lock().unwrap();
+            locks.entry(region_id).or_default().clone()
+        };
+        let lock = mutex.lock_owned().await;
+        RegionGuard {
+            _lock: lock,
+            _registration: registration,
+        }
+    }
+
     async fn stop(&self) -> EngineResult<()> {
-        let _lock = self.region_mutex.lock().await;
+        let _lock = self.lifecycle.write().await;
         self.regions.write().unwrap().clear();
         Ok(())
     }
@@ -308,7 +357,7 @@ impl EngineInner {
 
         info!("Try to create region, region_id: {}", region_id);
 
-        let _lock = self.region_mutex.lock().await;
+        let _lock = self.lock_region(region_id).await;
         // Check again after acquiring the lock
         if self.exists(region_id).await {
             return Ok(0);
@@ -341,7 +390,7 @@ impl EngineInner {
 
         info!("Try to open region, region_id: {}", region_id);
 
-        let _lock = self.region_mutex.lock().await;
+        let _lock = self.lock_region(region_id).await;
         // Check again after acquiring the lock
         if self.exists(region_id).await {
             return Ok(0);
@@ -368,7 +417,7 @@ impl EngineInner {
         region_id: RegionId,
         _request: RegionCloseRequest,
     ) -> EngineResult<AffectedRows> {
-        let _lock = self.region_mutex.lock().await;
+        let _lock = self.lock_region(region_id).await;
 
         let mut regions = self.regions.write().unwrap();
         if regions.remove(&region_id).is_some() {
@@ -389,7 +438,7 @@ impl EngineInner {
 
         info!("Try to drop region, region_id: {}", region_id);
 
-        let _lock = self.region_mutex.lock().await;
+        let _lock = self.lock_region(region_id).await;
 
      
```

---

### Incident Patch 2: `0bd5c00c` (2026-12-25)
**Commit Message**: fix: keep writes retryable across rolling restarts (#11606)

* fix(servers): drain in-flight requests before closing regions on shutdown

HttpServer and GrpcServer signalled graceful shutdown and returned at
once, so standalone and datanode shutdown closed the regions under
requests that were still running. Wait for the serving task, bounded by
10 seconds, before returning.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(servers): return 503 for transient region states

RegionNotFound, RegionReadonly and RequestOutdated describe a region
that is restarting, moving or behind a changed route; return 503 so
HTTP clients retry instead of dropping the write. mito2 reports a stale
partition rule as RequestOutdated and a stopping engine as
StorageUnavailable, both retryable.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(error): treat an unreachable peer as StorageUnavailable

A tonic Unavailable without GreptimeDB headers comes from a datanode or
metasrv that is down. Map it to StorageUnavailable with a retryable hint
instead of Internal.

Signed-off-by: Dennis Zhuang <[REDACTED_EMAIL]>

* fix(meta-client): report a missing metasrv leader as retryable StorageUnavailable


**File**: `src/client/src/database.rs` (modified, +32/-0)
```diff
@@ -1347,6 +1347,38 @@ mod tests {
         let actual: Error = status.into();
 
         assert!(actual.should_retry());
+        assert_eq!(actual.status_code(), StatusCode::StorageUnavailable);
+        assert_eq!(actual.retry_hint(), RetryHint::Retryable);
+    }
+
+    #[tokio::test]
+    async fn test_connection_dropped_mid_request_is_retryable() {
+        use api::v1::HealthCheckRequest;
+        use api::v1::health_check_client::HealthCheckClient;
+        use tokio::io::AsyncReadExt;
+
+        let listener = tokio::net::TcpListener::bind("127.0.0.1:0").await.unwrap();
+        let addr = listener.local_addr().unwrap();
+        // Takes the request and drops the connection without answering, as a peer
+        // process that exits under an in-flight request does.
+        let peer = tokio::spawn(async move {
+            let (mut socket, _) = listener.accept().await.unwrap();
+            let mut buf = [0u8; 4096];
+            let _ = socket.read(&mut buf).await.unwrap();
+            tokio::time::sleep(std::time::Duration::from_millis(100)).await;
+        });
+        let channel = tonic::transport::Endpoint::from_shared(format!("http://{addr}"))
+            .unwrap()
+            .connect_lazy();
+        let status = HealthCheckClient::new(channel)
+            .health_check(HealthCheckRequest {})
+            .await
+            .unwrap_err();
+        peer.await.unwrap();
+
+        let err: Error = status.into();
+        assert_eq!(err.status_code(), StatusCode::StorageUnavailable, "{err:?}");
+        assert_eq!(err.retry_hint(), RetryHint::Retryable, "{err:?}");
     }
 
     #[tokio::test]
```

**File**: `src/common/error/src/status_code.rs` (modified, +25/-1)
```diff
@@ -236,6 +236,25 @@ macro_rules! define_from_tonic_status {
                         .get(key)
                         .and_then(|v| String::from_utf8(v.as_bytes().to_vec()).ok())
                 }
+                // Without a GreptimeDB status, `Unavailable` means the peer was unreachable
+                // or refused the connection, and an `Unknown` transport error means it
+                // dropped the connection mid-request, as a restarting datanode or metasrv does.
+                fn peer_unavailable(e: &tonic::Status) -> bool {
+                    match e.code() {
+                        tonic::Code::Unavailable => true,
+                        tonic::Code::Unknown => {
+                            let mut source = std::error::Error::source(e);
+                            while let Some(err) = source {
+                                if err.is::<tonic::transport::Error>() {
+                                    return true;
+                                }
+                                source = err.source();
+                            }
+                            false
+                        }
+                        _ => false,
+                    }
+                }
                 let code = metadata_value(&e, $crate::GREPTIME_DB_HEADER_ERROR_CODE)
                     .and_then(|s| {
                         if let Ok(code) = s.parse::<u32>() {
@@ -245,6 +264,7 @@ macro_rules! define_from_tonic_status {
                         }
                     })
                     .unwrap_or_else(|| match e.code() {
+                        _ if peer_unavailable(&e) => StatusCode::StorageUnavailable,
                         tonic::Code::Cancelled => StatusCode::Cancelled,
                         tonic::Code::DeadlineExceeded => StatusCode::DeadlineExceeded,
                         _ => StatusCode::Internal,
@@ -254,7 +274,11 @@ macro_rules! define_from_tonic_status {
                     .unwrap_or_else(|| e.message().to_string());
                 let retry_hint = metadata_value(&e, $crate::GREPTIME_DB_HEADER_ERROR_RETRY_HINT)
                     .and_then(|s| s.parse().ok())
-                    .unwrap_or($crate::ext::RetryHint::NonRetryable);
+                    .unwrap_or(if peer_unavailable(&e) {
+                        $crate::ext::RetryHint::Retryable
+                    } else {
+                        $crate::ext::RetryHint::NonRetryable
+                    });
 
                 Self::$Variant {
                     code,
```

**File**: `src/datanode/src/region_server.rs` (modified, +1/-1)
```diff
@@ -4815,7 +4815,7 @@ mod tests {
             assert_eq!(response.failures[0].0, failed_index);
             assert_eq!(
                 response.failures[0].1.status_code(),
-                StatusCode::InvalidArguments
+                StatusCode::RequestOutdated
             );
             let engine = server
                 .inner
```

**File**: `src/meta-client/src/client/procedure.rs` (modified, +34/-1)
```diff
@@ -518,7 +518,7 @@ mod tests {
         CommentObjectType, CommentOnTask, CreatorGrantIntent, DdlTask, QueryContext,
         SubmitDdlTaskRequest, TriggerReason,
     };
-    use common_telemetry::common_error::ext::ErrorExt;
+    use common_telemetry::common_error::ext::{ErrorExt, RetryHint};
     use common_telemetry::info;
     use tokio::net::TcpListener;
     use tokio::sync::mpsc;
@@ -827,4 +827,37 @@ mod tests {
 
         server_handle.abort();
     }
+
+    #[tokio::test(flavor = "multi_thread")]
+    async fn test_submit_ddl_task_without_reachable_metasrv_is_retryable() {
+        let listener = TcpListener::bind("127.0.0.1:0").await.unwrap();
+        let addr = listener.local_addr().unwrap().to_string();
+        drop(listener);
+
+        let mut client = MetaClientBuilder::new(0, Role::Frontend)
+            .enable_procedure()
+            .build();
+        client.start(&[addr.as_str()]).await.unwrap();
+
+        let err = ProcedureExecutor::submit_ddl_task(
+            &client,
+            ExecutorContext {
+                query_context: Some(QueryContext::default()),
+                ..Default::default()
+            },
+            SubmitDdlTaskRequest::new(DdlTask::new_comment_on(CommentOnTask {
+                catalog_name: "greptime".to_string(),
+                schema_name: "public".to_string(),
+                object_type: CommentObjectType::Table,
+                object_name: "test_table".to_string(),
+                column_name: None,
+                object_id: None,
+                comment: None,
+            })),
+        )
+        .await
+        .unwrap_err();
+        assert_eq!(err.status_code(), StatusCode::StorageUnavailable, "{err:?}");
+        assert_eq!(err.retry_hint(), RetryHint::Retryable, "{err:?}");
+    }
 }
```

**File**: `src/meta-client/src/error.rs` (modified, +7/-2)
```diff
@@ -161,9 +161,12 @@ impl ErrorExt for Error {
             | Error::CreateHeartbeatStream { .. }
             | Error::HeartbeatHandshakeTimeout { .. }
             | Error::CreateChannel { .. }
-            | Error::RetryTimesExceeded { .. }
             | Error::ConvertMetaConfig { .. } => StatusCode::Internal,
 
+            // Every retry loop that ends here was looking for a reachable metasrv leader,
+            // as during a metasrv restart or leader election.
+            Error::RetryTimesExceeded { .. } => StatusCode::StorageUnavailable,
+
             Error::ReadOnlyKvBackend { .. } => StatusCode::Unsupported,
 
             Error::MetaServer { code, .. } => *code,
@@ -178,7 +181,9 @@ impl ErrorExt for Error {
     fn retry_hint(&self) -> RetryHint {
         match self {
             Error::MetaServer { retry_hint, .. } => *retry_hint,
-            Error::HeartbeatHandshakeTimeout { .. } => RetryHint::Retryable,
+            Error::HeartbeatHandshakeTimeout { .. } | Error::RetryTimesExceeded { .. } => {
+                RetryHint::Retryable
+            }
             Error::InvalidResponseHeader { source, .. }
             | Error::ConvertMetaRequest { source, .. }
             | Error::ConvertMetaResponse { source, .. }
```

**File**: `src/metric-engine/src/engine/put.rs` (modified, +2/-2)
```diff
@@ -2193,7 +2193,7 @@ mod tests {
             .await
             .unwrap_err();
 
-        assert_eq!(err.status_code(), StatusCode::InvalidArguments);
+        assert_eq!(err.status_code(), StatusCode::RequestOutdated);
     }
 
     #[tokio::test]
@@ -2235,7 +2235,7 @@ mod tests {
             )
             .await
             .unwrap_err();
-        assert_eq!(err.status_code(), StatusCode::InvalidArguments);
+        assert_eq!(err.status_code(), StatusCode::RequestOutdated);
 
         let response = env
             .metric()
```

**File**: `src/mito2/src/engine.rs` (modified, +1/-1)
```diff
@@ -733,7 +733,7 @@ impl MitoEngine {
     /// containing only visible files leaves the manifest and write-load counter unchanged.
     ///
     /// A stale routing version returns `PartitionExprVersionMismatch` with status
-    /// `InvalidArguments` and the `RetryAfterRouteRefresh` hint.
+    /// `RequestOutdated` and the `RetryAfterRouteRefresh` hint.
     pub async fn ingest_ssts(
         &self,
         region_id: RegionId,
```

**File**: `src/mito2/src/engine/basic_test.rs` (modified, +1/-1)
```diff
@@ -98,7 +98,7 @@ async fn test_engine_new_stop_with_format(flat_format: bool) {
         .await
         .unwrap_err();
     assert!(
-        matches!(err.status_code(), StatusCode::Internal),
+        matches!(err.status_code(), StatusCode::StorageUnavailable),
         "unexpected err: {err}"
     );
 }
```

---

### Incident Patch 3: `ccbf52eb` (2026-12-25)
**Commit Message**: fix(mito2): account for shared Arrow buffers in bulk memtables (#11614)

* fix(mito2): account for shared Arrow buffers in bulk memtables

Track retained allocations across partition splits and merges. Keep charges alive for readers and count decoded values separately for write metrics and flush sizing.

Signed-off-by: luofucong <[REDACTED_EMAIL]>

* fix(mito2): maintain bulk memtable memory totals incrementally

Deduplicate split buffers in region and scan estimates. Include nested list view payloads in decoded sizes and keep lock poisoning behavior consistent.

Signed-off-by: luofucong <[REDACTED_EMAIL]>

* fix(mito2): isolate merge group charges and retain decoded part sizes

Signed-off-by: luofucong <[REDACTED_EMAIL]>

* refactor(mito2): drop redundant bulk part byte counts and check merge pairing

Signed-off-by: luofucong <[REDACTED_EMAIL]>

---------

Signed-off-by: luofucong <[REDACTED_EMAIL]>

**File**: `src/mito2/src/engine/scan_bounds_test.rs` (modified, +52/-0)
```diff
@@ -12,6 +12,7 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
+use std::error::Error;
 use std::sync::Arc;
 use std::sync::atomic::{AtomicUsize, Ordering};
 use std::time::{Duration, Instant};
@@ -53,12 +54,63 @@ use crate::engine::MitoEngine;
 use crate::engine::MitoEngineBuilder;
 use crate::manifest::action::RegionEdit;
 use crate::memtable::KeyValues;
+use crate::memtable::bulk::BulkMemtableBuilder;
+use crate::memtable::time_partition::TimePartitions;
 use crate::read::scan_region::bounds::scan_version_bounds;
+use crate::region::options::MergeMode;
+use crate::region::version::VersionBuilder;
 use crate::sst::file::{FileMeta, RegionFileId};
 use crate::sst::location::sst_file_path;
+use crate::test_util::memtable_util::{build_key_values_with_ts_seq_values, metadata_for_test};
 use crate::test_util::sst_util::{new_sparse_primary_key, sst_region_metadata_with_encoding};
 use crate::test_util::{CreateRequestBuilder, TestEnv, flush_region, put_rows, rows_schema};
 
+#[tokio::test]
+async fn test_scan_bounds_counts_shared_dictionary_once() -> Result<(), Box<dyn Error>> {
+    let metadata = metadata_for_test();
+    let partitions = TimePartitions::new(
+        metadata.clone(),
+        Arc::new(BulkMemtableBuilder::new(None, true, MergeMode::LastRow)),
+        0,
+        Some(Duration::from_secs(1)),
+    );
+    let rows = build_key_values_with_ts_seq_values(
+        &metadata,
+        "k".repeat(4096),
+        1,
+        [1000, 2000].into_iter(),
+        [Some(1.0); 2].into_iter(),
+        100,
+    );
+    partitions.write(&rows)?;
+    let version = VersionBuilder::new(metadata, partitions).build();
+    let tables = version.memtables.list_memtables();
+    assert_eq!(2, tables.len());
+    let held = version.memtables.mutable_usage();
+    assert!(
+        tables
+            .iter()
+            .map(|t| t.stats().estimated_bytes)
+            .sum::<usize>()
+            >= held + 4096
+    );
+    let result = scan_version_bounds(
+        &version,
+        &CacheStrategy::Disabled,
+        false,
+        &RegionScanBoundsRequest::default(),
+    )
+    .await;
+    assert_eq!(
+        result.bounds,
+        Some(RegionScanBounds {
+            max_rows: 2,
+            scan_cost_bytes: held as u64
+        })
+    );
+    Ok(())
+}
+
 fn ts_ms(v: i64) -> Expr {
     lit(ScalarValue::TimestampMillisecond(Some(v), None))
 }
```

**File**: `src/mito2/src/memtable.rs` (modified, +31/-1)
```diff
@@ -39,6 +39,8 @@ use store_api::storage::{ColumnId, RegionId, SequenceNumber, SequenceRange};
 use crate::config::MitoConfig;
 use crate::error::{InvalidRegionOptionsSnafu, Result, UnsupportedOperationSnafu};
 use crate::flush::WriteBufferManagerRef;
+use crate::memtable::bulk::tracked::BatchMemory;
+pub use crate::memtable::bulk::tracked::{Derivation as BulkWriteContext, MemoryUsage};
 use crate::memtable::bulk::{BulkMemtableBuilder, BulkMemtableConfig, CompactDispatcher};
 use crate::memtable::time_series::TimeSeriesMemtableBuilder;
 use crate::metrics::WRITE_BUFFER_BYTES;
@@ -521,6 +523,25 @@ pub trait Memtable: Send + Sync + fmt::Debug {
     /// New and forked memtables start unmarked.
     fn is_possibly_flushed(&self) -> bool;
 
+    /// Writes one partition of a batch whose buffers may be shared across partitions.
+    fn write_bulk_partition(
+        &self,
+        part: BulkPart,
+        _source: &mut BulkWriteContext<'_>,
+    ) -> Result<()> {
+        self.write_bulk(part)
+    }
+
+    /// Adds installed bytes to the usage of a set of memtables.
+    fn accumulate_memory(&self, usage: &mut MemoryUsage) {
+        usage.bytes += self.stats().estimated_bytes;
+    }
+
+    /// Decoded bytes written, sampled before and after each write to update region metrics.
+    fn decoded_bytes(&self) -> usize {
+        self.stats().decoded_bytes()
+    }
+
     /// Returns the [MemtableStats] info of Memtable.
     fn stats(&self) -> MemtableStats;
 
@@ -694,6 +715,15 @@ pub(crate) struct MemoryCharge {
 }
 
 impl MemoryCharge {
+    /// Transfer part of an existing reservation without changing the write buffer totals.
+    fn split(&mut self, bytes: usize) -> Self {
+        self.bytes -= bytes;
+        Self {
+            tracker: self.tracker.clone(),
+            bytes,
+        }
+    }
+
     pub(crate) fn bytes(&self) -> usize {
         self.bytes
     }
@@ -913,7 +943,7 @@ pub struct EncodedRange {
     /// Metadata of the encoded range.
     pub sst_info: SstInfo,
     /// Keeps the write buffer charged for `data`.
-    pub(crate) _charges: Vec<Arc<MemoryCharge>>,
+    pub(crate) _charges: Vec<Arc<BatchMemory>>,
 }
 
 impl EncodedRange {
```

**File**: `src/mito2/src/memtable/bulk.rs` (modified, +694/-243)
```diff
@@ -19,6 +19,7 @@ pub mod context;
 pub mod part;
 pub mod part_reader;
 mod row_group_reader;
+pub(crate) mod tracked;
 
 use std::collections::{BTreeMap, HashSet};
 use std::sync::atomic::{AtomicBool, AtomicI64, AtomicU64, AtomicUsize, Ordering};
@@ -41,7 +42,6 @@ use mito_codec::row_converter::{PrimaryKeyCodec, SortField, build_primary_key_co
 use rayon::prelude::*;
 use serde::{Deserialize, Serialize};
 use serde_with::{DisplayFromStr, serde_as};
-use snafu::ensure;
 use store_api::codec::PrimaryKeyEncoding;
 use store_api::metadata::RegionMetadataRef;
 use store_api::mito_engine_options::FloatFieldEncoding;
@@ -52,20 +52,22 @@ use crate::batch_size::{estimate_batch_size, widest_row_group_statistic};
 use crate::compaction::{
     Json2RewritePlans, collect_json2_rewrite_plans, rewrite_json2_batch, rewrite_json2_schema,
 };
-use crate::error::{Result, UnexpectedSnafu, UnsupportedOperationSnafu};
+use crate::error::{Result, UnsupportedOperationSnafu};
 use crate::flush::WriteBufferManagerRef;
 use crate::memtable::bulk::context::BulkIterContext;
 use crate::memtable::bulk::part::{
     BulkPart, BulkPartEncodeMetrics, BulkPartEncoder, MultiBulkPart, UnorderedPart,
     should_prune_bulk_part,
 };
 use crate::memtable::bulk::part_reader::BulkPartBatchIter;
+use crate::memtable::bulk::tracked::{BatchMemory, Derivation, MemoryUsage, TrackedRecordBatch};
 use crate::memtable::stats::WriteMetrics;
 use crate::memtable::{
-    AllocTracker, BoxedBatchIterator, BoxedRecordBatchIterator, EncodedBulkPart, EncodedRange,
-    IterBuilder, KeyValues, MemScanMetrics, MemoryCharge, Memtable, MemtableBuilder, MemtableId,
-    MemtableRange, MemtableRangeContext, MemtableRanges, MemtableRef, MemtableStats, RangesOptions,
-    group_by_sequence, partition_expr_references_column, region_partition_holds,
+    AllocTracker, BoxedBatchIterator, BoxedPrimaryKeyIterator, BoxedRecordBatchIterator,
+    EncodedBulkPart, EncodedRange, IterBuilder, KeyValues, MemScanMetrics, Memtable,
+    MemtableBuilder, MemtableId, MemtableRange, MemtableRangeContext, MemtableRanges, MemtableRef,
+    MemtableStats, RangesOptions, group_by_sequence, partition_expr_references_column,
+    region_partition_holds,
 };
 use crate::read::flat_dedup::{FlatDedupIterator, FlatLastNonNull, FlatLastRow};
 use crate::read::flat_merge::FlatMergeIterator;
@@ -184,18 +186,18 @@ enum MergedPart {
 /// Result of collecting parts to merge
 struct CollectedParts {
     /// Consecutive groups of parts ready for merging.
-    groups: Vec<Vec<PartToMerge>>,
+    groups: Vec<Vec<BulkPartWrapper>>,
 }
 
 /// All parts in a bulk memtable.
 #[derive(Default)]
 struct BulkParts {
     /// Unordered small parts.
     unordered_part: UnorderedPart,
-    /// Write buffer charges of the parts in `unordered_part`.
-    unordered_charges: Vec<Arc<MemoryCharge>>,
     /// All parts (raw and encoded).
     parts: Vec<BulkPartWrapper>,
+    /// Installed raw and encoded parts, excluding the unordered buffer.
+    usage: MemoryUsage,
 }
 
 impl BulkParts {
@@ -207,9 +209,25 @@ impl BulkParts {
 
     /// Returns the charged bytes of the parts this memtable holds.
     fn held_bytes(&self) -> usize {
-        let unordered: usize = self.unordered_charges.iter().map(|c| c.bytes()).sum();
-        let parts: usize = self.parts.iter().map(|w| w.charge.bytes()).sum();
-        unordered + parts
+        self.usage.bytes + self.unordered_part.estimated_bytes()
+    }
+
+    fn install(&mut self, wrapper: BulkPartWrapper) {
+        self.usage.add(&wrapper.charge);
+        self.parts.push(wrapper);
+    }
+
+    fn replace_merged(&mut self, removed: &HashSet<FileId>, installed: Vec<BulkPartWrapper>) {
+        self.parts.retain(|part| {
+            if removed.contains(&part.file_id()) {
+                self.usage.remove(&part.charge);
+                return false;
+            }
+            true
+        });
+        for part in installed {
+            self.install(part);
+        }
     }
 
     /// Returns true if there is no part.
@@ -245,40 +263,22 @@ impl BulkParts {
             || self.unordered_part.estimated_bytes() > encode_bytes_threshold
     }
 
-    /// Merges recently buffered small writes so queries concatenate fewer parts.
-    fn coalesce_unordered(
-        &mut self,
-        metadata: &RegionMetadataRef,
-        alloc_tracker: &Arc<AllocTracker>,
-    ) -> Result<()> {
-        let (replaced, size) = self.unordered_part.coalesce_pending(metadata)?;
-        // Charge the merged part before releasing the replaced charges, so the global
-        // write buffer never undercounts. Charges are kept one per part.
-        let charge = Arc::new(alloc_tracker.charge(size));
-        let kept = self.unordered_charges.len() - replaced;
-        self.unordered_charges.truncate(kept);
-        self.unordered_charges.push(charge);
-        Ok(())
-    }
-
     /// Converts buffered small writes into a sorted part once a threshold is reached.
     fn seal_unordered(
     
```

**File**: `src/mito2/src/memtable/bulk/part.rs` (modified, +418/-64)
```diff
@@ -31,9 +31,9 @@ use datafusion_common::pruning::PruningStatistics;
 use datafusion_expr::utils::expr_to_columns;
 use datatypes::arrow;
 use datatypes::arrow::array::{
-    Array, ArrayRef, BinaryArray, BooleanArray, DictionaryArray, StringDictionaryBuilder,
-    TimestampMicrosecondArray, TimestampMillisecondArray, TimestampNanosecondArray,
-    TimestampSecondArray, UInt8Array, UInt32Array, UInt64Array,
+    Array, ArrayData, ArrayRef, BinaryArray, BooleanArray, DictionaryArray, MAX_INLINE_VIEW_LEN,
+    OffsetSizeTrait, StringDictionaryBuilder, TimestampMicrosecondArray, TimestampMillisecondArray,
+    TimestampNanosecondArray, TimestampSecondArray, UInt8Array, UInt32Array, UInt64Array,
 };
 use datatypes::arrow::compute::{SortColumn, SortOptions, concat_batches};
 use datatypes::arrow::datatypes::{
@@ -67,8 +67,13 @@ use crate::error::{
 };
 use crate::memtable::bulk::context::{BulkIterContext, BulkIterContextRef};
 use crate::memtable::bulk::part_reader::{BatchSource, BulkPartBatchIter, ParquetBulkPartIter};
+use crate::memtable::bulk::tracked::{
+    Derivation, MemoryUsage, TrackedRecordBatch, batches_estimated_size,
+};
 use crate::memtable::time_series::{ValueBuilder, Values};
-use crate::memtable::{BoxedRecordBatchIterator, EncodedData, MemScanMetrics, MemtableStats};
+use crate::memtable::{
+    AllocTracker, BoxedRecordBatchIterator, EncodedData, MemScanMetrics, MemtableStats,
+};
 use crate::region::options::MergeMode;
 use crate::sst::SeriesEstimator;
 use crate::sst::file::{FileFormat, NarthexSamplePartMeta, NarthexSamplesMeta};
@@ -80,7 +85,7 @@ use crate::sst::parquet::{
     COLUMN_INDEX_TRUNCATE_LENGTH, PARQUET_METADATA_KEY, RowGroupValueBytes, SstInfo,
     apply_column_compression, apply_float_field_encoding, apply_internal_column_encoding,
     large_value_fields, max_row_group_decoded_size, max_row_group_uncompressed_size,
-    skip_statistics, var_len_value_bytes,
+    skip_statistics,
 };
 
 const INIT_DICT_VALUE_CAPACITY: usize = 8;
@@ -178,6 +183,14 @@ impl BulkPart {
         record_batch_estimated_size(&self.batch)
     }
 
+    pub(super) fn retained_size(&self) -> usize {
+        batches_estimated_size(std::slice::from_ref(&self.batch))
+    }
+
+    pub(super) fn decoded_size(&self) -> usize {
+        batch_decoded_size(&self.batch)
+    }
+
     /// Returns the estimated series count in this BulkPart.
     /// This is calculated from the dictionary values count of the PrimaryKeyArray.
     pub fn estimated_series_count(&self) -> usize {
@@ -192,13 +205,22 @@ impl BulkPart {
 
     /// Creates MemtableStats from this BulkPart.
     pub fn to_memtable_stats(&self, region_metadata: &RegionMetadataRef) -> MemtableStats {
+        self.stats_with_sizes(region_metadata, self.retained_size(), self.decoded_size())
+    }
+
+    pub(super) fn stats_with_sizes(
+        &self,
+        region_metadata: &RegionMetadataRef,
+        estimated_bytes: usize,
+        decoded_bytes: usize,
+    ) -> MemtableStats {
         let ts_type = region_metadata.time_index_type();
         let min_ts = ts_type.create_timestamp(self.min_timestamp);
         let max_ts = ts_type.create_timestamp(self.max_timestamp);
 
         MemtableStats {
-            estimated_bytes: self.estimated_size(),
-            decoded_bytes: None,
+            estimated_bytes,
+            decoded_bytes: Some(decoded_bytes),
             time_range: Some((min_ts, max_ts)),
             num_rows: self.num_rows(),
             num_ranges: 1,
@@ -402,12 +424,11 @@ pub(crate) const UNORDERED_COMPACT_THRESHOLD: usize = 4096;
 pub struct UnorderedPart {
     /// Small bulk parts, each sorted, in no order relative to each other. The first
     /// `num_coalesced` parts are merges of pushed parts.
-    parts: Vec<BulkPart>,
+    parts: Vec<TrackedRecordBatch>,
     num_coalesced: usize,
     /// Total number of rows across all parts.
     total_rows: usize,
-    /// Total estimated uncompressed bytes across all parts.
-    total_bytes: usize,
+    pub(super) usage: MemoryUsage,
     /// Minimum timestamp across all parts.
     min_timestamp: i64,
     /// Maximum timestamp across all parts.
@@ -435,7 +456,7 @@ impl UnorderedPart {
             parts: Vec::new(),
             num_coalesced: 0,
             total_rows: 0,
-            total_bytes: 0,
+            usage: MemoryUsage::default(),
             min_timestamp: i64::MAX,
             max_timestamp: i64::MIN,
             max_sequence: 0,
@@ -477,7 +498,7 @@ impl UnorderedPart {
 
     /// Returns the total estimated uncompressed bytes across all parts.
     pub(crate) fn estimated_bytes(&self) -> usize {
-        self.total_bytes
+        self.usage.bytes
     }
 
     /// Returns the sequence interval occupied by pending small writes.
@@ -487,13 +508,22 @@ impl UnorderedPart {
 
     /// Adds a BulkPart to this unordered collection.
     pub fn push(&mut self, part: BulkPart) {
+        self.push_tracked(TrackedRecordBatch::new(
+            part,
+            &Arc
```

**File**: `src/mito2/src/memtable/bulk/tracked.rs` (added, +383/-0)
```diff
@@ -0,0 +1,383 @@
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
+//! Arrow allocations owned by installed parts and pinned by readers.
+//! A derived part keeps only the charges of buffers it reused, never its parents.
+
+use std::collections::{HashMap, hash_map::Entry};
+use std::sync::{Arc, Mutex, Weak};
+
+use datatypes::arrow::array::{Array, ArrayData};
+use datatypes::arrow::record_batch::RecordBatch;
+
+use crate::memtable::bulk::part::{BulkPart, decoded_size};
+use crate::memtable::{AllocTracker, MemoryCharge};
+
+/// A buffer slice has the same base pointer and capacity as its allocation.
+/// Only compare addresses while the corresponding batches are alive.
+type Layout = Vec<(usize, usize)>;
+
+fn collect(data: &ArrayData, layout: &mut Layout) {
+    for buffer in data
+        .buffers()
+        .iter()
+        .chain(data.nulls().map(|n| n.buffer()))
+    {
+        if buffer.capacity() > 0 {
+            layout.push((buffer.data_ptr().addr().get(), buffer.capacity()));
+        }
+    }
+    for child in data.child_data() {
+        collect(child, layout);
+    }
+}
+
+fn inspect(batches: &[RecordBatch], decoded: Option<&mut usize>) -> Layout {
+    let mut layout = Vec::with_capacity(batches.first().map_or(0, RecordBatch::num_columns));
+    let mut decoded = decoded;
+    for column in batches.iter().flat_map(RecordBatch::columns) {
+        let data = column.to_data();
+        collect(&data, &mut layout);
+        if let Some(bytes) = decoded.as_deref_mut() {
+            *bytes += decoded_size(&data);
+        }
+    }
+    layout.sort_unstable();
+    layout.dedup();
+    layout
+}
+
+pub(super) fn batches_estimated_size(batches: &[RecordBatch]) -> usize {
+    inspect(batches, None).iter().map(|e| e.1).sum()
+}
+
+/// Ownership begins after WAL and schema conversion. Raw BulkPart stays usable outside Mito.
+pub(super) struct TrackedRecordBatch {
+    pub(super) part: BulkPart,
+    pub(super) memory: Arc<BatchMemory>,
+}
+
+impl TrackedRecordBatch {
+    pub(super) fn new(
+        part: BulkPart,
+        tracker: &Arc<AllocTracker>,
+        source: &mut Derivation<'_>,
+    ) -> Self {
+        let memory = source.track(std::slice::from_ref(&part.batch), tracker);
+        Self { part, memory }
+    }
+}
+
+/// The set of shared charges at installation never changes. Promotion of
+/// private buffers only affects the lifetime of charges after replacement.
+#[derive(Debug)]
+pub(crate) struct BatchMemory {
+    pub(super) retained: usize,
+    pub(super) decoded: usize,
+    shared: Vec<(usize, Arc<MemoryCharge>)>,
+    partitioned: Vec<(usize, Arc<MemoryCharge>)>,
+    private: Mutex<Private>,
+}
+
+#[derive(Debug)]
+struct Private {
+    charge: MemoryCharge,
+    promoted: Vec<(usize, Arc<MemoryCharge>)>,
+}
+
+impl BatchMemory {
+    fn new(
+        retained: usize,
+        decoded: usize,
+        shared: Vec<(usize, Arc<MemoryCharge>)>,
+        partitioned: Vec<(usize, Arc<MemoryCharge>)>,
+        charge: MemoryCharge,
+    ) -> Arc<Self> {
+        Arc::new(Self {
+            retained,
+            decoded,
+            shared,
+            partitioned,
+            private: Mutex::new(Private {
+                charge,
+                promoted: vec![],
+            }),
+        })
+    }
+
+    pub(super) fn encoded(charge: MemoryCharge) -> Arc<Self> {
+        Self::new(charge.bytes(), 0, vec![], vec![], charge)
+    }
+
+    fn share(&self, id: usize, bytes: usize) -> Arc<MemoryCharge> {
+        if let Ok(i) = self.shared.binary_search_by_key(&id, |e| e.0) {
+            return self.shared[i].1.clone();
+        }
+
+        // Only a merge promoting previously private storage needs synchronization.
+        // Splitting a reservation and publishing its token must be one operation.
+        let mut private = self.private.lock().unwrap_or_else(|e| e.into_inner());
+        match private.promoted.binary_search_by_key(&id, |e| e.0) {
+            Ok(i) => private.promoted[i].1.clone(),
+            Err(i) => {
+                let charge = Arc::new(private.charge.split(bytes));
+                private.promoted.insert(i, (id, charge.clone()));
+                charge
+            }
+        }
+    }
+}
+
+enum Source<'a> {
+    /// The incoming batch is not installed. Charge only what a partition retains.
+    Input(Weak<MemoryCharge>),
+    Installed(&'a BatchMemory),
+}
+
+/// Short-lived index for one split or merge. S
```

**File**: `src/mito2/src/memtable/time_partition.rs` (modified, +21/-9)
```diff
@@ -38,6 +38,7 @@ use store_api::metadata::RegionMetadataRef;
 use crate::error;
 use crate::error::{InvalidRequestSnafu, Result};
 use crate::memtable::bulk::part::{BulkPart, BulkPartConverter};
+use crate::memtable::bulk::tracked::{Derivation, MemoryUsage};
 use crate::memtable::{KeyValues, MemtableBuilderRef, MemtableId, MemtableRef};
 use crate::sst::{FlatSchemaOptions, to_flat_sst_arrow_schema};
 
@@ -70,7 +71,11 @@ impl TimePartition {
     }
 
     /// Write a partial [BulkPart] according to [TimePartition::time_range].
-    fn write_record_batch_partial(&self, part: &BulkPart) -> Result<()> {
+    fn write_record_batch_partial<'a>(
+        &self,
+        part: &'a BulkPart,
+        source: &mut Option<Derivation<'a>>,
+    ) -> Result<()> {
         let Some(filtered) = filter_record_batch(
             part,
             self.time_range.min_timestamp.value(),
@@ -79,6 +84,12 @@ impl TimePartition {
         else {
             return Ok(());
         };
+        if filtered.num_rows() < part.num_rows() {
+            return self.memtable.write_bulk_partition(
+                filtered,
+                source.get_or_insert_with(|| Derivation::partition(&part.batch)),
+            );
+        }
         self.write_record_batch(filtered)
     }
 }
@@ -385,16 +396,17 @@ impl TimePartitions {
             return matching_parts[0].write_record_batch(part);
         }
 
+        let mut source = None;
         for matching in matching_parts {
-            matching.write_record_batch_partial(&part)?
+            matching.write_record_batch_partial(&part, &mut source)?
         }
 
         for missing in missing_parts {
             let new_part = {
                 let mut inner = self.inner.lock().unwrap();
                 self.get_or_create_time_partition(missing, &mut inner)?
             };
-            new_part.write_record_batch_partial(&part)?;
+            new_part.write_record_batch_partial(&part, &mut source)?;
         }
         Ok(())
     }
@@ -545,11 +557,11 @@ impl TimePartitions {
     /// Returns memory usage.
     pub(crate) fn memory_usage(&self) -> usize {
         let inner = self.inner.lock().unwrap();
-        inner
-            .parts
-            .iter()
-            .map(|part| part.memtable.stats().estimated_bytes)
-            .sum()
+        let mut usage = MemoryUsage::default();
+        for part in &inner.parts {
+            part.memtable.accumulate_memory(&mut usage);
+        }
+        usage.bytes
     }
 
     /// Returns the estimated bytes of the rows once decoded.
@@ -558,7 +570,7 @@ impl TimePartitions {
         inner
             .parts
             .iter()
-            .map(|part| part.memtable.stats().decoded_bytes())
+            .map(|part| part.memtable.decoded_bytes())
             .sum()
     }
 
```

**File**: `src/mito2/src/memtable/version.rs` (modified, +7/-5)
```diff
@@ -25,6 +25,7 @@ use store_api::storage::SequenceNumber;
 
 use crate::error::Result;
 use crate::memtable::bulk::part::BulkPart;
+use crate::memtable::bulk::tracked::MemoryUsage;
 use crate::memtable::time_partition::{PartTimeRange, TimePartitions};
 use crate::memtable::{KeyValues, MemtableBuilderRef, MemtableId, MemtableRef};
 
@@ -180,10 +181,11 @@ impl MemtableVersion {
 
     /// Returns the memory usage of the immutable memtables.
     pub(crate) fn immutables_usage(&self) -> usize {
-        self.immutables
-            .iter()
-            .map(|(mem, _)| mem.stats().estimated_bytes)
-            .sum()
+        let mut usage = MemoryUsage::default();
+        for (mem, _) in &self.immutables {
+            mem.accumulate_memory(&mut usage);
+        }
+        usage.bytes
     }
 
     /// Returns the estimated bytes of the rows in all memtables once decoded. It sizes data
@@ -193,7 +195,7 @@ impl MemtableVersion {
             + self
                 .immutables
                 .iter()
-                .map(|(mem, _)| mem.stats().decoded_bytes())
+                .map(|(mem, _)| mem.decoded_bytes())
                 .sum::<usize>()
     }
 
```

**File**: `src/mito2/src/read/scan_region/bounds.rs` (modified, +8/-10)
```diff
@@ -40,6 +40,7 @@ use store_api::region_engine::{
 use store_api::storage::ColumnId;
 
 use crate::cache::{CacheStrategy, CachedSstMeta};
+use crate::memtable::MemoryUsage;
 use crate::read::scan_region::aggr::{AggrFilters, KeyBoundMatch, leftmost_primary_key};
 use crate::region::version::Version;
 use crate::sst::FormatType;
@@ -79,7 +80,7 @@ pub(crate) async fn scan_version_bounds(
     let pruning_range = parsed.pruning_time_range();
 
     let mut total_rows: u64 = 0;
-    let mut total_bytes: u64 = 0;
+    let mut usage = MemoryUsage::default();
 
     for memtable in version.memtables.list_memtables() {
         if !budget.check_deadline() || !budget.consume(1) {
@@ -110,24 +111,21 @@ pub(crate) async fn scan_version_bounds(
                 return budget.outcome(None);
             }
             if !parsed.is_contradictory() {
-                let (Ok(mem_rows), Ok(mem_bytes)) = (
-                    u64::try_from(stats.num_rows),
-                    u64::try_from(stats.estimated_bytes),
-                ) else {
+                let Ok(mem_rows) = u64::try_from(stats.num_rows) else {
                     return budget.outcome(None);
                 };
-                let (Some(next_rows), Some(next_bytes)) = (
-                    total_rows.checked_add(mem_rows),
-                    total_bytes.checked_add(mem_bytes),
-                ) else {
+                let Some(next_rows) = total_rows.checked_add(mem_rows) else {
                     return budget.outcome(None);
                 };
                 total_rows = next_rows;
-                total_bytes = next_bytes;
+                memtable.accumulate_memory(&mut usage);
             }
         }
     }
 
+    let Ok(total_bytes) = u64::try_from(usage.bytes) else {
+        return budget.outcome(None);
+    };
     let files = version
         .ssts
         .levels()
```

#### Recent Merged Pull Requests:
- **PR #11660** (2026-12-26): revert(release): retain beta.2 fulltext and OTLP metric behavior (@discord9)
- **PR #11659** (2026-12-26): chore(release): bump version to 1.4.0-beta.3 (@discord9)
- **PR #11652** (2026-12-25): chore(release): sync v1.4.0-beta.3 with main at cdb8bc03fe8 (@discord9)
- **PR #11650** (closed): fix(ddl): normalize storage option keys and values [Backport release/v1.4] (@killme2008)
- **PR #11649** (2026-12-25): perf(mito2): skip Narthex mask caching for large IN lists (@discord9)
- **PR #11640** (2026-12-25): ci: cut duplicate runs, slim the merge queue, and gate ready PRs [Backport release/v1.4] (@killme2008)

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

## X. file-engine): use per-region lifecycle locks

**RULE**:
When implementing operations in `src/file-engine/Cargo.toml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in GreptimeTeam/greptimedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `286b383f`: file-engine): use per-region lifecycle locks. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/file-engine/Cargo.toml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
object-store = { workspace = true, features = ["testing"] }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `286b383f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
