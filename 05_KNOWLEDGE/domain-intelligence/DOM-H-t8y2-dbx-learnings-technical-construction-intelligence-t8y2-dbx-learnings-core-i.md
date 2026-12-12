# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: t8y2-dbx-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "t8y2-dbx-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T16:42:48.337Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-t8y2-dbx-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [t8y2-dbx-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T16:42:48.337Z`  
> **Learning ID**: `LEARN-EVO-t8y2-dbx-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from t8y2-dbx-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/t8y2-dbx-learnings.md`  
> **Source**: github ([https://github.com/t8y2/dbx](https://github.com/t8y2/dbx))  
> **Source Version**: `9823850b`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T16:42:39.508Z  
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
> **Harvest Timestamp**: 2026-12-12T16:42:39.502Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `t8y2/dbx`
- **Description**: lightweight cross-platform database client for 100+ databases, including MySQL, PostgreSQL, SQLite, Redis, MongoDB, DuckDB, SQL Server, and Dameng. Built-in AI, MCP Server, CLI, desktop and Docker. | 轻量级跨平台数据库管理工具，支持 MySQL、PostgreSQL、SQLite、Redis、MongoDB、达梦等 100+ 数据库，提供桌面端、Docker、CLI、内置 AI 助手和 MCP。
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md
- **Stars / Engagement**: 33095 stars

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
- **Issue #16888** (2026-12-12): **[Bug] OceanBase MySQL 模式连接失败提示中的用户名与输入不一致**
  *Symptoms*: ### 数据库类型和版本 / Database type and version  OceanBase MySQL 模式。现场数据库版本和 DBX 完整版本号待确认。  ### 问题描述 / Problem description  在用户名字段填入包含租户和集群的登录名，例如 `dbx_user9@tenant_2#demo_cluster_v44440005`（虚构账号）。服务端返回 `1045 (42000)` 时，连接失败 Toast 只显示 `Access denied for user 'dbx_user9'@'…'`，看起来与表单中提交的用户名不一致。  期望在提示中同时看到服务端报错和本次提交的完整登录用户名。  ### 验证 / Validation  本地握手测试确认模拟服务收到完整登录名。用户现场返回 `1045` 的原因仍待确认。显示问题由 Draft PR #16889 跟进。 

- **Issue #16884** (2026-12-12): **[Bug] SQL 悬停表名展示表结构时表注释遮挡**
  *Symptoms*: ### 来源 QQ 群反馈 · **反馈人**：oah🍃  ### AI 摘要 鼠标悬停 SQL 语句中的表名时，展示的表结构中表注释出现遮挡，影响查看。  ### 原始描述 sql语句 鼠标悬停表名 展示表结构 中的表注释出现遮挡
  **Post-Mortem & Fix Analysis**:
  > <img width="950" height="82" alt="image" src="https://github.com/user-attachments/assets/8c6ecb09-b6e9-4e81-893a-52119738ea0b" />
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

### Incident Patch 1: `70bd50ba` (2026-12-12)
**Commit Message**: fix(layout): 窗口变窄时保持工作区可用（#16570） (#16671)

* fix(layout): keep the workspace usable when the window narrows (#16570)

Panel widths are stored in pixels and were only capped while dragging, so
they kept their old size after the window shrank and the flex-1 editor
collapsed to zero width.

Reserve 320px for the editor, let the sidebar and the SQL panels shrink
(min 200px / 240px, restoring their stored width when the window grows
again), and keep the panels' own width the preferred size.

* fix(layout): keep the workspace minimums off narrow Web (#16570)

The 200/320/240px minimums came from the 760px Tauri window floor
(`minWidth` in tauri.conf.json), but App.vue also renders the Web build:
there a phone is about 390px, the sidebar is an overlay, and a right panel
still sits next to the editor, so the editor's 320px plus the panel's 240px
could not both hold and the last panel was pushed out of the window. A
desktop window with several right panels open had the same problem.

Measure the workspace row, count the right panels that are actually visible
and apply the minimums only in the desktop shell while they fit. Narrow Web
and crowded rows keep the pre-#16570 shrink layout instea

**File**: `apps/desktop/src/App.vue` (modified, +69/-11)
```diff
@@ -88,6 +88,7 @@ import { readSyncMethod, readWebDavAutoUploadConfig, readWebDavBackupSelection,
 import { readS3AutoUploadConfig, readS3BackupSelection, recordS3SyncSuccess, s3SyncTarget, writeS3LastUploadAt } from "@/lib/s3/s3AutoUploadConfig";
 import { useScheduledDatabaseBackups } from "@/composables/useScheduledDatabaseBackups";
 import { appShellMinSizeStyleForScale, shouldDrawDesktopWindowFrame, shouldDrawLinuxFloatingFrame, useWindowControls } from "@/composables/useWindowControls";
+import { shouldApplyWorkspaceMinimums, workspaceEditorClasses, workspacePanelClasses } from "@/lib/layout/workspaceMinimums";
 import { createOpenTabsRestorationBarrier, initializeDesktopOpenTabs, initializeOpenTabs, type OpenTabsRestorationBarrier } from "@/lib/app/openTabsStartup";
 import { finishAppCloseWithRequiredPersist } from "@/lib/app/appClosePersistence";
 import { useSaveSqlFolderSelection } from "@/composables/useSaveSqlFolderSelection";
@@ -668,6 +669,57 @@ function updateNarrowWebLayout(event: MediaQueryListEvent) {
   narrowWebLayout.value = event.matches;
   narrowSidebarOpen.value = false;
 }
+
+// Width budget of the workspace row (sidebar | editor | right panels), measured
+// from the row itself so padding and window chrome are already excluded. The
+// 200/320/240px minimums are the desktop 760px floor, so they stay off in the
+// Web build and whenever the visible panels cannot fit them; the row then keeps
+// its original shrink layout instead of overflowing (see lib/layout/workspaceMinimums).
+const workspaceLayoutRef = ref<HTMLDivElement | null>(null);
+const workspaceLayoutWidth = ref(0);
+const workspaceColumnGap = ref(0);
+const workspaceShortcutWidths = ref<number[]>([]);
+let workspaceLayoutResizeObserver: ResizeObserver | undefined;
+let workspaceLayoutChildObserver: MutationObserver | undefined;
+const workspaceRightPanelCount = computed(() => {
+  if (isZenMode.value || isSpecialPageActive.value) return 0;
+  // A maximized right panel takes the whole row and hides the editor.
+  if (isAiPanelMaximized.value || isHistoryPanelMaximized.value) return 0;
+  // The AI panel also exists in detached windows; the SQL panels do not.
+  const panels = [showAiPanel.value, !isDetachedWindowContext && showHistory.value, !isDetachedWindowContext && showSqlLibraryPanel.value, !isDetachedWindowContext && showSqlFilePanel.value];
+  return panels.filter(Boolean).length;
+});
+const workspaceMinimumsActive = computed(() =>
+  shouldApplyWorkspaceMinimums({
+    availableWidth: workspaceLayoutWidth.value,
+    // Detached windows never render the sidebar in the row.
+    sidebarInFlow: !isDetachedWindowContext && sidebarOpen.value && !narrowWebLayout.value && !isZenMode.value,
+    rightPanelCount: workspaceRightPanelCount.value,
+    columnGap: workspaceColumnGap.value,
+    fixedColumnWidths: workspaceShortcutWidths.value,
+    desktop: isDesktop,
+  }),
+);
+
+function observeWorkspaceLayout() {
+  const element = workspaceLayoutRef.value;
+  if (!isDesktop || !element || typeof ResizeObserver === "undefined") return;
+  const measureRowOverhead = () => {
+    workspaceColumnGap.value = Number.parseFloat(getComputedStyle(element).columnGap) || 0;
+    workspaceShortcutWidths.value = Array.from(element.querySelectorAll<HTMLElement>(":scope > nav[data-plugin-shortcut-position]"), (bar) => bar.getBoundingClientRect().width);
+  };
+  // `contentRect` already excludes the row's own padding, so the measurement is
+  // the space the panels actually share. ResizeObserver callbacks run before
+  // paint, so the row never paints the wrong variant after 0 has been measured.
+  workspaceLayoutResizeObserver = new ResizeObserver(([entry]) => {
+    workspaceLayoutWidth.value = entry?.contentRect.width ?? 0;
+    measureRowOverhead();
+  });
+  workspaceLayoutResizeObserver.observe(element);
+  // The shortcut rail can mount after plugins load without resizing the row.
+  workspaceLayoutChildObserver = new MutationObserver(measureRowOverhead);
+  workspaceLayoutChildObserver.observe(element, { childList: true });
+}
 const aiPanelReady = ref(false);
 void loadUiTuning();
 const { sidebarWidth, aiPanelWidth, historyWidth, sqlLibraryWidth, sqlFilePanelWidth, tabBarWidth, tabBarCollapsed, startSidebarResize, startAiPanelResize, startHistoryResize, startSqlLibraryResize, startSqlFilePanelResize, startLeftTabBarResize, startRightTabBarResize, setTabBarCollapsed } =
@@ -1570,6 +1622,8 @@ useScheduledDatabaseBackups({ scheduler: true });
 
 const appVersion = ref("");
 const isClassicLayout = computed(() => settingsStore.editorSettings.appLayout === "classic");
+const workspaceEditorClass = computed(() => workspaceEditorClasses({ minimumsActive: workspaceMinimumsActive.value, classic: isClassicLayout.value, detached: isDetachedWindowContext }));
+const workspacePanelClass = computed(() => workspacePanelClasses({ minimumsActive: workspaceMinimumsActive.value }));
 const isVerticalTabPlacement = computed(() => settings
```

**File**: `apps/desktop/src/components/layout/AppSidebar.vue` (modified, +1/-1)
```diff
@@ -243,7 +243,7 @@ defineExpose({ focusSearch, locateTabInSidebar, disconnectAllActiveConnections,
 </script>
 
 <template>
-  <div data-app-sidebar class="app-sidebar-panel h-full shrink-0 relative select-none" :class="classicLayout ? '' : 'dbx-panel bg-background'" :style="{ width: sidebarWidth + 'px' }" @keydown="onSidebarKeydown">
+  <div data-app-sidebar class="app-sidebar-panel h-full shrink-0 relative select-none max-w-full" :class="classicLayout ? '' : 'dbx-panel bg-background'" :style="{ width: sidebarWidth + 'px' }" @keydown="onSidebarKeydown">
     <div class="h-full flex flex-col overflow-hidden rounded-[inherit]">
       <div class="app-sidebar-toolbar flex items-center gap-px px-3 text-xs font-medium text-muted-foreground border-b bg-muted/20" :class="classicLayout ? 'h-9' : 'h-10'">
         <span v-if="showConnectionMultiSelectToolbar" class="flex min-w-0 self-stretch items-center" data-tauri-drag-region>
```

**File**: `apps/desktop/src/components/layout/SidebarReveal.vue` (modified, +4/-2)
```diff
@@ -2,8 +2,10 @@
 import { computed, onUnmounted, ref, watch } from "vue";
 import { SIDEBAR_HOVER_DELAY_DEFAULT, normalizeSidebarHoverDelay } from "@/lib/sidebar/sidebarHoverSettings";
 import { isPanelResizing } from "@/lib/app/panelResizeState";
+import { workspaceSidebarPanelClasses } from "@/lib/layout/workspaceMinimums";
 
-const props = withDefaults(defineProps<{ pinned: boolean; enabled: boolean; classicLayout: boolean; overlayPinned?: boolean; hoverEnabled?: boolean; hoverDelay?: number }>(), { hoverEnabled: true, hoverDelay: SIDEBAR_HOVER_DELAY_DEFAULT });
+const props = withDefaults(defineProps<{ pinned: boolean; enabled: boolean; classicLayout: boolean; overlayPinned?: boolean; workspaceMinimums?: boolean; hoverEnabled?: boolean; hoverDelay?: number }>(), { hoverEnabled: true, hoverDelay: SIDEBAR_HOVER_DELAY_DEFAULT });
+const pinnedPanelClass = computed(() => workspaceSidebarPanelClasses({ minimumsActive: props.workspaceMinimums === true }));
 const panel = ref<HTMLElement | null>(null);
 const revealed = ref(false);
 const visible = computed(() => props.enabled && (props.pinned || revealed.value));
@@ -110,7 +112,7 @@ defineExpose({ dismiss });
       ref="panel"
       data-sidebar-reveal-panel
       :data-sidebar-preview="!pinned && revealed ? '' : undefined"
-      :class="pinned && !overlayPinned ? 'h-full shrink-0' : ['sidebar-reveal-overlay bg-background-solid', { 'sidebar-reveal-inset': !classicLayout }]"
+      :class="pinned && !overlayPinned ? pinnedPanelClass : ['sidebar-reveal-overlay bg-background-solid', { 'sidebar-reveal-inset': !classicLayout }]"
       @pointerenter="enterPanel"
       @pointerleave="leave"
     >
```

**File**: `apps/desktop/src/components/layout/__tests__/SidebarReveal.spec.ts` (modified, +20/-2)
```diff
@@ -7,7 +7,7 @@ import { beginPanelResize, endPanelResize } from "@/lib/app/panelResizeState";
 let app: ReturnType<typeof createApp>;
 let host: HTMLDivElement;
 let mountedCount: number;
-const props = reactive({ pinned: false, enabled: true, classicLayout: false, hoverEnabled: true, hoverDelay: 300 });
+const props = reactive({ pinned: false, enabled: true, classicLayout: false, hoverEnabled: true, hoverDelay: 300, workspaceMinimums: false, overlayPinned: false });
 const edge = () => host.querySelector<HTMLElement>("[data-sidebar-reveal-edge]")!;
 const panel = () => host.querySelector<HTMLElement>("[data-sidebar-reveal-panel]")!;
 const preview = () => panel().hasAttribute("data-sidebar-preview");
@@ -25,7 +25,7 @@ async function reveal() {
 
 beforeEach(() => {
   vi.useFakeTimers();
-  Object.assign(props, { pinned: false, enabled: true, classicLayout: false, hoverEnabled: true, hoverDelay: 300 });
+  Object.assign(props, { pinned: false, enabled: true, classicLayout: false, hoverEnabled: true, hoverDelay: 300, workspaceMinimums: false, overlayPinned: false });
   mountedCount = 0;
   host = document.createElement("div");
   document.body.append(host);
@@ -191,6 +191,24 @@ describe("sidebar hover preview", () => {
     expect(preview()).toBe(false);
   });
 
+  it("keeps the pinned sidebar at its stored width unless the row enforces minimums", async () => {
+    props.pinned = true;
+    await nextTick();
+    expect(panel().classList.contains("shrink-0")).toBe(true);
+    expect(panel().classList.contains("min-w-[200px]")).toBe(false);
+    props.workspaceMinimums = true;
+    await nextTick();
+    expect(panel().classList.contains("shrink")).toBe(true);
+    expect(panel().classList.contains("min-w-[200px]")).toBe(true);
+  });
+
+  it("leaves the narrow-Web overlay unconstrained even when minimums are on", async () => {
+    Object.assign(props, { pinned: true, overlayPinned: true, workspaceMinimums: true });
+    await nextTick();
+    expect(panel().classList.contains("sidebar-reveal-overlay")).toBe(true);
+    expect(panel().classList.contains("min-w-[200px]")).toBe(false);
+  });
+
   it("disables reveal and cancels pending opening in zen mode", async () => {
     pointer(edge(), "pointerenter");
     props.enabled = false;
```

**File**: `apps/desktop/src/lib/layout/__tests__/workspaceMinimums.spec.ts` (added, +99/-0)
```diff
@@ -0,0 +1,99 @@
+import { readFileSync } from "node:fs";
+import { describe, expect, it } from "vitest";
+import { requiredWorkspaceMinWidth, shouldApplyWorkspaceMinimums, WORKSPACE_EDITOR_MIN_WIDTH, WORKSPACE_PANEL_MIN_WIDTH, WORKSPACE_SIDEBAR_MIN_WIDTH, workspaceEditorClasses, workspacePanelClasses, workspaceSidebarPanelClasses } from "../workspaceMinimums";
+
+// The row's content box, i.e. what the panels share. On desktop the 760px Tauri
+// floor leaves 752px after the panel gutter's 4px padding, and the Web build can
+// be a phone at 390px.
+const desktopMinimumWindowRow = 752;
+const phoneRow = 390;
+
+describe("workspace minimum width budget", () => {
+  it("needs the documented 760px floor for sidebar + editor + one panel", () => {
+    expect(requiredWorkspaceMinWidth(true, 1)).toBe(760);
+    expect(WORKSPACE_SIDEBAR_MIN_WIDTH + WORKSPACE_EDITOR_MIN_WIDTH + WORKSPACE_PANEL_MIN_WIDTH).toBe(760);
+    expect(requiredWorkspaceMinWidth(false, 1)).toBe(560);
+    expect(requiredWorkspaceMinWidth(false, 0)).toBe(320);
+  });
+
+  it("never applies to the Web build, however wide the browser is", () => {
+    for (const availableWidth of [phoneRow, 760, 1440, 2560]) {
+      expect(shouldApplyWorkspaceMinimums({ availableWidth, sidebarInFlow: false, rightPanelCount: 1, desktop: false })).toBe(false);
+      expect(shouldApplyWorkspaceMinimums({ availableWidth, sidebarInFlow: true, rightPanelCount: 1, desktop: false })).toBe(false);
+    }
+  });
+
+  it("falls back to the original layout when a narrow desktop row cannot fit the minimums", () => {
+    // A side-by-side editor + panel at phone width is exactly the case the review
+    // rejected: 390 < 320 + 240, so the panels must keep their own layout.
+    expect(shouldApplyWorkspaceMinimums({ availableWidth: phoneRow, sidebarInFlow: false, rightPanelCount: 1, desktop: true })).toBe(false);
+    // Sidebar pushes it further over the budget.
+    expect(shouldApplyWorkspaceMinimums({ availableWidth: 500, sidebarInFlow: true, rightPanelCount: 1, desktop: true })).toBe(false);
+    // One pixel short of the budget is still short.
+    expect(shouldApplyWorkspaceMinimums({ availableWidth: 559, sidebarInFlow: false, rightPanelCount: 1, desktop: true })).toBe(false);
+  });
+
+  it("applies once the visible panels fit", () => {
+    expect(shouldApplyWorkspaceMinimums({ availableWidth: 560, sidebarInFlow: false, rightPanelCount: 1, desktop: true })).toBe(true);
+    expect(shouldApplyWorkspaceMinimums({ availableWidth: desktopMinimumWindowRow, sidebarInFlow: true, rightPanelCount: 0, desktop: true })).toBe(true);
+    expect(shouldApplyWorkspaceMinimums({ availableWidth: 1440, sidebarInFlow: true, rightPanelCount: 2, desktop: true })).toBe(true);
+  });
+
+  it("reserves the panel gaps and rendered shortcut rail before enabling minimums", () => {
+    const panels = { sidebarInFlow: true, rightPanelCount: 1, desktop: true, columnGap: 4 };
+    expect(shouldApplyWorkspaceMinimums({ ...panels, availableWidth: 760 })).toBe(false);
+    expect(shouldApplyWorkspaceMinimums({ ...panels, availableWidth: 768 })).toBe(true);
+    expect(shouldApplyWorkspaceMinimums({ ...panels, fixedColumnWidths: [40], availableWidth: 811 })).toBe(false);
+    expect(shouldApplyWorkspaceMinimums({ ...panels, fixedColumnWidths: [40], availableWidth: 812 })).toBe(true);
+  });
+
+  it("falls back as soon as one more panel would overflow the row", () => {
+    // 200 + 320 + 3 * 240 = 1240 > 1200: the fourth panel used to be pushed out.
+    expect(shouldApplyWorkspaceMinimums({ availableWidth: 1200, sidebarInFlow: true, rightPanelCount: 3, desktop: true })).toBe(false);
+    expect(shouldApplyWorkspaceMinimums({ availableWidth: 1240, sidebarInFlow: true, rightPanelCount: 3, desktop: true })).toBe(true);
+    expect(shouldApplyWorkspaceMinimums({ availableWidth: 1440, sidebarInFlow: true, rightPanelCount: 4, desktop: true })).toBe(false);
+  });
+
+  it("stays off until the row has been measured", () => {
+    expect(shouldApplyWorkspaceMinimums({ availableWidth: 0, sidebarInFlow: true, rightPanelCount: 0, desktop: true })).toBe(false);
+    expect(shouldApplyWorkspaceMinimums({ availableWidth: Number.NaN, sidebarInFlow: true, rightPanelCount: 0, desktop: true })).toBe(false);
+    expect(requiredWorkspaceMinWidth(true, Number.NaN)).toBe(520);
+    expect(requiredWorkspaceMinWidth(true, -2)).toBe(520);
+  });
+});
+
+describe("workspace minimum classes", () => {
+  it("keeps the pre-#16570 shrink layout when the minimums are inactive", () => {
+    expect(workspaceEditorClasses({ minimumsActive: false, classic: false, detached: false })).toBe("flex-1 min-w-0 overflow-hidden dbx-panel bg-background");
+    expect(workspaceEditorClasses({ minimumsActive: false, classic: true, detached: false })).toBe("flex-1 min-w-0 overflow-hidden");
+    expect(workspaceEditorClasses({ minimumsActive: false, classic: false, detached: true })).toBe("flex-1 min-w-0 overflow-hidden bg-background");
+  
```

**File**: `apps/desktop/src/lib/layout/workspaceMinimums.ts` (added, +73/-0)
```diff
@@ -0,0 +1,73 @@
+/**
+ * Width budget for the workspace row: sidebar | editor | right-hand panels.
+ *
+ * 760 CSS px is the Tauri window floor (`src-tauri/tauri.conf.json` minWidth) and
+ * the arithmetic behind it is 200 sidebar + 320 editor + 240 right panel. That
+ * floor is a desktop-only guarantee: App.vue also renders the Web build, which
+ * can be a phone (≈390 px) and where the sidebar is an overlay instead of a
+ * column. On top of that, the desktop can open several right panels at once, so
+ * a hard min-width either squeezes the editor to nothing or pushes the last
+ * panel out of the window.
+ *
+ * The minimums therefore only apply while they still fit in the row, and only in
+ * the desktop shell; otherwise the row keeps its original layout (the flexible
+ * editor absorbs the missing width, the panels keep their stored width).
+ */
+export const WORKSPACE_SIDEBAR_MIN_WIDTH = 200;
+export const WORKSPACE_EDITOR_MIN_WIDTH = 320;
+export const WORKSPACE_PANEL_MIN_WIDTH = 240;
+
+export interface WorkspaceRowWidths {
+  /** Content-box width of the workspace row measured from the DOM; 0 while unmeasured. */
+  availableWidth: number;
+  /** The sidebar is pinned in the flex row (not the narrow-Web overlay). */
+  sidebarInFlow: boolean;
+  /** Right-hand panels visible next to the editor. */
+  rightPanelCount: number;
+  /** Flex gap between columns, in CSS pixels. */
+  columnGap?: number;
+  /** Rendered widths of additional fixed columns, such as the shortcut rail. */
+  fixedColumnWidths?: readonly number[];
+  /** Tauri shell, i.e. the only place the 760px floor exists. */
+  desktop: boolean;
+}
+
+/** Smallest row width the minimums need, given what is currently visible. */
+export function requiredWorkspaceMinWidth(sidebarInFlow: boolean, rightPanelCount: number): number {
+  const panels = Number.isFinite(rightPanelCount) ? Math.max(0, Math.trunc(rightPanelCount)) : 0;
+  return (sidebarInFlow ? WORKSPACE_SIDEBAR_MIN_WIDTH : 0) + WORKSPACE_EDITOR_MIN_WIDTH + panels * WORKSPACE_PANEL_MIN_WIDTH;
+}
+
+export function shouldApplyWorkspaceMinimums({ availableWidth, sidebarInFlow, rightPanelCount, columnGap = 0, fixedColumnWidths = [], desktop }: WorkspaceRowWidths): boolean {
+  if (!desktop) return false;
+  if (!Number.isFinite(availableWidth) || availableWidth <= 0) return false;
+  const panels = Number.isFinite(rightPanelCount) ? Math.max(0, Math.trunc(rightPanelCount)) : 0;
+  const fixedColumns = fixedColumnWidths.filter((width) => Number.isFinite(width) && width > 0);
+  const gapCount = panels + fixedColumns.length + Number(sidebarInFlow);
+  const overhead = gapCount * columnGap + fixedColumns.reduce((sum, width) => sum + width, 0);
+  return availableWidth >= requiredWorkspaceMinWidth(sidebarInFlow, panels) + overhead;
+}
+
+/**
+ * `data-editor-content` classes. `minimumsActive` off keeps the pre-#16570
+ * layout: `min-w-0` lets the editor give its width to the panels.
+ */
+export function workspaceEditorClasses({ minimumsActive, classic, detached }: { minimumsActive: boolean; classic: boolean; detached: boolean }): string {
+  const sizing = `flex-1 ${minimumsActive ? "min-w-[320px]" : "min-w-0"} overflow-hidden`;
+  if (detached) return `${sizing} bg-background`;
+  return classic ? sizing : `${sizing} dbx-panel bg-background`;
+}
+
+/**
+ * Right-hand panel classes without the surface background, which differs
+ * between the classic layout and the panel layout. `shrink-0` is the original
+ * behaviour and is what the fallback returns to.
+ */
+export function workspacePanelClasses({ minimumsActive }: { minimumsActive: boolean }): string {
+  return `h-full ${minimumsActive ? "shrink min-w-[240px]" : "shrink-0"} relative z-30 isolate`;
+}
+
+/** Pinned `SidebarReveal` panel classes; the overlay branch is untouched. */
+export function workspaceSidebarPanelClasses({ minimumsActive }: { minimumsActive: boolean }): string {
+  return minimumsActive ? "h-full shrink min-w-[200px]" : "h-full shrink-0";
+}
```

---

### Incident Patch 2: `b00584e7` (2026-12-12)
**Commit Message**: fix(grid): stop prompting uncommitted result changes after commit (#16677) (#16716)

* fix(grid): keep pending-changes guard synced with live editor and commit lifecycle

* fix(grid): resync detail draft on discard and clear multi-result snapshots on reload

* test(grid): add regression tests for committed result set pending-changes guard

* fix(grid): guard multi-result reload and skip auto-refresh with pending drafts

**File**: `apps/desktop/src/App.vue` (modified, +4/-1)
```diff
@@ -1329,6 +1329,7 @@ const {
   dangerSql,
   showResultChangesDialog,
   onResultChangesConfirm,
+  confirmReplaceResultGroupChanges,
   showDangerDialog,
   suppressDangerConfirm,
   tryExecute,
@@ -1594,7 +1595,9 @@ async function requestMultiDbExecute() {
 const dialogs = useDialogSources();
 const { getDatabaseOptions } = useDatabaseOptions({ activate: false });
 const { openLineageTarget, openDatabaseSearchTarget, openDiagramTarget, openObjectBrowserTableTarget, onStructureEditorSaved, openTableTarget } = useNavigationTargets(dialogs);
-const { onExecuteSql, onReloadData, onPaginate, onSort } = useDataGridActions(activeTab);
+const { onExecuteSql, onReloadData, onPaginate, onSort } = useDataGridActions(activeTab, {
+  confirmReplacePendingResultChanges: confirmReplaceResultGroupChanges,
+});
 const { setupTauriListeners, cleanupTauriListeners } = useTauriEvents({
   openTableTarget,
   openSqlFilePath,
```

**File**: `apps/desktop/src/components/grid/DataGrid.vue` (modified, +21/-1)
```diff
@@ -429,6 +429,7 @@ import { parseDataGridOrderByInput } from "@/lib/dataGrid/dataGridOrderByParser"
 import type { CellPosition } from "@/lib/dataGrid/gridSelection";
 import type { GridSnapshotSource } from "@/lib/gridSnapshot/gridSnapshot";
 import { createDataGridRuntimeScope } from "@/lib/dataGrid/dataGridRuntime";
+import { tabResultGroupPendingChangesState } from "@/lib/dataGrid/dataGridPendingChanges";
 import { useDataGridEditor } from "@/composables/useDataGridEditor";
 import { useDataGridSort } from "@/composables/useDataGridSort";
 import { buildDataGridStructuredOrderBy, combineDataGridOrderByInputs, useDataGridSortBuilder } from "@/composables/useDataGridSortBuilder";
@@ -859,7 +860,7 @@ const emit = defineEmits<{
 }>();
 
 const autoRefresh = useDataGridAutoRefresh({
-  canRefresh: computed(() => !isSaving.value && !props.loading),
+  canRefresh: computed(() => !isSaving.value && !props.loading && !hasPendingChanges.value && !hasPendingDataEditorDraft.value),
   refresh: () => reloadTableData("auto-refresh"),
 });
 const autoRefreshIntervalSeconds = autoRefresh.intervalSeconds;
@@ -5411,6 +5412,8 @@ watch(saveConfirmOpen, (isOpen) => {
   void connectionStore.loadSalesforceCurrentUser(props.connectionId);
 });
 
+let resyncDetailEditOnDiscard: (() => void) | undefined;
+
 const editor = useDataGridEditor({
   result: computed(() => props.result),
   editable: computed(() => effectiveEditable.value),
@@ -5430,6 +5433,7 @@ const editor = useDataGridEditor({
   onSaveConflict: (message) => toast(message, 5000),
   onAdoptedSaveCompleted: () => toast(t("grid.saveCompleted"), 3000),
   hasPendingEditorDraft: () => hasPendingDataEditorDraft.value,
+  onChangesDiscarded: () => resyncDetailEditOnDiscard?.(),
   sql: computed(() => props.sql),
   searchText,
   whereFilterInput,
@@ -6068,6 +6072,19 @@ async function onToolbarRefresh() {
 }
 
 async function reloadTableData(intent: DataGridReloadIntent) {
+  const currentResultTab = props.context === "results" && props.tabId ? queryStore.tabs.find((candidate) => candidate.id === props.tabId) : undefined;
+  const groupPendingState = currentResultTab?.mode === "query" ? tabResultGroupPendingChangesState(currentResultTab) : undefined;
+  if (intent === "auto-refresh" && (isSaving.value || props.loading || hasPendingChanges.value || hasPendingDataEditorDraft.value || groupPendingState !== undefined)) {
+    return;
+  }
+  const deferReloadPreparation = (intent === "refresh" || intent === "row-identifier-change") && currentResultTab?.mode === "query" && (currentResultTab.results?.length ?? 0) > 1 && groupPendingState !== undefined;
+  if (deferReloadPreparation) {
+    // Whole-group refresh goes through the shared pending-changes guard first,
+    // so avoid arming the busy overlay or discarding local transaction state
+    // before the user confirms replacement.
+    emit("reload", props.sql, searchText.value, currentWhereInput(), effectiveOrderBy(), pageSize.value, hasPendingConditionInputs() ? 0 : (currentPage.value - 1) * pageSize.value, intent);
+    return;
+  }
   if (transactionActive.value) {
     discardChanges();
   }
@@ -8873,6 +8890,7 @@ const {
   canCompareDetailJson,
   activeValueEditorActions,
   resetDetailEdit,
+  resyncDetailEdit,
   syncEditorFromDetailEdit,
   startDetailEdit,
   commitDetailEdit,
@@ -8887,6 +8905,7 @@ const {
   openDetailJsonCompare,
   setDetailNull,
 } = detailEdit;
+resyncDetailEditOnDiscard = resyncDetailEdit;
 
 const hasPendingDataEditorDraft = computed(() => hasPendingDetailEditorDraft.value || hasPendingInlineEditorDraft.value);
 const oracleLoadAllWouldDiscardEdits = computed(() => {
@@ -12440,6 +12459,7 @@ function applyGeneratedDetailValue(kind: CellValueGenerationKind, generationOpti
     preserveEmptyString: kind === "empty",
   });
   detailEditValue.value = cellEditorTextForValue(value, detail.colIndex);
+  detailEditOriginalValue.value = detailEditValue.value;
   syncEditorFromDetailEdit();
   isEditingDetail.value = activeCellDetailTab.value === "valueEditor";
   detailCell.value = { ...detailCell.value! };
```

**File**: `apps/desktop/src/components/grid/__tests__/DataGridCommittedPendingGuard.spec.ts` (added, +741/-0)
```diff
@@ -0,0 +1,741 @@
+// @vitest-environment happy-dom
+
+import { computed, createApp, defineComponent, h, KeepAlive, markRaw, nextTick, ref, type App, type PropType } from "vue";
+import { createPinia, setActivePinia } from "pinia";
+import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";
+import i18n from "@/i18n";
+import type { ColumnInfo, ConnectionConfig, QueryResult, QueryTab } from "@/types/database";
+import { TooltipProvider } from "@/components/ui/tooltip";
+
+const apiMocks = vi.hoisted(() => ({
+  prepareDataGridSave: vi.fn(),
+  executeBatch: vi.fn(),
+  executeInTransaction: vi.fn(),
+  executeInManualTransaction: vi.fn(),
+  executeQuery: vi.fn(),
+  executeMultiWithProgress: vi.fn(),
+  analyzeEditableQueryEditability: vi.fn(),
+  prepareQueryPaginationExecutionPlan: vi.fn(),
+  cancelQuery: vi.fn(),
+  closeQuerySession: vi.fn(),
+  closeClientConnectionSession: vi.fn(),
+}));
+
+vi.mock("@/lib/backend/api", async (importOriginal) => {
+  const actual = await importOriginal<typeof import("@/lib/backend/api")>();
+  return {
+    ...actual,
+    prepareDataGridSave: apiMocks.prepareDataGridSave,
+    executeBatch: apiMocks.executeBatch,
+    executeInTransaction: apiMocks.executeInTransaction,
+    executeInManualTransaction: apiMocks.executeInManualTransaction,
+    executeQuery: apiMocks.executeQuery,
+    executeMultiWithProgress: apiMocks.executeMultiWithProgress,
+    analyzeEditableQueryEditability: apiMocks.analyzeEditableQueryEditability,
+    prepareQueryPaginationExecutionPlan: apiMocks.prepareQueryPaginationExecutionPlan,
+    cancelQuery: apiMocks.cancelQuery,
+    closeQuerySession: apiMocks.closeQuerySession,
+    closeClientConnectionSession: apiMocks.closeClientConnectionSession,
+    saveEditorSettings: vi.fn().mockResolvedValue(undefined),
+    saveOpenTabsState: vi.fn().mockResolvedValue(undefined),
+    saveHistory: vi.fn().mockResolvedValue(undefined),
+    getTablePartitionStatus: vi.fn().mockResolvedValue(null),
+    listObjectStatistics: vi.fn().mockResolvedValue([]),
+    getTableComment: vi.fn().mockResolvedValue(null),
+    buildDataGridContextFilterCondition: vi.fn().mockResolvedValue(null),
+    buildTableSelectSql: vi.fn().mockResolvedValue("SELECT id, name FROM users"),
+    unlockConnectionWrites: vi.fn(),
+    lockConnectionWrites: vi.fn(),
+    connectionWriteUnlockState: vi.fn().mockResolvedValue(0),
+  };
+});
+
+vi.mock("vue-virtual-scroller", async () => {
+  const { defineComponent, h } = await import("vue");
+  return {
+    RecycleScroller: defineComponent({
+      props: {
+        items: {
+          type: Array as PropType<unknown[]>,
+          default: () => [],
+        },
+      },
+      setup(props, { attrs, slots }) {
+        return () =>
+          h(
+            "div",
+            attrs,
+            props.items.map((item) => slots.default?.({ item })),
+          );
+      },
+    }),
+  };
+});
+
+vi.mock("@/composables/useDataGridColumnResize", async (importOriginal) => {
+  const actual = await importOriginal<typeof import("@/composables/useDataGridColumnResize")>();
+  const { ref } = await import("vue");
+  return {
+    ...actual,
+    useDataGridColumnResize: () => ({
+      initColumnWidths: vi.fn(),
+      onResizeStart: vi.fn(),
+      autoFitColumn: vi.fn(),
+      hasUserSizedColumns: ref(false),
+      renderedColumnWidths: ref([100, 160]),
+      totalWidth: ref(260),
+      columnVars: ref({ "--total-w": "260px" }),
+      getIsResizing: () => false,
+    }),
+  };
+});
+
+import DataGrid from "../DataGrid.vue";
+import { clearDataGridPendingSnapshotsForTab, dataGridPendingChangesState } from "@/composables/useDataGridEditor";
+import { useDataGridActions } from "@/composables/useDataGridActions";
+import { useSqlExecution } from "@/composables/useSqlExecution";
+import type { DataGridReloadIntent } from "@/lib/dataGrid/dataGridToolbar";
+import { resultGridCacheKey, resultGridInstanceKey, resultSqlForGrid } from "@/lib/tabs/tabPresentation";
+import { useConnectionStore } from "@/stores/connectionStore";
+import { useHistoryStore } from "@/stores/historyStore";
+import { useQueryStore } from "@/stores/queryStore";
+import { useSettingsStore } from "@/stores/settingsStore";
+
+const mountedApps: Array<{ app: App; host: HTMLElement; tabId: string }> = [];
+
+function createResult(rows: QueryResult["rows"]): QueryResult {
+  return markRaw<QueryResult>({
+    columns: ["id", "name"],
+    rows,
+    affected_rows: rows.length,
+    execution_time_ms: 1,
+  });
+}
+
+function mountResultGridWithExecution(options: { keepAlive?: boolean; tabId?: string } = {}) {
+  const pinia = createPinia();
+  setActivePinia(pinia);
+  const settingsStore = useSettingsStore();
+  settingsStore.updateEditorSettings({
+    dataGridRenderMode: "canvas",
+    dataGridMultiRowTranspose: false,
+    dataGridHideNullColumns: false,
+    dataGridStripedRows: true,
+    dataGridQuickEntry: false,
+    dataGridCellDetailDialogDefaul
```

**File**: `apps/desktop/src/composables/__tests__/useDataGridActions.refreshActiveResultRun.spec.ts` (modified, +139/-4)
```diff
@@ -69,10 +69,20 @@ vi.mock("@/stores/settingsStore", () => ({
   }),
 }));
 
-vi.mock("@/composables/useDataGridEditor", () => ({
-  clearDataGridPendingSnapshot: mocks.clearDataGridPendingSnapshot,
-  clearDataGridPendingSnapshotsForTab: mocks.clearDataGridPendingSnapshotsForTab,
-}));
+vi.mock("@/composables/useDataGridEditor", async (importOriginal) => {
+  const actual = await importOriginal<typeof import("@/composables/useDataGridEditor")>();
+  return {
+    ...actual,
+    clearDataGridPendingSnapshot: vi.fn((cacheKey: string) => {
+      mocks.clearDataGridPendingSnapshot(cacheKey);
+      actual.clearDataGridPendingSnapshot(cacheKey);
+    }),
+    clearDataGridPendingSnapshotsForTab: vi.fn((tabId: string) => {
+      mocks.clearDataGridPendingSnapshotsForTab(tabId);
+      actual.clearDataGridPendingSnapshotsForTab(tabId);
+    }),
+  };
+});
 
 vi.mock("@/composables/useToast", () => ({
   useToast: () => ({ toast: mocks.toast }),
@@ -278,4 +288,129 @@ describe("useDataGridActions refreshActiveResultRun integration", () => {
     expect(tab().result?.rows).toEqual([[7]]);
     expect(tab().result?.sourceLabel).toBe("app.t");
   });
+
+  it("clears cached pending snapshots for every replaced result set when refreshing a multi-result query (#16677)", async () => {
+    mocks.executeMulti.mockResolvedValueOnce([resultOf([[1]]), resultOf([[2]])]).mockResolvedValueOnce([resultOf([[10]]), resultOf([[20]])]);
+    const { useQueryStore } = await import("@/stores/queryStore");
+    const { useDataGridActions } = await import("@/composables/useDataGridActions");
+    const { resultGridInstanceKey } = await import("@/lib/tabs/tabPresentation");
+    const store = useQueryStore();
+    const tabId = store.createTab("mysql-1", "app", "Query");
+    const tab = () => store.tabs.find((item) => item.id === tabId)!;
+    const actions = useDataGridActions(computed(() => tab()));
+
+    await store.executeCurrentSql("SELECT 1; SELECT 2");
+    expect(tab().results).toHaveLength(2);
+    store.setActiveResultIndex(tabId, 1);
+    const firstResultKey = resultGridInstanceKey({ ...tab(), activeResultIndex: 0 });
+    const secondResultKey = resultGridInstanceKey({ ...tab(), activeResultIndex: 1 });
+    mocks.clearDataGridPendingSnapshot.mockClear();
+
+    await actions.onReloadData(tabId, "SELECT 2", "", "", "", undefined, undefined, "refresh");
+
+    expect(mocks.clearDataGridPendingSnapshot).toHaveBeenCalledWith(firstResultKey);
+    expect(mocks.clearDataGridPendingSnapshot).toHaveBeenCalledWith(secondResultKey);
+  });
+
+  it("guards whole-group manual refresh and skips auto-refresh when a non-active result carries a real cached draft", async () => {
+    mocks.executeMulti.mockResolvedValueOnce([resultOf([[1]]), resultOf([[2]])]).mockResolvedValueOnce([resultOf([[10]]), resultOf([[20]])]);
+    const { ref } = await import("vue");
+    const { useQueryStore } = await import("@/stores/queryStore");
+    const { useDataGridActions } = await import("@/composables/useDataGridActions");
+    const { clearDataGridPendingSnapshotsForTab, dataGridPendingChangesState, useDataGridEditor } = await import("@/composables/useDataGridEditor");
+    const { resultGridInstanceKey } = await import("@/lib/tabs/tabPresentation");
+    const { tabResultGroupPendingChangesState } = await import("@/lib/dataGrid/dataGridPendingChanges");
+    const store = useQueryStore();
+    const tabId = store.createTab("mysql-1", "app", "Query");
+    const tab = () => store.tabs.find((item) => item.id === tabId)!;
+
+    let decision: "proceed" | "cancelled" | "busy" = "cancelled";
+    const confirmReplacePendingResultChanges = vi.fn(async (candidateTab, options?: { allowPrompt?: boolean }) => {
+      const state = tabResultGroupPendingChangesState(candidateTab);
+      if (options?.allowPrompt === false) return state ? "busy" : "proceed";
+      return state === "pending" ? decision : state === "saving" ? "busy" : "proceed";
+    });
+    const actions = useDataGridActions(
+      computed(() => tab()),
+      { confirmReplacePendingResultChanges },
+    );
+
+    try {
+      await store.executeCurrentSql("SELECT 1; SELECT 2");
+      expect(tab().results).toHaveLength(2);
+      const firstResultKey = resultGridInstanceKey({ ...tab(), activeResultIndex: 0 });
+      const secondResultKey = resultGridInstanceKey({ ...tab(), activeResultIndex: 1 });
+
+      // Stage a genuine uncommitted edit in Result 0 and cache it as if switching away to Result 1.
+      const firstResultEditor = useDataGridEditor({
+        result: computed(() => tab().results![0]!),
+        editable: computed(() => true),
+        tableMeta: computed(() => ({
+          tableName: "t1",
+          columns: [{ name: "value", data_type: "int", is_nullable: false, column_default: null, is_primary_key: true, extra: null }],
+          primaryKeys: ["value"],
+        })),
+        connectionId: computed(() => "mysql-1"),
+        database: computed(() => "app"),
+    
```

**File**: `apps/desktop/src/composables/__tests__/useDataGridActions.spec.ts` (modified, +1/-0)
```diff
@@ -33,6 +33,7 @@ const mocks = vi.hoisted(() => ({
 
 vi.mock("vue-i18n", () => ({
   useI18n: () => ({ t: (key: string) => key }),
+  createI18n: () => ({ install: () => {}, global: { t: (key: string) => key, locale: { value: "en" } } }),
 }));
 
 vi.mock("@/lib/backend/api", () => ({
```

**File**: `apps/desktop/src/composables/__tests__/useDataGridCellDetailEdit.spec.ts` (modified, +41/-0)
```diff
@@ -250,4 +250,45 @@ describe("useDataGridCellDetailEdit", () => {
 
     expect(editor.detailEditValue.value).toBe("plain text");
   });
+
+  it("resyncs or resets stale drafts when grid changes are discarded or reloaded (#16677)", async () => {
+    const activeDetail = ref<DataGridCellDetail | null>(detail("original"));
+    const activeTab = ref<"details" | "valueEditor">("valueEditor");
+    const syncEditor = vi.fn();
+    const editor = useDataGridCellDetailEdit({
+      activeDetail: computed(() => activeDetail.value),
+      activeTab,
+      jsonFormatted: computed(() => false),
+      databaseType: computed(() => "mysql"),
+      resultRows: computed(() => [["id", "original"]]),
+      getColumnInfo: () => undefined,
+      getRowItem: () => ({ sourceIndex: 0, isNew: false, isDeleted: false }),
+      hydrateLargeValueCell: async () => true,
+      applyCellValue: vi.fn(),
+      restoreCellValue: vi.fn(),
+      syncEditor,
+      refreshDetail: vi.fn(),
+      warnFormattedJsonEdit: vi.fn(),
+    });
+
+    await editor.startDetailEdit();
+    editor.detailEditValue.value = "unsaved draft";
+    expect(editor.hasPendingDetailEditorDraft.value).toBe(true);
+
+    activeDetail.value = detail("reloaded");
+    editor.resyncDetailEdit();
+    expect(editor.hasPendingDetailEditorDraft.value).toBe(false);
+    expect(editor.detailEditValue.value).toBe("reloaded");
+    expect(editor.detailEditOriginalValue.value).toBe("reloaded");
+    expect(syncEditor).toHaveBeenLastCalledWith("reloaded", "");
+
+    activeTab.value = "details";
+    await Promise.resolve();
+    await editor.startDetailEdit();
+    editor.detailEditValue.value = "details draft";
+    expect(editor.hasPendingDetailEditorDraft.value).toBe(true);
+    editor.resyncDetailEdit();
+    expect(editor.isEditingDetail.value).toBe(false);
+    expect(editor.hasPendingDetailEditorDraft.value).toBe(false);
+  });
 });
```

**File**: `apps/desktop/src/composables/__tests__/useDataGridEditor.spec.ts` (modified, +163/-1)
```diff
@@ -1,5 +1,5 @@
 // @vitest-environment happy-dom
-import { computed, createApp, nextTick, ref, type Ref } from "vue";
+import { computed, createApp, defineComponent, h, KeepAlive, nextTick, ref, type Ref } from "vue";
 import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";
 import { clearDataGridPendingSnapshot, dataGridPendingChangesState, DATA_GRID_QUICK_ENTRY_DRAFT_ROW_ID, useDataGridEditor, type CustomSaveHandler } from "@/composables/useDataGridEditor";
 import { clearDataGridClipboardCopy, parseDataGridClipboard, rememberDataGridClipboardCopy } from "@/lib/dataGrid/dataGridClipboard";
@@ -207,6 +207,168 @@ describe("pending result changes before execution", () => {
     app = undefined;
     expect(dataGridPendingChangesState(key, "query-pending-guard")).toBeUndefined();
   });
+
+  it("clears pending state after committing when a snapshot was captured while editing (#16677)", async () => {
+    mocks.prepareDataGridSave.mockReset().mockResolvedValue({ statements: ["UPDATE people SET last='CC'"], rollbackStatements: [] });
+    mocks.executeBatch.mockReset().mockResolvedValue({ affected_rows: 1 });
+    mocks.getConfig.mockReset().mockReturnValue(undefined);
+    mocks.addHistory.mockReset().mockResolvedValue(undefined);
+
+    const editor = mountEditor();
+    editor.startEdit(0, 2);
+    editor.editValue.value = "CC";
+    // Simulate a scroll or tab-switch snapshot landing while the cell editor is open.
+    editor.savePendingSnapshot(true, true);
+    editor.commitEdit();
+    expect(editor.hasPendingChanges.value).toBe(true);
+    expect(dataGridPendingChangesState(key, "query-pending-guard")).toBe("pending");
+
+    await editor.saveChanges();
+    expect(editor.hasPendingChanges.value).toBe(false);
+    expect(dataGridPendingChangesState(key, "query-pending-guard")).toBeUndefined();
+
+    // Unmounting afterwards must not resurrect the stale cached editingCell either.
+    app!.unmount();
+    app = undefined;
+    expect(dataGridPendingChangesState(key, "query-pending-guard")).toBeUndefined();
+  });
+
+  it("clears stale cached state after KeepAlive reactivation and commit, undo, or rollback (#16677)", async () => {
+    const show = ref(true);
+    let editor!: ReturnType<typeof useDataGridEditor>;
+    host = document.createElement("div");
+    document.body.append(host);
+    const GridChild = defineComponent({
+      setup() {
+        editor = createEditor(undefined, true, key, undefined, [["AA", null, "BB"]]);
+        editor.discardChanges();
+        return () => h("div");
+      },
+    });
+    app = createApp({
+      setup() {
+        return () => h(KeepAlive, null, { default: () => (show.value ? h(GridChild) : null) });
+      },
+    });
+    app.mount(host);
+
+    editor.applyCellValue(0, 2, "CC");
+    show.value = false;
+    await nextTick();
+    expect(dataGridPendingChangesState(key, "query-pending-guard")).toBe("pending");
+
+    show.value = true;
+    await nextTick();
+    editor.undoPendingChange();
+    expect(editor.hasPendingChanges.value).toBe(false);
+    expect(dataGridPendingChangesState(key, "query-pending-guard")).toBeUndefined();
+
+    // Even after a subsequent unmount, the old deactivated snapshot is gone.
+    app.unmount();
+    app = undefined;
+    expect(dataGridPendingChangesState(key, "query-pending-guard")).toBeUndefined();
+  });
+
+  it("ignores untouched blank rows and unmodified cell editors while protecting modified inline drafts (#16677)", async () => {
+    const editor = mountEditor();
+    editor.addRow();
+    await nextTick();
+    expect(editor.hasPendingChanges.value).toBe(false);
+    expect(dataGridPendingChangesState(key, "query-pending-guard")).toBeUndefined();
+
+    // Unmounting with only an untouched blank row and unmodified editor must stay clean.
+    app!.unmount();
+    app = undefined;
+    expect(dataGridPendingChangesState(key, "query-pending-guard")).toBeUndefined();
+
+    const second = mountEditor();
+    second.startEdit(0, 2);
+    expect(dataGridPendingChangesState(key, "query-pending-guard")).toBeUndefined();
+    app!.unmount();
+    app = undefined;
+    expect(dataGridPendingChangesState(key, "query-pending-guard")).toBeUndefined();
+
+    // A genuinely modified inline draft must still block query execution after unmount.
+    const third = mountEditor();
+    third.startEdit(0, 2);
+    third.editValue.value = "CC";
+    expect(dataGridPendingChangesState(key, "query-pending-guard")).toBe("pending");
+    app!.unmount();
+    app = undefined;
+    expect(dataGridPendingChangesState(key, "query-pending-guard")).toBe("pending");
+  });
+
+  it("cancels a debounced scroll snapshot when saving so stale edits cannot be written back (#16677)", async () => {
+    vi.useFakeTimers();
+    try {
+      mocks.prepareDataGridSave.mockReset().mockResolvedValue({ statements: ["UPDATE people SET last='CC'"], rollbackStatements: [] });
+      mocks.executeBatch.mockReset().mockResolvedValue({ affe
```

**File**: `apps/desktop/src/composables/useDataGridActions.ts` (modified, +29/-1)
```diff
@@ -15,6 +15,8 @@ import { loadVirtualRowIdentifier } from "@/lib/table/virtualRowIdentifier";
 import * as api from "@/lib/backend/api";
 import type { ColumnInfo, QueryTab } from "@/types/database";
 import { useToast } from "@/composables/useToast";
+import { dataGridPendingChangesState } from "@/composables/useDataGridEditor";
+import { tabResultGroupPendingChangesState } from "@/lib/dataGrid/dataGridPendingChanges";
 import { effectiveDatabaseTypeForConnection, metadataSchemaForConnection } from "@/lib/database/jdbcDialect";
 import { invalidateTableMetadataCache, loadTableColumns, loadTableMetadata, TABLE_METADATA_CACHE_TTL_MS } from "@/lib/metadata/tableMetadataCache";
 import { isDataTabMetadataLifecycleStale } from "@/lib/sidebar/dataTabOpenPolicy";
@@ -45,7 +47,11 @@ function visibleQuerySortColumns(columns: string[], hiddenColumnIndexes: number[
   return { resultColumns, columnIndex: visibleColumnIndex };
 }
 
-export function useDataGridActions(activeTab: ComputedRef<QueryTab | undefined>) {
+export interface UseDataGridActionsOptions {
+  confirmReplacePendingResultChanges?: (tab: QueryTab, options?: { allowPrompt?: boolean }) => Promise<"proceed" | "cancelled" | "busy">;
+}
+
+export function useDataGridActions(activeTab: ComputedRef<QueryTab | undefined>, options: UseDataGridActionsOptions = {}) {
   const { t } = useI18n();
   const { toast } = useToast();
   const connectionStore = useConnectionStore();
@@ -54,6 +60,20 @@ export function useDataGridActions(activeTab: ComputedRef<QueryTab | undefined>)
   const pendingDataReloads = new Set<QueryTab>();
   const metadataRequests = new WeakMap<QueryTab, object>();
 
+  async function allowResultGroupReload(tab: QueryTab, intent?: DataGridReloadIntent): Promise<boolean> {
+    const allowPrompt = intent !== "auto-refresh";
+    if (options.confirmReplacePendingResultChanges) {
+      return (await options.confirmReplacePendingResultChanges(tab, { allowPrompt })) === "proceed";
+    }
+    const state = tabResultGroupPendingChangesState(tab);
+    if (!allowPrompt) return state === undefined;
+    if (state === "saving") {
+      toast(t("grid.queryWhileSaving"), 5000);
+      return false;
+    }
+    return state === undefined;
+  }
+
   // A data-grid action names the tab that emitted the event, so a queued
   // or late-routed event cannot fall back to whichever tab is active now.
   function resolveActionTab(tabId: string | undefined): QueryTab | undefined {
@@ -328,6 +348,7 @@ export function useDataGridActions(activeTab: ComputedRef<QueryTab | undefined>)
     const startedAt = performance.now();
     const elapsed = () => `${Math.round(performance.now() - startedAt)}ms`;
     if (tab.mode === "data" && tableMetaForDataTab(tab)) {
+      if (intent === "auto-refresh" && dataGridPendingChangesState(tab.id, tab.id, tab.resultViewGeneration)) return;
       if (pendingDataReloads.has(tab)) return;
       pendingDataReloads.add(tab);
       const registered = queryStore.tabs.includes(tab);
@@ -556,6 +577,7 @@ export function useDataGridActions(activeTab: ComputedRef<QueryTab | undefined>)
     if ((intent === "refresh" || intent === "auto-refresh" || intent === "row-identifier-change") && tab.mode === "query" && (tab.results?.length ?? 0) > 1) {
       const resultGroupSql = tab.resultBaseSql || tab.lastExecutedSql || tab.sql;
       if (!resultGroupSql.trim()) return;
+      if (!(await allowResultGroupReload(tab, intent))) return;
       tab.resultSortColumn = undefined;
       tab.resultSortColumnIndex = undefined;
       tab.resultSortDirection = undefined;
@@ -571,6 +593,9 @@ export function useDataGridActions(activeTab: ComputedRef<QueryTab | undefined>)
       });
       return;
     }
+    if (tab.mode === "query" && intent === "auto-refresh" && !(await allowResultGroupReload(tab, intent))) {
+      return;
+    }
     if (tab.resultSortedSql) {
       const sortColumns = visibleQuerySortColumns(tab.result?.columns ?? [], tab.result?.hidden_column_indexes, tab.resultSortColumnIndex ?? -1);
       const rebuildHiddenKeySort = !!tab.result?.hidden_column_indexes?.length && tab.resultSortMode === "database" && !!tab.resultSortDirection && !!tab.resultSortColumn && !!sortColumns;
@@ -605,6 +630,9 @@ export function useDataGridActions(activeTab: ComputedRef<QueryTab | undefined>)
       });
       return;
     }
+    if (tab.mode === "query" && (tab.results?.length ?? 0) > 1 && !(await allowResultGroupReload(tab, intent))) {
+      return;
+    }
     await queryStore.executeCurrentTab();
   }
 
```

---

### Incident Patch 3: `2878b9bd` (2026-12-12)
**Commit Message**: fix(web): start table exports without waiting for progress events (#16895)

Submit the export before subscribing to SSE so a proxy waiting for the first event cannot block the request. Replay the latest progress for fast exports and keep existing subscribers connected for older clients.

Fixes #16893

**File**: `apps/desktop/src/lib/backend/__tests__/tableExportStart.spec.ts` (added, +55/-0)
```diff
@@ -0,0 +1,55 @@
+import { afterEach, describe, expect, it, vi } from "vitest";
+import { startTableExport } from "@/lib/backend/http";
+import type { TableExportRequest } from "@/lib/backend/tauri";
+
+const request: TableExportRequest = { exportId: "export-1", connectionId: "local", database: "test", tableName: "orders", filePath: "orders.csv", format: "csv" };
+
+describe("web table export", () => {
+  afterEach(() => vi.unstubAllGlobals());
+
+  it.each(["Done", "Error", "Cancelled"] as const)("starts before opening the progress stream and handles an immediate %s", async (status) => {
+    const post = vi.fn().mockResolvedValue(Response.json({ exportId: request.exportId }));
+    vi.stubGlobal("fetch", post);
+    const link = { href: "", click: vi.fn() };
+    vi.stubGlobal("document", { createElement: () => link });
+
+    const streams: ProgressStream[] = [];
+    class ProgressStream {
+      close = vi.fn();
+      onmessage?: (event: { data: string }) => void;
+      constructor(readonly url: string) {
+        streams.push(this);
+      }
+    }
+    vi.stubGlobal("EventSource", ProgressStream);
+
+    const onProgress = vi.fn();
+    const result = startTableExport(request, onProgress);
+    expect(post).toHaveBeenCalledWith("/api/export/table", expect.objectContaining({ method: "POST", body: JSON.stringify({ request }) }));
+    expect(streams).toHaveLength(0);
+    await vi.waitFor(() => expect(streams).toHaveLength(1));
+    const [source] = streams;
+    expect(source.url).toBe("/api/export/table/progress/export-1");
+
+    const progress = { exportId: request.exportId, tableName: request.tableName, status, rowsExported: 12, totalRows: 12, errorMessage: status === "Error" ? "export interrupted" : undefined };
+    source.onmessage?.({ data: JSON.stringify(progress) });
+    if (status === "Error") {
+      await expect(result).rejects.toThrow("export interrupted");
+    } else {
+      await expect(result).resolves.toEqual(progress);
+    }
+    expect(post).toHaveBeenCalledOnce();
+    expect(onProgress).toHaveBeenCalledWith(progress);
+    expect(source.close).toHaveBeenCalledOnce();
+    expect(link.click).toHaveBeenCalledTimes(status === "Done" ? 1 : 0);
+    if (status === "Done") expect(link.href).toBe("/api/export/table/download/export-1");
+  });
+
+  it("does not subscribe when the server rejects the export", async () => {
+    vi.stubGlobal("fetch", vi.fn().mockResolvedValue(Response.json({ message: "rejected" }, { status: 400 })));
+    const stream = vi.fn();
+    vi.stubGlobal("EventSource", stream);
+    await expect(startTableExport(request, vi.fn())).rejects.toThrow("rejected");
+    expect(stream).not.toHaveBeenCalled();
+  });
+});
```

**File**: `apps/desktop/src/lib/backend/http.ts` (modified, +3/-9)
```diff
@@ -4047,9 +4047,11 @@ export async function recordDatabaseExportDestination(_directory: string): Promi
 
 export async function startTableExport(request: TableExportRequest, onProgress: (progress: TableExportProgress) => void): Promise<TableExportProgress> {
   const { exportId } = request;
+  // A proxy may hold the SSE response until the first progress event. The server
+  // replays the latest event even if a small table finishes before we subscribe.
+  await post("/api/export/table", { request });
 
   return new Promise((resolve, reject) => {
-    let started = false;
     let settled = false;
     const eventSource = new EventSource(apiUrl(`/api/export/table/progress/${exportId}`));
 
@@ -4060,14 +4062,6 @@ export async function startTableExport(request: TableExportRequest, onProgress:
       callback();
     };
 
-    eventSource.onopen = () => {
-      if (started) return;
-      started = true;
-      post("/api/export/table", { request }).catch((error) => {
-        finish(() => reject(error));
-      });
-    };
-
     eventSource.onmessage = (event) => {
       const progress: TableExportProgress = JSON.parse(event.data);
       onProgress(progress);
```

**File**: `crates/dbx-web/src/routes/table_export.rs` (modified, +74/-18)
```diff
@@ -17,6 +17,7 @@ use serde::Deserialize;
 
 use crate::error::AppError;
 use crate::routes::export_download::{attachment_content_disposition, export_download_filename};
+use crate::sse::{TransferProgressChannel, TransferReplayEventKind};
 use crate::state::{WebExportFile, WebState};
 
 #[derive(Deserialize)]
@@ -31,6 +32,23 @@ pub struct CancelExportRequest {
     pub export_id: String,
 }
 
+// Older web clients subscribe before starting the export. Both requests must
+// use the same channel regardless of which arrives first.
+async fn table_export_channel(state: &WebState, key: &str) -> Arc<TransferProgressChannel> {
+    let mut channels = state.transfer_progress_channels.write().await;
+    channels.entry(key.to_string()).or_insert_with(|| Arc::new(TransferProgressChannel::new())).clone()
+}
+
+fn send_table_export_progress(channel: &TransferProgressChannel, progress: &TableExportProgress) {
+    if let Ok(json) = serde_json::to_string(progress) {
+        let kind = match progress.status {
+            ExportStatus::Done | ExportStatus::Error | ExportStatus::Cancelled => TransferReplayEventKind::Terminal,
+            _ => TransferReplayEventKind::Progress,
+        };
+        channel.send(json, kind);
+    }
+}
+
 pub async fn start_table_export(
     State(state): State<Arc<WebState>>,
     Json(body): Json<StartExportRequest>,
@@ -65,10 +83,8 @@ pub async fn start_table_export(
         .await
         .insert(export_id.clone(), WebExportFile { file_path, download_filename, format: ext.to_string() });
 
-    let tx = {
-        let mut channels = state.sse_channels.write().await;
-        channels.entry(export_id.clone()).or_insert_with(|| tokio::sync::broadcast::channel::<String>(256).0).clone()
-    };
+    let channel_key = format!("table-export:{export_id}");
+    let tx = table_export_channel(&state, &channel_key).await;
 
     let app = state.app.clone();
     let state_clone = state.clone();
@@ -82,9 +98,7 @@ pub async fn start_table_export(
             if matches!(progress.status, ExportStatus::Cancelled) {
                 cancelled_progress.store(true, Ordering::SeqCst);
             }
-            if let Ok(json) = serde_json::to_string(&progress) {
-                let _ = tx.send(json);
-            }
+            send_table_export_progress(&tx, &progress);
         })
         .await;
 
@@ -99,17 +113,21 @@ pub async fn start_table_export(
                 status: ExportStatus::Error,
                 error_message: Some(e),
             };
-            if let Ok(json) = serde_json::to_string(&progress) {
-                let _ = tx.send(json);
-            }
+            send_table_export_progress(&tx, &progress);
         } else if cancelled.load(Ordering::SeqCst) {
             let _ = tokio::fs::remove_file(&req.file_path).await;
             state_clone.export_files.write().await.remove(&req.export_id);
         }
 
         dbx_core::database_export::clear_export_cancelled(&req.export_id).await;
-        tokio::time::sleep(Duration::from_secs(5)).await;
-        state_clone.remove_sse_channel(&req.export_id).await;
+        // A small export may finish before the browser opens its progress stream.
+        tokio::spawn(async move {
+            tokio::time::sleep(Duration::from_secs(30)).await;
+            let mut channels = state_clone.transfer_progress_channels.write().await;
+            if channels.get(&channel_key).is_some_and(|current| Arc::ptr_eq(current, &tx)) {
+                channels.remove(&channel_key);
+            }
+        });
     });
 
     Ok(Json(serde_json::json!({ "exportId": export_id })))
@@ -119,12 +137,8 @@ pub async fn table_export_progress(
     State(state): State<Arc<WebState>>,
     Path(export_id): Path<String>,
 ) -> Result<Sse<impl Stream<Item = Result<axum::response::sse::Event, std::convert::Infallible>>>, AppError> {
-    let tx = {
-        let mut channels = state.sse_channels.write().await;
-        channels.entry(export_id).or_insert_with(|| tokio::sync::broadcast::channel::<String>(256).0).clone()
-    };
-    let rx = tx.subscribe();
-    Ok(crate::sse::sse_from_channel(rx))
+    let channel = table_export_channel(&state, &format!("table-export:{export_id}")).await;
+    Ok(crate::sse::sse_from_transfer_channel(channel))
 }
 
 pub async fn cancel_table_export(
@@ -172,10 +186,52 @@ pub async fn table_export_download(
 mod tests {
     use super::*;
     use axum::body::to_bytes;
+    use axum::response::IntoResponse;
     use dbx_core::connection::AppState;
+    use futures::StreamExt;
 
     use crate::state::WebExportFile;
 
+    async fn subscribe(state: &Arc<WebState>, id: &str) -> axum::body::BodyDataStream {
+        table_export_progress(State(state.clone()), Path(id.to_string()))
+            .await
+            .unwrap_or_else(|error| panic!("{}", error.message))
+            .into_response()
+            .into_body()
+            .into_data_stream()
+    }
+
+    #[tokio::test]
+    async fn table_export_reports_the_same
```

#### Recent Merged Pull Requests:
- **PR #16913** (2026-12-12): docs(import): 说明表数据导入的三个入口 (@dienaso)
- **PR #16906** (closed): fix(connection): preserve saved configurations and database write identity (@efeire)
- **PR #16905** (closed): feat(editor): preserve transactions and drafts across execution and debugging (@efeire)
- **PR #16902** (closed): feat(settings): organize preferences, typography and translated controls (@efeire)
- **PR #16901** (closed): feat(export): preserve export options, paged results and safe downloads (@efeire)
- **PR #16900** (closed): fix(transfer): preserve Xugu table structure during copies (@efeire)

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

## X. layout): 窗口变窄时保持工作区可用（#16570）

**RULE**:
When implementing operations in `apps/desktop/src/App.vue`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in t8y2/dbx. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `70bd50ba`: layout): 窗口变窄时保持工作区可用（#16570）. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `apps/desktop/src/App.vue`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
import { shouldApplyWorkspaceMinimums, workspaceEditorClasses, workspacePanelClasses } from "@/lib/layout/workspaceMinimums";

// Width budget of the workspace row (sidebar | editor | right panels), measured
// from the row itself so padding and window chrome are already excluded. The
// 200/320/240px minimums are the desktop 760px floor, so they stay off in the
// Web build and whenever the visible panels cannot fit them; the row then keeps
// its original shrink layout instead of overflowing (see lib/layout/workspaceMinimums).
const workspaceLayoutRef = ref<HTMLDivElement | null>(null);
const workspaceLayoutWidth = ref(0);
const workspaceColumnGap = ref(0);
const workspaceShortcutWidths = ref<number[]>([]);
let workspaceLayoutResizeObserver: ResizeObserver | undefined;
let workspaceLayoutChildObserver: MutationObserver | undefined;
const workspaceRightPanelCount = computed(() => {
  if (isZenMode.value || isSpecialPageActive.value) return 0;
  // A maximized right panel takes the whole row and hides the editor.
  if (isAiPanelMaximized.value || isHistoryPanelMaximized.value) return 0;
  // The AI panel also exists in detached windows; the SQL panels do not.
  const panels = [show
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `70bd50ba` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
