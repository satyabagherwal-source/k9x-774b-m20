# Domain G — Architecture Intelligence: Architecture Intelligence: t8y2-dbx-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "t8y2-dbx-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T16:45:00.737Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-t8y2-dbx-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [t8y2-dbx-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T16:45:00.737Z`  
> **Learning ID**: `LEARN-EVO-t8y2-dbx-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from t8y2-dbx-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/t8y2-dbx-learnings.md`  
> **Source**: github ([https://github.com/t8y2/dbx](https://github.com/t8y2/dbx))  
> **Source Version**: `9e55debc`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T16:44:50.851Z  
> **Learning ID**: `learn-github-t8y2-dbx`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): t8y2/dbx

> **Canonical Artifact**: `07_PROJECT_LEARNING/t8y2-dbx-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/t8y2/dbx](https://github.com/t8y2/dbx))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2027-01-01T16:44:50.844Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `t8y2/dbx`
- **Description**: lightweight cross-platform database client for 100+ databases, including MySQL, PostgreSQL, SQLite, Redis, MongoDB, DuckDB, SQL Server, and Dameng. Built-in AI, MCP Server, CLI, desktop and Docker. | 轻量级跨平台数据库管理工具，支持 MySQL、PostgreSQL、SQLite、Redis、MongoDB、达梦等 100+ 数据库，提供桌面端、Docker、CLI、内置 AI 助手和 MCP。
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 35658 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `agents/drivers/oracle-go/pldebug_statement.go`
```
package main

import (
	"context"
	"database/sql/driver"
	"errors"
	"fmt"
	"time"
)

type plDebugStatement struct {
	driver.Stmt
	allocation     *plDebugAllocation
	closeRequested bool
	closeStarted   bool
	closeDone      chan struct{}
	closeDeadline  time.Time
	closeErr       error
}

func (s *plDebugStatement) Close() error {
	a := s.allocation
	a.mu.Lock()
	if !s.closeRequested {
		s.closeRequested = true
		s.closeDone = make(chan struct{})
		a.closingStatements++
		s.closeDeadline = time.Now().Add(plDebugReleaseTimeout)
		if !a.cleanupDeadline.IsZero() && a.cleanupDeadline.Before(s.closeDeadline) {
			s.closeDeadline = a.cleanupDeadline
		}
	}
	if a.active != nil || a.unknown || len(a.rows) != 0 {
		a.mu.Unlock()
		return errPLDebugAllocationUnknown
	}
	if !s.closeStarted {
		s.closeStarted = true
		go s.closeRaw()
	}
	done, deadline := s.closeDone, s.closeDeadline
	a.mu.Unlock()
	select {
	case <-done:
		return s.result()
	default:
	}
	timer := time.NewTimer(time.Until(deadline))
	defer timer.Stop()
	select {
	case <-done:
		return s.result()
	case <-timer.C:
		return errPLDebugAllocationUnknown
	}
}

func (s *plDebugStatement) result() error {
	s.allocation.mu.Lock()
	defer s.allocation.mu.Unlock()
	return s.closeErr
}

func (s *plDebugStatement) closeRaw() {
	var err error
	defer func() {
		if recovered := recover(); recovered != nil {
			err = fmt.Errorf("PL/SQL statement close panicked: %v", recovered)
		}
		a := s.allocation
		a.mu.Lock()
		s.closeErr = err
		if err != nil {
			a.unknown = true
		} else {
			delete(a.statements, s)
		}
		a.closingStatements--
		close(s.closeDone)
		retiring := a.retiring && !a.unknown && len(a.statements) == 0 && len(a.rows) == 0
		a.mu.Unlock()
		if retiring {
			_ = a.close()
		}
	}()
	err = s.Stmt.Close()
}

func (s *plDebugStatement) CheckNamedValue(value *driver.NamedValue) error {
	if checker, ok := s.Stmt.(driver.NamedValueChecker); ok {
		return checker.CheckNamedValue(value)
	}
	return driver.ErrSkip
}

func (s *plDebugStatement) ExecContext(ctx context.Context, args []driver.NamedValue) (driver.Result, error) {
	return s.allocation.exec(ctx, func(private context.Context) (driver.Result, error) {
		if stmt, ok := s.Stmt.(driver.StmtExecContext); ok {
			return stmt.ExecContext(private, args)
		}
		values := make([]driver.Value, len(args))
		for i, arg := range args {
			if arg.Name != "" {
				return nil, errors.New("legacy PL/SQL statement does not support named arguments")
			}
			values[i] = arg.Value
		}
		return s.Stmt.Exec(values)
	})
}

func (s *plDebugStatement) Exec(args []driver.Value) (driver.Result, error) {
	values := make([]driver.NamedValue, len(args))
	for i, arg := range args {
		values[i] = driver.NamedValue{Ordinal: i + 1, Value: arg}
	}
	return s.ExecContext(context.Background(), values)
}

func (s *plDebugStatement) QueryContext(ctx context.Context, args []driver.NamedValue) (driver.Rows, error) {
	return s.allocation.query(ctx, func(private context.Context) (driver.Rows, error) {
		if stmt, ok := s.Stmt.(driver.StmtQueryContext); ok {
			return stmt.QueryContext(private, args)
		}
		values := make([]driver.Value, len(args))
		for i, arg := range args {
			if arg.Name != "" {
				return nil, errors.New("legacy PL/SQL statement does not support named arguments")
			}
			values[i] = arg.Value
		}
		return s.Stmt.Query(values)
	})
}

func (s *plDebugStatement) Query(args []driver.Value) (driver.Rows, error) {
	values := make([]driver.NamedValue, len(args))
	for i, arg := range args {
		values[i] = driver.NamedValue{Ordinal: i + 1, Value: arg}
	}
	return s.QueryContext(context.Background(), values)
}

```

### Core Architecture Module: `agents/drivers/tdengine/src/config.rs`
```
use anyhow::{bail, Context, Result};
use percent_encoding::percent_decode_str;
use std::net::IpAddr;
use url::Url;

use crate::model::ConnectParams;

const DEFAULT_HOST: &str = "127.0.0.1";
const DEFAULT_PORT: u16 = 6041;
const DEFAULT_USER: &str = "root";
const DEFAULT_PASSWORD: &str = "taosdata";

#[derive(Debug)]
pub struct BuiltDsn {
    pub value: String,
    pub database: String,
}

pub fn build_dsn(params: &ConnectParams) -> Result<BuiltDsn> {
    if !params.client_cert_path.trim().is_empty() || !params.client_key_path.trim().is_empty() {
        bail!("TDengine Rust WebSocket connector does not support client certificate authentication");
    }

    let mut url = if params.connection_string.trim().is_empty() {
        build_from_fields(params)?
    } else {
        normalize_connection_string(params.connection_string.trim(), params.ssl)?
    };

    apply_connection_fields(&mut url, params)?;
    merge_query_params(&mut url, &params.url_params);
    if (params.ssl || !params.ca_cert_path.trim().is_empty()) && url.scheme() == "ws" {
        url.set_scheme("wss").map_err(|_| anyhow::anyhow!("failed to enable TLS in TDengine connection URL"))?;
    }
    if !params.ca_cert_path.trim().is_empty() {
        set_query_param(&mut url, "tls_mode", "verify_identity");
        set_query_param(&mut url, "tls_ca", params.ca_cert_path.trim());
    } else if params.ssl && !has_query_param(&url, "tls_version") {
        set_query_param(&mut url, "tls_version", "tlsv1.2,tlsv1.3");
    }
    let database = url
        .path_segments()
        .and_then(|mut segments| segments.find(|segment| !segment.is_empty()))
        .map(|segment| percent_decode_str(segment).decode_utf8_lossy().into_owned())
        .unwrap_or_default();
    Ok(BuiltDsn { value: url.into(), database })
}

fn build_from_fields(params: &ConnectParams) -> Result<Url> {
    let scheme = if params.ssl { "wss" } else { "ws" };
    let host = if params.host.trim().is_empty() { DEFAULT_HOST } else { params.host.trim() };
    let port = if params.port == 0 { DEFAULT_PORT } else { params.port };
    let username = if params.username.is_empty() { DEFAULT_USER } else { &params.username };
    let password = if params.password.is_empty() { DEFAULT_PASSWORD } else { &params.password };
    let mut url = Url::parse(&format!("{scheme}://{DEFAULT_HOST}:{port}/"))?;
    if let Ok(address) = host.parse::<IpAddr>() {
        url.set_ip_host(address).map_err(|_| anyhow::anyhow!("invalid TDengine host"))?;
    } else {
        url.set_host(Some(host)).map_err(|_| anyhow::anyhow!("invalid TDengine host"))?;
    }
    url.set_username(username).map_err(|_| anyhow::anyhow!("invalid TDengine username"))?;
    url.set_password(Some(password)).map_err(|_| anyhow::anyhow!("invalid TDengine password"))?;
    if !params.database.trim().is_empty() {
        url.set_path(&format!("/{}", params.database.trim()));
    }
    Ok(url)
}

fn apply_connection_fields(url: &mut Url, params: &ConnectParams) -> Result<()> {
    if url.username().is_empty() {
        let username = if params.username.is_empty() { DEFAULT_USER } else { &params.username };
        url.set_username(username).map_err(|_| anyhow::anyhow!("invalid TDengine username"))?;
    }
    if url.password().is_none() {
        let password = if params.password.is_empty() { DEFAULT_PASSWORD } else { &params.password };
        url.set_password(Some(password)).map_err(|_| anyhow::anyhow!("invalid TDengine password"))?;
    }
    if url.path().trim_matches('/').is_empty() && !params.database.trim().is_empty() {
        url.set_path(&format!("/{}", params.database.trim()));
    }
    Ok(())
}

fn normalize_connection_string(raw: &str, ssl: bool) -> Result<Url> {
    let trimmed = raw.trim();
    let normalized = if let Some(value) = strip_prefix_ignore_ascii_case(trimmed, "jdbc:TAOS-WS://") {
        format!("{}://{value}", if ssl { "wss" } else { "ws" })
    } else if let Some(value) = strip_prefix_ignore_ascii_case(trimmed, "jdbc:TAOS-RS://") {
        format!("{}://{value}", if ssl { "wss" } else { "ws" })
    } else if let Some(value) = strip_prefix_ignore_ascii_case(trimmed, "tdengine://") {
        format!("{}://{value}", if ssl { "wss" } else { "ws" })
    } else if let Some(value) = strip_prefix_ignore_ascii_case(trimmed, "taosws://") {
        format!("{}://{value}", if ssl { "wss" } else { "ws" })
    } else if let Some(value) = strip_prefix_ignore_ascii_case(trimmed, "taoswss://") {
        format!("wss://{value}")
    } else {
        trimmed.to_string()
    };
    let mut url = Url::parse(&normalized).with_context(|| "invalid TDengine connection string")?;
    if !matches!(url.scheme(), "ws" | "wss" | "http" | "https") {
        bail!("TDengine native agent supports only WebSocket connection strings");
    }
    if matches!(url.scheme(), "http") {
        url.set_scheme("ws").map_err(|_| anyhow::anyhow!("invalid TDengine HTTP connection string"))?;
    } else if matches!(url.scheme(), "https") {
        url.set_scheme("wss").map_err(|_| anyhow::anyhow!("invalid TDengine HTTPS connection string"))?;
    }
    remove_control_params(&mut url);
    Ok(url)
}

fn merge_query_params(url: &mut Url, raw: &str) {
    let raw = raw.trim().trim_start_matches('?');
    if raw.is_empty() {
        return;
    }
    let additions = url::form_urlencoded::parse(raw.as_bytes())
        .filter(|(key, _)| !is_control_param(key))
        .map(|(key, value)| (key.into_owned(), value.into_owned()))
        .collect::<Vec<_>>();
    let mut query = url.query_pairs_mut();
    for (key, value) in additions {
        query.append_pair(&key, &value);
    }
}

fn remove_control_params(url: &mut Url) {
    let kept = url
        .query_pairs()
        .filter(|(key, _)| !is_control_param(key))
        .map(|(key, value)| (key.into_owned(), value.into_owned()))
        .collect::<Vec<_>>();
    url.set_query(None);
    if kept.is_empty() {
        return;
    }
    let mut query = url.query_pairs_mut();
    for (key, value) in kept {
        query.append_pair(&key, &value);
    }
}

fn set_query_param(url: &mut Url, key: &str, value: &str) {
    let mut pairs = url
        .query_pairs()
        .filter(|(existing, _)| !existing.eq_ignore_ascii_case(key))
        .map(|(existing, value)| (existing.into_owned(), value.into_owned()))
        .collect::<Vec<_>>();
    pairs.push((key.to_string(), value.to_string()));
    url.set_query(None);
    let mut query = url.query_pairs_mut();
    for (key, value) in pairs {
        query.append_pair(&key, &value);
    }
}

fn has_query_param(url: &Url, key: &str) -> bool {
    url.query_pairs().any(|(existing, _)| existing.eq_ignore_ascii_case(key))
}

fn is_control_param(key: &str) -> bool {
    key.eq_ignore_ascii_case("transport") || key.eq_ignore_ascii_case("dbx.transport")
}

fn strip_prefix_ignore_ascii_case<'a>(value: &'a str, prefix: &str) -> Option<&'a str> {
    value.get(..prefix.len()).filter(|head| head.eq_ignore_ascii_case(prefix))?;
    value.get(prefix.len()..)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn builds_ws_dsn_from_connection_fields() {
        let dsn = build_dsn(&ConnectParams {
            host: "db.example.com".into(),
            port: 6041,
            database: "power_data".into(),
            username: "root".into(),
            password: "secret".into(),
            url_params: "timezone=UTC&dbx.transport=rest".into(),
            ..Default::default()
        })
        .unwrap();
        assert_eq!(dsn.value, "ws://root:secret@db.example.com:6041/power_data?timezone=UTC");
        assert_eq!(dsn.database, "power_data");
    }

    #[test]
    fn accepts_legacy_jdbc_urls_without_transport_controls() {
        let dsn = build_dsn(&ConnectParams {
            connection_string: "jdbc:TAOS-WS://127.0.0.1:6041/db?transport=ws&timezone=UTC".into(),
            ..Default::default()
        })
        .unwrap();
        assert_eq!(dsn.value, "ws://root:taosdata@127.0.0.1:6041/db?timezone=UTC");
        assert_eq!(dsn.database, "db");
    }

    #[test]
    fn fills_connection_string_credentials_and_database_from_fields() {
        let dsn = build_dsn(&ConnectParams {
            username: "reader".into(),
            password: "secret".into(),
            database: "metrics".into(),
            connection_string: "jdbc:TAOS-WS://td.example.com:6041?transport=ws".into(),
            ..Default::default()
        })
        .unwrap();
        assert_eq!(dsn.value, "ws://reader:secret@td.example.com:6041/metrics");
        assert_eq!(dsn.database, "metrics");
    }

    #[test]
    fn preserves_explicit_connection_string_credentials_and_database() {
        let dsn = build_dsn(&ConnectParams {
            username: "ignored".into(),
            password: "ignored".into(),
            database: "ignored".into(),
            connection_string: "ws://url-user:url-pass@td.example.com:6041/url-db".into(),
            ..Default::default()
        })
        .unwrap();
        assert_eq!(dsn.value, "ws://url-user:url-pass@td.example.com:6041/url-db");
        assert_eq!(dsn.database, "url-db");
    }

    #[test]
    fn passes_ca_certificate_path_to_the_websocket_connector() {
        let dsn =
            build_dsn(&ConnectParams { ssl: true, ca_cert_path: "/tmp/tdengine-ca.pem".into(), ..Default::default() })
                .unwrap();
        let url = Url::parse(&dsn.value).unwrap();
        assert_eq!(url.scheme(), "wss");
        let query = url.query_pairs().collect::<std::collections::HashMap<_, _>>();
        assert_eq!(query.get("tls_mode").map(|value| value.as_ref()), Some("verify_identity"));
        assert_eq!(query.get("tls_ca").map(|value| value.as_ref()), Some("/tmp/tdengine-ca.pem"));
    }

    #[test]
    fn rejects_mutual_tls_paths_instead_of_ignoring_them() {
        let error =
            build_dsn(&ConnectParams { client_cert_path: "/tmp/client.pem".into(), ..Default::default() }).unwrap_err();
        assert!(error.to_string().contains("client 
```

### Core Architecture Module: `agents/drivers/tdengine/src/driver.rs`
```
use std::collections::{HashMap, HashSet};
use std::future::Future;
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::{Arc, LazyLock, Mutex as StdMutex};
use std::time::{Duration, Instant};

use anyhow::{anyhow, bail, Context, Result};
use chrono::FixedOffset;
use chrono_tz::Tz;
use futures::future::poll_fn;
use serde_json::Value;
use taos::{AsyncFetchable, AsyncQueryable, AsyncTBuilder, RawBlock, ResultSet, Taos, TaosBuilder};
use tokio::time::timeout;
use tokio_util::sync::CancellationToken;
use uuid::Uuid;

use crate::config::build_dsn;
use crate::model::{
    AgentConnectionInfo, ColumnInfo, CompletionAssistantCandidate, CompletionAssistantRequest,
    CompletionAssistantResponse, ConnectParams, DatabaseConnectionInfo, DatabaseInfo, MetadataListConstraints,
    ObjectInfo, ObjectSource, QueryOptions, QueryPageResult, QueryResult, TableInfo, DEFAULT_MAX_ROWS,
    TDENGINE_DATA_TYPES,
};
use crate::value::{borrowed_value_to_json, TimestampZone};

/// 表列表快照的兜底有效期。
///
/// 本进程内执行的可能改变元数据的 SQL 会立刻让快照失效，这里只兜住「其他客户端/其他
/// 实例」造成的元数据变化：最长延迟一分钟能看到新表。大库扫描很贵，不能按每次翻页重扫。
const TABLE_CACHE_TTL: Duration = Duration::from_secs(60);

/// 进程级表快照缓存。
///
/// core 的侧栏翻页会为每次请求新开一个 ephemeral metadata session（随机 session id，
/// 请求结束即关闭，见 `crates/dbx-core/src/schema/mod.rs` 的 `EphemeralAgentMetadataSession`），
/// driver 随该会话创建和销毁，实例级缓存无法跨请求命中。快照因此放到进程级，按
/// 「连接指纹 + 数据库」复用；键里带连接指纹，避免多个连接共用同一 agent 进程时串数据。
static TABLE_SNAPSHOTS: LazyLock<StdMutex<HashMap<String, TableSnapshot>>> = LazyLock::new(Default::default);

/// 元数据代数。
///
/// 任一会话执行 CREATE/DROP/ALTER 等语句后自增，使其他会话里已缓存的快照立即失效，
/// 避免「在 SQL 编辑器里建了表，侧栏却要等 TTL 才看得到」。
static METADATA_GENERATION: AtomicU64 = AtomicU64::new(0);

const QUERY_SESSION_IDLE_TIMEOUT: Duration = Duration::from_secs(10 * 60);
const DEFAULT_CONNECT_TIMEOUT: Duration = Duration::from_secs(15);

pub struct TdengineDriver {
    connection: Option<Taos>,
    params: ConnectParams,
    server_version: Option<String>,
    session_timezone: Option<TimestampZone>,
    current_database: String,
    query_sessions: HashMap<String, QueryCursor>,
}

struct TableSnapshot {
    loaded_at: Instant,
    /// 生成该快照时的 `METADATA_GENERATION`，与当前值不一致即视为过期。
    generation: u64,
    /// 共享给所有分页请求，命中缓存时只增加引用计数，不复制整份列表。
    tables: Arc<Vec<TableInfo>>,
}

struct QueryCursor {
    result_set: ResultSet,
    timezone: Option<TimestampZone>,
    session_timezone: Option<TimestampZone>,
    columns: Vec<String>,
    column_types: Vec<String>,
    affected_rows: i64,
    max_rows: usize,
    rows_read: usize,
    pending_block: Option<RawBlock>,
    pending_row_index: usize,
    pending_row: Option<Vec<Value>>,
    last_accessed_at: Instant,
}

pub fn ensure_crypto_provider() {
    let _ = rustls::crypto::ring::default_provider().install_default();
}

impl TdengineDriver {
    pub fn new() -> Self {
        Self {
            connection: None,
            params: ConnectParams::default(),
            server_version: None,
            session_timezone: None,
            current_database: String::new(),
            query_sessions: HashMap::new(),
        }
    }

    pub async fn connect(&mut self, params: ConnectParams) -> Result<()> {
        ensure_crypto_provider();
        self.disconnect().await;
        let dsn = build_dsn(&params)?;
        let builder =
            TaosBuilder::from_dsn(&dsn.value).with_context(|| "failed to configure TDengine WebSocket connector")?;
        let connect_timeout = connect_timeout(&params);
        let connection = timeout(connect_timeout, builder.build())
            .await
            .map_err(|_| anyhow!("TDengine connection timed out after {} seconds", connect_timeout.as_secs()))??;
        let token = CancellationToken::new();
        let server_version = query_scalar_string(&connection, "SELECT server_version()", &token, 5).await.ok();
        let session_timezone = query_scalar_string(&connection, "SELECT timezone()", &token, 5)
            .await
            .ok()
            .and_then(|value| parse_server_time_zone(&value));
        self.current_database = dsn.database;
        self.server_version = server_version;
        self.session_timezone = session_timezone;
        self.params = params;
        self.connection = Some(connection);
        Ok(())
    }

    pub async fn test_connection(params: ConnectParams) -> Result<DatabaseConnectionInfo> {
        let mut driver = Self::new();
        driver.connect(params).await?;
        let token = CancellationToken::new();
        driver.validate_connection(&token).await?;
        driver.connection_info()?.database_info.ok_or_else(|| anyhow!("TDengine connection metadata is unavailable"))
    }

    pub async fn disconnect(&mut self) {
        self.query_sessions.clear();
        self.server_version = None;
        self.session_timezone = None;
        self.current_database.clear();
        self.connection = None;
    }

    pub async fn validate_connection(&self, token: &CancellationToken) -> Result<()> {
        query_scalar_string(self.require_connection()?, "SELECT server_version()", token, 3).await?;
        Ok(())
    }

    pub fn connection_info(&self) -> Result<AgentConnectionInfo> {
        self.require_connection()?;
        Ok(AgentConnectionInfo {
            identifier_quote: "`".into(),
            compatibility_mode: None,
            database_info: Some(DatabaseConnectionInfo {
                product_name: Some("TDengine".into()),
                product_version: self.server_version.clone(),
                current_database: non_empty(&self.current_database),
                driver_name: Some("taos-connector-rust".into()),
                driver_version: Some("0.12.4-git-f49c3718".into()),
                unquoted_identifier_case: Some("lower"),
                quoted_identifier_case: Some("lower"),
            }),
        })
    }

    pub async fn list_databases(&self, token: &CancellationToken) -> Result<Vec<DatabaseInfo>> {
        let rows = self.query_rows("SHOW DATABASES", token, 0).await?;
        Ok(rows
            .into_iter()
            .filter_map(|row| row.first().and_then(json_text).map(str::to_string))
            .filter(|name| !is_system_database(name))
            .map(|name| DatabaseInfo { name })
            .collect())
    }

    pub fn list_schemas(&self) -> Vec<String> {
        Vec::new()
    }

    pub fn list_data_types(&self) -> Vec<String> {
        TDENGINE_DATA_TYPES.iter().map(|value| (*value).to_string()).collect()
    }

    pub async fn list_tables(
        &mut self,
        database: &str,
        constraints: MetadataListConstraints,
        token: &CancellationToken,
    ) -> Result<Vec<TableInfo>> {
        if !table_type_allowed(&constraints.object_types, "TABLE") {
            return Ok(Vec::new());
        }
        let database = effective_database(database, &self.current_database)?.to_string();
        if let Some(parent) = constraints.parent_name.as_deref().map(str::trim).filter(|value| !value.is_empty()) {
            return self.list_child_tables(&database, parent, &constraints, token).await;
        }
        // 无搜索词时侧栏只需要根表：超级表很多子表时，读出全部子表既慢又占内存。
        // 有搜索词仍走完整快照，子表名也要能被搜到。
        if constraints.page_table_roots && constraints.filter.trim().is_empty() {
            let roots = self.root_tables(&database, token).await?;
            return Ok(filter_tables(roots.as_slice(), &constraints));
        }
        // 元数据接口的返回顺序没有保证，服务端翻页会让 offset 在两次请求间跳行；
        // 这里始终读取完整列表（进程级快照），在本地排序切片。
        let tables = self.all_tables(&database, token).await?;
        Ok(filter_tables(tables.as_slice(), &constraints))
    }

    /// 读取某个超级表的子表（按子表名排序分页）。
    ///
    /// 3.x 直接让 `ins_tables` 按 `stable_name` 过滤并在服务端翻页，不触碰其他超级表的
    /// 子表；`ORDER BY table_name` 保证 offset 翻页稳定。带搜索词时需要本地模糊匹配，
    /// 此时读出该超级表的全部子表再切片。2.x 的 `SHOW TABLES` 已带所属超级表，沿用快照。
    async fn list_child_tables(
        &self,
        database: &str,
        parent: &str,
        constraints: &MetadataListConstraints,
        token: &CancellationToken,
    ) -> Result<Vec<TableInfo>> {
        if !uses_information_schema_tables(self.server_version.as_deref()) {
            let tables = self.all_tables(database, token).await?;
            let children: Vec<TableInfo> = tables
                .iter()
                .filter(|table| table.parent_name.as_deref().is_some_and(|name| name.eq_ignore_ascii_case(parent)))
                .cloned()
                .collect();
            return Ok(filter_tables(&children, constraints));
        }
        let server_paged = constraints.filter.trim().is_empty();
        let page = if !server_paged || constraints.limit == 0 {
            String::new()
        } else {
            format!(" LIMIT {} OFFSET {}", constraints.limit, constraints.offset)
        };
        let sql = format!(
            "SELECT table_name FROM information_schema.ins_tables WHERE db_name = {} AND stable_name = {} ORDER BY table_name{}",
            quote_literal(database),
            quote_literal(parent),
            page
        );
        let rows = self.query_rows_with_retry(&sql, token).await?;
        let children: Vec<TableInfo> = tables_from_information_schema_rows(
            rows.into_iter()
                .map(|row| vec![row.into_iter().next().unwrap_or(Value::Null), Value::String(parent.to_string())])
                .collect(),
        );
        if server_paged && constraints.limit != 0 {
            // 偏移已在服务端应用，本地只需按类型/搜索词过滤，不能再跳过 offset。
            let local = MetadataListConstraints { offset: 0, ..constraints.clone() };
            return Ok(filter_tables(&children, &local));
        }
        Ok(filter_tables(&children, constraints))
    }

    /// 根表快照：全部超级表 + 不属于任何超级表的普通表。
    async fn root_tables(&self, database: &str, token: &CancellationToken) -> Result<Arc<Vec<TableInfo>>> {
        if !uses_information_schema_tables(self.server_version.as_deref()) {
            // 2.x 没有按超级表过滤的元数据视图，直接从完整快照里取根表。
            let tables = self.all_tables(database, token).await?;
     
```

### Core Architecture Module: `agents/drivers/tdengine/src/lib.rs`
```
mod config;
mod driver;
mod model;
mod runtime;
mod value;

pub use runtime::run;

```

### Core Architecture Module: `agents/drivers/tdengine/src/main.rs`
```
#[tokio::main]
async fn main() {
    if let Err(error) = dbx_tdengine_driver::run().await {
        eprintln!("TDengine driver failed: {error:#}");
        std::process::exit(1);
    }
}

```

### Core Architecture Module: `agents/drivers/tdengine/src/model.rs`
```
use serde::{Deserialize, Deserializer, Serialize};
use serde_json::Value;

pub const PROTOCOL_VERSION: u32 = 2;
pub const LEGACY_SESSION_ID: &str = "__legacy__";
pub const DEFAULT_MAX_ROWS: usize = 10_000;
pub const MAX_AGENT_SESSIONS: usize = 256;
pub const MAX_CONCURRENT_REQUESTS: usize = 64;

#[derive(Debug, Deserialize)]
pub struct RpcRequest {
    #[serde(default)]
    pub id: Value,
    pub method: String,
    #[serde(default)]
    pub params: Value,
}

#[derive(Debug, Serialize)]
pub struct RpcResponse {
    pub jsonrpc: &'static str,
    pub id: Value,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub result: Option<Value>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub error: Option<RpcError>,
}

#[derive(Debug, Serialize)]
pub struct RpcError {
    pub code: i32,
    pub message: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub data: Option<StructuredError>,
}

#[derive(Debug, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct StructuredError {
    pub category: &'static str,
    pub retryable: bool,
    pub session_disposition: &'static str,
    pub stage: &'static str,
    pub contract_version: u32,
    pub operation_outcome: &'static str,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub agent_session_id: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub exception_class: Option<String>,
}

#[derive(Debug, Clone, Default, Deserialize)]
pub struct ConnectParams {
    #[serde(default)]
    pub host: String,
    #[serde(default)]
    pub port: u16,
    #[serde(default)]
    pub database: String,
    #[serde(default)]
    pub username: String,
    #[serde(default)]
    pub password: String,
    #[serde(default)]
    pub url_params: String,
    #[serde(default)]
    pub connection_string: String,
    #[serde(default)]
    pub ssl: bool,
    #[serde(default)]
    pub ca_cert_path: String,
    #[serde(default)]
    pub client_cert_path: String,
    #[serde(default)]
    pub client_key_path: String,
    #[serde(default)]
    pub connect_timeout_secs: u64,
}

#[derive(Debug, Clone, Default, Deserialize)]
pub struct QueryOptions {
    #[serde(default)]
    pub sql: String,
    #[serde(default)]
    pub database: String,
    #[serde(default)]
    pub schema: String,
    #[serde(default, rename = "maxRows")]
    pub max_rows: usize,
    #[serde(default, rename = "fetchSize")]
    pub fetch_size: usize,
    #[serde(default, rename = "timeoutSecs")]
    pub timeout_secs: u64,
    #[serde(default, rename = "pageSize")]
    pub page_size: usize,
}

#[derive(Debug, Clone, Default, Deserialize)]
pub struct MetadataListConstraints {
    #[serde(default)]
    pub filter: String,
    #[serde(default)]
    pub limit: usize,
    #[serde(default)]
    pub offset: usize,
    #[serde(default)]
    pub object_types: Vec<String>,
    /// 只返回根表（超级表和不属于任何超级表的普通表），不展开子表。
    /// 侧栏按「根表 → 展开超级表再取子表」两级加载，避免一次读出所有子表。
    #[serde(default)]
    pub page_table_roots: bool,
    /// 只返回该超级表的子表。
    #[serde(default)]
    pub parent_name: Option<String>,
}

#[derive(Debug, Clone, Default, Deserialize)]
pub struct CompletionAssistantRequest {
    #[serde(default)]
    pub database: String,
    #[serde(default, deserialize_with = "deserialize_null_default")]
    pub schema: String,
    #[serde(default)]
    pub object_kinds: Vec<String>,
    #[serde(default)]
    pub mask: String,
    #[serde(default)]
    pub case_sensitive: bool,
    #[serde(default)]
    pub global_search: bool,
    #[serde(default, deserialize_with = "deserialize_null_default")]
    pub max_results: usize,
    #[serde(default, deserialize_with = "deserialize_null_default")]
    pub parent_schema: String,
    #[serde(default, deserialize_with = "deserialize_null_default")]
    pub parent_name: String,
    #[serde(default, deserialize_with = "deserialize_null_default")]
    pub match_mode: String,
}

fn deserialize_null_default<'de, D, T>(deserializer: D) -> Result<T, D::Error>
where
    D: Deserializer<'de>,
    T: Deserialize<'de> + Default,
{
    Ok(Option::<T>::deserialize(deserializer)?.unwrap_or_default())
}

#[derive(Debug, Serialize)]
pub struct HandshakeResult {
    #[serde(rename = "protocolVersion")]
    pub protocol_version: u32,
    #[serde(rename = "agentProtocolVersion")]
    pub agent_protocol_version: u32,
    pub capabilities: Vec<&'static str>,
}

#[derive(Debug, Clone, Serialize, PartialEq, Eq)]
pub struct DatabaseInfo {
    pub name: String,
}

#[derive(Debug, Clone, Serialize, PartialEq, Eq)]
pub struct TableInfo {
    pub name: String,
    pub table_type: String,
    pub comment: Option<String>,
    pub parent_schema: Option<String>,
    pub parent_name: Option<String>,
}

#[derive(Debug, Clone, Serialize, PartialEq, Eq)]
pub struct ObjectInfo {
    pub name: String,
    pub object_type: String,
    pub schema: String,
    pub comment: Option<String>,
}

#[derive(Debug, Clone, Serialize, PartialEq, Eq)]
pub struct ColumnInfo {
    pub name: String,
    pub data_type: String,
    pub is_nullable: bool,
    pub column_default: Option<String>,
    pub is_primary_key: bool,
    pub extra: Option<String>,
    pub comment: Option<String>,
    pub numeric_precision: Option<u32>,
    pub numeric_scale: Option<u32>,
    pub character_maximum_length: Option<u32>,
}

#[derive(Debug, Clone, Serialize, PartialEq, Eq)]
pub struct ObjectSource {
    pub name: String,
    pub object_type: String,
    pub schema: String,
    pub source: String,
    pub editable: bool,
}

#[derive(Debug, Clone, Serialize, PartialEq, Eq)]
pub struct CompletionAssistantCandidate {
    pub name: String,
    pub kind: String,
    pub database: Option<String>,
    pub schema: Option<String>,
    pub parent_schema: Option<String>,
    pub parent_name: Option<String>,
    pub comment: Option<String>,
    pub data_type: Option<String>,
}

#[derive(Debug, Clone, Serialize, PartialEq, Eq)]
pub struct CompletionAssistantResponse {
    pub candidates: Vec<CompletionAssistantCandidate>,
    pub incomplete: bool,
    pub fallback_used: bool,
}

#[derive(Debug, Clone, Default, Serialize, PartialEq)]
pub struct QueryResult {
    pub columns: Vec<String>,
    pub column_types: Vec<String>,
    pub rows: Vec<Vec<Value>>,
    pub affected_rows: i64,
    pub execution_time_ms: i64,
    pub truncated: bool,
}

#[derive(Debug, Clone, Default, Serialize, PartialEq)]
pub struct QueryPageResult {
    pub columns: Vec<String>,
    pub column_types: Vec<String>,
    pub rows: Vec<Vec<Value>>,
    pub affected_rows: i64,
    pub execution_time_ms: i64,
    pub truncated: bool,
    pub session_id: Option<String>,
    pub has_more: bool,
}

#[derive(Debug, Clone, Default, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct DatabaseConnectionInfo {
    pub product_name: Option<String>,
    pub product_version: Option<String>,
    pub current_database: Option<String>,
    pub driver_name: Option<String>,
    pub driver_version: Option<String>,
    pub unquoted_identifier_case: Option<&'static str>,
    pub quoted_identifier_case: Option<&'static str>,
}

#[derive(Debug, Clone, Default, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct AgentConnectionInfo {
    pub identifier_quote: String,
    pub compatibility_mode: Option<String>,
    pub database_info: Option<DatabaseConnectionInfo>,
}

pub const TDENGINE_DATA_TYPES: &[&str] = &[
    "TIMESTAMP",
    "BOOL",
    "TINYINT",
    "SMALLINT",
    "INT",
    "BIGINT",
    "TINYINT UNSIGNED",
    "SMALLINT UNSIGNED",
    "INT UNSIGNED",
    "BIGINT UNSIGNED",
    "FLOAT",
    "DOUBLE",
    "BINARY",
    "VARCHAR",
    "NCHAR",
    "JSON",
    "VARBINARY",
    "GEOMETRY",
    "DECIMAL",
    "BLOB",
    "MEDIUMBLOB",
];

```

### Core Architecture Module: `agents/drivers/tdengine/src/runtime.rs`
```
use std::collections::HashMap;
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::{Arc, Mutex as StdMutex};

use anyhow::{anyhow, bail, Context, Result};
use serde::de::DeserializeOwned;
use serde_json::{json, Value};
use tokio::io::{AsyncBufReadExt, AsyncWriteExt, BufReader};
use tokio::sync::{mpsc, Mutex, OwnedSemaphorePermit, RwLock, Semaphore};
use tokio::task::JoinSet;
use tokio_util::sync::CancellationToken;

use crate::driver::TdengineDriver;
use crate::model::{
    ConnectParams, HandshakeResult, RpcError, RpcRequest, RpcResponse, StructuredError, LEGACY_SESSION_ID,
    MAX_AGENT_SESSIONS, MAX_CONCURRENT_REQUESTS, PROTOCOL_VERSION,
};

struct RuntimeServer {
    sessions: RwLock<HashMap<String, Arc<AgentSession>>>,
    session_slots: Arc<Semaphore>,
    request_slots: Arc<Semaphore>,
}

struct AgentSession {
    driver: Mutex<TdengineDriver>,
    active: StdMutex<Option<ActiveOperation>>,
    next_operation_id: AtomicU64,
    _slot: OwnedSemaphorePermit,
}

struct ActiveOperation {
    id: u64,
    token: CancellationToken,
}

struct OperationGuard<'a> {
    session: &'a AgentSession,
    id: u64,
}

impl Drop for OperationGuard<'_> {
    fn drop(&mut self) {
        let mut active = self.session.active.lock().expect("active operation lock poisoned");
        if active.as_ref().is_some_and(|operation| operation.id == self.id) {
            *active = None;
        }
    }
}

impl AgentSession {
    fn begin_operation(&self) -> (CancellationToken, OperationGuard<'_>) {
        let id = self.next_operation_id.fetch_add(1, Ordering::Relaxed);
        let token = CancellationToken::new();
        *self.active.lock().expect("active operation lock poisoned") =
            Some(ActiveOperation { id, token: token.clone() });
        (token, OperationGuard { session: self, id })
    }

    fn cancel(&self) {
        if let Some(operation) = self.active.lock().expect("active operation lock poisoned").as_ref() {
            operation.token.cancel();
        }
    }
}

pub async fn run() -> Result<()> {
    crate::driver::ensure_crypto_provider();
    let runtime = Arc::new(RuntimeServer::new());
    let (responses, mut response_rx) = mpsc::unbounded_channel::<RpcResponse>();
    let writer = tokio::spawn(async move {
        let mut stdout = tokio::io::stdout();
        stdout.write_all(b"{\"ready\":true}\n").await?;
        stdout.flush().await?;
        while let Some(response) = response_rx.recv().await {
            let line = serde_json::to_vec(&response)?;
            stdout.write_all(&line).await?;
            stdout.write_all(b"\n").await?;
            stdout.flush().await?;
        }
        Ok::<(), anyhow::Error>(())
    });

    let mut lines = BufReader::new(tokio::io::stdin()).lines();
    let mut requests = JoinSet::new();
    while let Some(line) = lines.next_line().await? {
        while requests.try_join_next().is_some() {}
        let line = line.trim();
        if line.is_empty() {
            continue;
        }
        let parsed = serde_json::from_str::<RpcRequest>(line);
        if parsed.as_ref().is_ok_and(|request| request.method == "shutdown") {
            let response = match parsed {
                Ok(request) => handle_request(runtime.clone(), request).await,
                Err(error) => error_response(Value::Null, "request", None, error.into()),
            };
            responses.send(response).map_err(|_| anyhow!("TDengine response writer stopped"))?;
            while requests.join_next().await.is_some() {}
            break;
        }
        let request_permit = if parsed.as_ref().is_ok_and(|request| is_capacity_exempt(&request.method)) {
            None
        } else {
            match runtime.request_slots.clone().try_acquire_owned() {
                Ok(permit) => Some(permit),
                Err(_) => {
                    let response = match parsed {
                        Ok(request) => error_response(
                            if request.id.is_null() { json!(1) } else { request.id },
                            &request.method,
                            session_id(&request.params),
                            anyhow!("agent request capacity is temporarily exhausted"),
                        ),
                        Err(error) => error_response(Value::Null, "request", None, error.into()),
                    };
                    responses.send(response).map_err(|_| anyhow!("TDengine response writer stopped"))?;
                    continue;
                }
            }
        };
        let runtime = runtime.clone();
        let responses = responses.clone();
        requests.spawn(async move {
            let _request_permit = request_permit;
            let response = match parsed {
                Ok(request) => handle_request(runtime, request).await,
                Err(error) => error_response(Value::Null, "request", None, error.into()),
            };
            let _ = responses.send(response);
        });
    }
    runtime.close_all_sessions().await;
    while requests.join_next().await.is_some() {}
    drop(responses);
    writer.await.context("TDengine response writer task failed")??;
    Ok(())
}

async fn handle_request(runtime: Arc<RuntimeServer>, request: RpcRequest) -> RpcResponse {
    let id = if request.id.is_null() { json!(1) } else { request.id.clone() };
    let session_id = session_id(&request.params);
    match runtime.dispatch(&request.method, request.params).await {
        Ok(result) => RpcResponse { jsonrpc: "2.0", id, result: Some(result), error: None },
        Err(error) => error_response(id, &request.method, session_id, error),
    }
}

impl RuntimeServer {
    fn new() -> Self {
        Self {
            sessions: RwLock::new(HashMap::new()),
            session_slots: Arc::new(Semaphore::new(MAX_AGENT_SESSIONS)),
            request_slots: Arc::new(Semaphore::new(MAX_CONCURRENT_REQUESTS)),
        }
    }

    async fn dispatch(&self, method: &str, params: Value) -> Result<Value> {
        match method {
            "handshake" => serialize(HandshakeResult {
                protocol_version: PROTOCOL_VERSION,
                agent_protocol_version: PROTOCOL_VERSION,
                capabilities: vec![
                    "connect",
                    "test_connection",
                    "metadata",
                    "query",
                    "paged_query",
                    "transaction",
                    "ddl",
                    "multi_session",
                    "structured_error_v1",
                ],
            }),
            "open_session" => {
                let id = required_string(&params, "agentSessionId")?;
                let connect = decode::<ConnectParams>(&params)?;
                self.open_session(&id, connect).await?;
                Ok(json!({"ok": true}))
            }
            "close_session" => {
                self.close_session(&required_string(&params, "agentSessionId")?).await?;
                Ok(json!({"ok": true}))
            }
            "validate_session" => {
                let session = self.session(&required_string(&params, "agentSessionId")?).await?;
                let driver = session.driver.lock().await;
                let (token, _operation) = session.begin_operation();
                driver.validate_connection(&token).await?;
                Ok(json!({"ok": true}))
            }
            "cancel_session" => {
                self.session(&required_string(&params, "agentSessionId")?).await?.cancel();
                Ok(json!({"ok": true}))
            }
            "test_connection" => {
                let database_info = TdengineDriver::test_connection(decode::<ConnectParams>(&params)?).await?;
                Ok(json!({"ok": true, "databaseInfo": database_info}))
            }
            "connect" => {
                self.close_session(LEGACY_SESSION_ID).await?;
                self.open_session(LEGACY_SESSION_ID, decode::<ConnectParams>(&params)?).await?;
                Ok(json!({"ok": true}))
            }
            "disconnect" => {
                self.close_session(LEGACY_SESSION_ID).await?;
                Ok(json!({"ok": true}))
            }
            "shutdown" => {
                self.close_all_sessions().await;
                Ok(json!({"ok": true}))
            }
            _ => {
                if !is_driver_method(method) {
                    bail!("unknown method: {method}");
                }
                let id = session_id(&params).unwrap_or_else(|| LEGACY_SESSION_ID.to_string());
                let session = self.session(&id).await?;
                let mut driver = session.driver.lock().await;
                let (token, _operation) = session.begin_operation();
                dispatch_driver(&mut driver, method, &params, &token).await
            }
        }
    }

    async fn open_session(&self, id: &str, params: ConnectParams) -> Result<()> {
        if id.trim().is_empty() {
            bail!("agentSessionId is required");
        }
        {
            let sessions = self.sessions.read().await;
            if sessions.contains_key(id) {
                bail!("agent session already exists: {id}");
            }
        }
        let slot = self
            .session_slots
            .clone()
            .try_acquire_owned()
            .map_err(|_| anyhow!("agent session limit reached: {MAX_AGENT_SESSIONS}"))?;
        let mut driver = TdengineDriver::new();
        driver.connect(params).await?;
        let session = Arc::new(AgentSession {
            driver: Mutex::new(driver),
            active: StdMutex::new(None),
            next_operation_id: AtomicU64::new(1),
            _slot: slot,
        });
        let mut sessions = self.sessions.write().await;
        if sessions.contains_key(id) {
            bail!("agent session already exists: {id}");
        }
        sessions.insert(id.to_string(), session);
        Ok(())
    }

    async fn session(&self, id: &str) -> Result<Arc<Agen
```

### Core Architecture Module: `agents/drivers/tdengine/src/value.rs`
```
use base64::engine::general_purpose::STANDARD;
use base64::Engine;
use chrono::{FixedOffset, NaiveDateTime, TimeZone, Timelike};
use chrono_tz::Tz;
use serde_json::{json, Number, Value};
use taos::taos_query::common::Timestamp;
use taos::BorrowedValue;

/// 时间戳渲染时使用的时区。
///
/// TDengine 的 `SELECT timezone()` 不一定返回 IANA 名称（例如 `CST (+0800)`），
/// 这时只能拿到一个 UTC 偏移量，用固定偏移渲染出的墙钟时间同样正确。
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum TimestampZone {
    Iana(Tz),
    Fixed(FixedOffset),
}

impl TimestampZone {
    fn to_naive_local(self, timestamp: Timestamp) -> NaiveDateTime {
        match self {
            TimestampZone::Iana(timezone) => timestamp.to_datetime_with_custom_tz(&timezone).naive_local(),
            TimestampZone::Fixed(offset) => offset.from_utc_datetime(&timestamp.to_naive_datetime()).naive_local(),
        }
    }
}

pub fn borrowed_value_to_json(value: BorrowedValue<'_>, timezone: Option<TimestampZone>) -> Value {
    match value {
        BorrowedValue::Null(_) => Value::Null,
        BorrowedValue::Bool(value) => Value::Bool(value),
        BorrowedValue::TinyInt(value) => json!(value),
        BorrowedValue::SmallInt(value) => json!(value),
        BorrowedValue::Int(value) => json!(value),
        BorrowedValue::BigInt(value) => json!(value),
        BorrowedValue::UTinyInt(value) => json!(value),
        BorrowedValue::USmallInt(value) => json!(value),
        BorrowedValue::UInt(value) => json!(value),
        BorrowedValue::UBigInt(value) => json!(value),
        BorrowedValue::Float(value) => finite_float_number(value),
        BorrowedValue::Double(value) => finite_number(value),
        BorrowedValue::VarChar(value) => Value::String(value.to_string()),
        BorrowedValue::NChar(value) => Value::String(value.into_owned()),
        BorrowedValue::Timestamp(value) => Value::String(format_timestamp(value, timezone)),
        BorrowedValue::Json(value) => serde_json::from_slice(&value)
            .unwrap_or_else(|_| Value::String(String::from_utf8_lossy(&value).into_owned())),
        BorrowedValue::VarBinary(value) | BorrowedValue::Blob(value) | BorrowedValue::MediumBlob(value) => {
            binary_json(&value)
        }
        BorrowedValue::Geometry(value) => geometry_json(&value),
        BorrowedValue::Decimal(value) => Value::String(value.to_string()),
        BorrowedValue::Decimal64(value) => Value::String(value.to_string()),
    }
}

fn finite_number(value: f64) -> Value {
    Number::from_f64(value).map(Value::Number).unwrap_or_else(|| Value::String(value.to_string()))
}

fn finite_float_number(value: f32) -> Value {
    let shortest = value.to_string();
    if value.is_finite() {
        // Widening f32 directly exposes binary approximation digits that were never significant in FLOAT.
        let rounded = shortest.parse::<f64>().expect("a formatted finite f32 is a valid f64");
        Value::Number(Number::from_f64(rounded).expect("a finite f32 is a finite f64"))
    } else {
        Value::String(shortest)
    }
}

fn binary_json(value: &[u8]) -> Value {
    json!({ "$binary": STANDARD.encode(value) })
}

fn geometry_json(value: &[u8]) -> Value {
    if let Ok(text) = std::str::from_utf8(value) {
        let trimmed = text.trim();
        if looks_like_wkt(trimmed) {
            return Value::String(trimmed.to_string());
        }
    }
    binary_json(value)
}

fn looks_like_wkt(value: &str) -> bool {
    let upper = value.to_ascii_uppercase();
    ["POINT", "LINESTRING", "POLYGON", "MULTIPOINT", "MULTILINESTRING", "MULTIPOLYGON", "GEOMETRYCOLLECTION"]
        .iter()
        .any(|prefix| upper.starts_with(prefix))
}

fn format_timestamp(timestamp: Timestamp, timezone: Option<TimestampZone>) -> String {
    let datetime = match timezone {
        Some(timezone) => timezone.to_naive_local(timestamp),
        None => timestamp.to_naive_datetime(),
    };
    format_naive_datetime(datetime, timestamp)
}

fn format_naive_datetime(datetime: NaiveDateTime, timestamp: Timestamp) -> String {
    let digits = match timestamp {
        Timestamp::Milliseconds(_) => 3,
        Timestamp::Microseconds(_) => 6,
        Timestamp::Nanoseconds(_) => 9,
    };
    let mut fraction = format!("{:09}", datetime.nanosecond());
    fraction.truncate(digits);
    while fraction.len() > 3 && fraction.ends_with('0') {
        fraction.pop();
    }
    format!("{}.{}", datetime.format("%Y-%m-%d %H:%M:%S"), fraction)
}

#[cfg(test)]
mod tests {
    use super::*;
    use taos::Ty;

    #[test]
    fn serializes_float_with_shortest_round_trippable_decimal() {
        let cases = [
            (8.6_f32, "8.6"),
            (0.72_f32, "0.72"),
            (59.6_f32, "59.6"),
            (-13.25_f32, "-13.25"),
            (0.0_f32, "0.0"),
            (-0.0_f32, "-0.0"),
            (f32::from_bits(1), "1e-45"),
            (f32::MIN_POSITIVE, "1.1754944e-38"),
            (f32::MAX, "3.4028235e+38"),
            (1.0e-7_f32, "1e-7"),
            (1.0e20_f32, "1e+20"),
        ];

        for (value, expected) in cases {
            let encoded = borrowed_value_to_json(BorrowedValue::Float(value), None);
            assert!(encoded.is_number(), "finite FLOAT must remain a JSON number");
            assert_eq!(encoded.to_string(), expected);
            assert_eq!((encoded.as_f64().unwrap() as f32).to_bits(), value.to_bits());
        }
    }

    #[test]
    fn keeps_float_fallback_and_other_numeric_types_unchanged() {
        assert_eq!(borrowed_value_to_json(BorrowedValue::Float(f32::NAN), None), json!("NaN"));
        assert_eq!(borrowed_value_to_json(BorrowedValue::Float(f32::INFINITY), None), json!("inf"));
        assert_eq!(borrowed_value_to_json(BorrowedValue::Float(f32::NEG_INFINITY), None), json!("-inf"));
        assert_eq!(borrowed_value_to_json(BorrowedValue::Null(Ty::Float), None), Value::Null);
        assert_eq!(borrowed_value_to_json(BorrowedValue::Double(8.600000381469727), None), json!(8.600000381469727));
        assert_eq!(borrowed_value_to_json(BorrowedValue::Int(42), None), json!(42));
    }

    #[test]
    fn preserves_timestamp_precision_with_at_least_milliseconds() {
        assert_eq!(
            borrowed_value_to_json(
                BorrowedValue::Timestamp(Timestamp::Milliseconds(1_704_067_200_123)),
                Some(TimestampZone::Iana(chrono_tz::UTC))
            ),
            Value::String("2024-01-01 00:00:00.123".into())
        );
        assert_eq!(
            borrowed_value_to_json(
                BorrowedValue::Timestamp(Timestamp::Microseconds(1_704_067_200_123_400)),
                Some(TimestampZone::Iana(chrono_tz::UTC))
            ),
            Value::String("2024-01-01 00:00:00.1234".into())
        );
        assert_eq!(
            borrowed_value_to_json(
                BorrowedValue::Timestamp(Timestamp::Nanoseconds(1_704_067_200_123_456_789)),
                Some(TimestampZone::Iana(chrono_tz::UTC))
            ),
            Value::String("2024-01-01 00:00:00.123456789".into())
        );
    }

    #[test]
    fn formats_timestamps_in_the_selected_timezone() {
        let timestamp = BorrowedValue::Timestamp(Timestamp::Milliseconds(1_704_067_200_123));
        assert_eq!(
            borrowed_value_to_json(timestamp.clone(), Some(TimestampZone::Iana(chrono_tz::Asia::Shanghai))),
            Value::String("2024-01-01 08:00:00.123".into())
        );
        assert_eq!(
            borrowed_value_to_json(
                timestamp.clone(),
                Some(TimestampZone::Fixed(FixedOffset::east_opt(8 * 3600).unwrap()))
            ),
            Value::String("2024-01-01 08:00:00.123".into())
        );
        assert_eq!(
            borrowed_value_to_json(
                timestamp.clone(),
                Some(TimestampZone::Fixed(FixedOffset::east_opt(-(5 * 3600 + 30 * 60)).unwrap()))
            ),
            Value::String("2023-12-31 18:30:00.123".into())
        );
        assert_eq!(
            borrowed_value_to_json(timestamp.clone(), Some(TimestampZone::Fixed(FixedOffset::east_opt(0).unwrap()))),
            Value::String("2024-01-01 00:00:00.123".into())
        );
        assert_eq!(borrowed_value_to_json(timestamp, None), Value::String("2024-01-01 00:00:00.123".into()));
    }

    #[test]
    fn keeps_text_and_binary_values_distinct() {
        assert_eq!(borrowed_value_to_json(BorrowedValue::VarChar("hello"), None), json!("hello"));
        assert_eq!(
            borrowed_value_to_json(BorrowedValue::VarBinary(vec![0, 255].into()), None),
            json!({"$binary": "AP8="})
        );
        assert_eq!(borrowed_value_to_json(BorrowedValue::Null(Ty::Int), None), Value::Null);
    }

    #[test]
    fn returns_wkt_geometry_as_text() {
        assert_eq!(
            borrowed_value_to_json(BorrowedValue::Geometry(b"POINT (1 2)".as_slice().into()), None),
            json!("POINT (1 2)")
        );
    }
}

```

### Core Architecture Module: `agents/drivers/vastbase-go/connection_state.go`
```
package main

import (
	"database/sql"
	"reflect"
	"regexp"
	"strings"
)

var (
	sessionAffinityFunction = regexp.MustCompile(`(?is)\b(?:SET_CONFIG|PG_(?:TRY_)?ADVISORY_(?:(?:XACT_)?LOCK(?:_SHARED)?|UNLOCK(?:_SHARED|_ALL)?)|GET_LOCK|RELEASE_LOCK|SP_GETAPPLOCK|DBMS_LOCK)\s*\(`)
	sessionUserVariable     = regexp.MustCompile(`(?is)(?:SET\s+)?@[A-Z0-9_$]+\s*(?::=|=)`)
	sessionTemporaryObject  = regexp.MustCompile(`(?is)(?:^|[^A-Z0-9_$])#{1,2}[A-Z0-9_$]+`)
)

func sqlConnectionIdentity(conn *sql.Conn) uintptr {
	var identity uintptr
	_ = conn.Raw(func(raw any) error {
		value := reflect.ValueOf(raw)
		if value.IsValid() && value.Kind() == reflect.Pointer {
			identity = value.Pointer()
		}
		return nil
	})
	return identity
}

func (s *server) resetSchemaCache() {
	s.currentSchema = ""
	s.schemaInitialized = false
	s.schemaConnectionID = 0
}

func (s *server) invalidateSchemaAfterSQL(sqlText string) {
	if sqlMayChangeSessionState(sqlText) {
		s.resetSchemaCache()
	}
}

func (s *server) noteSQLSessionState(sqlText string) {
	s.invalidateSchemaAfterSQL(sqlText)
	if sqlRequiresSessionAffinity(sqlText) {
		s.sessionAffinity = true
	}
}

func sqlRequiresSessionAffinity(sqlText string) bool {
	normalized := strings.ToUpper(sanitizeSessionStateSQL(sqlText))
	if sessionAffinityFunction.MatchString(normalized) || sessionUserVariable.MatchString(normalized) || sessionTemporaryObject.MatchString(normalized) {
		return true
	}
	for _, statement := range strings.Split(normalized, ";") {
		fields := strings.Fields(statement)
		if len(fields) == 0 {
			continue
		}
		switch fields[0] {
		case "BEGIN", "SET", "RESET", "UNSET", "USE", "DATABASE", "DECLARE", "PREPARE", "DEALLOCATE", "ATTACH", "DETACH", "PRAGMA", "CALL", "EXEC", "EXECUTE", "DO", "LISTEN", "UNLISTEN", "LOAD", "INSTALL":
			return true
		case "START":
			if len(fields) > 1 && fields[1] == "TRANSACTION" {
				return true
			}
		case "ALTER":
			if len(fields) > 1 && fields[1] == "SESSION" {
				return true
			}
		case "LOCK", "UNLOCK":
			if len(fields) > 1 && strings.HasPrefix(fields[1], "TABLE") {
				return true
			}
		case "CREATE":
			for _, field := range fields[1:] {
				if field == "TEMP" || field == "TEMPORARY" || field == "VOLATILE" {
					return true
				}
				if field == "TABLE" {
					break
				}
			}
		case "SELECT":
			for index, field := range fields {
				if field == "INTO" && index+1 < len(fields) && (fields[index+1] == "TEMP" || fields[index+1] == "TEMPORARY") {
					return true
				}
			}
		case "ADD", "DELETE":
			if len(fields) > 1 && (fields[1] == "JAR" || fields[1] == "FILE" || fields[1] == "ARCHIVE") {
				return true
			}
		case "CACHE", "UNCACHE":
			if len(fields) > 1 && fields[1] == "TABLE" {
				return true
			}
		}
	}
	return false
}

func sqlMayChangeSessionState(sqlText string) bool {
	normalized := strings.ToUpper(sanitizeSessionStateSQL(sqlText))
	if strings.Contains(normalized, "SET_CONFIG") {
		return true
	}
	for _, statement := range strings.Split(normalized, ";") {
		fields := strings.Fields(statement)
		if len(fields) == 0 {
			continue
		}
		switch fields[0] {
		case "SET", "RESET", "DISCARD":
			return true
		case "ALTER":
			if len(fields) > 1 && fields[1] == "SESSION" {
				return true
			}
		}
	}
	return false
}

func sanitizeSessionStateSQL(sqlText string) string {
	return maskSQLText(sqlText, true)
}

// maskSQLText blanks comments and quotes while retaining the bytes that
// separate SQL tokens. Session tracking keeps its permissive dialect rules.
// Statement routing leaves ambiguous syntax visible or declines to classify it.
func maskSQLText(sqlText string, sessionState bool) string {
	var masked strings.Builder
	masked.Grow(len(sqlText))
	for index := 0; index < len(sqlText); {
		end := index
		switch {
		case strings.HasPrefix(sqlText[index:], "--"), sessionState && sqlText[index] == '#':
			end = len(sqlText)
			if newline := strings.IndexAny(sqlText[index:], "\r\n"); newline >= 0 {
				end = index + newline
			}
		case strings.HasPrefix(sqlText[index:], "/*"):
			end = len(sqlText)
			body := sqlText[index+2:]
			closing := strings.Index(body, "*/")
			if !sessionState && (closing < 0 || strings.Contains(body[:closing], "/*")) {
				return ""
			}
			if closing >= 0 {
				end = index + 2 + closing + 2
			}
		case sqlText[index] == '\'' || sqlText[index] == '"' || sqlText[index] == '`' || sessionState && sqlText[index] == '[':
			closing := sqlText[index]
			if closing == '[' {
				closing = ']'
			}
			end = sqlQuotedEnd(sqlText, index, closing, true)
			// A backslash adjacent to a quote can change the token boundary
			// depending on the server's compatibility and string settings.
			if !sessionState && (end < 0 || end != sqlQuotedEnd(sqlText, index, closing, false)) {
				return ""
			}
			if end < 0 {
				end = len(sqlText)
			}
		case sqlText[index] == '$' && (sessionState || index == 0 || !sqlIdentifierByte(sqlText[index-1])):
			delimiter := sqlDollarQuoteDelimiter(sqlText, index)
			if delimiter != "" {
				body := index + len(delimiter)
				if closing := strings.Index(sqlText[body:], delimiter); closing >= 0 {
					end = body + closing + len(delimiter)
				} else if !sessionState {
					return ""
				}
			}
		}
		if end == index {
			masked.WriteByte(sqlText[index])
			index++
			continue
		}
		for ; index < end; index++ {
			char := sqlText[index]
			if char == '\n' || char == '\r' || sessionState && char == ';' {
				masked.WriteByte(char)
			} else {
				masked.WriteByte(' ')
			}
		}
	}
	return masked.String()
}

func sqlQuotedEnd(sqlText string, start int, closing byte, backslashEscapes bool) int {
	for index := start + 1; index < len(sqlText); index++ {
		if sqlText[index] == closing {
			if index+1 < len(sqlText) && sqlText[index+1] == closing {
				index++
				continue
			}
			return index + 1
		}
		if backslashEscapes && sqlText[index] == '\\' {
			index++
		}
	}
	return -1
}

func sqlDollarQuoteDelimiter(sqlText string, start int) string {
	for index := start + 1; index < len(sqlText); index++ {
		if sqlText[index] == '$' {
			return sqlText[start : index+1]
		}
		char := sqlText[index]
		if !((char >= 'a' && char <= 'z') || (char >= 'A' && char <= 'Z') || (char >= '0' && char <= '9') || char == '_') {
			return ""
		}
	}
	return ""
}

```

### Core Architecture Module: `agents/go-common/iotdb-client-go/client/utils.go`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *     http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

package client

import (
	"bytes"
	"encoding/binary"
	"errors"
	"fmt"
	"strconv"
	"time"

	"github.com/apache/iotdb-client-go/v2/common"
	"github.com/apache/iotdb-client-go/v2/rpc"
)

const (
	DEFAULT_TIME_FORMAT = "default"
	TIME_PRECISION      = "timestamp_precision"
	MILLISECOND         = "ms"
	MICROSECOND         = "us"
	NANOSECOND          = "ns"
)

func getTimeFactor(openResp *rpc.TSOpenSessionResp) (int32, error) {
	if !openResp.IsSetConfiguration() {
		return 1_000, nil
	}
	precision, exists := openResp.GetConfiguration()[TIME_PRECISION]
	if !exists {
		return 1_000, nil
	}
	switch precision {
	case MILLISECOND:
		return 1_000, nil
	case MICROSECOND:
		return 1_000_000, nil
	case NANOSECOND:
		return 1_000_000_000, nil
	default:
		return 0, fmt.Errorf("unknown time precision: %v", precision)
	}
}

func getTimePrecision(timeFactor int32) (string, error) {
	switch timeFactor {
	case 1_000:
		return MILLISECOND, nil
	case 1_000_000:
		return MICROSECOND, nil
	case 1_000_000_000:
		return NANOSECOND, nil
	default:
		return "", fmt.Errorf("unknown time factor: %v", timeFactor)
	}
}

func formatDatetime(timeFormat, timePrecision string, timestamp int64, zone *time.Location) string {
	switch timeFormat {
	case "long", "number":
		return strconv.FormatInt(timestamp, 10)
	case "default", "iso8601":
		return parseLongToDateWithPrecision(timestamp, zone, timePrecision)
	default:
		sec := timestamp / 1000
		nsec := (timestamp % 1000) * int64(time.Millisecond)
		t := time.Unix(sec, nsec).In(zone)
		return t.Format(timeFormat)
	}
}

func getMilliSecond(timeValue int64, timeFactor int32) int64 {
	return (timeValue / int64(timeFactor)) * 1_000
}

func getNanoSecond(timeValue int64, timeFactor int32) int {
	return int((timeValue % int64(timeFactor)) * (1_000_000_000 / int64(timeFactor)))
}

func convertToTimestamp(timeValue int64, timeFactor int32) time.Time {
	millis := getMilliSecond(timeValue, timeFactor)
	nanos := getNanoSecond(timeValue, timeFactor)
	return time.Unix(millis/1e3, (millis%1e3)*1e6).Add(time.Duration(nanos) * time.Nanosecond)
}

func parseLongToDateWithPrecision(timestamp int64, zone *time.Location, precision string) string {
	var divisor int64
	var digits int

	switch precision {
	case MILLISECOND:
		divisor = 1000
		digits = 3
	case MICROSECOND:
		divisor = 1_000_000
		digits = 6
	case NANOSECOND:
		divisor = 1_000_000_000
		digits = 9
	default:
		return ""
	}

	quotient := timestamp / divisor
	remainder := timestamp % divisor

	if timestamp < 0 && remainder != 0 {
		quotient--
		remainder += divisor
	}

	t := time.Unix(quotient, 0).In(zone)
	year, month, day := t.Date()
	hour, min, sec := t.Clock()

	_, offset := t.Zone()
	offsetSeconds := offset
	sign := "+"
	if offsetSeconds < 0 {
		sign = "-"
		offsetSeconds = -offsetSeconds
	}
	hours := offsetSeconds / 3600
	minutes := (offsetSeconds % 3600) / 60

	zoneOffset := fmt.Sprintf("%s%02d:%02d", sign, hours, minutes)
	if offset == 0 {
		zoneOffset = "Z"
	}

	formatStr := fmt.Sprintf("%%0%dd", digits)
	fraction := fmt.Sprintf(formatStr, remainder)

	isoStr := fmt.Sprintf("%04d-%02d-%02dT%02d:%02d:%02d.%s%s",
		year, month, day, hour, min, sec, fraction, zoneOffset)

	return isoStr
}

func int32ToString(n int32) string {
	return strconv.Itoa(int(n))
}

func int64ToString(n int64) string {
	return strconv.FormatInt(n, 10)
}

func float32ToString(val float32) string {
	return strconv.FormatFloat(float64(val), 'f', -1, 32)
}

func float64ToString(val float64) string {
	return strconv.FormatFloat(val, 'f', -1, 64)
}

func int32ToBytes(n int32) []byte {
	bytesBuffer := bytes.NewBuffer([]byte{})
	binary.Write(bytesBuffer, binary.BigEndian, n)
	return bytesBuffer.Bytes()
}

func int64ToBytes(n int64) []byte {
	bytesBuffer := bytes.NewBuffer([]byte{})
	binary.Write(bytesBuffer, binary.BigEndian, n)
	return bytesBuffer.Bytes()
}

func bytesToInt32(bys []byte) int32 {
	bytesBuffer := bytes.NewBuffer(bys)
	var data int32
	binary.Read(bytesBuffer, binary.BigEndian, &data)
	return data
}

func bytesToInt64(bys []byte) int64 {
	bytesBuffer := bytes.NewBuffer(bys)
	var data int64
	binary.Read(bytesBuffer, binary.BigEndian, &data)
	return data
}

func bytesToHexString(input []byte) string {
	hexString := "0x"
	if input != nil {
		for _, b := range input {
			hexString += fmt.Sprintf("%02x", b)
		}
	}
	return hexString
}

func DateToInt32(localDate time.Time) (int32, error) {
	if localDate.IsZero() {
		return 0, errors.New("date expression is null or empty")
	}

	year := localDate.Year()
	if year < 1000 || year > 9999 {
		return 0, errors.New("year must be between 1000 and 9999")
	}

	// Convert to YYYY/MM/DD format
	result := year*10000 + int(localDate.Month())*100 + localDate.Day()
	return int32(result), nil
}

func Int32ToDate(val int32) (time.Time, error) {
	date := int(val)
	year := date / 10000
	month := (date / 100) % 100
	day := date % 100

	localDate := time.Date(year, time.Month(month), day, 0, 0, 0, 0, time.UTC)

	if localDate.Year() != year || int(localDate.Month()) != month || localDate.Day() != day {
		return time.Time{}, errors.New("invalid date format")
	}

	return localDate, nil
}

func bytesToDate(bys []byte) (time.Time, error) {
	return Int32ToDate(bytesToInt32(bys))
}

func verifySuccesses(statuses []*common.TSStatus) error {
	buff := bytes.Buffer{}
	for _, status := range statuses {
		if status.Code != SuccessStatus && status.Code != RedirectionRecommend {
			buff.WriteString(*status.Message + ";")
		}
	}
	errMsg := buff.String()
	if len(errMsg) > 0 {
		return &BatchError{statuses, errMsg}
	}
	return nil
}

func VerifySuccess(status *common.TSStatus) error {
	if status.Code == RedirectionRecommend {
		return nil
	}

	if status.Code == MultipleError {
		if err := verifySuccesses(status.GetSubStatus()); err != nil {
			return err
		}
		return nil
	}
	if status.Code != SuccessStatus {
		msg := ""
		if status.Message != nil {
			msg = *status.Message
		}
		return &ExecutionError{Code: status.Code, Message: msg}
	}
	return nil
}

type Binary struct {
	values []byte
}

func NewBinary(v []byte) *Binary {
	return &Binary{v}
}

func (b *Binary) GetStringValue() string {
	return string(b.values)
}

func (b *Binary) GetValues() []byte {
	return b.values
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #18633** (2027-01-01): **[Bug] 设置-同步-S3无法上传配置，提示S3 upload failed with HTTP 403 Forbidden**
  *Symptoms*: ### 数据库类型和版本 / Database type and version  DBX v0.6.86  ### 问题描述 / Problem description  公司一台电脑通过S3上传配置 家里一台电脑通过S3打算下载和同步配置，配置S3密钥等信息后，测试和下载都正常，但是上传时，提示信息 S3 upload failed with HTTP 403 Forbidden   ### 支持信息 / Support information  DBX 版本: v0.6.86 (0.6.86-beta.20261229.1) 运行环境: 桌面端 操作系统: Windows 11 (10.0.26300.10253) 系统架构: x86_64 User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/155.0.0.0 Safari/537.36 Edg/155.0.0.0 数据库类型: mysql, redis, tdengine  ### 优先级（是否紧急） / Priority (urgency)  🔴 P0 紧急 · 下个版本必须修 / Urgent · Must fix next release  ### 补充信息 / Additional information  <img width="1460" height="693" alt="11" src="https://github.com/user-attachments/assets/6fd04e6c-53bb-4ece-ade5-15ee636255bc" /> <img width="1464" height="714" alt="222" src="https://github.com/user-attachments/assets/bb9380f6-d0dd-460e-94e1-870c3726d720" /> <img width="1488" height="719" alt="333" src="https://github.com/user-attachments/assets/634d1824-bb59-4704-89d1-c30bdb66e3d6" />

- **Issue #18607** (2026-12-31): **[Bug] JOIN ON 条件补全遗漏两表同名字段组合**
  *Symptoms*: ### 来源 QQ 群反馈 · **反馈人**：人生若只如初见  ### AI 摘要 在 JOIN 的 ON 条件自动补全中，未列出两表同名字段的组合，导致无法正确补全。  ### 原始描述 JOIN 的 ON 条件补全漏掉两表同名字段组合，DBX 版本: v0.6.86 (0.6.86-beta.20261229.1) 运行环境: 桌面端 操作系统: Windows 11 (10.0.26300.10251) 系统架构: x86_64 User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36 Edg/159.0.0.0  ## 附件  ![QQ 反馈图片 1](https://dl.dbxio.com/issue-images/dbx/2026/12/e92a8d2f937740acb28fdfbbf401fe3a.jpg)
  **Post-Mortem & Fix Analysis**:
  > <!-- dbx-similar-issues --> 以下 Issue 可能与当前问题相关：  - #17812  这些结果由机器人自动检索，尚未确认重复。如属于同一问题，建议在已有 Issue 中补充信息。
  > /claim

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

### Incident Patch 1: `4b83209b` (2027-01-01)
**Commit Message**: fix(mysql): keep idle tabs working after their session pool is replac… (#15357)

* fix(mysql): keep idle tabs working after their session pool is replaced (#15274)

A query tab reported MYSQL_CLIENT_SESSION_LOST and refused its statement
whenever the tab's connection pool had been rebuilt since the previous
execution, for example after the pre-reuse health probe or the keepalive
found the idle connection dead. Running the statement again worked,
because the failed check had already dropped the session record.

a96f8bdfa stopped doing this for a recycled connection inside the same
pool. A replaced pool is now handled the same way: without a kept
explicit transaction the tab adopts the new session and re-issues USE.

Removing a pool also clears its kept-transaction marker, so the session
record now remembers whether a transaction was kept. A tab whose kept
transaction went away with the pool still gets the error instead of
running COMMIT on a new connection.

* fix(mysql): guard every client checkout against transaction loss on pool replacement

Revalidate the publication without waiting on the registry under the session lock. Bind database updates to the checkout marker and track pe

**File**: `crates/dbx-core/src/connection/mod.rs` (modified, +411/-133)
```diff
@@ -184,8 +184,39 @@ impl PoolKind {
     }
 }
 
+/// One marker per tab pool generation. The checkout and its logical session
+/// share it, so detaching a pool cannot erase evidence of a lost transaction
+/// or let late cleanup from an old checkout modify the replacement.
+#[derive(Debug)]
+pub(crate) struct MysqlTransactionMarker {
+    preserved: Arc<AtomicBool>,
+    // Held until settlement or cancellation. The session keeps only a weak
+    // reference, so abandoning a query cannot permanently block the tab.
+    pending: Option<Arc<()>>,
+}
+
+#[derive(Clone)]
+pub(crate) struct PoolGeneration(Arc<()>);
+
+impl PoolGeneration {
+    fn owns(&self, publication: &PoolPublication) -> bool {
+        Arc::ptr_eq(&self.0, &publication.identity)
+    }
+}
+
+impl MysqlTransactionMarker {
+    pub(crate) fn is_preserved(&self) -> bool {
+        self.preserved.load(Ordering::Acquire)
+    }
+
+    pub(crate) fn set_preserved(&self, preserved: bool) {
+        self.preserved.store(preserved, Ordering::Release);
+    }
+}
+
 #[derive(Clone)]
 struct PoolPublication {
+    mysql_transaction: Option<Arc<AtomicBool>>,
     oracle_connect_variant: Option<OracleConnectVariant>,
     oracle_connect_attempt: Option<u64>,
     identity: Arc<()>,
@@ -194,8 +225,10 @@ struct PoolPublication {
 }
 
 impl PoolPublication {
-    fn new() -> Self {
+    fn new(pool: &PoolKind) -> Self {
         Self {
+            mysql_transaction: matches!(pool, PoolKind::Mysql(pool, _) if pool.is_client_session_pool())
+                .then(Arc::default),
             identity: Arc::new(()),
             pool_identity: Arc::new(()),
             transport: None,
@@ -204,6 +237,14 @@ impl PoolPublication {
         }
     }
 
+    fn owns_mysql_transaction(&self, marker: &MysqlTransactionMarker) -> bool {
+        self.mysql_transaction.as_ref().is_some_and(|flag| Arc::ptr_eq(flag, &marker.preserved))
+    }
+
+    fn has_preserved_transaction(&self) -> bool {
+        self.mysql_transaction.as_ref().is_some_and(|marker| marker.load(Ordering::Acquire))
+    }
+
     fn is_same(&self, other: &Self) -> bool {
         Arc::ptr_eq(&self.identity, &other.identity)
     }
@@ -221,6 +262,7 @@ struct PoolPublicationSnapshot {
 
 struct MysqlClientSession {
     publication: PoolPublication,
+    pending_preservation: std::sync::Weak<()>,
     physical_connection_id: u32,
     export_token: uuid::Uuid,
     // None is unverified; Some("") is a verified connection without a default database.
@@ -312,7 +354,7 @@ impl ConnectionPoolRegistry {
         pool: PoolKind,
         transport: Option<ConnectionTransportStamp>,
     ) -> Option<PoolKind> {
-        self.publications.insert(pool_key.clone(), PoolPublication::new());
+        self.publications.insert(pool_key.clone(), PoolPublication::new(&pool));
         self.publications.get_mut(&pool_key).unwrap().transport = transport;
         self.pools.insert(pool_key, pool)
     }
@@ -725,14 +767,7 @@ pub struct AppState {
     /// to each pool publication identity so transfer steps reuse one lookup per
     /// live pool while reconnects or replacements automatically re-probe.
     opengauss_pool_quotes: OpenGaussPoolQuoteCache,
-    /// Pool keys whose tab-scoped MySQL connection holds a transaction the user
-    /// opened explicitly and DBX deliberately kept open
-    /// (`preserve_explicit_transaction`). Keeping it here — not on the driver
-    /// connection — makes the state die with the pool: a reconnect, a rebuilt
-    /// pool, or a closed tab can never inherit a transaction that no longer
-    /// exists.
-    mysql_preserved_transactions: Arc<RwLock<HashSet<String>>>,
-    /// Physical identity and last requested database of a logical MySQL tab.
+    /// Physical identity of each MySQL client session and its optional logical database.
     /// Survives automatic pool eviction so a replacement cannot silently run
     /// COMMIT or other SQL on behalf of a session whose state was lost.
     mysql_client_sessions: RwLock<HashMap<String, MysqlClientSession>>,
@@ -1248,13 +1283,6 @@ struct PoolRoutingControl {
     postgres_cancel_contexts: Arc<RwLock<HashMap<String, db::postgres::PostgresCancelContext>>>,
     greenplum_capabilities: Arc<RwLock<HashMap<String, db::greenplum::GreenplumCapabilities>>>,
     opengauss_pool_quotes: OpenGaussPoolQuoteCache,
-    /// The same set as [`AppState::mysql_preserved_transactions`]. Every detach
-    /// path (including `ClientSessionPoolCleanupGuard`'s `Drop`, which never
-    /// reaches `AppState`) has to clear the marker together with the pool:
-    /// otherwise a pool rebuilt under the same key would read a stale
-    /// `already_preserved` and keep a leftover transaction the way #9479
-    /// described, even with the opt-in turned off.
-    mysql_preserved_transactions: Arc<RwLock<HashSet<String>>>,
     task_supervisor: TaskSupervisor,
 }
 
@@ -1420,13 +1448,11 @@ impl PoolRoutingControl {
             let mut cancel_contexts = self.post
```

**File**: `crates/dbx-core/src/data/query_result_export.rs` (modified, +10/-2)
```diff
@@ -2124,8 +2124,16 @@ async fn try_export_mysql_query_result_stream(
             return Err(MYSQL_EXPORT_SOURCE_TRANSACTION_ACTIVE.into());
         }
         // The script may have switched databases after this result was produced.
-        crate::query::apply_mysql_client_session_context(state, &pool_key, &pool, &mut conn, Some(database), false)
-            .await?;
+        crate::query::apply_mysql_client_session_context(
+            state,
+            &pool_key,
+            &pool,
+            &mut conn,
+            Some(database),
+            false,
+            false,
+        )
+        .await?;
     } else {
         if let Some(catalog) = catalog {
             // The database name may exist only in this catalog. Select the catalog first, as in normal queries.
```

**File**: `crates/dbx-core/src/query/mod.rs` (modified, +168/-87)
```diff
@@ -44,7 +44,9 @@ use tokio_util::sync::CancellationToken;
 
 use crate::agent_recovery::{RecoveryDecision, RecoveryPolicy, RecoveryScope};
 use crate::backend_error::TransactionOutcome;
-use crate::connection::{AppState, PoolKind, TransactionSession, TxnConnection};
+use crate::connection::{
+    AppState, MysqlTransactionMarker, PoolGeneration, PoolKind, TransactionSession, TxnConnection,
+};
 use crate::database_capabilities;
 use crate::db;
 use crate::db::agent_driver::{AgentCallError, AgentErrorStage, AgentOperationOutcome};
@@ -2258,31 +2260,23 @@ pub(crate) fn apply_mysql_client_session_context<'a>(
     conn: &'a mut mysql_async::Conn,
     database: Option<&'a str>,
     may_change_database: bool,
-) -> std::pin::Pin<Box<dyn std::future::Future<Output = Result<(), String>> + Send + 'a>> {
+    allow_preserve: bool,
+) -> std::pin::Pin<Box<dyn std::future::Future<Output = Result<Option<MysqlTransactionMarker>, String>> + Send + 'a>> {
     Box::pin(async move {
         if pool.shared_across_tabs() || pool.is_stateless_http_tunnel() {
             // A shared checkout or stateless tunnel has no tab-specific current database.
             if let Some(database) = database.filter(|database| !database.is_empty()) {
                 db::mysql::select_session_database(conn, database).await?;
             }
-            return Ok(());
+            return Ok(None);
         }
         if !pool.is_client_session_pool() {
-            return Ok(());
-        }
-        let is_logical_session = {
-            let configs = state.configs.read().await;
-            crate::connection::config_for_pool_key(pool_key, &configs).is_some_and(|config| {
-                config.db_type == DatabaseType::Mysql
-                    && db::mysql::mysql_catalog_dialect(config.db_type, config.driver_profile.as_deref()).is_none()
-                    && pool_key.starts_with(&format!("{}:session:", config.id))
-                    && !pool_key.ends_with(":role:metadata")
-            })
-        };
-        if is_logical_session {
-            let needs_context = state
-                .mysql_client_session_database_change(pool_key, pool, conn.id(), database.unwrap_or_default())
-                .await?;
+            return Ok(None);
+        }
+        let logical_database = state.mysql_session_logical_database(pool_key, database).await;
+        let (needs_context, transaction) =
+            state.mysql_client_session_checkout(pool_key, pool, conn.id(), logical_database, allow_preserve).await?;
+        if logical_database.is_some() {
             if let Some(database) = database.filter(|_| needs_context) {
                 if database.is_empty() {
                     let (current,): (Option<String>,) = conn
@@ -2298,15 +2292,15 @@ pub(crate) fn apply_mysql_client_session_context<'a>(
                 } else {
                     db::mysql::select_session_database(conn, database).await?;
                 }
-                state.record_mysql_client_session_database(pool_key, pool, Some(database)).await;
+                state.record_mysql_client_session_database(pool_key, &transaction, Some(database)).await;
             }
             if may_change_database {
                 // A submitted USE can change the physical session's database.
                 // Reapply the next request's database without resetting the session.
-                state.record_mysql_client_session_database(pool_key, pool, None).await;
+                state.record_mysql_client_session_database(pool_key, &transaction, None).await;
             }
         }
-        Ok(())
+        Ok(Some(transaction))
     })
 }
 
@@ -2323,6 +2317,12 @@ async fn apply_oceanbase_mysql_session_timeout(
     set_oceanbase_mysql_session_timeout(conn, sql.as_deref()).await
 }
 
+#[derive(Default)]
+struct MysqlStatementState {
+    generation: Option<PoolGeneration>,
+    transaction: Option<MysqlAutoCommitOutcome>,
+}
+
 #[allow(clippy::too_many_arguments)]
 async fn do_execute_typed(
     state: &AppState,
@@ -2333,8 +2333,10 @@ async fn do_execute_typed(
     schema: Option<&str>,
     cancel_token: Option<CancellationToken>,
     options: QueryExecutionOptions,
-    transaction_outcome: &mut Option<MysqlAutoCommitOutcome>,
+    mysql_state: &mut MysqlStatementState,
 ) -> Result<db::QueryResult, QueryExecutionError> {
+    // A fallback or retry must report only its own session and transaction.
+    *mysql_state = MysqlStatementState::default();
     crate::sql_diagnostics::debug_sql("do_execute", sql);
     let schema = normalize_execution_schema(schema);
     if let Some(execution_id) = options.execution_id.as_deref() {
@@ -2361,7 +2363,7 @@ async fn do_execute_typed(
     check_read_only_for_connection(state, pool_key, sql).await?;
     let operation_budget = operation_budget_for_pool_key(state, pool_key, query_timeout).await;
     let mysql_catalog_dialect = connection_mysql_catalog_dialect_for_pool_key(state, pool_key).await;
-    let pool = state.pool_handle
```

**File**: `crates/dbx-core/tests/live_mysql_autocommit_snapshot.rs` (modified, +43/-0)
```diff
@@ -433,6 +433,49 @@ async fn live_mysql_lost_session_cannot_commit_on_a_replacement_connection() {
     cleanup(&state, &config, &table, storage_path).await;
 }
 
+#[tokio::test]
+#[ignore = "requires DBX_LIVE_AUTOCOMMIT_MYSQL_* pointing at an isolated writable MySQL database"]
+async fn live_mysql_tab_continues_on_a_replaced_session_pool_without_a_transaction() {
+    let config = live_config("DBX_LIVE_AUTOCOMMIT_MYSQL");
+    let (state, storage_path, table) = setup_probe(&config, "mysql-replaced-pool").await;
+    let session = "replaced-pool-tab";
+    let pool_key = format!("{}:session:{session}", config.id);
+    let before = run_in_tab(&state, &config, "information_schema", session, "SELECT CONNECTION_ID()").await;
+    assert!(state.detach_pool_by_key(&pool_key, false).await);
+    let after = run_in_tab(&state, &config, "information_schema", session, "SELECT CONNECTION_ID(), DATABASE()").await;
+    assert_ne!(session_number(&after.rows[0][0]), session_number(&before.rows[0][0]));
+    assert_eq!(after.rows[0][1].as_str(), Some("information_schema"));
+    assert!(state.detach_pool_by_key(&pool_key, false).await);
+    let batch = run_batch_in_tab(&state, &config, "information_schema", session, "SELECT DATABASE()", false).await;
+    assert_eq!(last_result(&batch).result.rows[0][0].as_str(), Some("information_schema"));
+    cleanup(&state, &config, &table, storage_path).await;
+}
+
+#[tokio::test]
+#[ignore = "requires DBX_LIVE_AUTOCOMMIT_MYSQL_* pointing at an isolated writable MySQL database"]
+async fn live_mysql_replaced_session_pool_cannot_commit_a_lost_transaction() {
+    let config = live_config("DBX_LIVE_AUTOCOMMIT_MYSQL");
+    let database = config.database.clone().unwrap();
+    let (state, storage_path, table) = setup_probe(&config, "mysql-replaced-pool-transaction").await;
+    let session = "replaced-pool-transaction-tab";
+    run_batch_in_tab(&state, &config, &database, session, &format!("BEGIN; UPDATE {table} SET v=7 WHERE id=1"), true)
+        .await;
+    assert!(state.detach_pool_by_key(&format!("{}:session:{session}", config.id), false).await);
+    let outcome = try_run_batch_in_tab(&state, &config, &database, session, "COMMIT", true, None).await;
+    let error = match outcome {
+        Err(error) => error.to_string(),
+        Ok(results) => {
+            assert!(last_result(&results).execution_error, "a new pool must not report the old commit as successful");
+            serde_json::to_string(&last_result(&results).result.rows).unwrap()
+        }
+    };
+    assert!(error.contains("MYSQL_CLIENT_SESSION_LOST"), "{error}");
+    assert_eq!(committed_value(&state, &config, &database, &table).await, 0);
+    let recovered = run_batch_in_tab(&state, &config, &database, session, "SELECT 1", false).await;
+    assert!(!last_result(&recovered).execution_error);
+    cleanup(&state, &config, &table, storage_path).await;
+}
+
 #[tokio::test]
 #[ignore = "requires DBX_LIVE_AUTOCOMMIT_MYSQL_* pointing at an isolated writable MySQL database"]
 async fn live_mysql_statement_error_and_implicit_commit_follow_server_transaction_state() {
```

---

### Incident Patch 2: `9e55debc` (2027-01-01)
**Commit Message**: fix(security): enable credential reset for unmigrated profiles

**File**: `crates/dbx-core/src/persistence/credential_reset.rs` (modified, +27/-2)
```diff
@@ -56,6 +56,10 @@ impl Storage {
         let supported = cfg!(target_os = "windows");
         #[cfg(test)]
         let supported = supported || matches!(self.secret_key_policy, SecretKeyPolicy::TestDataDir);
+        // `NotRequired` is terminal like `Succeeded`: a profile with no legacy
+        // data can still hold ciphertext written by an earlier run whose key is
+        // now gone (#18353), and blocking reset there leaves no recovery path.
+        let reset_eligible_state = matches!(status.state, MigrationState::Succeeded | MigrationState::NotRequired);
         let reason = if !supported || !self.desktop_credential_recovery || !self.secret_key_creation_allowed {
             Some("CREDENTIAL_RESET_UNSUPPORTED")
         } else if std::env::var_os("DBX_SECRET_KEY").is_some()
@@ -65,7 +69,7 @@ impl Storage {
             Some("CREDENTIAL_RESET_EXTERNAL_KEY")
         } else if matches!(self.secret_key_policy, SecretKeyPolicy::PlatformDefault) && !cfg!(feature = "os-keyring") {
             Some("CREDENTIAL_RESET_UNSUPPORTED")
-        } else if status.state != MigrationState::Succeeded
+        } else if !reset_eligible_state
             || status.needs_migration
             || !status.key_recovery_required
             || status.encrypted_record_count == 0
@@ -189,7 +193,7 @@ impl Storage {
             .map_err(|_| CredentialResetFailure::new("CREDENTIAL_RESET_BACKUP_FAILED", "backup", Some(&backup)))?;
         let manifest = backup.join("reset.json");
         let manifest_data = serde_json::json!({"operation": "credential-reset", "version": 1,
-            "encryptedRecordCount": confirmation.count, "migrationState": "succeeded",
+            "encryptedRecordCount": confirmation.count, "migrationState": status.state,
             "note": "Pre-reset snapshot; original key is still required to decrypt old credentials."});
         {
             use std::io::Write;
@@ -507,6 +511,27 @@ mod tests {
             assert!(storage.prepare_credential_reset().await.is_err());
         }
     }
+    #[tokio::test]
+    async fn credential_reset_accepts_not_required_store_with_missing_key() {
+        let (_dir, storage) = missing_key_storage().await;
+        storage.set_migration_state(MigrationState::NotRequired, None, None, None, None).await.unwrap();
+        let status = storage.inspect_data_migration().await.unwrap();
+        assert_eq!(status.state, MigrationState::NotRequired);
+        assert!(status.key_recovery_required);
+        assert_eq!(status.error_code.as_deref(), Some("ENCRYPTED_DATA_KEY_MISSING"));
+        assert!(status.credential_reset_allowed, "blocked: {:?}", status.credential_reset_blocked_reason);
+        let prep = storage.prepare_credential_reset().await.unwrap();
+        assert_eq!(prep.encrypted_record_count, 2);
+
+        let report = storage.reset_credentials(prep.confirmation_token, true).await.unwrap();
+        assert_eq!(report.state, MigrationState::NotRequired);
+        assert_eq!(report.cleared_record_count, 2);
+        assert!(storage.inspect_data_migration().await.unwrap().is_ready());
+        let manifest = std::fs::read(Path::new(&report.backup_path).join("reset.json")).unwrap();
+        let manifest: serde_json::Value = serde_json::from_slice(&manifest).unwrap();
+        assert_eq!(manifest["migrationState"], "not_required");
+    }
+
     #[tokio::test]
     async fn credential_reset_preserves_completed_migration_with_running_backup() {
         let dir = tempfile::tempdir().unwrap();
```

---

### Incident Patch 3: `f9b45731` (2027-01-01)
**Commit Message**: fix(consul): take locks, save intentions and read every list

**File**: `apps/desktop/src/components/consul/ConsulHealth.vue` (modified, +1/-1)
```diff
@@ -652,7 +652,7 @@ defineExpose({ refresh: () => (void load(), true) });
           </div>
         </div>
         <div class="flex shrink-0 items-center justify-end gap-0.5 border-t pt-2 lg:border-l lg:border-t-0 lg:pl-3 lg:pt-0">
-          <template v-if="check.Definition?.TTL"
+          <template v-if="checkType(check) === 'ttl'"
             ><Button size="icon" variant="ghost" class="h-7 w-7 text-emerald-600" :disabled="!canAgentWrite" :title="t('consul.ui.ttlPass')" @click="updateTtl(check.CheckID, 'passing')"><CircleCheck class="h-3.5 w-3.5" /></Button
             ><Button size="icon" variant="ghost" class="h-7 w-7 text-amber-600" :disabled="!canAgentWrite" :title="t('consul.ui.ttlWarn')" @click="updateTtl(check.CheckID, 'warning')"><TriangleAlert class="h-3.5 w-3.5" /></Button
             ><Button size="icon" variant="ghost" class="h-7 w-7 text-destructive" :disabled="!canAgentWrite" :title="t('consul.ui.ttlFail')" @click="updateTtl(check.CheckID, 'critical')"><CircleX class="h-3.5 w-3.5" /></Button
```

**File**: `apps/desktop/src/components/consul/ConsulMesh.vue` (modified, +16/-3)
```diff
@@ -129,9 +129,22 @@ function openConfig(item?: ConsulConfigEntry) {
   editorJson.value = JSON.stringify(item?.raw || { Kind: configKind.value, Name: "" }, null, 2);
   editorOpen.value = true;
 }
+function exactIntentionTarget(item: ConsulIntention, source: string, destination: string) {
+  return {
+    source,
+    destination,
+    sourceNamespace: item.SourceNamespace,
+    destinationNamespace: item.DestinationNamespace,
+    sourcePartition: item.SourcePartition,
+    destinationPartition: item.DestinationPartition,
+  };
+}
+function intentionKey(item: ConsulIntention): string {
+  return item.ID || JSON.stringify([item.SourcePartition, item.SourceNamespace, item.SourceName, item.DestinationPartition, item.DestinationNamespace, item.DestinationName]);
+}
 async function openIntention(item?: ConsulIntention) {
   let value = item;
-  if (item && !item.ID && item.SourceName && item.DestinationName) value = await api.consulMeshIntentionGetExact(props.connectionId, { source: item.SourceName, destination: item.DestinationName });
+  if (item && !item.ID && item.SourceName && item.DestinationName) value = await api.consulMeshIntentionGetExact(props.connectionId, exactIntentionTarget(item, item.SourceName, item.DestinationName));
   editorMode.value = "intention";
   editorOriginalJson.value = value ? JSON.stringify(value, null, 2) : "";
   editorJson.value = JSON.stringify(value || { SourceName: "", DestinationName: "", Action: "allow", Permissions: [] }, null, 2);
@@ -189,7 +202,7 @@ async function removeIntention(item: ConsulIntention) {
     await api.consulMeshIntentionDelete(props.connectionId, item.ID);
   } else if (item.SourceName && item.DestinationName) {
     if (!confirm(t("consul.ui.deleteIntentionExact", { source: item.SourceName, destination: item.DestinationName }))) return;
-    await api.consulMeshIntentionDeleteExact(props.connectionId, { source: item.SourceName, destination: item.DestinationName });
+    await api.consulMeshIntentionDeleteExact(props.connectionId, exactIntentionTarget(item, item.SourceName, item.DestinationName));
   } else return;
   await load();
 }
@@ -329,7 +342,7 @@ defineExpose({
       </div>
       <div v-if="intentionMatches.length" class="mb-3 border bg-muted/20 p-2 text-xs">{{ t("consul.ui.matchedIntentions", { count: intentionMatches.length }) }}</div>
       <div class="divide-y border">
-        <div v-for="item in intentionMatches.length ? intentionMatches : intentions" :key="item.ID || `${item.SourceName}:${item.DestinationName}`" class="flex min-h-12 items-center gap-3 px-3 py-2">
+        <div v-for="item in intentionMatches.length ? intentionMatches : intentions" :key="intentionKey(item)" class="flex min-h-12 items-center gap-3 px-3 py-2">
           <div class="min-w-0 flex-1">
             <div class="text-sm font-medium">{{ item.SourceName }} → {{ item.DestinationName }}</div>
             <div class="text-xs text-muted-foreground">
```

**File**: `apps/desktop/src/components/consul/__tests__/ConsulHealth.component.spec.ts` (added, +29/-0)
```diff
@@ -0,0 +1,29 @@
+// @vitest-environment happy-dom
+import { expect, it, onTestFinished, vi } from "vitest";
+import { createApp } from "vue";
+import { createPinia } from "pinia";
+import { createI18n } from "vue-i18n";
+import ConsulHealth from "../ConsulHealth.vue";
+
+const check = (CheckID: string, Type: string) => ({ CheckID, Name: CheckID, Type, Node: "node", Status: "critical", ServiceTags: [], Definition: {} });
+
+vi.mock("@/stores/connectionStore", () => ({ useConnectionStore: () => ({ getConfig: () => undefined }) }));
+vi.mock("@/lib/backend/api", () => ({
+  consulHealthState: () => Promise.resolve({ items: [] }),
+  consulAgentSelf: () => Promise.resolve({ node: "node" }),
+  consulAgentChecks: () => Promise.resolve({ beat: check("beat", "ttl"), web: check("web", "http") }),
+  consulCancelBlocking: () => Promise.resolve(true),
+}));
+
+it("offers to report the state of a TTL check, which an agent names only by its type", async () => {
+  const host = document.createElement("div");
+  const app = createApp(ConsulHealth, { connectionId: "c" });
+  app.use(createPinia());
+  app.use(createI18n({ legacy: false, locale: "en", missingWarn: false, fallbackWarn: false, messages: { en: {} } }));
+  app.mount(host);
+  onTestFinished(() => app.unmount());
+
+  await vi.waitFor(() => expect(host.textContent).toContain("beat"));
+  expect(host.textContent).toContain("web");
+  for (const title of ["ttlPass", "ttlWarn", "ttlFail"]) expect(host.querySelectorAll(`[title="consul.ui.${title}"]`)).toHaveLength(1);
+});
```

**File**: `apps/desktop/src/lib/backend/__tests__/consulCoreEndpointContract.spec.ts` (modified, +8/-3)
```diff
@@ -111,15 +111,15 @@ function source(file: string): string {
 }
 
 const methodScopeSnapshot = {
-  "kv.rs": [4, 3, 0, 1, 4, 4],
+  "kv.rs": [4, 1, 0, 1, 4, 3],
   "txn.rs": [0, 1, 0, 0, 0, 1],
   "blocking.rs": [2, 0, 0, 0, 2, 0],
   "status.rs": [2, 0, 0, 0, 0, 0],
   "catalog.rs": [2, 0, 0, 0, 5, 0],
   "health.rs": [0, 0, 0, 0, 4, 0],
   "agent.rs": [6, 2, 0, 0, 3, 2],
   "session.rs": [1, 3, 0, 0, 3, 3],
-  "acl.rs": [9, 3, 0, 1, 9, 3],
+  "acl.rs": [10, 3, 0, 1, 10, 3],
   "enterprise.rs": [5, 2, 0, 1, 3, 2],
   "mesh/config_entries.rs": [2, 1, 0, 1, 2, 2],
   "mesh/intentions.rs": [6, 1, 0, 2, 6, 3],
@@ -150,6 +150,11 @@ describe("Consul Core endpoint contract", () => {
     }
   });
 
+  it("takes and releases locks in a transaction, which is a PUT with write scope", () => {
+    expect(source("kv.rs")).toContain("self.txn(ConsulTxnRequest { operations: vec![check, change] })");
+    expect(source("txn.rs")).toMatch(/async fn txn\([\s\S]*?append_scope\(&mut url, false\);\s*let response = self\.send\(Method::PUT, url/);
+  });
+
   it("centralizes scoped requests and ACL token headers", () => {
     const client = source("client.rs");
     expect(client).toContain("self.append_scope(&mut url, read);");
@@ -189,7 +194,7 @@ describe("Consul Core endpoint contract", () => {
         count(/Method::POST/g),
         count(/Method::DELETE/g),
         count(/(?:request_json|send_json)\([^;]*?true/g) + count(/append_scope\(&mut url, true/g) + count(/read_list\(/g),
-        count(/(?:request_json|send_json)\([^;]*?false/g) + count(/append_scope\(&mut url, false/g) + count(/request_json_unscoped\(/g),
+        count(/(?:request_json|send_json)\([^;]*?false/g) + count(/append_scope\(&mut url, false/g) + count(/request_json_unscoped\(/g) + count(/self\.txn\(/g),
       ]).toEqual(expected);
     }
   });
```

**File**: `apps/desktop/src/types/consul.ts` (modified, +6/-1)
```diff
@@ -788,6 +788,7 @@ export interface ConsulAclBindingRule {
 export interface ConsulAclTemplatedPolicy {
   TemplateName?: string;
   Schema?: unknown;
+  Template?: string;
 }
 export type ConsulAclList =
   | { kind: "token"; items: ConsulAclToken[] }
@@ -892,6 +893,10 @@ export interface ConsulIntentionMatchRequest {
 export interface ConsulIntentionExactRequest {
   source: string;
   destination: string;
+  sourceNamespace?: string;
+  destinationNamespace?: string;
+  sourcePartition?: string;
+  destinationPartition?: string;
 }
 export interface ConsulIntentionCheckRequest {
   source: string;
@@ -940,5 +945,5 @@ export interface ConsulExportedService {
   Service?: string;
   Namespace?: string;
   Partition?: string;
-  Consumers?: unknown[];
+  Consumers?: { Peers?: string[]; Partitions?: string[] };
 }
```

**File**: `crates/dbx-core/src/admin/consul/acl.rs` (modified, +35/-16)
```diff
@@ -1,3 +1,4 @@
+use std::collections::BTreeMap;
 use std::fmt;
 
 use reqwest::Method;
@@ -52,15 +53,15 @@ pub struct ConsulAclToken {
     pub local: bool,
     #[serde(default)]
     pub auth_method: String,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub policies: Vec<ConsulAclLink>,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub roles: Vec<ConsulAclLink>,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub service_identities: Vec<serde_json::Value>,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub node_identities: Vec<serde_json::Value>,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub templated_policies: Vec<serde_json::Value>,
     #[serde(default)]
     pub create_index: u64,
@@ -79,7 +80,7 @@ pub struct ConsulAclPolicy {
     pub description: String,
     #[serde(default)]
     pub rules: String,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub datacenters: Vec<String>,
     #[serde(default)]
     pub create_index: u64,
@@ -96,13 +97,13 @@ pub struct ConsulAclRole {
     pub name: String,
     #[serde(default)]
     pub description: String,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub policies: Vec<ConsulAclLink>,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub service_identities: Vec<serde_json::Value>,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub node_identities: Vec<serde_json::Value>,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub templated_policies: Vec<serde_json::Value>,
     #[serde(default)]
     pub create_index: u64,
@@ -170,6 +171,8 @@ pub struct ConsulAclTemplatedPolicy {
     pub template_name: String,
     #[serde(default)]
     pub schema: serde_json::Value,
+    #[serde(default)]
+    pub template: String,
 }
 
 #[derive(Clone, Serialize, Deserialize)]
@@ -268,9 +271,9 @@ pub async fn consul_acl_list_core(
         ConsulAclKind::BindingRule => {
             Ok(ConsulAclList::BindingRule(list(&client, "/v1/acl/binding-rules", "list ACL binding rules").await?))
         }
-        ConsulAclKind::TemplatedPolicy => Ok(ConsulAclList::TemplatedPolicy(
-            list(&client, "/v1/acl/templated-policies", "list ACL templated policies").await?,
-        )),
+        ConsulAclKind::TemplatedPolicy => {
+            Ok(ConsulAclList::TemplatedPolicy(templated_policies(&client).await?.into_values().collect()))
+        }
     }
 }
 
@@ -282,10 +285,9 @@ pub async fn consul_acl_get_core(
 ) -> Result<ConsulAclItem, String> {
     let client = client_for_state(state, connection_id).await?;
     if kind == ConsulAclKind::TemplatedPolicy {
-        return list::<ConsulAclTemplatedPolicy>(&client, "/v1/acl/templated-policies", "list ACL templated policies")
+        return templated_policies(&client)
             .await?
-            .into_iter()
-            .find(|policy| policy.template_name == id)
+            .remove(id)
             .map(ConsulAclItem::TemplatedPolicy)
             .ok_or_else(|| "CONSUL_ACL_NOT_FOUND: Templated policy not found".to_string());
     }
@@ -422,6 +424,12 @@ pub async fn consul_acl_references_core(
     Ok(result)
 }
 
+/// The policies that Consul makes from a name, by the name of their template.
+async fn templated_policies(client: &ConsulClient) -> Result<BTreeMap<String, ConsulAclTemplatedPolicy>, String> {
+    let url = client.api_url("/v1/acl/templated-policies")?;
+    client.request_json(Method::GET, url, None::<&()>, true, "list ACL templated policies").await
+}
+
 async fn list<T: serde::de::DeserializeOwned>(
     client: &ConsulClient,
     path: &str,
@@ -528,6 +536,17 @@ fn item_path(kind: ConsulAclKind, id: &str) -> Result<String, String> {
 #[cfg(test)]
 mod tests {
     use super::*;
+
+    #[test]
+    fn lists_that_consul_leaves_out_are_empty() {
+        let policy: ConsulAclPolicy =
+            serde_json::from_value(serde_json::json!({"Name": "a", "Datacenters": null})).unwrap();
+        assert!(policy.datacenters.is_empty());
+        let token: ConsulAclToken =
+            serde_json::from_value(serde_json::json!({"AccessorID": "a", "Policies": null, "Roles": null})).unwrap();
+        assert!(token.policies.is_empty() && token.roles.is_empty());
+    }
+
     #[test]
     fn acl_paths_are_safe() {
         assert_eq!(item_path(ConsulAclKind::Policy, "team/a").unwrap(), "/v1/acl/policy/team%2Fa");
```

**File**: `crates/dbx-core/src/admin/consul/agent.rs` (modified, +14/-14)
```diff
@@ -53,7 +53,7 @@ pub struct ConsulAgentMember {
     pub addr: String,
     #[serde(default)]
     pub port: u16,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub tags: BTreeMap<String, String>,
     #[serde(default)]
     pub status: u8,
@@ -87,7 +87,7 @@ pub struct ConsulAgentMetric {
     pub name: String,
     #[serde(default)]
     pub value: f64,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub labels: BTreeMap<String, String>,
 }
 
@@ -96,11 +96,11 @@ pub struct ConsulAgentMetric {
 pub struct ConsulAgentMetrics {
     #[serde(default)]
     pub timestamp: String,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub gauges: Vec<ConsulAgentMetric>,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub counters: Vec<ConsulAgentMetric>,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub samples: Vec<ConsulAgentMetric>,
 }
 
@@ -113,15 +113,15 @@ pub struct ConsulAgentService {
     pub id: String,
     #[serde(default)]
     pub service: String,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub tags: Vec<String>,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub meta: BTreeMap<String, String>,
     #[serde(default)]
     pub port: u16,
     #[serde(default)]
     pub address: String,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub tagged_addresses: BTreeMap<String, ConsulServiceAddress>,
     #[serde(default)]
     pub weights: ConsulServiceWeights,
@@ -143,9 +143,9 @@ pub struct ConsulAgentServiceRegistration {
     pub weights: ConsulServiceWeights,
     pub kind: String,
     pub enable_tag_override: bool,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub tagged_addresses: BTreeMap<String, ConsulServiceAddress>,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub ports: Vec<ConsulAgentServicePort>,
     pub proxy: Option<ConsulAgentProxyRegistration>,
     #[serde(default)]
@@ -176,15 +176,15 @@ pub struct ConsulAgentProxyRegistration {
     pub destination_service_id: String,
     pub local_service_address: String,
     pub local_service_port: u16,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub local_service_ports: Vec<String>,
     #[serde(default)]
     pub local_service_socket_path: String,
     #[serde(default)]
     pub mode: String,
     #[serde(default)]
     pub transparent_proxy: Option<ConsulAgentTransparentProxy>,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub config: BTreeMap<String, serde_json::Value>,
     pub upstreams: Vec<ConsulAgentUpstream>,
     #[serde(default)]
@@ -210,7 +210,7 @@ pub struct ConsulAgentMeshGateway {
 #[serde(rename_all = "camelCase")]
 pub struct ConsulAgentExpose {
     pub checks: bool,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub paths: Vec<ConsulAgentExposePath>,
 }
 
@@ -245,7 +245,7 @@ pub struct ConsulAgentUpstream {
     pub datacenter: String,
     #[serde(default)]
     pub mesh_gateway: Option<ConsulAgentMeshGateway>,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub config: BTreeMap<String, serde_json::Value>,
 }
 
```

**File**: `crates/dbx-core/src/admin/consul/catalog.rs` (modified, +29/-10)
```diff
@@ -38,7 +38,7 @@ pub struct ConsulCatalogNode {
     pub datacenter: String,
     #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub tagged_addresses: BTreeMap<String, String>,
-    #[serde(default, deserialize_with = "super::health::null_as_default")]
+    #[serde(default, alias = "Meta", deserialize_with = "super::health::null_as_default")]
     pub node_meta: BTreeMap<String, String>,
     #[serde(default)]
     pub create_index: u64,
@@ -57,25 +57,25 @@ pub struct ConsulCatalogServiceNode {
     pub address: String,
     #[serde(default)]
     pub datacenter: String,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub tagged_addresses: BTreeMap<String, String>,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub node_meta: BTreeMap<String, String>,
     #[serde(default)]
     pub service_kind: String,
     #[serde(default, rename = "ServiceID", alias = "ServiceId")]
     pub service_id: String,
     #[serde(default)]
     pub service_name: String,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub service_tags: Vec<String>,
     #[serde(default)]
     pub service_address: String,
     #[serde(default)]
     pub service_port: u16,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub service_meta: BTreeMap<String, String>,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub service_tagged_addresses: BTreeMap<String, ConsulServiceAddress>,
     #[serde(default)]
     pub service_weights: ConsulServiceWeights,
@@ -120,13 +120,13 @@ pub struct ConsulCatalogService {
     pub id: String,
     #[serde(default)]
     pub service: String,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub tags: Vec<String>,
     #[serde(default)]
     pub address: String,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub tagged_addresses: BTreeMap<String, ConsulServiceAddress>,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub meta: BTreeMap<String, String>,
     #[serde(default)]
     pub port: u16,
@@ -138,7 +138,7 @@ pub struct ConsulCatalogService {
 #[serde(rename_all = "PascalCase")]
 pub struct ConsulNodeServices {
     pub node: ConsulCatalogNode,
-    #[serde(default)]
+    #[serde(default, deserialize_with = "super::health::null_as_default")]
     pub services: BTreeMap<String, ConsulCatalogService>,
 }
 
@@ -272,6 +272,25 @@ pub async fn consul_catalog_node_services_core(
 mod tests {
     use super::*;
 
+    #[test]
+    fn what_was_registered_without_a_map_or_a_list_has_an_empty_one() {
+        let node: ConsulCatalogServiceNode = serde_json::from_str(
+            r#"{"Node": "external", "TaggedAddresses": null, "NodeMeta": null, "ServiceTags": null, "ServiceMeta": null, "ServiceTaggedAddresses": null}"#,
+        )
+        .unwrap();
+        assert!(node.tagged_addresses.is_empty() && node.service_tags.is_empty());
+        let service: ConsulCatalogService =
+            serde_json::from_str(r#"{"Service": "external", "Tags": null, "Meta": null, "TaggedAddresses": null}"#)
+                .unwrap();
+        assert!(service.tags.is_empty() && service.meta.is_empty());
+    }
+
+    #[test]
+    fn a_node_has_its_metadata_by_the_name_of_either_endpoint() {
+        let node: ConsulCatalogNode = serde_json::from_str(r#"{"Node": "a", "Meta": {"rack": "b"}}"#).unwrap();
+        assert_eq!(node.node_meta["rack"], "b");
+    }
+
     #[test]
     fn consul_acronym_ids_deserialize_without_becoming_empty() {
         let instance: ConsulCatalogServiceNode = serde_json::from_value(serde_json::json!({
```

#### Recent Merged Pull Requests:
- **PR #18771** (2027-01-01): docs(windows): 说明内网升级时复用 WebView2 的条件与选包方法 (#16317) (@Evvvvvvvan)
- **PR #18759** (2027-01-01): 避免Vertica连续执行多条查询时保留前一结果集游标 (#12287) (@Evvvvvvvan)
- **PR #18739** (2027-01-01): fix(dameng): read the name of a primary key on DM6 (@t8y2)
- **PR #18737** (2027-01-01): fix(import): reload the previews of a batch when the CSV guard changes (@t8y2)
- **PR #18723** (2027-01-01): fix(transfer): keep NULL in new ClickHouse tables (@t8y2)
- **PR #18721** (2027-01-01): fix(transfer): keep decimals, unsigned integers and zoned times in ClickHouse (@t8y2)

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

## X. mysql): keep idle tabs working after their session pool is replac…

**RULE**:
When implementing operations in `crates/dbx-core/src/connection/mod.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in t8y2/dbx. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4b83209b`: mysql): keep idle tabs working after their session pool is replac…. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/dbx-core/src/connection/mod.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// One marker per tab pool generation. The checkout and its logical session
/// share it, so detaching a pool cannot erase evidence of a lost transaction
/// or let late cleanup from an old checkout modify the replacement.
#[derive(Debug)]
pub(crate) struct MysqlTransactionMarker {
    preserved: Arc<AtomicBool>,
    // Held until settlement or cancellation. The session keeps only a weak
    // reference, so abandoning a query cannot permanently block the tab.
    pending: Option<Arc<()>>,
}

#[derive(Clone)]
pub(crate) struct PoolGeneration(Arc<()>);

impl PoolGeneration {
    fn owns(&self, publication: &PoolPublication) -> bool {
        Arc::ptr_eq(&self.0, &publication.identity)
    }
}

impl MysqlTransactionMarker {
    pub(crate) fn is_preserved(&self) -> bool {
        self.preserved.load(Ordering::Acquire)
    }

    pub(crate) fn set_preserved(&self, preserved: bool) {
        self.preserved.store(preserved, Ordering::Release);
    }
}

    mysql_transaction: Option<Arc<AtomicBool>>,
    fn new(pool: &PoolKind) -> Self {
            mysql_transaction: matches!(pool, PoolKind::Mysql(pool, _) if pool.is_client_session_pool())
                .then(Arc::default),
    fn own
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    fn new() -> Self {
        self.publications.insert(pool_key.clone(), PoolPublication::new());
    /// Pool keys whose tab-scoped MySQL connection holds a transaction the user
    /// opened explicitly and DBX deliberately kept open
    /// (`preserve_explicit_transaction`). Keeping it here — not on the driver
    /// connection — makes the state die with the pool: a reconnect, a rebuilt
    /// pool, or a closed tab can never inherit a transaction that no longer
    /// exists.
    mysql_preserved_transactions: Arc<RwLock<HashSet<String>>>,
    /// Physical identity and last requested database of a logical MySQL tab.
    /// The same set as [`AppState::mysql_preserved_transactions`]. Every detach
    /// path (including `ClientSessionPoolCleanupGuard`'s `Drop`, which never
    /// reaches `AppState`) has to clear the marker together with the pool:
    /// otherwise a pool rebuilt under the same key would read a stale
    /// `already_preserved` and keep a leftover transaction the way #9479
    /// described, even with the opt-in turned off.
    mysql_preserved_transactions: Arc<RwLock<HashSet<String>>>,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4b83209b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
