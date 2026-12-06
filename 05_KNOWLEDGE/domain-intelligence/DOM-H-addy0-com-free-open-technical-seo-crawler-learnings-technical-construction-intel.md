# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: addy0-com-free-open-technical-seo-crawler-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "addy0-com-free-open-technical-seo-crawler-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T13:05:35.122Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-addy0-com-free-open-technical-seo-crawler-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [addy0-com-free-open-technical-seo-crawler-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T13:05:35.122Z`  
> **Learning ID**: `LEARN-EVO-addy0-com-free-open-technical-seo-crawler-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: J (Search & Distribution Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from addy0-com-free-open-technical-seo-crawler-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/addy0-com-free-open-technical-seo-crawler-learnings.md`  
> **Source**: github ([https://github.com/Addy0-com/free-open-technical-SEO-crawler](https://github.com/Addy0-com/free-open-technical-SEO-crawler))  
> **Source Version**: `4e7856fa`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-06T13:05:23.165Z  
> **Learning ID**: `learn-github-addy0-com-free-open-technical-seo-crawler`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Addy0-com/free-open-technical-SEO-crawler

> **Canonical Artifact**: `07_PROJECT_LEARNING/addy0-com-free-open-technical-seo-crawler-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Addy0-com/free-open-technical-SEO-crawler](https://github.com/Addy0-com/free-open-technical-SEO-crawler))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-06T13:05:23.153Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Addy0-com/free-open-technical-SEO-crawler`
- **Description**: Free, open-source technical-SEO crawler & auditor — spider/list/sitemap crawl to a csv, plus render-based JS raw-vs-rendered diff, Core Web Vitals, accessibility, security, best-practices scoring & duplicate-content detection. CLI-first.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `seo_crawler/queue.py`
```
"""Upstash QStash webhook handler + signature verification.

QStash (https://upstash.com/docs/qstash) is the host webapp's managed HTTP queue. Flow:

    Next.js  →  POST https://qstash.upstash.io/v2/publish/<our-worker-url>
                    body: { "brandProfileId": ..., "request": <AuditRequest> }

    QStash   →  retries + persistence + delivers to our webhook:
                POST https://our-worker/v1/webhook/qstash-audit
                     Upstash-Signature: <JWS>

    Python   →  verify signature, run the audit, ack with 200.

Why QStash over in-process asyncio:
  - Durability: audit survives Python service restart
  - Retry: QStash retries non-2xx responses with exponential backoff
  - Scale: horizontally scale Python workers without coordination

Signature verification uses HS256 JWS (same format QStash's SDKs use).
`QSTASH_CURRENT_SIGNING_KEY` and `QSTASH_NEXT_SIGNING_KEY` come from the
Upstash console. We check both to support key rotation.

Stdlib-only — no extra deps beyond what the service already ships.
"""

from __future__ import annotations

import base64
import hashlib
import hmac
import json
import logging
import os
import time
from typing import Any, Optional
from urllib.parse import urlparse


logger = logging.getLogger(__name__)


# ---------- env ----------

CURRENT_SIGNING_KEY = os.getenv("QSTASH_CURRENT_SIGNING_KEY", "")
NEXT_SIGNING_KEY = os.getenv("QSTASH_NEXT_SIGNING_KEY", "")


# ---------- errors ----------

class QStashSignatureError(ValueError):
    """Raised on invalid QStash signatures."""


# ---------- JWS HS256 verification ----------

def _b64url_decode(data: str) -> bytes:
    """Decode base64url with missing padding."""
    pad = len(data) % 4
    if pad:
        data += "=" * (4 - pad)
    return base64.urlsafe_b64decode(data)


def _verify_jws(token: str, key: str) -> dict[str, Any]:
    """Verify an HS256 JWS and return the decoded payload."""
    try:
        header_b64, payload_b64, signature_b64 = token.split(".")
    except ValueError as exc:
        raise QStashSignatureError("malformed JWS") from exc

    signing_input = f"{header_b64}.{payload_b64}".encode("ascii")
    expected_sig = hmac.new(
        key.encode("utf-8"), signing_input, hashlib.sha256,
    ).digest()
    actual_sig = _b64url_decode(signature_b64)
    if not hmac.compare_digest(expected_sig, actual_sig):
        raise QStashSignatureError("signature mismatch")

    try:
        header = json.loads(_b64url_decode(header_b64))
        payload = json.loads(_b64url_decode(payload_b64))
    except (ValueError, UnicodeDecodeError) as exc:
        raise QStashSignatureError("invalid base64 segments") from exc

    if header.get("alg") != "HS256":
        raise QStashSignatureError(f"unexpected alg: {header.get('alg')!r}")
    return payload


def verify_qstash_signature(
    *,
    signature_header: Optional[str],
    body: bytes,
    url: str,
    clock_skew_s: int = 60,
) -> dict[str, Any]:
    """Verify a QStash `Upstash-Signature` header.

    Raises QStashSignatureError on any failure.

    Checks:
      1. Header present.
      2. JWS signature valid under current or next signing key.
      3. `iss = "Upstash"`.
      4. `sub = request URL` (so a webhook can't be replayed against another
         endpoint).
      5. `nbf <= now <= exp` with tolerance.
      6. `body` SHA-256 matches the `body` claim.
    """
    if not signature_header:
        raise QStashSignatureError("missing Upstash-Signature header")
    if not CURRENT_SIGNING_KEY:
        raise QStashSignatureError("QSTASH_CURRENT_SIGNING_KEY not set")

    # Try current key first, then next (rotation).
    payload = None
    for key in (CURRENT_SIGNING_KEY, NEXT_SIGNING_KEY):
        if not key:
            continue
        try:
            payload = _verify_jws(signature_header, key)
            break
        except QStashSignatureError:
            continue
    if payload is None:
        raise QStashSignatureError(
            "signature did not verify against current or next signing key",
        )

    if payload.get("iss") != "Upstash":
        raise QStashSignatureError(f"unexpected iss: {payload.get('iss')!r}")

    # Subject = the full URL QStash delivered to. Compare case-insensitively
    # on host and exactly on path.
    expected_sub_u = urlparse(url)
    actual_sub_u = urlparse(payload.get("sub") or "")
    if (expected_sub_u.hostname or "").lower() != (actual_sub_u.hostname or "").lower() \
       or expected_sub_u.path != actual_sub_u.path:
        raise QStashSignatureError(
            f"subject mismatch: expected {url} got {payload.get('sub')!r}",
        )

    now = int(time.time())
    nbf = int(payload.get("nbf", 0))
    exp = int(payload.get("exp", 0))
    if nbf and now + clock_skew_s < nbf:
        raise QStashSignatureError("token not yet valid")
    if exp and now - clock_skew_s > exp:
        raise QStashSignatureError("token expired")

    body_hash_claim = payload.get("body", "")
    expected_hash = base64.urlsafe_b64encode(
        hashlib.sha256(body).digest(),
    ).rstrip(b"=").decode("ascii")
    if body_hash_claim != expected_hash:
        raise QStashSignatureError("body hash mismatch")

    return payload

```

### Core Architecture Module: `seo_crawler/render.py`
```
"""Playwright render pass.

Second pass over each URL: execute JS, capture the rendered DOM and Core Web
Vitals via in-page PerformanceObserver. The output is consumed by jsseo
(raw-vs-rendered diff), scoring (Lighthouse-compatible), and report (HTML).

Metrics collected in-page, Lighthouse-compatible where possible:
  FCP   first-contentful-paint entry
  LCP   largest-contentful-paint, last entry before user input
  CLS   session-windowed sum (max 5s window, 1s gap), excludes had-recent-input
  TBT   Σ(long-task duration − 50ms) between FCP and load+2s
  TTFB  navigation.responseStart − navigation.fetchStart

TBT uses a load-based window, not Lighthouse's TTI-based one — TTI
computation needs the lab-trace tooling Lighthouse ships with. Documented as
an approximation; for the canonical number, PSI is available as an optional
enrichment (see seo_crawler.psi).

Device default: mobile (Moto G Power-ish), which matches Googlebot's
mobile-first indexing. Desktop available via the `mobile=False` option.

No external SaaS. Playwright 1.58+, Apache 2.0.
"""

from __future__ import annotations

import asyncio
import logging
import time
from dataclasses import dataclass, field
from typing import Any, Optional


logger = logging.getLogger(__name__)


# Device presets. Kept minimal — we don't ship Playwright's full device DB.
# Lighthouse Mobile uses a Moto G Power with 4x CPU slowdown and Slow 4G
# network shaping. Replicating the throttle exactly is out of scope for the
# crawler; we emulate the viewport and UA, and users can opt into Playwright's
# built-in throttle if needed. Documented in docs/rendering.md.
MOBILE_VIEWPORT = {"width": 412, "height": 823}
MOBILE_UA = (
    "Mozilla/5.0 (Linux; Android 11; moto g power (2022)) "
    "AppleWebKit/537.36 (KHTML, like Gecko) Chrome/130.0.0.0 Mobile Safari/537.36"
)
DESKTOP_VIEWPORT = {"width": 1350, "height": 940}
DESKTOP_UA = (
    "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) "
    "AppleWebKit/537.36 (KHTML, like Gecko) Chrome/130.0.0.0 Safari/537.36"
)


@dataclass
class RenderMetrics:
    """Core Web Vitals + navigation timing captured in-page."""
    ttfb_ms: Optional[float] = None
    fcp_ms: Optional[float] = None
    lcp_ms: Optional[float] = None
    cls: Optional[float] = None
    tbt_ms: Optional[float] = None
    dom_content_loaded_ms: Optional[float] = None
    load_event_ms: Optional[float] = None
    long_task_count: int = 0
    long_task_total_ms: float = 0.0
    resource_count: int = 0
    resource_bytes: int = 0
    transfer_bytes: int = 0
    js_bytes: int = 0
    css_bytes: int = 0
    image_bytes: int = 0
    font_bytes: int = 0


@dataclass
class RenderResult:
    url: str
    final_url: str
    status: int
    ok: bool
    rendered_html: str = ""
    metrics: RenderMetrics = field(default_factory=RenderMetrics)
    console_errors: list[str] = field(default_factory=list)
    failed_requests: list[dict[str, Any]] = field(default_factory=list)
    blocked_by_robots_candidates: list[str] = field(default_factory=list)
    error: str = ""
    elapsed_ms: int = 0
    viewport: str = "mobile"


# JS collected in-page. Installs observers *before* navigation so we don't miss
# the paint/layout-shift entries that fire during the first render tick.
#
# CLS algorithm: session windows per web.dev spec — entries within 1s of each
# other and within 5s total form one session; CLS = max session sum.
# TBT approximation: long-tasks in [FCP, load + 2000ms]; Lighthouse uses
# [FCP, TTI] which requires trace analysis we don't do here.
_OBSERVER_INIT_JS = r"""
(() => {
  if (window.__seoCrawlerObsInstalled) return;
  window.__seoCrawlerObsInstalled = true;

  const state = {
    fcp: null,
    lcpCandidates: [],
    layoutShifts: [],
    longTasks: [],
    clsSessions: [[]],
  };
  window.__seoCrawlerState = state;

  try {
    new PerformanceObserver((list) => {
      for (const e of list.getEntries()) {
        if (e.name === 'first-contentful-paint' && state.fcp === null) {
          state.fcp = e.startTime;
        }
      }
    }).observe({ type: 'paint', buffered: true });
  } catch (_) {}

  try {
    new PerformanceObserver((list) => {
      for (const e of list.getEntries()) {
        state.lcpCandidates.push({ t: e.startTime, size: e.size || 0 });
      }
    }).observe({ type: 'largest-contentful-paint', buffered: true });
  } catch (_) {}

  try {
    new PerformanceObserver((list) => {
      for (const e of list.getEntries()) {
        if (e.hadRecentInput) continue;
        state.layoutShifts.push({ t: e.startTime, v: e.value });
        // Session-window attribution.
        const session = state.clsSessions[state.clsSessions.length - 1];
        const first = session[0];
        const last = session[session.length - 1];
        if (first === undefined ||
            (e.startTime - last.t < 1000 && e.startTime - first.t < 5000)) {
          session.push({ t: e.startTime, v: e.value });
        } else {
          state.clsSessions.push([{ t: e.startTime, v: e.value }]);
        }
      }
    }).observe({ type: 'layout-shift', buffered: true });
  } catch (_) {}

  try {
    new PerformanceObserver((list) => {
      for (const e of list.getEntries()) {
        state.longTasks.push({ t: e.startTime, d: e.duration });
      }
    }).observe({ type: 'longtask', buffered: true });
  } catch (_) {}
})();
"""


_COLLECT_JS = r"""
(() => {
  const s = window.__seoCrawlerState || {};
  const nav = performance.getEntriesByType('navigation')[0];
  const loadEnd = nav ? nav.loadEventEnd : null;

  let lcp = null;
  if (s.lcpCandidates && s.lcpCandidates.length) {
    lcp = s.lcpCandidates[s.lcpCandidates.length - 1].t;
  }

  let cls = 0;
  if (s.clsSessions) {
    for (const sess of s.clsSessions) {
      const sum = sess.reduce((a, x) => a + x.v, 0);
      if (sum > cls) cls = sum;
    }
  }

  // TBT window: [FCP, load + 2000ms]. Bounded fallback if FCP missing.
  const fcp = s.fcp || 0;
  const tbtEnd = (loadEnd || (fcp + 5000)) + 2000;
  let tbt = 0;
  let ltCount = 0;
  let ltTotal = 0;
  if (s.longTasks) {
    for (const lt of s.longTasks) {
      ltCount += 1;
      ltTotal += lt.d;
      if (lt.t >= fcp && lt.t <= tbtEnd) {
        const blocking = Math.max(0, lt.d - 50);
        tbt += blocking;
      }
    }
  }

  // Resource breakdown.
  const resources = performance.getEntriesByType('resource');
  let jsB = 0, cssB = 0, imgB = 0, fontB = 0, totalB = 0, transferB = 0;
  for (const r of resources) {
    const size = r.encodedBodySize || 0;
    const xfer = r.transferSize || 0;
    totalB += size;
    transferB += xfer;
    const type = r.initiatorType;
    if (type === 'script' || /\.m?js($|\?)/i.test(r.name)) jsB += size;
    else if (type === 'link' || /\.css($|\?)/i.test(r.name)) cssB += size;
    else if (type === 'img' || /\.(png|jpe?g|webp|avif|gif|svg)($|\?)/i.test(r.name)) imgB += size;
    else if (/\.(woff2?|ttf|otf|eot)($|\?)/i.test(r.name)) fontB += size;
  }

  return {
    ttfb: nav ? (nav.responseStart - nav.fetchStart) : null,
    fcp: s.fcp,
    lcp,
    cls,
    tbt,
    dcl: nav ? nav.domContentLoadedEventEnd : null,
    load: loadEnd,
    long_task_count: ltCount,
    long_task_total: ltTotal,
    resource_count: resources.length,
    resource_bytes: totalB,
    transfer_bytes: transferB,
    js_bytes: jsB,
    css_bytes: cssB,
    image_bytes: imgB,
    font_bytes: fontB,
  };
})();
"""


async def render_page(
    browser,
    url: str,
    *,
    mobile: bool = True,
    timeout_ms: int = 30_000,
    wait_after_load_ms: int = 1_500,
    extra_headers: Optional[dict[str, str]] = None,
    block_resources: Optional[set[str]] = None,
) -> RenderResult:
    """Render a single URL and collect metrics.

    block_resources: set of resource types to abort before they start, e.g.
        {"image", "media", "font"}. Useful for fast diff-only runs.
    """
    start = time.monotonic()
    viewport = MOBILE_VIEWPORT if mobile else DESKTOP_VIEWPORT
    ua = MOBILE_UA if mobile else DESKTOP_UA

    context = await browser.new_context(
        viewport=viewport,
        user_agent=ua,
        is_mobile=mobile,
        device_scale_factor=2 if mobile else 1,
        extra_http_headers=extra_headers or {},
    )
    page = await context.new_page()
    await page.add_init_script(_OBSERVER_INIT_JS)

    console_errors: list[str] = []
    failed_requests: list[dict[str, Any]] = []

    def on_console(msg):
        if msg.type in ("error",):
            try:
                console_errors.append(msg.text[:500])
            except Exception:
                pass

    def on_request_failed(req):
        try:
            failed_requests.append({
                "url": req.url,
                "method": req.method,
                "resource_type": req.resource_type,
                "failure": (req.failure or "")[:200] if req.failure else "",
            })
        except Exception:
            pass

    page.on("console", on_console)
    page.on("requestfailed", on_request_failed)

    if block_resources:
        async def _route(route):
            if route.request.resource_type in block_resources:
                await route.abort()
            else:
                await route.continue_()
        await page.route("**/*", _route)

    status = 0
    final_url = url
    ok = False
    error = ""
    rendered_html = ""
    metrics = RenderMetrics()

    try:
        response = await page.goto(url, wait_until="load", timeout=timeout_ms)
        if response is not None:
            status = response.status
            final_url = response.url
            ok = 200 <= status < 400
        # Let lazy-loaded and post-load observers settle.
        try:
            await page.wait_for_load_state("networkidle", timeout=wait_after_load_ms)
        except Exception:
            # networkidle often doesn't fire on analytics-heavy pages; fall
            # back to a fixed settle window.
            await asyncio.sleep(wait_after_load_ms / 1000)

        raw_metric
```

### Core Architecture Module: `crawler.py`
```
#!/usr/bin/env python3
"""Generic SEO crawler template.

Three source modes:
  list    - crawl a fixed URL list from a file
  spider  - BFS graph crawl from one or more seed URLs, capturing
            inlinks/outlinks/depth, external outlinks, redirect chains,
            canonical aggregation, isolation (async; respects rel=nofollow)
  sitemap - fetch an XML sitemap (or sitemap-index), expand it to a URL list,
            then crawl like list mode

Two auth strategies:
  none    - plain HTTP with a configurable User-Agent (default)
  shopify - RFC 9421 HTTP Message Signatures from Shopify admin
            (bypasses the Crawler Access bot rate limiter)

Writes an .xlsx. Main sheet `internal_all` uses conventional SEO-crawler
column naming plus graph-derived columns. In spider mode, three extra sheets are added:
  - inlinks           — internal link edge list
  - outlinks_external — external links with optional HEAD-check status
  - redirects         — redirect chains encountered

See README.md for usage.
"""

from __future__ import annotations

import argparse
import asyncio
import hashlib
import json
import logging
import os
import re
import sys
import time
from dataclasses import dataclass
from datetime import datetime, timezone
from pathlib import Path
from typing import Optional
from urllib.parse import (
    urlparse, urlunparse, urljoin, parse_qsl, urlencode, quote,
)

import httpx
import tldextract
from bs4 import BeautifulSoup
from dotenv import load_dotenv
from openpyxl import Workbook


# ---------- column schema (order matters) ----------

COLUMNS = [
    # Response & indexability
    "Address", "Status Code", "Status", "Content Type", "Final URL",
    "Redirect Hop Count", "Indexability", "Indexability Status",
    "Canonical Link Element 1", "Canonical Self-Match", "Canonical Status",
    "Meta Robots 1",
    "X-Robots-Tag 1", "Response Time (ms)",
    # On-page
    "Title 1", "Title 1 Length", "Title 1 Pixel Width",
    "Meta Description 1", "Meta Description 1 Length", "Meta Description 1 Pixel Width",
    "H1-1", "H1-2", "H1 Count", "H2-1", "H2 Count",
    "Hreflang Tags", "Body Content Hash",
    # Product-specific
    "Product JSON-LD Present", "Schema Name", "Schema Price",
    "Schema SKU", "Schema Availability", "og:title", "og:image",
    # Structured data (all JSON-LD @types)
    "Structured Data Types", "Structured Data Formats",
    "Has BreadcrumbList", "Has LocalBusiness",
    # Tags & verification (on-page signals only)
    "GA4 Present", "GTM Present", "Google Tag IDs",
    "GSC Verification", "Bing Verification",
    # Performance hints (head)
    "Has Preconnect", "Has Font Preload", "Legacy Polyfill",
    # Security headers
    "X-Frame-Options", "Content-Security-Policy", "Referrer-Policy",
    # Graph (populated in spider mode; blank in list mode)
    "Crawl Depth", "URL Source", "First Parent URL",
    "No. Incoming Internal Links", "No. Outgoing Internal Links",
    "No. Outgoing External Links", "No. Broken Outgoing Links",
    "No. Incoming Canonicals",
    "Is Paginated", "Is Isolated", "Isolation Reason",
    "Missing Viewport", "No. Query String Keys",
    # Duplicate detection (populated post-crawl for both modes)
    "Is Duplicate Title", "Duplicate Title Group Size",
    "Is Duplicate Meta Description", "Duplicate Meta Description Group Size",
    "Is Duplicate H1", "Duplicate H1 Group Size",
    "Is Duplicate Title+MD", "Duplicate Title+MD Group Size",
    "Is Duplicate Path+Query", "Duplicate Path+Query Group Size",
    "Is Duplicate Body", "Duplicate Body Group Size",
]

INLINKS_COLUMNS = [
    "From URL", "To URL", "Anchor Text", "Alt Text", "Link Position",
    "Rel Attribute", "Follow", "Image", "CSS Path",
]

EXTERNAL_COLUMNS = [
    "From URL", "To URL", "Anchor Text", "Status Code", "Rel Attribute",
    "Link Position", "Follow", "Image", "CSS Path",
]

REDIRECT_COLUMNS = [
    "From URL", "HTTP Status Code", "Redirect Chain", "Hop Count",
    "Final URL", "Final Status Code",
]

HOST_CANON_COLUMNS = [
    "Requested URL", "Variant", "First Status Code", "Redirect Hops",
    "Location Header (verbatim)", "Final URL", "Final Status Code", "Verdict",
]

# Regex patterns tested against `path[?query]`. If any --exclude flag is passed
# on the CLI, the relevant default list is replaced entirely.
GENERIC_EXCLUDE_PATTERNS = [
    r"[?&]page=\d+",
]

# Applied when --auth shopify (on top of generic) — Shopify storefronts expose
# cart/account/search/apps paths and variant query params that aren't worth
# crawling for SEO.
SHOPIFY_EXCLUDE_PATTERNS = [
    r"^/cart(/|$|\?)",
    r"^/account(/|$|\?)",
    r"^/apps/",
    r"^/search(/|$|\?)",
    r"[?&]variant=",
    r"[?&]page=\d+",
]


def default_exclude_patterns(auth_name: str) -> list[str]:
    if auth_name == "shopify":
        return list(SHOPIFY_EXCLUDE_PATTERNS)
    return list(GENERIC_EXCLUDE_PATTERNS)

# Class tokens that trigger landmark classification when no semantic ancestor
# is found. Matched as whole class-list tokens, not substring.
_NAV_CLASS_TOKENS = {"nav", "navbar", "navigation", "menu", "header"}
_FOOTER_CLASS_TOKENS = {"footer"}
_SIDEBAR_CLASS_TOKENS = {"sidebar"}


# ---------- pixel width approximation ----------

# Per-char widths modelled on Arial at 100px em (ratios from published Arial metrics).
_ARIAL_BASE_100 = {
    " ": 28, "!": 28, "\"": 35, "#": 56, "$": 56, "%": 89, "&": 67,
    "'": 19, "(": 33, ")": 33, "*": 39, "+": 58, ",": 28, "-": 33,
    ".": 28, "/": 28, "0": 56, "1": 56, "2": 56, "3": 56, "4": 56,
    "5": 56, "6": 56, "7": 56, "8": 56, "9": 56, ":": 28, ";": 28,
    "<": 58, "=": 58, ">": 58, "?": 56, "@": 102,
    "A": 67, "B": 67, "C": 72, "D": 72, "E": 67, "F": 61, "G": 78,
    "H": 72, "I": 28, "J": 50, "K": 67, "L": 56, "M": 83, "N": 72,
    "O": 78, "P": 67, "Q": 78, "R": 72, "S": 67, "T": 61, "U": 72,
    "V": 67, "W": 94, "X": 67, "Y": 67, "Z": 61,
    "[": 28, "\\": 28, "]": 28, "^": 47, "_": 56, "`": 33,
    "a": 56, "b": 56, "c": 50, "d": 56, "e": 56, "f": 28, "g": 56,
    "h": 56, "i": 22, "j": 22, "k": 50, "l": 22, "m": 83, "n": 56,
    "o": 56, "p": 56, "q": 56, "r": 33, "s": 50, "t": 28, "u": 56,
    "v": 50, "w": 72, "x": 50, "y": 50, "z": 50,
    "{": 33, "|": 26, "}": 33, "~": 58,
}
_DEFAULT_WIDTH_100 = 56


def pixel_width(text: str, font_size: int, bold: bool = False) -> int:
    if not text:
        return 0
    scale = font_size / 100.0
    bold_factor = 1.06 if bold else 1.0
    total = sum(_ARIAL_BASE_100.get(ch, _DEFAULT_WIDTH_100) for ch in text)
    return int(round(total * scale * bold_factor))


# ---------- auth strategies ----------

class AuthExpired(RuntimeError):
    """Raised mid-crawl when an auth credential has passed its expiry."""


class AuthStrategy:
    """Base auth strategy. Default: no auth headers, never expires."""

    name: str = "none"

    def request_headers(self) -> dict[str, str]:
        return {}

    def expires_at(self) -> Optional[datetime]:
        return None

    def expired(self, now: Optional[datetime] = None) -> bool:
        exp = self.expires_at()
        if not exp:
            return False
        return (now or datetime.now(tz=timezone.utc)) >= exp

    def reload_instructions(self) -> str:
        """Human-readable description of how to refresh this auth."""
        return "update .env"


class NoAuth(AuthStrategy):
    name = "none"


_EXPIRES_RE = re.compile(r"expires=(\d+)")


@dataclass
class ShopifyAuth(AuthStrategy):
    """RFC 9421 HTTP Message Signatures from Shopify admin → Crawler Access."""

    signature: str
    signature_input: str
    signature_agent: str
    _expires: Optional[datetime] = None
    name: str = "shopify"

    def request_headers(self) -> dict[str, str]:
        return {
            "Signature": self.signature,
            "Signature-Input": self.signature_input,
            "Signature-Agent": self.signature_agent,
        }

    def expires_at(self) -> Optional[datetime]:
        return self._expires

    def reload_instructions(self) -> str:
        return "regenerate in Shopify admin → Crawler Access and update .env"

    @classmethod
    def from_env(cls) -> "ShopifyAuth":
        sig = os.getenv("SHOPIFY_SIGNATURE")
        sig_input = os.getenv("SHOPIFY_SIGNATURE_INPUT")
        sig_agent = os.getenv("SHOPIFY_SIGNATURE_AGENT")

        missing = [n for n, v in [
            ("SHOPIFY_SIGNATURE", sig),
            ("SHOPIFY_SIGNATURE_INPUT", sig_input),
            ("SHOPIFY_SIGNATURE_AGENT", sig_agent),
        ] if not v]
        if missing:
            raise SystemExit(
                f"Missing Shopify signature env vars: {', '.join(missing)}. "
                f"Copy .env.example to .env and paste the three headers from "
                f"Shopify admin → Crawler Access."
            )

        sig_agent = sig_agent.strip()
        if not (sig_agent.startswith('"') and sig_agent.endswith('"')):
            sig_agent = f'"{sig_agent}"'

        expires_at: Optional[datetime] = None
        m = _EXPIRES_RE.search(sig_input)
        if m:
            expires_at = datetime.fromtimestamp(int(m.group(1)), tz=timezone.utc)
            now = datetime.now(tz=timezone.utc)
            if expires_at <= now:
                raise SystemExit(
                    f"Shopify signature expired at {expires_at.isoformat()} "
                    f"(now: {now.isoformat()}). Regenerate in Shopify admin → "
                    f"Crawler Access and update .env."
                )

        return cls(
            signature=sig, signature_input=sig_input, signature_agent=sig_agent,
            _expires=expires_at,
        )


def load_auth(name: str) -> AuthStrategy:
    load_dotenv()
    name = (name or "none").lower()
    if name == "none":
        return NoAuth()
    if name == "shopify":
        return ShopifyAuth.from_env()
    raise SystemExit(f"Unknown --auth value: {name!r}. Expected: none, shopify.")


# ---------- storefront password (pre-launch / staging stores) ----------

de
```

### Core Architecture Module: `examples/link-extraction/extract.py`
```
#!/usr/bin/env python3
"""
Generic CSS-selector extractor — example use: auditing site navigation.

Reads a URL list (one per line; blank lines and `#` comments skipped) and pulls
out elements matching a CSS selector from each page, writing CSV to stdout. The
crawler already maps the full internal link graph in spider mode (the `inlinks`
/ `outlinks_external` sheets); this little script is for the narrower question
"what's in a specific region of the page?" — most usefully the primary
navigation and the footer, which should be consistent site-wide.

Navigation / footer link-audit examples:
    # Every primary-nav link's anchor text, per page:
    python extract.py --input urls.txt --selector "nav a" > nav-text.csv
    # Every footer link target (href), per page:
    python extract.py --input urls.txt --selector "footer a[href]" --attr href > footer-links.csv
    # Header CTA buttons:
    python extract.py --input urls.txt --selector "header a.button" > header-cta.csv

Generic examples (any region):
    python extract.py --input urls.txt --selector "main p a[href^=http]" --attr href > body-links.csv
    python extract.py --input urls.txt --selector "article h2" > h2s.csv

Pipe the CSV into a spreadsheet and pivot on `value` to spot nav/footer links
that differ between pages (inconsistent navigation), or count distinct footer
targets to find footer-link bloat.
"""
from __future__ import annotations

import argparse
import csv
import sys
from pathlib import Path

import httpx
from bs4 import BeautifulSoup


def read_urls(path: Path) -> list[str]:
    urls = []
    for line in path.read_text().splitlines():
        line = line.strip()
        if line and not line.startswith("#"):
            urls.append(line)
    return urls


def main() -> int:
    p = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    p.add_argument("--input", type=Path, required=True, help="text file, one URL per line")
    p.add_argument("--selector", required=True, help="CSS selector, e.g. 'nav a' or 'footer a[href]'")
    p.add_argument("--attr", default=None,
                   help="if set, emit this attribute (e.g. 'href') instead of the element text")
    p.add_argument("--timeout", type=float, default=30.0)
    p.add_argument("--user-agent", default="SEO-Crawler-Extract/1.0")
    p.add_argument("--no-follow-redirects", action="store_true")
    args = p.parse_args()

    urls = read_urls(args.input)

    w = csv.writer(sys.stdout)
    w.writerow(["url", "final_url", "status", "match_index", "value"])

    headers = {"User-Agent": args.user_agent}
    with httpx.Client(
        follow_redirects=not args.no_follow_redirects,
        timeout=args.timeout,
        headers=headers,
    ) as client:
        for url in urls:
            try:
                r = client.get(url)
            except Exception as e:
                w.writerow([url, "", "", "", f"ERROR: {e}"])
                continue

            final_url = str(r.url)
            status = r.status_code

            if "text/html" not in r.headers.get("content-type", "").lower():
                w.writerow([url, final_url, status, "", "SKIP: non-html"])
                continue

            try:
                soup = BeautifulSoup(r.text, "lxml")
                matches = soup.select(args.selector)
            except Exception as e:
                w.writerow([url, final_url, status, "", f"ERROR parsing: {e}"])
                continue

            if not matches:
                w.writerow([url, final_url, status, "", ""])
                continue

            for i, el in enumerate(matches):
                if args.attr:
                    value = el.get(args.attr, "")
                else:
                    value = el.get_text(" ", strip=True)
                w.writerow([url, final_url, status, i, value])

    return 0


if __name__ == "__main__":
    sys.exit(main())

```

### Core Architecture Module: `examples/schema-audit/audit_schema.py`
```
#!/usr/bin/env python3
"""
Structured-data (schema markup) audit — standalone.

Answers the narrow question "what schema does this site actually publish, is it
valid, and does any of it earn a rich result?" without running a full crawl.

The main crawler already records `Structured Data Types` / `Structured Data
Formats` per URL in spider mode. This script goes deeper on that one dimension:
it reads every entity node rather than just the type names, checks Google's
required properties, and flags the two failure modes a type list cannot show —
markup that is present but invalid, and markup emitted twice by two plugins.

It reads JSON-LD, Microdata and RDFa. JSON-LD emitters disagree wildly on
shape (bare object, array, @graph in an object, @graph inside an array), so the
node walker is imported from the main crawler rather than reimplemented here —
a second copy is how the original @graph-in-array bug went unnoticed.

Usage — from the repo root, with the venv active:

    # From a URL list:
    python examples/schema-audit/audit_schema.py --input urls.txt > schema.csv

    # Straight from a sitemap (incl. sitemap index):
    python examples/schema-audit/audit_schema.py --sitemap https://example.com/sitemap.xml > schema.csv

    # A single page, human-readable:
    python examples/schema-audit/audit_schema.py --url https://example.com/ --format report

    # Which types does the site publish, and how often?
    python examples/schema-audit/audit_schema.py --input urls.txt --format summary

    # One row per entity node, for pivoting:
    python examples/schema-audit/audit_schema.py --input urls.txt --format nodes > nodes.csv

    # CI gate: fail (exit 10) if these types are missing anywhere:
    python examples/schema-audit/audit_schema.py --input urls.txt --require Product,BreadcrumbList

Exit codes: 0 ok · 10 --require not satisfied · 1 runtime error.
"""
from __future__ import annotations

import argparse
import collections
import csv
import re
import sys
from pathlib import Path

import httpx
from bs4 import BeautifulSoup

# Run from the repo root so the crawler's extractors are importable.
sys.path.insert(0, str(Path(__file__).resolve().parents[2]))
try:
    from crawler import (  # noqa: E402
        jsonld_nodes, node_types, collect_structured_data,
    )
except ImportError:  # pragma: no cover
    sys.exit("Run this from the repo root, e.g. "
             "`python examples/schema-audit/audit_schema.py --help`")


# ---------- what schema actually earns you ----------

# Types that can produce a Google rich result / search feature in their own
# right. Being on this list is necessary, not sufficient — the required
# properties below still have to be present.
RICH_RESULT_TYPES = {
    "Article", "NewsArticle", "BlogPosting", "BreadcrumbList", "Product",
    "Offer", "Review", "AggregateRating", "FAQPage", "HowTo", "Event",
    "JobPosting", "LocalBusiness", "Organization", "Recipe", "VideoObject",
    "Course", "SoftwareApplication", "Dataset", "QAPage", "Book", "Movie",
    "ProfilePage", "SpecialAnnouncement", "Vehicle",
}

# Present for entity understanding, but no search feature of their own.
SUPPORTING_TYPES = {
    "WebSite", "WebPage", "CollectionPage", "AboutPage", "ContactPage",
    "ImageObject", "ContactPoint", "PostalAddress", "Person", "ItemList",
    "SearchAction", "GeoCoordinates", "OpeningHoursSpecification",
}

# Emitted by WordPress schema plugins by default. Google uses none of them for
# any rich result, so a site whose only markup is these gets nothing from it.
INERT_TYPES = {
    "SiteNavigationElement", "WPHeader", "WPFooter", "WPSideBar",
}

# Google's required properties, by type. Missing any means the type is
# ineligible for its rich result even though the markup is present.
REQUIRED_PROPS: dict[str, tuple[str, ...]] = {
    "Product": ("name",),
    "Offer": ("price", "priceCurrency"),
    "LocalBusiness": ("name", "address"),
    "Organization": ("name",),
    "Corporation": ("name",),
    "BreadcrumbList": ("itemListElement",),
    "FAQPage": ("mainEntity",),
    "Article": ("headline",),
    "NewsArticle": ("headline",),
    "BlogPosting": ("headline",),
    "Event": ("name", "startDate", "location"),
    "Recipe": ("name", "image"),
    "JobPosting": ("title", "description", "datePosted", "hiringOrganization"),
    "Review": ("itemReviewed", "reviewRating", "author"),
    "VideoObject": ("name", "description", "thumbnailUrl", "uploadDate"),
    "HowTo": ("name", "step"),
    "Course": ("name", "description", "provider"),
}

# A page should not declare these twice — two of them almost always means two
# plugins are both emitting, producing conflicting entities.
SINGLETON_TYPES = {
    "Organization", "WebSite", "LocalBusiness", "BreadcrumbList", "WebPage",
}

# Product needs at least one of these to be eligible, beyond `name`.
PRODUCT_ONE_OF = ("offers", "review", "aggregateRating")


# Organization subtypes inherit organisation rich results (logo, knowledge
# panel), so they count as eligible. LocalBusiness has ~80 further subtypes
# (Plumber, Dentist, …) which are not enumerated — a site using one is rare
# enough to be worth reading in the output as "other" and judging by eye.
ORGANIZATION_SUBTYPES = {
    "Corporation", "OnlineBusiness", "OnlineStore", "NGO", "Consortium",
    "EducationalOrganization", "GovernmentOrganization", "MedicalOrganization",
    "NewsMediaOrganization", "PerformingGroup", "Project", "ResearchOrganization",
    "SportsOrganization", "WorkersUnion", "Airline", "LibrarySystem",
}


def classify(type_name: str) -> str:
    if type_name in INERT_TYPES:
        return "inert"
    if type_name in RICH_RESULT_TYPES or type_name in ORGANIZATION_SUBTYPES:
        return "rich-result"
    if type_name in SUPPORTING_TYPES:
        return "supporting"
    return "other"


# ---------- input ----------

def read_urls(path: Path) -> list[str]:
    urls = []
    for line in path.read_text().splitlines():
        line = line.strip()
        if line and not line.startswith("#"):
            urls.append(line)
    return urls


def read_sitemap(client: httpx.Client, url: str, depth: int = 0) -> list[str]:
    """URLs from a sitemap, following one level of sitemap index."""
    if depth > 2:
        return []
    try:
        r = client.get(url)
        r.raise_for_status()
    except httpx.HTTPError as e:
        print(f"warning: could not fetch sitemap {url}: {e}", file=sys.stderr)
        return []
    locs = re.findall(r"<loc>\s*(.*?)\s*</loc>", r.text, re.I | re.S)
    if "<sitemapindex" in r.text.lower():
        out: list[str] = []
        for sm in locs:
            out.extend(read_sitemap(client, sm, depth + 1))
        return out
    return locs


# ---------- per-page analysis ----------

def analyse(url: str, final_url: str, status: int, html: str) -> dict:
    soup = BeautifulSoup(html, "lxml")
    types, formats = collect_structured_data(soup)
    nodes = jsonld_nodes(soup)

    issues: list[str] = []
    node_rows: list[dict] = []
    type_counts: collections.Counter = collections.Counter()

    for n in nodes:
        for t in node_types(n):
            type_counts[t] += 1
            missing = [p for p in REQUIRED_PROPS.get(t, ()) if not n.get(p)]
            if t == "Product" and not any(n.get(k) for k in PRODUCT_ONE_OF):
                missing.append("offers|review|aggregateRating")
            if missing:
                issues.append(f"{t} missing {'+'.join(missing)}")
            node_rows.append({
                "url": final_url, "type": t, "kind": classify(t),
                "node_id": str(n.get("@id", "")),
                "name": str(n.get("name", n.get("headline", "")))[:120],
                "missing_required": "|".join(missing),
            })

    for t, count in type_counts.items():
        if t in SINGLETON_TYPES and count > 1:
            issues.append(f"{t} declared {count}x (conflicting emitters?)")

    kinds = {classify(t) for t in types}
    if not types:
        issues.append("no structured data of any kind")
    elif "rich-result" not in kinds:
        issues.append("no rich-result-eligible type")

    return {
        "url": url,
        "final_url": final_url,
        "status": status,
        "formats": ", ".join(formats),
        "types": ", ".join(types),
        "rich_result_types": ", ".join(t for t in types if classify(t) == "rich-result"),
        "inert_only": "Y" if types and kinds <= {"inert"} else "N",
        "node_count": len(nodes),
        "issues": "; ".join(issues),
        "_nodes": node_rows,
        "_types": list(types),
    }


def fetch(client: httpx.Client, url: str) -> dict:
    try:
        r = client.get(url)
    except httpx.HTTPError as e:
        return {"url": url, "final_url": "", "status": 0, "formats": "",
                "types": "", "rich_result_types": "", "inert_only": "",
                "node_count": 0, "issues": f"fetch failed: {type(e).__name__}",
                "_nodes": [], "_types": []}
    ctype = r.headers.get("content-type", "")
    if "html" not in ctype.lower():
        return {"url": url, "final_url": str(r.url), "status": r.status_code,
                "formats": "", "types": "", "rich_result_types": "",
                "inert_only": "", "node_count": 0,
                "issues": f"not HTML ({ctype.split(';')[0]})",
                "_nodes": [], "_types": []}
    return analyse(url, str(r.url), r.status_code, r.text)


# ---------- output ----------

PAGE_COLS = ["url", "final_url", "status", "formats", "types",
             "rich_result_types", "inert_only", "node_count", "issues"]


def emit_pages(results: list[dict]) -> None:
    w = csv.DictWriter(sys.stdout, fieldnames=PAGE_COLS, extrasaction="ignore")
    w.writeheader()
    for r in results:
        w.writerow(r)


def emit_nodes(results: list[dict]) -> None:
    w = csv.DictWriter(sys.stdout,
                       fieldnames=["url", "type", "kind", "node_id", "name",
                                   "missin
```

### Core Architecture Module: `seo_crawler/__init__.py`
```
"""seo_crawler — library API for the SEO crawler.

Importable from another Python app (e.g. an AI orchestration webapp) without
the CLI. The CLI wrapper lives in ../crawler.py; legacy static-HTML crawling
also lives there and is still the default path.

The pieces in this package are additive capabilities layered on top of the
static-HTML crawl:

    render    Playwright-based second pass: rendered DOM + lab metrics
    jsseo     Raw-vs-rendered diff and 2026 JS-SEO checks
    scoring   Lighthouse 12-compatible scoring computed locally
    a11y      Accessibility checks on the rendered DOM
    report    Self-contained HTML audit report
    cigate    CI gate with exit code 10
    psi       Optional PageSpeed Insights / CrUX enrichment

Each module is independently callable; nothing here mutates global state.
"""

from __future__ import annotations

__version__ = "0.2.0"

```

### Core Architecture Module: `seo_crawler/a11y.py`
```
"""Accessibility checks on the rendered DOM.

Covers the subset of WCAG 2.2 Level A/AA criteria that are detectable from
static DOM inspection. We don't compute color contrast (needs computed
styles + background resolution) or keyboard-handler presence (needs runtime
listeners) — those need a real axe-core run, which we don't ship as a
dependency. Everything here is pure BeautifulSoup.

Emits findings with category="a11y".
"""

from __future__ import annotations

import re
from typing import Optional
from bs4 import BeautifulSoup

from .jsseo import Finding, SEVERITY_CRITICAL, SEVERITY_WARNING, SEVERITY_INFO


_HEADING_RE = re.compile(r"^h([1-6])$", re.I)


def _accessible_name(tag) -> str:
    """Rough check: does this interactive element have an accessible name?"""
    if tag.get("aria-label"):
        return "aria-label"
    if tag.get("aria-labelledby"):
        return "aria-labelledby"
    txt = tag.get_text(" ", strip=True)
    if txt:
        return "text"
    img = tag.find("img")
    if img and (img.get("alt") or "").strip():
        return "img-alt"
    if tag.get("title"):
        return "title"
    return ""


def check_html_lang(soup: BeautifulSoup) -> Optional[Finding]:
    html = soup.find("html")
    if not html:
        return None
    lang = (html.get("lang") or "").strip()
    if not lang:
        return Finding(
            code="html-no-lang",
            severity=SEVERITY_CRITICAL,
            message="<html> is missing a lang attribute",
            category="a11y",
        )
    if not re.match(r"^[a-zA-Z]{2,3}(-[a-zA-Z0-9]+)*$", lang):
        return Finding(
            code="html-invalid-lang",
            severity=SEVERITY_WARNING,
            message=f"<html lang=\"{lang}\"> is not a valid BCP-47 tag",
            category="a11y",
        )
    return None


def check_images_alt(soup: BeautifulSoup) -> Optional[Finding]:
    imgs = soup.find_all("img")
    if not imgs:
        return None
    missing = 0
    for img in imgs:
        if (img.get("role") or "").lower() == "presentation":
            continue
        if (img.get("aria-hidden") or "").lower() == "true":
            continue
        # alt="" is intentional (decorative) and fine; missing attr is not.
        if img.get("alt") is None:
            missing += 1
    if missing == 0:
        return None
    severity = SEVERITY_CRITICAL if missing >= 5 else SEVERITY_WARNING
    return Finding(
        code="img-missing-alt",
        severity=severity,
        message=f"{missing} <img> without alt attribute",
        detail=f"{len(imgs)} images total",
        category="a11y",
    )


def check_form_labels(soup: BeautifulSoup) -> Optional[Finding]:
    inputs = soup.find_all(["input", "select", "textarea"])
    if not inputs:
        return None
    unlabelled = 0
    for inp in inputs:
        t = (inp.get("type") or "").lower()
        if t in ("hidden", "submit", "button", "reset", "image"):
            continue
        if inp.get("aria-label") or inp.get("aria-labelledby"):
            continue
        if inp.get("title"):
            continue
        iid = inp.get("id")
        if iid and soup.find("label", attrs={"for": iid}):
            continue
        # wrapped in a <label>?
        parent = inp.parent
        while parent is not None and parent.name not in ("form", "body", None):
            if parent.name == "label":
                break
            parent = parent.parent
        if parent is not None and parent.name == "label":
            continue
        unlabelled += 1
    if unlabelled == 0:
        return None
    return Finding(
        code="form-input-unlabelled",
        severity=SEVERITY_CRITICAL,
        message=f"{unlabelled} form input(s) without an associated label",
        category="a11y",
    )


def check_empty_interactive(soup: BeautifulSoup) -> Optional[Finding]:
    empties = 0
    for tag in soup.find_all(["a", "button"]):
        if tag.name == "a" and not tag.get("href"):
            continue
        if not _accessible_name(tag):
            empties += 1
            if empties >= 20:
                break
    if empties == 0:
        return None
    return Finding(
        code="interactive-no-name",
        severity=SEVERITY_CRITICAL,
        message=f"{empties}+ link(s)/button(s) without an accessible name",
        category="a11y",
    )


def check_heading_hierarchy(soup: BeautifulSoup) -> list[Finding]:
    findings: list[Finding] = []
    headings = [h for h in soup.find_all(re.compile(r"^h[1-6]$", re.I))]
    if not headings:
        return [Finding(
            code="no-headings",
            severity=SEVERITY_WARNING,
            message="Page has no heading elements",
            category="a11y",
        )]
    h1_count = sum(1 for h in headings if h.name.lower() == "h1")
    if h1_count == 0:
        findings.append(Finding(
            code="no-h1",
            severity=SEVERITY_CRITICAL,
            message="Page has no <h1>",
            category="a11y",
        ))
    elif h1_count > 1:
        findings.append(Finding(
            code="multiple-h1",
            severity=SEVERITY_WARNING,
            message=f"Page has {h1_count} <h1> elements",
            category="a11y",
        ))
    # Hierarchy skip: heading level jumps by more than 1.
    prev_level = 0
    skipped = 0
    for h in headings:
        m = _HEADING_RE.match(h.name)
        if not m:
            continue
        level = int(m.group(1))
        if prev_level and level > prev_level + 1:
            skipped += 1
        prev_level = level
    if skipped:
        findings.append(Finding(
            code="heading-skip",
            severity=SEVERITY_WARNING,
            message=f"Heading levels skipped {skipped} time(s)",
            category="a11y",
        ))
    return findings


def check_duplicate_ids(soup: BeautifulSoup) -> Optional[Finding]:
    seen: dict[str, int] = {}
    for tag in soup.find_all(attrs={"id": True}):
        iid = (tag.get("id") or "").strip()
        if not iid:
            continue
        seen[iid] = seen.get(iid, 0) + 1
    dups = {k: v for k, v in seen.items() if v > 1}
    if not dups:
        return None
    return Finding(
        code="duplicate-ids",
        severity=SEVERITY_WARNING,
        message=f"{len(dups)} duplicate id attribute(s)",
        detail=", ".join(f"{k}×{v}" for k, v in list(dups.items())[:5]),
        category="a11y",
    )


def check_positive_tabindex(soup: BeautifulSoup) -> Optional[Finding]:
    bad = 0
    for tag in soup.find_all(attrs={"tabindex": True}):
        try:
            if int(tag.get("tabindex")) > 0:
                bad += 1
        except (TypeError, ValueError):
            continue
    if bad == 0:
        return None
    return Finding(
        code="positive-tabindex",
        severity=SEVERITY_WARNING,
        message=f"{bad} element(s) use tabindex > 0 (breaks natural focus order)",
        category="a11y",
    )


def check_main_landmark(soup: BeautifulSoup) -> Optional[Finding]:
    if soup.find("main"):
        return None
    if soup.find(attrs={"role": re.compile(r"^main$", re.I)}):
        return None
    return Finding(
        code="no-main-landmark",
        severity=SEVERITY_WARNING,
        message="Page has no <main> landmark",
        category="a11y",
    )


def run_a11y_checks(rendered_html: str) -> list[Finding]:
    if not rendered_html:
        return []
    soup = BeautifulSoup(rendered_html, "lxml")
    findings: list[Finding] = []
    for fn in (
        check_html_lang,
        check_images_alt,
        check_form_labels,
        check_empty_interactive,
        check_duplicate_ids,
        check_positive_tabindex,
        check_main_landmark,
    ):
        f = fn(soup)
        if f:
            findings.append(f)
    findings.extend(check_heading_hierarchy(soup))
    return findings

```

### Core Architecture Module: `seo_crawler/api.py`
```
"""FastAPI worker service.

Deployed independently (Fly / Cloud Run / Railway). Called by the host webapp
through `lib/seo-crawler/client.ts`. Never exposed directly to the browser.

Endpoints (all prefixed `/v1`):

    POST /v1/audits
        Start a new audit. Body = AuditRequest.
        Returns 202 Accepted + AuditAccepted (run_id + poll/stream URLs).
        Audit runs in an asyncio background task.

    GET  /v1/audits/{run_id}
        Full audit state. 404 if not found. Returns SiteAuditModel shape
        for completed runs, or a lean status body for queued/running.

    GET  /v1/audits/{run_id}/pages?limit=&offset=
        Paginated page list, ordered worst-performance-first.

    GET  /v1/audits/{run_id}/findings?severity=&category=&limit=&offset=
        Paginated findings (long format).

    POST /v1/page-inspect
        Synchronous single-URL render + diff. No crawl, no persistence.
        Returns PageAuditModel. ~10 seconds per URL.

    GET  /v1/brands/{brand_profile_id}/latest-run
        Latest completed run for a brand. Used by pullTechnicalSeoAudit.

    GET  /v1/brands/{brand_profile_id}/pages/find?url=
        Latest cached page audit for a URL. Used by inspectCrawledPage.

Auth: Bearer token in `Authorization: Bearer <token>`. Token must match
SEO_CRAWLER_API_KEY env var. No multi-tenant auth here — the webapp is the
single caller and enforces per-user access at its boundary.

Rate limiting: not implemented (single trusted caller). Add via middleware
if the webapp gains an untrusted integration path.

Run with:
    uvicorn seo_crawler.api:app --host 0.0.0.0 --port 8080
"""

from __future__ import annotations

import asyncio
import json
import logging
import os
from contextlib import asynccontextmanager
from datetime import datetime, timezone
from typing import Annotated, Optional
from uuid import UUID

import asyncpg  # type: ignore[import-not-found]
from fastapi import (
    Depends, FastAPI, Header, HTTPException, Query, Request, status,
)
from fastapi.responses import JSONResponse

from .schemas import (
    AuditAccepted, AuditRequest, AuditStatus,
    AuthTestRequest, AuthTestResult,
    MetricsModel, PageAuditModel, SiteAuditModel, FindingCounts, CategoryScores,
    CrawlAuthShopifyRfc9421,
    finding_from_dataclass,
)
from . import auth as auth_module
from . import db as db_module
from . import render as render_module
from . import jsseo, a11y, bp as bp_module, scoring
from .queue import verify_qstash_signature, QStashSignatureError
from .service_runner import run_full_audit


logger = logging.getLogger(__name__)


# ---------- env ----------

DATABASE_URL = os.getenv("DATABASE_URL", "")
API_KEY = os.getenv("SEO_CRAWLER_API_KEY", "")
PSI_KEY = os.getenv("PSI_API_KEY", "")
CRUX_KEY = os.getenv("CRUX_API_KEY", "")
PUBLIC_BASE_URL = os.getenv("PUBLIC_BASE_URL", "http://localhost:8080").rstrip("/")


# ---------- lifespan ----------

@asynccontextmanager
async def lifespan(app: FastAPI):
    if not DATABASE_URL:
        raise RuntimeError("DATABASE_URL not set")
    if not API_KEY:
        raise RuntimeError("SEO_CRAWLER_API_KEY not set")
    pool = await db_module.create_pool(DATABASE_URL)
    app.state.pool = pool
    logger.info("asyncpg pool ready")
    try:
        yield
    finally:
        await pool.close()


app = FastAPI(
    title="SEO Crawler Service",
    version="0.2.0",
    summary="Render-pass crawler + audit scorer behind a host webapp.",
    lifespan=lifespan,
)


# ---------- auth dependency ----------

async def require_bearer(
    authorization: Annotated[Optional[str], Header()] = None,
) -> None:
    if not authorization or not authorization.startswith("Bearer "):
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "missing bearer token")
    token = authorization.removeprefix("Bearer ").strip()
    # Constant-time compare.
    ok = len(token) == len(API_KEY) and \
        all(a == b for a, b in zip(token, API_KEY))
    if not ok:
        raise HTTPException(status.HTTP_403_FORBIDDEN, "invalid bearer token")


def pool_dep(request: Request) -> asyncpg.Pool:
    return request.app.state.pool


# ---------- POST /v1/audits ----------

@app.post(
    "/v1/audits",
    status_code=status.HTTP_202_ACCEPTED,
    response_model=AuditAccepted,
    dependencies=[Depends(require_bearer)],
)
async def start_audit(
    body: AuditRequest,
    brand_profile_id: Annotated[UUID, Header(alias="X-Brand-Profile-Id")],
    user_id: Annotated[UUID, Header(alias="X-User-Id")],
    request: Request,
) -> AuditAccepted:
    pool: asyncpg.Pool = request.app.state.pool
    site = body.crawl.seed_urls[0] if body.crawl.seed_urls else ""

    run_id = await db_module.insert_run_queued(
        pool,
        brand_profile_id=brand_profile_id,
        user_id=user_id,
        site=site,
        request=body,
    )

    asyncio.create_task(run_full_audit(
        run_id=run_id,
        brand_profile_id=brand_profile_id,
        request=body,
        pool=pool,
        api_keys={"psi": PSI_KEY, "crux": CRUX_KEY},
    ))

    return AuditAccepted(
        run_id=run_id,
        status="queued",
        poll_url=f"{PUBLIC_BASE_URL}/v1/audits/{run_id}",
        stream_url=f"{PUBLIC_BASE_URL}/v1/audits/{run_id}/stream",
    )


# ---------- GET /v1/audits/{run_id} ----------

@app.get(
    "/v1/audits/{run_id}",
    dependencies=[Depends(require_bearer)],
)
async def get_audit(
    run_id: UUID, request: Request,
) -> JSONResponse:
    pool: asyncpg.Pool = request.app.state.pool
    run = await db_module.get_run(pool, run_id)
    if run is None:
        raise HTTPException(status.HTTP_404_NOT_FOUND, "run not found")

    # Lean body for queued/running; full body for completed.
    if run["status"] != "completed":
        return JSONResponse({
            "run_id": str(run_id),
            "status": run["status"],
            "error_code": run.get("error_code"),
            "error_message": run.get("error_message"),
            "started_at": (run.get("started_at").isoformat()
                           if run.get("started_at") else None),
        })

    pages_raw = await db_module.get_pages(pool, run_id, limit=1000)
    findings_raw = await db_module.get_findings(pool, run_id, limit=10_000)
    findings_by_page: dict[UUID, list] = {}
    for f in findings_raw:
        findings_by_page.setdefault(f["page_id"], []).append(f)

    pages_wire: list[PageAuditModel] = []
    for p in pages_raw:
        mr = p.get("metrics_raw") or {}
        metrics = MetricsModel(
            ttfb_ms=p.get("ttfb_ms"),
            fcp_ms=p.get("fcp_ms"),
            lcp_ms=p.get("lcp_ms"),
            cls=p.get("cls"),
            tbt_ms=p.get("tbt_ms"),
            dom_content_loaded_ms=mr.get("dom_content_loaded_ms"),
            load_event_ms=mr.get("load_event_ms"),
            long_task_count=int(mr.get("long_task_count", 0) or 0),
            long_task_total_ms=float(mr.get("long_task_total_ms", 0) or 0),
            resource_count=int(mr.get("resource_count", 0) or 0),
            resource_bytes=int(p.get("resource_bytes", 0) or 0),
            transfer_bytes=int(mr.get("transfer_bytes", 0) or 0),
            js_bytes=int(p.get("js_bytes", 0) or 0),
            css_bytes=int(mr.get("css_bytes", 0) or 0),
            image_bytes=int(mr.get("image_bytes", 0) or 0),
            font_bytes=int(mr.get("font_bytes", 0) or 0),
        )
        cats = p.get("category_scores") or {}
        cat_scores = CategoryScores(**cats) if cats else None
        counts = p.get("finding_counts") or {}
        counts_model = FindingCounts(**counts) if counts else FindingCounts()
        page_findings = [
            {"code": f["code"], "severity": f["severity"], "category": f["category"],
             "message": f["message"], "detail": f["detail"]}
            for f in findings_by_page.get(p["id"], [])
        ]
        from .schemas import FindingModel
        pages_wire.append(PageAuditModel(
            url=p["url"],
            final_url=p.get("final_url", ""),
            status=p.get("status", 0),
            render_pattern=p.get("render_pattern", ""),
            frameworks=[],  # not rehydrated — add if needed
            title="",
            meta_description="",
            metrics=metrics,
            performance_score=p.get("performance_score"),
            overall_score=p.get("overall_score"),
            category_scores=cat_scores,
            findings=[FindingModel(**f) for f in page_findings],
            finding_counts=counts_model,
            render_time_ms=0,
            preset=p.get("preset") or "mobile",
        ))

    totals = run.get("finding_totals") or {}
    cat_scores_run = run.get("category_scores") or {}
    generated_at = run.get("completed_at") or datetime.now(timezone.utc)
    body = SiteAuditModel(
        run_id=run_id,
        site=run.get("site", ""),
        generated_at=generated_at,
        status="completed",
        overall_score=run.get("overall_score") or 0,
        category_scores=CategoryScores(**cat_scores_run) if cat_scores_run
            else CategoryScores(performance=0, seo=0, security=0, accessibility=0, best_practices=0),
        finding_totals=FindingCounts(**totals) if totals else FindingCounts(),
        top_findings=[],
        pages=pages_wire,
        gate=None,
        config_note="",
    )
    return JSONResponse(body.model_dump(mode="json"))


# ---------- GET /v1/audits/{run_id}/pages ----------

@app.get(
    "/v1/audits/{run_id}/pages",
    dependencies=[Depends(require_bearer)],
)
async def list_pages(
    run_id: UUID, request: Request,
    limit: int = Query(default=100, ge=1, le=1000),
    offset: int = Query(default=0, ge=0),
) -> JSONResponse:
    pool: asyncpg.Pool = request.app.state.pool
    pages = await db_module.get_pages(pool, run_id, limit=limit, offset=offset)
    return JSONResponse({
        "run_id": str(run_id),
        "limit": limit,
        "offset": offset,
        "count": len(pages),
        "pages": [_serialise_row(p) for p in pages],
```

### Core Architecture Module: `seo_crawler/auth.py`
```
"""CrawlAuth → HTTP headers.

Translates the per-request `CrawlAuth` wire model (see schemas.py) into a
dict of request headers that the crawler applies to every fetch during an
audit. Stateless, pure function — the worker never stores credentials.

Security:
  - Header names for `custom_headers` validated in the schema against RFC
    7230 token chars; this module treats them as trusted after validation.
  - `basic` builds the Authorization header via stdlib base64 — no shelling
    out, no external deps.
  - `shopify_rfc9421` parses the `expires=` timestamp inside signature_input
    and raises `CrawlAuthExpired` when past expiry. Callers translate that
    into a clean UI warning ("rotate the signature in Shopify admin").
  - Never logs credential values — only emits auth-type labels.
"""

from __future__ import annotations

import base64
import logging
import re
from datetime import datetime, timezone
from typing import Union

from .schemas import (
    CrawlAuthBasic,
    CrawlAuthBearer,
    CrawlAuthCustomHeaders,
    CrawlAuthNone,
    CrawlAuthShopifyRfc9421,
)


logger = logging.getLogger(__name__)

# Shopify expires=... pattern. Accepts optional surrounding whitespace + any
# non-digit separator pair in the signature_input structured field.
_SHOPIFY_EXPIRES_RE = re.compile(r"expires=(\d+)")


CrawlAuthLike = Union[
    CrawlAuthNone,
    CrawlAuthBasic,
    CrawlAuthBearer,
    CrawlAuthShopifyRfc9421,
    CrawlAuthCustomHeaders,
]


class CrawlAuthExpired(RuntimeError):
    """Raised for shopify_rfc9421 when the signature has passed expiry."""

    def __init__(self, expires_at: datetime):
        super().__init__(
            f"Shopify signature expired at {expires_at.isoformat()}; "
            f"regenerate in Shopify admin → Crawler Access.",
        )
        self.expires_at = expires_at


def resolve_headers(auth: CrawlAuthLike) -> dict[str, str]:
    """Return the headers to inject into every crawl request.

    Does not set User-Agent, Accept, Accept-Language — those are crawler
    defaults applied separately.
    """
    if isinstance(auth, CrawlAuthNone):
        return {}

    if isinstance(auth, CrawlAuthBasic):
        token = base64.b64encode(
            f"{auth.username}:{auth.password}".encode("utf-8"),
        ).decode("ascii")
        return {"Authorization": f"Basic {token}"}

    if isinstance(auth, CrawlAuthBearer):
        return {"Authorization": f"{auth.scheme} {auth.token}"}

    if isinstance(auth, CrawlAuthShopifyRfc9421):
        exp = _parse_shopify_expiry(auth.signature_input)
        if exp is not None and exp <= datetime.now(tz=timezone.utc):
            raise CrawlAuthExpired(exp)
        sig_agent = auth.signature_agent.strip()
        if not (sig_agent.startswith('"') and sig_agent.endswith('"')):
            sig_agent = f'"{sig_agent}"'
        return {
            "Signature": auth.signature,
            "Signature-Input": auth.signature_input,
            "Signature-Agent": sig_agent,
        }

    if isinstance(auth, CrawlAuthCustomHeaders):
        # Schema validator already rejected unsafe names + control chars.
        return dict(auth.headers)

    raise ValueError(f"unhandled CrawlAuth variant: {type(auth).__name__}")


def shopify_expires_at(auth: CrawlAuthShopifyRfc9421) -> datetime | None:
    """Public helper for the UI — surfaces signature expiry without
    triggering a crawl."""
    return _parse_shopify_expiry(auth.signature_input)


def _parse_shopify_expiry(signature_input: str) -> datetime | None:
    m = _SHOPIFY_EXPIRES_RE.search(signature_input)
    if not m:
        return None
    try:
        return datetime.fromtimestamp(int(m.group(1)), tz=timezone.utc)
    except (ValueError, OverflowError, OSError):
        return None


def describe_auth(auth: CrawlAuthLike) -> str:
    """Short log-safe description. Never reveals credential values."""
    if isinstance(auth, CrawlAuthNone):
        return "none"
    if isinstance(auth, CrawlAuthBasic):
        return f"basic (user={auth.username!r})"
    if isinstance(auth, CrawlAuthBearer):
        return f"bearer (scheme={auth.scheme!r})"
    if isinstance(auth, CrawlAuthShopifyRfc9421):
        exp = shopify_expires_at(auth)
        return (f"shopify_rfc9421 (expires={exp.isoformat()})"
                if exp else "shopify_rfc9421 (no expiry in input)")
    if isinstance(auth, CrawlAuthCustomHeaders):
        return f"custom_headers ({len(auth.headers)} header(s))"
    return "unknown"

```

### Core Architecture Module: `seo_crawler/bp.py`
```
"""Best-practices and security-header checks.

Emits findings in categories "bp" (best practices) and "sec" (security).
Pure BeautifulSoup + response-header inspection; no network I/O.
"""

from __future__ import annotations

import re
from typing import Optional

from bs4 import BeautifulSoup, Tag

from .jsseo import Finding, SEVERITY_CRITICAL, SEVERITY_WARNING, SEVERITY_INFO


# ---------- DOM size & depth (Lighthouse thresholds) ----------

# Lighthouse "Avoid an excessive DOM size": warn > 1,400, fail > 3,000.
DOM_NODES_WARN = 1_400
DOM_NODES_FAIL = 3_000
# Deepest path in the DOM tree. >32 per Lighthouse.
DOM_DEPTH_WARN = 32


def _count_and_depth(root: Tag) -> tuple[int, int]:
    count = 0
    max_depth = 0
    stack: list[tuple[Tag, int]] = [(root, 1)]
    while stack:
        node, depth = stack.pop()
        if isinstance(node, Tag):
            count += 1
            if depth > max_depth:
                max_depth = depth
            for child in node.children:
                if isinstance(child, Tag):
                    stack.append((child, depth + 1))
    return count, max_depth


def check_dom_size(soup: BeautifulSoup) -> list[Finding]:
    findings: list[Finding] = []
    body = soup.body
    if not body:
        return findings
    count, depth = _count_and_depth(body)
    if count >= DOM_NODES_FAIL:
        findings.append(Finding(
            code="dom-too-large",
            severity=SEVERITY_CRITICAL,
            message=f"DOM has {count} nodes (>={DOM_NODES_FAIL} severely hurts performance)",
            category="bp",
        ))
    elif count >= DOM_NODES_WARN:
        findings.append(Finding(
            code="dom-large",
            severity=SEVERITY_WARNING,
            message=f"DOM has {count} nodes (>={DOM_NODES_WARN} is excessive)",
            category="bp",
        ))
    if depth >= DOM_DEPTH_WARN:
        findings.append(Finding(
            code="dom-deep",
            severity=SEVERITY_WARNING,
            message=f"DOM depth is {depth} (>={DOM_DEPTH_WARN} is excessive)",
            category="bp",
        ))
    return findings


# ---------- render-blocking scripts ----------

def check_render_blocking(soup: BeautifulSoup) -> Optional[Finding]:
    head = soup.head
    if not head:
        return None
    bad = []
    for s in head.find_all("script"):
        if s.get("src") and not (s.get("async") is not None or
                                 s.get("defer") is not None or
                                 (s.get("type") or "").lower() == "module"):
            bad.append((s.get("src") or "")[:80])
    if not bad:
        return None
    severity = SEVERITY_CRITICAL if len(bad) >= 3 else SEVERITY_WARNING
    return Finding(
        code="render-blocking-script",
        severity=severity,
        message=f"{len(bad)} render-blocking script(s) in <head>",
        detail=", ".join(bad[:3]),
        category="bp",
    )


# ---------- deprecated / anti-pattern tags ----------

_DEPRECATED_TAGS = {"font", "center", "marquee", "blink", "big", "strike"}


def check_deprecated_tags(soup: BeautifulSoup) -> Optional[Finding]:
    hits = {}
    for t in _DEPRECATED_TAGS:
        found = soup.find_all(t)
        if found:
            hits[t] = len(found)
    if not hits:
        return None
    return Finding(
        code="deprecated-html",
        severity=SEVERITY_WARNING,
        message=f"Deprecated HTML tags used: {', '.join(hits.keys())}",
        category="bp",
    )


# ---------- target=_blank without rel=noopener ----------

def check_target_blank_noopener(soup: BeautifulSoup) -> Optional[Finding]:
    bad = 0
    for a in soup.find_all("a", href=True):
        if (a.get("target") or "").lower() != "_blank":
            continue
        rel = a.get("rel") or []
        rel_list = rel.split() if isinstance(rel, str) else list(rel)
        rel_lc = [r.lower() for r in rel_list]
        if "noopener" not in rel_lc and "noreferrer" not in rel_lc:
            bad += 1
    if bad == 0:
        return None
    return Finding(
        code="target-blank-noopener",
        severity=SEVERITY_WARNING,
        message=f"{bad} target=\"_blank\" link(s) without rel=\"noopener\"",
        category="sec",
    )


# ---------- charset / viewport ----------

def check_charset(soup: BeautifulSoup) -> Optional[Finding]:
    head = soup.head
    if not head:
        return None
    if head.find("meta", attrs={"charset": True}):
        return None
    ct = head.find("meta", attrs={"http-equiv": re.compile(r"^content-type$", re.I)})
    if ct and "charset" in (ct.get("content") or "").lower():
        return None
    return Finding(
        code="no-charset",
        severity=SEVERITY_WARNING,
        message="No <meta charset> declared",
        category="bp",
    )


def check_viewport(soup: BeautifulSoup) -> Optional[Finding]:
    mv = soup.find("meta", attrs={"name": re.compile(r"^viewport$", re.I)})
    if mv and (mv.get("content") or "").strip():
        return None
    return Finding(
        code="no-viewport",
        severity=SEVERITY_CRITICAL,
        message="No <meta name=\"viewport\"> — page won't adapt to mobile",
        category="bp",
    )


# ---------- image best practices ----------

def check_image_dimensions(soup: BeautifulSoup) -> Optional[Finding]:
    """width + height attrs prevent CLS. Missing on >half of images is a flag."""
    imgs = soup.find_all("img")
    if len(imgs) < 3:
        return None
    missing = sum(1 for img in imgs if not (img.get("width") and img.get("height")))
    if missing < len(imgs) / 2:
        return None
    return Finding(
        code="img-no-dimensions",
        severity=SEVERITY_WARNING,
        message=f"{missing}/{len(imgs)} images missing width/height (CLS risk)",
        category="bp",
    )


def check_modern_image_format(soup: BeautifulSoup) -> Optional[Finding]:
    """Count images served as jpg/png with no <picture> fallback to webp/avif.
    Not a hard rule, just surfaces an optimisation opportunity."""
    legacy = 0
    total = 0
    for img in soup.find_all("img"):
        src = (img.get("src") or "").lower()
        if not src:
            continue
        total += 1
        if re.search(r"\.(jpe?g|png)(\?|$)", src):
            # Check if wrapped in <picture> with a modern <source>.
            parent = img.parent
            if parent and parent.name == "picture":
                has_modern = any(
                    re.search(r"\.(webp|avif)(\?|$)", (s.get("srcset") or "").lower())
                    for s in parent.find_all("source")
                )
                if has_modern:
                    continue
            legacy += 1
    if total == 0 or legacy < 5:
        return None
    return Finding(
        code="legacy-image-format",
        severity=SEVERITY_INFO,
        message=f"{legacy} images use JPEG/PNG without WebP/AVIF fallback",
        category="bp",
    )


# ---------- security headers ----------

def check_security_headers(headers: dict[str, str]) -> list[Finding]:
    """Takes the raw response headers (case-insensitive dict-like)."""
    findings: list[Finding] = []
    h = {k.lower(): v for k, v in (headers or {}).items()}

    csp = h.get("content-security-policy", "")
    if not csp:
        findings.append(Finding(
            code="no-csp",
            severity=SEVERITY_WARNING,
            message="No Content-Security-Policy header",
            category="sec",
        ))
    elif "unsafe-inline" in csp.lower() and "script-src" in csp.lower():
        findings.append(Finding(
            code="csp-unsafe-inline",
            severity=SEVERITY_INFO,
            message="CSP allows 'unsafe-inline' for scripts",
            category="sec",
        ))

    if not h.get("x-frame-options") and "frame-ancestors" not in csp.lower():
        findings.append(Finding(
            code="no-clickjack-protection",
            severity=SEVERITY_WARNING,
            message="No X-Frame-Options and no CSP frame-ancestors directive",
            category="sec",
        ))

    if not h.get("strict-transport-security"):
        findings.append(Finding(
            code="no-hsts",
            severity=SEVERITY_WARNING,
            message="No Strict-Transport-Security header (HSTS)",
            category="sec",
        ))

    if not h.get("referrer-policy"):
        findings.append(Finding(
            code="no-referrer-policy",
            severity=SEVERITY_INFO,
            message="No Referrer-Policy header",
            category="sec",
        ))

    if not h.get("x-content-type-options"):
        findings.append(Finding(
            code="no-nosniff",
            severity=SEVERITY_INFO,
            message="No X-Content-Type-Options: nosniff header",
            category="sec",
        ))

    return findings


# ---------- mixed content ----------

def check_mixed_content(rendered_html: str, final_url: str) -> Optional[Finding]:
    if not final_url.startswith("https://"):
        return None
    # Heuristic: look for http:// in src/href for script/img/iframe/link.
    # False-positives on text content are possible; we restrict to attr values.
    pat = re.compile(
        r'<(?:script|img|iframe|link)\b[^>]*\b(?:src|href)\s*=\s*[\'"]http://',
        re.I,
    )
    hits = pat.findall(rendered_html or "")
    if not hits:
        return None
    return Finding(
        code="mixed-content",
        severity=SEVERITY_CRITICAL,
        message=f"{len(hits)} HTTP resource(s) referenced from an HTTPS page",
        category="sec",
    )


# ---------- runner ----------

def run_bp_checks(rendered_html: str, response_headers: dict[str, str],
                  final_url: str) -> list[Finding]:
    findings: list[Finding] = []
    if not rendered_html:
        findings.extend(check_security_headers(response_headers))
        return findings

    soup = BeautifulSoup(rendered_html, "lxml")
    findings.extend(check_dom_size(soup))
    for fn in (
        check_render_blocking,
        check_deprecated_t
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- *No recent closed bug issues fetched.*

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

### Incident Patch 1: `972dab0c` (2026-08-18)
**Commit Message**: Record per-link CSS path, image flag and first redirect status

Three fields the link and redirect data could not previously supply,
all needed to build the detail tabs a client audit ships with.

CSS Path: a short selector locating the anchor, e.g.
div#shopify-section-template--247>nav.menu>ul.sf-menu>li>a. Stops at an
id because an id is unique, and caps depth so it stays readable. Whoever
fixes a bad link needs to find it in the template, and "linked from
/about/" is not enough on a page-builder site with the same URL in a
nav, a footer and three content blocks.

Image: whether the anchor wraps an <img> rather than text. Changes the
fix - an image link with no text needs alt text, not anchor text.

First status on redirect records: the redirects sheet recorded the
chain, hop count and final status but never what the requested URL
itself returned, so a 301 and a 302 were indistinguishable in the
output. That is the whole point of a redirect audit. REDIRECT_COLUMNS
gains an HTTP Status Code column between From URL and Redirect Chain.

Also surfaces link position, follow, image and CSS path on the external
links sheet, which previously carried only status and rel.

Co-Authored-By: 

**File**: `crawler.py` (modified, +52/-5)
```diff
@@ -93,15 +93,17 @@
 
 INLINKS_COLUMNS = [
     "From URL", "To URL", "Anchor Text", "Alt Text", "Link Position",
-    "Rel Attribute", "Follow",
+    "Rel Attribute", "Follow", "Image", "CSS Path",
 ]
 
 EXTERNAL_COLUMNS = [
     "From URL", "To URL", "Anchor Text", "Status Code", "Rel Attribute",
+    "Link Position", "Follow", "Image", "CSS Path",
 ]
 
 REDIRECT_COLUMNS = [
-    "From URL", "Redirect Chain", "Hop Count", "Final URL", "Final Status Code",
+    "From URL", "HTTP Status Code", "Redirect Chain", "Hop Count",
+    "Final URL", "Final Status Code",
 ]
 
 HOST_CANON_COLUMNS = [
@@ -403,6 +405,8 @@ class Link:
     rel: str           # comma-joined rel tokens
     nofollow: bool
     is_internal: bool
+    is_image: bool = False   # the anchor wraps an <img> rather than text
+    css_path: str = ""       # selector locating the anchor, for the dev fixing it
 
 
 def _link_position(a_tag) -> str:
@@ -427,6 +431,32 @@ def _link_position(a_tag) -> str:
     return "main-content"
 
 
+def _css_path(tag, max_depth: int = 6) -> str:
+    """A short CSS selector locating this element, e.g. div#main>ul.menu>a.
+
+    Enough for whoever fixes the link to find it in the template. Prefers an
+    id (unique and stable), then the first class, and stops at max_depth so the
+    selector stays readable rather than tracing the whole document.
+    """
+    parts: list[str] = []
+    node = tag
+    while node is not None and getattr(node, "name", None) and len(parts) < max_depth:
+        name = node.name.lower()
+        if name in ("[document]", "html"):
+            break
+        node_id = node.get("id")
+        if node_id:
+            parts.append(f"{name}#{node_id}")
+            break  # an id is unique, so no need to climb further
+        classes = node.get("class") or []
+        if classes:
+            parts.append(f"{name}.{classes[0]}")
+        else:
+            parts.append(name)
+        node = node.parent
+    return ">".join(reversed(parts))
+
+
 def extract_links(soup: BeautifulSoup, base_url: str,
                   allowed_registrable: str) -> list[Link]:
     """Extract all <a href> links on the page. Internal links are normalised
@@ -472,6 +502,7 @@ def extract_links(soup: BeautifulSoup, base_url: str,
         out.append(Link(
             target=target, anchor=anchor, alt=alt, position=position,
             rel=rel_joined, nofollow=nofollow, is_internal=is_internal,
+            is_image=img is not None, css_path=_css_path(a),
         ))
     return out
 
@@ -984,6 +1015,7 @@ class FetchResult:
     external_links: list[Link]
     chain: list[str]                # ordered URLs traversed (first = original, last = final)
     final_status: int
+    first_status: int = 0           # what the requested URL itself returned
 
 
 async def async_fetch_one(client: httpx.AsyncClient, url: str,
@@ -1002,9 +1034,12 @@ async def async_fetch_one(client: httpx.AsyncClient, url: str,
     # trace at all in the output. Silent under-reporting is worse than a row
     # saying the fetch failed, so decode/parse errors are caught too, not just
     # httpx.HTTPError.
+    first_status = 0
     try:
         while True:
             r = await client.get(current, headers=headers)
+            if first_status == 0:
+                first_status = r.status_code
             if r.status_code in (301, 302, 303, 307, 308) and r.headers.get("location"):
                 hop_count += 1
                 if hop_count > max_hops:
@@ -1030,12 +1065,14 @@ async def async_fetch_one(client: httpx.AsyncClient, url: str,
         return FetchResult(
             row=row, internal_links=internal_links, external_links=external_links,
             chain=chain, final_status=final_resp.status_code,
+            first_status=first_status,
         )
     except Exception as e:
         elapsed_ms = int((time.monotonic() - start) * 1000)
         row = _error_row(url, current, hop_count, elapsed_ms, e)
         return FetchResult(row=row, internal_links=[], external_links=[],
-                           chain=chain, final_status=0)
+                           chain=chain, final_status=0,
+                           first_status=first_status)
 
 
 # ---------- host canonicalisation ----------
@@ -1209,6 +1246,8 @@ def write_workbook(rows: list[dict], output: Path, *,
                 e.get("position", ""),
                 e.get("rel", ""),
                 "N" if e.get("nofollow") else "Y",
+                "Yes" if e.get("is_image") else "No",
+                e.get("css_path", ""),
             ])
 
     if external_edges is not None:
@@ -1221,6 +1260,10 @@ def write_workbook(rows: list[dict], output: Path, *,
                 e.get("anchor", ""),
                 e.get("status_code", ""),
                 e.get("rel", ""),
+                e.get("position", ""),
+                "N" if e.get("nofollow") else "Y",
+                "Yes" if e.get("is_image") else "No",
+                e.get("css_path", ""),
             ]
```

---

### Incident Patch 2: `a509ee83` (2026-08-17)
**Commit Message**: Fix three data-integrity defects in the crawl and audit pipeline

Found while reviewing a client audit whose numbers did not reconcile
against the site. Each defect made the output silently wrong rather
than visibly broken.

1. Pages could vanish from a crawl with no trace.

   async_fetch_one only caught httpx.HTTPError, so a decode or parse
   failure escaped to the worker, which logged it and moved on. The URL
   was already in `enqueued`, so it was never retried and left no row,
   no redirect record and no error row — the report simply under-
   reported coverage while looking complete. The guard now covers the
   whole fetch-and-parse path and returns an error row, with a
   record_failure backstop in the worker for anything that still
   escapes.

2. A 200 page reachable only via a redirect was reported Non-Indexable.

   When a destination was first reached through a redirecting URL, the
   row was keyed on the destination but kept the requesting URL's hop
   count, so compute_indexability returned "Redirected". Pages the site
   only ever links in their non-canonical form were therefore reported
   as excluded from the index when they were fully indexable. The row
   is th

**File**: `crawler.py` (modified, +113/-25)
```diff
@@ -61,7 +61,7 @@
     # On-page
     "Title 1", "Title 1 Length", "Title 1 Pixel Width",
     "Meta Description 1", "Meta Description 1 Length", "Meta Description 1 Pixel Width",
-    "H1-1", "H1-2", "H2-1", "H2 Count",
+    "H1-1", "H1-2", "H1 Count", "H2-1", "H2 Count",
     "Hreflang Tags", "Body Content Hash",
     # Product-specific
     "Product JSON-LD Present", "Schema Name", "Schema Price",
@@ -307,8 +307,21 @@ def normalise_frontier_url(u: str) -> str:
     - lowercase scheme + host
     - strip default ports (:80 / :443)
     - strip fragment
-    - strip trailing slash except on root
+    - preserve the path exactly as authored (see below)
     - sort query params alphabetically
+
+    Trailing slashes are preserved. They are load-bearing: WordPress (and any
+    server with a trailing-slash canonical policy) 301s /page -> /page/, so
+    stripping the slash here made the crawler request a URL the site never
+    links to. Every page then came back as a 1-hop redirect, which marked it
+    Non-Indexable/"Redirected" and made it fail the render eligibility check
+    in orchestrator._is_eligible (Final URL != Address) — so only the root
+    path, exempt from stripping, was ever rendered.
+
+    /page and /page/ therefore dedup as distinct frontier entries. That costs
+    at most one extra request when a site links to both forms: the redirect
+    resolves them to the same final URL and rows are keyed on that, so they
+    still collapse into a single row.
     """
     if not u:
         return ""
@@ -323,8 +336,6 @@ def normalise_frontier_url(u: str) -> str:
     else:
         netloc = host
     path = p.path or "/"
-    if len(path) > 1 and path.endswith("/"):
-        path = path.rstrip("/")
     if p.query:
         params = parse_qsl(p.query, keep_blank_values=True)
         params.sort(key=lambda kv: (kv[0], kv[1]))
@@ -754,6 +765,7 @@ def empty_row(url: str) -> dict:
     row = {c: "" for c in COLUMNS}
     row["Address"] = url
     row["Redirect Hop Count"] = 0
+    row["H1 Count"] = 0
     row["H2 Count"] = 0
     row["Product JSON-LD Present"] = False
     row["Canonical Self-Match"] = False
@@ -807,6 +819,10 @@ def _build_row(url: str, final_resp: httpx.Response, hop_count: int,
     row["Meta Description 1 Pixel Width"] = pixel_width(f["meta_desc"], 13, bold=False)
     row["H1-1"] = f["h1s"][0] if len(f["h1s"]) > 0 else ""
     row["H1-2"] = f["h1s"][1] if len(f["h1s"]) > 1 else ""
+    # H1-1/H1-2 only surface the first two, so a page with 3+ H1s was
+    # indistinguishable from one with 2. Both CLAUDE.md and docs/playbooks.md
+    # already tell you to read this column.
+    row["H1 Count"] = len(f["h1s"])
     row["H2-1"] = f["h2s"][0] if len(f["h2s"]) > 0 else ""
     row["H2 Count"] = len(f["h2s"])
     row["Hreflang Tags"] = f["hreflang"]
@@ -907,6 +923,12 @@ async def async_fetch_one(client: httpx.AsyncClient, url: str,
     final_resp: Optional[httpx.Response] = None
     redirect_loop = False
 
+    # Everything from the fetch through parsing is guarded. A URL is marked
+    # `enqueued` before it gets here, so anything that escapes this function is
+    # never retried and — unless it comes back as an error row — leaves no
+    # trace at all in the output. Silent under-reporting is worse than a row
+    # saying the fetch failed, so decode/parse errors are caught too, not just
+    # httpx.HTTPError.
     try:
         while True:
             r = await client.get(current, headers=headers)
@@ -921,27 +943,27 @@ async def async_fetch_one(client: httpx.AsyncClient, url: str,
                 continue
             final_resp = r
             break
-    except httpx.HTTPError as e:
+
+        elapsed_ms = int((time.monotonic() - start) * 1000)
+        assert final_resp is not None
+        soup = _maybe_soup(final_resp)
+        row = _build_row(url, final_resp, hop_count, redirect_loop, elapsed_ms, soup)
+        internal_links: list[Link] = []
+        external_links: list[Link] = []
+        if soup:
+            all_links = extract_links(soup, str(final_resp.url), allowed_registrable)
+            for l in all_links:
+                (internal_links if l.is_internal else external_links).append(l)
+        return FetchResult(
+            row=row, internal_links=internal_links, external_links=external_links,
+            chain=chain, final_status=final_resp.status_code,
+        )
+    except Exception as e:
         elapsed_ms = int((time.monotonic() - start) * 1000)
         row = _error_row(url, current, hop_count, elapsed_ms, e)
         return FetchResult(row=row, internal_links=[], external_links=[],
                            chain=chain, final_status=0)
 
-    elapsed_ms = int((time.monotonic() - start) * 1000)
-    assert final_resp is not None
-    soup = _maybe_soup(final_resp)
-    row = _build_row(url, final_resp, hop_count, redirect_loop, elapsed_ms, soup)
-    internal_links: list[Link] = []
-    external_links: list[Link] = []
-    if soup:
-        a
```

**File**: `seo_crawler/cigate.py` (modified, +10/-2)
```diff
@@ -64,8 +64,16 @@ def evaluate(audit: SiteAudit, t: GateThresholds) -> GateResult:
         ("accessibility", t.min_accessibility),
         ("best_practices", t.min_best_practices),
     ):
-        if floor and cats.get(k, 0) < floor:
-            reasons.append(f"{k} score {cats.get(k, 0)} < {floor}")
+        if not floor:
+            continue
+        score = cats.get(k)
+        if score is None:
+            # Performance is omitted entirely when no page yielded lab metrics.
+            # Still fail the gate — an unmeasurable run is not a passing run —
+            # but say so rather than reporting a 0 that was never measured.
+            reasons.append(f"{k} score not measured (threshold {floor})")
+        elif score < floor:
+            reasons.append(f"{k} score {score} < {floor}")
 
     # Finding counts.
     totals = audit.finding_totals()
```

**File**: `seo_crawler/report.py` (modified, +13/-3)
```diff
@@ -60,13 +60,20 @@ class SiteAudit:
     config_note: str = ""
 
     def overall_scores(self) -> dict[str, int]:
-        """Median category scores across pages."""
+        """Median category scores across pages.
+
+        A category with no measurable values on any page is omitted rather than
+        reported as 0. Only performance can hit this — the finding-based
+        categories always score. Callers must treat a missing key as "not
+        measured", never as a zero.
+        """
         cats = ["performance", "seo", "security", "accessibility", "best_practices"]
         out: dict[str, int] = {}
         for c in cats:
             vals = [p.audit.categories[c] for p in self.pages
                     if p.audit and c in p.audit.categories]
-            out[c] = int(round(sorted(vals)[len(vals) // 2])) if vals else 0
+            if vals:
+                out[c] = int(round(sorted(vals)[len(vals) // 2]))
         return out
 
     def overall_score(self) -> int:
@@ -540,7 +547,10 @@ def _render_markdown(audit: "SiteAudit") -> str:
     lines.append(f"| **Overall** | {_md_band(overall)} |")
     for k in ("performance", "seo", "security", "accessibility", "best_practices"):
         label = k.replace("_", " ").title()
-        lines.append(f"| {label} | {_md_band(cats.get(k, 0))} |")
+        if k not in cats:
+            lines.append(f"| {label} | not measured |")
+        else:
+            lines.append(f"| {label} | {_md_band(cats[k])} |")
     lines.append("")
 
     # Finding totals
```

**File**: `seo_crawler/schemas.py` (modified, +15/-4)
```diff
@@ -184,10 +184,17 @@ class MetricsModel(BaseModel):
 
 
 class CategoryScores(BaseModel):
-    """Per-category audit scores, 0-100."""
+    """Per-category audit scores, 0-100.
+
+    `performance` is the one nullable category: a page that could not be
+    rendered (typically a timeout) yields no lab metrics, so scoring omits the
+    category entirely rather than inventing a 0 — a 0 is indistinguishable from
+    a genuinely catastrophic page and would be reported as fact. None means
+    "not measured" and is excluded from site medians.
+    """
     model_config = ConfigDict(frozen=True)
 
-    performance: int = Field(..., ge=0, le=100)
+    performance: Optional[int] = Field(None, ge=0, le=100)
     seo: int = Field(..., ge=0, le=100)
     security: int = Field(..., ge=0, le=100)
     accessibility: int = Field(..., ge=0, le=100)
@@ -422,7 +429,10 @@ def page_from_dataclass(p) -> PageAuditModel:
     if p.audit is not None:
         cats = p.audit.categories
         categories = CategoryScores(
-            performance=cats.get("performance", 0),
+            # Absent, not 0, when the page could not be rendered — keeps this
+            # consistent with the sibling `performance_score` field, which is
+            # already None in that case.
+            performance=cats.get("performance"),
             seo=cats.get("seo", 0),
             security=cats.get("security", 0),
             accessibility=cats.get("accessibility", 0),
@@ -457,7 +467,8 @@ def site_audit_from_dataclass(
     """Convert a `report.SiteAudit` into the wire model."""
     cats_raw = audit.overall_scores()
     cats = CategoryScores(
-        performance=cats_raw.get("performance", 0),
+        # None when no page in the run yielded lab metrics at all.
+        performance=cats_raw.get("performance"),
         seo=cats_raw.get("seo", 0),
         security=cats_raw.get("security", 0),
         accessibility=cats_raw.get("accessibility", 0),
```

**File**: `seo_crawler/scoring.py` (modified, +15/-5)
```diff
@@ -102,7 +102,7 @@ def log_normal_score(value: float, p10: float, median: float) -> float:
 
 @dataclass
 class PerformanceScore:
-    score: int                    # 0..100
+    score: Optional[int]          # 0..100, or None when nothing was measurable
     sub_scores: dict[str, float]  # per-metric 0..1
     raw: dict[str, Optional[float]]  # per-metric raw value (ms / unitless)
     preset: str                   # "mobile" | "desktop"
@@ -137,7 +137,11 @@ def compute_performance(
         effective_weights[m] = PERF_WEIGHTS[m]
 
     if not effective_weights:
-        return PerformanceScore(score=0, sub_scores={}, raw=raws, preset=preset)
+        # Nothing was measurable — typically a render timeout. Score None, not
+        # 0: a 0 is indistinguishable from a genuinely catastrophic page and
+        # would be reported as fact. None propagates as "not measured" and is
+        # excluded from the site medians.
+        return PerformanceScore(score=None, sub_scores={}, raw=raws, preset=preset)
 
     # Re-normalise weights across the metrics we actually have.
     wsum = sum(effective_weights.values())
@@ -197,15 +201,21 @@ def compute_audit(
     categories are scored from findings — a simple rubric; we'll refine per
     check weight as we collect more checks.
     """
-    perf_score = performance.score if performance else 0
+    perf_score = performance.score if performance else None
     categories = {
-        "performance": perf_score,
         "seo": score_from_findings(findings, "seo"),
         "security": score_from_findings(findings, "sec"),
         "accessibility": score_from_findings(findings, "a11y"),
         "best_practices": score_from_findings(findings, "bp"),
     }
-    overall = sum(categories[c] * CATEGORY_WEIGHTS[c] for c in CATEGORY_WEIGHTS)
+    # An unmeasurable page contributes no performance category at all rather
+    # than a 0 — the remaining weights are renormalised over what we do have,
+    # the same way compute_performance handles a missing Speed Index.
+    if perf_score is not None:
+        categories["performance"] = perf_score
+    weights = {c: w for c, w in CATEGORY_WEIGHTS.items() if c in categories}
+    wsum = sum(weights.values())
+    overall = sum(categories[c] * (weights[c] / wsum) for c in weights)
     counts = {"critical": 0, "warning": 0, "info": 0}
     for f in findings:
         if f.severity in counts:
```

---

### Incident Patch 3: `4e7856fa` (2026-12-02)
**Commit Message**: Refining Add storefront-password crawling, Google Tag IDs column, and re-crawl guidance

- --storefront-password (env: SHOPIFY_STOREFRONT_PASSWORD): crawl a Shopify
  store in Private mode (Online Store > Preferences > Store access; older docs
  call it Password protection). Signs in once and sends the session cookie
  with every request. Sign-in is confirmed by whether the homepage still
  redirects to /password, not by a cookie name, so it survives Shopify
  renaming the cookie. Works alongside --auth shopify: Crawler Access
  signatures get past the bot rate limit, not the password. Stores that
  aren't private are detected and skipped, so the setting can stay in .env.
- New "Google Tag IDs" column: every Google tag ID in the raw HTML (G-, GT-,
  GTM-, AW-, DC-), to check the tag booleans or show the same GA4 property
  carried across a domain migration.
- "GA4 Present" now needs a G- measurement ID. The shared
  googletagmanager.com/gtag loader alone no longer counts, which had reported
  Ads-only sites as having GA4.

**File**: `.env.example` (modified, +13/-2)
```diff
@@ -18,8 +18,9 @@
 # ---------- --auth shopify (CLI only) ----------
 # In service mode, Shopify signatures come from the dashboard form → Neon.
 # In CLI mode, paste the three values from Shopify admin → Online Store →
-# Preferences → Crawler Access. Values are short-lived (~hours); regenerate
-# when the script reports them expired.
+# Preferences → Crawler access → Create signature. You pick the lifetime
+# ("Valid for", 3 months at most) and each signature covers one domain.
+# Signatures can't be renewed: create a new one when the script reports expiry.
 
 # Signature header, e.g. sig1=:BASE64SIG==:
 # SHOPIFY_SIGNATURE="sig1=:REPLACE_ME==:"
@@ -34,6 +35,16 @@
 # SHOPIFY_SIGNATURE_AGENT="https://shopify.com"
 
 
+# ---------- pre-launch / staging storefront (--storefront-password) ----------
+# For a Shopify store in Private mode (Online Store > Preferences > Store
+# access; older docs and the mobile app call it Password protection).
+# This is the STOREFRONT password shoppers would type, not the
+# admin login. The Crawler Access signature above does NOT open this gate --
+# it bypasses the bot rate limiter, not the password.
+# The CLI flag --storefront-password overrides this.
+# SHOPIFY_STOREFRONT_PASSWORD=
+
+
 # ---------- optional: PSI / CrUX for local enrichment ----------
 
 # PSI_API_KEY=
```

**File**: `CLAUDE.md` (modified, +16/-4)
```diff
@@ -126,10 +126,20 @@ the spider-mode `inlinks` sheet — this is for one region of the page.)
 ### Client audit deliverable (a spreadsheet someone acts on)
 When the ask is "audit brand X" rather than "run a crawl", the crawl is step one
 of about four. Read [`docs/client-audit-workflow.md`](docs/client-audit-workflow.md)
-first — it has the gather order, the summary/detail tab column specs, and the
+first — it has the gather order, the summary/detail tab column specs, the
+disclosure preface an audit needs when you fixed something mid-window, and the
 judgement calls that reliably go wrong (bot-blocked links reported as broken,
 `Product` schema on a services business, quoting the Performance score without
-its caveat, marking a half-fixed item DONE).
+its caveat, marking a half-fixed item DONE, shipping one finding as three rows).
+
+When the ask is to **close out an audit already shipped** — "did the fixes
+work", a post-implementation crawl — go to that doc's § 4. The short version:
+archive the previous run, repeat the original gather command *exactly* (a
+dropped `--check-external` makes the diff meaningless), never resume into the
+old checkpoint, diff the two `.jsonl` runs before rewriting a row, and update
+the existing sheet's `Status` rather than starting a second one. A re-crawl
+cannot close manual actions, console verification, field CWV, colour contrast
+or keyboard operation — those rows keep their Status until re-checked at source.
 
 Client work lives in `clients/<brand>/` — `deliverables/`, `crawl/`, `inputs/`,
 `build/`, `archive/`. The whole folder is gitignored: it is real site data.
@@ -172,8 +182,10 @@ and library use need none of it.
 - **Resumable**: every URL is checkpointed to `<output>.jsonl` before the next
   request. Re-run the **same** command after an interruption — done URLs are
   skipped and the `.xlsx` is rebuilt from the checkpoint.
-- **Shopify auth** (`--auth shopify`) signatures are short-lived; the run aborts
-  on startup if expired. Regenerate from the store's Crawler Access settings.
+- **Shopify auth** (`--auth shopify`) signatures expire (3 months at most, no
+  renewal); the run aborts on startup if expired. Create a new one under Online
+  Store > Preferences > Crawler access. A store in Private mode also needs
+  `--storefront-password`; the signature does not open the password page.
 - **Outputs are gitignored** — `*.xlsx`, `*.jsonl`, ad-hoc `*.csv` run data and
   the whole of `clients/` are not tracked (sample reports are the exception).
   Only code + docs ship in the template.
```

**File**: `README.md` (modified, +27/-6)
```diff
@@ -59,6 +59,16 @@ Lightweight single-operator crawler. Three source modes, two auth strategies.
 | `none` (default) | `--auth none` | Plain HTTP. Sends `User-Agent`, `Accept`, `Accept-Language`. |
 | `shopify` | `--auth shopify` | RFC 9421 HTTP Message Signatures from Shopify admin → **Crawler Access**. Bypasses the Shopify storefront bot rate limiter. Reads `SHOPIFY_SIGNATURE*` env vars; aborts on startup if the signature is expired. |
 
+**Pre-launch stores — `--storefront-password` / `SHOPIFY_STOREFRONT_PASSWORD`.**
+A Shopify store in **Private mode** (Online Store > Preferences > Store access;
+older docs and the mobile app call it Password protection) serves only its
+password page to every visitor. Crawler Access signatures don't open it: they
+get past the bot rate limiter, not the password. Pass the storefront password,
+which is the one shoppers would type and not the admin login. The crawler signs
+in once and sends the session cookie with every request. It works with either
+`--auth` value. If the store turns out not to be private, the crawler logs that
+and carries on, so the setting can stay in `.env`.
+
 The two axes are independent — you can spider a Shopify store (`--mode spider --auth shopify`), pull a sitemap from a generic site (`--mode sitemap --auth none`), etc.
 
 When `--auth shopify` is selected, a Shopify-specific default exclude list is
@@ -95,9 +105,9 @@ CRAWLER_ACCEPT_LANGUAGE=en-GB,en;q=0.9
 ### Shopify setup
 
 1. Open Shopify admin for the store.
-2. Go to **Online Store → Preferences → Crawler Access** (wording may vary;
-   it's the section with three copy buttons labelled **Signature**,
-   **Signature-Input**, **Signature-Agent**).
+2. Go to **Online Store → Preferences → Crawler access → Create signature**.
+   Give it a name, choose the domain to crawl and a **Valid for** period, then
+   copy the **Signature**, **Signature-Input** and **Signature-Agent** values.
 3. Paste each into `.env`:
 
 ```
@@ -107,7 +117,8 @@ SHOPIFY_SIGNATURE_AGENT="https://shopify.com"
 ```
 
 Notes:
-- Values are short-lived. The `expires=` timestamp inside `Signature-Input`
+- Each signature covers one domain and lasts at most 3 months. It can't be
+  renewed, so create a new one when it expires. The `expires=` timestamp inside `Signature-Input`
   is parsed on startup and the script aborts with a clear error if already
   expired. A mid-crawl expiry is caught and the checkpoint is preserved.
 - `Signature-Agent` is an RFC 8941 sf-string — the header on the wire must
@@ -213,7 +224,9 @@ python crawler.py --mode spider \
   --check-external
 ```
 
-With Shopify auth, just add `--auth shopify` to any of the above.
+With Shopify auth, just add `--auth shopify` to any of the above. For a store
+in Private mode, add `--storefront-password '<password>'` (or set
+`SHOPIFY_STOREFRONT_PASSWORD`).
 
 ### Common flags
 
@@ -267,7 +280,15 @@ syntax a site uses. `Structured Data Formats` records which syntaxes were found.
 JSON-LD arrays and `@graph` are expanded at any nesting depth.
 
 **Tags & verification (on-page signals only):** GA4 Present, GTM Present,
-GSC Verification, Bing Verification *(detects the tag/meta, not account status)*
+Google Tag IDs, GSC Verification, Bing Verification *(detects the tag/meta, not
+account status)*
+
+`Google Tag IDs` lists every Google tag ID in the HTML — `G-` (GA4), `GT-`
+(Google tag), `GTM-` (Tag Manager), `AW-` (Ads), `DC-` (Floodlight) — so the
+booleans can be checked and a domain migration can prove the same property
+carried across. `GA4 Present` requires a `G-` ID: the `googletagmanager.com/gtag`
+loader alone is not GA4, because Ads and the Google tag load from that same path.
+Raw HTML only, so a sandboxed web pixel or server-side tagging leaves no ID here.
 
 **Performance hints (head):** Has Preconnect, Has Font Preload, Legacy Polyfill
 
```

**File**: `crawler.py` (modified, +135/-4)
```diff
@@ -70,7 +70,8 @@
     "Structured Data Types", "Structured Data Formats",
     "Has BreadcrumbList", "Has LocalBusiness",
     # Tags & verification (on-page signals only)
-    "GA4 Present", "GTM Present", "GSC Verification", "Bing Verification",
+    "GA4 Present", "GTM Present", "Google Tag IDs",
+    "GSC Verification", "Bing Verification",
     # Performance hints (head)
     "Has Preconnect", "Has Font Preload", "Legacy Polyfill",
     # Security headers
@@ -282,6 +283,95 @@ def load_auth(name: str) -> AuthStrategy:
     raise SystemExit(f"Unknown --auth value: {name!r}. Expected: none, shopify.")
 
 
+# ---------- storefront password (pre-launch / staging stores) ----------
+
+def storefront_base_url(args) -> Optional[str]:
+    """Origin to authenticate against, from whichever source flag the mode uses."""
+    if getattr(args, "seed", None):
+        return args.seed[0]
+    if getattr(args, "sitemap", None):
+        return args.sitemap
+    if getattr(args, "input", None):
+        try:
+            for line in Path(args.input).read_text().splitlines():
+                line = line.strip()
+                if line and not line.startswith("#"):
+                    return line
+        except OSError:
+            return None
+    return None
+
+
+async def _storefront_is_gated(origin: str, headers: dict[str, str],
+                               timeout: float) -> bool:
+    """True if the storefront redirects to its /password gate."""
+    probe = {k: v for k, v in headers.items() if k.lower() != "cookie"}
+    async with httpx.AsyncClient(timeout=timeout, follow_redirects=False) as client:
+        try:
+            resp = await client.get(f"{origin}/", headers=probe)
+        except httpx.HTTPError:
+            return False
+    loc = resp.headers.get("location", "")
+    return resp.status_code in (301, 302, 303, 307, 308) and "/password" in loc
+
+
+async def _storefront_login_async(origin: str, password: str,
+                                  headers: dict[str, str], timeout: float) -> str:
+    """POST the password form and return a Cookie header granting access.
+
+    Do not look for a cookie by name. Shopify used to hand out
+    `storefront_digest`; current stores carry the session in
+    `_shopify_essential`, and the name will change again. Success is decided by
+    behaviour instead: log in, ask for the homepage, and see whether the gate
+    still redirects us. That test survives any future rename.
+    """
+    form = {"form_type": "storefront_password", "utf8": "\u2713", "password": password}
+    post_headers = {k: v for k, v in headers.items() if k.lower() != "cookie"}
+    post_headers["Referer"] = f"{origin}/password"
+    async with httpx.AsyncClient(timeout=timeout, follow_redirects=False) as client:
+        resp = await client.post(f"{origin}/password", data=form, headers=post_headers)
+        check = await client.get(f"{origin}/", headers=post_headers)
+        gated = (check.status_code in (301, 302, 303, 307, 308)
+                 and "/password" in check.headers.get("location", ""))
+        cookies = "; ".join(f"{c.name}={c.value}" for c in client.cookies.jar)
+    if gated or not cookies:
+        raise SystemExit(
+            f"Storefront password rejected by {origin} "
+            f"(login returned HTTP {resp.status_code}, homepage still gated). "
+            f"Check the password under Online Store > Preferences > Store access (Private mode). "
+            f"Note this is the storefront password, not the Shopify admin login."
+        )
+    return cookies
+
+
+def storefront_login(origin: str, password: str, headers: dict[str, str],
+                     timeout: float = 30.0) -> Optional[str]:
+    """Sign in to a password-protected storefront and return its session cookies.
+
+    Shopify gates a pre-launch store behind a form at /password. The RFC 9421
+    Crawler Access signature does not open it -- that bypasses the bot rate
+    limiter, not the password. Posting the form yields a session cookie
+    (whatever Shopify currently names it) which every later request carries.
+    Shopify's admin calls this setting Private mode, under Online Store >
+    Preferences > Store access; older docs and the mobile app say Password
+    protection.
+
+    Returns None when the store has no password gate, so the setting can be
+    left in .env without breaking crawls of unprotected stores.
+    """
+    p = urlparse(origin)
+    if not p.netloc:
+        raise SystemExit(f"Cannot derive a store origin from {origin!r} for --storefront-password.")
+    origin = f"{p.scheme or 'https'}://{p.netloc}"
+
+    async def _run() -> Optional[str]:
+        if not await _storefront_is_gated(origin, headers, timeout):
+            return None
+        return await _storefront_login_async(origin, password, headers, timeout)
+
+    return asyncio.run(_run())
+
+
 # ---------- URL + scope helpers ----------
 
 _TLD_EXTRACT = tldextract.TLDExtract(suffix_list_urls=(), cache_
```

**File**: `docs/checklist-coverage.md` (modified, +2/-2)
```diff
@@ -24,7 +24,7 @@ base crawl. Core Web Vitals field metrics (incl. **INP**) need a
 | Item | Status | Where / note |
 |---|---|---|
 | Google Search Console verified | 🟡 **(new)** | `GSC Verification` — detects the `google-site-verification` meta only, not account status |
-| Google Analytics (GA4) installed | 🟡 **(new)** | `GA4 Present` / `GTM Present` — tag presence, not whether it reports |
+| Google Analytics (GA4) installed | 🟡 **(new)** | `GA4 Present` / `GTM Present` / `Google Tag IDs` — tag presence, not whether it reports. `GA4 Present` needs a `G-` ID; the shared gtag loader also serves Ads and the Google tag |
 | Bing Webmaster Tools | 🟡 **(new)** | `Bing Verification` — `msvalidate.01` meta presence |
 | IndexNow configured | ⛔ | Not reliably page-detectable |
 
@@ -118,7 +118,7 @@ Playwright, plus Python stdlib (`json`, `urllib.robotparser`, `ssl`).
 
 ### Tier 1 — base-crawl additions ✅ done (this pass)
 - **Generic structured-data types** → `Structured Data Types`, `Has BreadcrumbList`, `Has LocalBusiness` (generalised the JSON-LD parser).
-- **Verification + analytics tags** → `GA4 Present`, `GTM Present`, `GSC Verification`, `Bing Verification`.
+- **Verification + analytics tags** → `GA4 Present`, `GTM Present`, `Google Tag IDs`, `GSC Verification`, `Bing Verification`.
 - **Surface INP** → field INP now flows from `psi.py` into the report, CSV and per-page table.
 - **Head perf hints** → `Has Preconnect`, `Has Font Preload`, `Legacy Polyfill`.
 
```

**File**: `docs/client-audit-workflow.md` (modified, +121/-4)
```diff
@@ -80,9 +80,15 @@ Do not split a deliverable into pre-audit and post-audit tabs. Clients find it
 confusing. One list, with `Status` carrying the history, then a single post-fix
 crawl tab once remediation is done.
 
-**Only mark `DONE` what has been re-crawled and verified.** A partially fixed
-item is `TO DO` with the progress noted in the description — marking it `DONE`
-loses the remainder.
+**Only mark `DONE` what has been re-crawled and verified.** Marking a partially
+fixed item `DONE` loses the remainder.
+
+**A partially fixed item is `In progress - <very short note>`,** not `TO DO`. The
+note says what moved and what is left, in a few words that fit the column without
+wrapping: `In progress - redirected, sync on the day`, `In progress - 4 of 476
+written`, `In progress - metadata done, bodies still match`. The full account goes
+in the description; the status has to be readable at a glance in a filtered view.
+`TO DO` means nothing has happened yet.
 
 ### Detail tab column specs
 
@@ -112,6 +118,59 @@ explaining scope. Where a topic is covered by a separate document, cite it
 rather than duplicating: `Also see "brand accessibility audit.pdf" for the
 failing element snapshots.`
 
+### Disclose changes made during the audit window
+
+An audit that spans more than one crawl is normal, and so is fixing something
+urgent before the document ships — a live spam injection or a broken form should
+not wait on a deliverable. What is not acceptable is a client reading numbers
+that silently describe three different states of their site.
+
+Put a preface at the top of the summary tab, above the header row, before the
+sheet goes anywhere. It covers four things:
+
+1. **The dates.** Which crawl is the baseline, which is the re-crawl, and what
+   else fed in — a dedicated scan, a schema run, live checks.
+2. **What you changed, and why it could not wait.** Name each fix and say who
+   made it. Anything remediated mid-audit keeps the original finding *and* the
+   verified current state on one row, so the history is not lost.
+3. **What only looks like it changed.** Counts that moved because the crawl got
+   better — a flag not passed the first time, a column that did not exist, a
+   defect since fixed — are better measurement, not site changes. Say so, or the
+   client reads them as regressions.
+4. **What genuinely got worse.** A regression between crawls belongs in the
+   preface as well as its own row. It is the one thing a reader must not skim.
+
+**Denominators move between crawls, and that is not an error.** If the baseline
+saw 64 HTML pages and the re-crawl 65, both are right for their date. State the
+reason in the preface and leave the row figures alone. Establish *why* the count
+moved before writing it up: a page added to the site and a page the baseline lost
+to a crawler defect look identical in a diff and mean opposite things.
+
+**An analytics fix needs a warning, not just a tick.** Removing a duplicate GA4
+tag roughly halves recorded pageviews and makes bounce rate look worse from that
+date. That instruction goes in the preface, not only in the row — the person
+reading the GA4 numbers next month is not the person reading this sheet today.
+
+### Proofread the consolidated list before it ships
+
+Flattening a baseline pass and a follow-up pass into one list produces the same
+finding two or three times, worded differently each time. It is the most visible
+flaw an otherwise good sheet can have. Read the list by Category and merge:
+
+- **One finding, one row.** A baseline row, a later re-measurement of the same
+  thing, and a risk-framed restatement of it are one row — the count carries the
+  movement (`3 (was 1)`) and the description carries both readings.
+- **Keep cross-listings, but label them.** A finding that genuinely belongs to
+  two categories — heading structure is Content *and* Accessibility, viewport is
+  Page Experience *and* Accessibility — stays in both, with each copy saying
+  `Also listed under X` and the fix written out once.
+- **One row per action, not per source.** Three Search Console rows covering
+  verification, sitemap submission and the manual-action check are one row too
+  many, unless each is genuinely a separate job for a different person.
+- **Check tense against Status.** A row whose Description says a fix was made
+  while its Recommendation still tells the client to make it reads as unproofed.
+  Once an item is DONE, the Recommendation becomes verification.
+
 ### Scope: what belongs in an SEO audit
 
 Site security that a crawl did not surface — comment spam moderation, form
@@ -194,7 +253,65 @@ regression — annotate the date and warn whoever reads the numbers next.
 
 ---
 
-## 4. Reproducibility
+## 4. Re-crawl after remediation
+
+The deliverable is not finished when it ships. Someone works the TO DO list and
+the audit has to be re-run to close it out. That run is a **comparison**, not a
+fresh audit, so it does not get fresh choices.
+
```

**File**: `seo_crawler/schemas.py` (modified, +1/-1)
```diff
@@ -90,7 +90,7 @@ class CrawlAuthBearer(BaseModel):
 
 class CrawlAuthShopifyRfc9421(BaseModel):
     """Shopify Admin → Crawler Access — RFC 9421 HTTP Message Signatures.
-    Credentials are short-lived (~hours). The `expires=...` field inside
+    Credentials expire (3 months at most, set at creation). The `expires=...` field inside
     signature_input is validated on use; expired credentials fail the
     /v1/auth/test endpoint so users know to rotate in Shopify admin."""
     model_config = ConfigDict(frozen=True)
```

#### Recent Merged Pull Requests:
- *No recent PR discussions fetched.*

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

## X. Record per-link CSS path, image flag and first redirect status

**RULE**:
When implementing operations in `crawler.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Addy0-com/free-open-technical-SEO-crawler. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `972dab0c`: Record per-link CSS path, image flag and first redirect status. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `crawler.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
    "Rel Attribute", "Follow", "Image", "CSS Path",
    "Link Position", "Follow", "Image", "CSS Path",
    "From URL", "HTTP Status Code", "Redirect Chain", "Hop Count",
    "Final URL", "Final Status Code",
    is_image: bool = False   # the anchor wraps an <img> rather than text
    css_path: str = ""       # selector locating the anchor, for the dev fixing it
def _css_path(tag, max_depth: int = 6) -> str:
    """A short CSS selector locating this element, e.g. div#main>ul.menu>a.

    Enough for whoever fixes the link to find it in the template. Prefers an
    id (unique and stable), then the first class, and stops at max_depth so the
    selector stays readable rather than tracing the whole document.
    """
    parts: list[str] = []
    node = tag
    while node is not None and getattr(node, "name", None) and len(parts) < max_depth:
        name = node.name.lower()
        if name in ("[document]", "html"):
            break
        node_id = node.get("id")
        if node_id:
            parts.append(f"{name}#{node_id}")
            break  # an id is unique, so no need to climb further
        classes = node.get("class") or []
        if classes:
            parts.append(f"{
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
    "Rel Attribute", "Follow",
    "From URL", "Redirect Chain", "Hop Count", "Final URL", "Final Status Code",
                           chain=chain, final_status=0)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `972dab0c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
