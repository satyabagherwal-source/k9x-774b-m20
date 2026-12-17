# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: t8y2-dbx-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "t8y2-dbx-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T01:09:18.402Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-t8y2-dbx-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [t8y2-dbx-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T01:09:18.402Z`  
> **Learning ID**: `LEARN-EVO-t8y2-dbx-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), F (Design Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from t8y2-dbx-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/t8y2-dbx-learnings.md`  
> **Source**: github ([https://github.com/t8y2/dbx](https://github.com/t8y2/dbx))  
> **Source Version**: `feab2354`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T01:09:02.791Z  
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
> **Harvest Timestamp**: 2026-12-17T01:09:02.784Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `t8y2/dbx`
- **Description**: lightweight cross-platform database client for 100+ databases, including MySQL, PostgreSQL, SQLite, Redis, MongoDB, DuckDB, SQL Server, and Dameng. Built-in AI, MCP Server, CLI, desktop and Docker. | 轻量级跨平台数据库管理工具，支持 MySQL、PostgreSQL、SQLite、Redis、MongoDB、达梦等 100+ 数据库，提供桌面端、Docker、CLI、内置 AI 助手和 MCP。
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 33575 stars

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
- **Issue #17244** (2026-12-16): **[Bug] Navicat导出的数据无法直接导入**
  *Symptoms*: ### 数据库类型和版本 / Database type and version  MySQL 8.0  ### 问题描述 / Problem description  <img width="980" height="722" alt="image" src="https://github.com/user-attachments/assets/a877dffb-80ab-4672-86c7-020bb81566cf" />  ### 支持信息 / Support information  DBX 版本 v0.6.82  ### 优先级（是否紧急） / Priority (urgency)  🔴 P0 紧急 · 下个版本必须修 / Urgent · Must fix next release  ### 补充信息 / Additional information  _No response_
  **Post-Mortem & Fix Analysis**:
  > <!-- dbx-similar-issues --> 以下 Issue 可能与当前问题相关：  - #16135  这些结果由机器人自动检索，尚未确认重复。如属于同一问题，建议在已有 Issue 中补充信息。

- **Issue #17230** (2026-12-16): **[Bug] 切换db时下拉数据被图片遮盖**
  *Symptoms*: ### 数据库类型和版本 / Database type and version  PostgreSQL 13  ### 问题描述 / Problem description  DB搜索下拉框全部被图片覆盖，如图所示。 <img width="723" height="541" alt="image" src="https://github.com/user-attachments/assets/5278bfe4-1dbd-425b-a933-18da118334fd" />  ### 支持信息 / Support information  DBX 版本: v0.6.82 (0.6.82-beta.20261215.1) 运行环境: 桌面端 操作系统: Windows 11 (10.0.26200.9974) 系统架构: x86_64 User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/159.0.0.0 Safari/537.36 Edg/159.0.0.0 数据库类型: postgres AI 供应商: Claude  ### 优先级（是否紧急） / Priority (urgency)  🔴 P0 紧急 · 下个版本必须修 / Urgent · Must fix next release  ### 补充信息 / Additional information  _No response_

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

### Incident Patch 1: `feab2354` (2026-12-16)
**Commit Message**: fix(connection): constrain connection badge icons in pickers

Closes #17230

**File**: `apps/desktop/src/components/icons/ConnectionPickerIcon.vue` (modified, +5/-2)
```diff
@@ -14,6 +14,9 @@ const connected = computed(() => !!(pinia && props.connection && useConnectionSt
 </script>
 
 <template>
-  <ConnectionBadgeIcon v-if="badge" :connection="connection" :connected="connected" />
-  <ConnectionIcon v-else :connection="connection" :class="{ 'saturate-50 opacity-70': pinia && !connected }" />
+  <!-- ConnectionBadgeIcon fills its parent, so keep the caller's size class on this wrapper. -->
+  <span class="inline-flex shrink-0">
+    <ConnectionBadgeIcon v-if="badge" :connection="connection" :connected="connected" class="size-full" />
+    <ConnectionIcon v-else :connection="connection" class="size-full" :class="{ 'saturate-50 opacity-70': pinia && !connected }" />
+  </span>
 </template>
```

**File**: `apps/desktop/src/components/icons/__tests__/ConnectionPickerIcon.spec.ts` (added, +61/-0)
```diff
@@ -0,0 +1,61 @@
+// @vitest-environment happy-dom
+import { afterEach, describe, expect, it } from "vitest";
+import { createApp, h, type App } from "vue";
+import { createPinia, setActivePinia } from "pinia";
+import ConnectionPickerIcon from "../ConnectionPickerIcon.vue";
+import { useConnectionStore } from "@/stores/connectionStore";
+import { useSettingsStore } from "@/stores/settingsStore";
+import type { ConnectionConfig } from "@/types/database";
+
+let app: App | undefined;
+let host: HTMLElement | undefined;
+
+function mountPicker(style: "badge" | "classic", dbType = "oceanbase") {
+  const pinia = createPinia();
+  setActivePinia(pinia);
+  useSettingsStore(pinia).editorSettings.sidebarConnectionIconStyle = style;
+  useConnectionStore(pinia).connectedIds.add("oceanbase");
+  host = document.createElement("div");
+  document.body.appendChild(host);
+  app = createApp({
+    render: () => h(ConnectionPickerIcon, { connection: { id: "oceanbase", name: "oceanbase", db_type: dbType } as ConnectionConfig, class: "h-3.5 w-3.5 shrink-0" }),
+  });
+  app.use(pinia);
+  app.mount(host);
+  return host.firstElementChild as HTMLElement;
+}
+
+afterEach(() => {
+  app?.unmount();
+  host?.remove();
+  app = undefined;
+  host = undefined;
+});
+
+describe("ConnectionPickerIcon", () => {
+  it("keeps a caller-sized wrapper around the sidebar badge icon", () => {
+    const root = mountPicker("badge");
+
+    expect(root.tagName).toBe("SPAN");
+    expect(root.classList.contains("inline-flex")).toBe(true);
+    expect(root.classList.contains("h-3.5")).toBe(true);
+    expect(root.classList.contains("w-3.5")).toBe(true);
+    expect(root.classList.contains("connection-badge")).toBe(false);
+
+    const badge = root.querySelector<HTMLElement>(":scope > .connection-badge");
+    expect(badge).not.toBeNull();
+    expect(badge?.classList.contains("size-full")).toBe(true);
+  });
+
+  it("keeps the same wrapper contract for classic connection icons", () => {
+    const root = mountPicker("classic");
+
+    expect(root.tagName).toBe("SPAN");
+    expect(root.classList.contains("inline-flex")).toBe(true);
+    expect(root.classList.contains("h-3.5")).toBe(true);
+    expect(root.classList.contains("w-3.5")).toBe(true);
+    const icon = root.querySelector<HTMLElement>(":scope > img.database-logo");
+    expect(icon).not.toBeNull();
+    expect(icon?.classList.contains("size-full")).toBe(true);
+  });
+});
```

---

### Incident Patch 2: `aeafa211` (2026-12-16)
**Commit Message**: fix(editor): restore completion after FROM and WHERE spaces (#17229)

* fix(editor): restore completion after FROM and WHERE spaces

* fix(editor): use supported array access for clause completion

**File**: `apps/desktop/src/components/editor/QueryEditor.vue` (modified, +3/-2)
```diff
@@ -2752,9 +2752,10 @@ const codeMirrorLifecycle = useQueryEditorCodeMirror({
                   insertedText += inserted.toString();
                   removedText += update.startState.doc.sliceString(fromA, toA);
                 });
-                // Recasing a keyword replaces the whole word, but the user only typed a space.
+                // The recase transaction replaces a word even though the user typed only Space.
                 const recasedOnSpace = update.transactions.every((tr) => !tr.docChanged || tr.annotation(keywordRecasedOnSpace));
-                scheduleDeferredCompletionTrigger(update.view, recasedOnSpace ? " " : insertedText, removedText);
+                const confirmedSqlServerKeyword = recasedOnSpace && props.databaseType === "sqlserver" && settingsStore.editorSettings.sqlServerSpaceConfirmsCompletion;
+                scheduleDeferredCompletionTrigger(update.view, recasedOnSpace ? " " : insertedText, removedText, confirmedSqlServerKeyword);
               }
             }
             if (update.transactions.some((tr) => tr.isUserEvent("input.paste"))) {
```

**File**: `apps/desktop/src/components/editor/useQueryEditorCompletion.ts` (modified, +7/-2)
```diff
@@ -341,6 +341,7 @@ export function useQueryEditorCompletion(options: QueryEditorCompletionOptions)
 
   let activeCompletionOrigin: SqlCompletionTriggerOrigin | null = null;
   let whitespaceOnlyInputDoc: Text | null = null;
+  let confirmedKeywordDoc: Text | null = null;
 
   function markTypedCompletionActivation() {
     typedCompletionActivationUntil = Date.now() + 500;
@@ -921,7 +922,7 @@ export function useQueryEditorCompletion(options: QueryEditorCompletionOptions)
       activeCompletionOrigin = originForSqlCompletionProvider(activeCompletionOrigin, context.explicit);
       const origin = activeCompletionOrigin;
       const whitespaceOnlyInput = whitespaceOnlyInputDoc === currentState.doc;
-      if (origin !== "explicit" && (settingsStore.editorSettings.completionTriggerMode === "manual" || isSqlIndentation(currentState.doc, position))) return null;
+      if (origin !== "explicit" && (settingsStore.editorSettings.completionTriggerMode === "manual" || confirmedKeywordDoc === currentState.doc || isSqlIndentation(currentState.doc, position))) return null;
       if (origin !== "explicit" && whitespaceOnlyInput && settingsStore.editorSettings.completionTriggerMode === "require-prefix") return null;
       if (origin !== "explicit" && whitespaceOnlyInput && !sqlWhitespaceCompletionContext(fullDoc, position, sqlCompletionDialectOptions())) return null;
       const analysis = await getEditorSqlCompletionAnalysis(fullDoc, position, currentState);
@@ -1216,10 +1217,13 @@ export function useQueryEditorCompletion(options: QueryEditorCompletionOptions)
     deferredCompletionTriggerTimer = null;
   }
 
-  function scheduleDeferredCompletionTrigger(currentView: EditorViewType, insertedText?: string, removedText = "") {
+  function scheduleDeferredCompletionTrigger(currentView: EditorViewType, insertedText?: string, removedText = "", confirmedKeyword = false) {
     clearDeferredCompletionTrigger();
     const version = deferredCompletionTriggerVersion;
     const expectedDoc = currentView.state.doc;
+    // Recasing uses an input.type transaction, which also invokes CodeMirror's implicit provider.
+    confirmedKeywordDoc = confirmedKeyword ? expectedDoc : null;
+    if (confirmedKeyword) return;
     const expectedSelection = currentView.state.selection;
     const delay = settingsStore.editorSettings.completionAutoActivationDelayMs;
     const mode = settingsStore.editorSettings.completionTriggerMode;
@@ -2212,6 +2216,7 @@ export function useQueryEditorCompletion(options: QueryEditorCompletionOptions)
     invalidateRequests() {
       clearDeferredCompletionTrigger();
       whitespaceOnlyInputDoc = null;
+      confirmedKeywordDoc = null;
       completionEpoch++;
       cancelEditorSqlCompletionAnalysis();
     },
```

**File**: `apps/desktop/src/lib/__tests__/sql/sqlCompletion.context.spec.ts` (modified, +17/-0)
```diff
@@ -17,6 +17,23 @@ import { sqlCompletionContextFromSemantic } from "@/lib/sql/semantic/completion"
 import { buildSqlSemanticModel } from "@/lib/sql/semantic/model";
 import { originForSqlCompletionProvider, originForTypedSqlCompletionStart, shouldAllowSqlCompletionTrigger, type SqlCompletionTriggerFacts } from "@/lib/sql/sqlCompletionTriggerPolicy";
 
+describe("SQL clause whitespace completion", () => {
+  it.each([
+    ["SELECT * FROM  ", "from"],
+    ["WITH c AS (SELECT * FROM orders) SELECT * FROM ", "from"],
+    ["SELECT * FROM orders WHERE  ", "where"],
+    ["UPDATE orders SET id = 1 WHERE ", "where"],
+    ["DELETE FROM orders WHERE ", "where"],
+  ])("recognizes %j", (sql, context) => {
+    expect(sqlWhitespaceCompletionContext(sql, sql.length)).toBe(context);
+  });
+
+  it.each(["SELECT * FROM |orders", "SELECT * FROM orders WHERE |id = 1", "SELECT EXTRACT(YEAR FROM |)", "SELECT a IS DISTINCT FROM |", "SELECT * FROM t -- WHERE |", "SELECT 'FROM |'"])("ignores whitespace in %j", (markedSql) => {
+    const cursor = markedSql.indexOf("|");
+    expect(sqlWhitespaceCompletionContext(markedSql.replace("|", ""), cursor)).toBeNull();
+  });
+});
+
 describe("SHOW CREATE TABLE completion", () => {
   const tables = [{ name: "orders_2026", schema: "sales", type: "table" as const, comment: "Archived orders" }];
   const metadata = { tables, schemas: ["sales"], columnsByTable: new Map() };
```

**File**: `apps/desktop/src/lib/sql/sqlCompletion.ts` (modified, +28/-15)
```diff
@@ -2503,16 +2503,10 @@ export function shouldAutoOpenSqlCompletion(sql: string, cursor: number, options
 const WHITESPACE_PROJECTION_BOUNDARIES = new Set(["from", "where", "group", "order", "having", "limit", "union", "intersect", "except", "join", "on", "set", "values", "returning", "into", "window"]);
 
 /**
- * Whether a whitespace-only edit landed where the old editor auto-opened column
- * completion: directly after `SELECT`/`DISTINCT`/`ALL` or a projection comma,
- * and directly after `SET` or an assignment comma in an UPDATE statement.
- *
- * #15925 treats whitespace as layout, but a blanket rule also swallowed these
- * positions (#16676). This is deliberately token-based and cheap: callers run it
- * before the full semantic analysis so ordinary `WHERE `/indentation spaces stay
- * free of schema work.
+ * SQL positions where a whitespace-only edit requests completion. Keep the
+ * check token-based so ordinary formatting spaces stay free of schema work.
  */
-export function sqlWhitespaceCompletionContext(sql: string, cursor: number, options: SqlSemanticBuildOptions = {}): "select-list" | "update-set" | "show-create-table" | null {
+export function sqlWhitespaceCompletionContext(sql: string, cursor: number, options: SqlSemanticBuildOptions = {}): "select-list" | "update-set" | "show-create-table" | "from" | "where" | null {
   const safeCursor = Math.max(0, Math.min(cursor, sql.length));
   if (!/\s/.test(sql[safeCursor - 1] ?? "")) return null;
   if (isSqlIdentifierStart(sql[safeCursor]) || /[`"[]/.test(sql[safeCursor] ?? "")) return null;
@@ -2536,18 +2530,20 @@ export function sqlWhitespaceCompletionContext(sql: string, cursor: number, opti
     kind: "root" | "paren" | "case";
     update: boolean;
     select: boolean;
+    delete: boolean;
+    from: boolean;
     set: boolean;
     boundary: boolean;
     last: SqlSemanticToken | null;
   }
-  const scopes: WhitespaceScope[] = [{ kind: "root", update: false, select: false, set: false, boundary: false, last: null }];
+  const scopes: WhitespaceScope[] = [{ kind: "root", update: false, select: false, delete: false, from: false, set: false, boundary: false, last: null }];
   let active = scopes[0]!;
 
   for (let index = 0; index < tokens.length; index += 1) {
     const token = tokens[index]!;
     const normalized = token.normalized;
     if (token.text === "(" || token.text === "\uFF08") {
-      scopes.push({ kind: "paren", update: false, select: false, set: false, boundary: false, last: null });
+      scopes.push({ kind: "paren", update: false, select: false, delete: false, from: false, set: false, boundary: false, last: null });
       active = scopes[scopes.length - 1]!;
       continue;
     }
@@ -2558,7 +2554,7 @@ export function sqlWhitespaceCompletionContext(sql: string, cursor: number, opti
       continue;
     }
     if (normalized === "case") {
-      scopes.push({ kind: "case", update: false, select: false, set: false, boundary: false, last: token });
+      scopes.push({ kind: "case", update: false, select: false, delete: false, from: false, set: false, boundary: false, last: token });
       active = scopes[scopes.length - 1]!;
       continue;
     }
@@ -2572,7 +2568,13 @@ export function sqlWhitespaceCompletionContext(sql: string, cursor: number, opti
       active.last = token;
       continue;
     }
-    if (normalized === "update") {
+    const clauseWord = token.kind === "word";
+    if (clauseWord && normalized === "from" && active.last?.normalized !== "distinct") {
+      active.from = true;
+      active.boundary = true;
+    } else if (clauseWord && normalized === "delete") {
+      active.delete = true;
+    } else if (normalized === "update") {
       active.update = true;
       active.boundary = false;
     } else if (normalized === "select") {
@@ -2589,15 +2591,26 @@ export function sqlWhitespaceCompletionContext(sql: string, cursor: number, opti
     active.last = token;
   }
 
-  if (active.boundary) return null;
   const last = active.last;
   if (!last) return null;
 
+  const lastWord = last.kind === "word" ? last.normalized : "";
+  const previousWord = tokens[tokens.length - 2]?.normalized;
+  const afterFrom = lastWord === "from" && active.from && (active.select || active.delete || active.update) && previousWord !== "distinct";
+  const afterWhere = lastWord === "where" && ((active.from && (active.select || active.delete)) || active.update);
+  if (afterFrom || afterWhere) {
+    // A space inserted inside a gap before an existing token is a layout edit.
+    let next = safeCursor;
+    while (sql[next] === " " || sql[next] === "\t") next++;
+    if (isSqlIdentifierStart(sql[next]) || /[`"[]/.test(sql[next] ?? "")) return null;
+    return afterFrom ? "from" : "where";
+  }
+  if (active.boundary) return null;
+
   if (active.update && active.set) {
     if (last.normalized === "set" || last.text === ",") return "update-set";
   }
   if (active.select) {
-    const lastWord = last.kind === "word" 
```

**File**: `packages/app-tests/sqlCompletion.test.ts` (modified, +6/-3)
```diff
@@ -2261,8 +2261,8 @@ test("auto-opens column completion after SELECT and UPDATE column-list keywords"
   assert.equal(shouldAutoOpenSqlCompletion("SELECT ", "SELECT ".length), false);
 });
 
-test("whitespace completion context is limited to projection and SET column slots", () => {
-  const cases: Array<[string, "select-list" | "update-set" | null]> = [
+test("whitespace completion context recognizes clause slots and skips layout edits", () => {
+  const cases: Array<[string, ReturnType<typeof sqlWhitespaceCompletionContext>]> = [
     ["SELECT | FROM public.users", "select-list"],
     ["SELECT DISTINCT | FROM public.users", "select-list"],
     ["SELECT id, | FROM public.users", "select-list"],
@@ -2272,7 +2272,10 @@ test("whitespace completion context is limited to projection and SET column slot
     ["UPDATE public.users SET id = COALESCE(1, | WHERE id = 1", null],
     ["SELECT (SELECT 1 WHERE|) FROM public.users", null],
     ["SELECT CASE WHEN id = 1 AND | END FROM public.users", null],
-    ["SELECT * FROM public.users WHERE |", null],
+    ["SELECT * FROM |", "from"],
+    ["SELECT * FROM public.users WHERE |", "where"],
+    ["SELECT * FROM |  public.users", null],
+    ["SELECT * FROM public.users WHERE |  id = 1", null],
     ["UPDATE users SET id = (SELECT 1), label = COALESCE(1, | NULL)", null],
     ["UPDATE users SET id = CASE WHEN id = 1 THEN 2 ELSE 3 END, | label = 'x'", "update-set"],
     ["SELECT CASE WHEN id = 1 THEN 2 ELSE 3 END, | label FROM users", "select-list"],
```

---

### Incident Patch 3: `a81a2227` (2026-12-16)
**Commit Message**: perf(test): fold table-driven tests and drop non-core UI suites

**File**: `.github/scripts/ci-workflow.test.mjs` (modified, +3/-3)
```diff
@@ -137,11 +137,11 @@ test("stable Rust, Agent and overall gates always inspect selected upstream resu
   }
 });
 
-test("frontend tests use two shards on separate runners", () => {
+test("frontend tests use four shards on separate runners", () => {
   const content = job("frontend-test");
   assert.match(content, /fail-fast: false/);
-  assert.match(content, /shard: \[1, 2\]/);
-  assert.ok(content.includes("--shard=${{ matrix.shard }}/2"));
+  assert.match(content, /shard: \[1, 2, 3, 4\]/);
+  assert.ok(content.includes("--shard=${{ matrix.shard }}/4"));
   assert.ok(content.includes("--reporter=github-actions"));
   assert.ok(content.includes("ci-vitest-file-timing-reporter.mjs"));
   assert.doesNotMatch(job("frontend-typecheck"), /vitest|oxfmt|oxlint/);
```

**File**: `.github/workflows/ci.yml` (modified, +4/-4)
```diff
@@ -113,8 +113,8 @@ jobs:
     strategy:
       fail-fast: false
       matrix:
-        shard: [1, 2]
-    name: frontend-test (${{ matrix.shard }}/2)
+        shard: [1, 2, 3, 4]
+    name: frontend-test (${{ matrix.shard }}/4)
     steps:
       - uses: actions/checkout@v7
 
@@ -134,10 +134,10 @@ jobs:
 
       - name: Run frontend test shard
         env:
-          VITEST_SHARD: ${{ matrix.shard }}/2
+          VITEST_SHARD: ${{ matrix.shard }}/4
         run: >-
           pnpm exec vitest run
-          --shard=${{ matrix.shard }}/2
+          --shard=${{ matrix.shard }}/4
           --reporter=default
           --reporter=github-actions
           --reporter=./.github/scripts/ci-vitest-file-timing-reporter.mjs
```

**File**: `apps/desktop/src/__tests__/StartupGate.spec.ts` (removed, +0/-214)
```diff
@@ -1,214 +0,0 @@
-// @vitest-environment happy-dom
-
-import { createApp, defineComponent, h, nextTick, type App } from "vue";
-import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";
-
-const mocks = vi.hoisted(() => ({
-  desktop: vi.fn(),
-  appImported: vi.fn(),
-  reloadLocale: vi.fn(),
-  migrationStatus: vi.fn(),
-  migrationStart: vi.fn(),
-  migrationRetry: vi.fn(),
-  migrationCleanupBackups: vi.fn(),
-  loadWebCapabilities: vi.fn(),
-}));
-vi.mock("@/lib/backend/tauriRuntime", () => ({ isTauriRuntime: mocks.desktop }));
-vi.mock("@/lib/backend/api", () => mocks);
-vi.mock("@/i18n", () => ({ loadSavedLocale: mocks.reloadLocale }));
-vi.mock("vue-i18n", () => ({ useI18n: () => ({ t: (key: string) => key }) }));
-
-function deferred<T>() {
-  let resolve!: (value: T) => void;
-  let reject!: (error: Error) => void;
-  const promise = new Promise<T>((resolvePromise, rejectPromise) => {
-    resolve = resolvePromise;
-    reject = rejectPromise;
-  });
-  return { promise, resolve, reject };
-}
-
-const readyStatus = { state: "not_required", needsMigration: false, keyRecoveryRequired: false };
-let businessReady: ReturnType<typeof deferred<void>>;
-let mountedApp: App | undefined;
-let root: HTMLDivElement;
-
-beforeEach(() => {
-  vi.resetModules();
-  vi.resetAllMocks();
-  sessionStorage.clear();
-  mocks.desktop.mockReturnValue(true);
-  mocks.migrationStatus.mockResolvedValue(readyStatus);
-  mocks.reloadLocale.mockResolvedValue(undefined);
-  mocks.loadWebCapabilities.mockResolvedValue({ passwordViewerEnabled: true });
-  businessReady = deferred<void>();
-  root = document.createElement("div");
-  document.body.append(root);
-  vi.doMock("../App.vue", async () => {
-    mocks.appImported();
-    await businessReady.promise;
-    return {
-      __esModule: true,
-      default: defineComponent({
-        props: ["startupAuthentication"],
-        setup: (props) => () => h("main", { "data-business-app": "" }, JSON.stringify(props.startupAuthentication ?? null)),
-      }),
-    };
-  });
-  vi.doMock("@/components/auth/LoginPage.vue", () => ({
-    __esModule: true,
-    default: defineComponent({
-      props: ["setupMode"],
-      emits: ["authenticated"],
-      setup:
-        (props, { emit }) =>
-        () =>
-          h("button", { "data-login": "", onClick: () => emit("authenticated") }, props.setupMode ? "setup" : "login"),
-    }),
-  }));
-  vi.doMock("@/components/migration/SecurityMigrationWizard.vue", () => ({
-    __esModule: true,
-    default: defineComponent({
-      props: ["store"],
-      setup: (props) => () =>
-        h(
-          "button",
-          {
-            "data-migration": "",
-            onClick: async () => {
-              await props.store.start();
-              props.store.enter();
-            },
-          },
-          "migrate",
-        ),
-    }),
-  }));
-});
-
-afterEach(() => {
-  mountedApp?.unmount();
-  mountedApp = undefined;
-  root.remove();
-  vi.unstubAllGlobals();
-  vi.restoreAllMocks();
-});
-
-async function mountGate(localeReady?: Promise<void>) {
-  const { default: Gate } = await import("../StartupGate.vue");
-  mountedApp = createApp(Gate, { localeReady });
-  mountedApp.config.errorHandler = vi.fn();
-  mountedApp.mount(root);
-}
-
-describe("startup boundary", () => {
-  it("checks migration while the locale loads and keeps feedback until the app module resolves", async () => {
-    const locale = deferred<void>();
-    await mountGate(locale.promise);
-    await vi.waitFor(() => expect(mocks.migrationStatus).toHaveBeenCalledTimes(1));
-    expect(mocks.appImported).not.toHaveBeenCalled();
-    expect(root.querySelector("[data-startup-loading]")).not.toBeNull();
-    locale.resolve();
-    await vi.waitFor(() => expect(mocks.appImported).toHaveBeenCalledTimes(1));
-    expect(root.querySelector("[data-startup-loading]")).not.toBeNull();
-    expect(root.querySelector("main")).toBeNull();
-    businessReady.resolve();
-    await vi.waitFor(() => expect(root.querySelector("[data-business-app]")).not.toBeNull());
-    expect(root.querySelector("[data-startup-loading]")).toBeNull();
-  });
-
-  it("passes the checked Web authentication state without an extra request", async () => {
-    mocks.desktop.mockReturnValue(false);
-    const authentication = { required: true, authenticated: true, setup_required: false };
-    const fetchMock = vi.fn().mockResolvedValue({ ok: true, json: async () => authentication });
-    vi.stubGlobal("fetch", fetchMock);
-    businessReady.resolve();
-    await mountGate();
-    await vi.waitFor(() => expect(root.querySelector("main")).not.toBeNull());
-    expect(JSON.parse(root.querySelector("main")!.textContent!)).toEqual(authentication);
-    expect(fetchMock).toHaveBeenCalledTimes(1);
-  });
-
-  it.each([false, true])("does not inspect protected data until login/setup completes (setup=%s)", async (setup) => {
-    mocks.desktop.mockReturnValue(false);
-    const fetchMock = v
```

**File**: `apps/desktop/src/__tests__/startupInputGuard.spec.ts` (removed, +0/-32)
```diff
@@ -1,32 +0,0 @@
-// @vitest-environment happy-dom
-
-import { readFileSync } from "node:fs";
-import { resolve } from "node:path";
-import { describe, expect, it } from "vitest";
-
-const indexSource = readFileSync(resolve(process.cwd(), "apps/desktop/index.html"), "utf8");
-
-function installStartupInputGuard() {
-  const script = indexSource.match(/<script data-dbx-startup-input-guard>([\s\S]*?)<\/script>/)?.[1];
-  if (!script) throw new Error("Startup input guard script not found");
-  new Function(script)();
-}
-
-describe("startup input guard", () => {
-  it("prevents Escape until the app is mounted", () => {
-    installStartupInputGuard();
-
-    const startupEscape = new KeyboardEvent("keydown", { key: "Escape", cancelable: true });
-    const regularKey = new KeyboardEvent("keydown", { key: "a", cancelable: true });
-    window.dispatchEvent(startupEscape);
-    window.dispatchEvent(regularKey);
-
-    expect(startupEscape.defaultPrevented).toBe(true);
-    expect(regularKey.defaultPrevented).toBe(false);
-
-    window.dispatchEvent(new Event("dbx:startup-ready"));
-    const readyEscape = new KeyboardEvent("keydown", { key: "Escape", cancelable: true });
-    window.dispatchEvent(readyEscape);
-    expect(readyEscape.defaultPrevented).toBe(false);
-  });
-});
```

**File**: `apps/desktop/src/components/admin/__tests__/MySqlDashboard.spec.ts` (removed, +0/-160)
```diff
@@ -1,160 +0,0 @@
-// @vitest-environment happy-dom
-
-import { createApp, nextTick, type App } from "vue";
-import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";
-import type { ConnectionConfig } from "@/types/database";
-import { GLOBAL_STATUS_SQL, GLOBAL_VARIABLES_SQL } from "@/lib/database/mysqlServerStatus";
-
-const mocks = vi.hoisted(() => ({
-  ensureConnected: vi.fn(),
-  executeQuery: vi.fn(),
-  config: { value: null as ConnectionConfig | null },
-}));
-
-vi.mock("vue-i18n", () => ({ useI18n: () => ({ t: (key: string) => key }) }));
-vi.mock("@/stores/connectionStore", () => ({
-  useConnectionStore: () => ({
-    ensureConnected: mocks.ensureConnected,
-    getConfig: () => mocks.config.value,
-  }),
-}));
-vi.mock("@/lib/backend/api", () => ({ executeQuery: mocks.executeQuery }));
-vi.mock("@/composables/useVerticalOverlayScrollbar", async () => {
-  const { ref } = await import("vue");
-  return {
-    useVerticalOverlayScrollbar: () => ({
-      hasOverflow: ref(false),
-      isScrolling: ref(false),
-      isDragging: ref(false),
-      thumbStyle: ref({}),
-      onScroll: vi.fn(),
-      onTrackPointerDown: vi.fn(),
-      onThumbPointerDown: vi.fn(),
-    }),
-  };
-});
-vi.mock("@lucide/vue", async () => {
-  const { defineComponent, h } = await import("vue");
-  const Icon = defineComponent({ setup: () => () => h("i") });
-  return { Activity: Icon, ArrowDownUp: Icon, ChevronRight: Icon, Clock: Icon, Database: Icon, Gauge: Icon, Loader2: Icon, RefreshCcw: Icon, Search: Icon, Timer: Icon, TriangleAlert: Icon, Users: Icon };
-});
-
-async function passthroughComponent() {
-  const { defineComponent, h } = await import("vue");
-  return defineComponent({
-    setup:
-      (_, { slots }) =>
-      () =>
-        h("div", slots.default?.()),
-  });
-}
-
-vi.mock("@/components/ui/button", async () => ({ Button: await passthroughComponent() }));
-vi.mock("@/components/ui/badge", async () => ({ Badge: await passthroughComponent() }));
-vi.mock("@/components/ui/select", async () => {
-  const component = await passthroughComponent();
-  return { Select: component, SelectContent: component, SelectItem: component, SelectTrigger: component, SelectValue: component };
-});
-vi.mock("@/components/common/MetricCard.vue", async () => ({ default: await passthroughComponent() }));
-vi.mock("@/components/chart/MetricLineChart.vue", async () => ({ default: await passthroughComponent() }));
-vi.mock("@/components/icons/DatabaseIcon.vue", async () => {
-  const { defineComponent, h } = await import("vue");
-  return {
-    default: defineComponent({
-      props: { dbType: { type: String, default: undefined } },
-      setup: (props: { dbType?: string }) => () => h("span", { "data-db-type": props.dbType ?? "" }),
-    }),
-  };
-});
-
-import MySqlDashboard from "@/components/admin/MySqlDashboard.vue";
-
-let app: App<Element> | null = null;
-let root: HTMLDivElement | null = null;
-
-async function flushMountedPolling() {
-  for (let i = 0; i < 4; i++) {
-    await Promise.resolve();
-    await nextTick();
-  }
-}
-
-beforeEach(() => {
-  mocks.ensureConnected.mockReset().mockResolvedValue(undefined);
-  mocks.executeQuery.mockReset().mockImplementation(async (_connectionId: string, _database: string, sql: string) => ({
-    columns: ["Variable_name", "Value"],
-    rows: sql === GLOBAL_STATUS_SQL ? [["Queries", "10"]] : [["version", "8.0.11"]],
-    affected_rows: 0,
-    execution_time_ms: 0,
-  }));
-  mocks.config.value = null;
-  root = document.createElement("div");
-  document.body.appendChild(root);
-});
-
-afterEach(() => {
-  app?.unmount();
-  app = null;
-  root?.remove();
-  root = null;
-  document.body.innerHTML = "";
-});
-
-function mountDashboard() {
-  app = createApp(MySqlDashboard, { connectionId: "mysql-1", clientSessionId: "tab-dashboard" });
-  app.mount(root!);
-}
-
-describe("MySqlDashboard session affinity", () => {
-  it("uses the dashboard tab session for status and variable polling", async () => {
-    mocks.config.value = { id: "mysql-1", name: "MySQL", db_type: "mysql" } as ConnectionConfig;
-    mountDashboard();
-    await flushMountedPolling();
-
-    expect(mocks.ensureConnected).toHaveBeenCalledWith("mysql-1", { skipIfClosedByUser: true });
-    expect(mocks.executeQuery).toHaveBeenNthCalledWith(1, "mysql-1", "", GLOBAL_STATUS_SQL, undefined, undefined, { maxRows: 2000, clientSessionId: "tab-dashboard" });
-    expect(mocks.executeQuery).toHaveBeenNthCalledWith(2, "mysql-1", "", GLOBAL_VARIABLES_SQL, undefined, undefined, { maxRows: 2000, clientSessionId: "tab-dashboard" });
-    expect(mocks.executeQuery).toHaveBeenCalledTimes(2);
-  });
-});
-
-describe("MySqlDashboard server identity", () => {
-  it("shows the connection name, MySQL badge and product icon in the header", async () => {
-    mocks.config.value = { id: "mysql-1", name: "prod-mysql", db_type: "mysql" } as ConnectionConfig;
-    mountDashboard();
-    await flushMountedPolling();
-
-  
```

**File**: `apps/desktop/src/components/admin/__tests__/PostgresDashboard.spec.ts` (removed, +0/-165)
```diff
@@ -1,165 +0,0 @@
-// @vitest-environment happy-dom
-
-import { createApp, nextTick, type App } from "vue";
-import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";
-import type { ConnectionConfig } from "@/types/database";
-import { PG_STATUS_SQL, PG_VARIABLES_SQL } from "@/lib/database/postgresServerStatus";
-
-const mocks = vi.hoisted(() => ({
-  ensureConnected: vi.fn(),
-  executeQuery: vi.fn(),
-  config: { value: null as ConnectionConfig | null },
-}));
-
-vi.mock("vue-i18n", () => ({ useI18n: () => ({ t: (key: string) => key }) }));
-vi.mock("@/stores/connectionStore", () => ({
-  useConnectionStore: () => ({
-    ensureConnected: mocks.ensureConnected,
-    getConfig: () => mocks.config.value,
-  }),
-}));
-vi.mock("@/lib/backend/api", () => ({ executeQuery: mocks.executeQuery }));
-vi.mock("@/composables/useVerticalOverlayScrollbar", async () => {
-  const { ref } = await import("vue");
-  return {
-    useVerticalOverlayScrollbar: () => ({
-      hasOverflow: ref(false),
-      isScrolling: ref(false),
-      isDragging: ref(false),
-      thumbStyle: ref({}),
-      onScroll: vi.fn(),
-      onTrackPointerDown: vi.fn(),
-      onThumbPointerDown: vi.fn(),
-    }),
-  };
-});
-vi.mock("@/lib/tabs/tabUiState", () => ({ useTabUiState: () => ({ initialState: {}, track: vi.fn() }) }));
-vi.mock("@lucide/vue", async () => {
-  const { defineComponent, h } = await import("vue");
-  const Icon = defineComponent({ setup: () => () => h("i") });
-  return { Activity: Icon, ArrowDownUp: Icon, Clock: Icon, Database: Icon, Gauge: Icon, Loader2: Icon, RefreshCcw: Icon, Timer: Icon, TriangleAlert: Icon, Users: Icon };
-});
-
-async function passthroughComponent() {
-  const { defineComponent, h } = await import("vue");
-  return defineComponent({
-    setup:
-      (_, { slots }) =>
-      () =>
-        h("div", slots.default?.()),
-  });
-}
-
-vi.mock("@/components/ui/button", async () => ({ Button: await passthroughComponent() }));
-vi.mock("@/components/ui/badge", async () => ({ Badge: await passthroughComponent() }));
-vi.mock("@/components/ui/select", async () => {
-  const component = await passthroughComponent();
-  return { Select: component, SelectContent: component, SelectItem: component, SelectTrigger: component, SelectValue: component };
-});
-vi.mock("@/components/common/MetricCard.vue", async () => ({ default: await passthroughComponent() }));
-vi.mock("@/components/chart/MetricLineChart.vue", async () => ({ default: await passthroughComponent() }));
-vi.mock("@/components/icons/DatabaseIcon.vue", async () => {
-  const { defineComponent, h } = await import("vue");
-  return {
-    default: defineComponent({
-      props: { dbType: { type: String, default: undefined } },
-      setup: (props: { dbType?: string }) => () => h("span", { "data-db-type": props.dbType ?? "" }),
-    }),
-  };
-});
-
-import PostgresDashboard from "@/components/admin/PostgresDashboard.vue";
-
-let app: App<Element> | null = null;
-let root: HTMLDivElement | null = null;
-
-async function flushMountedPolling() {
-  for (let i = 0; i < 4; i++) {
-    await Promise.resolve();
-    await nextTick();
-  }
-}
-
-const STATUS_RESULT = {
-  columns: ["connections", "active_connections", "idle_connections", "xact_commit", "xact_rollback", "deadlocks", "temp_files", "uptime_seconds", "blks_hit", "blks_read", "wal_bytes"],
-  rows: [["5", "1", "4", "100", "2", "0", "3", "1000", "5000", "10", "2048"]],
-  affected_rows: 0,
-  execution_time_ms: 0,
-};
-
-function variablesResult(version: string) {
-  return {
-    columns: ["max_connections", "version"],
-    rows: [["100", version]],
-    affected_rows: 0,
-    execution_time_ms: 0,
-  };
-}
-
-function mockQueries(version: string) {
-  // Both the postgres (server_version) and openGauss/KingbaseES (version())
-  // drivers select their variables via `current_setting`/`version()`; the
-  // status SQL always starts with a WITH clause.
-  mocks.executeQuery.mockImplementation(async (_connectionId: string, _database: string, sql: string) => (sql === PG_STATUS_SQL || sql.startsWith("WITH") ? STATUS_RESULT : variablesResult(version)));
-}
-
-function mountDashboard() {
-  app = createApp(PostgresDashboard, { connectionId: "pg-1" });
-  app.mount(root!);
-}
-
-beforeEach(() => {
-  mocks.ensureConnected.mockReset().mockResolvedValue(undefined);
-  mocks.executeQuery.mockReset();
-  mocks.config.value = null;
-  root = document.createElement("div");
-  document.body.appendChild(root);
-});
-
-afterEach(() => {
-  app?.unmount();
-  app = null;
-  root?.remove();
-  root = null;
-  document.body.innerHTML = "";
-});
-
-describe("PostgresDashboard server identity", () => {
-  it("shows the connection name, PostgreSQL badge and product icon in the header", async () => {
-    mockQueries("16.4");
-    mocks.config.value = { id: "pg-1", name: "pg-prod", db_type: "postgres" } as ConnectionConfig;
-    mountDashboard();
-    await flushMountedPolling();
-
-    expect(root!.te
```

**File**: `apps/desktop/src/components/admin/__tests__/ProcessListPanel.spec.ts` (removed, +0/-1354)
```diff
@@ -1,1354 +0,0 @@
-// @vitest-environment happy-dom
-
-import { createApp, defineComponent, h, nextTick, reactive, type App, type Component } from "vue";
-import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";
-import type { ConnectionConfig } from "@/types/database";
-import zhCN from "@/i18n/locales/zh-CN";
-import { PG_PROCESS_LIST_SQL } from "@/lib/database/postgresProcessList";
-import { XUGU_OWN_SESSION_SQL, XUGU_TRANSACTION_LIST_SQL } from "@/lib/database/xuguProcessList";
-import { buildOceanbaseSessionListSql, OCEANBASE_OWN_SESSION_SQL, buildOracleOwnSessionSql, buildOracleSessionListSql, ORACLE_SESSION_VERSION_SQL } from "@/lib/database/oracleSessionManagement";
-
-const mocks = vi.hoisted(() => ({
-  ensureConnected: vi.fn(),
-  executeQuery: vi.fn(),
-  executeMulti: vi.fn(),
-  closeClientConnectionSession: vi.fn(),
-  cancelQuery: vi.fn(),
-  readLargeValueChunk: vi.fn(),
-  diagnosticGate: null as null | (() => Promise<void>),
-  contextGuard: vi.fn(),
-  contextGuardGate: null as null | (() => Promise<void>),
-  toast: vi.fn(),
-  oceanbaseRows: [] as unknown[][],
-  oceanbaseTerminated: false,
-  oceanbaseKeepTerminatedRow: false,
-  oceanbaseListFailure: "",
-  oceanbaseListTruncated: false,
-  oceanbaseLockFailure: "",
-  oceanbaseLockRows: [] as unknown[][],
-  oceanbaseLockTruncated: false,
-  oceanbaseLockGate: null as null | (() => Promise<void>),
-  oceanbaseTerminateFailure: "",
-  oceanbaseTargetChanged: false,
-  oracleVersionValue: "19.0.0.0.0",
-  oracleVersionFailure: "",
-  oracleVersionGate: null as null | (() => Promise<void>),
-  oracleListFailure: "",
-  oracleTargetChanged: false,
-  oracleTargetMissing: false,
-  localeMessages: null as Record<string, unknown> | null,
-  executionErrorSql: "",
-}));
-
-// Flipped by the driver mock to simulate engines without a terminate statement.
-const driverState = vi.hoisted(() => ({ stripTerminate: false }));
-
-function passthrough(tag: string): Component {
-  return defineComponent({
-    inheritAttrs: false,
-    setup(_, { attrs, slots }) {
-      return () => h(tag, attrs, slots.default?.());
-    },
-  });
-}
-
-function modelInput(): Component {
-  return defineComponent({
-    inheritAttrs: false,
-    setup(_, { attrs }) {
-      return () =>
-        h("input", {
-          ...attrs,
-          value: attrs.modelValue as string,
-          onInput: (event: Event) => (attrs["onUpdate:modelValue"] as ((value: string) => void) | undefined)?.((event.target as HTMLInputElement).value),
-        });
-    },
-  });
-}
-
-function modelDialog(): Component {
-  return defineComponent({
-    inheritAttrs: false,
-    setup(_, { attrs, slots }) {
-      return () => (attrs.open ? h("div", attrs, slots.default?.()) : null);
-    },
-  });
-}
-
-/** Dialog body mock carrying a marker so dialog-only buttons can be told apart from grid buttons. */
-function dialogSurface(): Component {
-  return defineComponent({
-    inheritAttrs: false,
-    setup(_, { attrs, slots }) {
-      return () => h("div", { ...attrs, "data-dialog": "" }, slots.default?.());
-    },
-  });
-}
-
-vi.mock("vue-i18n", async (importOriginal) => ({
-  ...(await importOriginal<typeof import("vue-i18n")>()),
-  useI18n: () => ({
-    t: (key: string, values?: Record<string, unknown>) => {
-      const message = mocks.localeMessages?.[key.split(".")[0]!] as Record<string, unknown> | undefined;
-      const resolved = key
-        .split(".")
-        .slice(1)
-        .reduce<unknown>((current, part) => (current && typeof current === "object" ? (current as Record<string, unknown>)[part] : undefined), message);
-      if (typeof resolved !== "string") return values === undefined ? key : `${key}:${Object.values(values).join(",")}`;
-      return Object.entries(values ?? {}).reduce((text, [name, value]) => text.replaceAll(`{${name}}`, String(value)), resolved);
-    },
-  }),
-}));
-vi.mock("@lucide/vue", () => {
-  const Icon = passthrough("span");
-  return { Activity: Icon, AlertTriangle: Icon, ArrowDown: Icon, ArrowUp: Icon, Ban: Icon, Copy: Icon, Loader2: Icon, PlugZap: Icon, RefreshCcw: Icon, Search: Icon, AlertCircle: Icon, Braces: Icon, Check: Icon, Download: Icon, GitBranch: Icon, Table2: Icon, FileText: Icon, Workflow: Icon };
-});
-vi.mock("@/components/ui/button", () => ({ Button: passthrough("button") }));
-vi.mock("@/components/ui/badge", () => ({ Badge: passthrough("span") }));
-vi.mock("@/components/ui/input", () => ({ Input: modelInput() }));
-vi.mock("@/components/ui/dialog", () => ({
-  Dialog: modelDialog(),
-  DialogContent: dialogSurface(),
-  DialogFooter: passthrough("div"),
-  DialogHeader: passthrough("div"),
-  DialogTitle: passthrough("div"),
-}));
-vi.mock("@/stores/connectionStore", () => ({
-  useConnectionStore: () => ({ ensureConnected: mocks.ensureConnected }),
-}));
-vi.mock("@/composables/useToast", () => ({ useToast: () => ({ toast: mocks.toast }) }));
-vi.mock("@/lib/backend/api", () => ({ executeQuery: mocks.ex
```

**File**: `apps/desktop/src/components/admin/__tests__/XuguServerDashboard.spec.ts` (removed, +0/-127)
```diff
@@ -1,127 +0,0 @@
-// @vitest-environment happy-dom
-
-import { createApp, nextTick, type App } from "vue";
-import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";
-import type { ConnectionConfig } from "@/types/database";
-
-const mocks = vi.hoisted(() => ({
-  ensureConnected: vi.fn(),
-  executeQuery: vi.fn(),
-  config: { value: null as ConnectionConfig | null },
-}));
-
-vi.mock("vue-i18n", () => ({ useI18n: () => ({ t: (key: string) => key }) }));
-vi.mock("@/stores/connectionStore", () => ({
-  useConnectionStore: () => ({
-    ensureConnected: mocks.ensureConnected,
-    getConfig: () => mocks.config.value,
-  }),
-}));
-vi.mock("@/lib/backend/api", () => ({ executeQuery: mocks.executeQuery }));
-vi.mock("@/lib/tabs/tabUiState", () => ({ useTabUiState: () => ({ initialState: {}, track: vi.fn() }) }));
-vi.mock("@lucide/vue", async () => {
-  const { defineComponent, h } = await import("vue");
-  const Icon = defineComponent({ setup: () => () => h("i") });
-  return { Activity: Icon, AlertTriangle: Icon, Clock: Icon, Database: Icon, HardDrive: Icon, Loader2: Icon, RefreshCcw: Icon, Server: Icon, Users: Icon };
-});
-
-async function passthroughComponent() {
-  const { defineComponent, h } = await import("vue");
-  return defineComponent({
-    setup:
-      (_, { slots }) =>
-      () =>
-        h("div", slots.default?.()),
-  });
-}
-
-vi.mock("@/components/ui/button", async () => ({ Button: await passthroughComponent() }));
-vi.mock("@/components/ui/badge", async () => ({ Badge: await passthroughComponent() }));
-vi.mock("@/components/ui/select", async () => {
-  const component = await passthroughComponent();
-  return { Select: component, SelectContent: component, SelectItem: component, SelectTrigger: component, SelectValue: component };
-});
-vi.mock("@/components/icons/DatabaseIcon.vue", async () => {
-  const { defineComponent, h } = await import("vue");
-  return {
-    default: defineComponent({
-      props: { dbType: { type: String, default: undefined } },
-      setup: (props: { dbType?: string }) => () => h("span", { "data-db-type": props.dbType ?? "" }),
-    }),
-  };
-});
-
-import XuguServerDashboard from "@/components/admin/XuguServerDashboard.vue";
-
-let app: App<Element> | null = null;
-let root: HTMLDivElement | null = null;
-
-async function flushMountedPolling() {
-  for (let i = 0; i < 4; i++) {
-    await Promise.resolve();
-    await nextTick();
-  }
-}
-
-const EMPTY_RESULT = { columns: [] as string[], rows: [] as unknown[][], affected_rows: 0, execution_time_ms: 0 };
-
-function mockQueries(version: string | null) {
-  // XUGU_VERSION_SQL selects VERSION(); every other dashboard query tolerates
-  // an empty result. A null version rejects the VERSION() query.
-  mocks.executeQuery.mockImplementation(async (_connectionId: string, _database: string, sql: string) => {
-    if (sql.includes("VERSION()")) {
-      if (version === null) throw new Error("version unavailable");
-      return { ...EMPTY_RESULT, columns: ["VERSION"], rows: [[version]] };
-    }
-    return EMPTY_RESULT;
-  });
-}
-
-function mountDashboard() {
-  app = createApp(XuguServerDashboard, { connectionId: "xugu-1" });
-  app.mount(root!);
-}
-
-beforeEach(() => {
-  mocks.ensureConnected.mockReset().mockResolvedValue(undefined);
-  mocks.executeQuery.mockReset();
-  mocks.config.value = null;
-  root = document.createElement("div");
-  document.body.appendChild(root);
-});
-
-afterEach(() => {
-  app?.unmount();
-  app = null;
-  root?.remove();
-  root = null;
-  document.body.innerHTML = "";
-});
-
-describe("XuguServerDashboard server identity", () => {
-  it("shows the connection name, XuguDB badge and product icon in the header", async () => {
-    mockQueries("12.0.0");
-    mocks.config.value = { id: "xugu-1", name: "xugu-prod", db_type: "xugu" } as ConnectionConfig;
-    mountDashboard();
-    await flushMountedPolling();
-
-    expect(root!.textContent).toContain("xugu-prod");
-    expect(root!.textContent).toContain("XuguDB 12.0.0");
-    expect(root!.textContent).not.toContain("xuguServerDashboard.title");
-    expect(root!.querySelector('[data-db-type="xugu"]')).not.toBeNull();
-  });
-
-  it("falls back to saved connection metadata when VERSION() is unavailable", async () => {
-    mockQueries(null);
-    mocks.config.value = {
-      id: "xugu-1",
-      name: "xugu-legacy",
-      db_type: "xugu",
-      database_info: { productName: "XuguDB", productVersion: "12.1.0" },
-    } as ConnectionConfig;
-    mountDashboard();
-    await flushMountedPolling();
-
-    expect(root!.textContent).toContain("XuguDB 12.1.0");
-  });
-});
```

#### Recent Merged Pull Requests:
- **PR #17267** (closed): feat(db2): support the z/OS catalog and pick the platform in the form (@201612)
- **PR #17258** (2026-12-16): perf(ci): prune GitHub workflows handled by CNB (@t8y2)
- **PR #17229** (2026-12-16): fix(editor): restore completion after FROM and WHERE spaces (@zipg)
- **PR #17225** (2026-12-16): perf(test): fold table-driven tests and drop UI-only suites (@t8y2)
- **PR #17209** (closed): feat(desktop): 新增保存 SQL 收藏夹并支持自定义分组与脚本执行 (@zjb-it)
- **PR #17206** (closed): feat(desktop): 新增保存 SQL 收藏夹并支持自定义分组与脚本执行 (@zjb-it)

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

## X. connection): constrain connection badge icons in pickers

**RULE**:
When implementing operations in `apps/desktop/src/components/icons/ConnectionPickerIcon.vue`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in t8y2/dbx. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `feab2354`: connection): constrain connection badge icons in pickers. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/desktop/src/components/icons/ConnectionPickerIcon.vue`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  <!-- ConnectionBadgeIcon fills its parent, so keep the caller's size class on this wrapper. -->
  <span class="inline-flex shrink-0">
    <ConnectionBadgeIcon v-if="badge" :connection="connection" :connected="connected" class="size-full" />
    <ConnectionIcon v-else :connection="connection" class="size-full" :class="{ 'saturate-50 opacity-70': pinia && !connected }" />
  </span>
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  <ConnectionBadgeIcon v-if="badge" :connection="connection" :connected="connected" />
  <ConnectionIcon v-else :connection="connection" :class="{ 'saturate-50 opacity-70': pinia && !connected }" />
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `feab2354` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
