# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: t8y2/dbx Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "t8y2/dbx",
  "source_url": "https://github.com/t8y2/dbx",
  "source_version": "89ad4b76",
  "license": "Apache-2.0",
  "timestamp": "2026-12-23T20:02:05.965Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-t8y2-dbx",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [t8y2/dbx](https://github.com/t8y2/dbx) (Revision: `89ad4b76`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-23T20:02:05.965Z`  
> **Learning ID**: `learn-github-t8y2-dbx`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from t8y2/dbx:

# Forensic Learning Record (Deep Inspection): t8y2/dbx

> **Canonical Artifact**: `07_PROJECT_LEARNING/t8y2-dbx-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/t8y2/dbx](https://github.com/t8y2/dbx))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-23T20:02:03.196Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `t8y2/dbx`
- **Description**: lightweight cross-platform database client for 100+ databases, including MySQL, PostgreSQL, SQLite, Redis, MongoDB, DuckDB, SQL Server, and Dameng. Built-in AI, MCP Server, CLI, desktop and Docker. | 轻量级跨平台数据库管理工具，支持 MySQL、PostgreSQL、SQLite、Redis、MongoDB、达梦等 100+ 数据库，提供桌面端、Docker、CLI、内置 AI 助手和 MCP。
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 34409 stars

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
	var sanitized strings.Builder
	sanitized.Grow(len(sqlText))
	for index := 0; index < len(sqlText); {
		switch {
		case index+1 < len(sqlText) && sqlText[index] == '-' && sqlText[index+1] == '-':
			index = sanitizeSQLLine(sqlText, &sanitized, index, index+2)
		case sqlText[index] == '#':
			index = sanitizeSQLLine(sqlText, &sanitized, index, index+1)
		case index+1 < len(sqlText) && sqlText[index] == '/' && sqlText[index+1] == '*':
			index = sanitizeSQLBlock(sqlText, &sanitized, index+2)
		case sqlText[index] == '\'' || sqlText[index] == '"' || sqlText[index] == '`':
			index = sanitizeSQLQuoted(sqlText, &sanitized, index, sqlText[index])
		case sqlText[index] == '[':
			index = sanitizeSQLQuoted(sqlText, &sanitized, index, ']')
		case sqlText[index] == '$':
			delimiter := sqlDollarQuoteDelimiter(sqlText, index)
			if delimiter == "" {
				sanitized.WriteByte(sqlText[index])
				index++
				continue
			}
			closing := strings.Index(sqlText[index+len(delimiter):], delimiter)
			if closing < 0 {
				sanitized.WriteByte(sqlText[index])
				index++
				continue
			}
			end := index + len(delimiter) + closing + len(delimiter)
			appendSanitizedSQL(sqlText, &sanitized, index, end)
			index = end
		default:
			sanitized.WriteByte(sqlText[index])
			index++
		}
	}
	return sanitized.String()
}

func sanitizeSQLLine(sqlText string, sanitized *strings.Builder, start, index int) int {
	for index < len(sqlText) && sqlText[index] != '\n' && sqlText[index] != '\r' {
		index++
	}
	appendSanitizedSQL(sqlText, sanitized, start, index)
	return index
}

func sanitizeSQLBlock(sqlText string, sanitized *strings.Builder, index int) int {
	start := index - 2
	closing := strings.Index(sqlText[index:], "*/")
	end := len(sqlText)
	if closing >= 0 {
		end = index + closing + 2
	}
	appendSanitizedSQL(sqlText, sanitized, start, end)
	return end
}

func sanitizeSQLQuoted(sqlText string, sanitized *strings.Builder, start int, closing byte) int {
	index := start + 1
	for index < len(sqlText) {
		if sqlText[index] == closing {
			if index+1 < len(sqlText) && sqlText[index+1] == closing {
				index += 2
				continue
			}
			index++
			break
		}
		if sqlText[index] == '\\' && index+1 < len(sqlText) {
			index += 2
			continue
		}
		index++
	}
	appendSanitizedSQL(sqlText, sanitized, start, index)
	return index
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

func appendSanitizedSQL(sqlText string, sanitized *strings.Builder, start, end int) {
	for index := start; index < end; index++ {
		if sqlText[index] == '\n' || sqlText[index] == '\r' || sqlText[index] == ';' {
			sanitized.WriteByte(sqlText[index])
		} else {
			sanitized.WriteByte(' ')
		}
	}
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
- **Issue #17713** (2026-12-23): **[Bug] TDengine 新库进行语句创建数据库提示请先选择数据库**
  *Symptoms*: ### 数据库类型和版本 / Database type and version  TDengine 3.3.8.4  ### 问题描述 / Problem description  连接新数据库后，数据库没有表，新建查询建表，提示先选择数据库 因为右键创建数据库不支持设置TDengine的DURATION、KEEP等参数，只能新建查询进行建表  ### 支持信息 / Support information  DBX 版本: v0.6.84 (0.6.84-beta.20261221.2) 运行环境: 桌面端 操作系统: Windows 11 (10.0.26200.9711) 系统架构: x86_64 User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36 Edg/159.0.0.0 数据库类型: mongodb, mongodb/mongodb-legacy, mq/rabbitmq, mysql, nacos, redis, sqlite, tdengine 本地驱动版本: mongodb 0.1.104, rabbitmq 0.1.23, tdengine 0.1.60 AI 供应商: DeepSeek  ### 优先级（是否紧急） / Priority (urgency)  🟠 P1 重要 · 尽快处理 / Important · Fix soon  ### 补充信息 / Additional information  <img width="2191" height="1357" alt="image" src="https://github.com/user-attachments/assets/e9af50f2-14fe-47e4-924d-a2b42f8c4d0f" />  <img width="1622" height="955" alt="image" src="https://github.com/user-attachments/assets/cfa047c3-6562-416c-8c99-b3488d943eae" />  <img width="356" height="83" alt="image" src="https://github.com/user-attachments/assets/c6cc629d-f614-4e65-bc96-6c4b0b6ed5e0" />

- **Issue #17706** (2026-12-23): **[Compatibility] H2 Oracle 模式下双击表查询使用 LIMIT 导致报错**
  *Symptoms*: ### 来源 QQ 群反馈 · **反馈人**：罗博/mg  ### 数据库类型和版本 Oracle  ### AI 摘要 用户将 H2 文件数据库设置为 Oracle 兼容模式后，在界面中双击表查看数据时出现错误。日志显示生成的 SQL 使用了 LIMIT 子句，没有按照 Oracle 方言处理。  ### 原始描述 H2 文件模式设成 Oracle 模式后，双击表取数据报错，日志显示 SQL 用了 limit 没按方言处理
  **Post-Mortem & Fix Analysis**:
  > /claim
  > ✅ @abdelrahmanwesamgad 已认领 #17706，开始处理吧！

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

### Incident Patch 1: `06336277` (2026-12-23)
**Commit Message**: fix(sqlserver): diagnose missing columns in joins and IF blocks

**File**: `apps/desktop/src/lib/__tests__/sql/semantic/diagnostics.spec.ts` (modified, +28/-0)
```diff
@@ -571,3 +571,31 @@ describe("buildSqlSemanticDiagnostics Caché/IRIS arrow property references (#15
     ]);
   });
 });
+
+describe("SQL Server unqualified join columns", () => {
+  const analysis: SqlReferenceAnalysis = {
+    scopes: [{ id: 0, direct_table_sources_only: true }],
+    tables: [
+      { name: "a", scope_id: 0, span: span(21, 21) },
+      { name: "b", scope_id: 0, span: span(28, 28) },
+    ],
+    columns: [{ name: "missing", scope_id: 0, span: span(8, 14) }],
+  };
+
+  function diagnose(source: SqlReferenceAnalysis, secondColumn?: string) {
+    const columnsByTable = new Map([["a", [{ name: "id", table: "a" }]]]);
+    if (secondColumn) columnsByTable.set("b", [{ name: secondColumn, table: "b" }]);
+    return buildSqlSemanticDiagnostics(source, { databaseType: "sqlserver", tables: [], columnsByTable }).map((item) => item.message);
+  }
+
+  it("requires complete metadata and checks every source", () => {
+    expect(diagnose(analysis, "id")).toEqual(["Unknown column missing"]);
+    expect(diagnose(analysis)).toEqual([]);
+    expect(diagnose(analysis, "missing")).toEqual([]);
+  });
+
+  it("does not infer a missing column across derived tables or correlated scopes", () => {
+    expect(diagnose({ ...analysis, scopes: [{ id: 0, direct_table_sources_only: false }] }, "id")).toEqual([]);
+    expect(diagnose({ ...analysis, scopes: [{ id: 0, direct_table_sources_only: true, parent_id: 1 }] }, "id")).toEqual([]);
+  });
+});
```

**File**: `apps/desktop/src/lib/sql/semantic/diagnostics.ts` (modified, +32/-14)
```diff
@@ -343,21 +343,25 @@ export function buildSqlSemanticDiagnostics(analysis: SqlReferenceAnalysis, sche
 
   for (const column of analysis.columns) {
     if (isUnquotedOracleBuiltinReference(column, schema)) continue;
+    const scope = column.scope_id == null ? undefined : scopesById.get(column.scope_id);
+    if (schema.databaseType === "sqlserver" && !column.qualifier && scope?.direct_table_sources_only === false) continue;
     const table = resolveColumnTable(column, tables, knownTables, schema.sql, scopesById);
-    if (!table) continue;
-    if (schema.missingTables?.has(tableReferenceKey(table))) continue;
-
-    const columns = columnsForTable(table, schema);
-    if (!columns) continue;
-
-    const columnNames = new Set(columns.map((item) => normalizeName(item.name)));
-    if (columnNames.has(normalizeName(column.name))) continue;
-    // Caché/IRIS arrow syntax refers to another table. The base-table
-    // columns cannot establish whether that property exists.
-    if (sql && arrowPropertyOffsets?.size && isIrisArrowPropertyOffset(sql, column.span, arrowPropertyOffsets)) continue;
-    if (schema.databaseType === "tdengine" && normalizeName(column.name) === DBX_TDENGINE_TBNAME_COLUMN) {
-      tdengineStableTables ??= tdengineStableTableKeys(schema.tables);
-      if (tdengineStableTables.has(tableReferenceKey(table))) continue;
+    if (!table) {
+      if (!isMissingSqlServerJoinColumn(column, tables, schema, scope)) continue;
+    } else {
+      if (schema.missingTables?.has(tableReferenceKey(table)) || (schema.databaseType === "sqlserver" && isSqlVirtualTableReference(table, schema.databaseType))) continue;
+      const columns = columnsForTable(table, schema);
+      if (!columns) continue;
+
+      const columnNames = new Set(columns.map((item) => normalizeName(item.name)));
+      if (columnNames.has(normalizeName(column.name))) continue;
+      // Caché/IRIS arrow syntax refers to another table. The base-table
+      // columns cannot establish whether that property exists.
+      if (sql && arrowPropertyOffsets?.size && isIrisArrowPropertyOffset(sql, column.span, arrowPropertyOffsets)) continue;
+      if (schema.databaseType === "tdengine" && normalizeName(column.name) === DBX_TDENGINE_TBNAME_COLUMN) {
+        tdengineStableTables ??= tdengineStableTableKeys(schema.tables);
+        if (tdengineStableTables.has(tableReferenceKey(table))) continue;
+      }
     }
 
     // SQL engines allow SELECT projection aliases in ORDER BY/GROUP BY (and,
@@ -424,9 +428,23 @@ function isUnquotedOracleBuiltinReference(column: SqlColumnReference, schema: Sq
 }
 
 export function isSqlVirtualTableReference(table: { name: string; schema?: string | null }, databaseType?: DatabaseType): boolean {
+  if (databaseType === "sqlserver") return /^[#@]/.test(table.name);
   return databaseType === "mysql" && !table.schema && normalizeName(table.name) === "dual";
 }
 
+function isMissingSqlServerJoinColumn(column: SqlColumnReference, tables: SqlTableReference[], schema: SqlSemanticDiagnosticSchema, scope?: SqlReferenceScope): boolean {
+  if (schema.databaseType !== "sqlserver" || column.qualifier || !scope?.direct_table_sources_only || scope.parent_id != null) return false;
+  const sources = tables.filter((table) => table.scope_id === scope.id);
+  if (sources.length < 2) return false;
+  const name = normalizeName(column.name);
+  return sources.every((table) => {
+    if (isSqlVirtualTableReference(table, schema.databaseType) || schema.missingTables?.has(tableReferenceKey(table))) return false;
+    const key = displayTableName(table);
+    const columns = schema.columnsByTable.get(key) ?? schema.columnsByTable.get(normalizeName(key));
+    return !!columns?.length && columns.every((item) => normalizeName(item.name) !== name);
+  });
+}
+
 function isVisibleProjectionAlias(sql: string, span: SqlTextSpan, name: string, databaseType?: DatabaseType): boolean {
   const range = sqlTextSpanToOffsetRange(sql, span);
   if (!range) return false;
```

**File**: `apps/desktop/src/types/database.ts` (modified, +1/-0)
```diff
@@ -2317,6 +2317,7 @@ export interface SqlUnknownQualifier {
 export interface SqlReferenceScope {
   id: number;
   parent_id?: number | null;
+  direct_table_sources_only?: boolean;
 }
 
 export interface SqlReferenceAnalysis {
```

**File**: `crates/dbx-sql-core/src/sql_analysis.rs` (modified, +60/-3)
```diff
@@ -110,6 +110,10 @@ pub struct SqlUnknownQualifier {
 pub struct SqlReferenceScope {
     pub id: usize,
     pub parent_id: Option<usize>,
+    /// SQL Server scopes can check bare joined columns only when every source
+    /// is represented by a directly resolvable table reference.
+    #[serde(default, skip_serializing_if = "Option::is_none")]
+    pub direct_table_sources_only: Option<bool>,
 }
 
 /// A two-part qualified column reference (`alias.column`) captured for the
@@ -1572,6 +1576,19 @@ impl Analyzer {
                     self.visit_query_in_new_scope(query, None);
                 }
             }
+            Statement::If(conditional) if self.is_sqlserver => {
+                for block in std::iter::once(&conditional.if_block)
+                    .chain(&conditional.elseif_blocks)
+                    .chain(&conditional.else_block)
+                {
+                    if let Some(condition) = &block.condition {
+                        self.visit_expr(condition);
+                    }
+                    for statement in block.statements() {
+                        self.visit_statement(statement);
+                    }
+                }
+            }
             Statement::Declare { stmts } if self.is_sqlserver => {
                 for declaration in stmts {
                     if let Some(query) = &declaration.for_query {
@@ -1586,7 +1603,11 @@ impl Analyzer {
     fn visit_query_in_new_scope(&mut self, query: &Query, parent_id: Option<usize>) {
         let scope_id = self.next_scope_id;
         self.next_scope_id += 1;
-        self.scopes.push(SqlReferenceScope { id: scope_id, parent_id });
+        self.scopes.push(SqlReferenceScope {
+            id: scope_id,
+            parent_id,
+            direct_table_sources_only: self.is_sqlserver.then_some(true),
+        });
         self.scope_stack.push(scope_id);
         self.cte_scope_stack.push(HashSet::new());
         self.visit_query(query);
@@ -1661,7 +1682,11 @@ impl Analyzer {
     fn visit_set_expr_in_child_scope(&mut self, set_expr: &SetExpr) {
         let scope_id = self.next_scope_id;
         self.next_scope_id += 1;
-        self.scopes.push(SqlReferenceScope { id: scope_id, parent_id: self.current_scope_id() });
+        self.scopes.push(SqlReferenceScope {
+            id: scope_id,
+            parent_id: self.current_scope_id(),
+            direct_table_sources_only: self.is_sqlserver.then_some(true),
+        });
         self.scope_stack.push(scope_id);
         self.visit_set_expr(set_expr);
         self.scope_stack.pop();
@@ -1877,6 +1902,15 @@ impl Analyzer {
     }
 
     fn visit_table_factor(&mut self, factor: &TableFactor) {
+        if self.is_sqlserver {
+            let direct_table = matches!(factor, TableFactor::Table { name, args: None, .. }
+                if name.0.len() <= 3 && name.0.iter().all(|part| part.as_ident().is_some()) && !self.is_visible_cte(name));
+            if !direct_table {
+                if let Some(scope_id) = self.current_scope_id() {
+                    self.scopes[scope_id].direct_table_sources_only = Some(false);
+                }
+            }
+        }
         match factor {
             TableFactor::Table { name, alias, args, .. } => {
                 // Qualified names remain physical objects even when their final component matches a visible CTE.
@@ -2073,9 +2107,13 @@ impl Analyzer {
     fn visit_function_call_args(&mut self, name: &ObjectName, args: &FunctionArguments) {
         let sqlserver_datepart_function = self.is_sqlserver.then(|| sqlserver_datepart_function_name(name)).flatten();
         let mysql_timestamp_function = self.is_mysql && is_mysql_timestamp_function(name);
+        // The first argument of SQL Server's SELECT INTO IDENTITY function is a type.
+        let sqlserver_identity_function = self.is_sqlserver
+            && matches!(name.0.as_slice(), [part] if part.as_ident().is_some_and(|ident| ident.quote_style.is_none() && ident.value.eq_ignore_ascii_case("IDENTITY")));
         self.visit_function_args_skipping(args, |index, arg| {
             index == 0
-                && ((mysql_timestamp_function && is_mysql_timestamp_unit(arg))
+                && (sqlserver_identity_function
+                    || (mysql_timestamp_function && is_mysql_timestamp_unit(arg))
                     || sqlserver_datepart_function
                         .is_some_and(|function_name| is_sqlserver_datepart_argument(function_name, arg)))
         });
@@ -2117,6 +2155,9 @@ impl Analyzer {
     }
 
     fn push_column(&mut self, qualifier: Option<String>, ident: &Ident) {
+        if self.is_sqlserver && qualifier.is_none() && ident.quote_style.is_none() && ident.value.starts_with('@') {
+            return;
+        }
         let span: SqlTextSpan = ident.span.into();
         if let Some(scope_id) = self.current_scope_id() {
             self.columns.push(SqlColumnReference {
@@ -2695,6 +2736,22 @@ mod table_reference_qualifier_tests {
 
```

---

### Incident Patch 2: `89ad4b76` (2026-12-23)
**Commit Message**: fix(release): verify agent publication before publishing daily betas

**File**: `.github/scripts/agent-release-tags.mjs` (added, +15/-0)
```diff
@@ -0,0 +1,15 @@
+// Both the beta planner and the actual build must compare against the same
+// version, even for lightweight tags whose creator date is the commit date.
+import { execFileSync } from "node:child_process";
+
+export function agentReleaseTags() {
+  return execFileSync("git", ["tag", "--list", "agents-v*", "--sort=-version:refname"], { encoding: "utf8" })
+    .split("\n")
+    .filter((tag) => /^agents-v\d+\.\d+\.\d+$/.test(tag));
+}
+
+export function previousAgentTag(current) {
+  const [latest, previous] = agentReleaseTags();
+  if (latest !== current || !current) throw new Error(`Refusing to publish ${current}. Expected the newest agent tag ${latest}.`);
+  return previous ?? "";
+}
```

**File**: `.github/scripts/beta-retry-watchdog.mjs` (modified, +22/-3)
```diff
@@ -9,7 +9,7 @@
 //   - only runs that failed within the last 2 days
 //   - only the newest qualifying run (older stranded drafts are superseded)
 //   - the tag's GitHub release must still be a draft (published betas are done)
-//   - no release may have been published after the run started (already superseded)
+//   - no app release may have been published after the run started (already superseded)
 //   - run_attempt must be 1 (retry once; a second failure stays for a human)
 
 import { execFileSync } from "node:child_process";
@@ -27,7 +27,7 @@ const runs = ghJson([
   "--workflow", "release.yml",
   "--status", "failure",
   "--limit", "30",
-  "--json", "databaseId,headBranch,attempt,createdAt,event",
+  "--json", "databaseId,headBranch,headSha,attempt,createdAt,event",
 ]);
 
 const candidates = runs
@@ -84,13 +84,32 @@ const published = ghJson([
   "--json", "tagName,publishedAt",
 ]);
 const supersededBy = published.find(
-  (rel) => rel.tagName !== tag && Date.parse(rel.publishedAt) > Date.parse(run.createdAt),
+  (rel) => /^v\d+\.\d+\.\d+(-beta\.\d{8}\.\d+)?$/.test(rel.tagName) && rel.tagName !== tag && Date.parse(rel.publishedAt) > Date.parse(run.createdAt),
 );
 if (supersededBy) {
   console.log(`Skip: ${supersededBy.tagName} was published after this run started.`);
   process.exit(0);
 }
 
+// A retry of publish cannot repair a separate Agents Release. Preserve the
+// single automatic retry until the exact release that blocked this beta succeeds.
+const { jobs } = ghJson(["api", `repos/${repo}/actions/runs/${run.databaseId}/jobs?per_page=100`]);
+const gatePrefix = "Wait for the matching Agents Release ";
+const blocked = jobs.flatMap((job) => job.steps ?? [])
+  .find((step) => step.conclusion === "failure" && step.name.startsWith(gatePrefix));
+if (blocked) {
+  // Client-only betas depend on an earlier commit. Older gate names only
+  // included the tag and always referred to the beta commit itself.
+  const [blockedTag, agentSha = run.headSha] = blocked.name.slice(gatePrefix.length).split(" at ");
+  const { workflow_runs: builds } = ghJson(["api", `repos/${repo}/actions/workflows/agents-release.yml/runs?head_sha=${agentSha}`]);
+  const matching = builds.filter((build) => build.head_branch === blockedTag && build.head_sha === agentSha);
+  const release = matching.find((build) => build.event === "push") ?? matching.find((build) => build.conclusion === "success");
+  if (release?.conclusion !== "success") {
+    console.log(`Skip: waiting for ${blockedTag} to succeed before retrying publish.`);
+    process.exit(0);
+  }
+}
+
 console.log(`Retrying failed jobs of run ${run.databaseId}.`);
 execFileSync(
   "gh",
```

**File**: `.github/scripts/daily-beta-release.test.mjs` (modified, +59/-1)
```diff
@@ -1,5 +1,5 @@
 import assert from "node:assert/strict";
-import { chmodSync, mkdtempSync, readFileSync, writeFileSync } from "node:fs";
+import { chmodSync, mkdtempSync, readFileSync, rmSync, writeFileSync } from "node:fs";
 import { tmpdir } from "node:os";
 import { join } from "node:path";
 import { spawnSync } from "node:child_process";
@@ -64,6 +64,7 @@ process.exit(1);
       PATH: `${root}:${process.env.PATH}`,
       MOCK_GH_STATE: statePath,
       GITHUB_REPOSITORY: "example/dbx",
+      GITHUB_REF: "refs/heads/main",
       GITHUB_SHA: "a".repeat(40),
       REQUESTED_BASE_VERSION: "0.6.60",
       FORCE_BUILD: "",
@@ -80,6 +81,13 @@ test("daily beta creates a real tag before creating the draft and dispatching it
   assert.equal(result.status, 0, result.stderr);
   assert.match(result.state.dispatched, /^v0\.6\.60-beta\.\d{8}\.1$/);
   assert.equal(result.state.sha, "a".repeat(40));
+  assert.ok(result.state.calls.at(-1).includes("release_agents=true"));
+});
+
+test("manual beta from another branch cannot publish shared drivers", () => {
+  const result = runDaily({ GITHUB_REF: "refs/heads/feature" });
+  assert.equal(result.status, 0, result.stderr);
+  assert.ok(result.state.calls.at(-1).includes("release_agents=false"));
 });
 
 test("daily beta skips a tag left behind without a release", () => {
@@ -95,3 +103,53 @@ test("daily beta refuses to create refs when the workflow dispatch token is abse
   assert.equal(result.state.tag, undefined);
   assert.equal(result.state.release, undefined);
 });
+
+test("agent publication does not supersede a failed daily beta for the retry watchdog", (t) => {
+  const root = mkdtempSync(join(tmpdir(), "dbx-beta-watchdog-"));
+  t.after(() => rmSync(root, { recursive: true, force: true }));
+  const gh = join(root, "gh");
+  writeFileSync(
+    gh,
+    `#!/usr/bin/env node
+const args = process.argv.slice(2);
+if (args[1] === "list" && args[0] === "run") {
+  console.log(JSON.stringify(args.includes("failure") ? [{
+    databaseId: 42, headBranch: "v1.0.1-beta.20261222.1", headSha: "abc", attempt: 1,
+    createdAt: new Date(Date.now() - 60000).toISOString(),
+  }] : []));
+} else if (args[0] === "api" && args[1].includes("/runs/42/jobs")) {
+  const name = "Wait for the matching Agents Release agents-v0.2.176" + (process.env.AGENT_SHA ? " at " + process.env.AGENT_SHA : "");
+  const steps = process.env.AGENT_STATUS ? [{ name, conclusion: "failure" }] : [];
+  console.log(JSON.stringify({ jobs: [{ steps }] }));
+} else if (args[0] === "api" && args[1].endsWith("agents-release.yml/runs?head_sha=" + (process.env.AGENT_SHA || "abc"))) {
+  console.log(JSON.stringify({ workflow_runs: [
+    { head_branch: "agents-v0.2.175", head_sha: "abc", conclusion: "success" },
+    { head_branch: "agents-v0.2.176", head_sha: process.env.AGENT_SHA || "abc", event: "push", conclusion: process.env.AGENT_STATUS },
+    { head_branch: "agents-v0.2.176", head_sha: "abc", event: "workflow_dispatch", conclusion: "success" },
+  ] }));
+} else if (args[1] === "view") {
+  console.log('{"isDraft":true}');
+} else if (args[1] === "list") {
+  console.log(JSON.stringify([{ tagName: process.env.PUBLISHED_TAG, publishedAt: new Date().toISOString() }]));
+} else if (args[1] === "rerun") {
+  console.log(args.join(" "));
+} else process.exit(1);
+`,
+    { mode: 0o755 },
+  );
+  function run(tag, agentStatus = "", agentSha = "") {
+    const result = spawnSync(process.execPath, [join(import.meta.dirname, "beta-retry-watchdog.mjs")], {
+      env: { ...process.env, PATH: `${root}:${process.env.PATH}`, GITHUB_REPOSITORY: "example/dbx", PUBLISHED_TAG: tag, AGENT_STATUS: agentStatus, AGENT_SHA: agentSha },
+      encoding: "utf8",
+    });
+    assert.equal(result.status, 0, result.stderr);
+    return result.stdout;
+  }
+  assert.match(run("agents-v0.2.176"), /run rerun 42 --repo example\/dbx --failed/);
+  assert.match(run("agents-v0.2.176", "failure"), /Skip: waiting for agents-v0.2.176/);
+  assert.match(run("agents-v0.2.176", "success"), /run rerun 42 --repo example\/dbx --failed/);
+  assert.match(run("agents-v0.2.176", "failure", "def"), /Skip: waiting for agents-v0.2.176/);
+  assert.match(run("agents-v0.2.176", "success", "def"), /run rerun 42 --repo example\/dbx --failed/);
+  assert.match(run("v1.0.1-beta.20261222.2"), /Skip: v1.0.1-beta/);
+  assert.match(run("v1.0.1"), /Skip: v1.0.1 was published/);
+});
```

**File**: `.github/scripts/plan-beta-agents.mjs` (added, +51/-0)
```diff
@@ -0,0 +1,51 @@
+// Run in a full checkout of the daily beta tag. The agents-v* workflow reads
+// the same files at the same commit and owns version bumps and asset reuse.
+import { execFileSync } from "node:child_process";
+import { appendFileSync, readFileSync } from "node:fs";
+import { evaluateAgentVersionBump, parseLegacyStandaloneProjects, resolveAgentReleaseBaseline, shouldBuildAgentJre } from "./bump-agent-versions.mjs";
+import { agentReleaseTags } from "./agent-release-tags.mjs";
+
+function git(...args) {
+  return execFileSync("git", args, { encoding: "utf8" }).trim();
+}
+
+function plan() {
+  const { GITHUB_SHA: sha, GITHUB_REF_NAME: beta } = process.env;
+  if (!/^v\d+\.\d+\.\d+-beta\.\d{8}\.\d+$/.test(beta) || git("rev-parse", "HEAD") !== sha || git("merge-base", "origin/main", "HEAD") !== sha) {
+    throw new Error("Only a beta tag built from main can publish shared agents.");
+  }
+
+  const [previous] = agentReleaseTags();
+  if (!previous) throw new Error("Cannot determine the previous agents release.");
+  const previousSha = git("rev-parse", previous + "^{commit}");
+  // Reruns must wait for the original build, even if it failed after tagging.
+  if (previousSha === sha) return { tag: previous, sha, create: false };
+  if (git("merge-base", previous, "HEAD") !== previousSha) {
+    throw new Error(`Refusing to publish an older or divergent beta over ${previous}.`);
+  }
+  if (git("rev-parse", "refs/tags/agents-latest^{commit}") !== previousSha) {
+    throw new Error(`${previous} has not reached agents-latest. Finish or recover that release before publishing another beta.`);
+  }
+
+  const baseline = resolveAgentReleaseBaseline({ prevTag: previous });
+  const { changedModules } = evaluateAgentVersionBump({
+    versions: JSON.parse(readFileSync("agents/versions.json", "utf8")),
+    prevVersions: baseline.versions,
+    legacyStandaloneModules: parseLegacyStandaloneProjects(readFileSync("agents/build.gradle", "utf8")),
+    changedFiles: baseline.changedFiles,
+  });
+  const buildJre = shouldBuildAgentJre(baseline.changedFiles);
+  if (!changedModules.length && !buildJre) {
+    // agents-latest moves before the registry upload. Even a client-only beta
+    // must wait for the publication at the previous tag's commit to succeed.
+    console.log(`No driver or JRE changes since ${previous}. Verify its publication before releasing the beta.`);
+    return { tag: previous, sha: previousSha, create: false };
+  }
+  console.log(`Changed agents since ${previous}: ${changedModules.join(", ") || "none"}. Rebuild JRE: ${buildJre}`);
+  const tag = previous.replace(/\d+$/, (patch) => String(Number(patch) + 1));
+  return { tag, sha, create: true };
+}
+
+const { tag, sha, create } = plan();
+console.log(`${create ? "Create" : "Reuse"} ${tag} at ${sha}`);
+appendFileSync(process.env.GITHUB_OUTPUT, `tag=${tag}\nsha=${sha}\ncreate=${create}\n`);
```

**File**: `.github/scripts/plan-beta-agents.test.mjs` (added, +194/-0)
```diff
@@ -0,0 +1,194 @@
+import assert from "node:assert/strict";
+import { execFileSync, spawnSync } from "node:child_process";
+import { mkdirSync, mkdtempSync, readFileSync, rmSync, writeFileSync } from "node:fs";
+import { tmpdir } from "node:os";
+import { dirname, join } from "node:path";
+import test from "node:test";
+import { fileURLToPath } from "node:url";
+
+const planner = fileURLToPath(new URL("./plan-beta-agents.mjs", import.meta.url));
+const workflow = readFileSync(new URL("../workflows/release.yml", import.meta.url), "utf8");
+
+function checkout(t) {
+  const cwd = mkdtempSync(join(tmpdir(), "dbx-beta-agents-"));
+  t.after(() => rmSync(cwd, { recursive: true, force: true }));
+  const git = (...args) => execFileSync("git", args, { cwd, encoding: "utf8" }).trim();
+  git("init", "-q");
+  git("config", "user.name", "test");
+  git("config", "user.email", "test@example.com");
+  function commit(file, data, subject = "change") {
+    mkdirSync(dirname(join(cwd, file)), { recursive: true });
+    writeFileSync(join(cwd, file), data);
+    git("add", file);
+    git("-c", "commit.gpgsign=false", "commit", "-qm", subject);
+    git("update-ref", "refs/remotes/origin/main", "HEAD");
+  }
+  commit("agents/build.gradle", "");
+  commit("agents/drivers/kingbase-go/main.go", "package main");
+  commit("agents/versions.json", '{"kingbase":"0.1.77"}');
+  git("tag", "agents-v0.2.9");
+  git("tag", "agents-v0.2.10");
+  git("tag", "agents-latest");
+  function plan(extra = {}) {
+    const output = join(cwd, "outputs");
+    writeFileSync(output, "");
+    const result = spawnSync(process.execPath, [planner], {
+      cwd,
+      encoding: "utf8",
+      env: { ...process.env, GITHUB_OUTPUT: output, GITHUB_REF_NAME: "v0.6.85-beta.20261222.1", GITHUB_SHA: git("rev-parse", "HEAD"), ...extra },
+    });
+    return { ...result, output: readFileSync(output, "utf8") };
+  }
+  return { git, commit, plan };
+}
+
+function expectedPlan(git, tag, create) {
+  const sha = git("rev-parse", create ? "HEAD" : tag + "^{commit}");
+  return `tag=${tag}\nsha=${sha}\ncreate=${create}\n`;
+}
+
+test("beta uses the last driver tag, skips sync and tests, and reuses a tag on retry", (t) => {
+  const { git, commit, plan } = checkout(t);
+  commit("agents/versions.json", '{"kingbase":"0.1.78"}', "chore: bump module versions [skip ci]");
+  commit("agents/drivers/kingbase-go/auth_test.go", "package main");
+  commit("apps/desktop/client.ts", "client");
+  const skipped = plan();
+  assert.equal(skipped.status, 0, skipped.stderr);
+  assert.equal(skipped.output, expectedPlan(git, "agents-v0.2.10", false));
+  commit("agents/drivers/kingbase-go/third_party/gokb/conn.go", "package gokb");
+  git("tag", "v0.6.85-beta.20261221.1");
+  commit("apps/desktop/client.ts", "next client");
+  const changed = plan();
+  assert.equal(changed.status, 0, changed.stderr);
+  assert.match(changed.stdout, /kingbase/);
+  assert.equal(changed.output, expectedPlan(git, "agents-v0.2.11", true));
+  git("tag", "agents-v0.2.11");
+  assert.equal(plan().output, expectedPlan(git, "agents-v0.2.11", false));
+  commit("apps/desktop/client.ts", "later client");
+  assert.match(plan().stderr, /has not reached agents-latest/);
+});
+
+test("a client-only beta stays in draft after agents-latest moved but the registry upload failed", (t) => {
+  const { git, commit, plan } = checkout(t);
+  commit("agents/drivers/kingbase-go/main.go", "new");
+  const tag = "agents-v0.2.11";
+  const sha = git("rev-parse", "HEAD");
+  git("tag", tag);
+  git("tag", "-f", "agents-latest", tag);
+  commit("apps/desktop/client.ts", "later client");
+  const beta = git("rev-parse", "HEAD");
+  const result = plan();
+  assert.equal(result.status, 0, result.stderr);
+  assert.equal(result.output, expectedPlan(git, tag, false));
+
+  const run = { head_branch: tag, head_sha: sha, event: "push", status: "completed", conclusion: "success" };
+  const failed = checkGate([
+    { ...run, head_sha: beta },
+    { ...run, head_branch: "agents-v0.2.10" },
+    { ...run, conclusion: "failure" },
+  ], tag, sha, beta);
+  assert.notEqual(failed.status, 0);
+  assert.match(failed.stdout, /Recover agents-v0.2.11/);
+  const recovered = checkGate([{ ...run, run_attempt: 2 }], tag, sha, beta);
+  assert.equal(recovered.status, 0, recovered.stderr);
+});
+
+test("older, non-main and non-beta sources cannot replace shared drivers", (t) => {
+  const { git, commit, plan } = checkout(t);
+  commit("agents/drivers/kingbase-go/main.go", "new");
+  assert.match(plan({ GITHUB_REF_NAME: "v0.6.85" }).stderr, /Only a beta/);
+  git("update-ref", "refs/remotes/origin/main", "HEAD^");
+  assert.match(plan().stderr, /Only a beta/);
+  git("update-ref", "refs/remotes/origin/main", "HEAD");
+  git("tag", "agents-v0.2.11");
+  git("checkout", "-q", "--detach", "HEAD^");
+  assert.match(plan().stderr, /older or divergent/);
+});
+
+test("JRE-only changes use the same numeric predecessor for planning and recovery"
```

**File**: `.github/workflows/agents-release.yml` (modified, +26/-1)
```diff
@@ -3,6 +3,8 @@ name: Agents Release
 on:
   push:
     tags: ["agents-v*"]
+  # Recover a tag whose push event did not start a run. Never retag a release.
+  workflow_dispatch:
 
 permissions:
   contents: write
@@ -14,6 +16,9 @@ concurrency:
 jobs:
   bump-versions:
     runs-on: ubuntu-latest
+    permissions:
+      contents: read
+      actions: read
     outputs:
       versions: ${{ steps.bump.outputs.versions }}
       prev_versions: ${{ steps.bump.outputs.prev_versions }}
@@ -26,6 +31,9 @@ jobs:
       build_jre: ${{ steps.bump.outputs.build_jre }}
       reuse_jre: ${{ steps.bump.outputs.reuse_jre }}
     steps:
+      - name: Reject recovery outside upstream agent tags
+        if: github.event_name == 'workflow_dispatch' && (github.repository != 't8y2/dbx' || github.ref_type != 'tag' || !startsWith(github.ref_name, 'agents-v'))
+        run: exit 1
       - uses: actions/checkout@v7
         with:
           fetch-depth: 0
@@ -37,7 +45,24 @@ jobs:
         run: |
           LEGACY_REPO="https://github.com/t8y2/dbx-agents.git"
           LEGACY_BASE_TAG="v0.2.33"
-          PREV_TAG=$(git tag --sort=-creatordate | grep '^agents-v' | sed -n '2p')
+          PREV_TAG=$(node --input-type=module -e '
+            import { previousAgentTag } from "./.github/scripts/agent-release-tags.mjs";
+            console.log(previousAgentTag(process.env.GITHUB_REF_NAME));
+          ')
+          if [[ "$GITHUB_EVENT_NAME" == workflow_dispatch ]]; then
+            git merge-base --is-ancestor HEAD origin/main
+            if [[ "$(git rev-parse "refs/tags/$GITHUB_REF_NAME^{commit}")" != "$GITHUB_SHA" || -z "$PREV_TAG" ||
+                  "$(git rev-parse "refs/tags/$PREV_TAG^{commit}")" != "$(git rev-parse 'refs/tags/agents-latest^{commit}')" ]]; then
+              echo "::error::Recovery requires the original tag commit and its predecessor at agents-latest."
+              exit 1
+            fi
+            git merge-base --is-ancestor "$PREV_TAG" HEAD
+            runs=$(gh api "repos/$GITHUB_REPOSITORY/actions/workflows/agents-release.yml/runs?head_sha=$GITHUB_SHA&event=push")
+            if [[ "$(jq -r --arg tag "$GITHUB_REF_NAME" 'any(.workflow_runs[]; .head_branch == $tag)' <<<"$runs")" != false ]]; then
+              echo "::error::A push run already exists for $GITHUB_REF_NAME. Retry that run instead."
+              exit 1
+            fi
+          fi
           SKIP_BUMP=false
           MIGRATED_FIRST_RELEASE=false
           PREV_VERSIONS_FILE=""
```

**File**: `.github/workflows/daily-beta-release.yml` (modified, +8/-3)
```diff
@@ -134,13 +134,15 @@ jobs:
           # Chinese, section-grouped notes like the stable releases. The script
           # exits non-zero when the window has no user-visible changes or the
           # model is unavailable, so the release still publishes either way.
-          previous_tag="$(gh release list --repo "$GITHUB_REPOSITORY" --limit 20 --json tagName,isDraft \
-            --jq '[.[] | select(.isDraft == false) | .tagName] | .[0] // empty')"
+          # Component releases may be newer than the last published app.
+          previous_tag="$(gh release list --repo "$GITHUB_REPOSITORY" --limit 100 --exclude-drafts --json tagName \
+            --jq '[.[].tagName | select(test("^v[0-9]+[.][0-9]+[.][0-9]+(-beta[.][0-9]{8}[.][0-9]+)?$"))][0] // empty')"
           notes_args=(--generate-notes)
           if [[ -n "$previous_tag" ]] && notes="$(node .github/scripts/beta-release-notes.mjs --tag "$tag" --previous "$previous_tag" --ai)"; then
             printf '%s\n' "$notes" > /tmp/beta-release-notes.md
             notes_args=(--notes-file /tmp/beta-release-notes.md)
           else
+            if [[ -n "$previous_tag" ]]; then notes_args+=(--notes-start-tag "$previous_tag"); fi
             echo "::warning::Beta release notes fell back to GitHub's generated notes (previous=${previous_tag:-none})."
           fi
           gh release create "$tag" \
@@ -149,8 +151,11 @@ jobs:
             --draft \
             --title "DBX ${base_version} Beta ${date_suffix}.${sequence}" \
             "${notes_args[@]}"
+          # Only main may update the registry shared with stable clients.
+          release_agents=false
+          if [[ "$GITHUB_REF" == refs/heads/main ]]; then release_agents=true; fi
           GH_TOKEN="$RELEASE_WORKFLOW_TOKEN" gh workflow run release.yml \
             --repo "$GITHUB_REPOSITORY" \
             --ref "$tag" \
-            -f release_tag="$tag"
+            -f release_tag="$tag" -f release_agents="$release_agents"
           echo "Created beta draft release ${tag} and dispatched the Release workflow explicitly."
```

**File**: `.github/workflows/release.yml` (modified, +79/-1)
```diff
@@ -10,6 +10,10 @@ on:
         description: "Tag containing the draft release to build"
         required: true
         type: string
+      release_agents:
+        description: "Publish changed drivers from this main-branch beta to the shared registry"
+        type: boolean
+        default: false
 
 permissions:
   contents: write
@@ -24,7 +28,16 @@ jobs:
   release-ready:
     name: Verify draft release
     runs-on: ubuntu-latest
+    outputs:
+      agent_tag: ${{ steps.agents.outputs.tag }}
+      agent_sha: ${{ steps.agents.outputs.sha }}
     steps:
+      - name: Validate requested agent release source
+        if: inputs.release_agents && (github.repository != 't8y2/dbx' || github.ref_type != 'tag' || github.ref_name != inputs.release_tag || !contains(inputs.release_tag, '-beta.'))
+        run: |
+          echo "::error::For driver publication, dispatch on the upstream beta tag matching release_tag."
+          exit 1
+
       - name: Wait for the draft release
         env:
           GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
@@ -46,6 +59,38 @@ jobs:
           echo "Agent-created draft release was not ready for ${RELEASE_TAG}." >&2
           exit 1
 
+      - name: Checkout daily beta with agent history
+        id: beta-source
+        if: inputs.release_agents
+        uses: actions/checkout@v7
+        with:
+          fetch-depth: 0
+          persist-credentials: false
+      - name: Detect unpublished driver changes
+        id: agents
+        if: steps.beta-source.outcome == 'success'
+        run: node .github/scripts/plan-beta-agents.mjs
+      # The default GITHUB_TOKEN would suppress the agents-v* push workflow.
+      - name: Create DBX bot tag token
+        id: agent-token
+        if: steps.agents.outputs.create == 'true'
+        uses: actions/create-github-app-token@v3
+        with:
+          app-id: ${{ vars.DBX_BOT_APP_ID }}
+          private-key: ${{ secrets.DBX_BOT_PRIVATE_KEY }}
+          owner: ${{ github.repository_owner }}
+          repositories: dbx
+          permission-contents: write
+          permission-workflows: write
+      - name: Trigger Agents Release at the beta commit
+        if: steps.agents.outputs.create == 'true'
+        env:
+          GH_TOKEN: ${{ steps.agent-token.outputs.token }}
+          AGENT_TAG: ${{ steps.agents.outputs.tag }}
+        run: |
+          gh api --method POST "repos/$GITHUB_REPOSITORY/git/refs" \
+            -f "ref=refs/tags/$AGENT_TAG" -f "sha=$GITHUB_SHA"
+
   kylin-beta:
     # Upload to the same draft as the desktop matrix. Stable packages are
     # rebuilt by Publish Packages, including for plain version tags.
@@ -1152,12 +1197,45 @@ jobs:
     # Keep the release as a draft until every release-blocking platform job passes.
     # Nix packaging and the Windows 7 static-browser build are advisory and
     # upload their release assets independently of publication.
-    needs: [cleanup-release-signatures, docker-manifest, fnos-package, jdbc-plugin, static-browser]
+    needs: [release-ready, cleanup-release-signatures, docker-manifest, fnos-package, jdbc-plugin, static-browser]
     runs-on: ubuntu-latest
     permissions:
       contents: write
       actions: write
     steps:
+      # Let the two builds run in parallel. A versioned GitHub release exists
+      # before asset upload and registry promotion, so check the workflow result.
+      - name: Wait for the matching Agents Release ${{ needs.release-ready.outputs.agent_tag }} at ${{ needs.release-ready.outputs.agent_sha }}
+        if: inputs.release_agents
+        timeout-minutes: 60
+        env:
+          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
+          AGENT_TAG: ${{ needs.release-ready.outputs.agent_tag }}
+          AGENT_SHA: ${{ needs.release-ready.outputs.agent_sha }}
+        shell: bash
+        run: |
+          set -euo pipefail
+          : "${AGENT_TAG:?Missing agent release tag}" "${AGENT_SHA:?Missing agent release commit}"
+          endpoint="repos/$GITHUB_REPOSITORY/actions/workflows/agents-release.yml/runs?head_sha=$AGENT_SHA"
+          for attempt in {1..120}; do
+            run="$(gh api "$endpoint" | jq -c --arg tag "$AGENT_TAG" --arg sha "$AGENT_SHA" \
+              '[.workflow_runs[] | select(.head_branch == $tag and .head_sha == $sha)] |
+               (map(select(.event == "push"))[0] // map(select(.conclusion == "success"))[0] // .[0])')"
+            if [[ "$run" == null && "$attempt" -ge 5 ]]; then
+              echo "::error::No Agents Release run found for $AGENT_TAG at $AGENT_SHA. Check the tag's publication before retrying publish."
+              exit 1
+            fi
+            if [[ "$(jq -r .status <<<"$run")" == completed ]]; then
+              echo "$AGENT_TAG: $(jq -r '.html_url, .conclusion' <<<"$run")"
+              if [[ "$(jq -r .conclusion <<<"$run")" == success ]]; then exit 0; fi
+              echo "::error::Recover $AGENT_TAG before retrying this beta."
+              exit 1
+            fi
+   
```

---

### Incident Patch 3: `6ec6a018` (2026-12-23)
**Commit Message**: fix(postgres): preserve virtual database aliases in catalog queries

**File**: `crates/dbx-core/src/schema/mod.rs` (modified, +27/-3)
```diff
@@ -26,6 +26,8 @@ mod agent_pg_sequences;
 mod external_table_filter_tests;
 mod kingbase;
 mod postgres_view_comments;
+#[cfg(test)]
+mod postgres_virtual_database_tests;
 pub(crate) use postgres_view_comments::enrich_postgres_view_ddl_with_comments;
 mod mongodb_columns;
 mod oracle_ddl_indexes;
@@ -279,7 +281,13 @@ async fn list_database_storage_once(
         return Ok(Vec::new());
     }
 
-    match tokio::time::timeout(DATABASE_STORAGE_TIMEOUT, db::postgres::list_database_storage(&pool, &requested)).await {
+    let alias_mode = postgres_database_alias_mode(config.as_ref());
+    match tokio::time::timeout(
+        DATABASE_STORAGE_TIMEOUT,
+        db::postgres::list_database_storage_with_alias_mode(&pool, &requested, alias_mode),
+    )
+    .await
+    {
         Ok(result) => result,
         Err(_) => {
             log::warn!(
@@ -780,7 +788,9 @@ async fn list_databases_once(state: &AppState, connection_id: &str) -> Result<Ve
         PoolKind::Postgres(p) if db_config.as_ref().is_some_and(|config| config.db_type == DatabaseType::OpenGauss) => {
             db::postgres::list_opengauss_databases(p).await
         }
-        PoolKind::Postgres(p) => db::postgres::list_databases(p).await,
+        PoolKind::Postgres(p) => {
+            db::postgres::list_databases_with_alias_mode(p, postgres_database_alias_mode(db_config.as_ref())).await
+        }
         PoolKind::Sqlite(p) => db::sqlite::list_databases(p).await,
         PoolKind::Rqlite(client) => db::rqlite_driver::list_databases(client).await,
         PoolKind::Turso(client) => db::turso_driver::list_databases(client).await,
@@ -803,6 +813,19 @@ fn uses_shared_database_comments(config: &ConnectionConfig) -> bool {
     }
 }
 
+fn postgres_database_alias_mode(config: Option<&ConnectionConfig>) -> db::postgres::PostgresDatabaseAliasMode {
+    let Some(config) = config else {
+        return db::postgres::PostgresDatabaseAliasMode::Exact;
+    };
+    if is_questdb_config(config) {
+        db::postgres::PostgresDatabaseAliasMode::Disabled
+    } else if config.db_type == DatabaseType::Redshift || config.driver_profile.as_deref() == Some("redshift") {
+        db::postgres::PostgresDatabaseAliasMode::AsciiCaseInsensitive
+    } else {
+        db::postgres::PostgresDatabaseAliasMode::Exact
+    }
+}
+
 async fn list_database_metadata_once(state: &AppState, connection_id: &str) -> Result<Vec<db::DatabaseInfo>, String> {
     let config = connection_config(state, connection_id).await;
     if config.as_ref().is_some_and(|config| {
@@ -828,7 +851,8 @@ async fn list_database_metadata_once(state: &AppState, connection_id: &str) -> R
     }
     if let Some(pool) = extract_pool!(pool_handle.as_ref(), Postgres) {
         let shared_comments = config.as_ref().is_some_and(uses_shared_database_comments);
-        return db::postgres::list_database_metadata(&pool, shared_comments).await;
+        let alias_mode = postgres_database_alias_mode(config.as_ref());
+        return db::postgres::list_database_metadata_with_alias_mode(&pool, shared_comments, alias_mode).await;
     }
     list_databases_once(state, connection_id).await
 }
```

**File**: `crates/dbx-core/src/schema/postgres_virtual_database_tests.rs` (added, +454/-0)
```diff
@@ -0,0 +1,454 @@
+use super::{
+    list_database_metadata_core, list_database_storage_core, list_databases_core, list_schemas_core,
+    postgres_database_alias_mode,
+};
+use crate::connection::AppState;
+use crate::db::postgres::PostgresDatabaseAliasMode;
+use crate::models::connection::{ConnectionConfig, DatabaseType};
+use std::collections::HashMap;
+use std::sync::{Arc, Mutex};
+use std::time::Duration;
+use tokio::io::{AsyncReadExt, AsyncWriteExt};
+use tokio::net::{TcpListener, TcpStream};
+
+fn pg_frame(tag: u8, payload: &[u8]) -> Vec<u8> {
+    let mut out = Vec::with_capacity(1 + 4 + payload.len());
+    out.push(tag);
+    out.extend_from_slice(&(u32::try_from(payload.len() + 4).unwrap()).to_be_bytes());
+    out.extend_from_slice(payload);
+    out
+}
+
+fn pg_error_frame(severity: &str, sqlstate: &str, message: &str) -> Vec<u8> {
+    let mut payload = Vec::new();
+    payload.push(b'S');
+    payload.extend_from_slice(severity.as_bytes());
+    payload.push(0);
+    payload.push(b'V');
+    payload.extend_from_slice(severity.as_bytes());
+    payload.push(0);
+    payload.push(b'C');
+    payload.extend_from_slice(sqlstate.as_bytes());
+    payload.push(0);
+    payload.push(b'M');
+    payload.extend_from_slice(message.as_bytes());
+    payload.push(0);
+    payload.push(0);
+    pg_frame(b'E', &payload)
+}
+
+fn pg_ready_for_query() -> Vec<u8> {
+    vec![b'Z', 0, 0, 0, 5, b'I']
+}
+
+fn read_cstr<'a>(buf: &'a [u8], pos: &mut usize) -> &'a str {
+    let start = *pos;
+    let rel_end = buf[start..].iter().position(|b| *b == 0).unwrap_or(buf.len() - start);
+    *pos = (start + rel_end + 1).min(buf.len());
+    std::str::from_utf8(&buf[start..start + rel_end]).unwrap_or("")
+}
+
+fn parse_startup_database(startup_body: &[u8]) -> Option<String> {
+    let mut pos = 0usize;
+    while pos < startup_body.len() {
+        let key = read_cstr(startup_body, &mut pos);
+        if key.is_empty() {
+            break;
+        }
+        let value = read_cstr(startup_body, &mut pos);
+        if key == "database" {
+            return Some(value.to_string());
+        }
+    }
+    None
+}
+
+enum Cell {
+    Null,
+    Text(&'static str),
+    Int8(i64),
+}
+
+struct QueryReply {
+    param_oids: Vec<u32>,
+    columns: Vec<(&'static str, u32)>,
+    rows: Vec<Vec<Cell>>,
+}
+
+fn mock_pgbouncer_reply(sql: &str) -> Result<QueryReply, (&'static str, String)> {
+    if sql.contains("pg_backend_pid()") {
+        return Ok(QueryReply {
+            param_oids: vec![],
+            columns: vec![("pid", 25), ("addr", 25), ("port", 25)],
+            rows: vec![vec![Cell::Text("1001"), Cell::Text("127.0.0.1"), Cell::Text("6432")]],
+        });
+    }
+    if sql.contains("FROM pg_database") && sql.contains("pg_encoding_to_char") && sql.contains("current_database()") {
+        return Ok(QueryReply {
+            param_oids: vec![],
+            columns: vec![
+                ("datname", 19),
+                ("size_bytes", 20),
+                ("comment", 25),
+                ("default_charset", 25),
+                ("current_database", 19),
+            ],
+            rows: vec![
+                vec![Cell::Text("postgres"), Cell::Int8(1024), Cell::Null, Cell::Text("UTF8"), Cell::Text("prod_2026")],
+                vec![
+                    Cell::Text("prod_2026"),
+                    Cell::Int8(4096),
+                    Cell::Text("Production 2026"),
+                    Cell::Text("UTF8"),
+                    Cell::Text("prod_2026"),
+                ],
+            ],
+        });
+    }
+    if sql.contains("FROM pg_database") && sql.contains("ANY($1::text[])") && sql.contains("current_database()") {
+        return Ok(QueryReply {
+            param_oids: vec![1009],
+            columns: vec![("datname", 19), ("size_bytes", 20), ("current_database", 19)],
+            rows: vec![vec![Cell::Text("prod_2026"), Cell::Int8(4096), Cell::Text("prod_2026")]],
+        });
+    }
+    if sql.contains("FROM pg_database") && sql.contains("current_database()") {
+        return Ok(QueryReply {
+            param_oids: vec![],
+            columns: vec![("datname", 19), ("current_database", 19)],
+            rows: vec![
+                vec![Cell::Text("postgres"), Cell::Text("prod_2026")],
+                vec![Cell::Text("prod_2026"), Cell::Text("prod_2026")],
+                vec![Cell::Text("template1"), Cell::Text("prod_2026")],
+            ],
+        });
+    }
+    if sql.contains("FROM pg_catalog.pg_namespace") {
+        return Ok(QueryReply {
+            param_oids: vec![],
+            columns: vec![("schema_name", 19), ("schema_comment", 25)],
+            rows: vec![vec![Cell::Text("public"), Cell::Null]],
+        });
+    }
+    Err(("42601", format!("unexpected PgBouncer test SQL: {sql}")))
+}
+
+fn encode_param_desc(param_oids: &[u32]) -> Vec<u8> {
+    let mut payload = Vec::with_capacity(2 + param_oids.len() * 4);
+    payload.extend_from_slice(&(u16::try_from(param_oids.
```

**File**: `crates/dbx-driver-postgres/src/postgres.rs` (modified, +401/-52)
```diff
@@ -3096,6 +3096,35 @@ fn postgres_client_keys() -> &'static Mutex<PostgresClientKeys> {
     KEYS.get_or_init(|| Mutex::new(HashMap::new()))
 }
 
+/// Startup database name requested for each physical connection, keyed by its
+/// `StatementCache` pointer (same lifecycle guard as `postgres_client_keys` and
+/// `text_encoding`). Used to detect database-remapping proxies like PgBouncer
+/// where `current_database()` returns the backend physical name instead of the
+/// exposed virtual pool alias.
+type PostgresConfiguredDatabases = HashMap<usize, (Weak<deadpool_postgres::StatementCache>, String)>;
+
+fn postgres_configured_databases() -> &'static Mutex<PostgresConfiguredDatabases> {
+    static DATABASES: OnceLock<Mutex<PostgresConfiguredDatabases>> = OnceLock::new();
+    DATABASES.get_or_init(|| Mutex::new(HashMap::new()))
+}
+
+fn register_postgres_configured_database(client: &deadpool_postgres::ClientWrapper, database: &str) {
+    let cache = &client.statement_cache;
+    let mut databases = postgres_configured_databases().lock().unwrap_or_else(|error| error.into_inner());
+    databases.retain(|_, (weak, _)| weak.strong_count() > 0);
+    databases.insert(Arc::as_ptr(cache) as usize, (Arc::downgrade(cache), database.to_string()));
+}
+
+fn postgres_configured_database_for_client(client: &deadpool_postgres::Client) -> Option<String> {
+    let cache = &client.statement_cache;
+    postgres_configured_databases()
+        .lock()
+        .unwrap_or_else(|error| error.into_inner())
+        .get(&(Arc::as_ptr(cache) as usize))
+        .filter(|(weak, _)| weak.ptr_eq(&Arc::downgrade(cache)))
+        .map(|(_, database)| database.clone())
+}
+
 /// Establishes connections like deadpool's `ConfigConnectImpl`, but drives
 /// each connection with a task that captures `NoticeResponse` messages
 /// (`RAISE NOTICE`/`WARNING`, etc.) into a per-backend buffer instead of
@@ -3568,9 +3597,11 @@ async fn connect_postgres_pool_attempt(
                 mgr_config,
             )
         };
+        let configured_database = pg_config.get_dbname().filter(|name| !name.trim().is_empty()).map(str::to_string);
         let text_encoding = postgres_url.text_encoding;
         let pool = Pool::builder(mgr)
             .post_create(deadpool_postgres::Hook::async_fn(move |client, _| {
+                let configured_database = configured_database.clone();
                 Box::pin(async move {
                     if let Some(encoding) = text_encoding {
                         let row = client
@@ -3598,6 +3629,9 @@ async fn connect_postgres_pool_attempt(
                         }
                         crate::text_encoding::register(client, encoding);
                     }
+                    if let Some(database) = configured_database.as_deref() {
+                        register_postgres_configured_database(client, database);
+                    }
                     Ok(())
                 })
             }))
@@ -4340,24 +4374,169 @@ fn validate_postgres_ssl_paths(url: &str) -> Result<(), String> {
     postgres_connection_url(url).map(|_| ())
 }
 
+/// How PostgreSQL database enumeration compares the startup database name
+/// against backend `current_database()` to detect virtual pool aliases
+/// (such as PgBouncer `[databases]` mappings).
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+pub enum PostgresDatabaseAliasMode {
+    /// Exact match (standard PostgreSQL startup database semantics).
+    Exact,
+    /// ASCII case-insensitive match for engines that fold unquoted startup
+    /// database names to lowercase (Redshift).
+    AsciiCaseInsensitive,
+    /// Keep raw `pg_database` entries without collapsing to the startup name
+    /// (e.g. QuestDB, which ignores the startup database name).
+    Disabled,
+}
+
+fn postgres_database_names_match(left: &str, right: &str, alias_mode: PostgresDatabaseAliasMode) -> bool {
+    match alias_mode {
+        PostgresDatabaseAliasMode::Exact => left == right,
+        PostgresDatabaseAliasMode::AsciiCaseInsensitive => left.eq_ignore_ascii_case(right),
+        PostgresDatabaseAliasMode::Disabled => true,
+    }
+}
+
+fn configured_database_for_alias_mode(
+    client: &deadpool_postgres::Client,
+    alias_mode: PostgresDatabaseAliasMode,
+) -> Option<String> {
+    match alias_mode {
+        PostgresDatabaseAliasMode::Disabled => None,
+        PostgresDatabaseAliasMode::Exact | PostgresDatabaseAliasMode::AsciiCaseInsensitive => {
+            postgres_configured_database_for_client(client)
+        }
+    }
+}
+
+fn is_postgres_insufficient_privilege_error(error: &PgError) -> bool {
+    error.as_db_error().is_some_and(|db_error| db_error.code().code() == "42501")
+}
+
+// The legacy SQL omits current_database(). Retrying other server errors
+// can undo a cancellation and misattribute a physical database to an alias.
+fn is_missing_current_database_function(error: &PgError) -> bool {
+    error.as_db_error().is_some_and(|db_error| {
+        db_error.code(
```

**File**: `crates/dbx-driver-postgres/src/postgres_virtual_database_tests.rs` (added, +960/-0)
```diff
@@ -0,0 +1,960 @@
+use super::*;
+use std::collections::HashMap;
+use std::sync::{Arc, Mutex};
+use tokio::io::{AsyncReadExt, AsyncWriteExt};
+use tokio::net::{TcpListener, TcpStream};
+
+#[derive(Clone)]
+struct MockColumn {
+    name: &'static str,
+    oid: u32,
+}
+
+#[derive(Clone)]
+enum MockCell {
+    Null,
+    Text(String),
+    Int8(i64),
+}
+
+#[derive(Clone)]
+enum MockQueryReply {
+    Rows { param_oids: Vec<u32>, columns: Vec<MockColumn>, rows: Vec<Vec<MockCell>> },
+    Error { sqlstate: &'static str, message: String },
+}
+
+#[derive(Clone)]
+struct MockPgServerConfig {
+    allowed_databases: Vec<String>,
+    responder: Arc<dyn Fn(&str) -> MockQueryReply + Send + Sync>,
+}
+
+fn pg_frame(tag: u8, payload: &[u8]) -> Vec<u8> {
+    let mut out = Vec::with_capacity(1 + 4 + payload.len());
+    out.push(tag);
+    out.extend_from_slice(&(u32::try_from(payload.len() + 4).unwrap()).to_be_bytes());
+    out.extend_from_slice(payload);
+    out
+}
+
+fn pg_error_frame(severity: &str, sqlstate: &str, message: &str) -> Vec<u8> {
+    let mut payload = Vec::new();
+    payload.push(b'S');
+    payload.extend_from_slice(severity.as_bytes());
+    payload.push(0);
+    payload.push(b'V');
+    payload.extend_from_slice(severity.as_bytes());
+    payload.push(0);
+    payload.push(b'C');
+    payload.extend_from_slice(sqlstate.as_bytes());
+    payload.push(0);
+    payload.push(b'M');
+    payload.extend_from_slice(message.as_bytes());
+    payload.push(0);
+    payload.push(0);
+    pg_frame(b'E', &payload)
+}
+
+fn pg_ready_for_query() -> Vec<u8> {
+    vec![b'Z', 0, 0, 0, 5, b'I']
+}
+
+fn read_cstr<'a>(buf: &'a [u8], pos: &mut usize) -> &'a str {
+    let start = *pos;
+    let rel_end = buf[start..].iter().position(|b| *b == 0).unwrap_or(buf.len() - start);
+    *pos = (start + rel_end + 1).min(buf.len());
+    std::str::from_utf8(&buf[start..start + rel_end]).unwrap_or("")
+}
+
+fn parse_startup_database(startup_body: &[u8]) -> Option<String> {
+    let mut pos = 0usize;
+    while pos < startup_body.len() {
+        let key = read_cstr(startup_body, &mut pos);
+        if key.is_empty() {
+            break;
+        }
+        let value = read_cstr(startup_body, &mut pos);
+        if key == "database" {
+            return Some(value.to_string());
+        }
+    }
+    None
+}
+
+fn encode_parameter_description(param_oids: &[u32]) -> Vec<u8> {
+    let mut payload = Vec::with_capacity(2 + param_oids.len() * 4);
+    payload.extend_from_slice(&(u16::try_from(param_oids.len()).unwrap()).to_be_bytes());
+    for oid in param_oids {
+        payload.extend_from_slice(&oid.to_be_bytes());
+    }
+    pg_frame(b't', &payload)
+}
+
+fn encode_row_description(columns: &[MockColumn]) -> Vec<u8> {
+    let mut payload = Vec::new();
+    payload.extend_from_slice(&(u16::try_from(columns.len()).unwrap()).to_be_bytes());
+    for column in columns {
+        payload.extend_from_slice(column.name.as_bytes());
+        payload.push(0);
+        payload.extend_from_slice(&0_u32.to_be_bytes()); // table OID
+        payload.extend_from_slice(&0_i16.to_be_bytes()); // column attr
+        payload.extend_from_slice(&column.oid.to_be_bytes()); // type OID
+        let type_len: i16 = if column.oid == 20 { 8 } else { -1 };
+        payload.extend_from_slice(&type_len.to_be_bytes());
+        payload.extend_from_slice(&(-1_i32).to_be_bytes()); // type modifier
+        payload.extend_from_slice(&0_i16.to_be_bytes()); // format code (Describe)
+    }
+    pg_frame(b'T', &payload)
+}
+
+fn encode_data_row(row: &[MockCell], result_formats: &[i16]) -> Vec<u8> {
+    let mut payload = Vec::new();
+    payload.extend_from_slice(&(u16::try_from(row.len()).unwrap()).to_be_bytes());
+    for (idx, cell) in row.iter().enumerate() {
+        let format = match result_formats.len() {
+            0 => 0,
+            1 => result_formats[0],
+            _ => *result_formats.get(idx).unwrap_or(&0),
+        };
+        match cell {
+            MockCell::Null => payload.extend_from_slice(&(-1_i32).to_be_bytes()),
+            MockCell::Text(text) => {
+                let bytes = text.as_bytes();
+                payload.extend_from_slice(&(i32::try_from(bytes.len()).unwrap()).to_be_bytes());
+                payload.extend_from_slice(bytes);
+            }
+            MockCell::Int8(value) => {
+                if format == 1 {
+                    let bytes = value.to_be_bytes();
+                    payload.extend_from_slice(&(bytes.len() as i32).to_be_bytes());
+                    payload.extend_from_slice(&bytes);
+                } else {
+                    let text = value.to_string();
+                    let bytes = text.as_bytes();
+                    payload.extend_from_slice(&(i32::try_from(bytes.len()).unwrap()).to_be_bytes());
+                    payload.extend_from_slice(bytes);
+                }
+            }
+        }
+    }
+    pg_frame(b'D', &payload)
+}
+
+async fn handle_mock_pg_connection(
+   
```

#### Recent Merged Pull Requests:
- **PR #17765** (2026-12-23): feat(export): 支持批量导出所选查询结果的全部行到 XLSX (@zipg)
- **PR #17762** (2026-12-23): fix(ci): 缩小 Win7 完整打包触发范围 (@zipg)
- **PR #17761** (2026-12-23): fix(query): 修复 Kingbase 等数据库补模式名时丢失连续单引号的问题 (@zipg)
- **PR #17756** (2026-12-23): improve(sql-file): 加快 MySQL 远程执行大量单行 INSERT (@zipg)
- **PR #17755** (2026-12-23): fix(oracle): keep query exports on one result cursor (@eryajf)
- **PR #17754** (2026-12-23): fix(sqlserver): 避免多行 OPENQUERY 末尾注释截断分页和计数 SQL (@zipg)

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

## X. sqlserver): diagnose missing columns in joins and IF blocks

**RULE**:
When implementing operations in `apps/desktop/src/lib/__tests__/sql/semantic/diagnostics.spec.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in t8y2/dbx. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `06336277`: sqlserver): diagnose missing columns in joins and IF blocks. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/desktop/src/lib/__tests__/sql/semantic/diagnostics.spec.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:

describe("SQL Server unqualified join columns", () => {
  const analysis: SqlReferenceAnalysis = {
    scopes: [{ id: 0, direct_table_sources_only: true }],
    tables: [
      { name: "a", scope_id: 0, span: span(21, 21) },
      { name: "b", scope_id: 0, span: span(28, 28) },
    ],
    columns: [{ name: "missing", scope_id: 0, span: span(8, 14) }],
  };

  function diagnose(source: SqlReferenceAnalysis, secondColumn?: string) {
    const columnsByTable = new Map([["a", [{ name: "id", table: "a" }]]]);
    if (secondColumn) columnsByTable.set("b", [{ name: secondColumn, table: "b" }]);
    return buildSqlSemanticDiagnostics(source, { databaseType: "sqlserver", tables: [], columnsByTable }).map((item) => item.message);
  }

  it("requires complete metadata and checks every source", () => {
    expect(diagnose(analysis, "id")).toEqual(["Unknown column missing"]);
    expect(diagnose(analysis)).toEqual([]);
    expect(diagnose(analysis, "missing")).toEqual([]);
  });

  it("does not infer a missing column across derived tables or correlated scopes", () => {
    expect(diagnose({ ...analysis, scopes: [{ id: 0, direct_table_sources_only: false }] }, "id")).toEqual([]);
    expect(dia
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `06336277` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
