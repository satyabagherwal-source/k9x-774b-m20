# Domain J — Search & Distribution Intelligence: Search & Distribution Intelligence: crawlcove-crawlcove-hreflang-checker-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "crawlcove-crawlcove-hreflang-checker-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T22:08:32.974Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-crawlcove-crawlcove-hreflang-checker-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crawlcove-crawlcove-hreflang-checker-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T22:08:32.974Z`  
> **Learning ID**: `LEARN-EVO-crawlcove-crawlcove-hreflang-checker-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain J (Search & Distribution Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from crawlcove-crawlcove-hreflang-checker-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/crawlcove-crawlcove-hreflang-checker-learnings.md`  
> **Source**: github ([https://github.com/CrawlCove/crawlcove-hreflang-checker](https://github.com/CrawlCove/crawlcove-hreflang-checker))  
> **Source Version**: `e3e3b5c2`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-28T22:08:08.414Z  
> **Learning ID**: `learn-github-crawlcove-hreflang-checker`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): CrawlCove/hreflang-checker

> **Canonical Artifact**: `07_PROJECT_LEARNING/crawlcove-crawlcove-hreflang-checker-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/CrawlCove/crawlcove-hreflang-checker](https://github.com/CrawlCove/crawlcove-hreflang-checker))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-28T22:08:08.408Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `CrawlCove/hreflang-checker`
- **Description**: hreflang checker CLI: validates the hreflang tags on a page or across a whole XML sitemap, including self-reference, x-default and return tags
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 0 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `src/address.ts`
```
/** Thrown when what was typed cannot be a web address. The message is written for the person who typed it. */
export class NotAnAddressError extends Error {
  constructor(typed: string) {
    super(`"${typed}" is not a web address. Give one such as https://example.com`)
    this.name = 'NotAnAddressError'
  }
}

/** A host on this machine or this network, which rarely has https. */
const LOCAL_HOST = /^(?:localhost|[^/:]+\.(?:localhost|local|test)|127\.\d+\.\d+\.\d+|10\.\d+\.\d+\.\d+|192\.168\.\d+\.\d+|\[::1\])(?=[:/?#]|$)/i

/**
 * The full URL somebody meant. `example.com` gets https, `localhost:3000` gets
 * http, and quotes, <angle brackets> and slips in "https://" are put right.
 */
export function startUrl(typed: string): string {
  let s = typed
    .replace(/[\u200B-\u200F\u2060\uFEFF]/g, '')
    .trim()
    .replace(/^["'<\u201C\u2018]+|["'>\u201D\u2019,;]+$/g, '')
    .replace(/^(https?):?[\\/]{2,}/i, '$1://')
    .replace(/^(?:https?:\/*)+(?=https?:\/\/)/i, '')
    .replace(/^\/\/(?=[^/\s]+\.)/, 'https://')
  if (!/^[a-z][a-z0-9+.-]*:\/\//i.test(s)) {
    // Without a scheme it has to look like a host: "my shop" and "./index.html" do not.
    if (!LOCAL_HOST.test(s) && !/^(?:[\p{L}\p{N}-]+\.)+[\p{L}\p{N}-]{2,}(?=[:/?#]|$)/u.test(s)) throw new NotAnAddressError(typed)
    s = (LOCAL_HOST.test(s) ? 'http://' : 'https://') + s
  }
  let url: URL
  try {
    url = new URL(s)
  } catch {
    throw new NotAnAddressError(typed)
  }
  if (url.protocol !== 'http:' && url.protocol !== 'https:') throw new NotAnAddressError(typed)
  return url.href
}

/**
 * The address to fetch. One that is already well formed is used as typed; what
 * cannot be read is passed on, so the report says which address failed.
 */
export function withScheme(typed: string): string {
  const s = typed.trim()
  if (/^https?:\/\/(?!https?:?\/)[^\s<>"']+$/i.test(s)) return s
  try {
    return startUrl(s)
  } catch {
    return /^https?:\/\//i.test(s) ? s : `https://${s}`
  }
}

```

### Core Architecture Module: `src/cli.ts`
```
#!/usr/bin/env node
import { readFileSync } from 'node:fs'
import { Command } from 'commander'
import { checkPage, checkSitemap, DEFAULT_OPTIONS, type PageReport, type Report, type SitemapReport } from './hreflang.js'

const { version } = JSON.parse(readFileSync(new URL('../package.json', import.meta.url), 'utf8')) as { version: string }

const program = new Command()
program
  .name('hreflang-checker')
  .description('Read a page’s hreflang tags (HTML + HTTP Link header) or a sitemap’s xhtml:link annotations, validate the codes, and confirm self-reference, x-default and return tags.')
  .version(version)
  .argument('<url>', 'page URL, or an XML sitemap / sitemap index URL')
  .option('--sitemap', 'treat the URL as a sitemap (auto-detected for URLs ending in .xml)', false)
  .option('--max-alternates <n>', 'alternates fetched for the return-tag check in page mode', String(DEFAULT_OPTIONS.maxAlternates))
  .option('--max-urls <n>', '<url> entries read in sitemap mode', String(DEFAULT_OPTIONS.maxSitemapUrls))
  .option('--timeout <ms>', 'per-request timeout', String(DEFAULT_OPTIONS.timeoutMs))
  .option('--user-agent <ua>', 'User-Agent header to send')
  .option('--json', 'JSON output', false)
  .option('--fail-on <level>', '"error" (default), "warning", or "none"', 'error')
  .action(async (url: string, opts) => {
    if (!['error', 'warning', 'none'].includes(opts.failOn)) {
      console.error('--fail-on must be error, warning or none')
      process.exitCode = 2
      return
    }
    const common = {
      timeoutMs: Number(opts.timeout) || DEFAULT_OPTIONS.timeoutMs,
      userAgent: opts.userAgent ?? `crawlcove-hreflang-checker/${version} (+https://crawlcove.com/tools/hreflang-checker)`,
      maxAlternates: Number(opts.maxAlternates) || DEFAULT_OPTIONS.maxAlternates,
      maxSitemapUrls: Number(opts.maxUrls) || DEFAULT_OPTIONS.maxSitemapUrls
    }
    const sitemapMode = Boolean(opts.sitemap) || /\.xml(\?.*)?$/i.test(url)
    const report: Report = sitemapMode ? await checkSitemap(url, common) : await checkPage(url, common)
    if (opts.json) process.stdout.write(`${JSON.stringify(report, null, 2)}\n`)
    else process.stdout.write(render(report))
    const errors = report.findings.filter((x) => x.severity === 'error').length
    const warnings = report.findings.length - errors
    console.error(`\n${errors} error(s), ${warnings} warning(s).`)
    if ((opts.failOn === 'error' && errors > 0) || (opts.failOn === 'warning' && report.findings.length > 0)) process.exitCode = 1
  })

function renderPage(r: PageReport): string[] {
  const lines = [r.url, `  HTTP ${r.status ?? 'none'}${r.fetchError ? ` (${r.fetchError})` : ''}${r.finalUrl !== r.url ? ` → ${r.finalUrl}` : ''}, ${r.tags.length} hreflang tag(s)`]
  for (const t of r.tags) lines.push(`  ${t.valid ? '✓' : '✗'} ${t.hreflang.padEnd(10)} ${t.href}  [${t.source}]${t.note ? `  ${t.note}` : ''}`)
  if (r.tags.length > 0) {
    lines.push(`  self-referencing: ${r.selfReferencing ? 'yes' : 'NO'}   x-default: ${r.hasXDefault ? 'yes' : 'no'}   return tags checked: ${r.checked}/${r.totalAlternates}`)
    for (const x of r.reciprocity) lines.push(`  ${x.status === 'ok' ? '✓ links back ' : x.status === 'missing' ? '✗ NO RETURN  ' : `! ${x.status.padEnd(11)}`} ${x.hreflang.padEnd(10)} ${x.href}${x.note ? `  (${x.note})` : ''}`)
  }
  return lines
}

function renderSitemap(r: SitemapReport): string[] {
  const lines = [r.sitemapUrl, `  HTTP ${r.status ?? 'none'}${r.fetchError ? ` (${r.fetchError})` : ''}, ${r.checked}/${r.totalInSitemap} entries checked, ${r.entries.length} with hreflang`]
  for (const e of r.entries) {
    const bad = e.tags.filter((t) => !t.valid).length
    const missing = e.reciprocity.filter((x) => x.status === 'missing').length
    const flags = [e.selfReferencing ? '' : 'no self-ref', e.hasXDefault ? '' : 'no x-default', bad ? `${bad} invalid` : '', missing ? `${missing} no return` : '', e.duplicates.length ? 'duplicate code' : ''].filter(Boolean)
    lines.push(`  ${flags.length === 0 ? '✓' : '✗'} ${e.loc}  ${e.tags.length} tag(s)${flags.length ? `  — ${flags.join(', ')}` : ''}`)
  }
  return lines
}

export function render(r: Report): string {
  const lines = r.mode === 'page' ? renderPage(r) : renderSitemap(r)
  if (r.findings.length > 0) lines.push('')
  for (const x of r.findings) lines.push(`  ${x.severity === 'error' ? '✗' : '!'} ${x.code}: ${x.message}`)
  return lines.join('\n') + '\n'
}

program.parseAsync(process.argv)

```

### Core Architecture Module: `src/hreflang.ts`
```
/**
 * hreflang checker — the core, pure where it can be.
 *
 * Reads hreflang from the three places Google documents: <link rel="alternate"
 * hreflang> tags in the <head>, the HTTP `Link` response header, and
 * <xhtml:link> annotations inside a sitemap's <url> entries. Validates each
 * code, then checks the things that make a correct-looking set get ignored:
 * no self-referencing tag, no return tag on the alternate, a noindex on the
 * page, or a canonical pointing somewhere else.
 *
 * Same semantics as the hosted tool at crawlcove.com/tools/hreflang-checker
 * and the `hreflang` check in the Crawl Cove desktop crawler, so a finding
 * here means the same thing there.
 */

import { withScheme } from './address.js'
import { XMLParser } from 'fast-xml-parser'

/**
 * Node's fetch sends `accept-language: *` when nothing is set, and some sites
 * cannot read it: rhs.org.uk answered 404 on every page, mozilla.org a redirect.
 * Search engines send no such header. fetch cannot leave it out, but it can be empty.
 */
const NO_LANGUAGE = ''

export type Severity = 'error' | 'warning'

export interface Finding {
  code: string
  severity: Severity
  message: string
  /** The page or sitemap entry the finding is about (absent for whole-run findings). */
  url?: string
}

export interface HreflangTag {
  hreflang: string
  href: string
  source: 'html' | 'header' | 'sitemap'
  valid: boolean
  note?: string
  /** False when the href was written relative — Google requires absolute URLs. */
  absolute: boolean
}

export type ReciprocityStatus = 'ok' | 'missing' | 'unreachable' | 'redirected' | 'not-in-sitemap'

export interface Reciprocity {
  href: string
  hreflang: string
  status: ReciprocityStatus
  note?: string
}

export interface ClusterAnalysis {
  tags: HreflangTag[]
  selfReferencing: boolean
  hasXDefault: boolean
  /** Codes declared for more than one distinct URL. */
  duplicates: string[]
}

export interface PageReport {
  mode: 'page'
  url: string
  finalUrl: string
  status: number | null
  fetchError?: string
  tags: HreflangTag[]
  selfReferencing: boolean
  hasXDefault: boolean
  duplicates: string[]
  reciprocity: Reciprocity[]
  totalAlternates: number
  checked: number
  truncated: boolean
  canonical: string | null
  noindex: boolean
  findings: Finding[]
}

export interface SitemapEntryReport extends ClusterAnalysis {
  loc: string
  reciprocity: Reciprocity[]
}

export interface SitemapReport {
  mode: 'sitemap'
  sitemapUrl: string
  status: number | null
  fetchError?: string
  totalInSitemap: number
  checked: number
  truncated: boolean
  entries: SitemapEntryReport[]
  findings: Finding[]
}

export type Report = PageReport | SitemapReport

export interface Options {
  timeoutMs: number
  userAgent: string
  /** Alternates fetched for the return-tag check in page mode. */
  maxAlternates: number
  /** <url> entries read in sitemap mode. */
  maxSitemapUrls: number
  maxChildSitemaps: number
  concurrency: number
  fetch: typeof fetch
}

export const DEFAULT_OPTIONS: Options = {
  timeoutMs: 10_000,
  userAgent: 'crawlcove-hreflang-checker/1.0 (+https://crawlcove.com/tools/hreflang-checker)',
  maxAlternates: 20,
  maxSitemapUrls: 500,
  maxChildSitemaps: 5,
  concurrency: 4,
  fetch: globalThis.fetch
}

const MAX_BODY_BYTES = 2_000_000

/** The complete ISO 639-1 alpha-2 language code set. */
export const ISO_639_1: ReadonlySet<string> = new Set([
  'aa', 'ab', 'ae', 'af', 'ak', 'am', 'an', 'ar', 'as', 'av', 'ay', 'az',
  'ba', 'be', 'bg', 'bh', 'bi', 'bm', 'bn', 'bo', 'br', 'bs',
  'ca', 'ce', 'ch', 'co', 'cr', 'cs', 'cu', 'cv', 'cy',
  'da', 'de', 'dv', 'dz',
  'ee', 'el', 'en', 'eo', 'es', 'et', 'eu',
  'fa', 'ff', 'fi', 'fj', 'fo', 'fr', 'fy',
  'ga', 'gd', 'gl', 'gn', 'gu', 'gv',
  'ha', 'he', 'hi', 'ho', 'hr', 'ht', 'hu', 'hy', 'hz',
  'ia', 'id', 'ie', 'ig', 'ii', 'ik', 'io', 'is', 'it', 'iu',
  'ja', 'jv',
  'ka', 'kg', 'ki', 'kj', 'kk', 'kl', 'km', 'kn', 'ko', 'kr', 'ks', 'ku', 'kv', 'kw', 'ky',
  'la', 'lb', 'lg', 'li', 'ln', 'lo', 'lt', 'lu', 'lv',
  'mg', 'mh', 'mi', 'mk', 'ml', 'mn', 'mr', 'ms', 'mt', 'my',
  'na', 'nb', 'nd', 'ne', 'ng', 'nl', 'nn', 'no', 'nr', 'nv', 'ny',
  'oc', 'oj', 'om', 'or', 'os',
  'pa', 'pi', 'pl', 'ps', 'pt',
  'qu',
  'rm', 'rn', 'ro', 'ru', 'rw',
  'sa', 'sc', 'sd', 'se', 'sg', 'si', 'sk', 'sl', 'sm', 'sn', 'so', 'sq', 'sr', 'ss', 'st', 'su', 'sv', 'sw',
  'ta', 'te', 'tg', 'th', 'ti', 'tk', 'tl', 'tn', 'to', 'tr', 'ts', 'tt', 'tw', 'ty',
  'ug', 'uk', 'ur', 'uz',
  've', 'vi', 'vo',
  'wa', 'wo',
  'xh',
  'yi', 'yo',
  'za', 'zh', 'zu'
])

/** ISO 3166-1 alpha-2 regions. */
const ISO_3166_1: ReadonlySet<string> = new Set(`
  ad ae af ag ai al am ao aq ar as at au aw ax az ba bb bd be bf bg bh bi bj bl bm bn bo bq br bs
  bt bv bw by bz ca cc cd cf cg ch ci ck cl cm cn co cr cu cv cw cx cy cz de dj dk dm do dz ec ee
  eg eh er es et fi fj fk fm fo fr ga gb gd ge gf gg gh gi gl gm gn gp gq gr gs gt gu gw gy hk hm
  hn hr ht hu id ie il im in io iq ir is it je jm jo jp ke kg kh ki km kn kp kr kw ky kz la lb lc
  li lk lr ls lt lu lv ly ma mc md me mf mg mh mk ml mm mn mo mp mq mr ms mt mu mv mw mx my mz na
  nc ne nf ng ni nl no np nr nu nz om pa pe pf pg ph pk pl pm pn pr ps pt pw py qa re ro rs ru rw
  sa sb sc sd se sg sh si sj sk sl sm sn so sr ss st sv sx sy sz tc td tf tg th tj tk tl tm tn to
  tr tt tv tw tz ua ug um us uy uz va vc ve vg vi vn vu wf ws ye yt za zm zw
`.trim().split(/\s+/))

/** Every three-letter ISO 639-2 code that has a two-letter form: eng is en. */
const TWO_LETTER: ReadonlyMap<string, string> = new Map(`
  aar:aa abk:ab afr:af aka:ak alb:sq amh:am ara:ar arg:an arm:hy asm:as ava:av ave:ae aym:ay
  aze:az bak:ba bam:bm baq:eu bel:be ben:bn bis:bi bod:bo bos:bs bre:br bul:bg bur:my cat:ca
  ces:cs cha:ch che:ce chi:zh chu:cu chv:cv cor:kw cos:co cre:cr cym:cy cze:cs dan:da deu:de
  div:dv dut:nl dzo:dz ell:el eng:en epo:eo est:et eus:eu ewe:ee fao:fo fas:fa fij:fj fin:fi
  fra:fr fre:fr fry:fy ful:ff geo:ka ger:de gla:gd gle:ga glg:gl glv:gv gre:el grn:gn guj:gu
  hat:ht hau:ha heb:he her:hz hin:hi hmo:ho hrv:hr hun:hu hye:hy ibo:ig ice:is ido:io iii:ii
  iku:iu ile:ie ina:ia ind:id ipk:ik isl:is ita:it jav:jv jpn:ja kal:kl kan:kn kas:ks kat:ka
  kau:kr kaz:kk khm:km kik:ki kin:rw kir:ky kom:kv kon:kg kor:ko kua:kj kur:ku lao:lo lat:la
  lav:lv lim:li lin:ln lit:lt ltz:lb lub:lu lug:lg mac:mk mah:mh mal:ml mao:mi mar:mr may:ms
  mkd:mk mlg:mg mlt:mt mon:mn mri:mi msa:ms mya:my nau:na nav:nv nbl:nr nde:nd ndo:ng nep:ne
  nld:nl nno:nn nob:nb nor:no nya:ny oci:oc oji:oj ori:or orm:om oss:os pan:pa per:fa pli:pi
  pol:pl por:pt pus:ps que:qu roh:rm ron:ro rum:ro run:rn rus:ru sag:sg san:sa sin:si slk:sk
  slo:sk slv:sl sme:se smo:sm sna:sn snd:sd som:so sot:st spa:es sqi:sq srd:sc srp:sr ssw:ss
  sun:su swa:sw swe:sv tah:ty tam:ta tat:tt tel:te tgk:tg tgl:tl tha:th tib:bo tir:ti ton:to
  tsn:tn tso:ts tuk:tk tur:tr twi:tw uig:ug ukr:uk urd:ur uzb:uz ven:ve vie:vi vol:vo wel:cy
  wln:wa wol:wo xho:xh yid:yi yor:yo zha:za zho:zh zul:zu
`.trim().split(/\s+/).map((pair) => pair.split(':') as [string, string]))

/**
 * Validate one hreflang value: `x-default`, or language[-script][-region]
 * where a 2-letter language must be a real ISO 639-1 code and a region a real ISO 3166-1 one.
 * Google: "other codes that aren't listed in those standards, such as es-419, aren't supported"
 * (developers.google.com/search/docs/specialty/international/localized-versions). The
 * note names the specific mistake when it is one people actually make.
 */
export function validateCode(code: string): { valid: boolean; note?: string } {
  const raw = code.trim()
  const s = raw.toLowerCase()
  if (s === '') return { valid: false, note: 'Empty hreflang value.' }
  if (s === 'x-default') return { valid: true }
  if (s.includes('_')) return { valid: false, note: `"${raw}" uses an underscore; hreflang separates subtags with a hyphen (e.g. "${raw.replace(/_/g, '-')}").` }
  const m = /^([a-z]{2,3})(?:-([a-z]{4}))?(?:-([a-z]{2}|\d{3}))?$/.exec(s)
  if (m === null) {
    if (/^[a-z]{2}-[a-z]{2}-[a-z]{2}$/.test(s)) return { valid: false, note: `"${raw}" has three two-letter subtags; the shape is language[-Script][-REGION], e.g. "zh-Hant-TW".` }
    if (/^[a-z]{4,}$/.test(s)) return { valid: false, note: `"${raw}" is a language name, not a code; use the ISO 639-1 code (e.g. "en", "de").` }
    return { valid: false, note: `"${raw}" doesn't match a language code (e.g. "fr") or a language-region code (e.g. "fr-ca").` }
  }
  const lang = m[1]
  const region = m[3]
  if (lang.length === 2 && !ISO_639_1.has(lang)) {
    if (lang === 'gb') return { valid: false, note: `"${raw}": "gb" is a region, not a language. British English is "en-gb".` }
    return { valid: false, note: `"${raw}": "${lang}" is not an ISO 639-1 language code.` }
  }
  if (lang.length === 3) {
    const two = TWO_LETTER.get(lang)
    return { valid: false, note: `"${raw}": "${lang}" is a three-letter code, and Google only supports two-letter ISO 639-1 language codes. ${two ? `Use "${two}".` : 'Use the closest two-letter language.'}` }
  }
  if (region?.length === 3) return { valid: false, note: `"${raw}": Google does not support numeric regions such as "${region}". Use "${lang}" for every speaker of the language, or one tag per country${lang === 'es' ? ' (e.g. "es-mx")' : ''}.` }
  if (region === 'uk') return { valid: false, note: `"${raw}": there is no region "uk". The United Kingdom's region code is "gb" (e.g. "${lang}-gb").` }
  if (region === 'eu') return { valid: false, note: `"${raw}": "eu" is not a region (there is no ISO country code for the EU). Use one tag per country, or a bare language code.` }
  if (region !== undefined && !ISO_3166_1.has(region)) return { valid: false, note: `"${raw}": "${region}" is not an ISO 3166-1 region code.` }
  if (region === undefined && lang === 'uk') return { valid: true, note: '"uk" is Ukrainian, not the United Kingdom. If this page is British Engli
```

### Core Architecture Module: `src/index.ts`
```
export * from './hreflang.js'

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #8** (2026-12-28): **1.1.7: ask for no language, so sites that cannot read "*" answer**
  *Symptoms*: Node's `fetch` adds `accept-language: *` to every request when none is set, and some sites cannot read it: rhs.org.uk answers 404 on every page, mozilla.org redirects. The header is now sent empty, which behaves like no header.  Measured on 393 sites: `*` changed the answer on two, an empty value on none. The new test fails without the change. 

- **Issue #7** (2026-12-27): **Count return links that name the page's canonical**
  *Symptoms*: `flyingtiger.com/en-GB` names itself by its canonical, `/en-gb`, and so do the return links of its 20 other versions. The checker compared them with the address as typed and reported all 20 as missing.  When the set names the canonical and not the typed address, the page is now judged under its canonical. The canonical conflict is still reported. When the set names both, nothing changes.  Tests: 33 passed. The site above run again: no missing return links. 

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

### Incident Patch 1: `e3e3b5c2` (2026-12-28)
**Commit Message**: 1.1.7: ask for no language, so sites that cannot read "*" answer (#8)

**File**: `CHANGELOG.md` (modified, +3/-1)
```diff
@@ -1,7 +1,9 @@
 # Changelog
 
-## Unreleased
+## 1.1.7 (2026-12-28)
 
+- No language is asked for. Node adds `accept-language: *` to every request, and some sites cannot read it:
+  rhs.org.uk answers that with 404 on every page.
 - A return link that names the page's canonical counts. `flyingtiger.com/en-GB` calls itself
   `/en-gb`, and all 20 of its other versions were reported as not linking back.
 
```

**File**: `README.md` (modified, +1/-1)
```diff
@@ -39,7 +39,7 @@ https://crawlcove.github.io/seo-test-site/intl/en/
 npx github:CrawlCove/hreflang-checker https://www.example.com/en-gb/
 
 # global command, from the release tarball:
-npm install -g https://github.com/CrawlCove/hreflang-checker/archive/refs/tags/v1.1.6.tar.gz
+npm install -g https://github.com/CrawlCove/hreflang-checker/archive/refs/tags/v1.1.7.tar.gz
 hreflang-checker --version
 ```
 
```

**File**: `dist/hreflang.js` (modified, +7/-1)
```diff
@@ -14,6 +14,12 @@
  */
 import { withScheme } from './address.js';
 import { XMLParser } from 'fast-xml-parser';
+/**
+ * Node's fetch sends `accept-language: *` when nothing is set, and some sites
+ * cannot read it: rhs.org.uk answered 404 on every page, mozilla.org a redirect.
+ * Search engines send no such header. fetch cannot leave it out, but it can be empty.
+ */
+const NO_LANGUAGE = '';
 export const DEFAULT_OPTIONS = {
     timeoutMs: 10_000,
     userAgent: 'crawlcove-hreflang-checker/1.0 (+https://crawlcove.com/tools/hreflang-checker)',
@@ -346,7 +352,7 @@ async function fetchOne(url, opts, followRedirects) {
         try {
             res = await opts.fetch(current, {
                 redirect: 'manual',
-                headers: { 'user-agent': opts.userAgent, accept: 'text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8' },
+                headers: { 'user-agent': opts.userAgent, 'accept-language': NO_LANGUAGE, accept: 'text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8' },
                 signal: AbortSignal.timeout(opts.timeoutMs)
             });
         }
```

**File**: `package-lock.json` (modified, +2/-2)
```diff
@@ -1,12 +1,12 @@
 {
   "name": "crawlcove-hreflang-checker",
-  "version": "1.1.6",
+  "version": "1.1.7",
   "lockfileVersion": 3,
   "requires": true,
   "packages": {
     "": {
       "name": "crawlcove-hreflang-checker",
-      "version": "1.1.6",
+      "version": "1.1.7",
       "license": "MIT",
       "dependencies": {
         "commander": "^15.0.0",
```

**File**: `package.json` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 {
   "name": "crawlcove-hreflang-checker",
-  "version": "1.1.6",
+  "version": "1.1.7",
   "description": "hreflang checker CLI: read a page's hreflang tags (HTML and HTTP Link header) or a sitemap's xhtml:link annotations, validate the codes, and confirm self-reference, x-default and return tags.",
   "type": "module",
   "bin": {
```

**File**: `src/hreflang.ts` (modified, +8/-1)
```diff
@@ -16,6 +16,13 @@
 import { withScheme } from './address.js'
 import { XMLParser } from 'fast-xml-parser'
 
+/**
+ * Node's fetch sends `accept-language: *` when nothing is set, and some sites
+ * cannot read it: rhs.org.uk answered 404 on every page, mozilla.org a redirect.
+ * Search engines send no such header. fetch cannot leave it out, but it can be empty.
+ */
+const NO_LANGUAGE = ''
+
 export type Severity = 'error' | 'warning'
 
 export interface Finding {
@@ -423,7 +430,7 @@ async function fetchOne(url: string, opts: Options, followRedirects: boolean): P
     try {
       res = await opts.fetch(current, {
         redirect: 'manual',
-        headers: { 'user-agent': opts.userAgent, accept: 'text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8' },
+        headers: { 'user-agent': opts.userAgent, 'accept-language': NO_LANGUAGE, accept: 'text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8' },
         signal: AbortSignal.timeout(opts.timeoutMs)
       })
     } catch (e) {
```

**File**: `tests/language.test.ts` (added, +30/-0)
```diff
@@ -0,0 +1,30 @@
+import { createServer } from 'node:http'
+import type { AddressInfo } from 'node:net'
+import { expect, it } from 'vitest'
+import { checkPage, checkSitemap } from '../src/hreflang.js'
+
+it('asks for no language, so a site that cannot read "*" answers', async () => {
+  const seen: (string | undefined)[] = []
+  const server = createServer((req, res) => {
+    seen.push(req.headers['accept-language'])
+    const root = `http://127.0.0.1:${(server.address() as AddressInfo).port}`
+    const types: Record<string, [string, string]> = {
+      '/robots.txt': ['text/plain', `User-agent: *\nDisallow: /x\nSitemap: ${root}/sitemap.xml\n`],
+      '/sitemap.xml': ['application/xml', `<?xml version="1.0"?><urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"><url><loc>${root}/page</loc></url></urlset>`]
+    }
+    const [type, body] = types[req.url!] ?? ['text/html', `<html><head><link rel="alternate" hreflang="en" href="${root}/page"><link rel="alternate" hreflang="fr" href="${root}/fr"></head><body></body></html>`]
+    res.writeHead(200, { 'content-type': type })
+    res.end(body)
+  })
+  await new Promise<void>((resolve) => server.listen(0, '127.0.0.1', resolve))
+  try {
+    const base = `http://127.0.0.1:${(server.address() as AddressInfo).port}`
+    await checkPage(base + '/page')
+    await checkSitemap(base + '/sitemap.xml')
+    expect(seen.length).toBeGreaterThan(0)
+    expect([...new Set(seen)]).toEqual([''])
+  } finally {
+    server.closeAllConnections()
+    server.close()
+  }
+})
```

---

### Incident Patch 2: `d7f5dfb3` (2026-12-27)
**Commit Message**: Count return links that name the page's canonical (#7)

**File**: `CHANGELOG.md` (modified, +5/-0)
```diff
@@ -1,5 +1,10 @@
 # Changelog
 
+## Unreleased
+
+- A return link that names the page's canonical counts. `flyingtiger.com/en-GB` calls itself
+  `/en-gb`, and all 20 of its other versions were reported as not linking back.
+
 ## 1.1.6 (2026-12-26)
 
 - `&#038;` and other numeric entities in an address are read, in a page and in a sitemap.
```

**File**: `dist/hreflang.js` (modified, +6/-2)
```diff
@@ -421,9 +421,13 @@ export async function checkPage(input, options = {}) {
             base.findings.push({ code: 'noindex', severity: 'warning', url, message: 'This page carries a noindex directive.' });
         return base;
     }
-    const a = analyseCluster(pageUrl, tags);
+    // flyingtiger.com/en-GB names itself by its canonical, /en-gb, and so does every version's return link. Not when the
+    // set names this address as well: then the canonical is another version, and the conflict is real.
+    const names = (u) => tags.some((t) => normalizeUrl(t.href) === normalizeUrl(u));
+    const namedAs = canonicalConflict && !names(pageUrl) && names(canonical) ? canonical : pageUrl;
+    const a = analyseCluster(namedAs, tags);
     Object.assign(base, { tags: a.tags, selfReferencing: a.selfReferencing, hasXDefault: a.hasXDefault, duplicates: a.duplicates });
-    const self = normalizeUrl(pageUrl);
+    const self = normalizeUrl(namedAs);
     const seen = new Set([self]);
     const alternates = [];
     for (const t of tags) {
```

**File**: `src/hreflang.ts` (modified, +6/-2)
```diff
@@ -496,10 +496,14 @@ export async function checkPage(input: string, options: Partial<Options> = {}):
     if (base.noindex) base.findings.push({ code: 'noindex', severity: 'warning', url, message: 'This page carries a noindex directive.' })
     return base
   }
-  const a = analyseCluster(pageUrl, tags)
+  // flyingtiger.com/en-GB names itself by its canonical, /en-gb, and so does every version's return link. Not when the
+  // set names this address as well: then the canonical is another version, and the conflict is real.
+  const names = (u: string) => tags.some((t) => normalizeUrl(t.href) === normalizeUrl(u))
+  const namedAs = canonicalConflict && !names(pageUrl) && names(canonical) ? canonical : pageUrl
+  const a = analyseCluster(namedAs, tags)
   Object.assign(base, { tags: a.tags, selfReferencing: a.selfReferencing, hasXDefault: a.hasXDefault, duplicates: a.duplicates })
 
-  const self = normalizeUrl(pageUrl)
+  const self = normalizeUrl(namedAs)
   const seen = new Set<string>([self])
   const alternates: HreflangTag[] = []
   for (const t of tags) {
```

**File**: `tests/hreflang.test.ts` (modified, +11/-0)
```diff
@@ -195,6 +195,17 @@ describe('over HTTP', () => {
     expect(r.reciprocity.map((x) => x.status)).toEqual(['ok'])
   })
 
+  it('counts a return link to the page\'s canonical, unless the set names this address too', async () => {
+    server = new FixtureServer({})
+    const base = await server.listen()
+    const page = (canonical: string, en: string) => ({ body: `<html><head><link rel="canonical" href="${base}${canonical}"><link rel="alternate" hreflang="en-GB" href="${base}${en}"><link rel="alternate" hreflang="de" href="${base}/de"></head></html>` })
+    server.set({ '/en-GB': page('/en-gb', '/en-gb'), '/de': page('/de', '/en-gb'), '/en': page('/de', '/en') })
+    const r = await checkPage(`${base}/en-GB`, opts)
+    expect(r).toMatchObject({ selfReferencing: true, canonical: `${base}/en-gb` })
+    expect(r.reciprocity.map((x) => x.status)).toEqual(['ok'])
+    expect((await checkPage(`${base}/en`, opts)).reciprocity.map((x) => x.status)).toEqual(['missing'])
+  })
+
   it('reports no-hreflang and fetch-error honestly', async () => {
     server = new FixtureServer({ '/': { body: '<html><head><title>x</title></head></html>' } })
     const base = await server.listen()
```

#### Recent Merged Pull Requests:
- **PR #8** (2026-12-28): 1.1.7: ask for no language, so sites that cannot read "*" answer (@BigLooLoo)
- **PR #7** (2026-12-27): Count return links that name the page's canonical (@BigLooLoo)
- **PR #6** (2026-12-26): Read numeric entities in addresses (@BigLooLoo)
- **PR #5** (2026-12-26): Take href, not data-href, from a link tag (@BigLooLoo)
- **PR #4** (2026-12-26): Noindex as Google reads it, and no commented-out tags (1.1.4) (@BigLooLoo)
- **PR #3** (2026-12-26): 1.1.3: compare a tracked address at its clean form (@BigLooLoo)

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

## X. 1.1.7: ask for no language, so sites that cannot read "*" answer

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in CrawlCove/hreflang-checker. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e3e3b5c2`: 1.1.7: ask for no language, so sites that cannot read "*" answer. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
## 1.1.7 (2026-12-28)
- No language is asked for. Node adds `accept-language: *` to every request, and some sites cannot read it:
  rhs.org.uk answers that with 404 on every page.
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
## Unreleased
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e3e3b5c2` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
