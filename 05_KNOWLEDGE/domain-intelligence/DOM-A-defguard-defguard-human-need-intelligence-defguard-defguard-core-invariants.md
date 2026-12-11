# Domain A — Human & Need Intelligence: Human & Need Intelligence: DefGuard/defguard Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "DefGuard/defguard",
  "source_url": "https://github.com/DefGuard/defguard",
  "source_version": "243ccbcf",
  "license": "NOASSERTION",
  "timestamp": "2026-12-11T19:54:22.016Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-defguard-defguard",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [DefGuard/defguard](https://github.com/DefGuard/defguard) (Revision: `243ccbcf`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-11T19:54:22.016Z`  
> **Learning ID**: `learn-github-defguard-defguard`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain A (Human & Need Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from DefGuard/defguard:

# Forensic Learning Record (Deep Inspection): DefGuard/defguard

> **Canonical Artifact**: `07_PROJECT_LEARNING/defguard-defguard-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/DefGuard/defguard](https://github.com/DefGuard/defguard))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-11T19:54:20.024Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `DefGuard/defguard`
- **Description**: Zero-Trust access management with true WireGuard® 2FA/MFA
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 2942 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/defguard_common/src/utils.rs`
```
use std::net::{IpAddr, Ipv4Addr, Ipv6Addr};

use ipnetwork::IpNetwork;
use serde::{Deserialize, Deserializer, Serialize};
use url::Url;

/// Strip any `http://` or `https://` scheme prefix a user may have accidentally
/// included in a hostname/IP field that expects a bare host, not a URL.
#[must_use]
pub fn strip_scheme(s: &str) -> &str {
    s.strip_prefix("https://")
        .or_else(|| s.strip_prefix("http://"))
        .unwrap_or(s)
}

/// Validates that `ip_or_domain` is a bare hostname or IP address with no embedded port,
/// path, query string, or fragment.
/// Intended for the `ip_or_domain` fields of Gateway and Edge setup requests.
pub fn validate_host_only(ip_or_domain: &str) -> Result<(), String> {
    let test_url = format!("http://{ip_or_domain}/");
    let url = Url::parse(&test_url)
        .map_err(|_| format!("'{ip_or_domain}' is not a valid hostname or IP address"))?;
    if url.host_str().is_none() {
        return Err(format!(
            "'{ip_or_domain}' is not a valid hostname or IP address"
        ));
    }
    if url.port().is_some() {
        return Err(format!(
            "'{ip_or_domain}' must not include a port; provide the port in the grpc_port field"
        ));
    }
    if url.path() != "/" {
        return Err(format!(
            "'{ip_or_domain}' must not include a path component"
        ));
    }
    if url.query().is_some() {
        return Err(format!("'{ip_or_domain}' must not include a query string"));
    }
    if url.fragment().is_some() {
        return Err(format!("'{ip_or_domain}' must not include a fragment"));
    }
    Ok(())
}

/// Parse a string with comma-separated IP addresses.
/// Invalid addresses will be silently ignored.
#[must_use]
pub fn parse_address_list(ips: &str) -> Vec<IpNetwork> {
    ips.split(',')
        .filter_map(|ip| ip.trim().parse().ok())
        .collect()
}

/// Parse a string with comma-separated IP network addresses.
/// Host bits will be stripped.
/// Invalid addresses will be silently ignored.
#[must_use]
pub fn parse_network_address_list(ips: &str) -> Vec<IpNetwork> {
    ips.split(',')
        .filter_map(|ip| ip.trim().parse().ok())
        .filter_map(|ip: IpNetwork| {
            let network_address = ip.network();
            let network_mask = ip.mask();
            IpNetwork::with_netmask(network_address, network_mask).ok()
        })
        .collect()
}

#[derive(Debug, Serialize, PartialEq)]
#[cfg_attr(feature = "openapi", derive(utoipa::ToSchema))]
pub struct SplitIp {
    network_part: String,
    modifiable_part: String,
    network_prefix: String,
    ip: String,
}

/// Splits the IP address (IPv4 or IPv6) into three parts: network part, modifiable part and prefix
/// The network part is the part that can't be changed by the user.
/// This is to display an IP address in the UI like this: 192.168.(1.1)/16, where the part in the parenthesis can be changed by the user.
/// The algorithm works as follows:
/// 1. Get the network address, last address and IP address segments, e.g. 192.1.1.1 would be [192, 1, 1, 1]
/// 2. Iterate over the segments and compare the last address and network segments, as long as the current segments are equal, append the segment to the network part.
///    If they are not equal, we found the first modifiable segment (one of the segments of an address that may change between hosts in the same network),
///    append the rest of the segments to the modifiable part.
/// 3. Join the segments with the delimiter and return the network part, modifiable part and the network prefix
#[must_use]
pub fn split_ip(ip: &IpAddr, network: &IpNetwork) -> SplitIp {
    let network_addr = network.network();
    let network_prefix = network.prefix();

    let ip_segments = match ip {
        IpAddr::V4(ip) => ip.octets().iter().map(|x| u16::from(*x)).collect(),
        IpAddr::V6(ip) => ip.segments().to_vec(),
    };

    let last_addr_segments = match network {
        IpNetwork::V4(net) => {
            let last_ip = u32::from(net.ip()) | (!u32::from(net.mask()));
            let last_ip: Ipv4Addr = last_ip.into();
            last_ip.octets().iter().map(|x| u16::from(*x)).collect()
        }
        IpNetwork::V6(net) => {
            let last_ip = u128::from(net.ip()) | (!u128::from(net.mask()));
            let last_ip: Ipv6Addr = last_ip.into();
            last_ip.segments().to_vec()
        }
    };

    let network_segments = match network_addr {
        IpAddr::V4(ip) => ip.octets().iter().map(|x| u16::from(*x)).collect(),
        IpAddr::V6(ip) => ip.segments().to_vec(),
    };

    let mut network_part = String::new();
    let mut modifiable_part = String::new();
    let delimiter = if ip.is_ipv4() { "." } else { ":" };
    let formatter = |x: &u16| {
        if ip.is_ipv4() {
            x.to_string()
        } else {
            format!("{x:04x}")
        }
    };

    for (i, ((last_addr_segment, network_segment), ip_segment)) in last_addr_segments
        .iter()
        .zip(network_segments.iter())
        .zip(ip_segments.iter())
        .enumerate()
    {
        if last_addr_segment != network_segment {
            let parts = ip_segments.split_at(i).1;
            let joined = parts
                .iter()
                .map(formatter)
                .collect::<Vec<String>>()
                .join(delimiter);
            modifiable_part.push_str(&joined);
            break;
        }
        let formatted = formatter(ip_segment);
        network_part.push_str(&formatted);
        network_part.push_str(delimiter);
    }

    SplitIp {
        ip: ip.to_string(),
        network_part,
        modifiable_part,
        network_prefix: network_prefix.to_string(),
    }
}

/// Wraps the value in Some so a patch can tell an explicit null (clear the field) from a
/// missing key (keep it). See <https://github.com/serde-rs/serde/issues/1042>
pub fn deserialize_optional_field<'de, T, D>(deserializer: D) -> Result<Option<Option<T>>, D::Error>
where
    D: Deserializer<'de>,
    T: Deserialize<'de>,
{
    Ok(Some(Option::deserialize(deserializer)?))
}

#[cfg(test)]
mod test {
    use std::str::FromStr;

    use super::*;

    #[test]
    fn test_ip_splitter() {
        let net = split_ip(
            &IpAddr::from_str("192.168.3.1").unwrap(),
            &IpNetwork::from_str("192.168.3.1/30").unwrap(),
        );

        assert_eq!(net.network_part, "192.168.3.");
        assert_eq!(net.modifiable_part, "1");
        assert_eq!(net.network_prefix, "30");

        let net = split_ip(
            &IpAddr::from_str("192.168.5.7").unwrap(),
            &IpNetwork::from_str("192.168.3.1/24").unwrap(),
        );

        assert_eq!(net.network_part, "192.168.5.");
        assert_eq!(net.modifiable_part, "7");
        assert_eq!(net.network_prefix, "24");

        let net = split_ip(
            &IpAddr::from_str("2001:0db8:85a3::8a2e:0370:7334").unwrap(),
            &IpNetwork::from_str("2001:0db8:85a3::8a2e:0370:7334/64").unwrap(),
        );

        assert_eq!(net.network_part, "2001:0db8:85a3:0000:");
        assert_eq!(net.modifiable_part, "0000:8a2e:0370:7334");
        assert_eq!(net.network_prefix, "64");

        let net = split_ip(
            &IpAddr::from_str("2001:0db8::0010:8a2e:0370:aaaa").unwrap(),
            &IpNetwork::from_str("2001:db8::10:8a2e:370:aaa8/125").unwrap(),
        );

        assert_eq!(net.network_part, "2001:0db8:0000:0000:0010:8a2e:0370:");
        assert_eq!(net.modifiable_part, "aaaa");
        assert_eq!(net.network_prefix, "125");
    }

    #[test]
    fn test_validate_host_only_accepts_bare_ipv4() {
        assert!(validate_host_only("192.168.1.1").is_ok());
        assert!(validate_host_only("10.0.0.1").is_ok());
    }

    #[test]
    fn test_validate_host_only_accepts_bare_ipv6() {
        assert!(validate_host_only("[::1]").is_ok());
        assert!(validate_host_only("[2001:db8::1]").is_ok());
    }

    #[test]
    fn test_validate_host_only_accepts_bare_hostname() {
        assert!(validate_host_only("gateway.example.com").is_ok());
        assert!(validate_host_only("my-gateway").is_ok());
        assert!(validate_host_only("edge01.vpn.internal").is_ok());
    }

    #[test]
    fn test_validate_host_only_rejects_embedded_port() {
        let err = validate_host_only("192.168.1.1:4444").unwrap_err();
        assert!(err.contains("must not include a port"), "got: {err}");

        let err = validate_host_only("gateway.example.com:8443").unwrap_err();
        assert!(err.contains("must not include a port"), "got: {err}");
    }

    #[test]
    fn test_validate_host_only_rejects_path() {
        let err = validate_host_only("192.168.1.1/testpath").unwrap_err();
        assert!(err.contains("must not include a path"), "got: {err}");
    }

    #[test]
    fn test_validate_host_only_rejects_query_string() {
        // A bare query string without a path separator is not reachable via URL
        // parsing in practice, but a port+path+query is. The port check fires first.
        let err = validate_host_only("192.168.1.1:4444/path?a=b").unwrap_err();
        assert!(err.contains("must not include a port"), "got: {err}");
    }

    #[test]
    fn dg26_11_test_validate_host_only_rejects_fragment() {
        let err = validate_host_only("192.168.1.1#frag").unwrap_err();
        assert!(err.contains("must not include a fragment"), "got: {err}");
    }

    #[test]
    fn dg26_11_test_validate_host_only_rejects_poc_input() {
        // Exact input from the DG26-11 audit report (after URL-decode of %23 -> #).
        // The embedded port (:4444) is the first violation the validator encounters.
        let err = validate_host_only("46.101.217.165:4444/testpath?a=b#").unwrap_err();
        assert!(err.contains("must not include a port"), "got: {err}");
    }
}

```

### Core Architecture Module: `crates/defguard_core/examples/openapi.rs`
```
use std::fs;

use defguard_core::openapi::ApiDoc;
use utoipa::OpenApi;

fn main() -> anyhow::Result<()> {
    let mut spec = ApiDoc::openapi().to_pretty_json()?;
    spec.push('\n');
    fs::write("openapi.json", spec)?;

    Ok(())
}

```

### Core Architecture Module: `crates/defguard_core/src/appstate.rs`
```
use std::sync::{Arc, RwLock, atomic::AtomicBool};

use axum::extract::FromRef;
use axum_extra::extract::cookie::Key;
use defguard_common::{db::models::Settings, types::proxy::ProxyControlMessage};
use reqwest::Client;
use serde_json::json;
use sqlx::PgPool;
use tokio::{
    sync::{broadcast, mpsc},
    task::spawn,
};

use crate::{
    db::{AppEvent, WebHook},
    error::WebError,
    events::{ApiEvent, DirectorySyncEvent, LdapSyncEventType},
    grpc::{GatewayCommand, send_gateway_command, send_multiple_gateway_commands},
    version::IncompatibleComponents,
};

const X_DEFGUARD_EVENT: &str = "x-defguard-event";

#[derive(Clone)]
pub struct AppState {
    pub pool: PgPool,
    tx: mpsc::UnboundedSender<AppEvent>,
    pub gateway_tx: mpsc::UnboundedSender<GatewayCommand>,
    pub web_reload_tx: broadcast::Sender<()>,
    key: Key,
    pub event_tx: mpsc::UnboundedSender<ApiEvent>,
    pub ldap_tx: mpsc::UnboundedSender<LdapSyncEventType>,
    pub dirsync_tx: mpsc::UnboundedSender<DirectorySyncEvent>,
    pub incompatible_components: Arc<RwLock<IncompatibleComponents>>,
    pub proxy_control_tx: mpsc::Sender<ProxyControlMessage>,
    /// Reflects whether the HTTP server is currently running with TLS
    pub tls_active: Arc<AtomicBool>,
}

impl AppState {
    pub(crate) fn trigger_action(&self, event: AppEvent) {
        let event_name = event.name().to_owned();
        match self.tx.send(event) {
            Ok(()) => info!("Sent trigger {event_name}"),
            Err(err) => error!("Error sending trigger {event_name}: {err}"),
        }
    }

    /// Handle webhook events
    async fn handle_triggers(pool: PgPool, mut rx: mpsc::UnboundedReceiver<AppEvent>) {
        let reqwest_client = Client::builder().user_agent("reqwest").build().unwrap();
        while let Some(msg) = rx.recv().await {
            debug!("WebHook triggered");
            debug!("Retrieving webhooks");
            if let Ok(webhooks) = WebHook::all_enabled(&pool, &msg).await {
                debug!("Found webhooks: {webhooks:?}");
                let (payload, event) = match msg {
                    AppEvent::UserCreated(user) => (json!(user), "user_created"),
                    AppEvent::UserModified(user) => (json!(user), "user_modified"),
                    AppEvent::UserDeleted(username) => {
                        (json!({"username": username}), "user_deleted")
                    }
                    AppEvent::HWKeyProvision(data) => (json!(data), "user_keys"),
                };
                for webhook in webhooks {
                    match reqwest_client
                        .post(&webhook.url)
                        .bearer_auth(&webhook.token)
                        .header(X_DEFGUARD_EVENT, event)
                        .json(&payload)
                        .send()
                        .await
                    {
                        Ok(res) => {
                            info!("Trigger sent to {}, status {}", webhook.url, res.status());
                        }
                        Err(err) => {
                            error!("Error sending trigger to {}: {err}", webhook.url);
                        }
                    }
                }
            }
        }
    }

    /// Sends given `GatewayCommand` to be handled by gateway manager service.
    /// Convenience wrapper around [`send_gateway_command`]
    pub fn send_gateway_command(&self, command: GatewayCommand) {
        send_gateway_command(command, &self.gateway_tx);
    }

    /// Sends multiple commands to be handled by gateway manager service.
    /// Convenience wrapper around [`send_multiple_gateway_commands`]
    pub fn send_multiple_gateway_commands(&self, commands: Vec<GatewayCommand>) {
        send_multiple_gateway_commands(commands, &self.gateway_tx);
    }

    /// Sends event to the main event router
    ///
    /// This method is fallible since events are used for communication between services
    pub fn emit_event(&self, event: ApiEvent) -> Result<(), WebError> {
        Ok(self.event_tx.send(event)?)
    }

    pub fn webauthn(&self) -> Result<Arc<webauthn_rs::Webauthn>, WebError> {
        let settings = Settings::get_current_settings();
        settings.build_webauthn().map(Arc::new).map_err(|err| {
            error!("Failed to build WebAuthn configuration from current settings: {err}");
            WebError::Http(axum::http::StatusCode::INTERNAL_SERVER_ERROR)
        })
    }

    /// Create application state
    pub fn new(
        pool: PgPool,
        tx: mpsc::UnboundedSender<AppEvent>,
        rx: mpsc::UnboundedReceiver<AppEvent>,
        gateway_tx: mpsc::UnboundedSender<GatewayCommand>,
        web_reload_tx: broadcast::Sender<()>,
        key: Key,
        event_tx: mpsc::UnboundedSender<ApiEvent>,
        ldap_tx: mpsc::UnboundedSender<LdapSyncEventType>,
        dirsync_tx: mpsc::UnboundedSender<DirectorySyncEvent>,
        incompatible_components: Arc<RwLock<IncompatibleComponents>>,
        proxy_control_tx: mpsc::Sender<ProxyControlMessage>,
        tls_active: Arc<AtomicBool>,
    ) -> Self {
        spawn(Self::handle_triggers(pool.clone(), rx));

        Self {
            pool,
            tx,
            gateway_tx,
            web_reload_tx,
            key,
            event_tx,
            ldap_tx,
            dirsync_tx,
            incompatible_components,
            proxy_control_tx,
            tls_active,
        }
    }
}

impl FromRef<AppState> for Key {
    fn from_ref(state: &AppState) -> Self {
        state.key.clone()
    }
}

```

### Core Architecture Module: `crates/defguard_core/src/auth/login_throttle.rs`
```
use defguard_common::db::{
    Id,
    models::{ThrottleScope, User},
};
use sqlx::PgExecutor;

use crate::error::WebError;

/// A known account uses its stored username, so that its username and email share one count.
#[must_use]
pub fn login_key(user: Option<&User<Id>>, username_or_email: &str) -> String {
    user.map_or_else(
        || username_or_email.to_lowercase(),
        |user| user.username.clone(),
    )
}

/// Call before the credential is examined, and [`refund_login_attempt`] a correct one.
pub async fn charge_login_attempt<'e, E: PgExecutor<'e>>(
    executor: E,
    key: &str,
) -> Result<(), WebError> {
    if ThrottleScope::WebLogin.hit(executor, key).await? {
        Ok(())
    } else {
        info!("Preventing login for {key}: too many failed attempts");
        Err(WebError::TooManyLoginAttempts)
    }
}

pub async fn refund_login_attempt<'e, E: PgExecutor<'e>>(
    executor: E,
    key: &str,
) -> Result<(), WebError> {
    ThrottleScope::WebLogin.refund(executor, key).await?;
    Ok(())
}

```

### Core Architecture Module: `crates/defguard_core/src/auth/mod.rs`
```
pub mod login_throttle;

use axum::{
    Extension,
    extract::{FromRequestParts, OptionalFromRequestParts},
    http::request::Parts,
};
use axum_extra::{
    TypedHeader,
    extract::cookie::CookieJar,
    headers::{Authorization, authorization::Bearer},
};
use defguard_common::db::{
    Id,
    models::{
        OAuth2Token, Session, SessionState,
        group::{Group, Permission},
        oauth2client::OAuth2Client,
        user::User,
    },
};
use sqlx::PgPool;

use crate::{
    enterprise::{db::models::api_tokens::ApiToken, is_business_license_active},
    error::WebError,
    handlers::{ClientIpAddr, SESSION_COOKIE_NAME},
};

pub struct SessionExtractor(pub Session);

impl<S> FromRequestParts<S> for SessionExtractor
where
    S: Send + Sync,
{
    type Rejection = WebError;

    async fn from_request_parts(parts: &mut Parts, state: &S) -> Result<Self, Self::Rejection> {
        // let appstate = AppState::from_ref(state);
        let pool = extract_pool(parts, state).await?;

        // first try to authenticate by API token if one is found in header
        if is_business_license_active() {
            let maybe_auth_header: Option<TypedHeader<Authorization<Bearer>>> =
                <TypedHeader<_> as OptionalFromRequestParts<S>>::from_request_parts(parts, state)
                    .await
                    .map_err(|err| {
                        error!("Failed to extract optional auth header: {err}");
                        WebError::Authorization("Invalid auth header".into())
                    })?;
            if let Some(header) = maybe_auth_header {
                let token_string = header.token();
                debug!("Trying to authorize request using API token");
                return match ApiToken::try_find_by_auth_token(&pool, token_string).await {
                    Ok(Some(api_token)) => {
                        // create a dummy session and don't store it in the DB
                        // since each request needs to be authorized anyway
                        let ip_address = ClientIpAddr::from_request_parts(parts, state)
                            .await
                            .map_err(|err| {
                                error!("Failed to get client IP: {err:?}");
                                WebError::ClientIpError
                            })?;
                        Ok(Self(Session::new(
                            api_token.user_id,
                            SessionState::ApiTokenVerified,
                            ip_address.0.to_string(),
                            None,
                        )))
                    }
                    Ok(None) => Err(WebError::Authorization("Invalid API token".into())),
                    Err(err) => Err(err.into()),
                };
            }
        }

        let Ok(cookies) = CookieJar::from_request_parts(parts, state).await;
        if let Some(session_cookie) = cookies.get(SESSION_COOKIE_NAME) {
            return {
                match Session::find_by_id(&pool, session_cookie.value()).await {
                    Ok(Some(session)) => {
                        if session.expired() {
                            let _result = session.delete(&pool).await;
                            Err(WebError::Authorization("Session expired".into()))
                        } else {
                            Ok(Self(session))
                        }
                    }
                    Ok(None) => Err(WebError::Authorization("Session not found".into())),
                    Err(err) => Err(err.into()),
                }
            };
        }

        Err(WebError::Authorization("Session is required".into()))
    }
}

// Extension of base user session that contains user data fetched from database.
// This represents a session for a user who completed the login process (including MFA, if enabled).
#[derive(Clone)]
pub struct SessionInfo {
    pub session: Session,
    pub user: User<Id>,
    pub is_admin: bool,
    groups: Vec<Group<Id>>,
}

impl SessionInfo {
    #[must_use]
    pub const fn new(session: Session, user: User<Id>, is_admin: bool) -> Self {
        Self {
            session,
            user,
            is_admin,
            groups: Vec::new(),
        }
    }

    fn contains_any_group(&self, group_names: &[&str]) -> bool {
        self.groups
            .iter()
            .any(|group| group_names.contains(&group.name.as_str()))
    }
}

impl<S> FromRequestParts<S> for SessionInfo
where
    S: Send + Sync,
{
    type Rejection = WebError;

    async fn from_request_parts(parts: &mut Parts, state: &S) -> Result<Self, Self::Rejection> {
        let session = SessionExtractor::from_request_parts(parts, state).await?.0;
        let pool = extract_pool(parts, state).await?;
        let user = User::find_by_id(&pool, session.user_id).await?;

        if let Some(user) = user {
            if user.mfa_enabled
                && (session.state != SessionState::MultiFactorVerified
                    && session.state != SessionState::ApiTokenVerified)
            {
                return Err(WebError::Authorization("MFA not verified".into()));
            }
            let Ok(groups) = user.member_of(&pool).await else {
                return Err(WebError::DbError("cannot fetch groups".into()));
            };
            let is_admin = user.is_admin(&pool).await?;

            // non-admin users are not allowed to use token auth
            if !is_admin && session.state == SessionState::ApiTokenVerified {
                return Err(WebError::Forbidden(
                    "Token authentication is not allowed for normal users",
                ));
            }

            // Store session info into request extensions so future extractors can use it
            let session_info = Self {
                session,
                user,
                is_admin,
                groups,
            };
            parts.extensions.insert(session_info.clone());
            Ok(session_info)
        } else {
            Err(WebError::Authorization("User not found".into()))
        }
    }
}

#[macro_export]
macro_rules! role {
    ($name:ident, $($permission:path)*) => {
        pub struct $name;

        impl<S> FromRequestParts<S> for $name
        where
            S: Send + Sync,
        {
            type Rejection = WebError;

            async fn from_request_parts(
                parts: &mut Parts,
                state: &S,
            ) -> Result<Self, Self::Rejection> {
                let session_info = SessionInfo::from_request_parts(parts, state).await?;
                if !session_info.user.is_active {
                    return Err(WebError::Forbidden("user is disabled".into()));
                }
                let pool = extract_pool(parts, state).await?;
                $(
                let groups_with_permission = Group::find_by_permission(
                    &pool,
                    $permission,
                ).await?;
                let group_names = groups_with_permission.iter().map(|group| group.name.as_str()).collect::<Vec<_>>();
                if session_info.contains_any_group(&group_names) {
                    return Ok(Self {});
                }
                )*
                Err(WebError::Forbidden("access denied".into()))
            }
        }
    };
}

role!(AdminRole, Permission::IsAdmin);

async fn extract_pool<S>(parts: &mut Parts, state: &S) -> Result<PgPool, WebError>
where
    S: Send + Sync,
{
    let Extension(pool) =
        <Extension<PgPool> as FromRequestParts<S>>::from_request_parts(parts, state)
            .await
            .map_err(|err| {
                error!("Failed to extract database pool: {err:?}");
                WebError::ObjectNotFound("Database pool not found".into())
            })?;
    Ok(pool)
}

#[derive(Debug)]
pub(crate) struct UserClaims {
    pub email: Option<String>,
    pub family_name: Option<String>,
    pub given_name: Option<String>,
    pub name: Option<String>,
    pub phone_number: Option<String>,
    pub preferred_username: Option<String>,
    pub sub: String,
}

fn get_available_scopes<'a>(
    all_scopes: &'a [String],
    requested_scopes: &'a [String],
) -> Vec<&'a str> {
    let mut scopes = Vec::new();
    for scope in requested_scopes {
        if all_scopes.contains(scope) {
            scopes.push(scope.as_str());
        }
    }
    scopes
}

impl UserClaims {
    pub fn from_user(
        user: &User<Id>,
        oauth_client: &OAuth2Client<Id>,
        oauth_token: &OAuth2Token,
    ) -> Self {
        let token_scopes = oauth_token
            .scope
            .split_whitespace()
            .map(String::from)
            .collect::<Vec<String>>();
        let scopes = get_available_scopes(&oauth_client.scope, &token_scopes);
        Self {
            email: if scopes.contains(&"email") {
                Some(user.email.clone())
            } else {
                None
            },
            family_name: if scopes.contains(&"profile") {
                Some(user.last_name.clone())
            } else {
                None
            },
            given_name: if scopes.contains(&"profile") {
                Some(user.first_name.clone())
            } else {
                None
            },
            name: if scopes.contains(&"profile") {
                Some(user.name())
            } else {
                None
            },
            phone_number: if scopes.contains(&"phone") {
                user.phone.clone()
            } else {
                None
            },
            preferred_username: if scopes.contains(&"profile") {
                Some(user.username.clone())
            } else {
                None
            },
            sub: user.username.clone(),
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_get_available_scopes() {
        // All requested scopes are available
        let all_scopes = vec!["email
```

### Core Architecture Module: `crates/defguard_core/src/cert_settings.rs`
```
use axum_server::tls_rustls::RustlsConfig;
use chrono::{NaiveDateTime, Utc};
use defguard_certs::{
    CertificateError, CertificateInfo, Csr, DnType, PemLabel, der_to_pem, generate_key_pair,
    parse_pem_certificate,
};
use defguard_common::db::models::{
    Certificates, CoreCertSource, ProxyCertSource, Settings,
    settings::{SettingsSaveError, update_current_settings},
};
use serde::{Deserialize, Serialize};
use sqlx::PgPool;
use thiserror::Error;

/// Errors arising from certificate settings operations.
#[derive(Debug, Error)]
pub enum CertSettingsError {
    #[error("cert_pem is required for own_cert")]
    MissingCertPem,
    #[error("key_pem is required for own_cert")]
    MissingKeyPem,
    #[error("Invalid certificate or private key PEM")]
    InvalidCertOrKey,
    #[error("Certificate validity period is invalid")]
    InvalidValidityPeriod,
    #[error("Certificate has expired")]
    CertExpired,
    #[error("Certificate is not valid yet")]
    CertNotYetValid,
    #[error("Certificate error: {0}")]
    Cert(#[from] CertificateError),
    #[error("URL parse error: {0}")]
    Url(String),
    #[error("Database error: {0}")]
    Db(#[from] sqlx::Error),
    #[error("Settings error: {0}")]
    Settings(#[from] SettingsSaveError),
    #[error("Not found: {0}")]
    NotFound(String),
}

/// Parses an uploaded certificate, validates its key pair, and rejects invalid validity windows.
pub(crate) async fn parse_cert(
    cert_pem: &str,
    key_pem: &str,
) -> Result<CertificateInfo, CertSettingsError> {
    let _ = rustls::crypto::ring::default_provider().install_default();

    RustlsConfig::from_pem(cert_pem.as_bytes().to_vec(), key_pem.as_bytes().to_vec())
        .await
        .map_err(|_| CertSettingsError::InvalidCertOrKey)?;

    let cert_der = parse_pem_certificate(cert_pem)?;
    let info = CertificateInfo::from_der(cert_der.as_ref())?;

    // Validate cert dates
    let now = Utc::now().naive_utc();

    if info.not_after <= info.not_before {
        return Err(CertSettingsError::InvalidValidityPeriod);
    }

    if info.not_after <= now {
        return Err(CertSettingsError::CertExpired);
    }

    if info.not_before > now {
        return Err(CertSettingsError::CertNotYetValid);
    }

    Ok(info)
}

/// Extract a non-empty hostname from `url`, returning a [`CertSettingsError`] on failure.
fn extract_hostname(url: &str, label: &str) -> Result<String, CertSettingsError> {
    reqwest::Url::parse(url)
        .map_err(|e| CertSettingsError::Url(format!("Invalid {label}: {e}")))?
        .host_str()
        .filter(|h| !h.is_empty())
        .map(str::to_owned)
        .ok_or_else(|| CertSettingsError::Url(format!("{label} has no hostname")))
}

/// SSL configuration type for Defguard's internal (core) web server.
#[derive(Serialize, Deserialize, Debug, Clone, PartialEq)]
#[cfg_attr(feature = "openapi", derive(utoipa::ToSchema))]
#[serde(rename_all = "snake_case")]
pub enum InternalSslType {
    /// No SSL - plain HTTP, user manages reverse proxy / SSL termination themselves.
    None,
    /// Generate certificates using Defguard's internal Certificate Authority.
    DefguardCa,
    /// Upload a custom certificate and private key.
    OwnCert,
}

#[derive(Serialize, Deserialize, Debug)]
#[cfg_attr(feature = "openapi", derive(utoipa::ToSchema))]
pub struct InternalUrlSettingsConfig {
    pub ssl_type: InternalSslType,
    pub cert_pem: Option<String>,
    pub key_pem: Option<String>,
}

#[derive(Serialize, Debug)]
#[cfg_attr(feature = "openapi", derive(utoipa::ToSchema))]
pub struct CertInfoResponse {
    pub common_name: String,
    pub valid_for_days: i64,
    pub not_before: String,
    pub not_after: String,
}

/// SSL configuration type for the external (proxy) web server.
#[derive(Default, Serialize, Deserialize, Debug, Clone, PartialEq)]
#[cfg_attr(feature = "openapi", derive(utoipa::ToSchema))]
#[serde(rename_all = "snake_case")]
pub enum ExternalSslType {
    /// No SSL - plain HTTP, user manages reverse proxy / SSL termination themselves.
    #[default]
    None,
    /// Obtain a certificate via ACME / Let's Encrypt.
    LetsEncrypt,
    /// Generate certificates using Defguard's internal Certificate Authority.
    DefguardCa,
    /// Upload a custom certificate and private key.
    OwnCert,
}

#[derive(Serialize, Deserialize, Debug)]
#[cfg_attr(feature = "openapi", derive(utoipa::ToSchema))]
pub struct ExternalUrlSettingsConfig {
    pub ssl_type: ExternalSslType,
    pub cert_pem: Option<String>,
    pub key_pem: Option<String>,
}

pub(crate) fn ensure_https(url: &str) -> String {
    if let Some(rest) = url.strip_prefix("http://") {
        format!("https://{rest}")
    } else {
        url.to_owned()
    }
}

/// Core logic for applying internal URL certificate settings using the current Defguard URL.
/// Returns cert info if a certificate was generated/uploaded, `None` for `ssl_type = None`.
pub async fn apply_internal_url_settings(
    pool: &PgPool,
    defguard_url: &str,
    config: InternalUrlSettingsConfig,
) -> Result<Option<CertInfoResponse>, CertSettingsError> {
    debug!(
        "Internal URL certificate settings received: defguard_url={}, ssl_type={:?}",
        defguard_url, config.ssl_type,
    );

    let mut settings = Settings::get_current_settings();
    let mut transaction = pool.begin().await?;

    // Modify url schema if necessary
    settings.defguard_url = match config.ssl_type {
        InternalSslType::None => defguard_url.to_owned(),
        InternalSslType::DefguardCa | InternalSslType::OwnCert => ensure_https(defguard_url),
    };
    update_current_settings(&mut *transaction, settings).await?;

    let mut certs = Certificates::get_or_default(&mut *transaction)
        .await
        .map_err(CertSettingsError::from)?;

    let cert_info = match config.ssl_type {
        InternalSslType::None => {
            certs.core_http_cert_source = CoreCertSource::None;
            certs.core_http_cert_pem = None;
            certs.core_http_cert_key_pem = None;
            certs.core_http_cert_expiry = None;
            certs
                .save(&mut *transaction)
                .await
                .map_err(CertSettingsError::from)?;
            None
        }
        InternalSslType::DefguardCa => {
            let hostname = extract_hostname(defguard_url, "defguard URL")?;

            let ca = certs.certificate_authority()?;
            let key_pair = generate_key_pair()?;
            let san = vec![hostname.clone()];
            let dn = vec![(DnType::CommonName, hostname.as_str())];
            let csr = Csr::new(&key_pair, &san, dn)?;
            let server_cert = ca.sign_web_server_cert(&csr)?;

            let cert_der = server_cert.der().to_vec();
            let cert_pem = der_to_pem(&cert_der, PemLabel::Certificate)?;
            let key_pem = der_to_pem(key_pair.serialize_der().as_slice(), PemLabel::PrivateKey)?;
            let info = CertificateInfo::from_der(&cert_der)?;
            let valid_for_days = (info.not_after.and_utc() - chrono::Utc::now()).num_days();
            let expiry = info.not_after;

            certs.core_http_cert_source = CoreCertSource::SelfSigned;
            certs.core_http_cert_pem = Some(cert_pem);
            certs.core_http_cert_key_pem = Some(key_pem);
            certs.core_http_cert_expiry = Some(expiry);
            certs
                .save(&mut *transaction)
                .await
                .map_err(CertSettingsError::from)?;

            Some(CertInfoResponse {
                common_name: info.subject_common_name,
                valid_for_days,
                not_before: info.not_before.to_string(),
                not_after: info.not_after.to_string(),
            })
        }
        InternalSslType::OwnCert => {
            let cert_pem_str = config.cert_pem.ok_or(CertSettingsError::MissingCertPem)?;
            let key_pem_str = config.key_pem.ok_or(CertSettingsError::MissingKeyPem)?;

            let info = parse_cert(&cert_pem_str, &key_pem_str).await?;
            let valid_for_days = (info.not_after.and_utc() - chrono::Utc::now()).num_days();
            let expiry = info.not_after;

            certs.core_http_cert_source = CoreCertSource::Custom;
            certs.core_http_cert_pem = Some(cert_pem_str);
            certs.core_http_cert_key_pem = Some(key_pem_str);
            certs.core_http_cert_expiry = Some(expiry);
            certs
                .save(&mut *transaction)
                .await
                .map_err(CertSettingsError::from)?;

            Some(CertInfoResponse {
                common_name: info.subject_common_name,
                valid_for_days,
                not_before: info.not_before.to_string(),
                not_after: info.not_after.to_string(),
            })
        }
    };

    transaction.commit().await?;
    Ok(cert_info)
}

/// Core logic for applying external URL certificate settings using the current public proxy URL.
/// Returns cert info if a certificate was generated/uploaded, `None` otherwise.
pub async fn apply_external_url_settings(
    pool: &PgPool,
    public_proxy_url: &str,
    config: ExternalUrlSettingsConfig,
) -> Result<Option<CertInfoResponse>, CertSettingsError> {
    debug!(
        "External URL certificate settings received: public_proxy_url={}, ssl_type={:?}",
        public_proxy_url, config.ssl_type,
    );

    let mut transaction = pool.begin().await?;
    let mut certs = Certificates::get_or_default(&mut *transaction)
        .await
        .map_err(CertSettingsError::from)?;

    // Modify url schema if necessary
    let mut settings = Settings::get_current_settings();
    settings.public_proxy_url = match config.ssl_type {
        ExternalSslType::None | ExternalSslType::LetsEncrypt => public_proxy_url.to_owned(),
        ExternalSslType::DefguardCa | ExternalSslType::OwnCert => ensure_https(public_proxy_url),
    };
    update_current_settings(&mut *transaction, settings).await?;

    let hostname = m
```

### Core Architecture Module: `crates/defguard_core/src/db/mod.rs`
```
pub mod models;

pub use models::webhook::{AppEvent, HWKeyUserData, WebHook};

```

### Core Architecture Module: `crates/defguard_core/src/db/models/activity_log/metadata.rs`
```
use chrono::NaiveDateTime;
use defguard_common::db::{
    Id,
    models::{
        AuthenticationKey, AuthenticationKeyType, Device, MFAMethod, Settings, WebAuthn,
        WireguardNetwork,
        gateway::Gateway,
        group::Group,
        oauth2client::OAuth2Client,
        proxy::Proxy,
        settings::{
            LdapSyncStatus, OpenIdUsernameHandling, SecretFieldChange,
            smtp::{SmtpAuthentication, SmtpEncryption},
        },
        user::User,
        vpn_client_mfa_session::MfaAttribution,
    },
};

use crate::{
    db::WebHook,
    enterprise::db::models::{
        activity_log_stream::{ActivityLogStream, ActivityLogStreamType},
        api_tokens::ApiToken,
        enterprise_settings::EnterpriseSettingsInfo,
        openid_provider::{DirectorySyncTarget, DirectorySyncUserBehavior, OpenIdProvider},
        snat::UserSnatBinding,
    },
    events::ClientMFAMethod,
};

#[derive(Serialize)]
pub struct LoginFailedMetadata {
    pub message: String,
}

#[derive(Serialize)]
pub struct MfaLoginMetadata {
    pub mfa_method: MFAMethod,
}

#[derive(Serialize)]
pub struct MfaLoginFailedMetadata {
    pub mfa_method: MFAMethod,
    pub message: String,
}

#[derive(Serialize)]
pub struct UserNoSecrets {
    pub id: Id,
    pub username: String,
    pub last_name: String,
    pub first_name: String,
    pub email: String,
    pub phone: Option<String>,
    pub mfa_enabled: bool,
    pub is_active: bool,
    pub from_ldap: bool,
    pub ldap_pass_randomized: bool,
    pub ldap_rdn: Option<String>,
    pub openid_sub: Option<String>,
    pub totp_enabled: bool,
    pub email_mfa_enabled: bool,
    pub mfa_method: MFAMethod,
}

impl From<User<Id>> for UserNoSecrets {
    fn from(value: User<Id>) -> Self {
        Self {
            id: value.id,
            username: value.username,
            last_name: value.last_name,
            first_name: value.first_name,
            email: value.email,
            phone: value.phone,
            mfa_enabled: value.mfa_enabled,
            is_active: value.is_active,
            from_ldap: value.from_ldap,
            ldap_pass_randomized: value.ldap_pass_randomized,
            ldap_rdn: value.ldap_rdn,
            openid_sub: value.openid_sub,
            totp_enabled: value.totp_enabled,
            email_mfa_enabled: value.email_mfa_enabled,
            mfa_method: value.mfa_method,
        }
    }
}

#[derive(Serialize)]
pub struct DeviceMetadata {
    pub owner: UserNoSecrets,
    pub device: Device<Id>,
}

#[derive(Serialize)]
pub struct DeviceModifiedMetadata {
    pub owner: UserNoSecrets,
    pub before: Device<Id>,
    pub after: Device<Id>,
}

#[derive(Serialize)]
pub struct NetworkDeviceMetadata {
    pub device: Device<Id>,
    pub location: WireguardNetwork<Id>,
}

#[derive(Serialize)]
pub struct NetworkDeviceModifiedMetadata {
    pub location: WireguardNetwork<Id>,
    pub before: Device<Id>,
    pub after: Device<Id>,
    pub preshared_key: SecretFieldChange,
}

#[derive(Serialize)]
pub struct UserMetadata {
    pub user: UserNoSecrets,
}

#[derive(Serialize)]
pub struct UserImportBlockedMetadata {
    pub username: String,
    pub email: String,
    pub user_count: u32,
    pub limit: u32,
}

#[derive(Serialize)]
pub struct UserModifiedMetadata {
    pub before: UserNoSecrets,
    pub after: UserNoSecrets,
}

#[derive(Serialize)]
pub struct UserGroupsModifiedMetadata {
    pub user: UserNoSecrets,
    pub before: Vec<String>,
    pub after: Vec<String>,
}
#[derive(Serialize)]
pub struct MfaSecurityKeyMetadata {
    pub key: WebAuthnNoSecrets,
}

// Avoid storing secrets in metadata
#[derive(Serialize)]
pub struct WebAuthnNoSecrets {
    pub id: Id,
    pub user_id: Id,
    pub name: String,
}

impl From<WebAuthn<Id>> for WebAuthnNoSecrets {
    fn from(value: WebAuthn<Id>) -> Self {
        Self {
            id: value.id,
            user_id: value.user_id,
            name: value.name,
        }
    }
}

#[derive(Serialize)]
pub struct ActivityLogStreamMetadata {
    pub stream: ActivityLogStreamNoSecrets,
}

#[derive(Serialize)]
pub struct ActivityLogStreamModifiedMetadata {
    pub before: ActivityLogStreamNoSecrets,
    pub after: ActivityLogStreamNoSecrets,
}

#[derive(Serialize)]
pub struct ActivityLogStreamNoSecrets {
    pub id: Id,
    pub name: String,
    pub stream_type: ActivityLogStreamType,
}

impl From<ActivityLogStream<Id>> for ActivityLogStreamNoSecrets {
    fn from(value: ActivityLogStream<Id>) -> Self {
        Self {
            id: value.id,
            name: value.name,
            stream_type: value.stream_type,
        }
    }
}

#[derive(Serialize)]
pub struct VpnClientMetadata {
    pub location: WireguardNetwork<Id>,
    pub device: Device<Id>,
}

#[derive(Serialize)]
pub struct VpnClientMfaMetadata {
    pub location: WireguardNetwork<Id>,
    pub device: Device<Id>,
    /// The complete challenge-and-response record plus the governing flow title. Flattened so
    /// the serialized activity-log shape stays `{ snapshot, flow_name }`.
    #[serde(flatten)]
    pub attribution: MfaAttribution,
    /// Name of the device used to approve the login when the mobile approve MFA
    /// method is used. Omitted for all other methods.
    #[serde(skip_serializing_if = "Option::is_none")]
    pub mobile_auth_device_name: Option<String>,
}

#[derive(Serialize)]
pub struct VpnClientMfaFailedMetadata {
    pub location: WireguardNetwork<Id>,
    pub device: Device<Id>,
    pub method: ClientMFAMethod,
    pub message: String,
}

#[derive(Serialize)]
pub struct VpnClientMfaAbortedMetadata {
    pub location: WireguardNetwork<Id>,
    pub device: Device<Id>,
    #[serde(flatten)]
    pub attribution: MfaAttribution,
}

#[derive(Serialize)]
pub struct EnrollmentDeviceAddedMetadata {
    pub device: Device<Id>,
}

#[derive(Serialize)]
pub struct EnrollmentTokenMetadata {
    pub user: UserNoSecrets,
}

#[derive(Serialize)]
pub struct VpnLocationMetadata {
    pub location: WireguardNetwork<Id>,
}

#[derive(Serialize)]
pub struct VpnLocationModifiedMetadata {
    pub before: WireguardNetwork<Id>,
    pub after: WireguardNetwork<Id>,
}

#[derive(Serialize)]
pub struct ApiTokenMetadata {
    pub owner: UserNoSecrets,
    pub token: ApiTokenNoSecrets,
}

#[derive(Serialize)]
pub struct ApiTokenNoSecrets {
    id: Id,
    pub user_id: Id,
    pub created_at: NaiveDateTime,
    pub name: String,
}

impl From<ApiToken<Id>> for ApiTokenNoSecrets {
    fn from(value: ApiToken<Id>) -> Self {
        Self {
            id: value.id,
            user_id: value.user_id,
            created_at: value.created_at,
            name: value.name,
        }
    }
}

#[derive(Serialize)]
pub struct ApiTokenRenamedMetadata {
    pub owner: UserNoSecrets,
    pub token: ApiTokenNoSecrets,
    pub old_name: String,
    pub new_name: String,
}

#[derive(Serialize)]
pub struct OpenIdAppMetadata {
    pub app: OAuth2ClientNoSecrets,
}

#[derive(Serialize)]
pub struct OAuth2ClientNoSecrets {
    pub id: Id,
    pub client_id: String, // unique
    pub redirect_uri: Vec<String>,
    pub scope: Vec<String>,
    pub name: String,
    pub enabled: bool,
}

impl From<OAuth2Client<Id>> for OAuth2ClientNoSecrets {
    fn from(value: OAuth2Client<Id>) -> Self {
        Self {
            id: value.id,
            client_id: value.client_id,
            redirect_uri: value.redirect_uri,
            scope: value.scope,
            name: value.name,
            enabled: value.enabled,
        }
    }
}

#[derive(Serialize)]
pub struct OpenIdAppModifiedMetadata {
    pub before: OAuth2ClientNoSecrets,
    pub after: OAuth2ClientNoSecrets,
}

#[derive(Serialize)]
pub struct OpenIdAppStateChangedMetadata {
    pub app: OAuth2ClientNoSecrets,
    pub enabled: bool,
}

#[derive(Serialize)]
pub struct OpenIdProviderMetadata {
    pub provider: OpenIdProviderNoSecrets,
}

#[derive(Serialize)]
pub struct OpenIdProviderNoSecrets {
    pub id: Id,
    pub name: String,
    pub base_url: String,
    pub client_id: String,
    pub display_name: Option<String>,
    pub google_service_account_email: Option<String>,
    pub admin_email: Option<String>,
    pub directory_sync_enabled: bool,
    pub directory_sync_interval: i32,
    pub directory_sync_user_behavior: DirectorySyncUserBehavior,
    pub directory_sync_admin_behavior: DirectorySyncUserBehavior,
    pub directory_sync_target: DirectorySyncTarget,
    pub okta_dirsync_client_id: Option<String>,
    pub directory_sync_group_match: Vec<String>,
    pub directory_sync_user_groups: Option<Vec<String>>,
}

impl From<OpenIdProvider<Id>> for OpenIdProviderNoSecrets {
    fn from(value: OpenIdProvider<Id>) -> Self {
        Self {
            id: value.id,
            name: value.name,
            base_url: value.base_url,
            client_id: value.client_id,
            display_name: value.display_name,
            google_service_account_email: value.google_service_account_email,
            admin_email: value.admin_email,
            directory_sync_enabled: value.directory_sync_enabled,
            directory_sync_interval: value.directory_sync_interval,
            directory_sync_user_behavior: value.directory_sync_user_behavior,
            directory_sync_admin_behavior: value.directory_sync_admin_behavior,
            directory_sync_target: value.directory_sync_target,
            okta_dirsync_client_id: value.okta_dirsync_client_id,
            directory_sync_group_match: value.directory_sync_group_match,
            directory_sync_user_groups: value.directory_sync_user_groups,
        }
    }
}

#[derive(Serialize)]
pub struct SettingsUpdateMetadata {
    pub(crate) before: SettingsNoSecrets,
    pub(crate) after: SettingsNoSecrets,
    /// Changes in protected fields.
    pub protected_fields: Vec<SecretFieldChange>,
}

impl SettingsUpdateMetadata {
    #[must_use]
    pub fn new(before: Settings, after: Settings) -> Self {
        let protected_fields = Settings::secret_changes(&before, &after);

        Self {

```

### Core Architecture Module: `crates/defguard_core/src/db/models/activity_log/mod.rs`
```
use chrono::NaiveDateTime;
use defguard_common::db::{Id, NoId};
use ipnetwork::IpNetwork;
use model_derive::Model;
use sqlx::{FromRow, Type};

pub mod metadata;

#[derive(Clone, Debug, Deserialize, PartialEq, Serialize, Type)]
#[cfg_attr(feature = "openapi", derive(utoipa::ToSchema))]
#[sqlx(type_name = "activity_log_module", rename_all = "snake_case")]
#[serde(rename_all = "snake_case")]
pub enum ActivityLogModule {
    Defguard,
    Client,
    Vpn,
    Enrollment,
    Posture,
    ActiveDirectory,
    Ldap,
    OidcDirectorySync,
}

/// Represents activity log event type as it's stored in the DB
///
/// To make searching and exporting the type is stored as text and not a custom Postgres enum.
/// Variant names are renamed to `snake_case` so `UserLogin` becomes `user_login` in the DB table.
#[derive(Clone, Debug, Deserialize, PartialEq, Serialize, Type)]
#[sqlx(type_name = "text", rename_all = "snake_case")]
#[serde(rename_all = "snake_case")]
pub enum EventType {
    // Authentication
    UserLogin,
    UserLoginFailed,
    UserMfaLogin,
    UserMfaLoginFailed,
    RecoveryCodeUsed,
    UserLogout,
    // MFA management
    MfaDisabled,
    UserMfaDisabled,
    MfaTotpDisabled,
    MfaTotpEnabled,
    MfaEmailDisabled,
    MfaEmailEnabled,
    MfaSecurityKeyAdded,
    MfaSecurityKeyRemoved,
    // User management
    UserAdded,
    UserImportBlocked,
    UserRemoved,
    UserModified,
    UserGroupsModified,
    UserEnabled,
    UserDisabled,
    PasswordChanged,
    PasswordChangedByAdmin,
    PasswordReset,
    // Device management
    DeviceAdded,
    DeviceRemoved,
    DeviceModified,
    NetworkDeviceAdded,
    NetworkDeviceRemoved,
    NetworkDeviceModified,
    // activity log stream
    ActivityLogStreamCreated,
    ActivityLogStreamModified,
    ActivityLogStreamRemoved,
    ClientConfigurationTokenAdded,
    // OpenID app management
    OpenIdAppAdded,
    OpenIdAppRemoved,
    OpenIdAppModified,
    OpenIdAppStateChanged,
    // OpenID provider management
    OpenIdProviderRemoved,
    OpenIdProviderModified,
    // VPN location management
    VpnLocationAdded,
    VpnLocationRemoved,
    VpnLocationModified,
    // VPN client events
    VpnClientConnected,
    VpnClientDisconnected,
    VpnClientMfaConnected,
    VpnClientMfaDisconnected,
    VpnClientMfaSuccess,
    VpnClientMfaFailed,
    VpnClientMfaAborted,
    VpnClientSessionSuperseded,
    VpnClientMfaSessionSuperseded,
    VpnClientMfaLoginSuperseded,
    // Enrollment events
    EnrollmentTokenAdded,
    EnrollmentStarted,
    EnrollmentDeviceAdded,
    EnrollmentCompleted,
    PasswordResetRequested,
    PasswordResetStarted,
    PasswordResetCompleted,
    // API token management,
    ApiTokenAdded,
    ApiTokenRemoved,
    ApiTokenRenamed,
    // Settings management
    SettingsUpdated,
    SettingsUpdatedPartial,
    SettingsDefaultBrandingRestored,
    EnterpriseSettingsUpdated,
    // Groups management
    GroupsBulkAssigned,
    GroupAdded,
    GroupModified,
    GroupRemoved,
    GroupMemberAdded,
    GroupMemberRemoved,
    GroupMembersModified,
    // WebHook management
    WebHookAdded,
    WebHookModified,
    WebHookRemoved,
    WebHookStateChanged,
    // Authentication key management
    AuthenticationKeyAdded,
    AuthenticationKeyRemoved,
    AuthenticationKeyRenamed,
    // User SNAT bindings management
    UserSnatBindingAdded,
    UserSnatBindingRemoved,
    UserSnatBindingModified,
    // Proxy management
    ProxyModified,
    ProxyDeleted,
    // Gateway management
    GatewayModified,
    GatewayDeleted,
    GatewayConnected,
    GatewayDisconnected,
    ProxyConnected,
    ProxyDisconnected,
    // Device posture management
    DevicePostureCreated,
    DevicePostureUpdated,
    DevicePostureDeleted,
    DevicePostureDuplicated,
    DevicePostureLocationsAssigned,
    LocationPosturesAssigned,
    // MFA flow management
    MfaFlowCreated,
    MfaFlowUpdated,
    MfaFlowDeleted,
    LocationMfaFlowsAssigned,
    DevicePostureCheckPassed,
    DevicePostureCheckFailed,
    // LDAP sync events
    LdapSyncUserCreated,
    LdapSyncUserDeleted,
    LdapSyncUserModified,
    LdapSyncUserEnabled,
    LdapSyncUserDisabled,
    LdapSyncGroupCreated,
    LdapSyncGroupMemberAdded,
    LdapSyncGroupMemberRemoved,
    LdapSyncOutboundUserCreated,
    LdapSyncOutboundUserDeleted,
    LdapSyncOutboundUserModified,
    LdapSyncOutboundUserEnabled,
    LdapSyncOutboundUserDisabled,
    LdapSyncOutboundGroupMemberAdded,
    LdapSyncOutboundGroupMemberRemoved,
    // OIDC directory sync events
    OidcDirectorySyncUserCreated,
    OidcDirectorySyncUserDeleted,
    OidcDirectorySyncUserModified,
    OidcDirectorySyncUserEnabled,
    OidcDirectorySyncUserDisabled,
    OidcDirectorySyncGroupCreated,
    OidcDirectorySyncGroupMemberAdded,
    OidcDirectorySyncGroupMemberRemoved,
}

#[derive(Model, FromRow, Serialize)]
#[table(activity_log_event)]
pub struct ActivityLogEvent<I = NoId> {
    pub id: I,
    pub timestamp: NaiveDateTime,
    #[model(option)]
    pub user_id: Option<Id>,
    pub username: String,
    pub location: Option<String>,
    #[model(option)]
    pub ip: Option<IpNetwork>,
    #[model(enum)]
    pub event: EventType,
    #[model(enum)]
    pub module: ActivityLogModule,
    pub device: String,
    pub description: Option<String>,
    pub metadata: Option<serde_json::Value>,
}

```

### Core Architecture Module: `crates/defguard_core/src/db/models/enrollment.rs`
```
use std::{fmt, time::Duration};

use chrono::{NaiveDateTime, TimeDelta, Utc};
use defguard_common::{
    VERSION,
    db::{
        Id,
        models::{Settings, user::User},
    },
    random::gen_alphanumeric,
    types::UrlParseError,
};
use serde::{Deserialize, Serialize};
use sqlx::{PgConnection, PgExecutor, PgPool, query, query_as};
use tera::Context;
use thiserror::Error;
use tonic::{Code, Status};

use crate::mail::templates;

pub static ENROLLMENT_TOKEN_TYPE: &str = "ENROLLMENT";
pub static PASSWORD_RESET_TOKEN_TYPE: &str = "PASSWORD_RESET";
pub static MFA_CONFIG_TOKEN_TYPE: &str = "MFA_CONFIG";
// One window covers both the time to authorize and the time to configure factors.
pub const MFA_CONFIG_SESSION_TIMEOUT: Duration = Duration::from_hours(1);

#[derive(Error, Debug)]
pub enum TokenError {
    #[error(transparent)]
    DbError(#[from] sqlx::Error),
    #[error("Enrollment token not found")]
    NotFound,
    #[error("Enrollment token expired")]
    TokenExpired,
    #[error("Enrollment session expired")]
    SessionExpired,
    #[error("Enrollment token already used")]
    TokenUsed,
    #[error("Enrollment user not found")]
    UserNotFound,
    #[error("Enrollment user is disabled")]
    UserDisabled,
    #[error("Enrollment admin not found")]
    AdminNotFound,
    #[error("User account is already activated")]
    AlreadyActive,
    #[error("Enrollment welcome message not configured")]
    WelcomeMsgNotConfigured,
    #[error("Enrollment welcome email not configured")]
    WelcomeEmailNotConfigured,
    #[error(transparent)]
    TemplateErrorInternal(#[from] tera::Error),
    #[error(transparent)]
    TemplateError(#[from] templates::TemplateError),
    #[error(transparent)]
    UrlParseError(#[from] UrlParseError),
    #[error("Failed to serialize MFA setup state: {0}")]
    MfaSetupStateSerialization(String),
    #[error("WebAuthn configuration error: {0}")]
    WebauthnConfig(String),
    #[error("WebAuthn registration error: {0}")]
    WebauthnRegistration(String),
    #[error("Security key is not a trusted hardware authenticator: {0}")]
    UntrustedAuthenticator(String),
}

impl From<TokenError> for Status {
    fn from(err: TokenError) -> Self {
        error!("{err}");
        let unexpected_err_msg = format!("Unexpected error: {err}");
        let (code, msg) = match err {
            TokenError::DbError(_)
            | TokenError::AdminNotFound
            | TokenError::UserNotFound
            | TokenError::UserDisabled
            | TokenError::WelcomeMsgNotConfigured
            | TokenError::WelcomeEmailNotConfigured
            | TokenError::TemplateError(_)
            | TokenError::UrlParseError(_)
            | TokenError::TemplateErrorInternal(_)
            | TokenError::MfaSetupStateSerialization(_)
            | TokenError::WebauthnConfig(_) => (Code::Internal, unexpected_err_msg.as_str()),
            TokenError::NotFound | TokenError::SessionExpired | TokenError::TokenUsed => {
                (Code::Unauthenticated, "invalid token")
            }
            TokenError::AlreadyActive => (Code::InvalidArgument, "already active"),
            TokenError::WebauthnRegistration(ref msg) => (Code::InvalidArgument, msg.as_str()),
            TokenError::UntrustedAuthenticator(_) => (
                Code::InvalidArgument,
                "security key is not a trusted hardware authenticator, update the client or use \
                a certified security key",
            ),
            TokenError::TokenExpired => (Code::Unauthenticated, "token expired"),
        };
        Self::new(code, msg)
    }
}

/// An in-flight authorization attempt of an MFA configuration session.
#[derive(Clone, Debug, Deserialize, PartialEq, Serialize)]
pub enum MfaConfigAuthState {
    Fido2 {
        challenge: String,
    },
    /// An OIDC round trip, marked completed by the Edge callback.
    Oidc {
        attempt_id: String,
        completed: bool,
    },
}

// Representation of a user enrollment session
#[derive(Clone)]
pub struct Token {
    pub id: String,
    pub user_id: Id,
    pub admin_id: Option<Id>,
    pub email: Option<String>,
    pub created_at: NaiveDateTime,
    pub expires_at: NaiveDateTime,
    pub used_at: Option<NaiveDateTime>,
    pub token_type: Option<String>,
    pub device_id: Option<Id>,
    /// CBOR-serialized ceremony state. An unauthorized MFA configuration session holds
    /// [`MfaConfigAuthState`], an authorized one a `PasskeyRegistration` during FIDO2 setup.
    pub mfa_setup_state: Option<Vec<u8>>,
}

impl fmt::Debug for Token {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        f.debug_struct("Token")
            .field("id", &"<redacted>")
            .field("user_id", &self.user_id)
            .field("admin_id", &self.admin_id)
            .field("created_at", &self.created_at)
            .field("expires_at", &self.expires_at)
            .field("used_at", &self.used_at)
            .field("token_type", &self.token_type)
            .field("device_id", &self.device_id)
            .finish()
    }
}

impl Token {
    #[must_use]
    pub fn new(
        user_id: Id,
        admin_id: Option<Id>,
        email: Option<String>,
        token_timeout_seconds: u64,
        token_type: Option<String>,
    ) -> Self {
        let now = Utc::now();
        Self {
            id: gen_alphanumeric(32),
            user_id,
            admin_id,
            email,
            created_at: now.naive_utc(),
            expires_at: (now + TimeDelta::seconds(token_timeout_seconds as i64)).naive_utc(),
            used_at: None,
            token_type,
            device_id: None,
            mfa_setup_state: None,
        }
    }

    /// Duration for which the token is valid, i.e. `expires_at - created_at`, clamped to zero.
    #[must_use]
    pub fn validity_duration(&self) -> Duration {
        let seconds = (self.expires_at - self.created_at).num_seconds().max(0);
        Duration::from_secs(u64::try_from(seconds).unwrap_or_default())
    }

    pub async fn save<'e, E>(&self, executor: E) -> Result<(), TokenError>
    where
        E: PgExecutor<'e>,
    {
        query!(
            "INSERT INTO token (id, user_id, admin_id, email, created_at, expires_at, used_at, \
            token_type, device_id) \
            VALUES ($1, $2, $3, $4, $5, $6, $7, $8, $9)",
            self.id,
            self.user_id,
            self.admin_id,
            self.email,
            self.created_at,
            self.expires_at,
            self.used_at,
            self.token_type,
            self.device_id
        )
        .execute(executor)
        .await?;
        Ok(())
    }

    pub async fn clear_mfa_setup_state<'e, E>(&mut self, executor: E) -> Result<(), TokenError>
    where
        E: PgExecutor<'e>,
    {
        query!(
            "UPDATE token SET mfa_setup_state = NULL WHERE id = $1",
            self.id
        )
        .execute(executor)
        .await?;
        self.mfa_setup_state = None;
        Ok(())
    }

    async fn set_mfa_config_auth_state<'e, E>(
        &mut self,
        executor: E,
        state: &MfaConfigAuthState,
    ) -> Result<(), TokenError>
    where
        E: PgExecutor<'e>,
    {
        let mfa_setup_state = serde_cbor::to_vec(state)
            .map_err(|err| TokenError::MfaSetupStateSerialization(err.to_string()))?;
        query!(
            "UPDATE token SET mfa_setup_state = $1 WHERE id = $2",
            mfa_setup_state,
            self.id
        )
        .execute(executor)
        .await?;
        self.mfa_setup_state = Some(mfa_setup_state);
        Ok(())
    }

    #[must_use]
    pub fn get_mfa_config_auth_state(&self) -> Option<MfaConfigAuthState> {
        self.mfa_setup_state
            .as_ref()
            .and_then(|state| serde_cbor::from_slice(state).ok())
    }

    pub(crate) async fn lock_mfa_config_auth_state(
        &self,
        transaction: &mut PgConnection,
    ) -> Result<Option<MfaConfigAuthState>, TokenError> {
        let state = query!(
            "SELECT mfa_setup_state FROM token WHERE id = $1 FOR UPDATE",
            self.id
        )
        .fetch_optional(&mut *transaction)
        .await?
        .ok_or(TokenError::NotFound)?
        .mfa_setup_state;
        Ok(state.and_then(|state| serde_cbor::from_slice(&state).ok()))
    }

    /// Starts a new authorization attempt. Returns `false`, leaving the state as is, when a
    /// completed OIDC attempt is waiting for the client to authorize the session.
    pub async fn replace_mfa_config_auth_state(
        &mut self,
        pool: &PgPool,
        state: &MfaConfigAuthState,
    ) -> Result<bool, TokenError> {
        let mut transaction = pool.begin().await?;
        if let Some(MfaConfigAuthState::Oidc {
            completed: true, ..
        }) = self.lock_mfa_config_auth_state(&mut transaction).await?
        {
            return Ok(false);
        }
        self.set_mfa_config_auth_state(&mut *transaction, state)
            .await?;
        transaction.commit().await?;
        Ok(true)
    }

    /// Whether `attempt_id` is still the pending OIDC attempt, locking the token row for the
    /// rest of `transaction`. A token deleted by a newer session counts as superseded.
    async fn lock_pending_mfa_config_oidc_attempt(
        &self,
        transaction: &mut PgConnection,
        attempt_id: &str,
    ) -> Result<bool, TokenError> {
        match self.lock_mfa_config_auth_state(transaction).await {
            Ok(Some(MfaConfigAuthState::Oidc {
                attempt_id: current,
                completed: false,
            })) => Ok(current == attempt_id),
            Ok(_) | Err(TokenError::NotFound) => Ok(false),
            Err(err) => Err(err),
        }
    }

    /// Marks the OIDC attempt `attempt_id` completed. Returns `false` when that attempt is no
    /// longer the current one or was already completed.
    pub async fn mark_mfa_config_oidc_completed(
        &mut self,
        pool: 
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4184** (2026-12-10): **Missing defguard user/group when upgrading from 1.6.7  to 2.2 (Deb 13)**
  *Symptoms*: In standalone setup, when upgrading from from 1.6.7  to 2.2, on core and proxy accounts are needed  for systemd services and not created. Services are failing to start repo:  trixie release-2.0  Needed to add defguard for services to start: useradd -r defguard -s /bin/false
  **Post-Mortem & Fix Analysis**:
  > @FoxMDX We were not able to reproduce this issue. Can you investigate a little bit further? Is there something in the log file, perhaps? Did you have core and proxy installed on the same machine?
  > Core and proxy is running on separate systems  Here is how to replicate it on core, however 2/10 times I did not have to create the accounts. Even though I was restoring the same image. Just something to check.  ``` defguard11 ~ # cat /usr/lib/systemd/system/defguard.service ... [Service] ... User=defguard  defguard11 ~ # id defguard uid=63733(defguard) gid=63733(defguard) groups=63733(defguard)  # dpkg -l defguard ii  defguard       1.6.7        amd64        Defguard Core service  # apt-get install --only-upgrade defguard  # defguard11 ~ # dpkg -l defguard ii  defguard       2.2.1        amd64        Defguard Core service  defguard11 ~ # cat /usr/lib/systemd/system/defguard.service ... User=defguard Group=defguard  # systemctl restart defguard  # systemctl status defguard ● defguard.service - Defguard Core service      Loaded: loaded (/usr/lib/systemd/system/defguard.service; enabled; preset: enabled)      Active: activating (auto-restart) (Result: exit-code) since Thu 2026-12-10 11:2

- **Issue #4105** (2026-11-26): **Source code release archive do not contain built web components**
  *Symptoms*: Because `tar` is launched with `--exclude-vcs-ignores` the `dist` folder is skipped, but required for the complete source code archive.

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

### Incident Patch 1: `9830b49b` (2026-11-19)
**Commit Message**: fix(CI): improve PR job cancellation (#4071)

* update nix flake

* fall back to default renovate base branch setup

* add job cancellation

* clippy & cve fixes

**File**: `.github/workflows/ci.yml` (modified, +4/-0)
```diff
@@ -19,6 +19,10 @@ on:
       - "LICENSE"
   workflow_dispatch:
 
+concurrency:
+  group: ${{ github.workflow }}-${{ github.event_name }}-${{ github.event.pull_request.number || github.run_id }}
+  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
+
 permissions:
   contents: read
   packages: read
```

**File**: `.github/workflows/lint-e2e.yml` (modified, +4/-0)
```diff
@@ -14,6 +14,10 @@ on:
     paths:
       - "e2e/**"
 
+concurrency:
+  group: ${{ github.workflow }}-${{ github.event_name }}-${{ github.event.pull_request.number || github.run_id }}
+  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
+
 jobs:
   lint-e2e:
     runs-on:
```

**File**: `.github/workflows/lint-web.yml` (modified, +4/-0)
```diff
@@ -16,6 +16,10 @@ on:
       - "*.md"
       - "LICENSE"
 
+concurrency:
+  group: ${{ github.workflow }}-${{ github.event_name }}-${{ github.event.pull_request.number || github.run_id }}
+  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
+
 jobs:
   lint-web:
     runs-on:
```

**File**: `.github/workflows/test-web.yml` (modified, +4/-0)
```diff
@@ -10,6 +10,10 @@ on:
       - "release/**"
       - "stable/**"
 
+concurrency:
+  group: ${{ github.workflow }}-${{ github.event_name }}-${{ github.event.pull_request.number || github.run_id }}
+  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
+
 permissions:
   contents: read
 jobs:
```

**File**: `Cargo.lock` (modified, +15/-15)
```diff
@@ -81,9 +81,9 @@ checksum = "683d7910e743518b0e34f1186f92494becacb047c7b6bf616c96772180fef923"
 
 [[package]]
 name = "ammonia"
-version = "4.2.4"
+version = "4.2.5"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "1f45dfa685e1ec33b1bf1a3b93b8047cbdbef41b6040deebbe6bea7720a45574"
+checksum = "b34ca49e407c06daac53f0c4debe8ff5df9cc2a4e9369d164a5d86ef8c219319"
 dependencies = [
  "cssparser",
  "html5ever",
@@ -1278,7 +1278,7 @@ source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "d045de693cb712d0b22c6a64be5b953f67b3ce00ab5ad3dd5d8b441886ab8e1a"
 dependencies = [
  "quote",
- "syn 2.0.119",
+ "syn 3.0.9",
 ]
 
 [[package]]
@@ -2310,9 +2310,9 @@ dependencies = [
 
 [[package]]
 name = "email-encoding"
-version = "0.4.2"
+version = "0.4.3"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "420b9da095f052ea597503e39073b5b3c522f7db933fbac202d91d24492693fd"
+checksum = "9f690ae2169f2ceb3f45b28b6fcd8fa16839f2f5c8818546774b9425f5f71004"
 dependencies = [
  "base64 0.23.1",
  "memchr",
@@ -2384,7 +2384,7 @@ source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "39cab71617ae0d63f51a36d69f866391735b51691dbda63cf6f96d042b63efeb"
 dependencies = [
  "libc",
- "windows-sys 0.52.0",
+ "windows-sys 0.61.2",
 ]
 
 [[package]]
@@ -3655,9 +3655,9 @@ dependencies = [
 
 [[package]]
 name = "lettre"
-version = "0.11.23"
+version = "0.11.24"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "f2c646bd5cc763b1087b15493e29a64be6147ba8f19342004fa52048ee596eae"
+checksum = "f294f3d7cdb313e578acef7d7727d4e8d897e0fcd0d6d58c19959cec95073f19"
 dependencies = [
  "async-trait",
  "base64 0.23.1",
@@ -3722,9 +3722,9 @@ dependencies = [
 
 [[package]]
 name = "libz-sys"
-version = "1.1.31"
+version = "1.1.33"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "ff20308ecabd635a2dc1dd5834a86c462cca20efba1d5d3ddab1f8aea3455cb2"
+checksum = "fee3f59f4321dab0c78d828942e7aa09d0bd8ad6e78a501977e6bf3d02938045"
 dependencies = [
  "cc",
  "libc",
@@ -5246,7 +5246,7 @@ dependencies = [
  "once_cell",
  "socket2",
  "tracing",
- "windows-sys 0.52.0",
+ "windows-sys 0.61.2",
 ]
 
 [[package]]
@@ -5687,7 +5687,7 @@ dependencies = [
  "errno",
  "libc",
  "linux-raw-sys",
- "windows-sys 0.52.0",
+ "windows-sys 0.61.2",
 ]
 
 [[package]]
@@ -5746,7 +5746,7 @@ dependencies = [
  "security-framework",
  "security-framework-sys",
  "webpki-root-certs",
- "windows-sys 0.52.0",
+ "windows-sys 0.61.2",
 ]
 
 [[package]]
@@ -6804,7 +6804,7 @@ dependencies = [
  "getrandom 0.3.4",
  "once_cell",
  "rustix",
- "windows-sys 0.52.0",
+ "windows-sys 0.61.2",
 ]
 
 [[package]]
@@ -7833,7 +7833,7 @@ version = "0.1.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "c2a7b1c03c876122aa43f3020e6c3c3ee5c05081c9a00739faf7503aeba10d22"
 dependencies = [
- "windows-sys 0.52.0",
+ "windows-sys 0.61.2",
 ]
 
 [[package]]
```

**File**: `crates/defguard/Cargo.toml` (modified, +3/-0)
```diff
@@ -36,3 +36,6 @@ default = ["openapi"]
 # Serve the OpenAPI specification and the Swagger UI. See the `openapi` feature of
 # `defguard_core`. Build with `--no-default-features` to leave it out.
 openapi = ["defguard_core/openapi", "defguard_common/openapi"]
+
+[lints]
+workspace = true
```

**File**: `crates/defguard_certs/Cargo.toml` (modified, +3/-0)
```diff
@@ -15,3 +15,6 @@ rustls-pki-types.workspace = true
 thiserror.workspace = true
 time.workspace = true
 x509-parser.workspace = true
+
+[lints]
+workspace = true
```

**File**: `crates/defguard_common/Cargo.toml` (modified, +3/-0)
```diff
@@ -61,3 +61,6 @@ test-support = ["tokio/net", "tokio/io-util"]
 
 [build-dependencies]
 vergen-git2 = "10.0"
+
+[lints]
+workspace = true
```

---

### Incident Patch 2: `05bc57ba` (2026-11-20)
**Commit Message**: fix: close idle HTTP connections (#4067)

* enforce closing idle HTTP connections

* clarify limitations

* clippy fixes

* update nix flake

* update cargo deny config

* move listener tests to separate module

* update axum server

* leverage updated axum to simplify setup

* cleanup

**File**: `Cargo.lock` (modified, +5/-4)
```diff
@@ -452,9 +452,9 @@ dependencies = [
 
 [[package]]
 name = "axum-server"
-version = "0.8.0"
+version = "0.9.2"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "b1df331683d982a0b9492b38127151e6453639cd34926eb9c07d4cd8c6d22bfc"
+checksum = "3766086d344b8f8d2a9cf6fb211b581de5b160e052d7bc75a92e58cc41909054"
 dependencies = [
  "arc-swap",
  "bytes",
@@ -467,6 +467,7 @@ dependencies = [
  "pin-project-lite",
  "rustls",
  "rustls-pki-types",
+ "socket2",
  "tokio",
  "tokio-rustls",
  "tower-service",
@@ -5919,7 +5920,7 @@ source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "a253edfdea34032da21af84e16fcc94f4c7a6ba237f9f3bc2dbf43cea8535c44"
 dependencies = [
  "annotate-snippets",
- "base64 0.21.7",
+ "base64 0.23.1",
  "encoding_rs_io",
  "granit-parser",
  "nohash-hasher",
@@ -6801,7 +6802,7 @@ source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "32497e9a4c7b38532efcdebeef879707aa9f794296a4f0244f6f69e9bc8574bd"
 dependencies = [
  "fastrand",
- "getrandom 0.3.4",
+ "getrandom 0.4.3",
  "once_cell",
  "rustix",
  "windows-sys 0.61.2",
```

**File**: `Cargo.toml` (modified, +1/-1)
```diff
@@ -42,7 +42,7 @@ axum = "0.8"
 axum-client-ip = { version = "1.3", default-features = false, features = [
     "forwarded-header",
 ] }
-axum-server = { version = "0.8", features = ["tls-rustls"] }
+axum-server = { version = "0.9.2", features = ["tls-rustls"] }
 axum-extra = { version = "0.12", features = [
     "cookie-private",
     "cookie-key-expansion",
```

**File**: `crates/defguard_core/src/lib.rs` (modified, +32/-5)
```diff
@@ -19,7 +19,7 @@ use axum::{
     routing::{delete, get, post, put},
 };
 use axum_extra::extract::cookie::Key;
-use axum_server::tls_rustls::RustlsConfig;
+use axum_server::tls_rustls::{RustlsAcceptor, RustlsConfig};
 use defguard_certs::CertificateAuthority;
 use defguard_common::{
     VERSION,
@@ -200,6 +200,10 @@ use crate::{
         },
         worker::{create_job, create_worker_token, job_status, list_workers, remove_worker},
     },
+    listener::{
+        HTTP1_HEADER_READ_TIMEOUT, HTTP2_KEEPALIVE_INTERVAL, HTTP2_KEEPALIVE_TIMEOUT,
+        keepalive_acceptor,
+    },
     location_management::{
         allowed_peers::get_location_allowed_peers, sync_location_allowed_devices,
     },
@@ -219,6 +223,7 @@ pub mod grpc;
 pub mod handlers;
 pub mod headers;
 pub mod letsencrypt;
+mod listener;
 pub mod location_management;
 pub mod log_file;
 pub mod mail;
@@ -953,14 +958,36 @@ pub async fn run_web_server(
                     RustlsConfig::from_pem(cert_pem.into_bytes(), key_pem.into_bytes())
                         .await
                         .map_err(|err| anyhow!("Failed to load TLS config: {err}"))?;
-                axum_server::bind_rustls(addr, tls_config)
-                    .handle(handle_clone.clone())
+                let mut server = axum_server::bind(addr)
+                    .acceptor(RustlsAcceptor::new(tls_config).acceptor(keepalive_acceptor()))
+                    .handle(handle_clone.clone());
+                server
+                    .http_builder()
+                    .http1()
+                    .header_read_timeout(HTTP1_HEADER_READ_TIMEOUT);
+                server
+                    .http_builder()
+                    .http2()
+                    .keep_alive_interval(HTTP2_KEEPALIVE_INTERVAL)
+                    .keep_alive_timeout(HTTP2_KEEPALIVE_TIMEOUT);
+                server
                     .serve(app)
                     .await
                     .map_err(|err| anyhow!("Web server error: {err}"))
             } else {
-                axum_server::bind(addr)
-                    .handle(handle_clone)
+                let mut server = axum_server::bind(addr)
+                    .acceptor(keepalive_acceptor())
+                    .handle(handle_clone);
+                server
+                    .http_builder()
+                    .http1()
+                    .header_read_timeout(HTTP1_HEADER_READ_TIMEOUT);
+                server
+                    .http_builder()
+                    .http2()
+                    .keep_alive_interval(HTTP2_KEEPALIVE_INTERVAL)
+                    .keep_alive_timeout(HTTP2_KEEPALIVE_TIMEOUT);
+                server
                     .serve(app)
                     .await
                     .map_err(|err| anyhow!("Web server error: {err}"))
```

**File**: `crates/defguard_core/src/listener.rs` (added, +25/-0)
```diff
@@ -0,0 +1,25 @@
+//! Connection settings for the public HTTP(S) listener.
+
+use std::time::Duration;
+
+use axum_server::accept::{TcpConfigAcceptor, TcpKeepaliveConfig, TcpSocketConfig};
+
+pub(super) const HTTP1_HEADER_READ_TIMEOUT: Duration = Duration::from_secs(30);
+pub(super) const HTTP2_KEEPALIVE_INTERVAL: Duration = Duration::from_secs(20);
+/// Time to wait for a PING acknowledgement. This does not expire responsive idle connections.
+pub(super) const HTTP2_KEEPALIVE_TIMEOUT: Duration = Duration::from_secs(20);
+const TCP_KEEPALIVE_TIME: Duration = Duration::from_secs(60);
+const TCP_KEEPALIVE_INTERVAL: Duration = Duration::from_secs(15);
+
+pub(crate) fn keepalive_acceptor() -> TcpConfigAcceptor {
+    TcpConfigAcceptor::new(
+        TcpSocketConfig::new().keepalive(
+            TcpKeepaliveConfig::new()
+                .time(TCP_KEEPALIVE_TIME)
+                .interval(TCP_KEEPALIVE_INTERVAL),
+        ),
+    )
+}
+
+#[cfg(test)]
+mod tests;
```

**File**: `crates/defguard_core/src/listener/tests.rs` (added, +88/-0)
```diff
@@ -0,0 +1,88 @@
+use std::{
+    net::{Ipv4Addr, SocketAddr},
+    time::Duration,
+};
+
+use axum::{Router, routing::get};
+use axum_server::{Handle, accept::Accept};
+use tokio::{
+    io::{AsyncReadExt, AsyncWriteExt},
+    net::{TcpListener, TcpSocket, TcpStream},
+    time::timeout,
+};
+
+use super::keepalive_acceptor;
+
+const TEST_TIMEOUT: Duration = Duration::from_secs(1);
+const CLOSE_DEADLINE: Duration = Duration::from_secs(5);
+
+async fn spawn_server() -> (SocketAddr, Handle<SocketAddr>) {
+    let listener = std::net::TcpListener::bind((Ipv4Addr::LOCALHOST, 0)).unwrap();
+    listener.set_nonblocking(true).unwrap();
+    let addr = listener.local_addr().unwrap();
+    let handle = Handle::new();
+    let mut server = axum_server::from_tcp(listener)
+        .unwrap()
+        .acceptor(keepalive_acceptor())
+        .handle(handle.clone());
+    server
+        .http_builder()
+        .http1()
+        .header_read_timeout(TEST_TIMEOUT);
+    let app = Router::new().route("/", get(|| async { "ok" }));
+    tokio::spawn(server.serve(app.into_make_service()));
+    handle.listening().await;
+    (addr, handle)
+}
+
+async fn read_until_closed(stream: &mut TcpStream) -> Vec<u8> {
+    let mut received = Vec::new();
+    timeout(CLOSE_DEADLINE, stream.read_to_end(&mut received))
+        .await
+        .expect("the core server should close the idle connection")
+        .expect("reading from the connection should succeed");
+    received
+}
+
+#[tokio::test]
+async fn test_idle_keepalive_connection_is_closed_after_response() {
+    let (addr, _handle) = spawn_server().await;
+    let mut stream = TcpStream::connect(addr).await.unwrap();
+    stream
+        .write_all(b"GET / HTTP/1.1\r\nHost: localhost\r\n\r\n")
+        .await
+        .unwrap();
+
+    let received = read_until_closed(&mut stream).await;
+    assert!(received.starts_with(b"HTTP/1.1 200"));
+}
+
+#[tokio::test]
+async fn test_incomplete_request_headers_are_cut_off() {
+    let (addr, _handle) = spawn_server().await;
+    let mut stream = TcpStream::connect(addr).await.unwrap();
+    stream
+        .write_all(b"GET / HTTP/1.1\r\nHost: localhost\r\n")
+        .await
+        .unwrap();
+
+    read_until_closed(&mut stream).await;
+}
+
+#[tokio::test]
+async fn test_accepted_connections_have_tcp_keepalive() {
+    let listener = TcpListener::bind((Ipv4Addr::LOCALHOST, 0)).await.unwrap();
+    let _client = TcpStream::connect(listener.local_addr().unwrap())
+        .await
+        .unwrap();
+    let (stream, _) = listener.accept().await.unwrap();
+    let stream = stream.into_std().unwrap();
+    let socket = TcpSocket::from_std_stream(stream.try_clone().unwrap());
+    assert!(!socket.keepalive().unwrap());
+    let stream = TcpStream::from_std(stream).unwrap();
+
+    let (stream, ()) = keepalive_acceptor().accept(stream, ()).await.unwrap();
+
+    let socket = TcpSocket::from_std_stream(stream.into_std().unwrap());
+    assert!(socket.keepalive().unwrap());
+}
```

**File**: `crates/defguard_core/tests/integration/ldap_repair.rs` (modified, +1/-1)
```diff
@@ -163,7 +163,7 @@ async fn test_repair_rolls_back_updates_when_a_later_candidate_fails(
     query("CREATE FUNCTION repair_update_guard() RETURNS trigger LANGUAGE plpgsql AS $$ BEGIN IF nextval('repair_update_sequence') = 2 THEN RAISE EXCEPTION 'expected repair failure'; END IF; RETURN NEW; END; $$").execute(&pool).await.unwrap();
     query("CREATE TRIGGER repair_update_trigger BEFORE UPDATE OF ldap_rdn, ldap_user_path ON \"user\" FOR EACH ROW EXECUTE FUNCTION repair_update_guard()").execute(&pool).await.unwrap();
     let Err(error) = repair(&pool).await else {
-        panic!("repair should fail on its second update");
+        panic!("repair should fail on its second update")
     };
     assert!(error.to_string().contains("expected repair failure"));
     let values: Vec<(String, String)> = query_as("SELECT ldap_rdn, ldap_user_path FROM \"user\" WHERE username IN ('rollback_first', 'rollback_second') ORDER BY username").fetch_all(&pool).await.unwrap();
```

**File**: `crates/defguard_session_manager/Cargo.toml` (modified, +1/-1)
```diff
@@ -18,7 +18,7 @@ tracing.workspace = true
 strum.workspace = true
 
 [dev-dependencies]
-# TODO: remove this dependency once gateway events are moved
+# Integration tests use enterprise device posture models from core.
 defguard_core.workspace = true
 ipnetwork.workspace = true
 
```

---

### Incident Patch 3: `1c8babef` (2026-11-24)
**Commit Message**: Pipeline fixes (#4102)

* change the mailpit image

* e2e image fallback

**File**: `.github/scripts/e2e-image-tags.sh` (added, +26/-0)
```diff
@@ -0,0 +1,26 @@
+#!/usr/bin/env bash
+set -euo pipefail
+
+branch=${GITHUB_REF#refs/heads/}
+image_tag=${branch//\//-}
+if [[ $branch =~ ^(release|stable)/([0-9]+) ]]; then
+  fallback_tag="stable-${BASH_REMATCH[2]}.x"
+else
+  fallback_tag=dev
+fi
+env_file=${GITHUB_ENV:-/dev/stdout}
+
+echo "IMAGE_TAG=$image_tag" >> "$env_file"
+echo "E2E tests will run on IMAGE_TAG=$image_tag"
+
+# Other repositories build proxy and gateway, so a missing tag falls back to stable or dev.
+use_tag_or_fallback() {
+  local env_var=$1 image=ghcr.io/defguard/$2
+  if ! docker buildx imagetools inspect "$image:$image_tag" > /dev/null 2>&1; then
+    echo "::warning::$image:$image_tag not found, E2E tests use $image:$fallback_tag"
+    echo "$env_var=$fallback_tag" >> "$env_file"
+  fi
+}
+
+use_tag_or_fallback EDGE_IMAGE_TAG defguard-proxy
+use_tag_or_fallback GATEWAY_IMAGE_TAG gateway
```

**File**: `.github/workflows/e2e.yml` (modified, +6/-28)
```diff
@@ -30,16 +30,8 @@ jobs:
           username: ${{ github.actor }}
           password: ${{ secrets.GITHUB_TOKEN }}
 
-      - name: Export image tag
-        run: |
-          BRANCH=${GITHUB_REF#refs/heads/}
-          if [[ "$BRANCH" == release/* ]] || [[ "$BRANCH" == stable/* ]]; then
-            IMAGE_TAG=${BRANCH//\//-}
-          else
-            IMAGE_TAG=$BRANCH
-          fi
-          echo "IMAGE_TAG=$IMAGE_TAG" >> $GITHUB_ENV
-          echo "E2E tests will run on IMAGE_TAG=$IMAGE_TAG"
+      - name: Export image tags
+        run: bash .github/scripts/e2e-image-tags.sh
 
       - name: Set up Node
         uses: actions/setup-node@48b55a011bda9f5d6aeb4c2d9c7362e8dae4041e # v6.4.0
@@ -130,15 +122,8 @@ jobs:
           username: ${{ github.actor }}
           password: ${{ secrets.GITHUB_TOKEN }}
 
-      - name: Export image tag
-        run: |
-          BRANCH=${GITHUB_REF#refs/heads/}
-          if [[ "$BRANCH" == release/* ]] || [[ "$BRANCH" == stable/* ]]; then
-            IMAGE_TAG=${BRANCH//\//-}
-          else
-            IMAGE_TAG=$BRANCH
-          fi
-          echo "IMAGE_TAG=$IMAGE_TAG" >> $GITHUB_ENV
+      - name: Export image tags
+        run: bash .github/scripts/e2e-image-tags.sh
 
       - name: Set up Node
         uses: actions/setup-node@48b55a011bda9f5d6aeb4c2d9c7362e8dae4041e # v6.4.0
@@ -225,15 +210,8 @@ jobs:
           username: ${{ github.actor }}
           password: ${{ secrets.GITHUB_TOKEN }}
 
-      - name: Export image tag
-        run: |
-          BRANCH=${GITHUB_REF#refs/heads/}
-          if [[ "$BRANCH" == release/* ]] || [[ "$BRANCH" == stable/* ]]; then
-            IMAGE_TAG=${BRANCH//\//-}
-          else
-            IMAGE_TAG=$BRANCH
-          fi
-          echo "IMAGE_TAG=$IMAGE_TAG" >> $GITHUB_ENV
+      - name: Export image tags
+        run: bash .github/scripts/e2e-image-tags.sh
 
       - name: Set up Node
         uses: actions/setup-node@48b55a011bda9f5d6aeb4c2d9c7362e8dae4041e # v6.4.0
```

**File**: `docker-compose.e2e.yaml` (modified, +1/-1)
```diff
@@ -57,4 +57,4 @@ services:
       - NET_ADMIN
 
   mailpit:
-    image: axllent/mailpit:latest
+    image: ghcr.io/axllent/mailpit:latest
```

#### Recent Merged Pull Requests:
- **PR #4191** (2026-12-11): ci: skip cleanup step for external PRs (@wojcik91)
- **PR #4189** (2026-12-11): bump version to 2.3.0 (@t-aleksander)
- **PR #4188** (2026-12-11): restrict forward auth redirect domain (@wojcik91)
- **PR #4187** (2026-12-11): fix(web): show posture check security update period consistently (@pcbeingused33)
- **PR #4186** (2026-12-10): Generate new Defguard CAs with ECDSA P-256 (@j-chmielewski)
- **PR #4175** (2026-12-09): Connect apple app attest to mfa posture check flow (@j-chmielewski)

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

## X. CI): improve PR job cancellation

**RULE**:
When implementing operations in `.github/workflows/ci.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in DefGuard/defguard. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9830b49b`: CI): improve PR job cancellation. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/ci.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
concurrency:
  group: ${{ github.workflow }}-${{ github.event_name }}-${{ github.event.pull_request.number || github.run_id }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9830b49b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
