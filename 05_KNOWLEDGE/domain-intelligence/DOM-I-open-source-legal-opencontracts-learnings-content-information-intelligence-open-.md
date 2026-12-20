# Domain I — Content & Information Intelligence: Content & Information Intelligence: open-source-legal-opencontracts-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "open-source-legal-opencontracts-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T14:04:12.083Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-open-source-legal-opencontracts-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [open-source-legal-opencontracts-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T14:04:12.083Z`  
> **Learning ID**: `LEARN-EVO-open-source-legal-opencontracts-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: J (Search & Distribution Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), B (Product Intelligence), C (Market & Business Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from open-source-legal-opencontracts-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/open-source-legal-opencontracts-learnings.md`  
> **Source**: github ([https://github.com/Open-Source-Legal/OpenContracts](https://github.com/Open-Source-Legal/OpenContracts))  
> **Source Version**: `e9cedfc2`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-20T14:03:47.002Z  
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
> **Harvest Timestamp**: 2026-12-20T14:03:46.996Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Open-Source-Legal/OpenContracts`
- **Description**: The open document intelligence platform for builders and hackers - DMS for the agentic world
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1588 stars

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
    staff_member_required,
    superuser_required,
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
from opencontractserver.shared.services.authorization.roles import site_admin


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
staff_member_required = user_passes_test(lambda u: u.is_staff)
superuser_required = user_passes_test(site_admin)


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
from django.core.exceptions import ValidationError
from django.db import models
from django.utils.translation import gettext_lazy as _
from django_filters import Filter, MultipleChoiceFilter
from django_filters.filterset import (
    FILTER_FOR_DBFIELD_DEFAULTS,
    BaseFilterSet,
    FilterSet,
)

from opencontractserver.utils.ids import from_global_id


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
    ``filter_fields`` mapping (port of ``custom_filterset_factory``)."""
    meta_class = type("Meta", (object,), {"model": model, "fields": fields})
    return type(
        f"{model._meta.object_name}FilterSet",  # type: ignore[attr-defined]
        (FilterSet, GrapheneFilterSetMixin),
        {"Meta": meta_class},
    )

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2200** (2026-07-25): **Deep research report double-renders and cite spans self-quote (regression from citation fixes)**
  *Symptoms*: ## Regression introduced by the citation-pipeline fixes (#2192/#2193)  Verified on a post-merge run (ResearchReport 8, same 192-doc SEC corpus/task used to validate #2180–#2189):  1. **The composed report renders twice.** `## Executive Summary` appears 2×: the full report is emitted first with inline `<cite ids="...">` spans, then — after a stub `## Sources` line reading "(All claims above are cited inline...)" — the ENTIRE report renders again in footnote form with `<...>` bracket markers and a real footnote table. Reads like an intermediate representation escaping into the final document.  2. **Cite spans self-quote.** Every `<cite ids="...">...</cite>` span's inner text is a verbatim copy of the claim sentence it decorates — not source text. This is what re-doubles each bullet inside the first rendering (the successor of the old #2183 sentence-doubling), and it means the quotation-verification path from #2193 has nothing real to check against the cited annotations.  Predecessor issue #2183 is closed; this is the new shape of the problem after the fix. Fix direction: emit exactly one rendering (the footnote form), and make the cite-span content either empty (pure marker) or actual quoted source text that #2193's guard then verifies. 

- **Issue #2189** (2026-07-24): **Deep research fabricates quotations when steered to quote cited passages**
  *Symptoms*: ## Problem — severity above the other deep-research citation issues  When steered to quote the passages it cites ("every footnote must anchor the exact passage — quote that passage"), the deep-research agent produced **fabricated quotations**: quotation-marked strings that do not occur anywhere in the corpus, attached to real (and even well-placed) annotation anchors.  Live evidence (ResearchReport 6, 192-doc SEC corpus): exact-substring search across every document's text layer for the report's six quoted strings returned **0 matches for all six**, e.g.:  - "Prices for these raw materials can be volatile" — 0 docs - "We do not generally hedge our raw material purchases" — 0 docs - "On fixed-price contracts, we take the risk of cost overruns, **including those due to increases in raw material costs**" — 0 docs (real text: "when we enter into fixed-price contracts with some of our customers, we take the risk of cost overruns" — the tail is invented) - "We are subject to risks from changes in U.S. and foreign government trade policies, including **tariffs, quotas**..." — 0 docs  The same run followed the other citation rules well (no header anchors, no forced cite on prompt-derived background, MAE clause pinned exactly) — which makes the fabricated quotes MORE dangerous: the report *looks* rigorously cited.  Baseline: the previous run (ResearchReport 4) with no quote-steering paraphrased honestly and fabricated nothing. So the failure is specifically "quote on demand" → synthes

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

### Incident Patch 1: `a7a291af` (2026-12-20)
**Commit Message**: fix(deps): bump @auth0/auth0-react from 2.8.0 to 2.31.0 in /frontend (#2645)

* fix(deps): bump @auth0/auth0-react from 2.8.0 to 2.31.0 in /frontend

Bumps [@auth0/auth0-react](https://github.com/auth0/auth0-react) from 2.8.0 to 2.31.0.
- [Release notes](https://github.com/auth0/auth0-react/releases)
- [Changelog](https://github.com/auth0/auth0-react/blob/main/CHANGELOG.md)
- [Commits](https://github.com/auth0/auth0-react/compare/v2.8.0...v2.31.0)

---
updated-dependencies:
- dependency-name: "@auth0/auth0-react"
  dependency-version: 2.31.0
  dependency-type: direct:production
  update-type: version-update:semver-minor
...

Signed-off-by: dependabot[bot] <[REDACTED_EMAIL]>

* Adapt Auth0 provider and AuthGate types to @auth0/auth0-react 2.31

---------

Signed-off-by: dependabot[bot] <[REDACTED_EMAIL]>
Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
Co-authored-by: Claude <[REDACTED_EMAIL]>

**File**: `frontend/package.json` (modified, +1/-1)
```diff
@@ -8,7 +8,7 @@
   },
   "dependencies": {
     "@apollo/client": "^3.13.8",
-    "@auth0/auth0-react": "^2.3.0",
+    "@auth0/auth0-react": "^2.31.0",
     "@dnd-kit/core": "^6.3.1",
     "@dnd-kit/sortable": "^10.0.0",
     "@dnd-kit/utilities": "^3.2.2",
```

**File**: `frontend/src/components/auth/AuthGate.tsx` (modified, +3/-3)
```diff
@@ -65,7 +65,7 @@ export const AuthGate: React.FC<AuthGateProps> = ({
           scope: "openid profile email",
         },
         timeoutInSeconds: 10,
-      })
+      }).then((token) => token ?? "")
     );
   }, [enabled, getAccessTokenSilently, audience]);
 
@@ -83,13 +83,13 @@ export const AuthGate: React.FC<AuthGateProps> = ({
         // for isLoading avoids the old parallel silent-login flow and latch.
         const token = enabled
           ? isAuthenticated && !sdkError
-            ? await getAccessTokenSilently({
+            ? ((await getAccessTokenSilently({
                 authorizationParams: {
                   audience: audience || undefined,
                   scope: "openid profile email",
                 },
                 timeoutInSeconds: 10,
-              })
+              })) ?? "")
             : ""
           : loadLocalAuthSession() || "";
         if (!isCurrent()) return;
```

**File**: `frontend/src/utils/Auth0ProviderWithHistory.tsx` (modified, +6/-3)
```diff
@@ -1,14 +1,17 @@
 import {
   Auth0Provider,
-  Auth0ProviderOptions,
+  Auth0ProviderWithConfigOptions,
   useAuth0,
 } from "@auth0/auth0-react";
 import React, { useEffect } from "react";
 import { useLocation, useNavigate } from "react-router-dom";
 import { safeReturnTo } from "./authRedirect";
 import { ModernLoadingDisplay } from "../components/widgets/ModernLoadingDisplay";
 
-interface Props extends Omit<Auth0ProviderOptions, "onRedirectCallback"> {
+interface Props extends Omit<
+  Auth0ProviderWithConfigOptions,
+  "onRedirectCallback"
+> {
   children: React.ReactNode;
 }
 
@@ -63,7 +66,7 @@ export const Auth0ProviderWithHistory: React.FC<Props> = ({
 
   return (
     <Auth0Provider
-      {...(rest as Auth0ProviderOptions)}
+      {...rest}
       onRedirectCallback={onRedirectCallback}
       cacheLocation="memory"
     >
```

**File**: `frontend/yarn.lock` (modified, +38/-11)
```diff
@@ -63,19 +63,28 @@
     bind-event-listener "^3.0.0"
     raf-schd "^4.0.3"
 
-"@auth0/auth0-react@^2.3.0":
-  version "2.8.0"
-  resolved "https://registry.yarnpkg.com/@auth0/auth0-react/-/auth0-react-2.8.0.tgz#170b3cb3701bed19fadbd7fe6a51dbd555e7d0f7"
-  integrity sha512-f3KOkq+TW7AC3T+ZAo9G0hNL339z15C9q00QDVrMGCzZAPyp8lvDHKcAs21d/u+GzhU5zmssvJTQggDR7JqxSA==
+"@auth0/auth0-auth-js@^1.17.0":
+  version "1.18.0"
+  resolved "https://registry.yarnpkg.com/@auth0/auth0-auth-js/-/auth0-auth-js-1.18.0.tgz#c728323720b0f3bd051ecb7e254d59ce3d5c0d33"
+  integrity sha512-3O3fo2IdToP8x1ZlpQy9/hl37E7Xz1/+bFZR/nLwbmb+zXQT1UYFST1/YY0fqHnqHG2zxzJfBhZ/I0ACjKjY5g==
   dependencies:
-    "@auth0/auth0-spa-js" "^2.7.0"
+    jose "^6.0.8"
+    openid-client "^6.8.0"
 
-"@auth0/auth0-spa-js@^2.7.0":
-  version "2.8.0"
-  resolved "https://registry.yarnpkg.com/@auth0/auth0-spa-js/-/auth0-spa-js-2.8.0.tgz#57710061791fc470d8d02421a8f246c477b59621"
-  integrity sha512-Lu3dBius0CMRHNAWtw/RyIZH0b5B4jV9ZlVjpp5s7A11AO/XyABkNl0VW7Cz5ZHpAkXEba1CMnkxDG1/9LNIqg==
+"@auth0/auth0-react@^2.31.0":
+  version "2.31.0"
+  resolved "https://registry.yarnpkg.com/@auth0/auth0-react/-/auth0-react-2.31.0.tgz#e5395eba37bf0dae6908e693d7c70493b84f0ba3"
+  integrity sha512-5zjM9434fgZ/loFK3g/qBPqnuloqhAJ8QoxXybyAAfarTj1JpW2mr1AiPsmwiIJ4IXIgVZIbT0llRtI3r6s/xA==
   dependencies:
-    browser-tabs-lock "^1.2.15"
+    "@auth0/auth0-spa-js" "^2.31.0"
+
+"@auth0/auth0-spa-js@^2.31.0":
+  version "2.31.0"
+  resolved "https://registry.yarnpkg.com/@auth0/auth0-spa-js/-/auth0-spa-js-2.31.0.tgz#357cfd79241a903e46b5eb1bb507c183eb7d2b47"
+  integrity sha512-/9HaDEuJtOm15IB1EyXMyvYr1b2IMzg6TvnVKgB0B592h9or2SH9/6w4vJnR2NkKoKYLk7aL9fQrTVIfHhHSNQ==
+  dependencies:
+    "@auth0/auth0-auth-js" "^1.17.0"
+    browser-tabs-lock "^1.3.0"
     dpop "^2.1.1"
     es-cookie "~1.3.2"
 
@@ -2760,7 +2769,7 @@ brace-expansion@>=5.0.12, brace-expansion@^5.0.12:
   dependencies:
     balanced-match "^4.0.2"
 
-browser-tabs-lock@^1.2.15:
+browser-tabs-lock@^1.3.0:
   version "1.3.0"
   resolved "https://registry.yarnpkg.com/browser-tabs-lock/-/browser-tabs-lock-1.3.0.tgz#4c0381b47b55cd29feaaea5846b7bb97aac76053"
   integrity sha512-g6nHaobTiT0eMZ7jh16YpD2kcjAp+PInbiVq3M1x6KKaEIVhT4v9oURNIpZLOZ3LQbQ3XYfNhMAb/9hzNLIWrw==
@@ -4325,6 +4334,11 @@ jest-util@30.5.1:
     graceful-fs "^4.2.11"
     picomatch "^4.0.3"
 
+jose@^6.0.8, jose@^6.2.18:
+  version "6.3.0"
+  resolved "https://registry.yarnpkg.com/jose/-/jose-6.3.0.tgz#2dfa63a74d88131f4a0ff1db641422e7fd733d74"
+  integrity sha512-LlJZRLi7aBKfJWPFaikQ28HrxWWDU6a0j6zW0L/N+4rpZ5zdTWuf6QlBwGlsJufZuh/rajqt1Hx4JIZ6LaSqFg==
+
 jotai-apollo@^0.2.1:
   version "0.2.1"
   resolved "https://registry.yarnpkg.com/jotai-apollo/-/jotai-apollo-0.2.1.tgz#50e5c6a2b99ca1cfe5f67cdeabc6f0c6a0076f1d"
@@ -5243,6 +5257,11 @@ nyc@^18.0.0:
     test-exclude "^8.0.0"
     yargs "^15.0.2"
 
+oauth4webapi@^3.8.9:
+  version "3.8.9"
+  resolved "https://registry.yarnpkg.com/oauth4webapi/-/oauth4webapi-3.8.9.tgz#5e7a88d84108dc179240bbdc39e42c1ce0d18ab6"
+  integrity sha512-gyn4jpaxyYFm1epl3mwqc1sFShLjT9eq/63JW+Nvk286Lz6FC72pVv/SyhJHxo+sQiHEcjIHs4TtFKX/+Md07A==
+
 object-assign@^4.1.0, object-assign@^4.1.1:
   version "4.1.1"
   resolved "https://registry.yarnpkg.com/object-assign/-/object-assign-4.1.1.tgz#2109adc7965887cfc05cbbd442cac8bfbb360863"
@@ -5253,6 +5272,14 @@ obug@^3.0.0:
   resolved "https://registry.yarnpkg.com/obug/-/obug-3.0.0.tgz#2ddfc17d1c1dd8c825eebd127099da307c919299"
   integrity sha512-5vvB5+W7ePv+p3uqxi+RcW1XAzLW0/hxt3/4X4Lc4qHudzOhmBiBwOY6DRob4WnanAEGvNcLjF+KNOufrUoEQw==
 
+openid-client@^6.8.0:
+  version "6.9.1"
+  resolved "https://registry.yarnpkg.com/openid-client/-/openid-client-6.9.1.tgz#7dc06596d0d2f51fc492769fa0201b8849131206"
+  integrity sha512-wysSRjtNRRpu1S/HCVaQ7LRPSNc42lhS1szB1SihVTcA2kAarpzKyvAd+sjFX41ky7iDblGerORC8ASwpt3zqA==
+  dependencies:
+    jose "^6.2.18"
+    oauth4webapi "^3.8.9"
+
 optimism@^0.18.0:
   version "0.18.1"
   resolved "https://registry.yarnpkg.com/optimism/-/optimism-0.18.1.tgz#5cf16847921413dbb0ac809907370388b9c6335f"
```

---

### Incident Patch 2: `e9cedfc2` (2026-12-20)
**Commit Message**: fix(deps): bump tabula-razer from 0.1.0b2 to 0.1.0b3 (#2637)

* fix(deps): bump tabula-razer from 0.1.0b2 to 0.1.0b3

Bumps [tabula-razer](https://github.com/Open-Source-Legal/tabula-razer) from 0.1.0b2 to 0.1.0b3.
- [Release notes](https://github.com/Open-Source-Legal/tabula-razer/releases)
- [Commits](https://github.com/Open-Source-Legal/tabula-razer/compare/v0.1.0b2...v0.1.0b3)

---
updated-dependencies:
- dependency-name: tabula-razer
  dependency-version: 0.1.0b3
  dependency-type: direct:production
  update-type: version-update:semver-patch
...

Signed-off-by: dependabot[bot] <[REDACTED_EMAIL]>

* Bump tabula-razer pre-commit hook pin to 0.1.0b3

* Format test_ingestion_readiness with black

* Fix tests for multi-part extract prompts and sanitized embeddings errors

* Adapt extract prompt tests to split document/question messages

---------

Signed-off-by: dependabot[bot] <[REDACTED_EMAIL]>
Co-authored-by: dependabot[bot] <49699333+dependabot[bot]@users.noreply.github.com>
Co-authored-by: Claude <[REDACTED_EMAIL]>

**File**: `.pre-commit-config.yaml` (modified, +1/-1)
```diff
@@ -154,7 +154,7 @@ repos:
           # 2026-05-12). Keep this extras list in lockstep with base.txt.
           - pydantic-ai-slim[openai,anthropic,google]>=1.107.7,<2
           # Shared extraction core imported during Django setup. Match requirements/base.txt.
-          - tabula-razer==0.1.0b2
+          - tabula-razer==0.1.0b3
           # Ingestion pipeline library. Match requirements/base.txt.
           - doc-chipper==0.3.1
           # The shared data model types. Match requirements/base.txt.
```

**File**: `opencontractserver/tests/cell_model.py` (modified, +11/-3)
```diff
@@ -22,13 +22,21 @@ def cell_answer(answer):
     """Answer from the actual user prompt, through the engine's output tool."""
 
     def respond(messages, info):
-        prompt = next(
-            part.content
+        texts = [
+            (
+                part.content
+                if isinstance(part.content, str)
+                else "".join(c for c in part.content if isinstance(c, str))
+            )
             for message in messages
             if isinstance(message, ModelRequest)
             for part in message.parts
             if isinstance(part, UserPromptPart)
-        )
+        ]
+        # The engine sends the document and the question as separate user
+        # messages (the document ends at a cache point). Present the question
+        # first, then the document, so tests can match on either.
+        prompt = "\n\n".join([texts[-1], *texts[:-1]])
         return ModelResponse(
             parts=[
                 ToolCallPart(info.output_tools[0].name, {"response": answer(prompt)})
```

**File**: `opencontractserver/tests/test_extract_prompt_wiring.py` (modified, +4/-2)
```diff
@@ -152,7 +152,9 @@ def test_fence_breakout_in_column_field_is_escaped(self):
 
     def test_untrusted_notice_added_once_with_constraints_and_full_text(self):
         # Column has constraints AND the (short) document text is injected: the
-        # untrusted-content notice must appear exactly once, not duplicated.
+        # untrusted-content notice must appear exactly once per prompt message
+        # (the document message and the question message), never duplicated
+        # within one.
         col = Column.objects.create(
             name="c_both",
             fieldset=self.fieldset,
@@ -162,7 +164,7 @@ def test_untrusted_notice_added_once_with_constraints_and_full_text(self):
             creator=self.user,
         )
         prompt = self._capture_prompt(col)
-        self.assertEqual(prompt.count(UNTRUSTED_CONTENT_NOTICE), 1)
+        self.assertEqual(prompt.count(UNTRUSTED_CONTENT_NOTICE), 2)
         self.assertIn("SENTINEL_BOTH", prompt)
         self.assertIn("indemnify and hold harmless", prompt)
 
```

**File**: `requirements/base.txt` (modified, +1/-1)
```diff
@@ -72,7 +72,7 @@ openai>=3.62.2,<4  # https://github.com/openai/openai-python (pydantic-ai 1.x re
 # reports it as ``resolution-too-deep`` rather than a conflict.
 pydantic-ai-slim[openai,anthropic,google]>=1.107.11,<2  # see issue #1451 before bumping the upper bound
 # Shared extraction core. Keep this release in sync with the mypy hook.
-tabula-razer==0.1.0b2
+tabula-razer==0.1.0b3
 # The ingestion pipeline as a library: the in-tree parsers, converter,
 # thumbnailers and outline enricher are adapters over it
 # (docs/pipelines/doc_chipper.md). Keep this release in sync with the mypy hook.
```

---

### Incident Patch 3: `c47c02c9` (2026-12-20)
**Commit Message**: Require explicit Relay policies and test nested visibility (#2679)

Deny connections and foreign keys that lack a matching policy and test registry coverage. Cover nested private sources, action results, messages, assignments and version history. Check relationship direction, structural cards, aggregate counts and the query cost of projecting creation rights.

**File**: `config/graphql/core/relay.py` (modified, +9/-36)
```diff
@@ -160,12 +160,12 @@ def visible_model_queryset(queryset: QuerySet, info: Any) -> QuerySet:
 
 
 def apply_type_get_queryset(type_name: str, queryset: Any, info: Any) -> Any:
-    """Apply the registered per-type ``get_queryset`` hook (graphene-django's
-    ``DjangoObjectType.get_queryset``) if one exists."""
+    """Every model connection must explicitly declare how its rows are authorized."""
     entry = _TYPE_REGISTRY.get(type_name)
-    if entry is not None and entry.get_queryset is not None:
-        return entry.get_queryset(queryset, info)
-    return queryset
+    if entry is None or entry.get_queryset is None or entry.model is not queryset.model:
+        logger.error("Missing or mismatched queryset policy for %s", type_name)
+        return queryset.none()
+    return entry.get_queryset(queryset, info)
 
 
 # --------------------------------------------------------------------------- #
@@ -195,30 +195,8 @@ def get_node_from_global_id(
 ) -> Any:
     """Relay node fetch matching graphene-django's ``relay.Node.Field``.
 
-    Mirrors ``graphene_django.types.DjangoObjectType.get_node`` semantics —
-    the resolver graphene used for every ``relay.Node.Field(XType)`` in the
-    old schema:
-
-    * A type with a **custom ``get_node`` hook** (registered from a graphene
-      ``get_node`` override — e.g. ``CorpusType`` which ported
-      ``OpenContractsNode``'s permission-aware fetch, or ``ExtractType`` /
-      ``AnalysisType`` / ``ConversationType``) uses that hook.
-    * Otherwise the DEFAULT path applies the type's registered
-      ``get_queryset`` (the permission filter for types that define one; the
-      identity manager for types that don't) and fetches by pk — **exactly**
-      graphene-django's ``cls.get_queryset(model._default_manager, info)
-      .get(pk=id)``. This is deliberately NOT a blanket
-      ``BaseService.get_or_none``: graphene left types WITHOUT a
-      ``get_queryset`` resolving unfiltered by pk here, with per-field
-      resolvers enforcing visibility, and over-filtering this path silently
-      changed that contract (issue surfaced by
-      ``test_mentions.test_permission_enforcement_corpus``). Types whose
-      *singular* ``xxx(id:)`` lookup must stay permission-scoped instead
-      register an explicit ``get_node`` hook (the first bullet) — e.g.
-      ``MessageType`` now routes ``chatMessage(id:)`` through
-      ``BaseService.get_or_none`` (``_get_node_MessageType``), closing a
-      pre-existing unfiltered-``.get(pk)`` IDOR; ``test_singular_node_idor``
-      asserts every model-backed singular target carries such a hook.
+    A custom node policy takes precedence. Otherwise use exactly the same
+    visibility scope as connections. Missing policies deny access.
 
     Returns the instance, or raises the model's ``DoesNotExist`` with a
     unified (IDOR-safe) message. Malformed pks (a global id passed where a
@@ -650,10 +628,7 @@ def resolve_visible_fk(
         return None
     entry = _TYPE_REGISTRY.get(node_type_name)
     if entry is None or entry.model is None:
-        # Unregistered / non-model target — fall back to the plain attribute.
-        return getattr(
-            root, fk_id_attr[:-3] if fk_id_attr.endswith("_id") else fk_id_attr, None
-        )
+        return None
     try:
         if entry.get_node_for_fk is not None:
             # FK-traversal-specific hook — safe to cache per-request even
@@ -670,8 +645,6 @@ def resolve_visible_fk(
                 node_type_name, entry.model._default_manager.get_queryset(), info
             )
             return queryset.filter(pk=fk_pk).first()
-        # No visibility hook on the target — parity with graphene's unfiltered
-        # default resolver.
-        return entry.model._default_manager.filter(pk=fk_pk).first()
+        return None
     except (ValueError, TypeError, OverflowError):
         return None
```

**File**: `opencontractserver/tests/permissioning/test_nested_document_visibility.py` (modified, +318/-1)
```diff
@@ -8,19 +8,31 @@
 
 from config.graphql.schema import schema
 from opencontractserver.agents.models import AgentActionResult
+from opencontractserver.analyzer.models import Analysis, Analyzer
 from opencontractserver.annotations.models import (
     DOC_TYPE_LABEL,
     Annotation,
     AnnotationLabel,
     Relationship,
+    StructuralAnnotationSet,
+)
+from opencontractserver.conversations.models import (
+    ChatMessage,
+    Conversation,
+    ConversationTypeChoices,
 )
 from opencontractserver.corpuses.models import Corpus, CorpusAction, CorpusActionTrigger
 from opencontractserver.documents.models import (
     Document,
+    DocumentAnalysisRow,
     DocumentPath,
+    DocumentRelationship,
 )
+from opencontractserver.extracts.models import Column, Datacell, Extract, Fieldset
+from opencontractserver.feedback.models import UserFeedback
+from opencontractserver.research.models import ResearchReport
 from opencontractserver.types.enums import PermissionTypes as P
-from opencontractserver.users.models import User
+from opencontractserver.users.models import Assignment, User
 from opencontractserver.utils.ids import to_global_id
 from opencontractserver.utils.permissioning import set_permissions_for_obj_to_user
 
@@ -71,6 +83,77 @@ def document(self, fields):
             c=self.c,
         )["document"]
 
+    def sources(self):
+        analyzer = Analyzer.objects.create(
+            id="nested", creator=self.owner, task_name="test.task"
+        )
+        analysis = Analysis.objects.create(
+            creator=self.owner, analyzer=analyzer, analyzed_corpus=self.corpus
+        )
+        analysis.analyzed_documents.add(self.doc)
+        extract = Extract.objects.create(
+            creator=self.owner,
+            corpus=self.corpus,
+            name="Private",
+            fieldset=Fieldset.objects.create(name="Fields", creator=self.owner),
+        )
+        extract.documents.add(self.doc)
+        return analysis, extract
+
+    def test_nested_sources_rows_cells_and_full_source_list(self):
+        analysis, extract = self.sources()
+        row = DocumentAnalysisRow.objects.create(
+            document=self.doc, analysis=analysis, creator=self.owner
+        )
+        cell = Datacell.objects.create(
+            creator=self.owner,
+            document=self.doc,
+            extract=extract,
+            column=Column.objects.create(
+                creator=self.owner,
+                fieldset=extract.fieldset,
+                query="field",
+                output_type="str",
+            ),
+            data_definition="str",
+        )
+        cell.sources.add(
+            Annotation.objects.create(
+                document=self.doc,
+                corpus=self.corpus,
+                annotation_label=self.label,
+                creator=self.owner,
+                created_by_analysis=analysis,
+            )
+        )
+        fields = """
+            includedInAnalyses { totalCount }
+            extracts { totalCount }
+            rows { totalCount edges { node { id } } }
+            extractedDatacells { totalCount edges { node { fullSourceList { id } } } }
+        """
+        for field in self.document(fields).values():
+            self.assertEqual(field["totalCount"], 0)
+
+        self.grant(self.doc)
+        self.grant(cell)
+        self.grant(row)
+        self.assertEqual(self.document(fields)["extractedDatacells"]["totalCount"], 0)
+        self.assertEqual(self.document(fields)["rows"]["totalCount"], 0)
+        self.grant(extract)
+        doc = self.document(fields)
+        self.assertEqual(doc["extracts"]["totalCount"], 1)
+        self.assertEqual(
+            doc["extractedDatacells"]["edges"][0]["node"]["fullSourceList"], []
+        )
+        self.grant(analysis)
+        doc = self.document(fields)
+        for field in doc.values():
+            self.assertEqual(field["totalCount"], 1)
+        self.assertEqual(
+            len(doc["extractedDatacells"]["edges"][0]["node"]["fullSourceList"]), 1
+        )
+
     def test_action_result_does_not_disclose_private_configuration(self):
         action = CorpusAction.objects.create(
             creator=self.owner,
@@ -89,6 +172,104 @@ def test_action_result_does_not_disclose_private_configuration(self):
         result = self.document(fields)["agentActionResults"]["edges"]
         self.assertEqual(result[0]["node"]["corpusAction"]["name"], "Private")
 
+    def test_action_rows_require_document_and_source_access(self):
+        analysis, _ = self.sources()
+        row = DocumentAnalysisRow.objects.create(
+            creator=self.owner, document=self.doc, analysis=analysis
+        )
+        self.grant(analysis)
+        query = """query($d:ID!, $c:ID!) {
+            documentCorpusActions(documentId:$d, corpusId:$c) { analysisRows { id } }
+        }"""
+        data = self.query(query, d=self.d, c=self.c)
+        self.assertEqual(data["documentCorpusActions"]["analysisRows"], [])
+     
```

**File**: `opencontractserver/tests/test_coverage_core_relay.py` (modified, +31/-20)
```diff
@@ -21,14 +21,13 @@
   and the invalid-filterset-data path.
 * ``resolve_django_list`` — the per-type visibility hook applied to a list
   field's queryset.
-* The two remaining ``resolve_visible_fk`` branches: an unregistered target
-  type (falls back to the plain attribute) and a registered-but-hookless
-  target type (falls back to the target model's unfiltered manager).
+* Unregistered and unguarded foreign keys fail closed.
 """
 
 from __future__ import annotations
 
 from typing import Any
+from unittest.mock import patch
 
 from django.core.exceptions import ValidationError
 from django.test import TestCase
@@ -41,6 +40,7 @@
     _resolve_page_count,
     _resolve_total_count,
     get_node_from_global_id,
+    get_registry_entry,
     make_connection_types,
     resolve_django_connection,
     resolve_django_list,
@@ -64,10 +64,6 @@
 from opencontractserver.utils.ids import offset_to_cursor, to_global_id
 from opencontractserver.utils.permissioning import set_permissions_for_obj_to_user
 
-# A name deliberately absent from the type registry, used whenever a test
-# wants ``apply_type_get_queryset`` to take its identity no-op path instead
-# of engaging a real type's permission filter (i.e. to isolate the relay/
-# pagination arithmetic from permission-filtering concerns).
 _UNREGISTERED_TYPE_NAME = "CoverageUnregisteredNodeType"
 
 
@@ -297,6 +293,18 @@ def setUpTestData(cls) -> None:
     def _ordered_queryset(self):
         return Corpus.objects.filter(pk__in=[c.pk for c in self.corpora]).order_by("id")
 
+    def test_missing_or_mismatched_connection_policy_denies_rows(self) -> None:
+        for name in (_UNREGISTERED_TYPE_NAME, "UserType"):
+            with self.subTest(name=name), self.assertLogs(level="ERROR"):
+                result = resolve_django_connection(
+                    resolved=self._ordered_queryset(),
+                    info=_Info(self.owner),
+                    args={},
+                    node_type_name=name,
+                )
+                self.assertEqual(result.edges, [])
+                self.assertEqual(result.length, 0)
+
     def test_offset_and_after_cursor_combine_for_pagination(self) -> None:
         """graphene-django's 1-based ``offset`` argument composes with an
         ``after`` cursor rather than replacing it — resuming from
@@ -306,7 +314,7 @@ def test_offset_and_after_cursor_combine_for_pagination(self) -> None:
             resolved=self._ordered_queryset(),
             info=_Info(self.owner),
             args={"offset": 2, "after": offset_to_cursor(0)},
-            node_type_name=_UNREGISTERED_TYPE_NAME,
+            node_type_name="CorpusType",
         )
         returned_ids = [edge.node.id for edge in result.edges]
         self.assertEqual(returned_ids, ordered_ids[3:])
@@ -317,7 +325,7 @@ def test_last_argument_within_max_limit_is_honoured(self) -> None:
             resolved=self._ordered_queryset(),
             info=_Info(self.owner),
             args={"last": 3},
-            node_type_name=_UNREGISTERED_TYPE_NAME,
+            node_type_name="CorpusType",
             max_limit=10,
         )
         returned_ids = [edge.node.id for edge in result.edges]
@@ -332,7 +340,7 @@ def test_last_argument_beyond_max_limit_raises(self) -> None:
                 resolved=self._ordered_queryset(),
                 info=_Info(self.owner),
                 args={"last": 999},
-                node_type_name=_UNREGISTERED_TYPE_NAME,
+                node_type_name="CorpusType",
                 max_limit=10,
             )
 
@@ -431,21 +439,24 @@ class ResolveVisibleFkFallbackTests(TestCase):
     def setUpTestData(cls) -> None:
         cls.owner = User.objects.create_user(username="rvfft_owner", password="pw")
 
-    def test_unregistered_target_type_falls_back_to_the_plain_attribute(
+    def test_unregistered_target_type_denies_access(
         self,
     ) -> None:
         row = _Row(foo_id=123, foo="plain-attribute-value")
         result = resolve_visible_fk(
             row, _Info(self.owner), "foo_id", "TotallyUnregisteredFkNodeType"
         )
-        self.assertEqual(result, "plain-attribute-value")
+        self.assertIsNone(result)
 
-    def test_registered_target_without_visibility_hooks_uses_default_manager(
-        self,
-    ) -> None:
-        """``UserType`` is registered (so the FK isn't simply left alone)
-        but declares no ``get_queryset``/``get_node``/``get_node_for_fk`` —
-        parity with graphene's unfiltered default FK resolver."""
+    def test_registered_target_without_visibility_hooks_denies_access(self) -> None:
         row = _Row(creator_id=self.owner.pk)
-        result = resolve_visible_fk(row, _Info(self.owner), "creator_id", "UserType")
-        self.assertEqual(result, self.owner)
+        entry = get_registry_entry("UserType")
+        assert entry is not None
+        with patch.object(entry, "get_queryset", None):
+            self.assertIsNone(
+                resolve_visible_fk(row,
```

**File**: `opencontractserver/tests/test_singular_node_idor.py` (modified, +57/-28)
```diff
@@ -1,23 +1,7 @@
-"""Regression guard for the singular ``<entity>(id:)`` IDOR bug class.
-
-During the graphene→strawberry migration, several top-level singular
-"fetch one object by global Relay ID" query fields were ported to call
-``config.graphql.core.relay.get_node_from_global_id(...)``. That helper,
-when the target type is registered WITHOUT a ``get_node`` / ``get_queryset``
-hook, falls back to an UNFILTERED ``model._default_manager.get(pk=...)`` —
-so any caller (even anonymous) could fetch a private object by forging its
-global id (``base64("MessageType:<id>")``, trivially guessable).
-
-The graphene originals filtered these through
-``BaseService.get_or_none`` / ``filter_visible`` (or a service). This test
-pins the fix mechanically: EVERY type resolved via
-``get_node_from_global_id`` must carry a permission-aware registry hook, so
-a future ported/added singular resolver cannot silently reintroduce the
-unfiltered path.
-
-It also exercises the runtime path for a representative, easy-to-fixture
-type (``UserExport`` via ``userexport(id:)``) to prove a non-owner is
-actually denied.
+"""Ensure every model-backed Relay lookup has a visibility policy.
+
+Unregistered policies deny access at runtime. Detect missing registrations
+when adding a connection or a singular lookup.
 """
 
 from __future__ import annotations
@@ -53,10 +37,21 @@ def _types_resolved_via_node_fallback() -> set[str]:
 
 
 class SingularNodeIDORStructureTests(TestCase):
+    def test_every_connection_target_has_queryset_policy(self) -> None:
+        targets = {
+            name
+            for path in _GRAPHQL_DIR.glob("*.py")
+            for name in re.findall(r'\bnode_type_name="(\w+)"', path.read_text())
+        }
+        self.assertIn("MessageType", targets)
+        for name in sorted(targets):
+            with self.subTest(type=name):
+                entry = get_registry_entry(name)
+                if entry and entry.model:
+                    self.assertIsNotNone(entry.get_queryset)
+
     def test_every_get_node_target_has_permission_hook(self) -> None:
-        """No singular by-ID query may resolve through the unfiltered
-        ``get_node_from_global_id`` fallback — each target type must register a
-        ``get_node`` or ``get_queryset`` hook (the permission boundary)."""
+        """Each singular lookup must declare a node or queryset policy."""
         offenders = []
         targets = _types_resolved_via_node_fallback()
         # Sanity: the scan must actually find the singular resolvers.
@@ -72,11 +67,7 @@ def test_every_get_node_target_has_permission_hook(self) -> None:
         self.assertEqual(
             offenders,
             [],
-            "Singular by-ID query fields resolve these model-backed types via "
-            "get_node_from_global_id with NO permission hook, so "
-            "get_node_from_global_id falls back to an UNFILTERED .get(pk=) — an "
-            "IDOR. Give each a get_node/get_queryset hook mirroring the graphene "
-            f"resolver (BaseService.get_or_none / filter_visible): {offenders}",
+            f"Missing get_node/get_queryset policy on {offenders}",
         )
 
 
@@ -91,6 +82,44 @@ def setUpTestData(cls) -> None:
         cls.attacker = User.objects.create_user(username="attacker", password="pw")
         cls.export = UserExport.objects.create(creator=cls.owner, name="private export")
 
+    def test_connection_rejects_unknown_or_mismatched_model_policy(self):
+        from types import SimpleNamespace
+
+        from config.graphql.core.relay import apply_type_get_queryset
+
+        info = SimpleNamespace(context=SimpleNamespace(user=self.owner))
+        rows = UserExport.objects.filter(pk=self.export.pk)
+        self.assertTrue(rows.exists())
+        for name in ("UnknownType", "DocumentType"):
+            with self.subTest(name=name), self.assertNumQueries(0):
+                scoped = apply_type_get_queryset(name, rows, info)
+                self.assertFalse(scoped.exists())
+
+    def test_unregistered_reference_cannot_fall_back_to_cached_relation(self):
+        from types import SimpleNamespace
+
+        from config.graphql.core.relay import resolve_visible_fk
+
+        info = SimpleNamespace(context=SimpleNamespace(user=self.attacker))
+        row = SimpleNamespace(export_id=self.export.pk, export=self.export)
+        with self.assertNumQueries(0):
+            self.assertIsNone(resolve_visible_fk(row, info, "export_id", "UnknownType"))
+
+    def test_model_registration_alone_does_not_authorize_node_or_reference(self):
+        from types import SimpleNamespace
+        from unittest.mock import patch
+
+        from config.graphql.core import relay
+
+        name = "UnscopedExport"
+        entry = relay.TypeRegistryEntry(name, object, UserExport)
+        info = SimpleNamespace(context=SimpleNamespace(user=self.owner))
+        row = SimpleNamespace(export_id=self.export.pk)
+        with patch.dict(relay._TYPE_REGISTRY, {name:
```

#### Recent Merged Pull Requests:
- **PR #2687** (2026-12-20): Move the CLA check off pull_request_target so it runs again (@JSv4)
- **PR #2686** (2026-12-20): Check service boundaries and document the rollout (@JSv4)
- **PR #2685** (2026-12-20): Use server permissions in the viewer and handle hidden references (@JSv4)
- **PR #2684** (2026-12-20): Recheck corpus action scope when workers execute (@JSv4)
- **PR #2683** (2026-12-20): Validate corpus action configuration and dispatch (@JSv4)
- **PR #2682** (2026-12-20): Validate extract edits, uploads and queued processing (@JSv4)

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

## X. deps): bump @auth0/auth0-react from 2.8.0 to 2.31.0 in /frontend

**RULE**:
When implementing operations in `frontend/package.json`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Open-Source-Legal/OpenContracts. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a7a291af`: deps): bump @auth0/auth0-react from 2.8.0 to 2.31.0 in /frontend. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `frontend/package.json`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
    "@auth0/auth0-react": "^2.31.0",
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
    "@auth0/auth0-react": "^2.3.0",
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a7a291af` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
