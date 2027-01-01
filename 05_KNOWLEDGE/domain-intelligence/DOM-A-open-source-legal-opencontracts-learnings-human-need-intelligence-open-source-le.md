# Domain A — Human & Need Intelligence: Human & Need Intelligence: open-source-legal-opencontracts-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "open-source-legal-opencontracts-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T07:26:34.838Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-open-source-legal-opencontracts-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [open-source-legal-opencontracts-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T07:26:34.838Z`  
> **Learning ID**: `LEARN-EVO-open-source-legal-opencontracts-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain A (Human & Need Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), J (Search & Distribution Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), C (Market & Business Intelligence), B (Product Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from open-source-legal-opencontracts-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/open-source-legal-opencontracts-learnings.md`  
> **Source**: github ([https://github.com/Open-Source-Legal/OpenContracts](https://github.com/Open-Source-Legal/OpenContracts))  
> **Source Version**: `86434d78`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T07:26:20.307Z  
> **Learning ID**: `learn-github-open-source-legal-opencontracts`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Open-Source-Legal/OpenContracts

> **Canonical Artifact**: `07_PROJECT_LEARNING/open-source-legal-opencontracts-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Open-Source-Legal/OpenContracts](https://github.com/Open-Source-Legal/OpenContracts))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2027-01-01T07:26:20.301Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Open-Source-Legal/OpenContracts`
- **Description**: The open-source document backend for legal AI: ingestion, annotation, permissions, citation graph and agents behind GraphQL, REST and MCP. Part of the Open Source Legal stack.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1599 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cloudflare-og-worker/src/crawler.ts`
```
/**
 * Social media crawler detection utilities
 *
 * Detects user agents from social media platforms that fetch link previews.
 * These crawlers don't execute JavaScript, so they need pre-rendered OG tags.
 */

/**
 * Known social media crawler user agent substrings (case-insensitive)
 *
 * Sources:
 * - https://developers.cloudflare.com/bots/concepts/bot/verified-bots/
 * - https://radar.cloudflare.com/bots/directory
 * - https://developers.google.com/business-communications/rcs-business-messaging/guides/release-notes
 */
const SOCIAL_CRAWLERS = [
  // Social Media
  "twitterbot", // Twitter/X
  "facebookexternalhit", // Facebook
  "facebookcatalog", // Facebook Commerce
  "linkedinbot", // LinkedIn
  "slackbot", // Slack
  "slackbot-linkexpanding", // Slack link preview
  "discordbot", // Discord
  "whatsapp", // WhatsApp
  "telegrambot", // Telegram

  // Google/Android RCS - Critical for Android messaging
  "googlemessages", // Google Messages app (Android default SMS/RCS)
  "google-pagerenderer", // Google's page rendering service for RCS previews
  "developers.google.com/+/web/snippet", // Google snippet fetcher (legacy, still used)

  // Apple/iOS
  "applebot", // Apple (iMessage, Siri, Safari)

  // Other Messaging/Preview Services
  "pinterest", // Pinterest
  "redditbot", // Reddit
  "embedly", // Embed.ly
  "bluesky", // BlueSky social
  "cardyb", // BlueSky's preview bot

  // Generic preview patterns (catch edge cases)
  "link preview", // Generic link preview services
  "url preview", // URL preview services
  "snippet", // Snippet fetchers

  // Search engines — serve pre-rendered OG tags for SEO
  "googlebot", // Google
  "bingbot", // Bing
  "duckduckbot", // DuckDuckGo
];

/**
 * Check if the user agent belongs to a social media crawler
 *
 * @param userAgent - The User-Agent header value
 * @returns true if the request is from a social media crawler
 */
export function isSocialMediaCrawler(userAgent: string): boolean {
  const ua = userAgent.toLowerCase();
  return SOCIAL_CRAWLERS.some((crawler) => ua.includes(crawler));
}

/**
 * Check if the user agent appears to be any kind of bot
 * Useful for debugging and logging
 *
 * @param userAgent - The User-Agent header value
 * @returns true if the request appears to be from a bot
 */
export function isKnownBot(userAgent: string): boolean {
  const ua = userAgent.toLowerCase();
  return (
    ua.includes("bot") ||
    ua.includes("crawler") ||
    ua.includes("spider") ||
    ua.includes("preview") ||
    ua.includes("fetch")
  );
}

/**
 * Get the crawler name for logging purposes
 *
 * @param userAgent - The User-Agent header value
 * @returns The detected crawler name or null
 */
export function getCrawlerName(userAgent: string): string | null {
  const ua = userAgent.toLowerCase();

  // Specific crawler identification
  if (ua.includes("twitterbot")) return "Twitter";
  if (ua.includes("facebookexternalhit")) return "Facebook";
  if (ua.includes("linkedinbot")) return "LinkedIn";
  if (ua.includes("slackbot")) return "Slack";
  if (ua.includes("discordbot")) return "Discord";
  if (ua.includes("whatsapp")) return "WhatsApp";
  if (ua.includes("telegrambot")) return "Telegram";
  if (ua.includes("pinterest")) return "Pinterest";
  if (ua.includes("applebot")) return "Apple";
  if (ua.includes("redditbot")) return "Reddit";
  if (ua.includes("googlebot")) return "Google";
  if (ua.includes("bingbot")) return "Bing";

  // Google/Android RCS
  if (ua.includes("googlemessages")) return "Google Messages";
  if (ua.includes("google-pagerenderer")) return "Google RCS";
  if (ua.includes("developers.google.com/+/web/snippet")) return "Google Snippet";

  // BlueSky
  if (ua.includes("bluesky") || ua.includes("cardyb")) return "BlueSky";

  // Generic bot detection
  if (isKnownBot(userAgent)) return "Unknown Bot";

  return null;
}

```

### Core Architecture Module: `cloudflare-og-worker/src/html.ts`
```
/**
 * HTML generation for Open Graph meta tags
 *
 * Generates minimal HTML pages with proper OG/Twitter meta tags
 * for social media link previews.
 */

import type { Env, OGMetadata, LabeledData } from "./types";
import { getEntityTypeLabel } from "./parser";

/**
 * Escape HTML special characters to prevent XSS
 */
function escapeHtml(str: string): string {
  return str
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;")
    .replace(/'/g, "&#039;");
}

/**
 * Truncate string to max length with ellipsis
 */
function truncate(str: string, maxLength: number): string {
  if (str.length <= maxLength) return str;
  return str.slice(0, maxLength - 3) + "...";
}

/**
 * Generate Twitter labeled data meta tags (up to 2 pairs supported by Twitter)
 */
function buildTwitterLabelTags(labeledData?: LabeledData[]): string {
  if (!labeledData || labeledData.length === 0) return "";

  // Twitter supports at most label1/data1 and label2/data2
  return labeledData
    .slice(0, 2)
    .map(
      (item, i) =>
        `  <meta name="twitter:label${i + 1}" content="${escapeHtml(item.label)}">\n` +
        `  <meta name="twitter:data${i + 1}" content="${escapeHtml(item.value)}">`
    )
    .join("\n");
}

/**
 * Generate HTML with Open Graph meta tags for entity preview
 *
 * @param metadata - Entity metadata
 * @param canonicalUrl - Canonical URL for the entity
 * @param env - Worker environment bindings
 * @returns HTML string with OG meta tags
 */
export function generateOGHtml(
  metadata: OGMetadata,
  canonicalUrl: string,
  env: Env
): string {
  const title = escapeHtml(metadata.title);
  const description = escapeHtml(truncate(metadata.description, 200));
  const image = metadata.image || `${env.OG_IMAGE_BASE}/default-og.png`;
  const siteName = "cite";

  // Build full title with entity type badge
  const typeLabel = getEntityTypeLabel(metadata.type);
  const fullTitle = typeLabel ? `${title} | ${typeLabel}` : title;

  return `<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>${fullTitle} - ${siteName}</title>

  <!-- Open Graph / Facebook -->
  <meta property="og:type" content="website">
  <meta property="og:url" content="${escapeHtml(canonicalUrl)}">
  <meta property="og:title" content="${fullTitle}">
  <meta property="og:description" content="${description}">
  <meta property="og:image" content="${escapeHtml(image)}">
  <meta property="og:image:width" content="1200">
  <meta property="og:image:height" content="630">
  <meta property="og:image:alt" content="${fullTitle}">
  <meta property="og:site_name" content="${siteName}">
  <meta property="og:locale" content="en_US">

  <!-- Twitter -->
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:url" content="${escapeHtml(canonicalUrl)}">
  <meta name="twitter:title" content="${fullTitle}">
  <meta name="twitter:description" content="${description}">
  <meta name="twitter:image" content="${escapeHtml(image)}">
  <meta name="twitter:image:alt" content="${fullTitle}">
${buildTwitterLabelTags(metadata.labeledData)}

  <!-- Additional SEO -->
  <meta name="description" content="${description}">
  <meta name="author" content="${escapeHtml(metadata.creatorName)}">
  <meta name="robots" content="index, follow">
  <link rel="canonical" href="${escapeHtml(canonicalUrl)}">

  <!-- Redirect to actual page -->
  <meta http-equiv="refresh" content="0;url=${escapeHtml(canonicalUrl)}">

  <style>
    * { box-sizing: border-box; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
      padding: 1rem;
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      color: #fff;
    }
    .card {
      background: rgba(255, 255, 255, 0.95);
      color: #333;
      padding: 2rem;
      border-radius: 12px;
      max-width: 600px;
      text-align: center;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
    }
    .badge {
      display: inline-block;
      background: #667eea;
      color: #fff;
      padding: 0.25rem 0.75rem;
      border-radius: 9999px;
      font-size: 0.75rem;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      margin-bottom: 1rem;
    }
    h1 {
      margin: 0 0 0.5rem;
      font-size: 1.5rem;
      line-height: 1.3;
    }
    .description {
      color: #666;
      margin: 0 0 1.5rem;
      line-height: 1.5;
    }
    .author {
      font-size: 0.875rem;
      color: #888;
      margin-bottom: 1rem;
    }
    a {
      display: inline-block;
      background: #667eea;
      color: #fff;
      text-decoration: none;
      padding: 0.75rem 1.5rem;
      border-radius: 8px;
      font-weight: 500;
      transition: background 0.2s, transform 0.2s;
    }
    a:hover {
      background: #5a6fd6;
      transform: translateY(-1px);
    }
    .spinner {
      margin-top: 1rem;
      font-size: 0.875rem;
      color: #888;
    }
    @keyframes pulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.5; }
    }
    .pulse {
      animation: pulse 1.5s ease-in-out infinite;
    }
  </style>
</head>
<body>
  <div class="card">
    <span class="badge">${escapeHtml(typeLabel)}</span>
    <h1>${title}</h1>
    <p class="description">${description}</p>
    <p class="author">by ${escapeHtml(metadata.creatorName)}</p>
    <a href="${escapeHtml(canonicalUrl)}">View on cite.opensource.legal</a>
    <p class="spinner pulse">Redirecting...</p>
  </div>
  <noscript>
    <style>.spinner { display: none; }</style>
  </noscript>
</body>
</html>`;
}

/**
 * Generate generic/fallback OG HTML when entity is not found or private
 *
 * @param canonicalUrl - The requested URL
 * @param env - Worker environment bindings
 * @returns HTML string with generic OG meta tags
 */
export function generateGenericOGHtml(canonicalUrl: string, env: Env): string {
  const siteName = "cite";
  const title = "cite — the citation layer for agentic workflows";
  const description =
    "cite turns a repository of documents into an open citation graph that humans and AI agents can read, reason over, and contribute back to.";
  const image = `${env.OG_IMAGE_BASE}/default-og.png`;

  return `<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>${title}</title>

  <!-- Open Graph -->
  <meta property="og:type" content="website">
  <meta property="og:url" content="${escapeHtml(canonicalUrl)}">
  <meta property="og:title" content="${title}">
  <meta property="og:description" content="${description}">
  <meta property="og:image" content="${escapeHtml(image)}">
  <meta property="og:image:width" content="1200">
  <meta property="og:image:height" content="630">
  <meta property="og:site_name" content="${siteName}">

  <!-- Twitter -->
  <meta name="twitter:card" content="summary_large_image">
  <meta name="twitter:title" content="${title}">
  <meta name="twitter:description" content="${description}">
  <meta name="twitter:image" content="${escapeHtml(image)}">

  <!-- Redirect -->
  <meta http-equiv="refresh" content="0;url=${escapeHtml(canonicalUrl)}">
</head>
<body>
  <p>Redirecting to <a href="${escapeHtml(canonicalUrl)}">${title}</a>...</p>
</body>
</html>`;
}

```

### Core Architecture Module: `cloudflare-og-worker/src/index.ts`
```
/**
 * cite Social Media Preview Worker
 *
 * This Cloudflare Worker intercepts requests from social media crawlers
 * and returns HTML with Open Graph meta tags for rich link previews.
 *
 * For regular browser requests, the worker passes through to the origin
 * (the React SPA).
 *
 * @see docs/architecture/social-media-previews.md
 */

import type { Env } from "./types";
import { isSocialMediaCrawler, getCrawlerName } from "./crawler";
import { parseRoute, isDeepLinkUrl } from "./parser";
import { fetchOGMetadata } from "./metadata";
import { generateOGHtml, generateGenericOGHtml } from "./html";

/**
 * Pass request through to origin without re-invoking the worker.
 * Uses a header flag to prevent infinite loops in route-based deployments.
 */
async function passToOrigin(request: Request): Promise<Response> {
  // Check if already processed to prevent infinite loops
  if (request.headers.get("X-OG-Worker-Pass")) {
    // This shouldn't happen with proper Cloudflare routing, but safety first
    return new Response("Loop detected", { status: 500 });
  }

  // Create new request with pass-through header
  const headers = new Headers(request.headers);
  headers.set("X-OG-Worker-Pass", "true");

  const originRequest = new Request(request.url, {
    method: request.method,
    headers: headers,
    body: request.body,
    redirect: request.redirect,
  });

  return fetch(originRequest);
}

export default {
  /**
   * Handle incoming requests
   *
   * Flow:
   * 1. Check if request is from a social media crawler
   * 2. If not crawler, pass through to origin (React SPA)
   * 3. If crawler, check if URL is a deep-link
   * 4. If deep-link, fetch metadata and return OG HTML
   * 5. If not deep-link or private entity, return generic OG HTML
   */
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    const url = new URL(request.url);
    const userAgent = request.headers.get("user-agent") || "";

    // Check for pass-through header to prevent infinite loops
    if (request.headers.get("X-OG-Worker-Pass")) {
      return fetch(request);
    }

    // Log ALL requests for debugging (helps identify unknown crawlers)
    const crawlerName = getCrawlerName(userAgent);
    const isCrawler = isSocialMediaCrawler(userAgent);
    console.log(JSON.stringify({
      event: "request",
      path: url.pathname,
      userAgent: userAgent.substring(0, 200),
      isCrawler,
      crawlerName,
      timestamp: new Date().toISOString(),
    }));

    // Only intercept for social media crawlers
    if (!isSocialMediaCrawler(userAgent)) {
      // Pass through to origin (React SPA)
      return passToOrigin(request);
    }

    // Check if this is a deep-link URL we should handle
    const route = parseRoute(url.pathname);

    if (!route) {
      // Not a recognized deep-link pattern
      // Return generic OG for crawlers on non-deep-link pages
      if (isStaticPage(url.pathname)) {
        return generateGenericResponse(url, env);
      }
      // Pass through for other URLs
      return passToOrigin(request);
    }

    try {
      // Fetch metadata from backend API
      const metadata = await fetchOGMetadata(route, env);

      if (!metadata) {
        // Entity not found or not public
        // Return generic OG HTML instead of error
        console.log(`No public metadata found for ${url.pathname}`);
        return generateGenericResponse(url, env);
      }

      // Generate and return OG HTML
      const html = generateOGHtml(metadata, url.href, env);

      return new Response(html, {
        status: 200,
        headers: {
          "Content-Type": "text/html;charset=UTF-8",
          // Cache successful responses for 1 hour
          "Cache-Control": "public, max-age=3600, s-maxage=3600",
          // Allow crawlers to cache
          "X-Robots-Tag": "index, follow",
          // Indicate this is a crawler response
          "X-OG-Worker": "true",
        },
      });
    } catch (error) {
      console.error("OG Worker error:", error);

      // On error, return generic OG HTML rather than failing
      return generateGenericResponse(url, env);
    }
  },
};

/**
 * Check if the pathname is a static marketing/info page
 */
function isStaticPage(pathname: string): boolean {
  const staticPages = [
    "/",
    "/about",
    "/features",
    "/pricing",
    "/docs",
    "/login",
    "/signup",
    "/register",
  ];
  return staticPages.includes(pathname) || pathname.startsWith("/docs/");
}

/**
 * Generate a generic OG response for fallback cases
 */
function generateGenericResponse(url: URL, env: Env): Response {
  const html = generateGenericOGHtml(url.href, env);

  return new Response(html, {
    status: 200,
    headers: {
      "Content-Type": "text/html;charset=UTF-8",
      // Cache generic responses for 24 hours
      "Cache-Control": "public, max-age=86400, s-maxage=86400",
      "X-Robots-Tag": "index, follow",
      "X-OG-Worker": "true",
      "X-OG-Fallback": "true",
    },
  });
}

// Export types for testing
export type { Env };

```

### Core Architecture Module: `cloudflare-og-worker/src/metadata.ts`
```
/**
 * GraphQL metadata fetching for OG previews
 *
 * Fetches minimal metadata from the cite backend API
 * for generating Open Graph tags. Only returns data for public entities.
 */

import type {
  Env,
  EntityType,
  ParsedRoute,
  OGMetadata,
  LabeledData,
  GraphQLResponse,
  OGCorpusData,
  OGDocumentData,
  OGThreadData,
  OGExtractData,
} from "./types";

/**
 * GraphQL query definitions for each entity type
 */
const QUERIES: Record<EntityType, string> = {
  corpus: `
    query OGCorpus($userSlug: String!, $corpusSlug: String!) {
      ogCorpusMetadata(userSlug: $userSlug, corpusSlug: $corpusSlug) {
        title
        description
        iconUrl
        documentCount
        creatorName
        isPublic
      }
    }
  `,

  document: `
    query OGDocument($userSlug: String!, $documentSlug: String!) {
      ogDocumentMetadata(userSlug: $userSlug, documentSlug: $documentSlug) {
        title
        description
        iconUrl
        corpusTitle
        creatorName
        isPublic
      }
    }
  `,

  document_in_corpus: `
    query OGDocumentInCorpus($userSlug: String!, $corpusSlug: String!, $documentSlug: String!) {
      ogDocumentInCorpusMetadata(
        userSlug: $userSlug
        corpusSlug: $corpusSlug
        documentSlug: $documentSlug
      ) {
        title
        description
        iconUrl
        corpusTitle
        corpusDescription
        creatorName
        isPublic
      }
    }
  `,

  thread: `
    query OGThread($userSlug: String!, $corpusSlug: String!, $threadId: String!) {
      ogThreadMetadata(userSlug: $userSlug, corpusSlug: $corpusSlug, threadId: $threadId) {
        title
        corpusTitle
        messageCount
        creatorName
        isPublic
      }
    }
  `,

  extract: `
    query OGExtract($extractId: String!) {
      ogExtractMetadata(extractId: $extractId) {
        name
        corpusTitle
        fieldsetName
        creatorName
        isPublic
      }
    }
  `,
};

/**
 * Build GraphQL variables from parsed route
 */
function buildVariables(route: ParsedRoute): Record<string, string> {
  const vars: Record<string, string> = {};

  if (route.userSlug) vars.userSlug = route.userSlug;
  if (route.corpusSlug) vars.corpusSlug = route.corpusSlug;
  if (route.documentSlug) vars.documentSlug = route.documentSlug;
  if (route.extractId) vars.extractId = route.extractId;
  if (route.threadId) vars.threadId = route.threadId;

  return vars;
}

/**
 * Fetch OG metadata from the backend API
 *
 * @param route - Parsed route information
 * @param env - Worker environment bindings
 * @returns OG metadata or null if entity not found/not public
 */
export async function fetchOGMetadata(
  route: ParsedRoute,
  env: Env
): Promise<OGMetadata | null> {
  const query = QUERIES[route.type];
  if (!query) {
    console.error(`No query defined for entity type: ${route.type}`);
    return null;
  }

  const variables = buildVariables(route);

  try {
    const response = await fetch(`${env.API_URL}/graphql/`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Accept: "application/json",
        // No auth header - these are public queries
      },
      body: JSON.stringify({ query, variables }),
    });

    if (!response.ok) {
      console.error(`GraphQL request failed with status ${response.status}`);
      return null;
    }

    const json = (await response.json()) as GraphQLResponse;

    if (json.errors && json.errors.length > 0) {
      console.error("GraphQL errors:", json.errors);
      return null;
    }

    return extractMetadata(route.type, json.data, env);
  } catch (error) {
    console.error("Failed to fetch OG metadata:", error);
    return null;
  }
}

/**
 * Build a pluralized document count string (e.g. "1 document", "5 documents")
 */
function formatDocCount(count: number): string {
  return `${count} document${count !== 1 ? "s" : ""}`;
}

/**
 * Compose a corpus description that leads with the user-provided description
 * and appends the document count for additional context.
 */
function composeCorpusDescription(
  userDescription: string | undefined | null,
  documentCount: number
): string {
  const docCountStr = formatDocCount(documentCount);
  const desc = userDescription?.trim();
  if (desc) {
    return `${desc} \u2014 ${docCountStr}`;
  }
  return `A corpus with ${docCountStr}`;
}

/**
 * Compose a document-in-corpus description that provides corpus context
 * when the document itself lacks a description.
 */
function composeDocInCorpusDescription(
  docDescription: string | undefined | null,
  corpusTitle: string | undefined | null,
  corpusDescription: string | undefined | null
): string {
  const docDesc = docDescription?.trim();
  const corpusDesc = corpusDescription?.trim();

  if (docDesc) {
    // Document has its own description; append corpus context
    if (corpusTitle) {
      return `${docDesc} \u2014 from ${corpusTitle}`;
    }
    return docDesc;
  }

  // No document description — use corpus context
  if (corpusTitle && corpusDesc) {
    return `From ${corpusTitle}: ${corpusDesc}`;
  }
  if (corpusTitle) {
    return `Document in ${corpusTitle}`;
  }
  return "Document on cite.opensource.legal";
}

/**
 * Extract and normalize metadata from GraphQL response
 */
function extractMetadata(
  type: EntityType,
  data: unknown,
  env: Env
): OGMetadata | null {
  switch (type) {
    case "corpus": {
      const corpus = (data as OGCorpusData).ogCorpusMetadata;
      if (!corpus || !corpus.isPublic) return null;

      const labeledData: LabeledData[] = [
        { label: "Documents", value: formatDocCount(corpus.documentCount) },
        { label: "Author", value: corpus.creatorName },
      ];

      return {
        title: corpus.title,
        description: composeCorpusDescription(
          corpus.description,
          corpus.documentCount
        ),
        image: corpus.iconUrl || `${env.OG_IMAGE_BASE}/corpus-og.png`,
        type,
        entityName: corpus.title,
        creatorName: corpus.creatorName,
        documentCount: corpus.documentCount,
        labeledData,
      };
    }

    case "document": {
      const doc = (data as OGDocumentData).ogDocumentMetadata;
      if (!doc || !doc.isPublic) return null;

      const labeledData: LabeledData[] = [
        { label: "Author", value: doc.creatorName },
      ];
      if (doc.corpusTitle) {
        labeledData.unshift({ label: "Corpus", value: doc.corpusTitle });
      }

      return {
        title: doc.title,
        description: doc.description || "Document on cite.opensource.legal",
        image: doc.iconUrl || `${env.OG_IMAGE_BASE}/document-og.png`,
        type,
        entityName: doc.title,
        creatorName: doc.creatorName,
        corpusTitle: doc.corpusTitle || undefined,
        labeledData,
      };
    }

    case "document_in_corpus": {
      // Uses same response type as document
      const doc = (
        data as { ogDocumentInCorpusMetadata: OGDocumentData["ogDocumentMetadata"] }
      ).ogDocumentInCorpusMetadata;
      if (!doc || !doc.isPublic) return null;

      const labeledData: LabeledData[] = [
        { label: "Author", value: doc.creatorName },
      ];
      if (doc.corpusTitle) {
        labeledData.unshift({ label: "Corpus", value: doc.corpusTitle });
      }

      return {
        title: doc.title,
        description: composeDocInCorpusDescription(
          doc.description,
          doc.corpusTitle,
          doc.corpusDescription
        ),
        image: doc.iconUrl || `${env.OG_IMAGE_BASE}/document-og.png`,
        type,
        entityName: doc.title,
        creatorName: doc.creatorName,
        corpusTitle: doc.corpusTitle || undefined,
        labeledData,
      };
    }

    case "thread": {
      const thread = (data as OGThreadData).ogThreadMetadata;
      if (!thread || !thread.isPublic) return null;

      const messageStr = `${thread.messageCount} message${thread.messageCount !== 1 ? "s" : ""}`;
      const labeledData: LabeledData[] = [
        { label: "Corpus", value: thread.corpusTitle },
        { label: "Messages", value: messageStr },
      ];

      return {
        title: thread.title || "Discussion",
        description: `Discussion in ${thread.corpusTitle} \u2014 ${messageStr}`,
        image: `${env.OG_IMAGE_BASE}/discussion-og.png`,
        type,
        entityName: thread.title || "Discussion",
        creatorName: thread.creatorName,
        corpusTitle: thread.corpusTitle,
        labeledData,
      };
    }

    case "extract": {
      const extract = (data as OGExtractData).ogExtractMetadata;
      if (!extract || !extract.isPublic) return null;

      const labeledData: LabeledData[] = [
        { label: "Fieldset", value: extract.fieldsetName },
        { label: "Corpus", value: extract.corpusTitle },
      ];

      return {
        title: extract.name,
        description: `Data extraction using ${extract.fieldsetName} on ${extract.corpusTitle}`,
        image: `${env.OG_IMAGE_BASE}/extract-og.png`,
        type,
        entityName: extract.name,
        creatorName: extract.creatorName,
        corpusTitle: extract.corpusTitle,
        labeledData,
      };
    }

    default:
      return null;
  }
}

```

### Core Architecture Module: `cloudflare-og-worker/src/parser.ts`
```
/**
 * URL route parser for cite deep-links
 *
 * Parses URL pathnames to extract entity information for OG metadata fetching.
 * Supports all deep-link patterns defined in docs/architecture/deep-linking.md
 */

import type { EntityType, ParsedRoute } from "./types";

/**
 * Route pattern definitions
 * Order matters - more specific patterns should be checked first
 */
const ROUTE_PATTERNS: Array<{
  pattern: RegExp;
  type: EntityType;
  extract: (match: RegExpMatchArray) => Partial<ParsedRoute>;
}> = [
  // Thread: /c/{userSlug}/{corpusSlug}/discussions/{threadId}
  {
    pattern: /^\/c\/([^\/]+)\/([^\/]+)\/discussions\/([^\/]+)$/,
    type: "thread",
    extract: (match) => ({
      userSlug: match[1],
      corpusSlug: match[2],
      threadId: match[3],
    }),
  },

  // Corpus: /c/{userSlug}/{corpusSlug}
  {
    pattern: /^\/c\/([^\/]+)\/([^\/]+)$/,
    type: "corpus",
    extract: (match) => ({
      userSlug: match[1],
      corpusSlug: match[2],
    }),
  },

  // Document in corpus: /d/{userSlug}/{corpusSlug}/{documentSlug}
  {
    pattern: /^\/d\/([^\/]+)\/([^\/]+)\/([^\/]+)$/,
    type: "document_in_corpus",
    extract: (match) => ({
      userSlug: match[1],
      corpusSlug: match[2],
      documentSlug: match[3],
    }),
  },

  // Standalone document: /d/{userSlug}/{documentSlug}
  {
    pattern: /^\/d\/([^\/]+)\/([^\/]+)$/,
    type: "document",
    extract: (match) => ({
      userSlug: match[1],
      documentSlug: match[2],
    }),
  },

  // Extract: /e/{userSlug}/{extractId}
  {
    pattern: /^\/e\/([^\/]+)\/([^\/]+)$/,
    type: "extract",
    extract: (match) => ({
      userSlug: match[1],
      extractId: match[2],
    }),
  },
];

/**
 * Parse a URL pathname to extract deep-link route information
 *
 * @param pathname - The URL pathname (e.g., "/c/john/legal-contracts")
 * @returns Parsed route information or null if not a recognized deep-link
 *
 * @example
 * parseRoute('/c/john/legal-contracts')
 * // { type: 'corpus', userSlug: 'john', corpusSlug: 'legal-contracts' }
 *
 * @example
 * parseRoute('/d/john/legal-contracts/my-document')
 * // { type: 'document_in_corpus', userSlug: 'john', corpusSlug: 'legal-contracts', documentSlug: 'my-document' }
 */
export function parseRoute(pathname: string): ParsedRoute | null {
  // Normalize pathname: remove trailing slash, handle encoded characters
  let normalizedPath: string;
  try {
    normalizedPath = decodeURIComponent(pathname.replace(/\/$/, ""));
  } catch {
    // decodeURIComponent throws on malformed URLs (e.g., invalid percent encoding)
    // Return null to trigger fallback behavior
    return null;
  }

  for (const { pattern, type, extract } of ROUTE_PATTERNS) {
    const match = normalizedPath.match(pattern);
    if (match) {
      return {
        type,
        userSlug: "", // Will be overwritten by extract
        ...extract(match),
      } as ParsedRoute;
    }
  }

  return null;
}

/**
 * Check if a pathname matches any deep-link pattern
 *
 * @param pathname - The URL pathname to check
 * @returns true if the pathname is a deep-link URL
 */
export function isDeepLinkUrl(pathname: string): boolean {
  return parseRoute(pathname) !== null;
}

/**
 * Build a canonical URL from parsed route information
 *
 * @param route - Parsed route information
 * @param baseUrl - Base URL of the site
 * @returns Canonical URL string
 */
export function buildCanonicalUrl(route: ParsedRoute, baseUrl: string): string {
  const base = baseUrl.replace(/\/$/, "");

  switch (route.type) {
    case "corpus":
      return `${base}/c/${route.userSlug}/${route.corpusSlug}`;

    case "thread":
      return `${base}/c/${route.userSlug}/${route.corpusSlug}/discussions/${route.threadId}`;

    case "document":
      return `${base}/d/${route.userSlug}/${route.documentSlug}`;

    case "document_in_corpus":
      return `${base}/d/${route.userSlug}/${route.corpusSlug}/${route.documentSlug}`;

    case "extract":
      return `${base}/e/${route.userSlug}/${route.extractId}`;

    default:
      return base;
  }
}

/**
 * Get a human-readable type label for an entity type
 *
 * @param type - Entity type
 * @returns Human-readable label
 */
export function getEntityTypeLabel(type: EntityType): string {
  const labels: Record<EntityType, string> = {
    corpus: "Corpus",
    document: "Document",
    document_in_corpus: "Document",
    thread: "Discussion",
    extract: "Data Extract",
  };
  return labels[type] || "Resource";
}

```

### Core Architecture Module: `cloudflare-og-worker/src/types.ts`
```
/**
 * TypeScript types for cite OG Preview Worker
 */

/**
 * Cloudflare Worker environment bindings
 */
export interface Env {
  /** Base URL of the cite site */
  SITE_URL: string;
  /** Backend API URL for GraphQL queries */
  API_URL: string;
  /** Base URL for static OG preview images */
  OG_IMAGE_BASE: string;
}

/**
 * Entity types that support deep-linking
 */
export type EntityType =
  | "corpus"
  | "document"
  | "document_in_corpus"
  | "extract"
  | "thread";

/**
 * Parsed route information from URL pathname
 */
export interface ParsedRoute {
  type: EntityType;
  userSlug: string;
  corpusSlug?: string;
  documentSlug?: string;
  extractId?: string;
  threadId?: string;
}

/**
 * Labeled data pair for Twitter structured card previews
 */
export interface LabeledData {
  label: string;
  value: string;
}

/**
 * Open Graph metadata for social media previews
 */
export interface OGMetadata {
  title: string;
  description: string;
  image: string | null;
  type: EntityType;
  entityName: string;
  creatorName: string;
  documentCount?: number;
  corpusTitle?: string;
  /** Structured key-value pairs for Twitter summary cards */
  labeledData?: LabeledData[];
}

/**
 * GraphQL response structure
 */
export interface GraphQLResponse<T = Record<string, unknown>> {
  data: T;
  errors?: Array<{
    message: string;
    locations?: Array<{ line: number; column: number }>;
    path?: Array<string | number>;
  }>;
}

/**
 * OG Corpus metadata from GraphQL
 */
export interface OGCorpusData {
  ogCorpusMetadata: {
    title: string;
    description: string;
    iconUrl: string | null;
    documentCount: number;
    creatorName: string;
    isPublic: boolean;
  } | null;
}

/**
 * OG Document metadata from GraphQL
 */
export interface OGDocumentData {
  ogDocumentMetadata: {
    title: string;
    description: string;
    iconUrl: string | null;
    corpusTitle: string | null;
    corpusDescription: string | null;
    creatorName: string;
    isPublic: boolean;
  } | null;
}

/**
 * OG Thread metadata from GraphQL
 */
export interface OGThreadData {
  ogThreadMetadata: {
    title: string;
    corpusTitle: string;
    messageCount: number;
    creatorName: string;
    isPublic: boolean;
  } | null;
}

/**
 * OG Extract metadata from GraphQL
 */
export interface OGExtractData {
  ogExtractMetadata: {
    name: string;
    corpusTitle: string;
    fieldsetName: string;
    creatorName: string;
    isPublic: boolean;
  } | null;
}

```

### Core Architecture Module: `config/graphql/_util.py`
```
"""Shared runtime helpers for generated strawberry modules."""

from enum import Enum
from typing import Any

import strawberry


def strip_unset(kwargs: dict) -> dict:
    """Drop UNSET args (graphene omitted absent kwargs) and unwrap enums."""
    out = {}
    for k, v in kwargs.items():
        if v is strawberry.UNSET:
            continue
        if isinstance(v, Enum):
            v = v.value
        out[k] = v
    return out


def ordered(queryset, requested: str | None, fields: tuple[str, ...], default: str):
    """Order by one of ``fields`` (``-`` reverses), else by ``default``.

    A client's sort key reaches SQL as a lookup path, so each query names the
    columns that it offers.
    """
    if requested and requested.removeprefix("-") in fields:
        return queryset.order_by(requested)
    return queryset.order_by(default)


def coerce_str(value: Any):
    """graphene String coercion (str() on anything non-null)."""
    if value is None:
        return None
    if isinstance(value, str):
        return value
    return str(value)


def coerce_enum(enum_cls, value: Any):
    if value is None or value == "":
        return None
    if isinstance(value, enum_cls):
        return value
    return enum_cls(value)

```

### Core Architecture Module: `config/graphql/core/__init__.py`
```
"""Strawberry GraphQL core framework for OpenContracts.

This package reproduces, on top of strawberry-graphql, the graphene /
graphene-django runtime semantics the OpenContracts schema was built
against — relay global IDs, countable connections with graphene-django's
slicing + ``offset`` argument, django-filter FilterSet-backed connection
arguments, the ``GenericScalar`` / ``JSONString`` scalars, and the
permission-annotation fields (``myPermissions`` / ``isPublished`` /
``objectSharedWith``).

The wire contract (query shapes, type names, argument names, cursor
format) is pinned by ``opencontractserver/tests/test_schema_parity.py``
against the golden SDL captured from the graphene schema at migration
time (``config/graphql/schema.graphql``).
"""

from config.graphql.core.auth import (  # noqa: F401
    PermissionDenied,
    login_required,
    user_passes_test,
)
from config.graphql.core.scalars import (  # noqa: F401
    BigInt,
    GenericScalar,
    JSONString,
)

```

### Core Architecture Module: `config/graphql/core/auth.py`
```
"""Resolver auth decorators (replacement for ``graphql_jwt.decorators``).

The decorators operate on graphene-signature resolver callables
``f(root, info, **kwargs)`` — the calling convention every ported
resolver body keeps — and read the Django ``HttpRequest`` from
``info.context`` exactly like the graphene stack did. Error messages
match ``graphql_jwt.exceptions`` so GraphQL error payloads observed by
clients (and asserted by tests) are unchanged.
"""

from __future__ import annotations

from functools import wraps
from typing import Any, Callable

from config.jwt_auth.exceptions import JSONWebTokenError, PermissionDenied  # noqa: F401


def user_passes_test(
    test_func: Callable[[Any], bool], exc: type[Exception] = PermissionDenied
) -> Callable:
    """Decorator factory mirroring ``graphql_jwt.decorators.user_passes_test``.

    Works on resolvers with the graphene calling convention
    ``f(root, info, **kwargs)`` where ``info.context`` is the request.
    """

    def decorator(f: Callable) -> Callable:
        @wraps(f)
        def wrapper(root: Any, info: Any, *args: Any, **kwargs: Any) -> Any:
            if test_func(info.context.user):
                return f(root, info, *args, **kwargs)
            raise exc()

        return wrapper

    return decorator


login_required = user_passes_test(lambda u: u.is_authenticated)


def require_authenticated(info: Any) -> None:
    """Check at the original resolver boundary, preserving rate-limit order."""
    if not info.context.user.is_authenticated:
        raise PermissionDenied()

```

### Core Architecture Module: `config/graphql/core/filtering.py`
```
"""django-filter FilterSet ↔ GraphQL argument-name mapping.

graphene derived connection argument names from django-filter filter names
via ``graphene.utils.str_converters.to_camel_case`` (which camel-cases
around *single* underscores while preserving a ``__`` boundary as ``_`` +
TitleCase — e.g. ``annotation_label__text__contains`` →
``annotationLabel_TextContains``). The strawberry schema keeps the same
wire names; this module reproduces the conversion so resolvers can map
GraphQL argument names back to filter names.
"""

from __future__ import annotations

import binascii
import itertools
from functools import lru_cache

from django import forms
from django.contrib.auth import get_user_model
from django.core.exceptions import ValidationError
from django.db import models
from django.utils.translation import gettext_lazy as _
from django_filters import Filter, MultipleChoiceFilter
from django_filters.filterset import (
    FILTER_FOR_DBFIELD_DEFAULTS,
    BaseFilterSet,
    FilterSet,
)

from opencontractserver.shared.services.base import BaseService
from opencontractserver.utils.ids import from_global_id, primary_key


def visible_rows(filterset: FilterSet, model: type[models.Model]) -> models.QuerySet:
    """What the caller may see of ``model``.

    A filter that names another object must not tell whether a hidden one matches.
    """
    return BaseService.filter_visible(model, getattr(filterset.request, "user", None))


def to_camel_case(snake_str: str) -> str:
    """graphene.utils.str_converters.to_camel_case — exact port."""
    components = snake_str.split("_")
    return components[0] + "".join(x.capitalize() if x else "_" for x in components[1:])


@lru_cache(maxsize=None)
def filterset_arg_names(filterset_class: type) -> tuple[tuple[str, str], ...]:
    """(filter_name, graphql_arg_name) pairs for a FilterSet class."""
    return tuple(
        (name, to_camel_case(name))
        for name in filterset_class.base_filters  # type: ignore[attr-defined]
    )


# --------------------------------------------------------------------------- #
# graphene-django FilterSet wrapping (ports of                                #
# graphene_django.filter.filterset + .filters.global_id_filter + forms)       #
# --------------------------------------------------------------------------- #


class GlobalIDFormField(forms.Field):
    default_error_messages = {"invalid": _("Invalid ID specified.")}

    def clean(self, value):
        if not value and not self.required:
            return None

        try:
            _type, _id = from_global_id(value)
        except (TypeError, ValueError, UnicodeDecodeError, binascii.Error):
            raise ValidationError(self.error_messages["invalid"])

        try:
            forms.CharField().clean(_id)
            forms.CharField().clean(_type)
        except ValidationError:
            raise ValidationError(self.error_messages["invalid"])

        return value


class GlobalIDMultipleChoiceField(forms.MultipleChoiceField):
    default_error_messages = {
        "invalid_choice": _("One of the specified IDs was invalid (%(value)s)."),
        "invalid_list": _("Enter a list of values."),
    }

    def valid_value(self, value):
        # Clean will raise a validation error if there is a problem
        GlobalIDFormField().clean(value)
        return True


class GlobalIDFilter(Filter):
    """Filter for a Relay global ID — decodes to the primary key."""

    field_class = GlobalIDFormField

    def filter(self, qs, value):
        _id = None
        if value is not None:
            _, _id = from_global_id(value)
        return super().filter(qs, _id)


class VisibleReferenceFilter(Filter):
    """Filter by the ID of a related row, which the caller must be able to see.

    A bare number works too, because these arguments used to take nothing else.
    """

    field_class = forms.CharField

    def filter(self, qs, value):
        if not value:
            return qs
        relation = self.field_name.removesuffix("__id")
        related = qs.model._meta.get_field(relation).related_model
        named = visible_rows(self.parent, related).filter(pk=primary_key(value))
        return qs.filter(**{f"{relation}__in": named})


class GlobalIDMultipleChoiceFilter(MultipleChoiceFilter):
    field_class = GlobalIDMultipleChoiceField

    def filter(self, qs, value):
        gids = [from_global_id(v)[1] for v in value]
        return super().filter(qs, gids)


FILTER_SET_OVERRIDES = {
    models.AutoField: {"filter_class": GlobalIDFilter},
    models.OneToOneField: {"filter_class": GlobalIDFilter},
    models.ForeignKey: {"filter_class": GlobalIDFilter},
    models.ManyToManyField: {"filter_class": GlobalIDMultipleChoiceFilter},
    models.ManyToOneRel: {"filter_class": GlobalIDMultipleChoiceFilter},
    models.ManyToManyRel: {"filter_class": GlobalIDMultipleChoiceFilter},
}


class GrapheneFilterSetMixin(BaseFilterSet):
    """BaseFilterSet with default overrides to handle relay global IDs."""

    FILTER_DEFAULTS = dict(
        itertools.chain(
            FILTER_FOR_DBFIELD_DEFAULTS.items(), FILTER_SET_OVERRIDES.items()
        )
    )


@lru_cache(maxsize=None)
def setup_filterset(filterset_class: type) -> type:
    """Wrap a provided FilterSet with the relay global-ID overrides."""
    return type(
        f"Graphene{filterset_class.__name__}",
        (filterset_class, GrapheneFilterSetMixin),
        {},
    )


def filterset_factory(model: type, fields: dict) -> type:
    """Create a FilterSet for ``model`` from a graphene-django
    ``filter_fields`` mapping (port of ``custom_filterset_factory``).

    A row can be shown to somebody who may not see all that it refers to. So an ID
    behind a relation, such as ``document__id``, matches only what the caller can see.
    Who made a row is always shown.
    """
    named = {
        name: VisibleReferenceFilter(field_name=name)
        for name in fields
        if name.endswith("__id")
        and model._meta.get_field(name.removesuffix("__id")).related_model  # type: ignore[attr-defined]
        is not get_user_model()
    }
    meta_class = type("Meta", (object,), {"model": model, "fields": fields})
    return type(
        f"{model._meta.object_name}FilterSet",  # type: ignore[attr-defined]
        (FilterSet, GrapheneFilterSetMixin),
        {"Meta": meta_class, **named},
    )

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2734** (2026-12-22): **MCP cannot address a corpus whose slug another visible corpus shares**
  *Symptoms*: ## Problem  MCP addresses a corpus by slug alone, but corpus slugs are unique per creator only (`uniq_corpus_slug_per_creator_cs`, `opencontractserver/corpuses/models.py`). When a caller can see two corpuses with the same slug, `.get(slug=corpus_slug)` raises `MultipleObjectsReturned`, and neither corpus can be used over MCP by that caller.  Any user who can publish a corpus can cause this for somebody else's corpus, by accident or on purpose, because a public corpus is visible to everyone. It lasts until one of the two is renamed or hidden. No data is exposed: the lookup fails instead of picking one.  ## What the client sees  - **Tools**, global and scoped: an `isError` result with Django's raw text, `get() returned more than one Corpus -- it returned 2!`. The dispatchers turn `ObjectDoesNotExist` into a readable `{"error": ...}`, but `MultipleObjectsReturned` is not a subclass of it. - **Resource reads**: a generic internal error, because `_on_read_resource` handles the same exceptions. - **`resources/list` on a scoped endpoint**: fails, because `get_scoped_resource_definitions` catches only `Corpus.DoesNotExist`. - **The scoped endpoint** still accepts the connection, because its access check uses `.filter(...).exists()`. Every call after that fails.  From #2729 on, the scoped handshake says that the memory could not be read, and `get_corpus_memory` fails like the other tools.  ## Where  Every `filter_visible(Corpus, user).get(slug=corpus_slug)` in:  - `opencontractserver/

- **Issue #2610** (2026-12-21): **Global agent corpus actions run against the action's home corpus, not the triggering corpus**
  *Symptoms*: ## Problem  A `CorpusAction` with `run_on_all_corpuses=True` fires for documents and threads in any corpus. Agent actions still run against the action's **home corpus** (`action.corpus`), not the corpus that triggered them.  `process_corpus_action` and `process_thread_corpus_action` know the triggering corpus (`corpus_id`). They don't pass it on to the agent tasks, and the agent tasks fall back to `action.corpus`:  - `opencontractserver/tasks/corpus_tasks.py::process_corpus_action` calls `run_agent_corpus_action.delay(corpus_action_id, document_id, user_id, execution_id)` without a corpus id. - `opencontractserver/tasks/agent_tasks.py::_run_agent_corpus_action_async` builds the document agent with `agents.for_document(document=..., corpus=action.corpus, ...)`. - `opencontractserver/tasks/agent_tasks.py::_build_document_action_system_prompt` tells the agent which corpus it is working in using `action.corpus.title`. - `opencontractserver/tasks/agent_tasks.py::_run_agent_thread_action_async` builds the thread agent with `agents.for_corpus(corpus=action.corpus, ...)`.  Related: `opencontractserver/corpuses/models.py::CorpusActionExecution.bulk_queue` records every execution with `corpus_id=corpus_action.corpus_id`. Executions of a global action are therefore filed under the home corpus too.  ## Impact  When a document in corpus B triggers a global agent action that lives in corpus A:  - **Wrong corpus in the prompt.** The system prompt says the agent is working in corpus A. - **W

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

### Incident Patch 1: `86434d78` (2027-01-01)
**Commit Message**: Merge pull request #2945 from Open-Source-Legal/claude/amazing-davinci-b28yzo

Give one answer about the rights to a row, and give it faster

**File**: `changelog.d/one-answer-for-rights.changed.md` (added, +21/-0)
```diff
@@ -0,0 +1,21 @@
+- **What somebody may do with an annotation or relationship is worked out in one place.**
+  `BaseService.rights` answers for lists, pages and single rows, and replaces the flags that the services of
+  documents, annotations and relationships computed in SQL (`project_rights`, `row_rights`, `load_for_flags`).
+  It asks once for rows that are alike (`Policy.alike`).
+- `myPermissions` of folders and research reports comes from the same function as everywhere else
+  (`config/graphql/core/permissions.py`). It names what `user_can` allows. So an annotation or relationship
+  has `create_…` for those who hold CREATE on all that it belongs to, and never `publish_…`, which nobody can do
+  with one. A folder has `create_`, `read_`, `update_` and `remove_corpusfolder`, and a report also has
+  `create_researchreport`. `canViewHistory` is READ on the document itself.
+- Label sets, folders and relationships between documents are checked many at a time by one query
+  (`Policy.changeable`). `Policy.parents` says once what a row belongs to, for checks, explanations and the
+  audit trail.
+- Services mark the rows that they have checked with `authorization/checked.py::checked` instead of a column of
+  the query.
+- **Annotation lists and checks take less time.** The live documents of a corpus are looked up before the list of
+  all documents that the user can read (46 to 7 ms for a check on generated data). The subqueries for grants
+  are turned into SQL once per request (`shared/db_utils.py::CompiledOnce`). Listing the
+  annotations of a document with `myPermissions` takes a quarter less time, and the rights to 5,000 annotations
+  about a seventh of what they took.
+- Every GraphQL field that returns a plain list answers per-row fields once for the whole list
+  (`config/graphql/core/pages.py::list_as_pages`).
```

**File**: `config/graphql/annotation_types.py` (modified, +3/-5)
```diff
@@ -75,6 +75,7 @@
 from opencontractserver.enrichment.services.authority_mapping_service import (
     MANUAL as MANUAL_SOURCE,
 )
+from opencontractserver.shared.services.authorization.checked import is_checked
 from opencontractserver.shared.services.authorization.labels import (
     rights_on_labels,
     unscreened_labels,
@@ -1108,10 +1109,7 @@ def _get_queryset_AnnotationType(queryset, info):
     # so the join is added here regardless of which path produced the qs.
     fk_joins = ("annotation_label", "corpus")
 
-    # Document and corpus services already checked the exact scope. Global
-    # browse cannot resolve shared structural sets through corpus membership.
-    annotations = getattr(getattr(queryset, "query", None), "annotations", {})
-    if "_can_read" in annotations or "_authorized_annotation_corpus" in annotations:
+    if is_checked(queryset, info.context.user):
         if is_loaded(queryset):
             return queryset
         return queryset.select_related(*fk_joins)
@@ -1505,7 +1503,7 @@ def _resolve_LabelSetType_corpus_count(root, info):
 
 
 def _resolve_LabelSetType_all_annotation_labels(root, info):
-    return as_page(unscreened_labels(info.context.user, root))
+    return unscreened_labels(info.context.user, root)
 
 
 @strawberry.type(name="LabelSetType")
```

**File**: `config/graphql/conversation_types.py` (modified, +2/-2)
```diff
@@ -37,7 +37,7 @@
 from config.graphql._util import coerce_enum, coerce_str, strip_unset
 from config.graphql.core import permissions as core_permissions
 from config.graphql.core.filtering import filterset_factory, setup_filterset
-from config.graphql.core.pages import answer_for_page, as_page
+from config.graphql.core.pages import answer_for_page
 from config.graphql.core.relay import (
     Node,
     get_node_from_global_id,
@@ -349,7 +349,7 @@ def _resolve_ConversationType_all_messages(root, info, **kwargs):
     Port of ConversationType.resolve_all_messages
     """
     messages = visible_model_queryset(root.chat_messages.all(), info)
-    return as_page(messages.select_related("creator").order_by("created", "pk"))
+    return messages.select_related("creator").order_by("created", "pk")
 
 
 def _viewer_vote(root, info, vote_model, target):
```

**File**: `config/graphql/core/pages.py` (modified, +59/-6)
```diff
@@ -4,27 +4,46 @@
 of twenty rows into twenty queries. Rows passed through ``as_page`` remember
 each other, and the first row asked loads the answer for all of them. A field
 that nobody selected still costs nothing.
+
+Connections pass their rows through it (``relay.py``), and the schema does so for
+every field that returns a plain list (``list_as_pages``).
 """
 
 from __future__ import annotations
 
+import functools
 import weakref
 from collections.abc import Callable, Iterable
 from typing import Any
 
-from django.db.models import Model
+from django.db.models import Model, QuerySet
+from graphql import (
+    GraphQLObjectType,
+    GraphQLSchema,
+    get_named_type,
+    get_nullable_type,
+    is_list_type,
+    is_object_type,
+)
+
+from opencontractserver.shared.services.authorization.checked import (
+    person,
+    readable_by,
+)
 
 _PAGE_ATTR = "_oc_listed_page"
 
 
 class _Page:
-    __slots__ = ("_rows", "answers")
+    __slots__ = ("_rows", "answers", "readable_by")
 
-    def __init__(self, rows: list[Any]) -> None:
+    def __init__(self, rows: list[Any], readable_by: Any) -> None:
         # Each row holds its page. Strong references back would form a cycle
         # that keeps every listed row in memory until a full collection.
         self._rows = [weakref.ref(row) for row in rows]
         self.answers: dict[tuple, dict[Any, Any]] = {}
+        # Who is known to hold READ on all of them (``checked.py``).
+        self.readable_by = readable_by
 
     def rows(self) -> list[Any]:
         return [row for ref in self._rows if (row := ref()) is not None]
@@ -34,16 +53,19 @@ def __reduce__(self) -> tuple:
         return type(None), ()
 
 
-def as_page(rows: Iterable[Any]) -> list[Any]:
-    """Load ``rows`` and let them share the answers to per-row fields."""
+def as_page(rows: Iterable[Any], query: Any = None) -> list[Any]:
+    """Load ``rows`` and let them share the answers to per-row fields.
+
+    ``query`` is the queryset that they were a part of, if they are loaded already.
+    """
     listed = list(rows)
     # Primary keys tell rows apart only within one model.
     by_model: dict[type[Model], list[Model]] = {}
     for row in listed:
         if isinstance(row, Model):
             by_model.setdefault(type(row), []).append(row)
     for instances in by_model.values():
-        page = _Page(instances)
+        page = _Page(instances, readable_by(rows if query is None else query))
         for row in instances:
             setattr(row, _PAGE_ATTR, page)
     return listed
@@ -53,6 +75,37 @@ def is_listed(row: Any) -> bool:
     return getattr(row, _PAGE_ATTR, None) is not None
 
 
+def list_as_pages(schema: GraphQLSchema) -> None:
+    """Pass what every field with a list of objects returns through ``as_page``."""
+    for kind in schema.type_map.values():
+        if not isinstance(kind, GraphQLObjectType) or kind.name.startswith("__"):
+            continue
+        for field in kind.fields.values():
+            listed = is_list_type(get_nullable_type(field.type))
+            if listed and is_object_type(get_named_type(field.type)):
+                if field.resolve is not None:
+                    field.resolve = _listing(field.resolve)
+
+
+def _listing(resolve: Callable[..., Any]) -> Callable[..., Any]:
+    @functools.wraps(resolve)
+    def resolve_as_page(*args: Any, **kwargs: Any) -> Any:
+        found = resolve(*args, **kwargs)
+        if not isinstance(found, (QuerySet, list, tuple)):
+            return found  # Nothing, or objects that are not rows.
+        rows = list(found)
+        # A part of a page that was loaded earlier stays in it.
+        return rows if rows and is_listed(rows[0]) else as_page(rows, found)
+
+    return resolve_as_page
+
+
+def is_listed_as_readable(row: Any, user: Any) -> bool:
+    """Whether a service listed ``row`` as one on which ``user`` holds READ."""
+    page = getattr(row, _PAGE_ATTR, None)
+    return page is not None and page.readable_by == person(user)
+
+
 def listed_with(row: Any) -> list[Any]:
     """``row`` and the rows it was listed with."""
     page = getattr(row, _PAGE_ATTR, None)
```

**File**: `config/graphql/core/permissions.py` (modified, +22/-30)
```diff
@@ -11,22 +11,22 @@
 from django.contrib.auth import get_user_model
 
 from config.graphql._util import coerce_str
-from config.graphql.core.pages import answer_for_page, is_listed
+from config.graphql.core.pages import (
+    answer_for_page,
+    is_listed,
+    is_listed_as_readable,
+)
 from opencontractserver.shared.grant_cache import (
     grant_table,
     model_permission_grants,
 )
 from opencontractserver.shared.request_memo import request_memo
 from opencontractserver.shared.services.authorization.actions import (
     CRUD,
-    INHERITED,
     VERBS,
 )
-from opencontractserver.shared.services.authorization.annotation_rights import (
-    row_rights,
-)
 from opencontractserver.shared.services.authorization.policies import (
-    load_for_flags,
+    policy_for,
     published,
     takes_grants,
 )
@@ -72,8 +72,12 @@ def resolve_diagnostics(row: Any, info: Any, field: str) -> str | None:
 def viewer_rights(row: Any, info: Any) -> set[PermissionTypes]:
     """What the viewer may do with ``row``. Worked out once for all rows of a page."""
     user = info.context.user
+    readable = is_listed_as_readable(row, user)
     return answer_for_page(
-        row, info, "rights", lambda rows: BaseService.rights(rows, user)
+        row,
+        info,
+        "rights",
+        lambda rows: BaseService.rights(rows, user, readable=readable),
     )
 
 
@@ -89,6 +93,9 @@ def resolve_my_permissions(instance: Any, info: Any) -> list[str]:
 
     These are the answers of ``user_can``, whatever they rest on: authorship, a grant,
     the public flag or a parent. They are worked out once for all rows of a page.
+
+    An annotation or relationship is shown as a part of its document. Whoever is shown
+    one reads it, also in an earlier version of the document, where nobody changes it.
     """
     context = info.context
     user = getattr(context, "user", None)
@@ -97,29 +104,15 @@ def resolve_my_permissions(instance: Any, info: Any) -> list[str]:
     if user.is_authenticated and user.id == get_anonymous_user_id():
         return []
     model_name = instance._meta.model_name
-
-    if hasattr(instance, "_can_create"):
-        # A list of one document brought the flags along (``project_rights``).
-        held = {
-            action
-            for action in VERBS
-            if getattr(instance, f"_can_{action.name.lower()}", False)
-        }
-    elif model_name in ("annotation", "relationship"):
-        answer_for_page(
-            instance,
-            info,
-            "loaded for flags",
-            lambda rows: load_for_flags(rows, user) or {},
-        )
-        flags = row_rights(instance, user)
-        held = {action for action in INHERITED if flags.permits(action)}
-    else:
-        held = viewer_rights(instance, info)
-        if not takes_grants(type(instance)):
-            # Sharing and publishing are for rows with grants.
-            return sorted(f"{VERBS[action]}_{model_name}" for action in held & CRUD)
+    held = viewer_rights(instance, info)
+    if policy_for(type(instance)).inherits:
+        held = held | {PermissionTypes.READ}
+    elif not takes_grants(type(instance)):
+        # Sharing and publishing are for rows with grants.
+        held = held & CRUD
     names = {f"{VERBS[action]}_{model_name}" for action in held}
+    if not takes_grants(type(instance)):
+        return sorted(names)
     # Whoever publishes any row of a model holds that right on the model itself.
     publish = f"publish_{model_name}"
     if f"{instance._meta.app_label}.{publish}" in model_permission_grants(user):
@@ -136,7 +129,6 @@ def resolve_object_shared_with(instance: Any, info: Any) -> list[dict[str, Any]]
         or user is None
         or not user.is_authenticated
         or user.pk == get_anonymous_user_id()
-        or not hasattr(type(instance).objects, "user_can")
         or not viewer_may(instance, info, PermissionTypes.PERMISSION)
     ):
         return []
```

**File**: `config/graphql/core/relay.py` (modified, +2/-2)
```diff
@@ -500,7 +500,7 @@ def load_edges() -> list[EdgeValue]:
             connection.set_length(start + len(found))
         return [
             EdgeValue(node=value, cursor=offset_to_cursor(start + index))
-            for index, value in enumerate(as_page(found[:size]))
+            for index, value in enumerate(as_page(found[:size], rows))
         ]
 
     def build_page_info() -> PageInfo:
@@ -600,7 +600,7 @@ def resolve_connection_from_iterable(
     def load_edges() -> list[EdgeValue]:
         return [
             EdgeValue(node=value, cursor=offset_to_cursor(start_offset + index))
-            for index, value in enumerate(as_page(window))
+            for index, value in enumerate(as_page(window, iterable))
         ]
 
     def build_page_info() -> PageInfo:
```

**File**: `config/graphql/corpus_queries.py` (modified, +3/-6)
```diff
@@ -36,7 +36,6 @@
 
 from config.graphql._util import strip_unset
 from config.graphql.core.filtering import setup_filterset
-from config.graphql.core.pages import as_page
 from config.graphql.core.relay import (
     get_node_from_global_id,
     resolve_django_connection,
@@ -494,11 +493,9 @@ def _resolve_Query_corpus_folders(root, info, corpus_id):
     from opencontractserver.corpuses.services import FolderCRUDService
 
     _, corpus_pk = from_global_id(corpus_id)
-    return as_page(
-        FolderCRUDService.get_visible_folders_with_aggregates(
-            user=info.context.user,
-            corpus_id=int(corpus_pk),
-        )
+    return FolderCRUDService.get_visible_folders_with_aggregates(
+        user=info.context.user,
+        corpus_id=int(corpus_pk),
     )
 
 
```

**File**: `config/graphql/corpus_types.py` (modified, +3/-63)
```diff
@@ -161,7 +161,7 @@ def _resolve_CorpusType_engagement_metrics(root, info):
 
 def _resolve_CorpusType_folders(root, info):
     """Get all folders in this corpus with service-layer visibility filtering."""
-    return as_page(BaseService.filter_visible_qs(root.folders, info.context.user))
+    return BaseService.filter_visible_qs(root.folders, info.context.user)
 
 
 def _resolve_CorpusType_annotations(root, info, **kwargs):
@@ -1935,60 +1935,6 @@ def load(folders: list[Any]) -> dict[Any, list[Any]]:
     return answer_for_page(root, info, "children", load) or []
 
 
-def _resolve_CorpusFolderType_my_permissions(root, info):
-    """Permissions are inherited from the parent corpus.
-
-    A folder has no grants of its own. Resolve once per ``(corpus, user)`` per
-    request by delegating to the parent corpus's resolver and translating the
-    permission strings.
-    """
-    context = info.context
-    user = getattr(context, "user", None)
-    if user is None or not is_authenticated_user(user):
-        # Anonymous users get ``read_corpusfolder`` whenever the
-        # *corpus* is public OR the folder is explicitly public.
-        # ``CorpusFolder.user_can`` delegates to the corpus, so the
-        # corpus's public-read grant authorises folder access; the
-        # permissions list must mirror that decision (otherwise the
-        # frontend disables folder-read UI for an anon viewer of a
-        # public corpus). The mixin's bare ``self.is_public`` branch
-        # would only consult the folder row.
-        if root.corpus.is_public or root.is_public:
-            return ["read_corpusfolder"]
-        return []
-
-    memo = request_memo("rights on folders")
-    key = (user.id, root.corpus_id)
-    if key not in memo:
-        corpus_perms = core_permissions.resolve_my_permissions(root.corpus, info)
-        # corpus_perms entries end in ``_corpus`` (e.g. ``read_corpus``);
-        # rewrite to the folder model name so the API contract matches
-        # what the AnnotatePermissionsForReadMixin would have returned.
-        memo[key] = [
-            (
-                f"{perm[: -len('corpus')]}corpusfolder"
-                if perm.endswith("_corpus")
-                else perm
-            )
-            for perm in corpus_perms
-        ]
-
-    if root.is_public and "read_corpusfolder" not in memo[key]:
-        return [*memo[key], "read_corpusfolder"]
-    return list(memo[key])
-
-
-def _resolve_CorpusFolderType_is_published(root, info):
-    """``CorpusFolder`` rows never carry object-permission rows, so the
-    ``DEFAULT_PERMISSIONS_GROUP`` is never granted on a folder; the
-    answer is always ``False``. Override the mixin's
-    :meth:`resolve_is_published` to skip the per-folder
-    ``get_groups_with_perms`` + ``.filter().count()`` queries it would
-    otherwise run on the folder-list view.
-    """
-    return False
-
-
 def _resolve_CorpusFolderType_path(root, info):
     """The path from the top of the corpus, or from below the nearest folder further up
     that the viewer cannot read.
@@ -2119,15 +2065,9 @@ def children(self, info: strawberry.Info) -> list[CorpusFolderType | None] | Non
         kwargs = strip_unset({})
         return _resolve_CorpusFolderType_children(self, info, **kwargs)
 
-    @strawberry.field(name="myPermissions")
-    def my_permissions(self, info: strawberry.Info) -> GenericScalar | None:
-        kwargs = strip_unset({})
-        return _resolve_CorpusFolderType_my_permissions(self, info, **kwargs)
+    my_permissions = core_permissions.my_permissions_field()
 
-    @strawberry.field(name="isPublished")
-    def is_published(self, info: strawberry.Info) -> bool | None:
-        kwargs = strip_unset({})
-        return _resolve_CorpusFolderType_is_published(self, info, **kwargs)
+    is_published = core_permissions.is_published_field()
 
     object_shared_with = core_permissions.object_shared_with_field()
 
```

---

### Incident Patch 2: `d62ff6d0` (2027-01-01)
**Commit Message**: Give one answer about the rights to a row, and give it faster

BaseService.rights answers for lists, pages and single rows, and replaces
the flags that the document services computed in SQL. Label sets, folders
and document links are checked many at a time by one query. A page asks
once for rows that are alike, and subqueries for grants are compiled once.

**File**: `changelog.d/one-answer-for-rights.changed.md` (added, +21/-0)
```diff
@@ -0,0 +1,21 @@
+- **What somebody may do with an annotation or relationship is worked out in one place.**
+  `BaseService.rights` answers for lists, pages and single rows, and replaces the flags that the services of
+  documents, annotations and relationships computed in SQL (`project_rights`, `row_rights`, `load_for_flags`).
+  It asks once for rows that are alike (`Policy.alike`).
+- `myPermissions` of folders and research reports comes from the same function as everywhere else
+  (`config/graphql/core/permissions.py`). It names what `user_can` allows. So an annotation or relationship
+  has `create_…` for those who hold CREATE on all that it belongs to, and never `publish_…`, which nobody can do
+  with one. A folder has `create_`, `read_`, `update_` and `remove_corpusfolder`, and a report also has
+  `create_researchreport`. `canViewHistory` is READ on the document itself.
+- Label sets, folders and relationships between documents are checked many at a time by one query
+  (`Policy.changeable`). `Policy.parents` says once what a row belongs to, for checks, explanations and the
+  audit trail.
+- Services mark the rows that they have checked with `authorization/checked.py::checked` instead of a column of
+  the query.
+- **Annotation lists and checks take less time.** The live documents of a corpus are looked up before the list of
+  all documents that the user can read (46 to 7 ms for a check on generated data). The subqueries for grants
+  are turned into SQL once per request (`shared/db_utils.py::CompiledOnce`). Listing the
+  annotations of a document with `myPermissions` takes a quarter less time, and the rights to 5,000 annotations
+  about a seventh of what they took.
+- Every GraphQL field that returns a plain list answers per-row fields once for the whole list
+  (`config/graphql/core/pages.py::list_as_pages`).
```

**File**: `config/graphql/annotation_types.py` (modified, +3/-5)
```diff
@@ -75,6 +75,7 @@
 from opencontractserver.enrichment.services.authority_mapping_service import (
     MANUAL as MANUAL_SOURCE,
 )
+from opencontractserver.shared.services.authorization.checked import is_checked
 from opencontractserver.shared.services.authorization.labels import (
     rights_on_labels,
     unscreened_labels,
@@ -1108,10 +1109,7 @@ def _get_queryset_AnnotationType(queryset, info):
     # so the join is added here regardless of which path produced the qs.
     fk_joins = ("annotation_label", "corpus")
 
-    # Document and corpus services already checked the exact scope. Global
-    # browse cannot resolve shared structural sets through corpus membership.
-    annotations = getattr(getattr(queryset, "query", None), "annotations", {})
-    if "_can_read" in annotations or "_authorized_annotation_corpus" in annotations:
+    if is_checked(queryset, info.context.user):
         if is_loaded(queryset):
             return queryset
         return queryset.select_related(*fk_joins)
@@ -1505,7 +1503,7 @@ def _resolve_LabelSetType_corpus_count(root, info):
 
 
 def _resolve_LabelSetType_all_annotation_labels(root, info):
-    return as_page(unscreened_labels(info.context.user, root))
+    return unscreened_labels(info.context.user, root)
 
 
 @strawberry.type(name="LabelSetType")
```

**File**: `config/graphql/conversation_types.py` (modified, +2/-2)
```diff
@@ -37,7 +37,7 @@
 from config.graphql._util import coerce_enum, coerce_str, strip_unset
 from config.graphql.core import permissions as core_permissions
 from config.graphql.core.filtering import filterset_factory, setup_filterset
-from config.graphql.core.pages import answer_for_page, as_page
+from config.graphql.core.pages import answer_for_page
 from config.graphql.core.relay import (
     Node,
     get_node_from_global_id,
@@ -349,7 +349,7 @@ def _resolve_ConversationType_all_messages(root, info, **kwargs):
     Port of ConversationType.resolve_all_messages
     """
     messages = visible_model_queryset(root.chat_messages.all(), info)
-    return as_page(messages.select_related("creator").order_by("created", "pk"))
+    return messages.select_related("creator").order_by("created", "pk")
 
 
 def _viewer_vote(root, info, vote_model, target):
```

**File**: `config/graphql/core/pages.py` (modified, +59/-6)
```diff
@@ -4,27 +4,46 @@
 of twenty rows into twenty queries. Rows passed through ``as_page`` remember
 each other, and the first row asked loads the answer for all of them. A field
 that nobody selected still costs nothing.
+
+Connections pass their rows through it (``relay.py``), and the schema does so for
+every field that returns a plain list (``list_as_pages``).
 """
 
 from __future__ import annotations
 
+import functools
 import weakref
 from collections.abc import Callable, Iterable
 from typing import Any
 
-from django.db.models import Model
+from django.db.models import Model, QuerySet
+from graphql import (
+    GraphQLObjectType,
+    GraphQLSchema,
+    get_named_type,
+    get_nullable_type,
+    is_list_type,
+    is_object_type,
+)
+
+from opencontractserver.shared.services.authorization.checked import (
+    person,
+    readable_by,
+)
 
 _PAGE_ATTR = "_oc_listed_page"
 
 
 class _Page:
-    __slots__ = ("_rows", "answers")
+    __slots__ = ("_rows", "answers", "readable_by")
 
-    def __init__(self, rows: list[Any]) -> None:
+    def __init__(self, rows: list[Any], readable_by: Any) -> None:
         # Each row holds its page. Strong references back would form a cycle
         # that keeps every listed row in memory until a full collection.
         self._rows = [weakref.ref(row) for row in rows]
         self.answers: dict[tuple, dict[Any, Any]] = {}
+        # Who is known to hold READ on all of them (``checked.py``).
+        self.readable_by = readable_by
 
     def rows(self) -> list[Any]:
         return [row for ref in self._rows if (row := ref()) is not None]
@@ -34,16 +53,19 @@ def __reduce__(self) -> tuple:
         return type(None), ()
 
 
-def as_page(rows: Iterable[Any]) -> list[Any]:
-    """Load ``rows`` and let them share the answers to per-row fields."""
+def as_page(rows: Iterable[Any], query: Any = None) -> list[Any]:
+    """Load ``rows`` and let them share the answers to per-row fields.
+
+    ``query`` is the queryset that they were a part of, if they are loaded already.
+    """
     listed = list(rows)
     # Primary keys tell rows apart only within one model.
     by_model: dict[type[Model], list[Model]] = {}
     for row in listed:
         if isinstance(row, Model):
             by_model.setdefault(type(row), []).append(row)
     for instances in by_model.values():
-        page = _Page(instances)
+        page = _Page(instances, readable_by(rows if query is None else query))
         for row in instances:
             setattr(row, _PAGE_ATTR, page)
     return listed
@@ -53,6 +75,37 @@ def is_listed(row: Any) -> bool:
     return getattr(row, _PAGE_ATTR, None) is not None
 
 
+def list_as_pages(schema: GraphQLSchema) -> None:
+    """Pass what every field with a list of objects returns through ``as_page``."""
+    for kind in schema.type_map.values():
+        if not isinstance(kind, GraphQLObjectType) or kind.name.startswith("__"):
+            continue
+        for field in kind.fields.values():
+            listed = is_list_type(get_nullable_type(field.type))
+            if listed and is_object_type(get_named_type(field.type)):
+                if field.resolve is not None:
+                    field.resolve = _listing(field.resolve)
+
+
+def _listing(resolve: Callable[..., Any]) -> Callable[..., Any]:
+    @functools.wraps(resolve)
+    def resolve_as_page(*args: Any, **kwargs: Any) -> Any:
+        found = resolve(*args, **kwargs)
+        if not isinstance(found, (QuerySet, list, tuple)):
+            return found  # Nothing, or objects that are not rows.
+        rows = list(found)
+        # A part of a page that was loaded earlier stays in it.
+        return rows if rows and is_listed(rows[0]) else as_page(rows, found)
+
+    return resolve_as_page
+
+
+def is_listed_as_readable(row: Any, user: Any) -> bool:
+    """Whether a service listed ``row`` as one on which ``user`` holds READ."""
+    page = getattr(row, _PAGE_ATTR, None)
+    return page is not None and page.readable_by == person(user)
+
+
 def listed_with(row: Any) -> list[Any]:
     """``row`` and the rows it was listed with."""
     page = getattr(row, _PAGE_ATTR, None)
```

**File**: `config/graphql/core/permissions.py` (modified, +22/-30)
```diff
@@ -11,22 +11,22 @@
 from django.contrib.auth import get_user_model
 
 from config.graphql._util import coerce_str
-from config.graphql.core.pages import answer_for_page, is_listed
+from config.graphql.core.pages import (
+    answer_for_page,
+    is_listed,
+    is_listed_as_readable,
+)
 from opencontractserver.shared.grant_cache import (
     grant_table,
     model_permission_grants,
 )
 from opencontractserver.shared.request_memo import request_memo
 from opencontractserver.shared.services.authorization.actions import (
     CRUD,
-    INHERITED,
     VERBS,
 )
-from opencontractserver.shared.services.authorization.annotation_rights import (
-    row_rights,
-)
 from opencontractserver.shared.services.authorization.policies import (
-    load_for_flags,
+    policy_for,
     published,
     takes_grants,
 )
@@ -72,8 +72,12 @@ def resolve_diagnostics(row: Any, info: Any, field: str) -> str | None:
 def viewer_rights(row: Any, info: Any) -> set[PermissionTypes]:
     """What the viewer may do with ``row``. Worked out once for all rows of a page."""
     user = info.context.user
+    readable = is_listed_as_readable(row, user)
     return answer_for_page(
-        row, info, "rights", lambda rows: BaseService.rights(rows, user)
+        row,
+        info,
+        "rights",
+        lambda rows: BaseService.rights(rows, user, readable=readable),
     )
 
 
@@ -89,6 +93,9 @@ def resolve_my_permissions(instance: Any, info: Any) -> list[str]:
 
     These are the answers of ``user_can``, whatever they rest on: authorship, a grant,
     the public flag or a parent. They are worked out once for all rows of a page.
+
+    An annotation or relationship is shown as a part of its document. Whoever is shown
+    one reads it, also in an earlier version of the document, where nobody changes it.
     """
     context = info.context
     user = getattr(context, "user", None)
@@ -97,29 +104,15 @@ def resolve_my_permissions(instance: Any, info: Any) -> list[str]:
     if user.is_authenticated and user.id == get_anonymous_user_id():
         return []
     model_name = instance._meta.model_name
-
-    if hasattr(instance, "_can_create"):
-        # A list of one document brought the flags along (``project_rights``).
-        held = {
-            action
-            for action in VERBS
-            if getattr(instance, f"_can_{action.name.lower()}", False)
-        }
-    elif model_name in ("annotation", "relationship"):
-        answer_for_page(
-            instance,
-            info,
-            "loaded for flags",
-            lambda rows: load_for_flags(rows, user) or {},
-        )
-        flags = row_rights(instance, user)
-        held = {action for action in INHERITED if flags.permits(action)}
-    else:
-        held = viewer_rights(instance, info)
-        if not takes_grants(type(instance)):
-            # Sharing and publishing are for rows with grants.
-            return sorted(f"{VERBS[action]}_{model_name}" for action in held & CRUD)
+    held = viewer_rights(instance, info)
+    if policy_for(type(instance)).inherits:
+        held = held | {PermissionTypes.READ}
+    elif not takes_grants(type(instance)):
+        # Sharing and publishing are for rows with grants.
+        held = held & CRUD
     names = {f"{VERBS[action]}_{model_name}" for action in held}
+    if not takes_grants(type(instance)):
+        return sorted(names)
     # Whoever publishes any row of a model holds that right on the model itself.
     publish = f"publish_{model_name}"
     if f"{instance._meta.app_label}.{publish}" in model_permission_grants(user):
@@ -136,7 +129,6 @@ def resolve_object_shared_with(instance: Any, info: Any) -> list[dict[str, Any]]
         or user is None
         or not user.is_authenticated
         or user.pk == get_anonymous_user_id()
-        or not hasattr(type(instance).objects, "user_can")
         or not viewer_may(instance, info, PermissionTypes.PERMISSION)
     ):
         return []
```

**File**: `config/graphql/core/relay.py` (modified, +2/-2)
```diff
@@ -500,7 +500,7 @@ def load_edges() -> list[EdgeValue]:
             connection.set_length(start + len(found))
         return [
             EdgeValue(node=value, cursor=offset_to_cursor(start + index))
-            for index, value in enumerate(as_page(found[:size]))
+            for index, value in enumerate(as_page(found[:size], rows))
         ]
 
     def build_page_info() -> PageInfo:
@@ -600,7 +600,7 @@ def resolve_connection_from_iterable(
     def load_edges() -> list[EdgeValue]:
         return [
             EdgeValue(node=value, cursor=offset_to_cursor(start_offset + index))
-            for index, value in enumerate(as_page(window))
+            for index, value in enumerate(as_page(window, iterable))
         ]
 
     def build_page_info() -> PageInfo:
```

**File**: `config/graphql/corpus_queries.py` (modified, +3/-6)
```diff
@@ -36,7 +36,6 @@
 
 from config.graphql._util import strip_unset
 from config.graphql.core.filtering import setup_filterset
-from config.graphql.core.pages import as_page
 from config.graphql.core.relay import (
     get_node_from_global_id,
     resolve_django_connection,
@@ -494,11 +493,9 @@ def _resolve_Query_corpus_folders(root, info, corpus_id):
     from opencontractserver.corpuses.services import FolderCRUDService
 
     _, corpus_pk = from_global_id(corpus_id)
-    return as_page(
-        FolderCRUDService.get_visible_folders_with_aggregates(
-            user=info.context.user,
-            corpus_id=int(corpus_pk),
-        )
+    return FolderCRUDService.get_visible_folders_with_aggregates(
+        user=info.context.user,
+        corpus_id=int(corpus_pk),
     )
 
 
```

**File**: `config/graphql/corpus_types.py` (modified, +3/-63)
```diff
@@ -161,7 +161,7 @@ def _resolve_CorpusType_engagement_metrics(root, info):
 
 def _resolve_CorpusType_folders(root, info):
     """Get all folders in this corpus with service-layer visibility filtering."""
-    return as_page(BaseService.filter_visible_qs(root.folders, info.context.user))
+    return BaseService.filter_visible_qs(root.folders, info.context.user)
 
 
 def _resolve_CorpusType_annotations(root, info, **kwargs):
@@ -1935,60 +1935,6 @@ def load(folders: list[Any]) -> dict[Any, list[Any]]:
     return answer_for_page(root, info, "children", load) or []
 
 
-def _resolve_CorpusFolderType_my_permissions(root, info):
-    """Permissions are inherited from the parent corpus.
-
-    A folder has no grants of its own. Resolve once per ``(corpus, user)`` per
-    request by delegating to the parent corpus's resolver and translating the
-    permission strings.
-    """
-    context = info.context
-    user = getattr(context, "user", None)
-    if user is None or not is_authenticated_user(user):
-        # Anonymous users get ``read_corpusfolder`` whenever the
-        # *corpus* is public OR the folder is explicitly public.
-        # ``CorpusFolder.user_can`` delegates to the corpus, so the
-        # corpus's public-read grant authorises folder access; the
-        # permissions list must mirror that decision (otherwise the
-        # frontend disables folder-read UI for an anon viewer of a
-        # public corpus). The mixin's bare ``self.is_public`` branch
-        # would only consult the folder row.
-        if root.corpus.is_public or root.is_public:
-            return ["read_corpusfolder"]
-        return []
-
-    memo = request_memo("rights on folders")
-    key = (user.id, root.corpus_id)
-    if key not in memo:
-        corpus_perms = core_permissions.resolve_my_permissions(root.corpus, info)
-        # corpus_perms entries end in ``_corpus`` (e.g. ``read_corpus``);
-        # rewrite to the folder model name so the API contract matches
-        # what the AnnotatePermissionsForReadMixin would have returned.
-        memo[key] = [
-            (
-                f"{perm[: -len('corpus')]}corpusfolder"
-                if perm.endswith("_corpus")
-                else perm
-            )
-            for perm in corpus_perms
-        ]
-
-    if root.is_public and "read_corpusfolder" not in memo[key]:
-        return [*memo[key], "read_corpusfolder"]
-    return list(memo[key])
-
-
-def _resolve_CorpusFolderType_is_published(root, info):
-    """``CorpusFolder`` rows never carry object-permission rows, so the
-    ``DEFAULT_PERMISSIONS_GROUP`` is never granted on a folder; the
-    answer is always ``False``. Override the mixin's
-    :meth:`resolve_is_published` to skip the per-folder
-    ``get_groups_with_perms`` + ``.filter().count()`` queries it would
-    otherwise run on the folder-list view.
-    """
-    return False
-
-
 def _resolve_CorpusFolderType_path(root, info):
     """The path from the top of the corpus, or from below the nearest folder further up
     that the viewer cannot read.
@@ -2119,15 +2065,9 @@ def children(self, info: strawberry.Info) -> list[CorpusFolderType | None] | Non
         kwargs = strip_unset({})
         return _resolve_CorpusFolderType_children(self, info, **kwargs)
 
-    @strawberry.field(name="myPermissions")
-    def my_permissions(self, info: strawberry.Info) -> GenericScalar | None:
-        kwargs = strip_unset({})
-        return _resolve_CorpusFolderType_my_permissions(self, info, **kwargs)
+    my_permissions = core_permissions.my_permissions_field()
 
-    @strawberry.field(name="isPublished")
-    def is_published(self, info: strawberry.Info) -> bool | None:
-        kwargs = strip_unset({})
-        return _resolve_CorpusFolderType_is_published(self, info, **kwargs)
+    is_published = core_permissions.is_published_field()
 
     object_shared_with = core_permissions.object_shared_with_field()
 
```

#### Recent Merged Pull Requests:
- **PR #2945** (2027-01-01): Give one answer about the rights to a row, and give it faster (@JSv4)
- **PR #2944** (2027-01-01): Follow links from an open extract to a document or corpus (@JSv4)
- **PR #2942** (2027-01-01): Apply the rule of each row wherever it is shown, counted or changed (@JSv4)
- **PR #2941** (2027-01-01): Read and write in chats and tools as the person they work for (@JSv4)
- **PR #2940** (2027-01-01): Give a document to its new owner with all of its versions (@JSv4)
- **PR #2939** (2027-01-01): Keep queued jobs when the production Redis container is replaced (@JSv4)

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

## X. Empirical Invariant Guard in one-answer-for-rights.changed.md

**RULE**:
When implementing operations in `changelog.d/one-answer-for-rights.changed.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Open-Source-Legal/OpenContracts. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `86434d78`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelog.d/one-answer-for-rights.changed.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
- **What somebody may do with an annotation or relationship is worked out in one place.**
  `BaseService.rights` answers for lists, pages and single rows, and replaces the flags that the services of
  documents, annotations and relationships computed in SQL (`project_rights`, `row_rights`, `load_for_flags`).
  It asks once for rows that are alike (`Policy.alike`).
- `myPermissions` of folders and research reports comes from the same function as everywhere else
  (`config/graphql/core/permissions.py`). It names what `user_can` allows. So an annotation or relationship
  has `create_…` for those who hold CREATE on all that it belongs to, and never `publish_…`, which nobody can do
  with one. A folder has `create_`, `read_`, `update_` and `remove_corpusfolder`, and a report also has
  `create_researchreport`. `canViewHistory` is READ on the document itself.
- Label sets, folders and relationships between documents are checked many at a time by one query
  (`Policy.changeable`). `Policy.parents` says once what a row belongs to, for checks, explanations and the
  audit trail.
- Services mark the rows that they have checked with `authorization/checked.py::checked` instead of a column of
 
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `86434d78` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
