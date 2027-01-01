# Domain I — Content & Information Intelligence: Content & Information Intelligence: GreptimeTeam/greptimedb Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "GreptimeTeam/greptimedb",
  "source_url": "https://github.com/GreptimeTeam/greptimedb",
  "source_version": "c1d27758",
  "license": "Apache-2.0",
  "timestamp": "2027-01-01T02:26:56.451Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-greptimeteam-greptimedb",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb) (Revision: `c1d27758`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-01T02:26:56.451Z`  
> **Learning ID**: `learn-github-greptimeteam-greptimedb`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from GreptimeTeam/greptimedb:

# Forensic Learning Record (Deep Inspection): GreptimeTeam/greptimedb

> **Canonical Artifact**: `07_PROJECT_LEARNING/greptimeteam-greptimedb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2027-01-01T02:26:54.492Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `GreptimeTeam/greptimedb`
- **Description**: The open-source observability database. One columnar engine for metrics, logs, and traces, on object storage.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 6938 stars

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

use common_error::ext::BoxedError;
#[cfg(feature = "enterprise")]
use common_meta::key::TableMetadataManagerRef;
use common_query::logical_plan::{is_lossless_substrait_type, is_substrait_encodable_expr};
use common_recordbatch::SendableRecordBatchStream;
use common_recordbatch::adapter::AsyncRecordBatchStreamAdapter;
use datafusion::common::DFSchema;
use datafusion::common::tree_node::{TreeNode, TreeNodeRecursion};
use datafusion::error::DataFusionError;
use datafusion::logical_expr::ExprSchemable;
use datafusion::physical_plan::ExecutionPlan;
use datatypes::schema::SchemaRef;
use snafu::{OptionExt, ResultExt};
use store_api::storage::ScanRequest;

use crate::CatalogManager;
use crate::error::{
    Error, GetInformationExtensionSnafu, ProjectSchemaSnafu, Result,
    UpgradeWeakCatalogManagerRefSnafu,
};
use crate::information_schema::{
    DatanodeInspectKind, DatanodeInspectRequest, InformationExtensionRef,
    QueryOptionValueProviderRef,
};
use crate::kvbackend::KvBackendCatalogManager;
use crate::system_schema::semantic_graph::EntityGraphProviderRef;

/// Preserves Metasrv read errors across the DataFusion stream boundary.
pub(crate) fn map_stream_error(error: Error) -> DataFusionError {
    use common_meta::error::Error as MetaError;

    match error {
        Error::ListSchemas { .. }
        | Error::ListTables { .. }
        | Error::ListNodes { .. }
        | Error::ListProcedures { .. }
        | Error::ListRegionStats { .. }
        | Error::ListFlowStats { .. }
        | Error::ListFlows { .. }
        | Error::GetTableCache { .. }
        | Error::GetViewCache { .. }
        | Error::TableMetadataManager {
            source: MetaError::GetCache { .. } | MetaError::GetKvCache { .. },
            ..
        } => DataFusionError::External(Box::new(BoxedError::new(error))),
        _ => error.into(),
    }
}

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
        while let Some(batch) = batches.try_next().await.map_err(map_stream_error)? {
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

/// Opens a projected datanode inspection stream on first poll.
pub(crate) fn inspect_stream(
    catalog_manager: &Weak<dyn CatalogManager>,
    kind: DatanodeInspectKind,
    schema: &SchemaRef,
    request: ScanRequest,
) -> Result<SendableRecordBatchStream> {
    let projected = projected_schema(schema, &request)?;
    let extension = information_extension(catalog_manager)?;
    let request = inspect_request(kind, schema, request)?;
    let future = async move {
        extension
            .inspect_datanode(request)
            .await
            .map_err(BoxedError::new)
            .context(common_recordbatch::error::ExternalSnafu)
    };
    Ok(Box::pin(AsyncRecordBatchStreamAdapter::new(
        projected,
        Box::pin(future),
    )))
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

#[cfg(test)]
mod tests {
    use common_error::ext::{BoxedError, ErrorExt, RetryHint};
    use common_error::mock::MockError;
    use common_error::status_code::StatusCode;
    use common_recordbatch::adapter::RecordBatchStreamAdapter;
    use datatypes::schema::Schema;
    use futures::StreamExt;
    use snafu::IntoError;

    use super::*;
    use crate::error::{
        GetTableCacheSnafu, GetViewCacheSnafu, ListFlowsSnafu, ListSchemasSnafu, ListTablesSnafu,
        PartitionManagerNotFoundSnafu, TableMetadataManagerSnafu,
    };

    #[tokio::test]
    async fn test_catalog_stream_error() {
        let source = || {
            BoxedError::new(
                MockError::new(StatusCode::StorageUnavailable)
                    .with_retry_hint(RetryHint::Retryable),
            )
        };
        let metadata = || common_meta::error::ExternalSnafu.into_error(source());
        for error in [
            GetTableCacheSnafu.into_error(metadata()),
            GetViewCacheSnafu.into_error(metadata()),
            TableMetadataManagerSnafu.into_error(common_meta::error::Error::GetKvCache {
                error: metadata().into(),
            }),
            ListFlowsSnafu { catalog: "c" }.into_error(source()),
            ListSchemasSnafu { catalog: "c" }.into_error(source()),
            ListTablesSnafu {
                catalog: "c",
                schema: "s",
            }
            .into_error(source()),
        ] {
            let error = poll_stream_error(error).await;
        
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
- **Issue #12022** (2026-12-31): **chore: bump DataFusion for faster planning on wide tables [Backport release/v1.4]**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion  Backport of #12021, #11846 and #11841 to `release/v1.4`.  ## What's changed and what's your intention?  ### Problem  `release/v1.4` pins an older DataFusion fork revision than `main`, so #12021 does not cherry-pick. Moving to the revision in #12021 also brings the two DataFusion fixes from #11846 and #11841.  ### Change  Bump the DataFusion fork from `3b867ce54` to [`f457a1e26`](https://github.com/GreptimeTeam/datafusion/commit/f457a1e2620a818d908c3e8a61b243754637ccaf). The functional differences between the two revisions are:  - GreptimeTeam/datafusion#54 (#12021): index `DFSchema` field names, so decoding a plan on a wide table is no longer quadratic in the table width. - GreptimeTeam/datafusion#45 (#11846): `percentile_cont` merges every partial state in a batch. - GreptimeTeam/datafusion#48 (#11841): `SELECT DISTINCT` accepts `ORDER BY` on a projected expression.  The `clippy.toml` entries come from #12021. The tests of #11846 and #11841 are included.  ### Behavior changes  | Case | Before | After | | --- | --- | --- | | `percentile_cont` on a group that spans regions | Could drop the values of a region | Uses all values | | `SELECT DISTINCT j.a.b AS v FROM t ORDER BY j.a.b` | Planning error | Sorts by `v` | | `SELECT DISTINCT random() AS r FROM t ORDER BY random()` | Sort evaluates a separate call | Sort reuses `r` |  ### Verific

- **Issue #12021** (2026-12-31): **chore: bump DataFusion for faster planning on wide tables**
  *Symptoms*: I hereby agree to the terms of the [GreptimeDB CLA](https://github.com/GreptimeTeam/.github/blob/main/CLA.md).  ## Related issue or discussion  No prior issue.  ## What's changed and what's your intention?  ### Problem  `DFSchema` name lookups scan every field. Decoding the plan of a region request does one lookup per column of the table, so the cost is quadratic in the table width even when the query projects a few columns.  ### Change  - Bump the DataFusion fork from `362f2b84c` to [`f457a1e26`](https://github.com/GreptimeTeam/datafusion/commit/f457a1e2620a818d908c3e8a61b243754637ccaf). It adds one commit, GreptimeTeam/datafusion#54, a backport of apache/datafusion#26630 that indexes field names in schemas with more than 8 fields. - Add `DFSchema` to `ignore-interior-mutability` in `clippy.toml`. It now holds a `OnceLock`, so `mutable_key_type` fires where `Expr` is a hash key. `Hash` and `Eq` do not read the index. `src/flow` has its own `clippy.toml`, which replaces the root one, so the entry is in both.  Median time of `from_substrait_plan` for a projection over an empty table, measured in the DataFusion fork on an Apple M4 Max, two runs each:  | Table columns | Projected columns | `362f2b84c` | With the backport | |---:|---:|---:|---:| | 24 | 4 | 21.9 / 23.5 µs | 18.8 / 21.0 µs | | 1,900 | 4 | 8.6 / 8.3 ms | 0.49 / 0.46 ms | | 9,640 | 4 | 202 / 201 ms | 2.6 / 2.5 ms | | 9,640 | 1,900 | 218 / 217 ms | 4.0 / 4.0 ms |  ### Verification  - `cargo clippy --workspace --all-ta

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

### Incident Patch 1: `7de95c77` (2026-12-31)
**Commit Message**: fix(meta): clean up what dropped tables leave (#11982)

* fix(meta): clean up what dropped tables leave

DROP TABLE can't tell whether the regions are gone. A datanode answers before
it has deleted the files, and answers success for a region that it hasn't
opened. After a crash in between, the files and the WAL entries of the regions
stayed for good.

DROP TABLE now records a physical mito or metric table before it changes the
metadata. DroppedTableGc deletes whatever is left of the recorded tables 10 to
20 minutes later, on the leader metasrv and in standalone mode, and deletes the
record last.

A metric physical table that logical tables use is rejected before anything
changes, since a datanode doesn't refuse to drop regions that it hasn't opened.

Signed-off-by: jeremyhi <[REDACTED_EMAIL]>

* fix(meta): tell a dropped table from a live one by its name

A drop that fails halfway can move the name of a table but not its info, so
the cleanup now keeps a recorded table only if its name still belongs to it,
and deletes the name only if it does.

The cleanup runs one table at a time and isn't retried within a round, so a
datanode that is down can't keep the cleanup of other tables fro

**File**: `config/config.md` (modified, +3/-3)
```diff
@@ -136,7 +136,7 @@
 | `wal.flush_interval` | String | `100ms` | The interval of flushing buffered entries to the object store, at least `10ms`, defaults to `100ms`.<br/>Each non-empty timer-triggered flush creates one object, and a batch that reaches `max_batch_bytes` is flushed immediately, so the batch seals on size only when the admitted bytes reach `max_batch_bytes` before the next timer tick; otherwise it seals on the timer, or in `durable` mode earlier, see `durable_batch_wait`.<br/>When writes are sparse, a shorter interval lowers the acknowledgement latency of `durable` appends and raises the number of object requests: timer-triggered sealing creates at most one object per interval per node, and in `enqueued` mode the backlog thresholds can seal earlier. An `enqueued` append does not wait for its batch to seal once it is admitted, but the backlog thresholds can delay admission.<br/>**It's only used when the provider is `experimental_object_store`**. |
 | `wal.durable_batch_wait` | String | `6250us` | How long after its first append a batch may seal in `durable` mode, ahead of `flush_interval`, defaults to `6250us`.<br/>It must be greater than 0 and at most `flush_interval`. At `flush_interval` no batch seals early, whatever `durable_batch_wait_adaptive` says.<br/>A batch seals early only while the creates in flight and the sealed batches not indexed yet are each fewer than `max_in_flight_creates`, and only if neither its size nor the timer seals it first. Sealing early can raise the throughput of writers that wait for each acknowledgement, and it can create more objects, so more object requests.<br/>**It's only used when the provider is `experimental_object_store` and `ack_mode` is `durable`**. |
 | `wal.durable_batch_wait_adaptive` | Bool | `true` | Whether tests at run time decide if batches may seal after `durable_batch_wait`, defaults to `true`.<br/>- `true`: the WAL compares the rate of appended bytes with and without early sealing in short tests. Batches may seal early during about half of each test. Each comparison uses two rates: both leave out the 100 ms with the most bytes on each side, and one also caps other large bursts, so they can differ from the total bytes per second. Early sealing switches on only after a test in which the same rate was more than 1.15 times as high with it in three comparisons, and then stays on for 8 to 64 seconds until the next test.<br/>- `false`: batches may seal after `durable_batch_wait` at any time, within the limits described there, whether or not that raises the throughput.<br/>The gauge `greptime_logstore_object_store_wal_early_seal_allowed` counts the WALs that currently allow batches to seal early, and `greptime_logstore_object_store_wal_early_seal_testing` the WALs that are running a test.<br/>**It's only used when the provider is `experimental_object_store` and `ack_mode` is `durable`**. |
-| `wal.compress_segments` | Bool | `true` | Whether the segments of WAL objects are compressed with LZ4, defaults to `true`.<br/>- `true`: objects are written in format version 2, and a segment of 8 KiB to 16 MiB is compressed if that leaves at most 85% of its length. The first start already writes an object of version 2. From then on, versions without this option do not open the WAL, even if nothing else was written.<br/>- `false`: objects are written in format version 1, uncompressed. Of the versions without this option, v1.4.0 pre-releases from v1.4.0-beta.1 on and nightly builds from v1.4.0-nightly-20261012 on read it. Releases up to v1.3.3 do not run with this provider.<br/>Objects of both format versions are read whatever this says.<br/>Set it to `false` from the first start of an upgraded datanode while a datanode of a version without this option may still read its WAL.<br/>To go back to a version without this option:<br/>1. Stop the instance cleanly and restart it with `false`. The log line `Opened object store WAL under <path> at epoch <epoch>, start object <sequence>` names the path of the WAL and the first object of version 1. The path is relative to the root of the storage that holds the WAL: its `root` option, or `data_home` for local files. A listing of the path without that root shows no objects, which does not mean that none are left.<br/>2. Flush every table, also those the server writes itself, such as `greptime_private.events`, and keep writing until every object below the start object is deleted. The objects are `<path>/objects/<sequence>.wal` under that root. An upload that a crash cut off can still arrive. If it lands below the start object, the running instance does not delete it: when an object stays there although every table is flushed, restart once more with `false` and repeat this step. If it lands above, a few writes fail with `was written by the earlier epoch` in `durable` mode and succeed on retry, and in `enqueued` mode the WAL stops with that error until the next restart.<br/>3. Stop the instance and check every object that is left
```

**File**: `config/datanode.example.toml` (modified, +1/-1)
```diff
@@ -280,7 +280,7 @@ overwrite_entry_start_id = false
 ## 2. Flush every table, also those the server writes itself, such as `greptime_private.events`, and keep writing until every object below the start object is deleted. The objects are `<path>/objects/<sequence>.wal` under that root. An upload that a crash cut off can still arrive. If it lands below the start object, the running instance does not delete it: when an object stays there although every table is flushed, restart once more with `false` and repeat this step. If it lands above, a few writes fail with `was written by the earlier epoch` in `durable` mode and succeed on retry, and in `enqueued` mode the WAL stops with that error until the next restart.
 ## 3. Stop the instance and check every object that is left, also those above the start object, since an upload from before a crash can arrive late. Bytes 8 and 9 of an object, counted from 0, are its format version: `00 01` or `00 02`. If one is `00 02`, start the newer version with `false` again and repeat from step 2.
 ## 4. Remove this option if the older version starts with `--strict`, which rejects it, and start the older version.
-## A region that is never released keeps its objects for good, for example one whose table was dropped during a crash (#9577). No flush reaches it, so the older version cannot open this WAL.
+## A region that is never released keeps its objects for good, for example one whose database was dropped during a crash, or whose table was dropped during a crash by an earlier version (#9577). No flush reaches it, so the older version cannot open this WAL.
 ## **It's only used when the provider is `experimental_object_store`**.
 #+ compress_segments = true
 
```

**File**: `config/metasrv.example.toml` (modified, +1/-1)
```diff
@@ -433,7 +433,7 @@ interval = "10m"
 
 [gc]
 ## Whether GC is enabled. Default to false. Need to be the same with datanode's `mito.gc.enable`
-## If set to false, no GC will be performed
+## If set to false, GC only deletes what is left of dropped tables
 enable = false
 ## Cooldown period between GC operations on the same region.
 gc_cooldown_period = "5m"
```

**File**: `config/standalone.example.toml` (modified, +1/-1)
```diff
@@ -507,7 +507,7 @@ overwrite_entry_start_id = false
 ## 2. Flush every table, also those the server writes itself, such as `greptime_private.events`, and keep writing until every object below the start object is deleted. The objects are `<path>/objects/<sequence>.wal` under that root. An upload that a crash cut off can still arrive. If it lands below the start object, the running instance does not delete it: when an object stays there although every table is flushed, restart once more with `false` and repeat this step. If it lands above, a few writes fail with `was written by the earlier epoch` in `durable` mode and succeed on retry, and in `enqueued` mode the WAL stops with that error until the next restart.
 ## 3. Stop the instance and check every object that is left, also those above the start object, since an upload from before a crash can arrive late. Bytes 8 and 9 of an object, counted from 0, are its format version: `00 01` or `00 02`. If one is `00 02`, start the newer version with `false` again and repeat from step 2.
 ## 4. Remove this option if the older version starts with `--strict`, which rejects it, and start the older version.
-## A region that is never released keeps its objects for good, for example one whose table was dropped during a crash (#9577). No flush reaches it, so the older version cannot open this WAL.
+## A region that is never released keeps its objects for good, for example one whose database was dropped during a crash, or whose table was dropped during a crash by an earlier version (#9577). No flush reaches it, so the older version cannot open this WAL.
 ## **It's only used when the provider is `experimental_object_store`**.
 #+ compress_segments = true
 
```

**File**: `src/cmd/src/standalone.rs` (modified, +13/-1)
```diff
@@ -37,7 +37,9 @@ use common_meta::ddl::flow_meta::FlowMetadataAllocator;
 use common_meta::ddl::table_meta::TableMetadataAllocator;
 use common_meta::ddl::{DdlContext, NoopRegionFailureDetectorControl};
 use common_meta::ddl_manager::{DdlManager, DdlManagerConfiguratorRef, DdlManagerRef};
+use common_meta::dropped_table_gc::DroppedTableGc;
 use common_meta::key::flow::FlowMetadataManager;
+use common_meta::key::runtime_switch::RuntimeSwitchManager;
 use common_meta::key::{TableMetadataManager, TableMetadataManagerRef};
 use common_meta::kv_backend::{ClosableKvBackendRef, KvBackendRef};
 use common_meta::node_manager::{FlownodeRef, NodeManagerRef};
@@ -224,6 +226,7 @@ pub struct Instance {
     frontend: Frontend,
     flownode: FlownodeInstance,
     procedure_manager: ProcedureManagerRef,
+    dropped_table_gc: DroppedTableGc,
     leader_services_controller: Box<dyn StandaloneLeaderServicesController>,
     leader_services_context: LeaderServicesContext,
     /// Closed last on shutdown, see [ClosableKvBackend](common_meta::kv_backend::ClosableKvBackend).
@@ -262,6 +265,7 @@ impl BuiltinApp for Instance {
         self.leader_services_controller
             .start(self.leader_services_context.clone())
             .await?;
+        self.dropped_table_gc.start();
 
         plugins::start_frontend_plugins(&self.frontend.instance)
             .await
@@ -298,6 +302,7 @@ impl BuiltinApp for Instance {
                 .context(error::ShutdownFrontendSnafu),
         );
 
+        self.dropped_table_gc.stop();
         record_shutdown_error(
             self.leader_services_controller
                 .stop(
@@ -734,9 +739,15 @@ impl StartCommand {
             .register_loaders()
             .context(error::InitDdlManagerSnafu)?;
 
+        let ddl_manager = Arc::new(ddl_manager);
+        let dropped_table_gc = DroppedTableGc::new(
+            ddl_manager.clone(),
+            Arc::new(RuntimeSwitchManager::new(kv_backend.clone())),
+        );
+
         let procedure_executor = creator
             .procedure_executor_creator
-            .create(Arc::new(ddl_manager), procedure_manager.clone())
+            .create(ddl_manager, procedure_manager.clone())
             .await?;
 
         let fe_instance = FrontendBuilder::new(
@@ -798,6 +809,7 @@ impl StartCommand {
             frontend,
             flownode,
             procedure_manager,
+            dropped_table_gc,
             leader_services_controller: creator.leader_services_controller,
             leader_services_context,
             metadata_kv_backend,
```

**File**: `src/common/meta/AGENTS.md` (modified, +7/-0)
```diff
@@ -36,6 +36,13 @@ and durable DDL procedures. Metasrv process and service wiring live in
   Replays must finish cache invalidation even after table-name keys are gone;
   physical-region removal follows the logical phase. Keep the legacy single-table
   executor readable for in-flight procedures from older versions.
+- The answer of a datanode to a drop doesn't prove that the region is gone: it deletes the files in
+  the background, and reports success for a region that isn't open. So `DROP TABLE` writes a record
+  with `DroppedTableManager::record` before it changes the metadata of a mito or metric physical
+  table that it drops for good, and `src/common/meta/src/dropped_table_gc.rs` deletes what is left,
+  on the metasrv leader and in standalone, whatever `gc.enable` says. The cleanup finds the regions
+  from the record alone, and skips a table that still exists or can be restored. A drop with a
+  retention deletes the record of an earlier failed drop.
 - Marker-style table options that no region consumes (`greptime.semantic.*`,
   `repartition.column.hint`) go through `AnnotationFamily` in
   `src/table/src/requests.rs` — classification, validation, logical-table
```

**File**: `src/common/meta/src/ddl.rs` (modified, +1/-0)
```diff
@@ -34,6 +34,7 @@ pub mod allocator;
 pub mod alter_database;
 pub mod alter_logical_tables;
 pub mod alter_table;
+pub(crate) mod clean_up_dropped_table;
 pub mod comment_on;
 pub mod create_database;
 pub mod create_flow;
```

**File**: `src/common/meta/src/ddl/clean_up_dropped_table.rs` (added, +159/-0)
```diff
@@ -0,0 +1,159 @@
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
+use async_trait::async_trait;
+use common_procedure::error::{FromJsonSnafu, ToJsonSnafu};
+use common_procedure::{
+    Context as ProcedureContext, Error as ProcedureError, LockKey, Procedure,
+    Result as ProcedureResult, Status,
+};
+use common_telemetry::info;
+use serde::{Deserialize, Serialize};
+use snafu::ResultExt;
+use table::metadata::TableId;
+
+use crate::ddl::DdlContext;
+use crate::ddl::drop_table::executor::DropTableExecutor;
+use crate::ddl::utils::convert_region_routes_to_detecting_regions;
+use crate::error::Result;
+use crate::key::dropped_table::DroppedTableValue;
+use crate::lock_key::{CatalogLock, SchemaLock, TableLock};
+
+/// Deletes everything that a table recorded by
+/// [`DroppedTableManager::record`](crate::key::dropped_table::DroppedTableManager::record) left.
+///
+/// It has a single step, which starts over from the record every time. The record is deleted last, so
+/// the next round of the GC tries again if anything fails.
+pub(crate) struct CleanUpDroppedTableProcedure {
+    context: DdlContext,
+    data: CleanUpDroppedTableData,
+}
+
+#[derive(Debug, Serialize, Deserialize)]
+struct CleanUpDroppedTableData {
+    catalog: String,
+    schema: String,
+    table_id: TableId,
+    /// Leaves the table alone if it was dropped later, in milliseconds since the Unix epoch.
+    dropped_before: i64,
+}
+
+impl CleanUpDroppedTableProcedure {
+    pub(crate) const TYPE_NAME: &'static str = "metasrv-procedure::CleanUpDroppedTable";
+
+    pub(crate) fn new(table: DroppedTableValue, dropped_before: i64, context: DdlContext) -> Self {
+        Self {
+            context,
+            data: CleanUpDroppedTableData {
+                catalog: table.table_name.catalog_name,
+                schema: table.table_name.schema_name,
+                table_id: table.table_id,
+                dropped_before,
+            },
+        }
+    }
+
+    pub(crate) fn from_json(json: &str, context: DdlContext) -> ProcedureResult<Self> {
+        let data = serde_json::from_str(json).context(FromJsonSnafu)?;
+        Ok(Self { context, data })
+    }
+
+    async fn clean_up(&self) -> Result<()> {
+        let table_id = self.data.table_id;
+        let table_metadata_manager = &self.context.table_metadata_manager;
+        let dropped_table_manager = table_metadata_manager.dropped_table_manager();
+        let Some(mut table) = dropped_table_manager.get(table_id).await? else {
+            return Ok(());
+        };
+        // The table may have been dropped again while this procedure waited for the lock.
+        if table.dropped_at >= self.data.dropped_before {
+            return Ok(());
+        }
+        if table_metadata_manager
+            .is_dropped_table_kept(table_id)
+            .await?
+        {
+            return dropped_table_manager.delete(table_id).await;
+        }
+
+        // Nothing can restore the table from here on.
+        table_metadata_manager
+            .delete_dropped_table_metadata(&table)
+            .await?;
+
+        let executor = DropTableExecutor::new(table.table_name.clone(), table_id, false);
+        executor.invalidate_table_cache(&self.context).await?;
+
+        let region_routes = &mut table.table_route.region_routes;
+        table_metadata_manager
+            .table_route_manager()
+            .table_route_storage()
+            .remap_region_routes(region_routes)
+            .await?;
+        // Regions that the failed drop left open refuse the cleanup.
+        executor
+            .on_drop_regions(
+                &self.context.node_manager,
+                &self.context.leader_region_registry,
+                region_routes,
+                false,
+                true,
+                false,
+            )
+            .await?;
+        executor
+            .on_cleanup_regions_offline(
+                &self.context.node_manager,
+                &self.context.leader_region_registry,
+                region_routes,
+                &table.region_info,
+            )
+            .await?;
+        self.context
+            .deregister_failure_detectors(convert_region_routes_to_detecting_regions(region_routes))
+            .await;
+        dropped_table_manager.delete(table_id).await?;
+        info!(
+            "Cleaned up dropped table {}, table_id: {table_id}",
+            table.table_name
+        );
+    
```

---

### Incident Patch 2: `bf443b4d` (2026-12-31)
**Commit Message**: fix(meta): clean up what dropped databases leave (#11990)

* fix(meta): clean up what dropped databases leave

DROP DATABASE now records every physical table before it deletes the metadata,
like DROP TABLE, so the files and the WAL entries of regions that aren't open,
or whose datanode stops, are deleted too.

Signed-off-by: jeremyhi <[REDACTED_EMAIL]>

* fix(meta): clean up a dropped table that a failed restore left a marker of

A restore that fails halfway can leave the drop marker without the table info.
DROP DATABASE deletes only the live metadata, so the cleanup took such a table
for one that can be restored and dropped its record.

Signed-off-by: jeremyhi <[REDACTED_EMAIL]>

* refactor(meta): list the drop markers of a table in one place

The failure test of DROP DATABASE also checks that the table is not recorded.

Signed-off-by: jeremyhi <[REDACTED_EMAIL]>

---------

Signed-off-by: jeremyhi <[REDACTED_EMAIL]>

**File**: `config/config.md` (modified, +2/-2)
```diff
@@ -136,7 +136,7 @@
 | `wal.flush_interval` | String | `100ms` | The interval of flushing buffered entries to the object store, at least `10ms`, defaults to `100ms`.<br/>Each non-empty timer-triggered flush creates one object, and a batch that reaches `max_batch_bytes` is flushed immediately, so the batch seals on size only when the admitted bytes reach `max_batch_bytes` before the next timer tick; otherwise it seals on the timer, or in `durable` mode earlier, see `durable_batch_wait`.<br/>When writes are sparse, a shorter interval lowers the acknowledgement latency of `durable` appends and raises the number of object requests: timer-triggered sealing creates at most one object per interval per node, and in `enqueued` mode the backlog thresholds can seal earlier. An `enqueued` append does not wait for its batch to seal once it is admitted, but the backlog thresholds can delay admission.<br/>**It's only used when the provider is `experimental_object_store`**. |
 | `wal.durable_batch_wait` | String | `6250us` | How long after its first append a batch may seal in `durable` mode, ahead of `flush_interval`, defaults to `6250us`.<br/>It must be greater than 0 and at most `flush_interval`. At `flush_interval` no batch seals early, whatever `durable_batch_wait_adaptive` says.<br/>A batch seals early only while the creates in flight and the sealed batches not indexed yet are each fewer than `max_in_flight_creates`, and only if neither its size nor the timer seals it first. Sealing early can raise the throughput of writers that wait for each acknowledgement, and it can create more objects, so more object requests.<br/>**It's only used when the provider is `experimental_object_store` and `ack_mode` is `durable`**. |
 | `wal.durable_batch_wait_adaptive` | Bool | `true` | Whether tests at run time decide if batches may seal after `durable_batch_wait`, defaults to `true`.<br/>- `true`: the WAL compares the rate of appended bytes with and without early sealing in short tests. Batches may seal early during about half of each test. Each comparison uses two rates: both leave out the 100 ms with the most bytes on each side, and one also caps other large bursts, so they can differ from the total bytes per second. Early sealing switches on only after a test in which the same rate was more than 1.15 times as high with it in three comparisons, and then stays on for 8 to 64 seconds until the next test.<br/>- `false`: batches may seal after `durable_batch_wait` at any time, within the limits described there, whether or not that raises the throughput.<br/>The gauge `greptime_logstore_object_store_wal_early_seal_allowed` counts the WALs that currently allow batches to seal early, and `greptime_logstore_object_store_wal_early_seal_testing` the WALs that are running a test.<br/>**It's only used when the provider is `experimental_object_store` and `ack_mode` is `durable`**. |
-| `wal.compress_segments` | Bool | `true` | Whether the segments of WAL objects are compressed with LZ4, defaults to `true`.<br/>- `true`: objects are written in format version 2, and a segment of 8 KiB to 16 MiB is compressed if that leaves at most 85% of its length. The first start already writes an object of version 2. From then on, versions without this option do not open the WAL, even if nothing else was written.<br/>- `false`: objects are written in format version 1, uncompressed. Of the versions without this option, v1.4.0 pre-releases from v1.4.0-beta.1 on and nightly builds from v1.4.0-nightly-20261012 on read it. Releases up to v1.3.3 do not run with this provider.<br/>Objects of both format versions are read whatever this says.<br/>Set it to `false` from the first start of an upgraded datanode while a datanode of a version without this option may still read its WAL.<br/>To go back to a version without this option:<br/>1. Stop the instance cleanly and restart it with `false`. The log line `Opened object store WAL under <path> at epoch <epoch>, start object <sequence>` names the path of the WAL and the first object of version 1. The path is relative to the root of the storage that holds the WAL: its `root` option, or `data_home` for local files. A listing of the path without that root shows no objects, which does not mean that none are left.<br/>2. Flush every table, also those the server writes itself, such as `greptime_private.events`, and keep writing until every object below the start object is deleted. The objects are `<path>/objects/<sequence>.wal` under that root. An upload that a crash cut off can still arrive. If it lands below the start object, the running instance does not delete it: when an object stays there although every table is flushed, restart once more with `false` and repeat this step. If it lands above, a few writes fail with `was written by the earlier epoch` in `durable` mode and succeed on retry, and in `enqueued` mode the WAL stops with that error until the next restart.<br/>3. Stop the instance and check every object that is left
```

**File**: `config/datanode.example.toml` (modified, +1/-1)
```diff
@@ -280,7 +280,7 @@ overwrite_entry_start_id = false
 ## 2. Flush every table, also those the server writes itself, such as `greptime_private.events`, and keep writing until every object below the start object is deleted. The objects are `<path>/objects/<sequence>.wal` under that root. An upload that a crash cut off can still arrive. If it lands below the start object, the running instance does not delete it: when an object stays there although every table is flushed, restart once more with `false` and repeat this step. If it lands above, a few writes fail with `was written by the earlier epoch` in `durable` mode and succeed on retry, and in `enqueued` mode the WAL stops with that error until the next restart.
 ## 3. Stop the instance and check every object that is left, also those above the start object, since an upload from before a crash can arrive late. Bytes 8 and 9 of an object, counted from 0, are its format version: `00 01` or `00 02`. If one is `00 02`, start the newer version with `false` again and repeat from step 2.
 ## 4. Remove this option if the older version starts with `--strict`, which rejects it, and start the older version.
-## A region that is never released keeps its objects for good, for example one whose database was dropped during a crash, or whose table was dropped during a crash by an earlier version (#9577). No flush reaches it, so the older version cannot open this WAL.
+## A region that is never released keeps its objects for good, for example one whose table or database was dropped during a crash by an earlier version (#9577). No flush reaches it, so the older version cannot open this WAL.
 ## **It's only used when the provider is `experimental_object_store`**.
 #+ compress_segments = true
 
```

**File**: `config/standalone.example.toml` (modified, +1/-1)
```diff
@@ -508,7 +508,7 @@ overwrite_entry_start_id = false
 ## 2. Flush every table, also those the server writes itself, such as `greptime_private.events`, and keep writing until every object below the start object is deleted. The objects are `<path>/objects/<sequence>.wal` under that root. An upload that a crash cut off can still arrive. If it lands below the start object, the running instance does not delete it: when an object stays there although every table is flushed, restart once more with `false` and repeat this step. If it lands above, a few writes fail with `was written by the earlier epoch` in `durable` mode and succeed on retry, and in `enqueued` mode the WAL stops with that error until the next restart.
 ## 3. Stop the instance and check every object that is left, also those above the start object, since an upload from before a crash can arrive late. Bytes 8 and 9 of an object, counted from 0, are its format version: `00 01` or `00 02`. If one is `00 02`, start the newer version with `false` again and repeat from step 2.
 ## 4. Remove this option if the older version starts with `--strict`, which rejects it, and start the older version.
-## A region that is never released keeps its objects for good, for example one whose database was dropped during a crash, or whose table was dropped during a crash by an earlier version (#9577). No flush reaches it, so the older version cannot open this WAL.
+## A region that is never released keeps its objects for good, for example one whose table or database was dropped during a crash by an earlier version (#9577). No flush reaches it, so the older version cannot open this WAL.
 ## **It's only used when the provider is `experimental_object_store`**.
 #+ compress_segments = true
 
```

**File**: `src/common/meta/AGENTS.md` (modified, +7/-6)
```diff
@@ -37,12 +37,13 @@ and durable DDL procedures. Metasrv process and service wiring live in
   physical-region removal follows the logical phase. Keep the legacy single-table
   executor readable for in-flight procedures from older versions.
 - The answer of a datanode to a drop doesn't prove that the region is gone: it deletes the files in
-  the background, and reports success for a region that isn't open. So `DROP TABLE` writes a record
-  with `DroppedTableManager::record` before it changes the metadata of a mito or metric physical
-  table that it drops for good, and `src/common/meta/src/dropped_table_gc.rs` deletes what is left,
-  on the metasrv leader and in standalone, whatever `gc.enable` says. The cleanup finds the regions
-  from the record alone, and skips a table that still exists or can be restored. A drop with a
-  retention deletes the record of an earlier failed drop.
+  the background, and reports success for a region that isn't open. So `DROP TABLE` and `DROP
+  DATABASE` write a record with `DroppedTableManager::record` before they change the metadata of a
+  mito or metric physical table that they drop for good, and
+  `src/common/meta/src/dropped_table_gc.rs` deletes what is left, on the metasrv leader and in
+  standalone, whatever `gc.enable` says. The cleanup finds the regions from the record alone, and
+  skips a table that still exists or can be restored. A drop with a retention deletes the record of
+  an earlier failed drop.
 - Marker-style table options that no region consumes (`greptime.semantic.*`,
   `repartition.column.hint`) go through `AnnotationFamily` in
   `src/table/src/requests.rs` — classification, validation, logical-table
```

**File**: `src/common/meta/src/cache_invalidator.rs` (modified, +2/-9)
```diff
@@ -29,9 +29,7 @@ use crate::key::table_name::TableNameKey;
 use crate::key::table_route::TableRouteKey;
 use crate::key::tombstone::to_tombstone_key;
 use crate::key::view_info::ViewInfoKey;
-use crate::key::{
-    MetadataKey, drop_generation_key, dropped_at_key, purging_key, retention_expires_at_key,
-};
+use crate::key::{MetadataKey, tombstone_marker_keys};
 
 /// KvBackend cache invalidator
 #[async_trait::async_trait]
@@ -107,12 +105,7 @@ where
                     let key = ViewInfoKey::new(*table_id);
                     self.invalidate_key(&key.to_bytes()).await;
 
-                    for key in [
-                        dropped_at_key(*table_id),
-                        retention_expires_at_key(*table_id),
-                        drop_generation_key(*table_id),
-                        purging_key(*table_id),
-                    ] {
+                    for key in tombstone_marker_keys(*table_id) {
                         self.invalidate_key(&to_tombstone_key(&key)).await;
                     }
                 }
```

**File**: `src/common/meta/src/ddl/drop_database/executor.rs` (modified, +63/-2)
```diff
@@ -25,7 +25,7 @@ use crate::ddl::DdlContext;
 use crate::ddl::drop_database::cursor::DropDatabaseCursor;
 use crate::ddl::drop_database::{DropDatabaseContext, DropTableTarget, State};
 use crate::ddl::drop_table::executor::DropTableExecutor;
-use crate::ddl::utils::get_region_wal_options;
+use crate::ddl::utils::get_region_wal_options_for_drop;
 use crate::error::{self, Result};
 use crate::instruction::CacheIdent;
 use crate::key::table_route::TableRouteValue;
@@ -118,13 +118,30 @@ impl State for DropDatabaseExecutor {
         );
 
         // Deletes topic-region mapping if dropping physical table
-        let region_wal_options = get_region_wal_options(
+        let region_wal_options = get_region_wal_options_for_drop(
             &ddl_ctx.table_metadata_manager,
             &table_route_value,
             self.physical_table_id,
         )
         .await?;
 
+        let table_metadata_manager = &ddl_ctx.table_metadata_manager;
+        // A retry may not find the table info any more. It must keep the record of the first attempt.
+        if self.target == DropTableTarget::Physical
+            && let Some(table_info) = table_metadata_manager
+                .table_info_manager()
+                .get(self.table_id)
+                .await?
+        {
+            table_metadata_manager
+                .dropped_table_manager()
+                .record(
+                    &table_info.table_info,
+                    &self.physical_region_routes,
+                    &region_wal_options,
+                )
+                .await?;
+        }
         executor
             .on_destroy_metadata(ddl_ctx, &table_route_value, &region_wal_options)
             .await?;
@@ -277,6 +294,9 @@ mod tests {
             let cursor = state.as_any().downcast_ref::<DropDatabaseCursor>().unwrap();
             assert_eq!(cursor.target, DropTableTarget::Physical);
         }
+        let dropped_table_manager = ddl_context.table_metadata_manager.dropped_table_manager();
+        let record = dropped_table_manager.get(physical_table_id).await.unwrap();
+        assert!(record.is_some());
         // Execute again
         let mut ctx = DropDatabaseContext {
             catalog: DEFAULT_CATALOG_NAME.to_string(),
@@ -296,6 +316,44 @@ mod tests {
         assert!(!status.need_persist());
         let cursor = state.as_any().downcast_ref::<DropDatabaseCursor>().unwrap();
         assert_eq!(cursor.target, DropTableTarget::Physical);
+        let kept = dropped_table_manager.get(physical_table_id).await.unwrap();
+        assert_eq!(kept, record);
+    }
+
+    #[tokio::test]
+    async fn test_next_keeps_metadata_if_table_is_not_recorded() {
+        let ddl_context = new_ddl_context(Arc::new(MockDatanodeManager::new(NaiveDatanodeHandler)));
+        let table_id = create_physical_table(&ddl_context, "phy").await;
+        let region_without_leader = RegionRoute {
+            region: Region::new_test(RegionId::new(table_id, 0)),
+            ..Default::default()
+        };
+        let mut state = DropDatabaseExecutor::new(
+            table_id,
+            table_id,
+            TableName::new(DEFAULT_CATALOG_NAME, DEFAULT_SCHEMA_NAME, "phy"),
+            vec![region_without_leader],
+            DropTableTarget::Physical,
+        );
+        let mut ctx = DropDatabaseContext {
+            catalog: DEFAULT_CATALOG_NAME.to_string(),
+            schema: DEFAULT_SCHEMA_NAME.to_string(),
+            drop_if_exists: false,
+            tables: None,
+            retrying: false,
+        };
+        let err = state.next(&ddl_context, &mut ctx).await.unwrap_err();
+
+        assert!(matches!(err, Error::NoLeader { .. }), "{err:?}");
+        let table_metadata_manager = &ddl_context.table_metadata_manager;
+        let record = table_metadata_manager
+            .dropped_table_manager()
+            .get(table_id)
+            .await
+            .unwrap();
+        assert!(record.is_none());
+        let table_info_manager = table_metadata_manager.table_info_manager();
+        assert!(table_info_manager.get(table_id).await.unwrap().is_some());
     }
 
     #[tokio::test]
@@ -350,6 +408,9 @@ mod tests {
         assert!(!status.need_persist());
         let cursor = state.as_any().downcast_ref::<DropDatabaseCursor>().unwrap();
         assert_eq!(cursor.target, DropTableTarget::Logical);
+        // The regions belong to the physical table.
+        let dropped_table_manager = ddl_context.table_metadata_manager.dropped_table_manager();
+        assert!(dropped_table_manager.table_ids().await.unwrap().is_empty());
         // Checks table info
         ddl_context
             .table_metadata_manager
```

**File**: `src/common/meta/src/ddl/drop_table/metadata.rs` (modified, +11/-21)
```diff
@@ -20,7 +20,7 @@ use store_api::metric_engine_consts::METRIC_ENGINE_NAME;
 use table::metadata::TableInfo;
 
 use crate::ddl::drop_table::DropTableProcedure;
-use crate::ddl::utils::extract_region_wal_options;
+use crate::ddl::utils::get_region_wal_options_for_drop;
 #[cfg(feature = "enterprise")]
 use crate::ddl::utils::is_metric_engine_logical_table;
 use crate::error::{self, Result};
@@ -82,34 +82,24 @@ impl DropTableProcedure {
             physical_table_id == self.data.table_id(),
         );
 
+        let physical_table_route = TableRouteValue::Physical(physical_table_route_value);
         if physical_table_id == self.data.table_id() {
             let engine = &table_info_value.table_info.meta.engine;
             // rollback only if dropping the metric physical table fails
             self.data.allow_rollback = engine.as_str() == METRIC_ENGINE_NAME;
 
             // Deletes topic-region mapping if dropping physical table
-            let datanode_table_values = self
-                .context
-                .table_metadata_manager
-                .datanode_table_manager()
-                .regions(physical_table_id, &physical_table_route_value)
-                .await?;
-            self.data.region_wal_options = if datanode_table_values.is_empty() {
-                // The rollback of an earlier drop that failed halfway left them in the tombstones. An
-                // entry has the options of every region, so any entry that is left is enough.
-                self.context
-                    .table_metadata_manager
-                    .dropped_region_wal_options(
-                        physical_table_id,
-                        &TableRouteValue::Physical(physical_table_route_value.clone()),
-                    )
-                    .await?
-            } else {
-                extract_region_wal_options(&datanode_table_values)?
-            };
+            self.data.region_wal_options = get_region_wal_options_for_drop(
+                &self.context.table_metadata_manager,
+                &physical_table_route,
+                physical_table_id,
+            )
+            .await?;
         }
 
-        self.data.physical_region_routes = physical_table_route_value.region_routes;
+        self.data.physical_region_routes = physical_table_route
+            .into_physical_table_route()
+            .region_routes;
         self.data.physical_table_id = Some(physical_table_id);
 
         Ok(table_info_value.table_info)
```

**File**: `src/common/meta/src/ddl/utils.rs` (modified, +24/-0)
```diff
@@ -231,6 +231,30 @@ pub async fn get_region_wal_options(
     Ok(region_wal_options)
 }
 
+/// Gets the WAL options of a table that is about to be dropped. They are in the tombstones if the
+/// rollback of an earlier drop failed before it restored any datanode entry. An entry has the options
+/// of every region, so any entry that is left is enough.
+pub(crate) async fn get_region_wal_options_for_drop(
+    table_metadata_manager: &TableMetadataManager,
+    table_route_value: &TableRouteValue,
+    physical_table_id: TableId,
+) -> Result<RegionWalOptions> {
+    let TableRouteValue::Physical(table_route) = table_route_value else {
+        return Ok(RegionWalOptions::new());
+    };
+    let datanode_table_values = table_metadata_manager
+        .datanode_table_manager()
+        .regions(physical_table_id, table_route)
+        .await?;
+    if datanode_table_values.is_empty() {
+        table_metadata_manager
+            .dropped_region_wal_options(physical_table_id, table_route_value)
+            .await
+    } else {
+        extract_region_wal_options(&datanode_table_values)
+    }
+}
+
 /// Extracts region wal options from [DatanodeTableValue]s.
 pub fn extract_region_wal_options(
     datanode_table_values: &Vec<DatanodeTableValue>,
```

---

### Incident Patch 3: `c7c34acd` (2026-12-31)
**Commit Message**: fix(mito2): refuse unappliable rows before the WAL append (#11827)

* test(mito2): show refused writes reaching the WAL

A put or bulk insert with the largest timestamp, or with a malformed sparse
primary key, is refused but already appended to the WAL. These tests check
that the last entry id does not move for a refused write.

They fail until the next commit.

Signed-off-by: dayan02dev <[REDACTED_EMAIL]>

* fix(mito2): refuse unappliable rows before the WAL append

A write with the largest timestamp, or with a malformed sparse primary key,
was refused only when the memtable applied it, after its WAL append. The
client got an error, but the write was durable and failed again at every
replay.

Check both before the WAL append: the time index in the region worker, and
the sparse keys where the request is built. The sparse key check moves
there from the memtable conversion; replay runs it on each entry instead,
as the WAL can hold such writes from older releases. Each distinct key is
still checked once per batch.

Refs #8809

Signed-off-by: dayan02dev <[REDACTED_EMAIL]>

* test(mito2): cover the sparse key check of deletes

A delete with a malformed sparse primary key is refused befo

**File**: `src/mito2/benches/bench_sparse_write.rs` (modified, +9/-3)
```diff
@@ -12,7 +12,8 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
-//! Measures the sparse row and bulk conversion paths used by ingestion and WAL replay.
+//! Measures the sparse row and bulk conversion paths used by ingestion and WAL replay, with the
+//! check of encoded keys that writes run before the WAL append.
 //! Input preparation, TSID calculation, protocol decoding, and I/O are excluded.
 
 use std::hint::black_box;
@@ -33,6 +34,7 @@ use datatypes::schema::ColumnSchema;
 use mito_codec::key_values::KeyValues;
 use mito_codec::row_converter::{self, CompositeValues, PrimaryKeyCodec, SparsePrimaryKeyCodec};
 use mito2::memtable::bulk::part::{self, BulkPart, BulkPartConverter};
+use mito2::request::{check_sparse_key_column, check_sparse_rows};
 use mito2::sst::{self, FlatSchemaOptions};
 use store_api::codec::PrimaryKeyEncoding;
 use store_api::metadata::{ColumnMetadata, RegionMetadataBuilder, RegionMetadataRef};
@@ -343,7 +345,9 @@ fn bench_sparse_write(c: &mut Criterion) {
                 b.iter_batched(
                     new_converter,
                     |mut converter| {
-                        converter.append_key_values(black_box(&rows)).unwrap();
+                        let rows = black_box(&rows);
+                        check_sparse_rows(rows.mutation.rows.as_ref().unwrap()).unwrap();
+                        converter.append_key_values(rows).unwrap();
                         black_box(converter.convert().unwrap())
                     },
                     // A wide-label batch can own tens of MiB; do not retain many outputs.
@@ -353,7 +357,9 @@ fn bench_sparse_write(c: &mut Criterion) {
 
             for (input, dictionary) in [("bulk_binary", false), ("bulk_dictionary", true)] {
                 let part = build_bulk(&keys, dictionary);
-                let convert = |part| {
+                let convert = |part: BulkPart| {
+                    let batch = check_sparse_key_column(part.batch.clone()).unwrap();
+                    let part = BulkPart { batch, ..part };
                     part::convert_bulk_part(part, &metadata, codec.clone(), schema.clone(), true)
                         .unwrap()
                         .unwrap()
```

**File**: `src/mito2/src/engine/basic_test.rs` (modified, +5/-4)
```diff
@@ -873,15 +873,16 @@ async fn test_sparse_delete_rejects_invalid_time_index() {
     let RegionRequest::Put(put) = sparse_metric_put(key, 0, None) else {
         unreachable!()
     };
+    // The encoded primary key stays first, as a sparse write must have it there.
+    let mut misplaced_ts = put.rows.clone();
+    misplaced_ts.schema.swap(1, 2);
+    misplaced_ts.rows[0].values.swap(1, 2);
     let mut rows = put.rows;
     rows.schema.truncate(2);
     rows.rows[0].values.truncate(2);
 
-    let mut null_ts = rows.clone();
+    let mut null_ts = rows;
     null_ts.rows[0].values[1].value_data = None;
-    let mut misplaced_ts = rows;
-    misplaced_ts.schema.swap(0, 1);
-    misplaced_ts.rows[0].values.swap(0, 1);
     for (rows, reason) in [
         (null_ts, "column ts is not null but input has null"),
         (misplaced_ts, "time index column ts in the second column"),
```

**File**: `src/mito2/src/engine/bulk_insert_validation_test.rs` (modified, +172/-4)
```diff
@@ -29,8 +29,8 @@ use datatypes::arrow::datatypes::{Field, Int64Type, Schema};
 use datatypes::prelude::ConcreteDataType;
 use store_api::region_engine::RegionEngine;
 use store_api::region_request::{
-    AlterKind, ModifyColumnType, RegionAlterRequest, RegionBulkInsertsRequest, RegionPutRequest,
-    RegionRequest,
+    AlterKind, ModifyColumnType, RegionAlterRequest, RegionBulkInsertsRequest, RegionDeleteRequest,
+    RegionPutRequest, RegionRequest,
 };
 use store_api::storage::{RegionId, ScanRequest};
 
@@ -82,6 +82,11 @@ fn bulk_insert(region_id: RegionId, columns: Vec<(Field, ArrayRef)>) -> RegionBu
     }
 }
 
+fn last_entry_id(engine: &MitoEngine, region_id: RegionId) -> u64 {
+    let region = engine.find_region(region_id).unwrap();
+    region.version_control.current().last_entry_id
+}
+
 async fn scan_num_rows(engine: &MitoEngine, region_id: RegionId) -> usize {
     let stream = engine
         .scan_to_stream(region_id, ScanRequest::default())
@@ -93,9 +98,14 @@ async fn scan_num_rows(engine: &MitoEngine, region_id: RegionId) -> usize {
 
 #[tokio::test]
 async fn test_encoded_sparse_keys_reject_whole_batch_and_replay() {
+    use api::v1::bulk_wal_entry::Body;
     use api::v1::value::ValueData;
-    use api::v1::{ColumnDataType, WriteHint};
+    use api::v1::{BulkWalEntry, ColumnDataType, Mutation, OpType, WalEntry, WriteHint};
     use mito_codec::row_converter::SparsePrimaryKeyCodec;
+    use store_api::logstore::provider::Provider;
+
+    use crate::test_util::LogStoreImpl;
+    use crate::wal::Wal;
 
     for bulk in [false, true] {
         let mut env = TestEnv::new().await;
@@ -165,15 +175,94 @@ async fn test_encoded_sparse_keys_reject_whole_batch_and_replay() {
                 })
             }
         };
+        let entry_id_before_refused = last_entry_id(&engine, region_id);
         let error = engine
             .handle_request(region_id, request(&malformed))
             .await
             .unwrap_err();
         assert_eq!(StatusCode::InvalidArguments, error.status_code());
         assert_eq!(0, scan_num_rows(&engine, region_id).await);
-        // Byte validation follows WAL append; replay must also discard the malformed batch.
+        assert_eq!(
+            entry_id_before_refused,
+            last_entry_id(&engine, region_id),
+            "bulk: {bulk}, the malformed batch reached the WAL"
+        );
+        if let RegionRequest::Put(put) = request(&malformed) {
+            let error = engine
+                .handle_request(
+                    region_id,
+                    RegionRequest::Delete(RegionDeleteRequest {
+                        rows: put.rows,
+                        hint: put.hint,
+                        partition_expr_version: None,
+                    }),
+                )
+                .await
+                .unwrap_err();
+            assert_eq!(StatusCode::InvalidArguments, error.status_code());
+            assert_eq!(
+                entry_id_before_refused,
+                last_entry_id(&engine, region_id),
+                "the malformed delete reached the WAL"
+            );
+        }
+
+        // A release that checked the keys after the WAL append left such writes in the WAL. The
+        // replay doesn't apply them, but publishes their sequences.
+        let version = engine
+            .find_region(region_id)
+            .unwrap()
+            .version_control
+            .current();
+        let sequence = version.committed_sequence + 1;
+        let entry = match request(&malformed) {
+            RegionRequest::BulkInserts(bulk) => WalEntry {
+                mutations: vec![],
+                bulk_entries: vec![BulkWalEntry {
+                    sequence,
+                    max_ts: 1000,
+                    min_ts: 0,
+                    timestamp_index: 2,
+                    body: Some(Body::ArrowIpc(bulk.raw_data)),
+                }],
+            },
+            RegionRequest::Put(put) => WalEntry {
+                mutations: vec![Mutation {
+                    op_type: OpType::Put as i32,
+                    sequence,
+                    rows: Some(put.rows),
+                    write_hint: put.hint,
+                }],
+                bulk_entries: vec![],
+            },
+            _ => unreachable!(),
+        };
+        let LogStoreImpl::RaftEngine(log_store) = env.get_log_store().unwrap() else {
+            unreachable!()
+        };
+        let wal = Wal::new(log_store);
+        let mut writer = wal.writer();
+        writer
+            .add_entry(
+                region_id,
+                version.last_entry_id + 1,
+                &entry,
+                &Provider::raft_engine_provider(region_id.as_u64()),
+            )
+            .unwrap();
+        writer.write_to_wal().await.unwrap();
         reopen_region(&engine, region_id, table_dir.clone(), true, options.clone()).await;
         assert_eq!(0, scan_num_rows(&engine, region_id).await);
+        let replayed 
```

**File**: `src/mito2/src/engine/skip_wal_test.rs` (modified, +0/-40)
```diff
@@ -17,7 +17,6 @@ use std::sync::Arc;
 use std::time::Duration;
 
 use api::v1::Rows;
-use api::v1::value::ValueData;
 use common_error::ext::ErrorExt;
 use common_wal::options::{WAL_OPTIONS_KEY, WalOptions};
 use rstest::rstest;
@@ -1102,42 +1101,3 @@ async fn test_close_request_skip_wal_during_flush(#[case] new_skip_wal: bool) {
     .unwrap();
     assert_eq!(actual, expected);
 }
-
-/// A skip-WAL write that installs no row leaves the region without skip-WAL rows, so its
-/// downgrade does not report rows that do not exist.
-#[tokio::test]
-async fn test_skip_wal_write_that_installs_nothing_leaves_no_skip_wal_rows() {
-    let mut env = TestEnv::with_prefix("skip-wal-write-installs-nothing").await;
-    let engine = env.create_engine(MitoConfig::default()).await;
-    let region_id = RegionId::new(1, 1);
-    let request = CreateRequestBuilder::new().build();
-    let schema = rows_schema(&request);
-    engine
-        .handle_request(region_id, RegionRequest::Create(request))
-        .await
-        .unwrap();
-    // No time partition can hold this timestamp, so the write fails before it installs a row.
-    let mut rows = build_rows(0, 1);
-    rows[0].values[2].value_data = Some(ValueData::TimestampMillisecondValue(i64::MAX));
-    let put = RegionPutRequest {
-        skip_wal: true,
-        rows: Rows { schema, rows },
-        hint: None,
-        partition_expr_version: None,
-    };
-    let error = engine
-        .handle_request(region_id, RegionRequest::Put(put))
-        .await
-        .unwrap_err();
-    assert!(format!("{error:?}").contains("out of range"), "{error:?}");
-
-    assert!(
-        engine
-            .get_region(region_id)
-            .unwrap()
-            .version()
-            .memtables
-            .is_empty()
-    );
-    assert!(!engine.has_skip_wal_writes(region_id));
-}
```

**File**: `src/mito2/src/engine/wal_replay_test.rs` (modified, +209/-2)
```diff
@@ -597,9 +597,76 @@ async fn test_replay_keeps_acknowledged_row_after_time_window_grows() {
     assert_eq!(vec!["acked"], stored_tags(&engine, region_id).await);
 }
 
+/// A time index filled from a default of the largest timestamp is refused before the WAL append
+/// too.
+#[tokio::test]
+async fn test_largest_default_time_index_is_refused_before_wal() {
+    use datatypes::schema::ColumnDefaultConstraint;
+
+    let mut env = TestEnv::new().await;
+    let engine = env.create_engine(MitoConfig::default()).await;
+    let region_id = RegionId::new(1, 1);
+    let mut request = CreateRequestBuilder::new()
+        .with_ts_type(ConcreteDataType::timestamp_nanosecond_datatype())
+        .build();
+    let mut schema = rows_schema(&request);
+    let time_index = request
+        .column_metadatas
+        .iter_mut()
+        .find(|column| column.semantic_type == SemanticType::Timestamp)
+        .unwrap();
+    time_index.column_schema = time_index
+        .column_schema
+        .clone()
+        .with_default_constraint(Some(ColumnDefaultConstraint::Value(
+            datatypes::value::Value::Timestamp(common_time::Timestamp::new_nanosecond(i64::MAX)),
+        )))
+        .unwrap();
+    engine
+        .handle_request(region_id, RegionRequest::Create(request))
+        .await
+        .unwrap();
+
+    schema.retain(|column| column.semantic_type != SemanticType::Timestamp as i32);
+    let entry_id_before_refused = engine
+        .find_region(region_id)
+        .unwrap()
+        .version_control
+        .current()
+        .last_entry_id;
+    let error = engine
+        .handle_request(
+            region_id,
+            RegionRequest::Put(RegionPutRequest {
+                rows: Rows {
+                    schema,
+                    rows: vec![row(vec![
+                        ValueData::StringValue("a".to_string()),
+                        ValueData::F64Value(1.0),
+                    ])],
+                },
+                hint: None,
+                skip_wal: false,
+                partition_expr_version: None,
+            }),
+        )
+        .await
+        .unwrap_err();
+    assert_eq!(StatusCode::InvalidArguments, error.status_code());
+    assert!(format!("{error:?}").contains("out of range"), "{error:?}");
+    assert_eq!(
+        entry_id_before_refused,
+        engine
+            .find_region(region_id)
+            .unwrap()
+            .version_control
+            .current()
+            .last_entry_id
+    );
+}
+
 /// Rows are readable up to both ends of the time index, whose partitions are cut there. The
-/// largest timestamp is refused, but its write is in the WAL already and must not stop the region
-/// from opening.
+/// largest timestamp is refused before the WAL append, so a replay never meets it.
 #[rstest::rstest]
 #[tokio::test]
 async fn test_rows_at_time_index_limits_survive_restart(#[values(false, true)] flat_format: bool) {
@@ -632,12 +699,22 @@ async fn test_rows_at_time_index_limits_survive_restart(#[values(false, true)] f
         .await
         .unwrap();
     assert_eq!(rows.len(), written.affected_rows);
+    let last_entry_id = |engine: &MitoEngine| {
+        let region = engine.find_region(region_id).unwrap();
+        region.version_control.current().last_entry_id
+    };
+    let entry_id_before_refused = last_entry_id(&engine);
     for refused in [&[("max", i64::MAX)][..], &[("one", 1), ("max", i64::MAX)]] {
         let error = engine
             .handle_request(region_id, put(&schema, refused))
             .await
             .unwrap_err();
         assert_eq!(StatusCode::InvalidArguments, error.status_code());
+        assert_eq!(
+            entry_id_before_refused,
+            last_entry_id(&engine),
+            "a refused write reached the WAL: {error:?}"
+        );
     }
     let expected = ["max-1", "min", "min+1", "zero"];
     assert_eq!(expected, stored_tags(&engine, region_id).await[..]);
@@ -669,3 +746,133 @@ async fn test_rows_at_time_index_limits_survive_restart(#[values(false, true)] f
         .unwrap();
     assert_eq!(expected, stored_tags(&engine, region_id).await[..]);
 }
+
+/// A legacy `Datetime` time index of the largest value is refused before the WAL append, like
+/// the timestamp types.
+#[tokio::test]
+async fn test_largest_datetime_time_index_is_refused_before_wal() {
+    let mut env = TestEnv::new().await;
+    let engine = env.create_engine(MitoConfig::default()).await;
+    let region_id = RegionId::new(1, 1);
+    let request = CreateRequestBuilder::new()
+        .with_ts_type(ConcreteDataType::timestamp_microsecond_datatype())
+        .build();
+    let mut schema = rows_schema(&request);
+    engine
+        .handle_request(region_id, RegionRequest::Create(request))
+        .await
+        .unwrap();
+    let time_index = schema
+        .iter_mut()
+        .find(|column| column.semantic_type == SemanticType::Timestamp as i32)
+        .unwrap();
+    time_index.datatype = Colu
```

**File**: `src/mito2/src/memtable/bulk/part.rs` (modified, +215/-125)
```diff
@@ -31,21 +31,22 @@ use datafusion_common::pruning::PruningStatistics;
 use datafusion_expr::utils::expr_to_columns;
 use datatypes::arrow;
 use datatypes::arrow::array::{
-    Array, ArrayData, ArrayRef, BinaryArray, BooleanArray, DictionaryArray, MAX_INLINE_VIEW_LEN,
-    OffsetSizeTrait, StringDictionaryBuilder, TimestampMicrosecondArray, TimestampMillisecondArray,
-    TimestampNanosecondArray, TimestampSecondArray, UInt8Array, UInt32Array, UInt64Array,
+    Array, ArrayBuilder, ArrayData, ArrayRef, BinaryArray, BinaryBuilder, BooleanArray,
+    DictionaryArray, MAX_INLINE_VIEW_LEN, OffsetSizeTrait, StringDictionaryBuilder,
+    TimestampMicrosecondArray, TimestampMillisecondArray, TimestampNanosecondArray,
+    TimestampSecondArray, UInt8Array, UInt32Array, UInt64Array,
 };
 use datatypes::arrow::compute::{SortColumn, SortOptions, concat_batches};
 use datatypes::arrow::datatypes::{
     DataType as ArrowDataType, Field, Schema, SchemaRef, TimeUnit, UInt32Type,
 };
+use datatypes::arrow::error::ArrowError;
 use datatypes::data_type::DataType;
 use datatypes::extension::json::align_schema_with_json_array;
 use datatypes::prelude::{MutableVector, Vector};
 use datatypes::value::ValueRef;
 use datatypes::vectors::Helper;
 use mito_codec::key_values::{KeyValue, KeyValues};
-use mito_codec::row_converter::sparse::SparsePrimaryKeyValidator;
 use mito_codec::row_converter::{PrimaryKeyCodec, SortField, build_primary_key_codec_with_fields};
 use parquet::arrow::ArrowWriter;
 use parquet::basic::{Compression, ZstdLevel};
@@ -146,12 +147,12 @@ impl TryFrom<&BulkPart> for BulkWalEntry {
                 body: Some(Body::ArrowIpc(ipc.clone())),
             })
         } else {
+            // Admission hands sparse keys on as a dictionary, which the encoder can't write.
+            let batch = decode_sparse_key_dictionary(&value.batch)?;
             let mut encoder = FlightEncoder::default();
-            let schema_bytes = encoder
-                .encode_schema(value.batch.schema().as_ref())
-                .data_header;
+            let schema_bytes = encoder.encode_schema(batch.schema().as_ref()).data_header;
             let [rb_data] = encoder
-                .encode(FlightMessage::RecordBatch(value.batch.clone()))
+                .encode(FlightMessage::RecordBatch(batch))
                 .try_into()
                 .map_err(|_| {
                     error::UnsupportedOperationSnafu {
@@ -174,6 +175,39 @@ impl TryFrom<&BulkPart> for BulkWalEntry {
     }
 }
 
+/// Returns `batch` with a dictionary encoded sparse primary key column cast to binary.
+fn decode_sparse_key_dictionary(batch: &RecordBatch) -> Result<RecordBatch> {
+    let schema = batch.schema();
+    let Some((index, field)) = schema.column_with_name(PRIMARY_KEY_COLUMN_NAME) else {
+        return Ok(batch.clone());
+    };
+    let ArrowDataType::Dictionary(_, value) = field.data_type() else {
+        return Ok(batch.clone());
+    };
+    let keys = arrow::compute::cast(batch.column(index), value).context(ComputeArrowSnafu)?;
+    replace_column(batch, index, keys)
+}
+
+/// Returns `batch` with the column at `index` replaced by `column`, whose type the field takes.
+pub(crate) fn replace_column(
+    batch: &RecordBatch,
+    index: usize,
+    column: ArrayRef,
+) -> Result<RecordBatch> {
+    let schema = batch.schema();
+    let mut fields = schema.fields().to_vec();
+    fields[index] = Arc::new(
+        fields[index]
+            .as_ref()
+            .clone()
+            .with_data_type(column.data_type().clone()),
+    );
+    let mut columns = batch.columns().to_vec();
+    columns[index] = column;
+    let schema = Arc::new(Schema::new_with_metadata(fields, schema.metadata().clone()));
+    RecordBatch::try_new(schema, columns).context(NewRecordBatchSnafu)
+}
+
 impl BulkPart {
     pub(crate) fn schema(&self) -> SchemaRef {
         self.batch.schema()
@@ -877,6 +911,79 @@ impl PrimaryKeyColumnBuilder {
     }
 }
 
+/// Builds the dictionary of encoded sparse primary keys. A key is looked up by its table id and
+/// TSID and then compared in full, so a repeated key is not hashed in full. The output equals
+/// [PrimaryKeyArrayBuilder]'s for the same keys.
+#[derive(Default)]
+struct SparseKeyArrayBuilder {
+    /// Index of the first key with each table id and TSID.
+    first_by_series: hashbrown::HashMap<Option<(u32, u64)>, u32>,
+    /// Indices of the keys that differ from the first key with the same ids.
+    others: hashbrown::HashMap<Vec<u8>, u32>,
+    values: BinaryBuilder,
+    indices: Vec<u32>,
+}
+
+impl SparseKeyArrayBuilder {
+    fn append(&mut self, key: &[u8]) -> std::result::Result<(), ArrowError> {
+        let next =
+            u32::try_from(self.values.len()).map_err(|_| ArrowError::DictionaryKeyOverflowError)?;
+        let series = mito_codec::row_converter::sparse::read_prevalidated_series_ids(key);
+        let mut index = *self.first_by_series.entry(series).or_insert(next);
+        if index !
```

**File**: `src/mito2/src/memtable/time_partition.rs` (modified, +8/-2)
```diff
@@ -660,9 +660,8 @@ impl TimePartitions {
         min: Timestamp,
         max: Timestamp,
     ) -> Result<(Vec<&'a TimePartition>, Vec<Timestamp>)> {
-        // No partition holds the largest timestamp, so its row would be filtered out.
         ensure!(
-            max.value() < i64::MAX,
+            fits_time_partition(max.value()),
             InvalidRequestSnafu {
                 region_id: self.metadata.region_id,
                 reason: format!("Timestamp out of range: {max:?}"),
@@ -841,6 +840,13 @@ impl TimePartitions {
     }
 }
 
+/// Returns whether a time partition can hold the time index `value`. Partitions are cut at both
+/// ends of the time index and their end is exclusive, so none holds the largest value. Writes check
+/// this before the WAL append, so the replay of an accepted write never fails on it.
+pub(crate) fn fits_time_partition(value: i64) -> bool {
+    value < i64::MAX
+}
+
 /// Computes the start timestamp of the partition for `ts`.
 fn partition_start_timestamp(ts: Timestamp, bucket: Duration) -> Option<Timestamp> {
     PartTimeRange::containing(ts, bucket).map(|range| range.min_timestamp)
```

**File**: `src/mito2/src/region/opener.rs` (modified, +29/-2)
```diff
@@ -74,7 +74,7 @@ use crate::region::{
     StorageStatsSnapshot,
 };
 use crate::region_write_ctx::{RegionWriteCtx, WriteSource};
-use crate::request::OptionOutputTx;
+use crate::request::{OptionOutputTx, check_sparse_key_column, check_sparse_rows};
 use crate::schedule::scheduler::SchedulerRef;
 use crate::sst::FormatType;
 use crate::sst::file::{FileFormat, FileHandle};
@@ -1096,16 +1096,28 @@ pub(crate) async fn replay_entry(
         WriteSource::WalReplay,
     );
     let region_metadata = region_write_ctx.version().metadata.clone();
+    // Writes check their sparse keys before the WAL append, so an entry written before that check
+    // existed may hold a malformed key. Such a write is not applied.
     for mut mutation in entry.mutations {
+        let mut sparse_keys = Ok(());
         if let Some(rows) = &mut mutation.rows {
             let encoding = infer_primary_key_encoding_from_hint(mutation.write_hint.as_ref());
             normalize_replayed_rows(region_id, &region_metadata, rows, encoding)?;
+            if encoding == PrimaryKeyEncoding::Sparse {
+                sparse_keys = check_sparse_rows(rows);
+            }
         }
-        rows_replayed += mutation
+        let num_rows = mutation
             .rows
             .as_ref()
             .map(|rows| rows.rows.len())
             .unwrap_or(0);
+        rows_replayed += num_rows;
+        if let Err(err) = sparse_keys {
+            log_rejected_replay(region_id, last_entry_id, &err);
+            region_write_ctx.skip_rejected(mutation.sequence, num_rows);
+            continue;
+        }
         region_write_ctx.push_mutation(
             mutation.op_type,
             mutation.rows,
@@ -1129,6 +1141,14 @@ pub(crate) async fn replay_entry(
         rows_replayed += part.num_rows();
         // During replay, we should adopt the sequence from WAL.
         let bulk_sequence_from_wal = part.sequence;
+        match check_sparse_key_column(part.batch.clone()) {
+            Ok(batch) => part.batch = batch,
+            Err(err) => {
+                log_rejected_replay(region_id, last_entry_id, &err);
+                region_write_ctx.skip_rejected(bulk_sequence_from_wal, part.num_rows());
+                continue;
+            }
+        }
         ensure!(
             region_write_ctx.push_bulk(
                 OptionOutputTx::none(),
@@ -1151,6 +1171,13 @@ pub(crate) async fn replay_entry(
     Ok(rows_replayed)
 }
 
+fn log_rejected_replay(region_id: RegionId, entry_id: EntryId, err: &error::Error) {
+    error!(
+        err; "Skipped a replayed write that fails its checks, region: {}, entry id: {}",
+        region_id, entry_id
+    );
+}
+
 /// Gives each column of a replayed mutation that `KeyValues` decodes the protobuf type of the
 /// region column it is read as; the WAL column type is never converted. Columns that `KeyValues`
 /// doesn't decode are left as they are. A list or struct value that can't be decoded with the
```

#### Recent Merged Pull Requests:
- **PR #12022** (2026-12-31): chore: bump DataFusion for faster planning on wide tables [Backport release/v1.4] (@killme2008)
- **PR #12021** (2026-12-31): chore: bump DataFusion for faster planning on wide tables (@killme2008)
- **PR #12013** (2026-12-31): feat(admin): clear selected caches across datanodes (@WenyXu)
- **PR #12012** (2026-12-31): fix(mito2): let external writers batch Narthex series decisions (@v0y4g3r)
- **PR #12010** (2026-12-31): perf(table): limit scan key lookups to the projected prefix (@evenyag)
- **PR #12009** (2026-12-31): fix(meta-srv): count only submitted failover migrations toward the timeout [Backport release/v1.4] (@killme2008)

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
