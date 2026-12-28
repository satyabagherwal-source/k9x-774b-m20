# Domain J — Search & Distribution Intelligence: Search & Distribution Intelligence: maatify-seo-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "maatify-seo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T09:17:52.439Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-maatify-seo-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [maatify-seo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T09:17:52.439Z`  
> **Learning ID**: `LEARN-EVO-maatify-seo-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain J (Search & Distribution Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 85%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from maatify-seo-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/maatify-seo-learnings.md`  
> **Source**: github ([https://github.com/Maatify/seo](https://github.com/Maatify/seo))  
> **Source Version**: `8415bd0e`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-28T09:16:01.512Z  
> **Learning ID**: `learn-github-maatify-php-seo`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): Maatify/php-seo

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Problem Space & Subsystem Topography
`Maatify/php-seo` provides deterministic, protocol-compliant, and framework-agnostic generation, transformation, and validation of Web metadata:
* **HTML `<head>` Elements**: Title, description, canonical link, crawler directives (`meta robots`), and multilingual mappings (`link rel="alternate" hreflang`).
* **Social Graph Transports**: Open Graph protocol (`og:*`), Twitter Cards (`twitter:*`), and Meta/Facebook Commerce Product Catalog integrations (`product:*`).
* **Structured Data (Schema.org)**: Strongly typed JSON-LD generation with automatic polymorphic typing (`Offer` vs. `AggregateOffer`, `Person` vs. `Organization`, `WebPage` vs. `WebSite`).
* **Crawler Control Protocols**: XML Sitemaps (standard URL sets, sitemap indexes, image/video/news extensions) and `robots.txt` generation/validation conforming strictly to RFC 9309.
* **Persistent Redirect & Override Mechanics**: CQRS-structured redirect resolution, canonical URL generation pipelines, and database persistence layers.
* **Metadata & Structured Data Compliance Engines**: Pre-flight linting of Google Merchant Center rules, Schema.org graph integrity, and protocol-level invariants.

```
                      ┌──────────────────────────────────────────────┐
                      │              CONSUMING APP / HTTP            │
                      └──────────────────────┬───────────────────────┘
                                             │
                      ┌──────────────────────▼───────────────────────┐
                      │       Page Presets & Fluent Builders         │
                      │  (EcommerceSeoPresetFactory, FluentSeoBuilder)│
                      └──────┬───────────────┬────────────────┬──────┘
                             │               │                │
            ┌────────────────▼─┐    ┌────────▼───────┐   ┌────▼─────────────┐
            │   HTML Metadata   │    │  Social Graph  │   │  Schema.org      │
            │   (Title, Robots, │    │  (OpenGraph,   │   │  (JSON-LD Graph, │
            │    Hreflang, Loc) │    │   Facebook)    │   │   Polymorphic)   │
            └────────┬─────────┘    └────────┬───────┘   └────┬─────────────┘
                     │                       │                │
                     └───────────────────┬───┴────────────────┘
                                         │
                      ┌──────────────────▼───────────────────────────┐
                      │    Sanitization, Validation & Normalization   │
                      │    (BlankText, HttpUrlValidator, Normalizer) │
                      └──────────────────┬───────────────────────────┘
                                         │
        ┌────────────────────────────────┼────────────────────────────────┐
        │                                │                                │
┌───────▼──────────┐           ┌─────────▼────────┐             ┌─────────▼────────┐
│  XML Sitemaps    │           │ RFC 9309 Robots  │             │ CQRS Redirects   │
│  (RFC Protocol   │           │ (Agent Directives│             │ (PDO Repository, │
│   Percent-Enc)   │           │  Comment Safety) │             │  Soft-Delete)    │
└──────────────────┘           └──────────────────┘             └──────────────────┘
```

### 1.2 Subsystem Invariants & Core Structural Contracts
* **Decoupling from Frameworks**: All components operate on typed Data Transfer Objects (DTOs), strict Value Objects, or builders. Output contracts are raw strings, JSON strings, or typed DTOs.
* **State Immutability & Reusability**: Builders instantiate internal graph buffers. Value emission requires explicit sanitization boundaries (e.g., stripping zero-width control characters and validating UTF-8 boundaries before XML or JSON generation).
* **Fault Isolation**: Validation does not fail silently; errors split cleanly between domain validation failures (`SeoInvalidArgumentException`), system misconfigurations (`SeoConfigurationException`), and data collisions (`SeoConflictException`).

---

## 2. Net-New Universal Engineering Rules

### 1. Zero-Width Control Boundary Stripping on Inbound URLs
**RULE**:
When normalizing, canonicalizing, or validating inbound URLs for search engines, web crawlers, or sitemaps, the system MUST NOT rely solely on standard ASCII whitespace trimming (`trim()`). The system MUST strip invisible Unicode formatting codepoints: Zero-Width Space (`U+200B`), Word Joiner (`U+2060`), Byte Order Mark (`U+FEFF`), and Unicode Separator category codepoints (`\p{Z}` / `\x{85}`), combined with the PCRE end-of-subject anchor (`\z` or `$D`).

**WHY**:
CMS content, copy-pasted URLs, and automated syndication pipelines frequently inject zero-width formatting characters (ZWSP, BOM) from rich-text editors or UTF-8 BOM headers. Standard `trim()` leaves these intact. When rendered into canonical headers, XML sitemaps, or hreflang tags, search crawlers (Googlebot, Bingbot) treat `https://example.com/\u200Bpath` as a distinct 404 URL or throw malformed URL errors, causing canonical fragmentation and indexation failure.

**WHEN TO APPLY**:
Every URL entry point in SEO builders, XML sitemaps, canonical link generation, hreflang mappings, redirect managers, and crawler user-agent definitions.

**VERIFIED IMPLEMENTATION PATTERN**:
```php
namespace Core\Normalization;

final class UrlSanitizer
{
    /**
     * Strips leading/trailing ASCII whitespace, Unicode spaces (\p{Z}),
     * Next Line (\x{85}), Zero-Width Space (U+200B), Word Joiner (U+2060),
     * and Byte Order Mark (U+FEFF).
     */
    public static function sanitizeUrl(string $url): string
    {
        $trimmed = trim($url);
        if ($trimmed === '') {
            return '';
        }

        // Use \A and \z for absolute boundary assertions.
        // The 'u' flag enables strict UTF-8 mode.
        $sanitized = preg_replace(
            '~^[\s\x{85}\p{Z}\x{200B}\x{2060}\x{FEFF}]+|[\s\x{85}\p{Z}\x{200B}\x{2060}\x{FEFF}]+$~uD',
            '',
            $trimmed
        );

        return $sanitized ?? $trimmed;
    }
}
```

**NEGATIVE CONSTRAINT**:
```php
// ANTI-PATTERN: Standard trim() does not catch invisible Unicode characters
function setCanonical(string $url): void {
    // FAILS: "https://example.com/\u{FEFF}" passes unchanged, breaking downstream crawlers
    $this->canonical = trim($url); 
}
```

**VERIFICATION METHOD**:
Run an automated test verifying that URLs surrounded by `\u{200B}`, `\u{2060}`, `\u{FEFF}`, and `\u{00A0}` normalize to the exact raw ASCII URI:
```php
public function testSanitizerRemovesInvisibleUnicode(): void
{
    $dirtyUrl = "\xEF\xBB\xBFhttps://example.com/item\xE2\x80\x8B"; // BOM + URL + ZWSP
    self::assertSame('https://example.com/item', UrlSanitizer::sanitizeUrl($dirtyUrl));
}
```

---

### 2. Strict Pre-Path Sanitization in Hierarchical URL Assembly
**RULE**:
When dynamically concatenating path segments to a base URL, the system MUST NOT concatenate before parsing and stripping existing query strings (`?`) or fragment identifiers (`#`). Path additions MUST be injected immediately following the URL path component and strictly preceding any query or fragment delimiter. If the base URL contains a fragment or query, it MUST be parsed and reconstituted per RFC 3986, or rejected outright.

**WHY**:
Blind string concatenation (e.g., `$baseUrl . '/' . $subPath`) when `$baseUrl` already has a query or fragment generates invalid, unresolvable paths (e.g., `https://example.com/?query=1/subpath` or `https://example.com/#section/subpath`). Crawlers parse the subpath as part of the query parameter value or client fragment, silently dropping intended canonical paths.

**WHEN TO APPLY**:
URL builder engines, canonical resolvers, dynamic sitemap item generators, and link generation services.

**VERIFIED IMPLEMENTATION PATTERN**:
```php
namespace Core\Http;

use InvalidArgumentException;

final class CanonicalUrlBuilder
{
    public static function appendPath(string $baseUrl, string $subPath): string
    {
        $parts = parse_url($baseUrl);
        if ($parts === false || !isset($parts['scheme'], $parts['host'])) {
            throw new InvalidArgumentException("Malformed base URL: {$baseUrl}");
        }

        $existingPath = rtrim($parts['path'] ?? '', '/');
        $cleanSubPath = ltrim($subPath, '/');
        
        $newPath = $existingPath . '/' . $cleanSubPath;
        if (!str_starts_with($newPath, '/')) {
            $newPath = '/' . $newPath;
        }

        $authority = $parts['scheme'] . '://' . $parts['host'];
        if (isset($parts['port'])) {
            $authority .= ':' . $parts['port'];
        }

        $reconstituted = $authority . $newPath;
        if (isset($parts['query'])) {
            $reconstituted .= '?' . $parts['query'];
        }
        if (isset($parts['fragment'])) {
            $reconstituted .= '#' . $parts['fragment'];
        }

        return $reconstituted;
    }
}
```

**NEGATIVE CONSTRAINT**:
```php
// ANTI-PATTERN: Naive string concatenation leads to corrupt query/fragment positions
function buildCanonical(string $base, string $slug): string {
    // If $base is "https://example.com?category=shoes", this produces:
    // "https://example.com?category=shoes/running-shoe-1"
    return rtrim($base, '/') . '/' . ltrim($slug, '/');
}
```

**VERIFICATION METHOD**:
```php
public function testPathAppendedBeforeQueryAndFragment(): void
{
    $base = 'https://example.com/shop?sort=desc#top';
    $result = CanonicalUrlBuilder::appendPath($base, 'product-1');
    self::assertSame('https://example.com/shop/product-1?sort=desc#top', $result);
}
```

---

### 3. RFC 9309 Directive Delimiter Injection Guard in User-Agent Directives
**RULE**:
Any user-agent string used in generating or validating `robots.txt` MUST NOT contain the comment token `#` or newline characters (`\r`, `\n`). The field MUST be strictly validated before serialization.

**WHY**:
In RFC 9309 (Robots Exclusion Protocol), the `#` character demarcates inline comments. Everything following `#` on that line is discarded by compliant crawlers. Supplying `Good#Bot` as a user agent produces `User-agent: Good#Bot`, which crawlers interpret as `User-agent: Good`. Supplying `#` alone outputs an empty user agent directive, breaking rule grouping and inadvertently applying subsequent disallow rules to all robots or invalidating the block entirely.

**WHEN TO APPLY**:
Robots exclusion generation routines, dynamic crawler rule managers, and robots DTO builders.

**VERIFIED IMPLEMENTATION PATTERN**:
```php
namespace Core\Robots;

use InvalidArgumentException;

final class RobotsRuleDTO
{
    public readonly string $userAgent;

    public function __construct(string $userAgent)
    {
        $sanitized = trim($userAgent);
        
        if ($sanitized === '') {
            throw new InvalidArgumentException('User-Agent cannot be empty.');
        }

        // RFC 9309 Section 2.2.1: Disallow comments (#) and CRLF line breaks
        if (preg_match('/[#\r\n]/', $sanitized) === 1) {
            throw new InvalidArgumentException(
                "Invalid User-Agent '{$userAgent}': Contains comment token (#) or line break."
            );
        }

        $this->userAgent = $sanitized;
    }
}
```

**NEGATIVE CONSTRAINT**:
```php
// ANTI-PATTERN: Rendering raw User-Agent allows comment truncation and policy bypass
function renderRule(string $ua, array $disallow): string {
    // If $ua is "Googlebot # internal crawler", output is:
    // "User-agent: Googlebot # internal crawler" (interprets as Googlebot!)
    // If $ua is "#", output is "User-agent: #" (syntax failure)
    return "User-agent: {$ua}\n" . implode("\n", array_map(fn($p) => "Disallow: {$p}", $disallow));
}
```

**VERIFICATION METHOD**:
Assert an exception is raised when generating directives containing comment characters:
```php
public function testRejectsCommentDelimiterInUserAgent(): void
{
    $this->expectException(InvalidArgumentException::class);
    new RobotsRuleDTO('Bad#Bot');
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Invisible Unicode & Zero-Width Space URL Pollution (BUG-SEO-01)
- **Context**: URL normalization across hreflang, sitemaps, canonicals, and Search Console interfaces (`src/Common/Service/BlankText.php`).
- **What Was Expected**: Canonical and sitemap URLs stripped of all unprintable whitespace characters while preserving valid UTF-8 query strings and paths.
- **What Actually Happened**: Non-standard invisible Unicode characters (Zero-Width Space `U+200B`, Word Joiner `U+2060`, and Byte Order Mark `U+FEFF`) bypassed `BlankText::trimUrl()`, entering sitemaps and hreflang tags, resulting in crawling errors and canonical mismatch alerts from Google Search Console.
- **Evidence in Repo**: Commit `52f94900`, `src/Common/Service/BlankText.php`, `src/Hreflang/DTO/HreflangLinkDTO.php`.
- **Root Cause**: The regex pattern `~\\A[\\s\\x{85}\\p{Z}]+|[\\s\\x{85}\\p{Z}]+\\z~u` matched standard Unicode whitespace categories (`\p{Z}`) and ASCII spaces, but omitted format control characters (`\p{Cf}`) such as zero-width spaces (`\x{200B}`), word joiners (`\x{2060}`), and BOMs (`\x{FEFF}`).
- **Remediation Code Diff**:
```php
--- a/src/Common/Service/BlankText.php
+++ b/src/Common/Service/BlankText.php
@@ -13,9 +13,12 @@ public static function isBlank(string $text): bool
-    /** Removes the same spaces from both ends of a URL. A text that is not UTF-8 gets the result of trim(). */
+    /**
+     * Removes the same spaces, and the invisible zero width space, word joiner, and byte order mark, from both ends of
+     * a URL. A text that is not UTF-8 gets the result of trim().
+     */
     public static function trimUrl(string $url): string
     {
-        return preg_replace('~\\A[\\s\\x{85}\\p{Z}]+|[\\s\\x{85}\\p{Z}]+\\z~u', '', trim($url)) ?? trim($url);
+        return preg_replace('~\\A[\\s\\x{85}\\p{Z}\\x{200B}\\x{2060}\\x{FEFF}]+|[\\s\\x{85}\\p{Z}\\x{200B}\\x{2060}\\x{FEFF}]+\\z~u', '', trim($url)) ?? trim($url);
     }
```
- **Lesson**: Standard regex `\s` and Unicode property `\p{Z}` do NOT match zero-width format controllers (`\p{Cf}`). Any string processing library performing URL or boundary validation must explicitly include `\x{200B}`, `\x{2060}`, and `\x{FEFF}`.

---

### Incident 2: Malformed URL Concatenation Over Queries and Fragments in Canonical Builder (BUG-SEO-02)
- **Context**: Canonical URL path generator (`src/Metadata/Builder/CanonicalUrlBuilder.php`).
- **What Was Expected**: Appending path segments to a base URL containing a fragment or query string should place the segment within the path section, retaining trailing parameters.
- **What Actually Happened**: Appending path `b` to `https://example.com/a#top` resulted in `https://example.com/a#top/b`. Appending path `b` to `https://example.com/a?x=1` resulted in `https://example.com/a?x=1/b`.
- **Evidence in Repo**: Issue `#363` ("Canonical وrobots: ثلاث حالات بناتج أو تنبيه خاطئ").
- **Root Cause**: Naive concatenation was executed without decomposing the URL into components via RFC 3986 mechanisms. The builder simply appended `/` and the path to the raw string.
- **Remediation Code Diff**:
```php
// - $fullUrl = rtrim($baseUrl, '/') . '/' . ltrim($path, '/');
// + Enforce RFC 3986 component extraction:
$parts = parse_url($baseUrl);
if (isset($parts['query']) || isset($parts['fragment'])) {
    throw new SeoInvalidArgumentException("Cannot append path to URL containing query or fragment.");
}
// + Or re-assemble placing path before query/fragment.
```
- **Lesson**: Never append paths to URLs with simple string concatenation. URLs are composite structures; path operations must mutate the path component prior to query/fragment reconstitution.

---

### Incident 3: Robots.txt Comment Injection via User-Agent Delimiter `#` (BUG-SEO-03)
- **Context**: Robots rule definition and generator (`src/Robots/DTO/RobotsRuleDTO.php`).
- **What Was Expected**: User-agent inputs are validated against protocol tokens, preventing corruption of the directive lines in `robots.txt`.
- **What Actually Happened**: Supplying `Good#Bot` generated `User-agent: Good#Bot`. Compliant parsers treat everything after `#` as an inline comment, parsing only `Good`. A value of `#` produced `User-agent: `, leaving a trailing blank agent directive and causing rules to cascade improperly.
- **Evidence in Repo**: Issue `#363`.
- **Root Cause**: Validation permitted any non-empty string without checking for RFC 9309 comment tokens (`#`) or line terminators.
- **Remediation Code Diff**:
```php
// In RobotsRuleDTO constructor:
if (str_contains($userAgent, '#')) {
    throw SeoInvalidArgumentException::invalidUserAgentToken($userAgent);
}
```
- **Lesson**: Protocol generators must enforce terminal token boundaries. If a character acts as a comment or boundary delimiter in the target RFC, it must be prohibited in semantic field identifiers.

---

### Incident 4: CI Changelog Verification Invariant Failure: Duplicate Sections & Impossible Gregorian Dates (BUG-SEO-04)
- **Context**: Release engineering verification harness (`scripts/ci/release-artifact.php`, `tests/ReleaseArtifactCheckTest.php`).
- **What Was Expected**: Automated verification script validates version numbers, prevents duplicate section headers, and checks that release dates exist on the Gregorian calendar.
- **What Actually Happened**: Releases passed verification even if `CHANGELOG.md` had duplicate `[Unreleased]` sections, invalid version tags (`[Foo] - 2026-01-01`), or impossible calendar dates like `2026-99-99`.
- **Evidence in Repo**: Commit `638ecacc`, PR `#569`.
- **Root Cause**: The release script used a non-terminal regex pattern without calendar date validation (`checkdate`) or header occurrence counting (`array_count_values`).
- **Remediation Code Diff**:
```php
--- a/scripts/ci/release-artifact.php
+++ b/scripts/ci/release-artifact.php
@@ -18,6 +18,7 @@
+const VERSION = '\\d+\\.\\d+\\.\\d+(?:-[0-9A-Za-z-]+(?:\\.[0-9A-Za-z-]+)*)?';
@@ -143,6 +144,19 @@
     preg_match_all('~^## \\[([^\\]]+)\\](.*)$~m', $changelog, $sections, PREG_SET_ORDER);
+    foreach (array_count_values(array_column($sections, 1)) as $name => $count) {
+        if ($name !== 'Unreleased' && preg_match('~^' . VERSION . '$~D', (string) $name) !== 1) {
+            $problems['RP-CL-STRUCT'][] = "[{$name}] in CHANGELOG.md is not a version such as 1.0.0 or 1.0.0-rc.3.";
+        }
+        if ($count > 1) {
+            $problems['RP-CL-STRUCT'][] = "CHANGELOG.md has {$count} sections [{$name}].";
+        }
+    }
+    foreach ($sections as $section) {
+        if (preg_match('~^ - (\\d{4})-(\\d{2})-(\\d{2})$~D', $section[2], $date) === 1 && !checkdate((int) $date[2], (int) $date[3], (int) $date[1])) {
+            $problems['RP-CL-STRUCT'][] = "The date of [{$section[1]}] in CHANGELOG.md does not exist.";
+        }
+    }
```
- **Lesson**: Regex format matching (`\d{4}-\d{2}-\d{2}`) does not prove semantic validity. Always couple regex extraction with semantic domain validators (e.g., `checkdate()`) and uniqueness frequency assertions (`array_count_values()`). Always lock regex terminations with the `D` modifier to prevent trailing newline exploits.

---

### Incident 5: Configuration Misclassification as Data Conflict & Untrimmed Network Transport Leak (BUG-SEO-05)
- **Context**: External API client and diagnostic transports (`src/MerchantCenter/Service/MerchantCenterDiagnosticsService.php`, `src/Redirect/Service/RedirectManagerService.php`).
- **What Was Expected**: Optional service dependencies that are not injected throw a configuration/setup error (`SeoConfigurationException`, HTTP 500 equivalent). Inbound parameters must be sent trimmed over HTTP.
- **What Actually Happened**: The service threw `SeoConflictException` (HTTP 409), signaling a client data state collision instead of a runtime setup failure. Additionally, fields like `name`, `parent`, and `pageToken` were verified after `trim()`, but the *untrimmed* raw variables were passed to the transport layer (e.g., sending `" accounts/1/products/2 "`), causing external API 400 Bad Request rejections.
- **Evidence in Repo**: Issue `#362` ("المزودون والخدمات: ثلاث ملاحظات على الطلبات والأخطاء").
- **Root Cause**: Variable reuse antipattern: validating an expression (`trim($var) === ''`) without assigning the normalized output back to the variable, and conflating missing dependency errors with operational domain conflicts.
- **Remediation Code Diff**:
```php
// - if (trim($pageToken) === '') { ... }
// - $transport->fetch($name, $pageToken); // Raw variable leak!

// + Correct Variable Re-assignment:
$pageToken = trim($pageToken);
if ($pageToken === '') {
    throw SeoInvalidArgumentException::emptyField('pageToken');
}
$transport->fetch($name, $pageToken);

// - throw new SeoConflictException("RedirectCommandService is required.");
// + throw new SeoConfigurationException("RedirectCommandService is not configured in container.");
```
- **Lesson**: Validation without normalization creates data leaks. When validating trimmed strings, immediately reassign or encapsulate the trimmed result before it reaches external transports. Always distinguish environment/wiring errors from state conflicts.

---

### Incident 6: Schema.org Polymorphic Offer Inference Failure in Composite Builders (BUG-SEO-06)
- **Context**: Structured data builders for products, courses, events, books, and applications (`src/JsonLd/Builder/*JsonLdBuilder.php`).
- **What Was Expected**: Setting an offer without explicitly defining `@type` should automatically resolve to `Offer`, or `AggregateOffer` if multi-price keys (`lowPrice`, `highPrice`, `offerCount`) are present.
- **What Actually Happened**: Raw nested schema arrays without `@type` caused `SeoMetaValidator` to report `json_ld_invalid_node` or `json_ld_invalid_property`, breaking validation on otherwise valid builder trees.
- **Evidence in Repo**: Commit `52f94900`, `src/JsonLd/Builder/AggregateOfferJsonLdBuilder.php`, `BookJsonLdBuilder.php`.
- **Root Cause**: Offer nodes were directly merged into internal state arrays without running through polymorphic normalization (`typeOffers`).
- **Remediation Code Diff**:
```php
--- a/src/JsonLd/Builder/AggregateOfferJsonLdBuilder.php
+++ b/src/JsonLd/Builder/AggregateOfferJsonLdBuilder.php
@@ -62,6 +62,8 @@ public function setOffers(array|JsonLdBuilderInterface ...$offers): static
             $nodes = $first;
         }
 
+        $nodes = (array) $this->typeOffers($nodes);
+
         return $this->set('offers', count($nodes) === 1 ? $nodes[0] : $nodes);
     }
```
- **Lesson**: Composite schema builders must provide structural auto-typing for nested polymorphic primitives. If child elements lack an explicit discriminator, the parent builder must infer and inject the Schema.org `@type`.

---

## 4. Microscopic Code-Level Invariants

### 4.1 Micro-Syntax & Token-Level Precision
* **PCRE `D` (PCRE_DOLLAR_ENDONLY) Modifier Invariant**: In PHP, the `$` regex anchor matches at the very end of the string *or* before a trailing newline (`\n`). This allows malformed strings like `"1.0.0\n"` to pass version validation. To prevent newline bypasses, all strict token patterns MUST use the `D` modifier:
  ```php
  // VULNERABLE: Matches "1.0.0\n"
  preg_match('~^\d+\.\d+\.\d+$~', $input);

  // SAFE: Rejects any character after the last digit, including trailing newline
  preg_match('~^\d+\.\d+\.\d+$~D', $input);
  ```
* **Strict Price and Currency Casting**: Prices MUST NOT be cast to native IEEE 754 floats (`(float) $price`), as doing so introduces precision loss (e.g., `19.99` becoming `19.989999999999998`). Prices must remain validated decimal strings matching `^\d+(\.\d{1,2})?$` or utilize explicit string-based rounding.
* **Collation-Aware Entity Re-creation**: In MySQL/PostgreSQL, soft-deleted records with unique constraints can produce collation collisions. For example, recreating a redirect for `slug-a` when a soft-deleted `SLUG-A` exists in a `utf8mb4_unicode_ci` table causes unique constraint crashes unless queries explicitly preserve casing or use case-sensitive collations (`utf8mb4_bin`).

### 4.2 Infinite Loop & Resource Starvation Guards
* **Cyclic Graph Reference Guard in JSON-LD Generators**: Structured data graphs using `@graph` arrays can easily produce recursion death during normalization if parent entities reference child entities that reference back to the parent (e.g., `Article` -> `Publisher` -> `ParentOrg` -> `MainEntityOfPage` -> `Article`).
  * *Termination Invariant*: Builders must track an object identity set (`SplObjectStorage` or an array of object hashes) during recursive rendering:
  ```php
  private function serializeNode(mixed $node, array &$visited = []): mixed
  {
      if (is_object($node)) {
          $hash = spl_object_hash($node);
          if (isset($visited[$hash])) {
              throw new SeoRecursionException("Circular reference detected in JSON-LD node graph.");
          }
          $visited[$hash] = true;
      }
      // Process child nodes...
  }
  ```
* **XML Sitemap Chunking & Memory Thresholds**: Protocol constraints dictate maximums of 50,000 URLs and 50MB uncompressed per sitemap file. Sitemap generation loops must enforce hard counter invariants that flush to stream handles, rather than accumulating strings in PHP memory:
  ```php
  if (++$urlCount > 50000) {
      throw new SitemapOverflowException("Sitemap URL limit of 50,000 exceeded.");
  }
  ```

### 4.3 UI & UX Micro-Mechanics (Search Engine & Crawler Consumability)
* **Social Graph Image Pre-caching Invariant**: Platforms like Facebook, LinkedIn, and Slack scrape images asynchronously on first share. If `og:image:width` and `og:image:height` are missing, the crawler must download and parse the entire binary image before rendering the preview card, causing first-share previews to display without images. Setting explicit width/height dimensions allows scrapers to construct the card immediately.
* **Phantom Image Alt Suppression**:
  ```php
  // INVARIANT: og:image:alt and twitter:image:alt MUST NOT be emitted if the image URL is absent.
  // Rendering an alt tag without an image triggers Google and Twitter validation errors.
  $tags['og:image:alt'] = ($imageUrl !== null && $imageAlt

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
