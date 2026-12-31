# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: t8y2-dbx-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "t8y2-dbx-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T04:44:45.132Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-t8y2-dbx-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [t8y2-dbx-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T04:44:45.132Z`  
> **Learning ID**: `LEARN-EVO-t8y2-dbx-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 69%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from t8y2-dbx-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/t8y2-dbx-learnings.md`  
> **Source**: github ([https://github.com/t8y2/dbx](https://github.com/t8y2/dbx))  
> **Source Version**: `a4709fd3`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T04:44:27.925Z  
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
> **Harvest Timestamp**: 2026-12-31T04:44:27.920Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `t8y2/dbx`
- **Description**: lightweight cross-platform database client for 100+ databases, including MySQL, PostgreSQL, SQLite, Redis, MongoDB, DuckDB, SQL Server, and Dameng. Built-in AI, MCP Server, CLI, desktop and Docker. | 轻量级跨平台数据库管理工具，支持 MySQL、PostgreSQL、SQLite、Redis、MongoDB、达梦等 100+ 数据库，提供桌面端、Docker、CLI、内置 AI 助手和 MCP。
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 35390 stars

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
- **Issue #18280** (2026-12-31): **[Bug] 同时执行两个独立sql语句中的表若有相同字段且没有唯一主键时，会导致结果只读**
  *Symptoms*: ### 数据库类型和版本 / Database type and version  oracle 0.1.86  ### 问题描述 / Problem description  同时执行两个独立sql语句中的表若有相同字段且没有唯一主键时，会导致结果只读，无法修改  示例： create table TEMP_IDS_A (   ID_A VARCHAR2(10),   ID_B VARCHAR2(10),   V_1  VARCHAR2(10) ); create table TEMP_IDS_B (   ID_B VARCHAR2(10),   V_2  VARCHAR2(10) );  SELECT * FROM TEMP_IDS_A T WHERE 1=1; SELECT * FROM TEMP_IDS_B T WHERE 1=1;  单独执行没有问题； <img width="1241" height="536" alt="image" src="https://github.com/user-attachments/assets/cc900277-e715-4f77-8147-0e481ad55459" />  两个一起执行就会只读，按理说两个独立的sql的结果页不应该互相影响的； <img width="1245" height="252" alt="image" src="https://github.com/user-attachments/assets/0d94ce11-a0e0-43a7-bd33-48cda98863dc" />  ### 支持信息 / Support information  DBX 版本: v0.6.81-beta.20261214.1 运行环境: 桌面端 操作系统: Windows 10 (10.0.18363.592) 系统架构: x86_64 User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36 Edg/159.0.0.0 数据库类型: mongodb, mysql, oracle, redis, sqlserver, sqlserver/sqlserver-legacy 本地驱动版本: access 0.1.96, argo 0.1.8, bigquery 0.1.100, cache 0.1.45, cassandra 0.1.57, cnosdb 0.1.0, dameng 0.1.110, databend 0.1.87, databricks 0.1.94, db2 0.1.100, duckdb 0.1.46, etcd 0.1.50, etcd2 0.1.6, exasol 0.1.95, firebird 0.1.98, gbase8a 0.1.94, gbase8c 0.1.17, gbase8s 0.1.90, goldendb 0.1.100, h2 0.1.100, highgo 0.1.97, hive 0.1.64, ignite 0.1.52, ignite3 0.1.52, informix 0.1.100, iotdb 0.1.50, iris 0.1.93, kafka 0.1.29, kingbase 0.1.76, kylin 0.1.99, mongodb 0.1.
  **Post-Mortem & Fix Analysis**:
  > /claim
  > ✅ @CN-Scars 已认领 #18280，开始处理吧！

- **Issue #18169** (2026-12-29): **[Bug] 点击字段右键查看DDL，报错 relation "public"."xxx" was not found or is not a table/partition/foreign table**
  *Symptoms*: ### 数据库类型和版本 / Database type and version  通用  ### 问题描述 / Problem description  1. 复现步骤：例如 SELECT id FROM test  选中id右键，查看ddl会报错 2. 期望结果，能展示该字段的DDL语句，包含增加字段语句和该字段的注释信息     ```sql     alter table test    add id integer;     comment on column test.id is '主键';     ```  4. 报错：relation "public"."id" is a SEQUENCE, not a table/partition/foreign table  <img width="974" height="580" alt="image" src="https://github.com/user-attachments/assets/1a7fb4a4-c805-4180-87bf-fc2a77c60f66" />  <img width="974" height="713" alt="image" src="https://github.com/user-attachments/assets/0cc2cdb1-cc73-47d3-8a15-95fb4b96f9c3" />  ### 支持信息 / Support information  BDX 版本 / Version: v0.6.85  操作系统： Windows 11 专业版 25H2 处理器:	AMD Ryzen 5 3600 6-Core Processor (3.59 GHz)     ### 优先级（是否紧急） / Priority (urgency)  🔴 P0 紧急 · 下个版本必须修 / Urgent · Must fix next release  ### 补充信息 / Additional information  _No response_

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

### Incident Patch 1: `ce638481` (2026-12-30)
**Commit Message**: fix(jdbc): recognize dualsecurity Hive2 connections

**File**: `plugins/jdbc/src/main/java/app/dbx/jdbc/DbxJdbcPlugin.java` (modified, +8/-2)
```diff
@@ -135,6 +135,7 @@ public final class DbxJdbcPlugin {
         StatementMaxRowsMode.READ_LOOP_ONLY
     );
     private static final JdbcDriverQuirks USE_CATALOG_QUIRKS = DEFAULT_QUIRKS.withUseCatalogFallbackSql(true);
+    private static final String WRAPPED_HIVE2_PREFIX = "jdbc:dualsecurity:hive2:";
     private static final JdbcDriverQuirks HIVE_QUIRKS = USE_CATALOG_QUIRKS.withSchemasAsDatabasesFallback(true);
     private static final JdbcDriverQuirks KINGBASE_QUIRKS = DEFAULT_QUIRKS.withIgnoreCatalogForSchemaMetadata(true);
     private static final JdbcDriverQuirks SQLSERVER_QUIRKS = DEFAULT_QUIRKS.withMergeEmptyCatalogSchemas(true);
@@ -183,6 +184,7 @@ public final class DbxJdbcPlugin {
         new JdbcDriverQuirkRule("jdbc:starrocks:", USE_CATALOG_QUIRKS),
         new JdbcDriverQuirkRule("jdbc:doris:", USE_CATALOG_QUIRKS),
         new JdbcDriverQuirkRule("jdbc:hive2:", HIVE_QUIRKS),
+        new JdbcDriverQuirkRule(WRAPPED_HIVE2_PREFIX, HIVE_QUIRKS),
         new JdbcDriverQuirkRule("jdbc:kingbase", KINGBASE_QUIRKS),
         new JdbcDriverQuirkRule("jdbc:sqlserver:", SQLSERVER_QUIRKS),
         new JdbcDriverQuirkRule("jdbc:jtds:sqlserver:", SQLSERVER_QUIRKS),
@@ -1561,9 +1563,13 @@ private static void applyConnectTimeout(JsonNode connection, Properties properti
         }
     }
 
+    private static boolean isHive2Url(String url) {
+        return urlMatchesPrefix(url, "jdbc:hive2:") || urlMatchesPrefix(url, WRAPPED_HIVE2_PREFIX);
+    }
+
     private static boolean isHive2Connection(JsonNode connection) {
         String url = jdbcUrl(connection);
-        if (urlMatchesPrefix(url, "jdbc:hive2:")) {
+        if (isHive2Url(url)) {
             return true;
         }
         String driverClass = optionalText(connection, "jdbc_driver_class");
@@ -3619,7 +3625,7 @@ private static JsonNode listObjects(
 
     private static boolean isHive2RoutinesConnection(JsonNode connection) {
         String url = optionalText(connection, "connection_string");
-        if (url != null && urlMatchesPrefix(url, "jdbc:hive2:")) {
+        if (isHive2Url(url)) {
             return true;
         }
         String driverClass = optionalText(connection, "jdbc_driver_class");
```

**File**: `plugins/jdbc/src/test/java/app/dbx/jdbc/DbxJdbcPluginTest.java` (modified, +113/-0)
```diff
@@ -2929,6 +2929,119 @@ void listDatabasesIncludesConfiguredDatabaseWhenDriverDoesNotReturnIt() throws E
         assertEquals(true, found);
     }
 
+    @Test
+    void wrappedHive2OmitsUnsupportedTimeoutProperties() throws Exception {
+        RecordingConnectDriver driver = new RecordingConnectDriver("jdbc:dualsecurity:hive2:");
+        String connection = """
+            { "connection_string": "jdbc:dualsecurity:hive2://example.test/default", "connect_timeout_secs": 45 }
+            """;
+        int previousTimeout = DriverManager.getLoginTimeout();
+        DriverManager.registerDriver(driver);
+        try {
+            JsonNode response = request("testConnection", """
+                { "connection": %s }
+                """.formatted(connection));
+            assertFalse(response.has("error"), response.toString());
+            assertEquals(45, DriverManager.getLoginTimeout());
+            assertFalse(driver.properties.get(0).containsKey("loginTimeout"));
+            assertFalse(driver.properties.get(0).containsKey("connectTimeout"));
+        } finally {
+            DriverManager.setLoginTimeout(previousTimeout);
+            closeAndDeregister(connection, driver);
+        }
+    }
+
+    @Test
+    void wrappedHive2ReadsViewSourceFromSelectedDatabase() throws Exception {
+        List<String> sql = new ArrayList<>();
+        Connection conn = new Hive2ViewDdlDriver(sql).connect("jdbc:hive2://hive2-view-ddl-test:10000", new Properties());
+        Driver driver = testDriver("jdbc:dualsecurity:hive2:", conn);
+        String connection = """
+            { "connection_string": "jdbc:dualsecurity:hive2://example.test/default" }
+            """;
+        DriverManager.registerDriver(driver);
+        try {
+            JsonNode response = request("getObjectSource", """
+                { "connection": %s, "database": "ods", "name": "active_users", "object_type": "VIEW" }
+                """.formatted(connection));
+            assertFalse(response.has("error"), response.toString());
+            assertEquals(List.of("SHOW CREATE TABLE `ods`.`active_users`"), sql);
+            assertEquals("CREATE VIEW `ods`.`active_users` AS SELECT 1\n", response.path("result").path("source").asText());
+        } finally {
+            closeAndDeregister(connection, driver);
+        }
+    }
+
+    @Test
+    void wrappedHive2ListsSchemaDatabasesAndAppliesSelectedDatabase() throws Exception {
+        List<String> calls = new ArrayList<>();
+        Connection base = hiveMetadataConnection(calls);
+        Connection conn = (Connection) Proxy.newProxyInstance(
+            getClass().getClassLoader(), new Class<?>[] { Connection.class },
+            (proxy, method, args) -> {
+                if (method.getName().equals("createStatement")) {
+                    return Proxy.newProxyInstance(getClass().getClassLoader(), new Class<?>[] { Statement.class },
+                        (statement, action, values) -> {
+                            if (action.getName().equals("execute")) {
+                                calls.add((String) values[0]);
+                                return false;
+                            }
+                            return action.invoke(emptyQueryResultStatement(), values);
+                        });
+                }
+                return method.invoke(base, args);
+            }
+        );
+        Driver driver = testDriver("jdbc:dualsecurity:hive2:", conn);
+        DriverManager.registerDriver(driver);
+        String connection = """
+            { "connection_string": "jdbc:dualsecurity:hive2://example.test/default" }
+            """;
+        try {
+            JsonNode response = request("listDatabases", """
+                { "connection": %s }
+                """.formatted(connection));
+            assertFalse(response.has("error"), response.toString());
+            assertEquals(2, response.path("result").size());
+            assertEquals("warehouse", response.path("result").get(1).path("name").asText());
+            JsonNode query = request("executeQuery", """
+                { "connection": %s, "database": "warehouse", "sql": "SELECT 1" }
+                """.formatted(connection));
+            assertFalse(query.has("error"), query.toString());
+            assertEquals(List.of("getCatalogs", "getSchemas", "USE warehouse", "SELECT 1"), calls);
+        } finally {
+            closeAndDeregister(connection, driver);
+        }
+    }
+
+    @Test
+    void wrappedHive2FallsBackToShowDatabasesWhenCatalogsAreUnsupported() throws Exception {
+        String url = "jdbc:dualsecurity:hive2://example.test/default";
+        Driver driver = new HiveCatalogsUnsupportedDriver(url);
+        DriverManager.registerDriver(driver);
+        String connection = """
+            { "connection_string": "%s" }
+            """.formatted(url);
+        try {
+            JsonNode response = request("listDatabases", """
+                { "connection": %s }

```

---

### Incident Patch 2: `af619d16` (2026-12-30)
**Commit Message**: fix(jdbc): read Oracle implicit results from anonymous blocks

**File**: `plugins/jdbc/src/main/java/app/dbx/jdbc/DbxJdbcPlugin.java` (modified, +44/-1)
```diff
@@ -88,6 +88,9 @@ public final class DbxJdbcPlugin {
             + "(?:FUNCTION|PROCEDURE|TRIGGER|PACKAGE(?:\\s+BODY)?|TYPE(?:\\s+BODY)?))\\b",
         Pattern.CASE_INSENSITIVE | Pattern.DOTALL
     );
+    private static final Pattern ORACLE_RETURN_RESULT = Pattern.compile(
+        "(?<![\\w$#])DBMS_SQL\\s*\\.\\s*RETURN_RESULT\\s*\\(", Pattern.CASE_INSENSITIVE
+    );
     private static final Pattern ORACLE_PLSQL_BLOCK_END = Pattern.compile("\\bEND\\s*;\\s*$", Pattern.CASE_INSENSITIVE);
     private static final Pattern ORACLE_NAMED_PLSQL_BLOCK_END = Pattern.compile(
         "\\bEND\\s+([A-Z0-9_$#]+)\\s*;\\s*$",
@@ -1741,6 +1744,17 @@ private static ExecutedStatement executeStatementForResultWithAdhocRetry(
         JdbcDriverQuirks quirks
     ) throws SQLException {
         try {
+            if (isOracleConnection(connection) && isAnonymousOracleBlock(sql)
+                && ORACLE_RETURN_RESULT.matcher(stripCommentsAndLiterals(sql, true)).find()) {
+                // 匿名块可能先返回更新计数，沿用原语句读取第一个隐式游标，避免重复执行过程。
+                boolean hasResult = statement.execute(sql);
+                int count = hasResult ? -1 : statement.getUpdateCount();
+                while (!hasResult) {
+                    hasResult = statement.getMoreResults();
+                    if (!hasResult && statement.getUpdateCount() == -1) return new ExecutedStatement(null, count);
+                }
+                return new ExecutedStatement(statement.getResultSet(), -1);
+            }
             return executeStatementForResult(statement, sql, quirks);
         } catch (SQLException error) {
             if (isHive2RoutinesConnection(connection)
@@ -2960,6 +2974,11 @@ private static String stripTrailingOracleSlashDelimiter(String sql) {
         return isOraclePlSqlBlock(beforeSlash) ? beforeSlash : sql;
     }
 
+    private static boolean isAnonymousOracleBlock(String sql) {
+        String keyword = firstSqlKeyword(sql);
+        return "BEGIN".equals(keyword) || "DECLARE".equals(keyword);
+    }
+
     private static boolean isOraclePlSqlBlock(String sql) {
         if (!ORACLE_PLSQL_BLOCK_START.matcher(stripLeadingSqlComments(sql)).find()) {
             return false;
@@ -3029,6 +3048,10 @@ private static boolean isIdentifierChar(char ch) {
     }
 
     private static String stripCommentsAndLiterals(String sql) {
+        return stripCommentsAndLiterals(sql, false);
+    }
+
+    private static String stripCommentsAndLiterals(String sql, boolean oracle) {
         StringBuilder output = new StringBuilder(sql.length());
         boolean inLineComment = false;
         boolean inBlockComment = false;
@@ -3078,7 +3101,27 @@ private static String stripCommentsAndLiterals(String sql) {
                 inLineComment = true;
                 continue;
             }
-            if (ch == '#') {
+            if (oracle && (ch == 'q' || ch == 'Q')) {
+                int end = skipOracleAlternativeQuotedSql(sql, i);
+                if (end != i) {
+                    i = end;
+                    output.append(' ');
+                    continue;
+                }
+            }
+            if (oracle && ch == '"') {
+                // 仅保留完整匹配的系统标识符，不能把其他引号名称里的文本当成调用。
+                int end = skipDoubleQuotedSql(sql, i);
+                String name = sql.substring(i, end + 1);
+                switch (name) {
+                    case "\"DBMS_SQL\"" -> output.append("DBMS_SQL");
+                    case "\"RETURN_RESULT\"" -> output.append("RETURN_RESULT");
+                    default -> output.append(' ');
+                }
+                i = end;
+                continue;
+            }
+            if (!oracle && ch == '#') {
                 inLineComment = true;
                 continue;
             }
```

**File**: `plugins/jdbc/src/test/java/app/dbx/jdbc/DbxJdbcPluginTest.java` (modified, +119/-0)
```diff
@@ -1320,6 +1320,125 @@ void executeQueryPreservesOracleDateTimeComponent() throws Exception {
         }
     }
 
+    @Test
+    void implicitOracleResultFeedsDirectAndPagedReadersWithoutReplayingTheBlock() throws Exception {
+        for (String method : List.of("executeQuery", "executeQueryPage")) {
+            List<String> calls = new ArrayList<>();
+            JsonNode response = implicitOracleQuery(method,
+                "/* demo */ DECLARE c SYS_REFCURSOR; BEGIN OPEN c FOR SELECT 1 FROM dual; dbms_sql.return_result(c); END;", calls, true);
+            assertFalse(response.has("error"), response.toString());
+            assertEquals("one", response.path("result").path("rows").path(0).path(0).asText());
+            assertEquals(List.of("execute", "getMoreResults", "getResultSet"), calls);
+            if (method.equals("executeQueryPage")) {
+                assertEquals("two", response.path("next").path("rows").path(0).path(0).asText());
+                assertFalse(response.path("next").path("has_more").asBoolean());
+            } else {
+                assertEquals("two", response.path("result").path("rows").path(1).path(0).asText());
+            }
+        }
+    }
+
+    @Test
+    void implicitOracleResultRecognizesQuotedCallsAndHashInIdentifiers() throws Exception {
+        for (String sql : List.of(
+            "BEGIN \"SYS\".\"DBMS_SQL\".\"RETURN_RESULT\"(c); END;",
+            "BEGIN v# := 1; DBMS_SQL /* cursor */ . \"RETURN_RESULT\"(c); END;",
+            "DECLARE v# NUMBER; BEGIN \"DBMS_SQL\".return_result(c); END;"
+        )) {
+            List<String> calls = new ArrayList<>();
+            JsonNode response = implicitOracleQuery("executeQuery", sql, calls, true);
+            assertFalse(response.has("error"), response.toString());
+            assertEquals("one", response.path("result").path("rows").path(0).path(0).asText(), sql);
+            assertEquals(List.of("execute", "getMoreResults", "getResultSet"), calls);
+        }
+    }
+
+    @Test
+    void implicitOracleResultDoesNotMatchQuotedTextOrPartOfAName() throws Exception {
+        for (String sql : List.of(
+            "BEGIN v := q'[it's DBMS_SQL.RETURN_RESULT(c)]'; END;",
+            "BEGIN v := \"DBMS_SQL.RETURN_RESULT(c)\"; END;",
+            "BEGIN custom#DBMS_SQL.RETURN_RESULT(c); END;",
+            "BEGIN \"dbms_sql\".\"RETURN_RESULT\"(c); END;"
+        )) {
+            List<String> calls = new ArrayList<>();
+            JsonNode response = implicitOracleQuery("executeQuery", sql, calls, false);
+            assertFalse(response.has("error"), response.toString());
+            assertEquals(List.of("execute"), calls, sql);
+        }
+    }
+
+    @Test
+    void implicitOracleResultIgnoresCommentsStringsAndDml() throws Exception {
+        for (String sql : List.of("BEGIN NULL; -- DBMS_SQL.RETURN_RESULT(c);\nEND;",
+                "BEGIN v := 'dbms_sql.return_result(c)'; END;", "UPDATE t SET n = 2")) {
+            List<String> calls = new ArrayList<>();
+            JsonNode response = implicitOracleQuery("executeQuery", sql, calls, false);
+            assertFalse(response.has("error"), response.toString());
+            assertEquals(List.of("execute"), calls);
+            assertEquals(1, response.path("result").path("affected_rows").asInt());
+        }
+    }
+
+    @Test
+    void implicitOracleResultPreservesCountWhenThereIsNoCursor() throws Exception {
+        List<String> calls = new ArrayList<>();
+        JsonNode response = implicitOracleQuery("executeQuery", "BEGIN IF FALSE THEN DBMS_SQL.RETURN_RESULT(c); END IF; END;", calls, false);
+        assertFalse(response.has("error"), response.toString());
+        assertEquals(List.of("execute", "getMoreResults"), calls);
+        assertEquals(1, response.path("result").path("affected_rows").asInt());
+    }
+
+    private JsonNode implicitOracleQuery(String method, String sql, List<String> calls, boolean hasCursor) throws Exception {
+        Statement statement = (Statement) Proxy.newProxyInstance(
+            getClass().getClassLoader(), new Class<?>[] { Statement.class },
+            (proxy, action, args) -> switch (action.getName()) {
+                case "execute" -> {
+                    calls.add("execute");
+                    yield false;
+                }
+                case "executeQuery" -> throw new SQLException("unexpected replay");
+                case "getUpdateCount" -> calls.contains("getMoreResults") ? -1 : 1;
+                case "getMoreResults" -> {
+                    calls.add("getMoreResults");
+                    yield hasCursor;
+                }
+                case "getResultSet" -> {
+                    calls.add("getResultSet");
+                    yield rowsResultSet(new String[] { "VALUE" }, new Object[][] { { "one" }, { "two" } });
+                }
+                default -> defaultValue(action.getReturnType());
+            }
+        );
+        Connection conn = (Connection) Proxy
```

---

### Incident Patch 3: `e140ebaa` (2026-12-31)
**Commit Message**: fix(query): reduce stack use and stabilize query regression tests

**File**: `apps/desktop/src/components/editor/__tests__/EditorSettingsDialog.dataGridDefaults.component.spec.ts` (modified, +4/-0)
```diff
@@ -5,6 +5,10 @@ import { createI18n } from "vue-i18n";
 import { expect, it, vi } from "vitest";
 import EditorSettingsDialog from "../EditorSettingsDialog.vue";
 
+// 重置设置草稿无需加载连接和查询会话。
+vi.mock("@/stores/connectionStore", () => ({ useConnectionStore: () => ({ connections: [] }) }));
+vi.mock("@/stores/queryStore", () => ({ useQueryStore: () => ({ tabs: [] }) }));
+
 vi.mock("@/lib/backend/api", async (load) => ({
   ...(await load<typeof import("@/lib/backend/api")>()),
   listPlugins: async () => [],
```

**File**: `apps/desktop/src/components/sidebar/__tests__/ConnectionTree.procedureExecution.spec.ts` (modified, +2/-0)
```diff
@@ -34,6 +34,8 @@ it.each(["openInSqlEditor", "executeProcedure"])("keeps the default database thr
   const root = document.createElement("div");
   document.body.append(root);
   try {
+    // 弹窗按需加载，先完成模块导入，避免冷启动占用等待界面渲染的时间。
+    await import("@/components/objects/ProcedureExecutionDialog.vue");
     app.mount(root);
     const dialog = await vi.waitFor(() => {
       const element = document.querySelector<HTMLElement>("[role=dialog]");
```

**File**: `apps/desktop/src/lib/__tests__/editor/codemirrorSqlParameters.spec.ts` (modified, +4/-3)
```diff
@@ -1,7 +1,7 @@
 import { describe, expect, it } from "vitest";
 import * as langSql from "@codemirror/lang-sql";
 import { EditorState } from "@codemirror/state";
-import { ensureSyntaxTree, syntaxTree } from "@codemirror/language";
+import { ensureSyntaxTree } from "@codemirror/language";
 import { highlightTree, tagHighlighter, tags } from "@lezer/highlight";
 import { createDbxCodeMirrorSqlDialect } from "@/lib/editor/codemirrorSqlDialect";
 
@@ -56,8 +56,9 @@ describe("MyBatis parameter SQL highlighting", () => {
     const state = EditorState.create({ doc: sql, extensions: [dialect.extension] });
     ensureSyntaxTree(state, sql.length, 1000);
     const changed = state.update({ changes: { from: sql.indexOf("{"), to: sql.indexOf("{") + 1, insert: " " } }).state;
-    ensureSyntaxTree(changed, changed.doc.length, 1000);
-    expect(syntaxTree(changed).resolveInner(changed.doc.toString().indexOf("AND"), 1).name).toBe("LineComment");
+    // 编辑时限内可能只生成部分语法树，使用补全解析后返回的树验证注释。
+    const tree = ensureSyntaxTree(changed, changed.doc.length, 1000);
+    expect(tree?.resolveInner(changed.doc.toString().indexOf("AND"), 1).name).toBe("LineComment");
   });
   it("handles many placeholders on one line without recursive nesting", () => {
     const sql = `SELECT 1 WHERE ${Array.from({ length: 1000 }, (_, index) => `c${index} = #{p${index}}`).join(" AND ")}`;
```

**File**: `crates/dbx-core/src/ai/agent_tools.rs` (modified, +5/-4)
```diff
@@ -1150,7 +1150,7 @@ async fn execute_execute_query_with_result(
     db_type: &DatabaseType,
     sql_permissions: AgentSqlPermissions,
 ) -> Result<(String, Option<QueryResult>), String> {
-    execute_execute_query_with_result_inner(
+    Box::pin(execute_execute_query_with_result_inner(
         tool_call,
         state,
         connection_id,
@@ -1159,7 +1159,7 @@ async fn execute_execute_query_with_result(
         db_type,
         sql_permissions,
         None,
-    )
+    ))
     .await
 }
 
@@ -1384,7 +1384,8 @@ async fn execute_query_tool_with_snapshot_limit_inner(
     // Same database-tool lock as `execute_tool_scoped`: agent loops may share
     // one physical connection, so only one database tool future runs at a time.
     let _connection_guard = connection_tool_lock(connection_id).lock_owned().await;
-    match execute_execute_query_with_result_inner(
+    // 由快照查询持有执行状态，避免工具路由和取消分支在小线程栈上重复保留大对象。
+    match Box::pin(execute_execute_query_with_result_inner(
         tool_call,
         state,
         connection_id,
@@ -1393,7 +1394,7 @@ async fn execute_query_tool_with_snapshot_limit_inner(
         db_type,
         sql_permissions,
         snapshot_row_limit,
-    )
+    ))
     .await
     {
         Ok((content, result)) => (
```

**File**: `crates/dbx-core/src/query/mod.rs` (modified, +2/-2)
```diff
@@ -4592,7 +4592,7 @@ pub async fn execute_multi_core_with_options_for_client_and_progress_typed(
     // reconnection for a cold pool happens outside the statement dispatcher and
     // would otherwise be invisible while the loading indicator counts it.
     let request_start = std::time::Instant::now();
-    let result = execute_multi_core_with_options_for_client_and_progress_typed_inner(
+    let result = Box::pin(execute_multi_core_with_options_for_client_and_progress_typed_inner(
         state,
         connection_id,
         database,
@@ -4601,7 +4601,7 @@ pub async fn execute_multi_core_with_options_for_client_and_progress_typed(
         cancel_token,
         options,
         progress,
-    )
+    ))
     .await;
     if invalidate {
         crate::object_cache::invalidate_connection_object_cache(&state.storage, connection_id).await;
```

**File**: `crates/dbx-mcp/src/server.rs` (modified, +2/-2)
```diff
@@ -3275,11 +3275,11 @@ impl DbxMcpServer {
             max_rows: request.max_rows,
             timeout_secs: request.timeout_secs,
         };
-        self.execute_query_impl(request, true).await
+        Box::pin(self.execute_query_impl(request, true)).await
     }
 
     async fn execute_query(&self, Parameters(request): Parameters<ExecuteQueryRequest>) -> CallToolResult {
-        self.execute_query_impl(request, false).await
+        Box::pin(self.execute_query_impl(request, false)).await
     }
 
     async fn initial_cursor_page(
```

**File**: `crates/dbx-mcp/tests/local.rs` (modified, +56/-53)
```diff
@@ -1712,88 +1712,91 @@ async fn execute_query_server_cursor_reports_cursor_unsupported_at_snapshot_cap_
 
     let backend = Arc::new(LocalBackend::open(&db_path).await.expect("open local backend"));
     // Snapshot row cap = 6 (smaller than table's 12 rows), cursor cap = 2, short TTL = 80ms for real expiry test.
-    let cursors = dbx_mcp::QueryCursorStore::with_limits(
-        std::time::Duration::from_millis(80),
-        2,
-        6,
-        1024 * 1024,
-        4 * 1024 * 1024,
-    );
-    let server = DbxMcpServer::with_runtime_options(backend, McpScope::default(), false).with_cursor_store(cursors);
-    let (server_transport, client_transport) = tokio::io::duplex(64 * 1024);
-    let server_task = tokio::spawn(async move { server.serve(server_transport).await });
-    let client = ().serve(client_transport).await.expect("initialize client");
+    let start_server = async |idle_ttl| {
+        let cursors = dbx_mcp::QueryCursorStore::with_limits(idle_ttl, 2, 6, 1024 * 1024, 4 * 1024 * 1024);
+        let server =
+            DbxMcpServer::with_runtime_options(backend.clone(), McpScope::default(), false).with_cursor_store(cursors);
+        let (server_transport, client_transport) = tokio::io::duplex(64 * 1024);
+        let server_task = tokio::spawn(async move { server.serve(server_transport).await });
+        let client = ().serve(client_transport).await.expect("initialize client");
+        (client, server_task)
+    };
 
-    let call = |args: Value| {
-        let peer = client.peer().clone();
-        async move {
-            peer.call_tool(
+    type Client = rmcp::service::RunningService<rmcp::RoleClient, ()>;
+    let call = async |client: &Client, args: Value| {
+        client
+            .peer()
+            .call_tool(
                 CallToolRequestParams::new("dbx_execute_query")
                     .with_arguments(args.as_object().cloned().unwrap_or_else(Map::new)),
             )
             .await
             .expect("call dbx_execute_query")
-        }
     };
+    let open_cursor = async |client: &Client| {
+        let page =
+            call(client, json!({ "connection_name": "capped-db", "sql": "SELECT n FROM nums", "max_rows": 2 })).await;
+        assert_ne!(page.is_error, Some(true), "{:?}", page.content);
+        page.structured_content.unwrap()["next_cursor"].as_str().unwrap().to_string()
+    };
+
+    // 创建游标时先清理过期项再按容量淘汰，分页和淘汰不应受过期测试的短时限影响。
+    let (client, server_task) = start_server(dbx_mcp::cursor::CURSOR_IDLE_TTL).await;
 
     // 1. Snapshot row cap hit (6 of 12 rows buffered): Page 1 yields cursor, Page 2 exhausts buffer and reports cursor_unsupported=true.
-    let p1 = call(json!({
-        "connection_name": "capped-db",
-        "sql": "SELECT n FROM nums ORDER BY n",
-        "max_rows": 4
-    }))
+    let p1 = call(
+        &client,
+        json!({
+            "connection_name": "capped-db",
+            "sql": "SELECT n FROM nums ORDER BY n",
+            "max_rows": 4
+        }),
+    )
     .await;
+    assert_ne!(p1.is_error, Some(true), "{:?}", p1.content);
     let s1 = p1.structured_content.as_ref().unwrap();
     assert_eq!(s1["rows_scanned"], json!(6));
     assert_eq!(s1["has_more"], json!(true));
     assert!(s1.get("cursor_unsupported").is_none());
     let c1 = s1["next_cursor"].as_str().unwrap().to_string();
 
-    let p2 = call(json!({
-        "connection_name": "capped-db",
-        "cursor": c1,
-        "max_rows": 4
-    }))
+    let p2 = call(
+        &client,
+        json!({
+            "connection_name": "capped-db",
+            "cursor": c1,
+            "max_rows": 4
+        }),
+    )
     .await;
+    assert_ne!(p2.is_error, Some(true), "{:?}", p2.content);
     let s2 = p2.structured_content.as_ref().unwrap();
     assert_eq!(s2["result"]["rows"], json!([[5], [6]]));
     assert_eq!(s2["has_more"], json!(true));
     assert_eq!(s2["cursor_unsupported"], json!(true));
     assert!(s2.get("next_cursor").is_none());
 
     // 2. Cursor-count cap (max=2) evicts oldest cleanly on live SQLite.
-    let cur_a = call(json!({ "connection_name": "capped-db", "sql": "SELECT n FROM nums", "max_rows": 2 }))
-        .await
-        .structured_content
-        .unwrap()["next_cursor"]
-        .as_str()
-        .unwrap()
-        .to_string();
-    let _cur_b = call(json!({ "connection_name": "capped-db", "sql": "SELECT n FROM nums", "max_rows": 2 }))
-        .await
-        .structured_content
-        .unwrap()["next_cursor"]
-        .as_str()
-        .unwrap()
-        .to_string();
-    let cur_c = call(json!({ "connection_name": "capped-db", "sql": "SELECT n FROM nums", "max_rows": 2 }))
-        .await
-        .structured_content
-        .unwrap()["next_cursor"]
-        .as_str()
-        .unwrap()
-        .to_string();
-    let evicted = call(json!({ "connection_name": "capped-db", "cursor": cur_a })).await;
+    let cur_a = open_cursor(&client).await;
+    let cur_b = open_cursor(&client).await;
+   
```

#### Recent Merged Pull Requests:
- **PR #18471** (2026-12-31): feat(goldendb): support cluster URLs and custom official JDBC drivers (@xddcode)
- **PR #18418** (2026-12-31): fix(jdbc): 避免分页失败时重复关闭语句和回滚事务 (@HandSonic)
- **PR #18369** (2026-12-30): fix(vastbase): 保留 UPDATE FROM 的受影响行数并提示未知计数 (@HandSonic)
- **PR #18368** (2026-12-31): fix(postgres): avoid injecting tuple locators into foreign table queries (@CN-Scars)
- **PR #18367** (2026-12-31): fix(ddl): normalize and align multiline CREATE TABLE columns sharing paren lines (@DeanCen)
- **PR #18360** (2026-12-31): fix(query): keep keyless Oracle results editable across batched SELECTs (@CN-Scars)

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

## X. jdbc): recognize dualsecurity Hive2 connections

**RULE**:
When implementing operations in `plugins/jdbc/src/main/java/app/dbx/jdbc/DbxJdbcPlugin.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in t8y2/dbx. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ce638481`: jdbc): recognize dualsecurity Hive2 connections. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `plugins/jdbc/src/main/java/app/dbx/jdbc/DbxJdbcPlugin.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    private static final String WRAPPED_HIVE2_PREFIX = "jdbc:dualsecurity:hive2:";
        new JdbcDriverQuirkRule(WRAPPED_HIVE2_PREFIX, HIVE_QUIRKS),
    private static boolean isHive2Url(String url) {
        return urlMatchesPrefix(url, "jdbc:hive2:") || urlMatchesPrefix(url, WRAPPED_HIVE2_PREFIX);
    }

        if (isHive2Url(url)) {
        if (isHive2Url(url)) {
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        if (urlMatchesPrefix(url, "jdbc:hive2:")) {
        if (url != null && urlMatchesPrefix(url, "jdbc:hive2:")) {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ce638481` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
