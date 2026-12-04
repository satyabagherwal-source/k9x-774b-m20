# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: t8y2-dbx-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "t8y2-dbx-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T02:53:21.248Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-t8y2-dbx-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [t8y2-dbx-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T02:53:21.248Z`  
> **Learning ID**: `LEARN-EVO-t8y2-dbx-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from t8y2-dbx-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/t8y2-dbx-learnings.md`  
> **Source**: github ([https://github.com/t8y2/dbx](https://github.com/t8y2/dbx))  
> **Source Version**: `2561a92e`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-04T02:53:13.340Z  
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
> **Harvest Timestamp**: 2026-12-04T02:53:13.333Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `t8y2/dbx`
- **Description**: lightweight cross-platform database client for 100+ databases, including MySQL, PostgreSQL, SQLite, Redis, MongoDB, DuckDB, SQL Server, and Dameng. Built-in AI, MCP Server, CLI, desktop and Docker. | 轻量级跨平台数据库管理工具，支持 MySQL、PostgreSQL、SQLite、Redis、MongoDB、达梦等 100+ 数据库，提供桌面端、Docker、CLI、内置 AI 助手和 MCP。
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 32359 stars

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
- **Issue #16210** (2026-12-04): **[Bug] Doris 大库的表名和视图名补全延迟，连续输入时偶尔不弹出**
  *Symptoms*: ### 数据库类型和版本 / Database type and version  Apache Doris。反馈环境的具体版本待补充。  ### 问题描述 / Problem description  1. 打开对象较多的 Doris 数据库，在 SQL 编辑器中将补全提示延迟设为 `0 ms`。 2. 输入 `SELECT * FROM `，接着连续输入表名或视图名前缀。也可以在 `SELECT * FROM 库名.` 后继续输入对象名。 3. 期望当前前缀匹配的表和视图及时出现在候选中。实际候选经常延迟出现，连续输入时偶尔不弹出。  ### 支持信息 / Support information  原反馈来自 DBX 桌面端。两份元数据统计分别记录了 1,963 张表和 59 张视图（44,361 个字段），以及 1 张表和 1,270 张视图（36,530 个字段）。  ### 补充信息 / Additional information  Doris 的过滤式对象补全会重复枚举数据库对象。编辑器取消旧的补全计时器时，也可能让对应请求一直等待。用真实 Doris 测试连接在 Chromium 中复测时，可见业务库含 11 张表和 0 张视图。修复前首次表名补全每轮发起 2 次对象清单请求，缓存预热后连续更换前缀并测试库名限定补全仍发起 7–9 次。大库中的偶发现象待在同规模 Doris 实例上验证。 

- **Issue #16190** (2026-12-03): **[Bug] JDBC驱动始终失败**
  *Symptoms*: ### 数据库类型和版本 / Database type and version  tdengine 3.3.3.0  ### 问题描述 / Problem description   阿里云maven仓储中可以找到 tdengine的驱动包，DBX中安装提示失败  <img width="1619" height="958" alt="image" src="https://github.com/user-attachments/assets/f2b844d6-70da-45a2-93bf-a948c8c50319" />  <img width="1622" height="984" alt="image" src="https://github.com/user-attachments/assets/3b93f89d-1913-460a-bffc-8472badbe124" />  ### 支持信息 / Support information  DBX 版本 0.6.77  JDBC插件版本：v0.1.57，Windows 11 Desktop x64  ### 优先级（是否紧急） / Priority (urgency)  🔴 P0 紧急 · 下个版本必须修 / Urgent · Must fix next release  ### 补充信息 / Additional information  _No response_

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

### Incident Patch 1: `b465329d` (2026-12-03)
**Commit Message**: feat(migration): guide macOS users through Keychain access failures

Refs: #12944

**File**: `apps/desktop/src/components/migration/SecurityMigrationWizard.spec.ts` (modified, +12/-0)
```diff
@@ -5,6 +5,9 @@ import { useMigrationStore } from "@/stores/migrationStore";
 import Wizard from "./SecurityMigrationWizard.vue";
 const mocks = vi.hoisted(() => ({ save: vi.fn().mockRejectedValue(new Error("unavailable")) }));
 vi.mock("@/lib/backend/api", () => ({}));
+vi.mock("@/lib/backend/platform", () => ({ isMacOS: () => true }));
+const clipboard = vi.hoisted(() => ({ copy: vi.fn().mockResolvedValue(undefined) }));
+vi.mock("@/lib/common/clipboard", () => ({ copyToClipboard: clipboard.copy }));
 vi.mock("@/lib/backend/tauriRuntime", () => ({ isTauriRuntime: () => true }));
 vi.mock("@/i18n", () => ({ setLocale: vi.fn() }));
 vi.mock("vue-i18n", () => ({ useI18n: () => ({ t: (key: string) => key, locale: "en" }) }));
@@ -115,6 +118,15 @@ describe("migration failure actions", () => {
       expect(labels).not.toContain("migration.retryMigration");
       expect(root.querySelector("textarea")?.value).toContain('"keyRecoveryRequired": true');
       expect(root.textContent).toContain("User interaction is not allowed.");
+      expect(root.textContent).toContain("migration.errors.macKeychainAdvice");
+      const copyButton = Array.from(root.querySelectorAll("button")).find((button) => button.textContent === "migration.copyAgentPrompt");
+      expect(copyButton).toBeTruthy();
+      copyButton!.click();
+      await nextTick();
+      await nextTick();
+      expect(clipboard.copy).toHaveBeenCalledOnce();
+      expect(clipboard.copy.mock.calls[0][0]).toContain("User interaction is not allowed.");
+      expect(root.textContent).toContain("migration.agentPromptCopied");
       expect(root.querySelector("textarea")?.value).toContain("User interaction is not allowed.");
     } finally {
       app.unmount();
```

**File**: `apps/desktop/src/components/migration/SecurityMigrationWizard.vue` (modified, +19/-0)
```diff
@@ -3,6 +3,9 @@ import { computed, ref, nextTick } from "vue";
 import { useI18n } from "vue-i18n";
 import * as api from "@/lib/backend/api";
 import { isTauriRuntime } from "@/lib/backend/tauriRuntime";
+import { isMacOS } from "@/lib/backend/platform";
+import { copyToClipboard } from "@/lib/common/clipboard";
+import { buildMacKeychainAgentPrompt } from "./macKeychainAgentPrompt";
 import { setLocale, type Locale } from "@/i18n";
 import { LOCALE_OPTIONS } from "@/lib/app/localeOptions";
 import { saveTextFile } from "@/lib/export/saveTextFile";
@@ -26,6 +29,8 @@ const diagnosticText = computed(() => (props.store.state.error ? JSON.stringify(
 const exportingDiagnostic = ref(false);
 const canRevealPaths = computed(() => isTauriRuntime());
 const errorCode = computed(() => props.store.state.errorCode);
+// Keychain ACL/signature failures cannot be fixed from inside DBX, so give macOS users the manual recovery path.
+const showMacKeychainAdvice = computed(() => errorCode.value === "KEYRING_ACCESS_FAILED" && isMacOS());
 const errorMessage = computed(() => props.store.state.errorMessage);
 const keyRecoveryRequired = computed(() => props.store.state.status?.keyRecoveryRequired === true);
 const errorAdviceKey = computed(() => {
@@ -76,6 +81,15 @@ async function revealPath(path: string | null | undefined) {
     /* the path stays visible so it can still be copied manually */
   }
 }
+const agentPromptCopied = ref(false);
+async function copyAgentPrompt() {
+  try {
+    await copyToClipboard(buildMacKeychainAgentPrompt({ errorCode: errorCode.value, errorDetail: status.value?.errorDetail, keySource: status.value?.keySource }));
+    agentPromptCopied.value = true;
+  } catch {
+    agentPromptCopied.value = false;
+  }
+}
 async function diagnostic() {
   if (exportingDiagnostic.value) return;
   exportingDiagnostic.value = true;
@@ -176,6 +190,11 @@ async function diagnostic() {
             <p v-if="errorMessage">{{ errorMessage }}</p>
             <p v-if="status?.errorDetail" class="break-all text-xs opacity-80">{{ status.errorDetail }}</p>
             <p v-if="!recoveryView">{{ t(errorAdviceKey) }}</p>
+            <p v-if="showMacKeychainAdvice" class="break-words text-xs">{{ t("migration.errors.macKeychainAdvice") }}</p>
+            <div v-if="showMacKeychainAdvice" class="flex flex-wrap items-center gap-2 pt-1">
+              <button class="rounded-md border border-destructive/40 px-3 py-1 text-xs" @click="copyAgentPrompt">{{ t("migration.copyAgentPrompt") }}</button>
+              <span v-if="agentPromptCopied" role="status" class="text-xs">{{ t("migration.agentPromptCopied") }}</span>
+            </div>
             <p v-if="props.store.state.resetFailure">{{ props.store.state.resetFailure.code }} ({{ props.store.state.resetFailure.stage }})</p>
             <p v-if="props.store.state.resetFailure?.backupPath" class="break-all">{{ t("migration.backupPath") }} {{ props.store.state.resetFailure.backupPath }}</p>
           </div>
```

**File**: `apps/desktop/src/components/migration/macKeychainAgentPrompt.spec.ts` (added, +19/-0)
```diff
@@ -0,0 +1,19 @@
+import { describe, expect, it } from "vitest";
+import { buildMacKeychainAgentPrompt } from "./macKeychainAgentPrompt";
+
+describe("buildMacKeychainAgentPrompt", () => {
+  it("includes the diagnostic facts and the read-only service/account", () => {
+    const prompt = buildMacKeychainAgentPrompt({ errorCode: "KEYRING_ACCESS_FAILED", errorDetail: "User interaction is not allowed.", keySource: "unavailable" });
+    expect(prompt).toContain("DBX error code: KEYRING_ACCESS_FAILED");
+    expect(prompt).toContain("Platform detail: User interaction is not allowed.");
+    expect(prompt).toContain("-s com.dbx.app.secret-store.v1 -a local-data-encryption-key");
+  });
+  it("never asks the agent to reveal the key or modify the keychain", () => {
+    const commands = buildMacKeychainAgentPrompt({})
+      .split("\n")
+      .filter((line) => /^\d+\. /.test(line));
+    expect(commands.length).toBeGreaterThan(0);
+    for (const line of commands) expect(line).not.toMatch(/ -[wg]\b|delete-|add-|import|unlock|set-/);
+    expect(buildMacKeychainAgentPrompt({})).toContain("DBX error code: unknown");
+  });
+});
```

**File**: `apps/desktop/src/components/migration/macKeychainAgentPrompt.ts` (added, +32/-0)
```diff
@@ -0,0 +1,32 @@
+// Read-only troubleshooting prompt a user can hand to a local AI agent when the
+// macOS Keychain refuses access to the DBX secret-store key. Deliberately avoids
+// `-w`/`-g` so neither the key nor any password can reach the agent transcript.
+export interface MacKeychainPromptContext {
+  errorCode?: string | null;
+  errorDetail?: string | null;
+  keySource?: string | null;
+}
+
+export function buildMacKeychainAgentPrompt(context: MacKeychainPromptContext): string {
+  const facts = [`DBX error code: ${context.errorCode || "unknown"}`, context.errorDetail ? `Platform detail: ${context.errorDetail}` : null, context.keySource ? `Key source: ${context.keySource}` : null].filter(Boolean);
+  return `DBX (a database client) cannot start on my Mac because the macOS Keychain refuses access to its encryption key.
+${facts.join("\n")}
+
+Please investigate READ-ONLY and report back. Rules:
+- Never run delete, add, import, unlock, set-* or any other modifying \`security\` subcommand, and never change or delete a Keychain item.
+- Never pass -w or -g to security, and never print, log or save any key or password.
+- Do not modify anything under ~/Library/Application Support/dbx (ls -l only) and do not reinstall or reset DBX.
+- Replace my user name and host name with <user> and <host> in your report.
+
+Run and summarize:
+1. sw_vers; uname -m
+2. security find-generic-password -s com.dbx.app.secret-store.v1 -a local-data-encryption-key   (attributes only: does the item exist, and in which keychain?)
+3. security dump-keychain ~/Library/Keychains/login.keychain-db 2>/dev/null | grep -c com.dbx.app.secret-store.v1   (count only: are there duplicates?)
+4. security list-keychains -d user; security default-keychain -d user
+5. security show-keychain-info ~/Library/Keychains/login.keychain-db   (locked? auto-lock settings?)
+6. codesign -dv --verbose=4 /Applications/DBX.app 2>&1 | head -40
+7. codesign --verify --deep --strict --verbose=2 /Applications/DBX.app 2>&1 | tail -5; spctl -a -vv /Applications/DBX.app 2>&1
+8. ls -l "$HOME/Library/Application Support/dbx/"   (is secret.key present? permissions only)
+
+Finish with a short summary: whether the Keychain item exists and is unique, whether the login keychain is locked, whether DBX.app is correctly signed (team ID), and anything suspicious. Do not delete or recreate anything on your own — tell me what you found and wait.`;
+}
```

**File**: `apps/desktop/src/i18n/__tests__/migrationMacKeychainAdviceParity.spec.ts` (added, +53/-0)
```diff
@@ -0,0 +1,53 @@
+import { describe, expect, it } from "vitest";
+import az from "../locales/az";
+import en from "../locales/en";
+import es from "../locales/es";
+import fr from "../locales/fr";
+import id from "../locales/id";
+import it_ from "../locales/it";
+import ja from "../locales/ja";
+import ko from "../locales/ko";
+import pl from "../locales/pl";
+import ptBR from "../locales/pt-BR";
+import ru from "../locales/ru";
+import th from "../locales/th";
+import tr from "../locales/tr";
+import zhCN from "../locales/zh-CN";
+import zhTW from "../locales/zh-TW";
+
+const locales: Array<[string, Record<string, unknown>]> = [
+  ["az", az],
+  ["en", en],
+  ["es", es],
+  ["fr", fr],
+  ["id", id],
+  ["it", it_],
+  ["ja", ja],
+  ["ko", ko],
+  ["pl", pl],
+  ["pt-BR", ptBR],
+  ["ru", ru],
+  ["th", th],
+  ["tr", tr],
+  ["zh-CN", zhCN],
+  ["zh-TW", zhTW],
+];
+
+// The macOS Keychain recovery advice carries a copy-paste command, so every
+// locale must keep the exact command and key file path intact.
+describe("migration macOS Keychain advice locale parity", () => {
+  it.each(locales)("%s keeps the recovery command and key path", (name, locale) => {
+    const advice = (locale as { migration: { errors: Record<string, string> } }).migration.errors.macKeychainAdvice;
+    expect(advice, `${name}: migration.errors.macKeychainAdvice`).toBeTypeOf("string");
+    expect(advice).toContain("security find-generic-password -s com.dbx.app.secret-store.v1 -a local-data-encryption-key -w");
+    expect(advice).toContain("~/Library/Application Support/dbx/secret.key");
+  });
+
+  it.each(locales)("%s labels the agent prompt button", (name, locale) => {
+    const migration = (locale as { migration: Record<string, unknown> }).migration;
+    for (const key of ["copyAgentPrompt", "agentPromptCopied"]) {
+      expect(migration[key], `${name}: migration.${key}`).toBeTypeOf("string");
+      expect((migration[key] as string).trim()).not.toBe("");
+    }
+  });
+});
```

**File**: `apps/desktop/src/i18n/locales/az.ts` (modified, +4/-0)
```diff
@@ -11809,6 +11809,8 @@ export default withEnglishFallback({
     enter: "DBX-ə daxil ol",
     deleteBackup: "Ehtiyat nüsxəni sil",
     exportDiagnostic: "Diaqnostikanı ixrac et",
+    copyAgentPrompt: "AI agenti üçün promptu kopyala",
+    agentPromptCopied: "Kopyalandı. Yalnız oxuma diaqnostikası üçün lokal AI agentinə (Claude Code, Codex…) yapışdırın.",
     openDataDir: "Məlumat qovluğunu aç",
     exit: "DBX-dən çıx",
     confirmDelete: "Köçürmə ehtiyat nüsxəsi silinsin?",
@@ -11823,6 +11825,8 @@ export default withEnglishFallback({
       cleanupAdvice: "Ehtiyat qovluğunun icazələrini yoxlayın və yenidən cəhd edin.",
       genericAdvice: "Problemi həll edib yenidən cəhd edin.",
       keyProviderAdvice: "DBX-in etimadnamə yaddaşına daxil ola bildiyini yoxlayın. Problem davam edərsə DBX_SECRET_KEY_FILE qurun. Mövcud DBX açarını silməyin.",
+      macKeychainAdvice:
+        "macOS: DBX-i bağlayın, Terminal-da `security find-generic-password -s com.dbx.app.secret-store.v1 -a local-data-encryption-key -w` əmrini icra edin və Keychain girişinə icazə verin. 43 simvollu açar çıxarsa, onu ~/Library/Application Support/dbx/secret.key faylına (icazə 600) yazıb yenidən cəhd edin. Xəta çıxarsa, diaqnostikanı ixrac edib GitHub-da bildirin. Keychain elementini heç vaxt silməyin.",
       backupAdvice: "Məlumat qovluğunun yazıla bildiyini və boş yer olduğunu yoxlayın.",
       jsonAdvice: "Göstərilən faylı düzəldib yenidən cəhd edin.",
       verifyAdvice: "Yoxlama uğurlu olana qədər ehtiyat nüsxəni saxlayın.",
```

**File**: `apps/desktop/src/i18n/locales/en.ts` (modified, +4/-0)
```diff
@@ -14944,6 +14944,8 @@ export default {
     launching: "Starting DBX…",
     deleteBackup: "Delete backup",
     exportDiagnostic: "Export redacted diagnostics",
+    copyAgentPrompt: "Copy prompt for AI agent",
+    agentPromptCopied: "Copied. Paste it into a local AI agent (Claude Code, Codex, …) for read-only diagnosis.",
     openDataDir: "Open data directory",
     openBackupDir: "Open backup location",
     exit: "Exit DBX",
@@ -14955,6 +14957,8 @@ export default {
       cleanupAdvice: "Check backup directory permissions and retry deleting the backup. Your migrated data is ready to use.",
       genericAdvice: "Fix the issue above and retry. Your original data is still available.",
       keyProviderAdvice: "Check that DBX can access its credential store. If access still fails, configure a persistent DBX_SECRET_KEY_FILE. Do not delete the existing DBX key item.",
+      macKeychainAdvice:
+        "macOS: quit DBX, run `security find-generic-password -s com.dbx.app.secret-store.v1 -a local-data-encryption-key -w` in Terminal and allow the Keychain prompt. If it prints a 43-character key, save it to ~/Library/Application Support/dbx/secret.key (permission 600) and retry. If it prints an error, export the diagnostic and report it on GitHub. Never delete the Keychain item.",
       backupAdvice: "Check that the data directory is writable and has enough free space.",
       jsonAdvice: "Repair the reported legacy JSON file, then retry the migration.",
       verifyAdvice: "Keep the backup and retry. Do not delete migration backups until verification succeeds.",
```

**File**: `apps/desktop/src/i18n/locales/es.ts` (modified, +4/-0)
```diff
@@ -14614,6 +14614,8 @@ export default withEnglishFallback({
     enter: "Entrar en DBX",
     deleteBackup: "Eliminar copia",
     exportDiagnostic: "Exportar diagnóstico",
+    copyAgentPrompt: "Copiar prompt para agente de IA",
+    agentPromptCopied: "Copiado. Pégalo en un agente de IA local (Claude Code, Codex…) para un diagnóstico de solo lectura.",
     openDataDir: "Abrir directorio de datos",
     exit: "Salir de DBX",
     confirmDelete: "¿Eliminar la copia de migración?",
@@ -14628,6 +14630,8 @@ export default withEnglishFallback({
       cleanupAdvice: "Comprueba los permisos del directorio y vuelve a intentarlo.",
       genericAdvice: "Soluciona el problema y vuelve a intentarlo.",
       keyProviderAdvice: "Comprueba que DBX pueda acceder a su almacén de credenciales. Si sigue fallando, configura DBX_SECRET_KEY_FILE. No elimines la clave existente de DBX.",
+      macKeychainAdvice:
+        "macOS: cierra DBX, ejecuta `security find-generic-password -s com.dbx.app.secret-store.v1 -a local-data-encryption-key -w` en Terminal y permite el acceso al llavero. Si muestra una clave de 43 caracteres, guárdala en ~/Library/Application Support/dbx/secret.key (permiso 600) y reinténtalo. Si muestra un error, exporta el diagnóstico e infórmalo en GitHub. No elimines nunca el elemento del llavero.",
       backupAdvice: "Comprueba que el directorio permite escribir y tiene espacio suficiente.",
       jsonAdvice: "Repara el archivo indicado y vuelve a intentarlo.",
       verifyAdvice: "Conserva la copia hasta que la verificación sea correcta.",
```

---

### Incident Patch 2: `de7c1723` (2026-12-03)
**Commit Message**: fix(migration): surface the platform keychain failure detail

Refs: #12944

**File**: `apps/desktop/src/components/migration/SecurityMigrationWizard.spec.ts` (modified, +3/-0)
```diff
@@ -93,6 +93,7 @@ describe("migration failure actions", () => {
       backupRequired: false,
       errorCode: "KEYRING_ACCESS_FAILED",
       errorMessage: "The platform credential store refused access",
+      errorDetail: "Platform secure storage failure: User interaction is not allowed.",
     };
     const backend = {
       migrationStatus: vi.fn().mockResolvedValue(recoveryStatus),
@@ -113,6 +114,8 @@ describe("migration failure actions", () => {
       expect(labels).not.toContain("migration.start");
       expect(labels).not.toContain("migration.retryMigration");
       expect(root.querySelector("textarea")?.value).toContain('"keyRecoveryRequired": true');
+      expect(root.textContent).toContain("User interaction is not allowed.");
+      expect(root.querySelector("textarea")?.value).toContain("User interaction is not allowed.");
     } finally {
       app.unmount();
     }
```

**File**: `apps/desktop/src/components/migration/SecurityMigrationWizard.vue` (modified, +1/-0)
```diff
@@ -174,6 +174,7 @@ async function diagnostic() {
             </p>
             <p v-if="errorCode">{{ t("migration.errorCode", { code: errorCode }) }}</p>
             <p v-if="errorMessage">{{ errorMessage }}</p>
+            <p v-if="status?.errorDetail" class="break-all text-xs opacity-80">{{ status.errorDetail }}</p>
             <p v-if="!recoveryView">{{ t(errorAdviceKey) }}</p>
             <p v-if="props.store.state.resetFailure">{{ props.store.state.resetFailure.code }} ({{ props.store.state.resetFailure.stage }})</p>
             <p v-if="props.store.state.resetFailure?.backupPath" class="break-all">{{ t("migration.backupPath") }} {{ props.store.state.resetFailure.backupPath }}</p>
```

**File**: `apps/desktop/src/lib/backend/migration.ts` (modified, +1/-0)
```diff
@@ -22,6 +22,7 @@ export interface MigrationPreflight {
   backupPath?: string | null;
   errorMessage?: string | null;
   errorCode?: string | null;
+  errorDetail?: string | null;
   dataDir?: string;
   backupDir?: string;
   keyFileConfigured?: boolean;
```

**File**: `apps/desktop/src/stores/migrationStore.ts` (modified, +1/-0)
```diff
@@ -184,6 +184,7 @@ export function useMigrationStore(backend: MigrationApi = api) {
       keyStatus: s?.keyStatus,
       backupPath: s?.backupPath,
       errorCode: state.errorCode,
+      errorDetail: s?.errorDetail,
     };
   }
   function enter() {
```

**File**: `crates/dbx-core/src/persistence/storage.rs` (modified, +31/-0)
```diff
@@ -400,6 +400,12 @@ pub struct MigrationPreflight {
     pub backup_path: Option<String>,
     pub error_message: Option<String>,
     pub error_code: Option<String>,
+    /// Platform credential-store failure text (for example the macOS
+    /// Keychain status message) behind `error_code`. Never contains key
+    /// material; surfaced so diagnostics can tell ACL, locked-keychain and
+    /// signature failures apart.
+    #[serde(default)]
+    pub error_detail: Option<String>,
     pub data_dir: String,
     pub backup_dir: String,
     pub key_file_configured: bool,
@@ -1515,6 +1521,15 @@ fn migration_error_code(error: &str) -> &'static str {
     }
 }
 
+/// The text after a `KEYRING_*_FAILED:` code, which carries the platform
+/// credential store failure. Other error codes have no useful detail.
+fn keyring_error_detail(error: &str) -> Option<String> {
+    ["KEYRING_ACCESS_FAILED", "KEYRING_WRITE_FAILED"].iter().find_map(|code| {
+        let rest = error.split_once(code)?.1.trim_start_matches(':').trim();
+        (!rest.is_empty()).then(|| rest.to_string())
+    })
+}
+
 fn migration_safe_message(code: &str, _error: &str) -> String {
     match code {
         "MIGRATION_STATE_WRITE_FAILED" => {
@@ -2178,6 +2193,7 @@ impl Storage {
             backup_path: stored.backup_path,
             error_message,
             error_code,
+            error_detail: key_probe.as_ref().err().and_then(|error| keyring_error_detail(error)),
             data_dir: self.data_dir().to_string_lossy().to_string(),
             backup_dir: self.data_dir().to_string_lossy().to_string(),
             key_file_configured: std::env::var_os("DBX_SECRET_KEY_FILE").is_some(),
@@ -11661,6 +11677,7 @@ mod tests {
 
         let cached = storage.inspect_data_migration().await.unwrap();
         assert_eq!(cached.error_code.as_deref(), Some("KEYRING_ACCESS_FAILED"));
+        assert_eq!(cached.error_detail.as_deref(), Some("cached locked keyring"));
         assert_eq!(storage.resolve_secret_key(false).err().unwrap(), cached_error);
 
         let retried = storage.retry_data_migration_inspection().await.unwrap();
@@ -17724,6 +17741,20 @@ mod tests {
         );
     }
 
+    #[test]
+    fn keyring_error_detail_keeps_the_platform_failure_text_only() {
+        assert_eq!(
+            super::keyring_error_detail(
+                "KEYRING_ACCESS_FAILED: Platform secure storage failure: User interaction is not allowed."
+            )
+            .as_deref(),
+            Some("Platform secure storage failure: User interaction is not allowed.")
+        );
+        assert_eq!(super::keyring_error_detail("KEYRING_WRITE_FAILED: denied").as_deref(), Some("denied"));
+        assert_eq!(super::keyring_error_detail("KEYRING_ACCESS_FAILED"), None);
+        assert_eq!(super::keyring_error_detail("KEY_PROVIDER_UNAVAILABLE"), None);
+    }
+
     #[tokio::test]
     async fn stored_connection_count_reads_the_table_without_loading_secrets() {
         let dir = tempfile::tempdir().unwrap();
```

---

### Incident Patch 3: `b5b83358` (2026-12-03)
**Commit Message**: fix(mongodb): fetch large document pages in chunks so the filter builder gets fields (#16206) (#16217)

An opened MongoDB collection fetched the whole page size in one request. Mongo
documents are routinely hundreds of KB, so a 1000/2000-row page turned into a
205 MB / 410 MB JSON payload (the backend ships `documents` and
`extended_documents`, i.e. every document twice). Preparing that payload in the
webview took 8-16 s and used ~0.4-0.8 GB of heap; when it never finished, no
document was ever committed.

The document filter builder derives its field list from the loaded documents
(`documentFilterFieldTree` -> `documentFieldPathTreeFromDocuments`), so a page
that never landed left the filter funnel with no fields at all — issue #16206.
The table view also showed nothing, because the only ErrorBanner lived in the
document pane that is not rendered in table view.

Fetch MongoDB pages in 200-document chunks instead: each chunk commits as it
arrives, so the first 200 rows (and therefore the field list) are available
after one small round trip, a later chunk failure keeps the rows already loaded,
and cancel targets the chunk that is actually in flight. Also surface load
errors in the t

**File**: `apps/desktop/src/components/document/DocumentBrowser.vue` (modified, +74/-22)
```diff
@@ -529,6 +529,14 @@ const documentFilterComposingEditors = new Set<string>();
 const documentFilterCompositionEndedAt = new Map<string, number>();
 const DOCUMENT_FILTER_IME_COMPOSITION_END_GRACE_MS = 120;
 
+/// MongoDB documents are routinely hundreds of KB, so one large page can turn
+/// into a multi-hundred-megabyte IPC payload that the webview takes tens of
+/// seconds to materialize (or never finishes parsing at all). Pages are fetched
+/// in chunks of this size instead, which keeps every round trip small and lets
+/// the first chunk land — and the filter builder get its field list — long
+/// before the last one arrives (#16206).
+const DOCUMENT_FETCH_CHUNK_SIZE = 200;
+
 const selectedDoc = computed(() => {
   if (selectedIdx.value === null) return null;
   return documents.value[selectedIdx.value] ?? null;
@@ -854,6 +862,9 @@ const documentStructuredFilterCount = computed(() => {
 const currentDocumentFilterModeOptions = computed(() => documentFilterModeOptionsFor(documentStoreProvider.value.kind));
 const documentLoadingLabelKey = computed(() => (documentLoadCancelling.value ? "common.stopping" : "common.loading"));
 let documentLoadingTimer: ReturnType<typeof setInterval> | undefined;
+/// Backend execution id of the in-flight document request (a chunk of the page
+/// when the page is fetched in pieces); user cancel targets this one.
+let activeDocumentChunkExecutionId = "";
 
 function createDocumentFilterRule(): DocumentFilterRule {
   const fieldName = documentFilterFieldOptions.value[0] ?? "";
@@ -2010,6 +2021,7 @@ async function load(options: { page?: number; append?: boolean; offset?: number;
   const executionId = uuid();
   loading.value = true;
   documentLoadExecutionId.value = executionId;
+  activeDocumentChunkExecutionId = "";
   documentLoadCancelling.value = false;
   startDocumentLoadingTimer();
   error.value = "";
@@ -2045,24 +2057,55 @@ async function load(options: { page?: number; append?: boolean; offset?: number;
     const skip = storeKind === "dynamodb" || storeKind === "elasticsearch" ? 0 : (options.offset ?? requestPage * pageSize.value);
     const requestedLimit = options.limit ?? pageSize.value;
     const requestLimit = storeKind === "elasticsearch" ? Math.min(requestedLimit, ELASTICSEARCH_DEFAULT_MAX_RESULT_WINDOW) : requestedLimit;
-    const result = await api.documentFindDocuments(connectionId, database, collection, skip, requestLimit, filter, undefined, sort, undefined, executionId, cursor, storeKind === "elasticsearch");
-    if (documentLoadExecutionId.value !== executionId) return;
-    if (connectionId !== props.connectionId || database !== props.database || collection !== props.collection || storeKind !== documentStoreProvider.value.kind) return;
-    const nextDocuments =
-      (storeKind === "elasticsearch" || storeKind === "solr") && result.raw_documents?.length === result.documents.length
-        ? result.raw_documents.map((raw, index) => {
-            try {
-              return asRecord(parseJsonPreservingLargeNumbers(raw));
-            } catch {
-              return asRecord(result.documents[index]);
-            }
-          })
-        : result.documents.map(asRecord);
-    const hasTypePreservingCopyDocuments = result.extended_documents?.length === nextDocuments.length;
-    const nextCopyDocuments = hasTypePreservingCopyDocuments ? result.extended_documents!.map(asRecord) : nextDocuments;
-    // Commit page + rows together so stale rows never briefly show last-page indexes.
-    if (options.page !== undefined) page.value = options.page;
-    commitLoadedDocuments(nextDocuments, nextCopyDocuments, hasTypePreservingCopyDocuments, options.append === true, storeKind);
+    const chunkedFetch = storeKind === "mongodb" && requestLimit > DOCUMENT_FETCH_CHUNK_SIZE;
+    let result: Awaited<ReturnType<typeof api.documentFindDocuments>>;
+    let loadedRowCount = 0;
+    if (chunkedFetch) {
+      // The provider only reports the total for the unfiltered collection here, so
+      // every chunk carries the same conditions and only the offset moves.
+      let firstChunk: Awaited<ReturnType<typeof api.documentFindDocuments>> | undefined;
+      while (loadedRowCount < requestLimit) {
+        // Every chunk is its own backend execution (the request id is what
+        // cancel targets), while `documentLoadExecutionId` stays the identity of
+        // the whole page load so late chunks cannot commit after a newer load.
+        const chunkExecutionId = loadedRowCount === 0 ? executionId : uuid();
+        activeDocumentChunkExecutionId = chunkExecutionId;
+        const chunkLimit = Math.min(DOCUMENT_FETCH_CHUNK_SIZE, requestLimit - loadedRowCount);
+        const chunk = await api.documentFindDocuments(connectionId, database, collection, skip + loadedRowCount, chunkLimit, filter, undefined, sort, undefined, chunkExecutionId, undefined, false);
+        if (documentLoadExecutionId.value !== executionId) return;
+        if (connectionId !== pr
```

**File**: `apps/desktop/src/components/document/__tests__/DocumentBrowserMongoPageFetch.spec.ts` (added, +258/-0)
```diff
@@ -0,0 +1,258 @@
+// @vitest-environment happy-dom
+
+import { createApp, defineComponent, h, nextTick, type App } from "vue";
+import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";
+
+const backend = vi.hoisted(() => ({
+  documentFindDocuments: vi.fn(),
+  documentCountDocuments: vi.fn(),
+  cancelQuery: vi.fn(),
+  closeQuerySession: vi.fn(),
+  ensureConnected: vi.fn(),
+  getConfig: vi.fn(),
+  documentInsertDocument: vi.fn(),
+  documentUpdateDocument: vi.fn(),
+  documentDeleteDocument: vi.fn(),
+  documentSaveMeilisearchBatch: vi.fn(),
+}));
+
+const dataGrid = vi.hoisted(() => ({
+  rows: [] as unknown[],
+  columns: [] as string[],
+}));
+
+const settings = vi.hoisted(() => ({
+  editorSettings: {
+    pageSize: 2,
+    tableOpenPageSize: 1000,
+    infiniteScroll: false,
+    mongoViewMode: "table" as "document" | "table",
+    columnWidthDensity: "standard" as "compact" | "standard" | "comfortable",
+    dataGridRenderMode: "canvas" as "canvas" | "dom",
+    tableFontFamily: "system-ui",
+    tableFontSize: 12,
+    numericColumnRightAlign: true,
+    confirmDangerousSqlExecution: true,
+    exportBatchSize: 2,
+    exportRowLimitEnabled: false,
+    exportRowLimit: 100_000,
+  },
+  updateEditorSettings: vi.fn(),
+}));
+
+vi.mock("vue-i18n", async (importOriginal) => ({
+  ...(await importOriginal<typeof import("vue-i18n")>()),
+  useI18n: () => ({ t: (key: string) => key }),
+}));
+
+vi.mock("@/lib/backend/api", () => ({
+  getColumns: vi.fn(),
+  documentFindDocuments: backend.documentFindDocuments,
+  documentCountDocuments: backend.documentCountDocuments,
+  dynamodbDescribeTable: vi.fn(),
+  cancelQuery: backend.cancelQuery,
+  closeQuerySession: backend.closeQuerySession,
+  documentInsertDocument: backend.documentInsertDocument,
+  documentUpdateDocument: backend.documentUpdateDocument,
+  documentDeleteDocument: backend.documentDeleteDocument,
+  documentSaveMeilisearchBatch: backend.documentSaveMeilisearchBatch,
+}));
+
+vi.mock("@/stores/connectionStore", () => ({
+  useConnectionStore: () => ({ ensureConnected: backend.ensureConnected, getConfig: backend.getConfig }),
+}));
+
+vi.mock("@/stores/settingsStore", () => ({
+  TABLE_FONT_SIZE_MIN: 8,
+  TABLE_FONT_SIZE_MAX: 16,
+  useSettingsStore: () => settings,
+}));
+
+vi.mock("@/components/grid/DataGrid.vue", () => ({
+  default: defineComponent({
+    name: "DataGridStub",
+    inheritAttrs: false,
+    props: {
+      result: { type: Object, required: true },
+      customSaveHandler: { type: Object, required: false },
+      pageOffset: { type: Number, required: false },
+      pageLimit: { type: Number, required: false },
+      pageSizePreference: { type: String, required: false },
+    },
+    setup(props, { expose }) {
+      expose({
+        visibleColumnCount: 2,
+        displayableColumnCount: 2,
+        hiddenColumnCount: 0,
+        orderedColumnLayoutOptions: [],
+        filteredColumnLayoutOptions: () => [],
+        toggleColumnVisibility: vi.fn(),
+        showAllColumns: vi.fn(),
+        invertColumnVisibility: vi.fn(),
+        hasCustomColumnOrder: false,
+        moveDisplayableColumn: vi.fn(),
+        resetColumnOrder: vi.fn(),
+        nullColumnsHidden: false,
+        canToggleAllNullColumns: false,
+        allNullColumnCount: 0,
+        toggleAllNullColumns: vi.fn(),
+        multiRowTranspose: false,
+        setMultiRowTranspose: vi.fn(),
+        resetInfiniteScrollState: vi.fn(),
+      });
+      return () => {
+        const result = props.result as { rows: unknown[]; columns?: string[] };
+        dataGrid.rows = result.rows;
+        dataGrid.columns = result.columns ?? [];
+        return h("div", { "data-testid": "data-grid" });
+      };
+    },
+  }),
+}));
+
+vi.mock("@/components/redis/RedisJsonEditor.vue", async () => {
+  const { defineComponent, h } = await import("vue");
+  return {
+    default: defineComponent({
+      props: { modelValue: { type: String, required: true } },
+      setup(props) {
+        return () => h("div", {}, props.modelValue);
+      },
+    }),
+  };
+});
+
+vi.mock("@/components/ui/popover", async () => {
+  const { defineComponent, h } = await import("vue");
+  const passthrough = (name: string) =>
+    defineComponent({
+      name,
+      setup(_, { slots }) {
+        return () => h("div", slots.default?.());
+      },
+    });
+  return { Popover: passthrough("PopoverStub"), PopoverTrigger: passthrough("PopoverTriggerStub"), PopoverContent: passthrough("PopoverContentStub") };
+});
+
+vi.mock("@/components/ui/select", async () => {
+  const { defineComponent, h } = await import("vue");
+  const passthrough = (name: string) =>
+    defineComponent({
+      name,
+      setup(_, { slots }) {
+        return () => h("div", slots.default?.());
+      },
+    });
+  return { Select: passthrough("SelectStub"), SelectContent: passthrough("SelectContentStub"), SelectItem: passthrough("SelectItemStub"), SelectTrigger: passthrough("SelectTri
```

#### Recent Merged Pull Requests:
- **PR #16250** (2026-12-03): feat(db-env): add SQL Server 2022 recipe with demo data (@eryajf)
- **PR #16243** (2026-12-04): improve(kafka): 优化消息列表和详情预览 (@zipg)
- **PR #16227** (2026-12-03): fix(sundb): 保留表结构 DDL 中的表和列注释 (@zipg)
- **PR #16219** (2026-12-03): fix(sundb): 修复导出 DDL 的索引、注释、序列和默认值 (@zipg)
- **PR #16217** (2026-12-03): fix(mongodb): fetch large document pages in chunks so the filter builder gets fields (#16206) (@zipg)
- **PR #16215** (2026-12-03): fix(sundb): 删除列时生成 SET UNUSED (@zipg)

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

## X. migration): guide macOS users through Keychain access failures

**RULE**:
When implementing operations in `apps/desktop/src/components/migration/SecurityMigrationWizard.spec.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in t8y2/dbx. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b465329d`: migration): guide macOS users through Keychain access failures. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/desktop/src/components/migration/SecurityMigrationWizard.spec.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
vi.mock("@/lib/backend/platform", () => ({ isMacOS: () => true }));
const clipboard = vi.hoisted(() => ({ copy: vi.fn().mockResolvedValue(undefined) }));
vi.mock("@/lib/common/clipboard", () => ({ copyToClipboard: clipboard.copy }));
      expect(root.textContent).toContain("migration.errors.macKeychainAdvice");
      const copyButton = Array.from(root.querySelectorAll("button")).find((button) => button.textContent === "migration.copyAgentPrompt");
      expect(copyButton).toBeTruthy();
      copyButton!.click();
      await nextTick();
      await nextTick();
      expect(clipboard.copy).toHaveBeenCalledOnce();
      expect(clipboard.copy.mock.calls[0][0]).toContain("User interaction is not allowed.");
      expect(root.textContent).toContain("migration.agentPromptCopied");
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b465329d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
