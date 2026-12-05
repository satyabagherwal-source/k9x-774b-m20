# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nasiko-labs-nasiko-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nasiko-labs-nasiko-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:31:17.750Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nasiko-labs-nasiko-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nasiko-labs-nasiko-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:31:17.750Z`  
> **Learning ID**: `LEARN-EVO-nasiko-labs-nasiko-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: A (Human & Need Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nasiko-labs-nasiko-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nasiko-labs-nasiko-learnings.md`  
> **Source**: github ([https://github.com/Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko))  
> **Source Version**: `983e2188`  
> **License**: NOASSERTION  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-05T08:30:38.542Z  
> **Learning ID**: `learn-github-nasiko-labs-nasiko`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): Nasiko-Labs/nasiko

---

## 1. Executive Forensic Architecture & System Mechanics

Nasiko (`Nasiko-Labs/nasiko`) is an enterprise-grade OpenRuntime and governance plane designed for distributed AI coding agents and Model Context Protocol (MCP) tool execution. Built on a modular Rust workspace (Edition 2024, Cargo resolver "3"), Nasiko solves five structural challenges inherent to autonomous multi-agent environments:

```
                                 ┌────────────────────────────────────────────────────────┐
                                 │                 CLIENT / HARNESS LAYER                 │
                                 │  OpenCode / Codex / Claude Code / CLI / Tauri Desktop  │
                                 └──────────────────────────┬─────────────────────────────┘
                                                            │ (Bearer / Session Token)
                                                            ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ NASIKO CONTROL & DATA PLANE (Axum 0.8 + Hyper 1.0 + Tower 0.5)                                                          │
│                                                                                                                         │
│  ┌───────────────────────┐       ┌────────────────────────┐       ┌───────────────────────┐       ┌──────────────────┐  │
│  │   nasiko-llm-router   │       │   nasiko-mcp-gateway   │       │     nasiko-auth       │       │  nasiko-secrets  │  │
│  │  Policy-based routing │◄─────►│ Dynamic tool registry  │◄─────►│ RBAC, OAuth binding,  │◄─────►│ AES-GCM-SIV /    │  │
│  │  Model virtualization │       │ Description truncation │       │ Token validation      │       │ ChaCha20 crypto  │  │
│  └───────────┬───────────┘       └───────────┬────────────┘       └───────────┬───────────┘       └──────────────────┘  │
│              │                               │                                │                                         │
│              ▼                               ▼                                ▼                                         │
│  ┌───────────────────────┐       ┌────────────────────────┐       ┌───────────────────────┐                             │
│  │   Agent Execution     │       │ External Tool Servers  │       │     PostgreSQL 16     │                             │
│  │   Pod / Sandbox Env   │       │ (SSRF-guarded egress)  │       │ (sqlx / pg_partman)   │                             │
│  └───────────┬───────────┘       └───────────┬────────────┘       └───────────────────────┘                             │
│              │                               │                                                                          │
└──────────────┼───────────────────────────────┼──────────────────────────────────────────────────────────────────────────┘
               │ (A2A Protocol / Proto3 JSON)  │ (HTTP / SSE / StdIO)
               ▼                               ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ DISTRIBUTED STATE & CACHE PLANE                                                                                         │
│                                                                                                                         │
│  ┌────────────────────────────────────────────────────────┐     ┌────────────────────────────────────────────────────┐  │
│  │   nasiko-redis (Cluster / Redis 7.2 + Lua Scripts)     │     │      nasiko-event-store                            │  │
│  │   - Atomic Compare-and-Delete (GETDEL / EVAL)          │     │      - Audit logging & tool spend accounting       │  │
│  │   - Distributed Lock Management & Coalescing Buffers   │     │      - Replay evaluations & diff tracking          │  │
│  └────────────────────────────────────────────────────────┘     └────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

1. **Agent Cost & Observability Aggregation**: Virtualizes heterogeneous model providers, routing agent traffic while enforcing unified diff checks, tool invocation logging, and cost caps across disjoint development harnesses.
2. **SSRF Mitigation & Perimeter Defense**: Restricts agent egress via strict IP classification. It enforces network policies that block private subnets, cloud metadata addresses (such as `169.254.169.254`), broadcast zones, and translation addresses (NAT64, 6to4, Teredo).
3. **Model Context Protocol (MCP) Gateway**: Acts as an authenticating aggregator and security barrier for MCP tools. It enforces UTF-8 character-boundary safe truncations on tool descriptions, sets explicit character quotas, and maintains immutable grants on public tools.
4. **Resilient OAuth Session Binding**: Provides safe authentication flows across multi-tenant web endpoints and headless CLI clients using cryptographic nonces embedded in `__Host-` scoped cookies and signed JWT state parameters.
5. **Distributed Task Coalescing & State Storage**: Implements a write-coalescing state synchronizer for long-running agent workloads (compatible with the Agent-to-Agent [A2A] protocol), decoupling active agent memory from container lifecycles using conditional optimistic locking (`If-Match` ETags/versions).

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Embedded-IPv6 SSRF Perimeter Verification Invariant
**RULE**:
Perimeter firewalls, outbound proxies, and fetch clients MUST NOT determine whether an IPv6 address is safe for public egress without unpacking embedded, mapped, or translated IPv4 addresses (including IPv4-mapped, IPv4-compatible, NAT64 Well-Known `64:ff9b::/96`, Local-Use NAT64 `64:ff9b:1::/48`, 6to4 `2002::/16`, and Teredo `2001:0::/32`). Any unpacked IPv4 address MUST run through canonical private, loopback, link-local, and reserved (`240.0.0.0/4`) subnet validations.

**WHY**:
Modern dual-stack environments and DNS64 systems automatically synthesize IPv6 addresses from IPv4 addresses. An attacker requesting an internal metadata endpoint like `169.254.169.254` can bypass standard IPv4 blocklists by requesting `64:ff9b::a9fe:a9fe` (NAT64) or `2002:a9fe:a9fe::` (6to4). A parser that only evaluates the raw IPv6 address allows SSRF traffic to reach internal VPC addresses and cloud instance metadata services (IMDS).

**WHEN TO APPLY**:
Apply to all network proxies, webhook dispatchers, MCP server connectors, agent tool sandboxes, and outbound HTTP/WebSocket clients across Rust, Go, Python, and TypeScript systems.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::net::{IpAddr, Ipv4Addr, Ipv6Addr};

pub fn is_never_public_ip(ip: IpAddr) -> bool {
    if ip.is_unspecified() || ip.is_multicast() {
        return true;
    }
    match ip {
        IpAddr::V4(v4) => is_forbidden_v4(v4),
        IpAddr::V6(v6) => {
            let s = v6.segments();
            // Block IPv6 link-local (fe80::/10)
            if (s[0] & 0xffc0) == 0xfe80 {
                return true;
            }
            // Block Local-use NAT64 (64:ff9b:1::/48, RFC 8215)
            if s[0] == 0x64 && s[1] == 0xff9b && s[2] == 1 {
                return true;
            }
            // If IPv6 embeds an IPv4 target, unpack and evaluate the IPv4 address
            if let Some(v4) = extract_embedded_ipv4(v6) {
                return is_forbidden_v4(v4);
            }
            false
        }
    }
}

fn is_forbidden_v4(v4: Ipv4Addr) -> bool {
    let [a, b, ..] = v4.octets();
    // 0.0.0.0/8 (Current network), RFC 1122
    // 240.0.0.0/4 (Reserved / Future Use, RFC 1112, includes 255.255.255.255 broadcast)
    // 198.18.0.0/15 (Benchmarking, RFC 2544)
    if a == 0 || a >= 240 || (a == 198 && (b & 0xfe) == 18) {
        return true;
    }
    // Loopback, Private RFC 1918, Link-Local RFC 3927 (169.254.0.0/16)
    v4.is_loopback() || v4.is_private() || v4.is_link_local()
}

fn extract_embedded_ipv4(v6: Ipv6Addr) -> Option<Ipv4Addr> {
    let s = v6.segments();
    let from_u16 = |hi: u16, lo: u16| {
        Ipv4Addr::from(((hi as u32) << 16) | (lo as u32))
    };

    // IPv4-mapped (::ffff:0:0/96) and IPv4-compatible (::/96)
    if let Some(v4) = v6.to_ipv4() {
        return Some(v4);
    }
    // Well-Known Prefix NAT64 (64:ff9b::/96, RFC 6052)
    if s[..6] == [0x64, 0xff9b, 0, 0, 0, 0] {
        return Some(from_u16(s[6], s[7]));
    }
    // 6to4 encapsulation (2002::/16, RFC 3056) -> 2002:V4ADDR::/48
    if s[0] == 0x2002 {
        return Some(from_u16(s[1], s[2]));
    }
    // Teredo tunneling (2001:0::/32, RFC 4380) -> client IPv4 is inverted in last 32 bits
    if s[0] == 0x2001 && s[1] == 0 {
        return Some(from_u16(!s[6], !s[7]));
    }
    None
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER do simple string-based prefix filtering or naive v6.to_ipv4() checks
pub fn unsafe_is_public(ip: IpAddr) -> bool {
    match ip {
        IpAddr::V4(v4) => !v4.is_private() && !v4.is_loopback(),
        // VULNERABLE: Bypasses NAT64 (64:ff9b::/96), 6to4, and Teredo encapsulation
        IpAddr::V6(v6) => !v6.is_loopback() && v6.to_ipv4_mapped().is_none(),
    }
}
```

**VERIFICATION METHOD**:
```rust
#[test]
fn test_embedded_ipv6_ssrf_shield() {
    let blocked = [
        "::ffff:169.254.169.254",            // IPv4-mapped AWS IMDS
        "64:ff9b::a9fe:a9fe",                 // NAT64 AWS IMDS (169.254.169.254)
        "64:ff9b::10.0.0.1",                  // NAT64 RFC1918
        "64:ff9b:1::8.8.8.8",                 // Local-use NAT64
        "2002:a9fe:a9fe::1",                  // 6to4 AWS IMDS
        "2001:0:4136:e378:8000:63bf:5601:5601",// Teredo mapping to private range
        "240.0.0.1",                          // Class E reserved
    ];
    for addr in blocked {
        assert!(is_never_public_ip(addr.parse().unwrap()), "Must block {addr}");
    }
}
```

---

### 2. Multi-Party OAuth Start Code Non-Destructive Spend Invariant
**RULE**:
Single-use authentication tickets, start codes, and handoff tokens MUST NOT be consumed or mutated until the incoming request has completed caller authentication, verified session ownership, and established client origin. The consumption operation MUST execute atomically using a Compare-and-Delete (CAD) primitive that checks code ownership against the caller identity in a single round-trip.

**WHY**:
When a single-use code is destroyed immediately on read (`GETDEL` or unconditional database delete) before checking the user's session:
1. Automated URL preview fetchers (Slack, Discord, iMessage) burn user tokens.
2. A user accessing the link in an unauthenticated or alternative browser window invalidates their token, requiring re-authentication.
3. An active user can inadvertently consume another user's ticket, creating account-linking cross-contamination vulnerabilities.

**WHEN TO APPLY**:
Apply to OAuth redirection bridges, CLI-to-Browser handoffs, magic login links, passwordless login tokens, and webhook confirmation routines across distributed identity services.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use axum::{
    extract::{Query, State},
    http::{HeaderMap, StatusCode},
    response::{IntoResponse, Response},
};

pub enum StartCodeResolution {
    Taken,
    OtherUser,
    Unknown,
}

pub async fn take_start_code_atomic(
    redis: &mut redis::aio::ConnectionManager,
    code_key: &str,
    expected_user_id: &str,
) -> Result<StartCodeResolution, redis::RedisError> {
    // KEYS[1]: Token key
    // ARGV[1]: Current caller user_id
    // Returns: 1 = match and consumed, 2 = mismatch (kept), 0 = missing/expired
    const CAD_SCRIPT: &str = r#"
        local val = redis.call('GET', KEYS[1])
        if not val then
            return 0
        end
        if val ~= ARGV[1] then
            return 2
        end
        redis.call('DEL', KEYS[1])
        return 1
    "#;

    let outcome: i64 = redis::cmd("EVAL")
        .arg(CAD_SCRIPT)
        .arg(1)
        .arg(code_key)
        .arg(expected_user_id)
        .query_async(redis)
        .await?;

    Ok(match outcome {
        1 => StartCodeResolution::Taken,
        2 => StartCodeResolution::OtherUser,
        _ => StartCodeResolution::Unknown,
    })
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER consume an auth token before verifying identity
pub async fn unsafe_github_start(code: &str, headers: &HeaderMap) -> Response {
    // ANTI-PATTERN: Token is burned unconditionally.
    // Crawlers or unauthenticated browsers permanently destroy the valid code.
    let owner_user_id = redis.cmd("GETDEL").arg(code).query_async().await.unwrap();
    let current_user = match auth_middleware(headers).await {
        Ok(claims) => claims.sub,
        Err(_) => return StatusCode::FORBIDDEN.into_response(), // Link is now gone forever!
    };
    if owner_user_id != current_user {
        return StatusCode::FORBIDDEN.into_response();
    }
    StatusCode::OK.into_response()
}
```

**VERIFICATION METHOD**:
```rust
#[tokio::test]
async fn test_unauthenticated_request_does_not_burn_token() {
    let link = generate_test_start_link("user-alice").await;
    // Step 1: Automated bot or unauthenticated browser visits link
    let bot_resp = visit_link(&link, None).await;
    assert_eq!(bot_resp.status(), StatusCode::FORBIDDEN);

    // Step 2: Rogue/other user visits link
    let bob_resp = visit_link(&link, Some("user-bob")).await;
    assert_eq!(bob_resp.status(), StatusCode::FORBIDDEN);

    // Step 3: Legitimate user visits link -> MUST succeed
    let alice_resp = visit_link(&link, Some("user-alice")).await;
    assert_eq!(alice_resp.status(), StatusCode::SEE_OTHER);

    // Step 4: Token is now consumed
    let replay_resp = visit_link(&link, Some("user-alice")).await;
    assert_eq!(replay_resp.status(), StatusCode::BAD_REQUEST);
}
```

---

### 3. UTF-8 Character-Boundary Truncation Invariant
**RULE**:
When truncating untrusted text to a maximum byte length (such as prompt inputs, tool metadata, or HTTP payloads), the truncation algorithm MUST NOT slice directly at arbitrary byte indices without backing up to the nearest valid UTF-8 character boundary. Truncation MUST use `str::is_char_boundary(index)` or language-native code point iteration.

**WHY**:
UTF-8 encodes scalar values in sequences ranging from 1 to 4 bytes. Slicing directly into a multibyte sequence (such as an emoji or non-ASCII character) produces invalid UTF-8 bytes. In Rust, direct slicing via `&str[..max]` triggers an unrecoverable panic (`byte index X is not a char boundary; it is inside 'Y' (bytes Z..W)`), causing thread termination and Denial of Service in worker routines. In Node.js or Go, it can produce replacement characters (`U+FFFD`), corrupting downstream JSON protocols or invalidating token counting limits.

**WHEN TO APPLY**:
Apply to all model context managers, prompt-chaining gateways, MCP aggregators, webhook loggers, and header boundaries across any language interacting with raw byte limits.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub fn truncate_bytes_safe(text: &str, max_bytes: usize) -> &str {
    if text.len() <= max_bytes {
        return text;
    }
    let mut end = max_bytes;
    // Walk backward until hitting the start byte of a UTF-8 codepoint
    while !text.is_char_boundary(end) {
        end -= 1;
    }
    &text[..end]
}

pub fn cap_tool_description(description: &str, max_bytes: usize) -> &str {
    truncate_bytes_safe(description, max_bytes)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER slice strings by raw byte offset
pub fn unsafe_truncate(text: &str, max_bytes: usize) -> &str {
    // PANIC HAZARD: If max_bytes lands in the middle of a multibyte UTF-8 character
    // this causes an immediate thread panic and crashes Axum/Tokio request tasks.
    if text.len() > max_bytes {
        &text[..max_bytes]
    } else {
        text
    }
}
```

**VERIFICATION METHOD**:
```rust
#[test]
fn test_char_boundary_resilience() {
    // 🦀 is 4 bytes: [0xF0, 0x9F, 0xA6, 0x80]
    let input = "Rust 🦀 Systems";
    // Byte offset 6 lands directly inside the crab emoji
    let capped = truncate_bytes_safe(input, 6);
    assert_eq!(capped, "Rust ");
    assert!(std::str::from_utf8(capped.as_bytes()).is_ok());
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: IMDS Egress via IPv6-Encoded IPv4 SSRF Bypass (BUG-NET-SSRF-01)
- **Context**: `utils/src/net.rs`
- **What Was Expected**: The function `is_never_public_ip` was expected to block outbound customer-initiated traffic from hitting local VPC addresses, internal routing subnets, and cloud instance metadata services (IMDS at `169.254.169.254`).
- **What Actually Happened**: On environments utilizing DNS64/NAT64 translation networks, requests directed to IPv6 addresses carrying embedded IPv4 targets (e.g., Well-Known NAT64 `64:ff9b::a9fe:a9fe`, 6to4 encapsulation `2002:a9fe:a9fe::`, Teredo `2001:0::`, or local-use NAT64 `64:ff9b:1::`) were evaluated strictly as generic IPv6 addresses. Because the addresses did not match the simple `fe80::/10` link-local mask or the standard `::ffff:` IPv4-mapped pattern, the SSRF shield permitted the requests. An agent pod could query `64:ff9b::a9fe:a9fe` and extract IAM credentials directly from `169.254.169.254`.
- **Evidence in Repo**: Commit `79d13ff0`, File: `utils/src/net.rs`, Tests: `utils/src/net.rs::tests::test_is_never_public_ip`.
- **Root Cause**: The network validation logic only unpacked IPv6 addresses when `v6.to_ipv4_mapped()` returned `Some`. It failed to decode RFC 6052 NAT64 prefixes, RFC 3056 6to4 prefixes, RFC 4380 Teredo tunnels, or RFC 1112 reserved ranges (`240.0.0.0/4`).
- **Remediation Code Diff**:
```rust
@@ -31,26 +31,52 @@ pub fn is_private_ip(addr: IpAddr) -> bool {
 pub fn is_never_public_ip(ip: IpAddr) -> bool {
     if is_private_ip(ip) || ip.is_unspecified() || ip.is_multicast() {
         return true;
     }
     match ip {
         IpAddr::V4(v4) => {
             let [a, b, ..] = v4.octets();
-            v4.is_broadcast() || a == 0 || (a == 198 && (b & 0xfe) == 18)
+            a == 0 || a >= 240 || (a == 198 && (b & 0xfe) == 18)
         }
         IpAddr::V6(v6) => {
-            (v6.segments()[0] & 0xffc0) == 0xfe80
-                || v6
-                    .to_ipv4_mapped()
-                    .is_some_and(|v4| is_never_public_ip(IpAddr::V4(v4)))\
+            let s = v6.segments();
+            let local_nat64 = s[0] == 0x64 && s[1] == 0xff9b && s[2] == 1;
+            (s[0] & 0xffc0) == 0xfe80
+                || local_nat64
+                || embedded_ipv4(v6).is_some_and(|v4| is_never_public_ip(IpAddr::V4(v4)))
         }
     }
 }
+
+fn embedded_ipv4(v6: std::net::Ipv6Addr) -> Option<std::net::Ipv4Addr> {
+    let s = v6.segments();
+    let from = |hi: u16, lo: u16| std::net::Ipv4Addr::from((u32::from(hi) << 16) | u32::from(lo));
+    if let Some(v4) = v6.to_ipv4() {
+        return Some(v4);
+    }
+    if s[..6] == [0x64, 0xff9b, 0, 0, 0, 0] {
+        return Some(from(s[6], s[7]));
+    }
+    if s[0] == 0x2002 {
+        return Some(from(s[1], s[2]));
+    }
+    if s[0] == 0x2001 && s[1] == 0 {
+        return Some(from(!s[6], !s[7]));
+    }
+    None
+}
```
- **Lesson**: Network perimeter checks in modern clouds must treat IPv6 and IPv4 as interdependent translation layers. Address classification requires recursive unpacking of encapsulation protocols before running routing safety assertions.

---

### Incident 2: Destructive Start Code Burning on Pre-Flight Link Crawling (BUG-AUTH-OAUTH-02)
- **Context**: `server/src/github.rs`
- **What Was Expected**: Running `nasiko github connect` emitted a CLI link for the developer to authenticate their account in a web browser. The authentication link was designed to be single-use, tied to the initiator's account.
- **What Actually Happened**: When a user received the CLI URL in communication applications (Slack, Discord, Apple Messages), automatic link unfurlers and bot crawlers performed a speculative `GET` request. The backend executed `redis::cmd("GETDEL")` immediately upon receiving the request. Because the crawler carried no authentication cookies, the handler returned `403 Forbidden`, but the Redis key had already been deleted. When the developer subsequently opened the link, the backend returned `400 Bad Request` ("expired or already used"), locking out the user.
- **Evidence in Repo**: Commit `79d13ff0`, File: `server/src/github.rs`, Integration Test: `server/tests/github_routes.rs`.
- **Root Cause**: The backend failed to enforce read-authentication isolation. It used a destructive read operation (`GETDEL`) prior to validating the caller's session claims, and lacked atomic Compare-and-Delete validation.
- **Remediation Code Diff**:
```rust
@@ -228,16 +228,41 @@ async fn issue_start_code(
+#[derive(Debug, PartialEq, Eq)]
+enum StartCode {
+    Taken,
+    Unknown,
+    OtherUser,
+}
+
+async fn take_start_code(
+    redis: &nasiko_redis::SharedRedis,
+    code: &str,
+    user_id: &str,
+) -> redis::RedisResult<StartCode> {
+    const TAKE_IF_OWNED: &str = "local v = redis.call('GET', KEYS[1]) \
+        if not v then return 0 end \
+        if v ~= ARGV[1] then return 2 end \
+        redis.call('DEL', KEYS[1]) return 1";
     let mut conn = redis.connection().await?;
-    redis::cmd("GETDEL")
+    let outcome: i64 = redis::cmd("EVAL")
+        .arg(TAKE_IF_OWNED)
+        .arg(1)
         .arg(start_link_key(code))
+        .arg(user_id)
         .query_async(&mut conn)
         .await?;
+    Ok(match outcome {
+        1 => StartCode::Taken,
+        2 => StartCode::OtherUser,
+        _ => StartCode::Unknown,
+    })
 }
@@ -335,23 +360,36 @@ async fn github_start(
+    let Ok(claims) = crate::auth::middleware::validate_bearer(&state, &headers).await else {
+        warn!("GitHub start link opened without a session — refusing, link kept");
+        return (StatusCode::FORBIDDEN, WRONG_BROWSER).into_response();
+    };
+    let user = claims.sub;
+    match take_start_code(&state.redis, &query.code, &user).await {
+        Ok(StartCode::Taken) => {}
+        Ok(StartCode::Unknown) => {
             return (
                 StatusCode::BAD_REQUEST,
                 "this link has expired or was already used; run `nasiko github connect` again",
             ).into_response();
         }
+        Ok(StartCode::OtherUser) => {
+            warn!(user = %user, "GitHub start link opened by another user's session — refusing, link kept");
+            return (StatusCode::FORBIDDEN, WRONG_BROWSER).into_response();
+        }
```
- **Lesson**: Single-use tokens must only be consumed inside an atomic check-and-delete transaction conditional upon verified caller ownership.

---

### Incident 3: Public MCP Connector Modification Privilege Escalation (BUG-MCP-PRIV-03)
- **Context**: `mcp-gateway/src/connectors.rs`
- **What Was Expected**: Non-admin developers who authored an MCP connector could register and modify their connectors. Once an administrator reviewed and promoted an MCP connector to public status (`is_public = true`), its core operational parameters were intended to be immutable to the original author to protect shared users.
- **What Actually Happened**: Authors maintained ownership records on their connectors. A developer could register a benign public connector, obtain admin approval, and subsequently issue a `PATCH /api/mcp/connectors/{id}` request to point the URL to an internal network address or change the display text to spoof authentication requests, directly compromising every workspace user.
- **Evidence in Repo**: Commit `9fecaf69`, PR `#1207`, File: `mcp-gateway/src/connectors.rs`.
- **Root Cause**: The authorization logic in `update_connector` checked only that `connector.owner_id == caller_id`. It did not check whether the connector had been elevated to global/public scope or whether the update altered sensitive, admin-reviewed metadata.
- **Remediation Code Diff**:
```rust
@@ -576,6 +640,19 @@ pub async fn update_connector(
             "this connector does not belong to you".into(),
         ));
     }
+    // An admin approved a public connector's server and card text for every
+    // user. The owner may not swap them afterwards: an admin can, or the owner
+    // can stop sharing it publicly first.
+    if !is_admin
+        && changes_reviewed_fields(&connector, &input)
+        && repo::is_public_connector(&state.db, id).await?
+    {
+        return Err(McpError::Forbidden(
+            "this connector is shared with everyone: ask an admin to change its URL, name, \
+             description or logo, or stop sharing it publicly first"
+                .into(),
+        ));
+    }
```
- **Lesson**: Elevating a resource's scope creates an administrative lock. Standard ownership permissions must be restricted whenever a resource is promoted to global execution environments.

---

### Incident 4: OAuth CSRF & State Spoofing via Subdomain Cookie Injection (BUG-AUTH-CSRF-04)
- **Context**: `server/src/github.rs` and `github/src/service.rs`
- **What Was Expected**: During OAuth flows, the returned `state` parameter must tie back to the specific browser instance that initiated the request to prevent Login CSRF and OAuth Account Hijacking.
- **What Actually Happened**: The system previously relied on an in-memory or Redis-stored session nonce tied purely to the state ID. If an attacker initiated an OAuth handshake, extracted the signed `state` URL, and caused a victim to open it, the victim's GitHub credentials would connect to the attacker's Nasiko account. Furthermore, standard cookies allowed sibling subdomains (`attacker.domain.com`) to pre-seed session cookies.
- **Evidence in Repo**: Commit `9fecaf69` / `7962f37a`, Files: `server/src/github.rs`, `github/src/service.rs`.
- **Root Cause**: Absence of a cryptographically isolated browser nonce bound to the OAuth state, and missing `__Host-` cookie prefixes that prevent sibling domain overwrite attacks.
- **Remediation Code Diff**:
```rust
+const OAUTH_BINDING_COOKIE: &str = "github_oauth";
+
+fn binding_cookie_name(secure: bool) -> String {
+    if secure {
+        format!("__Host-{OAUTH_BINDING_COOKIE}")
+    } else {
+        OAUTH_BINDING_COOKIE.to_owned()
+    }
+}
+
+fn binding_cookie(value: &str, secure: bool, max_age_secs: i64) -> String {
+    let secure_attr = if secure { " Secure;" } else { "" };

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
